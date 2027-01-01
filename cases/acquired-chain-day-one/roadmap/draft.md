# Security Roadmap: Integrating the Acquired Chain

*From a Day-1 baseline to one security architecture in three tranches*

2025-11-14
<a id="sec-context_and_drivers"></a>

# Context and Drivers

Quillmere closed the acquisition of Vantmoor Stores on 1 November 2024: 40 stores, about 46 applications, one directory, a webshop with 1.4 million customer accounts, a supplier portal, flat store networks, endpoint detection on about 61% of devices and a security team of three [1]. The integration runs over 24 months in three tranches [2]. This roadmap places the security work of the integration in those tranches. Version 1.1 keeps the plan of December 2024 and adds what the first year showed.

Four drivers shape it:

- **Trading continues.** Stores and the webshop trade without interruption; stores tolerate two hours offline at most, so store work runs overnight [3].
- **The business works together from week one.** Email, collaboration and finance reporting cross both organizations from the first week [1].
- **The acquirer must not inherit a compromise.** Detection came before each connection. In the first week a flow opened only when every server behind it reported to the acquirer's security operations centre, and acquired users reached the three acquirer applications only from devices with the agent. Coverage of the whole estate reached 99% within three weeks [1]; a device without the agent stayed outside the zone [4]. Every widening of the connection waits for checks.
- **Deadlines outside security.** The acquired customer platform's contract ends 14 months after closing [5], and the PCI DSS assessment at the end of July 2025 includes the acquired stores [6].

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

The baseline is the acquired estate on 1 December 2024, 30 days after closing. On Day 1 it received the rollout of endpoint detection to all endpoints and servers, new credentials for every administrator, multi-factor authentication on remote access and email, and log forwarding to the acquirer's security operations centre [1]. The credentials of privileged service accounts followed as a second batch on Day 3 [4]. [Figure 1](#fig-zone) shows how the two estates are joined.

<a id="fig-zone"></a>

![Two estates. The acquirer estate holds the security operations centre, the connection zone and the acquirer applications with email and collaboration. The acquired estate holds the log collector with endpoint detection, the acquired directory and the acquired applications and webshop. The connection zone, run by the acquirer, allows nine flows: email routing, collaboration federation, finance reporting and six application integrations; a one-way trust lets acquired users reach three acquirer applications. Logs and detections from the acquired estate flow to the security operations centre.](draft_files/diagram-1.svg)

Figure 1. Container diagram: The estates on Day 1: joined only through the connection zone

The connection zone keeps the estates apart: only the nine business flows, the one-way trust with its three applications, and the log and detection channel cross, and each has an owner and a check it passed. It is also one of the bridges that hold three gaps until their packages close them: the flat store networks (with endpoint detection), the separate directory (with the trust limited to three applications and its logs in the security operations centre) and standing privilege (with the first credential resets and alerts on privileged sign-ins) [2].

One gap has no bridge. The webshop stays public until January 2026 on a platform that its vendor no longer supports. Monthly external scans since December 2024 and a web application firewall by 31 January 2025, part of SW-02, reduce that risk and do not close it [4]. The shop sends customers to its payment provider's page to pay, which leaves Vantmoor, as the merchant, with a PCI DSS duty for the redirecting server: the card-acquiring bank has to accept a compensating control for the missing patches [7].

<a id="sec-target_architecture"></a>

# Target Architecture

At the end of the third tranche the acquired stores, staff and customers use the acquirer's security architecture:

- one workforce identity provider driven by human resources, with the acquired directory switched off once the last acquired store tills stop signing in to it [3];
- one customer identity platform, with acquired accounts merged only after proof of control of the email [5];
- the site template with validated point-to-point encryption terminals in every store [6];
- just-in-time privilege instead of standing administrator rights [8];
- one security operations centre, and no connection zone, because there is one estate.

<a id="sec-gap_analysis"></a>

# Gap Analysis

The gap assessment against the 18 critical standards found 11 gaps; three received bridging controls on Day 1 [2]. The gap analysis lists them by building block, and the control matrix shows the Annex A controls behind them. Each of the 11 gaps belongs to exactly one work package below. The control matrix also names Annex A controls outside the 18 standards. Most of them belong to one of these packages or stay with their owners as normal work, but four absent controls had no package in version 1.0. The integration board assigned them in January 2025: masked test data (A.8.11, A.8.33) to SW-04 and classification and labelling (A.5.12, A.5.13) to SW-03 [4].

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

<a id="sec-plateau-t1"></a>

## T1 Stable Day 1

Months 0 to 6, November 2024 to April 2025. Packages are placed in the plateau whose gate they must pass; several start earlier. The acquired estate is monitored and contained: endpoint detection at 99%, internet exposure at none, nine flows through the connection zone [1]. The federated practice takes in the acquired security team, and the joint incident response plan replaces the retainer-only arrangement. **Gate:** SW-02 closed, no open critical detection on the acquired estate, every flow in the zone owned and reviewed, service accounts of the acquired directory inventoried, the acquirer policy set in force and the joint response plan exercised once.

<a id="sec-plateau-t2"></a>

## T2 Shared Commerce

Months 6 to 15, May 2025 to January 2026. Identity, privilege, customers and stores move onto the acquirer's architecture. The connection zone widens as each package passes its checks: acquired users reach more acquirer applications as their identities move to the one provider, and stores join the acquirer's store services as each is rebuilt on the site template. **Gate:** acquired stores on the template, customer accounts merged before the contract ends, standing privilege removed, restore tests passed for the applications that remain.

<a id="sec-plateau-t3"></a>

## T3 Consolidated Operations

Months 15 to 24, February to October 2026. The webshop is dismantled: it is switched off in January 2026, once its customers have moved. The acquired platform's contract ends at month 14 [5] and is extended by one month, to 31 January 2026, for the switch-off [4]. The hosting partner then deletes the customer data it holds, backups included, and confirms it in writing. The acquired directory is switched off around month 23, September 2026, once the last acquired store tills have stopped signing in to it [3], and the connection zone is closed. **Gate:** no authentication traffic left on the acquired directory, the store tills included, and no flow left in the zone.

<a id="sec-work_packages"></a>

# Work Packages

<a id="tbl-roadmap-packages"></a>**Table 1.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| SW-01 — Federated practice; awareness; joint incident response plan; supplier clauses | T2 Shared Commerce | 2024 Q4 | 2025 Q4 | — | Chief security architect |
| SW-02 — Day-1 baseline and connection zone | T1 Stable Day 1 | 2024 Q4 | 2025 Q1 | — | Integration security lead |
| SW-06 — Site template and P2PE terminals in 40 stores | T2 Shared Commerce | 2024 Q4 | 2025 Q2 | — | Network team |
| SW-03 — One workforce identity provider; acquired directory switched off | T3 Consolidated Operations | 2025 Q1 | 2026 Q3 | SW-02 | Identity team |
| SW-04 — Customer account merge with proof of control | T2 Shared Commerce | 2025 Q1 | 2025 Q4 | SW-02 | Customer identity team |
| SW-05 — Standing privilege and supplier access in the acquired estate | T2 Shared Commerce | 2025 Q2 | 2025 Q4 | SW-02 | Identity team |
| SW-07 — Continuity and restore tests of acquired applications | T2 Shared Commerce | 2025 Q2 | 2025 Q4 | SW-02 | Business continuity |
| SW-08 — Webshop retired; connection zone closed | T3 Consolidated Operations | 2025 Q4 | 2026 Q4 | SW-04, SW-06 | Integration security lead |

<a id="tbl-roadmap-timeline"></a>**Table 2.** Transition timeline

| ID | 2024 Q4 | 2025 Q1 | 2025 Q2 | 2025 Q3 | 2025 Q4 | 2026 Q1 | 2026 Q2 | 2026 Q3 | 2026 Q4 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| SW-01 | ■ | ■ | ■ | ■ | ■ |  |  |  |  |
| SW-02 | ■ | ■ |  |  |  |  |  |  |  |
| SW-06 | ■ | ■ | ■ |  |  |  |  |  |  |
| SW-03 |  | ■ | ■ | ■ | ■ | ■ | ■ | ■ |  |
| SW-04 |  | ■ | ■ | ■ | ■ |  |  |  |  |
| SW-05 |  |  | ■ | ■ | ■ |  |  |  |  |
| SW-07 |  |  | ■ | ■ | ■ |  |  |  |  |
| SW-08 |  |  |  |  | ■ | ■ | ■ | ■ | ■ |

Two orders shape the packages. First, risk before tidiness: standing privilege is removed in the acquired directory in T2 (SW-05) although the directory is switched off around month 23, because 23 months is too long to leave paths to administrator rights open [8]. Second, the connection zone cannot close while acquired users still sign in to the acquired directory, so SW-08 cannot finish before SW-03; in the plan, a dependency means that a package may start once the other has started, so the T3 gate checks the end. In the same way, only the switch-off in SW-08 waits for the end of SW-04. SW-07 answers continuity gaps of the control matrix (A.5.30, A.8.13, A.8.14) rather than one of the 18 standards.

SW-06 runs from December 2024 to June 2025. It can start before SW-02 is finished, because it brings its own network. It starts in the first tranche because the PCI DSS assessment in July 2025 will not wait for the second. It passes the T2 gate, together with the packages that need its result.

<a id="tbl-effort"></a>**Table 3.** Effort and cost of the largest packages

| Package | Effort and cost | Basis |
| :--- | :--- | :--- |
| SW-01 and SW-02, Day-1 programme | About 1.3 million euros over the first six months, including licences, the retainer and a temporary team of eight | [1] |
| SW-03 One workforce identity | Part of a 23-month consolidation of about 9,000 days across both organizations | [3] |
| SW-04 Customer account merge | About 11 months and 1,400 days | [5] |
| SW-05 Standing privilege | Part of an eight-month programme of about 1,600 days | [8] |
| SW-06 Site template and P2PE | Seven months, about 1.1 million euros | [6] |

SW-03 and SW-05 are estate-wide programmes of which the acquired estate is one part; their figures are for the whole programme.

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

<a id="tbl-risks"></a>**Table 4.** Dependencies and risks

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| A credential reset breaks an unrecorded dependency | High: happened on Day 3 | High | Discover service accounts from sign-in logs and scheduled tasks before any reset; staged resets with named application owners [1] |
| A widened flow lets a compromise cross the estates | Low | High | Widen the connection zone only when the tranche's checks pass; detection on both sides of every flow |
| Account linking creates a takeover path | Medium | High | Proof of control of the email at the time of linking; linking events in takeover detection [5] |
| Store network work closes a store | Low | Medium | Overnight changes, store by store [6] |
| Anyone who controls the acquired directory uses the trust | Medium | High | Trust limited to three applications with selective authentication and SID filtering; sign-ins through it monitored; standing privilege removed in T2 |
| Temporary two-way trusts outlive their purpose | Medium until July 2025, now closed | High | Approved with an end date and conditions, see [Table 5](#tbl-trust-options); removed by the end of July 2025, month 9 [3] |
| A supplier's remote access is misused, or a tool it left behind | Medium: one tool found in week one | High | Remove on detection [1]; named accounts with per-session approval with SW-05, by the end of 2025; until then multi-factor authentication and monitoring of every supplier sign-in |
| An attacker uses a flaw in the webshop that its vendor no longer patches | Medium until January 2026 | High: 1.4 million customer accounts | Monthly external scans; web application firewall by 31 January 2025; a critical weakness not closed within seven days goes to the chief information security officer and the commerce domain, who decide which function goes offline; no extension of the shop beyond January 2026 [4] |
| The card-acquiring bank refuses or withdraws the compensating control for the webshop | Low since its agreement of 21 February 2025 | High: the shop could lose card payments | Worksheet and self-assessment sent by 31 January 2025; quarterly scan results sent to the bank; with a refusal, the chief information security officer and the commerce domain agree with the bank which payment methods stay [4] |

<a id="sec-trusts"></a>

## The temporary two-way trusts

The board rejected a full connection with a two-way trust for closing day. In January 2025 the identity programme asked for two two-way forest trusts, because the first applications to move needed users of both estates to sign in to them while they moved [3]. The request was a different question from the one at closing: by then every device but 1% was monitored, privileged credentials had been reset and the estate had gone 30 days without an open critical detection.

<a id="tbl-trust-options"></a>**Table 5.** Options for sign-in during the first application moves

| Option | What it gives | Why it was or was not chosen |
| :--- | :--- | :--- |
| Keep the one-way trust; create accounts for acquirer staff in the acquired directory | No new trust | Rejected: several hundred duplicate accounts in the directory that is about to be retired, each a leaver risk |
| Move no application until its users are in the one identity provider | No new trust and no duplicate accounts | Rejected: the first moves would slip past the T1 gate |
| Two two-way trusts, restricted, with an end date | Sign-in in both directions for the moving applications | **Chosen**, with the conditions below |

The new risk is not only the obvious one. The direction that lets acquired users into acquirer applications existed since Day 1. The added direction sends sign-ins of acquirer staff to servers in the acquired estate, where a compromised server could collect or reuse them. The chief information security officer approved the trusts on 17 January 2025 on these conditions [4]:

- selective authentication, SID filtering and no ticket delegation across either trust;
- sign-in only for named groups of the moving applications, and never for privileged accounts of either estate;
- each trust as its own named flow in the connection zone, logged in the security operations centre, two more than the nine business flows and the Day-1 trust;
- an end date of 31 July 2025, after which the zone drops the flows whether or not the moves have finished.

Both trusts were removed by that date. One application had not finished its move and went to the cloud identity provider two weeks later, with its users signing in to the old copy in the meantime.

<a id="sec-day3"></a>

## The Day-3 price failure

The first risk is not hypothetical. Administrators had received new credentials on Day 1. The second batch, on the third day after closing, reset the privileged service accounts of the acquired directory, and one of them distributed nightly price and promotion files to the 40 acquired stores. Nobody had recorded it as a dependency. [Figure 2](#fig-day3) follows the failure from the reset to the changes it caused [1].

<a id="fig-day3"></a>

![Timeline. On the evening of Day 3 the second batch of credential resets, for service accounts, includes the price distribution account. That night the price and promotion job cannot sign in. At opening the 40 acquired stores trade with the previous day's prices and without the week's promotions. Staff apply discounts by hand at the tills. The account is restored and the files resent about four hours later. The review adds service account discovery before any reset, staged resets with named application owners and the price flow on the Day-1 runbook's critical path.](draft_files/diagram-2.svg)

Figure 2. Incident timeline diagram: Day 3: a credential reset stops the nightly price files

The times between the reset and opening, and when the failure was traced, are not in the handbook; they are the case's reading [4]. The review fixed the reset but not the detection: the failure was noticed when stores opened, not when the nightly job failed. The case adds an alert on failed price and promotion jobs to the runbook [4]. The lesson for the roadmap is that every later package that removes or replaces credentials (SW-03, SW-05, SW-08) starts with the same discovery step, and its gate checks it.

<a id="sec-first_year"></a>

# First-Year Review

The first year closed on 1 November 2025 without a security incident that crossed between the estates [1].

<a id="tbl-first-year"></a>**Table 6.** Work packages after one year

| Package | Plan | State on 14 November 2025 |
| :--- | :--- | :--- |
| SW-01 | End of 2025 | Practice, awareness and the joint response plan in place; clauses signed as contracts renew |
| SW-02 | First quarter of 2025 | Done. Detection from 61% to 99% in three weeks, exposed services from 14 to none, and a dormant remote access tool of a former supplier found and removed [1]. The web application firewall has stood in front of the webshop since 31 January 2025. On 21 February 2025 the card-acquiring bank accepted the compensating control for the webshop's missing patches in writing, until 31 January 2026; the partner's contract had been amended by the end of January [4] |
| SW-03 | Third quarter of 2026 | On course; both temporary trusts removed; directory still in use. Files are classified and labelled when their owner moves them; about half have moved (A.5.12, A.5.13) |
| SW-04 | End of 2025 | On course to finish before the platform contract ends in December; no margin beyond that month. The webshop's tests have used masked copies since 28 March 2025, inside tranche 1, and the hosting partner confirmed in writing that the old copies are deleted (A.8.11, A.8.33) |
| SW-05 | End of 2025 | In its last region |
| SW-06 | End of June 2025 | Done in 40 stores. The segmentation test in August found an unmanaged signage player on a statically configured terminal port; 14 more static exceptions were removed by 26 September [6] |
| SW-07 | End of 2025 | Restore tests under way |
| SW-08 | Fourth quarter of 2026 | Started with the webshop's retirement plan; switch-off planned for the end of January 2026 |

Three things changed in the plan. SW-05 and SW-08 now begin with service account discovery, after the Day-3 failure. Every temporary exception, a trust or a switch port, is recorded with an end date, because the signage player sat behind one that nobody had written down. And SW-04 reports every two weeks instead of monthly, since its deadline is a contract and not a gate. The states other than those the handbook reports are illustrative [4].

<a id="sec-governance"></a>

# Governance

The chief information security officer approves each widening of the connection zone. The security work packages report to the integration programme board with the tranches; a tranche is not closed while its security work package is open. The roadmap is reviewed at each tranche gate, and when a package's measures miss their target for two months in a row.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 19.6: Day-1 security for the acquired chain*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch19-third-party-and-ecosystem-security.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 2.6: Standing up the practice after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch02-security-architecture-practice.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.6: Consolidating three workforce directories*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch06-identity-architecture.qmd
4. DocForge security architecture examples (2026). *Day-1 case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/acquired-chain-day-one/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 8.6: Merging customer accounts after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch08-customer-and-partner-identity.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch11-network-security-architecture.qmd
7. PCI Security Standards Council (2019). *FAQ 1439: How do PCI DSS Requirements 2, 6 and 8 apply to SAQ A merchants?*. https://www.pcisecuritystandards.org/faqs/1439/
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.6: Removing standing privilege from store systems*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch07-authorization-and-access-governance.qmd
