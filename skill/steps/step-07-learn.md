# Step 7: Auto-Improve — Append to Design Playbook

**Goal:** Reflect on what happened during this screen's design and capture lessons for future screens. This is the auto-improvement engine — every entry makes subsequent screens faster and better.

---

## 7.1 Reflect on the Design Process

Consider each aspect of the conversion and identify what's worth recording:

### shadcn Compliance
- Did the design pass the shadcn compliance check (Step 5.2b) on the first try?
- Which rules were most impactful for this screen type?
- Any patterns to add to or remove from the digest (`refs/shadcn-rules-digest.md`)?
- Were there shadcn components that needed Pencil-specific workarounds?

### Operations & Efficiency
- Which batch_design operations worked smoothly on the first try?
- Which operations needed multiple attempts or corrections?
- Were there any Pencil MCP quirks or unexpected behaviors?
- Did the 25-operation limit cause any decomposition challenges?
- What was the optimal operation grouping for this screen type?

### Component Usage
- Which design system components were used?
- Did any components need modifications or new variants?
- Were there elements NOT in the design system that should be added?
- How did component composition (nesting, slots) work in practice?

### Design Decisions
- What style decisions were made that should be consistent across similar screens?
- Were there any deviations from the style guide? Why?
- How well did the information density match the target persona?
- Were there typography or spacing patterns worth standardizing?

### Wireframe Interpretation
- Was the wireframe easy to interpret or ambiguous?
- What assumptions were made when translating wireframe to HiFi?
- Were there elements in the wireframe that needed creative interpretation?

### Validation & Polish
- What issues were caught during screenshot validation?
- How many polish rounds were needed and why?
- Were there systematic issues (alignment, spacing) that could be prevented upfront?

---

## 7.2 Compose Playbook Entry

<action>Append the following entry to {{design_playbook}}:

```markdown
## {{screen_id}}: {{screen_title}} ({{date}})

**Layout:** {{layout_type}} | **Persona:** {{primary_persona}} | **Complexity:** {{complexity}}
**Stats:** {{total_batch_design_calls}} batch_design calls, {{polish_round}} polish rounds

**What Worked:**
- {specific operations, patterns, or approaches that worked well — be concrete}
- {e.g., "Using a horizontal flex container with 16px gap for stat cards row produced clean alignment in one operation"}

**Pitfalls:**
- {things to avoid next time — be specific about what went wrong and the fix}
- {e.g., "Text inside badges was cut off — need to set fit_content sizing on badge containers, not fixed width"}

**Reusable Patterns:**
- {any composition patterns that can be copied for similar screens}
- {e.g., "Settings page with TabBar + content area: insert TabBar at top of content frame, create a sub-frame for each tab's content below it"}

**New Components Added:**
- {any components added to the design system during this screen, or components that SHOULD be added}

**Recommendations for Similar Screens:**
- {list specific SCR-IDs that could benefit from this screen's approach}
- {e.g., "SCR-014 (org settings tabs) can reuse the tab layout pattern from this screen"}

**Wireframe Interpretation Notes:**
- {any ambiguities resolved and how — helps when revisiting or when similar wireframes appear}

**shadcn Pattern Fidelity:**
- {which digest rules applied well — e.g., "Card Header/Content/Footer structure matched perfectly"}
- {which rules needed workarounds — e.g., "Separator in Pencil needed manual 1px frame, no native component"}

**Component Translation Notes:**
- {1:1 translations — e.g., "Badge → Badge component with cornerRadius 9999, exact match"}
- {structural adaptations — e.g., "FieldGroup needed nested frames for label+control+description"}

**External Research Used:** (if any)
- {Context7 queries that helped — e.g., "query-docs('DataTable columns') → confirmed column header pattern"}
- {Exa queries that helped — e.g., "web_search_exa('shadcn kanban board') → found drag handle pattern"}
- {or "None — all components resolved from local files"}
```
</action>

---

## 7.3 Update Design System if New Components Were Created

<check if="new reusable components were created during Step 3b or Step 4">
  <action>Verify all new components are registered in screen-log `component_ids`:
    - Read {{screen_log}} and confirm every new reusable node ID is listed
    - If any are missing, add them now
  </action>
  <action>Verify component internals documented in playbook:
    For each new component, confirm the playbook contains:

    **{Name} ({nodeId})**: {description}
    - Slots: {slotId} ({purpose})
    - Override examples: `U(instance+"/childId", {prop changes})`
    - CVA variants available but not yet built (if applicable)

    If documentation is missing or incomplete, append it now.
  </action>
  <action>Open the design system .pen file if components were created ad-hoc in Step 4 (not via Step 3b)</action>
  <action>Add any ad-hoc components to the design system using batch_design</action>
  <action>Update the "Reusable Components Inventory" section in the playbook</action>
  <action>Note this in the playbook entry above</action>
</check>

---

## 7.4 Suggest Next Screen

<action>Based on the current screen and what was learned, recommend the next logical screen to convert:

**Priority criteria (in order):**
1. **Maximum component reuse** — screens that use the same layout and components as this one (least new work)
2. **Same domain** — screens in the same epic/section (shared nav, similar patterns)
3. **Same persona** — screens for the same user (consistent density and emotional design)
4. **Dependency** — screens that are prerequisites for other screens (e.g., dashboard before empty state)

<output>
**Suggested next screen:** {{suggested_screen_id}} — {{suggested_screen_title}}
**Reason:** {why this screen benefits most from what was just learned}
**Estimated ease:** {easier/similar/harder than current screen}

Other good candidates:
- {{alt_screen_1}} — {reason}
- {{alt_screen_2}} — {reason}
</output>
</action>

---

## 7.5 Workflow Complete

<output>
Design playbook updated with lessons from {{screen_id}}.

To convert another screen, invoke `/wireframe-to-hifi` with the next screen ID,
or use one of the suggested screens above.

**Playbook entries:** {{total_entries}} screens documented
**Total screens completed:** {{total_screens_completed}}
</output>

**Workflow ends here.** The next invocation of `/wireframe-to-hifi` will read the updated playbook in Step 1, benefiting from everything learned in this session.
