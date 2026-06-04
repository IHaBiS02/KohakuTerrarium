---
title: 크리처 작성하기
summary: 프롬프트 설계, 도구 및 서브에이전트 선택, LLM 프로필 선택, 그리고 재사용을 위한 크리처 배포.
tags:
  - guides
  - creature
  - authoring
---

# 크리처

독립 실행형 에이전트를 작성하거나, 커스터마이즈하거나, 패키징하려는 독자를 위한 문서입니다.

**크리처(creature)** 는 독립 실행형 에이전트입니다. 자체 컨트롤러, 도구, 서브에이전트, 트리거, 프롬프트, I/O를 갖추고 있습니다. 크리처는 단독으로 실행되거나(`kt run path/to/creature`), 다른 크리처를 상속하거나, 패키지 안에 담겨 배포됩니다. 크리처는 자신이 테라리움 안에 있는지 여부를 절대 알지 못합니다.

개념 입문: [에이전트란 무엇인가](../concepts/foundations/what-is-an-agent.md), [에이전트 구성하기](../concepts/foundations/composing-an-agent.md), [모듈 색인](../concepts/modules/README.md).

## 구조

크리처는 폴더 안에 존재합니다:

```
creatures/my-agent/
  config.yaml            # 필수
  prompts/
    system.md            # system_prompt_file가 참조
    context.md           # prompt_context_files가 참조
  tools/                 # 선택적 커스텀 도구 모듈 (관례상)
  subagents/             # 선택적 커스텀 서브에이전트 설정 (관례상)
  memory/                # 선택적 텍스트/마크다운 메모리 파일 (관례상)
```

조회 순서: `config.yaml` → `config.yml` → `config.json` → `config.toml`. 환경 변수 보간(`${VAR}` 또는 `${VAR:default}`)은 YAML 어디에서나 동작합니다. 하위 폴더 이름은 관례입니다 — 로더는 에이전트 폴더를 기준으로 `module:` 경로를 해석하지만 `tools/`나 `subagents/`를 자동으로 스캔하지는 않습니다.

### 최소 설정

```yaml
name: my-agent
controller:
  llm: claude-opus-4.7
system_prompt_file: prompts/system.md
tools:
  - read
  - write
  - bash
```

각 필드는 `AgentConfig` 데이터클래스에 대응합니다. 작업 중심 색인은 [설정](configuration.md)을, 모든 필드는 [reference/configuration](../reference/configuration.md)을 참고하세요.

## 상속

기존 크리처를 베이스로 재사용합니다:

```yaml
name: my-swe
base_config: "@kt-biome/creatures/swe"
controller:
  reasoning_effort: high
tools:
  - name: my_tool          # 새 도구, 뒤에 추가됨
    type: custom
    module: ./tools/my_tool.py
```

규칙 — 모든 필드에 걸쳐 하나로 통일된 모델입니다:

- **스칼라**: 자식이 우선합니다.
- **딕셔너리**(`controller`, `input`, `output`, `memory`, `compact`, …): 얕은 병합.
- **아이덴티티 키 리스트**(`tools`, `subagents`, `plugins`, `mcp_servers`, `triggers`): `name` 기준 합집합. 이름 충돌 시 **자식이 우선**하며 베이스 항목을 그 자리에서 교체합니다. `name`이 없는 항목은 이어 붙입니다.
- **프롬프트 파일**: `system_prompt_file`은 체인을 따라 이어 붙고, 인라인 `system_prompt`는 맨 마지막에 추가됩니다.
- `base_config`는 `@pkg/...`, `creatures/<name>`(프로젝트 루트까지 거슬러 올라감), 또는 상대 경로를 해석합니다.

두 가지 지시어로 기본 동작을 거부할 수 있습니다:

```yaml
# 1. 상속된 필드를 통째로 버리고, 처음부터 다시 정의
no_inherit: [tools, plugins]
tools:
  - { name: think, type: builtin }

# 2. 상속된 프롬프트 체인을 교체 (다음의 축약형:
#    no_inherit: [system_prompt, system_prompt_file])
prompt_mode: replace
system_prompt_file: prompts/brand_new.md
```

### `prompt_mode: replace`를 언제 쓰나

베이스 페르소나를 상속하지만 근본적으로 다른 목소리가 필요한 **서브에이전트**와 **테라리움 크리처**에 특히 유용합니다:

```yaml
# 크리처 설정 안의 서브에이전트 항목
subagents:
  - name: niche_responder
    base_config: "@kt-biome/subagents/response"
    prompt_mode: replace
    system_prompt_file: prompts/niche_persona.md
```

```yaml
# 기성 크리처를 팀 전문가로 재활용하는 테라리움 크리처
creatures:
  - name: reviewer
    base_config: "@kt-biome/creatures/critic"
    prompt_mode: replace
    system_prompt: |
      You are the team's lead reviewer. Speak only to approve or reject, with one-line reasoning.
```

기본값(`prompt_mode: concat`)은 베이스 프롬프트가 교체가 아니라 확장하고 싶은 일반 계약일 때 올바른 선택입니다.

### 리스트 항목을 재정의 vs 확장

`name` 충돌은 자식의 항목이 우선함을 의미합니다:

```yaml
base_config: "@kt-biome/creatures/general"
tools:
  - { name: bash, type: custom, module: ./tools/safe_bash.py, class: SafeBash }
```

자식의 `bash`는 베이스의 `bash`를 그 자리에서 교체하고, 상속된 다른 도구는 그대로 유지됩니다.

## 프롬프트 파일

시스템 프롬프트는 마크다운으로 유지하세요. 거기에는 *페르소나와 가이드라인*만 넣습니다 — 도구 목록, 호출 문법, 전체 도구 문서는 자동으로 집계됩니다.

```markdown
<!-- prompts/system.md -->
You are a focused SWE agent. Use tools immediately rather than narrating.
Prefer minimal diffs. Validate before declaring done.
```

템플릿 변수는 `prompt_context_files`에서 옵니다:

```yaml
prompt_context_files:
  style_guide: prompts/style.md
  today:       memory/today.md
```

`system.md` 안에서:

```
## Style guide
{{ style_guide }}

## Today
{{ today }}
```

집계기는 도구 목록, 프레임워크 힌트, 환경 정보, `CLAUDE.md`를 자동으로 덧붙입니다. 이것들을 직접 중복해서 넣지 마세요.

## 스킬 모드: 동적 vs 정적

- `skill_mode: dynamic`(기본값) — 도구는 프롬프트에 한 줄짜리 설명으로 나타납니다. 컨트롤러는 `info` 프레임워크 명령으로 전체 문서를 주문형으로 로드합니다.
- `skill_mode: static` — 모든 도구 문서를 앞단에 인라인으로 넣습니다(시스템 프롬프트가 더 커지고, 왕복 횟수는 줄어듭니다).

고정되고 감사 가능한 프롬프트를 원하는 경우가 아니라면 `dynamic`을 사용하세요.

절차적 스킬은 도구 문서와는 별개입니다. 발견된 패키지 스킬은 크리처가 `skills:`로 명시적으로 옵트인하기 전까지 기본적으로 비활성화됩니다. 프롬프트에는 모든 `SKILL.md` 본문이 아니라 바이트 예산이 적용된 스킬 색인만 들어갑니다.

## 도구 포맷

LLM이 도구를 호출하기 위해(그리고 프레임워크 명령을 실행하기 위해) 내보내는 문법을 제어합니다. 파서와 시스템 프롬프트의 프레임워크 힌트 블록에 적용됩니다.

`command=ls`로 `bash`를 호출하는 구체적인 예:

- `bracket`(기본값) — `[/name]`으로 열고 `[name/]`으로 닫으며, 인자는 `@@key=value` 줄로:
  ```
  [/bash]
  @@command=ls
  [bash/]
  ```
- `xml` — 속성을 가진 표준 태그 형식:
  ```
  <bash command="ls"></bash>
  ```
- `native` — 프로바이더 네이티브 함수 호출(OpenAI / Anthropic tool use). LLM은 텍스트 블록을 내보내지 않으며, API가 호출을 구조적으로 전달합니다.
- dict — 커스텀 구분자([설정 레퍼런스 — `tool_format`](../reference/configuration.md) 참고).

세 포맷은 서로 교체 가능합니다 — 사용하는 모델이 가장 잘 다루는 것을 고르세요. `native`는 주요 프로바이더에서 가장 안정적인 경향이 있고, `bracket`은 로컬 모델을 포함해 어디서나 동작합니다.

## 도구와 서브에이전트

```yaml
tools:
  - read                              # 축약형 = builtin
  - bash
  - name: my_tool                     # 커스텀 / 패키지 도구
    type: custom
    module: ./tools/my_tool.py
    class: MyTool
  - name: web_search
    options:
      max_results: 5
  # 범용 트리거를 설치 도구로 노출 — LLM이 이 도구 이름을 호출하여
  # 런타임에 설치할 수 있습니다. 프레임워크는 트리거 클래스를
  # `CallableTriggerTool`로 감싸며, 짧은 설명에 "**Trigger** — "을
  # 접두사로 붙여 LLM이 즉각적인 동작을 실행하는 것이 아니라
  # 오래 지속되는 부작용을 설치하고 있음을 알게 합니다.
  - { name: add_timer, type: trigger }
  - { name: watch_channel, type: trigger }
  - { name: add_schedule, type: trigger }

subagents:
  - worker
  - plan
  - name: my_specialist
    type: custom
    module: ./subagents/specialist.py
    config: SPECIALIST_CONFIG
    interactive: true                 # 부모 턴에 걸쳐 살아 있음
    can_modify: true
    options:
      budget_inherit: true
```

설치 가능한 트리거는 크리처별로 옵트인합니다 — `type: trigger` 항목이 하나도 없는 크리처는 런타임에 트리거를 설치할 수 없습니다. 각 범용 `BaseTrigger` 하위 클래스는 자체 `setup_tool_name`(예: `add_timer`), `setup_description`, `setup_param_schema`를 선언합니다. 직접 작성하려면 [커스텀 모듈 — 트리거](custom-modules.md)를 참고하세요.

전체 도구·서브에이전트 카탈로그는 [reference/builtins](../reference/builtins.md)를, 직접 작성하는 방법은 [커스텀 모듈](custom-modules.md)을 참고하세요.

네이티브 도구를 광고하는 프로바이더에서는, 일부 도구가 여기에 전혀 나열되지 않고도 나타날 수 있습니다. 예를 들어 Codex 기반 크리처는 크리처가 `disable_provider_tools`로 옵트아웃하지 않는 한 `image_gen`이 자동 주입됩니다.

## 트리거

```yaml
triggers:
  - type: timer
    options: { interval: 600 }
    prompt: "Health check: anything pending?"
  - type: channel
    options: { channel: alerts }
  - type: context
    options: { debounce_ms: 200 }
    prompt: "Context shifted — reconsider plan."
  - type: custom
    module: ./triggers/webhook.py
    class: WebhookTrigger
```

내장 타입: `timer`, `context`, `channel`, `custom`, `package`. 시계에 맞춘 스케줄러가 필요하면 대신 `add_schedule` 설치 도구를 옵트인하세요([도구와 서브에이전트](#도구와-서브에이전트) 참고). 모듈 문서: [concepts/modules/trigger](../concepts/modules/trigger.md).

## 시작 트리거

크리처가 시작될 때 한 번 발화합니다:

```yaml
startup_trigger:
  prompt: "Review the project status and plan today's work."
```

## 종료 조건

```yaml
termination:
  max_turns: 20
  max_duration: 300          # 초
  idle_timeout: 60           # 이벤트 없는 초 수
  keywords: ["DONE", "SHUTDOWN"]
```

충족된 조건이 하나라도 있으면 에이전트가 멈춥니다. `keywords`는 컨트롤러 출력에 대한 부분 문자열 매칭입니다.

정지 조건 대신 부모+서브에이전트 공유 턴 상한을 원하면, 크리처에 `max_iterations`를, 서브에이전트에 `budget_*` 옵션을 사용하세요.

## 세션 키

여러 크리처가 `session_key`를 설정하여 동일한 `Session`(스크래치패드 + 채널)을 공유할 수 있습니다:

```yaml
session_key: shared_workspace
```

기본값은 크리처의 `name`입니다. 테라리움 안에서는 각 크리처가 개별 `Session`과 공유 `Environment`를 갖습니다. [concepts/modules/session-and-environment](../concepts/modules/session-and-environment.md)를 참고하세요.

## 프레임워크 명령

컨트롤러는 프레임워크와 대화하는 인라인 지시어를 내보낼 수 있습니다(도구 왕복 없음). 이는 프레임워크 힌트 프롬프트 블록에 문서화되어 있습니다:

프레임워크 명령은 도구 호출과 동일한 문법 계열을 사용합니다 — 설정한 `tool_format`(bracket, XML, native) 중 어느 것이든. 기본 bracket 예시이며, 플레이스홀더는 맨 식별자로 표기합니다:

- `[/info]tool_or_subagent[info/]` — 전체 문서를 주문형으로 로드합니다.
- `[/read_job]job_id[read_job/]` — 백그라운드 작업의 출력을 읽습니다(본문에 `--lines N`과 `--offset M`을 받음).
- `[/jobs][jobs/]` — 실행 중인 작업을 ID와 함께 나열합니다.
- `[/wait]job_id[wait/]` — 백그라운드 작업이 끝날 때까지 현재 턴을 블록합니다.
- `[/skill]skill_name [args][skill/]` — 절차적 스킬 본문을 명시적으로 호출합니다.

명령 이름은 도구 이름과 네임스페이스를 공유합니다. 작업 출력 읽기 명령은 `read` 파일 리더 도구와 충돌하지 않도록 정확히 `read_job`이라고 부릅니다.

이것들이 에이전트가 스트리밍되는 도구 출력을 읽고, 외워 두지 않은 문서를 조회하고, 자신의 백그라운드 작업과 동기화하는 방법입니다.

## 사용자 명령

*사용자*가 CLI/TUI 프롬프트에 입력하는 슬래시 명령입니다. 내장:

| 명령 | 별칭 | 효과 |
|---|---|---|
| `/help` | `/h`, `/?` | 명령 목록 |
| `/status` | `/info` | 모델, 메시지, 도구, 작업, 컴팩션 상태 |
| `/clear` | | 대화 비우기 |
| `/model [name]` | `/llm` | LLM 프로필 나열 또는 전환 |
| `/compact` | | 수동 컴팩션 |
| `/regen` | `/regenerate` | 마지막 어시스턴트 턴 다시 실행 |
| `/plugin [list\|enable\|disable\|toggle] [name]` | `/plugins` | 수명 주기 플러그인 관리 |
| `/skill [list\|enable\|disable\|toggle\|show] [name]` | `/skills` | 절차적 스킬 관리 |
| `/<skill-name> [args]` | — | 활성화된 스킬의 직접 사용자 호출 경로 |
| `/exit` | `/quit`, `/q` | 정상 종료 |

커스텀 사용자 명령은 `builtins/user_commands/` 아래에 두거나 패키지 안에 담겨 배포됩니다. 작성법: [커스텀 모듈](custom-modules.md).

`/model`은 이제 정규화된 프로바이더 한정 이름을 선호하므로, 혼합 백엔드 설치에서는 `codex/gpt-5.5`와 `openai/gpt-5.4-api`가 가장 모호함이 적은 형태입니다.

## 입력과 출력

```yaml
input:
  type: cli                  # 또는: cli_nonblocking, tui, none, custom, package
  prompt: "> "
  exit_commands: ["exit", "quit"]

output:
  type: stdout               # 또는: stdout_prefixed, console_tts, dummy_tts, tui, custom, package
  named_outputs:
    discord:
      type: custom
      module: ./outputs/discord.py
      class: DiscordOutput
      options: { webhook_url: "${DISCORD_WEBHOOK}" }
```

`named_outputs`는 도구나 서브에이전트가 특정 싱크(예: Discord 웹훅, TTS, 파일)로 라우팅하게 해 줍니다. [concepts/modules/output](../concepts/modules/output.md)을 참고하세요.

## 크리처별 MCP 서버

```yaml
mcp_servers:
  - name: sqlite
    transport: stdio
    command: mcp-server-sqlite
    args: ["/var/db/my.db"]
  - name: docs_api
    transport: streamable_http
    url: https://mcp.example.com/mcp
```

MCP 도구는 메타 도구(`mcp_list`, `mcp_call`)를 통해 컨트롤러에 노출됩니다. 전체 안내: [MCP](mcp.md).

## 컴팩션

```yaml
compact:
  enabled: true
  threshold: 0.8             # 트리거 기준이 되는 max_tokens 비율
  target: 0.5                # 압축 목표
  keep_recent_turns: 5
  compact_model: gpt-4o-mini  # 요약 패스를 위한 재정의
```

컴팩션은 백그라운드에서 실행되며 컨트롤러를 블록하지 않습니다. [세션](sessions.md)과 [concepts/modules/memory-and-compaction](../concepts/modules/memory-and-compaction.md)을 참고하세요.

## 플러그인

수명 주기/프롬프트 플러그인을 이 크리처에만 붙입니다:

```yaml
plugins:
  - name: tool_timer
    type: custom
    module: ./plugins/tool_timer.py
    class: ToolTimer
  - name: project_rules
    type: package             # 설치된 패키지의 매니페스트에서 가져옴
```

[플러그인](plugins.md)을 참고하세요.

## 재사용을 위한 크리처 패키징

크리처 폴더를 패키지로 감쌉니다:

```
my-creatures/
  kohaku.yaml
  creatures/
    my-agent/
      config.yaml
      prompts/...
```

`kohaku.yaml`:

```yaml
name: my-creatures
version: "0.1.0"
description: "My shared creatures"
creatures:
  - name: my-agent
```

로컬(편집 가능)로 설치하거나 git을 통해 배포합니다:

```bash
kt install ./my-creatures -e
# 그런 다음:
kt run @my-creatures/creatures/my-agent
```

리포를 git에 푸시하면 누구나 `kt install <url>`을 할 수 있습니다. 전체 워크플로: [패키지](packages.md).

## 문제 해결

- **에이전트가 도구 호출 문법을 무시함.** `tool_format`을 확인하세요. `native`로 설정했다면, 기반 프로바이더가 이를 지원해야 합니다.
- **시스템 프롬프트에 도구 목록이 두 벌 있음.** `system.md`에 하나를 인라인으로 넣은 것입니다. 제거하세요 — 집계기가 자동으로 추가합니다.
- **상속한 크리처가 모든 것을 재정의함.** 스칼라에 대해서는 예상된 동작입니다. 베이스 리스트를 보존하려면, 자식 수준에서 다시 선언하지 마세요.
- **`base_config: "@pkg/..."`가 해석되지 않음.** `kt list`로 패키지가 설치되었는지 확인하세요. 패키지 참조는 `~/.kohakuterrarium/packages/` 아래에 있습니다.

## 함께 보기

- [설정](configuration.md) — 작업 중심 레시피.
- [커스텀 모듈](custom-modules.md) — 직접 만드는 도구/입력/출력/트리거/서브에이전트.
- [플러그인](plugins.md) — 모듈을 포크하지 않고 동작을 후킹.
- [패키지](packages.md) — 재사용을 위한 크리처 배포.
- [레퍼런스 / 설정](../reference/configuration.md) — 모든 필드.
