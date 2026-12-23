# AutoScout24 EU Car Listings & Price Scraper

Extract structured AutoScout24 EU Car Listings & Price listings, pricing & metadata from autoscout24.com as JSON, CSV, or Excel. Fast Pay-Per-Event API for

- **Apify Store:** [wedo_software/wedo-scrape-autoscout24-eu-listings-scraper](https://apify.com/wedo_software/wedo-scrape-autoscout24-eu-listings-scraper)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-autoscout24-eu-listings-scraper)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-autoscout24-eu-listings-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

## MCP Server Snippet

```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server"],
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-autoscout24-eu-listings-scraper" }
    }
  }
}
```

## n8n Workflow

Import [`n8n-workflow.json`](./n8n-workflow.json) directly into n8n and set `APIFY_TOKEN`.

## Verified Sample Output

```json
[]
```
