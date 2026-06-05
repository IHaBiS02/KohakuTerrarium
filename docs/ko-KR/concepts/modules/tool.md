---
title: 도구
summary: LLM이 호출할 수 있는 이름 붙은 capability입니다. shell command, file edit, web search 등을 포함합니다.
tags:
  - concepts
  - module
  - tool
---

# 도구

## 무엇인가

**도구(tool)** 는 에이전트가 무언가를 *하는* 방법입니다. 컨트롤러에 등록된
실행 가능한 capability이며, LLM이 이름과 argument로 호출할 수 있습니다.

대부분의 사람에게 도구는 "LLM이 호출할 수 있는 함수"입니다: `bash`, `read`,
`write`, `grep`, `web_search`. 맞지만 완전하지는 않습니다. 도구는 다른
에이전트로 가는 message bus, state-machine handle, nested creature,
permission gate, 또는 이 모두를 한꺼번에 하는 것이 될 수도 있습니다.

## 왜 존재하는가

Chat bot은 입일 뿐입니다. 도구는 에이전트에게 손을 줍니다. 도구가 없으면
LLM은 말만 할 수 있습니다. 도구가 있으면 세계에서 임의의 일을 할 수 있습니다.

프레임워크의 일은 도구 실행을 *쓰기에도 싸고 쓰기에도 편하게* 만드는 것입니다:
streaming-aware dispatch, parallel execution, context propagation,
background job, typed metadata. 기존 에이전트 제품은 모두 그 일부를 다시
구현합니다. 기반에 한 번 넣으면 그 순환을 멈출 수 있습니다.

## 어떻게 정의하는가

도구는 다음을 구현합니다:

- **name**과 짧은 설명(system prompt에 자동 삽입)
- **args schema**(`parameters`), JSON-Schema-compatible
- async **`execute(args, context)` → `ToolResult`**
- **execution mode**: `direct`, `background`, 또는 `stateful`
- optional **full documentation**(`get_full_documentation()`), `info`
  framework command로 온디맨드 로드
- optional **prompt contribution** — aggregated system prompt에 한 번 삽입되는 짧은 hint 문단
- optional **concurrency metadata** — 이 도구가 다른 mutating tool과 병렬 실행해도 안전한지

이제 도구에는 큰 두 family가 있습니다:

- **Runner-executed tools** — 일반적인 경우입니다. executor가 실제로 도구의
  Python 구현을 호출합니다.
- **Provider-native tools** — provider가 capability를 직접 수행합니다.
  도구는 여전히 registry와 prompt에 나타나지만 executor가 실행해서는 안 됩니다.
  대신 LLM provider가 이를 자기 wire-format tool declaration으로 변환하고
  structured content를 반환합니다. Codex의 `image_gen`이 제공되는 예입니다.

Execution mode:

- **Direct** — 같은 turn 안에서 tool을 await하고, 결과를 `tool_complete` event로
  다시 feed합니다.
- **Background** — submit하고 release합니다. 결과는 나중 event로 도착합니다.
- **Stateful** — multi-turn interaction. agent가 반응할 수 있는 intermediate
  result를 yield하는 generator-like tool입니다.

Parallelism은 execution mode와 분리되어 있습니다. 여러 direct tool도 같은
turn에서 시작될 수 있습니다. concurrency-safe로 표시된 도구는 완전히 병렬로
실행됩니다. unsafe로 표시된 도구는 destructive file 또는 shell operation이
race하지 않도록 하나의 shared lock 뒤에서 serialize됩니다.

## 어떻게 구현하는가

도구는 `Registry`(`core/registry.py`)에 등록됩니다. 컨트롤러의 stream parser는
tool block이 닫히는 순간 감지하고 즉시 `Executor.submit_from_event(...)`를
호출합니다. executor는 `asyncio.Task`를 만들고, 여러 도구는 병렬로 실행됩니다.

Native tool-calling mode에서는 provider도 등록된 각 도구의 structured schema를
받습니다. Provider-native tool은 executor execution에서 걸러지고, 대신 native
capability로 provider에 전달됩니다.

각 도구 실행은 다음을 담은 `ToolContext`를 받습니다:

- 크리처의 working directory,
- session(scratchpad, private channel),
- environment(shared channel, 있다면),
- file guard(read-before-write, path safety),
- file-read-state(dedup용),
- agent name,
- job store(`wait` / `read_job` framework command가 tool job을 찾을 수 있게).

내장 도구에는 shell(`bash`), Python(`python`), file ops(`read`, `write`,
`edit`, `multi_edit`), search(`glob`, `grep`, `tree`), JSON(`json_read`,
`json_write`), web(`web_fetch`, `web_search`), communication(`send_message`),
memory(`scratchpad`, `search_memory`), introspection(`info`, `stop_task`),
provider-native media(지원 provider의 `image_gen`), graph management
(`group_add_node`, `group_channel`, `group_wire`, …; privileged node에만 등록)
등이 있습니다.

## 따라서 할 수 있는 것

- **Message bus로서의 도구.** `send_message`는 channel에 씁니다. 다른 크리처의
  `ChannelTrigger`가 그것을 읽습니다. 두 도구 + trigger 하나로 새 primitive
  없이 group-chat pattern을 재현합니다.
- **State handle로서의 도구.** `scratchpad` tool은 전형적인 KV API입니다.
  협력하는 도구들은 그것을 통해 rendezvous할 수 있습니다.
- **Trigger를 설치하는 도구.** Universal trigger class(`TimerTrigger`,
  `ChannelTrigger`, `SchedulerTrigger` 기본값)는 자기 도구로 노출될 수 있습니다.
  `tools:` 아래 `type: trigger`로 나열하면 `add_timer` / `watch_channel` /
  `add_schedule`이 tool list에 나타나며, 호출하면 live `TriggerManager`에
  trigger를 설치합니다. `group_add_node`는 caller의 graph에 새 creature를 spawn합니다.
- **내장 guidance가 있는 도구.** 도구는 모델이 안전하고 효과적으로 사용하도록
  짧은 prompt section을 제공할 수 있습니다. 이 hint는 tool list와 framework
  hint 사이에 결정적으로 집계됩니다.
- **Provider capability인 도구.** 도구가 모델에는 실제이지만 runtime에는 virtual일
  수 있습니다. `image_gen`은 도구처럼 등록되지만 Codex가 이미지 생성을 직접
  수행하고 framework는 반환된 artifact를 session에 persist합니다.
- **서브에이전트를 감싸는 도구.** 모든 서브에이전트 invocation은 tool-shaped입니다.
  LLM이 이름과 argument로 호출하기 때문입니다.
- **에이전트를 실행하는 도구.** 도구는 plain Python이므로 안에 agent를 담을 수
  있습니다. 예를 들어 실제 action을 dispatch하기 전에 argument를 작은 judging
  agent로 검토하는 guard tool입니다. [patterns](../patterns.md)를 보세요.

## 경계에 갇히지 마세요

도구는 "pure"할 필요가 없습니다. state를 mutate하고, long-running work를
시작하고, 다른 크리처와 coordinate하고, 전체 terrarium을 orchestrate할 수
있습니다. obvious할 필요도 없습니다. 세션을 "ready for compaction"으로 표시하는
것뿐인 도구도 정당합니다. 추상화는 "LLM이 호출할 수 있는 것"입니다. 그 호출
뒤에서 무슨 일이 일어나는지 프레임워크는 단속하지 않습니다.

## See also

- [impl-notes/stream-parser](../impl-notes/stream-parser.md) — 도구가 LLM보다 먼저 시작되는 이유.
- [Sub-agent](sub-agent.md) — "도구이기도 한" sibling.
- [Channel](channel.md) — tool-as-message-bus의 다른 절반.
- [Patterns](../patterns.md) — 도구의 의외의 사용법.
- [reference/builtins.md — Tools](../../reference/builtins.md) — 전체 catalogue.
