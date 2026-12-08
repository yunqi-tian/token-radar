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

## The dashboard

`dashboard/` is a static page with no network: a sortable, filterable board, a detail view for every protocol (model breakdown plus farm plan), a live-token view, and the model stated in full. Open `out/dashboard/index.html` after a run.

---

<sub>Entered on [make.fun](https://make.fun/?ref=q4zmtzx9&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
