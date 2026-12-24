<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="GEEK, Security Engineer. Chart of 41 findings by engagement, 2023 to 2026: 7 High, 23 Medium, 11 Low or Informational.">
</picture>

**I find the flaws that put protocols and their users' funds at risk, and work with teams to fix them before launch.**

[Cantina Resident](https://cantina.xyz/u/SUPERMAN-I4G) with 41 findings across private audits and competitions, including a [7th of 35](https://cantina.xyz/competitions/18f1e37b-9ac2-4ba9-b32e-50344500c1a7/leaderboard) finish in Silo Finance's $250K competition.

<a href="https://t.me/SUPERMAN_I4G"><img src="assets/telegram.svg" height="34" alt="Telegram"></a>
<a href="https://x.com/SUPERMAN_I4G"><img src="assets/x.svg" height="34" alt="X"></a>
<a href="https://cantina.xyz/u/SUPERMAN-I4G"><img src="assets/cantina.svg" height="34" alt="Cantina"></a>
<a href="https://www.linkedin.com/in/muhammad-jusso/"><img src="assets/linkedin.svg" height="34" alt="LinkedIn"></a>

## Audits

| Date | Project | Stack | Findings | Report |
| :-- | :-- | :-- | :-- | :-- |
| 12.2026 | **WEWE Token Launchpad** | Solana, Anchor | 1H 6M 5L 1I | [Read](reports/2026-12-09-wewe-token-launchpad-security-review.pdf) |
| 08.2025 | **Africoin** | Solidity | 1M 2L | [Read](reports/2025-08-africoin-security-review.md) |
| 08.2024 | **TempleGold** (CodeHawks mitigation review) | Solidity | 1H 1M 2L | [Read](reports/2024-08-templegold-mitigation-review.md) |

<sub>H High, M Medium, L Low, I Informational.</sub>

## Notable findings

<img src="assets/medium.svg" height="20" alt="Medium"> **Anyone could lock reward distributions** (Silo Finance, [3.2.10](https://cdn.cantina.xyz/reports/cantina_competition_silo.pdf#page=30), solo finding)<br>
Claiming from a reward program that didn't exist yet made the contract treat it as already created. The next payout skipped setup, so users couldn't claim it and the owner couldn't register the program to fix it.

<img src="assets/high.svg" height="20" alt="High"> **Trading fees locked in every pool** (WEWE, [H-01](reports/2026-12-09-wewe-token-launchpad-security-review.pdf))<br>
Fee claims relied on token accounts that could never be created. After a pool's first swap, neither the treasury nor the token maker could collect.

<img src="assets/high.svg" height="20" alt="High"> **Anyone could burn bidders' unclaimed tokens** (TempleGold, [H-01](reports/2024-08-templegold-mitigation-review.md))<br>
The burn function assumed TempleGold was always the bid token. When it was the token on sale, one call destroyed what winning bidders were owed.

## Competitions

| Date | Protocol | Platform | Findings | Result |
| :-- | :-- | :-- | :-- | :-- |
| 03.2026 | Current Finance | Sherlock | 2M | [Leaderboard](https://audits.sherlock.xyz/contests/1256) |
| 07.2025 | Succinct | Cantina | 1M | [Leaderboard](https://cantina.xyz/competitions/bd882748-077e-4e55-853f-f8df70109dbb/leaderboard) |
| 04.2025 | taikai-contracts-v4 | Cantina | 1H | [Invite-only competition](https://cantina.xyz/competitions/74fb60b8-879f-43b1-9f48-c788df0590da/leaderboard) |
| 03.2025 | Symmio | Sherlock | 1M | [Leaderboard](https://audits.sherlock.xyz/contests/838) |
| 01.2025 | **Silo Finance** | Cantina | [1M (solo)](https://cdn.cantina.xyz/reports/cantina_competition_silo.pdf#page=30) | [**7th of 35**](https://cantina.xyz/competitions/18f1e37b-9ac2-4ba9-b32e-50344500c1a7/leaderboard) |
| 01.2025 | Infrared Finance | Cantina | 1H | [Leaderboard](https://cantina.xyz/competitions/ac5f64e6-3bf2-4269-bbb0-4bcd70425a1d/leaderboard) |
| 01.2025 | Pump Science (team GEEKS) | Code4rena | 1M | [Tied 9th](https://code4rena.com/audits/2025-01-pump-science) |
| 01.2025 | Chainlink Payment Abstraction | Code4rena | 1M | [Tied 3rd](https://code4rena.com/audits/2024-12-chainlink-payment-abstraction) |
| 12.2024 | InterPol | Cantina | 1M | [Tied 10th](https://cantina.xyz/competitions/55023131-27df-44e4-af46-bec298d0fa8e/leaderboard) |
| 11.2024 | Concrete | Code4rena | 2M | [Leaderboard](https://code4rena.com/audits/2024-11-concrete) |
| 11.2024 | vVv Launchpad | Sherlock | 1H | [Tied 1st](https://audits.sherlock.xyz/contests/647) |
| 09.2024 | Royco Protocol | Cantina | 1H 2M | [Leaderboard](https://cantina.xyz/competitions/fadb5a8f-e39c-4a6b-89f6-a03858bb8602/leaderboard) |
| 07.2024 | TempleGold | CodeHawks | 1M 1L | [Leaderboard](https://codehawks.cyfrin.io/c/2024-07-templegold/results?lt=contest&page=1&sc=reward&sj=reward&t=leaderboard) |
| 04.2024 | Zivoe | Sherlock | 1H 1M | [Leaderboard](https://audits.sherlock.xyz/contests/280) |
| 07.2023 | BeedleFi | CodeHawks | 1M | [Leaderboard](https://codehawks.cyfrin.io/c/2023-07-beedle/results?lt=contest&page=1&sc=reward&sj=reward&t=leaderboard) |

Also 7th in Reserve Core on [Code4rena](https://code4rena.com/@SUPERMAN_I4G).

## CTFs

- **OpenZeppelin Ethernaut**, DeFi Security Summit: [one of the first four](https://x.com/SUPERMAN_I4G/status/1992024613405016533?s=20) to solve the [new levels](https://x.com/OpenZeppelin/status/1991209250757177617?s=20) [UniqueNFT](https://ethernaut.openzeppelin.com/level/38), [Forger](https://ethernaut.openzeppelin.com/level/39) and [NotOptimisticPortal](https://ethernaut.openzeppelin.com/level/40)
- **Wonderland CTF**, Devcon: [11th](https://x.com/Wonderland/status/1991320334159794400?s=20) with Team Early Bird

## Contact

Need an audit? Message [@SUPERMAN_I4G on Telegram](https://t.me/SUPERMAN_I4G) with your repo and timeline.
