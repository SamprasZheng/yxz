---
type: concept
tags: [notam, faa, space-operations, space-launch, reentry, spectrum, aircraft-hazard-area, debris-response-area, sdi, mission-desk, regulatory]
---

# NOTAM — Space Operations Subcategories

This page covers the **space-operations-specific NOTAM subcategories** that are distinct from general aviation NOTAMs. For the base NOTAM structure, format, and retrieval methods, see [[concepts/notam]]. For the end-to-end agent integration guide, see [[synthesis/faa-notam-launch-lifecycle]].

The Spacesharks Mission Desk agent ingests all four subcategory types described here as Phase 1 (pre-launch) and Phase 5 (re-entry/EOL) signals. See [[synthesis/spacesharks-mission-desk-hackathon-plan]] §3.

## 1. Launch NOTAM (Aircraft Hazard Area — AHA)

The most common space-operations NOTAM type. Issued by the ARTCC (Air Route Traffic Control Center) responsible for the airspace surrounding the launch site. The NOTAM activates an **Aircraft Hazard Area (AHA)** that defines the debris-risk envelope.

**Regulatory basis:** 14 CFR Part 450 § 450.133 (flight hazard area analysis); 14 CFR § 91.143 (flight limitation in the proximity of space flight operations). See [[sources/faa-part-450-2020]].

**Safety criterion:** The AHA must be sized such that the expected number of casualties among the aircraft population in the hazard area does not exceed 1 × 10⁻⁶ per launch attempt. This is calculated using trajectory dispersion analysis (see [[concepts/launch-hazard-area]] for the geometric derivation).

**Required NOTAM content (per PHAM Chapter 31):**
- Keywords "airspace" and "space launch" or "space reentry" in the E) field
- Launch site description and geographic reference
- Effective times (B) field) and expiry (C) field) in UTC
- Backup launch date/time windows embedded in the E) field
- AHA polygon vertices in lat/lon (degrees-minutes format: `2400N07952W`)
- Altitude extent — defaults to **surface to unlimited** unless otherwise specified
- Availability of inflight status information for non-participating pilots (ATC frequency or phone number)
- Brief launch scenario narrative (vehicle name, flight designation, operator)

**Timing:** The NOTAM must be effective **no less than 30 minutes prior to flight** and must remain active until at least 30 minutes after the airspace can no longer be affected by the vehicle or its debris. In practice, launch operators file 48–72 hours in advance to allow pilots to plan around the closure.

**ARTCC codes for major US launch sites:**

| Launch site | Primary ARTCC | FIR identifier |
|-------------|--------------|----------------|
| Cape Canaveral / Kennedy Space Center | Jacksonville ARTCC | KZJX |
| Vandenberg SFB (Western Range) | Los Angeles ARTCC | KZLA |
| Starbase, Boca Chica TX | Houston ARTCC + Mexico City FIR | KZHU / MUFH |
| Mid-Atlantic Regional Spaceport (MARS) | Washington ARTCC | KZDC |

**Key distinction — AHA vs. TFR:** AHAs are trajectory-derived, surface-to-unlimited, and may span hundreds of nautical miles of ocean. A simple TFR (e.g., the standing Starbase TFR 5/3678 at 0–2,000 ft) is a facility-security measure, not a launch-hazard area. An agent should treat any NOTAM with the phrase "due to space launch" in the E) field and a `QRDCA` or `QRDXX` Q-code as an AHA, regardless of whether the word "TFR" appears.

**Three NOTAM types per launch event:**
1. **Airspace NOTAM** — activates the AHA (described above)
2. **Flow NOTAM** — route-guidance advisory for affected flights (issued by ARTCC traffic management unit)
3. **Security NOTAM** — coordinates UAS restrictions and perimeter-security measures (optional; more common for high-profile/crewed launches)

## 2. Re-entry and Stage-Separation NOTAMs

Re-entry vehicles (spent upper stages, reusable first stages, returning crew capsules) generate NOTAMs for:

- **Stage impact zones:** Expendable first/second stages have planned ocean impact zones. Each zone is an AHA, sized by the debris dispersion ellipse plus 10 nm buffer (see [[concepts/launch-hazard-area]]). A single Falcon 9 launch can generate two separate NOTAMs — one for the ascent corridor and one for the stage 2 re-entry/splashdown zone.
- **RTLS (Return to Launch Site) re-entry corridor:** When a reusable booster returns to the launch site (e.g., Falcon 9 booster at Cape Canaveral or Falcon Heavy side cores), a separate AHA NOTAM covers the re-entry trajectory and landing zone.
- **Starship orbital re-entry:** Generates a third AHA covering the re-entry corridor (currently over the Indian Ocean or Pacific for IFT missions; over the Bahamas/Turks & Caicos for Starship-at-KSC trajectories per the May 2025 license modification covering IFT-9).

**Verified example:** Starship IFT-5 (October 2024) generated NOTAM `F3682/24` specifically for the Ship (Stage 2) atmospheric re-entry and splashdown zone, in addition to the main AHA NOTAM for the ascent phase. By 2026 Starship had moved to **Version 3 (V3)**: Flight 12 (first V3, 2026-05-22) was declared a mishap and grounded pending an FAA-required investigation (closed 2026-07-13); **Flight 13** flew successfully 2026-07-24 from Pad B — after a T-0 ignition abort (2026-07-16, four engines failed to light) and a weather scrub (2026-07-23) — and was the first Starship to deploy operational payload (20 Starlink, suborbital). Each V3 flight still spawns the multi-AHA set (launch-site + ascent-corridor + booster-recovery + Ship re-entry), and the southernmost trajectories close airspace in the Mexico/Cuba/Jamaica/Cayman FIRs. **Flight 14** flew **2026-09-28 ~12:46 UTC** from Starbase Pad B (NET had slipped Sep 15 → Sep 28; launched on the slipped NET) and was the **first Starship to reach orbit** — so its Ship re-entry AHA was the first to cover an *orbital-energy* disposal footprint (a full deorbit-burn + controlled-reentry + offshore-splashdown corridor), the widest Starship re-entry hazard volume filed to date; 26 operational Starlink V3 deployed. See [[concepts/launch-window-slip]] §3a for the flight's in-flight reversed-abort and the clean program-schedule-slip resolution. **Flight 15** (launched **2026-11-13**; Ship caught at the Starbase tower **2026-11-14**) **inverted the re-entry NOTAM geometry for the first time — CONFIRMED.** Ship 42 reached orbit, flew ~14 orbits / ~22.5 h, and was **caught by the launch-tower arms — the first catch of an orbital upper stage in history**, so its re-entry/landing AHA **relocated back toward Starbase** rather than persisting as a downrange splashdown corridor. But the planned **double catch was only half-realized**: the **Super Heavy booster catch was called off** and the booster diverted to a Gulf-of-Mexico splashdown ~6.5 min after liftoff — so the flight generated a **per-stage composite re-entry NOTAM set** (a launch-site Ship catch corridor *plus* a downrange-Gulf booster footprint), and an agent must hold **both** geometries open until post-flight telemetry/AST confirms which corridor each stage actually used (either stage's recovery mode is waivable in flight). See [[concepts/launch-window-slip]] §3a (verified 2026-11-15) + [[concepts/launch-hazard-area]] §5 + [[synthesis/space-launch-airspace-integration-six-region]] §"Update — 2026-11-26". **Flight 16** (NET **2026-12-20**; FAA single-launch license issued ~2026-12-15) is licensed to attempt the **first-ever double tower catch** — both Booster 23 *and* Ship 43 caught at Starbase — so an agent should expect its NOTAM set to carry **two** launch-site catch corridors (booster + Ship) rather than Flight 15's one-catch-plus-downrange-splashdown composite; until post-flight telemetry/AST confirms the booster returned, hold the downrange-Gulf geometry open as a per-stage contingency (Flight 15's booster catch was waved off in flight). See [[concepts/launch-window-slip]] §3a Flight 16 row + [[synthesis/space-launch-airspace-integration-six-region]] §"Update — 2026-12-18".

**EOL/deorbit NOTAMs:** Controlled satellite re-entry generates NOTAMs for the predicted impact footprint. These are issued by the range authority responsible for the disposal trajectory, coordinated through the operator's deorbit plan filed with the FAA. For uncontrolled re-entries, the FAA issues a NOTAM when the impact window narrows to less than 12 hours and the footprint is defined with sufficient confidence. For Spacesharks Phase 5 (EOL & deorbit), an agent should poll NOTAM Search for the satellite's catalog number or operator name during the predicted decay window.

## 3. Debris Response Area (DRA) NOTAM

A **DRA** is a reactive NOTAM activated only after an anomaly occurs during flight — it is NOT issued pre-launch. Activation criteria: FAA receives confirmation that a space vehicle malfunction has produced unplanned debris capable of endangering aircraft.

**Activation sequence:**
1. Vehicle telemetry shows anomaly (explosion, breakup, loss of control)
2. FAA range safety officer / SDI system detects debris event
3. FAA issues emergency DRA NOTAM — aircraft in the area receive immediate ATC alerts and rerouting instructions
4. DRA remains active until all debris has reached the surface
5. FAA issues DRA closeout NOTAM / alert

**SDI role:** The **Space Data Integrator** (SDI) feeds real-time vehicle state vectors (position, altitude, velocity, deviation from planned trajectory) into the FAA's Traffic Flow Management System (TFMS). SDI is now operational and used for every major US commercial launch. SpaceX is the primary operator currently sharing telemetry. SDI enables the FAA to detect a vehicle breakup within seconds of telemetry loss and trigger the DRA NOTAM faster than the traditional range-safety phone-call chain.

**Agent implication:** A DRA NOTAM appearing in the feed for a vehicle the agent is tracking is a high-confidence signal of a launch failure. Cross-check against the NOTAM E) field for the vehicle name, then immediately:
- Update the launch phase status to `ANOMALY`
- Trigger Hermes skill `score_launch_failure_probability` if available
- Check FAA AST statements for mishap investigation opening

## 4. Spectrum / RF NOTAMs

These NOTAMs cover temporary frequency use, transmitter activation, or radio silence requirements associated with space operations. Less commonly searched by satellite operators but relevant for:

- **Telemetry and tracking activation windows:** Some range safety NOTAMs specify the transmitter frequency bands used for range tracking during a launch. This is operationally relevant for ground stations that share frequency allocations with range tracking radars.
- **Radar / uplink interference zones:** High-power radar transmitters used for space surveillance (e.g., Space Fence) can generate RF NOTAMs when their scan patterns intersect with instrument approach corridors.
- **GPS jamming notices:** FAA issues GPS interference NOTAMs (typically under the `QNMAS` Q-code) for range safety testing and some launch activities that generate GPS signal degradation in surrounding airspace. These affect instrument approaches and en-route navigation, and are therefore listed in the NOTAM feed under affected ARTCCs.

**For Spacesharks Phase 4 interference attribution:** When investigating downlink degradation, cross-check the GPS NOTAM feed for the time window. A GPS jamming NOTAM overlapping the satellite's downlink window is a possible environmental interference source. Query NOTAM Search with keyword "GPS" or "GNSS" filtered to the relevant ARTCC.

Q-codes relevant to spectrum/RF NOTAMs:

| Q-code | Meaning |
|--------|---------|
| `QNMAS` | GPS/GNSS navigation aid — signal unreliable or unavailable |
| `QNMAU` | GPS/GNSS navigation aid — unserviceable |
| `QNTAU` | TACAN — unserviceable (less relevant but shares spectrum) |

## 5. NMS modernization and ICAO format transition (2026–2028)

**NMS deployment (April 18, 2026):** The FAA replaced its 1980s-era U.S. NOTAM System (USNS) with the cloud-based **NOTAM Management Service (NMS)**, deployed April 18, 2026 between midnight–04:00 Eastern. The system processes 4+ million NOTAMs per year. This was a back-end replacement; NOTAM content, format, and the public search interface at `notams.aim.faa.gov/notamSearch/` are unchanged. **Verified outcome (2026-08):** DOT/FAA described the cutover as completed at "record speed" with a transparent transition and no reported operator-facing outage — this closes phase one of NOTAM modernization; the "harder half" (the domestic→ICAO format retirement below) is what remains.

**Statutory context (2026):** The full **14 CFR Part 450** rule applies to *all* FAA launch/re-entry licenses from **March 10, 2026** (end of the Part 415/417/431/435 legacy transition), and the **FAA Reauthorization Act** requires the agency to complete space-launch integration into the NAS by **December 2026** — the legal forcing-function behind the CSINAS efficiency push (**as of 2026-11-26 this deadline looks set to be missed**: NSIC final investment decision tied to FY2027, a FAA-flagged 2027 regulatory overhaul, and a single-source ~2028 full-integration projection — though the efficiency gain it was meant to force is already realized; see [[synthesis/space-launch-airspace-integration-six-region]] falsifier table). Under Time-Based Procedures + dynamic windows the FAA now reports mean airspace closures cut from **more than four hours to just over two hours per launch**; TFR/AHA/DRA for a given operation are bundled in an **Airspace Management Plan (AMP)**.

**Policy context (2026-08) — priority launch corridors:** [NSPM-17](https://www.whitehouse.gov/presidential-actions/2026/08/national-security-presidential-memorandum-nspm-17/) (2026-08-20) directs the FAA to designate **priority airspace for critical space launch corridors**; the FAA opened **RFI Docket FAA-2026-9736** (Fed. Reg. **2026-08-25**, comments **closed 2026-10-26** per FR metadata / 2026-10-27 per regulations.gov; **confirmed 2026-11-26 the RFI has produced no follow-on NPRM or final rule** — it remains information-gathering only, no spaceport selected, no permanent corridor, no funding; industry commentary notes the corridor concept revives the contested 2019 Airspace Access Priorities ARC work). The RFI's two halves: (a) **spaceport siting** — explicitly revives previously-stalled proposals (Spaceport Shiloh FL, Camden GA, a Puerto Rico site) and solicits unconventional concepts including **oil-rig-platform launch sites**, scored on safety, open-water overflight, limited foreign overflight, utilities/road access and room to grow; (b) **priority corridors** — asks whether corridor access should vary by payload type (**commercial / civilian / national-security**) and whether **fees, operational restrictions, or governance requirements** should apply, plus emergency procedures and whether corridors serve all spaceports or only major federal ranges. If corridors carry a *standing* designation, some launches may eventually route through pre-allocated airspace rather than a fresh per-event AHA NOTAM — an agent's "NOTAM filed?" signal would then need a corridor-status branch. Analysis in [[synthesis/space-launch-airspace-integration-six-region]]; AHA-parsing impact in [[concepts/launch-hazard-area]] §5.

**ICAO format transition (planned late 2027 – early 2028):** The FAA missed its December 2024 target for full ICAO format adoption. As of April 2026, NOTAMs remain available in domestic, ICAO, or plain-language formats simultaneously. Full retirement of the domestic format is planned for late 2027 or early 2028.

**What changes for space ops:** The ICAO format separates altitude limits into explicit `F)` (lower) and `G)` (upper) fields, making the `surface to unlimited` specification machine-parseable without text extraction from the E) field. Agent code written today against the E) field regex will continue to work through at least 2027; add `F)` and `G)` field parsing as a non-breaking upgrade when the ICAO transition completes.

**SWIM / FNS programmatic access:** Unchanged by NMS deployment. Continue to use `scds.faa.gov` account → AIM FNS subscription → FIL SFTP initial load + JMS real-time updates. Reference implementation: `github.com/faa-swim/fns-client`. Payload format remains AIXM 5.1 XML.

## 6. Foreign FIR NOTAM coordination (international launch trajectories)

For launches with trajectory segments over foreign FIRs, the FAA must coordinate AHA NOTAMs with the relevant Air Navigation Service Providers (ANSPs). Typical coordination timeline: **7–10 days** for ANSPs familiar with US space operations. This is a documented bottleneck in the FAA Space CDM (Collaborative Decision Making) process.

Affected FIRs for common US launch trajectories:

| Trajectory | Foreign FIRs affected |
|------------|----------------------|
| Starship Boca Chica eastward | MUFH (Mexico City), MUHA (Havana), MKJK (Kingston), TJZS (San Juan) |
| Falcon 9 from KSC to LEO ISS | KZJX, KZMA, then Caribbean FIRs |
| Vandenberg Polar/SSO | Pacific FIRs (KZOA, then Fukuoka / Auckland depending on trajectory) |

An agent monitoring a launch from an non-US site (e.g., Rocket Lab Electron from Mahia, New Zealand) should query the relevant national NOTAM database. Rocket Lab New Zealand operations appear under **NZZO** (Oceanic FIR) and nearby ARTCCs. NOTAM `B0423/26` (Electron launch, 2026) is a documented example.

### Six-region launch-NOTAM origination (台美日韓中國歐洲)

Who *originates* a launch NOTAM is a function of who launches — a different question from who *receives* one. The full map (governance models, ICAO Annex 15 global-standard framing, 100-year view) is [[synthesis/space-launch-airspace-integration-six-region]]; the operational summary:

| Region | Issuing authority | Origin FIR(s) | Practice an agent must expect |
|---|---|---|---|
| **US** | FAA AIM | KZ** ARTCCs | 48–72 h advance; SDI dynamic-corridor shrink; CSINAS Time-Based Procedures |
| **Europe** | EUROCONTROL **EAD** + national ANSPs (NATS/CAA, LFV, Avinor, Isavia) | EGPX/ESAA/ENOR/BIRD | **Temporary Danger Areas** for SaxaVord/Esrange/Andøya; pooled in EAD; Isar Spectrum flight 2 **auto-aborted 2026-03-25** when a vessel entered the Andøya danger zone, then **reached orbit 2026-09-05** (first orbital launch from Western European soil) — the pooled Danger-Area model validated end-to-end |
| **China** | **CAAC** (state) | ZBPE/ZSHA/ZGZU | **Short-notice**; inland sites drop spent stages over land (Zhuque-3 land-recovery over Gansu 2026-08-10); a **near-weekly Wenchang → Philippine-EEZ drop-zone cadence** (LM-12 2026-08-16 near Palawan/Tubbataha; LM-5 2026-08-24; LM-12 2026-09-17 ~25 NM from Puerto Princesa; **LM-8A 2026-09-23** Drop Zone 1 in the PH EEZ; **LM-8A 2026-10-25** ~10:03 AM PhST, Drop Zone 1 in the PH EEZ + Drop Zone 2 in PH archipelagic waters, debris-toxicity warning; **LM-12 2026-11-09** ~04:24 AM PhST from Wenchang, drop zone ~25 NM from Puerto Princesa / ~19 NM from the Tubbataha Reefs — the pattern is confirmed to have **held into November**) published as PhilSA "aerospace flight activity" NOTAMs reaching CAAP (Philippines) + RCAA (Taipei); closures double as strategic signaling |
| **Japan** | **JCAB** | RJJJ (Fukuoka) | Tanegashima/Uchinoura (JAXA) + Hokkaido (Interstellar); standard advance filing |
| **Korea** | **KOCA / MOLIT** | RKRR (Incheon) | Naro launches; region dominated by **DPRK** missile/launch danger-area NOTAMs spilling into RKRR/RJJJ |
| **Taiwan** | **CAA / MOTC** | RCAA (Taipei) | **No sovereign orbital launch** → almost never originates a launch NOTAM; reacts to PRC launch-debris NOTAMs bordering RCAA |

The operationally important asymmetry for a Taiwan-seated mission desk: it is a **NOTAM recipient, not originator** — the airspace-layer instance of the recurring upstream-strong/midstream-absent pattern ([[synthesis/leo-taiwan-odc-gap]]). The cross-FIR coordination bottleneck (7–10 days) noted above is itself a slip driver the agent should model ([[concepts/launch-window-slip]]).

## 7. Spacesharks integration decision table

| Phase | NOTAM subcategory | Agent action |
|-------|------------------|-------------|
| Phase 1 (Pre-launch) | Launch AHA NOTAM (NOTAMN) | Extract window B/C, vehicle, backup dates; compute slip probability |
| Phase 1 (Pre-launch) | NOTAMR / NOTAMC | Detect slip; recompute conjunction screening epoch; emit CDM re-screen event |
| Phase 2 (Launch & ascent) | DRA NOTAM | Flag anomaly; update launch phase to ANOMALY; open mishap investigation watch |
| Phase 4 (On-orbit ops) | GPS/GNSS NOTAM | Check overlap with downlink schedule; attribute interference |
| Phase 5 (EOL/Deorbit) | Re-entry impact zone NOTAM | Parse footprint polygon; compute casualty risk overlap; update deorbit tracking |

## 8. Related pages

- [[synthesis/space-launch-airspace-integration-six-region]] — six-region air-navigation deconfliction map; who originates vs. receives launch NOTAMs
- [[concepts/notam]] — NOTAM base structure, number format, ICAO format fields, retrieval methods
- [[concepts/launch-hazard-area]] — geometric derivation of AHA footprints, trajectory dispersion, dynamic LHA trends
- [[concepts/launch-window-slip]] — NOTAM lifecycle during slips and scrubs
- [[synthesis/faa-notam-launch-lifecycle]] — end-to-end agent integration guide
- [[sources/faa-notam-search-2024]] — retrieval recipe with code
- [[sources/notam-starship-ift8-2025]] — IFT-8 scrub case study
- [[sources/faa-part-450-2020]] — regulatory basis
- [[sources/faa-ast-launch-licensing-2025]] — licensing chain
- [[synthesis/spacesharks-mission-desk-hackathon-plan]] — agent that ingests these signals
- [[concepts/orbital-data-center]] — downstream consumer of launch-window signals
