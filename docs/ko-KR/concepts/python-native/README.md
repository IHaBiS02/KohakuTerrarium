---
title: Python-native
summary: first-class async Python 값으로서의 에이전트와, 그것들을 pipeline으로 엮는 algebra입니다.
tags:
  - concepts
  - python
  - overview
---

# Python-native

KohakuTerrarium 크리처의 모든 모듈은 Python class입니다. 에이전트는 async
Python object입니다. 테라리움은 Python runtime입니다. 플러그인은 Python
class입니다. 도구도 Python class입니다. compose algebra는 Python API입니다.

이것은 우연이 아닙니다. 프레임워크의 의도적인 속성입니다. 모든 것이 Python이기
때문에 에이전트와 그 구성 요소는 *다른* 구성 요소 안에서 값으로 사용될 수
있습니다. 플러그인은 에이전트를 embed할 수 있습니다. 트리거도, 도구도
에이전트를 embed할 수 있습니다. smart guard, adaptive watcher, seamless memory
같은 흥미로운 pattern들이 새 프레임워크가 아니라 몇십 줄의 composition으로
가능해지는 이유입니다.

이 섹션에는 두 문서가 있습니다:

- [Agent as a Python object](agent-as-python-object.md) — first-class value 이야기와
  "agents are Python"이 열어주는 것.
- [Composition algebra](composition-algebra.md) — 에이전트를 pipeline으로 엮는
  ergonomic API(`>>`, `&`, `|`, `*`, `.iterate`).

원칙을 이해하려면 첫 문서를 읽으세요. Python에서 agent pipeline을 작성할 계획이
있을 때만 두 번째를 읽으면 됩니다. creature config를 작성하는 중이라면 건너뛰어도 됩니다.
