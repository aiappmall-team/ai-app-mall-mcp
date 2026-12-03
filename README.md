# AI App Mall MCP server

A free, read-only MCP server for [AI App Mall](https://aiappmall.com), a directory of AI apps and AI-built sites.

- Endpoint: `https://aiappmall.com/mcp` (Streamable HTTP)
- Auth: none. Public listing facts only, no personal data.
- Registry name: `com.aiappmall/ai-app-mall` (official MCP Registry)

## Tools

| Tool | What it does |
| --- | --- |
| `search_apps` | Search by words, category, channel (iMessage, WhatsApp, SMS, Web, App) and price. |
| `get_app` | One listing by slug: summary, price, channels, link, ratings. |
| `list_categories` | Categories and channels with counts. |

Ratings are shown exactly as each source publishes them, with the source, count, date and link.

## Connect

Claude: Settings, Connectors, Add custom connector, URL `https://aiappmall.com/mcp`.

Cursor (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "ai-app-mall": { "url": "https://aiappmall.com/mcp" } } }
```

Other clients: `npx mcp-remote https://aiappmall.com/mcp`

Server card: https://aiappmall.com/.well-known/mcp/server-card.json
