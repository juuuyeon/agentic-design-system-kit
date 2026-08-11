# component-improve — 컴포넌트 개선 스킬 (팀 온보딩)

코드(**Storybook = SSOT**)를 기준으로 디자인 시스템 컴포넌트 하나를 Figma `{{FIGMA_DS_FILE}}`에 **정확히** 반영·개선하는 위임 워크플로우. `/component-improve <컴포넌트명>`으로 시작한다.

> **언제 쓰나** — Figma가 Storybook과 달라 보일 때 · 특정 컴포넌트를 손볼 때 · 새 컴포넌트를 Figma로 옮길 때 · 플랫폼(web·desktop·mobile) 간 불일치를 점검할 때.

## 사용법

```
/component-improve Button
/component-improve Card
/component-improve Modal
```
인자(컴포넌트명)가 없으면 대상을 먼저 물어본다.

## 전제조건 (각자 로컬 환경)

| 필요 | 확인 |
|---|---|
| 프로젝트 레포 | 로컬 클론 |
| **Storybook 실행** | `{{STORYBOOK_URL}}` 떠 있어야 실제 렌더 대조 가능 |
| **Figma MCP** | {{FIGMA_DS_FILE}}(`{{FIGMA_DS_FILEKEY}}`) 편집 권한 |
| **playwright MCP** | Storybook 렌더 캡처용 |
| **github MCP** | 티켓(이슈) 발급용 |
| Claude Code | 스킬 실행 |

## 워크플로우 (0~11단계 · ⛔ = 승인 게이트)

| # | 단계 | 게이트 |
|---|---|---|
| 0 | 스코프 확정 (소스·스토리·Figma 3좌표) | ⛔ |
| 1 | **3플랫폼 현행 파악**(web·desktop·mobile) + 불일치 자동검출 — 내부·무료 | — |
| 2 | 외부 라이브러리 벤치마킹 (당근·원티드·Apple 등) | ⛔ 스폰 |
| 3 | 실제 Storybook 렌더 + 현재 Figma 캡처 | — |
| 4 | 개선안 종합 → **채택 스펙은 사람이 판단** | ⛔ |
| 5 | Figma 반영 (승인 항목만) | 승인 후 |
| 6 | 검증 (실제 렌더와 1:1) | — |
| 7 | (선택) 코드 개선 — `{{BASE_BRANCH}}` 분기 | ⛔ |
| 8 | 문서 갱신 (Documentation·Usage) | — |
| 9 | 티켓 자동 발급 (GitHub 이슈) | ⛔ |
| 10 | 지정 패널 공유 | ⛔ |
| 11 | 요약 리포트 | — |

## 원칙 (하드룰)

- **판단 = 사람, 실행 = AI** — 반영할 스펙은 반드시 사람이 결정. AI는 옵션·트레이드오프 제안만.
- **코드 = SSOT** — Figma는 코드를 따라간다. 반대 방향 금지.
- **브랜치 기반** — `main`/`dev` 절대 금지. 코드 변경은 `{{BASE_BRANCH}}`에서 분기.
- **모든 변경·에이전트 스폰·티켓·공유 전 승인.**
- **임의 생성 금지** — 소스 파일 + 실제 Storybook 렌더만 근거로.

## 트러블슈팅

- **커스텀 폰트가 Figma에 안 먹음** — `use_figma` MCP는 Figma **서버 환경(Google Fonts 전용)**에서 실행돼 OS 설치/커스텀 로컬 폰트를 로드하지 못한다. MCP 작업물은 Google Fonts로 두고 "커스텀 폰트 미반영"을 리포트한다. 진짜 커스텀 폰트는 **데스크탑 Figma에서** 페이지별 `Cmd+A` → 폰트를 커스텀 폰트로 교체(또는 Font Replacer 플러그인). 사이즈·굵기는 유지된다.
- **실제 렌더 대조 실패** — Storybook(`{{STORYBOOK_URL}}`)이 안 켜져 있으면 3·6단계 불가. 먼저 실행.
- **커밋 시 pre-commit 훅(PATH) 오류** — 문서/스킬만 바꾼 커밋이면 `git commit --no-verify`.

## 팀 공유

이 스킬은 레포 `.claude/skills/`에 있어 **클론하면 자동으로 `/component-improve` 사용 가능**하다. 개인용으로 쓰려면 `~/.claude/skills/component-improve/`에 복사.

## 관련 에이전트

- **figma-parity-guardian** (`.claude/agents/`) — 코드 변경 시 Figma 갱신 필요분 자동 리포트 (이 스킬의 입력).
- **ds-benchmark-researcher** (`.claude/agents/`) — 외부 DS 벤치마킹 → 개선점·인사이트 (2단계 담당).
