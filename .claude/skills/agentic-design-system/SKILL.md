---
name: agentic-design-system
description: A skill that runs a multi-display (web·app·responsive mobile·watch) design system as a single AI-readable source of truth (CLAUDE.md harness + tokens.json + component library) to automate idea→MVP. Executes the 7-stage idea→PRD→Figma→Claude Code→API integration→D3·Three.js→MVP deploy flow through a 10-role agent pipeline (PRD·Audit·System·Harness·Build·API·Viz·Handoff·QA·Deploy). Humans decide, agents execute; approval before every change. Triggers — design system, new screen/component creation, token-change impact scope, Figma MCP→code, API integration·data visualization·deploy, design handoff·QA·parity verification, DS migration, multi-display UI, CLAUDE.md design harness, idea→MVP build.
---

# Agentic Design System Workflow

A skill that runs your project's multi-display design system as a **single source of truth that AI reads and generates from**, automating handoff and maintenance. It ports the agentic design system methodology into your project context, organized as an **agent pipeline**.

> **Sister skill**: `component-improve` = keeps *existing* components in parity, code→Figma (operations). This skill = **new build** from idea→MVP. The overlapping Handoff·QA·parity watch share the same agents.

## When to use
- When **creating/editing new screens or components** against the design system
- When changing a token and assessing its **impact scope**, or batch-updating multi-display screens
- When **handing off** a Figma mockup to code or auto-generating spec docs
- When running design **parity/accessibility QA**
- When consolidating the Storybook/Figma library into a **single token source**

## 🔒 Absolute rules (safeguards)
1. **Approval gate** — show the plan and get approval before every mutating step or agent spawn.
2. **System First** — set up the design structure before the tools. These three files must always be alive:
   - `tokens.json` — single token source (including per-display layering)
   - `CLAUDE.md` — design harness (decision rules). See the `references/CLAUDE.md` template.
   - Component library — Storybook + Figma library (cross-referenced via Figma MCP)
3. **Humans decide, agents execute** — what to build/adopt is the human's call. Agents spec, implement, verify.
4. **Done only after self-verification passes** — zero hardcoded tokens · 100% component-variant mapping.
5. **Read `CLAUDE.md` first, before any work.**

## Workflow (idea → MVP)
```
Idea → PRD → Figma (mockups·system) → Claude Code (components·frontend)
     → API integration → data visualization → MVP deploy (Next.js/Vercel)
```

## Agent team execution procedure (idea→MVP 10-role pipeline)

"Complete idea to MVP as one continuous workflow" (idea→PRD→Figma→Claude Code→API integration→D3·Three.js→MVP deploy) — the 7 stages mapped to team members. Each role starts as a sequential call, and the most repetitive ones get promoted to automation first. **★ = has a dedicated agent file (`.claude/agents/`)** → invoke via Task/agent.

| # | Role | 7 stages | Task | Dedicated agent |
|---|---|---|---|---|
| **1** | **PRD/planning** | 2 PRD | Turn the idea into a PRD the AI won't misread (states·edge cases·acceptance criteria·out-of-scope·per-display). Humans decide | ★ `prd-writer` |
| **2** | **Current-state audit / Audit** | (before 3) | Extract current web·desktop·mobile specs → unified matrix + **automatic mismatch detection** | ★ `platform-spec-auditor` |
| **3** | **System** | 3 Figma | Consolidate color/spacing/radius/typography into a single `tokens.json`. Per-display token layers. Codify component variants | — (orchestrator) |
| **4** | **Harness** | 3 Figma | Encode and tighten allowed components·banned patterns·tokens·per-display rules in `CLAUDE.md` (iterative eval loop) | — |
| **5** | **Build** | 4 Claude Code | Read `CLAUDE.md` and generate Next.js code, **reusing existing components first**. Tokens only. One token change → batch-update all displays | — |
| **6** | **API integration** | 5 API | Wire the built UI to the real project API (fetch/mutation·loading/error/empty). No contract → mockup + questions report | ★ `api-integrator` |
| **7** | **Data visualization** | 6 D3·Three.js | Build D3/Three.js visualizations·interactions (honoring DS tokens·color conventions·a11y·motion) | ★ `dataviz-builder` |
| **8** | **Handoff** | 7 pre-deploy | Auto-generate props tables·usage guides·Storybook stories + Figma cross-check + **GitHub tickets·designated-panel announcement** (after approval) | ★ `handoff-agent` |
| **9** | **QA / parity** | 7 pre-deploy | Auto-detect hardcoded tokens·missing components·accessibility issues + on code change, **continuously watch what Figma needs updated** | ★ `figma-parity-guardian` |
| **10** | **Deploy** | 7 MVP deploy | After QA passes and approval, preview-deploy the Next.js MVP (Vercel, etc.) and return the URL | ★ `deploy-agent` |

### Cross-cutting agents — invoked outside the pipeline as needed
- ★ **`ds-benchmark-researcher`** — benchmark external DSs (Karrot·Wanted·Apple, etc.) → improvements·insights (humans decide adoption).
- ★ **`migration-agent`** — scan legacy → convert hardcoded→tokens·non-DS markup→DS components (safe items auto, ambiguous items reported). Owns the **DS migration case**.
- ★ **`decision-logger`** — capture design decisions as assets: "what·why·alternatives·impact·decider·date".

### The three cases covered
- **CASE 01 New page publishing** (code-gen from CLAUDE.md rules) → roles 1·3·4·5
- **CASE 02 DS migration·legacy auto-conversion** → `migration-agent` + `platform-spec-auditor`
- **CASE 03 Component doc auto-generation** (props·usage guide) → `handoff-agent` (+ `component-improve` Phase 8)

## Target state (one-sentence execution)
> "Make an error screen against our design system" → load `CLAUDE.md` → use the needed components (Textarea/Button, etc.) → apply layout tokens → parity maintained automatically → verify (0 hardcoded, 100% variant mapping) → handoff docs·ticket included.

## Reference files
- `references/CLAUDE.md` — a design harness template you can drop at the project root. Fill in component names·variants·token names to match your real library.
- `references/workflow.md` — curriculum·workflow team-onboarding doc.

## Prerequisites
Figma (Dev Mode + MCP) · Claude/Claude Code · Storybook (already have) · Next.js · (optional) Vercel. Basic Figma experience required, coding knowledge not (Git = "design version control").
