# Ethernaut

OpenZeppelin's Solidity wargame: https://ethernaut.openzeppelin.com/

Each solved level → a writeup in this folder (`01-fallback.md`, etc.), using template A from [`../../writeups/_template.md`](../../writeups/_template.md). Tick the box and link the file as you go.

> Play in a browser wallet on a testnet. You already have devnet SOL, but Ethernaut is EVM — you'll need a Sepolia-funded browser wallet. **Use a throwaway wallet, never your main keys.**

## Progress

| # | Level | Core concept | Done | Writeup |
|---|-------|--------------|:----:|---------|
| 0 | Hello Ethernaut | tooling / console | ☐ | |
| 1 | Fallback | receive/fallback, ownership | ☐ | |
| 2 | Fallout | constructor typo bug | ☐ | |
| 3 | Coin Flip | weak on-chain randomness | ☐ | |
| 4 | Telephone | `tx.origin` vs `msg.sender` | ☐ | |
| 5 | Token | integer under/overflow | ☐ | |
| 6 | Delegation | `delegatecall` hijack | ☐ | |
| 7 | Force | forced ether via `selfdestruct` | ☐ | |
| 8 | Vault | on-chain data is not private | ☐ | |
| 9 | King | DoS via reverting receiver | ☐ | |
| 10 | Re-entrancy | **reentrancy** (the classic) | ☐ | |
| 11 | Elevator | interface assumptions / view lies | ☐ | |
| 12 | Privacy | storage slot packing | ☐ | |
| 13 | Gatekeeper One | gas/msg.sender/type gates | ☐ | |
| 14 | Gatekeeper Two | assembly `extcodesize` trick | ☐ | |
| 15 | Naught Coin | ERC20 `approve`/`transferFrom` bypass | ☐ | |
| 16 | Preservation | `delegatecall` storage layout | ☐ | |
| 17 | Recovery | compute contract address | ☐ | |
| 18 | MagicNumber | raw EVM bytecode | ☐ | |
| 19 | Alien Codex | storage array underflow | ☐ | |
| 20 | Denial | gas griefing on withdraw | ☐ | |
| 21 | Shop | view function manipulation | ☐ | |
| 22 | Dex | price oracle manipulation | ☐ | |
| 23 | Dex Two | token allowlist / accounting | ☐ | |
| 24 | Puzzle Wallet | proxy storage collision | ☐ | |
| 25 | Motorbike | UUPS proxy / `initialize` | ☐ | |
| 26 | DoubleEntryPoint | detection bots / sweeping | ☐ | |
| 27 | Good Samaritan | custom errors control flow | ☐ | |
| 28 | Gatekeeper Three | multiple gate checks | ☐ | |
| 29 | Switch | calldata manipulation | ☐ | |

_Ethernaut occasionally adds newer levels (Stake, HigherOrder, Impersonator, …) — check the site for the current full list and extend this table._

**Suggested order for Week 2:** 1 → 4 → 6 → 10 (fallback, tx.origin, delegatecall, reentrancy) — the four patterns that recur most in real audits.
