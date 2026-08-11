# Agentic Design System Workflow

> A team-standard workflow for building **handoff and maintenance automation** with a design system that AI reads and generates from.
> This document adapts the agentic design system methodology to your project context.

---

## 0. Our product and goal (project context)

| Item | Detail |
| --- | --- |
| Product | **{{PROJECT}}** — a multi-display product |
| Goal | Make our existing **multi-display design system** (web · app · responsive mobile · watch, etc.) easier to **hand off** and to **automate maintenance** |
| Existing assets | **Storybook** form + **Figma library** form (being extracted via Figma MCP) |
| Tech stack | **Next.js** |
| Core shift | "a designer drawing static screens" → "an **AX Product Builder** who ships working products" |

The core principle is **System First — set up the design structure before the tools**. AI tools change, but the design structure — "a standard AI can read" — does not.

---

## 1. Why it's needed — the problem we solve

The more displays you run, the bigger the following repetition grows.

- **No single source of truth**: components/colors differ slightly per screen·display, so you check which is latest every time.
- **Subtle mockup-vs-implementation drift**: spacing·radius·color differ slightly between mockup and code.
- **Fear of token changes**: change one token and you don't know how far it reaches, so you open screens one by one.
- **No behavior standard**: expected interaction differs from implementation, so you ping-pong re-explaining intent.
- **Vibe-coding inconsistency**: with no standard, even the AI produces different results each time.

**Solution**: set up a single source of truth the AI reads directly (design harness = `CLAUDE.md` + tokens + components), and the repetition above is replaced by rule-violation checks, cutting lead time sharply. (Typical effect: greatly shortens lead time for new-page publishing·component migration, and component docs are auto-generated from code.)

---

## 2. Full workflow — from idea to MVP

From planning to deploy, the designer completes it directly as one continuous workflow. That whole process becomes your **AX portfolio** as-is.

```
1. Idea
2. PRD (requirements definition)
3. Figma (mockups · design system)
4. Claude Code (component · frontend generation)
5. API integration
6. D3 · Three.js (data visualization · interaction)
7. MVP deploy (Next.js → Vercel, etc.)
```

Each stage is backed by the eight capability parts below.

---

## 3. The eight capability parts (methodology)

### PART 1 — AI Native Design: from designer to AX Product Builder
- **Goal**: understand how the designer's role shifts in the AI era and define AX Product Builder as a new edge.
- **Key content**: the person who draws components vs. the one who designs the system / understanding structures that "put AI to work" / dissecting lead-time-reduction cases / the principles of AI-readable structure.
- **Project application**: re-view our multi-display assets from the perspective of "AI as a new user."
- **Deliverable**: an AX capability roadmap (career·team baseline).

### PART 2 — Builder environment setup (for no-code backgrounds)
- **Goal**: complete a Claude Code runtime environment in a designer's language, no coding experience needed.
- **Key content**: minimal dev concepts / Git = design version control (history·branches, Figma-like) / Claude Code onboarding / **connecting Figma MCP** (the pipe that turns mockups into code) / spin up a screen with one prompt line.
- **Project application**: connect the library already being extracted via Figma MCP to Claude Code, and set up a Next.js project + Storybook as the builder environment.
- **Deliverable**: a builder environment with Claude Code × Figma MCP fully connected.

### PART 3 — Faster prototyping
- **Goal**: instantly visualize a plan with Claude Code and internalize a "build fast, be wrong fast" validation cycle.
- **Key content**: writing requirements (PRD) the AI won't misread / refinement matters more than generation (draft → UX-improvement loop) / a screen draft in 30 minutes.
- **Project application**: turn a new workspace feature screen into a 30-minute prototype v0.
- **Deliverable**: a working prototype v0.

### PART 4 — Building the agentic design system (AI-readable tokens·components)
- **Goal**: build a system that gets read and generated from, for the design system's new user, "AI."
- **Key content**: designing design tokens + turning existing Figma into assets / building components with Claude Code (variants as code) / a component library the AI reuses once you build it.
- **Project application**: consolidate Storybook + the Figma library into a **single token source (tokens.json)** and define **per-display token layers** for web·app·responsive mobile·watch, etc. (e.g. `--space-*`, `--radius-*`, `--color-*` + display scope)
- **Deliverable**: design system V1 that the AI reads and generates from directly.

### PART 5 — Design harness (`CLAUDE.md`)
- **Goal**: complete a design harness that controls the consistency of AI output through **rules**, not prompts.
- **Key content**: why AI output differs every time (the limits of prompt-centric work) / how to design a rulebook that governs decisions / tightening rules through an iterative eval loop / before-and-after comparison of applying the harness.
- **Project application**: spell out allowed components·banned patterns, spacing·grid rules, no-hardcoding, CSS-variable reference paths, and **per-display rules** in `CLAUDE.md`. (see `references/design-harness.md` in this set)
- **Deliverable**: the design harness `CLAUDE.md` — the team's AI standard rulebook.

### PART 6 — Design automation in practice (zero repetitive work)
- **Goal**: automate repetitive work on top of the harness and build a system where the AI even generates edge cases.
- **Key content**: batch-edit every screen from one token / new-page publishing (generation from harness rules) / docs that write themselves / your own agentic automation workflow.
- **Project application**: on a token change, an **automatic impact-scope report** + batch-update of multi-display screens, and auto-generation of an edge-case mockup set (error/empty states, etc.).
- **Deliverable**: an edge-case mockup set + an auto-generation system.

### PART 7 — Handoff automation (fewer dev ping-pongs)
- **Goal**: build an automatic design→dev handoff system where "how many px is this padding?" disappears.
- **Key content**: a structure where developers' repeated questions vanish / automatic design-spec documentation / code generation + designer review (quality gate) / an automatic handoff pipeline.
- **Project application**: Figma MCP answers the spec, and component code + props table + usage guide are auto-generated as Storybook docs. **This is the core deliverable of this workflow's primary goal (handoff automation).**
- **Deliverable**: a spec doc handed straight to developers + component code.

### PART 8 — AI QA agent + MVP deploy
- **Goal**: build a system that hands even QA to the AI, and ship a working MVP to the world.
- **Key content**: QA agent (auto-detect token mismatches·missing components) / accessibility QA automation + report + auto-fix / MVP deploy / final AX portfolio.
- **Project application**: a design-parity verification agent (0 hardcoded tokens, 100% component-variant mapping, accessibility state definitions) + Next.js MVP deploy.
- **Deliverable**: a deployed MVP + an AI QA report.

---

## 4. Agent team composition (role division)

The recommended roles when running this workflow as an "agent team." Each role maps to a step defined in this set's skill (`SKILL.md`).

| Agent | Part | What it does | Main input → output |
| --- | --- | --- | --- |
| **System Agent** | 4 | Consolidate tokens·components into a single source | Figma/Storybook → `tokens.json`, component library |
| **Harness Agent** | 5 | Maintain·update the rulebook | system change → `CLAUDE.md` update |
| **Build Agent** | 3·6 | Generate screens·components | PRD + `CLAUDE.md` → Next.js code |
| **Handoff Agent** | 7 | Automate spec docs·props tables | component code → Storybook docs |
| **QA Agent** | 8 | Verify parity·accessibility | generated code → QA report (0 hardcoded, 100% variant mapping) |
| **Deploy Agent** | 8 | Deploy the MVP | verified code → Vercel deploy |

> In practice you start with one person calling the agents sequentially, and once it stabilizes you promote the most repetitive roles like QA·Handoff to an automatic pipeline first.

---

## 5. The "one sentence is enough" target state

> "Make an error screen against our design system" — one sentence, and:
> ① use the needed components (Textarea, Button, etc.) → ② apply design-system layout tokens → ③ parity maintained automatically → ④ verify (0 hardcoded tokens, 100% component-variant mapping).

To reach this state, these three files must always be alive.

1. **`tokens.json`** — single token source (including per-display layers)
2. **`CLAUDE.md`** — design harness (decision rules)
3. **Component library** — Storybook + Figma library (cross-referenced via MCP)

---

## 6. Prerequisites (tools)

| Category | Tool | Purpose |
| --- | --- | --- |
| Required | **Figma (Dev Mode + MCP)** | build the design system, connect Figma ↔ Claude Code |
| Required | **Claude (Pro or higher) / Claude Code** | component generation·handoff automation |
| Have | **Storybook** | component library·docs |
| Stack | **Next.js** | frontend·MVP |
| Optional | **Vercel** | deploy practice |

> Basic Figma experience is required, coding knowledge is not. It's enough to understand Git as "design version control."
