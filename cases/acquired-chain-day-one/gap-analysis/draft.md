# Gap Analysis: Security of the Acquired Chain

*The acquired estate 30 days after closing against the acquirer's critical standards*

2024-12-06
<a id="sec-purpose_scope"></a>

# Purpose and Scope

Quillmere closed the acquisition of Vantmoor Stores on 1 November 2024: 40 stores, about 46 applications, one directory, a webshop with 1.4 million customer accounts, flat store networks, endpoint detection on about 61% of devices and a security team of three [1]. In its first 30 days, the security team assessed the acquired estate against the 18 critical standards of the acquirer [2]. This analysis records the result at the level of building blocks; each gap feeds a security work package aligned with the integration tranches.

The 18 standards, the debt items and their dates are held in the security debt register; the names and dates below are illustrative [3].

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-assessment"></a>

## How the assessment was run

Before closing, the acquirer could see only the data room, interviews and an external assessment [1]. The 30-day assessment was the first look from inside. It used what Day 1 had put in place rather than a questionnaire: endpoint detection gave the device and software inventory, the log collector showed what the estate logs, a directory export gave accounts and privileges, and five store visits covered the networks, terminals and back offices. The acquired security team took part in every interview; one of them is now the domain security architect for stores [2].

Each standard received one of two results: **met**, or **gap** (not met, with a debt item, an owner and a date in a tranche). A gap is **bridged** when a control put in place on Day 1 holds its risk until the work package closes it.

<a id="sec-baseline"></a>

# Baseline Architecture

The baseline is the acquired estate 30 days after closing, after the Day-1 baseline was applied: endpoint detection, reset privileged credentials, multi-factor authentication on remote access and email, logs flowing to the acquirer's security operations centre and a connection zone with nine allowed flows [1]. Before closing, the external assessment had found 14 internet-exposed services and leaked credentials for 9 accounts, which the target closed as a deal condition.

<a id="sec-target"></a>

# Target Architecture

The target is the acquirer's own security architecture at the end of the third tranche: one workforce identity provider, one customer identity platform, the standard site template with point-to-point encryption terminals in every store, just-in-time privilege and monitoring of every device by one security operations centre [4] [5] [6].

<a id="sec-standards-result"></a>

# Result Against the 18 Critical Standards

<a id="tbl-standards"></a>**Table 1.** Result of the 30-day assessment against the 18 critical standards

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

Eight standards were met and ten were not. The ten unmet standards break down into the 11 gaps of the building blocks below: S-04 and S-11 each need two blocks, while S-08 and S-09 share one [2]. Three gaps were bridged on Day 1 [2]: the separate directory (A-01) by a trust limited to three acquirer applications and the directory's logs in the acquirer's security operations centre, standing privilege (A-03) by the reset of privileged credentials in the first three days and alerts on privileged sign-ins, and the flat store networks (T-01) by endpoint detection and the connection zone, which keeps the stores out of the acquirer's networks. Six of the eight met standards were met only because of work done for closing: the exposed services the target closed as a deal condition (S-13), and what Day 1 installed, namely detection and the inventory it yields (S-01, S-18), log collection (S-02), the connection zone (S-03) and multi-factor authentication (S-05) [1]. Without the Day-1 programme the acquired chain would have met two of 18.

<a id="sec-webshop"></a>

## The gap without a bridge

The webshop (A-05) is the most exposed of the gaps that nothing bridges. It has to stay on the internet, it holds 1.4 million customer accounts, and its platform no longer receives security patches from its vendor. It will stay so until January 2026, when it is switched off after its customers have moved. Replacing the platform for that time was rejected, because the replacement would be ready only shortly before the retirement. Two interim measures reduce the risk [3]: an external scan every month, which began in December 2024, and the acquirer's web application firewall in front of the shop by 31 January 2025, after the peak season, as part of SW-02. A firewall blocks known attacks and repairs nothing, so the gap stays open and the chief information security officer accepts the remaining risk in the control matrix. The partner's servers do not run the endpoint agent: they are on the exception list of S-01, outside the connection zone, and the partner has forwarded their web, application and administrator logs to the log collector since Day 1.

That acceptance does not settle PCI DSS. Customers pay on the page of Vantmoor's payment provider, so the shop holds no card data, but the server that sends them there must be patched too [7]. Vantmoor, as the merchant, attests to its card-acquiring bank, and by 31 January 2025 it asks the bank to accept a compensating control for the missing patches; the control matrix describes it. By the same date the partner's contract gains the data processing terms that GDPR Article 28 requires and that it lacks today [3].

<a id="sec-gap_matrix"></a>

# Gap Matrices

<a id="tbl-gap-summary"></a>**Table 2.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 1 | 1 | 1 | 2 |
| Data | 1 | 2 | 0 | 2 |
| Application | 0 | 4 | 1 | 5 |
| Technology | 2 | 1 | 1 | 2 |
| **Total** | **4** | **8** | **3** | **11** |

<a id="tbl-gap-matrix-business"></a>**Table 3.** Gap matrix: Business Architecture

| Baseline ↓ / Target → | Security operations centre of the acquirer | Joint incident response plan tested across both organizations | Eliminated |
| :--- | :--- | :--- | :--- |
| **Security operations centre of the acquirer** | Included |   |   |
| **Separate three-person security team of the acquired chain** |   |   | Correctly eliminated |
| **New** |   | Develop |   |

<a id="tbl-gap-matrix-data"></a>**Table 4.** Gap matrix: Data Architecture

| Baseline ↓ / Target → | Customer identity platform of the acquirer | Eliminated |
| :--- | :--- | :--- |
| **Acquired customer accounts with fast password hashes and unverified email** |   | Correctly eliminated |
| **Customer identity platform of the acquirer** | Included |   |
| **Card data readable on acquired store networks** |   | Correctly eliminated |
| **New** |   |   |

<a id="tbl-gap-matrix-application"></a>**Table 5.** Gap matrix: Application Architecture

| Baseline ↓ / Target → | One workforce identity provider | Eliminated |
| :--- | :--- | :--- |
| **Acquired workforce directory** |   | Correctly eliminated |
| **Standing privilege on acquired servers and PCs** |   | Correctly eliminated |
| **Unmanaged supplier remote access** |   | Correctly eliminated |
| **End-of-life acquired webshop** |   | Correctly eliminated |
| **New** | Develop |   |

<a id="tbl-gap-matrix-technology"></a>**Table 6.** Gap matrix: Technology Architecture

| Baseline ↓ / Target → | Terminal segment with P2PE in every store | Endpoint detection on every device | Central log collection for the acquired estate | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **Flat store networks in 40 stores** |   |   |   | Correctly eliminated |
| **Endpoint detection on every device** |   | Included |   |   |
| **Central log collection for the acquired estate** |   |   | Included |   |
| **New** | Develop |   |   |   |

<a id="sec-consolidated"></a>

# Consolidated Gaps, Solutions and Dependencies

<a id="tbl-gap-consolidated"></a>**Table 7.** Consolidated gaps, solutions and dependencies

| No. | Architecture | Gap | Potential solutions | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Business | Eliminated: Separate three-person security team of the acquired chain (people) | Correctly eliminated. Staff join the federated practice; one trained as domain security architect for stores (work package SW-01) | — |
| 2 | Business | New: Joint incident response plan tested across both organizations (process) | Develop. Retainer and Day-1 runbook become one plan with a joint exercise (work package SW-01) | — |
| 3 | Data | Eliminated: Acquired customer accounts with fast password hashes and unverified email (information) | Correctly eliminated. Wrapped hashes and merge only after proof of control (work package SW-04) | Customer identity platform of the acquirer |
| 4 | Data | Eliminated: Card data readable on acquired store networks (information) | Correctly eliminated. Validated point-to-point encryption terminals (work package SW-06) | Terminal segment with P2PE in every store |
| 5 | Application | Eliminated: Acquired workforce directory | Correctly eliminated. Consolidation into one cloud identity provider; bridged by a trust limited to three applications and directory logs in the SOC (work package SW-03) | One workforce identity provider |
| 6 | Application | New: One workforce identity provider (tools) | Develop. Human resources drives one identity per person (work package SW-03) | — |
| 7 | Application | Eliminated: Standing privilege on acquired servers and PCs (process) | Correctly eliminated. Tiering and just-in-time elevation; bridged by the first credential resets and alerts on privileged sign-ins (work package SW-05) | — |
| 8 | Application | Eliminated: Unmanaged supplier remote access (tools) | Correctly eliminated. Suppliers on named accounts with per-session approval; the dormant tool found in week one removed (work package SW-05) | — |
| 9 | Application | Eliminated: End-of-life acquired webshop | Correctly eliminated. Retired once its customers have moved; until then monthly external scans and a web application firewall by 31 January 2025 (SW-02) (work package SW-08) | Acquired customer accounts with fast password hashes and unverified email |
| 10 | Technology | Eliminated: Flat store networks in 40 stores (facilities) | Correctly eliminated. Standard site template with enclave gateways and network access control; bridged by endpoint detection and the connection zone (work package SW-06) | — |
| 11 | Technology | New: Terminal segment with P2PE in every store (tools) | Develop. Template and validated P2PE terminals (work package SW-06) | Flat store networks in 40 stores |

The Day-1 controls (T-03, T-04) appear as blocks present in both the baseline and the target; the connection zone is not a block, because it exists only between the estates and closes in the third tranche.

A bridge is not free. The connection zone slows integrations that need a new flow; endpoint detection on a flat network sees an attack but does not stop it spreading between store devices; a trust from the acquirer to the acquired directory lets anyone who controls that directory reach three acquirer applications. Each bridge therefore has an end: the store networks are rebuilt by the end of June 2025, standing privilege is removed by the end of 2025, and the trust ends when the directory is switched off in the third tranche.

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

Store operations asked that no security change close a store; network work runs overnight, store by store [6]. The data protection officer asked that no customer account be merged on an unverified email; the solution of D-01 requires proof of control at the time of linking [5]. The acquired security team asked what happens to their roles; one of them becomes the domain security architect for stores and operational technology [2].

The integration programme director asked that security not delay the tranches. The answer is the tranche gate: a security work package that is late holds its tranche, but nothing outside the gaps listed here may be raised as a new condition.

<a id="sec-next_steps"></a>

# Transition and Next Steps

Two orders matter. Standing privilege is removed in the acquired directory in the second tranche although the directory is switched off later: about 23 months is too long to leave the paths to administrator rights open [4] [8]. The customer account merge must finish before the acquired platform's contract ends, 14 months after closing [5]. The flat networks are rebuilt by the end of June 2025, before the PCI DSS assessment at the end of July. The security roadmap places the work packages in the three integration tranches; the control matrix tracks the Annex A controls of the acquired estate on the way.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 19.6: Day-1 security for the acquired chain*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch19-third-party-and-ecosystem-security.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 2.6: Standing up the practice after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch02-security-architecture-practice.qmd
3. DocForge security architecture examples (2026). *Day-1 case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/acquired-chain-day-one/assumptions.yaml
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.6: Consolidating three workforce directories*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch06-identity-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 8.6: Merging customer accounts after the acquisition*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch08-customer-and-partner-identity.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch11-network-security-architecture.qmd
7. PCI Security Standards Council (2019). *FAQ 1439: How do PCI DSS Requirements 2, 6 and 8 apply to SAQ A merchants?*. https://www.pcisecuritystandards.org/faqs/1439/
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.6: Removing standing privilege from store systems*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch07-authorization-and-access-governance.qmd
