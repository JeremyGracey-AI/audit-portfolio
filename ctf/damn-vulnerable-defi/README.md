# Damn Vulnerable DeFi

The DeFi offensive-security wargame: https://www.damnvulnerabledefi.xyz/

Foundry-based — you write a Foundry test that exploits each challenge. Clone the official repo, solve locally, then commit your solution test + a writeup here.

> This is where you learn the DeFi-specific bug classes contests actually pay for: flash loans, price oracles, accounting, governance.

## Progress

| # | Challenge | Core concept | Done | Writeup |
|---|-----------|--------------|:----:|---------|
| 1 | Unstoppable | flash-loan DoS via accounting | ☐ | |
| 2 | Naive Receiver | flash-loan fee drain | ☐ | |
| 3 | Truster | approval via flash loan | ☐ | |
| 4 | Side Entrance | flash-loan re-deposit | ☐ | |
| 5 | The Rewarder | flash-loan reward snapshot | ☐ | |
| 6 | Selfie | flash-loan governance takeover | ☐ | |
| 7 | Compromised | leaked key / oracle manipulation | ☐ | |
| 8 | Puppet | AMM spot-price oracle abuse | ☐ | |
| 9 | Puppet V2 | Uniswap V2 oracle abuse | ☐ | |
| 10 | Free Rider | flash-swap / NFT marketplace bug | ☐ | |
| 11 | Backdoor | Gnosis Safe proxy backdoor | ☐ | |
| 12 | Climber | timelock / access control | ☐ | |
| 13 | Wallet Mining | address/create2 mining | ☐ | |
| 14 | Puppet V3 | TWAP oracle manipulation | ☐ | |
| 15 | ABI Smuggling | calldata / selector smuggling | ☐ | |

**Start with 1–4** (Week 3). They teach the flash-loan + accounting mindset that underpins the rest.

Challenges evolve between versions — treat this table as a scaffold and match it to the version you clone.
