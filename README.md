# MTP Security Center

<img src="https://github.com/jedi566666/MontpellierECU/raw/refs/heads/main/mtp-logo-official.png" alt="Montpellier ECU" width="72">

## MTP · Base · 2026-12-11

[![Base 8453](https://img.shields.io/badge/Base-8453-171717?labelColor=B99842)](https://basescan.org/token/0x50626097a780881d3dFf1Ff97579e6dAF965366B)

[TOKENOMICS](https://github.com/jedi566666/MontpellierECU/blob/main/TOKENOMICS.md) · [LIQUIDITY](https://github.com/jedi566666/MontpellierECU/blob/main/LIQUIDITY.md) · [SECURITY](https://github.com/jedi566666/MontpellierECU/blob/main/SECURITY.md) · [AUCTIONS](https://github.com/jedi566666/MontpellierECU/blob/main/AUCTIONS.md) · [UTILITY](https://github.com/jedi566666/MontpellierECU/blob/main/UTILITY.md) · [TRANSPARENCY](https://github.com/jedi566666/MontpellierECU/blob/main/TRANSPARENCY.md)

[MontpellierECU](https://github.com/jedi566666/MontpellierECU) · [mtp-listing-kit](https://github.com/jedi566666/mtp-listing-kit) · [mtp-security](https://github.com/jedi566666/mtp-security) · [mtp-blockchain-studio-community](https://github.com/jedi566666/mtp-blockchain-studio-community)


Public security documentation for Montpellier ECU (MTP), an ERC-20 token deployed on Base.

[![Network: Base](https://img.shields.io/badge/network-Base-0052FF)](https://base.org/)
[![Contract verified](https://img.shields.io/badge/source-verified-success)](https://basescan.org/address/0x50626097a780881d3dFf1Ff97579e6dAF965366B#code)
[![Review version](https://img.shields.io/badge/review-v3.0-D4AF37)](reports/MTP_Security_Analysis_Report_v3.0.pdf)

## Contract

- **Token:** Montpellier ECU
- **Symbol:** MTP
- **Network:** Base
- **Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`
- **Deployer/creator shown by BaseScan:** `0x320f6C7aaD64f6DAf91A853aAA5ceaE6fa740626`
- **Verified source:** https://basescan.org/address/0x50626097a780881d3dFf1Ff97579e6dAF965366B#code

## Review summary

The reviewed token contract is a minimal wrapper around OpenZeppelin's standard ERC-20 implementation. It mints `21,000,000 MTP` once in the constructor. The reviewed source contains no custom transfer override, owner role, blacklist, whitelist, transfer tax, trading switch, wallet limit, public post-deployment mint function, proxy, delegatecall, or arbitrary external call.

These observations apply only to the verified token source reviewed in this repository. They do not assess every external pool, router, wallet, website, operational process, private key, market condition, or third-party integration.

## Main report

- [Security Analysis Report v3.0 - PDF](reports/MTP_Security_Analysis_Report_v3.0.pdf)
- [Security Analysis Report v3.0 - editable DOCX](reports/MTP_Security_Analysis_Report_v3.0.docx)

The v3.0 report adds a formal methodology, function review, honeypot-indicator review, threat model, risk matrix, public-evidence register, Blockaid case context, traceability matrix, limitations, and a future security roadmap.

## Repository contents

- [`SECURITY.md`](SECURITY.md) - reporting policy and scope
- [`SECURITY_ANALYSIS.md`](SECURITY_ANALYSIS.md) - detailed technical analysis
- [`CONTRACT_REVIEW.md`](CONTRACT_REVIEW.md) - function-by-function review
- [`THREAT_MODEL.md`](THREAT_MODEL.md) - threat scenarios and mitigations
- [`RISK_MATRIX.md`](RISK_MATRIX.md) - consolidated findings
- [`ONCHAIN_VERIFICATION.md`](ONCHAIN_VERIFICATION.md) - public evidence and verification plan
- [`BLOCKAID_CASE.md`](BLOCKAID_CASE.md) - classification-review case summary and draft reply
- [`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md) - limits and open work
- [`CHANGELOG.md`](CHANGELOG.md) - version history
- [`source/MontpellierECU_verified_source.sol`](source/MontpellierECU_verified_source.sol) - reviewed verified-source package
- [`evidence/`](evidence/) - cleaned supporting figures

## Important distinction

This repository is a transparent, project-authored technical review. It is **not** an independent third-party audit, certification, guarantee, or endorsement. Blockaid requested an independent audit before a complete reassessment. MTP is publishing the available evidence while seeking a proportionate external review compatible with an early-stage community project's resources.

## Official project links

- Website: https://mtp-coin.netlify.app/
- Main repository: https://github.com/jedi566666/MontpellierECU
- Telegram: https://t.me/MTPOCCITANIE
- X: https://x.com/JEDI566666
