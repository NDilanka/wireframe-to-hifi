# Tailwind-to-Pencil Translation Reference

> Comprehensive mapping tables for translating Tailwind CSS utility classes to Pencil node properties.
> Loaded on-demand during step-03b (component building). For quick reference, see the condensed table in step-02-setup.md.

---

## Spacing (padding, gap, margin)

Tailwind spacing scale: 1 unit = 4px.

| Tailwind | px | Common Usage |
|----------|----|-------------|
| `p-0` / `gap-0` | 0 | Reset |
| `p-0.5` | 2 | Micro spacing |
| `p-1` / `gap-1` | 4 | Tight icon gaps |
| `p-1.5` / `gap-1.5` | 6 | Card header internal gap |
| `p-2` / `gap-2` | 8 | Icon+label, label+input |
| `p-2.5` | 10 | Badge padding |
| `p-3` / `gap-3` | 12 | Compact sections |
| `p-4` / `gap-4` | 16 | Within sections, button padding |
| `p-5` / `gap-5` | 20 | Medium sections |
| `p-6` / `gap-6` | 24 | Card section padding, between sections |
| `p-7` | 28 | — |
| `p-8` / `gap-8` | 32 | Major section breaks |
| `p-10` | 40 | Large containers |
| `p-12` | 48 | Page-level padding |
| `p-16` | 64 | Hero sections |

**Directional variants** — same px values:
- `px-*` → horizontal padding (left + right)
- `py-*` → vertical padding (top + bottom)
- `pt-*`, `pb-*`, `pl-*`, `pr-*` → single-side
- `mx-auto` → centered horizontally (use `alignItems: "center"` on parent)

**Pencil mapping:**
- `p-{n}` → `padding: [top, right, bottom, left]` (all same value)
- `px-{n}` → `padding: [0, val, 0, val]` (combine with py if both present)
- `py-{n}` → `padding: [val, 0, val, 0]`
- `gap-{n}` → `gap: val`

---

## Sizing (width, height)

| Tailwind | px | Notes |
|----------|-----|-------|
| `size-3` / `w-3` / `h-3` | 12 | Tiny icons |
| `size-4` / `w-4` / `h-4` | 16 | Small icons, checkboxes |
| `size-5` / `w-5` / `h-5` | 20 | Standard icons |
| `size-6` / `w-6` / `h-6` | 24 | Medium icons |
| `h-7` | 28 | — |
| `h-8` / `w-8` | 32 | Small buttons, avatars |
| `h-9` / `w-9` | 36 | Default buttons, inputs |
| `h-10` / `w-10` | 40 | Large buttons, inputs |
| `h-11` | 44 | Touch targets |
| `h-12` / `w-12` | 48 | Large touch targets, avatars |
| `h-14` | 56 | TopBar height |
| `h-16` | 64 | Large containers |
| `w-48` | 192 | Dropdown width |
| `w-56` | 224 | Sidebar compact |
| `w-60` | 240 | Sidebar standard |
| `w-64` | 256 | Sidebar wide |
| `w-72` | 288 | Wide panel |
| `w-80` | 320 | Dialog minimum |
| `w-96` | 384 | Dialog standard |
| `max-w-sm` | 384 | Small dialog |
| `max-w-md` | 448 | Medium dialog |
| `max-w-lg` | 512 | Large dialog |
| `max-w-xl` | 576 | XL dialog |
| `max-w-2xl` | 672 | 2XL dialog |

**Special sizing keywords:**
| Tailwind | Pencil |
|----------|--------|
| `w-full` / `h-full` | `"fill_container"` |
| `w-auto` / `h-auto` | `"fit_content"` |
| `flex-1` / `grow` | `"fill_container"` |
| `shrink-0` | fixed size (use explicit px) |
| `min-w-0` | allow shrinking below content |

---

## Border Radius

BridgeSync preset: `--radius: 0.875rem` (14px base).

| Tailwind | Calc | Pencil px | Used By |
|----------|------|-----------|---------|
| `rounded-none` | 0 | **0** | — |
| `rounded-sm` | `var(--radius) - 4px` | **8** | Checkboxes, small elements |
| `rounded-md` | `var(--radius) - 2px` → `0.875rem × 0.8` | **11** | Buttons, inputs, badges, dropdowns |
| `rounded-lg` | `var(--radius)` | **14** | Cards (inner), large inputs |
| `rounded-xl` | `var(--radius) + 4px` | **20** | Cards (outer), modals, dialogs |
| `rounded-2xl` | `var(--radius) + 10px` | **25** | Large hero cards |
| `rounded-full` | 9999 | **9999** | Avatars, pills, circular buttons |

**Capped radius** (when applied to child of rounded parent):
- Inner radius = parent radius - border width
- E.g., button inside `rounded-xl` card: `20 - 1 = 19` → use 19 or just 11

**Pencil format:** `cornerRadius: [topLeft, topRight, bottomRight, bottomLeft]`
- All same: `cornerRadius: [11, 11, 11, 11]`
- Top only: `cornerRadius: [11, 11, 0, 0]`

---

## Typography

| Tailwind | fontSize (px) | lineHeight (px) | Notes |
|----------|--------------|-----------------|-------|
| `text-xs` | 12 | 16 | Labels, badges, timestamps |
| `text-sm` | 14 | 20 | Body text, buttons, inputs |
| `text-base` | 16 | 24 | Default body |
| `text-lg` | 18 | 28 | Emphasized body |
| `text-xl` | 20 | 28 | Section headings (H3) |
| `text-2xl` | 24 | 32 | Card titles (H2) |
| `text-3xl` | 30 | 36 | Page titles (H1) |
| `text-4xl` | 36 | 40 | Display text |
| `text-5xl` | 48 | 48 | Large display |

| Tailwind | fontWeight | Notes |
|----------|-----------|-------|
| `font-normal` | "400" | Body text |
| `font-medium` | "500" | Buttons, labels, nav items |
| `font-semibold` | "600" | Headings, card titles |
| `font-bold` | "700" | Strong emphasis |

| Tailwind | Pencil property | Value |
|----------|----------------|-------|
| `tracking-tight` | letterSpacing | -0.025em (approximate: -0.4px at 16px) |
| `tracking-wide` | letterSpacing | 0.025em |
| `leading-none` | lineHeight | equals fontSize |
| `leading-tight` | lineHeight | fontSize × 1.25 |
| `leading-normal` | lineHeight | fontSize × 1.5 |
| `truncate` | textOverflow | "ellipsis" (+ clip on parent) |
| `text-center` | textAlign | "center" |
| `text-left` | textAlign | "left" |
| `text-right` | textAlign | "right" |

**Font families:**
- Default UI text → `"Inter"` (fontFamily in Pencil)
- Code/mono text → `"JetBrains Mono"`

---

## Colors → Variable Mapping

### Background utilities (`bg-*`)

| Tailwind Class | Pencil `fill` | Notes |
|---------------|--------------|-------|
| `bg-background` | `"$--background"` | Page background |
| `bg-foreground` | `"$--foreground"` | Inverted background |
| `bg-card` | `"$--card"` | Card surface |
| `bg-primary` | `"$--primary"` | Primary filled buttons/badges |
| `bg-primary/10` | `"$--primary"` + opacity approach | Subtle primary tint |
| `bg-secondary` | `"$--secondary"` | Secondary buttons |
| `bg-muted` | `"$--muted"` | Muted backgrounds, badge bg |
| `bg-accent` | `"$--accent"` | Hover states, accent bg |
| `bg-destructive` | `"$--destructive"` | Destructive buttons |
| `bg-destructive/10` | `"$--destructive"` + opacity | Subtle destructive tint |
| `bg-popover` | `"$--popover"` | Dropdown/popover bg |
| `bg-sidebar` | `"$--sidebar"` | Sidebar background |
| `bg-transparent` | (no fill) | Remove fill |

### Text utilities (`text-*`)

| Tailwind Class | Pencil text `fill` | Notes |
|---------------|-------------------|-------|
| `text-foreground` | `"$--foreground"` | Primary text |
| `text-muted-foreground` | `"$--muted-foreground"` | Secondary/helper text |
| `text-primary` | `"$--primary"` | Primary colored text |
| `text-primary-foreground` | `"$--primary-foreground"` | Text on primary bg |
| `text-secondary-foreground` | `"$--secondary-foreground"` | Text on secondary bg |
| `text-card-foreground` | `"$--card-foreground"` | Text on cards |
| `text-accent-foreground` | `"$--accent-foreground"` | Text on accent bg |
| `text-destructive` | `"$--destructive"` | Error/destructive text |
| `text-destructive-foreground` | `"$--destructive-foreground"` | Text on destructive bg |
| `text-popover-foreground` | `"$--popover-foreground"` | Text in popovers |

### Border utilities (`border-*`)

| Tailwind Class | Pencil `stroke` | Notes |
|---------------|----------------|-------|
| `border` (default) | `{fill:"$--border", thickness:1, align:"inside"}` | Standard border |
| `border-input` | `{fill:"$--input", thickness:1, align:"inside"}` | Input borders |
| `border-primary` | `{fill:"$--primary", thickness:1, align:"inside"}` | Primary emphasis |
| `border-destructive` | `{fill:"$--destructive", thickness:1, align:"inside"}` | Error state |
| `border-2` | thickness: 2 | Thicker border |
| `border-b` | Bottom border only (use Separator component) | Divider line |
| `ring-*` | `{fill:"$--ring", thickness:2, align:"outside"}` | Focus rings (usually skip in mockup) |

### BridgeSync semantic colors

| Variable | Usage |
|----------|-------|
| `"$--success"` | Success states, approved badges |
| `"$--warning"` | Warning states, review badges |
| `"$--airlock-approved"` | Airlock approved status |
| `"$--airlock-review"` | Airlock in-review status |
| `"$--airlock-flagged"` | Airlock flagged status |
| `"$--freshness-fresh"` | Fresh data indicator |
| `"$--freshness-stale"` | Stale data indicator |
| `"$--freshness-offline"` | Offline data indicator |

---

## Layout

| Tailwind | Pencil Property | Value |
|----------|----------------|-------|
| `flex` / `flex-row` | `layout` | `"horizontal"` |
| `flex-col` | `layout` | `"vertical"` |
| `items-start` | `alignItems` | `"start"` |
| `items-center` | `alignItems` | `"center"` |
| `items-end` | `alignItems` | `"end"` |
| `items-stretch` | `alignItems` | `"stretch"` |
| `items-baseline` | `alignItems` | `"baseline"` |
| `justify-start` | `justifyContent` | `"start"` |
| `justify-center` | `justifyContent` | `"center"` |
| `justify-end` | `justifyContent` | `"end"` |
| `justify-between` | `justifyContent` | `"space_between"` |
| `justify-around` | `justifyContent` | `"space_around"` |
| `flex-wrap` | `wrap` | `true` |
| `overflow-hidden` | `clip` | `true` |
| `overflow-auto` | (skip) | Pencil has no scroll simulation |
| `relative` / `absolute` | (skip) | Use layout positioning instead |
| `z-*` | (skip) | Z-index not applicable in Pencil |

### Grid approximation

Pencil doesn't have CSS Grid. Approximate with nested flex:
- `grid grid-cols-2 gap-4` → horizontal frame with 2 equal-width child frames, gap: 16
- `grid grid-cols-3 gap-6` → horizontal frame with 3 children at `"fill_container"` width, gap: 24
- `col-span-2` → child with `width: "fill_container"` spanning proportionally (use fixed px if needed)

---

## Shadow

Pencil has limited shadow support. Approximate mappings:

| Tailwind | Pencil `shadow` | Notes |
|----------|----------------|-------|
| `shadow-sm` | `{x:0, y:1, blur:2, color:"#0000000D"}` | Subtle lift |
| `shadow` | `{x:0, y:1, blur:3, color:"#0000001A"}` | Default card shadow |
| `shadow-md` | `{x:0, y:4, blur:6, color:"#0000001A"}` | Elevated |
| `shadow-lg` | `{x:0, y:10, blur:15, color:"#0000001A"}` | Modal/popover |
| `shadow-none` | (remove shadow) | — |

---

## Opacity

| Tailwind | Pencil `opacity` | Notes |
|----------|-----------------|-------|
| `opacity-0` | 0 | Hidden |
| `opacity-50` | 0.5 | Half transparent |
| `opacity-75` | 0.75 | Slightly transparent |
| `opacity-100` | 1 | Fully opaque (default) |
| `bg-primary/10` | Use opacity on the fill element or approximate with a lighter color | 10% of primary |

---

## Skip List — Classes to Ignore

These Tailwind classes have no Pencil equivalent or are irrelevant for static mockups:

| Category | Classes | Reason |
|----------|---------|--------|
| **Hover states** | `hover:*` | Static mockup |
| **Focus states** | `focus:*`, `focus-visible:*`, `focus-within:*` | Static mockup |
| **Active states** | `active:*` | Static mockup |
| **Dark mode** | `dark:*` | Handled by Pencil variable theming |
| **Transitions** | `transition-*`, `duration-*`, `ease-*` | No animation in mockup |
| **Transforms** | `translate-*`, `rotate-*`, `scale-*` | Skip unless critical to layout |
| **Data attributes** | `data-[*]:*` | Runtime conditional styling |
| **Group/peer** | `group-*`, `peer-*` | Runtime interaction |
| **Responsive** | `sm:*`, `md:*`, `lg:*`, `xl:*` | Build for target breakpoint only |
| **Print** | `print:*` | Not applicable |
| **Animate** | `animate-*` | No animation |
| **Cursor** | `cursor-*` | Not applicable |
| **Selection** | `select-*` | Not applicable |
| **Scroll** | `scroll-*` | Not applicable |
| **SR only** | `sr-only` | Accessibility, not visual |
