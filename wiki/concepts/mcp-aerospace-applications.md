---
type: concept
tags: [mcp, aerospace, satellite-netops, llm-agents, tool-protocol, spacesharks, hermes, nemoclaw, openclaw, astrodynamics, ground-station]
---

# MCP in Aerospace — Model Context Protocol Applied to Satellite and Space Operations

## What MCP is (one-paragraph refresher)

The Model Context Protocol (MCP) is an open standard (Anthropic-initiated, November 2024; latest spec **2026-07-28** <!-- fact-refresh 2026-10-01: prior "latest spec 2025-11-25" was ~8 months stale; the 2026-07-28 spec is the current release per blog.modelcontextprotocol.io/posts/2026-07-28 -->; contributed on **2025-12-09** to the **Agentic AI Foundation (AAIF)** — a directed fund under the **Linux Foundation** co-founded by Anthropic, Block, and OpenAI, anchored by three founding project contributions: MCP (Anthropic), goose (Block), and AGENTS.md (OpenAI), and grown to **170+ member organizations within ~4 months**; MCP is its most-adopted project at ~**110M monthly package downloads**) for connecting LLM agents to external tools and data sources over a uniform JSON-RPC-style transport.

> **MCP spec milestone (verified 2026-10-01 against the primary source).** The **2026-07-28 specification** (blog.modelcontextprotocol.io) is a landmark release that **re-architects MCP from a bidirectional *stateful* protocol into a request/response *stateless* core** — the `initialize`/`initialized` handshake and session identifiers are gone, so requests can land on any server instance behind an ordinary HTTP load balancer. Companion changes: **Multi Round-Trip Requests (MRTR)** (mid-call user confirmations without held-open streams), **header-based routing** (`Mcp-Method`/`Mcp-Name` for gateway metering), **cacheable list results** (`ttlMs`/`cacheScope`), and **authorization hardening** (RFC 9207 issuer validation + a shift from Dynamic Client Registration toward Client ID Metadata Documents). **Most relevant to this corpus: the new `io.modelcontextprotocol/tasks` extension — contributed by AWS — standardizes *reliable, long-running* agent operations with poll-based tasks.** That is the exact "long agents that run, persist, and perform" shape the [[sources/nvidia-agent-challenge-2026|NVIDIA Agent Challenge]] rewards and the [[synthesis/agent-runtime-orchestration-six-region|runtime-layer thesis]] centers on — the tool-protocol layer itself now has a first-class primitive for the always-on agent, not just the one-shot tool call. An MCP *server* exposes a set of typed tool descriptions; an MCP *client* (Claude, OpenClaw, Cursor, VS Code Copilot, etc.) discovers those tools and invokes them via natural-language reasoning. The key property is **model-agnostic tool inventory**: the same tool set can be driven by any MCP-compatible LLM without re-writing client code. MCP is used inside [[concepts/openclaw]] as its primary tool-connectivity layer, and [[concepts/hermes-agent-framework]] supports MCP-compatible endpoints. [[concepts/nemoclaw]] enforces L7 policy over outbound calls the sandboxed agent makes, which is architecturally complementary to MCP (NemoClaw polices egress; MCP standardises the tool-call shape). For a protocol-layer contrast, see [[concepts/agentic-payments]] — x402/ACP/AP2 operate at the *payment* layer; MCP operates at the *tool-invocation* layer. These are orthogonal and can compose.

**Governance maturity (verified 2026-07-07):** technical control sits with an **individual-based Steering Group** (Maintainers → Core Maintainers → Lead Maintainers), with membership attached to the person, not the employer, and *no company-reserved seats* — the same neutral-stewardship model the Linux Foundation uses for other critical infrastructure. In 2026 the Technical Steering Committee approved a formal **project-lifecycle policy (Growth / Impact / Emeritus)**, opening the foundation to external projects for the first time, and the MCP Dev Summit North America 2026 framed MCP as having crossed into "enterprise infrastructure." **AAIF membership refresh (2026-09-11):** the foundation passed **170+ member orgs within ~4 months of its 2025-12-09 formation** (top tier: Anthropic, OpenAI, Block, Amazon, Bloomberg, Cloudflare, Google, Microsoft) and MCP downloads reached ~**110M/month** — i.e. the neutral-stewardship bet has *strengthened*, not stalled, since the 07-07 check. For an aerospace tool owner this matters: publishing a SPICE/STK/Space-Track MCP server is now a bet on a **vendor-neutral, foundation-governed** standard rather than a single company's API — the durability argument for building the tool layer once.

> **AAIF first-anniversary scale-up (verified 2026-11-22 — the biggest governance move since formation).** The foundation that launched 2025-12-09 with **three** projects (MCP, goose, AGENTS.md) and <40 members had, by its first anniversary, grown to **10 hosted projects and 300+ member organizations** (Linux Foundation newsletter, 2026-11-18: "surpasses 300 members in its first year"; ~190 orgs at the 2026-05 LF checkpoint → 300+ by Nov). On **2026-10-22** (at AGNTCon + MCPCon North America) the LF announced **four new projects at once — [[concepts/agent-skills-standard|Agent Skills]] (Anthropic), Open Responses (OpenAI), OpenEnv (Hugging Face), and [[concepts/opensandbox|OpenSandbox]] (Alibaba)**. The significance for the [[synthesis/agent-runtime-orchestration-six-region|runtime-layer map]] is structural, not numeric: AAIF's neutral-foundation umbrella **no longer covers only the interop *protocols* (MCP/A2A) — it now reaches the *skill-store* sub-layer (Agent Skills, an open format for giving agents capabilities/domain expertise) and the *sandbox* sub-layer (OpenSandbox, a general-purpose sandbox-API platform)** — the two sub-layers the runtime synthesis had flagged as having *no* neutral-foundation analog. Note also **Alibaba contributing OpenSandbox to a US-anchored neutral foundation** — a partial counter-example to the "China open-source = pure model-funnel" read (the sandbox is model/cloud-decoupled; it ran Apache-2.0 since 2026-03). Sources: Linux Foundation press (2026-10-22 four-new-projects release; 2026-11-18 newsletter), corroborated across ≥2 independent trackers.

> **AAIF governance refresh (verified 2026-12-14 — full roster + resolved membership ladder).** The "300+ members" figure resolves to a precise LF-primary quarterly ladder: **~40 (2025-12-09 formation) → 146 (Feb 2026) → 190 (2026-05-18, +43) → 247 (2026-08-13, +57) → 305 (2026-10-22, "Surpasses 300 Members in Less Than One Year," +58)**. So the authoritative figure is **305 member organizations as of the 2026-10-22 release**; the eight **Platinum** governing-board seats are AWS, Anthropic, Block, Bloomberg, Cloudflare, Google, Microsoft, OpenAI. The **full 10-project roster** (prior refreshes named only 8): the three founding projects **MCP, goose, AGENTS.md** (2025-12-09); **[[concepts/agentgateway|agentgateway]]** (Solo.io, Apache-2.0, 4th hosted project 2026-06-04 — an AI-native gateway/proxy for MCP/A2A/LLM/HTTP/gRPC traffic); **A2A** (2026-08-17); and the 2026-10-22 four — **[[concepts/agent-skills-standard|Agent Skills]], Open Responses, OpenEnv, [[concepts/opensandbox|OpenSandbox]]**. A tenth name, **"Agent Router,"** appears in one aaif.io roster-summary enumeration but was not independently corroborated this run (aaif.io + linuxfoundation.org egress-blocked) — recorded as probable-pending. The on-thesis point for the [[synthesis/agent-runtime-orchestration-six-region|runtime map]]: with agentgateway (gateway/egress) now added to MCP (tools) + A2A (inter-agent) + Agent Skills (skills) + OpenSandbox (sandbox), **every runtime sub-layer except per-user memory now has an AAIF-governed project**. Sources: LF press (formation 2025-12-09; +43 2026-05-18; +57 2026-08-13; Surpasses-300 2026-10-22; agentgateway welcome 2026-06-04), corroborated across ≥2 trackers (securitybrief / hpcwire-AIwire / solo.io / diginomica / CSA-labs).

> **MCP spec-cadence refresh (verified 2026-12-14).** The **2026-07-28 spec is confirmed still the latest stable revision** as of late Nov 2026 (no newer release or RC). The project has since formalized a predictable release rhythm via **SEP-3398: a twice-yearly March/September cadence, with the next two revisions targeting 2027-03-30 and 2027-09-28** — i.e. an aerospace tool owner publishing a SPICE/STK/Space-Track MCP server now has a *published roadmap clock* to plan against, not ad-hoc releases. The 07-28 release also **deprecated** Roots, Sampling and Logging and reclassified the HTTP+SSE transport as deprecated; its three stable extensions are OAuth Client Credentials, Enterprise-Managed Authorization, and MCP Apps (the AWS-contributed `io.modelcontextprotocol/tasks` long-running-operations extension remains the one most relevant to the always-on-agent thesis above). Sources: blog.modelcontextprotocol.io/posts/2026-07-28 + modelcontextprotocol.io/specification/latest/changelog + The Register (2026-07-29), via search-index summary (direct fetch egress-blocked).

**A2A folded *into* AAIF (2026-10-01 update; date corrected 2026-12-14).** The sibling interop standard **Agent2Agent (A2A)** — *horizontal* agent↔agent coordination, where MCP is *vertical* agent↔tool — **joined the AAIF as a "Growth Stage" project, announced 2026-08-17** <!-- 2026-12-14: corrected 2026-08-27→2026-08-17 to match the hub (Axios 2026-08-17 exclusive + Google Developers Blog, both primary); the prior "08-27" was a secondary-tracker date and had been fixed on the hub on 2026-11-22 but not propagated here --> (a2a-protocol.org, "A New Chapter for A2A"), under the lifecycle policy the TSC approved earlier in 2026. So the two complementary standards are **no longer merely "both under the Linux Foundation" — they now sit in the *same* foundation**, alongside goose and AGENTS.md. A2A has also advanced to **v1.2** (from v1.0 in April 2026), adding **signed agent cards** (cryptographic signatures for domain verification), with 150+ supporting orgs and native support in Google Cloud / AWS Bedrock AgentCore Runtime / Azure AI Foundry. For the aerospace owner: a stack that speaks MCP (tools) *and* A2A (inter-agent) is now betting on **one rival-co-governed foundation for both axes** — the strongest convergence signal yet that the interop layer is consolidating rather than fragmenting (the hub's [[synthesis/agent-runtime-orchestration-six-region|interop axis]] tracks the consequence).

## What MCP brings to aerospace specifically

Aerospace compute workflows involve dozens of domain-specific tools with bespoke APIs: SPICE (NASA/JPL), STK/Ansys, GMAT, FreeFlyer, SpacePy, Space-Track REST, TLE parsers, NOAA SWPC feeds, and ITU filing databases. Before MCP, an LLM agent had to hard-code or custom-wrap each one. MCP lets each tool owner publish a self-describing server once, and any MCP-capable agent — regardless of which underlying model it runs — can discover and invoke those tools at inference time.

Specific aerospace benefits:

1. **Tool inventory portability** — a mission planner switching from Claude 3 to Nemotron or Hermes gets the same STK/SPICE tool set without rewriting the integration layer.
2. **Standardized orbital computation** — SPICE kernels, Keplerian conversions, eclipse-window queries, delta-v calculations can all be exposed as named MCP tools with typed schemas.
3. **Ground station scheduling** — pass prediction, antenna pointing angles, Deep Space Network contact windows can be queried via MCP without operator shell scripting.
4. **Event chaining** — multiple astrodynamics tools can be chained in a single prompt (e.g., "convert epoch → compute transfer → find occultation window") without any application code.
5. **Audit-friendly** — MCP tool calls are structured JSON events, making them loggable for mission assurance purposes — complementary to [[concepts/nemoclaw]]'s audit-log policy enforcement.

## Verified public MCP-aerospace integrations (as of 2026-05-24)

The following integrations are **confirmed to exist** in public repositories or production endpoints. All are open-source and none are enterprise production deployments at named satellite operators.

### 1. IO Aerospace MCP Server

**Builder:** IO Aerospace Software Engineering (community open-source org)
**Repo:** `github.com/IO-Aerospace-software-engineering/mcp-server`
**Production instance:** `mcp.io-aerospace.org` (HTTP transport)
**License:** (not confirmed at ingest; org is open-source)
**First documented:** October 28, 2025

**What it does:** .NET-based MCP server wrapping `IO.Astrodynamics`, a modern wrapper around NASA/JPL's SPICE toolkit. Tools span five categories: (a) celestial mechanics and ephemeris, (b) orbital element / state-vector conversions, (c) event and constraint finding (eclipse windows, launch windows, distance constraints), (d) ground station positioning and pointing angles including DSN stations, (e) time-scale and unit conversions.

**Use cases documented:** AI-assisted mission planning with delta-v calculations; real-time satellite anomaly resolution and pass prediction; orbital mechanics education.

### 2. STK MCP Server (alti3/stk-mcp)

**Builder:** Altaher Emhemed (alti3), Aeronautical Engineering background
**Repo:** `github.com/alti3/stk-mcp` — 32 stars
**License:** MIT
**First documented:** October 28, 2025

**What it does:** Python-based MCP server bridging LLMs with Ansys STK (Systems Tool Kit), the industry-standard Digital Mission Engineering platform used by NASA, ESA, Boeing. Exposes three core tools (`setup_scenario`, `create_location`, `create_satellite`) plus resources for access interval computation, LLA ephemeris, and object listing. Supports STK Desktop (Windows) and STK Engine (Windows + Linux headless).

**Use cases documented:** AI-assisted constellation design from natural language; defense simulation multi-tool workflows; automated orbital trade studies (inclination optimization via iterative LLM iteration).

**Significance:** STK is the incumbent mission engineering tool for government/prime contractors. An MCP wrapper means any MCP-capable LLM can drive professional-grade orbital simulation without STK API expertise.

### 3. aerospace-mcp (cheesejaguar/aerospace-mcp)

**Builder:** cheesejaguar (pseudonymous community developer)
**Repo:** `github.com/cheesejaguar/aerospace-mcp` — 4 stars
**License:** MIT
**Latest release:** v0.0.2 (January 17, 2026)

**What it does:** Python/FastAPI MCP server with 44+ tools spanning aviation and space. Space/orbital subset includes: orbital element conversions, J2-perturbed orbit propagation (RK4), Hohmann transfer calculations, ground track computation, Lambert problem solving, rendezvous planning. Also covers atmospheric modeling, aerodynamic analysis, UAV energy optimization, rocket trajectory simulation. GPU-ready (NumPy/CuPy).

**Significance:** Broadest scope of the three space MCP servers; explicitly aviation + space combined; lowest star count suggests early/personal-project maturity level.

### 4. NASA MCP Server (ProgramComputer/NASA-MCP-server)

**Builder:** ProgramComputer (pseudonymous community developer)
**Repo:** `github.com/ProgramComputer/NASA-MCP-server` — 88 stars
**License:** ISC

**What it does:** MCP server exposing 20+ NASA public APIs including: APOD, DONKI (space weather), TLE data, Near Earth Objects, Mars Rover Photos, EONET (natural events), FIRMS, JPL Solar System Dynamics (SBDB, Close-Approach, Fireball, Scout), Earth Data (GIBS, CMR). Note: this covers NASA *data* APIs, not operational control interfaces.

**Significance:** Highest star count of the four; most NASA-data-fluent; DONKI integration covers solar weather events relevant to [[concepts/solar-cycle-25-leo-radiation]] and safe-mode triggering in [[synthesis/spacesharks-mission-desk-hackathon-plan]].

## What is NOT yet present in MCP-aerospace (as of 2026-05-24)

Based on the research at ingest, these aerospace MCP integrations were **not found**:

- No confirmed AWS Ground Station MCP server (AWS Ground Station exposes its own SDK/CLI; no MCP wrapper found in open repositories)
- No confirmed Azure Orbital MCP integration
- No Space-Track.org MCP server (Space-Track uses a REST API; no confirmed MCP wrapper found)
- No confirmed GMAT or FreeFlyer MCP server
- No enterprise/production deployment at a named satellite operator (Telesat, SES, Eutelsat, SpaceX, AWS, Azure) was found
- No academic paper treating MCP-in-aerospace as a research topic (all MCP-aerospace work is implementation-level, not peer-reviewed research)

The claim in [[sources/nvidia-agent-challenge-2026]] context that "academia has only just started advocating MCP in aerospace" is **approximately accurate** — there is no academic paper on MCP-in-aerospace at ingest time; all implementations are practitioner-built GitHub repos.

**Flown-agent datapoint (2026-09 update):** the first agentic system actually *flown in orbit*, NASA JPL's [[sources/navi-orbital-vlm-earth-obs-2026|NAVI-Orbital]] (Gemma 3 VLM on a Loft Orbital YAM-9, live 2026-04-16), is orchestrated by a **LangGraph graph-based state machine** coordinating detection + dialogue agents — **not MCP**. The near-simultaneous Europe milestone, Thales Alenia Space's [[sources/astrea-orbital-thermal-autonomy-2025|ASTREA]] (LLM-supervisor + RL on the ISS), is a bespoke asynchronous architecture, also not MCP. So as of 2026-09 the *proposal* literature ([[sources/developing-ai-agents-satellite-ops-2025]]) advocates MCP, but the *flown* systems do not yet use it — the tool-protocol layer for on-orbit agents is still pre-standardization, which keeps the "publish a Space-Track/SPICE MCP server" opening open rather than closed.

## The Spacesharks architectural angle

The owner's claim is:

> "既然學術界剛開始提倡在航太用 MCP（Model Context Protocol），你 Day 1 用 OpenClaw 鎖定白名單、Hermes 架設本地 KB 的做法，在架構上完全領先主流。"
> ("Since academia has only just started advocating MCP in aerospace, your Day 1 approach of using OpenClaw to lock down a whitelist and Hermes to set up a local KB is architecturally leading the mainstream.")

**Honest assessment (do not soften this before writing the README):**

The architectural pattern the owner built — NemoClaw sandbox + OpenClaw MCP whitelist + Hermes local KB — is **ahead of the four GitHub repos above** in one specific way: it combines sandboxed policy enforcement (NemoClaw) with tool-inventory whitelisting (OpenClaw MCP registry) with domain-specific knowledge retrieval (Hermes + wiki). None of the four public MCP-aerospace repos include sandboxing or policy enforcement; they are raw tool servers. That combination is the differentiation.

However, two important qualifications:

1. **The four public MCP-aerospace repos predate or are contemporaneous with the owner's setup.** IO Aerospace and STK-MCP both published in October 2025; aerospace-mcp released v0.0.2 in January 2026. The *tool* layer was not invented by the owner — the differentiation is the *security + KB* layer wrapping those tools.

2. **OpenClaw's MCP implementation is a client-side registry**, not itself an MCP server. The whitelisting the owner calls "OpenClaw whitelist" is NemoClaw's egress policy (declarative YAML, [[concepts/nemoclaw]]) controlling which MCP servers the agent is allowed to reach. This is accurate and architecturally sound, but calling it "OpenClaw whitelist" slightly conflates the layers. The correct framing: NemoClaw enforces policy over MCP tool calls; OpenClaw manages the MCP server registry.

3. **"Leading the mainstream" is defensible as a practitioner claim**, not as a researcher claim. There is no peer-reviewed paper combining MCP + aerospace + sandboxed policy enforcement. The owner's setup is a working implementation of a pattern that the community is converging on but has not yet synthesised into a single coherent stack.

**Recommended README framing:** "We combined a sandboxed MCP tool registry (NemoClaw + OpenClaw) with a domain-specific knowledge base (Hermes + wiki) for satellite lifecycle decision-making — a stack that no current open-source aerospace MCP project includes." This is accurate, specific, and avoids overclaiming "leading the mainstream."

## See also

- [[concepts/satellite-netops-agents]] — the broader NetOps agent landscape (SCNOC-Agentic etc.)
- [[concepts/hermes-agent-framework]] — the Hermes KB + agent runtime in the owner's stack; see §NVIDIA integration for how Hermes uses port 8642 as its MCP-compatible endpoint
- [[concepts/nemoclaw]] — the sandbox runtime that enforces policy over tool calls, including MCP egress
- [[concepts/openclaw]] — the agent that manages the MCP server registry and drives tool calls
- [[concepts/agentic-payments]] — protocol-layer contrast: x402/ACP/AP2 are at the payment layer, MCP is at the tool-invocation layer
- [[synthesis/spacesharks-mission-desk-hackathon-plan]] — the owner's entry using this stack for satellite lifecycle decisions
- [[concepts/nemoclaw-policy-presets]] — the YAML policy layer that whitelists which MCP servers the agent can reach
