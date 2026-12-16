# Cyber Recovery Plan: The Minimum Viable Company

*Recovery of central systems from the cyber recovery vault after a destructive attack*

2026-11-27
<a id="sec-scope_and_context"></a>

# Scope and Context

This plan restores the central systems of Quillmere's minimum viable company after a destructive attack, from the cyber recovery vault alone. The minimum viable company is stores trading with cards and cash, online ordering for the core range with home delivery, replenishment from the two largest distribution centres, customer refunds in stores, and payment of suppliers and staff, plus the price file distribution, the label printing service and the bank connectivity gateway that tracing added [1]. The board's severe-scenario objective is 24 hours to restore it, with degraded operations covering the gap [1].

The scenario is the one ordinary disaster recovery does not cover: the attacker has controlled production identity and the production cloud organization, the second region holds the same encryption as the first, and the production key service cannot be trusted or is gone [2]. Store back-office systems are out of scope; they restore from their own immutable backups under the separate backup identity domain, in 1 hour 40 minutes for a sample store in the quarterly tests [3], while restoring the store systems of the whole estate is the operational resilience plan's longer test. The cyber recovery vault of this plan is a different store of copies from that plan's immutable backup vault for store systems. The operational resilience plan for the six important business services, in the enterprise architecture cases, remains the reference for other scenarios such as a region outage or a provider failure.

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

In this plan the maximum tolerable period of each central row is the board's severe-scenario objective of 24 hours for the minimum viable company, not the impact tolerance the operational resilience plan sets for ordinary disruptions; the two are kept apart, and degraded operations cover the gap [1]. Store trading keeps its two-hour impact tolerance because it does not wait for central systems: store cells sell offline for up to four hours [4]. Recovery time objectives are cumulative from the declaration and follow the recovery sequence, not each system's own restore time, because nothing can be restored before identity, PKI and secrets [2]. The recovery point column gives the copy frequency, the best case. The real recovery point is the last copy verified clean before the compromise, which forensics chooses and which may be days old, up to the 35 days the copies are locked; orders since that point are re-entered from the payment provider's records and payroll is re-run from the bank's last confirmation [@vault-handbook-21-2; @vault-assumptions].

<a id="tbl-bcdr-bia"></a>**Table 1.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Bank connectivity gateway | Tier 1 | 24h | 22h | 24h | Backup and restore |
| Customer refunds in stores | Tier 1 | 24h | 20h | 24h | Backup and restore |
| Label printing | Tier 1 | 24h | 22h | 24h | Backup and restore |
| Online ordering (core range) | Tier 1 | 24h | 20h | 24h | Backup and restore |
| Payment integration | Tier 1 | 24h | 20h | 24h | Backup and restore |
| PKI and secrets | Tier 1 | 24h | 9h | 24h | Backup and restore |
| Platforms and data | Tier 1 | 24h | 16h | 24h | Backup and restore |
| Price file distribution | Tier 1 | 24h | 22h | 24h | Backup and restore |
| Store replenishment (two largest DCs) | Tier 1 | 24h | 22h | 24h | Backup and restore |
| Store trading with cards and cash | Tier 1 | 2h | 0m | 0m | Multi-site |
| Supplier and staff payment | Tier 1 | 24h | 22h | 24h | Backup and restore |
| Workforce identity | Tier 1 | 24h | 6h | 24h | Backup and restore |

The per-row objectives are the case's own; the step times come from the second exercise [@vault-handbook-21-6; @vault-assumptions].

**Table 2.** Impact tolerances and the severe-scenario objective {#tbl-tolerances} Store trading depends on no central system in the first hours: terminals authorize with the payment provider directly, and stores keep the last price file until distribution returns.

| Service | Impact tolerance (operational resilience plan) | Severe-scenario objective | Degraded operation in the gap |
| :--- | :--- | :--- | :--- |
| Online ordering | 4 hours | 24 hours | Orders paused; customers told when the shop reopens |
| Customer refunds | 24 hours | 24 hours | Store refund vouchers |
| Store replenishment | 24 hours | 24 hours | Manual order lists from the two largest distribution centres |
| Supplier payment | 72 hours | 24 hours for the minimum viable company | Payment runs re-run from the last export |

<a id="sec-risk_assessment"></a>

# Risk Assessment

An attacker who wants the retailer to pay must encrypt or destroy production, let replication carry the damage to the second region, and remove what would otherwise remain as a way back. The tree below shows those paths as they stood before the vault and the vault's answer to each.

<a id="fig-unrecoverable"></a>

![Attack tree. To make central systems unrecoverable, an attacker must do three things: encrypt production, which containment runbooks make harder but the plan assumes; let replication copy the encryption to the second region, answered by copies the vault pulls into compliance-mode storage; and remove the remaining way back, by changing backup policies through the production cloud organization, answered by a separate organization administered by two of four custodians, or by destroying the keys in the production key service, answered by escrowed keys in the vault's HSM partition, or by leaving nothing clean to rebuild identity, PKI and secrets from, answered by the rebuild material held in the vault.](draft_files/diagram-1.svg)

Figure 1. Attack tree diagram: Make central systems unrecoverable

Feasibility is rated against the central estate before the vault. The containment runbooks for store isolation, supplier access revocation and mass token revocation, the isolation of hypervisor management in the remaining data centre and the two-administrator rule for backup retention changes reduce the chance of the first branch; this plan assumes it succeeds anyway [5].

<a id="tbl-plan-risks"></a>**Table 3.** Risks to the plan

| Risk to the plan | Effect | Treatment |
| :--- | :--- | :--- |
| The vault's scope falls behind the estate | A step blocks on missing data or keys, as in the first exercise | Scope reviewed whenever an important service gains a dependency; daily key check [6] |
| Copies hold the attacker's tooling | The clean room restores the compromise | Malware scans and volume comparison before a copy is marked clean [6] |
| Custodians unavailable | No change or recovery approval | Four custodians, any two approve; out-of-band contact list |
| Payroll exports late in the sequence | Staff paid late | Payment runs are in the last step and inside the 24 hours; manual payroll run from the last bank confirmation as fallback |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

Central systems use one strategy, backup and restore into a clean room, because the scenario assumes that every warm copy is compromised. The vault holds what that strategy needs [6]:

- **Copies.** A collector inside the vault pulls daily copies of the order database, the customer data product, product, price and stock data, and finance and payroll exports into storage with compliance-mode retention for 35 days, plus monthly copies kept for a year. Production cannot push to or delete from the vault.
- **Rebuild material.** Infrastructure code, golden images, the directory and identity provider configuration and PKI materials.
- **Keys.** Escrowed copies of the keys needed to decrypt the copied data, in a dedicated HSM partition. Since the first exercise, every customer-managed key that protects in-scope data is escrowed automatically when it is created: the key service raises an event, and the vault's collector pulls the key wrapped under the HSM partition's import key, so production still never writes into the vault; and a daily check compares the keys used by copied data with the keys in escrow.
- **Clean room.** A template deployed inside the vault organization in about two hours.

The diagram shows the vault and its one-way relation to production.

<a id="fig-vault"></a>

![The cyber recovery vault is a separate cloud organization with its own identity provider, used by four custodians with hardware keys. Its collector pulls daily copies from production into immutable storage. Copies are scanned for malware and compared with expected volumes before they are marked clean. Escrowed keys sit in a dedicated HSM partition. Rebuild material holds infrastructure code, golden images, identity configuration and PKI materials. The clean room is deployed from the vault's template and restores from the clean copies, the keys and the rebuild material.](draft_files/diagram-2.svg)

Figure 2. Container diagram: The cyber recovery vault

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**Declaration.** The crisis committee declares a destructive attack on central systems when production identity or the cloud organization cannot be trusted. The declaration starts the 24-hour clock and moves the response to the out-of-band collaboration tenant with pre-provisioned accounts [1].

**Sequence.** The recovery follows the order every runbook starts from, because every important service depends on workforce identity, PKI and the secrets manager [2]:

<a id="tbl-sequence"></a>**Table 4.** Recovery sequence

| Step | Restores | Measured in exercise 2 | Cumulative |
| :--- | :--- | :--- | :--- |
| 1 | Clean room deployed (about 2 hours), recovery point chosen, then directory, identity provider and DNS | 6 hours | 6 hours |
| 2 | PKI and secrets manager | 3 hours | 9 hours |
| 3 | Logging, container platform, data stores from clean copies | 7 hours | 16 hours |
| 4 | Order platform, payment integration, refunds, replenishment, price files, bank gateway and supplier payment | 6 hours | 22 hours |

The step times are the second exercise's [6]. Online ordering took its first orders at hour 20, before the last applications of step 4 finished.

**Return to normal.** Production is rebuilt from the clean room outward, not the other way round: the restored systems become production, and the compromised estate is kept for forensics until the incident is closed.

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 5.** Roles

| Role | Who | Decides or does |
| :--- | :--- | :--- |
| Crisis committee | Chief executive, chief financial officer, CISO, general counsel | Declaration; ransom position; external communication |
| Recovery lead | Head of infrastructure | Runs the sequence; chooses the recovery point with forensics |
| Vault custodians | Four named engineers, two needed | Approve clean room deployment and key use |
| Business owners | Owners of the minimum viable company's services | Degraded operations; acceptance of each restored service |
| Incident response retainer | External provider | Forensics; confirms the recovery point is clean |

The board's position is not to pay a ransom except under conditions the crisis committee decides with legal advice [5].

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

Automated restore tests run weekly on samples of central backups, a full restore of one important service runs quarterly, and the vault's full exercise runs twice a year [@vault-handbook-21-5; @vault-handbook-21-6].

<a id="tbl-bcdr-tests"></a>**Table 6.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Bank connectivity gateway | 2026-11-07 | Pass |
| Customer refunds in stores | 2026-11-07 | Pass |
| Label printing | 2026-11-07 | Pass |
| Online ordering (core range) | 2026-11-07 | Pass |
| Payment integration | 2026-11-07 | Pass |
| PKI and secrets | 2026-11-07 | Pass |
| Platforms and data | 2026-11-07 | Pass |
| Price file distribution | 2026-11-07 | Pass |
| Store replenishment (two largest DCs) | 2026-11-07 | Pass |
| Store trading with cards and cash | 2026-11-07 | Pass |
| Supplier and staff payment | 2026-11-07 | Pass |
| Workforce identity | 2026-11-07 | Pass |

The first full exercise in August stopped for about nine hours at the data step. The order database copies were correct, but they were encrypted under a customer-managed key held only in the production key service, which the scenario treated as destroyed; the key had been created after the vault's scope was set and was never escrowed [6]. The team continued by simulating access to production keys, so the exercise did not prove the objective [6]. Automatic escrow, the daily key check and a restore of the customer data product with escrowed keys in every exercise followed [6].

The second full exercise on 7 November restored the central systems in about 22 hours using only vault assets [@vault-handbook-21-6; @vault-assumptions]. Identity took the largest share, six of the 22 hours, as it does in most recoveries; shortening it is the aim of the next exercise in May 2027 [@vault-handbook-21-2; @vault-assumptions].

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The plan is reviewed after every full exercise and whenever an important service gains a dependency. A change of the minimum viable company's definition by the board forces a review of the vault's scope first.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.4: Minimum viable company*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.2: Cyber recovery: immutable backups, vaults and clean rooms*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 4.6: Quantifying ransomware risk for store operations*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch04-security-risk-engineering.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.1: Assume breach and blast radius*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.3: Ransomware-resilient design*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.6: A cyber recovery vault for important business services*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
