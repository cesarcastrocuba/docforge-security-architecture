---
title: "Cyber Recovery Plan: The Minimum Viable Company"
doc_type: bcdr
subtitle: "Recovery of central systems from the cyber recovery vault after a destructive attack"
organisation: "Quillmere Retail Group"
version: "1.1.0"
status: Approved
owner: "Head of infrastructure"
review_date: "2027-04-16"
language: en
date: "2026-11-27"
data:
  services: "data/services.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of infrastructure"
  reviewers:
    - "Chief information security officer"
    - "Chief security architect"
    - "Business owners of the minimum viable company"
  approvers:
    - "Risk committee"
  history:
    - version: "1.0.0"
      date: "2026-07-24"
      author: "Head of infrastructure"
      changes: "Plan for the vault's first full exercise: scope, sequence, roles"
    - version: "1.1.0"
      date: "2026-11-27"
      author: "Head of infrastructure"
      changes: "Automatic key escrow after the first exercise; measured times and results per objective of the second; recovery objectives kept from version 1.0 and shown beside the measured times; store trading recorded as covered for three to four hours only, with actions; services tested against a simulated counterpart marked partial"
---

# Scope and Context {#sec-scope_and_context}

This plan restores the central systems of Quillmere's minimum viable company after a destructive attack, from the cyber recovery vault alone. The minimum viable company is stores trading with cards and cash, online ordering for the core range with home delivery, replenishment from the two largest distribution centres, customer refunds in stores, and payment of suppliers and staff, plus the price file distribution, the label printing service and the bank connectivity gateway that tracing added [@vault-handbook-21-4]. The board's severe-scenario objective is 24 hours to restore it, with degraded operations covering the gap [@vault-handbook-21-4].

The scenario is the one ordinary disaster recovery does not cover: the attacker has controlled production identity and the production cloud organization, the second region holds the same encryption as the first, and the production key service cannot be trusted or is gone [@vault-handbook-21-2]. Store back-office systems are out of scope; they restore from their own immutable backups under the separate backup identity domain, in 1 hour 40 minutes for a sample store in the quarterly tests [@vault-handbook-4-6], while restoring the store systems of the whole estate is the operational resilience plan's longer test. The cyber recovery vault of this plan is a different store of copies from that plan's immutable backup vault for store systems. The operational resilience plan for the six important business services, in the enterprise architecture cases, remains the reference for other scenarios such as a region outage or a provider failure.

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

In this plan the maximum tolerable period of each central row is the board's severe-scenario objective of 24 hours for the minimum viable company, not the impact tolerance the operational resilience plan sets for ordinary disruptions; the two are kept apart, and degraded operations cover the gap [@vault-handbook-21-4]. Store trading keeps its two-hour impact tolerance and has two rows. For the first three to four hours it does not wait for central systems. The handbook plans four hours of offline trading for a store cell [@vault-handbook-21-1]; the store access design guarantees at least about three to staff who were already signed in. After that trading does wait: @sec-store_trading explains why, and why the row has failed. Recovery time objectives were set in version 1.0, before either full exercise, and leave one to two hours at each step for what a real night adds. They are cumulative from the declaration and follow the recovery sequence, not each system's own restore time, because nothing can be restored before identity, PKI and secrets [@vault-handbook-21-2]. The recovery point column gives the copy frequency, the best case. The real recovery point is the last copy verified clean before the compromise, which forensics chooses and which may be days old, up to the 35 days the copies are locked; orders since that point are re-entered from the payment provider's records and payroll is re-run from the bank's last confirmation [@vault-handbook-21-2] [@vault-assumptions].

<!-- bcdr-bia -->

The per-row objectives are the case's own; the measured times are in @tbl-sequence [@vault-handbook-21-6] [@vault-assumptions]. **Partial** marks a service that worked in the clean room against a simulated counterpart: card payments and refunds ran in the payment provider's test environment, and a controller played the bank. A real recovery needs both to accept connections and certificates from a new environment, and no exercise has shown that yet.

| Service | Impact tolerance (operational resilience plan) | Severe-scenario objective | Degraded operation in the gap |
| :--- | :--- | :--- | :--- |
| Online ordering | 4 hours | 24 hours | Orders paused; customers told when the shop reopens |
| Customer refunds | 24 hours | 24 hours | Store refund vouchers |
| Store replenishment | 24 hours | 24 hours | Manual order lists from the two largest distribution centres |
| Supplier payment | 72 hours | 24 hours for the minimum viable company | Payment runs re-run from the last export |

: Impact tolerances and the severe-scenario objective {#tbl-tolerances}

## Store trading when cached decisions expire {#sec-store_trading}

In the first hours stores need no central system: terminals authorize with the payment provider directly, tills use the last price file, and staff who are signed in keep their session decisions in the site gateway's cache. Those decisions expire four hours after they were made and are renewed every hour while the decision point answers, so an entry can already be an hour old when the attack comes: staff have three to four hours. Nobody else can sign in to the store applications, because every new sign-in needs the central policy decision point, and in this scenario it is gone. When the shift changes, or if the attack comes before opening, there is no cached decision to use at all. What then remains is the tills' own offline mode, in which any rostered cashier can sell from the last price file for up to two hours.

The decision point became a dependency of store trading during the store zero trust rollout, which ended in June 2026. The vault's scope was set before that and was not reviewed for it. The second exercise found the gap through a simple question from store managers, whether they could sell tomorrow as well as today, which nobody could answer with yes. Until the actions below are done, the plan covers store trading for three to four hours plus two on offline tills, so five to six at best and two at worst, and the central systems need 22 [@vault-assumptions].

| Action | Owner | Due |
| :--- | :--- | :--- |
| Add the decision point and the policy repository to the vault's scope, and to step 1 of the sequence, directly after the identity provider | Head of infrastructure | 2027-02-26 |
| Prepare an emergency store policy: signed in advance, held at every gateway, released by two custodians, valid for 24 hours. It allows sales on enrolled devices to staff on the store's roster and refuses refunds, price changes and administration | Security architecture | 2027-03-26 |
| Test both in one store of each region, with the decision point unreachable for eight hours | Store operations | Before the May 2027 exercise |
| Add "new dependency of a minimum viable company service" as a question in every design authority review | Chief security architect | 2026-12-18 |

: Actions for store trading {#tbl-store-actions}

An emergency policy that lets people sell without a fresh decision is a weakness an attacker could want. That is why it covers sales only, expires by itself, and needs the same two approvals as a change to the vault.

# Risk Assessment {#sec-risk_assessment}

An attacker who wants the retailer to pay must encrypt or destroy production, let replication carry the damage to the second region, and remove what would otherwise remain as a way back. The tree below shows those paths as they stood before the vault and the vault's answer to each.

```diagram
type: attack-tree
id: fig-unrecoverable
title: "Make central systems unrecoverable"
alt: "Attack tree. To make central systems unrecoverable, an attacker must do three things: encrypt production, which containment runbooks make harder but the plan assumes; let replication copy the encryption to the second region, answered by copies the vault pulls into compliance-mode storage; and remove the remaining way back, by changing backup policies through the production cloud organization, answered by a separate organization administered by two of four custodians, or by destroying the keys in the production key service, answered by escrowed keys in the vault's HSM partition, or by leaving nothing clean to rebuild identity, PKI and secrets from, answered by the rebuild material held in the vault."
nodes:
  - {id: goal, label: "Make central systems unrecoverable", gate: and}
  - {id: encrypt, label: "Encrypt production", parent: goal, feasibility: medium, mitigations: ["Containment runbooks"]}
  - {id: replica, label: "Let replication copy it", parent: goal, feasibility: high, mitigations: ["Pulled copies, compliance retention"]}
  - {id: noway, label: "Remove the remaining way back", parent: goal, gate: or}
  - {id: policy, label: "Change backup policies", parent: noway, feasibility: medium, mitigations: ["Separate org; 2 of 4 custodians"]}
  - {id: keys, label: "Destroy production keys", parent: noway, feasibility: medium, mitigations: ["Escrowed keys in vault HSM"]}
  - {id: rebuild, label: "Leave nothing clean to rebuild", parent: noway, feasibility: high, mitigations: ["Identity, PKI and code in vault"]}
```

Feasibility is rated against the central estate before the vault. The containment runbooks for store isolation, supplier access revocation and mass token revocation, the isolation of hypervisor management in the remaining data centre and the two-administrator rule for backup retention changes reduce the chance of the first branch; this plan assumes it succeeds anyway [@vault-handbook-21-3].

| Risk to the plan | Effect | Treatment |
| :--- | :--- | :--- |
| The vault's scope falls behind the estate | A step blocks on missing data or keys, as in the first exercise | Scope reviewed whenever an important service gains a dependency; daily key check [@vault-handbook-21-6] |
| Copies hold the attacker's tooling | The clean room restores the compromise | Malware scans and volume comparison before a copy is marked clean [@vault-handbook-21-6] |
| A counterpart refuses the rebuilt environment | Payments, refunds or the bank run wait for new certificates and allow lists | Contacts and certificate procedure agreed with the payment provider and the bank; connection test with each in 2027 |
| Custodians unavailable | No change or recovery approval | Four custodians, any two approve; out-of-band contact list |
| Payroll exports late in the sequence | Staff paid late | Payment runs are in the last step and inside the 24 hours; manual payroll run from the last bank confirmation as fallback |

: Risks to the plan {#tbl-plan-risks}

# Continuity Strategies {#sec-continuity_strategies}

Central systems use one strategy, backup and restore into a clean room, because the scenario assumes that every warm copy is compromised. The vault holds what that strategy needs [@vault-handbook-21-6]:

- **Copies.** A collector inside the vault pulls daily copies of the order database, the customer data product, product, price and stock data, and finance and payroll exports into storage with compliance-mode retention for 35 days, plus monthly copies kept for a year. Production cannot push to or delete from the vault.
- **Rebuild material.** Infrastructure code, golden images, the directory and identity provider configuration and PKI materials.
- **Keys.** Escrowed copies of the keys needed to decrypt the copied data, in a dedicated HSM partition. Since the first exercise, every customer-managed key that protects in-scope data is escrowed automatically when it is created, and a daily check compares the keys used by copied data with the keys in escrow [@vault-handbook-21-6].
- **Clean room.** A template deployed inside the vault organization in about two hours.

Escrow only works if the key can leave the place where it was made, and a key generated inside the cloud provider's key service cannot. Keys for in-scope data are therefore generated in the retailer's own HSM and imported into the production key service. At creation the same key is wrapped under the public key of the vault's HSM partition, and the vault pulls the wrapped copy, so production still never writes into the vault. A preventive policy refuses in-scope storage whose key was not imported this way. The order database and the customer data product were moved to imported keys in September 2026. Copies made before that stayed under keys the vault does not hold, and a copy in compliance mode cannot be re-encrypted in place. While the old keys still answered, a one-time job in the vault was therefore allowed to decrypt with them: it restored each monthly copy, encrypted it under the new key and wrote it as a new locked copy with its original date; the daily copies simply aged out after 35 days [@vault-assumptions].

The diagram shows the vault and its one-way relation to production.

```diagram
type: c4-container
id: fig-vault
title: "The cyber recovery vault"
alt: "The cyber recovery vault is a separate cloud organization with its own identity provider, used by four custodians with hardware keys. Its collector pulls daily copies from production into immutable storage. Copies are scanned for malware and compared with expected volumes before they are marked clean. Escrowed keys sit in a dedicated HSM partition. Rebuild material holds infrastructure code, golden images, identity configuration and PKI materials. The clean room is deployed from the vault's template and restores from the clean copies, the keys and the rebuild material."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: vault, label: "Vault cloud organization", contains: [idp, collector, store, hsm, rebuild, clean]}
elements:
  - {id: prod, kind: system, external: true, label: "Production estate", description: "Primary and second region", at: [0, 0]}
  - {id: idp, kind: container, label: "Vault identity provider", technology: "Hardware keys", description: "Four custodians, two approve", at: [0, 3]}
  - {id: collector, kind: container, label: "Collector", technology: "Pull only", description: "Daily copies", at: [0, 1]}
  - {id: store, kind: container, label: "Immutable copies", technology: "Compliance mode, 35 days and 1 year", description: "Scanned for malware and volume before marked clean", at: [0, 2]}
  - {id: hsm, kind: container, label: "Escrowed keys", technology: "Dedicated HSM partition", description: "Escrow on key creation", at: [1, 1]}
  - {id: rebuild, kind: container, label: "Rebuild material", technology: "Code, images, identity, PKI", description: "Versioned", at: [1, 2]}
  - {id: clean, kind: container, label: "Clean room", technology: "Template", description: "Deployed in about 2 hours", at: [1, 3]}
relations:
  - {from: collector, to: prod, label: "Pulls copies", technology: "Read-only role"}
  - {from: collector, to: store, label: "Writes", technology: "Object lock"}
  - {from: clean, to: store, label: "Restores from", technology: "Clean copies"}
  - {from: clean, to: hsm, label: "Decrypts with", technology: "Escrowed keys"}
  - {from: clean, to: rebuild, label: "Rebuilds from", technology: "Code and images"}
  - {from: idp, to: clean, label: "Authorizes", technology: "Two approvals"}
  - {from: hsm, to: prod, label: "Pulls wrapped keys", technology: "On key creation"}
```

# Recovery Procedures {#sec-recovery_procedures}

**Declaration.** The crisis committee declares a destructive attack on central systems when production identity or the cloud organization cannot be trusted. The declaration starts the 24-hour clock and moves the response to the out-of-band collaboration tenant with pre-provisioned accounts [@vault-handbook-21-4].

**Sequence.** The recovery follows the order every runbook starts from, because every important service depends on workforce identity, PKI and the secrets manager [@vault-handbook-21-2]:

| Step | Restores | Duration in exercise 2 | Reached at | Objective |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Clean room deployed (about 2 hours), recovery point chosen, then directory, identity provider and DNS | 6 hours | Hour 6 | 8 hours |
| 2 | PKI and secrets manager | 3 hours | Hour 9 | 11 hours |
| 3 | Logging, container platform, data stores from clean copies | 7 hours | Hour 16 | 18 hours |
| 4 | Order platform, payment integration, refunds, replenishment, price files, bank gateway and supplier payment | 6 hours | Hour 22; online ordering at hour 20 | 23 hours; online ordering 21 |

: Recovery sequence, measured times and objectives, in hours since the declaration {#tbl-sequence}

The step times are the second exercise's [@vault-handbook-21-6]. Every step finished inside its objective, but the last one with only an hour to spare and two before the board's 24. A repeat of the first exercise's nine-hour stop would miss both.

**Return to normal.** Production is rebuilt from the clean room outward, not the other way round: the restored systems become production, and the compromised estate is kept for forensics until the incident is closed.

# Roles and Communication {#sec-roles_and_communication}

| Role | Who | Decides or does |
| :--- | :--- | :--- |
| Crisis committee | Chief executive, chief financial officer, CISO, general counsel | Declaration; ransom position; external communication |
| Recovery lead | Head of infrastructure | Runs the sequence; chooses the recovery point with forensics |
| Vault custodians | Four named engineers, two needed | Approve clean room deployment and key use |
| Business owners | Owners of the minimum viable company's services | Degraded operations; acceptance of each restored service |
| Incident response retainer | External provider | Forensics; confirms the recovery point is clean |

: Roles {#tbl-roles}

The board's position is not to pay a ransom except under conditions the crisis committee decides with legal advice [@vault-handbook-21-3].

# Exercising and Testing {#sec-exercising_and_testing}

Automated restore tests run weekly on samples of central backups, a full restore of one important service runs quarterly, and the vault's full exercise runs twice a year [@vault-handbook-21-5] [@vault-handbook-21-6].

<!-- bcdr-tests -->

The first full exercise in August stopped for about nine hours at the data step. The order database copies were correct, but they were encrypted under a customer-managed key held only in the production key service, which the scenario treated as destroyed; the key had been created after the vault's scope was set and was never escrowed [@vault-handbook-21-6]. The team continued by simulating access to production keys, so the exercise did not prove the objective [@vault-handbook-21-6]. Automatic escrow, the daily key check and a restore of the customer data product with escrowed keys in every exercise followed [@vault-handbook-21-6].

The second full exercise on 7 November restored the central systems in about 22 hours using only vault assets [@vault-handbook-21-6]. The exercise began at 06:00; the crisis committee declared 40 minutes later, and the 22 hours count from there [@vault-assumptions]. The evaluators rated the seven objectives as follows.

| Objective | Rating | What the evaluators recorded |
| :--- | :--- | :--- |
| O-1 Declare and move out of band within an hour | Met | Declared at 40 minutes; first out-of-band call at 25 |
| O-2 Clean room and recovery point before any restore | Met | The holiday inject cost 15 minutes; recovery point ten days back, the last copy before the first attacker activity |
| O-3 Directory and identity provider from vault material | Met | One service account missing from the rebuilt directory, recreated from the configuration and added to the runbook |
| O-4 Every copy decrypted with escrowed keys | Met | Order database and customer data product restored; the key created the day before was already in escrow |
| O-5 Central systems within 24 hours | Met, with simulated counterparts | First order at hour 20; supplier payment run at hour 22, against the simulated bank |
| O-6 Degraded operations meanwhile | Partly met | Manual replenishment held; store trading could be confirmed for the first hours only, see @tbl-store-actions |
| O-7 Decisions on record | Met | Ransom position and two statements logged with owner and time |

: Second exercise by objective {#tbl-exercise-results}

Identity took six of the 22 hours, and it comes first, so every later step waits for it [@vault-handbook-21-2]. The next exercise, in May 2027, has two aims: a shorter identity step, and stores that trade through the whole recovery [@vault-assumptions].

# Maintenance and Review {#sec-maintenance_and_review}

The plan is reviewed after every full exercise and whenever an important service gains a dependency. The next review is on 16 April 2027, when the store trading actions are due and before the May exercise tests them. A change of the minimum viable company's definition by the board forces a review of the vault's scope first.
