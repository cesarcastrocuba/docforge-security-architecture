# Cyber Recovery Plan: The Minimum Viable Company

*Recovery of central systems from the cyber recovery vault after a destructive attack*

2026-12-04
<a id="sec-scope_and_context"></a>

# Scope and Context

This plan restores the central systems of Quillmere's minimum viable company after a destructive attack, from the cyber recovery vault alone. The minimum viable company is stores trading with cards and cash, online ordering for the core range with home delivery, replenishment from the two largest distribution centres, customer refunds in stores, and payment of suppliers and staff, plus the price file distribution, the label printing service and the bank connectivity gateway that tracing added [1]. The board's severe-scenario objective is 24 hours to restore it, with degraded operations covering the gap [1].

The scenario is the one ordinary disaster recovery does not cover: the attacker has controlled production identity and the production cloud organization, the second region holds the same encryption as the first, and the production key service cannot be trusted or is gone [2]. Store back-office systems are out of scope; they restore from their own immutable backups under the separate backup identity domain, in 1 hour 40 minutes for a sample store in the quarterly tests [3], while restoring the store systems of the whole estate is the operational resilience plan's longer test. The cyber recovery vault of this plan is a different store of copies from that plan's immutable backup vault for store systems. The operational resilience plan for the six important business services, in the enterprise architecture cases, remains the reference for other scenarios such as a region outage or a provider failure.

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

In this plan the maximum tolerable period of each central row is the board's severe-scenario objective of 24 hours for the minimum viable company, not the impact tolerance the operational resilience plan sets for ordinary disruptions; the two are kept apart, and degraded operations cover the gap [1]. Store trading has two rows, and both carry the two-hour impact tolerance of store sales as their maximum tolerable period. Cached decisions and offline tills are how stores stay inside that tolerance, not a longer allowance. For the first three to four hours trading does not wait for central systems: tills trade offline for two hours [3], and the store access design gives staff who were already signed in at least about three. After that trading does wait: [Store trading when cached decisions expire](#sec-store_trading) explains why, and why the row has failed. The strategy column can only name a disaster recovery pattern. For the second row, pilot light stands for the signed emergency store policy held at every gateway and released within the hour. Until that policy exists, the real strategy is a manual workaround: the printed price list of [Store trading when cached decisions expire](#sec-store_trading). The cached-decision row was last tested in the 30-minute outage tests that closed the rollout's fourth wave on 24 April 2026. The last four-hour outage test ran in one store of each region in September 2025. Recovery time objectives were set in version 1.0, before either full exercise, and leave one to two hours at each step for what a real night adds. They are cumulative from the declaration and follow the recovery sequence, not each system's own restore time, because nothing can be restored before identity, PKI and secrets [2]. The recovery point column gives the 24 hours between copies, which would be the loss if the newest copy were clean. In this scenario it is not: the usable copy is the last one taken before the attacker's first activity, and the second exercise went back ten days. [Data loss in the severe scenario](#sec-recovery_point) shows what that means for each data set and who has accepted it [2] [4].

<a id="tbl-bcdr-bia"></a>**Table 1.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Bank connectivity gateway | Tier 1 | 24h | 23h | 24h | Backup and restore |
| Customer refunds in stores | Tier 1 | 24h | 21h | 24h | Backup and restore |
| Label printing | Tier 1 | 24h | 23h | 24h | Backup and restore |
| Online ordering (core range) | Tier 1 | 24h | 21h | 24h | Backup and restore |
| Payment integration | Tier 1 | 24h | 21h | 24h | Backup and restore |
| PKI and secrets | Tier 1 | 24h | 11h | 24h | Backup and restore |
| Platforms and data | Tier 1 | 24h | 18h | 24h | Backup and restore |
| Price file distribution | Tier 1 | 24h | 23h | 24h | Backup and restore |
| Store replenishment (two largest DCs) | Tier 1 | 24h | 23h | 24h | Backup and restore |
| Store trading after cached decisions expire | Tier 1 | 2h | 1h | 0m | Pilot light |
| Store trading on cached decisions (three to four hours) | Tier 1 | 2h | 0m | 0m | Multi-site |
| Supplier and staff payment | Tier 1 | 24h | 23h | 24h | Backup and restore |
| Workforce identity | Tier 1 | 24h | 8h | 24h | Backup and restore |

The per-row objectives are the case's own; the measured times are in [Table 6](#tbl-sequence) [5] [4]. Every central row is **partial**. Each service was restored inside its time objective, and none is ready for a real night, for up to three reasons:

- **Old credentials.** Accounts, secrets and certificates came back as they were in the copies, so an attacker who had taken them could have used them again. [Replacing credentials before anything is trusted](#sec-credential_reset) adds their replacement.
- **Old data.** Order, price, stock, customer and finance data were ten or eleven days old, and nobody practised filling the gap.
- **Simulated counterparts.** Card payments and refunds ran in the payment provider's test environment, and a controller played the bank. A real recovery needs both to accept connections and certificates from a new environment.

<a id="tbl-tolerances"></a>**Table 2.** Impact tolerances and the severe-scenario objective

| Service | Impact tolerance (operational resilience plan) | Severe-scenario objective | Degraded operation in the gap |
| :--- | :--- | :--- | :--- |
| Online ordering | 4 hours | 24 hours | Orders paused; customers told when the shop reopens |
| Customer refunds | 24 hours | 24 hours | Store refund vouchers |
| Store replenishment | 24 hours | 24 hours | Manual order lists from the two largest distribution centres |
| Supplier payment | 72 hours | 24 hours for the minimum viable company | Payment runs re-run from the last export |

<a id="sec-recovery_point"></a>

## Data loss in the severe scenario

The ten days are the cost of a clean copy: forensics placed the attacker's first activity nine days before the exercise. The retention sets the limit at 35 days for daily copies; an attacker who was inside for longer leaves only the monthly ones. The table shows the point the second exercise reached, how the gap is filled and what stays lost. The named owners accepted that loss with this version [4].

<a id="tbl-recovery-point"></a>**Table 3.** Recovery point in the second exercise and accepted data loss

| Data set | Point reached | How the gap is filled | What stays lost | Accepted by |
| :--- | :--- | :--- | :--- | :--- |
| Orders and refunds | 10 days | Order lines and addresses from the confirmation messages, which the sending provider keeps for 35 days, and from the carriers' manifests; amounts, payments and refunds from the payment provider's records | An order whose lines cannot be rebuilt is cancelled and refunded in full | Business owner of online ordering |
| Products, prices and stock | 11 days, because the newest clean copy failed the volume check | Prices from the last price file the stores hold; stock from a count in the two distribution centres | Price changes not yet sent to stores; stock is wrong until the count ends | Business owner of replenishment |
| Customer data | 10 days | Erasures and withdrawn consents re-applied from the privacy request service's receipts before the data is used | Changes of address and new consents; no marketing until customers confirm them | Data domain owner, customer |
| Finance and payroll | 10 days | Supplier invoices requested again; payments compared with the bank's statement | None in payments: no run starts before that comparison, so nobody is paid twice | Chief financial officer |
| Directory and access rights | 10 days | Joiners, leavers and new rights confirmed by human resources and managers before an account is enabled | An account nobody confirms stays disabled | Chief information security officer |

The payment provider's records alone cannot rebuild an order, because they hold an amount and a token and no order lines. Confirmation messages do hold them, but reading them back is slow. The order service will therefore also write every accepted order to an append-only journal, which the vault's collector pulls every hour. Journal entries are replayed as data after a schema check and a match with the payment provider's records, so the journal can be newer than the clean copy without bringing the attacker's changes back with it. If forensics finds a compromise older than 35 days, the crisis committee chooses between a monthly copy and a longer cleaning of a newer one.

<a id="sec-store_trading"></a>

## Store trading when cached decisions expire

In the first hours stores need no central system: terminals authorize with the payment provider directly, tills use the last price file, and staff who are signed in keep their session decisions in the site gateway's cache. Those decisions expire four hours after they were made and are renewed every hour while the decision point answers, so an entry can already be an hour old when the attack comes: staff have three to four hours. Nobody else can sign in to the store applications, because every new sign-in needs the central policy decision point, and in this scenario it is gone. When the shift changes, or if the attack comes before opening, there is no cached decision to use at all. What then remains is the tills' own offline mode, in which any rostered cashier can sell from the last price file for up to two hours.

The decision point became a dependency of store trading during the store zero trust rollout, which ended in June 2026. The vault's scope was set before that and was not reviewed for it. A warning existed. The store reference architecture of 31 July 2026 says that this plan must know about the dependency, but the document went to the store programme and nobody sent it to the owner of this plan, whose version 1.0 was a week old. The exercise designers had built inject I-06 around this question; the plan's owner learned of the dependency only when it was asked. The second exercise found the gap again, through a simple question from store managers, whether they could sell tomorrow as well as today, which nobody could answer with yes. Until the actions below are done, the plan covers store trading for three to four hours plus two on offline tills, so five to six at best and two at worst, and the central systems need 22, or at least 25 with the credentials replaced [4].

Two things cover the months until then. As a stopgap, every store receives by 11 December 2026 a printed price list of its 300 best-selling articles, receipt pads and a one-page instruction. When the tills stop, staff type the amount into the payment terminal, which reaches the payment provider without central systems, or take cash. This keeps a reduced range on sale and has not been tested in an exercise. The risk that remains, stores that sell little or nothing for most of a day during the December peak or later, was proposed by the head of store operations and accepted by the risk committee on 4 December 2026, until the May 2027 exercise. If an action below misses its date, the acceptance returns to the committee [4].

<a id="tbl-store-actions"></a>**Table 4.** Actions for store trading

| Action | Owner | Due |
| :--- | :--- | :--- |
| Add the decision point and the policy repository to the vault's scope, and to step 1 of the sequence, directly after the identity provider | Head of infrastructure | 2027-02-26 |
| Prepare an emergency store policy: signed in advance, held at every gateway, released by two custodians, valid for 24 hours and renewable once by the same approval. It allows sales on enrolled devices to staff on the store's roster and refuses refunds, price changes and administration | Security architecture | 2027-03-26 |
| Test both in one store of each region, with the decision point unreachable for eight hours | Store operations | Before the May 2027 exercise |
| Add "new dependency of a minimum viable company service" as a question in every design authority review, with the answer sent to the owner of this plan | Chief security architect | 2026-12-18 |
| Give every store the printed price list, receipt pads and instruction | Head of store operations | 2026-12-11 |

An emergency policy that lets people sell without a fresh decision is a weakness an attacker could want. That is why it covers sales only, expires by itself, and needs the same two approvals as a change to the vault.

<a id="sec-risk_assessment"></a>

# Risk Assessment

An attacker who wants the retailer to pay must encrypt or destroy production, let replication carry the damage to the second region, and remove what would otherwise remain as a way back. The tree below shows those paths as they stood before the vault and the vault's answer to each.

<a id="fig-unrecoverable"></a>

![Attack tree. To make central systems unrecoverable, an attacker must do three things: encrypt production, which containment runbooks make harder but the plan assumes; let replication copy the encryption to the second region, answered by copies the vault pulls into compliance-mode storage; and remove the remaining way back, by changing backup policies through the production cloud organization, answered by a separate organization administered by two of four custodians, or by destroying the keys in the production key service, answered by escrowed keys in the vault's HSM partition, or by leaving nothing clean to rebuild identity, PKI and secrets from, answered by the rebuild material held in the vault.](draft_files/diagram-1.svg)

Figure 1. Attack tree diagram: Make central systems unrecoverable

Feasibility is rated against the central estate before the vault. The containment runbooks for store isolation, supplier access revocation and mass token revocation, the isolation of hypervisor management in the remaining data centre and the two-administrator rule for backup retention changes reduce the chance of the first branch; this plan assumes it succeeds anyway [6].

<a id="tbl-plan-risks"></a>**Table 5.** Risks to the plan

| Risk to the plan | Effect | Treatment |
| :--- | :--- | :--- |
| The vault's scope falls behind the estate | A step blocks on missing data or keys, as in the first exercise | Scope reviewed whenever an important service gains a dependency; daily key check [5] |
| Copies hold the attacker's tooling | The clean room restores the compromise | Malware scans and volume comparison before a copy is marked clean [5] |
| The attacker returns with credentials taken before the attack | The restored systems are compromised again within hours | Replacement of credentials and the gate in [Replacing credentials before anything is trusted](#sec-credential_reset); at least three hours, not yet exercised |
| A counterpart refuses the rebuilt environment | Payments, refunds or the bank run wait for new certificates and allow lists | Contacts and certificate procedure agreed with the payment provider and the bank; connection test with each in 2027 |
| Custodians unavailable | No change or recovery approval | Four custodians, any two approve; out-of-band contact list |
| Payroll exports late in the sequence | Staff paid late | Payment runs are in the last step and inside the 24 hours; manual payroll run from the last bank confirmation as fallback |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

Central systems use one strategy, backup and restore into a clean room, because the scenario assumes that every warm copy is compromised. The vault holds what that strategy needs [5]:

- **Copies.** A collector inside the vault pulls daily copies of the order database, the customer data product, product, price and stock data, and finance and payroll exports into storage with compliance-mode retention for 35 days, plus monthly copies kept for a year. Production cannot push to or delete from the vault.
- **Rebuild material.** Infrastructure code, golden images, the directory and identity provider configuration and PKI materials.
- **Keys.** Escrowed copies of the keys needed to decrypt the copied data, in a dedicated HSM partition. Since the first exercise, every customer-managed key that protects in-scope data is escrowed automatically when it is created, and a daily check compares the keys used by copied data with the keys in escrow [5].
- **Clean room.** A template deployed inside the vault organization in about two hours.

Escrow only works if the key can leave the place where it was made, and a key generated inside the cloud provider's key service cannot. Keys for in-scope data are therefore generated in the retailer's own HSM and imported into the production key service. At creation the same key is wrapped under the public key of the vault's HSM partition, and the vault pulls the wrapped copy, so production still never writes into the vault. A preventive policy refuses in-scope storage whose key was not imported this way. The order database and the customer data product were moved to imported keys in September 2026. Copies made before that stayed under keys the vault does not hold, and a copy in compliance mode cannot be re-encrypted in place. While the old keys still answered, a one-time job in the vault was therefore allowed to decrypt with them: it restored each monthly copy, encrypted it under the new key and wrote it as a new locked copy with its original date; the daily copies simply aged out after 35 days [4].

The diagram shows the vault and its one-way relation to production.

<a id="fig-vault"></a>

![The cyber recovery vault is a separate cloud organization with its own identity provider, used by four custodians with hardware keys. Its collector pulls daily copies from production into immutable storage. Copies are scanned for malware and compared with expected volumes before they are marked clean. Escrowed keys sit in a dedicated HSM partition, which pulls wrapped copies of in-scope keys from the retailer's own HSM, where those keys are generated. Rebuild material holds infrastructure code, golden images, identity configuration and PKI materials. The clean room is deployed from the vault's template and restores from the clean copies, the keys and the rebuild material.](draft_files/diagram-2.svg)

Figure 2. Container diagram: The cyber recovery vault

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**Declaration.** The crisis committee declares a destructive attack on central systems when production identity or the cloud organization cannot be trusted. The declaration starts the 24-hour clock and moves the response to the out-of-band collaboration tenant with pre-provisioned accounts [1].

**Sequence.** The recovery follows the order every runbook starts from, because every important service depends on workforce identity, PKI and the secrets manager [2]:

<a id="tbl-sequence"></a>**Table 6.** Recovery sequence, measured times, objectives and estimate, in hours since the declaration

| Step | Restores | Duration in exercise 2 | Reached at | Objective | Estimate with credentials replaced |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Clean room deployed (about 2 hours), recovery point chosen, then directory, identity provider and DNS | 6 hours | Hour 6 | 8 hours | Hour 8 |
| 2 | PKI and secrets manager | 3 hours | Hour 9 | 11 hours | Hour 12 |
| 3 | Logging, container platform, data stores from clean copies | 7 hours | Hour 16 | 18 hours | Hour 19 |
| 4 | Order platform, payment integration, refunds, replenishment, price files, bank gateway and supplier payment | 6 hours | Hour 22; online ordering at hour 20 | 23 hours; online ordering 21 | Hour 25; online ordering at hour 23 |

The step times are the second exercise's [5]. Every step finished inside its objective, the last one with an hour to spare. The last column adds two hours to step 1 and one to step 2 for the replacement of credentials described below, which no exercise has run. On that estimate a real recovery ends at hour 25 at the earliest, at least one hour after the board's objective [4]. The estimate leaves out four things: the gate before any connection, with the scan of the restored systems and its two signatures; the opening of the routes one at a time, with the payment provider and the bank accepting new certificates; the store decision point that [Table 4](#tbl-store-actions) adds to step 1; and the data gap, whose filling goes on beside trading for days. Nobody has timed the first three.

<a id="sec-credential_reset"></a>

## Replacing credentials before anything is trusted

A clean copy of the directory is free of the attacker's tools and still full of secrets the attacker may hold: password hashes, service accounts, the key that signs directory tickets, application secrets and the keys of the certificate authorities. Restoring them as they were would open the new environment with the old keys. Each is replaced in the clean room, before the step that depends on it [2] [4]:

- **Step 1, directory and identity provider.** All accounts start disabled except those of the recovery team. Privileged and service accounts get new credentials. The key that signs directory tickets is changed twice, because the directory also accepts the previous one, and so are the machine accounts of the domain controllers. The identity provider gets new token-signing keys, and trusts with other directories stay cut. Other staff enrol again, with their identity checked by their manager, when their service returns.
- **Step 2, secrets and certificates.** Every secret an application of the minimum viable company uses is generated again, from the list the vault holds; the rest stay locked. Database passwords, API keys and the credentials for the payment provider and the bank are included; the last two need the counterpart's action.
- **Step 3, data.** Restored data is written under new encryption keys. The old ones were in the production key service, and escrow keeps them only for reading the copies.

The certificate authorities need a decision each, because replacing one has very different costs. The retailer's private PKI has an offline root and three issuing authorities, for workloads, devices and users [7].

<a id="tbl-ca-decisions"></a>**Table 7.** Decisions on the certificate authorities

| Authority | Assumption after the attack | Decision |
| :--- | :--- | :--- |
| Offline root | Not reached: it is powered on only for ceremonies | Kept, and used in the clean room to sign the new issuing authorities. If forensics finds that it was used, a new root is needed. It would have to reach every device and counterpart, which takes weeks, so the crisis committee decides |
| Issuing authorities for workloads and users | Compromised: the attacker could have had certificates signed, even if the key never left its HSM | Revoked and replaced in step 2; every certificate issued again |
| Issuing authority for devices | Compromised, but its certificates sit on tills, handhelds and gateways in every store | Issues nothing more. Existing certificates are accepted only for devices on the vault's enrolment list; devices move to a new authority store by store after the recovery |

**Gate before any connection.** The clean room has no route to the stores, customers, the payment provider or the bank until the recovery lead and the incident response retainer have both signed that:

1. no enabled account, secret or token-signing key dates from before the declaration;
2. the old issuing authorities for workloads and users are no longer trusted by any restored system;
3. the restored systems were scanned and show no sign of the attacker;
4. logging works and security operations can see it.

Two custodians then open the routes one at a time.

<a id="tbl-sequence-actions"></a>**Table 8.** Actions for the recovery sequence

| Action | Owner | Due |
| :--- | :--- | :--- |
| Script the replacement of credentials, secrets and issuing authorities, and time it in the clean room together with the gate | Head of infrastructure | 2027-03-26 |
| Bring the whole sequence, gate included, back under 24 hours: replace the secrets that steps 3 and 4 do not wait for while the data restores, and automate the directory restore | Head of infrastructure | Before the May 2027 exercise |
| Write accepted orders to the append-only journal and let the vault's collector pull it | Business owner of online ordering | 2027-04-09 |

Until an exercise shows less than 24 hours with these steps in it, the plan reports the board's objective as met for restoring systems and open for a recovery that could be trusted.

**Return to normal.** Production is rebuilt from the clean room outward, not the other way round: the restored systems become production, and the compromised estate is kept for forensics until the incident is closed.

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 9.** Roles

| Role | Who | Decides or does |
| :--- | :--- | :--- |
| Crisis committee | Chief executive, chief financial officer, CISO, general counsel | Declaration; ransom position; external communication |
| Recovery lead | Head of infrastructure | Runs the sequence; chooses the recovery point with forensics; signs the gate before any connection |
| Vault custodians | Four named engineers, two needed | Approve clean room deployment and key use; open connections after the gate |
| Business owners | Owners of the minimum viable company's services | Degraded operations; filling the data gap; acceptance of each restored service |
| Incident response retainer | External provider | Forensics; confirms the recovery point is clean; signs the gate |

The board's position is not to pay a ransom except under conditions the crisis committee decides with legal advice [6].

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

Automated restore tests run weekly on samples of central backups, a full restore of one important service runs quarterly, and the vault's full exercise runs twice a year [8] [5].

<a id="tbl-bcdr-tests"></a>**Table 10.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Bank connectivity gateway | 2026-11-07 | Partial |
| Customer refunds in stores | 2026-11-07 | Partial |
| Label printing | 2026-11-07 | Partial |
| Online ordering (core range) | 2026-11-07 | Partial |
| Payment integration | 2026-11-07 | Partial |
| PKI and secrets | 2026-11-07 | Partial |
| Platforms and data | 2026-11-07 | Partial |
| Price file distribution | 2026-11-07 | Partial |
| Store replenishment (two largest DCs) | 2026-11-07 | Partial |
| Store trading after cached decisions expire | 2026-11-07 | Fail |
| Store trading on cached decisions (three to four hours) | 2026-04-24 | Pass |
| Supplier and staff payment | 2026-11-07 | Partial |
| Workforce identity | 2026-11-07 | Partial |

The first full exercise in August stopped for about nine hours at the data step. The order database copies were correct, but they were encrypted under a customer-managed key held only in the production key service, which the scenario treated as destroyed; the key had been created after the vault's scope was set and was never escrowed [5]. The team continued by simulating access to production keys, so the exercise did not prove the objective [5]. Automatic escrow, the daily key check and a restore of the customer data product with escrowed keys in every exercise followed [5].

The second full exercise on 7 November restored the central systems in about 22 hours using only vault assets [5]. The exercise began at 06:00; the crisis committee declared 40 minutes later, and the 22 hours count from there [4]. The evaluators rated the seven objectives as follows.

<a id="tbl-exercise-results"></a>**Table 11.** Second exercise by objective

| Objective | Rating | What the evaluators recorded |
| :--- | :--- | :--- |
| O-1 Declare and move out of band within an hour | Met | Declared at 40 minutes; first out-of-band call at 25 |
| O-2 Clean room and recovery point before any restore | Met | The holiday inject cost 15 minutes; recovery point ten days back, the last copy before the first attacker activity |
| O-3 Directory and identity provider from vault material | Met as written | One service account missing from the rebuilt directory, recreated from the configuration and added to the runbook. All accounts, secrets and certificates kept their old values, which the criterion did not forbid |
| O-4 Every copy decrypted with escrowed keys | Met | Order database and customer data product restored; the key created the day before was already in escrow |
| O-5 Central systems within 24 hours | Met, with simulated counterparts | First order at hour 20; supplier payment run at hour 22, against the simulated bank; credentials not replaced |
| O-6 Degraded operations meanwhile | Not met for store trading; met for replenishment | Manual replenishment held; store trading could be confirmed for the first hours only, see [Table 4](#tbl-store-actions) |
| O-7 Decisions on record | Met | Ransom position and two statements logged with owner and time |

Between the exercises the vault was used twice for real. The first use was the ransomware incident INC-2026-039 of 18 September 2026, which encrypted the cluster behind the northern distribution centre. The clean room restored its label printing at hour 20, inside the 23-hour objective, and its warehouse system at hour 31. The warehouse system missed the 24-hour objective by seven hours, because its restore had not been rehearsed since an upgrade early in September. Both moved back to the rebuilt cluster on 27 September. The second use came on 4 October 2026, when the clean room restored click and collect in 13 hours 50 minutes (INC-2026-044). The CISO had added that service to the vault's scope in September 2026 as the first service outside the minimum viable company. The detection and incident response cases record both incidents [4]. Click and collect is not in this plan's sequence, and its own recovery plan holds its steps. Its addition was a scope change, and this version records it.

Identity took six of the 22 hours, and it comes first, so every later step waits for it [2]. The next exercise, in May 2027, adds three objectives [4]:

- **Trusted credentials.** Every credential, secret and issuing authority in [Replacing credentials before anything is trusted](#sec-credential_reset) replaced, and the gate signed, with the first online order and the supplier payment run still inside 24 hours of the declaration.
- **Data gap.** One day of orders after the recovery point rebuilt from the journal and matched with the payment provider's test records.
- **Stores.** Stores trade through the whole recovery.

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The plan is reviewed after every full exercise and whenever an important service gains a dependency. The next review is on 16 April 2027, when the actions of this version are due and before the May exercise tests them. The risk committee approved this version and its actions on 4 December 2026, in the session that saw the results of the second exercise. A change of the minimum viable company's definition by the board forces a review of the vault's scope first.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.4: Minimum viable company*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.2: Cyber recovery: immutable backups, vaults and clean rooms*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 4.6: Quantifying ransomware risk for store operations*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch04-security-risk-engineering.qmd
4. DocForge security architecture examples (2026). *Cyber recovery vault case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cyber-recovery-vault/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.6: A cyber recovery vault for important business services*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.3: Ransomware-resilient design*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 15.3: Public key infrastructure design*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch15-cryptography-and-key-management.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 21.5: Testing resilience*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch21-cyber-resilience-architecture.qmd
