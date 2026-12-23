---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-12-23
status: stub-blocked
---

# Daily trader report — 2026-12-23 (STUB: blocked)

No backtest, scan, rerank or FOM was run today. The run is blocked, and no figures below are invented.

## Blocker
- `agents/src/trader/` does not exist in this repo. `agents/src/` contains only `firefly/`.
- No `trader` CLI exists (`trader research` and `trader scan` are unavailable). There is no `yfinance_client.py` and no orchestrator.
- No prior `wiki/synthesis/daily-trader-*.md` exists, so there is no yesterday watchlist to backtest.
- Nothing was run, including the offline fallback, because there is no pipeline to stub.

## Sections (all empty)
- Yesterday's backtest: n/a (no prior predictions)
- Today's scan verdicts: n/a
- Tier-1 / tier-2 watchlist: n/a. Seed set for when the pipeline lands: NVDA, AAPL, TSLA, MSFT, AMD, GOOGL, META, AMZN.
- FOM table: n/a

## FOM definition (for future runs)
`FOM = 0.4*confidence + 0.3*normalized_sizing_sigma + 0.2*recent_hit_rate + 0.1*news_momentum`, with each component normalized to [0,1].

## Open questions for tomorrow
- Should the trader pipeline (`agents/src/trader/`) be added? It may live on another branch or repo, or may never have been committed.
- Until it exists, this routine can only produce stubs. Consider pausing it or pointing it at the right source.
