# XFeedAPI changelog

User-facing changes to [xfeedapi.com](https://xfeedapi.com) and `api.xfeedapi.com`. Dates are release dates (UTC+8). Infrastructure, admin, and internal changes are left out.

<!-- changelog:start -->
## 2026-12-29
- Synced public docs and OpenAPI 3.1 schema with Round-2 SEO/GEO and V2 accuracy updates: aligned `V2MonitorHealth` (`recentEvents24h`, `droppedStale24h`, `channels`), `V2Destination` (`keyVersion`), `GET /v2/deliveries` `status` filter enum (`pending`, `retry_scheduled`, `in_flight`, `delivered`, `aborted`, `dlq`), and `HTTP 410` `tombstoned` responses (`0` credits, `X-Robots-Tag: noindex`) on single-entity reads (`tweet/detail`, `user/info`, `user/info_by_id`).
- Standardized public copy on active V2 real-time monitor tier names, aligned Official X API pricing references to current Pay-Per-Use rates, and qualified benchmark workload assumptions (`20`-tweet timeline pages, `50`-ID batch lookups, `720h/30d` continuous monitoring).

## 2026-12-28
- Launched V2 Real-Time Monitors & Live Streams on `https://stream.xfeedapi.com/v2/stream` (SSE `Last-Event-ID`) and `wss://stream.xfeedapi.com/v2/ws` (WebSocket `last_seq`, 5s first-frame auth, 60s single-use browser tickets `st_...`), with 15-minute / 200-event bounded replay and `resync_required` → `GET /v2/events` backfill.
- Published active V2 real-time monitor rates funded from unified non-expiring PAYG credits (`$10+` Starter 5 streams, `$25+` Builder+ 20 streams, default `$2.00` V1 reserve adjustable to `$0`, max 5 destinations/monitor, `$0` delivery across signed HTTPS webhooks [Standard Webhooks HMAC], Discord, Slack, Telegram, Feishu, WeCom, SSE, and WebSocket): **Author Eco 60s** `200 cr/hr` (`$1.44/30d`), **Author Standard 15s** `400 cr/hr` (`$2.88/30d`), **Profile Watch 5m** `150 cr/hr` (`$1.08/30d`, 9-field `profile.updated` diff), **Follow Watch 30m** `300 cr/hr` (`$2.16/30d`, `follow.added` page-1 coverage), optional Replies 5m (`+450 cr/hr`, `+$3.24/30d`) and Engagement Velocity (`+75 cr/hr`, `+$0.54/30d`), plus `$0` auto-extracted Solana/EVM addresses, `$CASHTAG`s, and DEX/Polymarket/GitHub/arXiv links.
- Upgraded Hosted Streamable HTTP MCP (`https://mcp.xfeedapi.com/mcp`) to v2 with 25 tool definitions (**22 active**: 1 free `get_account` + 8 billable public X reads + 13 V2 monitor, destination, event, and delivery tools; 3 historical archive tools temporarily unavailable), `confirm_budget_credits` / `X-MCP-Budget-Credits` guardrails, and `dry_run: true` preview on `create_monitor`.
- Published bilingual stream and monitoring guides: [How to Stream X Monitor Events with SSE and WebSocket](https://xfeedapi.com/docs/x-streaming-api-sse-websocket), [Track X Profile Changes and New Outgoing Follows](https://xfeedapi.com/docs/x-profile-follow-monitoring), [X Real-Time Monitoring, Webhooks & Live Streams API](https://xfeedapi.com/docs/x-realtime-monitoring-webhooks), and [Migrate twitterapi.io Webhooks & Filter Rules](https://xfeedapi.com/docs/migrate-twitterapi-io-webhooks) (noting `/oapi/x_user_stream/*` author monitoring is live while new `/oapi/tweet_filter/add_rule` creation is temporarily closed).

## 2026-12-27
- Raised paid throughput and search RPM limits across Builder through Volume tiers at unchanged pack pricing: Starter `$10` `4 QPS / 6 conc` & `6 Search RPM` (`1c`, burst `1`), Builder `$25` `8 QPS / 12 conc` & `15 Search RPM` (`1c`, burst `1`), Growth `$50` `12 QPS / 16 conc` & `24 Search RPM` (`2c`, burst `2`), Scale `$100` `18 QPS / 24 conc` & `40 Search RPM` (`2c`, burst `2`), and Volume `$250` `25 QPS / 32 conc` & `60 Search RPM` (`3c`, burst `2`).
- Extended `user_about` provenance cache TTL to `21600s` (6 hours) and added free `GET /v1/account` (`0 credits`) for API key, balance, and rate-limit inspection.

## 2026-12-25
- Raised paid search RPM limits by `+50%` across all paid tiers at unchanged pricing: Trial `1 RPM / 1 conc / burst 1` (`5` calls/day including cached hits), Starter `$10+` `6 / 1 / 1`, Builder `$25+` `12 / 1 / 1`, Growth `$50+` `18 / 2 / 2`, Scale `$100+` `30 / 2 / 2`, and Volume `$250+` (`30M` credits, `+20%` bonus) `45 / 2 / 2` (~38.9M tweets/mo).
- Bypassed the search bucket entirely on L1 and cross-replica L2 cache hits, switched singleflight searches to synchronous leader-only admission with fetch-scoped concurrency leases, and kept `x402` global search paced at `Scale` (`30 RPM / 2 conc / burst 1`).

## 2026-12-21
- Updated live PAYG pricing (`$0.120/1K` timelines/replies, `$0.100/1K` batch IDs, `$0.250/1K` search, `$0.180/1K` single profiles, `$0.030/1K` batch profiles & followers), pack bonuses (`+2%`–`+12%`, `+10%` first top-up on `$25+` capped at `250,000` credits, `+5%` crypto), QPS/concurrency tiers (`0.2 QPS / 1 concurrent` Trial, `4–20 QPS / 6–20 concurrent` paid), shared per-account search RPM limits (`1`–`10 RPM`), and Fair Empty `$0` thresholds (`20`/day search, `30`/day or `<= 20%` cap `100`/day non-search, `5`/day trial).
- Upgraded `x402` Base Mainnet USDC to 3-tier per-request pricing (`$0.0020` lookup, `$0.0060` feed/batch, `$0.0080` search; `$0` on errors or empty `200`).
- Documented `15s` empty-result cache cap and zero-surcharge `fresh=true` bypass, alongside `twitterapi.io` HTTP 410 migration playbooks and updated OG cards.

## 2026-12-16
- Published canonical X API routes alongside live `x402` Base Mainnet USDC payment requirements (`$0.0020` standard, `$0.0040` search, `$0` on errors and empty results).
- Added an offline Node.js pagination replay example (`exhausted`, `stalled`, `more`) to the pagination and rate-limits guide.
- Updated the bilingual homepage trial CTA to open the prefilled profile Playground and guide empty Playground retries.

## 2026-12-15
- Added `Accept: text/markdown` content negotiation with `Content-Signal` headers on public pages.
- Updated the pagination guide to show how to retry the same cursor page cleanly and distinguish a `stalled` timeline.

## 2026-12-14
- Added AI bot MCP onboarding with copyable starter prompts and 3 bilingual guides: [Meta Muse setup](https://xfeedapi.com/docs/meta-muse-x-api-mcp-setup), [Grok Bot bulk extraction](https://xfeedapi.com/docs/grok-bot-bulk-x-thread-profile-extraction), and [Best X APIs for AI agents](https://xfeedapi.com/docs/best-x-api-for-ai-agents-comparison).
- Documented REST CORS preflight headers and `x402` flows in both authentication guides, and aligned `xfc2.` cursor, 30s cache TTL, and Fair Empty FAQ wording.

## 2026-12-13
- Published 3 bilingual developer guides covering [full X thread, replies, and quotes extraction](https://xfeedapi.com/docs/x-thread-and-replies-extraction), [pagination, rate limits, and PAYG cost math](https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost), and [AI agent X monitoring with Hosted MCP](https://xfeedapi.com/docs/ai-agent-x-monitoring-with-mcp).

## 2026-12-10
- Updated public pricing comparison pages and the [X API Cost Calculator](https://xfeedapi.com/tools/x-api-cost-calculator).

## 2026-12-09
- Published guides for [x402 Base USDC pay-per-request](https://xfeedapi.com/docs/x402), [user profiles and followers ($0.010/1K)](https://xfeedapi.com/docs/user-profile-followers), and [tweet replies and thread context](https://xfeedapi.com/docs/tweet-replies).
- Expanded 7 bilingual documentation guides, added `/x402` convenience redirects, and updated comparison matrices.

## 2026-12-08
- Published bilingual API guides for [advanced search](https://xfeedapi.com/docs/advanced-search), [user timelines](https://xfeedapi.com/docs/user-timeline), [batch tweet lookups](https://xfeedapi.com/docs/batch-tweets), and [Hosted MCP](https://xfeedapi.com/docs/hosted-mcp).
- Added `/twitter/user/mentions` and `/twitter/tweet/quotes` support to the public API catalog.

## 2026-12-07
- Added bilingual `/privacy`, `/terms`, `/brand` (brand kit and verified product facts), `/status` live gateway telemetry, `/.well-known/security.txt`, and cryptocurrency top-up checkout (+2% bonus credits).

## 2026-12-06
- Launched [xfeedapi.com](https://xfeedapi.com) and `api.xfeedapi.com` with 37 synchronous `/twitter/*` and `/v1/*` routes across 24 public X actions, `$1 = 100,000` non-expiring PAYG credits, 5,000 free trial credits, `X-Cache` 50% hit discount, Hosted Streamable HTTP MCP (`https://mcp.xfeedapi.com/mcp`), X API cost calculator, and full English & Simplified Chinese localization.
<!-- changelog:end -->

<!-- synced-through: #0 -->
