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

# Baseline Architecture {#sec-baseline}

The baseline is the acquired estate 30 days after closing, after the Day-1 baseline was applied: endpoint detection, reset privileged credentials, multi-factor authentication on remote access and email, logs flowing to the acquirer's security operations centre and a connection zone with nine allowed flows [@day1-handbook-19-6]. Before closing, the external assessment had found 14 internet-exposed services and leaked credentials for 9 accounts, which the target closed as a deal condition.

# Target Architecture {#sec-target}

The target is the acquirer's own security architecture at the end of the third tranche: one workforce identity provider, one customer identity platform, the standard site template with point-to-point encryption terminals in every store, just-in-time privilege and monitoring of every device by one security operations centre [@day1-handbook-6-6] [@day1-handbook-8-6] [@day1-handbook-11-6].

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

Three gaps were bridged on Day 1 rather than closed: endpoint detection (T-04), central log collection (T-05) and the connection zone (T-06). They are bridging controls: they protect the acquirer while the eliminations they stand in for (the flat networks, the separate directory) wait for their tranche [@day1-handbook-2-6].

# Stakeholder Concerns and Impact {#sec-impact}

Store operations asked that no security change close a store; network work runs overnight, store by store [@day1-handbook-11-6]. The data protection officer asked that no customer account be merged on an unverified email; the solution of D-01 requires proof of control at the time of linking [@day1-handbook-8-6]. The acquired security team asked what happens to their roles; one of them becomes the domain security architect for stores and operational technology [@day1-handbook-2-6].

# Transition and Next Steps {#sec-next_steps}

Identity comes first: the removal of standing privilege and the customer account merge both depend on one workforce identity provider. The flat networks are rebuilt before the next PCI DSS assessment. The security roadmap places the work packages in the three integration tranches; the control matrix tracks the Annex A controls of the acquired estate on the way.
