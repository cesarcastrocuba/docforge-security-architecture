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

## How the assessment was run {#sec-assessment}

Before closing, the acquirer could see only the data room, interviews and an external assessment [@day1-handbook-19-6]. The 30-day assessment was the first look from inside. It used what Day 1 had put in place rather than a questionnaire: endpoint detection gave the device and software inventory, the log collector showed what the estate logs, a directory export gave accounts and privileges, and five store visits covered the networks, terminals and back offices. The acquired security team took part in every interview; one of them is now the domain security architect for stores [@day1-handbook-2-6].

Each standard received one of three results: **met**, **bridged** (not met, but a Day-1 control holds the risk until the elimination it stands in for) or **gap** (not met, with a debt item, an owner and a date in a tranche).

<!-- standards -->

# Baseline Architecture {#sec-baseline}

The baseline is the acquired estate 30 days after closing, after the Day-1 baseline was applied: endpoint detection, reset privileged credentials, multi-factor authentication on remote access and email, logs flowing to the acquirer's security operations centre and a connection zone with nine allowed flows [@day1-handbook-19-6]. Before closing, the external assessment had found 14 internet-exposed services and leaked credentials for 9 accounts, which the target closed as a deal condition.

# Target Architecture {#sec-target}

The target is the acquirer's own security architecture at the end of the third tranche: one workforce identity provider, one customer identity platform, the standard site template with point-to-point encryption terminals in every store, just-in-time privilege and monitoring of every device by one security operations centre [@day1-handbook-6-6] [@day1-handbook-8-6] [@day1-handbook-11-6].

## The 18 critical standards {#sec-standards-result}

| Standard | Result | Building blocks |
| :--- | :--- | :--- |
| S-01 Endpoint detection on every device | Bridged | T-04 |
| S-02 Security logs collected centrally | Bridged | T-05 |
| S-03 Trust zones joined only through filtered, owned flows | Bridged | T-06 |
| S-04 One workforce identity per person, driven by human resources | Gap | A-01, A-02 |
| S-05 Multi-factor authentication for remote access, email and administration | Met (Day 1) | — |
| S-06 No standing privilege on servers and PCs | Gap | A-03 |
| S-07 Supplier access only through named accounts | Gap | A-04 |
| S-08 Customer credentials stored with a memory-hard hash | Gap | D-01 |
| S-09 Customer email verified before an account change | Gap | D-01 |
| S-10 Store networks on the standard site template | Gap | T-01 |
| S-11 Card data encrypted from the terminal to the provider | Gap | D-03, T-03 |
| S-12 Only supported software on internet-facing systems | Gap | A-05 |
| S-13 No administrative service exposed to the internet | Met (before closing) | — |
| S-14 Incident response plan covering the whole organization | Gap | B-03 |
| S-15 Security roles with an architect for each domain | Gap | B-02 |
| S-16 Backups of business applications isolated from the directory | Met | — |
| S-17 Vulnerabilities fixed within the standard's deadlines | Met | — |
| S-18 Asset inventory of devices and applications | Met (Day 1) | — |

: Result of the 30-day assessment against the 18 critical standards {#tbl-standards}

Five standards were met, three bridged and ten not met. The ten unmet standards break down into the 11 gaps of the building blocks below, because S-04 and S-11 each need two blocks while S-08 and S-09 share one [@day1-handbook-2-6]. Two of the met standards were met only because of work done for closing: the exposed services the target closed as a deal condition (S-13) and the multi-factor authentication enforced on Day 1 (S-05) [@day1-handbook-19-6].

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

Three gaps were bridged on Day 1 rather than closed: endpoint detection (T-04), central log collection (T-05) and the connection zone (T-06). They are bridging controls: they protect the acquirer while the eliminations they stand in for (the flat networks, the separate directory) wait for their tranche [@day1-handbook-2-6].

A bridging control is not free. The connection zone slows integrations that need a new flow, and endpoint detection on a flat network sees an attack but does not stop it spreading between store devices. Each bridge therefore has an end: the connection zone closes in the third tranche, the store networks are rebuilt in the second, and the directory's own logging is replaced when the directory is switched off.

# Stakeholder Concerns and Impact {#sec-impact}

Store operations asked that no security change close a store; network work runs overnight, store by store [@day1-handbook-11-6]. The data protection officer asked that no customer account be merged on an unverified email; the solution of D-01 requires proof of control at the time of linking [@day1-handbook-8-6]. The acquired security team asked what happens to their roles; one of them becomes the domain security architect for stores and operational technology [@day1-handbook-2-6].

The integration programme director asked that security not delay the tranches. The answer is the tranche gate: a security work package that is late holds its tranche, but nothing outside the gaps listed here may be raised as a new condition.

# Transition and Next Steps {#sec-next_steps}

Identity comes first: the removal of standing privilege depends on one workforce identity provider, and the customer account merge depends on the proof-of-control rule that the identity team designs with it. The flat networks are rebuilt before the next PCI DSS assessment. The security roadmap places the work packages in the three integration tranches; the control matrix tracks the Annex A controls of the acquired estate on the way.
