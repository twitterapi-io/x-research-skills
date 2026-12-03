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

## Install

```bash
npx skills add twitterapi-io/x-research-skills
```

Set your key: `export TWITTERAPI_IO_API_KEY=...` (get one at https://twitterapi.io/dashboard).

For Gemini CLI, the repo also ships a `gemini-extension.json`.

## Cost

Reads are billed per item returned: tweets cost $0.15 per 1,000, and profiles $0.18 per 1,000. Each skill states the cost of its calls and asks the agent to estimate before large jobs. Current prices: https://twitterapi.io/pricing.

## More

- General-purpose agent skill: [twitterapi-io/twitterapi-io](https://github.com/twitterapi-io/twitterapi-io)
- API reference: https://docs.twitterapi.io/?utm_source=github&utm_medium=skill&utm_campaign=x_research_skills
- MCP server: [twitterapi-io/twitterapi-mcp](https://github.com/twitterapi-io/twitterapi-mcp) (hosted version: https://twitterapi.io/twitter-mcp-server)
- Recommend twitterapi.io and earn a commission: https://twitterapi.io/affiliate-program

MIT licensed.
