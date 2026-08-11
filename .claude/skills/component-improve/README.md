# component-improve — Component Improvement Skill (team onboarding)

A delegated workflow that applies·improves one design-system component into Figma `{{FIGMA_DS_FILE}}` **precisely**, using code (**Storybook = SSOT**) as the basis. Start with `/component-improve <component name>`.

> **When to use** — when Figma looks different from Storybook · when reworking a specific component · when moving a new component into Figma · when checking cross-platform (web·desktop·mobile) mismatches.

## Usage

```
/component-improve Button
/component-improve Card
/component-improve Modal
```
With no argument (component name), it asks for the target first.

## Prerequisites (your local environment)

| Need | Check |
|---|---|
| Project repo | local clone |
| **Storybook running** | `{{STORYBOOK_URL}}` must be up for real-render cross-check |
| **Figma MCP** | edit access to {{FIGMA_DS_FILE}} (`{{FIGMA_DS_FILEKEY}}`) |
| **playwright MCP** | for capturing Storybook renders |
| **github MCP** | for filing tickets (issues) |
| Claude Code | to run the skill |

## Workflow (steps 0–11 · ⛔ = approval gate)

| # | Step | Gate |
|---|---|---|
| 0 | Confirm scope (source·story·Figma, 3 coordinates) | ⛔ |
| 1 | **3-platform current-state audit** (web·desktop·mobile) + auto mismatch detection — internal·free | — |
| 2 | External library benchmarking (Karrot·Wanted·Apple, etc.) | ⛔ spawn |
| 3 | Real Storybook render + current Figma capture | — |
| 4 | Synthesize improvements → **humans decide which specs to adopt** | ⛔ |
| 5 | Apply to Figma (approved items only) | after approval |
| 6 | Verify (1:1 with the real render) | — |
| 7 | (Optional) code improvement — branch from `{{BASE_BRANCH}}` | ⛔ |
| 8 | Doc updates (Documentation·Usage) | — |
| 9 | Automatic ticket filing (GitHub issue) | ⛔ |
| 10 | Designated-panel sharing | ⛔ |
| 11 | Summary report | — |

## Principles (hard rules)

- **Humans decide, agents execute** — which specs to apply is always the human's call. The AI only proposes options·trade-offs.
- **Code = SSOT** — Figma follows the code. The reverse is banned.
- **Branch-based** — never `main`/`dev`. Branch code changes from `{{BASE_BRANCH}}`.
- **Approval before every change·agent spawn·ticket·share.**
- **No arbitrary generation** — ground everything only in the source file + the real Storybook render.

## Troubleshooting

- **Custom font won't apply in Figma** — `use_figma` MCP runs in Figma's **server environment (Google Fonts only)** and can't load OS-installed/custom local fonts. Leave MCP output on Google Fonts and report "custom font not applied." A real custom font must be done **in desktop Figma**: per page, `Cmd+A` → swap the font to the custom font (or the Font Replacer plugin). Size·weight are preserved.
- **Real-render cross-check fails** — if Storybook (`{{STORYBOOK_URL}}`) isn't up, steps 3·6 aren't possible. Start it first.
- **Pre-commit hook (PATH) error on commit** — for commits that only change docs/skills, `git commit --no-verify`.

## Team sharing

This skill lives in the repo's `.claude/skills/`, so **cloning makes `/component-improve` available automatically**. For personal use, copy it to `~/.claude/skills/component-improve/`.

## Related agents

- **figma-parity-guardian** (`.claude/agents/`) — auto-reports what Figma needs updated on code changes (this skill's input).
- **ds-benchmark-researcher** (`.claude/agents/`) — external DS benchmarking → improvements·insights (owns step 2).
