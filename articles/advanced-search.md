# Twitter / X Advanced Search API

Originally published at <https://xfeedapi.com/docs/advanced-search> on 2026-12-08 by Kai · 中文版: <https://xfeedapi.com/zh/docs/advanced-search>

## Summary

Collecting keyword-filtered posts from X usually breaks in one of two ways: scripts either lock into a proprietary query format that cannot be reused across providers, or they burn paid quota polling quiet windows that return empty arrays. This guide walks through XFeedAPI's `/twitter/tweet/advanced_search` endpoint, showing how to preserve standard X search syntax while controlling credit spend and pagination state.

The endpoint accepts a required `query` string (or alias `q`) alongside optional `queryType` (`Latest` or `Top`, defaulting to `Latest`; alias `product`), `sinceTime` and `untilTime` Unix-second bounds, `pageSize` from `1` to `100` (alias `count`), `cursor`, and `fresh`. Existing clients migrating from `api.twitterapi.io` swap only the base host to `https://api.xfeedapi.com` and pass an `xf_` key in `X-API-Key` or `Authorization: Bearer`. Responses return normalized tweet objects in `tweets[]`, including nested `author` metadata and engagement counters (`likeCount`, `replyCount`, `retweetCount`, `quoteCount`, `bookmarkCount`, `viewCount`), paired with `pagination_status`, `has_more`, and `next_cursor`.

On the billing side, non-empty search responses charge `25` credits per tweet (`$0.250/1K` uncached) with a `100`-credit minimum and a `30`-second gateway cache lifetime (empty `HTTP 200` responses are capped at `15s`). Repeat queries hitting `X-Cache: HIT` pay half the base credits (`$0.125/1K`), passing `fresh=true` bills at the standard uncached rate with no surcharge, `4xx`/`5xx`/`429` errors cost `0` credits, and empty `HTTP 200` pages remain free under daily Fair Empty rules (`5` free empty calls/day and `5` search calls/day including cached hits on Free Trial; first `20` empty search calls/day free on paid packs, then `35` credits/call). Uncached search requests share a per-account RPM limit (`1` RPM trial, `6–60` RPM paid, `1–3` concurrent, burst `1` on Trial/Starter/Builder and `2` on Growth/Scale/Volume; L1 and L2 cache hits bypass the search bucket).

## Key points and data

- Endpoint: `GET https://api.xfeedapi.com/twitter/tweet/advanced_search` (also `/v1/tweet/advanced_search`).
- Rate: `25` credits per tweet (`$0.250/1K` uncached, `$0.125/1K` on `X-Cache: HIT`), `100`-credit minimum for non-empty calls, `30s` cache TTL (`15s` cap on empty `200`s; `fresh=true` has no surcharge).
- Parameters: `query` (required, alias `q`), `queryType` (`Latest` | `Top`, alias `product`), `sinceTime` / `untilTime`, `pageSize` (`1`–`100`, alias `count`), `cursor`, `fresh`.
- Billing & limits: `$0` on `4xx`/`5xx`/`429` errors, Fair Empty `$0` daily protection (paid search: first `20`/day free, then `35` cr/call; trial: `5`/day including cached hits), shared search RPM (`1` RPM trial, `6–60` RPM paid, `1–3` concurrent, burst `1/1/1/2/2/2`, L1/L2 hits bypass search RPM), exact cost printed in `X-Credits-Used`.

## Read the full article

[Twitter / X Advanced Search API on XFeedAPI →](https://xfeedapi.com/docs/advanced-search)
