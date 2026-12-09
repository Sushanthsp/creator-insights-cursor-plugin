# Creator Insights for Cursor — v1.3.0

Connects Cursor Agent to **Creator Insights** (`https://api.creatorinsights.in/mcp`)—giving your agent **100+ live public social media scrapers** (zero proxies needed), brand-voice repurposing, and multi-platform publishing via dynamic `tools/list` discovery.

## Publish to Cursor Marketplace

1. Push only the contents of `mcp-plugins/cursor/` (or unpacked `../dist/creatorinsights-cursor.zip`, including `LICENSE`) to a dedicated public GitHub repository.
2. Open [Cursor Marketplace Publish](https://cursor.com/marketplace/publish), sign in with your Cursor account, and submit the public repository URL.

## Direct MCP Config (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "creator-insights": {
      "url": "https://api.creatorinsights.in/mcp",
      "headers": {
        "x-api-key": "${env:CREATOR_INSIGHTS_API_KEY}"
      }
    }
  }
}
```

Or omit `headers` to use OAuth 2.0 DCR login directly inside Cursor MCP settings.

Documentation: https://creatorinsights.mintlify.site
