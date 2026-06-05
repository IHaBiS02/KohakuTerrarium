---
title: 트리거
summary: 명시적인 사용자 입력 없이 컨트롤러를 깨우는 모든 것 — timer, context update, channel, custom watcher입니다.
tags:
  - concepts
  - module
  - trigger
---

# 트리거

## 무엇인가

**트리거(trigger)** 는 명시적인 사용자 입력 없이 컨트롤러를 깨우는 모든
것입니다. Timer, context-update watcher, channel listener, custom watcher
condition은 모두 trigger입니다. 각각은 background task로 실행되며, firing
condition이 충족되면 event queue에 `TriggerEvent`를 push합니다.

## 왜 존재하는가

순수 input-driven 에이전트는 사용자가 주변에 있을 때만 일할 수 있습니다.
하지만 실제 에이전트는 다음이 필요합니다:

- 아무도 보지 않을 때 `/loop` 스타일 recurring plan을 실행하기;
- 다른 크리처의 channel message에 반응하기;
- shared context가 바뀌면 wake up하기;
- 에이전트 내부에서 미래 wake-up을 schedule하기;
- resource를 poll하고 condition이 바뀌면 fire하기.

각각을 ad-hoc code로 붙일 수도 있습니다. 프레임워크는 이렇게 말합니다:
이들은 모두 같은 것, 즉 event source이며, 하나의 추상화를 받을 자격이 있습니다.

## 어떻게 정의하는가

Trigger는 다음을 구현합니다:

- `TriggerEvent`를 yield하는 async generator `fire()`;
- session 사이에서 persist/restore할 수 있게 하는 `to_resume_dict()` /
  `from_resume_dict()`;
- addressability를 위한 `trigger_id`(tool이 list / cancel할 수 있게).

Trigger manager는 등록된 trigger마다 background task 하나를 시작합니다.
각 task는 `fire()`를 loop하며 event를 push합니다.

## 어떻게 구현하는가

내장 trigger type:

- **`timer`** — N초마다 fire합니다.
- **`context`** — debounced context update 뒤 fire합니다.
- **`channel`** — named channel을 listen하고 message에서 fire합니다.
- **`custom` / `package`** — module에서 로드하는 사용자 trigger class.

Clock-aligned scheduler도 universal `SchedulerTrigger`로 제공되지만,
config-time `triggers:` type이 아니라 setup tool `add_schedule`로 노출됩니다.

수신 측의 흔한 `TriggerEvent` type: `user_input`(input module에서),
`timer`, `channel_message`(channel trigger에서), `tool_complete`,
`subagent_output`, `creature_output`(`output_wiring`을 통한 다른 크리처의
turn-end emission — framework-emitted이며 module trigger가 아님), `error`.

`TriggerManager`(`core/trigger_manager.py`)는 running task를 소유하고,
completion을 agent의 event callback으로 wire하며, trigger state를 session store에
persist해서 `kt resume`이 다시 만들 수 있게 합니다.

Config-time trigger는 `config.triggers[]`에 선언합니다. Runtime trigger는
에이전트가 직접 설치할 수 있습니다. 각 universal trigger class(`universal = True`
+ `setup_*` metadata)는 자기 tool(`add_timer`, `watch_channel`, `add_schedule`)로
감싸이며, 크리처가 `tools: [{ name: add_timer, type: trigger }]` 아래에 나열하면
tool list에 나타납니다. 이를 호출하면 live `TriggerManager`에 해당 trigger가
설치됩니다. Programmatic하게는 `agent.add_trigger(...)`를 사용합니다.

## 따라서 할 수 있는 것

- **Recurring agent.** 매시간 fire하는 `timer` trigger로 크리처가 filesystem이나
  metrics set에 대한 view를 스스로 새로고침하게 할 수 있습니다.
- **Cross-creature wiring.** `channel` trigger는 channel 기반 terrarium
  communication을 가능하게 하는 메커니즘입니다. deterministic pipeline edge의
  경우, framework는 크리처가 `output_wiring`을 선언하면 turn-end에
  `creature_output` event도 emit합니다. [terrariums](../multi-agent/terrarium.md)를 보세요.
- **Context-driven summary.** `context` trigger는 빠른 update를 debounce한 뒤,
  shared state가 안정되면 `summarize` 서브에이전트를 dispatch할 수 있습니다.
- **Runtime scheduling.** `add_schedule` setup tool은 agent가 `triggers:`에
  hard-code하지 않고 clock-aligned recurring wake-up을 설치하게 합니다.
- **Adaptive watcher.** `fire()`가 작은 nested agent를 실행하는 custom trigger는
  고정 rule이 아니라 judgment에 따라 외부 크리처를 언제 깨울지 결정할 수 있습니다.
  [patterns](../patterns.md)를 보세요.

## 경계에 갇히지 마세요

크리처는 trigger가 0개일 수 있습니다. input 없이 trigger만 있을 수도 있습니다.
프레임워크는 이 configuration들에 순위를 매기지 않고 모두 지원합니다. 그리고
trigger 자체가 Python object이기 때문에 그 안에 agent를 넣을 수 있습니다.
손으로 쓴 rule을 따르는 대신 fire할지 *생각하는* watcher입니다. 이 pattern이
"agentic ambient behaviour"를 저렴하게 만듭니다.

## See also

- [Input](input.md) — user content를 위한 specific-case trigger.
- [Channel](channel.md) — multi-agent communication의 기반이 되는 trigger type.
- [reference/builtins.md — Triggers](../../reference/builtins.md) — 전체 목록.
- [patterns.md — adaptive watcher](../patterns.md) — agent-inside-trigger.
