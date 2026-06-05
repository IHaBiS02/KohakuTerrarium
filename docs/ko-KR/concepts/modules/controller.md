---
title: 컨트롤러
summary: LLM에서 스트리밍하고, 도구 호출을 파싱하며, 피드백을 디스패치하는 reasoning loop입니다.
tags:
  - concepts
  - module
  - controller
---

# 컨트롤러

## 무엇인가

**컨트롤러(controller)** 는 크리처의 reasoning loop입니다. queue에서 event를
꺼내고, LLM에 응답을 요청하고, 돌아온 도구 및 서브에이전트 호출을
dispatch하고, 결과를 모은 뒤, loop할지 결정합니다.

이것은 "두뇌"가 *아닙니다.* 두뇌는 LLM입니다. 컨트롤러는 LLM이 시간에
걸쳐 실제 일을 하게 만드는 얇은 코드입니다.

## 왜 존재하는가

LLM은 stateless입니다. 메시지를 넣으면 더 많은 메시지를 냅니다. 에이전트는
stateful입니다. 실행 중인 도구, 생성된 서브에이전트, 도착하는 event,
쌓이는 turn이 있습니다. 둘 사이를 잇는 무언가가 필요합니다.

컨트롤러가 없다면 크리처는 단일 LLM round-trip(chat bot)으로 무너지거나,
각 에이전트 설계마다 bespoke glue가 필요해집니다. 컨트롤러는
"LLM + loop + tools"를 glue가 아니라 재사용 가능한 기반으로 만드는
핵심 조각입니다.

## 어떻게 정의하는가

줄인 컨트롤러 contract:

```
loop:
    events = collect from queue (batch stackable, break on non-stackable)
    context = build turn input from events
    stream = LLM.chat(messages + context)
    for chunk in stream:
        output text chunks
        dispatch parsed tool / sub-agent / framework-command blocks
    wait for direct-mode tools and sub-agents
    feed their results back as new events
    loop or break
```

이름 붙일 가치가 있는 설계 선택 세 가지:

- **Single event lock.** 크리처당 한 번에 하나의 LLM turn만 실행됩니다.
  Trigger는 자유롭게 fire하지만 interrupt하지 않고 enqueue합니다.
- **Stackable batching.** 비슷한 event의 burst(예: 같은 tick에서 도구 둘이
  완료됨)는 하나의 turn으로 merge됩니다.
- **Tools dispatched mid-stream.** 컨트롤러는 도구를 fire하기 위해 LLM이
  말을 끝낼 때까지 기다리지 않습니다.
  [impl-notes/stream-parser](../impl-notes/stream-parser.md)를 보세요.
- **Pluggable seams.** 도구 호출은 executor가 보기 전에 rewrite될 수 있고,
  assistant text는 LLM이 끝난 뒤 rewrite될 수 있으며, controller-command
  namespace 자체도 확장 가능합니다.

## 어떻게 구현하는가

주요 클래스는 `Controller`(`core/controller.py`)입니다. event용
`asyncio.Queue`, LLM output stream용 parser state machine, 그리고 크리처의
`Registry`(tools), `SubAgentManager`, `Executor`, `OutputRouter` 참조를
소유합니다.

컨트롤러에는 command registry도 있습니다. 내장 명령(`info`, `jobs`,
`read_job`, `wait`)은 항상 존재합니다. package와 plugin은 더 추가할 수 있고,
procedural skill이 있는 크리처에는 `skill` controller command가 자동으로
연결됩니다.

핵심 불변조건:

- `_processing_lock`은 "collect → stream → dispatch → await → loop" 전체
  sequence 동안 잡혀 있습니다.
- Non-stackable event(error, priority signal)는 현재 batch를 끊고 자기 turn을
  얻습니다.
- 컨트롤러는 도구를 직접 호출하지 않습니다. `Executor`에 넘기고 executor가
  `asyncio.Task`를 spawn합니다.
- Provider-native tool은 LLM에는 선언되지만 executor execution에서는 filtering됩니다.
- `post_llm_call` plugin이 final assistant message를 rewrite하면, visible text가
  갱신되고 audit-style activity event가 emit됩니다.

## 따라서 할 수 있는 것

- **세션 중 LLM 교체.** `/model` user command 또는 `switch_model` API가
  LLM provider를 제자리에서 바꿉니다. 컨트롤러는 어떤 provider와 말하는지
  신경 쓰지 않습니다.
- **Dynamic system prompt.** `update_system_prompt(...)`는 다음 turn 전에
  prompt를 append하거나 replace합니다. 컨트롤러가 자동으로 집어듭니다.
- **Turn 재생성.** `regenerate_last_response()`는 현재 state로 마지막 LLM
  call을 다시 실행하라고 컨트롤러에 지시합니다.
- **어디서든 event 주입.** 모든 것이 event queue를 통과하므로 plugin,
  tool, 외부 Python 코드가 `agent.inject_event(...)`를 호출하면 컨트롤러가
  순서대로 처리합니다.

## 경계에 갇히지 마세요

컨트롤러 없는 크리처는 말이 되지 않습니다. loop 없는 에이전트는 있을 수
없습니다. 하지만 loop의 *형태*는 협상 가능합니다. Plugin hook
(`pre_llm_call`, `post_llm_call`, `pre_tool_execute`, …)은 controller class를
건드리지 않고 loop의 모든 단계를 바꿀 수 있게 합니다. [plugin](plugin.md)을
보세요.

## See also

- [Composing an agent](../foundations/composing-an-agent.md) — 컨트롤러가 자리하는 곳.
- [impl-notes/stream-parser](../impl-notes/stream-parser.md) — 도구가 LLM보다 먼저 시작되는 이유.
- [impl-notes/prompt-aggregation](../impl-notes/prompt-aggregation.md) — 컨트롤러가 구동하는 prompt.
- [reference/python.md — Agent, Controller](../../reference/python.md) — signature.
