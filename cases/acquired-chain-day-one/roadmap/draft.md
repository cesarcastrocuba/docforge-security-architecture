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

Quillmere closed the acquisition of Vantmoor Stores on 1 November 2024: 40 stores, about 46 applications, one directory, a webshop with 1.4 million customer accounts, a supplier portal, flat store networks, endpoint detection on about 61% of devices and a security team of three [@day1-handbook-19-6]. The integration runs over 24 months in three tranches [@day1-handbook-2-6]. This roadmap places the security work of the integration in those tranches.

Four drivers shape it:

- **Trading continues.** Stores and the webshop trade without interruption; stores tolerate two hours offline at most, so store work runs overnight [@day1-handbook-6-6].
- **The business works together from week one.** Email, collaboration and finance reporting cross both organizations from the first week [@day1-handbook-19-6].
- **The acquirer must not inherit a compromise.** Detection on the acquired estate came before any connection, and every widening of the connection waits for checks.
- **Deadlines outside security.** The acquired customer platform's contract ends 14 months after closing [@day1-handbook-8-6], and the next PCI DSS assessment includes the acquired stores [@day1-handbook-11-6].

<!-- standards -->

# Baseline Architecture {#sec-baseline_architecture}

The baseline is the acquired estate on 1 December 2024, 30 days after closing. On Day 1 it received endpoint detection on all endpoints and servers, reset privileged credentials, multi-factor authentication on remote access and email, and log forwarding to the acquirer's security operations centre [@day1-handbook-19-6]. @fig-zone shows how the two estates are joined.

```diagram
type: c4-container
id: fig-zone
title: "The estates on Day 1: joined only through the connection zone"
alt: "Two estates. The acquirer estate holds the security operations centre, the connection zone and the acquirer applications with email and collaboration. The acquired estate holds the log collector with endpoint detection, the acquired directory and the acquired applications and webshop. The connection zone, run by the acquirer, allows nine flows: email routing, collaboration federation, finance reporting and six application integrations; a one-way trust lets acquired users reach three acquirer applications. Logs and detections from the acquired estate flow to the security operations centre."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: acquirer, label: "Acquirer estate", contains: [soc, zone, apps]}
  - {id: acquired, label: "Acquired estate", contains: [collector, dir, aapps]}
elements:
  - {id: soc, kind: container, label: "Security operations centre", technology: "Acquirer SOC", description: "Monitors both estates", at: [0, 0]}
  - {id: zone, kind: container, label: "Connection zone", technology: "Filtered, logged", description: "Nine allowed flows", at: [0, 1]}
  - {id: apps, kind: container, label: "Acquirer applications", technology: "Email, collaboration, finance", description: "Three reachable by acquired users", at: [0, 2]}
  - {id: collector, kind: container, label: "Log collector", technology: "With endpoint detection", description: "99% of devices in three weeks", at: [1, 0]}
  - {id: dir, kind: container, label: "Acquired directory", technology: "Privileged credentials reset", description: "One-way trust only", at: [1, 1]}
  - {id: aapps, kind: container, label: "Acquired applications", technology: "About 46, webshop, portal", description: "Six integrations allowed", at: [1, 2]}
relations:
  - {from: collector, to: soc, label: "Logs, detections", technology: "TLS"}
  - {from: dir, to: zone, label: "One-way trust", technology: "Kerberos"}
  - {from: aapps, to: zone, label: "Integrations", technology: "HTTPS"}
  - {from: zone, to: apps, label: "Allowed flows", technology: "HTTPS, SMTP"}
```

The connection zone keeps the estates apart: nothing crosses except the nine flows, and every flow has an owner and a check it passed. It is also one of the bridges that hold three gaps until their packages close them: the flat store networks (with endpoint detection), the separate directory (with the trust limited to three applications and its logs in the security operations centre) and standing privilege (with the Day-1 reset and alerts on privileged sign-ins) [@day1-handbook-2-6].

# Target Architecture {#sec-target_architecture}

At the end of the third tranche the acquired stores, staff and customers use the acquirer's security architecture:

- one workforce identity provider driven by human resources, with the acquired directory switched off after 30 days without authentication traffic [@day1-handbook-6-6];
- one customer identity platform, with acquired accounts merged only after proof of control of the email [@day1-handbook-8-6];
- the site template with validated point-to-point encryption terminals in every store [@day1-handbook-11-6];
- just-in-time privilege instead of standing administrator rights [@day1-handbook-7-6];
- one security operations centre, and no connection zone, because there is one estate.

# Gap Analysis {#sec-gap_analysis}

The gap assessment against the 18 critical standards found 11 gaps; three received bridging controls on Day 1 [@day1-handbook-2-6]. The gap analysis lists them by building block, and the control matrix shows the Annex A controls behind them. Each of the 11 gaps belongs to exactly one work package below. Four Annex A controls outside the 18 standards have no package yet: masked test data is proposed for SW-04 and classification for SW-03.

# Transition Plateaus {#sec-transition_plateaus}

## T1 Stable Day 1 {#sec-plateau-t1}

Months 0 to 6, November 2024 to April 2025. Packages are placed in the plateau whose gate they must pass; several start earlier. The acquired estate is monitored and contained: endpoint detection at 99%, internet exposure at none, nine flows through the connection zone [@day1-handbook-19-6]. The federated practice takes in the acquired security team, and the joint incident response plan replaces the retainer-only arrangement. **Gate:** no open critical detection on the acquired estate, every flow in the zone owned and reviewed, service accounts of the acquired directory inventoried.

## T2 Shared Commerce {#sec-plateau-t2}

Months 6 to 15, May 2025 to January 2026. Identity, privilege, customers and stores move onto the acquirer's architecture. The connection zone widens as each package passes its checks: acquired users reach more acquirer applications as their identities move to the one provider, and stores join the acquirer's store services as each is rebuilt on the site template. **Gate:** acquired stores on the template, customer accounts merged before the contract ends, standing privilege removed, restore tests passed for the applications that remain.

## T3 Consolidated Operations {#sec-plateau-t3}

Months 15 to 24, February to October 2026. The webshop is retired once its customers have moved and the acquired platform's contract has ended at month 14 [@day1-handbook-8-6], the acquired directory is switched off after 30 days without authentication traffic, around month 19 [@day1-handbook-6-6], and the connection zone is closed. **Gate:** no authentication traffic on the acquired directory for 30 days, no flow left in the zone.

# Work Packages {#sec-work_packages}

<!-- roadmap-plan -->

Two orders shape the packages. First, risk before tidiness: standing privilege is removed in the acquired directory in T2 (SW-05) although the directory is switched off around month 19, because 19 months is too long to leave paths to administrator rights open [@day1-handbook-7-6]. Second, the connection zone cannot close while acquired users still sign in to the acquired directory, so SW-08 cannot finish before SW-03; the plan records only start dependencies, so the T3 gate checks it. SW-07 answers continuity gaps of the control matrix (A.5.30, A.8.13, A.8.14) rather than one of the 18 standards.

| Package | Effort and cost | Basis |
| :--- | :--- | :--- |
| SW-01 and SW-02, Day-1 programme | About 1.3 million euros over the first six months, including licences, the retainer and a temporary team of eight | [@day1-handbook-19-6] |
| SW-03 One workforce identity | Part of a 20-month consolidation of about 9,000 days across both organizations | [@day1-handbook-6-6] |
| SW-04 Customer account merge | About 11 months and 1,400 days | [@day1-handbook-8-6] |
| SW-05 Standing privilege | Part of an eight-month programme of about 1,600 days | [@day1-handbook-7-6] |
| SW-06 Site template and P2PE | Seven months, about 1.1 million euros | [@day1-handbook-11-6] |

: Effort and cost of the largest packages {#tbl-effort}

SW-03 and SW-05 are estate-wide programmes of which the acquired estate is one part; their figures are for the whole programme.

# Dependencies and Risks {#sec-dependencies_and_risks}

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| A credential reset breaks an unrecorded dependency | High: happened on Day 3 | High | Discover service accounts from sign-in logs and scheduled tasks before any reset; staged resets with named application owners [@day1-handbook-19-6] |
| A widened flow lets a compromise cross the estates | Low | High | Widen the connection zone only when the tranche's checks pass; detection on both sides of every flow |
| Account linking creates a takeover path | Medium | High | Proof of control of the email at the time of linking; linking events in takeover detection [@day1-handbook-8-6] |
| Store network work closes a store | Low | Medium | Overnight changes, store by store [@day1-handbook-11-6] |
| Anyone who controls the acquired directory uses the trust | Medium | High | Trust limited to three applications with selective authentication and SID filtering; sign-ins through it monitored; standing privilege removed in T2 |
| Temporary trusts outlive their tranche | Medium | High | In T1 the identity programme asked for two two-way forest trusts to ease the first application moves [@day1-handbook-6-6]; approved as a widening with an end date and removed by month 9 |
| A remote access tool left by a supplier is used | Medium: one found in week one | High | Remove on detection; suppliers only on named accounts [@day1-handbook-19-6] |

: Dependencies and risks {#tbl-risks}

## The Day-3 price failure {#sec-day3}

The first risk is not hypothetical. On the third day after closing, the reset of privileged credentials in the acquired directory included a service account that distributed nightly price and promotion files to the 40 acquired stores. Nobody had recorded it as a dependency. @fig-day3 follows the failure from the reset to the changes it caused [@day1-handbook-19-6].

```diagram
type: incident-timeline
id: fig-day3
title: "Day 3: a credential reset stops the nightly price files"
alt: "Timeline. On the evening of Day 3 the privileged credential reset includes the price distribution service account. That night the price and promotion job cannot sign in. At opening the 40 acquired stores trade with the previous day's prices and without the week's promotions. Staff apply discounts by hand at the tills. The account is restored and the files resent about four hours later. The review adds service account discovery before any reset, staged resets with named application owners and the price flow on the Day-1 runbook's critical path."
phases:
  - {id: change, label: Change}
  - {id: detect, label: Detect}
  - {id: respond, label: Respond}
  - {id: recover, label: Recover}
events:
  - {id: reset, time: "Day 3 evening", label: Privileged reset includes price service account, phase: change}
  - {id: job, time: "Night", label: Price and promotion job cannot sign in, phase: change}
  - {id: open, time: "Opening", label: 40 stores open with old prices, kind: milestone, phase: detect}
  - {id: manual, time: "Opening", label: Staff apply discounts by hand, kind: action, phase: respond}
  - {id: trace, time: "Morning", label: Failure traced to the reset, phase: respond}
  - {id: restore, time: "About 4 h", label: Account restored; files resent, kind: action, phase: recover}
  - {id: discover, time: "Review", label: Discovery and owners before every reset, kind: action, phase: recover}
  - {id: runbook, time: "Review", label: Price flow on the runbook's critical path, kind: action, phase: recover}
```

The times between the reset and opening, and when the failure was traced, are not in the handbook; they are the case's reading [@day1-assumptions]. The review fixed the reset but not the detection: the failure was noticed when stores opened, not when the nightly job failed. The case adds an alert on failed price and promotion jobs to the runbook [@day1-assumptions]. The lesson for the roadmap is that every later package that removes or replaces credentials (SW-03, SW-05, SW-08) starts with the same discovery step, and its gate checks it.

# Governance {#sec-governance}

The chief information security officer approves each widening of the connection zone. The security work packages report to the integration programme board with the tranches; a tranche is not closed while its security work package is open. The roadmap is reviewed at each tranche gate, and when a package's measures miss their target for two months in a row.
