# Migrating from `twitterapi.io` (`HTTP 410 Gone` / `service_discontinued`)

Effective **December 19, 2026**, `https://api.twitterapi.io` permanently discontinued its API service. Every endpoint now returns **`HTTP 410 Gone`** with error code **`service_discontinued`**. Retrying requests or rotating legacy keys returns the same `410`.

For **public read-only X (Twitter) data**, **[XFeedAPI](https://xfeedapi.com)** (`https://api.xfeedapi.com`) provides a 1-line `base_url` drop-in across **37 compatible `/twitter/*` routes** (31 primary routes + 6 aliases covering 24 public read-only actions), plus a **Hosted Streamable HTTP MCP** server at `https://mcp.xfeedapi.com/mcp`.

> **Disclosure:** Published by the maintainers of [XFeedAPI](https://xfeedapi.com). Live V1 covers 37 compatible public read-only `/twitter/*` routes across 24 actions and Hosted MCP, with managed real-time Author & Keyword Webhooks and SSE/WebSocket streams launching in V2.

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
| Keyless Agent Option | — | Omit key for HTTP `402` + Base Mainnet USDC (`eip155:8453`) |

---

## Runnable Drop-In Examples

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

## Hosted MCP Setup (9 Tools: Free `get_account` + 8 Read-Only X Tools)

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
| 4 | `/twitter/user_about` | Users | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `900s` | No |
| 5 | `/twitter/user/user_about` *(alias → `user_about`)* | Users | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `900s` | No |
| 6 | `/twitter/user/last_tweets` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 7 | `/twitter/user/tweet_timeline` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 8 | `/twitter/user/tweets` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 9 | `/twitter/user/tweets_and_replies` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 10 | `/twitter/user/media` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
| 11 | `/twitter/user/highlights` | Users | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `30s` | Yes |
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
| 27 | `/twitter/list/info` | Lists | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `600s` | No |
| 28 | `/twitter/list/tweets` | Lists | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 29 | `/twitter/list/tweets_timeline` *(alias → `list/tweets`)* | Lists | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 30 | `/twitter/list/members` | Lists | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 31 | `/twitter/list/followers` | Lists | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 32 | `/twitter/community/info` | Communities | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `600s` | No |
| 33 | `/twitter/community/tweets` | Communities | `tweet_feed` | `12 cr/tweet` (min `30`) | `$0.120/1K` | `20s` | Yes |
| 34 | `/twitter/community/members` | Communities | `relationship` | `3 cr/user` (min `40`) | `$0.030/1K` | `300s` | Yes |
| 35 | `/twitter/trends` | Trends | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `300s` | No |
| 36 | `/twitter/spaces/detail` | Spaces | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `300s` | No |
| 37 | `/twitter/spaces/info` *(alias → `spaces/detail`)* | Spaces | `extended_metadata` | `60 cr/call` | `$0.600/1K` | `300s` | No |

*\*Search tier (`user/mentions`, `user/search`, `tweet/advanced_search`, `tweet/quotes`): Free Trial includes 5 first-page calls/day (including cached hits) at `1 RPM / 1 conc / burst 1`. Paid packs unlock deep cursor pagination at `6–45 RPM / 1–2 conc` (`burst 1` on Starter/Builder, `burst 2` on Growth/Scale/Volume) for uncached requests; L1 and L2 cached hits bypass the search bucket and use the general account limit.*

---

## Additional Legacy Routes & Current Release Status

| Surface | Example Retired Paths | Current Release Status | Current Option |
| --- | --- | --- | --- |
| Post creation, replies, likes, retweets, follows, pins, mutes | `POST /twitter/create_tweet_v2`, `like_tweet_v2`, `follow_user_v2` | Not in current release | Planned separately; **Official X API v2** (`POST /2/tweets`, OAuth) |
| Direct Messages (DMs) & private bookmarks | `send_dm_v2`, `bookmarks_v2` | Not in current release | Planned separately; **Official X API v2** |
| Account login / BYO cookie sessions | `user_login_v2`, `login_by_2fa`, list member mutations with `auth_session` | Not in current release | Planned separately; **Official X API v2** |
| Real-time Webhook filter rules & WebSocket streams | `/oapi/tweet_filter/*`, `/oapi/x_user_stream/*` | **Launching in V2 (cached polling live)** | Use 50%-off cached REST polling on `/twitter/user/last_tweets` or OR-grouped `advanced_search` today while native V2 Webhooks/SSE launch |
| Account balance / profile check endpoint | `GET /oapi/my/info` | Use `/v1/account` | Call free `GET /v1/account` (credits, QPS/search RPM limits, tier) or inspect `X-Credits-Remaining` |
| Long-form article & niche read routes | `/twitter/article`, `/twitter/user/followers_ids`, `/twitter/user/check_follow_relationship`, `/twitter/community/moderators`, `/twitter/community/get_tweets_from_all_community` | Not in current release | Specialized article extractor or **Official X API v2** |

---

## Pricing & Payment Rails

- **Free Trial:** `5,000 credits` / `14 days`, `$0`, no credit card required (`0.2 QPS / 1 conc`, `5` search calls/day including cached hits).
- **PAYG Credit Packs (non-expiring):** Starter `$10` (`1M cr`, `4 QPS / 6 conc`, search `6 RPM / 1 conc / burst 1`) · Builder `$25` (`2.55M cr`, `+2%`, `6 QPS / 8 conc`, search `12 RPM / 1 conc / burst 1`) · Growth `$50` (`5.25M cr`, `+5%`, `10 QPS / 12 conc`, search `18 RPM / 2 conc / burst 2`) · Scale `$100` (`10.8M cr`, `+8%`, `15 QPS / 16 conc`, search `30 RPM / 2 conc / burst 2`) · Volume `$250` (`30M cr`, `+20%`, `20 QPS / 20 conc`, search `45 RPM / 2 conc / burst 2`).
- **Bonuses:** First paid top-up on `$25+` packs adds `+10%` (capped at `+250,000 cr`). NOWPayments crypto adds `+5%`.
- **Payment Rails:** **Whop** (Credit/Debit Card & Apple Pay), **direct Alipay (CNY)**, **NOWPayments Crypto (`+5%`)**, and accountless **`x402` Base Mainnet USDC** (`eip155:8453`, `$0.0020/req` lookup, `$0.0060/req` feed & batch, `$0.0080/req` search, `$0` on errors or empty results; global search pool paced at Scale `30 RPM / 2 conc / burst 1`).
- **Links:** [Migration Guide](https://xfeedapi.com/docs/twitterapi-io-migration) · [Agent Playbook (`/migrate.md`)](https://xfeedapi.com/migrate.md) · [Compare Alternatives (`/vs`)](https://xfeedapi.com/vs) · [kaitoeasyapi Apify Alternative](https://xfeedapi.com/docs/kaitoeasyapi-apify-alternative) · [n8n, Dify & MCP Guide](https://xfeedapi.com/docs/n8n-dify-twitter-api-migration) · [Pricing](https://xfeedapi.com/pricing) · [OpenAPI 3.1](https://xfeedapi.com/openapi.json)
