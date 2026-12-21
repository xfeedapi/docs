# Twitter User Profile & Followers API ($0.030/1K)

Originally published at <https://xfeedapi.com/docs/user-profile-followers> on 2026-12-09 by Kai · 中文版: <https://xfeedapi.com/zh/docs/user-profile-followers>

## Summary

Audience audits and creator-enrichment jobs frequently overpay by calling single-profile endpoints in a loop when they already hold numeric user IDs or only need follower lists. This guide compares XFeedAPI's three user-data routes—`/twitter/user/followers`, `/twitter/user/info`, and `/twitter/user/batch_info_by_ids`—and shows when to use each for optimal cost and throughput.

For follower graphs, `GET /twitter/user/followers` accepts `userName` (aliases `username`, `screen_name`, `user_name`) or `userId`, along with `pageSize` from `1` to `100` (alias `count`) and `cursor`. Each page returns up to `100` public follower profiles in `followers[]`, including follower/following counts, `statusesCount`, `isBlueVerified`, `isProtected`, and `pinnedTweetIds`, plus `pagination_status`, `has_more`, and a sticky `next_cursor`. When you only need to resolve one handle, `/twitter/user/info` returns the profile under `data` at `18` credits per call (`$0.180/1K` uncached, `$0.090/1K` cached, `600s` cache TTL). Whenever numeric IDs are already known, batching up to `100` IDs into `/twitter/user/batch_info_by_ids` drops the cost sixfold to `3` credits per user (`$0.030/1K` uncached, `$0.015/1K` cached, `30`-credit minimum).

Follower reads likewise bill `3` credits per returned user (`$0.030/1K` uncached, `$0.015/1K` cached) with a `40`-credit minimum on non-empty calls and a `300`-second cache TTL. Errors cost `$0`, and empty responses stay free under Fair Empty limits.

## Key points and data

- `/twitter/user/followers`: up to `100` profiles per page at `3` credits/user (`$0.030/1K` uncached, `$0.015/1K` cached), `40`-credit minimum, `300s` cache TTL.
- `/twitter/user/batch_info_by_ids`: up to `100` numeric IDs per call at `3` credits/user (`$0.030/1K` uncached, `$0.015/1K` cached), `30`-credit minimum, `600s` cache TTL.
- `/twitter/user/info`: single handle lookup at `18` credits/call (`$0.180/1K` uncached, `$0.090/1K` cached), `600s` cache TTL.
- Sticky cursor pinning keeps multi-page follower scans consistent across requests.

## Read the full article

[Twitter User Profile & Followers API ($0.030/1K) on XFeedAPI →](https://xfeedapi.com/docs/user-profile-followers)
