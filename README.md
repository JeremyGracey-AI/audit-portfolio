# audit-portfolio

Smart-contract security learning log and public track record — **Jeremy Gracey**.

> In competitive auditing, a public record of solved challenges, writeups, and contest findings speaks louder than any certificate. This repo is that record, built one commit at a time.

## Goal

Build the foundations to compete in smart-contract audit contests (Cantina, Sherlock, Immunefi). Realistic horizon: **12–24 months** of consistent practice before meaningful payouts. This repo is month 1, day 1.

Full plan: `~/wiki/wiki/areas/crypto-income-plan.md`.

## Progress

| Track | Done | Target | Log |
|-------|------|--------|-----|
| Ethernaut levels | 0 | 29 | [ctf/ethernaut](ctf/ethernaut/) |
| Damn Vulnerable DeFi | 0 | 15 | [ctf/damn-vulnerable-defi](ctf/damn-vulnerable-defi/) |
| Real audit reports read | 0 | 10 | [notes](notes/) |
| Contests entered | 0 | — | [contests](contests/) |
| Findings submitted | 0 | — | [contests](contests/) |

_Update these counts as you go — the table is the dashboard._

## Layout

```
ctf/
  ethernaut/              one writeup per solved level
  damn-vulnerable-defi/   one writeup per solved challenge
contests/                 log of contests entered + findings submitted
writeups/                 templates: _template.md (finding + CTF)
notes/                    vuln-class notes, report reading notes
```

## Method

1. **Learn** — [Cyfrin Updraft Security course](https://updraft.cyfrin.io/courses/security) (free).
2. **Practice** — [Ethernaut](https://ethernaut.openzeppelin.com/), [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz/), Capture The Ether, QuillCTF.
3. **Read real findings** — [Solodit](https://solodit.xyz) (8,000+), Trail of Bits & OpenZeppelin report archives.
4. **Write it up** — every solve gets a commit here.
5. **Compete** — enter [Sherlock](https://sherlock.xyz/) / [Cantina](https://cantina.xyz) contests before feeling ready.

## Vuln classes, in priority order

reentrancy → access control → oracle/price manipulation → flash-loan attacks → arithmetic/rounding → governance → upgradeability. Notes: [notes/vuln-classes.md](notes/vuln-classes.md).

## Toolchain

[Foundry](https://book.getfoundry.sh/) (`forge` / `cast`), Solidity. If new to Solidity, front-load Patrick Collins' free course first.

---
_Not investment advice. This is a learning log._
