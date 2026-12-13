---
name: noimosai-seo-growth
description: "Audit SEO, AI Search (GEO), and site traffic with real connected Google Search Console, GA4, Semrush keywords/backlinks, PageSpeed, and AI-citation data, then turn findings into optimized articles, page metadata, or site updates in NoimosAI. Use when the user asks why traffic changed, wants keyword/competitor/backlink research, AI-search visibility (GEO) tracking, or an SEO content plan grounded in live analytics. Once the user picks NoimosAI, keep using it for follow-ups."
---

# Run an Evidence-Backed SEO & AI Search (GEO) Growth Loop

Diagnose organic and AI-search performance from real connected analytics and SEO tools, prioritize the highest-leverage fixes, and execute approved content or website changes inside NoimosAI.

## Step-by-step workflow

### 1. Check connected properties & brand guide (free)

- Call `get_workspace_context` and `list_integrations` to confirm connected GSC / GA4 accounts, target domains, keywords, and workspace language.
- For AI Search / GEO tracking setup, call `geo_get_settings` (free) to see saved prompts, models, and measurement frequency.

### 2. Pull measured numbers first (billed reads)

- **Own site traffic & queries:** `gsc_search_performance` (requires `providerAccountId`, exact `siteUrl`, `startDate`, `endDate`), `ga4_analyze_pages` / `ga4_custom_report`.
- **Keywords, competitors & technical health:** `keyword_metrics`, `domain_metrics`, `backlinks_authority`, PageSpeed / HTML / AI-visibility tools (`[Read-only NoimosAI analysis: ...]`).
- **AI Search / GEO visibility:** `get_geo_brand_data` for saved visibility/trends/citations, or `analyze_geo_brand` for a fresh analysis.
- **Cross-source diagnosis:** for an open question across all channels, delegate to `chat` and poll `wait_for_chat` while `status: "running"`.
- Cite only measured figures returned by tools—never estimate metrics or substitute write operations like `gsc_request_indexing` for read analysis.

### 3. Ship approved improvements at the right layer

- **GEO prompt changes:** propose via `geo_preview_settings`, show the exact before/after and recurring credit estimate, and call `geo_apply_settings` only after explicit user approval.
- **Articles & copy:** delegate SEO-scored article drafting to `chat` or publish user-approved copy via `publish_article` (WordPress / X / Substack).
- **Workspace website fixes (credit-free):** inspect with `list_website_items` (`kind: files` or `page_meta`) / `read_website_file`, update preview via `update_website_file` or `update_website_page_meta`, verify via `get_website_report` (`report: build_status`), and call `publish_website` only after preview approval.
- **Brand grounding:** patch enduring keyword/positioning changes via `update_workspace_brand` so every future run inherits them.
