---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-12-08
---

# Daily Trader Evaluation — 2026-12-08

> **STATUS: BLOCKED — STUB REPORT**
> This run encountered two hard blockers before any scan or backtest could be completed. Details below. This file is committed so the failure is visible and can be triaged.

---

## Blockers

### 1. Trader Pipeline Missing (`agents/src/trader/`)

The scheduled task assumes a `trader` CLI at `agents/src/trader/cli.py` with `trader research` and `trader scan` subcommands. This path **does not exist** in the repository.

```
agents/src/
└── firefly/   ← only module present
```

**Impact:** Tasks 3–5 (scan, rerank, FOM) could not run. No `scan-2026-12-08.json` data was produced (stub JSON written at `agents/outputs/scan-2026-12-08.json`).

**Resolution needed:** Implement `agents/src/trader/` with orchestrator, schemas, agents, and CLI matching the interface assumed by this scheduled task. See the task prompt for the expected CLI contract:
- `trader scan --tickers <comma-list> --window 7 --skip-wiki` → outputs `agents/outputs/scan-<date>.json`
- `trader research <ticker>` → single-ticker deep dive
- Env flags: `LLM_BACKEND=anthropic|disabled`, `TRADER_OFFLINE=1`

### 2. yfinance Blocked by Remote Env Proxy

```
Cookie fetch from fc.yahoo.com failed (ConnectionError)
CONNECT tunnel failed, response 403
```

All eight tickers in the seed watchlist returned either 403 errors or empty DataFrames. The remote execution environment's network proxy blocks outbound HTTPS to `fc.yahoo.com` and `query1.finance.yahoo.com`.

**Impact:** Task 2 (backtest prior recommendations) could not run. No realized price data was obtained.

**Resolution options (pick one):**
- Use an alternative data source reachable through the proxy (e.g., Alpha Vantage, Polygon.io, or a first-party data feed accessible via `gh api` or an MCP connector).
- Configure the remote environment's network allowlist to permit Yahoo Finance.
- Add a fallback `TRADER_OFFLINE=1` path in `yfinance_client.py` that reads from a cached daily CSV committed to `agents/data/prices/`.

---

## Run State

| Task | Status | Notes |
|------|--------|-------|
| 1. Determine watchlist | Seeded | No prior file; core 8 tickers used |
| 2. Backtest prior | Blocked | yfinance proxy 403 |
| 3. Run today's scan | Blocked | Trader CLI missing |
| 4. Rerank watchlist | Blocked | Depends on task 3 |
| 5. Reevaluate FOM | Blocked | Depends on task 3 |
| 6. Write outputs | Partial | Stub files committed |

---

## Seed Watchlist (First Run)

No prior `daily-trader-*.md` exists, so the watchlist is seeded from the task-specified core set, capped at 15. No tickers were surfaced from recent wiki synthesis pages (those are RF/satellite/Polkadot/defense-tech focused, not equities).

| # | Ticker | Sector | Why Included |
|---|--------|--------|-------------|
| 1 | NVDA | Semiconductors | AI infrastructure anchor |
| 2 | AAPL | Consumer Tech | Broad market bellwether |
| 3 | TSLA | EV / Energy | High-beta signal ticker |
| 4 | MSFT | Cloud / AI | Azure + Copilot revenues |
| 5 | AMD | Semiconductors | GPU competition proxy |
| 6 | GOOGL | AI / Ads | Search + Gemini monetization |
| 7 | META | Social / AI | Llama + ad platform |
| 8 | AMZN | Cloud / E-com | AWS + retail cycle |

---

## Yesterday's Backtest

**N/A — first run, no prior predictions to score.**

Hit rate: —  
Mean realized return: —

---

## Today's Scan Verdicts

**N/A — trader CLI missing.**

---

## Reranked Watchlist

**N/A — blocked.** When the pipeline is operational, tier-1/tier-2 split will use:

```
forward_score  = thesis.confidence × sizing_sigma
backward_score = recent_hit_rate  (rolling 5-day)
combined_rank  = 0.6 × forward_score + 0.4 × backward_score
```

Tier-1: top 5 by combined_rank. Tier-2: next 5. Drop the rest.

---

## FOM (Figure of Merit) Formula

FOM is defined as a composite score per ticker:

```
FOM = 0.4 × confidence
    + 0.3 × normalized_sizing_sigma
    + 0.2 × recent_hit_rate
    + 0.1 × news_momentum
```

Each component is normalized to [0, 1] within the current watchlist cohort:
- **confidence**: LLM thesis confidence (0–1 from scan output)
- **normalized_sizing_sigma**: position-size signal normalized by cohort max
- **recent_hit_rate**: fraction of last 5 days where direction prediction was correct
- **news_momentum**: news scout signal (0 = no coverage, 1 = strong positive/directional coverage)

**FOM table: N/A — scan data unavailable this run.**

This formula should be iterated on once real scan data flows. Suggested future refinements:
- Add a volatility-adjusted return weight (realized α vs. beta)
- Incorporate sector rotation signal from macro wiki synthesis
- Track FOM correlation with realized 5-day returns to recalibrate weights quarterly

---

## Open Questions / Things to Revisit Tomorrow

1. **Implement `agents/src/trader/`**: minimum viable version needs `orchestrator.py`, `cli.py` with `scan` subcommand, a `yfinance_client.py` with offline fallback, and a stub `news_scout` agent.
2. **Proxy allowlist or data source swap**: decide whether to allowlist Yahoo Finance or switch to an alternative API.
3. **Backtest baseline**: once price data flows, run a 30-day historical backtest on the seed watchlist to establish baseline hit rate before live predictions matter.
4. **Wiki tickers to watch**: none of the current synthesis pages are equity-focused, but Palantir (PLTR) was prominently covered in the 2026-08-07 log entry — consider adding it to the next watchlist alongside the core 8.
5. **FOM weight calibration**: weights (0.4/0.3/0.2/0.1) are assumed priors. Backtest data is needed to validate them.

---

*Scan artifact: `agents/outputs/scan-2026-12-08.json` (stub — gitignored, not in wiki)*
