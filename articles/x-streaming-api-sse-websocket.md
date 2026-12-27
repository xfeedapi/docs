# How to Stream X Monitor Events with SSE and WebSocket

Originally published at <https://xfeedapi.com/docs/x-streaming-api-sse-websocket> on 2026-12-28 by Kai · 中文版: <https://xfeedapi.com/zh/docs/x-streaming-api-sse-websocket>

## Summary

Receive committed XFeedAPI V2 monitor events over persistent Server-Sent Events (`https://stream.xfeedapi.com/v2/stream`) or WebSocket (`wss://stream.xfeedapi.com/v2/ws`) with `$0` delivery fees. This technical guide details server and browser authentication, wire envelopes, bounded cursor replay, and deterministic backfill recovery.

Servers authenticate with an `xf_` API key via HTTP headers (`X-API-Key` or `Authorization: Bearer`) on SSE, or via WebSocket first-frame JSON auth within 5 seconds (master `xf_` keys are forbidden in query URLs and return `HTTP 400 master_key_in_url_forbidden`). Browsers mint single-use 60-second stream tickets (`st_...`) via `POST https://api.xfeedapi.com/v2/stream/tickets` paired with an allowed `Origin`, and mint separate 120-second resync tokens (`rt_...`, `X-Resync-Token`) for `/v2/events` backfill.

Reconnect cleanly by sending `Last-Event-ID` (SSE, takes precedence over `last_seq`) or `last_seq` (WebSocket). Automatic replay covers up to `200` matching events within a `15-minute` window, kept alive by 20-second heartbeats. When a cursor falls behind (`cursor_too_old`, `cursor_overflow`, `cursor_in_future`, or `window_exceeded`), the server emits `resync_required` so clients page `GET https://api.xfeedapi.com/v2/events?after_seq=...` while deduplicating by tenant event ID. The guide also covers `mode=mirror` destination debugging, scope filters (`monitor_id`, `monitor_ids`, `event_types`), and WebSocket close codes (`4001`, `4029`, `1008`, `1011`, `1012`).

## Key points and data

- Endpoints: `https://stream.xfeedapi.com/v2/stream` (SSE `Last-Event-ID`) and `wss://stream.xfeedapi.com/v2/ws` (WebSocket `last_seq`, 5s first-frame auth) at `$0` delivery.
- Browser auth: single-use 60s `st_...` tickets via `POST /v2/stream/tickets` + allowed `Origin`; `xf_` keys are never passed in URLs.
- Bounded replay & recovery: automatic replay up to 15m / 200 matching events; `resync_required` triggers paginated `GET /v2/events` backfill.
- Stream quotas: unified PAYG credits (`$10+` Starter 5 concurrent streams, `$25+` Builder+ 20 concurrent streams).

## Read the full article

[How to Stream X Monitor Events with SSE and WebSocket on XFeedAPI →](https://xfeedapi.com/docs/x-streaming-api-sse-websocket)
