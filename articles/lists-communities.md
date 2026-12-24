# X Lists & Communities Timeline API

Originally published at <https://xfeedapi.com/docs/lists-communities> on 2026-12-22 by Kai · 中文版: <https://xfeedapi.com/zh/docs/lists-communities>

## Summary

Curated X Lists and Communities isolate domain experts, engineering teams, crypto researchers, or customer cohorts with significantly less noise than broad keyword searches. This guide covers synchronous endpoints for reading List and Community timelines, member directories, and metadata over REST or Hosted MCP.

Call `GET /twitter/list/tweets?listId=<id>` (alias `/twitter/list/tweets_timeline`) or `GET /twitter/community/tweets?community_id=<id>` to retrieve recent posts at `12 credits/tweet` (`$0.120/1K` uncached, minimum `30 cr/call`). A 20-second cache TTL applies automatically, dropping repeated `X-Cache: HIT` polls to `$0.060/1K`. Directory endpoints—`/twitter/list/members`, `/twitter/list/followers`, and `/twitter/community/members`—bill `3 credits/user` (`$0.030/1K` uncached, `$0.015/1K` cached, minimum `40 cr/call`).

All List and Community endpoints run on the general `4–20 QPS` paid pool (keeping independent search RPM quotas free for keyword monitoring) and return HMAC-signed sticky cursors (`xfc2.`) alongside `has_more`, `has_next_page`, and `pagination_status` (`more`, `exhausted`, or `stalled`). AI agents connected via `https://mcp.xfeedapi.com/mcp` can call the built-in `get_list_tweets` tool directly and chain author lookups or thread hydration on demand. Errors (`4xx`/`5xx`) deduct `0 credits`.

## Key points and data

- Timeline endpoints: `/twitter/list/tweets`, `/twitter/list/tweets_timeline`, `/twitter/community/tweets` (`$0.120/1K`, 20s cache `$0.060/1K`).
- Member directories: `/twitter/list/members`, `/twitter/list/followers`, `/twitter/community/members` (`$0.030/1K`, `$0.015/1K` cached).
- General `4–20 QPS` pool preserves independent search RPM quotas for keyword monitoring.
- Hosted MCP includes `get_list_tweets` for direct agent polling with `$0` error billing.

## Read the full article

[X Lists & Communities Timeline API on XFeedAPI →](https://xfeedapi.com/docs/lists-communities)
