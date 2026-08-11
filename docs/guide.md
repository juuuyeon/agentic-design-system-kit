# Agentic Design System Team — Usage Guide

> **A design system automation team where humans decide and AI agents execute.**
> Automates idea→MVP, code↔Figma parity, cross-platform mismatch checks, and handoff with agents. (The agentic design system methodology, organized for your project context.)

> 👀 **See why this team matters first** — when you clone the repo, [`landing.html`](./landing.html) comes with it, so **open it in a browser** (a persuasive landing page). Then this guide picks up with "how to use it."

## 0. 30-Second Summary

- **Humans decide, agents execute.** People decide what to build and what to adopt; agents handle spec, implementation, verification, and cleanup.
- **Code (Storybook) is the single source of truth (SSOT).** Figma and other platforms follow the code.
- **Approval before every change.** No direct edits to main/the default branch — branch + PR.
- Team members = **files** inside `.claude/`. Clone the repo and the whole team shares the same agents.

## 1. Team Composition (at a glance)

### 3 Skills — the "commands" humans invoke directly (3 cases = 3 buttons)
| Skill | Command | When |
|---|---|---|
| **agentic-design-system** | `/agentic-design-system` (or natural-language trigger) | Idea→MVP builds of *new* screens/components (CASE 01) |
| **ds-migrate** | `/ds-migrate <path>` | Batch-convert *legacy* code: hardcoded→tokens, non-DS→DS components (CASE 02) |
| **component-improve** | `/component-improve <component-name>` | Bring parity to, improve, and maintain *existing* components code→Figma (includes auto-doc generation, CASE 03) |

> **Skills are buttons (playbooks) humans press, agents are the workers those buttons put to work.** Buttons only need to cover "entry points a human starts independently," so there are few (3). The capability lives in the agents below (10).

### 10 Agents — Claude auto-invokes them as the situation calls for (or you name them in natural language)
| Agent | Role (one line) | Input → Output |
|---|---|---|
| **prd-writer** | Spec an idea into a PRD the AI won't misread | Idea → PRD (states, edge cases, acceptance criteria, non-scope, open questions) |
| **platform-spec-auditor** | Extract current specs across web·desktop·mobile + auto-detect mismatches | Component name → unified matrix + mismatch report |
| **ds-benchmark-researcher** | Compare against external DS (Karrot, Wanted, Apple, etc.) → improvements | Component/token → gap matrix + adoption recommendations (human decides) |
| **migration-agent** | Scan legacy → convert hardcoded and non-DS markup to tokens and DS components | File/directory → mapping table + safe auto-conversion (diff) + 🚨 manual-review list |
| **api-integrator** | Wire the built UI to the real project API | Screen → fetch/mutation + loading/error/empty states + open-contract questions |
| **dataviz-builder** | Generate D3/Three.js data visualizations and interactions | Data → visualization component + story (token, a11y, motion compliant) |
| **deploy-agent** | Deploy a Next.js MVP preview after QA pass and approval | Branch → preview URL (or deploy commands + checklist) |
| **figma-parity-guardian** | Watch what Figma needs updated when code changes | Code diff → P0/P1/P2 Figma-parity report |
| **handoff-agent** | Announce completed improvements via GitHub ticket + team channel | Confirmed change → ticket + announcement message (after approval) + summary |
| **decision-logger** | Turn design decisions into structured log assets | Decision → "what·why·alternatives·impact·decider·date" log |

## 2. Pipeline — Who, When (idea → MVP, one flow of 7 stages)

The 7 stages that carry an idea all the way to MVP in one continuous workflow, mapped to team members:

```
[1 Idea]        Human               input/trigger
[2 PRD]         prd-writer          idea → PRD
[3 Figma]       component-improve   mockup + system parity (figma-parity-guardian watches)
[4 Claude Code] Orchestrator (Build) code reusing existing components
[5 API wiring]  api-integrator      wire to real project API (loading/error/empty)
[6 D3·Three.js] dataviz-builder     data visualization + interaction
[7 MVP deploy]  deploy-agent        preview URL (after approval)
  ├ current state  platform-spec-auditor  3-platform status + mismatches (before 4)
  ├ research       ds-benchmark-researcher external DS benchmarking (optional)
  ├ migration      migration-agent    legacy→DS conversion (migration case)
  ├ handoff        handoff-agent       docs, tickets, announcements
  └ ongoing        decision-logger     decision assets
```
Between stages — especially before improvement synthesis, Build, API wiring, deploy, and ticket/share — there is a **human approval gate**.

### The 3 cases it covers
- **CASE 01 New page publishing** (code gen based on CLAUDE.md rules) → stages 2·3·4 + `agentic-design-system`
- **CASE 02 DS migration / legacy auto-conversion** → `migration-agent` + `component-improve` + `platform-spec-auditor`
- **CASE 03 Component doc auto-generation** (Props, usage guide) → `handoff-agent` + `component-improve` Phase 8

## 3. How to Invoke

### Skills (human, directly)
```
/component-improve Button        # bring parity to / improve the existing Button component
/agentic-design-system           # start the new-build pipeline
```
If no argument is given, it asks for the target.

### Agents (automatic, or named in natural language)
Most auto-spawn via `MUST BE USED` triggers, so **Claude reads the situation and spawns them automatically**. To call one explicitly, use natural language:
```
"Audit Card across 3 platforms with platform-spec-auditor"
"Use figma-parity-guardian to see what the recent token change needs in Figma"
"Write a PRD for the 'notification settings screen' with prd-writer"
```

## 4. Hands-On Example

Taking a **member-invite screen** from idea to real screen:
1. `prd-writer` → writes the PRD. It **discovers on its own that a state color not in the DS tokens is needed**, and instead of adding one arbitrarily, leaves it as a human decision per the team token policy (config.md `{{TOKEN_POLICY}}`) (Q-16).
2. The human makes 4 decisions: dedicated page · table · no roles · gray status badge.
3. Build → generates `{{UI_COMPONENTS_DIR}}/InviteMembers.stories.tsx` (using only existing DS components/tokens).
4. Verify the real render in Storybook at `{{STORYBOOK_URL}}`.

→ **Idea → PRD → human decision → screen** works as one flow. (In verification, `platform-spec-auditor` reproduces the mismatch the human found and catches even more.)

## 5. Principles · What It Won't Do

- **Humans decide, agents execute** — agents must not decide "let's adopt this." They only present options and trade-offs.
- **Code = SSOT** — Figma and other platforms follow the code.
- **Source-grounded only** — no guessing specs or eyeballing screenshots. Cite `file:line`.
- **Branch-based** — no direct edits to main/the default branch. Code changes branch from `{{BASE_BRANCH}}`.
- **⚠️ Custom-font limitation** — the `use_figma` MCP runs in a server environment (Google Fonts only), so custom web fonts can't be applied. For truly custom fonts, swap the font in desktop Figma.
- **Final review of visual/complex layers is human** — AI visual review is weak.

## 6. Prerequisites (each person's environment)

Project repo · Storybook running (`{{STORYBOOK_URL}}`) · Figma MCP (access to `{{FIGMA_DS_FILE}}`) · playwright + github MCP · Claude Code. (See [`setup.md`](./setup.md) for the specific values.)

## 7. Team Sharing / Locations

| What | Location |
|---|---|
| Skills | `.claude/skills/agentic-design-system/` · `.claude/skills/ds-migrate/` · `.claude/skills/component-improve/` |
| Agents | `.claude/agents/*.md` |
| This guide | `docs/guide.md` |
| Reference docs | `.claude/skills/agentic-design-system/references/` (design-harness.md harness · workflow.md workflow) |

Because it lives in the repo's `.claude/`, **cloning gives the whole team** the skills and agents automatically. Distribution is branch commit → PR → developer merge.
