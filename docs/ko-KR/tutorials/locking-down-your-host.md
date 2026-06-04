---
title: 호스트 보안 강화하기
summary: KohakuTerrarium 호스트에 단계별로 인증을 추가합니다 — "LAN의 누구나 쓸 수 있는" 상태에서 "가족은 로그인하고, 설정은 나만 바꿀 수 있는" 상태까지.
tags:
  - tutorials
  - auth
  - deployment
---

# 호스트 보안 강화하기

**문제:** `kt serve`를 실행하기 시작했더니 이제 LAN상의 누구나 `http://your-ip:8001`에 접속해 여러분의 LLM과 채팅할 수 있습니다(= 여러분의 API 키를 소진합니다).

**목표 상태:** 점점 강해지는 네 단계의 보안 강화가 있으며, 각 단계는 30초짜리 복사-붙여넣기면 됩니다. 자신의 상황에 맞는 단계를 고르면 됩니다.

**사전 준비:** `kt`가 설치되어 있고, 이미 `kt serve start`를 실행할 수 있어야 합니다.

레퍼런스 문서(네 계층 모델, 위협 모델, 암호화)만 원한다면 [인증](../guides/authentication.md)을 참고하세요. 이 튜토리얼은 이론을 건너뛰고 명령을 보여 줍니다.

---

## 단계 고르기

| 원하는 것 | 해당 단계 |
|---|---|
| 내 컴퓨터에서 데스크톱 앱 사용 — 설정도, 잔소리도 없이 | **단계 0** (기본값 — 아무것도 하지 않음) |
| 공유 비밀번호를 아는 사람만 접속 가능 | **단계 1** — 호스트 토큰 |
| 친구들이 채팅 / 호스트 사용은 가능하되, LLM 키 변경 + 패키지 설치는 나만 | **단계 2** — 관리자 비밀번호 |
| 가족 구성원 각자가 자신의 로그인 + 격리된 채팅 세션을 가짐 | **단계 3** — 멀티 사용자 |

각 단계는 이전 단계 위에 쌓입니다. 필요가 충족되는 지점에서 멈추면 됩니다.

---

## 단계 0 — 데스크톱 앱, 기본값으로 충분

**아무것도 하지 않습니다.** 데스크톱 앱은 `127.0.0.1`에 바인딩하므로, 네트워크상의 그 무엇도 도달할 수 없습니다. OS 사용자가 곧 신뢰 경계입니다.

테스트:

```bash
kt app                    # 데스크톱 창을 엽니다
# LAN상의 다른 머신에서:
curl http://YOUR_LAN_IP:8001/api/auth/capabilities
# → 연결 거부 (데스크톱은 LAN에 바인딩한 적이 없음)
```

언젠가 `kt serve --host 0.0.0.0`을 실행하기 시작한다면, 단계 1로 넘어가세요.

---

## 단계 1 — 호스트 토큰 (5분)

이제 호스트는 모든 API 호출에 `Authorization: Bearer <token>`을 요구합니다. 루프백(`127.0.0.1`)은 기본적으로 여전히 우회하므로, 데스크톱 앱은 토큰을 입력하지 않고도 계속 동작합니다.

### 1단계 — 토큰 생성

```bash
kt admin set-host-token
# host_token saved (length 64 chars).
# written to: /home/you/.kohakuterrarium/config.toml
```

이는 32개의 랜덤 바이트를 생성하여 `config.toml`의 `[auth] host_token`에 기록합니다.

### 2단계 — 서버 재시작

```bash
kt serve restart
# (아직 실행 중이 아니라면 그냥 kt serve start --host 0.0.0.0)
```

### 3단계 — 검증

다른 머신에서:

```bash
curl http://YOUR_LAN_IP:8001/api/version
# → 401 Unauthorized
```

올바른 토큰으로:

```bash
TOKEN=$(kt admin show-host-token --yes)
curl -H "Authorization: Bearer $TOKEN" http://YOUR_LAN_IP:8001/api/version
# → 200 OK
```

### 4단계 — 친구에게 토큰 전달

`$TOKEN`을 안전한 채널(Signal / 1Password 공유 / WhatsApp은 안 됨)로 공유하세요. 토큰을 가진 누구나 웹 프론트엔드나 `curl`을 통해 접속할 수 있습니다.

### 루프백 바이패스 비활성화 (리버스 프록시 뒤의 프로덕션)

nginx / Caddy 뒤에 있고 여러분의 "루프백" 트래픽이 실제로는 인터넷에서 프록시된 것이라면, `~/.kohakuterrarium/config.toml`을 편집하세요:

```toml
[auth]
host_token = "..."          # 이미 있음
loopback_bypass = false     # 이 줄을 추가
```

재시작하세요. 이제 `127.0.0.1`조차 토큰을 요구합니다.

### 토큰이 유출되면 회전

```bash
kt admin rotate-host-token   # 새 토큰을 생성
kt serve restart             # 기존 클라이언트는 끊기며, 새 토큰이 필요해짐
```

---

## 단계 2 — 관리자 비밀번호 (5분 추가)

호스트 토큰을 가진 친구들은 이제 채팅할 수 있지만 — 동시에 Models 페이지에서 "Save"를 눌러 여러분의 OpenAI 키를 소진할 수도 있습니다. 설정 변경을 위한 두 번째 비밀번호를 추가하세요.

### 1단계 — 관리자 토큰 생성

```bash
kt admin set-admin-token
# admin_token saved (length 64 chars).
```

서버를 재시작하세요.

### 2단계 — 이제 게이트되는 것

다음 라우트들은 `X-Admin-Token: <admin_token>` 없이는 거부됩니다:

- `POST /api/settings/keys` — LLM API 키 추가 / 변경
- `POST /api/settings/profiles` — LLM 모델 프로필
- `POST /api/settings/mcp` — MCP 서버 등록
- `POST /api/registry/install` — 패키지 설치
- `PUT /api/settings/config-files/{name}/content` — 원시 설정 편집

다음은 그것 없이도 계속 동작합니다(읽기 전용 / 채팅 / 세션은 영향받지 않음):

- `/api/auth/capabilities`, `/me`, `/sessions/*`, 채팅 WS 아래의 모든 것

### 3단계 — 검증

```bash
HOST=$(kt admin show-host-token --yes)
ADMIN=$(... set-admin-token 출력에서 저장)

# 키를 설정하려는 친구 → 401
curl -X POST http://localhost:8001/api/settings/keys \
  -H "Authorization: Bearer $HOST" \
  -H "Content-Type: application/json" \
  -d '{"provider":"openai","key":"sk-..."}'
# → 401 {"detail": {"error": "admin_required", ...}}

# 관리자 토큰을 가진 여러분 → 200
curl -X POST http://localhost:8001/api/settings/keys \
  -H "Authorization: Bearer $HOST" \
  -H "X-Admin-Token: $ADMIN" \
  -H "Content-Type: application/json" \
  -d '{"provider":"openai","key":"sk-..."}'
```

### 4단계 — 호스트 토큰은 공유, 관리자 토큰은 보관

친구에게 `$HOST`를 주세요. `$ADMIN`은 주지 마세요. 프론트엔드가 로그인을 요청하면 친구들은 호스트 토큰을 붙여 넣습니다. 그들이 설정을 편집하려 하면 UI가 회색으로 비활성화되고 (Vue 관리자 UI가 도입되면) 관리자 비밀번호를 요청합니다 — 그것은 여러분만 가지고 있습니다.

---

## 단계 3 — 멀티 사용자 (10분 추가)

이제 각 사람은 자신의 사용자명 + 비밀번호로 로그인합니다. 그들의 채팅 세션, 탭, UI 환경 설정은 각자의 계정으로 한정됩니다. 공유 리소스(LLM 키, 프로필, MCP 서버, 설치된 패키지)는 관리자가 한 번 관리하므로 공유 상태로 유지됩니다.

### 1단계 — config.toml 편집

```toml
[auth]
host_token = "..."              # 이미 설정됨
admin_token = "..."             # 이미 설정됨
multi_user = "required"         # ← 신규
registration = "invite_only"    # ← 신규 (또는 "admin_only" / "open")
loopback_bypass = false         # 프록시 뒤라면 끄기
```

서버를 재시작하세요.

### 2단계 — 첫 관리자 사용자 생성

```bash
kt admin users add operator --role admin
# Password: ************
# Confirm password: ************
# user created: id=1 username=operator role=admin
```

이는 `~/.kohakuterrarium/auth.db`(sqlite, bcrypt 해시)에 기록합니다.

### 3단계 — 가족 구성원 초대

사람마다 하나씩 초대 토큰을 생성합니다:

```bash
kt admin invitations create --role user --expires-in-hours 168
# invitation created (id=1, role=user):
#   token: 9f3a8b7e2c1d4f5a6b9c8e7d2f1a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a
#   expires_at: 2026-05-29T12:00:00+00:00
```

각 토큰을 안전한 채널로 전송하세요. 각 토큰은 일회용이며, 선택적으로 시간 제한을 둘 수 있습니다.

### 4단계 — 가족 구성원 등록

각 사람은 자신의 초대 토큰으로 한 번 POST 합니다:

```bash
curl -X POST http://YOUR_HOST:8001/api/auth/register \
  -H "Authorization: Bearer $HOST" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "alice",
    "password": "their-chosen-password",
    "invitation_token": "9f3a8b..."
  }'
```

응답은 세션 쿠키를 설정하고 사용자 정보를 반환합니다. 그 이후로는 사용자명 + 비밀번호로 로그인합니다:

```bash
curl -X POST http://YOUR_HOST:8001/api/auth/login \
  -H "Authorization: Bearer $HOST" \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"their-chosen-password"}' \
  -c alice-cookies.txt
```

### 5단계 — 격리 검증

각 사용자는 자신만의 디스크 영역을 갖습니다:

```
~/.kohakuterrarium/
├── auth.db
├── api_keys.yaml           # 공유 — 관리자가 보고 + 관리
├── llm_profiles.yaml       # 공유
├── mcp_servers.yaml        # 공유
└── users/
    ├── 1/                  # operator
    │   ├── ui_prefs.json
    │   └── sessions/
    │       └── *.kohakutr  # operator 의 채팅
    └── 2/                  # alice
        ├── ui_prefs.json
        └── sessions/
            └── *.kohakutr  # alice 의 채팅 — operator 는 볼 수 없음
```

### 기존 세션을 내 사용자 네임스페이스로 마이그레이션

호스트를 단일 사용자로 써 왔고 기존 채팅을 새 계정 아래에 그대로 유지하고 싶다면:

```bash
kt admin migrate --from-shared-state --to-user operator --dry-run
# (무엇이 이동될지 표시; 안전 — 변경 없음)

kt admin migrate --from-shared-state --to-user operator
# <config_dir>/ui_prefs.json + <config_dir>/sessions/*.kohakutr 을
# users/<operator-id>/ 로 이동
```

다른 사용자가 호스트를 사용하기 시작하기 전에 이를 한 번 실행하세요 — 그래야 그들의 빈 네임스페이스에 여러분의 데이터가 실수로 채워지지 않습니다.

---

## 일반적인 작업

### 사용자 비활성화 (예: 그 집 아이가 비밀번호를 알아냄)

```bash
kt admin users disable alice
# user 'alice' disabled
#   (dropped 2 active session(s))
```

그들의 세션은 즉시 무효화됩니다. `kt admin users enable alice`로 다시 활성화할 때까지 이후 로그인은 실패합니다.

### 사용자 삭제

```bash
kt admin users delete alice --yes
# user 'alice' deleted (id=2).
# note: per-user dir users/2/ kept (rm -rf to discard the user's sessions / prefs).
```

디스크 디렉터리는 의도적으로 삭제되지 **않습니다** — 그들의 데이터를 없애고 싶다면 직접 `rm -rf` 하세요.

### 관리자 승격 / 강등

```bash
kt admin users grant alice    # alice → admin
kt admin users demote alice   # alice → user
```

CLI는 마지막으로 남은 활성 관리자를 강등 / 비활성화하는 것을 거부하므로, 스스로 잠겨 나가는 일은 없습니다.

### 호스트에 누가 있는지 목록 보기

```bash
kt admin users list
# ID    USERNAME                  ROLE      ACTIVE    LAST_LOGIN
# ----------------------------------------------------------------------
# 1     operator                  admin     yes       2026-05-22T14:32:01+00:00
# 2     alice                     user      yes       2026-05-22T13:50:11+00:00
# 3     bob                       user      no        -
```

### 비밀번호 재설정 (관리자)

"reset" 동사는 없습니다 — 관리자는 API를 통해 사용자를 다시 발급합니다:

```bash
# kt admin 에는 아직 password-reset 가 없습니다. 당장은 관리자가
# 자신의 세션으로 auth API 를 직접 사용합니다:
curl -X PATCH http://localhost:8001/api/auth/users/2 \
  -H "Authorization: Bearer $HOST" \
  -H "X-Admin-Token: $ADMIN" \
  -c admin-cookies.txt \
  -b admin-cookies.txt \
  -d '{"is_active": false}'
# 그런 다음 삭제 + 재생성하거나, 향후의 kt admin users reset-password 를 기다리세요.
```

`kt admin users reset-password` 동사는 로드맵에 있습니다.

---

## 배포 형태별 레시피

위의 네 단계는 동일한 논리적 설정입니다. 토큰을 프로비저닝하는 방법이 배포 형태별로 다를 뿐입니다.

### Docker compose — 파일을 통한 시크릿

```yaml
services:
  kohakuterrarium:
    image: ghcr.io/kohaku-lab/kohakuterrarium:latest
    environment:
      KT_AUTH_HOST_TOKEN_FILE: /run/secrets/host_token
      KT_AUTH_ADMIN_TOKEN_FILE: /run/secrets/admin_token
      KT_AUTH_MULTI_USER: "required"
      KT_AUTH_REGISTRATION: "invite_only"
      KT_AUTH_LOOPBACK_BYPASS: "0"
    secrets:
      - host_token
      - admin_token
    volumes:
      - kt-config:/root/.kohakuterrarium
    ports:
      - "127.0.0.1:8001:8001"   # TLS 를 위해 앞단에 리버스 프록시
secrets:
  host_token:  { file: ./secrets/host_token }
  admin_token: { file: ./secrets/admin_token }
volumes:
  kt-config:
```

시크릿 파일을 한 번 프로비저닝합니다:

```bash
mkdir -p secrets
python -c "import secrets;print(secrets.token_hex(32))" > secrets/host_token
python -c "import secrets;print(secrets.token_hex(32))" > secrets/admin_token
chmod 600 secrets/*
docker compose up -d
docker compose exec kohakuterrarium kt admin users add operator --role admin
```

전체 Compose 예제는 [배포 — Docker](../guides/deployment-docker.md)를 참고하세요.

### systemd — `LoadCredential=`을 통한 시크릿

```bash
sudo mkdir -p /etc/systemd/system/kohakuterrarium-host.service.d
sudo cp packaging/systemd/auth-secrets.example.conf \
    /etc/systemd/system/kohakuterrarium-host.service.d/auth.conf

sudo mkdir -p /etc/kohakuterrarium/credentials
python -c "import secrets;print(secrets.token_hex(32))" | \
    sudo install -m 0400 /dev/stdin /etc/kohakuterrarium/credentials/host_token
python -c "import secrets;print(secrets.token_hex(32))" | \
    sudo install -m 0400 /dev/stdin /etc/kohakuterrarium/credentials/admin_token

sudo systemctl daemon-reload
sudo systemctl restart kohakuterrarium-host

sudo -u kohakuterrarium-host kt admin users add operator --role admin
```

이 드롭인은 `LoadCredential=`을 사용하므로 시크릿이 `/proc/<pid>/environ`에 절대 나타나지 않습니다. [배포 — systemd](../guides/deployment-systemd.md)를 참고하세요.

---

## 치트 시트

### 환경 변수 재정의 (우선순위 최상위, config.toml을 재정의)

```bash
export KT_AUTH_HOST_TOKEN="..."           # 또는 KT_AUTH_HOST_TOKEN_FILE=/path
export KT_AUTH_ADMIN_TOKEN="..."          # 또는 KT_AUTH_ADMIN_TOKEN_FILE=/path
export KT_AUTH_MULTI_USER=required        # off | optional | required
export KT_AUTH_REGISTRATION=invite_only   # open | invite_only | admin_only
export KT_AUTH_LOOPBACK_BYPASS=0          # 0 = 항상 토큰 요구
```

### 프론트엔드가 보내는 것

| 와이어 형태 | 담는 것 |
|---|---|
| `Authorization: Bearer <host_token>` | L1 (호스트 토큰) |
| `Cookie: kt_session=<id>` | L4 (사용자 세션, HTTP 라우트) |
| `Authorization: Bearer <api_token>` | L4 (사용자 API 토큰, CLI / 모바일) |
| `X-Admin-Token: <admin_token>` | L3 (관리자 작업) |
| WS `Sec-WebSocket-Protocol: kt-token.<host_token>` | WebSocket 상의 L1 |
| WS `?token=<host_token>` (대체 수단) | WebSocket 상의 L1 (로그에 노출됨) |

### 무엇이 켜져 있는지 탐지 (인증 불필요)

```bash
curl http://YOUR_HOST:8001/api/auth/capabilities
```

각 계층의 켜짐 플래그를 반환합니다 — 셸 스크립트와 프론트엔드의 연결 상태 머신에 유용합니다.

---

## 무엇이 잘못될 수 있는가

| 증상 | 원인 | 해결 |
|---|---|---|
| 모든 호출에서 `401 unauthorized` | 잘못되었거나 누락된 호스트 토큰 | `kt admin show-host-token --yes`를 다시 실행하고 헤더를 재확인 |
| 설정 저장 시 `401 admin_required` | L3 켜짐, `X-Admin-Token` 없음 | 관리자 토큰 헤더를 추가 |
| 인증을 토글한 뒤 브라우저가 끝없이 재연결 | localStorage의 토큰이 새 설정과 불일치 | 브라우저 저장소를 비우거나 토큰을 다시 붙여 넣기 |
| `/me`에서 `multi_user_disabled` | L4가 꺼짐; `/me`는 의미 없음 | L4를 켜거나 `/me` 호출을 중단 |
| 등록 시 `invitation_invalid` | 토큰이 이미 사용되었거나 만료됨 | 새 초대를 생성 |
| `kt admin set-host-token`이 "TOML shape ... cannot preserve"로 실패 | `config.toml`에 최상위 스칼라나 중첩 테이블이 있음 | 떠도는 최상위 키를 `[section]` 안으로 옮기기 |
| 관리자에서 스스로 잠겨 나옴 | 유일한 관리자를 강등함 | 아무 셸에서나 `kt admin users grant <name>` — 오프라인에서도 동작 |

---

## 다음 단계

- Vue 프론트엔드는 아직 인증 UI를 출시하지 않았습니다([로드맵](../../../plans/1.5.0-roadmap/03-frontend-backend-connection/README.md)의 단계 H–K). 그때까지는 `curl` + 쿠키를 사용하거나, `Authorization: Bearer`를 통한 API 토큰을 사용합니다. 백엔드는 안정적이며 준비되어 있습니다.
- 호스트 간 세션 가져오기 / 내보내기, 비밀번호 재설정, 2FA — 모두 1.6+로 연기되었습니다.

아키텍처 / 위협 모델 / 왜 이렇게 동작하는지에 대한 읽을거리는 [인증 가이드](../guides/authentication.md)를 참고하세요.
