# Pencil MCP Cheatsheet

All Pencil MCP operations used in the wireframe-to-hifi skill, with examples.

---

## get_editor_state

Check the current Pencil editor state, including open files and schema.

```
mcp__pencil__get_editor_state({ include_schema: true })
```

**Used in:** Step 1 (check if .pen exists), Step 2 (verify setup)

**Returns:** Active file path, selection state, available node types, and full schema when `include_schema=true`.

---

## open_document

Open an existing .pen file or create a new one.

```
mcp__pencil__open_document("path/to/file.pen")    // Open existing
mcp__pencil__open_document("new")                   // Create new empty file
```

**Used in:** Step 2 (create design system file), Step 4 (open for editing)

---

## batch_get

Retrieve nodes by searching patterns or reading specific node IDs.

```
// Search by pattern
mcp__pencil__batch_get({ patterns: ["name:Button*"], nodeIds: [] })

// Read specific nodes
mcp__pencil__batch_get({ patterns: [], nodeIds: ["abc123", "def456"] })

// Get top-level children
mcp__pencil__batch_get({ patterns: [], nodeIds: [] })
```

**Used in:** Step 3 (discover components), Step 5 (find node IDs for fixes)

---

## batch_design

The primary design operation. Execute multiple insert/copy/update/replace/move/delete operations in a single call. **Max 25 operations per call.**

### Insert — `I(parent, properties)`

Create a new node inside a parent:

```javascript
// Frame
frame1=I("document",{type:"frame",name:"Login Screen",width:1440,height:900,
  layout:"vertical",fill:"$--background"})

// Text
title=I(frame1,{type:"text",content:"Welcome Back",fontSize:24,fontWeight:"600",
  fill:"$--foreground"})

// Icon
icon=I(frame1,{type:"icon_font",icon:"mail",width:16,height:16,
  fill:"$--muted-foreground"})
```

### Copy — `C(sourceId, parent, overrides)`

Copy an existing node with property overrides:

```javascript
// Copy a component with descendant overrides
btn2=C("VSnC2","parent1",{name:"Submit Button",
  descendants:{"8tnXG":{content:"Submit"}}})
```

### Update — `U(nodeId, properties)`

Modify properties of an existing node:

```javascript
U("nodeId",{fill:"$--primary",width:200})
U("nodeId/childId",{content:"Updated text"})
```

### Replace — `R(nodeId, properties)`

Replace a node entirely (keeps position in parent):

```javascript
R("parentId/childId",{type:"frame",layout:"horizontal",gap:8,
  height:36,cornerRadius:[11,11,11,11]})
```

### Delete — `D(nodeId)`

Remove a node:

```javascript
D("nodeId")
```

### Move — `M(nodeId, newParent)`

Move a node to a different parent:

```javascript
M("nodeId","newParentId")
```

### Image — `G(nodeId, url)`

Set an image on a node from a URL:

```javascript
G("imageNodeId","https://example.com/photo.jpg")
```

**Used in:** Steps 2, 3b, 4, 5 (all design operations)

---

## set_variables

Set design token variables on a .pen file:

```
mcp__pencil__set_variables({
  filePath: "path/to/file.pen",
  variables: {
    "--background": { "Light": "#ffffff", "Dark": "#0a0a0a" },
    "--primary": { "Light": "#497d00", "Dark": "#3c6300" },
    "--foreground": { "Light": "#0a0a0a", "Dark": "#fafafa" }
  }
})
```

**Used in:** Step 2 (design system setup)

Variables are referenced in designs with `$` prefix: `fill: "$--primary"`

---

## get_screenshot

Capture a visual screenshot of a specific node:

```
mcp__pencil__get_screenshot({
  filePath: "path/to/file.pen",
  nodeId: "screenNodeId"
})
```

**Used in:** Step 5 (validation), Step 3b (component verification)

**Important:** Both `filePath` AND `nodeId` are required. The nodeId specifies which frame to capture.

---

## export_nodes

Export nodes as PNG/JPEG/WebP/PDF:

```
mcp__pencil__export_nodes({
  filePath: "path/to/file.pen",
  outputDir: "path/to/exports/",
  nodeIds: ["screenNodeId"],
  format: "png",
  scale: 2
})
```

**Used in:** Step 6 (final export)

Files are named using node IDs. Rename after export for human-readable names.

---

## get_guidelines

Load design system rules and guidelines from Pencil:

```
mcp__pencil__get_guidelines({ category: "table" })
mcp__pencil__get_guidelines({ category: "layout" })
```

**Used in:** Step 4 (before building tables or complex layouts)

---

## search_all_unique_properties

Audit properties across all descendants of a node:

```
mcp__pencil__search_all_unique_properties({
  parents: ["screenNodeId"],
  properties: ["fontSize", "cornerRadius", "fillColor"]
})
```

**Used in:** Step 5 (compliance check — find off-scale fonts, non-preset radii, hardcoded colors)

---

## snapshot_layout

Detect layout problems (overlaps, clipping, misalignment):

```
mcp__pencil__snapshot_layout({
  filePath: "path/to/file.pen",
  parentId: "screenNodeId",
  maxDepth: 2,
  problemsOnly: true
})
```

**Used in:** Step 5 (layout validation)

Returns only nodes with problems when `problemsOnly=true`. Empty result means clean layout.

---

## find_empty_space_on_canvas

Find available space on the canvas for placing new components:

```
mcp__pencil__find_empty_space_on_canvas({
  filePath: "path/to/file.pen",
  width: 400,
  height: 300
})
```

**Used in:** Step 3b (place new components away from existing content)

---

## replace_all_matching_properties

Bulk update properties across multiple nodes:

```
mcp__pencil__replace_all_matching_properties({
  filePath: "path/to/file.pen",
  match: { "fillColor": "#ff0000" },
  replace: { "fill": "$--destructive" }
})
```

**Used in:** Step 5 (fix hardcoded colors across entire design)

---

## get_variables

Read current design token variables from a .pen file:

```
mcp__pencil__get_variables({ filePath: "path/to/file.pen" })
```

**Used in:** Step 5 (dark mode validation — check theme state)
