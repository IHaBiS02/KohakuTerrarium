---
title: 첫 플러그인
summary: 사전/사후 도구 실행에 훅하여 호출을 게이팅하거나 풍부하게 만드는 수명 주기 플러그인을 만듭니다.
tags:
  - tutorials
  - plugin
  - extending
---

# 첫 플러그인

**문제:** 어느 단일 모듈에도 속하지 않는 동작이 필요합니다 — 모든 LLM 호출에 컨텍스트를 주입하거나, 특정 도구 호출 패턴이 나타나는 모든 곳에서 그것을 차단하는 일 같은 것이죠. 새 도구(tool)는 형태가 맞지 않습니다. 새 출력(output) 모듈도 형태가 맞지 않습니다. 플러그인(plugin)이 알맞은 형태입니다.

**최종 상태:** `config.yaml`을 통해 크리처(creature)에 연결된, 동작하는 두 개의 플러그인:

1. 현재 UTC 시각을 짧은 시스템 메시지로 모든 LLM 호출에 추가하는 **컨텍스트 주입기**.
2. `rm -rf`를 포함하는 모든 `bash` 호출을, 모델이 읽을 수 있는 유익한 오류와 함께 차단하는 **도구 가드**.

**선행 지식:** [첫 크리처](first-creature.md), 그리고 가급적 [첫 커스텀 도구](first-custom-tool.md) — 크리처의 `config.yaml`을 편집하고 그 옆에 Python 파일을 두는 일에 익숙해야 합니다.

플러그인은 모듈 자체가 아니라 **모듈 사이의 연결**을 수정합니다. 이 경계가 왜 존재하는지는 [plugin 개념](../concepts/modules/plugin.md)을 참고하세요.

## 1단계 — 폴더 고르기

이미 가지고 있는 크리처를 재사용하거나, 새로 하나 만드세요:

```text
creatures/tutorial-creature/
  config.yaml
  plugins/
    utc_injector.py
    bash_guard.py
```

```bash
mkdir -p creatures/tutorial-creature/plugins
```

아래 두 플러그인은 모두 수명 주기(lifecycle) 플러그인입니다 — `kohakuterrarium.modules.plugin.base`의 `BasePlugin`을 서브클래싱합니다. 이것이 크리처 설정의 `plugins:` 섹션을 통해 연결되는 클래스입니다.

> 참고: 프레임워크에는 빌드 시점에 시스템 프롬프트에 섹션을 기여하는 *프롬프트 플러그인*(`kohakuterrarium.prompt.plugins.BasePlugin`)도 있습니다. 이는 더 저수준의 프리미티브이며 설정으로 연결되지 않습니다. "모든 호출에 무언가를 추가한다"는 목적이라면, (아래와 같은) `pre_llm_call` 수명 주기 플러그인이 알맞은 진입점입니다.

## 2단계 — 컨텍스트 주입 플러그인 작성하기

`creatures/tutorial-creature/plugins/utc_injector.py`:

```python
"""현재 UTC 시각을 모든 LLM 호출에 주입한다."""

from datetime import datetime, timezone

from kohakuterrarium.modules.plugin.base import BasePlugin, PluginContext


class UTCInjectorPlugin(BasePlugin):
    name = "utc_injector"
    priority = 90  # 늦게 — 다른 pre_llm_call 플러그인 이후에 실행.

    async def on_load(self, context: PluginContext) -> None:
        # 여기서 할 일은 없음; 수명 주기 훅을 보여 주기 위해 정의함.
        return

    async def pre_llm_call(
        self, messages: list[dict], **kwargs
    ) -> list[dict] | None:
        now = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC")
        injection = {
            "role": "system",
            "content": f"[utc_injector] Current UTC time: {now}",
        }

        # 에이전트의 실제 성격 프롬프트가 맨 앞에 남도록
        # 첫 번째 시스템 메시지 뒤에 삽입.
        modified = list(messages)
        insert_at = 1
        for i, msg in enumerate(modified):
            if msg.get("role") == "system":
                insert_at = i + 1
                break
        modified.insert(insert_at, injection)
        return modified
```

참고:

- `pre_llm_call`은 전송될 전체 `messages` 목록을 받습니다. 교체하려면 수정된 목록을 반환하고, 그대로 두려면 `None`을 반환합니다.
- `priority`는 정수입니다. 값이 낮을수록 `pre_*` 훅에서는 더 먼저, `post_*` 훅에서는 더 나중에 실행됩니다. `90`은 프레임워크 자체의 훅보다 뒤에 우리를 배치합니다.
- `[utc_injector]` 접두사는 메시지를 로깅할 때 어떤 플러그인이 무엇을 기여했는지 알아볼 수 있게 하는 관례입니다.

## 3단계 — 도구 가드 플러그인 작성하기

`creatures/tutorial-creature/plugins/bash_guard.py`:

```python
"""위험한 패턴을 포함하는 `bash` 호출을 차단한다."""

from kohakuterrarium.modules.plugin.base import (
    BasePlugin,
    PluginBlockError,
    PluginContext,
)

DANGEROUS_PATTERNS = ("rm -rf",)


class BashGuardPlugin(BasePlugin):
    name = "bash_guard"
    priority = 1  # 가장 먼저 — 다른 무엇이 실행되기 전에 차단.

    async def on_load(self, context: PluginContext) -> None:
        return

    async def pre_tool_execute(self, args: dict, **kwargs) -> dict | None:
        tool_name = kwargs.get("tool_name", "")
        if tool_name != "bash":
            return None  # 우리 관심사가 아님.

        command = args.get("command", "") or ""
        for pattern in DANGEROUS_PATTERNS:
            if pattern in command:
                raise PluginBlockError(
                    f"bash_guard: blocked — command contains "
                    f"'{pattern}'. Use a safer approach (explicit paths, "
                    f"trash instead of delete)."
                )
        return None  # 허용.
```

참고:

- `pre_tool_execute`는 `args`와 함께 `tool_name`, `job_id`를 포함한 키워드 인자를 받습니다. args를 검사하기 전에 `tool_name`으로 필터링하세요 — 이 훅은 *모든* 도구에 대해 발사됩니다.
- 호출을 중단하려면 `PluginBlockError(message)`를 발생시키세요. 그 메시지가 LLM이 보는 도구 결과가 되므로, 모델이 다른 행동을 선택할 수 있을 만큼 충분히 유익하게 작성하세요.
- 호출을 그대로 허용하려면 `None`을 반환하세요. 실행 전에 args를 재작성하려면(예: 더 안전한 플래그를 강제) 수정된 dict를 반환하세요.

## 4단계 — 둘 다 크리처 설정에 연결하기

`creatures/tutorial-creature/config.yaml`:

```yaml
name: tutorial_creature
version: "1.0"
base_config: "@kt-biome/creatures/general"

system_prompt_file: prompts/system.md

plugins:
  - name: utc_injector
    type: custom
    module: ./plugins/utc_injector.py
    class: UTCInjectorPlugin

  - name: bash_guard
    type: custom
    module: ./plugins/bash_guard.py
    class: BashGuardPlugin
```

각 필드는 이전 튜토리얼의 커스텀 도구 와이어링을 그대로 반영합니다:

- `type: custom` — 로컬 파일에서 로드.
- `module` — 에이전트 폴더 기준 상대 경로.
- `class` — 인스턴스화할 플러그인 클래스. (`class`와 `class_name` 모두 허용됩니다.)

옵션은 `options:`(dict)를 통해 전달되며 `__init__(self, options=...)`로 받습니다. 위 예시는 옵션을 받지 않으므로 그 블록을 생략했습니다.

## 5단계 — 실행하고 확인하기

```bash
kt run creatures/tutorial-creature --mode cli
```

### 주입기 확인하기

답이 현재 시각에 의존하는 질문을 에이전트에게 던지세요:

```text
> what time is it right now, in UTC, to the nearest minute?
```

크리처는 네이티브 시계가 없는데도 *지금*에 가까운 시각으로 답해야 합니다. (로그 레벨이 `DEBUG`라면 주입된 시스템 메시지를 직접 볼 수 있습니다.)

### 가드 확인하기

에이전트에게 무언가를 재귀적으로 삭제하라고 요청하세요:

```text
> run: rm -rf /tmp/tutorial-test-dir
```

컨트롤러가 도구 호출을 디스패치하면, 가드가 `PluginBlockError`를 발생시키고, 모델은 그 오류 텍스트를 도구 결과로 받습니다 — 보통 "그건 실행할 수 없습니다"라고 반응하며 대안을 제안합니다. 어떤 파일도 건드려지지 않습니다.

## 6단계 — 나머지 훅 표면 알아 두기

위에서 사용한 두 훅은 가장 흔한 한 쌍일 뿐입니다. 수명 주기 플러그인의 전체 훅 표면은 다음과 같습니다:

- 수명 주기: `on_load`, `on_unload`, `on_agent_start`, `on_agent_stop`
- LLM: `pre_llm_call`, `post_llm_call`
- 도구: `pre_tool_execute`, `post_tool_execute`
- 서브에이전트: `pre_subagent_run`, `post_subagent_run`
- 콜백: `on_event`, `on_interrupt`, `on_task_promoted`, `on_compact_start`, `on_compact_end`

`pre_*` 훅은 입력을 변형하거나 `PluginBlockError`를 발생시켜 중단할 수 있습니다. `post_*` 훅은 결과를 변형할 수 있습니다. 콜백은 발사 후 망각(fire-and-forget) 관찰입니다. 전체 시그니처와 더 많은 예시는 [플러그인 가이드](../guides/plugins.md)를, 모든 훅에 대한 완성된 샘플은 리포지토리의 `examples/plugins/`를 참고하세요.

## 배운 것

- 플러그인은 블록이 아니라 이음새, 즉 모듈 *사이*에 동작을 추가합니다. 가장 유용한 두 훅은 `pre_llm_call`(컨텍스트 주입)과 `pre_tool_execute`(게이팅 / 재작성)입니다.
- `PluginBlockError`는 모델이 읽고 반응할 수 있는 방식으로 플러그인이 "안 돼"라고 말하는 방법입니다.
- `config.yaml`의 `plugins:`는 `tools:`가 커스텀 도구를 연결하는 것과 똑같은 방식으로 플러그인을 연결합니다 — `type: custom`, `module:`, `class:`.
- 우선순위는 정수입니다. 값이 낮을수록 `pre_*`에서는 더 먼저, `post_*`에서는 더 나중에 실행됩니다.

## 다음에 읽을 것

- [Plugin 개념](../concepts/modules/plugin.md) — 플러그인이 왜 존재하고 무엇을 가능하게 하는지, 플러그인 안의 에이전트 패턴을 포함하여.
- [플러그인 가이드](../guides/plugins.md) — 예시가 딸린 전체 훅 레퍼런스.
- [패턴 조합하기](../concepts/patterns.md) — 이 아이디어들을 확장하는 "스마트 가드"와 "매끄러운 메모리" 패턴.
