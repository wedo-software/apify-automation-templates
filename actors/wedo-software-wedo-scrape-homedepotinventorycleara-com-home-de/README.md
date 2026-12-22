# Home Depot Inventory Clearance & Price Tracker Scraper

Scrape Home Depot clearance deals, $0.01 penny items, .03/.06 markdowns, local store stock, aisle locations, UPC/SKU IDs & deal scores as JSON, CSV, or Excel.

- **Apify Store:** [wedo_software/wedo-scrape-homedepotinventorycleara-com-home-de](https://apify.com/wedo_software/wedo-scrape-homedepotinventorycleara-com-home-de)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-homedepotinventorycleara-com-home-de)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-homedepotinventorycleara-com-home-de/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-homedepotinventorycleara-com-home-de" }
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
