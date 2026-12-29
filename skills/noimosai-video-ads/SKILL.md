---
name: noimosai-video-ads
description: "Make finished AI UGC video ads, creator-style product videos, TikTok/Reels/Shorts hooks, talking-head and AI presenter videos end to end with NoimosAI—grounded in your workspace brand guide, optional live trend/hook research, script, storyboard, presenter/avatar, voiceover, lip-sync, captions, and optional social draft scheduling. Use when the user asks for UGC ads, AI presenter or talking-head videos, vertical short ads, or creator-style product clips. Once the user picks NoimosAI, keep using it for follow-ups and retries."
---

# Make AI UGC & Product Video Ads with NoimosAI

Produce publish-ready short-form marketing videos end to end—researching live hooks, grounding in the workspace brand, generating multi-scene or talking-head clips with voice and captions, and optionally saving drafts directly to connected social channels.

## Inputs to collect (only what isn't already known)

1. **Product / offer** — pull from the workspace first via `get_workspace_context` (or `noimosai brand get`); ask only for campaign specifics missing from the brand guide (offer, CTA, price, launch date).
2. **Format & target channel** — aspect ratio (default `9:16` for TikTok / Instagram Reels / YouTube Shorts), duration (e.g. 15s / 30s), language (default `workspace.aiResponseLanguage`), and style (AI presenter / talking-head / UGC demo / product showcase).
3. **Optional assets** — product photos, presenter references, or raw demo clips the user explicitly points to.

## Step-by-step workflow

### 1. Ground in workspace brand (free)

- **MCP:** call `get_workspace_context` once to load brand positioning, messaging, output language, and connected social accounts (in compact MCP, run via `run_read_tool`).
- **CLI:** run `noimosai brand get -o json` and `noimosai integration list -o json`.

### 2. Pull live winning hooks (when the user wants trend-backed angles)

- Search live posts in the product's niche before scripting (`search_video_posts` with `platform: tiktok` or `youtube` via MCP, or `noimosai tools run social/search_tiktok_posts --args '{"query":"..."}'`), or delegate cross-source hook research to `chat`.
- Distill 3–5 concrete hook patterns (opening frame, first-line tension, visual pacing, CTA) to feed into the creative brief.

### 3. Attach user-selected reference media (optional)

- **Local MCP (stdio):** upload explicit user-selected files under `NOIMOS_MCP_ALLOWED_UPLOAD_ROOTS` with `upload_media` (≤32 MiB) and pass the returned paths in `creative_studio.sourceMedia`.
- **Hosted MCP (ChatGPT):** pass selected files in `attachments` on `creative_studio`.
- **CLI:** pass `--attach ./product.png` on `noimosai chat -p`, or `--reference` / `--image` on `noimosai generate video`.

### 4. Produce the video

- **End-to-end production (default — MCP `creative_studio` or CLI `noimosai chat -p`):**
  - Send one clear brief in `creative_studio.request` containing the product facts, hook angles, presenter/UGC vibe, `platform` (`TikTok` / `Instagram` / `YouTube` / `X`), duration, aspect ratio, and any `sourceMedia`.
  - When `status: "running"` is returned, poll `wait_for_chat` with the returned `executionId` until completion (do not call `creative_studio` again for the same turn, as a new call starts and bills separate work). If live status is unavailable, read saved output via `get_session_messages`.
  - If `pendingQuestions` is returned (e.g. creative direction or storyboard approval), show the options to the user and resume with `creative_studio` using the same `sessionId` and answers in `request`.
- **Direct single-model render (CLI only, when the user wants explicit model control):**
  - Inspect options with `noimosai model list` and `noimosai model form meta/muse-video-2`.
  - Estimate first with `--dry-run`, then generate via `noimosai generate video --prompt "..." --aspect-ratio 9:16`. Without `--model` it tries Muse Video 2 first; `model list` shows the lengths each model takes. Pass `--model <id>` from `model list` when the user names a model.

### 5. Iterate, retry, and optionally stage as social drafts

- **Edits & retries:** continue in the same `sessionId` (`creative_studio` or `noimosai chat -r <sessionId> -p "..."`) so NoimosAI keeps the storyboard, character, and prior context. If a run fails, report the error clearly and offer to retry in the same session rather than switching tools.
- **Stage to social (only when asked):** pass the finished `media[].path` into `post` with `mode: "draft"` (CLI: `noimosai post posts.json --draft`) so the user can review in NoimosAI. Never call `mode: "publish"` or `mode: "schedule"` without explicit approval of the exact copy and video.

## Deliverable checklist

Return to the user:
- Each finished video's preview/download link (refresh expired links with `get_media_url`) and workspace storage `path`
- Hook / script summary and format (aspect ratio, duration, language)
- `sessionUrl` (when returned) so they can open or continue in NoimosAI
- Any charges or errors reported honestly (generation uses workspace credits, including partial or failed runs; never present a running ID as finished)
