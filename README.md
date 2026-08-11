# Agentic Design System Kit

> An AI **agent team** for design-system work — new screens, migration, component sync, and handoff.
> Humans decide, agents execute. Clone it, fill in your project's values, and your team shares the same agents.

**한국어**: 디자인 시스템 작업(신규 화면·마이그레이션·컴포넌트 개선·핸드오프)을 자동화하는 **AI 에이전트 팀** 스타터 킷. **판단은 사람, 실행은 AI.** 클론 후 당신 프로젝트 값만 채우면 팀 전체가 같은 에이전트를 씁니다.

---

## 왜 (Why)

디자인 시스템 운영은 상당 부분이 **반복**이다 — 화면을 그리고, 하드코딩을 토큰으로 정리하고, 컴포넌트를 Figma·코드 양쪽에 맞추고, 개발에 넘길 문서를 쓴다. 이 기계적인 부분을 **역할별 AI 에이전트 팀**에 위임하고, 사람은 *무엇을 만들지·채택할지* 판단에 집중한다.

## 원칙 (Principles)

1. **판단은 사람, 실행은 AI** — 모든 변경은 승인 뒤에만 반영.
2. **스킬 = 버튼, 에이전트 = 일꾼** — 사람이 진입점(스킬)을 누르면, 뒤에서 전문 에이전트들이 협업.
3. **코드가 단일 진실(SSOT)** — Storybook 컴포넌트 코드를 기준으로 Figma·타 플랫폼이 따라온다.

## 구성 (What's inside)

**스킬 3종** (`.claude/skills` — 사람이 누르는 진입점)

| 스킬 | 하는 일 |
|---|---|
| `agentic-design-system` | 아이디어 → PRD → 화면(MVP)까지 |
| `ds-migrate` | 레거시/하드코딩 → 디자인 토큰·컴포넌트 정합 |
| `component-improve` | 컴포넌트 코드 ↔ Figma 정합·개선 |

**에이전트 10종** (`.claude/agents` — 역할별 일꾼)

`prd-writer` · `platform-spec-auditor` · `migration-agent` · `api-integrator` · `dataviz-builder` · `figma-parity-guardian` · `handoff-agent` · `deploy-agent` · `ds-benchmark-researcher` · `decision-logger`

**문서** (`docs/`) — 사용 가이드 · 셋업 · 비주얼 랜딩.

## 빠른 시작 (Quickstart)

```bash
git clone https://github.com/{{ORG}}/agentic-design-system-kit.git
cd agentic-design-system-kit
cp config.example.md config.md   # 당신 프로젝트 값 채우기 (경로·Storybook·Figma·토큰 정책)
```

- **Claude Code**: 클론하면 `.claude/agents`·`.claude/skills`가 자동 로드 → `/ds-migrate` 등 사용.
- **Codex·기타 툴**: `.claude/`를 안 읽으므로 `AGENTS.md` + `docs/`로 동일 워크플로우 파악.

> 자세한 사용법은 [docs/guide.md](docs/guide.md), 환경은 [docs/setup.md](docs/setup.md), 개요는 [docs/landing.html](docs/landing.html)(브라우저로 열기).

## 커스터마이즈 (Adapt to your stack)

이 킷은 특정 회사·도구에 종속되지 않습니다. [config.example.md](config.example.md)의 placeholder(`{{PROJECT}}`, `{{TOKENS_DIR}}`, `{{FIGMA_DS_FILEKEY}}`, `{{TOKEN_POLICY}}` 등)만 당신 값으로 바꾸면 됩니다. 특정 프레임워크(React·Vue 등)나 디자인 툴에 맞게 에이전트 프롬프트를 손봐도 좋습니다.

## 라이선스

MIT — [LICENSE](LICENSE) 참고. 자유롭게 쓰고, 고치고, 공유하세요.
