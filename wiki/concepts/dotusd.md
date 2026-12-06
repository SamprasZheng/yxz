---
type: concept
tags: [polkadot, stablecoin, dotusd, tokenomics, opengov, payments]
---

# dotUSD — Polkadot's Protocol-Native Stablecoin

**dotUSD** is Polkadot's **first protocol-native stablecoin**, governed by OpenGov rather than issued by a DeFi protocol. It went live on mainnet **~2026-10-08** via **OpenGov Referendum #1944** (~97.5% Aye, ≈4.3 M DOT in favour), and by late 2026 it had been elevated from a single monetary primitive into the centerpiece of a **DAO-ratified consumer-product strategy** (Ref #1954, 2026-11-11). This page is the canonical treatment; it was split out of [[concepts/dot-hard-cap]] on 2026-12-06 (拆分細化) once dotUSD grew into a distinct strategic primitive spanning both the Polkadot tokenomics cluster and the [[synthesis/agentic-payments-six-region|agentic-payments]] cluster.

> **Provenance / egress note.** All figures here are from cross-verified WebSearch summaries of primary/authoritative pages (Polkassembly/Subsquare referenda, Parity/Fellowship post-mortem, The Defiant / PANews / TokenPost / KuCoin coverage). Direct WebFetch to crypto/news/forum/governance domains (polkadot.subsquare.io, forum.polkadot.network, decrypt.co) returns DNS/ENOTFOUND at this env's proxy — flagged on each dated line. Owner may wish to allow `polkadot.subsquare.io` + `forum.polkadot.network` + `github.com` for primary reads.

## Two-phase architecture

| Phase | Design | Governance vehicle | Status (2026-12-06) |
|---|---|---|---|
| **Phase 1 — USDT-PSM** | USDT-collateralised **Peg-Stability-Module**: mint dotUSD 1:1 by depositing USDT; redeemable; initial supply cap | **Ref #1944** (~97.5% Aye, ≈4.3 M DOT; Root track) | ✅ **Live on mainnet ~2026-10-08** |
| **Phase 2 — DOT vaults** | DOT-collateral vaults + price oracles + stability pool + liquidation + redemption — the step that makes dotUSD *DOT-backed* rather than *USDT-backed* | implementation **gated on [[#the-ref-1942-dependency|Ref #1942]]** (system chains → runtime 2.5); dates/budgets to be submitted to OpenGov separately | ⚠️ **Still theoretical — no launch date** |

**Treasury funding (figure disputed across outlets):** most coverage cites **$2.5 M USDT (minting) + $2.5 M DOT (liquidity pool)** from Treasury; some report **$1.5 M + $1.5 M**, others frame it as a "$5 M backing" or "$3 M plan." Treat the exact split as **unconfirmed** pending the primary preimage. It is OpenGov-governed — issuance/redemption fees, caps, and approved reserve assets are DAO parameters.

### Distinct from HOLLAR and from pUSD

- **vs. [[concepts/hydration-omnipool|HOLLAR]]:** HOLLAR (Hydration, live 2025-09-22) is an over-collateralised crypto-*basket* stablecoin (DOT/ETH/BTC, Aave-GHO framework) issued by a **DeFi protocol**. dotUSD is **protocol-native, OpenGov-run**, and Phase-1 USDT-pegged. Two different primitives — Polkadot now has both.
- **vs. pUSD (the lineage):** dotUSD is the realised descendant of the long-debated DOT-backed **pUSD** proposals (Honzon/Acala-linked algorithmic versions of which OpenGov had earlier *rejected* over aUSD-collapse concerns). The community ultimately shipped a **USDT-PSM design first**, not an algorithmic DOT-only one — scarcity-narrative pragmatism over ideological decentralisation.

## The Ref #1954 DAO Strategy Mandate (added 2026-12-06)

On **2026-11-11**, DOT holders passed the **Polkadot Community Foundation (PCF) DAO Strategy Mandate (Referendum #1954)** with **~97.3% support** (≈9.65 M weighted DOT Aye vs ~269 k Nay). This is the single most material dotUSD development since launch: it reframes dotUSD from a monetary footnote into the **lead primitive of a consumer-product pivot**.

- **What it mandates:** a strategic shift of the PCF/ecosystem "**from building infrastructure to serving everyday users**," led by (1) a **DOT-collateralised dotUSD** and (2) a **mobile app for private payments**. This explicitly welds dotUSD to the [[synthesis/agentic-payments-six-region|agentic/consumer-payments]] thesis — a native dollar rail plus a consumer wallet, not just a treasury instrument.
- **PCF role = administrative only.** The PCF states it **would not issue, control, or take custody of dotUSD, DOT, or USDT** — a deliberate hands-off framing to keep the "sovereign native rail" claim credible and avoid a single custodial chokepoint. *(Objectivity: this is PCF's own stated posture, not independently audited.)*
- **Provenance caution — the early "73% against" was a premature tally.** Early-October coverage (Cryptoticker/Pluang) reported Ref #1954 at **73.2% *against* / 26.8% for** with microscopic turnout (**~0.00032%** of DOT supply). That was an **early interim snapshot**, not the outcome: by close on 2026-11-11 it had flipped to ~97.3% Aye. A future reader should not cite the 73%-against figure as the result — it is a cautionary example of reading a conviction-voting tally mid-decision. *(WebSearch 2026-12-06: TechFlow, Phemex, CoinStats, Coinranking, Blockonomi, edgex — multiple outlets agreeing on the ~97.3% final; the 73%-against from the Oct interim reports.)*

### The Ref #1942 dependency

Phase 2 (DOT vaults) **cannot ship until [[#the-ref-1942-dependency|Referendum #1942]] clears** — the upgrade of **Polkadot's system chains to runtime 2.5** (went to its deciding period ~2026-09-05). The Phase-2 preimage's implementation relies on the 2.5 system-chain runtime being in place, so "until that upgrade clears, Phase 2 of dotUSD stays theoretical." (Note: runtime 2.5.1/2.5.2 were the point-releases that later corrected the [[#early-incident-the-xcm-supply-accounting-exploit|XCM exploit]] accounting — the 2.5 line is the same runtime family the Phase-2 vaults depend on.)

## Early incident — the XCM supply-accounting exploit

Within three weeks of launch, dotUSD's novelty surface produced a concrete failure that the "readiness shipped" framing has to absorb. An **XCM bug in Polkadot Asset Hub** let an attacker **reduce dotUSD's recorded ledger issuance without changing any account balances**, distorting pricing in the **DOT/dotUSD liquidity pool** — of which the **Polkadot Treasury was the sole liquidity provider** — and opening arbitrage. Parity's post-mortem attributes **~$1.38 M in Treasury losses**; **no user funds were lost**.

- **Root cause — a missed patch, not a novel zero-day.** The vulnerability was reported via the **bug-bounty program in June 2026** and a fix was completed in the codebase, but **it was never deployed to the affected mainnet runtime** in time. Parity had rated it **medium severity** — because the assessment predated dotUSD's launch and did not model the stablecoin interaction — and **reclassified it critical** after. The object lesson: adding a new protocol-native primitive (dotUSD) silently *re-rated* a dormant, already-known bug from medium to critical, and the deploy pipeline did not catch the gap.
- **Timeline:** exploit ran **2026-10-24 → 10-26**; an on-chain upgrade deployed the fix **2026-10-26**; a follow-up upgrade **2026-10-30** corrected dotUSD's accounting issuance. **Runtime 2.5.1 / 2.5.2** handled the correction; **OpenGov Referendum #1961** recalculated supply from existing balances (recorded supply had drifted ~**4.06 M** below the true amount) without changing user holdings; recovered funds were returned to the Treasury.

## Objectivity read — "readiness ahead of hardening"

dotUSD strengthens — does not refute — the standing **"readiness shipped ahead of hardening"** caution that runs through the [[synthesis/polkadot-2026-jam-tokenomics-six-region|tokenomics synthesis]]:

- It is **real and recoverable** (governance patched the exploit cleanly; the DAO then *doubled down* with the Ref #1954 consumer mandate), **but**
- a **100%-USDT-reserve** Phase-1 stablecoin inherits **Tether counterparty / freeze risk** — a *centralised* dollar rail bootstrapping a "sovereign native stablecoin" narrative; the decentralised (DOT-collateral) form is deferred to the **unshipped, Ref-1942-gated Phase 2**, and
- its **first month** included a **critical XCM supply-accounting exploit**, a **Treasury-as-sole-LP** single point of failure, and a **known-but-undeployed fix**.

So: early-stage infrastructure with a ratified strategic ambition, not a settled sovereign rail. It coincided with DOT **closing back below $1** through late 2026 (see [[concepts/dot-hard-cap]]).

## Long-horizon view (scenario / projection — not fact)

If Phase 2 ships and the DOT-collateral vault model holds, dotUSD becomes the **demand-side mirror** of the [[concepts/dot-hard-cap|capped-supply]] story: a native dollar unit whose collateral is DOT routes stablecoin demand back into DOT lock-up, giving the scarce token a non-speculative utility sink distinct from coretime. Paired with the Ref-1954 private-payments app, the 100-year bet is that Polkadot becomes a **consumer-payments rail**, not only a blockspace market — the same "machine-payer / micropayment" inversion tracked on [[synthesis/agentic-payments-six-region]]. The falsifier: Phase 2 slips indefinitely (as JAM v1.0 has), leaving dotUSD a permanently USDT-wrapped rail with none of the sovereign-collateral property that justified building it over simply using USDT/USDC.

## Sources

- [[sources/gavin-wood-second-era-2025]] — Second Era monetary framing (pUSD lineage)

## Related

- [[concepts/dot-hard-cap]] — the capped-supply monetary policy dotUSD complements (split-from parent page)
- [[concepts/hydration-omnipool]] — HOLLAR, Polkadot's over-collateralised DeFi stablecoin (contrast)
- [[concepts/agile-coretime]] — the other DOT demand sink (blockspace), vs. dotUSD's dollar-rail sink
- [[concepts/regionx]] — coretime revenue → DAP, the fee-side companion to the stablecoin rail
- [[synthesis/polkadot-2026-jam-tokenomics-six-region]] — the tokenomics synthesis where dotUSD is the "on-chain dollar rail" leg of the institutional-readiness read
- [[synthesis/polkadot-interoperability-defi-coretime-app-layer]] — app-layer synthesis tracking Polkadot's DeFi/stablecoin stack
- [[synthesis/agentic-payments-six-region]] — the consumer/agentic-payments thesis the Ref-1954 mandate welds dotUSD into
- [[entities/polkadot]] — hub entity
