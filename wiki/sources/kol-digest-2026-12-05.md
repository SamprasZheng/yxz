---
type: source
title: KOL + keyword digest — 2026-12-05
author: kol-daily-digest (automated)
date: "2026-12-05"
ingested: "2026-12-05"
tags: [digest, kol, daily]
---

## TL;DR

- **Claude Code v2.1.333 shipped Dec 1** with an extended mod API and memory/freeze fixes; breaking change: multi-value `--allowedTools`/`--tools` now hangs at startup (must consolidate into one arg). Anthropic's latest models are Claude Fable 5.2 + Mythos 5.2 (Nov 9) for hardest technical work.
- **OpenAI retired Agent Builder, Evals, and /v1/prompts** as of Nov 30 — users must migrate to the Agents SDK + Promptfoo; signals a consolidation of their agentic surface area.
- **AI agent investment active on Dec 1**: Eon raised $250M at $7B for agent testing tooling; Mint Security raised $35M for agent-security infrastructure.
- **NVIDIA Nemotron 4 possibly incoming**: an unverified Wccftech report indicates Nemotron 4 (Ultra/Super/Decision tiers) and a Nemotron 3.5 Decision 8B routing model mid-December — no NVIDIA primary source confirms this yet.
- **KOL list is currently empty** — no KOL channel sweeps were run. Add KOLs via the `/kol-tracker` skill to populate this section in future digests.

---

## KOL updates

_KOL list is empty — no entries under `kols:` in `.claude/skills/kol-tracker/kol-list.yaml`. Use the `/kol-tracker` skill to add people and channels._

---

## Keyword sweep

### AI agents

- [AI Agents See Major Investment, Evolving Capabilities — Dec 1, 2026](https://aiagentsdirectory.com/news/ai-agents-see-major-investment-evolving-capabilities-and-shifting-landscape) — Eon raised $250M at $7B valuation for AI agent testing; Mint Security $35M for agent-security tooling; OpenAI sunsetted Agent Builder/Evals (Nov 30) → migration to Agents SDK + Promptfoo.
- [AI Update — Nov 6, 2026 (MarketingProfs)](https://www.marketingprofs.com/opinions/2026/56257/ai-update-november-6-2026-ai-news-and-views-from-the-past-week) — OpenAI safety-governance update (Nov 1): direct board route for AI safety concerns; first safety report planned early 2027.
- [AI Update — Oct 2, 2026 (MarketingProfs)](https://www.marketingprofs.com/opinions/2026/56056/ai-update-october-02-2026-ai-news-and-views-from-the-past-week) — Earlier agent landscape roundup; covers agentic adoption patterns in enterprise.
- [AI Agents Arrived in 2025 — Challenges Ahead in 2026](https://ground.news/article/chatbots-are-outdated-a-guide-to-ai-agents-from-the-current) — Retrospective on the 2025 agent wave; identifies trust, autonomy, hallucination, and billing as 2026 hurdles.
- [Persistent + Microsoft Launch Agentic AI Adoption Program](https://aiagentsdirectory.com/news/ai-agents-see-major-investment-evolving-capabilities-and-shifting-landscape) — Enterprise go-to-market partnership for agentic AI roll-out announced Dec 1.

### Claude Code

- [Claude Code v2.1.333 — Dec 1, 2026 (labmemo)](https://labmemo.com/claude-code-updates-2026-12/) — Extended mod API; memory and freeze fixes; ⚠️ breaking: multi-value `--allowedTools`/`--tools` hangs at startup, must be consolidated into a single argument value.
- [Claude Code Auto Mode Becomes Default — Aug 14, 2026](https://tech-insider.org/ie/?p=621) — Auto mode enabled by default for Pro/Max/Team plans; classifier escalates only for irreversible or out-of-scope actions.
- [Mods for Claude Code — Oct 1, 2026 (claudekit)](https://claudekit.io/en/updates/?type=new) — Plugin system for JS/TS event-handler extensions (mods) introduced.
- [Code with Claude: Managed Agents + Proactive Workflows (InfoQ, May 2026)](https://infoq.com/news/2026/05/code-with-claude) — Managed agents and proactive workflows feature addition to Code with Claude platform.
- [Anthropic Claude 2026 Every Launch Guide (Substack)](https://linas.substack.com/p/anthropic-claude-2026-every-launch-guide) — Third-party tracker of all 2026 Claude Code and model releases; useful reference for release history.

### Anthropic

- [Claude Fable 5.2 and Mythos 5.2 (Nov 9, 2026)](https://www.anthropic.com/news) — New models for the hardest technical challenges; Fable 5.2 and Mythos 5.2 introduced.
- [Apps in Claude + Whiteboards/Sheets (Nov 10, 2026)](https://www.anthropic.com/news) — Partner apps now embed directly in Claude; whiteboard, sheet, and data features added.
- [Claude Joins Video Calls + Manufacturing Plugin (Nov 12, 2026)](https://www.anthropic.com/news) — Claude can join live video calls; manufacturing plugin released for the platform.
- [Anthropic Linked Billing (Nov 17, 2026)](https://www.anthropic.com/news) — Linked billing launched for Claude Platform.
- [Claude Opus 4.6 — 1M Token Context + Agent Teams (VentureBeat)](https://venturebeat.com/technology/anthropics-claude-opus-4-6-brings-1m-token-context-and-agent-teams-to-take) — Earlier 2026 recap: Opus 4.6 brought 1M token context window and multi-agent teams capability.

### OpenAI

- [OpenAI Safety Governance Update — Nov 1, 2026](https://ttms.com/my/openai-news-november-2026/) — Direct board route for AI safety concerns added; first safety report to be released early 2027.
- [OpenAI Shuts Down Agent Builder + Evals (Nov 30, 2026)](https://aiagentsdirectory.com/news/ai-agents-see-major-investment-evolving-capabilities-and-shifting-landscape) — Agent Builder, Evals service, and /v1/prompts API retired; Agents SDK + Promptfoo as replacements.
- [GPT-6.2 Astra and GPT-6.2 Sol — Nov 2026 (secondary source, unverified)](https://thevergetoday.pages.dev/openai/archives/5) — Two models reportedly released Nov 2026; source is aggregator, treat as unverified pending official confirmation.
- [OpenAI $40B ARR Milestone — Aug 2026](https://fortune.com/tag/openai/) — $40B annual recurring revenue milestone reported August 2026.
- [OpenAI 2026 Roadmap (eWeek)](https://www.eweek.com/news/openai-laid-out-2026-roadmap-neuron/) — Altman laid out 2026 priorities including agent and reasoning model investments.

### Polkadot

_no new posts_ — No indexed content for December 2026 found. Last confirmed: Polkadot navigating internal challenges while pushing a privacy narrative and technical upgrades (Oct 2026 CoinMarketCap summary); DOT held ~$0.72–0.73 as of Nov 2026 per existing wiki data. Parity's roundup mentioned 500 ms block times as a 2026 target. Check [forum.polkadot.network](https://forum.polkadot.network) or DotLeap newsletter for the latest digest.

### OpenClaw

_no new posts_ — No new indexed content for December 2026. Last confirmed: 384,000+ GitHub stars (July 2026); Steinberger joined [[entities/peter-steinberger|OpenAI]] Feb 2026; OpenClaw transitioned to an independent open-source foundation. CVE-2026-25253 (CVSS 8.8) disclosed Jan 30, 2026. Check [openclaw.ai](https://openclaw.ai) or the GitHub repo for recent releases.

### NemoClaw

- [NVIDIA NemoClaw Product Page](https://www.nvidia.com/en-us/ai/nemoclaw.md) — Open-source reference stack for always-on agents; OpenShell runtime for file/network/credential sandboxing; supports Hermes/LangChain/OpenClaw agents + NVIDIA Endpoints/OpenAI/Anthropic/Gemini/Ollama inference.
- [Possible Nemotron 4 + 3.5 Decision 8B — Dec 2026 (Wccftech — unverified)](https://wccftech.com/nvidia-unveils-nemotron-4-super-open-models-enterprise-robotics-healthcare/) — Report of Nemotron 4 lineup (Ultra/Super tiers) + a Nemotron 3.5 Decision 8B model for routing/classification due mid-December; NVIDIA primary sources do not yet confirm.
- [Nemotron 3.5 Bolt E4B — Oct 23, 2026](https://build.nvidia.com/nvidia/nemotron-3.5-bolt-e4b/modelcard) — Efficiency-focused Nemotron variant for edge and agentic routing workloads.
- [Nemotron 3.5 Super VL 120B-A12B — Oct 15, 2026](https://docs.api.nvidia.com/nim/reference/nvidia-nemotron-3_5-super-vl-120b-a12b) — Vision-language Nemotron model for multimodal agent tasks.
- [Nemotron 3.5 Lightning 30B-A3B — Aug 11, 2026](https://docs.api.nvidia.com/nim/reference/nvidia-nemotron-3-5-lightning-30b-a3b) — Lightweight inference variant; most recent confirmed release on NVIDIA's LLM info page.

### Plurality

_no new posts_ — No new indexed content for December 2026. Last confirmed: Audrey Tang at GovTech4Impact World Congress 2026 (Madrid, May 2026), arguing govtech must anchor in social cohesion and democratic agency. Plurality book and movement background remains unchanged. Check [plurality.net](https://plurality.net) for activity.

### Audrey Tang

_no new posts_ — No new indexed content for December 2026. Last confirmed: Right Livelihood Award ceremony (Stockholm, Dec 2025); GovTech4Impact World Congress 2026 (Madrid, May 2026). Current role: Taiwan Cyber Ambassador at Large (Columbia SIPA profile confirms). Check MODA.gov.tw for press releases.

### NVIDIA Nemotron

- [Possible Nemotron 4 Announcement — Dec 2026 (Wccftech — unverified)](https://wccftech.com/nvidia-unveils-nemotron-4-super-open-models-enterprise-robotics-healthcare/) — Three-size lineup with Ultra/Super tiers for enterprise/robotics/healthcare; Nemotron 3.5 Decision 8B model (routing/classification) due mid-December; NVIDIA primary sources do not yet confirm.
- [NVIDIA LLM Info Page (Nemotron)](https://www.nvidia.com/en-us/ai-data-science/foundation-models/nemotron/llm-info/) — Lists Nemotron 3.5 Lightning 30B-A3B as the latest confirmed model (Aug 11, 2026); no Nemotron 4 listed.
- [Nemotron 3.5 Bolt E4B — Oct 23, 2026](https://build.nvidia.com/nvidia/nemotron-3.5-bolt-e4b/modelcard) — Edge-optimized efficiency model; most recent confirmed Nemotron release.
- [Nemotron 3 Ultra 550B-A55B NIM](https://catalog.ngc.nvidia.com/orgs/nim/nvidia/models/nemotron-3-ultra-550b-a55b/-) — Flagship reasoning model; still the NVIDIA Agent Challenge 2026 required runtime.
- [Nemotron 3 Super 120B-A12B on Azure AI Catalog](https://ai.azure.com/catalog/models/NVIDIA-Nemotron-3-Super-NIM-microservice) — Available as Azure NIM microservice; confirms cloud-distribution breadth of the Nemotron 3 family.

### PolkaSharks

_no new posts_ — No indexed content for December 2026 found. PolkaSharks is a Taiwan-based Polkadot educator community with limited web footprint for recent activity. Check their Vocus.cc salon or social channels directly.

---

## Cross-links

Wiki pages this digest directly touches:

- [[concepts/nemoclaw]]
- [[concepts/nemotron]]
- [[concepts/openclaw]]
- [[concepts/hermes-agent-framework]]
- [[concepts/openshell-runtime]]
- [[entities/nvidia]]
- [[entities/audrey-tang]]
- [[entities/polkasharks]]
- [[entities/peter-steinberger]]
- [[entities/anthropic]]
- [[entities/openai]]
- [[concepts/plurality]]
- [[synthesis/agent-runtime-orchestration-six-region]]
- [[synthesis/open-weight-llm-agent-stack-six-region]]
- [[synthesis/digital-democracy-user-owned-social-six-region]]

**New stubs created this run** (topics with ≥ 3 mentions that lacked a wiki page):
- [[entities/anthropic]] — Anthropic (Claude family, Claude Code, Agent Skills standard, IPO 2026) mentioned across Claude Code, Anthropic, and NemoClaw sections.
- [[entities/openai]] — OpenAI (GPT family, Agents SDK, Agent Builder retirement) mentioned across AI agents, OpenAI, and OpenClaw sections.
