---
name: x-profile-and-followers
description: Look up X (Twitter) profiles, follower and following lists, follow relationships, and audience overlap between accounts through the twitterapi.io REST API. Use when the user asks who an account is, who follows it, whether two accounts follow each other, or how much two audiences overlap, and the agent must keep cost in check on large accounts.
license: MIT
compatibility: Needs network access to https://api.twitterapi.io and the TWITTERAPI_IO_API_KEY environment variable.
metadata:
  author: twitterapi.io
  version: "1.0"
  docs: https://docs.twitterapi.io
---

# X profiles and followers

## When to use

- "Who is @x", "list the followers of @y", "does @a follow @b", "how many of @a's followers also follow
  @b", "find the people with the largest follower counts who follow @z".

## Setup

1. Get an API key at https://twitterapi.io/dashboard?utm_source=claude_skill&utm_medium=x-profile-and-followers and put it in the environment:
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

If the twitterapi.io MCP server is connected (hosted at `https://mcp.twitterapi.io/mcp`, same API key as a Bearer token), prefer its tools over hand-built HTTP calls: `get_user_info`, `get_user_about`, `get_user_followers`, `get_user_followings`. Their inputs are close to the REST calls below but not identical (check each tool's input schema), and they return the same tweet and user objects. The MCP server does not cover the follow-relationship check; use the REST calls for those.

## The calls

| Need | Path | Items |
| --- | --- | --- |
| Profile | `/twitter/user/info?userName=<handle>` | `data` (one object) |
| Followers | `/twitter/user/followers?userName=<handle>` | `followers[]`, about 200 per page |
| Following | `/twitter/user/followings?userName=<handle>` | `followings[]`, about 200 per page |
| Follow relationship | `/twitter/user/check_follow_relationship?source_user_name=<a>&target_user_name=<b>` | `data.following`, `data.followed_by` |

An unknown handle on `/twitter/user/info` returns HTTP 200 with `status: "error"` and
`msg: "user not found"` (never 404).

Profile fields: `id`, `name`, `userName`, `description`, `location`, `followers`, `following`,
`statusesCount`, `createdAt`, `isBlueVerified`, `protected`. Follower rows are snake_case: `id`,
`screen_name`, `name`, `followers_count`, `following_count`, `created_at`, `verified`.

## Audience overlap

1. Read both profiles first and check `followers`. Estimate pages as followers / 200 and cost before
   starting.
2. If both lists fit the budget, page both, collect follower `id`s into sets, and report the
   intersection size, the overlap as a share of the smaller audience, and the top shared followers by
   `followers_count`.
3. If an account is too large, sample the first N pages (the newest followers) and say the overlap is
   for that sample. For a handful of specific pairs, `check_follow_relationship` is cheaper than paging.

## Cost

- Profile: 18 credits per user ($0.18 per 1,000 profiles).
- Followers and following: 1 to 3 credits per user returned, in per-page tiers; a full 200-row page is
  200 credits ($0.002). A 1,000,000-follower account is about 5,000 pages, around $10, so confirm first.
- Follow relationship: 100 credits ($0.001) per call.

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
