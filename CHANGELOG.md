# Changelog

All notable public releases of **VinceZone Studio** are documented here.

## v2.2.0 — Public Preview

### Added
- **13 Full-Workbench VS Code Themes & Monaspace Fonts:** Monochrome Zinc, Catppuccin Mocha/Latte, Tokyo Night, Dracula, Ayu Mirage, Dainty, GitHub Dark/Light, Atom One Dark, Houston, Night Owl, and Matcha—plus all 5 Monaspace font families (`Neon`, `Argon`, `Xenon`, `Radon`, `Krypton`).
- **Redesigned Settings (`Providers`, `Models`, `Extensions`, `Appearance`):** Connected & Popular provider lists with 1-click `+ Connect`, searchable per-model toggle switches, and unified `[ MCPs | Plugins | Skills ]` Extensions view.
- **Smart Auto-Skills on Attachments:** Attaching `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx` files or pasting a YouTube link automatically activates Microsoft `/markitdown`; attaching or pasting images (`Ctrl+V`) automatically activates PaddleOCR (`/paddleocr-text-recognition`).
- **Single-Page First-Time AI Agent Setup:** Flagship icons for Claude, Antigravity, ChatGPT, and OpenCode, local router auto-detection (FreeLLMAPI, OmniRoute, OpenClaw), and `Another Provider` (`Base URL`, `API Key`, `Models`).
- **36 Pre-Configured MCP Servers & 25 Built-in Plugins** with zero hardcoded credentials.
- **BYOS Local CLI Runner & Idempotent Auto-Worktree Isolation:** Run Claude Code, Codex CLI, Gemini CLI, Cursor Agent, OpenCode, or Aider mid-thread alongside deterministic `vz-agent/*` Git worktrees.

### Changed
- Made **Chat & Teamwork** the default startup view with instant bottom scroll and hover-to-remove teammates.
- Unified 100% English UI across all workspaces, modals, menus, and tooltips.
- Removed redundant top-bar buttons for a distraction-free workspace.

## v2.1.0
- Added Keep-Alive Web Project Preview with per-project localhost URL persistence.
- Added Project Team Combos (Web, Mobile, SaaS, AI/LLM, API/Backend, Desktop/DevOps) and custom squad presets.
- Added TypeScript AST Language Service (`F12`, `Shift+F12`, `F2`) and local semantic code search (`@semantic:`).

## v2.0.0
- Initial in-process Electron desktop runtime (`vincezone://studio`, zero open localhost ports).
- Multi-Agent `@PM` Orchestrator, Agent Bridge, Edit Memory (`REV-xxx`), Git GUI, and integrated Node.js/Python debugger.
