---
title: 컴포즈 대수
summary: 시퀀스 / 병렬 / 폴백 / 재시도 연산자로 에이전트와 비동기 콜러블을 순수 Python으로 엮습니다.
tags:
  - guides
  - python
  - composition
---

# 컴포지션

테라리움을 구축하지 않고 순수 Python으로 멀티 에이전트 안무를 짜고 싶은 독자를 위한 문서입니다.

컴포즈 대수는 에이전트와 비동기 콜러블을 합성 가능한 단위로 다룹니다. 네 개의 연산자(`>>`, `&`, `|`, `*`)가 시퀀스, 병렬, 폴백, 재시도를 아우릅니다. 모든 것이 계속 합성할 수 있는 `BaseRunnable`을 반환합니다.

개념 입문: [컴포지션 대수](../concepts/python-native/composition-algebra.md), [Python 객체로서의 에이전트](../concepts/python-native/agent-as-python-object.md).

크리처 바깥의 루프가 필요할 때 이 가이드를 사용하세요 — 승인될 때까지의 작성자 ↔ 리뷰어, 병렬 앙상블, 저렴-에서-비싼 폴백 체인. 공유 채널을 가진 수평 멀티 에이전트 시스템에는 [테라리움](terrariums.md)을 사용하세요.

## 연산자

| 연산자 | 의미 |
|---|---|
| `a >> b` | 시퀀스: `b(a(x))`. 자동 평탄화. 오른쪽의 딕셔너리는 `Router`가 됩니다. |
| `a & b` | 병렬: `asyncio.gather(a(x), b(x))`. 리스트를 반환합니다. |
| `a \| b` | 폴백: `a`가 예외를 던지면 `b`를 시도합니다. |
| `a * N` | 예외 발생 시 `a`를 최대 `N`번 추가로 재시도합니다. |

우선순위: `*` > `|` > `&` > `>>`.

콤비네이터:

- `Pure(fn_or_value)` — 평범한 콜러블을 감쌉니다.
- `.map(fn)` — 출력을 사후 변환합니다.
- `.contramap(fn)` — 입력을 사전 변환합니다.
- `.fails_when(pred)` — 술어가 매칭되면 예외를 던집니다(`|`와 합성됨).
- `pipeline.iterate(stream)` — 비동기 이터러블의 각 요소에 파이프라인을 적용합니다.

## `agent` vs `factory`

두 가지 에이전트 래퍼:

- `agent(config_or_path)` — **영속적** 에이전트(비동기 컨텍스트 매니저). 대화 컨텍스트가 호출에 걸쳐 누적됩니다. 하나의 긴 상호작용에 적합합니다.
- `factory(config)` — **호출당** 에이전트. 호출마다 새 에이전트를 만들며 상태가 이어지지 않습니다. 무상태 워커에 적합합니다.

```python
from kohakuterrarium.compose import agent, factory

async with await agent("@kt-biome/creatures/swe") as swe:
    r1 = await swe("Read the repo.")
    r2 = await swe("Now fix the auth bug.")   # 같은 대화

coder = factory(some_config)
r1 = await coder("Task 1")                    # 새 에이전트
r2 = await coder("Task 2")                    # 또 다른 새 에이전트
```

## 작성자 ↔ 리뷰어 루프

리뷰어가 승인할 때까지 두 에이전트 파이프라인을 반복합니다:

```python
import asyncio
from kohakuterrarium.compose import agent
from kohakuterrarium.core.config import load_agent_config

def make(name, prompt):
    c = load_agent_config("@kt-biome/creatures/general")
    c.name, c.system_prompt = name, prompt
    c.tools, c.subagents = [], []
    return c

async def main():
    async with await agent(make("writer", "You are a writer.")) as writer, \
               await agent(make("reviewer", "Strict reviewer. Say APPROVED when good.")) as reviewer:

        pipeline = writer >> (lambda text: f"Review this:\n{text}") >> reviewer

        async for feedback in pipeline.iterate("Write a haiku about coding."):
            print(f"Reviewer: {feedback[:120]}")
            if "APPROVED" in feedback:
                break

asyncio.run(main())
```

`.iterate()`는 파이프라인의 출력을 다음 입력으로 되먹여, 네이티브 `async for`로 루프하는 비동기 스트림을 만듭니다.

## 베스트 선택이 있는 병렬 앙상블

세 에이전트를 병렬로 실행하고, 가장 긴 답을 유지합니다:

```python
from kohakuterrarium.compose import factory

fast = factory(make("fast", "Answer concisely."))
deep = factory(make("deep", "Answer thoroughly."))
creative = factory(make("creative", "Answer imaginatively."))

ensemble = (fast & deep & creative) >> (lambda results: max(results, key=len))
best = await ensemble("What is recursion?")
```

`&`는 `asyncio.gather`로 디스패치하므로, 셋 모두 동시에 실행되고 합이 아니라 최대 지연시간만 지불합니다.

## 재시도 + 폴백 체인

비싼 전문가를 두 번 시도한 다음, 저렴한 제너럴리스트로 폴백합니다:

```python
safe = (expert * 2) | generalist
result = await safe("Explain JSON-RPC.")
```

오류 술어 폴백과 결합:

```python
cheap = fast.fails_when(lambda r: len(r) < 50)
pipeline = cheap | deep            # fast가 50자 미만을 반환하면 deep을 시도
```

## 라우팅

`>>`의 RHS에 있는 딕셔너리는 `Router`가 됩니다:

```python
router = classifier >> {
    "code":   coder,
    "math":   solver,
    "prose":  writer,
}
```

상류 단계는 딕셔너리 `{classifier_key: payload}`를 내보내야 하며, 라우터는 매칭되는 분기를 고릅니다. "분류 후 디스패치" 패턴에 훌륭합니다.

## 에이전트와 함수 섞기

평범한 콜러블은 `Pure`로 자동 래핑됩니다:

```python
pipeline = (
    writer
    >> str.strip                      # 출력에 대한 인자 없는 콜러블
    >> (lambda t: {"text": t})        # 람다
    >> reviewer
    >> json.loads                     # 리뷰어의 JSON 응답을 파싱
)
```

동기와 비동기 콜러블 모두 동작하며, 비동기는 자동으로 await됩니다.

## 부작용 로깅

```python
from kohakuterrarium.compose.effects import Effects

effects = Effects()
logged = effects.wrap(pipeline, on_call=lambda step, x, y: print(f"{step}: {x!r} -> {y!r}"))
result = await logged("input")
```

파이프라인을 바꾸지 않고 흐름을 디버깅하는 데 유용합니다.

## 언제 대신 테라리움을 쓰나

다음의 경우 테라리움을 고르세요:

- 크리처가 *지속적으로* 실행되며 자신의 스케줄에 따라 메시지에 반응해야 할 때.
- 핫플러그 크리처나 외부 관찰 가능성이 필요할 때.
- 여러 크리처가 워크스페이스(스크래치패드, 채널)를 공유하며 `Environment` 격리가 필요할 때.

다음의 경우 컴포지션을 고르세요:

- 애플리케이션이 오케스트레이터이고 필요할 때 에이전트를 호출할 때.
- 파이프라인이 단명할 때(요청 범위, 장기 실행 아님).
- 네이티브 Python 제어 흐름(`for`, `if`, `try`, `gather`)을 원할 때.

## 문제 해결

- **영속 `agent()`가 재사용 시 예외를 던짐.** 이것은 비동기 컨텍스트 매니저입니다 — `async with` 안에서 사용하세요.
- **파이프라인이 예기치 않게 리스트를 반환함.** 어딘가에서 `&`를 썼고, 결과는 리스트입니다. `>> (lambda results: ...)`를 추가해 합치세요.
- **재시도가 재시도하지 않음.** `* N`은 예외에서 트리거됩니다. `.fails_when(pred)`를 사용해 그럴듯해 보이는 성공을 예외로 변환하세요.
- **단계 간 타입 불일치.** 각 단계의 출력이 다음 단계의 입력입니다. `Pure` 함수(또는 람다)를 삽입해 맞추세요.

## 함께 보기

- [프로그래밍 방식 사용](programmatic-usage.md) — 기반이 되는 `Studio` / `Terrarium` / `Creature` / `Agent` API.
- [개념 / 컴포지션 대수](../concepts/python-native/composition-algebra.md) — 설계 근거.
- [레퍼런스 / Python API](../reference/python.md) — `compose.core`, `compose.agent`, 연산자 시그니처.
- [examples/code/](../../examples/code/) — `review_loop.py`, `ensemble_voting.py`, `debate_arena.py`, `smart_router.py`, `pipeline_transforms.py`.
