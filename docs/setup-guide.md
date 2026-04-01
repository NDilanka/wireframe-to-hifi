# Setup Guide

## Prerequisites

### 1. Claude Code CLI

Install Claude Code from [claude.ai/code](https://claude.ai/code). The skill runs inside Claude Code's conversation context.

### 2. Pencil MCP Server

The skill requires a running Pencil MCP server. Install and configure it following the [Pencil documentation](https://pencil.li).

Verify Pencil MCP is working:
- In Claude Code, try: `get_editor_state` — should return the current Pencil editor state
- If it fails, check your MCP server configuration in Claude Code settings

### 3. Excalidraw Wireframes

Create your wireframes in [Excalidraw](https://excalidraw.com) and save as `.excalidraw` files. Name them with a screen ID prefix for easy reference:

```
wireframes/
  SCR-001_login.excalidraw
  SCR-002_signup.excalidraw
  SCR-003_dashboard.excalidraw
```

## Installation

### Step 1: Copy the skill

```bash
cp -r skill/ your-project/.claude/skills/wireframe-to-hifi/
```

The skill folder should be at:
```
your-project/
  .claude/
    skills/
      wireframe-to-hifi/
        SKILL.md
        workflow.md
        steps/
        refs/
```

### Step 2: Create the config file

Copy the starter config to your project root:

```bash
cp examples/starter/config.yaml your-project/wireframe-to-hifi.config.yaml
```

### Step 3: Edit the config

Open `wireframe-to-hifi.config.yaml` and customize:

```yaml
project_name: "My App"

design_system:
  framework: "shadcn"
  preset_code: "your-shadcn-preset-code"   # From shadcn's preset URL
  primary_color_light: "#3b82f6"            # Your primary color (light mode)
  primary_color_dark: "#60a5fa"             # Your primary color (dark mode)
  font_family: "Inter"                      # Must be available in Pencil
  icon_library: "lucide"                    # lucide or hugeicons
  radius_base: 14                           # Your --radius value in px

paths:
  wireframes_dir: "{project-root}/wireframes"
  pen_file: "{project-root}/designs/app.pen"
  exports_dir: "{project-root}/designs/exports"
  playbook: "{project-root}/designs/playbook.md"
  screen_log: "{project-root}/designs/screen-log.yaml"
```

### Step 4: Copy starter templates (optional)

```bash
cp examples/starter/screen-log.yaml your-project/designs/screen-log.yaml
cp examples/starter/design-playbook.md your-project/designs/playbook.md
```

These will be created automatically on first run if they don't exist.

## First Run

1. Open Claude Code in your project directory
2. Say: `convert wireframe SCR-001` (or whatever your first screen ID is)
3. The skill will:
   - Load your config
   - Check for a design system .pen file
   - If none exists, run **Step 2 (Setup)** to create the design system with your tokens
   - Then proceed to analyze and convert the wireframe

The first run takes longer because it sets up the design system. Subsequent screens are faster.

## Troubleshooting

### "Pencil MCP not connected"
- Verify Pencil MCP server is running
- Check Claude Code MCP settings for the Pencil server configuration
- Try `get_editor_state` to test the connection

### ".pen file not found"
- The .pen file is created during Step 2 (first run). Make sure the path in `config.paths.pen_file` is accessible.
- If the .pen file exists but isn't detected, open it in Pencil first.

### "Wireframe file not found"
- Check that your `.excalidraw` files are in the configured `wireframes_dir`
- Verify the screen ID matches the file name prefix (e.g., `SCR-001` matches `SCR-001_login.excalidraw`)

### "batch_design failed"
- Check the operation count — max 25 per call
- Verify all node IDs are valid (use `batch_get` to discover current IDs)
- Ensure text nodes have `fill` property set
- Check that `textGrowth` is set before `width`/`height` on text nodes

### Design system colors look wrong
- Verify your `globals.css` path is correct in the config
- Check that color values in config match your actual design tokens
- Use `get_variables` to inspect current Pencil variables
