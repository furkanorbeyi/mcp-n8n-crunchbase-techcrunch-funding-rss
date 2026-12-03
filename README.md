# TechCrunch Venture & Startup Funding Alerts RSS — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://techcrunch.com/category/venture/feed/` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/crunchbase-techcrunch-funding-rss
- **Apify Actor ID:** `furkan_orbeyi/crunchbase-techcrunch-funding-rss`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-crunchbase-techcrunch-funding-rss": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/crunchbase-techcrunch-funding-rss"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "Europe’s Planet A looks beyond climate tech with new $215M fund",
  "link": "https://techcrunch.com/2026/12/01/europes-planet-a-looks-beyond-climate-tech-with-new-215m-fund/",
  "updated": "Wed, 02 Dec 2026 07:00:00 +0000",
  "summary": "Planet A is no longer a climate-specific fund. With a new, bigger fund, it now plans to invest in early stage European startups working on tech that are good for society as well as the planet.",
  "_sourceUrl": "https://techcrunch.com/category/venture/feed/",
  "_extractedAt": "2026-12-03T13:45:29.941Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~crunchbase-techcrunch-funding-rss/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
