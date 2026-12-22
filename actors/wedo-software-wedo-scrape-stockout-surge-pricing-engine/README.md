# B2B Stockout Gap & Dynamic Surge-Pricing Engine

Detect B2B distributor stockouts & backorders across WebstaurantStore, Parts Town, KaTom & PDF/CSV feeds. Computes competitor-capped surge prices, 0-100 opportunity scores, inventory margin upside & ERP/n8n/Slack JSON via fast httpx.

- **Apify Store:** [wedo_software/wedo-scrape-stockout-surge-pricing-engine](https://apify.com/wedo_software/wedo-scrape-stockout-surge-pricing-engine)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-stockout-surge-pricing-engine)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-stockout-surge-pricing-engine/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-stockout-surge-pricing-engine" }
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
