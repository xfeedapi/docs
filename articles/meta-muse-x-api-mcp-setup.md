# Meta Muse X (Twitter) Data API & MCP Setup

Originally published at <https://xfeedapi.com/docs/meta-muse-x-api-mcp-setup> on 2026-12-14 by Kai · 中文版: <https://xfeedapi.com/zh/docs/meta-muse-x-api-mcp-setup>

## Summary

Personal AI agents running inside Meta Muse need live X timelines, reply trees, and creator profiles without fragile browser automation or `$5.00/1K` official Pay-Per-Use API rates. This guide details three ways to wire Meta Muse to XFeedAPI: Custom Connector via Hosted Streamable HTTP MCP, Custom Connector via OpenAPI 3.1 schema import, and Secure VM Python or `curl` scripts using either an `xf_` key or accountless `x402` Base Mainnet USDC.

For conversational lookups and real-time monitor management, attach `https://mcp.xfeedapi.com/mcp` as a Streamable HTTP connector (`X-API-Key` or `Bearer xf_...`, `MCP-Protocol-Version: 2025-03-26`) to expose **22 active MCP v2 tools** (1 free `get_account` + 8 billable public X read tools + 13 V2 monitor/destination/event/delivery tools; 3 archive tools temporarily unavailable) with zero local proxy setup. When a Secure VM workflow also needs full ancestor threads (`/twitter/tweet/thread_context`), quote posts (`/twitter/tweet/quotes`), or `100`-user batch profiles (`/twitter/user/batch_info_by_ids`), import `https://xfeedapi.com/openapi.json` or call `https://api.xfeedapi.com` directly across all `37` synchronous routes.

A worked daily creator briefing for `@openai`—`1` profile call (`18` credits), `2` timeline pages (`40` tweets = `480` credits), and `1` page of `20` top replies (`240` credits)—totals `738` credits (`$0.0074` uncached) or `369` credits (`$0.0037`) on `X-Cache: HIT`, compared with roughly `$0.31` at X Official API v2 PAYG rates. Start with `5,000` Free Trial credits (`14` days, `5` search calls/day, no card) and scale on a `$10` Starter Pack (`1,000,000` non-expiring credits, `4 QPS / 6 concurrent`) or `$25` Builder Pack (`2,550,000` credits + `+10%` first top-up bonus on `$25+` packs capped at `250,000` credits, `8 QPS / 12 concurrent`).

## Key points and data

- Three integration paths: Hosted MCP (`https://mcp.xfeedapi.com/mcp`), OpenAPI 3.1 (`https://xfeedapi.com/openapi.json`), and Secure VM REST/`x402` (`https://api.xfeedapi.com`).
- Worked example: `1` profile + `40` timeline tweets + `20` replies = `738` credits (`$0.0074`) uncached, or `369` credits (`$0.0037`) cached.
- Free Trial: `5,000` credits for `14` days (`5` search calls/day, no card); Starter Pack `$10` (`1,000,000` cr, `4 QPS / 6 concurrent`) or Builder Pack `$25` (`2,550,000` cr + `+10%` first top-up bonus up to `250,000` cr, `8 QPS / 12 concurrent`).
- Zero browser fragility: synchronous HTTP requests with `$0` error billing and Fair Empty `$0` protection.

## Read the full article

[Meta Muse X (Twitter) Data API & MCP Setup on XFeedAPI →](https://xfeedapi.com/docs/meta-muse-x-api-mcp-setup)
