---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-11-28
---

# Daily Trader Evaluation — 2026-11-28

> **STATUS: STUB REPORT — two critical blockers prevented a live scan. See §Blockers.**

---

## Blockers

### Blocker 1 — Trader pipeline does not exist

The scheduled task expects `agents/src/trader/` (orchestrator, schemas, CLI `trader scan / trader research`). This path **does not exist** in the repository. The `agents/` tree contains only the Firefly orbital data-center mission-planning pipeline (`agents/src/firefly/`). No `trader` module, no `cli.py` for `trader scan`, no `tools/yfinance_client.py`.

**Impact:** Steps 3–5 (live scan, rerank, FOM) cannot execute.

**Resolution path:** Build `agents/src/trader/` per the architecture implied by the task prompt (orchestrator + schemas + CLI + yfinance_client tool). The Firefly pipeline at `agents/src/firefly/orchestrator.py` is a reasonable structural template.

### Blocker 2 — Yahoo Finance blocked in this remote environment

Attempted `yfinance==1.8.0` via `uv pip install yfinance` + `uv run python fetch_prices.py`. All eight tickers failed with:

```
Cookie fetch from fc.yahoo.com failed (ConnectionError)
CONNECT tunnel failed, response 403
```

The proxy at this environment blocks outbound HTTPS to `fc.yahoo.com` and `query1.finance.yahoo.com`. Retry attempted once; same result.

**Impact:** Steps 2 (backtest realized returns) and 3 (live scan data) cannot execute.

**Resolution path:** Options in priority order —
1. Add `finance.yahoo.com` to the outbound allow-list in this environment's network policy.
2. Use Polygon.io or Alpha Vantage REST (both have confirmed proxy-compatible endpoints in prior sessions).
3. Use a data-fetch agent that runs outside this environment (e.g. a GitHub Action that writes a JSON artifact).

---

## Seed Watchlist (First Run — No Prior Report)

No prior `wiki/synthesis/daily-trader-*.md` found. Seeding from task-specified core set:

| # | Ticker | Seed Reason |
|---|--------|-------------|
| 1 | NVDA | Core — AI/GPU leader |
| 2 | AAPL | Core — large-cap anchor |
| 3 | TSLA | Core — high-beta signal |
| 4 | MSFT | Core — cloud/AI platform |
| 5 | AMD | Core — AI/GPU competitor |
| 6 | GOOGL | Core — cloud/AI platform |
| 7 | META | Core — AI/consumer platform |
| 8 | AMZN | Core — cloud anchor |

8 tickers (well under 15-ticker cap). Price data unavailable due to Blocker 2.

---

## Yesterday's Backtest

**Cannot execute.** No prior recommendations to score (first run) and realized prices unavailable (Blocker 2).

| Ticker | Predicted Dir | Realized % | Hit/Miss |
|--------|--------------|------------|----------|
| — | — | n/a (blocked) | — |

Hit rate: **N/A** (first run / data blocked)
Mean realized return: **N/A**

---

## Today's Scan Verdicts

**Cannot execute.** `trader scan` CLI not found (Blocker 1); yfinance data blocked (Blocker 2).

Attempted fallback `LLM_BACKEND=disabled TRADER_OFFLINE=1 trader scan` — CLI binary does not exist, so offline stub mode is also unavailable.

| Ticker | Dir | Confidence | Sizing σ | Notes |
|--------|-----|------------|----------|-------|
| — | — | — | — | Blocked |

---

## Reranked Watchlist

**Cannot execute** (depends on scan). Carrying seed watchlist forward unchanged.

**Tier-1 (placeholder — no data):** NVDA, AAPL, TSLA, MSFT, AMD  
**Tier-2 (placeholder — no data):** GOOGL, META, AMZN  
**Dropped:** —

---

## Figure of Merit (FOM)

Formula (locked for future iterations):

```
FOM = 0.4 × confidence
    + 0.3 × normalized_sizing_sigma
    + 0.2 × recent_hit_rate
    + 0.1 × news_momentum
```

Each component normalized to [0, 1]:
- **confidence**: model's directional conviction (0 = random, 1 = max)
- **normalized_sizing_sigma**: position size signal normalized across the watchlist
- **recent_hit_rate**: rolling 5-day hit rate for this ticker
- **news_momentum**: news-scout sentiment score (−1 to +1 mapped to 0–1)

Weights reflect: directional accuracy is the primary value driver (0.4), position sizing matters but is secondary (0.3), recency of past calls matters for trust (0.2), news is a minor tiebreaker (0.1).

| Ticker | Confidence | norm_σ | Hit Rate | News Mom. | FOM |
|--------|-----------|--------|----------|-----------|-----|
| — | — | — | — | — | n/a (blocked) |

---

## Open Questions / To Revisit Tomorrow

1. **Build `agents/src/trader/`** — minimum viable: `orchestrator.py`, `schemas.py`, `cli.py` with `trader scan --tickers ... --window N`, `tools/yfinance_client.py`. Mirror Firefly's `_tool_loop.py` pattern.
2. **Unblock yfinance** — whitelist Yahoo Finance in environment network policy, or switch to Polygon.io/Alpha Vantage.
3. **Decide LLM backend** — `LLM_BACKEND=anthropic` is specified in the task; confirm API key is set in env vars for this scheduled task before the next run.
4. **Establish scan output schema** — `agents/outputs/scan-<date>.json` format; suggest fields: `{ticker, direction, confidence, sizing_sigma, thesis_summary, news_headlines}`.
5. **Backtest scoring methodology** — confirm whether "direction correct" means sign(predicted) == sign(realized) for all non-abstain calls, or whether abstain is scored separately.
6. **FOM weight calibration** — current 0.4/0.3/0.2/0.1 split is a first-pass prior; revisit after 5+ live trading days to optimize weights via grid search on historical hit rate.

---

## References

- [[synthesis/sampras-2026-engineering-thesis]] — AI × Space × Crypto × RF macro stack
- Firefly pipeline template: `agents/src/firefly/orchestrator.py`
- Task prompt specifies core tickers: NVDA, AAPL, TSLA, MSFT, AMD, GOOGL, META, AMZN
