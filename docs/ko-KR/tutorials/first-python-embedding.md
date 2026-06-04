---
title: Python에 임베딩하기
summary: Agent, Creature, Terrarium, Studio, 그리고 compose 대수를 통해 직접 작성한 Python 코드 안에서 에이전트를 실행합니다.
tags:
  - tutorials
  - python
  - embedding
---

# 첫 Python 임베딩

**문제:** 직접 작성한 Python 애플리케이션 안에서 크리처(creature)를 실행하고 싶습니다 — 출력을 캡처하고, 코드에서 입력을 구동하고, 다른 코드와 조합합니다.

**최종 상태:** `Terrarium`을 통해 크리처를 시작하고, `Creature.chat()`으로 출력을 스트리밍하고, 멀티 크리처 테라리움을 임베드하고, 세션 관리에 Studio를 사용하는 최소 스크립트입니다. 커스텀 출력 핸들러를 위한 저수준 `Agent` 예제도 포함됩니다.

**사전 준비:** [첫 크리처](first-creature.md). `import kohakuterrarium`을 할 수 있는 모드로 패키지가 설치되어 있어야 합니다.

이 프레임워크에서 에이전트는 설정이 아니라 Python 객체입니다. 설정은 그중 하나를 기술할 뿐입니다. `Terrarium.with_creature(...)`는 엔진과 함께 실행 중인 `Creature` 핸들을 빌드하며, 그것을 여러분이 소유합니다. 서브에이전트, `Terrarium` 엔진, `Creature` 핸들, `Studio` 세션은 모두 같은 형태입니다. 전체 멘탈 모델은 [Python 객체로서의 에이전트](../concepts/python-native/agent-as-python-object.md)를 참고하세요.

## 1단계 — 편집 가능 모드로 설치

목표: 여러분의 venv에서 `kohakuterrarium`을 임포트할 수 있게 합니다.

리포 루트에서:

```bash
uv pip install -e .[dev]
```

`[dev]` 엑스트라는 나중에 필요할 수 있는 테스트 헬퍼를 가져옵니다.

## 2단계 — `Creature.chat()`을 사용한 최소 임베드

목표: 실행 중인 크리처를 빌드하고, 입력 하나를 보내고, 응답을 스트리밍하고, 엔진을 깔끔하게 종료합니다.

`demo.py`:

```python
import asyncio

from kohakuterrarium import Terrarium


async def main() -> None:
    engine, creature = await Terrarium.with_creature(
        "@kt-biome/creatures/general"
    )

    try:
        async for chunk in creature.chat(
            "In one sentence, what is a creature in KohakuTerrarium?"
        ):
            print(chunk, end="", flush=True)
        print()
    finally:
        await engine.shutdown()


asyncio.run(main())
```

실행:

```bash
python demo.py
```

주목할 세 가지:

1. `Terrarium.with_creature`는 CLI와 동일한 방식으로 `@kt-biome/...`를 해석합니다.
2. 단독 크리처도 멀티 크리처 그래프에 쓰이는 것과 동일한 엔진이 호스팅합니다.
3. `Creature.chat(...)`은 텍스트 청크의 비동기 이터레이터입니다.

## 3단계 — 출력을 비우지 않고 입력 푸시하기

목표: 직접 작성한 스케줄러, 봇, 이벤트 루프에서 크리처에 입력을 공급합니다. 다른 출력 싱크가 렌더링을 담당할 때 `inject_input(...)`을 사용하세요.

```python
import asyncio

from kohakuterrarium import Terrarium


async def main() -> None:
    engine, creature = await Terrarium.with_creature(
        "@kt-biome/creatures/general"
    )
    try:
        await creature.inject_input(
            "Explain the difference between a creature and a terrarium."
        )
    finally:
        await engine.shutdown()


asyncio.run(main())
```

크리처는 자신에게 설정된 출력 모듈을 사용합니다. 직접 작성한 코드에서 간단한 스트리밍 텍스트를 원한다면 `Creature.chat(...)`을 선호하세요.

## 4단계 — 저수준 `Agent`로 출력 캡처하기

목표: 출력을 stdout 대신 직접 작성한 핸들러로 라우팅합니다. 이것은 커스텀 트랜스포트를 위한 고급 형태입니다. 대부분의 애플리케이션은 `Creature.chat()`이나 `Studio.sessions.chat`으로 시작해야 합니다.

```python
import asyncio

from kohakuterrarium.core.agent import Agent


async def main() -> None:
    parts: list[str] = []

    agent = Agent.from_path("@kt-biome/creatures/general")
    agent.set_output_handler(
        lambda text: parts.append(text),
        replace_default=True,
    )

    await agent.start()
    try:
        await agent.inject_input(
            "Describe three practical uses of a terrarium."
        )
    finally:
        await agent.stop()

    print("".join(parts))


asyncio.run(main())
```

`replace_default=True`는 stdout을 비활성화하여 여러분의 핸들러가 유일한 싱크가 되게 합니다.

## 5단계 — 테라리움 전체를 임베드하기

목표: 멀티 에이전트 구성을 CLI 대신 Python에서 구동합니다.

```python
import asyncio

from kohakuterrarium import Terrarium


async def main() -> None:
    async with await Terrarium.from_recipe(
        "@kt-biome/terrariums/swe_team"
    ) as engine:
        swe = engine["swe"]
        async for chunk in swe.chat("Summarize the team topology."):
            print(chunk, end="", flush=True)
        print()


asyncio.run(main())
```

실행 중인 테라리움을 프로그래밍 방식으로 *제어*하려면(크리처 추가, 채널 연결, 이벤트 관찰), `Terrarium` 자체의 메서드를 사용하세요: `add_creature`, `connect`, `disconnect`, `subscribe`, `shutdown`. 엔진 위의 사용자 대면 관리 관심사에는 `Studio`를 사용하세요.

## 6단계 — Studio로 세션 관리하기

목표: CLI 및 대시보드와 동일한 관리 파사드를 사용합니다: 활성 세션, 저장된 세션 영속성, 카탈로그, 설정, attach 정책, 에디터 워크플로.

```python
import asyncio

from kohakuterrarium import Studio


async def main() -> None:
    async with Studio() as studio:
        session = await studio.sessions.start_creature(
            "@kt-biome/creatures/general"
        )
        cid = session.creatures[0]["creature_id"]

        stream = await studio.sessions.chat.chat(
            session.session_id,
            cid,
            "What does Studio manage?",
        )
        async for chunk in stream:
            print(chunk, end="", flush=True)
        print()


asyncio.run(main())
```

`Studio`는 `Terrarium` 엔진을 감싸고 관리 네임스페이스를 추가합니다: `catalog`, `identity`, `sessions`, `persistence`, `attach`, `editors`.

## 7단계 — 에이전트를 값으로서 조합하기

"에이전트는 Python 객체"의 진짜 지렛대는, 그것을 다른 무엇 안에든 넣을 수 있다는 것입니다: 플러그인 안에, 트리거 안에, 도구 안에, 다른 에이전트의 출력 모듈 안에. [컴포지션 대수](../concepts/python-native/composition-algebra.md)는 흔한 형태 — 시퀀스, 폴백, 병렬, 재시도 — 를 위한 연산자(`>>`, `|`, `&`, `*`)를 제공합니다. 평범한 함수들의 파이프라인이 자연스럽게 느껴지기 시작하면, 그 연산자들을 꺼내 쓰세요.

## 배운 것

- `Creature`는 `Terrarium`이 호스팅하는 일반 Python 객체입니다. `chat()`은 그것을 비동기 이터레이터로 바꿉니다.
- `set_output_handler`나 직접적인 이벤트 제어가 필요할 때 저수준 `Agent`를 사용할 수 있습니다.
- `Terrarium`은 그래프 토폴로지 안에서 하나 또는 여러 크리처를 실행합니다.
- `Studio`는 엔진 위에서 활성 세션, 저장된 세션, 카탈로그, 아이덴티티, attach 정책, 에디터 워크플로를 관리합니다.
- CLI는 이 객체들의 한 소비자일 뿐입니다. 여러분의 애플리케이션이 또 다른 소비자가 될 수 있습니다.

## 다음에 읽을 것

- [Python 객체로서의 에이전트](../concepts/python-native/agent-as-python-object.md) — 개념과, 이것이 풀어주는 패턴들.
- [프로그래밍 방식 사용 가이드](../guides/programmatic-usage.md) — Python 표면에 대한 작업 중심 레퍼런스.
- [컴포지션 대수](../concepts/python-native/composition-algebra.md) — 에이전트를 Python 파이프라인으로 와이어링하는 연산자.
- [Python API 레퍼런스](../reference/python.md) — 빠짐없는 시그니처.
