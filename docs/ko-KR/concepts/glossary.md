---
title: 용어집
summary: 문서 전체에서 쓰는 어휘를 평이하게 정의합니다.
tags:
  - concepts
  - glossary
  - reference
---

# 용어집

KohakuTerrarium이 사용하는 어휘의 평이한 정의입니다. 문서 중간에서 어떤 단어가
막히면 이 페이지를 찾아보세요. 각 항목은 전체 개념 문서로 이어집니다.

## Creature

자기완결적인 에이전트입니다. KohakuTerrarium의 first-class abstraction입니다.
크리처는 controller, tools, triggers, 보통 sub-agents, input, output, session,
optional plugin을 가집니다. standalone으로 실행되거나 terrarium 안에서 실행됩니다.
전체 설명: [what is an agent](foundations/what-is-an-agent.md).

## Controller

크리처 안의 reasoning loop입니다. queue에서 event를 꺼내고, LLM에 응답을 요청하고,
돌아온 tool/sub-agent call을 dispatch하고, 결과를 새 event로 feed하고, loop할지
결정합니다. "두뇌"가 아닙니다. 두뇌는 LLM이고, controller는 LLM이 시간에 걸쳐
행동하게 만드는 loop입니다. 전체 설명: [controller](modules/controller.md).

## Input

외부 세계가 사용자 메시지를 크리처에 넘기는 방식입니다. 실제로는 `user_input`이라고
label된 특정 trigger입니다. 내장 input에는 CLI, TUI, `none`이 있고, audio/ASR은
opt-in custom module로 제공합니다. 전체 설명: [input](modules/input.md).

## Trigger

명시적 사용자 입력 없이 controller를 깨우는 모든 것입니다. timer, idle detector,
webhook, channel listener, monitor condition이 여기에 들어갑니다. 각 trigger는
`TriggerEvent`를 크리처의 event queue에 push합니다. 전체 설명: [trigger](modules/trigger.md).

## Output

크리처가 자기 세계에 응답하는 방식입니다. router는 controller가 emit하는 text chunk,
tool activity, token usage 등을 받아 stdout, TTS, Discord, file 같은 sink로 fan-out합니다.
전체 설명: [output](modules/output.md).

## Tool

LLM이 argument와 함께 호출할 수 있는 이름 붙은 capability입니다. shell command,
file edit, web search 같은 것이 대표적입니다. message bus, state handle, nested agent
역할을 할 수도 있습니다. 전체 설명: [tool](modules/tool.md).

## Sub-agent

parent가 bounded task를 위해 spawn하는 nested creature입니다. 자체 context와 보통
parent tool의 subset을 갖습니다. LLM 관점에서는 sub-agent 호출도 tool 호출처럼 보입니다.
전체 설명: [sub-agent](modules/sub-agent.md).

## TriggerEvent

외부 signal이 들어오는 단일 envelope입니다. user input, timer fire, tool completion,
channel message, sub-agent output은 모두 `TriggerEvent(type=..., content=..., ...)`가
됩니다. envelope이 하나라 code path도 하나입니다. 전체 설명:
[composing an agent](foundations/composing-an-agent.md).

## Channel

이름 붙은 broadcast pipe입니다. subscriber는 send된 모든 message를 받습니다.
channel은 크리처의 private session 또는 graph의 shared environment에 삽니다.
cross-creature communication은 `send_message` tool + `ChannelTrigger`로 동작합니다.
전체 설명: [channel](modules/channel.md).

## Output wiring

크리처의 turn-end output을 framework level에서 routing하는 설정입니다.
`output_wiring:`으로 선언하며, 매 turn 끝에 framework가 listed target의 event queue로
`creature_output` `TriggerEvent`를 emit합니다. deterministic pipeline edge에 사용하고,
conditional / broadcast / observation traffic에는 channel을 유지하세요. 전체 설명:
[terrariums guide — output wiring](../guides/terrariums.md#output-wiring).

## creature_output (event type)

각 `output_wiring` entry에 대해 framework가 turn-end에 emit하는 `TriggerEvent` type입니다.
context에는 `source`, `target`, `with_content`, `source_event_type`, per-source-creature
`turn_index`가 들어갑니다. receiving creature의 plugin은 일반 `on_event` hook으로 봅니다.

## Session

크리처별 **private** state입니다. scratchpad, private channel, TUI reference,
running job store를 포함하며 `.kohakutr` file로 serialise됩니다. creature instance마다
session이 하나입니다. 전체 설명: [session and environment](modules/session-and-environment.md).

## Environment

테라리움 전체에서 공유되는 state입니다. shared channel registry와 optional shared context
dict를 포함합니다. 크리처는 기본적으로 private이고, 명시적으로 listen한 shared channel만 봅니다.
전체 설명: [session and environment](modules/session-and-environment.md).

## Scratchpad

크리처 session 안의 key-value store입니다. turn을 넘어 유지되고 `scratchpad` tool로
읽고 쓸 수 있습니다. working memory나 협력하는 tool 사이 rendezvous로 유용합니다.

## Plugin

module을 fork하는 대신 *module 사이 연결*을 바꾸는 code입니다. 두 종류가 있습니다:
system prompt에 content를 더하는 **prompt plugin**, `pre_llm_call`,
`post_tool_execute` 등에 hook하는 **lifecycle plugin**. `pre_*` hook은
`PluginBlockError`로 operation을 abort할 수 있습니다. 전체 설명: [plugin](modules/plugin.md).

## Skill mode

`skill_mode: dynamic | static` 설정 knob입니다. full tool documentation을 system prompt에
처음부터 넣을지(`static`, 큼), name + one-liner만 넣고 `info` framework command로
필요할 때 확장할지(`dynamic`, 작음)를 고릅니다. 순수 trade-off이며 다른 동작은
바뀌지 않습니다. 전체 설명: [prompt aggregation](impl-notes/prompt-aggregation.md).

## Framework commands

LLM이 mid-turn에 framework와 대화하기 위해 emit하는 inline directive입니다. full tool
round-trip이 없습니다. tool call과 **같은 syntax family**를 사용합니다(bracket, XML,
native 등 크리처의 `tool_format`에 따름). "command"라는 말은 syntax가 아니라 intent,
즉 도구 실행이 아니라 framework와 대화한다는 뜻입니다.

기본 bracket format:

- `[/info]tool_or_subagent_name[info/]` — tool 또는 sub-agent 문서를 on demand로 로드합니다.
- `[/read_job]job_id[read_job/]` — 실행 중이거나 완료된 background job의 output을 읽습니다(`--lines N`, `--offset M` 지원).
- `[/jobs][jobs/]` — 현재 실행 중인 background job을 ID와 함께 list합니다.
- `[/wait]job_id[wait/]` — background job이 끝날 때까지 현재 turn을 block합니다.

command name은 tool name과 namespace를 공유합니다. "read job output" command가
`read_job`인 이유는 `read` file-reader tool과 충돌하지 않게 하기 위해서입니다.

## Studio

[terrarium](#terrarium) engine 위의 management layer입니다.
Python class(`kohakuterrarium.Studio`)이며 `catalog`, `identity`, `sessions`,
`persistence`, `editors`, `attach` 여섯 namespace를 노출합니다. package discovery,
LLM profile과 API key, active session lifecycle, saved-session resume / fork / export,
workspace creature/module CRUD, attach-policy advertisement처럼 모든 UI와 automation이
다시 구현하기 쉬운 관심사를 담당합니다. web dashboard, desktop app, `kt` CLI,
사용자 Python code는 모두 Studio에 delegate합니다. Studio는 UI가 아닙니다. dashboard는
그 위의 adapter 중 하나입니다. 전체 설명: [studio](studio.md).

## Terrarium

process 안의 모든 running creature를 host하는 runtime engine입니다. standalone agent는
engine 안의 1-creature [graph](#graph)이고, multi-creature team은 channel로 연결된
graph입니다. engine은 creature CRUD, channel CRUD, output wiring, [hot-plug](#hot-plug),
graph change에 따르는 topology + session bookkeeping을 소유합니다
([auto-split / auto-merge](#auto-split--auto-merge)). LLM을 실행하지 않고 reasoning loop도
없습니다. 그것은 creature 안에 있습니다. engine이 결정하는 것은 구조입니다:
어떤 creature가 connected component를 공유하는지, 어느 store가 어느 graph를
뒷받침하는지, turn-end output이 어디로 가는지입니다. 전체 설명:
[terrarium](multi-agent/terrarium.md).

## Recipe

fresh [terrarium](#terrarium) engine에 특정 multi-creature setup을 채우는 YAML config입니다.
engine 자체는 항상 존재하고, recipe는 "이 creature를 추가하고, 이 channel을 선언하고,
이 edge를 wire하고, 필요하면 하나를 [root](#root)로 promote하라"는 sequence입니다.
resume에서 recipe는 source of truth입니다. saved multi-creature session을 다시 열 때
engine은 live graph snapshot이 아니라 session metadata에 저장된 recipe path에서 topology를
재구성합니다.

## Graph

[terrarium](#terrarium) engine 안의 connected component입니다. 최소 하나의 channel path를
공유하는 creature set입니다. 서로 관련 없는 두 크리처는 두 graph에 살고, channel을
그으면 graph가 merge됩니다(session history도 union). 마지막 channel을 제거하면 graph가
split됩니다(history는 양쪽에 copy). graph는 session의 단위입니다. 같은 graph의 크리처는
같은 `.kohakutr` file을 봅니다. 전체 설명: [terrarium](multi-agent/terrarium.md).

## Root

`terrarium.yaml`의 recipe keyword(`root:`)입니다. 사용자를 대표하는
[privileged node](#privileged-node)가 graph에서 어느 node인지 지정합니다. recipe loader는
이를 privileged로 표시하고, 다른 모든 크리처가 보내는 `report_to_root` channel을 열고,
root가 모든 channel을 listen하게 하며, user-facing surface로 mount합니다. runtime type이
따로 있는 것은 아닙니다. 표준 wiring을 가진 privileged node입니다. 전체 설명:
[privileged node](multi-agent/privileged-node.md).

## Privileged node

자기가 속한 [graph](#graph)를 바꾸는 [group tools](#group-tools)를 부여받은 크리처입니다.
다른 크리처를 spawn/remove하고, channel을 draw/delete하고, member를 start/stop할 수 있습니다.
`root:` node는 기본적으로 privileged입니다. recipe member도 `privileged: true`로 표시할 수 있고,
engine은 creature add 시 `is_privileged=True`를 받습니다. `group_add_node`로 spawn된 worker는
기본적으로 privileged가 아닙니다. privilege는 underlying config가 아니라 runtime creature
handle의 property입니다. 전체 설명: [privileged node](multi-agent/privileged-node.md).

## Group tools

graph 안에서 [graph](#graph)를 mutate하거나 inspect하는 내장 도구 set입니다:
`group_add_node`, `group_remove_node`, `group_start_node`, `group_stop_node`,
`group_channel`, `group_wire`, `group_status`, `group_send`. [privileged node](#privileged-node)에만
등록됩니다. 이들은 LLM-driven privileged node가 mid-run에 team을 진화시키는 runtime
"graph editor"를 형성합니다. 모든 change는 `EngineEvent`를 emit해 observer와 runtime prompt가
sync를 유지합니다. 전체 설명: [builtins reference](../reference/builtins.md).

## Hot-plug

running [terrarium](#terrarium)에 restart 없이 creature, channel, wiring edge를 추가하거나
제거하는 것입니다. engine은 새 조각의 trigger injection과 persistence attachment,
제거된 조각의 trigger teardown과 필요한 [auto-split](#auto-split--auto-merge)을 처리합니다.
`Terrarium.add_creature`, `connect`, `disconnect`로 imperative하게 사용할 수 있고,
privileged node가 호출하는 [group tools](#group-tools)로도 사용할 수 있습니다.

## Auto-split / auto-merge

connectivity에 영향을 주는 topology change에 대한 engine의 반응입니다. `connect`가 두
graph를 가로지르면 engine은 graph를 merge합니다. environment를 union하고, 두 session store를
lineage metadata와 함께 하나의 merged store로 복사합니다. `disconnect`나 creature/channel
removal이 두 절반 사이 유일한 path를 끊으면 graph를 split합니다. side마다 fresh environment를
할당하고, channel trigger를 새 env에 re-inject하고, session store를 양쪽에 duplicate합니다.
모든 bookkeeping은 자동이며 observer는 `EngineEvent`에서 새 graph id를 봅니다.

## Package

`kohaku.yaml` manifest로 설명되는 installable directory입니다. creature, terrarium,
custom tool, plugin, LLM preset, Python dependency를 담을 수 있습니다.
`kt install`로 `~/.kohakuterrarium/packages/` 아래 설치되며, config와 CLI에서는
`@<pkg>/<path>` syntax로 참조됩니다. 전체 설명: [packages guide](../guides/packages.md).

## kt-biome

유용한 creature, terrarium, plugin을 담은 공식 out-of-the-box pack입니다. core framework의
일부가 아니라 showcase + starting point입니다.
[github.com/Kohaku-Lab/kt-biome](https://github.com/Kohaku-Lab/kt-biome)를 보세요.

## Compose algebra

Python에서 agent를 pipeline으로 엮는 작은 operator set입니다: `>>` sequence,
`&` parallel, `|` fallback, `*N` retry, `.iterate` async loop. agent가 first-class
async Python value라는 사실 위의 ergonomic sugar입니다. 전체 설명:
[composition algebra](python-native/composition-algebra.md).

## MCP

Model Context Protocol입니다. LLM에 tool을 노출하는 외부 protocol입니다.
KohakuTerrarium은 stdio, streamable HTTP, legacy HTTP/SSE로 MCP server에 연결하고,
도구를 발견한 뒤 `mcp_call`, `mcp_list` 같은 meta-tool을 통해 LLM에 노출합니다.
전체 설명: [mcp guide](../guides/mcp.md).

## Compaction

context가 가득 차기 시작할 때 오래된 conversation turn을 요약하는 background process입니다.
non-blocking입니다. summariser가 일하는 동안 controller는 계속 실행되고, swap은 turn 사이에
atomic하게 일어납니다. 전체 설명:
[non-blocking compaction](impl-notes/non-blocking-compaction.md).

## Laboratory (Lab)

Studio와 Terrarium 사이의 network layer입니다. 한 host가 remote worker의 creature를
조정하게 합니다. WebSocket 기반이며 file blob과 session event를 raw로 실을 수 있는 custom
binary envelope을 사용합니다. Studio와 Terrarium은 Lab이 있다는 사실을 눈치채지 않도록
설계되어 있습니다. 전체 설명: [laboratory](laboratory.md).

## Host

`kt serve --mode lab-host`를 실행하는 process입니다. Studio와 Lab server side인 HostEngine을
소유합니다. lab-host mode에서는 기본적으로 **creature를 실행하지 않습니다**(recipe가
coordination engine을 사용할 수는 있습니다).

## Worker

`kt lab-client`를 실행하는 process입니다. creature를 host하고 Lab adapter를 통해 host에
노출합니다. 자체 filesystem, 자체 config directory, 가능하면 자체 credential store를 갖습니다.

## Node

host 또는 worker, 즉 Lab protocol을 말하는 모든 process입니다. `node_id`로 address되며,
host는 `_host`, client는 `--name`입니다.

## Adapter

하나 이상의 APP namespace를 처리하도록 node에 등록된 class입니다. 모든 Lab feature의 worker
side는 adapter입니다: `TerrariumRuntimeAdapter`(engine ops),
`TerrariumSessionAdapter`(history + resume), `TerrariumFilesAdapter`(file IO),
`StudioIdentityAdapter`(per-node credential) 등입니다.

## Cluster

하나의 logical multi-creature graph를 이루는 cross-node-connected graph set입니다.
`MultiNodeTerrariumService._cluster_links`에서 추적합니다. listing, history, chat, resume은
모두 사용자 관점에서 cluster를 하나의 session으로 fold합니다.

## Mirror

worker session file의 host-side replica입니다. worker의 `SessionEventTee`가
`terrarium.session.sync` APP namespace로 meta + event를 push하고, host의
`SessionMirrorWriter`가 씁니다. 모든 Studio read API는 mirror에서 제공합니다.

## See also

- [Concepts index](README.md) — 전체 section map.
- [What is an agent](foundations/what-is-an-agent.md) — 대부분의 용어를 함께 소개하는 더 깊은 이야기.
- [Boundaries](boundaries.md) — 위의 것들을 언제 optional로 다뤄도 되는지.
