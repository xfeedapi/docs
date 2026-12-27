# n8n & Dify Twitter API: Fix twitterapi.io 410

Originally published at <https://xfeedapi.com/docs/n8n-dify-twitter-api-migration> on 2026-12-21 by Kai · 中文版: <https://xfeedapi.com/zh/docs/n8n-dify-twitter-api-migration>

## Summary

After `twitterapi.io` permanently shut down on December 19, 2026 (`HTTP 410 Gone`, `service_discontinued`), existing n8n workflows, Dify agents, and MCP clients calling `api.twitterapi.io` or `mcp.twitterapi.io/mcp` stopped receiving public X data. This guide maps the fastest fix across no-code, low-code, and coding agent setups.

In **n8n**, open failing HTTP Request nodes and change the URL host from `https://api.twitterapi.io` to `https://api.xfeedapi.com` while keeping all 37 compatible `/twitter/*` paths and query parameters intact, then update the `X-API-Key` header to your `xf_` key. For native integrations, install the official MIT community node `n8n-nodes-xfeedapi` under Settings -> Community Nodes (`usableAsTool: true` for AI Agent nodes) along with ready-to-import keyword monitor and profile enrichment workflow JSONs.

In **Dify**, open the Marketplace and install `xfeedapi/xfeedapi` (`0.0.1`), then authorize with your `xf_` key to restore 8 read-only X tools across search, timelines, batch lookup, profiles, and trends. For **Claude Code, Cursor, Windsurf, OpenClaw, Grok Bot, and Meta Muse**, swap `https://mcp.twitterapi.io/mcp` to `https://mcp.xfeedapi.com/mcp` (**22 active MCP v2 tools**: 1 free `get_account` + 8 billable public X reads + 13 V2 monitor/destination/event/delivery tools; 3 archive tools temporarily unavailable), or run `npx -y xfeedapi-mcp@0.1.1` for stdio. Public read-only routes and live V2 monitors (`stream.xfeedapi.com`) share non-expiring PAYG credits starting at `$10` with `50%` cache savings and `$0` error charges.

## Key points and data

- n8n HTTP nodes: swap `api.twitterapi.io` to `api.xfeedapi.com` with `X-API-Key: xf_...`, keeping paths and params unchanged.
- Official n8n package: `n8n-nodes-xfeedapi@0.1.1` (npm, MIT, `usableAsTool: true`, 8 REST read ops) with importable workflow JSON templates; pair n8n Webhook nodes with live V2 monitors (`stream.xfeedapi.com`) for real-time push alerts.
- Dify Marketplace plugin: `xfeedapi/xfeedapi` (`0.0.1`) delivers 8 read-only X tools for workflows and agents.
- MCP swap: replace `mcp.twitterapi.io/mcp` with `mcp.xfeedapi.com/mcp` (Streamable HTTP, 22 active tools) or `npx -y xfeedapi-mcp@0.1.1` (stdio).

## Read the full article

[n8n & Dify Twitter API: Fix twitterapi.io 410 on XFeedAPI →](https://xfeedapi.com/docs/n8n-dify-twitter-api-migration)
