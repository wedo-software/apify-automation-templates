# Used Car Deal & Arbitrage Scorer

Actionable Used Car Deal & Arbitrage Scorer API: turn raw datasets, URLs & PDFs into scored B2B decisions & CRM/n8n-ready JSON. High-precision Pay-Per-Event

- **Apify Store:** [wedo_software/wedo-scrape-used-car-deal-arbitrage-scorer](https://apify.com/wedo_software/wedo-scrape-used-car-deal-arbitrage-scorer)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-used-car-deal-arbitrage-scorer)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-used-car-deal-arbitrage-scorer/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-used-car-deal-arbitrage-scorer" }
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
