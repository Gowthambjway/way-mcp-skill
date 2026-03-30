# Way.com MCP Skill for Claude

An [Agent Skill](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/skills) that teaches Claude how to search, compare, and book automotive services through [Way.com](https://www.way.com)'s MCP server.

## Services Covered

| Service | Search | Details | Book |
|---------|--------|---------|------|
| 🅿️ Parking (Airport, Daily, Event) | ✅ | ✅ | ✅ |
| 🚗 Car Wash | ✅ | ✅ | ✅ |
| ⚡ EV Charging | ✅ | ✅ | — |
| ⛽ Gas Stations | ✅ | ✅ | — |
| 🔧 Repair & Maintenance | ✅ | ✅ | — |

## MCP Server

| Property | Value |
|----------|-------|
| **URL** | `https://mcp.way.com/mcp` |
| **Auth** | OAuth 2.0 with Dynamic Client Registration |
| **Transport** | Streamable HTTP |
| **Tools** | 13 |

## How It Works

The skill guides Claude through a natural three-step flow:

1. **Search** — User describes what they need in natural language → Claude calls the right search tool
2. **Details** — User picks a result → Claude fetches full details (amenities, pricing, hours)
3. **Book** — User confirms → Claude adds to cart and returns a secure checkout link

No Way.com account required. No app downloads. Users complete payment via a guest checkout link.

## Usage

This skill is designed to be used with Claude's MCP integration. When connected to the Way.com MCP server, Claude will automatically follow the instructions in `SKILL.md` to handle automotive service queries.

## Links

- [Way.com](https://www.way.com)
- [MCP Server Documentation](https://mcp.way.com/docs)
- [Privacy Policy](https://www.way.com/privacy-policy)

## License

MIT
