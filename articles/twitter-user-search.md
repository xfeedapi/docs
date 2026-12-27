# Twitter User Search API Guide

Originally published at <https://xfeedapi.com/docs/twitter-user-search> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitter-user-search>

## Summary

Discovering public X (Twitter) accounts by niche, keyword, or bio powers creator scouting, B2B lead lists, and academic research panels. This guide covers `GET /twitter/user/search` and the two-step workflow that keeps ongoing profile refreshes inexpensive across large contact lists.

Call `GET https://api.xfeedapi.com/twitter/user/search?query=ai+researcher` with header `X-API-Key: xf_...` to receive matching public accounts as structured JSON including handle, display name, bio, verification flags, and follower counts. Pass `cursor` from `next_cursor` to page forward while `pagination_status` equals `more`, stopping on `exhausted` or `stalled` and deduplicating locally by user ID.

User search bills under the Search tier (`25 credits/user`, `$0.250/1K`, minimum `100 cr/call`, `50%` off cached hits) and shares the account-wide uncached search limit (`1 RPM` Trial, `6–60 RPM` paid, `1–3` concurrent, burst `1/1/1/2/2/2`) with `tweet/advanced_search`, `tweet/quotes`, and `user/mentions`. Once you collect target user IDs, refresh follower counts and bios via `GET /twitter/user/batch_info_by_ids` (up to `100` IDs per call at `$0.030/1K`, `$0.015/1K` cached) on the general `4–25 QPS` pool to avoid spending search quota.

## Key points and data

- Endpoint: `GET /twitter/user/search?query=<keyword>` with optional `cursor` for pagination.
- Billing: `$0.250/1K` returned users (`25 cr/user`, min `100 cr`), `50%` off on `X-Cache: HIT`.
- Shares the account-wide uncached search bucket (`6–60 RPM` paid, `1–3` concurrent, burst `1/1/1/2/2/2`); leave `fresh` unset for L1/L2 cache reuse.
- Follow-up refresh pattern: pass discovered IDs to `/twitter/user/batch_info_by_ids` (up to `100` IDs at `$0.030/1K`).

## Read the full article

[Twitter User Search API Guide on XFeedAPI →](https://xfeedapi.com/docs/twitter-user-search)
