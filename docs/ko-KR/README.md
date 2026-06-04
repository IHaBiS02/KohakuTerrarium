---
title: KohakuTerrarium 문서
summary: 개념 모델, 가이드, 레퍼런스, 튜토리얼, 개발 노트를 모아 둔 시작점.
tags:
  - overview
  - docs
---

# KohakuTerrarium 문서

KohakuTerrarium은 단순한 LLM 래퍼가 아니라, 진짜 에이전트를 만들기 위한 프레임워크입니다.

이 프레임워크는 계층 구조로 되어 있습니다. 일급 추상은 **크리처(creature)** 입니다. 자체 컨트롤러, 도구, 서브에이전트, 트리거, 프롬프트, I/O를 갖춘 독립 실행형 에이전트죠. 크리처는 단독으로 실행되거나, 다른 크리처를 상속하거나, 패키지 안에 담겨 배포됩니다. **테라리움(terrarium)** 은 크리처를 호스팅하는 런타임 엔진입니다. 크리처 하나는 크리처가 하나뿐인 그래프이고, 팀은 채널로 연결된 그래프이며, 엔진은 그래프 변경에 따라오는 토폴로지·세션·핫플러그 관리를 담당합니다. **Studio**는 엔진 위에 있는 관리 프레임워크입니다. 패키지 카탈로그, 아이덴티티(LLM 프로필, API 키, MCP), 활성 세션 수명 주기, 저장된 세션 영속성, attach 스트림, 워크스페이스 에디터를 제공합니다. 웹 대시보드, 데스크톱 앱, `kt` CLI는 모두 Studio 위에 얹힌 어댑터입니다. 모든 것이 Python으로 되어 있어서, 어느 계층이든 직접 작성한 코드에 임베드할 수 있습니다.

이 문서는 네 가지 갈래로 나뉩니다. 튜토리얼(따라 하기), 가이드(작업 중심), 개념(멘탈 모델), 레퍼런스(빠짐없는 조회). 지금 자신의 상황에 맞는 것을 고르세요.

## 경로 선택

| 당신은... | 여기서 시작 |
|---|---|
| **프로젝트를 평가 중** | [시작하기](guides/getting-started.md) · [에이전트란 무엇인가](concepts/foundations/what-is-an-agent.md) · [`kt-biome`](https://github.com/Kohaku-Lab/kt-biome) |
| **CLI / 대시보드를 운영 중** | [시작하기](guides/getting-started.md) · [서빙](guides/serving.md) · [CLI 레퍼런스](reference/cli.md) |
| **크리처를 만드는 중** | [크리처](guides/creatures.md) · [설정](guides/configuration.md) · [커스텀 모듈](guides/custom-modules.md) |
| **Python에 임베드하는 중** | [프로그래밍 방식 사용](guides/programmatic-usage.md) · [컴포지션](guides/composition.md) · [Python API](reference/python.md) |
| **프레임워크에 기여하는 중** | [개발](dev/README.md) · [프레임워크 내부 구조](dev/internals.md) · [테스트](dev/testing.md) |

## 문서 구조

### 튜토리얼

단계별 학습 경로.

- [첫 크리처](tutorials/first-creature.md)
- [첫 테라리움](tutorials/first-terrarium.md)
- [첫 Python 임베딩](tutorials/first-python-embedding.md)

### 가이드

작업 중심 문서: "X는 어떻게 하나요".

- [시작하기](guides/getting-started.md) — 설치, 인증, 실행, 재개.
- [크리처](guides/creatures.md) — 구조, 상속, 패키징.
- [테라리움](guides/terrariums.md) — `Terrarium` 런타임 엔진, 멀티 크리처 와이어링, 특권 노드.
- [Studio](guides/studio.md) — 카탈로그, 아이덴티티, 세션, 영속성, attach, 에디터를 아우르는 `Studio` 관리 파사드.
- [세션](guides/sessions.md) — `.kohakutr` 영속성과 재개.
- [메모리](guides/memory.md) — 세션 기록에 대한 FTS, 시맨틱, 하이브리드 검색.
- [설정](guides/configuration.md) — 작업 중심의 "X는 어떻게 설정하나요".
- [프로그래밍 방식 사용](guides/programmatic-usage.md) — `Terrarium`, `Studio`, `Creature`, 그리고 더 저수준의 `Agent` 임베딩.
- [컴포지션](guides/composition.md) — `>>`, `&`, `|`, `*` 파이프라인.
- [커스텀 모듈](guides/custom-modules.md) — 도구, 입력, 출력, 트리거, 서브에이전트.
- [플러그인](guides/plugins.md) — 프롬프트 및 수명 주기 플러그인.
- [MCP](guides/mcp.md) — Model Context Protocol 서버.
- [패키지](guides/packages.md) — `kohaku.yaml`, 설치 모드, 배포.
- [서빙](guides/serving.md) — `kt web`, `kt app`, `kt serve` 데몬.
- [프론트엔드 레이아웃](guides/frontend-layout.md) — 대시보드 패널과 프리셋.
- [예제](guides/examples.md) — `examples/` 트리 둘러보기.

### 개념

멘탈 모델 — 왜 지금의 모습이 되었는가. 개념 문서는 필드 목록이 아니라 모델 자체를 가르칩니다. 단순히 설정하는 것이 아니라 이해하고자 하는 독자를 전제로 합니다.

- [개요](concepts/README.md)
- [기초](concepts/foundations/README.md)
- [모듈](concepts/modules/README.md) — 컨트롤러, 입력, 트리거, 도구, 서브에이전트, 출력, 채널, 플러그인, 메모리, 세션.
- [멀티 에이전트](concepts/multi-agent/README.md) — 테라리움, 특권 노드, 채널 토폴로지, 동적 그래프.
- [Python 네이티브](concepts/python-native/README.md) — Python 값으로서의 에이전트, 컴포지션 대수.
- [패턴](concepts/patterns.md) — 플러그인 안의 에이전트, 도구 안의 에이전트, 그리고 관련 활용.
- [경계](concepts/boundaries.md) — 추상을 무시해야 할 때, 프레임워크가 맞지 않을 때.
- [구현 노트](concepts/impl-notes/) — 스트림 파싱, 프롬프트 집계, 그 밖의 내부 구조.

### 레퍼런스

빠짐없는 조회.

- [CLI 레퍼런스](reference/cli.md) — 모든 `kt` 명령과 플래그.
- [설정 레퍼런스](reference/configuration.md) — 모든 설정 필드, 타입, 기본값.
- [HTTP API](reference/http.md) — REST 및 WebSocket 엔드포인트.
- [Python API](reference/python.md) — 클래스, 메서드, 프로토콜.
- [내장 요소 카탈로그](reference/builtins.md) — 기본 제공되는 모든 도구, 서브에이전트, I/O 모듈.
- [내장 플러그인](reference/builtin-plugins.md) — sandbox, budget, permgate, compact.auto 레퍼런스.
- [플러그인 훅](reference/plugin-hooks.md) — 모든 훅 시그니처.
- [v1.3.0 릴리스 노트](reference/release-notes-1.3.0.md) — 최종 변경 이력, 호환성 노트, 릴리스 절차, 검증 요약.

### 개발

프레임워크 자체에 기여하는 사람을 위한 문서.

- [개발 홈](dev/README.md)
- [테스트](dev/testing.md)
- [프레임워크 내부 구조](dev/internals.md)
- [프론트엔드 아키텍처](dev/frontend.md)

## 코드베이스 지도

소스는 독자의 의도가 아니라 런타임 서브시스템 단위로 구성되어 있습니다. 각 서브패키지의 패키지 로컬 `README.md` 파일이 내부 책임과 의존성 방향을 설명합니다.

```
src/kohakuterrarium/
  core/             에이전트 런타임, 컨트롤러, 실행기, 이벤트, 환경
  bootstrap/        LLM, 도구, I/O, 트리거를 위한 초기화 팩토리
  cli/              CLI 명령 핸들러 (Studio 서비스 위의 UI 계층)
  packages/         저수준 패키지 설치, 매니페스트, @pkg 해석 헬퍼
  terrarium/        런타임 엔진: 크리처, 그래프 토폴로지, 채널, 핫플러그
  studio/           관리 계층: 카탈로그, 아이덴티티, 세션, 영속성, attach, 에디터
  builtins/         내장 도구, 서브에이전트, I/O 모듈, TUI, 사용자 명령
  builtin_skills/   주문형 도구·서브에이전트 문서를 위한 마크다운 스킬 매니페스트
  session/          세션 스토어, 마이그레이션, 메모리 검색 프리미티브, 임베딩
  serving/          웹 / 데스크톱 실행 헬퍼
  api/              Studio + Terrarium 위의 FastAPI HTTP 및 WebSocket 어댑터
  modules/          도구, 입력, 출력, 트리거, 서브에이전트를 위한 프로토콜
  llm/              LLM 프로바이더, 프로필, API 키 관리
  parsing/          도구 호출 파싱 및 스트리밍
  prompt/           프롬프트 조립, 집계, 플러그인, 스킬 로딩
  testing/          테스트 인프라

src/kohakuterrarium-frontend/   Vue 웹 프론트엔드
kt-biome (별도 리포)          쇼케이스 패키지 — 크리처, 테라리움, 플러그인
examples/                       실행 가능한 예제
docs/                           이 트리
```

## 이 문서가 약속하는 것

- **가이드**는 X를 어떻게 하는지 알려줍니다.
- **개념**은 X가 왜 그렇게 동작하는지 알려줍니다.
- **레퍼런스**는 어떤 X가 존재하는지 모두 알려줍니다.
- **튜토리얼**은 처음부터 동작하는 첫 X까지 안내합니다.

어떤 페이지가 "포괄적(comprehensive)", "강력한(powerful)", "매끄러운(seamless)" 같은 말을 쓴다면 — 아마 시대에 뒤떨어진 내용일 겁니다. PR을 보내 주세요.
