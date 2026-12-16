# SaveYourClicks MCP: Google Search Console, GA4 and Google Ads in your AI assistant

Free, hosted MCP connectors by [SaveYourClicks](https://saveyourclicks.com/mcp/). Paste a URL into your AI client, sign in with your own
Google account, and ask about your search, analytics and ads data in plain language. No API key, no Google Cloud
project, nothing to install.

This repository holds the client manifests (Cursor / Grok Build plugin, Claude plugin, Gemini CLI extension) that point
at the hosted connectors. The server code itself is open source in separate repos (links below).

## Connectors

| Connector | URL | Tools | Docs |
|---|---|---|---|
| Search Console (read-only) | `https://saveyourclicks.com/mcp/gsc?via=github` | 36 (36 read) | [docs](https://saveyourclicks.com/mcp/google-search-console/) |
| Search Console (full access) | `https://saveyourclicks.com/mcp/gsc-full?via=github` | 38 (34 read, 4 write) | [docs](https://saveyourclicks.com/mcp/google-search-console/) |
| Google Analytics 4 | `https://saveyourclicks.com/mcp/ga4?via=github` | 27 (27 read) | [docs](https://saveyourclicks.com/mcp/google-analytics/) |
| Google Analytics 4 (full access) | `https://saveyourclicks.com/mcp/ga4-full?via=github` | 43 (29 read, 14 write) | [docs](https://saveyourclicks.com/mcp/google-analytics/) |
| Google Ads | `https://saveyourclicks.com/mcp/gads?via=github` | 49 (39 read, 10 write) | [docs](https://saveyourclicks.com/mcp/google-ads/) |

The plugin manifests add three servers: Search Console (read-only), Google Analytics 4 and Google Ads. The full-access
Search Console connector has the same reports plus sitemap and property changes; add its URL by hand if you want it
instead of the read-only one (running both gives you the read tools twice). The full-access GA4 connector works
the same way: every GA4 report plus key events, custom dimensions and metrics, data retention, data streams, Google
Ads links and new properties, each change confirmed by you. Google is still reviewing its write access
(`analytics.edit`): until then sign-in shows an "unverified app" screen (Advanced, then Go to saveyourclicks.com)
and Google limits it to 100 users.

## One-click install
- **Search Console (read-only):** [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SaveYourClicks%20Search%20Console&connectorUrl=https%3A%2F%2Fsaveyourclicks.com%2Fmcp%2Fgsc%3Fvia%3Dgithub) · [Add to Cursor](https://cursor.com/install-mcp?name=saveyourclicks-gsc&config=eyJ1cmwiOiJodHRwczovL3NhdmV5b3VyY2xpY2tzLmNvbS9tY3AvZ3NjP3ZpYT1naXRodWIifQ%3D%3D) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522saveyourclicks-gsc%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fsaveyourclicks.com%252Fmcp%252Fgsc%253Fvia%253Dgithub%2522%257D)
- **Search Console (full access):** [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SaveYourClicks%20Search%20Console%20%28full%29&connectorUrl=https%3A%2F%2Fsaveyourclicks.com%2Fmcp%2Fgsc-full%3Fvia%3Dgithub) · [Add to Cursor](https://cursor.com/install-mcp?name=saveyourclicks-gsc-full&config=eyJ1cmwiOiJodHRwczovL3NhdmV5b3VyY2xpY2tzLmNvbS9tY3AvZ3NjLWZ1bGw/dmlhPWdpdGh1YiJ9) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522saveyourclicks-gsc-full%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fsaveyourclicks.com%252Fmcp%252Fgsc-full%253Fvia%253Dgithub%2522%257D)
- **Google Analytics 4:** [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SaveYourClicks%20Google%20Analytics&connectorUrl=https%3A%2F%2Fsaveyourclicks.com%2Fmcp%2Fga4%3Fvia%3Dgithub) · [Add to Cursor](https://cursor.com/install-mcp?name=saveyourclicks-ga4&config=eyJ1cmwiOiJodHRwczovL3NhdmV5b3VyY2xpY2tzLmNvbS9tY3AvZ2E0P3ZpYT1naXRodWIifQ%3D%3D) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522saveyourclicks-ga4%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fsaveyourclicks.com%252Fmcp%252Fga4%253Fvia%253Dgithub%2522%257D)
- **Google Analytics 4 (full access):** [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SaveYourClicks%20Google%20Analytics%20%28full%29&connectorUrl=https%3A%2F%2Fsaveyourclicks.com%2Fmcp%2Fga4-full%3Fvia%3Dgithub) · [Add to Cursor](https://cursor.com/install-mcp?name=saveyourclicks-ga4-full&config=eyJ1cmwiOiJodHRwczovL3NhdmV5b3VyY2xpY2tzLmNvbS9tY3AvZ2E0LWZ1bGw%2FdmlhPWdpdGh1YiJ9) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522saveyourclicks-ga4-full%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fsaveyourclicks.com%252Fmcp%252Fga4-full%253Fvia%253Dgithub%2522%257D)
- **Google Ads:** [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SaveYourClicks%20Google%20Ads&connectorUrl=https%3A%2F%2Fsaveyourclicks.com%2Fmcp%2Fgads%3Fvia%3Dgithub) · [Add to Cursor](https://cursor.com/install-mcp?name=saveyourclicks-gads&config=eyJ1cmwiOiJodHRwczovL3NhdmV5b3VyY2xpY2tzLmNvbS9tY3AvZ2Fkcz92aWE9Z2l0aHViIn0%3D) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522saveyourclicks-gads%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fsaveyourclicks.com%252Fmcp%252Fgads%253Fvia%253Dgithub%2522%257D)

## Install by hand
- **Claude** (web, Desktop, mobile): Customize > Connectors > Add custom connector > paste a URL > Connect.
- **Claude Code:** `claude mcp add --transport http --scope user saveyourclicks-gsc https://saveyourclicks.com/mcp/gsc?via=github`, then `/mcp` to sign in.
- **Cursor (now Grok Build):** install this plugin, or add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "saveyourclicks-gsc": { "url": "https://saveyourclicks.com/mcp/gsc?via=github" } } }
  ```
- **VS Code (GitHub Copilot):** MCP: Add Server > HTTP > paste a URL.
- **Codex:** `codex mcp add saveyourclicks-gsc --url https://saveyourclicks.com/mcp/gsc?via=github` then `codex mcp login saveyourclicks-gsc`.
- **Gemini CLI:** `gemini extensions install https://github.com/yusofansari/saveyourclicks-mcp`
- **Cline:** see [llms-install.md](llms-install.md).
- **Any other MCP client** with remote servers (Streamable HTTP) and OAuth: paste the URL and sign in with Google.

## What you can ask
- **Search Console:** clicks, impressions, CTR and position with period comparisons; growing, declining, new and lost
  queries; quick wins; cannibalization; country, device, Discover, News, Image and Video; Google AI Overviews and AI Mode
  traffic; URL Inspection and indexing audits.
- **Google Analytics 4:** custom, pivot, cohort and funnel reports; acquisition, channels and campaigns; pages; events,
  conversions and e-commerce; users and technology; real-time users. With full access: key events, custom dimensions
  and metrics, data retention, data streams, Google Ads links and new properties, each change confirmed by you.
- **Google Ads:** campaigns, ad groups, ads, keywords, Quality Score, search terms and wasted spend, audiences, locations,
  devices, conversions, bidding, auction insights, custom GAQL; manager (MCC) accounts; budget, bid, pause/enable and
  negative keyword changes previewed and confirmed by you.

## Free AI visibility check
Every connector includes `check_ai_visibility`. Ask "check my AI visibility" and it asks ChatGPT (with web search) about
20 real buyer questions from your market, then reports how often your brand is mentioned, its average position, how
often your site is cited, which competitors are named instead and which sources ChatGPT relies on. It measures ChatGPT
only and takes about 3-7 minutes; a result is reused for 7 days. Only the domain and the optional brand, country and
language are sent to the checker (run by Outbloom); none of your Google data. For ongoing tracking across more AI engines:
[Outbloom AI visibility](https://outbloom.ai/ai-visibility).

## Privacy and safety
- You sign in with Google OAuth; the connectors only see what your Google account can see.
- Report data is fetched live and passed to your AI client; it is not stored. We keep OAuth tokens, your account email
  and a log of tool names and parameters ([privacy policy](https://saveyourclicks.com/privacy/)).
- Write tools (Google Ads, and Search Console and GA4 with full access) change nothing on the first call: they show a preview,
  and the change runs only after you confirm in chat. Limits apply (for example at most 25 changes per connection a day).
- Revoke access any time at https://myaccount.google.com/permissions .

## Self-host
- Search Console (read-only and full access): https://github.com/yusofansari/google-search-console-mcp
- Google Analytics 4 (read-only and full access): https://github.com/yusofansari/google-analytics-mcp
- Google Ads: https://github.com/yusofansari/google-ads-mcp

## Support
support@saveyourclicks.com · https://saveyourclicks.com/mcp/

## License
MIT
