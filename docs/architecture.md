# Architecture

## Step-File Architecture

The skill uses a **step-file architecture** where each step is a self-contained markdown file that Claude Code reads and follows sequentially. This design was chosen over a single large prompt for several reasons:

1. **Context management** — Each step loads only the information needed, keeping the context window focused
2. **Reproducibility** — The same input produces the same sequence of operations
3. **Debuggability** — When something goes wrong, you know exactly which step failed
4. **Maintainability** — Individual steps can be updated without affecting others
5. **Conditional execution** — Steps 2 and 3b only run when needed

## Step Sequence

```
                    ┌─────────────────┐
                    │  step-01-init   │
                    │  Load config,   │
                    │  playbook,      │
                    │  resolve screen │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
              ┌─No──│ Design system   │──Yes─┐
              │     │ .pen exists?    │      │
              │     └─────────────────┘      │
     ┌────────▼────────┐                     │
     │  step-02-setup  │                     │
     │  Create design  │                     │
     │  system, tokens │                     │
     │  & components   │                     │
     └────────┬────────┘                     │
              │                              │
              └──────────────┬───────────────┘
                    ┌────────▼────────┐
                    │ step-03-analyze │
                    │ Read wireframe, │
                    │ plan layout,    │
                    │ check components│
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
              ┌─No──│   Missing       │──Yes─┐
              │     │  components?    │      │
              │     └─────────────────┘      │
              │                     ┌────────▼──────────┐
              │                     │ step-03b-build    │
              │                     │ Build missing     │
              │                     │ components        │
              │                     └────────┬──────────┘
              │                              │
              └──────────────┬───────────────┘
                    ┌────────▼────────┐
                    │ step-04-design  │
                    │ Execute         │
                    │ batch_design    │
                    │ operations      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │step-05-validate │
                    │ Screenshot,     │◄──┐
                    │ compliance,     │   │ Polish loop
                    │ fix issues      │───┘ (max 3 rounds)
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ step-06-export  │
                    │ PNG export,     │
                    │ screen log      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ step-07-learn   │
                    │ Reflect,        │
                    │ append playbook │──── Playbook feeds into
                    └─────────────────┘     next screen's Step 1
```

## State Flow

Variables are set in one step and consumed in subsequent steps. Here's the complete mapping:

### Set in Config (available everywhere)
- `{{project_name}}` — Project name
- `{{user_name}}` — User name
- `{{communication_language}}` — Output language
- `{{config.design_system.*}}` — All design system settings
- `{{config.paths.*}}` — All path settings
- `{{config.personas}}` — Persona definitions

### Set in Step 1 (Init)
| Variable | Description | Used In |
|----------|-------------|---------|
| `{{screen_id}}` | Screen identifier (e.g., "SCR-003") | Steps 3-7 |
| `{{screen_name}}` | Human-readable name | Steps 4-7 |
| `{{wireframe_path}}` | Path to .excalidraw file | Step 3 |
| `{{design_system_ready}}` | Whether .pen file exists | Routes to Step 2 or 3 |
| `{{playbook_lessons}}` | Accumulated lessons from prior screens | Steps 3-4 |
| `{{entry_count}}` | Number of playbook entries | Steps 1, 7 |

### Set in Step 2 (Setup) — first run only
| Variable | Description | Used In |
|----------|-------------|---------|
| `{{design_system_pen}}` | Path to the created .pen file | Steps 3-7 |
| `{{component_ids}}` | Map of component names to node IDs | Steps 3, 3b, 4 |
| `{{design_tokens}}` | All design token variable names | Steps 4-5 |

### Set in Step 3 (Analyze)
| Variable | Description | Used In |
|----------|-------------|---------|
| `{{layout_type}}` | Layout classification | Steps 4-7 |
| `{{primary_persona}}` | Target persona | Steps 4-7 |
| `{{has_missing_components}}` | Whether Step 3b is needed | Routes to 3b or 4 |
| `{{missing_components}}` | List of components to build | Step 3b |
| `{{component_research}}` | Cached component specs | Step 3b |
| `{{design_approach}}` | "A" (manual) or "B" (AI agent) | Step 4 |

### Set in Step 4 (Design)
| Variable | Description | Used In |
|----------|-------------|---------|
| `{{pen_file_path}}` | Path to the .pen file | Steps 5-7 |
| `{{screen_node_id}}` | Root node ID of the screen frame | Steps 5-7 |
| `{{total_batch_design_calls}}` | Count of batch_design calls | Steps 5-7 |
| `{{total_operations}}` | Total operations across all calls | Step 7 |

### Set in Step 5 (Validate)
| Variable | Description | Used In |
|----------|-------------|---------|
| `{{polish_round}}` | Number of fix iterations | Steps 6-7 |

### Set in Step 7 (Learn)
| Variable | Description | Used In |
|----------|-------------|---------|
| `{{total_screens_completed}}` | Running counter | Next invocation |
| `{{suggested_screen_id}}` | Recommended next screen | User guidance |

## The 25-Operation Limit

Each `batch_design` call is limited to 25 operations. This is a Pencil MCP constraint that ensures reliable execution. Complex screens are decomposed into multiple calls:

1. **By visual region** — Build the sidebar, then the content area, then the footer
2. **By component type** — Build all form fields, then buttons, then decorative elements
3. **By dependency** — Build parent frames first, then insert children

Typical operation counts:
- Simple screen (login, error page): 15-25 ops, 1 call
- Medium screen (settings, form): 30-50 ops, 2-3 calls
- Complex screen (dashboard, admin panel): 60-100+ ops, 3-5 calls

## Auto-Improvement Loop

The playbook is the skill's learning mechanism:

1. **Step 7** appends lessons after each screen (what worked, pitfalls, reusable patterns)
2. **Step 1** reads the entire playbook before every new screen
3. Over time, the playbook accumulates project-specific knowledge that makes subsequent screens faster and higher quality

In the BridgeSync project, the playbook grew to 1,500+ lines over 94 screens. Early screens needed 2-3 polish rounds; later screens averaged 0-1.

## Reference Files

Two reference files are loaded on-demand (not part of the step sequence):

- **`refs/shadcn-rules-digest.md`** — Loaded during Steps 3, 4, and 5. Contains shadcn composition rules, Pencil anti-patterns, and reusable micro-patterns.
- **`refs/tailwind-to-pencil.md`** — Loaded during Step 3b. Contains comprehensive Tailwind CSS to Pencil property mapping tables.

These files can be extended with project-specific patterns as you discover them.
