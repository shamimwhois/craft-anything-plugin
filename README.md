# Craft Anything — Antigravity Plugin

An Antigravity plugin packaging the [`akillness/jeo-skills`](https://github.com/akillness/jeo-skills) **`craft-anything`** skill, offline preflight/project-inspection scripts, evaluation suite, operational rules, and a dedicated investigator subagent for operating [`storytold/craft-anything`](https://github.com/storytold/craft-anything) — the open-source pure-Rust clean-room software inspection, reverse-engineering, and AI rebuilding engine.

## What's Included

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **Manifest** | `plugin.json` | Antigravity plugin metadata, logo, and starter prompts |
| **Operator Skill** | `skills/craft-anything/SKILL.md` | Full operator runbook covering Clean Room vs Deep mode, CLI/MCP, Study → Build → Check → Ready rebuilds, investigation memory, and approval gates |
| **References** | `skills/craft-anything/references/` | `upstream.md`, `cli-mcp.md`, `rebuild-workflow.md`, and `recovery.md` |
| **Offline Scripts** | `skills/craft-anything/scripts/` | `preflight.py` (offline host/checkout gate) and `project_inspect.py` (inspect/validate/init `craft.json` and `.cany` folders) |
| **Eval Suite** | `skills/craft-anything/evals/evals.json` | 5 behavioral evaluation scenarios from `akillness/jeo-skills` |
| **Always-On Rules** | `rules/AGENTS.md` | Enforces Clean Room defaults, Evidence IDs, approval gates, `--all-tools` protection, and routing discipline |
| **Investigator Agent** | `agents/craft-anything-investigator.md` | Specialized subagent for clean-room investigations, memory continuity, and rebuild parity audits |

## Installing This Plugin

### Antigravity (Global Plugin)
```bash
git clone https://github.com/shamimwhois/craft-anything-plugin.git ~/.gemini/config/plugins/craft-anything
```

### Universal Skills CLI
```bash
npx -y skills add shamimwhois/craft-anything-plugin --skill craft-anything
```

## Prerequisites & Installing `craft-anything-cli`

The bundled offline scripts work immediately with Python 3.10+ (`py` on Windows, `python3` on macOS/Linux). To execute live inspections, rebuilds, or the 320-tool MCP server, install `craft-anything-cli`:

### Option A: Official Release Binaries (Recommended on Windows/macOS/Linux)
Download from [storytold/craft-anything Releases](https://github.com/storytold/craft-anything/releases/latest):
- **Windows:** `craft-anything-<ver>-windows-x64.msi` or `craft-anything-<ver>-windows-x64-portable.zip` (also `arm64`)
- **macOS:** `craft-anything-<ver>-macos-universal.dmg` (includes CLI) or `craft-anything-cli-<ver>-macos-universal.zip`
- **Linux:** `.AppImage` (`<AppImage> --cli <cmd>`), `.deb`, `.rpm`, or `.tar.gz`

### Option B: Build from Source (Rust 1.97+)
```bash
git clone https://github.com/storytold/craft-anything.git
cd craft-anything
cargo install --path apps/craft-anything-cli
craft-anything-cli doctor
```

## Enabling the Craft Anything MCP Server in Antigravity

Once `craft-anything-cli` is installed and on your `PATH`, you can wire its 320-tool MCP server directly into this plugin by creating `mcp_config.json` in this plugin directory (`~/.gemini/config/plugins/craft-anything/mcp_config.json`):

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

> **Tip:** To run in restricted mode on shared hosts, replace `"--all-tools"` with `["mcp", "--restricted", "--allow-web"]`.
>
> **Warning:** Never run `craft-anything-cli setup --yes` against a client config entry that already has `--all-tools` — default `setup` writes plain `mcp` and drops `--all-tools`. Always inspect changes with `craft-anything-cli setup --dry-run` first.

## Running Bundled Scripts

On **Windows** (using `py` launcher):
```powershell
py "$env:USERPROFILE\.gemini\config\plugins\craft-anything\skills\craft-anything\scripts\preflight.py" --json
py "$env:USERPROFILE\.gemini\config\plugins\craft-anything\skills\craft-anything\scripts\project_inspect.py" inspect <project-dir> --json
```

On **macOS / Linux**:
```bash
python3 ~/.gemini/config/plugins/craft-anything/skills/craft-anything/scripts/preflight.py --json
python3 ~/.gemini/config/plugins/craft-anything/skills/craft-anything/scripts/project_inspect.py inspect <project-dir> --json
```

## Attribution & Licensing

- Adapted from [`akillness/jeo-skills`](https://github.com/akillness/jeo-skills) (`.agent-skills/craft-anything`) and [`storytold/craft-anything`](https://github.com/storytold/craft-anything) (dual-licensed **MIT OR Apache-2.0**).
- The SVG icon in `assets/logo.svg` is an original geometric icon created for this plugin and does **not** use proprietary ArtCraft trademarks from `docs/brand/`.
