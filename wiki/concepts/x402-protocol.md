---
type: concept
tags: [x402, http, payments, protocol, stablecoin, usdc, open-standard]
---

# x402 Protocol

## Definition

**x402** is an open, internet-native payment protocol released by [[entities/coinbase]] in May 2025, reviving the HTTP `402 Payment Required` status code to serve as a trigger mechanism for machine-to-machine (M2M) automated micropayments.

Core idea: **Any HTTP endpoint can require payment, and any HTTP client can pay automatically — with no human intervention required.**

## Technical Specifications

### Standard Exchange Flow

```http
→ GET /api/data
← 402 Payment Required
  X-Payment-Required: { amount: "0.01", currency: "USDC", network: "base", payTo: "0x..." }

→ GET /api/data
  X-Payment: <signed_payment_receipt>
← 200 OK
  { data: ... }
```

### Core Parameters

| Parameter | Description |
|---|---|
| `amount` | Required amount (typically $0.0001–$1) |
| `currency` | Payment currency (primarily USDC) |
| `network` | Chain (Base / Polygon / Solana / Stellar / Algorand) |
| `payTo` | Recipient address |
| `X-Payment` | Signed receipt header after payment is completed |

### Performance

- Settlement time: < 2 seconds
- Per-transaction fee: ~$0.0001 USD
- Coinbase CDP facilitator: first 1,000 transactions/month free

## V2 Upgrade (2025-12-11)

> ⚠️ **Update**: V1 technical details have been partially superseded by V2; see description below.

x402 V2 is a major version upgrade with core changes:

| Aspect | V1 | V2 |
|---|---|---|
| Data transfer | body-based | **header-based** |
| Session support | None | ✅ No repeated handshake after initial payment |
| Token support | Primarily USDC | **Any ERC-20** (Permit2 + Gas Sponsorship) |
| Standard alignment | Custom | CAIP chain/asset identifiers; IETF header conventions |
| SDK architecture | Monolithic | Modular plugins (extensible chains/assets/payment schemes) |
| Traditional payments | None | ACH / SEPA / card via facilitator |

**V2 Session support**: wallet-based identity; after the first payment establishes a session, subsequent requests skip repeated payment handshakes, supporting subscription models and long-running agent workflows. Coming soon: Sign-In-With-X (SIWx) header (based on CAIP-122).

**Adoption data (2025-12)**: 6-month cumulative total of **over 100 million payments**; 600+ developer Telegram community; SDK supports Node.js / Python / Go.

## Governance

In December 2025, Coinbase and Cloudflare announced the **x402 Foundation** to maintain the open specification and prevent the protocol from being monopolized by a single company.

> **Updated (2026)**: the Foundation was placed under **Linux Foundation** governance to keep the standard vendor-neutral. It was initially developed by **Coinbase, Cloudflare, and Stripe**, and its founding-intent membership already spans most regions of [[synthesis/agentic-payments-six-region]]: Adyen, AWS, American Express, Ampersend.ai, Base, Circle, Fiserv, Google, **KakaoPay**, Mastercard, Microsoft, Polygon Labs, PPRO, Shopify, Sierra, Solana Foundation, Stripe, thirdweb, and Visa ([Linux Foundation press, 2025](https://www.linuxfoundation.org/press/linux-foundation-is-launching-the-x402-foundation-and-welcoming-the-contribution-of-the-x402-protocol); [Decrypt](https://decrypt.co/363173/coinbase-linux-foundation-launch-x402-foundation)). China and Taiwan are the conspicuous absentees from the membership list.

> **Operational launch — 2026-07-14.** The Linux Foundation announced the **operational launch** of the x402 Foundation and Coinbase's completed contribution of the protocol; **40 organisations** joined in the ~3 months since the April intent-to-launch. **Premier members**: Adyen, AWS, American Express, Circle, Cloudflare, Coinbase, Fiserv, Google, Mastercard, **Monad Foundation, MoonPay, [[entities/ripple|Ripple]], Stellar Development Foundation**, Shopify, Solana Foundation, Stripe, Visa. The spec now spans **"traditional cards to stablecoins"** payment types, not crypto-only ([Linux Foundation press, 2026-07-14](https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications)). The two newest structurally-significant entrants are **[[entities/ripple|Ripple]]** (adds **XRP + RLUSD** settlement on the XRP Ledger) and the **Stellar Development Foundation** — both dilute the earlier "x402 = USDC-on-Base/Solana monoculture" read *at the governance layer*: x402 is consolidating into *the* neutral settlement standard rather than a single-issuer rail. **But the dilution is governance-only, not volume (corrected 2026-08):** USDC is still **≈99.99% of trailing-90-day agentic transfer volume**, with USDT essentially absent — the XRPL/Stellar settlement paths are <1% by both count and value (see the Adoption table below and [[synthesis/agentic-payments-six-region]]). Membership diversified; the actual settlement asset did not.

## Supported Ecosystem

- **Infrastructure**: Coinbase CDP, Cloudflare Workers, Vercel
- **Chains (V2)**: Base, Solana, any EVM L2 (via modular SDK); **XRP Ledger** (via [[entities/ripple|Ripple]], 2026-07), Stellar; Polygon / Algorand (V1 legacy)
- **Settlement tokens**: primarily USDC; **RLUSD + XRP** added with Ripple's Premier membership (2026-07-14) — first non-USDC-first major issuer on the rail
- **Traditional payments**: ACH / SEPA / card via facilitator (new in V2)
- **Integrations**: Google AP2 (x402 as official crypto extension), Stripe (supports both x402 + MPP), Visa TAP (card payment layer), AWS, Nous Research, World AgentKit (2026-03)

## Comparison with Existing Payment Methods

| Item | Traditional API Key | Stripe/Subscription | x402 |
|---|---|---|---|
| Account required | Yes | Yes | No |
| Manual setup | Yes | Yes | No |
| Granularity | Session/month | Monthly | Per request |
| Machine automation | Partial | No | Full |
| Settlement speed | T+1~T+3 | Instant (but intermediated) | < 2 second on-chain finality |
| Fee | 3% | 2.9%+$0.30 | ~$0.0001 |

## Adoption Status (updated 2026-12-01 — cross-chain tracker snapshot)

| Metric | Value | Notes |
|---|---|---|
| Cumulative transaction count (cross-chain) | **~196M** (2026-11-01, over **12 chains**, Fireblocks/agenteconomy.to); 182M (2026-09-03); ~169M mid-Aug; ~157.4M tracked (2026-07-19) | count keeps compounding — now spanning **12 chains** (up from 7), monthly volume holding **4–6M txns**, ~45% on Base ([Fireblocks "Agent Economy at a Glance", 2026-11-01](https://www.fireblocks.com/?p=32426); [Chainalysis via blockchain.news, 2026-09-03](https://blockchain.news/flashnews/x402-settlements-flat-41-6m-since-april); [Major Matters x402 tracker](https://majormatters.co/x402)) |
| **Settled value — the key print** | **~$42M cumulative (2026-11-01), FLAT since April; ≈$0.21/txn** (~$41.6M at 2026-09-03) | the count-vs-value split has *hardened into a plateau* — ~196M payments over 12 chains but essentially the same ~$42M settled as in April; rails scale, real settled demand does not ([Fireblocks, 2026-11-01](https://www.fireblocks.com/?p=32426); [Chainalysis via blockchain.news, 2026-09-03](https://blockchain.news/flashnews/x402-settlements-flat-41-6m-since-april)) |
| **Allium Q3-2026 *agent*-classified payments (new, 2026-11)** | **68.3M payments (doubled QoQ) but only $3.7M value (~$0.05 each)** | a *fourth* independent tracker; Allium's own "agentic" classification differs from x402-only trackers but points the same way as TRM — the genuinely-agentic slice is single-digit-$M even as counts double ([Allium](https://www.allium.so/blog/x402-explained-the-internet-native-payments-standard-for-apis-data-and-agent-commerce/) via [Fireblocks, 2026-11-01](https://www.fireblocks.com/?p=32426)) |
| **TRM Labs independent measurement (new, 2026-09-13) — "who's *actually* paying?"** | **$52.7M across 198.9M settlements** (Base/Solana/Polygon) → **$25.62M "likely commerce"** after filtering self-payments/bulk flows → **only 0.6–7.5% of that by value is from actual AI agents** | a *third* independent tracker (alongside Chainalysis + Major Matters) and the sharpest demand-reality check yet: **most x402 volume is not from AI agents at all** — it is scripts, self-payments and human-triggered flows. TRM notes the floor is conservative (a single-purpose agent repeating one price reads as a script), but the genuinely-agentic commercial slice is **single-digit $M** ([TRM Labs, 2026-09-13](https://www.trmlabs.com/trm-tech-blog/whos-actually-paying-measuring-ai-agent-payments-onchain); [PYMNTS](https://www.pymnts.com/?p=4193315); [Decrypt](https://decrypt.co/378103/ai-agents-spending-money-research)) |
| Cumulative on-chain settled volume | **~$41M** | tracker snapshot 2026-07-19; roughly consistent with the June "~$45–50M" (methodology/facilitator-set differs; treat as ~$40–50M conservative settled band) |
| Trailing-30-day activity (mid-July) | **~75M txns / ~$24M** | x402.org dashboard, mid-July 2026 — i.e. ~half of all-time txns occurred in one recent month, so growth is front-loaded, not evenly historical |
| **Busiest week of 2026 (week of 2026-08-17)** | **~8.7M transfers / only ~$367,950 value** | busiest onchain agent-to-agent week of the year, **>2× the prior week's 4.1M**; but peak-week *value* is trivial vs the 2025 peak week's **$10.017M** — count compounding, value shrinking per-txn ([Cryptonomist/Chainalysis, 2026-08-25](https://en.cryptonomist.ch/2026/08/25/agentic-stablecoin-payments-record/)) |
| **USDC share of agentic settlement volume** | **≈ 99%** (98.6% Cryptonomist / **99.6% TRM**; re-verified 2026-10 across 3 trackers) | **USDT essentially absent** despite being #1 stablecoin by market cap; nearly every agent-payment surface defaults to USDC for its Circle-attestation + US-banking compliance profile — the rail is *governance*-plural (Ripple/Stellar joined) but *settlement*-monocultural. Now triangulated across three independent trackers: Cryptonomist/Cryptobriefing (98.6%) + **TRM Labs 99.6% ($52.47M of $52.68M settled value)** ([Cryptonomist, 2026-08-25](https://en.cryptonomist.ch/2026/08/25/usdc-ai-payments-dominance/); [TRM Labs, 2026-09-13](https://www.trmlabs.com/trm-tech-blog/whos-actually-paying-measuring-ai-agent-payments-onchain)) |
| Base chain | **138.5M txns (Q3-2026)** / ~$35M+ value | up from 119M (June 2026); Chainalysis Q3-2026 report (Q3-2025 58.8k → Q3-2026 138.5M), **>87% of Base x402 payments <10¢** ([Chainalysis on X, Q3-2026](https://x.com/chainalysis/status/2110422443315614051); [Chainalysis, June 2026](https://www.chainalysis.com/blog/x402-agentic-payments-adoption/)) |
| Solana | 35M+ txns / $10M+ | since x402-on-Solana launch summer 2025 |
| **XRP Ledger** (via [[entities/ripple|Ripple]]) | **1,434,517** autonomous agent txns, **+127%** since the 2026-06-09 embed | as of 2026-07-22 ([Coinspeaker](https://www.coinspeaker.com/x402-protocol-xrpl-ai-agent-transactions-ripple/)) — <1% of cross-chain total; fast-growing minority path, not a Base challenger |
| Headline/notional volume | **"$600M+"** | facilitator-quoted/notional, not settled on-chain (see contradiction note) |
| **Value-share ≥ $1 vs count-share <10¢ (corrected 2026-11-09)** | **95% of *value transferred* comes from ≥$1 txns** (up from 49% early 2025) — BUT **>87% of txns *by count* are <10¢** (Chainalysis Q3-2026) | *the "95%" is a **value**-share, not a transaction-count share — the corpus previously mis-stated it as "95% of txns ≥ $1."* The two reconcile: a few larger txns carry most value, the vast count is sub-10¢ micropayments. Chainalysis's Q3 framing treats sub-cent settlement as the legitimate per-API-call **use case**, not wash to be squeezed out ([Chainalysis on X, Q3-2026](https://x.com/chainalysis/status/2110422443315614051); [Yahoo Finance, "Most Were Tiny"](https://finance.yahoo.com/markets/crypto/articles/ai-agents-made-138-million-201605888.html)) |
| Daily real transaction volume | ~$28,000 | CoinDesk 2026-03 baseline; ~131K txns/day, avg ~$0.20 |
| Single-day peak (Feb 2026) | 3.8M txns / ~$2M | burst activity, not sustained |
| Active agents | ~69,000 | late April 2026 |
| Developer community | 600+ | Telegram group |

**Named production deployments (April 2026):** Coinbase Agent.market, Stripe Machine Payments, CoinGecko paid endpoints, Circle Wallets reference workflow, Cloudflare Agents SDK.

> **Contradiction — now explained (updated 2026-06-21)**: the long-flagged conflict between the **"$600M cumulative volume"** headline and the **~$50M on-chain settled** figure is reconciled by Chainalysis's June-2026 breakdown: settled on-chain value across the two main chains is **Base ~$35M + Solana ~$10M ≈ $45M**, while the "$600M+" is a facilitator-quoted/notional aggregate. Treat **~$45–50M as the conservative settled number** and "$600M" as notional throughput. The discrepancy is therefore one of *definition*, not of bad data. Tracked in [[synthesis/agentic-payments-six-region]].

**Note (wash-trading, updated 2026-08)**: A CoinDesk (2026-03) investigation found ~half of observed x402 transactions were "gamified" (wash/testing) rather than genuine commercial demand. Chainalysis traced the specific mechanism: the Q4-2025 volume surge was driven largely by **PING**, a "pay-to-mint" meme experiment that required users to query a URL, receive an HTTP 402, and pay 1 USDC to mint tokens — turning x402 into a speculative game (PING alone processed 150,000+ txns in its first month; weekly volume spiked >10,000%). The **Chainalysis figure that 95% of *value transferred* now comes from ≥$1 payments (up from 49% in early 2025)** was an early quantitative sign that real usage was displacing test/wash traffic — but its **Q3-2026 report reframes the picture**: >87% of x402 payments *by count* are sub-10¢, and Chainalysis now treats that sub-cent tier as the legitimate per-API-call use case rather than wash to be squeezed out (*corrected 2026-11-09: the "95%" is a value-share, not a transaction-count share*). Absolute settled volume remains small versus China's [[entities/ant-group-alipay|Alipay AI Pay]] (~300M cumulative txns). **TRM Labs (2026-09-13) went further and asked whether even the "real" slice is *agentic*:** filtering self-payments, one-/two-payer bulk flows and sellers with <10 buyers out of $52.7M (198.9M settlements) leaves $25.62M of "likely commerce," of which **only 0.6–7.5% by value traces to actual AI agents** — i.e. the autonomy story is ahead of the data: the rails are overwhelmingly carrying scripts and human-triggered flows, not autonomous agents. Consistent with the 25-year micropayment-failure lineage analysed in [[synthesis/agentic-payments-six-region]].

## Limitations and Risks

- Real commercial demand is still being validated (2026/03 daily transaction volume only $28,000, partial wash trading)
- Holding large amounts of USDC requires wallet management infrastructure
- Agent wallet security (private key management) is a new challenge
- Regulatory uncertainty (stablecoin payment regulations)
- Intense competition: ACP / MPP / AP2 and other protocols compete for the same market, though with different positioning

## Related Pages

- [[synthesis/agentic-payments-six-region]] — six-region map, Linux-Foundation governance, $600M↔$50M contradiction, 100-year micropayment thesis
- [[concepts/agentic-payments]] — broader AI automated payment framework
- [[concepts/agentic-payment-protocols]] — full comparison of x402 vs ACP vs AP2 vs MPP vs L402
- [[sources/x402-protocol-coinbase-2025]] — detailed source material
- [[entities/coinbase]] — protocol originator
- [[entities/ripple]] — x402 Foundation Premier Member (2026-07-14); brings XRP + RLUSD settlement on the XRP Ledger
- [[entities/stripe]] — co-developer; supports x402 + MPP + ACP
- [[entities/visa]] — adds card payment layer to x402 via TAP
- [[entities/mastercard]] — x402 Foundation member; Agent Pay / Verifiable Intent
- [[entities/ant-group-alipay]] — China's Alipay AI Pay; the closed-super-app counterpart that x402 competes against on real volume
- [[concepts/xcm]] — Polkadot cross-chain messaging (related M2M automation domain)
