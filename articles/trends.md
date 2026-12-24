# X (Twitter) Trends API by Category Tab

Originally published at <https://xfeedapi.com/docs/trends> on 2026-12-22 by Kai · 中文版: <https://xfeedapi.com/zh/docs/trends>

## Summary

Tracking breaking news, cultural spikes, and industry narratives starts with structured trending topics segmented by category. This guide documents `GET /twitter/trends` and the corresponding Hosted MCP `get_trends` tool for low-cost polling dashboards, market trackers, and scheduled AI briefings.

Send `GET https://api.xfeedapi.com/twitter/trends?tab=trending` (supported tabs: `trending`, `news`, `sports`, `entertainment`) with header `X-API-Key: xf_...`. Responses return ranked trending topics including topic name, rank, context metadata, and post counts where public. Each uncached call bills `60 credits` (`$0.0006` per request, or `$0.600/1K` calls) on the general `4–20 QPS` paid pool.

Because trend snapshots are shared-cached for `300 seconds` (5 minutes), polling every 1–5 minutes delivers `X-Cache: HIT` responses at `30 credits` (`50%` off) with zero strain on your account search limits. For deeper context behind each spike, pipe top trend labels directly into `GET /twitter/tweet/advanced_search?query=<trend>&queryType=Latest` (or pair `get_trends` with `search_tweets` inside a single Hosted MCP session at `https://mcp.xfeedapi.com/mcp`) to collect representative posts, engagement totals, and author profiles. All `4xx` and `5xx` errors deduct `0 credits`.

## Key points and data

- Endpoint: `GET /twitter/trends?tab=trending|news|sports|entertainment` (plus Hosted MCP `get_trends`).
- Pricing: `60 credits` (`$0.600/1K` calls) uncached; `30 credits` (`$0.300/1K`) on `X-Cache: HIT` within 300s TTL.
- Pair top trend labels with `/twitter/tweet/advanced_search` (`queryType=Latest`) for representative posts and context.
- Shared 5-minute caching keeps dashboard polling fast and low-cost with `$0` error charges.

## Read the full article

[X (Twitter) Trends API by Category Tab on XFeedAPI →](https://xfeedapi.com/docs/trends)
