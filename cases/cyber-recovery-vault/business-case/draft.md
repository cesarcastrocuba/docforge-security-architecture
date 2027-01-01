# Business Case: Cyber Recovery Vault for the Minimum Viable Company

*Five Case Model, full business case for recovering central systems after a destructive attack*

2025-09-19
<a id="sec-executive_summary"></a>

# Executive Summary

Quillmere Retail Group asks the risk committee to fund a cyber recovery vault and clean room for the central systems of its minimum viable company: a separate cloud organization with its own identity provider, daily pulled copies of the data the minimum viable company needs, escrowed keys and a recovery sequence that can run without anything from production [1]. Today a full compromise of central systems would take about five days to recover from, against the board's 24-hour objective [1] [2]. The vault is the only option that meets every critical success factor, and it has the highest net present value of the short list. It is estimated at about 1.9 million euros to build over about ten months and about 420,000 euros a year to run, before the 20% optimism bias the appraisal adds to its costs. A contingency of 15% of the build, 285,000 euros, is held outside the appraisal [1] [3]. The loss estimates and cash flows are illustrative [3].

This document follows [HM Treasury, Guidance on developing business cases: the Five Case Model (2026)](https://www.gov.uk/government/publications/guidance-on-developing-business-cases/guidance-on-developing-business-cases-for-projects-and-programmes) and [HM Treasury, The Green Book: appraisal and evaluation in central government (2026)](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-strategic_case"></a>

# Strategic Case

The board defined the minimum viable company as stores trading with cards and cash, online ordering for the core range with home delivery, replenishment from the two largest distribution centres, customer refunds in stores, and payment of suppliers and staff; tracing dependencies added the price file distribution, the label printing service and the bank connectivity gateway. It set a severe-scenario objective of 24 hours to restore it, with degraded operations covering the gap [2].

Stores are already covered. In April the committee approved the store ransomware option that brought the modelled 90th-percentile annual loss from about 21 million to about 5 million euros, within its tolerance of 8 million: supplier access through the zero trust gateway, tiering of store servers, a separate identity domain for backup administration, and isolated, immutable store backups with a tested two-hour restore [4] [3]. The central systems the minimum viable company depends on are not:

<a id="tbl-weaknesses"></a>**Table 1.** Why today's backups would not restore the minimum viable company

| Weakness | Why it defeats recovery |
| :--- | :--- |
| Replication to the second region | Copies any encryption within seconds [5] |
| Backup policies reachable through the production cloud organization | An attacker with organization rights can shorten retention or delete policies [1] |
| Keys for the order database and the customer data product only in the production key service | Copies cannot be decrypted if that service is lost [1] |
| Identity, PKI and secrets rebuilt from production | Every service depends on them, and a compromised directory cannot be trusted [5] |

A recovery exercise estimated about five days to rebuild workforce identity, PKI, the secrets manager, the order platform and the payment integration after a full compromise [1].

<a id="tbl-spending-objectives"></a>**Table 2.** SMART spending objectives

| ID | Spending objective | Measure | Target | By |
| :--- | :--- | :--- | :--- | :--- |
| SO-1 | Restore the central systems of the minimum viable company after a destructive attack within the board's objective | Hours to restore in a full exercise using only vault assets | 24 hours or less | 2026-12-31 |
| SO-2 | Keep copies of the minimum viable company's data out of reach of production administrators | Share of in-scope data copied daily into the vault | 100% | 2026-07-31 |
| SO-3 | Hold every key needed to decrypt the copies in the vault | Keys used by copied data that are escrowed in the vault | 100% | 2026-07-31 |
| SO-4 | Prove recovery regularly | Full recovery exercises a year | 2 | 2026-12-31 |

The main dependency is the minimum viable company's dependency map, which sets the vault's scope; the main risk is that the scope falls behind the estate.

<a id="sec-economic_case"></a>

# Economic Case

<a id="tbl-critical-success-factors"></a>**Table 3.** Critical success factors

| ID | Critical success factor | Description |
| :--- | :--- | :--- |
| CSF-1 | **Strategic fit and business needs** | Meets the board's 24-hour severe-scenario objective for the minimum viable company |
| CSF-2 | **Potential value for money** | Maximises the reduction in expected loss from a destructive attack against its cost over the decision year and five years of operation |
| CSF-3 | **Supplier capacity and capability** | The platform and security teams or the market can deliver it within a year |
| CSF-4 | **Potential affordability** | Fits the security investment envelope agreed by the risk committee |
| CSF-5 | **Potential achievability and control** | Shares no identity or administration with production and keeps crown-jewel data and keys under the retailer's control |

<a id="tbl-options-longlist"></a>**Table 4.** Long list of options

| Option | Kind | CSFs met | Outcome |
| :--- | :--- | :--- | :--- |
| **O-1** Business as usual | Business as usual | — | Shortlisted |
| **O-2** Strengthen existing backups | Do minimum | CSF-3, CSF-4 | Shortlisted |
| **O-3** Recovery-as-a-service provider | More ambitious | CSF-1, CSF-3 | Discarded: Fails control: crown-jewel data and keys in provider custody and recovery depends on the provider's capacity in a sector-wide event; value and affordability not assessed because no quotation was requested |
| **O-4** Own cyber recovery vault and clean room | Preferred way forward | All | Shortlisted |
| **O-5** Second copy of the whole estate in another provider | Other | CSF-1, CSF-5 | Discarded: Fails value for money and affordability: duplicates the whole estate to protect the minimum viable company |

Benefits are the reduction in expected annual loss from a destructive attack on central systems. The store decision used calibrated ranges and a simulation against the committee's tolerance [4]; this case uses a simpler form of the same reasoning, with point estimates of how often such an attack succeeds and what each day of lost central systems costs, and a full simulation is planned for the next yearly risk review. The benefit starts in year 2: the vault is built until month 10 and first exercised in month 11, so year 1 carries its running cost and no benefit. The case assumes a 10% annual probability and about 4.5 million euros of loss for each day the minimum viable company runs degraded, so today's five days carry an expected loss of about 2.25 million euros a year. The vault brings recovery to about one day and the expected loss to about 0.45 million, a reduction of about 1.8 million euros a year. Strengthening the existing backups protects the copies but still leaves identity, PKI and keys to rebuild from a compromised production estate, so recovery stays near four days and the reduction is about 0.45 million euros a year [3].

<a id="tbl-economic-appraisal"></a>**Table 5.** Economic appraisal of the short list (discounted at 3.5%, costs include optimism bias)

| Shortlisted option | PV costs (EUR thousand) | PV benefits (EUR thousand) | NPSV (EUR thousand) | BCR |
| :--- | ---: | ---: | ---: | ---: |
| **O-4 Own cyber recovery vault and clean room** | 4,556 | 6,388 | 1,832 | 1.40 |
| O-2 Strengthen existing backups | 727 | 2,032 | 1,304 | 2.79 |
| O-1 Business as usual | 0 | 0 | 0 | — |

The appraisal covers the decision year and five years of operation, discounted at 3.5%, with optimism bias of 10% for strengthening backups and 20% for the vault, which has never been built here. The recovery-as-a-service option was rejected on control, before any quotation was asked for, so its value and affordability are not assessed: the copies of the order database, customer data and payroll exports would sit in the provider's custody, and recovery would depend on the provider's capacity at the moment a sector-wide attack hits many of its customers [1].

<a id="sec-sensitivity"></a>

## What would change the answer

The vault's benefit rests on two estimates nobody can verify: how often such an attack succeeds and what a degraded day costs. The table changes one input at a time and leaves the rest of the appraisal as it is.

<a id="tbl-sensitivity"></a>**Table 6.** Net present value in EUR thousand when one input changes

| Input changed | Vault (O-4) | Strengthened backups (O-2) |
| :--- | ---: | ---: |
| None: 10% a year, 4.5 million euros a day | 1,832 | 1,304 |
| Attack probability 5% | −1,362 | 289 |
| Attack probability 7.5% | 235 | 797 |
| Attack probability 15% | 5,026 | 2,320 |
| Loss of 2 million euros a day | −1,716 | 176 |
| Loss of 3 million euros a day | −297 | 627 |
| Vault recovers in two days, not one | 235 | 1,304 |
| Vault build costs 50% more | 692 | 1,304 |
| Vault contingency of 285 spent in full, on top of the 20% bias | 1,547 | 1,304 |

The vault pays for itself above an attack probability of about 7% a year, and beats the cheaper option above about 8.8%. Below that, strengthened backups are the better investment on money alone. They still leave recovery near four days, so the committee would be choosing to miss its own 24-hour objective. The recommendation holds on value if the committee believes in one successful attack in 11 years or more often, and on the objective in every case.

<a id="sec-benefits_map"></a>

## How the benefits arise

<a id="tbl-benefits-map"></a>**Table 7.** Benefits map

| Output | Business change | Benefit | Owner |
| :--- | :--- | :--- | :--- |
| Vault organization, identity and custodians | Recovery does not depend on production identity | Recovery possible after full compromise | Chief information security officer |
| Daily pulled copies with compliance retention | Clean copies for 35 days and monthly for a year | A recovery point before the compromise | Head of infrastructure |
| Escrowed keys in a dedicated HSM partition | Copies decrypt without the production key service | No step blocked by missing keys | Chief security architect |
| Clean room template and automated sequence | Rebuild in a known order in about two hours of setup | Recovery within 24 hours | Head of infrastructure |

<a id="sec-commercial_case"></a>

# Commercial Case

The vault is built by the platform and security teams in a separate organization of the primary cloud provider, with its own identity provider; no new provider relationship is needed [1]. The dedicated HSM partition and the malware-scanning service for copies are bought as extensions of existing contracts. The incident response retainer is extended to include participation in the full exercises.

<a id="sec-financial_case"></a>

# Financial Case

Funding comes from the security investment envelope, with the build in the 2025 and 2026 budgets and the running cost, mostly storage, the HSM partition and the custodians' time, in the infrastructure run budget from 2026. A contingency of 15% of the build, 285,000 euros, is held by the sponsor. It is not in the net present value of the economic case; the sensitivity table shows the value if all of it is spent. The cyber insurer has said it will review the vault's exercise evidence at the next renewal [3].

<a id="sec-management_case"></a>

# Management Case

The chief information security officer is the senior responsible owner; the head of infrastructure runs the build and the exercises. Four custodians administer the vault with hardware security keys, and any two must approve a change [1].

<a id="tbl-delivery"></a>**Table 8.** Delivery plan

| Milestone | Month | Evidence |
| :--- | :--- | :--- |
| Vault organization, identity and custodians | 2 | Two-of-four approval tested |
| Copies of the order database and customer data product | 5 | Volume checks and malware scans pass for 30 days |
| All in-scope data, configurations and escrowed keys | 8 | Coverage report against the dependency map |
| Clean room template and recovery sequence | 10 | Each recovery step rehearsed on its own |
| First full exercise | 11 | Exercise report to the risk committee |

The milestones and months are the case's own [3]. Benefits are measured, not assumed: the recovery time in each full exercise, the share of in-scope data copied and the share of keys in escrow are reported to the risk committee after each exercise. The vault's scope is reviewed whenever an important service gains a dependency [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.6: A cyber recovery vault for important business services*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.4: Minimum viable company*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
3. DocForge security architecture examples (2026). *Cyber recovery vault case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cyber-recovery-vault/assumptions.yaml
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 4.6: Quantifying ransomware risk for store operations*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch04-security-risk-engineering.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.2: Cyber recovery: immutable backups, vaults and clean rooms*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
