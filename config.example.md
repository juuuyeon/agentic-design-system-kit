# Config — Copy this file to `config.md` and fill in the values

Agents and skills reference these values. **Fill in just your project's values** and everything works as-is.
(For public distribution, `config.md` is excluded from commits via `.gitignore`.)

## Project

| Key | Description | Example |
|---|---|---|
| `{{PROJECT}}` | Project/product name | `Acme` |
| `{{ORG}}/{{REPO}}` | GitHub org/repo | `acme/design` |
| `{{UI_PACKAGE}}` | Component package name | `@acme/ui` |

## Paths (monorepo-relative)

| Key | Description | Example |
|---|---|---|
| `{{TOKENS_DIR}}` | Design token SSOT folder | `packages/tokens` |
| `{{TOKENS_FILE}}` | Token source file | `tokens.css` / `design-tokens.json` |
| `{{UI_COMPONENTS_DIR}}` | Component source folder | `packages/ui/src/components` |
| `{{PLATFORMS}}` | Platforms to keep in parity | `web, desktop, mobile` |

## Storybook (component SSOT · visual verification)

| Key | Description | Example |
|---|---|---|
| `{{STORYBOOK_URL}}` | Local Storybook address | `http://localhost:6006` |
| `{{STORYBOOK_CMD}}` | Run command | `pnpm storybook` |

## Figma (design parity — optional)

| Key | Description | Example |
|---|---|---|
| `{{FIGMA_DS_FILE}}` | Design system library file name | `Acme DS` |
| `{{FIGMA_DESIGN_FILE}}` | Screen design file name | `Acme App v2` |
| `{{FIGMA_DS_FILEKEY}}` | Design system library file key | `AbC123...` |
| `{{FIGMA_DESIGN_FILEKEY}}` | Screen design file key | `XyZ789...` |
| `{{BASE_BRANCH}}` | Base branch to branch work from | `develop` |

## Token Policy (your team's rules — free-form)

> `migration-agent` and `ds-benchmark-researcher` read this policy and block violations.
> **Document what your team has decided NOT to do here.** (e.g., "Main UI state colors are brand·danger·neutral only. success/warning colors unused.")

```
{{TOKEN_POLICY}}
```

---

> This kit is not tied to any specific company. Swap the placeholders above for your own values,
> and the agent team runs on top of your design system.
