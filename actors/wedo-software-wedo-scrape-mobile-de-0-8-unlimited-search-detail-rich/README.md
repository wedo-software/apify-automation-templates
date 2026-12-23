# Mobile.de Scraper — Car Listings, Prices & Dealer Data

Fast 256 MB HTTPX Mobile.de car scraper extracting prices, VAT, mileage, specs, VIN & dealer data as strict Pydantic v2 JSON/CSV/Excel. Pay-Per-Event API for n8n, Make & AI agents.

- **Apify Store:** [wedo_software/wedo-scrape-mobile-de-0-8-unlimited-search-detail-rich](https://apify.com/wedo_software/wedo-scrape-mobile-de-0-8-unlimited-search-detail-rich)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-mobile-de-0-8-unlimited-search-detail-rich)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-mobile-de-0-8-unlimited-search-detail-rich/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-mobile-de-0-8-unlimited-search-detail-rich" }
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
