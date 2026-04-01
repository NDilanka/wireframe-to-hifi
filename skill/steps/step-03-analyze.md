# Step 3: Analyze Wireframe & Plan Composition

**Goal:** Read and interpret the Excalidraw wireframe, cross-reference UX spec and design system, and produce a structured composition plan before touching Pencil.

---

## 3.1 Read the Excalidraw Wireframe

<action>Read the wireframe file at {{wireframe_path}}</action>

The `.excalidraw` format is JSON. Extract the following from the elements array:

1. **Screen title and purpose** — usually the largest text element or a text near the top
2. **Layout structure** — rectangles represent regions/containers. Note:
   - Their approximate positions (x, y) and dimensions (width, height)
   - Nesting/grouping relationships
   - Labels or text inside each rectangle
3. **Text elements** — all text labels, headings, button labels, placeholder text
4. **Annotations** — look for text that starts with "FR-" (functional requirement references), notes in brackets, or text outside the main wireframe area
5. **Interactive elements** — buttons (usually rectangles with centered text), inputs (rectangles with left-aligned placeholder text), dropdowns (rectangles with chevron indicators)
6. **Navigation context** — which section of the app this screen belongs to (sidebar highlight, breadcrumb path)

<action>Produce a structured summary:

```
Screen: {{screen_id}} — {{screen_title}}
Purpose: {one-line description}
Layout Type: {sidebar+content | modal | slideout | mobile-shell | full-page}
Key Regions:
  - {region_name}: {description, approximate dimensions}
  - {region_name}: {description}
Elements:
  - {element_type}: {label/content}
  - ...
FR References: {list any FR-XXX references found}
Annotations: {any designer notes}
```
</action>

---

## 3.2 Cross-Reference UX Specification

<action>Read relevant sections of {{ux_spec}} (ux-design-specification.md) — use SELECTIVE loading, only read sections related to this screen's domain</action>

Determine:

1. **Primary persona** — Who is this screen mainly for?
   Load from `{{config.personas}}` if defined in your config. Otherwise use these generic density targets:
   - Power User: Dense information, active daily, complex workflows
   - Casual User: Medium density, standard spacing, balanced content
   - External/Client: Low complexity, generous whitespace, clear hierarchy
   - Admin: Full access, data-dense dashboards, command center

2. **Emotional design goal** — What should the user FEEL on this screen?
   - Power User: Relief + Empowerment
   - Casual User: Invisible Competence
   - External/Client: Confident Trust
   - Admin: Calm Control

3. **Information density target** — How packed should the screen be?
   - Dense (Power User, Admin): More data, compact spacing, data tables
   - Medium (Casual User): Standard spacing, balanced content
   - Low (External/Client): Big text, clear hierarchy, generous whitespace

4. **Key interaction patterns** — What does the user DO here?
   - View-only / Read
   - Fill form / Input
   - Approve/Reject / Decision
   - Navigate / Drill-down
   - Search / Filter

---

## 3.3 Check Related Completed Screens

<check if="{{screen_log}} exists and has completed entries">
  <action>Read {{screen_log}} to find screens in the same domain or with similar layouts</action>
  <action>If related screens exist, note their composition approach for reuse:
    - Same layout type? Reuse the shell structure
    - Similar components? Copy and modify
    - Same persona? Apply same density and emotional design
  </action>
</check>

---

## 3.4 Apply Design Playbook Lessons

<check if="{{design_playbook}} was loaded in Step 1">
  <action>Review playbook entries for:
    - Pitfalls relevant to this screen type (e.g., "forms need more vertical spacing than expected")
    - Reusable patterns for this layout type
    - Specific recommendations mentioning {{screen_id}}
    - Any new components added in prior screens that could be used here
  </action>
  <action>Store applicable lessons as {{playbook_lessons}} for reference during design</action>
</check>

---

## 3.5 Plan the Composition

Based on analysis above, create a structured composition plan:

<output>
**Composition Plan for {{screen_id}}: {{screen_title}}**

**Layout:** {sidebar+content | modal | slideout | mobile-shell | full-page}
**Primary Persona:** {name} — {density level}
**Emotional Target:** {emotion}

**Shell Structure:**
- {AppShell with sidebar | Modal overlay | MobileShell | etc.}
- Sidebar nav highlight: {which section}
- TopBar: {breadcrumb path}
- PageHeader: {title text} | {action buttons if any}

**Content Regions (top to bottom, left to right):**
1. {Region name} — {component to use} — {content summary}
2. {Region name} — {component to use} — {content summary}
3. ...

**Components from Design System:**
- {component_name}: {how it's used in this screen}
- ...

**New Components Needed:** (if any not in design system)
- {component_name}: {why it's needed, brief spec}

**Estimated batch_design Operations:**
- Phase A (Structure): ~{N} ops
- Phase B (Content): ~{N} ops {may need 2 calls if >25}
- Phase C (Detail): ~{N} ops
- Total: ~{total} ops across {call_count} batch_design calls

**Decomposition Strategy:** (if total > 25)
- Call 1: {what it covers}
- Call 2: {what it covers}
- ...

**Playbook Lessons Applied:**
- {lesson}: {how it's applied here}

**Component Selection from shadcn:**

For each content region identified above, select the appropriate shadcn component pattern.

### 3.5a Load shadcn Composition Rules

<action>Read `./refs/shadcn-rules-digest.md` and apply the following checks to the composition plan:

1. **Card structure check** — Every Card in the plan MUST use full Header/Content/Footer composition. If the plan shows content dumped into a single Card frame, restructure into CardHeader (title + description) → CardContent → CardFooter (actions).

2. **Overlay type selection** — If the screen includes any overlay/modal, use the digest's Overlay Decision Tree (section 2) to select the correct component:
   - Focused input task → Dialog
   - Destructive confirmation → AlertDialog
   - Side panel/filters → Sheet
   - Mobile bottom panel → Drawer

3. **Form pattern application** — If the screen contains forms:
   - Vertical forms → FieldGroup + Field (label + control + description)
   - Settings pages → Field orientation="horizontal" (label left, control right)
   - Use the control selection table to pick the right input type
   - Buttons inside inputs → InputGroup + InputGroupAddon pattern

4. **Button hierarchy mapping** — Map each button in the wireframe to the correct variant:
   - Primary CTA → Default (filled)
   - Secondary action → Outline or Secondary
   - Tertiary/link → Ghost
   - Dangerous action → Destructive

5. **Component existence check** — Before listing anything under "New Components Needed," cross-reference the digest's component existence table (section 7). Components like Alert, Empty, Separator, Skeleton, Badge, Tabs, Avatar are built-in — don't list them as "new."
</action>

| Content Type | shadcn Component | Notes |
|-------------|-----------------|-------|
| Form input | FieldGroup + Field (label + control) | Use control selection table from digest |
| Actions | Button variants | Default=primary, Secondary, Outline, Ghost, Destructive |
| Status display | Badge / StatusBadge | Pill with semantic color |
| Content dividers | Separator | Creates visual grouping between content zones |
| Data lists | Table / Data_Table | MUST call `get_guidelines(topic="table")` + use Table/Row components |
| Grouped content | Card (Header/Content/Footer) | Sections create hierarchy via structure |
| Overlays | Dialog / Sheet / AlertDialog / Drawer | Use overlay decision tree from digest |
| Empty states | Empty component | EmptyHeader + EmptyMedia + EmptyTitle |
| Loading states | Skeleton | Built-in, not custom animate-pulse divs |

### 3.5b Research Unfamiliar Components (Conditional)

<check if="composition plan lists components NOT in {{screen_log}} component_ids AND NOT in standard shadcn set (Alert, Badge, Button, Card, Checkbox, Combobox, Dialog, Drawer, Empty, Input, Popover, RadioGroup, Select, Separator, Sheet, Skeleton, Slider, Switch, Table, Tabs, Textarea, Toast, ToggleGroup)">

<action>For each unfamiliar component, research in this priority order:

**Source 1 — Local project file** (always try first):
```
Read: {{config.paths.components_dir}}/{name}.tsx
```

**Source 2 — Step-03 research cache** (reuse if already fetched):
Check if `{{component_research}}` already has data for this component from a prior query.

**Source 3 — Context7 MCP** (component API/variants):
```
resolve-library-id("shadcn") → query-docs("{component_name} component API variants")
```

**Source 4 — Exa MCP** (real-world usage examples):
```
web_search_exa("shadcn {component_name} component example usage")
```

**Source 5 — shadcn CLI dry-run**:
```bash
cd {{project-root}} && bunx shadcn@latest add --dry-run {name}
```

Store findings as `{{component_research}}` for use in steps 3b and 4.

**Offline fallback:** If Context7/Exa are unavailable, skip Sources 3-4 and proceed with local files + CLI only. The skill MUST complete successfully without external MCP access.
</action>
</check>

### 3.5c Component Availability Check
</output>

---

## 3.5d Component Availability Check

Cross-reference the composition plan's "Components from Design System" list against `{{screen_log}}` `component_ids`.

<action>Read {{screen_log}} and extract all keys under `component_ids:`.</action>

<action>For each component listed in the composition plan, check availability:

```
Component Availability Report:
Available:
  - {component} → {id} ✓
  - ...

MISSING:
  - {component} → Reason: {why needed}, Variants required: {list}
  - ...
```

If any components are listed under MISSING → set `{{has_missing_components}}` = true
If all components are available → set `{{has_missing_components}}` = false
</action>

---

### 3.5e Component Descendant ID Reference

When using design system components, use these verified descendant paths for U() and R() operations:

> **Note:** Component IDs are specific to YOUR design system's .pen file. They are auto-discovered during Step 2 (setup) via `batch_get` pattern search and stored in `{{component_ids}}`. The IDs below are populated at runtime — do not hardcode them.

| Component | Variant | ID | Key Descendants |
|-----------|---------|-----|-----------------|
| *(populated from your .pen design system)* | | | |

---

## 3.6 Choose Design Approach

Based on screen complexity from the composition plan:

**Approach A — Manual batch_design** (default for simple/medium screens):
- Auth forms, modals, settings pages, error states
- Estimated <25 total operations
- Full control over every element

**Approach B — Pencil AI Agent** (for complex screens):
- Dashboards, admin panels, data-heavy screens, kanban boards
- Estimated >30 operations manually
- Create empty target frame + prompt node, let Pencil AI compose, then polish

**Decision criteria:**
- If composition plan shows ≤3 content regions → **Approach A**
- If composition plan shows ≥4 content regions OR includes data tables + stat cards + sidebar → **Approach B**

<action>Store {{design_approach}} = "A" or "B" based on criteria above</action>

---

## 3.7 User Review

**Checkpoint:** Present the composition plan to the user. Wait for approval or adjustments.

<action>HALT — wait for user to approve the plan or request changes</action>

<action if="user requests changes">Adjust the composition plan accordingly and re-present</action>

---

## 3.8 Continue

<check if="{{has_missing_components}} is true">
  <action>Read fully and follow: `./steps/step-03b-build-components.md`</action>
</check>

<check if="{{has_missing_components}} is false or was not set">
  <action>Read fully and follow: `./steps/step-04-design.md`</action>
</check>
