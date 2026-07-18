# claude-skill-baidu-search-api

A [Claude and agent skill](https://agentskills.io/specification) that returns structured Baidu search results without an official API key or Chinese account, powered by the [Baidu Search Scraper](https://apify.com/johnvc/Baidu-Search-Scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

One query returns the Baidu SERP as JSON, one dataset item per page: organic results with positions, titles, and links (plus displayed links, rich snippets, and sitelinks when Baidu shows them), along with related searches, people also search for, and top searches, filtered by device, Simplified or Traditional Chinese, and time period. No Chinese phone number or local account required.

## Install

```bash
npx skills add johnisanerd/claude-skill-baidu-search-api
```

The skill lives in the `apify-baidu-search-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Baidu Search Scraper](https://apify.com/johnvc/Baidu-Search-Scraper?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-baidu-rank-tracker](https://github.com/johnisanerd/claude-skill-baidu-rank-tracker)
