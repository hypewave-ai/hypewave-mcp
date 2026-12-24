# Hypewave MCP: installation guide for agents

Hypewave is a **hosted remote** MCP server. There is nothing to clone, build or run locally, and no API key to paste.

- Server URL: `https://hypewave.ai/api/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1. After adding the server, start the sign-in from the client and ask the user to approve Hypewave in the browser.

## Cline

1. Open Cline's MCP Servers settings and edit the MCP configuration (`cline_mcp_settings.json`).
2. Add Hypewave under `mcpServers`:

```json
{
  "mcpServers": {
    "hypewave": {
      "type": "streamableHttp",
      "url": "https://hypewave.ai/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Save. In the MCP Servers list, click **Authenticate** (or the sign-in prompt) next to `hypewave` and have the user approve Hypewave in the browser.
4. Verify: the server shows as connected and lists tools such as `list_models`, `generate_image` and `get_generation`. Optionally call `list_models` with `{"modality": "image"}`.

## Other clients

The same URL works in any MCP client that supports remote Streamable HTTP servers with OAuth. Per-client steps are in [README.md](README.md) and at [https://hypewave.ai/mcp](https://hypewave.ai/mcp).

## Notes

- Do not ask the user for a Hypewave API key for MCP. The MCP server uses OAuth sign-in; API keys are for the REST API.
- Generations spend the user's Hypewave credits. Do not run test generations unless the user asks.
