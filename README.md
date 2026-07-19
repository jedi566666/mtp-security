# MTP Security Center

Public security documentation for Montpellier ECU (MTP), an ERC-20 token deployed on Base.

## Contract

- **Token:** Montpellier ECU
- **Symbol:** MTP
- **Network:** Base
- **Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`
- **Deployer/creator shown by BaseScan:** `0x320f6C7aaD64f6DAf91A853aAA5ceaE6fa740626`
- **Verified source:** https://basescan.org/address/0x50626097a780881d3dFf1Ff97579e6dAF965366B#code

## Review summary

The reviewed token contract is a minimal wrapper around OpenZeppelin's standard ERC-20 implementation. It mints `21,000,000 MTP` once in the constructor. The reviewed source contains no custom transfer override, owner role, blacklist, whitelist, transfer tax, trading switch, wallet limit, public mint function, proxy, delegatecall, or arbitrary external call.

These observations apply to the verified token source reviewed in this repository. They do not assess every external pool, router, wallet, website, operational process, private key, or third-party integration.

## Contents

- [`SECURITY.md`](SECURITY.md) - reporting policy and scope
- [`SECURITY_ANALYSIS.md`](SECURITY_ANALYSIS.md) - detailed technical analysis
- [`CONTRACT_REVIEW.md`](CONTRACT_REVIEW.md) - function-by-function review
- [`THREAT_MODEL.md`](THREAT_MODEL.md) - threat scenarios
- [`RISK_MATRIX.md`](RISK_MATRIX.md) - consolidated findings
- [`ONCHAIN_VERIFICATION.md`](ONCHAIN_VERIFICATION.md) - public evidence
- [`BLOCKAID_CASE.md`](BLOCKAID_CASE.md) - classification-review case summary
- [`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md) - limits and open work
- [`CHANGELOG.md`](CHANGELOG.md) - version history
- [`reports/MTP_Security_Analysis_Report_v1.0.pdf`](reports/MTP_Security_Analysis_Report_v1.0.pdf) - formatted report

## Important distinction

This repository is a transparent, project-authored security review. Blockaid requested an independent audit from a reputable security firm before a complete reassessment. MTP is documenting the contract publicly while seeking an external review compatible with an early-stage community project's resources.
