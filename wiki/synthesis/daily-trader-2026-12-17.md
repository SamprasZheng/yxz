---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-12-17
status: stub-blocked
---

# Daily trader run — 2026-12-17 (STUB: blocked)

Analysis only; no orders or money movement.

## What blocked this run

- `agents/src/trader/` does **not exist** in the repo (only `agents/src/firefly/`). There is no orchestrator, `trader` CLI (`research`/`scan`), or `tools/yfinance_client.py`, so steps 3 (scan) could not run, even in the `LLM_BACKEND=disabled TRADER_OFFLINE=1` fallback.
- No prior `wiki/synthesis/daily-trader-*.md` exists, so there are no yesterday predictions to backtest (step 2 is empty — this is the first run).
- No data was fabricated: no scan verdicts, hit rates or FOM values are reported.

## Seed watchlist (for the next run, unranked)

NVDA, AAPL, TSLA, MSFT, AMD, GOOGL, META, AMZN (core set; the 10 most recent synthesis pages are ODC/space/Polkadot/LLM topics and reference no tradable tickers beyond what is listed).

## FOM formula (to iterate)

`FOM = 0.4*confidence + 0.3*normalized_sizing_sigma + 0.2*recent_hit_rate + 0.1*news_momentum`, each component normalized to [0,1]. Tier-1 = top 5 by FOM, tier-2 = next 5, drop the rest; cap watchlist at 15.

## Open questions / next steps

1. Was the trader pipeline meant to live on another branch or repo? Land `agents/src/trader/` (orchestrator, schemas, `cli.py`, `tools/yfinance_client.py`) on `main`, or point the routine at the right location.
2. Once it exists, tomorrow's run will treat the seed list above as "yesterday's watchlist" only if a scan output is saved; first real backtest needs a day of recorded predictions.
