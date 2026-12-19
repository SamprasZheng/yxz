---
type: entity
tags: [msbai, sda, jepa, marl, defense-ai, orbitguard, sbir, startup, space-domain-awareness]
---

# MSBAI (Microsurgeonbot Inc.)

**Type:** Defense AI startup (small business contractor)
**Founded:** 2017
**Headquarters:** Los Angeles, CA
**CEO/Founder:** Allan Grosvenor
**Accelerator:** Air Force Techstars '20

MSBAI builds the GURU hybrid-intelligence platform for high-stakes engineering and operations in defense and industrial sectors. Its primary SDA product is [[entities/msbai#OrbitGuard|OrbitGuard]].

## OrbitGuard

OrbitGuard is a hybrid-intelligence copilot for space domain awareness that combines three AI paradigms:

1. **Symbolic rules** — deterministic constraint checks for guaranteed precision
2. **JEPA-based world models** — learned predictive models of orbital state evolution using Joint Embedding Predictive Architecture
3. **Multi-Agent Reinforcement Learning (MARL)** — adaptive threat assessment and planning agents

It ingests infrared, CelesTrak, and electro-optical data feeds. Integration with the DoD Unified Data Library (UDL) and compliance with NIST SP 800-53 for ATO support are built into the product roadmap.

Allan Grosvenor, in the September 2025 press release, described OrbitGuard as:

> "Not 'just generative AI.' It's a hybrid-intelligence copilot" combining "symbolic rules for guaranteed precision, JEPA-based world models for predictive understanding, and multi-agent reinforcement learning for adaptive planning."

## DoD contract (2025)

MSBAI received a $1.2 million Direct-to-Phase II SBIR award from the DoD CDAO (competitively selected by the Office of the Secretary of Defense; Air Force Digital Transformation Office executing). The 18-month contract targets scaling OrbitGuard to monitor 20,000+ resident space objects at ≤2-minute latency, against an operational backdrop where **active spacecraft are projected to surpass 17,000 by 2026** (press-kit framing). The planned model upgrades are **Graph-JEPA + Patch Time-Series Transformers** with MARL threat assessment, targeting ≥95% operational accuracy. It builds on a prior Space Force contract (**FA864923P1191**, AFRL/RVSX "DRAGON Army"). See [[sources/msbai-orbitguard-dod-contract-2025]] for full details.

**Status (re-fact-checked 2026-12-19):** still no new publicly-announced award beyond the Sept-2025 $1.2M CDAO Direct-to-Phase-II SBIR; the 18-month period of performance runs into ~Q1-2027. The only indexed public artifacts remain the Sept-2025 award coverage and the [AMOS 2025 poster](https://amostech.com/TechnicalPapers/2025/Poster/Grosvenor.pdf) ("Hierarchical Neuro-Symbolic AI for Autonomous Spacecraft Maneuvering and Anomaly Detection", Grosvenor) — no 2026 award, priced round, or new program surfaced. The most recent public milestone remains the SDA TAP Lab Apollo Demo Day (2025-08-13, below). **Absent from BOTH of the US's 2026 scaled SDA contracts:** (a) the 2026-10-22 USSF **CASR** space-domain-awareness awards — the six Commercial Augmentation Space Reserve providers (now SSC-first-party-confirmed, ≈$1.37M total) are the *scaled* SDA data/sensor vendors ([[entities/anduril|Anduril]] *via its ExoAnalytic acquisition*, InTrack Radar, [[entities/slingshot-aerospace|Slingshot]], [[entities/leolabs|LeoLabs]], EOS Space Systems/AU, NorthStar Earth and Space/CA); and (b) the far larger **14-firm Andromeda IDIQ** (2026-04-07, space-based SDA satellites, first task order RG-XX replacing GSSAP) — whose awardees are the satellite primes (Anduril, Astranis, BAE, General Atomics, Intuitive Machines, L3Harris, [[entities/lockheed-martin-space|Lockheed Martin]], Northrop Grumman, Quantum Space, Millennium/Boeing, Sierra Space). **Andromeda update (re-checked 2026-12-19):** the IDIQ ceiling was raised **+$4.4B, from $1.843B to ≈$6.243B**, on **2026-05-04** (SSC/System Delta 89 sole-source modification, adding **SG-XX** alongside RG-XX with an annual vendor on-ramp); **RG-XX** (GSSAP successor — more maneuverable, in-orbit-refuelable) is now in **source selection** (bids closed ~late-Oct-2026, award expected ~late-2027 per SatNews 2026-10-31). MSBAI remains absent from the enlarged Andromeda pool as from CASR. Being outside *both* confirms MSBAI remains a *small-business live-SDA analytics* specialist rather than a surge-capacity data provider or a sensor-satellite builder. By contrast, the *training/rehearsal* wing of the same US archetype escalated sharply in 2026 — [[entities/slingshot-aerospace|Slingshot]]'s $69.2M USSF OTTI award for the MENTAT/Talos agent (2026-07-15) dwarfs MSBAI's SBIR. See [[synthesis/llm-satellite-operations-six-region]] §2–3.

**Live-demo milestone (verified 2026-07-07):** OrbitGuard demonstrated at the **SDA TAP Lab Apollo Project Demo Day** (Space Systems Command, Colorado Springs, **2025-08-13**), showing autonomous integration with **KeepTrack** for orbital tracking/analysis/visualization — the first public evidence of the JEPA+MARL stack running against a live tasking loop. The SDA TAP Lab pathway ties MSBAI into the government-anchored commercial market mapped in [[synthesis/commercial-space-traffic-management-six-region]].

## Relationship to Lockheed Martin

No public affiliation with Lockheed Martin or other defense primes has been confirmed. MSBAI is an independent small-business contractor. The owner's briefing linking MSBAI and Lockheed Martin as a single "consortium" is ⚠️ **Unconfirmed** — no press release, contract announcement, or trade publication has documented a joint Lockheed-MSBAI program.

## Performance claims

Lab-validated accuracy: 94–98% across ~15,000 on-orbit objects (self-reported, non-peer-reviewed). Training dataset: 800+ real labeled maneuver events from UDL + ~200,000 GMAT-simulated maneuvers. See [[sources/msbai-orbitguard-dod-contract-2025]] for the falsifiability notes on these numbers.

## AMOS 2025

MSBAI presented the poster "Hierarchical Neuro-Symbolic AI for Autonomous Spacecraft Maneuvering and Anomaly Detection" at the 2025 AMOS Technical Conference.

## Related pages

- [[sources/msbai-orbitguard-dod-contract-2025]] — primary source
- [[concepts/jepa-sda-multi-agent-rl]] — technical deep-dive on JEPA + MARL architecture
- [[entities/lockheed-martin-space]] — defense prime context; note: no confirmed partnership with MSBAI
- [[synthesis/techno-industrial-state-defense-tech-six-region]] — MSBAI as the SDA-vertical instance of the US "commercial public-private fusion" defense-tech model; [[entities/palantir]] MSS is the horizontal C2/intel layer above it
