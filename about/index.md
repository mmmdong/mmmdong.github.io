---
layout: page
title: About
permalink: /about/
excerpt: "Unity 3D/2D 게임 개발자 김동현 소개"
comments: false
---

안녕하십니까. 저는 '귀환병 전기', '픽셀 영웅 전설' 등 다수의 캐주얼 RPG를 런칭하고
라이브 서비스를 운영해 온 유니티 개발자입니다.
**UniRx(R3)** 와 **UniTask** 를 활용한 비동기 최적화 및 안정적인 아키텍처 설계에 강점이 있습니다.

**Web 기반의 네트워크 통신** 부터 **Spine Event** 를 활용한 정교한 액션 연출,
**멀티플랫폼(AOS · iOS · Steam) 대응** 까지 개발 전 과정을 직접 수행한 풀사이클 경험을 보유하고 있습니다.

현재는 **Claude Code** 를 주 개발 도구로 사용합니다. **Oh My Claude Code(OMC)** 와 **Unity MCP** 를 함께 써서
설계 · 구현 · 코드 리뷰 · 테스트 · 문서화를 AI 에이전트와 나눠 진행하고 있으며, 이 사이트도 이 방식으로 만들었습니다.

특히 **AI 를 활용한 게임 개발** 에 관심이 많습니다. 로직 퍼즐 [냥자리]({{ site.baseurl }}/portfolio/nyangjari/)는
기획 · 프로그래밍 · 테스트를 Claude Code 와 함께 진행하고 아트는 AI 이미지 생성으로 만들어 혼자서 완성했습니다.
AI 를 게임 개발 전 과정에 녹여 내는 방법을 계속 익혀, 팀의 개발 속도와 품질을 함께 끌어올리고 싶습니다.

## 기술 스택

{% for item in site.data.tech_stack %}- {{ item }}
{% endfor %}
