---
title: CLI/UI 대응 관계
summary: 모든 `kt` 하위 명령과 그에 대응하는 프론트엔드 표면(또는 CLI 전용으로 남는 문서화된 이유).
tags:
  - guides
  - cli
  - desktop
  - reference
---

# CLI/UI 대응 관계

KohakuTerrarium의 `kt` CLI와 Vue 데스크톱 앱은 동일한 엔진의 두 얼굴입니다.
이 페이지는 둘 사이를 추측 없이 오갈 수 있도록 하는 **완전한 상호 참조**입니다.

범례:

- ✅ — UI에 출시됨; 데스크톱 앱을 벗어날 필요 없음.
- ⚠️ — 부분적; UI가 일반적인 경로는 다루지만, 엣지 케이스에는 여전히 CLI가
  필요함 (*비고*에 명시).
- 🔧 — 설계상 CLI 전용 (배포 / 운영). UI는 의도적으로
  이를 노출하지 않음.

## 아이덴티티 / 설정

| `kt` 동사 | UI 표면 | 상태 |
|---|---|---|
| `kt config provider list/add/edit/delete` | Settings → **Providers** | ✅ |
| `kt config llm list/show/add/edit/delete` | Settings → **Models** | ✅ |
| `kt config llm default <name>` | Settings → Models → 프리셋 편집기 → **Set as default** | ✅ |
| `kt model list/show/default` | Settings → **Models** (`config llm *`의 별칭) | ✅ |
| `kt config key list/set` | Settings → Providers → 인라인 키 필드 | ✅ |
| `kt config key delete` | Settings → Providers → 저장된 키 옆의 휴지통 | ✅ |
| `kt login codex` | Settings → Providers → Codex 행 → **Sign in with Codex** | ✅ |
| `kt login <openai/anthropic/...>` | Settings → Providers → 인라인 키 필드 (해당 프로바이더는 OAuth가 아닌 API 키 사용) | ✅ |
| `kt config mcp list/add/delete` | Settings → **MCP servers** | ✅ |
| `kt config mcp edit` | Settings → MCP servers → 행 **Edit** 버튼 → 모달 | ✅ |
| `kt config show / path` | Settings → **Advanced** → 파일 테이블 | ✅ |
| `kt config edit <name>` | Settings → Advanced → 파일 행의 **Edit** | ✅ |

## 세션

| `kt` 동사 | UI 표면 | 상태 |
|---|---|---|
| `kt list` (세션) | Sessions 탭 — 저장된 세션 목록 | ✅ |
| `kt resume <session>` | Sessions 탭 → 행 → **Resume** | ✅ |
| `kt search <session> <query> --mode --agent -k` | 세션 뷰어 → **Find** 탭 | ✅ |
| `kt embedding <session> --provider --model --dimensions` | Sessions 탭 → 행 케밥 메뉴 → **Build embeddings** (또는 Find 탭 빈 상태 배너) | ✅ |

## 패키지

| `kt` 동사 | UI 표면 | 상태 |
|---|---|---|
| `kt list` (카탈로그) | Catalog 탭 | ✅ |
| `kt info <agent_path>` | Catalog → 카드 → **Info** 드로어 | ✅ |
| `kt install <git/local/pypi>` | Catalog → **Install from URL** 모달 | ✅ |
| `kt uninstall <name>` | Catalog → 카드 → **Uninstall** | ✅ |
| `kt update [target] [--all]` | Catalog → 카드 → **Update**, 또는 툴바 **Update all** | ✅ |
| `kt edit @pkg/...` | Catalog → 카드 → **Edit files** 드로어 (앱 내 YAML 편집기) | ✅ |
| `kt extension list` | Extensions 탭 (최상위) | ✅ |
| `kt extension info <name>` | Extensions 탭 → 행 | ✅ |
| `kt mcp list --agent <path>` | Settings → MCP → 행 **Edit** 모달 → "Used by" 목록 | ✅ |

## 업데이트 / 셀프 업데이트

| `kt` 동사 | UI 표면 | 상태 |
|---|---|---|
| `kt self-update` | Settings → **Updates** | ✅ |
| `kt self-update --source/--spec` | Settings → Updates → 소스 선택기 | ✅ |
| `kt self-update --check-only / --dry-run` | Settings → Updates → **Check now** | ⚠️ (드라이런 UI 없음; 드물어서 CLI 전용으로 유지) |

## 정보 / 진단

| `kt` 동사 | UI 표면 | 상태 |
|---|---|---|
| `kt --version --verbose` | Settings → **About** → 진단 정보 패널 | ✅ |
| `kt serve logs --follow --lines --level` | Settings → About → **View server log** | ✅ |
| `kt serve status` | Settings → About → 데몬 섹션 | ✅ |
| `kt serve start/stop/restart` | 앱 자체**가** 데몬임; 암묵적으로 실행됨 | ✅ |

## Lab / 멀티 노드

| `kt` 동사 | UI 표면 | 상태 |
|---|---|---|
| `kt host` / `kt serve start --mode lab-host` | Settings → **Sites** (lab-host 모드에서만 표시) | ⚠️ (호스트 프로세스는 여전히 CLI / `kt service`로 실행) |
| `kt client` / `kt lab-client` | Settings → Sites → **Spawn client wizard**가 정확한 명령을 생성 | ⚠️ (워커 호스트의 터미널에 붙여 넣어야 함) |
| 워커 연결 해제 | Settings → Sites → 행 메뉴 → **Disconnect** | ✅ |
| 워커 차단 | Settings → Sites → 행 메뉴 → **Block** | ✅ |
| 페어링 토큰 회전 | Settings → Sites → **Rotate pairing token** | ✅ |

## 배포 / OS 서비스

| `kt` 동사 | UI 표면 | 상태 |
|---|---|---|
| `kt service install/uninstall/status/edit` | (없음) | 🔧 설계상 — systemd 유닛 설치는 서버에서 root로 실행됩니다. 운영자는 CLI 또는 Ansible / Docker를 사용합니다. |

## 함께 보기

- [데스크톱 UI 둘러보기](desktop-ui-walkthrough.md) — 각 탭의 가이드 투어.
- [앱 업데이트](app-update.md) — 전체 업데이트 흐름 내부 구조.
- [서빙 가이드](serving.md) — 데몬이 어떻게 구성되는지.
- [`kt --help`](../../README.md) — 터미널 측 레퍼런스.
