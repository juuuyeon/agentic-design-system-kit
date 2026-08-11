# AGENTS — Entry Point (common to all AI tools)

> Codex, Cursor, and other tools that don't read `.claude/` should start here.
> (Claude Code auto-loads `.claude/agents`·`.claude/skills`.)

## What This Repo Is

A starter kit for an **AI agent team** that automates design system work. Principles: **humans decide · agents execute · code (Storybook) = SSOT**, with approval before every change.

## First Steps

1. Copy `config.example.md` → `config.md` and fill in your project values (paths, Storybook, Figma, token policy).
2. Usage: `docs/guide.md` · environment: `docs/setup.md` · overview: `docs/landing.html`.

## The Agent Team

**Skills (entry points)** — `.claude/skills/`
- `agentic-design-system` — idea → screen (MVP)
- `ds-migrate` — hardcoded/legacy → design system parity
- `component-improve` — component code ↔ Figma improvement

**Agents (workers)** — `.claude/agents/`
`prd-writer` · `platform-spec-auditor` · `migration-agent` · `api-integrator` · `dataviz-builder` · `figma-parity-guardian` · `handoff-agent` · `deploy-agent` · `ds-benchmark-researcher` · `decision-logger`

## Rules

- No direct edits to `main`/the default branch — always branch + PR.
- Base token mapping and policy decisions only on `config.md`'s `{{TOKEN_POLICY}}` and the actual token source.
- Every mutating step: present a plan → execute only after approval.
