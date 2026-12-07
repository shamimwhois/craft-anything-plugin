# Craft Anything Rebuild Workflow Reference

The `rebuild` subcommand orchestrates the end-to-end transformation of an existing website, desktop app, or game (or a prompt-only spec) into an independent, clean-room implementation built by an AI coding agent.

## The 4-Phase Lifecycle

```text
Target (Website / App / Game / Prompt)
  │
  ▼
[ 1. STUDY ] ─── Inspect original: layout at 3 widths (1280px, 768px, 375px),
  │              visible text, menus, colors, spacing, and interaction states.
  ▼
[ 2. BUILD ] ─── Coding agent (Antigravity / Claude Code / Copilot / Grok) scaffolds
  │              a new project in the requested language, framework, or game engine.
  ▼
[ 3. CHECK ] ─── Automated visual & functional checks compare the build against
  │              the original and produce similarity scores and missing-item lists.
  ▼
[ 4. READY ] ─── Launch, play, or preview the result; iterate via follow-up prompts
                 until the target matches the requested specification.
```

## Command Line Syntax

```bash
craft-anything-cli rebuild <TARGET> "<REQUEST>" [OPTIONS]
```

### Positional Arguments
- `<TARGET>`:
  - Web URL: `https://example.com`
  - Local application/binary path: `/Applications/Calculator.app` or `C:\Games\Game.exe`
  - Prompt-only (no original software): `-`
- `<REQUEST>`: Clear description of what to build (e.g., `"Recreate this landing page with Next.js and Tailwind CSS"`, `"Recreate this snake game in Rust with macroquad"`).

### Rebuild Options and Flags

| Option | Flag | Description |
| :--- | :--- | :--- |
| Projects Directory | `--projects-dir <dir>` | Parent directory for new project folders (defaults to `projects_dir` setting) |
| Specific Project Folder | `--project-folder <dir>` | Target folder for the new project (conflicts with `--continue-in`) |
| Existing Files Handling | `--existing [edit\|start-from]` | For non-empty `--project-folder`: `edit` (modify in place) or `start-from` (build inside `app/` beside existing files) |
| Continue Session | `--continue-in <dir>` | Iterate inside an existing project folder; `<REQUEST>` becomes a follow-up prompt |
| Resume Session | `--resume` | Resume an interrupted or paused run (requires `--continue-in`) |
| Coding Agent Backend | `--backend <agent>` | Coding agent backend (e.g., `"Antigravity"`, `"Claude Code"`, `"GitHub Copilot"`, `"Grok"`) |
| Refinement Iterations | `--rounds <N>` | Number of refinement passes after initial build (default: `2`) |
| Unattended Mode | `--unattended` | Auto-answers questions with the first option and **refuses** external approval requests |
| Target Engine / Stack | `--build-with <engine>` | Target stack/engine: `rust`, `godot`, `unity`, `unreal`, or full stack identifier |
| Generative AI Assets | `--generate-assets` | Opt-in image/3D asset generation via fal.ai within the configured USD asset budget |

## Project Directory Layout

```text
MyProject/
├── craft.json                  # Master manifest (v3): name, target, request, status, stack, checks
├── capture/                    # Harvested external target artifacts (screenshots, layout, metadata)
│   ├── desktop_1280.png
│   ├── tablet_768.png
│   ├── mobile_375.png
│   └── site_metadata.json
├── app/                        # Clean-room source code produced by the coding agent
│   ├── Cargo.toml / package.json
│   └── src/
├── checks/                     # Per-round parity checks comparing app/ against capture/
│   └── round-1/
│       ├── build.log
│       └── visual_diff_desktop.png
├── investigation.cany/         # Durable evidence store, working memory, and journal
│   ├── project.toml
│   └── evidence/
└── inbox/                      # Human-in-the-loop questions and command approval cards
    ├── <id>.request.json       # Pending card waiting for human response
    └── <id>.answer.json        # Human answer written by app/CLI and consumed by asker
```

## `craft.json` Manifest Format (v3)

```json
{
  "version": 3,
  "name": "example-landing-page",
  "request": "Recreate this landing page in pure HTML and Tailwind CSS",
  "target": {
    "kind": "website",
    "url": "https://example.com"
  },
  "stack": "html-tailwind",
  "status": "ready",
  "note": "",
  "created_ms": 1794098000000,
  "updated_ms": 1794098080000,
  "builder": "Antigravity",
  "asset_budget_usd": 5.0,
  "generate_assets": false,
  "checks": [
    {
      "round": 1,
      "check": "web-visual",
      "passed": true,
      "similarity": 94.0,
      "note": "Visual check: 94% desktop alignment, 91% mobile alignment",
      "artifacts": [],
      "at_ms": 1794098080000
    }
  ]
}
```

> **Note on Clean room:** Clean room vs. Deep mode is a runtime engine/CLI setting (`--clean-room` / `--deep` or `settings_set deep_mode true`), not a serialized field in `craft.json`.

## Human-in-the-Loop & Approval Cards

During rebuilds, external actions or questions pause cleanly via `inbox/`:
- **Inbox protocol:** Requests are written atomically as `<id>.request.json` with `kind: "question"` (`core_person_ask`) or `kind: "approval"` (`core_action_approve`). A card is pending whenever `<id>.request.json` exists without a matching `<id>.answer.json`.
- **Answering cards:** The desktop app or `project_inbox_answer` writes `<id>.answer.json` with `allow` (`true`/`false`), `always` (`true` to remember for this action kind), `choice`, and/or `text`. Once consumed, both files are cleaned up.
- **Dependency-install approvals:** Package managers (`npm`, `cargo`, `pip`) run third-party scripts during installation. Craft Anything prompts before running a command kind for the first time in a project; `--unattended` fails closed so untrusted commands never execute silently.
