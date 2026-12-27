# Grok Bot Bulk X (Twitter) Thread & Profile API

Originally published at <https://xfeedapi.com/docs/grok-bot-bulk-x-thread-profile-extraction> on 2026-12-14 by Kai · 中文版: <https://xfeedapi.com/zh/docs/grok-bot-bulk-x-thread-profile-extraction>

## Summary

While conversational Grok workflows summarize X discussions quickly, production Grok Bot automations require deterministic JSON schemas, exhaustive reply pagination, numeric engagement counters, and clean exports to RAG pipelines or databases without browser-scraping lockouts. This guide shows how to pair Grok Bot with XFeedAPI's bulk synchronous REST endpoints and `10`-call MCP JSON-RPC batching.

The recommended pipeline chains five routes: `GET /twitter/tweet/thread_context` (`$0.120/1K`, `20s` TTL) to pull the ancestor chain; `GET /twitter/tweet/replies` (`$0.120/1K`, `20s` TTL) across pages using sticky `xfc2.` `next_cursor` tokens and `429` `Retry-After` backoff; `GET /twitter/tweet/quotes` (`$0.250/1K`, `30s` TTL) for external quote reactions; `GET /twitter/tweets` (`$0.100/1K`, `30s` TTL) to hydrate up to `50` referenced tweet IDs with `unavailable[]` tombstone tracking; and `GET /twitter/user/batch_info_by_ids` (`$0.030/1K`, `600s` TTL) to enrich up to `100` unique author profiles per call.

A worked extraction of a `192`-tweet thread (`12` thread-context tweets = `144` credits, `9` pages totaling `180` replies = `2,160` credits) plus `50` unique reply-author profiles (`150` credits) costs `2,454` credits (`$0.0245` uncached, or `1,227` credits / `$0.0123` on `X-Cache: HIT`). Concurrency scales up to `25 QPS` and `32` concurrent requests on the Volume Pack.

## Key points and data

- Worked example: `192` hydrated tweets (`12` thread context + `180` replies) + `50` batch profiles = `2,454` credits (`$0.0245` uncached, `$0.0123` cached).
- Bulk profile enrichment: `GET /twitter/user/batch_info_by_ids` hydrates up to `100` user IDs at `3` credits/user (`$0.030/1K`).
- Throughput: `4` QPS (`$10` Starter) up to `25 QPS / 32 concurrent` (`$250` Volume) with standard `429 Retry-After` headers.
- MCP v2 batching: `https://mcp.xfeedapi.com/mcp` exposes 22 active tools and accepts up to `10` JSON-RPC tool calls per POST.

## Read the full article

[Grok Bot Bulk X (Twitter) Thread & Profile API on XFeedAPI →](https://xfeedapi.com/docs/grok-bot-bulk-x-thread-profile-extraction)
