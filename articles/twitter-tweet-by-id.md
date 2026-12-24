# Get Tweet by ID API Guide

Originally published at <https://xfeedapi.com/docs/twitter-tweet-by-id> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitter-tweet-by-id>

## Summary

Hydrating a specific X (Twitter) post by ID returns full structured metadata—body text, author profile fields, engagement counters, media attachments, and quote or reply references—for analytics dashboards, link previews, archives, and citation verification workflows.

Call `GET https://api.xfeedapi.com/twitter/tweet/detail?tweetId=<id>` with header `X-API-Key: xf_...` to fetch one public tweet synchronously (`20 credits` per call uncached, `$0.200/1K`). Age-aware caching tunes freshness to engagement velocity: posts under `1 hour` old cache for `30 seconds`, `1h–24h` posts cache `5 minutes`, `1d–7d` posts cache `30 minutes`, and posts older than `7 days` cache `6 hours`. Every `X-Cache: HIT` cuts credit usage by `50%` automatically without extra client parameters.

Whenever hydrating `2–50` post IDs from search results, thread trees, or internal databases, switch to `GET /twitter/tweets?tweet_ids=<comma-separated-ids>`. Batch hydration bills `10 credits/tweet` (`$0.100/1K` uncached, `$0.050/1K` cached, minimum `20 cr/call`), halving per-tweet cost and eliminating serial round trips. Deleted or unavailable posts return cleanly with zero error charges (`4xx` and `5xx` responses cost `0 credits`), and both routes run on the general `4–20 QPS` pool.

## Key points and data

- Single tweet: `GET /twitter/tweet/detail?tweetId=<id>` (`20 cr/call`, `$0.200/1K` uncached, `50%` off cached).
- Age-aware cache TTL: `30s` (`<1h`), `5m` (`1h–24h`), `30m` (`1d–7d`), `6h` (`>7d`).
- Batch hydration (`2–50` IDs): `GET /twitter/tweets?tweet_ids=...` cuts cost to `$0.100/1K` (`$0.050/1K` cached).
- Synchronous JSON response with full metrics, media fields, and `$0` charges on `4xx`/`5xx` errors.

## Read the full article

[Get Tweet by ID API Guide on XFeedAPI →](https://xfeedapi.com/docs/twitter-tweet-by-id)
