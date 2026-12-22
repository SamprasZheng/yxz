---
type: synthesis
tags: [leo, odc, taiwan, supply-chain, investment, ai]
sources:
  - "[[sources/leo-space-datacenter-analysis-2025]]"
concepts:
  - "[[concepts/orbital-data-center]]"
  - "[[concepts/leo-value-chain]]"
---

# 2026 LEO × Taiwan — The Structural Gap of "Strong Upstream, Absent Midstream C"

## Thesis

Taiwan is virtually a world-class leader in the **upstream** of the LEO satellite supply chain (RF PA, filters, high-frequency PCB), and has decent participation in **downstream** (ground terminals, antennas); but in the hottest new theme of 2025–2026 — **midstream C space data center (ODC) hardware integration** — there is a structural void.

This is not accidental — it is a **structural opportunity window**.

> **Update (2026-08-03):** the void is now a *gradient*, not a flat zero. Taiwan has a **flown, radiation-qualified edge-GPGPU node** ([[entities/liscotech]] GPGPU100 on Black Kite-1, Nov 2025) and a **cleared midstream array-integrator** ([[entities/tron-future-tech]]) — but the **hyperscale orbital-compute integration** tier (H100/Blackwell-class racks) remains genuinely absent. The sections below separate the *edge-inference* tier (partially closing) from the *hyperscale* tier (open).

## Why Midstream C Is Rising

Three converging forces:

1. **Ground data center energy consumption exploding**: the IEA *Energy and AI* anchor — global data-center electricity **≈415 TWh (2024) → ≈945 TWh by 2030** (US + China ≈80% of the growth). Power-grid and cooling costs are hitting a ceiling. *(This supersedes an earlier "415→650 TWh by 2026" figure carried on this page; reconciled 2026-08-03 to the same IEA number used on [[concepts/leo-value-chain]] and [[synthesis/orbital-data-center-six-region]].)*
2. **Free energy in space**: 24/7 unobstructed solar power + passive radiative cooling to the cosmic background. Bezos publicly stated that within the next few decades, ODC construction costs will be lower than ground-based data centers. The binding physical limit is **not energy but heat rejection** — σT⁴ radiative cooling — the 100-year ceiling developed in [[synthesis/orbital-data-center-six-region]].
3. **Commercial GPUs in space validated as feasible**: In November 2025, [[entities/starcloud]] sent an NVIDIA H100 to Starcloud-1 for the first space LLM training; in January 2026, [[entities/axiom-space]] ODC Node 1 & 2 connected to Kepler optical relay; at GTC 2026, Jensen Huang officially designated "space computing" as the ultimate frontier. The COTS-GPU-in-orbit radiation evidence is tracked in [[concepts/cots-gpu-radiation-risk]].

These three developments together mean: **ODC is no longer science fiction — it is the capex battleground for 2026–2030**.

## Taiwan's Current Status: Upstream King, Midstream C Emerging

| Segment | Taiwan Presence | Representative Vendors |
|------|-----------|---------|
| Upstream RF PA | ★★★★★ World leader | [[entities/win-semiconductors]] (3105) — FY2025 rev NT$16.6B, >50% global GaAs foundry share; **Q3-2026 rev NT$5.859B (+11% QoQ/+31% YoY), gross margin 37.4% (+9.2pt QoQ, an 18-quarter high), EPS NT$4.55**; 9M EPS NT$8.12; **infrastructure (satellite/aerospace) + optical now >50% of revenue** — the stated margin driver; Q4 guide GM 37–39%; **Nov-2026 NT$2.104B (+2.33% MoM/+29.85% YoY) = fifth straight record month, highest since Dec-2021; 11M NT$198.67B +32.24% YoY** |
| Upstream filters/waveguides | ★★★★★ | [[entities/ascend-tech]] (3491, UMT) — H1-2026 rev NT$1.922B, GM ≈56.9%; 9M EPS NT$11.74–11.81 (> all of FY2025 NT$7.83); LEO ≈**80% of revenue**; **Q3 GM stepped *down* to 49.93% (−5.67pt QoQ) on the V3 platform-transition air-pocket, Goldman cut 2026–28 est.; but the Q4 snap-back has *begun* — Nov-2026 NT$347M (+26.5% MoM/+21.82% YoY) off the Oct NT$275M trough — though with Oct+Nov = NT$622M the GS NT$1.531B Q4 target now implies an implausible ~NT$909M December, so the rebound is directionally confirmed but the GS magnitude is aspirational, not de-risked** |
| Upstream high-frequency PCB | ★★★★★ | [[entities/huatong-pcb]] (2313, Compeq) — analyst ~80% LEO-dedicated-PCB share (directional, unaudited); **Sep-2026 NT$8.617B & Oct-2026 NT$8.783B back-to-back records, then Nov-2026 NT$8.279B (−5.7% MoM/+22.7% YoY) pauses the streak but Q4 (Oct+Nov = NT$17.06B) is locked above the >NT$20B record target; 11M NT$791.87B +≈15.15% YoY; 9M EPS NT$4.31**; 2026 satellite-board est. ~NT$18.5B (+22%); **Starlink-V3 ≈doubles PCB content/satellite** |
| Midstream A ISL optical comms | ★★☆☆☆ | Precision optics is not a Taiwan strength; dominated by Mynaric, SA Photonics |
| Midstream (array integration) | ★★★☆☆ (emerging) | [[entities/tron-future-tech]] — indigenous AESA integrator (C-UAS radar + T.SpaceRouter Ka-band LEO terminal) |
| **Midstream C — on-orbit compute (edge tier)** | **★★☆☆☆ (now flown)** | **[[entities/liscotech]] GPGPU100** (Jetson Orin Nano ~40 TOPS, TASA-licensed, flown Black Kite-1 2025-11) |
| **Midstream C — on-orbit compute (hyperscale tier)** | **★☆☆☆☆ (still absent)** | **No H100/Blackwell-class orbital-compute integrator** |
| Downstream ground | ★★★★ | Antenna, LNB, power supply vendors |

Midstream C requires:
- Radiation-hardened computing chips (COTS vs. space-hardened trade-off — see [[concepts/cots-gpu-radiation-risk]])
- Thermal management (no convection; relies only on radiative cooling + thermal interface materials)
- High-power energy management (10 kW+ solar arrays → computing modules)
- System integration and on-orbit deployment capability (requires rockets + ground stations + optical comms packaged together)

The **edge-inference** slice of this list has now been demonstrated by Taiwan (Liscotech's Orin-Nano-class module, qualified + flown); the **kW-to-hyperscale** slice — where the ODC capex battle actually is — still requires accumulation no single Taiwan company has completed.

## The Qualification Gate (hidden threshold)

Every upstream component entering a formal constellation supply chain — and every midstream-C compute node — must pass **TID / SEE** qualification ([[concepts/rha-radiation-hardening]], [[concepts/tid-total-ionizing-dose]], [[concepts/see-single-event-effects]]). Taiwan has **TID + proton** capability but **no domestic heavy-ion SEE accelerator** — manufacturers still travel to LBNL/TRIUMF for heavy-ion SEE. This is the structural weakness beneath the whole cluster; the six-region radiation-qualification map is [[synthesis/radiation-test-rad-hard-six-region]], and the local ecosystem is [[concepts/taiwan-radiation-test-ecosystem]]. Liscotech's GPGPU100 cleared this bar by **screening** (radiation/vacuum-thermal/vibration test), not rad-hard-by-design — the cheaper, COTS-upscreen path.

## From the Structural Gap: Who Has an Opportunity?

Three paths (updated 2026-08-03 with which are now *live*):

### A. Upstream vendors extending into Midstream C
Vendors like [[entities/win-semiconductors]] and [[entities/ascend-tech]] that have "already entered the Starlink supply chain" are technically closest. The challenge is the business-model shift from "selling components" to "selling subsystems" — a cultural transformation difficult for gross-margin-sensitive foundries. **Status: not yet triggered** — Win's FY2025 pivot is toward optical-datacom + LEO RF *components*, not subsystems.

### B. PCB manufacturers moving up the board integration stack
Players like [[entities/huatong-pcb]] and Unimicron who hold LEO PCBs have an opportunity to extend into "ODC computing board assemblies" (GPU mezzanine, thermal board integration). **Status: adjacent motion** — DigiTimes (2026-04) reports Taiwan's supply chain (boards, thermal/cooling) explicitly "setting sights on orbital data centers"; Compeq's dual satellite+AI-server board franchise is the natural bridge, but no space-grade compute-board *assembly* product is confirmed. The AI-server-board leg is now *quantified*: Taiwan analysts (法人, ~2026-08) raise Compeq's 2026 **AI/data-center-board** revenue to **≈NT$7.1B** alongside the **≈NT$18.5B** satellite-board line ([[entities/huatong-pcb]]) — a real second franchise, but still *terrestrial* AI-server boards, not an *orbital* compute-board assembly; the bridge from "boards for ground AI servers" to "boards for orbital compute nodes" remains unconfirmed.

### C. Entry via defense/sovereign cloud
ODC's earliest **paying use cases** are defense / sovereign cloud (geographically independent, hard to destroy, global coverage). **Status: partially live** — the [[entities/tron-future-tech]] AESA/T-Dome trajectory and [[entities/nspo|TASA]]'s B5G-LEO + GPGPU commercialisation are the demand pull; the [[synthesis/techno-industrial-state-defense-tech-six-region|defense-tech-state]] compact is the funding lever.

### D. (New) Agency-catalysed edge-compute commercialisation
The **actually-realised** first step: [[entities/nspo|TASA]] developed a satellite-grade GPGPU, **licensed it to [[entities/liscotech]]** (2025-04-15), which productised the **GPGPU100** and flew it on **Black Kite-1** (2025-11-28, built by Rapidtek). This is the public-agency-pulls-domestic-integration model working at the *edge tier* — exactly the mechanism this synthesis predicted, one tier smaller than the hyperscale prize.

## Comparison: China's National-Scale Orbital Compute

[[entities/ada-space]] launched the first batch of 12 satellites in May 2025, each with a 100 Gbps optical link + **744 TOPS** on-orbit accelerator; the "Star-Compute / 星算" plan is now specified as **2,800 satellites = 2,400 inference + 400 training** (dawn-dusk/SSO/low-inclination, 500–1,000 km), with **groups 2 & 3 in production for orbital deployment in 2026**, a thousand-satellite scale + commercial ops targeted by 2030 and full build by 2035. Zhejiang Lab's parallel **Three-Body Computing Constellation** (first 12 sats May-2025, 100-sat target by 2027) reported, as of **July 2026, two satellites holding an optical-laser ISL for >8 days at 99.99% uptime across up to 1,000 km** — a *flown-endurance* datapoint (not a bench result), the same China-leads-in-orbit / US-leads-on-bench split developed in [[synthesis/orbital-data-center-six-region]]. By **early 2026 the constellation had concluded ~9 months of on-orbit testing**, reported (SatNews, 2026-02) to have demonstrated **running large-scale AI models directly on satellite hardware** — moving the China datapoint from "compute node flown" to "AI workload executed in orbit and validated over a full test campaign." *(Attribution note: Chinese-press and Western-press accounts variously credit Zhejiang Lab, ADA Space/Guoxing, and CASIC for elements of the Three-Body / Star-Compute programs; treat program ownership as collaborative rather than single-entity.)* And in **April 2026, Orbital Chenguang** (Beijing) secured **¥57.7B (≈US$8.4B) in strategic credit lines** from 12 major financial institutions (Bank of China, ABC, BoCom…) toward **1 GW+ LEO compute by ~2035**.

**The scale-leader is now also publicly listed (向內消化整合, added 2026-11-30):** [[entities/ada-space]] (國星宇航, "Adaspace Technology") completed **Hong Kong's first "space-AI" IPO** on **2026-11-13 (HKEX 6935)**, pricing at the **bottom** of its HK$24.90–33.20 range and raising **≈US$95.6M (~HK$750M)** at a ≈**$1.3B** valuation. The signal cuts *both* ways and is worth filing honestly: (a) it hands the China node a **funded, market-tested commercial arm** — the state-directed scale bet now also answers to public capital markets, *widening* the capital asymmetry vs Taiwan (which has **no listed orbital-compute pure-play** at all — its listed LEO names, Win/UMT/Compeq, are all *component* suppliers one tier below a compute integrator); but (b) demand was **wary** (priced at floor, closed ~3.5% below offer, thin retail margin financing) and the business is **loss-making** (net losses RMB139.3M/177.2M/255.9M across 2023/24/25 on ~RMB703M 2025 revenue) — so the public market is *funding the scale bet, not yet validating its economics*. Full IPO detail on [[entities/ada-space]].

This is not one company vs. one company — it is **national-scale (now also public-market) strategic capital + flown in-orbit ISL endurance** vs. Taiwan's single flown 40-TOPS CubeSat node. The asymmetry is the point:

> ⚠️ If Taiwan stays at the edge-inference tier while China and the US build **gigawatt-class** orbital compute, added value shifts from "hardware margins" to "ODC compute and data services." Taiwan's high-margin upstream (Win/UMT/Compeq) risks compression into an OEM/ODM role feeding others' hyperscale ODCs — the same *make-the-atoms, rent-the-system-elsewhere* pattern seen in [[synthesis/orbital-data-center-six-region]], [[synthesis/phased-array-rf-frontend-supply-chain]], and [[synthesis/radiation-test-rad-hard-six-region]].

### The second gate — launch access (拉高維度, added 2026-10-05)

The 2026 fact-check surfaces a bottleneck the "midstream-C compute-integration" framing understates: **launch access**. [[entities/starcloud]]'s **$2.3B August-2026 round was raised explicitly to *buy* launch capacity** — Falcon 9 rideshare slots are booked out beyond **late 2028**, so even a well-capitalised, compute-ready hyperscale-ODC player is now gated by *where it can get a ride*. This reframes the hyperscale-ODC barrier as **two gates, not one**:

1. **Compute-integration** (kW-to-hyperscale rad-tolerant compute + thermal + power) — where Taiwan is *climbing* from the edge tier.
2. **Launch access** — where Taiwan has **no sovereign launch** (its first national launch site is only being sited at Manzhou/Pingtung; see [[synthesis/space-launch-airspace-integration-six-region]] and [[synthesis/space-regulatory-regimes-six-region]]).

The asymmetry with the upstream position is the point: Win/UMT/Compeq sell *components* that ride *any* rocket to orbit, so the upstream franchise is launch-agnostic. A would-be Taiwan **hyperscale-ODC integrator**, by contrast, would inherit the same launch-scarcity dependency that is currently forcing even US leaders to pre-buy capacity or weigh dedicated-vehicle buys — a structural reason the *system* tier is harder for a no-sovereign-launch economy than the component tier, independent of the compute-integration gap itself. China side-steps this gate with sovereign launch cadence (the near-weekly Wenchang/Jiuquan flow); the US with SpaceX in-house. *(Launch-booking fact sourced via [[entities/starcloud]]'s SpaceNews/implicator citations, 2026-08.)*

## Timeline

| Date | Event |
|------|------|
| 2025-04-15 | [[entities/nspo|TASA]] licenses satellite-grade GPGPU IP to [[entities/liscotech]] |
| 2025-11 | Starcloud-1 (H100 in orbit) — first space LLM training |
| 2025-11-28 | **FORMOSAT-8A + Black Kite-1 (Liscotech GPGPU100, Orin Nano 40 TOPS)** on Falcon 9 Transporter-15, Vandenberg — Taiwan's first flown space GPGPU |
| 2026-01 | [[entities/axiom-space]] ODC Node 1 & 2 on Kepler optical relay |
| 2026 GTC | Jensen Huang: "Space computing — the ultimate frontier" |
| 2026-04 | Orbital Chenguang (China) ¥57.7B/$8.4B credit lines for 1 GW+ LEO compute; DigiTimes: Taiwan supply chain "sets sights on orbital data centers" |
| 2026-H1 | **UMT H1 rev NT$1.922B, GM 56.9%, EPS NT$8.15 (H1 profit > every prior full year), LEO 80% of rev; Win H1 rev NT$9.85B (Q2 +39% YoY); Compeq H1 rev NT$39.54B +13.2%** |
| 2026-07 | China Three-Body constellation holds >8-day optical ISL (99.99% uptime, ≤1,000 km) — flown-endurance milestone; Compeq Jul rev NT$6.96B +16% YoY |
| 2026-08-21 | **Starcloud $250M round at a $2.3B valuation** (Manhattan West led; **NVIDIA + Cisco Investments** new investors alongside returning Benchmark/EQT; **≈$450M total raised** since 2024) — capital earmarked explicitly to **buy scarce launch capacity** (Falcon 9 rideshare booked out beyond late 2028). Starcloud-2 = **two 8 kW Blackwell-B200 compute sats** slipping Oct-2026 → **rideshare 2027** (SSO ops 2027; customers Crusoe/AWS/Google Cloud + US-gov); ~88,000-sat FCC paper runway. *(Resolves the prior "$1.1B vs $2.3B" flag: the **$1.1B** was the 2026-03-30 **$170M Series A** (Benchmark/EQT); the **$2.3B** is this Aug extension — two rounds, not a discrepancy.)* Canonical detail + citations on [[entities/starcloud]] |
| 2026-08 → 09 | **Taiwan upstream 8-month actuals: Win Aug NT$1.937B +30.6% YoY (Jul+Aug both 56-mo highs), 8M +33%; Ascend Aug NT$321M +93% YoY, 8M rev already > full-year 2025; Compeq Aug NT$7.01B +6.9% YoY** — the ramp holds into H2 |
| 2026-10 → 11 | **Taiwan upstream Q3-close / Sep–Oct actuals: Win Q3 法說 (10-28) — rev NT$5.859B (+11% QoQ/+31% YoY), GM 37.4% (18-qtr high, +9.2pt QoQ), EPS 4.55, infra+optical now >50% of mix, Oct NT$2.056B 4th straight record; Compeq Sep NT$8.617B & Oct NT$8.783B back-to-back records, 10M +14.3% YoY, Starlink-V3 ≈doubles PCB content/satellite; Ascend Q3 EPS 3.65 → 9M EPS 11.74–11.81 > all of FY2025, Sep NT$292M (+52% YoY) / Oct NT$275M (+20% YoY) — but Q3 GM dipped to 49.93% (−5.67pt QoQ) on the V3 transition air-pocket, Goldman cut 2026–28 est.** — the foundry/PCB tiers accelerate *with margin expansion*; the passive tier takes a transition-timing dip |
| 2026-11-13 | **[[entities/ada-space]] (China scale-leader) lists on HKEX (6935)** — Hong Kong's first "space-AI" IPO, ≈US$95.6M at a ≈$1.3B valuation, priced at range floor; sharpens the China capital asymmetry (Taiwan has no listed orbital-compute pure-play) while exposing wary demand + a loss-making business |
| 2026-11 (prints published ~Dec 4–6) | **Taiwan upstream November actuals — the tiers diverge as forecast: Win NT$2.104B (+2.33% MoM/+29.85% YoY) = FIFTH straight record month, highest since Dec-2021, 11M +32.24% YoY (seasonal softening did NOT arrive); Compeq NT$8.279B (−5.7% MoM/+22.7% YoY) pauses its record streak but locks a >NT$20B record Q4, 11M +≈15.15% YoY; UMT NT$347M (+26.5% MoM/+21.82% YoY) = the V3 air-pocket turning up (Oct NT$275M trough → Nov rebound), but Oct+Nov = NT$622M makes GS's NT$1.531B Q4 target imply a ~NT$909M December = aspirational not de-risked** — foundry/PCB tiers sustain, passive tier recovers in direction |
| 2026–2028 | First commercial wave for midstream-C hyperscale nodes (US/China lead) |

ITU spectrum/slot preemption remains the parallel scarcity: **first to file, first to secure** (see [[synthesis/space-regulatory-regimes-six-region]] and [[synthesis/fcc-ibfs-filings-coordination]]). SpaceX, OneWeb, and Kuiper have locked positions; latecomers' remaining opportunity concentrates in the ODC "new-type satellite" theme.

## Long-Horizon View (拉長時間軸 — labelled scenario, not fact)

- **~2030:** the decisive question is whether Taiwan jumps from the **edge tier** (Orin-Nano-class, flown) to a **kW-class** orbital-inference node. The bridge candidates are Compeq (compute-board assembly, path B) and a TASA-anchored sovereign-cloud pull (paths C/D). If neither triggers, Taiwan consolidates as the world's **best upstream-component + edge-node supplier** into US/China hyperscale ODCs.
- **~2040:** the σT⁴ heat-rejection ceiling ([[synthesis/orbital-data-center-six-region]]) binds; whoever solves kW-to-MW orbital thermal integration owns midstream-C. Taiwan's radiation-qualification gap ([[synthesis/radiation-test-rad-hard-six-region]]) is the pacing constraint on climbing this tier domestically.
- **~2100 (structural, not forecast):** on-orbit compute becomes a permanent layer of global infrastructure; the durable question is whether an *upstream-strong, midstream-thin* economy can convert component leadership into system sovereignty, or whether that conversion always requires either state capital at China's scale or a home hyperscaler at the US's. **Label:** structural projection.

## Falsifier Table

| # | If this proves true | The "absent midstream-C" thesis is… |
|---|---|---|
| 1 | A Taiwan vendor integrates a **kW-class** (H100/Blackwell-tier) orbital compute node and flies it before ~2028 | **substantially falsified** (gap closed at the tier that matters) |
| 2 | Compeq/Unimicron ship a **space-grade compute-board assembly** (not bare boards) into a constellation | **weakening** (path B live) |
| 3 | [[entities/tron-future-tech]] or a TASA-anchored prime becomes **system integrator** on a sovereign LEO comms/compute program | **weakening** (path C/D live) |
| 4 | Liscotech GPGPU100 remains a **one-off edge demo** with no successor / higher-tier follow-on by 2028 | **confirmed** (edge tier is a ceiling, not a ramp) |
| 5 | Taiwan's upstream margins (Win/UMT/Compeq) **compress** as constellation operators dual-source/in-source | **confirmed + costly** (OEM/ODM capture) |

## Conclusions

1. Taiwan's upstream LEO advantages are real and, per **Q3-2026 closes + October actuals**, **accelerating *with margin expansion*, not compression** — and the Q3 prints make this sharper than the mid-year read: **Win's consolidated gross margin jumped +9.2 pt QoQ to 37.4% (an 18-quarter high) explicitly on infrastructure(satellite/aerospace)+optical crossing >50% of its mix**; UMT's 9M EPS (NT$11.74–11.81) already beat *all* of FY2025; Compeq printed back-to-back monthly records (Sep NT$8.617B, Oct NT$8.783B) as Starlink-V3 ≈doubles PCB content per satellite. The "operators dual-source → margins compress" risk (falsifier #5) has **still not** triggered three-quarters through 2026 at the foundry/PCB tiers — Win's margin line moved the *opposite* way (+9.2pt QoQ to an 18-qtr high). **The one honest asterisk (added 2026-11-30):** at the *passive* tier, UMT's Q3 gross margin stepped *down* to 49.93% (−5.67pt QoQ) and the YoY monthly cadence cooled (Aug +93% → Oct +20%) through the same Starlink-V3 generational changeover — a *platform-transition air-pocket* (Goldman trimmed 2026–28 estimates on the transition timing, not on price erosion), with both management and GS modelling a steep Q4 snap-back (GS ≈NT$1.531B, +82% QoQ) plus a triple-site TW/VN/US expansion. **The November prints (published ~Dec 4–6, added 2026-12-22) resolve the tier-divergence in real time:** Win printed a *fifth* straight record (NT$2.104B, +29.85% YoY — the guided seasonal softening did not materialise at the top line, mix-shift now sets the floor) and Compeq locked a record Q4 despite a −5.7% MoM pause; UMT's passive tier **rebounded in direction** (NT$347M, +26.5% MoM off the Oct trough) — but with Oct+Nov = NT$622M the GS NT$1.531B Q4 figure would need a ~NT$909M December (≈2.6× November, far past any historical monthly record), so the snap-back is **directionally confirmed but the GS magnitude is aspirational, not de-risked**. So falsifier #5 is un-triggered but **not uniformly**: the V3 upgrade is a *content-uplift* for the board tier and a *transition-gap* for the passive tier, within the same quarter. And none of this **automatically extends to hyperscale midstream C**.
2. The void is now a **gradient**: edge-inference on-orbit compute has been **demonstrated and flown** ([[entities/liscotech]]), array integration exists ([[entities/tron-future-tech]]), but **kW-to-hyperscale ODC integration remains absent**.
3. 2026–2028 is the first commercial wave for hyperscale midstream C; Taiwan needs the **tier jump**, not just another edge node.
4. Most likely bridges: **PCB → compute-board assembly** (path B) or **TASA/defense sovereign-cloud pull** (paths C/D). Pure upstream foundries (path A) remain technically closest but culturally slowest — a strategic acquisition or JV would be the trigger.

## Related Pages

- [[sources/leo-space-datacenter-analysis-2025]]
- [[concepts/orbital-data-center]] · [[concepts/leo-value-chain]] · [[concepts/cots-gpu-radiation-risk]] · [[concepts/rha-radiation-hardening]]
- Upstream/midstream entities: [[entities/win-semiconductors]] · [[entities/ascend-tech]] · [[entities/huatong-pcb]] · [[entities/tron-future-tech]] · [[entities/liscotech]] · [[entities/nspo]]
- Global counterparts: [[entities/starcloud]] · [[entities/axiom-space]] · [[entities/ada-space]] · [[entities/google-suncatcher]]
- Sibling six-region maps: [[synthesis/orbital-data-center-six-region]] · [[synthesis/phased-array-rf-frontend-supply-chain]] · [[synthesis/radiation-test-rad-hard-six-region]] · [[synthesis/space-regulatory-regimes-six-region]] · [[synthesis/space-launch-airspace-integration-six-region]] · [[synthesis/techno-industrial-state-defense-tech-six-region]]
