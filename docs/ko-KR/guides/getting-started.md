---
title: 시작하기
summary: KohakuTerrarium을 설치하고, kt-biome 쇼케이스 팩을 설치한 뒤, 몇 분 만에 동작하는 에이전트를 실행합니다.
tags:
  - guides
  - install
  - getting-started
---

# 시작하기

KohakuTerrarium을 한 번도 실행해 본 적 없고, 몇 분 안에 자기 컴퓨터에서 동작하는 에이전트를 띄워 보고 싶은 독자를 위한 문서입니다.

KohakuTerrarium은 코어 프레임워크와 함께, 재사용 가능한 크리처/플러그인 팩을 설치하는 경로를 제공합니다. 공식 팩인 `kt-biome`은 바로 쓸 수 있는 SWE 에이전트, 리뷰어, 리서처, 그리고 몇 가지 테라리움을 제공합니다. 직접 무언가를 작성하지 않고도 시험해 볼 수 있습니다.

개념 입문: [크리처란 무엇인가](../concepts/foundations/what-is-an-agent.md), [왜 이 프레임워크인가](../concepts/foundations/why-kohakuterrarium.md).

## 1. 설치

### PyPI에서 (권장)

```bash
pip install kohakuterrarium
# 또는, 선택적 브라우저/데모/대용량 임베딩 의존성과 함께
pip install "kohakuterrarium[full]"
```

이렇게 하면 `kt` 명령을 사용할 수 있습니다. 확인:

```bash
kt --version
```

### 소스에서 (개발용)

```bash
git clone https://github.com/Kohaku-Lab/KohakuTerrarium.git
cd KohakuTerrarium
uv pip install -e ".[dev]"
```

`kt web`이나 `kt app`으로 프론트엔드를 서빙하려면, 한 번 빌드해 두세요:

```bash
npm install --prefix src/kohakuterrarium-frontend
npm run build --prefix src/kohakuterrarium-frontend
```

빌드 단계를 거치지 않으면 `kt web`은 안내 메시지를 출력하고, `kt app`은 열리지 않습니다.

## 2. 기본 크리처 팩 설치

`kt-biome`에는 즉시 사용 가능한 크리처(`swe`, `reviewer`, `researcher`, `ops`, `creative`, `general`, `root`)와 몇 가지 테라리움이 들어 있습니다.

```bash
kt install https://github.com/Kohaku-Lab/kt-biome.git
kt list
```

설치된 패키지는 `~/.kohakuterrarium/packages/<name>/`에 위치하며, `@<package>/path` 문법으로 참조합니다.

## 3. 모델 프로바이더 인증

하나를 고르세요:

**Codex (ChatGPT 구독, API 키 불필요)**
```bash
kt login codex
kt model default gpt-5.4
```

브라우저 창이 열립니다. 디바이스 코드 플로를 완료하면, 토큰이 `~/.kohakuterrarium/codex-auth.json`에 저장됩니다.

**OpenAI 호환 프로바이더 (API 키)**
```bash
kt config key set openai          # 키 입력을 요청함
kt config llm add                 # 대화형 프리셋 빌더
kt model default <preset-name>
```

**기타 프로바이더**: `anthropic`, `openrouter`, `gemini` 등이 내장 백엔드로 제공됩니다. 자세한 내용은 `kt config provider list`와 [설정](configuration.md)을 참고하세요.

## 4. 크리처 실행

```bash
kt run @kt-biome/creatures/swe --mode cli
```

SWE 에이전트와 함께 대화형 프롬프트로 진입합니다. 요청을 입력하면, 현재 작업 디렉터리에서 셸·파일·편집 도구를 사용합니다. Ctrl+C는 실행 중인 턴을 중단합니다. 유휴 상태일 때 Ctrl+C를 두 번 누르면(또는 Ctrl+D / `/exit`) 깔끔하게 종료하면서 재개 힌트를 출력합니다.

모드:

- `cli` — Rich 인라인 (TTY에서 기본값)
- `tui` — 전체 화면 Textual 앱
- `plain` — 순수 stdout/stdin, 파이핑이나 CI용

한 번의 실행에 대해서만 모델을 재정의:

```bash
kt run @kt-biome/creatures/swe --llm claude-opus-4.7
```

## 5. 재개

세션은 `~/.kohakuterrarium/sessions/*.kohakutr`에 자동 저장됩니다(`--no-session`을 전달하지 않는 한). 지난 세션을 다시 시작:

```bash
kt resume --last                # 가장 최근
kt resume                       # 대화형 선택기
kt resume swe_20240101_1234     # 이름 접두사로
```

에이전트는 저장된 설정으로부터 재구성되고, 대화를 다시 재생하며, 재개 가능한 트리거를 다시 등록하고, 스크래치패드와 채널 기록을 복원합니다. 전체 영속성 모델은 [세션](sessions.md)을 참고하세요.

## 6. 세션 기록 검색 (힌트)

세션이 운영 데이터로 저장되기 때문에, 작은 로컬 지식 베이스처럼 검색할 수 있습니다:

```bash
kt embedding ~/.kohakuterrarium/sessions/<name>.kohakutr
kt search <name> "auth bug"
```

전체 안내: [메모리](memory.md).

## 7. 웹 UI 또는 데스크톱 앱 열기

```bash
kt web           # http://127.0.0.1:8001 의 로컬 웹 서버
kt app           # 네이티브 데스크톱 창 (pywebview 필요)
```

터미널보다 오래 살아남는 데몬이 필요하다면:

```bash
kt serve start
kt serve status
kt serve logs --follow
kt serve stop
```

각 표면이 언제 적절한지는 [서빙](serving.md)을 참고하세요.

## 문제 해결

- **`kt login codex`가 브라우저를 열지 않음.** CLI가 출력한 URL을 복사해 브라우저에 직접 붙여 넣으세요. 콜백 포트가 사용 중이면, 다시 실행하기 전에 해당 포트를 비우세요.
- **`kt web`이 아무것도 서빙하지 않음 / `/`에서 404.** 프론트엔드가 빌드되지 않았습니다. `npm install --prefix src/kohakuterrarium-frontend && npm run build --prefix src/kohakuterrarium-frontend`를 실행하세요. PyPI 설치본에는 이미 빌드된 에셋이 포함되어 있습니다.
- **`~/.kohakuterrarium/`에 쓰는 중 `Permission denied`.** 프레임워크는 첫 실행 시 해당 디렉터리를 만듭니다. 이미 존재하지만 다른 사용자 소유라면(`sudo pip install` 이후 흔함), 소유권을 고치세요: `chown -R $USER ~/.kohakuterrarium`.
- **`kt run`이 "no model set"이라고 함.** 3단계를 건너뛰었습니다. `kt model default <name>`을 실행하거나 `--llm <name>`을 전달하세요.
- **`ModuleNotFoundError: pywebview`.** `pywebview`는 코어 PyPI 의존성의 일부입니다. 누락되었다면 `kohakuterrarium`을 재설치/업그레이드하거나, `kt web`을 사용하세요.

## 함께 보기

- [크리처](creatures.md) — 즉시 사용 가능한 에이전트를 상속하거나 커스터마이즈하는 방법.
- [세션](sessions.md) — 재개 의미론과 컴팩션.
- [서빙](serving.md) — `kt web`, `kt app`, `kt serve` 중 무엇을 쓸지 결정.
- [레퍼런스 / CLI](../reference/cli.md) — 모든 명령과 플래그.
