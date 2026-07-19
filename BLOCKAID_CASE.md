# Montpellier ECU (MTP) Security Documentation

**Network:** Base  
**Contract:** `0x50626097a780881d3dFf1Ff97579e6dAF965366B`  
**Version:** 3.0  
**Date:** 19 July 2026

> This repository contains a project-authored technical security review. It is not an independent third-party audit, certification, guarantee, or endorsement.

## Case summary

- **Provider:** Blockaid
- **Ticket:** `#1326211`
- **Issue:** a warning/classification reported by the project as appearing in wallet and DEX-integrated interfaces and materially discouraging or preventing legitimate interaction with MTP.
- **Project position:** the warning appears inconsistent with the reviewed minimal token source, in which no common honeypot controls were identified.

## Actions completed

1. Submitted a developer/false-positive review through Blockaid's official reporting portal.
2. Supplied the official website, GitHub repository and community channels.
3. Supplied the verified Base contract address.
4. Performed and published this project-authored source review.
5. Preserved public screenshots and correspondence as evidence.

## Blockaid response

In the supplied email, Blockaid thanked the project for its transparency and stated that its review process requires a full independent audit report before a complete reassessment. The email cited reputable security firms as examples and stated that the case would be prioritized once an audit is available.

Evidence: `evidence/04_blockaid_response.png`.

## Why the warning matters

The warning is not merely cosmetic. When displayed directly in wallets or DEX interfaces, it can:

- cause users to abandon transactions;
- prevent ordinary market testing and community adoption;
- damage trust before users inspect the verified code;
- obstruct partnerships, listings and fundraising;
- create a feedback loop in which low activity reinforces the appearance of risk.

The project recognizes Blockaid's responsibility to protect users. The request is not to lower security standards, but to ensure that a severe classification is supported by an identifiable technical signal and that proportionate evidence can be considered for a new early-stage project.

## Next response strategy

The project should:

- acknowledge that this repository is not independent;
- provide the public repository and PDF;
- explain the concrete blocking impact of the warning;
- ask Blockaid to identify the specific technical or reputation signal that caused the classification;
- ask whether a smaller reputable independent auditor or a narrowly scoped signed assessment would satisfy their process;
- avoid claiming that source simplicity alone proves total ecosystem safety.

## Draft reply

**Subject: Follow-up to Ticket #1326211 - Montpellier ECU (MTP) Security Documentation and Request for Proportionate Reassessment**

Dear Blockaid Security Team,

Thank you for your response and for clarifying that an independent audit is required for a complete reassessment. We understand and respect Blockaid's mission to protect users, and we agree that independent assurance is stronger than a project-authored review.

Since our previous exchange, we have prepared a public security repository containing the verified contract source, a function-by-function technical review, threat modelling, a risk matrix, on-chain evidence, and a clear statement of the review's limitations. The MTP token contract is a minimal OpenZeppelin ERC-20 implementation: the fixed supply is minted once in the constructor, and our review found no custom blacklist, whitelist, transfer tax, sell restriction, owner-only trading control, post-deployment public mint function, proxy, delegatecall, or arbitrary external call.

We recognize that this documentation does not replace an independent audit. Montpellier ECU is, however, a very young community project with limited resources. A multi-thousand-dollar audit from a large firm is currently beyond our immediate budget, and requiring that expense before any technical clarification places the project in a difficult position.

The present warning is displayed in transaction interfaces used by our community. It is materially blocking the project: legitimate users abandon interactions, potential partners hesitate, and the project cannot develop the activity and resources needed to finance the very audit being requested.

Could you please help us with two points?

1. Identify, at least at a technical-category level, the signal that caused the current warning, so we can address it directly.
2. Confirm whether Blockaid would accept a narrowly scoped independent review from a smaller reputable smart-contract security provider, provided the report includes source/bytecode matching, transfer and sell testing, permission analysis, and a signed conclusion.

Security repository: https://github.com/jedi566666/mtp-security
Report PDF: https://github.com/jedi566666/mtp-security/blob/main/reports/MTP_Security_Analysis_Report_v3.0.pdf
Contract: 0x50626097a780881d3dFf1Ff97579e6dAF965366B on Base

We remain fully cooperative and are willing to provide deployment transactions, controlled transfer/swap evidence, compiler settings, and any other specific material your analysts require. We respectfully ask that the case remain open while we pursue a proportionate independent review.

Best regards,
Mehdi Souissi
Founder, Montpellier ECU (MTP)
Ticket #1326211
