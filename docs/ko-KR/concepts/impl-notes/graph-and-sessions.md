---
title: 그래프와 세션
summary: 테라리움이 connected component를 계산하고, mutation call 아래에서 topology를 바꾸며, merge/split 사이에서 session store를 일관되게 유지하는 방식입니다.
tags:
  - concepts
  - impl-notes
  - graph
  - persistence
---

# 그래프와 세션

## 이 문제가 해결하는 것

멀티 크리처 테라리움은 런타임에 바뀔 수 있는 그래프입니다. 세 가지 속성이
동시에 성립해야 합니다:

1. **Reactive topology.** 런타임 사고 모델, 즉 무엇이 environment를 공유하고
   무엇이 session을 공유하는지가 connectivity를 자동으로 따라가야 합니다.
   사용자가 두 절반 사이의 마지막 channel을 제거하면, 그 둘은 operator 개입
   없이 독립적이 되어야 합니다.
2. **Lossless history.** Merge와 split은 정보 전이입니다. 크리처의 이전
   대화는 원래 graph의 어떤 descendant에서도 여전히 복구 가능해야 합니다.
3. **Live channel은 자기 메시지 아래에서 reroute되지 않습니다.** Merge나
   split 때문에 environment가 바뀌어도, in-flight channel trigger는 올바른
   live registry로 계속 deliver해야 합니다. subscriber가 다시 subscribe하라는
   알림을 받지는 않습니다. 엔진이 surviving object를 계속 가리키게 해야 합니다.

순진한 접근(읽을 때마다 graph를 처음부터 다시 계산하거나, 시작 시 topology를
freeze하는 것)은 이 셋 중 하나를 깨뜨립니다.

## 검토한 선택지

- **모든 mutation마다 eager full reindex.** 매번 전체 graph table을 다시
  계산합니다. 단순하지만 mutation당 O(N), observability가 비싸고(모든 변화가
  full diff를 뜻함), graph id를 들고 있던 모든 쪽에 invalidation을 강제합니다.
- **Lazy: component를 추적하지 않고 필요할 때 "A와 B가 연결됐나?"를 묻기.**
  mutation은 싸지만 shared-environment lookup이 비싸고, graph가 object로
  존재하지 않으면 "graph"에 session store를 붙이기 어렵습니다.
- **Pre-mutation prediction.** 변경을 적용하기 전에 post-mutation component를
  계산하고 놀라운 state를 만들 변경을 거절합니다. 너무 제한적입니다.
  topology change는 사용자 action이지 허가 요청이 아닙니다.
- **적용한 뒤 normalize.** topology를 mutate합니다. 매 변경 뒤 영향을 받은
  graph 안에서만 component를 다시 계산하고, 무슨 일이 일어났는지 나타내는
  `TopologyDelta`를 emit합니다. 엔진은 그 delta에 반응해 environment를
  재할당하고, session store를 copy하고, creature를 repoint하고, trigger를
  re-inject하고, event를 emit합니다. 실제로 하는 일입니다.

## 실제로 하는 일

### Pure-data graph (`terrarium/topology.py`)

Topology는 plain `TopologyState` 값 안에 있습니다:

- `state.graphs: dict[graph_id, GraphTopology]` — connected component마다
  하나의 entry. 각 `GraphTopology`는 creature id, channel declaration,
  bipartite listen / send edge map을 갖습니다.
- `state.creature_to_graph: dict[creature_id, graph_id]` — "이 크리처는 어느
  graph에 있는가?"에 대한 reverse index.

Mutation은 pure function입니다: `add_creature`, `remove_creature`,
`add_channel`, `remove_channel`, `connect`, `disconnect`, `set_listen`,
`set_send`. 각각은 무엇이 바뀌었는지 나타내는 `TopologyDelta`를 반환합니다
(`kind` ∈ {`nothing`, `merge`, `split`}, 그리고 `old_graph_ids`,
`new_graph_ids`, `affected_creatures`). Live agent도 asyncio도 없습니다.
전체 모듈은 plain data로 테스트할 수 있습니다.

### Connected components (`find_components`, `_normalize_components`)

Connectivity는 bipartite graph 위에서 BFS로 계산합니다. 한쪽은 creature,
다른 쪽은 channel입니다. 두 크리처가 같은 channel을 통해 path를 공유하면
(listen 또는 send) 같은 component에 있습니다. `find_components`는
per-creature ↔ per-channel adjacency map을 다시 만들고, 방문하지 않은
각 creature에서 BFS를 실행합니다.

`_normalize_components`는 connectivity를 끊었을 수 있는 mutation 뒤 실행됩니다.
다시 계산한 component 수가 `<= 1`이면 delta는 `kind="nothing"`입니다.
더 크면 가장 큰 component가 원래 graph id를 유지하고 나머지는 fresh id를
받습니다. channel은 실제로 닿는 component에 따라 재분배됩니다. delta는
affected creature와 함께 `kind="split"`을 보고합니다.

### Merge bookkeeping (`channels.connect_creatures`, `_merge_environment_into`, `session_coord.apply_merge`)

`Terrarium.connect(a, b, channel=...)`이 topology layer를 호출했고 결과가
`kind="merge"`이면 엔진은 다음을 수행합니다:

1. surviving graph id와 dropped graph id를 결정합니다.
2. `_merge_environment_into(engine, surviving, dropped)`가 dropped environment의
   모든 channel object를 surviving environment의 `ChannelRegistry`로 옮깁니다.
   기존 listen trigger는 새 env에 대해 re-inject되어 `on_send` callback이
   올바른 registry와 session store를 계속 가리키게 합니다.
3. 영향을 받은 모든 creature의 `graph_id`를 surviving graph로 repoint합니다
   (이후 topology lookup이 올바른 곳으로 가도록).
4. `session_coord.apply_merge(engine, delta)`가 session store를 통합합니다.
   `merge_session_stores(old_stores, new_path)`를 호출해 surviving graph의 path에
   새 store를 만들고, 각 old store의 모든 event를 `copy_events_into`로 새 store에
   복사합니다(`turn_index`, `spawned_in_turn`, `branch_id` 보존, event id 재스탬프).
   그리고 `parent_session_ids: [old_a, old_b]`와 `merged_at: <timestamp>`를
   새 store의 meta에 씁니다.
5. `TOPOLOGY_CHANGED(kind="merge", ...)`를 emit합니다.

새 merged store는 즉시 surviving environment의 모든 channel persistence
callback을 뒷받침합니다. 2단계에서 trigger를 re-inject했기 때문입니다
(callback은 `engine.session_store_for(graph_id)`를 close over하고, 이제 그것은
merged store로 resolve됩니다).

### Split bookkeeping (`channel_lifecycle.apply_split_bookkeeping`, `session_coord.apply_split`)

remove 또는 disconnect call이 `kind="split"` delta를 반환하면 엔진은 다음을
수행합니다:

1. 새 component마다 fresh `Environment`를 할당합니다. 각 새 component의
   topology channel을 그 environment에 등록합니다.
2. 영향을 받은 각 creature에 대해: `creature.graph_id`를 새 component로
   repoint하고, creature의 agent와 executor를 새 env에 rebind하며, 모든 channel
   listen trigger를 teardown + re-inject해서 새 env의 channel object를 보게 합니다.
3. `session_coord.apply_split(engine, delta)`가 `split_session_store(old_store,
   new_paths)`를 호출합니다. 이는 새 component path마다 새 store를 만들고,
   각 child store에 full pre-split history를 `copy_events_into`로 복사합니다.
   각 child store는 meta에 `parent_session_ids: [old_graph_id]`와
   `split_at: <timestamp>`를 기록합니다. session store reverse map도 갱신되어
   각 새 graph id가 자기 store로 resolve됩니다.
4. `TOPOLOGY_CHANGED(kind="split", ...)`를 emit합니다.

Pre-split history는 모든 쪽에 보존됩니다. branch는 shared root에서 갈라집니다.

### Channel persistence callbacks (`channels._ensure_channel_persistence`)

Session store가 붙은 graph environment에 channel이 등록되면, channel에
`on_send` callback이 설치됩니다. callback은 모든 send를
`store.save_channel_message()`로 store에 씁니다. callback은 idempotent하며
(다시 설치하면 자신을 대체), 호출될 때마다 channel object의 현재
`_terrarium_graph_id`를 읽습니다. 따라서 merge 중 channel object가 집을
옮겨도 callback은 재설치 없이 자동으로 surviving store를 target합니다.

이것이 merge path(위 2단계)가 message persistence를 잃지 않고 channel object를
옮길 수 있게 해줍니다.

### Trigger re-injection (`channels.inject_channel_trigger`, `_teardown_existing_trigger`)

`ChannelTrigger`는 특정 channel object에 subscribe한 async task입니다.
Merge나 split 뒤에는 creature의 listen edge를 뒷받침하는 channel object의
identity가 바뀔 수 있습니다(다른 `ChannelRegistry`, 다른 `Environment`).
`inject_channel_trigger`는 idempotent합니다. id
(`channel_{subscriber_id}_{channel_name}`)로 기존 trigger를 teardown하고,
old channel에서 unsubscribe한 뒤, 새 live channel에 resubscribe합니다.
`apply_split_bookkeeping`과 `_merge_environment_into` 경로는 영향을 받은
모든 creature × channel pair에 대해 이것을 호출합니다.

### Resume에서 source of truth인 recipe (`terrarium/resume.py`, `terrarium/recipe.py`)

`resume_into_engine`은 live topology를 disk에 persist했다가 playback하지 않습니다.
세션 생성 시 기록된 recipe path인 `meta.config_path`를 로드하고, fresh engine에
recipe를 다시 적용합니다. channel을 선언하고, creature를 추가하고,
listen / send edge를 wire하고, output wire를 등록하고, recipe가 root를 선언했다면
`assign_root_to`를 호출합니다. 이후 각 rebuilt creature에는
`session.resume.resume_agent`가 per-creature saved state(conversation,
scratchpad, trigger)를 주입합니다.

결과적으로 session이 저장 시점에 *split* state였더라도, resume은 recipe에서
single graph를 다시 만듭니다. lineage metadata(`parent_session_ids`,
`merged_at`, `split_at`)는 resumed store에 남아 audit trail은 읽을 수 있지만,
live topology는 recipe의 자연스러운 형태로 돌아갑니다.

## 보존되는 불변조건

- **Connectivity ↔ graph id.** 두 크리처는 channel을 통해 연결되어 있을 때,
  그리고 그때만 같은 graph에 있습니다. 항상 그렇습니다.
- **One graph, one store.** graph id는 최대 하나의 `SessionStore`에 매핑됩니다.
  Cross-graph creature는 store를 공유하지 않습니다.
- **Transition에서 history가 보존됩니다.** Merge는 history를 하나의 새 store로
  union하고, split은 source store를 각 새 store에 duplicate합니다. Event가
  떨어지거나 읽을 수 없게 되지 않습니다.
- **Lineage가 기록됩니다.** 모든 transition은 새 store meta에
  `parent_session_ids`와 `merged_at` / `split_at` timestamp를 씁니다.
- **Trigger object는 항상 live channel을 가리킵니다.** merge나 split 뒤
  모든 channel listen trigger는 teardown되고 surviving environment에 대해
  re-inject됩니다.
- **Recipe가 shape의 canonical source입니다.** Resume 시 topology는 recipe에서
  옵니다. 세션은 per-creature state와 lineage metadata를 제공할 뿐 graph
  structure를 제공하지 않습니다.

## 코드에서의 위치

- `src/kohakuterrarium/terrarium/topology.py` — `TopologyState`,
  `GraphTopology`, `TopologyDelta`, pure mutation function,
  `find_components`, `_normalize_components`, `_merge_graphs`.
- `src/kohakuterrarium/terrarium/engine.py` — `Terrarium` orchestrator.
  `add_creature`, `remove_creature`, `connect`, `disconnect`, `add_channel`,
  `remove_channel`, 그리고 environment / session-store registry.
- `src/kohakuterrarium/terrarium/channels.py` — `connect_creatures`,
  `_merge_environment_into`, `_ensure_channel_persistence`,
  `inject_channel_trigger`, `_teardown_existing_trigger`.
- `src/kohakuterrarium/terrarium/channel_lifecycle.py` —
  `apply_split_bookkeeping`, channel removal flow, environment reallocation.
- `src/kohakuterrarium/terrarium/session_coord.py` — `apply_merge`,
  `apply_split`, `merge_session_stores`, `split_session_store`,
  `copy_events_into`, meta refresh helper.
- `src/kohakuterrarium/terrarium/runtime_prompt.py` — `TOPOLOGY_CHANGED`,
  `CREATURE_STARTED`, `CREATURE_STOPPED`, `OUTPUT_WIRE_ADDED`,
  `OUTPUT_WIRE_REMOVED`, `PARENT_LINK_CHANGED`에 대한 event-driven
  per-creature prompt refresh.
- `src/kohakuterrarium/terrarium/resume.py` — `resume_into_engine`,
  recipe-driven topology reconstruction.
- `src/kohakuterrarium/terrarium/events.py` — `EngineEvent` taxonomy,
  `EventFilter`.
- `src/kohakuterrarium/session/store.py` — coordinator가 사용하는
  `SessionStore` API.

## See also

- [Dynamic graph](../multi-agent/dynamic-graph.md) — 이것이 구현하는 사용자-facing 사고 모델.
- [Session persistence](session-persistence.md) — 기반이 되는 `.kohakutr`
  파일 형식과 per-creature resume.
- [Terrarium](../multi-agent/terrarium.md) — 엔진 contract.
