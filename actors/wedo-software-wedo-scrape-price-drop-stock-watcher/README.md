# Competitor Price Tracker & Stockout Alert Watcher

Track competitor prices, stockouts & restocks via lightweight 256MB HTTP/JSON-LD & ETag 304 caching. Diff snapshots, spot surge-pricing arbitrage & fire instant Slack, Telegram, Discord, Make or n8n webhook alerts.

- **Apify Store:** [wedo_software/wedo-scrape-price-drop-stock-watcher](https://apify.com/wedo_software/wedo-scrape-price-drop-stock-watcher)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-price-drop-stock-watcher)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-price-drop-stock-watcher/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-price-drop-stock-watcher" }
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
