# Twitter Mentions & Quote Tweets API

Originally published at <https://xfeedapi.com/docs/mentions-quotes> on 2026-12-22 by Kai · 中文版: <https://xfeedapi.com/zh/docs/mentions-quotes>

## Summary

Tracking product launches, customer questions, and community commentary requires separating direct `@mentions`, quote tweets, and retweeters so you spend credits only on high-signal conversations. This guide walks through XFeedAPI's synchronous REST endpoints for brand engagement monitoring.

Call `GET /twitter/user/mentions?userName=openai` to fetch public posts mentioning a handle, or `GET /twitter/tweet/quotes?tweetId=<id>` to pull quote tweets reacting to a specific announcement. Both endpoints run on the Search pricing tier (`25 credits` per returned item, `$0.250/1K`, minimum `100 cr/call`) with a 30-second cache TTL that cuts `X-Cache: HIT` reads by `50%` (`$0.125/1K`). To identify amplifiers who retweeted a launch without consuming search quota, pair them with `GET /twitter/tweet/retweeters` (`$0.030/1K` users, 300-second cache).

`/twitter/user/mentions`, `/twitter/tweet/quotes`, `/twitter/tweet/advanced_search`, and `/twitter/user/search` share one account-wide uncached search limit (`1 RPM` Trial, `6–45 RPM` paid, `1–2` concurrent, burst `1` on Trial/Starter/Builder and `2` on Growth/Scale/Volume). L1 and L2 cache hits bypass the search bucket and save `50%` on credits (Free Trial's `5` daily search calls include cached hits). Paginated reads emit sticky `xfc2.` cursors and `pagination_status` flags (`more`, `exhausted`, or `stalled`), and Fair Empty `$0` keeps quiet polling windows free within daily thresholds (`20` empty searches/day on paid plans).

## Key points and data

- `/twitter/user/mentions` and `/twitter/tweet/quotes`: `$0.250/1K` results (min `100 cr`), 30s cache (`$0.125/1K` on `X-Cache: HIT`).
- `/twitter/tweet/retweeters`: `$0.030/1K` users with 300s cache to discover amplifiers cheaply.
- Shared uncached search bucket: `1 RPM` Trial (`5` searches/day including cached hits), `6–45 RPM` paid (`1–2` concurrent, burst `1/1/1/2/2/2`); L1 and L2 cached reads skip the bucket.
- Fair Empty `$0` covers quiet checks up to `20` empty searches/day on paid packs; `4xx`/`5xx` errors cost `0 credits`.

## Read the full article

[Twitter Mentions & Quote Tweets API on XFeedAPI →](https://xfeedapi.com/docs/mentions-quotes)
