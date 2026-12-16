# Extract X Threads, Replies & Quotes API

Originally published at <https://xfeedapi.com/docs/x-thread-and-replies-extraction> on 2026-12-13 by Kai · 中文版: <https://xfeedapi.com/zh/docs/x-thread-and-replies-extraction>

## Summary

Reconstructing a complete X conversation requires more than pulling a single tweet or its immediate comments. An isolated reply misses parent context, direct replies need time bounds and ranking modes, and external commentary lives in quote posts rather than the reply tree. This guide outlines a four-endpoint synchronous workflow on XFeedAPI that captures every branch of a conversation without missing nodes or double-billing failures.

First, call `GET /twitter/tweet/thread_context` with `tweetId` and `rankingMode=Relevance` (`8` credits/tweet, `$0.080/1K`, `20s` cache) to pull ancestor posts and the surrounding self-thread. Second, paginate direct replies through `GET /twitter/tweet/replies` (`$0.080/1K`, `20s` cache) using `queryType` (`Recency`, `Relevance`, `Latest`, or `Likes`), `sinceTime`/`untilTime` bounds, and `next_cursor` while `pagination_status === "more"` and `has_more` is `true`. Third, fetch external quote posts via `GET /twitter/tweet/quotes` (`20` credits/tweet, `$0.200/1K`, `30s` cache). Finally, queue any referenced parent or quoted IDs into `GET /twitter/tweets` (up to `50` IDs per call at `6` credits/tweet, `$0.060/1K`, `30s` cache), inspecting the optional `unavailable[]` array (`kind: "tombstone" | "unavailable"`) so deleted posts are recorded without retrying.

Every step runs synchronously (`/v1/tasks/:taskId` returns `410 Gone`), repeats inside the TTL get `50%` off (`X-Cache: HIT`), and `4xx`/`5xx` errors or Fair Empty pages cost `$0`.

## Key points and data

- `/twitter/tweet/thread_context`: `$0.080/1K` uncached (`$0.040/1K` cached), `20s` TTL; fetches ancestors and surrounding thread.
- `/twitter/tweet/replies`: `$0.080/1K` uncached (`$0.040/1K` cached), `20s` TTL; supports `Recency`, `Relevance`, `Latest`, and `Likes`.
- `/twitter/tweet/quotes`: `$0.200/1K` uncached (`$0.100/1K` cached), `30s` TTL; fetches external quote posts.
- `/twitter/tweets`: `$0.060/1K` uncached (`$0.030/1K` cached), `30s` TTL; batch-hydrates up to `50` IDs and flags tombstones in `unavailable[]`.

## Read the full article

[Extract X Threads, Replies & Quotes API on XFeedAPI →](https://xfeedapi.com/docs/x-thread-and-replies-extraction)
