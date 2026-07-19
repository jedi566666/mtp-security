# Montpellier ECU (MTP) Security Documentation

**Network:** Base  
**Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`  
**Version:** 3.0  
**Date:** 19 July 2026

> This repository contains a project-authored technical security review. It is not an independent third-party audit, certification, guarantee, or endorsement.

## Supported asset

| Asset | Network | Address | Status |
|---|---|---|---|
| Montpellier ECU (MTP) | Base | `0x50626097a780881d3dFf1Ff97579e6dAF965366B` | Active |

## Reporting a vulnerability

Please report suspected vulnerabilities privately before public disclosure. Include the affected component, reproduction steps, impact, and any relevant transaction hashes.

- Telegram: https://t.me/MTPOCCITANIE
- Personal project contact: @mehdisouissi
- Official X: https://x.com/JEDI566666

Do not send private keys, seed phrases, or other secrets.

## Scope

In scope for this repository:

- the verified MTP ERC-20 token source;
- its public ABI and bytecode identity as displayed by BaseScan;
- standard ERC-20 transfer and allowance behavior;
- documented on-chain metadata.

Out of scope unless separately reviewed:

- DEX routers, factories, pools and LP custody;
- front-end hosting, DNS and social accounts;
- wallet security and founder key management;
- third-party scanners, bridges, exchanges or listing services;
- market price, liquidity depth and investment performance.

## Disclosure principles

1. Evidence before claims.
2. No claim of a third-party audit without an independent auditor.
3. Public correction of material errors.
4. Clear separation between contract security and market/liquidity risk.
