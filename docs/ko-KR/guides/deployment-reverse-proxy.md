---
title: 배포 — 리버스 프록시 & TLS
summary: "`kt serve --mode lab-host` 앞에 두는 nginx 및 Cloudflare Tunnel 설정."
tags:
  - guides
  - deployment
  - nginx
  - tls
  - cloudflare
---

# 배포 — 리버스 프록시 & TLS

KohakuTerrarium 호스트는 기본적으로 평문 HTTP와 평문 WebSocket에
바인딩합니다. 신뢰할 수 있는 단일 LAN을 넘어서는 모든 경우에는
앞단에 리버스 프록시를 두세요. TLS 종료, 호스트명 기반 라우팅,
HTTP/2 멀티플렉싱을 위해서입니다.

이 가이드는 두 가지 프로덕션 패턴을 다룹니다:

1. **nginx** — 운영자가 TLS 인증서를 소유합니다(`certbot`을 통한
   Let's Encrypt).
2. **Cloudflare Tunnel** — Cloudflare가 TLS를 종료하며, 오리진에
   공개 포트가 없습니다.

둘 다 똑같이 유효하며, 선택은 운영적 판단입니다.

## 무엇을 프록시하는가

호스트의 두 개 업스트림 포트:

| 포트 | 서빙 대상 | URL 경로 |
|---|---|---|
| `8001` | Studio 웹 UI + REST + 채팅 WebSocket | `/`, `/api/*`, `/ws/*`, `/healthz`, `/readyz` |
| `8100` | Lab WebSocket — 워커 제어 평면 | `/lab` (모든 것이 WebSocket으로 업그레이드됨) |

각 워커로부터의 Lab 연결은 **단일 장기 유지 WebSocket**입니다.
프록시는 다음을 해야 합니다:

- `Connection` + `Upgrade` 헤더를 업그레이드(기본 WebSocket 흐름).
- 응답 버퍼링 비활성화 — Lab 프레임은 도착하는 즉시 워커에
  도달해야 합니다.
- Lab 경로에 요청 타임아웃을 강제하지 않음 — 연결은 정당하게
  며칠씩 유지됩니다.

## 패턴 1 — nginx

`examples/deployment/nginx-host.conf`에 배포된 템플릿이 완전한
시작점입니다. 축약 버전:

```nginx
# /etc/nginx/sites-available/kohakuterrarium.conf
upstream kt_http {
    server 127.0.0.1:8001;
    keepalive 32;
}

upstream kt_lab {
    server 127.0.0.1:8100;
    keepalive 32;
}

map $http_upgrade $connection_upgrade {
    default upgrade;
    "" close;
}

server {
    listen 80;
    listen [::]:80;
    server_name kt.example.com;
    location /.well-known/acme-challenge/ { root /var/www/letsencrypt; }
    location / { return 301 https://$host$request_uri; }
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name kt.example.com;

    ssl_certificate     /etc/letsencrypt/live/kt.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/kt.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # Studio UI + REST + 채팅 WebSocket.
    location / {
        proxy_pass http://kt_http;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        # WebSocket 업그레이드 헤더 — Studio의 채팅 WS가 사용함.
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        # 스트리밍 응답은 버퍼링되어선 안 됨.
        proxy_buffering off;
        proxy_read_timeout 1h;
    }

    # Lab — 워커 제어 평면.  워커당 단일 장기 유지 WS.
    location /lab {
        proxy_pass http://kt_lab;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_buffering off;
        # 장기 유지 WS는 타임아웃하지 않음.
        proxy_read_timeout 24h;
        proxy_send_timeout 24h;
    }

    # 재시작 중 LB가 트래픽을 빼도록 /readyz 사용.
    location = /healthz { proxy_pass http://kt_http/healthz; access_log off; }
    location = /readyz  { proxy_pass http://kt_http/readyz;  access_log off; }
}
```

그다음 워커에서 `KT_HOST_URL`이 공개 TLS URL을 가리키도록
하세요:

```
KT_HOST_URL=wss://kt.example.com/lab
```

### 인증서 받기

```bash
sudo certbot --nginx -d kt.example.com --redirect --hsts
```

certbot은 갱신 cron / systemd-timer를 자동으로 작성합니다.

### Studio를 VPN으로 제한하기

Studio에는 내장 인증이 없습니다 — 포트 `8001`에 도달하는 누구나
UI를 봅니다. 권장 패턴: `/`와 `/api/*`는 WireGuard / Tailscale을
통해서만(또는 고정 IP의 경우 `allow … deny all;`로) 도달 가능하게
유지하되, 워커가 도달할 수 있도록 `/lab`은 공개적으로
노출하세요. 둘은 동일한 `server { }` 블록을 공유할 수 있으며,
`location` 규칙만 분리하면 됩니다:

```nginx
location / {
    allow 10.0.0.0/8;     # WireGuard 서브넷
    allow 100.64.0.0/10;  # Tailscale 서브넷
    deny all;
    proxy_pass http://kt_http;
    # ... 위와 같은 헤더
}
```

## 패턴 2 — Cloudflare Tunnel

Cloudflare Tunnel은 오리진에 공개 포트를 열지 않고 서비스를
노출합니다. `cloudflared` 데몬이 Cloudflare의 엣지로 다이얼
아웃하고, 미리 확립된 그 터널을 통해 요청에 응답합니다.

```bash
# 1. 인증
cloudflared tunnel login
cloudflared tunnel create kt-host
# 2. DNS — 호스트명을 터널로 가리키기
cloudflared tunnel route dns kt-host kt.example.com
```

그다음 터널 설정(`/etc/cloudflared/config.yml`):

```yaml
tunnel: kt-host
credentials-file: /etc/cloudflared/<tunnel-uuid>.json

ingress:
  - hostname: kt.example.com
    path: /lab*
    service: ws://127.0.0.1:8100
  - hostname: kt.example.com
    service: http://127.0.0.1:8001
  - service: http_status:404
```

서비스로 실행:

```bash
sudo cloudflared service install
sudo systemctl enable --now cloudflared
```

### 주의 사항

- Cloudflare의 WebSocket 지원은 DNS 레코드의 오렌지 클라우드(프록시됨)
  토글을 필요로 합니다. 그레이 클라우드(DNS만)는 터널을
  우회합니다.
- Cloudflare는 무료 등급 WebSocket에 100초 유휴 타임아웃을
  부과합니다. 워커는 재연결로 이를 처리하지만, 워커 로그에
  주기적으로 `connection reset by peer` 줄이 보일 것을 예상하세요.
  유료 플랜은 한도를 높입니다. 또는 예측 가능한 수명이 중요하다면
  패턴 1을 사용하세요.

## 검증

네트워크 외부에서:

```bash
# Studio UI + /readyz over TLS
curl -fsS https://kt.example.com/readyz

# 워커 WS — 업그레이드를 수락해야 함
curl -fsS -I -H "Connection: Upgrade" -H "Upgrade: websocket" \
     -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: $(openssl rand -base64 16)" \
     https://kt.example.com/lab
# 예상: HTTP/2 101 Switching Protocols  (또는 명시적 이유가 있는 4xx)
```

## 강화 체크리스트

- [x] HTTPS 전용 — HTTP 리스너는 HTTPS로 `301`함.
- [x] TLS 1.2+ (1.3 선호); 오래된 암호 비활성화.
- [x] HSTS (`Strict-Transport-Security`) — 혼합 콘텐츠 호출자가
      남아 있지 않다고 확신할 때, certbot `--hsts` 플래그에 내장.
- [x] Studio(포트 `8001`의 경로 `/`와 `/api/*`)를 신뢰할 수 있는
      네트워크로 제한하거나 인증 프록시 뒤에 둠.
- [x] Lab 경로(`/lab`)는 워커 박스에서만 도달 가능 — 모든 워커가
      NAT 뒤에 있다면 출발지 IP로 제한.
- [x] Cloudflare: Lab 경로에서 "Bot Fight Mode"를 끔(Python
      클라이언트로부터의 WS 핸드셰이크가 휴리스틱을 작동시킴).

## 함께 보기

- [배포 — Docker](deployment-docker.md) — 프록시 뒤에서 무엇이
  실행되는지.
- [배포 — systemd](deployment-systemd.md) — 네이티브 설치 대안.
- [Laboratory](laboratory.md) — Lab WebSocket이 무엇을
  운반하는지.
