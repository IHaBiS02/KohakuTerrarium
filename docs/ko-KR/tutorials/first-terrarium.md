---
title: 첫 테라리움
summary: 채널과 출력 와이어링으로 두 크리처를 구성한 뒤, 대화형 표면을 위해 root를 추가합니다.
tags:
  - tutorials
  - terrarium
  - multi-agent
---

# 첫 테라리움

**문제:** 두 크리처가 협력하기를 원합니다 — 작성자(writer)가 무언가를 만들고, 리뷰어(reviewer)가 그것을 비평합니다 — 그리고 둘 사이를 오가는 메시지의 흐름을 보고 싶습니다.

**최종 상태:** 두 크리처와 두 채널을 가진 테라리움 설정이 TUI 아래에서 실행되며, 한쪽에서 다른 쪽으로 메시지를 눈에 보이게 전달합니다.

**사전 준비:** [첫 크리처](first-creature.md). `kt-biome`이 설치되어 있고 단일 크리처를 `kt run`할 수 있어야 합니다.

테라리움은 **런타임 엔진**입니다. 채널 그래프, 크리처 수명 주기, 출력 와이어링, 그리고 그래프 변경에 따라오는 토폴로지 + 세션 관리를 담당합니다. LLM을 실행하지 않고 추론 루프도 없습니다 — LLM과 추론은 그 안의 크리처에 들어 있습니다. 전체 계약은 [테라리움 개념](../concepts/multi-agent/terrarium.md)을 참고하세요.

## 1단계 — 폴더 생성

```bash
mkdir -p terrariums
```

테라리움 설정은 어디에 두어도 됩니다. 관례상 크리처 옆에 `terrariums/` 폴더를 둡니다.

## 2단계 — 테라리움 설정 작성

`terrariums/writer-team.yaml`:

```yaml
# Writer + reviewer team.
#   tasks    -> writer  -> review  -> reviewer
#                       <- feedback <- reviewer

terrarium:
  name: writer_team

  creatures:
    - name: writer
      base_config: "@kt-biome/creatures/general"
      system_prompt: |
        You are a concise writer. When you receive a message on
        `tasks`, write a short draft and send it to `review` using
        send_message. When you receive feedback, revise and resend.
      channels:
        listen:    [tasks, feedback]
        can_send:  [review]

    - name: reviewer
      base_config: "@kt-biome/creatures/general"
      system_prompt: |
        You critique drafts. When you receive a message on `review`,
        reply with one or two concrete improvement suggestions on
        `feedback` using send_message. If the draft is good, say so.
      channels:
        listen:    [review]
        can_send:  [feedback]

  channels:
    tasks:    "Incoming work for the writer"
    review:   "Drafts sent to the reviewer"
    feedback: "Review notes sent back"
```

이 와이어링이 하는 일:

- `listen`은 크리처에 `ChannelTrigger`를 등록합니다 — 그 채널 중 하나에 메시지가 도착하면, 크리처가 깨어나 그것을 봅니다.
- `can_send`는 크리처의 `send_message` 도구가 쓸 수 있도록 허용된 채널을 열거합니다. 크리처는 이 목록에 없는 채널에는 도달할 수 없습니다.
- 채널은 `channels:`에서 선택적 한 줄 설명과 함께 한 번 선언됩니다. 모든 채널은 브로드캐스트입니다. 모든 리스너가 모든 전송을 봅니다.

인라인 `system_prompt:`는 상속된 베이스 프롬프트에 이어 붙습니다. 튜토리얼을 자기 완결적으로 유지하기 위해 여기서는 그렇게 합니다. 실제 사용에서는 `system_prompt_file:`을 선호하세요.

## 3단계 — 토폴로지 점검 (선택)

```bash
kt terrarium info terrariums/writer-team.yaml
```

크리처들, 그들의 listen/send 채널 세트, 채널 정의를 출력합니다. 실행 전 좋은 점검입니다.

## 4단계 — 실행

```bash
kt terrarium run terrariums/writer-team.yaml --mode tui --seed "write a one-paragraph product description for a smart kettle" --seed-channel tasks
```

TUI가 크리처별 탭과 채널별 탭과 함께 열립니다. `--seed`는 시작 시 `seed-channel`(기본값 `seed`. 여기서는 `tasks`로 재정의)에 프롬프트를 주입합니다. 작성자가 깨어나 초안을 작성하고 `review`로 보냅니다. 리뷰어가 깨어나 검토한 뒤 `feedback`으로 보냅니다. 작성자가 다시 깨어나 수정합니다.

채널 탭에서 원시 메시지 흐름을, 크리처 탭에서 각자의 추론을 지켜볼 수 있습니다.

## 5단계 — 출력 와이어링으로 핸드오프를 신뢰성 있게 만들기

채널은 조건부 / 선택적 / 브로드캐스트 트래픽에 알맞은 답입니다 — 리뷰어의 "승인 vs. 수정" 결정은 채널에 있어야 할 진짜 선택입니다. 하지만 작성자 → 리뷰어 엣지는 **결정론적**입니다. 작성자가 턴을 끝낼 때마다, 리뷰어가 그것을 봐야 합니다. 작성자의 LLM이 `send_message("review", ...)`를 기억하리라고 믿는 것은 예전의 실패 방식입니다.

프레임워크는 직접적인 대안을 제공합니다. **출력 와이어링**입니다. 크리처 설정에 파이프라인 엣지를 선언하면, 런타임이 턴 종료 시 대상의 이벤트 큐로 곧장 `creature_output` 이벤트를 방출합니다 — 어느 쪽에서도 `send_message`가 필요 없습니다.

`terrariums/writer-team.yaml`을 갱신:

```yaml
terrarium:
  name: writer_team
  creatures:
    - name: writer
      base_config: "@kt-biome/creatures/general"
      system_prompt: |
        You write short product copy. You receive a brief on `tasks`
        and a critique on `feedback`. When you receive feedback, revise
        your draft based on it.
      output_wiring:
        - reviewer                # every writer turn-end → reviewer
      channels:
        listen: [tasks, feedback]
        can_send: []              # no longer needs to send on `review`
    - name: reviewer
      base_config: "@kt-biome/creatures/general"
      system_prompt: |
        You are a strict reviewer. The writer's draft will arrive as a
        creature_output event. If the draft is good, send "APPROVED:
        <draft>" on `feedback`. If not, send specific revision requests
        on `feedback`.
      channels:
        listen: []                # receives writer's output via wiring
        can_send: [feedback]      # reviewer's decision is conditional — keep on channel
  channels:
    tasks:    "Incoming work for the writer"
    feedback: "Review notes sent back"
```

무엇이 바뀌었나:

- 작성자의 `output_wiring: [reviewer]`가 작성자가 `review` 채널로 방출해야 할 필요를 대체합니다.
- `review` 채널 자체가 사라졌습니다 — 와이어링이 그 엣지를 나릅니다.
- 리뷰어는 여전히 `feedback`(채널)을 사용합니다. "승인 vs. 수정"은 와이어링으로 표현할 수 없는 조건부 분기이기 때문입니다.

다시 실행하면, 작성자가 `send_message` 호출을 기억할 필요 없이 래칫이 완료됩니다 — 와이어링은 그와 무관하게 발화합니다.

## 6단계 — 대화형 사용을 위한 root 추가 (선택)

채널 + 와이어링은 헤드리스 협력 팀을 제공합니다. 단일 대화형 표면 — 사용자가 한 에이전트에게 말하고 그 에이전트가 팀을 구동하는 — 을 원한다면, **root**를 추가하세요:

```yaml
terrarium:
  name: writer_team
  root:
    base_config: "@kt-biome/creatures/general"
    system_prompt_file: prompts/root.md   # team-specific delegation prompt
  creatures:
    - ...
```

테라리움 yaml 옆에 `prompts/root.md`를 만드세요 — 위임 스타일만 담으면 됩니다. 프레임워크는 팀의 크리처와 채널을 나열하는 토폴로지 인식 섹션을 자동 생성하고, root가 내부에서 그래프를 관리할 수 있도록 [그룹 도구](../concepts/glossary.md#group-tools)(`group_add_node`, `group_status`, `group_channel`, `group_wire`, …)를 강제 주입합니다.

TUI는 root를 메인 탭에 마운트합니다. 사용자는 root에게 말하고, root는 팀에게 말합니다. 자세한 내용은 [특권 노드 개념](../concepts/multi-agent/privileged-node.md)을 참고하세요.

## 배운 것

- 테라리움은 런타임 엔진입니다. 구조(채널 그래프, 토폴로지, 세션, 출력 와이어링)를 담당하며 자체 LLM을 실행하지 않습니다.
- 크리처는 독립 실행형으로 유지됩니다. 엔진이 누가 무엇을 들을 수 있고, 누가 어디로 보낼 수 있으며, 각자의 턴 종료 출력이 어디로 흐르는지 알려줍니다.
- 두 가지 협력 메커니즘은 자유롭게 조합됩니다:
  - **채널** — 조건부, 선택적, 브로드캐스트. 크리처가 보낼지 여부와 어디로 보낼지를 선택합니다.
  - **출력 와이어링** — 결정론적 파이프라인 엣지. 크리처가 무엇을 하든 모든 턴 종료마다 발화합니다.
- root는 선택적입니다. 헤드리스 워크플로에서는 건너뛰고, 단일 대화형 표면을 원할 때 추가하세요.

## 다음에 읽을 것

- [테라리움 개념](../concepts/multi-agent/terrarium.md) — 계약과 그 경계.
- [특권 노드 개념](../concepts/multi-agent/privileged-node.md) — `root:`로 지정되는 사용자 대면 특권 노드.
- [테라리움 가이드](../guides/terrariums.md) — 실용적인 방법론 레퍼런스.
- [채널 개념](../concepts/modules/channel.md) — 브로드캐스트 의미론, 옵저버, 그리고 채널이 모듈 경계를 넘는 지점.
