# X Verified Followers API Guide

Originally published at <https://xfeedapi.com/docs/twitter-verified-followers> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitter-verified-followers>

## Summary

Filtering an account's audience down to verified (Blue) followers isolates high-signal founders, journalists, researchers, and active operators when auditing creator reach, scoring partnership leads, or building outreach shortlists. This guide documents XFeedAPI's verified followers endpoint, response contract, and built-in route alias compatibility.

Call `GET https://api.xfeedapi.com/twitter/user/verifiedFollowers?userName=<handle>` (built-in alias `/twitter/user/verified_followers` routes identically with identical billing, headers, and query parameters) with header `X-API-Key: xf_...`. Paginated responses include structured user objects, HMAC-signed sticky `xfc2.` tokens in `next_cursor`, `has_more`, `has_next_page`, and `pagination_status` (`more`, `exhausted`, or `stalled`). Stop scanning once `pagination_status` switches to `exhausted` or `stalled`, and deduplicate locally by user ID.

Verified followers bill at `5 credits/user` (`$0.050/1K` uncached, minimum `60 cr/call`), dropping to `$0.025/1K` on `X-Cache: HIT`. For broader audience pulls where verified filtering is optional, standard `/twitter/user/followers` and `/twitter/user/followings` bill `3 credits/user` (`$0.030/1K` uncached, `$0.015/1K` cached, minimum `40 cr/call`). All follower endpoints execute synchronously on the general `4–20 QPS` paid pool with `$0` error charges and Fair Empty protection.

## Key points and data

- Routes: `/twitter/user/verifiedFollowers` and built-in alias `/twitter/user/verified_followers` share identical parameters and pricing.
- Verified followers billing: `5 credits/user` (`$0.050/1K`, min `60 cr`), `$0.025/1K` on `X-Cache: HIT`.
- Standard followers/followings: `3 credits/user` (`$0.030/1K`, min `40 cr`), `$0.015/1K` cached.
- Sticky `xfc2.` cursor pagination on the general `4–20 QPS` pool with `$0` error billing.

## Read the full article

[X Verified Followers API Guide on XFeedAPI →](https://xfeedapi.com/docs/twitter-verified-followers)
