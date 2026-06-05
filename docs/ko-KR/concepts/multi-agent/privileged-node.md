---
title: 특권 노드
summary: group tool이 등록된 graph 안의 크리처입니다. `root:` recipe keyword는 한 node를 이 상태로 승격합니다.
tags:
  - concepts
  - multi-agent
  - privileged
  - root
---

# 특권 노드

## 무엇인가

**특권 노드(privileged node)** 는 자신이 속한 [graph](../glossary.md#graph)를
변경하는 데 필요한 [group tools](../glossary.md#group-tools)를 부여받은
graph 안의 크리처입니다. 다른 크리처를 spawn/remove하고, channel을 draw/delete하고,
member를 start/stop하고, graph status를 query할 수 있습니다. 구조적으로는
그저 또 하나의 크리처입니다. 같은 config, 같은 module, 같은 lifecycle입니다.
"privileged"하게 만드는 것은 runtime flag(`creature.is_privileged = True`)와
promotion 시점에 엔진이 수행하는 대응 tool registration입니다.

테라리움 recipe의 `root:`는 node를 privileged로 표시하는 특정한 한 방법입니다.
Recipe는 member에 inline으로 privileged를 표시할 수도 있고, engine API는
creature-add 시점에 `privileged=True` flag를 받습니다. `group_add_node`로
tool-spawn된 worker creature는 기본적으로 privileged가 *아닙니다*. worker는
명시적인 elevation 없이 peer를 fork할 수 없습니다.

## 왜 존재하는가

두 필요가 같은 답을 공유합니다:

1. **자기 자신을 편집할 수 있는 graph.** Multi-agent work는 종종 task 중간에
   team shape를 발견합니다. 어떤 node는 `group_add_node`, `group_channel` 등을
   호출할 권한이 있어야 합니다. flag는 그 node가 누구인지 식별합니다.
2. **User-facing surface.** 사람이 graph와 상호작용할 때는 대화할 단일
   counterpart가 필요합니다. 그 node는 보통 같은 권한을 원합니다. 무슨 일이
   일어나는지 보고, helper를 spawn하고, channel을 rewire하는 권한입니다.
   그래서 user-facing node가 privileged인 것이 자연스럽습니다.

`root:` recipe keyword는 두 번째 경우를 one-line shorthand로 포착합니다.
privileged node를 선언하고 표준 "user-facing root" wiring을 적용합니다
(모두가 보고하는 `report_to_root` channel, root가 graph의 모든 다른 channel을
listen). underlying mechanism은 privilege flag + wiring입니다. "root"는
convention일 뿐입니다.

## 어떻게 정의하는가

Node를 privileged로 만드는 세 방법:

### 1. `root:` recipe keyword

```yaml
terrarium:
  root:
    base_config: "@kt-biome/creatures/general"
    system_prompt_file: prompts/root.md     # team-specific delegation prompt
    controller:
      reasoning_effort: high
  creatures:
    - ...
```

Recipe loader는 node를 만들고, privileged로 표시하고, `report_to_root` channel을
열거나 재사용하고, 다른 모든 크리처가 그곳으로 send하도록 wire하고, node가 graph의
다른 모든 channel을 listen하게 하며, group tool을 강제 등록합니다. 또한 이를
user-facing surface(TUI / CLI / web tab)로 mount합니다.

### 2. Recipe member의 inline `privileged: true`

```yaml
terrarium:
  creatures:
    - name: planner
      base_config: "@kt-biome/creatures/general"
      privileged: true
      ...
```

User-facing surface가 아닌 privileged member를 원할 때 사용합니다. 예를 들어
별도 user-facing root 옆에 privileged "supervisor"를 두고 여러 worker를
관리하는 경우입니다.

### 3. Imperative promotion

```python
async with Terrarium() as engine:
    sup = await engine.add_creature(
        "@kt-biome/creatures/general",
        is_privileged=True,
    )
    # sup carries group tools immediately

# or, for the full root-style wiring (report_to_root + listen-all):
from kohakuterrarium.terrarium.root import assign_root_to
assign_root_to(engine, sup)
```

`engine.add_creature(..., is_privileged=True)`는 최소 promotion입니다. flag가
설정되고 `force_register_privileged_tools`가 실행됩니다. `assign_root_to(engine,
creature)`는 full root-style helper입니다. privilege에 더해 `report_to_root`
channel과 listen-all wiring을 적용합니다.

## 어떻게 구현하는가

- **Privilege flag:** `Creature.is_privileged` — underlying agent config가 아니라
  creature handle의 runtime property입니다.
- **Tool registration:** `terrarium/tools_group.py`는 `force_register_basic_tools`
  (항상)와 `force_register_privileged_tools`(privileged node에만)를 노출합니다.
  privileged surface는 `group_add_node`, `group_remove_node`,
  `group_start_node`, `group_stop_node`, `group_channel`, `group_wire`,
  `group_status`입니다.
- **Recipe `root:`:** recipe loader는 node가 만들어진 뒤 `assign_root_to`를
  호출합니다. `terrarium/root.py:assign_root_to`는 `report_to_root` channel이
  존재하도록 보장하고, graph의 다른 모든 크리처가 그곳으로 send하게 wire하며,
  privileged node가 pre-existing channel을 모두 listen하게 만들고, privileged로
  표시하고, privileged tool surface를 등록합니다.
- **Topology refresh:** runtime-prompt subscriber는 `TOPOLOGY_CHANGED` event를
  listen하고 변화의 영향을 받은 모든 크리처의 "graph awareness" block을
  regenerate합니다. 그래서 privileged node의 prompt는 현재 creature, channel,
  wiring을 항상 반영합니다.

## 따라서 할 수 있는 것

- **User-facing conductor.** 사용자가 privileged node에게 "SWE가 auth bug를 고치고,
  reviewer가 승인하게 해줘"라고 요청합니다. node는 channel을 통해 message를 보내고
  `report_to_root`에서 completion을 지켜봅니다.
- **Dynamic team construction.** privileged node가 `group_add_node`로 specialist를
  spawn하고, `group_channel`로 channel을 선언하고, `group_wire`로 output-wiring
  edge를 추가하고, `group_remove_node` / `group_stop_node`로 member를 정리합니다.
- **Cross-graph rewiring.** caller의 graph 밖 target을 향한 `group_channel`은
  `Terrarium.connect`를 통해 route되고, 두 graph(와 session store)를 merge합니다.
  caller는 이전에 독립적이던 크리처의 ownership을 가져올 수 있습니다.
- **Graph당 여러 privileged node.** 정확히 하나여야 할 필요는 없습니다. graph는
  user-facing root와 privileged supervisor를 함께 가질 수 있고, 여러 supervisor가
  team을 나눠 맡을 수도 있습니다.
- **Observability pivot.** root-style privileged node는 모든 channel을 auto-listen하고
  `report_to_root` traffic을 받습니다. summarisation plugin, alerting rule 등을
  실행하기 자연스러운 위치입니다.

## 경계에 갇히지 마세요

privileged node가 전혀 없는 graph도 완전히 유효합니다. headless pipeline,
cron-driven coordination, batch job을 생각하세요. privilege는 runtime authoring을
위한 편의입니다. team shape가 recipe로 고정되어 있다면 전혀 필요하지 않을 수 있습니다.

## See also

- [Terrarium](terrarium.md) — graph와 privileged node가 살아가는 engine.
- [Dynamic graph](dynamic-graph.md) — group tool이 topology를 바꾸고 engine이 반응하는 방식.
- [Multi-agent overview](README.md) — privileged node가 모델 안에서 자리하는 곳.
- [reference/builtins.md — group_* tools](../../reference/builtins.md) — privileged toolset.
