---
name: craft-anything
description: >-
  Operate storytold/craft-anything, the open-source pure-Rust clean-room software
  reverse engineering and AI rebuilding engine, its desktop app, `craft-anything-cli`,
  and MCP server. Use when a user asks to inspect how shipped software works
  (binaries, Electron/JS, Android APK, .NET, WebAssembly, firmware, packet captures),
  run clean-room or deep analysis, execute `craft-anything-cli rebuild` to study and
  rebuild software with coding agents (Antigravity, Claude Code, Copilot, Grok),
  run `craft-anything-cli doctor/setup/mcp`, manage durable investigation memory
  (briefs, plans, hypotheses, findings, handoffs), or inspect source-pinned checkouts.
  Keep code execution, device changes, live network targets, and agent configuration
  writes approval-gated. Route generic repository searches to codebase tools and
  authenticated browser automation to the browser subagent.
license: MIT OR Apache-2.0
metadata:
  version: "0.7.0"
  source: https://github.com/storytold/craft-anything
  skill_origin: https://github.com/akillness/jeo-skills
  jeo_pinned_commit: 56aa31976b4ff0950e6b34ba020b0a568d2462fa
  upstream_inspected_commit: bb3209f684b1c46c7bb03a7786a9bef06c02738a
---

# Craft Anything Operator

Operate **`storytold/craft-anything`** safely and methodically for shipped-software investigation and clean-room rebuilding.

## When to Use This Skill

Use Craft Anything when an answer or rebuild depends on software that was **built and shipped**:
- Shipped executables and libraries (ELF, PE, Mach-O), WebAssembly, Go symbols, or firmware.
- Packaged desktop apps: Electron apps, `.asar` archives, JavaScript bundles, or .NET assemblies.
- Mobile packages: Android APKs, DEX code, manifests, and packaged resources.
- Live network packet captures (PCAP/HAR), crash dumps, or SQLite/database files.
- Rebuilding software from an existing website, app, or game using a clean-room workflow where an AI coding agent creates an independent implementation in Rust, Godot, Unity, Unreal, or web stacks.
- Operating `craft-anything-cli`, its 320-tool stdio MCP server, or the desktop workbench.

**When NOT to use this skill:**
- If you already have the local source code and reading it answers the question, use normal repository search/read tools instead.
- For generic authenticated browser automation on already-logged-in sessions, delegate to the `browser` subagent.
- For ordinary debugging of local project bugs, use standard debugging workflows.

## Clean Room vs. Deep Mode

Craft Anything enforces a strict operational distinction:
- **Clean room (default):** Nothing inside the target program is read — no source, internal bytecode, decompiled functions, or private assets. Craft Anything works exclusively from externally observable facts: screenshots, measured layout, colors, fonts, spacing, visible copy, and open windows. Tools that inspect internals are refused with `details.reason: clean_room`. Tell the user when a question requires Deep mode instead of working around it. During rebuilds, coding agents must not read, list, or execute files inside the original target folder; they build strictly from harvested captures, references, and specifications.
- **Deep mode:** Reads internal code, disassembles, decompiles, inspects JavaScript bundles, and bridges to Ghidra when installed. Deep mode is strictly for software the user owns or is explicitly authorized to examine. Activate per-run with `--deep` on the CLI, or in-app via `settings_set deep_mode true`.

## Instructions

1. **Run the offline preflight gate first.**
   Before invoking upstream binaries or builds, run the bundled read-only offline preflight script (located in this skill's `scripts/` folder at `~/.gemini/config/plugins/craft-anything/skills/craft-anything/scripts/preflight.py`):
   - **Windows (PowerShell):**
     ```powershell
     py "$env:USERPROFILE\.gemini\config\plugins\craft-anything\skills\craft-anything\scripts\preflight.py" --json
     ```
   - **macOS / Linux:**
     ```bash
     python3 ~/.gemini/config/plugins/craft-anything/skills/craft-anything/scripts/preflight.py --json
     ```
   Add `--repo <PATH> --expect-commit <40-char-sha>` when verifying a supplied source checkout (for example `56aa31976b4ff0950e6b34ba020b0a568d2462fa` from `akillness/jeo-skills`, or `bb3209f684b1c46c7bb03a7786a9bef06c02738a` for v0.7.0). Preflight is read-only, makes no network requests, rejects symlinks, and never executes unverified binaries.

2. **Connect or fit-check the installation only when needed.**
   Read [references/upstream.md](./references/upstream.md) and [references/cli-mcp.md](./references/cli-mcp.md).
   - If `craft-anything` MCP tools are already available in your live tool list, go straight to work and trust the live tool schemas over static docs.
   - Otherwise verify the CLI install:
     ```bash
     craft-anything-cli --version
     craft-anything-cli doctor
     craft-anything-cli capabilities
     ```
   - If building from source, verify Rust 1.97+ (`cargo --version`, `rustc --version`). On Debian/Ubuntu desktop builds, ensure GTK/Wayland libraries are installed.

3. **Rebuild targets deliberately (Study → Build → Check → Ready).**
   Read [references/rebuild-workflow.md](./references/rebuild-workflow.md).
   ```bash
   craft-anything-cli rebuild <target> "<request>" [options]
   ```
   - `<target>`: web URL (`https://...`), absolute application/file path, or `-` for prompt-only builds.
   - Refinement rounds: `--rounds 2` (default).
   - Coding agent backend: `--backend "Antigravity"` (or `"Claude Code"`, `"GitHub Copilot"`, `"Grok"`).
   - Target engine/stack: `--build-with <engine>` (e.g., `rust`, `godot`, `unity`, `unreal`).
   - Workspace paths: `--project-folder <dir>` (with `--existing edit|start-from` if non-empty) or `--continue-in <dir>` (`--resume` to resume interrupted runs).
   - Non-interactive safety: `--unattended` auto-answers questions with the first choice and **fails closed** (refuses) external approvals.

4. **Serve and configure MCP tools safely.**
   To expose all 320 Craft Anything tools to an MCP client:
   ```bash
   craft-anything-cli mcp --all-tools
   ```
   - By default without `--all-tools`, only the small core Essentials toolset is exposed; call `list_toolsets` and `enable_toolset {"name": "<toolset>"}` dynamically as needed.
   - Shared-host restriction: `--restricted` disables machine-acting tools; selectively re-enable with `--allow-web` and `--allow-capture`.
   - Human approval inbox: `--inbox <dir>` writes `<id>.request.json` and consumes `<id>.answer.json`.
   - Client setup: always run `craft-anything-cli setup --dry-run` (or `setup --client antigravity --dry-run`) first and show the plan before applying.
   - **CRITICAL:** Never run `craft-anything-cli setup --yes` (or `setup --client ...`) over an existing client config entry that already carries `--all-tools`. Default `setup` writes plain `mcp` and silently strips `--all-tools` back to the core subset. Inspect the config file first; if `args` includes `--all-tools`, leave it intact or edit manually.

5. **Maintain durable investigation memory.**
   Long investigations outlive any single context window. Persist structured state in the `.cany` project every time:
   - **Start/resume:** call `core_investigation_show` and `core_session_show` first; continue from any existing handoff instead of starting over.
   - **Define scope:** write the brief (`core_brief_write`) and initial numbered plan (`core_plan_update`) before running analysis tools.
   - **Predict, then verify:** record falsifiable claims (`core_hypothesis_record`), run targeted paginated calls (summary first, then `offset`/`limit`), and update verdicts with Evidence IDs (`core_hypothesis_update`: `supported`, `refuted`, `abandoned`).
   - **Settle findings:** record verified statements via `core_finding_record` anchored to one or more `ev_...` Evidence IDs. Register search boundaries and gaps with `core_unknown_add`.
   - **End every turn with handoff:** call `core_handoff_write` summarizing status, next steps, and dead ends/traps to avoid.
   - Inspect or validate project folders offline with `scripts/project_inspect.py`:
     - **Windows:** `py "$env:USERPROFILE\.gemini\config\plugins\craft-anything\skills\craft-anything\scripts\project_inspect.py" inspect <dir> --json`
     - **macOS/Linux:** `python3 ~/.gemini/config/plugins/craft-anything/skills/craft-anything/scripts/project_inspect.py inspect <dir> --json`

6. **Start by target type (format-aware, not filename-aware).**

   | Target | First Step |
   | :--- | :--- |
   | Native executable or library (ELF, PE, Mach-O) | `core_target_open`, then `native` toolset overview, search, and function tools |
   | Electron app, `.asar`, or JavaScript bundle | `core_target_open` on app/archive, then `javascript` toolset |
   | Android APK / DEX | `core_target_open`, then `android` toolset |
   | .NET assembly | `core_target_open`, then `managed` toolset |
   | WebAssembly, Go, PE resources, firmware, crash dumps | `formats` toolset |
   | Live web page or desktop window | `web` / `capture` toolsets (observation only in Clean room) |
   | Two versions of the same app | Open both, then `application` toolset comparison tools |

   If the user says "my app" without naming a target, ask which path or URL — never guess with an example file.

7. **Gate consent, side effects, and errors.**
   - Tools that execute target code or change devices return `consent_required` — explain what the action does and get explicit user confirmation; never bypass it.
   - AI asset generation (`--generate-assets` via fal.ai) incurs API costs and requires explicit budget confirmation.
   - Dependency installs (`npm`, `cargo`, `pip`) execute third-party install/build scripts; review commands before approving (for npm, `npm install --ignore-scripts` avoids lifecycle scripts).
   - Never write secrets, cookies, or personal data into notes, findings, or handoffs.
   - Handle common error codes (`not_found`, `feature_missing`/`engine_missing`, `over_limit`, `stale_revision`, `consent_required`) using [references/recovery.md](./references/recovery.md).

## Examples

### Example 1: Offline preflight check on Windows
```powershell
py "$env:USERPROFILE\.gemini\config\plugins\craft-anything\skills\craft-anything\scripts\preflight.py" --json `
  --repo C:\path\to\craft-anything `
  --expect-commit 56aa31976b4ff0950e6b34ba020b0a568d2462fa
```

### Example 2: Clean-room website rebuild
```bash
craft-anything-cli rebuild https://example.com "Recreate this landing page in pure HTML and Tailwind CSS" \
  --rounds 2 \
  --project-folder "$HOME/Documents/Craft Anything/example-site"
```

### Example 3: Prompt-only game build in Rust
```bash
craft-anything-cli rebuild - "A classic arcade snake game in Rust with macroquad" \
  --build-with rust \
  --rounds 1 \
  --project-folder "$HOME/Documents/Craft Anything/snake-game"
```

### Example 4: Validate an existing project folder and check pending approvals
```powershell
py "$env:USERPROFILE\.gemini\config\plugins\craft-anything\skills\craft-anything\scripts\project_inspect.py" validate `
  "$env:USERPROFILE\Documents\Craft Anything\example-site" --json
```

## Best Practices

- **Distinguish Observation, Derivation, and Inference:** Direct bytes and captures are observed; call graphs and CFGs are derived; intent, names, and static-only runtime assumptions are inferred. Label every claim.
- **Always cite Evidence IDs (`ev_...`):** Every settled finding must link to stored evidence in `investigation.cany/`. A claim with no Evidence ID is a hypothesis.
- **Absence is not proof:** State exact search bounds and coverage reported by the tool, and log open gaps with `core_unknown_add`.
- **Clean room by default:** Keep external targets strictly in Clean room unless internal inspection is explicitly authorized.
- **Respect trademark and licensing limits:** ArtCraft brand marks in `docs/brand/` are proprietary trademarks; rebuild outputs must not duplicate protected brand names, logos, or commercial assets.

## References

- [Upstream Evidence & Architecture](./references/upstream.md) — version provenance, architecture, Antigravity adapter, toolsets, and platform downloads.
- [CLI & MCP Server Reference](./references/cli-mcp.md) — global options, subcommands, MCP flags, toolsets, and working memory tools.
- [Rebuild Workflow Reference](./references/rebuild-workflow.md) — Study → Build → Check → Ready lifecycle, `craft.json` schema, and `inbox/` approval protocol.
- [Connection & Recovery Reference](./references/recovery.md) — diagnostic matrix, `doctor`/`capabilities`, CLI fallback, and backup/rollback rules.
- [Evaluation Suite](./evals/evals.json) — 5 behavioral verification scenarios from `akillness/jeo-skills`.
