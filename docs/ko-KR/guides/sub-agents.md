---
title: 서브에이전트
summary: 내장 및 인라인 서브에이전트, 런타임 예산 플러그인, 자동 컴팩션을 설정합니다.
tags:
  - guides
  - sub-agent
  - budget
---

# 서브에이전트

서브에이전트(sub-agent)는 하나의 크리처(creature) 안에서 이루어지는 수직 위임입니다. 부모 컨트롤러가 마치 도구처럼 전문가를 호출하면, 전문가는 자신의 대화, 프롬프트, 허용된 도구, 플러그인, 예산을 가지고 실행됩니다.

부모가 작고 오케스트레이션에 집중한 상태를 유지하면서, 전문가가 탐색·계획·편집·리뷰·리서치·요약하거나 사용자에게 보여줄 최종 응답을 작성하도록 하고 싶을 때 사용합니다.

## 내장 서브에이전트

프레임워크는 다음에 대한 내장 설정을 제공합니다:

- `explore`
- `plan`
- `worker`
- `critic`
- `research`
- `coordinator`
- `memory_read`
- `memory_write`
- `summarize`
- `response`

이름으로 참조합니다:

```yaml
subagents:
  - explore
  - plan
  - worker
```

위의 문자열 단축 표기는 다음과 동등합니다:

```yaml
subagents:
  - name: explore
    type: builtin
```

내장 서브에이전트는 이미 자동 컴팩션과 통합 런타임 예산 플러그인을 사용합니다:

```yaml
default_plugins: ["auto-compact"]
plugins:
  - name: budget
    options:
      turn_budget: [40, 60]
      tool_call_budget: [75, 100]
      # walltime_budget 없음
```

각 예산 축의 튜플/리스트 형태는 `[soft, hard]`입니다. 소프트 한도는 서브에이전트의 다음 LLM 턴에 알람을 주입하고, 하드 한도는 추가적인 도구/서브에이전트 디스패치를 차단하여 전문가가 작업을 계속 소비하는 대신 텍스트로 마무리할 수 있게 합니다.

## 내장 예산 재정의

내장 서브에이전트의 경우, 항목의 `options` 블록을 통해 `plugins`를 재정의합니다:

```yaml
subagents:
  - name: worker
    type: builtin
    options:
      plugins:
        - name: budget
          options:
            turn_budget: [60, 90]
            tool_call_budget: [120, 180]
```

실제로 벽시계 시간 강제가 필요할 때만 `walltime_budget`을 설정하세요:

```yaml
subagents:
  - name: research
    type: builtin
    options:
      plugins:
        - name: budget
          options:
            turn_budget: [80, 120]
            tool_call_budget: [150, 220]
            walltime_budget: [300, 600]
```

대부분의 긴 작업은 walltime보다 turn/tool 예산을 선호해야 합니다. 모델과 프로바이더의 지연 시간이 크게 변동하기 때문입니다.

## 인라인 YAML 전용 서브에이전트

많은 서브에이전트는 Python 모듈이 필요 없습니다. `module`/`config` 없이 `type: custom`을 사용하고 `SubAgentConfig` 필드를 YAML에 직접 넣으세요:

```yaml
subagents:
  - name: dependency_mapper
    type: custom
    description: Map dependency edges without editing files
    system_prompt: |
      You map imports and runtime dependencies. Return a compact graph and
      cite files as path:line when possible.
    tools: [glob, grep, read, tree]
    can_modify: false
    default_plugins: ["auto-compact"]
    plugins:
      - name: budget
        options:
          turn_budget: [40, 60]
          tool_call_budget: [75, 100]
```

인라인 설정은 `SubAgentConfig`와 동일한 필드를 지원합니다. 다음을 포함합니다:

- `system_prompt`, `prompt_file`, `extra_prompt`, `extra_prompt_file`
- `tools`, `can_modify`, `interactive`, `output_to`, `output_module`
- `default_plugins`, `plugins`
- `compact`
- `model`, `temperature`
- `budget_inherit`, `budget_allocation`

런타임 예산 축(`turn_budget`, `tool_call_budget`, 그리고 선택적 `walltime_budget`)은 `budget` 플러그인의 `options` 아래에 있습니다. 이들은 핵심 `SubAgentConfig` 필드가 아닙니다.

설정 객체를 여러 패키지에 걸쳐 공유하거나, 프로그래밍 방식으로 프롬프트를 구성하거나, 런타임 동작을 서브클래싱/교체하려는 경우에만 Python 모듈을 사용하세요.

## 런타임 플러그인과 팩

예산 강제는 플러그인 기반입니다. 내장 런타임 표면은 다음과 같습니다:

| 이름 | 종류 | 사용 시점 |
|---|---|---|
| `budget` | plugin | turn/tool/walltime 예산 회계와 강제를 원할 때. 축은 `options` 아래에 설정합니다. |
| `compact.auto` | plugin | `compact`를 설정했고 LLM 턴 이후 자동 컴팩션 검사를 원할 때. |
| `auto-compact` | pack | `default_plugins`를 통해 `compact.auto`를 적용하고 싶을 때. |

커스텀 또는 인라인 서브에이전트의 경우, 예산과 자동 컴팩션을 명시적으로 추가하세요:

```yaml
subagents:
  - name: reviewer
    type: custom
    system_prompt: "Review the proposed change."
    tools: [read, grep]
    default_plugins: ["auto-compact"]
    plugins:
      - name: budget
        options:
          turn_budget: [40, 60]
          tool_call_budget: [75, 100]
```

동일한 `name`을 가진 사용자 선언 플러그인은 기본값을 재정의하므로, 서브에이전트는 내장 예산 설정을 더 크거나 작은 것으로 교체할 수 있습니다.

## 부모 대 서브에이전트 예산

`budget` 플러그인의 `turn_budget`과 `tool_call_budget` 옵션은 해당 서브에이전트 실행에 대한 독립적인 다축 예산입니다.

기존의 부모 공유 반복 예산은 여전히 존재합니다:

```yaml
max_iterations: 100
subagents:
  - name: explore
    type: builtin
    options:
      budget_inherit: true      # 부모 반복 예산이 존재할 때의 기본값
  - name: critic
    type: builtin
    options:
      budget_allocation: 10     # 격리된 레거시 턴 슬라이스
```

새 설정에서는 명시적인 서브에이전트 `plugins: [{name: budget, options: ...}]`와 `default_plugins: ["auto-compact"]`를 선호하세요. `max_iterations`는 부모와 자식이 공유하는 단일 전역 상한을 원할 때만 사용하세요.

## 서브에이전트를 위한 자동 컴팩션

서브에이전트도 자체 컴팩션 설정을 가질 수 있습니다:

```yaml
subagents:
  - name: long_research
    type: custom
    system_prompt: "Research deeply, then summarize."
    tools: [web_search, web_fetch, read]
    default_plugins: ["auto-compact"]
    plugins:
      - name: budget
        options:
          turn_budget: [80, 120]
          tool_call_budget: [150, 220]
    compact:
      max_tokens: 120000
      threshold: 0.75
      target: 0.40
      keep_recent_turns: 4
```

`compact.auto` 플러그인은 LLM 턴 이후 사용량을 확인하고 설정된 임계값을 넘으면 컴팩션을 트리거합니다. `compact.auto`(또는 `auto-compact` 팩) 없이 `compact:` 블록만 있으면 매니저는 설정되지만 자동으로 트리거되지는 않습니다.

## 빠른 체크리스트

실제 작업을 수행할 것으로 기대하는 모든 비내장 서브에이전트에 대해:

1. 필요한 도구만 부여하세요.
2. `compact:` 블록이 있다면 `default_plugins: ["auto-compact"]`를 추가하세요.
3. 최소한 `turn_budget: [40, 60]`과 `tool_call_budget: [75, 100]`을 가진 `budget` 플러그인을 추가하세요.
4. 벽시계 시간 컷오프가 정말로 중요하지 않은 한 `walltime_budget`은 피하세요.
5. 프롬프트를 전문가 중심으로 유지하고 간결한 구조화된 결과를 요청하세요.
