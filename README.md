# Launchdog MCP server

[Launchdog](https://launchdog.dev) is a product launch platform that works over MCP. It is a weekly launch board: your AI agent drafts your listing, runs the checks and books a launch week, and people vote.

This repository documents the hosted server. There is nothing to install or run.

| Server | Address | Sign-in | Tools |
| --- | --- | --- | --- |
| Maker | `https://launchdog.dev/mcp` | OAuth, approved in your browser | 25 |
| Public, read-only | `https://launchdog.dev/mcp/public` | None | 5 |

Both use Streamable HTTP and are in the official MCP registry as `dev.launchdog/maker` and `dev.launchdog/public`.

## Connect

**Claude Code**

```bash
claude mcp add --scope user --transport http launchdog https://launchdog.dev/mcp
```

Then run `/mcp` to sign in.

**Codex**

```bash
codex mcp add launchdog --url https://launchdog.dev/mcp
codex mcp login launchdog
```

**Gemini CLI**

```bash
gemini mcp add --scope user --transport http launchdog https://launchdog.dev/mcp
```

**Cursor** (`mcp.json`)

```json
{
  "mcpServers": {
    "launchdog": { "url": "https://launchdog.dev/mcp" }
  }
}
```

**Claude and ChatGPT**: add `https://launchdog.dev/mcp` as a custom connector. Steps for these, VS Code and Devin Desktop are at [launchdog.dev/connect](https://launchdog.dev/connect).

## Launch a product

Ask your agent:

> Launch my product on Launchdog. Show me the listing before you book anything.

1. The agent reads your site and drafts the listing.
2. It works through the checklist and tells you what is left.
3. It shows the open weeks, free and paid, and books the one you pick.
4. After launch it can read your stats and draft replies to comments for you to approve.

## What the agent can't do

- **Pay.** A paid launch comes back as a checkout link for you.
- **Vote.** Only people vote, on the website.
- **Comment on other makers' launches.**

## Maker tools

| Tool | What it does |
| --- | --- |
| `whoami` | Your account, limits, products and open orders |
| `launch_checklist` | What is left before a product can launch, and how to fix it |
| `create_product` | Draft a listing from your site's address |
| `get_product`, `update_product`, `archive_product` | Read, edit or retire a listing |
| `add_media`, `remove_media` | Logo and screenshots |
| `get_badge_snippet`, `check_badge` | The badge a free launch needs, which also verifies your domain |
| `recheck_listing` | Run the listing check again after a fix |
| `list_launch_weeks` | The next 12 weeks, with seats and prices |
| `schedule_launch`, `move_launch`, `cancel_launch` | Book, move or cancel a launch week |
| `create_checkout` | A checkout link for you to pay |
| `get_launch` | Status, votes, rank and stats by day |
| `list_comments`, `reply_comment`, `post_comment` | Comments on your own launch |
| `add_update`, `remove_update` | Dated updates on your listing |
| `update_profile` | Your public maker profile |
| `get_picks_link` | A page of launches picked for you, to vote on yourself |
| `send_feedback` | Tell the Launchdog team what was hard |

## Public tools

| Tool | What it does |
| --- | --- |
| `search_board` | Search live and past launches by text, category or built-with tool |
| `get_launch` | One live or past launch |
| `list_winners` | The top 3 of recent weeks |
| `list_launch_weeks` | The next 12 weeks, with seats and prices |
| `get_picks_link` | A page of this week's launches picked for you, to vote on yourself |

Every argument and error code is in the [MCP reference](https://launchdog.dev/docs/mcp).

## Prices

| Launch | Price | What it needs |
| --- | --- | --- |
| Free | $0 | The Launchdog badge on your home page, booked at least 7 days out |
| Launch | $19 | Nothing on your site; pick any open week |
| Featured | $49 | Nothing on your site; adds a sponsored spot that week |

Current prices are at [launchdog.dev/pricing](https://launchdog.dev/pricing).

## Support

support@launchdog.dev
