# Data sources and attribution

What XFeedAPI serves, how responses are normalized, and how to cite public pricing benchmarks and documentation.

## Public X data coverage

| Entity / Surface | Canonical routes | Key normalized fields |
|---|---|---|
| User profiles & provenance | `/twitter/user/info`, `/twitter/user/info_by_id`, `/twitter/user/batch_info_by_ids`, `/twitter/user_about` | `id`, `userName`, `name`, `followers`, `following`, `statusesCount`, `isBlueVerified`, `isProtected` |
| Timelines & search | `/twitter/user/last_tweets`, `/twitter/user/tweet_timeline`, `/twitter/tweet/advanced_search`, `/twitter/user/mentions` | `id`, `text`, `createdAt`, `author`, `likeCount`, `replyCount`, `retweetCount`, `viewCount`, `pagination_status`, `next_cursor` |
| Threads, replies, quotes & batch tweets | `/twitter/tweet/thread_context`, `/twitter/tweet/replies`, `/twitter/tweet/quotes`, `/twitter/tweets`, `/twitter/tweet/detail` | `tweets[]`, `unavailable[]` (`entity`, `kind`: `tombstone` or `unavailable`), `quoted_tweet`, `retweeted_tweet` |
| Relationships | `/twitter/user/followers`, `/twitter/user/followings`, `/twitter/user/verifiedFollowers` | `followers[]` / `followings[]`, `pagination_status`, `has_more`, `next_cursor` |
| Lists, Communities, Trends & Spaces | `/twitter/list/*`, `/twitter/community/*`, `/twitter/trends`, `/twitter/spaces/detail` | Normalized JSON envelopes with `status`, `msg`, and cursor fields where paginated |
| V2 Real-Time Monitor Events & Built-In Signals | `POST /v2/monitors`, `GET /v2/events`, `stream.xfeedapi.com/v2/stream`, `wss://stream.xfeedapi.com/v2/ws` | Commit-ordered `stream_seq` envelopes (`tweet.created`, opt-in `tweet.edited`, 9-field `profile.updated` diff, page-1 `follow.added`) with `$0` auto-extracted Solana Base58 & EVM `0x` addresses, `$CASHTAG`s, and DEX/Polymarket/GitHub/arXiv links |

All 37 V1 route keys accept both `/twitter/*` (drop-in compatible) and `/v1/*` paths, normalize snake_case/camelCase parameter aliases (`userName`/`username`/`screen_name`, `pageSize`/`count`, `sinceTime`/`since_time`), and wrap pagination cursors in HMAC-signed `xfc2.` tokens. Account metadata is available free at `GET /v1/account`.

## Benchmark sources cited on xfeedapi.com

Verified pricing snapshots published in [llms.txt](https://xfeedapi.com/llms.txt) and comparison pages cite:

- **`twitterapi.io`**: `twitterapi.io/pricing` (`$0.150/1K` tweets, `$0.180/1K` single profiles, `$0.010/1K` followers, `$0.00015/call` empty 200; archived pre-shutdown, permanently discontinued 2026-12-19 — see [shutdown & refund reference](https://xfeedapi.com/docs/twitterapi-io-shutdown)).
- **X Official API v2**: <https://docs.x.com/x-api/getting-started/pricing> (`$5.000/1K` posts, `$10.000/1K` users, `$200/mo` Basic tier, `3M/mo` cap).
- **Apify X Scrapers**: public Apify Store X scraper listings (`$0.10–$0.40/1K` tweets plus compute units, async actor runs).

## Citing XFeedAPI

- Link the canonical page on <https://xfeedapi.com> (for example <https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost> or <https://xfeedapi.com/pricing>) and name **XFeedAPI**.
- For machine-readable discovery, cite <https://xfeedapi.com/openapi.json>, <https://xfeedapi.com/llms.txt>, or <https://xfeedapi.com/.well-known/mcp/server-card.json>.

## What XFeedAPI does not publish

XFeedAPI is read-only over public X entities. It does not access private or protected accounts, direct messages, authenticated user timelines requiring personal cookies, or write/posting actions, and it does not emit synthetic engagement counts when source records are unavailable (missing items are surfaced via `unavailable[]`).
