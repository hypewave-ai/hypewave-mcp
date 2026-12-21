# Hypewave MCP Server

[![Hypewave MCP connector](https://glama.ai/mcp/connectors/ai.hypewave/hypewave/badges/score.svg)](https://glama.ai/mcp/connectors/ai.hypewave/hypewave)

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[Hypewave](https://hypewave.ai)** — generate images, video, speech, sound effects, music, and 3D assets across leading AI models from a single credit balance.

- **Remote Endpoint (Streamable HTTP):** `https://hypewave.ai/api/mcp`
- **Official MCP Registry ID:** `ai.hypewave/hypewave`
- **Authentication:** OAuth 2.1 (PKCE S256) or Bearer API key (`hw_live_…`)
- **Documentation:** [hypewave.ai/mcp](https://hypewave.ai/mcp) · [hypewave.ai/docs](https://hypewave.ai/docs) · [OpenAPI spec](https://hypewave.ai/api/v1/openapi.json) · [Pricing](https://hypewave.ai/pricing)

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http hypewave https://hypewave.ai/api/mcp
```

### Cursor
Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "hypewave": {
      "url": "https://hypewave.ai/api/mcp"
    }
  }
}
```

### Claude Desktop
1. Open **Settings → Connectors → Add custom connector** (or add a remote MCP server).
2. Enter the server URL: `https://hypewave.ai/api/mcp`.
3. Sign in with your Hypewave account when prompted via OAuth 2.1.

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "hypewave": {
      "serverUrl": "https://hypewave.ai/api/mcp"
    }
  }
}
```

### Generic MCP Client (Bearer API Key)
Create a workspace API key (`hw_live_…`) on the **Developers** page in [Hypewave](https://hypewave.ai) and send it as a Bearer token:
```json
{
  "mcpServers": {
    "hypewave": {
      "type": "streamable-http",
      "url": "https://hypewave.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer hw_live_YOUR_API_KEY"
      }
    }
  }
}
```

## Tools (14)

| Tool | Scope | Credits | Description |
| :--- | :--- | :--- | :--- |
| `list_models` | `models:read` | Free | List available AI models with id, maker, modality (`image`, `video`, `audio`, `3d`, `text`), tier, description, and default credit price. |
| `get_model` | `models:read` | Free | Inspect one model's default price and supported `params` (aspect ratios, durations, resolutions, qualities, reference images, voices, languages, lyrics). |
| `quote_generation` | `models:read` | Free | Preview credit cost and workspace eligibility for a model and parameter set before generating. |
| `get_credits` | `account:read` | Free | Read workspace credit balance (plan, top-up, adjustment), plan limits, and daily connection usage. |
| `generate_image` | `generations:write` | Spends credits | Generate or edit an image (pass `params.reference_asset_id` from `upload_reference` for editing/restyling). |
| `generate_video` | `generations:write` | Spends credits | Generate, animate, edit, or continue a video clip (`params.reference_asset_id` or `params.reference_video_asset_ids`). |
| `generate_audio` | `generations:write` | Spends credits | Generate a song, instrumental, or sound effect with a music or SFX model. |
| `generate_speech` | `generations:write` | Spends credits | Convert a script into spoken audio / voice-over (billed by script length). |
| `generate_3d` | `generations:write` | Spends credits | Generate a 3D asset (text-to-3D via `prompt` or image-to-3D via `params.reference_asset_id`). |
| `get_generation` | `generations:read` | Free | Poll a generation by id (`wait_seconds` up to 25; optional `include_preview` for images) and read `output[].download_url`. |
| `list_generations` | `generations:read` | Free | List workspace generations newest-first with `modality`, `status`, and cursor pagination. |
| `cancel_generation` | `generations:write` | Free | Cancel a queued or running generation and refund reserved credits. |
| `upload_reference` | `assets:write` | Free | Upload a reference image via `generation_id`, public `url`, or `data_base64` (up to 700 KB) for image editing, image-to-video, or image-to-3D. |
| `list_assets` | `assets:read` | Free | List uploaded and saved reference files in the workspace newest-first. |

## Typical Agent Workflow

1. **Discover a model:** Call `list_models` (e.g., `modality: "image"` or `"video"`), then `get_model` to inspect its supported `params`.
2. **Optional price check:** Call `quote_generation` or `get_credits`.
3. **Start generation:** Call `generate_image`, `generate_video`, `generate_audio`, `generate_speech`, or `generate_3d` with a unique `idempotency_key` (8–64 chars, `[A-Za-z0-9:_-]`). Credits are reserved at start and automatically refunded if the job fails or is canceled.
4. **Poll until complete:** Call `get_generation` with `wait_seconds: 25` until `status` is `succeeded`, `failed`, or `canceled`, then read `output[].download_url`.

## Authentication & Scopes

- **OAuth 2.1 (recommended for interactive clients):** Authorization code flow with PKCE (`S256`) at `https://hypewave.ai/oauth/authorize` and `https://hypewave.ai/oauth/token`. Headless scripts can also use the device authorization flow at `POST https://hypewave.ai/oauth/device_authorization`.
- **Bearer API Key:** `Authorization: Bearer hw_live_…` created from the workspace **Developers** page.
- **Scopes:** `models:read`, `generations:read`, `generations:write`, `assets:read`, `assets:write`, `account:read`.

## Agent Skills

Looking for a `SKILL.md` you can install into Claude Code, Cursor, or Codex? See **[hypewave-ai/skills](https://github.com/hypewave-ai/skills)**.

## Links

- Website: [https://hypewave.ai](https://hypewave.ai)
- MCP Guide: [https://hypewave.ai/mcp](https://hypewave.ai/mcp)
- API & Developer Docs: [https://hypewave.ai/docs](https://hypewave.ai/docs)
- Pricing: [https://hypewave.ai/pricing](https://hypewave.ai/pricing)
- Support: [hello@hypewave.ai](mailto:hello@hypewave.ai)

## License

MIT — © 2026 Infinee s.r.o.
