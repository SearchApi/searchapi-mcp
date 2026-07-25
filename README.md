# SearchAPI MCP Server

Give AI assistants access to real-time search data through [SearchAPI](https://www.searchapi.io).

Use SearchAPI as an MCP tool so agents can search the live web (Google Flights, Hotels, Vacation Rentals, and more) instead of relying only on training data.

## Documentation

Full product docs: [SearchAPI MCP integrations](https://www.searchapi.io/integrations/mcp)

Get an MCP token: [https://www.searchapi.io/mcp_integrations](https://www.searchapi.io/mcp_integrations)

## Quick start

This repository publishes the MCP server descriptor (`server.json`). The hosted MCP endpoint is:

```text
https://www.searchapi.io/mcp?token=YOUR_MCP_TOKEN
```

Replace `YOUR_MCP_TOKEN` with the token from your SearchAPI MCP integrations page.

## Cursor setup

Add this to your Cursor MCP config (for example `~/.cursor/mcp.json` or project MCP settings):

```json
{
  "mcpServers": {
    "searchapi": {
      "url": "https://www.searchapi.io/mcp?token=YOUR_MCP_TOKEN"
    }
  }
}
```

Then restart Cursor (or reload MCP servers) and ask the agent something that needs live search, for example:

> Find current Google Flights options from JFK to LHR next month and summarize the cheapest choices.

## Claude Desktop setup

Add this under `mcpServers` in your Claude Desktop config file:

```json
{
  "mcpServers": {
    "searchapi": {
      "url": "https://www.searchapi.io/mcp?token=YOUR_MCP_TOKEN"
    }
  }
}
```

Config file locations:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\\Claude\\claude_desktop_config.json`

Restart Claude Desktop after saving.

## Generic MCP client (HTTP)

Any MCP client that supports Streamable HTTP can connect with:

| Field | Value |
| --- | --- |
| Transport | Streamable HTTP |
| URL | `https://www.searchapi.io/mcp?token={api_token}` |
| Token | From [MCP integrations](https://www.searchapi.io/mcp_integrations) |

See `server.json` in this repo for the machine-readable descriptor used by MCP registries.

## Example prompts

- Research current prices for vacation rentals in Lisbon for two adults next weekend.
- Compare hotel options near Times Square for Friday to Sunday.
- Find flight alternatives if the cheapest JFK to LHR option is sold out.

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| MCP server not listed | Config not loaded / client not restarted | Verify JSON syntax, then restart the client |
| Auth / unauthorized errors | Missing or invalid MCP token | Create or rotate the token at the MCP integrations page |
| Empty or failed tool calls | Token lacks access / request outside plan | Check SearchAPI dashboard usage and plan limits |

## Resources

- [SearchAPI](https://www.searchapi.io)
- [MCP documentation](https://www.searchapi.io/integrations/mcp)
- [MCP token setup](https://www.searchapi.io/mcp_integrations)
