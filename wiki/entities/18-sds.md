---
type: entity
tags: [conjunction, cdm, ssa, space-track, space-debris, mission-desk, firefly, us-space-force]
---

# 18th Space Defense Squadron (18 SDS)

The 18th Space Defense Squadron (18 SDS) is the United States Space Force unit responsible for maintaining the public Space Surveillance Catalog, operating the space-track.org data-sharing portal, and generating Conjunction Data Messages (CDMs) for satellite operators worldwide. It is the primary upstream source for public CDMs ingested by the Spacesharks Mission Desk and the Firefly conjunction-risk agent.

## Organization

- **Service branch**: United States Space Force (USSF)
- **Location**: Vandenberg Space Force Base, California (primary); detachment at Peterson SFB
- **Parent command**: Space Operations Command (SpOC) / Space Delta 2
- **Redesignation**: 13 April 2022 — renamed from 18th Space Control Squadron to 18th Space Defense Squadron
- **Combined Space Operations Center (CSpOC)**: 18 SDS participates in the multinational CSpOC at Vandenberg, which coordinates space situational awareness with allied nations

## Mission Areas

1. **Space Surveillance Network (SSN) command and control**: tasks sensors (ground radar, telescope, space-based) against catalog maintenance and special tasking — the space-based tier grew on **2026-08-10** with the **SĀCHI** GEO optical SDA payload (MIT Lincoln Lab) hosted on Japan's **QZS-7** over the Indo-Pacific, and the **ground-radar** tier is gaining the AUKUS **DARC** (Deep Space Advanced Radar Capability; Northrop Grumman) — the first dedicated 24/7 all-weather **GEO** tracking radar, in early operational use since 2025-09 (Site-1 Exmouth WA, run from the 20th Space Surveillance Squadron at Eglin AFB; UK + Texas sites building toward ~2032 full ops) ([[synthesis/space-situational-awareness-six-region]] §1b)
2. **Resident Space Object (RSO) catalog maintenance**: maintains ~27,000+ tracked objects in the public catalog (2024–2026) including active payloads, rocket bodies, and debris ≥ ~10 cm in LEO — against a broader tracked environment of **>43,000 objects >10 cm** and a modeled ~1.2 M in the 1–10 cm "deadly-but-untrackable" band ([[sources/esa-space-environment-report-2026|ESA SER 2026]])
3. **Conjunction Assessment (CA)**: screens all tracked objects against all other tracked objects for predicted close approaches; generates CDMs within the [[concepts/screening-volume|screening volume]] filter
4. **Human Spaceflight Support**: provides conjunction assessment for ISS and crewed vehicles
5. **Reentry / breakup assessment**: predicts reentry windows and on-orbit fragmentation events
6. **SSA data sharing**: manages Space-Track.org, the primary free portal for operators and researchers; distributes CDMs to registered users (operators, governments, academia)

## Data Products

Primary CDM-relevant outputs via space-track.org:

| Product | Class | Controller | Access Level |
|---|---|---|---|
| CDM (operator-specific) | `cdm` | `expandedspacedata` | Operator account (satellite registered with 18 SDS) |
| CDM (public subset) | `cdm_public` | `basicspacedata` | All registered accounts |
| Two-Line Elements (TLEs) | `tle` / `tle_latest` | `basicspacedata` | All registered accounts |
| Special Perturbations (SP) vectors | `sp_data` | `expandedspacedata` | Operator account |

The `cdm_public` class exposes a subset of CDM fields without the sensitive secondary-object operator data. Full CDMs with both object state vectors and covariance go to registered operators of the **primary object** only.

## CDM Generation Process

18 SDS operators propagate catalog TLEs (or SP vectors for registered operators) forward 7 days and apply the [[concepts/screening-volume|standard screening volume]] (2 km R / 25 km IT / 25 km CT for LEO). Every secondary object entering the screening box generates a CDM. Pc is computed using the **Foster/Alfano 2-D method** applied to the combined positional covariance projected onto the encounter plane. CDMs are updated approximately every 8 hours for active events and pushed to Space-Track.org.

## Transition to TraCSS / OASIS

Under Space Policy Directive-3 (2018) and subsequent DoC/DoD agreements, the civil Space Traffic Management role has been transitioning from DoD/18 SDS to the **Office of Space Commerce (OSC)** via [[sources/tracss-oasis-announcement-2024|TraCSS]]:

- September 2024: TraCSS 1.0 initial capabilities fielded; OSC CDMs distributed via Space-Track.org interface
- February 2026: OSC opened TraCSS registration for operators
- March 2026: OSC released the TraCSS **production environment with 17 users**, formally starting the pilot period
- August 2026: expanded beta — **70 pilot users + 10 national-government accounts (Australia, Brazil, Egypt, Finland, Germany, Norway, Republic of Korea, Singapore, Switzerland, United Kingdom), >11,345 satellites** — registering directly via TraCSS.gov, but **still pilot-mode "due to budget uncertainty"**; 18 SDS retains the military space domain awareness (SDA) mission

**But the hand-off is now budget-contested, not a scheduled 2026 completion.** NOAA's FY2026 budget proposal (mid-2025) sought to *terminate* federal TraCSS funding (arguing commercial vendors should absorb it); the Space Force opposed the cut; Congress restored the money at **$52.5M enacted for FY2026** — while the **FY2027 request again seeks ~$11M to OSC (≈80% cut)**, the "fully operational by January 2026" target slipped, a **user-fee** model is under study, and a **2025-08-13 EO** elevated OSC to report directly to the Secretary of Commerce (out from under NOAA; Taylor Jordan named director 2025-12-02). Full fact-check + provider-selection implication: [[concepts/conjunction-screening-providers]] §"The 2025–2026 budget near-death and rescue"; geopolitical framing: [[synthesis/space-situational-awareness-six-region]] §2.

Post-transition (if it completes), 18 SDS continues generating CDMs for military/national-security objects while OSC/TraCSS serves the civil/commercial operator community. Until then, treat **Space-Track (18 SDS) as the durable authoritative baseline**.

## International Context

The Space Surveillance Network is the most capable of six regional SSA systems and the only one whose catalog carries legal authority for collision-avoidance obligations. Its peers — Europe's federated [[synthesis/space-situational-awareness-six-region|EU SST Partnership]] (19 members as of 2026-04-12), China's sovereign CNSA + APSCO/APOSOS network (now adding the commercial space-based [[entities/gande-constellation|Gande Constellation]]), Japan's JAXA + military build-out (host of the US SĀCHI/QZS-7 payload, and now fielding its own first sovereign MoD/SDF SDA satellite — launch firmly dated 2027-02-27, H3 Flight 12), Korea's KASI OWL-Net, and Taiwan's consumer posture — are mapped, with governance models, the 2026 shift of sensors to orbit, and the 100-year Kessler view, in [[synthesis/space-situational-awareness-six-region]].

## See Also

- [[sources/space-track-cdm-api-2023]] — API documentation for accessing 18 SDS CDMs
- [[synthesis/space-situational-awareness-six-region]] — the SSN among the six regional SSA programs
- [[entities/space-track-19sds]] — 18 SDS + 19 SDS combined operational structure
- [[sources/tracss-oasis-announcement-2024]] — DoD→DoC transition details
- [[concepts/conjunction-screening-providers]] — canonical TraCSS budget-contest fact-check + commercial provider comparison
- [[sources/esa-space-environment-report-2026]] — the debris environment the catalog tracks against (SER 2026)
- [[concepts/screening-volume]] — the geometric filter 18 SDS applies to generate CDMs
- [[concepts/pc-probability-of-collision]] — Pc computed by 18 SDS and populated in CDMs
- [[synthesis/cdm-pc-decisioning]] — how Firefly agents consume 18 SDS CDM output
