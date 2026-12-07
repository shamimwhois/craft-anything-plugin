# Craft Anything Upstream Evidence & Architecture

This reference documents both the original `akillness/jeo-skills` pinned snapshot and the latest verified upstream `storytold/craft-anything` release.

## Provenance and Project Identity

- **Upstream Repository:** [`storytold/craft-anything`](https://github.com/storytold/craft-anything)
- **Skill Origin:** [`akillness/jeo-skills`](https://github.com/akillness/jeo-skills) (`.agent-skills/craft-anything`)
- **`akillness/jeo-skills` Pinned Commit:** [`56aa31976b4ff0950e6b34ba020b0a568d2462fa`](https://github.com/storytold/craft-anything/tree/56aa31976b4ff0950e6b34ba020b0a568d2462fa) (`v0.4.0`, inspected 2026-11-08)
- **Latest Verified Upstream Commit:** [`bb3209f684b1c46c7bb03a7786a9bef06c02738a`](https://github.com/storytold/craft-anything/tree/bb3209f684b1c46c7bb03a7786a9bef06c02738a) (`v0.7.0`, inspected 2026-12-07 — adds native Antigravity `agy` adapter and client setup support)
- **Rust Toolchain:** Rust `1.97` or newer, 2024 edition (`rust-version = "1.97"`, `edition = "2024"`, `#![forbid(unsafe_code)]`)
- **Official Site:** [getartcraft.com/apps/craft-anything](https://getartcraft.com/apps/craft-anything)
- **Community:** [discord.gg/artcraft](https://discord.gg/artcraft)

## License and Trademark Boundaries

- **Dual License:** Dual-licensed under MIT or Apache-2.0, at the user's option.
- **Notices:** Mandatory legal notices are recorded in `NOTICE`.
- **Trademarks:** The **ArtCraft** and **Craft Anything** names, wordmarks, and logos in `docs/brand/` are proprietary trademarks of the ArtCraft Team and are **not** covered by the open-source license. Forks and third-party plugins must not reuse those brand marks.
- **Bundled Assets:** Third-party fonts, icons, and test artifacts retain their respective open licenses in `ATTRIBUTION.md`.

## Workspace Architecture

Craft Anything is a pure-Rust Cargo workspace with 14 member crates and 3 applications:

```text
craft-anything/
├── apps/
│   ├── craft-anything        # Desktop GUI application (pure Rust, egui/eframe)
│   ├── craft-anything-cli    # CLI and stdio MCP server (subcommands, triage, rebuild)
│   └── craft-anything-web    # In-browser WebAssembly viewer (trunk-based build)
├── crates/
│   ├── engine                # Central reverse-engineering engine, sessions, projects
│   ├── evidence              # Evidence store, hypotheses, findings, unknown ledgers
│   ├── ai                    # AI hub, coding agent adapters (incl. Antigravity), rebuild & check engine
│   ├── mcp                   # Model Context Protocol stdio server implementation
│   ├── setup                 # Agent app setup (Antigravity, Claude Code, Copilot, Cursor, etc.), doctor
│   ├── formats               # Decoders for PE, ELF, Mach-O, WASM, DEX, firmware, pcap, HAR, SQLite
│   ├── disasm                # Disassembly engine (iced-x86, yaxpeax-arm)
│   ├── js                    # JavaScript AST & bundle inspection (oxc parser/semantic)
│   ├── analysis              # Control flow graphs, call graphs, type recovery
│   ├── platform              # OS-level process, filesystem, and window operations
│   ├── engines               # Decompiler plugins (built-in decompiler, Ghidra adapter)
│   ├── ui-egui               # Reusable UI widgets and views for egui
│   └── testkit               # Fixtures and test utilities
└── xtask/                    # Build automation and packaging tasks
```

## Clean Room vs. Deep Mode Rules

| Feature | Clean Room (Default) | Deep Mode (`--deep`) |
| :--- | :--- | :--- |
| Target inspection | Outside-in only: layout measurements, screenshots, visible copy, fonts, colors, open windows | Full internal examination: bytecodes, disassembler, decompiled pseudo-C, JS AST |
| Target binary/source | Refused with `details.reason: clean_room` | Unrestricted analysis with built-in decoders and Ghidra |
| Use case | Examining third-party software without reading internal source/IP | Authorized security research, interoperability, self-owned software audits |
| Activation | Default state (`--clean-room` forces for a run) | Passed via `--deep` on CLI or `settings_set deep_mode true` in app |

> Clean room governs what Craft Anything tools expose and refuse; it is **not** an OS-level sandbox. A coding agent still executes with its own permissions.

## Coding Agent Integrations

Craft Anything supports multiple coding agent backends for the Build step and 20+ client apps in `crates/setup/src/clients.rs`:
- **Antigravity (`antigravity` / `agy`):** Native adapter (`crates/ai/src/cli_agents/adapters/antigravity.rs`) using `--output-format stream-json -p` and `--conversation` resume; setup targets `~/.gemini/config/mcp_config.json` and `~/.gemini/config/skills`.
- **Claude Code (`claude_code`):** Supported first and tested live using your local `claude` CLI.
- **GitHub Copilot CLI (`copilot_cli`):** Supported via ACP; sign in with `copilot login`.
- **Grok Build (`grok_build`):** Supported via ACP (`grok agent stdio`); sign in with `grok login`.
- **Additional ACP & client integrations:** Codex, Cursor, Gemini CLI, Windsurf, VS Code, OpenCode, Qwen Code, Hermes, Kimi Code, Devin, Maki, Trae, Qoder, Pi, ZCode, Factory Droid, WorkBuddy, and DeepSeek harness (`dsh`).

## Official Platform Releases

Download from [storytold/craft-anything Releases](https://github.com/storytold/craft-anything/releases/latest) (verified against `SHA256SUMS.txt`):

| Platform | Format | Architecture | Notes |
| :--- | :--- | :--- | :--- |
| Windows | MSI installer & portable zip | x64, arm64 | Code-signed executables; portable zip keeps settings beside the app |
| macOS | Universal DMG / CLI zip | x86_64, arm64 (Apple Silicon) | Signed & Apple notarized; post-0.2.0 DMG bundles the CLI |
| Linux | AppImage, deb, rpm, tarball, Flatpak | x86_64, aarch64, riscv64 | AppImage embeds CLI (`<AppImage> --cli <cmd>`); Flatpak is sandboxed and cannot launch browsers |
| FreeBSD | Tarball | x86_64 | Native build |
| Web | Static HTML/WASM zip | wasm32-unknown-unknown | Client-side only; files never leave the browser |
