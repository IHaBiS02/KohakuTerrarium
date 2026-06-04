---
title: Studio
summary: Studio 클래스를 사용해 카탈로그, 아이덴티티, 활성 세션, 저장된 세션, attach 정책, 에디터 워크플로를 관리합니다.
tags:
  - guides
  - studio
  - python
  - embedding
---

# Studio 가이드

KohakuTerrarium을 Python 서비스, 자동화 스크립트, 커스텀 대시보드에
임베드하는 독자를 위한 문서입니다.

`Studio`는 `Terrarium` 런타임 엔진 위에 있는 관리 파사드입니다.
엔진을 감싸면서, CLI 명령과 HTTP 라우트가 함께 사용하는 공유 작업들을
묶습니다. 카탈로그, 아이덴티티, 세션, 영속성, attach 정책, 에디터가
여기에 해당합니다.

개념 입문: [Studio](../concepts/studio.md), [테라리움](../concepts/multi-agent/terrarium.md). 정확한 메서드 이름은 [Python API](../reference/python.md)를 참고하세요.

## 빠른 시작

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
            "Explain what KohakuTerrarium is in one paragraph.",
        )
        async for chunk in stream:
            print(chunk, end="", flush=True)

asyncio.run(main())
```

스크립트에서는 `async with Studio()`를 사용하세요. 이는 `Terrarium`
엔진을 시작·소유하고, 종료 시 함께 셧다운합니다. 이미 엔진을 가지고
있다면 그것을 전달하세요:

```python
from kohakuterrarium import Studio, Terrarium

engine = Terrarium()
studio = Studio(engine=engine)
```

## 생성 패턴

### 빈 Studio

```python
async with Studio() as studio:
    print(studio.sessions.list())
```

이는 빈 엔진을 만듭니다. `studio.sessions`로 세션을 추가하세요.

### 크리처 하나

```python
studio = await Studio.with_creature("@kt-biome/creatures/general")
try:
    sessions = studio.sessions.list()
    print(sessions[0].session_id)
finally:
    await studio.shutdown()
```

`with_creature()`는 간단한 임베딩에 편리합니다. `Studio`를 반환하며,
생성된 세션은 `studio.sessions.list()`로 얻습니다.

### 테라리움 레시피

```python
studio = await Studio.from_recipe("@kt-biome/terrariums/swe_team")
try:
    session = studio.sessions.list()[0]
    print(session.kind, session.creatures)
finally:
    await studio.shutdown()
```

레시피는 테라리움 설정에 선언된 모든 크리처를 담은 그래프/세션 하나를
만듭니다.

### 저장된 세션 재개

```python
async with await Studio.resume("~/.kohakuterrarium/sessions/alice.kohakutr") as studio:
    print(studio.sessions.list())
```

이미 생성된 Studio에 대해서는 persistence 네임스페이스를 사용하세요:

```python
async with Studio() as studio:
    session = await studio.persistence.resume("alice")
    print(session.session_id)
```

resume 헬퍼는 전체 경로, 또는 기본 세션 디렉터리에서 해석 가능한
저장된 세션 이름을 받습니다.

## 활성 세션

Studio는 살아 있는 `Terrarium` 그래프를 **세션**이라고 부릅니다.
크리처가 하나인 그래프는 크리처 세션이고, 레시피 그래프는 테라리움
세션입니다.

```python
async with Studio() as studio:
    session = await studio.sessions.start_creature(
        "@kt-biome/creatures/general",
        pwd="/tmp/my-project",
        llm_override="openai/gpt-4.1-mini",
    )

    print(session.session_id)
    print(session.kind)        # "creature"
    print(session.creatures)   # 크리처 요약 딕셔너리 목록

    await studio.sessions.stop(session.session_id)
```

멀티 크리처 레시피 시작:

```python
session = await studio.sessions.start_terrarium(
    "@kt-biome/terrariums/swe_team",
    pwd="/tmp/my-project",
)
```

목록 조회 및 검사:

```python
for item in studio.sessions.list():
    print(item.session_id, item.kind, item.name)

handle = studio.sessions.get(session.session_id)
```

세션 안의 크리처 찾기:

```python
creature = studio.sessions.find_creature(session.session_id, "swe")
print(creature.agent.config.name)
```

## 채팅 및 크리처 범위 작업

크리처 작업은 `(session_id, creature_id)`로 범위가 지정됩니다.

```python
sid = session.session_id
cid = session.creatures[0]["creature_id"]

stream = await studio.sessions.chat.chat(sid, cid, "Hello")
async for chunk in stream:
    print(chunk, end="")

history = studio.sessions.chat.history(sid, cid)
branches = studio.sessions.chat.branches(sid, cid)
```

재생성, 편집, 되감기:

```python
await studio.sessions.chat.regenerate(sid, cid)
await studio.sessions.chat.edit_message(sid, cid, msg_idx=4, content="better prompt")
await studio.sessions.chat.rewind(sid, cid, msg_idx=2)
```

작업 및 인터럽트 제어:

```python
await studio.sessions.ctl.interrupt(sid, cid)
jobs = studio.sessions.ctl.list_jobs(sid, cid)
await studio.sessions.ctl.cancel_job(sid, cid, jobs[0]["job_id"])
```

상태 검사:

```python
scratchpad = studio.sessions.state.scratchpad(sid, cid)
studio.sessions.state.patch_scratchpad(sid, cid, {"phase": "review"})
print(studio.sessions.state.env(sid, cid))
print(studio.sessions.state.working_dir(sid, cid))
print(studio.sessions.state.system_prompt(sid, cid)["text"])
```

플러그인, 모델 전환, 슬래시 명령:

```python
plugins = studio.sessions.plugins.list(sid, cid)
await studio.sessions.plugins.toggle(sid, cid, "my_plugin")

studio.sessions.model.switch(sid, cid, "openai/gpt-4.1")
options = studio.sessions.model.native_tool_options(sid, cid)
await studio.sessions.command.execute(sid, cid, "status")
```

## 토폴로지 관리

Studio는 기반 엔진 위로 세션 범위의 토폴로지 헬퍼를 노출합니다.

```python
await studio.sessions.add_channel(session.session_id, "review")
await studio.sessions.connect("coder", "reviewer", channel="review")
await studio.sessions.disconnect("coder", "reviewer", channel="review")
```

연결이 이전에 분리되어 있던 두 그래프를 합치면, Terrarium 엔진이
그들을 병합하고 Studio는 하나의 세션으로 봅니다. 연결 해제가 그래프를
분할하면, 엔진은 부모 세션 기록을 각 자식 스토어로 복사합니다.

더 낮은 수준의 엔진 접근이 필요할 때는 원시 `studio.engine`을
사용하세요:

```python
async for ev in studio.engine.subscribe():
    print(ev.kind, ev.creature_id, ev.payload)
```

## 카탈로그

카탈로그 헬퍼는 CLI와 HTTP가 공유하는 읽기/관리 작업입니다.

```python
packages = studio.catalog.packages.list()
remote = studio.catalog.packages.remote()
scanned = studio.catalog.packages.scan()

pkg_name = studio.catalog.packages.install(
    "https://github.com/Kohaku-Lab/kt-biome.git"
)
studio.catalog.packages.update(pkg_name)
```

내장 요소와 스키마:

```python
tools = studio.catalog.builtins.list("tools")
bash_info = studio.catalog.builtins.info("bash")
schema = studio.catalog.introspect.builtin_schema("tool")
```

워크스페이스 기반 카탈로그 호출은 에디터 계층에서 제공하는 워크스페이스
객체(예: API가 연 로컬 워크스페이스)를 받습니다:

```python
creatures = studio.catalog.creatures.list(workspace)
modules = studio.catalog.modules.list(workspace, "tools")
```

## 아이덴티티

아이덴티티는 LLM 프로필/백엔드, API 키, Codex OAuth, MCP 서버, UI
환경설정을 묶습니다.

```python
for backend in studio.identity.llm.list_backends():
    print(backend["name"], backend["backend_type"])

print("default:", studio.identity.llm.get_default())
studio.identity.llm.set_default("openai/gpt-4.1-mini")

profiles = studio.identity.llm.list_profiles()
models = studio.identity.llm.list_models()
```

API 키:

```python
studio.identity.keys.set("openai", "sk-...")
print(studio.identity.keys.list())
studio.identity.keys.delete("openai")
```

MCP 레지스트리:

```python
studio.identity.mcp.upsert({
    "name": "sqlite",
    "transport": "stdio",
    "command": "mcp-server-sqlite",
    "args": ["/tmp/app.db"],
})
print(studio.identity.mcp.list())
```

## 저장된 세션 영속성

저장된 세션 목록 조회:

```python
for saved in studio.persistence.list():
    print(saved["name"], saved.get("status"))
```

저장된 세션 해석 및 조회:

```python
path = studio.persistence.resolve_path("alice")
index = studio.persistence.history_index(path)
root_history = studio.persistence.history(path, "root")
```

살아 있는 엔진으로 재개:

```python
session = await studio.persistence.resume("alice")
```

저장된 세션의 모든 버전 삭제:

```python
deleted_paths = studio.persistence.delete("alice")
```

뷰어 헬퍼는 웹 세션 뷰어가 사용하는 페이로드를 만듭니다:

```python
from kohakuterrarium.session.store import SessionStore

store = SessionStore(path)
try:
    tree = studio.persistence.viewer.tree(store, "alice")
    summary = studio.persistence.viewer.summary(store)
finally:
    store.close()
```

## attach 정책

크리처나 세션에 대해 어떤 attach 모드가 적절한지 질의합니다:

```python
policies = studio.attach.policies_for_creature(cid)
session_policies = studio.attach.policies_for_session(sid)
```

현재 파사드는 정책 광고(advertisement)를 노출합니다. 구체적인 라이브
스트림은 HTTP/WebSocket 어댑터(`/ws/sessions/...`, `/ws/logs`,
`/ws/files/...`, `/ws/sessions/.../pty`)가 사용합니다. 프로그래밍 방식
스트리밍 헬퍼는 `Terrarium`을 변경하지 않고 `studio.attach` 아래에
추가할 수 있습니다.

## 에디터

에디터 네임스페이스는 워크스페이스 파일과 스캐폴딩을 위한 것입니다.
웹 Studio 에디터 아래에 있는 Python 계층입니다.

```python
from pathlib import Path

creatures_dir = Path("./creatures")
path = studio.editors.creatures.scaffold(creatures_dir, "my-agent")
studio.editors.creatures.write_prompt(
    creatures_dir,
    "my-agent",
    "prompts/system.md",
    "You are a concise assistant.",
)
```

모듈 헬퍼는 커스텀 모듈 에디터 플로를 그대로 반영합니다:

```python
studio.editors.modules.scaffold(workspace, "tools", "my_tool")
studio.editors.modules.save_doc(workspace, "tools", "my_tool", "# My tool")
```

## Studio 대 Terrarium

런타임 메커니즘만 필요하다면 `Terrarium`을 사용하세요:

```python
async with Terrarium() as engine:
    a = await engine.add_creature("@kt-biome/creatures/general")
    b = await engine.add_creature("@kt-biome/creatures/general")
    await engine.connect(a, b, channel="handoff")
```

관리 관심사도 함께 필요하다면 `Studio`를 사용하세요:

```python
async with Studio() as studio:
    print(studio.catalog.packages.list())
    session = await studio.sessions.start_creature("@kt-biome/creatures/general")
    await studio.persistence.resume("older-session")
```

원시 런타임 작업으로 내려가야 할 때는 `Studio.engine`을 사용할 수
있습니다.

## 흔한 함정

- **Studio를 마치 에이전트인 것처럼 사용하기.** Studio에는 LLM이
  없습니다. Studio는 세션을 관리하고, 엔진 안의 크리처가 LLM 컨트롤러를
  실행합니다.
- **세션 범위를 잊어버리기.** 크리처별 작업에는 `session_id`와
  `creature_id`가 모두 필요합니다.
- **스크립트에서 Studio를 영원히 열어 두기.** `async with Studio()`를
  쓰거나 `await studio.shutdown()`을 호출하세요.
- **UI에서 설정/패키지/세션 로직을 다시 구현하기.** Studio, 또는
  Studio에 위임하는 HTTP 라우트를 호출하세요. 그런 정책을 중복하지
  마세요.

## 함께 보기

- [프로그래밍 방식 사용](programmatic-usage.md) — 전체 Python 임베딩 가이드.
- [테라리움](terrariums.md) — 런타임 토폴로지와 레시피.
- [세션](sessions.md) — 저장된 `.kohakutr` 파일과 재개.
- [Python API](../reference/python.md) — 메서드 레퍼런스.
