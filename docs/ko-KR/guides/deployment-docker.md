---
title: 배포 — Docker
summary: KohakuTerrarium을 실행하는 세 가지 Docker compose 패턴 — AIO, 호스트 + 동일 머신 워커, 분산 호스트 / 워커.
tags:
  - guides
  - deployment
  - docker
---

# 배포 — Docker

KohakuTerrarium은 GHCR에 세 가지 1차 Docker 이미지를 제공합니다:

| 이미지 | 목적 | 포트 |
|---|---|---|
| `ghcr.io/kohaku-lab/kohakuterrarium` | **AIO** — 랩 호스트 + 임베디드 워커를 한 컨테이너에 | `8001`(HTTP), `8100`(Lab WS) |
| `ghcr.io/kohaku-lab/kohakuterrarium-host` | 랩 호스트만 (Studio + Web UI) | `8001`, `8100` |
| `ghcr.io/kohaku-lab/kohakuterrarium-client` | 워커만 (호스트로 바깥 연결) | (아웃바운드 전용) |

세 이미지 모두 릴리스 워크플로의 OIDC 아이덴티티를 사용해 cosign 키리스 방식으로 서명됩니다. 검증:

```bash
cosign verify ghcr.io/kohaku-lab/kohakuterrarium:1.5.0 \
  --certificate-identity-regexp 'https://github.com/Kohaku-Lab/KohakuTerrarium/.github/workflows/release.yml@.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

아래에서 참조하는 compose 파일은 소스 트리의 `examples/deployment/` 아래에 제공됩니다 — 자신의 형태에 가장 가까운 것을 복사해 편집하세요.

## 형태 1 — AIO (단일 컨테이너)

가능한 가장 작은 배포입니다. 컨테이너 하나; 호스트 + 워커 하나가 같은 Python 인터프리터를 공유합니다. 모든 것이 단일 볼륨에 영속됩니다.

```yaml
# examples/deployment/compose-all.yml
services:
  kt:
    image: ghcr.io/kohaku-lab/kohakuterrarium:1.5.0
    ports:
      - "8001:8001"   # Studio 웹 UI + API
      - "8100:8100"   # Lab — 선택 사항, 외부 워커에만 필요
    environment:
      # 생략하면 엔트리포인트가 하나 생성해 stderr에 로깅합니다.
      KT_HOST_TOKEN: "${KT_HOST_TOKEN:-}"
    volumes:
      - kt-data:/home/kt/.kohakuterrarium

volumes:
  kt-data: {}
```

시작:

```bash
docker compose -f examples/deployment/compose-all.yml up -d
docker compose -f examples/deployment/compose-all.yml logs -f kt
```

첫 로그 라인에 생성된 토큰이 표시됩니다(또는 사용자의 환경 변수를 그대로 출력):

```
[kt-aio] Lab token: 8a3f7c…
[kt-aio] To attach external workers: KT_HOST_URL=ws://<this-host>:8100 KT_HOST_TOKEN=8a3f7c…
```

`http://localhost:8001`을 방문하세요 — Studio UI에 `local-1`이라는 이름의 연결된 워커 하나가 보입니다.

### AIO를 언제 사용하나

- 단일 머신 개발/스테이징 — 클러스터 계획이 필요 없음.
- 한 컨테이너로 배포할 수 있는 자족형 어플라이언스.
- 데모: `docker run` 한 번이 전부.

### 한계

- 컨테이너 하나의 CPU / 메모리가 허용하는 범위를 넘어 스케일할 수 없습니다.
- 임베디드 워커는 호스트 컨테이너의 파일 시스템과 자격 증명 저장소를 공유합니다 — 워커별 격리가 없습니다.

## 형태 2 — 같은 머신의 호스트 + N개 워커

격리된 워커 프로세스(워커별 LLM 자격 증명, 워커별 컴퓨트)를 원하지만 별도 머신에 둘 필요는 없을 때입니다. 공유 토큰이 `docker inspect`에 절대 나타나지 않도록 Docker 시크릿을 사용하세요.

```yaml
# examples/deployment/compose-host-clients.yml — 축약
services:
  host:
    image: ghcr.io/kohaku-lab/kohakuterrarium-host:1.5.0
    ports: ["8001:8001"]
    secrets: [kt_host_token]
    environment:
      KT_HOST_TOKEN_FILE: /run/secrets/kt_host_token
    volumes:
      - kt-host-data:/home/kt/.kohakuterrarium
    healthcheck:
      test: ["CMD", "wget", "-q", "-O-", "http://127.0.0.1:8001/readyz"]
      interval: 10s
      timeout: 3s
      retries: 5

  worker-a:
    image: ghcr.io/kohaku-lab/kohakuterrarium-client:1.5.0
    depends_on:
      host: { condition: service_healthy }
    secrets: [kt_host_token]
    environment:
      KT_HOST_URL: ws://host:8100
      KT_HOST_TOKEN_FILE: /run/secrets/kt_host_token
      KT_CLIENT_NAME: worker-a
    volumes:
      - kt-worker-a-data:/home/kt/.kohakuterrarium

  worker-b:
    image: ghcr.io/kohaku-lab/kohakuterrarium-client:1.5.0
    depends_on:
      host: { condition: service_healthy }
    secrets: [kt_host_token]
    environment:
      KT_HOST_URL: ws://host:8100
      KT_HOST_TOKEN_FILE: /run/secrets/kt_host_token
      KT_CLIENT_NAME: worker-b
    volumes:
      - kt-worker-b-data:/home/kt/.kohakuterrarium

secrets:
  kt_host_token:
    file: ./secrets/kt_host_token
```

토큰을 한 번 생성한 뒤 스택을 시작하세요:

```bash
mkdir -p secrets
openssl rand -hex 24 > secrets/kt_host_token
chmod 600 secrets/kt_host_token
docker compose -f examples/deployment/compose-host-clients.yml up -d
```

### 두 워커가 통신할 수 있는 이유

두 워커 모두 `KT_HOST_URL`을 **서비스 이름** `host`로 가리키며, 이는 Docker의 임베디드 DNS가 compose 네트워크 안에서 해석합니다. 워커 자체를 위해서는 host 서비스에서 포트를 게시할 필요가 없습니다 — Studio UI만 포트 `8001`을 게시합니다.

### 스케일링

`KT_CLIENT_NAME`과 명명된 볼륨을 각자 갖는 `worker-c` / `worker-d` 블록을 추가하세요. 각 워커는 자신의 `~/.kohakuterrarium/`을 갖기 때문에 LLM 프로필과 API 키가 워커마다 다를 수 있습니다.

## 형태 3 — 분산: 엣지 VPS의 호스트, 가정용 머신의 워커

안정적인 공인 주소를 가진 작은 VPS에서 호스트를 실행하고, GPU / API 쿼터가 있는 머신이라면 무엇에서든 워커를 실행하세요. Lab WebSocket이 워커가 필요로 하는 유일한 링크입니다.

### 호스트 쪽 (엣지 VPS)

```yaml
# examples/deployment/compose-distributed-host.yml
services:
  host:
    image: ghcr.io/kohaku-lab/kohakuterrarium-host:1.5.0
    ports:
      - "127.0.0.1:8001:8001"  # 루프백에 바인드; nginx가 앞에 위치
    environment:
      # 외부 워커가 도달할 수 있도록 Lab WS를 모든 인터페이스에 바인드합니다.
      # nginx가 앞에서 TLS를 종단합니다(deployment-reverse-proxy 가이드 참고).
      KT_LAB_BIND: 0.0.0.0:8100
      KT_HOST_TOKEN_FILE: /run/secrets/kt_host_token
    secrets: [kt_host_token]
    volumes:
      - kt-host-data:/home/kt/.kohakuterrarium
secrets:
  kt_host_token:
    file: ./secrets/kt_host_token
```

TLS를 위해 포트 `8001` / `8100` 앞에 nginx(또는 Cloudflare Tunnel)를 두세요. [리버스 프록시 가이드](deployment-reverse-proxy.md)가 nginx 설정을 전부 다룹니다.

### 워커 쪽 (가정용 머신)

```yaml
# examples/deployment/compose-distributed-client.yml
services:
  worker:
    image: ghcr.io/kohaku-lab/kohakuterrarium-client:1.5.0
    environment:
      KT_HOST_URL: wss://kt-host.example.com/lab
      KT_HOST_TOKEN: "${KT_HOST_TOKEN}"  # 호스트의 토큰을 붙여 넣기
      KT_CLIENT_NAME: home-gpu-1
    volumes:
      - kt-worker-home-data:/home/kt/.kohakuterrarium
```

공용 인터넷을 가로질러서는 `wss://`(TLS-WebSocket)가 필수입니다 — 공유 토큰은 워커를 인증하지만 채널을 암호화하지는 않습니다.

## 헬스 프로브

모든 이미지는 HTTP 포트에 `/healthz`와 `/readyz`를 노출합니다. 다음 용도로 사용하세요:

- Docker `HEALTHCHECK`(공식 Dockerfile에 이미 연결됨).
- Kubernetes liveness / readiness 프로브.
- 리버스 프록시 업스트림 헬스 체크(롤링 재시작 중 nginx가 트래픽을 거두도록).

`/healthz`는 "프로세스가 떠 있음"입니다. `/readyz`는 "랩 전송 계층이 바인드되어 클라이언트를 받고 있음"입니다 — 로드 밸런서 로테이션에 사용하세요.

## 영속 상태

각 컨테이너는 쓰기 가능한 `/home/kt/.kohakuterrarium` 볼륨을 기대합니다. 그 디렉터리에는 다음이 들어 있습니다:

- LLM 프로필 + API 키 (`api_keys.yaml`, `llm_profiles.json`)
- MCP 서버 등록 (`mcp_servers.yaml`)
- Codex OAuth 토큰 (`codex-auth.json`)
- 세션 스토어 (`sessions/*.kohakutr`)
- 호스트가 생성한 토큰 (`host-token`)

이 볼륨을 프로덕션 데이터베이스 디렉터리처럼 다루세요. 백업하고, 위협 모델이 요구한다면 저장 시 암호화하며, 호스트 간에 공유하지 마세요.

## 업그레이드

프로덕션에서는 `:latest`가 아니라 버전 태그를 고정하세요(`:1.5.0`). 호환성을 깨는 변경에 대해 릴리스 노트를 읽은 뒤:

```bash
docker compose pull
docker compose up -d
```

Compose는 각 서비스를 한 번에 하나씩 다시 만듭니다. readiness 헬스 체크가 연결되어 있으면, 워커가 다시 연결되기 전에 호스트가 완전히 부팅됩니다.

## API 잠그기 — `[auth]` 설정

어떤 compose 형태든 Docker 시크릿을 통해 네 계층 auth 설정을 추가하면 멀티 유저 / 잠긴 호스트가 됩니다. 실제 예시:

```yaml
# examples/deployment/compose-host-auth.yml — 축약
services:
  kohakuterrarium:
    image: ghcr.io/kohaku-lab/kohakuterrarium:1.5.0
    environment:
      KT_AUTH_HOST_TOKEN_FILE: /run/secrets/host_token
      KT_AUTH_ADMIN_TOKEN_FILE: /run/secrets/admin_token
      KT_AUTH_MULTI_USER: "required"
      KT_AUTH_REGISTRATION: "invite_only"
      KT_AUTH_LOOPBACK_BYPASS: "0"   # 앞단에 프록시; 루프백 ≠ 신뢰
    secrets:
      - host_token
      - admin_token
    volumes:
      - kt-config:/root/.kohakuterrarium
    ports:
      - "127.0.0.1:8001:8001"        # localhost에 바인드; 앞에 Caddy
    restart: unless-stopped

secrets:
  host_token:  { file: ./secrets/host_token }
  admin_token: { file: ./secrets/admin_token }

volumes:
  kt-config:
```

스택을 띄우기 전에 호스트에서 시크릿 파일을 생성하세요:

```bash
mkdir -p secrets
python -c "import secrets;print(secrets.token_hex(32))" > secrets/host_token
python -c "import secrets;print(secrets.token_hex(32))" > secrets/admin_token
chmod 600 secrets/*
```

컨테이너 안에서 ``kt admin users add operator --role admin``은 ``kt-config`` 볼륨의 공유 ``auth.db``에 대해 첫 사용자를 만듭니다.

전체 네 계층 모델, 모든 CLI 동사(``kt admin set-host-token`` / ``set-admin-token`` / ``invitations create`` / 등), 그리고 프론트엔드의 연결 상태 머신이 무엇이 활성화되어 있는지 어떻게 발견하는지는 [인증](authentication.md)을 참고하세요.

## 문제 해결

- **워커가 계속 `unreachable`** (`/api/nodes`에서) → 워커 컨테이너 로그에서 `lab-client: missing required configuration`(토큰 없음) 또는 `connection refused`(잘못된 `KT_HOST_URL`)를 확인하세요.
- **호스트 로그에 `auth_failed`가 반복 표시됨** → 워커 토큰이 호스트의 것과 어긋났습니다. 다시 생성하고, 파일 시크릿을 다시 배포하세요.
- **`/healthz`는 200을 반환하지만 `/readyz`는 503을 반환** → 호스트가 아직 Lab 전송 계층을 부팅 중입니다. 기다리거나 호스트 로그를 확인하세요.
- **브라우저가 모든 요청에 401을 봄** → ``host_token``이 설정되어 있지만 ``loopback_bypass = false``이면서 브라우저가 루프백이 아닌 오리진에 있습니다. ``Authorization: Bearer``를 통해 토큰을 제공하세요(L2가 활성화되면 프론트엔드의 연결 상태 머신이 이를 요청합니다).

## 함께 보기

- [인증](authentication.md) — 네 계층 auth 모델 + ``kt admin`` 운영자 표면.
- [배포 — systemd](deployment-systemd.md) — 같은 형태들, 컨테이너 없이.
- [배포 — 리버스 프록시](deployment-reverse-proxy.md) — 분산 형태를 위한 TLS 종단.
- [Laboratory](laboratory.md) — 랩 호스트 / 랩 클라이언트 역할이 개념적으로 실제 무엇인지.
