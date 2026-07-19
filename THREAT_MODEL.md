# Montpellier ECU (MTP) Security Documentation

**Network:** Base  
**Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`  
**Version:** 3.0  
**Date:** 19 July 2026

> This repository contains a project-authored technical security review. It is not an independent third-party audit, certification, guarantee, or endorsement.

## Assets to protect

- correctness of balances and total supply;
- ability of holders to transfer tokens under standard ERC-20 rules;
- integrity of contract identity and public documentation;
- project wallets, liquidity positions and official communication channels.

## Trust boundaries

The token contract is only one part of the ecosystem. Trust boundaries exist between the token, users, wallets, DEX routers, pools, front ends, RPC providers, scanners, project operators and centralized hosting accounts.

## Threat scenarios

| ID | Scenario | Contract observation | Residual risk |
|---|---|---|---|
| T-01 | Buy succeeds but sell is blocked | No custom sell branch or pair-aware logic identified | Low in token code; pool/router behavior separate |
| T-02 | Hidden post-deployment mint | No public/external mint wrapper identified | Low in token code |
| T-03 | Owner blacklists wallets | No owner role or blacklist mapping identified | Low in token code |
| T-04 | Dynamic buy/sell tax | No fee calculation or tax recipient identified | Low in token code |
| T-05 | Trading can be disabled | No trading flag or pause mechanism identified | Low in token code |
| T-06 | Max-wallet/max-tx blocks exits | No limit variables or checks identified | Low in token code |
| T-07 | Proxy implementation is replaced | No proxy/delegatecall pattern identified | Low |
| T-08 | Reentrancy during transfer | No external call in transfer path | Low |
| T-09 | Arbitrary token confiscation | No privileged balance-editing function identified | Low |
| T-10 | Deployer key compromise | Full initial supply was minted to deployer | Operational; depends on distribution/custody |
| T-11 | Unlimited approval abuse | Standard ERC-20 allowance risk | User/integration risk |
| T-12 | Liquidity removal or shallow liquidity | Outside token contract | Ecosystem/market risk |
| T-13 | Front-end or social account compromise | Outside token contract | Operational risk |
| T-14 | False-positive security classification | Scanner decision outside token contract | Reputational/access risk |
| T-15 | Immutable contract cannot be patched | No upgradeability | Accepted design trade-off |

## Highest-priority mitigations

1. Obtain an independent audit or signed review from an external security provider.
2. Publish reproducible compiler settings and deployment transaction details.
3. Document wallet custody, treasury distribution and liquidity ownership.
4. Add automated transfer/allowance tests and static-analysis outputs to this repository.
5. Maintain a public incident and security changelog.
