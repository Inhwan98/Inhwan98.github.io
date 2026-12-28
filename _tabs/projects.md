---
icon: fas fa-folder-open
order: 2
---

{%- assign ember_log = '잿불 용병단' | slugify | url_encode | prepend: '/categories/' | append: '/' | relative_url -%}

진행 중이거나 끝낸 프로젝트를 모읍니다. 프로젝트마다 소개 · 작업 기록 · 개발 일지가 따로 있습니다.

## 잿불 용병단

게임 제목 Scratch & Siege · 2026.08 ~ 개발 중 · 1인 개발 · Unity 6 · PC Steam
{: .text-muted }

하루 다섯 장의 즉석 복권으로 동료를 모으고 돈을 벌어, 마물의 공성에서 영지를 지키는 디펜스 게임입니다.
모바일 경영 시뮬레이션에서 시작해, 시제품과 1,000판 시뮬레이션 결과를 보며 지금의 영지 방어로 방향을 바꿔 왔습니다.

- [프로젝트 소개]({{ '/projects/ember/' | relative_url }})
- [작업 트래커]({{ '/projects/ember/tracker/' | relative_url }})
- [기획 요약]({{ '/projects/ember/design/' | relative_url }})
- [개발 일지]({{ ember_log }})
