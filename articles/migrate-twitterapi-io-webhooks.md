# Migrate twitterapi.io Webhooks & Filter Rules to XFeedAPI V2

Originally published at <https://xfeedapi.com/docs/migrate-twitterapi-io-webhooks> on 2026-12-25 (updated 2026-12-28) by Kai · 中文版: <https://xfeedapi.com/zh/docs/migrate-twitterapi-io-webhooks>

## Summary

After `api.twitterapi.io` permanently returned `HTTP 410 Gone` (`service_discontinued`) on December 19, 2026, teams running `/oapi/x_user_stream/*` author monitors and webhook destinations needed a clean drop-in migration path. This guide documents XFeedAPI's `/oapi/*` compatibility layer, isolated `whv_` webhook verification tokens, and native V2 monitor and stream endpoints.

Replace `https://api.twitterapi.io` with `https://api.xfeedapi.com` using an `xf_` API key. `/oapi/x_user_stream/*` author monitoring is live today and maps cleanly to XFeedAPI V2 monitors, while new `/oapi/tweet_filter/add_rule` (`keyword_eco`) creation is temporarily closed (existing legacy rules remain readable, pausable, and deletable). For security isolation, outbound compat webhooks carry a read-only `whv_` verification token in `X-API-Key` alongside Standard Webhooks HMAC signatures, so your master `xf_` billing key never leaves XFeedAPI.

V2 monitors draw from unified non-expiring PAYG credits (`$1 = 100,000 cr`, `$10+` Starter 5 streams, `$25+` Builder+ 20 streams, default `$2.00` V1 reserve adjustable to `$0`, max 5 destinations/monitor): Author Eco 60s `200 cr/hr` (`$1.44/30d`), Author Standard 15s `400 cr/hr` (`$2.88/30d`), Profile Watch 5m `150 cr/hr` (`$1.08/30d`), and Follow Watch 30m `300 cr/hr` (`$2.16/30d`). Delivery costs `$0` across signed HTTPS webhooks, Discord, Slack, Telegram, Feishu, WeCom, SSE (`https://stream.xfeedapi.com/v2/stream`), and WebSocket (`wss://stream.xfeedapi.com/v2/ws`). Test destinations with `POST /v2/destinations/:id/test` (`0 credits`) before switching production traffic.

## Key points and data

- `/oapi/x_user_stream/*` author monitoring is live; new `/oapi/tweet_filter/add_rule` keyword rule creation is temporarily closed (legacy rules remain readable, pausable, and deletable).
- Outbound compat webhooks authenticate with isolated read-only `whv_` verification tokens and Standard Webhooks HMAC signatures.
- Live V2 tariffs (`$0` delivery): Author Eco 60s `$1.44/30d`, Author Standard 15s `$2.88/30d`, Profile Watch 5m `$1.08/30d`, Follow Watch 30m `$2.16/30d`.
- Native streams run on `stream.xfeedapi.com` (SSE `Last-Event-ID` & WS `last_seq`) with 15m/200-event bounded replay and `resync_required` → `GET /v2/events` backfill.

## Read the full article

[Migrate twitterapi.io Webhooks & Filter Rules to XFeedAPI V2 on XFeedAPI →](https://xfeedapi.com/docs/migrate-twitterapi-io-webhooks)
