---
title: Compose algebra
summary: 에이전트와 async callable을 composable unit으로 취급하는 네 연산자와 combinator set입니다.
tags:
  - concepts
  - python
  - composition
---

# Composition algebra

## 무엇인가

에이전트가 Python 값이 되면, 그것들을 서로 엮고 싶어집니다. **compose algebra**는
에이전트(그리고 모든 async callable)를 composable unit으로 취급하는 작은
연산자와 combinator set입니다:

- `a >> b` — sequence(`a`의 output이 `b`의 input이 됨)
- `a & b` — parallel(둘 다 실행하고 `[result_a, result_b]` 반환)
- `a | b` — fallback(`a`가 raise하면 `b` 시도)
- `a * N` — retry(실패 시 최대 `N`번 추가 시도)
- `pipeline.iterate(stream)` — async iterable의 각 element에 pipeline 적용;
  loop가 필요하면 output을 다시 input으로 feed

모든 것은 계속 compose할 수 있는 `BaseRunnable`을 반환합니다.

## 왜 존재하는가

크리처 안의 컨트롤러는 loop입니다. 하지만 때로는 크리처 *밖*에 loop를 원합니다.
승인될 때까지 writer ↔ reviewer 반복, 가장 좋은 답을 고르는 parallel ensemble,
provider 사이의 retry-with-fallback 같은 것들입니다. bare `asyncio.gather`와
`try/except`로도 가능하지만 call site가 지저분해집니다.

연산자는 asyncio 위의 ergonomic sugar입니다. 새로운 execution model을 도입하지
않습니다. 단지 "두 에이전트를 compose한다"가 "두 숫자를 더한다"처럼 읽히게 합니다.

## 어떻게 정의하는가

`BaseRunnable.run(input) -> Any`(async)가 protocol입니다. 이를 구현하는 것은
무엇이든 compose할 수 있습니다.

연산자:

- `__rshift__`는 pair를 `Sequence`로 감쌉니다(nested sequence 자동 flatten;
  오른쪽이 dict이면 `Router`가 됨).
- `__and__`는 `Product`로 감쌉니다. `run(x)`는 모든 branch에 `x`를 broadcast하고
  `asyncio.gather`를 await합니다.
- `__or__`는 `Fallback`으로 감쌉니다. exception에서 다음으로 fall through합니다.
- `__mul__`은 `Retry`로 감쌉니다. exception에서 최대 N번 다시 실행합니다.

추가 combinator:

- `Pure(value)` — plain value 또는 callable을 감쌉니다. input은 무시합니다.
- `Router(routes)` — input `{key: value}`를 matching runnable로 dispatch합니다.
- `.map(fn)` — input을 pre-transform합니다(`contramap`).
- `.contramap(fn)` — output을 post-transform합니다.
- `.fails_when(pred)` — predicate가 match하면 raise합니다. `|`와 함께 유용합니다.

Agent factory:

- `agent(config)` — runnable로 감싼 persistent agent. 호출 사이에 conversation
  context가 쌓입니다.
- `factory(config)` — per-call agent. invocation마다 fresh agent를 spawn하며
  persistent state가 없습니다.

## 어떻게 구현하는가

`compose/core.py`는 base protocol과 combinator class를 담습니다.
`compose/agent.py`는 agent를 runnable로 감쌉니다. `compose/effects.py`는
pipeline의 side effect recording을 위한 optional instrumentation입니다.

Agent-factory wrapper는 lifecycle boilerplate를 처리합니다. enter/exit에서
underlying `Agent`를 start / stop하고, input은 `inject_input` + output collection으로
전달합니다.

## 실제 예시

```python
import asyncio
from kohakuterrarium.compose import agent, factory
from kohakuterrarium.core.config import load_agent_config

def make_agent(name, prompt):
    c = load_agent_config("@kt-biome/creatures/general")
    c.name, c.system_prompt, c.tools, c.subagents = name, prompt, [], []
    return c

async def main():
    async with await agent(make_agent("writer", "You are a writer.")) as writer, \
               await agent(make_agent("reviewer", "You are a strict reviewer. Say APPROVED if good.")) as reviewer:

        pipeline = writer >> (lambda text: f"Review this:\n{text}") >> reviewer

        async for feedback in pipeline.iterate("Write a haiku about coding"):
            print(f"Reviewer: {feedback[:100]}")
            if "APPROVED" in feedback:
                break

    fast = factory(make_agent("fast", "Answer concisely."))
    deep = factory(make_agent("deep", "Answer thoroughly."))
    safe = (fast & deep) >> (lambda results: max(results, key=len))
    safe_with_retry = (safe * 2) | fast
    print(await safe_with_retry("What is recursion?"))

asyncio.run(main())
```

두 에이전트, persistent conversation, feedback loop, fallback과 retry가 붙은
parallel ensemble이 모두 plain Python 안에 있습니다.

## 따라서 할 수 있는 것

- **Review loop.** predicate가 만족될 때까지 writer `>>` reviewer `.iterate(...)`.
  새 orchestration code가 필요 없습니다.
- **Ensemble.** `(fast & deep) >> pick_best` — 두 agent를 병렬로 실행하고 결과를 결합합니다.
- **Fallback chain.** 싼 provider를 시도하고, 실패하면 더 강한 provider로 fallback합니다.
- **Transient failure에 대한 retry.** runnable을 `* N`으로 감쌉니다.
- **Streaming pipeline.** `.iterate(async_generator)`가 각 element를 전체 pipeline으로 처리합니다.

## 경계에 갇히지 마세요

Composition algebra는 선택 사항입니다. Creature config와 `Studio`, `Terrarium`,
또는 직접 `Creature.chat()`은 embedding use case 대부분을 다룹니다. 이 연산자들은
plain Python에서 runtime graph를 직접 관리하지 않고 multi-agent choreography를
원할 때 존재합니다.

상태 메모: algebra는 유용하지만 아직 진화 중입니다. 정확한 operator set은 feedback에
따라 늘거나 단순해질 수 있습니다. internal pipeline에는 사용해도 좋고, production
use는 early-stable로 취급하세요.

## See also

- [Agent as a Python object](agent-as-python-object.md) — 이것이 기반으로 삼는 토대.
- [Patterns](../patterns.md) — algebra와 embedded agent를 섞는 사용법.
- [guides/composition.md](../../guides/composition.md) — task-oriented usage.
- [reference/python.md — kohakuterrarium.compose](../../reference/python.md) — 전체 API.
