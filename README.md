> **This is the official XFeedAPI docs and public resources repository.** The XFeedAPI product source is closed and is not published here.

# XFeedAPI: public X (Twitter) data API, 1-line migration, x402 USDC and Hosted MCP

[![Context7](https://img.shields.io/badge/Context7-Indexed-0ea5e9)](https://context7.com/xfeedapi/docs)
[![Glama MCP](https://glama.ai/mcp/servers/xfeedapi/xfeedapi-mcp/badge)](https://glama.ai/mcp/servers/xfeedapi/xfeedapi-mcp)
[![MCPVault](https://img.shields.io/badge/MCPVault-Verified-10b981)](https://mcpvault.io/servers/xfeedapi-mcp)
[![DevHunt](https://img.shields.io/badge/DevHunt-Featured-f97316)](https://devhunt.org/tool/xfeedapi)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

[XFeedAPI](https://xfeedapi.com) is an independent public **X (Twitter) data API** and **Hosted Streamable HTTP MCP** server built for developers and AI agents. Swap only your `base_url` to `https://api.xfeedapi.com` for 1-line drop-in compatibility across 37 synchronous `/twitter/*` and `/v1/*` routes, pay with non-expiring PAYG credits (`$1 = 100,000 credits`), pay `$0` on 4xx/5xx/429 errors and Fair Empty responses, save `50%` on `X-Cache: HIT` reads, or call REST endpoints accountlessly via `x402` Base Mainnet USDC.

## Features

- **1-line `base_url` drop-in compatibility**: swap `api.twitterapi.io` to `https://api.xfeedapi.com` across 37 synchronous route keys and 24 read-only public X actions ([API docs](https://xfeedapi.com/docs)).
- **Non-expiring PAYG credits**: `5,000` free trial credits (14 days, no credit card, `0.2 QPS`, `5` search calls/day) and `$1 = 100,000 credits` packs (`$0.120/1K` timelines/replies, `$0.100/1K` batch IDs, `$0.250/1K` search, `$0.180/1K` single profiles, `$0.030/1K` batch profiles & followers) with `+10%` first top-up bonus on `$25+` packs up to `250,000` credits and `+5%` crypto bonus ([Pricing](https://xfeedapi.com/pricing)).
- **Fair billing & gateway cache**: `$0` on all 4xx/5xx/429 errors, `$0` Fair Empty protection (non-search: up to `30`/day or `<= 20%` daily live calls capped at `100`/day; search: first `20`/day on paid packs; trial: `5`/day), and automatic `50%` discount on `X-Cache: HIT`.
- **Hosted Streamable HTTP MCP**: `https://mcp.xfeedapi.com/mcp` with 9 tools (free `get_account` + 8 read-only X tools) and JSON-RPC batching up to 10 calls/POST for Meta Muse, Grok Bot, OpenClaw, Claude Code, Cursor, and Windsurf ([docs/mcp.md](docs/mcp.md)).
- **Accountless `x402` Base USDC**: call REST routes without an API key via HTTP 402 and signed EIP-3009 USDC (`eip155:8453`, `$0.0020/req` single lookup & metadata, `$0.0060/req` feed/list/batch, `$0.0080/req` search, `$0` settlement on errors or empty results).

## Migrating from twitterapi.io (HTTP 410)

Effective December 19, 2026, `api.twitterapi.io` permanently discontinued service and returns `HTTP 410 Gone` (`service_discontinued`) across all routes.

For **public read-only X data**, update your base URL and API key header:

| Setting | Retired Host | XFeedAPI |
| --- | --- | --- |
| Base URL | `https://api.twitterapi.io` | `https://api.xfeedapi.com` |
| Auth Header | `X-API-Key: <old_key>` | `X-API-Key: xf_...` (or `Authorization: Bearer xf_...`) |
| Hosted MCP | `https://mcp.twitterapi.io/mcp` | `https://mcp.xfeedapi.com/mcp` |

- **37 compatible `/twitter/*` routes** across 24 public read-only actions (tweets, profiles, timelines, replies, threads, quotes, retweeters, search, followers, lists, communities, trends, Spaces).
- **Current release & V2 roadmap:** V1 serves 37 compatible public read-only `/twitter/*` routes across 24 actions and 9 Hosted MCP tools. Managed real-time Author & Keyword Webhooks and SSE/WebSocket streams are in active V2 development (cached REST polling with 50% hit discounts and Fair Empty `$0` is live today).
- **Billing:** Start with **5,000 free trial credits** (14 days, no card, `0.2 QPS`, `5` search calls/day). Non-expiring PAYG packs (`$1 = 100,000 cr`, `4–20 QPS` paid, `+10%` first top-up bonus on `$25+` up to `250,000 cr`) accept **Whop (Card & Apple Pay)**, **direct Alipay (CNY)**, and **NOWPayments Crypto (+5% bonus)**, plus accountless **x402 Base Mainnet USDC** (`$0.0020` lookup / `$0.0060` feed & batch / `$0.0080` search).
- Migration & Comparison Hubs: [Migration Guide](https://xfeedapi.com/docs/twitterapi-io-migration) · [Agent Playbook (`/migrate.md`)](https://xfeedapi.com/migrate.md) · [Compare Alternatives (`/vs`)](https://xfeedapi.com/vs) · [kaitoeasyapi Apify Replacement](https://xfeedapi.com/docs/kaitoeasyapi-apify-alternative) · [n8n, Dify & MCP Guide](https://xfeedapi.com/docs/n8n-dify-twitter-api-migration) · [3-Min Video Walkthrough (YouTube)](https://www.youtube.com/watch?v=qMXXO72cj-8).

## Key pages

| | |
|---|---|
| Homepage | <https://xfeedapi.com> · 中文: <https://xfeedapi.com/zh> |
| API & MCP docs | <https://xfeedapi.com/docs> · [OpenAPI 3.1](https://xfeedapi.com/openapi.json) |
| Pricing & Trial | <https://xfeedapi.com/pricing> |
| X API cost calculator | <https://xfeedapi.com/tools/x-api-cost-calculator> |
| Live API status | <https://xfeedapi.com/status> |
| About & methodology | <https://xfeedapi.com/about> · [copy in this repo](docs/methodology.md) |
| Brand & press kit | <https://xfeedapi.com/brand> |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |
| llms.txt / llms-full.txt | <https://xfeedapi.com/llms.txt> · <https://xfeedapi.com/llms-full.txt> |
| MCP discovery | <https://xfeedapi.com/.well-known/mcp.json> · <https://xfeedapi.com/.well-known/mcp/server-card.json> |

## Docs in this repo

- [Methodology](docs/methodology.md): adaptive routing, sticky `xfc2.` cursor pinning, cache discounts, Fair Empty $0 rules, and benchmark snapshots
- [Data sources and attribution](docs/data-sources-and-attribution.md): public X entities covered, normalization guarantees, benchmark citations, and what XFeedAPI does not publish
- [API usage examples](docs/api.md): authentication, curl snippets across endpoints, response headers, error codes, and `x402` flow
- [MCP setup](docs/mcp.md): 9 built-in tools (free `get_account` + 8 read-only X tools), JSON-RPC batching, and configs for Claude Code, Cursor, Claude Desktop, Windsurf, OpenClaw, Meta Muse, and Grok Bot

## Articles

Summaries of XFeedAPI guides, each linking to the full canonical article on [xfeedapi.com](https://xfeedapi.com/docs). By Kai.

<!-- articles:start -->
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

**XFeedAPI 是面向开发者与 AI Agent 的低成本 X (Twitter) 公开数据 API 与托管 MCP 服务。** 只需将请求域名替换为 `https://api.xfeedapi.com` 即可兼容 37 条同步 `/twitter/*` 与 `/v1/*` 路由，支持永不过期的按量计费积分（`$1 = 100,000 credits`）、报错与合规空结果 `$0` 计费、网关缓存命中自动半价，以及免注册的 `x402` Base USDC 按次结算。

- 官网：<https://xfeedapi.com/zh>
- API 与 MCP 文档：<https://xfeedapi.com/zh/docs>
- 定价与免费试用：<https://xfeedapi.com/zh/pricing>
- 成本计算器：<https://xfeedapi.com/zh/tools/x-api-cost-calculator>

## License

Text in this repository is licensed under [CC BY 4.0](LICENSE); please link back to the original page on xfeedapi.com. Code snippets may be copied freely. The XFeedAPI product and its source code are not covered by this license.
