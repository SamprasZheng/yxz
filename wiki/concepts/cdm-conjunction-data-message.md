---
type: concept
tags: [conjunction, cdm, ssa, ccsds, space-debris, mission-desk, firefly, space-track, tracss]
---

# CDM — Conjunction Data Message

The Conjunction Data Message (CDM) is the standard information-exchange product for a predicted close-approach event between two resident space objects (RSOs). It is the single most operational signal a satellite operator acts on during on-orbit operations. The CDM format is governed by [[sources/ccsds-508-cdm-2013|CCSDS 508.0-B-1]] (June 2013 Blue Book). The authoritative issue remains **B-1 through Technical Corrigendum 2** (Oct 2021); a revision is in the pipeline as **Pink Book 508.0-P-1.1** (draft Recommended Standard released for formal review March 2024) but has **not** yet superseded B-1 (re-verified against the ccsds.org publications listing 2026-12-10 — still B-1/TC-2, no B-2; the draft successor is unchanged in the 508.0-P-1.1 Pink-Book review series). Two independent 向外抓取 anchors confirm the frozen state is stable, not merely un-updated: (1) the **ISO counterpart, [ISO 19389:2014](https://www.iso.org/standard/64784.html)** (the identical CDM text in the ISO catalog), was **last reviewed and *confirmed* in 2026** — i.e. the parallel standards body actively reaffirmed the 2014/B-1-equivalent as current this year rather than letting a revision proceed; and (2) NOAA's operational **TraCSS CDM Specification, [TraCSS-Spec-001 Release 2.1](https://www.space.commerce.gov/wp-content/uploads/2026/01/TraCSS-Spec-001-v2.1_CDM.pdf)** (released 2025-07-08; PDF re-posted Jan 2026), is explicitly **built on CCSDS 508.0-B-1** while stating the format will **move to the P-1.1 version once CCSDS finishes its review**. So the US civil-STM layer runs on *ratified B-1 today* and merely *tracks* the unratified P-1.1 — the soft pressure toward an eventual B-2 is real but has not forced one, and the operational CDM an agent parses in 2026 is still a B-1 message.

This page is the navigation hub for CDM-related wiki coverage. See linked pages for field-level depth, Pc mathematics, and the complete operator workflow.

## What a CDM Contains

A CDM describes a single conjunction event between exactly two objects: OBJECT1 (the primary, typically the operator's satellite) and OBJECT2 (the secondary, any other tracked object). Every CDM is a snapshot computed at a specific `CREATION_DATE`; operators receive a stream of CDMs for the same event as orbital solutions are updated.

### Header Block

| Field | Required | Description |
|---|---|---|
| `CCSDS_CDM_VERS` | Yes | Format version ("1.0") |
| `CREATION_DATE` | Yes | UTC timestamp of message creation |
| `ORIGINATOR` | Yes | Creating agency (e.g., "JSPOC", "TraCSS") |
| `MESSAGE_ID` | Yes | Unique event identifier |
| `MESSAGE_FOR` | No | Target spacecraft name |

### Relative Metadata Block

| Field | Required | Description |
|---|---|---|
| `TCA` | Yes | Time of Closest Approach (UTC, sub-second) — see [[concepts/tca-time-of-closest-approach]] |
| `MISS_DISTANCE` | Yes | Scalar miss distance at TCA (metres) |
| `RELATIVE_SPEED` | No | Relative speed at TCA (m/s); typically 10–15 km/s in LEO |
| `RELATIVE_POSITION_R/T/N` | No | RTN frame components of miss vector |
| `COLLISION_PROBABILITY` | No | Pc value (dimensionless, 0–1) — see [[concepts/pc-probability-of-collision]] |
| `COLLISION_PROBABILITY_METHOD` | No | Algorithm string (e.g., `FOSTER-1992`, `CHAN-1997`, `ALFANO-2005`) |

### Per-Object Blocks (OBJECT1 and OBJECT2)

Each object block contains:

**Mandatory identification:**
- `OBJECT` (OBJECT1 / OBJECT2)
- `OBJECT_DESIGNATOR` (NORAD catalog number)
- `CATALOG_NAME`, `OBJECT_NAME`
- `INTERNATIONAL_DESIGNATOR` (COSPAR ID)
- `EPHEMERIS_NAME`, `COVARIANCE_METHOD`
- `MANEUVERABLE` (YES / NO / N/A)
- `REF_FRAME` (GCRF or ITRF)

**State vector (mandatory, at TCA):**
- Position: X, Y, Z (km)
- Velocity: X_DOT, Y_DOT, Z_DOT (km/s)

**Covariance matrix (required for Pc calculation):**

All 21 elements of the 6×6 lower-triangular [[concepts/covariance-ellipsoid|covariance]] in RTN frame:

```
CR_R
CT_R   CT_T
CN_R   CN_T   CN_N
CRDOT_R  CRDOT_T  CRDOT_N  CRDOT_RDOT
CTDOT_R  CTDOT_T  CTDOT_N  CTDOT_RDOT  CTDOT_TDOT
CNDOT_R  CNDOT_T  CNDOT_N  CNDOT_RDOT  CNDOT_TDOT  CNDOT_NDOT
```

A CDM without covariance for either object cannot support Pc computation — miss distance alone is used for risk assessment in that case.

**Optional physical parameters:** `AREA_PC`, `AREA_DRG`, `MASS`, `HARD_BODY_RADIUS` (km)

**Optional OD quality fields (TraCSS CDM Spec v2.1, July 2025 extension):** `OD_QUALITY` (`GOOD`/`FAIR`/`POOR`/`UNKNOWN`), `TIME_LASTOB_START`, `TIME_LASTOB_END`, `OBS_USED`, `RESIDUALS_ACCEPTED`

## Serialisation Formats

| Format | Source | Notes |
|---|---|---|
| KVN (Keyword = Value Notation) | CCSDS 508.0-B-1 | Human-readable `FIELD = VALUE` per line; default CCSDS text encoding |
| XML | CCSDS 508.0-B-1 | Schema-defined; `<header>`, `<body>`, two `<segment>` blocks |
| JSON (Space-Track) | Space-Track extension | Non-CCSDS extension; field names match KVN keys; most convenient for API consumers |
| CSV | Space-Track extension | Tabular; one row per CDM |
| TraCSS-unique JSON | TraCSS-Spec-001 | Adds `OD_QUALITY`, operator contacts, maneuver-plan fields |

### Minimal KVN fragment

```
CCSDS_CDM_VERS = 1.0
CREATION_DATE = 2010-03-12T22:31:12.000
ORIGINATOR = JSPOC
MESSAGE_ID = 201113719185
TCA = 2010-03-13T22:37:52.618
MISS_DISTANCE = 715
COLLISION_PROBABILITY = 4.835E-05
COLLISION_PROBABILITY_METHOD = FOSTER-1992
```

### Minimal JSON (Space-Track `cdm_public` response)

```json
{
  "CDM_ID": "201113719185",
  "CREATED": "2010-03-12T22:31:12.000",
  "TCA": "2010-03-13T22:37:52.618",
  "MISS_DISTANCE": "715.0",
  "PC": "4.835e-05",
  "SAT_1_ID": "12345",
  "SAT_1_NAME": "SATELLITE-A",
  "SAT_2_ID": "67890",
  "SAT_2_NAME": "DEBRIS-B",
  "RELATIVE_SPEED": "14870.0"
}
```

## CDM Generation Pipeline

CDMs are produced by upstream conjunction screening providers — operators receive them, they do not run screening themselves:

```
Space Surveillance Catalog (TLEs / SP vectors)
  |
  Propagation (7-day look-ahead for 18 SDS)
  |
  Screening Volume filter (2 km R × 25 km IT × 25 km CT, LEO)
  — every secondary entering the box generates a CDM —
  |
  Pc computation (Foster-1992 / Alfano two-dimensional method)
  |
  CDM written (CCSDS 508.0-B-1)
  |
  Distributed to operator (Space-Track.org / TraCSS.gov / commercial API)
```

Update cadence: 18 SDS / Space-Track batch-refreshes CDMs approximately every **8 hours**. Commercial providers (LeoLabs) can deliver updated CDMs within **5 minutes** of new observations.

## Historical Lineage: Why the CDM Exists (拉長時間軸)

The CDM is not a first-principles design — it is the standardised residue of a sequence of debris events that each forced a new layer of the conjunction-assessment apparatus into existence. The format is younger than the problem by three decades.

| Year | Event / milestone | Consequence for the CDM chain |
|---|---|---|
| **1978** | Kessler & Cour-Palais publish the collisional-cascade paper (JGR) | Establishes that LEO debris density is self-sustaining above a threshold — the theoretical reason conjunction screening is permanent, not transitional |
| **1996** | French **Cerise** satellite boom severed by a catalogued Ariane fragment | First confirmed accidental collision between an operational satellite and tracked debris; proves the threat is operational, not hypothetical |
| **2007** | China **Fengyun-1C** ASAT test | +3,000 catalogued fragments (~⅓ of the then-LEO catalog in one event); the single largest debris-generating act to date; forced catalog-scale screening |
| **2009-02-10** | **Iridium-33 × Cosmos-2251** collision, 789 km over Siberia, 11.7 km/s | **The operational turning point.** First hypervelocity collision between two *intact* satellites. Before it, the USG (via what is now [[entities/18-sds]]) released only covariance-free TLEs (see [[concepts/covariance-ellipsoid]]) — the week-before predictions swung from 117 m (Feb 6) to 1.24 km (Feb 7), demonstrably useless for a go/no-go call. Prompted NASA **CARA** collaboration with Iridium and controlled sharing of SP-quality data + covariance via JSpOC/18th (NTRS 20100002023, [Kelso AMOS 2009](https://celestrak.org/publications/AMOS/2009/AMOS-2009.pdf)) |
| **2013-06** | **CCSDS 508.0-B-1** Blue Book published ([[sources/ccsds-508-cdm-2013]]) | The lessons of 2009 crystallised into an international interchange standard — covariance made mandatory-for-Pc, a common field vocabulary across agencies |
| **~2015-2016** | NASA **CARA** formalised at Goddard as a standing service; thresholds documented (NTRS 20190029214) | The Red/Yellow/Green threshold table this page uses is a CARA-architecture artifact, not a physical constant |
| **2020** | **Space Fence** (Kwajalein) operational; catalog radar floor drops toward ~5 cm LEO | More secondaries tracked → more CDMs generated per satellite-year (the same trend the Pc page projects forward) |
| **2021-10** | CCSDS 508.0-B-1 **Technical Corrigendum 2** | Current authoritative issue; **re-verified 2026-12-10** still B-1-through-TC2, *not* B-2 — the draft successor remains in the **508.0-P-1.1 Pink-Book review series** (released for formal review March 2024), not yet elevated to a Blue Book B-2; the ISO counterpart **ISO 19389:2014 was reviewed and *confirmed* in 2026** (parallel reaffirmation, no revision in train) |
| **2024** | **TraCSS** DoD→DoC civil-STM transition begins ([[sources/tracss-oasis-announcement-2024]]); commercial CASS pathfinders let | Conjunction screening starts civilianising — a governance shift, not a format change |
| **2025-2026** | TraCSS **near-termination and Congressional rescue**; **production environment released 2026-03 (17 users) → 70 pilots / 10 national accounts by Aug-2026, still pilot-mode** (see fact-check below) | The civil-STM layer is politically contingent, not guaranteed; a live production *environment* is not the same as authority hand-off; the authoritative CDM source could still revert wholly to the DoD |
| **Forward (labelled projection)** | Machine-to-machine CDM + coordination-message (OCM) exchange; on-board autonomous collision avoidance (Starlink-style, already partial); a possible **user-fee** STM utility model | The human-in-the-loop 8-hour poll of this page becomes an M2M negotiation between constellations; the CDM stops being a report a human reads and becomes a message two autonomy stacks exchange |

**Reading the lineage:** every row is a debris event or a governance decision, never a technology push. The CDM format has been near-frozen since 2013 (only corrigenda + the in-progress 508.0-P1.1 revision) precisely because the *hard* problem was never the message schema — it was catalog authority, covariance realism, and the political question of who pays to run the screening. That last question is now live.

### TraCSS 2026 status — fact-check (accessed 2026-07-11; footprint + production-milestone refresh 2026-09-25)

The prior wiki text across this cluster stated a clean "TraCSS production target 2026." That framing is now stale in an important way: the program nearly did not survive.

- **Near-termination:** NOAA's **FY2026 budget proposal** (released ~June 2025) sought to gut the Office of Space Commerce and **terminate federal funding for TraCSS**, arguing the private sector should absorb the function ([SpaceNews](https://spacenews.com/commerce-department-budget-proposal-would-halt-work-on-tracss/), [Payload](https://payloadspace.com/noaa-proposes-terminating-tracss-program/)).
- **Congressional rescue:** House and Senate appropriators **restored funding**; the final FY2026 bill provided **$52.5M** to OSC, allowing TraCSS work to continue ([Breaking Defense](https://breakingdefense.com/2025/07/appropriators-restore-funding-for-commerces-tracss-spacewatch-effort/), [SpacePolicyOnline](https://spacepolicyonline.com/news/senate-appropriators-retain-funding-for-noaas-tracss-space-traffic-system/)).
- **Schedule slip:** the plan to have the initial system "fully operational by January 2026" slipped; work now proceeds more deliberately, with Commerce exploring a "new operating and financial structure" possibly including **user fees**.
- **Renewed FY2027 cut (added 2026-08-15):** despite a 2025-08-13 EO elevating OSC to report directly to the Secretary of Commerce, the **FY2027 budget request seeks only ~$11M for OSC** — an **≈83% cut from FY2024's $65M** (≈79% below the $52.5M FY2026 enacted level). OSC Director Taylor Jordan says work continues on FY2026 money (onboarding operators, containerizing the code) while the program's long-term funding structure stays unresolved. Canonical treatment + sources: [[concepts/conjunction-screening-providers]] and [[synthesis/commercial-space-traffic-management-six-region]].
- **Production environment ≠ authority (refreshed 2026-09-25):** OSC released the **TraCSS production *environment* in March 2026 with 17 users** (formally starting the pilot period), but the system **remains in pilot mode as of Aug 2026 "due to budget uncertainty"** ([Via Satellite 2026-08-26](https://www.satellitetoday.com/government-military/2026/08/26/tracss-traffic-coordination-system-remains-in-pilot-mode-due-to-budget-uncertainty/)) — the infrastructure milestone is not the legal-authority handoff. The program is now characterised as a **nearly decade-long, ~$200M** effort (SPD-3 2018 → beta late-2024 → prod-env 2026-03 → still pilot).
- **Actual footprint (refreshed to Aug 2026):** TraCSS reports **70 pilot users + 10 National Government Accounts / >11,345 satellites** (up from 52 pilots + 2 NGAs / ~11,125 sats in June) — the 10 NGAs being **Australia, Brazil, Egypt, Finland, Germany, Norway, the Republic of Korea, Singapore, Switzerland, and the United Kingdom** ([OSC "Expanding Space Safety Partnerships"](https://space.commerce.gov/tracss-update-expanding-space-safety-partnerships/), accessed 2026-09-25) — i.e. a fast-internationalising beta (5× NGA growth in ~2 months), *not yet* the finished authoritative replacement for [[entities/space-track-19sds|Space-Track]].

For the Firefly/agent implication: the authoritative CDM endpoint remains **Space-Track (18 SDS)** through at least the near term; do not hard-code a TraCSS.gov cutover date. Full provider-market treatment: [[concepts/conjunction-screening-providers]]; the geopolitics of catalog authority: [[synthesis/space-situational-awareness-six-region]].

## Pc Thresholds and Operator Action

The [[concepts/pc-probability-of-collision|Pc]] field drives the operational response:

| Tier | Pc Range | Required Action |
|---|---|---|
| **Red** | Pc ≥ 1×10⁻⁴ | Mandatory risk mitigation maneuver (NASA NPR 8079.1; ESA HIE threshold) |
| **Yellow** | 7×10⁻⁵ ≤ Pc < 1×10⁻⁴ | Maneuver analysis initiated; enhanced monitoring (NASA CARA default yellow threshold) |
| **Green** | 1×10⁻⁷ ≤ Pc < 1×10⁻⁵ | Monitoring warranted |
| **Noise** | Pc < 1×10⁻⁷ | Generally no action |

JAXA uses 1×10⁻³ as its maneuver threshold (more conservative). SpaceX Starlink uses the Alfano two-dimensional method; its autonomous-maneuver threshold **is** disclosed in SpaceX's semi-annual FCC constellation reports as **Pc > 3×10⁻⁷ (≈ 1-in-3.3-million)** — ~300× more conservative than the 1×10⁻⁴ "red" default ([[sources/spacex-starlink-conjunction-semiannual-2026]], accessed 2026-07-26; prior wiki text "not publicly disclosed" corrected 2026-07-26).

### Operational tempo — the M2M future is already here (fact-check, accessed 2026-07-26)

The "forward projection" row above (M2M CDM exchange, on-board autonomous CAM) is no longer speculative for the largest operator. Per SpaceX's July-2026 semi-annual FCC report ([[sources/spacex-starlink-conjunction-semiannual-2026]]), Starlink executed **207,152 avoidance maneuvers in Dec 2025 – May 2026** (up from **148,696** the prior half-year), a **rolling ≈355,000/yr** — >3× the 2024 figure — at **~40 maneuvers/satellite/yr** across a fleet grown to **>10,000 units** (from ~6,000 in 2024), projected toward **~1M/yr by 2027**. The same filing discloses **260 controlled deorbits** in the period at a **>99% disposal-reliability** rate (most retired units re-entering within ~6 months of command) — the corollary autonomy: a fleet that both dodges and disposes at scale, keeping its own shells clean. Against the **ESA Space Environment Report 2026** (10th ed., 2026-05-01 — [[sources/esa-space-environment-report-2026]]: >43,000 tracked >10 cm, ~1.2M untrackable 1–10 cm, LEO collision risk ≈+20% YoY), the human-polled 8-hour CDM cadence this page documents has already been superseded, at fleet scale, by continuous autonomous triage. The CDM-as-a-report-a-human-reads is becoming the CDM-as-a-message-two-autonomy-stacks-exchange faster than the format itself evolves.

## Manoeuvre Decision Lifecycle

1. **CDM receipt (T-72h to T-7d)**: First CDM for the event arrives; initial Pc assessment; mark for monitoring if Pc ≥ 1×10⁻⁷.
2. **Enhanced monitoring (T-24h to T-72h)**: If Pc is in or approaching Yellow, begin maneuver analysis. Covariance quality checked. Coordinate with secondary operator if possible.
3. **Decision window (T-12h to T-24h)**: Go / no-go maneuver decision required. Final updated CDMs inform the decision.
4. **Emergency window (T < 12h)**: Maneuver execution only if thrusters are available and delta-V budget allows. Optimal maneuver epoch is typically ¼–½ orbit before TCA, not at TCA itself.
5. **Post-conjunction**: Confirm no impact; update orbital state; file CDM outcome for dataset.

The **HIE (High Interest Event)** classification is triggered when Pc meets the agency-specific red threshold — at NASA and ESA, Pc ≥ 1×10⁻⁴.

## Effect of the May 2024 G5 Storm

The May 2024 G5 geomagnetic storm (Kp = 9, strongest since 2003 Halloween storms) highlighted a structural weakness in conjunction assessment pipelines:

- Atmospheric heating caused sudden density increases in the upper thermosphere, accelerating orbital decay across the entire LEO population simultaneously.
- Thousands of satellites executed autonomous orbit-maintenance maneuvers (led by Starlink) within hours of the storm onset.
- The mass maneuvering invalidated most active CDMs — pre-storm conjunction predictions became unreliable because all tracked objects had shifted to new, incompletely observed positions.
- After the storm, the conjunction assessment pipeline had to **restart from new initial states** for all LEO objects before reliable CDMs could be regenerated.
- Sources of CDM unreliability during storm conditions: initial measurement error, space weather index forecasting error, atmospheric density model error (density models may under-predict heating by 2–4× in extreme storm conditions), and satellite ballistic coefficient uncertainty.

This episode is the operational reason why [[concepts/swpc-space-weather-feeds|SWPC space weather feeds]] must be fused with CDM data — an operator receiving a low-Pc CDM during active G4/G5 conditions should treat it as unreliable until the post-storm catalog has restabilised (typically 12–24 hours after storm peak).

## CDM in the Spacesharks / Firefly Context

CDM is Phase 4 (on-orbit ops) of the [[synthesis/spacesharks-mission-desk-hackathon-plan|Spacesharks Mission Desk]] lifecycle. The Firefly conjunction agent:

1. Ingests CDMs via the Space-Track `cdm_public` endpoint (free tier; no secondary covariance)
2. Tiers events by Pc (Red/Yellow/Green) using NASA CARA thresholds
3. Flags covariance quality limitations inherent in `cdm_public`
4. Generates a structured decision record for each high-Pc event
5. Triggers a Nemotron-powered operator brief in the "Brief" verb format

The full implementation recipe is at [[synthesis/cdm-pc-decisioning]].

## See Also

- [[sources/ccsds-508-cdm-2013]] — CDM Blue Book format specification
- [[sources/space-track-cdm-api-2023]] — Space-Track REST API for CDM retrieval
- [[sources/nasa-cara-handbook-2023]] — NASA operational Pc thresholds and procedures
- [[sources/tracss-oasis-announcement-2024]] — TraCSS CDM spec extension and transition timeline
- [[sources/leolabs-conjunction-alerts-2025]] — commercial CDM upgrade path
- [[sources/spacex-starlink-conjunction-semiannual-2026]] — disclosed Starlink Pc>3×10⁻⁷ threshold + 355k/yr maneuver tempo
- [[sources/esa-space-environment-report-2026]] — 2026 catalog-density / untrackable-gap anchor
- [[entities/18-sds]] — primary US government CDM source
- [[entities/space-track-19sds]] — 18 SDS / 19 SDS operational roles
- [[entities/leolabs]] — commercial CDM provider
- [[entities/slingshot-aerospace]] — CDM fleet management platform
- [[concepts/conjunction-screening-providers]] — full comparison table of all providers
- [[concepts/pc-probability-of-collision]] — Pc computation, methods, and thresholds
- [[concepts/tca-time-of-closest-approach]] — TCA and decision urgency
- [[concepts/covariance-ellipsoid]] — covariance structure and realism
- [[concepts/hard-body-radius]] — collision disk in Pc integral
- [[concepts/screening-volume]] — upstream CDM generation filter
- [[concepts/solar-cycle-25-leo-radiation]] — SC25 density context for CDM reliability
- [[concepts/orbital-data-center]] — the orbital assets being protected
- [[concepts/swpc-space-weather-feeds]] — space weather fusion for CDM quality assessment
- [[synthesis/cdm-pc-decisioning]] — end-to-end operator workflow and Python recipe
- [[synthesis/spacesharks-mission-desk-hackathon-plan]] — Phase 4 on-orbit ops context
