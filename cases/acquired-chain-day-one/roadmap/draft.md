# Security Roadmap: Integrating the Acquired Chain

*From a Day-1 baseline to one security architecture in three tranches*

2024-12-13
<a id="sec-context_and_drivers"></a>

# Context and Drivers

Quillmere closed the acquisition of Vantmoor Stores on 1 November 2024: 40 stores, about 46 applications, one directory, a webshop with 1.4 million customer accounts, a supplier portal, flat store networks, endpoint detection on about 61% of devices and a security team of three [1]. The integration runs over 24 months in three tranches [2]. This roadmap places the security work of the integration in those tranches.

Four drivers shape it:

- **Trading continues.** Stores and the webshop trade without interruption; stores tolerate two hours offline at most, so store work runs overnight [3].
- **The business works together from week one.** Email, collaboration and finance reporting cross both organizations from the first week [1].
- **The acquirer must not inherit a compromise.** Detection on the acquired estate came before any connection, and every widening of the connection waits for checks.
- **Deadlines outside security.** The acquired customer platform's contract ends 14 months after closing [4], and the next PCI DSS assessment includes the acquired stores [5].

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

The baseline is the acquired estate on 1 December 2024, 30 days after closing. On Day 1 it received endpoint detection on all endpoints and servers, reset privileged credentials, multi-factor authentication on remote access and email, and log forwarding to the acquirer's security operations centre [1]. [Figure 1](#fig-zone) shows how the two estates are joined.

<a id="fig-zone"></a>

![Two estates. The acquirer estate holds the security operations centre, the connection zone and the acquirer applications with email and collaboration. The acquired estate holds the log collector with endpoint detection, the acquired directory and the acquired applications and webshop. The connection zone, run by the acquirer, allows nine flows: email routing, collaboration federation, finance reporting and six application integrations; a one-way trust lets acquired users reach three acquirer applications. Logs and detections from the acquired estate flow to the security operations centre.](draft_files/diagram-1.svg)

Figure 1. Container diagram: The estates on Day 1: joined only through the connection zone

The connection zone keeps the estates apart: nothing crosses except the nine flows, and every flow has an owner and a check it passed. It is also one of the bridges that hold three gaps until their packages close them: the flat store networks (with endpoint detection), the separate directory (with the trust limited to three applications and its logs in the security operations centre) and standing privilege (with the Day-1 reset and alerts on privileged sign-ins) [2].

<a id="sec-target_architecture"></a>

# Target Architecture

At the end of the third tranche the acquired stores, staff and customers use the acquirer's security architecture:

- one workforce identity provider driven by human resources, with the acquired directory switched off after 30 days without authentication traffic [3];
- one customer identity platform, with acquired accounts merged only after proof of control of the email [4];
- the site template with validated point-to-point encryption terminals in every store [5];
- just-in-time privilege instead of standing administrator rights [6];
- one security operations centre, and no connection zone, because there is one estate.

<a id="sec-gap_analysis"></a>

# Gap Analysis

The gap assessment against the 18 critical standards found 11 gaps; three received bridging controls on Day 1 [2]. The gap analysis lists them by building block, and the control matrix shows the Annex A controls behind them. Each of the 11 gaps belongs to exactly one work package below. Four Annex A controls outside the 18 standards have no package yet: masked test data is proposed for SW-04 and classification for SW-03.

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

<a id="sec-plateau-t1"></a>

## T1 Stable Day 1

Months 0 to 6, November 2024 to April 2025. Packages are placed in the plateau whose gate they must pass; several start earlier. The acquired estate is monitored and contained: endpoint detection at 99%, internet exposure at none, nine flows through the connection zone [1]. The federated practice takes in the acquired security team, and the joint incident response plan replaces the retainer-only arrangement. **Gate:** no open critical detection on the acquired estate, every flow in the zone owned and reviewed, service accounts of the acquired directory inventoried.

<a id="sec-plateau-t2"></a>

## T2 Shared Commerce

Months 6 to 15, May 2025 to January 2026. Identity, privilege, customers and stores move onto the acquirer's architecture. The connection zone widens as each package passes its checks: acquired users reach more acquirer applications as their identities move to the one provider, and stores join the acquirer's store services as each is rebuilt on the site template. **Gate:** acquired stores on the template, customer accounts merged before the contract ends, standing privilege removed, restore tests passed for the applications that remain.

<a id="sec-plateau-t3"></a>

## T3 Consolidated Operations

Months 15 to 24, February to October 2026. The webshop is retired once its customers have moved and the acquired platform's contract has ended at month 14 [4], the acquired directory is switched off after 30 days without authentication traffic, around month 19 [3], and the connection zone is closed. **Gate:** no authentication traffic on the acquired directory for 30 days, no flow left in the zone.

<a id="sec-work_packages"></a>

# Work Packages

<a id="tbl-roadmap-packages"></a>**Table 1.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| SW-01 — Federated practice; awareness; joint incident response plan; supplier clauses | T2 Shared Commerce | 2024 Q4 | 2025 Q4 | — | Chief security architect |
| SW-02 — Day-1 baseline and connection zone | T1 Stable Day 1 | 2024 Q4 | 2025 Q1 | — | Integration security lead |
| SW-03 — One workforce identity provider; acquired directory switched off | T3 Consolidated Operations | 2025 Q1 | 2026 Q2 | SW-02 | Identity team |
| SW-04 — Customer account merge with proof of control | T2 Shared Commerce | 2025 Q1 | 2025 Q4 | SW-02 | Customer identity team |
| SW-06 — Site template and P2PE terminals in 40 stores | T2 Shared Commerce | 2025 Q1 | 2025 Q3 | SW-02 | Network team |
| SW-05 — Standing privilege and supplier access in the acquired estate | T2 Shared Commerce | 2025 Q2 | 2025 Q4 | SW-02 | Identity team |
| SW-07 — Continuity and restore tests of acquired applications | T2 Shared Commerce | 2025 Q2 | 2025 Q4 | SW-02 | Business continuity |
| SW-08 — Webshop retired; connection zone closed | T3 Consolidated Operations | 2025 Q4 | 2026 Q4 | SW-04, SW-06 | Integration security lead |

<a id="tbl-roadmap-timeline"></a>**Table 2.** Transition timeline

| ID | 2024 Q4 | 2025 Q1 | 2025 Q2 | 2025 Q3 | 2025 Q4 | 2026 Q1 | 2026 Q2 | 2026 Q3 | 2026 Q4 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| SW-01 | ■ | ■ | ■ | ■ | ■ |  |  |  |  |
| SW-02 | ■ | ■ |  |  |  |  |  |  |  |
| SW-03 |  | ■ | ■ | ■ | ■ | ■ | ■ |  |  |
| SW-04 |  | ■ | ■ | ■ | ■ |  |  |  |  |
| SW-06 |  | ■ | ■ | ■ |  |  |  |  |  |
| SW-05 |  |  | ■ | ■ | ■ |  |  |  |  |
| SW-07 |  |  | ■ | ■ | ■ |  |  |  |  |
| SW-08 |  |  |  |  | ■ | ■ | ■ | ■ | ■ |

Two orders shape the packages. First, risk before tidiness: standing privilege is removed in the acquired directory in T2 (SW-05) although the directory is switched off around month 19, because 19 months is too long to leave paths to administrator rights open [6]. Second, the connection zone cannot close while acquired users still sign in to the acquired directory, so SW-08 cannot finish before SW-03; the plan records only start dependencies, so the T3 gate checks it. SW-07 answers continuity gaps of the control matrix (A.5.30, A.8.13, A.8.14) rather than one of the 18 standards.

<a id="tbl-effort"></a>**Table 3.** Effort and cost of the largest packages

| Package | Effort and cost | Basis |
| :--- | :--- | :--- |
| SW-01 and SW-02, Day-1 programme | About 1.3 million euros over the first six months, including licences, the retainer and a temporary team of eight | [1] |
| SW-03 One workforce identity | Part of a 20-month consolidation of about 9,000 days across both organizations | [3] |
| SW-04 Customer account merge | About 11 months and 1,400 days | [4] |
| SW-05 Standing privilege | Part of an eight-month programme of about 1,600 days | [6] |
| SW-06 Site template and P2PE | Seven months, about 1.1 million euros | [5] |

SW-03 and SW-05 are estate-wide programmes of which the acquired estate is one part; their figures are for the whole programme.

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

<a id="tbl-risks"></a>**Table 4.** Dependencies and risks

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| A credential reset breaks an unrecorded dependency | High: happened on Day 3 | High | Discover service accounts from sign-in logs and scheduled tasks before any reset; staged resets with named application owners [1] |
| A widened flow lets a compromise cross the estates | Low | High | Widen the connection zone only when the tranche's checks pass; detection on both sides of every flow |
| Account linking creates a takeover path | Medium | High | Proof of control of the email at the time of linking; linking events in takeover detection [4] |
| Store network work closes a store | Low | Medium | Overnight changes, store by store [5] |
| Anyone who controls the acquired directory uses the trust | Medium | High | Trust limited to three applications with selective authentication and SID filtering; sign-ins through it monitored; standing privilege removed in T2 |
| Temporary trusts outlive their tranche | Medium | High | In T1 the identity programme asked for two two-way forest trusts to ease the first application moves [3]; approved as a widening with an end date and removed by month 9 |
| A remote access tool left by a supplier is used | Medium: one found in week one | High | Remove on detection; suppliers only on named accounts [1] |

<a id="sec-day3"></a>

## The Day-3 price failure

The first risk is not hypothetical. On the third day after closing, the reset of privileged credentials in the acquired directory included a service account that distributed nightly price and promotion files to the 40 acquired stores. Nobody had recorded it as a dependency. [Figure 2](#fig-day3) follows the failure from the reset to the changes it caused [1].

<a id="fig-day3"></a>

![Timeline. On the evening of Day 3 the privileged credential reset includes the price distribution service account. That night the price and promotion job cannot sign in. At opening the 40 acquired stores trade with the previous day's prices and without the week's promotions. Staff apply discounts by hand at the tills. The account is restored and the files resent about four hours later. The review adds service account discovery before any reset, staged resets with named application owners and the price flow on the Day-1 runbook's critical path.](draft_files/diagram-2.svg)

Figure 2. Incident timeline diagram: Day 3: a credential reset stops the nightly price files

The times between the reset and opening, and when the failure was traced, are not in the handbook; they are the case's reading [7]. The review fixed the reset but not the detection: the failure was noticed when stores opened, not when the nightly job failed. The case adds an alert on failed price and promotion jobs to the runbook [7]. The lesson for the roadmap is that every later package that removes or replaces credentials (SW-03, SW-05, SW-08) starts with the same discovery step, and its gate checks it.

<a id="sec-governance"></a>

# Governance

The chief information security officer approves each widening of the connection zone. The security work packages report to the integration programme board with the tranches; a tranche is not closed while its security work package is open. The roadmap is reviewed at each tranche gate, and when a package's measures miss their target for two months in a row.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 19.6: Day-1 security for the acquired chain*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch19-third-party-and-ecosystem-security.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 2.6: Standing up the practice after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch02-security-architecture-practice.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.6: Consolidating three workforce directories*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch06-identity-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 8.6: Merging customer accounts after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch08-customer-and-partner-identity.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch11-network-security-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.6: Removing standing privilege from store systems*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch07-authorization-and-access-governance.qmd
7. DocForge security architecture examples (2026). *Day-1 case: illustrative assumptions (cases/acquired-chain-day-one/assumptions.yaml)*.
