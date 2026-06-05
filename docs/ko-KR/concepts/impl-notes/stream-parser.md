---
title: 스트림 파서
summary: LLM 출력을 텍스트, 도구 호출, 서브에이전트 디스패치, 프레임워크 명령으로 나누는 state-machine 파싱입니다.
tags:
  - concepts
  - impl-notes
  - parser
---

# 스트림 파서

## 이 문제가 해결하는 것

LLM이 스트림 도중 도구 호출을 내보낼 때, 프레임워크는 언제 그 도구를
실행하기 시작해야 할까요?

두 가지 선택지가 있습니다:

1. **턴이 끝날 때까지 기다립니다.** 모든 도구 호출을 모으고, 한 번에
   dispatch하고, 결과를 받은 뒤, 필요하면 또 다른 LLM 호출을 합니다.
2. **블록이 닫히는 순간 dispatch합니다.** 각 도구는 LLM 출력의 나머지와
   병렬로 실행됩니다. LLM이 말을 끝냈을 때 일부 도구는 이미 끝났을 수 있습니다.

선택지 2는 특히 여러 도구 호출이 있는 긴 streaming turn에서 훨씬 더
반응성이 좋습니다. 프레임워크가 하는 일이 바로 이것입니다.

## 검토한 선택지

- **Post-turn dispatch.** 더 단순하지만 streaming window를 낭비합니다.
  도구가 LLM 뒤에 순차적으로 붙습니다.
- **Speculative dispatch.** LLM이 스트리밍하는 동안 도구를 시작하고,
  블록이 불완전한 것으로 드러나면 취소합니다. 오류가 나기 너무 쉽습니다.
- **블록 종료 시 결정적 state-machine dispatch.** 실제로 하는 일입니다.
  텍스트 블록 파싱이 정확히 끝났을 때만 도구를 시작하며, 부분 입력에서는
  절대 실행하지 않습니다.

## 실제로 하는 일

LLM의 출력 스트림은 chunk 단위로 parser state machine에 공급됩니다.
파서는 현재 설정된 `tool_format`을 사용해 세 종류의 중첩 블록을 추적합니다:

- **도구 호출** — 예: bracket(기본값)에서는 `[/bash]@@command=ls\n[bash/]`,
  XML에서는 `<bash command="ls"></bash>`, native에서는 LLM provider의
  자체 function-calling envelope입니다.
- **서브에이전트 디스패치** — 같은 형식 계열을 사용하고 agent tag를 씁니다.
- **프레임워크 명령** — `info`, `jobs`, `wait`(그리고 parser의
  DEFAULT_COMMANDS set 안에서는 `read_job`). 이것들은 도구 호출과 같은
  bracket/XML framing을 공유합니다. 형식 설정 방식은
  [modules/tool — formats](../modules/tool.md)와 [modules/plugin](../modules/plugin.md)을 보세요.

블록이 닫히면 파서는 output generator에 이벤트를 냅니다. 컨트롤러는
다음처럼 반응합니다:

- `TextEvent` → output으로 스트리밍합니다.
- `ToolCallEvent` → `Executor.submit_from_event(event, is_direct=True)`
  → `asyncio.create_task(tool.execute(...))`. 즉시 반환합니다.
- `SubAgentCallEvent` → `SubAgentManager.spawn`을 통해 비슷하게 처리합니다.
- `CommandEvent` → inline으로 실행합니다(작업 출력 읽기, 문서 로드 등).
  이 명령들은 빠르고 결정적입니다.

스트림이 끝나면 컨트롤러는 스트림 중 시작된 `direct` job들을 await하고,
그 결과를 `tool_complete` 이벤트로 모아 다음 턴의 LLM에 다시 공급합니다.

## 보존되는 불변조건

- **닫힌 블록당 정확히 한 번 dispatch합니다.** 부분 블록은 절대 실행되지 않습니다.
- **한 턴의 여러 도구는 병렬로 실행됩니다.** 순차 실행이 아니라 task에 대해
  `gather`합니다.
- **LLM streaming은 도구 실행에 막히지 않습니다.** LLM은 계속 말하고,
  도구는 곁에서 실행됩니다.
- **백그라운드 도구는 턴을 붙잡지 않습니다.** background로 표시된 도구는
  job id를 placeholder로 반환하고, 컨트롤러는 계속 진행합니다. 결과는
  나중 이벤트로 전달됩니다.

## 코드에서의 위치

- `src/kohakuterrarium/parsing/` — parser state machine. tool-format
  variant(bracket, XML, native)마다 모듈 하나입니다.
- `src/kohakuterrarium/core/controller.py` — parser 이벤트를 소비합니다.
- `src/kohakuterrarium/core/executor.py` — 도구 실행을 task로 감쌉니다.
- `src/kohakuterrarium/core/agent_tools.py` — parser 출력을 executor에
  연결하는 submit-from-event 경로입니다.

## See also

- [Composing an agent](../foundations/composing-an-agent.md) — 이 페이지가 확대해서 보는 턴 단위 그림입니다.
- [Tool](../modules/tool.md) — 실행 모드(direct / background / stateful).
