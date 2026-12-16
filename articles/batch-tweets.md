# Batch Twitter / X Tweet Lookup API by ID

Originally published at <https://xfeedapi.com/docs/batch-tweets> on 2026-12-08 by Kai · 中文版: <https://xfeedapi.com/zh/docs/batch-tweets>

## Summary

Hydrating individual tweet IDs one request at a time inflates both latency and per-tweet cost whenever pipelines need to enrich quoted posts, parent IDs, or historical watchlists. This guide explains how to use XFeedAPI's batch lookup endpoint, `/twitter/tweets`, to hydrate up to `50` tweets in a single synchronous `GET` call.

Clients supply a comma-separated `tweet_ids` query parameter (aliases `tweetIds`, `ids`) containing up to `50` numeric tweet IDs, plus an optional `fresh` boolean to skip the gateway cache. The gateway returns hydrated tweet objects in `tweets[]`, allowing callers to match records back to their input IDs by `id`. When some requested posts have been deleted, withheld, or made private, the endpoint avoids failing the entire batch and instead reports missing IDs in an optional `unavailable[]` array (`tombstone` or `unavailable` entries).

Batch hydration is XFeedAPI's lowest-cost tweet tier: `6` credits per returned tweet (`$0.060/1K` tweets uncached, `10` credits for a single-tweet lookup), with a `10`-credit minimum on non-empty calls and a `30`-second cache lifetime. Cache hits (`X-Cache: HIT`) automatically cut credit usage in half (`$0.030/1K` tweets), all `4xx`/`5xx`/`429` errors charge `0` credits, and empty `200` responses follow Fair Empty `$0` daily limits. Every response prints `X-Credits-Used` so batch jobs can verify exact per-call billing.

## Key points and data

- Endpoint: `GET https://api.xfeedapi.com/twitter/tweets?tweet_ids=...` (up to `50` IDs per request; aliases `tweetIds`, `ids`).
- Rate: `6` credits per tweet (`$0.060/1K` uncached, `$0.030/1K` cached; `10` credits single-tweet), `10`-credit minimum, `30s` cache TTL.
- Tombstone handling: partial misses appear in optional `unavailable[]` rather than failing the batch.
- Billing protections: `$0` on errors, `50%` off on `X-Cache: HIT`, and Fair Empty `$0` allowances.

## Read the full article

[Batch Twitter / X Tweet Lookup API by ID on XFeedAPI →](https://xfeedapi.com/docs/batch-tweets)
