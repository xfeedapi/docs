# XFeedAPI methodology: routing, pagination, caching, and billing

Originally published at <https://xfeedapi.com/about> · 中文版: <https://xfeedapi.com/zh/about> · Maintained by Kai

This document explains how XFeedAPI executes public X (Twitter) read requests, maintains cursor consistency across multi-provider pools, prices credits, settles `x402` USDC calls, and compares public X API pricing benchmarks. The pages on `xfeedapi.com` are canonical; this copy is kept in sync for reference and citation.

## Synchronous execution and adaptive routing

- **Synchronous GET endpoints**: every `/twitter/*` and `/v1/*` route returns a complete JSON envelope in a single HTTP request. Asynchronous task polling (`/v1/tasks/:taskId`) is retired and returns `HTTP 410 Gone` at `0` credits.
- **Multi-provider adaptive routing**: the gateway routes public read actions across multiple independent data sources using exponentially weighted moving average (EWMA) latency and error-rate tracking with automatic circuit breaking.
- **Current release**: V1 exposes 37 synchronous public read endpoints (`/twitter/*` and `/v1/*`) across 24 actions plus free `GET /v1/account`. Hosted MCP v2 (`https://mcp.xfeedapi.com/mcp`) defines 25 tools (22 active + 3 temporarily unavailable archive tools). V2 Real-Time Monitors & Live Streams (`https://stream.xfeedapi.com`) are live for Author (`eco` 60s, `standard` 15s), Profile Watch (`profile_watch` 5m), and Follow Watch (`follow_30m` 30m) with `$0` delivery across signed webhooks, 5 chat channels, SSE, and WebSocket; new keyword filter rule creation (`keyword_eco` / `POST /oapi/tweet_filter/add_rule`) is temporarily closed while `/oapi/x_user_stream/*` author monitoring is live.

## Sticky cursor pinning (`xfc2.`) and pagination states

Raw pagination cursors from one data source cannot be decoded by another. To keep multi-page scans reliable:

1. XFeedAPI wraps returned cursors in an HMAC-SHA256 sticky envelope prefixed with `xfc2.` so follow-up requests with `cursor=next_cursor` route back to the originating pool.
2. Every paginated response includes four normalized fields: `pagination_status` (`more` | `exhausted` | `stalled`), `has_more`, `has_next_page`, and `next_cursor`.
3. When a route echoes the previous cursor or stalls, the gateway sets `pagination_status: "stalled"`, `has_more: false`, and excludes that response from cache (`X-Cache: BYPASS`).
4. Batch tweet lookups (`/twitter/tweets`, up to 50 IDs) report withheld or deleted posts in an optional `unavailable[]` array with `entity: "tweet"` and `kind: "tombstone" | "unavailable"` without failing the batch.

## Gateway caching and 50% hit discount

| Endpoint family | Cache TTL | Credit discount on `X-Cache: HIT` |
|---|---|---|
| Tweet timelines, replies, thread context | 20s–30s | 50% off base credits (`floor(baseCredits * 0.5)`) |
| Batch tweets, search, quotes | 30s | 50% off base credits |
| Relationship lists, trends, Spaces | 300s | 50% off base credits |
| User profiles & batch profiles | 600s | 50% off base credits |
| Extended account provenance (`user_about`) | 21600s (6h) | 50% off base credits |

Empty `HTTP 200` responses are capped at a `15s` cache TTL. Pass `fresh=true` (or `fresh=1`) to bypass the cache for a live pull at standard base credit rates (no surcharge). Every response exposes `X-Cache` (`HIT` | `MISS` | `BYPASS`), `X-Cache-Age`, `X-Credits-Used`, `X-Credits-Remaining`, `X-Request-Id`, and `X-RateLimit-*` headers.

## Credit math and Fair Empty `$0` protection

- **Unit value**: `$1.00 = 100,000` non-expiring PAYG credits (`1 credit = $0.00001`).
- **Base credit calculation**: `max(minimumCredits, itemCount * unitRate)` across 8 endpoint tiers (`3` to `60` credits per item; minimums `20` to `100` credits).
- **Zero-cost errors**: `4xx`, `5xx`, `404`, `410`, and `429` responses always charge `0` credits.
- **Fair Empty (`$0`)**: empty `HTTP 200` responses charge `0` credits when paid accounts stay within the first `30` non-search empty calls/day or `<= 20%` of daily live calls (capped at `100`/day; search includes `20` free empty calls/day; Free Trial includes `5`/day). Excess non-search empty polling bills `25` credits (search excess `35` credits).
- **Rate limits**: QPS and concurrency scale by lifetime purchased USD (`0.2 QPS / 1 concurrent` on Free Trial, `4–25 QPS / 6–32 concurrent` across paid packs: Starter `$10` `4/6`, Builder `$25` `8/12`, Growth `$50` `12/16`, Scale `$100` `18/24`, Volume `$250` `25/32`; uncached search `1 RPM / 1 conc / burst 1` on Trial with `5` daily calls including cached hits, and `6/15/24/40/60 RPM` across paid packs with `1/1/2/2/3` concurrent and `1/1/2/2/2` burst; L1 and L2 cache hits bypass the search bucket; `x402` global search pool is paced at `30 RPM / 2 concurrent / burst 1`), with standard `HTTP 429` + `Retry-After` headers.

## V2 Real-Time Monitors, Tariffs & Bounded Stream Replay

- **Unified PAYG wallet & eligibility**: V2 monitors draw from the same non-expiring credit balance (`$1 = 100,000 cr`). Paid V2 requires `$10+` cumulative purchases (`$10+` Starter allows `5` concurrent streams; `$25+` Builder+ unlocks `20` concurrent streams), with a default `$2.00` V1 balance reserve (adjustable to `$0`) and up to `5` push destinations per monitor.
- **Active V2 real-time monitor hourly/30-day rates (`$0` delivery across all channels)**:
  - **Author Eco (`eco`, 60s)**: `200 cr/hr` (`$1.44/30d`) — `tweet.created` default, opt-in `tweet.edited`, `$0` Solana/EVM/cashtag/link extraction.
  - **Author Standard (`standard`, 15s)**: `400 cr/hr` (`$2.88/30d`) — 15s author monitoring + `$0` built-in signals.
  - **Profile Watch (`profile_watch`, 5m)**: `150 cr/hr` (`$1.08/30d`) — 9-field `profile.updated` diff.
  - **Follow Watch (`follow_30m`, 30m)**: `300 cr/hr` (`$2.16/30d`) — `follow.added` page-1 outgoing follow coverage (rapid bursts between 30m cycles may be missed).
  - **Optional add-ons (paid author monitors)**: Replies 5m (`+450 cr/hr`, `+$3.24/30d`) and Engagement Velocity (`+75 cr/hr`, `+$0.54/30d`).
- **Delivery & bounded replay**: Push channels include signed HTTPS webhooks (Standard Webhooks HMAC; compat webhooks carry isolated read-only `whv_` tokens), Discord, Slack, Telegram, Feishu, and WeCom. Live streams run on `https://stream.xfeedapi.com/v2/stream` (SSE `Last-Event-ID`) and `wss://stream.xfeedapi.com/v2/ws` (WebSocket `last_seq`, 5s first-frame auth, 60s single-use browser tickets `st_...`). Automatic replay covers up to `200` matching events within `15 minutes`; when a cursor falls outside that window, the stream emits `resync_required` so clients backfill cleanly from `GET https://api.xfeedapi.com/v2/events`.
- **Availability boundaries**: New keyword filter rule creation (`keyword_eco` / `POST /oapi/tweet_filter/add_rule`) is temporarily closed (existing legacy rules remain readable, pausable, and deletable; `/oapi/x_user_stream/*` author monitoring is live). Historical archive access (`/v2/archive/*`) is temporarily unavailable.

## Accountless `x402` Base USDC settlement

Unauthenticated `GET` calls to `/twitter/*` or `/v1/*` return `HTTP 402` with a base64 `PAYMENT-REQUIRED` header specifying Base Mainnet USDC (`eip155:8453`) terms (`$0.0020/req` single lookup & metadata, `$0.0060/req` feed/list/batch, `$0.0080/req` search). Retrying with a signed EIP-3009 authorization in `PAYMENT-SIGNATURE` (or `X-PAYMENT` v1) executes the query and settles on-chain **strictly after** a non-empty `HTTP 200` payload is ready, returning a `PAYMENT-RESPONSE` receipt. Errors, timeouts, and empty `200` results settle `$0`.

## Benchmark methodology

Pricing comparisons against `twitterapi.io`, X Official API v2, SocialData, and Apify X Scrapers use verified public pricing pages (`2026-12-07` and `2026-12-14` snapshots) modeled per workload (`20`-tweet timeline pages, `50`-ID batch tweet lookups, and `720h/30d` continuous monitoring), measuring per-1K effective rates, empty `200` charges, `429` `Retry-After` header presence, cache discounts, and protocol support (REST, Streamable HTTP MCP, `x402`).

Last reviewed on xfeedapi.com: 2026-12-29
