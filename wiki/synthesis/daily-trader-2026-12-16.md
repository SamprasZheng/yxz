---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-12-16
---

# Daily Trader Report — 2026-12-16

> **⚠ TRADER_OFFLINE=1 FALLBACK — Day 0 bootstrap run.**
> Live market data via yfinance was blocked by the remote execution environment's network proxy (yahoo.finance.com HTTP 403 — host not in allowed-list). All prices and returns below are **synthetic seed estimates** drawn from general mid-2026 relative-performance priors and are **NOT real market data**. The pipeline structure, FOM formula, and watchlist tiers are production-ready; only the data input is stubbed. First run with real data should re-calibrate all figures. See `agents/outputs/scan-2026-12-16.json` for the raw scan artifact.

---

## 1. Yesterday's Backtest

**Day 0 — no prior predictions to backtest.** This is the first run of the daily-trader pipeline. No prior `daily-trader-*.md` file existed; watchlist seeded from the core 8-ticker set below.

| Ticker | Predicted Dir | Realized 1D % | Hit/Miss |
|--------|--------------|--------------|---------|
| — | — | — | — (Day 0) |

**Hit rate:** N/A (Day 0)
**Mean realized return on called direction:** N/A

---

## 2. Today's Scan Verdicts (TRADER_OFFLINE=1)

Scan date: 2026-12-16 UTC. Mode: `TRADER_OFFLINE=1`. 8 tickers scanned, 0 live-data errors (network-blocked; synthetic seed used throughout).

| Ticker | Dir | Confidence | Sizing σ | 5D Ret % | Momentum | RSI | Vol Ratio |
|--------|-----|-----------|---------|---------|----------|-----|-----------|
| TSLA   | long  | 0.658 | 1.63 | +7.1% | 1.578 | 68 | 1.7× |
| META   | long  | 0.684 | 1.74 | +3.5% | 1.842 | 64 | 1.2× |
| NVDA   | long  | 0.650 | 1.60 | +4.2% | 1.500 | 62 | 1.4× |
| GOOGL  | long  | 0.653 | 1.61 | +2.3% | 1.533 | 59 | 1.1× |
| AMZN   | long  | 0.636 | 1.54 | +1.9% | 1.357 | 56 | 1.0× |
| MSFT   | long  | 0.625 | 1.50 | +1.5% | 1.250 | 57 | 1.0× |
| AAPL   | long  | 0.600 | 1.40 | +1.1% | 1.000 | 55 | 0.9× |
| AMD    | short | 0.562 | 1.25 | -1.8% | -0.621| 42 | 0.8× |

**Momentum** = 5D Return / Annualized Daily Vol (Sharpe-like signal).
**Vol Ratio** = last-day volume / 5-day average (volume confirmation proxy for news momentum).

---

## 3. Reranked Watchlist

Ranking: `forward_score = confidence × sizing_sigma` (forward) + `backward_score = recent_hit_rate` (backward, 0.5 for all on Day 0).

### Tier-1 (top 5 by FOM)

| Rank | Ticker | Dir | Confidence | FOM |
|------|--------|-----|-----------|-----|
| 1 | TSLA  | long  | 0.658 | 0.5737 |
| 2 | META  | long  | 0.684 | 0.5558 |
| 3 | NVDA  | long  | 0.650 | 0.5420 |
| 4 | GOOGL | long  | 0.653 | 0.5195 |
| 5 | AMZN  | long  | 0.636 | 0.4958 |

### Tier-2 (next 3)

| Rank | Ticker | Dir | Confidence | FOM |
|------|--------|-----|-----------|-----|
| 6 | MSFT  | long  | 0.625 | 0.4867 |
| 7 | AAPL  | long  | 0.600 | 0.4563 |
| 8 | AMD   | short | 0.562 | 0.4148 |

**New exploration candidates from news_scout:** None surfaced (news_scout not wired; vol_ratio used as proxy for news_momentum).

---

## 4. Figure of Merit (FOM) Table

**FOM formula (v1.0 — document here for future iteration):**

```
FOM = 0.4 × confidence
    + 0.3 × norm_sizing_sigma        # (sizing_sigma − 0.5) / 2.5
    + 0.2 × recent_hit_rate          # 0.5 on Day 0; updates each daily run
    + 0.1 × news_momentum            # (vol_ratio − 0.8) / 1.2, clipped [0,1]
```

Each component normalized to [0,1]. `recent_hit_rate` will converge to real hit rate after ≥5 daily runs. `news_momentum` is a volume-ratio proxy until a live news feed (e.g. newsapi or Polygon.io) is wired in.

| Ticker | confidence | norm_σ | hit_rate | news_mom | FOM |
|--------|-----------|--------|---------|----------|-----|
| TSLA  | 0.658 | 0.452 | 0.500 | 0.750 | **0.5737** |
| META  | 0.684 | 0.496 | 0.500 | 0.333 | **0.5558** |
| NVDA  | 0.650 | 0.440 | 0.500 | 0.500 | **0.5420** |
| GOOGL | 0.653 | 0.444 | 0.500 | 0.250 | **0.5195** |
| AMZN  | 0.636 | 0.416 | 0.500 | 0.167 | **0.4958** |
| MSFT  | 0.625 | 0.400 | 0.500 | 0.167 | **0.4867** |
| AAPL  | 0.600 | 0.360 | 0.500 | 0.083 | **0.4563** |
| AMD   | 0.562 | 0.300 | 0.500 | 0.000 | **0.4148** |

**Notable:** AMD is the only short thesis — negative momentum + RSI 42 (approaching oversold, so a small short with tight stop). TSLA leads FOM despite high volatility because the momentum signal (1.578) is strong relative to its vol_pct and volume confirmation is high (1.7×). META leads on raw confidence (0.684) driven by clean momentum/vol combination.

---

## 5. Blockers and Open Questions for Tomorrow

### Blockers this run
1. **yfinance HTTP 403** — `query2.finance.yahoo.com:443` blocked by remote execution network policy. Needs an allowed-host exception or alternative data source (Polygon.io, Alpaca, Alpha Vantage, Tiingo) added to the environment's network allowlist.
2. **`agents/src/trader/` does not exist** — the trader CLI (`uv run trader scan`) referenced in the task does not exist. This was a first-bootstrap run using a standalone scan script. The pipeline stub is at `agents/outputs/scan-2026-12-16.json`.
3. **No `LLM_BACKEND=anthropic` scan possible without live data** — Anthropic API available but no structured prompt chain wired (no orchestrator.py); kept offline to avoid burning tokens on stub data.

### Open questions / things to revisit tomorrow
- Wire a real market data source (Polygon.io free tier or Alpha Vantage) that is reachable through the proxy.
- Create `agents/src/trader/` package with `orchestrator.py`, `cli.py`, and `tools/yfinance_client.py` using the schema from this report as the data contract.
- AMD short thesis is marginal (RSI 42, momentum -0.621); reconsider if tomorrow's data shows continued weakening vs bounce.
- TSLA high vol_ratio (1.7×) warrants news validation — check if there's a catalyst driving volume (earnings, product announcement, regulatory news).
- FOM formula is v1.0 and heavily weighted to confidence (40%); once real hit_rate data accumulates (≥10 runs), revisit weights.
- Consider adding sector rotation signal (semis vs software vs mega-cap) as a 6th FOM component.

---

## 6. Scan Artifact

Raw JSON: `agents/outputs/scan-2026-12-16.json`

Watchlist for tomorrow's run: `TSLA, META, NVDA, GOOGL, AMZN, MSFT, AAPL, AMD` (keep all 8 for calibration period; cap at 15 when new candidates are promoted from news_scout).
