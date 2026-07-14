# SearchAPI MCP Server

Give AI assistants access to real-time search data through [SearchAPI](https://www.searchapi.io).

Search Google Flights, Hotels, Vacation Rentals, and more.

## Quick start

1. Create your MCP integration at [searchapi.io/mcp_integrations](https://www.searchapi.io/mcp_integrations) and copy your MCP URL.
2. Add the server to your client (examples below).
3. Ask your assistant to search — each tool invocation counts as one API request.

## Client setup

### Claude Code

```bash
claude mcp add searchapi "<YOUR_MCP_URL>" --transport http
```

### Claude Desktop

Add to `claude_desktop_config.json` (requires Node.js for `npx`), then restart Claude Desktop:

```json
{
  "mcpServers": {
    "searchapi": {
      "command": "npx",
      "args": ["mcp-remote", "<YOUR_MCP_URL>"]
    }
  }
}
```

### Cursor and other MCP clients

Any client that supports remote (streamable-HTTP) MCP servers can connect with the same URL:

```json
{
  "mcpServers": {
    "searchapi": {
      "url": "<YOUR_MCP_URL>"
    }
  }
}
```

Cursor users can also use the one-click install from the [MCP documentation](https://www.searchapi.io/integrations/mcp).

## What you can search

The server exposes tools across 100+ engines, including:

- **Web search** — Google, Bing, DuckDuckGo, Yahoo
- **E-commerce** — Amazon, eBay, Walmart
- **Travel & places** — Google Flights, Hotels, Airbnb, Google Maps
- **Content** — YouTube, Google News, Google Scholar, Google Patents
- **Social & ads** — Reddit, TikTok, Meta and LinkedIn ad libraries

## Notes

- Maximum 10 MCP integrations per account; standard API rate limits apply.
- Your MCP URL contains your token — treat it as a secret.

## Documentation

For full setup instructions and the complete tool list, see the [MCP documentation](https://www.searchapi.io/integrations/mcp).
