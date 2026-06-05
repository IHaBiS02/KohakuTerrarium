---
title: 서브에이전트
summary: parent가 bounded task를 위해 spawn하는 nested creature입니다. 자체 context와 도구 subset을 가집니다.
tags:
  - concepts
  - module
  - sub-agent
---

# 서브에이전트

## 무엇인가

**서브에이전트(sub-agent)** 는 parent가 bounded task를 위해 spawn하는 nested
creature입니다. 자체 LLM conversation, 자체 도구(보통 parent의 subset),
자체의 작은 context를 가집니다. 끝나면 condensed result를 반환하고 사라집니다.

슬라이드 요약: *사실상 도구이기도 합니다*. parent controller 관점에서
서브에이전트를 호출하는 것은 다른 도구를 호출하는 것과 똑같아 보입니다.

## 왜 존재하는가

Context window는 유한합니다. "이 repo를 탐색하고 auth가 어떻게 동작하는지
알려줘" 같은 실제 작업은 수백 개의 file read를 포함할 수 있습니다. 그 탐색을
parent conversation 안에서 하면 main work의 budget을 날려버립니다. 보통
서브에이전트 안에서 하면 별도 budget을 쓰고 summary만 반환합니다.

하지만 이제 그 budget은 설정 가능합니다. 서브에이전트는 자체 multi-axis
runtime budget(turn, tool call, optional walltime)을 가질 수 있고, unbounded로
실행되거나 parent와 같은 legacy iteration budget을 공유할 수도 있습니다.
Builtin 서브에이전트는 보수적인 최소 runtime budget을 갖고 배포됩니다:
soft/hard turn `40/60`, soft/hard tool call `75/100`, walltime limit 없음.

두 번째 이유는 **전문화**입니다. review decision 전용으로 prompt된 `critic`
서브에이전트는 general agent가 review를 side task로 수행하는 것보다 잘합니다.
서브에이전트는 generalist를 다시 쓰지 않고 specialist를 workflow에 wire할 수
있게 합니다.

## 어떻게 정의하는가

서브에이전트는 creature config + parent registry입니다. Spawn되면:

- parent의 LLM과 tool format을 상속합니다.
- 도구 subset을 받습니다(sub-agent config의 `tools` list).
- full Agent lifecycle(start → event-loop → stop)을 실행합니다.
- 자체 unified `budget` plugin option(`turn_budget`, `tool_call_budget`,
  optional `walltime_budget`)을 가질 수 있습니다.
- parent의 legacy iteration budget을 추가로 상속하거나, 자체
  `budget_allocation`을 받거나, shared budget 없이 실행될 수 있습니다.
- 결과는 parent에 `subagent_output` event로 전달되거나,
  `output_to: external`이면 사용자에게 직접 stream됩니다.

중요한 세 가지 flavour:

- **One-shot**(기본값) — spawn되고, completion까지 실행되고, 한 번 반환합니다.
- **Output sub-agent** (`output_to: external`) — text가 parent의 `OutputRouter`로
  controller text와 병렬로 또는 대신 stream됩니다. 컨트롤러가 조용히
  orchestrate하고, 사용자가 읽는 것은 서브에이전트인 형태입니다.
- **Interactive** (`interactive: true`) — turn 사이에 지속되고, context update를
  받으며, 새 prompt를 받을 수 있습니다. running reviewer나 persistent planner처럼
  conversation continuity가 이로운 specialist에 유용합니다.

## 어떻게 구현하는가

`SubAgentManager`(`modules/subagent/manager.py`)는 `SubAgent`
(`modules/subagent/base.py`)를 `asyncio.Task`로 spawn하고, job id로 추적하며,
completion을 `TriggerEvent`로 전달합니다.

Depth는 runaway recursion을 막기 위해 `max_subagent_depth`(config-level)로
제한됩니다. Cancellation은 cooperative입니다. parent는 `stop_task`를 호출해
실행 중인 서브에이전트를 interrupt할 수 있습니다. Runtime budget은 unified
`budget` plugin이 enforce하며, `turn_budget`, `tool_call_budget`, optional
`walltime_budget` 같은 axis를 `plugins[].options`로 설정합니다.
Auto-compaction은 `auto-compact` pack(= `compact.auto`로 확장)으로 별도 활성화합니다.
Shared legacy iteration budget은 spawn 시 해석됩니다: `budget_allocation`이
우선하고, 없으면 `budget_inherit: true`가 존재하는 parent budget object를 재사용합니다.

내장 서브에이전트(`kt-biome` + framework): `worker`, `plan`, `explore`,
`critic`, `response`, `research`, `summarize`, `memory_read`, `memory_write`,
`coordinator`.

## 따라서 할 수 있는 것

- **Plan / implement / review.** 세 서브에이전트를 가진 parent. parent는
  orchestrate하고, 각 서브에이전트는 한 phase에 집중합니다.
- **Silent controller.** parent가 `response` 서브에이전트에
  `output_to: external`을 사용합니다. 컨트롤러는 text를 emit하지 않고,
  서브에이전트의 답만 사용자에게 닿습니다. 대부분의 kt-biome chat-style
  creature가 이렇게 동작합니다.
- **Persistent specialist.** `interactive: true` reviewer가 모든 turn을 보고,
  할 말이 있을 때만 말합니다.
- **Nested terrarium.** 서브에이전트가 privileged node라면 `group_add_node`로
  graph에 추가 creature를 spawn할 수 있습니다. 기반은 신경 쓰지 않습니다.
- **Vertical-inside-horizontal.** 테라리움 크리처가 자기 내부에서 서브에이전트를
  사용하는 것 — multi-agent의 축을 섞는 형태입니다.

## 경계에 갇히지 마세요

서브에이전트는 선택 사항입니다. 대부분의 짧은 작업에는 도구만 있는 크리처도
괜찮습니다. 그리고 "서브에이전트"는 개념적으로 "구현이 전체 에이전트인 도구"이기
때문에 구분은 흐려질 수 있습니다. 도구가 Python에서 에이전트를 spawn할 수도 있고,
LLM 관점에서는 그것이 서브에이전트 호출과 구분되지 않습니다.

## See also

- [Tool](tool.md) — "도구이기도 하다"는 framing.
- [Multi-agent overview](../multi-agent/README.md) — vertical(sub-agents) vs horizontal(terrariums).
- [Patterns — silent controller](../patterns.md) — output-sub-agent idiom.
- [Sub-agent guide](../../guides/sub-agents.md) — builtin/inline sub-agent, budget, runtime plugin 설정.
- [reference/builtins.md — Sub-agents](../../reference/builtins.md) — kit bag.
