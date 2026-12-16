---
type: entity
tags: [ai, nous-research, open-source-ai, decentralized-ai, hermes]
---

# Nous Research

**Nous Research** is an open-source AI lab founded in **2023**. Known for the Hermes fine-tuned LLM series, the Hermes Agent framework, and the Psyche decentralized training network. Operates with an explicit decentralized / open-weights posture, positioning itself against the closed-frontier-lab default.

**Site:** https://nousresearch.com — **GitHub:** https://github.com/NousResearch — **HuggingFace:** https://huggingface.co/NousResearch — **Portal:** https://portal.nousresearch.com

## Founding team & key people

- **Jeffrey Quesnelle** — CEO, co-founder
- **Karan Malhotra** — Head of Behavior, co-founder (handle: Karan4D)
- **"Teknium"** — Head of Post-Training, co-founder (primary public face of the Hermes models on X/HF)
- **Shivani Mitra** — co-founder
- Earlier Hermes fine-tunes also credit Emozilla, Huemin Art, Redmond AI as collaborators.

## Funding

| Round | Date | Amount | Lead |
|---|---|---|---|
| Seed | January 2024 | $5.2M | Distributed Global, OSS Capital (Balaji Srinivasan participated) |
| Series A | April 2025 announcement | $65M total ($50M Series A + $15M previously-unannounced June 2024 round) | **Paradigm** lead at **$1B valuation** |

Other Series A investors: Vipul Reddy (CEO of Together AI), Distributed Global, North Island Ventures, Delphi Digital, Raj Gokal (Solana co-founder).

The Paradigm lead at a unicorn valuation is notable — Paradigm is primarily a crypto fund, and Nous positions itself as a "decentralized AI lab," reflected in the Psyche distributed training network.

## Product lines

1. **[[entities/hermes-llm-series]]** — open-weight fine-tuned LLM series. Hermes-2 Pro → Hermes-3 → Hermes-4 (70B, 14B, 405B variants on Llama-3.1 and Qwen-3 bases).
2. **[[concepts/hermes-agent-framework]]** — open-source self-improving AI agent (MIT, ~165k stars May 2026). Distinct from the LLM series — it is the runtime/orchestration layer and is model-agnostic.
3. **Nous Portal** — managed inference endpoint at portal.nousresearch.com.
4. **Psyche** — decentralized training network announced around the April 2025 Series A.
5. **Skills Hub** — community skill registry at agentskills.io, open standard for skill portability.

## OSS posture

MIT-licensed core artifacts; weights released openly on Hugging Face; explicit "you can switch providers at any time with no lock-in" framing in the Hermes Agent docs. This stance is load-bearing for their fundraising narrative — investors are betting on decentralized/open AI as a wedge against OpenAI/Anthropic.

## Six-region positioning (台美日韓中國歐洲)

Nous is a **US open-weight lab competing against the open-weight frontier that, by 2026, is China-led** — on AA Intelligence Index **v4.3** (Sept-2026 rebase; not comparable to older v4.1.1 figures) the open leaders are **GLM-5.3 (≈45, open-weight #1, weights shipped 08-28)** and **Kimi K3 (≈44)**, with DeepSeek V4 Pro / Qwen behind (see [[synthesis/open-weight-llm-agent-stack-six-region]]); the best US open-weight, Nemotron 3 Ultra, sits a tier below them, and the closed US frontier — which took a **generational step (Claude Fable 5.1 / GPT-6 Astra = 53, 09-01/09-03)** and then **stepped again (Claude 5.5 generation — Opus 5.5 09-22, Sonnet 5.5 09-28)** — leads the open frontier by **~8 pts and widening** (the ~3-pt near-tie of mid-August reopened, then re-extended as the open side stood still). *(2026-11-02: AA's **v5** rebase (~10-28, majority private datasets) widened that gap to **~12 pts** and Google's **Gemini 4 Carbon** ≈59 took closed #1; the open-weight #1, **Kimi K3.1 Pro** ≈46, reached the frontier only by *withholding its weights* until 11-04 — a gating pattern that sharpens Nous's own "open-by-default, no-lock-in" wedge against the Chinese labs it builds on. **Update 2026-11-24: those weights shipped ~11-04 as scheduled** (so the gating eased to a ~12-day delay, not a retreat to closed), but the AA-predicted 12→3 convergence did not survive the v5 ruler — the open-vs-closed gap **held at ~12 pts** — so Nous's "compete on posture + orchestration, not raw scale" positioning is, if anything, reinforced.)* *(2026-12-16: both sides moved against the open commons — the closed US frontier stepped again (**Claude Fable 5.2 ≈65 v5-max, 11-09**) and the next Chinese open generation shipped its **frontier tier closed** (Alibaba **Qwen4-Max** 2.4 T weights-closed 11-16, reversing Aug's first-ever open Max model; GLM-5.4 weights held for safety). That "frontier going closed/gated" pattern across three Chinese labs is exactly the backdrop against which Nous's **open-by-default, aligned-to-the-user, no-lock-in** wedge sharpens — Hermes stays a model-agnostic layer over a model field where "open at the frontier" is increasingly a per-release choice rather than a given. See [[synthesis/open-weight-llm-agent-stack-six-region]].)* It does not match that capability frontier and does not try to; its wedge is **alignment-to-the-user + a model-agnostic agent layer + decentralized training (Psyche)** — i.e. it competes on *posture and orchestration* rather than raw scale, the lab-scale version of the same "compete on the layer you can move" logic that drives [[concepts/domain-specific-llm-agents|domain-specific agents]] and the state-funded localized models of Korea/Japan/Taiwan. The regions are already entangled in Nous's own stack: **Hermes-4 14B is fine-tuned on Alibaba's Qwen-3 (Chinese) base**, while [[concepts/hermes-agent-framework|Hermes Agent]] is recommended for the **US** NVIDIA hackathon and its investor (Paradigm) is a crypto fund betting on decentralized/open AI as the wedge against closed US frontier labs. A US open-weight lab building on a Chinese open base for a US hackathon is the six-region map in miniature.

## Related

- [[synthesis/open-weight-llm-agent-stack-six-region]] — six-region open-weight foundation-model + agent-stack map
- [[entities/hermes-llm-series]]
- [[concepts/hermes-agent-framework]]
- [[concepts/nemotron]]
- [[concepts/nemoclaw]]
- [[concepts/openclaw]]
- [[sources/nvidia-agent-challenge-2026]]
- [[entities/nvidia]]

## Wiki relevance

[[entities/sampras]] is competing in the NVIDIA Agent Challenge 2026 (see [[sources/nvidia-agent-challenge-2026]]) using Hermes Agent as the recommended framework. <!-- deduped → [[sources/nvidia-agent-challenge-2026]] --> Nous Research is therefore the upstream org for the hackathon's reference stack.
