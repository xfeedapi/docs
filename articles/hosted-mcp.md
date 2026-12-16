# X (Twitter) MCP Server for AI Bots & Agents

Originally published at <https://xfeedapi.com/docs/hosted-mcp> on 2026-12-08 by Kai · 中文版: <https://xfeedapi.com/zh/docs/hosted-mcp>

## Summary

Wiring AI coding assistants and autonomous bots to live social feeds usually forces developers to maintain fragile local stdio wrappers or scrape browser sessions. This guide introduces XFeedAPI's Hosted Streamable HTTP MCP server at `https://mcp.xfeedapi.com/mcp`, enabling zero-proxy integration across Meta Muse, Grok Bot, OpenClaw, Claude Code, Cursor, Windsurf, Claude Desktop (via `mcp-remote`), and n8n.

After sending an `initialize` JSON-RPC 2.0 POST with `MCP-Protocol-Version: 2025-03-26`, clients discover `8` built-in read-only X tools (`readOnlyHint: true`, `destructiveHint: false`): `get_user_profile`, `get_user_tweets`, `search_tweets`, `get_tweets_by_ids`, `get_tweet_replies`, `get_user_followers`, `get_trends`, and `get_list_tweets`. Tool calls authenticate with an `xf_` API key via `X-API-Key` or `Authorization: Bearer` and support JSON-RPC batching (up to `10` calls per POST, `128 KB` max). The page also supplies copyable client configurations, ready-to-paste bot starter prompts, and links to OpenAPI 3.1 (`https://xfeedapi.com/openapi.json`) and machine discovery cards.

Hosted MCP calls share the exact same non-expiring credit ledger (`$1 = 100,000 credits`) as REST endpoints: `$0.060`–`$0.080/1K` tweets, `$0.010/1K` followers, `$0.100/1K` single profiles, `50%` off on `X-Cache: HIT`, `$0` errors, and Fair Empty `$0` protection. Autonomous REST callers can also omit the API key and pay per request via `x402` Base Mainnet USDC (`$0.0020` standard, `$0.0040` search).

## Key points and data

- Endpoint: `https://mcp.xfeedapi.com/mcp` (Streamable HTTP JSON-RPC 2.0, `MCP-Protocol-Version: 2025-03-26`, namespace `com.xfeedapi`).
- 8 tools: `get_user_profile`, `get_user_tweets`, `search_tweets`, `get_tweets_by_ids`, `get_tweet_replies`, `get_user_followers`, `get_trends`, `get_list_tweets`.
- Batching: up to `10` JSON-RPC tool calls per POST (`128 KB` payload limit).
- Billing: shares non-expiring PAYG credits (`$1 = 100,000 credits`), `50%` cache-hit discount, `$0` error and Fair Empty billing.

## Read the full article

[X (Twitter) MCP Server for AI Bots & Agents on XFeedAPI →](https://xfeedapi.com/docs/hosted-mcp)
