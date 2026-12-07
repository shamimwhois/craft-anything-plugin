# Craft Anything Troubleshooting & Recovery Reference

Use this guide to diagnose MCP connection issues, tool-error codes, missing engines, platform warnings, and setup rollbacks.

## Quick Diagnostic Matrix

| Symptom / Error | Probable Cause | Action |
| :--- | :--- | :--- |
| `craft-anything` tools missing in coding agent | Client registration missing, stale, or CLI not installed | Run `craft-anything-cli doctor`. If missing, run `craft-anything-cli setup --client <id> --dry-run` (e.g., `antigravity` or `claude_code`), inspect the plan, and apply only after user approval. |
| Config looks right, but agent cannot call tools | Client started before config edit | Restart or reconnect the coding agent so it reloads `mcp_config.json`. |
| Only ~12 core tools appear instead of 320 | MCP entry launched without `--all-tools` | Either call `list_toolsets` + `enable_toolset`, or add `"--all-tools"` to `args` in the active MCP config. |
| `setup --yes` stripped `--all-tools` | Plain `setup` writes `["mcp"]` without `--all-tools` | Restore `--all-tools` manually or roll back from `<config>.craft-anything.backup`. |
| `craft-anything-cli` not found in shell | Binary is not on system `PATH` | Run via full install path (e.g., `~/.local/bin/craft-anything-cli` or portable folder) or add it to `PATH`. Note: client configs store the absolute path so MCP may still work. |
| `details.reason: clean_room` | Tool attempted internal inspection in Clean room mode | Inform the user; only re-run with `--deep` or `settings_set deep_mode true` if internal inspection is authorized. |
| `not_found` | Target not opened or invalid path/name | Call `core_target_open` first or verify the path/target ID. |
| `feature_missing` / `engine_missing` | Toolset disabled or external engine missing | Follow the returned remediation; for Ghidra, install Ghidra and set `GHIDRA_INSTALL_DIR` (or configure Settings → Engines). |
| `over_limit` | Result exceeded inline size cap | Page with `offset`/`limit` or read by Evidence ID (`evidence://<id>` resource / `core_evidence_browse`). |
| `stale_revision` | Investigation state changed concurrently | Re-read with `core_investigation_show`, merge updates, and retry. |
| `consent_required` or stalled dependency install | Pending human approval in terminal or `inbox/` | Explain the requested action clearly and let the user approve/reject (`<id>.request.json` in `inbox/`). Never bypass. |
| macOS Gatekeeper blocks lone `craft-anything-cli` | Standalone binary lacks stapled ticket | Download via `curl` in Terminal, or run `xattr -d com.apple.quarantine ~/.local/bin/craft-anything-cli` / allow in System Settings → Privacy & Security. |

## Verification Commands

### 1. Doctor Diagnostics
```bash
craft-anything-cli doctor
craft-anything-cli doctor --client antigravity
craft-anything-cli doctor --client claude_code
```

Reports installed CLI version, detected client registrations, decompilation engines (built-in + Ghidra), AI backends, and MCP server health.

### 2. Capabilities Check
```bash
craft-anything-cli capabilities --json
```

### 3. Direct CLI Fallback (No MCP Connected)
Every MCP tool can be invoked directly as a CLI subcommand:
```bash
craft-anything-cli triage /path/to/program
craft-anything-cli core-target-open --json '{"path": "/path/to/program"}'
```

## Setup Backup & Rollback Protocol

Whenever `craft-anything-cli setup` edits a client configuration file:
1. **Single-file backup:** Copies the original file to `<config>.craft-anything.backup` first.
2. **Preserves older backups:** Never overwrites an existing `.craft-anything.backup`.
3. **Atomic write & read-back validation:** Writes via a private temporary file and restores the original if read-back parsing fails.
4. **Scoped uninstallation:** `craft-anything-cli uninstall` removes only entries and skills created by Craft Anything, preserving comments and all other MCP servers.
