# Hypewave MCP Server

[![Hypewave MCP connector](https://glama.ai/mcp/connectors/ai.hypewave/hypewave/badges/score.svg)](https://glama.ai/mcp/connectors/ai.hypewave/hypewave)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[Hypewave](https://hypewave.ai)**, an AI creative studio and multi-model aggregator. From an AI agent, generate images, video, music, sound effects, speech and 3D assets across leading AI models, and work with Hypewave canvases, Library references, chats, App Studio apps and workflows, all on one credit balance.

- **Remote endpoint (Streamable HTTP):** `https://hypewave.ai/api/mcp`
- **Official MCP Registry ID:** `ai.hypewave/hypewave`
- **Authentication:** OAuth 2.1 (authorization code + PKCE `S256`, dynamic client registration). The client opens a Hypewave sign-in page and you approve it once. The MCP server does not accept workspace API keys; keys on the Developers page are for the [REST API](https://hypewave.ai/docs).
- **Tools:** 55 (see [Tools](#tools-55))
- **Links:** [MCP guide](https://hypewave.ai/mcp) · [Docs](https://hypewave.ai/docs) · [Privacy](https://hypewave.ai/legal/privacy) · [Terms](https://hypewave.ai/legal/terms)

## Install

### VS Code (GitHub Copilot)

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Hypewave-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=hypewave&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fhypewave.ai%2Fapi%2Fmcp%22%7D)

Or add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "hypewave": {
      "type": "http",
      "url": "https://hypewave.ai/api/mcp"
    }
  }
}
```
Then start the server and approve the Hypewave sign-in. Guide: [hypewave.ai/mcp/vs-code](https://hypewave.ai/mcp/vs-code).

### Cursor

[![Install in Cursor](https://img.shields.io/badge/Cursor-Install_Hypewave-000000?logo=cursor&logoColor=white)](cursor://anysphere.cursor-deeplink/mcp/install?name=hypewave&config=eyJ1cmwiOiJodHRwczovL2h5cGV3YXZlLmFpL2FwaS9tY3AifQ%3D%3D)

Or add to `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "hypewave": {
      "url": "https://hypewave.ai/api/mcp"
    }
  }
}
```
Guide: [hypewave.ai/mcp/cursor](https://hypewave.ai/mcp/cursor).

### Grok Bot

In the Grok Bot desktop app open **Connect apps → Add a custom connector**, name it `Hypewave`, choose **Remote HTTPS**, paste `https://hypewave.ai/api/mcp`, then choose **Add plugin → Authenticate** and approve Hypewave. Guide: [hypewave.ai/mcp/grok-bot](https://hypewave.ai/mcp/grok-bot).

### Claude Code

```bash
claude mcp add --transport http hypewave https://hypewave.ai/api/mcp
```
Then run `/mcp` in a session, pick `hypewave`, and sign in. Guide: [hypewave.ai/mcp/claude-code](https://hypewave.ai/mcp/claude-code).

### Claude (Claude.ai, Desktop, Cowork)

Open **Customize → Connectors → Add custom connector**, name it `Hypewave`, paste `https://hypewave.ai/api/mcp`, leave the OAuth client id and secret empty, then connect and approve. Guide: [hypewave.ai/mcp/claude](https://hypewave.ai/mcp/claude).

### Devin

This repository is a Devin plugin: [`.devin-plugin/plugin.json`](.devin-plugin/plugin.json) declares the remote server and [`skills/hypewave/SKILL.md`](skills/hypewave/SKILL.md) explains how to use it. Install it in Devin with **Add plugin → From repository** (`hypewave-ai/hypewave-mcp`), or from a Devin session:
```bash
devin plugins install hypewave-ai/hypewave-mcp
```
Devin prompts you to authorize Hypewave over OAuth on the first tool call.

### Cline

**Important:** Do **NOT** edit this repository's `.mcp.json` file. That file is for Devin. Do **NOT** create `cline_mcp_settings.json` inside the repository folder or your current workspace. Cline reads its user-level settings file in your home directory.

#### Cline CLI

Run:

```bash
cline mcp install hypewave https://hypewave.ai/api/mcp --transport streamableHttp
```

For a non-interactive install (for example, when an agent runs the command), append `--yes`:

```bash
cline mcp install hypewave https://hypewave.ai/api/mcp --transport streamableHttp --yes
```

#### Settings file locations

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

#### Manual configuration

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

#### Verify and sign in

Cline can connect and list Hypewave tools without signing in. Verify that the server shows as connected and lists tools such as `list_models`, `generate_image` and `get_generation`.

Calling a tool requires OAuth sign-in. In VS Code, click **Authenticate** (or the sign-in prompt) next to `hypewave` in the MCP Servers list. In Cline CLI, run `cline mcp` and choose the OAuth authorization action. Have the user approve Hypewave in the browser. Optionally call `list_models` with `{"modality": "image"}` after sign-in.

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json` (Windsurf uses `serverUrl`):
```json
{
  "mcpServers": {
    "hypewave": {
      "serverUrl": "https://hypewave.ai/api/mcp"
    }
  }
}
```
Guide: [hypewave.ai/mcp/windsurf](https://hypewave.ai/mcp/windsurf).

### Docker MCP Toolkit

Hypewave is a hosted remote server, so no image is needed. Add it as a remote server with the URL `https://hypewave.ai/api/mcp` and authorize it with `docker mcp oauth authorize hypewave`.

### Any other MCP client

Point the client at `https://hypewave.ai/api/mcp` over Streamable HTTP. Setup pages for ChatGPT, Gemini, Codex, Zed, OpenClaw, Muse and Instinct are linked from [hypewave.ai/mcp](https://hypewave.ai/mcp).

## Typical agent workflow

1. **Pick a model:** `list_models` (filter with `modality`: `image`, `video`, `audio`, `3d`, `text`), then `get_model` with its id for the params it accepts.
2. **Check the price:** `quote_generation` (free), or `get_credits` for the balance.
3. **Generate:** `generate_image`, `generate_video`, `generate_audio`, `generate_speech` or `generate_3d` with a new `idempotency_key`. Credits are reserved at start and refunded if the job fails or is canceled. The call returns a generation id at once.
4. **Collect the result:** `get_generation` with `wait_seconds: 25` until `status` is `succeeded`, `failed` or `canceled`. Files are in `output[].download_url`.

See [`skills/hypewave/SKILL.md`](skills/hypewave/SKILL.md) for the full agent skill.

## Tools (55)

Taken from the live `tools/list` response of `https://hypewave.ai/api/mcp` on 2026-12-24.

### Models, credits and generations

| Tool | What it does |
| :--- | :--- |
| `list_models` | List available models with id, maker, modality, tier, description and default credit price. |
| `get_model` | Read one model's default price and the params it accepts. |
| `quote_generation` | Estimate the credits a generation needs and check eligibility. |
| `get_credits` | Read the credit balance, plan, limits and this connection's daily credit limit. |
| `generate_image` | Generate or edit an image. |
| `generate_video` | Generate a video clip. |
| `generate_audio` | Generate a song, instrumental or sound effect. |
| `generate_speech` | Turn a script into spoken audio with a voice model. |
| `generate_3d` | Generate a 3D asset (text-to-3D or image-to-3D). |
| `get_generation` | Check a generation and get its output files. |
| `list_generations` | List the workspace's generations, newest first. |
| `cancel_generation` | Stop a queued or running generation and refund its credits. |
| `delete_generation` | Delete a generation and its files. |

### Files and references

| Tool | What it does |
| :--- | :--- |
| `upload_reference` | Add a reference image from a generation, a public URL or base64 data. |
| `list_assets` | List uploaded and saved reference files. |
| `get_asset` | Read one Library file. |
| `import_asset_from_url` | Import a file from a public https URL into the Library. |
| `delete_asset` | Delete an uploaded Library file. |

### Canvas

| Tool | What it does |
| :--- | :--- |
| `list_canvases` | List canvases. |
| `get_canvas` | Read one canvas. |
| `create_canvas` | Create a canvas, optionally with nodes and edges. |
| `update_canvas` | Rename a canvas or set its viewport. |
| `delete_canvas` | Delete a canvas. |
| `canvas_add_nodes` | Add nodes and optional edges. |
| `canvas_update_nodes` | Move, resize or edit nodes. |
| `canvas_delete_nodes` | Remove nodes and their edges. |
| `canvas_manage_edges` | Add or remove connections between nodes. |

### Library references: characters, palettes, brand kits

| Tool | What it does |
| :--- | :--- |
| `list_characters` / `create_character` / `update_character` / `delete_character` | Manage saved characters. |
| `list_color_palettes` / `create_color_palette` / `update_color_palette` / `delete_color_palette` | Manage saved color palettes. |
| `list_brand_kits` / `create_brand_kit` / `update_brand_kit` / `delete_brand_kit` | Manage saved brand kits. |

### Chat, App Studio and workflows

| Tool | What it does |
| :--- | :--- |
| `list_chats` / `get_chat` / `create_chat` / `send_chat_message` / `delete_chat` | Work with Hypewave Chat conversations. |
| `list_studio_apps` / `get_studio_app` / `create_studio_app` / `update_studio_app` / `publish_studio_app` / `delete_studio_app` | Build and publish App Studio apps and websites. |
| `list_workflows` / `run_workflow` / `list_workflow_runs` / `get_workflow_run` | List and run multi-step workflow templates. |
| `get_account` | Read workspace name, plan, balance, limits, scopes and usage. |

## Authentication and scopes

- `initialize` and `tools/list` work without a token. Every tool call needs an OAuth 2.1 access token; without one the server answers `401` with a `WWW-Authenticate` header pointing to `https://hypewave.ai/.well-known/oauth-protected-resource`.
- OAuth endpoints are listed at `https://hypewave.ai/.well-known/oauth-authorization-server`. Clients register themselves at `https://hypewave.ai/oauth/register`.
- Scopes: `models:read`, `generations:read`, `generations:write`, `assets:read`, `assets:write`, `account:read`.
- Connected apps can be reviewed and disconnected on the Developers page in Hypewave, where you can also set a daily credit limit per connection.

## Pricing

MCP is included on every plan. Listing models and checking prices are free; generations spend the same credits as in the app. See [hypewave.ai/pricing](https://hypewave.ai/pricing).

## Agent Skills

A standalone skill for Claude Code, Cursor or Codex is also published at [hypewave-ai/skills](https://github.com/hypewave-ai/skills).

## Links

- Website: [https://hypewave.ai](https://hypewave.ai)
- MCP guide: [https://hypewave.ai/mcp](https://hypewave.ai/mcp)
- Docs: [https://hypewave.ai/docs](https://hypewave.ai/docs)
- Privacy: [https://hypewave.ai/legal/privacy](https://hypewave.ai/legal/privacy)
- Terms: [https://hypewave.ai/legal/terms](https://hypewave.ai/legal/terms)
- Support: [hello@hypewave.ai](mailto:hello@hypewave.ai)

## License

MIT, © 2026 Infinee s. r. o.
