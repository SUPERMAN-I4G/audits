# Security Review of Africoin
A time-boxed security review of **Africoin** ERC20 token contract was conducted by **𝐆𝐄𝐄𝐊𓃵**, focusing on the security aspects of the smart contract implementation.

**Disclaimer**: A security review is a time-bound effort aimed at providing the highest value possible within the available time. As such, it does not guarantee the absence of vulnerabilities. Additional security reviews, a bug bounty program, and on-chain monitoring are recommended.

## About 𝐆𝐄𝐄𝐊𓃵

[𝐆𝐄𝐄𝐊𓃵](https://twitter.com/superman_i4g) is a cantina resident security researcher with extensive experience in smart contract audits and an established track record on Cantina's [leaderboard](https://cantina.xyz/leaderboard).

# Overview of Africoin
The Africoin contract is a basic ERC20 token with OZ extension and administrative minting capabilities. The contract follows a standard pattern for controlled token minting
with a clear separation between ownership (single owner) and operational roles (multiple admins).

**Core Features:**
- ERC20 Token: Named "**Africoin**" with symbol "**AFC**"
- Owner Control: Uses OpenZeppelin's Ownable pattern for access control
- Admin System: Multi-admin architecture where admins can mint tokens
- Minting: Only designated admins can mint new tokens to any address

**Key Functions:**
- `addAdmin()` - Owner adds new admins
- `removeAdmin()` - Owner removes admins
- `mint()` - Admins mint tokens to specified addresses
- `isAdmin()` - Check if address has admin privileges

**Architecture:**
- Inherits from OpenZeppelin's ERC20 and Ownable contracts
- Constructor mints initial supply to deployer
- Admin mapping tracks authorized minters
- Events emitted for admin additions/removals

##  Privileged Roles & Actors
The contract is owned. The owner can add admins with privilege to mint Africoin tokens at demand.

## Scope
* `Eth-smart-contract/src/Africoin.sol`
* `Eth-smart-contract/src/Africoin_flattened.sol`
* `Tron-smart-contract/contracts/AfriCoin.sol`
* `Tron-smart-contract/contracts/Migration.sol`

At commit [`b06d801`](https://github.com/AFRIONELTD/africoin-smart-contract/commit/b06d801430faa0007190201169ef4e60f1f74bda).

## Mitigation Review

The team's fixes were reviewed at commit [`1908f77`](https://github.com/AFRIONELTD/africoin-smart-contract/commit/1908f77c6aa6bc6d2eb54236d421a07bd840031e).

# Severity Classification Framework

| Severity               | Impact: High | Impact: Medium | Impact: Low |
| ---------------------- | ------------ | -------------- | ----------- |
| **Likelihood: High**   | :red_circle: Critical     | :orange_circle: High           | :yellow_circle: Medium      |
| **Likelihood: Medium** | :orange_circle: High         | :yellow_circle: Medium         | :large_blue_circle: Low         |
| **Likelihood: Low**    | :yellow_circle: Medium       | :large_blue_circle: Low            | :large_blue_circle: Low         |

----------

# Findings Summary

| |Title|Severity|Status|
|--|---|---|---|
|:yellow_circle:|**[M-01] Deployer is set as Owner instead of passing Owner address**|Medium|Fixed|
|:large_blue_circle:|**[L-01] Consider Ownable2Step instead of Ownable**|Low|Fixed|
|:large_blue_circle:|**[L-02] Owner can approve itself as admin to Mint**|Low|Fixed|

# :yellow_circle: [M-01] Deployer is set as Owner instead of passing Owner address
## Description
The contract constructor automatically sets the deployer (`msg.sender`) as both the owner and recipient of the initial token supply. This is an issue because the intended owner should be a different address (i.e. multisig) not the deployer of the contract.

```solidity
constructor(uint256 initialSupply) Ownable(msg.sender) ERC20("Africoin", "AFC") {
    _mint(msg.sender, initialSupply);
}
```
## Recommendation
Pass the owner address into the constructor param as seen below.
```solidity
constructor(uint256 initialSupply, address owner) Ownable(owner) ERC20("Africoin", "AFC") {
    _mint(owner, initialSupply);
}
```
## Status
Fixed at commit [`1908f77`](https://github.com/AFRIONELTD/africoin-smart-contract/commit/1908f77c6aa6bc6d2eb54236d421a07bd840031e).

# :large_blue_circle: [L-01] Consider Ownable2Step instead of Ownable
## Description
The Africoin contract [inherits from OpenZeppelin's Ownable contract](https://github.com/AFRIONELTD/africoin-smart-contract/blob/b06d801430faa0007190201169ef4e60f1f74bda/Eth-smart-contract/src/Africoin.sol#L13), which allows for immediate ownership transfers. This creates a risk where ownership could be accidentally transferred to an incorrect or inaccessible address, resulting in the contract becoming permanently locked without an owner.

```solidity
constructor(uint256 initialSupply) Ownable(msg.sender) ERC20("Africoin", "AFC") {
    _mint(msg.sender, initialSupply);
}
```

The Ownable2Step pattern from OpenZeppelin provides a more secure ownership transfer mechanism by requiring the new owner to accept the transfer in a separate transaction. This two-step process reduces the risk of accidental transfers to incorrect addresses.
## Recommendation
Use OpenZeppelin's Ownable2Step instead of Ownable.

## Status
Fixed at commit [`1908f77`](https://github.com/AFRIONELTD/africoin-smart-contract/commit/1908f77c6aa6bc6d2eb54236d421a07bd840031e).

# :large_blue_circle: [L-02] Owner can approve itself as admin to Mint
## Description
The current implementation allows the owner to add themselves as an admin through the `addAdmin()` function. While this doesn't introduce a direct security issue since the owner already has significant control over the contract and is trusted, it creates an inconsistency in the intended role separation between ownership and administrative functions.

```solidity
function addAdmin(address admin) public onlyOwner {
    require(admin != address(0), "Africoin: admin is the zero address");
    require(!_admins[admin], "Africoin: already an admin");
    _admins[admin] = true;
    emit AdminAdded(admin);
}
```

The owner can call `addAdmin(owner_address)` to gain minting privileges, which blurs the lines between ownership responsibilities and operational admin duties which is not an intended practice.

## Recommendation
Consider implementing explicit role separation by preventing the owner from becoming an admin:

```solidity
function addAdmin(address admin) public onlyOwner {
    require(admin != address(0), "Africoin: admin is the zero address");
    require(admin != owner(), "Africoin: owner cannot be admin");
    require(!_admins[admin], "Africoin: already an admin");
    _admins[admin] = true;
    emit AdminAdded(admin);
}
```
## Status
Fixed at commit [`1908f77`](https://github.com/AFRIONELTD/africoin-smart-contract/commit/1908f77c6aa6bc6d2eb54236d421a07bd840031e).
