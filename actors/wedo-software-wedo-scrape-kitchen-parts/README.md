# Commercial Kitchen Parts Scraper — OEM Stock & Pricing

Scrape live US & UK commercial kitchen parts prices, stock counts, lead times, OEM/OCM cross-refs & +8% to +12% stockout surge targets across Parts Town, WebstaurantStore, AllPoints, McCombs Supply & CaterSparesUK. Fast 256 MB pure HTTPX engine with Pydantic v2 schema.

- **Apify Store:** [wedo_software/wedo-scrape-kitchen-parts](https://apify.com/wedo_software/wedo-scrape-kitchen-parts)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-kitchen-parts)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-kitchen-parts/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-kitchen-parts" }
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
