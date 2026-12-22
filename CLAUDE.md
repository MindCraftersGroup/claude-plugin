# InsertChat Claude plugin

## Project card

- **Purpose:** the official InsertChat plugin for Claude (also a Cursor plugin and Gemini CLI extension): connects the client to InsertChat's hosted MCP server and adds four guided skills for running an InsertChat AI receptionist and chatbot.
- **Business:** distribution channel for InsertChat (product, pricing and KPIs: `~/Code/insertchat.com/code/insertchat.com/CLAUDE.md`); the plugin itself is free (MIT).
- **Accounts:** none of its own; MCP Registry name `com.insertchat/insertchat`; Claude plugin marketplace `insertchat-plugins`.
- **Stack:** JSON manifests and Markdown skills only, no executable code, no package manager.
- **Repo:** `MindCraftersGroup/claude-plugin`, production branch `main`; Mac `~/Code/insertchat.com/code/insertchat.com-claude-plugin`, devbox `/root/Code/insertchat.com/code/insertchat.com-claude-plugin`.
- **Commands:** none; install check in Claude Code: `/plugin marketplace add MindCraftersGroup/claude-plugin`, `/plugin install insertchat@insertchat-plugins`, then `/mcp`.
- **Deploy:** pushing `main` publishes it (clients install from GitHub); no CI. MCP Registry entry from `server.json`. The MCP server itself is `https://api.insertchat.com/v2/mcp`, deployed from the InsertChat repo (`apps/backend/app/modules/mcp`).
- **Data:** none.
- **Observability:** server-side only: GlitchTip `InsertChat` (backend).
- **Preview:** none.
- **Traps:** keep `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` and `gemini-extension.json` on one version (now 1.2.0; `server.json` is versioned separately, 2.1.0); OAuth scopes in `.mcp.json` must match the README and what the server grants; keep the listing in step with `apps/chatgpt` in the InsertChat repo.

## Layout

- `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.mcp.json`: Claude plugin and its remote MCP server (OAuth scopes).
- `.cursor-plugin/plugin.json`, `mcp.json`: Cursor plugin. `gemini-extension.json`: Gemini CLI extension.
- `server.json`: official MCP Registry entry.
- `skills/{get-started,ai-front-desk,ai-receptionist,ai-website-assistant}/SKILL.md`.
- `README.md` is the public listing text: keep its tool, scope and privacy claims accurate.

## Checking a change

- Reinstall it in Claude Code (Commands above) and run one skill against the live MCP server.
- Every tool a skill or the README names exists on the server, and the three manifests carry the same version.
