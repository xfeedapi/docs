# AI Agent X Monitoring with Hosted MCP

Originally published at <https://xfeedapi.com/docs/ai-agent-x-monitoring-with-mcp> on 2026-12-13 by Kai · 中文版: <https://xfeedapi.com/zh/docs/ai-agent-x-monitoring-with-mcp>

## Summary

Polling X keywords, accounts, and trends from inside an AI agent or coding IDE quickly becomes expensive if every worker runs uncached loops and pays for quiet intervals with zero new posts. This guide shows how to connect Claude Desktop, Claude Code, Cursor, Windsurf, or custom JSON-RPC 2.0 agents to XFeedAPI's Hosted MCP server (`https://mcp.xfeedapi.com/mcp`) for low-cost real-time monitoring.

Using `X-API-Key: xf_...` and `MCP-Protocol-Version: 2025-03-26`, agents access `9` built-in read-only tools (free `get_account` plus `8` X data tools, all with `readOnlyHint: true`, `destructiveHint: false`) backed by the REST gateway: `get_user_profile` (`600s` TTL), `get_user_tweets` (`30s`), `search_tweets` (`30s`), `get_tweets_by_ids` (`30s`), `get_tweet_replies` (`20s`), `get_user_followers` (`300s`), `get_trends` (`300s`), and `get_list_tweets` (`20s`). Empty `HTTP 200` responses are capped at a `15s` cache TTL. Leaving `fresh` unset (`false`) allows multiple monitoring workers to share the `20s`–`30s` gateway cache at `50%` credit cost (`X-Cache: HIT`), reserving `fresh: true` for explicit live refreshes at standard uncached rates (no surcharge). Quiet monitoring intervals with empty results stay `$0` under Fair Empty protection (paid search: first `20`/day free, excess `35 cr`; paid non-search: first `30`/day or `<= 20%` daily ratio capped at `100`/day, excess `25 cr`; Free Trial: `5`/day).

To cut round-trip latency, clients can send JSON-RPC batch arrays of up to `10` tool calls in a single POST (`128 KB` limit), or pair MCP discovery (`/.well-known/mcp.json`) with direct REST and accountless `x402` Base USDC (`$0.0020` lookup, `$0.0060` feed/batch, `$0.0080` search) for deterministic ETL jobs.

## Key points and data

- Endpoint: `https://mcp.xfeedapi.com/mcp` with `9` read-only tools (free `get_account` + `8` X data tools) and machine discovery at `/.well-known/mcp.json` and `/.well-known/mcp/server-card.json`.
- Cache sharing: omitting `fresh` lets shared watchlists reuse `20s`–`600s` TTLs at `50%` off (`X-Cache: HIT`).
- Batching: up to `10` JSON-RPC tool calls per POST (`128 KB` max) with isolated per-item errors.
- Monitoring safety: `$0` on `4xx`/`5xx` errors and Fair Empty `$0` protection for zero-result polling intervals.

## Read the full article

[AI Agent X Monitoring with Hosted MCP on XFeedAPI →](https://xfeedapi.com/docs/ai-agent-x-monitoring-with-mcp)
