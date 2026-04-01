# Customization Guide

## Config File Reference

The config file (`wireframe-to-hifi.config.yaml`) controls all project-specific behavior. Place it at your project root.

### Top-Level Settings

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `project_name` | string | Yes | Your project name (used in playbook headers) |
| `user_name` | string | No | Your name (used in playbook entries) |
| `communication_language` | string | No | Language for skill output (default: English) |
| `user_skill_level` | string | No | `beginner` / `intermediate` / `advanced` |

### Design System Settings

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `design_system.framework` | string | Yes | `shadcn` or `custom` |
| `design_system.preset_code` | string | No | shadcn preset code from the preset URL |
| `design_system.primary_color_light` | string | Yes | Primary color hex (light mode) |
| `design_system.primary_color_dark` | string | Yes | Primary color hex (dark mode) |
| `design_system.font_family` | string | Yes | Font family available in Pencil |
| `design_system.icon_library` | string | No | `lucide` (default) or `hugeicons` |
| `design_system.radius_base` | number | Yes | Base border radius in px |

### Path Settings

All paths support `{project-root}` for the project directory.

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `paths.wireframes_dir` | string | Yes | Directory containing .excalidraw files |
| `paths.pen_file` | string | Yes | Master Pencil design file |
| `paths.exports_dir` | string | Yes | PNG export output directory |
| `paths.playbook` | string | Yes | Design playbook file path |
| `paths.screen_log` | string | Yes | Screen tracking log path |
| `paths.components_dir` | string | No | shadcn component source directory |
| `paths.ux_spec` | string | No | UX specification document |
| `paths.globals_css` | string | No | CSS custom properties file |
| `paths.design_system_doc` | string | No | Design system documentation |

### Personas

Define custom personas for density and emotion targeting in Step 3:

```yaml
personas:
  - name: "Power User"
    density: "dense"        # dense | medium | minimal | low
    emotion: "empowerment"  # Emotional goal for this persona's screens
    description: "Active daily, complex workflows"
```

If no personas are defined, the skill uses generic archetypes.

## Customizing Design Tokens

### Colors

The skill reads colors from three possible sources (in priority order):

1. **Your `globals.css`** — if `paths.globals_css` is set, Step 2 reads CSS custom properties
2. **Config values** — `primary_color_light`/`primary_color_dark` from config
3. **Preset defaults** — derived from the shadcn preset if `preset_code` is set

To add domain-specific colors (e.g., status indicators), add them as Pencil variables in Step 2's setup process. They'll be available as `$--your-variable` in all subsequent designs.

### Typography

The skill uses standard Tailwind typography scale by default: 12, 14, 16, 20, 24, 30px. This is enforced during validation (Step 5). To modify:

- Edit `skill/refs/shadcn-rules-digest.md` Section 8 (Visual Hierarchy) to update the allowed font sizes
- Update validation criteria in `skill/steps/step-05-validate.md` Section 5.2b

### Spacing

Standard Tailwind 4px spacing scale is used. Customize by editing the mapping tables in `skill/refs/tailwind-to-pencil.md`.

### Border Radius

The radius scale is derived from `radius_base` using multipliers:

| Name | Multiplier | Example (base=14) |
|------|-----------|-------------------|
| sm | x0.6 | 8px |
| md | x0.8 | 11px |
| lg | x1.0 | 14px |
| xl | x1.4 | 20px |

## Adding Custom Anti-Patterns

As you convert screens, the design playbook captures lessons automatically. For patterns that should apply to ALL future screens (not just recommendations), add them to `skill/refs/shadcn-rules-digest.md`:

- **Section 9** — Pencil anti-patterns (things to avoid)
- **Section 10** — Reusable micro-patterns (proven compositions)

## Extending Layout Templates

The skill ships with 6 layout templates in `skill/steps/step-04-design.md`. To add a new template:

1. Find the "Layout Templates" section in step-04-design.md
2. Add your template following the existing format:
   ```
   ### Template: {Name}
   Use for: {description}
   Structure: {frame hierarchy}
   Key properties: {dimensions, layout direction, gaps}
   ```

## Adding Domain Components

If your project has custom components beyond shadcn (e.g., domain-specific widgets):

1. Build them in Pencil during Step 3b (or manually)
2. Mark them as `reusable: true`
3. Document their structure in the design playbook
4. Add their IDs to the screen-log `component_ids` section
