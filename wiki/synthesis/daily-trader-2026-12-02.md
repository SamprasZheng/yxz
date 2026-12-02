---
type: synthesis
tags: [trader, daily, watchlist, fom]
date: 2026-12-02
---

# Daily Trader Evaluation — 2026-12-02

> **STUB RUN** — Two infrastructure blockers prevented live data retrieval. This file seeds the pipeline schema, defines FOM, and records exactly what failed so tomorrow's run can fix it.

---

## Run Summary

| Item | Status |
|------|--------|
| Trader pipeline (`agents/src/trader/`) | ❌ Does not exist — only `agents/src/firefly/` |
| yfinance install | ✅ Installed via `uv pip install yfinance --system` (v1.8.0) |
| Yahoo Finance network access | ❌ Blocked — proxy returns CONNECT 403 for all tickers |
| Prior daily-trader file for backtest | ❌ None — first run, no backtest baseline |
| LLM scan (`trader scan`) | ❌ CLI not implemented; `firefly` CLI has no `trader` subcommand |

---

## Blocker Details

### 1. Missing Trader Pipeline
`agents/src/trader/` referenced in the task spec does not exist in this repo. The agents directory contains only `agents/src/firefly/` (Firefly orbital data center mission planner). The trader pipeline — including `orchestrator.py`, `cli.py`, `tools/yfinance_client.py`, schema definitions, and the `trader research` / `trader scan` commands — has not been implemented yet.

**Remediation needed:**
- Create `agents/src/trader/` package alongside `agents/src/firefly/`
- Add `yfinance>=0.2` to `agents/pyproject.toml` dependencies
- Implement the CLI entry point `trader = "trader.cli:app"` in `pyproject.toml`
- Build `tools/yfinance_client.py` wrapping yfinance for 1d/5d/20d returns + RSI-14 + volume ratio

### 2. Yahoo Finance Network Blocked
The managed remote execution environment's outbound proxy blocks HTTPS CONNECT tunnels to `query1.finance.yahoo.com` and `fc.yahoo.com` with HTTP 403. All 15 tickers returned empty data:
```
Cookie fetch from fc.yahoo.com failed (ConnectionError)
CONNECT tunnel failed, response 403
```
yfinance 1.8.0 is installed and importable, but zero data can be fetched in this environment.

**Remediation options (pick one):**
1. Run the trader evaluation in a GitHub Actions workflow that has unrestricted network access.
2. Add a data-proxy or financials API key (Polygon.io, Alpaca, Tiingo) that the proxy permits.
3. Pre-fetch price CSVs outside the agent environment and commit them as `agents/inputs/prices-<date>.csv`.

---

## Seeded Watchlist (Tier-1 Candidates)

Since this is the first run, the core watchlist is seeded per task spec + thematic relevance to the wiki's tech/AI/space cluster:

| # | Ticker | Sector | Wiki Relevance |
|---|--------|--------|---------------|
| 1 | NVDA | AI/GPU | [[entities/nvidia]], Starcloud, GTC Agent Challenge |
| 2 | AAPL | Big Tech | Semiconductor supply chain |
| 3 | TSLA | EV/AI | AI hardware/autonomy |
| 4 | MSFT | Cloud/AI | LLM infrastructure |
| 5 | AMD | AI/GPU | NVDA competitor |
| 6 | GOOGL | Cloud/AI | Google Suncatcher, TPU ODC |
| 7 | META | AI/Social | Digital democracy cluster |
| 8 | AMZN | Cloud | Kuiper LEO, AWS AI |
| 9 | PLTR | Defense-AI | [[entities/palantir]], [[synthesis/techno-industrial-state-defense-tech-six-region]] |
| 10 | CRWD | Cybersecurity | AI-native security |
| 11 | AVGO | AI ASICs | Custom TPU/AI chip supply |
| 12 | ARM | Chip IP | PolkaVM RISC-V convergence, Jetson |
| 13 | TSM | Foundry | Taiwan supply chain thesis |
| 14 | SMCI | AI servers | GPU server rack, ODC infra |
| 15 | INTC | Foundry/x86 | Fab strategy pivot |

**Tier assignment deferred** — no live price data available to compute FOM. All 15 tickers remain in the seed pool for the next run.

---

## FOM Definition (Figure of Merit)

The FOM formula to be computed once live data is available:

```
FOM = 0.4 × confidence
    + 0.3 × normalized_sizing_sigma
    + 0.2 × recent_hit_rate
    + 0.1 × news_momentum
```

**Component definitions:**

| Component | Range | Description |
|-----------|-------|-------------|
| `confidence` | [0, 1] | LLM thesis confidence for long/short/abstain direction |
| `normalized_sizing_sigma` | [0, 1] | (sizing_sigma − min) / (max − min) across watchlist; sizing_sigma = ATR-normalized expected move |
| `recent_hit_rate` | [0, 1] | Rolling 5-day hit rate of prior directional calls; 0.5 on first run |
| `news_momentum` | [0, 1] | Normalized news sentiment score from news_scout agent; 0.5 on first run |

**Weights rationale:**
- `confidence` (40%): forward-looking signal from the LLM thesis; highest weight as it encodes sector/macro context
- `sizing_sigma` (30%): higher ATR = more opportunity for meaningful moves; normalized to watchlist
- `recent_hit_rate` (20%): backward-looking calibration; prevents persistently wrong models from ranking high
- `news_momentum` (10%): news scout surfaced catalysts; lowest weight because noise-to-signal ratio is high at daily cadence

**Normalization:** min-max across the watchlist at the time of scoring. On a 15-ticker watchlist, this is computed per-run. If a component is unavailable (first run, missing data), default to 0.5 (neutral prior).

---

## Backtest Table (Yesterday → Today)

No prior recommendations to backtest — this is run #1. Baseline initialized to empty.

| Ticker | Predicted Dir | Realized 1d% | Hit/Miss |
|--------|--------------|--------------|---------|
| — | — | — | — |

**Hit rate:** N/A (first run)
**Mean realized return:** N/A

---

## Today's Scan Verdicts

Scan not executed — `trader scan` CLI does not exist and Yahoo Finance network is blocked.

| Ticker | Direction | Confidence | Sizing Sigma | FOM | Notes |
|--------|-----------|-----------|-------------|-----|-------|
| All 15 | ABSTAIN | 0.5 | N/A | N/A | Offline / no data |

---

## Tier Rankings (Deferred)

FOM ranking deferred to next run with live data. Structural pre-rankings based on wiki cluster relevance:

**Provisional Tier-1 (AI/ODC thesis):** NVDA, AVGO, TSM, GOOGL, PLTR
**Provisional Tier-2 (platform/infrastructure):** MSFT, AMZN, AMD, ARM, CRWD
**Watch list (macro/transitional):** AAPL, TSLA, SMCI, META, INTC

---

## Open Questions / Tomorrow's Checklist

1. **Network access**: Confirm whether Yahoo Finance is reachable from the GitHub Actions `ubuntu-latest` runner; if so, trigger the trader evaluation from a GHA workflow instead of this remote session.
2. **Trader pipeline stub**: Even a 50-line `agents/src/trader/cli.py` with yfinance + a canned LLM stub would let this evaluation produce real numbers. Create it before next run.
3. **LLM backend**: Task spec allows `LLM_BACKEND=disabled TRADER_OFFLINE=1` fallback — implement this stub mode so a scan JSON is produced even without Anthropic API access.
4. **FOM calibration**: After 5+ runs, compare `confidence × sizing_sigma` (forward score) predictive power against `recent_hit_rate` to tune the 0.4/0.3/0.2/0.1 weights.
5. **PLTR earnings**: Palantir Q2-2026 print ($1.935B, +93% YoY) is captured in [[synthesis/techno-industrial-state-defense-tech-six-region]]. Next earnings event (Q3) is the near-term catalyst to watch.
6. **TSM/Taiwan thesis**: [[synthesis/leo-taiwan-odc-gap]] and [[entities/win-semiconductors]] tie directly to TSM's strategic positioning; consider a deeper wiki page on the foundry-to-ODC supply chain linkage.
7. **NVDA GTC Taipei**: [[sources/nvidia-agent-challenge-2026]] notes the 2026-05-28 deadline. Post-GTC NVDA momentum vs analyst consensus is a standing research task.
8. **Scan output format**: Define `agents/outputs/scan-<date>.json` schema before next run so the report auto-populates rather than relying on manual table editing.

---

## Infrastructure Build Backlog

For the trader pipeline to work in future runs, the following needs to be built:

```
agents/src/trader/
├── __init__.py
├── cli.py                  # typer app: trader research <ticker>, trader scan --tickers
├── orchestrator.py         # parallel scan orchestrator
├── schemas.py              # Pydantic: Ticker, ScanResult, DailyReport
├── tools/
│   ├── __init__.py
│   └── yfinance_client.py  # fetch_ohlcv, compute_rsi, compute_atr, fetch_1d_pct
└── agents/
    ├── __init__.py
    ├── news_scout.py       # fetch recent headlines, compute news_momentum
    └── thesis_writer.py    # LLM: given OHLCV + news → direction + confidence
```

Add to `agents/pyproject.toml`:
```toml
[project.scripts]
trader = "trader.cli:app"
```

Add to `[project.dependencies]`:
```
"yfinance>=0.2",
```
