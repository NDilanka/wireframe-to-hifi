# shadcn Rules Digest (for Visual Design Context)

Distilled from `.claude/skills/shadcn/rules/` — load this single file instead of 6 separate rules files during wireframe-to-hifi steps 3, 4, and 5.

---

## 1. Card Composition

Always use full structure — never dump everything into CardContent:

```
Card → CardHeader (CardTitle + CardDescription) → CardContent → CardFooter
```

- **Card root**: `padding: [24,0,24,0]` (py-6 vertical), `gap: 24`
- **Card sections** (Header/Content/Footer): `padding: [0,24,0,24]` (px-6 horizontal)
- Hierarchy comes from the Card structure itself — sections create visual zones via padding + gap

---

## 2. Overlay Decision Tree

| Need | Component |
|------|-----------|
| Focused task requiring input | **Dialog** |
| Destructive action confirmation | **AlertDialog** |
| Side panel with details/filters | **Sheet** |
| Mobile-first bottom panel | **Drawer** |
| Quick info on hover | **HoverCard** |
| Small contextual content on click | **Popover** |

All overlays (Dialog, Sheet, Drawer) require a Title for accessibility.

---

## 3. Form Patterns

**Vertical form** (default):
```
FieldGroup → Field → FieldLabel + Control + FieldDescription
```

**Settings page** (horizontal fields):
```
FieldGroup → Field orientation="horizontal" → FieldLabel (left) + Control (right)
```

**Control selection:**

| Need | Control |
|------|---------|
| Text input | Input |
| Predefined options | Select |
| Searchable options | Combobox |
| Boolean toggle (settings) | Switch |
| Boolean toggle (forms) | Checkbox |
| Few options (single) | RadioGroup |
| 2–5 options (toggle) | ToggleGroup + ToggleGroupItem |
| OTP/code | InputOTP |
| Multi-line | Textarea |

**Grouped fields**: FieldSet + FieldLegend for related checkboxes/radios/switches.
**Validation**: `data-invalid` on Field + `aria-invalid` on control.
**Buttons inside inputs**: InputGroup + InputGroupInput + InputGroupAddon — never raw positioning.

---

## 4. Styling Rules

- **Semantic colors only** — `$--primary`, `$--foreground`, `$--muted-foreground`, never raw hex/Tailwind colors
- **gap not space-x/y** — all spacing via gap property
- **Variant hierarchy**: use built-in variants first, then semantic tokens, then CSS variables
- **className for layout only** — never override colors/typography via className
- **No manual dark mode** — semantic tokens handle light/dark automatically
- **No manual z-index** — overlay components handle their own stacking

---

## 5. Button Variant Hierarchy

```
Default (filled $--primary bg)    → Primary CTA ("Submit", "Save")
Secondary ($--secondary bg)       → Important but not primary ("Cancel")
Outline ($--border stroke)        → Secondary action ("Open Email App")
Ghost (no bg, no border)          → Tertiary/links ("Back to Login")
Destructive ($--destructive bg)   → Dangerous actions ("Delete Account")
```

Loading state: compose with `Spinner` + `data-icon` + `disabled` — no isPending/isLoading prop.

---

## 6. Icon Rules

- **Code**: your project's configured icon library (e.g., lucide, hugeicons)
- **Pencil designs**: lucide icons (Pencil's built-in set)
- **Default size**: 16x16 — components handle sizing via CSS
- **No sizing classes** on icons inside Button, DropdownMenuItem, Alert, Sidebar*, etc.
- **In Buttons**: use `data-icon="inline-start"` (prefix) or `data-icon="inline-end"` (suffix)
- **Pass as components**, not string keys

---

## 7. Component Existence Check

Before listing "New Components Needed," verify these exist in shadcn:

| Component | Purpose |
|-----------|---------|
| Alert (+ AlertTitle, AlertDescription) | Callouts and notifications |
| Empty (+ EmptyHeader, EmptyMedia, EmptyTitle, EmptyDescription) | Empty states |
| Separator | Visual dividers (not `<hr>` or border divs) |
| Skeleton | Loading placeholders (not custom `animate-pulse` divs) |
| Badge | Status labels (not custom styled spans) |
| Sonner (toast) | Toast notifications |
| Tabs (+ TabsList, TabsTrigger, TabsContent) | Tabbed content (Trigger MUST be inside TabsList) |
| Avatar (+ AvatarImage, AvatarFallback) | User avatars (always needs Fallback) |

**Items always in Groups**: SelectItem→SelectGroup, DropdownMenuItem→DropdownMenuGroup, CommandItem→CommandGroup.

---

## 8. Visual Hierarchy (Priority Order)

1. **Component sections** — Card Header/Content/Footer, FieldGroup structure
2. **Semantic colors** — `$--foreground` vs `$--muted-foreground` creates strong hierarchy
3. **Spacing** — gap-6 (24px) between sections, gap-4 (16px) within, gap-2 (8px) tight groups
4. **Font weight** — 600 headings, 500 labels/badges, 400 body
5. **Font size** — LAST resort, only from scale: 12 / 14 / 16 / 20 / 24 / 30

**Anti-patterns:**
- Bumping font sizes beyond the scale for "visual weight"
- Using fontWeight 500 on body text for emphasis (use color distinction instead)
- Skipping Separator between adjacent content groups
- Adding oversized icons (use Badge or semantic color instead)
- Using `$--primary` circles for informational numbered steps — reserve `$--primary` for actionable elements. Use `$--muted` bg for decorative/informational indicators.
- In content-heavy modals, giving all sections equal visual weight (all 14px/600 titles). Actively demote informational sections (12px text, `$--muted` circles, muted section titles) so the actionable section stands out. Use callout bg tints (`#dcfce7`) for primary messages instead of font size bumps.

---

## 9. Pencil Anti-Patterns (Proven across 90+ screens)

These were discovered during actual screen builds and cause errors or poor quality:

### Node Property Errors
- **Text nodes CANNOT have `padding`** — causes batch_design rollback. Wrap text in a frame with padding instead.
- **Text nodes have NO default color** — MUST set `fill` on every text node or it's invisible.
- **`textGrowth` must be set BEFORE `width`/`height`** on text nodes.
- **`fill_container` height inside `fit_content` parent collapses to 0** — panels disappear. When a modal uses `height:"fit_content(N)"`, child panels with `height:"fill_container"` get 0 height. Fix: give split-view panels explicit heights (e.g., `height:560`) instead of `fill_container`.

### Component Override Pitfalls
- **Tabs component cornerRadius must be overridden** — defaults (container:6, items:2) are too boxy for most design systems. Override to match your project's radius scale (e.g., container:11/padding:5/height:42 and items:cornerRadius:8/padding:[6,16]).
- **Cannot U() descendants of a C() in same batch** — copied nodes get new IDs. Use `descendants` property in the Copy operation instead.
- **Radio label hiding** — To hide the built-in label on a Radio component, find the label descendant via `batch_get` and set `enabled:false`. Use when building custom info frames next to the radio (name + badge + metadata).
- **Checkbox label hiding** — Disable BOTH the text descendant AND its wrapper frame. The wrapper may have `width:fit_content(N)` — disabling only the text leaves an invisible frame eating horizontal space.
- **Multi-line list item alignment** — Use `alignItems:"start"` (not `"center"`) on rows containing radio/checkbox + multi-line content (name + badge row + description). Default centering makes the control float mid-content.

### Visual Quality Rules
- **Filter dropdowns**: Use proper pill frames (`cornerRadius:11, stroke:$--input, padding:[6,12], gap:6`) with chevron-down icon. Do NOT use plain "Label ▼" text.
- **Radio groups**: Use proper circles (16x16 outer stroke + 8x8 inner filled dot for selected). Do NOT use unicode ○/● text shortcuts — they look cheap.
- **Upload areas**: Add `fill:"$--muted"` to dashed-border upload frames for better visual affordance.
- **Positioned overlays**: Use `layoutPosition:"absolute"` on frames that need fixed positioning within a screen (e.g., toast stacks, floating action buttons). Parent must have `layout:"none"` for absolute children.

### Progress Ring / Donut Arc Anti-Pattern
- **NEVER use `stroke` on a partial ellipse (sweepAngle != 360) for progress rings** — Pencil closes the arc with lines back to center, creating a pie-chart wedge. Use `fill` + `innerRadius` instead to create a clean donut arc. See Progress Ring pattern above.
- **NEVER use absolute x/y to center text in rings** — manual coordinates drift. Use a centering frame (layout:"vertical", justifyContent:"center", alignItems:"center") at the same size as the container.

### Chart Simulation Anti-Pattern
- **NEVER use a flat full-width rectangle for area charts** — it looks like a colored bar, not a chart. Use multiple side-by-side columns of varying heights (alignItems:"end", gap:0) to simulate a rising/falling data trend.

### Font Family Restrictions
- **`monospace` and `Courier New` are INVALID** in Pencil. For monospace-styled text (key badges, code), use your project's UI font (e.g., `fontFamily:"Inter"`) with `fontWeight:"600"`. The badge frame styling (cornerRadius:6, $--muted bg, $--border stroke) provides sufficient visual distinction.

### Avatar Initials Font Size Exception
- **Avatar initials in tiny circles (≤28px) use decorative font sizes** outside the typography scale (8px for 24px circles, 10px for 28px circles). This is acceptable — same rationale as SCR-009's 80px decorative "404" text. Do NOT force 12px into a 24px circle — it overflows.

### Table Composition Rules
- **ALWAYS call `get_guidelines(topic="table")` before building any table** — returns Pencil-specific table structure rules.
- **ALWAYS use shadcn Table + Table Row components from your design system** — do NOT build tables with manual frames. Components provide correct cornerRadius, borders, and row styling.
- **Table hierarchy:** Table → Row → Cell (frame) → Cell Content. Each cell MUST be a frame with FIXED width.
- **Visual hierarchy per row:** Task/item title = 14px/500 $--foreground (focal point). All supporting data (assignee name, priority, date) = 12px $--muted-foreground. Only the title should be at 14px — everything else is metadata.
- **Status badges in tables:** Use fit_content pill INSIDE a fixed-width cell wrapper frame. Do NOT make the badge frame span the full column width (looks like a colored bar, not a badge).
- **Unassigned indicator:** Use `user-plus` icon (16x16, $--muted-foreground) to indicate "needs assignment." Do NOT use dashed circles — they don't communicate anything meaningful.
- **Assignee cells:** Avatar circle (20x20) + name text (12px muted). The avatar does the visual identification — the name is supporting text, not primary.

### Lucide Icon Names (Verified Working)
These icon names are confirmed working in Pencil's lucide set:
`layout-dashboard`, `list-checks`, `search`, `trending-up`, `settings`, `bell`, `sun`, `waypoints`, `eye`, `upload`, `unlink`, `chevron-down`, `chevron-right`, `plus`, `x`, `mail`, `check`, `rocket`, `grip-horizontal`, `user-plus`, `wifi-off`, `wrench`, `triangle-alert`, `lock`, `shield-x`, `circle-check`, `circle-x`, `info`, `keyboard`, `calendar`, `link`, `clipboard`, `ellipsis`, `folder`, `users`, `activity`, `file-text`, `github`, `plug`, `credit-card`

**Known NOT working:** `check-square`, `bar-chart-2`, `bar-chart`, `columns`, `alert-triangle` (use `triangle-alert` instead), `more-horizontal` (use `ellipsis` instead), `clock` (use `trending-up` or `calendar` instead)

---

## 10. Reusable Micro-Patterns (Proven in Batch 2-6)

**Tag/Chip Input** (SCR-045):
- Container: frame, cornerRadius:11, $--background fill, $--input stroke, padding:8, horizontal, gap:6
- Each chip: frame, cornerRadius:9999, $--muted fill, padding:[4,8], horizontal, gap:4
- Chip content: text 12px + x icon 12x12 $--muted-foreground
- Cursor text: 12px $--muted-foreground (placeholder)

**Key Badge** (SCR-049):
- Frame: cornerRadius:6, $--muted fill, $--border stroke (inside, 1px), padding:[2,8]
- Text: Inter 12px/600, $--foreground
- Multi-key combos: horizontal frame gap:4 with multiple badges
- Sequence keys: badge + "then" text (11px muted) + badge

**Manual Select Field** (SCR-027):
- Frame: cornerRadius:11, $--background fill, $--input stroke, padding:[8,12], horizontal, justifyContent:space_between, alignItems:center
- Value text: 13px $--foreground (or $--muted-foreground for placeholder)
- Chevron: lucide chevron-down 14x14 $--muted-foreground

**2-Column Form Grid** (SCR-027):
- Outer: vertical frame, gap:12, fill_container width
- Each row: horizontal frame, gap:12, fill_container width
- Each field: vertical frame, gap:4, fill_container width (label 12px/500 muted + input)

**Pill Toggle Tabs** (SCR-049):
- Container: frame, cornerRadius:11, $--muted fill, padding:2, horizontal, gap:0
- Active tab: frame, cornerRadius:9, $--card fill, padding:[4,12], center
- Inactive tab: frame, cornerRadius:9, no fill, padding:[4,12], center
- Text: 12px/500, active=$--foreground, inactive=$--muted-foreground

**Custom Semantic Colors** (not in variables — hardcode):
- Success green: #16a34a
- Warning amber: #d97706
- Info blue: #3b82f6
- Purple accent: #8b5cf6
- Light red bg (priority badge): #fef2f2
- Light yellow bg (priority badge): #fefce8
- Light blue bg (status badge): #dbeafe
- Light green bg (success callout): #dcfce7
- Shadow dark: #00000019 (outer), #00000012 (subtle)

**Project Sidebar**:
- Use your design system's Sidebar component, override brand name via `U()` on the title descendant
- Nav items: Use Active variant for current page + Default variant for others (discover IDs via `batch_get`)
- Badge count: `R()` to replace trailing chevron with count text

**Stat Card (Inline)** (SCR-020):
- Frame: `{layout:"vertical", gap:4, padding:16, fill:"$--card", cornerRadius:[20,20,20,20], stroke:{fill:"$--border",thickness:1,align:"inside"}, width:"fill_container"}`
- Label: 14px $--muted-foreground
- Value: 30px/600 $--foreground
- Change: 12px $--primary (or semantic color for context)

**Progress Ring** (SCR-040 — FIXED):
- Container: frame WxW, layout:"none"
- Track: ellipse WxW, stroke:{fill:"$--border", thickness:T, align:"inside"}, layoutPosition:"absolute", x:0, y:0
- Fill arc: ellipse WxW, fill:"$--primary", innerRadius:(1 - 2*T/W), startAngle:90, sweepAngle:-(pct*3.6), layoutPosition:"absolute", x:0, y:0. **CRITICAL: Use fill+innerRadius for donut arc, NOT stroke on partial ellipse — stroke creates pie-chart wedge with closing lines.**
- Text: centered frame (WxW, absolute, layout:vertical, center/center) containing text node. **Do NOT use manual x/y on text — use flex centering frame.**
- Example 64px/5px ring at 65%: innerRadius:0.84, sweepAngle:-234. Example 80px/6px ring: innerRadius:0.85.

**Setup Checklist Card** (SCR-021):
- Completed: `{stroke:{fill:"$--primary",thickness:1}, gap:12, padding:16}` + check icon ($--primary)
- Active: `{stroke:{fill:"$--primary",thickness:2}, shadow, gap:12, padding:16}` + empty circle stroke + bold title
- Pending: `{stroke:{fill:"$--border",thickness:1}, gap:12, padding:16}` + empty circle + muted text

**Task Row with Checkbox** (SCR-029):
- Frame: `{layout:"horizontal", gap:12, padding:[12,16], cornerRadius:11, fill:"$--card", stroke:{fill:"$--border"}, alignItems:"center", width:"fill_container"}`
- Checkbox: frame 18x18, cornerRadius:4, stroke:$--input
- Title: 14px/500 $--foreground
- Project tag: `{cornerRadius:9999, fill:"$--muted", padding:[2,8]}` + 12px $--muted-foreground
- Priority badge: `{cornerRadius:9999, fill:lightBgColor, stroke:{fill:semanticColor}}` + 12px/500

**Filter Pill Row** (SCR-029):
- Active: `{fill:"$--primary", cornerRadius:11, padding:[6,12]}` + 12px/500 $--primary-foreground
- Inactive: `{stroke:{fill:"$--border"}, cornerRadius:11, padding:[6,12]}` + 12px/500 $--foreground + count in $--muted-foreground

**Member Table Row**:
- Uses Table + Row components from your design system. Cells as frames with fixed widths.
- Avatar: 32x32, cornerRadius:9999, colored fill + centered initials (12px/600)
- Role badges: Admin=$--primary fill, Member=$--muted fill, Viewer=outline only
- Status: 8x8 dot (green=#16a34a online, gray=$--muted-foreground offline) + label 12px

**Activity Timeline Item** (SCR-048):
- Row: horizontal frame, gap:12, padding:[12,0]
- Left column: 24px wide, vertical, center. Avatar (24x24 circle) + connector line (2px wide, fill_container height, $--border)
- Right column: vertical, gap:4, fill_container. Action text (14px) + detail (12px muted) + timestamp (12px muted)
- Avatar initials: 8px/600 (decorative exception for 24px circles)

**Notification Item** (SCR-050):
- Unread: `{fill:"$--muted"}` bg on item frame + blue dot (6x6, #3b82f6, layoutPosition:absolute)
- Read: no fill on item frame, no dot
- Content: icon (16x16) + info frame (title 14px/500 + desc 12px muted + time 12px muted)

**Overlay Notification Panel** (SCR-050):
- Screen: layout:"none" (for absolute children)
- Backdrop: frame at 0,0, 1440x900, opacity:0.6 with sidebar/topbar shapes
- Panel: `{layoutPosition:"absolute", x:rightAligned, y:56, width:380, fill:"$--card", cornerRadius:[0,0,14,14], shadow, clip:true}`
- Header: title + "Mark all read" link + pill toggle tabs

**Searchable Selection Modal** (SCR-017):
- 620px modal, `gap:0` (section-based padding gives more control than uniform gap)
- Sections: header `padding:[20,24,16,24]` → search `padding:[0,24,12,24]` → separator → list `padding:[8,24]` → separator → footer `padding:[16,24,20,24]`
- Radio list items: `{cornerRadius:8, padding:[10,12], gap:12}` + radio ref + metadata. Selected: `fill:"$--muted"`.

**Radio/Checkbox List Item**:
- Radio ref with label HIDDEN (disable label descendant via `enabled:false`) + custom info frame (vertical gap:4, fill_container)
- Info frame: name+badge row (horizontal gap:8) + metadata text (12px muted)
- Row: `alignItems:"start"` so radio aligns with first line, not vertically centered

**Event Toggle Item**:
- Checkbox ref with label+wrapper HIDDEN (disable both text and wrapper descendants)
- Info frame: title+badge row + description. Checked item gets `fill:"$--muted"` bg.
- Badges: Required=`{fill:"#dbeafe", text:"#3b82f6"}`, Optional=`{stroke:$--border, text:$--muted-foreground}`

**Hero Confirmation Banner** (SCR-019):
- `{fill:"$--primary", cornerRadius:8, padding:[16,20], layout:"vertical", gap:6}`. Title row (check icon + 16px/600 $--primary-foreground) + summary lines (14px opacity:0.85 + 12px opacity:0.7). Merge summary data INTO the banner to reduce section count. Use theme tokens, not hardcoded off-palette colors.

**Compact Info Callout** (SCR-018/019):
- Horizontal frame (gap:8, alignItems:start, padding:[12,24]) → info icon (16x16 muted) + text (12px muted, fixed-width). Replaces heavy multi-step explanations or numbered lists when content is purely informational.

**Upload Zone** (SCR-022):
- `{cornerRadius:11, dashPattern:[6,6], stroke:$--border, fill:"$--muted", padding:[32,24], alignItems:"center", gap:12}` → upload icon (40x40 muted) + text (14px/500) + format info (12px muted) + Browse Files button (Default).

**Document Row** (SCR-022):
- `{cornerRadius:11, stroke:$--border, padding:[14,16], gap:16, alignItems:"center"}` → file-text icon (20x20 muted) + info frame (name 14px/500 + metadata 12px muted) + status badge (green pill) + action links (View/Reprocess).

**FR ID Tag Pill** (SCR-023):
- `{cornerRadius:6, fill:"$--muted", padding:[2,8]}` + 12px/600 text. Makes requirement/task identifiers instantly recognizable vs body text. Use for any structured ID display (FR-001, NFR-03, TASK-12).

**Milestone Tree Item** (SCR-024):
- Expanded: `{cornerRadius:8, fill:"$--background", padding:8, gap:8}` → chevron-down + folder icon + name (14px/500 fill_container) + count pill. Tasks indented via `padding:[6,8,6,32]`. Selected task: `fill:"$--primary"` + white text/icon.
- Collapsed: same header frame with `chevron-right` instead. No child tasks shown.
