---
title: 첫 크리처
summary: 크리처 설정을 작성하고, CLI / TUI / 웹에서 실행한 뒤, 프롬프트와 도구를 커스터마이즈합니다.
tags:
  - tutorials
  - creature
  - getting-started
---

# 첫 크리처

**문제:** KohakuTerrarium을 설치했고, 아무것도 없는 상태에서 자신이 이해하는 커스터마이즈된 실행 가능한 크리처(creature)까지 가고 싶습니다.

**최종 상태:** 즉시 사용 가능한 크리처를 실행하고, 세션을 재개하고, 그 크리처를 자신의 폴더로 포크하고, 시스템 프롬프트를 바꾸고, 도구 하나를 추가한 뒤, 다시 실행해 본 상태입니다.

**사전 준비:** `PATH`에 `kt`가 있어야 하고(리포에서 `uv pip install -e .` 하거나, 릴리스 설치본), API를 사용할 수 있는 머신이어야 합니다.

크리처는 독립 실행형 에이전트입니다 — 컨트롤러 + 입력 + 출력 + 도구(+ 선택적 트리거, 서브에이전트, 플러그인). 이 튜토리얼은 관련된 모든 구성 요소를 거치는 가장 짧은 경로를 안내합니다.

## 1단계 — 기본 패키지 설치

목표: 기본 제공되는 크리처(swe, general, reviewer, root, …)를 머신에 올려서 `@kt-biome/...`로 참조할 수 있게 합니다.

```bash
kt install https://github.com/Kohaku-Lab/kt-biome.git
```

`kt install`은 git URL 또는 로컬 경로를 받습니다. 이 작업이 끝나면 패키지는 `~/.kohakuterrarium/packages/kt-biome/`에 위치하며, 어떤 설정에서든 `@kt-biome/...`로 참조할 수 있습니다.

확인:

```bash
kt list
```

`kt-biome`과 그 안에 포함된 크리처(`swe`, `general`, `reviewer`, `root`, `researcher`, `ops`, `creative`)가 보여야 합니다.

## 2단계 — LLM 인증

목표: 프로바이더 하나를 골라 로그인합니다. SWE 크리처는 기본 모델을 사용하므로, 그에 대한 자격 증명이 필요합니다.

ChatGPT 구독이 있고 OAuth를 원한다면:

```bash
kt login codex
```

그렇지 않다면, 다른 백엔드(OpenAI, Anthropic, OpenRouter, …)에 대한 키를 설정하세요:

```bash
kt config key set openai
```

모든 명령마다 `--llm`을 붙일 필요가 없도록 기본 모델 프리셋을 설정할 수도 있습니다:

```bash
kt model list
kt model default gpt-5.4
```

## 3단계 — 즉시 사용 가능한 크리처 실행

목표: 무언가를 바꾸기 전에 완전한 크리처가 동작하는 모습을 봅니다.

```bash
kt run @kt-biome/creatures/swe --mode cli
```

간단한 것을 물어보세요:

```text
> list the python files in this directory
```

답을 스트리밍하고, 도구(`glob`, `read`)를 호출하고, 출력을 보여줘야 합니다. `/exit`, Ctrl+D, 또는 유휴 상태에서 Ctrl+C를 두 번 눌러 종료합니다. 종료 시 `kt`는 `kt resume <session-name>` 형태의 재개 힌트를 출력합니다. 세션은 `~/.kohakuterrarium/sessions/*.kohakutr`에 자동 저장됩니다.

## 4단계 — 세션 재개

목표: 세션이 영속적이며 재개 가능함을 확인합니다.

```bash
kt resume --last
```

가장 최근 세션을 이어 받습니다. 동일한 스크래치패드, 도구 기록, 모델과 함께 같은 대화로 돌아갑니다. 끝나면 다시 종료하세요.

## 5단계 — 크리처를 로컬 폴더로 포크

목표: SWE 크리처 위에 얹은, 자신이 소유하는 크리처를 갖습니다.

```bash
mkdir -p creatures/my-swe/prompts
```

`creatures/my-swe/config.yaml`:

```yaml
name: my_swe
version: "1.0"
base_config: "@kt-biome/creatures/swe"

system_prompt_file: prompts/system.md
```

`creatures/my-swe/prompts/system.md`:

```markdown
# My SWE

You are a careful repo-surgery agent.

House rules:
- read before editing, always
- keep diffs small and obvious
- when unsure, ask rather than guess
```

`base_config`는 SWE 크리처의 모든 것 — LLM 기본값, 도구 세트, 서브에이전트, 상위 시스템 프롬프트 — 을 끌어옵니다. 작성한 `system.md`는 상속된 프롬프트에 이어 붙습니다(프롬프트는 상속 체인을 따라 연결됩니다). 설정하지 않은 나머지는 모두 상속된 상태로 유지됩니다.

여기에는 프로바이더 네이티브 도구도 포함됩니다. 상속한 크리처가 네이티브 기능을 광고하는 백엔드에서 실행된다면, 그러한 도구는 `tools:` 아래에 나열되지 않고도 자동으로 나타날 수 있습니다.

## 6단계 — 도구 하나 추가

목표: 상속된 도구 목록을 항목 하나만큼 확장합니다. 웹 검색이 유용한 예입니다.

`creatures/my-swe/config.yaml`을 편집:

```yaml
name: my_swe
version: "1.0"
base_config: "@kt-biome/creatures/swe"

system_prompt_file: prompts/system.md

tools:
  - { name: web_search, type: builtin }
```

`tools:`나 `subagents:` 같은 리스트는 `no_inherit:`로 옵트아웃하지 않는 한 상속된 리스트를 **확장**합니다(`name` 기준 중복 제거). 따라서 이것은 다른 항목들을 다시 선언하지 않고도 SWE 도구 세트에 `web_search`를 추가합니다.

## 7단계 — 자신의 크리처 실행

```bash
kt run creatures/my-swe --mode cli
```

웹이 필요한 것을 물어보세요:

```text
> search the web for "kohakuterrarium github" and summarise the top result
```

시스템 프롬프트의 하우스 룰이 적용되고, 새 `web_search` 도구가 사용 가능해진 것을 볼 수 있어야 합니다. 깔끔하게 종료하세요. 세션은 자동으로 저장됩니다.

## 배운 것

- 크리처는 프롬프트가 아니라 **설정이 들어 있는 폴더**입니다.
- `kt install` + `kt login` + `kt run`이 즉시 사용 가능한 전체 흐름입니다.
- `kt resume`은 디스크에서 전체 세션을 되살립니다.
- `base_config: "@pkg/creatures/<name>"`은 모든 것을 상속합니다. 스칼라는 재정의하고, `tools:` / `subagents:`는 확장합니다.
- `system_prompt_file`은 상속 체인을 따라 연결됩니다.
- 일부 도구는 활성 프로바이더에 의해 자동 주입될 수 있으므로, 눈에 보이는 도구 목록이 항상 YAML 리스트만은 아닙니다.

## 다음에 읽을 것

- [크리처](../guides/creatures.md) — 모든 설정 필드를 맥락과 함께.
- [설정 레퍼런스](../guides/configuration.md) — 정확한 스키마와 상속 규칙.
- [첫 커스텀 도구](first-custom-tool.md) — `builtin`만으로 부족할 때.
- [에이전트란 무엇인가](../concepts/foundations/what-is-an-agent.md) — 설정의 형태가 납득되게 만드는 멘탈 모델.
