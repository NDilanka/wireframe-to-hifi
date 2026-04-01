# Step 4: Execute Pencil MCP Design

**Goal:** Build the HiFi screen in Pencil using batch_design operations, following the composition plan from Step 3.

---

## Pencil MCP API Reference (for this step)

**`batch_design` critical rules:**
- `filePath` (string, required): absolute path to the .pen file
- `operations` (string, required): multi-line string with one operation per line (JS-like syntax)
- Every `I()`, `C()`, `R()` MUST have a binding name: `foo=I(...)`
- `document` is a predefined binding for the document root — use ONLY for top-level screen frames
- Do NOT create `id` properties — IDs are auto-generated
- Do NOT reuse binding names across different batch_design calls
- Max 25 operations per call — split by visual region if needed
- On error, ALL operations in the batch roll back
- `placeholder:true` marks a frame as a container for future child content
- Component instances: `{type:"ref", ref:"<componentId>"}`
- Override instance descendants: `U(instanceBinding+"/descendantId", {property: value})`
- Do NOT use `U()` on descendants of a `C()` in the same batch — copied nodes get new IDs. Instead, use the `descendants` property in the Copy itself.

**Operation syntax reference:**
```javascript
// Insert a new node into parent
binding=I("parentId",{type:"frame",name:"MyFrame",layout:"vertical",gap:16})

// Insert component instance
card=I("parentId",{type:"ref",ref:"ContentCardComponentId"})

// Update existing node properties (NOT children)
U("existingNodeId",{fill:"$--primary",width:"fill_container"})

// Update component instance descendant
U(card+"/labelTextId",{content:"New Label"})

// Replace a node entirely
newNode=R("existingNodeId",{type:"text",content:"Replaced"})

// Copy a node (use descendants for child overrides, NOT separate U calls)
copy=C("sourceNodeId","parentId",{descendants:{"childId":{content:"Override"}}})

// Delete a node
D("nodeId")

// Move a node to new parent
M("nodeId","newParentId",0)

// Generate/apply image to a frame
G("frameNodeId","stock","modern office workspace")
```

---

## 4.0 Load Design Context

<action>Load Pencil design guidelines and shadcn rules before composing:

1. **Pencil composition guidelines:**
   ```
   mcp__pencil__get_guidelines(topic="design-system")
   ```
   This returns Pencil-specific composition rules for the active design system.

2. **Platform-specific guidelines** (conditional):
   - For web app screens: `mcp__pencil__get_guidelines(topic="web-app")`
   - For mobile/PWA screens: `mcp__pencil__get_guidelines(topic="mobile-app")`

   Apply the relevant platform guidelines to layout decisions.

3. **shadcn rules digest** (if not already loaded in Step 3):
   ```
   Read: ./refs/shadcn-rules-digest.md
   ```
   Keep the digest's Card, Form, Button, and Hierarchy rules in context for Phase A-C below.
</action>

---

## 4.0b Proven Layout Templates

Use these battle-tested templates for common screen types. Each has been validated across multiple screens.

### Template: Sidebar + Content (Dashboard/Settings)
```javascript
scr=I(document,{type:"frame",name:"SCR-XXX",width:1440,height:900,layout:"horizontal",fill:"$--background",theme:{"Mode":"Light"},placeholder:true,x:X,y:Y})
sb=I(scr,{type:"ref",ref:"PV1ln",height:"fill_container"})
// Populate sidebar nav items into content slot 47U5w:
nav1=I(sb+"/47U5w",{type:"ref",ref:"qCCo8",width:"fill_container"}) // Active item
U(nav1+"/r6B2W",{iconFontName:"layout-dashboard"})
U(nav1+"/0Ru22",{content:"Dashboard"})
U(nav1+"/eSZOD",{enabled:false})
nav2=I(sb+"/47U5w",{type:"ref",ref:"jBcUh",width:"fill_container"}) // Default item
U(nav2+"/r6B2W",{iconFontName:"settings"})
U(nav2+"/0Ru22",{content:"Settings"})
U(nav2+"/eSZOD",{enabled:false})
// For badge counts, replace trailing icon: R(nav+"/VHWXO",{type:"text",content:"12",...})
main=I(scr,{type:"frame",name:"Main",layout:"vertical",width:"fill_container",height:"fill_container(900)"})
topBar=I(main,{type:"frame",layout:"horizontal",height:56,width:"fill_container",padding:[0,24,0,24],alignItems:"center",justifyContent:"space_between",stroke:{align:"inside",fill:"$--border",thickness:{bottom:1}}})
```

### Template: Dialog Modal (Create/Edit Forms)
```javascript
scr=I(document,{type:"frame",name:"SCR-XXX Modal",width:1440,height:900,layout:"vertical",justifyContent:"center",alignItems:"center",fill:"#00000080",theme:{"Mode":"Light"},placeholder:true,x:X,y:Y})
modal=I(scr,{type:"frame",width:640,layout:"vertical",gap:24,fill:"$--card",cornerRadius:[20,20,20,20],padding:24,height:"fit_content"})
hdr=I(modal,{type:"frame",layout:"horizontal",width:"fill_container",justifyContent:"space_between",alignItems:"center"})
title=I(hdr,{type:"text",content:"Modal Title",fontSize:20,fontWeight:"600",fill:"$--foreground",fontFamily:"Inter"}) // fontFamily should match {{config.design_system.font_family}}
closeIco=I(hdr,{type:"icon_font",iconFontFamily:"lucide",iconFontName:"x",width:20,height:20,fill:"$--muted-foreground"})
// Footer: justifyContent:"end" for single-form, "space_between" for wizard (back+next)
```

### Template: Dropdown/Popover Overlay
```javascript
// Add as child of screen frame with layoutPosition:absolute
dd=I(scr,{type:"frame",layoutPosition:"absolute",x:8,y:56,width:264,layout:"vertical",fill:"$--card",cornerRadius:[14,14,14,14],stroke:{fill:"$--border",thickness:1,align:"inside"},padding:4,gap:4,effect:{type:"shadow",shadowType:"outer",blur:16,offset:{x:0,y:4},color:"#00000019"}})
```

### Template: Kanban Board (4 columns)
```javascript
board=I(contentArea,{type:"frame",layout:"horizontal",gap:12,width:"fill_container",height:"fill_container"})
col=I(board,{type:"frame",layout:"vertical",gap:8,width:"fill_container",fill:"$--muted",cornerRadius:[14,14,14,14],padding:12})
colTitle=I(col,{type:"text",content:"TO DO · 8",fontSize:12,fontWeight:"500",fill:"$--muted-foreground",fontFamily:"Inter"}) // fontFamily should match {{config.design_system.font_family}}
// Task cards inside column:
card=I(col,{type:"frame",layout:"vertical",gap:8,fill:"$--card",cornerRadius:[14,14,14,14],padding:12,stroke:{fill:"$--border",thickness:1,align:"inside"},width:"fill_container"})
```

### Template: Large Split-View Modal (Tree + Editor)
```javascript
scr=I(document,{type:"frame",name:"SCR-XXX Split Modal",width:1440,height:900,layout:"vertical",justifyContent:"center",alignItems:"center",fill:"#00000080",theme:{"Mode":"Light"},placeholder:true,x:X,y:Y})
modal=I(scr,{type:"frame",width:1200,layout:"vertical",gap:0,fill:"$--card",cornerRadius:[20,20,20,20],height:"fit_content(780)",clip:true})
// Header + separator here...
split=I(modal,{type:"frame",layout:"horizontal",width:"fill_container",height:560,gap:0}) // EXPLICIT height — fill_container collapses in fit_content parent
leftP=I(split,{type:"frame",layout:"vertical",width:460,height:560,fill:"$--muted",padding:16,gap:8})
rightP=I(split,{type:"frame",layout:"vertical",width:"fill_container",height:560,padding:[20,24],gap:16})
// Footer here...
```

### Template: Data Table (with shadcn components)
```javascript
// MUST call get_guidelines(topic="table") first for Pencil table rules
// MUST use Table + Row components — never manual frames
tbl=I(contentArea,{type:"ref",ref:"bG7YL",width:"fill_container",height:"fill_container"})
// Header row: muted bg, 12px/500 column labels
hdr=I(tbl,{type:"ref",ref:"LoAux",width:"fill_container",fill:"$--muted",padding:[10,16,10,16]})
hTitle=I(hdr,{type:"text",content:"Title",fontSize:12,fontWeight:"500",fill:"$--muted-foreground",fontFamily:"Inter",textGrowth:"fixed-width",width:"fill_container"}) // fontFamily should match {{config.design_system.font_family}}
hStatus=I(hdr,{type:"text",content:"Status",fontSize:12,fontWeight:"500",fill:"$--muted-foreground",fontFamily:"Inter",textGrowth:"fixed-width",width:80})
// Data rows: title=14px/500 (focal point), metadata=12px muted
row=I(tbl,{type:"ref",ref:"LoAux",width:"fill_container",padding:[12,16,12,16]})
rTitle=I(row,{type:"text",content:"Task name",fontSize:14,fontWeight:"500",fill:"$--foreground",fontFamily:"Inter",textGrowth:"fixed-width",width:"fill_container"})
// Status badges: fit_content pill INSIDE fixed-width cell wrapper
cell=I(row,{type:"frame",width:80,height:"fill_container",alignItems:"center"})
badge=I(cell,{type:"frame",cornerRadius:[9999,9999,9999,9999],fill:"$--muted",padding:[2,10,2,10]})
badgeT=I(badge,{type:"text",content:"Done",fontSize:12,fontWeight:"500",fill:"$--primary"})
// Assignee: avatar(20x20) + name(12px muted) — avatar identifies, name is supporting
avCell=I(row,{type:"frame",layout:"horizontal",gap:8,alignItems:"center",width:120,clip:true})
// Unassigned: use user-plus icon, NOT dashed circle
unassF=I(row,{type:"frame",width:120,alignItems:"center"})
unassI=I(unassF,{type:"icon_font",iconFontFamily:"lucide",iconFontName:"user-plus",width:16,height:16,fill:"$--muted-foreground"})
```

### Template: Tabbed Settings Page
```javascript
// Insert Tabs component — MUST override cornerRadius
tabs=I(contentArea,{type:"ref",ref:"PbofX",width:"fit_content"})
U(tabs,{cornerRadius:[11,11,11,11],padding:5,height:42}) // Override boxy defaults
tab1=I(tabs,{type:"ref",ref:"coMmv"}) // Active tab
U(tab1,{cornerRadius:[8,8,8,8],padding:[6,16,6,16]})
U(tab1+"/qYQHc",{content:"General"})
tab2=I(tabs,{type:"ref",ref:"QY0Ka"}) // Inactive tab
U(tab2,{cornerRadius:[8,8,8,8],padding:[6,16,6,16]})
U(tab2+"/qYQHc",{content:"Members"})
// Form card below tabs:
card=I(contentArea,{type:"frame",layout:"vertical",gap:24,fill:"$--card",cornerRadius:[20,20,20,20],padding:24,width:"fill_container",stroke:{fill:"$--border",thickness:1,align:"inside"}})
```

---

## 4.1 Open or Create the Screen's .pen File

<action>Determine the output category for this screen:
  - Determine the appropriate category folder based on your project's screen taxonomy (e.g., auth/, dashboard/, settings/, admin/, etc.)
</action>

<action>Call `mcp__pencil__open_document(filePathOrTemplate="new")` to create a new .pen file for this screen.

**NOTE:** `open_document` only accepts `"new"` (blank document) or an absolute path to an EXISTING .pen file. It does not accept a path for a new file to be created at. The document will be saved/referenced by the filePath parameter in subsequent tool calls.
</action>

---

## 4.2 Set Up Design Tokens in This Document

<action>Call `mcp__pencil__set_variables()` to apply your project's design tokens to this document.

You can either:
- Copy the variable configuration from the design system .pen file (`{{design_system_pen}}`) using `get_variables`, then `set_variables` on this file
- Or set them fresh using the same variable format from Step 2.4

This ensures the screen uses the same design tokens.
</action>

---

## 4.3 Load Available Components

<action>If the design system .pen has reusable components, check if they can be referenced from this document.

Call `mcp__pencil__batch_get()` on the design system .pen (`{{design_system_pen}}`) to list all reusable components:
```json
{
  "filePath": "{{design_system_pen}}",
  "patterns": [{"reusable": true}],
  "readDepth": 2,
  "searchDepth": 3
}
```

Store the component IDs. When building this screen, you can either:
- Copy components from the design system into this document using `C()` operations
- Or rebuild them directly (simpler for initial screens)

The `screen_log` file contains the component ID mapping from Step 2.
</action>

---

## 4.4 Phase A — Build Screen Structure

**Target: ~8-12 operations in one batch_design call**

Based on the composition plan's layout type, create the screen shell.

### For sidebar+content screens (most dashboard pages):

<action>Call `mcp__pencil__batch_design(filePath="<path>", operations="...")` with:

```javascript
// Create page frame on document root
screen=I(document,{type:"frame",name:"SCR-XXX Screen Title",width:1440,height:900,layout:"horizontal"})

// Sidebar (240px, vertical, card background)
sidebar=I(screen,{type:"frame",name:"Sidebar",width:240,height:"fill_container",layout:"vertical",fill:"$--card",padding:16,gap:8})
logoArea=I(sidebar,{type:"frame",name:"Logo",height:48,width:"fill_container",layout:"horizontal",gap:8})
logoText=I(logoArea,{type:"text",content:"App Name",fontSize:20,fontWeight:"600",fill:"$--primary"})
navArea=I(sidebar,{type:"frame",name:"Nav",layout:"vertical",gap:2,height:"fill_container"})
// Add nav items - highlight active one
navItem1=I(navArea,{type:"frame",layout:"horizontal",gap:8,padding:8,cornerRadius:[11,11,11,11],fill:"$--primary"})
navLabel1=I(navItem1,{type:"text",content:"Active Section",fontSize:14,fill:"$--primary-foreground"})

// Main content area
main=I(screen,{type:"frame",name:"Main",layout:"vertical",width:"fill_container",height:"fill_container"})
topbar=I(main,{type:"frame",name:"TopBar",height:56,width:"fill_container",layout:"horizontal",padding:[0,24,0,24],gap:16})
breadcrumb=I(topbar,{type:"text",content:"Section / Page Title",fontSize:14,fill:"$--muted-foreground"})
header=I(main,{type:"frame",name:"PageHeader",width:"fill_container",padding:[16,24,16,24],layout:"horizontal",gap:16})
title=I(header,{type:"text",content:"Page Title",fontSize:30,fontWeight:"600",fill:"$--foreground"})
content=I(main,{type:"frame",name:"Content",placeholder:true,width:"fill_container",height:"fill_container",padding:24,layout:"vertical",gap:24})
```

**IMPORTANT:** Store the `screen` binding's returned node ID — it's needed for screenshots and exports later.
</action>

### For modal screens:

<action>Call batch_design with:
```javascript
backdrop=I(document,{type:"frame",name:"SCR-XXX Modal",width:1440,height:900,fill:"rgba(0,0,0,0.5)"})
modal=I(backdrop,{type:"frame",name:"Modal",width:480,layout:"vertical",fill:"$--card",cornerRadius:20,padding:24,gap:16})
modalHeader=I(modal,{type:"frame",layout:"horizontal",width:"fill_container",gap:8})
modalTitle=I(modalHeader,{type:"text",content:"Modal Title",fontSize:20,fontWeight:"600",fill:"$--foreground"})
modalBody=I(modal,{type:"frame",name:"ModalBody",placeholder:true,layout:"vertical",gap:16,width:"fill_container"})
modalFooter=I(modal,{type:"frame",layout:"horizontal",gap:8,width:"fill_container"})
```
</action>

### For mobile/PWA screens:

<action>Call batch_design with:
```javascript
phone=I(document,{type:"frame",name:"SCR-XXX PWA",width:390,height:844,layout:"vertical",fill:"$--background"})
statusBar=I(phone,{type:"frame",height:44,width:"fill_container"})
contentArea=I(phone,{type:"frame",name:"Content",placeholder:true,width:"fill_container",height:"fill_container",layout:"vertical",padding:16,gap:16})
bottomNav=I(phone,{type:"frame",height:56,width:"fill_container",layout:"horizontal",gap:0,fill:"$--card"})
```
</action>

<action>**Store the root screen frame's node ID** (returned from the first I() operation). You will need this for:
  - `get_screenshot(nodeId=...)` in Step 5
  - `export_nodes(nodeIds=[...])` in Step 6

  Store as {{screen_node_id}}.
</action>

---

## Visual Hierarchy via Composition (not font sizes)

> **Core principle:** Hierarchy comes from component structure > semantic colors > spacing > font weight > font size. Do NOT bump font sizes to create hierarchy — that breaks the design system's typography scale.

### Hierarchy tools (in order of impact):

1. **Card sections** — CardHeader/CardContent/CardFooter create visual zones. Don't flatten content into a single frame. The padding + gap between sections IS the hierarchy.
2. **Semantic color contrast** — `$--foreground` (primary text) vs `$--muted-foreground` (secondary text). This single distinction creates strong hierarchy without touching font sizes.
3. **Separator component** — Insert between content groups. A thin 1px line creates clear visual grouping.
4. **Spacing** — gap-6 (24px) between major sections, gap-4 (16px) within sections, gap-2 (8px) for tight groups. Larger gaps = more visual separation = hierarchy.
5. **Font weight** — 600 for headings, 500 for labels/badges, 400 for body. Weight differences within the same size create subtle hierarchy.
6. **Font size** — LAST resort. Only use sizes from the typography scale (30/24/20/16/14/12). Never invent sizes like 28px or 18px.

### Button variant hierarchy (for action areas):

```
Filled primary ($--primary bg)  → Primary CTA ("Resend Email", "Submit")
Outline ($--border stroke)      → Secondary action ("Open Email App")
Ghost (no bg, no border)        → Tertiary/links ("Back to Login")
Text link ($--muted-foreground)  → Inline navigation, footer links
```

### Common anti-patterns:

- Adding oversized icons for "visual weight" — use Badge or semantic color instead
- Bumping title font size beyond the scale — 24px H2 is correct for card titles
- Using fontWeight "500" on body text for emphasis — use `$--foreground` vs `$--muted-foreground` color distinction instead
- Skipping Separator — without it, adjacent content groups blur together
- Using `$--primary` circles for informational numbered steps — reserve `$--primary` for actionable elements. Use `$--muted` bg for decorative/informational indicators.

### Pencil Engine Gotchas (Hard-Won Lessons)

- **M() requires actual node IDs** — `M("nodeId","parent",index)` does NOT accept binding names. Insert first, then Move in a subsequent batch_design call using the returned node ID.
- **`alignItems` only supports** `"start"`, `"center"`, `"end"` — NOT `"stretch"`. If you need stretch behavior, use `width:"fill_container"` on children.
- **`fontFamily:"monospace"` is invalid** — Pencil only supports named fonts like `"Inter"`. For monospace-look text, use your configured font (`{{config.design_system.font_family}}`) with `letterSpacing:0.5` and smaller fontSize.
- **Input Group label hiding** — To fully hide the label on Input Group (`1415a`), disable BOTH the label text (`+"/BX0XX"`, `enabled:false`) AND the label wrapper frame (`+"/QRy7x"`, `enabled:false`). Hiding only BX0XX leaves an empty frame taking vertical space.
- **Radio label hiding** — To hide the built-in label on Radio (`LbK20`/`D9Y8K`), disable `+"/GPiWl"` (`enabled:false`). Use when building custom info frames next to the radio (name + badge + metadata).
- **Checkbox label hiding** — To fully hide on Checkbox (`ovuDP`/`J7Uph`), disable BOTH text `+"/15v9d"` AND wrapper `+"/dszbm"`. The wrapper has `width:fit_content(69)` — disabling only the text leaves an invisible ~69px frame eating horizontal space.
- **Multi-line list items** — When radio/checkbox rows have multi-line content (name + badge row + description), use `alignItems:"start"` on the row frame. Default horizontal centering makes the control float mid-content.
- **`fill_container` height in `fit_content` parent** — When a modal uses `height:"fit_content(N)"`, child frames with `height:"fill_container"` collapse to 0px. The fallback only applies when there's no layout parent. Fix: use explicit heights (e.g., `height:560`) on split-view panels inside fit_content modals.
- **Ghost button (3f2VW) has unique descendant IDs** — Icon frame: `+"/AeXMI"`, Label: `+"/UZfKV"`. These differ from Default (8jVfJ/8tnXG) and Outline (l8v2I/poRwU). Always check descendants before using U() on button variants.
- **Icon name `alert-triangle` does NOT work** — Use `triangle-alert` instead. Always check the verified icon list in `refs/shadcn-rules-digest.md`.

Reference `./refs/shadcn-rules-digest.md` for Card/Form/Overlay/Button patterns.

### shadcn Enforcement Rules (apply in all phases)

- **Card padding**: Card root gets `padding:[24,0,24,0]` (py-6) + `gap:24`. Card sections get `padding:[0,24,0,24]` (px-6). Never flatten into single padding on root.
- **Separator pattern**: Insert `{type:"frame", height:1, fill:"$--border", width:"fill_container"}` between content groups that need visual separation.
- **Typography scale**: Only use 12/14/16/20/24/30. Never invent sizes like 18 or 28.
- **Text fill required**: Every text node MUST have explicit `fill` property — Pencil does not inherit text color.
- **Icon sizing**: 16x16 default in Pencil. Do not override icon sizes inside components.
- **Hierarchy via composition**: Prefer Card sections > semantic colors > spacing > weight over bumping font sizes.

---

## Design Token Quick Reference (for all phases)

```
Fills:    $--background  $--card  $--muted  $--primary  $--secondary  $--popover
Text:     $--foreground  $--muted-foreground  $--primary-foreground  $--card-foreground
Borders:  $--border  $--input
Semantic: $--success  $--warning  $--destructive
Domain:   Add your project's domain-specific tokens here if needed.
Font:     fontFamily:"{{config.design_system.font_family}}" for ALL text

Typography: 30px/600 = page titles (H1)
            24px/600 = card titles (H2)
            20px/600 = section headings (H3)
            16px/400 = body text
            14px/400 = secondary text, buttons (Small)
            12px/500 = labels, badges (XS)
Hierarchy:  Don't change font sizes for hierarchy.
            Use: component sections > semantic colors > spacing > weight

Radii:    11 = buttons/inputs/badges (rounded-md)
          20 = cards/modals/dialogs (rounded-xl)
           8 = checkboxes (rounded-sm)
Sizes:    h-9=36px (buttons/inputs), h-8=32px (sm), h-10=40px (lg)
Padding:  Card sections: [0,24,0,24] (px-6 horizontal only)
          Card root: [24,0,24,0] (py-6 vertical only), gap:24
```

---

### Form Pattern Templates (for screens with forms)

**Vertical form (default — auth, dialogs, creation flows):**
```javascript
fieldGroup=I(parentId,{type:"frame",name:"FieldGroup",layout:"vertical",gap:16,width:"fill_container"})
field1=I(fieldGroup,{type:"frame",name:"Field",layout:"vertical",gap:6,width:"fill_container"})
label1=I(field1,{type:"text",content:"Email",fontSize:14,fontWeight:"500",fill:"$--foreground"})
input1=I(field1,{type:"frame",name:"Input",height:36,width:"fill_container",cornerRadius:[11,11,11,11],stroke:{fill:"$--input",thickness:1,align:"inside"},fill:"$--background",padding:[0,12,0,12],layout:"horizontal",alignItems:"center"})
placeholder1=I(input1,{type:"text",content:"you@example.com",fontSize:14,fill:"$--muted-foreground"})
```

**Settings page (horizontal fields — label left, control right):**
```javascript
settingsField=I(parentId,{type:"frame",name:"Field-Horizontal",layout:"horizontal",gap:16,width:"fill_container",alignItems:"center"})
settingsLabel=I(settingsField,{type:"frame",layout:"vertical",gap:2,width:"fill_container"})
settingsTitle=I(settingsLabel,{type:"text",content:"Dark Mode",fontSize:14,fontWeight:"500",fill:"$--foreground"})
settingsDesc=I(settingsLabel,{type:"text",content:"Toggle dark color scheme",fontSize:14,fill:"$--muted-foreground"})
settingsControl=I(settingsField,{type:"frame",name:"Switch",width:44,height:24,cornerRadius:[9999,9999,9999,9999],fill:"$--primary"})
```

---

## 4.5 Phase B — Populate Content

**Target: ~10-20 operations per call. May need 2+ calls for complex screens.**

<action>Following the composition plan's "Content Regions" section, populate each region top-to-bottom, left-to-right.

For each content region, use the `content` frame ID (the `placeholder:true` frame) as the parent.

**Example — Stats row + Data table:**
```javascript
// Stats row
statsRow=I("contentFrameId",{type:"frame",layout:"horizontal",gap:16,width:"fill_container"})
stat1=I(statsRow,{type:"frame",layout:"vertical",gap:4,padding:16,fill:"$--card",cornerRadius:20,width:"fill_container"})
stat1Label=I(stat1,{type:"text",content:"Total Projects",fontSize:14,fill:"$--muted-foreground"})
stat1Value=I(stat1,{type:"text",content:"24",fontSize:30,fontWeight:"600",fill:"$--foreground"})
stat2=I(statsRow,{type:"frame",layout:"vertical",gap:4,padding:16,fill:"$--card",cornerRadius:20,width:"fill_container"})
stat2Label=I(stat2,{type:"text",content:"Active Tasks",fontSize:14,fill:"$--muted-foreground"})
stat2Value=I(stat2,{type:"text",content:"156",fontSize:30,fontWeight:"600",fill:"$--foreground"})

// Table section
tableFrame=I("contentFrameId",{type:"frame",layout:"vertical",fill:"$--card",cornerRadius:20,width:"fill_container",padding:16,gap:0})
tableHeader=I(tableFrame,{type:"frame",layout:"horizontal",gap:16,padding:[8,0,8,0],width:"fill_container"})
col1=I(tableHeader,{type:"text",content:"Name",fontSize:12,fontWeight:"500",fill:"$--muted-foreground",width:"fill_container"})
col2=I(tableHeader,{type:"text",content:"Status",fontSize:12,fontWeight:"500",fill:"$--muted-foreground",width:100})
col3=I(tableHeader,{type:"text",content:"Updated",fontSize:12,fontWeight:"500",fill:"$--muted-foreground",width:120})
// Table rows...
```

**Use actual content from the wireframe** — match labels, numbers, and text exactly (or improve for HiFi).
</action>

<check if="operation count approaches 25">
  <action>Split remaining content into another batch_design call with FRESH binding names</action>
</check>

---

## 4.6 Phase C — Detail & Polish

**Target: ~5-10 operations if needed**

<action>Review what's been built against the composition plan. Add via batch_design:
  - Badges, status indicators, notification dots
  - Icon elements using `{type:"icon_font", icon:"icon-name"}` (check .pen schema for icon syntax)
  - Placeholder images via `G(frameId, "stock", "search keywords")`
  - Fine spacing adjustments via `U()` on existing nodes
  - Button styling: fill with `$primary`, text with `$primary-foreground`, cornerRadius
</action>

---

## 4.7 Track State for Next Steps

<action>Store these values for Steps 5-7:
  - {{screen_node_id}} = root screen frame's node ID (from Phase A)
  - {{pen_file_path}} = path to this .pen file
  - {{total_batch_design_calls}} = count of batch_design calls in this step
  - {{total_operations}} = approximate total operations across all calls
</action>

---

## 4.8 Approach B — Pencil AI Agent (Alternative for Complex Screens)

<check if="{{design_approach}} == 'B' (selected in Step 3.6)">

When the composition plan identified this as a complex screen (≥4 content regions, dashboards, admin panels), use Pencil's built-in AI agent instead of manual batch_design.

### B.1 Create target frame

<action>Call `mcp__pencil__batch_design` to create an empty named frame:

```javascript
screen=I(document,{type:"frame",name:"SCR-XXX Screen Name",width:1440,height:"fit_content(900)",fill:"$--background",placeholder:true,theme:{"Mode":"Light"}})
```

Store the returned node ID as {{screen_node_id}}.
</action>

### B.2 Create prompt node

<action>Call `mcp__pencil__batch_design` to create a prompt node next to the screen:

```javascript
prompt=I(document,{type:"prompt",content:"Design a [detailed description from composition plan] into 'SCR-XXX Screen Name' frame. Use the shadcn design system components (Sidebar, Card, DataTable, Button variants, Input groups, StatusBadge, etc.). Include: [list specific elements from wireframe analysis]. Follow the project's primary color scheme.",model:"cursor-composer",width:400,height:300,x:[screen_x + 1540],y:[screen_y]})
```

**Prompt engineering tips:**
- Reference the target frame by exact name
- List specific components to use (Sidebar, Card, DataTable, etc.)
- Describe the layout structure (sidebar+content, header+body, etc.)
- Mention specific content from wireframe (stat values, column names, section titles)
- Include the project's color direction (primary + base tones from config)
</action>

### B.3 Wait for Pencil AI to generate

<action>The Pencil AI agent will process the prompt and populate the target frame. This happens in the Pencil app — wait for it to complete.</action>

### B.4 Review and polish

<action>Call `mcp__pencil__get_screenshot(filePath, nodeId={{screen_node_id}})` to review the generated design.</action>

<action>If adjustments needed, use `batch_design` U() operations to fix:
- Text content that doesn't match the wireframe
- Spacing/alignment issues
- Missing elements
- Color corrections
</action>

### B.5 Clean up

<action>Delete the prompt node when done:
```javascript
D("promptNodeId")
```
</action>

<action>Unset placeholder on screen:
```javascript
U("screenNodeId",{placeholder:false})
```
</action>

</check>

---

## 4.9 Continue to Validation

<action>Read fully and follow: `./steps/step-05-validate.md`</action>
