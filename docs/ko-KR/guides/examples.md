---
title: 예제
summary: 함께 번들된 예제 크리처, 테라리움, 코드 둘러보기 — 무엇을 먼저 읽고 왜 읽어야 하는지.
tags:
  - guides
  - examples
---

# 예제

배우기 위해 실행 가능한 코드와 설정을 찾는 독자를 위한 문서입니다.

`examples/` 트리는 실행 가능한 자료를 종류별로 묶어 둡니다. 독립 실행형 에이전트 설정, 테라리움 설정, 플러그인 구현, 그리고 프레임워크를 임베드하는 Python 스크립트입니다. 각 폴더는 복사하거나 상속해 쓸 수 있는 패턴을 보여 줍니다.

개념 입문: [경계](../concepts/boundaries.md) — 예제는 의도적으로 가장자리 사례를 다룹니다.

## `examples/agent-apps/` — 독립 실행형 크리처

크리처가 하나뿐인 설정입니다. 다음으로 실행합니다:

```bash
kt run examples/agent-apps/<name>
```

| 에이전트 | 패턴 | 보여 주는 것 |
|---|---|---|
| `swe_agent` | 코딩 에이전트 | `kt-biome/creatures/swe`에 가까운, 도구를 많이 쓰는 크리처 |
| `discord_bot` | 그룹 채팅 봇 | 커스텀 Discord I/O, 임시(ephemeral), 네이티브 도구 호출 |
| `planner_agent` | 계획-실행-반성 | 스크래치패드 상태 머신 + 비평가 서브에이전트 |
| `monitor_agent` | 트리거 기반 | `input: none` + 타이머 트리거, 루프에 사용자 없음 |
| `conversational` | 스트리밍 ASR/TTS | Whisper 입력, TTS 출력, 대화형 서브에이전트 |
| `rp_agent` | 롤플레이 | 메모리 우선 설계, 시작 트리거, 페르소나 프롬프트 |
| `compact_test` | 컴팩션 부하 테스트 | 작은 컨텍스트 + 자동 컴팩트, 컴팩션 경로 검증용 |

관련 가이드: [크리처](creatures.md), [설정](configuration.md).

## `examples/terrariums/` — 멀티 에이전트 설정

```bash
kt terrarium run examples/terrariums/<name>
```

| 테라리움 | 토폴로지 | 크리처 |
|---|---|---|
| `novel_terrarium` | 피드백이 있는 파이프라인 | brainstorm → planner → writer |
| `code_review_team` | 게이트가 있는 루프 | developer, reviewer, tester |
| `research_assistant` | 코디네이터가 있는 스타 구조 | coordinator + searcher + analyst |

관련 가이드: [테라리움](terrariums.md).

## `examples/plugins/` — 플러그인 훅

훅 범주마다 하나씩의 예제입니다. 직접 작성할 때 레퍼런스로 활용하세요.

| 플러그인 | 훅 | 수준 |
|---|---|---|
| `hello_plugin` | `on_load`, `on_agent_start/stop` | 초급 |
| `tool_timer` | `pre/post_tool_execute`, 상태 | 초급 |
| `tool_guard` | `pre_tool_execute`, `PluginBlockError` | 중급 |
| `prompt_injector` | `pre_llm_call` (메시지 변형) | 중급 |
| `response_logger` | `post_llm_call`, `on_event`, `on_interrupt` | 중급 |
| `budget_enforcer` | 블로킹 + 상태를 갖춘 `pre/post_llm_call` | 고급 |
| `subagent_tracker` | `pre/post_subagent_run`, `on_task_promoted` | 고급 |
| `webhook_notifier` | 발사 후 망각(fire-and-forget) 콜백, `inject_event`, `switch_model` | 고급 |

관련 가이드: [플러그인](plugins.md). 필드별 상세 설명은 `examples/plugins/README.md`를 참고하세요.

## `examples/code/` — Python 임베딩

자신의 코드를 오케스트레이터로 삼아 프레임워크를 임베드하는 스크립트입니다. 각 스크립트는 컴포지션 대수의 서로 다른 단면이나 `Studio` / `Terrarium` / `Creature` / `Agent` API를 사용합니다.

| 스크립트 | 패턴 | 사용된 기능 |
|---|---|---|
| `programmatic_chat.py` | 라이브러리로서의 에이전트 | `Agent` 수명 주기 및 출력 핸들러 |
| `terrarium_solo.py` | 엔진 안의 단독 크리처 | `Terrarium.with_creature()`, `Creature.chat()` |
| `terrarium_recipe.py` | 코드로 만드는 테라리움 레시피 | `Terrarium.from_recipe()`, 채널, 엔진 이벤트 |
| `terrarium_hotplug.py` | 동적 토폴로지 | `Terrarium.add_creature()`, `connect()`, `disconnect()` |
| `discord_adventure_bot.py` | 봇이 소유하는 상호작용 | `agent()`, 동적 생성, 게임 상태 |
| `debate_arena.py` | 멀티 에이전트 턴 주고받기 | `agent()`, `>>`, `async for`, 영속 에이전트 |
| `task_orchestrator.py` | 동적 에이전트 토폴로지 | `factory()`, `>>`, `asyncio.gather` |
| `ensemble_voting.py` | 다양성을 통한 중복화 | `&`, `>>` 자동 래핑, `\|`, `*` |
| `review_loop.py` | 작성 → 리뷰 → 수정 | `.iterate()`, 영속 `agent()` |
| `smart_router.py` | 분류 후 디스패치 | `>> {dict}` 라우팅, `factory()`, `\|` 폴백 |
| `pipeline_transforms.py` | 데이터 추출 파이프라인 | `>>` 자동 래핑(`json.loads`, 람다), 에이전트 + 함수 |

관련 가이드: [프로그래밍 방식 사용](programmatic-usage.md), [컴포지션](composition.md).

## 처음 읽는 독자를 위한 읽기 순서

1. **무언가 실행해 보기.** `kt run examples/agent-apps/swe_agent` — 크리처가 어떻게 동작하는지 느껴 보세요.
2. **상속해 보기.** 폴더를 복사하고 `config.yaml`을 손본 뒤 다시 실행합니다.
3. **플러그인 추가하기.** `examples/plugins/tool_timer.py`를 크리처의 `plugins:` 목록에 넣습니다.
4. **Python으로 가기.** `examples/code/programmatic_chat.py`를 열어 실행합니다.
5. **컴포지션.** `examples/code/review_loop.py`로 컴포지션 대수가 실제로 동작하는 모습을 확인합니다.
6. **멀티 에이전트로 가기.** `examples/terrariums/code_review_team`을 실행하고 채널 트래픽을 지켜보세요.

## 함께 보기

- [시작하기](getting-started.md) — 환경 설정.
- [`kt-biome`](https://github.com/Kohaku-Lab/kt-biome) — 쇼케이스 패키지. 예제는 이 패키지의 패턴을 상당수 공유합니다.
- [튜토리얼](../tutorials/README.md) — 이 예제들과 짝을 이루는 안내형 따라 하기.
