---
title: "Security Roadmap: Integrating the Acquired Chain"
subtitle: "From a Day-1 baseline to one security architecture in three tranches"
doc_type: "roadmap"
baseline: "Acquired estate behind a connection zone, with a Day-1 baseline and three bridging controls"
target: "One identity provider, one customer identity platform, the site template with P2PE in every store and one security operations centre"
horizon: "2024-Q4 to 2026-Q4"
language: "en"
date: "2024-12-13"
data:
  work_packages: "data/work_packages.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief security architect"
  reviewers:
    - "Integration programme director"
    - "Domain security architects"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2024-12-13"
      author: "Chief security architect"
      changes: "Security work packages in the three integration tranches"
---

# Context and Drivers {#sec-context_and_drivers}

The integration of Vantmoor runs over 24 months in three tranches [@day1-handbook-2-6]. The board required stores and the webshop to trade without interruption through closing, and the business needed email, collaboration and finance reporting across both organizations from the first week [@day1-handbook-19-6]. Security had to protect both estates from Day 1 and then bring the acquired estate onto the acquirer's architecture without slowing the tranches.

<!-- standards -->

# Baseline Architecture {#sec-baseline_architecture}

On Day 1 the acquired estate received endpoint detection, reset privileged credentials, multi-factor authentication on remote access and email, and log forwarding to the acquirer's security operations centre. A connection zone allowed nine flows: email routing, collaboration federation, finance reporting and six application integrations; a one-way trust let acquired users reach three acquirer applications [@day1-handbook-19-6].

# Target Architecture {#sec-target_architecture}

At the end of the third tranche the acquired stores, staff and customers use the acquirer's security architecture: one workforce identity provider with the acquired directory switched off [@day1-handbook-6-6], one customer identity platform [@day1-handbook-8-6], the site template with validated point-to-point encryption terminals [@day1-handbook-11-6] and no connection zone, because there is one estate.

# Gap Analysis {#sec-gap_analysis}

The gap assessment against the 18 critical standards found 11 gaps; three received bridging controls on Day 1 [@day1-handbook-2-6]. The gap analysis lists them by domain; each became a work package below.

# Transition Plateaus {#sec-transition_plateaus}

## T1 Stable Day 1 {#sec-plateau-t1}

The acquired estate is monitored and contained: endpoint detection at 99%, internet exposure at none, nine flows through the connection zone [@day1-handbook-19-6].

## T2 Shared Commerce {#sec-plateau-t2}

One workforce identity, the customer accounts merged after proof of control, standing privilege removed and the stores on the site template.

## T3 Consolidated Operations {#sec-plateau-t3}

The webshop is retired, the acquired directory is switched off and the connection zone is closed.

# Work Packages {#sec-work_packages}

<!-- roadmap-plan -->

# Dependencies and Risks {#sec-dependencies_and_risks}

| Risk | Mitigation |
| :--- | :--- |
| A credential reset breaks an unrecorded dependency | Discover service accounts from sign-in logs and scheduled tasks before any reset; staged resets with named application owners [@day1-handbook-19-6] |
| A widened flow lets a compromise cross the estates | Widen the connection zone only when the tranche's checks pass |
| Account linking creates a takeover path | Proof of control of the email at the time of linking [@day1-handbook-8-6] |
| Store network work closes a store | Overnight changes, store by store [@day1-handbook-11-6] |

: Dependencies and risks {#tbl-risks}

On the third day after closing, the reset of privileged credentials included a service account that distributed nightly price and promotion files to the 40 acquired stores. The stores opened with the previous day's prices, and staff applied discounts by hand for about four hours [@day1-handbook-19-6]. The first risk above is that lesson.

# Governance {#sec-governance}

The chief information security officer approves each widening of the connection zone. The security work packages report to the integration programme board with the tranches; a tranche is not closed while its security work package is open.
