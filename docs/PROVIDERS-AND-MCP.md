# AI Providers, Local Routers, BYOS CLIs & MCP Servers

VinceZone Studio is vendor-neutral and charges **0% token markup**. Connect your own API keys, local model routers, or existing CLI subscriptions.

## 1. Supported AI Providers

![Settings Providers](screenshots/03-settings-providers.png)

### Cloud Providers (1-Click Connect)
- **Anthropic (Claude):** `claude-sonnet-4-5`, `claude-opus-4-1`, `claude-haiku-3-5`
- **Google Gemini (Antigravity):** `gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-2.0-flash`
- **OpenAI (ChatGPT):** `gpt-4.1`, `gpt-4.1-mini`, `o3-mini`
- **Vercel AI Gateway** & **OpenRouter**
- **Another Provider:** Any OpenAI-compatible endpoint (`Base URL`, `API Key`, `Models`)

### Auto-Discovered Local Routers
- **FreeLLMAPI Router (`:3101`):** Automatically imports all live models (`auto`, `auto:smart`, `auto:fast`, `fusion`, and 300+ rotated free endpoints).
- **OmniRoute AI Gateway (`:20128`):** Automatically imports smart routing combos (`super-coder`, `lead-architect`, `frontend-ui-ux`, `auto/best-coding`, `auto/best-reasoning`).
- **OpenClaw Gateway (`:18789`):** Detects local OpenClaw agents and model configs (`~/.openclaw/openclaw.json`).
- **Ollama Local (`:11434`):** 100% offline local weights.

### BYOS Local CLIs
Use your existing CLI subscriptions directly inside any chat thread without leaving the app:
`Claude Code` · `Codex CLI` · `Gemini CLI` · `Cursor Agent` · `OpenCode` · `Aider`

## 2. Pre-Configured MCP Servers (36) & Plugins (25)

![Settings Extensions](screenshots/06-settings-extensions.png)

Open **Settings → Extensions** to toggle any MCP server, plugin, or agent skill:
- **Core Engineering:** Filesystem, Git, GitHub, Playwright Browser, Chrome DevTools, Context7 Live Docs, Sequential Thinking, Knowledge Graph Memory, Web Fetch, Microsoft MarkItDown.
- **Google & Cloud:** Google Workspace (Docs, Sheets, Slides, Drive, Calendar, Gmail), Firebase, Gemini API, Cloudflare, Vercel, Netlify, Railway, Supabase, Spacefast, Wix.
- **Design & Product:** Figma Dev Mode, Canva, Mobbin, Google Stitch, Linear, Notion, Trello, Postman, Stripe, Clerk, n8n.
- **Local Gateways:** FreeLLMAPI MCP, OmniRoute MCP, OpenClaw MCP, Craft Anything.

> Local CLI tools you have already authenticated (`gh`, `firebase`, `gcloud`, `vercel`) are picked up automatically at runtime—no credentials are ever stored in Git.
