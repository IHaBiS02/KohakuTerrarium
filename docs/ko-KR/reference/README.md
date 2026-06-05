---
title: 레퍼런스
summary: 전체 표면의 사양 — 모든 field, command, endpoint, hook, Python entry point입니다.
tags:
  - reference
  - overview
---

# 레퍼런스

Reference page는 정확한 lookup을 위한 문서입니다. 무엇을 하려는지 이미 알고 있고,
정확한 command, endpoint, class, field, hook이 필요할 때 사용하세요.

사고 모델은 [Concepts](../concepts/README.md)를 읽으세요. task-oriented path는
[Guides](../guides/README.md)를 보세요.

## Pages

- [CLI](cli.md) — 모든 `kt` command와 flag.
- [HTTP and WebSocket API](http.md) — 모든 REST route, WebSocket endpoint,
  Pydantic schema.
- [Python API](python.md) — 모든 public class, function, protocol.
- [Configuration](configuration.md) — creature config, terrarium config,
  LLM profile, MCP catalog, package manifest의 모든 field.
- [Built-ins](builtins.md) — shipped tool, sub-agent, input, output, user command,
  framework command, LLM provider, LLM preset 전체.
- [Built-in plugins](builtin-plugins.md) — sandbox, budget, permgate,
  compact.auto: hook, option, behaviour.
- [Plugin hooks](plugin-hooks.md) — lifecycle, LLM, tool, sub-agent, callback,
  prompt hook 전체와 signature/timing.
- [v1.3.0 release notes](release-notes-1.3.0.md) — final changelog,
  compatibility note, packaging flow, validation summary.

## 여기에 속하는 것

Reference doc은 좁고 정확하게 유지합니다:

- command syntax
- API endpoint
- Python class와 entry point
- config field와 interface contract

반대로:

- tutorial은 path를 가르칩니다.
- guide는 task를 달성하는 방법을 보여줍니다.
- concept은 시스템이 왜 그런 형태인지 설명합니다.
- development doc은 framework 자체에서 작업하는 방법을 설명합니다.
