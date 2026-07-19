# Montpellier ECU (MTP) Security Documentation

**Network:** Base  
**Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`  
**Version:** 1.0  
**Date:** 19 July 2026

> This repository contains a project-authored technical security review. It is not an independent third-party audit, certification, guarantee, or endorsement.

## 1. Executive summary

The reviewed source is a minimal ERC-20 token implementation. `MontpellierECU` inherits OpenZeppelin `ERC20` and adds only a constructor. The constructor sets the name and symbol and mints 21,000,000 tokens, adjusted for 18 decimals, to the deploying address.

No critical, high, or medium-severity vulnerability was identified in the project-specific token code during this manual source review. No custom honeypot mechanism was identified. The report records two material non-code limitations: the absence of an independent audit and the need to treat low liquidity and holder concentration as ecosystem risks rather than smart-contract vulnerabilities.

## 2. Scope and methodology

Reviewed materials:

- verified Solidity source supplied by the project;
- OpenZeppelin ERC-20 implementation included in that verified source;
- BaseScan screenshots showing source verification and an Exact Match;
- BaseScan ABI and constructor display;
- DexScreener evidence for the MTP/WETH market;
- Blockaid correspondence supplied by the project.

Methods:

- manual source inspection;
- inheritance and permission analysis;
- control-flow review of transfer, approval, mint and burn internals;
- search for common malicious-token patterns;
- review of available public on-chain evidence.

Not performed:

- formal verification;
- fuzzing or invariant testing in this version;
- independent reproduction of bytecode from compiler settings;
- audit of DEX pools or operational key security;
- economic or legal review.

## 3. Contract design

```solidity
contract MontpellierECU is ERC20 {
    constructor() ERC20("Montpellier ECU", "MTP") {
        _mint(msg.sender, 21_000_000 * 10 ** decimals());
    }
}
```

The project-specific code has no state variables and no callable functions beyond those inherited from the standard ERC-20 base.

## 4. Supply model

- Initial and total mint: 21,000,000 MTP.
- Mint recipient: deployer (`msg.sender`) at construction.
- Default decimals: 18.
- Post-deployment mint entry point: none identified.
- Public burn entry point: none identified.

The inherited `_mint` and `_burn` functions are internal. In this deployed subclass, `_mint` is called only by the constructor, and `_burn` is not exposed.

## 5. Transfer behavior

`transfer` and `transferFrom` use OpenZeppelin's standard flow. `_transfer` validates non-zero addresses and delegates balance updates to `_update`. The subclass does not override `_update`, so no project-specific tax, blacklist, trading lock, pair detection or conditional sell revert is inserted.

## 6. Permissions

The reviewed contract does not inherit `Ownable`, `AccessControl`, or another administrative framework. No privileged function is defined in the subclass. This reduces administrative attack surface but also means contract behavior cannot be patched or upgraded after deployment.

## 7. Honeypot indicators

Not identified in reviewed source:

- conditional sell rejection;
- pair-specific transfer rules;
- owner-controlled blacklist;
- whitelist-only selling;
- hidden or dynamic tax;
- max-wallet or max-transaction enforcement;
- trading-enable flag;
- mutable router or pair address;
- external callback during token transfers;
- proxy or delegatecall;
- post-deployment public mint.

## 8. Standard ERC-20 risks

The token retains ordinary ERC-20 allowance behavior. Users should treat unlimited approvals carefully and revoke approvals that are no longer needed. The interface documentation also notes the well-known transaction-ordering concern when changing an allowance directly from one non-zero value to another. These are standard integration risks, not MTP-specific hidden controls.

## 9. Findings

### MTP-01 - Independent audit not yet available
**Severity:** Informational / assurance limitation  
**Status:** Open

The present review is authored by the project and cannot provide independent assurance. An external auditor should reproduce compilation, test transfers and swaps, and issue an independent report.

### MTP-02 - Deployer initially received the full supply
**Severity:** Informational / governance and distribution risk  
**Status:** Acknowledged

The constructor assigns the entire supply to the deployment account. This is transparent in the source but creates operational and concentration risks depending on subsequent distribution and key custody.

### MTP-03 - No upgrade or emergency pause
**Severity:** Informational / design trade-off  
**Status:** Accepted by design

The immutable minimal design prevents privileged changes and emergency freezing. It also prevents patching the token contract if a future issue is discovered.

### MTP-04 - Liquidity depth is an ecosystem risk
**Severity:** Informational / market risk  
**Status:** Ongoing

Available screenshots show very low liquidity in at least one market. Low liquidity may cause high price impact and volatile displayed valuations. This is not evidence of token-contract honeypot logic.

## 10. Conclusion

During this project-authored review of the supplied verified source, no evidence of blacklist mechanisms, sell restrictions, transfer taxes, hidden post-deployment minting, owner-only trading controls, proxy upgradeability, delegatecall, or arbitrary external calls was identified. This conclusion is narrow, evidence-based, and does not replace independent third-party assurance.
