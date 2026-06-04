---
title: 인증
summary: 네 가지 선택적 인증 계층 — 호스트 토큰, 관리자 비밀번호, 사용자 계정 — 이 API 서버 경계에 쌓입니다. 배포 형태별로 설정하며, 기본값은 모두 꺼짐(현재 동작)입니다.
tags:
  - guides
  - deployment
  - authentication
---

# 인증

KohakuTerrarium은 기본적으로 인증 없이 실행됩니다 — OS 사용자가 곧 신뢰 경계가 되는 루프백상의 데스크톱 앱에 안성맞춤입니다.
그 외의 모든 경우(LAN 호스트, 가족용 서버, 인터넷에 노출된 배포)를 위해 네 가지 선택적 인증(authentication) 계층(layer)이 API 서버에 쌓입니다.
각 계층은 ``[auth]`` 설정 섹션을 통해 옵트인 방식으로 켜며, 기본값은 단일 사용자 오픈 호스트 동작을 유지합니다.

## 네 가지 계층

| 계층 | 게이트 | 사용 시점 |
|---|---|---|
| **L1** 호스트 선택 | 프론트엔드 전용 — 앱이 어느 백엔드와 통신할지 | 항상 (번들 앱에 내장됨) |
| **L2** 호스트 토큰 | "이 클라이언트가 호스트에 접근할 수 있는가?" | LAN / 인터넷에 노출된 호스트 |
| **L3** 관리자 토큰 | "이 호출자가 호스트 설정을 변경할 수 있는가?" | 가족 구성원이 설정 권한 없이 호스트를 사용하길 원할 때 |
| **L4** 사용자 계정 | "이 요청은 누구의 세션 / UI 환경 설정으로 한정되는가?" | 멀티 사용자 공유 호스트 |

계층은 조합됩니다. 설정이 잠긴 멀티 사용자 가족용 서버는 L2 + L3 + L4를 켜고,
단일 사용자 LAN 호스트는 L2만 켜며, 기본 데스크톱은 아무것도 켜지 않습니다.

## 아키텍처 불변식

인증은 전적으로 API 서버 경계(``api/auth/``)에 존재합니다.
엔진, Studio, 테라리움 런타임, 세션 스토어는 사용자, 토큰, 호스트에 대해 **전혀** 알지 못합니다.
L4가 켜지면, 사용자별 격리는 인증된 각 요청을 엔진 풀(engine pool)을 통해
사용자별 ``Terrarium`` 엔진으로 라우팅하여 강제됩니다 — 엔진 자체는 단일 테넌트로 유지됩니다.

이는 곧 CLI(``kt run``, ``kt list``, ``kt resume``)와 임베디드 TUI가 모든 인증 모드에서
변경 없이 동작한다는 뜻입니다. 오직 FastAPI 서버만이 다중화를 수행합니다.

## 설정

모든 항목은 ``<config_dir>/config.toml``의 ``[auth]`` 아래에 들어갑니다:

```toml
[auth]
host_token = ""                   # 비어 있으면 꺼짐
admin_token = ""                  # 비어 있으면 꺼짐
multi_user = "off"                # off | optional | required
registration = "admin_only"       # open | invite_only | admin_only
loopback_bypass = true            # 127.0.0.1 은 L2 만 건너뜀
session_expire_hours = 168        # 7일
session_idle_minutes = 0          # 0 = 유휴 만료 없음
bcrypt_rounds = 12                # 비밀번호 해시 비용 계수
```

환경 변수 재정의(우선순위 최상위):

| 환경 변수 | 의미 |
|---|---|
| ``KT_AUTH_HOST_TOKEN`` | L2 토큰 (인라인) |
| ``KT_AUTH_HOST_TOKEN_FILE`` | 파일에서 읽는 L2 토큰 (Docker / systemd 시크릿) |
| ``KT_AUTH_ADMIN_TOKEN`` | L3 토큰 (인라인) |
| ``KT_AUTH_ADMIN_TOKEN_FILE`` | 파일에서 읽는 L3 토큰 |
| ``KT_AUTH_MULTI_USER`` | ``off`` / ``optional`` / ``required`` |
| ``KT_AUTH_REGISTRATION`` | ``open`` / ``invite_only`` / ``admin_only`` |
| ``KT_AUTH_LOOPBACK_BYPASS`` | ``0`` / ``1`` |

``*_FILE`` 변형은 시크릿이 Docker ``secrets:`` 마운트나 systemd ``LoadCredential=``
지시문을 통해 전달되도록 존재합니다 — 이 값들은 ``/proc/<pid>/environ``에 절대 나타나지 않습니다.

## 호스트가 무엇을 켰는지 알아내기

```
GET /api/auth/capabilities                   (인증 불필요)
```

프론트엔드는 무엇을 입력 요청할지 알기 위해 다른 어떤 API 호출보다 먼저 이 엔드포인트를 호출합니다.
응답에는 시크릿이 담기지 않습니다 — 오직 켜진 플래그 + 모드 메타데이터만 담깁니다:

```json
{
  "schema": 1,
  "auth": {
    "host_token":  { "enabled": true,  "loopback_bypass": true },
    "admin_token": { "enabled": true },
    "multi_user":  { "enabled": true,  "mode": "required",
                      "registration": "invite_only" }
  }
}
```

## 계층 2 — 호스트 토큰

하나의 공유 시크릿이 모든 ``/api/*`` 및 ``/ws/*`` 요청을 게이트합니다.

```bash
# 새 host_token 을 생성 + 저장.
kt admin set-host-token
# 기존 토큰을 회전 (동일한 효과; 별칭):
kt admin rotate-host-token
```

토큰은 ``<config_dir>/config.toml``에 저장됩니다. 클라이언트는 다음과 같이 제시합니다:

- HTTP: ``Authorization: Bearer <token>``
- WebSocket: ``Sec-WebSocket-Protocol: kt-token.<token>`` (권장,
  프록시 로그에 새지 않음) **또는** ``?token=<token>`` 쿼리
  문자열 (curl 친화적 대체 수단).

**루프백 바이패스.** ``127.0.0.1`` / ``::1``에서 온 요청은 기본적으로
L2를 건너뜁니다(``loopback_bypass = true``). 이는 데스크톱 앱을
마찰 없이 유지합니다 — 앱이 자신의 번들 호스트와 통신하는 데 토큰을 알 필요가 없습니다.
리버스 프록시 뒤의 프로덕션 배포에서는 비활성화하세요:

```toml
[auth]
host_token = "..."
loopback_bypass = false
```

**CORS 프리플라이트.** ``OPTIONS`` 요청은 L2를 무조건 통과하므로,
교차 출처 브라우저가 실제(인증된) 요청을 보내기 전에 프리플라이트를 완료할 수 있습니다.

## 계층 3 — 관리자 토큰

두 번째 공유 시크릿이 **설정을 변경하는 라우트만** 게이트합니다 —
LLM 키 추가, MCP 서버 등록, 패키지 설치, 모델 / 프로필 편집.
읽기 접근과 채팅 사용은 게이트되지 않습니다.

```bash
kt admin set-admin-token
```

클라이언트는 해당 라우트에서 ``X-Admin-Token: <token>``으로 제시합니다.
L3에서 반환되는 401에는 ``X-Auth-Required: admin``이 담겨 있어,
프론트엔드가 "관리자 비밀번호 필요"와 "로그인 필요"를 구별할 수 있습니다.

이것이 **가족용 서버** 패턴입니다: 호스트 토큰을 가진 누구나 채팅 / 설정 읽기가 가능하고,
관리자 토큰을 가진 운영자만 LLM 프로필을 변경하거나 패키지를 설치할 수 있습니다.

## 계층 4 — 사용자 계정

격리된 세션, UI 환경 설정, API 토큰을 갖춘 사용자별 계정입니다.

```toml
[auth]
multi_user = "required"           # 모든 /api/* 에서 로그인 요구
registration = "invite_only"
```

세 가지 등록 모드:

| 모드 | 자가 등록 | 신규 사용자 출처 |
|---|---|---|
| ``open`` | 가능 | ``POST /api/auth/register`` (누구나) |
| ``invite_only`` | 토큰이 있으면 가능 | 관리자가 ``kt admin invitations create``로 일회성 초대를 생성 |
| ``admin_only`` | 불가능 | 관리자가 ``kt admin users add <username>``을 실행 |

**인증 형태:**

- **웹 (동일 출처)**: ``POST /api/auth/login``이 ``HttpOnly`` +
  ``SameSite=Lax`` 쿠키를 설정합니다. 브라우저는 이후 모든 요청에 이를 전송합니다.
- **번들 앱 / CLI / 교차 출처 웹**: ``POST /api/auth/tokens``가
  장기 사용 API 토큰을 생성합니다(생성 시 한 번만 표시됨). 클라이언트는
  이를 ``Authorization: Bearer <token>``으로 제시합니다.

**사용자별 데이터 레이아웃:**

```
<config_dir>/
├── auth.db
├── api_keys.yaml          # 공유 — 관리자 관리
├── llm_profiles.yaml      # 공유 — 관리자 관리
├── mcp_servers.yaml       # 공유 — 관리자 관리
└── users/
    └── <user_id>/
        ├── ui_prefs.json
        └── sessions/
            └── <session-name>.kohakutr
```

LLM 키, 프로필, MCP 서버는 **공유**됩니다(관리자가 한 번 관리).
세션과 UI 환경 설정은 **사용자별**입니다.

## 부트스트랩 레시피

새 가족용 서버의 경우:

```bash
# 1. 인증 시크릿 생성.
kt admin set-host-token
kt admin set-admin-token

# 2. <config_dir>/config.toml 을 편집하여 multi_user + registration 설정:
#    [auth]
#    multi_user = "required"
#    registration = "invite_only"

# 3. 첫 관리자 사용자 생성 (대화형 비밀번호 입력).
kt admin users add operator --role admin

# 4. 가족 구성원을 위한 초대 생성.
kt admin invitations create --role user --expires-in-hours 168

# 5. 서버 시작.
kt serve start --host 0.0.0.0
```

각 가족 구성원은 원하는 경로를 통해 초대 토큰을 받습니다.
이들은 해당 토큰으로 ``POST /api/auth/register``를 호출하여 계정을 생성합니다.

## 기존 단일 사용자 호스트를 멀티 사용자로 마이그레이션

단일 사용자 모드로 사용해 온 호스트에서 L4를 켜면,
기존 ``ui_prefs.json``과 ``sessions/``는 자동으로 이동되지 **않습니다**.
명시적으로 소유권을 주장하세요:

```bash
# 공유 상태의 UI 환경 설정 + .kohakutr 세션을 한 사용자의 네임스페이스로 이동.
kt admin migrate --from-shared-state --to-user operator
```

이는 의도된 동작입니다 — 멀티 사용자 업그레이드 시 자동 마이그레이션은
다른 사람의 세션을 잘못된 네임스페이스로 옮길 수 있기 때문입니다.

## 암호화

| 용도 | 프리미티브 |
|---|---|
| 비밀번호 해싱 | bcrypt (비용 계수 설정 가능; 기본값 12) |
| API 토큰 해싱 | SHA3-512 (단방향, 빠른 조회) |
| 세션 ID 생성 | ``secrets.token_urlsafe(32)`` (256비트) |
| 토큰 / 관리자 비교 | ``secrets.compare_digest`` (상수 시간) |

API 토큰과 초대는 CSPRNG로 생성되어 해시된 상태로 저장됩니다 —
DB가 유출되어도 재생될 수 없습니다.

## 위협 모델

| 위협 | 방어 수단 |
|---|---|
| LAN 이웃이 포트를 스캔하여 API를 호출 | L2 |
| 룸메이트가 공유 호스트를 사용해 당신의 LLM 프로필을 바꿈 | L3 또는 L4 |
| 두 가족 구성원의 채팅 기록이 서로 섞임 | L4 |
| URL의 토큰이 referer / 프록시 로그를 통해 유출 | WS 서브 프로토콜 인증 |

인증이 **방어하지 않는** 것:

- ``<config_dir>/``에 셸 접근 권한이 있는 사용자 — 이들은
  ``auth.db``(bcrypt 해시; 오프라인 크랙은 표준 비용)와
  모든 사용자의 세션 파일을 읽을 수 있습니다. 인증은 API 경계이지
  OS 경계가 아닙니다.
- 사이드 채널 공격(타이밍, 트래픽 분석) — 범위 밖.

## TLS

프레임워크는 1.5.0에서 TLS를 자체적으로 종료하지 **않습니다**. 운영자는
HTTPS를 위해 앞단에 리버스 프록시(Caddy / nginx / Traefik)를 둡니다.
[배포 — 리버스 프록시](deployment-reverse-proxy.md)를 참고하세요.
``auth``가 켜져 있지만 호스트 URL이 일반 ``http://``이고 루프백이 아닐 때,
프론트엔드는 *"연결이 암호화되지 않았습니다"*라는 배너로 경고합니다.

## 함께 보기

- [배포 — Docker](deployment-docker.md) — ``secrets:`` 마운트를 통한
  ``[auth]`` 설정
- [배포 — systemd](deployment-systemd.md) — ``LoadCredential=`` 지시문을 통한
  ``[auth]`` 설정
- [배포 — 리버스 프록시](deployment-reverse-proxy.md) — TLS
  종료 + 호스팅된 정적 프론트엔드를 위한 CORS 허용 목록
