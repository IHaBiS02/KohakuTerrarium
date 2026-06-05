---
title: 내장 기능
summary: 번들로 제공되는 도구, 하위 에이전트, 트리거, 입력, 출력의 인수 형태, 동작, 기본값입니다.
tags:
  - reference
  - builtins
---

# 내장 기능

KohakuTerrarium에 포함되어 제공되는 모든 내장 도구, 하위 에이전트,
입력, 출력, 사용자 명령, 프레임워크 명령, LLM 제공자, LLM 프리셋입니다.

도구와 하위 에이전트의 형태 차이는
[도구 모듈](../concepts/modules/tool.md) 및
[하위 에이전트 모듈](../concepts/modules/sub-agent.md)을 참조하세요.
작업 중심 도움말은 [크리처 가이드](../guides/creatures.md) 및
[사용자 정의 모듈 가이드](../guides/custom-modules.md)를 참조하세요.

## 도구

내장 도구 클래스는 `src/kohakuterrarium/builtins/tools/`에 있습니다.
크리처 config의 `tools:` 아래에 단순 이름으로 등록합니다.

### 셸과 스크립팅

**`bash`** — 셸 명령을 실행합니다. 사용 가능한 `bash`, `zsh`, `sh`,
`fish`, `pwsh` 중 첫 번째를 선택합니다. `KT_SHELL_PATH`를 따릅니다.
stdout과 stderr를 캡처하며 상한까지 잘립니다. 직접 실행됩니다.

- 인수: `command` (str), `working_dir` (str, 선택 사항),
  `timeout` (float, 선택 사항).

**`python`** — Python 하위 프로세스를 실행합니다. `working_dir`와
`timeout`을 따릅니다. 직접 실행됩니다.

- 인수: `code` (str), `working_dir`, `timeout`.

### 파일 작업

**`read`** — 텍스트, 이미지, PDF 콘텐츠를 읽습니다. 파일별 읽기 상태를
기록합니다. 이미지는 `base64` 데이터 URL로 반환됩니다. PDF 지원에는
`pymupdf`가 필요합니다. 직접 실행됩니다.

- 인수: `path` (str), `offset` (int, 선택 사항), `limit` (int, 선택 사항).

**`write`** — 파일을 생성하거나 덮어씁니다. 부모 디렉터리를 생성합니다.
파일을 먼저 읽지 않은 경우 덮어쓰기를 차단합니다(`new`인 경우 제외).
직접 실행됩니다.

- 인수: `path`, `content`, `new` (bool, 선택 사항).

**`edit`** — unified-diff(`@@`) 또는 검색/치환 형식을 자동 감지합니다.
바이너리 파일은 거부합니다. 직접 실행됩니다.

- 인수: `path`, `old_text`/`new_text` 또는 `diff`, `replace_all` (bool).

**`multi_edit`** — 한 파일에 순서가 있는 편집 목록을 적용합니다. 파일별로
원자적으로 처리됩니다. 모드: `strict`(모든 편집이 적용되어야 함),
`best_effort`(실패 항목 건너뜀), 기본값(부분 적용 후 보고). 직접 실행됩니다.

- 인수: `path`, `edits: list[{old, new}]`, `mode`.

**`glob`** — mtime 기준으로 정렬된 glob입니다. `.gitignore`를 따릅니다.
일찍 종료될 수 있습니다. 직접 실행됩니다.

- 인수: `pattern`, `root` (선택 사항), `limit` (선택 사항).

**`grep`** — 파일 전체에서 정규식 검색을 수행합니다. `ignore_case`를
지원합니다. 바이너리는 건너뜁니다. 직접 실행됩니다.

- 인수: `pattern`, `path` (선택 사항), `ignore_case` (bool),
  `max_matches`.

**`tree`** — 디렉터리 목록을 표시하며 markdown 파일에는 YAML frontmatter
요약을 포함합니다. 직접 실행됩니다.

- 인수: `path`, `depth`.

**`notebook_read`** — Jupyter 노트북(`.ipynb`)을 간결한 markdown 요약,
선택한 셀, 또는 원시 JSON으로 읽습니다. 직접 실행됩니다.

- 인수: `path`, `cell`, `include_outputs`, `mode`.

**`notebook_edit`** — 노트북 메타데이터를 보존하면서 Jupyter 노트북 셀을
교체, 삽입, 삭제, 추가합니다. 직접 실행됩니다.

- 인수: `path`, `cell`, `source`, `cell_type`, `action`.

### 구조화 데이터

**`json_read`** — dot-path로 JSON 문서를 읽습니다. 직접 실행됩니다.

- 인수: `path`, `query` (dot-path).

**`json_write`** — dot-path 위치에 값을 할당합니다. 필요하면 중첩 객체를
생성합니다. 직접 실행됩니다.

- 인수: `path`, `query`, `value`.

### 웹

**`web_fetch`** — URL을 markdown으로 가져옵니다. `crawl4ai` →
`trafilatura` → Jina proxy → `httpx + html2text` 순서로 시도합니다.
100k 문자 상한과 30초 제한 시간이 있습니다. 직접 실행됩니다.

- 인수: `url`.

**`web_search`** — DuckDuckGo 검색을 수행하고 markdown 형식의 결과를
반환합니다. 직접 실행됩니다.

- 인수: `query`, `max_results` (int), `region` (str).

### 제공자 네이티브 미디어

**`image_gen`** — 제공자 자체의 네이티브 이미지 백엔드를 통해 이미지를
생성하거나 편집합니다. 현재 Codex 기반 크리처에는
`disable_provider_tools: [image_gen]`로 제외하지 않는 한 자동 주입됩니다.
executor는 이를 실행하지 않습니다. 제공자가 구조화된 이미지 콘텐츠를
반환하고, session store가 생성된 파일을 session artifacts 디렉터리에
저장합니다.

- 인수: `prompt`, 그리고 명시적으로 연결한 경우 제공자별 조정값:
  `output_format`, `size`, `quality`, `action`, `background`.

### 상호작용과 메모리

**`ask_user`** — stdin을 통해 사용자에게 프롬프트를 표시합니다(CLI 또는
TUI만 해당). 상태를 가집니다.

- 인수: `question`.

**`think`** — 아무 작업도 하지 않습니다. 추론을 event log용 도구 이벤트로
보존합니다. 직접 실행됩니다.

- 인수: `thought`.

**`scratchpad`** — session 범위의 KV 저장소입니다. 한 session 안의
에이전트들이 공유합니다.

- 인수: `action` (`get` | `set` | `delete` | `list`), `key`, `value`.

**`search_memory`** — session의 인덱싱된 이벤트를 대상으로 FTS / semantic /
auto 검색을 수행합니다. 에이전트별 필터를 지원합니다.

- 인수: `query`, `mode` (`auto`/`fts`/`semantic`/`hybrid`), `k`,
  `agent`.

### 통신

**`send_message`** — 채널에 메시지를 내보냅니다. 먼저 크리처 로컬 채널을
해결한 뒤 환경의 공유 채널을 확인합니다. 직접 실행됩니다.

- 인수: `channel`, `content`, `sender` (선택 사항).

### 인트로스펙션

**`info`** — 임의 도구 또는 하위 에이전트에 대한 온디맨드 문서를
로드합니다. `src/kohakuterrarium/builtin_skills/` 아래의 skill manifest와
에이전트별 override에 위임합니다. 직접 실행됩니다.

- 인수: `target` (도구 또는 하위 에이전트 이름).

**`stop_task`** — 실행 중인 백그라운드 작업 또는 트리거를 id로
취소합니다. 직접 실행됩니다.

- 인수: `job_id`(임의 도구 호출의 job id, 또는 `add_timer`/`watch_channel`/`add_schedule`이 반환한 trigger id).

### 설정 가능한 트리거(`type: trigger`를 통해 도구로 노출)

각 universal trigger 클래스는
`modules/trigger/callable.py:CallableTriggerTool`을 통해 자체 도구로
감싸집니다. 크리처는 `tools:` 아래에 트리거의 `setup_tool_name`을
`type: trigger`와 함께 나열하여 opt in합니다. 도구 설명에는
`**Trigger** — ` 접두사가 붙어서, LLM이 이를 호출하면 오래 지속되는
부수 효과를 설치한다는 점을 알 수 있습니다. 세 도구 모두 설치된
trigger id를 즉시 반환하며, 트리거 자체는 백그라운드에서 실행됩니다.

**`add_timer`** (`TimerTrigger` 래핑) — 주기적 타이머를 설치합니다.

- 인수: `interval` (초, 필수), `prompt` (필수), `immediate` (bool, 기본값 false).

**`watch_channel`** (`ChannelTrigger` 래핑) — 이름 있는 채널을 수신합니다.

- 인수: `channel_name` (필수), `prompt` (선택 사항, `{content}` 지원), `filter_sender` (선택 사항).
- 자체 트리거를 방지하기 위해 에이전트 자신의 이름이 `ignore_sender`로 자동 설정됩니다.

**`add_schedule`** (`SchedulerTrigger` 래핑) — 시계에 맞춘 스케줄입니다.

- 인수: `prompt` (필수); `every_minutes`, `daily_at` (HH:MM), `hourly_at` (0-59) 중 정확히 하나.

### 그룹 도구

이 도구들은 호출자가 속한 [graph](../concepts/glossary.md#graph)를
변경하거나 검사합니다. 두 계층으로 나뉩니다.

**Basic** — graph의 모든 크리처에 등록됩니다. 도구 본문은 호출별로
게이트를 적용합니다(예: `group_send`는 권한 없는 호출자에게
privileged-recipient 규칙을 강제함).

- **`send_channel`** — 호출자가 전송하도록 연결된 채널에 메시지를
  브로드캐스트합니다. 인수: `channel`, `content`.
- **`group_send`** — 호출자 graph 안의 다른 크리처로 직접 point-to-point
  전송을 수행합니다(채널 우회). 권한 없는 호출자는 privileged recipient만
  대상으로 삼을 수 있습니다(worker는 supervisor에게 보고하며,
  peer-worker에게는 보고하지 않음). 인수: `target_creature_id`, `content`.

**Privileged** — [privileged node](../concepts/glossary.md#privileged-node)에만
등록됩니다.

- **`group_add_node`** — 호출자의 graph 안에 크리처를 생성합니다.
  인수: `config_path`(파일 또는 `@pkg/ref`), 선택 사항 `name`, `llm`,
  `pwd`. 새 크리처의 id를 반환합니다.
- **`group_remove_node`** — graph에서 크리처를 중지하고 제거합니다.
  해당 크리처가 bridge였다면 [auto-split](../concepts/glossary.md#auto-split--auto-merge)을
  트리거할 수 있습니다. 인수: `creature_id`.
- **`group_start_node`** / **`group_stop_node`** — 크리처를 제거하지 않고
  시작하거나 중지합니다. 인수: `creature_id`.
- **`group_channel`** — 채널 및 크리처별 wiring에 대한 CRUD입니다.
  인수: `action` ∈ `create` | `delete` | `wire` | `unwire`,
  `channel`, 선택 사항 `creature_id` 및 `direction`. Cross-graph wire는
  `Terrarium.connect`를 통해 라우팅되며 auto-merge될 수 있습니다.
- **`group_wire`** — output-wiring edge에 대한 CRUD입니다. 인수:
  `action` ∈ `add` | `remove`, 그리고 edge spec(`from`, `to`, 선택 사항
  `with_content`, `prompt`).
- **`group_status`** — 호출자의 graph 스냅샷입니다. 크리처(상태, 권한,
  parent 포함), 채널(history pointer, 연결된 크리처 포함), output wire,
  그리고 생성 가능한 catalog를 포함합니다. 인수: 없음.

---

## 하위 에이전트

제공되는 하위 에이전트 config는 `src/kohakuterrarium/builtins/subagents/`
아래에 있습니다. 크리처 config의 `subagents:` 아래에서 이름으로
참조합니다.

모든 내장 하위 에이전트는 `default_plugins: ["auto-compact"]`와 통합
`budget` 플러그인을 최소 런타임 옵션으로 로드합니다. turn soft/hard는
`40/60`, tool-call soft/hard는 `75/100`이며 walltime budget은 없습니다.

| 이름 | 도구 | 목적 |
|---|---|---|
| `worker` | `read`, `write`, `bash`, `glob`, `grep`, `edit`, `multi_edit` | 버그 수정, 리팩터링, 검증 실행. |
| `coordinator` | `send_message`, `scratchpad` | 분해 → dispatch → 집계. |
| `explore` | `glob`, `grep`, `read`, `tree`, `bash` | 읽기 전용 탐색. |
| `plan` | `explore` tools + `think` | 읽기 전용 계획 수립. |
| `research` | `web_search`, `web_fetch`, `read`, `write`, `think`, `scratchpad` | 외부 조사. |
| `critic` | `read`, `glob`, `grep`, `tree`, `bash` | 코드 리뷰. |
| `response` | `read` | 사용자 대상 문안 생성기. 일반적으로 `output_to: external`입니다. |
| `memory_read` | memory folder에 대한 `tree`, `read`, `grep` | 에이전트 메모리에서 회상. |
| `memory_write` | `tree`, `read`, `write` | 발견 내용을 메모리에 영속화. |
| `summarize` | (도구 없음) | handoff 또는 reset을 위해 대화를 압축. |

---

## 입력

제공되는 입력 모듈은 `src/kohakuterrarium/builtins/inputs/` 아래에
있습니다.

**`cli`** — Stdin 프롬프트입니다. 옵션: `prompt`, `exit_commands`.

**`cli_nonblocking`** — 표면은 `cli`와 같지만 키 입력 사이에 event loop로
제어를 돌려줍니다(input 중 트리거가 발화할 때 유용함).

**`none`** — 입력이 없습니다. 트리거 전용 에이전트에 사용합니다.

Audio/ASR 구현은 내장 기능이 아닙니다. 대화형 예제는
`examples/agent-apps/conversational/custom/` 아래에 opt-in
`ASRModule`/Whisper custom 입력 파일을 제공합니다. `type: custom`으로
로드하세요.

두 가지 추가 입력 유형은 동적으로 해석됩니다.

- `tui` — TUI 모드에서 실행할 때 Textual 앱이 마운트합니다.
- `custom` / `package` — `module` + `class` 필드를 통해 로드됩니다.

---

## 출력

제공되는 출력 모듈은 `src/kohakuterrarium/builtins/outputs/` 아래에
있습니다.

**`stdout`** — stdout에 출력합니다. 옵션:
`prefix`, `suffix`, `stream_suffix`, `flush_on_stream`.

**`stdout_prefixed`** — 줄마다 prefix를 붙이는 `stdout`입니다. 보조 출력을
태그하는 데 유용합니다.

**`console_tts`** — 합성된 텍스트를 설정 가능한 `char_delay`로 문자 단위로
출력하는 콘솔 전용 TTS shim입니다. 데모와 테스트용이며 오디오 백엔드는
없습니다.

**`dummy_tts`** — 출력 없이 일반적인 TTS lifecycle 이벤트를 발생시키는
무음 TTS입니다. 테스트에 유용합니다.

추가 라우팅 유형:

- `tui` — Textual TUI widget tree로 렌더링합니다.
- `custom` / `package` — `module` + `class`를 통해 로드됩니다.

일반 `tts` registry key는 없습니다. 실제 TTS 백엔드(Fish, Edge,
OpenAI 등)는 `TTSModule`의 하위 클래스인 custom/package 출력으로
제공됩니다.

---

## 사용자 명령

입력 모듈 안에서 사용할 수 있는 slash command입니다.
`src/kohakuterrarium/builtins/user_commands/` 아래에 있습니다.

| 명령 | 별칭 | 목적 |
|---|---|---|
| `/help` | `/h`, `/?` | 명령 목록을 표시합니다. |
| `/status` | `/info` | 모델, 메시지 수, 도구, job, compact 상태. |
| `/clear` | | 대화를 지웁니다(session log에는 이력이 유지됨). |
| `/model [name]` | `/llm` | 현재 모델을 표시하거나 profile을 전환합니다. 정규 `provider/name[@variations]`를 허용합니다. |
| `/compact` | | 수동 context compaction. |
| `/regen` | `/regenerate`, `/retry` | 마지막 assistant turn을 sibling branch로 다시 실행합니다. |
| `/edit <message_index> <new content>` | — | 과거 사용자 메시지를 편집하고 그 지점부터 새 branch로 다시 실행합니다. |
| `/branch [<turn> <branch_id>\|latest]` | `/br` | regen/edit 대안에 대한 live branch를 나열하거나 전환합니다. |
| `/fork [event_id] [--name name]` | — | 대체 탐색을 위해 현재 session을 새 `.kohakutr` 파일로 복사합니다. |
| `/plugin [list\|enable\|disable\|toggle] [name]` | `/plugins` | 플러그인을 검사하거나 토글합니다. |
| `/skill [list\|enable\|disable\|toggle\|show] [name]` | `/skills` | procedural skill을 검사하거나 토글합니다. |
| `/<skill-name> [args]` | — | 활성화된 procedural skill에 대한 사용자 호출 경로입니다. 같은 이름을 가리는 내장 slash command가 없어야 합니다. |
| `/exit` | `/quit`, `/q` | 정상 종료합니다. 웹에서는 force flag가 필요할 수 있습니다. |

---

## 프레임워크 명령

LLM이 도구 호출 대신 내보낼 수 있는 inline directive입니다. 프레임워크와
직접 통신합니다(도구 왕복 없음). `src/kohakuterrarium/commands/` 아래에
정의되어 있습니다.

프레임워크 명령은 도구 호출과 **같은 syntax family**를 사용합니다. 즉,
크리처에 설정된 `tool_format`(bracket / XML / native)을 따릅니다. 기본
bracket 형식과 bare-identifier placeholder는 다음과 같습니다.

- `[/info]tool_or_subagent[info/]` — 도구, 하위 에이전트, 또는 procedural skill의 문서를 온디맨드로 로드합니다.
- `[/read_job]job_id[read_job/]` — 백그라운드 job의 출력을 읽습니다. 본문에서 `--lines N` 및 `--offset M`을 지원합니다.
- `[/jobs][jobs/]` — 실행 중인 job과 ID를 나열합니다.
- `[/wait]job_id[wait/]` — 백그라운드 job이 끝날 때까지 현재 turn을 차단합니다.
- `[/skill]skill_name [args][skill/]` — 명시적 호출을 위해 procedural skill 본문을 모델에 반환합니다.

명령 이름은 도구 이름과 namespace를 공유합니다. job 출력을 읽는 명령은
`read` 파일 읽기 도구와 충돌하지 않도록 `read_job`이라고 합니다.
`src/kohakuterrarium/commands/` 아래에 정의되어 있습니다.

---

## LLM 제공자

내장 제공자 유형(백엔드):

| 제공자 | 백엔드 유형 | 전송 | 비고 |
|---|---|---|---|
| `codex` | `codex` | Codex OAuth (ChatGPT subscription) | `kt login codex`; `CodexOAuthProvider`를 통해 라우팅됩니다. `image_gen` 같은 provider-native tool 지원을 포함합니다. |
| `openai` | `openai` | OpenAI `/chat/completions` | API-key 인증(`OPENAI_API_KEY`). |
| `openrouter` | `openai` | OpenRouter 대상 OpenAI-compat | API-key 인증(`OPENROUTER_API_KEY`); 통합 `reasoning` param. |
| `anthropic` | `anthropic` | Anthropic-compatible Messages API | API-key 인증(`ANTHROPIC_API_KEY`). 공식 `anthropic` SDK를 사용합니다. Claude별 knob은 `extra_body`(`thinking.*`, `output_config.*`)를 통해 전달됩니다. 비활성화하지 않으면 prompt-caching marker가 자동 적용됩니다. |
| `gemini` | `openai` | Google의 OpenAI-compat endpoint | API-key 인증(`GEMINI_API_KEY`). |
| `mimo` | `openai` | Xiaomi MiMo | `kt login mimo`. |

정규 backend type은 `openai`, `anthropic`, `codex`입니다. 기존
`codex-oauth` backend type 값은 읽을 때 자동으로 마이그레이션됩니다
([설정 레퍼런스](configuration.md#llm-profiles-kohakuterrariumllm_profilesyaml) 참조).

## LLM 프리셋

`src/kohakuterrarium/llm/presets.py`에 포함되어 제공됩니다. `llm:` 또는
`--llm` 값으로 사용합니다.

명명 규칙(2026-04 리팩터 이후):

- Direct / native-API variant가 기본 이름입니다
  (`claude-opus-4.7`, `gemini-3.1-pro`, `mimo-v2-pro`).
- OpenRouter로 라우팅되는 variant는 `-or` suffix를 사용합니다
  (`claude-opus-4.7-or`).
- OpenAI는 예외입니다. `gpt-5.4`는 **Codex OAuth** 제공자에 계속
  바인딩됩니다. 직접 OpenAI API variant는 `-api`, OpenRouter는
  `-or`를 사용합니다.
- 기존 이름(`claude-opus-4.6-direct`, `or-gpt-5.4`,
  `gemini-3.1-pro-direct`, `mimo-v2-pro-direct`, …)은 alias로 유지되어
  기존 config가 계속 동작합니다.

### Codex OAuth를 통한 OpenAI

- `gpt-5.5`
- `gpt-5.4` (별칭: `gpt5`, `gpt54`)
- `gpt-5.3-codex` (`gpt53`)
- `gpt-5.1`
- `gpt-4o-codex` (별칭: `gpt4o`, `gpt-4o`)
- `gpt-4o-mini-codex` (별칭: `gpt-4o-mini`)

### OpenAI 직접 API (`-api` 접미사)

- `gpt-5.4-api` (기존 별칭: `gpt-5.4-direct`)
- `gpt-5.4-mini-api` (`gpt-5.4-mini-direct`)
- `gpt-5.4-nano-api` (`gpt-5.4-nano-direct`)
- `gpt-5.3-codex-api` (`gpt-5.3-codex-direct`)
- `gpt-5.1-api` (`gpt-5.1-direct`)
- `gpt-4o-api` (`gpt-4o-direct`)
- `gpt-4o-mini-api` (`gpt-4o-mini-direct`)

### OpenRouter를 통한 OpenAI (`-or` 접미사)

- `gpt-5.4-or` (기존 별칭: `or-gpt-5.4`)
- `gpt-5.4-mini-or` (`or-gpt-5.4-mini`)
- `gpt-5.4-nano-or` (`or-gpt-5.4-nano`)
- `gpt-5.3-codex-or` (`or-gpt-5.3-codex`)
- `gpt-5.1-or` (`or-gpt-5.1`)
- `gpt-4o-or` (`or-gpt-4o`)
- `gpt-4o-mini-or` (`or-gpt-4o-mini`)

### Anthropic Claude 직접 연결 (접미사 없음 — 기본)

네이티브 Anthropic-compatible Messages API를 통해 라우팅됩니다. Effort는
`extra_body.output_config.effort`를 통해 전달됩니다.

- `claude-opus-4.7` (별칭: `claude-opus`, `opus`)
- `claude-opus-4.6` (기존 별칭: `claude-opus-4.6-direct`)
- `claude-sonnet-4.6` (별칭: `claude`, `claude-sonnet`, `sonnet`; 기존 별칭: `claude-sonnet-4.6-direct`)
- `claude-haiku-4.5` (별칭: `claude-haiku`, `haiku`; 기존 별칭: `claude-haiku-4.5-direct`)

### OpenRouter를 통한 Anthropic Claude (`-or` 접미사)

- `claude-opus-4.7-or`
- `claude-opus-4.6-or`
- `claude-sonnet-4.6-or`
- `claude-sonnet-4.5-or`
- `claude-haiku-4.5-or`
- `claude-sonnet-4-or` (기존 별칭: `claude-sonnet-4`)
- `claude-opus-4-or` (기존 별칭: `claude-opus-4`)

### Google Gemini Direct (OpenAI-compat)

- `gemini-3.1-pro` (별칭: `gemini`, `gemini-pro`; 기존 별칭: `gemini-3.1-pro-direct`)
- `gemini-3-flash` (`gemini-flash`; 기존 별칭: `gemini-3-flash-direct`)
- `gemini-3.1-flash-lite` (`gemini-lite`; 기존 별칭: `gemini-3.1-flash-lite-direct`)

### OpenRouter를 통한 Google Gemini (`-or` 접미사)

- `gemini-3.1-pro-or`
- `gemini-3-flash-or`
- `gemini-3.1-flash-lite-or`
- `nano-banana` (image-generation model, OpenRouter)

### Google Gemma (OpenRouter)

- `gemma-4-31b` (별칭: `gemma`, `gemma-4`)
- `gemma-4-26b`

### Qwen (OpenRouter)

- `qwen3.5-plus` (`qwen`)
- `qwen3.5-flash`
- `qwen3.5-397b`
- `qwen3.5-27b`
- `qwen3-coder` (`qwen-coder`)
- `qwen3-coder-plus`

### Moonshot Kimi (OpenRouter)

- `kimi-k2.5` (`kimi`)
- `kimi-k2-thinking`

### MiniMax (OpenRouter)

- `minimax-m2.7` (`minimax`)
- `minimax-m2.5`

### Xiaomi MiMo 직접 연결 (접미사 없음 — 기본)

- `mimo-v2-pro` (`mimo`; 기존 별칭: `mimo-v2-pro-direct`)
- `mimo-v2-flash` (기존 별칭: `mimo-v2-flash-direct`)

### OpenRouter를 통한 Xiaomi MiMo (`-or` 접미사)

- `mimo-v2-pro-or`
- `mimo-v2-flash-or`

### GLM (Z.ai, OpenRouter)

- `glm-5`
- `glm-5-turbo` (별칭: `glm`)

### xAI Grok (OpenRouter)

- `grok-4` (`grok`)
- `grok-4.20`
- `grok-4.20-multi`
- `grok-4-fast` (`grok-fast`)
- `grok-4.1-fast`
- `grok-code-fast` (`grok-code`)
- `grok-3`
- `grok-3-mini`

### Mistral (OpenRouter)

- `mistral-large-3` (별칭: `mistral`, `mistral-large`)
- `mistral-medium-3.1` (`mistral-medium`)
- `mistral-medium-3`
- `mistral-small-4` (`mistral-small`)
- `mistral-small-3.2`
- `magistral-medium` (`magistral`)
- `magistral-small`
- `codestral`
- `devstral-2` (`devstral`)
- `devstral-medium`
- `devstral-small`
- `pixtral-large`
- `ministral-3-14b` (`ministral`)
- `ministral-3-8b`

프리셋 token window(`max_context` / `max_output`)는 프리셋별로 설정됩니다.
정확한 값은 `src/kohakuterrarium/llm/presets.py` 또는
`kt config llm show <name>`을 확인하세요. `controller.max_tokens`는
`max_output`을 override합니다. compaction window를 조정하려면
`compact.max_tokens`를 설정하세요.

내장 프리셋 병합은 설치된 패키지가 기여한 `llm_presets`도 가져옵니다.
[configuration.md — package manifest](configuration.md#package-manifest-kohakuyaml)를
참조하세요.

## Variation group

Variation group은 하나의 프리셋이 항목을 복제하지 않고 여러 knob을
노출할 수 있게 합니다. `llm:` / `--llm`에서 `preset@group=option`
축약형으로 선택하거나 `controller.variation_selections`를 통해 선택합니다.
[설정 레퍼런스 — variation selector](configuration.md#variation-selector)를
참조하세요.

여기에 나열되지 않은 프리셋에는 variation group이 없으며 기본값이
고정되어 있습니다.

### OpenAI — Codex OAuth

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `gpt-5.5` | `reasoning` | `none`, `low`, `medium`, `high`, `xhigh` |
| `gpt-5.5` | `speed` | `normal`, `fast` (`service_tier: priority`에 매핑됨) |
| `gpt-5.4` | `reasoning` | `none`, `low`, `medium`, `high`, `xhigh` |
| `gpt-5.4` | `speed` | `normal`, `fast` (`service_tier: priority`에 매핑됨) |
| `gpt-5.3-codex` | `reasoning` | `none`, `low`, `medium`, `high`, `xhigh` |
| `gpt-5.1` | `reasoning` | `none`, `low`, `medium`, `high`, `xhigh` |

### OpenAI — 직접 API (`-api` 접미사)

`extra_body.reasoning.effort`를 patch합니다.

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `gpt-5.4-api`, `gpt-5.4-mini-api`, `gpt-5.4-nano-api`, `gpt-5.3-codex-api`, `gpt-5.1-api` | `reasoning` | `none`, `low`, `medium`, `high`, `xhigh` |

### OpenAI — OpenRouter (`-or` 접미사)

OpenRouter의 통합 param을 통해 `extra_body.reasoning.effort`를 patch합니다.

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `gpt-5.4-or`, `gpt-5.4-mini-or`, `gpt-5.4-nano-or`, `gpt-5.3-codex-or`, `gpt-5.1-or` | `reasoning` | `minimal`, `low`, `medium`, `high`, `xhigh` |

### Anthropic — Direct

compat layer를 통해 `extra_body.output_config.effort`를 patch합니다.

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `claude-opus-4.7` | `reasoning` | `low`, `medium`, `high`, `xhigh`, `max` |
| `claude-opus-4.6`, `claude-sonnet-4.6` | `reasoning` | `low`, `medium`, `high`, `max` |

Haiku 4.5는 이전 extended-thinking(`budget_tokens`)을 사용하며 variation
group이 없습니다.

### Anthropic — OpenRouter (`-or` 접미사)

`extra_body.reasoning.effort`를 patch합니다. `xhigh`는 Opus 4.7에서만
적용됩니다.

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `claude-opus-4.7-or` | `reasoning` | `minimal`, `low`, `medium`, `high`, `xhigh` |
| `claude-opus-4.6-or`, `claude-sonnet-4.6-or`, `claude-sonnet-4.5-or`, `claude-opus-4-or`, `claude-sonnet-4-or` | `reasoning` | `minimal`, `low`, `medium`, `high` |
| `claude-haiku-4.5-or` | `reasoning` | `off`, `low`, `medium`, `high` |

### Google Gemini — Direct

`extra_body.google.thinking_config.thinking_level`을 patch합니다.

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `gemini-3.1-pro` | `thinking` | `low`, `medium`, `high` |
| `gemini-3-flash`, `gemini-3.1-flash-lite` | `thinking` | `minimal`, `low`, `medium`, `high` |

### Google Gemini — OpenRouter

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `gemini-3.1-pro-or`, `gemini-3-flash-or`, `gemini-3.1-flash-lite-or` | `reasoning` | `minimal`, `low`, `medium`, `high` |

### Gemma / Qwen / Kimi / MiMo / GLM — OpenRouter

같은 OpenRouter 통합 reasoning group을 공유합니다(별도 언급이 없는 경우).

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `gemma-4-31b`, `gemma-4-26b` | `reasoning` | `minimal`, `low`, `medium`, `high` |
| `qwen3.5-plus`, `qwen3.5-flash`, `qwen3.5-397b`, `qwen3.5-27b`, `qwen3-coder`, `qwen3-coder-plus` | `reasoning` | `minimal`, `low`, `medium`, `high` |
| `kimi-k2.5` | `reasoning` | `minimal`, `low`, `medium`, `high` |
| `mimo-v2-pro`, `mimo-v2-flash`, `mimo-v2-pro-or`, `mimo-v2-flash-or` | `reasoning` | `minimal`, `low`, `medium`, `high` |
| `glm-5`, `glm-5-turbo` | `reasoning` | `minimal`, `low`, `medium`, `high` |

`kimi-k2-thinking`은 thinking이 항상 켜져 있으며 variation group이 없습니다.

### Mistral — OpenRouter

| 프리셋 | 그룹 | 옵션 |
|---|---|---|
| `mistral-small-4` | `reasoning` | `none`, `high` |

다른 Mistral 프리셋(`mistral-large-3`, `mistral-medium-*`,
`mistral-small-3.2`, `codestral`, `devstral-*`, `pixtral-large`,
`ministral-*`)은 reasoning 모델이 아닙니다. `magistral-medium` 및
`magistral-small`은 reasoning이 항상 켜져 있으며 variation group이 없습니다.

### Grok / MiniMax — OpenRouter

Grok 4.x(`grok-4`, `grok-4.20`, `grok-4.20-multi`, `grok-4-fast`,
`grok-4.1-fast`, `grok-code-fast`)는 필수이며 설정할 수 없는 reasoning을
가집니다. `grok-3` / `grok-3-mini`는 기존 non-reasoning 모델입니다.
`minimax-m2.7` / `minimax-m2.5`는 필수 reasoning을 가집니다. 어느 것도
variation group을 노출하지 않습니다.

---

## 프롬프트 플러그인

제공되는 prompt plugin입니다(`prompt/aggregator.py`가 로드함).
priority 순서로 정렬됩니다(낮을수록 먼저).

| 우선순위 | 이름 | 출력 |
|---|---|---|
| 50 | `ToolListPlugin` | 도구 이름 + 한 줄 설명. |
| 45 | `FrameworkHintsPlugin` | 프레임워크 명령 예시(`info`, `read_job`, `jobs`, `wait`, native tool usage)와 tool-call format 예시. |
| 40 | `EnvInfoPlugin` | `cwd`, platform, date/time. |
| 30 | `ProjectInstructionsPlugin` | `CLAUDE.md` 및 `.claude/rules.md`를 로드합니다. |

Custom prompt plugin은 `BasePlugin`을 상속하고 크리처 config의 `plugins`
필드를 통해 등록합니다. lifecycle 및 callback hook은
[plugin-hooks.md](plugin-hooks.md)를 참조하세요.

prompt plugin과 별개로, 도구도 집계된 `## Tool guidance` 섹션에 한 줄
또는 짧은 문단의 지침을 기여할 수 있습니다.

---

## 합성 대수

연산자 우선순위: `* > | > & > >>`.

| 연산자 | 의미 |
|---|---|
| `a >> b` | Sequence(auto-flatten). `>> {key: fn}` 형식은 Router를 만듭니다. |
| `a & b` | Product(`asyncio.gather`; 입력 broadcast). |
| `a \| b` | Fallback(예외를 잡고 다음을 시도). |
| `a * N` | Retry(추가로 N번 시도). |

Factory: `Pure`, `Sequence`, `Product`, `Fallback`, `Retry`,
`Router`, `Iterator`. 래핑 helper: 영속 에이전트용 `agent(config_path)`,
호출별 일회성 에이전트용 `factory(config)`.
`effects.Effects()`는 side-effect logging handle을 제공합니다.

Runnable method: `.map(f)`(출력 post-transform),
`.contramap(f)`(입력 pre-transform),
`.fails_when(pred)`(predicate가 참이면 raise).

---

## MCP 표면

내장 MCP meta-tool(`mcp_servers`가 설정된 경우 노출됨):

- `mcp_list` — 연결된 서버와 해당 도구를 나열합니다.
- `mcp_call` — 특정 서버의 도구를 호출합니다.
- `mcp_connect` — config에 선언된 서버에 연결합니다.
- `mcp_disconnect` — 연결을 해제합니다.

서버 도구는 system prompt의 `## Available MCP Tools` 아래에 노출됩니다.
Transport: `stdio`(subprocess), `streamable_http`(현대적 HTTP MCP), 그리고
legacy `http`/`sse` SSE endpoint.

Python 표면: `kohakuterrarium.mcp`의 `MCPServerConfig`,
`MCPClientManager`.

---

## 확장

패키지의 `kohaku.yaml`은 `creatures`, `terrariums`, `tools`, `plugins`,
`io`, `triggers`, `skills`, `commands`, `user_commands`, `prompts`,
`framework_hints`, `llm_presets`, `python_dependencies`를 기여할 수
있습니다. `kt extension list`로 목록을 확인합니다. Python 모듈은
`module:class` ref로 해석되고, config는 `@pkg/path`를 통해 해석됩니다.
[configuration.md — package manifest](configuration.md#package-manifest-kohakuyaml)를
참조하세요.

---

## 함께 보기

- 개념: [도구](../concepts/modules/tool.md),
  [하위 에이전트](../concepts/modules/sub-agent.md),
  [채널](../concepts/modules/channel.md),
  [패턴](../concepts/patterns.md).
- 가이드: [크리처](../guides/creatures.md),
  [사용자 정의 모듈](../guides/custom-modules.md),
  [플러그인](../guides/plugins.md).
- 레퍼런스: [configuration](configuration.md),
  [plugin-hooks](plugin-hooks.md), [python](python.md), [cli](cli.md).
