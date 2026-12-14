---
name: x-list-and-community-feed
description: Read X (Twitter) list timelines, list members, and X Community posts and members through the twitterapi.io REST API, with no X login or browser cookies. Use when the user curates accounts in an X list, wants a digest of a list or community over a time window, or wants to know who is in a list or community.
license: MIT
compatibility: Needs network access to https://api.twitterapi.io and the TWITTERAPI_IO_API_KEY environment variable.
metadata:
  author: twitterapi.io
  version: "1.0"
  docs: https://docs.twitterapi.io
---

# X lists and communities

## When to use

- "Digest everything my 'AI researchers' list posted today", "who is in this list", "what is this
  community talking about this week".
- Get the list ID from a list URL (`x.com/i/lists/<listId>`) and the community ID from
  `x.com/i/communities/<community_id>`.

## Setup

1. Get an API key at https://twitterapi.io/dashboard?utm_source=claude_skill&utm_medium=x-list-and-community-feed and put it in the environment:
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

The twitterapi.io MCP server (`https://mcp.twitterapi.io/mcp`) does not cover lists and Communities yet, so use the REST calls below even when it is connected.

## The calls

| Need | Path | Items |
| --- | --- | --- |
| List posts in a time window | `/twitter/list/tweets?listId=<id>&sinceTime=<unix>&untilTime=<unix>` (`includeReplies=true` to add replies) | `tweets[]`, up to 20 per page, newest first |
| List members | `/twitter/list/members?list_id=<id>` | `members[]`, 20 per page |
| Community info | `/twitter/community/info?community_id=<id>` | one object (20 credits per call) |
| Community posts | `/twitter/community/tweets?community_id=<id>` | `tweets[]`, 20 per page, newest first |
| Community members | `/twitter/community/members?community_id=<id>` | `members[]`, 20 per page |
| Search across all communities | `/twitter/community/get_tweets_from_all_community?query=<q>&queryType=Latest` | `tweets[]` |

Note the parameter spelling: list posts take `listId`, list members take `list_id`, and community
calls take `community_id`.

## Digest recipe

1. Set `sinceTime` to the start of the window (unix seconds) and page `list/tweets` until a page is
   empty or `has_next_page` is false.
2. Trim each tweet, then group by author and by theme. Lead with the highest-engagement posts and
   link each by `url`.
3. Say the window, the number of posts read, and the number of authors who posted.

## Cost

Post reads are billed per tweet returned (15 credits, $0.15 per 1,000 tweets; minimum 15 credits per
request). See https://twitterapi.io/pricing for member and community endpoints.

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
