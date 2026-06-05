---
title: 플러그인 훅
summary: 플러그인이 등록할 수 있는 모든 lifecycle hook, fire 시점, payload입니다.
tags:
  - reference
  - plugin
  - hooks
---

# 플러그인 훅

플러그인에 노출되는 lifecycle, LLM, tool, sub-agent, callback hook 전체입니다.
Hook은 `kohakuterrarium.modules.plugin`의 `Plugin` protocol로 정의되며,
`BasePlugin`은 기본 no-op 구현을 제공합니다. Wiring은 `bootstrap/plugins.py`에서 합니다.

사고 모델은 [concepts/modules/plugin](../concepts/modules/plugin.md)을 읽으세요.
task-oriented walkthrough는 [guides/plugins](../guides/plugins.md)와
[guides/custom-modules](../guides/custom-modules.md)를 보세요.

## Return-value semantics

- **Transform hooks** (`pre_*`, `post_*`): `None`을 반환하면 값을 그대로 유지하고,
  새 값을 반환하면 다음 plugin / framework로 들어가는 input을 교체합니다.
- **Callback hooks** (`on_*`): return value는 무시됩니다. fire-and-forget입니다.

## Blocking

모든 `pre_*` hook은 `PluginBlockError`를 raise해 operation을 short-circuit할 수 있습니다.
framework는 error를 표면화하고 request는 진행되지 않으며, matching `post_*` hook은
**fire되지 않습니다**. Callback hook은 block할 수 없습니다.

---

## Lifecycle hooks

| Hook | Signature | Fired when | Return |
|---|---|---|---|
| `on_load` | `async on_load(ctx: PluginContext) -> None` | Plugin이 agent에 load됨. | ignored |
| `on_unload` | `async on_unload() -> None` | Plugin이 unload되거나 agent가 stop됨. | ignored |
| `should_apply` | `def should_apply(ctx: PluginContext) -> bool` | 각 hook call 전에 평가됨. | `False`면 해당 context에서 plugin skip. |
| `contribute_commands` | `def contribute_commands() -> dict[str, BaseCommand]` | load 이후 controller wiring 중. | controller command name mapping. |
| `contribute_termination_check` | `def contribute_termination_check() -> Callable[[TerminationContext], TerminationDecision \| None] \| None` | termination wiring 중. | checker function 또는 `None`. |

`PluginContext`는 plugin이 host agent, session store, scratchpad, registry,
controller, subagent manager와 `switch_model(...)`, `inject_event(...)`,
`inject_message_before_llm(...)` 같은 helper에 접근하게 합니다. plugin은
`applies_to = {agent_names, model_patterns}`로 static filter도 선언할 수 있습니다.

---

## LLM hooks

| Hook | Signature | Fired when | Return semantics |
|---|---|---|---|
| `pre_llm_call` | `async pre_llm_call(messages: list[dict], **kwargs) -> list[dict] \| None` | 모든 LLM request 전(controller, sub-agent, compact). | `None`은 list 유지; 새 list는 교체. `PluginBlockError` 가능. |
| `post_llm_call` | `async post_llm_call(messages: list[dict], response: str, usage: dict, **kwargs) -> str \| None` | final assistant message가 조립된 뒤. | `None`은 text 유지; string 반환은 다음 plugin / final output을 rewrite. |

`post_llm_call` rewrite가 final assistant text를 바꾸면 runtime은 UI가 audit할 수 있도록
`assistant_message_edited` activity marker를 emit합니다.

---

## Tool hooks

| Hook | Signature | Fired when | Return semantics |
|---|---|---|---|
| `pre_tool_dispatch` | `async pre_tool_dispatch(call: ToolCallEvent, context: PluginContext) -> ToolCallEvent \| None` | parsing 이후 executor submission 전. | `None`은 call 유지; event 반환은 tool name/args rewrite. `PluginBlockError` 가능. |
| `pre_tool_execute` | `async pre_tool_execute(args: dict, **kwargs) -> dict \| None` | tool execution 직전. | `None`은 `args` 유지; 새 dict는 교체. `PluginBlockError` 가능. `kwargs`에는 `tool_name`, `job_id`. |
| `post_tool_execute` | `async post_tool_execute(result: ToolResult, **kwargs) -> ToolResult \| None` | tool 완료 이후(error result 포함). | `None`은 result 유지; 새 `ToolResult`는 교체. `kwargs`에는 `tool_name`, `job_id`, `args`. |

---

## Sub-agent hooks

| Hook | Signature | Fired when | Return semantics |
|---|---|---|---|
| `pre_subagent_run` | `async pre_subagent_run(task: str, **kwargs) -> str \| None` | sub-agent가 spawn/start되기 전. | `None`은 task 유지; string 반환은 교체. `PluginBlockError` 가능. `kwargs`에는 `name`, `job_id`, `is_background`. |
| `post_subagent_run` | `async post_subagent_run(result: Any, **kwargs) -> Any \| None` | sub-agent 완료 뒤(`subagent_output` event로 전달되기 직전). | `None`은 result 유지; 반환값은 교체. `kwargs`에는 `name`, `job_id`. |

---

## Callback hooks

모든 callback은 fire-and-forget입니다. return value는 무시됩니다.

| Hook | Signature | Fired when |
|---|---|---|
| `on_agent_start` | `async on_agent_start() -> None` | `agent.start()` 완료. |
| `on_agent_stop` | `async on_agent_stop() -> None` | `agent.stop()` 시작. |
| `on_event` | `async on_event(event: TriggerEvent) -> None` | 어떤 event든 controller에 inject됨. |
| `on_interrupt` | `async on_interrupt() -> None` | 사용자가 agent를 interrupt함. |
| `on_task_promoted` | `async on_task_promoted(job_id: str, tool_name: str) -> None` | direct task가 background로 promote됨. |
| `on_compact_start` | `async on_compact_start(context_length: int) -> bool \| None` | compaction 전. `False` 반환 시 이번 cycle veto. |
| `on_compact_end` | `async on_compact_end(summary: str, messages_removed: int) -> None` | compaction 완료 후. |

---

## Prompt plugins (separate category)

Prompt plugin은 `prompt/aggregator.py`의 system prompt assembly 중 실행됩니다.
lifecycle plugin과 독립적으로 load됩니다.

`kohakuterrarium.prompt.plugins`의 `BasePlugin`:

```python
priority: int       # lower = earlier
name: str
async def get_content(self, context: PromptContext) -> str | None
```

- `get_content(context) -> str | None` — 삽입할 text block을 반환하거나, 기여하지 않으려면 `None`.
- `priority` — ordering key. 내장은 50/45/40/30에 위치합니다.

내장 prompt plugin은 [builtins.md — Prompt plugins](builtins.md#prompt-plugins)에 있습니다.

custom prompt plugin은 creature config의 `plugins` field로 등록합니다(lifecycle plugin과 동일).
framework는 plugin class가 lifecycle `Plugin` protocol을 subclass하는지 prompt `BasePlugin`을
subclass하는지에 따라 dispatch합니다.

---

## Writing a plugin

Minimal lifecycle plugin:

```python
from kohakuterrarium.modules.plugin import BasePlugin, PluginBlockError

class GuardPlugin(BasePlugin):
    async def pre_tool_execute(self, args, **kwargs):
        if kwargs.get("tool_name") == "bash" and "rm -rf" in args.get("command", ""):
            raise PluginBlockError("unsafe command")
        return None  # keep args unchanged
```

Creature config에 등록:

```yaml
plugins:
  - name: guard
    type: custom
    module: ./plugins/guard.py
    class: GuardPlugin
```

runtime에서는 `/plugin toggle guard`([builtins.md — User commands](builtins.md#user-commands))나
HTTP plugin toggle endpoint로 enable/disable합니다.

---

## See also

- Concepts:
  [plugin](../concepts/modules/plugin.md),
  [patterns](../concepts/patterns.md).
- Guides:
  [plugins](../guides/plugins.md),
  [custom modules](../guides/custom-modules.md).
- Reference: [python](python.md), [configuration](configuration.md),
  [builtins](builtins.md).
