# Website UX, Tech-Stack & B2B Sales Auditor

Audit websites, Apify lead datasets & PDF proposals in milliseconds via lightweight httpx. Score UX, Technical SEO, AI-Search (GEO), Security Headers, 50+ Tech-Stack signals & generate CRM/n8n/Clay-ready outreach payloads.

- **Apify Store:** [wedo_software/wedo-scrape-website-sales-ux-auditor](https://apify.com/wedo_software/wedo-scrape-website-sales-ux-auditor)
- **Need custom automation?** [Wedo Software](https://wedo-software.com?utm_source=github&utm_campaign=wedo-software-wedo-scrape-website-sales-ux-auditor)

## Quick Start (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/wedo_software~wedo-scrape-website-sales-ux-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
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
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN", "ACTORS": "wedo_software/wedo-scrape-website-sales-ux-auditor" }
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
