---
title: HTTP API
summary: 요청 / 응답 형식과 함께 정리한 kt serve REST 엔드포인트 및 WebSocket 채널입니다.
tags:
  - reference
  - http
  - api
---

# HTTP 및 WebSocket API

패키지에 포함된 FastAPI 서버(`kt web`, `kt serve`,
`python -m kohakuterrarium.api.main`)가 노출하는 모든 REST 엔드포인트와
WebSocket 채널입니다. 이 API는 Vue SPA를 구동하며, 프로세스 외부에서
에이전트와 테라리움을 제어하려는 모든 클라이언트에 적합합니다.

서빙 계층과 세션 저장소의 구조는
[개념/구현 참고/세션 지속성](../concepts/impl-notes/session-persistence.md)을
읽어 보십시오. 작업 중심 사용법은
[가이드/프로그래밍 방식 사용](../guides/programmatic-usage.md) 및
[가이드/프런트엔드 레이아웃](../guides/frontend-layout.md)을 참고하십시오.

## 서버 설정

- 기본 호스트: `0.0.0.0`.
- 기본 포트: `8001`(`kt web`에서 사용 중이면 자동으로 증가합니다).
- `python -m kohakuterrarium.api.main --host 127.0.0.1 --port 8080 [--reload]`로 재정의할 수 있습니다.
- `KT_SESSION_DIR`은 기본 세션 디렉터리를 재정의합니다.
- CORS는 넓게 열려 있습니다: `allow_origins=["*"]`, 모든 메서드, 모든 헤더.
- 인증은 없습니다. 서버를 신뢰할 수 있는 로컬 대상으로 취급하십시오.
- 버전 문자열: `0.1.0`. `/v1/` URL 접두사는 없습니다.
- FastAPI 자동 문서: `/docs`(Swagger UI), `/redoc`(ReDoc).

유효하게 빌드된 SPA 디렉터리로 `create_app(static_dir=Path)`를 호출하면
다음이 제공됩니다.

- `/assets/*` - 해시가 붙은 빌드 애셋입니다.
- `/{path}` - SPA 폴백이며, 일치하지 않는 모든 경로에 대해 `index.html`을 제공합니다.
- `/api/*` 및 WebSocket 라우트가 우선합니다.

## 응답 규칙

- 상태 코드: `200` 성공, `400` 잘못된 입력, `404` 리소스 없음,
  `500` 서버 오류입니다. `201`은 사용하지 않습니다.
- 별도로 명시하지 않는 한 페이로드는 JSON입니다.
- 오류는 FastAPI `HTTPException`을 사용하며 형식은 `{"detail": "<message>"}`입니다.

---

## 테라리움

### `POST /api/terrariums`

구성 경로에서 테라리움을 만들고 시작합니다.

- 본문: `TerrariumCreate`(`config_path`, 선택적 `llm`, `pwd`).
- 응답: `{"terrarium_id": str, "status": "running"}`.
- 상태: `200`, `400`.
- 부수 효과: 테라리움이 생성됩니다. 권한이 있는 `root:` 노드가 초기화됩니다.
  크리처가 시작됩니다. 구성된 경우 세션 저장소가 열립니다.

### `GET /api/terrariums`

실행 중인 모든 테라리움을 상태 객체 배열로 나열합니다. 형식은 아래의 단일
테라리움 GET과 같습니다.

### `GET /api/terrariums/{terrarium_id}`

`TerrariumStatus`를 반환합니다: `terrarium_id`, `name`, `running`,
`creatures`(이름 -> 상태 dict), `channels`(채널 이름 목록).

### `DELETE /api/terrariums/{terrarium_id}`

테라리움을 중지하고 정리합니다. 응답: `{"status": "stopped"}`.
부수 효과: 모든 크리처가 중지되고, 채널이 정리되며, 세션 저장소가 닫힙니다.

### `POST /api/terrariums/{terrarium_id}/channels`

런타임에 채널을 추가합니다.

- 본문: `ChannelAdd`(`name`, `channel_type` 기본값 `"queue"`,
  `description`).
- 응답: `{"status": "created", "channel": <name>}`.

### `GET /api/terrariums/{terrarium_id}/channels`

채널을 `[{"name", "type", "description"}]` 형식으로 나열합니다.

### `POST /api/terrariums/{terrarium_id}/channels/{channel_name}/send`

채널에 메시지를 주입합니다.

- 본문: `ChannelSend`(`content`는 `str` 또는 `list[ContentPartPayload]`,
  `sender` 기본값 `"human"`).
- 응답: `{"message_id": str, "status": "sent"}`.
- 부수 효과: 메시지가 기록에 작성됩니다. 리스너가 자신의
  `on_send` 콜백을 실행합니다.

### `POST /api/terrariums/{terrarium_id}/chat/{target}`

비스트리밍 채팅입니다. `target`은 `"root"` 또는 크리처 이름입니다.

- 본문: `AgentChat`(`message` 또는 `content`).
- 응답: `{"response": <full text>}`.

### `GET /api/terrariums/{terrarium_id}/history/{target}`

대화와 이벤트 로그를 읽습니다. `target`은 `"root"`, 크리처 이름 또는
채널 기록을 나타내는 `"ch:<channel_name>"`입니다. SessionStore를 우선 사용하고,
없으면 메모리 내 로그로 폴백합니다.

- 응답: `{"terrarium_id", "target", "messages": [...], "events": [...], "is_processing": bool}`. 채널 기록 대상은 `messages`를 반환하고 `is_processing`을 `false`로 설정합니다.

### `GET /api/terrariums/{terrarium_id}/scratchpad/{target}`

대상 에이전트의 스크래치패드를 `{key: value}`로 반환합니다.

### `PATCH /api/terrariums/{terrarium_id}/scratchpad/{target}`

- 본문: `ScratchpadPatch`(`updates: {key: value | null}`; `null`은
  삭제합니다).
- 응답: 업데이트된 스크래치패드.

### `GET /api/terrariums/{terrarium_id}/triggers/{target}`

활성 원격 트리거를 나열합니다:
`[{"trigger_id", "trigger_type", "running", "created_at"}]`.

### `GET /api/terrariums/{terrarium_id}/plugins/{target}`

로드된 플러그인을 활성화/비활성화 상태와 함께 나열합니다.

### `POST /api/terrariums/{terrarium_id}/plugins/{target}/{plugin_name}/toggle`

플러그인을 토글합니다. 응답: `{"name", "enabled"}`. 활성화할 때
`load_pending()`을 호출합니다.

### `GET /api/terrariums/{terrarium_id}/env/{target}`

`{"pwd", "env"}`를 반환하되, `secret`, `key`, `token`, `password`,
`pass`, `private`, `auth`, `credential`을 포함하는 env 키는
대소문자를 구분하지 않고 필터링합니다.

### `GET /api/terrariums/{terrarium_id}/system-prompt/{target}`

`{"text": <assembled system prompt>}`를 반환합니다.

---

## 크리처(테라리움 내부)

### `GET /api/terrariums/{terrarium_id}/creatures`

크리처 이름에서 상태 dict로의 맵입니다.

### `POST /api/terrariums/{terrarium_id}/creatures`

런타임에 크리처를 추가합니다.

- 본문: `CreatureAdd`(`name`, `config_path`, `listen_channels`,
  `send_channels`).
- 응답: `{"creature": <name>, "status": "running"}`.

### `DELETE /api/terrariums/{terrarium_id}/creatures/{name}`

크리처를 제거합니다. 응답: `{"status": "removed"}`.

### `POST /api/terrariums/{terrarium_id}/creatures/{name}/interrupt`

크리처를 종료하지 않고 현재 `agent.process()`를 인터럽트합니다.
응답: `{"status": "interrupted", "creature": <name>}`.

### `GET /api/terrariums/{terrarium_id}/creatures/{name}/jobs`

실행 중이거나 대기 중인 백그라운드 작업입니다.

### `POST /api/terrariums/{terrarium_id}/creatures/{name}/tasks/{job_id}/stop`

실행 중인 백그라운드 작업을 취소합니다. 응답: `{"status": "cancelled", "job_id"}`.

### `POST /api/terrariums/{terrarium_id}/creatures/{name}/promote/{job_id}`

직접 작업을 백그라운드 큐로 승격합니다.

### `POST /api/terrariums/{terrarium_id}/creatures/{name}/model`

재시작 없이 크리처의 LLM을 전환합니다.

- 본문: `ModelSwitch`(`model`).
- 응답: `{"status": "switched", "creature", "model"}`.

### `POST /api/terrariums/{terrarium_id}/creatures/{name}/wire`

채널에 listen 또는 send 바인딩을 추가합니다.

- 본문: `WireChannel`(`channel`, `direction` = `"listen"` 또는 `"send"`).
- 응답: `{"status": "wired"}`.

---

## 독립 실행형 에이전트

### `POST /api/agents`

어떤 테라리움에도 속하지 않는 에이전트를 만들고 시작합니다.

- 본문: `AgentCreate`(`config_path`, 선택적 `llm`, `pwd`).
- 응답: `{"agent_id", "status": "running"}`.

### `GET /api/agents`

실행 중인 에이전트를 나열합니다.

### `GET /api/agents/{agent_id}`

`{"agent_id", "name", "model", "running", "is_processing", ...}`를 반환합니다. 상태 페이로드에는 도구/하위 에이전트 및 컨텍스트 세부 정보도 포함됩니다.

### `DELETE /api/agents/{agent_id}`

에이전트를 중지합니다. 응답: `{"status": "stopped"}`.

### `POST /api/agents/{agent_id}/interrupt`

현재 처리를 인터럽트합니다.

### `POST /api/agents/{agent_id}/regenerate`

현재 모델/설정을 사용하여 마지막 assistant 응답을 다시 실행합니다.
응답: `{"status": "regenerating"}`.

### `POST /api/agents/{agent_id}/messages/{msg_idx}/edit`

사용자 메시지를 변경하고 해당 지점부터 다시 재생합니다.

- 본문: `MessageEdit`(`content`).
- 응답: `{"status": "edited"}`.
- 부수 효과: 기록을 `msg_idx`에서 자르고 새 메시지를 주입한 뒤
  재생합니다.

### `POST /api/agents/{agent_id}/messages/{msg_idx}/rewind`

다시 실행하지 않고 대화를 자릅니다. 응답:
`{"status": "rewound"}`.

### `POST /api/agents/{agent_id}/promote/{job_id}`

직접 작업을 백그라운드로 승격합니다.

### `GET /api/agents/{agent_id}/plugins`

플러그인과 상태를 나열합니다.

### `POST /api/agents/{agent_id}/plugins/{plugin_name}/toggle`

플러그인을 활성화/비활성화합니다. 응답: `{"name", "enabled"}`.

### `GET /api/agents/{agent_id}/jobs`

백그라운드 작업을 나열합니다.

### `POST /api/agents/{agent_id}/tasks/{job_id}/stop`

백그라운드 작업을 취소합니다.

### `GET /api/agents/{agent_id}/history`

`{"agent_id", "events": [...], "is_processing": bool}`를 반환합니다. 이벤트 스트림에는 형제 브랜치가 포함됩니다. 클라이언트는 활성 브랜치를 로컬에서 재생하거나 `/branches`를 호출하여 간결한 브랜치 맵을 가져올 수 있습니다.

### `GET /api/agents/{agent_id}/branches`

브랜치 탐색기용 턴별 브랜치 메타데이터를 반환합니다:
`{"agent_id": str, "turns": [{"turn_index": int, "branches": [int], "latest_branch": int}]}`.

### `POST /api/agents/{agent_id}/model`

에이전트의 LLM을 전환합니다.

- 본문: `ModelSwitch`(`model`).
- 응답: `{"status": "switched", "model"}`.

### `POST /api/agents/{agent_id}/command`

사용자 슬래시 명령(예: `model`, `status`)을 실행합니다.

- 본문: `SlashCommand`(`command`, 선택적 `args`).
- 응답: 명령에 따라 달라지는 결과.

### `POST /api/agents/{agent_id}/chat`

비스트리밍 채팅입니다.

- 본문: `AgentChat`.
- 응답: `{"response": <full text>}`.

### `GET /api/agents/{agent_id}/scratchpad`

스크래치패드 키-값 맵을 반환합니다.

### `PATCH /api/agents/{agent_id}/scratchpad`

- 본문: `ScratchpadPatch`.
- 응답: 업데이트된 스크래치패드.

### `GET /api/agents/{agent_id}/triggers`

활성 트리거를 `[{trigger_id, trigger_type, running, created_at}]`로 반환합니다.

### `GET /api/agents/{agent_id}/env`

비밀 값을 필터링한 `{"pwd", "env"}`를 반환합니다.

### `GET /api/agents/{agent_id}/system-prompt`

`{"text": <system prompt>}`를 반환합니다.

---

## 구성 탐색

### `GET /api/configs/creatures`

탐색 가능한 크리처 구성을 나열합니다:
`[{"name", "path", "description"}]`. 경로는 절대 경로이거나 패키지
참조일 수 있습니다.

### `GET /api/configs/terrariums`

탐색 가능한 테라리움 구성을 나열합니다. 형식은 위와 같습니다.

### `GET /api/configs/server-info`

`{"cwd", "platform"}`을 반환합니다.

### `GET /api/configs/models`

구성된 모든 LLM 모델/프로필을 사용 가능 여부와 함께 나열합니다.

### `GET /api/configs/commands`

슬래시 명령을 나열합니다: `[{"name", "aliases", "description", "layer"}]`.

---

## 레지스트리 및 패키지 관리

### `GET /api/registry`

로컬 디렉터리와 설치된 패키지를 스캔합니다.
`[{"name", "type", "description", "model", "tools", "path", "source", ...}]`를 반환합니다.
`source`는 `"local"` 또는 패키지 이름입니다.

### `GET /api/registry/remote`

번들된 `registry.json`에서 `{"repos": [...]}`를 반환합니다.

### `POST /api/registry/install`

- 본문: `InstallRequest`(`url`, 선택적 `name`).
- 응답: `{"status": "installed", "name"}`.

### `POST /api/registry/uninstall`

- 본문: `UninstallRequest`(`name`).
- 응답: `{"status": "uninstalled", "name"}`.

---

## 세션

### `GET /api/sessions`

저장된 세션을 나열합니다.

쿼리 매개변수:

| 매개변수 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `limit` | int | `20` | 최대 세션 수입니다. |
| `offset` | int | `0` | N개를 건너뜁니다. |
| `search` | str | - | 이름, 구성, 에이전트, 미리보기로 필터링합니다(대소문자 구분 없음). |
| `refresh` | bool | `false` | 세션 인덱스를 강제로 다시 빌드합니다. |

응답:

```json
{
  "sessions": [
    {
      "name": "...", "filename": "...", "config_type": "agent|terrarium",
      "config_path": "...", "agents": [...], "terrarium_name": "...",
      "status": "...", "created_at": "...", "last_active": "...",
      "preview": "...", "pwd": "..."
    }
  ],
  "total": 123,
  "offset": 0,
  "limit": 20
}
```

부수 효과: 첫 요청 시 또는 30초 후 인덱스가 다시 빌드됩니다.

### `DELETE /api/sessions/{session_name}`

세션 파일을 삭제합니다. 응답: `{"status": "deleted", "name"}`.
확장자를 제외한 이름 또는 전체 파일 이름을 허용합니다.

### `POST /api/sessions/{session_name}/resume`

저장된 세션을 재개합니다.

- 응답: `{"instance_id", "type": "agent"|"terrarium", "session_name"}`.
- 상태 코드: `200`, `400`(모호한 접두사), `404`, `500`.

### `GET /api/sessions/{session_name}/history`

세션 메타데이터와 사용 가능한 대상을 반환합니다.

- 응답: `{"session_name", "meta", "targets"}`. 여기서 targets에는
  에이전트 이름, `"root"`, `"ch:<channel>"` 항목이 포함됩니다.

### `GET /api/sessions/{session_name}/history/{target}`

읽기 전용 저장 기록입니다. `target`은 URL 인코딩됩니다. `"root"`,
크리처 이름 또는 `"ch:<channel_name>"`을 허용합니다.

- 응답: `{"session_name", "target", "meta", "messages", "events"}`.

### `GET /api/sessions/{session_name}/memory/search`

저장된 세션에 대해 FTS5 / semantic / hybrid 검색을 수행합니다.

쿼리 매개변수:

| 매개변수 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `q` | str | 필수 | 쿼리입니다. |
| `mode` | `auto\|fts\|semantic\|hybrid` | `auto` | 검색 모드입니다. |
| `k` | int | `10` | 최대 결과 수입니다. |
| `agent` | str | - | 에이전트로 필터링합니다. |

응답: `{"session_name", "query", "mode", "k", "count", "results"}`.
각 결과: `{content, round, block, agent, block_type, score, ts, tool_name, channel}`.

부수 효과: 인덱싱되지 않은 이벤트가 인덱싱됩니다(멱등). 에이전트가 실행 중이면
라이브 embedder를 사용하고, 그렇지 않으면 구성에서 로드합니다.

### `GET /api/sessions/{session_name}/artifacts/{filepath}`

세션의 형제 `<session>.artifacts/` 디렉터리 아래에 저장된 바이너리
아티팩트를 제공합니다.

- `filepath`는 해당 아티팩트 루트에 대한 상대 경로입니다(예:
  `generated_images/cat.png`).
- 절대 경로와 경로 순회(`..`)는 `400`으로 거부됩니다.
- 세션 아티팩트나 파일이 없으면 `404`를 반환합니다.
- 응답은 파일 이름에서 추정한 MIME 타입을 포함하는 `FileResponse`입니다.

이는 `image_gen` 같은 provider-native 도구가 지속 저장한 생성 이미지를
읽는 데 사용되는 HTTP 표면입니다.

---

## 파일

### `GET /api/files/tree`

중첩된 파일 트리입니다.

쿼리 매개변수: `root`(필수), `depth`(기본값 `3`, `1..10`으로 제한).

응답: 재귀 객체
`{"name", "path", "type": "directory"|"file", "children": [...], "size"}`.

### `GET /api/files/browse`

파일 시스템 UI용 디렉터리 탐색 보기입니다.

쿼리 매개변수: `path`(선택).

응답:
`{"current": {...}, "parent": str|null, "roots": [...], "directories": [...]}`.

### `GET /api/files/read`

텍스트 파일을 읽습니다.

- 쿼리 매개변수: `path`(필수).
- 응답: `{"path", "content", "size", "modified", "language"}`.
- 오류: 바이너리 파일, 권한 거부 -> `400`; 없음 -> `404`.

### `POST /api/files/write`

- 본문: `FileWrite`(`path`, `content`).
- 응답: `{"success": true, "size"}`.
- 부수 효과: 부모 디렉터리가 생성됩니다.

### `POST /api/files/rename`

- 본문: `FileRename`(`old_path`, `new_path`).
- 응답: `{"success": true}`.

### `POST /api/files/delete`

파일 또는 빈 디렉터리를 삭제합니다.

- 본문: `FileDelete`(`path`).
- 응답: `{"success": true}`.

### `POST /api/files/mkdir`

재귀적으로 mkdir을 수행합니다.

- 본문: `FileMkdir`(`path`).
- 응답: `{"success": true}`.

---

## 설정 및 구성

### API 키

#### `GET /api/settings/keys`

`{"providers": [{"provider", "backend_type", "env_var", "has_key", "masked_key", "available", "built_in"}]}`를 반환합니다.

#### `POST /api/settings/keys`

- 본문: `ApiKeyRequest`(`provider`, `key`).
- 응답: `{"status": "saved", "provider"}`.

#### `DELETE /api/settings/keys/{provider}`

응답: `{"status": "removed", "provider"}`.

### Codex

#### `POST /api/settings/codex-login`

서버 측에서 Codex OAuth 흐름을 실행합니다(서버는 로컬이어야 함). 응답:
`{"status": "ok", "expires_at"}`.

#### `GET /api/settings/codex-status`

`{"authenticated", "expired"?}`를 반환합니다.

#### `GET /api/settings/codex-usage`

지난 14일간의 Codex 사용량을 가져옵니다. 상태: `200`, `401`(토큰
갱신 실패), `404`(로그인 없음).

### 백엔드

#### `GET /api/settings/backends`

`{"backends": [{"name", "backend_type", "base_url", "api_key_env", "provider_name", "provider_native_tools", "built_in", "has_token", "available"}]}`.

#### `GET /api/settings/native-tools`

모든 provider-native 내장 도구의 메타데이터를 반환합니다:
`{"tools": [{"name", "provider_support", "description"}]}`.

#### `POST /api/settings/backends`

- 본문: `BackendRequest`(`name`, `backend_type` 기본값 `"openai"`,
  `base_url`, `api_key_env`, `provider_name`, `provider_native_tools`).
- 응답: `{"status": "saved", "name"}`.

#### `DELETE /api/settings/backends/{name}`

응답: `{"status": "deleted", "name"}`. 내장 백엔드는 삭제할 수
없습니다(`400`).

### 프로필

#### `GET /api/settings/profiles`

`name, model, provider, backend_type, base_url, api_key_env, max_context, max_output, temperature, reasoning_effort, service_tier, extra_body` 필드가 있는 `{"profiles": [...]}`.

#### `POST /api/settings/profiles`

- 본문: `ProfileRequest`.
- 응답: `{"status": "saved", "name"}`.

#### `DELETE /api/settings/profiles/{name}`

응답: `{"status": "deleted", "name"}`.

#### `GET /api/settings/default-model`

`{"default_model"}`.

#### `POST /api/settings/default-model`

- 본문: `DefaultModelRequest`(`name`).
- 응답: `{"status": "set", "default_model"}`.

#### `GET /api/settings/models`

`GET /api/configs/models`와 같습니다.

### UI 기본 설정

#### `GET /api/settings/ui-prefs`

`{"values": {...}}`.

#### `POST /api/settings/ui-prefs`

- 본문: `UIPrefsUpdateRequest`(`values`).
- 응답: `{"values": <merged>}`.

### MCP

#### `GET /api/settings/mcp`

`{"servers": [{"name", "transport", "command", "args", "env", "url"}]}`.

#### `POST /api/settings/mcp`

- 본문: `MCPServerRequest`.
- 응답: `{"status": "saved", "name"}`.

#### `DELETE /api/settings/mcp/{name}`

응답: `{"status": "removed", "name"}`.

---

## WebSocket 엔드포인트

모든 WebSocket 엔드포인트는 표준 업그레이드를 통한 양방향 통신입니다
(사용자 지정 헤더나 하위 프로토콜 없음). 클라이언트는 JSON 프레임 스트림을
받고 입력 프레임을 보낼 수 있습니다. 서버는 오류 시 연결을 닫습니다. 자동
재연결이나 하트비트는 없으며 클라이언트가 책임져야 합니다.

### `WS /ws/terrariums/{terrarium_id}`

전체 테라리움(root + 크리처 + 채널)을 위한 통합 이벤트 스트림입니다.

수신 프레임:

- `{"type": "input", "target": "root"|<creature>, "content": str|list[dict], "message"?: str}` -
  대상에 대한 입력을 큐에 넣습니다. 서버는
  `{"type": "idle", "source": <target>, "ts": float}`로 확인합니다.
- 다른 메시지 타입은 무시됩니다.

송신 프레임:

- `{"type": "activity", "activity_type": ..., "source", "ts", ...}` -
  activity 타입에는 `session_info`, `tool_call`, `tool_result`,
  `token_usage`, `job_update`, `job_completed` 등이 포함됩니다
  ([이벤트 유형](#이벤트-유형) 참조).
- `{"type": "text", "content", "source", "ts"}` - 스트리밍 텍스트 청크입니다.
- `{"type": "processing_start", "source", "ts"}`.
- `{"type": "processing_end", "source", "ts"}`.
- `{"type": "channel_message", "source": "channel", "channel", "sender", "content", "message_id", "timestamp", "ts", "history"?: bool}` -
  `history`는 연결보다 이전에 있던 메시지 재생의 경우 `true`입니다.
- `{"type": "error", "content", "source"?, "ts"}`.
- `{"type": "idle", "source"?, "ts"}`.

수명 주기:

- 연결은 즉시 수락됩니다. 테라리움이 없으면 업그레이드 전에 `404`입니다.
- 채널 기록이 먼저 재생됩니다.
- 이벤트가 실시간으로 스트리밍됩니다.
- 클라이언트 종료는 정상적으로 처리됩니다. 정리는 출력을 분리하고 콜백을
  제거합니다.

### `WS /ws/creatures/{agent_id}`

독립 실행형 에이전트용 이벤트 스트림입니다.

수신 프레임: `{"type": "input", "content": str|list[dict], "message"?: str}`.

송신 프레임: 테라리움 스트림과 같은 `activity` / `text` /
`processing_*` / `error` / `idle` 계열입니다. 첫 이벤트는 항상
`{"type": "activity", "activity_type": "session_info", "source", "model", "agent_name", "ts"}`입니다.

### `WS /ws/agents/{agent_id}/chat`

더 단순한 요청-응답 채팅 채널입니다.

수신: `{"message": str}`.

송신: `{"type": "text", "content"}`, `{"type": "done"}`,
`{"type": "error", "content"}`.

여러 턴에 걸쳐 열린 상태를 유지합니다.

### `WS /ws/terrariums/{terrarium_id}/channels`

테라리움의 읽기 전용 채널 피드입니다.

송신: `{"type": "channel_message", "channel", "sender", "content", "message_id", "timestamp"}`.

### `WS /ws/files/{agent_id}`

에이전트 작업 디렉터리의 파일 변경 감시입니다.

송신:

- `{"type": "ready", "root"}` - 감시자가 시작되었습니다.
- `{"type": "change", "changes": [{"path", "abs_path", "action": "added"|"modified"|"deleted"}]}` -
  1초마다 배치됩니다. 숨김/무시 디렉터리(`.git`, `node_modules`,
  `__pycache__`, `.venv`, `.mypy_cache`, ...)는 필터링됩니다.
- `{"type": "error", "text"}`.

### `WS /ws/logs`

서버 프로세스 로그 파일의 라이브 tail입니다.

송신:

- `{"type": "meta", "path", "pid"}` - 연결 시 전송됩니다.
- `{"type": "line", "ts", "level", "module", "text"}` - 스트리밍됩니다.
- `{"type": "error", "text"}`.

서버는 먼저 마지막 약 200줄을 재생한 뒤 새 줄을 스트리밍합니다.

### `WS /ws/terminal/{agent_id}`

에이전트 작업 디렉터리 내부의 대화형 PTY입니다.

수신:

- `{"type": "input", "data": str}` - 셸 입력입니다(제출하려면 `\n` 포함).
- `{"type": "resize", "rows": int, "cols": int}`.

송신:

- `{"type": "output", "data": str}`(UTF-8, 잘못된 시퀀스는 대체됨).
- `{"type": "error", "data": str}`.

구현:

- Unix: `pty.openpty()` + fork + exec.
- `winpty`가 있는 Windows: ConPTY.
- 폴백: PTY 없는 일반 파이프.
- 연결 시 초기 `{"type": "output", "data": ""}`가 전송됩니다.
- 정리 시: SIGTERM 후 SIGKILL.

### `WS /ws/terminal/terrariums/{terrarium_id}/{target}`

에이전트별 터미널과 같지만, 테라리움 내부의 크리처 또는 `"root"`를
해석합니다.

---

## 스키마

요청 및 응답 본문에 사용되는 Pydantic 모델입니다.

### `TerrariumCreate`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `config_path` | str | 예 | |
| `llm` | str \| None | 아니요 | |
| `pwd` | str \| None | 아니요 | |

### `TerrariumStatus`

| 필드 | 타입 | 필수 |
|---|---|---|
| `terrarium_id` | str | 예 |
| `name` | str | 예 |
| `running` | bool | 예 |
| `creatures` | dict | 예 |
| `channels` | list | 예 |

### `CreatureAdd`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `name` | str | 예 | |
| `config_path` | str | 예 | |
| `listen_channels` | list[str] | 아니요 | `[]` |
| `send_channels` | list[str] | 아니요 | `[]` |

### `ChannelAdd`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `name` | str | 예 | |
| `channel_type` | str | 아니요 | `"queue"` |
| `description` | str | 아니요 | `""` |

### `ChannelSend`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `content` | `str \| list[ContentPartPayload]` | 예 | |
| `sender` | str | 아니요 | `"human"` |

### `WireChannel`

| 필드 | 타입 | 필수 |
|---|---|---|
| `channel` | str | 예 |
| `direction` | `"listen" \| "send"` | 예 |

### `AgentCreate`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `config_path` | str | 예 | |
| `llm` | str \| None | 아니요 | |
| `pwd` | str \| None | 아니요 | |

### `AgentChat`

| 필드 | 타입 | 필수 |
|---|---|---|
| `message` | str \| None | 아니요 |
| `content` | list[ContentPartPayload] \| None | 아니요 |

`message` 또는 `content` 중 하나 이상을 제공해야 합니다.

### `MessageEdit`

| 필드 | 타입 | 필수 |
|---|---|---|
| `content` | str | 예 |

### `SlashCommand`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `command` | str | 예 | |
| `args` | str | 아니요 | `""` |

### `ModelSwitch`

| 필드 | 타입 | 필수 |
|---|---|---|
| `model` | str | 예 |

### `FileWrite`

| 필드 | 타입 | 필수 |
|---|---|---|
| `path` | str | 예 |
| `content` | str | 예 |

### `FileRename`

| 필드 | 타입 | 필수 |
|---|---|---|
| `old_path` | str | 예 |
| `new_path` | str | 예 |

### `FileDelete`

| 필드 | 타입 | 필수 |
|---|---|---|
| `path` | str | 예 |

### `FileMkdir`

| 필드 | 타입 | 필수 |
|---|---|---|
| `path` | str | 예 |

### 콘텐츠 파트

`ContentPartPayload`는 `TextPartPayload`, `ImagePartPayload`,
`FilePartPayload`의 판별 유니언입니다.

**`TextPartPayload`**

| 필드 | 타입 | 필수 |
|---|---|---|
| `type` | `"text"` | 예 |
| `text` | str | 예 |

**`ImageUrlPayload`**

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `url` | str | 예 | |
| `detail` | `"auto" \| "low" \| "high"` | 아니요 | `"low"` |

**`ContentMetaPayload`**

| 필드 | 타입 | 필수 |
|---|---|---|
| `source_type` | str \| None | 아니요 |
| `source_name` | str \| None | 아니요 |

**`ImagePartPayload`**

| 필드 | 타입 | 필수 |
|---|---|---|
| `type` | `"image_url"` | 예 |
| `image_url` | ImageUrlPayload | 예 |
| `meta` | ContentMetaPayload \| None | 아니요 |

**`FilePayload`**

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `path` | str \| None | 아니요 | |
| `name` | str \| None | 아니요 | |
| `content` | str \| None | 아니요 | |
| `mime` | str \| None | 아니요 | |
| `data_base64` | str \| None | 아니요 | |
| `encoding` | `"utf-8" \| "base64" \| None` | 아니요 | |
| `is_inline` | bool | 아니요 | `False` |

**`FilePartPayload`**

| 필드 | 타입 | 필수 |
|---|---|---|
| `type` | `"file"` | 예 |
| `file` | FilePayload | 예 |

### `ScratchpadPatch`

| 필드 | 타입 | 필수 |
|---|---|---|
| `updates` | dict[str, str \| None] | 예 |

`null` 값은 키를 삭제합니다.

### `ApiKeyRequest`

| 필드 | 타입 | 필수 |
|---|---|---|
| `provider` | str | 예 |
| `key` | str | 예 |

### `ProfileRequest`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `name` | str | 예 | |
| `model` | str | 예 | |
| `provider` | str | 아니요 | `""` |
| `max_context` | int | 아니요 | `128000` |
| `max_output` | int | 아니요 | `16384` |
| `temperature` | float \| None | 아니요 | |
| `reasoning_effort` | str | 아니요 | `""` |
| `service_tier` | str | 아니요 | `""` |
| `extra_body` | dict \| None | 아니요 | |

### `BackendRequest`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `name` | str | 예 | |
| `backend_type` | str | 아니요 | `"openai"` |
| `base_url` | str | 아니요 | `""` |
| `api_key_env` | str | 아니요 | `""` |
| `provider_name` | str | 아니요 | `""` |
| `provider_native_tools` | list[str] | 아니요 | `[]` |

### `DefaultModelRequest`

| 필드 | 타입 | 필수 |
|---|---|---|
| `name` | str | 예 |

### `UIPrefsUpdateRequest`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `values` | dict[str, Any] | 아니요 | `{}` |

### `InstallRequest`

| 필드 | 타입 | 필수 |
|---|---|---|
| `url` | str | 예 |
| `name` | str \| None | 아니요 |

### `UninstallRequest`

| 필드 | 타입 | 필수 |
|---|---|---|
| `name` | str | 예 |

### `MCPServerRequest`

| 필드 | 타입 | 필수 | 기본값 |
|---|---|---|---|
| `name` | str | 예 | |
| `transport` | str | 아니요 | `"stdio"` |
| `command` | str | 아니요 | `""` |
| `args` | list[str] | 아니요 | `[]` |
| `env` | dict[str, str] | 아니요 | `{}` |
| `url` | str | 아니요 | `""` |

---

## 이벤트 유형

이벤트는 `SessionStore`에 지속 저장되고 WebSocket을 통해 스트리밍됩니다.
모든 이벤트는 `type`, `source`(원본 에이전트/크리처 이름), `ts`(Unix 초)를
포함합니다.

- `text` - 스트리밍 텍스트 청크입니다.
  - `content: str`.
- `activity: assistant_message_edited` - `post_llm_call` 플러그인이 최종
  assistant 메시지를 다시 작성할 때 발생합니다.
- `activity` - `activity_type`으로 판별되는 다양한 타입입니다. 예:
  `session_info`, `tool_call`, `tool_result`, `token_usage`,
  `job_update`, `job_completed`, `model_switch`, `interrupt`,
  `regenerate`, `edit`, `rewind`, `promote`, `background_result`,
  `memory_compact`, `memory_search`, `memory_save`,
  `assistant_message_edited`.
  - 추가 필드는 `activity_type`에 따라 달라집니다: `args`, `job_id`,
    `tools_used`, `result`, `output`, `turns`, `duration`, `task`,
    `trigger_id`, `event_type`, `channel`, `sender`, `content`,
    `prompt_tokens`, `completion_tokens`, `total_tokens`,
    `cached_tokens`, `round`, `summary`, `messages_compacted`,
    `session_id`, `model`, `agent_name`, `max_context`,
    `compact_threshold`, `error_type`, `error`, `messages_cleared`,
    `background`, `subagent`, `tool`, `interrupted`, `final_state`.
- `processing_start`, `processing_end`.
- `user_input` - `content: str | list[dict]`.
- `channel_message` - `channel`, `sender`, `content`, `message_id`,
  `timestamp`.

## 세션 저장소

세션은 확장자 `.kohakutr`로 `~/.kohakuterrarium/sessions/`에 저장됩니다
(레거시 `.kt`도 여전히 허용됩니다). 바이너리 아티팩트는 형제
`<session>.artifacts/` 디렉터리에 있을 수 있습니다. 테이블 레이아웃과
재개 경로는
[개념/구현 참고/세션 지속성](../concepts/impl-notes/session-persistence.md)을
참고하십시오.

## 통합 개발자를 위한 참고 사항

- HTTP 채팅 엔드포인트는 비스트리밍입니다. 스트리밍에는 대응하는
  WebSocket을 사용하십시오.
- WS 연결 시 `/ws/terrariums/{id}` 및 `/ws/terrariums/{id}/channels`
  모두에 채널 기록이 포함됩니다. 기록 프레임은 `"history": true`를
  포함합니다.
- `/ws/files/{agent_id}`는 에이전트에 작업 디렉터리가 있어야 합니다.
- 로컬 터미널 크기가 변경될 때마다 터미널 클라이언트는 `resize` 프레임을
  보내야 합니다.

## 같이 보기

- 개념:
  [세션 지속성](../concepts/impl-notes/session-persistence.md),
  [경계](../concepts/boundaries.md).
- 가이드:
  [프로그래밍 방식 사용](../guides/programmatic-usage.md),
  [프런트엔드 레이아웃](../guides/frontend-layout.md),
  [세션](../guides/sessions.md).
- 참조: [CLI](cli.md), [Python](python.md),
  [구성](configuration.md).
