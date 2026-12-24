# Twitter Brand Monitoring API

Originally published at <https://xfeedapi.com/docs/twitter-brand-monitoring> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitter-brand-monitoring>

## Summary

Building a reliable X (Twitter) brand mention monitor comes down to three engineering habits: tight Boolean queries, overlapping time windows with local deduplication, and cache-aware polling that keeps quiet hours free across product launches and ongoing support queues.

Poll `GET /twitter/tweet/advanced_search` with queries such as `("BrandName" OR @brandhandle) -is:retweet`, `queryType=Latest`, and `sinceTime` set to your last seen Unix timestamp minus a `120-second` overlap buffer. Combine that with `GET /twitter/user/mentions` for direct replies and tags, leaving `fresh` unset so repeat reads within the 30-second TTL serve from cache at `50%` off (`$0.125/1K`). Deduplicate incoming items locally by `tweet.id` so the overlap buffer never produces duplicate Slack, Discord, or email alerts.

At one poll every 5 minutes (`12/hour`), a single monitor consumes just `0.2 RPM`—leaving substantial headroom even on the Starter `$10` tier (`4 RPM` search bucket). During quiet windows with zero new posts, Fair Empty `$0` keeps paid checks free for the first `20` empty searches per day. Errors (`4xx`/`5xx`) deduct `0 credits`, and every response exposes `X-Credits-Used` and `X-Cache` for straightforward cost tracking across customer workspaces.

## Key points and data

- Query pattern: `("BrandName" OR @brandhandle) -is:retweet` with `queryType=Latest` and `sinceTime` minus a `120s` buffer.
- Deduplicate locally by `tweet.id` and keep `fresh` unset for `50%` `X-Cache: HIT` savings (`$0.125/1K` search).
- Polling every 5 minutes uses `0.2 RPM`, fitting easily inside Starter (`4 RPM`) through Volume (`30 RPM`) search tiers.
- Fair Empty `$0` covers up to `20` empty searches/day on paid packs; errors cost `0 credits`.

## Read the full article

[Twitter Brand Monitoring API on XFeedAPI →](https://xfeedapi.com/docs/twitter-brand-monitoring)
