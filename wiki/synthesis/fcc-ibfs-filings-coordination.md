---
type: synthesis
tags: [fcc, ibfs, regulatory, spectrum, epfd, itu, ngso, mission-desk, firefly, nemoclaw, openclaw, hermes-agent-framework]
---

# FCC IBFS Satellite Filings and Interference Coordination

**Traditional Chinese summary (繁體中文摘要)**：美國聯邦通訊委員會的國際局申報系統（IBFS）是衛星頻譜授權的核心公開資料來源。第25部分（Part 25）規範商業衛星授權，申請者須提交Form 312主表及Schedule S技術附件，內含軌道參數、天線特性、EIRP與EPFD限制等資訊。FCC於2023年4月成立太空局（Space Bureau）專責衛星事務，並在授權後代表業者向ITU提交API→CR→通報（Notification）的國際協調流程。Article 22 EPFD框架是NGSO/GSO干擾防護的核心機制；Resolution 76（Rev.WRC-23）補充了多NGSO系統合計功率限制。對於NemoClaw/OpenClaw/Hermes/Firefly代理人而言，IBFS公開搜尋介面（`licensing.fcc.gov/myibfs/`）加上ITU免費EPFD驗證軟體，可在不需付費訂閱的情況下，完成衛星干擾歸因的基礎查詢；進一步升級路徑為ITU SNS完整訂閱或NSR/SpaceTec等商業頻譜協調服務。

---

## Why This Matters to the Mission Desk

The [[synthesis/spacesharks-mission-desk-hackathon-plan|Mission Desk]] includes "interference attribution — match observed downlink degradation to FCC IBFS / ITU spectrum filings" as a first-class decision verb. This synthesis provides the retrieval substrate: what data exists, where it lives, how the regulatory pipeline works, and what an agent running on [[concepts/nemoclaw|NemoClaw]] + [[concepts/hermes-agent-framework|Hermes]] can do *today* with only public sources.

Cross-reference: [[synthesis/cdm-pc-decisioning]] (conjunction + collision probability — the orbital-mechanics complement to this spectrum-coordination layer) and [[synthesis/faa-notam-launch-lifecycle]] (launch-clearance substrate).

---

## 1. IBFS End-to-End: The Regulatory Pipeline

### 1.1 What IBFS Is

The **International Bureau Filing System (IBFS)** is the FCC's official database, filing, and processing platform for all satellite and international telecommunications services. Since April 2023 it has been administered by the [[sources/fcc-space-bureau-2023|Space Bureau]] (carved out of the former International Bureau).

Public access: `licensing.fcc.gov/myibfs/` (official portal) and `fcc.report/IBFS/` (third-party mirror with RSS feeds).

No authentication is required to read, search, or download filed documents, [[concepts/schedule-s|Schedule S]] exhibits, and grant orders.

### 1.2 Filing Types That Matter for Interference Attribution

| IBFS code | Event | Interference-relevance |
|---|---|---|
| SAT-LOA | New constellation application | Establishes baseline orbital/frequency parameters |
| SAT-MOD | Modification post-grant | Signal of constellation change — altitude, EIRP, sat-count, frequency band |
| SAT-AMD | Amended application (within processing round) | May alter EPFD commitment or orbital geometry |
| SAT-STA | Special Temporary Authority | Short-term operations; may represent test/demo phase before full grant |
| SES-LIC / SES-MOD | Earth station license / modification | Relevant if a ground terminal is the interference origin |

Monitoring RSS feeds for SAT-MOD and SAT-AMD is the lowest-latency trigger for "a neighbour operator just changed something."

### 1.3 What a Filing Contains: Schedule S

Every Part 25 space station application includes [[concepts/schedule-s|Schedule S]], which provides:
- **Orbit type** (GSO / NGSO) and orbital parameters (altitude, inclination, eccentricity, RAAN, mean anomaly at epoch)
- **Frequency bands** with EIRP density (dBW/4 kHz below 15 GHz; dBW/MHz at and above 15 GHz) and maximum total EIRP per beam
- **Antenna beam characteristics** — coverage footprint, off-axis gain envelope, PFD at Earth's surface
- **EPFD commitment** — for NGSO systems, the declaration + supporting simulations that the constellation meets ITU Article 22 limits
- **Call sign** (assigned at grant, not at filing)
- **Network name** — the string used to identify this constellation in the ITU SNS database

Schedule S exhibits (PDFs) are downloadable from individual IBFS records — the orbital parameters section is the structured data an agent needs for link-budget and interference geometry calculations.

### 1.4 FCC → ITU Handoff: API → CR → Notification

When an operator files for a Part 25 satellite license, the FCC Space Bureau constructs an ITU filing package from the Schedule S data:

1. **API (Advance Publication Information)**: Filed by the FCC with the ITU Radiocommunication Bureau (BR) to establish the operator's **ITU priority date**. The ITU publishes the API in the BR IFIC; other administrations have **4 months** to comment identifying potentially affected systems.

2. **Coordination Request (CR/C → CR/D)**: For bands where individual coordination is required (beyond EPFD-compliance blanket coverage), the FCC submits a CR/C. The ITU publishes a CR/D identifying which GSO and NGSO networks the applicant must coordinate with. Bilateral negotiations begin.

3. **Notification (N)**: After the FCC grants the Part 25 licence and coordination is complete, the FCC submits a Notification to the ITU BR. The Notification is registered in the ITU **Master Register** within the **Space Network System (SNS)** database — this is the international right to operate.

The FCC Space Bureau forwards coordination letters to the operator's IBFS point-of-contact, requesting responses 3–4 business days before ITU deadlines.

**Key timing asymmetry**: The API submission (priority date) can precede the FCC domestic grant by months or years. A neighbouring operator may therefore have established ITU priority for a frequency band *before* the FCC has publicly granted their license — visible in the ITU BR IFIC even if the IBFS grant has not yet appeared.

---

## 2. NGSO/GSO and NGSO/NGSO Coordination

### 2.1 EPFD — The Core GSO Protection Mechanism

[[concepts/epfd-equivalent-power-flux-density|EPFD]] (Equivalent Power Flux Density) is the aggregate interference metric from ITU Article 22 that governs NGSO/GSO sharing. An NGSO system that demonstrates EPFD compliance is deemed not to cause unacceptable interference to *any* GSO network worldwide — eliminating the need for bilateral coordination with each GSO operator.

EPFD is calculated via time-domain simulation across the full constellation over ≥ 10 representative days. The ITU provides free EPFD validation software at `itu.int/epfdsupport/` — this is a key public-data tool.

Article 22 establishes per-system EPFD limits; **Resolution 76 (Rev.WRC-23)** adds **aggregate** limits (Tables 1A–1D) for multiple co-frequency NGSO systems combined.

> **Material change (2026-04-30):** the FCC's domestic EPFD framework is no longer a straight adoption of ITU Article 22. In **FCC 26-26** (*Modernizing Spectrum Sharing for Satellite Broadband*, adopted 2026-04-30, effective 2026-07-13) the Commission **replaced fixed EPFD power-density limits with a performance-based GSO-protection framework + mandatory good-faith coordination** in the 10.7–12.7 / 17.3–18.6 / 19.7–20.2 GHz bands. For US interference-attribution work this means the operative test in those bands is now "does the NGSO operation degrade GSO service quality," adjudicated through operator coordination with a technical backstop — not a fixed dBW/m²/MHz cap. The international Notification still runs against Article 22. See [[concepts/epfd-equivalent-power-flux-density]] for the full correction.

### 2.2 NGSO/NGSO Coordination and Processing Rounds

EPFD compliance does not resolve NGSO/NGSO interference (two LEO constellations interfering with each other). For this, the FCC uses the [[concepts/processing-round|processing round]] system: multiple competing NGSO constellation applications in the same band are batched and reviewed concurrently. Grants may be conditioned on bilateral spectrum-sharing agreements.

The **2020 Ku/Ka-band processing round** — encompassing SpaceX Gen2, Kuiper, and OneWeb modification applications — established the current dominant operators in Ku/Ka NGSO spectrum over the US.

> **Live in 2026 — the "third" round is open (DA 26-552, rel. 2026-06-05).** The round mechanism is **actively operative under the existing Part 25 rules** (the Part 100 opt-in bonded round in §3 below is a *future* replacement still gated on OMB). In early 2026 the FCC granted the two dominant operators large capacity increases via **waivers conditioned on future-round participation** — **SpaceX Gen2 "V3 Upgrade," DA 26-36 (2026-01-09): +7,500 Gen2 → ~15,000 authorized**; **Amazon Leo (formerly Project Kuiper) (2026-02-10): +4,504 (3,212 Gen2 + 1,292 polar) → 7,727 authorized**. Then, via **DA 26-552 (2026-06-05)**, the Space Bureau **opened a third Ku-/Ka-band round (10.7–30.0 GHz) and a third V-band round (37.5–51.4 GHz)** with a **2026-07-06 filing cut-off**, folding SpaceX's and Amazon Leo's operations into the respective rounds. For interference-attribution this is the pattern to internalize: *grant capacity provisionally, then adjudicate co-frequency contention in a round.* Full mechanics + sources in [[concepts/processing-round]].
>
> **Cut-off closed — the round resolved to a ~12-operator contention set (verified 2026-10-14).** After the 2026-07-06 deadline the third Ku/Ka/V round holds roughly **12 operators / 13 constellations** (Payload/Jack Kuhr deep-dive, secondary), anchored by SpaceX's new **Gen3 Starlink LOA (SAT-LOA-20260630-00264): up to 100,000 satellites** — the largest NGSO filing ever by count — in two VLEO shells (~323–327.5 km + ~473–477.5 km) requesting Ku/Ka/V/E **plus new W-/D-band (92–275 GHz)** spectrum; the FCC **accepted it for filing ~2026-09-18**. Also in the set: Amazon Leo, Blue Origin, CesiumAstro "Synchronicity" (newly revealed), Rivada Outernet (288→576 @ 1,050 km), LTS Systems/Theia (112-sat revival + $4.34 M lapsed-bond offer), SN Space Systems (foreign-ownership/Team-Telecom review), and Logos. **Attribution consequence:** the US Ku/Ka co-frequency environment is now a *12-operator contention set, not a 2–3-operator duopoly* — the interference-attribution search space widened materially at this cut-off. The Gen3 100,000-sat filing is **distinct** from SpaceX's separate ~1,000,000-sat "Starmind" orbital-data-center filing ([[entities/spacex-orbital-data-center]]) — **conditionally granted 2026-11-25 (Space Bureau order DA 26-1273), with the Amazon/Kuiper, Viasat and AAS petitions-to-deny denied; see the 2026-12-09 status note below**. Roster + Gen3 mechanics in [[concepts/processing-round]].

> **Regularization done (adopted 2026-07-22, released 2026-07-23):** the Part 100 R&O (**FCC 26-47**, SB Docket 25-306, rel. 2026-07-23) was **adopted unanimously** at the 2026-07-22 Open Meeting. It replaces the *highly discretionary* Part 25 processing-round rules with a **rules-based, calendared, opt-in process**: applicants opt in to a round with a fixed annual **filing window (Jan 1 – Oct 31)** and post a **$10 M surety bond within 30 days of authorization** that declines to **$0 at 90 % deployment**. The round is deliberately carved out of the new "default-to-yes" assembly line as one of seven **targeted review categories** that still get full scrutiny. For the Mission Desk's early-warning monitoring (§4), the *timing* of contested-band rounds is now forecastable to a fixed calendar window. See [[concepts/processing-round]].
>
> **Status re-verified 2026-08-28:** ~5 weeks post-release the Part 100 R&O had **not yet appeared in the Federal Register** — only the underlying **NPRM** is published there (FR Doc **2025-22019**, *Space Modernization for the 21st Century*, published **2025-12-05**), so the "effective date pending" reading below still holds; the usual cause of the lag is **Paperwork Reduction Act / OMB review** of the new certification-based information collections. The accompanying **FNPRM** (the only portion open for public comment) is the forward pipeline — it seeks comment on further reforms including **Space-Based Experimental Licensing** and **NGSO call-sign merging** (consolidating a constellation's many per-satellite call signs into one network record). *(Sources: [FCC — "FCC Adopts Groundbreaking Overhaul," DOC-423287A1](https://docs.fcc.gov/public/attachments/DOC-423287A1.pdf); [Federal Register — Space Modernization NPRM (2025-22019)](https://www.federalregister.gov/documents/2025/12/05/2025-22019/space-modernization-for-the-21st-century), accessed 2026-08-28.)*
>
> **Status re-verified 2026-11-17 — the FNPRM is now published, the final licensing rules are not, and the effective-date trigger moved to a Space Bureau public notice.** (1) The **FNPRM was published in the Federal Register on 2026-10-26** (*Space Modernization for the 21st Century*, FR Doc **2026-21818 / 91 FR 67225**) as a **proposed rule** (comments ≈2026-11-25 / replies ≈2026-12-25) — so the corpus's earlier "only the 2025 NPRM is published" is now superseded, but this is the **FNPRM ("Part 100, Round Two"), not** the final R&O; the core Part 100 *licensing* sections still have **no final-rule FR document**. The FNPRM's new proposals: a tentative conclusion that **every FCC-licensed space station maintain a US-based control point**, folding **experimental space licensing** into Part 100, and a **secondary market to trade licensing-derived priority status** / reassign **vacated GSO slots**. (2) **DA 26-1080 (rel. 2026-10-07)**, a Space Bureau transition order, states the Part 100 rules "will become effective upon the date designated by the Space Bureau in a **future public notice**" — refining the earlier "60 days after FR publication" reading. (3) **Section-range correction:** the OMB/PRA-gated block is **§§ 9.10, 9.18, and 100.1–100.304** (¶320; fact sheet 100.1–100.305), not "100.1–100.34" (propagated slip, corrected corpus-wide). The opt-in bonded round remains **not yet operative**; SatNews (2026-10-31) reports the Space Bureau expects to **open the first Part 100 opt-in round 2027-01-01**. *(Sources: [Federal Register — FR Doc 2026-21818 / 91 FR 67225, pub. 2026-10-26](https://www.federalregister.gov/documents/2026/10/26/2026-21818/space-modernization-for-the-21st-century); [Space Law Journal — "Part 100, Round Two"](https://spacelawjournal.com/fcc-space-modernization-further-notice-part-100/); [SatNews, 2026-10-31](https://satnews.com/2026/10/31/part-100-puts-fcc-satellite-licensing-on-an-assembly-line/); FCC DA 26-1080 via search-index summary; docs.fcc.gov + federalregister.gov egress-blocked, corroborated across ≥2 trade/law summaries. Accessed 2026-11-17.)*
>
> **Status re-verified 2026-12-09 — the Part 100 licensing rules are still not effective; the parallel SpaceX ~1M-sat ODC filing was GRANTED and three petitions-to-deny denied.** Resolving the 11-17 pass's four standing open items against accessible authoritative/trade sources (docs.fcc.gov, federalregister.gov and lexology.com all egress-blocked again this run, so primaries are read through ≥2 trade/law summaries + search-index, dated inline). **(1)+(2) still OPEN, unchanged since 11-17:** no 2026 *final-rule* Federal Register document for the Part 100 *licensing* sections (SB Docket 25-306 / FCC 26-47) has surfaced, no OMB/PRA clearance of the new information collections is confirmed, and no Space Bureau public notice setting the effective date has issued — so the opt-in bonded round **remains not yet operative**. **(3) sharpened, still OPEN:** the adopted R&O directs the Space Bureau to announce each year's round-**eligible bands** by public notice **≥30 days before January 1**, with the **initial set = Ka / Ku / Q / V** (Q-band is *new* relative to the legacy Ku/Ka/V rounds) and authority to add bands annually; round membership is fixed by **filing date, not grant date** (an application filed in the 2027 Ka-band window but granted in 2028 is still in the "2027 Ka-band Processing Round"). Under the 30-day rule the 2027 band-announcement was **due ~early December 2026** — not locatable via accessible sources this run (primaries blocked). **(4) PARTIALLY RESOLVED:** the **separate ~1,000,000-sat "Starmind" orbital-data-center LOA** (distinct from the Gen3 100k round filing) was **conditionally granted by Space Bureau order DA 26-1273 on 2026-11-25** — up to 1M satellites across **six shells 500–1,002 km** (narrowed from the filed 500–2,000 km ceiling), radiofrequency use limited to **backup TT&C** (primary links optical), a **15-year term running from first launch** with a **first-satellite-by-2033-11-25** milestone (then 100k/2035, 500k/2038, 1M/2040), and satellite disposal **above 600 km deferred** pending a final debris-mitigation plan. The order **denied the petitions-to-deny of Amazon's Kuiper Systems, Viasat and the American Astronomical Society** — the first fully-adjudicated pleading-cycle outcome of the 2026 filing wave. The **Gen3 (100,000-sat) round LOA (SAT-LOA-20260630-00264)** itself still shows **no grant and no FCC-confirmed comment/petition-to-deny deadline** via accessible sources. Pending ODC peers the FCC says it is still reviewing under regular procedures: [[entities/starcloud]] (~88,000 sats), Blue Origin "Project Sunrise" (51,600), and Cowboy Space (ex-Aetherflux). *(Sources: [Via Satellite — "FCC Approves SpaceX's 1-Million Satellite Orbital Data Center Constellation," 2026-11-25](https://satellitetoday.com/connectivity/2026/11/25/fcc-approves-spacexs-1-million-satellite-orbital-data-center-constellation); [GeekWire — "FCC clears SpaceX million-satellites Starmind data center," 2026-11-25](https://www.geekwire.com/2026/fcc-clears-spacex-million-satellites-starmind-data-center/); [Benton — "FCC Authorizes 1 Million Satellites for Data Centers in Space"](https://www.benton.org/headlines/fcc-authorizes-1-million-satellites-data-centers-space); [Light Reading — "FCC greenlights SpaceX plan to deploy up to 1M AI satellites"](https://lightreading.com/satellite/fcc-greenlights-spacex-plan-to-deploy-up-to-1m-ai-satellites); band-announcement/filing-date rule via [Holland & Knight, 2026-07-30](https://www.hklaw.com/en/insights/publications/2026/07/ground-control-to-major-reform-fcc-adopts-landmark-overhaul-of-space) + [Nat'l Law Review — Space Modernization Series Pt.3](https://natlawreview.com/article/fcc-space-modernization-series-part-3-fcc-creates-2-licensing-pathways-ngso-systems). docs.fcc.gov DA 26-1273 primary egress-blocked this run; grant terms corroborated across ≥4 independently-named outlets. Accessed 2026-12-09.)*

---

## 3. Recent Rulings That Shape the Interference Landscape (2020–2026)

Full details in [[sources/fcc-starlink-gen2-kuiper-rulings-2022-2024]]. Summary:

| Operator / action | Grant / event | Sats / effect | Bands | Key date |
|---|---|---|---|---|
| Amazon Kuiper | Initial Part 25 grant (FCC 20-102) | 3,236 | Ka | Jul 2020 |
| SpaceX Starlink | Gen2 partial grant (FCC 22-91) | 7,500 | Ku/Ka | Dec 2022 |
| OneWeb | Expedited partial grant (processing round) | ~648 + Gen2 pending | Ku | Sep 2022 |
| SpaceX Starlink | Gen2 V/E-band partial grant (DA-24-1193) | (part of 7,500) | V/E | Nov 2024 |
| AST SpaceMobile | SCS direct-to-device authorization (DA-24-756) | 248 | 700 MHz / 850 MHz cellular | 2024 |
| **SpaceX Starlink** | **Gen2 "V3 Upgrade" partial grant (DA 26-36)** — +7,500 Gen2 (→ ~15,000 authorized); milestones 50 %/2028-12-01, 100 %/2031-12-01; **processing-round waiver conditioned on future-round participation** | +7,500 | Ku/Ka/V | **2026-01-09** |
| **Amazon Leo** (ex-Kuiper) | **Conditional grant** — +4,504 (3,212 Gen2 + 1,292 polar), → **7,727** authorized; 50 %-by-2026-07-30 milestone; round waiver conditioned on future-round participation | +4,504 | Ku/Ka/V | **2026-02-10** |
| **FCC (processing rounds)** | **DA 26-552 / DA 26-553** — Space Bureau **opens third Ku/Ka (10.7–30.0 GHz) + third V-band (37.5–51.4 GHz) rounds**; competing apps due 2026-07-06 (under legacy Part 25) | round opened | Ku/Ka + V | **rel. 2026-06-05** |
| **SpaceX (Gen3 Starlink)** | **SAT-LOA-20260630-00264** — new LOA, *largest NGSO filing ever by count*; filed into the third round; FCC accepted for filing ~2026-09-18 | **up to 100,000** (VLEO ~323–328 / ~473–478 km) | Ku/Ka/V/E **+ W/D (92–275 GHz)** | **filed 2026-07-06** |
| **Round cut-off (3rd Ku/Ka/V)** | **~12 operators / 13 constellations** — SpaceX Gen3 + Amazon Leo + Blue Origin + CesiumAstro "Synchronicity" + Rivada Outernet (288→576) + LTS/Theia + SN Space + Logos | contention set | Ku/Ka + V | **cut-off 2026-07-06** |
| **FCC (EPFD reform)** | **R&O FCC 26-26** — fixed EPFD limits → **performance-based GSO protection + good-faith coordination** | rule change (all NGSO/GSO ops in-band) | 10.7–12.7 / 17.3–18.6 / 19.7–20.2 GHz | **adopted 2026-04-30, eff. 2026-07-13** |
| **FCC (Part 100)** | Space Modernization **R&O + FNPRM** (**FCC 26-47**, SB Docket 25-306) — Part 25 → **Part 100** "licensing assembly line," default-to-yes (7 targeted-review carve-outs incl. Processing Round), **20-yr terms** (from 15), opt-in processing round (Jan 1–Oct 31 window + $10M declining surety bond), 15-day public-notice window (from 30), C-band/radio-altimeter relocation, certifications-over-showings | licensing-process overhaul | all satellite/earth-station | **ADOPTED unanimously 2026-07-22, rel. 2026-07-23** (not yet in Fed. Reg. as of 2026-08-28; effective date pending PRA/OMB review) |

**For interference attribution**: Starlink Gen2 (now **~15,000** Ku/Ka/V-band authorized after the 2026-01-09 V3 Upgrade grant) and **Amazon Leo** (ex-Kuiper; **7,727** authorized after the 2026-02-10 grant, incl. a 1,292-sat polar shell) are the dominant co-frequency sources in Ku/Ka bands, both now folded into the 2026 third rounds. AST introduces a new cellular-band (700 MHz / 850 MHz) interference class not previously associated with LEO FSS. **As of the 2026-07-06 round cut-off the co-frequency set is no longer a duopoly** — ~12 operators / 13 constellations now contend in the third Ku/Ka/V round, and SpaceX's pending **Gen3 (100,000-sat) LOA** — if granted even partially — would dominate the VLEO (~323–478 km) Ku/Ka/V/E environment and extend it into W-/D-band (92–275 GHz). [[entities/starcloud]] and [[entities/ada-space]] orbital data center operators in LEO are the most exposed to these interference environments. **New in 2026:** for the Ku/Ka bands above, the attribution test shifts from "did the operator exceed a fixed EPFD limit" to "did it degrade GSO service quality under the performance-based framework, and had good-faith coordination been reached" — a qualitatively different evidentiary question for the Mission Desk verb.

---

## 4. What the Agent Can Do with Public Data Only

### 4.1 MVP Recipe — Public IBFS + ITU Public Data

The following query sequence uses only free, unauthenticated public data:

**Step 1 — Identify the suspected interfering constellation**
- Go to `fcc.report/IBFS/Filing-List/SAT` or `licensing.fcc.gov/myibfs/`
- Search by operator name (e.g., "SpaceX" or "Kuiper Systems")
- Find the relevant SAT-LOA or SAT-MOD file number

**Step 2 — Download the Schedule S exhibit**
- Open the individual IBFS filing record
- Download the Schedule S PDF attachment
- Extract: orbital altitude shell, inclination, EIRP/EIRP-density per beam, frequency bands, antenna pattern reference

**Step 3 — Check for recent modifications**
- Search for SAT-MOD filings by the same operator in the same band
- Sort by date — any SAT-MOD in the last 6 months is a potential cause of a changed interference environment
- Subscribe to the `fcc.report/IBFS/Filing-List/SAT` RSS feed for ongoing monitoring
- **Track open processing rounds as a leading indicator.** When the Space Bureau opens a round (most recently **DA 26-552, 2026-06-05** — third Ku/Ka + third V-band, cut-off **2026-07-06**), the filing window flags *exactly which bands are about to see a wave of new/expanded NGSO applications*. A round open in your operating band is the strongest early warning that the co-frequency environment is about to change; the cut-off date bounds when the new entrants become knowable. Under the forthcoming Part 100 opt-in round (§2.2), that window becomes a fixed annual **Jan 1–Oct 31** calendar — even more forecastable.

**Step 4 — Check ITU BR IFIC for priority and coordination status**
- Visit `itu.int/en/ITU-R/space/asreceived/Publication/AsReceived`
- Search for the operator's ITU network name (from Schedule S) in recent BR IFIC issues
- Identify API / CR publication dates — if the API was published recently, the operator may have priority for a new frequency band not yet reflected in the FCC grant

**Step 5 — Run EPFD validation (optional, for quantitative analysis)**
- Download the ITU EPFD validation software from `itu.int/epfdsupport/`
- Input the Schedule S orbital parameters and EIRP values
- Run the time-domain simulation for the observed interference geometry (LEO receiver location + time window)
- Compare computed EPFD against Article 22 Table limits

**Achievable with this MVP workflow**:
- Identify which NGSO operators are licensed to operate in the observed downlink frequency band
- Determine whether a recent SAT-MOD changed EIRP, altitude, or frequency parameters
- Establish whether the suspected operator has valid ITU priority
- Run a quantitative EPFD check to assess whether the operator's declared parameters could produce the observed interference level

### 4.2 Upgrade Path — Paid Services

| Data gap | Paid service |
|---|---|
| Full ITU SNS machine-readable database (all administrations' API/CR/N records) | ITU SpaceExplorer subscription (`itu.int/pub/R-SOFT-SNS`) |
| Geo-specific coordination for non-US-licensed operators | ITU SNS or commercial spectrum databases |
| NSR (Northern Sky Research) / SpaceTec market intelligence | Commercial spectrum-coordination advisory |
| Real-time TLE + IBFS orbital parameter reconciliation | Space-Track.org (free, requires registration) + IBFS Schedule S cross-check |

---

## 5. Integration with NemoClaw / OpenClaw / Hermes / Firefly

The spectrum-coordination substrate built from IBFS maps directly onto the [[synthesis/spacesharks-mission-desk-hackathon-plan|Mission Desk]] architecture:

- **[[concepts/nemoclaw|NemoClaw]]** sandboxes the agent that queries IBFS via HTTP; the `networking.outbound.allowed_hosts` YAML policy permits `licensing.fcc.gov`, `fcc.report`, `itu.int` while blocking credential egress
- **[[concepts/openclaw|OpenClaw]]** provides the browser-automation layer for PDF exhibit retrieval from IBFS records (Schedule S exhibits are PDF-only, not structured JSON)
- **[[concepts/hermes-agent-framework|Hermes]]** stores Schedule S orbital parameter extracts as skills (`.yaml` + `.usage.json`) in `~/.hermes/skills/` so the same constellation geometry is reused across interference-attribution queries without re-fetching
- **[[concepts/nemotron|Nemotron]]** (Llama-3.3-Nemotron-Super-49B-v1.5) performs the reasoning step: given observed downlink degradation event (frequency, time window, terminal location), retrieve relevant IBFS filings, run the EPFD geometry check, and produce an attribution report with a confidence score
- **Firefly agents** (`agents/src/firefly/`) use IBFS data for downlink coordination on the critical path of orbital data center mission planning — the `orbit_designer` agent should query IBFS before finalising frequency band selection for a new ODC terminal

For the [[concepts/aesa|AESA]] / [[concepts/hybrid-phased-array|hybrid phased-array]] antenna designs relevant to LEO terminal engineering at [[entities/win-semiconductors]]-sourced PAs: the Schedule S EIRP and off-axis antenna pattern data are the input to link-margin calculations that determine whether the terminal's G/T is sufficient to operate through the interference environment defined by the IBFS-disclosed NGSO constellation parameters.

---

## 6. Key Facts Verified

- IBFS portal: `licensing.fcc.gov/myibfs/` (successor URL to `apps.fcc.gov/ibfsweb`); 24/7 public access; time-stamps filings to the millisecond
- FCC Space Bureau created April 10–11, 2023, carved from the International Bureau; Chairwoman Rosenworcel's initiative; administers Part 25 SAT-*/SES-* filings
- Schedule S is the mandatory technical annex to FCC Form 312 for space station applications; contains orbital parameters, frequency bands, EIRP density, antenna patterns, EPFD commitment
- Part 25 standard license term: 15 years; small satellite: 6 years; processing time: 6–9 months (uncontested GSO) to 24+ months (NGSO processing round). *(The adopted Part 100 R&O (2026-07-22) extends most space/earth-station terms to **20 years** and cuts the public-notice window to **15 days** from 30 — see below.)*
- Part 5 experimental: no commercial service allowed; 2–5 year terms; filing 3–6 months before launch
- ITU Article 22 EPFD limits: per-system limits for NGSO → GSO downlink and uplink interference; Resolution 76 adds aggregate limits for multiple NGSO systems
- ITU coordination pipeline: API establishes priority date (published in BR IFIC); CR/C → CR/D bilateral coordination; Notification → Master Register entry
- Kuiper initial grant: SAT-LOA-20190704-00057, July 30, 2020, FCC 20-102, 3,236 satellites Ka-band
- SpaceX Gen2 partial grant: FCC 22-91, December 1, 2022, 7,500 satellites Ku/Ka-band
- SpaceX Gen2 V/E-band: DA-24-1193, November 26, 2024
- AST SpaceMobile SCS: 248 satellites, 700 MHz / 850 MHz cellular bands, 2024 authorization
- **EPFD reform (FCC 26-26):** adopted 2026-04-30 (3–0), effective 2026-07-13; replaced fixed ITU Article 22 EPFD limits with performance-based GSO protection + mandatory good-faith coordination in 10.7–12.7 / 17.3–18.6 / 19.7–20.2 GHz — first US domestic divergence from the ITU EPFD standard
- **Part 100 (Space Modernization), FCC 26-47, SB Docket No. 25-306 — ADOPTED unanimously 2026-07-22, RELEASED 2026-07-23** (underlying NPRM published in the Federal Register as FR Doc 2025-22019 on 2025-12-05; NPRM comments 2026-01-20, replies 2026-02-18). **Status re-verified 2026-10-14:** the R&O had *still not* appeared in the Federal Register as a 2026 final rule (only the 2025 NPRM, FR Doc 2025-22019, is published) — ~12 weeks post-release and the effective-date clock still has not started; compliance trackers list "Federal Register publication of FCC 26-47" as a still-*future* step, and the opt-in bonded round remains **not yet operative**. The **effective-date mechanism is precise and two-track**: most of the Order takes effect **60 days after Federal Register publication**, *except* **§§ 9.10, 9.18, and 100.1–100.304** (corrected 2026-11-17 from the previously-recorded "100.1–100.34"; the R&O's ¶320 lists 100.1–100.304, the July-2026 fact sheet 100.1–100.305 — effectively all of Part 100) — the core new Part 100 licensing sections (which include the opt-in bonded processing round) — which become effective **only after OMB completes its PRA review of the new information collections**, announced separately by the Space Bureau via a later FR notice. **New structural detail (2026-10-14):** the adopted Part 100 bifurcates NGSO licensing into **two pathways** — a **processing-round route** (spectrum-sharing priority, but the $10 M declining bond + traditional 6/9-yr milestones) vs. a **non-processing-round route** (no round priority, no round bond, ITU-aligned milestones) — *priority traded for obligation*; it also **eliminates the standalone small-satellite framework** (bond exposure now tracks round participation, not satellite count) and moves the form model to **Form 312 + Schedule O + Schedule F** (see [[concepts/schedule-s]]). On the effective date, non-processing-round NGSO licensees are **immediately relieved of the round surety-bond requirement**, and applications pending as of that date generally continue under the rules in force when filed. So the round-relevant Part 100 sections are gated on **OMB**, not merely on the 60-day clock; this is why the 2026 third round (above) ran under legacy **Part 25**, not Part 100. The accompanying **FNPRM** (the only portion open for public comment) seeks comment on further reforms, including **Space-Based Experimental Licensing** and **NGSO call-sign merging**. The Report and Order + FNPRM relocates Part 25 into the new **Part 100** "licensing assembly line" with a **"default-to-yes" presumption** — a compliant application is presumed in the public interest *unless* it falls into one of **seven targeted-review categories** (Failure to Certify, Waiver Requests, Market Access, Foreign Ownership, **Processing Round**, Spectral Constraints, Federal Coordination). It **extends most space/earth-station license terms to 20 years** (from 15; shorter on request, early retirement allowed), **cuts the public-notice window to 15 days** (from 30) for typical requests, and **keeps the processing round but makes it opt-in and bonded** — a fixed **Jan 1–Oct 31 filing window** + a **$10 M surety bond** posted within 30 days of authorization that **declines to $0 at 90 % deployment** (plus milestone conditions). It also adopts adjacent-band **radio-altimeter coexistence** measures, a **Lower C-band incumbent-relocation** transition with FAA-retrofit rebates, and resolves 2020 C-band reconsideration petitions; enforcement includes automatic termination on milestone/operate failure, revocation, and forfeitures. This is a **process** overhaul distinct from the **FCC 26-26** EPFD interference-rule change above.
- **Processing-round lineage:** five modern Ku/Ka/V NGSO FSS waves — 2016 (OneWeb-triggered, closed 2016-11-15; first modern round), 2017, 2020 (Kuiper-triggered), 2021 (~81,195 sats requested), **2026** (third Ku/Ka + third V-band rounds opened by DA 26-552, 2026-06-05, cut-off 2026-07-06); ~43 NGSO FSS applications through 2021 (the 2026 round reopens the count); the round is a US-specific instrument with no clean six-region equivalent
- **2026 constellation grants (both waiver-conditioned on future-round participation):** SpaceX Gen2 "V3 Upgrade" **DA 26-36** (2026-01-09, +7,500 Gen2 → ~15,000 authorized; 50 %/2028-12-01, 100 %/2031-12-01); **Amazon Leo** (Project Kuiper rebranded) 2026-02-10 conditional grant (+4,504 = 3,212 Gen2 + 1,292 polar → 7,727 authorized; 50 %-by-2026-07-30 milestone)

---

## See Also

- [[sources/fcc-ibfs-portal-2023]]
- [[sources/fcc-space-bureau-2023]]
- [[sources/fcc-part-25-2024]]
- [[sources/itu-radio-regulations-article-22-2023]]
- [[sources/fcc-starlink-gen2-kuiper-rulings-2022-2024]]
- [[concepts/schedule-s]]
- [[concepts/epfd-equivalent-power-flux-density]]
- [[concepts/processing-round]]
- [[concepts/ngso-gso-coordination]]
- [[concepts/orbital-data-center]]
- [[concepts/leo-value-chain]]
- [[concepts/nemoclaw]]
- [[concepts/openclaw]]
- [[concepts/hermes-agent-framework]]
- [[concepts/nemotron]]
- [[concepts/aesa]]
- [[concepts/hybrid-phased-array]]
- [[entities/starcloud]]
- [[entities/ada-space]]
- [[entities/win-semiconductors]]
- [[synthesis/spacesharks-mission-desk-hackathon-plan]]
- [[synthesis/cdm-pc-decisioning]]
- [[synthesis/faa-notam-launch-lifecycle]]
- [[synthesis/space-regulatory-regimes-six-region]] — six-region (台美日韓中國歐洲) generalization of this US-centric spectrum-filing workflow
