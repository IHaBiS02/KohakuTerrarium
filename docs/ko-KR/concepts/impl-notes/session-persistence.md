---
title: 세션 영속성
summary: .kohakutr 파일 형식, 크리처별로 저장되는 내용, resume이 대화 상태를 재구성하는 방식을 설명합니다.
tags:
  - concepts
  - impl-notes
  - persistence
---

# 세션 영속성

## 이 문제가 해결하는 것

크리처의 history에는 서로 다른 요구를 가진 세 소비자가 있습니다:

1. **Resume.** crash 이후 또는 `kt resume --last` 이후 에이전트 상태를
   빠르게 재구성해야 합니다. 직렬화해야 하는 것은 최소한이기를 원합니다.
2. **사람의 검색.** 사용자가 `kt search <session> <query>`를 실행하고,
   모든 세부 사항에 대해 keyword + semantic search를 기대합니다.
3. **에이전트 측 RAG.** 실행 중인 에이전트가 턴 중 `search_memory`를
   호출하고 같은 것을 기대합니다.

하나의 store가 세 요구를 모두 만족해야 합니다. 형태를 잘못 고르면 그중
하나가 비싸지거나 불가능해집니다.

## 검토한 선택지

- **대화만 남기는 log.** resume은 싸지만 검색에는 최악입니다
  (도구 활동, 트리거 발화, 서브에이전트 출력이 없습니다).
- **전체 event log, snapshot 없음.** 검색에는 훌륭하지만 resume이 느립니다
  (모든 이벤트를 replay해야 합니다).
- **Snapshot only.** resume은 빠르지만 검색 history가 없습니다.
- **Dual store: append-only event log + per-turn conversation snapshot.**
  실제로 하는 일입니다.

## 실제로 하는 일

`.kohakutr` 파일은 KohakuVault를 통해 관리되는 SQLite database이며,
다음 table을 갖습니다:

- `events` — 모든 이벤트(text chunk, tool call, tool result, trigger fire,
  channel message, token usage)의 append-only log. 다시 쓰지 않습니다.
- `conversation` — 메시지 목록의 (agent, turn-boundary) snapshot마다 한 행
  (msgpack 사용, tool-call 구조 보존).
- `state` — scratchpad와 per-agent counter.
- `channels` — channel message history.
- `subagents` — 생성된 서브에이전트의 conversation snapshot. 파괴되기 전 저장됩니다.
- `jobs` — tool/subagent 실행 기록(status, args, result).
- `meta` — session metadata, config path, run identifier.
- `fts` — events 위의 SQLite FTS5 index(keyword search).
- Vector index(optional, 같은 store 아래) — 요청 시 `kt embedding`이 만듭니다.
- `*.artifacts/` sibling directory — 생성 이미지 같은 binary output. SQLite 안이
  아니라 `.kohakutr` 파일 옆에 저장됩니다.

### Resume path

1. `meta` → session id, config path, creature list를 로드합니다.
2. `conversation[agent]` snapshot → 에이전트의 `Conversation` object를 재구성합니다.
3. `state[agent]:*` → scratchpad를 복원합니다.
4. `type == "trigger_state"`인 event를 로드 → `from_resume_dict`로 trigger를 다시 만듭니다.
5. event를 output module의 `on_resume`에 replay → TTY 사용자에게 scrollback을 그립니다.
6. `subagents[parent:name:run]` → 서브에이전트 conversation을 다시 attach합니다.

### Search path

- FTS mode: `events` FTS5 match → block을 순서대로 반환합니다.
- Semantic mode: vector search → 가장 가까운 event.
- Hybrid mode: rank-fuse.
- Auto mode: vector가 있으면 semantic, 없으면 FTS.

### Agent-side RAG

`search_memory` 내장 도구는 CLI와 같은 search layer를 호출하고, 요청되면
agent name으로 filter하며, hit를 truncate한 뒤 tool result로 반환합니다.

## 보존되는 불변조건

- **Event는 immutable입니다.** append만 됩니다.
- **Snapshot은 per-turn입니다.** per-event가 아닙니다. Resume은 history에
  대해 O(N)이 아니라 snapshot에 대해 O(1)입니다.
- **직렬화할 수 없는 state는 config에서 다시 만듭니다.** Socket, pywebview
  handle, LLM provider session은 복원하지 않고 재생성합니다.
- **세션당 하나의 논리 bundle.** SQLite 파일이 primary unit이지만,
  binary artifact는 sibling `<session>.artifacts/` directory에 있을 수 있습니다.
- **Resume은 opt-out입니다.** `--no-session`은 store를 완전히 비활성화합니다.

## Listing sidecar

`.kohakutr` 파일이 source of truth이지만, *listing*에는 맞지 않는 형태입니다.
1000개 세션이 있는 설치에서 `GET /api/sessions`가 sidebar를 그리려고
SQLite 파일 1000개를 열면 안 됩니다. 그래서 write-through cache를 그 위에 둡니다:

```
<session_dir>/.kt-index.kvault   ← one SQLite file, three tables:
    entries  (KVault)   filename → packed SessionIndexEntry
    search   (TextVault) FTS5 over name / preview / config_path /
                        agents / pwd  (BM25 ranked)
    meta     (KVault)   schema_version, bootstrap_completed, …
```

`SessionIndexEntry`는 listing에 필요한 flat dict입니다. 필드는 `name`,
`last_active`, `status`, `config_type`, `node_id`, `terrarium_name`,
`preview`, `agents`, `parent_session_id`, `forked_children` 등이고,
`stat()`에서 가져온 `(mtime, size)` fingerprint를 함께 담습니다. 세션 파일당
한 행입니다. 이제 cold listing은 세션 수와 관계없이 파일 하나 open + table
scan 하나입니다. 검색도 FTS5 query 하나입니다.

### 인덱스가 정직하게 유지되는 방식

세 독립 경로가 disk의 파일과 entry를 동기화합니다. 어느 하나도 단독으로
load-bearing하지 않습니다:

1. **Push hook** (`session_index/hooks.py`). API server 자신이
   `SessionStore`를 소유하고 있으면, `SessionIndexHook`이 event stream을
   구독하고 debounce 후 entry를 다시 upsert합니다(20 event 또는 5초 중
   먼저 오는 것). 같은 store instance가 event를 쓰고 index를 갱신하므로
   lag가 없습니다.

2. **Pull reconcile** (`session_index/reconcile.py`). session directory를
   걷고, 모든 파일의 fingerprint를 얻고, 저장된 entry와 `(mtime, size)`가
   다른 파일(또는 entry가 없는 파일)만 열어 meta + preview를 다시 읽습니다.
   삭제된 파일은 index에서 제거됩니다. API가 `?refresh=true`로 노출하는
   fallback입니다. `?full_rescan=true`는 모든 파일을 강제로 다시 읽습니다.
   disk의 `.kohakutr`를 손으로 편집한 뒤 사용하세요.

3. **Startup reconcile**. `get_session_index_default` singleton은 process에서
   처음 열릴 때 reconcile을 실행합니다. 최초 open은 full reconcile(bootstrap)을
   하고 `bootstrap_completed` flag를 설정합니다. 이후 open(server restart)은
   incremental path를 실행해서, server가 내려가 있는 동안 다른 terminal의
   `kt run`이 만든 session도 자동으로 잡아냅니다. 여기서 실패해도 크게
   log하지만 server startup은 막지 않습니다. 오래된 data가 no service보다 낫습니다.

### 왜 sidecar인가(in-memory가 아니라)

- **Restart를 견딥니다.** 오래 실행되던 server가 list rebuild 중 crash해도,
  N file open으로 몇 분 걸리지 않고 fingerprint diff로 ms 단위에 재구성합니다.
- **이동을 견딥니다.** `mv ~/.kohakuterrarium/sessions /backup`은 sidecar도
  함께 옮깁니다. `/backup`에서 다음 listing은 즉시 끝납니다.
- **One open, one query.** 1000개 세션 listing은 SQLite open 하나 +
  `ORDER BY last_active LIMIT 20` 하나(또는 FTS5 match 하나)입니다.
  sidecar 전 경로는 첫 페이지를 그리기 위해서도 파일 1000개를 열었습니다.

Sidecar는 지워도 안전합니다. 다음 `get_session_index_default` 호출이 다시
만듭니다. 마이그레이션 경로가 없는 이유는 source of truth인 `.kohakutr`
파일 자체가 이미 갖고 있지 않은 schema가 sidecar에 없기 때문입니다.

## 코드에서의 위치

- `src/kohakuterrarium/session/store.py` — `SessionStore` API.
- `src/kohakuterrarium/session/output.py` — `SessionOutput`이 `OutputModule`
  protocol을 통해 event를 기록하므로 controller layer에 특별한 것이 필요 없습니다.
- `src/kohakuterrarium/session/artifacts.py` — artifact path resolution과 안전한 binary write.
- `src/kohakuterrarium/session/resume.py` — rebuild path.
- `src/kohakuterrarium/session/memory.py` — FTS와 vector query.
- `src/kohakuterrarium/session/embedding.py` — embedding provider.
- `src/kohakuterrarium/studio/persistence/session_index/` — listing sidecar:
  `entry.py`(row schema), `store.py`(KVault + TextVault wrapper),
  `reconcile.py`(fingerprint diff + parallel re-read), `hooks.py`
  (running SessionStore에서 live push), `__init__.py`
  (process-wide singleton + startup reconcile).
- `src/kohakuterrarium/api/routes/persistence/saved.py` — HTTP surface
  (`GET /api/sessions`, `DELETE /api/sessions/{name}`).

## See also

- [Memory and compaction](../modules/memory-and-compaction.md) — 개념적 그림.
- [Graph and sessions](graph-and-sessions.md) — terrarium merge/split 사이에서 session store가 재구성되는 방식과 resume에서 recipe가 source of truth인 이유.
- [reference/cli.md — kt resume, kt search, kt embedding](../../reference/cli.md) — 사용자 표면.
