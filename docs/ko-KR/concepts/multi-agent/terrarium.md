---
title: 테라리움
summary: solo 및 multi-creature graph를 위한 runtime engine입니다. channel, output wiring, hot-plug, session, observability를 다룹니다.
tags:
  - concepts
  - multi-agent
  - terrarium
---

# 테라리움

## 무엇인가

**테라리움(terrarium)** 은 process 안에서 실행 중인 모든 크리처를 host하는 runtime
engine입니다. 자체 LLM을 실행하지 않고 reasoning loop도 없습니다. LLM과 reasoning은
그 안에 host된 크리처 안에 있습니다. 테라리움이 소유하는 것은 *구조*입니다:
어떤 크리처가 connected component를 공유하는지, 어떤 channel이 그 사이에 존재하는지,
각 turn-end output이 어디로 전달되는지, 어떤 session store가 어떤 graph를 뒷받침하는지,
topology가 바뀔 때 따라오는 bookkeeping입니다. process당 engine은 하나입니다.
여러 disconnected graph가 그 안에 공존할 수 있습니다.

Standalone agent는 engine 안의 **1-creature graph**입니다. multi-creature team은
channel로 wire된 **connected graph**입니다. 예전에 "terrarium"이라고 부르던 config
file은 이제 **recipe**입니다. "이 크리처들을 추가하고, 이 channel들을 선언하고,
이 edge들을 wire하라"는 sequence입니다. engine 자체는 항상 존재하고, recipe는
그것을 채울 뿐입니다.

엔진이 하는 일:

1. **Creature CRUD** — add, remove, list, inspect.
2. **Channel CRUD** — declare, connect creatures, disconnect.
3. **Output wiring** — turn-end event를 named target으로.
4. **Lifecycle** — start, stop, shutdown.
5. **Topology bookkeeping** — connectivity가 바뀔 때 graph의 auto-split / auto-merge.
6. **Session merge / split** — topology bookkeeping을 mirror합니다.
7. **Observability** — 관찰 가능한 모든 것에 대한 `EngineEvent` stream.

이것이 전체 contract입니다. 이 중 어느 것도 LLM을 포함하지 않습니다. 모두 엔진이
내부 크리처를 대신해 수행하는 결정적 구조 작업입니다.

### 사고 모델: 하나의 team, 하나의 root

처음 떠올리는 그림, 그리고 대부분의 사용자가 유지하는 그림은 user-facing root
creature 뒤에 단일 team이 있는 형태입니다:

```
  +---------+       +---------------------------+
  |  User   |<----->|     Privileged node       |
  +---------+       |   (group tools, TUI)      |
                    +---------------------------+
                          |               ^
            sends tasks   |               |  observes
                          v               |
                    +---------------------------+
                    |     Terrarium engine      |
                    |  (topology, channels,     |
                    |   sessions, no LLM)       |
                    +-------+----------+--------+
                    |  swe  | reviewer |  ....  |
                    +-------+----------+--------+
```

이것이 **per-graph view**입니다. team을 관리하는 root creature와 그 옆의 team,
아래에서 channel과 topology를 들고 있는 engine입니다. 프레임워크가 native하게
제공하고 대부분의 recipe가 encode하는 형태입니다. 이것만 필요하다면 여기서 멈춰도
됩니다. 나머지 섹션은 single-team picture를 넘어설 때 사용할 수 있는 engine
internal입니다.

### Engine-wide view: 모든 graph를 host하는 runtime

엔진은 process-wide host입니다. process당 하나입니다. 그 안에는 임의 개수의 graph가
공존할 수 있습니다. 여러분의 team, quick chat을 위해 띄운 ad-hoc solo agent,
peer가 없는 monitor creature가 각각 자기 connected component로 있습니다.
Topology는 고정되어 있지 않습니다. runtime에 graph 사이 channel을 그릴 수 있고,
그러면 merge됩니다. channel을 제거하면 graph가 다시 split될 수 있습니다.

```
              +-----------------------------------------+
              |              Terrarium engine           |
              |          (one per process, no LLM)      |
              +-----------------------------------------+
                |                  |                |
         graph A             graph B           graph C
   +-------------------+ +-------------+   +-------------+
   | root <- swe       | | scout       |   | watcher     |
   |    \-> reviewer   | | (solo)      |   | (no peers)  |
   |    \-> tester     | +-------------+   +-------------+
   +-------------------+

         |  ^
         |  |  connect(scout, swe, channel="leads")
         v  |  -> graphs A and B merge into one;
            |     environments union, attached
            |     session stores merge.
            |
         |  |  disconnect(reviewer, tester, ...)
         v  |  -> if removing the link fragments
            |     the graph, A splits; each side
            |     gets a copy of the parent session.
```

관찰 가능한 모든 것(text chunk, tool activity, channel message, topology change)은
하나의 event bus(`EngineEvent` + `EventFilter`)를 통해 표면화됩니다. graph가 하나든
열둘이든 filter 하나로 subscribe합니다. 위의 per-graph 사고 모델은 이 engine의
*projection*입니다.

Single-team case를 넘어 이것이 주는 이점:

- **한 process 안의 여러 session** — server가 여러 user session을 하나의 runtime
  engine 안에서 independent graph로 나란히 host합니다.
- **Runtime cross-graph rewiring** — 두 independent run 사이에 channel을 그려
  결합합니다. session history는 자동으로 merge됩니다.
- **Uniform observability** — subscriber filter 하나가 모든 것을 포괄합니다.
- **Layer-blindness 보존** — 크리처는 여전히 engine 안에 있다는 사실을 모릅니다.
  자기 agent, 자기 tool, graph가 주입한 channel handle만 압니다.

## 왜 존재하는가

크리처가 portable해지면, 즉 크리처가 단독으로 실행되고 같은 config가 standalone으로
동작한다면, 서로를 알게 만들지 않고 조합할 방법이 필요합니다. 테라리움이 그 방법입니다.

불변조건: 크리처는 자신이 테라리움 안에 있다는 사실을 절대 알지 못합니다. channel
name을 listen하고 channel name으로 send할 뿐입니다. 테라리움에서 꺼내도
standalone creature로 계속 실행됩니다.

## 어떻게 정의하는가

Terrarium config:

```yaml
terrarium:
  name: my-team
  root:                         # optional; user-facing agent outside the team
    base_config: "@pkg/creatures/general"
    system_prompt_file: prompts/root.md   # team-specific delegation prompt
  creatures:
    - name: swe
      base_config: "@pkg/creatures/swe"
      output_wiring: [reviewer]           # deterministic edge → reviewer
      channels:
        listen:    [tasks, feedback]
        can_send:  [status]
    - name: reviewer
      base_config: "@pkg/creatures/swe"   # reviewer role via prompt, not a dedicated creature
      system_prompt_file: prompts/reviewer.md
      channels:
        listen:    [status]
        can_send:  [feedback, status]     # conditional: approve vs. revise stays on channels
  channels:
    tasks:    "work items the team pulls from"
    feedback: "review comments routed back to the writer"
    status:   "broadcast status pings"
```

모든 channel은 broadcast입니다. 모든 listener가 모든 send를 봅니다. runtime은
크리처마다 하나의 channel을 자동 생성합니다(크리처 이름으로 명명되어 다른 쪽이
`send_channel`로 DM할 수 있게). root가 있으면 다른 모든 크리처가 보낼 수 있는
`report_to_root` channel도 만듭니다.

## 어떻게 구현하는가

- `terrarium/engine.py` — `Terrarium` class. process당 하나입니다. topology state,
  live creature, environment, attached session store, event-subscriber list를
  소유합니다. Async context manager(`async with Terrarium() as t:`)와 classmethod
  factory(`from_recipe`, `with_creature`, `resume`)를 제공합니다.
- `terrarium/topology.py` — pure-data graph model(`TopologyState`,
  `GraphTopology`, `ChannelInfo`, `TopologyDelta`). live agent reference가 없고
  asyncio 없이 test할 수 있습니다. Connected component는 bipartite creature ↔
  channel graph 위 BFS로 계산하며, mutation은 `merge` / `split` / `nothing`을
  설명하는 delta를 반환합니다. engine은 그 위에 live state를 얹습니다.
- `terrarium/creature_host.py` — `Creature`, engine의 per-creature wrapper.
  old standalone-agent surface와 channel-aware surface를 하나의 type으로 결합합니다.
- `terrarium/recipe.py` — `TerrariumConfig`를 걸으며 engine에 적용합니다:
  channel 선언, 크리처별 auto-direct channel, root가 선언되면 `report_to_root`,
  listen / send edge wiring, channel trigger injection, start everything.
- `terrarium/channels.py` — channel injection(크리처가 listen하는 channel이 있는
  graph에 join하면 agent에 `ChannelTrigger` 추가)과 `connect_creatures` /
  `disconnect_creatures` body.
- `terrarium/root.py` — `assign_root` helper. 이미 graph 안에 있는 creature를
  per-graph root로 만듭니다. `report_to_root` channel을 선언하거나 재사용하고,
  graph의 다른 모든 크리처가 그곳으로 send하도록 wire하며, root가 기존 모든
  channel을 listen하게 만들고, `creature.is_root = True`를 설정합니다. 순수 channel
  + wiring입니다. tool registration과 user-IO mounting은 더 높은 layer에 남습니다.
  recipe file 없이 imperatively graph를 만들면서 일반적인 "one-team, one-root"
  topology를 원할 때 사용하세요.
- `terrarium/session_coord.py` — session merge / split policy. graph merge에서는
  두 old store를 새 store 하나로 union합니다. graph split에서는 parent store를
  각 side에 duplicate합니다.
- `terrarium/events.py` — `EngineEvent` taxonomy와 `EventFilter`,
  `ConnectionResult`, `DisconnectionResult`.

Top-level re-export는 stable합니다: `from kohakuterrarium import Terrarium,
Creature, EngineEvent, EventFilter`. engine 위의 user-facing management concern에는
[`Studio`](../studio.md)를 사용하세요.

## 따라서 할 수 있는 것

- **명시적인 specialist team.** 두 `swe` 크리처가 `tasks` / `review` / `feedback`
  channel topology를 통해 협력하고, reviewer role은 dedicated creature가 아니라
  prompt로 구동됩니다.
- **User-facing privileged node.** [privileged-node](privileged-node.md)를 보세요.
  사용자는 한 agent와 대화하고, 그 agent가 team을 orchestrate합니다.
- **Output wiring을 통한 deterministic pipeline edge.** 크리처 config에 turn-end
  output이 다음 stage로 자동 흐른다고 선언합니다. LLM이 `send_message`를 기억하는지에
  의존하지 않습니다.
- **Hot-plug specialist.** restart 없이 mid-session에 새 크리처를 추가합니다.
  기존 channel이 그것을 집어듭니다. `Terrarium`에서 imperative하게 가능하고,
  graph 안의 privileged node에는 [group tools](../glossary.md#group-tools)
  (`group_add_node`, `group_channel`, `group_wire`, …)로 노출됩니다.
- **Non-destructive monitoring.** `EventFilter`로 engine event stream을 subscribe합니다.
  channel message는 topology, lifecycle, tool event와 함께 흘러가며 어떤 consumer와도
  경쟁하지 않습니다.

## Channel과 나란히 쓰는 output wiring

Channel은 **conditional / optional traffic**을 위한 원래의, 그리고 여전히 올바른
답입니다. approve *또는* revise하는 critic, 누구나 읽을 수 있는 status broadcast,
group-chat side-channel 같은 것들입니다. 이것들은 크리처가 `send_message`를 호출하는
것에 의존합니다.

Output wiring은 별도의 framework-level path입니다. 크리처가 config에
`output_wiring`을 선언하면 runtime은 turn-end에 target의 event queue로
`creature_output` TriggerEvent를 직접 emit합니다. channel도, tool call도 없습니다.
event는 다른 trigger가 쓰는 것과 같은 path를 지납니다.

**deterministic pipeline edge**("항상 다음은 runner에게")에는 wiring을 사용하세요.
Conditional / broadcast / observation처럼 wiring이 표현할 수 없는 경우에는 channel을
유지하세요. 둘은 하나의 terrarium 안에서 깔끔하게 조합됩니다. kt-biome의
`auto_research`와 `deep_research` terrarium이 정확히 그렇게 합니다.

Config shape와 mixed pattern은 [terrariums guide](../../guides/terrariums.md#output-wiring)를 보세요.

## 솔직한 위치

우리는 terrarium을 horizontal multi-agent를 위한 **제안된 architecture**로 다룹니다.
완전히 확정된 것은 아닙니다. 조각들(wiring + channel + hot-plug + observation +
root로 가는 lifecycle ping)은 오늘 함께 동작하고, kt-biome terrarium은 이를 end to
end로 사용합니다. 아직 배우는 중인 것은 idiom입니다. wiring과 channel 중 언제 무엇을
선호할지, hand-rolled channel plumbing 없이 conditional branch를 어떻게 표현할지,
wiring activity를 UI에서 channel traffic과 같은 수준으로 어떻게 보여줄지입니다.

Workflow가 실제로 multi-creature이고, 크리처가 portable하게 남기를 원할 때 사용하세요.
작업이 자연스럽게 한 크리처 안에서 분해된다면 sub-agent(vertical)를 사용하세요.
"context isolation이 필요하다"는 직감 대부분에는 vertical이 더 단순합니다. 둘 다
정당하고, 프레임워크는 하나를 고르지 않습니다.

탐색 중인 개선 전체(UI surfacing of wiring events, conditional wiring, content modes,
wiring hot-plug)는 [ROADMAP](../../../ROADMAP.md)을 보세요.

## 경계에 갇히지 마세요

root 없는 terrarium도 정당합니다(headless cooperative work). creature 없는 root는
special tool을 가진 standalone agent입니다. 크리처는 서로 다른 run에서 0개, 1개,
또는 여러 terrarium의 member일 수 있습니다. terrarium은 creature를 오염시키지 않습니다.

## See also

- [Multi-agent overview](README.md) — vertical vs horizontal.
- [Privileged node](privileged-node.md) — graph당 group tool을 가진 크리처.
  `root:` recipe keyword가 하나를 privileged로 promote합니다.
- [Dynamic graph](dynamic-graph.md) — auto-merge / auto-split과 in-graph group-tool surface.
- [impl-notes / graph and sessions](../impl-notes/graph-and-sessions.md) — merge / split bookkeeping 구현.
- [Channel](../modules/channel.md) — terrarium이 만들어지는 primitive.
- [ROADMAP](../../../ROADMAP.md) — terrarium의 향후 방향.
