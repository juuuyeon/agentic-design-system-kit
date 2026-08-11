# 디자인 시스템 에이전트 팀 — 셋업

에이전트 팀(`.claude/agents`·`.claude/skills`)과 워크플로우를 실제로 돌리는 데 필요한 환경. 툴(Claude Code·Codex 등) 무관 공통 전제. 아래 `{{...}}` 값은 `config.md`(← `config.example.md` 복사)에 채운다.

## 1. 저장소

- monorepo `github.com/{{ORG}}/{{REPO}}` (pnpm workspace)
- 설치: 루트에서 `pnpm install`

## 2. Storybook (컴포넌트 SSOT · 시각 검증)

- 실행: `{{STORYBOOK_CMD}}` → `{{STORYBOOK_URL}}`
- 인덱스 `/index.json` · 렌더 `/iframe.html?id=<story-id>&viewMode=story`
- `component-improve`·`ds-migrate`의 검증 단계는 Storybook(`{{STORYBOOK_URL}}`)이 떠 있어야 실제 렌더 대조가 가능하다.

## 3. Figma (디자인 정합)

- **{{FIGMA_DS_FILE}}** (DS 라이브러리) — fileKey `{{FIGMA_DS_FILEKEY}}`
- **화면 디자인 파일** — fileKey `{{FIGMA_DESIGN_FILEKEY}}`
- Figma MCP 서버 연결 필요. `figma-parity-guardian`=읽기 전용, `component-improve`=`{{FIGMA_DS_FILE}}` 편집 권한.

## 4. 토큰 SSOT (수기 동기 3파일 — 함께 갱신)

- `{{TOKENS_DIR}}/design-tokens.json` (JSON 원본 + 토큰 정책)
- `{{TOKENS_DIR}}/tokens.css` (CSS 변수, light/dark)
- `{{TOKENS_DIR}}/tailwind.tokens.cjs` (Tailwind 바인딩)
- **토큰 정책**: 팀이 정한 상태색·예외 규칙은 config.md `{{TOKEN_POLICY}}`에 명문화한다. (예: 메인 UI 상태색을 특정 팔레트로 제한하고 나머지는 의도적으로 제외.) `migration-agent`·`ds-benchmark-researcher`가 이 정책을 읽고 위반을 차단한다.

## 5. 작업 base 브랜치

- 모든 작업은 `{{BASE_BRANCH}}`에서 분기하고, 최종 병합 대상도 `{{BASE_BRANCH}}`다.
- `main`/기본 브랜치는 **직접 수정하지 않는다** — 항상 브랜치 + PR.

## 6. 툴별 진입

- **Claude Code**: 클론 즉시 `.claude/agents`·`.claude/skills` 자동 로드 → `/ds-migrate`·`/component-improve` 등 바로 사용.
- **Codex·기타 툴**: `.claude/`를 읽지 않음 → root `AGENTS.md` + 이 문서 + `guide.md`로 워크플로우를 파악해 동등하게 수행.
