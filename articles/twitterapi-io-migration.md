# Fix twitterapi.io 410: 1-Line Swap

Originally published at <https://xfeedapi.com/docs/twitterapi-io-migration> on 2026-12-20 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitterapi-io-migration>

## Summary

`twitterapi.io` permanently discontinued its API service effective December 19, 2026, returning `HTTP 410 Gone` (`service_discontinued`) across `api.twitterapi.io`, documentation pages, and `mcp.twitterapi.io/mcp` after write, login, and DM endpoints went offline on December 17–18. This guide provides the complete 1-line restoration path and interactive Migration Checker for public read-only X workloads.

Replace `https://api.twitterapi.io` with `https://api.xfeedapi.com` (and `https://mcp.twitterapi.io/mcp` with `https://mcp.xfeedapi.com/mcp`) using `X-API-Key: xf_...`. All 37 compatible `/twitter/*` routes across 24 actions preserve JSON envelopes (`status`, `msg`, `tweets`/`data`/`users`/`followers`), both `camelCase` and `snake_case` query parameter aliases, and synchronous execution (legacy `/v1/tasks/:taskId` returns `HTTP 410 Gone`).

Start with `5,000` Free Trial credits (`14` days, `5` search calls/day, no card) or non-expiring PAYG packs from `$10` (`+10%` first `$25+` bonus up to `250,000 credits`) via Whop (Card/Apple Pay), direct Alipay (CNY), or NOWPayments Crypto (`+5%`), or pay per call accountlessly with `x402` Base USDC. Managed real-time Author & Keyword Webhooks and SSE/WebSocket streams are in active V2 development (cached REST polling is live today). The full page also covers shutdown refund paths and the `kaitoeasyapi` Apify notice.

## Key points and data

- 1-line host swap: `api.twitterapi.io` -> `api.xfeedapi.com` (37 synchronous `/twitter/*` routes, 24 read-only actions).
- MCP swap: `mcp.twitterapi.io/mcp` -> `mcp.xfeedapi.com/mcp` (`9` tools: free `get_account` + `8` X data tools) or `npx -y xfeedapi-mcp`.
- Sticky `xfc2.` cursor pagination, `50%` `X-Cache: HIT` discount, Fair Empty `$0`, and `$0` on `4xx`/`5xx` errors.
- Monitoring & roadmap: 50%-off cached REST polling is live today; managed real-time Author & Keyword Webhooks and SSE/WebSocket streams are launching in V2.

## Read the full article

[Fix twitterapi.io 410: 1-Line Swap on XFeedAPI →](https://xfeedapi.com/docs/twitterapi-io-migration)
