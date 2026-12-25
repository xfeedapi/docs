# XFeedAPI methodology: routing, pagination, caching, and billing

Originally published at <https://xfeedapi.com/about> · 中文版: <https://xfeedapi.com/zh/about> · Maintained by Kai

This document explains how XFeedAPI executes public X (Twitter) read requests, maintains cursor consistency across multi-provider pools, prices credits, settles `x402` USDC calls, and compares public X API pricing benchmarks. The pages on `xfeedapi.com` are canonical; this copy is kept in sync for reference and citation.

## Synchronous execution and adaptive routing

- **Synchronous GET endpoints**: every `/twitter/*` and `/v1/*` route returns a complete JSON envelope in a single HTTP request. Asynchronous task polling (`/v1/tasks/:taskId`) is retired and returns `HTTP 410 Gone` at `0` credits.
- **Multi-provider adaptive routing**: the gateway routes public read actions across multiple independent data pools using exponentially weighted moving average (EWMA) latency and error-rate tracking with automatic circuit breaking.
- **Current release & roadmap**: V1 exposes 37 public read endpoints (profiles, timelines, search, replies, threads, quotes, lists, communities, trends, and Spaces) plus Hosted MCP. Managed real-time Author & Keyword Webhooks and SSE/WebSocket streams are in active V2 development (cached REST polling is live today), and additional capabilities evolve on the roadmap.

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
| Extended account provenance (`user_about`) | 900s | 50% off base credits |

Empty `HTTP 200` responses are capped at a `15s` cache TTL. Pass `fresh=true` (or `fresh=1`) to bypass the cache for a live pull at standard base credit rates (no surcharge). Every response exposes `X-Cache` (`HIT` | `MISS` | `BYPASS`), `X-Cache-Age`, `X-Credits-Used`, `X-Credits-Remaining`, `X-Request-Id`, and `X-RateLimit-*` headers.

## Credit math and Fair Empty `$0` protection

- **Unit value**: `$1.00 = 100,000` non-expiring PAYG credits (`1 credit = $0.00001`).
- **Base credit calculation**: `max(minimumCredits, itemCount * unitRate)` across 8 endpoint tiers (`3` to `60` credits per item; minimums `20` to `100` credits).
- **Zero-cost errors**: `4xx`, `5xx`, `404`, `410`, and `429` responses always charge `0` credits.
- **Fair Empty (`$0`)**: empty `HTTP 200` responses charge `0` credits when paid accounts stay within the first `30` non-search empty calls/day or `<= 20%` of daily live calls (capped at `100`/day; search includes `20` free empty calls/day; Free Trial includes `5`/day). Excess non-search empty polling bills `25` credits (search excess `35` credits).
- **Rate limits**: QPS and concurrency scale by lifetime purchased USD (`0.2 QPS / 1 concurrent` on Free Trial, `4–20 QPS / 6–20 concurrent` across paid packs, search `1 RPM` trial / `6–45 RPM` paid with `1/1/1/2/2/2` concurrent & burst; L1 and L2 cache hits bypass the search bucket, while Free Trial's `5` daily search calls include cached hits; `x402` global Scale pool is paced at `30 RPM / 2 concurrent / burst 1`), with standard `HTTP 429` + `Retry-After` headers.

## Accountless `x402` Base USDC settlement

Unauthenticated `GET` calls to `/twitter/*` or `/v1/*` return `HTTP 402` with a base64 `PAYMENT-REQUIRED` header specifying Base Mainnet USDC (`eip155:8453`) terms (`$0.0020/req` single lookup & metadata, `$0.0060/req` feed/list/batch, `$0.0080/req` search). Retrying with a signed EIP-3009 authorization in `PAYMENT-SIGNATURE` (or `X-PAYMENT` v1) executes the query and settles on-chain **strictly after** a non-empty `HTTP 200` payload is ready, returning a `PAYMENT-RESPONSE` receipt. Errors, timeouts, and empty `200` results settle `$0`.

## Benchmark methodology

Pricing comparisons against `twitterapi.io`, X Official API v2, SocialData, and Apify X Scrapers use verified public pricing pages (`2026-12-07` and `2026-12-14` snapshots) and measure per-1K effective rates, empty `200` charges, `429` `Retry-After` header presence, cache discounts, and protocol support (REST, Streamable HTTP MCP, `x402`).

Last reviewed on xfeedapi.com: 2026-12-25
