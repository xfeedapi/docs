> **This is the official XFeedAPI docs and public resources repository.** The XFeedAPI product source is closed and is not published here.

# XFeedAPI: public X (Twitter) data API, Real-Time Streams, 1-line migration, x402 USDC and Hosted MCP v2

[![Context7](https://img.shields.io/badge/Context7-Indexed-0ea5e9)](https://context7.com/xfeedapi/docs)
[![Glama MCP](https://glama.ai/mcp/servers/xfeedapi/xfeedapi-mcp/badge)](https://glama.ai/mcp/servers/xfeedapi/xfeedapi-mcp)
[![MCPVault](https://img.shields.io/badge/MCPVault-Verified-10b981)](https://mcpvault.io/servers/xfeedapi-mcp)
[![DevHunt](https://img.shields.io/badge/DevHunt-Featured-f97316)](https://devhunt.org/tool/xfeedapi)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

[XFeedAPI](https://xfeedapi.com) is an independent public **X (Twitter) data API**, **V2 Real-Time Monitoring & Streaming platform**, and **Hosted Streamable HTTP MCP v2** server built for developers and AI agents. Swap only your `base_url` to `https://api.xfeedapi.com` for 1-line drop-in compatibility across 37 synchronous `/twitter/*` and `/v1/*` routes (plus free `GET /v1/account`), run live V2 Author, Profile, and Follow monitors with `$0` delivery over webhooks, chat channels, SSE, and WebSocket (`stream.xfeedapi.com`), pay with unified non-expiring PAYG credits (`$1 = 100,000 credits`), pay `$0` on 4xx/5xx/429 errors and Fair Empty responses, save `50%` on `X-Cache: HIT` reads, or call REST endpoints accountlessly via `x402` Base Mainnet USDC.

## Features

- **1-line `base_url` drop-in compatibility**: swap `api.twitterapi.io` to `https://api.xfeedapi.com` across 37 synchronous route keys and 24 read-only public X actions plus free `GET /v1/account` (`0 cr`) ([API docs](https://xfeedapi.com/docs)).
- **Non-expiring PAYG credits**: `5,000` free trial credits (14 days, no credit card, `0.2 QPS`, `1 RPM` / `5` search calls/day) and `$1 = 100,000 credits` packs (`$0.120/1K` timelines/replies, `$0.100/1K` batch IDs, `$0.250/1K` search, `$0.180/1K` single profiles, `$0.030/1K` batch profiles & followers; paid `4–25 QPS` / `6–32` concurrent and `6–60` Search RPM) with `+10%` first top-up bonus on `$25+` packs up to `250,000` credits and `+5%` crypto bonus ([Pricing](https://xfeedapi.com/pricing)).
- **Fair billing & gateway cache**: `$0` on all 4xx/5xx/429 errors, `$0` Fair Empty protection (non-search: up to `30`/day or `<= 20%` daily live calls capped at `100`/day; search: first `20`/day on paid packs; trial: `5`/day), and automatic `50%` discount on `X-Cache: HIT`.
- **V2 Real-Time Monitors & Live Streams (`https://stream.xfeedapi.com`)**: unified non-expiring PAYG credits (`$10+` Starter 5 streams, `$25+` Builder+ 20 streams, default `$2.00` V1 reserve adjustable to `$0`, max 5 destinations/monitor, `$0` delivery across signed HTTPS webhooks [Standard Webhooks HMAC], Discord, Slack, Telegram, Feishu, WeCom, SSE `/v2/stream` `Last-Event-ID`, and WebSocket `/v2/ws` `last_seq` with 5s first-frame auth & 60s single-use browser tickets, 15m/200-event bounded replay + `resync_required` → `GET /v2/events`). Active V2 real-time monitor tiers: Author Eco 60s `200 cr/hr` (`$1.44/30d`), Author Standard 15s `400 cr/hr` (`$2.88/30d`), Profile Watch 5m `150 cr/hr` (`$1.08/30d`, 9-field diff), Follow Watch 30m `300 cr/hr` (`$2.16/30d`, `follow.added` page-1 coverage), optional Replies 5m (`+$3.24/30d`) and Velocity (`+$0.54/30d`), plus `$0` auto-extracted Solana/EVM addresses, `$CASHTAG`s, and DEX/Polymarket/GitHub/arXiv links. New keyword filter rule creation (`keyword_eco` / `POST /oapi/tweet_filter/add_rule`) is temporarily closed while `/oapi/x_user_stream/*` author monitoring is live.
- **Hosted Streamable HTTP MCP v2**: `https://mcp.xfeedapi.com/mcp` with 25 tool definitions (**22 active**: 1 free `get_account` + 8 billable public X reads + 13 V2 monitor, destination, event, and delivery tools; 3 historical archive tools temporarily unavailable), `confirm_budget_credits` / `X-MCP-Budget-Credits` guardrails, `dry_run` preview, and JSON-RPC batching up to 10 calls/POST ([docs/mcp.md](docs/mcp.md)).
- **Accountless `x402` Base USDC**: call REST routes without an API key via HTTP 402 and signed EIP-3009 USDC (`eip155:8453`, `$0.0020/req` single lookup & metadata, `$0.0060/req` feed/list/batch, `$0.0080/req` search, `$0` settlement on errors or empty results).

## Migrating from twitterapi.io (HTTP 410)

Effective December 19, 2026, `api.twitterapi.io` permanently discontinued service and returns `HTTP 410 Gone` (`service_discontinued`) across all routes.

For **public read-only X data**, update your base URL and API key header:

| Setting | Retired Host | XFeedAPI |
| --- | --- | --- |
| Base URL | `https://api.twitterapi.io` | `https://api.xfeedapi.com` |
| Auth Header | `X-API-Key: <old_key>` | `X-API-Key: xf_...` (or `Authorization: Bearer xf_...`) |
| Hosted MCP | `https://mcp.twitterapi.io/mcp` | `https://mcp.xfeedapi.com/mcp` |
| Live Streams (SSE / WS) | `wss://ws.twitterapi.io/...` | `https://stream.xfeedapi.com/v2/stream` & `wss://stream.xfeedapi.com/v2/ws` |

- **37 compatible `/twitter/*` routes** across 24 public read-only actions plus free `GET /v1/account` (tweets, profiles, timelines, replies, threads, quotes, retweeters, search, followers, lists, communities, trends, Spaces).
- **Live V1 + V2 release:** V1 serves 37 compatible public read-only `/twitter/*` routes across 24 actions; Hosted MCP v2 serves **22 active tools** (1 free `get_account` + 8 billable public X reads + 13 V2 monitor/destination/event/delivery tools; 3 archive tools temporarily unavailable); V2 Real-Time Monitors & Streams (`stream.xfeedapi.com`, signed webhooks, Discord/Slack/Telegram/Feishu/WeCom at `$0` delivery) are live for Author Eco/Standard (`$1.44`/`$2.88`), Profile Watch (`$1.08`), and Follow Watch (`$2.16`). `/oapi/x_user_stream/*` author monitoring is live while new `/oapi/tweet_filter/add_rule` creation is temporarily closed.
- **Billing:** Start with **5,000 free trial credits** (14 days, no card, `0.2 QPS`, `1 RPM` / `5` search calls/day). Non-expiring PAYG packs (`$1 = 100,000 cr`, paid `4–25 QPS` / `6–32` concurrent and `6–60` Search RPM, `+10%` first top-up bonus on `$25+` up to `250,000 cr`) accept **Whop (Card & Apple Pay)**, **direct Alipay (CNY)**, and **NOWPayments Crypto (+5% bonus)**, plus accountless **x402 Base Mainnet USDC** (`$0.0020` lookup / `$0.0060` feed & batch / `$0.0080` search).
- Migration & Stream Hubs: [Migration Guide](https://xfeedapi.com/docs/twitterapi-io-migration) · [Webhook Migration](https://xfeedapi.com/docs/migrate-twitterapi-io-webhooks) · [Real-Time Monitoring & Webhooks](https://xfeedapi.com/docs/x-realtime-monitoring-webhooks) · [SSE & WebSocket Streaming](https://xfeedapi.com/docs/x-streaming-api-sse-websocket) · [Profile & Follow Monitoring](https://xfeedapi.com/docs/x-profile-follow-monitoring) · [Agent Playbook (`/migrate.md`)](https://xfeedapi.com/migrate.md) · [Compare Alternatives (`/vs`)](https://xfeedapi.com/vs) · [kaitoeasyapi Apify Replacement](https://xfeedapi.com/docs/kaitoeasyapi-apify-alternative) · [n8n, Dify & MCP Guide](https://xfeedapi.com/docs/n8n-dify-twitter-api-migration) · [3-Min Video Walkthrough (YouTube)](https://www.youtube.com/watch?v=qMXXO72cj-8).

## Key pages

| | |
|---|---|
| Homepage | <https://xfeedapi.com> · 中文: <https://xfeedapi.com/zh> |
| API & MCP docs | <https://xfeedapi.com/docs> · [OpenAPI 3.1](https://xfeedapi.com/openapi.json) |
| Pricing & Trial | <https://xfeedapi.com/pricing> |
| X API & monitoring cost calculators | <https://xfeedapi.com/tools/x-api-cost-calculator> · <https://xfeedapi.com/tools/monitoring-cost-calculator> |
| Live API status | <https://xfeedapi.com/status> |
| About & methodology | <https://xfeedapi.com/about> · [copy in this repo](docs/methodology.md) |
| Brand & press kit | <https://xfeedapi.com/brand> |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |
| llms.txt / llms-full.txt | <https://xfeedapi.com/llms.txt> · <https://xfeedapi.com/llms-full.txt> |
| MCP discovery | <https://xfeedapi.com/.well-known/mcp.json> · <https://xfeedapi.com/.well-known/mcp/server-card.json> |

## Docs in this repo

- [Methodology](docs/methodology.md): adaptive routing, sticky `xfc2.` cursor pinning, cache discounts, Fair Empty $0 rules, V2 real-time monitor tariffs, bounded 15m/200-event replay, and benchmark snapshots
- [Data sources and attribution](docs/data-sources-and-attribution.md): public X entities covered, V2 monitor events & `$0` built-in signals, normalization guarantees, and benchmark citations
- [API usage examples](docs/api.md): authentication, `GET /v1/account`, V1 REST curl snippets, V2 monitor control plane, `stream.xfeedapi.com` SSE/WebSocket streaming, `/oapi/x_user_stream/*` compat routes, response headers, error codes, and `x402` flow
- [MCP setup](docs/mcp.md): Hosted MCP v2 (**22 active tools**: 1 free `get_account` + 8 billable public X reads + 13 V2 monitor/destination/event/delivery tools; 3 archive tools temporarily unavailable), budget confirmation (`confirm_budget_credits`), `dry_run` preview, JSON-RPC batching, and client configs

## Articles

Summaries of XFeedAPI guides, each linking to the full canonical article on [xfeedapi.com](https://xfeedapi.com/docs). By Kai.

<!-- articles:start -->
- [Track X Profile Changes and New Outgoing Follows](articles/x-profile-follow-monitoring.md) · 2026-12-28 · [original](https://xfeedapi.com/docs/x-profile-follow-monitoring)
- [How to Stream X Monitor Events with SSE and WebSocket](articles/x-streaming-api-sse-websocket.md) · 2026-12-28 · [original](https://xfeedapi.com/docs/x-streaming-api-sse-websocket)
- [X (Twitter) Real-Time Monitoring, Webhooks & Live Streams API](articles/x-realtime-monitoring-webhooks.md) · 2026-12-26 · [original](https://xfeedapi.com/docs/x-realtime-monitoring-webhooks)
- [Migrate twitterapi.io Webhooks & Filter Rules to XFeedAPI V2](articles/migrate-twitterapi-io-webhooks.md) · 2026-12-25 · [original](https://xfeedapi.com/docs/migrate-twitterapi-io-webhooks)
- [Dify Twitter Agent Plugin Guide](articles/dify-twitter-agent.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/dify-twitter-agent)
- [n8n Twitter Search Workflow Guide](articles/n8n-twitter-search.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/n8n-twitter-search)
- [Fix Twitter API 429 Rate Limits](articles/twitter-api-429-rate-limit.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/twitter-api-429-rate-limit)
- [X (Twitter) API Pricing Guide 2026](articles/twitter-api-pricing.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/twitter-api-pricing)
- [Twitter Brand Monitoring API](articles/twitter-brand-monitoring.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/twitter-brand-monitoring)
- [X / Twitter Spaces API Guide](articles/twitter-spaces-api.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/twitter-spaces-api)
- [Get Tweet by ID API Guide](articles/twitter-tweet-by-id.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/twitter-tweet-by-id)
- [Twitter User Search API Guide](articles/twitter-user-search.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/twitter-user-search)
- [Twitter Verified Followers API](articles/twitter-verified-followers.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/twitter-verified-followers)
- [X (Twitter) API Error Codes Reference](articles/x-api-error-codes.md) · 2026-12-23 · [original](https://xfeedapi.com/docs/x-api-error-codes)
- [X Lists & Communities Timeline API](articles/lists-communities.md) · 2026-12-22 · [original](https://xfeedapi.com/docs/lists-communities)
- [Twitter Mentions & Quote Tweets API](articles/mentions-quotes.md) · 2026-12-22 · [original](https://xfeedapi.com/docs/mentions-quotes)
- [X (Twitter) Trends API by Category Tab](articles/trends.md) · 2026-12-22 · [original](https://xfeedapi.com/docs/trends)
- [kaitoeasyapi 410 Alternative: Apify & REST API](articles/kaitoeasyapi-apify-alternative.md) · 2026-12-21 · [original](https://xfeedapi.com/docs/kaitoeasyapi-apify-alternative)
- [n8n & Dify Twitter API: Fix twitterapi.io 410](articles/n8n-dify-twitter-api-migration.md) · 2026-12-21 · [original](https://xfeedapi.com/docs/n8n-dify-twitter-api-migration)
- [6 twitterapi.io Alternatives (2026)](articles/twitterapi-alternatives.md) · 2026-12-21 · [original](https://xfeedapi.com/docs/twitterapi-alternatives)
- [twitterapi.io Shutdown & Refunds](articles/twitterapi-io-shutdown.md) · 2026-12-21 · [original](https://xfeedapi.com/docs/twitterapi-io-shutdown)
- [twitterapi.io Webhook & Monitoring Alternative](articles/twitterapi-webhook-polling-alternative.md) · 2026-12-21 · [original](https://xfeedapi.com/docs/twitterapi-webhook-polling-alternative)
- [Fix twitterapi.io 410: 1-Line Swap](articles/twitterapi-io-migration.md) · 2026-12-20 · [original](https://xfeedapi.com/docs/twitterapi-io-migration)
- [Meta Muse X (Twitter) Data API & MCP Setup](articles/meta-muse-x-api-mcp-setup.md) · 2026-12-14 · [original](https://xfeedapi.com/docs/meta-muse-x-api-mcp-setup)
- [Grok Bot Bulk X (Twitter) Thread & Profile API](articles/grok-bot-bulk-x-thread-profile-extraction.md) · 2026-12-14 · [original](https://xfeedapi.com/docs/grok-bot-bulk-x-thread-profile-extraction)
- [Best X (Twitter) Data APIs for AI Agents](articles/best-x-api-for-ai-agents-comparison.md) · 2026-12-14 · [original](https://xfeedapi.com/docs/best-x-api-for-ai-agents-comparison)
- [Extract X Threads, Replies & Quotes API](articles/x-thread-and-replies-extraction.md) · 2026-12-13 · [original](https://xfeedapi.com/docs/x-thread-and-replies-extraction)
- [X API Pagination, Rate Limits & PAYG Cost](articles/x-api-rate-limits-pagination-and-payg-cost.md) · 2026-12-13 · [original](https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost)
- [AI Agent X Monitoring with Hosted MCP](articles/ai-agent-x-monitoring-with-mcp.md) · 2026-12-13 · [original](https://xfeedapi.com/docs/ai-agent-x-monitoring-with-mcp)
- [x402 Twitter / X API — Base USDC Pay-Per-Request](articles/x402.md) · 2026-12-09 · [original](https://xfeedapi.com/docs/x402)
- [Twitter User Profile & Followers API ($0.030/1K)](articles/user-profile-followers.md) · 2026-12-09 · [original](https://xfeedapi.com/docs/user-profile-followers)
- [Twitter Replies & Thread Context API](articles/tweet-replies.md) · 2026-12-09 · [original](https://xfeedapi.com/docs/tweet-replies)
- [Twitter / X Advanced Search API](articles/advanced-search.md) · 2026-12-08 · [original](https://xfeedapi.com/docs/advanced-search)
- [Twitter / X User Timeline & Tweets API](articles/user-timeline.md) · 2026-12-08 · [original](https://xfeedapi.com/docs/user-timeline)
- [Batch Twitter / X Tweet Lookup API by ID](articles/batch-tweets.md) · 2026-12-08 · [original](https://xfeedapi.com/docs/batch-tweets)
- [X (Twitter) MCP Server for AI Bots & Agents](articles/hosted-mcp.md) · 2026-12-08 · [original](https://xfeedapi.com/docs/hosted-mcp)
<!-- articles:end -->

## 中文

**XFeedAPI 是面向开发者与 AI Agent 的低成本 X (Twitter) 公开数据 API、V2 实时监控流与托管 MCP v2 服务。** 只需将请求域名替换为 `https://api.xfeedapi.com` 即可兼容 37 条同步 `/twitter/*` 与 `/v1/*` 路由（加免费 `GET /v1/account`），在 `stream.xfeedapi.com` 接入 SSE/WebSocket 与签名 Webhook 实时监控（作者 60s `$1.44/30d`、作者 15s `$2.88/30d`、主页变更 5m `$1.08/30d`、新增关注 30m `$2.16/30d`，`$0` 投递费），使用永不过期的统一按量积分（`$1 = 100,000 credits`）、报错与合规空结果 `$0` 计费、网关缓存命中自动半价，以及免注册的 `x402` Base USDC 按次结算。

- 官网：<https://xfeedapi.com/zh>
- API 与 MCP 文档：<https://xfeedapi.com/zh/docs>
- 定价与免费试用：<https://xfeedapi.com/zh/pricing>
- 成本计算器：<https://xfeedapi.com/zh/tools/x-api-cost-calculator>

## License

Text in this repository is licensed under [CC BY 4.0](LICENSE); please link back to the original page on xfeedapi.com. Code snippets may be copied freely. The XFeedAPI product and its source code are not covered by this license.
