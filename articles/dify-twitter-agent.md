# Dify Twitter Agent Plugin Guide

Originally published at <https://xfeedapi.com/docs/dify-twitter-agent> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/dify-twitter-agent>

## Summary

Connecting live X (Twitter) search, timelines, replies, and trending topics to Dify workflows and agents takes two clean paths: install the official `xfeedapi/xfeedapi` plugin from the Dify Marketplace for immediate access to 8 read-only X tools, or import `https://xfeedapi.com/openapi.json` as an OpenAPI 3.1 custom tool when your agent needs specialized routes such as `/twitter/list/tweets`, `/twitter/community/tweets`, or `/twitter/spaces/detail`.

Both options authenticate with an `xf_` API key stored in Dify credentials (key verification performs one billable profile lookup at standard rates). Agent calls share the same non-expiring PAYG credit pool (`$1 = 100,000 credits`) as synchronous REST endpoints: `$0.120/1K` timelines and replies, `$0.100/1K` batch tweet IDs (up to 50 IDs per request), `$0.250/1K` advanced search, `$0.030/1K` batch profiles and followers, and `$0.600/1K` trends. Leaving `fresh=false` unlocks automatic `50%` `X-Cache: HIT` discounts on repeated reads.

Every `4xx` and `5xx` error returns structured JSON (`status`, `code`, `msg`) and deducts `0 credits`, preventing broken tool parameters from draining agent budgets. To keep loops deterministic, instruct Dify agents to stop paginating once `pagination_status` reports `exhausted` or `stalled` and batch IDs for thread summaries. For continuous push alerts on Author, Profile, or Follow changes, live V2 Real-Time Monitors & Streams (`stream.xfeedapi.com` SSE/WebSocket/Webhooks from `$1.08–$2.88/30d`, `$0` delivery) are also available alongside Hosted MCP v2 (22 active tools).

## Key points and data

- Marketplace plugin `xfeedapi/xfeedapi` exposes 8 read-only X tools for Dify workflows and agents.
- OpenAPI 3.1 import (`https://xfeedapi.com/openapi.json`) covers specialized routes including Lists, Communities, and Spaces.
- Billing shares non-expiring credits (`$1 = 100,000 cr`) with `50%` `X-Cache: HIT` savings and `$0` error charges.
- Prompt guardrails: keep `fresh=false`, batch up to 50 tweet IDs, and stop when `pagination_status` is `exhausted` or `stalled`.

## Read the full article

[Dify Twitter Agent Plugin Guide on XFeedAPI →](https://xfeedapi.com/docs/dify-twitter-agent)
