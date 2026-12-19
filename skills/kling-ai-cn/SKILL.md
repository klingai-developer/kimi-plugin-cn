---
name: kling-ai-cn
description: 可灵 4.5 Preview 视频、图像、音频与主体创作官方 MCP 插件 (https://klingai.com/mcp/plugin). Check live who_am_i model capabilities and credit balances before spending credits, use Kling 4.5 Preview draft-to-final workflows, and poll query_tasks asynchronously.
license: MIT
---

# 可灵 AI (国内站) for Kimi Code

Connects Kimi Code CLI / Desktop to the official China Mainland Remote MCP endpoint `https://klingai.com/mcp/plugin` via OAuth 2.1 (`/mcp-config login kling-ai-cn`, zero API key setup).

> Companion Global edition: `klingai-developer/kimi-plugin (https://kling.ai/mcp/plugin)`. China Mainland (`klingai.com`) and Global (`kling.ai`) accounts, credits, and tasks do not transfer across regions.

## Core Operational Rules

1. **Discover live capabilities**: Before proposing models or parameters, inspect `tools/list` and call `who_am_i` for the target tool (`text_to_video`, `image_to_video`, `omni_ref_video`, `draft_to_final_video`, `text_to_image`, `image_to_image`, `text_to_audio`, `audio_edit`, `motion_control`).
2. **Load skill workflows if declared**: If `who_am_i` directs calling `skill_catalog`, load the workflow before drafting parameters and pass `workflowSource`.
3. **Confirm before spending credits**: Writing prompts costs 0 credits. Before submitting paid generation or `draft_to_final_video`, run `query_membership_and_credits`, summarize model, resolution, duration, aspect ratio, count, and references, and wait for user approval.
4. **Kling 4.5 Preview two-stage loop**: When `kling-video-v4_5_preview` is available in `who_am_i`, iterate in 480p draft mode first and promote approved shots to 1080p via `draft_to_final_video`.
5. **Poll once submitted**: Use `query_tasks` instead of resubmitting on long video jobs.

Setup Guide: https://klingai.com/app/mcp/guide
