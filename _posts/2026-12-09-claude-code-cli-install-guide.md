---
title: "Claude Code CLI (claude) 설치 및 시작 가이드"
excerpt: "터미널 환경에서 Anthropic의 AI 코딩 에이전트를 사용할 수 있는 Claude Code CLI(claude)의 OS별 설치 방법, 초기 인증, 권한/실행 모드 옵션(--permission-mode, --dangerously-skip-permissions, clauded 별칭), 그리고 하단 statusLine에 토큰 및 한도(5시간/주간) 사용량을 표시하는 방법을 정리합니다."
categories:
    - AI
    - Development
tags:
    - claude
    - claude-code
    - cli
    - anthropic
    - ai-coding
    - developer-tools
    - permissions
    - statusline
    - guide
last_modified_at: 2026-12-09T08:55:00+09:00
toc: true
toc_sticky: true
---

**Claude Code CLI(`claude`)**는 별도의 IDE나 데스크톱 앱을 띄우지 않고도 터미널 환경에서 Anthropic의 Claude 에이전트를 빠르게 실행하고 코드 작성·디버깅·Git 작업 등을 수행할 수 있는 공식 CLI 도구입니다.

이 글에서는 **macOS, Linux, Windows 환경별 `claude` 설치 방법**과 **초기 인증, 기본 사용법**, **`agyd`처럼 별칭(`clauded`)으로 분리해 권한 확인 없이 실행하는 모드 옵션**, 그리고 **하단 상태 표시줄(`statusLine`)에 토큰 및 사용 한도(5시간/주간)를 실시간으로 표시하는 커스터마이징 방법**을 정리합니다.

---

### 1. 운영체제별 설치 방법

Anthropic은 자동 업데이트가 지원되는 공식 네이티브 설치 스크립트를 권장합니다.

#### macOS / Linux / WSL
터미널에서 공식 설치 스크립트를 실행합니다.
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

#### Windows (PowerShell)
PowerShell에서 아래 명령어를 실행합니다.
```powershell
irm https://claude.ai/install.ps1 | iex
```

#### Windows (Command Prompt / CMD)
PowerShell 스크립트 실행이 제한된 환경이라면 명령 프롬프트(CMD)에서 다음 명령어를 실행합니다.
```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> **Windows 환경 사전 요구사항**  
> Windows에서 Claude Code를 원활히 실행하려면 **Git for Windows**가 사전에 설치되어 있어야 합니다. 설치 후에는 반드시 **새 터미널 창**을 열어 `PATH`가 반영되었는지 확인하세요.

---

### 2. 실행 및 초기 인증 (`claude`)

설치가 완료되면 새 터미널에서 버전 확인 후 작업할 프로젝트 디렉터리로 이동해 `claude`를 실행합니다.

```bash
claude --version
cd your-project-folder
claude
```

- **초기 인증:** 처음 실행 시 화면 안내에 따라 로그인 방식을 선택합니다.
  - **Claude 구독 계정 (Pro, Max, Team, Enterprise):** `claude.ai` 계정 OAuth 로그인으로 바로 사용할 수 있습니다.
  - **Anthropic Console / API 키:** 종량제 API 크레딧이나 `ANTHROPIC_API_KEY` 환경 변수를 통해 인증할 수 있습니다.
  - **원격 SSH 환경:** 터미널에 출력되는 인증 URL을 복사해 로컬 브라우저에서 열어 인증을 완료하면 됩니다.

---

### 3. 기본 명령어 및 종료 방법

- **CLI 옵션 및 서브커맨드 확인:**
  ```bash
  claude --help
  ```
- **TUI 내부 슬래시 명령어 확인:** `claude` 실행 상태에서 `/help` 입력
- **종료하기:** `Ctrl + D`를 두 번 누르거나 `/exit` 입력

---

### 4. 권한 확인 없이 실행하기 (실행 모드 및 자동 승인)

작업할 때마다 파일 수정이나 명령 실행 승인 프롬프트가 뜨는 것을 줄이고 싶다면, 목적과 환경에 맞는 권한 모드 플래그를 사용하거나 설정 파일에 기본 모드를 고정할 수 있습니다.

#### 1) 터미널 실행 옵션 (일회성)

실행 시 `--permission-mode` 또는 `--dangerously-skip-permissions` 플래그를 넘기면 해당 세션에만 임시로 적용됩니다.

| 옵션 | 동작 방식 | 적합한 상황 |
| :--- | :--- | :--- |
| `claude --permission-mode auto` | 내부 안전 분류기(Classifier)가 파괴적이거나 되돌릴 수 없는 작업만 걸러내고, 일상적인 파일 수정·명령 실행을 프롬프트 없이 자동 처리합니다. | 일상적인 개발 자동화 (안전성과 편의성 균형) |
| `claude --permission-mode acceptEdits` | 워크스페이스 내 파일 수정·생성만 자동 승인하고, 셸 명령어 실행 등은 기존 권한 정책에 따라 확인을 받습니다. | 코드 편집은 빠르게 맡기되 명령 실행은 직접 통제할 때 |
| `claude --dangerously-skip-permissions` | `--permission-mode bypassPermissions`와 동일하며, **모든 도구 권한 확인 프롬프트를 생략**하고 즉시 자동 승인합니다. | Docker/VM 등 격리된 환경에서 완전 자동화가 필요할 때 |

```bash
# 1. 자동 모드 (안전 분류기 기반 자동 승인)
claude --permission-mode auto

# 2. 파일 편집만 자동 승인 (명령 실행은 확인 요청)
claude --permission-mode acceptEdits

# 3. 모든 권한 확인 건너뛰기 (위험 명령까지 무확인 실행되므로 주의)
claude --dangerously-skip-permissions
```

> **주의사항 (`--dangerously-skip-permissions`)**  
> 이 플래그는 모든 확인 절차를 생략하므로 프롬프트 인젝션이나 의도치 않은 삭제 명령이 그대로 실행될 위험이 있습니다. Anthropic 공식 문서에서도 **격리된 컨테이너(Docker), VM 등 샌드박스 환경**에서만 사용할 것을 권장하며, `root` 계정에서는 보안상 실행이 제한됩니다.

#### 2) 기본값으로 영구 설정하기 (`settings.json` & `Shift + Tab`)

매번 CLI 플래그를 붙이기 번거롭다면 설정 파일에서 기본 권한 모드를 고정할 수 있습니다. *(세션 실행 중 `Shift + Tab`을 누르면 모드를 순환 전환할 수도 있습니다.)*

사용자 전역 설정 파일(`~/.claude/settings.json`)을 열어 `permissions.defaultMode` 값을 지정합니다.

```json
{
  "permissions": {
    "defaultMode": "acceptEdits"
  }
}
```

- 지정 가능한 주요 값: `"default"`, `"acceptEdits"`, `"plan"`, `"auto"`, `"bypassPermissions"`
- **적용 범위 제한 참고:** 보안상 `auto`와 `bypassPermissions`는 프로젝트 단위 설정(`.claude/settings.json`, `.claude/settings.local.json`)에서는 무시되며, **사용자 전역 설정(`~/.claude/settings.json`)** 등에서만 기본값으로 지정할 수 있습니다.

> **보안 팁: 무조건 전체 우회 대신 세부 권한 규칙 활용하기**  
> 특정 CLI 명령어만 안전하게 자동 허용하고 싶다면 `claude` 내부에서 `/permissions`를 입력하거나 `settings.json`의 `permissions`(`allow` / `ask` / `deny`) 규칙에 `"Bash(git status)"`, `"Bash(npm run test:*)"`처럼 허용 대상을 구체적으로 제한해 두는 편이 훨씬 안전합니다.

#### 3) 셸 별칭(Alias) · 함수로 짧은 명령어 등록하기 (`clauded`)

`agyd`처럼 기본 `claude` 명령어는 안전하게 유지하고, 전체 권한 우회 실행만 별도의 짧은 단축어(`clauded`)로 분리해 두면 상황에 따라 골라 쓰기 좋습니다.

- **macOS / Linux (`zsh` / `bash`)**  
  사용 중인 셸 설정 파일(`~/.zshrc` 또는 `~/.bashrc`) 끝에 아래 줄을 추가합니다.
  ```bash
  # 권장: 기본 claude는 안전하게 두고 별도 단축어(clauded)로 분리
  alias clauded='claude --dangerously-skip-permissions'

  # 또는 claude 실행 시 항상 옵션을 붙이려면 아래처럼 설정
  # alias claude='claude --dangerously-skip-permissions'
  ```
  저장 후 `source ~/.zshrc`(또는 `source ~/.bashrc`)를 실행해 즉시 반영합니다.

- **Windows (`PowerShell`)**  
  PowerShell에서는 프로필(`$PROFILE`)에 `@args`를 전달하는 함수를 등록합니다. (`@args`가 있어야 `-c`, `-p`, `--model` 등 추가 인자도 그대로 넘겨집니다.)
  1. 프로필 파일이 없다면 생성한 뒤 편집기로 엽니다.
     ```powershell
     if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
     notepad $PROFILE
     ```
  2. 아래 함수를 추가하고 저장합니다.
     ```powershell
     # 권장: 기본 claude는 유지하고 clauded 단축어로 분리
     function clauded {
         & claude.exe --dangerously-skip-permissions @args
     }

     # 또는 claude 자체에 기본 옵션을 붙이려면
     # function claude {
     #     & claude.exe --dangerously-skip-permissions @args
     # }
     ```
  3. PowerShell을 다시 열거나 `. $PROFILE`을 실행해 바로 적용합니다.

---

### 5. 하단 상태 표시줄(`statusLine`) 커스터마이징 — 토큰·한도 표시

Claude Code 역시 하단 상태 표시줄(`statusLine`) 커스터마이징을 공식 지원합니다. 상태가 갱신될 때마다 외부 스크립트를 호출해 `stdin`으로 세션 JSON을 전달하며, 이 데이터에는 **`context_window`(컨텍스트 사용률·토큰 크기)**와 **`rate_limits`(5시간·주간 한도 및 초기화 시각)**가 모두 포함됩니다.

> **참고: Claude Code 한도 구조 (`rate_limits`)**  
> `claude.ai` 구독(Pro/Max 등) 세션에서는 첫 번째 API 응답 이후 `stdin` JSON의 `rate_limits` 객체에 **5시간 한도(`five_hour`)**와 **주간 한도(`seven_day`)** 정보가 전달됩니다. 각 항목은 사용 비율(`used_percentage`, 0~100)과 초기화 Unix 타임스탬프(`resets_at`, 초 단위)를 담고 있습니다. *(일반 API 키 과금 세션에서는 `rate_limits` 필드가 생략될 수 있습니다.)*

#### 1) `statusLine` 설정 구조 (`settings.json`)

`~/.claude/settings.json`에 `statusLine` 블록을 추가해 커스텀 스크립트를 연결합니다.

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 0
  }
}
```

| 속성 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `type` | `"command"` | 실행 방식 지정 (`"command"` 지원) |
| `command` | — | 실행할 셸 명령 또는 스크립트 경로 |
| `padding` | `0` | 상태 표시줄 콘텐츠의 추가 가로 여백(문자 수) |
| `refreshInterval` | — | 이벤트 기반 갱신 외에 지정한 초(최소 `1`)마다 스크립트를 주기적으로 재실행 |

#### 2) 컨텍스트 사용량/한도 + 5시간/주간 잔여 비율·갱신 시각 출력 스크립트

외부 패키지(`jq` 등) 없이 Node.js만으로 `stdin` JSON을 파싱해 `ctx: 12% (24k/200k) │ 96% (~02:25) │ 98% (~12/15 16:25)        Sonnet 5.5 · medium` 형태로 출력하는 예시입니다. (앞에서부터 `컨텍스트 사용률 (사용량/최대 용량) │ 5시간 한도 남은비율 (~갱신 시각) │ 주간 한도 남은비율 (~갱신 시각)`, 그리고 우측 끝에 `현재 모델 · effort`를 뜻합니다. 모델명은 `model.display_name`, effort는 `effort.level`(`low`~`max`)이며 effort를 지원하지 않는 모델에서는 모델명만 표시됩니다. 우측 정렬에는 터미널 폭 환경 변수 `COLUMNS`를 사용하고, 없거나 공간이 부족하면 `│`로 이어 붙입니다.)

**`~/.claude/statusline.mjs`**
```javascript
import fs from 'node:fs';

const R = '\x1b[0m';
const BOLD = '\x1b[1m';
const GRAY = '\x1b[90m';
const GREEN = '\x1b[92m';
const YELLOW = '\x1b[93m';
const RED = '\x1b[91m';
const CYAN = '\x1b[96m';
const WHITE = '\x1b[97m';

function formatTokens(n) {
  if (!Number.isFinite(n) || n <= 0) return '0';
  if (n >= 1_000) return `${Math.round(n / 1_000)}k`;
  return String(Math.round(n));
}

function pad2(n) {
  return String(n).padStart(2, '0');
}

function formatResetAt(resetsAtSec, includeDate) {
  if (!Number.isFinite(resetsAtSec) || resetsAtSec <= 0) return '-';
  const d = new Date(resetsAtSec * 1000);
  const hhmm = `${pad2(d.getHours())}:${pad2(d.getMinutes())}`;
  if (!includeDate) return `~${hhmm}`;
  return `~${pad2(d.getMonth() + 1)}/${pad2(d.getDate())} ${hhmm}`;
}

function colorForRemainingPct(remPct) {
  if (remPct <= 10) return RED;
  if (remPct <= 40) return YELLOW;
  return GREEN;
}

function formatRateLimitPart(bucket, includeDate) {
  if (!bucket || !Number.isFinite(bucket.used_percentage)) {
    return `${GRAY}-${R}`;
  }
  const remPct = Math.max(0, Math.min(100, Math.round(100 - bucket.used_percentage)));
  const resetAt = formatResetAt(bucket.resets_at, includeDate);
  const c = colorForRemainingPct(remPct);
  return `${c}${BOLD}${remPct}%${R} ${GRAY}(${WHITE}${resetAt}${GRAY})${R}`;
}

try {
  const raw = fs.readFileSync(0, 'utf8').trim();
  const data = raw ? JSON.parse(raw) : {};
  const cw = data.context_window ?? {};
  const usedPct = Number.isFinite(cw.used_percentage) ? cw.used_percentage : 0;
  const maxTokens = Number.isFinite(cw.context_window_size) && cw.context_window_size > 0
    ? cw.context_window_size
    : 0;
  const usedTokens = maxTokens > 0
    ? (usedPct / 100) * maxTokens
    : (cw.total_input_tokens ?? 0) + (cw.total_output_tokens ?? 0);

  const pctColor = usedPct >= 90 ? RED : usedPct >= 60 ? YELLOW : CYAN;
  const pctStr = `${Math.round(usedPct)}%`;
  const usageStr = maxTokens > 0
    ? `${formatTokens(usedTokens)}/${formatTokens(maxTokens)}`
    : formatTokens(usedTokens);
  const ctxPart = `${GRAY}ctx: ${pctColor}${BOLD}${pctStr}${R} ${GRAY}(${WHITE}${usageStr}${GRAY})${R}`;

  const rl = data.rate_limits ?? {};
  const shortPart = formatRateLimitPart(rl.five_hour, false);
  const weeklyPart = formatRateLimitPart(rl.seven_day, true);
  const sep = `${GRAY} │ ${R}`;
  const left = `${ctxPart}${sep}${shortPart}${sep}${weeklyPart}`;

  // 우측 끝: 현재 모델 · effort (effort는 모델이 지원할 때만 존재)
  const name = data.model?.display_name ?? data.model?.id ?? '';
  const effort = data.effort?.level;
  const right = name ? `${GRAY}${name}${effort ? ` · ${effort}` : ''}${R}` : '';
  const visibleLen = (t) => t.replace(/\x1b\[[0-9;]*m/g, '').length;
  const cols = Number(process.env.COLUMNS);
  let out = left;
  if (right) {
    const gap = cols > 0 ? cols - 4 - visibleLen(left) - visibleLen(right) : 0;
    out = gap >= 2 ? left + ' '.repeat(gap) + right : left + sep + right;
  }

  process.stdout.write(out + '\n');
} catch {
  process.stdout.write(`${GRAY}ctx: - │ - │ -${R}\n`);
}
```

OS별 실행 연결은 아래처럼 구성합니다.

- **macOS / Linux (`~/.claude/statusline.sh` + `chmod +x ~/.claude/statusline.sh`):**
  ```bash
  #!/bin/sh
  exec node "$(dirname "$0")/statusline.mjs"
  ```
  `~/.claude/settings.json`의 `statusLine.command`를 `"~/.claude/statusline.sh"`로 지정합니다.
- **Windows:**
  `~/.claude/settings.json`의 `statusLine.command`에 아래처럼 `node` 실행 명령을 **슬래시(`/`) 구분 절대 경로**로 직접 지정합니다. (`<사용자명>`은 본인 Windows 계정명으로 바꿉니다.)
  ```json
  {
    "statusLine": {
      "type": "command",
      "command": "node C:/Users/<사용자명>/.claude/statusline.mjs",
      "padding": 0
    }
  }
  ```
  > **주의:** Windows에서도 Claude Code는 명령을 Git Bash로 실행하므로 `%USERPROFILE%` 같은 `cmd` 환경 변수는 확장되지 않아 상태 표시줄이 나타나지 않을 수 있습니다. 또한 JSON 안의 `\`는 `\\`로 이스케이프해야 하므로, 경로는 `/`로 적는 편이 안전합니다. Git Bash용 `statusline.sh`를 만들어 연결해도 됩니다.

> **적용 및 확인:** `settings.json`을 수정한 뒤에는 Claude Code를 재시작해야 반영됩니다. 상태 표시줄이 보이지 않으면 `echo '{}' | node ~/.claude/statusline.mjs`로 스크립트 단독 출력을 먼저 확인하세요.

#### 3) TUI에서 설정·비활성화하기 (`/statusline`)

- **대화형 설정:** `claude` 실행 상태에서 `/statusline`을 입력하면 원하는 정보를 설명해 자동으로 스크립트와 설정을 생성·수정할 수 있습니다.
- **비활성화 및 원복:** 커스텀 상태 표시줄을 끄고 싶다면 `~/.claude/settings.json`에서 `statusLine` 항목을 삭제하면 즉시 기본 상태로 돌아갑니다.

---

### 6. 설정 파일 및 공식 문서

- **설정 파일 경로:**
  - 사용자 전역: `~/.claude/settings.json`
  - 프로젝트 공유: `.claude/settings.json`
  - 프로젝트 개인(로컬): `.claude/settings.local.json`
- **공식 문서 참고:**
  - [Claude Code Setup & Installation](https://code.claude.com/docs/en/setup)
  - [Claude Code Permissions & Modes](https://code.claude.com/docs/en/permissions)
  - [Customize your status line](https://code.claude.com/docs/en/statusline)
  - [Claude Code Settings](https://code.claude.com/docs/en/settings)
