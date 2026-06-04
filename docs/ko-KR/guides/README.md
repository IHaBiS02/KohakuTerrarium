---
title: 가이드
summary: 크리처를 작성하고, 조합하고, 에이전트를 배포하기 위한 작업 중심 안내.
tags:
  - guides
  - overview
---

# 가이드

KohakuTerrarium을 운영하고, 이를 기반으로 무언가를 만들고, 확장하는 사람들을 위한 작업 중심 문서입니다.

멘탈 모델을 원한다면 [개념](../concepts/README.md)으로 가세요.
정확한 필드, 플래그, 시그니처를 원한다면 [레퍼런스](../reference/README.md)로 가세요.
안내를 따라가는 첫 둘러보기를 원한다면 [튜토리얼](../tutorials/README.md)로 가세요.

## 여기서 시작

- [시작하기](getting-started.md) — 설치, 인증, 첫 크리처(creature) 실행, 재개, 그리고 웹 UI 열기.
- [크리처](creatures.md) — 구조, 상속, 프롬프트 파일, 도구/서브에이전트 와이어링, 패키징.
- [테라리움](terrariums.md) — 단일 및 멀티 크리처 그래프를 위한 런타임 엔진.
- [Studio](studio.md) — 카탈로그, 아이덴티티, 세션, 영속성, attach, 에디터를 위한 관리 계층.
- [세션](sessions.md) — `.kohakutr` 파일, 재개, 컴팩션.

## 빌드 및 설정

- [설정](configuration.md) — 작업 중심의 "X는 어떻게 설정하나요" 레시피.
- [크리처](creatures.md) — 독립 실행형 에이전트 작성하기.
- [플러그인](plugins.md) — 프롬프트 및 수명 주기 플러그인.
- [서브에이전트](sub-agents.md) — 내장 및 인라인 전문 에이전트, 런타임 예산 플러그인, 자동 컴팩션.
- [커스텀 모듈](custom-modules.md) — 도구, 입력, 출력, 트리거, 서브에이전트 작성하기.
- [MCP](mcp.md) — 에이전트별 또는 전역으로 MCP 서버 등록하기.
- [패키지](packages.md) — `kohaku.yaml` 매니페스트, 설치 모드, 배포.

## 멀티 에이전트 및 컴포지션

- [테라리움](terrariums.md) — 채널, 특권 노드, 핫플러그, 옵저버, 그리고 `Terrarium` 런타임 클래스.
- [Studio](studio.md) — `Studio` 클래스를 통해 실행 중인 세션과 저장된 상태 관리하기.
- [컴포지션](composition.md) — Python에서의 `>>`, `&`, `|`, `*` 파이프라인.
- [프로그래밍 방식 사용](programmatic-usage.md) — `Terrarium`, `Studio`, `Creature`, 그리고 더 저수준의 `Agent` 객체 임베딩하기.

## 영속화 및 검색

- [세션](sessions.md) — 영속성 모델과 재개.
- [메모리](memory.md) — 임베딩 프로바이더, FTS 및 벡터 검색, `search_memory` 도구.

## 어딘가에서 실행하기

- [서빙](serving.md) — `kt web`, `kt app`, `kt serve` 데몬.
- [Laboratory](laboratory.md) — 멀티 노드 배포: `kt serve --mode lab-host` + `kt lab-client`, 워커별 자격 증명, 멀티 노드 테라리움, 클러스터 재개.
- [배포 — Docker](deployment-docker.md) — 공식 GHCR 이미지를 사용하는 세 가지 compose 레시피(AIO, 호스트 + 워커, 분산).
- [배포 — systemd](deployment-systemd.md) — `kt service install`을 통해 강화된 systemd 서비스로 설치하기.
- [배포 — 리버스 프록시](deployment-reverse-proxy.md) — TLS 종료를 위한 nginx 및 Cloudflare Tunnel 패턴.
- [앱 업데이트](app-update.md) — 데스크톱 앱이 관리되는 venv를 통해 스스로 업데이트하는 방식(인스톨러 재다운로드 없음).
- [프론트엔드 레이아웃](frontend-layout.md) — 웹 대시보드 패널과 프리셋.

## 코드에서 배우기

- [예제](examples.md) — `examples/` 아래 각 폴더가 무엇을 보여 주는지.

## 함께 보기

- [개념](../concepts/README.md) — 왜 지금의 방식으로 동작하는가.
- [레퍼런스](../reference/README.md) — 빠짐없는 조회.
- [개발](../dev/README.md) — 프레임워크 자체에 기여하기.
