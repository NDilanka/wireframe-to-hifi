# Step 2: Design System Setup (First Run Only)

**Goal:** Create the master Pencil design system `.pen` file with all BridgeSync tokens and reusable components. This step only runs once — on the very first screen conversion.

---

## SKIP CHECK

<check if="{{design_system_pen}} file exists (uis/BridgeSync-UI.pen)">
  <action>This step is ALREADY COMPLETE — the design system was built with shadcn preset b2oWHwIOe (radix-vega, neutral, hugeicons, green primary)</action>
  <action>Verify by calling `mcp__pencil__get_variables(filePath)` — should show `$--primary` with green values (#497d00 light, #3c6300 dark) and Mode-only theme axis</action>
  <action>If variables are correct → also verify cornerRadius: run `search_all_unique_properties(parents=[buttonId,cardId], properties=["cornerRadius"])` — buttons should be [11,11,11,11], cards [20,20,20,20]. If 6px, run radii fix (see Gotchas below)</action>
  <action>If variables AND radii are correct → SKIP to Step 3</action>
  <action>If variables are wrong or missing → continue with this step to rebuild</action>
</check>

---

## PENCIL MCP CRITICAL GOTCHAS

> These are hard-won lessons. Read before ANY Pencil MCP operation.

### 1. Variable Theming — Explicit Light/Dark Required
Always use EXPLICIT `{"theme":{"Mode":"Light"}}` and `{"theme":{"Mode":"Dark"}}` values for every variable. Do NOT use bare `{"value":"#fff"}` — it won't resolve when nodes have `theme:{"Mode":"Light"}` set.

```json
{"--primary": {"type":"color", "value": [
  {"theme":{"Mode":"Light"}, "value":"#497d00"},
  {"theme":{"Mode":"Dark"}, "value":"#3c6300"}
]}}
```

### 2. set_variables Payload Limit
Max ~7 variables per `set_variables` call. For bulk setup:
- Use `replace:true` with 3 core variables first (background, foreground, primary)
- Then `replace:false` in batches of 6-7 to merge the rest

### 3. Component cornerRadius Defaults Are WRONG
Pencil's built-in shadcn components default to **6px** cornerRadius. The radix-vega preset requires:
- **Buttons, inputs, badges → 11px** (rounded-md = calc(0.875rem × 0.8))
- **Cards, modals, dialogs → 20px** (rounded-xl = 0.875rem × ~1.43)

After setup, fix with `replace_all_matching_properties`:
```
parents: [all button/input IDs]
properties: {cornerRadius: [{from:[6,6,6,6], to:[11,11,11,11]}]}

parents: [all card/modal IDs]
properties: {cornerRadius: [{from:[6,6,6,6], to:[20,20,20,20]}]}
```

### 4. Persistence — Changes Are NOT Auto-Saved
Changes via MCP (batch_design, set_variables) are lost if Pencil app closes before manual save. After completing design work, remind user to **Save in Pencil** (Ctrl+S) before closing.

### 5. File Rename While Open = Data Loss
Never rename a .pen file at OS level while Pencil has it open. Pencil saves to the original filename. Close the file in Pencil first, rename, then reopen.

### 6. Icon Font Limitation — No hugeicons in Pencil
Pencil's built-in icon fonts are: `lucide`, `feather`, `Material Symbols Outlined`, `Material Symbols Rounded`, `Material Symbols Sharp`, `phosphor`. The radix-vega preset specifies **hugeicons** for the app code, but Pencil does not support it. Use **lucide** as the closest proxy in HiFi mockups — the actual Next.js application MUST use hugeicons per the preset.

---

## shadcn Design System Reference

> The entire BridgeSync app is built with shadcn/ui. All HiFi screens MUST use shadcn composition patterns — not ad-hoc styling.

### Typography Scale (from design-system.md)

| Role | Size | Weight | Pencil Usage |
|------|------|--------|-------------|
| H1 | 30px | 600 | Page titles |
| H2 | 24px | 600 | Card titles |
| H3 | 20px | 600 | Section headings |
| Body | 16px | 400 | Default text |
| Small | 14px | 400 | Secondary text, buttons, inputs |
| XS | 12px | 500 | Labels, badges, timestamps |

**Rule:** Do NOT deviate from this scale for hierarchy. Use component structure and semantic colors instead of bumping font sizes.

### Spacing System

| Tailwind | Pencil px | Usage |
|----------|-----------|-------|
| gap-2 | 8 | Tight groups (icon+label, label+input) |
| gap-4 | 16 | Within sections |
| gap-6 | 24 | Between sections (Card gap) |
| gap-8 | 32 | Major section breaks |

### Component Hierarchy Patterns

1. **Card sections** — CardHeader / CardContent / CardFooter create visual zones via padding + gap. Don't flatten content into a single frame.
2. **Separator** — Use between content groups for visual division. Creates hierarchy without extra spacing.
3. **Badge** — Pill-shaped emphasis for status, labels, email addresses. Use `$--muted` bg + `$--foreground` text.
4. **Button variants** — Establish action hierarchy:
   - **Default** (filled primary) → Primary CTA
   - **Secondary** (filled secondary) → Alternative action
   - **Outline** (border only) → Secondary action
   - **Ghost** (no bg) → Tertiary action, inline links
   - **Destructive** (red filled) → Dangerous actions
5. **Semantic colors** — `$--foreground` for primary text, `$--muted-foreground` for secondary. This alone creates strong hierarchy.

### For Detailed Patterns

Consult `.claude/skills/shadcn/rules/` for:
- `composition.md` — Card/Form/Overlay composition patterns
- `styling.md` — Color semantics and spacing conventions

---

## Tailwind-to-Pencil Pixel Reference

> For comprehensive mappings (all spacing, sizing, colors, layout, typography),
> see `./refs/tailwind-to-pencil.md`. The table below covers the most common values.

| Tailwind Class | CSS Calc | Pencil px | Used By |
|----------------|----------|-----------|---------|
| `rounded-md` | `var(--radius) × 0.8` | **11** | Buttons, inputs, badges |
| `rounded-xl` | `var(--radius) × ~1.43` | **20** | Cards, modals, dialogs |
| `rounded-sm` | `var(--radius) × 0.6` | **8** | Checkboxes |
| `h-9` | `2.25rem` | **36** | Default buttons, inputs |
| `h-8` | `2rem` | **32** | Small buttons |
| `h-10` | `2.5rem` | **40** | Large buttons |
| `px-6` | `1.5rem` | **24** | Card section horizontal padding |
| `py-6` | `1.5rem` | **24** | Card top/bottom padding |
| `gap-6` | `1.5rem` | **24** | Card section gap |
| `gap-1.5` | `0.375rem` | **6** | Card header internal gap |
| `text-sm` | `0.875rem` | **14** | Body text, buttons, inputs |
| `text-xs` | `0.75rem` | **12** | Labels, badges |
| `font-medium` | `500` | **"500"** | Buttons, labels |
| `font-semibold` | `600` | **"600"** | Headings, card titles |

### Card Layout Structure (from card.tsx)
```
Card (cornerRadius:20, padding:[24,0,24,0], gap:24, stroke:1px $--border)
├── CardHeader (padding:[0,24,0,24], gap:6)
├── CardContent (padding:[0,24,0,24])
└── CardFooter (padding:[0,24,0,24])
```
**Key insight:** Card root handles vertical spacing (py-6 + gap-6). Sections handle only horizontal padding (px-6). Never put vertical padding on sections — the card's gap handles spacing between them.

---

## 2.1 Initialize Pencil Editor & Load Schema

<action>Call `mcp__pencil__get_editor_state(include_schema=true)` — this is MANDATORY before any read/write operations. It returns:
  - The .pen file schema (node types, properties, variable format)
  - Current editor state and active document info
  - Store the schema — it defines what properties are valid for each node type
</action>

<action>Call `mcp__pencil__open_document(filePathOrTemplate="new")` — creates a blank .pen document in the editor
  - NOTE: This opens a new untitled document. The filePath parameter on subsequent tools will reference this document.
  - The file will be saved by the editor automatically or when referenced by filePath in other operations.
</action>

---

## 2.2 Load Design Guidelines & Style Direction

<action>Call `mcp__pencil__get_guidelines(topic="web-app")` — store web app design principles. NOTE: only one topic per call.</action>
<action>Call `mcp__pencil__get_guidelines(topic="design-system")` — store component/composition guidelines</action>
<action>Call `mcp__pencil__get_style_guide_tags()` — retrieve ALL available style tags</action>

<action>From the returned tags, select 5-10 tags matching BridgeSync's aesthetic:
  - Look for tags related to: professional, SaaS, dashboard, clean, minimal, modern, blue, corporate, webapp
  - ONLY use tags that were returned by get_style_guide_tags — do not invent tags
</action>

<action>Call `mcp__pencil__get_style_guide(tags=[selected_tags])` — get visual direction</action>
<action>Store the style guide output — it informs all subsequent design decisions</action>

---

## 2.3 Read BridgeSync Design Tokens

<action>Read `{{globals_css}}` (bridgesync/src/app/globals.css) — extract all CSS custom properties</action>
<action>Read `{{design_system_doc}}` (bridgesync/docs/design-system.md) — extract complete token spec</action>

**Token inventory to extract:**

| Category | Tokens |
|----------|--------|
| **Colors (Light)** | background, foreground, card, card-foreground, primary, primary-foreground, secondary, secondary-foreground, muted, muted-foreground, border, ring, accent, accent-foreground, popover, popover-foreground, destructive, destructive-foreground |
| **Colors (Dark)** | Same tokens with dark mode values |
| **Semantic Colors** | success, warning, airlock-approved, airlock-review, airlock-flagged, freshness-fresh, freshness-stale, freshness-offline |
| **Typography** | Font families: Inter (UI), JetBrains Mono (code). Sizes: 48 (display), 30 (h1), 24 (h2), 20 (h3), 16 (body), 14 (small), 12 (xs). Weights: 400, 500, 600, 700 |
| **Spacing/Radius** | --radius: 0.875rem (14px base). radius-sm: 8px, radius-md: 11px, radius-lg: 14px, radius-xl: 20px (cards). See pixel reference table above. |

---

## 2.4 Set Pencil Variables

<action>Call `mcp__pencil__set_variables()` to define all design tokens as Pencil variables.

**IMPORTANT API notes:**
- `filePath` parameter: path to the .pen file (or omit if using the active editor document)
- `variables` parameter: an object following the .pen variable schema (learned from get_editor_state schema)
- Variable names are **arbitrary strings** — they do NOT need a `$` or `--` prefix
- If a variable uses theming, theme axes and values not yet present will be auto-registered
- Use `replace: false` (default) to merge with existing variables

**Map these BridgeSync tokens as Pencil variables (themed light/dark):**

Variable names use `--` prefix. All values are hex (Pencil doesn't support oklch). Values derived from `culori` oklch-to-hex conversion of `globals.css`.

```
Color variables (EXPLICIT Light/Dark theme values — see Gotchas above):
  --background:            Light=#FFFFFF,  Dark=#0A0A0A
  --foreground:            Light=#0A0A0A,  Dark=#FAFAFA
  --card:                  Light=#FFFFFF,  Dark=#171717
  --card-foreground:       Light=#0A0A0A,  Dark=#FAFAFA
  --primary:               Light=#497D00,  Dark=#3C6300  ← GREEN (from preset b2oWHwIOe)
  --primary-foreground:    Light=#F7FEE7,  Dark=#F7FEE7
  --secondary:             Light=#F4F4F5,  Dark=#27272A
  --secondary-foreground:  Light=#18181B,  Dark=#FAFAFA
  --muted:                 Light=#F5F5F5,  Dark=#262626
  --muted-foreground:      Light=#737373,  Dark=#A1A1A1
  --accent:                Light=#F5F5F5,  Dark=#262626
  --accent-foreground:     Light=#171717,  Dark=#FAFAFA
  --border:                Light=#E5E5E5,  Dark=#FFFFFF1A
  --input:                 Light=#E5E5E5,  Dark=#FFFFFF26
  --ring:                  Light=#A1A1A1,  Dark=#737373
  --destructive:           Light=#E7000B,  Dark=#FF6467
  --popover:               Light=#FFFFFF,  Dark=#171717
  --popover-foreground:    Light=#0A0A0A,  Dark=#FAFAFA
  --success:               Light=#16A34A,  Dark=#22C55E
  --warning:               Light=#D97706,  Dark=#F59E0B
  --airlock-approved:      Light=#16A34A,  Dark=#22C55E
  --airlock-review:        Light=#D97706,  Dark=#F59E0B
  --airlock-flagged:       Light=#EF4444,  Dark=#EF4444
  --freshness-fresh:       Light=#16A34A,  Dark=#22C55E
  --freshness-stale:       Light=#D97706,  Dark=#F59E0B
  --freshness-offline:     Light=#EF4444,  Dark=#EF4444
  --sidebar:               Light=#FAFAFA,  Dark=#171717
  --sidebar-primary:       Light=#5EA500,  Dark=#7CCF00
  --sidebar-primary-fg:    Light=#F7FEE7,  Dark=#F7FEE7
  --white:                 #FFFFFF (unthemed)
  --black:                 #000000 (unthemed)
```

**IMPORTANT:** Send in batches of 6-7 variables (see Gotchas). Use `replace:true` on first batch only.

**IMPORTANT:** Consult the .pen schema from Step 2.1 for the exact variable object format. The schema defines how themed variables are structured (theme axes, value maps, etc.). Follow that format exactly.
</action>

---

## 2.5 Build Reusable Components

Build the following components using `mcp__pencil__batch_design()`. Each component uses `reusable: true` and references design token variables.

**CRITICAL API rules for batch_design:**
- `filePath` parameter is REQUIRED — path to the .pen file
- `operations` parameter is a **single string** with one operation per line (JavaScript-like syntax)
- Every `I()`, `C()`, `R()` MUST have a binding name (e.g., `foo=I(...)`)
- `document` is a predefined binding for the root — use it ONLY for top-level frames
- Do NOT create `id` properties in node data — IDs are auto-generated
- `placeholder: true` marks a frame as a container for child content
- Component instances use `{type:"ref", ref:"componentId"}`
- Max 25 operations per call — split into logical groups
- On error, ALL operations in the batch are rolled back

### Group A — Structural Shells

**batch_design call 1 — AppShell component (~10 ops):**

```javascript
// Example operation syntax (adapt based on .pen schema):
shell=I(document,{type:"frame",name:"AppShell",reusable:true,width:1440,height:900,layout:"horizontal"})
sidebar=I(shell,{type:"frame",name:"Sidebar",width:240,height:"fill_container",layout:"vertical",fill:"$card",padding:16,gap:8})
logo=I(sidebar,{type:"frame",name:"LogoArea",height:48,width:"fill_container"})
logoText=I(logo,{type:"text",content:"BridgeSync",fontSize:20,fontWeight:"600"})
navArea=I(sidebar,{type:"frame",name:"NavItems",layout:"vertical",gap:4,height:"fill_container"})
orgArea=I(sidebar,{type:"frame",name:"OrgSwitcher",height:48,width:"fill_container"})
mainArea=I(shell,{type:"frame",name:"MainContent",layout:"vertical",width:"fill_container",height:"fill_container"})
topbar=I(mainArea,{type:"frame",name:"TopBar",height:56,width:"fill_container",layout:"horizontal",padding:16,gap:16})
pageHead=I(mainArea,{type:"frame",name:"PageHeader",width:"fill_container",padding:24,layout:"vertical",gap:8})
contentArea=I(mainArea,{type:"frame",name:"ContentArea",placeholder:true,width:"fill_container",height:"fill_container",padding:24,layout:"vertical",gap:24})
```

**NOTE:** The above is example syntax. Adapt property names to match the actual .pen schema learned from `get_editor_state`. Key properties to verify from schema:
- How `fill` / background color is specified (could be `fill`, `fillColor`, or `background`)
- How sizing works (`"fill_container"`, `"fit_content"`, etc.)
- How layout direction is specified (`layout: "horizontal"` vs `direction: "horizontal"`)
- How variables are referenced in property values

### Group B — Content Components (~15 ops)

Build in a separate batch_design call:

1. **ContentCard** — `reusable:true` frame with card styling (fill from card variable, border, radius 12px), with header/body/footer slots
2. **Modal** — `reusable:true` centered overlay frame, max-width ~480px, backdrop
3. **StatCard** — `reusable:true` card with icon, label, big number, trend text
4. **StatusBadge** — `reusable:true` small pill with text, variants for approved/review/flagged colors

### Group C — Form Components (~12 ops)

5. **InputField** — `reusable:true` vertical frame: label text (14px, 500 weight) + input rectangle (border, radius 6px) + helper text
6. **SelectField** — Same as InputField but with chevron-down icon_font
7. **TextareaField** — Same but taller input area

### Group D — Navigation Components (~10 ops)

8. **NavItem** — `reusable:true` horizontal frame: icon_font + label text, with active/inactive color patterns
9. **TabBar** — `reusable:true` horizontal frame with tab items, active indicator
10. **BreadcrumbBar** — `reusable:true` horizontal frame with path links separated by slashes

### Group E — Mobile/PWA (build only when needed for PWA screens, ~8 ops)

11. **MobileShell** — `reusable:true` 390x844 frame with status bar, content, bottom nav
12. **BottomNav** — `reusable:true` horizontal bar with icon+label items

---

## 2.6 Validate Design System

<action>First, use `mcp__pencil__batch_get()` to discover all reusable components just created:

```json
{
  "filePath": "<path-to-pen-file>",
  "patterns": [{"reusable": true}],
  "readDepth": 2,
  "searchDepth": 3
}
```

This returns all reusable components with their IDs and children (depth 2). Store these component IDs — they will be used as `ref` values when creating screen designs.
</action>

<action>Call `mcp__pencil__get_screenshot(filePath="<path>", nodeId="<shell-frame-id>")` to capture the AppShell component visually.

**IMPORTANT:** `get_screenshot` requires BOTH `filePath` AND `nodeId`. You must provide the specific node ID of the frame to screenshot. Use the AppShell frame ID returned from batch_design or discovered via batch_get.
</action>

<action>Verify in the screenshot:
  - All components render with correct colors from variables
  - Typography hierarchy is visible
  - Layout direction and spacing look correct
  - Component slots are clearly defined
</action>

**Checkpoint:** Show screenshot to user. Wait for confirmation.

<action if="user requests changes">Apply corrections via batch_design U() operations, retake screenshot</action>

---

## 2.7 Save & Record

<action>Record the .pen file path and all component IDs in a structured format:

```
Design System Components:
  AppShell: {id}
  Sidebar: {id}
  ContentCard: {id}
  Modal: {id}
  StatCard: {id}
  StatusBadge: {id}
  InputField: {id}
  SelectField: {id}
  TextareaField: {id}
  NavItem: {id}
  TabBar: {id}
  BreadcrumbBar: {id}
```

These IDs are essential — when creating screens, components are instantiated via `{type:"ref", ref:"<component-id>"}`.
</action>

<action>Create the initial design playbook at {{design_playbook}}:

```markdown
# BridgeSync Design Playbook

> Auto-improving knowledge base. Appended after each wireframe-to-HiFi conversion.
> Read by the bmad-wireframe-to-hifi skill at the start of every screen.

## Design System Decisions

- **Style Direction:** {summary of style guide output}
- **Web App Guidelines Applied:** {key principles from get_guidelines}
- **Primary Aesthetic:** Professional SaaS dashboard, clean/minimal, Green primary (#497D00) with neutral base
- **Personas & Density:** Maya/David (dense), Alex (minimal), Sarah (low)
- **Font Stack:** Inter (UI), JetBrains Mono (code/timestamps)
- **Design System .pen:** {file path}

## Reusable Components Inventory

| Component | Node ID | Usage |
|-----------|---------|-------|
| AppShell | {id} | Top-level page wrapper for dashboard screens |
| Sidebar | {id} | Left nav panel |
| ContentCard | {id} | Generic card container |
| ... | ... | ... |

## Pencil MCP Learnings (from setup)

- .pen schema notes: {key findings about property names, variable format, etc.}
- Variable reference syntax: {how to reference variables in node properties}
- Sizing keywords: {fill_container, fit_content, etc.}
- {Any quirks or surprises discovered during setup}

---

## Screen Entries

<!-- Entries appended by Step 7 after each screen conversion -->
```
</action>

<action>Create the screen tracking log at {{screen_log}}:

```yaml
# BridgeSync Wireframe-to-HiFi Screen Tracking
# Updated automatically by bmad-wireframe-to-hifi skill

design_system_created: true
design_system_pen: {file path}
component_ids:
  AppShell: "{id}"
  Sidebar: "{id}"
  ContentCard: "{id}"
  Modal: "{id}"
  StatCard: "{id}"
  StatusBadge: "{id}"
  InputField: "{id}"
  SelectField: "{id}"
  NavItem: "{id}"
  TabBar: "{id}"
  BreadcrumbBar: "{id}"
total_screens_completed: 0
completed: {}
```
</action>

<output>Design system setup complete. Ready to design your first screen.</output>

---

## 2.8 Continue to Screen Analysis

<action>Read fully and follow: `./steps/step-03-analyze.md`</action>
