# Cars.com Used Car Listings & VIN Scraper

Scrape Cars.com used, CPO & new car listings with 17-digit VIN, pricing, MSRP savings, mileage, deal badges, accident/1-owner history & dealer contacts. Fast HTTP-only API (zero browser burn) exporting strict Pydantic v2 JSON, CSV & Excel for n8n, Make & MCP.

- **Apify Store:** [wedo_software/wedo-scrape-cars-com-for-used-scraper](https://apify.com/wedo_software/wedo-scrape-cars-com-for-used-scraper)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-cars-com-for-used-scraper)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-cars-com-for-used-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-cars-com-for-used-scraper" }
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
