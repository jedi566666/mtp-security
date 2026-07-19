# Montpellier ECU (MTP) Security Documentation

**Network:** Base  
**Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`  
**Version:** 1.0  
**Date:** 19 July 2026

> This repository contains a project-authored technical security review. It is not an independent third-party audit, certification, guarantee, or endorsement.

## Project-specific contract

### Constructor

```solidity
constructor() ERC20("Montpellier ECU", "MTP") {
    _mint(msg.sender, 21_000_000 * 10 ** decimals());
}
```

**Purpose:** set immutable token metadata and create the supply.  
**Access:** constructor only; cannot be called after deployment.  
**External calls:** none.  
**Finding:** no issue identified.

## Inherited public interface

### `name()` / `symbol()` / `decimals()`
Read-only metadata. `decimals()` returns the OpenZeppelin default of 18 because the subclass does not override it.

### `totalSupply()` / `balanceOf()`
Read-only supply and balance queries backed by private mappings and `_totalSupply`.

### `transfer(to, value)`
- obtains the caller using `_msgSender()`;
- calls `_transfer`;
- returns `true`;
- has no project-specific fee or branch.

### `approve(spender, value)`
Standard allowance assignment. Rejects the zero spender through `_approve`. Users remain responsible for approval hygiene.

### `transferFrom(from, to, value)`
Spends allowance, then executes the same standard transfer path. Infinite allowance is preserved when set to `type(uint256).max`, matching the included OpenZeppelin implementation.

## Inherited internal logic

### `_transfer(from, to, value)`
Rejects zero sender and zero receiver, then calls `_update`. The function itself is not overridden.

### `_update(from, to, value)`
Handles transfer, mint and burn accounting. In normal transfers, the sender balance is checked, reduced, and the receiver balance increased. No tax recipient, blacklist lookup, pair comparison, time check, maximum-wallet condition or privileged bypass exists in the reviewed path.

### `_mint(account, value)`
Internal only. The project subclass invokes it once in the constructor. No external or public wrapper was identified.

### `_burn(account, value)`
Internal only and not exposed by the project subclass.

### `_approve` / `_spendAllowance`
Standard allowance storage and spending logic. No project-specific spender whitelist or forced approvals were identified.

## Permission and architecture checks

| Mechanism | Result |
|---|---|
| Ownable / owner role | Not present |
| AccessControl roles | Not present |
| Public mint | Not present |
| Public burn | Not present |
| Pause/unpause | Not present |
| Blacklist/whitelist | Not present |
| Tax collector | Not present |
| Router/pair storage | Not present |
| Proxy storage slots | Not present |
| Delegatecall | Not present |
| Assembly | Not present |
| Arbitrary external call | Not present |

## Compiler note

The source pragma is `^0.8.24`. The supplied BaseScan screenshot displays compiler `v0.8.30+commit.73712a01`, optimization enabled with 200 runs, Cancun EVM version, and an Exact Match. A caret pragma permits compilation with compatible 0.8.x versions at or above 0.8.24.
