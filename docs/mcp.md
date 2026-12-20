# XFeedAPI Hosted MCP: setup examples

Hosted MCP endpoint: `https://mcp.xfeedapi.com/mcp` (Streamable HTTP JSON-RPC 2.0, protocol `2025-03-26`, namespace `com.xfeedapi/mcp`).

Discovery documents:

- MCP JSON metadata: <https://xfeedapi.com/.well-known/mcp.json>
- Standardized MCP Server Card: <https://xfeedapi.com/.well-known/mcp/server-card.json>
- Setup guide: <https://xfeedapi.com/docs/hosted-mcp>

Discovery (`initialize`, `ping`, `tools/list`) is open. `tools/call` requires an XFeedAPI `xf_` API key via `X-API-Key` or `Authorization: Bearer`, sharing your non-expiring PAYG credit ledger (`$1 = 100,000 credits`), 50% `X-Cache: HIT` discounts, `$0` error billing, and Fair Empty `$0` protection.

## 9 built-in read-only MCP tools (free `get_account` + 8 X data tools)

Every tool carries `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and accepts `fresh: true` to bypass cache:

| Tool | Mapped endpoint | Uncached rate | Cache TTL |
|---|---|---|---|
| `get_account` | account metadata | `0 cr` (free) | — |
| `get_user_profile` | `/twitter/user/info` | `18 cr/call` (`$0.180/1K`) | `600s` |
| `get_user_tweets` | `/twitter/user/last_tweets` | `12 cr/tweet` (`$0.120/1K`) | `30s` |
| `search_tweets` | `/twitter/tweet/advanced_search` | `25 cr/result` (`$0.250/1K`) | `30s` |
| `get_tweets_by_ids` | `/twitter/tweets` (up to 50 IDs) | `10 cr/tweet` (`$0.100/1K`) | `30s` |
| `get_tweet_replies` | `/twitter/tweet/replies` | `12 cr/tweet` (`$0.120/1K`) | `20s` |
| `get_user_followers` | `/twitter/user/followers` (up to 100/page) | `3 cr/user` (`$0.030/1K`) | `300s` |
| `get_trends` | `/twitter/trends` | `60 cr/call` (`$0.600/1K`) | `300s` |
| `get_list_tweets` | `/twitter/list/tweets` | `12 cr/tweet` (`$0.120/1K`) | `20s` |

## Claude Code

```bash
claude mcp add --transport http xfeedapi https://mcp.xfeedapi.com/mcp \
  --header "X-API-Key: $XFEEDAPI_API_KEY"
```

## Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "xfeedapi": {
      "url": "https://mcp.xfeedapi.com/mcp",
      "headers": {
        "X-API-Key": "xf_live_your_key_here"
      }
    }
  }
}
```

## Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "xfeedapi": {
      "serverUrl": "https://mcp.xfeedapi.com/mcp",
      "headers": {
        "X-API-Key": "xf_live_your_key_here"
      }
    }
  }
}
```

## Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "xfeedapi": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.xfeedapi.com/mcp",
        "--header",
        "X-API-Key: xf_live_your_key_here"
      ]
    }
  }
}
```

## OpenClaw & Meta Muse Custom Connector

```json
{
  "mcpServers": {
    "xfeedapi": {
      "transport": "streamable-http",
      "url": "https://mcp.xfeedapi.com/mcp",
      "headers": {
        "Authorization": "Bearer xf_live_your_key_here",
        "MCP-Protocol-Version": "2025-03-26"
      }
    }
  }
}
```

## JSON-RPC 2.0 batching (up to 10 calls/POST, 128 KB max)

```bash
curl -sS -X POST "https://mcp.xfeedapi.com/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -H "X-API-Key: $XFEEDAPI_API_KEY" \
  -d '[
    {"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_tweets","arguments":{"query":"from:openai lang:en","queryType":"Latest"}}},
    {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_user_tweets","arguments":{"userName":"elonmusk","includeReplies":false}}},
    {"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_trends","arguments":{"tab":"news"}}}
  ]'
```
