---
title: "Gap Analysis: Security of the Acquired Chain"
doc_type: "gap-analysis"
subtitle: "The acquired estate 30 days after closing against the acquirer's critical standards"
scope: "Security building blocks of the acquired chain: people and process, identity, customer data, applications, store networks and monitoring"
baseline_date: "2024-12-01"
target_date: "2026-10-30"
version: "1.0.0"
status: "Approved"
owner: "Chief security architect"
language: "en"
date: "2024-12-06"
data:
  blocks: "data/blocks.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief security architect"
  reviewers:
    - "Integration programme director"
    - "Domain security architects"
    - "Security operations"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2024-12-06"
      author: "Chief security architect"
      changes: "Gap assessment of the first 30 days: 11 debt items, 3 bridging controls, work packages aligned to the tranches"
---

# Purpose and Scope {#sec-purpose_scope}

Quillmere closed the acquisition of Vantmoor Stores on 1 November 2024: 40 stores, about 46 applications, one directory, a webshop with 1.4 million customer accounts, flat store networks, endpoint detection on about 61% of devices and a security team of three [@day1-handbook-19-6]. In its first 30 days, the security team assessed the acquired estate against the 18 critical standards of the acquirer [@day1-handbook-2-6]. This analysis records the result at the level of building blocks; each gap feeds a security work package aligned with the integration tranches.

The 18 standards, the debt items and their dates are held in the security debt register; the names and dates below are illustrative [@day1-assumptions].

<!-- standards -->

## How the assessment was run {#sec-assessment}

Before closing, the acquirer could see only the data room, interviews and an external assessment [@day1-handbook-19-6]. The 30-day assessment was the first look from inside. It used what Day 1 had put in place rather than a questionnaire: endpoint detection gave the device and software inventory, the log collector showed what the estate logs, a directory export gave accounts and privileges, and five store visits covered the networks, terminals and back offices. The acquired security team took part in every interview; one of them is now the domain security architect for stores [@day1-handbook-2-6].

Each standard received one of two results: **met**, or **gap** (not met, with a debt item, an owner and a date in a tranche). A gap is **bridged** when a control put in place on Day 1 holds its risk until the work package closes it.

# Baseline Architecture {#sec-baseline}

The baseline is the acquired estate 30 days after closing, after the Day-1 baseline was applied: endpoint detection, reset privileged credentials, multi-factor authentication on remote access and email, logs flowing to the acquirer's security operations centre and a connection zone with nine allowed flows [@day1-handbook-19-6]. Before closing, the external assessment had found 14 internet-exposed services and leaked credentials for 9 accounts, which the target closed as a deal condition.

# Target Architecture {#sec-target}

The target is the acquirer's own security architecture at the end of the third tranche: one workforce identity provider, one customer identity platform, the standard site template with point-to-point encryption terminals in every store, just-in-time privilege and monitoring of every device by one security operations centre [@day1-handbook-6-6] [@day1-handbook-8-6] [@day1-handbook-11-6].

# Result Against the 18 Critical Standards {#sec-standards-result}

| Standard | Result | Building blocks |
| :--- | :--- | :--- |
| S-01 Endpoint detection on at least 98% of endpoints and servers, every exception listed with a replacement date | Met (deployed on Day 1, 99% in three weeks) | T-03 |
| S-02 Security logs collected centrally | Met (Day 1; the hosting partner forwards the webshop's logs) | T-04 |
| S-03 Estates joined only through filtered, owned flows | Met (connection zone) | — |
| S-04 One workforce identity per person, driven by human resources | Gap, bridged | A-01, A-02 |
| S-05 Multi-factor authentication for remote access and email | Met (Day 1) | — |
| S-06 No standing privilege on servers and PCs | Gap, bridged | A-03 |
| S-07 Supplier access only through named accounts | Gap | A-04 |
| S-08 Customer credentials stored with a memory-hard hash | Gap | D-01 |
| S-09 Customer email verified before an account change | Gap | D-01 |
| S-10 Store networks on the standard site template | Gap, bridged | T-01 |
| S-11 Card data encrypted from the terminal to the provider | Gap | D-03, T-02 |
| S-12 Only supported software on internet-facing systems | Gap: the webshop's platform is out of vendor support; no bridge on Day 1 | A-05 |
| S-13 No administrative service exposed to the internet | Met (before closing) | — |
| S-14 Incident response plan for the whole organization, exercised | Gap | B-03 |
| S-15 Security roles with an architect for each domain | Gap | B-02 |
| S-16 Backups of business applications isolated from the directory | Met | — |
| S-17 Internet-facing systems scanned, findings fixed within deadlines | Met (external scan; patches that no longer exist for the webshop count under S-12) | — |
| S-18 Inventory of endpoints and servers with an owner | Met (from endpoint detection) | — |

: Result of the 30-day assessment against the 18 critical standards {#tbl-standards}

Eight standards were met and ten were not. The ten unmet standards break down into the 11 gaps of the building blocks below: S-04 and S-11 each need two blocks, while S-08 and S-09 share one [@day1-handbook-2-6]. Three gaps were bridged on Day 1 [@day1-handbook-2-6]: the separate directory (A-01) by a trust limited to three acquirer applications and the directory's logs in the acquirer's security operations centre, standing privilege (A-03) by the reset of privileged credentials in the first three days and alerts on privileged sign-ins, and the flat store networks (T-01) by endpoint detection and the connection zone, which keeps the stores out of the acquirer's networks. Six of the eight met standards were met only because of work done for closing: the exposed services the target closed as a deal condition (S-13), and what Day 1 installed, namely detection and the inventory it yields (S-01, S-18), log collection (S-02), the connection zone (S-03) and multi-factor authentication (S-05) [@day1-handbook-19-6]. Without the Day-1 programme the acquired chain would have met two of 18.

## The gap without a bridge {#sec-webshop}

The webshop (A-05) is the most exposed of the gaps that nothing bridges. It has to stay on the internet, it holds 1.4 million customer accounts, and its platform no longer receives security patches from its vendor. It will stay so until January 2026, when it is switched off after its customers have moved. Replacing the platform for that time was rejected, because the replacement would be ready only shortly before the retirement. Two interim measures reduce the risk [@day1-assumptions]: an external scan every month, which began in December 2024, and the acquirer's web application firewall in front of the shop by 31 January 2025, after the peak season, as part of SW-02. A firewall blocks known attacks and repairs nothing, so the gap stays open and the chief information security officer accepts the remaining risk in the control matrix. The partner's servers do not run the endpoint agent: they are on the exception list of S-01, outside the connection zone, and the partner has forwarded their web, application and administrator logs to the log collector since Day 1.

That acceptance does not settle PCI DSS. Customers pay on the page of Vantmoor's payment provider, so the shop holds no card data, but the server that sends them there must be patched too [@day1-pci-redirect]. Vantmoor, as the merchant, attests to its card-acquiring bank, and by 31 January 2025 it asks the bank to accept a compensating control for the missing patches; the control matrix describes it. By the same date the partner's contract gains the data processing terms that GDPR Article 28 requires and that it lacks today [@day1-assumptions].

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

The Day-1 controls (T-03, T-04) appear as blocks present in both the baseline and the target; the connection zone is not a block, because it exists only between the estates and closes in the third tranche.

A bridge is not free. The connection zone slows integrations that need a new flow; endpoint detection on a flat network sees an attack but does not stop it spreading between store devices; a trust from the acquirer to the acquired directory lets anyone who controls that directory reach three acquirer applications. Each bridge therefore has an end: the store networks are rebuilt by the end of June 2025, standing privilege is removed by the end of 2025, and the trust ends when the directory is switched off in the third tranche.

# Stakeholder Concerns and Impact {#sec-impact}

Store operations asked that no security change close a store; network work runs overnight, store by store [@day1-handbook-11-6]. The data protection officer asked that no customer account be merged on an unverified email; the solution of D-01 requires proof of control at the time of linking [@day1-handbook-8-6]. The acquired security team asked what happens to their roles; one of them becomes the domain security architect for stores and operational technology [@day1-handbook-2-6].

The integration programme director asked that security not delay the tranches. The answer is the tranche gate: a security work package that is late holds its tranche, but nothing outside the gaps listed here may be raised as a new condition.

# Transition and Next Steps {#sec-next_steps}

Two orders matter. Standing privilege is removed in the acquired directory in the second tranche although the directory is switched off later: about 19 months is too long to leave the paths to administrator rights open [@day1-handbook-6-6] [@day1-handbook-7-6]. The customer account merge must finish before the acquired platform's contract ends, 14 months after closing [@day1-handbook-8-6]. The flat networks are rebuilt by the end of June 2025, before the PCI DSS assessment at the end of July. The security roadmap places the work packages in the three integration tranches; the control matrix tracks the Annex A controls of the acquired estate on the way.
