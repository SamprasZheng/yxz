---
type: concept
tags: [space-launch, notam, faa, slip, scrub, mission-desk, firefly, regulatory]
---

# Launch Window Slip

A **launch window slip** is any postponement of a scheduled T-0 (lift-off time) to a later instantaneous moment or window, whether within the same day, to the next day, or to a future date. Scrubs (same-day aborts after count has started), slips (pre-count rescheduling), and holds (intra-count pauses) have distinct NOTAM implications that downstream orbital-data-center mission-desk agents must track to score slip probability and update conjunction-avoidance timelines.

## 1. Window taxonomy

| Term | Definition | NOTAM consequence |
|------|-----------|-------------------|
| **Instantaneous launch window** | A single second of T-0 — the only moment when the vehicle will achieve the desired orbit (phasing, Sun-synchronous plane, rendezvous). Any delay of 1 second misses the window. | New NOTAM required for each daily instantaneous attempt |
| **Launch window** | A continuous span of minutes to hours during which launch is acceptable (less-critical phasing). | One NOTAM covers the window; slip within window has no NOTAM consequence |
| **Hold** | Countdown pause at a pre-defined T-minus mark (T-9 min for Falcon 9, T-40 s for Starship). | No NOTAM change during a hold; if hold extends past window expiry the NOTAM lapses |
| **Scrub** | Launch attempt terminated; rescheduled to a later day. | Original NOTAM is cancelled (NOTAMC) or allowed to expire; new NOTAM filed for next attempt |
| **Slip** | Rescheduling before count started; window moved forward 1+ days. | NOTAMR (replacement) referencing original NOTAM number, or fresh NOTAMN for new window |
| **Wave-off** | Abort just before or during ignition sequence; emergency hold. | Existing NOTAM cancelled; new NOTAM filed for rescue window if within same day |

## 2. Slip mechanics — what triggers a slip

Slip drivers fall into five categories (from mission-desk perspective):

1. **Regulatory**: FAA license not yet issued or modified; mishap investigation open (e.g., SpaceX could not launch IFT-9 until FAA closed the IFT-8 mishap investigation, May 2025). FAA license modification for IFT-9 issued May 15, 2025 — launch NET May 22.
2. **Weather**: Range safety weather rules (upper-level winds, anvil cloud, lightning); launch-site surface winds. Weather scrubs are the most frequent same-day cause.
3. **Technical / vehicle**: Subsystem anomaly found during terminal count (e.g., IFT-8 scrub March 3 2025: unacceptable pressures on ground spin-start system for two outer booster engines — traced to ground hardware misconfiguration, fixed overnight; launched March 6).
4. **Range / airspace conflict**: Aircraft intrusion into hazard area forces scrub (documented example in FAA Safety Briefing: GA aircraft penetrated AHA, launch scrubbed, new NOTAMs required). Coast Guard maritime patrol conflict can similarly force a wave-off.
5. **Conjunction / collision avoidance**: LCOLA (Launch Conjunction/Collision Avoidance) analysis detects unacceptable probability of collision with existing on-orbit assets during ascent phase; operator delays until conjunction clears. TraCSS (NOAA) provides LCOLA screenings; SpaceX joined as beta user 2024.

## 3. NOTAM lifecycle during a slip

```
L-72h (earliest)
 └─ Operator / range files NOTAM (NOTAMN)
    Window: B) = T-0 UTC, C) = T-0 + window duration
    E) field includes backup dates
        │
    T-0 window opens
        │
   ┌────┴──────────────────────────────────────────────────┐
   │  LAUNCH occurs ──► NOTAM expires / auto-cancels        │
   │                                                        │
   │  HOLD within window                                    │
   │    No NOTAM change if window still active              │
   │                                                        │
   │  SCRUB within window                                   │
   │    NOTAMC issued cancelling original                   │
   │    Operator prepares new NOTAMN for next attempt       │
   │                                                        │
   │  SLIP (pre-count, >24h)                                │
   │    NOTAMR issued — replaces original, new B)/C)        │
   │    Original NOTAM number referenced in header          │
   └────────────────────────────────────────────────────────┘
```

**IFT-8 concrete example (verified):**
- Original NOTAM window: March 3, 2025 23:15 UTC – March 4 01:09 UTC (Gulf of Mexico TFR issued)
- IFT-8 scrubbed March 3 at T-40s hold
- New NOTAM published for March 4 window (18:12–21:05 CST / ~00:12–03:05 UTC March 5)
- Backup dates in NOTAM: March 3, 4, 5, 6, 7 as listed in original Notice to Mariners
- Launch occurred March 6, 2025 23:31 UTC

**IFT-9 concrete example (verified):**
- NOTAM A1559/25: effective 2025-05-13 23:30 UTC, expiry 2025-05-14 01:35 UTC
- Backup windows: May 14, 15, 16, 17 at same hours embedded in E) field
- Actual launch: May 27, 2025 23:36 UTC — the ~2-week gap reflects FAA license modification (May 15) + mishap investigation closure

## 3a. Empirical slip record — Starship 2025 → 2026 (dated)

The single richest public slip dataset is the Starship flight-test campaign. Extending the IFT-8/IFT-9 examples forward gives a full-year cadence the mission-desk agent can calibrate against (all verified against SpaceX/Spaceflight Now/SpacePolicyOnline reporting):

| Flight | Vehicle | Target → actual launch | Slip drivers | Outcome |
|---|---|---|---|---|
| **IFT-8** | Block 2 | Feb 28 → **Mar 6, 2025** (6-day slip) | ground spin-start pressure (tech) + weather | Ship lost T+8:26; triggered mishap investigation |
| **IFT-9** | Block 2 | ~May 13 NOTAM → **May 27, 2025** (~14-day slip) | **regulatory** (IFT-8 mishap closure + license mod May 15) | Launched; loss of attitude control, no Starlink-sim deploy |
| **IFT-10** | Block 2 | **Aug 26, 2025** | recovered after two Aug scrubs | **Success** — all objectives; first successful 8-Starlink-sim deploy; B16 hard splashdown (no catch) |
| **IFT-11** | Block 2 (last) | **Oct 13, 2025** | nominal | **Success** — booster soft splashdown, ship suborbital splashdown +1h06; final Block 2 flight; last flight of 2025 |
| **Flight 12** | **V3** | May 19 → scrub May 21 → **May 22, 2026** | pad/first-of-type readiness (new Launch Pad 2) | **Partial** — Ship 39 reached payload deploy (20 sims + 2 modified Starlink V3); Booster 19 broke up over the Gulf after off-nominal flip |
| **Flight 13** | V3 (Booster 20) | Jul 16 T-0 auto-abort → Jul 23 weather scrub → **Jul 24, 2026 22:45 UTC** (~8-day slip) | **technical** (flight-software auto-abort at T-0: Raptor oxidiser turbopump anomaly on ~6 engines) + weather | **Success** — all mission goals met; **first 20 operational Starlink V3 sats deployed** (6 camera-equipped); Ship soft splashdown Indian Ocean; Booster 20 hard splashdown (only 10 of 13 landing-burn engines relit, ~5 at splashdown; no catch attempted) |
| **Flight 14** | V3 / Block 3 (Booster 21 + Ship 41) | NET Sep 15 → slipped to NET Sep 28 → **launched Sep 28, 2026 ~12:46 UTC (8:46 a.m. EDT)** from Starbase Pad B | pre-flight readiness (Booster 21/Ship 41 static-fire + FAA review); launched *on* the slipped NET, no further slip | **Success — first Starship to reach orbit.** First orbital-insertion maneuver achieved; **26 operational Starlink V3 deployed** (as planned, up from Flight 13's 20); nominal booster offshore landing burn, nominal deorbit burn + controlled reentry + nominal ship offshore splashdown. SpaceX ended the flight **~7 h early** (returned at the first scheduled mission checkpoint) and still called it a success — **both primary objectives (reach orbit + add Starlink to the constellation) met**. **In-flight twist:** one of the Ship's six upper-stage engines went out during ascent; SpaceX spokesperson Dan Huot *announced the orbital attempt was called off*, then flight controllers **reversed the call and pressed ahead to orbit** — a human-in-the-loop range-safety decision reversed mid-ascent (distinct from Flight 13's pre-ignition auto-abort below). The engine-out then forced an **early single-engine deorbit after ~1 orbit (~3 h 9 m of a planned ~10 h / ~6-orbit, ~275 km profile), Pacific splashdown west of Chile**; all 26 Starlink V3 later confirmed nominal. *(Sources: space.com Flight-14 live + success reports, ABC News, CNN; Interesting Engineering / Notebookcheck / keeptrack.space for the orbit/duration refinement, accessed 2026-10-12.)* |
| **Flight 15** | V3 / Block 3 (Booster 22 + Ship 42) | NET 2026-11-12 (ATC slides) → **launched 2026-11-13** (program-schedule slip from the Oct-12 "~Oct 19" estimate, no mishap; FAA-licensed just before flight) | pre-flight readiness **+ a new-maneuver-class license clock** (RTLS + tower catch for both stages), which stretched the no-mishap tail to ~1 month vs Flight 14's clean 13-day NET slide | **Success (partial recovery) — second Starship ever to orbit + the FIRST-EVER tower catch of the upper stage** (verified 2026-11-15, resolving the 11-04 "pending" flag). Deployed **Starlink Group 31-2**; flew **~14 orbits / ~22.5 h**, then the **Ship was caught by the Starbase tower "chopstick" arms on 2026-11-14** — the first catch of an orbital upper stage in history ("Starship lands from orbit for 1st time"). The planned **double catch did NOT occur**: the **Super Heavy booster catch was called off** and the booster diverted to a controlled Gulf-of-Mexico splashdown ~6.5 min after liftoff (one report: it broke up/exploded moments before splashdown). So Shotwell's flagged **double-RTLS was only HALF-realized** → a **mixed per-stage AHA profile** (Ship RTLS catch at Starbase + Booster downrange-Gulf splashdown), *not* the symmetric double-return corridor predicted on 11-04. *(Sources: Wikipedia "Starship flight 15", Starlust, space.com Flight-15 live, The Statesman, Orbital Radar, accessed 2026-11-15 — note: WebFetch egress was DNS-blocked this session, so these are WebSearch-index syntheses cross-read across ≥4 outlets, not primary-page reads.)* |
| **Flight 16** | V3 / Block 3 (Booster 23 + Ship 43) | **NET Dec 20, 2026** (75-min window opens 3:00 p.m. CT; backup attempts Dec 21/22; standdown to **2027-01-04** if scrubbed) — **FAA single-launch license issued ~2026-12-15 (public 12-16), resolving the 12-08 "approval pending" flag** | pre-flight readiness + FAA approval (now **granted**); both stages full-duration static-fired | *Forward — licensed, not yet flown.* **Recovery profile now RESOLVED = the full symmetric double catch** (the item the 12-08 pass left split): SpaceX will attempt to catch **both** Booster 23 *and* Ship 43 at the Starbase tower — the first-ever double tower catch, i.e. the deferred booster half of Flight 15 together with a repeat Ship catch (booster catch ~T+6:29; Ship catch ~T+22.5 h, the following day). Two flight-profile changes directly target Flight 15's waved-off booster catch: **MECO set ~1 s earlier + more propellant reserved** for boostback/landing (Flight 15's booster catch was called off on low propellant), and the Starlink V3 payload trimmed to **24**. If both land, Flight 16 is the **first flight to complete the symmetric double-RTLS** the 11-04 pass predicted — a full both-stages-return-to-Starbase AHA (§5, [[concepts/launch-hazard-area]]). A filed AHA NOTAM near NET confirms the attempt; its absence is the early slip flag (§5). **One unreliable outlier flagged** (schema contradiction rule): a single source (Nature World News) placed Flight 16 at LC-39A Florida — contradicted by all other outlets (Starbase, TX) and internally inconsistent → treated as erroneous. *(Sources: SpaceX Flight-16 page, Teslarati, Space.com, ShiftDelete, Light Reading, Stocktwits, Driveteslacanada, TeslaNorth, Digg — accessed 2026-12-18; WebSearch-index synthesis across ≥6 outlets, WebFetch egress DNS-blocked.)* |

**Slip patterns the record confirms:**
- **Regulatory holds dominate the tail.** The two longest slips (IFT-9 ~14 days; the ~7-month IFT-11 → Flight 12 gap) were driven by *mishap investigation + first-of-type vehicle bring-up*, not weather. A filed NOTAM during an open mishap investigation carries `P(launch_in_window) ≈ 0.05` (see [[sources/notam-starship-ift8-2025]] §5).
- **The T-0 flight-software auto-abort is a distinct slip class the agent must not confuse with a scrub.** Flight 13's 2026-07-16 attempt was aborted by the *vehicle's own avionics* at T-0 (Raptor oxidiser-turbopump anomaly on ~6 engines), not by range/weather/ATC — a **wave-off** in §1 terms. Two operational consequences: (a) the AHA NOTAM stays *valid across the whole multi-attempt cluster* because the backup windows in the E) field already covered Jul 23–24, so an agent sees **no NOTAMR/NOTAMC** between the abort and the eventual launch — the launch-happened signal must come from telemetry/AST, not from a NOTAM state change; and (b) an auto-abort followed by same-hardware re-flight days later (here after "post-abort engine work") carries a *lower* residual slip probability than a mishap-triggered scrub, because the fault was caught pre-ignition with the vehicle intact.
- **Cadence maturity lowers per-flight slip risk.** Block 2's mid-campaign flights (IFT-10, IFT-11) launched near their first NOTAM window, and the **V3 block itself matured fast** — first V3 (Flight 12) was *partial* with a lost booster, second V3 (Flight 13) met *all* mission goals and flew the first operational Starlink V3s. The historical Starship scrub weight (`0.35` in §5 below) is dominated by early-campaign and first-of-type flights (IFT-8, Flight 12) and should be **conditioned on vehicle-block maturity**, not applied as a flat constant.
- **An in-flight *reversed* abort is a third class, distinct from both scrub and pre-ignition auto-abort.** Flight 14 (2026-09-28) added a case the earlier record did not have: a fault (one of six Ship engines out) appeared *after* a nominal lift-off, SpaceX verbally *called off* the orbital attempt, then **reversed the call in flight** and reached orbit anyway. For an agent this means the launch-outcome signal cannot be read from a single mid-flight status callout — an "attempt called off" announcement can be rescinded seconds later, so the authoritative state is the post-flight telemetry/AST record, not real-time commentary (the same "don't trust the intermediate state" lesson as the T-0 auto-abort's no-NOTAMR gap, one phase later). It also shows the AHA/corridor must stay held open through a mission whose *own operator* was uncertain mid-ascent — an argument for the telemetry-keyed dynamic-shrink loop ([[concepts/launch-hazard-area]] §5) over a static window.
- **A program-schedule NET slip resolves clean — confirmed.** Flight 14's Sep 15 → Sep 28 NET slide (no mishap open) was classed above as a *program-schedule* (hardware/readiness) slip, the bounded-by-hardware class vs. the investigation-driven tail; it then **launched on the slipped NET with no further slide**, confirming the thesis that a no-mishap NET slip has a short, hardware-bounded tail (unlike IFT-9's ~14-day regulatory tail). The NET remains the earliest observable slip signal; a filed AHA NOTAM near NET confirms an attempt, its absence an early slip flag (§5).
- **…but a mission-profile upgrade *extends* the program-schedule slip tail — Flight 15 (CONFIRMED 2026-11-15).** Flight 15's ~3–4-week slide (the Oct-12 "~Oct 19" estimate → **launched 2026-11-13**) was *also* a no-mishap program-schedule slip, but it confirmed the hardware-bounded tail is **not uniformly short** — it lengthens when the flight adds a *new, higher-risk objective*. Flight 15's jump to a first-ever **upper-stage tower catch** (the Ship catch; the booster catch was already proven) was a mission-scope expansion requiring a new FAA license covering RTLS + catch, so the ~1-month readiness tail was gated by *licensing a new maneuver class*, not just vehicle turnaround — vs Flight 14's clean 13-day NET slide. **Agent lesson, now empirically anchored:** condition the program-schedule slip estimate on **mission-novelty**, not just mishap-vs-no-mishap — a first-of-kind recovery profile sits *between* the short hardware tail (Flight 14, 13 days) and the long regulatory tail (IFT-9, ~14 days of *mishap-closure*), because it carries its own license-modification clock even with no mishap open.
- **Recovery is a *per-stage* decision, so the AHA is a per-stage composite, not a single RTLS/downrange toggle (new with Flight 15).** The 11-04 pass predicted Flight 15 would run the AHA polygon-diff "in reverse" — a symmetric **double-RTLS** returning both stages to Starbase. Reality on 2026-11-13 split the two stages: the **Ship was caught at the tower (RTLS)** while the **booster catch was called off and the booster went downrange to a Gulf splashdown**. The operational lesson for the hazard-area watcher: a single flight can simultaneously carry a *launch-site catch corridor* for one stage **and** a *downrange debris footprint* for the other, and either stage's recovery mode can be **waved off in real time** (the booster catch was abandoned in flight, like Flight 14's reversed orbital-abort call). So the AHA NOTAM must hold **both** geometries open through the flight, and the "which corridor was actually used" signal — like the launch-happened signal — resolves only in post-flight telemetry/AST, never from the pre-flight polygon alone (see [[concepts/launch-hazard-area]] §5 for the telemetry-keyed dynamic-shrink argument this strengthens).
- **AHA continuity across the version break.** Flight 12 flew from a new pad under the same § 450.161 hazard-area machinery; the V3 vehicle's larger energy (407 ft, 33 Raptor 3, ~18M lbf) widens the debris footprint, so agents should expect the AHA polygon to *grow* at each vehicle-version step (the IFT-9 Bahamas/Turks-&-Caicos expansion was the first instance of this pattern; see [[sources/notam-starship-ift8-2025]] §6).

## 4. Timeline from L-30 to T-0

| Milestone | Typical calendar | Actor |
|-----------|-----------------|-------|
| L-180 to L-90 | FAA begins Part 450 license review (statutory 180-day clock; average 151 days per FAA 2024 data) | FAA AST |
| L-30 | Operator submits flight safety analysis update; range safety meeting | Operator + range |
| L-7 to L-5 | Environmental assessment / EA FONSI confirmed if needed | FAA AST |
| L-72h | NOTAM filed (latest per 14 CFR 450.161 guidance; in practice 48–72h) | ARTCC + operator |
| L-72h | Coast Guard NOTMAR issued via LOI; maritime hazard areas published | USCG |
| L-24h | Final weather assessment; launch readiness review (LRR) | Range + operator |
| L-2h | Hazard area surveillance begins (sea/air sweep) | Range safety |
| L-45 min | Airspace closure enforcement begins; ATC reroutes traffic | ARTCC |
| T-0 | Launch — or hold/scrub trigger | Operator / range safety |
| T+0 to T+30 min | Hazard area maintained through max debris risk period | Range safety |
| Post-launch | NOTAM cancelled or expires; maritime areas cleared | ARTCC / USCG |

## 5. Slip probability scoring for the mission-desk agent

The mission-desk agent scores slip probability using a weighted signal model:

```
P(slip) = w_reg × P_regulatory + w_wx × P_weather + w_tech × P_technical
         + w_conj × P_conjunction + w_hist × P_historical
```

Signals and data sources:

| Signal | Source | Update cadence |
|--------|--------|---------------|
| FAA license status | FAA AST (`faa.gov/space/stakeholder_engagement`) | Per event |
| Active mishap investigation | FAA press statements | Per event |
| NOTAM filed / not yet filed | NOTAM Search (`notams.aim.faa.gov`) | ~72h pre-launch |
| Marine area NOTMAR issued | USCG NAVCEN (`navcen.uscg.gov`) | ~72h pre-launch |
| Launch-site weather | NOAA/NWS, 45 WS Spaceflight Met | Hourly |
| Historical slip rate by vehicle/operator | Launch manifest history (Space-Track, Spaceflight Now) | Cumulative |
| LCOLA conjunction warning | TraCSS via Space-Track | T-24h to T-0 |

The **NOTAM-filed flag** is the highest-confidence binary signal: if a NOTAM has been published for a specific window the probability of an attempt (not necessarily launch) within that window is ~0.85 (allowing for same-day scrubs). Absence of a NOTAM for a stated NET date is an early slip signal.

## 6. Downstream conjunction pipeline impact

When a launch slips:
1. The ascent trajectory moves to a new epoch — all LCOLA screenings must be rerun against updated TLE catalogue
2. Orbital insertion time changes → initial orbit differs → conjunction data messages (CDMs) for on-orbit assets near the planned orbit become stale
3. The mission-desk agent should flag: "NOTAM replaced/cancelled — rerun TraCSS screening for new T-0"

See [[concepts/pc-probability-of-collision]], [[concepts/tca-time-of-closest-approach]], and [[sources/ccsds-508-cdm-2013]] for CDM format details.

## 6a. Jurisdiction note

The slip/scrub/hold taxonomy and its NOTAM finite-state machine above are **US-airspace-specific** — built on FAA AHA NOTAMs, USCG NOTMAR, and ARTCC coordination. A launch from another jurisdiction generates the equivalent slip signal through its own national clearance chain (UK CAA range licence under the Space Industry Act 2018; Japan MIC + Cabinet Office; etc.). The mission-desk agent must pick the right national signal source per launch site. See [[synthesis/space-regulatory-regimes-six-region]] for the six-region (台美日韓中國歐洲) launch + spectrum regulatory comparison, and [[synthesis/space-launch-airspace-integration-six-region]] for the airspace-deconfliction axis specifically.

**European worked example — Isar Aerospace Spectrum flight 2 (Andøya, Norway).** A ~5-month non-US slip chain driven by a **range/airspace-conflict** cause (§2 category 4) rather than weather or vehicle:

- **2025-03-30** — Spectrum flight 1 ("Going Full Spectrum") launched, lost control ~30 s in (anomaly → investigation).
- **2026-03-25** — flight 2 first attempt reached T-seconds but the **vehicle's own range-safety logic aborted when an unauthorised vessel entered the designated maritime danger zone** (a European Temporary-Danger-Area equivalent of the US AHA-intrusion scrub) — a **wave-off** in §1 terms, not a vehicle fault.
- NET slipped to **2026-08-31**, then attempts from **2026-09-04**.
- **2026-09-05** — launched and **reached orbit** ("Onward and Upward", 5 CubeSats + 1 DLR Microlauncher payload) — the first orbital launch from Western European soil.

The agent lesson: a **danger-zone intrusion abort carries a *lower* residual slip probability than a mishap-triggered scrub** (the vehicle was intact and the fault external), the same distinction drawn for Starship Flight 13's T-0 auto-abort above — but the *signal source* is Norwegian (Avinor/Isavia Temporary Danger Areas pooled in EUROCONTROL EAD), not FAA. See [[synthesis/space-launch-airspace-integration-six-region]].

## 7. Related pages

- [[concepts/notam]] — NOTAM structure, format, and retrieval
- [[synthesis/space-regulatory-regimes-six-region]] — six-region launch + spectrum regulatory map
- [[sources/faa-part-450-2020]] — regulatory basis for hazard area and NOTAM obligations
- [[sources/faa-ast-launch-licensing-2025]] — licensing chain upstream of each launch
- [[sources/notam-starship-ift8-2025]] — IFT-8 scrub/replace concrete example
- [[synthesis/faa-notam-launch-lifecycle]] — end-to-end integration guide
- [[concepts/pc-probability-of-collision]] — conjunction risk concept
- [[concepts/tca-time-of-closest-approach]] — conjunction timing
- [[synthesis/spacesharks-mission-desk-hackathon-plan]] — mission-desk agent that consumes these signals
