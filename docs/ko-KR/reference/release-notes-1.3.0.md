---
title: v1.3.0 릴리스 노트
summary: KohakuTerrarium v1.3.0의 최종 릴리스 노트입니다.
tags:
  - reference
  - release
  - changelog
---

# KohakuTerrarium v1.3.0 릴리스 노트

릴리스 날짜: 2026-04-30

v1.3.0은 지금까지의 KohakuTerrarium 릴리스 중 가장 큰 릴리스입니다. 새
런타임 계층을 공개 API로 승격하고, Terrarium 위의 관리 계층으로 Studio를
추가하며, provider/session 동작을 강화하고, 최종 v1.3 설정 형태에 맞춰
문서를 새로 정비했습니다.

전체 비교: [`v1.2.0...v1.3.0`](https://github.com/Kohaku-Lab/KohakuTerrarium/compare/v1.2.0...v1.3.0)

## 주요 내용

### 새 공개 계층: Studio → Terrarium → Creature

이제 프레임워크는 세 가지 명확한 계층을 중심으로 문서화되고 노출됩니다.

- **Creature** — 자체 컨트롤러, 도구, 하위 에이전트, 트리거, 메모리,
  플러그인, I/O를 가진 독립 실행형 에이전트 런타임입니다.
- **Terrarium** — 그래프 토폴로지 안에서 creature를 호스팅하는 LLM 없는
  엔진입니다. 단독 creature는 하나의 creature로 된 그래프이고, 팀은
  채널로 연결된 연결 그래프입니다.
- **Studio** — 카탈로그, ID, 활성 세션, 저장된 세션 영속성, attach
  스트림, 편집기를 위한 엔진 위의 관리 파사드입니다.

이제 주요 import에는 다음이 포함됩니다.

```python
from kohakuterrarium import Studio, Terrarium, Creature, EngineEvent, EventFilter
```

프로그래밍 방식 임베딩 문서는 이제 `Studio`, `Terrarium`,
`Creature.chat()`을 먼저 다룹니다. 더 낮은 수준의 `Agent` 접근은 사용자
지정 출력 핸들러와 직접 이벤트 제어를 위해 계속 사용할 수 있습니다.

### 통합 Terrarium 엔진

Terrarium 런타임은 이제 같은 그래프 엔진을 통해 단독 및 다중 creature
작업 부하를 모두 처리합니다.

새로 추가되거나 확장된 기능은 다음과 같습니다.

- 하나의 creature 그래프를 위한 `Terrarium.with_creature(...)`.
- 다중 creature recipe를 위한 `Terrarium.from_recipe(...)`.
- 저장된 세션 채택을 위한 `Terrarium.resume(...)` / `adopt_session(...)`.
- 런타임 토폴로지 변경: hot-plug, connect, disconnect, graph merge/split.
- 엔진 수준의 채널 및 출력 wiring.
- lifecycle, text, activity, channels, topology, processing boundaries,
  session forks, errors에 대한 엔진 이벤트 구독.

### Studio 관리 파사드

`kohakuterrarium.studio`는 이제 API, 웹 대시보드, 임베딩 코드가 사용하는
중앙 관리 표면입니다.

Studio 네임스페이스가 다루는 범위는 다음과 같습니다.

- `studio.catalog` — 패키지, 기본 제공 항목, workspace creature/module,
  template, introspection.
- `studio.identity` — API key, Codex OAuth, LLM profile/backend/default,
  native-tool 설정, MCP, UI preference.
- `studio.sessions` — 활성 세션 lifecycle, creature별 chat/control/state,
  topology, wiring, plugin, model switching, memory search.
- `studio.persistence` — 저장된 세션 list/resolve/resume/fork/history/viewer,
  artifact, export.
- `studio.attach` — live chat, channel observer, log, trace, file, PTY attach
  policy.
- `studio.editors` — workspace creature/module CRUD, scaffolding, validator,
  template, YAML helper.

### 세션 뷰어, live trace, 영속성 개선

세션 스택에는 훨씬 풍부한 뷰어와 더 강력한 영속성 동작이 추가되었습니다.

- 턴, 토큰, 비용, 도구 호출, 오류, 압축, fork, attach된 에이전트에 대한
  세션 개요 요약.
- 대화 replay와 event/trace 뷰.
- 오래된 세션용 파생 rollup을 포함한 턴 rollup.
- Markdown/HTML/JSONL export.
- diff 및 lineage 뷰.
- provider가 생성한 파일을 위한 artifact route.
- 대시보드의 live trace/event stream UI.
- 하위 에이전트 token/cost 계산, 취소된 하위 에이전트 사용량, 구분된 하위
  에이전트 토큰 실행, replay 중복 제거, compact snapshot replay 수정.
- 프로세스 외부 reader가 최신 로그를 볼 수 있도록 하는 event cache flush
  gate와 turn-end flush.
- 긴 세션과 studio persistence 경로에서 KVault scan이 기본 10k-key 한계를
  우회합니다.

### Native Anthropic provider

v1.3.0은 공식 `anthropic` SDK를 사용하는 native Anthropic Messages API
provider를 추가합니다.

주요 동작은 다음과 같습니다.

- `backend_type: anthropic`은 이제 정식 backend type입니다.
- 기본 제공 Anthropic profile은 Anthropic의 OpenAI 호환 endpoint 대신
  native Messages API를 사용합니다.
- OpenAI 형태의 내부 메시지는 provider 경계에서 변환됩니다.
- Native Anthropic content block과 tool-use block은 KT message/tool-call
  record를 통해 왕복됩니다.
- streaming text, thinking delta, tool-use JSON delta, usage accounting,
  prompt-cache marker가 지원됩니다.
- `thinking`, `service_tier`, `top_k`, `top_p`, `stop_sequences`,
  `tool_choice`, `extra_headers` 같은 추가 Anthropic field를 전달할 수
  있습니다.

### Provider retry 및 recovery 강화

LLM 계층은 이제 provider 전반에서 retry/recovery primitive를 공유합니다.

개선 사항은 다음과 같습니다.

- 설정 가능한 retry class, delay, jitter, max retries를 가진 공통
  `RetryPolicy`.
- user error, overflow, rate limit, server error, transient transport
  failure, unknown failure에 대한 오류 분류.
- OpenAI 호환 provider, native Anthropic, Codex OAuth streaming에 대한 retry
  지원.
- no-status/httpx transport failure, 429, 전체 5xx 범위, `RemoteProtocolError`
  같은 Codex truncated stream에 대한 retry.
- 크기가 너무 큰 tool-output round를 위한 긴급 context-drop recovery.
- provider output에 대한 streaming surrogate 정리.
- KT 내부 image metadata가 upstream으로 전송되지 않도록 하는 OpenAI request
  정리.

### Notebook 도구

두 가지 새 기본 제공 도구가 Jupyter notebook을 지원합니다.

- `notebook_read`
- `notebook_edit`

이 도구들은 cell offset, 특정 ID, output rendering mode,
replace/insert/delete edit, strict/partial/best-effort policy, 제한된 diff,
변경된 code cell에 대한 기본 output clearing을 지원하는 보호된 notebook
검사와 순서 있는 cell edit를 제공합니다.

### Runtime budget plugin 최종 형태

런타임 예산은 이제 `budget`이라는 하나의 opt-in 기본 제공 플러그인이
소유합니다. 문서와 예시는 최종 v1.3 형태로 업데이트되었습니다.

```yaml
default_plugins: ["auto-compact"]
plugins:
  - name: budget
    options:
      turn_budget: [40, 60]
      tool_call_budget: [75, 100]
      walltime_budget: [300, 600]
```

이전의 분리된 이름(`budget.ticker`, `budget.alarm`, `budget.gate`),
`default-runtime` 팩 이름, 최상위 하위 에이전트 예산 필드는 v1.3 공개
API가 아닙니다. `compact.auto`는 플러그인 이름으로 유지되며
`auto-compact`는 기본 제공 팩으로 유지됩니다.

### 도구 런타임 및 MCP 업데이트

- `bash`와 `python`은 호출별 `timeout`을 지원합니다. `timeout: 0`은 해당
  호출에서 설정된 timeout을 비활성화합니다.
- 도구 출력 정규화는 executor 경계로 중앙화되었습니다.
- 텍스트 출력은 UTF-8 byte 기준 예산이 적용됩니다.
- 멀티모달 도구 출력은 logs/context에서 안전하게 렌더링됩니다.
- 원시 image data URL은 가능한 경우 session artifact에 영속화됩니다.
- native tool option 영속성/검증이 강화되었으며, 특히 private option과
  `image_gen` 주변이 강화되었습니다.
- MCP는 stdio, SSE, streamable HTTP transport 정규화와 connect timeout,
  native MCP tool schema를 지원합니다.

### Frontend 및 dashboard 업데이트

Vue dashboard에는 주요 session 및 studio 개선 사항이 추가되었습니다.

- Session viewer workspace.
- Overview, conversation, cost, diff, find, trace 탭.
- Live event stream store/composable.
- Trace timeline, filter, event row, event detail.
- Engine-backed session API.
- Multimodal edit rerun 및 scoped canvas 동작.
- rerun 이후 chat branch resync.
- native tool option validation.
- 영어, 중국어 간체, 중국어 번체, 일본어, 한국어, 독일어 UI 문자열 전반의
  locale coverage 확대.

## 호환성 및 마이그레이션 참고 사항

### Python API

- 새 임베딩 코드에는 `Studio`, `Terrarium`, `Creature`를 선호하세요.
- `Agent.from_path(...)`는 더 낮은 수준의 제어를 위해 계속 사용할 수
  있습니다.
- `Creature.chat(...)`은 실행 중인 engine-hosted creature를 위한 권장
  streaming text interface입니다.
- 호환성 serving wrapper는 계속 존재하지만, 새 API/dashboard 코드는
  Studio/Terrarium 서비스를 사용해야 합니다.

### Anthropic profile

- `backend_type: anthropic`은 native Anthropic provider를 선택합니다.
- OpenAI 호환 provider는 계속 `backend_type: openai`를 사용해야 합니다.
- Legacy inline Anthropic/OpenAI 호환 설정은 native Anthropic 동작으로
  설정되지 않은 한 호환성을 위해 계속 처리됩니다.

### Budget 설정

- Runtime budget 동작은 plugin이 소유합니다.
- turn, walltime, tool-call 축에는 `budget` 플러그인의 명시적인
  `plugins[].options`를 사용하세요.
- `max_iterations`는 별도의 legacy iteration cap이며 runtime `budget`
  plugin이 아닙니다.

### API/web 내부

- 기존 frontend client가 사용하는 public/legacy HTTP URL은 필요한 곳에서
  보존됩니다.
- Route 내부는 catalog/identity/session/persistence/attach service 쪽으로
  이동했습니다.
- private API route module을 import하는 외부 통합은 문서화된 HTTP endpoint
  또는 Python `Studio`/`Terrarium` API로 이동해야 합니다.

### 세션

기존 `.kohakutr` 세션은 개선된 replay, token/cost accounting, viewer
derivation, artifact handling, long-session scan의 이점을 받을 수 있습니다.

## 주요 수정 사항

- session event flushing 및 긴 KVault scan을 수정했습니다.
- parent/sub-agent가 공유하는 tool instance 전반에서 하위 에이전트 plugin
  hook이 누출되던 문제를 수정했습니다.
- `subagent-default`, `default`, `inherit`, `parent`가 literal model ID로
  provider에 도달하지 않고 parent LLM을 상속하도록 하위 에이전트 기본
  model sentinel 처리를 수정했습니다.
- provider retry 처리를 추가하여 일시적인 Codex OAuth stream 실패를
  수정했습니다.
- no-status/httpx provider retry 분류를 수정했습니다.
- Unicode surrogate streaming crash를 수정했습니다.
- Codex stream surrogate 정리를 수정했습니다.
- KT 내부 image metadata의 OpenAI payload 누출을 수정했습니다.
- 하위 에이전트 사용량에 대한 session viewer total을 수정했습니다.
- replay 중복과 compact snapshot 보존을 수정했습니다.
- 구분된 하위 에이전트 token run과 취소된 하위 에이전트 token run을
  수정했습니다.
- output-wiring self-trigger loop를 수정했습니다.
- rooted terrarium이 engine을 통해 실행되도록 수정했습니다.
- `kt serve` daemon bound-port reporting을 수정했습니다.
- 기본 제공 하위 에이전트 prompt와 Studio editor template이 wheel에
  포함되도록 package data를 수정했습니다.
- frontend branch/rerun syncing 및 multimodal canvas 동작을 수정했습니다.

## 패키징 및 릴리스 흐름

- Python package metadata는 `1.3.0`입니다.
- Frontend package metadata는 `1.3.0`입니다.
- 릴리스 workflow는 tag 기반입니다. `v1.3.0`을 push하면 GitHub Actions가
  frontend asset, wheel, sdist, desktop artifact를 빌드하고 PyPI에 게시하며
  GitHub release를 생성합니다.
- 로컬 `dist/` 출력은 릴리스의 source of truth가 아닙니다.

## 릴리스 준비 중 수행한 검증

- `ruff check src/ tests/` — 통과했습니다.
- `black --check src/ tests/` — 통과했습니다. Black은 알려진 Python
  3.13-versus-3.14 safety-check 경고를 출력했습니다.
- `pytest` — `4012 passed, 13 skipped, 1 warning`.
- `git diff --check` — 깨끗합니다.
- `npm run format:check --prefix src/kohakuterrarium-frontend` — 통과했습니다.
- `npm run build --prefix src/kohakuterrarium-frontend` — 기존 Vite
  chunk-size/component-name 경고와 함께 통과했습니다.
- `python -m build --wheel` — 기존 setuptools license deprecation 경고와
  함께 성공했습니다.
