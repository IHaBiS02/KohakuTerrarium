---
title: CLI 참조
summary: run, resume, login, install, list, info, model, embedding, search, terrarium, serve, app 등 모든 kt 하위 명령입니다.
tags:
  - reference
  - cli
---

# CLI 참조

모든 `kt` 명령, 하위 명령, 플래그를 설명합니다. CLI는 프레임워크 위에서
운영자가 직접 사용하는 표면입니다. 크리처와 테라리움을 시작하고, 패키지를
관리하며, LLM을 설정하고, 웹 UI를 제공하고, 저장된 세션을 검색할 수 있습니다.

크리처, 테라리움, 권한이 있는 노드의 개념적 모델은
[개념/경계](../concepts/boundaries.md)를 읽어 보세요. 작업 중심 절차는
[가이드/시작하기](../guides/getting-started.md)와
[가이드/크리처](../guides/creatures.md)를 참고하세요.

## 진입점

- `kt` — 설치된 콘솔 스크립트입니다.
- `python -m kohakuterrarium` — 위와 동일합니다.
- 하위 명령 없이 호출하면(예: Briefcase 더블 클릭) `kt`가 데스크톱 앱을
  자동으로 시작합니다.

## 전역 플래그

| 플래그 | 목적 |
|---|---|
| `--version` | 버전, 설치 소스, 패키지 경로, Python 버전, git 커밋을 출력합니다. |
| `--verbose` | `--version`과 함께 사용하면 `$VIRTUAL_ENV`, 실행 파일, git 브랜치도 출력합니다. |

---

## 핵심 명령

### `kt run`

단일 크리처를 실행합니다.

```
kt run <agent_path> [flags]
```

위치 인자:

- `agent_path` — `config.yaml`을 포함하는 로컬 폴더이거나
  `@kt-biome/creatures/swe` 같은 패키지 참조입니다.

플래그:

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--log-level` | `DEBUG\|INFO\|WARNING\|ERROR` | `INFO` | 루트 로거 수준입니다. |
| `--log-stderr` | `auto\|on\|off` | `auto` | 로그를 stderr에도 복제합니다. `auto` = I/O 모드가 cli/tui가 아닐 때(예: `plain`, `stdout`, `custom`, `package`) 켜짐, `off` = 항상 끔, `on` = 항상 켬. |
| `--session` | path | auto | 쓸 세션 파일입니다. 절대 경로이거나 `~/.kohakuterrarium/sessions/` 아래의 이름입니다. |
| `--no-session` | flag | — | 세션 영속성을 완전히 비활성화합니다. |
| `--llm` | str | — | LLM 프로필을 재정의합니다(예: `gpt-5.4`, `claude-opus-4.7`). 변형 선택자를 받을 수 있습니다. [설정 참조](configuration.md#variation-selector)를 보세요. |
| `--mode` | `cli\|plain\|tui` | auto | 상호작용 모드입니다. TTY에서는 기본값이 `cli`, 그 외에는 `plain`입니다. |

동작:

- `@package/...` 경로는 `~/.kohakuterrarium/packages/<pkg>/...`로 해석되며,
  editable 설치의 경우 `.link` 포인터를 따라갑니다.
- `--no-session`을 설정하지 않으면 `~/.kohakuterrarium/sessions/` 아래에
  `.kohakutr` 확장자를 가진 세션이 자동 생성됩니다.
- 종료 시 `kt resume <name>` 힌트를 출력합니다.
- Rich CLI 모드에서는 Ctrl+C가 현재 턴을 중단합니다. 유휴 상태에서는 Ctrl+C를 두 번 누르거나 Ctrl+D / `/exit`를 눌러 깔끔하게 종료합니다.

### `kt resume`

이전 세션을 재개합니다. 에이전트 세션인지 테라리움 세션인지는 세션 파일에서
자동 감지됩니다.

```
kt resume [session] [flags]
```

위치 인자:

- `session` — 이름 접두사, 전체 파일명, 또는 전체 경로입니다. 생략하면
  가장 최근 세션 10개 중에서 고르는 대화형 선택기가 표시됩니다.

플래그:

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--pwd` | path | session's stored cwd | 작업 디렉터리를 재정의합니다. |
| `--last` | flag | — | 프롬프트 없이 가장 최근 세션을 재개합니다. |
| `--log-level` | as `kt run` | | |
| `--log-stderr` | as `kt run` | `auto` | 로그를 stderr에도 복제합니다. |
| `--mode` | as `kt run` | | 테라리움 세션은 `tui`를 강제합니다. |
| `--llm` | str | | 재개된 세션의 LLM 프로필을 재정의합니다. 변형 선택자 축약형을 지원합니다. |

동작:

- `.kohakutr` 및 레거시 `.kt` 확장자를 허용하며, 매칭 시 확장자는 제거해
  처리합니다.
- 접두사 매칭 결과가 모호하면 선택기가 표시됩니다.

### `kt list`

설치된 패키지와 로컬 에이전트를 나열합니다.

```
kt list [--path agents]
```

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--path` | str | `agents` | 설치된 패키지 외에 스캔할 로컬 폴더입니다. 현재 cwd가 자체 `agents/` 폴더를 가진 프로젝트일 때 주로 유용합니다. 설치된 패키지는 `--path`와 관계없이 항상 표시됩니다. |

### `kt info`

크리처 설정의 이름, 설명, 모델, 도구, 하위 에이전트, 파일을 출력합니다.

```
kt info <agent_path>
```

---

## 테라리움

### `kt terrarium run`

다중 에이전트 테라리움을 실행합니다.

```
kt terrarium run <terrarium_path> [flags]
```

위치 인자:

- `terrarium_path` — YAML 파일 또는 `@package/terrariums/<name>`입니다.

플래그:

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--log-level` | as `kt run` | | |
| `--seed` | str | — | 시작 시 seed 채널에 주입할 프롬프트입니다. |
| `--seed-channel` | str | `seed` | `--seed`를 받을 채널입니다. |
| `--observe` | list of channel names | — | 관찰할 채널입니다(plain/log 모드). |
| `--no-observe` | flag | — | 관찰을 완전히 비활성화합니다. |
| `--session` | path | auto | 세션 파일 경로입니다. |
| `--no-session` | flag | — | 영속성을 비활성화합니다. |
| `--llm` | str | — | *모든* 크리처와 root의 LLM 프로필을 재정의합니다. |
| `--mode` | `cli\|plain\|tui` | `tui` | UI 모드입니다. |

동작:

- `tui`는 root + 각 크리처 + 각 채널을 보여 주는 다중 탭 뷰를 마운트합니다.
- `cli`는 root가 있으면 root를, 없으면 첫 번째 크리처를 RichCLI 아래에 마운트합니다.
- `plain`은 관찰 중인 채널 메시지를 stdout으로 스트리밍합니다.

### `kt terrarium info`

테라리움 이름, 크리처, 수신/송신 채널, 채널 목록을 출력합니다.

```
kt terrarium info <terrarium_path>
```

---

## 패키지

### `kt install`

git URL 또는 로컬 경로에서 패키지를 설치합니다.

```
kt install <source> [-e|--editable] [--name <name>]
```

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `-e`, `--editable` | flag | — | 복사하는 대신 소스를 가리키는 `<name>.link`를 씁니다. |
| `--name` | str | derived from URL/path | 설치될 패키지 이름을 재정의합니다. |

`<source>`는 다음 중 하나일 수 있습니다.

- git URL(`~/.kohakuterrarium/packages/<name>`로 clone됨).
- 로컬 디렉터리(복사되거나 `-e`로 링크됨).

### `kt uninstall`

설치된 패키지를 제거합니다.

```
kt uninstall <name>
```

### `kt update`

git 기반 패키지를 업데이트합니다. editable 패키지와 git이 아닌 패키지는 건너뜁니다.

```
kt update [target] [--all]
```

| 플래그 | 유형 | 설명 |
|---|---|---|
| `--all` | flag | 모든 git 기반 패키지를 업데이트합니다. |

### `kt edit`

크리처 또는 테라리움 설정을 `$EDITOR`에서 엽니다. 없으면 `$VISUAL`, 그다음
`nano`로 대체됩니다.

```
kt edit <target>
```

`target`은 패키지 참조(`@pkg/creatures/name`)와 로컬 경로를 허용합니다.

---

## 설정: `kt config`

### `kt config show`

CLI가 사용하는 모든 설정 파일 경로를 출력합니다.

### `kt config path`

`home`, `llm_profiles`, `api_keys`, `mcp_servers`, `ui_prefs` 중 하나의
경로를 출력합니다.

```
kt config path [name]
```

### `kt config edit`

설정 파일을 `$EDITOR`에서 엽니다. 이름을 주지 않으면 기본값은
`llm_profiles`입니다.

```
kt config edit [name]
```

### `kt config provider`(별칭: `kt config backend`)

LLM provider(backend)를 관리합니다.

#### `kt config provider list`

각 provider의 Name, Backend Type, Provider identity, Native tools, Base URL을
표시합니다.

#### `kt config provider add`

대화형 명령입니다. backend type, base URL, `api_key_env`, provider identity
(`provider_name`), 노출할 provider-native tool의 체크박스식 목록을 묻습니다.
프롬프트는 `openai`, `anthropic`, `codex`를 제공하며, 저장되는 backend type도
동일한 정규 값을 사용합니다.

```
kt config provider add [name]
```

`kt config provider add`와 `kt config provider edit`은 같은 대화형 경로를
호출합니다. 차이는 `edit`에는 위치 인자 name이 필요하고 기존 값이 미리
채워진다는 점뿐입니다.

#### `kt config provider edit`

`add`와 같은 필드를 사용하며, 현재 항목의 값으로 미리 채워집니다.

```
kt config provider edit <name>
```

#### `kt config provider delete`

```
kt config provider delete <name>
```

### `kt config llm`(별칭: `kt config model`, `kt config preset`)

LLM preset을 관리합니다.

#### `kt config llm list`

Name, Provider, Model, Groups 열(있는 경우 쉼표로 구분된 variation group 이름),
Default 표시를 보여 줍니다. 기본적으로 사용자 정의 preset만 나열합니다.

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--all` | flag | — | 모든 built-in preset도 포함합니다. 행은 User presets / Built-in presets로 그룹화되며, Legend는 API key / OAuth가 설정된 항목을 표시합니다. |

#### `kt config llm show`

전체 preset을 출력합니다. name, provider, backend type, model,
`max_context` / `max_output`, base URL, `api_key_env`, temperature,
reasoning effort, service tier, 현재 variation 선택(있는 경우), 선택자 예시
(예: `claude-opus-4.7@reasoning=xhigh`)가 포함된 preset 선언 variation group,
그리고 `extra_body`가 포함됩니다.

```
kt config llm show <name>
```

#### `kt config llm add`

대화형 명령입니다. 새 preset을 기본값으로 표시할지 묻습니다(기본값은 No).

```
kt config llm add [name]
```

#### `kt config llm edit`

```
kt config llm edit <name>
```

#### `kt config llm delete`

```
kt config llm delete <name>
```

#### `kt config llm default`

인자 없이 실행하면 현재 기본값을 출력합니다. `name`과 함께 실행하면 해당
값으로 설정합니다.

```
kt config llm default [name]
```

### `kt config key`

저장된 API key를 관리합니다.

#### `kt config key list`

열: provider, api_key_env, source(`stored`/`env`/`missing`), 마스킹된 값.

#### `kt config key set`

API key를 `~/.kohakuterrarium/api_keys.yaml`에 저장합니다. `value`를 생략하면
마스킹된 프롬프트로 입력받습니다.

```
kt config key set <provider> [value]
```

#### `kt config key delete`

저장된 key를 지웁니다(provider 항목 자체는 그대로 유지됩니다).

```
kt config key delete <provider>
```

### `kt config login`

`kt login`의 별칭입니다. [인증](#인증)을 보세요.

### `kt config mcp`

전역 MCP 서버 카탈로그(`~/.kohakuterrarium/mcp_servers.yaml`)를 관리합니다.

- `list` — 파일 경로와 서버 인벤터리를 표시합니다.
- `add [name]` — 대화형 명령입니다. transport(`stdio`/`streamable_http`/`http`),
  command, args JSON, env JSON, URL을 묻습니다.
- `edit <name>` — 대화형 편집입니다.
- `delete <name>` — 항목을 제거합니다.

---

## 인증

### `kt login`

provider로 인증합니다.

```
kt login <provider>
```

- `codex` backend의 경우 OAuth device-code flow를 사용합니다. 토큰은
  `~/.kohakuterrarium/codex-auth.json`에 저장됩니다.
- API-key backend의 경우 마스킹된 프롬프트로 입력받아
  `~/.kohakuterrarium/api_keys.yaml`에 저장합니다.

---

## 모델

### `kt model`

`kt config llm`을 감싸는 얇은 하위 호환 wrapper입니다. 새 문서에서는
`kt config llm` 형식을 권장합니다. `kt model`은 한 줄짜리 별칭으로 남아
있습니다.

```
kt model list
kt model default [name]
kt model show <name>
```

---

## 메모리와 검색

### `kt embedding`

저장된 세션에 대해 FTS 및 vector index를 빌드합니다. `<session>`은 이름
접두사, 전체 파일명, 또는 경로를 허용합니다. `.kohakutr` 외에 레거시 `.kt`
확장자도 인식합니다.

```
kt embedding <session> [--provider ...] [--model ...] [--dimensions N]
```

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--provider` | `auto\|model2vec\|sentence-transformer\|api` | `auto` | Auto는 jina-v5-nano를 우선합니다. |
| `--model` | str | provider-dependent | Provider별 모델입니다. `@tiny`, `@best`, `@multilingual-best` 같은 별칭도 포함됩니다. |
| `--dimensions` | int | — | Matryoshka truncation입니다(더 짧은 vector). |

### `kt search`

세션의 메모리를 검색합니다. `<session>`은 `kt embedding`과 같은 형식을
허용합니다(레거시 `.kt`도 인식).

```
kt search <session> <query> [flags]
```

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--mode` | `fts\|semantic\|hybrid\|auto` | `auto` | 검색 모드입니다. Auto는 vector가 있으면 semantic을, 없으면 FTS를 선택합니다. |
| `--agent` | str | — | 한 에이전트의 이벤트로 제한합니다. |
| `-k` | int | `10` | 최대 결과 수입니다. |

---

## 웹 및 데스크톱 UI

### `kt web`

웹 서버를 실행합니다(blocking, 단일 process).

```
kt web [flags]
```

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--host` | str | `127.0.0.1` | 바인드 host입니다. |
| `--port` | int | `8001` | 바인드 port입니다. 사용 중이면 자동 증가합니다. |
| `--dev` | flag | — | API만 실행합니다(frontend는 `vite dev`로 별도 제공). |
| `--log-level` | as `kt run` | | |

### `kt app`

네이티브 데스크톱 빌드를 실행합니다(pywebview 필요).

```
kt app [--port 8001] [--log-level ...]
```

### `kt serve`

웹 서버 daemon을 관리합니다. process 상태는
`~/.kohakuterrarium/run/web.{pid,json,log}` 아래에 저장됩니다.

#### `kt serve start`

분리된 서버 process를 시작합니다.

```
kt serve start [--host 127.0.0.1] [--port 8001] [--dev] [--log-level INFO]
```

#### `kt serve stop`

SIGTERM을 보낸 다음, grace period 이후 SIGKILL을 보냅니다.

```
kt serve stop [--timeout 5.0]
```

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--timeout` | float | `5.0` | graceful shutdown을 기다릴 초 단위 시간입니다. |

#### `kt serve restart`

`stop` 후 `start`를 실행하며, 모든 플래그를 `start`로 전달합니다.

#### `kt serve status`

`running` / `stopped` / `stale`, PID, URL, started_at, version, git commit을
출력합니다.

#### `kt serve logs`

`~/.kohakuterrarium/run/web.log`를 읽습니다.

```
kt serve logs [--follow] [--lines 80]
```

| 플래그 | 유형 | 기본값 | 설명 |
|---|---|---|---|
| `--follow` | flag | — | 로그를 tail합니다. |
| `--lines` | int | `80` | 처음 출력할 line 수입니다. |

---

## 확장

### `kt extension list`

설치된 패키지가 제공하는 모든 tool, plugin, LLM preset을 나열합니다.
editable 설치를 표시합니다.

### `kt extension info`

패키지 metadata와 함께 해당 패키지의 크리처, 테라리움, tool, plugin,
LLM preset을 표시합니다.

```
kt extension info <name>
```

---

## MCP(에이전트별)

### `kt mcp list`

에이전트의 `config.yaml` `mcp_servers:` 섹션에 선언된 MCP 서버를 나열합니다.
열: name, transport, command, URL, args, env keys.

```
kt mcp list --agent <path>
```

MCP 서버는 `~/.kohakuterrarium/mcp_servers.yaml`의 전역 카탈로그에도 둘 수
있으며, [`kt config mcp`](#kt-config-mcp)로 관리합니다. 두 registry는
독립적입니다. 에이전트별 항목은 에이전트 시작 시 연결되지만, 카탈로그 항목은
자동 연결되지 않고 이름으로 참조할 수 있습니다.

---

## 파일 경로

| 경로 | 목적 |
|---|---|
| `~/.kohakuterrarium/` | Home입니다. |
| `~/.kohakuterrarium/llm_profiles.yaml` | LLM preset과 provider입니다. |
| `~/.kohakuterrarium/api_keys.yaml` | 저장된 API key입니다. |
| `~/.kohakuterrarium/mcp_servers.yaml` | 전역 MCP 서버 카탈로그입니다. |
| `~/.kohakuterrarium/ui_prefs.json` | UI 환경설정입니다. |
| `~/.kohakuterrarium/codex-auth.json` | Codex OAuth 토큰입니다. |
| `~/.kohakuterrarium/sessions/*.kohakutr` | 저장된 세션입니다(레거시 `*.kt`도 허용). |
| `~/.kohakuterrarium/packages/` | 설치된 패키지입니다(복사본 또는 `.link` 포인터). |
| `~/.kohakuterrarium/run/web.{pid,json,log}` | 웹 daemon 상태입니다. |

## 환경 변수

| 변수 | 목적 |
|---|---|
| `EDITOR`, `VISUAL` | `kt edit` / `kt config edit`에 사용할 editor입니다. |
| `VIRTUAL_ENV` | `kt --version --verbose`가 보고합니다. |
| `<PROVIDER>_API_KEY` | 각 provider가 참조하는 `api_key_env` 값입니다. |
| `KT_SHELL_PATH` | `bash` 도구가 사용할 shell을 재정의합니다. |
| `KT_SESSION_DIR` | 웹 API의 세션 디렉터리를 재정의합니다(기본값 `~/.kohakuterrarium/sessions`). |

## 종료 코드

- `0` — 성공입니다.
- `1` — 일반 오류입니다.
- editor exit code — `kt edit` / `kt config edit`에 사용됩니다.

## 대화형 프롬프트

다음 명령은 대화형 프롬프트로 들어갈 수 있습니다.

- 인자 없이 실행한 `kt resume`, 또는 모호한 접두사를 사용한 경우.
- root가 없고 `--seed`도 없는 `kt terrarium run`.
- `kt login`.
- `kt config` 아래의 모든 `... add` 하위 명령.
- 값 없이 실행한 `kt config key set`.

## 패키지 참조 문법

`@<pkg-name>/<path-inside-pkg>`는
`~/.kohakuterrarium/packages/<pkg-name>/<path-inside-pkg>`로 해석되거나
`<pkg-name>.link`를 따라갑니다. `kt run`, `kt terrarium run`, `kt edit`,
`kt update`, `kt info`에서 허용됩니다.

## 테라리움 TUI 슬래시 명령

`kt terrarium run --mode tui` 안에서 입력 표시줄은 slash command를
허용합니다. built-in 명령은 `/exit`, `/quit`입니다. 추가 명령은 테라리움에
등록된 user command에서 옵니다. [builtins.md#user-commands](builtins.md#user-commands)를
보세요.

## 함께 보기

- 개념: [경계](../concepts/boundaries.md),
  [세션 영속성](../concepts/impl-notes/session-persistence.md).
- 가이드: [시작하기](../guides/getting-started.md),
  [세션](../guides/sessions.md),
  [테라리움](../guides/terrariums.md).
- 참조: [설정](configuration.md), [built-ins](builtins.md),
  [HTTP](http.md).
