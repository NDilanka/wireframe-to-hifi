# Step 3b: Build Missing Components (Conditional)

**Goal:** Build shadcn components not yet in the .pen design system, so they're available for the current screen design. This step runs only when step-03 detects missing components.

**Prerequisite:** `{{has_missing_components}}` = true from step-03's component availability check.

---

## 3b.1 Confirm Component Build List

Review the "MISSING" components from step-03's availability report.

<action>For each missing component, classify complexity:

| Complexity | Criteria | Example | Est. Operations |
|-----------|----------|---------|----------------|
| **Simple** | 1 variant, no sub-components | Switch, Progress, Separator | 3-5 ops |
| **Medium** | 2-3 variants OR sub-components | Alert, Badge variants, Input | 6-12 ops |
| **Complex** | 4+ variants, deep nesting, composed | Table, Accordion, Command | 15-25 ops |

Produce build plan:
```
Component Build Plan:
1. {name} — {complexity} — {variants needed for this screen} — ~{N} ops
2. {name} — {complexity} — {variants needed} — ~{N} ops
Total: ~{N} ops across {N} batch_design calls
Build order: {list — build leaves/sub-components first}
```

**Build order rules:**
- Sub-components before parent (e.g., TableRow before Table)
- Simpler components first (warm up, verify approach)
- Group related components in same batch if they fit in 25 ops
</action>

---

## 3b.2 Fetch Component Spec

For each component to build, retrieve its CVA (Class Variance Authority) definition.

<action>Try sources in this priority order:

**Source 1 — Local project file** (preferred):
```
Read: {{config.paths.components_dir}}/{name}.tsx
```
This has the exact CVA variants for this project's shadcn preset. Parse directly.

**Source 2 — Step-03 research cache** (reuse already-fetched data):
Check if `{{component_research}}` from step-03's section 3.5b already has specs for this component. If so, use that data directly — don't re-fetch.

**Source 3 — Context7 MCP** (component API/variants):
```
resolve-library-id("shadcn") → query-docs("{component_name} CVA variants source code")
```
Returns component source with full CVA definitions and variant types.

**Source 4 — Exa MCP** (production usage examples):
```
get_code_context_exa("shadcn {component_name} CVA variants tailwind")
```
Returns real-world production examples showing how the component is composed.

**Source 5 — shadcn CLI dry-run** (if not installed locally):
```bash
cd {{project-root}} && bunx shadcn@latest add --dry-run {name}
```
Previews the source code without installing. Parse from output.

**Source 6 — shadcn MCP** (if available):
```
shadcn:view_items_in_registries — returns full component source
```

**Offline fallback:** If Context7/Exa are unavailable, skip Sources 3-4. The remaining sources (local files, CLI, shadcn MCP) are sufficient.

Extract from whichever source:
- **CVA base classes** — shared across all variants (layout, common styling)
- **CVA variant definitions** — Tailwind classes per variant name
- **CVA size definitions** — Tailwind classes per size
- **Default variant + size** — what renders with no props
- **Sub-component structure** — e.g., Alert has AlertTitle + AlertDescription
- **Slot/children pattern** — where children render, what props they accept
</action>

### Example: Parsing Alert component

```tsx
// From alert.tsx CVA:
const alertVariants = cva(
  "relative w-full rounded-lg border px-4 py-3 text-sm grid...",
  {
    variants: {
      variant: {
        default: "bg-card text-foreground [&>svg]:text-foreground",
        destructive: "text-destructive bg-destructive/10 border-destructive/50 [&>svg]:text-destructive",
      },
    },
    defaultVariant: { variant: "default" },
  }
)
```

**Extracted:**
- Base: `rounded-lg` (14px), `border` (1px $--border), `px-4` (16), `py-3` (12), `text-sm` (14px)
- Variant "default": `bg-card`, `text-foreground`
- Variant "destructive": `bg-destructive/10`, `text-destructive`, `border-destructive/50`
- Sub-components: AlertTitle (font-medium, tracking-tight), AlertDescription (text-sm)

---

## 3b.3 Translate Tailwind to Pencil

<action>For each CVA variant, translate using `./refs/tailwind-to-pencil.md`:

**Step A — Parse base classes → structure:**
- Layout: `flex`/`flex-col` → layout direction
- Sizing: `w-full` → `"fill_container"`, `h-{n}` → fixed px
- Spacing: `p-{n}` → padding array, `gap-{n}` → gap value
- Typography: `text-{size}` → fontSize, `font-{weight}` → fontWeight
- Radius: `rounded-{size}` → cornerRadius array

**Step B — Parse variant classes → theming:**
- Background: `bg-{name}` → fill: `"$--{name}"`
- Text color: `text-{name}` → text fill: `"$--{name}"`
- Border: `border-{name}` → stroke: `{fill:"$--{name}", thickness:1, align:"inside"}`

**Step C — Parse size classes → dimensions:**
- Height: `h-{n}` → height in px
- Padding: size-specific `px-{n}` / `py-{n}` → padding overrides
- Gap: size-specific `gap-{n}` → gap override
- Font: size-specific `text-{size}` → fontSize override

**Step D — Compose Pencil node tree:**
- Root frame with `reusable: true`, base properties from Step A
- Apply default variant colors from Step B
- Set default size dimensions from Step C
- Add child nodes for sub-components (text, icons, slots)
- Mark content areas with `placeholder: true`

**Step E — Cross-reference shadcn digest:**
- Verify the built component follows digest composition rules:
  - Card: uses full Header/Content/Footer structure (not everything in one frame)
  - Form: uses FieldGroup + Field pattern (label + control + description)
  - Icons: 16x16 default, no sizing overrides
  - Buttons: correct variant mapping (Default/Secondary/Outline/Ghost/Destructive)
  - Overlays: correct type per decision tree (Dialog vs Sheet vs AlertDialog vs Drawer)

**CRITICAL:** All colors MUST use variable references (`"$--primary"`, `"$--muted"`, etc.), NEVER hardcoded hex values. Text nodes MUST have explicit `fill` property for their color.
</action>

---

## 3b.4 Build via batch_design

<action>Find placement space on canvas:
```
mcp__pencil__find_empty_space_on_canvas(filePath, width, height)
```
Place new components away from existing content to avoid overlap.
</action>

### Template A — Simple Component (e.g., Switch, Progress, Separator)

Single batch_design call, 3-5 operations:

```javascript
// Example: Progress bar
root=I(document,{type:"frame",name:"Progress",reusable:true,width:320,height:8,
  cornerRadius:[9999,9999,9999,9999],fill:"$--muted",clip:true,
  layout:"horizontal"})
bar=I(root,{type:"frame",name:"ProgressBar",width:192,height:"fill_container",
  fill:"$--primary",cornerRadius:[9999,9999,9999,9999]})
```

### Template B — Medium Component with Variants (e.g., Alert)

Build default variant first, then copy + override for additional variants:

```javascript
// Call 1: Build default Alert
alert=I(document,{type:"frame",name:"Alert/Default",reusable:true,
  width:400,layout:"vertical",padding:[12,16,12,16],gap:4,
  cornerRadius:[14,14,14,14],
  stroke:{fill:"$--border",thickness:1,align:"inside"},
  fill:"$--card"})
title=I(alert,{type:"text",name:"AlertTitle",content:"Alert Title",
  fontSize:14,fontWeight:"500",fill:"$--foreground",
  width:"fill_container"})
desc=I(alert,{type:"text",name:"AlertDescription",content:"Alert description text goes here.",
  fontSize:14,fontWeight:"400",fill:"$--foreground",
  width:"fill_container"})

// Call 2: Copy for destructive variant (if needed for this screen)
destAlert=C(alert,{name:"Alert/Destructive",reusable:true,
  fill:"$--destructive",opacity:0.1,
  stroke:{fill:"$--destructive",thickness:1,align:"inside"},
  descendants:{
    title:{fill:"$--destructive"},
    desc:{fill:"$--destructive"}
  }})
```

**Variant copy pattern:**
1. Build the default variant with full structure
2. Use `C()` (copy) for additional variants
3. Override only the properties that differ (colors, sizes)
4. Use `descendants` to override child node properties

### Template C — Complex Component with Sub-Components (e.g., Table, Accordion)

Build sub-components as separate reusable nodes first, then compose:

```javascript
// Call 1: Build leaf sub-components
tableCell=I(document,{type:"frame",name:"TableCell",reusable:true,
  width:160,height:40,padding:[8,12,8,12],layout:"horizontal",
  alignItems:"center"})
cellText=I(tableCell,{type:"text",name:"CellText",content:"Cell",
  fontSize:14,fill:"$--foreground"})

tableHeaderCell=C(tableCell,{name:"TableHeaderCell",reusable:true,
  fill:"$--muted",descendants:{cellText:{fontWeight:"500"}}})

// Call 2: Compose parent
tableRow=I(document,{type:"frame",name:"TableRow",reusable:true,
  width:"fill_container",height:40,layout:"horizontal",
  stroke:{fill:"$--border",thickness:1,align:"inside"}})
// ... add cell refs

// Call 3: Compose full Table
table=I(document,{type:"frame",name:"Table",reusable:true,
  width:600,layout:"vertical",
  cornerRadius:[14,14,14,14],
  stroke:{fill:"$--border",thickness:1,align:"inside"},
  clip:true})
// ... add header row ref, body rows
```

**Complex component rules:**
- Max 25 ops per batch_design call — split into sub-component batches
- Build leaves first (cells, items), then rows/groups, then container
- Each sub-component gets `reusable: true` for independent reuse
- Use `{type:"ref", ref:"subComponentId"}` to compose parent from children

---

## 3b.5 Validate

<action>After building each component:

1. **Screenshot** each new component:
```
mcp__pencil__get_screenshot(filePath, nodeId)
```

2. **Verify visually:**
- Colors come from variables (not hardcoded hex) — should respond to theme changes
- Typography is on-scale (12, 14, 16, 20, 24, 30 — no off-scale sizes)
- cornerRadius matches the project's preset radius scale (e.g., 8, 11, 14, 20, or 9999)
- Text nodes have explicit `fill` property (not inherited — Pencil requires it)
- Layout direction and spacing look correct
- Slots/placeholders are clearly defined

3. **Fix issues** with `batch_design` U() operations:
```javascript
U(nodeId, {property: correctedValue})
U(nodeId+"/childId", {fill: "$--muted-foreground"})
```

4. **Re-screenshot** after fixes to confirm.
</action>

---

## 3b.6 Register

<action>For each new component built:

**1. Update screen-log.yaml** — add to `component_ids:` section:
```yaml
component_ids:
  # ... existing components ...
  {ComponentName}: "{nodeId}"
```

**2. Document in design-playbook.md** — append component internals:
```markdown
### {ComponentName} ({nodeId})

{Brief description of the component and its purpose}

**Variants built:** {list}
**Internal structure:**
- {childName} ({childId}): {purpose}
- {childName} ({childId}): {purpose}

**Slot/placeholder:** {slotId} — {where content goes}

**Override examples:**
```
// Change text content
U(instanceId+"/childId", {content: "New text"})

// Switch to destructive variant colors
U(instanceId, {fill: "$--destructive"})
U(instanceId+"/titleId", {fill: "$--destructive-foreground"})
```

**CVA variants available but not yet built:**
- {variant}: {Tailwind classes} — build with C(defaultId, {overrides})
```
</action>

---

## 3b.7 Continue to Design

<output>
Component build complete:
- Built: {list of components built with IDs}
- Registered in screen-log and playbook
- Ready for screen composition
</output>

<action>Read fully and follow: `./steps/step-04-design.md`</action>
