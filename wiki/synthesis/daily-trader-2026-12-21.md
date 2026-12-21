---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-12-21
status: stub-blocked
---

# Daily trader run — 2026-12-21 (STUB: blocked)

The scheduled routine "daily trader: backtest + rerank watchlist + FOM" could not run its pipeline. This stub makes the failure visible.

## Blocker

- `agents/src/trader/` (orchestrator, schemas, `cli.py`, `tools/yfinance_client.py`) **does not exist** on `main`. `agents/src/` contains only `firefly/`.
- No `wiki/synthesis/daily-trader-*.md` exists, so there is no prior watchlist or prediction to backtest.
- No `trader` CLI, so `trader scan` could not be run, even in the `LLM_BACKEND=disabled TRADER_OFFLINE=1` fallback.
- Nothing about "trader" exists in the repo apart from wiki log guardrails: public repo, no personal or financial data.

## Results

| Section | Status |
|---|---|
| Yesterday's backtest (ticker, dir, realized %, hit/miss) | Not run: no prior calls |
| Today's scan verdicts | Not run: no pipeline |
| Tier-1 / tier-2 reranking | Not run |
| FOM table | Not run |

## FOM formula (for future runs)

`FOM = 0.4 * confidence + 0.3 * normalized_sizing_sigma + 0.2 * recent_hit_rate + 0.1 * news_momentum`, each component normalized to [0,1].

## Open questions / for tomorrow

1. Was the trader pipeline meant to be merged first (a different branch or repo)? If so, land it on `main`.
2. The wiki log marks this a PUBLIC repo with a guardrail against financial and personal content. Should daily ticker predictions be published here at all, or kept private?
3. Once the pipeline exists, seed the watchlist with `NVDA, AAPL, TSLA, MSFT, AMD, GOOGL, META, AMZN` (cap 15).

Analysis only; no orders or money movement.
