---
title: 설정
summary: 크리처, 테라리움, LLM 프로필, MCP 서버, 컴팩션, 플러그인, 출력 와이어링의 모든 설정 필드입니다.
tags:
  - reference
  - config
---

# 설정

크리처, 테라리움, LLM 프로필, MCP 서버, 패키지 매니페스트에 쓰이는 모든 설정 필드입니다. 파일 형식은 YAML(권장), JSON, TOML입니다. 모든 파일은 로드 시점에 `${VAR}` / `${VAR:default}` 환경 변수 보간을 지원합니다.

크리처와 테라리움의 관계 모델은 [경계 개념](../concepts/boundaries.md)을 참고하십시오. 실제 예시는 [설정 가이드](../guides/configuration.md)와 [크리처 가이드](../guides/creatures.md)를 참고하십시오.

## 경로 해석

다른 파일이나 패키지를 가리키는 설정 필드는 다음 순서로 해석됩니다.

1. `@<pkg>/<path-inside-pkg>` → `~/.kohakuterrarium/packages/<pkg>/<path-inside-pkg>`
   (editable 설치의 경우 `<pkg>.link`를 따라갑니다).
2. `creatures/<name>` 같은 프로젝트 상대 형식 → 현재 에이전트 폴더에서 프로젝트 루트까지 위로 올라가며 찾습니다.
3. 그 외에는 에이전트 폴더를 기준으로 상대 해석합니다(상속된 경우 base config 폴더로 fallback).

---

## 크리처 설정(`config.yaml`)

`kohakuterrarium.core.config.load_agent_config`가 로드합니다. 파일 조회 순서는 `config.yaml` → `config.yml` → `config.json` → `config.toml`입니다.

### 최상위 필드

| 필드 | 타입 | 기본값 | 필수 | 설명 |
|---|---|---|---|---|
| `name` | str | — | 예 | 크리처 이름입니다. `session_key`가 설정되지 않았을 때 기본 세션 키로 사용됩니다. |
| `version` | str | `"1.0"` | 아니요 | 정보 표시용입니다. |
| `base_config` | str | `null` | 아니요 | 상속할 부모 설정입니다(`@package/path`, `creatures/<name>` 또는 상대 경로). |
| `controller` | dict | `{}` | 아니요 | LLM/컨트롤러 블록입니다. [컨트롤러](#컨트롤러-블록)를 참고하십시오. |
| `system_prompt` | str | `"You are a helpful assistant."` | 아니요 | 인라인 시스템 프롬프트입니다. |
| `system_prompt_file` | str | `null` | 아니요 | 마크다운 프롬프트 파일 경로입니다. 에이전트 폴더 기준 상대 경로이며, 상속 체인을 따라 이어 붙입니다. |
| `prompt_context_files` | dict[str,str] | `{}` | 아니요 | Jinja 변수 → 파일 경로입니다. 프롬프트 렌더링 시 파일을 읽어 주입합니다. |
| `skill_mode` | str | `"dynamic"` | 아니요 | `dynamic`(`info` 프레임워크 명령으로 온디맨드 로드) 또는 `static`(전체 문서를 미리 포함)입니다. |
| `include_tools_in_prompt` | bool | `true` | 아니요 | 자동 생성된 도구 목록을 포함합니다. |
| `include_hints_in_prompt` | bool | `true` | 아니요 | 프레임워크 힌트(도구 호출 문법과 `info` / `read_job` / `jobs` / `wait` 명령 예시)를 포함합니다. |
| `max_messages` | int | `0` | 아니요 | 대화 제한입니다. `0` = 제한 없음입니다. |
| `ephemeral` | bool | `false` | 아니요 | 각 턴 뒤 대화를 비웁니다(그룹 채팅 모드). |
| `session_key` | str | `null` | 아니요 | 기본 세션 키(`name`)를 대체합니다. |
| `input` | dict | `{}` | 아니요 | 입력 모듈 설정입니다. [입력](#입력)을 참고하십시오. |
| `output` | dict | `{}` | 아니요 | 출력 모듈 설정입니다. [출력](#출력)을 참고하십시오. |
| `tools` | list | `[]` | 아니요 | 도구 항목입니다. [도구](#도구)를 참고하십시오. |
| `subagents` | list | `[]` | 아니요 | 서브에이전트 항목입니다. [서브에이전트](#서브에이전트)를 참고하십시오. |
| `triggers` | list | `[]` | 아니요 | 트리거 항목입니다. [트리거](#트리거)를 참고하십시오. |
| `compact` | dict | `null` | 아니요 | 컴팩션 설정입니다. [컴팩션](#컴팩션)을 참고하십시오. |
| `startup_trigger` | dict | `null` | 아니요 | 시작 시 한 번 실행되는 트리거입니다. `{prompt: "..."}`. |
| `termination` | dict | `null` | 아니요 | 종료 조건입니다. [종료](#종료)를 참고하십시오. |
| `max_subagent_depth` | int | `3` | 아니요 | 서브에이전트 최대 중첩 깊이입니다. `0` = 제한 없음입니다. |
| `tool_format` | str \| dict | `"bracket"` | 아니요 | `bracket`, `xml`, `native` 또는 사용자 지정 dict 형식입니다. `native`는 설정된 LLM provider가 구조화된 도구 호출을 지원해야 합니다. |
| `mcp_servers` | list | `[]` | 아니요 | 에이전트별 MCP 서버입니다. [MCP 서버](#에이전트-설정의-mcp-서버)를 참고하십시오. |
| `plugins` | list | `[]` | 아니요 | 라이프사이클 플러그인입니다. [플러그인](#플러그인)을 참고하십시오. |
| `no_inherit` | list[str] | `[]` | 아니요 | base 값을 병합하지 않고 대체할 키입니다. 예: `[tools, subagents]`. |
| `memory` | dict | `{}` | 아니요 | `memory.embedding.{provider,model}`입니다. [메모리](#메모리)를 참고하십시오. |
| `output_wiring` | list | `[]` | 아니요 | 크리처별 자동 턴 출력 라우팅입니다. [출력 와이어링](#출력-와이어링)을 참고하십시오. |
| `skills` | list[str] | `[]` | 아니요 | 패키지 skill 옵트인 목록입니다. 패키지 skill은 여기에 이름이 없으면 기본적으로 비활성화됩니다. `"*"`는 발견된 모든 패키지 skill을 활성화합니다. |
| `skill_index_budget_bytes` | int | `4096` | 아니요 | 시스템 프롬프트에 들어가는 auto-invoke 절차형 skill 인덱스의 바이트 예산입니다. |
| `framework_hint_overrides` | dict[str,str] | `{}` | 아니요 | 내장 프레임워크 힌트 문구 블록에 대한 크리처 수준 override 맵입니다. |
| `disable_provider_tools` | list[str] | `[]` | 아니요 | 활성 백엔드가 자동 주입하는 provider-native 도구를 사용하지 않도록 제외합니다. |
| `max_iterations` | int \| null | `null` | 아니요 | 부모 컨트롤러와 상속받는 서브에이전트가 공유하는 iteration 예산입니다. |
| `sanitize_orphan_tool_calls` | bool | `true` | 아니요 | provider에 history를 보내기 전에 고아 도구 호출/도구 결과 조각을 제거합니다. |

### 컨트롤러 블록

하위 호환성을 위해 모든 필드는 최상위에도 설정할 수 있습니다.

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `llm` | str | `""` | `~/.kohakuterrarium/llm_profiles.yaml`의 프로필 참조입니다(예: `gpt-5.4`, `claude-opus-4.7`). `claude-opus-4.7@reasoning=xhigh`처럼 인라인 variation selector를 포함할 수 있습니다. |
| `model` | str | `""` | `llm`이 없을 때 쓰는 인라인 model id입니다. `name@group=option` selector도 허용합니다. |
| `provider` | str | `""` | `model`이 설정되어 있고 같은 model id가 여러 백엔드에 묶여 있을 때 구분합니다(예: `openai` vs `openrouter`). |
| `variation_selections` | dict[str,str] | `{}` | 그룹별 variation override입니다. `{group_name: option_name}`. [Variation selector](#variation-selector)를 참고하십시오. |
| `variation` | str | `""` | 단일 option 선택의 축약형입니다. preset의 groups를 기준으로 해석됩니다. |
| `auth_mode` | str | `""` | 빈 값(자동), `codex-oauth` 등입니다. |
| `api_key_env` | str | `""` | 키를 담은 환경 변수입니다. |
| `base_url` | str | `""` | endpoint URL을 override합니다. |
| `temperature` | float | `0.7` | 샘플링 temperature입니다. |
| `max_tokens` | int \| null | `null` | 해석된 프로필의 `max_output`(응답별 출력 한도)에 매핑됩니다. `max_context`(전체 창)가 아닙니다. |
| `reasoning_effort` | str | `"medium"` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh`입니다. Codex는 직접 소비합니다. 다른 provider는 `extra_body`를 사용하십시오([provider별 `extra_body` 참고 사항](#provider별-extra_body-참고-사항) 참고). |
| `service_tier` | str | `null` | `priority`, `flex`입니다. |
| `extra_body` | dict | `{}` | 해석된 preset의 `extra_body`에 deep merge됩니다(preset이 이미 variation patch를 포함할 수 있습니다). |
| `skill_mode`, `include_tools_in_prompt`, `include_hints_in_prompt`, `max_messages`, `ephemeral`, `tool_format` | | | 최상위 필드를 미러링합니다. |

정규 model 식별자는 이제 `provider/name[@group=option,...]`입니다. 런타임은 이 전체 식별자를 저장하고 노출합니다(`/model`, session-info 이벤트, UI 표시). 따라서 `/model openai/gpt-5.4-api@reasoning=high` 같은 왕복이 안정적입니다.

턴마다 해석 순서는 다음과 같습니다(`llm/profiles.py:resolve_controller_llm` 참고).

1. `--llm` CLI 플래그가 YAML의 `controller.llm`보다 우선합니다.
2. 그 외에는 `controller.llm`을 사용합니다(preset 이름 + 선택적 `@group=option` selector).
3. 그 외에는 `controller.model`을 사용합니다. model id로 내장 및 사용자 preset registry와 대조합니다. `controller.provider`는 백엔드 간 충돌을 구분하며, `name@group=option` selector도 파싱합니다.
4. `llm`과 `model`이 모두 설정되지 않았다면 `llm_profiles.yaml`의 `default_model`으로 fallback합니다.
5. 프로필이 해석된 뒤 컨트롤러의 `temperature`, `reasoning_effort`, `service_tier`, `max_tokens`(`max_output`으로 재매핑), `extra_body`를 위에 겹칩니다. `extra_body`는 deep merge하고, 다른 override는 모두 스칼라 대체입니다.

### Variation selector

preset은 **variation groups**를 노출할 수 있습니다. 이는 `{group_name: {option_name: patch}}` 형태의 2단 dict로, 한 preset이 reasoning effort, speed, thinking level 같은 여러 조절값을 중복 항목 없이 제공하게 합니다. 선택은 preset 참조 문자열 안에서 하거나 컨트롤러의 명시적 dict 필드로 할 수 있습니다.

축약형(`--llm`, `controller.llm`, `controller.model`에서 사용 가능):

```text
claude-opus-4.7@reasoning=xhigh                 # 하나의 group = option
claude-opus-4.7@reasoning=xhigh,speed=fast      # 여러 group, 쉼표로 구분
claude-opus-4.7@xhigh                           # bare option, 자동으로
                                                # 유일하게 일치하는 group으로 해석
                                                # (모호하면 실패)
```

명시형(config에서 selector를 조립할 때 권장):

```yaml
controller:
  llm: claude-opus-4.7
  variation_selections:
    reasoning: xhigh
  # 또는 단일 option 축약형:
  variation: xhigh
```

규칙:

- bare 축약형(`@xhigh`)은 둘 이상의 group이 해당 option과 일치하면 거부됩니다. `@group=option`으로 명확히 지정하십시오.
- 알 수 없는 group 또는 option은 해석 시점에 오류를 냅니다.
- Variation patch는 `temperature`, `reasoning_effort`, `service_tier`, `max_context`, `max_output`, `extra_body` 루트에만 쓸 수 있습니다. 그 외는 거부됩니다.
- 서로 다른 group이 같은 dotted path에 충돌하면 오류를 냅니다. 두 선택이 모두 `extra_body.reasoning.effort`를 점유할 수는 없습니다.

preset별 group과 option 카탈로그는 [builtins.md - Variation groups](builtins.md#variation-groups)를 참고하십시오.

<a id="provider-specific-extra_body-notes"></a>

### provider별 `extra_body` 참고 사항

`extra_body`는 JSON 요청 본문에 deep merge됩니다. provider마다 reasoning/effort 조절값을 읽는 경로가 다릅니다. 해당 provider가 실제로 반영하는 조절값을 설정하십시오.

| Provider | 정규 경로 | 참고 |
|---|---|---|
| Codex (ChatGPT-OAuth) | 최상위 `reasoning_effort`, `service_tier` | `reasoning_effort`: `none\|low\|medium\|high\|xhigh`. 빠른 모드: `gpt-5.4`에서 `speed=fast` variation을 사용하십시오. 이는 `service_tier: priority`로 매핑됩니다. `service_tier: fast`를 그대로 설정하면 OpenAI API가 거부합니다. |
| OpenAI direct (`-api` presets) | `extra_body.reasoning.effort` | 전체 스케일은 `none\|low\|medium\|high\|xhigh`입니다. |
| OpenRouter (`-or` presets) | `extra_body.reasoning.effort` | 통합 스케일은 `minimal\|low\|medium\|high`입니다. `xhigh`는 일부 모델(Opus 4.7, GPT-5.x)에서만 반영됩니다. |
| Anthropic direct | `extra_body.output_config.effort` | Compat endpoint는 최상위 `reasoning_effort` / `service_tier`를 조용히 버립니다. Opus 4.7: `low\|medium\|high\|xhigh\|max`; Opus 4.6 / Sonnet 4.6: `low\|medium\|high\|max`. Haiku 4.5는 더 오래된 `thinking.budget_tokens`를 사용합니다. |
| Gemini direct | `extra_body.google.thinking_config.thinking_level` | `LOW\|MEDIUM\|HIGH`(Pro) 또는 `MINIMAL\|LOW\|MEDIUM\|HIGH`(Flash / Flash-Lite)입니다. |

Anthropic-via-OpenRouter(`claude-*-or`) preset은 `extra_body.cache_control: {type: ephemeral}`을 미리 포함합니다. 인라인 `controller.extra_body`는 그 위에 deep merge되며, 이를 비활성화하거나 대체할 수 있습니다.

Anthropic-compatible endpoint도 `extra_body.disable_prompt_caching: true`를 설정하지 않는 한 시스템 메시지와 마지막 세 개의 비도구 대화 메시지에 자동 prompt-caching marker를 적용합니다.

### 입력

Dict 필드: `{type, module?, class?, options?, ...type-specific keys}`.

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `type` | str | `"cli"` | `cli`, `cli_nonblocking`, `tui`, `none`, `custom`, `package`입니다. 오디오/ASR 입력은 custom/package 모듈입니다. |
| `module` | str | — | `custom`(예: `./custom/input.py`) 또는 `package`(예: `pkg.mod`)에 사용합니다. |
| `class` | str | — | 인스턴스화할 클래스입니다. YAML 키는 `class`이고, loader는 이를 dataclass의 `class_name` 속성에 저장합니다. |
| `options` | dict | `{}` | 모듈별 옵션입니다. |
| `prompt` | str | `"> "` | CLI 프롬프트입니다(plain `cli` 입력 전용이며 Rich CLI와 TUI에서는 무시됩니다). |
| `exit_commands` | list[str] | `[]` | 종료를 트리거하는 문자열입니다. |

### 출력

기본 출력과 선택적 `named_outputs` side channel(예: Discord webhook)을 지원합니다.

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `type` | str | `"stdout"` | `stdout`, `stdout_prefixed`, `console_tts`, `dummy_tts`, `tui`, `custom`, `package`입니다. |
| `module` | str | — | `custom`/`package` 출력 모듈에 사용합니다. |
| `class` | str | — | 인스턴스화할 클래스입니다. YAML 키는 `class`이고, loader는 이를 dataclass의 `class_name` 속성에 저장합니다. |
| `options` | dict | `{}` | 모듈별 옵션입니다. |
| `controller_direct` | bool | `true` | 컨트롤러 텍스트를 기본 출력으로 라우팅합니다. |
| `named_outputs` | dict[str, OutputConfigItem] | `{}` | 이름이 있는 side output입니다. 각 항목은 기본 출력과 같은 구조입니다. |

### 도구

도구 항목 목록입니다. 각 항목은 dict이거나 해당 이름의 내장 도구를 뜻하는 축약 문자열입니다.

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `name` | str | — | 도구 이름입니다(필수). `type: trigger`의 경우 트리거의 `setup_tool_name`과 일치해야 합니다. |
| `type` | str | `"builtin"` | `builtin`, `trigger`, `custom`, `package`입니다. |
| `module` | str | — | `custom`(예: `./custom/tools/my_tool.py`) 또는 `package`에 사용합니다. |
| `class` | str | — | `custom`/`package`에서 인스턴스화할 클래스입니다. YAML 키는 `class`이고 dataclass의 `class_name` 속성에 저장됩니다. |
| `doc` | str | — | skill 문서 파일을 override합니다. |
| `options` | dict | `{}` | 도구별 옵션입니다. 내장 도구의 경우 `timeout`, `max_output`, `working_dir`, `env`, `notify_controller_on_background_complete` 같은 최상위 키는 `ToolConfig`에 매핑되고, 나머지 키는 `config.extra`에 남습니다. |

도구 타입:

- `builtin` - `name`으로 내장 도구 카탈로그에서 해석합니다.
- `trigger` - 범용 trigger 클래스를 LLM이 호출 가능한 setup 도구로 노출합니다. `name`은 트리거의 `setup_tool_name`과 일치해야 합니다. 제공되는 setup 도구: `add_timer`(TimerTrigger), `watch_channel`(ChannelTrigger), `add_schedule`(SchedulerTrigger).
- `custom` / `package` - `module` + `class`에 있는 클래스를 로드합니다.

Provider-native 도구는 활성 백엔드의 `provider_native_tools` 선언에서 자동 주입됩니다. 크리처가 도구별 조절값을 override하려는 경우가 아니라면 이런 도구를 `tools:` 아래에 나열할 필요가 없습니다. 제공되는 예시는 Codex 기반 크리처용 `image_gen`입니다.

축약형:

```yaml
tools:
  - bash
  - read
  - write
```

### 서브에이전트

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `name` | str | — | 서브에이전트 식별자입니다. |
| `type` | str | `"builtin"` | `builtin`, `custom`, `package`입니다. |
| `module` | str | — | `custom`/`package`에 사용합니다. |
| `config` | str | — | 모듈 안의 이름 있는 config 객체입니다(예: `MY_AGENT_CONFIG`). YAML 키는 `config`이고 dataclass의 `config_name` 속성에 저장됩니다. |
| `description` | str | — | 부모 프롬프트에 사용되는 설명입니다. |
| `tools` | list[str] | `[]` | 이 서브에이전트가 사용할 수 있는 도구입니다. |
| `can_modify` | bool | `false` | 서브에이전트가 변경 작업을 수행할 수 있는지 여부입니다. |
| `interactive` | bool | `false` | 턴을 넘어 살아 있으면서 context update를 받습니다. |
| `options` | dict | `{}` | 서브에이전트별 옵션입니다. `notify_controller_on_background_complete` 같은 인라인 서브에이전트 설정 필드는 `SubAgentConfig`가 지원할 때 여기에서 읽습니다. |

축약형: bare string은 내장 서브에이전트 이름으로 취급됩니다.

```yaml
subagents:
  - explore
  - worker
```

YAML 전용 인라인 설정: `module`/`config` 없이 `type: custom`을 사용합니다. 알 수 없는 entry 필드는 `SubAgentConfig.from_dict`로 전달됩니다.

```yaml
subagents:
  - name: dependency_mapper
    type: custom
    system_prompt: "Map dependencies and return a compact summary."
    tools: [glob, grep, read, tree]
    default_plugins: ["auto-compact"]
    plugins:
      - name: budget
        options:
          turn_budget: [40, 60]
          tool_call_budget: [75, 100]
```

내장 서브에이전트는 이미 `default_plugins: ["auto-compact"]`와 `turn_budget: [40, 60]`, `tool_call_budget: [75, 100]`, 그리고 `walltime_budget` 없음으로 설정된 `budget` 플러그인을 선언합니다.

백그라운드 완료 참고:

```yaml
tools:
  - name: web_fetch
    type: builtin
    notify_controller_on_background_complete: false

subagents:
  - name: research
    type: builtin
    notify_controller_on_background_complete: false
```

이 플래그가 `false`로 설정되어도 백그라운드 작업은 일반 activity/log/output update를 계속 내보내지만, 완료 시 컨트롤러 루프로 새 이벤트를 다시 밀어 넣지는 않습니다.

서브에이전트 option 필드에는 런타임 및 공유 예산 제어도 포함됩니다.

- `default_plugins: ["auto-compact"]` - `compact.auto`로 확장됩니다. 서브에이전트에 자동 트리거되어야 하는 `compact:` 블록이 있을 때 사용하십시오.
- `plugins: [{name: budget, options: {...}}]` - 통합 런타임 예산 플러그인입니다. 옵션에는 `turn_budget: [soft, hard]`, `tool_call_budget: [soft, hard]`, 그리고 선택적 `walltime_budget: [soft, hard]`(초)가 포함됩니다.
- `budget_inherit: true`(기본값) - 부모의 공유 legacy iteration 예산이 있으면 자식이 재사용합니다.
- `budget_allocation: N` - 자식이 `N`턴의 새 독립 legacy 예산을 받습니다.
- `budget_inherit: false`이고 allocation이 없음 - 자식은 부모의 공유 legacy 예산 없이 실행됩니다.

### 트리거

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `type` | str | — | `timer`, `context`, `channel`, `custom`, `package`입니다. |
| `module` | str | — | `custom`/`package`에 사용합니다. |
| `class` | str | — | 인스턴스화할 클래스입니다. YAML 키는 `class`이고 dataclass의 `class_name` 속성에 저장됩니다. |
| `prompt` | str | — | 트리거가 실행될 때 주입할 기본 프롬프트입니다. |
| `options` | dict | `{}` | 트리거별 옵션입니다. |

타입별 공통 옵션:

- `timer`: `interval`(초), `immediate`(bool, 기본값 `false`).
- `context`: `debounce_ms`(int, 기본값 `100`) - debounce가 적용된 context-update trigger입니다.
- `channel`: `channel`(이름), `filter_sender`(선택 사항).

시계에 정렬된 scheduler가 필요하다면 `triggers:` 목록에 선언하지 말고 `type: trigger, name: add_schedule`인 `tools` 항목을 통해 `SchedulerTrigger`를 LLM 호출 가능한 setup 도구로 노출하십시오([도구](#도구) 참고).

### 컴팩션

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `enabled` | bool | `true` | 컴팩션을 켭니다. |
| `max_tokens` | int | profile-default | 목표 토큰 상한입니다. |
| `threshold` | float | `0.8` | `max_tokens`의 어느 비율에서 컴팩션을 시작할지입니다. |
| `target` | float | `0.4` | 컴팩션 후 목표 비율입니다. |
| `keep_recent_turns` | int | `8` | 원문 그대로 보존할 턴 수입니다. |
| `compact_model` | str | controller's model | 요약에 사용할 LLM을 override합니다. |

<a id="output-wiring"></a>

### 출력 와이어링

프레임워크 수준 라우팅 항목 목록입니다. 각 턴이 끝날 때 프레임워크는 `creature_output` `TriggerEvent`를 만들고, 이를 각 대상 크리처의 이벤트 큐에 직접 밀어 넣습니다. 채널은 완전히 우회합니다. 논의는 [테라리움 가이드 - 출력 와이어링](../guides/terrariums.md#output-wiring)과 [patterns.md - pattern 1b](../concepts/patterns.md)를 참고하십시오. 이 절은 설정 레퍼런스입니다.

항목 필드:

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `to` | str | — | 대상 크리처 이름 또는 특수 문자열 `"root"`입니다. |
| `with_content` | bool | `true` | `false`이면 이벤트가 빈 `content`를 담습니다(metadata-only ping). |
| `prompt` | str \| null | `null` | 수신자의 프롬프트 override 템플릿입니다. 설정하지 않으면 `with_content`에 따라 기본 템플릿을 사용합니다. |
| `prompt_format` | `simple` \| `jinja` | `"simple"` | `simple`은 `str.format_map`을 사용하고, `jinja`는 조건문 / 필터를 위해 `prompt.template` renderer를 사용합니다. |

사용 가능한 템플릿 변수(두 형식 모두): `source`, `target`, `content`, `turn_index`, `source_event_type`, `with_content`.

축약형 - bare string은 `{to: <str>, with_content: true}`의 sugar입니다.

```yaml
output_wiring:
  - runner                                   # 축약형
  - { to: root, with_content: false }        # lifecycle ping
  - to: analyzer
    prompt: "[From coder] {content}"         # simple(기본값)
  - to: critic
    prompt: "{{ source | upper }}: {{ content }}"
    prompt_format: jinja
```

참고:

- 크리처가 테라리움 안에서 실행될 때만 의미가 있습니다. 독립 실행 크리처에 `output_wiring`이 설정되어 있어도 아무것도 내보내지 않습니다(resolver는 테라리움 런타임이 붙이며, 독립 에이전트는 한 번만 로그를 남기는 no-op resolver를 받습니다).
- 알 수 없거나 중지된 대상은 로그에 기록되고 건너뜁니다. 소스 크리처의 turn-finalisation으로 예외를 올리지 않습니다.
- 소스의 `_finalize_processing`은 즉시 끝까지 실행됩니다. 각 대상의 `_process_event`는 자체 `asyncio.Task`에서 실행되므로 느린 수신자가 소스를 막지 않습니다.

### 종료

0이 아닌 threshold는 모두 적용됩니다. 키워드 매칭은 출력에 키워드가 포함되면 에이전트를 중지합니다.

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `max_turns` | int | `0` | |
| `max_tokens` | int | `0` | |
| `max_duration` | float | `0` | 초입니다. |
| `idle_timeout` | float | `0` | 이벤트가 없는 초입니다. |
| `keywords` | list[str] | `[]` | 대소문자를 구분하는 substring match입니다. |

내장 종료 검사가 먼저 실행됩니다. 그 뒤 플러그인이 프로그래밍 방식으로 추가 termination voter를 제공할 수 있습니다. 양성 vote가 하나라도 있으면 run이 중지됩니다.

### 에이전트 설정의 MCP 서버

에이전트별 MCP 서버입니다. 에이전트 시작 시 연결됩니다. `~/.kohakuterrarium/mcp_servers.yaml`의 전역 카탈로그(`kt config mcp`가 관리)는 같은 schema를 사용합니다. 에이전트는 config별로 필요한 서버를 선언합니다.

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `name` | str | — | 서버 식별자입니다. |
| `transport` | `stdio` \| `streamable_http` \| `http` \| `sse` | `stdio` | Transport입니다. 최신 HTTP MCP에는 `streamable_http`가 권장됩니다. `http`/`sse`는 legacy SSE alias입니다. |
| `command` | str | — | stdio 실행 파일입니다. |
| `args` | list[str] | `[]` | stdio 인자입니다. |
| `env` | dict[str,str] | `{}` | stdio 환경 변수입니다. |
| `url` | str | — | `streamable_http`, `http`, `sse` transport의 URL입니다. |

### 플러그인

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `name` | str | — | 플러그인 식별자입니다. |
| `type` | str | `"builtin"` | `builtin`, `custom`, `package`입니다. |
| `module` | str | — | `custom`(예: `./custom/plugins/my.py`) 또는 `package`에 사용합니다. |
| `class` or `class_name` | str | — | 인스턴스화할 클래스입니다. 플러그인은 두 키를 모두 허용합니다(`bootstrap/plugins.py` 참고). 다른 모든 모듈 종류는 `class`를 사용합니다. |
| `description` | str | — | 자유 형식 metadata입니다. |
| `options` | dict | `{}` | 플러그인별 옵션입니다. |

축약형: bare string은 package-resolved 플러그인 이름으로 취급됩니다.

플러그인은 런타임에 컨트롤러 명령과 termination voter도 추가할 수 있습니다. 이는 Python 수준 extension point이며 크리처의 YAML 필드가 아닙니다.

### 메모리

```yaml
memory:
  embedding:
    provider: model2vec       # 또는 sentence-transformer, api
    model: "@best"            # preset alias 또는 HuggingFace path
```

Provider 옵션:

- `model2vec`(기본값, torch 의존성 없음).
- `sentence-transformer`(torch 기반, 더 높은 품질).

Preset alias: `@tiny`, `@base`, `@retrieval`, `@best`, `@multilingual`, `@multilingual-best`, `@science`, `@nomic`, `@gemma`.

### 상속 규칙

`base_config`는 위의 경로 규칙으로 해석됩니다. 병합은 모든 필드에 대해 하나의 통합 규칙 집합을 따릅니다.

- **스칼라** - 자식이 override합니다.
- **Dict**(`controller`, `input`, `output`, `memory`, `compact`, ...) - shallow merge합니다. 자식 키가 최상위에서 override합니다.
- **Identity-keyed list**(`tools`, `subagents`, `plugins`, `mcp_servers`, `triggers`) - `name` 기준으로 union합니다. 이름 충돌 시 **자식이 우선**하며 base 항목을 제자리에서 대체합니다(base 순서는 보존). `name` 값이 없는 항목은 이어 붙입니다.
- **그 밖의 list** - 자식이 base를 대체합니다.
- **프롬프트 파일** - `system_prompt_file`은 체인을 따라 이어 붙고, 인라인 `system_prompt`는 마지막에 추가됩니다.

기본값에서 벗어나는 지시자는 두 가지입니다.

| 지시자 | 효과 |
|-----------|--------|
| `no_inherit: [field, …]` | 나열한 각 필드의 상속 값을 버립니다. 스칼라, dict, identity list, 프롬프트 체인에 일관되게 적용됩니다. |
| `prompt_mode: concat \| replace` | `concat`(기본값)은 상속된 프롬프트 파일 체인 + 인라인을 유지합니다. `replace`는 상속된 프롬프트를 지웁니다. `no_inherit: [system_prompt, system_prompt_file]`의 sugar입니다. |

**예시.**

전체 목록을 대체하지 않고 상속된 도구 하나를 override합니다.

```yaml
base_config: "@kt-biome/creatures/swe"
tools:
  - { name: bash, type: custom, module: ./tools/safe_bash.py, class: SafeBash }
```

깨끗하게 시작합니다. 상속된 도구를 전부 버립니다.

```yaml
base_config: "@kt-biome/creatures/general"
no_inherit: [tools]
tools:
  - { name: think, type: builtin }
```

특화된 persona를 위해 프롬프트를 완전히 대체합니다.

```yaml
base_config: "@kt-biome/creatures/general"
prompt_mode: replace
system_prompt_file: prompts/niche.md
```

### 파일 관례

```
creatures/<name>/
  config.yaml           # 필수
  prompts/system.md     # 참조하는 경우
  tools/                # custom tool modules(관례)
  memory/               # context files(관례)
  subagents/            # custom sub-agent configs(관례)
```

이 하위 폴더 이름은 관례일 뿐입니다. loader는 `ModuleLoader`를 통해 각 `module:` 경로를 에이전트 폴더 기준으로 해석합니다. `tools/` 또는 `subagents/`를 자동 스캔하지 않으므로 모든 custom 모듈은 `config.yaml`에 선언해야 합니다.

---

## 테라리움 설정(`terrarium.yaml`)

`kohakuterrarium.terrarium.config.load_terrarium_config`가 로드합니다.

```yaml
terrarium:
  name: str
  root:                  # 선택 사항 - 특권을 가진 사용자-facing 노드를 지정
    base_config: str     # 또는 임의의 AgentConfig 필드를 인라인으로 지정
    ...
  creatures:
    - name: str
      base_config: str   # legacy alias: `config:`
      channels:
        listen: [str]
        can_send: [str]
      output_log: bool         # 기본값 false
      output_log_size: int     # 기본값 100
      ...                      # 임의의 AgentConfig override
  channels:
    <name>:
      description: str
    # 또는 축약형 - string = description:
    # <name>: "description"
```

> 모든 graph channel은 broadcast입니다. 모든 listener가 모든 send를 받습니다. 이전에 지원되던 `type:` 필드는 engine layer에서 무시됩니다. 새 config에서는 생략해야 합니다.

테라리움 필드 요약:

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `name` | str | — | 테라리움 이름입니다. |
| `root` | object | `null` | 특권을 가진 사용자-facing 노드로 승격되는 선택적 인라인 agent config입니다. group tools와 표준 `report_to_root` wiring을 받습니다. |
| `creatures` | list | `[]` | 테라리움 안에서 실행되는 크리처입니다. |
| `channels` | dict | `{}` | 공유 채널 선언입니다. |

크리처 항목 필드(예: `system_prompt_file`, `controller`, `output_wiring` 등 임의의 AgentConfig 필드도 인라인으로 허용):

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `name` | str | — | 크리처 이름입니다. |
| `base_config`(또는 `config`) | str | — | 설정 경로(agent config)입니다. |
| `channels.listen` | list[str] | `[]` | 크리처가 소비하는 채널입니다. |
| `channels.can_send` | list[str] | `[]` | 크리처가 publish할 수 있는 채널입니다. |
| `output_log` | bool | `false` | 크리처별 stdout을 캡처합니다. |
| `output_log_size` | int | `100` | 크리처별 로그 버퍼의 최대 줄 수입니다. |
| `output_wiring` | list | `[]` | 이 크리처의 turn-end 출력을 다른 크리처로 자동 전달하는 프레임워크 수준 기능입니다. 항목 구조는 [출력 와이어링](#출력-와이어링)을 참고하십시오. |

채널 항목 필드:

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `type` | `queue` \| `broadcast` | `queue` | 전달 semantics입니다. |
| `description` | str | `""` | 채널 topology 프롬프트에 문서화됩니다. |

자동 생성 채널:

- 크리처마다 하나의 채널이 생성되며, 이름은 해당 크리처 이름입니다(`send_channel`을 통한 direct message).
- `root:`가 설정되면 `report_to_root` 채널이 생성됩니다. 다른 모든 크리처는 이 채널로 보낼 수 있도록 wiring되고, root만 listen합니다.

Root(특권을 가진 사용자-facing 노드):

- 특권 [group tools](../concepts/glossary.md#group-tools)
  (`group_add_node`, `group_remove_node`, `group_start_node`,
  `group_stop_node`, `group_channel`, `group_wire`, `group_status`)가 강제로 등록됩니다.
- 모든 크리처 채널을 자동 listen하고 `report_to_root`를 받습니다.
- 상속 / 병합 규칙은 크리처와 같습니다.

---

## LLM 프로필(`~/.kohakuterrarium/llm_profiles.yaml`)

```yaml
version: 3
default_model: <preset name>

backends:
  <provider-name>:
    backend_type: openai | anthropic | codex  # transport implementation
    base_url: str
    api_key_env: str
    provider_name: str                  # native tools용 compatibility identity
    provider_native_tools: [str, ...]   # 이 backend가 제공하는 자동 주입 native tools

presets:
  <preset-name>:
    provider: <backend-name>   # backends 또는 built-in 참조
    model: str                 # model id
    max_context: int           # 기본값 256000
    max_output: int            # 기본값 65536
    temperature: float         # 선택 사항
    reasoning_effort: str      # none | minimal | low | medium | high | xhigh
    service_tier: str          # priority | flex
    extra_body: dict
    variation_groups:          # 선택 사항 - Variation selector 참고
      <group>:
        <option>:
          <dotted.path>: value
```

정규 `backend_type` 값:

- `openai` - OpenAI-compatible `/chat/completions` endpoint입니다.
- `anthropic` - 공식 `anthropic` Python 패키지를 통해 Anthropic-compatible Messages API endpoint(Claude, MiniMax의 `/anthropic/v1/messages`, compatible proxy)를 사용합니다.
- `codex` - ChatGPT 구독 Codex OAuth입니다.

Legacy `codex-oauth`는 하위 호환성을 위해 허용되며 `codex`로 정규화됩니다.

내장 provider 이름(`codex`, `openai`, `openrouter`, `anthropic`, `gemini`, `mimo`)은 삭제할 수 없습니다. 해당 base URL과 `api_key_env` 값은 내장 기본값으로 고정됩니다. 에이전트별 `controller.base_url` / `controller.api_key_env` override는 계속 동작합니다.


### 사용자 지정 LLM backend provider 추가

대부분의 provider는 backend entry와 preset 하나만 있으면 됩니다.

```yaml
backends:
  minimax-anthropic:
    backend_type: anthropic
    base_url: https://api.minimax.io/anthropic
    api_key_env: MINIMAX_API_KEY

presets:
  minimax-anthropic:
    minimax-m2.7:
      model: MiniMax-M2.7
      max_context: 200000
      max_output: 2048
```

OpenAI-compatible `/chat/completions` API를 노출하는 provider에는 `backend_type: openai`를 사용하고, Anthropic-compatible `/v1/messages` API를 노출하는 provider에는 `backend_type: anthropic`을 사용하십시오. API 키는 먼저 `~/.kohakuterrarium/api_keys.yaml`(`kt login <provider-name>` / `kt config key set <provider-name>`)에서 해석되고, 그다음 `api_key_env`에서 해석됩니다. Anthropic backend preset은 `extra_body`를 통해 SDK request field를 전달할 수 있습니다. provider beta header는 preset의 `extra_body.extra_headers`에 설정하십시오.

코드에 새 transport implementation을 추가하려면 `src/kohakuterrarium/llm/` 아래에 `BaseLLMProvider` 서브클래스를 만들고, KohakuTerrarium의 OpenAI-shaped 내부 message dict를 사용해 `_stream_chat()`과 `_complete_chat()`을 구현하십시오. backend type을 `validate_backend_type()`에 추가하고, 해석된 `LLMProfile.backend_type`이 이를 인스턴스화하도록 `bootstrap/llm.py`를 확장하십시오. Provider별 request/response 변환은 그 경계에 두어야 합니다. 한 provider 때문에 controller나 conversation storage를 바꾸지 마십시오.

사용자 지정 backend는 다음도 선언할 수 있습니다.

- `provider_name` - provider-native 도구가 이 backend를 지원하는지 확인할 때 사용하는 compatibility identity입니다.
- `provider_native_tools` - 이 backend를 사용하는 크리처에 자동 주입할 내장 provider-native 도구입니다.

제공되는 모든 preset은 [builtins.md - LLM presets](builtins.md#llm-presets)를 참고하십시오. preset별 카탈로그는 [builtins.md - Variation groups](builtins.md#variation-groups), 컨트롤러 config에서 특정 variation을 고르는 방법은 [Variation selector](#variation-selector)를 참고하십시오.

---

## MCP 서버 카탈로그(`~/.kohakuterrarium/mcp_servers.yaml`)

전역 MCP registry로, 에이전트별 `mcp_servers:`의 대안입니다.

```yaml
- name: sqlite
  transport: stdio
  command: mcp-server-sqlite
  args: ["/path/to/db"]
  env: {}
- name: web_api
  transport: streamable_http
  url: https://mcp.example.com/mcp
  env: { API_KEY: ${MCP_API_KEY} }
```

필드:

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `name` | str | — | 고유 식별자입니다. |
| `transport` | `stdio` \| `streamable_http` \| `http` \| `sse` | `stdio` | Transport입니다. 최신 HTTP MCP에는 `streamable_http`가 권장됩니다. `http`/`sse`는 legacy SSE alias입니다. |
| `command` | str | — | stdio 실행 파일입니다. |
| `args` | list[str] | `[]` | stdio 인자입니다. |
| `env` | dict[str,str] | `{}` | stdio 환경 변수입니다. |
| `url` | str | — | `streamable_http`, `http`, `sse` transport의 URL입니다. |

---

## 패키지 매니페스트(`kohaku.yaml`)

```yaml
name: my-package
version: "1.0.0"
description: "..."
creatures:
  - name: researcher
terrariums:
  - name: research_team
tools:
  - name: my_tool
    module: my_package.tools
    class: MyTool
plugins:
  - name: my_plugin
    module: my_package.plugins
    class: MyPlugin
io:
  - name: discord_input
    module: my_package.io.discord
    class: DiscordInput
triggers:
  - name: webhook
    module: my_package.triggers.webhook
    class: WebhookTrigger
skills:
  - name: repo-surgery
    path: skills/repo-surgery
commands:
  - name: handoff
    module: my_package.commands.handoff
    class: HandoffCommand
user_commands:
  - name: deploy
    module: my_package.user_commands.deploy
    class: DeployCommand
prompts:
  - name: git-safety
    path: prompts/git-safety.md
framework_hints:
  framework.execution_model.dynamic: "..."
llm_presets:
  - name: my_preset
python_dependencies:
  - requests>=2.28.0
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `name` | str | 패키지 이름입니다. `~/.kohakuterrarium/packages/<name>/`에 설치됩니다. |
| `version` | str | Semver입니다. |
| `description` | str | 자유 형식입니다. |
| `creatures` | list | `[{name}]` - `creatures/<name>/` 아래의 크리처 config입니다. |
| `terrariums` | list | `[{name}]` - `terrariums/<name>/` 아래의 테라리움 config입니다. |
| `tools` | list | `[{name, module, class}]` - 제공되는 도구 클래스입니다. |
| `plugins` | list | `[{name, module, class}]` - 제공되는 플러그인입니다. |
| `io` | list | `[{name, module, class}]` - 패키지 이름으로 해석되는 제공 input/output 모듈입니다. |
| `triggers` | list | `[{name, module, class}]` - 제공되는 트리거 클래스입니다. |
| `skills` | list | `[{name, path, description?}]` - 제공되는 절차형 skill 번들입니다. |
| `commands` | list | `[{name, module, class, override?}]` - 컨트롤러 `##name##` 명령입니다. |
| `user_commands` | list | `[{name, module, class}]` - 사용자-facing slash command입니다. |
| `prompts` / `templates` | list | `[{name, path}]` - Jinja `{% include %}`용 재사용 가능 프롬프트 fragment입니다. |
| `framework_hints` | dict[str,str] | 프레임워크 힌트 문구 블록에 대한 패키지 수준 override 맵입니다. |
| `llm_presets` | list | `[{name}]` - 제공되는 LLM preset입니다(값은 패키지 안에 있음). |
| `python_dependencies` | list[str] | Pip requirement 문자열입니다. |

설치 모드:

- `kt install <git_url>` - clone합니다.
- `kt install <path>` - copy합니다.
- `kt install <path> -e` - source를 가리키는 `<name>.link` pointer를 씁니다.

---

## API-key 저장소(`~/.kohakuterrarium/api_keys.yaml`)

`kt login`과 `kt config key set`이 관리합니다. 형식:

```yaml
openai: sk-...
openrouter: sk-or-...
anthropic: sk-ant-...
```

해석 순서: 저장된 파일 → 환경 변수(`api_key_env`) → 빈 값.

---

## 같이 보기

- 개념: [경계](../concepts/boundaries.md),
  [에이전트 구성](../concepts/foundations/composing-an-agent.md),
  [멀티 에이전트 개요](../concepts/multi-agent/README.md).
- 가이드: [설정](../guides/configuration.md),
  [크리처](../guides/creatures.md),
  [테라리움](../guides/terrariums.md).
- 레퍼런스: [CLI](cli.md), [내장 기능](builtins.md),
  [Python](python.md).
