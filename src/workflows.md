# Workflows and commands

Type `/` in the input box to see the commands. The set of commands depends on the program the
window works with (see [Programs](programs.md)): the task workflows and `/camdir` are available
with a CAM system only.

## Task workflows

Ten task-oriented workflows. Each has a slash command and a card in the **Get started** panel, and
focuses the agent on its task. The panel can be minimized and is hidden while the agent answers.

| Command | Workflow | Description |
|---------|----------|-------------|
| `/tutorial` | Tutorial | Learn CAM Agent basics step by step |
| `/setup` | Setup helper | Machine, material, geometry — no operations |
| `/feature` | Feature recognition | Detect pockets, holes, chamfers in the built-in 3D viewer |
| `/yolo` | Yolo | Full auto — from model to G-code |
| `/scan` | Scan project | Review current project state |
| `/wizard` | Technology wizard | Operations, tools, simulation, G-code |
| `/check` | Troubleshooting | Verify collisions and gouges |
| `/feeds` | Feeds & speeds | Optimize cutting parameters |
| `/tools` | Tool picker | Assemble tool sets from libraries |
| `/cost` | Cost estimate | Cycle time and cost analysis |

## System commands

| Command | Action |
|---------|--------|
| `/open` | Load a STEP/IGES file |
| `/camdir` | Select the CAM system executable |
| `/index` | Scan the project structure (with a project loaded) |
| `/explain` | Describe the current configuration (with a project loaded) |
| `/skill` | Import a `.md` or `.txt` file as your own skill |
| `/skills` | List the skills, built-in and your own, and remove your own |
| `/theme` | `light`, `dark` or `auto`; without an argument names the current theme |
| `/clear` | Start a new conversation |

## Keyboard shortcuts

- `Enter` — send the message; `Shift+Enter` — new line
- `Up` / `Down` — previous and next messages you sent
- `Tab` or `Enter` — accept the highlighted completion
- `Esc` — stop the agent's answer
- `Ctrl+O` — open a model
- `Ctrl+V` — paste an image from the clipboard
- `@` followed by a file name — mention a file of the project folder
