# XFeedAPI REST API: usage examples

Full reference: <https://xfeedapi.com/docs> · OpenAPI 3.1: <https://xfeedapi.com/openapi.json> · Full LLM spec: <https://xfeedapi.com/llms-full.txt> · Base URL: `https://api.xfeedapi.com`

## Authentication & 1-line migration

Swap only the host from `https://api.twitterapi.io` to `https://api.xfeedapi.com` while keeping `/twitter/*` paths and query parameters (all 37 routes are also mounted at `/v1/*`).

Pass your `xf_` API key in either header:

- `X-API-Key: xf_live_...`
- `Authorization: Bearer xf_live_...`

Keep your key in an environment variable:

```bash
read -r -s XFEEDAPI_API_KEY && export XFEEDAPI_API_KEY
```

## Response headers

Every gateway response returns live billing, cache, and rate-limit metadata:

- `X-Cache`: `HIT` | `MISS` | `BYPASS` (`HIT` automatically deducts 50% of base credits)
- `X-Cache-Age`: cache age in seconds
- `X-Credits-Used`: exact credits charged for the call (`0` on errors and Fair Empty)
- `X-Credits-Remaining`: remaining account balance
- `X-Request-Id`: UUID v4 trace identifier
- `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` (on `HTTP 429`)

## User profile (`$0.180/1K` uncached, 600s cache)

```bash
curl -sS "https://api.xfeedapi.com/twitter/user/info?userName=elonmusk" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"
```

Batch up to 100 numeric user IDs at `3 cr/user` (`$0.030/1K` uncached, `$0.015/1K` cached):

```bash
curl -sS "https://api.xfeedapi.com/twitter/user/batch_info_by_ids?userIds=44196397,783214" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"
```

## User timeline (`$0.120/1K` tweets, 30s cache)

```bash
curl -sS "https://api.xfeedapi.com/twitter/user/last_tweets?userName=elonmusk&includeReplies=false" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"
```

Follow pagination using `next_cursor` while `pagination_status === "more"` and `has_more === true`. Stop cleanly on `"exhausted"`, or back off on `"stalled"`.

## Advanced search (`$0.250/1K` tweets, 30s cache)

```bash
curl -sS "https://api.xfeedapi.com/twitter/tweet/advanced_search?query=from%3Aopenai+lang%3Aen&queryType=Latest" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"
```

## Batch tweet lookup by ID (`$0.100/1K` tweets, up to 50 IDs)

```bash
curl -sS "https://api.xfeedapi.com/twitter/tweets?tweet_ids=1891234567890123456,1891234567890123457" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"
```

Deleted or withheld IDs are listed in `unavailable[]` with `kind: "tombstone"` or `"unavailable"`.

## Thread context & direct replies (`$0.120/1K` tweets, 20s cache)

```bash
# Ancestors & surrounding conversation
curl -sS "https://api.xfeedapi.com/twitter/tweet/thread_context?tweetId=1891234567890123456&rankingMode=Relevance" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"

# Direct replies sorted by Recency, Relevance, Latest, or Likes
curl -sS "https://api.xfeedapi.com/twitter/tweet/replies?tweetId=1891234567890123456&queryType=Likes" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"
```

## Followers & trends

```bash
# Up to 100 follower profiles per page ($0.030/1K)
curl -sS "https://api.xfeedapi.com/twitter/user/followers?userName=elonmusk&pageSize=100" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"

# Trending topics: trending | news | sports | entertainment ($0.600/1K calls)
curl -sS "https://api.xfeedapi.com/twitter/trends?tab=news" \
  -H "X-API-Key: $XFEEDAPI_API_KEY"
```

## Accountless `x402` Base Mainnet USDC (`eip155:8453`)

Omit the API key on any synchronous `/twitter/*` or `/v1/*` `GET` route to receive `HTTP 402` + `PAYMENT-REQUIRED`:

```bash
# 1. Challenge ($0.0020/req lookup · $0.0060/req feed/batch · $0.0080/req search)
curl -i "https://api.xfeedapi.com/twitter/user/info?userName=elonmusk"

# 2. Retry with signed EIP-3009 USDC payload (errors & empty results settle $0)
curl -sS "https://api.xfeedapi.com/twitter/user/info?userName=elonmusk" \
  -H "PAYMENT-SIGNATURE: $X402_BASE64_PAYLOAD"
```

## Error codes & retired async endpoint

- `400 invalid_params`, `401 unauthorized`, `402` insufficient credits / `x402` challenge, `403` access restricted, `429 rate_limit_exceeded` (with `Retry-After`), `503 service_unavailable` — all bill `0` credits.
- `GET /v1/tasks/:taskId` is retired and returns `HTTP 410 Gone` (`code: "gone"`, `0` credits). All gateway routes execute synchronously.
