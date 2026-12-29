---
title: "Security Roadmap: Integrating the Acquired Chain"
subtitle: "From a Day-1 baseline to one security architecture in three tranches"
doc_type: "roadmap"
baseline: "Acquired estate behind a connection zone, with a Day-1 baseline and three bridging controls"
target: "One identity provider, one customer identity platform, the site template with P2PE in every store and one security operations centre"
horizon: "2024-Q4 to 2026-Q4"
language: "en"
date: "2025-11-14"
data:
  work_packages: "data/work_packages.csv"
document_control:
  version: "1.1.0"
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
    - version: "1.1.0"
      date: "2025-11-14"
      author: "Chief security architect"
      changes: "First-year review: results per package, the decision on the temporary two-way trusts and their removal, owners for the four unassigned Annex A controls"
---

# Context and Drivers {#sec-context_and_drivers}

Quillmere closed the acquisition of Vantmoor Stores on 1 November 2024: 40 stores, about 46 applications, one directory, a webshop with 1.4 million customer accounts, a supplier portal, flat store networks, endpoint detection on about 61% of devices and a security team of three [@day1-handbook-19-6]. The integration runs over 24 months in three tranches [@day1-handbook-2-6]. This roadmap places the security work of the integration in those tranches. Version 1.1 keeps the plan of December 2024 and adds what the first year showed.

Four drivers shape it:

- **Trading continues.** Stores and the webshop trade without interruption; stores tolerate two hours offline at most, so store work runs overnight [@day1-handbook-6-6].
- **The business works together from week one.** Email, collaboration and finance reporting cross both organizations from the first week [@day1-handbook-19-6].
- **The acquirer must not inherit a compromise.** Detection came before each connection. In the first week a flow opened only when every server behind it reported to the acquirer's security operations centre, and acquired users reached the three acquirer applications only from devices with the agent. Coverage of the whole estate reached 99% within three weeks [@day1-handbook-19-6]; a device without the agent stayed outside the zone [@day1-assumptions]. Every widening of the connection waits for checks.
- **Deadlines outside security.** The acquired customer platform's contract ends 14 months after closing [@day1-handbook-8-6], and the PCI DSS assessment at the end of July 2025 includes the acquired stores [@day1-handbook-11-6].

<!-- standards -->

# Baseline Architecture {#sec-baseline_architecture}

The baseline is the acquired estate on 1 December 2024, 30 days after closing. On Day 1 it received the rollout of endpoint detection to all endpoints and servers, new credentials for every administrator, multi-factor authentication on remote access and email, and log forwarding to the acquirer's security operations centre [@day1-handbook-19-6]. The credentials of privileged service accounts followed as a second batch on Day 3 [@day1-assumptions]. @fig-zone shows how the two estates are joined.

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

The connection zone keeps the estates apart: only the nine business flows, the one-way trust with its three applications, and the log and detection channel cross, and each has an owner and a check it passed. It is also one of the bridges that hold three gaps until their packages close them: the flat store networks (with endpoint detection), the separate directory (with the trust limited to three applications and its logs in the security operations centre) and standing privilege (with the first credential resets and alerts on privileged sign-ins) [@day1-handbook-2-6].

One gap has no bridge. The webshop stays public until January 2026 on a platform that its vendor no longer supports. Monthly external scans since December 2024 and a web application firewall by 31 January 2025, part of SW-02, reduce that risk and do not close it [@day1-assumptions]. The shop sends customers to its payment provider's page to pay, which leaves Vantmoor, as the merchant, with a PCI DSS duty for the redirecting server: the card-acquiring bank has to accept a compensating control for the missing patches [@day1-pci-redirect].

# Target Architecture {#sec-target_architecture}

At the end of the third tranche the acquired stores, staff and customers use the acquirer's security architecture:

- one workforce identity provider driven by human resources, with the acquired directory switched off once the last acquired store tills stop signing in to it [@day1-handbook-6-6];
- one customer identity platform, with acquired accounts merged only after proof of control of the email [@day1-handbook-8-6];
- the site template with validated point-to-point encryption terminals in every store [@day1-handbook-11-6];
- just-in-time privilege instead of standing administrator rights [@day1-handbook-7-6];
- one security operations centre, and no connection zone, because there is one estate.

# Gap Analysis {#sec-gap_analysis}

The gap assessment against the 18 critical standards found 11 gaps; three received bridging controls on Day 1 [@day1-handbook-2-6]. The gap analysis lists them by building block, and the control matrix shows the Annex A controls behind them. Each of the 11 gaps belongs to exactly one work package below. The control matrix also names Annex A controls outside the 18 standards. Most of them belong to one of these packages or stay with their owners as normal work, but four absent controls had no package in version 1.0. The integration board assigned them in January 2025: masked test data (A.8.11, A.8.33) to SW-04 and classification and labelling (A.5.12, A.5.13) to SW-03 [@day1-assumptions].

# Transition Plateaus {#sec-transition_plateaus}

## T1 Stable Day 1 {#sec-plateau-t1}

Months 0 to 6, November 2024 to April 2025. Packages are placed in the plateau whose gate they must pass; several start earlier. The acquired estate is monitored and contained: endpoint detection at 99%, internet exposure at none, nine flows through the connection zone [@day1-handbook-19-6]. The federated practice takes in the acquired security team, and the joint incident response plan replaces the retainer-only arrangement. **Gate:** SW-02 closed, no open critical detection on the acquired estate, every flow in the zone owned and reviewed, service accounts of the acquired directory inventoried, the acquirer policy set in force and the joint response plan exercised once.

## T2 Shared Commerce {#sec-plateau-t2}

Months 6 to 15, May 2025 to January 2026. Identity, privilege, customers and stores move onto the acquirer's architecture. The connection zone widens as each package passes its checks: acquired users reach more acquirer applications as their identities move to the one provider, and stores join the acquirer's store services as each is rebuilt on the site template. **Gate:** acquired stores on the template, customer accounts merged before the contract ends, standing privilege removed, restore tests passed for the applications that remain.

## T3 Consolidated Operations {#sec-plateau-t3}

Months 15 to 24, February to October 2026. The webshop is dismantled: it is switched off in January 2026, once its customers have moved. The acquired platform's contract ends at month 14 [@day1-handbook-8-6] and is extended by one month, to 31 January 2026, for the switch-off [@day1-assumptions]. The hosting partner then deletes the customer data it holds, backups included, and confirms it in writing. The acquired directory is switched off around month 23, September 2026, once the last acquired store tills have stopped signing in to it [@day1-handbook-6-6], and the connection zone is closed. **Gate:** no authentication traffic left on the acquired directory, the store tills included, and no flow left in the zone.

# Work Packages {#sec-work_packages}

<!-- roadmap-plan -->

Two orders shape the packages. First, risk before tidiness: standing privilege is removed in the acquired directory in T2 (SW-05) although the directory is switched off around month 23, because 23 months is too long to leave paths to administrator rights open [@day1-handbook-7-6]. Second, the connection zone cannot close while acquired users still sign in to the acquired directory, so SW-08 cannot finish before SW-03; in the plan, a dependency means that a package may start once the other has started, so the T3 gate checks the end. In the same way, only the switch-off in SW-08 waits for the end of SW-04. SW-07 answers continuity gaps of the control matrix (A.5.30, A.8.13, A.8.14) rather than one of the 18 standards.

SW-06 runs from December 2024 to June 2025. It can start before SW-02 is finished, because it brings its own network. It starts in the first tranche because the PCI DSS assessment in July 2025 will not wait for the second. It passes the T2 gate, together with the packages that need its result.

| Package | Effort and cost | Basis |
| :--- | :--- | :--- |
| SW-01 and SW-02, Day-1 programme | About 1.3 million euros over the first six months, including licences, the retainer and a temporary team of eight | [@day1-handbook-19-6] |
| SW-03 One workforce identity | Part of a 23-month consolidation of about 9,000 days across both organizations | [@day1-handbook-6-6] |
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
| Temporary two-way trusts outlive their purpose | Medium until July 2025, now closed | High | Approved with an end date and conditions, see @tbl-trust-options; removed by the end of July 2025, month 9 [@day1-handbook-6-6] |
| A supplier's remote access is misused, or a tool it left behind | Medium: one tool found in week one | High | Remove on detection [@day1-handbook-19-6]; named accounts with per-session approval with SW-05, by the end of 2025; until then multi-factor authentication and monitoring of every supplier sign-in |
| An attacker uses a flaw in the webshop that its vendor no longer patches | Medium until January 2026 | High: 1.4 million customer accounts | Monthly external scans; web application firewall by 31 January 2025; a critical weakness not closed within seven days goes to the chief information security officer and the commerce domain, who decide which function goes offline; no extension of the shop beyond January 2026 [@day1-assumptions] |
| The card-acquiring bank refuses or withdraws the compensating control for the webshop | Low since its agreement of 21 February 2025 | High: the shop could lose card payments | Worksheet and self-assessment sent by 31 January 2025; quarterly scan results sent to the bank; with a refusal, the chief information security officer and the commerce domain agree with the bank which payment methods stay [@day1-assumptions] |

: Dependencies and risks {#tbl-risks}

## The temporary two-way trusts {#sec-trusts}

The board rejected a full connection with a two-way trust for closing day. In January 2025 the identity programme asked for two two-way forest trusts, because the first applications to move needed users of both estates to sign in to them while they moved [@day1-handbook-6-6]. The request was a different question from the one at closing: by then every device but 1% was monitored, privileged credentials had been reset and the estate had gone 30 days without an open critical detection.

| Option | What it gives | Why it was or was not chosen |
| :--- | :--- | :--- |
| Keep the one-way trust; create accounts for acquirer staff in the acquired directory | No new trust | Rejected: several hundred duplicate accounts in the directory that is about to be retired, each a leaver risk |
| Move no application until its users are in the one identity provider | No new trust and no duplicate accounts | Rejected: the first moves would slip past the T1 gate |
| Two two-way trusts, restricted, with an end date | Sign-in in both directions for the moving applications | **Chosen**, with the conditions below |

: Options for sign-in during the first application moves {#tbl-trust-options}

The new risk is not only the obvious one. The direction that lets acquired users into acquirer applications existed since Day 1. The added direction sends sign-ins of acquirer staff to servers in the acquired estate, where a compromised server could collect or reuse them. The chief information security officer approved the trusts on 17 January 2025 on these conditions [@day1-assumptions]:

- selective authentication, SID filtering and no ticket delegation across either trust;
- sign-in only for named groups of the moving applications, and never for privileged accounts of either estate;
- each trust as its own named flow in the connection zone, logged in the security operations centre, two more than the nine business flows and the Day-1 trust;
- an end date of 31 July 2025, after which the zone drops the flows whether or not the moves have finished.

Both trusts were removed by that date. One application had not finished its move and went to the cloud identity provider two weeks later, with its users signing in to the old copy in the meantime.

## The Day-3 price failure {#sec-day3}

The first risk is not hypothetical. Administrators had received new credentials on Day 1. The second batch, on the third day after closing, reset the privileged service accounts of the acquired directory, and one of them distributed nightly price and promotion files to the 40 acquired stores. Nobody had recorded it as a dependency. @fig-day3 follows the failure from the reset to the changes it caused [@day1-handbook-19-6].

```diagram
type: incident-timeline
id: fig-day3
title: "Day 3: a credential reset stops the nightly price files"
alt: "Timeline. On the evening of Day 3 the second batch of credential resets, for service accounts, includes the price distribution account. That night the price and promotion job cannot sign in. At opening the 40 acquired stores trade with the previous day's prices and without the week's promotions. Staff apply discounts by hand at the tills. The account is restored and the files resent about four hours later. The review adds service account discovery before any reset, staged resets with named application owners and the price flow on the Day-1 runbook's critical path."
phases:
  - {id: change, label: Change}
  - {id: detect, label: Detect}
  - {id: respond, label: Respond}
  - {id: recover, label: Recover}
events:
  - {id: reset, time: "Day 3 evening", label: Service account reset includes the price job, phase: change}
  - {id: job, time: "Night", label: Price and promotion job cannot sign in, phase: change}
  - {id: open, time: "Opening", label: 40 stores open with old prices, kind: milestone, phase: detect}
  - {id: manual, time: "Opening", label: Staff apply discounts by hand, kind: action, phase: respond}
  - {id: trace, time: "Morning", label: Failure traced to the reset, phase: respond}
  - {id: restore, time: "About 4 h", label: Account restored; files resent, kind: action, phase: recover}
  - {id: discover, time: "Review", label: Discovery and owners before every reset, kind: action, phase: recover}
  - {id: runbook, time: "Review", label: Price flow on the runbook's critical path, kind: action, phase: recover}
```

The times between the reset and opening, and when the failure was traced, are not in the handbook; they are the case's reading [@day1-assumptions]. The review fixed the reset but not the detection: the failure was noticed when stores opened, not when the nightly job failed. The case adds an alert on failed price and promotion jobs to the runbook [@day1-assumptions]. The lesson for the roadmap is that every later package that removes or replaces credentials (SW-03, SW-05, SW-08) starts with the same discovery step, and its gate checks it.

# First-Year Review {#sec-first_year}

The first year closed on 1 November 2025 without a security incident that crossed between the estates [@day1-handbook-19-6].

| Package | Plan | State on 14 November 2025 |
| :--- | :--- | :--- |
| SW-01 | End of 2025 | Practice, awareness and the joint response plan in place; clauses signed as contracts renew |
| SW-02 | First quarter of 2025 | Done. Detection from 61% to 99% in three weeks, exposed services from 14 to none, and a dormant remote access tool of a former supplier found and removed [@day1-handbook-19-6]. The web application firewall has stood in front of the webshop since 31 January 2025. On 21 February 2025 the card-acquiring bank accepted the compensating control for the webshop's missing patches in writing, until 31 January 2026; the partner's contract had been amended by the end of January [@day1-assumptions] |
| SW-03 | Third quarter of 2026 | On course; both temporary trusts removed; directory still in use. Files are classified and labelled when their owner moves them; about half have moved (A.5.12, A.5.13) |
| SW-04 | End of 2025 | On course to finish before the platform contract ends in December; no margin beyond that month. The webshop's tests have used masked copies since 28 March 2025, inside tranche 1, and the hosting partner confirmed in writing that the old copies are deleted (A.8.11, A.8.33) |
| SW-05 | End of 2025 | In its last region |
| SW-06 | End of June 2025 | Done in 40 stores. The segmentation test in August found an unmanaged signage player on a statically configured terminal port; 14 more static exceptions were removed by 26 September [@day1-handbook-11-6] |
| SW-07 | End of 2025 | Restore tests under way |
| SW-08 | Fourth quarter of 2026 | Started with the webshop's retirement plan; switch-off planned for the end of January 2026 |

: Work packages after one year {#tbl-first-year}

Three things changed in the plan. SW-05 and SW-08 now begin with service account discovery, after the Day-3 failure. Every temporary exception, a trust or a switch port, is recorded with an end date, because the signage player sat behind one that nobody had written down. And SW-04 reports every two weeks instead of monthly, since its deadline is a contract and not a gate. The states other than those the handbook reports are illustrative [@day1-assumptions].

# Governance {#sec-governance}

The chief information security officer approves each widening of the connection zone. The security work packages report to the integration programme board with the tranches; a tranche is not closed while its security work package is open. The roadmap is reviewed at each tranche gate, and when a package's measures miss their target for two months in a row.
