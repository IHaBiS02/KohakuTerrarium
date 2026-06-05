---
title: 내부 구조
summary: 이벤트 큐, 컨트롤러 루프, 실행기, 서브에이전트 관리자, 플러그인 래핑이 런타임 안에서 어떻게 맞물리는지 설명합니다.
tags:
  - dev
  - internals
---

# 프레임워크 내부 구조

런타임을 구현 관점에서 조망한 문서입니다. creature 런타임, Terrarium 엔진,
Studio/API 관리 계층으로 나누어 설명합니다. 독자는 이 문서와 함께
`src/kohakuterrarium/`을 열어 두었다고 가정합니다. `../concepts/` 아래의
개념 문서는 *왜*를 설명하고, 이 문서는 *어디에* 있는지를 설명합니다.

아래에는 열여섯 가지 흐름이 문서화되어 있습니다. 그룹은 다음과 같습니다.

1. **에이전트 런타임** — 수명 주기, 컨트롤러 루프, 도구 파이프라인,
   서브에이전트, 트리거, 프롬프트 집계, 플러그인.
2. **영속성 및 메모리** — 세션 영속성, 압축.
3. **Terrarium, Studio 및 어댑터** — 그래프 런타임, 채널, environment
   대 session, Studio 관리 파사드, API/CLI 어댑터, compose algebra,
   패키지 시스템, MCP.

마지막의 [범분야 불변 조건](#범분야-불변-조건) 섹션에는 시스템 전반에
적용되는 규칙을 모았습니다.

---

## 1. 에이전트 런타임

### 1.1 에이전트 수명 주기(독립 실행 creature)

CLI 진입점은 `cli/run.py:run_agent_cli()`입니다. 이 함수는 설정 경로를
검증하고, I/O 모드(`cli` / `plain` / TUI)를 고르며, 필요하면
`SessionStore`를 만든 다음 `Agent.from_path(config_path, …)`를 호출하고
`_run_agent_rich_cli()` 또는 `agent.run()`으로 디스패치합니다.

`Agent.__init__`(`src/kohakuterrarium/core/agent.py:146`)는 정해진 순서로
부트스트랩을 실행합니다. 순서는 `_init_llm`, `_init_registry`,
`_init_executor`, `_init_subagents`, `_init_output`, `_init_controller`,
`_init_input`, `_init_user_commands`, `_init_triggers`입니다. 믹스인 구성은
`AgentInitMixin`(`bootstrap/agent_init.py`) + `AgentHandlersMixin`
(`core/agent_handlers.py`) + `AgentToolsMixin`(`core/agent_tools.py`)입니다.

레지스트리 초기화는 이제 세 단계로 명확히 나뉩니다. creature가 선언한
도구를 연결하고, 활성 provider가 지원하지 않는 provider-native 도구를
제거한 뒤, creature가 제외하도록 선택하지 않았다면 해당 provider가
광고하는 provider-native 도구를 자동으로 주입합니다.

`await agent.start()`(`core/agent.py:186`)는 입력 및 출력 모듈을 시작하고,
TUI 콜백이 있으면 연결하며, 트리거 관리자를 시작하고, 완료 콜백을
연결합니다. 이어 MCP를 초기화하고(서버에 연결하고 도구 설명을 프롬프트에
주입), `CompactManager`를 초기화하며, 플러그인을 로드하고, 세션 정보를
게시한 다음 종료 검사기를 시작합니다.

`await agent.run()`(`core/agent.py:684`)는 재개 중이면 세션 이벤트를
재생하고, 트리거를 복원하며, startup 트리거를 발생시킨 다음 다음 루프를
반복합니다. `event = await input.get_input()` →
`_process_event(event)`. `stop()`은 모든 것을 반대 순서로 해제합니다.
에이전트는 `llm`, `registry`, `executor`, `session`, `environment`,
`subagent_manager`, `output_router`, `controller`, `input`,
`trigger_manager`, `compact_manager`, `plugins`를 소유합니다.

개념적 그림은 [concepts/foundations/composing-an-agent.md](../concepts/foundations/composing-an-agent.md)를
참고하십시오.

### 1.2 컨트롤러 루프와 이벤트 모델

모든 것은 `TriggerEvent`(`core/events.py`)를 통해 흐릅니다. 필드는
`type, content, context, timestamp, job_id?, prompt_override?, stackable`입니다.
타입에는 `user_input`, `idle`, `timer`, `context_update`, `tool_complete`,
`subagent_output`, `channel_message`, `monitor`, `error`, `startup`,
`shutdown`이 포함됩니다.

이벤트 큐는 `core/controller.py:push_event` /
`_collect_events`(252-299행)에 있습니다. 같은 tick에서 수집된 stackable
이벤트는 한 turn의 사용자 메시지로 병합됩니다. non-stackable 이벤트는
배치를 끊고, 배치를 넘은 나머지는 다음 turn을 위해 `_pending_events`에
저장됩니다.

`agent_handlers.py:_run_controller_loop`의 turn별 흐름은 다음과 같습니다.

1. 이벤트를 수집해 turn context로 만듭니다.
2. 메시지를 만들고 LLM에서 스트리밍합니다.
3. 스트림에 도착하는 대로 도구 / 서브에이전트 / 명령 이벤트를 파싱합니다.
4. 각 이벤트를 `asyncio.create_task`로 디스패치합니다(도구는 스트리밍
   *중에* 시작하며, 이후가 아닙니다).
5. 스트리밍이 끝나면 direct-mode 완료에 대해 `asyncio.gather`를 실행합니다.
6. 결합된 feedback 이벤트를 push하고, 루프를 계속할지 결정합니다.

[concepts/modules/controller.md](../concepts/modules/controller.md)와
[stream-parser impl-note](../concepts/impl-notes/stream-parser.md)를 참고하십시오.

### 1.3 도구 실행 파이프라인

스트림 파서(`parsing/`)는 설정된 `tool_format`에서 도구 블록을 감지하면
이벤트를 내보냅니다. 형식은 bracket(기본값:
`[/bash]@@command=ls\n[bash/]`), XML(`<bash command="ls"></bash>`), 또는
native(LLM provider 자체의 function-calling envelope)입니다. 감지된 각
도구는 `executor.submit_from_event()`를 통해 실행기 task가 됩니다.

실행기(`core/executor.py`)는 `{job_id: asyncio.Task}`를 저장하고, 각 호출에
대해 `working_dir`, `session`, `environment`, 파일 guard, 파일 읽기 상태
맵, job store, 에이전트 이름을 담은 `ToolContext`를 만듭니다.

세 가지 모드가 있습니다.

- **Direct** — 같은 turn 안에서 await됩니다. 결과는 다음 컨트롤러 feedback
  이벤트로 묶입니다.
- **Background** — 도구 결과에 `run_in_background=true`가 있습니다. task는
  계속 실행되고, 완료 시 나중에 `tool_complete` 이벤트를 내보냅니다.
- **Stateful** — 서브에이전트와 비슷한 장기 실행 handle입니다. 결과는
  `jobs`에 저장되고 `wait` 프레임워크 명령으로 조회합니다.

불변 조건(`agent_handlers.py`와 `executor.py`에서 강제):

- 도구는 블록이 파싱되는 즉시 시작합니다. LLM이 말을 멈출 때까지 큐에
  쌓아 두지 않습니다.
- 한 turn 안의 여러 도구는 병렬로 실행됩니다(`asyncio.gather`).
- `is_concurrency_safe = False`로 표시된 도구는 하나의 공유 실행기 lock
  뒤에서 직렬화되며, 안전한 도구는 계속 병렬로 실행됩니다.
- Provider-native 도구는 provider에 광고되지만 도구 runner를 통해
  실행되지는 않습니다.
- LLM 스트리밍은 도구 실행 때문에 절대 막히지 않습니다.

[concepts/modules/tool.md](../concepts/modules/tool.md)와
[impl-notes/stream-parser.md](../concepts/impl-notes/stream-parser.md)를 참고하십시오.

### 1.4 서브에이전트 디스패치

서브에이전트는 `modules/subagent/manager.py:spawn`에서 생성됩니다. 깊이는
`config.max_subagent_depth`로 제한됩니다. 새 `SubAgent`
(`modules/subagent/base.py`)는 부모의 registry, LLM, tool format을
재사용하지만 자체 대화를 유지합니다.

완료되면 부모 컨트롤러로 `subagent_output` 이벤트가 push됩니다.
서브에이전트가 `output_to: external`로 설정되어 있으면, 출력은 부모 대신
이름이 지정된 출력 모듈로 직접 스트리밍됩니다.

대화형 서브에이전트(`modules/subagent/interactive.py` +
`interactive_mgr.py`)는 turn을 넘어 살아 있고, context update를 흡수하며,
`_feed_interactive()`를 통해 새 프롬프트를 받을 수 있습니다. 이들은 최상위
대화와 마찬가지로 세션 store에 영속화됩니다.

공유 반복 예산은 `SubAgentManager._resolve_child_budget`에서 결정됩니다.
`budget_allocation`은 새 child 예산을 만들고, 그 외에는 부모 예산 객체가
있을 때 `budget_inherit`가 이를 재사용합니다.

[concepts/modules/sub-agent.md](../concepts/modules/sub-agent.md)를 참고하십시오.

### 1.5 트리거 시스템

`modules/trigger/base.py`는 `BaseTrigger`를 정의합니다. 이는
`TriggerEvent`를 yield하는 async generator입니다. `to_resume_dict()` /
`from_resume_dict()`가 영속성을 처리합니다.

내장 항목은 `TimerTrigger`, `IdleTrigger`, `ChannelTrigger`,
`HTTPTrigger`, monitor trigger입니다. `TriggerManager`
(`core/trigger_manager.py`)는 트리거와 그 background task의 dict를
유지합니다. 시작 시 트리거마다 task 하나를 실행해 `fire()`를 순회하고
이벤트를 에이전트 큐로 push합니다. `CallableTriggerTool`
(`modules/trigger/callable.py`)은 각 universal trigger class를 래핑해
에이전트가 런타임에 트리거를 hot-plug할 수 있게 합니다.

재개 시 트리거 상태는 세션 store의 `events[agent]:*` 행에서 다시
구성됩니다.

[concepts/modules/trigger.md](../concepts/modules/trigger.md)를 참고하십시오.

### 1.6 프롬프트 집계

`prompt/aggregator.py:aggregate_system_prompt`는 최종 system prompt를 다음
순서로 조립합니다.

1. Base prompt(`system.md`의 에이전트 성격). `render_template_safe`를 통해
   Jinja2로 렌더링하므로 정의되지 않은 변수는 빈 문자열로 완화됩니다.
2. 도구 문서. `skill_mode: dynamic`에서는 이름 + 한 줄 설명만 포함하고,
   `static`에서는 전체 문서를 포함합니다.
3. 살아 있는 도구 instance에서 수집한 도구 guidance 기여분.
4. 절차적 skill index(byte 예산 적용, 활성화된 skill만).
5. 채널 topology hint. creature build 시
   `terrarium/config.py:build_channel_topology_prompt`가 생성합니다.
6. 도구 형식별(bracket / xml / native) 프레임워크 hint. 패키지 수준 및
   creature 수준 override map을 통해 해결됩니다.
7. Named-output model(`discord`, `tts` 등에 쓰는 방법).

각 부분은 빈 줄 두 개로 결합됩니다. `system.md`에는 도구 목록, 도구 호출
구문, 전체 도구 문서가 절대 들어가면 안 됩니다. 이들은 자동으로 집계되거나
`info` 프레임워크 명령을 통해 필요할 때 로드됩니다.

[impl-notes/prompt-aggregation.md](../concepts/impl-notes/prompt-aggregation.md)를 참고하십시오.

### 1.7 플러그인 시스템

두 개의 독립적인 시스템이 있습니다.

**Prompt plugin**(`prompt/plugins.py`)은 집계 시 system prompt에 콘텐츠를
기여합니다. priority 기준으로 정렬됩니다. 내장 항목에는 `ToolList`,
`FrameworkHints`, `EnvInfo`, `ProjectInstructions`가 있습니다.

**Lifecycle plugin**(`bootstrap/plugins.py` + `modules/plugin/`의 manager)은
에이전트 이벤트에 hook을 겁니다. manager는 모든 hook 호출 전에
`should_apply` / `applies_to`를 평가하고, 플러그인이 기여한 컨트롤러 명령과
종료 검사기를 지원하며, `pre_*` hook에서 나온 `PluginBlockError`를 veto로
처리합니다.

post-LLM 경로는 이제 단순 callback이 아니라 rewrite chain입니다. 플러그인은
최종 assistant text를 다시 쓸 수 있고, 그 뒤 런타임은 감사 가능성을 위해
`assistant_message_edited` activity event를 내보냅니다.

패키지는 `kohaku.yaml`에 플러그인을 선언합니다. `config.plugins[]`에 나열된
플러그인은 에이전트가 시작될 때 로드됩니다.

[concepts/modules/plugin.md](../concepts/modules/plugin.md)를 참고하십시오.

---

## 2. 영속성 및 메모리

### 2.1 세션 영속성

세션은 KohakuVault(SQLite)가 뒷받침하는 단일 `.kohakutr` 파일에
저장됩니다. `session/store.py`의 테이블은 `meta`, `state`, `events`
(append-only), `channels`(메시지 history), `subagents`(삭제 전 snapshot),
`jobs`, `conversation`(에이전트별 최신 snapshot), `fts`(full-text index)입니다.
바이너리 artifact는 DB 옆의 `<session>.artifacts/`에 있으며
`session/artifacts.py`가 관리합니다.

쓰기 작업은 다음 시점에 발생합니다.

- 모든 도구 호출, text chunk, trigger fire, token-usage emission(event log),
- 각 turn의 끝(conversation snapshot),
- scratchpad write,
- channel send.

재개(`session/resume.py`)는 `meta`를 로드하고, 에이전트별 conversation
snapshot을 로드하며, scratchpad/state를 복원하고, 트리거를 복원하고, 출력
모듈에 이벤트를 재생하며(scrollback용), 서브에이전트 대화를 다시
연결합니다. 재개할 수 없는 상태(open file, LLM connection, TUI, asyncio
task)는 설정에서 다시 구축됩니다.

`session/memory.py` + `session/embedding.py`는 event log 위에 FTS5와 vector
search를 제공합니다. Embedding provider는 `model2vec`,
`sentence-transformer`, `api`입니다. vector는 hybrid search를 위해 event
block과 함께 저장됩니다.

[impl-notes/session-persistence.md](../concepts/impl-notes/session-persistence.md)를 참고하십시오.

### 2.2 컨텍스트 압축

`core/compact.py:CompactManager`는 매 turn 뒤에 실행됩니다.
`should_compact(prompt_tokens)`는 prompt token이 `max_context`의 80%를
초과했는지 검사합니다(`compact.threshold`와 `compact.max_tokens`로 설정
가능). 트리거되면 `compact_start` activity event를 내보내고, summarizer
LLM(주 LLM 또는 설정된 경우 별도의 `compact_model`)을 실행하는 background
task를 생성한 뒤, turn과 turn 사이에서 summary를 conversation에 원자적으로
splice합니다. live zone, 즉 마지막 `keep_recent_turns` turn은 절대 요약하지
않습니다.

원자적 splice 설계 덕분에 컨트롤러는 mid-turn에 메시지가 사라지는 모습을
절대 보지 않습니다. 전체 근거는
[impl-notes/non-blocking-compaction.md](../concepts/impl-notes/non-blocking-compaction.md)를
참고하십시오.

---

## 3. 멀티 에이전트 및 serving

### 3.1 Terrarium 엔진

`terrarium/engine.py:Terrarium`은 런타임 엔진입니다. 프로세스마다 하나가
있으며 모든 creature를 호스팅합니다. 엔진은 다음을 소유합니다.

- `_topology: TopologyState` — 순수 데이터 그래프 모델
  (`terrarium/topology.py`). 어떤 creature가 어떤 그래프를 공유하는지,
  어떤 채널이 있는지, 누가 listen / send하는지를 추적합니다.
- `_creatures: dict[str, Creature]` — live wrapper
  (`terrarium/creature_host.py`).
- `_environments: dict[str, Environment]` — 그래프마다 하나이며,
  `shared_channels`를 담습니다.
- `_session_stores: dict[str, SessionStore]` — 연결된 그래프마다 하나입니다.
- `_subscribers: list[_Subscriber]` — `EngineEvent` pub-sub입니다.

독립 실행 에이전트는 1-creature 그래프이고, recipe는 채널이 있는 연결
그래프입니다. `Terrarium.with_creature(config)`는 solo shortcut입니다.
`Terrarium.from_recipe(recipe)`는 `terrarium/recipe.py:apply_recipe`를 통해
`TerrariumConfig`를 순회합니다(채널 선언, creature별 direct channel 추가,
root가 선언된 경우 `report_to_root` 추가, listen / send edge 연결, 전체
시작). Creature는 채널과 (선택적으로) system prompt에 구워진 topology hint
외에는 자신이 terrarium 안에 있다는 사실을 절대 알지 못합니다.

**채널 주입.** Creature가 자신이 listen하는 채널이 있는 그래프에 합류하면
`terrarium/channels.py:inject_channel_trigger`가 해당 `trigger_manager`에
`ChannelTrigger`를 추가합니다. 이는 계층 모델에서 허용된 유일한 downward
injection입니다. 그래프 안의 creature는 peer가 있다는 사실을 알기는 해야
하지만, 오직 엔진이 준 handle을 통해서만 압니다. Solo creature에는 주입이
없습니다.

**Hot-plug.** Topology는 런타임에 바뀔 수 있습니다. `Terrarium.connect(a, b,
channel=...)`는 두 그래프를 병합할 수 있습니다(environment union, channel
pool, 연결된 session store는 `terrarium/session_coord.py:apply_merge`를 통해
하나로 병합). `Terrarium.disconnect`는 그래프를 분할할 수 있습니다(parent
session은 `apply_split`을 통해 각 side로 복제). `terrarium/topology.py`의
순수 데이터 topology mutator는 live update를 구동하는
`kind in {"nothing", "merge", "split"}`의 `TopologyDelta`를 반환합니다.

**세션 병합 / 분할.** 세션의 단위는 그래프의 connected component입니다.
그래프 membership에 영향을 주지 않는 topology 변경은 기존 store를
재사용합니다. `terrarium/session_coord.py`는 두 branch를 모두 구현하고
`SESSION_FORKED` / `TOPOLOGY_CHANGED` 이벤트를 내보냅니다.

**이벤트 버스.** `terrarium/events.py:EngineEvent`는 통합 observable
surface입니다. kind는 text chunk, channel message, topology change, session
fork, creature lifecycle, processing start / end, error를 포괄합니다.
`Terrarium.subscribe(filter)`는 `EventFilter`와 일치하는 이벤트의 async
iterator를 반환합니다. 각 subscriber는 자체 큐를 가지며, iterator를
취소하면 등록이 해제됩니다.

기존 `terrarium/runtime.py:TerrariumRuntime`과
`serving/manager.py:KohakuManager`는 호환성과 legacy CLI/embedding 경로를
위해 여전히 디스크에 남아 있습니다. v1.3 HTTP route path는
`api/deps.py:get_engine()`과 Studio route/session 모듈을 사용합니다. 새
`KohakuManager` route dependency는 없습니다.

[concepts/multi-agent/terrarium.md](../concepts/multi-agent/terrarium.md)와
[concepts/multi-agent/privileged-node.md](../concepts/multi-agent/privileged-node.md)를
참고하십시오.

### 3.2 채널

`core/channel.py`는 두 가지 primitive를 정의합니다.

- `SubAgentChannel` — queue 기반이며 메시지마다 consumer가 하나인 FIFO입니다.
  `send` / `receive` / `try_receive`를 지원합니다.
- `AgentChannel` — broadcast입니다. 각 subscriber는
  `ChannelSubscription`을 통해 자체 큐를 보유합니다. 늦게 subscribe한 쪽은
  과거 메시지를 받지 못합니다.

채널은 `environment.shared_channels` 아래의 `ChannelRegistry`(terrarium-wide)
또는 `session.channels`(creature별 private)에 있습니다. 자동 생성 채널은
creature별 queue와 `report_to_root`입니다. `ChannelTrigger`는 채널을
에이전트의 이벤트 스트림에 바인딩해 들어오는 메시지를 `channel_message`
이벤트로 바꿉니다.

[concepts/modules/channel.md](../concepts/modules/channel.md)를 참고하십시오.

### 3.3 Environment vs Session

- `Environment`(`core/environment.py`)는 terrarium-wide 상태를 보유합니다.
  `shared_channels`, 선택적 공유 context dict, session bookkeeping을 담습니다.
- `Session`(`core/session.py`)은 creature별 상태를 보유합니다. private channel
  registry(또는 environment의 registry에 대한 alias), `scratchpad`, `tui` ref,
  `extra` dict를 담습니다.

에이전트 instance마다 session이 하나 있습니다. Terrarium에서는 environment가
모든 creature 사이에서 공유되고 session은 private입니다. Creature는 서로의
session에 절대 접근하지 않습니다. 공유 상태는 엄격히
`environment.shared_channels`를 통해서만 이동합니다.

[concepts/modules/session-and-environment.md](../concepts/modules/session-and-environment.md)를 참고하십시오.

### 3.4 Studio와 어댑터 계층

`studio/`는 Terrarium 엔진 위의 관리 파사드입니다. catalog,
identity/settings, active session, saved-session persistence, attach policy,
editor workflow를 소유합니다. `api/` route와 CLI 명령은 이러한 policy를
중복 구현하지 말고 Studio namespace에 위임해야 합니다.

`api/deps.py:get_engine()`은 runtime graph access가 필요한 route handler에
프로세스별 `Terrarium` singleton을 노출합니다. Session chat/control route는
Studio session module과 engine-backed `Creature.chat()` semantics를 사용합니다.

`serving/`은 `web.py` launch helper와 `AgentSession` / `KohakuManager` 같은
compatibility wrapper를 위해 남아 있습니다. 새 route handler는 이 wrapper
위에 구축하면 안 됩니다.

### 3.5 Compose algebra 내부 구조

`compose/core.py`는 `BaseRunnable.run(input)`과 `__call__(input)`을
정의합니다. Operator overload는 composition을 다음으로 감쌉니다.

- `__rshift__`(`>>`) → `Sequence`; dict 값을 내는 `>>`는 `Router`가 됩니다.
- `__and__`(`&`) → `Product`(병렬 실행).
- `__or__`(`|`) → `Fallback`.
- `__mul__`(`*`) → `Retry`.

일반 callable은 자동으로 `Pure`로 감싸집니다. `agent()`는 persistent
`AgentRunnable`을 만듭니다(호출 간 대화를 공유). `factory()`는 호출마다 새
에이전트를 만드는 `AgentFactory`를 만듭니다. `iterate(async_iter)`는 async
source를 순회하며 각 element에 대해 전체 pipeline을 await합니다.
`effects.Effects()`는 pipeline에 붙은 side effect를 기록합니다
(`pipeline.effects.get_all()`).

[concepts/python-native/composition-algebra.md](../concepts/python-native/composition-algebra.md)를
참고하십시오.

### 3.6 패키지 / extension 시스템

설치: `packages.py:install_package(source, editable=False)`. 세 가지 모드가
있습니다. git clone, local copy, editable용 `.link` pointer입니다. Landing
dir은 `~/.kohakuterrarium/packages/<name>/`입니다.

해결: `resolve_package_path("@<pkg>/<sub>")`는 `.link` pointer를 따르거나
디렉터리를 순회합니다. Config loader(예:
`base_config: "@pkg/creatures/…"`)와 CLI 명령이 이를 사용합니다.

`kohaku.yaml` manifest는 패키지의 `creatures`, `terrariums`, `tools`,
`plugins`, `io`, `triggers`, `skills`, `commands`, `user_commands`,
`prompts` / `templates`, `framework_hints`, `llm_presets`,
`python_dependencies`를 선언합니다.

용어:

- **Extension** — 패키지가 기여한 Python module(tool / plugin / LLM preset).
- **Plugin** — lifecycle-hook 구현체.
- **Package** — 위 항목과 config를 포함할 수 있는 설치 단위.

### 3.7 MCP 통합

`mcp/client.py:MCPClientManager.connect(cfg)`는 stdio 또는 HTTP MCP session을
열고, `session.initialize()`를 호출하며, `list_tools`로 도구를 발견하고
결과를 `self._servers[name]`에 캐시합니다. `disconnect(name)`은 정리합니다.

에이전트 시작 시 MCP가 연결된 뒤, 에이전트는
`_inject_mcp_tools_into_prompt()`를 호출합니다. 이 함수는 각 server, tool,
param set을 나열한 "Available MCP Tools" markdown block을 만듭니다.
에이전트는 내장 `mcp_call(server, tool, args)` meta-tool과 `mcp_list` /
`mcp_connect` / `mcp_disconnect`를 통해 MCP 도구를 호출합니다.

Transport는 `stdio`(stdin/stdout을 사용하는 subprocess)와
`streamable_http plus legacy http/sse`입니다.

---

## 범분야 불변 조건

위 흐름 전체에 적용되는 조건입니다. 하나라도 위반하면 문제가 발생합니다.

- **에이전트당 단일 `_processing_lock`.** 한 번에 하나의 LLM turn만 실행됩니다.
  `agent_handlers.py`에서 강제됩니다.
- **병렬 도구 디스패치.** 한 turn에서 감지된 모든 도구는 함께 시작합니다.
  순차 디스패치는 버그입니다.
- **Unsafe-tool 직렬화.** concurrency-safe가 아니라고 표시된 도구는 하나의
  직렬 lock을 공유해야 합니다. 그렇지 않으면 mutating operation끼리
  경합합니다.
- **Provider-native 도구 우회.** Provider-native 도구는 executor 실행에 절대
  도달하면 안 됩니다.
- **Non-blocking 압축.** Conversation swap은 원자적이며 turn 사이에서만
  발생합니다. 컨트롤러는 mid-LLM-call에 메시지가 사라지는 모습을 절대 보지
  않습니다.
- **이벤트 stackability.** 동일한 stackable 이벤트가 burst로 들어오면 하나의
  사용자 메시지로 합쳐집니다. Non-stackable 이벤트는 항상 batch를 끊습니다.
- **Backpressure.** 큐가 가득 차면 `controller.push_event`가 await합니다.
  폭주하는 트리거는 이벤트를 버리는 대신 throttle됩니다.
- **Terrarium 세션 격리.** Creature는 서로의 session에 절대 접근하지
  않습니다. 공유 상태는 반드시 `environment.shared_channels`를 통해서만
  이동합니다.

어떤 흐름이든 변경했다면 이 조건들을 다시 확인하십시오.
