---
title: 앱 업데이트
summary: KohakuTerrarium 데스크톱 앱이 스스로를 업데이트하는 방식 — 릴리스 번들 다운로드, 버전별 병렬 설치, 원자적 포인터 교체, 커스텀 미러, 채널.
tags:
  - guides
  - update
  - briefcase
  - desktop
---

# 앱 업데이트

KohakuTerrarium 데스크톱 앱은 사용자의 플랫폼 + Python ABI에 맞는
**미리 빌드된 릴리스 tarball을 다운로드**하고, 현재 설치본과
나란히 추출한 뒤, 스모크 테스트를 거치고, 작은 포인터 파일을
원자적으로 교체하여 다음에 어떤 버전이 실행될지를 전환함으로써
스스로를 업데이트합니다. 이 모델은 Squirrel / Velopack / Sparkle
같은 네이티브 앱 업데이터에서 빌려온 것으로, 작고 트랜잭션적이며
업데이트당 HTTPS GET 한 번 + 추출 한 번으로 끝납니다.

결정적으로, 업데이트를 위해 사용자의 머신에서 `pip`, `venv`,
`git`, `ensurepip`을 실행하지 **않습니다**. 그것들은 빌드 머신에만
존재하며, 사용자는 그 결과물을 받을 뿐입니다.

## 멘탈 모델

```
┌──────────────────────────────────────────────────────────────┐
│  Briefcase 데스크톱 번들                                     │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  런처 (~50KB Python, urllib + hashlib + tarfile)        │  │
│  │  - runtime/active 를 읽음                               │  │
│  │  - 릴리스 tarball을 다운로드 + 추출                     │  │
│  │  - versions/<active>/scripts/kt 로 exec                 │  │
│  └────────────────────────────────────────────────────────┘  │
│  + bundled-release/kohakuterrarium-<v>-<plat>-py<X.Y>.tar.zst│  ← 오프라인 첫 실행
└──────────────────────────────────────────────────────────────┘

사용자 홈 (~/.kohakuterrarium/):
├── app-settings.json
└── runtime/
    ├── active                      ← 포인터 JSON
    ├── versions/
    │   ├── 1.5.0/                  ← 추출된 릴리스 트리
    │   │   ├── site-packages/
    │   │   ├── scripts/kt
    │   │   └── manifest.json
    │   ├── 1.5.1/
    │   └── 1.5.2-nightly-2026-05-19/
    └── manifest-cache/
        ├── stable.json
        ├── beta.json
        └── nightly.json
```

각 버전은 자체 디렉터리에 존재합니다. 버전을 전환한다는 것은
50바이트짜리 `active` 포인터를 다시 쓰는 것을 의미합니다(POSIX와
Windows 모두에서 원자적). 현재 실행 중인 프로세스는 영향을 받지
않으며, 새 버전은 다음 실행 시 적용됩니다.

## 첫 실행

번들이 `bundled-release/<tarball>`과 함께 배포되었다면, 첫 실행은
그 오프라인 tarball을 `versions/<v>/`로 추출하고 `active`를 그것을
가리키도록 설정합니다. 그 후 네트워크가 가능할 때 GUI나 CLI에서
더 새로운 버전으로 업데이트할 수 있습니다.

번들된 tarball이 없는 경우(개발자 설치 / 최소 번들), 첫 실행은
설정된 채널 매니페스트를 네트워크로 해석하고, 일치하는 아티팩트를
다운로드 + 검증 + 추출한 뒤 포인터를 씁니다. 네트워크 또한
사용할 수 없다면, 런처는 조용히 먹통이 되는 대신 "첫 실행에
네트워크 필요" 오류를 표면화합니다.

## 업데이트하기

| 표면 | 방법 |
|---|---|
| 데스크톱 앱의 Admin → Updates 탭 | 설정 + "Check now" + "Update" 버튼 |
| `kt self-update` | CLI 동등 기능 |
| `kt self-update --check-only` | 최신 버전 해석 + 출력. 더 새로우면 exit 0, 최신이면 1 |
| `kt self-update --dry-run` | 해석 + 설치될 내용 출력 |
| `kt self-update --rollback` | 포인터를 이전 설치 버전으로 되돌림 |

업데이트는 실행 중인 프로세스를 수정하지 않습니다. 업데이트가
성공한 뒤에는 앱을 종료하고 다시 실행하세요 — 새 포인터는 다음
실행 시 읽힙니다.

## 채널

| 채널 | 내용 | 선택하는 경우 |
|---|---|---|
| `stable` | 테스트된 릴리스 | 기본값, 권장 |
| `beta` | 사전 릴리스 후보 | 다음 메이저 버전 검증을 도울 때 |
| `nightly` | 매일 자동 빌드 | 최첨단 / 기여자 |

채널 선택기는 **Admin → Updates → Channel** 그리고
`kt self-update --channel <name>`에 있습니다(고정형 — 설정에 다시
기록됨).

## 버전 고정

특정 버전에 고정하면 고정을 해제할 때까지 채널 업데이트를
무시합니다. 다음과 같은 경우에 유용합니다:

- 새 릴리스가 의존하던 동작을 퇴행시켰고, 보고하고 수정을
  기다릴 시간을 벌고 싶을 때.
- 관리형 배포가 여러 노드에서 알려진 버전으로 표준화할 때.

`kt self-update --pin 1.5.0`으로 설정하고, `--pin ""`으로
해제합니다. GUI는 채널 매니페스트로 채워진 드롭다운을
노출합니다.

## 커스텀 피드 (미러 / 오프라인 서버)

기업 / 에어갭 환경 사용자는 릴리스 tarball을 자체 HTTPS 서버에
호스팅할 수 있습니다. 런처가 필요로 하는 것은:

- `<your-base-url>/<channel>.json`에 위치한 `<channel>.json`
  매니페스트(스키마는 아래에 문서화됨).
- 매니페스트 내부의 tarball URL이 아티팩트를 스테이징해 둔
  위치(미러, 인트라넷, S3 유사 스토어 등)를 가리킬 것.

**Admin → Updates → Release feed → Custom mirror**를 통해
커스텀 피드로 전환하고 base URL을 붙여 넣거나, CLI를 통해:

```
kt self-update --feed-url https://internal.mirror/kt --channel stable
```

런처는 작성된 그대로 `<base>/<channel>.json`을 가져온 뒤,
`(platform, py_abi)`가 일치하는 아티팩트를 다운로드 + 검증합니다.
커스텀 피드는 기본 GitHub Releases 피드와 정확히 동일한 채널 +
고정 의미론을 지원합니다.

### 채널 매니페스트 스키마

```json
{
  "schema": 1,
  "channel": "stable",
  "generated_at": "2026-05-19T00:00:00Z",
  "releases": [
    {
      "version": "1.5.1",
      "build_id": "20260519-153000-abc1234",
      "release_notes_url": "https://your.mirror/notes/1.5.1.md",
      "artifacts": [
        {
          "platform": "linux-x64",
          "py_abi": "cp313",
          "url": "https://your.mirror/dl/kohakuterrarium-1.5.1-linux-x64-py3.13.tar.zst",
          "sha256": "9f86d0...",
          "size_bytes": 178234567
        }
      ]
    }
  ]
}
```

플랫폼 태그: `linux-x64`, `linux-arm64`, `macos-x64`, `macos-arm64`,
`win-x64`. ABI 태그: `cp311`, `cp312`, `cp313`, `cp314`.

## 업데이트 모드

| 모드 | 실행 시 동작 |
|---|---|
| `manual` | 절대 확인하지 않음. UI에서 명시적으로 업데이트 |
| `notify-on-launch` | 매일 확인. 더 새 버전이 있으면 배너 표시 |
| `auto-on-launch` | 프레임워크를 exec하기 전에 확인 + 설치 |

**Admin → Updates → Update mode**를 통해 설정합니다.

## 롤백

병렬 설치는 이전 버전을 디스크에 유지합니다. 롤백은 포인터를
가장 최근의 비활성 버전으로 다시 씁니다. 재다운로드는
없습니다.

```
kt self-update --rollback
```

또는 Admin → Updates 탭에서 **Rollback to <prev>**를 클릭하세요.
GC는 활성 + 이전 + `update.keep-versions` 개의 최신 버전(기본값
3, 따라서 디스크에 최대 5개 버전)을 유지합니다.

## 설정 파일

`~/.kohakuterrarium/app-settings.json`:

```json
{
  "feed": {
    "kind": "github_releases",
    "repo": "Kohaku-Lab/KohakuTerrarium",
    "url": null
  },
  "channel": "stable",
  "pinned_version": null,
  "update": {
    "mode": "notify-on-launch",
    "check-cache-hours": 24,
    "keep-versions": 3
  },
  "runtime": {
    "active-version": "1.5.1",
    "active-build-id": "20260519-153000-abc1234",
    "last-check-at": "2026-05-19T12:34:56Z",
    "last-check-error": null
  }
}
```

직접 편집해도 괜찮습니다. 잘못된 필드는 런처를 멈추게 하는 대신
한 줄짜리 경고와 함께 기본값으로 폴백됩니다.

`--reset-settings`는 기본값으로 덮어쓰고, `--reset-runtime`은
`runtime/versions/`를 비우고 첫 설치를 다시 실행합니다.

## 런처가 의존하지 않는 것

- `pip` — 번들되지 않으며, 호출되지 않음
- `venv` / `ensurepip` — 사용되지 않음(briefcase 셸이 어차피
  Windows에서 이들을 제거하는데, 이것이 이전 설계가 동작하지
  않았던 이유)
- `git` — 호출되지 않음
- PyPI — 설정된 피드(github_releases 또는 커스텀)만 조회됨
- 모든 서드파티 HTTP 클라이언트 — `urllib`만 사용

유일한 선택적 서드파티 의존성은 `.tar.zst` 지원을 위한
`zstandard`입니다. `.tar.gz`가 폴백 경로이며, 미러가 `.tar.gz`
아티팩트를 서빙한다면 `zstandard` 없이도 모든 것이 동작합니다.

## 개발자 노트

git 체크아웃에서(자신의 Python에서 `pip install -e .`로)
프레임워크를 실행하는 경우, 런처는 무관합니다. `kt self-update`는
사용자가 런처 설치 외부에 있음을 감지하고, 개발 환경을 관리하려고
시도하는 대신 한 줄짜리 "use git pull" 힌트와 함께 거부합니다.

## 실패 복구

| 실패 | 발생하는 일 |
|---|---|
| Tarball sha256 불일치 | 부분 디렉터리 제거, "Download corrupted"와 함께 중단 |
| 새 버전에서 스모크 테스트 실패 | 부분 디렉터리 제거, 활성 버전은 그대로 |
| 추출 도중 디스크 가득 참 | 부분 디렉터리 제거 |
| 포인터 파일 손상 | 런처가 `versions/`를 스캔하여 가장 최신의 유효한 것을 복구 |
| 매니페스트 URL이 5xx 반환 | 캐시된 매니페스트가 신선하면(<24h) 사용, 아니면 오류 표면화 |
| `versions/`와 bundled-release 모두 없음 | "Network required" 오류, 조용한 먹통 없음 |

## 함께 보기

- [설정 레퍼런스](../reference/configuration.md) — 모든 설정 필드
- [CLI 레퍼런스](../reference/cli.md) — 전체 `kt self-update` 플래그
