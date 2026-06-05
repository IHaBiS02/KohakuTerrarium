---
title: 의존성 그래프
summary: 모듈 import 방향 불변식과 이를 강제하는 테스트.
tags:
  - dev
  - internals
  - architecture
---

# 의존성 규칙

이 패키지는 엄격한 단방향 import 원칙을 따릅니다. 이 원칙은 관례로 강제되고
`scripts/dep_graph.py`로 검증됩니다. 런타임 순환은 0개입니다. 이 상태를 유지하세요.

## 한 단락으로 보는 규칙

`utils/`는 리프입니다. 모든 것이 여기에서 import하지만, `utils/`는 프레임워크에서
아무것도 import하지 않습니다. `modules/`는 프로토콜만 담습니다. `core/`는 creature
런타임입니다. `modules/`와 `utils/`를 import하지만, **절대** `builtins/`,
`terrarium/`, `studio/`, `bootstrap/`, `api/`, `cli/`를 import하지 않습니다.
`bootstrap/`과 `builtins/`는 `core/` + `modules/` 위에서 구체적인 런타임 조각을
조립합니다. `terrarium/`은 그래프 안에서 creature를 호스팅하며 `core/` +
`bootstrap/`을 import합니다. `studio/`는 관리 정책을 위해 `terrarium/` 위에
위치합니다. `cli/`와 `api/`는 `studio/` / `terrarium/` 위의 최상위 어댑터이며
실행 연결 코드를 포함합니다.

## 계층

리프(하단)에서 전송 계층(상단)까지의 구조는 다음과 같습니다.

```
  cli/, api/                    <- 사용자/API 어댑터
  studio/                       <- 관리 facade 및 정책
  serving/                      <- 실행 헬퍼 + 레거시 호환 래퍼
  terrarium/                    <- creature 그래프 런타임 엔진
  bootstrap/, builtins/         <- 조립 + 구현
  core/                         <- creature 런타임
  modules/                      <- 프로토콜(및 일부 기본 클래스)
  parsing/, prompt/, llm/, …    <- 지원 패키지
  testing/                      <- 전체 스택에 의존하며 테스트에서만 사용
  utils/                        <- 리프
```

계층별 세부 사항은 다음과 같습니다.

- **`utils/`** — 로깅, async 헬퍼, 파일 가드를 담습니다. 프레임워크에서 아무것도
  import하면 안 됩니다. 여기에 프레임워크 import를 추가하는 것은 거의 항상
  잘못된 선택입니다.
- **`modules/`** — 프로토콜 및 기본 클래스 정의입니다. `BaseTool`,
  `BaseOutputModule`, `BaseTrigger` 등이 여기에 속합니다. 구현을 포함하지 않으므로
  위의 어떤 계층도 이 계층에 의존할 수 있습니다.
- **`core/`** — `Agent`, `Controller`, `Executor`, `Conversation`,
  `Environment`, `Session`, 채널, 이벤트, 레지스트리입니다. 런타임입니다.
  `core/`는 절대 `terrarium/`, `builtins/`, `bootstrap/`, `serving/`, `cli/`,
  `api/`를 import하면 안 됩니다. 그렇게 하면 순환이 다시 생깁니다.
- **`bootstrap/`** — 설정(LLM, tools, IO, subagents, triggers)에서 `core/`
  컴포넌트를 만드는 팩터리 함수입니다. `core/`와 `builtins/`를 import합니다.
- **`builtins/`** — 구체적인 도구, 서브 에이전트, 입력, 출력, TUI, 사용자 명령입니다.
  내부 카탈로그(`tool_catalog`, `subagent_catalog`)는 지연 로더를 가진 리프
  모듈입니다.
- **`terrarium/`** — creature 그래프 런타임입니다. `core/`, `bootstrap/`,
  `builtins/`를 import합니다. 이들 중 어느 것도 `terrarium/`을 import하지 않습니다.
- **`studio/`** — 카탈로그, identity, 활성 세션, 저장된 세션 영속성, attach 정책,
  편집기를 위한 관리 facade입니다. `terrarium/`과 하위 계층에 의존합니다.
- **`serving/`** — 웹/데스크톱 실행 헬퍼와 레거시 호환 래퍼입니다. 새로운 관리 코드는
  `studio/`에 두어야 합니다.
- **`cli/`, `api/`** — 최상위 계층입니다. 하나는 argparse 진입점이고, 다른 하나는
  FastAPI 앱입니다. 관리는 `studio/`에, 런타임 동작은 `terrarium/`에 위임합니다.

진실의 원천으로 사용하는 ASCII 의존성 흐름은
[`src/kohakuterrarium/README.md`](../../src/kohakuterrarium/README.md)를
참조하세요.

## 이 규칙이 필요한 이유

이 규칙은 세 가지 목표를 가집니다.

1. **순환 없음.** 순환은 초기화 순서를 취약하게 만들고, 부분 import 오류와 시작 시점에
   문제가 되는 import-time 부작용을 일으킵니다.
2. **테스트 용이성.** `core/`가 `terrarium/`을 import하지 않으면 다중 에이전트
   런타임을 띄우지 않고도 컨트롤러를 단위 테스트할 수 있습니다. `modules/`가
   프로토콜만 담고 있으면 구현을 쉽게 교체할 수 있습니다.
3. **명확한 변경 표면.** `utils/`를 수정하면 모든 것이 다시 빌드됩니다. `cli/`를
   수정하면 다른 것은 영향을 받지 않습니다. 계층은 예측 가능한 영향 범위를 제공합니다.

역사적 참고: 예전에는 `builtins.tools.registry → terrarium.runtime → core.agent →
builtins.tools.registry` 순환이 있었습니다. 카탈로그/헬퍼 모듈을 도입하고 terrarium
root-tool 구현을 `terrarium/` 아래로 옮겨 이 순환을 끊었습니다. `core/__init__.py`는
공개 export를 지연 처리하기 위해 여전히 모듈 수준 `__getattr__`를 사용하지만, 새 함수
내부 import는 순환 회피책으로 쓰기보다 dep-graph 허용 목록으로 정당화되어야 합니다.

## 도구 — `scripts/dep_graph.py`

정적 AST 분석기입니다. `src/kohakuterrarium/` 아래의 모든 `.py`를 순회하고, 파일을
UTF-8로 읽은 뒤 `import` / `from ... import`를 파싱하여 edge를 다음처럼 분류합니다.

- **runtime** — 모듈 로드 시 실행되는 최상위 import입니다.
- **TYPE_CHECKING** — `if TYPE_CHECKING:`으로 보호됩니다. 런타임 그래프에는
  포함되지 않습니다.
- **in-function** — 함수 본문 내부 import입니다. 기본/순환 보기에는 숨은 순환도 보이도록
  이것들이 포함됩니다. `--module-only`는 예전의 최상위 전용 그래프를 복원합니다.

Import hygiene linting은 함수 내부 import를 stdlib, 필수 의존성, 선택 의존성,
플랫폼 전용 모듈, `scripts/dep_graph_allowlist.json` 기준으로 분류합니다. 허용 목록에
있는 모든 import에는 이유가 필요합니다.

### 명령

```bash
# 요약 통계 + 그룹 간 edge 수(기본값)
python scripts/dep_graph.py

# 런타임 SCC 순환 감지(기본적으로 함수 내부 import 포함)
python scripts/dep_graph.py --cycles

# 함수 내부 import 정책 보고서
python scripts/dep_graph.py --lint-imports

# JSON 덤프(그래프 + lint 결과)
python scripts/dep_graph.py --json

# 파싱 오류 / 순환 / lint 위반 시 0이 아닌 코드로 종료
python scripts/dep_graph.py --fail

# Graphviz DOT 출력(`dot -Tsvg`로 파이프 가능)
python scripts/dep_graph.py --dot > deps.dot

# matplotlib 그룹 + 모듈 플롯을 ./dep-graph.png로 렌더링
python scripts/dep_graph.py --plot

# 통계 + 순환 + import lint
python scripts/dep_graph.py --all
```

주요 출력은 다음과 같습니다.

- **Top fan-out** — 가장 많이 import하는 모듈입니다. 보통 조립 코드
  (`bootstrap/`, `core/agent.py`)입니다.
- **Top fan-in** — 가장 많이 import되는 모듈입니다. `utils/`, `modules/base`,
  `core/events.py`가 상위에 있어야 합니다.
- **Cross-group edges** — 패키지 경계를 넘는 edge 수를 막대그래프 스타일로 보여줍니다.
  `core/`에서 `terrarium/`으로 향하는 새 edge가 보이면 조사하세요.
- **SCCs** — 항상 비어 있어야 합니다. Tarjan 알고리즘이 자명하지 않은 SCC를 찾으면
  런타임 그래프에 순환이 있는 것입니다. 순환 보고서에는 예시 경로와 그 경로를 구성하는
  import 문이 포함됩니다.
- **Import hygiene** — `--lint-imports`는 허용되지 않는 함수 내부 import를 보고합니다.
  선택/플랫폼 import는 자동 허용됩니다. 의도적인 예외는
  `scripts/dep_graph_allowlist.json`에 둡니다.

`--plot` 플래그는 현재 작업 디렉터리에 `dep-graph.png`를 씁니다(그룹 수준 원형
레이아웃). 리팩터링으로 edge가 재배치될 때 PR 리뷰에 유용합니다.

### 실행해야 할 때

- 새 하위 패키지를 추가하는 PR을 만들기 전.
- 순환 import가 의심될 때. 증상은 시작 시 부분적으로 초기화된 모듈을 언급하는
  `ImportError`입니다.
- 큰 리팩터링 뒤의 sanity check로.

`python scripts/dep_graph.py --fail`을 실행하고 출력에 다음 문구가 포함되는지 확인하세요.

```
None found. The runtime import graph is acyclic.
```

0이 아닌 코드로 종료되면 병합 전에 파싱 오류, 순환, lint 위반을 수정하세요. CI는
전용 `test-dep-graph` 작업으로 `tests/unit/test_dep_graph_lint.py`에서 같은 가드를
실행합니다.

## 새 패키지 추가하기

올바른 계층을 선택하세요. 다음을 질문해 보세요.

- **런타임 동작이 있나요, 아니면 기본 클래스 / 프로토콜뿐인가요?**
  프로토콜 → `modules/`. 런타임 → `core/` 또는 전용 하위 패키지.
- **`core.Agent`가 필요한가요?** 그렇다면 `core/` 내부가 아니라 `core/` 위에
  위치합니다.
- **기본 제공(KT와 함께 배포)인가요, 확장인가요?** 기본 제공은 `builtins/` 아래에 두고,
  확장은 별도 패키지에 두어 패키지 매니페스트로 연결합니다.

그다음 해당 계층의 import 규칙을 지키세요.

- `utils/`는 프레임워크 측에서 아무것도 import하지 않습니다.
- `modules/`는 `utils/`와 핵심 typing만 import하고, 그 외에는 import하지 않습니다.
- `core/`는 `modules/`, `utils/`, `llm/`, `parsing/`, `prompt/`를 import합니다.
  절대 `terrarium/`, `serving/`, `builtins/`, `bootstrap/`을 import하지 않습니다.
- `bootstrap/`과 `builtins/`는 `core/` + `modules/`를 import합니다.
- 나머지는 그 위에 위치합니다.

새 edge가 어색하게 느껴진다면 실제로도 그럴 가능성이 큽니다. 함수 내부 import로 덮어
넘기지 말고, 순환을 끊기 위해 `tool_catalog` 같은 리프 헬퍼 모듈을 도입하세요. 함수
내부 import는 권장되지 않으며(CLAUDE.md §Import Rules), 첫 선택지가 아니라 최후의
수단입니다.

## 함께 보기

- [CLAUDE.md §Import Rules](../../CLAUDE.md) — 이 원칙이 강제하는 규칙입니다.
- [`src/kohakuterrarium/README.md`](../../src/kohakuterrarium/README.md) —
  표준 ASCII 흐름도입니다.
- [internals.md](internals.md) — 각 하위 패키지가 어떤 용도인지 흐름별로 정리한
  지도입니다.
