---
title: 프론트엔드 레이아웃
summary: Vue 3 대시보드가 어떻게 구성되어 있는지, 어디서 확장하는지, 이벤트가 백엔드에서 UI로 어떻게 흐르는지.
tags:
  - guides
  - frontend
  - ui
---

# 프론트엔드 레이아웃

`kt web` / `kt app` / `kt serve`가 서빙하는 웹 대시보드를 사용하거나
커스터마이즈하는 독자를 위한 문서입니다.

대시보드는 설정 가능한 이진 분할 트리를 사용합니다. 모든 창은
리프(패널 하나)이거나 분할(드래그 가능한 핸들로 나뉜 두 자식)
중 하나입니다. 프리셋은 전체 트리를 한 번에 교체하고, 편집
모드는 제자리에서 재배치합니다.

함께 보기: 대시보드를 여는 방법은 [서빙](serving.md)을 참고하세요.

## 핵심 개념

- **패널(panel)**: 단일 책임 뷰(Chat, Files, Activity, State,
  Canvas, Debug, Settings, Terminal 등). 패널은
  `stores/layoutPanels.js`에 등록되며 id로 해석됩니다.
- **분할 트리(split tree)**: 각 노드가 *리프*(패널 하나를 렌더링)
  이거나 *분할*(드래그 가능한 핸들로 공간을 두 자식으로 나눔)인
  이진 트리. 분할은 수평(왼쪽 | 오른쪽) 또는 수직(위 / 아래)일 수
  있습니다.
- **프리셋(preset)**: 이름이 붙은 분할 트리 구성. 프리셋을
  전환하면 전체 트리가 즉시 교체됩니다. 프리셋은 내장(KT와 함께
  배포됨)이거나 사용자가 생성한 것입니다.
- **헤더(header)**: 인스턴스 정보, 프리셋 드롭다운, 레이아웃 편집
  버튼, Ctrl+K 팔레트 트리거, 중지 버튼이 있는 상단 바.
- **상태 바(status bar)**: 모델 전환기, 세션 id, 작업 수,
  런타임이 있는 하단 바.

## 기본 프리셋

| 단축키 | 프리셋 | 레이아웃 |
|----------|--------|--------|
| Ctrl+1 | Chat Focus | chat \| status-dashboard (위) + state (아래) |
| Ctrl+2 | Workspace | files \| editor+terminal \| chat+activity |
| Ctrl+3 | Multi-creature | creatures \| chat \| activity+state |
| Ctrl+4 | Canvas | chat \| canvas+activity |
| Ctrl+5 | Debug | chat+state (위) / debug (아래) |
| Ctrl+6 | Settings | settings (전체 화면) |

인스턴스 페이지는 크리처에는 Chat Focus를, 테라리움에는
Multi-creature를 자동 선택합니다. 인스턴스별로 마지막에 사용한
프리셋은 localStorage에 기억됩니다.

## 편집 모드

**Ctrl+Shift+L**을 누르거나 헤더의 편집 버튼을 클릭하여 편집
모드로 진입합니다. 각 패널 리프는 다음을 갖춘 호박색 바를
표시합니다:

- **Replace**: 피커 모달을 통해 패널을 등록된 임의의 패널로 교체
- **Split H / Split V**: 현재 리프를 둘로 분할하여 새 빈 슬롯 생성
- **Close**: 패널 제거(형제가 부모의 공간을 차지)
- 빈 슬롯의 **"+ Add panel"** 버튼

상단의 편집 모드 배너는 다음을 제공합니다:
- **Save**: 변경 사항 영속화(사용자 프리셋만. 내장은 덮어쓸 수
  없음)
- **Save as new**: 커스텀 이름으로 새 사용자 프리셋 생성
- **Revert**: 모든 변경 사항을 버리고 원본 복원
- **Exit**: 편집 모드 종료(저장하지 않은 변경 사항이 있으면 확인)

모든 편집은 프리셋의 딥 클론에서 일어납니다. 명시적으로 저장하기
전까지 원본은 절대 수정되지 않습니다.

## 키보드 단축키

| 단축키 | 동작 |
|----------|--------|
| Ctrl+1..6 | 프리셋으로 전환 |
| Ctrl+Shift+L | 편집 모드 토글 |
| Ctrl+K | 명령 팔레트 열기 |
| Esc | 편집 모드 종료 |

Ctrl+K는 입력에 포커스가 있어도 항상 작동합니다. 프리셋 단축키는
텍스트 입력/텍스트 영역 안에서는 차단됩니다.

## 명령 팔레트

Ctrl+K로 엽니다. 등록된 모든 명령에 대해 퍼지 매칭합니다:

- `Mode: <preset>`: 임의의 프리셋으로 전환
- `Panel: <panel>`: 패널을 선호 영역에 추가
- `Layout: edit / save as / reset`
- `Debug: open logs`

접두사 라우팅: `>` 명령(기본값), `@` 멘션, `#` 세션, `/` 슬래시
명령.

## 패널

### Chat
주 대화 인터페이스. 메시지 편집+재실행, 재생성, 도구 호출
아코디언, 서브에이전트 중첩을 지원합니다.

### Activity (탭형)
세 개 탭: Session(id, cwd, 크리처/채널), Tokens(in/out/cache +
컴팩트 임계값이 있는 컨텍스트 바), Jobs(중지 버튼이 있는 실행
중인 도구 호출).

### State (탭형)
네 개 탭: Scratchpad(에이전트의 작업 메모리에서 가져온 키-값
쌍), Tool History(세션의 모든 도구 호출), Memory(세션 이벤트에
대한 FTS5 검색), Compaction(컨텍스트 컴팩션 이력).

### Files
새로 고침 기능이 있는 파일 트리와, 에이전트가 읽기/쓰기/오류를
일으킨 파일을 동작별로 그룹화하여 보여 주는 "Touched" 뷰.

### Editor
파일 탭, 변경 표시기, Ctrl+S 저장이 있는 Monaco 에디터. 마크다운
파일(.md/.markdown/.mdx)의 경우, 토글로 Monaco(코드 모드)와
Vditor(툴바, 수식, 코드 블록이 있는 리치 WYSIWYG 마크다운) 사이를
전환합니다.

### Canvas
어시스턴트 메시지에서 긴 코드 블록(15줄 이상)과 `##canvas##`
마커를 자동 감지합니다. 줄 번호가 있는 구문 강조 코드, 렌더링된
마크다운, 또는 샌드박스된 HTML을 보여 줍니다. 탭 스트립에 복사
및 다운로드 버튼이 있습니다.

### Terminal
에이전트의 작업 디렉터리에서 PTY 셸(bash/PowerShell)에 연결된
xterm.js 터미널. Nerd Font 글리프, 크기 조정, 라이트/다크 테마를
지원합니다.

### Debug (탭형)
네 개 탭: Logs(WebSocket을 통한 API 서버 로그의 라이브 테일),
Trace(도구 호출 타이밍의 워터폴), Prompt(diff가 있는 현재 시스템
프롬프트), Events(모든 채팅 스토어 메시지의 파이어호스).

### Settings (탭형)
일곱 개 탭: Session, Tokens, Jobs, Extensions(설치된 패키지),
Triggers(활성 트리거), Cost(토큰 비용 추정), Environment(cwd +
가려진 환경 변수).

### Creatures (테라리움 전용)
상태 점이 있는 크리처 목록 + 채널 목록. 크리처를 클릭하면 채팅
탭이 전환됩니다.

## 창으로 분리

편집 모드에서, `supportsDetach: true`인 패널은 Pop Out kebab
동작을 통해 떼어낼 수 있습니다. 분리된 창은
`/detached/<instanceId>--<panelId>`에 있는 최소 셸로, 백엔드에
독립적으로 연결됩니다.

## 상태 바

항상 하단에 표시됩니다:
- 인스턴스 이름 + 상태 점
- 모델 빠른 전환기(드롭다운) + 설정 톱니바퀴
- 세션 id(클릭하여 복사)
- 실행 중인 작업 수
- 경과 런타임

## 기술적 세부 사항

분할 트리는 평범한 JSON 구조로 저장됩니다:
```json
{
  "type": "split",
  "direction": "horizontal",
  "ratio": 70,
  "children": [
    { "type": "leaf", "panelId": "chat" },
    { "type": "split", "direction": "vertical", "ratio": 50,
      "children": [
        { "type": "leaf", "panelId": "activity" },
        { "type": "leaf", "panelId": "state" }
      ]
    }
  ]
}
```

`LayoutNode.vue` 컴포넌트는 재귀적입니다: 분할은 드래그 가능한
핸들로 두 자식을 렌더링하고, 리프는 `<component :is>`를 통해 패널
컴포넌트를 렌더링합니다. 패널 런타임 props는 라우트 페이지로부터
Vue의 provide/inject를 통해 흐릅니다.

## 함께 보기

- [서빙](serving.md) — `kt web` / `kt app` / `kt serve`를 통해 대시보드 열기.
- [개발 / 프론트엔드](../dev/frontend.md) — 기여자를 위한 아키텍처.
