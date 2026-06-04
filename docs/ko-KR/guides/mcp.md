---
title: MCP
summary: Model Context Protocol 서버(stdio / SSE / streamable HTTP)를 연결하고 그 도구를 크리처에 노출합니다.
tags:
  - guides
  - mcp
  - integration
---

# MCP

크리처에 MCP(Model Context Protocol) 서버를 연결하는 독자를 위한 문서입니다.

MCP는 도구(및 기타 프리미티브)를 stdio 또는 HTTP를 통해 노출하는 클라이언트-서버 프로토콜입니다. KohakuTerrarium은 클라이언트입니다. 설정에 서버를 등록하면, 프레임워크가 서브프로세스를 띄우거나 HTTP 세션을 열고, 그러면 서버의 도구를 소수의 메타 도구를 통해 에이전트에서 호출할 수 있게 됩니다.

개념 입문: [도구](../concepts/modules/tool.md) — MCP 도구는 동적으로 노출되는 "그냥 도구"입니다.

## 서버를 선언하는 두 곳

### 에이전트별

`config.yaml` 안에서:

```yaml
mcp_servers:
  - name: sqlite
    transport: stdio
    command: mcp-server-sqlite
    args: ["/var/db/my.db"]
  - name: docs_api
    transport: streamable_http
    url: https://mcp.example.com/mcp
    connect_timeout: 20
    env:
      API_KEY: "${DOCS_API_KEY}"
```

이 크리처만 이 서버들에 연결됩니다.

### 전역

`~/.kohakuterrarium/mcp_servers.yaml` 안에서:

```yaml
- name: sqlite
  transport: stdio
  command: mcp-server-sqlite
  args: ["/var/db/my.db"]

- name: filesystem
  transport: stdio
  command: npx
  args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/me/projects"]
```

대화형으로 관리:

```bash
kt config mcp list
kt config mcp add              # 대화형: transport, command, args, env, url
kt config mcp edit sqlite
kt config mcp delete sqlite
```

전역 서버는 이를 참조하는 어떤 크리처에서도 사용할 수 있습니다.

## 전송 방식(Transports)

- **stdio** — 서브프로세스(`command` + `args` + `env`)를 띄웁니다. 로컬 서버, 낮은 지연, 에이전트별로 격리된 프로세스 수명에 가장 적합합니다.
- **http** / **sse** — `url`에 대해 레거시 SSE 세션을 엽니다. `/sse`처럼 SSE 엔드포인트를 명시적으로 노출하는 서버에 사용하세요.
- **streamable_http** — `url`에 대해 최신 streamable HTTP 세션을 엽니다. 많은 최신 FastMCP 서버(`FastMCP.streamable_http_app()`)의 기본값입니다.

로컬 MCP 서버(sqlite, filesystem, git)에는 stdio를, 대부분의 최신 호스팅 서버에는 `streamable_http`를, 서버가 특별히 레거시 SSE를 노출할 때만 `http` / `sse`를 고르세요.

## MCP 도구가 LLM에 도달하는 방식

서버가 연결되면, KohakuTerrarium은 그 도구를 **메타 도구**를 통해 노출합니다:

- `mcp_list` — 연결된 모든 서버에 걸쳐 사용 가능한 MCP 도구를 나열합니다.
- `mcp_call` — 특정 MCP 도구를 이름과 인자로 호출합니다.
- `mcp_connect` / `mcp_disconnect` — 런타임 연결 관리.

시스템 프롬프트에는 각 서버의 도구를 나열하는 "Available MCP Tools" 섹션(이름 + 한 줄 설명)이 들어갑니다. 그러면 LLM은 `server`, `tool`, `args`를 넣어 `mcp_call`을 호출합니다. 기본 bracket 포맷에서는 다음처럼 읽힙니다:

```
[/mcp_call]
@@server=sqlite
@@tool=query
@@args={"sql": "SELECT 1"}
[mcp_call/]
```

원하면 [`tool_format`](creatures.md)을 통해 `xml`이나 `native`로 바꾸세요. 의미론은 동일합니다. `mcp_call`은 여전히 `server`, `tool`, `args`를 받으며, 네이티브 함수 스키마가 이제 그 필드들을 직접 반영합니다.

각 MCP 도구를 개별로 연결할 필요는 없습니다 — 메타 도구 방식이 컨트롤러의 도구 목록을 작게 유지해 줍니다.

## 연결된 서버 나열하기

특정 에이전트에 대해:

```bash
kt mcp list --agent path/to/creature
```

이름, 전송 방식, command, URL, args, env 키를 출력합니다.

## 프로그래밍 방식 사용

```python
from kohakuterrarium.mcp import MCPClientManager, MCPServerConfig

manager = MCPClientManager()
await manager.connect(MCPServerConfig(
    name="sqlite",
    transport="stdio",
    command="mcp-server-sqlite",
    args=["/tmp/db.sqlite"],
))

tools = await manager.list_tools("sqlite")
result = await manager.call_tool("sqlite", "query", {"sql": "SELECT 1"})
await manager.disconnect("sqlite")
```

에이전트의 런타임이 내부적으로 이를 사용합니다.

## 문제 해결

- **서버가 연결되지 않음 (stdio).** `kt config mcp list`를 실행해 해석된 command를 확인하세요. 먼저 셸에서 직접 시도해 보고(`mcp-server-sqlite /path/to/db`) 서버가 핸드셰이크를 출력하는지 확인하세요.
- **서버가 연결되지 않음 (http / sse).** URL이 SSE와 호환되는지 확인하세요. 일부 서버는 `/sse`와 `/ws`를 모두 노출합니다. KohakuTerrarium의 `http` / `sse` 전송은 SSE 엔드포인트를 기대합니다.
- **서버가 연결되지 않음 (streamable_http).** URL이 레거시 SSE 경로가 아니라 서버의 streamable HTTP 엔드포인트(예: FastMCP의 `streamable_http_app()` 라우트)를 가리키는지 확인하세요.
- **도구를 찾을 수 없음.** 메타 도구 목록은 연결 시점에 계산됩니다. 서버가 도구를 핫애드(hot-add)했다면 다시 연결하세요(`mcp_disconnect` + `mcp_connect`).
- **환경 변수가 치환되지 않음.** MCP 설정은 크리처 설정과 동일하게 `${VAR}`와 `${VAR:default}`를 지원합니다.
- **세션 도중 서버가 크래시함.** Stdio 서버는 다음 `mcp_call` 때 다시 띄워집니다. 서버 자체의 로그를 확인하세요.

## 함께 보기

- [설정](configuration.md) — `mcp_servers:` 필드.
- [레퍼런스 / CLI](../reference/cli.md) — `kt config mcp`, `kt mcp list`.
- [개념 / 도구](../concepts/modules/tool.md) — MCP 도구를 특별 취급하지 않는 이유.
