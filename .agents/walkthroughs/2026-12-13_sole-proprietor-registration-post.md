# Walkthrough: 개인사업자 등록 진행 절차 블로그 포스팅

## Changes Made

1. **블로그 포스트 작성**
   - [2026-12-13-sole-proprietor-registration-guide.md](file:///D:/dev/blog/moregorenine.github.io/_posts/2026-12-13-sole-proprietor-registration-guide.md)
   - Front Matter: `Business` 단일 카테고리, `개인사업자`·`사업자등록`·`홈택스`·`업종코드`·`1인개발자`·`직장인겸업`·`guide` 등 태그, `toc: true`, `toc_sticky: true`.
   - 주요 내용:
     - 전체 5단계 흐름 요약 및 사전 준비 5가지(사업장 주소지, 업종코드, 복수 업종 전략, 과세유형 비교, 상호·개업일)
     - 1인 앱·웹 서비스 출시자 업종코드 가이드(`722000`, `724000`, `743002`, `525101`, `921505`) 및 애드센스·애드몹·인앱결제 영세율/과세 구분 포인트
     - 부업종 다수 등록 시 장단점(창업중소기업 세액감면, 구분경리, 현금영수증 의무발행업종, 간이과세 배제) 및 `722000` + `743002` 실전 추천 조합
     - 일반과세자 vs 간이과세자 비교(`1억 400만 원` / `4,800만 원` 기준)
     - 홈택스 온라인 신청 6단계, 발급·출력, 후속 절차(사업용 계좌·카드, 통신판매업 신고, 현금영수증 가맹점)
     - 직장인 겸업(투잡) 5가지 체크포인트(사규, 자동 통보 여부, 연 `2,000만 원` 초과 건강보험료 소득월액보험료, 직원 채용 주의, 5월 합산 종합소득세 신고) 및 연간 세무 일정 요약표

2. **SVG 개념도 2종 제작**
   - [01-registration-flow.svg](file:///D:/dev/blog/moregorenine.github.io/assets/images/posts/sole-proprietor/01-registration-flow.svg) — 5단계 전체 진행 흐름도
   - [02-tax-type-comparison.svg](file:///D:/dev/blog/moregorenine.github.io/assets/images/posts/sole-proprietor/02-tax-type-comparison.svg) — 일반과세자 vs 간이과세자 선택 의사결정 흐름도

---

## What Was Tested & Validation Results

로컬 환경에 `bundle`/`jekyll`이 설치되어 있지 않아 Jekyll 정적 빌드 대신 정적 검증 스크립트를 실행해 모두 통과했습니다.

- **Front Matter 검증**: `FRONTMATTER_OK` (YAML 구분자 및 UTF-8 인코딩 확인)
- **로컬 이미지 경로 검증**:
  - `assets\images\posts\sole-proprietor\01-registration-flow.svg` 존재 확인 (`IMAGE_EXISTS`)
  - `assets\images\posts\sole-proprietor\02-tax-type-comparison.svg` 존재 확인 (`IMAGE_EXISTS`)
- **SVG XML 구문 검증**: PowerShell `[xml]` 파서로 두 SVG 모두 정상 파싱 확인 (`SVG_XML_OK`, `viewBox=0 0 760 360`)
- **`git status --short`**: 신규 포스트, SVG 2종, `.agents/` 문서 외 의도치 않은 수정 파일 없음 확인
