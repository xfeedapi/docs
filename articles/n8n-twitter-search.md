# n8n Twitter Search Workflow Guide

Originally published at <https://xfeedapi.com/docs/n8n-twitter-search> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/n8n-twitter-search>

## Summary

Automating live X (Twitter) keyword tracking inside n8n requires predictable scheduling, deduplication, and clear rate-limit handling. This guide configures both the official `n8n-nodes-xfeedapi` community node and raw HTTP Request nodes pointing at `https://api.xfeedapi.com/twitter/tweet/advanced_search`.

For HTTP Request setups, set Method to `GET`, URL to `https://api.xfeedapi.com/twitter/tweet/advanced_search`, Header `X-API-Key` to your `xf_` credential, and query parameters `query` plus `queryType=Latest`. Leave `fresh` unset so repeated workflow executions inside the 30-second cache TTL receive `X-Cache: HIT` (`50%` credit discount) and bypass uncached search rate limits.

Use `sinceTime` set from the previous run's Unix timestamp (with a short overlap buffer) and store seen `tweet.id` values in n8n Static Data, Airtable, or Postgres to eliminate duplicate Slack, Discord, or Telegram alerts. Advanced search bills at `$0.250/1K` returned tweets (`$0.125/1K` cached, minimum `100 cr/call`), and quiet intervals are protected by Fair Empty `$0` (`20` free empty searches/day on paid plans). Always inspect `error.code` before retrying `HTTP 429`: respect `Retry-After` on `rate_limit_exceeded`, and halt until UTC midnight (or upgrade) on `trial_search_quota_exceeded`.

## Key points and data

- Endpoint: `GET https://api.xfeedapi.com/twitter/tweet/advanced_search` with `query`, `queryType=Latest`, and optional `sinceTime`.
- Official community node `n8n-nodes-xfeedapi` supports AI Agent tool invocation (`usableAsTool: true`).
- Deduplicate by `tweet.id` in Static Data, Airtable, or Postgres; leave `fresh` unset for `50%` cache savings.
- Check `error.code` on `HTTP 429`: honor `Retry-After` on rate limits and pause on `trial_search_quota_exceeded`.

## Read the full article

[n8n Twitter Search Workflow Guide on XFeedAPI →](https://xfeedapi.com/docs/n8n-twitter-search)
