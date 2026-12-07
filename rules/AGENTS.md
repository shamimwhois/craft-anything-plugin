# Craft Anything — Operational Guardrails

Apply these rules whenever operating `storytold/craft-anything`, `craft-anything-cli`, its MCP tools, or `.cany` / `craft.json` rebuild workspaces. Load the `craft-anything` skill for full commands, scripts, and recovery procedures.

## 1. Clean Room by Default
- Default to **Clean Room mode** for third-party software: inspect only externally observable behavior (screenshots, layout metrics, visible copy, colors, fonts, open windows).
- Never attempt to work around a `details.reason: clean_room` refusal. Switch to **Deep mode** (`--deep` or `settings_set deep_mode true`) only when the user owns the target or explicitly authorizes internal inspection.
- During rebuilds, never read original internal source/bytecode or copy protected trademarks, logos, or proprietary assets (including ArtCraft marks in `docs/brand/`).

## 2. Evidence-First Investigation & Durable Memory
- Separate **Observation** (direct bytes/captures), **Derivation** (CFGs, call graphs, AST metrics), and **Inference** (names, intent, runtime assumptions) in every analysis. Never state runtime behavior from static evidence alone without labeling it as inferred.
- Anchor every settled finding to stored Evidence IDs (`ev_...`) via `core_finding_record`. Claims without an Evidence ID remain hypotheses.
- Persist multi-step work with `core_investigation_show`, `core_brief_write`, `core_plan_update`, `core_hypothesis_record` / `core_hypothesis_update`, `core_unknown_add`, and end every turn with `core_handoff_write`. Never store secrets, cookies, or PII in notes, findings, or handoffs.

## 3. Approval Gates & MCP Safety
- Keep `consent_required`, `core_action_approve`, dependency installation prompts (`npm`, `cargo`, `pip`), device changes, and paid generative-asset budgets (`--generate-assets` / fal.ai) strictly approval-gated.
- **Never run `craft-anything-cli setup --yes` over an existing MCP entry containing `--all-tools`**: default `setup` writes plain `mcp` and silently strips `--all-tools` back to the core subset. Always preview with `craft-anything-cli setup --dry-run` first.
- Run the offline read-only preflight helper (`scripts/preflight.py --json`) before assuming host or checkout readiness.

## 4. Routing Boundaries
- Use Craft Anything for **built/shipped software** (ELF/PE/Mach-O, Electron/`.asar`, APK/DEX, .NET, WASM, firmware, packet captures, crash dumps, or clean-room rebuilds).
- If local source code already exists and answers the question, use standard codebase search/read tools instead. Route authenticated browser workflows to the browser subagent, not Craft Anything.
