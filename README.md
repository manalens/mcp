# Manalens MCP server

[Manalens](https://manalens.dev?utm_source=github&utm_medium=listing) is the analytics and growth engine built for games. This page describes its MCP server. The server lets Claude, Cursor, ChatGPT, and other MCP clients read your game data and plan your marketing.

This repository holds the setup guide only. Manalens hosts the server, and its code is not in this repository. You need a Manalens account. See the [pricing page](https://manalens.dev/pricing?utm_source=github&utm_medium=listing).

Server URL: `https://api.manalens.dev/mcp` (Streamable HTTP)

## What you can ask

- Which post, video, or creator brought my Steam wishlists?
- Where do players quit my demo?
- How many players come back after 7 days?
- Which crashes hit the most players?
- Build a link for each creator, with UTM tags that the Steam report reads.
- Review my Steam page and list what to fix.
- Plan my marketing back from my launch date.

## Tools

The server has 20 tools in four groups. A key or connection sees only the tools that its scopes allow.

| Group | Tools |
| --- | --- |
| Read your data | `get_analytics`, `get_steam_stats`, `get_attribution`, `get_player`, `get_errors`, `describe_schema`, `execute_query` |
| Dashboards | `get_dashboards`, `save_dashboard`, `delete_dashboard` |
| Charts | `get_charts`, `preview_chart`, `save_chart`, `arrange_charts`, `delete_chart` |
| Market your game | `review_steam_page`, `campaign_link`, `plan_marketing_timeline`, `estimate_game_numbers`, `research_steam_market` |

The marketing tools read no project data. Every key and connection has them.

The server also serves 22 game marketing skills as MCP prompts. The skills are open source in [game-marketing-skills](https://github.com/manalens/game-marketing-skills).

## Connect

Choose one way to sign in.

### OAuth

Clients that support OAuth, such as Claude and ChatGPT, connect without a key. Add `https://api.manalens.dev/mcp` as a custom connector. Then sign in to Manalens, choose one project and the scopes, and allow access.

### API key

Create a key in your project under Settings, then API. The key starts with `mana_api_`. Send it as a bearer token.

Claude Code:

```bash
claude mcp add --transport http manalens https://api.manalens.dev/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "manalens": {
      "url": "https://api.manalens.dev/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Replace `YOUR_API_KEY` with your key. Do not commit a key to a repository.

## Scopes

Each key and each OAuth connection is for one project. Give it the fewest scopes that it needs.

| Scope | Allows |
| --- | --- |
| `analytics:read` | Aggregate reports, Steam numbers, and errors |
| `dashboards:read` | List and read dashboards and charts |
| `attribution:read` | Conversion and revenue attribution |
| `profiles:read` | Read players and their traits |
| `query:read` | Run SQL on raw events |
| `dashboards:write` | Create, edit, and delete dashboards and charts |

## Links

- [MCP documentation](https://docs.manalens.dev/mcp/overview)
- [Game marketing tools](https://docs.manalens.dev/mcp/marketing-tools)
- [Server card](https://manalens.dev/.well-known/mcp/server-card.json)
- Support: support@manalens.dev

## License

The text in this repository is MIT licensed. See [LICENSE](LICENSE).
