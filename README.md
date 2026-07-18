# claude-skill-baidu-rank-tracker

A [Claude and agent skill](https://agentskills.io/specification) that tracks where a brand, domain, or competitor ranks on Baidu, powered by the [Baidu Search Scraper](https://apify.com/johnvc/Baidu-Search-Scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Run your keywords on a schedule, read each SERP page's organic results (position, title, link), match your domain, and build a Baidu tracking history for rank checks, brand monitoring, and competitor watch in the Chinese market. Filters by device and Simplified or Traditional Chinese, so position changes reflect the market and not the settings.

## Install

```bash
npx skills add johnisanerd/claude-skill-baidu-rank-tracker
```

The skill lives in the `apify-baidu-rank-tracker/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Baidu Search Scraper](https://apify.com/johnvc/Baidu-Search-Scraper?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-baidu-search-api](https://github.com/johnisanerd/claude-skill-baidu-search-api)
