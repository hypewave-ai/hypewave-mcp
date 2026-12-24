---
name: hypewave
description: Generate images, video, music, sound effects, speech and 3D assets with Hypewave's remote MCP server (https://hypewave.ai/api/mcp), and work with Hypewave canvases, Library references, workflows, chats and App Studio apps.
---

# Hypewave

Hypewave (`https://hypewave.ai`) generates images, video, music, sound effects, speech and 3D assets across many AI models on one credit balance. The remote MCP server is `https://hypewave.ai/api/mcp` (Streamable HTTP, OAuth 2.1 sign-in).

## Generate media

1. **Pick a model.** Call `list_models`, filtering with `modality` (`image`, `video`, `audio`, `3d`, `text`) when the user has not named a model. If the user named one, still confirm its id here.
2. **Check its params.** Call `get_model` with the model id and use only the params it lists (aspect ratios, durations, resolutions, qualities, reference images, voices, languages, lyrics).
3. **Quote when useful.** Call `quote_generation` (free) if the user asks about cost or the job may be expensive. `get_credits` shows the balance and this connection's daily credit limit.
4. **Add references when needed.** For image editing, image-to-video or image-to-3D, call `upload_reference` (exactly one of `generation_id`, public `url`, or `data_base64` up to 700 KB with `mime`) or pick an existing file with `list_assets`, then pass the asset id as `params.reference_asset_id`.
5. **Start the job.** Call one of:
   - `generate_image` with `model`, `prompt`, `idempotency_key`, optional `params`
   - `generate_video` with `model`, `prompt`, `idempotency_key`, optional `params`
   - `generate_audio` (music or sound effects) with `model`, `prompt`, `idempotency_key`, optional `params`
   - `generate_speech` with `model`, `text`, `idempotency_key`, optional `voice`, `language`, `speed`, `emotion`, `pitch`, `exaggeration`
   - `generate_3d` with `model`, `idempotency_key`, and `prompt` (text-to-3D) or `params.reference_asset_id` (image-to-3D)

   `idempotency_key` is required: 8 to 64 characters matching `^[A-Za-z0-9:_-]{8,64}$`. Use a new key for every new generation and reuse one only to retry the exact same call. The call returns a generation id at once.
6. **Wait for the result.** Call `get_generation` with the id and `wait_seconds: 25` (add `include_preview: true` to inspect a finished image) until `status` is `succeeded`, `failed` or `canceled`. Download links are in `output[].download_url`.
7. **Stop if asked.** `cancel_generation` stops a queued or running job and refunds its credits.

## Beyond generation

- **Workflows:** `list_workflows` → `run_workflow` (new `idempotency_key`) → `get_workflow_run` until finished.
- **Canvas:** `list_canvases`, `get_canvas`, `create_canvas`, `canvas_add_nodes`, `canvas_update_nodes`, `canvas_manage_edges`.
- **Library references:** characters, color palettes and brand kits (`list_*`, `create_*`, `update_*`, `delete_*`), plus `import_asset_from_url` and `get_asset`.
- **Chat and App Studio:** `create_chat`, `send_chat_message`, `list_chats`, `get_chat`; `create_studio_app`, `update_studio_app`, `publish_studio_app`.
- **Account:** `get_account` for plan, balance, limits and usage.

## Rules

- Generating, running workflows and sending chat messages spend the user's credits. Do not start extra paid generations the user did not ask for.
- Ask before any delete (`delete_*` tools remove data for good).
- Failed and canceled generations are refunded; `credit_state` in `get_generation` says whether credits were captured or refunded.
- Never print, store or commit OAuth tokens or API keys.
