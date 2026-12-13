# Implementation Plan: Herdr 통합 가이드에 GitHub MCP 설치 내용 추가

## Goal Description
[2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md](file:///D:/dev/blog/moregorenine.github.io/_posts/2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md) 문서에 공식 **GitHub MCP Server(`github/github-mcp-server`)** 설치 및 인증 설정 가이드를 추가합니다.

- 기존 포스트([2026-11-23-antigravity-github-mcp-setup.md](file:///D:/dev/blog/moregorenine.github.io/_posts/2026-11-23-antigravity-github-mcp-setup.md))는 **수정하지 않고 교차 링크도 넣지 않으며**, 독립된 최신 가이드로 작성합니다.
- Herdr 환경에서 **Google Antigravity CLI(`agy`)**와 **Claude Code(`claude`)**를 함께 사용하므로, 동일한 GitHub PAT를 사용해 **두 에이전트 모두에 적용**하는 전역/프로젝트 설정 방법을 일관되게 안내합니다.

---

## User Review Required

> [!IMPORTANT]
> **원격 Streamable HTTP(`https://api.githubcopilot.com/mcp/`) 방식을 기본 권장안으로 작성합니다.**
> 별도 로컬 런타임이나 Docker 데몬 없이도 `agy`와 `claude` 양쪽에서 동일한 엔드포인트와 PAT로 연결할 수 있어 Herdr 환경에 가장 적합합니다. 사내 네트워크 정책이나 GitHub Enterprise Server 등으로 원격 연결이 어려운 경우를 대비해 공식 Docker 이미지(`ghcr.io/github/github-mcp-server`) 대안도 양쪽 에이전트 기준으로 간략히 함께 제공합니다.

---

## Proposed Changes

### Blog Post

#### [MODIFY] [2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md](file:///D:/dev/blog/moregorenine.github.io/_posts/2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md)

1. **Front Matter 업데이트**
   - `excerpt`에 `GitHub MCP` 추가
   - `tags`에 `github`, `github-mcp` 추가
   - `last_modified_at`을 수정 시점(`2026-12-12T16:25:00+09:00` 등)으로 갱신

2. **도입부 및 `0. 먼저 구분할 점: MCP 서버 vs 에이전트 스킬(Skill)` 갱신**
   - "4가지 도구" 표현을 **5가지 도구**(`Context7`, `GitHub MCP`, `Ponytail`, `Frontend Design`, `Modern Web Guidance`)로 수정
   - 비교 표에 **GitHub MCP** 행 추가:
     - 유형: **MCP 서버**
     - 핵심 역할: GitHub 저장소·이슈·PR·코드·Actions 조회 및 관리
     - 연결 방식: `mcp_config.json` / `.mcp.json` (Streamable HTTP 또는 Docker)
   - 참고 콜아웃을 **Context7과 GitHub MCP가 MCP 서버에 해당**하도록 수정

3. **`1. MCP 서버 설정` 확장 (`Context7` + `GitHub MCP`)**
   - `### 1. MCP 서버 설정: Context7 · GitHub MCP` 아래 `#### 1-1. Context7`과 `#### 1-2. GitHub MCP`로 분리
   - `#### 1-2. GitHub MCP` 구성:
     - **사전 준비: GitHub Personal Access Token (PAT) 발급**
       - CLI 에이전트(`agy`, `claude`)는 IDE Copilot 확장처럼 브라우저 OAuth가 아닌 **GitHub PAT(`Bearer` 토큰)**로 인증함을 안내
       - **발급 경로**: GitHub 로그인 → 우측 상단 프로필 → **Settings** → 좌측 하단 **Developer settings** → **Personal access tokens**
       - **토큰 유형 선택 및 권장 권한** (단일 토큰을 `agy`·`claude` 양쪽에 공통 사용):
         - **Fine-grained tokens (`github_pat_`) — 최소 권한 권장**: **Repository access**(전체 또는 특정 저장소 지정) 후 `Permissions → Repository permissions`에서 `Metadata`(기본), `Contents`, `Issues`, `Pull requests`(필요 시 `Actions`)에 Read/Write 부여 *(참고: Fine-grained PAT는 `X-OAuth-Scopes` 헤더를 반환하지 않아 서버 시작 시 도구 자동 필터링이 생략되므로, 아래 `X-MCP-Toolsets` 헤더와 함께 쓰는 것을 권장)*
         - **Tokens (classic) (`ghp_`) — 간편 설정 및 자동 스코프 필터링**: **Select scopes**에서 `repo`, `read:org`(Actions 관리까지 필요하면 `workflow`) 체크 *(Classic PAT는 서버 시작 시 부여된 스코프에 맞춰 도구 목록을 자동 필터링해 줌)*
       - 생성 직후 토큰을 1회 복사해 두고(`ghp_...` 또는 `github_pat_...`), 만료 기간 설정 권장
     - **A. Google Antigravity CLI (`agy`) 설정**
       - 전역 설정 파일(`~/.gemini/config/mcp_config.json`) 편집 예시:
         ```json
         {
           "mcpServers": {
             "github": {
               "url": "https://api.githubcopilot.com/mcp/",
               "headers": {
                 "Authorization": "Bearer <YOUR_GITHUB_PAT>"
               }
             }
           }
         }
         ```
       - CLI 일괄 등록 명령어:
         ```bash
         agy mcp add --type http -H "Authorization: Bearer <YOUR_GITHUB_PAT>" github https://api.githubcopilot.com/mcp/
         ```
       - (선택) `X-MCP-Toolsets`, `X-MCP-Readonly` 헤더를 활용한 읽기 전용·권한 최소화 팁
       - **보안 주의**: `mcp_config.json`은 `${VAR}` 셸 환경 변수 치환을 지원하지 않으므로 전역 파일(`~/.gemini/config/mcp_config.json`)에만 보관하고, 프로젝트용 `.agents/mcp_config.json`에 PAT를 커밋하지 않도록 주의 안내
       - 연결 확인: `agy mcp list` 및 `agy` 내부 `/mcp`
     - **B. Claude Code CLI (`claude`) 설정**
       - 전역(`--scope user`) 등록 (Herdr 멀티 프로젝트 환경 권장):
         ```bash
         claude mcp add --scope user --transport http github https://api.githubcopilot.com/mcp/ -H "Authorization: Bearer <YOUR_GITHUB_PAT>"
         ```
         *(또는 `claude mcp add-json --scope user github '{"type":"http","url":"https://api.githubcopilot.com/mcp/","headers":{"Authorization":"Bearer <YOUR_GITHUB_PAT>"}}'`)*
       - 프로젝트 단위(`.mcp.json`) 공유 시 Claude Code의 `${GITHUB_PAT}` 환경 변수 치환 활용:
         ```json
         {
           "mcpServers": {
             "github": {
               "type": "http",
               "url": "https://api.githubcopilot.com/mcp/",
               "headers": {
                 "Authorization": "Bearer ${GITHUB_PAT}"
               }
             }
           }
         }
         ```
       - 연결 확인: `claude mcp list` 및 `claude` 내부 `/mcp`
     - **C. 로컬 실행 대안: 공식 Docker 이미지 (`ghcr.io/github/github-mcp-server`)**
       - 원격 엔드포인트 사용이 어렵거나 GitHub Enterprise Server 환경일 때 `agy`와 `claude` 각각에 적용하는 명령어/설정 병기:
         - `agy`: `agy mcp add --env GITHUB_PERSONAL_ACCESS_TOKEN=<YOUR_GITHUB_PAT> github -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server`
         - `claude`: `claude mcp add --scope user -e GITHUB_PERSONAL_ACCESS_TOKEN=<YOUR_GITHUB_PAT> github -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server`
       - 기존 구형 npm 패키지(`@modelcontextprotocol/server-github`) 대신 공식 `github/github-mcp-server` 사용 권장 안내

4. **`3. 한눈에 보는 설정 위치 비교 (`agy` vs `claude`)` 보완**
   - 프로젝트 MCP 설정 행 등에 환경 변수 치환 차이(`.mcp.json`은 `${VAR}` 지원, `mcp_config.json`은 미지원) 한 줄 참고 추가

5. **`4. 참고 링크` 추가**
   - `GitHub MCP Server`: `https://github.com/github/github-mcp-server`
   - `GitHub Remote MCP 문서`: `https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md`
   - `Antigravity MCP 공식 문서`: `https://antigravity.google/docs/mcp`

---

## Verification Plan

### Automated Verification
- Ruby/Jekyll 빌드 환경이 설치되어 있는 경우 `bundle exec jekyll build`로 빌드 및 렌더링 오류 검증
- Python/PowerShell 검증 스크립트로 아래 항목 검증:
  - YAML Front Matter 유효성 (`title`, `excerpt`, `categories`, `tags`, `last_modified_at`)
  - 펜스드 코드 블록(```) 짝 및 JSON 스니펫 구문 유효성
  - 마크다운 표 열 개수 일치 여부
  - `2026-11-23-antigravity-github-mcp-setup.md` 파일이 수정되지 않았고 링크도 포함되지 않았는지 `git status` / `git diff`로 확인
- `agy mcp add --help`, `claude mcp add --help` 출력과 문서 내 CLI 옵션(`--type`, `-H`, `--scope`, `--transport`, `-e`) 정합성 최종 대조

### Manual Verification
- 사용자가 Jekyll 로컬 미리보기 또는 배포 후 목차(TOC), 코드 블록, 표 가독성 및 실제 `agy` / `claude`에서 명령어 실행 동작 확인
