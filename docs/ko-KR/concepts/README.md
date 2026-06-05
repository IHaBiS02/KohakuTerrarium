---
title: 개념
summary: 크리처, 테라리움, 채널, 트리거, 플러그인, 그리고 컴포지션 대수를 위한 멘탈 모델.
tags:
  - concepts
  - overview
---

# 개념

개념 문서는 멘탈 모델을 가르칩니다. 레퍼런스가 아닙니다 — 필드 이름,
시그니처, 명령은 [reference/](../reference/README.md)에 있습니다.
가이드도 아닙니다 — 작업별 지침은
[guides/](../guides/README.md)에 있습니다. 개념 문서가 존재하는 이유는,
나머지 문서를 마주할 즈음 그 내용이 *당연하게 느껴지도록* 만들기 위해서입니다.

만약 어떤 개념 문서가 "여기 클래스 목록이 있습니다"처럼 읽힌다면, 무언가
잘못된 것입니다. 이슈로 알려 주세요.

## 읽기 경로

순서대로 읽을 필요는 없습니다. 지금 이 문서를 찾은 이유에 맞는 경로를
고르세요.

### 평가자 (20분)

이 프레임워크가 무엇이고, 자신에게 맞는지 알고 싶은 독자.

1. [왜 KohakuTerrarium인가](foundations/why-kohakuterrarium.md)
2. [에이전트란 무엇인가](foundations/what-is-an-agent.md)
3. [에이전트 구성하기](foundations/composing-an-agent.md)
4. [경계](boundaries.md)

### 빌더 (1시간)

`kt-biome`에 없는 크리처를 직접 만들고 싶은 독자.

1. 위의 평가자 경로
2. [모듈 개요](modules/README.md) → 필요에 따라 각 모듈 문서를 읽기
3. [Python 객체로서의 에이전트](python-native/agent-as-python-object.md)
4. [패턴](patterns.md)
5. [컴포지션 대수](python-native/composition-algebra.md) *(에이전트를 프로그래밍 방식으로 엮고 싶을 때)*

### 멀티 에이전트 사용자

크리처 팀을 운영하고 싶은 독자.

1. 빌더 경로에서 시작하세요.
2. [멀티 에이전트 개요](multi-agent/README.md)
3. [테라리움](multi-agent/terrarium.md)
4. [특권 노드](multi-agent/privileged-node.md)
5. [동적 그래프](multi-agent/dynamic-graph.md) *(런타임에 팀
   형태가 바뀔 때)*
6. [채널](modules/channel.md) *(이들이 의존하는 프리미티브)*

### 임베딩 / 대시보드 빌더

자신의 Python 프로세스, 서비스, 혹은 UI에서 KohakuTerrarium을 호스팅하고
싶은 독자.

1. [테라리움](multi-agent/terrarium.md) — 런타임 엔진과 그래프 모델.
2. [Studio](studio.md) — 엔진 위의 관리 계층.
3. [Python 객체로서의 에이전트](python-native/agent-as-python-object.md) — 더 저수준의 크리처 내부 구조.
4. [세션과 환경](modules/session-and-environment.md) — 크리처 비공개 상태 대 그래프 공유 상태.

### 멀티 머신 배포

대시보드와는 다른 머신(GPU 서버, 샌드박스 VM, 클라우드 노드)에서 크리처를
실행하고 싶은 독자.

1. [테라리움](multi-agent/terrarium.md) — Lab이 감싸는 엔진.
2. [Studio](studio.md) — Lab이 단독 실행과 멀티 노드에서
   동일하게 유지하는 관리 표면.
3. [Laboratory](laboratory.md) — 와이어 프로토콜, 세션 동기화,
   재개, 아이덴티티 모델.
4. 운영자 플레이북: [guides/laboratory.md](../guides/laboratory.md).

### 기여자 / 깊이 읽기

프레임워크 자체를 바꾸고 싶은 독자.

1. foundations의 모든 내용.
2. 모든 모듈 문서.
3. [impl-notes/](impl-notes/README.md)의 모든 구현 노트.
4. 그다음 dev 섹션의 [`dev/internals.md`](../dev/internals.md).

## 구조

```
concepts/
├── foundations/         이것이 왜 존재하는가; 에이전트란 무엇인가; 어떻게 구성하는가.
├── modules/             크리처의 모듈별 문서 하나씩.
├── python-native/       Python 값으로서의 에이전트; 컴포지션 대수.
├── multi-agent/         테라리움 엔진 + 특권 노드 + 동적 그래프.
├── studio.md            테라리움 위의 관리 계층.
├── laboratory.md        여러 머신에 걸치는 네트워크 계층.
├── impl-notes/          가르칠 가치가 있는 구체적 구현 선택들.
├── patterns.md          모듈을 조합할 때 떠오르는 것들.
├── boundaries.md        추상은 법이 아니라 기본값이다.
└── glossary.md          쉬운 한 문단짜리 정의.
```

읽다가 어떤 용어에서 막힌다면, [용어집](glossary.md)이 가장 빠른
조회처입니다.

## 개념 문서가 지키려는 약속

- **목록이 아니라 도출.** 모든 모듈은 제 자리를 스스로 증명합니다.
- **필수인 모듈은 없습니다.** 각 문서는 *경계에 갇히지 말 것*으로 마무리됩니다.
- **거친 부분에 정직.** 프레임워크가 실험적인 곳에서는,
  문서가 그렇다고 밝히고 [ROADMAP](../../ROADMAP.md)을 링크합니다.
- **나열이 아니라 가르침.** 카탈로그를 원한다면
  [reference/](../reference/README.md)를 보세요.

## 함께 보기

- [가이드](../guides/README.md) — 작업 중심의 방법 안내.
- [레퍼런스](../reference/README.md) — 명령, API, 필드에 대한 빠짐없는 조회.
- [개발](../dev/README.md) — 기여자를 위한 내부 구조.
