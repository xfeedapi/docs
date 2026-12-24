# Fix Twitter API 429 Rate Limits

Originally published at <https://xfeedapi.com/docs/twitter-api-429-rate-limit> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitter-api-429-rate-limit>

## Summary

`HTTP 429 Too Many Requests` errors stall scrapers, alerts, and AI agents when callers ignore per-tier throughput ceilings or mix uncached search calls with general timeline polling. This guide explains XFeedAPI's two independent rate-limit pools, response headers, and safe retry rules.

General read-only endpoints (timelines, profiles, batch IDs, followers, lists, trends) run on a spend-based QPS ladder: Free Trial `0.2 QPS` (`1` concurrent), Starter `$10` `4 QPS` (`6` concurrent), Builder `$25` `6 QPS` (`8` concurrent), Growth `$50` `10 QPS` (`12` concurrent), Scale `$100` `15 QPS` (`16` concurrent), and Volume `$250` `20 QPS` (`20` concurrent). Uncached search endpoints (`advanced_search`, `quotes`, `mentions`, `user/search`) share a separate account-wide search bucket: Trial `1 RPM` (`5` calls/day), Starter `4 RPM`, Builder `8 RPM`, Growth `12 RPM`, Scale `20 RPM`, and Volume `30 RPM` (`1–2` concurrent).

Every `429` response deducts `0 credits` and returns `Retry-After`, `X-RateLimit-*`, `X-Search-RateLimit-Limit`, and `X-Search-Concurrency`. Retry `rate_limit_exceeded` strictly after waiting `Retry-After` seconds; stop retrying immediately on `trial_search_quota_exceeded` (resets at UTC midnight). Keeping `fresh=false` lets cache hits serve from the general pool without spending uncached search quota.

## Key points and data

- General pool: Trial `0.2 QPS`, paid cumulative spend tiers `4 / 6 / 10 / 15 / 20 QPS` (up to `20` concurrent).
- Uncached search pool: Trial `1 RPM` (`5`/day), paid tiers `4 / 8 / 12 / 20 / 30 RPM` (`1–2` concurrent).
- Every `HTTP 429` costs `0 credits` and emits `Retry-After`, `X-Search-RateLimit-Limit`, and `X-Search-Concurrency`.
- Keep `fresh=false` so `X-Cache: HIT` reads skip uncached search limits and cut credit cost by `50%`.

## Read the full article

[Fix Twitter API 429 Rate Limits on XFeedAPI →](https://xfeedapi.com/docs/twitter-api-429-rate-limit)
