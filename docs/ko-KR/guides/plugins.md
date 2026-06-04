---
title: 플러그인
summary: 프롬프트 플러그인과 수명 주기 플러그인 — 각각 무엇을 훅하는지, 어떻게 조합되는지, 언제 사용하는지.
tags:
  - guides
  - plugin
  - extending
---

# 플러그인

어떤 모듈도 포크하지 않고, 모듈 사이의 *이음새(seam)* 에 동작을 추가하려는 독자를 위한 문서입니다.

플러그인(plugin)은 컨트롤러(controller), 도구(tool), 서브에이전트(sub-agent), LLM 사이의 연결을 수정합니다 — 모듈 자체가 아닙니다. 두 가지 종류가 있습니다. **프롬프트 플러그인**은 시스템 프롬프트에 기여하고, **수명 주기(lifecycle) 플러그인**은 런타임 이벤트(사전/사후 LLM, 사전/사후 도구 디스패치/실행, 서브에이전트 실행, 컴팩션, 인터럽트 등)에 훅(hook)합니다.

개념 입문: [plugin](../concepts/modules/plugin.md), [patterns](../concepts/patterns.md).

## 플러그인 vs 도구 vs 모듈, 언제 무엇을 작성하나

- *도구*는 LLM이 이름으로 호출할 수 있는 무언가입니다.
- *모듈*(입력/출력/트리거/서브에이전트)은 런타임 표면 전체입니다.
- *플러그인*은 그것들 *사이*에서 실행되는 규칙입니다 — 가드, 회계, 프롬프트 주입, 메모리 검색.

답이 "모든 X 전/후에 Y를 한다"라면, 그 답은 거의 항상 플러그인입니다.

## 프롬프트 플러그인

규약:

- `BasePlugin`을 서브클래싱합니다.
- `name`, `priority`를 설정합니다(낮을수록 최종 프롬프트에서 더 앞).
- `get_content(context) -> str | None`을 구현합니다.

```python
# plugins/project_header.py
from kohakuterrarium.modules.plugin.base import BasePlugin


class ProjectHeaderPlugin(BasePlugin):
    name = "project_header"
    priority = 35          # ProjectInstructionsPlugin(30)보다 앞

    def __init__(self, text: str = ""):
        super().__init__()
        self.text = text

    def get_content(self, context) -> str | None:
        if not self.text:
            return None
        return f"## Project Header\n\n{self.text}"
```

내장 프롬프트 플러그인(항상 존재):

| 플러그인 | 우선순위 | 목적 |
|---|---|---|
| `ProjectInstructionsPlugin` | 30 | `CLAUDE.md` / `.claude/rules.md` 로드 |
| `EnvInfoPlugin` | 40 | 작업 디렉터리, 플랫폼, 날짜 |
| `FrameworkHintsPlugin` | 45 | 도구 호출 문법 + 프레임워크 명령 예시(`info`, `jobs`, `wait`, 네이티브 도구 사용) |
| `ToolListPlugin` | 50 | 도구별 한 줄 설명 |

런타임 플러그인도 `get_prompt_content(context) -> str | None`을 구현하여 프롬프트 산문에 기여할 수 있습니다. 이 기여분은 프레임워크 힌트보다 앞에서 집계된 프롬프트에 들어가며, 부모 에이전트와 서브에이전트 모두에서 동작합니다.

프롬프트 플러그인과 별개로, 도구 자체도 이제 `prompt_contribution()`을 통해 짧은 프롬프트 안내 문단을 기여할 수 있습니다. 이 기여분은 프레임워크 힌트보다 앞에서 집계된 프롬프트에 들어갑니다.

우선순위가 낮을수록 먼저 실행됩니다. 플러그인이 올바른 자리에 들어가도록 우선순위를 정하세요.

## 수명 주기 플러그인

`BasePlugin`을 서브클래싱하고 다음 훅 중 아무것이나 구현합니다. 별도 표기가 없으면 모두 async입니다.

| 훅 | 시그니처 | 효과 |
|---|---|---|
| `on_load(context)` | 에이전트 시작 시 셋업 | — |
| `on_unload()` | 정지 시 정리 | — |
| `should_apply(context)` | `bool` 반환 | 에이전트/모델별 동적 게이팅 |
| `pre_llm_call(messages, **kwargs)` | `list[dict] \| None` 반환 | LLM에 보낼 메시지 교체 |
| `post_llm_call(messages, response, usage, **kwargs)` | `str \| None` 반환 | 최종 어시스턴트 텍스트 재작성 |
| `pre_tool_dispatch(call, context)` | 재작성된 호출 반환 또는 `PluginBlockError` 발생 | 실행기 제출 전 파싱된 도구 호출을 재작성하거나 거부 |
| `pre_tool_execute(args, **kwargs)` | `dict \| None` 반환; 또는 `PluginBlockError` 발생 | args를 교체하거나 호출 차단 |
| `post_tool_execute(result, **kwargs)` | `ToolResult \| None` 반환 | 도구 결과 교체 |
| `pre_subagent_run(task, **kwargs)` | `str \| None` 반환 | 서브에이전트 태스크 텍스트 교체 |
| `post_subagent_run(result, **kwargs)` | 결과 또는 `None` 반환 | 서브에이전트 결과 교체 |
| `contribute_commands()` | `dict[name, BaseCommand]` 반환 | 컨트롤러 `##command##` 핸들러 추가 |
| `contribute_termination_check()` | 콜러블 또는 `None` 반환 | 실행을 멈출지 여부에 투표 |

발사 후 망각(fire-and-forget) 콜백(반환값 없음, 수정 불가):

- `on_agent_start`, `on_agent_stop`
- `on_event`, `on_interrupt`, `on_task_promoted`
- `on_compact_start`, `on_compact_end`

`applies_to = {agent_names: [...], model_patterns: [...]}`로 저렴한 정적 게이트를 선언할 수도 있습니다.

## 예시: 도구 가드

위험한 셸 명령을 차단합니다.

```python
# plugins/tool_guard.py
from kohakuterrarium.modules.plugin.base import BasePlugin, PluginBlockError


class ToolGuard(BasePlugin):
    name = "tool_guard"

    def __init__(self, deny_patterns: list[str]):
        super().__init__()
        self.deny_patterns = deny_patterns

    async def pre_tool_execute(self, name: str, args: dict) -> dict | None:
        if name != "bash":
            return None
        command = args.get("command", "")
        for pat in self.deny_patterns:
            if pat in command:
                raise PluginBlockError(f"Blocked by tool_guard: {pat!r}")
        return None
```

설정:

```yaml
plugins:
  - name: tool_guard
    type: custom
    module: ./plugins/tool_guard.py
    class: ToolGuard
    options:
      deny_patterns: ["rm -rf /", "dd if=/dev/zero"]
```

`PluginBlockError`를 발생시키면 작업이 중단됩니다 — 그 메시지가 도구 결과가 됩니다.

## 예시: 토큰 회계

```python
class TokenAccountant(BasePlugin):
    name = "token_accountant"

    async def post_llm_call(self, messages, response, usage, **kwargs):
        my_db.record(
            tokens_in=usage.get("prompt_tokens"),
            tokens_out=usage.get("completion_tokens"),
            cached=usage.get("cached_tokens", 0),
        )
        return None   # 응답을 재작성하지 않음
```

## 예시: 매끄러운 메모리 (플러그인 안의 에이전트)

관련된 과거 이벤트를 검색해 메시지 앞에 덧붙이는 `pre_llm_call` 플러그인입니다. 무엇이 관련 있는지 판단하기 위해 작은 중첩 에이전트를 호출할 수도 있습니다 — 플러그인은 평범한 Python이므로, 그 안에서 에이전트를 두는 것은 합법입니다. [concepts/python-native/agent-as-python-object](../concepts/python-native/agent-as-python-object.md)를 참고하세요.

## 내장 런타임 플러그인

네 가지 횡단 관심사가 평범한 플러그인으로 제공됩니다. 그 어느 것도 프레임워크 안에서 특별한 지위를 갖지 않습니다 — 직접 만든 플러그인과 동일한 훅을 사용합니다. 전체 레퍼런스:
[reference/builtin-plugins](../reference/builtin-plugins.md).

| 이름 | 종류 | 훅 | 용도 |
|---|---|---|---|
| `sandbox` | plugin | `pre_tool_execute`, `runtime_services` | 강력한 권한 게이트: 파일 시스템 읽기/쓰기 범위, 네트워크 허용 목록, 서브프로세스 syscall 레벨. 권한 프로필(`PURE` / `READ_ONLY` / `WORKSPACE` / `NETWORK` / `SHELL`)과 축별 재정의. 핫 재구성 가능. |
| `budget` | plugin | `pre_llm_call`, `post_llm_call`, `pre_tool_execute`, `pre_subagent_run`, `get_prompt_content` | 다축 budget 회계 및 강제(턴, 도구 호출, 월타임). `options` 아래에서 축을 구성합니다. |
| `permgate` | plugin | `pre_tool_execute`, `on_load` | 도구 호출에 대한 대화형 사용자 승인 — 출력 버스에 확인 프롬프트를 보내고 응답을 기다립니다. |
| `compact.auto` | plugin | `post_llm_call`, `on_load` | 토큰 사용량이 높은 LLM 호출 이후 컨텍스트 컴팩션을 트리거합니다. |
| `auto-compact` | pack | — | `compact.auto`로 확장됩니다. 유일한 내장 런타임 팩입니다. |

크리처(creature)에서 사용:

```yaml
default_plugins: ["auto-compact"]
plugins:
  - name: sandbox
    options:
      profile: WORKSPACE
      backend: auto                # 또는 "audit"로 차단 없이 로깅만
      network_allowlist: ["api.example.com"]
  - name: budget
    options:
      turn_budget: [40, 60]
      tool_call_budget: [75, 100]
      # walltime_budget: [300, 600]
```

또는 서브에이전트별로:

```yaml
subagents:
  - name: reviewer
    type: custom
    system_prompt: "Review the change."
    tools: [read, grep]
    default_plugins: ["auto-compact"]
    plugins:
      - name: budget
        options:
          turn_budget: [40, 60]
          tool_call_budget: [75, 100]
```

내장 서브에이전트는 이미 이 최소 옵션으로 `auto-compact`과 `budget` 플러그인을 사용합니다. 전체 가이드는 [서브에이전트](sub-agents.md)를 참고하세요.

## 자세한 예시: 왜 `sandbox`는 프레임워크 기능이 아니라 플러그인인가

보안 게이팅은 많은 프레임워크가 코어 기능으로 내장하는 종류의 관심사입니다. KohakuTerrarium은 그것을 평범한 플러그인으로 제공합니다. sandbox 플러그인은 프레임워크와 플러그인의 경계가 어디에 있는지 — 그리고 프레임워크를 가볍게 유지하는 것이 왜 효과적인지 — 가장 명확하게 보여 주는 단일 사례입니다.

### sandbox가 실제로 하는 일

sandbox는 에이전트에 대해 **권한 프로필**을 선언합니다:

| 프로필     | fs 읽기 | fs 쓰기 | 네트워크 | syscall |
|-------------|---------|----------|---------|---------|
| `PURE`      | deny    | deny     | deny    | pure    |
| `READ_ONLY` | broad   | deny     | default | fs      |
| `WORKSPACE` | default | workspace | allow  | fs      |
| `NETWORK`   | deny    | deny     | allow   | default |
| `SHELL`     | default | workspace | allow  | shell  |

각 축도 개별적으로 재정의할 수 있으며(`fs_read: deny`, `fs_write: workspace`, `network: allow`, …), 플러그인은 deny 목록, 네트워크 허용 목록, 하드 차단할 도구 이름 목록을 받습니다. `backend: audit`로 설정하면 위반이 차단 없이 로깅됩니다 — 첫 단계 탐색에 유용합니다.

### sandbox가 어떻게 연결되는가

sandbox는 두 개의 훅을 사용합니다:

- **`pre_tool_execute`** — 모든 도구 호출 전에 실행됩니다. args(파일 도구의 경로, `web_fetch` / `web_search`의 URL)를 검사하고, 경로가 거부되거나 URL이 허용 목록 밖이면 `PluginBlockError`를 발생시킵니다.
- **`runtime_services`** — 호출별 서브프로세스 러너 서비스를 게시합니다. 서브프로세스를 띄워야 하는 도구(`bash` 등)는 이를 `ToolContext.runtime_services`에서 읽어, 직접 띄우는 대신 사용합니다. 러너는 `asyncio.create_subprocess_exec`에 위임하기 전에 syscall 레벨 정책을 강제합니다.

그게 전부입니다. 프레임워크의 도구 실행기는 sandbox 의미론에 대해 아무것도 모릅니다. 우선순위 순서대로 모든 플러그인에서 `pre_tool_execute`를 호출하고, 어떤 플러그인이든 `PluginBlockError`를 발생시키면 그 메시지가 도구 결과가 됩니다.

### 이것이 중요한 이유

sandbox가 플러그인이 아니라 프레임워크 기능이었다면:

- `Agent` 클래스는 sandbox 전용 필드를 지니고, 도구 실행기에서 sandbox 검사를 특수 처리해야 했을 것입니다.
- 조합이 어려워졌을 것입니다. sandbox + budget + permgate가 각각 자기만의 특수 경로를 필요로 했을 것입니다.
- 제3자가 포크 없이 자신만의 변형(컴플라이언스 감사 플러그인, Slack 승인 플러그인, 조직별 권한 시스템)을 끼워 넣을 수 없었을 것입니다.
- 런타임에 정책을 핫 재구성하려면 새로운 프레임워크 표면이 필요했을 것입니다. 플러그인에서는 `refresh_options()`이 내부 권한 구조체를 다시 빌드하고, 다음 `pre_tool_execute` 호출이 새 정책을 보기만 하면 됩니다.

sandbox를 프레임워크와 플러그인 사이의 이음새에 두기 때문에, 네 개의 내장 요소(`sandbox`, `budget`, `permgate`, `compact.auto`)는 그 어느 것도 프레임워크에서 특권을 갖지 않은 채 공존합니다. 이들은 우선순위 순서대로 실행되며, 각각 통과시키려면 `None`을 반환하고 거부하려면 `PluginBlockError`를 발생시킵니다.

같은 논리가 프레임워크 기능처럼 들리지만 실제로는 *횡단 정책*인 모든 것에 적용됩니다. 속도 제한, 출력 필터링, 콘텐츠 모더레이션, 감사 추적, 비용 추적. 이 중 어느 것도 프레임워크 기능일 필요가 없습니다. 그 모두는 sandbox와 같은 이유로 플러그인이 되고 싶어 합니다.

## 런타임에 플러그인 관리하기

슬래시 명령:

```
/plugin list
/plugin enable tool_guard
/plugin disable tool_guard
/plugin toggle tool_guard
```

플러그인은 에이전트 시작 시 한 번 로드됩니다. enable/disable은 리로드가 아니라 런타임 플래그입니다. 다시 활성화하면 매니저의 보류 로드 경로를 통해 `on_load()`가 다시 실행됩니다. 설정 변경은 여전히 재시작이 필요합니다.

## 플러그인 배포하기

패키지로 번들:

```yaml
# my-pack/kohaku.yaml
name: my-pack
plugins:
  - name: tool_guard
    module: my_pack.plugins.tool_guard
    class: ToolGuard
```

소비자는 자신의 크리처에서 이를 활성화합니다:

```yaml
plugins:
  - name: tool_guard
    type: package
    options: { deny_patterns: [...] }
```

[패키지](packages.md)를 참고하세요.

## 훅 순서

여러 플러그인이 같은 훅을 구현할 때:

- `pre_*` 훅은 등록 순서대로 실행되며, `None`이 아닌 값을 가장 먼저 반환한 것이 이깁니다.
- `post_*` 훅은 등록 순서대로 실행되며, 각각 이전 플러그인의 출력을 받습니다.
- 발사 후 망각 훅은 모두 실행됩니다(오류는 발생시키지 않고 로깅됩니다).

어떤 `pre_*` 훅에서든 `PluginBlockError`를 발생시키면 이후의 모든 플러그인에 대해 작업이 단락(short-circuit)됩니다.

## 플러그인 테스트하기

```python
from kohakuterrarium.testing.agent import TestAgentBuilder

env = (
    TestAgentBuilder()
    .with_llm_script(["[/bash]@@command=rm -rf /\n[bash/]", "Stopped."])
    .with_builtin_tools(["bash"])
    .with_plugin(ToolGuard(deny_patterns=["rm -rf /"]))
    .build()
)
await env.inject("cleanup")
assert any("Blocked" in act[1] for act in env.output.activities)
```

## 문제 해결

- **플러그인 클래스를 찾을 수 없음.** `class`를 확인하세요(`class_name`이 아니라 — 플러그인은 `class`를 사용합니다). 설정 로더는 둘 다 받지만, 패키지 매니페스트는 `class`를 사용합니다.
- **훅이 절대 발사되지 않음.** 훅 이름을 확인하세요. `pre_llm_call` vs `pre_tool_execute` 오타는 조용히 아무것도 하지 않습니다.
- **`PluginBlockError`를 발생시켰는데도 호출이 여전히 실행됨.** 오류가 `post_*` 훅에서 발생했습니다. 차단하려면 `pre_tool_execute`를 사용하세요.
- **순서에 민감한 스태킹이 오작동함.** `pre_*` 훅은 등록 순서대로 실행됩니다. 설정의 `plugins:` 목록을 재배열하세요.

## 함께 보기

- [examples/plugins/](../../examples/plugins/) — 훅 범주별 예시 하나씩.
- [커스텀 모듈](custom-modules.md) — 플러그인이 둘러싸는 모듈을 작성하기.
- [레퍼런스 / 플러그인 훅](../reference/plugin-hooks.md) — 모든 훅 시그니처.
- [개념 / plugin](../concepts/modules/plugin.md) — 설계 근거.
