---
title: 배포 — systemd
summary: 번들된 `kt service install` 명령을 통해 KohakuTerrarium을 systemd 서비스로 설치합니다.
tags:
  - guides
  - deployment
  - systemd
  - linux
---

# 배포 — systemd

Docker가 과한 Linux 호스트를 위해, KohakuTerrarium은
바로 설치 가능한 systemd 유닛을 제공합니다. `kt service` 하위 명령은
패키징된 템플릿으로부터 유닛 파일을 렌더링하고,
`/etc/systemd/system/`에 설치하며, 선택적으로 활성화하고,
systemd를 리로드합니다.

## 사전 요구 사항

- Linux (systemd ≥ 240을 사용하는 모든 배포판 — Ubuntu 20.04+, Debian 11+,
  Fedora 36+, RHEL 9+ 모두 동작).
- `kohakuterrarium` 패키지와 `kt` / `kt-aio` 콘솔 스크립트가 `PATH`에
  있는 Python ≥ 3.10 설치본. 휠을 시스템 전역에 설치하거나 `PATH`상의 venv에
  설치하세요:

  ```bash
  sudo pip install --break-system-packages kohakuterrarium==1.5.0
  # 또는
  python3 -m venv /opt/kohakuterrarium
  /opt/kohakuterrarium/bin/pip install kohakuterrarium==1.5.0
  sudo ln -s /opt/kohakuterrarium/bin/kt /usr/local/bin/kt
  sudo ln -s /opt/kohakuterrarium/bin/kt-aio /usr/local/bin/kt-aio
  ```

- 설치 / 제거 경로를 위한 root 권한 (이들은 `/etc/systemd/system/`과
  `/etc/kohakuterrarium/`에 씁니다).

## 세 가지 형태, Docker 가이드와 동일한 구조

동일한 세 가지 배포(deployment) 형태가 적용됩니다: AIO, 호스트 + 워커,
또는 분산. 하나를 고르세요.

### 형태 1 — AIO

`kt-aio`를 실행하는 단일 서비스 — AIO Docker 이미지와 동등합니다:

```bash
sudo kt service install --all \
  --home-dir /var/lib/kohakuterrarium \
  --host-token "$(openssl rand -hex 24)"
sudo systemctl enable --now kohakuterrarium-all.service
sudo systemctl status kohakuterrarium-all.service
```

설치 프로그램은 다음을 작성합니다:

- `/etc/systemd/system/kohakuterrarium-all.service` — 유닛
- `/etc/kohakuterrarium/all.env` — `KT_HOST_TOKEN` + `KT_CONFIG_DIR`

둘 다 root 소유에 모드 `0600`입니다 — 토큰은 프로세스 인자에 절대
나타나지 않으며, 보호된 `EnvironmentFile`에만 존재합니다.

확인을 위해 헬스 엔드포인트를 curl 하세요:

```bash
curl http://localhost:8001/healthz
```

### 형태 2 — 동일한 머신상의 호스트 + N개 워커

호스트 유닛을 한 번 설치한 다음, 워커마다 클라이언트 인스턴스를 하나씩
설치합니다. 클라이언트 유닛은 인스턴스 템플릿(`@.service`)입니다 — 하나의
템플릿, 여러 인스턴스.

```bash
# 1. 호스트 유닛 설치.
sudo kt service install --host \
  --home-dir /var/lib/kohakuterrarium/host \
  --host-token "$(openssl rand -hex 24)"
sudo systemctl enable --now kohakuterrarium-host.service

# 2. 설치 프로그램이 사용한 토큰 확인 (역시 /etc/kohakuterrarium/host.env 에 있음).
HOST_TOKEN=$(sudo grep KT_HOST_TOKEN /etc/kohakuterrarium/host.env | cut -d= -f2-)

# 3. 두 개의 워커 인스턴스 설치.
sudo kt service install --client \
  --home-dir-base /var/lib/kohakuterrarium/workers \
  --host-url ws://127.0.0.1:8100 \
  --host-token "$HOST_TOKEN" \
  --name worker-a
sudo systemctl enable --now kohakuterrarium-client@worker-a.service

sudo kt service install --client \
  --home-dir-base /var/lib/kohakuterrarium/workers \
  --host-url ws://127.0.0.1:8100 \
  --host-token "$HOST_TOKEN" \
  --name worker-b
sudo systemctl enable --now kohakuterrarium-client@worker-b.service
```

설치 프로그램은 다음을 작성합니다:

- `/etc/systemd/system/kohakuterrarium-host.service`
- `/etc/systemd/system/kohakuterrarium-client@.service` (템플릿)
- `/etc/kohakuterrarium/host.env`
- `/etc/kohakuterrarium/client.env` — 공유 (URL + 토큰)
- `/etc/kohakuterrarium/client.worker-a.env` — 인스턴스별
- `/etc/kohakuterrarium/client.worker-b.env` — 인스턴스별

공유 `client.env`는 `KT_HOST_URL` + `KT_HOST_TOKEN`을 담고,
인스턴스별 파일은 `KT_CLIENT_NAME`과 워커별 재정의 항목을 담습니다.

### 형태 3 — 분산 (엣지 VPS의 호스트, 다른 곳의 워커)

형태 2와 동일한 명령을 서로 다른 머신에서 실행합니다. 호스트 VPS에는
`--host` 유닛만 설치합니다. 각 워커 머신에는 `--host-url wss://your-host/lab`과
공유 토큰을 사용하는 `--client` 인스턴스만 설치합니다.

호스트의 `8001` 포트(그리고 Lab WS를 직접 노출한다면 `8100`도)를
nginx로 앞단 처리하세요 —
[리버스 프록시 가이드](deployment-reverse-proxy.md)를 참고하세요.

## 하드닝 — 템플릿이 이미 하는 것

제공되는 유닛 템플릿은 systemd 모범 사례 하드닝을
기본적으로 적용합니다:

```ini
[Service]
Type=simple
DynamicUser=yes
StateDirectory=kohakuterrarium-host
ProtectSystem=strict
ProtectHome=read-only
PrivateTmp=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictRealtime=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
NoNewPrivileges=yes
SystemCallArchitectures=native
```

`DynamicUser=yes`는 시작 시 임시 UID를 할당하고, `StateDirectory`는
사용자의 쓰기 가능한 홈(`/var/lib/kohakuterrarium-host`)이 됩니다.
`ProtectSystem=strict`와 결합하면, 서비스는 자신의 상태 디렉터리를 제외하면
파일시스템 쓰기 접근이 없습니다 — 침해되더라도
시스템의 나머지를 변조할 수 없습니다.

벗어나야 할 경우(예: 공유 데이터셋 디렉터리를 위한 `ReadWritePaths=`
추가)에는 `sudo systemctl edit kohakuterrarium-host.service`를
사용하세요 — 설치 프로그램이 작성한 파일을 직접 수정하지 마세요.
다음 번 `kt service install --host`가 변경 사항을 덮어쓰기 때문입니다.

## 렌더링된 유닛 커스터마이징

설치 프로그램은 드라이런 렌더링을 위한 `--no-install`을 받습니다:

```bash
kt service install --host --no-install \
  --home-dir /var/lib/kohakuterrarium \
  --host-token TOKEN \
  --output ./kohakuterrarium-host.service
cat ./kohakuterrarium-host.service
```

이를 사용해 설치 프로그램이 작성할 내용을 검토하고, 파일을 자신의
구성 관리 리포지토리에 복사하여, 각 머신에서 설치 프로그램을 실행하는 대신
Ansible / Chef / Salt를 통해 적용하세요.

## 상태 + 로그

```bash
sudo systemctl status kohakuterrarium-host.service
sudo journalctl -u kohakuterrarium-host.service -f --output cat
```

`--output cat` 플래그는 systemd의 줄별 메타데이터를 제거하여
KohakuTerrarium 로그가 있는 그대로 렌더링되도록 합니다.
[토큰 마스킹 필터](../reference/cli.md)는 모든 `?token=...` 쿼리 문자열과
JSON `"token"` 키를 저널에 도달하기 전에 가립니다 — 따라서
`journalctl`은 문제 해결 중에 공유해도 안전합니다.

## 제거

```bash
# 중지 및 비활성화한 뒤 제거.
sudo systemctl disable --now kohakuterrarium-client@worker-b.service
sudo systemctl disable --now kohakuterrarium-client@worker-a.service
sudo systemctl disable --now kohakuterrarium-host.service
sudo kt service uninstall --client --name worker-b
sudo kt service uninstall --client --name worker-a
sudo kt service uninstall --host
```

클라이언트 인스턴스 제거는 이름을 인식합니다: *마지막* 인스턴스를
제거하면 `@.service` 템플릿도 제거되고, 중간 인스턴스를 제거하면
다른 워커가 계속 실행될 수 있도록 템플릿을 그대로 둡니다.

## 문제 해결

- **유닛이 "executable not found"로 시작에 실패** → `kt` /
  `kt-aio`가 root의 `PATH`에 없습니다. 시스템 전역에 설치하거나,
  위에서 보인 대로 `/usr/local/bin/`에 심링크하세요. 설치 프로그램은
  설치 시점에 `kt` / `kt-aio`의 절대 경로를 해석하므로,
  설치 프로그램 사용자의 `PATH`상에 있는 venv도 동작합니다.
- **`/healthz`는 200이지만 `/readyz`가 30초 넘게 503** → Lab 트랜스포트가
  바인딩되지 않았습니다. `journalctl -u kohakuterrarium-host -e`에서
  `address already in use`를 확인하세요 — 포트 `8100`이 사용 중일 수 있습니다.
- **워커 인스턴스가 연결되지 않음** → 인스턴스별 env
  파일을 확인하세요: `sudo cat /etc/kohakuterrarium/client.<name>.env`.
  토큰과 URL이 호스트의 것과 일치해야 합니다.

## API 잠그기 — systemd 자격 증명을 통한 `[auth]`

`packaging/systemd/` 아래에 제공되는 인증 시크릿 드롭인을 설치하면
모든 호스트 유닛이 잠긴 호스트가 됩니다:

```bash
sudo mkdir -p /etc/systemd/system/kohakuterrarium-host.service.d
sudo cp packaging/systemd/auth-secrets.example.conf \
    /etc/systemd/system/kohakuterrarium-host.service.d/auth.conf

# 자격 증명 파일 프로비저닝 (root 소유, 모드 0400).
sudo mkdir -p /etc/kohakuterrarium/credentials
python -c "import secrets;print(secrets.token_hex(32))" | \
    sudo install -m 0400 /dev/stdin /etc/kohakuterrarium/credentials/host_token
python -c "import secrets;print(secrets.token_hex(32))" | \
    sudo install -m 0400 /dev/stdin /etc/kohakuterrarium/credentials/admin_token

sudo systemctl daemon-reload
sudo systemctl restart kohakuterrarium-host

# 첫 관리자 생성 (대화형 비밀번호 입력).
sudo -u kohakuterrarium-host kt admin users add operator --role admin
```

이 드롭인은 systemd의 ``LoadCredential=`` 지시문을 사용합니다 — 시크릿은
유닛의 런타임 자격 증명 디렉터리(``%d/...``)로 읽혀 들어가며
``KT_AUTH_*_FILE`` 환경 변수를 통해 노출됩니다. 이 값들은
``/proc/<pid>/environ``에 절대 나타나지 않습니다.

전체 네 계층 모델 + 모든 ``kt admin`` 동사는
[인증](authentication.md)을 참고하세요.

## 함께 보기

- [인증](authentication.md) — 네 계층 인증 모델
  + ``kt admin`` 운영자 표면.
- [배포 — Docker](deployment-docker.md) — 이 세 가지 형태의
  컨테이너화 버전.
- [배포 — 리버스 프록시](deployment-reverse-proxy.md) — `8001` / `8100`
  앞단의 TLS 종료.
- [Laboratory](laboratory.md) — 유닛이 실행된 후 lab-host / lab-client 역할이
  하는 일.
