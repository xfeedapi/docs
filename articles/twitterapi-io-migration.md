# Fix twitterapi.io 410: 1-Line Swap

Originally published at <https://xfeedapi.com/docs/twitterapi-io-migration> on 2026-12-20 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitterapi-io-migration>

## Summary

`twitterapi.io` permanently discontinued its API service effective December 19, 2026, returning `HTTP 410 Gone` (`service_discontinued`) across `api.twitterapi.io`, documentation pages, and `mcp.twitterapi.io/mcp` after write, login, and DM endpoints went offline on December 17–18. This guide provides the complete 1-line restoration path and interactive Migration Checker for public read-only X workloads.

Replace `https://api.twitterapi.io` with `https://api.xfeedapi.com` (and `https://mcp.twitterapi.io/mcp` with `https://mcp.xfeedapi.com/mcp`) using `X-API-Key: xf_...`. All 37 compatible `/twitter/*` routes across 24 actions preserve JSON envelopes (`status`, `msg`, `tweets`/`data`/`users`/`followers`), both `camelCase` and `snake_case` query parameter aliases, and synchronous execution (legacy `/v1/tasks/:taskId` returns `HTTP 410 Gone`).

Start with `5,000` Free Trial credits (`14` days, `5` search calls/day, no card) or non-expiring PAYG packs from `$10` (`4–25 QPS` / `6–32` concurrent, `6–60` Search RPM, `+10%` first `$25+` bonus up to `250,000 credits`) via Whop (Card/Apple Pay), direct Alipay (CNY), or NOWPayments Crypto (`+5%`), or pay per call accountlessly with `x402` Base USDC. Live V2 Real-Time Monitors & Streams (`stream.xfeedapi.com` SSE/WebSocket, signed webhooks, Discord/Slack/Telegram/Feishu/WeCom at `$0` delivery) cover Author (`$1.44–$2.88/30d`), Profile Watch (`$1.08/30d`), and Follow Watch (`$2.16/30d`), and `/oapi/x_user_stream/*` author monitoring is live while new `/oapi/tweet_filter/add_rule` creation is temporarily closed. The full page also covers shutdown refund paths and the `kaitoeasyapi` Apify notice.

## Key points and data

- 1-line host swap: `api.twitterapi.io` -> `api.xfeedapi.com` (37 synchronous `/twitter/*` routes across 24 read-only actions + free `GET /v1/account`).
- MCP v2 swap: `mcp.twitterapi.io/mcp` -> `mcp.xfeedapi.com/mcp` (**22 active tools**: 1 free `get_account` + 8 billable public X reads + 13 V2 monitor/destination/event/delivery tools; 3 archive tools temporarily unavailable) or `npx -y xfeedapi-mcp@0.1.1`.
- Sticky `xfc2.` cursor pagination, `50%` `X-Cache: HIT` discount, Fair Empty `$0`, and `$0` on `4xx`/`5xx` errors.
- Live V2 real-time delivery: Author Eco/Standard (`$1.44/$2.88`), Profile Watch (`$1.08`), and Follow Watch (`$2.16`) via webhooks, 5 chat channels, and `stream.xfeedapi.com` SSE/WebSocket (`$0` delivery).

## Read the full article

[Fix twitterapi.io 410: 1-Line Swap on XFeedAPI →](https://xfeedapi.com/docs/twitterapi-io-migration)
