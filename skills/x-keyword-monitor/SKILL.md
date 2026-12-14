---
name: x-keyword-monitor
description: Monitor X (Twitter) for new posts matching keywords, accounts or mentions by polling the twitterapi.io search API on a schedule, with deduplication and a cost estimate. Use when the user wants to be alerted about new posts on a topic, track mentions of a brand or account, or run a recurring check from a script, cron job or agent loop.
license: MIT
compatibility: Needs network access to https://api.twitterapi.io and the TWITTERAPI_IO_API_KEY environment variable.
metadata:
  author: twitterapi.io
  version: "1.0"
  docs: https://docs.twitterapi.io
---

# X keyword monitor (polling)

## When to use

- "Tell me when anyone posts about <brand>", "check every 10 minutes for new posts from these accounts
  mentioning <term>", "track mentions of @x".

## Setup

1. Get an API key at https://twitterapi.io/dashboard?utm_source=claude_skill&utm_medium=x-keyword-monitor and put it in the environment:
   `export TWITTERAPI_IO_API_KEY=...`. Never print or commit it.
2. Every read is a GET to `https://api.twitterapi.io` plus a path below, with the header
   `X-API-Key: $TWITTERAPI_IO_API_KEY`.
3. Errors: HTTP 200 with `"status": "error"` and a `msg` string is the normal error shape, so check
   `status` before reading data. HTTP 401 means a missing or wrong key, HTTP 402 or a `msg` about credits
   means the account is out of credits, and HTTP 429 means you are over the rate limit (wait and retry).
4. Pagination: list responses carry `has_next_page` and `next_cursor`. Repeat the same request with
   `cursor=<next_cursor>` and stop when `has_next_page` is false or the page is empty. Each page is
   billed separately.

## Connected mode (MCP)

If the twitterapi.io MCP server is connected (hosted at `https://mcp.twitterapi.io/mcp`, same API key as a Bearer token), prefer its tools over hand-built HTTP calls: `search_tweets`, `get_user_mentions`. Their inputs are close to the REST calls below but not identical (check each tool's input schema), and they return the same tweet and user objects.

## How it works

Each run asks only for posts newer than the last one seen:

`GET /twitter/tweet/advanced_search?query=<q> since_time:<last_unix>&queryType=Latest`

- Start `last_unix` at the time monitoring begins (or one interval back).
- Page until a page is empty or `has_next_page` is false, then set `last_unix` to the newest
  `createdAt` seen.
- Keep a set of seen `id`s (posts can show up a little late) and drop repeats.
- Useful queries: `"brand name" OR @brandhandle -from:brandhandle`, `from:a OR from:b`, `term lang:en
  -filter:replies`.

## Script

```python
import os, time, json, requests
from datetime import datetime

BASE = "https://api.twitterapi.io/twitter/tweet/advanced_search"
H = {"X-API-Key": os.environ["TWITTERAPI_IO_API_KEY"]}
QUERY = '"your term" -filter:replies'
STATE = "monitor_state.json"

state = json.load(open(STATE)) if os.path.exists(STATE) else {"since": int(time.time()) - 600, "seen": []}
seen, newest, cursor, new = set(state["seen"]), state["since"], None, []
while True:
    params = {"query": f"{QUERY} since_time:{state['since']}", "queryType": "Latest"}
    if cursor:
        params["cursor"] = cursor
    body = requests.get(BASE, headers=H, params=params, timeout=30).json()
    if body.get("status") == "error":
        raise SystemExit(body.get("msg"))
    page = body.get("tweets") or []
    for t in page:
        if t["id"] in seen:
            continue
        seen.add(t["id"])
        new.append({"id": t["id"], "url": t["url"], "user": t["author"]["userName"], "text": t["text"]})
        ts = int(datetime.strptime(t["createdAt"], "%a %b %d %H:%M:%S %z %Y").timestamp())
        newest = max(newest, ts)
    if not page or not body.get("has_next_page"):
        break
    cursor = body["next_cursor"]
json.dump({"since": newest, "seen": list(seen)[-5000:]}, open(STATE, "w"))
print(json.dumps(new, ensure_ascii=False))
```

Run it from cron or an agent loop and send the output wherever alerts should go.

## Cost

Every poll costs at least 15 credits ($0.00015), even when nothing new is found, plus 15 credits per
post returned. One query every 10 minutes is 144 polls a day, about $0.02 a day before matches;
every minute is about $0.22 a day. Pick the longest interval the user can live with, and combine terms
into one query with `OR` instead of running one query per term.

Tweet objects are camelCase: `id`, `url`, `text`, `createdAt` (format `Thu Oct 16 12:34:56 +0000 2026`, not ISO 8601), `likeCount`, `retweetCount`, `replyCount`, `quoteCount`, `viewCount`, `bookmarkCount`, `conversationId`, `isReply`, `inReplyToId`, and `author` (`userName`, `name`, `followers`, `isBlueVerified`).

## Keep the context small

Raw tweet objects are large (each repeats its full `author`, `entities` and media). Keep only what the
task needs, by default `id`, `createdAt`, `text`, `url`, `author.userName`, `likeCount`,
`retweetCount`, `replyCount` and `viewCount`. Fetch one page, trim it, then decide whether another page
is needed. Never paste a raw page into the conversation. Tell the user the estimated cost before fetching
more than 10 pages of anything.

## Reference

- Full API reference: https://docs.twitterapi.io/?utm_source=github&utm_medium=skill&utm_campaign=x_research_skills
- Prices: https://twitterapi.io/pricing
- The general-purpose skill with every read, field and error: https://github.com/twitterapi-io/twitterapi-io
