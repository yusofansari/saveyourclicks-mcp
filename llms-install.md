# Installing the SaveYourClicks MCP connectors (for AI agents such as Cline)

These are remote MCP servers hosted by SaveYourClicks. There is nothing to download, build or run locally, and no
API key. Each server uses Streamable HTTP and OAuth 2.1 (dynamic client registration); the user signs in with their own
Google account in the browser.

| Server name | URL | What it gives |
|---|---|---|
| saveyourclicks-gsc | https://saveyourclicks.com/mcp/gsc?via=cline | Google Search Console, read-only |
| saveyourclicks-gsc-full | https://saveyourclicks.com/mcp/gsc-full?via=cline | Google Search Console with confirmed sitemap and property changes (use instead of saveyourclicks-gsc, not both) |
| saveyourclicks-ga4 | https://saveyourclicks.com/mcp/ga4?via=cline | Google Analytics 4, read-only |
| saveyourclicks-ga4-full | https://saveyourclicks.com/mcp/ga4-full?via=cline | Google Analytics 4 with confirmed changes to key events, custom dimensions and metrics, data retention, data streams, Google Ads links and properties (use instead of saveyourclicks-ga4, not both) |
| saveyourclicks-gads | https://saveyourclicks.com/mcp/gads?via=cline | Google Ads, reports plus confirmed changes |

Ask the user which of these they want. Add only those.

## Cline (VS Code or JetBrains extension)
1. Open the Cline panel > MCP Servers > Remote Servers.
2. Server Name: `saveyourclicks-gsc`; Server URL: `https://saveyourclicks.com/mcp/gsc?via=cline`; Transport: Streamable HTTP. Add Server.
   Or add this to `cline_mcp_settings.json` (set `type` explicitly; a missing type means the legacy SSE transport):
```json
{
  "mcpServers": {
    "saveyourclicks-gsc": {
      "type": "streamableHttp",
      "url": "https://saveyourclicks.com/mcp/gsc?via=cline",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```
3. Repeat for the other servers the user wants, with their names and URLs.
4. The first tool call starts the Google sign-in in the browser. The user picks their Google account and approves
   the read-only access (or write access for saveyourclicks-gsc-full, saveyourclicks-ga4-full and saveyourclicks-gads).

## Cline CLI
```bash
cline mcp add saveyourclicks-gsc https://saveyourclicks.com/mcp/gsc?via=cline --transport http --yes
cline mcp            # choose the server > Authorize OAuth
```

## Check that it works
Ask: "List my Search Console properties" (Search Console), "List my GA4 properties" (GA4) or
"List my Google Ads accounts" (Google Ads).

## Notes
- No environment variables, tokens or local files are needed.
- If Google shows "Google hasn't verified this app" (saveyourclicks-ga4-full while Google reviews its write
  access; Google also limits it to 100 users until then), the user can choose Advanced > Go to saveyourclicks.com.
- Privacy: report data is not stored (https://saveyourclicks.com/privacy/). Support: support@saveyourclicks.com.
