---
title: 테스트
summary: 테스트 배치, ScriptedLLM 및 TestAgentBuilder helper, 결정론적인 에이전트 테스트 작성 방법을 설명합니다.
tags:
  - dev
  - testing
---

# 테스트

테스트 suite는 `tests/` 아래에 있으며 **세 계층**(`tests/unit/`,
`tests/integration/`, `tests/e2e/`)으로 나뉩니다. 각 계층은 단순히 크기만
다른 것이 아니라 *서로 다른 형태의 테스트*입니다. 아래
[3계층 원칙](#3계층-원칙)을 참고하십시오. `src/kohakuterrarium/testing/`
아래의 재사용 가능한 harness와 `tests/e2e/_lab_harness.py`는 fake LLM, 실제
lab worker, journey scaffolding을 다룹니다.

## 3계층 원칙

계층 구분은 [CLAUDE.md](../../../CLAUDE.md)의 테스트 convention으로
강제됩니다. 전체 사양은 `tests/README.md`를 읽으십시오. 요약은 다음과
같습니다.

### `tests/unit/` — 소스 파일 하나 → 테스트 하나(또는 test-class 하나)

개별 class / method를 실제 dependency에 대해 테스트합니다(진짜 I/O에만
결정론적 stub 사용). **Shape check**(`isinstance`, `key in dict`,
`is not None`)는 **여기에서만** 정당합니다. 목표는 core-lib 파일별 95-100%
line coverage입니다. 95% 미만인 파일은 테스트 안의 서면 사유 또는 tracking
issue가 필요합니다.

### `tests/integration/` — core-lib 폴더 하나 → test-class 하나

각 test method는 **완전한 feature workflow를 단일 함수 안에서 end-to-end로**
실행합니다(init → drive → read back → resume → verify). 실제 consumer가 해당
폴더를 구동하는 방식을 반영합니다. Workflow를 별도의 "init" / "read" /
"resume" 테스트로 쪼개는 것은 unit-tier 사고방식이며, step 간 버그를 잡을
수 없습니다. 어떤 폴더의 integration test는 그 폴더의 가장 포괄적인 사용
예시입니다.

### `tests/e2e/` — 전체 프로젝트 → 소수의 큰 journey test

각 테스트는 전체 사용자 session을 시뮬레이션하는 단일 함수입니다
(chat → switch model → toggle plugin → interrupt → resume → branch …).
약 10개의 journey가 `{programmatic, HTTP+WS} × {creature, terrarium,
studio}`와 multi-node를 포괄합니다. e2e가 답하는 질문은 하나입니다.
*시스템이 end to end로 실행 가능한가?*

### 계층 규칙

- **Shape assert가 아니라 behavior assert.** 모든 mutation test는 반환
  shape만 보지 않고 side effect를 관찰합니다.
- **Mock이 아니라 실제 collaborator.** 유일한 seam은 LLM입니다.
  `kohakuterrarium.testing.llm.ScriptedLLM`을 사용하고,
  `bootstrap.llm.create_llm_provider`와
  `bootstrap.agent_init.create_llm_provider` **둘 다** monkeypatch합니다.
  나머지는 모두 실제입니다(real session store, real engine, real lab client).
- **Integration / e2e coverage를 올리려면 기존 workflow 함수를 키우십시오.
  새 test function을 더 만들지 마십시오.** 새 기여자가 가장 자주 받는 review
  comment입니다. 새 scenario는 새 top-level test가 아니라
  [`_BugLog`](../../../tests/e2e/test_multinode_journey.py)
  fail-accumulator pattern을 통해 기존 journey 안에 들어갑니다.
- **세 계층 모두 CI에서 실행됩니다.** 전체 OS × Python matrix 위에서
  실행됩니다.

### 예외 항목

일부 파일은 파일별 95% coverage 목표에서 의도적으로 제외됩니다. 예를 들어
third-party provider(`llm/codex_provider.py`), platform PTY(`api/ws/pty.py`),
end-user CLI/UI(`builtins/cli_rich/*`, `builtins/tui/*`), pywebview boot path가
있습니다. 전체 목록은 `tests/README.md`에 있습니다.

## 감사 루프(여러 단계의 구현 작업에는 필수)

한 파일을 넘는 작업에서는 "tests pass"에서 멈추지 마십시오. 수렴할 때까지
다음 루프를 실행합니다.

1. 해당 slice를 **구현**합니다.
2. 추가한 behavior를 고정하는 **새 테스트를 작성**합니다. Negative case
   (실수로 만들 수 있는 버그)가 positive case보다 더 중요합니다.
3. 영향을 받는 계층의 **전체 test suite를 실행**합니다(unit/integration/e2e +
   frontend vitest). Lint도 실행합니다(`black`, `ruff`, `prettier`).
4. 비판적인 시선으로 diff를 **감사**합니다. 세 범주를 봅니다.
   - **명확한 버그:** typo, 잘못된 field name, off-by-one, async call의
     누락된 `await`, dead branch.
   - **무결성 버그:** 깨뜨린 invariant. 동기화되어야 할 state가 이제
     어긋나거나, 두 writer가 하나의 dict를 경합하거나, cache가 캐시 대상보다
     오래 살아남는 경우입니다.
   - **동작 버그:** 코드는 적힌 대로 동작하지만 spec 기준으로는 틀린 일을
     하는 경우입니다. 잘못된 default, 조용히 삼켜진 error, 잘못된 branch를
     gating하는 condition 등이 있습니다.
5. **테스트가 잡지 못한 버그를 발견했다면:** 먼저 그 테스트가 해당 버그를
   잡을 수 있도록 보강하고, 수정 전 코드에서 보강한 테스트가 실패함을
   확인한 다음 버그를 고칩니다. 실제 버그를 놓치는 테스트는 test suite가
   버그라는 증거입니다. 테스트를 먼저 patch하면 같은 blind spot이 다음에
   반복되는 것을 막을 수 있습니다.
6. 3단계로 **반복**합니다. 감사에서 아무것도 나오지 않고 모든 테스트가 green일
   때만 멈춥니다.

이 루프가 "코드를 작성했고 테스트가 통과했다"와 "동작하는 코드를 전달했다"의
차이를 만듭니다. 이 루프를 선택적 마무리가 아니라 definition-of-done의 일부로
취급하십시오.

## 테스트 실행

```bash
pytest                                    # 전체 suite
pytest tests/unit                         # unit만 실행
pytest tests/integration                  # integration만 실행
pytest -k channel                         # 이름에 "channel"이 들어간 항목
pytest tests/unit/test_phase3_4.py::test_executor_parallel
pytest -x                                 # 첫 failure에서 중단
pytest --no-header -q                     # 더 조용한 출력
```

테스트는 full asyncio로 실행해야 합니다. Async test function에는
`pytest-asyncio`(`@pytest.mark.asyncio`)를 사용하십시오. 테스트 안에서
`asyncio.run()`을 피하십시오. loop는 plugin이 소유하게 두십시오.

## 테스트 harness

`src/kohakuterrarium/testing/`은 네 가지 primitive를 export합니다. 패키지
root에서 import하십시오.

```python
from kohakuterrarium.testing import (
    ScriptedLLM, ScriptEntry,
    OutputRecorder,
    EventRecorder, RecordedEvent,
    TestAgentBuilder,
)
```

### ScriptedLLM — 결정론적 LLM mock

`testing/llm.py`. 실제 API 없이 `LLMProvider` protocol을 구현합니다. 응답
목록을 넣으면 순서대로 내어 줍니다.

```python
# 가장 단순한 형태: 문자열만 사용
llm = ScriptedLLM(["Hello.", "I'll use a tool.", "Done."])

# 고급 형태: match 기반 선택과 streaming 제어가 있는 ScriptEntry.
# Tool-call syntax는 parser의 tool_format과 일치해야 합니다. 기본값은
# bracket: [/name]@@arg=value\nbody[name/]
llm = ScriptedLLM([
    ScriptEntry("I'll search.", match="find"),   # 마지막 user msg가 "find"를 포함할 때만 실행
    ScriptEntry("Sorry, can't.", match="help"),
    ScriptEntry("[/bash]@@command=echo hi\n[bash/]", chunk_size=5),
])
```

`ScriptEntry`(`testing/llm.py:12`) 필드:

- `response: str` — 전체 text이며 framework-format tool call을 포함할 수
  있습니다.
- `match: str | None` — 설정하면 마지막 user message가 해당 substring을
  포함할 때만 이 entry가 선택됩니다. 아니면 건너뜁니다.
- `delay_per_chunk: float` — chunk yield 사이의 초 단위 지연입니다.
- `chunk_size: int` — yield당 문자 수입니다(기본값 10).

실행 뒤에는 다음을 확인할 수 있습니다.

- `llm.call_count`
- `llm.call_log` — call마다 보였던 message list의 목록
- `llm.last_user_message` — 편의 extractor

단일 non-streaming response가 필요하면 `await llm.chat_complete(messages)`를
호출하십시오(`ChatResponse` 반환).

### TestAgentBuilder — 가벼운 에이전트 wiring

`testing/agent.py`. YAML config를 로드하거나 전체 `Agent.start()` bootstrap을
실행하지 않고 `Controller` + `Executor` + `OutputRouter` trio를 만듭니다.
컨트롤러 루프와 도구 디스패치를 격리해 unit test할 때 유용합니다.

```python
from kohakuterrarium.testing import TestAgentBuilder

env = (
    TestAgentBuilder()
    .with_llm_script(["[/bash]@@command=echo hi\n[bash/]", "Done."])
    .with_builtin_tools(["bash", "read"])
    .with_system_prompt("You are a test agent.")
    .with_session("test_session")
    .build()
)

await env.inject("please echo")

assert env.llm.call_count >= 1
env.output.assert_text_contains("Done")
```

`env`는 `llm`, `output`, `controller`, `executor`, `registry`, `router`,
`session`을 노출하는 `TestAgentEnv`입니다. `env.inject(text)`는 한 turn을
실행합니다. user-input event를 push하고, scripted LLM에서 stream하며,
tool/command event를 parse하고, executor를 통해 tool을 dispatch하며, 그 외
모든 것을 `OutputRouter`로 route합니다. raw event에는
`env.inject_event(TriggerEvent(...))`를 사용하십시오.

Builder method(`testing/agent.py:19` 참고):

- `with_llm_script(list)` / `with_llm(ScriptedLLM)`
- `with_output(OutputRecorder)`
- `with_system_prompt(str)`
- `with_session(key)`
- `with_builtin_tools(list[str])` — `get_builtin_tool`로 해결합니다.
- `with_tool(instance)` — custom tool을 등록합니다.
- `with_named_output(name, output)`
- `with_ephemeral(bool)`

### OutputRecorder — assertion용 capture

`testing/output.py`. 모든 write, stream chunk, activity notification을 기록하는
`BaseOutputModule` subclass입니다.

```python
recorder = OutputRecorder()
await recorder.write("final text")
await recorder.write_stream("chunk1")
await recorder.write_stream("chunk2")
recorder.on_activity("tool_start", "[bash] job_123")

assert recorder.all_text == "chunk1chunk2final text"
assert recorder.stream_text == "chunk1chunk2"
assert recorder.writes == ["final text"]
recorder.assert_text_contains("chunk1")
recorder.assert_activity_count("tool_start", 1)
```

별도로 capture되는 state는 `writes`, `streams`, `activities`,
`processing_starts`, `processing_ends`입니다. `reset()`은 turn 사이의 write와
stream을 지웁니다(`OutputRouter`가 이를 호출). `clear_all()`은 activity와
lifecycle count도 지웁니다.

Assertion helper는 `assert_no_text`, `assert_text_contains`,
`assert_activity_count`입니다.

### EventRecorder — timing과 ordering

`testing/events.py`. Monotonic timestamp와 source label이 있는 event를
추적합니다.

```python
er = EventRecorder()
er.record("tool_complete", "bash ok", source="tool")
er.record("channel_message", "hello", source="channel")

assert er.count == 2
er.assert_order("tool_complete", "channel_message")
er.assert_before("tool_complete", "channel_message")
```

관심사가 text content가 아니라 무언가가 *언제* 발생했는지일 때 유용합니다.

## 규칙

- **Provider-level mock이 아니라 `ScriptedLLM`을 사용하십시오.** `httpx`나
  OpenAI SDK를 monkey-patch하지 마십시오. Scripted LLM은 컨트롤러가 상호작용하는
  경계인 `LLMProvider` protocol boundary에 위치합니다.
- **영속성을 테스트하는 경우가 아니라면 테스트에 session store를 쓰지
  마십시오.** Harness는 기본적으로 `SessionStore`를 건너뜁니다. `kt run`을
  호출하는 CLI integration test에는 `--no-session`(또는 동등한 옵션)을
  전달하십시오.
- **정리하십시오.** Pytest fixture는 테스트마다 에이전트를 하나 만들고
  해제해야 합니다. `TestAgentBuilder.build()`는 module-level registry에 쓰는
  `set_session`을 호출합니다. 테스트가 session key를 leak한다면 서로 다른
  `with_session(...)` key를 사용하거나 `yield`-style fixture에서 정리하십시오.
- **실제 network 금지.** HTTP endpoint를 호출하려는 것이 있으면 transport
  layer에서 mock하거나 테스트를 skip하십시오.
- **Async mark.** Async test에는 `@pytest.mark.asyncio`를 붙이고, 암묵적
  marking을 원하면 `pyproject.toml`에 `asyncio_mode = "auto"`를 설정하십시오.

## 테스트를 추가할 위치

`tests/unit/` 아래에서 `src/` layout을 mirror합니다.

| 변경한 항목             | 테스트 추가 위치                    |
|-------------------------|------------------------------------|
| `core/agent.py`         | `tests/unit/test_phase5.py` 또는 새 파일 |
| `core/controller.py`    | `tests/unit/test_phase3_4.py`      |
| `core/executor.py`      | `tests/unit/test_phase3_4.py`      |
| `parsing/`              | `tests/unit/test_phase2.py`        |
| `modules/subagent/`     | `tests/unit/test_phase6.py`        |
| `modules/trigger/`      | `tests/unit/test_phase7.py`        |
| `core/environment.py`   | `tests/unit/test_environment.py`   |
| `session/store.py`      | `tests/unit/test_session_store.py` |
| `session/resume.py`     | `tests/unit/test_session_resume.py`|
| `bootstrap/`            | `tests/unit/test_bootstrap.py`     |
| `terrarium/`            | `tests/unit/test_terrarium_modules.py` |

Component를 가로지르는 flow는 `tests/integration/` 아래에 둡니다.

- channels — `test_channels.py`
- output routing — `test_output_isolation.py`
- full pipeline(controller → executor → output) — `test_pipeline.py`

해당 subsystem에 기존 test file이 없다면 하나를 추가하고 naming convention을
맞추십시오.

전체 user journey는 `tests/e2e/` 아래에 둡니다. Journey마다 큰 함수 하나를
사용합니다. 예:

- `test_multinode_journey.py` — `{programmatic, HTTP+WS} × multi-node`.
  `RealLabWorker`를 통해 두 real lab worker(in-process)를 구동하며 dashboard
  surface 전체를 통과합니다. spawn, chat, cross-node connect, hot-plug, close,
  list saved, resume, cluster resume을 포함합니다.
- `test_prog_studio.py`, `test_prog_terrarium.py` — Studio + Terrarium API를
  직접 exercise하는 programmatic journey.
- `test_api_creature.py` — 단일 creature에 대한 dashboard의 HTTP+WS surface.

## Multi-node 코드 테스트

Multi-node 코드(Lab adapter, `MultiNodeTerrariumService`, session sync,
cluster fold)는 의미 있으려면 worker가 하나 이상 필요합니다. 세 가지 pattern이
있습니다.

### Unit: `_FakeNode` / `_RecordingNode`

Worker-side adapter나 `IdentityCache`를 테스트할 때는 `LabSender` /
`LabRegistrar`를 구현하는 작은 fake를 사용하십시오. 예:
`tests/unit/laboratory/test_worker_session.py`는 `_FakeEngine` +
`_RecordingNode`를 만들고 attacher를 직접 구동합니다. Lab transport는
시작하지 않습니다. 이 테스트들은 밀리초보다 짧게 끝납니다.

### Integration: `InProcTransport`

실제 Lab dispatch logic을 가로지르는 workflow(handshake → APP request →
response)에는 `laboratory/_internal/transport_inproc.py`의 `InProcTransport`를
사용하십시오. 이는 WebSocket transport와 같은 `LabTransport` Protocol을
구현하지만 모든 것을 하나의 event loop 안에 둡니다. 표준 setup helper는
`tests/unit/laboratory/test_client_host.py::_start_host`를 참고하십시오.

### E2E: `RealLabWorker`

Journey 계층은 `tests/e2e/_lab_harness.RealLabWorker`를 사용합니다. 이는 전체
ten-adapter stack(runtime, events, attach, pty, broadcast, output-wire, files,
deploy, session, identity-cache, catalog, identity)을 갖춘 실제
`ClientConnector`를 real WebSocket transport 위의 실제 `HostEngine`에 대해
띄웁니다. "real lab"임에도 테스트의 event loop를 공유하므로 breakpoint가
동작합니다.

완전한 prod-like isolation(별도 프로세스)을 위해 `_lab_harness.py`에는
subprocess-launched variant도 있습니다. Multinode journey에서 Win32 process
boundary와 signal handling을 검증하는 데 사용됩니다.

규칙:

- worker는 `tmp_path` 하위 디렉터리를 가리키는 `--home-dir`로 spawn하여 각
  테스트가 자체 credential store를 갖게 하십시오.
- 첫 번째 red assertion에서 중단하지 않고 한 번의 실행에서 여러 failure를
  보고해야 하는 journey에는 `_BugLog` fail-accumulator pattern
  (`test_multinode_journey.py` 참고)을 사용하십시오.
- Multi-node test는 single-node test 옆에 둡니다. 별도의
  `tests/multinode/` 디렉터리는 없습니다. 설명적인 test function name을
  붙이십시오(`test_full_creature_session_on_subprocess_worker`).

## 빠른 테스트 vs integration

- **빠른 unit test**는 `TestAgentBuilder`를 사용해야 하며(file I/O 없음, real
  LLM 없음), 1초보다 훨씬 짧게 끝나야 합니다. Suite 대부분이 여기에 해당해야
  합니다.
- **Integration test**는 두 개 이상의 subsystem을 함께 exercise합니다. 예를
  들어 실제 executor와 실제 도구를 사용한 컨트롤러 feedback loop가 있습니다.
  Filesystem에 접근하고 실제 session store를 사용할 수 있지만, 그래도 한
  자리 초 안에 끝나야 합니다.
- **Manual / slow test**(real LLM call, 장기 실행 agent)는 기본 suite에
  속하지 않습니다. `@pytest.mark.slow`를 붙이거나 `tests/manual/`에 두십시오.

## Linting과 formatting

Commit하기 전에:

```bash
python -m black src/ tests/
python -m ruff check src/ tests/
python -m isort src/ tests/
```

Ruff config는 `pyproject.toml`에 있습니다. `[dev]` extra는 이 세 가지를 모두
설치합니다. Import ordering은 [CLAUDE.md](../../CLAUDE.md)를 따릅니다. 순서는
built-in, third-party, `kohakuterrarium.*`이며, 각 group 안에서는 alphabetic
정렬, `import`가 `from`보다 먼저, 짧은 dotted path가 긴 path보다 먼저입니다.

## 구현 후 checklist

[CLAUDE.md](../../CLAUDE.md) §Post-impl tasks를 대조하십시오.

1. 함수 안 import가 없습니다(선택 dependency 또는 init-order 문제 때문에
   의도한 lazy loading은 예외).
2. Black + ruff + isort가 clean입니다.
3. 새 behavior에는 테스트가 있습니다.
4. 논리적으로 분리된 commit입니다. 요청받지 않았다면 draft를 push하지
   마십시오.
