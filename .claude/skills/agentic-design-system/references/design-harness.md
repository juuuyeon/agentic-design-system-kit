# Design Harness (CLAUDE.md template)

> **This file is the single source of truth for the AI.** When creating/editing screens or components in the {{PROJECT}} workspace, the AI prioritizes these rules over the prompt.
> Before making a new screen or component, **always read this file first**, self-verify against the rules below, and only then produce output.
>
> Stack: **Next.js** · System: multi-display (web · app · responsive mobile · watch) · Assets: Storybook + Figma library (extracted via Figma MCP)

---

## 0. Work protocol (the order the AI follows every time)

1. **Read this `CLAUDE.md`.** (load rules)
2. Search Storybook/the library first for an **existing component** that satisfies the request. (create new only if none exists)
3. Style using **tokens only**. (no hardcoding — see section 2)
4. Confirm the target **display (web/app/mobile/watch)** and apply its scope rules. (section 4)
5. After generating, run the **self-verification checklist** (section 7); report done only when there are zero violations.
6. Include **auto-documentation** (handoff) of spec/props. (section 6)

---

## 1. Allowed components · banned patterns

**Allowed (must use library components):**
- Use **only components registered in the design system** — `Button`, `Card`, `Modal`, `Textarea`, `Input`, `Select`, etc.
- Use only defined variant/size values. e.g. `<Button variant="primary" size="lg">`.
  - Button variants: `primary` · `secondary` · `danger` (per registered values)
  - Sizes: `sm` · `md` · `lg`
  - States: `default` · `hover` · `pressed` · `disabled`

**Banned (replace on sight):**
- ❌ Hand-marking up **one-off buttons·cards·modals** not in the system.
- ❌ Hardcoding color/spacing/radius/typography as **inline styles or magic numbers**.
- ❌ Introducing arbitrary new colors·shadows·font sizes not in the library.
- ❌ Re-implementing a same-purpose component differently per screen (violates the single source of truth).

---

## 2. Token rules (no-hardcoding declaration)

- Reference every style value only through **`tokens.json` → CSS variables**.
- **Never hardcode**: no literal values like `padding: 12px`, `color: #3B82F6`, `border-radius: 8px`.
  - ✅ `padding: var(--space-3)` · `color: var(--color-primary)` · `border-radius: var(--radius-md)`
- Token reference paths:
  - spacing `--space-*`, radius `--radius-*`, color `--color-*`, typography `--font-*` / `--text-*`, shadow `--shadow-*`, z-index `--z-*`
- **If a new value is needed**, don't hardcode it in the screen — **add the token first**, then reference it. (tokens are the single source)
- Grid/layout are token-based too: `--grid-columns-*`, `--container-*`.

---

## 3. Spacing · grid rules

- Adjust spacing only in **token scale units** (no arbitrary px).
- Layout follows the defined **grid/container tokens**.
- Responsiveness uses **per-display breakpoint tokens** (no arbitrary media-query values).

---

## 4. Per-display rules (the multi-display core)

{{PROJECT}} runs one component across multiple displays. Always apply **display-scope tokens**.

| Display | Scope | Notes |
| --- | --- | --- |
| **web** | desktop-first | wide grid, hover states required |
| **app** | native/webview | honor minimum touch-target size tokens |
| **mobile (responsive)** | responsive mobile | container-query based, portrait-first |
| **watch** | ultra-compact | extreme spacing/font shrink tokens, single-action first |

- Even when styles differ by display, components use the **same component and the same variant vocabulary**.
- Resolve per-display value differences through the **token layer** (e.g. `--space-3` maps to a different actual value on watch), not by branching component logic.
- For responsiveness, prefer **Container Queries** where possible.

---

## 5. Behavior · accessibility standards

- Implement interactions (hover/pressed/disabled/focus) exactly as the **states defined in the design system**. No arbitrary animations·transitions.
- Follow the accessibility state definitions: keyboard focus ring, `aria-*` attributes, contrast ratio, minimum touch-target size.
- Form elements include label association and error/help-text states per the system spec.

---

## 6. Handoff · documentation rules

- When creating/editing a component, also generate the **Storybook story + props table + usage guide** ("docs that write themselves").
- Derive the dev handoff spec (spacing·radius·color·states) **automatically from code**, so no one has to ask "how many px is this padding?"
- Cross-check against the mockup via Figma MCP and **call out any mismatches**.

---

## 7. Self-verification checklist (required before done)

Before reporting a result as done, the AI must pass all of the following itself.

- [ ] **Zero hardcoded tokens** (no color/spacing/radius/typography/shadow literals)
- [ ] **100% component-variant mapping** (all UI expressed via registered components·variants)
- [ ] No banned one-off markup
- [ ] Target display-scope tokens applied
- [ ] States (hover/pressed/disabled/focus)·accessibility definitions reflected
- [ ] Storybook story + props docs generated alongside
- [ ] Cross-checked against the Figma mockup, differences reported

> If there's even one violation, **auto-fix and re-verify**. Deliver the result only when it passes.

---

## 8. Changelog (the harness keeps tightening)

This rulebook keeps growing and tightening as the system scales. Record a version whenever you add a rule.

- v1.0 — initial harness: defined allowed-component/token/spacing/display/accessibility/handoff/verification rules
- (planned) v1.1 — flesh out Container Queries responsive rules
- (planned) v1.2 — token naming rules v2
- (planned) v1.3 — expand accessibility state definitions

---

_Drop this file at the project root as `CLAUDE.md` and Claude Code reads it automatically, generating code·components to the standards above. Fill in the values (component names·variants·token names) to match your real library._
