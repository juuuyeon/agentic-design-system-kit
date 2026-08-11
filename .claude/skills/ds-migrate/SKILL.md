---
name: ds-migrate
description: A human-initiated workflow that scans legacy code (web·desktop·mobile, {{UI_PACKAGE}}) and batch-converts hardcoded styles (px·hex·rem·inline style·magic numbers) into token-file tokens, and ad-hoc markup (hand-rolled button·card·modal) into DS components. Orchestrates migration-agent; auto-applies only safe items after approval and reports ambiguous ones (people decide), no main/dev, branch+PR, an approval gate at every step. Triggers — design system migration, legacy component auto-conversion, hardcoded→tokens, non-DS markup→DS components, ds-migrate, /ds-migrate.
---

# DS Migrate — Design System Migration Workflow

Batch-convert legacy screens·components into the design system, treating **code (DS tokens·components) as the single source of truth (SSOT)**. The orchestrator (Claude) drives `migration-agent` to scan·map targets, **auto-applies only safe, certain conversions after approval**, and **reports ambiguous·risky ones to a human**. Principle: **humans decide, agents execute**; approval before every mutating step.

> **Sister skills**: `component-improve` = brings *one component* into parity, code→Figma. `agentic-design-system` = *new* build from idea→MVP. This skill = converts *many legacy items* to the DS (CASE 02). All three share `figma-parity-guardian`·`handoff-agent`.

## 🔒 Absolute rules (safeguards)

1. **Approval gate** — ⛔ steps run only after you show the plan and get approval ("proceed"). No code changes without approval.
2. **Code is the SSOT · tokens only from real values** — token mapping is grounded **only in the actual values in the token file** under `{{TOKENS_DIR}}`. No guessing·approximation (no "roughly --color-primary").
3. **Only safe items auto, ambiguous items reported** — 1:1 mapping·clear context·no regression risk = auto (after approval). Multiple interpretations·layout impact·protected-path related = 🚨 report for human judgment.
4. **Branch** — never `main`/`dev`. For `{{UI_PACKAGE}}`·Storybook, branch from `{{BASE_BRANCH}}` (CLAUDE.md); for other app code, branch `feature/migration-<target>` from the agreed base.
5. **File-by-file batching** — don't change everything at once. Per file (or smaller unit): scan→map→approve→apply→verify.
6. **No regressions** — after applying, `build`·Storybook·`lint`·`typecheck`·related tests must pass. Don't wave off visual·behavioral regressions as "close enough."

## Input

- `/ds-migrate <path>` — target file or directory (e.g. `web/src/features/invite`, `{{UI_COMPONENTS_DIR}}/Foo.tsx`).
- With no argument, first ask "Which file/directory should I migrate?"

## Workflow

### 0. Confirm scope ⛔
- Confirm and report the target **path**, **scope** (hardcoding only / markup only / everything), and **base branch** (rule 4).
- If the target includes a **protected path** (critical path — high-regression-risk paths like realtime/payments/auth), warn and confirm whether to also apply the team's protected-path policy procedure.

### 1. Scan (migration-agent — internal, free)
- Spawn `migration-agent` via Task: *"Scan target `<path>` for ① hardcoding (px·hex·rem·inline style·magic numbers) ② non-DS markup (hand-rolled button·div cards·modals) ③ deprecated tokens/variants, and return a **mapping table grounded in the token file's actual values** plus a **safe/risky split**. No code changes — scan·map only."*
- (optional) If cross-platform impact is a concern, run `platform-spec-auditor` alongside to also check web/desktop/mobile parity.

### 2. Review mapping table + human judgment ⛔
- Report migration-agent's **mapping table** (found pattern → DS replacement → rationale → safety level) and stats (N files·N hardcoded·N non-DS·N deprecated) to the user.
- **🔒 Humans decide adoption** — the AI only presents the safe/risky classification and trade-offs. The user picks which items to apply. Markup conversions (layout impact) in particular always require human approval.
- Only the approved **safe-item list** moves to the next step.

### 3. Branch + batch-apply safe items ⛔
- Create the branch per rule 4 (`git switch -c feature/migration-<target> <base>`).
- Apply approved items **file by file**, **showing each file's diff first**. (migration-agent proposes a patch → the orchestrator applies it via Edit, or migration-agent writes directly.)
- When a file is done, verify via step 4, then the next file. On failure, roll back·re-review.

### 4. Verify (block regressions)
- Run `pnpm build` (or the target app's build) · Storybook render (`{{STORYBOOK_URL}}`, when targeting {{UI_PACKAGE}}) · `lint` · `typecheck` · related tests.
- If there's visual impact, compare before/after captures (playwright). For protected paths, smoke test + version/release procedure.
- Only on pass, move to the next file/commit.

### 5. Risky-item report (🚨 manual review)
- List the **ambiguous·risky items** not auto-applied, with rationale (why human judgment is needed). As the user decides each, repeat steps 2–4.

### 6. Figma parity (figma-parity-guardian)
- If token·component usage changed, use `figma-parity-guardian` to report **what needs updating in {{FIGMA_DS_FILE}}** (variables·components·pages) as P0/P1/P2. (If actual Figma changes are needed, continue with `component-improve`.)

### 7. Handoff ⛔
- Commit the branch → present a **PR draft** (change summary·rationale·before/after·affected platforms·verification results), get approval → push. **No direct merge to main/dev** (developers review·merge).
- (optional) Use `handoff-agent` for GitHub tickets·designated-panel announcements (each after draft approval).
- Submit a **summary report**: target · adopted specs (human-decided) · applied files·count · 🚨 manual remainder · verification results · PR link.

## Configuration / reference

- **Token SSOT**: the token file under `{{TOKENS_DIR}}`. For token policy, see the team token policy (`{{TOKEN_POLICY}}` in config.md). DS components: `{{UI_COMPONENTS_DIR}}`.
- **Branch rules**: no main/dev. {{UI_PACKAGE}}·Storybook = `{{BASE_BRANCH}}` base (CLAUDE.md). App code = agreed base + `feature/migration-*`.
- **Protected-path (CP) protection**: for protected paths like realtime/payments/auth, follow the team's protected-path policy document.
- **Commit**: if the pre-commit hook fails on a PATH issue, use `--no-verify` for doc/low-risk changes (but do the verification yourself via step 4 above). End the message with `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`.
- **Core workers**: `migration-agent` (scan·map·convert) · `platform-spec-auditor` (cross-platform impact) · `figma-parity-guardian` (what Figma needs updated) · `handoff-agent` (tickets·panel).

## Anti-patterns
- ❌ Mass-applying without approval  ❌ Guessing values not in the token file  ❌ Arbitrarily converting ambiguous markup
- ❌ Skipping per-file verification (applying everything at once)  ❌ Ignoring visual/behavioral regressions  ❌ Touching main/dev
- ❌ Not consulting the protected-path policy when changing a protected path  ❌ Declaring something "safe" without human judgment
