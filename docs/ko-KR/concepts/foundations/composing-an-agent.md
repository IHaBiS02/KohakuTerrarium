---
title: 에이전트 구성하기
summary: 여섯 개의 크리처 모듈이 하나의 TriggerEvent 봉투를 통해 런타임에 어떻게 상호작용하는가.
tags:
  - concepts
  - foundations
  - runtime
---

# 에이전트 구성하기

[에이전트란 무엇인가](what-is-an-agent.md)에서 여섯 개의 모듈을
소개했습니다. 이 페이지는 그 모듈들이 실제로 어떻게 맞물려 실행 중인
크리처(creature)를 이루는지 보여줍니다.

## 단일 봉투: `TriggerEvent`

컨트롤러 외부의 모든 것은 `TriggerEvent`로 도착합니다:

- 사용자가 입력 → `TriggerEvent(type="user_input", content=...)`
- 타이머 발동 → `TriggerEvent(type="timer", ...)`
- 도구 완료 → `TriggerEvent(type="tool_complete", job_id=..., content=...)`
- 서브에이전트 반환 → `TriggerEvent(type="subagent_output", ...)`
- 채널 메시지 → `TriggerEvent(type="channel_message", ...)`
- 컨텍스트 주입 → `TriggerEvent(type="context_update", ...)`
- 오류 → `TriggerEvent(type="error", stackable=False, ...)`

모든 것에 하나의 봉투. 컨트롤러는 소스마다 다른 코드 경로를 둘 필요가
없습니다. 그저 "이번 턴에 어떤 이벤트가 있는가?"만 물으면 됩니다. 이것이
아키텍처적 단순화의 전부입니다.

## 이벤트 큐

```
        +-----------+  +---------+  +-----------+  +----------+
        | input.get |  | trigger |  | tool done |  | sub done |
        +-----+-----+  +----+----+  +-----+-----+  +-----+----+
              \             \             /             /
               \             \           /             /
                +------------ event queue ------------+
                              |
                              v
                        +------------+
                        | Controller |
                        +------------+
```

모든 깨우기(wake-up) 소스는 이벤트를 하나의 큐에 푸시합니다. "동시에"
도착한 여러 이벤트는 **스택 가능(stackable)** 할 수 있습니다 — 컨트롤러는
이들을 한 턴의 사용자 메시지로 병합하므로, 활동이 한꺼번에 몰려도 그것이
LLM 호출의 몰림으로 번역되지는 않습니다.

스택 불가능한 이벤트(오류, 우선순위 신호)는 배치를 끊습니다. 이들은 자기
자신만의 턴에서 처리됩니다.

## 한 턴, 단계별로

```
  +---- 큐에서 이벤트 수집 (스택 가능 이벤트는 배치)
  |
  |   +- 턴 컨텍스트 구성 (작업 상태 + 이벤트 내용, 멀티모달 인식)
  |
  |   +- 스트리밍 모드로 LLM 호출
  |
  |       스트림 중:
  |         - 텍스트 청크 -> 출력
  |         - 도구 블록 감지 -> asyncio.create_task(run tool)
  |         - 서브에이전트 블록 감지 -> asyncio.create_task(run sub)
  |         - 프레임워크 명령 (info, jobs, wait) -> 인라인
  |
  |   +- 직접 모드 도구 + 서브에이전트를 await
  |
  |   +- 그 결과를 새 이벤트로 되먹임
  |
  |   +- 결정: 루프할 것인가, 멈출 것인가
  +---- 다시 이벤트 큐로
```

주목할 만한 몇 가지 불변식:

1. **도구는 즉시 시작됩니다.** 도구 블록의 파싱이 끝나는 순간 — LLM이 말을
   멈추기 한참 전에 — 우리는 그것을 새 태스크로 디스패치합니다. 같은 턴의
   여러 도구는 병렬로 실행됩니다. 이는
   [impl-notes/stream-parser](../impl-notes/stream-parser.md)에서 다룹니다.
2. **한 번에 하나의 LLM 턴만.** 크리처별 락이 컨트롤러가 재진입되지 않음을
   보장합니다. 트리거는 자유롭게 발동하지만, 큐에 들어갑니다.
3. **직접 / 백그라운드 / 스테이트풀**은 별개의 시스템이 아니라 디스패치
   모드입니다. [modules/tool](../modules/tool.md)을 참고하세요.

## 나머지 모듈은 어디에 있나

- **입력**은 이벤트를 큐에 푸시합니다. 그 밖에 달라지는 것은 없습니다.
- **트리거**는 각자 백그라운드 태스크를 소유하며, 조건이 발동하면 이벤트를
  큐에 푸시합니다.
- **도구와 서브에이전트**는 실행기 / 서브에이전트 매니저를 통해 실행됩니다.
  그 완료가 새 이벤트가 되며 — 루프가 닫힙니다.
- **출력**은 컨트롤러의 텍스트와 도구 활동 스트림을 소비하여 하나 이상의
  싱크(stdout, TTS, Discord 등 설정한 것)로 라우팅합니다.

## 개념 문서가 이 수준에서 다루는 것과 다루지 않는 것

이 페이지는 아키텍처 개요입니다. 각 모듈의 깊은 이야기는 모듈별 자체
문서에 있습니다:

- [컨트롤러](../modules/controller.md) — 루프
- [입력](../modules/input.md) — 첫 번째 트리거
- [트리거](../modules/trigger.md) — 세계에서 에이전트로의 깨우기
- [출력](../modules/output.md) — 에이전트에서 세계로
- [도구](../modules/tool.md) — 에이전트의 손
- [서브에이전트](../modules/sub-agent.md) — 컨텍스트 범위가 한정된 대리인

단일 모듈 위에 얹기보다 자체 섹션에 두는 것이 마땅한 두 개의 횡단 요소:

- [채널](../modules/channel.md) — 도구, 트리거, 테라리움 전반에 걸쳐
  공유되는 통신 기반.
- [세션과 환경](../modules/session-and-environment.md) — 비공개 대 공유
  상태의 구분.

## 함께 보기

- [Python 객체로서의 에이전트](../python-native/agent-as-python-object.md)
  — 임베드할 때 이 동일한 그림이 평범한 Python에 어떻게 대응되는지.
- [impl-notes/stream-parser](../impl-notes/stream-parser.md) — 왜 도구가
  LLM이 멈추기 전에 시작되는지.
- [impl-notes/prompt-aggregation](../impl-notes/prompt-aggregation.md)
  — 이 루프를 구동하는 시스템 프롬프트가 어떻게 구성되는지.
