---
type: concept
tags: [launch-hazard-area, lha, aha, aircraft-hazard-area, faa, space-launch, flight-safety, trajectory-dispersion, part-450, part-417, mission-desk]
---

# Launch Hazard Area (LHA) / Aircraft Hazard Area (AHA)

A **Launch Hazard Area (LHA)** — formally called an **Aircraft Hazard Area (AHA)** in current FAA Part 450 terminology — is the airspace volume closed to non-participating aircraft and maritime vessels around a rocket launch or re-entry event to ensure that the probability of debris striking an aircraft does not exceed a defined safety threshold. The LHA is the geometric product of a **flight hazard analysis** and is the single most operationally consequential output of that analysis, because it directly determines which flights are rerouted and by how much.

For the Spacesharks Mission Desk, the LHA polygon embedded in a launch NOTAM is the primary Phase 1 signal for pre-launch survivability assessment: an unusually large LHA relative to prior launches of the same vehicle is an early indicator of a trajectory change, reliability concern, or expanded mission scope. See [[synthesis/spacesharks-mission-desk-hackathon-plan]] §3 and [[concepts/notam-space-operations]].

## 1. Terminology: LHA vs. AHA vs. TFR

The term **LHA** (Launch Hazard Area) appears in older FAA literature (14 CFR Part 417, which governed expendable launch vehicle safety before Part 450 replaced it in March 2021). **AHA** is the current Part 450 term for the same concept extended to both launch and re-entry. A **TFR** (Temporary Flight Restriction) is one of the airspace tools used to implement an AHA, but is not the AHA itself — a single AHA may be implemented as a combination of TFRs, Warning Areas, ATCAAs (Air Traffic Control Assigned Airspace), and ALTRVs (Stationary Altitude Reservations).

**Current regulatory home:** 14 CFR Part 450 § 450.133 (Aircraft Hazard Areas) and Appendix B to former Part 417 (Flight Hazard Area Analysis for Aircraft and Ship Protection). See [[sources/faa-part-450-2020]].

## 2. Geometric derivation — how the AHA footprint is computed

The AHA is not a fixed circle around the launch pad. It is constructed from a **trajectory dispersion analysis** as follows:

### Launch-site AHA (near-field)
1. **Nominal trajectory simulation:** Compute the vehicle's planned trajectory from T-0 to stage separation or orbital insertion.
2. **Dispersed trajectory envelope:** Propagate Monte Carlo dispersions (wind, thrust variation, guidance error, structural failure modes) to find the farthest left/right crossrange, downrange, and uprange footprint positions.
3. **Bounding box:** Draw a polygon enclosing the four extreme dispersed positions (uprange, downrange, max crossrange left, max crossrange right).
4. **Near-launch radial expansion:** For the area immediately surrounding the launch site, add **5 nautical miles in every radial direction** as a buffer for short-range debris trajectories not captured by the trajectory dispersions.
5. **Altitude extent:** Surface to **100,000 ft MSL** for the launch-site AHA in most analyses; this is effectively "surface to unlimited" for commercial aviation (all commercial routes operate below 45,000 ft).

### Stage-impact AHA (downrange)
1. **Stage-2/upper-stage impact ellipse:** Compute the **three-sigma dispersion ellipse** for the planned impact location (Gaussian spread of potential impact points at the 3σ confidence level).
2. **10 nm buffer:** Extend both axes of the ellipse by 10 nautical miles.
3. **Infinite vertical extent:** The stage-impact AHA extends from surface to unlimited upward.

### Blast overpressure radius (land hazard — relevant for pad failures)
For catastrophic pad explosions, the overpressure radius is computed as:

```
R_op = 45 × (NEW)^(1/3)
```

where NEW = Net Explosive Weight (kg of propellant TNT equivalent). This formula yields meters; convert to nautical miles for the NOTAM polygon.

### Safety threshold
The AHA is sized so that for every aircraft that might be in the hazard area, the **individual expected casualty (Ec) probability does not exceed 1 × 10⁻⁶**. This is the FAA/Part 450 standard. The maritime ship threshold is 1 × 10⁻⁵.

## 3. What the LHA covers operationally

A single orbital launch from Kennedy Space Center can generate **four separate AHAs** filed as separate NOTAMs:

1. **Launch-site AHA** — surface to unlimited, covers the immediate pad area and low-altitude flight path (radius ~30 NM from KSC for Falcon 9)
2. **Ascent corridor AHA** — extends over the Atlantic trajectory (for KSC eastward launches), reaching hundreds of NM over ocean
3. **Stage-1 (booster) landing zone AHA** — covers the drone-ship or RTLS landing zone; activated and deactivated in real time as the booster descends
4. **Stage-2 re-entry/impact AHA** — covers the planned upper-stage disposal point; often extends into international airspace requiring foreign FIR coordination

For the Starship Super Heavy system, the expanded AHA for IFT-9 (May 2025 license modification) covered the Bahamas and Turks & Caicos Islands — affecting more than 175 airline flights with an average 40-minute delay per flight.

## 4. AHA size as an operational intelligence signal

An agent that tracks AHA polygon area over successive launches of the same vehicle can detect operationally meaningful changes:

| LHA area change (vs. prior flight) | Probable cause |
|-------------------------------------|---------------|
| Larger than previous flight | New trajectory, reliability reduction, expanded mission (RTLS add-on, new stage-2 disposal site) |
| Smaller than previous flight | Improved reliability score, simplified mission profile, SDI real-time shrink |
| Same polygon, different orientation | Trajectory azimuth change (inclination change, launch window timing) |
| New foreign FIR polygon added | Expanded trajectory (e.g., Starship eastward KSC launch adding Bahamas AHA that wasn't in Boca Chica trajectory) |

**Implementation:** Parse the NOTAM E) field coordinates list, compute the polygon area using the shoelace formula, store in the dataset as `{flight_id, aha_polygon_area_nm2, aha_vertex_count, aha_firs_affected}`, and compare against the rolling vehicle-family baseline.

## 5. Dynamic AHA: real-time shrinking during flight

Traditional AHAs are **static** — the full polygon is activated before launch and released after the flight. The FAA is moving toward **dynamic AHAs** that shrink in real time as the vehicle clears each hazard zone. This is enabled by the **Space Data Integrator (SDI)**, which feeds live vehicle state vectors into TFMS.

**Current state (2024–2026):**
- SDI is operational and used for every major US commercial launch.
- SpaceX shares live telemetry via SDI.
- FAA ATC can reroute aircraft dynamically when the actual debris falls within a **sub-corridor** of the pre-activated AHA polygon — aircraft that are outside the real-time debris cone but inside the pre-declared AHA polygon can be released into their original flight path sooner than the NOTAM expiry time.
- A formally designated "dynamic LHA" (dLHA) protocol does not yet exist as a named regulatory framework (as of mid-2026). The FAA uses SDI-enabled real-time monitoring and controller judgment rather than automated dLHA activation.
- The size of the AHA can **shrink over successive flights** as the operator accumulates reliability data — this is a vehicle-level learning effect across flights, not a within-flight dynamic. For Falcon 9, the AHA has decreased over the family's flight history (Falcon 9 + Heavy passed **656 launches by 2026-05-30**, with a single booster reaching a record **36th flight** in July 2026) compared to its early-2010s initial LHA sizing. For Starship, the AHA grew between IFT-4 and IFT-9 after the IFT-8 mishap increased conservative analysis inputs, then held across the V3 transition (Flight 12–13, 2026), and **stepped up again at Flight 14 (2026-09-28)** — the first Starship to reach orbit, whose Ship re-entry AHA was the first to cover an *orbital-energy* disposal corridor (deorbit burn → controlled reentry → offshore splashdown), a structurally wider re-entry hazard volume than the suborbital Ship splashdowns of Flights 12–13. The orbital step is the clean illustration of the §7 re-entry-AHA sizing rule applied to a full orbital decay, not a suborbital toss-back. **Flight 15 (launched 2026-11-13; Ship caught at the Starbase tower 2026-11-14) reversed this direction for the first time — CONFIRMED.** The 11-04 prediction is now realized in its structurally more important half: Ship 42 reached orbit, flew ~14 orbits / ~22.5 h, and was **caught by the launch-tower arms — the first catch of an orbital upper stage in history**, so its re-entry AHA is the **first Starship re-entry hazard volume to *relocate back to the launch site* rather than grow downrange** (vs Flight 14's widest-to-date downrange-ocean orbital corridor). The planned **symmetric double catch did NOT happen**: the **Super Heavy booster catch was called off** and the booster diverted to a controlled Gulf-of-Mexico splashdown ~6.5 min after liftoff (one report: broke up just before splashdown). So the realized flight carried a **per-stage composite AHA** — a *launch-site catch corridor* for the Ship **and** a *downrange-Gulf debris footprint* for the booster — not a single RTLS/downrange toggle. This is the within-family analogue of the Falcon 9 RTLS-vs-droneship AHA distinction (§3): a recovery-mode change, not a reliability change, driving the AHA geometry — and it shows recovery is a **per-stage** decision, so the AHA polygon-diff signal (§4) must be read per stage, with *either* stage's recovery mode waivable in flight (the booster catch was abandoned in flight, like Flight 14's reversed orbital-abort call), the "which corridor was used" signal resolving only in post-flight telemetry/AST. See [[concepts/launch-window-slip]] §3a for the full Flight 15 slip + per-stage-recovery detail (verified 2026-11-15) and [[synthesis/space-launch-airspace-integration-six-region]] §"Update — 2026-11-26". **Flight 16 (NET 2026-12-20; FAA single-launch license issued ~2026-12-15) is licensed to attempt the first-ever *symmetric double tower catch* — both Booster 23 and Ship 43 caught at Starbase** (booster catch ~T+6:29; Ship catch ~T+22.5 h). If both land, Flight 16 is the first flight to relocate *both* stages' re-entry/landing hazard volumes back to the launch site — the **first fully symmetric double-RTLS AHA**, completing the per-stage composite that Flight 15 realized only in half (Ship caught, booster waved off to the Gulf). The profile explicitly reserves more propellant for the booster boostback/landing to avoid Flight 15's low-propellant booster-catch wave-off, so an agent should watch for a *second* launch-site catch corridor (booster) appearing alongside the Ship's — and still hold the downrange-Gulf geometry open until post-flight telemetry/AST confirms the booster actually returned (see [[concepts/launch-window-slip]] §3a Flight 16 row).

**Trend (2024–2026):** The FAA CSINAS ConOps (Commercial Space Integration into the National Airspace System) calls for progressive adoption of **Time-Based Launch Procedures** — shifting from blanket airspace closures to per-flight dynamic corridors keyed to the actual vehicle state. **Measured result (FAA, 2026):** Time-Based Procedures + dynamic windows have already cut the *mean airspace-closure duration* from **more than four hours to just over two hours per launch** — the first quantified payoff of the blanket-closure → dynamic-corridor shift, on the way to single-digit-minute diverts for nominal flights. This is now backed by a statutory deadline: **§ 630 of the FAA Reauthorization Act of 2018** requires operational readiness for integrating space launch/reentry into the NAS by **December 31, 2026** (CRS R48582), and full Part 450 applies to every launch/re-entry license from **2026-03-10**. **As of 2026-12-18 (~2 weeks out) that deadline is set to be missed** — FAA program milestones point past it (NSIC final investment decision tied to FY2027; FAA-flagged 2027 regulatory overhaul) and **both CRS R48582 and the DOT Inspector General place *full* integration into existing NAS systems in FY2028–FY2032** (resolving the 11-26 single-source ~2028 flag) — but the efficiency gain it was meant to force is already realized (>4 h → ~2 h mean closure; Flight 15's return-to-site Ship catch above), so the miss is a framework-timeline slip, not an efficiency failure (see [[synthesis/space-launch-airspace-integration-six-region]] falsifier table).

**A second, distinct instrument (2026-08) — the "priority corridor".** The dynamic-shrink trend above keeps the AHA and contracts it. **[NSPM-17](https://www.whitehouse.gov/presidential-actions/2026/08/national-security-presidential-memorandum-nspm-17/) (National Space Transportation Policy, 2026-08-20)** adds the opposite move: **designate *priority airspace for critical space launch corridors*** — pre-allocating standing sky-lanes to launch so that aviation routes *around* the corridor rather than the launch AHA being carved *out of* shared airspace per-event. The FAA opened **RFI Docket FAA-2026-9736** ("Siting New Spaceports and Use of Priority Airspace for Critical Space Launch Corridors", Fed. Reg. **2026-08-25**), paired with a DOT-led spaceport-siting effort (180-day deadline). **Comment window closed 2026-10-26** (as of 2026-11-04 the RFI is information-gathering only — it selects no spaceport, no permanent corridor and no funding, so no standing-corridor designation yet exists; any binding move awaits a downstream NPRM/policy action). The forcing function is cadence: NSPM-17 targets **1,000 launches+reentries/yr by 2030 → 10,000 FAA-licensed/yr by 2035** — a volume the dynamic-shrink loop alone may not absorb. For an AHA-tracking agent this means a *potential future* in which some corridors carry a **standing** hazard-area designation (not a per-launch NOTAM), so the "no NOTAM filed near NET = slip" heuristic ([[concepts/launch-window-slip]] §5) will need a corridor-status exception — but that exception is not yet live and should not be coded against until rulemaking appears. The enclosure-vs-commons implications are in [[synthesis/space-launch-airspace-integration-six-region]] §"拉高維度 — priority corridors".

## 6. AHA and the NOTAM agent: what to extract

For each launch NOTAM the agent parses, extract and store:

```json
{
  "notam_number": "A1559/25",
  "vehicle": "STARSHIP",
  "flight": "IFT-9",
  "launch_site": "BOCA CHICA TX",
  "aha_type": "ascent+stage2",
  "effective_utc": "2025-05-13T23:30Z",
  "expiry_utc": "2025-05-14T01:35Z",
  "backup_windows": ["2025-05-14T23:30Z/2025-05-15T01:35Z", "..."],
  "aha_polygon_vertices": [
    "2400N07952W", "2318N07658W", "2211N07525W",
    "2320N07951W", "2340N08121W", "2346N08205W", "2400N08302W"
  ],
  "aha_firs_affected": ["MUFH", "MUHA", "MKJK"],
  "altitude_floor_ft": 0,
  "altitude_ceiling": "UNLIMITED",
  "airlines_affected_estimate": null,
  "aha_polygon_area_nm2": null
}
```

**Phase 1 decision verbs this enables:**
- **Predict:** Slip probability increases if no NOTAM filed within 72h of NET date, or if AHA includes new foreign FIR (regulatory coordination delay)
- **Recommend:** Defer any downlink scheduling window that overlaps the AHA activation time (SDR ground station operators near the launch corridor may see RF interference from the vehicle)
- **Brief:** Pre-launch survivability brief includes AHA size vs. vehicle baseline; flag if the current LHA is significantly larger than prior flights of the same vehicle

## 7. AHA for re-entry and EOL operations (Phase 5)

Re-entry AHAs are sized by the same dispersion-ellipse + buffer method, applied to the predicted impact point of the re-entering body. For:

- **Controlled re-entry (deorbit burn):** Tight dispersion ellipse + 10 nm buffer; NOTAM filed 48–72h in advance when the planned impact zone is defined
- **Uncontrolled/decaying re-entry:** AHA is not filed until the impact window narrows to a predictable footprint (typically within 12–24 hours). The NOTAM may cover very large ocean areas early and shrink as tracking improves.

For Spacesharks Phase 5, the agent should watch for re-entry NOTAMs filed under the satellite's operator name or NORAD ID as indicators that the deorbit has been initiated or that decay is imminent.

## 8. Six-region equivalents and the long-horizon view

The **AHA is a US Part 450 term**, but the underlying object — *the airspace volume closed so debris-strike risk stays below threshold* — exists everywhere under ICAO Annex 15, just under different names and sizing rules:

- **Europe:** published as **Temporary Danger Areas** by national ANSPs (e.g. SaxaVord/EGPX, Esrange/ESAA, Andøya/ENOR), pooled in [EUROCONTROL EAD](https://www.eurocontrol.int/service/european-ais-database); EASA/national flight-safety analysis rather than § 450.133. **Now validated end-to-end (2026-09-05):** Isar Aerospace Spectrum flight 2 reached orbit from Andøya (ENOR) — the first orbital launch from Western European soil — after the *same* danger-area auto-aborted its 2026-03-25 attempt when a vessel intruded; the Temporary-Danger-Area object behaves exactly like a US AHA (intrusion → abort) but is sized under national/EASA rules, not § 450.133 (see [[concepts/launch-window-slip]] §6a).
- **China (CAAC):** state-defined closure boxes — inland launch sites (Jiuquan/Xichang/Taiyuan) drop spent stages over *land*, so the "hazard area" can sit over populated terrain; notice is often short and the geometry is not published with US-style trajectory-dispersion transparency.
- **Japan (JCAB, RJJJ) / Korea (KOCA, RKRR):** standard advance danger-area NOTAMs for Tanegashima/Uchinoura and Naro launches.
- **Taiwan (CAA, RCAA):** rarely sizes its own AHA (no sovereign launch); its operational concern is PRC launch-debris hazard areas bordering the Taipei FIR.

The Ec ≤ 10⁻⁶ aircraft criterion (§3) is a US figure; the *concept* of a casualty-expectation ceiling is near-universal, but the exact threshold is nationally set — the same nationally-executed / globally-grammared split mapped in [[synthesis/space-launch-airspace-integration-six-region]].

**100-year trajectory (labeled scenario):** the static surface-to-unlimited AHA is a stopgap for an era when launches were rare. As cadence approaches airline-like frequency, the endpoint is the **dynamic, machine-readable, telemetry-shrunk hazard volume** (§5) — launch vehicles integrated as ordinary airspace users under ICAO higher-airspace-operations, with the AHA polygon contracting in real time around the actual debris cone. The invariant: air and orbit share the same vertical column below ~100 km, so hazard-area deconfliction is permanent — the only variable is how *finely* it is drawn.

## 9. Related pages

- [[synthesis/space-launch-airspace-integration-six-region]] — six-region air-navigation deconfliction map (台美日韓中國歐洲)
- [[concepts/notam]] — NOTAM base structure and retrieval
- [[concepts/notam-space-operations]] — all space-ops NOTAM subcategories
- [[concepts/launch-window-slip]] — how AHA activation interacts with slips and scrubs
- [[synthesis/faa-notam-launch-lifecycle]] — end-to-end agent guide
- [[sources/faa-part-450-2020]] — regulatory basis (§ 450.133 and Appendix B to former Part 417)
- [[sources/faa-ast-launch-licensing-2025]] — licensing chain upstream of each AHA
- [[sources/notam-starship-ift8-2025]] — concrete AHA example (IFT-8 scrub + IFT-9 expanded AHA)
- [[sources/faa-notam-search-2024]] — retrieval recipe for AHA polygon data
- [[synthesis/spacesharks-mission-desk-hackathon-plan]] — mission-desk agent that uses AHA data
