---
title: 래버러토리 (멀티 노드)
summary: KohakuTerrarium을 둘 이상의 머신에 걸쳐 실행하기 — kt lab-host + kt lab-client, 워커별 자격 증명, 프로그래밍 방식 사용, 멀티 노드 테라리움, 재개.
tags:
  - guides
  - laboratory
  - multi-node
  - serving
---

# 래버러토리 (멀티 노드)

래버러토리(laboratory) 계층은 하나의 **호스트(host)** 프로세스가 원격 **워커(worker)** 머신에서 실행되는 크리처들을 조율할 수 있게 해 줍니다. 이 가이드는 실용적인 사용법을 다룹니다. 설계 근거는 [개념 → 래버러토리](../concepts/laboratory.md)를 참고하세요.

## 언제 사용하나

다음과 같은 경우 lab-host 모드를 사용하세요:

- UI를 서빙하는 머신과 다른 머신(GPU 박스, 샌드박스 VM, 클라우드 노드)에서 크리처를 실행하고 싶을 때.
- 각 크리처가 **자기 자신의** OAuth 로그인(Codex, ChatGPT 구독)을 갖게 하고 싶을 때 — OAuth는 프로세스에 묶여 있어 공유할 수 없으며, 워커의 로컬 우선(local-first) 아이덴티티 모델 덕분에 각 워커가 자신의 토큰을 보유할 수 있습니다.
- 크리처의 파일시스템 동작(워크스페이스 파일, 서브프로세스 셸, MCP 서버)이 대시보드와 다른 호스트에 안착하기를 원할 때.

그 밖의 모든 경우(단일 사용자, 단일 머신)에는 `kt serve` / `kt web` / `kt app`을 그대로 사용하세요 — 더 단순합니다.

## 호스트 부팅

```bash
# 포그라운드 (설정하는 동안 권장)
kt serve start --mode lab-host \
               --foreground \
               --lab-bind 0.0.0.0:8100 \
               --lab-token "$(openssl rand -hex 24)" \
               --home-dir ~/.kohakuterrarium-host

# 데몬 (프로덕션, 터미널에서 빠져나감)
kt serve start --mode lab-host \
               --lab-bind 0.0.0.0:8100 \
               --lab-token <shared-secret> \
               --home-dir /var/lib/kohakuterrarium/host
```

플래그:

- `--mode lab-host` — 일반 웹 스택에 더해 워커 연결을 수락합니다. lab-host 모드에서 호스트는 **기본적으로 크리처를 실행하지 않습니다**. 모든 스폰은 워커를 대상으로 해야 합니다(또는 레시피 전용 조율 엔진으로 폴백).
- `--lab-bind host:port` — 워커가 연결하는 WebSocket 엔드포인트. 워커에서 도달 가능한 바인드 주소를 사용하세요. 프로덕션에서는 TLS 종료를 갖춘 nginx / Cloudflare 뒤에 두세요.
- `--lab-token` — 공유 비밀(shared secret). 모든 워커는 Hello 핸드셰이크에서 이를 제시하며, 토큰이 일치하지 않으면 거부됩니다. 루프백이 아닌 주소에 바인드할 때는 **항상 설정하세요**.
- `--home-dir` — `KT_CONFIG_DIR`을 재배치합니다. API 키, OAuth 토큰, LLM 프로필, MCP 서버, 세션이 모두 이 아래에 위치합니다. 생략하면 `~/.kohakuterrarium`이 기본값입니다.

웹 UI는 독립 실행 모드와 동일하게 `--host:--port`(기본 `127.0.0.1:8001`)에서 계속 서빙됩니다. `--lab-bind`는 워커 연결을 위한 *두 번째* 리스너입니다.

## 워커 연결

다른 머신(또는 같은 머신의 다른 셸)에서:

```bash
kt lab-client \
  --host  wss://your-host.example/lab        \
  --token <same-shared-secret>               \
  --name  worker-gpu-1                       \
  --home-dir ~/.kohakuterrarium-workers/gpu1
```

플래그:

- `--host` — 평문은 `ws://`, TLS는 `wss://`. Cloudflare나 nginx 프록시를 쓴다면 이것이 공개 엔드포인트입니다. Lab 프로토콜은 WebSocket을 인식하는 프록시를 변형 없이 통과합니다.
- `--token` — 호스트의 `--lab-token`과 일치해야 합니다.
- `--name` — 호스트가 이 워커를 인식하는 노드 ID. 연결된 워커들 사이에서 고유해야 합니다.
- `--home-dir` — **워커별** 설정 홈. 각 워커에 자신만의 디렉터리를 주어 `api_keys.yaml`, Codex OAuth 토큰, 세션 파일이 충돌하지 않도록 하세요. 이것이 워커에서 Codex를 사용하는 유일하게 건전한 방법입니다.
- `--session-dir` — 선택적 재정의. 기본값은 `<home-dir>/sessions`입니다.

워커가 연결되면, 호스트는 CONTROL `register_creature` 트레이스를 로깅하고, 대시보드의 사이트 선택기에 새 항목이 추가됩니다.

## 워커별 프로바이더 자격 증명

`Settings → Providers`에는 **Manage on:** 드롭다운이 있어, 어느 노드의 자격 증명 스토어를 편집할지 고를 수 있습니다.

- **Host** — 키 + Codex 토큰이 호스트(lab-host 프로세스의 `--home-dir`)에 안착합니다.
- **워커 이름** — 키 + Codex 로그인이 Lab APP을 통해 해당 워커로 라우팅됩니다. 워커는 자신의 `--home-dir/api_keys.yaml`에 기록하고, 자신의 OAuth 브라우저 플로를 시작합니다.

로컬 우선 조회는, `worker-gpu-1`의 크리처가 자신의 OpenAI 키를 다음 순서로 조회한다는 뜻입니다:

1. `worker-gpu-1`의 `<--home-dir>/api_keys.yaml`
2. 워커의 `OPENAI_API_KEY` 환경 변수
3. 호스트의 아이덴티티 스토어(Lab APP `studio.identity` 네임스페이스를 통해) — (1)과 (2)가 모두 빗나갈 때만.

특히 Codex의 경우: OAuth 갱신 토큰은 프로세스에 묶여 있으므로, **Codex는 그것을 사용하는 워커에서 로그인해야 합니다**. 호스트는 갱신을 견디는 방식으로 Codex 토큰을 워커와 공유할 수 없습니다.

## 워커에서 크리처 스폰하기

### UI에서

대시보드의 "New creature" 모달에서 **Site** 선택기는 연결된 모든 워커와 `Host`를 보여 줍니다. 워커를 고르고 평소처럼 설정한 뒤 Spawn을 클릭합니다. 프론트엔드는 다음을 POST합니다:

```http
POST /api/sessions/active/creature
{
  "config_path": "/abs/path/to/creature.yaml",
  "on_node": "worker-gpu-1"
}
```

(lab-host 모드에서 `on_node`는 `start_creature`에 필수입니다 — 호스트는 에이전트를 실행하지 않으므로 호스트에서의 스폰은 거부됩니다.)

### HTTP API에서

모든 세션/토폴로지 엔드포인트는 새 스폰에 대해 `on_node`를 수락하고, 일단 스폰된 뒤에는 홈 레지스트리에 따라 크리처별 작업을 라우팅합니다.

```bash
# worker-gpu-1에 레시피로 정의된 크리처를 스폰
curl -X POST http://localhost:8001/api/sessions/active/creature \
     -H 'Content-Type: application/json' \
     -d '{"config_path": "/home/user/creatures/researcher",
          "on_node": "worker-gpu-1"}'
```

### 프로그래밍 방식

서로 다른 두 가지 프로그래밍 방식 표면이 있습니다. 만들고 있는 것에 맞는 쪽을 고르세요:

#### A) 실행 중인 `kt serve --mode lab-host` 안에 있는 경우

예를 들어: 커스텀 HTTP 라우트, 플러그인, 또는 같은 프로세스에서 스폰된 백그라운드 작업. FastAPI의 의존성 주입을 사용해 활성 서비스를 받으세요:

```python
from fastapi import Depends, APIRouter

from kohakuterrarium.api.deps import get_service
from kohakuterrarium.terrarium.service import TerrariumService

router = APIRouter()

@router.post("/my/spawn")
async def my_spawn(service: TerrariumService = Depends(get_service)):
    info = await service.add_creature(
        "/home/user/creatures/researcher",
        on_node="worker-gpu-1",
        is_privileged=True,
    )
    return {"creature_id": info.creature_id}
```

lab-host 모드에서 주입된 `service`는 실행 중인 `MultiNodeTerrariumService`입니다. **모듈 로드 시점에 `get_service()`를 그냥 호출할 수는 없습니다** — 이것은 결과가 API 부팅 경로에 의존하는 의존성 프로바이더입니다(`api/app.py`의 시작 훅은 `--mode lab-host`가 전달되었을 때만 `set_service(...)`를 호출합니다).

#### B) 자신의 Python 프로그램 안에 lab-host를 임베드하는 경우

데몬 / Python 진입점을 작성하면서 멀티 노드 클러스터를 직접(FastAPI 없이) 구동하고 싶다면, `api/app.py`가 부팅 시 하는 것과 같은 방식으로 호스트 + 서비스를 직접 구축하세요:

```python
import asyncio

from kohakuterrarium.laboratory._internal.host import HostEngine
from kohakuterrarium.laboratory._internal.transport_ws import WebSocketTransport
from kohakuterrarium.laboratory.config import HostConfig
from kohakuterrarium.laboratory.adapters import (
    StudioCatalogAdapter,
    StudioIdentityAdapter,
    TerrariumBroadcastAdapter,
    TerrariumOutputWireAdapter,
)
from kohakuterrarium.session.sync import SessionMirrorWriter
from kohakuterrarium.terrarium import (
    MultiNodeTerrariumService,
    Terrarium,
)
from kohakuterrarium.utils.config_dir import config_dir


async def main():
    # 1. Lab 전송 — 워커 WebSocket 연결을 수락.
    host = HostEngine(
        HostConfig(
            bind_host="0.0.0.0",
            bind_port=8100,
            token="shared-secret",
            heartbeat_timeout_seconds=30.0,
        ),
        WebSocketTransport(),
    )
    await host.start()

    # 2. 조율 엔진 — 노드 간 채널 객체와 (선택적으로) 레시피로 스폰된
    #    크리처를 보유하는 빈 Terrarium. 실제 에이전트 작업은 워커가 수행하며,
    #    이 엔진은 워커에 묶인 스폰에 대해서는 add_creature를 결코 받지 않음.
    coord = Terrarium(session_dir=str(config_dir() / "sessions"))

    # 3. Studio / 당신의 앱이 소비하는 Protocol 표면.
    service = MultiNodeTerrariumService(host=host, coordination_engine=coord)

    # 4. 워커가 질의하는 호스트 측 어댑터들(아이덴티티, 카탈로그,
    #    노드 간 브로드캐스트 / 출력 와이어 포워더, 워커 세션 이벤트
    #    동기화를 흡수하는 세션 미러 라이터).
    StudioIdentityAdapter(host)
    StudioCatalogAdapter(host, is_host=True)
    TerrariumBroadcastAdapter(coord, host)
    TerrariumOutputWireAdapter(coord, host)
    SessionMirrorWriter(host, config_dir() / "sessions" / "mirror")

    # 5. 워커가 최소 하나 연결될 때까지 대기(워커는 Hello/Welcome
    #    핸드셰이크에서 스스로 등록함).
    while not list(service.connected_nodes()):
        await asyncio.sleep(0.5)
    print("connected nodes:", list(service.connected_nodes()))

    # 6. 이제 스폰. ``on_node``는 연결된 워커를 가리켜야 함 —
    #    lab-host 모드에서 호스트에서의 스폰은 start_creature가
    #    거부함(조율 엔진은 레시피 전용).
    info = await service.add_creature(
        "/abs/path/to/creature/on/worker/disk",
        on_node="worker-gpu-1",
        is_privileged=True,
    )
    print(info.creature_id, info.graph_id, info.home_node)

    # 7. Protocol을 통해 채팅을 구동.
    async for token in service.chat(info.creature_id, "hello"):
        print(token, end="", flush=True)

    await host.stop()


asyncio.run(main())
```

워커에서 경로를 해석 가능하게 만드는 두 가지 방법:

1. **공유 파일시스템** — 호스트와 워커가 같은 네트워크 공유를 마운트. 배포가 필요 없습니다.
2. **`studio.deploy`** — Lab을 통해 크리처 폴더를 푸시. 호스트가 로컬 폴더를 순회하며 모든 파일을 해시하고, 바이트를 워커의 `config://recipe/` 스코프로 스트리밍한 뒤, 워커 측 절대 경로를 반환합니다:

```python
from pathlib import Path
from kohakuterrarium.studio.deploy import deploy_creature_to_node

target_path = await deploy_creature_to_node(
    host,                # 1단계의 HostEngine
    node_id="worker-gpu-1",
    src=Path("/home/user/creatures/researcher"),
)
info = await service.add_creature(target_path, on_node="worker-gpu-1")
```

인라인 `AgentConfig`(디스크 어디에도 폴더가 없는 경우)는 설정 객체를 직접 전달하세요 — 패킹된 dict로 와이어를 건너갑니다:

```python
from kohakuterrarium.core.config_types import AgentConfig, InputConfig, OutputConfig

cfg = AgentConfig(
    name="ephemeral",
    system_prompt="You are a tiny SWE agent.",
    input=InputConfig(type="cli"),
    output=OutputConfig(type="stdout"),
    llm_profile="openai/gpt-4o-mini",
)
info = await service.add_creature(cfg, on_node="worker-gpu-1")
```

## 멀티 노드 테라리움

*테라리움*(멀티 크리처 그래프)은 노드 간 채널을 통해 워커들에 걸칠 수 있습니다. 레시피 파일은 (아직) 크리처별 노드 타게팅을 포함하지 않으므로, 토폴로지를 명령형으로 구축하세요:

```python
# alpha를 worker-1에, bravo를 worker-2에 스폰
alpha = await service.add_creature(alpha_cfg, on_node="worker-1")
bravo = await service.add_creature(bravo_cfg, on_node="worker-2")

# 노드 간 연결 — 양쪽에 채널을 자동 생성하고,
# send + listen을 와이어링하고, 브로드캐스트 어댑터를 통해 교차 구독하고,
# 클러스터 링크를 기록함.
result = await service.connect(alpha.creature_id, bravo.creature_id)
print(result.channel, result.delta_kind)  # "alpha_to_bravo", "cross_node"
```

`connect` 이후, `alpha`와 `bravo`는 **클러스터**를 이룹니다. 모든 읽기 API(목록, 기록 뷰어, 런타임 그래프 스냅샷, 채팅 WS)에서 이 클러스터는 크리처가 둘인 하나의 논리적 세션처럼 보입니다 — 각 워커가 여전히 자신의 엔진 그래프 + 세션 파일을 소유하고 있더라도 말입니다.

## 재개

워커의 단일 크리처(같은 워커에서 같은 세션을 재개하거나, 다른 워커로 옮기기):

```http
POST /api/sessions/{sid}/resume
{"on_node": "worker-1"}
```

클러스터(여러 워커에 걸친 그래프): 전체 멤버 목록을 전달해 각 워커가 자신의 부분을 다시 채택하게 한 뒤, 호스트가 `service.connect`를 다시 발행해 `_cluster_links`를 다시 채웁니다:

```http
POST /api/sessions/{primary_sid}/resume
{
  "on_node": "worker-1",
  "members": [
    {"sid": "graph_abc", "on_node": "worker-1"},
    {"sid": "graph_def", "on_node": "worker-2"}
  ]
}
```

`members`를 생략하면, 라우트가 기본(primary)의 영속된 `cluster_members` 메타에서 자동으로 발견합니다 — 클러스터 토폴로지가 완전한 재시작을 견디도록 `stop_session` 시점에 저장됩니다.

> 재개는 이름이 지정된 모든 워커가 연결되어 있어야 합니다. 하나라도 오프라인이면 `404 not a connected lab node`를 받습니다. 워커를 다시 연결하고 재시도하세요.

와이어에서 실제로 일어나는 일(전체 메커니즘은 [개념 문서](../concepts/laboratory.md) 참고): 호스트가 각 멤버의 미러 파일을 열고, 인메모리 쓰기를 체크포인트하고, 바이트를 대상 워커의 `config://resume/` 스코프로 스트리밍한 뒤, 워커의 `terrarium.session.resume` 어댑터를 호출합니다. 워커는 엔진 그래프를 재구축하고 세션 스토어를 다시 붙입니다. 이후 이벤트는 평소처럼 호스트 미러로 다시 흘러갑니다.

## 흔한 워크플로

### 노트북에서 크리처 옮기기

```bash
# 개발 박스는 대시보드, 코드 에디터, 터미널을 유지.
kt serve start --mode lab-host --foreground \
               --lab-bind 0.0.0.0:8100 --lab-token T

# 더 큰 원격 박스가 실제 에이전트를 실행.
ssh gpu-box "kt lab-client --host wss://laptop.tailnet:8100 \
                           --token T --name gpu-box \
                           --home-dir ~/.kohakuterrarium-gpu"

# 대시보드의 New-creature 사이트 선택기에서 "gpu-box"를 고름.
```

### 워커에서의 Codex

호스트는 Codex 토큰을 워커와 공유할 수 없습니다. 워커에서 로그인하세요:

1. Settings → Providers → **Manage on:** 을 워커로 설정.
2. **Codex login**을 클릭. OAuth 브라우저가 *워커의 머신에서* 열립니다(헤드리스라면 디바이스 코드 URL을 출력).
3. 플로를 완료. 토큰이 `<worker --home-dir>/codex-auth.json`에 안착합니다.
4. Codex 기반 모델로 그 워커에 아무 크리처나 스폰합니다. 로컬 우선 IdentityCache를 통해 로컬 토큰을 가져옵니다.

### 노트북 두 대, 공유 세션

두 노트북 모두 `kt serve --mode lab-host`를 실행하는 세 번째 박스에 연결합니다. 어느 노트북의 대시보드든 같은 세션 목록, 같은 크리처를 보며, 워커 세션 파일의 호스트 미러를 통해 그들과 채팅합니다. (세션 파일은 크리처를 호스팅하는 워커 어디든 위치하며, 미러는 호스트에 있습니다.)

### 분산 디버깅

각 워커는 자신의 파일시스템, 터미널(`TerrariumPtyAdapter`), 프로세스 그룹을 가집니다. `worker-test`의 크리처는 개발 박스를 건드리지 않고 `pytest`를 실행할 수 있습니다. 호스트의 PTY 패널이 stdin/stdout/stderr를 투명하게 프록시합니다.

## 와이어링 검증

```bash
# 호스트에서
curl http://localhost:8001/api/runtime/graph | jq '.nodes'

# 호스트와 연결된 모든 워커가, 각자의 크리처 명단과 함께
# 나열되어야 함.
```

```python
from kohakuterrarium.api.deps import get_service
svc = get_service()
print(list(svc.connected_nodes()))      # ['worker-1', 'worker-2']
print(svc._cluster_links)               # frozenset((node, gid)) 쌍의 집합
```

워커가 `connected_nodes()`에는 나타나지만 그 크리처가 보이지 않는다면: 워커의 stderr를 확인하세요 — 대부분의 부팅 시점 어댑터 오류는 워커 측에서 WARNING 레벨로 로깅되며 호스트 로그에는 나타나지 않습니다.

## 문제 해결

| 증상 | 유력한 원인 |
|---------|--------------|
| 스폰 시 `"on_node" is required` | lab-host 모드인데 호스트에서 스폰하려 했습니다. 워커를 고르거나 레시피를 사용하세요(레시피는 여전히 조율 엔진에서 실행됩니다). |
| 워커가 연결되자마자 즉시 끊김 | 토큰 불일치. Hello/Welcome 핸드셰이크가 거부를 INFO로 로깅합니다. |
| `worker 'X' resume failed: Session has no config_path or config_snapshot in metadata` | 미러 파일이 1.5.x 메타 동기화 순서 이전 것입니다. 크리처를 새로 스폰하고 새 파일에서 재개하세요. |
| Codex `re-login due to process mismatch` 오류 | 워커 프로세스에서 호스트의 Codex 토큰을 사용하고 있습니다. Settings → Providers에서(Manage on: 을 그 워커로 설정) **워커에서** Codex에 로그인하세요. |
| `worker 'X' is not a connected lab node` (재개) | 워커가 끊겼습니다. `kt lab-client …`로 다시 연결하고 재시도하세요. |
| 원격 스폰에서 경로 형식 `add_creature("./creature/")`가 실패 | 워커가 그 경로를 볼 수 없습니다. 파일시스템을 공유하거나 먼저 `studio.deploy.deploy_creature_to_node(...)`를 호출하세요. |

## 레퍼런스

- CLI: [`kt serve start`](../reference/cli.md)와 `kt lab-client --help`를 참고하세요.
- HTTP API: 기존의 모든 `/api/sessions/...` 엔드포인트는 `on_node`를 수락합니다(스폰의 경우 POST 본문 필드, 아이덴티티 라우트의 경우 `?node=` 쿼리). [HTTP API 레퍼런스](../reference/http.md)를 참고하세요.
- Python: `kohakuterrarium.terrarium.MultiNodeTerrariumService`(lab-host 모드), `RemoteTerrariumService`(워커별 핸들), `kohakuterrarium.laboratory.ClientConnector`(워커의 클라이언트 객체 — 직접 임베드한 워커를 구동).
- 개념: [래버러토리](../concepts/laboratory.md) — 와이어 포맷, 세션 동기화, 재개 의미론, 아이덴티티 모델.
