---
title: 프런트엔드
summary: Vue 3 대시보드 레이아웃, 상태 스토어, WebSocket 연결, UI 변경 기여 방법.
tags:
  - dev
  - frontend
---

# 프런트엔드 아키텍처

Vue 3 웹 대시보드를 위한 개발자 참고 문서입니다. 컴포넌트 트리, 스토어 설계,
WebSocket 프로토콜, 새 패널을 추가하는 방법을 다룹니다.

## 개발 루프

소스는 `src/kohakuterrarium-frontend/`에 있습니다. 빌드 결과물은
`src/kohakuterrarium/web_dist/`에 생성됩니다(`vite.config.js:48`에서 설정).
`api/app.py`와 `serving/web.py`의 FastAPI 앱은 이를 정적 파일로 제공합니다.

```bash
# 개발 서버(hot reload, 프록시를 통해 Python API를 가리킴)
npm run dev --prefix src/kohakuterrarium-frontend

# 프로덕션 빌드(src/kohakuterrarium/web_dist에 기록)
npm run build --prefix src/kohakuterrarium-frontend

# Lint / format
npm run lint   --prefix src/kohakuterrarium-frontend
npm run format --prefix src/kohakuterrarium-frontend

# 단위 테스트(vitest + jsdom)
npm run test   --prefix src/kohakuterrarium-frontend
```

KT를 배포할 때는 `pip install -e .` 또는 패키징 전에 `npm run build`를 실행하여
`web_dist/`를 채워야 합니다. Python 쪽은 설치된 패키지의 일부로 빌드된 번들을
배포합니다.

## 스택

- **Vue 3.5+**와 `<script setup>` composition API
- **Pinia 3** 상태 관리(chat에는 options API 스토어, layout/canvas/palette에는
  composition API 사용)
- **Vite**(rolldown-vite)와 UnoCSS, unplugin-auto-import,
  unplugin-vue-components, unplugin-vue-router
- **Element Plus 2.11** 대화상자, 드롭다운, 선택 입력, 툴팁
- **Monaco Editor** 코드 편집
- **Vditor** 리치 마크다운 편집
- **xterm.js** 터미널 패널
- **highlight.js** 캔버스 코드 뷰어
- **splitpanes**(레거시, 오래된 SplitPane.vue 컴포넌트에서만 사용)

## 디렉터리 구조

```
src/kohakuterrarium-frontend/src/
├── App.vue                    # 루트: NavRail + router-view + 전역 composables
├── main.js                    # Pinia + router + 패널 등록(동기!)
├── style.css                  # 테마 변수, font stacks
├── components/
│   ├── chat/                  # ChatPanel, ChatMessage, ToolCallBlock
│   ├── chrome/                # AppHeader, StatusBar, ModelSwitcher,
│   │                            CommandPalette, ToastCenter
│   ├── common/                # StatusDot, SplitPane, GemBadge, MarkdownRenderer
│   ├── editor/                # EditorMain, MonacoEditor, VditorEditor,
│   │                            FileTree, FileTreeNode, EditorStatus
│   ├── layout/                # WorkspaceShell, LayoutNode, EditModeBanner,
│   │                            PanelHeader, PanelPicker, SavePresetModal,
│   │                            NavRail, NavItem, Zone*.vue (legacy)
│   ├── panels/                # ActivityPanel, StatePanel, FilesPanel,
│   │                            CreaturesPanel, CanvasPanel, SettingsPanel,
│   │                            DebugPanel, TerminalPanel
│   │   ├── canvas/            # CodeViewer, MarkdownViewer, HtmlViewer
│   │   ├── debug/             # LogsTab, TraceTab, PromptTab, EventsTab
│   │   └── settings/          # ModelTab, PluginsTab, ExtensionsTab, etc.
│   ├── registry/              # ConfigCard
│   └── status/                # StatusDashboard(큰 탭형 상태 패널)
├── composables/
│   ├── useKeyboardShortcuts.js  # Ctrl+1..6, Ctrl+Shift+L, Ctrl+K
│   ├── useBuiltinCommands.js    # Palette 명령 레지스트리
│   ├── useAutoTriggers.js       # Canvas 알림, error→debug
│   ├── useArtifactDetector.js   # 채팅에서 코드 블록을 스캔 → canvas store
│   ├── useLogStream.js          # /ws/logs WebSocket composable
│   └── useFileWatcher.js        # /ws/files WebSocket composable(Windows에서는 미사용)
├── stores/
│   ├── chat.js                # WebSocket 채팅, messages, runningJobs, tokenUsage
│   ├── layout.js              # Presets, panels, edit mode, split tree mutations
│   ├── layoutPanels.js        # Panel + preset 등록(main.js에서 호출)
│   ├── canvas.js              # Artifact 감지 + 저장
│   ├── files.js               # 채팅 이벤트에서 파생된 수정 파일
│   ├── scratchpad.js          # Scratchpad REST client
│   ├── palette.js             # Command palette 레지스트리 + fuzzy search
│   ├── notifications.js       # Toast + history
│   ├── instances.js           # 실행 중인 instance 목록
│   ├── editor.js              # 열린 파일, 활성 파일, 트리
│   ├── theme.js               # Dark/light toggle
│   └── ...
├── pages/
│   ├── instances/[id].vue     # 메인 instance 뷰(WorkspaceShell)
│   ├── editor/[id].vue        # 에디터 중심 뷰(WorkspaceShell)
│   ├── detached/[key].vue     # 팝아웃 단일 패널
│   ├── panel-debug.vue        # 디버그 페이지: 각 패널을 탭으로 표시
│   ├── index.vue, new.vue, sessions.vue, registry.vue, settings.vue
│   └── ...
└── utils/
    ├── api.js                 # Axios HTTP client(모든 REST endpoints)
    └── layoutEvents.js        # 컴포넌트 간 액션용 CustomEvent bus
```

## 레이아웃 시스템

### 이진 분할 트리

레이아웃은 각 노드가 다음 중 하나인 재귀 이진 트리입니다.

```js
// Split: 드래그 가능한 구분선을 가진 두 자식
{ type: "split", direction: "horizontal"|"vertical", ratio: 0-100, children: [Node, Node] }

// Leaf: 패널 하나를 렌더링
{ type: "leaf", panelId: "chat" }
```

`LayoutNode.vue`는 재귀 렌더러입니다. split의 경우 pointer-captured drag handle이
있는 flex 컨테이너에 두 자식을 렌더링합니다. leaf의 경우 layout 스토어에서 패널
컴포넌트를 resolve하고 `<component :is>`로 렌더링합니다.

### 패널 등록

패널은 앱 시작 시 `stores/layoutPanels.js`에서 등록됩니다(`app.mount()` 전 동기 실행).

```js
layout.registerPanel({
  id: "chat",
  label: "Chat",
  component: ChatPanel,
});
```

Vue reactivity가 감싸지 않도록 `component`는 내부적으로 `markRaw()`로 래핑됩니다.

### 프리셋

프리셋은 id, label, 선택적 shortcut을 가진 트리 정의입니다.

```js
const CHAT_FOCUS = {
  id: "chat-focus",
  label: "Chat Focus",
  shortcut: "Ctrl+1",
  tree: hsplit(70, leaf("chat"), vsplit(65, leaf("status-dashboard"), leaf("state"))),
};
```

헬퍼 함수 `hsplit(ratio, left, right)`, `vsplit(ratio, top, bottom)`,
`leaf(panelId)`는 트리 노드를 간결하게 만듭니다.

### 패널 props

라우트 페이지(예: `pages/instances/[id].vue`)는 Vue의
`provide("panelProps", computed(() => ({...})))`를 통해 패널에 런타임 props를
제공합니다. `LayoutNode`는 이를 inject하고 `panelId`를 기준으로 각 leaf 컴포넌트에
적절한 조각을 전달합니다.

### 편집 모드

`layout.enterEditMode()`는 활성 프리셋을 deep-clone합니다. 모든 트리 변경(replace,
split, close)은 clone에 적용됩니다. `layout.exitEditMode()`는 원본을 복원합니다.
`layout.saveEditMode()`는 clone을 영속화합니다(사용자 프리셋만 해당).

## WebSocket 프로토콜

### Chat (`/ws/creatures/{agent_id}` or `/ws/terrariums/{id}`)
기존 프로토콜이며 `stores/chat.js`에서 관리합니다. 텍스트 청크, 도구 start/done,
토큰 사용량, 세션 정보, compaction 이벤트를 스트리밍합니다.

### Logs (`/ws/logs`)
서버 프로세스 로그 tail입니다. 메시지는 `{type: "meta"|"line"|"error", ...}` 형식입니다.
각 줄은 `{ts, level, module, text}`로 파싱됩니다.

### Terminal (`/ws/terminal/{agent_id}`)
에이전트의 작업 디렉터리에서 실행되는 PTY 셸입니다. 메시지는 다음과 같습니다.
- Client → Server: `{type: "input", data: "..."}`, `{type: "resize", rows, cols}`
- Server → Client: `{type: "output", data: "..."}`, `{type: "error", data: "..."}`

### Files (`/ws/files/{agent_id}`)
파일 시스템 watcher(watchfiles)입니다. 메시지는 `{type: "ready"|"change"|"error", ...}`
형식입니다. 변경에는 path + action(added/modified/deleted)이 포함됩니다. 현재
Windows에서는 신뢰성이 낮습니다.

## 새 패널 추가하기

1. `components/panels/MyPanel.vue`를 만듭니다.
2. `stores/layoutPanels.js`에 등록합니다.
   ```js
   import MyPanel from "@/components/panels/MyPanel.vue";
   layout.registerPanel({ id: "my-panel", label: "My Panel", component: MyPanel });
   ```
3. 프리셋 트리에 추가합니다.
   ```js
   tree: hsplit(50, leaf("chat"), leaf("my-panel"))
   ```
4. 패널에 `instance` 같은 런타임 props가 필요하면 라우트 페이지의 `panelProps` computed에
   항목을 추가합니다.

## 테마

`stores/theme.js`는 dark/light 모드를 관리합니다. 컴포넌트는
`useThemeStore().dark`를 반응형으로 사용합니다. CSS는 dark mode override에
`html.dark` 클래스를 사용합니다. UnoCSS `dark:` prefix는 전반에서 동작합니다.

Vditor와 xterm.js에는 각각 자체 테마 시스템이 있습니다. 둘 다 `themeStore.dark`를
watch하고 각자의 theme-switch API를 호출합니다.
