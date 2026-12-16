Kalshi MCP server (plus Polymarket US and Novig) — quant tools for AI agents: EV, Kelly, combo pricing, arbitrage. Hosted endpoint + full tool list: https://predictionmarketspicks.com/mcp?utm_source=github&utm_medium=repo&utm_campaign=mcp-readme

# PredictionMarketsPicks MCP

**Canonical home:** [predictionmarketspicks.com/mcp](https://predictionmarketspicks.com/mcp?utm_source=github&utm_medium=repo&utm_campaign=mcp-readme) — docs, setup, the live wall and the per-tool track record. This repo is the bridge and the offline calculators; the server lives on the site.

[![npm](https://img.shields.io/npm/v/@predictionmarketspicks/mcp)](https://www.npmjs.com/package/@predictionmarketspicks/mcp)
[![mcp MCP server](https://glama.ai/mcp/servers/predictionmarketspicks/mcp/badges/card.svg)](https://glama.ai/mcp/servers/predictionmarketspicks/mcp)
[![M8ven Verified](https://m8ven.ai/badge/mcp/predictionmarketspicks-mcp-1enswv?variant=verified&v=0422870dff2e78a45472abf4ab88861e)](https://m8ven.ai/mcp/predictionmarketspicks-mcp-1enswv?s=readme)
[![GitHub stars](https://img.shields.io/github/stars/predictionmarketspicks/mcp?style=social)](https://github.com/predictionmarketspicks/mcp/stargazers)

Your AI can read a Kalshi price. This does the math on it: which venue is cheapest after fees, whether the price is +EV, how much to put on it, and how our models have actually done. Ask about any topic and it finds the market on Kalshi and Polymarket US.

**Kalshi MCP server (plus Polymarket US and Novig) — quant tools for AI agents: EV, Kelly, combo pricing, arbitrage.** 44 tools on the main endpoint, 39 of them free with no key. It prices and sizes positions: it does not place trades and it does not read an account.

A hosted **Model Context Protocol** server that gives AI agents quant tools for **Kalshi** and **Polymarket** prediction markets — expected value, Kelly sizing, Bayesian updating, probability conversion, cross-platform price gaps, Fed rate odds, Kalshi's 15-minute markets and perps (with liquidation estimates), live edge signals, and the in-season NFL model: power ratings, win probability, The Ladder, the weekly prop board and game/prop edges.

**The quant layer for Kalshi's official MCP.** Kalshi's own server (`https://api.elections.kalshi.com/mcp`, launched 2026-11-06) reads Kalshi: markets, prices, your account. This one prices what it reads — expected value, Kelly sizing, correlation-aware combos, Fed odds and a graded track record — and runs alongside it. Use both in one client:

```json
{
  "mcpServers": {
    "kalshi": { "url": "https://api.elections.kalshi.com/mcp" },
    "predictionmarketspicks": { "url": "https://predictionmarketspicks.com/api/mcp/mcp?via=npm" }
  }
}
```

Not affiliated with or endorsed by Kalshi. What Kalshi's server covers and what to add: [predictionmarketspicks.com/articles/kalshi-official-mcp-server-what-it-covers-and-what-to-add](https://predictionmarketspicks.com/articles/kalshi-official-mcp-server-what-it-covers-and-what-to-add?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme)

**Every signal our engines publish is graded against the market that priced it — per tool, wins and losses both, including the engines that lose money.** The live record: [predictionmarketspicks.com/track-record](https://predictionmarketspicks.com/track-record?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme)

- **Endpoint (Streamable HTTP):** `https://predictionmarketspicks.com/api/mcp/mcp?via=npm`
- **Registry name:** `com.predictionmarketspicks/quant` ([MCP registry](https://registry.modelcontextprotocol.io))
- **44 tools** on the main endpoint (`/api/mcp/mcp`), **49** across the two hosted servers: the fantasy-draft server adds `adp_market_gaps`, `best_available`, `compare_players`, `draft_board` and `who_do_i_draft`. 39 of the 44 on the main endpoint are free with no key. Counts read from the live `tools/list` on 2026-12-15.
- **Fantasy draft landing page:** [predictionmarketspicks.com/draft](https://predictionmarketspicks.com/draft?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme) — the eight draft tools, connect instructions, and the model behind the board. During the season all eight answer week-by-week NFL market questions instead of draft questions.

## See it work

```text
# live output, Dec 14, 2026 10:51 AM ET — market_search {"q": "super bowl", "limit": 4}
Kalshi: Pro Football Champion (2026-27) — San Francisco 30¢ · Buffalo 16¢ · Chicago 11¢ · 24h volume 7,056,161 contracts · closes Feb 13, 2029
Kalshi: Pro Football Championship Game Matchup (Championship Game (2026-27)) — Buffalo vs San Francisco 17¢ · Kansas City vs San Francisco 10¢ · Cincinnati vs San Francisco 8¢ · 24h volume 380,287 contracts · closes Feb 21, 2027
Polymarket US: Pro Football Champion 2027 — 49ers 30¢ · Bills 16¢ · Bears 12¢ · closes Feb 28, 2027
Polymarket US: Pro Football Championship Matchup — CIN Bengals vs SF 49ers 24¢ · DEN Broncos vs CHI Bears 6¢ · DEN Broncos vs SF 49ers 6¢ · closes Feb 28, 2027
Prices are the cost to buy YES right now (the ask), read live per search; fees not included. Not the same contract across venues unless the titles say so.
PolymarketPartner: PredictionMarketsPicks is a paid Polymarket partner. Polymarket US prices are shown for information.

# live output, Dec 14, 2026 10:51 AM ET — fed_rate_odds {}
Fed rate odds — Jan 26–27, 2027 (44 days out): hold 20%, hike 79%, cut 1% — Kalshi's raw prices sum to 103%, scaled to 100. Market-implied, from Kalshi; raw prices: hold 21%, hike 81%, cut 1%.
  Jan 26–27, 2027: hold 21%  hike 81%  cut 1%
  Mar 16–17, 2027: hold 40%  hike 57%  cut 8%
  Apr 27–28, 2027: hold 68%  hike 20%  cut 15%
Polymarket US (same per-meeting question, Jan 26–27, 2027): hold 21%, hike 80%, cut 1% (as of 2026-12-14T15:43:49.022Z). Hold is 0.0pp vs Kalshi.
PolymarketPartner: PredictionMarketsPicks is a paid Polymarket partner. Polymarket US prices are shown for information.
```

[![Kalshi vs Polymarket price gaps in one question](https://img.youtube.com/vi/gye5D6neAg0/maxresdefault.jpg)](https://www.youtube.com/watch?v=gye5D6neAg0)

- **Gemini CLI:** install in one command, ask which Kalshi 15-minute markets are open. ([47s demo](https://www.youtube.com/watch?v=VCmYQQXq2bo) · [setup](https://predictionmarketspicks.com/mcp/gemini?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme))
- **Kalshi vs Polymarket, in one question:** ask where the two venues disagree, then whether they agree on the next Fed meeting. ([50s demo](https://www.youtube.com/watch?v=gye5D6neAg0) · [setup guide](https://predictionmarketspicks.com/mcp/polymarket?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme))
- **Kalshi 15-minute gold & Bitcoin + the BTC perp:** live boards and perp funding in one chat. ([48s demo](https://www.youtube.com/watch?v=VquOZ9jcHa8) · [commodity markets](https://predictionmarketspicks.com/commodity-markets?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme))
- **Claude, ChatGPT & Cursor:** paste one URL and ask. ([40s demo](https://www.youtube.com/watch?v=ulgw1yUeP-Q) · [Cursor setup](https://predictionmarketspicks.com/mcp/cursor?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme))
- **Kalshi weather edges + Kelly sizing:** forecast vs market, then the position size, in one chat. ([46s demo](https://www.youtube.com/watch?v=uafQ9UtOgwM) · [weather](https://predictionmarketspicks.com/weather?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme))

## Kalshi BTC 15-minute signals

`fifteen_min_board` is a free, read-only feed for anyone building a Kalshi BTC 15-minute bot or watching the market by hand. No key needed. It places no orders.

```text
You:   What is the Kalshi BTC 15-minute market doing right now?
Agent: calls fifteen_min_board({ "series": "btc" })
```

One call returns, for the open KXBTC15M window:

| Field | What it is |
|---|---|
| `yes_bid_cents` / `yes_ask_cents` / `yes_mid_cents` | Kalshi's two-sided price for "bitcoin finishes above the target" |
| `target_price`, `closes_et`, `window_context.seconds_left` | The strike locked at the open, the close, and the countdown |
| `settles_on` | CF Benchmarks, averaged over the window's final 60 seconds |
| `settled_up_share_last_96` | How the last 96 windows (24 hours) settled |
| `our_model` | Our one published rule (top-of-hour momentum), its last and next decision, and its live record on our own Kalshi account after fees, losses included |

Pass `"horizon": "5m"` for the 5-minute BTC, ETH, SOL and XRP windows, or omit `series` for every 15-minute series (crypto, metals, energy, currencies). The same board is live, free, on the [Kalshi BTC 15-minute odds page](https://predictionmarketspicks.com/tools/bitcoin-edge-15m?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme), and as public JSON at `https://predictionmarketspicks.com/api/tools/bitcoin-edge-15m`.

## Connect

**One click:** [Add to Cursor](https://cursor.com/install-mcp?name=predictionmarketspicks&config=eyJ1cmwiOiJodHRwczovL3ByZWRpY3Rpb25tYXJrZXRzcGlja3MuY29tL2FwaS9tY3AvbWNwIn0%3D) · [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=predictionmarketspicks&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fpredictionmarketspicks.com%2Fapi%2Fmcp%2Fmcp%22%7D) · Gemini CLI: `gemini extensions install https://github.com/predictionmarketspicks/mcp`

**Any host that speaks Streamable HTTP** (Claude Code, Claude.ai, ChatGPT, Cursor) — point it at the URL. Nothing to install:

```
claude mcp add --transport http predictionmarketspicks https://predictionmarketspicks.com/api/mcp/mcp?via=npm
```

**Hosts that only speak stdio** — this package bridges one to the other:

```jsonc
{
  "mcpServers": {
    "predictionmarketspicks": {
      "command": "npx",
      "args": ["-y", "@predictionmarketspicks/mcp"]
    }
  }
}
```

That relays the hosted server verbatim — all 44 tools on the main endpoint, live data, tool schemas and result payloads untouched. Set `PMP_API_KEY` in the server's `env` to unlock the Pro tools; without one you get the free tools at free depth.

```
npx @predictionmarketspicks/mcp            # bridge to the hosted quant server (default)
npx @predictionmarketspicks/mcp --draft    # bridge to the fantasy-draft server
npx @predictionmarketspicks/mcp --local    # 6 calculators, offline, no network at all
```

`--local` is a self-contained build of the six stateless calculators. It makes no network calls, so it runs in an air-gapped sandbox — but it cannot serve the live engines, the NFL model, or anything that reads a market.

**Other hosted surfaces** (same registry, same tool objects, different selection — no separate install):

| Server | Endpoint | Exposes |
|---|---|---|
| `com.predictionmarketspicks/quant` | `https://predictionmarketspicks.com/api/mcp/mcp?via=npm` | 44 tools |
| `com.predictionmarketspicks/fantasy-draft` | `https://predictionmarketspicks.com/api/mcp-draft/mcp?via=github` | 11 tools: the 8 draft tools (all answer in season with the week's market) plus the in-season league tools `my_league`, `start_sit` and `waiver_targets` |
| `com.predictionmarketspicks/weather` | `https://predictionmarketspicks.com/api/mcp-weather/mcp?via=github` | The 8-tool weather loop: `weather_board` (every open Kalshi daily-high strike) + `weather_settlement` + `edge_alerts` (weather feed) + the five calculators |
| `com.predictionmarketspicks/commodities` | `https://predictionmarketspicks.com/api/mcp-commodities/mcp?via=github` | The 10-tool macro & commodities desk: `fifteen_min_board`, `perps_board`, `perp_liquidation`, `commodity_edge` (gold / silver / oil / bitcoin), `fed_rate_odds`, `market_pulse`, `base_rate_gap` + three calculators |
| `com.predictionmarketspicks/elections` | `https://predictionmarketspicks.com/api/mcp-elections/mcp?via=github` | The election odds desk: `senate_map`, `race_odds`, `best_price` (every 2026 Senate, governor and House race on Kalshi), `fed_rate_odds`, `market_pulse` |
| `com.predictionmarketspicks/crypto` | `https://predictionmarketspicks.com/api/mcp-crypto/mcp?via=github` | The crypto desk: `fifteen_min_board`, `perps_board`, `perp_liquidation`, `commodity_edge` (bitcoin) + three calculators |

## Install in Hermes Agent

This repo is also a portable [Agent Plugins v1](https://agent-plugins.org/specification) package: `mcp.json` (the hosted server above, Streamable HTTP) plus the `prediction-markets` skill in `skills/`. From the Hermes plugin catalog:

```bash
hermes plugins install predictionmarketspicks
hermes plugins enable predictionmarketspicks
```

Or straight from this repository:

```bash
hermes plugins install predictionmarketspicks/mcp --no-enable
hermes plugins enable predictionmarketspicks
```

What to know before installing:

- **Network:** tool calls go over HTTPS to `predictionmarketspicks.com` only.
- **Auth:** none — no API key, no OAuth, no environment variables. A few tools are Pro and return `requires_pro: true` with an upgrade link instead of data.
- **Local access:** none. The Hermes package is `mcp.json` + a Markdown skill — no executable code runs on your machine, no file reads or writes, no shell, no credential files.
- **Updates:** nothing updates itself; the tool set is served by the remote server at runtime.
- **Server logs:** per call, the server records the tool name and server, the access tier and key id (never the key), the client name, version and user-agent family, the success, gate or error code (and the name of an invalid field), the `via` tag, a salted hash of the IP address, HMAC session ids, a hashed host user id where the host sends one, and a salted account hash for signed-in callers. It does not store call arguments, results or raw IP addresses.

Using it? A star on this repo helps other agents and directories find it.

## Install in Claude Code

The same server and skill as a Claude Code plugin (remote server, nothing runs locally):

```bash
claude plugin marketplace add predictionmarketspicks/mcp
claude plugin install predictionmarketspicks@predictionmarketspicks
```

## Install in Cursor

One click: the **Add to Cursor** link under [Connect](#connect). Or add the server to `~/.cursor/mcp.json` by hand:

```json
{
  "mcpServers": {
    "predictionmarketspicks": { "url": "https://predictionmarketspicks.com/api/mcp/mcp?via=cursor" }
  }
}
```

This repo is also a Cursor Plugin: `.cursor-plugin/plugin.json` bundles the same hosted server with the `prediction-markets` skill in `skills/`. Then ask in chat, for example: *"What is Kalshi pricing for the next Fed decision, and is Polymarket cheaper?"*

## Install in Cline

Add this entry to Cline's `cline_mcp_settings.json` (set `type` explicitly: left out, Cline treats the server as SSE):

```json
{
  "mcpServers": {
    "predictionmarketspicks": {
      "type": "streamableHttp",
      "url": "https://predictionmarketspicks.com/api/mcp/mcp?via=cline",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

It is a hosted server: nothing to clone or build, and no key.

## Install the agent skill

The same skill works in any agent that reads [Agent Skills](https://agentskills.io) (Claude Code, Cursor, Codex and others):

```bash
npx skills add predictionmarketspicks/mcp --skill prediction-markets
```

It tells the agent how to connect the server, which tool answers which question, and to quote only prices that came from a tool call.

## Tools

Free tools need no key. Pro tools read the live PMP edge engines and require a PredictionMarketsPicks API key ([$14.99/mo](https://predictionmarketspicks.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme)). Deeper results on the list-shaped tools unlock instantly and free — no key to copy, nothing to install: [unlock here](https://predictionmarketspicks.com/mcp/unlock?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme).

### Calculators — free, stateless, also available offline via `--local`

| Tool | What it does |
|---|---|
| `calculate_ev` | Expected-value edge on a contract from market price + your probability; returns edge % and a BUY / SELL / SKIP read. |
| `kelly_size` | Kelly position size (full / half / quarter / eighth) from win probability, price, and bankroll, with a risk rating. |
| `bayes_update` | Update a prior with one or more pieces of evidence; returns the posterior and the per-step chain. |
| `convert_probability` | Convert between implied probability, American odds, and decimal odds. |
| `base_rate_gap` | Compare a market price to the historical base rate for a class of events; returns the gap in points + sample quality. |
| `combo_edge` | Grade a same-game multi-leg combo: EV %, fair vs offered odds, correlation-aware joint probability, negative-correlation trap flag. |

### Markets — free

| Tool | What it does |
|---|---|
| `market_search` | Any topic: every open Kalshi event and Polymarket US market that matches, with the top contracts, the live price to buy YES and 24h volume. Venues side by side, never called the same contract. |
| `fed_rate_odds` | Live Kalshi-implied odds of a Fed rate cut, hold or hike at each remaining 2026 FOMC meeting, plus the next meeting and the current fed funds rate. |
| `fifteen_min_board` | Every Kalshi 15-minute series live — crypto, gold, silver, oil, natural gas, copper, currencies — with the open window's YES price, close time, settlement source, and how the last 96 windows settled. |
| `perps_board` | Every Kalshi perp — price, volume, open interest, max leverage, and what funding has cost a long since launch. |
| `perp_liquidation` | Where a leveraged Kalshi perp position liquidates (an estimate from Kalshi's published risk parameters), with fees and funding over the hold. |
| `weather_board` | Every open Kalshi daily-high temperature strike in 13 cities — YES price, settlement station, close time, and the NWS forecast high beside it. |

### Politics — free

| Tool | What it does |
|---|---|
| `senate_map` | Every 2026 Senate seat — holder, structure rating, forecaster ratings and the live Kalshi price, closest race first. Unpriced seats return null, never an estimate. |
| `race_odds` | Live Kalshi odds for one 2026 Senate, governor or competitive House race (by state or district, e.g. "TX-34") — every leg's price, volume and link, plus the forecaster ratings. |
| `best_price` | Where the same contract is cheapest after fees — Kalshi vs Polymarket US vs Novig — for a sports game, a 2026 race or the next Fed meeting. Ranked by price only. |

### Markets — free, depth-capped

| Tool | What it does |
|---|---|
| `find_arbitrage` | Cross-venue price gaps between Kalshi and Polymarket on the same contract. Largest gap free; whole board on Pro. |
| `market_pulse` | US macro-health composite (0–100) and regime, plus six category scores. Composite always free. |

### NFL in-season — free

| Tool | What it does |
|---|---|
| `nfl_power_ratings` | PWR for all 32 NFL teams — points per game above an average team on a neutral field, with rank and tier. |
| `nfl_win_probability` | Turn an NFL spread + total into win probability, projected score, and over/cover probability — or pass two teams to derive the spread. |
| `nfl_ladder` | The Ladder — every Kalshi strike vs our whole distribution (spreads, season wins, props) with the derived verdict: SHAPE, LOCATION or PRICED. |
| `nfl_prop_board` | This week's NFL prop prices venue by venue — every Kalshi strike vs the book consensus, DraftKings/FanDuel lines, Novig/ProphetX, and where the best price for each side actually is. |
| `nba_prop_board` | Every Kalshi NBA player-prop strike (points, rebounds, assists, threes) beside DraftKings, FanDuel, BetRivers, Fanatics, ESPN, Novig and ProphetX at the same strike — the cheapest venue per side, Kalshi fee included. Market prices only, no model. |
| `nba_game_board` | Kalshi NBA game winner, spread and total beside DraftKings, FanDuel, BetRivers, Fanatics, ESPN, Novig and ProphetX at the same line — the cheapest venue per side, Kalshi fee included. Market prices only. |
| `nba_injury_impact` | Today's NBA absences from the official injury report, and for each absent star the teammates whose minutes and stats rose without him (with sample sizes), beside today's Kalshi prop prices. |
| `ladder_arb` | Ladder Arb Scanner — Kalshi college football + NFL spread/total ladders priced out of order on the same side of the same game: locked arbitrage (buy the low strike, sell the high one) and crossed-mid inversions with the resting orders that capture them. |
| `explain_game` | Why our model prices one NFL game where it does — Kalshi's price and line, our win probability, the model's lean in points, each team's power rating and the QB gate. |
| `explain_prop` | Why one NFL player prop is a call — the YES/NO side and its Kalshi price, the tier, our projection against the threshold, and whether it is a published PLAY or held at WATCH. |
| `explain_ladder` | Why The Ladder reads one NFL strike ladder — a game's spread, a team's season win total or a player's prop — the way it does: which way our curve leans or how its shape differs from Kalshi's, where Kalshi's ladder centres beside our projection, and every strike with our number where we publish one. |

### NHL — free

| Tool | What it does |
|---|---|
| `nhl_edge` | Goal Light — every NHL game and player contract priced against Kalshi, with the book consensus beside it and a 10,000-season simulation for the futures board. |
| `track_record` | Our graded record per engine (bitcoin, gold, silver, oil, weather, NHL) plus the daily editorial call: W-L, net P/L, a 95% win-rate range and the current model era. WATCH calls are reported apart. |
| `my_league` | Your Sleeper league by username — each starter beside every Kalshi prop strike on him this week, with the best price per side, opponent, kickoff and OUT/QB-gate flags. Market data only. |
| `start_sit` | Two to four players side by side — the median Kalshi is pricing for each stat, read off his own strike ladder, plus his anytime-TD price. Market prices only; the call stays yours. |
| `waiver_targets` | Sleeper's most-added players in the last 24 hours with what Kalshi is pricing each at — filtered to players still available in your league when you give a username. |

### Fantasy draft desk — in season

**Answering in season (free):** `player_outlook` · `explain_player` · `compare_players` · `sleepers_and_busts` — the same names, now about this week: one player's Kalshi prop strikes, why the model prices them there, two to four players side by side, and the players the market over- and underprices.

**Also answering in season (free):** `draft_board` · `best_available` · `who_do_i_draft` · `adp_market_gaps` — the week's market version of each: players ranked by the median Kalshi prices them at, the strikes where Kalshi and the book consensus are 5¢+ apart, and the props on your roster. Draft answers return with the 2027 board.

### Pro — live edge engines

`commodity_edge` · `scan_mispricings` · `nfl_edge` · `nfl_prop_edge` · `edge_alerts`

Trade tickets from the silver, gold, oil and bitcoin engines; Polymarket contracts trading away from the PMP model; NFL game and prop edges; the alerts feed. `edge_alerts` is the one hybrid: Pro keys get the feed in real time, and without a key the same feed arrives delayed 24h.

All tool descriptions and outputs use prediction-market terminology (trader / position / contract / market analysis).

## Source

This repo is the public home of the server: the manifest, the bridge, the offline calculator build, and the docs. The hosted service and its live data are operated by PredictionMarketsPicks — MIT license covers this repository, and **no install is required to use the server**.

```
npm install
npm run smoke          # offline calculator self-test, no network
npm run smoke:bridge   # bridge self-test against the hosted endpoint
npm start -- --local   # stdio server, 6 calculators
```

Or run the offline build with Docker:

```
docker build -t pmp-mcp-quant .
docker run --rm -i pmp-mcp-quant
```

## About

Built by [PredictionMarketsPicks](https://predictionmarketspicks.com/?utm_source=github&utm_medium=readme&utm_campaign=mcp-readme) — independent quant tools and edge analysis for Kalshi and Polymarket, published by The 7 Oracles. Educational analysis, not financial advice.

## License

MIT — see [`LICENSE`](./LICENSE).

Using it? A star on this repo helps other agents and directories find it.
