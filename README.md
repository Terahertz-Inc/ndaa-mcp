# NDAA.AI MCP Server: FY2027 NDAA tracker for AI agents

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-listed-green)](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.ndaa%2Fmcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)


[Model Context Protocol](https://modelcontextprotocol.io) (MCP) server for [NDAA.AI](https://ndaa.ai), the public tracker for the FY2027 National Defense Authorization Act (H.R. 8800 / S. 4784). Get bill status, section text, House vs Senate differences and NDAA news in Claude, Cursor or any MCP client, with ndaa.ai links to cite.

**Website:** [ndaa.ai](https://ndaa.ai) · **MCP page:** [ndaa.ai/mcp](https://ndaa.ai/mcp)

| | |
|---|---|
| Endpoint | `https://mcp.ndaa.ai/mcp` |
| Transport | Streamable HTTP |
| Auth | None. Public, read-only |
| Registry name | `ai.ndaa/mcp`, version 1.1.0 ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.ndaa%2Fmcp); see [`server.json`](server.json)) |

## Tools

As of server version 1.1.0. Every answer carries an as-of date and an ndaa.ai link to cite.

| Tool | What it does |
|---|---|
| `get_status` | Current FY2027 NDAA bill status: headline, summary, next steps, stage tracker and as-of date |
| `search_sections` | Search NDAA sections by keyword or topic (pay raise, FOCI, OTA, shipbuilding, etc.) |
| `get_section` | One section: plain-language summary, statutory text, and House and Senate variants |
| `compare_house_senate` | Compare House (H.R. 8800) and Senate (S. 4784) text for a section or topic |
| `latest_news` | Latest NDAA news tracked on ndaa.ai, with outlet, date, summary and source |
| `list_updates` | Dated NDAA update posts, newest first |
| `get_update` | One dated update post with every story and its source |
| `list_guides` | NDAA.AI explainer guides (status, House vs Senate, FY2027 vs FY2026, military pay raise) |
| `get_subscribe_link` | Link to subscribe to the NDAA.AI Updates Library (version-diff PDFs of each FY2027 NDAA print) |
| `get_gov_access_link` | Link for government and military staff (.gov / .mil email) to request free Updates Library access |
| `get_advertise_link` | Link to start an advertising or sponsorship inquiry with NDAA.AI |

## Install

### Remote (Claude custom connector, Cursor, any Streamable HTTP client)

```json
{
  "mcpServers": {
    "ndaa": { "url": "https://mcp.ndaa.ai/mcp" }
  }
}
```

### Stdio (Claude Desktop and other stdio clients)

Use the generic `mcp-remote` bridge to the hosted endpoint:

```json
{
  "mcpServers": {
    "ndaa": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.ndaa.ai/mcp"] }
  }
}
```

### Muse

```json
{
  "mcpServers": {
    "ndaa": { "transport": "streamable_http", "url": "https://mcp.ndaa.ai/mcp" }
  }
}
```

## Example prompts

- "Where is the FY2027 NDAA right now?"
- "What military pay raise is in the House and Senate NDAA bills?"
- "Compare the House and Senate shipbuilding sections."
- "What's the latest NDAA news this week?"

## Links

- [ndaa.ai](https://ndaa.ai) · [MCP page](https://ndaa.ai/mcp)
- [Privacy](https://ndaa.ai/privacy) · [Issues](../../issues)
- Support: support@ndaa.ai

## License

[MIT](LICENSE) © Terahertz, Inc.
