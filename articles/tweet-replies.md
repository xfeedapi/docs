# Twitter Replies & Thread Context API

Originally published at <https://xfeedapi.com/docs/tweet-replies> on 2026-12-09 by Kai · 中文版: <https://xfeedapi.com/zh/docs/tweet-replies>

## Summary

Fetching replies to a viral post often misses half the story if your pipeline lacks the ancestor chain above the focal tweet or pulls replies in an unhelpful sort order. This guide covers XFeedAPI's two conversation endpoints—`/twitter/tweet/replies` and `/twitter/tweet/thread_context`—and explains how to combine them for moderation, sentiment analysis, and thread reconstruction.

Call `GET /twitter/tweet/replies` with a required `tweetId` (aliases `tweet_id`, `id`) to retrieve direct replies in `tweets[]`. You can control ordering via `queryType` (aliases `rankingMode`, `sort`), choosing among `Recency`, `Relevance`, `Latest`, or `Likes`, and constrain time windows using Unix-second `sinceTime` and `untilTime` parameters plus `cursor` pagination. When you also need the parent tweets above a mid-thread reply alongside the surrounding discussion, call `GET /twitter/tweet/thread_context` with the same `tweetId` to pull the full conversation chain in a single synchronous request.

Both `/twitter/tweet/replies` and `/twitter/tweet/thread_context` bill on the Standard Tweet Feeds tier at `12` credits per returned tweet (`$0.120/1K` uncached) with a `30`-credit minimum for non-empty responses and a `20`-second gateway cache lifetime. Repeated reads within `20` seconds hit `X-Cache: HIT` at `50%` off (`$0.060/1K`), while all error responses charge `0` credits and empty `200` pages follow Fair Empty `$0` daily rules.

## Key points and data

- `/twitter/tweet/replies`: direct replies to a focal `tweetId`, supporting `queryType` (`Recency` | `Relevance` | `Latest` | `Likes`), `sinceTime`, `untilTime`, `cursor`, and `fresh`.
- `/twitter/tweet/thread_context`: retrieves ancestor posts above the focal tweet and the surrounding conversation thread.
- Rate: `12` credits per tweet (`$0.120/1K` uncached, `$0.060/1K` on `X-Cache: HIT`), `30`-credit minimum, `20s` cache TTL.
- Billing safety: `$0` on `4xx`/`5xx`/`429` errors and Fair Empty `$0` allowances.

## Read the full article

[Twitter Replies & Thread Context API on XFeedAPI →](https://xfeedapi.com/docs/tweet-replies)
