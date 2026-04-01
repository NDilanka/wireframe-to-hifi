# BridgeSync Design Playbook

> Auto-improving knowledge base. Appended after each wireframe-to-HiFi conversion.
> Read by the bmad-wireframe-to-hifi skill at the start of every screen.

## Design System Decisions

- **File:** `uis/BridgeSync-UI.pen` (single master file for ALL screens)
- **Preset:** shadcn `--preset bInDe40` (radix/vega/neutral+green/hugeicons/inter/radius=large/menuAccent=subtle/menuColor=default/chartColor=neutral)
- **Primary Color:** Green (#497d00 light, #3c6300 dark) — oklch color space in CSS
- **Color Space:** oklch in globals.css, hex approximations in Pencil variables
- **Theme:** Mode only (Light/Dark) — old Base/Accent multi-dimensional axes removed
- **Components:** 94 shadcn base + 7 BridgeSync domain (StatusBadge, FreshnessIndicator, ConfidenceMeter)
- **Font Stack:** Inter (UI) — available in all components
- **Icon Libraries:** hugeicons (primary per preset), lucide (available in Pencil components)
- **Variable System:** `$--` prefix, simplified Light/Dark only
- **Radius:** 0.875rem base (CSS `--radius`), multiplier scaling: sm=8px (×0.6), md=11px (×0.8), lg=14px (×1.0), xl=20px (×1.4)
- **Chart Colors:** Neutral achromatic (oklch gray scale), NOT green-tinted
- **CSS Import:** `@import "shadcn/tailwind.css"` required (provides data-* variants, accordion animations)
- **components.json style:** `radix-vega` (not `vega` or `new-york`)

## Pencil AI Agents (Prompt Nodes)

Pencil supports `type: "prompt"` nodes with `model: "cursor-composer"`. Write a design prompt on the canvas targeting a named frame, and Pencil's AI generates the design using existing components. Use for complex screens (dashboards, admin panels). Example:
```
"Design a dashboard into 'SCR-010 Dashboard' frame with a sidebar, stats cards row, and data table."
```

## Key .pen Schema Learnings

- `get_editor_state(include_schema=true)` MUST be called first — returns full schema
- Variables referenced with `$` prefix in property values: `fill: "$--primary"`
- `textGrowth` must be set before `width`/`height` on text nodes
- Text has NO default color — MUST set `fill` on every text node
- `placeholder: true` must be set on working frames, removed when done
- `fill_container` only works inside flexbox parent; `fit_content` only on flexbox nodes
- Cannot `I()` into component instance descendants — use `R()` to replace or `U()` to update properties
- Cannot `U()` descendants of a `C()` in same batch (IDs change) — use `descendants` property in Copy
- Every `I()`, `C()`, `R()` must have a binding name
- `document` is predefined root binding — only for top-level frames

## Component Usage Notes

- **Card (`pcGlv`)**: 3 slots — CgJv7 (header), frWPV (content), bvhSM (actions). Override `height:"fit_content"` and `padding` on each slot.
- **Input Group (`1415a`)**: Label frame QRy7x → text BX0XX. Input frame i0Z3E → text SDRKn. To add icons, Replace `i0Z3E` with custom horizontal frame.
- **Button/Default (`VSnC2`)**: Icon frame 8jVfJ → icon WNalu. Label text 8tnXG. Hide icon with `enabled:false` on 8jVfJ.
- **Button/Outline (`C10zH`)**: Icon frame l8v2I → icon HDFDp. Label text poRwU. Good for secondary/OAuth actions.
- **Checkbox/Checked (`ovuDP`)**: Checkbox square kfU2y + label frame dszbm → text 15v9d.

---

## Screen Entries

## SCR-003: Login (2026-03-25, rebuilt)

**Layout:** centered-card | **Persona:** All (public auth) | **Complexity:** simple
**Node ID:** `120br` | **Stats:** 3 batch_design calls, 0 polish rounds

**What Worked:**
- Card (`pcGlv`): 3 slots (CgJv7/frWPV/bvhSM) with correct padding [0,24,0,24] (px-6) on sections
- Screen `fill:"$--background"` (white) with `theme:{"Mode":"Light"}`
- All text at 14px (text-sm) — consistent, no 13px mixing
- Password field R() with cornerRadius:11 matching input components
- Green primary renders correctly on logo icon, links, and button

**Pitfalls:**
- Cannot `I()` into component instance descendants — use `R()` to replace (e.g., password eye icon)
- Variable theme must be `{"Mode":"Light"}` not `{}` — empty theme falls back to wrong mode
- Text nodes have NO default color — MUST set `fill` on every one
- Card sections must NOT have vertical padding — card root handles it via py-6 + gap-6

**Reusable Patterns:**
- **Auth card pattern:** Screen (1440x900, centered, `$--background`) → Card ref (420px) → Header [0,24,0,24] gap:6 (logo+title+subtitle) → Content [0,24,0,24] gap:16 (OAuth + divider + fields + remember) → Footer [0,24,0,24] (button + link)
- **Divider "or" pattern:** `{layout:"horizontal", gap:12, alignItems:"center"}` + two 1px fill frames + text
- **Password with toggle:** R() input descendant with `{cornerRadius:11, padding:[8,12], stroke:{align:"inside",fill:"$--input",thickness:1}}`

**New Components Added:**
- None — all built from existing shadcn components

**Recommendations for Similar Screens:**
- **SCR-002 (Sign Up)**: Reuse exact same auth card pattern, add name fields above email, change button to "Create Account", swap footer to "Already have an account? Log in"
- **SCR-006 (Forgot Password)**: Same centered card, simpler — just email input + submit button
- **SCR-004 (Email Verification)**: Same card shell, content is informational text + code input

---

## SCR-006: Forgot Password (2026-03-26)

**Layout:** centered-card | **Persona:** All (public auth) | **Complexity:** simple
**Node ID:** `HU41n` | **Stats:** 1 batch_design call (20 ops), 1 polish round

**What Worked:**
- Entire screen built in a single batch_design call (20 ops) — auth card pattern is now so well-established that even new screens need zero iteration
- `textGrowth:"fixed-width"` with `width:"fill_container"` and `textAlign:"center"` for multi-line description — wraps and centers cleanly
- Footer with 3 elements (button + back link + create account row) using vertical layout with gap:16 and alignItems:center — clean stacking

**Pitfalls:**
- User preferred no lock icon in header — just the app logo. For auth screens, keep the header consistent: app logo icon only. Don't add decorative icons unless the wireframe explicitly demands them and the user agrees.

**Reusable Patterns:**
- **Minimal auth card:** Screen → Card (420px) → Header [0,24,0,24] gap:8 (logo + title + description) → Content [0,24,0,24] gap:16 (single input) → Footer [0,24,0,24] gap:16 (button + links)
- **Multi-line centered description:** `{type:"text", textGrowth:"fixed-width", width:"fill_container", textAlign:"center", fontSize:14, fill:"$--muted-foreground"}`
- **Back link pattern:** Single text node with "← Back to X" at 14px fontWeight:600 fill:$--primary
- **Two-part footer link:** Horizontal frame (gap:4, justifyContent:center) → muted question text + primary action text

**New Components Added:**
- None

**Recommendations for Similar Screens:**
- **SCR-004 (Email Verification):** Same minimal card, swap email input for informational text + OTP input (`02npo`). Add email pill display. ~20 ops, 1 call.
- **SCR-007 (Reset Password):** Same card shell, swap email input for 2 password fields with toggles (reuse SCR-002 pattern). ~25 ops, 2 calls.
- **SCR-008 (Password Reset Confirmation):** Even simpler — card with success icon + message + login button. ~15 ops, 1 call.

**Wireframe Interpretation Notes:**
- Wireframe showed lock icon (64px) in header. User preferred app logo only — consistent with SCR-002/003 header pattern. Future auth screens should default to app logo only unless wireframe specifies otherwise AND user confirms.

---

## SCR-002: Sign Up (2026-03-26)

**Layout:** centered-card | **Persona:** All (public auth) | **Complexity:** medium
**Node ID:** `HIVkF` | **Stats:** 3 batch_design calls, 0 polish rounds

**What Worked:**
- Auth card pattern from SCR-003 playbook entry was directly reusable — same screen/card/header/content/footer structure, zero guesswork
- R() to replace Card slots (CgJv7, frWPV, bvhSM) with custom frames, then I() children into those frames — clean 2-step pattern
- Password eye toggle via R() on input descendant `i0Z3E` → horizontal frame with text + icon_font — same pattern as SCR-003, worked first try
- Password strength bar: simple horizontal frame with `$--primary` fill bar + "Strong" text label — effective visual with 3 ops
- All 44 operations succeeded across 3 calls with 0 polish rounds — the auth card pattern is now battle-tested

**Pitfalls:**
- None new — all SCR-003 pitfalls were pre-applied (explicit theme, text fill, no vertical padding on card sections, R() for component descendants)

**Reusable Patterns:**
- **Sign-up card = Login card + extra fields:** Same structure, just add more Input Group refs to the Content slot. The card auto-sizes via `height:"fit_content"`.
- **Password field with toggle:** R(inputRef+"/i0Z3E", {type:"frame", layout:"horizontal", height:36, cornerRadius:[11,11,11,11], padding:[8,12,8,12], stroke:{align:"inside", fill:"$--input", thickness:1}, alignItems:"center", gap:8}) → I(text placeholder, width:fill_container, textGrowth:fixed-width) + I(icon_font eye, 16x16)
- **Strength indicator:** Horizontal frame (fill_container, gap:8, alignItems:center) → colored bar frame (fill_container, height:4, cornerRadius:2, fill:$--primary) + label text (12px)
- **Terms checkbox:** ref ovuDP, update descendant `dszbm/15v9d` for label text. Multi-line text wraps automatically.

**New Components Added:**
- None — all built from existing shadcn components

**Recommendations for Similar Screens:**
- **SCR-006 (Forgot Password):** Simplest auth card — same pattern, just email input + submit. Should be ~20 ops, 2 calls.
- **SCR-004 (Email Verification):** Same card shell, content is informational text + OTP input (use `02npo` Input OTP Group component). ~25 ops, 2 calls.
- **SCR-007 (Reset Password):** Same card, 2 password fields with toggles (reuse exact SCR-002 password pattern). ~30 ops, 2 calls.
- **SCR-008 (Password Reset Confirmation):** Simplest — card with success message + login button. ~15 ops, 1-2 calls.

**Wireframe Interpretation Notes:**
- Wireframe specified 480px card width and 48px padding — HiFi uses 420px card width and 24px section padding (px-6) per established auth card pattern from SCR-003. This is intentional: wireframes use larger sizes for readability, HiFi follows actual Tailwind spacing.
- "Strong" password strength shown as static state — in real app this would animate through Weak/Fair/Good/Strong with color changes.
