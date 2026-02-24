---
title: 입자와 흐름이 살아있는 코드
files:
  - src/index.html
---

이제 **`index.html`** 웹 파일을 열고 P5.js 캔버스 영역과 사이드바 스크립트를 살펴봅시다. 

본격적으로 코드를 실행하면 수천 개의 입자들이 살아 움직이듯 흐르기 시작합니다. 이때 모든 입자들의 방향(Vector)을 통제하는 것은 **`generateFlowField()`** 의 핵심 반복문에서 탄생합니다.

- 입자 갯수(Particle Count) 등 파라미터를 조절해보세요
- 노이즈 크기(Noise Scale)가 입자들의 움직이는 파동 형태를 바꿉니다
- 흐름 속도(Flow Speed)와 투명도(Trailing Length)의 상호 의존성을 파악하세요

모든 변화는 즉각적으로 (Real-time) 캔버스에 적용되며 심미적인 색상 궤도들을 그려냅니다!
