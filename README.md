<div align="center">
  <img src="public/logo.png" alt="VinceZone Studio Logo" width="84" height="84" />
  <h1>VinceZone Studio</h1>
  <p>
    A local-first desktop IDE for running multiple AI coding agents on the same repository without terminal clutter, file collisions, or vendor lock-in.
  </p>

  <p>
    <a href="https://github.com/vinh0407/VinceZone/releases/download/v2.2.0/VinceZone-Studio-Portable-2.2.0.zip">
      <img src="https://img.shields.io/badge/Download%20v2.2.0-Windows%20Portable%20(.zip)-27272a?style=for-the-badge&logo=windows&logoColor=white&labelColor=18181b" alt="Download Windows Portable ZIP" />
    </a>
    <a href="docs/GUIDE.md">
      <img src="https://img.shields.io/badge/User%20Guide-Read%20Docs-3f3f46?style=for-the-badge" alt="Read User Guide" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/version-2.2.0-3f3f46?style=flat-square" alt="Version 2.2.0" />
    <img src="https://img.shields.io/badge/platform-Windows%20x64-52525b?style=flat-square" alt="Windows x64" />
    <img src="https://img.shields.io/badge/runtime-Zero%20Open%20Ports-15803d?style=flat-square" alt="Zero Open Ports" />
    <img src="https://img.shields.io/badge/license-MIT-52525b?style=flat-square" alt="MIT License" />
  </p>
</div>

---

## Preview

<p align="center">
  <img src="docs/screenshots/02-chat-teamwork.png" alt="VinceZone Studio Multi-Agent Chat and Teamwork Workspace" width="100%" />
</p>

<details>
  <summary><strong>View more screenshots (First-Time Setup, Providers, Models, 13 Themes, Extensions)</strong></summary>
  <br />
  <p><strong>First-Time AI Agent Setup</strong> — Pick Claude, Antigravity, ChatGPT, OpenCode, local routers, or any custom provider:</p>
  <img src="docs/screenshots/01-first-launch-setup.png" alt="First-Time AI Agent Setup" width="100%" />
  <br /><br />
  <p><strong>Connected &amp; Popular Providers</strong> — 1-click connect and live local router sync:</p>
  <img src="docs/screenshots/03-settings-providers.png" alt="Settings Providers" width="100%" />
  <br /><br />
  <p><strong>Models Picker Control</strong> — Toggle any model per provider and assign defaults per role:</p>
  <img src="docs/screenshots/04-settings-models.png" alt="Settings Models" width="100%" />
  <br /><br />
  <p><strong>13 Full-Workbench VS Code Themes &amp; Monaspace Fonts</strong> — Tokyo Night, Catppuccin, Dracula, Night Owl, Houston, Matcha, and more:</p>
  <img src="docs/screenshots/05-settings-themes.png" alt="Settings Themes and Appearance" width="100%" />
  <br /><br />
  <p><strong>Extensions (MCPs · Plugins · Skills)</strong> — 36 MCP servers and 25 built-in plugins in one place:</p>
  <img src="docs/screenshots/06-settings-extensions.png" alt="Settings Extensions" width="100%" />
</details>

---

## Why VinceZone Studio

Running three or four AI agents on a real codebase usually turns into a mess of split terminals, overwritten files, and copy-pasted context. VinceZone Studio puts everything in one local desktop app: a chat-first workspace where a `@PM` coordinator splits tasks across specialist agents, isolates their edits in Git worktrees, and lets you swap models or local CLIs mid-thread without paying a middleman markup.

It runs completely locally. The desktop app serves its backend inside Electron over an in-process `vincezone://studio` protocol, so there are zero open localhost ports and no stray terminal windows left running.

---

## Quick Start (Windows x64)

1. **Download** [VinceZone-Studio-Portable-2.2.0.zip](https://github.com/vinh0407/VinceZone/releases/download/v2.2.0/VinceZone-Studio-Portable-2.2.0.zip) from the [v2.2.0 Release](https://github.com/vinh0407/VinceZone/releases/tag/v2.2.0).
2. **Extract** the ZIP to any folder (e.g., `C:\Apps\VinceZone Studio`).
3. **Run** `VinceZone Studio.exe` — pick your AI Agent on first launch (**Claude**, **Antigravity**, **ChatGPT**, **OpenCode**, local router, or **Another Provider**) and open any project folder.

For a full walkthrough covering multi-agent workflows, BYOS CLI setup, MCP servers, auto-skills, and keyboard shortcuts, read the **[Complete User Guide](docs/GUIDE.md)**.

---

## What's Inside

- **Multi-Agent Chat & Teamwork:** Opens straight into AI Chat with a collapsible Teamwork drawer. `@PM` splits prompts into non-overlapping tasks across role-based squads (Web, Mobile, SaaS, AI/LLM, API, Desktop/DevOps), with idempotent `vz-agent/*` Git Worktrees, Cross-Review, and Turn Undo (`REV-xxx`).
- **0% Markup Models, Routers & BYOS CLIs:** Auto-discovers live models from **FreeLLMAPI** (`:3101`), **OmniRoute** (`:20128`), and **OpenClaw Gateway** (`:18789`), or runs your existing **Claude Code**, **Codex CLI**, **Gemini CLI**, **Cursor Agent**, **OpenCode**, and **Aider** subscriptions mid-thread.
- **Smart Attachments & Auto-Skills:** Attach `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`—or paste a **YouTube URL**—to auto-activate Microsoft `/markitdown`. Attach or paste (`Ctrl+V`) **images** to auto-activate **PaddleOCR** (`/paddleocr-text-recognition`).
- **36 MCP Servers & 25 Built-in Plugins:** Pre-wired for Google Workspace, Firebase, Gemini API, Chrome DevTools, Playwright, Context7, Figma, Canva, Mobbin, Stitch, Postman, Vercel, Cloudflare, Netlify, Railway, Supabase, Stripe, Clerk, Linear, Notion, Trello, n8n, MarkItDown, Caveman Token Optimization, and more—with zero hardcoded secrets.
- **13 Full-Workbench Themes & Monaspace Fonts:** Switch the entire IDE between **Monochrome Zinc**, **Catppuccin Mocha / Latte**, **Tokyo Night**, **Dracula**, **Ayu Mirage**, **Dainty**, **GitHub Dark / Light**, **Atom One Dark**, **Houston**, **Night Owl**, and **Matcha**, paired with **Monaspace** (`Neon`, `Argon`, `Xenon`, `Radon`, `Krypton`).
- **Built-in IDE Engine:** Monaco Editor with TypeScript AST (`F12`, `Shift+F12`, `F2`), local semantic search (`@semantic:`), Git GUI with 3-way merge conflict resolver, Node.js/Python debugger, and Keep-Alive Web Preview.

---

## Documentation & Guides

- **[Complete User Guide](docs/GUIDE.md)** — Installation, First-Time Setup, `@PM` Teamwork, and Auto-Worktrees
- **[Providers, Routers, BYOS CLIs & MCP Servers](docs/PROVIDERS-AND-MCP.md)** — FreeLLMAPI, OmniRoute, OpenClaw, Claude/Codex/Gemini CLIs, and all 36 MCPs
- **[Themes & Monaspace Typography](docs/THEMES.md)** — All 13 full-workbench VS Code themes & Monaspace font options
- **[Keyboard Shortcuts, Mentions & Auto-Skills](docs/SHORTCUTS.md)** — Shortcuts, `@` context tokens, `/markitdown`, and PaddleOCR
- **[FAQ & Troubleshooting](docs/FAQ.md)** — Common questions, SmartScreen, local ports, and DPAPI encryption
- **[Changelog](CHANGELOG.md)** · **[Roadmap](ROADMAP.md)** · **[Security Policy](SECURITY.md)** · **[Contributing](CONTRIBUTING.md)**

---

## Feedback & License

Found a bug or want to request a feature? Open an issue in the [Issues tab](https://github.com/vinh0407/VinceZone/issues).

Released under the [MIT License](LICENSE).
