---
type: concept
tags: [ai-agents, gateway, egress, proxy, agentgateway, aaif, interop, open-standard, mcp, a2a, nemoclaw, solo-io]
---

# agentgateway — The Gateway / Egress-Policy Open Project (Solo.io → AAIF)

**agentgateway** is an open-source, AI-native **gateway control-plane + proxy data-plane** for agent workloads: a single vendor-agnostic point through which an agent's outbound traffic — **[[concepts/mcp-aerospace-applications|MCP]]** tool calls, **A2A** inter-agent messages, LLM-inference requests, and raw HTTP/gRPC — is routed, authenticated, observed, and governed. It is the **gateway / egress sub-layer** of the agent runtime stack mapped in [[synthesis/agent-runtime-orchestration-six-region]] — the function that sits *between* the agent (inside its [[concepts/nemoclaw|sandbox]]) and the outside world, deciding what the agent is allowed to reach and logging what it did.

**Governance & lineage:** created by **Solo.io** (the cloud-native networking vendor behind Gloo/Istio-ecosystem work); first welcomed by the **Linux Foundation in August 2025** as an open, AI-native proxy; then contributed to the **[[concepts/mcp-aerospace-applications|Agentic AI Foundation (AAIF)]]** — becoming (per LF/AAIF announcements) the foundation's **fourth hosted project on 2026-06-04**, under **Apache-2.0**, alongside the three founding projects (MCP, goose, AGENTS.md) and ahead of the 2026-08-17 A2A addition and the 2026-10-22 four-project cohort ([[concepts/agent-skills-standard|Agent Skills]] / Open Responses / OpenEnv / [[concepts/opensandbox|OpenSandbox]]).

> **Provenance note (2026-12-14).** agentgateway surfaced during the 2026-12-14 deepening fact-check as one of two AAIF hosted projects the corpus had never recorded (the other, "Agent Router," is named in a single aaif.io roster-summary enumeration and is *not yet independently corroborated* — see [[synthesis/agent-runtime-orchestration-six-region]]). agentgateway is well-corroborated (LF press + Solo.io + diginomica + agentgateway.dev); direct reads of aaif.io / linuxfoundation.org were egress-blocked this run, so facts here are cross-checked across ≥2 search-index summaries.

## Why it matters to this corpus

The [[synthesis/agent-runtime-orchestration-six-region|runtime-layer synthesis]] tracks a year-long structural move: the neutral-foundation umbrella (AAIF) expanding *outward* from the wire protocols to cover ever more of the runtime stack. agentgateway is the **gateway/egress** notch of that expansion:

| Runtime sub-layer | Neutral-foundation standard/project | Added to AAIF |
|---|---|---|
| Tool invocation | [[concepts/mcp-aerospace-applications|MCP]] | 2025-12-09 (founding) |
| Inter-agent messaging | A2A | 2026-08-17 |
| **Gateway / egress** | **agentgateway** | **2026-06-04** |
| Sandbox / isolation | [[concepts/opensandbox|OpenSandbox]] | 2026-10-22 |
| Skills (reusable capabilities) | [[concepts/agent-skills-standard|Agent Skills]] | 2026-10-22 |
| Per-user memory (cross-session recall) | *none adopted* (W3C CG + IETF PAMSPEC I-D, both nascent) | — |

So as of late 2026 **every runtime sub-layer except per-user memory has a neutral-foundation home** — a materially stronger statement of the synthesis's "the paid/captured layer has shrunk to the memory store alone" reading.

## Relation to NemoClaw / the owner's stack

agentgateway is the **general-purpose, foundation-governed analog of exactly what [[concepts/nemoclaw|NemoClaw]]'s L7 egress proxy does** for the owner's [[sources/nvidia-agent-challenge-2026|NVIDIA Agent Challenge]] stack. NemoClaw/[[concepts/openshell-runtime|OpenShell]] enforce a **deny-default egress policy** ([[concepts/nemoclaw-policy-presets]]) over the agent's outbound MCP/HTTP calls — per-service allowlisting, L7 inspection, audit logging. That is precisely agentgateway's job description (route + authenticate + observe + govern MCP/A2A/LLM/HTTP/gRPC), differing mainly in scope: NemoClaw is a **single-agent in-process cage**, agentgateway a **shared control-plane/proxy** for many agents. The [[synthesis/firefly-nemoclaw-reference-implementation|Firefly reference implementation]] shows the NemoClaw instance concretely (`firefly-sandbox.yaml` `network.default: deny` + 6 `reason:`-annotated hosts); agentgateway is what that same pattern looks like once standardized as neutral infrastructure — reinforcing the "the egress-policy layer, like the sandbox and the skill store, is commoditizing into a swappable neutral backend" trajectory.

## Six-region note

agentgateway is a **US-originated (Solo.io) contribution to the US-anchored AAIF** — consistent with the runtime layer's "US-authored-dominant" posture ([[synthesis/agent-runtime-orchestration-six-region]]). The gateway/egress sub-layer, like tool invocation and skills, is US-set; the one non-US infra contribution in the AAIF cohort remains Alibaba's [[concepts/opensandbox|OpenSandbox]] on the *sandbox* axis.

## See also

- [[synthesis/agent-runtime-orchestration-six-region]] — the runtime-layer map; agentgateway is the gateway/egress-column project
- [[concepts/nemoclaw]] · [[concepts/nemoclaw-policy-presets]] — the owner's single-agent L7-egress cage that agentgateway generalizes as shared neutral infra
- [[concepts/opensandbox]] · [[concepts/agent-skills-standard]] — the sibling AAIF sub-layer standards (sandbox + skill store)
- [[concepts/mcp-aerospace-applications]] — the canonical AAIF-governance page (full project roster + membership)
- [[synthesis/firefly-nemoclaw-reference-implementation]] — the concrete NemoClaw egress-policy instance agentgateway abstracts over
