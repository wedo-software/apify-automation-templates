# Car-Part Scraper — Used Auto Parts Prices & Recycler Stock

Extract used auto parts prices, OEM & Hollander interchange numbers, ARA condition grades, VINs, donor mileage, warranties, and salvage yard stock from carpartscraperusedautopa.com. Fast zero-browser httpx scraper exporting Pydantic-validated JSON, CSV, Excel, API & MCP feeds.

- **Apify Store:** [wedo_software/wedo-scrape-carpartscraperusedautopa-com-car-par](https://apify.com/wedo_software/wedo-scrape-carpartscraperusedautopa-com-car-par)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-carpartscraperusedautopa-com-car-par)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-carpartscraperusedautopa-com-car-par/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-carpartscraperusedautopa-com-car-par" }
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
