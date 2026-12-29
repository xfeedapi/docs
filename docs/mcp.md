# XFeedAPI Hosted MCP v2: setup examples

Hosted MCP endpoint: `https://mcp.xfeedapi.com/mcp` (Streamable HTTP JSON-RPC 2.0, protocol `2025-03-26`, namespace `com.xfeedapi/mcp`, server version `2.0.0`).

Discovery documents:

- MCP JSON metadata: <https://xfeedapi.com/.well-known/mcp.json>
- Standardized MCP Server Card: <https://xfeedapi.com/.well-known/mcp/server-card.json>
- Setup guide: <https://xfeedapi.com/docs/hosted-mcp>
- Stdio proxy & CLI package: `npx -y xfeedapi-mcp@0.1.1` (forwards live hosted `tools/list`; CLI covers the 9 V1 read commands)

Discovery (`initialize`, `ping`, `tools/list`) is open. `tools/call` requires an XFeedAPI `xf_` API key via `X-API-Key` or `Authorization: Bearer`, sharing your unified non-expiring PAYG credit ledger (`$1 = 100,000 credits`), 50% `X-Cache: HIT` discounts, `$0` error billing, and Fair Empty `$0` protection.

## Budget confirmation & dry-run guardrails

- Call `get_account` (`0 credits`) first to verify key validity, balance, and tier limits.
- Pass `confirm_budget_credits` (or HTTP header `X-MCP-Budget-Credits`) on billable V1 read tools and paid V2 monitor activations; optional `budget_task_id` shares one confirmed credit ceiling across multi-step agent runs.
- Call `estimate_monitor_cost` (`0 credits`) or `create_monitor` with `dry_run: true` (`0 credits`) before activating any paid V2 monitor.

## 25 MCP tool definitions (22 active + 3 temporarily unavailable archive tools)

### V1 account check & public X reads (9 active tools)

| Tool | Mapped endpoint | Uncached rate | Cache TTL |
|---|---|---|---|
| `get_account` | `GET /v1/account` | `0 cr` (free) | — |
| `get_user_profile` | `/twitter/user/info` | `18 cr/call` (`$0.180/1K`) | `600s` |
| `get_user_tweets` | `/twitter/user/last_tweets` | `12 cr/tweet` (`$0.120/1K`) | `30s` |
| `search_tweets` | `/twitter/tweet/advanced_search` | `25 cr/result` (`$0.250/1K`) | `30s` |
| `get_tweets_by_ids` | `/twitter/tweets` (up to 50 IDs) | `10 cr/tweet` (`$0.100/1K`) | `30s` |
| `get_tweet_replies` | `/twitter/tweet/replies` | `12 cr/tweet` (`$0.120/1K`) | `20s` |
| `get_user_followers` | `/twitter/user/followers` (up to 100/page) | `3 cr/user` (`$0.030/1K`) | `300s` |
| `get_trends` | `/twitter/trends` | `60 cr/call` (`$0.600/1K`) | `300s` |
| `get_list_tweets` | `/twitter/list/tweets` | `12 cr/tweet` (`$0.120/1K`) | `20s` |

### V2 real-time monitors, destinations, events & deliveries (13 active tools)

Hosted MCP v2 manages monitors and reads paginated `list_monitor_events`; live push delivery runs over signed HTTPS webhooks, Discord/Slack/Telegram/Feishu/WeCom, SSE (`https://stream.xfeedapi.com/v2/stream`), or WebSocket (`wss://stream.xfeedapi.com/v2/ws`) at `$0` delivery.

| Tool | Mapped endpoint | Billing / Purpose |
|---|---|---|
| `estimate_monitor_cost` | `POST /v2/monitors?dryRun=true` | `0 cr` zero-write hourly/daily/30d cost estimate |
| `list_monitors` | `GET /v2/monitors` | `0 cr` list monitors, cadence, billing cycle, destinations |
| `create_monitor` | `POST /v2/monitors` | Create `eco` (`$1.44/30d`), `standard` (`$2.88/30d`), `profile_watch` (`$1.08/30d`), or `follow_30m` (`$2.16/30d`); `dry_run: true` = `0 cr` |
| `update_monitor` | `PATCH /v2/monitors/:monitorId` | Update name, tier, cadence, add-ons, or destinations |
| `pause_monitor` | `POST /v2/monitors/:monitorId/pause` | `0 cr` stop future hourly billing while keeping config & cursor 30d |
| `resume_monitor` | `POST /v2/monitors/:monitorId/resume` | Resume a paused monitor (reuses active hour or bills anchored hour) |
| `delete_monitor` | `DELETE /v2/monitors/:monitorId` | `0 cr` permanently soft-delete monitor |
| `get_monitor_health` | `GET /v2/monitors/:monitorId/health` | `0 cr` inspect `channels` watermarks, `recentEvents24h`, `droppedStale24h`, and errors |
| `list_destinations` | `GET /v2/destinations` | `0 cr` list webhook, chat, and managed sink destinations |
| `create_destination` | `POST /v2/destinations` | `0 cr` create webhook/Discord/Slack/Telegram/Feishu/WeCom/sink destination |
| `test_destination` | `POST /v2/destinations/:destinationId/test` | `0 cr` dispatch signed synthetic test event |
| `list_monitor_events` | `GET /v2/events` | `0 cr` read commit-ordered monitor events with `after_seq` pagination |
| `list_deliveries` | `GET /v2/deliveries` | `0 cr` inspect outbox delivery HTTP statuses, retry state, and `status` filter (`pending`, `retry_scheduled`, `in_flight`, `delivered`, `aborted`, `dlq`) |

### Historical archive tools (3 definitions — temporarily unavailable)

`query_archive_tweets` (`GET /v2/archive/tweets`), `get_archive_tweet_observations` (`GET /v2/archive/tweets/:tweetId/observations`), and `get_archive_user_history` (`GET /v2/archive/users/:userId/history`) are reserved definitions in `tools/list`; historical archive access is temporarily unavailable.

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
      "args": ["-y", "xfeedapi-mcp@0.1.1"],
      "env": {
        "XFEEDAPI_API_KEY": "xf_live_your_key_here"
      }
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
    {"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_account","arguments":{}}},
    {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_tweets","arguments":{"query":"from:openai lang:en","queryType":"Latest","confirm_budget_credits":500}}},
    {"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"estimate_monitor_cost","arguments":{"monitor_type":"author","target_key":"44196397","tier":"eco"}}}
  ]'
```
