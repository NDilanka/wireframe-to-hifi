# Step 5: Screenshot Validation & Polish Loop

**Goal:** Visually validate the design against wireframe intent, fix issues, and get user approval.

---

## Pencil MCP API Notes (for this step)

- **`get_screenshot`** requires BOTH `filePath` AND `nodeId` — you MUST provide the specific node ID of the frame to screenshot. Use {{screen_node_id}} captured in Step 4.
- **`snapshot_layout`** takes `filePath`, optional `parentId`, `maxDepth`, and `problemsOnly` flag.
- **`batch_design` U()** for fixes — use the actual node IDs from batch_design responses or from batch_get discovery.

---

## 5.1 Capture Screenshot

<action>Call `mcp__pencil__get_screenshot(filePath="{{pen_file_path}}", nodeId="{{screen_node_id}}")` to capture the current state of the design.

If {{screen_node_id}} is not available, first call `mcp__pencil__batch_get(filePath="{{pen_file_path}}")` (no patterns — returns top-level children) to find the screen frame's ID.
</action>

---

## 5.2 Self-Assessment

Compare the screenshot against the wireframe intent from Step 3. Check each criterion:

| Criterion | Check |
|-----------|-------|
| **Content completeness** | Are all content areas from the wireframe present? |
| **Visual hierarchy** | Is the most important element the most prominent? |
| **Typography** | Are heading sizes correct (H1 > H2 > H3 > body)? |
| **Spacing** | Are gaps between sections consistent? Cards have proper padding? |
| **Alignment** | Are elements aligned within their containers? No random offsets? |
| **Colors** | Do colors match the design system? Primary blue, correct semantic colors? |
| **Readability** | Is all text readable at its intended size? Sufficient contrast? |
| **Navigation** | Is the correct sidebar item highlighted? Breadcrumbs correct? |
| **Density** | Does the information density match the target persona? |
| **Completeness** | Any placeholder text that should be real content? Missing icons? |

<action>Produce an assessment:

```
**Validation Assessment:**

Passed:
- {criterion}: {note}

Issues Found:
1. {issue description} — {fix: U/R/I operation needed}
2. {issue description} — {fix needed}

Verdict: {PASS | NEEDS_FIXES}
```
</action>

---

## 5.2b shadcn Compliance Check

<action>Verify the design follows shadcn composition rules from `./refs/shadcn-rules-digest.md`:

**Compliance table — check each criterion:**

| # | Criterion | Check | Pass? |
|---|-----------|-------|-------|
| 1 | Card structure | Every Card uses Header/Content/Footer (not flat content) | |
| 2 | Card padding | Root: py-6 + gap-24, Sections: px-6 | |
| 3 | Overlay type | Correct overlay per decision tree (Dialog/Sheet/AlertDialog/Drawer) | |
| 4 | Form pattern | Forms use FieldGroup + Field (not raw frames with labels) | |
| 5 | Button hierarchy | Primary=Default, Secondary=Outline, Tertiary=Ghost, Danger=Destructive | |
| 6 | Typography scale | Only sizes from {12, 14, 16, 20, 24, 30} | |
| 7 | Text hierarchy | Via composition > colors > spacing > weight (not font size bumps) | |
| 8 | Semantic colors | All fills use $-- variables, no hardcoded hex | |
| 9 | Separator usage | Content groups separated by Separator (1px $--border frame) | |
| 10 | Icon sizing | 16x16 default, no oversized icons for "visual weight" | |
| 11 | Component reuse | Standard shadcn components used (Alert, Badge, Skeleton, Empty) not custom markup | |

**Bulk property verification via Pencil MCP:**
```
mcp__pencil__search_all_unique_properties(
  parents=["{{screen_node_id}}"],
  properties=["fontSize","cornerRadius","fillColor"]
)
```

Flag violations:
- **Off-scale font sizes**: any fontSize NOT in {12, 14, 16, 20, 24, 30}
- **Non-preset radii**: any cornerRadius NOT in {8, 10, 11, 14, 20, 9999}
- **Hardcoded fills**: any fillColor containing `#` (should be `$--` variable references)

<check if="violations found">
  <action>Add violations to the Issues Found list in 5.2 with specific node IDs and the correct values to fix them</action>
</check>
</action>

---

## 5.3 Check Layout for Overlaps/Clipping

<action>Call `mcp__pencil__snapshot_layout(filePath="{{pen_file_path}}", parentId="{{screen_node_id}}", maxDepth=2, problemsOnly=true)`

This returns ONLY nodes with layout problems (overlapping, clipped, etc.). If empty, layout is clean.
</action>

<action if="problems found">Add them to the Issues Found list with specific node IDs to fix</action>

---

## 5.4 Fix Issues (Polish Loop)

Set {{polish_round}} = 0

<check if="verdict == NEEDS_FIXES">
  <action>Increment {{polish_round}}</action>

  <action>Call `mcp__pencil__batch_design(filePath="{{pen_file_path}}", operations="...")` with U() operations to fix identified issues.

  Example fixes:
  ```javascript
  // Fix spacing
  U("nodeId",{gap:16,padding:24})
  // Fix color
  U("textNodeId",{fill:"$muted-foreground"})
  // Fix sizing
  U("frameId",{width:"fill_container",height:120})
  // Fix alignment
  U("containerId",{layout:"horizontal",gap:8})
  ```

  Target ~3-8 operations per fix batch.
  </action>

  <action>Call `mcp__pencil__get_screenshot(filePath="{{pen_file_path}}", nodeId="{{screen_node_id}}")` to verify fixes</action>

  <action>Re-assess: are all issues resolved?</action>

  <check if="issues remain and {{polish_round}} < 3">
    <action>Repeat fix cycle</action>
  </check>

  <check if="{{polish_round}} >= 3 and issues remain">
    <output>
      After 3 polish rounds, the following issues remain:
      {list remaining issues}

      Would you like to:
      1. Accept the current state and move on
      2. Provide specific guidance on how to fix the remaining issues
    </output>
    <action>HALT — wait for user decision</action>
  </check>
</check>

---

## 5.5 Optional Dark Mode Check

<output>
  Would you like to validate the dark mode version as well?
  1. Yes — switch theme and take dark mode screenshot
  2. No — proceed with light mode only
</output>

<action>HALT — wait for user preference</action>

<check if="user wants dark mode validation">
  <action>Use `mcp__pencil__get_variables(filePath="{{pen_file_path}}")` to check current theme state</action>
  <action>If the .pen file supports theme switching, adjust theme variables for dark mode</action>
  <action>Call `mcp__pencil__get_screenshot(filePath="{{pen_file_path}}", nodeId="{{screen_node_id}}")` for dark mode</action>
  <action>Check contrast and readability in dark mode</action>
  <action if="dark mode issues found">Fix via batch_design U() operations</action>
  <action>Switch back to light theme</action>
</check>

---

## 5.6 User Final Approval

<output>
  **Final Design for {{screen_id}}: {{screen_title}}**

  {Screenshot is visible above}

  Polish rounds completed: {{polish_round}}
  Total batch_design calls: {{total_batch_design_calls}}

  Does this look good? Approve to proceed to export, or describe what you'd like changed.
</output>

<action>HALT — wait for user approval or change requests</action>

<check if="user requests changes">
  <action>Apply requested changes via batch_design U()/I()/R()/D() operations</action>
  <action>Take new screenshot: `get_screenshot(filePath, nodeId={{screen_node_id}})`</action>
  <action>Re-present for approval</action>
</check>

---

## 5.7 Continue to Export

<action>Read fully and follow: `./steps/step-06-export.md`</action>
