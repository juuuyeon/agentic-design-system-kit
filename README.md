# Agentic Design System Kit

> An AI **agent team** for design-system work — new screens, migration, component sync, and handoff.
> **Humans decide, agents execute.** Clone it, fill in your project's values, and your whole team shares the same agents.

<p align="center">
  <img src="docs/landing-preview.png" width="820" alt="Agentic Design System Kit — overview" />
</p>

---

## Why

Running a design system is, in large part, **repetition** — drawing screens, converting hardcoded values into tokens, keeping components in sync between Figma and code, and writing the docs to hand off to engineering. This kit delegates that mechanical layer to a **team of role-specific AI agents**, so people can focus on *what to build and what to adopt*.

## Principles

1. **Humans decide, agents execute** — every change lands only after approval.
2. **Skills are buttons, agents are workers** — a human presses an entry point (a skill), and specialized agents collaborate behind it.
3. **Code is the single source of truth (SSOT)** — Storybook component code is the reference; Figma and other platforms follow it.

## What's inside

**3 skills** (`.claude/skills` — the entry points a human presses)

| Skill | What it does |
|---|---|
| `agentic-design-system` | Idea → PRD → screen (MVP) |
| `ds-migrate` | Legacy / hardcoded → design tokens & components |
| `component-improve` | Component code ↔ Figma parity & improvement |

**10 agents** (`.claude/agents` — the workers behind the skills)

`prd-writer` · `platform-spec-auditor` · `migration-agent` · `api-integrator` · `dataviz-builder` · `figma-parity-guardian` · `handoff-agent` · `deploy-agent` · `ds-benchmark-researcher` · `decision-logger`

**Docs** (`docs/`) — usage guide · setup · visual landing page.

## Quickstart

```bash
git clone https://github.com/{{ORG}}/agentic-design-system-kit.git
cd agentic-design-system-kit
cp config.example.md config.md   # fill in your project: paths, Storybook, Figma, token policy
```

- **Claude Code**: `.claude/agents` and `.claude/skills` load automatically on clone → just run `/ds-migrate`, etc.
- **Codex / other tools**: they don't read `.claude/`, so start from `AGENTS.md` + `docs/` for the same workflows.

> Full usage: [docs/guide.md](docs/guide.md) · Environment: [docs/setup.md](docs/setup.md) · Overview: [docs/landing.html](docs/landing.html) (open in a browser).

## Adapt to your stack

This kit is not tied to any company or tool. Replace the placeholders in [config.example.md](config.example.md) (`{{PROJECT}}`, `{{TOKENS_DIR}}`, `{{FIGMA_DS_FILEKEY}}`, `{{TOKEN_POLICY}}`, …) with your own values. Feel free to tune the agent prompts for your framework (React, Vue, …) or design tool.

## Principle in one line

> Once execution gets cheap, what stays valuable is **judgment** — deciding what to do, and why. Write those decisions down, and the agents will enforce them for you.

## License

MIT — see [LICENSE](LICENSE). Use it, change it, share it.
