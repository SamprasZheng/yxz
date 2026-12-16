---
type: entity
tags: [ai, llm, hermes, nous-research, open-weights, fine-tuning]
---

# Hermes LLM Series

The **Hermes LLM series** is the open-weight fine-tuned model lineage from [[entities/nous-research]]. This is distinct from the [[concepts/hermes-agent-framework]] — same org, same brand name, different artifact. The agent framework can drive Hermes LLMs *or* any other provider's models.

**HuggingFace org:** https://huggingface.co/NousResearch

## Lineage

| Generation | Notable variants | Base model | Notes |
|---|---|---|---|
| Nous-Hermes (Llama-1 / Llama-2) | Nous-Hermes-Llama-2-7B, Nous-Hermes-Llama2-13B | Llama-2 | Early instruction-tuned releases |
| Hermes-2 Pro | 7B, Mixtral variants | Llama-2 / Mistral | Function-calling focused |
| Hermes-3 | 8B / 70B / 405B | Llama-3.1 | Generalist tool-use + reasoning |
| **Hermes-4** | **70B**, **14B**, **405B** | Llama-3.1 (70B, 405B) and Qwen-3 (14B) | "Frontier hybrid-mode reasoning"; aligned to the user rather than vendor-RLHF defaults |

Hermes-4 is described on HuggingFace as a "frontier, hybrid-mode reasoning model." The 14B variant uses Qwen-3-14B as base, breaking the Llama-only convention of earlier generations.

**Six-region note:** that base-model switch is geopolitically loaded. A **US** open-weight lab fine-tuning on Alibaba's **Chinese** Qwen-3 base reflects the central finding of [[synthesis/open-weight-llm-agent-stack-six-region]] — by 2026 the strongest open-weight *bases* increasingly come from China (Qwen, DeepSeek V4 Pro, and the AA-Intelligence-Index open-weight leaders — Z.AI's **GLM-5.3** (open-weight #1, ≈45 on Index v4.3, weights shipped 2026-08-28) narrowly ahead of Moonshot's **Kimi K3** (≈44; the largest open-weight model ever at 2.8T params)), so even US labs build on them. *(Both sit ~8 pts under the closed US frontier — Claude Fable 5.1 / GPT-6 Astra = 53 on v4.3 — after a Sept-2026 closed-frontier generation reopened the gap, which the **Claude 5.5 generation** (Opus 5.5 09-22, Sonnet 5.5 09-28) then re-extended while the open frontier stood still. By the 2026-11-02 AA **v5** rebase (~10-28, majority private datasets) the gap had widened to ~12 pts — Google **Gemini 4 Carbon** ≈59 the new closed #1 — and the open-weight #1 turned over to Moonshot's **Kimi K3.1 Pro** (≈46), whose weights were withheld to 2026-11-04 — then **shipped on schedule ~2026-11-04** (custom Kimi K3.1 Pro License), making it the best *released* open-weight base, though the predicted gap convergence did not follow (held at ~12 pts on v5); see [[synthesis/open-weight-llm-agent-stack-six-region]].)* *(2026-12-16: the Qwen base lineage Hermes builds on illustrates the latest twist — Alibaba's **Qwen4-Max (2.4 T, 11-16) frontier shipped CLOSED**, reversing August's first-ever open Qwen3.8-Max, with only the small **Qwen4-35B-A3B** (Apache-2.0, 12-04) open; the base-model field a US alignment-layer can still freely build on is increasingly the *sub-frontier* open tier, not the frontier. Closed US #1 is now **Claude Fable 5.2 ≈65 v5-max** (11-09).)* The Hermes lineage is thus a **US-alignment-layer on a Chinese-and-American base mix**, distributed for a US (NVIDIA) hackathon — the open-weight commons in one artifact.

## Positioning

- **Open weights, permissive licenses** — downloadable from HuggingFace, runnable locally with vLLM/Ollama/SGLang
- **Alignment philosophy:** aligned to the end user, not the model vendor — explicit counter-positioning vs. RLHF-heavy frontier labs
- **Function calling / tool use:** Hermes-2 Pro onward emphasizes structured tool calling, which is what makes them well-suited as the underlying brain for [[concepts/hermes-agent-framework]]

## Credits

The model fine-tuning and datasets across the series are credited to **Teknium, Karan4D, Emozilla, Huemin Art and Redmond AI**.

## Related

- [[synthesis/open-weight-llm-agent-stack-six-region]] — six-region open-weight base-model map (why a US lab builds on a Chinese base)
- [[entities/nous-research]]
- [[concepts/hermes-agent-framework]]
- [[concepts/nemotron]]
- [[concepts/nemoclaw]]
- [[sources/nvidia-agent-challenge-2026]]
- [[concepts/domain-specific-llm-agents]]

## Wiki relevance

Disambiguation page — exists primarily to keep [[concepts/hermes-agent-framework]] clean. If a source mentions "Hermes 70B" or "Hermes-4," it almost certainly refers to a model on this page; if it says "Hermes agent," "Hermes framework," or "skills/learning loop," it refers to the framework.
