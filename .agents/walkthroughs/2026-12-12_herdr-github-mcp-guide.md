# Walkthrough: Herdr 통합 가이드에 GitHub MCP 설치 내용 추가

## Changes Made

[2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md](file:///D:/dev/blog/moregorenine.github.io/_posts/2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md)에 공식 **GitHub MCP Server(`github/github-mcp-server`)** 설치 및 인증 가이드를 독립된 최신 내용으로 추가했습니다.

- **Front Matter 및 개요 갱신**:
  - `excerpt`에 `GitHub MCP` 추가, `tags`에 `github`·`github-mcp` 추가, `last_modified_at`을 `2026-12-12T16:45:00+09:00`으로 갱신했습니다.
  - 섹션 `0` 비교 표와 안내 문구를 5개 도구(`Context7`, `GitHub MCP`, `Ponytail`, `Frontend Design`, `Modern Web Guidance`) 기준으로 업데이트했습니다.
- **GitHub MCP 섹션(`1-2`) 신설**:
  - **PAT 발급 절차**: CLI 에이전트(`agy`, `claude`)에서 PAT(`Bearer` 토큰)를 쓰는 이유와 Fine-grained PAT(`github_pat_`) vs Classic PAT(`ghp_`) 권한·도구 필터링 차이를 단계별로 정리했습니다.
  - **Antigravity (`agy`) 설정**: 원격 Streamable HTTP(`https://api.githubcopilot.com/mcp/`) 등록을 위한 `agy mcp add` 명령어(플래그 선행 규칙 포함)와 `~/.gemini/config/mcp_config.json` 예시(`X-MCP-Toolsets`, `X-MCP-Readonly` 선택 헤더 포함), `${VAR}` 치환 미지원 주의사항을 추가했습니다.
  - **Claude Code (`claude`) 설정**: 전역(`--scope user`) `claude mcp add` / `claude mcp add-json` 명령어와 프로젝트 단위(`.mcp.json`) `${GITHUB_PAT}` 환경 변수 치환 예시를 추가했습니다.
  - **로컬 Docker 대안**: 원격 엔드포인트 사용이 제한되는 환경을 위해 공식 Docker 이미지(`ghcr.io/github/github-mcp-server`)를 `agy`와 `claude` 양쪽에 등록하는 명령어를 추가했습니다.
- **요약 표 및 참고 링크 보완**:
  - 섹션 `3` 비교 표에 프로젝트 설정 파일의 `${VAR}` 치환 지원 여부 차이와 `agy mcp list` / `claude mcp list` 확인 명령을 반영했습니다.
  - 섹션 `4` 참고 링크에 `github/github-mcp-server`, Remote GitHub MCP 문서, Antigravity MCP 공식 문서를 추가했습니다.
- 기존 포스트([2026-11-23-antigravity-github-mcp-setup.md](file:///D:/dev/blog/moregorenine.github.io/_posts/2026-11-23-antigravity-github-mcp-setup.md))는 수정하지 않았으며 교차 링크도 포함하지 않았습니다.

---

## Validation Results

| 검증 항목 | 결과 | 비고 |
| :--- | :--- | :--- |
| Jekyll 빌드 (`bundle`) | 미실행 (`bundle not installed`) | 로컬 환경에 Ruby Bundler 미설치로 PowerShell 정적 검증으로 대체 |
| Front Matter 및 마크다운 구조 | 통과 | `---` 구분자 정상, 코드 펜스 12개(짝수), 모든 마크다운 표 열 개수 일치 |
| JSON 스니펫 구문 검증 | 통과 | 본문 내 4개 JSON 코드 블록 모두 `ConvertFrom-Json` 파싱 성공 |
| CLI 플래그 정합성 | 통과 | `agy mcp add --help`, `claude mcp add --help`, `claude mcp add-json --help` 실제 출력과 대조 완료 |
| 기존 포스트 무변경·미링크 확인 | 통과 | `git status --short` 상 `_posts/2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md`만 수정됨, `2026-11-23`/`antigravity-github-mcp-setup` 문자열 미포함 확인 |
| Git 커밋 및 원격 푸시 | 통과 | 커밋 `2da413c` (`Add GitHub MCP server setup guide to Herdr MCP/skills guide`) 생성 후 `origin/main` (`684d7ef..2da413c`) 푸시 완료, `.agents/`는 로컬 미추적 상태로 유지 |
