---
title: 메모리
summary: 세션 스토어에 대한 FTS5 + 벡터 메모리, 임베딩 프로바이더 선택, 그리고 검색 패턴.
tags:
  - guides
  - memory
  - embedding
---

# 메모리

지난 세션 이벤트를 검색하려는 독자를 위한 문서입니다 — CLI에서, Python에서, 또는 런타임의 에이전트로부터.

세션의 이벤트 로그는 작은 로컬 지식 베이스이기도 합니다. 그 위에 검색 인덱스를 구축하면 FTS 키워드 검색(무료, 빠름), 시맨틱 검색(임베더 필요), 그리고 키워드 적중 결과를 임베딩 유사도로 재정렬하는 하이브리드 검색을 얻을 수 있습니다. 에이전트는 내장 `search_memory` 도구를 통해 자신의 또는 다른 세션의 메모리를 질의할 수 있습니다.

개념 입문: [메모리와 컴팩션](../concepts/modules/memory-and-compaction.md), [세션](sessions.md).

## 무엇을 검색할 수 있나

`~/.kohakuterrarium/sessions/*.kohakutr`의 모든 이벤트는 검색 가능한 "블록"입니다: 사용자 입력, 어시스턴트 텍스트, 도구 호출, 도구 결과, 서브에이전트 출력, 채널 메시지. 블록은 처리 라운드별로 묶이므로, 검색 결과가 알맞은 순간으로 컨텍스트를 되돌려 줍니다.

검색은 다음을 담은 `SearchResult` 레코드를 반환합니다:

- `content` — 매칭된 텍스트
- `agent` — 그것을 생성한 크리처
- `block_type` — `text` / `tool` / `trigger` / `user`
- `round_num`, `block_num` — 세션 내 위치
- `score` — 매칭 품질
- `ts` — 타임스탬프

## 임베딩 프로바이더

세 가지 프로바이더가 있으며, 자신의 환경에 맞는 하나를 고르세요:

| 프로바이더 | 필요한 것 | 비고 |
|---|---|---|
| `model2vec`(기본값) | torch 불필요, 순수 NumPy | 극도로 빠르고 설치 용량이 가장 작습니다. 키워드 인접 검색에는 품질이 좋지만, 장문 시맨틱에는 약합니다. |
| `sentence-transformer` | `torch` | 느리지만 시맨틱 품질이 훨씬 강력합니다. GPU 친화적. |
| `api` | 네트워크 + API 키 | 원격 임베더(OpenAI, Jina, Gemini). 최고 품질, 호출당 과금. |
| `auto` | — | API가 가능하면 `jina-v5-nano`를 선호하고, 그렇지 않으면 `model2vec`으로 폴백합니다. |

프리셋 모델 이름(프로바이더 간 이식 가능):

- `@tiny` — 가장 작고/빠름
- `@base` — 기본 균형
- `@retrieval` — 검색에 맞춰 튜닝
- `@best` — 최고 품질
- `@multilingual`, `@multilingual-best` — 비영어 세션
- `@science`, `@nomic`, `@gemma` — 특화

Hugging Face 경로를 직접 전달할 수도 있습니다.

## 인덱스 구축

```bash
kt embedding ~/.kohakuterrarium/sessions/swe.kohakutr
```

명시적 옵션과 함께:

```bash
kt embedding swe.kohakutr \
  --provider sentence-transformer \
  --model @best \
  --dimensions 384
```

`--dimensions`는 Matryoshka 절단입니다 — 모델이 지원할 때 벡터를 즉석에서 줄이는 데 사용하세요.

증분: `kt embedding`을 다시 실행하면 새 이벤트만 인덱싱합니다.

## CLI에서 검색

```bash
kt search swe "auth bug"                # auto 모드 (벡터가 있으면 hybrid, 없으면 fts)
kt search swe "auth bug" --mode fts     # 키워드 전용
kt search swe "auth bug" --mode semantic
kt search swe "auth bug" --mode hybrid
kt search swe "auth bug" --agent swe -k 5
```

모드:

- **`fts`** — FTS5 위의 BM25. 임베딩 불필요. 가장 빠름. 리터럴 구문에 훌륭합니다.
- **`semantic`** — 순수 벡터 유사도. 인덱스 필요. 패러프레이즈에 훌륭합니다.
- **`hybrid`** — BM25 후보를 벡터 유사도로 재정렬. 둘 다 가능할 때 기본값.
- **`auto`** — 세션이 지원하는 가장 풍부한 모드를 선택합니다.

`-k`는 결과 수를 제한합니다. `--agent`는 테라리움 세션 안에서 하나의 크리처로 필터링합니다.

## 에이전트에서 검색

내장 `search_memory` 도구가 동일한 엔진을 컨트롤러에 노출합니다:

```yaml
# creatures/my-agent/config.yaml
tools:
  - read
  - write
  - search_memory
memory:
  embedding:
    provider: model2vec
    model: "@base"
```

LLM이 `search_memory`를 호출하면, 도구는 *현재* 세션의 인덱스 위에서 실행됩니다. 이것이 매끄러운 메모리 프리미티브입니다 — 에이전트는 명시적인 RAG 스캐폴딩 없이도 자신(또는 동료)이 이전 라운드에 말한 것을 조회할 수 있습니다.

도구 인자(형태이며, 구체적인 문법은 `tool_format`에 따라 다릅니다 — 기본 bracket 표기):

```
[/search_memory]
@@query=auth bug
@@mode=hybrid
@@k=5
@@agent=swe
[search_memory/]
```

*외부* 소스에 대한 RAG는, 직접 만든 커스텀 도구나 벡터 스토어를 호출하는 [프롬프트 플러그인](plugins.md)을 구축하세요.

## 크리처에서 메모리 설정하기

```yaml
memory:
  embedding:
    provider: model2vec       # 또는 sentence-transformer, api, auto
    model: "@retrieval"       # 프리셋 또는 HF 경로
```

이 블록을 가진 에이전트는 이벤트가 도착하는 대로 자동으로 인덱싱합니다 — `kt embedding` 호출이 필요 없습니다. 이 블록이 없는 에이전트는 임베딩되지 않은 세션을 유지합니다(여전히 FTS로 검색 가능).

## 프로그래밍 방식으로 들여다보기

```python
from kohakuterrarium.session.store import SessionStore
from kohakuterrarium.session.memory import SessionMemory
from kohakuterrarium.session.embedding import GeminiEmbedder

store = SessionStore("~/.kohakuterrarium/sessions/swe.kohakutr")
embedder = GeminiEmbedder("gemini-embedding-004", api_key="...")
memory = SessionMemory(store.path, embedder=embedder, store=store)

memory.index_events("swe")
results = await memory.search("refactor", mode="hybrid", k=5)
for r in results:
    print(f"{r.agent} r{r.round_num}: {r.content[:120]} ({r.score:.2f})")

store.close()
```

## 문제 해결

- **`No vectors in index`.** `kt embedding`을 먼저 실행하지 않고 `--mode semantic`을 실행했습니다. 인덱스를 구축하거나 `--mode fts`를 사용하세요.
- **`kt embedding`이 느림.** `sentence-transformer`는 기본적으로 CPU 바운드입니다. CUDA와 함께 torch를 설치하거나, `model2vec`으로 낮추세요.
- **프로바이더 설치 실패.** `kt embedding --provider model2vec`은 네이티브 의존성이 없어 어디서나 동작합니다. `sentence-transformer`는 `torch`가 필요하고, `api`는 프로바이더 SDK(`openai`, `google-generativeai` 등)가 필요합니다.
- **하이브리드 모드가 노이즈를 반환함.** `-k`를 낮추고, 패러프레이즈가 많은 질의에는 `hybrid`보다 `semantic`을, 리터럴 구문 질의에는 `fts`를 선호하세요.
- **search_memory가 아무것도 반환하지 않음.** 세션의 임베딩 설정이 없거나, 메모리 설정을 추가하기 전에 세션이 시작되었습니다 — `kt embedding`으로 다시 구축하세요.

## 함께 보기

- [세션](sessions.md) — 메모리가 그 위에 얹히는 `.kohakutr` 포맷.
- [플러그인](plugins.md) — 매끄러운 메모리 플러그인 패턴(`pre_llm_call` 검색).
- [레퍼런스 / CLI](../reference/cli.md) — `kt embedding`, `kt search` 플래그.
- [개념 / 메모리와 컴팩션](../concepts/modules/memory-and-compaction.md) — 설계 근거.
