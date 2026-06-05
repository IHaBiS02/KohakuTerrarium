---
title: Python object로서의 에이전트
summary: 왜 모든 에이전트가 Python object인지, 그것이 무엇을 가능하게 하는지, embedding이 CLI 실행과 어떻게 다른지 설명합니다.
tags:
  - concepts
  - python
  - embedding
---

# Python object로서의 에이전트

## 무엇인가

KohakuTerrarium에서 에이전트는 config file이 아닙니다. config file은 그저 하나를
설명할 뿐입니다. 주요 public handle은 실행 중인 `Creature`입니다. 이는
`Terrarium` engine이 host하는 async Python object입니다. 서브에이전트는 parent
creature 안에 nested된 같은 agent runtime입니다. `Studio`는 catalog, identity,
active session, persistence, attach, editor flow를 위한 engine 위의 management
facade입니다. 더 낮은 수준의 `kohakuterrarium.core.agent.Agent`도 advanced
event/output control을 위해 여전히 존재합니다.

모든 것은 callable이고, awaitable이고, composable합니다.

## 왜 중요한가

대부분의 에이전트 시스템은 두 계층을 노출합니다:

1. "에이전트"를 위한 configuration layer(YAML, JSON).
2. config를 읽고 behaviour를 만드는 runtime(보통 server나 CLI).

그 위에 만들고 싶은 behaviour는 대개 세 번째 계층에 살아야 합니다. 다른 process,
다른 container, 다른 plugin system입니다. 함수 호출 하나로 될 일을 하기에는
hop이 너무 많습니다.

KohakuTerrarium은 계층을 접습니다. `kohakuterrarium`을 import하고, config를
로드하고, 에이전트를 spawn하고, 호출하고, event로 원하는 일을 할 수 있습니다.
에이전트는 값입니다. 값은 다른 값 안에 들어갈 수 있습니다.

## 핵심 표면의 모습

Application code에서는 engine-level `Creature` wrapper에서 시작하세요.
graph membership과 streaming chat handle을 제공합니다:

```python
from kohakuterrarium import Terrarium

engine, creature = await Terrarium.with_creature("@kt-biome/creatures/swe")
try:
    async for chunk in creature.chat("What does this do?"):
        print(chunk, end="")
finally:
    await engine.shutdown()
```

직접 event injection, custom output handler, 기타 low-level control이 필요할
때만 `Agent`로 내려가세요:

```python
from kohakuterrarium.core.agent import Agent

agent = Agent.from_path("@kt-biome/creatures/swe")
agent.set_output_handler(lambda text: print(text, end=""), replace_default=True)

await agent.start()
await agent.inject_input("Explain what this codebase does.")
await agent.stop()
```

Terrarium recipe도 같은 형태를 따릅니다:

```python
from kohakuterrarium import Terrarium

async with await Terrarium.from_recipe("@kt-biome/terrariums/swe_team") as engine:
    swe = engine["swe"]
    await swe.inject_input("Fix the auth bug.")
```

Runtime hosting뿐 아니라 catalog/settings/session/persistence policy도 필요하면
engine을 `Studio`로 감싸세요:

```python
from kohakuterrarium import Studio

async with Studio() as studio:
    session = await studio.sessions.start_creature("@kt-biome/creatures/general")
    print(session.session_id)
```

## 따라서 할 수 있는 것

진짜 payoff는 "에이전트가 Python이다"가 아니라, "에이전트가 Python이고 module도
Python이므로 어떤 module 안에도 에이전트를 넣을 수 있다"입니다. 구체적인 pattern:

### 플러그인 안의 에이전트(smart guard)

`pre_tool_execute` plugin이 작은 nested agent를 실행해 tool call을 허용할지
결정합니다. 외부 크리처의 main conversation은 깨끗하게 유지되고, guard는 자기
context에서 reasoning합니다.

### 플러그인 안의 에이전트(seamless memory)

`pre_llm_call` plugin이 작은 retrieval agent를 실행해 session event log(또는
external vector store)를 검색하고, 관련 과거 content를 골라 LLM message에
주입합니다. 외부 크리처 입장에서는 memory가 그저 "더 잘 동작"합니다.

### 트리거 안의 에이전트(adaptive watcher)

`timer: 60s` 대신, `fire()` body가 매 tick 작은 agent를 실행하는 custom trigger를
둡니다. agent는 현재 state를 보고 외부 크리처를 깨울지 결정합니다. 고정 rule을
따르지 않는 ambient intelligence입니다.

### 도구 안의 에이전트(context-isolated specialist)

호출되면 fresh agent를 spawn해 일을 수행하는 도구입니다. LLM은 다른 도구와 같은
방식으로 호출하지만, 도구 구현은 하나의 전체 sub-system입니다. sub-system이 완전히
격리되어야 할 때 유용합니다. 다른 model, 다른 tool, 다른 prompt 같은 경우입니다.

### Output module 안의 에이전트(routing receptionist)

각 text chunk를 *어디로* 보낼지 결정하는 output module입니다. 단순 rule이면
switch statement로 충분하지만, 미묘한 routing에는 stream을 읽고 판단하는 agent를
wire할 수 있습니다.

## 이것이 가능하게 하는 cross-ref

[patterns](../patterns.md) 문서는 이 각각을 minimal snippet과 함께 설명합니다.
이 concept doc의 목적은 그중 *아무것도 특수하지 않다*는 점을 분명히 하는 것입니다.
"agent is a first-class Python value"의 직접적인 응용입니다.

## 경계에 갇히지 마세요

크리처를 만들기 위해 Python을 쓸 필요는 없습니다. 대부분의 경우 config만으로
충분합니다. 하지만 creature config가 벽에 부딪히고, "에이전트가 수행 중인 step
안에서 판단하는 에이전트"가 필요해진다면 Python substrate는 이미 있습니다.
새 plugin system은 필요 없습니다.

## See also

- [Composition algebra](composition-algebra.md) — Python-side pipeline을 위한 ergonomic operator.
- [Patterns](../patterns.md) — 이것이 열어주는 의외의 사용법.
- [guides/programmatic-usage.md](../../guides/programmatic-usage.md) — 이 페이지의 task-oriented 버전.
- [reference/python.md](../../reference/python.md) — signature와 API index.
