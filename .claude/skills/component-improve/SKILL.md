---
name: component-improve
description: A delegated workflow for improving a project design-system component. Start with `/component-improve <component name>`. It accesses code (Storybook=SSOT)·Figma {{FIGMA_DS_FILE}}·the web/desktop/mobile 3-platform repos and proceeds: ① 3-platform current-state audit + automatic mismatch detection ② parallel benchmarking of external DS libraries (Karrot·Wanted·Apple, etc.) → insights ③ real-render cross-check ④ synthesize improvements → humans decide adoption ⑤ apply to Figma·verify. After Figma is updated, it automates handoff through ⑥ doc updates ⑦ automatic ticket filing (GitHub issue) ⑧ designated-panel sharing ⑨ summary report. Approval required before every change·agent spawn·ticket·share; humans decide which specs to apply. Use for component parity·improvement·platform-mismatch checks·benchmarking·Figma sync·handoff.
---

# Component Improve — Component Improvement Workflow

Treating code (Storybook) as the **single source of truth (SSOT)**, apply·improve one component into Figma `{{FIGMA_DS_FILE}}` **precisely**. The orchestrator (Claude) finds and fixes gaps based on the source and the real render, but follows **humans decide, agents execute** and gets approval before every change.

## 🔒 Absolute rules (safeguards)

1. **Approval gate** — every ⛔ step runs **only after you show the plan and get approval ("proceed")**. Don't modify Figma/code without approval. Get approval via `AskUserQuestion` or a clear "shall I proceed?"
2. **Code is the SSOT** — Figma follows the code. The reverse (arbitrarily applying Figma→code) is banned.
3. **No arbitrary generation** — don't draw from "spec interpretation" or "eyeballing a screenshot." Ground everything only in the **component source file + the real Storybook render**.
4. **Branch** — never `main`/`dev`. Branch code changes from `{{BASE_BRANCH}}` (CLAUDE.md).
5. **use_figma is sequential** — never parallel. get_screenshot reads·playwright captures may run in parallel.

## Input

- `$ARGUMENTS` = target component name (e.g. `Button`, `Card`, `Modal`, `Tabs`).
- With no argument, first ask "Which component should I improve?"

## Workflow

### 0. Confirm scope ⛔
- Pin down the target's **three coordinates**: ① source file `{{UI_COMPONENTS_DIR}}/<Name>.tsx` (+ `<Name>.stories.tsx`), ② Storybook story id (search `{{STORYBOOK_URL}}/index.json`), ③ Figma page·node (search by name in {{FIGMA_DS_FILE}}).
- Report all three to the user and confirm the improvement goal (full re-review / a specific part).

### 1. 3-platform current-state audit (internal parallel — free, no gate)
Purpose: before improving, capture the **current spec on every platform** and **automatically surface cross-platform mismatches** (DS automation step 1, "current-state audit"). The project is a monorepo (`{{ORG}}/{{REPO}}`), with 3 platforms = **web · desktop · mobile** (mobile = the shared iOS/Android source of truth).
- ⚠️ **Cost note**: this step **reads our own repo**, so it uses **internal subagents (Agent tool) or direct reads = in-session (free)**. Not an external paid agent (a separate paid CLI, etc.) → proceed directly without an approval gate. (External paid only in Phase 2 benchmarking.)
- **Confirm target locations** (per platform):
  - web: `{{UI_COMPONENTS_DIR}}/<Name>.tsx` (+ `<Name>.stories.tsx`·`fixtures.ts`·`icons.tsx`·`avatars.tsx`, tokens: the token file under `{{TOKENS_DIR}}`)
  - desktop: search by name in `desktop/src/**/components/` (React/Electron)
  - mobile: search `<name>*.dart`·widgets in `mobile/lib/**` (+ shared UI theme·components·widgets)
- **Spawn 3 parallel subagents** (Agent tool — 3 tool-uses in one message, run concurrently). Each agent prompt: *"You own <platform>. Read only <that path> and return this component's **props/params · variants · sizes · states · referenced tokens/theme values** as a table. No code changes, read only."* (read-only agents: general-purpose, etc.)
- **Synthesis + mismatch detection**: the orchestrator merges the 3 tables into a **unified matrix** (rows=attributes, columns=web·desktop·mobile) and auto-flags ⚠️ mismatches — ① a prop/variant/size/state present on only one platform ② value·token·naming differences ③ omissions. Report the result to the user.
- **Judgment**: Storybook (web) is the DS SSOT, but when a mismatch appears, *the human decides which side is canonical* (humans decide, agents execute). Use the confirmed canonical spec as the basis for later steps.
- (For a quick look at a single component, a close read of the web `.tsx` alone can suffice — but if cross-platform parity is the goal, the 3-agent pass is mandatory.)

### 2. External library benchmarking (parallel agents) ⛔ (approve agent spawn)
Purpose: draw **improvements·insights** by referencing the latest design systems out there (DS automation step 2, "research"). Many recently published — Karrot, Wanted, Apple HIG, etc.
- **Spawn 1 agent per library, in parallel**: attach one agent per reference (e.g. **the N the user picks** from Karrot·Wanted·Apple·Toss·shadcn·Material 3) and research concurrently. Each agent: *"In <library>, research this component's (or its equivalent pattern's) structure·variants·size·state·tokens·a11y·motion and return a table. Make it comparable to ours."* (external research → general-purpose agent; needs web/doc access.)
- **Cross-check + insights**: cross-check each library's table **against our current spec from Phase 1** to derive improvements·insights (what's better · states/variants we missed · token-system differences · a11y·motion gaps, etc.).
- **🔒 Humans decide spec adoption (principle)**: the AI only **proposes** improvements·insights. **Which specs actually get applied is always the user's call.** The AI must not decide "let's apply this" — present options and trade-offs side by side and take the user's choice.

### 3. Real render + current Figma capture (evidence collection)
- Real Storybook: `playwright_navigate` → `{{STORYBOOK_URL}}/iframe.html?id=<story>&viewMode=story` → `playwright_screenshot` (fullPage) → download then Read.
- Current Figma: `get_screenshot` the target node → download then Read.
- Compare the two images side by side.

### 4. Synthesize → report improvements + human judgment ⛔
- Synthesize three inputs: **① Phase 1 cross-platform current spec·mismatches ② Phase 2 external benchmarking insights ③ Phase 3 real render vs. current Figma gaps.**
- Build a **list of concrete improvements** as a table (each item: what/current→proposed/rationale[source·platform·external library]/impact). e.g. "arbitrary outer card added → remove (source)", "placeholder → embed real asset (source)", "size token web/mobile mismatch → need to adopt a canonical", "add a focus-visible ring like Karrot? (insight)".
- **🔒 The user decides which specs to adopt** — the AI presents options·trade-offs; whether to apply is the human's call. **Only approved items** proceed to the next step.

### 5. Figma edits (run after approval)
- Fix only the approved differences via `use_figma` (load the figma-use + figma-generate-library skills). Use the reusable helper preamble (reference below).
- If **real assets** (icons/images/avatars, etc.) are needed, embed them via `upload_assets` (procedure below).
- Keep the 3-part page layout: `{Name}/Documentation` (title 34 + 1-line spec) + variant set/examples + `{Name}/Usage` (overview·main use cases·Props·Do/Don't).

### 6. Verify (1:1 cross-check)
- `get_screenshot` the edited version → compare again with the real Storybook render. If differences remain, repeat steps 3–5 (until convergence).
- On pass, give the user a before/after summary.

### 7. (Optional) code improvement ⛔
- If the component itself must change (design improvement, etc.): `git switch -c <work-branch> {{BASE_BRANCH}}` → edit `<Name>.tsx`/`.stories.tsx`/tokens → verify locally at `{{STORYBOOK_URL}}` → then re-sync Figma via steps 4–5. **This step needs separate approval.**

### 8. Doc updates (handoff)
- Update Figma's `{Name}/Documentation`·`{Name}/Usage` with the **change log** · updated examples · **policy · accessibility (a11y)** content (keep the existing Usage pattern). If a **complex formula** is needed (e.g. the default inset formula when customizing avatar size), have the AI derive it and spell it out in the docs.
- Record decisions·know-how in memory/the decision log. Publishing the team library is **manual** (Assets→publish).

### 9. Automatic ticket filing ⛔
- Once handoff is settled, **auto-file a ticket in the designated format**. GitHub (`{{ORG}}/{{REPO}}`) → `github` MCP `create_issue` (title · body[change summary · rationale · before/after · affected platforms · Figma link] · labels). *(If Atlassian/Jira MCP is connected, Jira can be used instead.)*
- Show the ticket draft and get approval **before** filing.

### 10. Designated-panel sharing ⛔
- After filing the ticket, **send a message to the designated panel in the designated format**. If the send mechanism (webhook/API/channel id) is in the config below, send via it (curl/API); otherwise, **produce a formatted message** for manual posting.
- Approve the message draft **before** sending.

### 11. Summary report
- Once the above is done, submit a **work-summary report to the user**: target component · **adopted improvement specs (human-decided)** · list of Figma changes · filed ticket link · shared panel · remaining manual work (library publishing, etc.).

## Configuration (operator fills in — defaults/manual if empty)
- **Ticket**: target = GitHub repo `{{ORG}}/{{REPO}}` (default) or a Jira project key. Title/body/label **format template**.
- **Panel sharing**: designated target panel/channel id + **send mechanism** (webhook URL or API endpoint) + message **format template**. If unset, only produce the formatted message (manual posting).

---

## Reference (reusable assets — don't re-derive each time)

> ⚠️ The **project-specific values** below (fileKey·paths·token bare IDs·asset node IDs·page structure·font stack) are all **filled in from project config (config.md).** This document keeps only the *techniques*, generically.

**Files/environment**
- Figma fileKey: `{{FIGMA_DS_FILEKEY}}` ({{FIGMA_DS_FILE}}). fileKey is required on every figma tool.
- Storybook: `{{STORYBOOK_URL}}`, index `/index.json`, render `/iframe.html?id=<id>&viewMode=story`.
- Source root: `{{UI_COMPONENTS_DIR}}/*.tsx` + `*.stories.tsx` + `fixtures.ts`·`avatars.tsx`·`icons.tsx`. Token SSOT: the token file under `{{TOKENS_DIR}}`.
- Page structure is in project config (config.md). Reorder pages with `figma.root.insertChild(index, page)`.

**Token bare IDs** (prefix `"VariableID:"+id` required when querying·binding)
- The actual bare-ID list (text/border/brand/surface/radius, etc.) is in **project config (config.md)**. Always add the `"VariableID:"+id` prefix when querying·binding variables.

**Avatars·icons·assets**
- The **node IDs·instance paths·file paths** for real assets (icons/images/avatars) are in **project config (config.md)**. Avatar policy (whether to use/ban initial circles, etc.) also follows project policy.

**Real-image embed procedure**
1. `upload_assets(fileKey, count=N)` → N submitUrls.
2. **In parallel** `curl -s --max-time 30 -F "file=@<path>;type=image/png" <submitUrl>` (sequential/no-timeout means the first request stalls and blocks everything — always parallel + max-time). Collect `imageHash` from the response.
3. In use_figma, `frame.fills=[{type:"IMAGE",scaleMode:"FIT"(transparent sticker)/"FILL"(full-bleed icon),imageHash}]`.
4. After the work, delete the stray frames (`placedOnNodeId`) that upload_assets auto-placed on the canvas via `getNodeByIdAsync+remove`.

**use_figma helper preamble** (include in every call)
```js
for(const st of ["Regular","Medium","Semi Bold","Bold","Extra Bold"]) await figma.loadFontAsync({family:"Inter",style:st});
const _vc={}; const V=async b=>{ if(!_vc[b]) _vc[b]=await figma.variables.getVariableByIdAsync("VariableID:"+b); return _vc[b]; };
const paint=async b=>figma.variables.setBoundVariableForPaint({type:"SOLID",color:{r:0,g:0,b:0}},"color",await V(b));
const AL=(d,p)=>figma.createAutoLayout(d,p||{});
const T=async(c,s,st,b,lh)=>{const t=figma.createText();t.fontName={family:"Inter",style:st};t.fontSize=s;t.characters=c;if(b)t.fills=[await paint(b)];if(lh)t.lineHeight={unit:"PERCENT",value:lh};return t;};
const fillTxt=t=>{t.textAutoResize="HEIGHT";t.layoutSizingHorizontal="FILL";};
```
- Doc/Usage cards: surface/default fill + border/subtle stroke + radius token (concrete token IDs in config.md). Doc x40 y40 w560 pad32 · Usage on the right x680 w600 pad24 (wide shells go below the grid).
- Assemble sub-components via instances: `(await figma.getNodeByIdAsync(compId)).createInstance()`, then text override with `inst.findOne(n=>n.type==="TEXT"&&n.characters.includes(...)).characters=...`.

**Fonts (important)**
- The project font stack is in **project config (config.md)**. CJK projects usually pair a Latin/numeral font with a CJK (Korean, etc.) font. In Figma, always set CJK text in the CJK font and Latin/numerals/token names in the Latin font (using a single font renders CJK via a wrong system fallback).
- ⚠️ **Hard constraint:** `use_figma` MCP runs in the **Figma server (cloud) environment** → **only Google Fonts are reachable**. **OS-installed/custom local fonts (e.g. a local Korean font) cannot be loaded** = even if installed on your OS, the MCP can't use them. **Applying a custom local font via MCP is physically impossible.** → Leave MCP output on Google Fonts (CJK via server fallback) and report "custom font not applied." **A real custom font must be handled in desktop Figma that has the font**, via a font-swap plugin (Batch Styler, etc.) or a bulk text-style change (user action). If a Google Fonts substitute is needed, an approximate CJK font (e.g. IBM Plex Sans KR) can be used, but it's not "the real thing."
- Split mixed text (CJK+Latin/numerals) into **per-character font runs**: after `node.getStyledTextSegments(['fontName'])`, scan characters → apply `setRangeFontName(s,e,<CJK font>)` only to CJK ranges (e.g. Korean U+AC00~D7A3·U+3130~318F), keeping the rest in the Latin font. For weight mapping, check the corresponding style names across the two fonts in config.md. Keep the text style on the Latin baseline and overlay only the CJK ranges on the node.

**Gotchas (recurring mistakes)**
- `resize(w,h)` resets an auto-layout's primary/counterAxisSizingMode to FIXED → after appending children, reset `primaryAxisSizingMode="AUTO"` (otherwise it collapses to height 10).
- TEXT nodes have no padding (setting `paddingLeft` throws) → wrap in a frame for insets.
- Per-side frame borders: `strokeWeight=0`, then `strokeTopWeight/Bottom/Right/LeftWeight=1`.
- `layoutSizingHorizontal="FILL"` only after appending to an auto-layout parent. `counterAxisAlignItems` has no STRETCH (MIN/MAX/CENTER/BASELINE).
- Top-only rounded bars: `topLeftRadius/topRightRadius` only.

## Anti-patterns
- ❌ Modifying Figma/code without approval  ❌ Drawing from guessed specs without reading the source  ❌ Skipping the real-render cross-check
- ❌ Using a placeholder when a real asset exists  ❌ Touching main/dev
- ❌ Adding an outer card/background not in the source  ❌ Calling use_figma in parallel
