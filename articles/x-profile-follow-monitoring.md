# Track X Profile Changes and New Outgoing Follows

Originally published at <https://xfeedapi.com/docs/x-profile-follow-monitoring> on 2026-12-28 by Kai · 中文版: <https://xfeedapi.com/zh/docs/x-profile-follow-monitoring>

## Summary

Detect bio updates, handle renames, pinned-post swaps, and new outgoing follows on public X (Twitter) accounts without building custom diff cron jobs. This guide covers XFeedAPI's `profile_watch` and `follow_30m` V2 monitor tiers, exact diff schemas, honest page-1 observation boundaries, and Hosted MCP v2 budget workflows.

First resolve each target handle to its immutable numeric X `user_id` via `GET /twitter/user/info?userName=<handle>` (`.data.id`), so handle renames never break tracking. Create a `profile_watch` monitor (`5m` cadence, `150 cr/hr`, `$1.08/30d`) to emit `profile.updated` diffs across 9 normalized profile fields (bio, handle, display name, location, URL, avatar, banner, verification status, and pinned post ID). Add a `follow_30m` monitor (`30m` cadence, `300 cr/hr`, `$2.16/30d`) to emit `follow.added` alerts for newly observed outgoing follows; because Follow Watch compares page-1 following snapshots each 30-minute cycle, rapid follow bursts occurring between checks may be missed.

Pairing both monitors totals `$3.24/account/30d` (or combine with Author Eco 60s `$1.44/30d` for `$0` Solana/EVM/cashtag/link signal extraction). All delivery channels cost `$0` (signed HTTPS webhooks, Discord, Slack, Telegram, Feishu, WeCom, SSE, and WebSocket). AI agents on Hosted MCP v2 (`https://mcp.xfeedapi.com/mcp`) preview costs with `estimate_monitor_cost` (`0 cr`) and `create_monitor` (`dry_run: true`, `0 cr`), confirm `confirm_budget_credits` on activation, and paginate history with `list_monitor_events`.

## Key points and data

- `profile_watch` (5m): `150 cr/hr` (`$1.08/30d`) emitting 9-field `profile.updated` diffs keyed on immutable numeric `user_id`.
- `follow_30m` (30m): `300 cr/hr` (`$2.16/30d`) emitting `follow.added` from page-1 following observations (bursts between 30m cycles may be missed).
- Combined Profile + Follow Watch costs `$3.24/account/30d` with `$0` delivery across webhooks, 5 chat channels, SSE, and WebSocket.
- Hosted MCP v2 guardrails: run `estimate_monitor_cost` + `dry_run: true` (`0 cr`) before passing `confirm_budget_credits` on activation.

## Read the full article

[Track X Profile Changes and New Outgoing Follows on XFeedAPI →](https://xfeedapi.com/docs/x-profile-follow-monitoring)
