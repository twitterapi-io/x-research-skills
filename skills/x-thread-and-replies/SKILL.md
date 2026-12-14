---
name: x-thread-and-replies
description: Read a full X (Twitter) conversation through the twitterapi.io REST API: the whole thread around a post, its replies sorted by relevance, recency or likes, and its quote posts. Use when the user wants to know how people responded to a post, summarise a thread, mine reply sentiment, or find the strongest counter-arguments.
license: MIT
compatibility: Needs network access to https://api.twitterapi.io and the TWITTERAPI_IO_API_KEY environment variable.
metadata:
  author: twitterapi.io
  version: "1.0"
  docs: https://docs.twitterapi.io
---

# X threads and replies

## When to use

- "Summarise this thread", "what are the replies saying", "what are the top objections under this
  post", "who quoted this and what did they add".
- Start from a post URL: the post ID is the number after `/status/`.

## Setup

1. Get an API key at https://twitterapi.io/dashboard?utm_source=claude_skill&utm_medium=x-thread-and-replies and put it in the environment:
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

If the twitterapi.io MCP server is connected (hosted at `https://mcp.twitterapi.io/mcp`, same API key as a Bearer token), prefer its tools over hand-built HTTP calls: `get_tweet_replies`, `get_tweet_quotes`, `get_tweets_by_ids`. Their inputs are close to the REST calls below but not identical (check each tool's input schema), and they return the same tweet and user objects. The MCP server does not cover thread context and time-windowed replies; use the REST calls for those.

## The calls

| Need | Path | Items |
| --- | --- | --- |
| Whole thread around a post (ancestors and the replies in that branch) | `/twitter/tweet/thread_context?tweetId=<id>` | `tweets[]`; page size is not fixed |
| Replies, sorted | `/twitter/tweet/replies/v2?tweetId=<id>&queryType=Relevance` (`Latest` or `Likes`) | `tweets[]`, up to 20 per page |
| Replies in a time window | `/twitter/tweet/replies?tweetId=<id>&sinceTime=<unix>&untilTime=<unix>` | `tweets[]`, newest first |
| Quote posts | `/twitter/tweet/quotes?tweetId=<id>` | `tweets[]`, up to 20 per page |
| The post itself | `/twitter/tweets?tweet_ids=<id>` | `tweets[]` |

Use `conversationId`, `inReplyToId` and `inReplyToUsername` on each tweet to rebuild the reply tree.

## Approach

1. Fetch the post and its `thread_context` first, to know what is being replied to.
2. For sentiment or objections, read `replies/v2` with `queryType=Likes`, which surfaces the top-liked
   replies first. Usually 2 to 5 pages are enough; say how many replies you read out of the post's
   `replyCount`.
3. Group replies into a few themes with counts and one or two quoted examples each, linking by `url`.

## Cost

These are tweet reads, billed per tweet returned (15 credits, $0.15 per 1,000 tweets; minimum 15 credits
per request). Check https://twitterapi.io/pricing for the current per-endpoint table.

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
