# Design System Agent Team — Setup

The environment needed to actually run the agent team (`.claude/agents`·`.claude/skills`) and its workflows. These are the common prerequisites regardless of tool (Claude Code, Codex, etc.). Fill in the `{{...}}` values below in `config.md` (copied from `config.example.md`).

## 1. Repository

- monorepo `github.com/{{ORG}}/{{REPO}}` (pnpm workspace)
- Install: `pnpm install` from the root

## 2. Storybook (component SSOT · visual verification)

- Run: `{{STORYBOOK_CMD}}` → `{{STORYBOOK_URL}}`
- Index `/index.json` · render `/iframe.html?id=<story-id>&viewMode=story`
- The verification steps of `component-improve` and `ds-migrate` require Storybook (`{{STORYBOOK_URL}}`) to be running so real renders can be compared.

## 3. Figma (design parity)

- **{{FIGMA_DS_FILE}}** (DS library) — fileKey `{{FIGMA_DS_FILEKEY}}`
- **Screen design file** — fileKey `{{FIGMA_DESIGN_FILEKEY}}`
- A Figma MCP server connection is required. `figma-parity-guardian` = read-only, `component-improve` = edit access to `{{FIGMA_DS_FILE}}`.

## 4. Token SSOT (3 manually synced files — update together)

- `{{TOKENS_DIR}}/design-tokens.json` (JSON source + token policy)
- `{{TOKENS_DIR}}/tokens.css` (CSS variables, light/dark)
- `{{TOKENS_DIR}}/tailwind.tokens.cjs` (Tailwind binding)
- **Token policy**: state colors and exception rules your team has decided on are documented in config.md `{{TOKEN_POLICY}}`. (e.g., restrict main UI state colors to a specific palette and intentionally exclude the rest.) `migration-agent` and `ds-benchmark-researcher` read this policy and block violations.

## 5. Working base branch

- All work branches from `{{BASE_BRANCH}}`, and merges back into `{{BASE_BRANCH}}` too.
- **Do not edit `main`/the default branch directly** — always branch + PR.

## 6. Entry Points by Tool

- **Claude Code**: on clone, `.claude/agents`·`.claude/skills` auto-load → use `/ds-migrate`·`/component-improve`, etc. right away.
- **Codex / other tools**: they don't read `.claude/` → use the root `AGENTS.md` + this doc + `guide.md` to understand the workflow and perform it equivalently.
