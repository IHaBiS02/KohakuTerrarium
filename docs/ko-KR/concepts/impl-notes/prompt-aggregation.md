---
title: 프롬프트 집계
summary: 시스템 프롬프트가 성격, 도구 목록, 프레임워크 힌트, 온디맨드 skill에서 어떻게 조립되는지 설명합니다.
tags:
  - concepts
  - impl-notes
  - prompt
---

# 프롬프트 집계

## 이 문제가 해결하는 것

에이전트의 "시스템 프롬프트"는 문자열 하나가 아닙니다. 다음의 조합입니다:

- 크리처의 성격 / 역할,
- 사용할 수 있는 도구 목록(이름 + 설명),
- 이 크리처가 선택한 형식으로 실제 도구를 호출하는 방법,
- 채널 토폴로지(테라리움 안에 있을 때),
- 이름 붙은 출력의 설명(LLM이 Discord와 stdout 중 어디로 라우팅할지 알 수 있게),
- 도구가 제공하는 안내 문단(모델이 그 도구를 잘 쓰도록 가르치고 싶은 도구용),
- 플러그인이 제공하는 섹션(프로젝트 규칙, 환경 정보 등),
- `static` skill mode라면 모든 도구의 전체 문서, `dynamic` mode라면 그 없음,
- procedural-skill 인덱스와 온디맨드 skill 본문.

이 일을 손으로 쓴 프롬프트에 맡기면 버그를 배포하게 됩니다. 오래된 도구
목록, 잘못된 호출 문법, 중복 섹션 같은 것들입니다. 프레임워크는 전체를
결정적으로 조립합니다.

## 검토한 선택지

- **손으로 쓴 프롬프트.** 깨지기 쉽습니다. 도구를 추가할 때마다 망가집니다.
- **항상 전체를 담는 static 프롬프트.** 완전하지만 큽니다. 도구 문서만으로도
  수만 토큰이 될 수 있습니다.
- **온디맨드 문서 로드.** 이름만 싣고, 필요할 때 에이전트가 `info`
  프레임워크 명령으로 전체 문서를 가져오게 합니다.
- **procedural skill을 전체 본문으로 inline.** 강력하지만, 크리처가
  많은 local/user/project skill을 발견하면 너무 비쌉니다.
- **설정 가능하게.** 각 크리처가 trade-off를 고릅니다: `skill_mode:
  dynamic` 또는 `skill_mode: static`; procedural skill에는 별도의
  byte-budgeted 인덱스가 있습니다.

## 실제로 하는 일

`prompt/aggregator.py:aggregate_system_prompt(...)`는 섹션을 다음 순서로
이어 붙입니다:

1. **Base prompt.** Jinja2로 렌더링됩니다(safe-undefined fallback).
   크리처의 성격과 `prompt_context_files` 아래에 선언된 프로젝트 컨텍스트
   파일을 담습니다.
2. **Tool section.**
   - `skill_mode: dynamic` → 도구 *인덱스*: 도구마다 이름 + 한 줄 설명.
     에이전트는 `info` 프레임워크 명령으로 필요할 때 전체 문서를 로드합니다.
   - `skill_mode: static` → 모든 도구의 전체 문서를 inline으로 넣습니다.
3. **Tool guidance section.** 모든 도구의 `prompt_contribution()` 출력을
   결정적으로 집계합니다. bucket(`first`, `normal`, `last`) 순서로,
   각 bucket 안에서는 알파벳순으로 정렬합니다.
4. **Procedural-skill index.** 발견된 skill에서 byte-budgeted `## Skills`
   섹션을 만듭니다. 활성화되어 있고 모델이 호출할 수 있는 skill만 나열됩니다.
   넘친 skill은 `##skill <name>##` 또는 `##info <name>##`로 여전히
   명시 호출할 수 있습니다.
5. **Channel topology section** (테라리움 크리처만). "너는 X, Y를 듣고,
   Z로 보낼 수 있으며, 반대편에는 누가 있다"를 설명합니다.
   `terrarium/config.py:build_channel_topology_prompt`가 생성합니다.
6. **Framework hints.** 이 크리처의 형식(bracket / XML / native)에서 도구를
   호출하는 방법, inline 프레임워크 명령(`read_job`, `info`, `jobs`,
   `wait`, 그리고 존재할 때 `skill`)을 쓰는 방법, 출력 프로토콜의 모습을
   설명합니다.
7. **Named outputs section.** 각 `named_outputs.<name>`마다 언제 텍스트를
   그곳으로 라우팅해야 하는지 짧게 설명합니다.
8. **Prompt plugin sections.** 등록된 각 prompt plugin이 한 섹션을 제공합니다
   (priority가 낮은 것에서 높은 것 순). 내장 플러그인:
   `ToolListPlugin`, `FrameworkHintsPlugin`, `EnvInfoPlugin`,
   `ProjectInstructionsPlugin`.

프레임워크 힌트 문구 자체도 이제 override할 수 있습니다. aggregator는
`kohaku.yaml`의 package-level `framework_hints:` override와
creature-level `framework_hint_overrides`를 병합한 뒤, 네 가지 canonical
block인 output model, dynamic execution model, static execution model,
native execution model을 해석합니다.

MCP 도구가 연결되어 있으면 "Available MCP Tools" 아래에 서버별 bullet
list로 추가 섹션이 주입됩니다.

## 보존되는 불변조건

- **결정적입니다.** 같은 config + registry + plugin set이 주어지면
  프롬프트는 byte-stable입니다.
- **자동 섹션은 손으로 쓴 섹션을 deduplicate하지 않습니다.** `system.md`에
  도구 목록을 넣어도 aggregator의 도구 목록은 여전히 추가됩니다.
  프레임워크는 내용 기준 deduplication을 하지 않습니다.
- **Skill mode는 knob이지 policy가 아닙니다.** `skill_mode`에 따라
  시스템의 다른 동작은 바뀌지 않습니다. 오직 prompt-size trade-off입니다.
- **Skill index는 budgeted이지 all-or-nothing이 아닙니다.** Procedural
  skill은 `skill_index_budget_bytes`까지 인덱싱되며, 빠진 skill도 명시적으로
  호출할 수 있습니다.
- **Tool guidance는 cache-stable입니다.** Bucket 순서와 알파벳 정렬이
  provider-side prompt caching을 위해 프롬프트 prefix를 안정적으로 유지합니다.
- **Plugin 순서는 명시적입니다.** Priority 순서입니다. 같은 priority라면
  stable insertion order입니다.

## 코드에서의 위치

- `src/kohakuterrarium/prompt/aggregator.py` — composition 함수.
- `src/kohakuterrarium/prompt/plugins.py` — 내장 prompt plugin.
- `src/kohakuterrarium/prompt/templates.py` — Jinja safe rendering.
- `src/kohakuterrarium/terrarium/config.py` — channel topology block.
- `src/kohakuterrarium/core/agent.py` — 시작 시 `_init_controller()`가
  aggregator를 한 번 호출합니다.

## See also

- [Plugin](../modules/plugin.md) — prompt plugin 작성.
- [Tool](../modules/tool.md) — 도구 문서가 등록되는 방식.
- [reference/configuration.md — skill_mode, tool_format, include_*](../../reference/configuration.md) — 관련 knob.
