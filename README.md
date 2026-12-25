# NoimosAI Skills

Agent skills for [NoimosAI](https://noimosai.com) - AI-powered social media marketing platform.

## Available Skills

| Skill                                                  | Description                                                                                             |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| [noimosai-video-ads](skills/noimosai-video-ads/)       | Make AI UGC video ads, AI presenter clips, and TikTok/Reels/Shorts hooks end to end with brand grounding |
| [noimosai-social-trends](skills/noimosai-social-trends/) | Pull live X/TikTok/YouTube/Reddit/ad trends, benchmark your accounts, and turn winners into content      |
| [noimosai-seo-growth](skills/noimosai-seo-growth/)     | Audit GSC, GA4, Semrush, PageSpeed, and AI Search (GEO) visibility, then ship approved content/site fixes |
| [noimosai-mcp](skills/noimosai-mcp/)                   | Full Marketing Workspace MCP: Creative Studio, research, analytics, CRM, websites, and approved posting |
| [noimosai-cli](skills/noimosai-cli/)                   | Terminal workflow: agent runs, direct multi-model video/image renders (Muse, HappyWan, Kling, Gemini Omni, Seedance) |

## Installation

### As an Agent Plugin (ChatGPT, Codex, Cursor, GitHub Copilot, Kiro, VS Code)

This repository is an [Agent Plugins 1.0.0](https://agent-plugins.org/) package: `plugin.json` + `skills/` + `mcp.json`. Installing it in a compatible client delivers both the skills and the NoimosAI remote MCP server (`https://mcp.noimosai.com/mcp`, authorized via OAuth or an `Authorization: Bearer nms_…` API key header) in one step — follow your client's plugin install flow and point it at this repository.

### As a Claude Code plugin

The same repository carries a Claude Code manifest (`.claude-plugin/` + `.mcp.json`):

```bash
/plugin install noimosai@<marketplace>   # or add this repo as a marketplace first
```

### Skills only

```bash
pnpm dlx skills add AGOS-Labs/noimosai_skill
```

To install a specific skill:

```bash
pnpm dlx skills add AGOS-Labs/noimosai_skill -s noimosai-cli
```

## License

[Apache-2.0](LICENSE)
