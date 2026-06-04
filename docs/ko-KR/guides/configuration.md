---
title: 설정 작성하기
summary: 크리처 설정의 형태, 상속, 프롬프트 체인, 그리고 일상적인 작성에서 가장 중요한 필드들.
tags:
  - guides
  - config
  - creature
---

# 설정

레퍼런스의 모든 필드를 읽지 않고도 기존 크리처(creature)를 손보거나 새 크리처를 와이어링하고 싶은 독자를 위한 문서입니다.

크리처 설정은 YAML입니다(JSON/TOML도 지원). 각 최상위 키는 `AgentConfig` 필드에 매핑되며, `controller`, `input`, `output` 같은 하위 블록은 자체 필드를 가진 데이터클래스입니다. 이 가이드는 작업 중심입니다 — 전체 필드 목록은 [reference/configuration](../reference/configuration.md)을 참고하세요.

개념 입문: [크리처](creatures.md), [에이전트 조립하기](../concepts/foundations/composing-an-agent.md).

환경 변수 보간(interpolation)은 어디서나 동작합니다: `${VAR}` 또는 `${VAR:default}`.

## 모델은 어떻게 전환하나요?

`~/.kohakuterrarium/llm_profiles.yaml`에서 프리셋을 고르세요(또는 `kt config llm add`로 하나 추가):

```yaml
controller:
  llm: claude-opus-4.7
  reasoning_effort: high
```

프리셋의 **변형(variation)** 을 고정할 수도 있습니다 — 내장 프리셋은 `reasoning`, `speed`, `thinking` 같은 그룹을 노출합니다([reference/builtins — 변형 그룹](../reference/builtins.md#variation-groups) 참고):

```yaml
controller:
  llm: claude-opus-4.7@reasoning=xhigh
  # 또는, 명시적 형식
  variation_selections:
    reasoning: xhigh
```

각 프로바이더는 노력(effort) 조절 노브를 서로 다른 경로에 노출합니다. Codex의 경우 `reasoning_effort`, OpenAI 다이렉트 및 OpenRouter의 경우 `extra_body.reasoning.effort`, Anthropic 다이렉트의 경우 `extra_body.output_config.effort`, Gemini 다이렉트의 경우 `extra_body.google.thinking_config.thinking_level`을 설정합니다. 변형은 이를 대신 와이어링해 줍니다. 직접 수동으로 설정한다면 [reference/configuration — 프로바이더별 `extra_body` 노트](../reference/configuration.md#provider-specific-extra_body-notes)를 참고하세요.

또는 한 번의 실행에 대해 커맨드 라인에서 재정의:

```bash
kt run path/to/creature --llm gpt-5.4
```

완전히 인라인 설정을 원한다면(프로필 파일 없이), `model` + `api_key_env` + `base_url`을 사용하세요:

```yaml
controller:
  model: gpt-4o
  api_key_env: OPENAI_API_KEY
  base_url: https://api.openai.com/v1
  temperature: 0.3
```

## OOTB 크리처에서 어떻게 상속하나요?

```yaml
name: my-swe
base_config: "@kt-biome/creatures/swe"
controller:
  reasoning_effort: xhigh
tools:
  - name: my_tool
    type: custom
    module: ./tools/my_tool.py
```

스칼라는 재정의되고, `controller`/`input`/`output`은 병합되며, 리스트는 확장되고 `name` 기준으로 중복이 제거됩니다. 리스트를 확장하는 대신 교체하려면:

```yaml
no_inherit: [tools, subagents]
```

## 도구는 어떻게 추가하나요?

내장 도구의 단축 표기:

```yaml
tools:
  - bash
  - read
  - web_search
```

옵션과 함께:

```yaml
tools:
  - name: web_search
    options:
      max_results: 10
      region: us-en
```

커스텀(로컬 모듈):

```yaml
tools:
  - name: my_tool
    type: custom
    module: ./tools/my_tool.py
    class: MyTool
```

패키지(설치된 패키지의 `kohaku.yaml`에서):

```yaml
tools:
  - name: kql
    type: package
```

프로토콜은 [커스텀 모듈](custom-modules.md)을 참고하세요.

프로바이더 네이티브 도구는 자동으로 나타날 수도 있습니다. 예를 들어, Codex 기반 크리처는 명시적으로 제외하지 않는 한 `image_gen`이 주입됩니다:

```yaml
disable_provider_tools:
  - image_gen
```

프로바이더 네이티브 도구를 유지하되 그 노브를 재정의하고 싶다면, `tools:` 아래에 명시적으로 와이어링하세요. 명시적 항목이 자동 주입보다 우선합니다.

## 서브에이전트는 어떻게 추가하나요?

```yaml
subagents:
  - plan
  - worker
  - name: my_critic
    type: custom
    module: ./subagents/critic.py
    config: CRITIC_CONFIG
    interactive: true       # 부모 턴 사이에도 계속 살아 있음
    can_modify: true
    options:
      budget_inherit: true
```

내장: `worker`, `coordinator`, `explore`, `plan`, `research`, `critic`, `response`, `memory_read`, `memory_write`, `summarize`.

내장 서브에이전트는 이미 `default_plugins: ["auto-compact"]`와 통합 `budget` 플러그인을 최소 옵션으로 적용하고 있습니다: `turn_budget: [40, 60]`, `tool_call_budget: [75, 100]`, 그리고 walltime 제한 없음. 전문 에이전트가 더 큰 예산이 필요하다면 `budget` 플러그인의 `options`를 인라인으로 재정의하세요.

YAML 전용 전문 에이전트의 경우, `module`/`config` 없이 `type: custom`을 사용하고 `SubAgentConfig` 필드를 항목에 직접 넣으세요:

```yaml
subagents:
  - name: dependency_mapper
    type: custom
    description: Map dependency edges without editing files
    system_prompt: "Map dependencies and return a compact summary."
    tools: [glob, grep, read, tree]
    default_plugins: ["auto-compact"]
    plugins:
      - name: budget
        options:
          turn_budget: [40, 60]
          tool_call_budget: [75, 100]
```

런타임 플러그인 팩, 예산, 컴팩션은 [서브에이전트](sub-agents.md)를 참고하세요.

부모 크리처에 `max_iterations`도 설정한 경우, 서브에이전트는 그 레거시 턴 예산을 공유하거나 격리된 일부를 가져갈 수 있습니다:

```yaml
max_iterations: 30
subagents:
  - name: explore
    type: builtin
    options:
      budget_inherit: true      # 기본값: 자식이 동일한 풀에서 소비
  - name: critic
    type: builtin
    options:
      budget_allocation: 5      # 자식이 자체 5턴 풀을 가짐
```

## 트리거는 어떻게 추가하나요?

```yaml
triggers:
  - type: timer
    options: { interval: 300 }
    prompt: "Check for pending tasks."
  - type: channel
    options: { channel: alerts }
  - type: context
    options: { debounce_ms: 200 }
    prompt: "Context changed — re-plan if needed."
```

내장: `timer`, `context`, `channel`, `custom`, `package`. `prompt`는 트리거가 발화할 때 `TriggerEvent.prompt_override`로 주입됩니다. 시계에 정렬된 스케줄러를 원한다면, 대신 `SchedulerTrigger`를 셋업 도구로 노출하세요 — [도구는 어떻게 추가하나요?](#how-do-i-add-a-tool)와 [reference/builtins](../reference/builtins.md#setup-able-triggers-exposed-as-tools-via-type-trigger)의 `add_schedule` 항목을 참고하세요.

## 컴팩션은 어떻게 설정하나요?

```yaml
compact:
  enabled: true
  threshold: 0.8
  target: 0.5
  keep_recent_turns: 5
  compact_model: gpt-4o-mini
```

컴팩션이 무엇을 하는지는 [세션](sessions.md)을 참고하세요.

## 커스텀 입력은 어떻게 추가하나요?

```yaml
input:
  type: custom
  module: ./inputs/discord.py
  class: DiscordInput
  options:
    token: "${DISCORD_TOKEN}"
    channel_id: 123456
```

내장 타입: `cli`, `cli_nonblocking`, `tui`, `none`. 오디오/ASR 입력은 커스텀 또는 패키지 모듈로 설정해야 합니다. 대화형 예제와 [커스텀 모듈](custom-modules.md)에서 프로토콜을 참고하세요.

## 이름 있는 출력 싱크는 어떻게 추가하나요?

도구나 서브에이전트가 특정 채널(TTS, Discord, 파일)로 라우팅하고 싶을 때 유용합니다:

```yaml
output:
  type: stdout
  named_outputs:
    tts:
      type: console_tts        # 빠른 데모를 위해 한 글자씩 출력
      options: { char_delay: 0.02 }
    discord:
      type: custom
      module: ./outputs/discord.py
      class: DiscordOutput
      options: { webhook_url: "${DISCORD_WEBHOOK}" }
```

내장 출력 타입: `stdout`, `stdout_prefixed`, `console_tts`, `dummy_tts`, `tui`. 단순한 `tts` 타입은 없습니다 — `console_tts`와 `dummy_tts`가 기본 제공되는 TTS 형태의 출력이며, 더 풍부한 TTS 백엔드는 커스텀/패키지 출력입니다.

## 플러그인으로 도구를 어떻게 게이트하나요?

위험한 명령을 차단하는 수명 주기 플러그인:

```yaml
plugins:
  - name: tool_guard
    type: custom
    module: ./plugins/tool_guard.py
    class: ToolGuard
    options:
      deny_patterns: ["rm -rf", "dd if="]
```

플러그인 클래스를 작성하는 방법은 [플러그인](plugins.md)을, 레퍼런스 구현은 [examples/plugins/tool_guard.py](../../examples/plugins/tool_guard.py)를 참고하세요.

## MCP 서버는 어떻게 등록하나요?

크리처별:

```yaml
mcp_servers:
  - name: sqlite
    transport: stdio
    command: mcp-server-sqlite
    args: ["/var/db/my.db"]
  - name: docs_api
    transport: streamable_http
    url: https://mcp.example.com/mcp
    env: { API_KEY: "${DOCS_API_KEY}" }
```

전역(`~/.kohakuterrarium/mcp_servers.yaml`)도 동일한 스키마를 사용합니다. [MCP](mcp.md)를 참고하세요.

## 도구 호출 형식은 어떻게 변경하나요?

```yaml
tool_format: bracket        # 기본값: [/name]@@arg=value\n[name/]
# 또는
tool_format: xml            # <name arg="value"></name>
# 또는
tool_format: native         # 프로바이더 네이티브 함수 호출
```

각각의 구체적 형태는 [크리처 가이드 — 도구 형식](creatures.md)을, 완전히 커스텀한 구분자 설정은 [reference/configuration.md — `tool_format`](../reference/configuration.md)을 참고하세요.

## 동적 스킬 모드와 정적 스킬 모드는 어떻게 선택하나요?

```yaml
skill_mode: dynamic   # 기본값 — `info` 프레임워크 명령이 전체 문서를 주문형으로 로드
# 또는
skill_mode: static    # 전체 도구 문서를 시스템 프롬프트에 구워 넣음
```

절차적 스킬은 별도 계층입니다. 패키지 스킬은 기본적으로 비활성화되어 있으며 이름으로(또는 모든 패키지 스킬을 의미하는 `"*"`로) 활성화됩니다:

```yaml
skills:
  - repo-surgery
  - "*"
skill_index_budget_bytes: 4096
```

사용자는 이후 런타임에 `/skill ...`로 발견된 스킬을 관리할 수 있고, 모델은 `##skill <name>##`을 통해 명시적으로 호출할 수 있습니다.

## 사용자 입력 없이 크리처를 어떻게 계속 살아 있게 하나요?

```yaml
input:
  type: none
triggers:
  - type: timer
    options: { interval: 60 }
    prompt: "Check for anomalies."
```

`none` 입력과 임의의 트리거 조합이 표준 모니터 에이전트 패턴입니다.

## 실행을 어떻게 제한하나요?

```yaml
termination:
  max_turns: 15
  max_duration: 600
  idle_timeout: 120
  keywords: ["DONE", "ABORT"]
```

충족된 조건이 하나라도 있으면 에이전트가 멈춥니다.

원하는 것이 "전체 에이전트 트리가 N번의 LLM 호출만 받는다"라면, 대신 공유 반복(iteration) 예산을 사용하세요:

```yaml
max_iterations: 30
```

이 예산은 부모 컨트롤러가 소비하며, 기본적으로 `budget_inherit: true`인 모든 서브에이전트도 함께 소비합니다.

## 결정적 파이프라인 엣지는 어떻게 와이어링하나요?

크리처가 테라리움 안에서 실행될 때, `output_wiring`은 각 턴의 끝을 `creature_output` 이벤트로 바꿔 다른 크리처의 큐에 직접 도착시킵니다 — 채널을 완전히 우회합니다:

```yaml
output_wiring:
  - runner                                   # 단축 표기: `runner`로 출력 전달
  - to: analyzer
    prompt: "[From coder] {content}"         # 템플릿; {content} 등이 채워짐
  - { to: root, with_content: false }        # 메타데이터만 보내는 핑
```

테라리움 밖에서 `output_wiring`은 아무 동작도 하지 않습니다. 전체 항목 형태는 [reference/configuration — 출력 와이어링](../reference/configuration.md#output-wiring)을, 테라리움 측 관점은 [테라리움 가이드 — 출력 와이어링](terrariums.md#output-wiring)을 참고하세요.

## 테라리움 없이 크리처 간에 상태를 어떻게 공유하나요?

같은 `session_key`를 부여하세요:

```yaml
name: writer
session_key: shared-workspace
---
name: reviewer
session_key: shared-workspace
```

이제 두 크리처는 `Scratchpad`와 `ChannelRegistry`를 공유합니다. 여러 크리처가 테라리움 없이 같은 프로세스에서 실행될 때 유용합니다.

## 메모리/임베딩은 어떻게 설정하나요?

```yaml
memory:
  embedding:
    provider: model2vec
    model: "@retrieval"
```

[메모리](memory.md)를 참고하세요.

## 크리처를 특정 작업 디렉터리에 어떻게 고정하나요?

```bash
kt run path/to/creature --pwd /path/to/project
```

`pwd`는 모든 도구의 `ToolContext`로 전달됩니다.

## 문제 해결

- **환경 변수가 확장되지 않음.** `${VAR}`(중괄호 포함)를 사용하세요. `$VAR`는 리터럴로 남습니다.
- **자식 설정이 부모의 도구를 "잃어버림".** `no_inherit: [tools]`를 선언했습니다. 확장하려면 이를 제거하세요.
- **설정은 로드되지만 도구가 존재하지 않음.** 단축 이름은 내장 도구 카탈로그를 기준으로 해석됩니다 — 오타는 조용히 무시됩니다. `kt info path/to/creature`로 확인하세요.
- **프로바이더 네이티브 도구가 나타나지 않음.** 백엔드가 `provider_native_tools`를 통해 그것을 광고하는지, 그리고 `disable_provider_tools`로 제외하지 않았는지 확인하세요.
- **모델 전환이 모호하게 느껴짐.** 정규 형식인 `provider/name`을 사용하세요(`/model codex/gpt-5.5`, `/model openai/gpt-5.4-api`).
- **두 설정이 충돌함.** CLI 재정의(`--llm`)가 설정보다 우선하고, 설정이 `llm_profiles.yaml`의 `default_model`보다 우선합니다.

## 함께 보기

- [레퍼런스 / 설정](../reference/configuration.md) — 모든 필드, 타입, 기본값.
- [크리처](creatures.md) — 폴더 레이아웃과 구조.
- [플러그인](plugins.md), [커스텀 모듈](custom-modules.md), [MCP](mcp.md), [메모리](memory.md) — 특정 표면 와이어링하기.
