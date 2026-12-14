# Tradi3 · smart contract & blockchain security

Kurt Landman, Perth, Australia. I review DeFi contracts, blockchain runtimes, and wallet/signing systems, focusing on accounting invariants, AMMs, oracle normalization, transaction security, and access control.

[Website](https://tradi3.com/) · [Competition reports](https://tradi3.com/reports/) · [Findings JSON](https://tradi3.com/findings.json) · [Contact](mailto:hello@tradi3.com) · [Immunefi](https://immunefi.com/profile/Tradi3/) · [Cantina](https://cantina.xyz/u/Tradi3) · [Sherlock](https://audits.sherlock.xyz/watson/Tradi3)

## Competition results

| Competition | Result | Placement | Public record |
| --- | --- | --- | --- |
| Plether | 3 Critical · 6 High · 1 Medium · 3 Low | 24th | [Immunefi leaderboard](https://immunefi.com/audit-competition/plether/leaderboard) |
| ENS | 17 Critical · 1 High · 4 Medium · 1 Low | **15th of 186 listed researchers** | [Immunefi leaderboard](https://immunefi.com/audit-competition/audit-competition-ens/leaderboard/) |
| Firelight | 2 High | **2nd of 133** | [Immunefi leaderboard](https://immunefi.com/audit-competition/audit-comp-firelight-1/leaderboard/) |
| Quantus | 1 Critical · 1 High | **8th of 65** | [Immunefi leaderboard](https://immunefi.com/audit-competition/audit-comp-quantus/leaderboard/) |
| Revert Finance · StableSwap Hooks | 1 High · 1 Medium | 58th of 269 | [Cantina leaderboard](https://cantina.xyz/competitions/e55ee7b9-6c99-42f8-8338-39f3dd134ef3/leaderboard) |
| Metric | 3 Medium | 24th | [Sherlock](https://audits.sherlock.xyz/watson/Tradi3) |
| Base Azul | 1 Medium | 53rd | [Immunefi leaderboard](https://immunefi.com/audit-competition/audit-comp-base-azul/leaderboard/) |
| Morpho Midnight | 1 Low | — | [Cantina finding](https://cantina.xyz/code/4679e0fa-85f7-4ea5-8827-ee6c70bdee6b/findings/652) |

ENS credits **23 valid submissions: 1 Chief and 22 duplicates**, plus 1 separate Insight (the **17 Critical-rated submissions** are the highest Critical count among the leaderboard's 186 listed researchers). Plether credits **13 valid scored submissions plus 2 standalone Insights** (15 published paid reports). These counts include duplicates and do not represent unique vulnerabilities.

Verified on 14 December 2026, the [Immunefi profile](https://immunefi.com/profile/Tradi3/) lists **Top Ranked (#67 all time, #56 in 2026)**, with **44 published paid audit competition reports (21 Critical, 10 High, 6 Medium, 4 Low, 3 Insight)** across the published competitions above and **$6,473** in total paid earnings. Only publicly published competitions are listed here; totals include accepted duplicate reports.

## Published findings & write-ups

### Immunefi published reports

| Competition | Severity | Official report | Full write-up |
| --- | --- | --- | --- |
| Plether | Critical | [#99526: VPI rebate reserve is left out of Junior NAV although its clawback is guaranteed](https://reports.immunefi.com/plether/99526-sc-critical-vpi-rebate-reserve-is-left-out-of-junior-nav-although-its-clawback-is-guaranteed-so-an-lp-entry-timed-before-the-close-takes-the-incumbents-principal) | [T3-012](https://tradi3.com/findings/t3-012-plether-vpi-rebate-nav/) · [Repo summary](findings/2026-11-plether-perps.md) |
| Plether | Critical | [#99499: Successful Junior mints overflow virtual-share headroom and permanently freeze funds](https://reports.immunefi.com/plether/99499-sc-critical-successful-junior-mints-overflow-virtual-share-headroom-and-permanently-freeze-funds) | [T3-013](https://tradi3.com/findings/t3-013-plether-virtual-share-freeze/) |
| Plether | Critical | [#97621: Refundable VPI sits in Junior NAV, leaving remaining LPs funding the close rebate](https://reports.immunefi.com/plether/97621-sc-critical-refundable-vpi-sits-in-junior-nav-so-an-lp-exit-settled-before-the-close-leaves-the-remaining-lps-funding-the-rebate) | [T3-014](https://tradi3.com/findings/t3-014-plether-refundable-vpi-exit/) |
| Plether | High | [#99574: Leftover recapitalization intent settles against trading revenue and pays Senior above HWM](https://reports.immunefi.com/plether/99574-sc-high-a-leftover-recapitalization-intent-is-settled-against-later-trading-revenue-and-paid-to-senior-above-its-high-water-mark) | [T3-015](https://tradi3.com/findings/t3-015-plether-recapitalization-intent/) |
| Plether | High | [#99208: Close VPI is waived only at exactly zero net depth, confiscating collateral just above zero](https://reports.immunefi.com/plether/99208-sc-high-close-vpi-is-waived-only-at-exactly-zero-net-depth-so-just-above-zero-an-ordinary-close-takes-the-trader-s-whole-collateral-and-the-order-of-closes-decides-who-loses-it) | [T3-016](https://tradi3.com/findings/t3-016-plether-close-vpi-depth-cliff/) |
| Plether | High | [#100034: Unpaid mark refresh plus frozen regime past `fadMaxStaleness` bricks exits for 33 h](https://reports.immunefi.com/plether/100034-sc-high-unpaid-mark-refresh-plus-a-frozen-regime-longer-than-fadmaxstaleness-hard-reverts-every-close-liquidation-lp-settlement-and-the-mark-refresh-itself-for-33-h-on-a-normal-weekend-with-no) | [T3-017](https://tradi3.com/findings/t3-017-plether-frozen-regime-staleness/) |
| ENS | Critical | [#89456: Renewal route prices and displays the normalized name but signs the raw label (Chief)](https://reports.immunefi.com/ens-or-audit-competition/89456-w-a-critical-renewal-route-prices-and-displays-the-normalized-name-but-signs-the-raw-label-so) | [T3-011](https://tradi3.com/findings/t3-011-ens-renewal-normalization/) |
| Quantus | Critical | [#89347: High-security account policy bypass through transaction tips](https://reports.immunefi.com/quantus-or-audit-competition/89347-bc-critical-high-security-accounts-can-be-drained-immediately-via-an-unbounded-tip-on-a-whitel) | [T3-007](https://tradi3.com/findings/t3-007-quantus-high-security-policy/) |
| Quantus | High | [#90460: POS accepts a replaceable pool transaction as payment before execution](https://reports.immunefi.com/quantus-or-audit-competition/90460-w-a-high-quantus-pos-accepts-a-replaceable-pool-transaction-as-payment-before-execution) | [T3-008](https://tradi3.com/findings/t3-008-quantus-pos-payment-status/) |
| Firelight | High | [#88281: Collateral backing previous-period claims is reused for new cover](https://reports.immunefi.com/firelight-sep.2026-or-audit-competition/88281-sc-high-coverorderallocator-reuses-collateral-still-backing-previous-period-claims-leaving-new) | [T3-009](https://tradi3.com/findings/t3-009-firelight-collateral-accounting/) |
| Firelight | High | [#88618: Assessment approval can execute an unreviewed replacement loss schedule](https://reports.immunefi.com/firelight-sep.2026-or-audit-competition/88618-sc-high-assessment-approval-can-execute-a-replacement-loss-schedule-the-risk-consortium-never) | [T3-010](https://tradi3.com/findings/t3-010-firelight-assessment-approval/) |
| Base Azul | Medium | [#75354: ZK witness interval mismatch makes challenge proofs unverifiable](https://reports.immunefi.com/base/75354-bc-medium-hardcoded-10-block-zk-witness-interval-makes-30-block-challenge-proofs-unverifiable) | [T3-005](https://tradi3.com/findings/t3-005-base-azul/) |

### Cantina & Sherlock public write-ups

| Competition | Platform | Severity | Finding |
| --- | --- | --- | --- |
| Revert Finance · StableSwap Hooks | Cantina | High | [Native ETH `removeLiquidity` reentrancy lets an LP swap against withdrawn stale reserves](findings/2026-04-revert-finance-stableswap-hooks.md) ([Foundry PoC](findings/RemoveLiquidityReentrancyPoC.t.sol)) |
| Metric | Sherlock | Medium | [T3-002: Price velocity guard can be bypassed by splitting a same-block price move](https://tradi3.com/findings/t3-002-metric-velocity-guard/) |
| Metric | Sherlock | Medium | [T3-003: Fixed-E8 synthetic-ratio truncation lets traders take 47.83% of one-sided RSR/cbBTC LP principal](https://tradi3.com/findings/t3-003-metric-e8-truncation/) |
| Metric | Sherlock | Medium | [T3-004: Fixed-E8 Pyth normalization underprices standard Base MOG/USDC and transfers 5.28% of LP principal](https://tradi3.com/findings/t3-004-metric-pyth-normalization/) |
| Morpho Midnight | Cantina | Low | [T3-001: MidnightBundles `minUnits` check can pass before callback-created loss slashes received credit](https://tradi3.com/findings/t3-001-morpho-midnight-minunits/) |

## Research tooling

**[Bounty Operator](https://bountyoperator.com/)**: evidence-checked pre-submission review for bug bounty reports and smart contract findings, with file-and-line citations, counterarguments, SHA-256 review packets, and MCP agent tools. [Source](https://github.com/bountyoperator/bounty-operator).

## Background

Certificate IV in Cyber Security (22603VIC), East Perth TAFE, Western Australia.
