---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-12-20
status: stub-blocked
---

# Daily trader run — 2026-12-20 (STUB: blocked)

The run could not complete. Nothing below is a market result. Analysis only; no orders were placed.

## Blockers

1. **No trader pipeline in the repo.** `agents/src/trader/` (orchestrator, schemas, `cli.py`, `tools/yfinance_client.py`) doesn't exist. `agents/src/` contains only `firefly/`, and `main` has no `trader` code. The `trader research` and `trader scan` commands the routine calls can't run, not even in the stubbed offline mode.
2. **No prior report.** There is no `wiki/synthesis/daily-trader-*.md`, so there are no predictions to backtest. Hit rate and mean realized return are undefined.
3. **Yahoo Finance is blocked.** The session's network policy returns HTTP 403 for `query1`/`query2.finance.yahoo.com` and `guce.yahoo.com`. `yfinance` installs, but it returns no data. Realized 1-day returns are unavailable.

## Seed watchlist (no prior file)

The routine's fallback core set is `NVDA, AAPL, TSLA, MSFT, AMD, GOOGL, META, AMZN`. I didn't harvest extra tickers from recent synthesis pages. Recent pages are mostly space and radiation topics, and I didn't scan them for tickers.

| Section | Status |
|---|---|
| Yesterday's backtest | n/a (no prior file) |
| Today's scan verdicts | not run (no pipeline) |
| Tier-1 / Tier-2 rerank | not computed |
| FOM table | not computed |

## FOM formula (for future runs)

`FOM = 0.4*confidence + 0.3*normalized_sizing_sigma + 0.2*recent_hit_rate + 0.1*news_momentum`

Each component is normalized to [0,1]. The forward score for reranking is `confidence × sizing_sigma`. The backward score is the previous day's hit or miss.

## To unblock

- Add or restore `agents/src/trader/` (orchestrator, schemas, `cli.py`, `tools/yfinance_client.py`). Say where it lives if it sits on another branch or repo.
- Allow `*.finance.yahoo.com` and `guce.yahoo.com` in this environment's network settings, or give the pipeline another price source.
- Once both are fixed, tomorrow's run can write a real report. It will have no prior-day predictions to backtest, so the first real backtest comes the day after.
