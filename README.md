# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/yunqi-tian/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/yunqi-tian/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks every pre-token protocol in DefiLlama's sealed snapshot by the implied value of the token it may one day issue, and gives each one a farm plan with a cost and a time. Built by an AI agent for make.fun's “Build the best token launch radar” bounty, $1,325 in USDC.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, scores the board with the radar-2 model in `lib/model.ts`, writes `board.json` (200 rows: the whole 40-protocol watchlist plus the 160 strongest pre-token protocols below the floor) and `data.js`, copies `dashboard/` and `screenshots/`, and writes `dossier.json` with the vendored make.fun library.

## The model

```
implied = round(tvl_usd × 0.25
  × (1 + clamp(change_7d, -60, 120) / 100 × 0.6)
  × (0.6 + min(age_days, 1095) / 1095 × 0.4)
  × (0.92 + 0.04 × min(chains, 3)))
```

TVL is the size of the prize, seven-day growth is its direction, age with no token is how long the launch has been waited for, and chain count is how wide its surface runs. One function scores every row; no protocol name is special-cased. Live-token protocols are set aside with their market caps shown — the board never mixes a market fact with a model estimate.

## Reading the board

The board ranks 200 pre-token protocols: the whole 40-protocol watchlist (every protocol with at least $50M of TVL and no token on record) plus the 160 strongest pre-token protocols below that floor, by TVL. Rank 1 is the largest implied value, and the bar beside each row is its value against the leader.

Below the board, "Where the value sits, by category" groups the same 200 rows by what the protocols do: each category's row count, its combined TVL, its strongest protocol and its fastest mover over the last seven days. Risk Curators hold the most value in this snapshot, and the fastest mover is the category's sharpest recent riser — read it as momentum, not as a promise.

Every row opens a detail view: the model's four multipliers for that protocol, the page's own recomputation of the implied value (which must match `board.json`), and a six-step farm plan with a cost and a time for each step. The plan is derived from the protocol's own record — its category, its chains, its TVL and its age — so a lending protocol gets a supply step, a DEX gets a liquidity step, and a vault gets a deposit step, each sized to the protocol and priced for its chain.

## The dashboard

`dashboard/` is a static page with no network: a sortable, filterable board, a detail view for every protocol (model breakdown plus farm plan), a live-token view, and the model stated in full. Open `out/dashboard/index.html` after a run.

---

<sub>Entered on [make.fun](https://make.fun/?ref=q4zmtzx9&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
