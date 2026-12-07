---
type: source
title: KOL + keyword digest — 2026-12-07
author: kol-daily-digest (automated)
date: 2026-12-07
ingested: 2026-12-07
tags: [digest, kol, daily]
---

# KOL + Keyword Digest — 2026-12-07

## TL;DR

- **NVIDIA Nemotron 4 family announced at GTC DC (Dec 1):** Ultra / Super / Lightning lineup, with Nemotron 3.5 Decision (8B agentic decision model) shipping ~Dec 15 and Nemotron 3.5 Bolt E2B-2GB (quantized local model, Dec 4). Super projects 5× faster token generation vs Nemotron 3 Super; first head-to-head Nemotron embedding result beats Alibaba Qwen3-VL at MIRACL Vision.
- **Anthropic + OpenAI jointly disclosed lattice-cryptography vulnerabilities (Dec 5)**, accelerating their own PQC migration from "several years out" to H1 2027; Anthropic separately delayed next frontier model pre-training to January and introduced a 14-day idle gate before frontier models enter research.
- **Agent-identity week:** Anthropic shipped Claude Duet (proactive agent, US research preview); OpenAI announced always-on "Dots" agents at DevDay 2026; AWS launched per-agent IAM + Greenlight rules enforcement; Salesforce shipped Agent Identity and Agent Memory (Dec 3) — the entire sector converged on agent-as-autonomous-identity in a single week.
- **Polkadot Runtime v2.7.0 targeting ~Dec 8 (Ref 1974):** unlocks stuck referendum deposits + Ethereum tooling update; DOT dropped 12.15% to $0.506 on Dec 4 liquidations and briefly fell to ~$0.498; Bill Laboon AMA on X Dec 9 covers post-quantum cryptography prep.
- **KOL list is empty** — populate `kols:` entries via the kol-tracker skill to get per-channel updates in future runs.

## KOL Updates

_No KOL entries are configured in `.claude/skills/kol-tracker/kol-list.yaml`. Add entries under the `kols:` key using the kol-tracker skill to populate this section._

## Keyword Sweep

### AI agents

- [AI Agents News — Week of December 6, 2026](https://aiagentstore.ai/ai-agent-news/this-week) — Walmart authorizes AI agents to purchase with customer-set spending limits; OpenAI extends agent shopping globally to ChatGPT Plus via ChatGPT Wallet.
- [AWS Greenlight + IAM for agents (Dec 2026)](https://riorundown.substack.com/p/ai-news-dec-06-2026-ai-security-and) — AWS Greenlight enforces rules on agents from outside the agent loop; AWS IAM now assigns each agent its own identity — first cloud-native agent-identity layer from a hyperscaler.
- [Salesforce Agent Identity and Agent Memory](https://aiagentsdirectory.com/news/ai-agents-news-brief-december-5-2026) — Salesforce shipped Agent Identity + Agent Memory on Dec 3, extending its enterprise CRM layer to agentic workflows.
- [Akamai Agent Security](https://aiagentsdirectory.com/news/ai-agents-news-brief-december-3-2026) — Akamai launched a tool to discover, govern, and secure enterprise AI agents; OCBC Bank blocked third-party agents (Meta Muse) from banking transactions citing security/privacy risks.
- [Anthropic Claude Duet research preview](https://aiagentstore.ai/ai-agent-news/this-week) — Anthropic's proactive "Duet" agent entered US research preview — the first Anthropic product designed to initiate tasks without user prompts.

### Claude Code

- [Claude Code 2.1.337 — plugin install from terminal + background skills](https://releasebot.io/updates/anthropic/claude-code) — Dec 5 release adds plugin installation from the terminal and background skill runs; Dec 3 release added hooks + status line for Enterprise Admin Console and a terminal command to add remote MCP servers as claude.ai connectors on paid plans.
- [Claude Code 2.1.333–2.1.337 (Dec 1–5)](https://code.claude.com/docs/en/changelog) — Point releases shipped daily; Dec 1 added search box to model picker + auto-mode classifier model setting.
- [Standalone Claude Design closes December 14, 2026](https://releasebot.io/updates/anthropic) — Anthropic sunset notice for the separate Claude Design product.

### Anthropic

- [Anthropic + OpenAI joint cryptography statement (Dec 5)](https://www.anthropic.com/news/joint-statement-cryptography) — Joint disclosure of lattice cryptography weaknesses found during unreleased-model testing; both companies moving PQC migration to H1 2027; NSA asked both labs to limit further research.
- [Anthropic agentic code review — Caliptra/macOS/Rust/eBPF (Dec 2)](https://letsdatascience.com/news/topic/anthropic) — Claude-driven code review finds real logic bugs in Caliptra hardware root-of-trust, macOS, Rust Compiler, and eBPF — the strongest published evidence of Claude operating as a production security-review agent.
- [Frontier model pre-training delayed to January](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-1-2026-anthropic-hits-the-brakes-openai-proposes-a-superintelligence-3oj4) — Next frontier pre-training pushed ~6 weeks; Anthropic introduced a 14-day idle/safety window for all newly trained frontier models (safety/alignment work exempt).

### OpenAI

- [OpenAI revenue focus ahead of IPO (Dec 4)](https://www.bloomberg.com/news/articles/2026-12-04/openai-tells-staff-to-target-revenue-as-north-star-before-ipo) — Brockman memo makes "time-discounted revenue" the company's north star; WSJ pegs annual run-rate ~$50B (~20% below plan); reportedly on track to burn $45B this year.
- [OpenAI DevDay 2026 — "Dots" always-on agents](https://aiagentstore.ai/ai-agent-news/this-week) — OpenAI announced Dots, a line of always-on AI agents, at DevDay 2026; extends agentic purchasing to ChatGPT Plus globally via ChatGPT Wallet.
- [OpenAI + Anthropic joint post-quantum cryptography statement](https://openai.com/index/joint-statement-recent-advances-cryptography/) — See Anthropic entry above.
- [OpenAI mathematical manuscript — smooth 4D Poincaré conjecture](https://aiweekly.co/ai-news-today/edition/2026-12-05) — 177-page manuscript published to OpenAI's math GitHub on Dec 4 claims to disprove the smooth four-dimensional Poincaré conjecture; expert verification pending.
- [Apple sues OpenAI for 481 trade secrets](https://www.distillintelligence.com/briefings/ai-leaders-2026-12-04) — Reported lawsuit; details not independently confirmed from primary sources.

### Polkadot

- [Polkadot Runtime v2.7.0 — Dec 8 upgrade (Ref 1974)](https://coinranking.com/news/polkadot-vote-would-free-locked-deposits-update-ethereum-tools) — Deposit-liberation fix (stuck referendum accounts) + Ethereum tooling update; on-chain vote in progress, projected enactment ~Dec 8.
- [DOT drops 12.15% to $0.506 (Dec 4)](https://www.tokenpost.com/news/investing/68944) — Liquidation-driven sell-off with no confirmed fundamental catalyst; second wave pushed DOT briefly to ~$0.498.
- [Bill Laboon AMA on X — Dec 9 12:00 UTC](https://www.tradingview.com/news/coindar:c3779b0a2094b:0-polkadot-to-hold-ama-on-x-on-december-9/) — W3F VP of Ecosystem AMA focused on post-quantum cryptography readiness for Polkadot.
- [Hong Kong names Polkadot a "Strategic Enterprise" (PolkaWorld X)](https://x.com/polkaworld_org/status/1988212454636351501) — Hong Kong government recognition as first blockchain ecosystem designated a "Strategic Enterprise"; promotional PolkaWorld post.

### OpenClaw

- [OpenClaw v2026.12.2 reliability release](https://docs.openclaw.ai/releases) — Reliability fixes across updates, long chats, memory, and model sign-ins; v2026.12.1-beta.4 (Dec 2) fixed accepted messages staying queued across graceful restarts.
- [OpenClaw extended-stable v2026.10.35 stabilization](https://github.com/duanyytop/agents-radar/issues/4639) — Dec 6 ecosystem digest: critical phase addressing high-severity bugs in session state, memory use, and security.
- [OpenClaw Shenzhen ClawCon festival Dec 4–6](https://openclaw.ai/blog/openclaw-shenzhen-claw-hack-2026) — Three-day event in Shenzhen: hackathon + ClawCon conference; signals growing APAC adoption.
- [OpenClaw on Postgres (Dec 3 blog)](https://openclaw.ai/blog) — Blog post covers running OpenClaw with Postgres as storage backend; SQLite remains the default for local deployment.

### NemoClaw

_No new December 2026 NemoClaw-specific announcements found in this sweep. The last major release was the March 2026 GTC launch (early-access, Nemotron + OpenShell sandbox bundle). The adjacent Nemotron 4 announcement (see NVIDIA Nemotron) will likely trigger NemoClaw updates — re-check in next sweep._

### Plurality

_No December 2026 Plurality or Audrey Tang news found. Most recent public item: Tang spoke at Stockholm University Dec 1, 2025 as a Right Livelihood laureate. Next expected activity: Plurality Institute book and civic-tech community events — no confirmed Dec 2026 announcements._

### Audrey Tang

_See Plurality — no separate December 2026 Audrey Tang news surfaced in this sweep._

### NVIDIA Nemotron

- [NVIDIA Nemotron 4 family announced — GTC DC Dec 1](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) — Ultra / Super / Lightning; Nemotron 4 Super launches first in early 2027 at 5× Nemotron 3 Super token throughput; full Ultra and Lightning dates not disclosed.
- [Nemotron 3.5 Decision — 8B agentic decision model, ~Dec 15](https://i10x.ai/news/nvidia-nemotron-4-super-early-2027-nemotron-3-5-decision-december-15) — Compact model for ticket classification and tool-call routing in agent loops; first named "decision model" tier from NVIDIA.
- [Nemotron 3.5 Bolt E2B-2GB on Hugging Face (Dec 4)](https://ai.info/news/nvidia-nemotron-35-bolt-e2b-2gb-model) — Quantized small language model for local/edge applications; 2GB footprint.
- [Nemotron 3.5 Embed — 8B vision embedding (Dec 6)](https://wisevoter.com/world/2026/12/06/nvidia-nemotron-embed-miracl-vision-benchmark) — 72.6 nDCG@10 on MIRACL Vision, 4.3 pts above Alibaba Qwen3-VL-Embedding-8B; vendor-reported benchmark.
- [NVIDIA Model Risk Bench framework](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Open-Models-Advance-Frontier-for-Enterprises-and-Industries/default.aspx) — Co-developed with Microsoft; equips enterprises with a framework to assess and mitigate model risk in production.

### PolkaSharks

_No PolkaSharks-specific December 2026 content found in this sweep. DOT price action (see Polkadot section) and the v2.7.0 runtime upgrade are the most likely PolkaSharks topics for the coming days. The Dec 9 Bill Laboon AMA may produce content worth monitoring._

## Cross-Links

- [[entities/nvidia]] — Nemotron 4 GTC DC launch + Model Risk Bench
- [[concepts/nemotron]] — Nemotron 4 Ultra/Super/Lightning + 3.5 Decision/Bolt/Embed
- [[concepts/nemoclaw]] — No Dec news; NemoClaw update likely to follow Nemotron 4
- [[concepts/openclaw]] — v2026.12.2 reliability + Shenzhen ClawCon
- [[entities/polkadot]] — Runtime v2.7.0 (Ref 1974) + DOT price $0.50
- [[entities/bill-laboon]] — Dec 9 AMA on PQC readiness
- [[concepts/jam]] — Runtime upgrade context; JAM 2027 production target unchanged
- [[concepts/dot-hard-cap]] — DOT at $0.50, far below the $1+ range of Q3 2026
- [[entities/audrey-tang]] — No Dec 2026 news; Plurality domain quiet this week
- [[concepts/plurality]] — No Dec 2026 developments
- [[synthesis/agent-runtime-orchestration-six-region]] — AWS IAM + Greenlight + Salesforce Agent Identity week = concrete enterprise-tier milestone for the agent-identity sub-layer
- [[synthesis/open-weight-llm-agent-stack-six-region]] — Nemotron 4 family positions NVIDIA as a Nemotron 3→4 generation ahead of schedule in the open model index
- [[synthesis/polkadot-2026-jam-tokenomics-six-region]] — DOT back below $0.50, well off Oct highs; v2.7.0 governance health signal
- [[synthesis/agentic-payments-six-region]] — Walmart agent purchase authorization + ChatGPT Wallet launch = two more real-volume data points for agentic commerce
