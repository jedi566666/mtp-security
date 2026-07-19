# Montpellier ECU (MTP) Security Documentation

**Network:** Base  
**Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`  
**Version:** 1.0  
**Date:** 19 July 2026

> This repository contains a project-authored technical security review. It is not an independent third-party audit, certification, guarantee, or endorsement.

## Contract identity

- Base contract: `0x50626097a780881d3dFf1Ff97579e6dAF965366B`
- Explorer: https://basescan.org/address/0x50626097a780881d3dFf1Ff97579e6dAF965366B
- Creator displayed in supplied BaseScan evidence: `0x320f6C7aaD64f6DAf91A853aAA5ceaE6fa740626`
- Token name: Montpellier ECU
- Symbol: MTP
- Decimals: 18
- Constructor mint: 21,000,000 MTP

## Source verification evidence

The supplied BaseScan screenshots display:

- **Source Code Verified**;
- **Exact Match**;
- contract name `MontpellierECU`;
- compiler `v0.8.30+commit.73712a01`;
- optimization enabled, 200 runs;
- Cancun EVM version;
- MIT license;
- the constructor mint statement.

Evidence files:

- `evidence/02_basescan_verified_overview.png`
- `evidence/03_verified_source_constructor.png`
- `source/MontpellierECU_verified_source.sol`

## Market evidence

The supplied DexScreener screenshot shows an MTP/WETH market on Base via QuickSwap V2 and visible buy/sell transactions. It also displays a very-low-liquidity warning. This evidence demonstrates observable market activity, but it is not a substitute for controlled sell tests or an audit of the pool contract.

- Pair/LP address recorded by the project: `0xBfdb1D822aC316669D65A417edEed7EAD24017b5`
- Evidence: `evidence/01_market_and_source.png`

## Verification still to add

The following items should be added in a later release once independently collected and checked:

- exact deployment transaction hash;
- runtime bytecode hash and reproducible compilation output;
- controlled wallet-to-wallet transfer transaction;
- controlled buy and sell transaction hashes;
- current holder distribution snapshot;
- pool factory, token ordering, reserves and LP ownership proof;
- automated static-analysis and test reports.

No unknown transaction hash is invented in this version.
