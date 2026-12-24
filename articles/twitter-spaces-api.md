# X (Twitter) Spaces Metadata API

Originally published at <https://xfeedapi.com/docs/twitter-spaces-api> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitter-spaces-api>

## Summary

Monitoring live audio discussions on X requires timely speaker lists and listener counts while sessions are active, paired with long-TTL caching once a Space ends. This guide covers `GET /twitter/spaces/detail` for extracting structured public Space metadata inside community dashboards, transcripts pipelines, and research briefs.

Pass a Space ID to `GET https://api.xfeedapi.com/twitter/spaces/detail?space_id=<id>` with header `X-API-Key: xf_...`. Responses expose session state, title, host and speaker profiles, scheduled start timestamps, and live or total listener counts where public. Each uncached call bills under the extended metadata tier at `60 credits` (`$0.0006` per lookup, or `$0.600/1K` calls).

Cache TTLs adapt automatically to the lifecycle of each Space: live and scheduled sessions refresh every `60s–300s` so changing speaker rosters and listener metrics stay current, while spaces in the `Ended` state cache for `24 hours`, dropping repeat `X-Cache: HIT` reads to `30 credits` (`$0.300/1K`). Because Spaces lookups run on the general `4–20 QPS` paid pool, tracking ongoing community broadcasts never competes with uncached search quotas. Missing or invalid IDs return clean `4xx` responses with `0 credits` deducted and structured JSON diagnostics.

## Key points and data

- Endpoint: `GET /twitter/spaces/detail?space_id=<id>` returning state, title, host/speakers, and listener counts.
- Billing: `60 credits` (`$0.600/1K` calls) uncached; `30 credits` (`$0.300/1K`) on `X-Cache: HIT`.
- State-aware caching: `60s–300s` TTL for live/scheduled Spaces, `24h` TTL once `Ended`.
- Runs on the general `4–20 QPS` pool with `$0` billing on `4xx`/`5xx` errors.

## Read the full article

[X (Twitter) Spaces Metadata API on XFeedAPI →](https://xfeedapi.com/docs/twitter-spaces-api)
