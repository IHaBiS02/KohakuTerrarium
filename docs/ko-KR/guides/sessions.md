---
title: 세션과 재개
summary: .kohakutr 세션 파일이 동작하는 방식, 크리처를 재개하는 방법, 대화 기록을 재생하는 방법.
tags:
  - guides
  - session
  - persistence
---

# 세션

에이전트 실행을 영속화, 재개, 보관하는 독자를 위한 문서입니다.

세션은 실행의 운영 상태 — 대화, 이벤트, 서브에이전트 대화, 채널 기록, 스크래치패드, 작업(jobs), 재개 가능한 트리거, 설정 메타데이터 — 를 하나의 `.kohakutr` 파일로 담아냅니다. 크리처(creature)를 어느 시점에든 멈추고 정확히 멈춘 지점에서 재개할 수 있습니다.

개념 입문: [메모리와 컴팩션](../concepts/modules/memory-and-compaction.md), [세션과 환경](../concepts/modules/session-and-environment.md).

## `.kohakutr` 파일

`.kohakutr`은 아홉 개의 테이블을 가진 SQLite 데이터베이스(KohakuVault를 통해)입니다:

| 테이블 | 용도 |
|---|---|
| `meta` | 세션 메타데이터, 설정 스냅샷, 테라리움 토폴로지 |
| `state` | 에이전트별 스크래치패드, 턴 수, 누적 토큰 사용량, 재개 가능한 트리거 |
| `events` | 모든 텍스트 청크, 도구 호출, 트리거, 토큰 사용량 이벤트의 추가 전용(append-only) 로그 |
| `channels` | 채널 이름으로 키가 지정된 채널 메시지 기록 |
| `subagents` | 부모 + 이름 + 실행으로 키가 지정된 서브에이전트 대화 스냅샷 |
| `jobs` | 도구 및 서브에이전트 작업 레코드 |
| `conversation` | 에이전트별 최신 대화 스냅샷(빠른 재개용) |
| `fts` | 이벤트에 대한 FTS5 인덱스(`kt search`용) |
| `vectors` | 선택적 임베딩 컬럼(`kt embedding`이 채움) |

형식은 이벤트 데이터에 대해 추가 전용이며 KohakuVault의 자동 팩(auto-pack)을 통해 버전이 관리됩니다. 바이너리 아티팩트는 형제 디렉터리인 `<session>.artifacts/`에 존재할 수도 있으므로, 실행이 이미지나 기타 바이너리 출력을 생성했다면 `.kohakutr` 파일과 그 아티팩트 디렉터리를 함께 보관하세요.

## 세션이 저장되는 위치

```
~/.kohakuterrarium/sessions/<name>.kohakutr
```

`<name>`은 크리처/테라리움 이름과 타임스탬프로부터 자동 생성됩니다. `--session <path>`로 재정의하거나 `--no-session`으로 비활성화하세요.

## 무엇이 영속화되는가

각 턴마다 KohakuTerrarium은 다음을 기록합니다:

- **대화 스냅샷** — msgpack을 통한 원시 메시지 딕셔너리. `tool_calls`, 멀티모달 콘텐츠, 메타데이터를 보존합니다.
- **이벤트 로그** — 청크, 도구 호출, 서브에이전트 출력, 트리거 발화, 채널 메시지, 컴팩트, 인터럽트, 오류마다 하나의 항목. 이것이 정규 기록입니다.
- **서브에이전트 대화** — 서브에이전트가 파괴되기 전에 저장되므로, 사후에 그것이 무엇을 했는지 확인할 수 있습니다.
- **스크래치패드 및 채널 메시지** — 에이전트별, 채널별.
- **작업 레코드** — 장시간 실행되는 도구와 서브에이전트의 출력.
- **재개 가능한 트리거** — `resumable: True`인 모든 `BaseTrigger` 하위 클래스는 `state`로 직렬화되어 재개 시 복원됩니다.
- **설정 스냅샷** — 실행 시점의 완전히 해석된 설정으로, 디스크상의 설정이 바뀌었더라도 재개가 에이전트를 재구성할 수 있습니다.
- **바이너리 아티팩트** — 세션 파일 옆 `<session>.artifacts/` 아래에 기록된 생성 이미지 및 유사한 바이너리 출력.

## 재개하기

```bash
kt resume --last            # 가장 최근 세션
kt resume                   # 대화형 선택기 (가장 최근 10개 표시)
kt resume my-agent_20240101 # 이름 접두사로
kt resume ~/backup/run.kohakutr
```

재개는 자동 감지됩니다: 에이전트 세션은 단일 크리처를 마운트하고, 테라리움 세션은 전체 와이어링을 마운트하며 TUI 모드를 강제합니다.

플래그는 `kt run`과 동일합니다: `--mode`, `--llm`, `--log-level`, 그리고 작업 디렉터리를 재정의하는 `--pwd <dir>`.

재개가 하는 일:

1. `meta`에서 설정 스냅샷을 읽습니다.
2. 현재 디스크상의 설정을 다시 로드합니다(이후 변경한 프롬프트/도구 변경이 적용되도록).
3. 병합합니다: 설정 스냅샷은 세션 아이덴티티를 제공하고, 현재 설정은 실행 로직을 제공합니다.
4. 에이전트를 재구성하고, 동일한 `SessionStore`를 연결하고, 대화 스냅샷을 다시 주입하며, 스크래치패드/채널/트리거 상태를 재생합니다.
5. 컨트롤러를 새로 시작합니다. 이전 이벤트는 컨텍스트에 들어 있습니다.

이는 작은 설정 변동(LLM 교체, 프롬프트 변경)은 괜찮다는 뜻입니다. 구조적 변동(크리처 이름 변경, 활발히 사용 중이던 도구 제거)은 재생 오류를 일으킬 수 있습니다 — 완벽한 충실도가 필요하다면 세션을 원래 설정에 고정하세요.

## 인터럽트 및 재개 워크플로

```bash
kt run @kt-biome/creatures/swe
# 작업... 그리고 유휴 상태에서 Ctrl+C 두 번 (또는 Ctrl+D / /exit)
# 나중에:
kt resume --last
```

Rich CLI 모드에서 Ctrl+C는 활성 턴을 인터럽트합니다. 유휴 상태일 때 Ctrl+C를 두 번 누르면(또는 Ctrl+D / `/exit`) 깔끔하게 종료하면서 세션 스토어를 플러시하고 재개 힌트를 출력합니다. 강제 종료(SIGKILL)는 최종 플러시를 건너뛰지만, 추가 전용 쓰기 덕분에 가장 최근 상태는 여전히 디스크에 남아 있습니다.

## 세션 복사 또는 보관

```bash
# 백업
cp ~/.kohakuterrarium/sessions/swe_20240101.kohakutr ~/backups/
cp -r ~/.kohakuterrarium/sessions/swe_20240101.artifacts ~/backups/   # 존재하는 경우

# 옮긴 위치에서 재개
kt resume ~/backups/swe_20240101.kohakutr

# 전체 재개 없이 살펴보기 (읽기 전용 CLI는 준비 중; 지금은 Python 사용)
```

프로그래밍 방식 검사:

```python
from kohakuterrarium.session.store import SessionStore
store = SessionStore("~/backups/swe_20240101.kohakutr")
print(store.load_meta())
for agent, event in store.get_all_events():
    print(agent, event["type"])
store.close()
```

## 컴팩션

컴팩션은 컨텍스트가 가득 찰 때 대화를 축소합니다. 크리처별로 설정합니다:

```yaml
compact:
  enabled: true
  threshold: 0.8              # 컨텍스트가 윈도우의 80%에 도달하면 컴팩트
  target: 0.5                 # 컴팩션 후 50%를 목표로
  keep_recent_turns: 5        # 마지막 N개 턴은 항상 그대로 보존
  compact_model: gpt-4o-mini  # 요약 패스를 위한 더 저렴한 모델
```

컴팩션은 백그라운드에서 실행됩니다([concepts/modules/memory-and-compaction](../concepts/modules/memory-and-compaction.md) 참고) — 컨트롤러는 계속 실행되고, 새 요약이 준비되면 대화가 교체됩니다. 각 컴팩션은 이벤트로 로깅됩니다.

수동 컴팩션:

```
/compact
```

CLI/TUI 프롬프트에서. 긴 세션을 인계하거나 다른 실행에 컨텍스트로 넘기기 전에 유용합니다.

## 세션 나열 및 검색

`kt serve` 웹 UI와 `GET /api/sessions`는 사이드카 인덱스로 뒷받침됩니다 — `<session_dir>/.kt-index.kvault`에 있는 하나의 SQLite 파일로, 세션별 나열용 메타데이터(이름, 상태, 마지막 활동 타임스탬프, 에이전트, 미리보기 등)를 캐시하고 텍스트 컬럼에 대한 BM25 검색을 노출합니다. 이 파일과 직접 상호작용할 일은 없습니다. 서버 재시작과 서버가 다운된 동안 시작된 `kt run` 세션에 걸쳐 일관성을 유지합니다.

`GET /api/sessions`의 쿼리 매개변수:

| 매개변수 | 기본값 | 비고 |
|---|---|---|
| `limit` | `20` | 페이지 크기 |
| `offset` | `0` | 페이지 오프셋 |
| `search` | `""` | `name` / `preview` / `config_path` / `agents` / `pwd`에 대한 FTS5 쿼리 |
| `sort` | `last_active` | `last_active` \| `created_at` \| `name` \| `status` \| `relevance` |
| `order` | `desc` | `desc` \| `asc` |
| `status` | (없음) | 정확 일치 (`running`, `paused`, …) |
| `config_type` | (없음) | 정확 일치 (`agent`, `terrarium`) |
| `node_id` | (없음) | 정확 일치 — 어떤 lab 노드가 세션을 실행했는지로 필터 |
| `refresh` | `false` | 나열 전 증분 재조정 — `(mtime, size)`가 바뀐 파일만 다시 읽음 |
| `full_rescan` | `false` | 모든 파일 재읽기 강제(디스크상의 `.kohakutr`을 수동 편집한 후 사용) |

`sort=relevance`는 `search`가 설정되었을 때만 의미가 있습니다. 다른 정렬에서는 FTS 히트 집합을 먼저 수집한 다음 요청된 필드로 정렬합니다.

수동 리프레시 없이 인덱스가 동기 상태를 유지하는 방식:

- **푸시.** API 서버가 실행 중인 동안, 서버가 소유한 각 `SessionStore`는 디바운스를 두고(이벤트 20개마다 또는 5초마다, 둘 중 먼저 도달하는 쪽) 인덱스에 업데이트를 푸시하므로, 정상 사용 중에는 인덱스가 뒤처지지 않습니다.
- **시작 시 재조정.** 서버가 시작될 때마다 인덱스는 세션 디렉터리에 대해 핑거프린트 차이(fingerprint-diff) 패스를 수행하고 바뀐 파일만 다시 읽습니다. 최초 시작은 모든 파일을 전체 읽기하고(*부트스트랩* 단계) 성공했음을 기억합니다.
- **`?refresh=true`.** 동일한 증분 재조정을 주문형으로 트리거합니다 — 백업 `.kohakutr`을 세션 디렉터리에 복사한 직후에 유용합니다.

사이드카는 삭제해도 안전합니다: 다음 나열 시 `.kohakutr` 파일들로부터 다시 빌드됩니다. 인덱스 안에는 고유한 상태가 전혀 없습니다.

HTTP 계층 없이 프로그래밍 방식으로 나열하기:

```python
from kohakuterrarium.studio.persistence.session_index import (
    get_session_index_default,
)

index = get_session_index_default()
page = index.list(search="auth bug", sort="relevance", limit=10)
for row in page.rows:
    print(row["name"], row["last_active"], row["preview"])
```

## 메모리 검색

세션은 검색 가능한 지식 베이스이기도 합니다. 인덱스를 빌드한 후:

```bash
kt embedding ~/.kohakuterrarium/sessions/swe.kohakutr
kt search swe "auth bug"
```

에이전트 자체도 `search_memory` 도구로 검색할 수 있습니다. 전체 안내: [메모리](memory.md).

## 영속성 비활성화

가끔은 일회용 실행을 원할 때가 있습니다:

```bash
kt run @kt-biome/creatures/swe --no-session
```

`.kohakutr`이 생성되지 않습니다. 이는 또한 컴팩션이 디스크에서 이전 라운드를 복구하는 능력을 비활성화합니다(메모리 안에서는 여전히 컴팩트합니다).

## 문제 해결

- **컴팩션이 끝없이 실행되거나 OOM이 발생함.** 컴팩트 모델이 무거운 컨트롤러 모델과 동일합니다. `compact_model`을 저렴한 것(`gpt-4o-mini`, `claude-haiku`)으로 설정하세요.
- **재개 시 `tool not registered` 오류.** 크리처 설정이 바뀌었지만(도구가 제거됨) 대화가 여전히 그것을 참조합니다. `config.yaml`을 수동으로 편집해 도구를 다시 추가하거나, 새 세션을 시작하세요.
- **`kt resume`이 방금 본 세션을 찾지 못함.** 세션은 `~/.kohakuterrarium/sessions/`의 파일명에 대한 접두사로 해석됩니다. 파일 이름을 바꾸거나 옮겼다면 전체 경로를 전달하세요.
- **세션 복사 후 생성된 이미지가 사라짐.** `.kohakutr` 파일뿐 아니라 형제 디렉터리인 `<session>.artifacts/`도 함께 복사하세요.
- **큰 `.kohakutr` 파일.** 이벤트 로그는 추가 전용이라 긴 세션은 커집니다. 오래된 것을 보관하거나 작업을 여러 세션으로 분할하세요. 컴팩션은 활성 대화를 축소하지만 전체 이벤트 기록은 검색을 위해 유지합니다.
- **재개 시 서브에이전트 출력이 누락됨.** 서브에이전트 대화는 서브에이전트가 완료될 때 저장됩니다. 서브에이전트 진행 중에 부모가 인터럽트되었다면, 최신 스냅샷은 마지막 체크포인트에 영속화된 내용입니다.

## 함께 보기

- [메모리](memory.md) — 세션 기록에 대한 FTS, 시맨틱, 하이브리드 검색.
- [설정](configuration.md) — 컴팩션 레시피와 세션 플래그.
- [프로그래밍 방식 사용](programmatic-usage.md) — 커스텀 검사를 위한 `SessionStore` API.
- [개념 / 메모리와 컴팩션](../concepts/modules/memory-and-compaction.md) — 컴팩션이 동작하는 방식.
