---
title: 테라리움
summary: 채널, 출력 와이어링, 특권 노드, 핫플러그, 관찰을 갖춘 수평 멀티 에이전트.
tags:
  - guides
  - terrarium
  - multi-agent
---

# 테라리움

협력해야 하는 여러 크리처를 조합하는 독자를 위한 문서입니다.

**테라리움(terrarium)** 은 프로세스 안에서 실행 중인 모든 크리처를 호스팅하는 런타임 엔진입니다. 단독 에이전트는 크리처가 하나인 그래프이고, 멀티 크리처 팀은 채널로 연결된 그래프입니다. 엔진은 수명 주기, 공유 채널, 핫플러그, 출력 와이어링, 그리고 그래프 변경에 따라오는 토폴로지·세션 관리를 담당합니다. 엔진은 LLM을 실행하지 않고 추론 루프도 없습니다. LLM은 그 안의 크리처에 있습니다. 엔진이 *결정하는* 것은 구조적인 문제입니다. 어떤 크리처들이 하나의 연결 컴포넌트를 공유하는지, 어떤 채널 트리거가 어떤 에이전트에서 발화하는지, 각 턴 종료 출력이 어디로 전달되는지, 어떤 세션 스토어가 어떤 그래프를 뒷받침하는지 같은 것들이죠. 크리처는 자신이 테라리움 안에 있다는 것을 모릅니다. 채널 이름으로 수신하고 채널 이름으로 송신할 뿐이며, 그 이름들을 실재하게 만드는 것은 엔진입니다.

`terrarium.yaml` 설정은 **레시피(recipe)** 입니다. "이 크리처들을 추가하고, 이 채널들을 선언하고, 이 엣지들을 연결하라"는 일련의 동작을 엔진에 적용하는 것이죠. 더 이상 별개의 엔티티 종류가 아닙니다.

개념 입문: [테라리움](../concepts/multi-agent/terrarium.md), [특권 노드](../concepts/multi-agent/privileged-node.md), [동적 그래프](../concepts/multi-agent/dynamic-graph.md), [채널](../concepts/modules/channel.md).

우리는 테라리움을 수평 멀티 에이전트를 위한 **제안된 아키텍처(proposed architecture)** 로 다룹니다. 구성 요소들은 함께 동작하며(와이어링 + 채널 + 핫플러그 + 관찰 + 루트로의 수명 주기 핑), kt-biome의 네 가지 테라리움이 이를 처음부터 끝까지 실행해 봅니다. 우리가 아직 배워 가는 중인 것은 관용적 표현(idiom)입니다. 아래의 [솔직한 입장](#position-honestly)과 [ROADMAP](../../ROADMAP.md)을 참고하세요.

## 설정 구조

```yaml
terrarium:
  name: swe-team
  root:
    base_config: "@kt-biome/creatures/general"
    system_prompt_file: prompts/root.md    # 팀별 위임 프롬프트, 테라리움과 같은 위치에 둠
  creatures:
    - name: swe
      base_config: "@kt-biome/creatures/swe"
      output_wiring: [reviewer]            # 결정적 엣지: 모든 swe 턴 → reviewer
      channels:
        listen:   [tasks, feedback]
        can_send: [status]
    - name: reviewer
      base_config: "@kt-biome/creatures/swe"
      system_prompt_file: prompts/reviewer.md   # 별도 크리처가 아니라 프롬프트로 표현한 리뷰어 역할
      channels:
        listen:   [status]
        can_send: [feedback, results, status]  # 조건부: 승인 → results, 수정 → feedback
  channels:
    tasks:    "work items the team pulls from"
    feedback: "review notes routed back to the writer"
    results:  "approved drafts"
    status:   "broadcast status pings"
```

- **`creatures`** — 단독 크리처와 동일한 상속 및 재정의 규칙을 따릅니다. 각 크리처는 추가로 `channels.listen` / `channels.can_send`와 선택적인 `output_wiring`을 받습니다.
- **`channels`** — 선택적인 한 줄 설명과 함께 이름으로 선언됩니다. 모든 채널은 브로드캐스트입니다. 모든 리스너가 모든 송신을 봅니다. 엔진 계층에는 큐/소비(consume) 모드가 없습니다.
- **`output_wiring`** — 이 크리처의 턴 종료 출력을 자동으로 받는 대상들의 크리처별 목록입니다. [출력 와이어링](#output-wiring)을 참고하세요.
- **`root`** — 그래프를 관리하도록 승격된, 선택적인 사용자 대면 크리처입니다. 아래를 참고하세요. kt-biome은 단독 `root` 크리처를 제공하지 않습니다. 각 테라리움이 자체 `prompts/root.md`를 가져옵니다.

필드 레퍼런스: [reference/configuration](../reference/configuration.md).

## 자동 생성 채널

런타임은 항상 다음을 만듭니다:

- 크리처마다 하나씩, 그 크리처 이름을 딴 채널. 다른 크리처가
  `send_message`로 DM을 보낼 수 있게 합니다.
- `root`가 설정되어 있으면 `report_to_root` 채널. 다른 모든 크리처가
  송신할 수 있고 root만 수신하도록 연결됩니다.

이것들은 직접 선언할 필요가 없습니다.

## 채널이 연결되는 방식

각 크리처에 대해, 각 `listen:` 항목마다, 런타임은 메시지가 도착하면 컨트롤러를 발화시키는 `ChannelTrigger`를 등록합니다. 시스템 프롬프트는 그 크리처가 어떤 채널을 수신하고 어떤 채널로 송신할 수 있는지 알려 주는 짧은 토폴로지 문단을 받습니다.

`send_message` 도구가 자동으로 추가됩니다. 크리처는 `channel`과 `content` 인자로 이 도구를 호출하여 송신합니다. 기본 bracket 형식에서는 다음과 같습니다:

```
[/send_message]
@@channel=review
@@content=...
[send_message/]
```

크리처가 `tool_format: xml`이나 `native`를 사용하면 호출 모양이 달라지지만, 의미는 동일합니다. [크리처 — 도구 형식](creatures.md)을 참고하세요.

## 테라리움 실행

```bash
kt terrarium run @kt-biome/terrariums/swe_team
```

플래그:

- `--mode tui|cli|plain` (기본값 `tui`)
- `--seed "Fix the auth bug."` — seed 채널에 시작 메시지 주입
- `--seed-channel tasks` — seed를 받을 채널 재정의
- `--observe tasks review status` / `--no-observe` — 채널 관찰
- `--llm <profile>` — 모든 크리처에 대한 재정의
- `--session <path>` / `--no-session` — 영속성

TUI 모드에서는 멀티 탭 뷰가 제공됩니다. root(있다면), 각 크리처, 그리고 관찰 중인 채널. CLI 모드에서는 첫 번째 크리처(또는 root)가 RichCLI로 마운트됩니다.

실행하지 않고 테라리움 정보 보기:

```bash
kt terrarium info @kt-biome/terrariums/swe_team
```

## 특권 노드 (`root:`) 패턴

레시피의 `root:` 키워드는 그래프 안의 크리처를 [특권 노드](../concepts/glossary.md#privileged-node)로 승격합니다. 이 노드는 팀을 바깥이 아니라 안에서 관리합니다:

- 자기 그래프의 모든 크리처 채널을 자동으로 수신합니다.
- 다른 모든 크리처가 송신하도록 연결된 `report_to_root` 채널을 받습니다.
- [group 도구](../concepts/glossary.md#group-tools)(`group_add_node`, `group_remove_node`, `group_start_node`, `group_stop_node`, `group_channel`, `group_wire`, `group_status`)를 가집니다.
- 현재 크리처, 채널, 수신/송신 와이어링, 출력 와이어 엣지를 나열하는 생성된 "그래프 인식(graph awareness)" 프롬프트 섹션을 자동으로 받습니다. 토폴로지가 변하면 이 섹션이 갱신됩니다.
- 테라리움이 TUI/CLI 모드로 실행될 때 사용자 대면 인터페이스가 됩니다.

단일 대화형 표면을 원할 때 root를 사용하세요. 헤드리스 협력 플로에서는 생략하세요.

```yaml
terrarium:
  root:
    base_config: "@kt-biome/creatures/general"
    system_prompt_file: prompts/root.md   # 팀별 위임 프롬프트
```

kt-biome은 범용 `root` 크리처를 제공하지 않습니다. 각 테라리움이 자체 `root:` 블록과 같은 위치에 둔 `prompts/root.md`를 소유합니다. 이 프롬프트는 자신이 조율하는 팀 바로 옆에 있기 때문에 실제 팀 멤버 이름을 부를 수 있습니다("코딩 → `driver`에게 송신"). 프레임워크는 관리 도구 세트와 토폴로지 인식을 자동으로 제공합니다.

설계 근거는 [concepts/multi-agent/privileged-node](../concepts/multi-agent/privileged-node.md)를 참고하세요.

## 런타임 핫플러그

root에서(도구를 통해) 또는 엔진을 통해 프로그래밍 방식으로:

```python
from kohakuterrarium import Terrarium

async with Terrarium() as engine:
    await engine.apply_recipe("@kt-biome/terrariums/swe_team")
    tester = await engine.add_creature(
        "@kt-biome/creatures/swe", creature_id="tester",
    )
    # tester는 자기 자신만의 싱글톤 그래프에 안착함; connect()가 합쳐 줌.
    swe = engine["swe"]
    result = await engine.connect(swe, tester, channel="review")
    # result.delta_kind == "merge"
```

그래프 간 `connect()`는 두 그래프를 병합합니다. 환경은 합집합이 되고, 부착된 세션 스토어는 하나로 병합되며(`parent_session_ids`가 계보를 기록함), 새 리스너에는 `ChannelTrigger`가 주입됩니다. `disconnect()`는 그래프를 다시 분할하고 부모 세션을 각 쪽으로 복사할 수 있습니다. [`examples/code/terrarium_hotplug.py`](../../examples/code/terrarium_hotplug.py)를 참고하세요.

동일한 변경이 그래프 안의 특권 노드에게도 group 도구를 통해 제공됩니다: `group_add_node`, `group_remove_node`, `group_start_node`, `group_stop_node`, `group_channel`, `group_wire`. 이들이 함께 LLM 주도 특권 노드가 실행 중에 팀을 진화시키는 데 사용하는 그래프 내 "그래프 에디터"를 이룹니다.

핫플러그는 재시작 없이 임시 전문가를 프로비저닝하는 데 유용합니다. 기존 채널이 새 리스너를 받아들이고, 새 크리처는 시스템 프롬프트로 자기 채널 토폴로지를 받습니다.

## 디버깅을 위한 관찰자(Observer)

채널 관찰은 채널 트래픽에 대한 비파괴적 탭(tap)입니다. 소비자(consumer)와 달리, 관찰자는 큐 메시지를 두고 경쟁하지 않고 읽기만 합니다. 프로그래밍 방식 코드는 엔진 이벤트 스트림을 구독하고 채널 메시지를 필터링할 수 있습니다:

```python
from kohakuterrarium import EventFilter, EventKind

async for ev in engine.subscribe(EventFilter(kinds={EventKind.CHANNEL_MESSAGE})):
    print(f"[{ev.channel}] {ev.creature_id}: {ev.payload}")
```

대시보드는 이 아이디어를 attach 정책으로 노출합니다. 기반 채널 메시지를 소비하지 않고 트래픽을 관찰합니다.

## 프로그래밍 방식 테라리움

```python
import asyncio
from kohakuterrarium import Terrarium

async def main():
    engine = await Terrarium.from_recipe("@kt-biome/terrariums/swe_team")
    try:
        # id로 크리처와 대화
        async for chunk in engine["swe"].chat("Fix the auth bug."):
            print(chunk, end="", flush=True)
    finally:
        await engine.shutdown()

asyncio.run(main())
```

더 많은 패턴(이벤트 구독, 핫플러그, 단독 + 레시피 공존)은 [프로그래밍 방식 사용](programmatic-usage.md)과 [`examples/code/`](../../examples/code/)의 실행 가능한 스크립트(`terrarium_solo.py`, `terrarium_recipe.py`, `terrarium_hotplug.py`)를 참고하세요.

런타임 엔진 위의 관리 작업 — 패키지, 활성 세션 핸들, 저장된 세션 영속성, attach 정책, 에디터 플로 — 에는 [`Studio`](studio.md)를 사용하세요.

## 출력 와이어링

채널은 크리처가 `send_message`를 호출하는 것을 잊지 않는 데 의존합니다. 결정적인 파이프라인 엣지 — "코더가 끝낼 때마다, 러너가 작성된 것을 실행해야 한다" — 에 대해 프레임워크는 대안을 제공합니다. 바로 **출력 와이어링(output wiring)** 입니다.

크리처는 자신의 턴 종료 출력이 어디로 가야 하는지 설정에 선언합니다. 매 턴 경계마다, 프레임워크는 `creature_output` `TriggerEvent`를 각 대상의 이벤트 큐에 발생시킵니다. `send_message`도, `ChannelTrigger`도, 중간의 채널도 없습니다.

```yaml
# terrarium.yaml 크리처 블록
- name: coder
  base_config: "@kt-biome/creatures/swe"
  output_wiring:
    - runner                              # 축약 = {to: runner, with_content: true}
    - { to: root, with_content: false }   # 수명 주기 핑 (메타데이터만)
  channels:
    listen: [reverts, team_chat]
    can_send: [team_chat]
```

전체 항목 형태는 [reference / configuration — output wiring](../reference/configuration.md#output-wiring)에 있습니다. 핵심 속성:

- **`to: <creature-name>`** 은 같은 테라리움 안의 다른 크리처로 해석됩니다.
- **`to: root`** 는 매직 문자열 대상입니다. 레시피의 `root:` 키워드가 지정한 특권 노드로 해석됩니다. 수명 주기 핑에 유용합니다. root는 채널을 수신하지 않을 때에도 이 이벤트를 봅니다.
- **`with_content: false`** 는 빈 `content`로 이벤트를 전달합니다. 메타데이터만 담은 "턴 종료가 일어났다" 신호입니다.
- **`prompt` / `prompt_format`** 은 수신자 측 프롬프트 재정의 텍스트를 커스터마이즈합니다.

### 와이어링할 때 vs. 채널을 쓸 때

다음 경우에는 **출력 와이어링**에 손을 뻗으세요:

- 엣지가 결정적입니다 — 한 크리처의 출력이 항상 다음 단계로 갑니다.
- 크리처가 `send_message`로 opt-in 하지 않고도 수명 주기 관찰 가능성을 원합니다.
- 파이프라인이 선형입니다(또는 루프백이 여전히 무조건적인 래칫 루프입니다).

다음 경우에는 **채널**에 머무르세요:

- 엣지가 조건부입니다. 리뷰어는 승인 vs. 수정을 말하고, 분석기는 유지 vs. 폐기를 말합니다. 와이어링은 분기할 수 없지만 채널은 할 수 있습니다.
- 트래픽이 브로드캐스트 / 상태 / 팀 채팅입니다 — 선택적이고, 여러 곳에서 관찰됩니다.
- 여러 크리처가 송신할 수 있고 누구나 수신할 수 있는 그룹 채팅 형태를 원합니다.

두 메커니즘은 하나의 테라리움 안에서 자유롭게 조합됩니다. kt-biome의 `auto_research`는 래칫 엣지(ideator → coder → runner → analyzer)에는 와이어링을 쓰고, 분석기의 유지-vs-폐기 결정과 팀 채팅 상태에는 채널을 씁니다.

### 수신자가 와이어링 이벤트를 보는 방식

이벤트는 대상 크리처의 이벤트 큐에 안착하고, 어떤 트리거든 사용하는 동일한 `_process_event` 경로를 거칩니다. TUI의 수신자 탭은 이어지는 턴을 평소처럼 렌더링합니다(프롬프트 주입, LLM 텍스트, 도구). 수신자에 등록된 플러그인은 기존 `on_event` 훅을 통해 이벤트를 봅니다 — 새 플러그인 API는 없습니다.

## 솔직한 입장

오늘날 대부분의 팀을 다루기에는 두 가지 협력 메커니즘으로 충분합니다. 채널(도구 + 트리거, 자발적)과 출력 와이어링(프레임워크 수준, 자동)입니다. kt-biome 테라리움은 둘 다 실행합니다 — 결정적 파이프라인 엣지에는 와이어링을, 조건부 분기와 그룹 채팅 트래픽에는 채널을 씁니다.

우리가 아직 배워 가는 중인 것은 관용적 표현입니다. 관찰자 패널과 와이어링 이벤트의 TUI 렌더링은 채널 트래픽 렌더링보다 얄팍합니다. 조건부 엣지는 여전히 채널이 필요한데, 와이어링은 분기할 수 없기 때문입니다 — 작은 `when:` 필터는 미리 설계하기보다 사용을 통해 이해하고 싶은 무언가입니다. 콘텐츠 모드(`last_round` vs. `all_rounds` vs. 요약)는 스크래치 추론을 포함하고 싶은 파이프라인에 유용해질 수 있지만, 아직 확실하지 않습니다. 열려 있는 질문 전체는 [ROADMAP](../../ROADMAP.md)을 참고하세요.

단일 부모가 분해를 스스로 할 수 있을 때는 **서브에이전트**(한 크리처 안의 수직 위임)를 선호하세요 — "컨텍스트 격리가 필요해"라는 대부분의 직감에 대한 더 간단한 답입니다. 서로 다른 크리처가 진짜로 협력하기를 원하고 개별 크리처가 단독 설정으로서 이식 가능하게 유지되기를 원할 때 테라리움에 손을 뻗으세요.

## 문제 해결

- **팀이 멈춤, 메시지가 움직이지 않음.** 가장 흔한 원인: 송신자가 `send_message`에 의존했는데 LLM이 잊어버린 경우. 두 가지 해결책:
  - 결정적 파이프라인 엣지에 `output_wiring:`을 추가하세요 — 프레임워크는 잊지 않습니다.
  - (채널 기반으로 남아야 하는 조건부 엣지에 대해) 채널 의무에 관한 송신자의 프롬프트를 강화하세요.
  채널 트래픽을 실시간으로 보려면 `--observe`를 사용하세요.
- **크리처가 채널 메시지에 반응하지 않음.** `listen`에 채널 이름이 포함되어 있고 `ChannelTrigger`가 등록되었는지 확인하세요(`kt terrarium info`가 와이어링을 출력합니다).
- **Root가 크리처들이 무엇을 하는지 볼 수 없음.** `root:`이 선언되면 `report_to_root` 채널이 자동으로 연결되므로, 모든 크리처가 이미 그 안에 보고할 수 있습니다. 명령형으로 크리처를 스폰했다면 그것들이 root의 그래프 안에 있는지 확인하세요(그래프 간 생성은 `connect()` 전까지 그것들을 보이지 않게 둡니다). `send_message`와 무관한 수명 주기 핑을 원한다면 `output_wiring`에 `{to: root, with_content: false}`를 추가하세요.
- **와이어링 대상이 아무것도 받지 못함.** 대상 크리처가 같은 테라리움에 존재하고 실행 중인지 확인하세요. 와이어링은 크리처 이름(또는 매직 `root` 토큰)으로 해석됩니다. 알 수 없거나 중지된 대상은 로깅된 후 건너뜁니다.
- **크리처가 많을 때 시작이 느림.** 각 크리처가 자체 LLM 프로바이더와 트리거 매니저를 시작합니다. 대략 선형적인 시작 시간을 예상하세요.

## 함께 보기

- [크리처](creatures.md) — 각 테라리움 항목은 크리처입니다.
- [컴포지션](composition.md) — 전체 테라리움이 아니라 작은 루프가 필요할 때의 Python 측 대안.
- [프로그래밍 방식 사용](programmatic-usage.md) — `Terrarium` 엔진.
- [개념 / 테라리움](../concepts/multi-agent/terrarium.md) — 테라리움이 왜 지금의 모습인가.
