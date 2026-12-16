# Installing PredictionMarketsPicks in Cline

PredictionMarketsPicks is a remote MCP server hosted at `https://predictionmarketspicks.com/api/mcp/mcp`, so do not clone this repository or run `npm install`: there is nothing to build and no API key to set. Add the entry below to `cline_mcp_settings.json`, keeping `"type": "streamableHttp"` (without it Cline assumes SSE). Then call the `market_search` tool, for example with `{"q": "Fed"}`, to confirm the server answers.

```json
{
  "mcpServers": {
    "predictionmarketspicks": {
      "type": "streamableHttp",
      "url": "https://predictionmarketspicks.com/api/mcp/mcp?via=cline",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```
