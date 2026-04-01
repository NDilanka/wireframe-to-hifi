# Step 6: Export & Track

**Goal:** Export the approved design as PNG, update the screen tracking log, and provide a completion summary.

---

## Pencil MCP API Notes (for this step)

- **`export_nodes`** parameters:
  - `filePath` (string, required): path to the .pen file
  - `outputDir` (string, required): directory to write exported files to
  - `nodeIds` (string[], required): array of node IDs to export — each becomes a separate image
  - `format` (optional): "png" | "jpeg" | "webp" | "pdf" (default: png)
  - `scale` (optional): export scale factor (default: 2 for retina)
  - Files are named using node IDs as filenames

---

## 6.1 Export to PNG

<action>Ensure the exports directory exists:
  - `{{pen_output_dir}}/exports/` (create via bash if needed)
</action>

<action>Call `mcp__pencil__export_nodes(
  filePath="{{pen_file_path}}",
  outputDir="{{pen_output_dir}}/exports/",
  nodeIds=["{{screen_node_id}}"],
  format="png",
  scale=2
)`

The exported file will be named `{{screen_node_id}}.png` in the output directory.
</action>

<action>Rename the exported file to a human-readable name:
  - From: `{{pen_output_dir}}/exports/{{screen_node_id}}.png`
  - To: `{{pen_output_dir}}/exports/{{screen_id}}_{{screen_name}}.png`
  (Use bash mv command)
</action>

<check if="dark mode was validated in Step 5">
  <action>Switch to dark theme in Pencil</action>
  <action>Export dark mode variant:
  ```
  export_nodes(
    filePath="{{pen_file_path}}",
    outputDir="{{pen_output_dir}}/exports/",
    nodeIds=["{{screen_node_id}}"],
    format="png",
    scale=2
  )
  ```
  </action>
  <action>Rename to `{{screen_id}}_{{screen_name}}_dark.png`</action>
  <action>Switch back to light theme</action>
</check>

---

## 6.2 Note the .pen File Path

<action>The .pen file is managed by the Pencil editor. Note its current path for the tracking log.
  - Expected category path: `{{pen_output_dir}}/{category}/{{screen_id}}_{{screen_name}}.pen`
  - The file may need to be saved/moved to this path depending on how the Pencil editor handles file saving
</action>

---

## 6.3 Update Screen Tracking Log

<action>Read {{screen_log}} (or create if it doesn't exist)</action>

<action>Add entry for this screen:

```yaml
{{screen_id}}:
  pen_file: "{pen_file_path}"
  screen_node_id: "{{screen_node_id}}"
  export: "exports/{{screen_id}}_{{screen_name}}.png"
  dark_export: "exports/{{screen_id}}_{{screen_name}}_dark.png"  # only if dark mode exported
  date: "{{date}}"
  persona: "{{primary_persona}}"
  layout_type: "{{layout_type}}"
  complexity: "{{simple|medium|complex}}"  # simple=<15 ops, medium=15-30, complex=>30
  batch_design_calls: {{total_batch_design_calls}}
  polish_rounds: {{polish_round}}
  notes: "{{brief_notes}}"
```
</action>

<action>Increment `total_screens_completed` counter</action>
<action>Save {{screen_log}}</action>

---

## 6.4 Completion Summary

<output>
**Screen {{screen_id}} Complete**

  .pen file: `{{pen_file_path}}`
  Screen node ID: `{{screen_node_id}}`
  PNG export: `{{exports_dir}}/{{screen_id}}_{{screen_name}}.png`
  {dark_export_line if applicable}

  Complexity: {{complexity}}
  batch_design calls: {{total_batch_design_calls}}
  Polish rounds: {{polish_round}}

  **Total screens completed:** {{total_screens_completed}}
</output>

---

## 6.5 Continue to Learning

<action>Read fully and follow: `./steps/step-07-learn.md`</action>
