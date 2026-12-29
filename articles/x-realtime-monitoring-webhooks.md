# X (Twitter) Real-Time Monitoring, Webhooks & Live Streams API

Originally published at <https://xfeedapi.com/docs/x-realtime-monitoring-webhooks> on 2026-12-26 (updated 2026-12-28) by Kai · 中文版: <https://xfeedapi.com/zh/docs/x-realtime-monitoring-webhooks>

## Summary

Track public X (Twitter) accounts, profile edits, and outgoing follow events in real time without managing polling schedulers or paying per-delivery surcharges. This guide covers XFeedAPI V2 managed monitors (`POST /v2/monitors`), hourly PAYG tariffs, `$0` built-in signal extraction, and multi-channel delivery across webhooks, chat apps, SSE, and WebSocket.

Four active V2 real-time monitor tiers run on unified non-expiring PAYG credits (`$1 = 100,000 cr`, `$10+` Starter 5 streams, `$25+` Builder+ 20 streams, default `$2.00` V1 reserve adjustable to `$0`, max 5 destinations/monitor): **Author Eco** 60s (`200 cr/hr`, `$1.44/30d`), **Author Standard** 15s (`400 cr/hr`, `$2.88/30d`), **Profile Watch** 5m (`150 cr/hr`, `$1.08/30d`, 9-field `profile.updated` diff), and **Follow Watch** 30m (`300 cr/hr`, `$2.16/30d`, `follow.added` page-1 coverage; bursts between 30m checks may be missed). Paid author monitors include `$0` auto-extracted Solana Base58 and EVM `0x` contract addresses, `$CASHTAG`s, and DEX/Polymarket/GitHub/arXiv links, plus optional Replies 5m (`+450 cr/hr`, `+$3.24/30d`) and Engagement Velocity (`+75 cr/hr`, `+$0.54/30d`) add-ons.

Delivery is `$0` across signed HTTPS webhooks (Standard Webhooks HMAC, 8 total retry attempts, 7-day REST redrive), Discord, Slack, Telegram, Feishu, WeCom, SSE (`https://stream.xfeedapi.com/v2/stream`), and WebSocket (`wss://stream.xfeedapi.com/v2/ws`). Preview costs safely with `POST /v2/monitors?dryRun=true` (`0 credits`) or Hosted MCP v2 `estimate_monitor_cost`, pause any monitor at `0 credits`, and note that new keyword rule creation (`keyword_eco`) is temporarily closed and historical archive access is temporarily unavailable.

## Key points and data

- Active V2 real-time monitor tiers: Author Eco 60s `$1.44/30d`, Author Standard 15s `$2.88/30d`, Profile Watch 5m `$1.08/30d`, Follow Watch 30m `$2.16/30d`; optional Replies `+$3.24/30d` & Velocity `+$0.54/30d`.
- `$0` delivery across signed HTTPS webhooks, Discord, Slack, Telegram, Feishu, WeCom, SSE, and WebSocket (max 5 destinations/monitor).
- `$0` built-in enrichment extracts Solana/EVM addresses, `$CASHTAG`s, and DEX/Polymarket/GitHub/arXiv links on author events.
- Safe activation: `?dryRun=true` (`0 cr`), `Idempotency-Key`, default `$2.00` V1 reserve (adjustable to `$0`), and 0-credit pause/delete.

## Read the full article

[X (Twitter) Real-Time Monitoring, Webhooks & Live Streams API on XFeedAPI →](https://xfeedapi.com/docs/x-realtime-monitoring-webhooks)
