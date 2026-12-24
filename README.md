# GEEK | Smart Contract Security Researcher

**Muhammad Abdulmalik** · Solidity / EVM and Solana / Anchor · [Cantina Resident Security Researcher](https://cantina.xyz/u/SUPERMAN-I4G)

I review smart contracts before attackers do, and I check the fixes before you ship.

- **7th of 35** in the $250,000 [Silo Finance competition](https://cantina.xyz/competitions/18f1e37b-9ac2-4ba9-b32e-50344500c1a7/leaderboard) on Cantina, earning $11,455
- **13 findings in WEWE's Solana launchpad**, all addressed by the team and re-verified across two fix reviews ([report](reports/2026-12-09-wewe-token-launchpad-security-review.pdf))
- **5 High and 15 Medium** severity findings across 15 audit competitions

### Need a review?

**[Get a quote on Cantina](https://cantina.xyz/u/SUPERMAN-I4G)** · [Message me on X](https://x.com/SUPERMAN_I4G) · [LinkedIn](https://www.linkedin.com/in/muhammad-abdulmalik-b424611a8/)

To get started, send the repository, the commit to review, and your target launch date.

## Security Reviews

| Date | Project | Type | Stack | Findings | Fixes reviewed | Report |
| --- | --- | --- | --- | --- | --- | --- |
| 12.2026 | **WEWE Token Launchpad** | Private | Solana / Anchor, ~2,449 nSLOC | 1 High, 6 Medium, 5 Low, 1 Info | Yes: 12 fixed, 1 mitigated | [PDF](reports/2026-12-09-wewe-token-launchpad-security-review.pdf) |
| 08.2025 | **Africoin** | Private | Solidity, ERC20 | 1 Medium, 2 Low | Yes: 3 fixed | [Report](reports/2025-08-africoin-security-review.md) |
| 08.2024 | **TempleGold** (TempleDAO) | CodeHawks mitigation review | Solidity | 1 High, 1 Medium, 2 Low | n/a | [Report](reports/2024-08-templegold-mitigation-review.md) |

## Selected Findings

**Every fee payout reverts, locking all pool revenue** · High · WEWE, Solana<br>
Fee payouts went through temporary token accounts at addresses that could never be created on-chain. After the first swap, every fee claim would fail, leaving treasury and maker revenue unclaimable without a program upgrade. The existing test passed only because no swap happened before the claim. [H-01 in the report](reports/2026-12-09-wewe-token-launchpad-security-review.pdf)

**The same tokens earn rewards for several wallets** · Medium · WEWE, Solana<br>
Holder balances were read one wallet at a time. Cooperating backers could pass one share between wallets and collect the full reward for each. The team moved to a single-slot snapshot committed as a Merkle root. [M-06 in the report](reports/2026-12-09-wewe-token-launchpad-security-review.pdf)

**Anyone can burn tokens owed to auction bidders** · High · TempleGold, Solidity<br>
`burnAndNotify` never checked whether TempleGold was the token being bid or the token being sold. In the second case, any caller could burn bidders' unclaimed tokens and block their claims. Includes a Foundry proof of concept. [H-01 in the report](reports/2024-08-templegold-mitigation-review.md#H-01)

## How I Work

1. **Scope:** agree on the commit, the files and the trust assumptions.
2. **Review:** manual analysis of the full scope, supported by tooling. Every candidate issue is validated against the source.
3. **Report:** each finding explains the root cause, the consequences and a specific fix.
4. **Fix review:** every fix is checked in code, including for regressions. On WEWE, the first pass caught four follow-up issues, and all four were resolved in the second.

## Audit Competitions

Placements come from the linked leaderboards. **=** means tied.

| Date | Protocol | Platform | Findings | Placement |
| --- | --- | --- | --- | --- |
| 03.2026 | Current Finance | Sherlock | 2M | [28th](https://audits.sherlock.xyz/contests/1256) |
| 07.2025 | Succinct | Cantina | 1M | [=17th](https://cantina.xyz/competitions/bd882748-077e-4e55-853f-f8df70109dbb/leaderboard) |
| 04.2025 | Invite-only competition | Cantina | 1H | [=18th](https://cantina.xyz/competitions/74fb60b8-879f-43b1-9f48-c788df0590da/leaderboard) |
| 03.2025 | Symmio | Sherlock | 1M | [18th](https://audits.sherlock.xyz/contests/838) |
| 01.2025 | **Silo Finance** | Cantina | 1M (solo) | [**7th**](https://cantina.xyz/competitions/18f1e37b-9ac2-4ba9-b32e-50344500c1a7/leaderboard) |
| 01.2025 | Infrared Finance | Cantina | 1H | [=25th](https://cantina.xyz/competitions/ac5f64e6-3bf2-4269-bbb0-4bcd70425a1d/leaderboard) |
| 01.2025 | Pump Science (with team GEEKS) | Code4rena | 1M | [=9th](https://code4rena.com/audits/2025-01-pump-science) |
| 01.2025 | Chainlink Payment Abstraction | Code4rena | 1M | [=3rd](https://code4rena.com/audits/2024-12-chainlink-payment-abstraction) |
| 12.2024 | InterPol | Cantina | 1M | [=10th](https://cantina.xyz/competitions/55023131-27df-44e4-af46-bec298d0fa8e/leaderboard) |
| 11.2024 | Concrete | Code4rena | 2M | [=80th](https://code4rena.com/audits/2024-11-concrete) |
| 11.2024 | vVv Launchpad | Sherlock | 1H | [=1st](https://audits.sherlock.xyz/contests/647) |
| 09.2024 | Royco Protocol | Cantina | 1H 2M | [=50th](https://cantina.xyz/competitions/fadb5a8f-e39c-4a6b-89f6-a03858bb8602/leaderboard) |
| 07.2024 | TempleGold | CodeHawks | 1M 1L | [Results](https://codehawks.cyfrin.io/c/2024-07-templegold/results?lt=contest&page=1&sc=reward&sj=reward&t=leaderboard) |
| 04.2024 | Zivoe | Sherlock | 1H 1M | [27th](https://audits.sherlock.xyz/contests/280) |
| 07.2023 | BeedleFi | CodeHawks | 1M | [Results](https://codehawks.cyfrin.io/c/2023-07-beedle/results?lt=contest&page=1&sc=reward&sj=reward&t=leaderboard) |

Also placed 7th in Reserve Core on [Code4rena](https://code4rena.com/@SUPERMAN_I4G).

## CTFs

- **[OpenZeppelin Ethernaut](https://x.com/OpenZeppelin/status/1991209250757177617?s=20)**, DeFi Security Summit, Buenos Aires: among the [first four participants](https://x.com/SUPERMAN_I4G/status/1992024613405016533?s=20) to solve [UniqueNFT](https://ethernaut.openzeppelin.com/level/38), [Forger](https://ethernaut.openzeppelin.com/level/39) and [NotOptimisticPortal](https://ethernaut.openzeppelin.com/level/40)
- **[Wonderland CTF](https://x.com/Wonderland/status/1991320334159794400?s=20)**, Devcon, Buenos Aires: 11th with Team Early Bird

## Profiles

[Cantina](https://cantina.xyz/u/SUPERMAN-I4G) · [Code4rena](https://code4rena.com/@SUPERMAN_I4G) · [Sherlock](https://audits.sherlock.xyz/watson/SUPERMAN_I4G) · [X](https://x.com/SUPERMAN_I4G) · [LinkedIn](https://www.linkedin.com/in/muhammad-abdulmalik-b424611a8/)
