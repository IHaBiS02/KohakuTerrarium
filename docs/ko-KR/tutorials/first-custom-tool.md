---
title: 첫 커스텀 도구
summary: Python 도구를 작성하고, 등록하고, 크리처 설정에 연결합니다.
tags:
  - tutorials
  - tool
  - extending
---

# 첫 커스텀 도구

**문제:** 에이전트에게 어떤 내장 도구(tool)도 제공하지 않는 기능이 필요합니다. LLM이 호출할 수 있는 새 함수를 주고 싶습니다.

**최종 상태:** 크리처(creature) 폴더 안에 있는 `BaseTool` 서브클래스가, `config.yaml`에 연결되어 런타임에 로드되고, 요청에 따라 LLM이 호출합니다.

**선행 지식:** [첫 크리처](first-creature.md). 자신이 소유한 크리처 폴더가 있어야 합니다.

여기서 다루는 도구 예시는 사소한 `wordcount`입니다 — 문자열 안의 단어 수를 셉니다. 핵심은 로직이 아니라 형태입니다. 도구가 단순한 함수를 넘어 *무엇이 될 수 있는지*는 [tool 개념](../concepts/modules/tool.md)을 참고하세요.

## 1단계 — 폴더 고르기

이 도구를 소유할 크리처 폴더를 만드세요. 이름은 `creatures/tutorial-creature/`로 하겠습니다. 도구 소스는 설정 옆에 둡니다:

```text
creatures/tutorial-creature/
  config.yaml
  prompts/
    system.md
  tools/
    wordcount.py
```

디렉터리를 만드세요:

```bash
mkdir -p creatures/tutorial-creature/prompts
mkdir -p creatures/tutorial-creature/tools
```

## 2단계 — 도구 작성하기

`creatures/tutorial-creature/tools/wordcount.py`:

```python
"""단어 수 세기 도구 — 주어진 텍스트의 단어 수를 센다."""

from typing import Any

from kohakuterrarium.modules.tool.base import (
    BaseTool,
    ExecutionMode,
    ToolResult,
)


class WordCountTool(BaseTool):
    """문자열 안의 단어 수를 센다."""

    @property
    def tool_name(self) -> str:
        return "wordcount"

    @property
    def description(self) -> str:
        # 한 줄 — 시스템 프롬프트에 그대로 들어감.
        return "Count the words in a given piece of text."

    @property
    def execution_mode(self) -> ExecutionMode:
        # 순수하고 빠르며 인메모리 — direct 모드. 5단계 참고.
        return ExecutionMode.DIRECT

    # LLM이 args에 대해 보게 되는 JSON 스키마.
    parameters = {
        "type": "object",
        "properties": {
            "text": {
                "type": "string",
                "description": "The text to count words in.",
            }
        },
        "required": ["text"],
    }

    async def _execute(self, args: dict[str, Any], **kwargs: Any) -> ToolResult:
        text = args.get("text", "")
        count = len(text.split())
        return ToolResult(
            output=f"{count} words",
            metadata={"count": count},
        )
```

핵심 포인트:

- `BaseTool`을 서브클래싱합니다. `tool_name`, `description`, `_execute`를 구현하세요. `BaseTool`의 공개 `execute` 래퍼가 이미 try/except를 처리하고 예외 시 `ToolResult(error=...)`를 반환합니다.
- `parameters`는 JSON 스키마 호환 dict입니다. 컨트롤러는 이를 사용해 LLM이 보는 도구 스키마를 빌드합니다.
- `_execute`는 async입니다. `ToolResult`를 반환하세요. `output`은 문자열이거나, 멀티모달 결과의 경우 `ContentPart` 목록입니다.
- 도구가 작업 디렉터리 / 세션 / 스크래치패드를 필요로 한다면, 클래스에 `needs_context = True`를 설정하고 `_execute`에서 `context`를 키워드 인자로 받으세요. 전체 `ToolContext` 표면은 [tool 개념](../concepts/modules/tool.md)을 참고하세요.

## 3단계 — 크리처 설정에 연결하기

`creatures/tutorial-creature/config.yaml`:

```yaml
name: tutorial_creature
version: "1.0"
base_config: "@kt-biome/creatures/general"

system_prompt_file: prompts/system.md

tools:
  - name: wordcount
    type: custom
    module: ./tools/wordcount.py
    class: WordCountTool
```

각 필드가 하는 일:

- `type: custom` — (`builtin`이나 `package`가 아닌) 로컬 Python 파일에서 로드.
- `module` — `.py` 파일 경로, 에이전트 폴더(`creatures/tutorial-creature/`) 기준 상대 경로.
- `class` — 그 모듈 안의 클래스.

`tools:`는 상속된 목록을 확장하므로, 전체 `general` 도구 세트를 유지하면서 그 위에 `wordcount`를 더하게 됩니다.

`creatures/tutorial-creature/prompts/system.md`:

```markdown
# Tutorial Creature

You are a helpful assistant for text experiments. When a user asks
about word counts, prefer the `wordcount` tool.
```

## 4단계 — 실행하고 시도하기

```bash
kt run creatures/tutorial-creature --mode cli
```

프롬프트를 입력하세요:

```text
> Count the words in "hello world foo bar"
```

컨트롤러는 `text="hello world foo bar"`로 `wordcount`를 호출하고 결과(`4 words`)를 드러내야 합니다. 종료 시 `kt`는 평소의 재개 힌트를 출력합니다. 안정적으로 트리거되는지 확인하려면 새 세션을 사용하세요(일회용 실행을 위해 `--no-session`을 전달).

## 5단계 — 알맞은 실행 모드 고르기

도구는 세 가지 실행 모드로 나옵니다:

| 모드 | 사용 시점 | 내장 예시 |
|---|---|---|
| `DIRECT` | 빠르고 순수하며 턴 안에서 완료됨. 다음 LLM 호출 전에 결과가 await됨. | `wordcount`, `read`, `grep` |
| `BACKGROUND` | 오래 걸림(수 초 이상). job 핸들을 반환하고, 결과는 나중에 이벤트로 도착. LLM은 계속 작업할 수 있음. | `bash`(긴 명령), 서브에이전트 |
| `STATEFUL` | 멀티 턴 상호작용. 도구가 yield하고, 에이전트가 반응하고, 도구가 다시 yield함. | 상태가 있는 마법사, REPL |

`BaseTool`의 기본값은 `BACKGROUND`입니다. 그것이 맞지 않을 때 (샘플이 하듯) `execution_mode`를 오버라이드하세요. 순수 계산이며 100ms 미만인 도구는 `DIRECT`여야 합니다.

실행 파이프라인은 [tool 개념 — 어떻게 구현하는가](../concepts/modules/tool.md#how-we-implement-it)에 있습니다. 스트림은 닫는 블록이 파싱되는 즉시 도구를 시작합니다. 여러 `DIRECT` 도구는 `asyncio.gather`를 통해 병렬로 실행됩니다.

## 6단계 — ScriptedLLM로 테스트하기 (선택)

단위 테스트의 경우, 결정론적 LLM으로 컨트롤러를 구동하세요. `kohakuterrarium.testing` 패키지가 헬퍼를 제공합니다:

```python
import asyncio

from kohakuterrarium.core.agent import Agent
from kohakuterrarium.testing.llm import ScriptedLLM, ScriptEntry


async def test_wordcount() -> None:
    agent = Agent.from_path("creatures/tutorial-creature")
    agent.llm = ScriptedLLM([
        ScriptEntry('[/wordcount]{"text": "one two three"}[wordcount/]'),
        ScriptEntry("Done — 3 words."),
    ])

    await agent.start()
    try:
        await agent.inject_input("count words in 'one two three'")
    finally:
        await agent.stop()


asyncio.run(test_wordcount())
```

스크립트 안의 도구 호출 문법은 크리처의 `tool_format`(`bracket` / `xml` / `native`)에 달려 있습니다. 네이티브 함수 호출의 경우 프로바이더 형태의 호출을 사용하세요. `bracket`(SWE 크리처 조상의 기본값)의 경우 `[/name]{json}[name/]`을 사용하세요.

`OutputRecorder`, `EventRecorder`, `TestAgentBuilder`는 `src/kohakuterrarium/testing/`를 참고하세요.

## 배운 것

- 도구는 `tool_name`, `description`, `parameters`, `_execute`를 갖춘 `BaseTool` 서브클래스입니다.
- `config.yaml`의 `tools:`는 `type: custom`, `module:`, `class:`로 그것을 연결합니다.
- 실행 모드가 중요합니다 — 빠른 순수 작업에는 `DIRECT`를, 오래 걸리는 작업에는 `BACKGROUND`를 고르세요.
- 테스트는 `ScriptedLLM`으로 전체 흐름을 결정론적으로 구동할 수 있습니다.

## 다음에 읽을 것

- [Tool 개념](../concepts/modules/tool.md) — 도구가 *무엇이 될 수 있는지*(메시지 버스, 상태 핸들, 에이전트 래퍼 등).
- [커스텀 모듈 가이드](../guides/custom-modules.md) — 도구, 서브에이전트, 트리거, 출력을 함께.
- [첫 플러그인](first-plugin.md) — 원하는 동작이 모듈 안이 아니라 모듈 사이의 이음새에 있을 때.
