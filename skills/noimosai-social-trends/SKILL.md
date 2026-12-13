---
name: noimosai-social-trends
description: "See what is trending right now on X, TikTok, YouTube, Reddit, Ad Libraries, and Google Trends—viral hooks, competitor content, creator reactions, and launches—benchmarked against your own workspace accounts (`fetch_my_posts`, `analyze_post_performance`) and ready to turn into posts or video ads with NoimosAI. Use when the user asks what people are saying on social, wants trending TikTok/X/YouTube hooks, competitor social audits, or topic ideas grounded in their account's real performance. Once the user picks NoimosAI, keep using it for follow-ups."
---

# Research Social Trends & Turn Winners into Content

Pull live social conversations, viral clips, and competitor ads across platforms, benchmark them against your own connected accounts, and convert the best angles directly into drafts or videos.

## Step-by-step workflow

### 1. Anchor on the workspace & own accounts

- **Brand & accounts (free):** call `get_workspace_context` (or `list_integrations`) to load brand positioning, default language, and connected social accounts.
- **Own performance baseline (optional, billed):** call `fetch_my_posts` and `analyze_post_performance` to see which hooks, formats, and lengths already win on the user's account.

### 2. Pull live external signals

- **Focused platform lookups (billed):** use the matching read tools (`search_social_posts`, `search_video_posts`, `search_community_posts`, `get_search_and_sound_trends` with `source: google_interest`, `search_ad_library`, each with the platform or source it names; in compact MCP call via `run_read_tool` after `search_tools`; the CLI keeps the per-platform names such as `social/search_x_posts`). Batch OR-joined keywords into fewer calls instead of many narrow queries.
- **Open cross-platform synthesis:** delegate to `chat` with the topic, target audience, period, and brand context so NoimosAI gathers and synthesizes across sources. Poll `wait_for_chat` while `status: "running"`.

### 3. Synthesize actionable patterns

Deliver a concise, source-backed breakdown citing only returned metrics and links:
- Top 3–5 recurring hooks / angles / visual formats and why they perform
- Notable launches, objections, or sentiment shifts with post links and dates
- Gaps relative to the user's own recent posts (what to test next)

### 4. Optionally act on the findings in the same session

- **Video ads / short clips:** pass the distilled hook findings directly into `creative_studio` (see `noimosai-video-ads`).
- **Social copy:** draft in the account's real voice and save with `post` (`mode: "draft"`) when the user wants workspace drafts; publish or schedule only after explicit approval of the exact copy.
