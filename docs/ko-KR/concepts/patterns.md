---
title: 패턴
summary: 기존 모듈을 조합하면 자연스럽게 나오는 recipe들 — group chat, smart guard, adaptive watcher, output wiring입니다.
tags:
  - concepts
  - patterns
---

# 패턴

이 페이지의 어떤 패턴도 새 프레임워크 기능을 요구하지 않습니다. 이미 존재하는
모듈들을 조합하면 자연스럽게 나옵니다. 각각은 여섯 모듈, channel, plugin,
Python-native substrate에서 오늘 만들 수 있는 형태입니다.

이 페이지를 catalogue로 쓰거나, 추상화를 작게 유지할 가치가 있었다는 증거로 보세요.

## 1. 도구 + 트리거를 통한 group chat

**형태.** 한 크리처에는 `send_message` 도구가 있습니다. 다른 크리처에는 같은 channel
name을 listen하는 `ChannelTrigger`가 있습니다. 첫 번째가 보내면 두 번째는
`channel_message` event로 wake up합니다.

**왜 동작하는가.** Channel은 named queue일 뿐입니다. 도구가 쓰고, trigger가 읽습니다.
두 모듈은 서로를 알지 못합니다.

**사용할 때.** `terrarium.yaml` machinery를 가져오지 않고 horizontal multi-agent를
원할 때, 또는 sender의 emit decision이 조건부일 때(approve vs. revise, keep vs. discard).

**Minimal config.**

```yaml
# creature_a
tools:
  - name: send_message

# creature_b
triggers:
  - type: channel
    options:
      channel: chat
```

## 1b. Output wiring을 통한 deterministic pipeline edge

**형태.** 크리처가 config에 `output_wiring:`을 선언하고 target creature를 하나 이상
이름으로 지정합니다. 매 turn-end마다 framework는 크리처의 final-round assistant text
(또는 `with_content: false`라면 lifecycle ping만)를 담은 `creature_output`
`TriggerEvent`를 target event queue에 emit합니다.

**왜 동작하는가.** Wiring은 framework level에 있습니다. sender의 tool call도,
receiver의 trigger subscription도, 중간 channel도 없습니다. target은 user input,
timer fire, channel message와 같은 `agent._process_event` path로 event를 봅니다.

**사용할 때.** pipeline edge가 deterministic일 때 — "A가 turn을 끝낼 때마다 B가
output을 받는다." Reviewer / navigator role처럼 content에 따라 branch하는 analyzer
decision은 pattern 1(channel)에 남겨두세요. wiring은 조건부 fire를 하지 못합니다.

**Minimal config.**

```yaml
# terrarium.yaml creature block
- name: coder
  base_config: "@kt-biome/creatures/swe"
  output_wiring:
    - runner                              # shorthand
    - { to: root, with_content: false }   # lifecycle ping
```

**대비.** Channel은 LLM이 send를 기억해야 합니다. Wiring은 LLM이 무엇을 하든 fire합니다.
둘은 하나의 terrarium 안에서 자유롭게 공존합니다. kt-biome의 `auto_research`는
ratchet edge(ideator → coder → runner → analyzer)에 wiring을 쓰고, analyzer의
keep-vs-discard decision과 team-chat status에는 channel을 씁니다.

## 2. Agent-in-plugin을 통한 smart guard

**형태.** lifecycle plugin이 `pre_tool_execute`를 hook합니다. 구현은 제안된 tool call을
검토하는 작은 nested `Agent`를 실행하고 `allow` / `deny` / `rewrite`를 반환합니다.
plugin은 그에 따라 rewritten args를 반환하거나 `PluginBlockError`를 raise합니다.

**왜 동작하는가.** Plugin은 Python이고 agent도 Python입니다. plugin은 다른 async
function을 호출하듯 agent를 호출할 수 있습니다.

**사용할 때.** policy-based gating이 필요하지만 static rule로는 너무 복잡하고,
one-size solution으로는 너무 domain-specific일 때.

## 3. Agent-in-plugin을 통한 seamless memory

**형태.** `pre_llm_call` plugin이 작은 retrieval agent를 실행합니다. retrieval agent는
현재 context와 관련된 event를 session store(또는 external vector DB)에서 검색하고,
hit를 요약한 뒤 system message로 prepend합니다. 외부 크리처의 prompt는 tool call 없이
조용히 더 풍부해집니다.

**왜 동작하는가.** 크리처가 "지금 retrieval해야 하나?"를 결정할 필요가 없습니다.
plugin이 항상 수행하고, LLM은 매 turn 결과를 봅니다.

**사용할 때.** RAG-style memory가 유용하지만 main agent가 그 일에 tool budget을 쓰게
하고 싶지 않을 때.

## 4. Agent-in-trigger를 통한 adaptive watcher

**형태.** `fire()` body가 timer마다 작은 judging agent를 실행하는 custom trigger입니다.
agent는 현재 world state를 검사하고 `fire / don't fire` decision을 반환합니다.
fire하면 event가 외부 크리처로 갑니다.

**왜 동작하는가.** Trigger는 event의 async generator일 뿐입니다. generator가 무엇을
볼지는 여러분에게 달려 있고, "embedded mini-agent"는 합법적인 선택지입니다.

**사용할 때.** 고정 interval은 너무 거칠고, 고정 rule은 너무 brittle하지만,
tick마다 full LLM turn을 지불할 수 있을 때.

## 5. Silent controller + external sub-agent

**형태.** 크리처의 컨트롤러가 user-facing text를 만들지 않습니다. tool call과 final
sub-agent dispatch만 만듭니다. 서브에이전트는 `output_to: external`로 설정되어,
parent가 보이지 않는 동안 *그* text가 사용자에게 stream됩니다.

**왜 동작하는가.** Output routing은 서브에이전트 stream을 컨트롤러 stream과 peer로
취급합니다. 사용자가 어느 것을 볼지 선택할 수 있습니다.

**사용할 때.** orchestrator는 뒤에 두고, 전문 voice(persona, formatting, constraint)가
user-facing이 되기를 원할 때. kt-biome chat creature 다수가 이렇게 동작합니다.

## 6. Tool-as-state-bus

**형태.** terrarium 안에서 협력하는 두 크리처가 shared environment의 scratchpad-like
channel을 rendezvous로 사용합니다. 하나가 `tasks_done: 3` record를 쓰고 다른 하나가
poll합니다. 또는 shared session key를 통해 `scratchpad` tool을 사용합니다.

**왜 동작하는가.** Session과 environment에는 이미 KV storage가 있습니다. 도구가 이를
LLM에 노출합니다.

**사용할 때.** message-passing protocol을 강제하지 않고 coarse-grained coordination이
필요할 때.

## 7. Mixed-axis multi-agent

**형태.** root 또는 creature 자체가 내부적으로 sub-agent를 사용하는 terrarium입니다.
top level에서는 horizontal, 각 creature 안에서는 vertical입니다.

**왜 동작하는가.** Sub-agent와 terrarium은 orthogonal합니다. 프레임워크는 둘을 함께
쓰는 것을 금지하지 않습니다.

**사용할 때.** team에는 role이 있고, 일부 role은 별도 크리처로 보일 필요 없는 내부
decomposition(plan → implement → review)에서 이득을 볼 때.

## 8. Framework command를 통한 inline control

**형태.** turn 안에서 컨트롤러가 프레임워크와 대화하는 작은 inline directive를 emit합니다.
`info` command는 tool의 full docs를 on demand로 로드하고, `read_job`은 실행 중인
background tool의 partial output을 읽고, `jobs`는 pending work를 list하고,
`wait`는 stateful sub-agent를 기다립니다. 이것들은 inline으로 실행되며 새 LLM
round-trip이 없습니다.

문법은 크리처의 `tool_format`에 따릅니다. 기본 bracket form에서 command call은
`[/info]tool_name[info/]`처럼 보입니다.

**왜 동작하는가.** Framework command는 parser-level affordance이지 도구가 아닙니다.
호출 비용이 없습니다.

**사용할 때.** 도구 slot을 쓰지 않고 LLM이 mid-turn에 자기 state를 검사하길 원할 때.

## 닫힌 집합이 아닙니다

이 페이지의 요점은 pattern 자체가 아닙니다. 작고 composable한 module이 hard-code하지
않아도 되는 유용한 shape를 만든다는 점입니다. 여기에 가까운 pattern이 있다면, 필요한
tweak도 같은 building block 안에 들어갈 가능성이 큽니다. 새 pattern을 만들었다면
이 파일에 PR을 열어 주세요.

## See also

- [Agent as a Python object](python-native/agent-as-python-object.md)
  — 2–4번을 가능하게 하는 속성.
- [Tool](modules/tool.md), [Trigger](modules/trigger.md),
  [Channel](modules/channel.md), [Plugin](modules/plugin.md) — 이 pattern들이 조합하는 building block.
- [Boundaries](boundaries.md) — 추상화는 기본값이지 법이 아닙니다. pattern은 때로 기본값을 의도적으로 가로지릅니다.
