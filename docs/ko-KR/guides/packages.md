---
title: 패키지
summary: kt install을 통한 팩 설치, kohaku.yaml 매니페스트, @pkg/ 참조, 그리고 직접 만든 팩 배포.
tags:
  - guides
  - package
  - distribution
---

# 패키지

프로젝트 간에 크리처(creature), 테라리움, 도구, 플러그인을 공유하려는 독자를 위한 문서입니다.

KohakuTerrarium 패키지는 `kohaku.yaml` 매니페스트를 가진 디렉터리입니다. 크리처, 테라리움, 커스텀 도구, 플러그인, 트리거, I/O 모듈, 절차적 스킬, 컨트롤러 명령, 사용자 슬래시 명령, 프롬프트 조각, 프레임워크 힌트 오버라이드, LLM 프리셋을 담을 수 있습니다. `kt install`은 패키지를 `~/.kohakuterrarium/packages/<name>/` 아래에 두고, `@<name>/path` 문법으로 그 안의 모든 것을 참조합니다.

개념 입문: [경계](../concepts/boundaries.md) — 패키지는 프레임워크가 "재사용 가능한 조각 공유"를 저렴하게 만드는 방식입니다.

## 공식 팩: `kt-biome`

대부분의 사람이 가장 먼저 설치하는 패키지는 `kt-biome`입니다 — `swe`, `reviewer`, `researcher`, `ops`, `creative`, `general`, `root` 크리처와 `swe_team`, `deep_research` 같은 테라리움, 그리고 몇 가지 플러그인을 담은 쇼케이스 팩입니다.

```bash
kt install @kt-biome
kt run @kt-biome/creatures/swe
```

`@kt-biome` 단축 형태는 마켓플레이스를 통해 해석됩니다(아래 참고). 마켓플레이스를 우회하고 싶다면 `kt install https://github.com/Kohaku-Lab/kt-biome.git`도 여전히 동작합니다.

직접 팩을 만들 때 `kt-biome`을 레퍼런스로 삼아 살펴보세요.

## 매니페스트: `kohaku.yaml`

```yaml
name: my-pack
version: "0.1.0"
description: "My shared agent components"

creatures:
  - name: researcher           # creatures/researcher/ 폴더

terrariums:
  - name: research_team        # terrariums/research_team/ 폴더

tools:
  - name: my_tool
    module: my_pack.tools.my_tool
    class: MyTool

plugins:
  - name: my_guard
    module: my_pack.plugins.my_guard
    class: MyGuard

io:
  - name: discord_input
    module: my_pack.io.discord
    class: DiscordInput

triggers:
  - name: webhook
    module: my_pack.triggers.webhook
    class: WebhookTrigger

skills:
  - name: repo-surgery
    path: skills/repo-surgery
    description: Shared repo surgery workflow

commands:
  - name: handoff
    module: my_pack.commands.handoff
    class: HandoffCommand

user_commands:
  - name: deploy
    module: my_pack.user_commands.deploy
    class: DeployCommand

prompts:
  - name: git-safety
    path: prompts/git-safety.md

framework_hints:
  framework.execution_model.dynamic: |
    Use background work aggressively, but never duplicate it.

llm_presets:
  - name: my-custom-model

python_dependencies:
  - httpx>=0.27
  - pymupdf>=1.24
```

폴더 레이아웃:

```
my-pack/
  kohaku.yaml
  creatures/researcher/config.yaml
  terrariums/research_team/config.yaml
  prompts/git-safety.md
  skills/repo-surgery/SKILL.md
  my_pack/                     # 설치 가능한 python 패키지
    __init__.py
    tools/my_tool.py
    plugins/my_guard.py
    io/discord.py
    triggers/webhook.py
    commands/handoff.py
    user_commands/deploy.py
```

Python 모듈은 점으로 구분된 경로(`my_pack.tools.my_tool:MyTool`)로 해석됩니다. 설정은 `@my-pack/creatures/researcher`로 해석됩니다.

`python_dependencies`는 Python 의존성이 선언되어 있을 때 `kt install`이 설치합니다.

### 더 새로운 매니페스트 슬롯

`tools`, `plugins`, `llm_presets` 외에도, 패키지는 이제 다음을 기여할 수 있습니다:

- `io:` — 패키지에서 해석되는 입력/출력 모듈 클래스
- `triggers:` — 패키지에서 해석되는 트리거 클래스
- `skills:` — 크리처가 발견할 수 있는 절차적 스킬 번들(`SKILL.md`)
- `commands:` — 컨트롤러 `##name##` 명령
- `user_commands:` — 사람이 입력할 수 있는 슬래시 명령
- `prompts:` / `templates:` — 프롬프트를 위한 재사용 가능한 Jinja include 조각
- `framework_hints:` — 내장 프레임워크 힌트 문구에 대한 패키지 수준 오버라이드

충돌 정책은 의도적으로 혼합되어 있습니다:

- 도구/플러그인/io/트리거/사용자 명령/컨트롤러 명령은 공유 이름 네임스페이스를 사용하며, 충돌은 오류나 명시적 오버라이드로 취급됩니다.
- 절차적 스킬은 예외입니다: last-wins 방식이며, 더 좁은 범위(프로젝트/사용자/크리처)가 패키지에서 제공된 사본을 오버라이드합니다.

## 설치 모드

### 마켓플레이스 스펙(`@name`)

```bash
kt install @kt-biome              # 가장 최신의 yank되지 않은 버전
kt install @kt-biome@v1.2.0       # 명시적 버전 고정
kt install @myfork/kt-biome       # 특정 소스로 제한된 이름
```

`@` 접두사 형태는 마켓플레이스([아래 참고](#마켓플레이스와-name-해석))를 통해 git URL로 해석된 다음, `kt install <git-url>`과 같은 방식으로 `~/.kohakuterrarium/packages/<name>/`로 클론됩니다. **`@` 스펙에서는 editable 모드를 지원하지 않습니다** — 먼저 클론한 다음 `-e`로 설치하세요.

### Git URL(클론)

```bash
kt install https://github.com/you/my-pack.git
```

`~/.kohakuterrarium/packages/my-pack/`로 클론합니다. `kt update my-pack`으로 업데이트하세요.

### 로컬 경로(복사)

```bash
kt install ./my-pack
```

폴더를 복사해 넣습니다. `kt install`을 다시 실행하거나 사본을 직접 편집하여 업데이트하세요.

### 로컬 경로(editable)

```bash
kt install ./my-pack -e
```

소스 디렉터리를 가리키는 `~/.kohakuterrarium/packages/my-pack.link`를 작성합니다. 소스에서의 편집이 즉시 반영됩니다 — 재설치가 필요 없습니다. 개발 중 반복 작업에 좋습니다.

### 제거

```bash
kt uninstall my-pack
```

## `@pkg/path` 해석

`@my-pack/creatures/researcher` →

- `my-pack.link`가 존재하면: 그 포인터를 따릅니다.
- 그렇지 않으면: `~/.kohakuterrarium/packages/my-pack/creatures/researcher/`.

`kt run`, `kt terrarium run`, `kt edit`, `kt update`, `base_config:` 상속, 그리고 `Terrarium.with_creature(...)`, `engine.add_creature(...)`, `Studio.sessions.start_creature(...)` 같은 프로그래밍 방식 로더와 더 저수준의 `Agent.from_path(...)`에서 사용됩니다.

## 마켓플레이스와 `@name` 해석

[TerrariumMarket](https://github.com/Kohaku-Lab/TerrariumMarket)는 KohakuTerrarium 패키지를 위한 공개 마켓플레이스입니다. 하나의 YAML 파일(`registry.yaml`)과 패키지별 항목 디렉터리를 담은 공개 GitHub 리포입니다. `kt install @<name>`은 그 파일을 읽어 이름을 git URL로 해석한 다음, 평소처럼 설치합니다.

프레임워크는 인덱스를 가져와 `~/.kohakuterrarium/marketplace/cache.json`에 1시간 TTL로 캐시합니다(상위 소스에 대해 ETag로 재검증). 콜드 캐시 + 오프라인 = 명확한 오류. 웜 캐시 + 오프라인 = 경고 로그와 함께 캐시된 데이터로 조용히 폴백.

### CLI 동사

```bash
kt marketplace            # `list`의 별칭: 설정된 소스 표시
kt marketplace list
kt marketplace refresh    # 강제로 캐시 무효화 + 재페치
kt marketplace search [query] [--tag <t>] [--author <a>] [--json]
kt marketplace info @<name>

kt marketplace add <url> [--alias <name>]   # 커스텀 소스 추가
kt marketplace remove <url-or-alias>
kt marketplace reset                         # 기본 소스만 있는 목록으로 복원
```

### 스펙 문법

| 형태 | 해석 결과 |
|---|---|
| `@kt-biome` | 해당 이름을 나열하는 첫 번째 소스에서 가져온, 가장 최신의 yank되지 않은 `kt-biome` 버전 |
| `@kt-biome@v1.2.0` | 정확한 버전 고정(재현성을 위해 yank된 버전도 허용) |
| `@myfork/kt-biome` | `myfork`로 별칭이 붙은 소스로 제한된 `kt-biome` |

### 소스 설정

기본 소스 목록은 TerrariumMarket뿐입니다. 포크나 자체 서버를 추가하세요:

```bash
kt marketplace add https://raw.githubusercontent.com/<owner>/<repo>/main/registry.yaml --alias myfork
```

소스는 조회 순서대로 병합되며, 이름이 처음 등장한 것이 우선합니다(섀도잉은 로그에 남습니다). 설정은 `~/.kohakuterrarium/marketplace-sources.json` 아래에 영속됩니다.

환경 변수 오버라이드(일회성, 설정 파일에 쓰지 않음):

```bash
KT_MARKETPLACE_SOURCES=https://a.test/r.yaml,https://b.test/r.yaml kt marketplace search
KT_MARKETPLACE_CACHE_TTL=0 kt marketplace search   # 이번 호출에 한해 캐시 우회
```

### 앱에서 둘러보기

데스크톱 / 웹 앱의 **Settings → Extensions** 탭은 이제 두 개의 창으로 된 "Catalog" 뷰입니다: **Browse**(Install 버튼이 있는 마켓플레이스 패키지)와 **Installed**(Uninstall 버튼과 "Update available" 배지가 있는 로컬 세트). 동일한 `@<name>` 설치 플로가 백그라운드에서 실행되므로, CLI의 `kt install @kt-biome`와 앱에서 Install 클릭은 같은 코드 경로에 도달합니다.

## 발견 명령

```bash
kt list                         # 설치된 패키지 + 로컬 에이전트
kt info path/or/@pkg/creature   # 하나의 설정 세부 정보
kt extension list               # 모든 패키지의 모든 도구/플러그인/프리셋
kt extension info my-pack       # 패키지 메타데이터 + 제공 내용
kt marketplace                  # 설정된 마켓플레이스 소스
kt marketplace search           # 마켓플레이스 둘러보기(모든 패키지)
kt marketplace search biome     # 부분 문자열 + 태그 필터
kt marketplace info @kt-biome   # 마켓플레이스 항목 상세 보기
```

`kt extension list`는 로컬에 설치된 것을 보는 가장 쉬운 방법이고, `kt marketplace search`는 설치 가능한 것을 보는 동등한 명령입니다.

## 설치된 설정 편집

```bash
kt edit @my-pack/creatures/researcher
```

`$EDITOR`에서 `config.yaml`을 엽니다(`$VISUAL`, 그다음 `nano`로 폴백). editable 설치의 경우 소스를 편집하고, 일반 설치의 경우 `~/.kohakuterrarium/packages/` 아래의 사본을 편집합니다.

## 배포

1. 리포를 git에 푸시하세요(GitHub, GitLab, 자체 호스팅 — `git clone`이 처리하는 무엇이든).
2. 버전 태그를 달기: `git tag v0.1.0 && git push --tags`.
3. 각 릴리스마다 `kohaku.yaml`의 `version:`을 올리세요.
4. **선택이지만 권장**: TerrariumMarket에 패키지를 등록하면 사용자가 `kt install @your-package`로 설치할 수 있습니다. [Kohaku-Lab/TerrariumMarket](https://github.com/Kohaku-Lab/TerrariumMarket)에 `entries/<your-package>/entry.yaml` + `entries/<your-package>/README.md`를 추가하는 PR을 여세요. CI가 스키마 + 태그 존재 여부를 검증하고, 메인테이너가 머지합니다. 단계별 안내는 [기여 가이드](https://github.com/Kohaku-Lab/TerrariumMarket/blob/main/CONTRIBUTING.md)를 참고하세요.
5. 그 외에는 그냥 URL을 공유하세요: `kt install https://your/repo.git`.

TerrariumMarket에 등록하는 것은 **필수가 아닙니다** — 패키지는 여전히 `kohaku.yaml`을 가진 git 리포일 뿐이고, 직접 URL 설치 경로는 그대로입니다. 마켓플레이스는 그 위에 얹힌 발견 계층이지, 대체물이 아닙니다.

### 버저닝

`version:`을 git 태그와 동기화하세요. `kt update`는 내부적으로 `git pull`을 수행합니다. 태그에 고정된 사용자는 수동으로 체크아웃할 수 있습니다:

```bash
cd ~/.kohakuterrarium/packages/my-pack
git checkout v0.1.0
```

## 런타임에서의 확장 발견

프레임워크가 크리처를 로드할 때, 로더는 도구/플러그인 이름을 먼저 크리처의 로컬 설정에서, 그다음 설치된 패키지의 매니페스트에서 찾습니다. 패키지에 선언된 도구는 설정의 `type: package`를 통해 노출됩니다:

```yaml
tools:
  - name: my_tool
    type: package          # kohaku.yaml의 `tools:` 목록을 통해 해석됨
```

이제 같은 패턴이 패키지에 선언된 I/O와 트리거에도 적용됩니다:

```yaml
input:
  type: package
  name: discord_input

triggers:
  - type: package
    name: webhook
```

프롬프트 조각은 Jinja include로 해석됩니다:

```md
{% include "git-safety" %}
```

그리고 컨트롤러/사용자 명령은 크리처 폴더가 아니라 패키지 매니페스트에서 발견됩니다.

이를 통해 한 패키지 안의 크리처가, 둘 다 설치되어 있다면, 다른 패키지에 선언된 확장을 참조할 수 있습니다.

## 문제 해결

- **`@my-pack/...`이 해석되지 않음.** `kt list`로 패키지가 설치되어 있는지 확인하세요. editable 설치의 경우, `.link` 파일이 존재하는 디렉터리를 가리키는지 확인하세요.
- **`kt update my-pack`이 "skipped"라고 함.** editable 패키지와 git이 아닌 패키지는 `kt update`로 업데이트할 수 없습니다. 소스를 편집하거나(editable) 재설치하세요(복사).
- **`python_dependencies`가 설치되지 않음.** `kt install`이 현재 환경에서 패키지를 설치할 권한이 있었는지 확인하세요(virtualenv 또는 `pip install --user`를 사용).
- **패키지 도구가 내장 도구를 가림.** 내장 도구가 먼저 해석됩니다. 자신의 것이 우선하기를 원하면 패키지 도구의 이름을 바꾸세요.

## 함께 보기

- [크리처](creatures.md) — 크리처 패키징.
- [커스텀 모듈](custom-modules.md) — 배포할 도구/플러그인 작성.
- [레퍼런스 / CLI](../reference/cli.md) — `kt install`, `kt list`, `kt extension`.
- [`kt-biome`](https://github.com/Kohaku-Lab/kt-biome) — 레퍼런스 패키지.
