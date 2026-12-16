# XFeedAPI changelog

User-facing changes to [xfeedapi.com](https://xfeedapi.com) and `api.xfeedapi.com`. Dates are release dates (UTC+8). Infrastructure, admin, and internal changes are left out.

<!-- changelog:start -->
## 2026-12-16
- Published canonical X API routes alongside live `x402` Base Mainnet USDC payment requirements (`$0.0020` standard, `$0.0040` search, `$0` on errors and empty results).
- Added an offline Node.js pagination replay example (`exhausted`, `stalled`, `more`) to the pagination and rate-limits guide.
- Updated the bilingual homepage trial CTA to open the prefilled profile Playground and guide empty Playground retries.

## 2026-12-15
- Added `Accept: text/markdown` content negotiation with `Content-Signal` headers on public pages.
- Updated the pagination guide to show how to retry the same cursor page cleanly and distinguish a `stalled` timeline.

## 2026-12-14
- Added AI bot MCP onboarding with copyable starter prompts and 3 bilingual guides: [Meta Muse setup](https://xfeedapi.com/docs/meta-muse-x-api-mcp-setup), [Grok Bot bulk extraction](https://xfeedapi.com/docs/grok-bot-bulk-x-thread-profile-extraction), and [Best X APIs for AI agents](https://xfeedapi.com/docs/best-x-api-for-ai-agents-comparison).
- Documented REST CORS preflight headers and `x402` flows in both authentication guides, and aligned `xfc2.` cursor, 30s cache TTL, and Fair Empty FAQ wording.

## 2026-12-13
- Published 3 bilingual developer guides covering [full X thread, replies, and quotes extraction](https://xfeedapi.com/docs/x-thread-and-replies-extraction), [pagination, rate limits, and PAYG cost math](https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost), and [AI agent X monitoring with Hosted MCP](https://xfeedapi.com/docs/ai-agent-x-monitoring-with-mcp).

## 2026-12-10
- Updated public pricing comparison pages and the [X API Cost Calculator](https://xfeedapi.com/tools/x-api-cost-calculator).

## 2026-12-09
- Published guides for [x402 Base USDC pay-per-request](https://xfeedapi.com/docs/x402), [user profiles and followers ($0.010/1K)](https://xfeedapi.com/docs/user-profile-followers), and [tweet replies and thread context](https://xfeedapi.com/docs/tweet-replies).
- Expanded 7 bilingual documentation guides, added `/x402` convenience redirects, and updated comparison matrices.

## 2026-12-08
- Published bilingual API guides for [advanced search](https://xfeedapi.com/docs/advanced-search), [user timelines](https://xfeedapi.com/docs/user-timeline), [batch tweet lookups](https://xfeedapi.com/docs/batch-tweets), and [Hosted MCP](https://xfeedapi.com/docs/hosted-mcp).
- Added `/twitter/user/mentions` and `/twitter/tweet/quotes` support to the public API catalog.

## 2026-12-07
- Added bilingual `/privacy`, `/terms`, `/brand` (brand kit and verified product facts), `/status` live gateway telemetry, `/.well-known/security.txt`, and cryptocurrency top-up checkout (+2% bonus credits).

## 2026-12-06
- Launched [xfeedapi.com](https://xfeedapi.com) and `api.xfeedapi.com` with 37 synchronous `/twitter/*` and `/v1/*` routes across 24 public X actions, `$1 = 100,000` non-expiring PAYG credits, 5,000 free trial credits, `X-Cache` 50% hit discount, Hosted Streamable HTTP MCP (`https://mcp.xfeedapi.com/mcp`), X API cost calculator, and full English & Simplified Chinese localization.
<!-- changelog:end -->

<!-- synced-through: #0 -->
