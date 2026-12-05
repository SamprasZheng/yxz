---
type: entity
tags: [rf-hardware, beamformer, gan, semiconductor, pa, satcom, radar, defense, data-center, six-region, us, supply-chain, m-and-a]
---

# Skyworks Solutions (NASDAQ: SWKS)

## Basic Information

- US RF / mixed-signal semiconductor company (Irvine, California); mobile RF front-end modules, filters, switches, and — after the 2026 Qorvo combination — the merged **high-performance-analog / defense-aerospace / SATCOM / infrastructure / data-center** portfolio.
- As of **2026-10-05** Skyworks is the **merged Skyworks + Qorvo entity** (~US$22B combination; keeps the Skyworks name + **SWKS** ticker; CEO **Phil Brace**). This single house now spans **both** the Layer-1 beamformer-IC node (ex-Anokiwave → Qorvo) **and** the Layer-2 captive-GaN power-amplifier node of the [[synthesis/phased-array-rf-frontend-supply-chain|phased-array RF front-end stack]] — the structural reason that map now writes the US front-end as "ADI + **Skyworks(-Qorvo)**" with [[entities/macom]] the independent merchant IDM beside it.

## Why It Matters (System Layer)

The [[synthesis/phased-array-rf-frontend-supply-chain|six-region RF front-end map]] tracks five stacked layers; defensibility differs sharply by layer (Layer 1 beamformer IC = design-IP-heavy/high-margin; Layer 2 GaN PA = foundry+thermal/capital-heavy). The 2026 story in the US column is **not a change in national leadership but a sharp consolidation**: three 2020s M&A events folded the merchant beamformer+GaN design stack into **one ~US$22B house**:

1. **Qorvo absorbed Anokiwave (2024)** — Layer-1 silicon beamformer ICs (AWMF-series) moved into Qorvo's High-Performance Analog (HPA) segment.
2. **Qorvo held captive GaN** at Layer 2 alongside its beamformer line.
3. **Skyworks absorbed all of Qorvo (completed 2026-10-05)** — so L1 (ex-Anokiwave beamformers) **and** L2 (captive GaN) now sit inside Skyworks.

The strategic logic is diversification: both legacy companies were Apple-RFFE-heavy (Skyworks ≈65% / Qorvo ≈40% of revenue at announcement), so the combination pivots *toward* the defense / aerospace / SATCOM / data-center content this cluster maps — exactly the demand vector also pulling [[entities/macom|MACOM]] (US GaN IDM) and [[entities/win-semiconductors|Win Semi]] (Taiwan foundry) up.

## First post-combination report — fiscal Q4 2026 + first combined outlook (verified 2026-12-05 via WebSearch; direct fetch egress-blocked this session)

Skyworks reported **fiscal Q4 2026 on 2026-11-03** — the **last standalone (pre-Qorvo) quarter** (fiscal Q4 ended ~2026-10-03; the combination closed 2026-10-05, *after* the quarter's close), and issued its **first combined outlook**. This is the first financial read on the merged entity the cluster has recorded.

| Metric | Value | Note |
|---|---|---|
| FY Q4 2026 revenue (standalone) | **US$1,046 M** | last pre-Qorvo quarter |
| FY2026 total revenue (standalone) | **US$3.96 B** | |
| FY Q4 2026 non-GAAP EPS / GAAP EPS | **US$1.28** / US$0.15 | edged $1.27 consensus, missed ~$1.32 whisper |
| FY Q4 2026 non-GAAP gross margin | **44.4%** (vs 46.5% YoY) | margin slipped |
| **Combined Sept-quarter base** | **≈US$1.98 B**, incl. **≈US$937 M from Qorvo** | Qorvo's fiscal quarter carried an extra ~1 week (~US$70 M) |
| **FY Q1 2027 combined guidance** | revenue **US$1.80–1.90 B**; midpoint ~$1.85 B → non-GAAP EPS **~US$1.25** | midpoint ~7% below the combined Sept base (~3% ex-extra-week) |
| **FY Q1 2027 combined gross-margin guide** | **46–48%** (above the standalone run-rate) | still below the "50–55% through cycles" long-run target cited at announcement |
| Smartphone (seq.) | down **low-teens %** QoQ | the drag |
| Data center (in-quarter) | **≈+90% YoY** | the fastest-growing line; power + timing products |
| Cost synergies | **~US$150 M opex** in FY2027; **≥US$500 M** annual within 24–36 months of close | |
| New reporting segments (from FY Q1 2027) | **Smartphone** + **Diversified Growth Markets** | |

**Cluster-relevant segment colour (secondary-sourced, period-ambiguous — flag as unverified against the filing):** an earnings-call summary puts Skyworks' standalone **Diversified Growth Markets** at ≈**US$2.9 B** FY2026 (+12% YoY), within which **defense & aerospace ≈US$500 M** and **data-center networking ≈US$400 M** (the fastest-growing). These are the segments this phased-array/SATCOM cluster actually tracks; they corroborate — at Skyworks-standalone level — the same ≈$500 M defense-&-aerospace figure Qorvo's HPA had guided toward for FY2027. *(Treat the exact split as unconfirmed pending the 8-K; the direction — defense/SATCOM/data-center is the growth offset to smartphone decline — is robust and cross-sourced.)*

**The read:** the merger starts **margin-dilutive** (combined GM guided 46–48%, below the 50–55% through-cycle target), and the first combined quarter guides *down* sequentially off the ≈$1.98 B September base — smartphone softness is the drag, defense/SATCOM/data-center the offset. The strategic bet the cluster should watch: whether the ≈$500 M defense & ≈$400 M data-center lines (now buried inside "Diversified Growth Markets") grow fast enough to re-rate the margin toward the 50–55% target. Analyst reads were mixed (data-center + broad-market strength vs deteriorating margins, negative free cash flow, dilutive financing).

### Scale context vs the rest of the US node

At a ≈US$1.98 B *combined quarterly* base (~US$8 B annualised run-rate), Skyworks(-Qorvo) is **by far the largest US merchant RF front-end house** — roughly **6× [[entities/macom|MACOM]]'s** US$1.33 B FY2026 and an order of magnitude above Taiwan's [[entities/win-semiconductors|Win Semi]] (~NT$20 B ≈ US$0.6 B). This is the sharpest form yet of the "GaN-IDM in-sourcing / merchant-stack concentration" risk flagged on [[entities/win-semiconductors]]: the merchant beamformer-IC (L1) + captive-GaN (L2) design stack is now inside one ~US$22B roof, with MACOM the principal *independent* merchant GaN-on-SiC/GaN-on-Si IDM beside it.

**Reporting-visibility note:** Qorvo discontinued standalone earnings calls and forward guidance before the close, and from FY Q1 2027 the merged entity reports only **Smartphone** + **Diversified Growth Markets** — so the defense / aerospace / SATCOM / data-center content this cluster tracks is now aggregated inside one "Diversified" line and no longer separately visible (the same loss-of-granularity already noted for Qorvo's HPA segment on [[synthesis/phased-array-rf-frontend-supply-chain]]).

## Six-region context

Skyworks(-Qorvo) is the **US** node at **Layers 1–2** of [[synthesis/phased-array-rf-frontend-supply-chain]]: the merchant beamformer-IC + captive-GaN design house, beside **[[entities/macom]]** (US independent GaN-on-SiC/GaN-on-Si IDM) and **Analog Devices** (the other US beamformer-IC leader). It competes with [[entities/win-semiconductors]] (Taiwan merchant GaAs/GaN foundry), **RFHIC** (Korea GaN-on-SiC subsystems), **Sumitomo / Mitsubishi** (Japan devices), **UMS + STMicro/Infineon** (the remaining independent Europe GaN houses), and China's sovereign-by-sanction CETC-affiliated GaN lines. Like Qorvo before it, Skyworks spans **both** the high-margin design-IP layer (beamformer IC) and the capital-heavy GaN-PA layer — the vertically-integrated US archetype, versus Taiwan's foundry-only play.

## Historical lineage + long-horizon view (拉長時間軸)

- **Backward:** Skyworks formed in 2002 (Alpha Industries + Conexant's wireless unit); grew into the dominant mobile-RFFE merchant alongside Qorvo (itself the 2015 RFMD+TriQuint merger). Two decades of RFFE scale built on the handset cycle.
- **2024–2026:** the Apple-concentration problem drove both toward diversification — Qorvo bought Anokiwave (beamformers), then Skyworks + Qorvo merged (2026-10-05) explicitly to add defense/SATCOM/infrastructure/data-center scale and cut ≥US$500 M of cost.
- **~2030+ / 100-year (labelled scenario):** the merchant RF front-end consolidates into a few vertically-integrated houses (US: Skyworks + ADI + MACOM; the merchant-foundry model — Win Semi's — survives on the atoms the IDMs still outsource). The structural question is **concentration vs resilience**: a single ~US$22B house spanning L1+L2 is efficient but a single point of supply-chain failure for US primes — the mirror image of Taiwan's "upstream-strong, midstream-absent" problem. **Label:** projection from current M&A trajectory, not a forecast.

## Sources & Verification (accessed 2026-12-05 via WebSearch; direct page fetch egress-blocked this session — figures cross-corroborated across multiple outlets, cite primary filing where possible)

- **Skyworks fiscal Q4 + FY2026 results (reported 2026-11-03) + first combined outlook:** revenue $1,046 M (Q4) / $3.96 B (FY); non-GAAP EPS $1.28, GAAP $0.15; non-GAAP GM 44.4% (vs 46.5% YoY); combined Sept base ≈$1.98 B incl ≈$937 M Qorvo (+~1 extra week ~$70 M); FY Q1 2027 guide $1.80–1.90 B, combined GM 46–48%, ~$1.25 EPS midpoint; smartphone down low-teens % QoQ; data center ≈+90% YoY in-quarter; synergies ~$150 M opex FY2027 / ≥$500 M within 24–36 mo; new segments Smartphone + Diversified Growth Markets — [Skyworks IR, Q4/FY2026 earnings release (2026-11-03)](https://investors.skyworksinc.com/node/25681); [SEC EDGAR — Skyworks (CIK 0000004127) filings](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000004127&type=8-K)
- **Skyworks–Qorvo combination completed 2026-10-05 (~US$22B; $32.50 cash + 0.960 SWKS/share; legacy Skyworks ~63% / Qorvo ~37%; SWKS ticker; CEO Phil Brace; ≥$500M cost-savings target):** [Skyworks completes combination with Qorvo (Qorvo IR)](https://www.qorvo.com/about/news-events/news-releases/2026/skyworks-completes-combination-with-qorvo); [everythingRF — Skyworks and Qorvo merge to build a $22B US RF/mixed-signal giant](https://www.everythingrf.com/news/details/21006-skyworks-and-qorvo-merge-to-build-a-22-billion-us-giant-in-high-performance-rf-and-mixed-signal-technology)
- **Qorvo HPA / defense-&-aerospace ≈$500M FY2027 guide (last standalone, 2026-07-28):** Qorvo Q1 FY2027 — HPA +50.1% YoY to $206.3 M, defense-&-aerospace guided ≈$500 M FY2027 to surpass Android — [Qorvo fiscal 2027 Q1 results](https://www.qorvo.com/about/news-events/news-releases/2026/qorvo-announces-fiscal-2027-first-quarter-financial-results)

## Related

- [[synthesis/phased-array-rf-frontend-supply-chain]] — six-region RF front-end supply-chain map; Skyworks(-Qorvo) is the US L1+L2 node
- [[entities/macom]] — US independent merchant GaN IDM beside Skyworks (≈6× smaller by revenue)
- [[entities/win-semiconductors]] — Taiwan merchant GaAs/GaN foundry counterpart (the model the IDM consolidation pressures)
- [[concepts/aesa]] — the array architecture Skyworks' beamformer ICs + GaN PAs populate
- [[concepts/hybrid-phased-array]] — the T/R front-end where the beamformer IC + GaN PA sit
- [[concepts/dpd-digital-predistortion]] — linearization paired with the GaN PA layer
- [[concepts/zero-if-transmitter]] — transmitter architecture served by these front-ends
- [[synthesis/leo-taiwan-odc-gap]] — the upstream/midstream context this US concentration mirrors
