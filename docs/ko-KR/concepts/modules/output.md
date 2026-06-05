---
title: 출력
summary: 크리처가 되돌려 말하는 방식입니다. output router가 text, activity, structured event를 sink로 fan-out합니다.
tags:
  - concepts
  - module
  - output
---

# 출력

## 무엇인가

**출력(output)** 모듈은 크리처가 자기 세계에 되돌려 말하는 방법입니다.
LLM의 text chunk, tool start/complete event, activity notification,
token-usage update처럼 컨트롤러가 emit하는 모든 것을 받아 적절한 sink로
route합니다.

sink는 하나 이상일 수 있습니다. 크리처는 stdout에 출력하고, TTS로 streaming하고,
Discord로 push하고, 파일에 log를 남기는 일을 동시에 할 수 있습니다.

## 왜 존재하는가

"LLM의 답을 stdout에 print"하는 것은 trivial case입니다. 실제 deployment는
그 trivial case가 답하지 않는 질문들을 처리해야 합니다:

- listener가 셋일 때 streamed LLM chunk는 어디로 가는가?
- tool activity는 어떠한가? 같은 stream인가, 다른 stream인가?
- user-facing text와 log-facing text가 sink를 공유해야 하는가?
- 크리처가 web UI 아래에서 실행된다면 누가 event를 subscribe하는가?

각 표면을 special-case하는 대신, 프레임워크는 모든 sink를 named output으로
취급하는 하나의 router를 둡니다.

## 어떻게 정의하는가

`OutputModule`은 `on_text(chunk)`, `on_tool_start(...)`,
`on_tool_complete(...)`, `on_resume(events)`, `start()`, `stop()` 같은 method를
가진 async consumer입니다. `OutputRouter`는 이들의 set을 소유합니다. default
하나와 임의 개수의 `named_outputs`입니다. 그리고 event를 fan-out합니다.

`controller_direct: true`(기본값)는 컨트롤러의 text stream이 default output으로
직접 흐른다는 뜻입니다. `controller_direct: false`는 processor(rewriter,
safety filter, summariser)를 사이에 둘 수 있게 합니다.

## 어떻게 구현하는가

내장 output:

- **`stdout`** — plain terminal. prefix/suffix/stream-suffix 설정 가능.
- **`stdout_prefixed`** — line마다 prefix가 붙은 stdout. tag가 붙은 side output에 유용합니다.
- **`console_tts`** — demo와 test용 console-only TTS shim. text를 character-by-character로 출력합니다.
- **`dummy_tts`** — test와 lifecycle wiring용 silent TTS-shaped output.
- **`tui`** — 크리처가 TUI 아래에서 실행될 때 Textual 기반 display.
- **(implicit) web streaming output** — HTTP/WebSocket server 안에서 실행될 때 사용됩니다.

`TTSModule`은 더 풍부한 custom/package TTS backend를 위한 base class로 여전히
존재하지만, plain built-in `tts` registry key는 없습니다.

`OutputRouter`(`modules/output/router.py`)는 TUI와 HTTP client가 tool
start/complete event를 text channel로 route하지 않고 보여줄 수 있게 하는
activity stream도 노출합니다.

## 따라서 할 수 있는 것

- **조용한 컨트롤러, streaming 서브에이전트.** 서브에이전트에
  `output_to: external`을 표시하면, parent controller는 internal로 남고
  서브에이전트의 text가 사용자에게 stream됩니다. 사용자는 전문가가 구성한
  일관된 답을 봅니다.
- **목적별 sink.** 사용자에게 보이는 답은 stdout으로, debug note는 파일에 쓰는
  `logs` named output으로, final artifact는 Discord webhook으로 route합니다.
- **Text post-process.** `controller_direct: false`를 설정하고, 컨트롤러 text가
  사용자에게 닿기 전에 clean/translate/watermark하는 custom output을 추가합니다.
- **Transport-independent code.** output layer가 transport를 추상화하므로 같은
  크리처가 CLI, web, desktop에서 실행됩니다.

## 경계에 갇히지 마세요

Output이 없는 크리처도 정당합니다. 어떤 trigger는 부수 효과(파일 쓰기,
이메일 보내기)만 유발합니다. 반대로 output은 완전한 module입니다. Python
module은 각 chunk를 어떻게 format할지 고르는 mini-agent를 실행할 수도
있습니다. 과하게 들리고 대체로 그렇지만, 가능한 선택지입니다.

## See also

- [Sub-agent](sub-agent.md) — `output_to: external`은 router를 통해 직접 stream합니다.
- [Controller](controller.md) — router에 실제로 feed하는 것.
- [reference/builtins.md — Outputs](../../reference/builtins.md) — 내장 목록.
- [guides/custom-modules.md](../../guides/custom-modules.md) — 직접 작성하기.
