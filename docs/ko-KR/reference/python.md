---
title: Python API
summary: kohakuterrarium 패키지 표면 — Studio, Terrarium 엔진, Creature, Agent, compose, 테스트 헬퍼입니다.
tags:
  - reference
  - python
  - api
---

# Python API

`kohakuterrarium` Python 패키지의 모든 공개 클래스, 함수, 프로토콜입니다.
항목은 모듈 패키지별로 묶여 있습니다. 시그니처는 최신 타입 힌트를
사용합니다.

아키텍처는 [개념/README](../concepts/README.md)를 읽어 보세요.
작업별 설명은
[가이드/프로그래밍 방식 사용](../guides/programmatic-usage.md)과
[가이드/사용자 정의 모듈](../guides/custom-modules.md)을 참고하세요.

## 가져오기 표면

| 원하는 작업 | 사용 대상 |
|---|---|
| 관리 파사드(카탈로그, ID, 세션, 영속성, attach, 편집기) | `kohakuterrarium.Studio` |
| 런타임 엔진(단일 또는 다중 크리처) | `kohakuterrarium.Terrarium` |
| 실행 중인 크리처 핸들 | `kohakuterrarium.Creature` |
| 엔진 이벤트 | `kohakuterrarium.{EngineEvent, EventKind, EventFilter}` |
| 토폴로지 결과 | `kohakuterrarium.{ConnectionResult, DisconnectionResult}` |
| 에이전트 직접 제어 | `kohakuterrarium.core.agent.Agent` |
| 설정 로드 | `kohakuterrarium.core.config.load_agent_config` / `kohakuterrarium.terrarium.config.load_terrarium_config` |
| 영속성 / 검색 | `kohakuterrarium.session.store.SessionStore`, `kohakuterrarium.session.memory.SessionMemory` |
| 확장 작성 | `kohakuterrarium.modules.{tool,input,output,trigger,subagent}.base` |
| 파이프라인 합성 | `kohakuterrarium.compose` |
| 테스트 | `kohakuterrarium.testing` |

---

## 최상위 패키지 재내보내기

새 공개 표면은 `kohakuterrarium`에서 직접 재내보내집니다.

```python
from kohakuterrarium import (
    Studio,
    Terrarium,
    Creature,
    EngineEvent,
    EventKind,
    EventFilter,
    ConnectionResult,
    DisconnectionResult,
)
```

### `Studio`

모듈: `kohakuterrarium.studio.studio`. studio 계층을 위한 프로그래밍 방식
파사드입니다. `Terrarium` 엔진을 감싸며 카탈로그, ID, 활성 세션,
영속성, 편집기, attach 네임스페이스를 노출합니다.

생성자와 수명 주기:

- `Studio(engine: Terrarium | None = None)` — 기존 엔진 위에 파사드를
  만들거나, 생략하면 빈 엔진을 만듭니다.
- `async with Studio() as studio: ...` — 내부 엔진 컨텍스트에 진입하고
  종료합니다.
- `await studio.shutdown()` — 엔진을 통해 실행 중인 모든 크리처를
  중지합니다.
- `studio.engine: Terrarium` — 원시 런타임 작업으로 내려갑니다.

클래스 메서드 생성자:

- `async Studio.with_creature(config, *, pwd=None, llm_override=None) -> Studio`
- `async Studio.from_recipe(recipe, *, pwd=None) -> Studio`
- `async Studio.resume(store_or_path, *, pwd=None, llm_override=None) -> Studio`

네임스페이스:

- `studio.sessions` — 엔진 기반 활성 세션:
  `start_creature`, `start_terrarium`, `list`, `get`, `stop`,
  `find_creature`, `add_creature`, `remove_creature`, `add_channel`,
  `connect`, `disconnect`, `wire_output`, `unwire_output`,
  `search_memory`.
- `studio.sessions.chat` — `chat`, `regenerate`, `edit_message`,
  `rewind`, `history`, `branches`. `chat(...)`은 await하여 텍스트 청크의
  비동기 이터레이터를 생성합니다.
- `studio.sessions.ctl` — `interrupt`, `list_jobs`, `cancel_job`,
  `promote_job`.
- `studio.sessions.state` — `scratchpad`, `patch_scratchpad`,
  `triggers`, `env`, `system_prompt`, `working_dir`,
  `set_working_dir`.
- `studio.sessions.plugins` — `list`, `toggle`.
- `studio.sessions.model` — `switch`, `native_tool_options`.
- `studio.sessions.command` — `execute`.
- `studio.catalog` — `packages`, `creatures`, `modules`, `builtins`,
  `introspect` 네임스페이스.
- `studio.identity` — `llm`, `keys`, `codex`, `mcp`, `ui_prefs`,
  `settings` 네임스페이스.
- `studio.persistence` — `list`, `resume`, `fork`, `delete`,
  `history_index`, `history`, `resolve_path`, 그리고 `viewer` 페이로드
  빌더(`tree`, `summary`, `turns`, `events`, `diff`, `export`).
- `studio.editors` — `creatures`와 `modules` CRUD/scaffold 헬퍼.
- `studio.attach` — `policies_for_creature`, `policies_for_session`.

작업 중심 예시는 [가이드/studio](../guides/studio.md)를, 계층 모델은
[개념/studio](../concepts/studio.md)를 참고하세요.

### `Terrarium`

모듈: `kohakuterrarium.terrarium.engine`. 런타임 엔진이며 프로세스마다
하나를 둡니다. 실행 중인 모든 크리처를 호스팅하고 그래프 수준 상태를
소유합니다.

클래스 메서드 팩터리:

- `async Terrarium.with_creature(config, *, pwd=None) -> tuple[Terrarium, Creature]`
  — 엔진 + 크리처 하나입니다.
- `async Terrarium.from_recipe(recipe, *, pwd=None) -> Terrarium` —
  레시피가 적용된 엔진입니다. ``recipe``는 `TerrariumConfig` 또는
  YAML 경로입니다.
- `async Terrarium.resume(store, *, pwd=None, llm_override=None) -> Terrarium`
  — 새 엔진을 만들고 저장된 세션을 채택합니다.

생성자:

- `Terrarium(*, pwd=None, session_dir=None)` — bare 엔진입니다.
  채우려면 `add_creature` / `apply_recipe`를 사용하세요.

비동기 컨텍스트 매니저:

- `async with Terrarium() as engine: ...` — `__aexit__`가 `shutdown()`을
  호출합니다.

크리처 CRUD:

- `async add_creature(config, *, graph=None, creature_id=None, llm_override=None, pwd=None, start=True) -> Creature`
- `async remove_creature(creature) -> None`
- `get_creature(creature_id) -> Creature`
- `list_creatures() -> list[Creature]`
- Python식 접근자: `engine[id]`, `id in engine`, `for c in engine`,
  `len(engine)`.

채널 CRUD:

- `async add_channel(graph, name, description="") -> ChannelInfo`
  — 모든 그래프 채널은 broadcast입니다.
- `async connect(sender, receiver, *, channel=None) -> ConnectionResult`
  — 그래프 간 연결은 그래프를 병합합니다(환경 합집합, 세션 저장소
  병합).
- `async disconnect(sender, receiver, *, channel=None) -> DisconnectionResult`
  — 그래프를 분할할 수 있습니다(부모 세션이 각 측에 복사됨).

출력 배선:

- `async wire_output(creature, sink: OutputModule) -> str`
- `async unwire_output(creature, sink_id: str) -> bool`

그래프:

- `get_graph(graph_id) -> GraphTopology`
- `list_graphs() -> list[GraphTopology]`

레시피:

- `async apply_recipe(recipe, *, graph=None, pwd=None, creature_builder=None) -> GraphTopology`

수명 주기:

- `async start(creature) / async stop(creature)`
- `async stop_graph(graph) -> None`
- `async shutdown() -> None` — 멱등입니다.

관측:

- `async subscribe(filter=None) -> AsyncIterator[EngineEvent]`
- `status() -> dict`(집계) / `status(creature) -> dict`

세션:

- `async attach_session(graph, store: SessionStore) -> None`

`Creature`와 그래프 ID는 `CreatureRef` / `GraphRef`가 허용되는 곳이라면
객체 또는 문자열 ID로 전달할 수 있습니다.

### `Creature`

모듈: `kohakuterrarium.terrarium.creature_host`. 실행 중인 크리처
핸들입니다. `add_creature` / `with_creature`가 반환하며 직접 생성하지
않습니다.

속성:

- `creature_id: str`, `name: str`, `graph_id: str`
- `agent: Agent` — 내부 LLM 컨트롤러입니다.
- `listen_channels: list[str]`, `send_channels: list[str]`
- `is_running: bool`

메서드:

- `async start() / async stop()` — 멱등입니다.
- `async inject_input(message, *, source="chat") -> None`
- `async chat(message) -> AsyncIterator[str]` — 입력을 넣고 텍스트 응답을
  스트리밍합니다.
- `get_status() -> dict` — model, max_context, compact_threshold,
  provider, session_id, tools, subagents, pwd, graph_id, listen /
  send 채널입니다.
- `get_log_entries(last_n=20) -> list[LogEntry]`
- `get_log_text(last_n=10) -> str`

### `EngineEvent`, `EventKind`, `EventFilter`

모듈: `kohakuterrarium.terrarium.events`.

엔진이 수행하는 관측 가능한 모든 일은 `EngineEvent`로 표면화됩니다.

**`EventKind`** (`str` 값 enum):

- `TEXT`, `ACTIVITY`, `CHANNEL_MESSAGE`
- `TOPOLOGY_CHANGED`, `SESSION_FORKED`
- `CREATURE_STARTED`, `CREATURE_STOPPED`
- `PROCESSING_START`, `PROCESSING_END`
- `ERROR`

**`EngineEvent`** 데이터클래스:

- `kind: EventKind`
- `creature_id: str | None`
- `graph_id: str | None`
- `channel: str | None`
- `payload: dict`
- `ts: float`

**`EventFilter`** 데이터클래스:

- `kinds: set[EventKind] | None`
- `creature_ids: set[str] | None`
- `graph_ids: set[str] | None`
- `channels: set[str] | None`
- `matches(ev: EngineEvent) -> bool`

필드는 AND로 결합됩니다. `None`은 "any"를 의미합니다. 모든 것을
받으려면 `EventFilter()`를 전달하거나 생략하세요.

### `ConnectionResult`, `DisconnectionResult`

모듈: `kohakuterrarium.terrarium.events`.

**`ConnectionResult`** — `Terrarium.connect`가 반환합니다.

- `channel: str` — 채널 이름입니다(필요하면 생성됨).
- `trigger_id: str` — 수신자에 주입된 `ChannelTrigger` ID입니다.
- `delta_kind: str` — `"nothing"` 또는 `"merge"`입니다.

**`DisconnectionResult`** — `Terrarium.disconnect`가 반환합니다.

- `channels: list[str]` — 배선 해제된 채널입니다.
- `delta_kind: str` — `"nothing"` 또는 `"split"`입니다.

### `GraphTopology`, `ChannelInfo`

모듈: `kohakuterrarium.terrarium.topology`. 순수 데이터 토폴로지
모델이며, 라이브 에이전트 참조는 없습니다.

**`GraphTopology`** — 하나의 연결 구성 요소입니다.

- `graph_id: str`
- `creature_ids: set[str]`
- `channels: dict[str, ChannelInfo]`
- `listen_edges: dict[str, set[str]]`
- `send_edges: dict[str, set[str]]`
- `has_creature(creature_id) -> bool`
- `has_channel(name) -> bool`

**`ChannelInfo`** — `name, description`. 모든 그래프 채널은
broadcast이며 토폴로지 계층에는 종류 선택이 없습니다.

### Compose 상호 운용

`Creature`는 엔진이 호스팅하는 런타임 핸들로서 `chat()`과
`inject_input()`을 노출합니다. 합성 연산자(`>>`, `&`, `|`, `*`)는
`kohakuterrarium.compose` runnables에 있습니다. Python 측 파이프라인이
필요할 때는 `compose.agent(...)` 또는 `compose.factory(...)`를
사용하세요.

---

## `kohakuterrarium.core`

### `Agent`

모듈: `kohakuterrarium.core.agent`.

주 오케스트레이터입니다. LLM, 컨트롤러, 실행기, 트리거, I/O,
플러그인을 함께 배선합니다. `AgentInitMixin`, `AgentHandlersMixin`,
`AgentMessagesMixin`을 상속합니다.

클래스 메서드 팩터리:

```python
Agent.from_path(
    config_path: str,
    *,
    input_module: InputModule | None = None,
    output_module: OutputModule | None = None,
    session: Session | None = None,
    environment: Environment | None = None,
    llm_override: str | None = None,
    pwd: str | None = None,
) -> Agent
```

수명 주기:

- `async start() -> None` — I/O, 출력, 트리거, LLM, 플러그인을 시작합니다.
- `async stop() -> None` — 모든 모듈을 깔끔하게 중지합니다.
- `async run() -> None` — 전체 이벤트 루프입니다. 아직 시작되지 않았으면
  `start()`를 호출합니다.
- `interrupt() -> None` — 비차단 방식이며 어떤 스레드에서도 안전하게
  호출할 수 있습니다.

입력과 이벤트:

- `async inject_input(content: str | list[ContentPart], source: str = "programmatic") -> None`
- `async inject_event(event: TriggerEvent) -> None`

런타임 제어:

- `switch_model(profile_name: str) -> str` — 정식 `provider/name[@variations]` 식별자를 반환합니다.
- `llm_identifier() -> str` — 현재 바인딩된 정식 모델 식별자를 반환합니다.
- `async add_trigger(trigger: BaseTrigger, trigger_id: str | None = None) -> str`
- `async remove_trigger(trigger_id_or_trigger: str | BaseTrigger) -> bool`
- `update_system_prompt(content: str, replace: bool = False) -> None`
- `get_system_prompt() -> str`
- `attach_session_store(store: Any) -> None`
- `set_output_handler(handler: Any, replace_default: bool = False) -> None`
- `get_state() -> dict[str, Any]` — name, running, tools, subagents,
  메시지 수, 대기 중인 작업입니다.

프로퍼티:

- `is_running: bool`
- `tools: list[str]`
- `subagents: list[str]`
- `conversation_history: list[dict]`

속성:

- `config: AgentConfig`
- `llm: LLMProvider`
- `controller: Controller`
- `executor: Executor`
- `registry: Registry`
- `session: Session`
- `environment: Environment | None`
- `input: InputModule`
- `output_router: OutputRouter`
- `trigger_manager: TriggerManager`
- `session_store: Any`
- `compact_manager: Any`
- `plugins: Any`
- `skills: SkillRegistry | None`

참고:

- `environment`는 크리처를 호스팅하는 `Terrarium` 그래프가 제공합니다.
  독립형 `Agent`를 직접 사용할 때는 `None`일 수 있습니다.
- `Agent` 인스턴스는 `stop()` 이후 재사용할 수 없습니다.
  `SessionStore`에서 재개하려면 새 인스턴스를 만드세요.

```python
agent = Agent.from_path("creatures/my_agent", llm_override="claude-opus-4.7")
await agent.start()
await agent.inject_input("Hello")
await agent.stop()
```

### `AgentConfig`

모듈: `kohakuterrarium.core.config_types`. 데이터클래스입니다.

모든 크리처 설정 필드입니다. YAML 형식은
[configuration.md](configuration.md)를 참고하세요.

필드:

- `name: str`
- `version: str = "1.0"`
- `base_config: str | None = None`
- `llm_profile: str = ""`
- `model: str = ""`
- `provider: str = ""`
- `variation_selections: dict[str, str]`
- `variation: str = ""`
- `auth_mode: str = ""`
- `api_key_env: str = ""`
- `base_url: str = ""`
- `temperature: float = 0.7`
- `max_tokens: int | None = None`
- `reasoning_effort: str = "medium"`
- `service_tier: str | None = None`
- `extra_body: dict[str, Any]`
- `system_prompt: str = "You are a helpful assistant."`
- `system_prompt_file: str | None = None`
- `prompt_context_files: dict[str, str]`
- `skill_mode: str = "dynamic"`
- `include_tools_in_prompt: bool = True`
- `include_hints_in_prompt: bool = True`
- `max_messages: int = 0`
- `ephemeral: bool = False`
- `input: InputConfig`
- `triggers: list[TriggerConfig]`
- `tools: list[ToolConfigItem]`
- `subagents: list[SubAgentConfigItem]`
- `output: OutputConfig`
- `compact: dict[str, Any] | None = None`
- `startup_trigger: dict[str, Any] | None = None`
- `termination: dict[str, Any] | None = None`
- `max_subagent_depth: int = 3`
- `tool_format: str | dict = "bracket"`
- `agent_path: Path | None = None`
- `session_key: str | None = None`
- `mcp_servers: list[dict[str, Any]]`
- `plugins: list[dict[str, Any]]`
- `memory: dict[str, Any]`
- `output_wiring: list[Any]`
- `disable_provider_tools: list[str]`
- `max_iterations: int | None = None`
- `sanitize_orphan_tool_calls: bool = True`
- `skills: list[str]`
- `skill_index_budget_bytes: int = 4096`
- `framework_hint_overrides: dict[str, str]`

메서드:

- `get_api_key() -> str | None` — 설정된 env var를 읽습니다.

### `InputConfig`, `OutputConfig`, `OutputConfigItem`, `TriggerConfig`, `ToolConfigItem`, `SubAgentConfigItem`

모듈: `kohakuterrarium.core.config_types`. 데이터클래스입니다.

**`InputConfig`**

- `type: str = "cli"` — 입력 모듈 유형(`cli`, `cli_nonblocking`, `tui`, `none`, `custom`, `package`)입니다.
- `module: str | None = None`
- `class_name: str | None = None` — YAML 키 `class`에서 채워집니다.
- `prompt: str = "> "`
- `options: dict[str, Any]`

**`TriggerConfig`**

- `type: str` — 내장 항목은 `timer`, `context`, `channel`입니다. 사용자 정의/패키지 트리거는 `module` + YAML `class`를 사용합니다.
- `module, class_name: str | None`
- `prompt: str | None = None`
- `options: dict[str, Any]`
- `name: str | None = None`

**`ToolConfigItem`**

- `name: str`
- `type: str = "builtin"` — `builtin`, `trigger`, `custom`, `package`입니다.
- `module, class_name: str | None`
- `doc: str | None = None` — 스킬 문서 경로를 재정의합니다.
- `options: dict[str, Any]`

**`OutputConfigItem`**

- `type: str = "stdout"`
- `module, class_name: str | None`
- `options: dict[str, Any]`

**`OutputConfig`**

`OutputConfigItem`을 상속하며 다음을 추가합니다.

- `controller_direct: bool = True`
- `named_outputs: dict[str, OutputConfigItem]`

**`SubAgentConfigItem`**

- `name: str`
- `type: str = "builtin"`
- `module, class_name, config_name, description: str | None` — `class_name` / `config_name`은 YAML `class` / `config`에서 채워집니다.
- `tools: list[str]`
- `can_modify: bool = False`
- `interactive: bool = False`
- `options: dict[str, Any]`

`subagents:` YAML 항목은 bare 문자열(`"explore"` → builtin
`SubAgentConfigItem(name="explore")`) 또는 dict일 수 있습니다. `type:
custom`이고 `module`/`config`가 없는 dict 항목은 인라인 `SubAgentConfig`
데이터입니다. 추가 필드는 `options`를 통해 전달되고
`SubAgentConfig.from_dict`가 파싱합니다.

### `load_agent_config`

모듈: `kohakuterrarium.core.config`.

```python
load_agent_config(config_path: str) -> AgentConfig
```

YAML/JSON/TOML(`config.yaml` → `.yml` → `.json` → `.toml`)을 해석하고,
`base_config` 상속, env-var 보간, 경로 해석을 적용합니다.

### `Conversation`, `ConversationConfig`, `ConversationMetadata`

모듈: `kohakuterrarium.core.conversation`.

Conversation은 메시지 기록과 OpenAI 형식 직렬화를 관리합니다.

메서드:

- `append(role, content, **kwargs) -> Message`
- `append_message(message: Message) -> None`
- `to_messages() -> list[dict]`
- `get_messages() -> MessageList`
- `get_context_length() -> int`
- `get_image_count() -> int`
- `get_system_message() -> Message | None`
- `get_last_message() -> Message | None`
- `get_last_assistant_message() -> Message | None`
- `truncate_from(index: int) -> list[Message]`
- `find_last_user_index() -> int`
- `clear(keep_system: bool = True) -> None`
- `to_json() -> str`
- `from_json(json_str: str) -> Conversation`

`ConversationConfig`:

- `max_messages: int = 0`
- `keep_system: bool = True`

`ConversationMetadata`:

- `created_at, updated_at: datetime`
- `message_count: int = 0`
- `total_chars: int = 0`

### `TriggerEvent`, `EventType`

모듈: `kohakuterrarium.core.events`.

입력, 트리거, 도구, 하위 에이전트 사이에 전달되는 범용 이벤트입니다.

필드:

- `type: str`
- `content: EventContent = ""` (`str` 또는 `list[ContentPart]`)
- `context: dict[str, Any]`
- `timestamp: datetime`
- `job_id: str | None = None`
- `prompt_override: str | None = None`
- `stackable: bool = True`

메서드:

- `get_text_content() -> str`
- `is_multimodal() -> bool`
- `with_context(**kwargs) -> TriggerEvent` — 변경하지 않고 새 값을 반환합니다.

`EventType` 상수: `USER_INPUT`, `IDLE`, `TIMER`,
`CONTEXT_UPDATE`, `TOOL_COMPLETE`, `SUBAGENT_OUTPUT`,
`CHANNEL_MESSAGE`, `MONITOR`, `ERROR`, `STARTUP`, `SHUTDOWN`.

팩터리:

- `create_user_input_event(content, source="cli", **extra_context) -> TriggerEvent`
- `create_tool_complete_event(job_id, content, exit_code=None, error=None, **extra_context) -> TriggerEvent`
- `create_error_event(error_type, message, job_id=None, **extra_context) -> TriggerEvent`
  (`stackable=False`).

### 채널

모듈: `kohakuterrarium.core.channel`.

**`ChannelMessage`**

- `sender: str`
- `content: str | dict | list[dict]`
- `metadata: dict[str, Any]`
- `timestamp: datetime`
- `message_id: str`
- `reply_to: str | None = None`
- `channel: str | None = None`

**`BaseChannel`** (추상)

- `async send(message: ChannelMessage) -> None`
- `on_send(callback) -> None`
- `remove_on_send(callback) -> None`
- `channel_type: str` — `"queue"` 또는 `"broadcast"`입니다.
- `empty: bool`
- `qsize: int`

**`SubAgentChannel`** (점대점 큐)

- `async receive(timeout: float | None = None) -> ChannelMessage`
- `try_receive() -> ChannelMessage | None`

**`AgentChannel`** (broadcast)

- `subscribe(subscriber_id: str) -> ChannelSubscription`
- `unsubscribe(subscriber_id: str) -> None`
- `subscriber_count: int`

**`ChannelSubscription`**

- `async receive(timeout=None) -> ChannelMessage`
- `try_receive() -> ChannelMessage | None`
- `unsubscribe() -> None`
- `empty, qsize`

**`ChannelRegistry`**

- `get_or_create(name, channel_type="queue", maxsize=0, description="") -> BaseChannel`
- `get(name) -> BaseChannel | None`
- `list_channels() -> list[str]`
- `remove(name) -> bool`
- `get_channel_info() -> list[dict]` — 프롬프트 주입용입니다.

### `Session`, `Scratchpad`, `Environment`

모듈: `kohakuterrarium.core.session`, `core.scratchpad`, `core.environment`.

**`Session`**

크리처별 공유 상태의 데이터클래스입니다.

- `key: str`
- `channels: ChannelRegistry`
- `scratchpad: Scratchpad`
- `tui: Any | None = None`
- `extra: dict[str, Any]`

모듈 수준 함수:

- `get_session(key=None) -> Session`
- `set_session(session, key=None) -> None`
- `remove_session(key=None) -> None`
- `list_sessions() -> list[str]`
- `get_scratchpad() -> Scratchpad`
- `get_channel_registry() -> ChannelRegistry`

**`Scratchpad`**

키-값 문자열 저장소입니다.

- `set(key, value) -> None`
- `get(key) -> str | None`
- `delete(key) -> bool`
- `list_keys() -> list[str]`
- `clear() -> None`
- `to_dict() -> dict[str, str]`
- `to_prompt_section() -> str`
- `__len__`, `__contains__`

**`Environment`**

테라리움의 공유 실행 컨텍스트입니다.

- `env_id: str`
- `shared_channels: ChannelRegistry`
- `get_session(key) -> Session` — 크리처 전용입니다.
- `list_sessions() -> list[str]`
- `register(key, value) -> None`
- `get(key, default=None) -> Any`

### 작업

모듈: `kohakuterrarium.core.job`.

**`JobType`** enum: `TOOL`, `SUBAGENT`, `COMMAND`.

**`JobState`** enum: `PENDING`, `RUNNING`, `DONE`, `ERROR`, `CANCELLED`.

**`JobStatus`**

- `job_id: str`
- `job_type: JobType`
- `type_name: str`
- `state: JobState = PENDING`
- `start_time: datetime`
- `end_time: datetime | None = None`
- `output_lines: int = 0`
- `output_bytes: int = 0`
- `preview: str = ""`
- `error: str | None = None`
- `context: dict[str, Any]`

프로퍼티: `duration`, `is_complete`, `is_running`.

메서드: `to_context_string() -> str`.

**`JobResult`**

- `job_id: str`
- `output: str = ""`
- `exit_code: int | None = None`
- `error: str | None = None`
- `metadata: dict[str, Any]`
- `success: bool` 프로퍼티.
- `get_lines(start=0, count=None) -> list[str]`
- `truncated(max_chars=1000) -> str`

**`JobStore`**

- `register(status) -> None`
- `get_status(job_id) -> JobStatus | None`
- `update_status(job_id, state=None, output_lines=None, ...) -> JobStatus | None`
- `store_result(result) -> None`
- `get_result(job_id) -> JobResult | None`
- `get_running_jobs() -> list[JobStatus]`
- `get_pending_jobs() -> list[JobStatus]`
- `get_completed_jobs() -> list[JobStatus]`
- `get_all_statuses() -> list[JobStatus]`
- `format_context(include_completed=False) -> str`

유틸리티:

- `generate_job_id(prefix="job") -> str`

### 종료

모듈: `kohakuterrarium.core.termination`.

**`TerminationConfig`**

- `max_turns: int = 0`
- `max_tokens: int = 0` (예약됨)
- `max_duration: float = 0`
- `idle_timeout: float = 0`
- `keywords: list[str]`

**`TerminationChecker`**

- `start() -> None`
- `record_turn() -> None`
- `record_activity() -> None`
- `record_tool_result(result) -> None`
- `attach_plugins(manager) -> None`
- `attach_scratchpad(scratchpad) -> None`
- `should_terminate(last_output: str = "") -> bool`
- `force_terminate(reason: str) -> None`
- `reason, turn_count, elapsed, is_active` 프로퍼티.

**`TerminationDecision`** — `should_stop: bool`, `reason: str = ""`.

**`TerminationContext`** — `turn_count`, `elapsed`, `idle_time`, `last_output`, `scratchpad`, `recent_tool_results`.

---

## `kohakuterrarium.llm`

### `LLMProvider` (프로토콜), `BaseLLMProvider`

모듈: `kohakuterrarium.llm.base`.

비동기 프로토콜:

- `async chat(messages, *, stream=True, tools=None, **kwargs) -> AsyncIterator[str]`
- `async chat_complete(messages, **kwargs) -> ChatResponse`
- 프로퍼티 `last_tool_calls: list[NativeToolCall]`

구현하려면 `BaseLLMProvider`를 상속하세요.

- `async _stream_chat(messages, *, tools=None, **kwargs)`
- `async _complete_chat(messages, **kwargs) -> ChatResponse`

기본 속성: `config: LLMConfig`, `last_usage: dict[str, int]`.

### 메시지 타입

모듈: `kohakuterrarium.llm.base` / `kohakuterrarium.llm.message`.

**`LLMConfig`**

- `model: str`
- `temperature: float = 0.7`
- `max_tokens: int | None = None`
- `top_p: float = 1.0`
- `stop: list[str] | None = None`
- `extra: dict[str, Any] | None = None`

**`ChatChunk`**

- `content: str = ""`
- `finish_reason: str | None = None`
- `usage: dict[str, int] | None = None`

**`ChatResponse`**

- `content, finish_reason, model: str`
- `usage: dict[str, int]`

**`ToolSchema`**

- `name, description: str`
- `parameters: dict[str, Any]`
- `to_api_format() -> dict`

**`NativeToolCall`**

- `id, name, arguments: str`
- `parsed_arguments() -> dict`

**`Message`**

- `role: Role` (`"system"`, `"user"`, `"assistant"`, `"tool"`)
- `content: str | list[ContentPart]`
- `name, tool_call_id: str | None`
- `tool_calls: list[dict] | None`
- `metadata: dict`
- `to_dict() / from_dict(data)`
- `get_text_content() -> str`
- `has_images() -> bool`
- `get_images() -> list[ImagePart]`
- `is_multimodal() -> bool`

하위 클래스 `SystemMessage`, `UserMessage`, `AssistantMessage`,
`ToolMessage`는 role을 강제합니다.

**`TextPart`** — `text: str`, `type: "text"`.

**`ImagePart`** — `url, detail ("auto"|"low"|"high"), source_type, source_name`;
`get_description() -> str`.

**`FilePart`** — 파일 참조에 대응하는 타입입니다.

팩터리:

- `create_message(role, content, **kwargs) -> Message`
- `make_multimodal_content(text, images=None, prepend_images=False) -> str | list[ContentPart]`
- `normalize_content_parts(content) -> str | list[ContentPart] | None`

별칭: `Role`, `MessageContent`, `ContentPart`, `MessageList`.

### 프로필

모듈: `kohakuterrarium.llm.profiles`, `kohakuterrarium.llm.profile_types`.

**`LLMBackend`** — `name, backend_type, base_url, api_key_env, provider_name, provider_native_tools`.

**`LLMPreset`** — `name, model, provider, max_context, max_output, temperature, reasoning_effort, service_tier, extra_body`.

**`LLMProfile`** — preset + backend의 해석된 런타임 병합입니다.
`name, model, provider, backend_type, max_context, max_output, base_url, api_key_env, temperature, reasoning_effort, service_tier, extra_body`.

모듈 수준 함수:

- `load_backends() -> dict[str, LLMBackend]`
- `load_presets() -> dict[str, LLMPreset]`
- `load_profiles() -> dict[str, LLMProfile]`
- `save_backend(backend) -> None`
- `delete_backend(name) -> bool`
- `save_profile(profile) -> None`
- `delete_profile(name) -> bool`
- `get_profile(name) -> LLMProfile | None`
- `get_preset(name) -> LLMProfile | None`
- `get_default_model() -> str`
- `set_default_model(model_name) -> None`
- `resolve_controller_llm(controller_config, llm_override=None) -> LLMProfile | None`
- `list_all() -> list[dict]`

내장 provider 이름: `codex`, `openai`, `openrouter`, `anthropic`,
`gemini`, `mimo`.

### API 키

모듈: `kohakuterrarium.llm.api_keys`.

- `save_api_key(provider, key) -> None`
- `get_api_key(provider_or_env) -> str`
- `list_api_keys() -> dict[str, str]` (마스킹됨).
- `KT_DIR: Path`
- `KEYS_PATH: Path`
- `PROVIDER_KEY_MAP: dict[str, str]`

---

## `kohakuterrarium.session`

### `SessionStore`

모듈: `kohakuterrarium.session.store`. SQLite 기반입니다(KohakuVault).

테이블: `meta`, `state`, `events`, `channels`, `subagents`, `jobs`,
`conversation`, `fts`.

이벤트:

- `append_event(agent, event_type, data) -> str`
- `get_events(agent) -> list[dict]`
- `get_resumable_events(agent) -> list[dict]`
- `get_all_events() -> list[tuple[str, dict]]`

대화 스냅샷:

- `save_conversation(agent, messages) -> None`
- `load_conversation(agent) -> list[dict] | None`

상태:

- `save_state(agent, *, scratchpad=None, turn_count=None, token_usage=None, triggers=None, compact_count=None) -> None`
- `load_scratchpad(agent) -> dict[str, str]`
- `load_turn_count(agent) -> int`
- `load_token_usage(agent) -> dict[str, int]`
- `load_triggers(agent) -> list[dict]`

채널:

- `save_channel_message(channel, data) -> str`
- `get_channel_messages(channel) -> list[dict]`

하위 에이전트:

- `next_subagent_run(parent, name) -> int`
- `save_subagent(parent, name, run, meta, conv_json=None) -> None`
- `load_subagent_meta(parent, name, run) -> dict | None`
- `load_subagent_conversation(parent, name, run) -> str | None`

작업:

- `save_job(job_id, data) -> None`
- `load_job(job_id) -> dict | None`

메타데이터:

- `init_meta(session_id, config_type, config_path, pwd, agents, config_snapshot=None, terrarium_name=None, terrarium_channels=None, terrarium_creatures=None) -> None`
- `update_status(status) -> None`
- `touch() -> None`
- `load_meta() -> dict[str, Any]`

기타:

- `search(query, k=10) -> list[dict]` — FTS5 BM25입니다.
- `flush() -> None`
- `close(update_status=True) -> None`
- `path: str` 프로퍼티.

### 세션 아티팩트

모듈: `kohakuterrarium.session.artifacts`.

세션 파일 옆에 저장되는 바이너리 아티팩트를 위한 헬퍼입니다.

- `artifacts_dir_for(session_path: Path) -> Path`
- `resolve_artifact_relpath(filename: str) -> Path`
- `write_artifact_bytes(artifacts_dir: Path, filename: str, data: bytes) -> Path`

### `SessionMemory`

모듈: `kohakuterrarium.session.memory`.

인덱싱된 검색입니다(FTS + 벡터 + 하이브리드).

- `index_events(agent) -> None`
- `async search(query, mode="hybrid", k=5) -> list[SearchResult]`

**`SearchResult`**

- `content: str`
- `round_num, block_num: int`
- `agent: str`
- `block_type: str` — `"text"`, `"tool"`, `"trigger"`, `"user"`입니다.
- `score: float`
- `ts: float`
- `tool_name, channel: str`

### 임베딩 provider

모듈: `kohakuterrarium.session.embedding`.

Provider 유형: `model2vec`, `sentence-transformer`, `api`. API provider에는
`GeminiEmbedder`가 포함됩니다. 별칭: `@tiny`, `@base`,
`@retrieval`, `@best`, `@multilingual`, `@multilingual-best`,
`@science`, `@nomic`, `@gemma`.

---

## `kohakuterrarium.terrarium` 레시피 호환성

아래 설정 데이터클래스와 로더는 `Terrarium.from_recipe(...)` /
`apply_recipe(...)`가 소비하는 테라리움 레시피 파일을 설명합니다.


### `TerrariumConfig`, `CreatureConfig`, `ChannelConfig`, `RootConfig`

모듈: `kohakuterrarium.terrarium.config`. 데이터클래스입니다.

**`TerrariumConfig`**

- `name: str`
- `creatures: list[CreatureConfig]`
- `channels: list[ChannelConfig]`
- `root: RootConfig | None = None`

**`CreatureConfig`**

- `name: str`
- `config_data: dict`
- `base_dir: Path`
- `listen_channels: list[str]`
- `send_channels: list[str]`
- `output_log: bool = False`
- `output_log_size: int = 100`

**`ChannelConfig`**

- `name: str`
- `channel_type: str = "queue"`
- `description: str = ""`

**`RootConfig`**

- `config_data: dict`
- `base_dir: Path`

함수:

- `load_terrarium_config(config_path: str) -> TerrariumConfig`
- `build_channel_topology_prompt(config, creature) -> str`

---

## `kohakuterrarium.serving`

Serving 헬퍼는 HTTP API와 웹 / 데스크톱 프런트엔드를 시작하거나
지원합니다. 사용자 대상 세션 관리는 `Studio`를 통해 이루어져야 하며,
라우트 핸들러는 카탈로그, ID, 세션, 영속성, attach, 편집기 정책을
해당 Studio 네임스페이스에 위임해야 합니다.

---

## 모듈 프로토콜(확장 API)

### `Tool`

모듈: `kohakuterrarium.modules.tool.base`.

프로토콜 / `BaseTool` 기본 클래스입니다.

- `async execute(args: dict, context: ToolContext | None = None) -> ToolResult` — 필수입니다.
- `needs_context: bool = False`
- `is_provider_native: bool = False`
- `provider_support: frozenset[str]`
- `is_concurrency_safe: bool = True`
- `prompt_contribution_bucket: str = "normal"`
- `prompt_contribution() -> str | None`
- `provider_native_options() -> dict[str, Any]`

### `InputModule`

모듈: `kohakuterrarium.modules.input.base`. `BaseInputModule`은 사용자
명령 디스패치를 제공합니다.

- `async start() / async stop()`
- `async get_input() -> TriggerEvent | None`

### `OutputModule`

모듈: `kohakuterrarium.modules.output.base`. `BaseOutputModule` 기본
클래스입니다.

- `async start() / async stop()`
- `async write(content: str) -> None`
- `async write_stream(chunk: str) -> None`
- `async flush() -> None`
- `async on_processing_start() / async on_processing_end()`
- `on_activity(activity_type: str, detail: str) -> None`
- `async on_user_input(text: str) -> None` (선택 사항)
- `async on_resume(events: list[dict]) -> None` (선택 사항)

활동 유형: `tool_start`, `tool_done`, `tool_error`,
`subagent_start`, `subagent_done`, `subagent_error`.

### `BaseTrigger`

모듈: `kohakuterrarium.modules.trigger.base`.

- `async wait_for_trigger() -> TriggerEvent | None` — 필수입니다.
- `async _on_start() / async _on_stop()` — 선택 사항입니다.
- `_on_context_update(context: dict) -> None` — 선택 사항입니다.
- `resumable: bool = False`
- `universal: bool = False`
- `to_resume_dict() -> dict` / `from_resume_dict(data) -> BaseTrigger`
- `__init__(prompt: str | None = None, **options)`

### `SubAgent`

모듈: `kohakuterrarium.modules.subagent.base`.

- `async run(input_text: str) -> SubAgentResult`
- `async cancel() -> None`
- `get_status() -> SubAgentJob`
- `get_pending_count() -> int`

속성: `config: SubAgentConfig`, `llm`, `registry`, `executor`,
`conversation`.

`kohakuterrarium.modules.subagent`의 지원 클래스:
`SubAgentResult`, `SubAgentJob`, `SubAgentManager`,
`InteractiveSubAgent`, `InteractiveManagerMixin`, `SubAgentConfig`.

### 플러그인 훅

모듈: `kohakuterrarium.modules.plugin`. 모든 훅, 시그니처, 타이밍은
[plugin-hooks.md](plugin-hooks.md)를 참고하세요.

---

## `kohakuterrarium.compose`

에이전트와 순수 함수를 합성하기 위한 파이프라인 대수입니다.

### `BaseRunnable`

- `async run(input) -> Any`
- `async __call__(input) -> Any`
- `__rshift__(other)` — `>>` sequence입니다.
- `__and__(other)` — `&` parallel입니다.
- `__or__(other)` — `|` fallback입니다.
- `__mul__(n)` — `*` retry입니다.
- `iterate(initial_input) -> PipelineIterator`
- `map(fn) -> BaseRunnable` — 출력 후처리 변환입니다.
- `contramap(fn) -> BaseRunnable` — 입력 전처리 변환입니다.
- `fails_when(predicate) -> BaseRunnable`

### 팩터리

모듈: `kohakuterrarium.compose.core`.

- `Pure(fn)` / `pure(fn)` — 동기 또는 비동기 callable을 감쌉니다.
- `Sequence(*stages)` — 체인입니다.
- `Product(*stages)` — 병렬입니다(`asyncio.gather`).
- `Fallback(*stages)`
- `Retry(stage, attempts)`
- `Router(mapping)` — dict 기반 디스패치입니다.
- `Iterator(...)` — 비동기 소스에 대한 반복입니다.
- `effects.Effects()` — 부수 효과 로깅 핸들입니다.

### 에이전트 합성

모듈: `kohakuterrarium.compose.agent`.

- `async agent(config_path: str) -> AgentRunnable` — 영속 에이전트이며
  호출 사이에 재사용됩니다(비동기 컨텍스트 매니저).
- `factory(config: AgentConfig) -> AgentRunnable` — 임시 팩터리이며
  호출마다 새 에이전트를 만듭니다.

연산자 우선순위: `* > | > & > >>`.

```python
from kohakuterrarium.compose import agent, pure

async with await agent("@kt-biome/creatures/swe") as swe:
    async with await agent("@kt-biome/creatures/researcher") as reviewer:
        pipeline = swe >> pure(extract_code) >> reviewer
        result = await pipeline("Implement feature")
```

---

## `kohakuterrarium.testing`

### `TestAgentBuilder`

모듈: `kohakuterrarium.testing.agent`. 결정론적 에이전트 테스트를 위한
fluent builder입니다.

빌더 메서드(`self` 반환):

- `with_llm_script(script)`
- `with_llm(llm: ScriptedLLM)`
- `with_output(output: OutputRecorder)`
- `with_system_prompt(prompt)`
- `with_session(key)`
- `with_builtin_tools(tool_names)`
- `with_tool(tool)`
- `with_named_output(name, output)`
- `with_ephemeral(ephemeral=True)`
- `build() -> TestAgentEnv`

`TestAgentEnv`:

- 프로퍼티: `llm: ScriptedLLM`, `output: OutputRecorder`, `session: Session`.
- 메서드: `async inject(content)`, `async chat(content) -> str`.

### `ScriptedLLM`

모듈: `kohakuterrarium.testing.llm`.

생성자: `ScriptedLLM(script: list[ScriptEntry] | list[str] | None = None)`.

**`ScriptEntry`**: `response: str`, `match: str | None = None`,
`delay_per_chunk: float = 0`, `chunk_size: int = 10`.

메서드: `async chat`, `async chat_complete`.

어설션 표면: `call_count: int`, `call_log: list[list[dict]]`.

### `OutputRecorder`

모듈: `kohakuterrarium.testing.output`.

- `all_text: str`
- `chunks: list[str]`
- `writes: list[str]`
- `activities: list[tuple[str, str]]`

### `EventRecorder`

모듈: `kohakuterrarium.testing.events`.

- `record(event) -> None`
- `get_all() -> list[TriggerEvent]`
- `get_by_type(event_type) -> list[TriggerEvent]`
- `clear() -> None`

---

## 패키지

모듈: `kohakuterrarium.packages`.

- `is_package_ref(path: str) -> bool`
- `resolve_package_path(ref: str) -> Path`
- `list_packages() -> list[dict]`
- `install_package(source, name=None, editable=False) -> None`
- `update_package(name) -> str`
- `uninstall_package(name) -> bool`
- `resolve_package_tool(name) -> tuple[str, str] | None`
- `resolve_package_io(name) -> tuple[str, str] | None`
- `resolve_package_trigger(name) -> tuple[str, str] | None`
- `resolve_package_command(name) -> dict | None`
- `resolve_package_user_command(name) -> dict | None`
- `resolve_package_prompt(name) -> Path | None`
- `resolve_package_skills(name) -> list[dict] | None`
- `find_package_root_for_path(path) -> Path | None`
- `get_package_framework_hints(pkg_root) -> dict[str, str]`

패키지 루트: `~/.kohakuterrarium/packages/`. Editable 설치는 복사본 대신
`<name>.link` 포인터를 사용합니다.

---

## 함께 보기

- 개념:
  [에이전트 합성](../concepts/foundations/composing-an-agent.md),
  [modules/tool](../concepts/modules/tool.md),
  [modules/sub-agent](../concepts/modules/sub-agent.md),
  [impl-notes/session-persistence](../concepts/impl-notes/session-persistence.md).
- 가이드:
  [프로그래밍 방식 사용](../guides/programmatic-usage.md),
  [사용자 정의 모듈](../guides/custom-modules.md),
  [플러그인](../guides/plugins.md).
- 참조: [cli](cli.md), [http](http.md),
  [configuration](configuration.md), [builtins](builtins.md),
  [plugin-hooks](plugin-hooks.md).
