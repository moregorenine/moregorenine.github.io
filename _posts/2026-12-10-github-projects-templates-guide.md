---
title: "GitHub Projects 템플릿 8종 비교: Team planning부터 Team retrospective까지 언제 무엇을 쓸까"
excerpt: "GitHub에서 New project를 만들 때 고르는 기본 템플릿 8종(Team planning, Kanban, Feature release, Bug tracker, Iterative development, Product launch, Roadmap, Team retrospective)의 특징과 어울리는 상황을 개념도와 함께 정리합니다."
categories:
    - Development
    - GitHub
tags:
    - github
    - github-projects
    - kanban
    - scrum
    - project-management
    - roadmap
    - guide
last_modified_at: 2026-12-10T17:00:00+09:00
toc: true
toc_sticky: true
---

GitHub에서 **New project**를 누르면 빈 Table·Board·Roadmap 외에 미리 구성된 템플릿을 고를 수 있습니다. 이름만 보면 다 비슷해 보이지만, 템플릿마다 **기본 뷰(View)와 필드(Field)** 구성이 다르기 때문에 팀이 일하는 방식에 맞는 것을 골라야 나중에 뷰를 갈아엎지 않습니다.

이 글은 템플릿 8종의 특징과 어울리는 상황(best case)을 정리합니다.

![GitHub Projects 기본 템플릿 8종](/assets/images/posts/github-projects/00-overview.svg)

> **이미지 안내**: 이 글의 그림은 실제 GitHub 화면 캡처가 아니라 템플릿 구성을 이해하기 쉽게 그린 **개념도**입니다. 카드 이름·담당자 등은 예시입니다.

---

## 0. 먼저 알아 둘 것: 템플릿에 들어 있는 것

템플릿은 "빈 프로젝트 + 미리 만든 설정"입니다. [GitHub 문서](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-project-templates-in-your-organization)에 따르면 템플릿으로 프로젝트를 만들 때 다음이 복사됩니다.

| 복사되는 것 | 설명 |
|---|---|
| **Views** | Table / Board / Roadmap 레이아웃과 필터·정렬·그룹 설정 |
| **Custom fields** | Status, Priority, Size, Iteration 같은 필드와 옵션 값 |
| **Workflows** | 아이템 상태가 바뀌면 Status를 자동 변경하는 등의 내장 자동화 (**auto-add 워크플로는 복사되지 않음**) |
| **Insights** | 차트(번다운, 상태별 개수 등) |
| **Draft items** | 템플릿에 들어 있던 초안 아이템 |

그리고 가장 중요한 팁 하나:

- 템플릿을 클릭하면 **생성 전에 미리보기 화면**에서 어떤 필드·뷰·워크플로·인사이트가 만들어지는지 보여 줍니다. GitHub은 템플릿 구성을 수시로 바꾸므로, 이 글의 뷰 이름은 참고만 하고 **최종 확인은 미리보기에서** 하세요.
- 템플릿은 출발점일 뿐입니다. 만든 뒤에 뷰·필드를 자유롭게 추가·삭제할 수 있습니다.

아래 1~4번(Team planning, Kanban, Feature release, Bug tracker)의 뷰 구성은 템플릿 미리보기를 조사한 [자료](https://gitsu.app/guides/github-project-board-templates)를 참고했습니다. 5~8번은 구성이 공개 문서로 확인되지 않아 **템플릿 용도 중심**으로 설명합니다.

---

## 1. Team planning — 스프린트로 일하는 팀의 기본값

![Team planning 개념도](/assets/images/posts/github-projects/01-team-planning.svg)

**구성 (미리보기 기준)**: `Backlog`, `Board`, `Current iteration`, `Roadmap`, `My items` 뷰, `Status`, `Iteration` 필드

**특징**
- **Iteration 필드**가 핵심입니다. 1~2주 단위 이터레이션(스프린트)을 만들고, 각 이슈를 이터레이션에 배정합니다.
- `Current iteration` 뷰는 **지금 진행 중인 이터레이션의 아이템만** 보여 주므로 데일리 스탠드업 화면으로 쓰기 좋습니다.
- `Backlog`에서 다음 스프린트 후보를 고르고, `My items`로 내 할 일만 봅니다.

**Best case**
- 2주 스프린트로 일하는 5~10명 개발팀
- 스프린트 계획 회의 → 백로그에서 이번 이터레이션으로 이슈 배정 → 보드로 진행 상황 추적
- "뭘 골라야 할지 모르겠다"면 대부분의 개발팀에 무난한 선택

**주의**: 이터레이션 없이 그때그때 일을 처리하는 팀이라면 Iteration 필드가 짐이 됩니다. 이 경우 Kanban이 낫습니다.

---

## 2. Kanban — 마감 없는 연속 흐름

![Kanban 개념도](/assets/images/posts/github-projects/02-kanban.svg)

**구성 (미리보기 기준)**: `Backlog`, `Priority board`, `Team items`, `Roadmap`, `In review` 뷰, `Status`, `Priority` 필드

**특징**
- 스프린트 개념 없이 **Backlog → Ready → In progress → In review → Done** 으로 카드를 계속 흘려보냅니다.
- `Priority board`는 우선순위를 보며 다음에 당길 작업을 고르는 화면입니다.
- `In review` 뷰로 리뷰 대기 중인 작업이 쌓이는지(병목) 확인합니다.
- Board 뷰의 컬럼에 **아이템 개수 제한(column limit)**을 걸면 WIP(Work In Progress) 제한처럼 쓸 수 있습니다.

**Best case**
- 운영·유지보수팀, 인프라팀처럼 요청이 수시로 들어오는 팀
- 1인 개발자 / 사이드 프로젝트 (가장 단순하고 오버헤드가 적음)
- 스프린트 회의 없이 "우선순위 높은 것부터 하나씩" 처리하는 팀

---

## 3. Feature release — 하나의 릴리스를 향해 달리기

![Feature release 개념도](/assets/images/posts/github-projects/03-feature-release.svg)

**구성 (미리보기 기준)**: `Prioritized backlog`, `Status board`, `Roadmap`, `Bugs`, `In review`, `My items` 뷰, `Status`, `Priority`, `Iteration` 필드

**특징**
- 기능 개발 + 버그 수정 + 리뷰를 **한 프로젝트 안에서** 관리하도록 뷰가 나뉘어 있습니다.
- `Roadmap` 뷰는 Iteration을 날짜 기준으로 써서 "어느 이터레이션에 무엇이 끝나는지"를 타임라인으로 보여 줍니다.
- `Prioritized backlog`는 Priority로 그룹핑된 테이블이라 릴리스 범위(scope)를 조정할 때 편합니다.

**Best case**
- "v2.0 출시", "결제 기능 오픈"처럼 **목표 릴리스가 명확한** 프로젝트
- 프로젝트가 릴리스와 함께 끝나는 경우 (릴리스마다 프로젝트를 새로 생성)

**주의**: 조사 자료에 따르면 `Bugs` 뷰에 기본 필터가 없어서 **모든 아이템이 보일 수 있습니다**. 만든 뒤 `label:bug` 같은 필터를 직접 걸어 주세요.

---

## 4. Bug tracker — 들어오는 버그를 분류하고 줄 세우기

![Bug tracker 개념도](/assets/images/posts/github-projects/04-bug-tracker.svg)

**구성 (미리보기 기준)**: `Prioritized bugs`, `Triage`, `In review`, `My items` 뷰, `Status`, `Priority` 필드

**특징**
- **Triage(분류)** 가 별도 뷰로 있다는 것이 핵심입니다. 새로 들어온 버그를 먼저 Triage에서 확인하고, 심각도·우선순위·담당자를 정한 뒤 `Prioritized bugs`로 넘깁니다.
- `Prioritized bugs`는 P0/P1/P2 같은 Priority로 그룹핑된 테이블이라 "지금 가장 급한 버그"가 한눈에 보입니다.

**Best case**
- 사용자·QA로부터 버그 리포트가 꾸준히 들어오는 서비스
- 오픈소스 메인테이너 (이슈 트리아지 전용 보드)
- 기능 개발 프로젝트와 **버그 관리를 분리**하고 싶을 때

**팁**: 버그 이슈 템플릿(`.github/ISSUE_TEMPLATE/bug_report.yml`)과 auto-add 워크플로(`label:bug`인 이슈 자동 추가)를 같이 설정하면 Triage 뷰가 자동으로 채워집니다. auto-add는 템플릿에서 복사되지 않으므로 직접 켜야 합니다.

---

## 5. Iterative development — 이터레이션 반복과 이월 관리

![Iterative development 개념도](/assets/images/posts/github-projects/05-iterative-development.svg)

**특징 (용도 기준)**
- Team planning과 마찬가지로 **Iteration 필드**가 중심이지만, 이름 그대로 "반복 주기" 자체를 관리하는 데 초점이 있습니다.
- 이번 이터레이션 / 다음 이터레이션 / 이전 이터레이션을 나눠 보고, 끝나지 않은 작업을 **다음 이터레이션으로 이월**하는 흐름에 맞습니다.
- Iteration 필드에는 **휴식 기간(break)**을 넣을 수 있어 연휴·릴리스 동결 기간도 표현할 수 있습니다.

**Best case**
- 스크럼을 비교적 엄격하게 운영하며 이터레이션마다 목표·회고를 갖는 팀
- 이터레이션별 완료량을 Insights 차트로 비교하고 싶은 팀

**Team planning과의 차이**: Team planning은 "팀 업무 분배·계획"에 무게가 있고, Iterative development는 "주기 반복과 이터레이션 간 흐름"에 무게가 있습니다. 실제로 어떤 뷰가 생기는지는 미리보기에서 비교해 보고 고르세요.

---

## 6. Product launch — 여러 팀이 함께하는 출시 준비

![Product launch 개념도](/assets/images/posts/github-projects/06-product-launch.svg)

**특징 (용도 기준)**
- 개발만이 아니라 **디자인·마케팅·고객지원·법무** 등 여러 조직의 작업을 출시일 하나에 맞춰 정렬하는 용도입니다.
- Roadmap 뷰에서 팀(또는 담당 영역)별로 그룹핑하면 "누가 언제까지 무엇을 끝내야 출시가 가능한지"가 보입니다.
- 코드가 없는 작업(보도자료 작성, CS 교육 등)도 **Draft issue**로 관리할 수 있다는 점이 GitHub Projects의 장점입니다.

**Best case**
- 신규 제품·서비스 런칭, 대형 기능의 마케팅 출시
- PM이 개발 외 부서의 준비 상황까지 한 화면에서 챙겨야 할 때

**Feature release와의 차이**: Feature release는 **개발 릴리스**(기능·버그·리뷰)에, Product launch는 **사업 출시**(여러 부서의 준비 작업)에 초점이 있습니다.

---

## 7. Roadmap — 분기 단위 큰 그림 공유

![Roadmap 개념도](/assets/images/posts/github-projects/07-roadmap.svg)

**특징 (용도 기준)**
- **Roadmap 레이아웃**(타임라인)을 중심으로 분기·월 단위의 큰 작업(에픽)을 배치합니다.
- 개별 태스크보다는 **"이번 분기에 무엇을 하는가"** 수준의 아이템을 다룹니다. 세부 작업은 sub-issue로 쪼개 다른 프로젝트에서 관리하는 구성이 흔합니다.
- 시작일·종료일 Date 필드나 Iteration 필드를 기준으로 막대를 그립니다.

**Best case**
- 경영진·다른 팀에 공유하는 제품 로드맵
- 오픈소스 프로젝트의 공개 로드맵 (Public project로 설정)
- 팀 리드가 분기 계획(OKR 등)을 시각화할 때

**주의**: 로드맵은 날짜 필드가 비어 있으면 막대가 그려지지 않습니다. 아이템을 추가할 때 날짜(또는 이터레이션)를 꼭 채우세요.

---

## 8. Team retrospective — 회고와 액션 아이템

![Team retrospective 개념도](/assets/images/posts/github-projects/08-team-retrospective.svg)

**특징 (용도 기준)**
- 개발 작업이 아니라 **회고 내용**을 모으는 보드입니다. "잘한 점 / 개선할 점 / 액션 아이템" 같은 분류로 카드를 붙입니다.
- 각 의견은 Draft issue로 가볍게 쓰고, 실행할 **액션 아이템만 실제 Issue로 전환**해 담당자를 지정하면 회고가 말로만 끝나지 않습니다.

**Best case**
- 스프린트 종료 회고, 장애 후 포스트모템(postmortem)
- 원격 팀이 비동기로 회고 의견을 모을 때 (회의 전에 미리 카드 작성)

**팁**: 회고 프로젝트를 이터레이션마다 새로 만들기보다, 하나의 프로젝트에 `Iteration` 필드를 추가해 회차별로 필터링하는 편이 기록을 모아 보기 쉽습니다.

---

## 9. 한눈에 비교

| 템플릿 | 핵심 레이아웃 | 핵심 필드 | 시간 단위 | 이런 팀에 추천 |
|---|---|---|---|---|
| **Team planning** | Board + Table | Status, Iteration | 스프린트 | 스프린트로 일하는 일반 개발팀 |
| **Kanban** | Board | Status, Priority | 없음 (연속) | 운영팀, 1인 개발, 요청 대응 |
| **Feature release** | Table + Board + Roadmap | Status, Priority, Iteration | 릴리스까지 | 목표 버전이 있는 기능 개발 |
| **Bug tracker** | Table | Status, Priority | 없음 (상시) | 버그 리포트가 많은 서비스·OSS |
| **Iterative development** | Board + Table | Iteration 중심 | 이터레이션 반복 | 스크럼을 엄격히 운영하는 팀 |
| **Product launch** | Roadmap | 날짜, 팀/영역 | 출시일까지 | 여러 부서가 함께하는 런칭 |
| **Roadmap** | Roadmap | 날짜 또는 Iteration | 분기·연 | 장기 계획 공유, 공개 로드맵 |
| **Team retrospective** | Board | 회고 분류 | 회고 회차 | 스프린트 회고, 포스트모템 |

> 5~8번의 레이아웃·필드는 템플릿 용도에 따른 일반적인 구성이며, 실제 기본 구성은 미리보기에서 확인하세요.

## 10. 고르는 법 요약

1. **스프린트를 하나요?**
   - 예 → **Team planning** (스크럼을 더 엄격하게 한다면 **Iterative development**)
   - 아니요 → **Kanban**
2. **끝나는 날이 정해진 목표가 있나요?**
   - 개발 릴리스 → **Feature release**
   - 여러 부서의 출시 → **Product launch**
3. **버그 처리가 주 업무인가요?** → **Bug tracker**
4. **큰 그림을 남에게 보여 줘야 하나요?** → **Roadmap**
5. **회고를 기록하고 싶나요?** → **Team retrospective**

조직(Organization) 계정이라면 팀에 맞게 다듬은 프로젝트를 **Make template**으로 저장해 두고, 이후에는 그 템플릿으로 프로젝트를 만드는 방식을 추천합니다. 조직 관리자는 자주 쓰는 템플릿을 **Recommended templates**로 지정할 수도 있습니다.

---

## 참고 자료

- [GitHub Docs — Creating a project](https://docs.github.com/en/issues/planning-and-tracking-with-projects/creating-projects/creating-a-project)
- [GitHub Docs — Managing project templates in your organization](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-project-templates-in-your-organization)
- [GitHub Changelog — Issues & Projects December 14th update (템플릿 GA)](https://github.blog/changelog/2023-12-14-github-issues-projects-december-14th-update/)
- [Gitsu — GitHub project board templates: the built-in list](https://gitsu.app/guides/github-project-board-templates)
