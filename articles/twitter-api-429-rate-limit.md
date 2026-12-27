# Fix Twitter API 429 Rate Limits

Originally published at <https://xfeedapi.com/docs/twitter-api-429-rate-limit> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitter-api-429-rate-limit>

## Summary

`HTTP 429 Too Many Requests` errors stall scrapers, alerts, and AI agents when callers ignore per-tier throughput ceilings or mix uncached search calls with general timeline polling. This guide explains XFeedAPI's two independent rate-limit pools, response headers, and safe retry rules.

General read-only endpoints (timelines, profiles, batch IDs, followers, lists, trends) run on a spend-based QPS ladder: Free Trial `0.2 QPS` (`1` concurrent), Starter `$10` `4 QPS` (`6` concurrent), Builder `$25` `8 QPS` (`12` concurrent), Growth `$50` `12 QPS` (`16` concurrent), Scale `$100` `18 QPS` (`24` concurrent), and Volume `$250` `25 QPS` (`32` concurrent). Uncached search endpoints (`advanced_search`, `quotes`, `mentions`, `user/search`) share a separate account-wide search bucket: Trial `1 RPM / 1 conc / burst 1` (`5` calls/day including cached hits), Starter `6 RPM / 1 conc / burst 1`, Builder `15 RPM / 1 conc / burst 1`, Growth `24 RPM / 2 conc / burst 2`, Scale `40 RPM / 2 conc / burst 2`, and Volume `60 RPM / 3 conc / burst 2`.

Every `429` response deducts `0 credits` and returns `Retry-After`. Account and search rate-limit `429`s include `X-RateLimit-*` headers; admitted searches and bucket-enforced search `429`s include `X-Search-RateLimit-Limit` (requests/second) and `X-Search-Concurrency`, while early Trial daily-quota `429`s return `Retry-After` without bucket headers. Retry `rate_limit_exceeded` strictly after waiting `Retry-After` seconds; stop retrying immediately on `trial_search_quota_exceeded` (resets at UTC midnight). Keeping `fresh=false` lets L1 and L2 cache hits serve from the general pool without spending search RPM.

## Key points and data

- General pool: Trial `0.2 QPS`, paid cumulative spend tiers `4 / 8 / 12 / 18 / 25 QPS` (up to `32` concurrent).
- Uncached search pool: Trial `1 RPM / 1 conc / burst 1` (`5`/day including cached hits), paid tiers `6 / 15 / 24 / 40 / 60 RPM` (`1/1/2/2/3` concurrent, `1/1/2/2/2` burst).
- Every `HTTP 429` costs `0 credits` and emits `Retry-After`; bucket-enforced search `429`s also emit `X-RateLimit-*`, `X-Search-RateLimit-Limit`, and `X-Search-Concurrency`.
- Keep `fresh=false` so L1 and L2 `X-Cache: HIT` reads skip search RPM and cut credit cost by `50%`.

## Read the full article

[Fix Twitter API 429 Rate Limits on XFeedAPI →](https://xfeedapi.com/docs/twitter-api-429-rate-limit)
