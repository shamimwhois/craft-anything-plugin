# Craft Anything CLI and MCP Server Reference

The `craft-anything-cli` executable serves dual roles: a standalone command-line reverse-engineering and rebuilding tool, and a stdio MCP server exposing 320 tools (300 engine tools plus AI and setup tools) to agent runtimes.

## Global Options

```text
craft-anything-cli [OPTIONS] <COMMAND>

Options:
  --format <FORMAT>        Output format: json, text, md (alias: --output-format) [default: json]
  --json                   Shorthand for --format json
  --project <PATH>         Project folder (*.cany): evidence, memory, and journal stored here
  --allow-run              Allow tools that run code or change a device without interactive prompts
  --deep                   Deep mode for this run: tools may read internal code, files, page source
  --clean-room             Enforce clean room for this run: nothing inside the target is read
  -h, --help               Print help
  -V, --version            Print version
```

> When a tool subcommand defines its own `--format` flag (e.g., `core-target-open`), pass `--output-format` or place `--format` before the tool name.

## Subcommands Overview

| Command | Usage | Description |
| :--- | :--- | :--- |
| `mcp` | `craft-anything-cli mcp [options]` | Runs the stdio MCP server for agent runtimes |
| `rebuild` | `craft-anything-cli rebuild <target> "<req>"` | Full Study → Build → Check → Ready rebuild workflow |
| `setup` | `craft-anything-cli setup [options]` | Configures coding-agent clients (`antigravity`/`agy`, `claude_code`, `codex`, `cursor`, etc.) |
| `doctor` | `craft-anything-cli doctor [--client <id>]` | Diagnostics for installed clients, engines, AI backends, and MCP server |
| `uninstall` | `craft-anything-cli uninstall` | Removes Craft Anything's registrations and skill files cleanly |
| `commands` | `craft-anything-cli commands` | Lists all 320 tools grouped by toolset |
| `capabilities` | `craft-anything-cli capabilities` | Reports toolsets, tool availability, and engine readiness |
| `triage` | `craft-anything-cli triage <path>` | Opens a file and runs an initial static look |
| `report` | `craft-anything-cli report [path] [--html] [--out <file>]` | Generates a Markdown or self-contained HTML investigation report |
| `chat` | `craft-anything-cli chat [options]` | Streams AI agent Q&A regarding a target to stdout |
| `ai` | `craft-anything-cli ai <subcommand>` | Manages configured AI backends (`list`, `detect`, `add`, etc.) |
| `<tool>` | `craft-anything-cli <tool> [path] [--json '{..}' \| @file \| -]` | Runs any individual engine tool directly from the CLI |

## MCP Server Configuration

```bash
craft-anything-cli mcp [OPTIONS]
```

### Key MCP Flags
- `--all-tools`: Exposes all 320 tools instead of only the Essentials core subset plus dynamically enabled toolsets.
- `--restricted`: Shared-host safeguard; disables machine-acting tools and disables web/capture tools by default.
- `--allow-web`: Re-enables web inspection tools (`web_site_open`, etc.) under `--restricted`.
- `--allow-capture`: Re-enables screen/window capture tools (`web_site_capture`, `web_page_states_capture`) under `--restricted`.
- `--inbox <dir>`: Directory where `core_person_ask` and `core_action_approve` deposit `<id>.request.json` and read `<id>.answer.json`.
- `--target <JSON>`: Repeatable target metadata JSON passed from the desktop app (active target last).

### Antigravity MCP Configuration Snippet
Once `craft-anything-cli` is installed, you can register it either inside this plugin (`~/.gemini/config/plugins/craft-anything/mcp_config.json`) or globally (`~/.gemini/config/mcp_config.json`):

```json
{
  "mcpServers": {
    "craft-anything": {
      "command": "craft-anything-cli",
      "args": ["mcp", "--all-tools"]
    }
  }
}
```

### CRITICAL Setup Warning
Never run `craft-anything-cli setup --yes` (or `setup --client <id>`) against an existing client entry that already carries `--all-tools`. Default `setup` writes plain `mcp` without `--all-tools`, silently downgrading the tool list to the core subset. Even if `doctor` warns about "a different copy or shape of the command", inspect the config file first — if `args` includes `--all-tools`, leave it alone or edit manually. `setup --dry-run` is always read-only and safe to run.

## Toolsets and Dynamic Enabling

Without `--all-tools`, the MCP server advertises only the **Core / Essentials** toolset initially. Query and activate additional toolsets on demand:

| Toolset | Key Capabilities |
| :--- | :--- |
| `core` | Session state, project files, investigation lifecycle, evidence storage, person inbox |
| `native` | ELF, PE, Mach-O inspection, disassembly, decompilation, imports/exports, Ghidra bridge |
| `javascript` | Electron app parsing, `.asar` extraction, JavaScript bundle analysis, oxc AST exploration |
| `android` | APK package analysis, DEX disassembly, `AndroidManifest.xml` inspection, resource extraction |
| `managed` | .NET assemblies, CIL instructions, metadata tables, PDB symbols |
| `formats` | WebAssembly modules, Go symbol tables, PE resource trees, firmware images, crash dumps, PCAP/HAR, SQLite |
| `web` | Live website inspection, responsive layout measurements (desktop/tablet/mobile) |
| `capture` | Window discovery, window screenshots, active desktop observation |
| `application` | Multi-version application diffing and binary similarity comparison |

Dynamic toolset controls:
- `list_toolsets`: Lists all toolsets and whether each is currently enabled.
- `enable_toolset {"name": "<toolset>"}`: Enables a toolset for the active session.

## Working Memory and Evidence Tools

Keep investigations durable across context resets:
- `core_investigation_show`: Reads the active brief, plan, hypotheses, and handoff note.
- `core_session_show`: Shows open targets and session settings.
- `core_brief_write`: Records objective, scope, targets, constraints, and definition of done.
- `core_plan_update`: Maintains numbered steps with statuses (`todo`, `doing`, `done`, `blocked`).
- `core_hypothesis_record`: Logs a falsifiable claim and its confirming/refuting prediction.
- `core_hypothesis_update`: Marks a hypothesis `supported`, `refuted`, or `abandoned` with `ev_...` IDs.
- `core_finding_record`: Records a settled conclusion anchored to one or more `ev_...` Evidence IDs.
- `core_handoff_write`: Writes a concise handoff note for the next session or operator.
- `core_journal_read`: Inspects prior tool calls and model turns.
- `core_evidence_browse`: Paginates stored evidence records in `investigation.cany/evidence/`.
- `core_unknown_add`: Records unanswered questions and explicit search boundaries.
