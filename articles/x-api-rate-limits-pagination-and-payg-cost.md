# X API Pagination, Rate Limits & PAYG Cost

Originally published at <https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost> on 2026-12-13 by Kai · 中文版: <https://xfeedapi.com/zh/docs/x-api-rate-limits-pagination-and-payg-cost>

## Summary

Multi-page crawls across multi-provider pools fail in predictable ways when cursors drift between backends, callers ignore `429` backoff headers, or a stalled timeline looks identical to a clean end-of-feed. This guide documents XFeedAPI's pagination state machine, `xfc2.` sticky cursor pinning, QPS tier scaling, and exact PAYG credit math, including a standalone offline Node.js 24 replay harness.

Every paginated endpoint returns `pagination_status` (`more`, `exhausted`, or `stalled`), `has_more`, `has_next_page`, and an HMAC-SHA256 sticky `next_cursor` prefixed with `xfc2.` that routes follow-up calls back to the originating pool. Clients continue only when `pagination_status === "more"` and `has_more === true`, exit cleanly on `"exhausted"`, and stop or back off on `"stalled"` (which is never cached). Standard `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` headers govern backoff from `0.2 QPS / 1 concurrent` on Free Trial (`5,000` credits, `14` days, `5` search calls/day including cached hits) up to `25 QPS / 32 concurrent` on the `$250` Volume Pack (`30,000,000` credits with `+20%` tier bonus). Shared uncached search limits allow `1` RPM trial (`burst 1`) and `6/15/24/40/60` RPM across paid tiers (`1/1/2/2/3` concurrent, `1/1/2/2/2` burst; L1 and L2 cache hits bypass the search bucket).

Credits equal `$0.00001` (`$1 = 100,000`, non-expiring), billing `max(minimumCredits, itemCount * unitRate)` with `50%` off (`floor(baseCredits * 0.5)`) on `X-Cache: HIT`, `+10%` First Top-Up Bonus on `$25+` packs (up to `250,000` credits), `+5%` on NOWPayments crypto orders, and `$0` on `429`/errors or Fair Empty pages.

## Key points and data

- Sticky cursors: `xfc2.` HMAC-signed tokens pin multi-page reads to the originating pool; `stalled` responses are never cached.
- Rate-limit tiers: `0.2 QPS / 1` concurrent (Trial) up to `25 QPS / 32` concurrent (`$250` Volume Pack, `$0.1000/1K` effective timeline tweets); shared uncached search RPM is `1` (Trial) and `6/15/24/40/60` (paid tiers, `1/1/2/2/3` concurrent & `1/1/2/2/2` burst).
- Packs (`$1 = 100,000 cr`): Starter `$10` (`1M cr`, `4 QPS / 6 conc`), Builder `$25` (`2.55M cr`, `8 QPS / 12 conc`), Growth `$50` (`5.25M cr`, `12 QPS / 16 conc`), Scale `$100` (`10.8M cr`, `18 QPS / 24 conc`), Volume `$250` (`30M cr`, `+20%`, `25 QPS / 32 conc`).
- Bonuses & safety: `+10%` first top-up bonus on `$25+` packs (cap `250,000 cr`), `+5%` NOWPayments crypto bonus, `$0` on `429` with standard `Retry-After`.

## Read the full article

[X API Pagination, Rate Limits & PAYG Cost on XFeedAPI →](https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost)
