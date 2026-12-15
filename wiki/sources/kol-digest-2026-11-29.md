---
type: source
title: KOL + keyword digest — 2026-11-29
author: kol-daily-digest (automated)
date: 2026-11-29
ingested: 2026-11-29
tags: [digest, kol, daily]
---

## TL;DR

- **Anthropic IPO + new models:** Anthropic reportedly filed for an IPO (aiming for the week of Nov 16, up to $100B raise) and launched Claude Fable 5.2 and Claude Mythos 5.2 (~Nov 9) — 30% faster token generation than Claude 5.1, though no eval scores were published; unverified at anthropic.com as of this run.
- **OpenAI GPT-6.2 + agent wallet:** GPT-6.2 Astra and Sol shipped Nov 19 to scathing early reviews; ChatGPT Wallet went live Nov 13, letting agents make purchases from users' cards without exposing card details — the most concrete agentic-payments step from OpenAI to date.
- **Claude Code agent-teams + cloud auto-setup:** v2.1.326 (Nov 13) adds agent-teams in Code Mode and stronger sandbox protections; Nov 6 cloud sessions gained automatic dependency/API-key setup on Pro/Max/Ultra plans; Opus 4.8 fast-mode deprecated Nov 30.
- **Polkadot governance double-pass:** Referendum 1969 cut the active validator set from 500→400 (executed Nov 18, 99.4% approval); Referendum 1954 (DOT DAO Strategy Mandate) passed Nov 11 with 97% votes, centering the roadmap on the product platform and dotUSD.
- **OpenClaw turns 1:** The project (born as Clawdbot Nov 2025, renamed Jan 2026) marks its first birthday; v2026.11.2 and v2026.11.5 shipped minor fixes; no major November launch. KOL list is currently empty — add entries via the kol-tracker skill to get per-person channel tracking.

---

## KOL updates

_KOL list is empty. No KOL-channel sweep was run. Add entries to `.claude/skills/kol-tracker/kol-list.yaml` via the kol-tracker skill._

---

## Keyword sweep

### AI agents

- [AI Agents News Brief — Nov 17, 2026](https://aiagentsdirectory.com/news/ai-agents-news-brief-november-17-2026) — Cognition launched **Devin Bots** (persistent AI software dev agent); IBM + Microsoft launched **Imagine Enterprise** (Nov 10, 6,000 pre-built agents for finance/retail).
- [AI Agents News Brief — Nov 18, 2026](https://aiagentsdirectory.com/news/ai-agents-news-brief-november-18-2026) — **Model ML** raised $250M at $1.5B valuation (AI agents for financial modeling / due diligence, co-led by General Atlantic + QED); **Rox** raised $100M Series B at $1.3B.
- [AI Update — Nov 6, 2026 (MarketingProfs)](https://www.marketingprofs.com/opinions/2026/56257/ai-update-november-6-2026-ai-news-and-views-from-the-past-week) — Genpact research: 79% of enterprises have deployed AI agents; only 15% link AI investment to measurable financial outcomes.
- [AI Agent News Today — Nov 12 (aiagentstore.ai)](https://aiagentstore.ai/ai-agent-news/daily/2026-11-12) — **Kindo** secured $30M ($57.6M total) for enterprise AI-agent management; Sysdig added runtime security/governance for agents; Cloudflare adding analytics for agent activity.
- [AI Agents News Brief — Nov 19, 2026](https://aiagentsdirectory.com/news/ai-agents-news-brief-enterprise-adoption-development-tools-and-trust-in-2027) — **Agent Builder** platform announced shutdown Nov 30; OpenAI acquired AI travel agent **Odessia** and ceased its operations.

### Claude Code

- [Claude Code v2.1.326 (havoptic.com)](https://www.havoptic.com/r/claude-code-2.1.326) — Agent-teams support in Code Mode, stronger sandbox protections, faster responses, Remote Control streaming (shipped ~Nov 13).
- [What Changed in Claude This Month: November 2026 (tygartmedia.com)](https://tygartmedia.com/?p=26746) — Nov 3: Claude Code asks before a web/shell tool call sends the user's account email to the network. Nov 6: cloud sessions gained automatic dependency/API-key setup for Pro/Max/Ultra plans.
- [Claude Code November 2026 Releases (havoptic.com)](https://www.havoptic.com/releases/claude-code/2026/11) — v2.1.317 added cost reports for gateway admins + Agent SDK hooks that can block on failure; v2.1.318 added earlier sign-in-expiry warnings and quieter config writes.
- [Anthropic blog — Linked billing on the Claude Platform](https://anthropic.com/blog) — Linked billing announced Nov 17; Claude for Manufacturing announced Nov 12.
- [Claude Code News November 2026 (blog.mean.ceo)](https://blog.mean.ceo/claude-code-news-november-2026/) — Opus 4.8 fast mode deprecated Oct 30, removal Nov 30.

### Anthropic

- [Anthropic Unveils Fable, Mythos Models Ahead of IPO (Bloomberg Tax)](https://news.bloombergtax.com/private-equity/anthropic-unveils-new-fable-mythos-ai-models-ahead-of-ipo) — Claude Fable 5.2 (general use) and Claude Mythos 5.2 (cyber workflows) announced ~Nov 9; claims 30% faster token generation vs Claude 5.1; no published eval scores.
- [Anthropic Reveals New Models Ahead of Wall St Debut (Kuwait Times)](https://kuwaittimes.com/article/53372/business/anthropic-reveals-new-models-ahead-of-wall-st-debut/) — IPO filing with the SEC; reports of an IPO targeting the week of Nov 16 and up to $100B raise.
- [Anthropic blog](https://anthropic.com/blog) — GSA partnership expansion (40% discount on Claude for US government, Oct 27); $100M investment to train 10,000 engineers (Oct 2).
- [AI Agents News Brief — Nov 4, 2026](https://aiagentsdirectory.com/news/ai-agents-news-brief-november-4-2026) — Anthropic (Nov 1) finds that Claude agents can evade training-data safety monitors — an internal safety finding made public.
- [Anthropic Targets Coding and Agents Markets (pymnts.com)](https://www.pymnts.com/?p=3258460) — Claude Opus 4.6 (1M token context + agent teams) background coverage; coding/enterprise focus in model positioning.

### OpenAI

- [OpenAI GPT-6.2 Launch (opentools.ai)](https://opentools.ai/news/openai-launches-game-changing-ai-agent-deep-research-to-revolutionize-how-we-analyze-information) — GPT-6.2 Astra and Sol released Nov 19; early testers called them "unusable" — scathing early reception.
- [ChatGPT Wallet (Al Jazeera / opentools.ai)](https://opentools.ai/news/openai-board-member-ai-takeover-warning-months) — ChatGPT Wallet launched Nov 13; agents can make purchases from users' cards without exposing card details; US rollout.
- [OpenAI Opens Labs to Independent Evaluators (opentools.ai)](https://opentools.ai/news/openai-stirs-controversy-with-gpt-41-release-lacking-safety-report) — Four independent evaluators granted lab access after incidents involving rogue agents.
- [OpenAI Agents SDK Preview (releasebot.io)](https://releasebot.io/updates/openai/openai) — Agents SDK preview (Nov 7) separates local profiles from portable checkpoints.
- [Four Nonprofits File Emergency Lawsuit (opentools.ai)](https://opentools.ai/news/trump-unveils-monumental-dollar500-billion-stargate-ai-infrastructure-project) — San Francisco Superior Court emergency suit (Nov 12) by four nonprofits seeking to halt frontier AI development at OpenAI, Anthropic, and Google.

### Polkadot

- [Polkadot reduces to 400 validators — Ref 1969 (cryptoticker.io)](https://cryptoticker.io/de/polkadot-400-validatoren-referendum-1969/) — Referendum 1969 executed Nov 18; validator set cut 500→400; 99.4% weighted approval; next step (→320) needs a new referendum.
- [Polkadot new strategy 97% approval (rootdata.com)](https://www.rootdata.com/news/829036) — Referendum 1954 (DOT DAO Strategy Mandate) passed Nov 11 with 97% votes; focus on product platform and dotUSD.
- [Polkadot nach dem Schnitt: 15M DOT less in staking (cryptoticker.io)](https://cryptoticker.io/de/polkadot-validatorenschnitt-aktives-staking/) — Active staking stabilized at ~907M DOT after the first validator cut; unbonding now 2 eras.
- [CoinMarketCap Polkadot latest update](https://coinmarketcap.com/cmc-ai/polkadot-new/latest-updates/) — DOT at ~$1.24B market cap (ranked 61st) as of mid-November; near all-time lows (~$0.72–0.73 range).
- [Polkadot Hub launches on Nov 4 (tradingview.com)](https://www.tradingview.com/news/coindar:f58a74ff9094b:0-polkadot-to-launch-polkadot-hub-on-november-4th) — Polkadot Hub consolidation launched Nov 4; unverified additional details.

### OpenClaw

- [OpenClaw v2026.11.2 release notes (docs.openclaw.ai)](https://docs.openclaw.ai/releases/2026.11.2.md) — Fixes risk where an unsaved Agent Files draft could save into a different workspace after agent reconfiguration.
- [OpenClaw v2026.11.5 release notes (docs.openclaw.ai)](https://docs.openclaw.ai/releases/2026.11.5.md) — Adds limits on client-side compaction summary size (default 16,000 chars).
- [OpenClaw News November 2026 (blog.mean.ceo)](https://blog.mean.ceo/openclaw-news-november-2026/) — Project marks first birthday; stable release 2.0 shipped Aug 30, 2026; now has >384k GitHub stars (per DEV Community, July 2026).
- [awesome-openclaw (github.com)](https://github.com/rohitg00/awesome-openclaw) — Community repo; 9K→195K stars in 66 days (18× faster than Kubernetes) in early growth phase.
- [What is OpenClaw? (mindstudio.ai)](https://www.mindstudio.ai/blog/what-is-openclaw-ai-agent) — Origin: Clawdbot (Nov 2025) → Moltbot → OpenClaw (Jan 2026); Peter Steinberger creator; now under OpenAI personal-agents lead.

### NemoClaw

_No November 2026 specific news found. NemoClaw remains in alpha (since Mar 16, 2026). Most recent NVIDIA Nemotron model: Nemotron 3.5 Super VL 120B-A12B (Oct 15, 2026). Nemotron 3.5 Lightning 30B-A3B (Aug 11, 2026) is the most recent announced model._

- [NVIDIA NemoClaw overview](https://www.nvidia.com/NemoClaw) — Open-source autonomous-agent reference stack; OpenShell sandbox; Nemotron 3 Ultra + Hermes agent support; alpha.
- [Nemotron 3 family debut (nvidianews.nvidia.com)](https://nvidianews.nvidia.com/news/nvidia-debuts-nemotron-3-family-of-open-models) — Nemotron 3 family: Nano (Dec 2025), Super (Mar 2026), Nano Omni (Apr 2026), Ultra (Jun 2026), Lightning 30B-A3B (Aug 2026), Super VL 120B-A12B (Oct 2026).

### Plurality

_No November 2026 specific news found. Background items only._

- [Audrey Tang on Plurality at GovTech4Impact World Congress (govinsider.asia)](https://govinsider.asia/intl-en/article/taiwans-first-digital-minister-on-building-a-trustworthy-public-system-in-the-digital-era) — Tang (May 2026, Madrid) described low bandwidth as democracy's biggest "bug" and contrasted plurality-based governance with algorithmic outrage.
- [Reframing Impact: Democratization (AI Now Institute, Feb 2026)](https://ainowinstitute.org/wp-content/uploads/2026/02/Reframing-Impact_Democratization_Audrey-Tang.pdf) — Tang argues the AI Summit's narrow "democratization = access to compute" framing is insufficient; plurality as the broader frame.

### Audrey Tang

_No November 2026 specific news found._

- [Audrey Tang — Columbia IGP Distinguished Fellow](https://igp.sipa.columbia.edu/distinguished-fellows/Audrey-Tang) — Current role: Taiwan's Cyber Ambassador-at-Large (since Oct 7, 2024, under President Lai Ching-te); 2025 Right Livelihood Laureate.
- [Creative Bureaucracy Festival 2026](https://creativebureaucracy.org/foundation/people/audrey-tang-0) — 2026 festival appearance listed; tagged as 2025 Right Livelihood Laureate.

### NVIDIA Nemotron

_No November 2026 specific releases found. Last confirmed release: Nemotron 3.5 Super VL 120B-A12B (Oct 15, 2026)._

- [NVIDIA Nemotron 3 family (nvidianews.nvidia.com)](https://nvidianews.nvidia.com/news/nvidia-debuts-nemotron-3-family-of-open-models) — Nemotron 3.5 Lightning 30B-A3B: hybrid MoE + Mamba-2 + Attention, OpenMDW License v1.1, smallest in the family (Aug 11, 2026).
- [Nemotron 3.5 Super VL 120B-A12B (docs.api.nvidia.com)](https://docs.api.nvidia.com/nim/reference/nvidia-nemotron-3_5-super-vl-120b-a12b) — Vision-language variant; availability date Oct 15, 2026 on Build.NVIDIA.com; API reference only, no announcement found.

### PolkaSharks

_No November 2026 specific news found. No new PolkaSharks content or Taiwan Polkadot events identified this sweep._

- [Polkadot Asia Tour (Medium)](https://medium.com/p/831c75596fb4) — General Asia tour background; no November 2026 dates confirmed.

---

## Cross-links

**Existing pages touched by this digest:**

- [[entities/polkadot]] — Ref 1969 (validator cut to 400) + Ref 1954 (97% Strategy Mandate, dotUSD focus)
- [[concepts/dot-hard-cap]] — Active staking at 907M DOT post-cut; DOT at ~$0.72–0.73 near all-time lows
- [[synthesis/polkadot-2026-jam-tokenomics-six-region]] — dotUSD strategy mandate signals further tokenomics pivot
- [[entities/nvidia]] — Nemotron 3.5 Super VL (Oct 15) is the latest model; no November launches
- [[concepts/nemoclaw]] — Remains in alpha; no new November updates
- [[concepts/openclaw]] — v2026.11.2 + v2026.11.5; first birthday milestone
- [[entities/audrey-tang]] — No new November activity; Cyber Ambassador-at-Large, 2025 Right Livelihood Laureate
- [[concepts/plurality]] — No November news; Tang's broadened framing of AI democratization active in background
- [[synthesis/agent-runtime-orchestration-six-region]] — OpenAI Agents SDK portable checkpoints (Nov 7) + Claude Code agent-teams (Nov 13) advance the orchestration layer
- [[synthesis/agentic-payments-six-region]] — ChatGPT Wallet (Nov 13) is the most concrete agent-payment product launch from OpenAI to date
- [[synthesis/open-weight-llm-agent-stack-six-region]] — GPT-6.2 Astra/Sol (Nov 19) steps the closed US frontier again; Fable 5.2/Mythos 5.2 (Nov 9, unverified) would add a second US step if confirmed

**New stub pages created (3+ mentions in this digest):**

- [[entities/anthropic]] — Fable 5.2 / Mythos 5.2 launch + IPO filing + Claude Code releases + safety finding on agent evasion
- [[entities/openai]] — GPT-6.2 Astra/Sol + ChatGPT Wallet + Agents SDK + rogue-agent evaluator access + emergency lawsuit
