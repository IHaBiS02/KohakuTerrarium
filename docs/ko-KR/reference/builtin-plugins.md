---
title: 기본 제공 플러그인
summary: 프레임워크와 함께 제공되는 네 가지 런타임 플러그인 sandbox, budget, permgate, compact.auto에 대한 참조입니다.
tags:
  - reference
  - plugins
  - builtin
---

# 기본 제공 플러그인

KohakuTerrarium에는 네 가지 런타임 플러그인이 함께 제공됩니다. 이들 중
어느 것도 프레임워크 안에서 특권을 갖지 않습니다. 사용자 플러그인과 같은
훅을 사용합니다. 에이전트 시작 시 자동으로 발견되며, 설정에서는 다른
플러그인과 마찬가지로 `plugins:` 아래에서 활성화합니다.

프레임워크와 플러그인 경계에 대한 설명과 sandbox 플러그인의 단계별 예시는
[guides/plugins — 동작 예시](../guides/plugins.md#worked-example-why-sandbox-is-a-plugin-not-a-framework-feature)를
참조하세요.

| 이름 | 우선순위 | 훅 | 구현 내용 |
|---|---|---|---|
| [`sandbox`](#sandbox) | 1 | `pre_tool_execute`, `runtime_services`, `on_load` | 파일 시스템 / 네트워크 / 하위 프로세스 기능 게이팅. |
| [`budget`](#budget) | 5 | `pre_llm_call`, `post_llm_call`, `pre_tool_execute`, `pre_subagent_run`, `get_prompt_content` | 턴 / 도구 호출 / 실제 경과 시간 예산 계산. |
| [`compact.auto`](#compactauto) | 30 | `post_llm_call`, `on_load` | 토큰 사용량이 많은 LLM 호출 뒤 컨텍스트 압축 트리거. |
| [`permgate`](#permgate) | 100 | `pre_tool_execute`, `on_load` | 도구 호출에 대한 대화형 사용자 승인. |

우선순위가 낮을수록 `pre_*` 훅에서 더 먼저 실행됩니다. 위 순서는 기본
등록 순서입니다.

## `sandbox`

강력한 기능 게이트입니다. 도구 자체를 수정하지 않고도 도구와 하위
프로세스가 수행할 수 있는 작업을 제한합니다. 구현:
`src/kohakuterrarium/builtins/plugins/sandbox/plugin.py`. 프로필 프리셋:
`src/kohakuterrarium/modules/sandbox/profile.py`.

### 옵션

| 옵션 | 타입 | 값 | 기본값 | 목적 |
|---|---|---|---|---|
| `enabled` | bool | true / false | true | 전체 켜기 / 끄기. |
| `backend` | enum | `auto` / `audit` / `off` | `auto` | `auto` = 위반 시 차단, `audit` = 로그만 기록, `off` = 강제 적용 없음. |
| `profile` | enum | `PURE` / `READ_ONLY` / `WORKSPACE` / `NETWORK` / `SHELL` | `WORKSPACE` | 기능 프리셋. |
| `fs_read` | enum | `default` / `deny` / `workspace` / `broad` | from profile | 파일 읽기 범위 재정의. |
| `fs_write` | enum | `default` / `deny` / `workspace` / `broad` | from profile | 파일 쓰기 범위 재정의. |
| `network` | enum | `default` / `deny` / `allow` | from profile | 네트워크 접근 재정의. |
| `syscall` | enum | `default` / `pure` / `fs` / `shell` / `any` | from profile | 하위 프로세스 기능 수준. |
| `env` | enum | `default` / `filtered` / `inherit` | from profile | 하위 프로세스 환경 처리 방식. |
| `tmp` | enum | `default` / `private` / `shared` | from profile | 임시 디렉터리 격리. |
| `fs_deny` | list[str] | paths | `[]` | 추가 경로 거부 목록(환경 변수 확장 지원). |
| `network_allowlist` | list[str] | hostnames | `[]` | `network=allow`일 때 허용할 호스트입니다. 빈 목록이면 네트워크가 허용될 때 모든 호스트를 허용합니다. |
| `blocked_tools` | list[str] | tool names | `[]` | 인자와 관계없이 에이전트가 호출할 수 없는 도구. |

### 프로필 프리셋

| 프로필      | fs_read | fs_write   | network | syscall | env      |
|-------------|---------|------------|---------|---------|----------|
| `PURE`      | deny    | deny       | deny    | pure    | filtered |
| `READ_ONLY` | broad   | deny       | default | fs      | default  |
| `WORKSPACE` | default | workspace  | allow   | fs      | default  |
| `NETWORK`   | deny    | deny       | allow   | default | default  |
| `SHELL`     | default | workspace  | allow   | shell   | filtered |

### 동작

- **경로 범위** — `default`는 `cwd` 아래를 허용합니다. `workspace`는 `cwd`
  아래를 허용하고 상위 경로 탐색을 거부합니다. `broad`는 `fs_deny`를
  제외한 모든 위치를 허용합니다. `deny`는 모든 경로를 차단합니다.
- **네트워크 게이팅** — `network=allow`이고 `network_allowlist`가 설정된
  경우, 나열된 호스트만 검사를 통과합니다. 그렇지 않으면 모든 호스트가
  통과합니다. `network=deny`일 때는 모든 네트워크 도구 호출(`web_fetch`,
  `web_search`)이 `PluginBlockError`를 발생시킵니다.
- **하위 프로세스 게이팅** — 플러그인은 `runtime_services()`를 통해
  `subprocess_runner` 서비스를 게시합니다. 하위 프로세스를 생성해야 하는
  도구(`bash` 등)는 `ToolContext.runtime_services`에서 이를 사용합니다.
  러너는 `asyncio.create_subprocess_exec`에 위임하기 전에 syscall 수준
  (`pure`는 모든 생성을 차단하고, `fs`는 네트워크 호출을 차단하며,
  `shell`은 모든 것을 허용합니다)과 네트워크 허용 목록을 확인합니다.
- **`backend=audit`** — 위반이 발생해도 예외를 발생시키지 않고 에이전트
  로거에 기록합니다. 새 작업 부하를 1차로 파악할 때 유용합니다.
- **핫 재구성** — 플러그인의 `refresh_options()`를 호출하면 내부 기능
  구조체가 다시 빌드됩니다. 이후의 `pre_tool_execute` 호출은 재시작 없이
  새 정책을 따릅니다.

### 설정 예시

```yaml
plugins:
  - name: sandbox
    options:
      profile: WORKSPACE
      network_allowlist: ["api.example.com", "github.com"]
      fs_deny: ["~/.ssh", "$HOME/.aws"]
```

```yaml
# 안전한 롤아웃을 위한 감사 전용 모드
plugins:
  - name: sandbox
    options:
      profile: SHELL
      backend: audit
```

```yaml
# 순수 계산만 허용하며 I/O는 전혀 허용하지 않습니다
plugins:
  - name: sandbox
    options:
      profile: PURE
      blocked_tools: ["web_fetch", "web_search", "bash"]
```

## `budget`

여러 축의 예산 계산 및 강제 적용을 담당합니다.
구현: `src/kohakuterrarium/builtins/plugins/budget/plugin.py`.

### 옵션

| 옵션 | 타입 | 기본값 | 목적 |
|---|---|---|---|
| `turn_budget` | `[soft, hard]` ints or null | null | LLM 턴 상한입니다. Soft = 경고, hard = 차단입니다. |
| `tool_call_budget` | `[soft, hard]` ints or null | null | 전체 도구 호출 수 상한입니다. |
| `walltime_budget` | `[soft, hard]` seconds or null | null | 실제 경과 초 상한입니다. |
| `subagent_turn_budget` | `[soft, hard]` ints or null | null | 하위 에이전트 실행별 턴 상한입니다. |
| `inject_alert` | bool | true | 소프트 한계를 넘었을 때 다음 시스템 / 사용자 메시지에 소프트 한계 알림을 삽입합니다. |

어느 축에서든 하드 한계를 넘으면 다음 `pre_tool_execute` /
`pre_llm_call` / `pre_subagent_run`이 해당 축 이름을 포함한 메시지와 함께
`PluginBlockError`를 발생시킵니다. 소프트 한계를 넘으면 LLM이 하드 상한에
도달하기 전에 자발적으로 작업을 마무리할 수 있도록 알림이 삽입됩니다.

### 상태

상태는 세션별로 관리되며 세션 저장소의 `plugin:budget:*` 네임스페이스
아래에 저장됩니다. 따라서 resume 시 누적 카운트가 보존됩니다.

### 예시

```yaml
plugins:
  - name: budget
    options:
      turn_budget: [40, 60]
      tool_call_budget: [75, 100]
      walltime_budget: [300, 600]
```

## `compact.auto`

LLM 토큰 사용량이 설정 가능한 임계값을 넘으면 백그라운드 컨텍스트 압축을
트리거합니다.
구현: `src/kohakuterrarium/builtins/plugins/compact/auto.py`.

### 옵션

| 옵션 | 타입 | 기본값 | 목적 |
|---|---|---|---|
| `threshold_ratio` | float | 0.7 | 프롬프트 토큰 사용량이 모델 컨텍스트 창의 이 비율을 넘으면 트리거합니다. |
| `min_messages` | int | 8 | 압축이 허용되기 전 필요한 최소 메시지 수입니다. |

### 동작

각 LLM 호출 뒤 `post_llm_call`은 토큰 사용량을 설정된 임계값과 비교합니다.
초과한 경우 `context.compact_manager.trigger_compact()`를 호출하여 압축을
비동기로 예약합니다. 컨트롤러는 요약기가 작업하는 동안 계속 실행되며,
교체는 턴 사이에서 원자적으로 일어납니다.
[비차단 압축](../concepts/impl-notes/non-blocking-compaction.md)을
참조하세요.

### 팩 별칭

`auto-compact`는 기본 제공 팩이며, 기본 옵션을 사용하는 단일
`compact.auto` 활성화로 확장됩니다. 이 기능만 켜려는 설정은
`default_plugins: ["auto-compact"]`를 사용할 수 있습니다.

## `permgate`

도구 호출에 대한 대화형 사용자 승인입니다. 에이전트는 출력 버스에 확인
이벤트를 내보내고 사용자의 응답을 기다린 뒤, 답변에 따라 진행하거나
중단합니다.
구현: `src/kohakuterrarium/builtins/plugins/permgate/plugin.py`.

### 옵션

| 옵션 | 타입 | 기본값 | 목적 |
|---|---|---|---|
| `enabled` | bool | true | 전체 켜기 / 끄기. |
| `tools` | list[str] / `"all"` | `"all"` | 승인이 필요한 도구입니다. `"all"` = 모든 도구. |
| `whitelist` | list[str] | `[]` | 승인을 건너뛰는 도구입니다(사용자가 "always"를 선택하면 세션별 "always allow" 목록에 추가됨). |
| `auto_approve_pattern` | str | "" | 정규식 패턴입니다. 일치하는 도구 인자는 확인 없이 자동 승인됩니다. 신중하게 사용하세요. |
| `prompt_template` | str | default | 사용자에게 표시되는 승인 프롬프트를 사용자 지정합니다. |

### 동작

`pre_tool_execute`는 도구 이름, 인자, 요청 ID를 담은
`tool_approval_request` 출력 이벤트를 내보냅니다. 에이전트는 출력 버스에서
일치하는 ID를 가진 `tool_approval_reply` 이벤트를 기다립니다. 응답에는
`decision ∈ {approve, deny, always}`가 포함됩니다. `always`는 도구를
플러그인 상태에 영속화되는 세션별 허용 목록에 추가합니다. `deny`는
`PluginBlockError`를 발생시켜 에이전트가 거부를 도구 실패로 보게 합니다.

웹 UI와 TUI는 출력 스트림 안에 승인을 인라인 프롬프트로 렌더링합니다.
CLI는 같은 출력 버스를 통해 이를 표시하고 입력 루프를 통해 응답합니다.
사용자 표시 표면이 없는 헤드리스 배포에서는 permgate를 비활성화하거나
`auto_approve_pattern: "^.*$"`를 설정해야 합니다.

### 예시

```yaml
plugins:
  - name: permgate
    options:
      tools: ["bash", "write", "edit"]
      whitelist: ["read", "grep", "glob"]
```

## 활성화 요약

```yaml
# 권한 게이트, 예산, 자동 압축을 갖춘
# 최대한 잠긴 에이전트입니다.
default_plugins: ["auto-compact"]
plugins:
  - name: sandbox
    options:
      profile: WORKSPACE
      network_allowlist: ["api.example.com"]
  - name: permgate
    options:
      tools: "all"
  - name: budget
    options:
      turn_budget: [40, 60]
      tool_call_budget: [75, 100]
      walltime_budget: [300, 600]
```

## 함께 보기

- [guides/plugins](../guides/plugins.md) — 직접 작성하는 방법입니다.
- [reference/plugin-hooks](plugin-hooks.md) — 모든 훅 시그니처입니다.
- [concepts/modules/plugin](../concepts/modules/plugin.md) — 설계 근거입니다.
