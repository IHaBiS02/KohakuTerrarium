---
title: 동적 그래프
summary: 테라리움의 graph가 runtime에 바뀌는 이유 — connected component, auto-merge / auto-split, graph 안의 "graph editor", session lineage의 비용과 이점입니다.
tags:
  - concepts
  - multi-agent
  - graph
  - hot-plug
---

# 동적 그래프

## 무엇인가

[테라리움](terrarium.md)은 고정된 형태가 아닙니다. 실행 중인 크리처 set,
그 사이의 channel, 어떤 크리처가 session을 공유하는지는 모두 runtime에 바뀔 수
있습니다. restart 없이, 영향을 받지 않는 크리처를 다시 instantiate하지 않고,
history를 잃지 않고 말입니다.

엔진은 live system을 channel로 연결된 크리처의 **graph**로 모델링합니다.
그 graph의 각 connected component는 별도 "graph id"이며, 자체 shared environment와
자체 session store를 갖습니다. topology가 바뀌면 엔진은 반응합니다:

- 새 크리처가 추가됨 → 기본적으로 fresh singleton component에 들어가거나,
  caller가 지정한 component에 join합니다.
- 새 channel wire가 두 component를 가로지름 → 하나의 component(그리고 하나의
  merged session store)로 **auto-merge**됩니다.
- 크리처나 channel이 제거됨 → connectivity가 끊기면 component가 새 connected
  piece들로 **auto-split**됩니다(그리고 session store가 각 side에 duplicate됩니다).

이 모든 것은 mutation call에 대한 응답으로 엔진이 결정적으로 수행하는 구조 작업입니다.
graph 안의 크리처가 이런 결정을 하는 것이 아니라, 엔진이 합니다.

## 왜 존재하는가

Static-topology multi-agent runtime은 사람들이 runtime에 실제로 하고 싶어 하는
일을 표현하지 못합니다:

- privileged node가 task 중간에 생각하지 못했던 specialist가 필요하다고 판단하고
  spawn하고 싶어 합니다.
- 나란히 실행 중이던 두 independent session이, 한쪽이 다른 쪽의 도움이 필요해질 때
  하나의 conversation으로 merge되고 싶어 합니다.
- 크리처가 일을 끝내고 다른 쪽에 영향을 주지 않고 teardown되어야 합니다. 그 크리처가
  두 절반 사이의 bridge였다면, 두 절반은 독립적으로 계속 실행되어야 합니다.
- team 밖에서 observation하되 team 내부 누구도 관찰당한다는 사실을 몰라야 하며,
  observation은 크리처가 생기고 사라져도 creature identity를 따라가야 합니다.

Graph를 dynamic하게 만들고 bookkeeping 책임을 엔진에 주면, 네 가지 모두를
recipe별 special casing 없이 처리할 수 있습니다.

## 사고 모델

각 connected component가 **graph**입니다. 두 크리처가 같은 channel을 통해
path를 공유할 때, 그리고 그때만 같은 graph에 있습니다(listening 또는 sending).
Graph는 다음의 단위입니다:

- **Shared environment.** graph에 선언된 channel은 그 graph의 `Environment`에
  살며, graph 안의 크리처만 볼 수 있습니다.
- **Session.** 하나의 `.kohakutr` 파일이 하나의 graph를 뒷받침합니다. 같은 graph의
  크리처는 history를 공유하고, 다른 graph의 크리처는 공유하지 않습니다.
- **Group tools.** privileged operation(spawn, remove, channel CRUD,
  output-wire CRUD)은 caller의 graph에 작용합니다.

Component는 선언되지 않습니다. 주어진 순간의 channel adjacency에서 **도출**됩니다.
Connectivity 변화는 component를 다시 도출합니다.

## Runtime에 바뀔 수 있는 것

| Operation                       | Effect on topology               | Effect on session store              |
|---------------------------------|----------------------------------|--------------------------------------|
| `Terrarium.add_creature`        | 새 singleton component(default), 또는 named graph에 join | graph에 store가 있으면 attach |
| `Terrarium.remove_creature`     | creature가 bridge였다면 split 가능 | split-side bookkeeping(duplicate) |
| `Terrarium.add_channel`         | connectivity change 없음         | 직접 effect 없음                     |
| `Terrarium.remove_channel`      | channel이 유일한 path였다면 split 가능 | split-side bookkeeping       |
| `Terrarium.connect(a, b, ...)`  | `a`, `b`가 다른 graph라면 merge | store merge; `parent_session_ids` 기록 |
| `Terrarium.disconnect(a, b, ...)` | split 가능                     | split-side bookkeeping               |

같은 mutation은 graph 안의 [privileged node](privileged-node.md)에
[group tools](../glossary.md#group-tools)(`group_add_node`, `group_remove_node`,
`group_start_node`, `group_stop_node`, `group_channel`, `group_wire`)로 노출됩니다.
이들은 graph 안의 **graph editor**처럼 동작합니다. LLM-driven privileged node는
tool을 호출해 team을 mid-run에 진화시킬 수 있고, 모든 mutation은 `EngineEvent`를
emit해 observer와 runtime prompt가 sync를 유지합니다.

## Auto-merge

connect가 두 graph를 가로지르면 merge가 일어납니다. 엔진은:

1. topology layer에서 두 graph를 union합니다(creature id, channel declaration,
   listen / send edge).
2. 두 `Environment`를 union합니다. dropped graph의 모든 channel object가
   surviving environment로 이동하고, 기존 channel trigger는 surviving env에 대해
   re-inject됩니다.
3. 두 session store를 surviving graph path의 새 store 하나로 merge합니다.
   두 old store의 모든 event가 새 store로 복사되고, 새 store는 lineage를 위해
   `parent_session_ids`와 `merged_at` timestamp를 기록합니다.
4. 영향을 받은 모든 creature의 `graph_id`를 surviving graph로 repoint합니다.
5. `kind="merge"`, `old_graph_ids`, `new_graph_ids`, `affected_creatures`를 담은
   `TOPOLOGY_CHANGED` event를 emit합니다.

Merge 이후 dropped graph에 있던 pre-existing channel의 traffic은 merged
environment를 통해 route되고, session write는 merged store를 target합니다.

## Auto-split

removal이 graph의 두 절반 사이 유일한 connectivity path를 끊으면 split이 일어납니다.
엔진은:

1. post-mutation topology에서 connected component를 계산합니다.
2. 가장 큰 component가 original graph id를 유지합니다. 다른 component는 fresh id를 받습니다.
3. 새 component마다 fresh `Environment`를 할당하고 그 component의 channel을 등록합니다.
4. 영향을 받은 모든 creature의 channel trigger를 새 env의 channel object에 대해
   re-inject합니다(메시지가 올바른 live registry에서 흐르도록).
5. pre-split session store를 각 새 component path에 duplicate합니다. 각 child store는
   full pre-split history를 상속하고 lineage용 `parent_session_ids`와 `split_at`
   timestamp를 기록합니다.
6. `kind="split"`과 새 graph id를 담은 `TOPOLOGY_CHANGED` event를 emit합니다.

Split에서 history는 절대 잃지 않습니다. duplicated될 뿐입니다. branch session은
같은 starting point에서 갈라집니다.

## Resume: recipe가 source of truth입니다

저장된 multi-creature session을 resume할 때, 엔진은 graph의 frozen snapshot이 아니라
**recipe에서 topology를 재구성**합니다. session metadata는 `config_path`, `agents`,
lineage(`parent_session_ids`, `merged_at`, `split_at`)를 기록합니다. disk의 recipe가
engine이 replay해 creature, channel, wiring을 재구성한 뒤 saved conversation을
주입하는 대상입니다.

이 뜻은 다음과 같습니다:

- run 사이에 recipe를 수정하는 것은 지원되는 변경입니다. 새 channel이 나타나고,
  제거된 creature는 사라지며, output wiring이 갱신됩니다.
- *split* state의 snapshot은 보존되지 않습니다. Resume은 recipe의 자연스러운
  형태를 재구성합니다. 저장 시점 session이 split state였더라도 resume은 원래
  merged graph를 rebuild합니다.
- Lineage metadata는 살아남습니다. resumed graph가 recipe topology를 재사용하더라도
  `parent_session_ids`를 따라 현재 store로 merge/split된 history를 추적할 수 있습니다.

## Privilege gate

모든 크리처가 graph를 mutate할 수 있어서는 안 됩니다. 엔진은 다음을 구분합니다:

- **Privileged nodes** — recipe `root:` node, recipe-declared member 중
  `privileged: true`, 그리고 explicit `is_privileged=True`로 생성된 creature.
  이들은 [group tools](../glossary.md#group-tools)를 가집니다.
- **Workers** — privileged caller가 `group_add_node`로 spawn한 creature. caller의
  graph에 들어오지만 group tool은 받지 않습니다. worker는 엔진이 promote하지 않는 한
  peer나 graph edge를 fork할 수 없습니다.

Privilege는 underlying agent config가 아니라 runtime creature의 property입니다.
같은 config가 한 terrarium에서는 privileged, 다른 terrarium에서는 unprivileged로
실행될 수 있습니다.

## Observability

모든 topology mutation은 `EngineEvent`를 emit합니다:

- `CREATURE_STARTED` / `CREATURE_STOPPED`
- `OUTPUT_WIRE_ADDED` / `OUTPUT_WIRE_REMOVED`
- `PARENT_LINK_CHANGED`
- `TOPOLOGY_CHANGED` (merge / split / nothing, old + new graph id와 affected creature 포함)
- `SESSION_FORKED` / `CREATURE_SESSION_ATTACHED`

Subscriber는 kind, creature id, graph id, channel 위의 `EventFilter`로 filter합니다.
web dashboard는 이 stream을 live panel에 사용합니다. runtime-prompt subscriber는
graph 주변이 바뀔 때 affected creature의 system prompt를 refresh합니다. 그래서
root의 "graph awareness" block은 항상 최신입니다.

## 경계에 갇히지 마세요

Runtime change가 없는 static recipe가 가장 단순한 mode이며 올바른 기본값입니다.
작업 자체가 dynamic할 때 hot-plug와 group-tool authoring을 사용하세요. team shape를
진행 중 발견하는 open-ended research, 한 session이 다른 session을 끌어오는 ad-hoc
rescue, branch가 split/merge되는 parallel exploration 같은 경우입니다.

## See also

- [Terrarium](terrarium.md) — graph가 살아가는 runtime engine.
- [Privileged node](privileged-node.md) — group tool을 가진 크리처. `root:` recipe keyword 또는 inline `privileged: true`로 promote됩니다.
- [impl-notes / graph and sessions](../impl-notes/graph-and-sessions.md) — merge / split bookkeeping의 실제 구현.
- [reference / builtins — group_* tools](../../reference/builtins.md) — group-tool surface.
