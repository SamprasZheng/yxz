---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-11-29
---

# Daily Trader Evaluation — 2026-11-29

> **STUB REPORT** — Two hard blockers prevented live data collection. This report documents exactly what blocked each step, what could be completed offline, and what the next run must fix first.

---

## Blockers

| Blocker | Detail |
|---------|--------|
| `trader` pipeline missing | `agents/src/trader/` does not exist. The referenced CLI (`trader research`, `trader scan`) and tools (`yfinance_client.py`, `news_scout`, `schemas`) have not been implemented. `agents/src/` contains only `agents/src/firefly/`. |
| yfinance network blocked | Yahoo Finance API calls (`yfinance 1.8.0`, Python 3.13) fail in this managed remote execution environment. `curl: (7) CONNECT tunnel failed, response 403` for all eight seed tickers. Retried once with ~5 s backoff — identical result. The environment's outbound proxy blocks `fc.yahoo.com` and the crumb/cookie endpoints. |

The fallback `LLM_BACKEND=disabled TRADER_OFFLINE=1` path referenced in the task also does not exist (no `trader` entry point). The uv project (`agents/pyproject.toml`) defines only the `firefly` package with no yfinance, anthropic-trader, or scan dependencies.

---

## 1. Watchlist (Seed — No Prior File)

No prior `daily-trader-*.md` found in `wiki/synthesis/`. Using the task's seed set, capped at 8:

| # | Ticker | Notes |
|---|--------|-------|
| 1 | NVDA | GPU/AI infra anchor; cross-ref [[entities/nvidia]] |
| 2 | AAPL | Consumer platform bellwether |
| 3 | TSLA | EV/robotics/energy; high beta |
| 4 | MSFT | Azure/AI-cloud anchor |
| 5 | AMD | GPU/CPU challenger to NVDA |
| 6 | GOOGL | Search + GCP + DeepMind |
| 7 | META | Social infra + Llama open-weight |
| 8 | AMZN | AWS cloud + logistics |

---

## 2. Backtest of Prior Recommendations

No prior recommendations exist (first run). Backtest table is N/A.

| Ticker | Predicted Dir | Realized 1d % | Hit/Miss |
|--------|--------------|---------------|----------|
| — | — | N/A (no prior) | — |

**Hit rate:** N/A (0 prior calls)
**Mean realized return:** N/A

---

## 3. Today's Scan

**Status: BLOCKED** — `trader scan` CLI and yfinance data unavailable (see Blockers above).

Output JSON written as stub: `agents/outputs/scan-2026-11-29.json`

---

## 4. Reranked Watchlist

Without live data or model verdicts, the tier assignment is based on a qualitative static assessment using wiki corpus knowledge as of 2026-11-29. This is a placeholder; the next run with live data must override it.

### Tier 1 (highest static FOM estimate)

| Ticker | Rationale |
|--------|-----------|
| NVDA | AI-infrastructure demand accelerating; wiki corpus ([[entities/nvidia]], [[synthesis/open-weight-llm-agent-stack-six-region]]) confirms dominant GPU positioning; ODC buildout tailwind |
| MSFT | Azure growth tied to OpenAI stack; AI-service attach rate; stable enterprise moat |
| GOOGL | Gemini 4 Carbon #1 on AA Index v5 as of 2026-11; GCP competitive position recovering |
| META | Llama 4 open-weight momentum; ad-revenue resilience; highest social-AI surface area |
| AMZN | AWS reinforce AI-infra plays; logistics automation undervalued in macro models |

### Tier 2

| Ticker | Rationale |
|--------|-----------|
| AMD | Strong NVDA-challenger thesis but execution risk on MI-series ramp |
| AAPL | Consumer platform but AI differentiation still nascent vs MSFT/GOOGL |
| TSLA | High volatility; Optimus robotics is a live upside catalyst but not AI-infra core |

---

## 5. Figure of Merit (FOM)

### Formula

```
FOM = 0.4 × confidence
    + 0.3 × normalized_sizing_sigma
    + 0.2 × recent_hit_rate
    + 0.1 × news_momentum
```

Each component is normalized to [0, 1]:

- **confidence**: thesis conviction on a 0–1 scale (qualitative this run; model-generated next run).
- **normalized_sizing_sigma**: expected magnitude of move normalized against the watchlist's σ distribution (0 = smallest expected move, 1 = largest).
- **recent_hit_rate**: fraction of prior directional calls on this ticker that were correct (N/A this run → imputed as 0.5 neutral).
- **news_momentum**: recency and strength of constructive news signals (qualitative this run; news_scout output next run).

### FOM Table (Static Estimates — Treat as Placeholders)

| Ticker | Confidence | Norm σ | Hit Rate | News Mom | **FOM** | Tier |
|--------|-----------|--------|----------|----------|---------|------|
| NVDA | 0.80 | 0.85 | 0.50 | 0.80 | **0.735** | T1 |
| MSFT | 0.75 | 0.55 | 0.50 | 0.65 | **0.638** | T1 |
| GOOGL | 0.70 | 0.60 | 0.50 | 0.70 | **0.635** | T1 |
| META | 0.72 | 0.60 | 0.50 | 0.65 | **0.633** | T1 |
| AMZN | 0.68 | 0.55 | 0.50 | 0.60 | **0.610** | T1 |
| AMD | 0.60 | 0.70 | 0.50 | 0.55 | **0.595** | T2 |
| AAPL | 0.60 | 0.45 | 0.50 | 0.50 | **0.555** | T2 |
| TSLA | 0.50 | 0.90 | 0.50 | 0.50 | **0.570** | T2 |

> Note: `sizing_sigma` reflects expected daily move magnitude (TSLA has the highest beta). With all hit_rates imputed at 0.5 neutral and all values qualitative, this table is entirely illustrative. Replace on next run with live model outputs.

---

## 6. Open Questions / Revisit Tomorrow

1. **Implement `agents/src/trader/`** — The pipeline referenced by this scheduled task does not exist. The minimum viable implementation needs: `cli.py` (typer `trader scan`), `yfinance_client.py`, a schema module, and an orchestrator. See `agents/src/firefly/` for the existing pattern.
2. **Network access for yfinance** — Either whitelist `query1.finance.yahoo.com` / `fc.yahoo.com` in the environment's network policy, or switch to an alternative market data source accessible through the proxy (e.g., Alpha Vantage, Polygon.io, or a local CSV cache).
3. **FOM calibration** — Once the first real run produces model verdicts, the formula weights (0.4/0.3/0.2/0.1) should be treated as hyperparameters and tuned against realized returns over a rolling 10-day window.
4. **news_scout integration** — The task references a `news_scout` agent. This does not exist in the codebase either; it must be built alongside the trader CLI.
5. **Backtest data retention** — Persist prior predictions so the next run can compute the actual hit rate. The synthesis page is the right place; the structured frontmatter field `predictions` could carry a YAML block for machine-readable recovery.

---

## Appendix: Run Log

| Step | Status | Detail |
|------|--------|--------|
| 1. Determine watchlist | ✅ | Seed set (no prior file) |
| 2. Backtest prior calls | ⬜ | N/A (no prior) |
| 3. Run trader scan | ❌ | Pipeline missing + yfinance proxy-blocked |
| 4. Rerank watchlist | ⚠️ | Qualitative placeholder |
| 5. FOM table | ⚠️ | Static estimates only |
| 6. Write outputs | ✅ | This file + scan JSON |
| 7. Git commit + push | pending | Next step in this run |
