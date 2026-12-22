---
type: source
title: KOL + keyword digest — 2026-12-04
author: kol-daily-digest (automated)
date: "2026-12-04"
ingested: "2026-12-04"
tags: [digest, kol, daily]
---

# KOL + Keyword Digest — 2026-12-04

## TL;DR

- **Anthropic paused frontier pretraining** by ≥6 weeks (November→January target) and introduced a 14-day post-training waiting period — the first explicit alignment-first freeze announced by a major lab; simultaneously, **Claude Managed Agents** launched in beta on Amazon Bedrock and Claude Mythos landed in AWS GovCloud.
- **NVIDIA announced the Nemotron 4 family** (Dec 1, GTC Washington D.C.): Nemotron 3.5 Decision (8B routing/classification) due mid-December; Nemotron 4 Super (claimed 5× throughput vs Nemotron 3 Ultra) targeting early 2027; Nous Research is a named coalition partner.
- **OpenAI** deepened its AWS partnership at re:Invent (Dec 1), rolled out the **Dots agentic task agent** to ChatGPT Plus subscribers (Dec 2, now 1.2B weekly active users), and began a global rollout of **GPT-6.2**; API deprecations for GPT-5/GPT-5 Mini begin mid-December.
- **Polkadot runtime v2.7.0** proposed with expected on-chain activation ~Dec 8 (targets ETH compatibility + expired deposit cleanup); DOT trading $0.64–$0.66, below all three major MAs; Builder Party Hackathon winner reveal livestream Dec 10.
- **AI agent infrastructure** accelerated across all three major clouds: Salesforce launched **Agent Identity + Agent Memory** for scoped access and shared business context; AWS introduced agent-scoped IAM plus **Greenlight** policy engine; Akamai released Agent Security for inventory control; Salesforce Benioff confirmed per-action pricing at **$0.01/standard action**.

---

## KOL Updates

_KOL list is currently empty. The seed list in `.claude/skills/kol-tracker/kol-list.yaml` has no entries under `kols:`. Add entries via the `kol-tracker` skill to enable this section. Keyword sweep ran normally below._

---

## Keyword Sweep

### AI agents

- [Salesforce Releases New AI Agent Infrastructure Capabilities](https://www.cio.com/article/4256107/salesforce-releases-new-ai-agent-infrastructure-capabilities.html) — Salesforce launched **Agent Identity** (scoped access per agent) and **Agent Memory** (shared business context), giving enterprise agents persistent context and least-privilege access.
- [AI Firms Push Agents But Banks, Companies Warn of Risks — Bloomberg](https://www.bloomberg.com/news/newsletters/2026-12-03/ai-firms-push-agents-but-banks-companies-warn-of-risks) — Bloomberg Dec 3: AI vendors racing to ship autonomous agents while liability for harm remains unresolved; insurers bracing for multimillion-dollar claims from rogue agents.
- [OpenAI Rolls Out Dots Agent to ChatGPT Plus](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus) — Dots (own virtual computer, persistent task monitoring, stop controls) now available to $20/mo Plus subscribers; OpenAI discloses 1.2B weekly active users + 100M paying subscribers.
- [Salesforce Benioff: AI Agents Priced By Action, Not By Seat](https://benzinga.com/markets/earnings/26/12/63819722/salesforce-benioff-ai-agents-pay-for-work-headless-pricing-seats) — Standard actions priced at $0.01 each; Benioff signals "headless" per-work billing replaces seat licensing as the dominant enterprise AI pricing model.
- [Kernel Raises $60M for Browser Infrastructure Built for Agents](https://aiagentsdirectory.com/news/ai-agents-news-brief-december-3-2026) — Kernel raised $60M to build browser infrastructure optimized for AI agents; Akamai launched Agent Security to inventory and monitor internal and third-party agents.

### Claude Code

- [Anthropic's Claude Code Finds 0-Day Logic Bugs in macOS and Caliptra](https://mlq.ai/news/anthropics-claude-code-finds-0-day-logic-bugs-in-macos-and-caliptra/) — Anthropic Frontier Red Team ran Claude Code as an agentic code-review harness; re-discovered 11 of 21 historical logic bugs across open-source codebases without hints — first public red-team benchmark for LLM-driven security review.
- [Anthropic: Claude Writes and Reviews 90% of Its Team's Code](https://thenewstack.io/anthropic-claude-code-verification/) — Anthropic discloses that Claude Code authors and reviews roughly 90% of its own codebase; merged PRs more than doubled June–September 2026 while reverts fell >40%.
- [Anthropic Upgrades Claude Code Projects to Run Parallel AI Workers Hands-Free](https://alphasignal.ai/news/anthropic-upgrades-claude-code-projects-to-run-parallel-ai-workers-hands-free) — Claude Code Projects gained proactive coordinator messages, read-only thread sharing, reminders, branching commands, and improved artifact navigation; 200 new threads/day cap per account.
- [Anthropic Debuts "Code Mode" in Claude Code](https://finance.biggo.com/news/6efa4746-51a2-4806-b2cd-1049feb0153f) — Code Mode (experimental, opt-in) added in v2.1.323 (Nov 12 2026); lets Claude chain tool calls in JavaScript for bulk task automation.
- [AWS and Anthropic Release Claude Apps Gateway](https://alphasignal.ai/news/anthropic-upgrades-claude-code-projects-to-run-parallel-ai-workers-hands-free) — Self-hosted control plane that centralizes identity, policy, telemetry, routing, and spend caps for Claude Code and Claude Desktop across enterprise deployments.

### Anthropic

- [Anthropic's Halt, Claude's Crack, and Tailwind's Fall — December 1 2026](https://aipractitioner.substack.com/p/anthropics-halt-claudes-crack-and) — Dario Amodei confirmed a ≥6-week pretraining delay (November→January) to harden weight-protection and strengthen alignment work before next frontier model.
- [Anthropic Introduces 14-Day Waiting Period After Frontier Training](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-1-2026-anthropic-hits-the-brakes-openai-proposes-a-superintelligence-3oj4) — New policy: 14 days of safety evaluation before any frontier-advance model is used to train subsequent models; Amodei also calling on Congress for laws to slow frontier AI development.
- [Claude Managed Agents Launch in Beta on Amazon Bedrock](https://releasebot.io/updates/anthropic) — Claude Developer Platform launched Claude Managed Agents (serverless agentic runtime) in beta on Amazon Bedrock on December 2, 2026.
- [Claude Mythos Available in AWS GovCloud](https://releasebot.io/updates/anthropic) — Anthropic's cybersecurity-focused Claude Mythos model is now available in AWS GovCloud (US) for classified and sensitive government workloads.
- [Anthropic: Quantum Algorithm Lowers Confidence in Structured Lattices](https://dev.to/_bd591a1907f9af94491a9/december-2026s-alignment-reckoning-anthropic-delays-deepseeks-40-evasion-heretics-shutdown-3inb) — Anthropic reports an unreleased Claude model found a quantum algorithm that reduces long-term confidence in structured lattice cryptography; clarified this has no current practical consequences for deployed systems (not an RSA-2048 crack).

### OpenAI

- [OpenAI and AWS Expand Partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026/) — Dec 1: joint engineering program for enterprise deployment of OpenAI models on AWS; focus on cybersecurity and production AI pipelines.
- [OpenAI Rolls Out Dots Agent to ChatGPT Plus](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus) — Dots agentic task agent (own virtual computer, activity-view monitoring, stop controls) available to Plus subscribers ($20/mo); 1.2B weekly active users + 100M+ paying subscribers disclosed.
- [GPT-6.2 Rolling Out Globally](https://releasebot.io/updates/openai/chatgpt) — GPT-6.2 beginning global rollout to ChatGPT Plus, Pro, Business, and Enterprise tiers per Releasebot release notes (treat as unverified until Anthropic primary source).
- [OpenAI API Deprecations: GPT-5, Self-Serve Fine-Tuning](https://releasebot.io/updates/openai) — GPT-5 and GPT-5 Mini phasing out; self-serve fine-tuning job creation closes December 15; Advanced and Standard Voice retire December 11; voice improvements focused on GPT-Live.

### Polkadot

- [Polkadot Voting on Runtime v2.7.0](https://blockchain.news/news/20261203-price-prediction-dot-064-tests-support-as-binance-futures) — Governance vote underway on runtime v2.7.0; activation expected ~Dec 8 if approved; targets expired request deposit cleanup and improved Ethereum compatibility.
- [Polkadot Holds Near $0.64–$0.66, Below All Major MAs](https://www.tokenpost.com/news/investing/66701) — DOT below 20-day ($0.69), 50-day ($0.88), and 200-day ($0.95) SMAs; Binance futures show balanced positioning; 21Shares TDOT ETF posted no net flows for 11 consecutive sessions.
- [Polkadot Builder Party Hackathon Winner Livestream Dec 10](https://coindar.org/en/coin/polkadot) — X livestream Dec 10 at 13:30 UTC revealing winners from the $40,000 Builder Party Hackathon.
- [Acurast Outlines Builder Marketplace + Compute Futures Roadmap](https://forum.polkadot.network/t/polkadot-socials-daily-digest-2026-11-26/19677) — Acurast (Polkadot parachain) published a roadmap covering a builder marketplace, compute futures contracts, and planned multi-ecosystem expansion.

### OpenClaw

_No December 2026 news found. Background for context:_

- [What Is OpenClaw? Agentic AI That Can Automate Any Task](https://www.techradar.com/pro/what-is-openclaw) — OpenClaw (née Clawdbot/Moltbot) is an open-source MIT autonomous agent launched Nov 2025; went viral in early 2026, >384k GitHub stars by July 2026; creator Peter Steinberger joined OpenAI Feb 2026, project moved to independent foundation.
- [The OpenClaw Saga: How the Last Two Weeks Changed the Agentic AI World](https://hackernoon.com/the-openclaw-saga-how-the-last-two-weeks-changed-the-agentic-ai-world-forever) — Overview of naming history (Clawdbot → Moltbot → OpenClaw) and NVIDIA's NemoClaw enterprise layer; 21,639 exposed instances identified by Censys (Jan 2026); community-led security hardening ongoing.

### NemoClaw

_No December 2026 news found. Background for context:_

- [NVIDIA Announces NemoClaw for the OpenClaw Community](https://nvidianews.nvidia.com/news/nvidia-announces-nemoclaw) — Launched at GTC March 16, 2026; installs Nemotron models + OpenShell runtime for OpenClaw with enterprise privacy/security controls; runs on GeForce RTX / RTX PRO / DGX Station / DGX Spark; Dell first OEM partner; still in early-access preview as of last check.

### Plurality

_No December 2026 news found. The Plurality project (Weyl + Tang) has not published notable dated items this week. Check [plurality.net](https://plurality.net) or the Plurality Institute channels for updates._

### Audrey Tang

_No December 2026 news found. Most recent notable: GovTech4Impact World Congress Madrid (May 2026, "low bandwidth is democracy's biggest bug") and Right Livelihood Award (Stockholm, Dec 2025). Current role: Taiwan Cyber Ambassador-at-large (since Oct 2024)._

### NVIDIA Nemotron

- [NVIDIA Unveils Nemotron 4 Family at GTC Washington D.C.](https://www.hpcwire.com/aiwire/2026/12/02/nvidia-open-models-advance-frontier-for-enterprises-and-industries/) — Dec 1 announcement: Nemotron 4 open-model family introduced; Nemotron 4 Super (5× throughput vs Nemotron 3 Ultra, per NVIDIA claim) due early 2027; Nemotron 3.5 Decision (8B routing/classification) due mid-December 2026.
- [Nvidia Unveils Nemotron 4 Family and Nemotron 3.5 Decision](https://news.sulat.com/2026/12/02/nvidia-nemotron-4/) — Nemotron Coalition named partners include Mistral, Perplexity, NAVER, **Nous Research**, Baseten, and H Company — Nous Research cross-links to [[entities/nous-research]] and [[concepts/hermes-agent-framework]].
- [CodonFM 5B and Alpamayo 2 Edge Available Now](https://news.aibase.com/news/120989451022629705) — CodonFM 5B (biology domain model) and Alpamayo 2 Edge (robotics base model) are downloadable today; Kumo Transaction also arriving this week per some coverage.
- [Nemotron 4 Super Flagship Slips to Early 2027 With Claimed 5x Throughput](https://news.aibase.com/news/1006129332777020956) — NVIDIA claims 5× inference throughput for Nemotron 4 Super vs current Ultra; figure is a vendor claim, independent benchmarks not yet available.

### PolkaSharks

_No December 2026 news found. No new PolkaSharks posts or Taiwan Polkadot community events surfaced in the last 24h sweep._

---

## Cross-links

**Entities touched:**
- [[entities/nvidia]] — Nemotron 4 family announcement
- [[entities/polkadot]] — Runtime v2.7.0 governance vote
- [[entities/polkasharks]] — Keyword sweep, no new content
- [[entities/audrey-tang]] — Keyword sweep, no new content
- [[entities/nous-research]] — Named as Nemotron Coalition partner

**Concepts touched:**
- [[concepts/nemotron]] — Nemotron 4 family + 3.5 Decision model
- [[concepts/nemoclaw]] — Background context, no new December news
- [[concepts/openclaw]] — Background context, no new December news
- [[concepts/hermes-agent-framework]] — Nous Research is Nemotron Coalition partner
- [[concepts/plurality]] — Keyword sweep, no new content
- [[concepts/agentic-payments]] — Salesforce per-action $0.01 pricing anchors the agentic-commerce pricing-model discussion
- [[concepts/agent-skills-standard]] — Claude Managed Agents (Bedrock beta) adds a serverless agentic runtime layer

**Synthesis pages relevant:**
- [[synthesis/open-weight-llm-agent-stack-six-region]] — Nemotron 4 family + Anthropic pause + OpenAI GPT-6.2 rollout
- [[synthesis/agent-runtime-orchestration-six-region]] — Salesforce Agent Identity/Memory, AWS agent IAM, Akamai Agent Security, Dots virtual-computer runtime
- [[synthesis/polkadot-2026-jam-tokenomics-six-region]] — Runtime v2.7.0 governance vote + DOT price at $0.64–$0.66

_No new entity or concept stub pages created: no single topic reached the ≥3-mention threshold across this digest._
