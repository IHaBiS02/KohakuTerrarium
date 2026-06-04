---
title: 서빙
summary: HTTP API + WebSocket + 웹 대시보드를 위한 kt serve, 그리고 kt app을 통한 네이티브 데스크톱.
tags:
  - guides
  - serving
  - http
---

# 서빙

KohakuTerrarium의 웹 UI, 데스크톱 앱, 또는 오래 살아남는 데몬을 운영하는 독자를 위한 문서입니다.

세 가지 명령이 있습니다. `kt web`(포그라운드 웹 서버), `kt app`(pywebview를 통한 데스크톱 창), `kt serve`(분리된 데몬). 셋은 동일한 FastAPI 백엔드와 Vue 프론트엔드를 공유하며, 수명 주기와 전송 방식에서 차이가 납니다.

개념 입문: [Python 객체로서의 에이전트](../concepts/python-native/agent-as-python-object.md) — 서빙 계층은 코어 런타임의 또 다른 소비자일 뿐입니다.

## 어느 것을 원하나요?

| 표면 | 수명 주기 | 언제 |
|---|---|---|
| `kt web` | 포그라운드. Ctrl+C로 종료 | 이 컴퓨터의 브라우저에서 `http://127.0.0.1:8001`을 열고 싶을 때. |
| `kt app` | 포그라운드. 창을 닫으면 종료 | 네이티브한 느낌의 데스크톱 앱. `pywebview`가 필요합니다. |
| `kt serve` | 분리된 데몬. 터미널보다 오래 살아남음 | 오래 실행되는 에이전트, SSH 세션, 원격 머신, 지속적 워크플로. |

셋 모두 같은 API와 프론트엔드를 사용합니다. 수명 주기를 기준으로 고르세요.

## `kt web`

```bash
kt web
kt web --host 0.0.0.0 --port 9000
kt web --dev
kt web --log-level DEBUG
```

- 기본 호스트 `127.0.0.1`, 포트 `8001`(사용 중이면 자동 증가).
- `--dev`는 API만 서빙합니다. HMR을 위해서는 `npm run dev --prefix src/kohakuterrarium-frontend`를 별도로 실행하세요.
- Ctrl+C 전까지 계속 실행됩니다.

빌드된 프론트엔드가 없으면 플레이스홀더가 보입니다 — 소스에서 한 번 빌드해 두세요:

```bash
npm install --prefix src/kohakuterrarium-frontend
npm run build --prefix src/kohakuterrarium-frontend
```

PyPI 설치본에는 빌드된 에셋이 포함되어 있습니다.

## `kt app`

```bash
kt app
kt app --port 8002
```

pywebview를 사용해 네이티브 데스크톱 창을 열고, 임베드된 API 서버와 통신합니다. PyPI 설치본에는 `pywebview`가 포함되어 있습니다. 소스 설치본은 일반 editable 설치를 사용해 의존성이 갖춰지도록 하세요.

창을 닫으면 서버가 멈춥니다.

## `kt serve`

```bash
kt serve start                  # 분리된 데몬
kt serve start --host 0.0.0.0 --port 8001 --dev --log-level INFO
kt serve status                 # running/stopped/stale, PID, URL, 가동 시간
kt serve logs --follow          # 데몬 로그 추적
kt serve logs --lines 200
kt serve stop                   # SIGTERM + 유예(기본 5초) 후 SIGKILL
kt serve stop --timeout 30
kt serve restart                # stop 후 start
```

상태 파일:

```
~/.kohakuterrarium/run/web.pid    # 프로세스 ID
~/.kohakuterrarium/run/web.json   # url, host, port, started_at, git commit, version
~/.kohakuterrarium/run/web.log    # stdout + stderr
```

`kt serve status`는 PID 파일은 있지만 프로세스가 없으면 `stale`로 보고합니다 — `rm ~/.kohakuterrarium/run/web.*`로 제거하거나 `kt serve start`가 정리하도록 두세요.

### 개발용 데몬

```bash
kt serve start --dev
npm run dev --prefix src/kohakuterrarium-frontend
```

프론트엔드 HMR은 데몬 API를 향하고, 데몬은 터미널보다 오래 살아남으므로, 둘 다 얻을 수 있습니다.

## 언제 데몬을 선호해야 하나

- SSH 세션이 자꾸 끊긴다 — `kt serve start`에서 작업하고 `ssh -L 8001:localhost:8001`로 다시 연결하세요.
- 항상 터미널을 열어 두고 싶지는 않은 원격 머신.
- 터미널이 끊긴다고 해서 절대 죽으면 안 되는, 오래 실행되는 모니터링 에이전트.
- 여러 사용자가 같은 인스턴스에 접속(`--host 0.0.0.0`으로 바인드. 단, 인증이 있는 리버스 프록시를 사용하세요 — API에는 내장 인증이 없습니다).

## API 그 자체

세 표면 모두 동일한 FastAPI 앱을 노출합니다:

- `/api/agents`, `/api/terrariums`, `/api/creatures`, `/api/channels`, `/api/configs`, `/api/sessions` 아래의 REST 엔드포인트
- 스트리밍 채팅, 채널 관찰, 로그 추적을 위한 WebSocket 엔드포인트

전체 엔드포인트 목록: [레퍼런스 / HTTP API](../reference/http.md).

## 문제 해결

- **`kt web`이 "frontend not built"를 출력함.** 위의 빌드 단계를 참고하거나, `kt web --dev`를 쓰고 `vite dev`를 따로 실행하세요.
- **`kt serve status`가 `stale`이라고 함.** kill -9로 인한 오래된 PID 파일입니다. `kt serve start`를 다시 실행하거나(정리됨) `~/.kohakuterrarium/run/web.*`를 제거하세요.
- **두 인스턴스가 포트 8001을 두고 다툼.** `kt web`은 자동 증가합니다. `kt serve`는 설정된 포트가 점유되어 있으면 실패합니다. `--port`를 사용하세요.
- **`kt web`에서 브라우저가 열리지 않음.** URL만 출력합니다. 직접 여세요.
- **다른 호스트에서 데몬에 도달할 수 없음.** `127.0.0.1`에 바인드했습니다. `--host 0.0.0.0`으로 다시 시작하고 프록시를 앞단에 두세요.
- **`kt app`이 즉시 크래시함.** `pywebview`가 없으면 `kohakuterrarium`을 재설치/업그레이드하세요. 그렇지 않으면 `kt web`으로 대체하세요.

## 함께 보기

- [프론트엔드 레이아웃](frontend-layout.md) — UI에서 사용할 수 있는 패널과 프리셋.
- [레퍼런스 / HTTP API](../reference/http.md) — REST + WebSocket 엔드포인트.
- [레퍼런스 / CLI](../reference/cli.md) — `kt web`, `kt app`, `kt serve` 플래그.
- [ROADMAP](../../ROADMAP.md) — 계획된 데몬 기반 워크플로.
