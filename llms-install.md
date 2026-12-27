# Hypewave MCP: installation guide for agents

Hypewave is a **hosted remote** MCP server. There is nothing to clone, build or run locally, and no API key to paste.

- Server URL: `https://hypewave.ai/api/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1. After adding the server, start the sign-in from the client and ask the user to approve Hypewave in the browser.

## Cline

**Important:** Do **NOT** edit this repository's `.mcp.json` file. That file is for Devin. Do **NOT** create `cline_mcp_settings.json` inside the repository folder or your current workspace. Cline reads its user-level settings file in your home directory.

### Cline CLI

Run:

```bash
cline mcp install hypewave https://hypewave.ai/api/mcp --transport streamableHttp
```

For a non-interactive install (for example, when an agent runs the command), append `--yes`:

```bash
cline mcp install hypewave https://hypewave.ai/api/mcp --transport streamableHttp --yes
```

### Settings file locations

Current versions of both the Cline VS Code extension and Cline CLI use the same user-level file:

| Client | `cline_mcp_settings.json` location |
| --- | --- |
| Cline in VS Code — macOS | `~/.cline/data/settings/cline_mcp_settings.json` (`/Users/<you>/.cline/data/settings/cline_mcp_settings.json`) |
| Cline in VS Code — Linux | `~/.cline/data/settings/cline_mcp_settings.json` (`/home/<you>/.cline/data/settings/cline_mcp_settings.json`) |
| Cline in VS Code — Windows | `%USERPROFILE%\.cline\data\settings\cline_mcp_settings.json` |
| Cline CLI — macOS and Linux | `~/.cline/data/settings/cline_mcp_settings.json` |
| Cline CLI — Windows | `%USERPROFILE%\.cline\data\settings\cline_mcp_settings.json` |

If `CLINE_MCP_SETTINGS_PATH` is set, use that file instead. If `CLINE_DATA_DIR` is set, the default file is `$CLINE_DATA_DIR/settings/cline_mcp_settings.json`.

Older Cline VS Code extensions (before the migration to the shared settings file) used these locations. Edit them **only** if the installed extension still opens that file under **MCP Servers → Configure → Configure MCP Servers**:

- macOS (legacy): `~/Library/Application Support/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`
- Linux (legacy): `~/.config/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`
- Windows (legacy): `%APPDATA%\Code\User\globalStorage\saoudrizwan.claude-dev\settings\cline_mcp_settings.json`

### Manual configuration

Edit the settings file listed above and add Hypewave under `mcpServers`. Preserve any existing servers. If the file does not exist, create it and its parent directories in the user's home directory.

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

### Verify and sign in

Cline can connect and list Hypewave tools without signing in. Verify that the server shows as connected and lists tools such as `list_models`, `generate_image` and `get_generation`.

Calling a tool requires OAuth sign-in. In VS Code, click **Authenticate** (or the sign-in prompt) next to `hypewave` in the MCP Servers list. In Cline CLI, run `cline mcp` and choose the OAuth authorization action. Have the user approve Hypewave in the browser. Optionally call `list_models` with `{"modality": "image"}` after sign-in.

## Other clients

The same URL works in any MCP client that supports remote Streamable HTTP servers with OAuth. Per-client steps are in [README.md](README.md) and at [https://hypewave.ai/mcp](https://hypewave.ai/mcp).

## Notes

- Do not ask the user for a Hypewave API key for MCP. The MCP server uses OAuth sign-in; API keys are for the REST API.
- Generations spend the user's Hypewave credits. Do not run test generations unless the user asks.
