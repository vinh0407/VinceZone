# Frequently Asked Questions & Troubleshooting

### Does VinceZone Studio open any local ports?
No. Packaged desktop builds serve the UI and local APIs inside Electron over a custom in-process `vincezone://studio` protocol. No localhost TCP port is exposed and no background terminal window is spawned.

### Where are my API keys stored?
API keys entered in the app are encrypted locally using Windows DPAPI (`safeStorage`) or kept in memory for the current session. They are never written to your project folder or committed to Git.

### Windows SmartScreen showed a warning on first launch — why?
Community preview builds are currently unsigned. Click **More info → Run anyway** after verifying you downloaded `VinceZone-Studio-Portable-2.2.0.zip` directly from [github.com/vinh0407/VinceZone/releases](https://github.com/vinh0407/VinceZone/releases).

### How do I keep multiple AI agents from overwriting each other's files?
Enable **Auto-Worktree Isolation (`Auto-WT`)** in the Chat `•••` menu. Each parallel specialist automatically runs in an isolated `vz-agent/*` Git worktree branch (`vz-agent/fe`, `vz-agent/be`, etc.) and merges cleanly once verified.

### Why didn't a local router (FreeLLMAPI / OmniRoute / OpenClaw) appear?
Make sure the local router service is running first (`:3101` for FreeLLMAPI, `:20128` for OmniRoute, `:18789` for OpenClaw), then open **Settings → Providers** and click **Auto-Sync Local**.

### Can I switch models mid-conversation?
Yes. Click the model pill at the bottom-left of the chat composer to switch between cloud APIs, local routers, or installed BYOS CLIs (`Claude Code`, `Codex`, `Gemini`, `Cursor Agent`, `OpenCode`, `Aider`) without losing conversation context.
