---
title: 프로그래밍 방식 사용
summary: Studio, Terrarium, Creature, Agent를 직접 작성한 Python 코드에서 구동합니다.
tags:
  - guides
  - python
  - embedding
---

# 프로그래밍 방식 사용

직접 작성한 Python 코드 안에 에이전트를 임베드하려는 독자를 위한 문서입니다.

크리처(creature)는 설정 파일이 아닙니다. 설정은 크리처 하나를 기술할 뿐입니다. 실행 중인 크리처는 `Terrarium` 엔진이 호스팅하는 비동기 Python 객체입니다. `Studio`는 그 엔진 위에 있는 관리 파사드로, 카탈로그, 아이덴티티, 활성 세션, 저장된 세션, attach 정책, 에디터 워크플로를 담당합니다. KohakuTerrarium의 모든 것은 호출 가능하고 await 가능합니다. 직접 작성한 코드가 오케스트레이터이고, 에이전트는 그 코드가 호출하는 워커입니다.

개념 입문: [Studio](../concepts/studio.md), [Terrarium](../concepts/multi-agent/terrarium.md), [Python 객체로서의 에이전트](../concepts/python-native/agent-as-python-object.md), [컴포지션 대수](../concepts/python-native/composition-algebra.md).

## 진입점

| 표면 | 사용 시점 |
|---|---|
| `Studio` | 관리 파사드입니다. 패키지/카탈로그, 설정/아이덴티티, 활성 세션, 저장된 세션, attach 정책, 에디터 워크플로에 사용합니다. |
| `Terrarium` | 런타임 엔진입니다. 크리처를 추가하고, 연결하고, 이벤트를 관찰합니다. 단일 크리처 작업과 멀티 크리처 작업을 같은 엔진이 처리합니다. |
| `Creature` | 엔진에서 실행 중인 크리처입니다 — `chat()`, `inject_input()`, `get_status()`. `Terrarium.add_creature` / `with_creature`가 반환합니다. |
| `Agent` | 더 저수준입니다. 크리처 뒤에 있는 LLM 컨트롤러입니다. 이벤트, 트리거, 출력 핸들러를 직접 제어해야 할 때 사용합니다. |

최상위 임포트는 안정적으로 유지됩니다: `from kohakuterrarium import Studio, Terrarium, Creature, EngineEvent, EventFilter`.

수명이 긴 테라리움 그래프나 레시피를 수동으로 관리하지 않는 가벼운 Python 요청 파이프라인이 필요하다면 [컴포지션](composition.md)을 참고하세요.

## `Studio` — 관리 파사드

CLI나 대시보드와 동일한 책임을 임베드할 때 `Studio`를 사용합니다. 세션 시작/목록/중지, 저장된 `.kohakutr` 파일 재개, 패키지 조회, 워크스페이스 편집, attach 스트림 노출 등입니다.

```python
import asyncio
from kohakuterrarium import Studio

async def main():
    async with Studio() as studio:
        session = await studio.sessions.start_creature(
            "@kt-biome/creatures/general"
        )
        cid = session.creatures[0]["creature_id"]

        stream = await studio.sessions.chat.chat(
            session.session_id,
            cid,
            "Explain this project in one paragraph.",
        )
        async for chunk in stream:
            print(chunk, end="", flush=True)

asyncio.run(main())
```

자주 쓰는 생성 헬퍼:

- `Studio()` — 빈 엔진을 가진 빈 Studio를 생성합니다.
- `await Studio.with_creature(config, *, pwd=None)` — Studio와 크리처 하나짜리 세션을 생성합니다.
- `await Studio.from_recipe(recipe, *, pwd=None)` — Studio와 레시피 세션을 생성합니다.
- `await Studio.resume(store, *, pwd=None, llm_override=None)` — 저장된 세션을 새 Studio로 재개합니다.
- `await studio.shutdown()` — 기반 엔진을 중지합니다. `async with`에서도 호출됩니다.

주요 네임스페이스:

- `studio.sessions` — 활성 그래프/세션 수명 주기와 크리처별 chat/control/state 헬퍼.
- `studio.catalog` — 패키지, 내장 요소, 워크스페이스 크리처/모듈 목록, 인트로스펙션.
- `studio.identity` — LLM 프로필/백엔드, API 키, Codex 인증, MCP, UI 환경설정.
- `studio.persistence` — 저장된 세션의 목록/해석/재개/포크/기록/뷰어/내보내기/삭제.
- `studio.attach` — chat, 채널 옵저버, trace/logs, files, pty에 사용할 수 있는 라이브 attach 정책.
- `studio.editors` — 워크스페이스 크리처/모듈 스캐폴딩과 쓰기.

각 네임스페이스의 작업 중심 예제는 [Studio 가이드](studio.md)를 참고하세요.

## `Terrarium` — 엔진

프로세스당 엔진 하나가 모든 크리처를 호스팅합니다. 단일 에이전트는 크리처가 하나인 그래프이고, 레시피는 채널로 연결된 그래프입니다.

### 단일 크리처

```python
import asyncio
from kohakuterrarium import Terrarium

async def main():
    engine, alice = await Terrarium.with_creature("@kt-biome/creatures/swe")
    try:
        async for chunk in alice.chat("Explain what this codebase does."):
            print(chunk, end="", flush=True)
    finally:
        await engine.shutdown()

asyncio.run(main())
```

`Terrarium.with_creature(config)`는 엔진을 구성하고 크리처가 하나인 그래프에 크리처 하나를 추가합니다. 반환된 `Creature`는 `chat()`, `inject_input()`, `is_running`, `graph_id`, `get_status()`를 노출합니다.

### 레시피 (멀티 크리처)

```python
import asyncio
from kohakuterrarium import Terrarium

async def main():
    engine = await Terrarium.from_recipe("@kt-biome/terrariums/swe_team")
    try:
        # 크리처들이 실행 중입니다. id로 그중 하나에게 말을 겁니다
        swe = engine["swe"]
        async for chunk in swe.chat("Fix the off-by-one in pagination.py"):
            print(chunk, end="", flush=True)
    finally:
        await engine.shutdown()

asyncio.run(main())
```

레시피는 "이 크리처들을 추가하고, 이 채널들을 선언하고, 이 listen/send 엣지들을 와이어링하라"를 기술합니다. `from_recipe()`는 이를 따라가며 모든 크리처를 하나의 그래프에 배치하고 시작시킵니다.

### 비동기 컨텍스트 매니저

```python
async with Terrarium() as engine:
    alice = await engine.add_creature("@kt-biome/creatures/general")
    bob   = await engine.add_creature("@kt-biome/creatures/general")
    await engine.connect(alice, bob, channel="alice_to_bob")
    # ...
# 종료 시 shutdown() 실행
```

### 핫플러그

토폴로지는 런타임에 변경될 수 있습니다. 그래프 간 `connect()`는 두 그래프를 병합합니다(환경은 합집합, 연결된 세션 스토어는 하나로 병합됨). `disconnect()`는 그래프를 분할할 수 있습니다(부모 세션이 양쪽에 복사됨).

```python
async with Terrarium() as engine:
    a = await engine.add_creature("@kt-biome/creatures/general")
    b = await engine.add_creature("@kt-biome/creatures/general")
    # a와 b는 별개의 그래프에 존재합니다

    result = await engine.connect(a, b, channel="a_to_b")
    # result.delta_kind == "merge" — 이제 a와 b는 하나의 그래프,
    # 하나의 환경, 하나의 세션 스토어를 공유합니다

    await engine.disconnect(a, b, channel="a_to_b")
    # 다시 두 그래프로 분할됩니다. 각각 병합된 기록을 가져갑니다
```

[`examples/code/terrarium_hotplug.py`](../../examples/code/terrarium_hotplug.py)를 참고하세요.

### 엔진 이벤트 관찰

```python
from kohakuterrarium import EventFilter, EventKind

async with Terrarium() as engine:
    async def watch():
        async for ev in engine.subscribe(
            EventFilter(kinds={EventKind.TOPOLOGY_CHANGED, EventKind.CREATURE_STARTED})
        ):
            print(ev.kind.value, ev.creature_id, ev.payload)
    asyncio.create_task(watch())
    # ... 엔진을 구동합니다
```

엔진이 하는 관찰 가능한 모든 일 — 텍스트 청크, 채널 메시지, 토폴로지 변경, 세션 포크, 오류 — 은 `EngineEvent`로 드러납니다. `EventFilter`는 kind, 크리처 ID, 그래프 ID, 채널 이름을 AND로 결합합니다.

### 주요 메서드

- `await Terrarium.with_creature(config)` — 엔진 + 크리처 하나.
- `await Terrarium.from_recipe(recipe)` — 엔진 + 적용된 레시피.
- `await Terrarium.resume(store, *, pwd=None, llm_override=None)` — 엔진을 빌드하고 저장된 세션을 채택합니다.
- `await engine.adopt_session(store, *, pwd=None, llm_override=None)` — 기존 엔진으로 재개하고 그래프 id를 반환합니다.
- `await engine.add_creature(config, *, graph=None, start=True)` — 기존 그래프에 추가하거나 새 싱글톤 그래프를 만듭니다.
- `await engine.remove_creature(creature)` — 중지하고 제거합니다. 그래프를 분할할 수 있습니다.
- `await engine.add_channel(graph, name, kind=...)` — 채널을 선언합니다.
- `await engine.connect(a, b, channel=...)` — `a → b`를 와이어링합니다. 필요하면 그래프를 병합합니다.
- `await engine.disconnect(a, b, channel=...)` — 하나 또는 모든 엣지를 제거합니다. 분할할 수 있습니다.
- `await engine.wire_output(creature, sink)` / `await engine.unwire_output(creature, sink_id)` — 보조 출력 싱크.
- `engine[id]`, `id in engine`, `for c in engine`, `len(engine)` — Python스러운 접근자.
- `engine.list_graphs()` / `engine.get_graph(graph_id)` — 그래프 인트로스펙션.
- `engine.status()` / `engine.status(creature)` — 집계 또는 크리처별 상태 딕셔너리.
- `await engine.shutdown()` — 모든 크리처를 중지합니다. 멱등적입니다.

런타임 메커니즘에는 `Terrarium`을 사용하세요. 카탈로그, 설정, 저장된 세션, attach, 에디터 관리도 필요하다면 `Studio`를 사용하세요.

## `Agent` — 완전한 제어

```python
import asyncio
from kohakuterrarium.core.agent import Agent

async def main():
    agent = Agent.from_path("@kt-biome/creatures/swe")
    agent.set_output_handler(
        lambda text: print(text, end=""),
        replace_default=True,
    )
    await agent.start()
    await agent.inject_input("Explain what this codebase does.")
    await agent.stop()

asyncio.run(main())
```

주요 메서드:

- `Agent.from_path(path, *, input_module=..., output_module=..., session=..., environment=..., llm_override=..., pwd=...)` — 설정 폴더 또는 `@pkg/...` 참조로부터 빌드합니다.
- `await agent.start()` / `await agent.stop()` — 수명 주기.
- `await agent.run()` — 내장 루프(입력에서 가져오고, 트리거를 디스패치하고, 컨트롤러를 실행).
- `await agent.inject_input(content, source="programmatic")` — 입력 모듈을 우회해 입력을 푸시합니다.
- `await agent.inject_event(TriggerEvent(...))` — 임의의 이벤트를 푸시합니다.
- `agent.interrupt()` — 현재 처리 사이클을 중지합니다(논블로킹).
- `agent.switch_model(profile_name)` — 런타임에 LLM을 변경합니다.
- `agent.llm_identifier()` — 정규 `provider/name[@variations]` 식별자를 읽습니다.
- `agent.set_output_handler(fn, replace_default=False)` — 출력 싱크를 추가하거나 교체합니다.
- `await agent.add_trigger(trigger)` / `await agent.remove_trigger(id)` — 런타임 트리거 관리.

속성:

- `agent.is_running: bool`
- `agent.tools: list[str]`, `agent.subagents: list[str]`
- `agent.conversation_history: list[dict]`

## `Creature` — 스트리밍 채팅

`Creature.chat(message)`는 컨트롤러가 스트리밍하는 대로 텍스트 청크를 산출합니다. 도구 활동과 서브에이전트 이벤트는 여전히 기반 출력/이벤트 경로로 방출됩니다. `Creature`는 단순한 텍스트 스트림과 상태 핸들에 집중합니다.

```python
import asyncio
from kohakuterrarium import Terrarium

async def main():
    engine, creature = await Terrarium.with_creature("@kt-biome/creatures/swe")
    try:
        async for chunk in creature.chat("What does this do?"):
            print(chunk, end="")
        print()
    finally:
        await engine.shutdown()

asyncio.run(main())
```

출력을 비우지 않고 입력을 푸시하려면 `Creature.inject_input(message, source=...)`를 사용하고, 모델, 도구, 서브에이전트, 그래프 id, 채널, 작업 디렉터리 상태가 필요하면 `Creature.get_status()`를 사용하세요.

## 출력 처리

`set_output_handler`로 임의의 호출 가능 객체를 후킹할 수 있습니다:

```python
def handle(text: str) -> None:
    my_logger.info(text)

agent.set_output_handler(handle, replace_default=True)
```

여러 싱크(TTS, Discord, 파일)를 원한다면 YAML에 `named_outputs`를 설정하면 에이전트가 자동으로 라우팅합니다.

## 이벤트 수준 제어

```python
from kohakuterrarium.core.events import TriggerEvent, create_user_input_event

await agent.inject_event(create_user_input_event("Hi", source="slack"))
await agent.inject_event(TriggerEvent(
    type="context_update",
    content="User just navigated to page /settings.",
    context={"source": "frontend"},
))
```

`type`은 컨트롤러가 처리하도록 와이어링된 임의의 문자열이 될 수 있습니다 — `user_input`, `idle`, `timer`, `channel_message`, `context_update`, `monitor`, 또는 직접 정의한 것. [reference/python](../reference/python.md)을 참고하세요.

## 멀티테넌트 서버

HTTP API는 공유 `Terrarium` 엔진 위에서 `Studio`를 관리 파사드로 사용합니다. API 라우트는 이러한 정책을 중복으로 구현하는 대신 Studio 네임스페이스를 통해 세션을 시작하고, 크리처와 채팅하고, 설정을 조회하고, 저장된 세션을 재개합니다. 직접 서버를 만든다면 동일한 형태를 따르세요:

```python
from kohakuterrarium import Studio

studio = Studio()
session = await studio.sessions.start_creature(
    "@kt-biome/creatures/swe",
    pwd="/srv/workspaces/project-a",
)
cid = session.creatures[0]["creature_id"]

stream = await studio.sessions.chat.chat(session.session_id, cid, "Hi")
async for chunk in stream:
    print(chunk, end="")

print(studio.engine.status(cid))
await studio.sessions.stop(session.session_id)
```

FastAPI 핸들러 자체에서는 의존성 헬퍼가 프로세스별 `Studio` / `Terrarium` 객체를 제공합니다. 라우트 핸들러는 카탈로그, 아이덴티티, 활성 세션, 영속성, attach, 에디터 정책을 Studio 네임스페이스에 위임해야 합니다.

## 깔끔하게 중지하기

항상 `start()`를 `stop()`과 짝지으세요:

```python
agent = Agent.from_path("...")
try:
    await agent.start()
    await agent.inject_input("...")
finally:
    await agent.stop()
```

또는 적절한 경우 `Terrarium`, `Studio`, `compose.agent()`를 비동기 컨텍스트 매니저로 사용하세요.

인터럽트는 어느 asyncio 태스크에서든 안전합니다:

```python
agent.interrupt()           # 논블로킹
```

컨트롤러는 LLM 스트리밍 단계 사이에서 인터럽트 플래그를 확인합니다.

## 커스텀 세션 / 환경

```python
from kohakuterrarium.core.session import Session
from kohakuterrarium.core.environment import Environment

env = Environment(env_id="my-app")
session = env.get_session("my-agent")
session.extra["db"] = my_db_connection

agent = Agent.from_path("...", session=session, environment=env)
```

`session.extra`에 넣는 것은 무엇이든 `ToolContext.session`을 통해 도구에서 접근할 수 있습니다.

## 세션 영속성 연결

```python
from kohakuterrarium.session.store import SessionStore

store = SessionStore("/tmp/my-session.kohakutr")
store.init_meta(
    session_id="s1",
    config_type="agent",
    config_path="path/to/creature",
    pwd="/tmp",
    agents=["my-agent"],
)
agent.attach_session_store(store)
```

단순한 경우에는 `Terrarium(session_dir=...)`가 이를 자동으로 처리합니다. 엔진에 `session_dir=`를 전달하면 `attach_session` 시 그래프별 스토어를 연결합니다.

에이전트가 바이너리 산출물(예: 프로바이더 네이티브 이미지)을 생성한다면, 실행 전에 세션 스토어를 연결하여 해당 산출물이 세션 파일 옆 `<session>.artifacts/` 아래에 영속화될 수 있도록 하세요.

## 테스트

```python
from kohakuterrarium.testing.agent import TestAgentBuilder

env = (
    TestAgentBuilder()
    .with_llm_script([
        "Let me check. [/bash]@@command=ls\n[bash/]",
        "Done.",
    ])
    .with_builtin_tools(["bash"])
    .with_system_prompt("You are helpful.")
    .build()
)

await env.inject("List files.")
assert "Done" in env.output.all_text
assert env.llm.call_count == 2
```

`ScriptedLLM`은 결정론적이고, `OutputRecorder`는 어서션을 위해 청크/쓰기/활동을 캡처합니다.

## 문제 해결

- **`await agent.run()`이 반환되지 않음.** `run()`은 전체 이벤트 루프입니다. 입력 모듈이 닫히거나(예: CLI가 EOF를 받음) 종료 조건이 발동될 때 종료됩니다. 단발성 상호작용에는 대신 `inject_input` + `stop`을 사용하세요.
- **출력 핸들러가 호출되지 않음.** stdout도 함께 원하지 않는다면 `replace_default=True`인지 확인하세요. 입력을 주입하기 전에 에이전트가 시작되었는지 확인하세요.
- **핫플러그된 크리처가 메시지를 전혀 받지 못함.** `engine.connect(sender, receiver, channel=...)`를 사용하세요. 엔진이 채널 등록과 트리거 주입을 처리합니다. `add_creature`만으로 크리처를 추가하면 인바운드 채널이 없는 싱글톤 그래프가 주어집니다.
- **`Creature.chat`이 멈춘 것처럼 보임.** 다른 호출자가 같은 크리처를 사용 중일 수 있습니다. 크리처별로 접근을 직렬화하거나, 독립적인 호출자마다 별도의 세션/크리처를 시작하세요.

## 함께 보기

- [컴포지션](composition.md) — Python 측 멀티 에이전트 파이프라인.
- [커스텀 모듈](custom-modules.md) — 와이어링할 도구/입력/출력을 작성하기.
- [레퍼런스 / Python API](../reference/python.md) — 빠짐없는 시그니처.
- [examples/code/](../../examples/code/) — 각 패턴을 위한 실행 가능한 스크립트.
