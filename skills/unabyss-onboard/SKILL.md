---
name: unabyss-onboard
description: Connect and verify Unabyss MCP, then run a first whoami or query so personal context works in Cursor.
---

# Onboard Unabyss

Use this when the user asks to set up Unabyss, connect their context, or when Unabyss MCP tools are missing after the plugin is installed.

## 1. Confirm the MCP server

Unabyss is a hosted Streamable HTTP MCP at `https://mcp.unabyss.com/`.

If Unabyss tools are not available:

1. Try authenticating with `mcp_auth` on the Unabyss MCP server.
2. If that is unavailable, tell the user to open **Cursor Settings → Tools & MCP**, find **unabyss**, and click **Connect** (or use Command Palette → MCP).
3. Do not invent tokens or ask the user to paste secrets into chat unless they explicitly want a static `unby_mcp_` token from [app.unabyss.com/mcp](https://app.unabyss.com/mcp).

## 2. First successful call

Once tools are available:

1. Call `unabyss.whoami` (or the equivalent tool name Cursor exposes).
2. Summarize the identity briefly for the user.
3. Optionally run one small `unabyss.query` that matches something they care about (stack, preferences, current project).

## 3. Next steps

- Point them at [unabyss.com/mcp-docs](https://unabyss.com/mcp-docs) for the tool reference.
- If they need GitHub, Linear, Notion, or other sources connected, use `unabyss.list_integrations` and `unabyss.propose_connection` rather than asking them to paste data.
- For playbooks, use `unabyss.list_skills` / `unabyss.get_skill` instead of inventing a long procedure.

If auth fails, continue the coding task normally and note that personal context is unavailable until they Connect.
