---
title: 입력
summary: 사용자 메시지를 event queue로 운반하는 특정한 종류의 trigger입니다.
tags:
  - concepts
  - module
  - input
---

# 입력

## 무엇인가

**입력(input)** 모듈은 바깥 세계가 크리처에 일을 넘기는 방법입니다. canonical
도출에서는 컨트롤러 앞에 놓이고 첫 event를 fire합니다. 실제로는 특정한
종류의 trigger일 뿐입니다. 관례상 "user input"이라고 label된 trigger입니다.

## 왜 존재하는가

주변 trigger(timer, channel, webhook)에만 반응하는 크리처와는 채팅할 수
없습니다. 대부분의 에이전트는 적어도 때때로 loop의 한쪽 끝에 사람이 있고,
그 사람에게는 입력할 장소가 필요합니다.

## 어떻게 정의하는가

`InputModule`은 `get_input()`이라는 async method 하나를 구현합니다. 이
method는 `TriggerEvent`가 준비될 때까지 block합니다. 반환값은 timer fire나
channel message와 똑같이 event queue에 push됩니다.

그래서 문서가 계속 "input도 trigger다"라고 말합니다. 구조적으로 그렇습니다.
구분은 주로 lifecycle(input은 보통 foreground, trigger는 보통 background)과
의도(input은 사용자 content를 운반함)에 있습니다.

## 어떻게 구현하는가

내장 input module:

- **`cli`** — `prompt_toolkit` 기반 line editor. history, slash command,
  multi-line, paste를 지원합니다.
- **`cli_nonblocking`** — 같은 기본 표면이지만 keystroke 사이에 event loop로
  되돌아가므로 input 중에도 trigger가 fire할 수 있습니다.
- **`tui`** — 크리처가 Textual 아래에서 실행될 때 TUI composer가 input입니다.
- **`none`** — event를 절대 생성하지 않는 stub. 순수 trigger-driven 크리처용입니다.

Audio/ASR 구현은 의도적으로 core package가 import하지 않습니다. `type: custom`으로
로드할 수 있는 opt-in ASR 및 Whisper input module은
`examples/agent-apps/conversational/custom/`을 보세요.

Custom input은 크리처 config에서 `type: custom` 또는 `type: package`로
등록합니다. `InputModule`을 구현해야 하며 `bootstrap/io.py`가 로드합니다.

## 따라서 할 수 있는 것

- **Trigger-only 크리처.** `input: { type: none }`과 하나 이상의 trigger:
  cron 크리처, channel watcher, webhook receiver.
- **Multi-surface chat.** HTTP-driven deployment에는 CLI input이 필요 없습니다.
  `Studio` / `Creature` chat route가 `inject_input()`으로 user content를
  programmatically push합니다.
- **Sensor-style input.** filesystem watcher, Discord listener, MQTT consumer를
  꽂을 수 있습니다. 크리처는 차이를 모릅니다.
- **Policy로서의 input.** input module은 사용자가 입력한 내용이 컨트롤러에
  도달하기 전에 변형할 수 있습니다. 언어 번역, moderation check, secret 제거 등입니다.

## 경계에 갇히지 마세요

Input은 선택 사항입니다. "terminal 앞의 사람"이 없는 Discord bot 크리처는
input을 완전히 생략하고 HTTP WebSocket trigger에서 스스로 구동될 수 있습니다.
반대로 크리처는 여러 effective input surface를 가질 수 있습니다. 사용자가 CLI에
입력하는 동안 webhook이 event를 push하고 timer가 옆에서 fire할 수 있습니다.

## See also

- [Trigger](trigger.md) — 일반적인 경우. input은 그 특정 형태입니다.
- [reference/builtins.md — Inputs](../../reference/builtins.md) — 내장 input module 전체 목록.
- [guides/custom-modules.md](../../guides/custom-modules.md) — 직접 input을 작성하는 법.
