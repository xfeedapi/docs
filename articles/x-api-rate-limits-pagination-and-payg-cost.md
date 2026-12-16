# X API Pagination, Rate Limits & PAYG Cost

Originally published at <https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost> on 2026-12-13 by Kai · 中文版: <https://xfeedapi.com/zh/docs/x-api-rate-limits-pagination-and-payg-cost>

## Summary

Multi-page crawls across multi-provider pools fail in predictable ways when cursors drift between backends, callers ignore `429` backoff headers, or a stalled timeline looks identical to a clean end-of-feed. This guide documents XFeedAPI's pagination state machine, `xfc2.` sticky cursor pinning, QPS tier scaling, and exact PAYG credit math, including a standalone offline Node.js 24 replay harness.

Every paginated endpoint returns `pagination_status` (`more`, `exhausted`, or `stalled`), `has_more`, `has_next_page`, and an HMAC-SHA256 sticky `next_cursor` prefixed with `xfc2.` that routes follow-up calls back to the originating pool. Clients continue only when `pagination_status === "more"` and `has_more === true`, exit cleanly on `"exhausted"`, and stop or back off on `"stalled"` (which is never cached). Standard `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` headers govern backoff from `0.5 QPS / 2 concurrent` on Free Trial (`5,000` credits, `14` days) up to `25 QPS / 36 concurrent` on the `$500` Volume Pack (`59,000,000` credits with `+18%` tier bonus).

Credits equal `$0.00001` (`$1 = 100,000`, non-expiring), billing `max(minimumCredits, itemCount * unitRate)` with `50%` off (`floor(baseCredits * 0.5)`) on `X-Cache: HIT`, `+20%` First Top-Up Bonus (up to `500,000` credits), `+2%` on crypto orders, and `$0` on `429`/errors or Fair Empty pages.

## Key points and data

- Sticky cursors: `xfc2.` HMAC-signed tokens pin multi-page reads to the originating pool; `stalled` responses are never cached.
- Rate-limit tiers: `0.5 QPS / 2` concurrent (Trial) up to `25 QPS / 36` concurrent (`$500` Volume Pack, `$0.0678/1K` effective feed tweets).
- Packs (`$1 = 100,000 cr`): Starter `$10` (`1M cr`, `5 QPS`), Builder `$25` (`2.575M cr`, `8 QPS`), Growth `$50` (`5.3M cr`, `12 QPS`), Scale `$100` (`11M cr`, `15 QPS`), Volume `$500` (`59M cr`, `25 QPS`).
- Bonuses & safety: `+20%` first top-up bonus (cap `500,000 cr`), `+2%` crypto bonus, `$0` on `429` with standard `Retry-After`.

## Read the full article

[X API Pagination, Rate Limits & PAYG Cost on XFeedAPI →](https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost)
