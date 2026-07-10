# Vulnerability classes — study order

The bug classes that pay, in the order to master them. Fill in your own notes + a real-world example (from Solodit) for each as you learn it.

## 1. Reentrancy
External call hands control to an attacker contract *before* state is updated, letting them re-enter and repeat an action (e.g., withdraw twice). Guard: checks-effects-interactions ordering; `nonReentrant`.
- Real example: _(add from Solodit)_

## 2. Access control
Missing/incorrect authorization: unprotected `onlyOwner`-style functions, wrong role checks, `tx.origin` auth, uninitialized proxies.
- Real example: _(add)_

## 3. Oracle / price manipulation
Reading a spot price from an AMM that a flash loan can move within one tx. Fix: TWAP / robust oracles. This class + flash loans is the DeFi bread-and-butter.
- Real example: _(add)_

## 4. Flash-loan attacks
Uncollateralized loan repaid in the same tx used to momentarily distort balances, prices, votes, or accounting. Rarely the bug itself — it's the *amplifier* for another flaw.
- Real example: _(add)_

## 5. Arithmetic / rounding
Precision loss, rounding in the protocol's favor vs the user's, unchecked math, decimals mismatches. Post-0.8 overflow reverts, but logical rounding bugs persist.
- Real example: _(add)_

## 6. Governance
Flash-loaned voting power, timelock bypass, proposal execution flaws, delegation abuse.
- Real example: _(add)_

## 7. Upgradeability
Proxy storage-slot collisions, unprotected `initialize`, `delegatecall` layout mismatches, `selfdestruct` in implementation.
- Real example: _(add)_

---

## Report-reading log

Read 10 real audit reports end-to-end. Note the finding, its class, and how the auditor wrote it up.

| Date | Report (firm / protocol) | Best finding | Class |
|------|--------------------------|--------------|-------|
| — | — | — | — |

Archives: Trail of Bits (github.com/trailofbits/publications), OpenZeppelin (blog.openzeppelin.com/security-audits), Solodit (aggregates everything).
