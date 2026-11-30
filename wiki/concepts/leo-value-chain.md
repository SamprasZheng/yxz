---
type: concept
tags: [leo, satellite, taiwan, rf-hardware, investment, supply-chain, isl, odc, defense]
---

# LEO Industry Value Chain (Low Earth Orbit Value Chain)

## Overview

The LEO satellite industry can be divided by product lifecycle into upstream, mid-stream (A/B/C), and downstream segments, with significantly different technical barriers and business models across segments. Global LEO investment reached $45 billion in 2025; space data centers are the newest emerging theme in 2026.

---

## Upstream: Raw Materials and Core Components

This segment determines the performance ceiling of satellites and is where Taiwan manufacturers are most competitive.

### RF Components (GaAs PA / Filters)

RF component economics connect directly to the transmitter stack: [[concepts/aesa]] / [[concepts/hybrid-phased-array]] set the array architecture, [[concepts/zero-if-transmitter]] defines the X-band upconversion trade, [[concepts/evm-calibration]] keeps LO leakage/IQ imbalance inside spec, and [[concepts/dpd-digital-predistortion]] protects PA linearity/ACPR.

- **Win Semiconductors ([[entities/win-semiconductors]], 3105)**: Global leader in LEO-spec PA (power amplifier) contract manufacturing
- **Ascend Tech ([[entities/ascend-tech]], 3491)**: Filters, waveguides; has entered Starlink and Amazon Kuiper supply chains; gross margin stepped from **9M-2025 ≈47.3% → H1-2026 ≈56.9%** as LEO rose to ≈80% of revenue; **9M-2026 EPS NT$11.74–11.81 already exceeds all of FY2025 (NT$7.83)**, Oct rev NT$275M (+20% YoY); **but Q3 GM dipped to 49.93% (−5.67pt QoQ) on the Starlink-V3 platform-transition air-pocket — Goldman cut 2026–28 est.; Q4 snap-back + triple-site (TW/VN/US) expansion are the bull case** — canonical figures on [[entities/ascend-tech]], refreshed 2026-11-30

### Space-Grade Solar Cells (High-Efficiency GaAs Cells)
As per-satellite power requirements surge from 2 kW to over 10 kW (Starlink V3, AI compute on orbit), high-efficiency GaAs solar cells become an essential need.

### Radiation-Resistant Compute Chips (NVIDIA H100 / Custom GPUs)
The biggest engineering challenge for [[concepts/orbital-data-center]]: balancing commercial off-the-shelf (COTS) against space-hardened components. No Taiwan manufacturers currently dominate this. NVIDIA H100 has validated commercial GPU viability on Starcloud-1. See [[concepts/rha-radiation-hardening]] and [[concepts/see-single-event-effects]] (SEU/SEL risks) for details.

### High-Frequency PCB / Substrates (HDI / Low-Loss Microwave Boards)
High-band (Ka/V) satellite antennas and RF modules require low-loss microwave substrates (Rogers, PTFE series) and HDI multilayer boards, distinct from standard consumer electronics PCBs. [[entities/huatong-pcb]] already has scale advantages in LEO satellite-specific substrates.

---

## Mid-stream A: Satellite Bus Manufacturing and Systems Integration

### PCB and Structural Boards
**[[entities/huatong-pcb]] (Compeq/Huatong)**: Close to 80% global market share in LEO satellite-specific PCBs (as of end of 2025). **FY2025 satellite-board revenue ≈NT$15.1B** (~20% of ≈NT$76B total); **2026 satellite-board est. ≈NT$18.5B (+22%)**, with **Sep-2026 NT$8.617B and Oct-2026 NT$8.783B back-to-back monthly records, 10M rev NT$70.9B +≈14.3% YoY, 9M EPS NT$4.31**; the **Starlink-V3 upgrade ≈doubles PCB dollar-content per satellite** (canonical figures on [[entities/huatong-pcb]], refreshed 2026-11-08; the earlier "Q4 2025 >NT$15.5B" draft is superseded). Taiwan's PCB manufacturers collectively form a structural advantage.

### Constellation Operator Satellites (Starlink V3 / Amazon Leo)
- Starlink V3 increases the proportion of laser inter-satellite links (ISL), placing higher demands on RF components and thermal management
- Amazon Leo (formerly Project Kuiper) has launched >150 satellites, targeting a 3236-satellite constellation

### On-Board Compute Modules (GPU Cluster / Thermal Management Systems)
On-orbit compute modules are the core hardware units of [[concepts/orbital-data-center]]. Key challenges:
- GPU stability and longevity in radiation environments
- Thermal design (no convection environment; relies entirely on radiative cooling and thermal conduction)
- Power management (10 kW+ power from solar arrays)

### Laser Inter-Satellite Links (ISL) — Optical Communications / Precision Pointing
ISL is the key differentiator for LEO constellation latency performance:
- Speed-of-light transmission (vs. ground fiber requiring routing around Earth)
- Requires high-precision pointing/acquisition/tracking (PAT) systems
- Starlink, Amazon Leo, and [[entities/ada-space]] all use ISL architecture
- Related suppliers: Mynaric, SA Photonics, and other optical communications manufacturers

---

## Mid-stream B: Launch Services and On-Orbit Deployment

### Heavy-Lift Rocket Launch (Falcon 9 / Starship)
- Global LEO investment ~$25 billion in 2024; exceeded $45 billion in 2025
- Continuously declining launch costs (SpaceX) are the key leverage point for lifecycle commercial viability
- **Launch *access* is now a gating scarcity for orbital compute (added 2026-10-05):** by 2026 the binding constraint for hyperscale-ODC deployment flipped from launch *cost* to launch *access* — Falcon 9 rideshare slots are booked out beyond **late 2028**, and [[entities/starcloud]] raised **$250M (Aug-2026, $2.3B valuation) explicitly to buy launch capacity**. For the [[synthesis/leo-taiwan-odc-gap|Taiwan midstream-C gap]] this is a *second* gate on top of compute-integration: component vendors ride any rocket, but a would-be hyperscale-ODC integrator inherits launch-access dependency — and Taiwan has no sovereign launch (see [[synthesis/space-launch-airspace-integration-six-region]]). This compounds the ITU slot/spectrum scarcity below.

### Orbital Slots / Spectrum (ITU Ku/Ka/V Band Scarcity)
Per ITU memos from late 2025 to early 2026: commercially valuable 500–1200 km orbital inclinations and Ku/Ka/V frequency bands are approaching exhaustion. Competition for LEO resources has escalated from a technical race to **strategic resource preemption**. ITU first-filed first-served rules give early movers SpaceX and OneWeb significant advantages.

### Lifecycle Management (Deorbiting / Debris Avoidance)
As constellation scale grows, debris management becomes a dual regulatory and engineering challenge:
- ITU/FCC requires commercial satellites to complete deorbit within 5 years of end-of-life
- Active Debris Removal (ADR) technology is still in early commercialization
- Satellite lifetime (3–10 years) determines the constellation replacement cycle and ongoing investment requirements

---

## Mid-stream C: Space Data Centers (Hottest New Theme)

→ See [[concepts/orbital-data-center]] for details

### On-Orbit Compute Nodes ([[entities/starcloud]] H100→Blackwell / [[entities/axiom-space]] relay-node ODC)
Core logic: Explosive growth in Earth data-center electricity (IEA *Energy and AI*, 2025: **≈415 TWh in 2024 → ≈945 TWh by 2030**, US + China = ~80% of the growth) × free space solar energy × radiative cooling → long-term cost disruption. By mid-2026 the US node race has concrete hardware: [[entities/starcloud]] (Starcloud-1 H100 flown 2025-11; Starcloud-2 Blackwell-B200 8 kW + AWS-blade **slipped from Oct-2026 into 2027** on rideshare-launch scarcity, per TechCrunch 2026-08-21; +$250M raise → $2.3B valuation) and [[entities/axiom-space]] (operational ODC Node 1 & 2 on Kepler optical relay, 2026-01). **Taiwan is no longer flatly absent at the *edge* tier**: [[entities/liscotech]]'s GPGPU100 (Nvidia Jetson Orin Nano, ~40 TOPS, TASA-licensed) flew on Black Kite-1 (2025-11-28) — Taiwan's first flown space-grade GPGPU — though the *hyperscale* (H100/Blackwell-class) integration tier stays absent. Global ODC race mapped by region in [[synthesis/orbital-data-center-six-region]]; Taiwan-specific edge-vs-hyperscale gradient in [[synthesis/leo-taiwan-odc-gap]].

### Energy Systems (24hr Solar Arrays / Radiative Cooling)
24/7 solar power (no cloud cover) + passive radiative cooling toward the cosmic background is the differentiated energy advantage of ODC.

### Distributed Orbital Networks (China's Three-Body Computing / 2800-Satellite Target)
[[entities/ada-space]]'s 2800-satellite constellation represents the strategic scaling route for ODC. Zhejiang Lab's parallel **Three-Body Computing Constellation** concluded ~9 months of on-orbit testing by early 2026 (SatNews, 2026-02), reported to have run large-scale AI models directly on satellite hardware — the China-leads-in-orbit datapoint developed in [[synthesis/leo-taiwan-odc-gap]] and [[synthesis/orbital-data-center-six-region]].

### AI Inference / Training (Google Suncatcher / TPU / Optical Communications)
[[entities/google-suncatcher]] is a key signal of tech giants entering ODC: Google plans to deploy TPUs to orbit, integrating with ground-based model training infrastructure via optical communications to achieve low-cost large-scale AI compute expansion.

---

## Downstream A: Ground Infrastructure and Receiving Terminals

### User Terminal Equipment (Antenna / LNB / Router)
Consumer-side receiving equipment; Taiwan antenna and LNB manufacturers have some participation here.

### Ground Station Networks (Gateway Stations / Core Networks)
Gateway stations are the bridge between constellations and the core routing of ground internet, requiring global distributed deployment (typically 30–75 stations per constellation), driving demand for satellite ground equipment procurement.

### Hybrid Space-Ground DC Architecture (Hybrid Cloud / Downlink)
Recently emerging model: ODC nodes + ground data centers operating cooperatively, forming a "hybrid space-ground cloud." ODC performs inference/edge tasks, ground DC performs training/storage-intensive tasks, with intermediate results transmitted via high-speed downlink. This is the most likely first commercial landing point for ODC.

---

## Downstream B: Terminal Services and Applications

### Global Broadband Connectivity (D2D / Remote Areas)
Direct-to-device (D2D / NTN) service major camps:

| Camp | Partners |
|------|-------|
| T-Mobile × SpaceX | D2D pioneer |
| AT&T/Verizon × AST SpaceMobile | Alternative major camp |

### Earth Observation AI (Wildfire Detection / Agriculture)
On-orbit AI processing resolves the contradiction of "large data volumes × limited bandwidth × time-critical decisions." Wildfire detection, agricultural monitoring, and vessel identification are the most mature commercial scenarios.

### Defense / Sovereign Cloud (Secure Storage / Edge AI)
Orbital nodes inherently offer: geographic independence (unaffected by ground conflicts), difficult to physically destroy, global coverage. Each nation's sovereign cloud and military ISR are among the earliest paying use cases for ODC.

### Aviation / Maritime (In-Flight Wi-Fi / Fleet)
Starlink Aviation (in-flight Wi-Fi) and Maritime services are already mature markets, providing a stable ARPU base for the constellation.

---

## Taiwan Competitiveness Map

| Segment | Taiwan Presence | Notes |
|------|-----------|------|
| Upstream RF PA | ★★★★★ | Win Semiconductors global leader |
| Upstream filters | ★★★★★ | Ascend Tech ≈47.3% gross margin (9M-2025) |
| Upstream high-frequency PCB | ★★★★★ | Huatong 80% market share |
| Mid-stream A ISL optical communications | ★★☆☆☆ | Precision optics not a Taiwan strength |
| Downstream ground terminals | ★★★★ | Antenna, LNB, power |
| **Mid-stream C — on-orbit compute (edge)** | **★★☆☆☆** | **[[entities/liscotech]] GPGPU100 flown 2025-11 (Orin Nano ~40 TOPS) — gap narrowing at edge tier** |
| **Mid-stream C — on-orbit compute (hyperscale)** | **★☆☆☆☆** | **No H100/Blackwell-class integrator → structural gap remains** |
| **Radiation testing infrastructure (TID/SEE)** | **★☆☆☆☆** | **Implicit threshold: no local capability; manufacturers must qualify overseas** |

> ⚠️ **Implicit threshold**: All upstream components (RF PA, filters, PCB substrates) entering formal constellation supply chains must pass complete TID / SEE qualification. Taiwan currently has no local heavy-ion accelerator or large Co-60 facility, representing a structural weakness that has not yet been publicly discussed. See [[concepts/rha-radiation-hardening]] for details.

## Related Sources

- [[sources/leo-space-datacenter-analysis-2025]]
- [[sources/hsieh-xband-leo-transmitter-2020]]
- [[sources/space-radiation-tid-see-2025]]
