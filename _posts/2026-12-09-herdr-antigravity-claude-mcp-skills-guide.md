---
title: "Herdr 환경에서 Antigravity(agy) · Claude Code(claude) MCP 및 스킬 통합 설정 가이드"
excerpt: "멀티 에이전트 터미널 환경(Herdr)에서 Google Antigravity CLI(agy)와 Claude Code(claude)를 함께 사용할 때 Context7, GitHub MCP, Ponytail, Frontend Design, Modern Web Guidance를 MCP 서버 및 에이전트 스킬/플러그인으로 설정하는 방법을 정리합니다."
categories:
    - AI
    - Development
tags:
    - herdr
    - antigravity
    - agy
    - claude
    - claude-code
    - mcp
    - context7
    - github
    - github-mcp
    - ponytail
    - frontend-design
    - modern-web-guidance
    - skills
    - guide
last_modified_at: 2026-12-12T16:45:00+09:00
toc: true
toc_sticky: true
---

**Herdr**는 AI 코딩 에이전트 전용 터미널 멀티플렉서로, 하나의 워크스페이스 안에서 여러 패인(Pane)을 열어 **Google Antigravity CLI(`agy`)**와 **Claude Code(`claude`)**를 나란히 실행하고 협업시킬 수 있는 환경입니다.

이 글에서는 Herdr 환경에서 `agy`와 `claude` 두 에이전트가 **동일한 최신 문서·GitHub 연동·코드 절제 원칙·UI 디자인 품질·웹 표준**을 공유하도록 **Context7, GitHub MCP, Ponytail, Frontend Design, Modern Web Guidance**를 설정하는 방법을 정리합니다.

---

### 0. 먼저 구분할 점: MCP 서버 vs 에이전트 스킬(Skill)

5가지 도구는 성격에 따라 **MCP 서버**로 연결하는 것과 **에이전트 스킬(Skill) / 플러그인**으로 설치하는 것으로 나뉩니다.

| 도구 | 유형 | 핵심 역할 | 연결 방식 |
| :--- | :--- | :--- | :--- |
| **Context7** | **MCP 서버** | 라이브러리·프레임워크 최신 공식 문서 및 API 예제 실시간 조회 | `mcp_config.json` / `.mcp.json` (HTTP 또는 `npx`) |
| **GitHub MCP** | **MCP 서버** | GitHub 저장소·이슈·PR·코드·Actions 조회 및 관리 | `mcp_config.json` / `.mcp.json` (Streamable HTTP 또는 Docker) |
| **Ponytail** | **플러그인 · 에이전트 스킬 · 룰** | 과잉 설계·불필요한 코드 억제(YAGNI, 시니어 개발자식 미니멀리즘) | `claude plugin` / `npx skills add` / `AGENTS.md` |
| **Frontend Design** | **에이전트 스킬** | 뻔한 AI 템플릿 UI 탈피, 타이포그래피·색상·레이아웃 완성도 향상 | `npx skills add` (`.agents/skills/`, `.claude/skills/`) |
| **Modern Web Guidance** | **에이전트 스킬/플러그인** | Chrome 팀의 최신 웹 표준(Popover, Dialog, Container Queries, Baseline) 적용 | 공식 설치 마법사 / `agy plugin` / `claude plugin` |

> **참고: MCP 서버는 Context7과 GitHub MCP가 해당**  
> 이 5가지 중 실제 **MCP 서버**로 연결하는 것은 **Context7**과 **GitHub MCP(`github/github-mcp-server`)**입니다. Ponytail(`DietrichGebert/ponytail`), Frontend Design, Modern Web Guidance는 모두 **플러그인·스킬·룰셋** 형태로 동작합니다. *(npm에 `ponytail-mcp` 패키지는 배포되어 있지 않으므로 MCP 설정에 `npx -y ponytail-mcp`를 넣으면 `404 Not Found` 오류가 발생합니다.)*

> **Herdr 환경 권장 범위(Scope) 전략**  
> Herdr에서는 여러 프로젝트 폴더를 오가며 `agy`와 `claude` 패인을 열게 되므로, 기본적으로 **전역(User/Global) 범위**로 설정해 두면 어느 워크스페이스에서나 즉시 사용할 수 있습니다. 팀과 특정 프로젝트 설정을 공유해야 할 때만 프로젝트 루트(`.mcp.json`, `.agents/`, `.claude/`)에 추가하세요.

---

### 1. MCP 서버 설정: Context7 · GitHub MCP

#### 1-1. Context7

##### A. Google Antigravity CLI (`agy`) 설정

Antigravity의 전역 MCP 설정 파일은 **`~/.gemini/config/mcp_config.json`** 입니다. *(프로젝트 단위로만 쓰려면 `<workspace>/.agents/mcp_config.json`을 사용합니다.)*

1. **`mcp_config.json` 직접 편집 (권장)**  
   `~/.gemini/config/mcp_config.json` 파일을 열어 아래 내용을 추가합니다.

   ```json
   {
     "mcpServers": {
       "context7": {
         "url": "https://mcp.context7.com/mcp"
       }
     }
   }
   ```

   - **API 키를 설정 파일에 직접 넣는 방식은 권장하지 않습니다.** 기존에 `npx -y @upstash/context7-mcp --api-key ...` 형태로 키를 평문 저장했다면, 위의 원격 HTTP 항목(`url`)으로 교체하세요. 키가 설정 파일과 프로세스 인자에 노출되지 않고, Windows `npx` 실행 문제도 피할 수 있습니다. 요청 한도 상향이 꼭 필요할 때만 키 방식을 쓰세요.
2. **CLI로 빠르게 추가하려면:**
   ```bash
   agy mcp add context7 https://mcp.context7.com/mcp
   ```
3. **연결 확인:** `agy` 실행 후 TUI 내부에서 `/mcp`를 입력해 `context7` 서버가 정상 로드되었는지 확인합니다.

---

##### B. Claude Code CLI (`claude`) 설정

Claude Code는 `claude mcp add` 명령어로 전역(`--scope user`, `~/.claude.json`에 저장) 또는 프로젝트별(`--scope project`, `.mcp.json` 생성) MCP 서버를 등록할 수 있습니다.

1. **전역(User Scope)으로 등록하기 (모든 프로젝트 공통)**
   ```bash
   # Context7 (원격 Streamable HTTP 방식 - 권장)
   claude mcp add --scope user --transport http context7 https://mcp.context7.com/mcp
   ```

   등록 후 `claude mcp list`에서 `context7 ... ✔ Connected`로 표시되면 정상입니다. (API 키 방식은 위와 같은 이유로 권장하지 않습니다.)

2. **프로젝트 단위(`.mcp.json`)로 공유하려면**  
   프로젝트 루트에서 `--scope project` 옵션을 주거나 `.mcp.json` 파일을 직접 작성합니다.

   ```json
   {
     "mcpServers": {
       "context7": {
         "type": "http",
         "url": "https://mcp.context7.com/mcp"
       }
     }
   }
   ```

- **연결 확인:** `claude` 실행 후 `/mcp`를 입력해 서버 상태가 `connected`인지 확인합니다.

> **Windows 환경에서 `npx` 기반 Stdio MCP가 안 뜰 때**  
> Windows CMD/PowerShell 환경에서는 `npx`가 `.cmd` 래퍼여서 직접 실행이 실패하는 경우가 있습니다. 이 경우 Context7은 **원격 HTTP(`https://mcp.context7.com/mcp`)**를 우선 사용하고, 로컬 `npx` 서버를 꼭 써야 할 때는 `"command": "cmd", "args": ["/c", "npx", "-y", "@upstash/context7-mcp"]` 형태로 감싸면 안정적으로 실행됩니다.

---

#### 1-2. GitHub MCP (`github/github-mcp-server`)

GitHub 공식 MCP 서버(`github/github-mcp-server`)는 GitHub가 직접 호스팅하는 **원격 Streamable HTTP 엔드포인트(`https://api.githubcopilot.com/mcp/`)**를 기본으로 제공합니다. 별도 로컬 바이너리나 Docker 데몬을 띄우지 않아도 `agy`와 `claude` 양쪽에서 동일한 엔드포인트로 연결할 수 있어 Herdr 환경에 가장 깔끔합니다.

> **참고:** VS Code 등 GitHub Copilot 확장이 내장된 IDE는 원격 서버 연결 시 브라우저 OAuth 로그인을 지원하지만, `agy`·`claude` 같은 터미널 CLI 에이전트에서는 **GitHub Personal Access Token(PAT)**을 `Authorization: Bearer` 헤더로 전달해 인증하는 방식이 표준입니다.

##### 사전 준비: GitHub Personal Access Token (PAT) 발급

발급받은 **PAT 1개**를 `agy`와 `claude` 양쪽에 공통으로 등록하면 두 에이전트가 동일한 GitHub 권한으로 동작합니다.

1. GitHub 로그인 후 우측 상단 프로필 → **Settings** → 좌측 사이드바 맨 아래 **Developer settings** → **Personal access tokens**로 이동합니다.
2. 아래 두 가지 방식 중 작업 스타일에 맞는 토큰을 생성합니다.

| 토큰 유형 | 접두어 | 장점 및 권장 상황 | 권장 권한 예시 |
| :--- | :--- | :--- | :--- |
| **Fine-grained tokens** | `github_pat_` | **최소 권한·저장소 제한** 가능 (보안 권장) | **Repository access** 지정 후 `Contents`, `Issues`, `Pull requests`(필요 시 `Actions`) Read/Write |
| **Tokens (classic)** | `ghp_` | **자동 스코프 필터링** 지원 (허용된 도구만 노출) | `repo`, `read:org` 체크 (Actions 워크플로우 수정 시 `workflow` 추가) |

> **알아두기: Classic PAT vs Fine-grained PAT 도구 필터링 차이**  
> 공식 `github/github-mcp-server`는 **Classic PAT(`ghp_`)**의 `X-OAuth-Scopes` 헤더를 읽어 부여된 권한에 맞는 도구만 노출하는 자동 필터링을 지원합니다. 반면 **Fine-grained PAT(`github_pat_`)**는 시작 시 전체 도구가 표시되고 호출 시점에만 API가 권한을 검증하므로, 아래에 설명할 `X-MCP-Toolsets` 헤더를 함께 지정하면 불필요한 도구를 줄여 컨텍스트를 절약할 수 있습니다.

3. 만료 기간(Expiration)을 적절히 설정하고 **Generate token**을 눌러 발급된 토큰을 복사해 둡니다. *(페이지를 닫으면 다시 확인할 수 없습니다.)*

---

##### A. Google Antigravity CLI (`agy`) 설정

1. **CLI로 빠르게 추가하기 (권장)**  
   `agy mcp add`는 플래그(`--type`, `-H`)가 반드시 서버 이름(`github`) **앞**에 와야 합니다.

   ```bash
   agy mcp add --type http -H "Authorization: Bearer <YOUR_GITHUB_PAT>" github https://api.githubcopilot.com/mcp/
   ```

2. **또는 `~/.gemini/config/mcp_config.json` 직접 편집**  
   기존 `"mcpServers"` 블록 안에 `github` 항목을 추가합니다. *(일부 도구만 열어 컨텍스트를 줄이거나 읽기 전용으로 제한하려면 `X-MCP-Toolsets`, `X-MCP-Readonly` 헤더를 선택적으로 추가할 수 있습니다.)*

   ```json
   {
     "mcpServers": {
       "context7": {
         "url": "https://mcp.context7.com/mcp"
       },
       "github": {
         "url": "https://api.githubcopilot.com/mcp/",
         "headers": {
           "Authorization": "Bearer <YOUR_GITHUB_PAT>",
           "X-MCP-Toolsets": "repos,issues,pull_requests",
           "X-MCP-Readonly": "false"
         }
       }
     }
   }
   ```

3. **연결 확인:** 터미널에서 `agy mcp list`로 등록을 확인하고, `agy` 실행 후 `/mcp`를 입력해 `github` 서버가 정상 로드되었는지 확인합니다.

> **주의: Antigravity `mcp_config.json`은 `${VAR}` 치환 미지원**  
> `~/.gemini/config/mcp_config.json`이나 `.agents/mcp_config.json`에서는 `${GITHUB_PAT}` 같은 셸 환경 변수 치환이 동작하지 않고 문자열 그대로 전송됩니다. 따라서 **Git에 커밋되지 않는 전역 파일(`~/.gemini/config/mcp_config.json`)에만 PAT를 보관**하고, 프로젝트 저장소에 커밋하는 `.agents/mcp_config.json`에는 토큰을 넣지 마세요.

---

##### B. Claude Code CLI (`claude`) 설정

1. **전역(User Scope)으로 등록하기 (Herdr 모든 프로젝트 공통)**  
   `--scope user` 옵션을 주면 `~/.claude.json`에 저장되어 어떤 프로젝트 폴더에서 Claude Code를 열어도 바로 사용할 수 있습니다.

   ```bash
   claude mcp add --scope user --transport http github https://api.githubcopilot.com/mcp/ -H "Authorization: Bearer <YOUR_GITHUB_PAT>"
   ```

   *(JSON 문자열로 한 번에 등록하려면 `claude mcp add-json`을 사용할 수도 있습니다.)*
   ```bash
   claude mcp add-json --scope user github '{"type":"http","url":"https://api.githubcopilot.com/mcp/","headers":{"Authorization":"Bearer <YOUR_GITHUB_PAT>"}}'
   ```

2. **프로젝트 단위(`.mcp.json`)로 공유하려면 (환경 변수 치환 활용)**  
   Claude Code의 `.mcp.json`은 `${VAR}` 환경 변수 치환을 지원하므로, 팀과 설정을 공유할 때는 토큰 대신 변수를 적어 커밋할 수 있습니다. *(각 팀원은 셸 환경 변수나 로컬 `.env`에 `GITHUB_PAT`를 export해야 합니다.)*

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

3. **연결 확인:** `claude mcp list`에서 `github ... ✔ Connected`가 표시되는지 확인하고, `claude` 내부에서 `/mcp`로 상태를 점검합니다.

---

##### C. 로컬 실행 대안: 공식 Docker 이미지 (`ghcr.io/github/github-mcp-server`)

사내 네트워크 정책으로 외부 원격 엔드포인트(`api.githubcopilot.com`)를 호출할 수 없거나 GitHub Enterprise Server 환경을 쓰는 경우에는 Docker가 실행 중인 상태에서 공식 컨테이너 이미지를 로컬 Stdio 서버로 연결할 수 있습니다. *(예전 npm 패키지 `@modelcontextprotocol/server-github` 대신 공식 `github/github-mcp-server` 사용을 권장합니다.)*

```bash
# Antigravity (agy) - 전역 등록
agy mcp add -e GITHUB_PERSONAL_ACCESS_TOKEN=<YOUR_GITHUB_PAT> github -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server

# Claude Code (claude) - 전역 등록
claude mcp add --scope user -e GITHUB_PERSONAL_ACCESS_TOKEN=<YOUR_GITHUB_PAT> github -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server
```

*(선택적으로 `-e GITHUB_TOOLSETS=repos,issues,pull_requests`나 `-e GITHUB_READ_ONLY=1`을 추가해 도구셋·읽기 전용 모드를 제어할 수 있습니다.)*

---

### 2. 에이전트 스킬 · 플러그인 설정: Ponytail, Frontend Design, Modern Web Guidance

`Ponytail`, `Frontend Design`, `Modern Web Guidance`는 별도 백엔드 프로세스를 띄우는 MCP 서버가 아니라, 에이전트가 코드를 작성·리뷰할 때 불러오는 **플러그인 / 스킬(Skill) / 룰셋**입니다.

#### A. Ponytail (`DietrichGebert/ponytail`)

Ponytail은 **`npx skills add --global`만 설치해도 Claude Code와 Antigravity 양쪽에서 6개 스킬을 모두 쓸 수 있습니다.** 다만 공식 문서(`INSTALL.md`) 기준으로 **스킬만 설치할지, 상시 룰셋과 훅(Hooks)까지 쓸지**에 따라 아래 두 방식 중 하나를 고르면 됩니다. *(둘 다 중복 설치할 필요는 없습니다.)*

| 설치 방식 | 설치 내용 | 동작 방식 | 추천 상황 |
| :--- | :--- | :--- | :--- |
| **`npx skills add --global`** | 6개 **스킬(`SKILL.md`)만** 설치 | `/ponytail`, `/ponytail-review` 등 호출 시 동작 | 필요할 때만 수동으로 부르거나 프로젝트 `AGENTS.md`로 관리할 때 |
| **Claude Code 네이티브 플러그인** | 6개 스킬 + **라이프사이클 훅 + 상시 룰셋** | 매 턴/서브에이전트 자동 주입, 세션 간 `lite/full/ultra` 모드 유지 | Claude Code에서 매 턴 YAGNI 규칙을 상시 자동 적용하고 싶을 때 |

1. **가장 간편한 통합 설치 (스킬만 사용 시):**
   ```bash
   # 전역(--global)으로 Antigravity와 Claude Code에 6개 스킬 일괄 설치
   npx skills add DietrichGebert/ponytail --skill '*' --global
   ```
   *(Antigravity에서 스킬 호출 없이 상시 룰까지 적용하고 싶다면 매 프로젝트마다 `AGENTS.md`를 복사할 필요 없이, 저장소의 [`AGENTS.md`](https://github.com/DietrichGebert/ponytail/blob/main/AGENTS.md) 내용을 전역 룰 폴더 **`~/.gemini/config/rules/ponytail.md`** 에 한 번만 저장해 두면 모든 프로젝트에 자동 적용됩니다. 특정 프로젝트에만 적용할 때는 `.agents/rules/ponytail.md`로 분리하거나, 기존 `AGENTS.md`를 덮어쓰지 말고 아래에 이어 붙이세요.)*

2. **Claude Code 상시 룰셋·훅까지 쓰려는 경우 (권장 분리 구성):**
   - **Claude Code (`claude`)** 세션 안에서 네이티브 플러그인으로 설치합니다. *(훅 실행을 위해 `PATH`에 `node`가 있어야 합니다.)*
     ```text
     /plugin marketplace add DietrichGebert/ponytail
     /plugin install ponytail@ponytail
     ```
   - **Antigravity (`agy`)** 쪽은 플러그인으로 스킬만 설치해 중복을 피합니다. (훅이 없으므로 레벨은 세션 간 유지되지 않습니다.)
     ```bash
     agy plugin install https://github.com/DietrichGebert/ponytail
     ```
     설치 결과는 `~/.gemini/config/plugins/ponytail`에 스킬 6개(`ponytail`, `-audit`, `-debt`, `-gain`, `-help`, `-review`)로 배치됩니다. 상시 룰은 플러그인이 넣어 주지 않으므로 아래처럼 전역 룰 파일을 따로 만듭니다.
     ```bash
     mkdir -p ~/.gemini/config/rules
     curl -fsSL https://raw.githubusercontent.com/DietrichGebert/ponytail/main/AGENTS.md -o ~/.gemini/config/rules/ponytail.md
     ```
   - Claude Code 플러그인을 처음 설치하면 `userConfig` 옵션 4개가 미설정이라는 안내가 나옵니다. 기본값으로 써도 되고, 바꾸려면 `/plugin configure ponytail@ponytail`을 실행합니다. 기본 레벨은 `PONYTAIL_DEFAULT_MODE`(`lite`/`full`/`ultra`/`off`) 환경 변수로도 지정할 수 있습니다.

> **참고:** `npx skills add`와 네이티브 플러그인을 **함께** 설치했을 때 스킬이 중복되는지는 공식 문서에 명시되어 있지 않습니다. 위처럼 Claude Code는 플러그인, `agy`는 `agy plugin install`로 나누는 구성을 권장합니다.

---

#### B. Frontend Design (`anthropics/skills`)

Anthropic 공식 스킬 저장소에서 `frontend-design` 스킬만 선택해 설치할 수 있습니다. `npx skills` CLI는 Claude Code(`.claude/skills/`)와 Antigravity(`.agents/skills/`)를 모두 지원합니다.

```bash
# 현재 프로젝트에 설치 (대화형으로 대상 에이전트 선택 가능)
npx skills add https://github.com/anthropics/skills --skill frontend-design

# 전역(-g)으로 설치해 모든 프로젝트에서 사용
npx skills add https://github.com/anthropics/skills --skill frontend-design -g
```

설치 시 대상 에이전트 목록에서 **Claude Code**와 **Antigravity**를 함께 체크하면 두 환경에 동시에 스킬이 배치됩니다. 비대화형으로 한 번에 설치하려면 에이전트를 지정합니다.

```bash
npx skills add https://github.com/anthropics/skills --skill frontend-design -g --agent claude-code --agent antigravity -y
```

전역 설치 시 스킬 본체는 `~/.agents/skills/frontend-design`에 놓이고, Claude Code와 Antigravity에는 심볼릭 링크로 연결됩니다.

---

#### C. Modern Web Guidance (`GoogleChrome/modern-web-guidance`)

Google Chrome 팀이 관리하는 최신 웹 플랫폼 가이드 스킬입니다. (Node.js 22+ 권장)

##### 1) 통합 설치 마법사 (가장 간편한 방법)
현재 작업 환경의 에이전트(Claude Code, Antigravity 등)를 자동 감지해 설치합니다.
```bash
npx modern-web-guidance@latest install
```

##### 2) Antigravity(`agy`) 전용 설치
```bash
# Antigravity CLI 플러그인으로 설치 (스킬 2개: modern-web-guidance, chrome-extensions)
agy plugin install https://github.com/GoogleChrome/modern-web-guidance

# 또는 범용 스킬 CLI로 설치
npx skills add GoogleChrome/modern-web-guidance
```

##### 3) Claude Code(`claude`) 전용 설치
Claude Code 공식 플러그인 마켓플레이스를 통해 설치합니다.
```bash
claude plugin marketplace add GoogleChrome/modern-web-guidance
claude plugin install modern-web-guidance@googlechrome
```

> **활용 팁: 레거시 코드 스캔**  
> 설치 후 터미널에서 `npx modern-web-guidance@latest legacy-scan .`을 실행하면 현재 프로젝트에서 구식 HTML/CSS/JS 패턴을 찾아 현대적인 웹 표준으로 개선할 포인트를 바로 점검할 수 있습니다.

---

### 3. 한눈에 보는 설정 위치 비교 (`agy` vs `claude`)

Herdr에서 양쪽 패인이 같은 도구를 바라보고 있는지 점검할 때 참고하는 경로 요약표입니다.

| 구분 | Antigravity (`agy`) | Claude Code (`claude`) |
| :--- | :--- | :--- |
| **전역 MCP 설정** | `~/.gemini/config/mcp_config.json` | `~/.claude.json` (`--scope user`) |
| **프로젝트 MCP 설정** | `.agents/mcp_config.json` (`${VAR}` 치환 미지원) | `.mcp.json` (`--scope project`, `${VAR}` 치환 지원) |
| **전역 스킬 경로** | `~/.gemini/config/skills/` | `~/.claude/skills/` |
| **프로젝트 스킬 경로** | `.agents/skills/` | `.claude/skills/` |
| **플러그인 설치 위치** | `~/.gemini/config/plugins/` | `~/.claude/plugins/` (`settings.json`의 `enabledPlugins`) |
| **전역 상시 룰** | `~/.gemini/config/rules/ponytail.md` | Ponytail 플러그인 훅이 자동 주입 |
| **연결 상태 확인** | `agy mcp list` 또는 `agy` 내부 `/mcp` | `claude mcp list` 또는 `claude` 내부 `/mcp` |

---

### 4. 참고 링크

- **Context7 MCP:** [upstash/context7](https://github.com/upstash/context7)
- **GitHub MCP Server:** [github/github-mcp-server](https://github.com/github/github-mcp-server)
- **GitHub Remote MCP 문서:** [Remote GitHub MCP Server](https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md)
- **Ponytail:** [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
- **Frontend Design Skill:** [anthropics/skills](https://github.com/anthropics/skills)
- **Modern Web Guidance:** [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)
- **Antigravity MCP 공식 문서:** [Antigravity MCP Docs](https://antigravity.google/docs/mcp)
- **Claude Code MCP 공식 문서:** [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)
