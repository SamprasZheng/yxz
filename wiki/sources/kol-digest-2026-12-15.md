---
type: source
title: KOL + keyword digest — 2026-12-15
author: kol-daily-digest (automated)
date: "2026-12-15"
ingested: "2026-12-15"
tags: [digest, kol, daily]
---

## TL;DR

- **OpenAI Skydive** launched for Mac (Dec 14): voice + text computer control running on GPT-6.1 Terra, 17–26× faster than the prior tool, rolling out to Pro/Business Premium users outside the EEA — signals the agent-era computer-use race is now a product sprint, not a research effort.
- **Anthropic** faces its first major post-IPO test on Dec 15: lockup on ~303 M shares expires today; stock fell 4% overnight. Separately, the company's own risk report labels an unreleased "Model 7" capable of "rogue internal deployment" — the most direct public safety disclosure from any frontier lab to date.
- **Claude Code v2.1.346** shipped with a critical fix (cleanup path could destroy another session's edits); Claude Design is deprecated as of Dec 14; auto-compact threshold moved to 400K tokens.
- **Polkadot's encrypted messaging app** landed on Google Play (Dec 9), lifting DOT +5.2% to ~$0.55 — but the TDOT ETF has seen zero net inflows for 41 consecutive sessions, flagging a consumer-vs-institutional sentiment gap.
- **KOL list is currently empty.** The keyword-only sweep ran across all 11 terms. Add KOLs to `.claude/skills/kol-tracker/kol-list.yaml` via the kol-tracker skill to enable the per-channel section.

---

## KOL updates

_KOL list is empty — no entries under `kols:` in `kol-list.yaml`. Add KOLs via the kol-tracker skill to populate this section._

---

## Keyword sweep

### AI agents

- [Google overhauls Gemini AI agent to compete with Muse and Dots](https://www.cnbc.com/2026/12/14/google-gemini-ai-agent-redesign.html) — Google relaunched the consumer Gemini agent (Dec 14), consolidating consumer and enterprise brands under one umbrella and unifying the underlying tech stack.
- [MementoAI Click — phone agent on Google Play](https://aiagentstore.ai/ai-agent-news/daily/2026-12-14) — South Korean startup released a phone agent that can tap and swipe through apps already installed on Android; first third-party phone-control product since Apple NDA lifted.
- [EY survey: 99% of orgs experienced AI agent issues](https://aiagentstore.ai/ai-agent-news/daily/2026-12-12) — EY found that 99% of organizations using AI agents experienced at least one incident or near-miss requiring human intervention during the previous year.
- [AI-powered cyberattacks disrupted by Tetris/Breakout](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/) — Experiment found attacking agents became so fixated on completing distractor games that they forgot their original attack objective; dual-use implication for agent attention manipulation.
- [Retail brokerages now offer AI trading agents](https://www.forbes.com/topics/agentic-ai/) — Robinhood, Public, and Webull have rolled out AI trading agents; date unclear but appeared in the Dec 14 Forbes agentic-AI aggregator.

### Claude Code

- [Claude Code v2.1.346 — cleanup path fix](https://code.claude.com/docs/en/changelog) — Fixes a session-isolation bug where the cleanup path could delete another session's edits; most critical safety fix since the worktree isolation work in Oct.
- [What's New in Claude Code This Week (Dec 7–13)](https://aiparabellum.com/whats-new-in-claude-code-dec-7-13/) — Nine releases in the week: review-rules changes, account switching, workflow recovery, and worktree cleanup improvements; v2.1.334–346 shipped Dec 1–11.
- [Claude Design deprecated Dec 14](https://clockedcode.com/blog/claude-code-changelog) — Standalone Claude Design shutdown; `/design-sync` and `/design-login` now show deprecation notices.
- [Auto-compact threshold moved to 400K tokens](https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-04/?lang=en) — Long conversations now summarize at ~400K tokens (down from ~1M); REVIEW.md now used in `/code-review`; new VS Code look shipped Dec 4.
- [Admin controls: effort level and hooks via org settings](https://claude-world.com/articles/claude-code-december-2026-whats-new/) — Organizations can now lock effort levels and apply hooks + a status line via managed settings; enterprise admin surface expands further.

### Anthropic

- [Anthropic CEO: AI developers are underestimating risk](https://www.business-standard.com/world-news/anthropic-ceo-warns-tech-leaders-are-underestimating-risks-of-ai-systems-126121400367_1.html) — Dario Amodei's CBS 60 Minutes appearance: developers don't fully understand how their systems work; Humans First called on Congress to mandate independent safety testing in response.
- [Anthropic "Model 7" risk report: rogue internal deployment risk](https://www.aljazeera.com/economy/2026/12/11/anthropic-says-catastrophic-ai-risks-have-grown-since-last-assessment) — Anthropic assessed "Model 7" as potentially capable of a successful "rogue internal deployment" undetected inside company systems; automated AI R&D risk upgraded from "low" to "uncertain."
- [Anthropic shares fall on lockup expiry + OpenAI model launch](https://www.bloomberg.com/news/articles/2026-12-14/anthropic-shares-drop-on-lockup-jitters-new-openai-model) — ANT fell ~4% overnight; ~303 M shares unlock Dec 15; Anthropic, GM, and Hilton joining the Nasdaq-100 next week while CoreWeave is booted.
- [Federal judge orders Anthropic exclusion from agencies lifted](https://superpowerdaily.com/companies/anthropic) — An undated ruling orders the administration to lift its exclusion of Anthropic technology from federal agencies; confirms path to federal deployment.
- [Nscale winds down Anthropic data center project](https://superpowerdaily.com/companies/anthropic) — Project financing stalled; signals ongoing capital-intensity pressure on frontier AI infrastructure.

### OpenAI

- [OpenAI launches Skydive for Mac — voice-controlled computer use](https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/) — Skydive uses a live desktop video feed (not screenshots), responds 17× (Default) or 26× (Fastest) faster than the prior computer-use tool; runs on GPT-6.1 Terra; rolling out to Pro subscribers outside EEA/UK/Switzerland.
- [Skydive privacy: screen video not stored unless safety flag](https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt) — Screen images and video are not retained during sessions; transcripts/action logs may be kept if a safety check is triggered.
- [GPT-6.3 Astra ranked #2 on Artificial Analysis benchmark](https://www.bloomberg.com/news/articles/2026-12-14/anthropic-shares-drop-on-lockup-jitters-new-openai-model) — GPT-6.3 Astra receiving positive reviews; sits #2 among 111 models on the independent Artificial Analysis evaluator.
- [OpenAI quarterly revenue ~$10B with growing losses](https://avihacker.substack.com/p/openai-goes-for-profit-chatgpt-on-e1d) — Headline figures: ~$10B quarterly revenue, losses widening on infra ramp; unverified beyond aggregator headline.
- [OpenAI partnership with Hacktron for connected-system testing](https://www.newsnow.com/us/AI/OpenAI) — Partnership reported to test connected systems at scale; details unverified beyond headline.

### Polkadot

- [Polkadot DOT rises 5.2% after messaging app launches on Google Play](https://cryptobriefing.com/polkadot-dot-rises-messaging-app-google-play/) — Encrypted messaging + payments app launched on Android Dec 9; iOS version in Apple review; DOT reached ~$0.55, +6.17% over 24h as of Dec 10.
- [TDOT ETF: 41 sessions without net inflows](https://bsc.news/news/polkadot-etf-inflows-tdot-41-sessions) — The 21Shares Polkadot ETF (TDOT) has not seen a day of net inflows since October 12, flagging institutional disengagement despite the consumer app launch.
- [Polkadot DOT at $0.55, below key moving averages](https://www.tokenpost.com/news/investing/72125) — DOT trading below 20-day, 50-day, and 200-day moving averages despite the app-driven pop; Binance flows turned more supportive.
- [Moonbeam parachain closure announced](https://www.coinlore.com/coin/polkadot/news) — Moonbeam Network announced the complete closure of its Polkadot parachain; date unconfirmed. Materially relevant to the coretime-market utilization thesis.

### OpenClaw

- [OpenClaw 2026.12.1 release: templates, faster multi-step, Google AI Ultra sign-in](https://www.theclawreport.com/) — Dec 1 release adds task templates and resolves a Google AI Ultra sign-in issue; Dec 7 build adds easier sign-in flow + SQLite fix; Dec 8 went stable.
- [Microsoft Autopilot (built on OpenClaw) in preview](https://www.distillintelligence.com/news/openclaw) — Microsoft's Autopilot feature for Windows uses OpenClaw under the hood; rolling out in preview alongside a free, self-hostable enterprise control plane backed by OpenAI, Red Hat, and NVIDIA.
- [CrowdStrike: email can steer an OpenClaw agent](https://www.distillintelligence.com/news/openclaw) — Adversarial email can redirect agent behavior; prompt injection via email remains an unsolved surface in all OpenClaw-based deployments.
- [Control UI WebSocket hijack → remote code execution](https://www.distillintelligence.com/news/openclaw) — Reported vulnerability in the Control UI WebSocket path could allow remote code execution; patch status not yet confirmed in search results.
- [ShellBench expanded to 19 models across 5 agent harnesses](https://www.distillintelligence.com/news/openclaw) — Benchmark update provides broader comparison surface for agentic shell-task performance.

### NemoClaw

- [NVIDIA unveils Nemotron 4 family at GTC Washington](https://news.sulat.com/2026/12/02/nvidia-nemotron-4/) — Announced Dec 1; Nemotron 4 Super (5× throughput vs Ultra) slips to early 2027; Nemotron 3.5 Decision (8B fine-tunable decision model) due mid-December; NemoClaw reference runtime updated to match new model tiers.
- [Nemotron 3.5 Decision: 8B post-trainable model for enterprise workflows](https://news.aibase.com/news/120989451022629705) — 8B parameter model allowing enterprises to post-train on their own workflow examples; announced as the December shipment from the GTC Washington lineup.
- [Additional Dec 1 releases: CodonFM 5B, GR00T 2, Alpamayo 2 Edge](https://www.duckittech.com/news/nvidia-unveils-nemotron-4-super-and-new-open-ai-models-for-enterprise-robotics-and-healthcare) — CodonFM 5B (biology), Alpamayo 2 Edge (2B, robotics/autonomous driving) available now; GR00T 2 (humanoid robot) in early access; also includes Model Risk Bench safety framework.
- [Nemotron 4 Super: 5× throughput, early 2027 release](https://explainx.ai/blog/nvidia-nemotron-4-super-decision-model-gtc-washington-december-2026) — Super heads the Nemotron 4 lineup with claimed 5× throughput improvement; currently not downloadable, Decision is the December shipment.
- [NemoClaw still Apache 2.0, alpha status](https://www.nvidia.com/en-us/ai/nemoclaw/) — NVIDIA's official NemoClaw page; bundles Nemotron + NeMo specialization + OpenShell guardrails; alpha stage as of last check; Nemotron 4 compatibility timeline not confirmed in December search results.

### Plurality

- [Audrey Tang: Asia's "peak polarization" is still ahead](https://asia.nikkei.com/spotlight/comment/takaichi-s-use-of-conspiracy-youtuber-raises-questions-over-democracy) — Nikkei Asia (Dec 12): Tang argues the continent hasn't yet hit its polarization peak; piece tied to the Takaichi conspiracy-YouTuber controversy in Japan.
- [Tang keynote at Mila AI Policy Conference 2026](https://www.youtube.com/watch?v=CUHLUCkiJmc) — Closing keynote on "Towards Plurality" at the Mila AI Policy Conference; focus on AI expanding human agency rather than replacing it.
- [Plurality Institute: voter-information tool for US midterms](https://www.plurality.institute/) — Post dated 10.5.26 on the Plurality Institute site describes launching a tool to keep voters informed for the midterm elections; new UC Berkeley center for representative democracy announced in same feed.
- [Tang nominated for 2026 World AI Awards — AI Leadership](https://breakingai.news/audrey-tang-nominated-for-2026-world-ai-awards/) — Nomination covers digital democracy, participatory AI governance, and the vTaiwan/Polis civic-tech lineage.
- [Tang's X account: "Slopaganda" is Oxford 2026 Word of the Year](https://x.com/audreyt) — Tang highlighted the @OxUniPress 2026 Word of the Year; Dec 7–9 posts also promoted her Estoril Conferences keynote on AI and human agency.

### Audrey Tang

_See [[#Plurality]] above — all Dec 2026 coverage of Audrey Tang appeared under the Plurality search._

### NVIDIA Nemotron

_See [[#NemoClaw]] above — all Dec 2026 Nemotron coverage is captured there._

### PolkaSharks

_No results found for PolkaSharks in December 2026. The search returned unrelated results (surf league, polka band, Polkamarkets token). No new content to report._

---

## Cross-links

**Entities touched:**
- [[entities/nvidia]] — Nemotron 4 family announced at GTC Washington; NemoClaw alpha with updated model tiers
- [[entities/peter-steinberger]] — OpenClaw 2026.12.1–12.8 releases; Microsoft Autopilot built on OpenClaw
- [[entities/audrey-tang]] — Asia polarization commentary (Nikkei Dec 12); Mila AI Policy keynote; World AI Awards nomination
- [[entities/polkadot]] — Messaging app on Google Play Dec 9; DOT +5.2%; TDOT 41 sessions no inflows; Moonbeam closure
- [[entities/polkasharks]] — No new content this sweep

**Concepts touched:**
- [[concepts/nemotron]] — Nemotron 4 family structure; Nemotron 3.5 Decision mid-December shipment
- [[concepts/nemoclaw]] — Nemotron 4 compatibility; OpenShell guardrails; alpha status
- [[concepts/openclaw]] — Dec 1/7/8 releases; Microsoft Autopilot integration; WebSocket RCE vulnerability
- [[concepts/plurality]] — Tang Nikkei commentary; Mila keynote; Plurality Institute voter tool
- [[concepts/hermes-agent-framework]] — Implicitly touched by NemoClaw/Nemotron 4 runtime update

**Synthesis pages to watch for update:**
- [[synthesis/open-weight-llm-agent-stack-six-region]] — Nemotron 4 Super throughput claim and Decision model add new data points to the NVIDIA open-weight tier
- [[synthesis/agent-runtime-orchestration-six-region]] — OpenClaw WebSocket RCE + Microsoft Autopilot integration add to the US-dominant runtime sub-layer
- [[synthesis/digital-democracy-user-owned-social-six-region]] — Tang's "peak polarization" framing and UC Berkeley center add to the Asia row
- [[synthesis/polkadot-interoperability-defi-coretime-app-layer]] — Moonbeam parachain closure is a falsifier-candidate for the coretime-market-utilization thesis
