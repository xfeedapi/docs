# Meta Muse X (Twitter) Data API & MCP Setup

Originally published at <https://xfeedapi.com/docs/meta-muse-x-api-mcp-setup> on 2026-12-14 by Kai · 中文版: <https://xfeedapi.com/zh/docs/meta-muse-x-api-mcp-setup>

## Summary

Personal AI agents running inside Meta Muse need live X timelines, reply trees, and creator profiles without fragile browser automation or `$200/mo` official API subscriptions. This guide details three ways to wire Meta Muse to XFeedAPI: Custom Connector via Hosted Streamable HTTP MCP, Custom Connector via OpenAPI 3.1 schema import, and Secure VM Python or `curl` scripts using either an `xf_` key or accountless `x402` Base Mainnet USDC.

For conversational lookups, attach `https://mcp.xfeedapi.com/mcp` as a Streamable HTTP connector (`X-API-Key` or `Bearer xf_...`, `MCP-Protocol-Version: 2025-03-26`) to expose `8` read-only X tools with zero local proxy setup. When a Secure VM workflow also needs full ancestor threads (`/twitter/tweet/thread_context`), quote posts (`/twitter/tweet/quotes`), or `100`-user batch profiles (`/twitter/user/batch_info_by_ids`), import `https://xfeedapi.com/openapi.json` or call `https://api.xfeedapi.com` directly across all `37` synchronous routes.

A worked daily creator briefing for `@openai`—`1` profile call (`10` credits), `2` timeline pages (`40` tweets = `320` credits), and `1` page of `20` top replies (`160` credits)—totals `490` credits (`$0.0049` uncached) or `245` credits (`$0.00245`) on `X-Cache: HIT`, compared with roughly `$0.31` at X Official API v2 PAYG rates. Start with `5,000` Free Trial credits (`14` days, no card) and scale on a `$10` Starter Pack (`1,000,000` non-expiring credits + `20%` first top-up bonus, `5 QPS / 8 concurrent`).

## Key points and data

- Three integration paths: Hosted MCP (`https://mcp.xfeedapi.com/mcp`), OpenAPI 3.1 (`https://xfeedapi.com/openapi.json`), and Secure VM REST/`x402` (`https://api.xfeedapi.com`).
- Worked example: `1` profile + `40` timeline tweets + `20` replies = `490` credits (`$0.0049`) uncached, or `245` credits (`$0.00245`) cached.
- Free Trial: `5,000` credits for `14` days (`20` search calls/day, no card); Starter Pack `$10` gives `1,000,000` non-expiring credits (`+20%` first top-up bonus).
- Zero browser fragility: synchronous HTTP requests with `$0` error billing and Fair Empty `$0` protection.

## Read the full article

[Meta Muse X (Twitter) Data API & MCP Setup on XFeedAPI →](https://xfeedapi.com/docs/meta-muse-x-api-mcp-setup)
