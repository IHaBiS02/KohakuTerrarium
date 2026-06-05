---
title: 개발
summary: 기여자를 위한 문서 — 내부 구조, 의존성 그래프, 프런트엔드, 테스트 전략.
tags:
  - dev
  - overview
---

# 개발

프레임워크 자체를 작업하는 기여자를 위한 문서입니다. 사용자를 위한 문서가 아닙니다.

## 기여 워크플로

설정, 브랜치 규칙, PR 흐름은 최상위 [CONTRIBUTING.md](../../CONTRIBUTING.md)를
참조하세요. 코드를 수정하기 전에 [CLAUDE.md](../../CLAUDE.md)를 읽어야 합니다.
이 문서에는 아키텍처 규칙(Creature vs Terrarium vs Root,
오케스트레이터로서의 컨트롤러, 비차단 도구 디스패치)과 스타일 규칙(현대적인 타입 힌트,
함수 내부 import 금지, `print` 대신 로깅 사용)이 담겨 있습니다.

## 이 섹션의 내용

- [아키텍처](internals.md) — 16개 런타임 흐름을 구현 수준에서 정리한 지도입니다.
  `src/kohakuterrarium/`와 함께 읽으세요.
- [테스트](testing.md) — 3계층 원칙(unit / integration / e2e), 감사 루프,
  `ScriptedLLM` / `TestAgentBuilder` 하네스, 다중 노드 테스트 패턴
  (`RealLabWorker`)을 다룹니다.
- [의존성 규칙](dependency-graph.md) — 리프 우선 import 원칙과
  `scripts/dep_graph.py`로 검증하는 방법을 설명합니다.
- [프런트엔드](frontend.md) — Vue 3 대시보드, 패널 등록, WebSocket 계약을
  설명합니다.

## 언제 무엇을 읽을지

- 이제 막 합류하셨나요? [CONTRIBUTING.md](../../CONTRIBUTING.md)부터 시작한 뒤
  [internals.md](internals.md)를 처음부터 끝까지 훑어보세요.
- 도구, 트리거, 모듈을 추가하나요? 먼저
  [../concepts/modules/](../concepts/modules/README.md) 아래의 관련 개념 문서를
  읽으세요. 개념 문서는 *왜*를 설명하고, 이 섹션은 *어디에*를 설명합니다.
- 에이전트 수명주기나 컨트롤러 루프를 변경하나요?
  [internals.md §Agent runtime](internals.md#1-agent-runtime)과 구현 노트를
  읽으세요. 특히
  [non-blocking-compaction](../concepts/impl-notes/non-blocking-compaction.md) 및
  [stream-parser](../concepts/impl-notes/stream-parser.md)를 확인하세요.
- 영속성을 다루나요? 코드를 보기 전에
  [session-persistence](../concepts/impl-notes/session-persistence.md)를 읽으세요.

## 코드 인접 문서

`src/kohakuterrarium/` 아래의 모든 하위 패키지에는 포함된 파일을 설명하는 자체
`README.md`가 있습니다. 이 문서들이 "실제로 여기에 무엇이 있는지"를 가장 정확하게
설명합니다. 이 섹션과 함께 활용하세요.
