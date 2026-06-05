---
title: 플러그인
summary: 모듈을 포크하지 않고 모듈 사이의 연결을 수정하는 코드 — 프롬프트 플러그인과 수명 주기 플러그인.
tags:
  - concepts
  - module
  - plugin
---

# 플러그인

## 무엇인가

**플러그인(plugin)** 은 모듈 자체가 아니라 *모듈 사이의 연결* 을 수정합니다. 모듈이 블록이라면, 플러그인은 그 이음새(seam)에서 실행되는 것입니다.

두 가지 종류가 있으며, 각각 서로 다른 문제를 해결합니다.

- **프롬프트 플러그인** 은 컨트롤러(controller)가 시스템 프롬프트를 빌드할 때 거기에 콘텐츠를 기여합니다.
- **수명 주기(lifecycle) 플러그인** 은 런타임 이벤트에 훅(hook)합니다 — LLM 호출 전/후, 도구 디스패치/실행 전/후, 서브에이전트(sub-agent) 스폰 전/후, 그리고 컴팩션이나 인터럽트 같은 수명 주기 체크포인트에서.

이 둘을 합치면, 플러그인은 *어떤 모듈도 포크하지 않고* 동작을 추가하는 주된 방법입니다.

## 왜 존재하는가

유용한 에이전트 동작 대부분은 새로운 도구도 아니고 새로운 LLM도 아닙니다 — 그 둘 사이에서 실행되는 규칙입니다. 예를 들면:

- "모든 bash 호출 전에, 안전 정책에 비추어 검사한다."
- "모든 LLM 호출 후에, 과금을 위해 토큰을 센다."
- "모든 LLM 호출 전에, 관련된 과거 이벤트를 검색해 메시지에 주입한다."
- "시스템 프롬프트 앞에 항상 프로젝트별 지시 섹션을 덧붙인다."

이 각각은 모듈을 서브클래싱해서 할 수도 있습니다. 그러나 그 방식은 침습적이고 취약합니다 — 포크를 하면, 업스트림에서 누군가 변경을 내놓고, 그러면 리베이스를 해야 합니다. 플러그인은 블록을 건드리지 않고 이음새에 훅할 수 있게 해 줍니다.

## 어떻게 정의하는가

### 프롬프트 플러그인

다음을 갖춘 `BasePlugin` 서브클래스입니다:

- `name`과 `priority`(낮을수록 프롬프트에서 더 앞),
- 프롬프트 텍스트의 한 섹션을 반환하는(또는 아무것도 기여하지 않으려면 `None`을 반환하는) `get_content(context) → str | None`.

집계기(`prompt/aggregator.py`)는 등록된 플러그인을 우선순위로 정렬하고 그 출력을 최종 시스템 프롬프트로 이어 붙입니다.

내장 요소: `ToolListPlugin`(자동 도구 인덱스), `FrameworkHintsPlugin`(도구를 호출하는 방법 / `##commands##` 사용법), `EnvInfoPlugin`(작업 디렉터리, 날짜, 플랫폼), `ProjectInstructionsPlugin`(`CLAUDE.md` / `.claude/rules.md` 로드).

### 수명 주기 플러그인

다음 훅 중 아무것이나 갖춘 `BasePlugin` 서브클래스입니다:

- `on_load(context)`, `on_unload()`
- `should_apply(context) -> bool` 또는 선언적 `applies_to = {agent_names, model_patterns}`
- 커스텀 `##command##` 핸들러를 위한 `contribute_commands()`
- 끼워 넣을 수 있는 정지 조건을 위한 `contribute_termination_check()`
- `pre_llm_call(messages, **kwargs) → list[dict] | None`
- `post_llm_call(messages, response, usage, **kwargs) → str | None`
- `pre_tool_dispatch(call, context) → ToolCallEvent | None`
- `pre_tool_execute(args, **kwargs) → dict | None`
- `post_tool_execute(result, **kwargs) → ToolResult | None`
- `pre_subagent_run(task, **kwargs) → str | None`
- `post_subagent_run(result, **kwargs) → Any | None`
- `on_agent_start`, `on_agent_stop`, `on_event`, `on_interrupt`, `on_task_promoted`, `on_compact_start`, `on_compact_end` 같은 발사 후 망각(fire-and-forget) 콜백.

`pre_*` 훅은 `PluginBlockError("message")`를 발생시켜 작업을 중단할 수 있습니다 — 그 메시지가 도구 결과가 되거나 차단된 `tool_complete` 이벤트가 됩니다. `post_llm_call` 재작성은 특별합니다. 플러그인이 최종 어시스턴트 텍스트를 변경하면, 런타임은 `assistant_message_edited` 액티비티 마커를 발행하여 UI가 텍스트가 생성 후 수정되었음을 보여 줄 수 있게 합니다.

## 어떻게 구현하는가

`PluginManager`는 각 훅 호출 전에 enable/disable 상태와 `should_apply(context)`로 플러그인을 필터링합니다. `bootstrap/plugins.py`는 에이전트 시작 시 설정에 선언된 플러그인을 로드합니다. 패키지에 선언된 플러그인은 `kohaku.yaml`을 통해 발견할 수 있습니다.

훅 표면과 나란히 두 개의 새로운 확장 지점이 있습니다:

- **컨트롤러 명령.** 플러그인과 패키지는 컨트롤러 네임스페이스에 커스텀 `##name##` 명령을 등록할 수 있습니다.
- **종료 투표자.** 플러그인은 `TerminationContext`를 받는 체커를 기여할 수 있습니다. 어느 체커든 실행을 멈출 수 있습니다.

## 그래서 무엇을 할 수 있는가

- **안전 가드.** 위험한 명령을 거부하는 `pre_tool_execute` 플러그인.
- **토큰 회계.** 토큰을 세어 외부 스토어에 기록하는 `post_llm_call`.
- **매끄러운 메모리.** 과거 이벤트에 대해 임베딩 조회를 실행하고 관련 컨텍스트를 앞에 덧붙이는 `pre_llm_call` — 본질적으로 도구 호출 없이 세션 기록에 대한 RAG입니다.
- **스마트 가드.** 작은 *중첩 에이전트* 를 실행하여 그 동작이 허용 가능한지 판단하는 `pre_tool_execute` 플러그인. 플러그인은 Python이고 에이전트도 Python이므로, 이것은 합법입니다. [patterns](../patterns.md)를 참고하세요.
- **프롬프트 컴포지션.** 스크래치패드 상태나 세션 메타데이터에서 파생한 동적 지시를 주입하는 프롬프트 플러그인.

## 한계에 갇히지 마세요

플러그인은 선택 사항입니다. 플러그인이 없는 크리처(creature)도 잘 동작합니다. 하지만 "루프 어디에서나 새로운 종류의 동작이 필요하다"는 생각이 든다면, 그 답은 거의 항상 새 모듈이 아니라 플러그인입니다.

## 함께 보기

- [컨트롤러](controller.md) — 훅이 발사되는 곳.
- [프롬프트 집계](../impl-notes/prompt-aggregation.md) — 프롬프트 플러그인이 어떻게 끼워지는가.
- [패턴 — 스마트 가드, 매끄러운 메모리](../patterns.md) — 플러그인 안의 에이전트.
- [reference/plugin-hooks.md](../../reference/plugin-hooks.md) — 모든 훅 시그니처.
