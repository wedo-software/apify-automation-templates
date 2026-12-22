# Alibaba Scraper — Products & Verified Suppliers (125+ Fields)

Scrape Alibaba.com products, Verified Suppliers, MOQ wholesale price tiers, Trade Assurance limits, OEM/ODM specs, and SGS/TUV factory audits as JSON, CSV, or Excel. Lightweight httpx engine with Pydantic v2 normalization and supplier trust scoring.

- **Apify Store:** [wedo_software/wedo-scrape-alibaba-com-products-verified](https://apify.com/wedo_software/wedo-scrape-alibaba-com-products-verified)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-alibaba-com-products-verified)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-alibaba-com-products-verified/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-alibaba-com-products-verified" }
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
