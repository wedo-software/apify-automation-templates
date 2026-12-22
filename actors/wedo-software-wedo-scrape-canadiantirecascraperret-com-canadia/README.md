# Canadian Tire Product, Price & Stock Scraper

Scrape Canadian Tire (canadiantire.ca) products, CAD prices, discounts, SKUs, MPN/EAN, store stock, specs & reviews as JSON, CSV, or Excel. Fast httpx API.

- **Apify Store:** [wedo_software/wedo-scrape-canadiantirecascraperret-com-canadia](https://apify.com/wedo_software/wedo-scrape-canadiantirecascraperret-com-canadia)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-canadiantirecascraperret-com-canadia)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-canadiantirecascraperret-com-canadia/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-canadiantirecascraperret-com-canadia" }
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
