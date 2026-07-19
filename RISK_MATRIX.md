# Montpellier ECU (MTP) Security Documentation

**Network:** Base  
**Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`  
**Version:** 1.0  
**Date:** 19 July 2026

> This repository contains a project-authored technical security review. It is not an independent third-party audit, certification, guarantee, or endorsement.

## Consolidated risk matrix

| ID | Area | Severity | Likelihood | Status | Evidence / rationale |
|---|---|---:|---:|---|---|
| R-01 | Hidden sell restriction | Low | Unlikely | Not identified | No custom transfer or pair-aware logic |
| R-02 | Hidden mint | Low | Unlikely | Not identified | Only constructor calls internal `_mint`; no wrapper |
| R-03 | Blacklist/whitelist | Low | Unlikely | Not identified | No mapping or conditional transfer check |
| R-04 | Transfer tax | Low | Unlikely | Not identified | Standard `_update`; no fee recipient |
| R-05 | Privileged administration | Low | Unlikely | Not identified | No Ownable/AccessControl or admin functions |
| R-06 | Proxy upgrade takeover | Low | Unlikely | Not identified | No proxy or delegatecall |
| R-07 | Reentrancy in transfer path | Low | Unlikely | Not identified | No external call in transfer flow |
| R-08 | Standard allowance misuse | Medium | Possible | Inherent ERC-20 risk | Unlimited approvals and approval ordering require user care |
| R-09 | Supply/key concentration | Medium | Possible | Requires ongoing transparency | Full initial supply minted to deployer |
| R-10 | Low liquidity / high price impact | High market impact | Likely in early stage | Open | Screenshot shows very low liquidity in MTP/WETH market |
| R-11 | No independent assurance | Medium assurance gap | Certain | Open | Current report is project-authored |
| R-12 | Contract immutability | Low/Medium | Possible impact | Accepted | No upgrade or emergency pause |
| R-13 | Scanner false-positive impact | High project impact | Observed | Open | Blockaid warning reported as blocking wallet/DEX interactions |

## Severity interpretation

Severity is contextual. "High market impact" does not mean a high-severity smart-contract vulnerability. It means the condition may materially affect users or the project through price impact, access, or confidence.
