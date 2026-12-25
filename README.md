# Market Eyes Live MCP Server

A free, read-only **Model Context Protocol (MCP) server** that returns Market Eyes Live's MELANY ratings for U.S.-listed stocks and ETFs (more than 11,000 tickers on its coverage list), plus a daily read of U.S. mortgage-rate conditions. An agent can also put a rating next to the public graded record for its tier, list the names that currently carry a tier, have a rating explained in plain words, and read the record itself.

```
https://marketeyeslive.com/mcp?src=github
```

Remote server, Streamable HTTP transport, stateless JSON responses. **No API key, no install, free: sign in once with a free Market Eyes Live account, from inside your AI app.** Full documentation: [marketeyeslive.com/mcp-server](https://marketeyeslive.com/mcp-server).

A rating is a conviction tier and a 0 to 100 composite score built from eight factor scores. Published ratings are recorded and graded daily against later market moves; the method and the record are public ([methodology](https://marketeyeslive.com/how-melany-is-tested.html), [raw feed](https://marketeyeslive.com/api/validation-status)).

## Tools

| Tool | Input | Returns |
|---|---|---|
| `get_stock_rating` | `{ "symbol": "NVDA" }` | Conviction tier (weakest to strongest: Unfavorable, Hold, Favorable, Highest Conviction; names without mature fundamentals carry Promising, Very Promising, Rising Star, Runner! or Catalyst Watch), 0 to 100 composite, the eight factor scores (valuation, quality, momentum, earnings, sentiment, catalyst, risk-adjusted, macro fit), flagged risks, theme context, as-of date, and the asset class (`stock`, `etf` or `reit`, which sets how the eight factors are labelled) |
| `compare_stocks` | `{ "symbols": ["NVDA", "AMD"] }` (2 to 5) | Side-by-side tiers, composites, and valuation, quality and momentum scores from the daily-refreshed set, with each ticker's rating page |
| `check_trade` | `{ "symbol": "NVDA", "side": "buy" }` (side optional: `buy` or `sell`) | Every `get_stock_rating` field, plus the rating's tone in one sentence and what the public graded record says about calls carrying that tier: the share that beat more than half of the other core stocks rated the same day over the following week and month, with the calls behind each figure and the 50% no skill line. The side only changes the wording. If the record cannot be read in time, the rating still comes back with a note. Research only: it never approves, rejects or places a trade |
| `list_rated_by_tier` | `{ "tier": "Highest Conviction", "limit": 10 }` (limit 1 to 25; Long Shot is accepted for Promising) | The names in the daily-refreshed set whose latest rating carries that tier, strongest composite first: symbol, company, composite, as-of date and rating page. Ratings older than five days before the newest in the set are left out and counted; the list is rebuilt at most every 30 minutes |
| `explain_rating` | `{ "symbol": "MSFT" }` | Every `get_stock_rating` field, plus what the tier word means, how to read the composite, each factor's label, what it measures and what its score reads as (strong to weak) on the label table for the asset class, and the tier's record in one sentence |
| `get_track_record` | `{}` | The public graded record: since when, how many calls, tickers and graded outcomes, and for each published tier the share of calls that beat the same day core list at one day, one week and one month. A figure is published once it holds 20 graded outcomes across 8 tickers |
| `list_jump_signals` | `{ "limit": 10 }` (limit 1 to 30) | Today's Wild Card set: U.S. stocks showing a price or volume signal whose past cases were measured on about 5,300 U.S.-listed stocks and ADRs over two years. Each card carries the signal in plain words, its age in trading days, the measured share of past cases that traded 25% and 50% higher and the share that traded 20% lower within a month, the number of cases, whether a registration that allows shares to be offered is on file with the SEC, and the stock's tier |
| `check_jump_odds` | `{ "symbol": "XYZ", "daily_volatility_pct": 3.4 }` (volatility optional) | Whether one stock is in today's Wild Card set and, if so, its card; with `daily_volatility_pct` (the standard deviation of its last 60 daily percent moves) also the base odds for stocks that volatile, with or without a signal |
| `get_setup_odds` | `{}` or `{ "setup": "gap15" }` | The fixed menu of measured price and volume setups behind the Wild Cards: for each, the share of past cases that traded 25% and 50% higher and 20% lower within a month, the number of cases, how it compared with equally volatile stocks, whether it passed the test (setups that did not pass are listed too), and how long the edge lasted |
| `get_mortgage_rate_context` | `{}` | Today's public read: 10-year Treasury yield and direction, MBS momentum, the rate environment (falling, stable or rising), and what moves mortgage rates |

All ten tools are read-only (`readOnlyHint: true`), declare an `outputSchema`, and return conforming `structuredContent` alongside the text. Every result carries `source` and a `disclaimer`; stock results also carry `links.rating_page` and `links.methodology`.

Coverage is **U.S.-listed stocks and ETFs only**. Crypto, futures, and non-U.S. listings (for example `SHOP.TO` or `BTC-USD`) return a "not covered" result. Five U.S. tickers that share their symbol with a futures contract or a coin (CORN, GOLD, WTI, BTC, ETH) are not rated, and the result says so. Class shares work in either spelling (`BRK-B` or `BRK.B`). A ticker that is not on the coverage list returns a result saying so. The tier is one of nine words (Unfavorable, Hold, Favorable, Highest Conviction, Promising, Very Promising, Rising Star, Runner!, Catalyst Watch), or null when no tier applies. ETFs and REITs are served on the same ladder, chosen by the tone of the fund's own label in the app, so most are not listed by `list_rated_by_tier`; a leveraged or inverse fund never reads above Hold.

Every signed in caller gets the rating. When Market Eyes Live has a trade plan for a ticker, the rating says so (`trade_plan` on a single rating, `has_trade_plan` in a comparison). A caller signed in with a paid Market Eyes Live account also gets the plan itself (`member_trade_plan`: the suggested entry, a staged entry where the plan has one, and the model position size), the same plan every member sees and not based on anyone's account, holdings or finances, and, from `get_stock_rating`, company figures from the SEC filings (`member_numbers`: about a dozen by default, every figure with `detail: "all"`, the income statement, balance sheet and cash flow statement with `detail: "statements"`). ETFs and REITs also carry `fund_label`, the label the app shows the fund.

## Connect

**Claude Code**:
```
claude mcp add --transport http market-eyes-live "https://marketeyeslive.com/mcp?src=github"
```

**claude.ai and the Claude desktop app**: Settings, then Connectors, then add a custom connector with URL `https://marketeyeslive.com/mcp?src=github`, leave the client ID and secret empty, then press Connect and sign in with your Market Eyes Live account.

**ChatGPT**: Plugins, then **+**, then **Add custom MCP server**, URL `https://marketeyeslive.com/mcp?src=github`, authentication OAuth with the client ID and secret empty, then sign in with your Market Eyes Live account (Plus, Pro, Business, Enterprise and Edu plans; some accounts need developer mode). Menu names may vary.

**Gemini CLI** (this repository is a Gemini CLI extension; `gemini-extension.json` points at the endpoint over Streamable HTTP):
```
gemini extensions install https://github.com/marketeyeslive/market-eyes-live-mcp
```

**Perplexity, Gemini, Grok, Mistral Le Chat**: see the [setup steps](https://marketeyeslive.com/mcp-server).

Set it up on a computer; once added, it also works in the phone apps of Claude and ChatGPT.

**Cursor** (`.cursor/mcp.json`):
```json
{ "mcpServers": { "market-eyes-live": { "url": "https://marketeyeslive.com/mcp?src=github" } } }
```

**VS Code** (`.vscode/mcp.json`):
```json
{ "servers": { "market-eyes-live": { "type": "http", "url": "https://marketeyeslive.com/mcp?src=github" } } }
```

Claude Desktop adds remote servers under Settings, then Connectors (as for claude.ai above), not in its config file.

### Signing in

Connecting and listing the tools needs no sign in. The first time the AI uses a tool, your app shows a **Connect** or **Sign in** button: sign in with a free Market Eyes Live account (Apple, Google or email), press **Allow**, and the question goes through. The app gets ratings, scores, the graded record and mortgage-rate context, and for a paid account also the trade plan and company figures described above; it cannot see your watchlist, portfolio or payment details, place trades, or change your account. Since December 21, 2026 the tools answer only after this sign in. Details: [marketeyeslive.com/mcp-server#sign-in](https://marketeyeslive.com/mcp-server#sign-in).

**Plain HTTP** (JSON-RPC 2.0; a tool call needs the access token from the sign in above, and without one it answers 401 with a sign in message):
```bash
curl -s "https://marketeyeslive.com/mcp?src=github" \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <token>' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_stock_rating","arguments":{"symbol":"AAPL"}}}'
```

## Example `structuredContent` (illustrative values)

```json
{
  "symbol": "AAPL",
  "rating_tier": "Highest Conviction",
  "composite_score": 72,
  "scale": "0-100, higher is stronger",
  "as_of": "2026-11-10",
  "asset_class": "stock",
  "factors": { "valuation": 41, "quality": 88, "momentum": 72, "earnings": 66, "sentiment": 58, "catalyst": 52, "risk_adjusted": 63, "macro_fit": 60 },
  "top_risks": ["Valuation stretched vs 5-year average"],
  "source": "Market Eyes Live",
  "disclaimer": "Algorithmic research data, not financial advice and not personalized to anyone. Market Eyes Live does not place trades.",
  "links": {
    "rating_page": "https://marketeyeslive.com/stock/AAPL?utm_source=mcp&utm_medium=agent&utm_campaign=AAPL",
    "methodology": "https://marketeyeslive.com/how-melany-is-tested.html?utm_source=mcp&utm_medium=agent&utm_campaign=methodology"
  }
}
```

## Limits

Only tool calls count; connecting, listing tools and pings are free.

- 240 tool calls per hour per user when the AI platform passes an anonymous user id (ChatGPT does), otherwise per network address.
- 3,000 per hour shared by a platform that passes no user id (for example Claude).
- 3,000 per hour shared by all callers that do not come through a platform.
- 6,000 per hour across all callers.
- Live scoring of a ticker outside the daily-refreshed set: 20 per hour per user or address, 100 per hour per platform, 150 per hour for callers that do not come through a platform, 300 per hour across all callers. This applies to `get_stock_rating`, `check_trade` and `explain_rating` alike. Live scores are reused for 12 hours.

A limit hit returns an error result that names the limit and when it resets. For higher volume, email team@marketeyeslive.com. Terms: [marketeyeslive.com/api-terms](https://marketeyeslive.com/api-terms).

## Disclaimer

Market Eyes Live provides algorithmic research data and educational tools, not financial advice. Ratings can change and are not a recommendation to buy or sell any security. Markets involve risk, including loss of principal. The server is read-only and never places trades.
