---
type: concept
tags: [payments, ai-agents, protocols, agentic-commerce, x402, mpp, acp, ap2, l402, stablecoin, stripe, openai, google, mastercard, visa]
---

# Agentic Payment Protocols — Comprehensive Comparison

## Overview

Between 2025–2026, six major protocol standards emerged around the question of "how AI agents pay autonomously," forming a layered ecosystem. They are not purely competing — they are complementary pieces covering different layers (orchestration layer, authorization/consent layer, settlement layer, process layer).

> **The 2026 inflection is *convergence*, not proliferation (拉高維度, added 2026-09-16).** Through 2025 the story was five rival standards multiplying. Through 2026 the market began *coalescing* around two integrating layers that sit *above* the individual rails: (1) **Google's Universal Commerce Protocol (UCP)** — a single open commerce-orchestration standard, launched 2026-01-11 at NRF, that AP2 now *plugs into* as its consent layer (UCP orchestrates the purchase lifecycle; AP2 signs the transaction) and that the big-box retail floor (Walmart / Target / Home Depot / Best Buy / Macy's) endorsed at once; and (2) **Visa Intelligent Commerce Connect** — a *protocol-agnostic on-ramp* (2026-04) that accepts TAP + MPP + ACP + UCP through one integration. The competitive question is shifting from "which of the five protocols wins?" to "who owns the aggregation/interoperability layer that makes the protocol choice invisible to the merchant?" — the same commoditize-the-rail-own-the-layer logic the [[synthesis/agent-runtime-orchestration-six-region|agent-runtime map]] identifies one stack down.

## Six Protocols at a Glance

| Protocol | Originator | Release Date | Positioning | Payment Method |
|---|---|---|---|---|
| **UCP** | Google + 20–60+ partners | 2026-01-11 (NRF) | **Commerce-orchestration / interoperability standard** (lifecycle: discovery → cart → checkout → fulfilment) | Payment-agnostic; PSP-integrated (Stripe/Adyen/PayPal/Google Pay) |
| **x402** | Coinbase | 2025-05 (V2: 2025-12) | HTTP-native stablecoin settlement | USDC + multi-chain ERC-20 |
| **ACP** | OpenAI + Stripe | 2025-09 | Merchant checkout process standard | Fiat (card/bank transfer) |
| **AP2** | Google + 60+ partners | 2025-09-17 | Authorization/consent trust framework (Mandate); now the **consent layer under UCP** | Payment-agnostic (fiat + crypto) |
| **MPP** | Stripe + Tempo | 2026-03-18 | Session-based continuous micropayments | Stablecoin + fiat + BTC |
| **L402** | Lightning Labs | 2020 (AI tools 2026-02) | Bitcoin Lightning HTTP micropayments | BTC (Lightning) |

> **Aggregation layer (not a protocol, but the layer above them):** **Visa Intelligent Commerce Connect** (2026-04) — a network-, protocol-, and token-vault-agnostic *on-ramp* accepting **TAP, MPP, ACP, and UCP** through a single Visa Acceptance Platform integration; in pilot with Aldar/AWS/Diddo/Highnote/Mesh/Payabli/Sumvin. See [[entities/visa]].

## Protocol Details

### 1. x402 Protocol

Core mechanism: HTTP 402 status code triggers on-chain USDC payment, < 2 second settlement, ~$0.0001 per-transaction fee.

**V2 (2025-12-11) major upgrade:**
- Migrated from body-based to **header-based** data transfer
- Introduced **Session support**: after initial payment, subsequent requests skip repeated handshakes, supporting subscription patterns
- Supports **any ERC-20 token** (via Uniswap Permit2 + Coinbase Gas Sponsorship)
- CAIP standard alignment (chain/asset identifier standardization)
- Modular SDK: developers can add chains/assets/payment schemes as plugins
- 6-month cumulative total: **over 100 million payments**, 600+ developer Telegram community

**Supported chains (V2)**: Base, Solana, other L2s, **XRP Ledger** (via [[entities/ripple|Ripple]], 2026-07), Stellar; traditional rails (ACH / SEPA / card) via facilitator. Settlement tokens: USDC-primary, **+ RLUSD + XRP** since Ripple's Premier membership.

**Governance (2026-07-14)**: the [Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications) announced the **operational launch** of the x402 Foundation; **40 organisations** joined since the April intent. Premier members now include [[entities/ripple|Ripple]], Stellar Development Foundation, Monad Foundation and MoonPay alongside Coinbase / Circle / Stripe / Visa / Mastercard / Google / AWS. The spec explicitly spans **cards → stablecoins**, no longer crypto-only.

**Ecosystem position**: Stripe supports both MPP and x402; AP2 lists x402 as the official crypto extension.

See [[concepts/x402-protocol]] for details.

---

### 6. UCP — Universal Commerce Protocol *(the 2026 orchestration/interoperability layer)*

**Originator**: Google, announced **2026-01-11 at NRF** (the National Retail Federation "Big Show"). Site: [ucp.dev](http://ucp.dev/).

**What it is**: an **open commerce-orchestration standard** — not a settlement rail but the layer that lets AI shopping agents, merchants, PSPs, and credential providers interoperate across the *whole* purchase lifecycle (discovery → cart → checkout → payment → fulfilment) **without bespoke per-platform integrations**. It is Google's structural successor to the narrower [AP2 consent framework]: **UCP orchestrates the purchase lifecycle while AP2 is the specialized layer that authorizes and signs the transaction** — they compose rather than compete. UCP integrates via **REST APIs, Agent2Agent (A2A), and MCP**, and works with existing PSPs (Stripe, Adyen, PayPal, Google Pay).

**Governance — the tell that this is meant as the neutral standard:** a **Payments Technical Council (Payments TC)** whose inaugural members span the rail *and* the super-app camps — **Adyen, Ant International, Coinbase, Global Payments, Google, Shopify, Stripe**. [[entities/ant-group-alipay|Ant International]] sitting on a US-led open-commerce council is the concrete instance of the "domestic-closed / cross-border-open" logic in [[synthesis/agentic-payments-six-region]] — the first agentic-commerce standards body where a Chinese payment giant co-governs alongside Coinbase and Stripe.

**Backing (the retail-floor signal):** co-developed with **Shopify, Etsy, Wayfair, Target, and Walmart**; endorsed by 20+→60+ partners including **Mastercard, Visa, American Express, Best Buy, Flipkart, Macy's, The Home Depot, Zalando, PayPal**. The presence of the physical big-box floor (Walmart/Target/Home Depot/Best Buy) is what distinguishes UCP from the crypto/fintech-led protocols — it is the standard the *incumbent retail economy* is lining up behind. [[entities/mastercard]] additionally aligned its **Verifiable Intent** framework (donated to FIDO) as UCP's accountability layer.

**Positioning**: the orchestration/interoperability tier *above* the settlement protocols. A full agentic purchase increasingly looks like **UCP (orchestrate) → AP2 (consent/sign) → x402 | ACP | MPP | card rail (settle)** — UCP is the layer that makes the settlement-protocol choice a swappable back-end. This is why it is the strongest single 2026 evidence for the "proliferation → convergence" reframing above.

---

### 2. ACP — Agentic Commerce Protocol

**Originator**: OpenAI + Stripe jointly maintained, Apache 2.0 license

**Core design**: Defines the interaction model for AI agents and merchants to complete purchases. Four RESTful endpoints:
1. `Create Checkout` — create checkout session
2. `Update Checkout` — update cart/options
3. `Complete Checkout` — complete payment
4. `Cancel Checkout` — cancel order

**Version history**:
| Version | Date | Major Additions |
|---|---|---|
| Initial | 2025-09-29 | Base specification |
| V2 | 2025-12-12 | Fulfillment enhancements |
| V3 | 2026-01-16 | Capability negotiation |
| V4 | 2026-01-30 | Extension mechanisms, discounts, Payment Handlers |

**Real-world deployment**: ChatGPT built-in Instant Checkout (live 2026-02), Etsy products purchasable directly within ChatGPT, Shopify's millions of merchants progressively onboarding.

**Positioning**: Fiat-first, targeting consumer e-commerce agents; complements x402 (x402 is for account-free M2M scenarios; ACP is for account-based consumer scenarios).

---

### 3. AP2 — Agent Payments Protocol

**Originator**: Google, 60+ partners (including Coinbase, PayPal, Mastercard, Adyen, Etsy, Salesforce, etc.)

**Release date**: 2025-09-17

**Core mechanism: Mandates**

AP2 uses cryptographically signed "Mandates" as the core trust primitive, addressing three problems:
- **Authorization**: How much payment authority does the user grant to the agent?
- **Authenticity**: Does the agent request genuinely reflect user intent?
- **Accountability**: Who is responsible when disputes arise?

**Two shopping modes**:
1. **Real-time** (user present): Intent Mandate → agent presents cart → user signs Cart Mandate
2. **Delegated** (user absent): User pre-signs Intent Mandate (with rules) → agent auto-generates Cart Mandate for execution

**Technical standards**: Built on A2A Protocol + MCP; uses Verifiable Credentials (VC) + selective disclosure; aligned with FIDO Alliance.

**x402 Extension**: AP2 officially lists x402 as the standard extension for crypto payments, co-developed with Coinbase / Ethereum Foundation / MetaMask.

**Positioning**: Authorization framework, payment-agnostic (supports both fiat + crypto); suitable for enterprise multi-agent scenarios requiring complete audit trails.

---

### 4. MPP — Machine Payments Protocol

**Originator**: Stripe + Tempo (Stripe-invested crypto payment startup, co-invested by Paradigm)

**Release date**: 2026-03-18 (Tempo mainnet simultaneous launch)

**Core innovation: Session pre-authorization + continuous micropayment streaming**

MPP also revives HTTP 402 like x402, but adds a **Session** layer:
- Client pre-authorizes a spending limit once
- Subsequent requests stream continuous micropayments within the session without per-transaction on-chain confirmation
- Significantly reduces latency and gas costs

**Supported payment methods**:
- Stablecoin (Tempo chain)
- Fiat (Stripe card/bank)
- Bitcoin Lightning (Lightspark extension)
- Visa card network (via Visa partnership, supports trusted agent card payments)

**100+ services integrated at mainnet launch**: Browserbase, PostalForm, Prospect Butcher Co., Parallel Web Systems, etc.

**Positioning**: Optimized for continuous micropayments; suitable for AI agent long-duration workflows (e.g., continuous data subscriptions, streaming compute billing).

---

### 5. L402 — Lightning HTTP 402

**Originator**: Lightning Labs

**Initial release**: 2020 (based on Macaroon authentication tokens + Lightning Network)

**AI agent tools**: Open-sourced AI agent toolkit (7 composable skill modules) on 2026-02-11

**Core mechanism**: HTTP 402 + Lightning invoice; payment receipt serves as API access credential (no account required)

**Advantages**:
- Years of production maturity (5 years ahead of x402)
- Lightning Network scale (2025: ~100 million estimated wallet users, 8 million transactions/month)
- Bitcoin-native, no stablecoin regulatory risk

**Limitations**:
- Bitcoin only, no chain-agnostic flexibility
- LN liquidity management complexity higher than L1/stablecoin model

**2026 extension**: Lightspark integrates L402 into MPP, allowing MPP to also support Bitcoin payment paths.

---

## Traditional Payment Giants' Agentic Strategies

### Stripe
Dual-track approach:
- **MPP**: co-author, targeting stablecoin + continuous micropayments
- **ACP**: co-author, targeting traditional fiat e-commerce checkout
- **Agentic Commerce Suite**: all-in-one solution (SPT + fraud protection + ACP integration)
- Also announced x402 support

### PayPal
- **Agent Ready** (early 2026): allows existing millions of merchants to accept agent payments without development
- **Store Sync**: sync product data to AI channels (ChatGPT, Perplexity, etc.)
- Integrates with ChatGPT, Perplexity, Google UCP
- Partners with Mastercard Agent Pay

### Visa — Intelligent Commerce + TAP
- **Visa Intelligent Commerce (VIC)**: launched 2025, 100+ ecosystem partners, 30+ in sandbox development
- **Trusted Agent Protocol (TAP)**: released 2025-10-14; RFC 9421 signed HTTP messages; replay attack protection (timestamp + nonce); co-developed with Cloudflare
- Completed "hundreds" of controlled real agent transactions
- Prediction: before the 2026 holiday shopping season, millions of consumers will use agents to complete purchases

See [[entities/visa]] for details.

### Mastercard — Agent Pay + Verifiable Intent
- **Agent Pay** (2025-04): Agentic Token + Verifiable Intent dual pillars
- **Agentic Token**: each AI agent (ChatGPT / Gemini / Perplexity) receives an independent token with configurable category/amount/time restrictions; Citi + US Bank as first issuers
- **Verifiable Intent**: open standard co-developed with Google AP2; based on SD-JWT + FIDO + EMVCo + W3C; creates an immutable three-way record of "user identity × instruction × transaction result"
- Q4 2025: first agentic transaction completed on the network (confirmed by CEO Michael Miebach)

See [[entities/mastercard]] for details.

---

## Beyond the Five Western Protocols — Regional Architecture Families

The five protocols above are all US-originated and assume an **open, permissionless HTTP web** as the substrate. That assumption does not hold globally. Two other architecture families carry large or fast-growing real volume and are invisible if you only read the x402/ACP/AP2/MPP/L402 layer. Full regional map in [[synthesis/agentic-payments-six-region]].

### Closed super-app AI checkout — China (largest real volume)

- **[[entities/ant-group-alipay|Alipay AI Pay]]** (Ant Group) was the **first AI-native payment product globally to reach 100M users** (2026-02-23) and processed **120M transactions in one week** (Feb 5–11 2026) — orders of magnitude above x402's ~131K/day; **~300M cumulative transactions** by May 2026 ([Business Wire](https://www.businesswire.com/news/home/20260213770962/en/)).
- **Agentic Commerce Trust Protocol** (Jan 2026) with Alibaba's Qwen App + Taobao Instant Commerce; **AI Wallet + Token Pay** infrastructure launched 2026-05-26 (Token Pay = B2B for AI model providers, "token" = API credits not blockchain; partners MiniMax/Stepfun).
- **But the cross-border arm is going open**: Ant International **open-sourced** the **Agentic Mobile Protocol (AMP)** (2026-04-27) with a Know-Your-Agent (KYA) framework and A2A settlement down to **$0.000001** — closed where Ant owns the graph (domestic Alipay), open where it must interoperate (cross-border). See [[entities/ant-group-alipay]].
- Architecturally the opposite of x402 *domestically*: a closed 1B-user graph, no open HTTP spec, no x402-Foundation membership. Wins on installed customers, not on openness.

### Bank-led sovereign stablecoins — Japan / Korea / Europe / Taiwan

- **Japan**: **JPYC** — first FSA-approved yen stablecoin (Oct 2025), explicitly building M2M AI-agent use cases on Ethereum/Polygon; LDP national AI+blockchain finance strategy (May 2026).
- **Korea**: won-stablecoin race — KakaoBank wallet (May 2026), Naver/Dunamu Giwachain, 8-bank consortium; **KakaoPay is an x402 Foundation member** (hedging into the open layer). **Legislative acceleration (July 2026):** on 2026-07-20 the ruling Democratic Party + FSC agreed to fast-track the **Framework Act on Digital Assets** (Phase 2, which legalises won stablecoins) with National Assembly subcommittee reviews **twice a month**, targeting **September 2026**; on 2026-07-29 the FSC moved to consolidate ~10 separate crypto/stablecoin bills into a single **Digital Asset Basic Act** ([Crypto Times, 2026-07-20](https://www.cryptotimes.io/2026/07/20/south-korea-targets-september-for-won-stablecoin-bill-vows-fortnightly-reviews/); [Crypto Times, 2026-07-29](https://www.cryptotimes.io/2026/07/29/south-korea-fsc-moves-to-merge-crypto-bills-set-stablecoin-rules/)). **Update (2026-09):** the ruling Democratic Party has now *finalized* its **"Digital Asset Basic Law"** draft, which sets a **minimum issuer capital of 5 billion won (~US$3.5M)** for value-linked digital assets; the government/ruling-party unified bill is expected to "take shape during the September regular session," introduced as member-sponsored legislation (one tracker slips this to October) ([PANews](https://www.panewslab.com/en/articles/3256a8e1-a8b0-4331-9675-0d0b566c2bbc); [BigGo Finance, Aug 2026](https://finance.biggo.com/news/c3a7a361-39db-4cfd-b392-86e559eefd95)). **Update (2026-12-23):** the FSC's unified **government bill** was unveiled late-Nov 2026 as a **BoK↔FSC compromise** (won stablecoins issued *initially* by bank-majority consortia with ≥5B-won own-capital; non-bank shareholder composition deferred to an enforcement decree), and the Political Affairs Committee held its **first public hearing on 2026-12-03** — where the contested knob shifted to a proposed **20% (→34% exception) cap on virtual-asset-*exchange* major shareholders**; no committee vote, additional hearings requested, carryover into 2027 the base case. The hard "51% rule" is thus partly overtaken — see the canonical [[synthesis/agentic-payments-six-region|Korea row]].
- **Europe**: EURC under MiCA (ClearBank approval Apr 2026); digital euro; "digital dollarization" anxiety. First live EU AI-agent payment = Mastercard + Santander + PayOS (Mar 2026).
- **Taiwan**: NT$ stablecoin H2 2026 earliest; cautious; no agentic-commerce rail presence.

### Regulatory layer per region (decides which rail is even legal)

| Region | Stablecoin/agent regime | Status |
|---|---|---|
| US | **GENIUS Act** (enacted 2025-07-18; 1:1 reserves; not a security/commodity) | live, OCC/FDIC rulemaking 2025–26 |
| EU | **MiCA** + PSD2/PSD3 + EU AI Act | **Fully enforced 2026-07-01** — grandfathering closed; only ~244 CASPs authorised EEA-wide (~83% of prior registrants unlicensed); fines up to **12.5% of global turnover** |
| Japan | FSA stablecoin framework | JPYC live Oct 2025 |
| Korea | **Framework Act on Digital Assets** (Phase 2) + consolidated **Digital Asset Basic Act** | Government bill unveiled late-Nov 2026 (BoK↔FSC compromise — bank-majority consortia issue first, **5B-won (~$3.5M) min capital**, non-bank shareholder split to enforcement decree); **first public hearing 2026-12-03** (contested knob now the 20%/34% exchange-ownership cap); not yet voted — carryover into 2027 likely |
| China | PBoC/Ant supervision; e-CNY separate | operating inside existing regime |
| Taiwan | VASP Act → FSC stablecoin rules | H2 2026 earliest |

> **MiCA's EMT bar handed a US issuer the euro rail (2026-07).** MiCA classifies a single-fiat-pegged stablecoin as an **e-money token (EMT)**, offer-able to EU retail only with a separate EMT authorisation. As of July 2026 **USDC and Circle's euro-pegged EURC are the only stablecoins in ESMA's EMT register** — so a US issuer (Circle) dominates the euro-stablecoin market (**EURC ~41% share, up from ~17% a year earlier**; 8 MiCA-compliant euro stablecoins, total cap **+128% YoY to ~$673.9M**). Even [[entities/ripple|Ripple]], which won a **full MiCA CASP license** (Luxembourg CSSF, 2026-07-06) covering all 30 EEA markets, still cannot passport **RLUSD** to EU retail — RLUSD is not yet in the EMT register. The "digital dollarization" fear the [[synthesis/agentic-payments-six-region|Europe row]] flagged has materialised: **USDT was forced off EU platforms**, leaving **USDC the sole authorised dollar stablecoin** for European users ([Genfinity](https://genfinity.io/2026/07/08/mica-enforcement-ripple-casp-license-europe-stablecoin/); [Ripple press](https://ripple.com/ripple-press/ripple-receives-full-eu-mica-casp-license/)).

> **Precision correction (2026-07-30):** earlier notes here called this an *"EU MiCA stablecoin rewrite in July 2026."* That overstated the stage. What actually happened: the European Commission opened a **formal consultation on 2026-05-20 (closing 2026-09-30)** on whether to extend MiCA to non-EU stablecoin issuers (via an equivalence regime), tokenised securities, DeFi, staking, and prediction markets; the mandated MiCA review report is due to Parliament/Council **by 2027-06-30**, and any legislative rewrite is expected **in 2027, not 2026** ([Coindesk, 2026-06-30](https://www.coindesk.com/policy/2026/06/30/europe-is-rewriting-its-landmark-crypto-rulebook-mica-as-hard-july-1-deadline-passes)). The July-1 2026 CASP-licensing deadline (grandfathering closed) is real and enforced; the *rewrite* is a review-in-progress, not enacted law.

## Protocol Layer Analysis

```
[Orchestration / Interop Layer]   UCP (Google) — discovery→cart→checkout→fulfilment
                                   ↕  (Visa Intelligent Commerce Connect = protocol-agnostic on-ramp: TAP|MPP|ACP|UCP)
[User Authorization / Consent]    AP2 (Mandates)  ←→  Mastercard Verifiable Intent (→ FIDO)
                                   ↓
[Identity Layer]    Mastercard Agentic Token / Visa TAP / PayPal Agent Ready
                                   ↓
[Settlement Layer]    x402 (crypto) | ACP+MPP (fiat) | L402 (BTC)
```

## Positioning Comparison with x402

| | UCP | x402 | ACP | AP2 | MPP | L402 |
|---|---|---|---|---|---|---|
| Layer | Orchestration/interop | Settlement | Checkout | Consent | Settlement | Settlement |
| Account-free M2M | N/A | ✅ | ❌ | N/A | ✅ | ✅ |
| Fiat payment | ✅ (PSP-routed) | Via facilitator | ✅ | ✅ | ✅ | ❌ |
| Crypto-native | Payment-agnostic | ✅ | ❌ | Extension | ✅ | BTC only |
| Subscription/Session | N/A | ✅ since V2 | ✅ | N/A | ✅ Core | ❌ |
| Open governance | Payments Technical Council | x402 Foundation (now under **Linux Foundation**) | Apache 2.0 | Open | Stripe+Tempo | Lightning Labs |
| Maturity (2026) | New (NRF 2026-01) | Medium | Early | Early | Just launched | Most mature |

## Related Pages

- [[synthesis/agentic-payments-six-region]] — six-region map (台美日韓中國歐洲), regional architecture families, protocol-convergence dimension, 100-year micropayment thesis
- [[concepts/x402-protocol]] — x402 detailed specifications and V2 upgrade
- [[synthesis/agent-runtime-orchestration-six-region]] — the "commoditize-the-rail, own-the-layer" pattern one stack down (agent runtime/orchestration)
- [[concepts/agentic-payments]] — AI agent autonomous payment framework
- [[entities/coinbase]] — x402 originator
- [[entities/ripple]] — x402 Foundation Premier Member (XRP/RLUSD rail) + full MiCA CASP; bridges the US-rail and EU-regulatory layers
- [[entities/stripe]] — MPP + ACP co-originator
- [[entities/visa]] — Intelligent Commerce + TAP
- [[entities/mastercard]] — Agent Pay + Verifiable Intent
- [[entities/ant-group-alipay]] — China's closed-super-app architecture family (largest real volume) + Ant International's open AMP
- [[sources/x402-protocol-coinbase-2025]] — x402 detailed source material
