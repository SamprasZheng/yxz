---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-12-22
status: stub-blocked
---

# Daily trader run — 2026-12-22 (STUB: blocked)

The scheduled daily-trader routine could not run its pipeline. This stub records why, so the failure is visible. Analysis only; no orders or money movement were attempted.

## Blockers

1. **Trader package missing.** `agents/src/trader/` (orchestrator, schemas, `cli.py`, `tools/yfinance_client.py`) does not exist on `main`. `agents/src/` contains only `firefly/`. There is no `trader research` or `trader scan` CLI.
2. **No prior report.** No `wiki/synthesis/daily-trader-*.md` exists, so there is no yesterday watchlist or predicted direction to backtest.
3. **`yfinance` is not installed** in this remote environment.

Because of this, the backtest, scan, rerank and FOM steps were not run, and no numbers are fabricated below.

## Sections (not computed)

- Yesterday's backtest table: n/a (no prior calls exist)
- Today's scan verdicts: n/a (scan not run, and no offline fallback exists because the package is absent)
- Tier-1 / tier-2 watchlist: n/a. Proposed seed for the first real run: NVDA, AAPL, TSLA, MSFT, AMD, GOOGL, META, AMZN
- FOM table: n/a

## FOM formula (for future runs)

`FOM = 0.4*confidence + 0.3*normalized_sizing_sigma + 0.2*recent_hit_rate + 0.1*news_momentum`, with each component normalized to [0,1].

## Open questions for tomorrow

- Was the trader pipeline meant to live on another branch or repo? Should the routine target it, or should it be added to `agents/src/trader/`?
- Add `yfinance` to `agents/pyproject.toml` once the package exists.
- Confirm the Anthropic backend credentials are available in the routine environment.
