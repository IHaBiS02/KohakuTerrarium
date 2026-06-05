---
title: 메모리와 컴팩션
summary: 세션 store가 검색 가능한 memory 역할을 겸하는 방식과, non-blocking compaction이 context를 budget 안에 유지하는 방식입니다.
tags:
  - concepts
  - memory
  - compaction
---

# 메모리와 컴팩션

## 무엇인가

관련된 두 시스템입니다:

- **Memory.** `.kohakutr` 세션 파일은 runtime persistence이면서 동시에
  검색 가능한 knowledge base입니다. 모든 event는 full-text(FTS5)로 index되고,
  선택적으로 vector search에도 index됩니다. Agent는 `search_memory` 도구로
  자기 내부에서 이것을 query할 수 있습니다.
- **Compaction.** 오래 실행되는 크리처는 context window를 터뜨립니다.
  Auto-compaction은 컨트롤러를 멈추지 않고 background에서 오래된 turn을
  요약합니다. 에이전트는 과거가 압축되는 동안 계속 일합니다.

이는 하나의 질문, 즉 *크리처에 쌓인 history를 어떻게 할 것인가?*의 양면입니다.

## 왜 존재하는가

### Memory

대부분의 에이전트 프레임워크는 history를 transient하게 취급합니다. 현재 LLM
call을 위해 존재하고, "resume"을 위해 persist될 수도 있지만, 그 외에는
사라집니다. 이는 많은 signal을 버립니다. *같은* logged event가 다음을
구동할 수 있습니다:

- `kt resume`(작업 중이던 에이전트 재구성),
- `kt search`(사람이 무슨 일이 있었는지 살펴봄),
- 자기 history 위의 agent-side RAG(`search_memory`).

하나의 store, 세 소비자입니다.

### Compaction

Context window는 커지지만 충분히 빠르게 커지지는 않습니다. Compaction이 없으면
몇 시간 실행되는 크리처는 결국 벽에 부딪힙니다. 순진한 compaction은 요약하는
동안 에이전트를 멈춥니다. 에이전트 프레임워크에서 이는 "50k token이 2k로
바뀌는 동안 controller가 frozen"이라는 뜻입니다. ambient agent에는 받아들일
수 없습니다.

Non-blocking compaction은 background task에서 요약하고, turn 사이에 결과를
atomically splice합니다. 컨트롤러는 멈추지 않습니다.

## 어떻게 정의하는가

### Session store shape

`.kohakutr`는 KohakuVault를 통한 SQLite 파일이며 다음 table을 갖습니다:

- `meta` — session metadata, snapshot, config
- `events` — append-only event log
- `state` — scratchpad, counter, per-agent state
- `channels` — message history
- `conversation` — 빠른 resume을 위한 latest snapshot
- `subagents` — 서브에이전트 conversation snapshot
- `jobs` — tool/subagent execution record
- `fts` — event 위 full-text index
- (vector index, optional, embedding이 build되었을 때)

### Compaction contract

크리처에는 `compact` config block이 있습니다: `enabled`, `max_tokens`
(또는 auto-derived), `threshold`(budget의 N%에서 compaction 시작), `target`
(N%까지 compact), `keep_recent_turns`(절대 요약하지 않는 live zone),
optional `compact_model`(더 싼 summariser).

각 turn 끝에서 `prompt_tokens >= threshold * max_tokens`이면 compact manager가
background task를 시작합니다.

## 어떻게 구현하는가

- `session/store.py` — KohakuVault-backed persistent store.
- `session/output.py` — event를 쓰는 output consumer.
- `session/resume.py` — fresh agent로 replay.
- `session/memory.py` — FTS5 query와 vector search.
- `session/embedding.py` — embedding provider(model2vec / sentence-transformer / API).
- `core/compact.py` — atomic-splice trick을 가진 `CompactManager`.
  [impl-notes/non-blocking-compaction](../impl-notes/non-blocking-compaction.md)를 보세요.

Embedding provider(`kt embedding`):

- **model2vec** (기본값, torch 불필요; preset은 `@tiny`, `@best`,
  `@multilingual-best`, …)
- **sentence-transformer** (torch 필요)
- **api** (jina-v5-nano 같은 external embedding endpoint)

## 따라서 할 수 있는 것

- **어디서든 resume.** `kt resume` / `kt resume --last`가 몇 시간 전 interrupt된
  session을 이어받습니다.
- **Session 검색.** `kt search <session> <query>` — FTS, semantic, hybrid,
  auto-detect mode.
- **Agent-side RAG.** 에이전트가 turn 중 `search_memory`를 호출해 관련 prior
  event를 받고, context와 함께 계속합니다.
- **Ambient long run.** 며칠 실행되는 크리처도 context wall에 닿지 않습니다.
  compaction이 최신 N turn 위에 rolling summary를 유지합니다.
- **Cross-session memory.** 정교한 setup은 config에서 session store path를
  가져와 관련 크리처 사이에서 공유할 수 있습니다.

## 경계에 갇히지 마세요

Session persistence는 opt-out입니다(`--no-session`). Embedding은 opt-in입니다.
Compaction은 per-creature opt-out입니다. 크리처는 이것들 없이도 실행될 수
있습니다. memory는 편의이지 요구사항이 아닙니다.

## See also

- [impl-notes/session-persistence](../impl-notes/session-persistence.md) — dual-store 세부 사항.
- [impl-notes/non-blocking-compaction](../impl-notes/non-blocking-compaction.md) — atomic-splice algorithm.
- [reference/cli.md — kt embedding, kt search, kt resume](../../reference/cli.md) — command surface.
- [guides/memory.md](../../guides/memory.md) — how-to guide.
