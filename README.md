# Unabyss Cursor Plugin

Official [Unabyss](https://unabyss.com) plugin for [Cursor](https://cursor.com).

Bundles:

- **Unabyss MCP** - hosted Streamable HTTP server at `https://mcp.unabyss.com/`
- **Integration rule** - when and how the agent should read/write personal context
- **Onboard skill** - Connect auth, drive MCP `unabyss_setup`, then verify with `whoami` / `query`

## Install

### Cursor Marketplace (recommended)

Once listed, install **Unabyss** from the [Cursor Marketplace](https://cursor.com/marketplace) or **Customize → Plugins**.

### Local development / pre-marketplace

1. Copy or symlink this repo to `~/.cursor/plugins/local/unabyss`
2. Reload Cursor (**Developer: Reload Window**)
3. Open **Cursor Settings → Tools & MCP**, find **unabyss**, and click **Connect**

Do not use a symlink if the plugin fails to load; copy the files instead (known Cursor quirk).

### MCP-only deeplink

You can still add the server without the plugin:

[Install Unabyss MCP](https://cursor.com/en/install-mcp?name=unabyss&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AudW5hYnlzcy5jb20vIn0%3D)

## What you get

After Connect (OAuth), the hosted MCP may run an optional **first-connect setup** (`unabyss_setup`) before most tools unlock. Until that is completed or skipped, `whoami` / `query` / `store` return setup guidance instead of data. The onboard skill walks that path.

Once the gate lifts, agents can use:

- Baseline identity (`whoami`)
- Fast factual lookups (`query`)
- Reasoning-heavy context questions (`agentic_query`)
- Connected sources and exports
- Skill playbooks from the Unabyss catalog

The MCP implementation stays on Unabyss infrastructure. This repo only ships Cursor packaging (manifest, MCP URL, rules, skills).

## Example prompts

> "Onboard Unabyss" / "Run Unabyss setup"

> "What does Unabyss know about my stack and formatting preferences?"

> "Store that we decided on Postgres + SvelteKit for this project."

> "List my Unabyss skills and load the one for weekly review."

## Docs and support

- Product: [unabyss.com](https://unabyss.com)
- MCP docs: [unabyss.com/mcp-docs](https://unabyss.com/mcp-docs)
- App setup: [app.unabyss.com/mcp](https://app.unabyss.com/mcp)
- Support: [support@unabyss.com](mailto:support@unabyss.com)
- Privacy: [unabyss.com/privacy](https://unabyss.com/privacy)
- Terms: [unabyss.com/terms](https://unabyss.com/terms)

## Submit / updates

Marketplace listing is curated by Cursor. Submit or request review at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish). Updates are reviewed before they ship.

## License

MIT
