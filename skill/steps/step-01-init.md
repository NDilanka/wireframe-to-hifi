# Step 1: Initialize & Resolve Screen

**Goal:** Load configuration, accumulated design knowledge, and determine which screen to convert.

---

## 1.1 Resolve Target Screen

<check if="user provided a screen ID (e.g., SCR-003) in the invocation or conversation">
  <action>Store as {{screen_id}} (e.g., "SCR-003")</action>
  <action>Search {{wireframes_dir}} for files matching pattern `{{screen_id}}*`</action>
  <action>If multiple matches found (e.g., SCR-014 has 4 tab variants), list them and ask user which specific file(s) to convert</action>
</check>

<check if="user did NOT provide a screen ID">
  <action>List all .excalidraw files in {{wireframes_dir}}</action>
  <action>If {{screen_log}} exists, cross-reference to show which screens are already completed</action>
  <output>
    Available wireframes to convert:
    {list wireframes, marking completed ones with checkmarks}

    Which screen would you like to convert? (e.g., SCR-003)
  </output>
  <action>HALT — wait for user to select a screen</action>
</check>

<action>Validate the wireframe file exists at `{{wireframes_dir}}/{{wireframe_filename}}`</action>
<action if="file not found">HALT: "Wireframe file not found: {{wireframe_filename}}. Check the wireframes directory."</action>

<action>Store {{wireframe_path}} = full path to the .excalidraw file</action>
<action>Store {{screen_name}} = human-readable name derived from filename (e.g., "login", "main_dashboard")</action>

---

## 1.2 Check Screen Log for Prior Completion

<check if="{{screen_log}} exists">
  <action>Read {{screen_log}}</action>
  <check if="{{screen_id}} is listed in completed section">
    <output>
      Screen {{screen_id}} was already converted on {{completion_date}}.
      Pen file: {{pen_file_path}}
      Export: {{export_path}}

      Would you like to:
      1. Redo this screen from scratch
      2. Open and refine the existing design
      3. Choose a different screen
    </output>
    <action>HALT — wait for user choice</action>
  </check>
</check>

---

## 1.3 Load Design Playbook (Auto-Improvement Knowledge)

<check if="{{design_playbook}} file exists">
  <action>Read the FULL {{design_playbook}} file</action>
  <action>Store all accumulated lessons, patterns, and pitfalls in context</action>
  <action>Pay special attention to:
    - "Recommendations for Similar Screens" that mention {{screen_id}} or related screens
    - "Pitfalls" section from each entry — avoid these
    - "Reusable Patterns" — apply these where relevant
    - "New Components Added" — these are available in the design system
  </action>
  <output>Loaded design playbook with {{entry_count}} screen entries. Applying accumulated lessons.</output>
</check>

<check if="{{design_playbook}} file does NOT exist">
  <action>This is the first screen. Playbook will be created after this conversion.</action>
</check>

---

## 1.4 Check Design System Status

<check if="{{design_system_pen}} file exists (check via get_editor_state or file system)">
  <action>Set {{design_system_ready}} = true</action>
  <output>Design system .pen file found. Will use existing components.</output>
</check>

<check if="{{design_system_pen}} does NOT exist">
  <action>Set {{design_system_ready}} = false</action>
  <output>No design system .pen file found. Step 2 (Design System Setup) will run first.</output>
</check>

---

## 1.5 Summary & Confirmation

<output>
  **Wireframe to HiFi — Initialization Complete**

  Screen: {{screen_id}} — {{screen_name}}
  Wireframe: {{wireframe_path}}
  Design System: {{design_system_ready ? "Ready" : "Needs setup (Step 2)"}}
  Playbook Lessons: {{entry_count || "None yet (first screen)"}}

  Ready to proceed?
</output>

<action>HALT — wait for user confirmation</action>

---

## 1.6 Route to Next Step

<check if="{{design_system_ready}} == false">
  <action>Read fully and follow: `./steps/step-02-setup.md`</action>
</check>

<check if="{{design_system_ready}} == true">
  <action>Read fully and follow: `./steps/step-03-analyze.md`</action>
</check>
