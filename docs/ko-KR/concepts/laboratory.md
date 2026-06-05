---
title: Laboratory 계층
summary: KohakuTerrarium이 여러 머신을 가로지르는 방식 — WebSocket 기반 transport, custom packet system, Studio와 Terrarium이 remote node를 local처럼 다루게 하는 투명성 기법입니다.
tags:
  - concepts
  - laboratory
  - multi-node
---

# Laboratory 계층

**Laboratory**(코드베이스에서는 `kohakuterrarium.laboratory`, 비공식적으로 "Lab")는
하나의 KohakuTerrarium host가 remote machine에서 실행되는 크리처를 조정하게 하는
network layer입니다. 관리 계층(Studio)과 runtime engine(Terrarium) 사이에 있으며,
프레임워크의 나머지 부분이 network가 있다는 사실을 *눈치채지 못하게* 하는 것이
전체 목적입니다.

이 문서는 설계를 end-to-end로 다룹니다. 일상적인 operator 작업(`kt serve --mode lab-host`
실행, worker 추가, node-targeted credential 선택)은
[Laboratory guide](../guides/laboratory.md)를 보세요.

## 두 hierarchy, 하나의 사고 모델

KohakuTerrarium은 두 mode로 실행됩니다. network hop이 있는지 말고는 layering이 같습니다.

### Standalone

```
user-facing UI (web / CLI / TUI / desktop)
      │
      ▼
    Studio              ← management framework
   (catalog · identity · sessions · persistence · editors · attach)
      │
      ▼
    Terrarium           ← runtime engine: graph, channels, hot-plug
      │
      ▼
    Creatures           ← the actual agents (LLM + tools + …)
```

하나의 process, network 없음, Lab module import 없음. `kt serve`가 기본적으로
boot하는 형태입니다.

### Multi-node (lab-host + lab-clients)

```
        ┌────────────────── HOST PROCESS ──────────────────┐
        │  user-facing UI                                  │
        │       │                                          │
        │       ▼                                          │
        │     Studio                                       │
        │       │                                          │
        │       ▼                                          │
        │  MultiNodeTerrariumService                       │
        │   (composes LocalTerrariumService + N remotes)   │
        │       │                                          │
        │       ▼                                          │
        │  HostEngine (Lab L1–L4)                          │
        └───────┬───────────────────────────────┬──────────┘
                │ wss://host:8100               │
                │                               │
        ┌───────▼─────── WORKER 1 ──────┐   ┌───▼────── WORKER N ──────┐
        │  ClientConnector              │   │  ClientConnector         │
        │     ├ TerrariumRuntimeAdapter │   │     ├ …adapters…         │
        │     ├ TerrariumEventsAdapter  │   │     │                    │
        │     ├ TerrariumAttachAdapter  │   │     ▼                    │
        │     ├ TerrariumFilesAdapter   │   │  Terrarium               │
        │     ├ TerrariumSessionAdapter │   │     │                    │
        │     ├ StudioDeployAdapter     │   │     ▼                    │
        │     ├ StudioCatalogAdapter    │   │  Creatures               │
        │     ├ StudioIdentityAdapter   │   └──────────────────────────┘
        │     └ IdentityCache           │
        │        │                      │
        │        ▼                      │
        │  Terrarium                    │
        │        │                      │
        │        ▼                      │
        │  Creatures                    │
        └───────────────────────────────┘
```

Studio는 여전히 하나의 `TerrariumService` Protocol만 호출합니다. 그 뒤에서
`MultiNodeTerrariumService`가 fan-out하고 per-creature operation을 올바른 node로
route합니다. Studio는 Lab을 import하지 않습니다.

host process도 "coordination engine"에서 agent를 실행할 수 있습니다. 이는
cross-node channel routing과 worker target이 없는 recipe-spawned creature hosting을
위한 local Terrarium입니다. worker는 같은 `Terrarium` class, 같은 adapter, 같은
session store layout을 가진 동일한 process입니다. 차이는 connection을 받는 대신
바깥으로 연결한다는 설정뿐입니다.

## 왜 WebSocket인가

Lab transport는 gRPC, raw TCP, QUIC이 아니라 plain WebSocket입니다(production에서는
`wss://`). 이유는 셋입니다:

1. **Cloudflare / nginx / corporate proxy를 그대로 통과합니다.** TCP/443 hop 하나가
   전체 protocol을 운반합니다. 별도 firewall rule이나 signaling channel이 없습니다.
2. **Browser가 말할 수 있습니다.** Studio web UI와 worker client가 같은 wire format과
   envelope codec을 사용합니다. 향후 browser dashboard 자체가 Lab client가 될 수 있습니다.
3. **Bidirectional이고 message-framed입니다.** L2 envelope은 WebSocket binary frame
   안에 1:1로 들어갑니다. byte stream 위에서 message boundary를 다시 만들 필요가 없습니다.

WebSocket은 설계의 load-bearing 요소가 아닙니다. [transport layer](#l1-transport)는
작은 Protocol이고, 모든 test가 쓰는 `InProcTransport`도 이를 구현합니다. QUIC이나
Unix socket으로 바꾸려면 새 `_internal/transport_*.py`만 작성하면 됩니다.

## Packet system

두 Lab node 사이의 모든 byte는 **envelope**으로 frame됩니다. envelope은 protobuf나
gRPC가 아니라 custom입니다. 이유는 하나입니다. file bundle, session-event blob,
tokenizer state 같은 raw binary payload를 base64 inflation 없이 실어야 합니다.

### Wire format (L2)

```
+------------------ envelope on the wire ------------------+
| 4 bytes  big-endian uint32        header_len             |
+----------------------------------------------------------+
| header_len bytes                  msgpack-encoded header |
|   { from, to, kind, stream_id, seq, flags,               |
|     payload_len, sig_len }                               |
+----------------------------------------------------------+
| header.payload_len bytes          raw payload            |
+----------------------------------------------------------+
| header.sig_len bytes              raw signature          |
+----------------------------------------------------------+
```

header는 msgpack입니다. 작고, schema-flexible하며, 빠릅니다. payload는 arbitrary
bytes입니다. L4 codec이 해석 방식을 결정합니다.

구현은 `src/kohakuterrarium/laboratory/_internal/envelope.py`를 보세요.

### Four layers

| Layer | Concern | Key files |
|-------|---------|-----------|
| **L1** Transport | node 사이 byte stream(WebSocket 또는 in-proc) | `_internal/transport_ws.py`, `_internal/transport_inproc.py` |
| **L2** Envelope | framing, routing metadata, signature | `_internal/envelope.py` |
| **L3** Connection | handshake, heartbeat, addressing, membership | `_internal/host.py`, `_internal/client.py`, `_internal/protocol.py` |
| **L4** Verbs | user-visible delivery primitive + APP namespacing | `verbs.py` (`Channel`, `Topic`), `_internal/app.py` (`AppMessage`) |

### Envelope kinds

| Kind | Purpose |
|------|---------|
| `SEND` | point-to-point delivery(L4 `Channel.send`) — subscriber 사이 load-balanced |
| `BROADCAST` | pub-sub fan-out(L4 `Topic.publish`) — 모든 subscriber가 copy 수신 |
| `APP` | structured application message: `{namespace, type, body}` + optional request/response correlation |
| `ACK` | ack-required `SEND`에 대한 acknowledgement |
| `HELLO` / `WELCOME` / `HEARTBEAT` | connection lifecycle |
| `CONTROL` | framework-internal(subscribe, register_creature, …) |

Studio와 Terrarium이 wire 위에서 하는 거의 모든 일은 **APP** envelope입니다. APP은
namespace(예: `terrarium.runtime`, `studio.identity`, `terrarium.session.sync`),
type(namespace 안의 verb), msgpack body를 운반합니다. 양 끝은 namespace별 extension
handler를 등록합니다. 합의해야 하는 것은 dispatch table뿐입니다.

## Transparency goal 1: Studio는 하나의 system을 봅니다

Studio는 크리처가 in-process인지 remote machine인지 모릅니다.
`TerrariumService` Protocol(`src/kohakuterrarium/terrarium/service.py`)에는
`add_creature`, `list_creatures`, `chat`, `connect` 같은 method가 있습니다.
이를 만족하는 구현은 셋입니다:

- `LocalTerrariumService` — in-process Terrarium을 직접 호출합니다.
- `RemoteTerrariumService` — argument를 `terrarium.runtime` APP request로 pack하고,
  보내고, response를 unpack합니다. connected worker마다 instance 하나입니다.
- `MultiNodeTerrariumService` — `LocalTerrariumService` 하나와 worker별
  `RemoteTerrariumService`를 소유하며, `creature_id → home_node` registry로
  per-creature op를 route하고 global op를 fan-out합니다.

lab-host mode에서 Studio는 composite을 들고 있습니다. 예전엔
`engine.add_creature(...)`를 호출하던 Studio method가 이제
`service.add_creature(..., on_node="worker-1")`를 호출합니다. hop은 사라집니다.

## Transparency goal 2: Terrarium은 하나의 engine을 봅니다

Channel과 graph topology도 single-namespace입니다. worker-1의 크리처가
`send_channel("ch1", "hello")`를 호출하면 worker-2의 listener를 포함한 모든 listener에
전달되어야 합니다. 마치 두 크리처가 같은 process에 있는 것처럼 말입니다.
Lab은 두 메커니즘으로 이를 달성합니다:

- **Cross-node connect** (`terrarium/multi_node_replication.py`).
  사용자가 `service.connect(creatureA, creatureB)`를 호출하고 두 크리처가 다른
  worker에 있으면 host는 channel object를 양쪽 graph에 추가하고, sender worker의
  send-side와 receiver worker의 listen-side를 wire하며, `terrarium.broadcast`를 통해
  cross-subscribe합니다. 그러면 sender worker의 local send가 receiver worker로 fan-out되고,
  inject path가 local channel registry로 replay합니다. link는
  `service._cluster_links`에 `(node_id, graph_id)` pair의 `set[frozenset]`으로 기록됩니다.
- **Output-wiring forwarder** (`TerrariumOutputWireAdapter`).
  다른 worker의 크리처를 target으로 하는 output wire도 같은 broadcast adapter를 통해 해석됩니다.

Cross-node connect 이후 두 worker의 graph는 *cluster*가 됩니다. 여러 machine에 걸친
logical multi-creature graph입니다. host의 `MultiNodeTerrariumService`는 cluster set을
사용해 listing을 fold합니다(`list_creatures`는 union, `list_channels`는 name으로 dedup).
frontend는 각 worker가 자기 engine graph를 유지한다는 사실과 무관하게 하나의 connected
component를 봅니다.

Hot-plug도 같은 방식입니다. privileged creature가 호출할 수 있는 `group_add_node`는
runtime adapter에 닿고, recipe가 target node를 지정했는지에 따라 local spawn하거나
service를 통해 다른 worker로 route합니다.

## Sessions: event sync로 mirror됩니다

Lab에서 persistence가 동작하는 방식이 가장 독특한 설계입니다.

### Authoritative writer + read-side mirror

실행 중인 모든 크리처에는 정확히 하나의 **authoritative** `SessionStore`가 있습니다
(KohakuVault를 통한 SQLite 파일). 그것은 그 크리처를 host하는 worker에 있습니다.
session file당 writer는 하나입니다. 크리처가 생성하는 모든 event는 먼저 그 파일에 들어갑니다.

worker가 store를 attach하는 순간 **`SessionEventTee`**(`session/sync.py`)도 설치합니다.
tee는 store의 `meta`를 sync snapshot해 첫 wire message로 enqueue하고, store append
callback을 subscribe한 뒤, namespace `terrarium.session.sync`의 APP message(type `meta`
또는 `event`)로 모든 event를 host에 pump합니다.

host는 그 message를 받아 자기 session directory 아래 mirror store
(`<KT_CONFIG_DIR>/sessions/mirror/<graph_id>.kohakutr`)에 쓰는
**`SessionMirrorWriter`**를 실행합니다. mirror는 worker의 것과 동일한 실제
`SessionStore`이며, wire-driven stream에 대해 append-only로 열릴 뿐입니다.

Studio의 read API(history, viewer, search, fork)는 worker가 아니라 mirror를 읽습니다.
mirror는 local SQLite이므로 1만 event를 page할 때 page마다 round-trip하지 않습니다.

### Ordering and durability

- tee는 session별 outbound asyncio queue를 사용합니다. event는 append order로 host에
  전달됩니다. link가 끊기면 pump가 bounded backoff로 retry합니다. event는 buffer되고
  손실되지 않습니다.
- mirror writer는 meta key를 먼저 적용한 뒤 event를 append합니다. per-key write는
  분리되어 있어 key 하나가 실패해도 나머지를 abort하지 않습니다.
- host mirror file은 best-effort입니다. resume의 source of truth는 항상 worker local file입니다.

### 왜 이 설계인가

snapshot mirror가 아니라 event mirror인 이유는 둘입니다:

1. **Live reads.** Studio history viewer가 event 도착 즉시 보여줄 수 있습니다.
   polling도, 초 단위 eventual-consistency surprise도 없습니다.
2. **Disconnect survival.** worker가 대화 중 drop되어도 host는 disconnect 전까지의
   모든 event를 갖고 있으므로 history query에 계속 응답합니다. worker가 reconnect하면
   mirror는 이미 최신이고 tee는 다음 event부터 이어갑니다.

trade-off는 session이 두 곳에 산다는 것입니다. worker file을 항상 authoritative로
취급합니다. mirror는 read convenience이며, resume 때 worker로 다시 push하는 disk image이기도 합니다.

### 왜 session을 shard하지 않는가

각 creature/graph는 정확히 하나의 file을 갖습니다. per-event fan-out to multiple mirror는
다음 이유로 기각했습니다:

- KohakuVault의 SQLite append는 이미 빠릅니다(event당 약 50 µs).
- 하나의 file이 fork / search / viewer path를 단순하게 합니다.
- mirror는 faithful replica입니다. `cp`해서 아무 node에서나 resume할 수 있습니다.

## Resume: disk image를 다시 push합니다

Resume은 늘 그랬듯 `engine.adopt_session(path)`를 실행합니다. 다만 multi-node mode에서는
path가 host에 있고 engine은 worker에 있습니다. host가 그 간극을 메웁니다:

1. 사용자가 "Saved" tab에서 session을 고르고 **Resume on worker-1**을 클릭합니다.
   frontend는 `POST /api/sessions/{sid}/resume {"on_node": "worker-1"}`를 보냅니다.
2. route는 mirror file을 열고, in-memory write를 checkpoint하고, raw bytes를 읽어
   worker-1의 `terrarium.files` adapter에 `config://resume/` scope로 stream합니다.
3. bytes가 worker disk에 올라가면 route는 방금 push한 file의 absolute path로
   worker-1의 `terrarium.session.resume` adapter를 호출합니다.
4. worker adapter는 `engine.adopt_session(local_path)`를 호출합니다. 이는 meta를 읽고,
   single-creature 또는 multi-creature rebuild로 dispatch하고, store를 attach하고,
   adopted creature를 모두 start합니다.
5. worker의 `WorkerSessionAttacher`가 새 `SessionEventTee`를 설치합니다. 이후 event는
   처음부터 그 worker에서 spawn된 것처럼 host mirror로 흐릅니다.

### config snapshot이 meta에 사는 이유

Recipe-defined creature라면 recipe folder가 worker filesystem에 있으므로 worker는
`Agent.from_path(...)`를 호출할 수 있습니다. 하지만 inline-spawned creature(SDK case,
또는 `--home-dir`로 worker disk를 격리한 recipe)는 이 machine에 로드할 folder가 없을 수
있습니다. 어떤 node에서도 resume 가능하게 하려고 worker의 `_ensure_store_meta`
(`src/kohakuterrarium/laboratory/adapters/_worker_session.py`)는 `pack_agent_config`로
전체 `AgentConfig`를 capture해 `meta["config_snapshot"]`에 저장합니다. resume path
(`session/resume.py::_rebuild_agent`)는 folder가 있으면 `config_path`를 선호하고,
없으면 `unpack_agent_config(snapshot)`로 fallback합니다.

### Single-creature resume (CF-6 baseline)

```
host: read mirror bytes
host: terrarium.files.write_stream → worker (config://resume/<sid>.kohakutr)
host: terrarium.session.resume(path) → worker
worker: engine.adopt_session(path)
        → resume_into_engine → _resume_agent_into_engine
        → resume_agent (reads meta, rebuilds Agent, injects saved
          conversation + scratchpad + triggers, attaches store)
        → add_creature(rebuilt_creature)
        → attach_session(graph_id, store)
worker: WorkerSessionAttacher.attach(creature_id)
        → installs SessionEventTee for future events
host: register session in _meta; respond with the synthesized Session handle
```

### Multi-creature graph resume (CF-6 cluster)

여러 worker에 걸친 cluster는 `members` list를 넘깁니다:

```http
POST /api/sessions/{primary_sid}/resume
{
  "on_node": "worker-1",
  "members": [
    {"sid": "graph_abc", "on_node": "worker-1"},
    {"sid": "graph_def", "on_node": "worker-2"}
  ]
}
```

route는 모든 worker가 연결되어 있는지 먼저 검증하고, 각 member에 single-creature resume
flow를 실행한 뒤, 모든 member가 올라오면 cluster meta에 저장된 cross-node link마다
`service.connect`를 다시 발행합니다. 이렇게 `_cluster_links`가 다시 채워지고 channel
send가 이전과 같은 방식으로 fan-out됩니다. 응답은 `cluster_members`를 가진 combined
`Session` handle입니다.

cluster member list는 `stop_session` 시점에 각 member mirror meta에 저장되므로,
`members`가 생략되어도 어떤 saved file에서든 auto-discover할 수 있습니다.

**이 경로는 end-to-end test되어 있습니다.** `tests/e2e/test_multinode_journey.py`의
*32g CF-6 cluster resume* step은 w1의 alpha + w2의 bravo를 spawn하고, cross-node
channel을 형성하고, bridge를 통해 chat traffic을 흘리고, active session을 삭제한 뒤,
members API로 resume하여 `_cluster_links`가 다시 채워지고 chat이 계속 route되는지 검증합니다.

### Runtime topology mutations: snapshot + replay

Recipe(`terrarium.yaml`)는 graph가 시작할 topology를 설명합니다. recipe load 이후
사용자 또는 privileged tool이 추가한 channel/wire/removal은 engine의 in-memory
`GraphTopology`에만 있습니다. persist하지 않으면 close + resume마다 사라집니다.

엔진은 모든 mutation(`add_channel`, `remove_channel`, `connect`, `disconnect`,
`wire_creature`, `unwire_creature`) 뒤 현재 topology의 *full snapshot*을
`store.meta["runtime_topology"]`에 씁니다:

```
{
    "channels":     [{"name": str, "description": str}, ...],
    "listen_edges": {creature_id: [channel_name, ...]},
    "send_edges":   {creature_id: [channel_name, ...]}
}
```

resume 시 `_resume_terrarium_into_engine`은 recipe-described topology를 먼저
재구성하고, `topology_snapshot.replay(engine, sid)`로 saved snapshot에만 있는 channel과
wire를 추가합니다. snapshot은 delta log가 아니라 full snapshot이므로 user removal도
반영됩니다. 제거된 것은 snapshot에 없을 뿐입니다.

구현: `src/kohakuterrarium/terrarium/topology_snapshot.py`.
테스트: `tests/integration/test_runtime_topology_resume.py`.

### Known limits today

| Scenario | Status |
|----------|--------|
| 1 creature on 1 worker | ✅ tested (journey 32d) |
| Recipe-spawned multi-creature graph on coordination engine | ✅ uses standard `_resume_terrarium_into_engine` |
| Cluster of N=2 workers, 1 creature each, cross-node bridged | ✅ tested (journey 32g / CF-6) |
| Cluster of 3+ workers | ⚠ untested (same mechanism, just more members) |
| Cluster with multiple creatures per worker | ⚠ untested but should work — each worker's resume rebuilds its own graph independently |
| Per-creature `on_node` inside a recipe file | ❌ not supported — recipe schema has no node field. Compose manually via individual `add_creature(on_node=…)` + `service.connect` |
| Resume while a target worker is offline | ❌ returns 404 with the missing worker's name — operator must reconnect first |

## Identity: local-first

LLM credential은 cluster가 아니라 process별입니다. 1.5.x 기본값은 **local-first**입니다:

1. worker의 `IdentityCache.sync_api_key(provider)`는 먼저 worker 자신의
   `<KT_CONFIG_DIR>/api_keys.yaml`과 provider env var를 읽습니다.
2. miss일 때만 host가 `studio.identity`로 마지막 push한 값에 fallback합니다.
3. Codex OAuth token(`<KT_CONFIG_DIR>/codex-auth.json`)도 local first, host second입니다.
   **Codex token은 반드시 local이어야 합니다.** OAuth refresh가 process-bound라
   worker process에서 host token을 쓰려 하면 항상 user에게 다시 prompt합니다.

`--home-dir` flag(`kt serve`, `kt lab-client`)는 `KT_CONFIG_DIR`을 설정하므로 각 worker는
disk에 독립 credential store를 가질 수 있습니다.

Settings → Providers에서 사용자는 **Manage on:**으로 어느 node의 credential store를
편집할지 고릅니다. worker를 선택하고 key를 저장하면 Lab APP을 통해 worker의
`StudioIdentityAdapter`로 write가 전송되고, worker local file에 persist됩니다.
Codex login도 같습니다. worker를 선택하고 **Codex login**을 클릭하면 OAuth flow가
*그 worker*에서 실행되어 browser가 worker machine에서 열리고 token도 worker disk에
저장됩니다.

## Files, deployment, and sandboxing

- **`terrarium.files`** — Lab APP 위 scope-bounded file IO. scope 다섯 가지:
  `workspace://<creature>`, `memory://<creature>`, `package://<name>`,
  `recipe://<id>`, `config://`. >512 KB payload는 streamed read/write.
  idempotent atomic commit(채택된 SessionStore가 열고 있는 target file은 rewrite하지 않음 —
  `_op_write_commit` 참고).
- **`studio.deploy`** — `push_creature_bundle`: creature folder를 걷고, per-file SHA를
  계산하고, `terrarium.files`로 push한 뒤, `recipe://<name>/...`으로 atomic rename합니다.
  hash check 때문에 이미 recipe가 있는 worker는 다시 download하지 않습니다.
- **`terrarium.pty`** — worker shell session을 host-side WebSocket으로 proxy합니다.
  frontend terminal panel은 remote creature working directory에서도 그대로 동작합니다.
- worker filesystem이 path를 볼 수 없으면 path-form `add_creature("./my-creature/")`는
  거부됩니다. 먼저 `studio.deploy`로 bundle을 push하고 worker-side `recipe://` path로 spawn하세요.

## Cluster-wide fold

사용자는 dashboard에서 하나의 session을 열고, cluster가 세 worker에 걸쳐 있어도 **하나의**
chat과 **하나의** creature list를 봅니다. fold는 두 곳에서 일어납니다:

- **Listings** (`studio.sessions.cluster_fold`). saved-sessions list,
  active-sessions list, runtime-graph snapshot은 같은 cluster의 member를 primary sid 아래에
  union합니다(lexicographically smallest member sid = primary). frontend는 하나의 cluster를
  N개의 session으로 보지 않습니다.
- **Operational** (chat WebSocket, channel, memory, group tool). per-creature targeting은
  `_home` registry로 resolve되므로 caller가 creature name으로 address해도 `chat`과
  `inject_input`은 올바른 worker에 닿습니다.

## Glossary at a glance

| Term | Meaning |
|------|---------|
| **Lab / Laboratory** | `kohakuterrarium.laboratory` package; network layer. |
| **Host** | `kt serve --mode lab-host`를 실행하는 process. Studio + `HostEngine` 소유. coordination engine으로 agent를 host할 수도 있음. |
| **Worker** | `kt lab-client`를 실행하는 process. creature를 host하고 Lab adapter로 노출. |
| **Node** | host 또는 worker — Lab protocol을 말하는 누구나. `node_id`(`_host` 또는 client `--name`)로 address됨. |
| **Adapter** | 하나 이상의 APP namespace를 구현하는 class. 예: `TerrariumRuntimeAdapter`는 `terrarium.runtime` namespace를 serve. |
| **`TerrariumService`** | Studio가 호출하는 Protocol. 구현은 `Local`, `Remote`, `MultiNode`. |
| **Cluster** | cross-node-connected graph의 set. `MultiNodeTerrariumService._cluster_links`에서 추적. 사용자 관점의 하나의 logical session. |
| **Mirror** | worker session file의 host-side replica. `SessionEventTee` → `SessionMirrorWriter`로 채워짐. 모든 read API의 source. |
| **Cluster fold** | `_cluster_links` 위 union-find로 모든 member sid를 cluster primary sid에 mapping. frontend가 cluster를 list/address하는 모든 곳에서 사용. |

## Further reading

- [Laboratory guide](../guides/laboratory.md) — 실제 실행 방법.
- [Sessions](../guides/sessions.md) — single-node persistence 기본.
- [Terrarium](./multi-agent/terrarium.md) — Lab이 감싸는 engine.
