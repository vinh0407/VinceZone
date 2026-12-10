# Keyboard Shortcuts, Mentions & Auto-Skills

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + P` | Quick Open files in current project |
| `Ctrl + Shift + P` | Open Command Palette |
| `Ctrl + Shift + A` | Toggle Multi-Agent Chat & Teamwork view |
| `Ctrl + S` | Save active file (with optional Format on Save) |
| `Shift + Alt + F` | Format active document |
| `F12` | Go to Definition (TypeScript AST / symbol index) |
| `Shift + F12` | Find All References |
| `F2` | Scope-Safe Cross-File Rename |
| `Ctrl + Shift + O` | Go to Symbol in File (Outline) |
| `Ctrl + V` | Paste screenshot into chat (auto-activates PaddleOCR) |
| `Esc` | Close active modal or popover |

## Context Mentions in Chat

| Mention | What It Attaches |
|---|---|
| `@file` | Specific workspace file content |
| `@errors` | Current IDE diagnostics & TypeScript errors |
| `@git` | Latest `git status` and recent commits |
| `@terminal` | Recent integrated terminal output |
| `@semantic:<query>` | Local TF-IDF semantic code search results |
| `@url:<https://...>` | Live documentation content fetched from URL |
| `@PM`, `@FE`, `@BE`, `@QA` | Route a message directly to a specialist teammate |

## Automatic Skill Activation

| Input Type | Auto-Activated Skill |
|---|---|
| `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`, `.html` | `/markitdown` (Microsoft MarkItDown) |
| YouTube URL (`youtube.com/watch`, `youtu.be/`, `youtube.com/shorts/`) | `/markitdown` |
| Image file / Drag-and-drop / `Ctrl+V` screenshot | `/paddleocr-text-recognition` (PaddleOCR) |
| Multi-skill paste (up to 16 per prompt) | `/skill1 ,/skill2 ,/skill3` |
