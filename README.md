# X research skills

Task-focused agent skills for researching public X (Twitter) data with the twitterapi.io REST API. They need a plain API key: no X developer account, OAuth flow or browser cookies.

| Skill | What it does |
| --- | --- |
| [x-advanced-search](skills/x-advanced-search/SKILL.md) | Keyword, account, language, engagement and date-range search with paging |
| [x-kol-outlier-radar](skills/x-kol-outlier-radar/SKILL.md) | Posts outperforming their author's normal level, and fast-rising posts on a topic |
| [x-thread-and-replies](skills/x-thread-and-replies/SKILL.md) | Whole threads, replies sorted by relevance, recency or likes, and quote posts |
| [x-profile-and-followers](skills/x-profile-and-followers/SKILL.md) | Profiles, follower and following lists, follow checks and audience overlap |
| [x-list-and-community-feed](skills/x-list-and-community-feed/SKILL.md) | List timelines and members, X Community posts and members |
| [x-keyword-monitor](skills/x-keyword-monitor/SKILL.md) | Polling monitor for new posts on a keyword, account or mention, with dedup and cost estimate |

## Capabilities at a glance

Each skill works in two modes. **REST mode** needs only `TWITTERAPI_IO_API_KEY` and plain HTTP. **Connected mode** is for agents that have the twitterapi.io MCP server connected (`https://mcp.twitterapi.io/mcp`, the same key as a Bearer token); the skill then calls the MCP tools listed here.

| Task | REST endpoint | MCP tool (connected mode) |
| --- | --- | --- |
| Search posts by keyword, account, language, engagement, date | `/twitter/tweet/advanced_search` | `search_tweets` |
| An account's latest posts | `/twitter/user/last_tweets` | `get_user_last_tweets` |
| Mentions of an account | `/twitter/user/mentions` | `get_user_mentions` |
| Posts by ID | `/twitter/tweets` | `get_tweets_by_ids` |
| Replies and quote posts | `/twitter/tweet/replies/v2`, `/twitter/tweet/quotes` | `get_tweet_replies`, `get_tweet_quotes` |
| Whole thread around a post | `/twitter/tweet/thread_context` | REST only |
| Profile and "about" details | `/twitter/user/info` | `get_user_info`, `get_user_about` |
| Followers and following | `/twitter/user/followers`, `/twitter/user/followings` | `get_user_followers`, `get_user_followings` |
| Follow check between two accounts | `/twitter/user/check_follow_relationship` | REST only |
| List and Community feeds and members | `/twitter/list/*`, `/twitter/community/*` | REST only |

## Install

```bash
npx skills add twitterapi-io/x-research-skills
```

Set your key: `export TWITTERAPI_IO_API_KEY=...` (get one at https://twitterapi.io/dashboard?utm_source=claude_skill&utm_medium=x_research_skills).

Connected mode in Claude Code: `claude mcp add --transport http twitterapi https://mcp.twitterapi.io/mcp --header "Authorization: Bearer $TWITTERAPI_IO_API_KEY"`.

For Gemini CLI, the repo also ships a `gemini-extension.json`.

## Cost

Reads are billed per item returned: tweets cost $0.15 per 1,000, and profiles $0.18 per 1,000. Each skill states the cost of its calls and asks the agent to estimate before large jobs. Current prices: https://twitterapi.io/pricing.

## More

- General-purpose agent skill: [twitterapi-io/twitterapi-io](https://github.com/twitterapi-io/twitterapi-io)
- API reference: https://docs.twitterapi.io/?utm_source=github&utm_medium=skill&utm_campaign=x_research_skills
- MCP server: [twitterapi-io/twitterapi-mcp](https://github.com/twitterapi-io/twitterapi-mcp) (hosted version: https://twitterapi.io/twitter-mcp-server)
- Recommend twitterapi.io and earn a commission: https://twitterapi.io/affiliate-program

MIT licensed.
