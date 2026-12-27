# Migrating from `twitterapi.io` (`HTTP 410 Gone` / `service_discontinued`)

Effective **December 19, 2026**, `https://api.twitterapi.io` permanently discontinued its API service. Every endpoint now returns **`HTTP 410 Gone`** with error code **`service_discontinued`**. Retrying requests or rotating legacy keys returns the same `410`.

For a public X read request, [check your route](https://xfeedapi.com/docs/twitterapi-io-migration), [get a new XFeedAPI key](https://xfeedapi.com/sign-up?redirect=%2Fdashboard) and change the host to `https://api.xfeedapi.com`. Keep the path and query parameters for the 37 supported `GET /twitter/*` routes. Start with a fresh first page and use the cursor returned by XFeedAPI.

[Español: verifica las fotos de un aviso público](es/verificar-fotos.md) · [中文迁移指南](https://xfeedapi.com/zh/docs/twitterapi-io-migration) · [Hosted MCP setup](https://xfeedapi.com/docs/hosted-mcp) · [Webhook and stream migration](https://xfeedapi.com/docs/migrate-twitterapi-io-webhooks) · [SSE & WebSocket streaming](https://xfeedapi.com/docs/x-streaming-api-sse-websocket) · [Profile & follow alerts](https://xfeedapi.com/docs/x-profile-follow-monitoring)

> **Disclosure:** This guide is maintained by [XFeedAPI](https://xfeedapi.com). The route table covers 31 primary paths and 6 aliases across 24 public read actions.

- **3-Minute Video Walkthrough (YouTube):** [Fix twitterapi.io HTTP 410: 1-Line Migration Guide + Hosted MCP Demo](https://www.youtube.com/watch?v=qMXXO72cj-8) (`0:00` 410 repro · `0:31` 1-line swap · `1:13` 37 routes & checker · `2:07` Claude Code Hosted MCP · `2:51` pricing & trial)
- **Canonical Links:** [Migration Guide](https://xfeedapi.com/docs/twitterapi-io-migration) · [Agent Playbook (`/migrate.md`)](https://xfeedapi.com/migrate.md) · [Compare Alternatives (`/vs`)](https://xfeedapi.com/vs) · [kaitoeasyapi Apify Alternative](https://xfeedapi.com/docs/kaitoeasyapi-apify-alternative) · [n8n, Dify & MCP Guide](https://xfeedapi.com/docs/n8n-dify-twitter-api-migration)

## Shutdown Timeline, Refund Paths & `kaitoeasyapi` Apify Notice

- **Phased shutdown:** December 17–18, 2026 write, login, and DM routes began returning HTTP 410; December 19, 2026 all remaining read routes, docs, and `mcp.twitterapi.io/mcp` permanently switched to `HTTP 410 Gone` (`code: service_discontinued`).
- **Refunds:** Per twitterapi.io's shutdown notice, card customers receive automatic refunds over 7–14 business days plus standard bank posting time; cryptocurrency payers can email `billing@prismdataapi.com` with account and transaction references.
- **Apify `kaitoeasyapi`:** `kaitoeasyapi` Twitter Actors depended on twitterapi.io and went offline with HTTP 410 on December 19, 2026. Switch to XFeedAPI's live Apify Actor (`jqzdev/apify-xfeedapi-scraper`, `$0.30/1K` tweets/profiles, `$0.15/1K` followers) or direct REST (`https://api.xfeedapi.com`). See [kaitoeasyapi Apify Alternative](https://xfeedapi.com/docs/kaitoeasyapi-apify-alternative).

---

## 60-Second Swap Summary

| Setting | Retired Service | XFeedAPI Replacement |
| --- | --- | --- |
| REST Base URL | `https://api.twitterapi.io` | `https://api.xfeedapi.com` |
| Auth Header | `X-API-Key: <legacy_key>` | `X-API-Key: xf_...` (also accepts `Authorization: Bearer xf_...`) |
| Hosted MCP | `https://mcp.twitterapi.io/mcp` | `https://mcp.xfeedapi.com/mcp` |
| Live Streams (SSE / WS) | `wss://ws.twitterapi.io/...` | `https://stream.xfeedapi.com/v2/stream` (SSE) & `wss://stream.xfeedapi.com/v2/ws` (WS, `$0` delivery) |
| Keyless Agent Option | — | Omit key for HTTP `402` + Base Mainnet USDC (`eip155:8453`) |

---

## Runnable Drop-In Examples

Use a **new XFeedAPI key** for these examples. The free trial includes 5,000 credits for 14 days. Start with one profile lookup and check `data.userName`. An uncached successful lookup costs 18 credits.

For the same 10 posts, a user timeline costs 120 credits and advanced search costs 250 credits at the standard uncached rates. The timeline example reads `data.tweets`. Search returns `tweets` at the top level. Check `X-Credits-Used` for the actual charge. [Compare request costs](https://xfeedapi.com/tools/x-api-cost-calculator)

The trial covers the first page, with five search calls a day including cache hits. For paid pagination, keep the same filters and use `next_cursor` only when `has_next_page` is true and the cursor is nonempty. [Pagination and rate limits](https://xfeedapi.com/docs/x-api-rate-limits-pagination-and-payg-cost)

### 1. cURL

```bash
# Retired (returns HTTP 410 Gone / service_discontinued)
curl -i "https://api.twitterapi.io/twitter/user/info?userName=openai" \
  -H "X-API-Key: $TWITTERAPI_IO_KEY"

# XFeedAPI (HTTP 200 JSON)
curl -sS "https://api.xfeedapi.com/twitter/user/info?userName=openai" \
  -H "X-API-Key: $XFEEDAPI_API_KEY" | jq '{status, user: .data.userName, followers: .data.followers}'
```

### 2. Python (`requests`)

```python
import os
import requests

BASE_URL = os.getenv("TWITTER_API_BASE_URL", "https://api.xfeedapi.com")
API_KEY = os.environ["XFEEDAPI_API_KEY"]

def get_recent_tweets(username: str, cursor: str | None = None) -> dict:
    params = {"userName": username, "includeReplies": "false"}
    if cursor:
        params["cursor"] = cursor
    resp = requests.get(
        f"{BASE_URL}/twitter/user/last_tweets",
        params=params,
        headers={"X-API-Key": API_KEY},
        timeout=30,
    )
    resp.raise_for_status()
    return resp.json()

page = get_recent_tweets("openai")
print("tweets:", len(page["data"]["tweets"]), "next_cursor:", page.get("next_cursor"))
```

### 3. TypeScript / JavaScript (native `fetch`)

```ts
const BASE_URL = process.env.TWITTER_API_BASE_URL ?? "https://api.xfeedapi.com";
const API_KEY = process.env.XFEEDAPI_API_KEY;
if (!API_KEY) throw new Error("Set XFEEDAPI_API_KEY");

const url = new URL("/twitter/tweet/advanced_search", BASE_URL);
url.searchParams.set("query", 'from:openai OR "gpt-5" lang:en');
url.searchParams.set("queryType", "Latest");

const res = await fetch(url, {
  headers: { "X-API-Key": API_KEY, Accept: "application/json" },
});
if (!res.ok) throw new Error(`HTTP ${res.status}: ${await res.text()}`);

const body = await res.json();
console.log({
  count: body.tweets?.length ?? 0,
  cache: res.headers.get("X-Cache"),
  creditsUsed: res.headers.get("X-Credits-Used"),
  nextCursor: body.next_cursor,
});
```

---

## Hosted MCP Setup

After connecting, call `get_account` to confirm access for zero credits. The [server card](https://xfeedapi.com/.well-known/mcp/server-card.json) lists 25 tool definitions. The [hosted MCP guide](https://xfeedapi.com/docs/hosted-mcp) identifies 22 active tools and three temporarily unavailable archive tools.

For a read-only migration, use the eight public X data tools. The other 13 active tools cover monitors, destinations, events and deliveries. Some can create or change monitors. Use `estimate_monitor_cost` to check the cost before creating one.

**Claude Code:**

```bash
claude mcp add --transport http xfeedapi https://mcp.xfeedapi.com/mcp \
  --header "X-API-Key: $XFEEDAPI_API_KEY"
```

**Cursor / Claude Desktop / Windsurf JSON:**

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

**Stdio proxy & CLI fallback:** `npx -y xfeedapi-mcp` · **Agent Skills:** `npx skills add xfeedapi/xfeedapi-mcp` · **n8n node:** `n8n-nodes-xfeedapi` · **Dify plugin:** `xfeedapi/xfeedapi`.

---

## Complete 37-Route Public Read-Only Compatibility Matrix

All 37 `/twitter/*` routes are `GET`, mirrored at `/v1/*`, and map to 24 public read-only X actions (`$1.00 = 100,000` non-expiring credits; `50%` discount on `X-Cache: HIT`; `0 cr` on `4xx/5xx/429`).

| # | Compatible `/twitter/*` Path | Category | Pricing Tier | Rate / Minimum | Effective `/1K` | Cache TTL | Cursor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `/twitter/user/info` | Users | `profile_single` | `18 cr/call` | `$0.180/1K` | `600s` | No |
| 2 | `/twitter/user/info_by_id` | Users | `profile_single` | `18 cr/call` | `$0.180/1K` | `600s` | No |
| 3 | `/twitter/user/batch_info_by_ids` | Users | `profile_batch` | `3 cr/user` (min `30`) | `$0.030/1K` | `600s` | No |
| 4 | `/twitter/user_about` | Users | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `21600s` | No |
| 5 | `/twitter/user/user_about` *(alias → `user_about`)* | Users | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `21600s` | No |
| 6 | `/twitter/user/last_tweets` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 7 | `/twitter/user/tweet_timeline` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 8 | `/twitter/user/tweets` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 9 | `/twitter/user/tweets_and_replies` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 10 | `/twitter/user/media` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `120s` | Yes |
| 11 | `/twitter/user/highlights` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `600s` | Yes |
| 12 | `/twitter/user/followers` | Users | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 13 | `/twitter/user/followings` | Users | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 14 | `/twitter/user/following` *(alias → `user/followings`)* | Users | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 15 | `/twitter/user/verifiedFollowers` | Users | `verified_followers` | `5 cr/user` (min `60`) | `$0.050/1K` | `300s` | Yes |
| 16 | `/twitter/user/verified_followers` *(alias → `user/verifiedFollowers`)* | Users | `verified_followers` | `5 cr/user` (min `60`) | `$0.050/1K` | `300s` | Yes |
| 17 | `/twitter/user/mentions` | Search | `search` | `25 cr/result` (min `100`) | `$0.250/1K` | `30s` | Yes* |
| 18 | `/twitter/user/search` | Search | `search` | `25 cr/result` (min `100`) | `$0.250/1K` | `30s` | Yes* |
| 19 | `/twitter/tweets` | Tweets | `tweet_batch` | `10 cr/tweet` (min `20`) | `$0.100/1K` | `30s` | No |
| 20 | `/twitter/tweet/detail` | Tweets | `tweet_batch` | `10 cr/tweet` (min `20`) | `$0.100/1K` | `30s` | No |
| 21 | `/twitter/tweet/advanced_search` | Search | `search` | `25 cr/result` (min `100`) | `$0.250/1K` | `30s` | Yes* |
| 22 | `/twitter/tweet/replies` | Tweets | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 23 | `/twitter/tweet/replies/v2` *(alias → `tweet/replies`)* | Tweets | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 24 | `/twitter/tweet/thread_context` | Tweets | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 25 | `/twitter/tweet/quotes` | Search | `search` | `25 cr/result` (min `100`) | `$0.250/1K` | `30s` | Yes* |
| 26 | `/twitter/tweet/retweeters` | Tweets | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 27 | `/twitter/list/info` | Lists | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `3600s` | No |
| 28 | `/twitter/list/tweets` | Lists | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 29 | `/twitter/list/tweets_timeline` *(alias → `list/tweets`)* | Lists | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 30 | `/twitter/list/members` | Lists | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 31 | `/twitter/list/followers` | Lists | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 32 | `/twitter/community/info` | Communities | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `3600s` | No |
| 33 | `/twitter/community/tweets` | Communities | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 34 | `/twitter/community/members` | Communities | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 35 | `/twitter/trends` | Trends | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `300s` | No |
| 36 | `/twitter/spaces/detail` | Spaces | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `300s` | No |
| 37 | `/twitter/spaces/info` *(alias → `spaces/detail`)* | Spaces | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `300s` | No |

**Search limits** apply across all keys on an account to `user/mentions`, `user/search`, `tweet/advanced_search`, and `tweet/quotes`. Trial accounts get five first-page calls per day, including cache hits, with one uncached request per minute and one concurrent search. Paid packs enable cursor pagination. Each uncached page uses one search request and one standard request. Cache hits use the standard account limit.

---

## Additional Legacy Routes & Current Release Status

| Surface | Example Retired Paths | Current Release Status | Current Option |
| --- | --- | --- | --- |
| Post creation, replies, likes, retweets, follows, pins, mutes | `POST /twitter/create_tweet_v2`, `like_tweet_v2`, `follow_user_v2` | Not in current release | Planned separately; **Official X API v2** (`POST /2/tweets`, OAuth) |
| Direct Messages (DMs) & private bookmarks | `send_dm_v2`, `bookmarks_v2` | Not in current release | Planned separately; **Official X API v2** |
| Account login / BYO cookie sessions | `user_login_v2`, `login_by_2fa`, list member mutations with `auth_session` | Not in current release | Planned separately; **Official X API v2** |
| Webhook filters and user monitoring | `/oapi/tweet_filter/*`, `/oapi/x_user_stream/*` | `/oapi/x_user_stream/*` author monitoring is live; new `/oapi/tweet_filter/add_rule` creation is temporarily closed (existing legacy rules remain readable, pausable, and deletable). Compat webhooks authenticate outbound callbacks with isolated read-only `whv_` verification tokens. | [Map existing monitors & webhooks](https://xfeedapi.com/docs/migrate-twitterapi-io-webhooks) and verify the destination before enabling delivery. |
| Live events | SSE and WebSocket | Live on `https://stream.xfeedapi.com/v2/stream` (SSE `Last-Event-ID`) and `wss://stream.xfeedapi.com/v2/ws` (WS `last_seq`, 5s first-frame auth, 60s single-use browser tickets) with 15m/200-event bounded replay + `resync_required` → `GET /v2/events` | [SSE & WebSocket Guide](https://xfeedapi.com/docs/x-streaming-api-sse-websocket) · [Monitoring & Webhooks](https://xfeedapi.com/docs/x-realtime-monitoring-webhooks) |
| Account balance / profile check endpoint | `GET /oapi/my/info` | Use `/v1/account` | Call free `GET /v1/account` (credits, QPS/search RPM limits, tier) or inspect `X-Credits-Remaining` |
| Long-form article & niche read routes | `/twitter/article`, `/twitter/user/followers_ids`, `/twitter/user/check_follow_relationship`, `/twitter/community/moderators`, `/twitter/community/get_tweets_from_all_community` | Not in current release | Specialized article extractor or **Official X API v2** |

---

## V2 Real-Time Monitoring & Stream Tariffs (Live)

V2 monitors share the same non-expiring PAYG credit wallet (`$1 = 100,000 cr`, `$10+` Starter 5 streams, `$25+` Builder+ 20 streams, default `$2.00` V1 reserve adjustable to `$0`, max 5 destinations/monitor). All push and stream delivery channels cost **$0 per delivery**: signed HTTPS webhooks (Standard Webhooks HMAC), Discord, Slack, Telegram, Feishu, WeCom, SSE (`https://stream.xfeedapi.com/v2/stream`), and WebSocket (`wss://stream.xfeedapi.com/v2/ws`).

| Monitor Tier / Add-on | Cadence | Hourly Credits | 30-Day Cost | Scope & Notes |
| --- | --- | ---: | ---: | --- |
| Author Eco (`eco`) | 60s | `200 cr/hr` | `$1.44/30d` | `tweet.created` (opt-in `tweet.edited`), `$0` Solana/EVM/cashtag/link signals |
| Author Standard (`standard`) | 15s | `400 cr/hr` | `$2.88/30d` | Faster 15s author monitoring + `$0` built-in signals |
| Profile Watch (`profile_watch`) | 5m | `150 cr/hr` | `$1.08/30d` | 9-field `profile.updated` diff (bio, handle, name, location, URL, avatar, banner, verified, pinned) |
| Follow Watch (`follow_30m`) | 30m | `300 cr/hr` | `$2.16/30d` | `follow.added` page-1 outgoing follow coverage (bursts between 30m checks may be missed) |
| Replies Add-on | 5m | `+450 cr/hr` | `+$3.24/30d` | Optional out-of-circle replies on paid author monitors |
| Engagement Velocity Add-on | — | `+75 cr/hr` | `+$0.54/30d` | Optional velocity enrichment on paid author monitors |

- **Availability note:** New keyword filter rule creation (`keyword_eco` / `POST /oapi/tweet_filter/add_rule`) is temporarily closed while existing legacy rules remain readable, pausable, and deletable. Historical archive access is temporarily unavailable.
- **Stream resumption:** Connect to `https://stream.xfeedapi.com/v2/stream` with `X-API-Key` and `Last-Event-ID`, or `wss://stream.xfeedapi.com/v2/ws` with 5-second first-frame auth and `last_seq`. Automatic replay covers 15 minutes / 200 matching events; `resync_required` directs clients to `GET https://api.xfeedapi.com/v2/events` for deeper backfill.

```bash
curl -N "https://stream.xfeedapi.com/v2/stream" \
  -H "X-API-Key: $XFEEDAPI_API_KEY" \
  -H "Last-Event-ID: 0"
```

- **Stream & Monitoring Guides:** [Real-Time Monitoring & Webhooks](https://xfeedapi.com/docs/x-realtime-monitoring-webhooks) · [SSE & WebSocket Streaming](https://xfeedapi.com/docs/x-streaming-api-sse-websocket) · [Profile & Follow Monitoring](https://xfeedapi.com/docs/x-profile-follow-monitoring) · [Migrate twitterapi.io Webhooks](https://xfeedapi.com/docs/migrate-twitterapi-io-webhooks)

---

## Pricing & Payment Rails

- **Free Trial:** `5,000 credits` / `14 days`, `$0`, no credit card required (`0.2 QPS / 1 conc`, `5` search calls/day including cached hits).
- **Prepaid packs** include the listed pack bonus. Purchased credits never expire. See [current rates and limits](https://xfeedapi.com/pricing).
- **Bonuses:** First paid top-up on `$25+` packs adds `+10%` (capped at `+250,000 cr`). NOWPayments crypto adds `+5%`.
- **Payment options.** Use a card or Apple Pay via Whop, direct Alipay in CNY, or crypto via NOWPayments (+5%). [Accountless x402](https://xfeedapi.com/docs/x402) uses Base Mainnet USDC (`eip155:8453`). Each call costs $0.0020 for a single lookup, $0.0060 for a feed or batch, or $0.0080 for search. Errors and empty results cost $0. The shared x402 search pool allows 30 requests per minute, two concurrent requests and a burst of one.

**Paid account limits** (December 27, 2026)

| Pack | Price | Purchased credits | Standard QPS | Standard concurrency | Search RPM | Search concurrency | Search burst |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Starter | $10 | 1M | 4 | 6 | 6 | 1 | 1 |
| Builder | $25 | 2.55M (+2%) | 8 | 12 | 15 | 1 | 1 |
| Growth | $50 | 5.25M (+5%) | 12 | 16 | 24 | 2 | 2 |
| Scale | $100 | 10.8M (+8%) | 18 | 24 | 40 | 2 | 2 |
| Volume | $250 | 30M (+20%) | 25 | 32 | 60 | 3 | 2 |

For example, a Builder account can run 15 uncached search requests per minute, one at a time. At an even pace, that is one search every four seconds. For more headroom, compare both search limits with the standard limits in the same row.

- **Links:** [Migration Guide](https://xfeedapi.com/docs/twitterapi-io-migration) · [Agent Playbook (`/migrate.md`)](https://xfeedapi.com/migrate.md) · [Compare Alternatives (`/vs`)](https://xfeedapi.com/vs) · [kaitoeasyapi Apify Alternative](https://xfeedapi.com/docs/kaitoeasyapi-apify-alternative) · [n8n, Dify & MCP Guide](https://xfeedapi.com/docs/n8n-dify-twitter-api-migration) · [Pricing](https://xfeedapi.com/pricing) · [OpenAPI 3.1](https://xfeedapi.com/openapi.json)
