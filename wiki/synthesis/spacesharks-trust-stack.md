---
type: synthesis
tags: [hackathon, nvidia-agent-challenge-2026, sampras, agent, trust, reliability, ensemble, calibration, provenance, satellite-lifecycle, spacesharks]
---

# Spacesharks Trust Stack — Reliability by Design, Not by Model Size

Companion synthesis to [[synthesis/spacesharks-mission-desk-hackathon-plan]]. The Mission Desk plan answers *what the agent does*; this page answers *why the agent's output should be trusted*. The four mechanisms below are designed to interlock — each one weakens by itself, each one becomes the dataset moat when stacked.

## 1. Thesis

The Spacesharks Mission Desk does not win the NVIDIA Agent Challenge 2026 by using the largest available model. It wins by demonstrating that a **disciplined, instrumented, multi-model system** produces more trustworthy operator decisions than any single oversized model — at lower cost, with auditable provenance, and with calibrated honesty about what it does not know.

> **Operator pitch (English, hackathon version).** A low-cost, multi-model satellite ops copilot that uses ensemble reasoning, provenance, and safe execution to produce trustworthy recommendations.

> **Operator pitch (long form, Traditional Chinese version per the owner's briefing).** 我們不是依賴單一昂貴模型，而是用一組輕量模型在受控環境中協作、投票與校準，建立一個低成本、可追溯、可擴展的 satellite ops decision system。

The pivot from "use the largest Nemotron" to "use a calibrated multi-model stack" is intentional. Largest-model claims are commoditised — every hackathon entry can rent a 405B endpoint. **Trust architecture is not commoditised**: it requires schema design, evaluation discipline, and the kind of provenance plumbing that only pays off after weeks of accumulated logs. Spacesharks already has that runway.

## 2. The four-layer trust stack

The owner's briefing identifies four trust layers. Each layer has at least one wiki concept page that operationalises it, and at least one rubric metric that makes it visible on the scoreboard.

| Layer | What it guarantees | Concept page | Scoreboard metric |
|---|---|---|---|
| 1. Data trust | Every input is sourced, timestamped, parser-versioned, evidence-anchored | [[concepts/agentic-provenance]] (Layer 1) | `source_coverage`, `freshness_p50`/`p95`, `audit_completeness` |
| 2. Model trust | Multiple specialised small models cross-check each other; cost-aware escalation when they disagree | [[concepts/small-model-ensemble]] + [[concepts/tiered-inference]] | `calibration_per_tier`, `brier_score`, `escalation_rate_per_tier` |
| 3. Decision trust | Every output is (recommendation, confidence, evidence, disagreement, route); abstain is a first-class output | [[concepts/calibrated-confidence-llm]] | `recommendation_acceptance_rate`, `abstention_rate_by_class` |
| 4. System trust | Sandbox audit log is the single source of truth; out-of-process enforcement; tamper-evident policy hash | [[concepts/nemoclaw]] + [[concepts/nemoclaw-policy-presets]] | `audit_completeness`, `denied_action_count` |

The metrics column intentionally pulls from [[concepts/spacesharks-mission-desk-evaluation-rubric]] — this synthesis adds no new metrics. The trust stack is real only if it shows up on the existing scoreboard.

## 3. How the layers interlock

Each layer's output feeds the next layer's input. The chain is what makes the system defensible; any single layer in isolation is unconvincing.

```
Layer 1 (Data)            Layer 2 (Model)              Layer 3 (Decision)      Layer 4 (System)
─────────────────         ────────────────────         ─────────────────       ──────────────────
source_url                model_A.classify()           recommendation          audit_log_id
source_timestamp    ───▶  model_B.score()        ───▶  confidence       ───▶   policy_preset_hash
parser_version            model_C.recommend()          evidence_pointers       denied_actions[]
evidence_hash             arbiter.integrate()          disagreement_level
                          ensemble_disagreement        decision_route
                          tier_used
```

Key invariants:

- **No output without provenance.** If Layer 1 fields are incomplete, Layer 2 refuses to score. This is enforced by [[concepts/spacesharks-mission-desk-event-schema]].
- **No publish without confidence + agreement.** If Layer 3 confidence is below threshold or ensemble disagreement is above ceiling, the decision route is `monitor-only` or `needs-review`, never `publish`. See [[concepts/calibrated-confidence-llm]] §"Abstention as a first-class output".
- **No action without audit.** If Layer 4 cannot write to the audit log, the agent must abort the action — out-of-process enforcement guarantees the agent cannot suppress its own audit trail. See [[concepts/nemoclaw]] §"Why this earns the bonus".

The chain is **fail-closed**: a missing field in any layer downgrades the output, never upgrades it. This is the operational difference between a copilot judges can trust and a demo that looks impressive but cannot be re-derived.

## 4. The three-specialist arbiter

Inside Layer 2, the [[concepts/small-model-ensemble]] arbiter pattern is the engineered version of the "三個臭皮匠勝過諸葛亮" intuition from the briefing:

- **Model A — classifier** (cheap, e.g., Nemotron Nano 2 9B): event type label + confidence
- **Model B — scorer** (cheap-medium, e.g., Hermes-4 14B): risk tier (red/yellow/green) + numeric Pc estimate when CDM
- **Model C — recommender** (cheap-medium): next-action text + confidence
- **Arbiter** (deterministic rule + threshold): integrates A+B+C into `decision_route ∈ {publish / monitor-only / needs-review}` plus `disagreement_score`

This is **not majority vote** — each model has a different role and a different output space. The arbiter weights by role-confidence, not by count. The [[concepts/small-model-ensemble]] page describes the architecture; the practical recommendation is to draw the three specialists from **different base-model families** (Nemotron, Qwen-3, Mistral derivative) so correlated-error failure modes do not silently dominate.

## 5. Tiered inference is the cost-control spine

The arbiter triggers the [[concepts/tiered-inference]] escalation; together they handle 80% of routine satellite-ops queries on Tier 1 and reserve expensive inference for events that warrant it.

| Tier | Model class | Steady-state load | Trigger to escalate |
|---|---|---|---|
| T1 | Nemotron Nano 2 9B / Hermes-4 14B | ~80% (CDM screen, NOTAM parse, FCC summary) | Low inter-model agreement OR confidence below threshold |
| T2 | Nemotron Super 49B / Hermes-4 70B | ~15% (ambiguous classifications) | Red Pc event OR high-impact asset OR T2 itself returns medium-confidence |
| T3 | Nemotron Ultra 253B / Hermes-4 405B (local or sandboxed cloud egress via [[concepts/openshell-runtime]]) | ~5% (red events, crewed proximity, novel event types) | Manual review only |

The cost evidence (FrugalGPT 98% reduction, **RouteLLM ~85% on MT Bench at 95% GPT-4-Turbo quality, ICLR 2025** — sharper than the ~75% first reported, only 14% of queries routed to the strong model, Together MoA 65.1% AlpacaEval beating GPT-4o with open-source models) is documented in [[concepts/tiered-inference]] §"Published Analogues and Industry Evidence". The Nemotron token-cost reference table there was refreshed to the **Nemotron 3** line (Nano 30B-A3B / Super 120B-A12B / Ultra 550B) in June 2026; the T1/T2/T3 SKUs named in the table below are the earlier generation but the tier *ladder* is unchanged.

**Local-only ceiling.** [[concepts/dgx-spark]] caps local inference at the 128 GB unified-memory footprint; tier-3 models that exceed this egress through the NemoClaw L7 credential proxy and are logged at the network layer — the audit row records both the model identifier and the egress event, satisfying Layer 4 provenance even when the inference itself happens off-box.

## 6. Calibration and abstention are the honesty layer

The trust stack is meaningless if the system claims high confidence on outputs it cannot defend. [[concepts/calibrated-confidence-llm]] specifies the three-class output schema (`answer` / `abstain` / `escalate`) and the calibration techniques (temperature scaling, P(IK), conformal prediction, selective prediction) that make stated confidence empirically meaningful.

The operational test: a 70%-confidence output should be correct ~70% of the time over the live scoreboard window. The `calibration_per_tier` metric in [[concepts/spacesharks-mission-desk-evaluation-rubric]] measures this directly; the `brier_score` metric penalises overconfident wrong answers more than underconfident right answers. Both are computed nightly from event-schema rows — no manual curation.

The owner's invariant from the briefing — "對低一致性的 case 直接 abstain，不要硬答" — is enforced at Layer 3: when the [[concepts/small-model-ensemble]] arbiter's `disagreement_score` exceeds the per-decision-verb-class ceiling, the output is `abstain` with a logged trigger reason, never a published recommendation. Abstention is **auditable evidence that the threshold is real, not decorative**.

## 7. Why this beats "I have the biggest model"

The argument structure for the hackathon submission:

1. **Cost.** Tiered inference + small-model specialists run at a fraction of always-Ultra-253B cost. Energy footprint is materially lower for a 24/7 ops loop on [[concepts/dgx-spark]].
2. **Reliability.** Multiple specialised models cross-check each other; correlated-failure modes are mitigated by drawing from different base-model families. The disagreement signal is a first-order operational input, not a discarded artefact.
3. **Honesty.** Calibrated confidence and explicit abstention make the scoreboard credible — judges and future operators can see what the desk does NOT know, not just what it claims.
4. **Provenance.** Every recommendation is reproducible to a raw byte. The labelled lifecycle-event dataset described in [[synthesis/spacesharks-mission-desk-hackathon-plan]] becomes commercially defensible because each row is independently verifiable, not because it is large.
5. **Containment.** [[concepts/nemoclaw]] enforces the safety boundary out-of-process; the agent cannot suppress its own audit trail. This is the structural property that makes the rest of the stack worth anything — instrumentation an attacker can disable is no instrumentation at all.

**The pitch is not "we used the most powerful model." The pitch is "we built a system that is correct, honest, cheap, and auditable — and the dataset that falls out of it is the moat."**

## 8. Scope reduction — the five words

From the owner's briefing, the scope-discipline distillation:

- `NemoClaw` — sandbox + audit (Layer 4)
- `OpenClaw` — always-on runtime + 24/7 ingest (Layer 1 input loop)
- `small-model ensemble` — multi-model arbiter (Layer 2)
- `provenance` — reproducible evidence chain (Layer 1 + cross-layer)
- `24/7 ops loop` — continuous operation; this is what makes lossy logs catastrophic per [[concepts/agentic-provenance]] §3

If a feature does not directly serve one of these five words, it is out of scope for the hackathon window. See [[synthesis/spacesharks-mission-desk-hackathon-plan]] §8 "Explicit non-goals" for the matching scope-discipline rules at the Mission Desk level.

## 9. Relationship to existing wiki pages

This synthesis intentionally does NOT redefine:

- The lifecycle taxonomy (lives in [[synthesis/spacesharks-mission-desk-hackathon-plan]] §3)
- The row contract (lives in [[concepts/spacesharks-mission-desk-event-schema]])
- The scoreboard metric definitions (live in [[concepts/spacesharks-mission-desk-evaluation-rubric]])
- The publish/review policy (lives in [[concepts/spacesharks-mission-desk-governance]])
- The sandbox runtime mechanics (live in [[concepts/nemoclaw]] and [[concepts/openclaw]])

If anything on this page conflicts with the canonical companion page above, the **companion page wins**.

## 10. Decision provenance

This synthesis was filed on 2026-05-24 after the owner's third refinement of the Mission Desk thesis. The first refinement (earlier same day) pivoted from "port Jamia/Spacesharks GPTs onto Nemotron" to "satellite-lifecycle decision co-pilot." The second refinement de-emphasised the investment-prediction angle in favour of operator decisions and the labelled-lifecycle dataset moat. **This third refinement formalises the reliability stack itself** — small-model ensemble + tiered inference + calibrated confidence + agentic provenance — as the defensibility argument, on the grounds that "we have the biggest model" is not a defensible hackathon claim, but "we have a system that is correct, honest, cheap, and auditable" is.

## 11. 2026 mid-year deepening note (2026-07-08)

A fact-check + dimension pass on the four Layer-2/3/4 concept pages surfaced two cross-cutting reads that sharpen the trust-stack thesis:

1. **Provenance regulation inverts the model-capability six-region pattern.** On model *capability* the US leads and Asia chases ([[synthesis/open-weight-llm-agent-stack-six-region]]); on AI-content-*provenance* law the flip is stark — **China legislated mandatory labelling first** (GB 45438-2025, effective 2025-09-01, explicit + implicit watermark/metadata, extraterritorial), **Korea** followed (AI Basic Act, enforced 2026-01), the **EU** applies Article 50(2) machine-readable marking **2026-08-02**, while the **US** stays voluntary/state-patchwork (NIST AI 600-1 + California SB 942). The design consequence: an agent built provenance-complete from day one (evidence/model/prompt/policy hashes) is over-compliant in *every* market by construction — the durable reason to bake Layer 1 + Layer 4 into the schema, not bolt them on per-jurisdiction. Full map on [[concepts/agentic-provenance]] §2.5. **C2PA v2.3 (Dec 2025) now covers text/LLM outputs**, so the reference marking format finally matches the artefact class an agent emits.

2. **Multipolar open-weight supply is a *precondition* for Layer-2 decorrelation.** The arbiter's correlated-error mitigation (§4) depends on drawing the three specialists from disjoint base-model families — which is only achievable because the open-weight frontier is now genuinely multipolar (US Nemotron/Llama, China Qwen/DeepSeek, Europe Mistral). A monoculture supply would silently defeat the guarantee. Geopolitical model-diversity is therefore an engineering asset here, not merely a sovereignty concern.

Also refreshed: RouteLLM figure (75%→85%, ICLR 2025), Nemotron 3 pricing line, the 2025 conformal-prediction wave for LLMs (ACM SIGKDD 2025 survey + ConU/TECP), and the LLM-router benchmark lineage (ROUTERBENCH → LLMRouterBench 2026 / RouterArena) with routing now a *default product feature* (GPT-5 built-in router, OpenRouter Auto Router). The 05-24 flag on [[concepts/calibrated-confidence-llm]]'s Guo/Kadavath citations was cleared by live web-verification. No layer's *architecture* changed — the stack thesis holds; the evidence under it is now current and dated.

## 12. 2026-Q3 fact-check note (2026-09-20)

A 向外抓取 / 數據查核比對 pass on the four Layer-1/2/3 concept pages (first content refresh since 2026-07-08) re-verified the load-bearing 2026 claims against primary/authoritative sources now that several anticipated dates have *passed*:

1. **The provenance layer became live law on time; the calibration layer got a reprieve — the two AI-trust layers now diverge in Europe.** The July-2026 **Digital Omnibus** (Reg. (EU) 2026/1744, in force ~27 July 2026) *postponed the high-risk regime* (Annex III → 2 Dec 2027, Annex I → 2 Aug 2028) but deliberately **left EU AI Act Article 50 untouched** — so transparency/provenance marking **applied on schedule 2 Aug 2026** (Article 50(2) watermarking grace to 2 Dec 2026), while the accuracy/robustness conformity gate that makes *calibration* a market-access requirement slipped ~16 months. Net for the trust stack: **Layer 1/4 provenance is now enforceable EU law today; Layer 3 calibration-as-assurance is mandated-but-deferred.** The design invariant is unchanged (build both in from day one → over-compliant everywhere), but the *clocks* on the two layers have split. Full detail on [[concepts/agentic-provenance]] §2 + §2.5 and [[concepts/calibrated-confidence-llm]] §"six-region".

2. **The reference marking format advanced: C2PA v2.4 (2026-04-21)** supersedes v2.3, broadening unstructured-text/LLM-output manifests (plus live-video-streaming and OGG Vorbis); >6,000 members as of Jan 2026 — the Layer-1 `evidence_hash` / Layer-4 `policy_preset_hash` still map cleanly onto the C2PA content-hash / software-assertion roles.

3. **The tier ladder's ceiling is rising, not flattening.** NVIDIA's Nemotron 3 line is fully shipped (Ultra 550B, 2026-06-04) and a **Nemotron 4** family (largest ≥1T params, ~2× Ultra) is in training (announced ~2026-08-12) — which *steepens* the tier-1↔tier-3 cost gradient the [[concepts/tiered-inference]] cascade exploits, reinforcing (not eroding) the cost-spine argument. See [[concepts/tiered-inference]] §"Line-refresh (2026-09)".

No layer's *architecture* changed — the four-layer stack thesis holds; the evidence under it is re-dated to 2026-Q3. The one page left unedited this pass, [[concepts/small-model-ensemble]], has no time-sensitive regulatory/pricing hook that moved (its Petri/MoA/PoLL evidence remains current); its decorrelation-needs-multipolar-supply argument is tracked on [[synthesis/open-weight-llm-agent-stack-six-region]].

## 13. 2026-Q4 fact-check note (2026-10-11)

A 向外抓取 / 數據查核比對 pass re-verifying the cluster's fastest-moving dated claims against primary/authoritative sources, and deepening the one page the 09-20 pass left untouched ([[concepts/small-model-ensemble]]):

1. **The EU provenance gate is now *enforceable*, not merely applied — and a hard deadline is imminent.** EU AI Act Article 50 transparency obligations became enforceable by national market-surveillance authorities on 2026-08-02 (final Commission Guidelines adopted 2026-07-20), with penalties up to **€15M or 3% of worldwide turnover**. **Time-sensitive:** the Article 50(2) machine-readable-marking grace for systems already on the market before 2026-08-02 **expires 2026-12-02** — after which an agent emitting unmarked machine-generated recommendations is out of compliance anywhere in the EU. This sharpens §11/§12's "provenance ahead of calibration" read into a dated cliff: Layer-1/4 provenance is a hard market-access gate from December; Layer-3 calibration-as-assurance still sits at 2027-12/2028-08. Detail on [[concepts/agentic-provenance]] §2 + §2.5 and [[concepts/calibrated-confidence-llm]] §"six-region".
2. **Nemotron 4 (the rising tier-3 ceiling) is still unreleased.** Re-checked 2026-10-11: the ≥1T-parameter figure is an unconfirmed report (The Information, ~2026-08-11), NVIDIA has set no release date, final training is incomplete, earliest "late fall 2026". The "ceiling rising" argument in §5 holds as a *trajectory*, but the live tier-3 ceiling remains **Ultra 550B** — the cascade's cost-spine math is unchanged. See [[concepts/tiered-inference]] §"Nemotron 4 status re-check".
3. **C2PA v2.4 (2026-04-21) re-confirmed as the latest** reference marking format — no v2.5; the Layer-1 `evidence_hash` / Layer-4 `policy_preset_hash` mapping onto C2PA content-hash / software-assertion is unchanged.
4. **Layer-2 deepening — the jury is not a universal debias.** [[concepts/small-model-ensemble]] gained a 2024→2026 fact-check: the *A Survey on LLM-as-a-Judge* consolidation (arXiv 2411.15594) + a named single-judge bias taxonomy (self-preference / verbosity / position / stylistic) that a **disjoint-family** panel dilutes only for the *lineage-correlated* subset; task-agnostic and demographic biases are not auto-cancelled. This tightens §4's decorrelation claim: the different-base-family prescription buys down correlated-error risk but does **not** calibrate the arbiter — the arbiter's thresholds still need the independent test harness §4 names as the "new failure mode".

No layer's *architecture* changed; the four-layer stack thesis holds and its evidence is re-dated to 2026-Q4.

## 14. 2026-11-14 re-check (向外抓取 / 數據查核比對)

A focused re-verification of §13's three fastest-moving dated claims, now that the Article 50 marking cliff is imminent:

1. **The EU Article 50(2) marking cliff is confirmed and now ~18 days out (2026-12-02) — and its scope is narrower than the usual reading.** The Digital Omnibus grace covers *only* the machine-readable-marking obligation for generative-AI systems placed on the market **before 2026-08-02**; it does **not** cover systems placed on/after that date (no grace at all), the Article 50(1) chatbot/AI-interaction-disclosure duty, or the Article 50(4) deepfake-labelling duty — all live since 2026-08-02. Cross-verified against the Commission's own transparency fact sheet + post-Omnibus deadline breakdowns. For a Mission Desk agent this is clean: build provenance-complete (Layer-1 `evidence_hash` + Layer-4 `policy_preset_hash`) and the machine-readable marking is satisfied on every track from day one — the imminent cliff only bites retrofit deployers. Detail on [[concepts/agentic-provenance]] §2 + §2.5.
2. **Nemotron 4 still has no confirmed release (re-checked 2026-11-14)** — no reporting newer than mid-August 2026, no model card / weights / date / size confirmation, and the "late fall 2026" window is now largely elapsed. The §5 "ceiling rising" read is downgraded from imminent to *projected*; the live tier-3 ceiling stays **Ultra 550B** and the cost-spine math is unchanged. See [[concepts/tiered-inference]] §"Nemotron 4 status re-check (2026-11-14)".
3. **C2PA v2.4 (2026-04-21) re-confirmed as the latest** — no v2.5; the C2PA Content Credentials Deployment Guidance (2026-07) still describes the standard as on v2.4. The Layer-1 `evidence_hash` / Layer-4 `policy_preset_hash` → C2PA content-hash / software-assertion mapping is unchanged.

No layer's *architecture* changed; the four-layer thesis holds and its evidence is re-dated to 2026-11.

## 15. 2026-12-07 re-check (向外抓取 / 數據查核比對) — all three §14 open items resolved

A focused re-verification closing the three open re-check items the 11-14 pass left, now that their dated windows have arrived:

1. **The EU Article 50(2) marking cliff passed 2026-12-02 on schedule — no further amendment.** Cross-verified across ≥4 independent surfaces (CSA research note, Usercentrics, Technology.org post-Omnibus breakdown, cobalt.legal) that the machine-readable-marking grace for pre-2026-08-02 GenAI systems — delivered through the **new Article 111(4)** four-month transitional provision the Digital Omnibus inserted — ran to **2 December 2026 and then closed**, with no reported postponement. As of today (2026-12-07, 5 days past) there is **no marking grace anywhere in the EU market**: Layer-1/Layer-4 provenance is now a hard, *live* market-access gate, while the Layer-3 calibration-as-assurance gate still sits at 2027-12 (Annex III) / 2028-08 (Annex I) — the two AI-trust clocks are now maximally split. For a Mission Desk agent this remains clean: build provenance-complete from day one and the marking obligation is satisfied on every Article 50 track by construction; the now-closed cliff only bit retrofit deployers. Detail on [[concepts/agentic-provenance]] §2 + §2.5 + §2.6 and [[concepts/calibrated-confidence-llm]] §"six-region".
2. **C2PA v2.5 shipped 2026-10-09 (the open "any v2.5" item, now resolved).** Confirmed via the published spec listing + Content-Authenticity reporting: v2.5 supersedes v2.4 (Apr 2026) and adds **post-quantum signatures (ML-DSA)**, live-media delivery, trust-list-snapshot identifiers, and new `c2pa.modified`/`rendered`/`reviewed` actions. The Layer-1 `evidence_hash` / Layer-4 `policy_preset_hash` → C2PA content-hash / software-assertion mapping is unchanged, but the post-quantum move is a *long-horizon* hardening — it is the §2.6 "signed provenance becomes a default transport property by ~2035" trajectory taking a concrete step against the harvest-now-decrypt-later risk a multi-decade archival-trust horizon implies. See [[concepts/agentic-provenance]] §2.
3. **Nemotron 4 still unreleased (re-checked 2026-12-07) — Super now slated "early 2027".** Four months past the mid-Aug-2026 reporting wave, NVIDIA has published no model card/weights/date/size; the "late fall 2026" window elapsed in full. The live tier-3 ceiling stays **Nemotron 3 Ultra 550B** (AA Intelligence Index ~48, below DeepSeek V4 Pro and the new GLM-5.2) — so the "ceiling rising" read stays **projected, not imminent**, and the cost-spine math is unchanged. See [[concepts/tiered-inference]] §"Nemotron 4 status re-check (2026-12-07)".

No layer's *architecture* changed; the four-layer thesis holds and its evidence is re-dated to 2026-12. The three §14 open items are now all **resolved** (two passed-on-schedule, one shipped); the next-pass watch items are whether any national EU enforcement action lands on an unmarked-GenAI deployer post-cliff, and Nemotron 4's actual ship/size.

## See also

- [[synthesis/spacesharks-mission-desk-hackathon-plan]] — canonical Mission Desk plan; this synthesis is the trust-architecture companion
- [[concepts/small-model-ensemble]] — three-specialist arbiter pattern (Layer 2)
- [[concepts/tiered-inference]] — cost-aware model cascade (Layer 2 cost spine)
- [[concepts/calibrated-confidence-llm]] — answer/abstain/escalate three-class output (Layer 3)
- [[concepts/agentic-provenance]] — four-trust-layer model + W3C PROV / C2PA / NIST AI RMF analogues (cross-layer)
- [[concepts/nemoclaw]] / [[concepts/nemoclaw-policy-presets]] — sandbox audit and policy presets (Layer 4)
- [[concepts/openclaw]] — always-on agent profile; 24/7 ops loop
- [[concepts/hermes-agent-framework]] — agent loop driving the multi-model orchestration
- [[concepts/nemotron]] — NVIDIA model family providing the three local inference tiers
- [[concepts/dgx-spark]] — local-only inference ceiling; tier-3 egress trigger
- [[concepts/openshell-runtime]] — sandbox egress path for tier-3 cloud models
- [[concepts/spacesharks-mission-desk-event-schema]] — row contract that operationalises Layer 1 + Layer 3
- [[concepts/spacesharks-mission-desk-evaluation-rubric]] — scoreboard metrics that measure each layer's quality
- [[concepts/spacesharks-mission-desk-governance]] — publish/review policy reading from Layer 3 + Layer 4 outputs
- [[entities/sampras]] — entrant
- [[entities/spacesharks-gpt]] — operator/engineering persona; eventual dataset consumer
- [[entities/jamia-gpt]] — commercial/policy persona; debate-verb counterpart
- [[entities/nvidia]] — model vendor and hackathon host
- [[entities/nous-research]] — Hermes LLM provider for the tier stack
- [[sources/nvidia-agent-challenge-2026]] — event source of truth (deadline, prize, stack)
