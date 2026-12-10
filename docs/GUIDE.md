# VinceZone Studio — Complete User Guide

This guide walks through installing VinceZone Studio, connecting your AI providers or local CLI subscriptions, running multi-agent teamwork safely with Git Worktrees, and getting the most out of auto-skills, MCP servers, and themes.

---

## 1. Installation (Windows x64)

1. Download **`VinceZone-Studio-Portable-2.2.0.zip`** from the [v2.2.0 Release](https://github.com/vinh0407/VinceZone/releases/tag/v2.2.0).
2. Extract the archive to a permanent folder (for example, `C:\Apps\VinceZone Studio`).
3. Double-click **`VinceZone Studio.exe`**.

> **Zero Localhost Ports:** The packaged app runs its backend in-process over `vincezone://studio`. It does not open any public TCP port or leave stray terminal windows running.

---

## 2. First-Time AI Agent Setup

On first launch, VinceZone Studio opens a single-page setup screen:

![First-Time AI Agent Setup](screenshots/01-first-launch-setup.png)

Choose any of the 3 ways to connect:

- **4 Flagship AI Agents:** Pick **Claude**, **Antigravity (Gemini)**, **ChatGPT**, or **OpenCode**, paste your API key (optional for local CLI), adjust the model list if needed, and click **Save & Get Started**.
- **Local Routers (Auto-Detected):** If you run **FreeLLMAPI** (`:3101`), **OmniRoute** (`:20128`), or **OpenClaw Gateway** (`:18789`), VinceZone detects them automatically and pulls their live model catalogs.
- **Another Provider:** Select **Another Provider** at the bottom of the list to enter any OpenAI-compatible `Base URL`, `API Key`, and `Models`.

> API keys are encrypted locally via Windows DPAPI (`safeStorage`) or kept in memory—they are never written into your Git repository.

---

## 3. Multi-Agent Chat & Teamwork Swarm

VinceZone Studio opens directly into **Chat & Teamwork** mode:

![Chat & Teamwork Workspace](screenshots/02-chat-teamwork.png)

### How `@PM` Teamwork Works
- **Captain `@PM` Orchestration:** Send a task to `@PM Orchestrator`. `@PM` analyzes your repository, breaks work into non-overlapping sub-tasks, and dispatches them to specialists (`@ARCH`, `@FE`, `@BE`, `@DB`, `@QA`, `@SEC`, etc.).
- **Teamwork Drawer (`Teamwork (N)`):** Click any teammate to chat directly, hover a teammate and click `×` to remove them, or click **`+ Add`** to deploy a new **Project Team Combo** or single specialist.
- **Auto-Worktree Isolation (`Auto-WT`):** When enabled in the `•••` menu, parallel specialists edit on isolated `vz-agent/*` Git branches (`vz-agent/fe`, `vz-agent/be`) so they never overwrite each other's files.
- **Cross-Review & Turn Undo:** Click **Cross-Review** on any response to have a different model audit the output independently, or click **Undo** on a prompt turn to restore edited files via `REV-xxx` snapshots.

---

## 4. Managing Providers, Models & BYOS Local CLIs

Open **Settings** (gear icon at bottom-left) → **Providers** or **Models**:

![Settings - Providers](screenshots/03-settings-providers.png)

- **Connected providers:** Click any connected gateway to edit its endpoint or switch active provider.
- **Popular providers:** Click **`+ Connect`** to add OpenCode Console, Anthropic, OpenAI, Google Gemini, Vercel AI Gateway, OpenRouter, or Ollama Local in one click.
- **Auto-Sync Local:** Pulls all live models from FreeLLMAPI (`:3101`), OmniRoute (`:20128`), and OpenClaw (`:18789`).
- **Models Visibility & Role Routing:** In **Settings → Models**, search and toggle which models appear in the model picker, and assign default models per specialist role (`@PM`, `@FE`, `@BE`, `@QA`, etc.).

![Settings - Models](screenshots/04-settings-models.png)

- **BYOS (Bring Your Own Subscription):** Inside the chat model switcher, pick any locally installed CLI (**Claude Code**, **Codex CLI**, **Gemini CLI**, **Cursor Agent**, **OpenCode**, **Aider**) to run tasks on your existing subscription with 0% token markup.

---

## 5. Smart Attachments & Automatic Skills

- **Documents & YouTube → Microsoft `/markitdown`:**
  - Attach `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`, or `.html` files using the attachment button in chat—VinceZone automatically converts them to Markdown and activates `/markitdown`.
  - Paste any **YouTube URL** (`youtube.com/watch`, `youtu.be/`, `youtube.com/shorts/`) into chat to automatically activate `/markitdown`.
- **Images → PaddleOCR (`/paddleocr-text-recognition`):**
  - Attach, drag-and-drop, or press `Ctrl+V` to paste any screenshot or image—VinceZone automatically activates `/paddleocr-text-recognition`.
- **Multi-Skill Direct Syntax:**
  - Type or paste comma-separated skills directly in chat: `/ponytail ,/unslop ,/playwright-cli` (up to 16 skills loaded in parallel per prompt).

---

## 6. Extensions: MCP Servers, Plugins & Skills

Open **Settings → Extensions** and switch between **`MCPs`**, **`Plugins`**, and **`Skills`**:

![Settings - Extensions](screenshots/06-settings-extensions.png)

- **36 Pre-Configured MCP Servers** and **25 Built-in Plugins** are ready out of the box (Playwright, Chrome DevTools, Context7, GitHub, Firebase, Cloudflare, Vercel, Supabase, Figma, Canva, Mobbin, Stitch, Postman, Stripe, Linear, Notion, Trello, n8n, Google Workspace, Microsoft MarkItDown, FreeLLMAPI, OmniRoute, OpenClaw, and more).
- Tools you are already signed into locally (`gh`, `firebase`, `gcloud`, `vercel`, local routers) authenticate automatically at runtime.

---

## 7. Themes & Monaspace Typography

Open **Settings → Appearance** to switch between **13 full-workbench themes** (transforms the titlebar, sidebars, chat, editor, cards, and borders together):

![Settings - Themes & Appearance](screenshots/05-settings-themes.png)

- **Dark Themes:** Monochrome Zinc (Default), Catppuccin Mocha, Tokyo Night, Dracula, Ayu Mirage, Dainty, GitHub Dark, Atom One Dark, Houston, Night Owl, Matcha.
- **Light Themes:** Catppuccin Latte, GitHub Light.
- **Monaspace Fonts:** Choose from `Monaspace Neon`, `Argon`, `Xenon`, `Radon`, `Krypton`, plus `Cascadia Code`, `JetBrains Mono`, `Fira Code`, and `Consolas`.

---

## 8. Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + P` | Quick Open files |
| `Ctrl + Shift + P` | Command Palette |
| `Ctrl + Shift + A` | Toggle Multi-Agent Chat & Teamwork |
| `F12` / `Shift + F12` | Go to Definition / Find References |
| `F2` | Scope-Safe Cross-File Rename |
| `Ctrl + S` | Save (with optional Format on Save) |
| `Ctrl + V` | Paste screenshot into chat (auto-activates PaddleOCR) |
| `Esc` | Dismiss active modal |
