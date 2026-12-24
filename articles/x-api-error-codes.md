# X (Twitter) API Error Codes Reference

Originally published at <https://xfeedapi.com/docs/x-api-error-codes> on 2026-12-23 by Kai · 中文版: <https://xfeedapi.com/zh/docs/x-api-error-codes>

## Summary

Every XFeedAPI error response returns structured JSON containing `status` (`"error"`), `code`, and `msg`, and deducts **`0 credits`**. Separating non-retryable client errors from transient retryable errors keeps automated jobs and AI agents from hammering APIs or stalling on expired keys.

Non-retryable client errors (do not auto-retry): `400 invalid_params` signals missing or invalid query parameters; `401` signals a missing or revoked `xf_` API key; `402` signals `insufficient_credits` or `trial_expired` (top up from `$10`); `403` covers `trial_cursor_restricted` or suspended targets; `404` indicates a missing user or tweet; and `410` marks retired legacy paths such as `/v1/tasks/:taskId` (all 37 compatible routes now execute synchronously).

Retryable responses: `429 rate_limit_exceeded` includes a standard `Retry-After` header—wait before sending the next request. `429 trial_search_quota_exceeded` resets at the next UTC midnight, so pause or upgrade to a paid tier. `503 service_unavailable` indicates transient congestion; retry with exponential backoff. For accountless `x402` callers seeing `settlement_uncertain`, verify transaction status before re-submitting to avoid duplicate settlement.

## Key points and data

- Every error returns JSON `{ status: "error", code, msg }` and deducts `0 credits`.
- Non-retryable: `400` (`invalid_params`), `401` (auth), `402` (`insufficient_credits`/`trial_expired`), `403`, `404`, `410` (retired async tasks).
- Retryable: `429 rate_limit_exceeded` (honor `Retry-After`) and `503 service_unavailable` (exponential backoff).
- Stop on `429 trial_search_quota_exceeded` until UTC midnight or upgrade; verify `x402` `settlement_uncertain` before resending.

## Read the full article

[X (Twitter) API Error Codes Reference on XFeedAPI →](https://xfeedapi.com/docs/x-api-error-codes)
