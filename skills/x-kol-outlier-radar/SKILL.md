---
name: x-kol-outlier-radar
description: Find X (Twitter) posts that are outperforming: posts with engagement far above the author's normal level, or fast-rising posts on a topic, using the twitterapi.io REST API. Use when the user asks which posts are going viral, which accounts are breaking out, or what is outperforming in a niche, and needs engagement velocity rather than raw counts.
license: MIT
compatibility: Needs network access to https://api.twitterapi.io and the TWITTERAPI_IO_API_KEY environment variable.
metadata:
  author: twitterapi.io
  version: "1.0"
  docs: https://docs.twitterapi.io
---

# X outlier radar

## When to use

- "Which posts about <topic> are taking off right now", "what did these 20 accounts post that did
  unusually well", "find breakout posts in my niche this week".

## Setup

1. Get an API key at https://twitterapi.io/dashboard?utm_source=claude_skill&utm_medium=x-kol-outlier-radar and put it in the environment:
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

If the twitterapi.io MCP server is connected (hosted at `https://mcp.twitterapi.io/mcp`, same API key as a Bearer token), prefer its tools over hand-built HTTP calls: `search_tweets`, `get_user_last_tweets`. Their inputs are close to the REST calls below but not identical (check each tool's input schema), and they return the same tweet and user objects.

## Two ways in

1. **Topic first.** `GET /twitter/tweet/advanced_search?query=<topic> min_faves:<floor> since_time:<unix>&queryType=Top`.
   Raise `min_faves` until a page is mostly signal. Items are in `tweets[]`.
2. **Accounts first.** For each account, `GET /twitter/user/last_tweets?userName=<handle>` (items in
   `data.tweets[]`, 20 per page, newest first). One or two pages per account is usually enough for a
   baseline.

## Scoring (do this locally, no extra calls)

- Age in hours: now minus `createdAt` (parse `%a %b %d %H:%M:%S %z %Y`).
- Engagement: `likeCount + 2*retweetCount + 2*quoteCount + replyCount`.
- Velocity: engagement / max(age_hours, 1).
- Outlier ratio (accounts first): engagement / median engagement of that author's other recent posts.
  Flag posts at 3x or more. Ignore authors with fewer than 5 posts in the sample.
- Normalise by audience when comparing authors: engagement / max(`author.followers`, 1).

Report the top posts with url, author, age, engagement, velocity and ratio, and say how many posts and
accounts the baseline used.

## Cost

Tweet reads are 15 credits per tweet returned ($0.15 per 1,000), minimum 15 credits per request. Two
timeline pages for 20 accounts is up to 800 tweets, about $0.12.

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
