---
title: 커스텀 모듈
summary: 모듈 프로토콜에 맞춰 커스텀 입력, 트리거, 도구, 출력, 서브에이전트를 작성하고 등록합니다.
tags:
  - guides
  - extending
  - module
---

# 커스텀 모듈

직접 도구, 입력, 출력, 트리거, 서브에이전트를 작성하려는 독자를 위한 문서입니다.

KohakuTerrarium의 모든 확장 가능한 표면은 Python 프로토콜입니다. 프로토콜을 구현하고 설정이 자신의 모듈을 가리키게 하면, 나머지는 프레임워크가 처리합니다. 프레임워크 소스를 수정할 필요는 없습니다.

개념 입문: [모듈](../concepts/modules/README.md), 그리고 `../concepts/modules/` 아래의 모듈별 페이지.

## 커스텀 모듈의 형태

각 모듈은 Python 파일 안에 존재합니다(원하는 어디든 — 보통 크리처(creature) 폴더 아래나 패키지 안). 설정은 `module: ./path/to/file.py` + `class: YourClass`로 모듈을 가리킵니다. (YAML 키는 모든 모듈 종류에서 `class`입니다. 플러그인은 하위 호환을 위해 `class_name`도 받습니다. [플러그인](plugins.md)을 참고하세요.)

다섯 가지 모듈 종류는 모두 동일한 와이어링 패턴을 사용합니다. 차이는 클래스가 구현하는 프로토콜뿐입니다.

## 도구

계약(`kohakuterrarium.modules.tool.base`):

- `BaseTool`를 서브클래싱
- `tool_name`, `description`, `_execute(args, **kwargs) -> ToolResult`를 구현
- `context=ToolContext`를 원하면 `needs_context = True`로 설정
- 선택적으로 `execution_mode`를 오버라이드
- 선택적으로 짧은 프롬프트 힌트를 위한 `prompt_contribution()`을 제공
- 이 도구가 다른 안전하지 않은 도구들에 대해 직렬화되어야 한다면 선택적으로 `is_concurrency_safe = False`로 표시
- 선택적으로 `get_full_documentation()`을 오버라이드(`info` 프레임워크 명령으로 로드됨)

최소 도구:

```python
# tools/my_tool.py
from kohakuterrarium.modules.tool.base import BaseTool, ToolContext, ToolResult


class MyTool(BaseTool):
    needs_context = True

    @property
    def tool_name(self) -> str:
        return "my_tool"

    @property
    def description(self) -> str:
        return "Do the thing."

    async def _execute(self, args: dict, *, context: ToolContext | None = None) -> ToolResult:
        target = args["target"]
        # context.working_dir, context.session, context.environment, ...
        return ToolResult(output=f"Did the thing to {target}.")
```

설정:

```yaml
tools:
  - name: my_tool
    type: custom
    module: ./tools/my_tool.py
    class: MyTool
```

도구 실행 모드(`BaseTool.execution_mode`로 설정):

- **direct** — 턴 안에서 await되며, 결과가 `tool_complete` 이벤트가 됩니다.
- **background** — 제출되면 job id를 반환하고, 결과는 나중에 도착합니다.
- **stateful** — 제너레이터처럼 동작하며, 여러 턴에 걸쳐 중간 결과를 yield합니다.

동시성은 별개의 손잡이입니다. 공유 상태를 안전하지 않게 변경하는 도구(파괴적인 셸 명령, 동일 리소스에 대한 쓰기 등)에는 `is_concurrency_safe = False`를 설정하세요. 실행기는 그런 도구들을 하나의 공유 락 뒤에서 직렬화합니다.

프로바이더 네이티브 도구는 또 다른 범주입니다. 그런 도구를 만든다면 `is_provider_native = True`와 `provider_support = frozenset({...})`를 설정하세요. 실행기는 이를 건너뛰고, 프로바이더가 와이어 상에서 처리합니다.

테스트:

```python
from kohakuterrarium.testing.agent import TestAgentBuilder
env = (
    TestAgentBuilder()
    .with_llm_script(["[/my_tool]@@target=x\n[my_tool/]", "Done."])
    .with_tool(MyTool())
    .build()
)
await env.inject("do it")
assert "Did the thing to x" in env.output.all_text
```

## 입력

계약(`kohakuterrarium.modules.input.base`):

- `async start()` / `async stop()`
- `async get_input() -> TriggerEvent | None`

입력이 소진되면 `None`을 반환합니다(에이전트 종료를 트리거함).

```python
# inputs/line_file.py
import asyncio
import aiofiles
from kohakuterrarium.core.events import TriggerEvent, create_user_input_event
from kohakuterrarium.modules.input.base import BaseInputModule


class LineFileInput(BaseInputModule):
    def __init__(self, path: str):
        super().__init__()
        self.path = path
        self._lines: asyncio.Queue[str] = asyncio.Queue()
        self._task: asyncio.Task | None = None

    async def start(self) -> None:
        self._task = asyncio.create_task(self._read())

    async def _read(self) -> None:
        async with aiofiles.open(self.path) as f:
            async for line in f:
                await self._lines.put(line.strip())
        await self._lines.put(None)  # 센티널

    async def get_input(self) -> TriggerEvent | None:
        line = await self._lines.get()
        if line is None:
            return None
        return create_user_input_event(line, source="line_file")

    async def stop(self) -> None:
        if self._task:
            self._task.cancel()
```

설정:

```yaml
input:
  type: custom
  module: ./inputs/line_file.py
  class: LineFileInput
  options:
    path: ./tasks.txt
```

## 출력

계약(`kohakuterrarium.modules.output.base`):

- `async start()`, `async stop()`
- `async write(content: str)` — 완성된 메시지
- `async write_stream(chunk: str)` — 스트리밍 청크
- `async flush()`
- `async on_processing_start()`, `async on_processing_end()`
- `def on_activity(activity_type: str, detail: str)` — 도구/서브에이전트 이벤트
- 선택: `async on_user_input(text)`, `async on_resume(events)`

```python
# outputs/discord.py
import httpx
from kohakuterrarium.modules.output.base import BaseOutputModule


class DiscordWebhookOutput(BaseOutputModule):
    def __init__(self, webhook_url: str):
        super().__init__()
        self.webhook_url = webhook_url
        self._buf: list[str] = []

    async def start(self) -> None:
        self._client = httpx.AsyncClient()

    async def stop(self) -> None:
        await self._client.aclose()

    async def write(self, content: str) -> None:
        await self._client.post(self.webhook_url, json={"content": content})

    async def write_stream(self, chunk: str) -> None:
        self._buf.append(chunk)

    async def flush(self) -> None:
        if self._buf:
            await self.write("".join(self._buf))
            self._buf.clear()

    async def on_processing_start(self) -> None: ...
    async def on_processing_end(self) -> None:
        await self.flush()

    def on_activity(self, activity_type: str, detail: str) -> None:
        pass
```

설정:

```yaml
output:
  type: custom
  module: ./outputs/discord.py
  class: DiscordWebhookOutput
  options:
    webhook_url: "${DISCORD_WEBHOOK}"
```

또는 이름이 붙은 사이드 채널로(메인 출력은 stdout로 유지되고, 도구가 여기로 라우팅할 수 있음):

```yaml
output:
  type: stdout
  named_outputs:
    discord:
      type: custom
      module: ./outputs/discord.py
      class: DiscordWebhookOutput
      options: { webhook_url: "${DISCORD_WEBHOOK}" }
```

## 트리거

계약(`kohakuterrarium.modules.trigger.base`):

- `async wait_for_trigger() -> TriggerEvent | None`
- 선택: `async _on_start()`, `async _on_stop()`
- 선택적 클래스 속성: `resumable`, `universal`
- `resumable`인 경우: `to_resume_dict()` / `from_resume_dict()`

최소 타이머:

```python
# triggers/timer.py
import asyncio
from kohakuterrarium.modules.trigger.base import BaseTrigger
from kohakuterrarium.core.events import TriggerEvent


class TimerTrigger(BaseTrigger):
    resumable = True

    def __init__(self, interval: float, prompt: str | None = None):
        super().__init__(prompt=prompt)
        self.interval = interval

    async def wait_for_trigger(self) -> TriggerEvent | None:
        await asyncio.sleep(self.interval)
        return self._create_event("timer", f"Timer fired after {self.interval}s")

    def to_resume_dict(self) -> dict:
        return {"interval": self.interval, "prompt": self.prompt}
```

설정:

```yaml
triggers:
  - type: custom
    module: ./triggers/timer.py
    class: TimerTrigger
    options: { interval: 60 }
    prompt: "Check the dashboard."
```

`universal: True`는 그 클래스를 에이전트가 설정할 수 있는 대상으로 표시합니다. 클래스에 `setup_tool_name`, `setup_description`, `setup_param_schema`, 그리고 (선택적으로) `setup_full_doc`을 채우고, 크리처 설정의 `tools:` 아래에 `type: trigger`와 `name: <setup_tool_name>`을 가진 항목을 선언하세요. 프레임워크는 그 클래스를 `setup_tool_name`을 따 명명한 도구로 감싸며, 이를 호출하면 에이전트의 `TriggerManager`를 통해 백그라운드에서 트리거가 설치됩니다.

## 서브에이전트

서브에이전트는 `SubAgentConfig`(설정 데이터클래스)로 정의됩니다 — `SubAgent`를 직접 서브클래싱하는 경우는 드뭅니다. 일반적인 패턴은 설정 객체를 export하는 Python 모듈을 제공하는 것입니다:

```python
# subagents/specialist.py
from kohakuterrarium.modules.subagent.config import SubAgentConfig

SPECIALIST_CONFIG = SubAgentConfig(
    name="specialist",
    description="Does niche analysis.",
    system_prompt="You analyze X. Return a short summary.",
    tools=["read", "grep"],
    interactive=False,
    can_modify=False,
    model="subagent-default",
    default_plugins=["auto-compact"],
    plugins=[
        {
            "name": "budget",
            "options": {
                "turn_budget": [40, 60],
                "tool_call_budget": [75, 100],
            },
        },
    ],
)
```

설정:

```yaml
subagents:
  - name: specialist
    type: custom
    module: ./subagents/specialist.py
    config: SPECIALIST_CONFIG
```

많은 전문 서브에이전트의 경우 Python 모듈은 불필요합니다. `module`과 `config`를 생략하여 동일한 설정을 YAML에 인라인으로 작성하세요:

```yaml
subagents:
  - name: specialist
    type: custom
    description: Does niche analysis.
    system_prompt: "You analyze X. Return a short summary."
    tools: [read, grep]
    model: subagent-default
    default_plugins: ["auto-compact"]
    plugins:
      - name: budget
        options:
          turn_budget: [40, 60]
          tool_call_budget: [75, 100]
```

전체 커스텀 에이전트(예: 다른 프레임워크, 또는 Python 우선 구현)를 감싸는 서브에이전트의 경우, `SubAgent`를 서브클래싱하고 `async run(input_text) -> SubAgentResult`를 구현하세요. [concepts/modules/sub-agent](../concepts/modules/sub-agent.md)를 참고하세요.

## 커스텀 모듈 패키징

패키지 안에 넣으세요:

```
my-pack/
  kohaku.yaml
  my_pack/
    __init__.py
    tools/my_tool.py
    plugins/my_plugin.py
  creatures/
    my-agent/
      config.yaml
```

`kohaku.yaml`:

```yaml
name: my-pack
version: "0.1.0"
creatures: [{ name: my-agent }]
tools:
  - name: my_tool
    module: my_pack.tools.my_tool
    class: MyTool
python_dependencies:
  - httpx>=0.27
```

이제 다른 설정에서 `type: package`를 참조할 수 있으며, 프레임워크가 `my_pack.tools.my_tool:MyTool`에서 클래스를 가져옵니다.

[패키지](packages.md)를 참고하세요.

## 커스텀 모듈 테스트

`kohakuterrarium.testing`의 `TestAgentBuilder`는 `ScriptedLLM`과 `OutputRecorder`가 딸린 완전한 에이전트를 제공합니다. 자신의 모듈을 직접 주입할 수 있습니다:

```python
from kohakuterrarium.testing.agent import TestAgentBuilder

env = (
    TestAgentBuilder()
    .with_llm_script([...])
    .with_tool(MyTool())
    .build()
)
await env.inject("...")
assert env.output.all_text == "..."
```

트리거의 경우: `EventRecorder`를 사용하고 `TriggerEvent` 형태를 검증하세요.

## 문제 해결

- **모듈을 찾을 수 없음.** `module:` 경로는 크리처 폴더를 기준으로 한 상대 경로입니다. 모호하다면 절대 경로를 사용하세요.
- **도구가 프롬프트에 없음.** `kt info path/to/creature`를 확인하세요. 도구가 조용히 거부되었을 가능성이 높습니다 — YAML의 `class:` 값이 모듈 안 실제 클래스 이름과 일치하는지 확인하세요. (YAML 키는 `class_name`이 아니라 `class`입니다. 플러그인은 하위 호환을 위해 `class_name`도 받지만, 도구/입력/출력/트리거/서브에이전트는 `class`를 요구합니다.)
- **`needs_context=True`인데 테스트에서 `context`가 `None`임.** `TestAgentBuilder`가 컨텍스트를 제공합니다. 채널이나 스크래치패드가 필요하다면 `.with_session(...)`을 호출했는지 확인하세요.
- **트리거가 재개되지 않음.** 클래스에 `resumable = True`를 설정하고 `to_resume_dict()`를 구현하세요.

## 함께 보기

- [플러그인](plugins.md) — 모듈 *이음새*에서의 동작(pre/post 훅).
- [패키지](packages.md) — 재사용을 위한 모듈 배포.
- [레퍼런스 / Python API](../reference/python.md) — `BaseTool`, `BaseInputModule`, `BaseOutputModule`, `BaseTrigger`, `SubAgentConfig`.
- [개념 / 모듈](../concepts/modules/README.md) — 모듈당 한 페이지.
