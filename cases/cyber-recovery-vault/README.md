# Cyber recovery vault for important business services

This is the brief the security architecture team works from. Facts marked
*(handbook 21.6)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's analysis of ransomware in stores showed it to be the largest
contributor to the retailer's expected cyber loss. The risk committee approved the
option that cut the modelled 90th-percentile annual loss from about 21 million to
about 5 million euros: supplier access through the zero trust gateway, tiering of store
servers, a separate identity domain for backup administration and isolated, immutable
store backups *(handbook 4.6)*. Quarterly tests now restore a sample store's back-office
systems in 1 hour 40 minutes *(handbook 4.6)*.

With the stores addressed, the risk committee asks how the central systems would
recover from a destructive attack *(handbook 21.6)*. The board has defined the
minimum viable company: stores trading with cards and cash, online ordering for the
core range with home delivery, replenishment from the two largest distribution
centres, customer refunds in stores, and payment of suppliers and staff, with a
severe-scenario objective of 24 hours to restore it *(handbook 21.4)*.

## 2. Business context and drivers

- **A board objective that cannot be met.** A recovery exercise estimated about five
  days to rebuild workforce identity, PKI, the secrets manager, the order platform and
  the payment integration after a full compromise *(handbook 21.6)*.
- **Regulation.** NIS2 sets continuity duties (Article 21), for which the board
  set an impact tolerance per important business service. The board expects
  tested recovery within those tolerances, as the enterprise architecture cases'
  resilience plan describes *(assumed)*.
- **Insurance and ransom.** The board will not pay a ransom except under conditions
  the crisis committee sets with legal advice; recovery must not depend on paying
  *(handbook 21.3)*.

## 3. Current state

| Area | Central systems today |
| --- | --- |
| Backups | Cloud backups with compliance-mode retention locks for 35 days *(handbook 21.2)* |
| Replication | Second region receives every write, including any encryption *(handbook 21.6)* |
| Administration | Some backup policies administered through the cloud organization that production administrators can reach *(handbook 21.6)* |
| Keys | Keys for the order database and the customer data product only in the production key service *(handbook 21.6)* |
| Dependencies | Every important service depends on workforce identity, PKI and the secrets manager *(handbook 21.2)* |
| Recovery estimate | About five days for the central systems of the minimum viable company *(handbook 21.6)* |

## 4. The problem

*How can the retailer restore the central systems of its minimum viable company within
24 hours when the attacker may control production identity, the cloud organization
and the keys, without duplicating the whole estate?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Recover in time | Central systems of the minimum viable company restored in a full exercise using only vault assets | within 24 hours *(handbook 21.4)* |
| Copies out of reach | Minimum viable company data copied daily into storage that production administrators cannot reach | all of it *(handbook 21.6)* |
| Keys with the copies | Keys needed to decrypt the copies held in escrow in the vault | every one *(handbook 21.6)* |
| Practised | Full exercises a year | two *(handbook 21.6)* |

## 6. Scope

In scope: the vault's cloud organization and identity, the copies, the escrowed keys,
the clean room, the recovery sequence for central systems and its exercises. Out of
scope: store back-office recovery, already in place *(handbook 4.6)*, and the
operational resilience plan for all six important business services, which the
enterprise architecture cases hold.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Risk committee | Sponsor; asked the question and approves the investment |
| Chief information security officer | Owns the vault and its custodians |
| Head of infrastructure | Runs the recovery and the exercises |
| Chief financial officer | Cost; finance and payroll exports in scope |
| Business owners of the minimum viable company | Degraded operations while central systems recover |
| Cyber insurer | Evidence of tested recovery |

## 8. Requirements

1. Justify the investment against its alternatives, with the store decision's
   expected-loss reasoning in a simpler point-estimate form.
2. State the recovery plan for the minimum viable company's central systems: tolerances,
   sequence, roles and test results.
3. Plan the full exercise that proves the 24-hour objective, including what the first
   exercise found.

## 9. Constraints

- The vault must not share identity, administration or keys with production
  *(handbook 21.2)*.
- The vault's scope must follow the minimum viable company, not the whole estate
  *(handbook 21.6)*.

## 10. Assumptions and open questions

Dates, the cash flows and loss estimates of the business case, the exercise's injects
and objectives, and the recovery plan's per-service objectives are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **business case** for the vault.
2. A **cyber recovery plan** for the minimum viable company's central systems.
3. An **exercise plan** for the second full exercise.
4. A **presentation** of the results for the risk committee.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Business case | Requirement 1 |
| Cyber recovery plan | Requirement 2 |
| Exercise plan | Requirement 3 |
| Presentation | The results for the risk committee |

## Trade-offs accepted

The vault costs about 1.9 million euros to build and about 420,000 euros a year to run,
and its scope must be kept current whenever an important service gains a dependency
*(handbook 21.6)*. Keys for the data in scope can no longer be generated in the cloud
provider's key service, because a key generated inside a cloud key service normally
cannot be exported to escrow *(handbook 21.6)*. The order database and the customer
data product moved to keys from the retailer's own HSM in September 2026 *(assumed)*.

## What happened

The first full exercise stopped for about nine hours at the data step: the order
database copies were encrypted under a key that had been created after the vault's scope
was set and was never escrowed. In the second full exercise the team restored the
minimum viable company's central systems in about 22 hours using only vault assets,
with online ordering taking its first orders at hour 20 *(handbook 21.6)*. The bank was
played by a controller and card payments used the provider's test environment, so those
connections are not proven yet *(assumed)*.

Two more things separate the 22 hours from a recovery the retailer could trust. The
accounts, secrets and certificates came back with their old values, which the attacker may
hold; replacing them adds about three hours, so the estimate is at least 25 hours, before the
checks that open the clean room to stores and counterparts, and the board's objective is
still open. And the last clean copy was ten days old: orders since then have
to be rebuilt from confirmation messages, carriers' manifests and payment records
*(assumed)*. The recovery plan now has a step for the first, an accepted loss for the
second, and May 2027 as the date to prove both.

The same exercise found that stores could not trade through all of those hours. Since the
store zero trust rollout ended in June 2026, staff sign-ins
depend on a central decision point that the vault did not hold. Staff already signed in
keep their access for three to four hours, the next shift cannot sign in, and offline
tills add two hours of sales *(handbook 10.6; the finding is assumed)*. The store reference architecture had
warned of this dependency in July, and the warning never reached the owner of the recovery
plan. Until May 2027 stores fall back on printed price lists for their best sellers, and the
risk committee has accepted what remains *(assumed)*. It is the first exercise's lesson a
second time: the vault's scope has to follow every new dependency.

## Provenance

The cyber recovery vault is not the immutable backup vault of the store systems in the
enterprise architecture cases. The figures come from Sections 4.6, 10.6, 15.3 and 21.1 to 21.6 of the *Security Architecture
Handbook* v1.14.1. The important business services and the store recovery domain are
those of the enterprise architecture cases' operational resilience case.

The vault was used twice for real between the two exercises. In the ransomware
incident INC-2026-039 of 18 September 2026, its clean room restored the northern
distribution centre's label printing at hour 20 and its warehouse system at hour 31,
seven hours over the objective, because that restore had not been rehearsed since an
upgrade. On 4 October 2026 the clean room restored click and collect (INC-2026-044),
which the CISO had added to the vault's scope in September 2026 as the first service
outside the minimum viable company. The detection and incident response cases tell
both incidents. The cloud and network
architecture cases time the rebuild of the order platform from its own manifests
and code in March and September 2028. The November 2026 exercise restored that
platform from the vault's copies of data and golden images, so the two sets of
figures measure different things.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
- *Detection and incident response cases*: [Restoring click and collect from the recovery vault](https://cesarcastrocuba.github.io/docforge-detection-response/site/click-and-collect-vault/index.html)
- *Detection and incident response cases*: [Seventy-two hours of a ransomware crisis](https://cesarcastrocuba.github.io/docforge-detection-response/site/ransomware-72-hours/index.html)
- *Data governance cases*: [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html)
- *Data architecture cases*: [Keys for the lakehouse and a Monday of ransomware](https://cesarcastrocuba.github.io/docforge-data-architecture/site/lakehouse-keys-ransomware/index.html)
- *Data engineering cases*: [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html)
- *Enterprise cloud strategy cases*: [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html)
- *Cloud and network architecture cases*: [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html)
- *Infrastructure engineering cases*: [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html)

## Documents

- [Cyber Recovery Plan: The Minimum Viable Company](bcdr/draft.md)
- [Business Case: Cyber Recovery Vault for the Minimum Viable Company](business-case/draft.md)
- [Central systems restored in 22 hours; a trusted recovery needs at least three more](deck/draft.md)
- [Exercise Plan: Recovering the Minimum Viable Company from the Vault](exercise-plan/draft.md)

Source: [Security Architecture Handbook (release v1.14.1)](https://cesarcastrocuba.github.io/handbook-security-architecture/manuscript/chapters/ch21-cyber-resilience-architecture.html), section 21.6.
