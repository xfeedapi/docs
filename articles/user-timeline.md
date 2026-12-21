# Twitter / X User Timeline & Tweets API

Originally published at <https://xfeedapi.com/docs/user-timeline> on 2026-12-08 by Kai · 中文版: <https://xfeedapi.com/zh/docs/user-timeline>

## Summary

Pulling an account's recent posts reliably requires separating pinned posts from chronological feed entries and keeping pagination filters identical across pages. This guide documents XFeedAPI's `/twitter/user/last_tweets` endpoint, explaining how to look up timelines by handle or numeric ID without rewriting existing client parsing logic.

Callers pass either `userName` (aliases `username`, `screen_name`, `user_name`) or numeric `userId` (`user_id`), and can toggle `includeReplies` (`include_replies`), bound results with `sinceTime` and `untilTime` Unix timestamps, pass `cursor` from the prior page, or set `fresh=true` to bypass cache. The JSON envelope returns `data.pin_tweet` (nullable) separately from `data.tweets[]`, where each tweet carries normalized engagement fields (`likeCount`, `replyCount`, `retweetCount`, `quoteCount`, `bookmarkCount`, `viewCount`) and an embedded `author` summary. Keeping `userName` and `includeReplies` consistent while advancing `next_cursor` ensures sticky routing returns contiguous pages until `has_more` becomes `false`.

Timeline reads bill on the Standard Tweet Feeds tier at `12` credits per returned tweet (`$0.120/1K` tweets uncached) with a `30`-credit minimum on non-empty responses and a `30`-second gateway cache lifetime. Repeated reads within `30` seconds return `X-Cache: HIT` at half credit cost (`$0.060/1K`), while all error responses bill `0` credits and empty pages follow Fair Empty daily allowances. Inspect `X-Credits-Used` and `X-Credits-Remaining` on every response to track consumption in real time.

## Key points and data

- Endpoint: `GET https://api.xfeedapi.com/twitter/user/last_tweets` (also `/v1/user/last_tweets`).
- Rate: `12` credits per tweet (`$0.120/1K` uncached, `$0.060/1K` cached), `30`-credit minimum on non-empty calls, `30s` cache TTL.
- Response shape: `data.pin_tweet` (`null` or tweet object) and `data.tweets[]`, plus `pagination_status`, `has_more`, `has_next_page`, and `next_cursor`.
- Supported filters: `userName` or `userId`, `includeReplies`, `sinceTime`, `untilTime`, `cursor`, `fresh`.

## Read the full article

[Twitter / X User Timeline & Tweets API on XFeedAPI →](https://xfeedapi.com/docs/user-timeline)
