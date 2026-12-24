# X (Twitter) API Pricing Guide 2026

Originally published at <https://xfeedapi.com/docs/twitter-api-pricing> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/twitter-api-pricing>

## Summary

Evaluating X (Twitter) data APIs requires comparing real effective cost per 1,000 records, including caching discounts, empty-poll charges, and minimum top-ups. This 2026 breakdown puts XFeedAPI side-by-side with Official X API v2 and active commercial alternatives.

XFeedAPI uses non-expiring PAYG credits (`$1.00 = 100,000 credits`) across 8 endpoint tiers: batch tweet IDs `$0.100/1K` (`$0.050` cached), timelines and replies `$0.120/1K` (`$0.060` cached), advanced search/quotes/mentions/user search `$0.250/1K` (`$0.125` cached), single user profile `$0.180/1K` (`$0.090` cached), batch profiles and followers `$0.030/1K` (`$0.015` cached), verified followers `$0.050/1K`, and extended metadata/trends `$0.600/1K`. For 1M timeline tweets, XFeedAPI totals `$120` raw (`$105` at 25% cache hit), compared with SocialData (`$200`), Apify `apidojo` (`$400` plus CU overhead), Bright Data (`$1,500`), and Official X API v2 Pay-Per-Use (`$5,000`).

All `4xx`/`5xx` errors cost `$0`, and paid accounts receive Fair Empty `$0` protection (`30`/day non-search or up to `100`/day at `<=20%` empty ratio; `20`/day for search). Packs span `$10–$250` with `+2%` to `+20%` volume bonuses, `+10%` first `$25+` top-up bonus (up to `250,000 credits`), and `+5%` crypto bonus. New accounts get `5,000` Free Trial credits (`14` days, no card), and REST also supports accountless `x402` Base USDC.

## Key points and data

- Non-expiring credits (`$1 = 100,000 cr`): `$0.100/1K` batch IDs, `$0.120/1K` timelines, `$0.250/1K` search, `$0.030/1K` batch users & followers.
- 1M timeline tweets benchmark: XFeedAPI `$120` raw (`$105` at 25% HIT) vs SocialData `$200`, Apify `$400`, Bright Data `$1,500`, X v2 `$5,000`.
- Packs `$10–$250` include `+2%` to `+20%` bonuses, `+10%` first `$25+` bonus (cap `250K cr`), and `+5%` crypto bonus.
- `$0` errors, Fair Empty `$0`, `5,000` Free Trial credits (14 days, no card), and accountless `x402` Base USDC.

## Read the full article

[X (Twitter) API Pricing Guide 2026 on XFeedAPI →](https://xfeedapi.com/docs/twitter-api-pricing)
