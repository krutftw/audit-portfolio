# Plether Perps — Selected Public Findings (Immunefi Audit Competition)

- **Program:** Plether Perps (`packages/perps` on Arbitrum One)
- **Platform:** Immunefi public audit competition, 2 November to 16 November 2026 (results published 26 November 2026)
- **Result:** 24th overall — 15 published paid reports: **3 Critical, 6 High, 1 Medium, 3 Low, 2 standalone Insights**
- **Target:** `immunefi-team/audit-comp-plether` @ `a82d4fefb02768e5b3bddcc97dee371eee24fea8`
- **Public records:** [Leaderboard](https://immunefi.com/audit-competition/plether/leaderboard) · [Findings index](https://reports.immunefi.com/plether) · [Full web write-ups](https://tradi3.com/reports/?q=Plether#archive)

All 15 reports below are publicly published on `reports.immunefi.com/plether`.

---

## 1. VPI rebate reserve omitted from Junior NAV (`#99526`, Critical)

- **Official report:** [Immunefi #99526](https://reports.immunefi.com/plether/99526-sc-critical-vpi-rebate-reserve-is-left-out-of-junior-nav-although-its-clawback-is-guaranteed-so-an-lp-entry-timed-before-the-close-takes-the-incumbents-principal)
- **Full write-up:** [T3-012](https://tradi3.com/findings/t3-012-plether-vpi-rebate-nav/)
- **Affected code:** `CfdEngineSettlementSidecar.sol:442-444, 466-478, 690-693`, `CloseAccountingLib.sol:116-118`, `HousePoolAccountingLib.sol:60-78`, `MarginClearinghouse.sol:884-906`

A skew-reducing open pays a VPI rebate from `HousePool` cash into a locked Clearinghouse reserve (`max(-vpiAccrued, 0)`). Because `CloseAccountingLib.sol:116-118` clamps lifetime VPI at zero, closing or liquidating the position is guaranteed to return the full reserve `R` to `HousePool`.

`HousePoolAccountingLib` prices LP epochs using physical pool cash plus terminal price delta minus trader claims, omitting the locked Clearinghouse receivable. While the position is open, Junior NAV is understated by `R`. An unprivileged actor queues a Junior deposit before cutoff, opens a skew-reducing position right before `settleLpEpoch`, and closes immediately afterward to force `R` back into NAV. Measured at release parameters on Forge 1.5.1 (flat price, 10M incumbent Junior, 30M attacker deposit, 19M standing LONG):

- Single cycle: incumbent Junior `-26,512.54 USDG`, attacker `+11,314.99 USDG` net of all fees and carry.
- Three cycles (~12 h, 12M incumbent Junior): incumbent `-72,731.20 USDG` (`-0.60%`), attacker `+27,136.66 USDG`.
- Exit variant: a victim redeeming 20M of a 40M Junior tranche is underpaid by `17,799.21 USDG`.

**Fix:** Count aggregate locked Clearinghouse VPI rebate reserves as a pool receivable inside `HousePoolAccountingLib` NAV calculations.

---

## 2. Successful Junior mints overflow virtual-share headroom and permanently freeze funds (`#99499`, Critical)

- **Official report:** [Immunefi #99499](https://reports.immunefi.com/plether/99499-sc-critical-successful-junior-mints-overflow-virtual-share-headroom-and-permanently-freeze-funds)
- **Full write-up:** [T3-013](https://tradi3.com/findings/t3-013-plether-virtual-share-freeze/)
- **Affected code:** `TrancheVault.sol:36, 1398-1410, 1445-1502, 1853-1866`, `HousePool.sol:944-1098`, `HousePoolRedemptionMathLib.sol:45-46`

`TrancheVault` uses `VIRTUAL_SHARES = 1000` in every ERC-4626 conversion, but `finalizeDepositEpochFromPool` does not reserve that headroom when minting. When raw ERC-20 supply reaches `type(uint256).max - 999`, OpenZeppelin `_mint` succeeds, and every subsequent conversion and redemption pricing call evaluates `rawSupply + 1000 = 2^256` and panics before reaching the burn at `TrancheVault.sol:1498`.

On exact-pin release defaults (Forge 1.5.1), 12 public zero-fee deposits totaling `112.782699 USDG` step adjusted supply to `2^239`, after which an honest terminal deposit of `271,748.729791 USDG` paired with `1.036651 USDG` mints raw supply to `type(uint256).max - 999` with zero allocation dust. Redemption quotes, new redemptions, and matured redemption funding all permanently panic; a `1,000,000 USDG` owner donation + `accountExcess()` cannot reduce supply.

**Fix:** Enforce `sharesToMint <= type(uint256).max - VIRTUAL_SHARES - accruedRawAndPendingSupply` before every share mint.

---

## 3. Refundable VPI sits in Junior NAV across LP exits (`#97621`, Critical)

- **Official report:** [Immunefi #97621](https://reports.immunefi.com/plether/97621-sc-critical-refundable-vpi-sits-in-junior-nav-so-an-lp-exit-settled-before-the-close-leaves-the-remaining-lps-funding-the-rebate)
- **Full write-up:** [T3-014](https://tradi3.com/findings/t3-014-plether-refundable-vpi-exit/)
- **Affected code:** `HousePool.sol:835-840`, `CfdEngineSettlementSidecar.sol:458, 622`, `CfdEnginePlanLib.sol:1060`

Mirror of `#99526` for positive VPI: a skew-increasing open books VPI directly into Junior NAV as distributable revenue even though closing refunds it. Settling a Junior redemption between open and close lets the exiting LP take a share of the VPI charge while the remaining cohort funds the close rebate (`-1,338.14 USDG` on staying Junior vs `+385.47 USDG` net attacker profit over 8 cycles in 22 hours at release parameters).

**Fix:** Defer aggregate positive `vpiAccrued` on open positions out of distributable LP equity until close or liquidation.

---

## 4. Selected High-severity findings

- **#99574 ([T3-015](https://tradi3.com/findings/t3-015-plether-recapitalization-intent/)) — Leftover recapitalization intent overpays Senior above its high-water mark:** `CfdEngine.recapitalizePool` queues the full injection into `pendingRecapitalizationAssets` including the trader-claim deficit `D`. Paying the claim leaves `D` of stale intent that absorbs later trading revenue and triggers `HousePoolPendingPreviewLib.sol:111-137`, raising Senior's high-water mark and overpaying Senior by `40,242,497.51 USDG` against the control.
- **#99208 ([T3-016](https://tradi3.com/findings/t3-016-plether-close-vpi-depth-cliff/)) — Discontinuous close VPI at near-zero net depth:** `CloseAccountingLib.sol:105-111` waives close VPI only at `D == 0`. During a deficit recovery, any losing close that lifts `D` slightly above zero turns the `1/D` close fee confiscatory—reordering two ordinary closes flips the victim's payout from `2,989.00 USDG` to `0 USDG`.
- **#100034 ([T3-017](https://tradi3.com/findings/t3-017-plether-frozen-regime-staleness/)) — 33-hour weekend deadlock when frozen regime outlasts `fadMaxStaleness`:** `PletherOracle.sol:738` applies `fadMaxStaleness` (`72 h`) to `_frozenBasket` across closes, liquidations, LP settlement, and the permissionless mark-refresh path itself, bricking the system for `33 h` on a quiet weekend (`27 h` on three holiday overrides) and amplifying bad-debt write-offs `26.1x`.

---

## Complete index of all 15 published Plether reports by @Tradi3

| ID | Severity | Report |
| --- | --- | --- |
| `#99526` | Critical | [VPI rebate reserve omitted from Junior NAV](https://reports.immunefi.com/plether/99526-sc-critical-vpi-rebate-reserve-is-left-out-of-junior-nav-although-its-clawback-is-guaranteed-so-an-lp-entry-timed-before-the-close-takes-the-incumbents-principal) |
| `#99499` | Critical | [Successful Junior mints overflow virtual-share headroom and permanently freeze funds](https://reports.immunefi.com/plether/99499-sc-critical-successful-junior-mints-overflow-virtual-share-headroom-and-permanently-freeze-funds) |
| `#97621` | Critical | [Refundable VPI sits in Junior NAV across LP exits](https://reports.immunefi.com/plether/97621-sc-critical-refundable-vpi-sits-in-junior-nav-so-an-lp-exit-settled-before-the-close-leaves-the-remaining-lps-funding-the-rebate) |
| `#100034` | High | [Unpaid mark refresh + frozen regime past `fadMaxStaleness` bricks exits for 33 h](https://reports.immunefi.com/plether/100034-sc-high-unpaid-mark-refresh-plus-a-frozen-regime-longer-than-fadmaxstaleness-hard-reverts-every-close-liquidation-lp-settlement-and-the-mark-refresh-itself-for-33-h-on-a-normal-weekend-with-no) |
| `#99574` | High | [Leftover recapitalization intent settles against trading revenue above Senior HWM](https://reports.immunefi.com/plether/99574-sc-high-a-leftover-recapitalization-intent-is-settled-against-later-trading-revenue-and-paid-to-senior-above-its-high-water-mark) |
| `#99237` | High | [Later Junior deposit overflows shared epoch quote and freezes earlier depositor](https://reports.immunefi.com/plether/99237-sc-high-a-later-junior-deposit-overflows-a-shared-epoch-quote-and-freezes-an-earlier-depositor) |
| `#99208` | High | [Close VPI waived only at `D == 0`, confiscating collateral just above zero depth](https://reports.immunefi.com/plether/99208-sc-high-close-vpi-is-waived-only-at-exactly-zero-net-depth-so-just-above-zero-an-ordinary-close-takes-the-trader-s-whole-collateral-and-the-order-of-closes-decides-who-loses-it) |
| `#98033` | High | [Atomic expire-and-retry keeps triggered protection out of Latched state past 1 h](https://reports.immunefi.com/plether/98033-sc-high-atomic-expire-and-retry-keeps-a-triggered-protection-out-of-the-latched-state-so-the-owner-cannot-amend-close-limits-and-the-position-stays-locked-for-over-an-hour) |
| `#98025` | High | [Recapitalizing after trader-claim deficit blocks matured Senior redemptions](https://reports.immunefi.com/plether/98025-sc-high-recapitalizing-after-a-trader-claim-deficit-leaves-the-injection-pending-after-the-claim-is-paid-so-matured-senior-redemptions-cannot-settle) |
| `#99141` | Medium | [Skew-reducing close nets VPI rebate against execution fee, funded by treasury](https://reports.immunefi.com/plether/99141-sc-medium-skew-reducing-close-nets-the-vpi-rebate-against-the-execution-fee-so-the-treasury-funds-the-rebate-instead-of-pool-assets) |
| `#99333` | Low | [Permissionless controller gifts make TrancheVault head-based claims revert](https://reports.immunefi.com/plether/99333-sc-low-permissionless-controller-gifts-make-tranchevault-s-head-based-claim-functions-revert-for-the-controller-s-own-settled-request) |
| `#98223` | Low | [Scheduled treasury activation invalidates queued close and protection orders](https://reports.immunefi.com/plether/98223-sc-low-scheduled-treasury-activation-invalidates-queued-close-and-protection-orders-without-an-activation-transaction) |
| `#97766` | Low | [Protection create/replace revert after live fill until next mark refresh](https://reports.immunefi.com/plether/97766-sc-low-protection-create-and-replace-revert-after-any-live-order-fills-until-the-next-mark-refresh-because-the-med-28-fix-rejects-a-state-its-own-guard-accepts) |
| `#98249` | Insight (Solo) | [SECURITY.md vs cached-mark replay on frozen closes](https://reports.immunefi.com/plether/98249-sc-insight-security-md-says-frozen-closes-retain-confidence-validation-but-the-oracle-replays-a-cached-mark) |
| `#98248` | Insight (Solo) | [Whitepaper vs contract behavior on firm Senior pre-maturity cancellation](https://reports.immunefi.com/plether/98248-sc-insight-whitepaper-promises-pre-maturity-cancellation-of-firm-senior-deposits) |
