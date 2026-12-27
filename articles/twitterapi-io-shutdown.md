# twitterapi.io Shutdown & Refunds

Originally published at <https://xfeedapi.com/docs/twitterapi-io-shutdown> on 2026-12-21 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitterapi-io-shutdown>

## Summary

This reference consolidates every verified fact from `twitterapi.io`'s December 2026 shutdown, refund timelines, affected downstream ecosystems, and immediate migration paths for broken production pipelines.

Timeline: on December 17–18, 2026, write, login, and DM endpoints began returning `HTTP 410` errors. On December 19, 2026, all remaining read routes, documentation pages, `mcp.twitterapi.io/mcp`, and dependent `kaitoeasyapi` Apify Actors switched permanently to `HTTP 410 Gone` (`service_discontinued`). New signups, top-ups, auto-recharges, and renewals were disabled. The official notice did not disclose a specific operational or legal cause.

Refunds: per the December 19 notice, eligible unused card balances and prorated active subscriptions are scheduled for automatic refund back to the original card in batches within `7–14 business days` (plus `5–10` business days for bank posting). Crypto-funded balance inquiries and billing questions go to `billing@prismdataapi.com` with your account and transaction reference. Public read-only REST and Hosted MCP v2 workloads can resume via a 1-line swap to `https://api.xfeedapi.com` and `https://mcp.xfeedapi.com/mcp` (`$10+` non-expiring PAYG, `5,000` Free Trial credits), and live V2 Real-Time Monitors & Streams (`stream.xfeedapi.com` SSE/WebSocket/Webhooks at `$0` delivery; Author `$1.44–$2.88/30d`, Profile Watch `$1.08/30d`, Follow Watch `$2.16/30d`, plus `/oapi/x_user_stream/*` compat) are live alongside cached REST polling.

## Key points and data

- Timeline: write/login/DM `410` on Dec 17–18, 2026; full shutdown of REST, docs, MCP, and `kaitoeasyapi` Actors on Dec 19, 2026.
- Card refunds: automatic batches scheduled over `7–14` business days (plus `5–10` business days bank posting).
- Crypto refunds: email `billing@prismdataapi.com` with account and transaction reference.
- Recovery: 1-line swap to `api.xfeedapi.com` / `mcp.xfeedapi.com/mcp` for 37 live routes, 22 active MCP v2 tools, and live V2 Real-Time Monitors on `stream.xfeedapi.com`.

## Read the full article

[twitterapi.io Shutdown & Refunds on XFeedAPI →](https://xfeedapi.com/docs/twitterapi-io-shutdown)
