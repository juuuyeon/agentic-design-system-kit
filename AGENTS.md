# AGENTS — 진입점 (모든 AI 도구 공통)

> Codex·Cursor·기타 `.claude/`를 읽지 않는 도구는 여기서 시작하세요.
> (Claude Code는 `.claude/agents`·`.claude/skills`를 자동 로드합니다.)

## 이 레포는 무엇인가

디자인 시스템 작업을 자동화하는 **AI 에이전트 팀** 스타터 킷. 원칙: **판단=사람 · 실행=AI · 코드(Storybook)=SSOT**, 모든 변경 전 승인.

## 먼저 할 일

1. `config.example.md` → `config.md`로 복사 후 프로젝트 값 채우기 (경로·Storybook·Figma·토큰 정책).
2. 사용법: `docs/guide.md` · 환경: `docs/setup.md` · 개요: `docs/landing.html`.

## 에이전트 팀

**스킬(진입점)** — `.claude/skills/`
- `agentic-design-system` — 아이디어 → 화면(MVP)
- `ds-migrate` — 하드코딩/레거시 → 디자인 시스템 정합
- `component-improve` — 컴포넌트 코드 ↔ Figma 개선

**에이전트(일꾼)** — `.claude/agents/`
`prd-writer` · `platform-spec-auditor` · `migration-agent` · `api-integrator` · `dataviz-builder` · `figma-parity-guardian` · `handoff-agent` · `deploy-agent` · `ds-benchmark-researcher` · `decision-logger`

## 규칙

- `main`/기본 브랜치 직접 수정 금지 — 항상 브랜치 + PR.
- 토큰 매핑·정책 판단은 `config.md`의 `{{TOKEN_POLICY}}`와 실제 토큰 소스만 근거로.
- 모든 mutating 단계는 계획 제시 → 승인 후 실행.
