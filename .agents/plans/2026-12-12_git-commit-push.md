# Implementation Plan: Herdr 가이드 수정본 커밋 및 푸시

## Goal Description
수정 완료된 [2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md](file:///D:/dev/blog/moregorenine.github.io/_posts/2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md) 변경 사항을 `main` 브랜치에 커밋하고 원격 저장소(`origin/main`, `https://github.com/moregorenine/moregorenine.github.io.git`)로 푸시합니다.

---

## User Review Required

> [!WARNING]
> **원격 저장소(`origin/main`) 푸시 작업이 포함됩니다.**
> 푸시 시 GitHub Pages 배포 파이프라인이 트리거되어 실제 블로그에 반영됩니다.

---

## Open Questions

1. **추적되지 않은 `.agents/` 폴더 처리 방식**:
   현재 `git status`에 에이전트 계획·워크스루 문서가 담긴 `.agents/` 폴더가 untracked 상태로 남아 있습니다.
   - **권장안 (옵션 A)**: 블로그 포스트(`_posts/2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md`)만 선택 스테이징해 커밋·푸시하고, `.agents/`는 로컬 참조용으로만 유지합니다.
   - **옵션 B**: `.gitignore`에 `.agents/`를 추가해 함께 커밋·푸시합니다.
   - **옵션 C**: `.agents/` 폴더까지 모두 포함해 커밋·푸시합니다.

---

## Proposed Changes

### Git Commit & Push (`main` -> `origin/main`)

1. **스테이징 전 최종 확인**
   - `git diff _posts/2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md`로 변경 내역 재확인
2. **선택 스테이징 (`git add`)** *(권장안 A 기준)*
   ```bash
   git add _posts/2026-12-09-herdr-antigravity-claude-mcp-skills-guide.md
   ```
3. **커밋 (`git commit`)** — 저장소 기존 영문 커밋 컨벤션(`537acfc`, `684d7ef` 등)에 맞춘 메시지 사용:
   ```bash
   git commit -m "Add GitHub MCP server setup guide to Herdr MCP/skills guide"
   ```
4. **원격 푸시 (`git push`)**
   ```bash
   git push origin main
   ```

---

## Verification Plan

### Automated Verification
- 커밋 직후 `git show --stat` 및 `git log -n 2 --oneline`으로 커밋 대상 파일과 메시지 확인
- 푸시 직후 `git status` 및 `git branch -vv`로 `main`과 `origin/main` 동기화 여부 확인

### Manual Verification
- GitHub 저장소 Actions/Pages 빌드 상태 및 실제 블로그 포스트 반영 확인
