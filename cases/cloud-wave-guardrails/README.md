# Security guardrails for the second cloud migration wave

This is the brief the security architecture team works from. Facts marked
*(handbook 12.6)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's cloud strategy moves 75% of its workloads to the cloud
within three years, up from 35%, together with the exit from its owned data centre
*(handbook 12.6)*. The first wave moved seven applications; the second migration wave
covers 31, among them test and development systems, internal applications such as the pricing engine, and the first SaaS cut-overs; customer-facing services, store replenishment and the ERP follow in later waves *(handbook 12.6)*. The first wave is
wave 1 of the data centre exit in the enterprise architecture cases, which follow its
seven important-service applications in detail; this case secures the 31 of the second
*(assumed)*.

The landing zone already exists: 42 accounts *(handbook 12.6)* in organizational units for
production, non-production, sandbox, payment-related and shared services, with 21
preventive policies, separate security tooling and log archive accounts, and control plane
logging, flow logs and threat detection in every account *(handbook 12.2)*. Its
guardrails were designed for new cloud-native development, not for migrated
applications with legacy dependencies *(handbook 12.6)*.

## 2. Business context and drivers

- **The exit date.** Migration teams work to the data centre exit schedule, and the
  wave cannot wait for security *(handbook 12.6)*.
- **Eight weeks.** The security architecture practice has eight weeks before the
  first migrations *(handbook 12.6)*.
- **Sensitive workloads in the wave.** Two applications handle personal data at
  scale, and the pricing engine is a crown jewel *(handbook 12.6)*.
- **Lessons already paid for.** The checkout runtime lost about 40 minutes on a peak
  day when a pipeline check that only warned let through an image that admission then
  refused *(handbook 13.6)*; the order service failed for about 35 minutes when
  workload certificates stopped renewing unnoticed *(handbook 9.6)*.

## 3. Current state

| Area | Before the wave |
| --- | --- |
| Landing zone | 42 accounts, 21 preventive policies, logs to an archive account *(handbook 12.2)* |
| Human access | Just-in-time administrative roles; no human access keys *(handbook 12.3)* |
| Posture | A CNAPP across all accounts; 12 critical rules driven to zero after its first scan *(handbook 12.4)* |
| Legacy accounts | About 14 critical findings per account in the accounts that predate the landing zone *(handbook 12.6; assumed for February 2026)* |
| Workload identity | The order service runs without static secrets, a pattern other services may follow *(handbook 9.6)* |
| Runtime | Restricted pod security and signed-image admission on the container platform *(handbook 13.6)* |
| Cryptography | Post-quantum plan approved: procurement clauses now, hybrid key exchange at the edge first *(handbook 15.6)* |

## 4. The problem

*How can 31 applications move into the cloud on schedule without each one needing its
own security review, and without arriving with the exposures of a private data centre
design?* And then: *which rules will the design authority hold every migrated workload
to, in this wave and the next two?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| On schedule | Applications migrated on their planned dates | 31 of 31 *(handbook 12.6)* |
| No exposure | Publicly accessible storage and exposed management ports in migrated accounts | none *(handbook 12.6)* |
| Key control | Personal-data storage with customer-managed keys | all *(handbook 12.6)* |
| Posture | Critical findings per migrated account at any time | under one *(handbook 12.6)* |
| Exceptions under control | Exceptions with an owner and an expiry | all *(handbook 12.6)* |

## 6. Scope

In scope: the organizational unit for migrated workloads, its preventive policies,
detective rules and remediations, the three migration patterns, the exception path and
the go-live check of the second wave. Out of scope: the migration strategy per
application and the data centre exit plan, which the enterprise architecture cases
cover, and the post-quantum migration itself.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Chief information security officer | Sponsor; approves exceptions for crown jewels |
| Chief security architect | Owns the principles and the guardrail design |
| Head of cloud platform | Builds and runs the landing zone and the patterns |
| Migration programme | Exit dates; no security bottleneck |
| Application owners of the wave | Their workloads fit a pattern or get an exception |
| Data protection officer | The two personal-data applications |
| Design authority | Reviews designs against the principles |

## 8. Requirements

1. Decide how the wave is secured: per application, after the move or by guardrails.
2. State the principles that every migrated workload is designed and reviewed
   against, and how a review tests each one.
3. State which ISO/IEC 27001:2022 Annex A controls the migration unit provides, and
   what each workload still owns.
4. Check before the first cut-over that guardrails, patterns and processes are ready.
5. Report the wave's results and what changes for waves 3 and 4.

## 9. Constraints

- Eight weeks of design time before the first migrations *(handbook 12.6)*.
- About 120 days of security and platform engineering effort *(handbook 12.6)*.
- Personal data stays in EU regions, and key administration is separate from data
  administration *(handbook 12.5)*.

## 10. Assumptions and open questions

Dates, the names and wording of the principles, the control statuses, the readiness
items and the wave calendar are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. An **architecture decision record** for the approach.
2. **Security principles** for migrated workloads.
3. A **control matrix** of the migration unit.
4. A **readiness review** before the first cut-over.
5. A **presentation** of the wave's results for the design authority.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| ADR 0001 | Requirement 1 |
| Principles | Requirement 2 |
| Control matrix | Requirement 3 |
| Readiness review | Requirement 4 |
| Presentation | Requirement 5 |

## Trade-offs accepted

Designing and testing the guardrails and patterns costs about 120 days of effort
before the first migration *(handbook 12.6)*. Preventive policies block some legacy
designs, which then need an exception or a change before they move.

## What happened

All 31 applications migrated on schedule; 27 fitted a pattern and four needed
exceptions, each with an owner and an expiry. Posture management showed no publicly
accessible storage, no exposed management ports and customer-managed keys on all
personal-data storage; critical findings averaged under one per migrated account,
against 14 in the older accounts *(handbook 12.6)*. In the second week, an automatic
remediation removed public read access from the bucket that served product images,
and the images disappeared from the website for about 25 minutes *(handbook 12.6)*. The
readiness review had left one item open that week: the remediating rules had been run on
two rehearsal applications, not yet on the wave's own designs. The rerun in non-production
did not meet the bucket either, because that copy of the website read its images from
another store *(assumed)*. Public content then moved behind the content delivery network,
and new remediating rules now run two weeks in notification mode *(handbook 12.6)*.

## Provenance

The figures come from Sections 9.6, 12.2 to 12.6, 13.6 and 15.6 of the *Security
Architecture Handbook* v1.14.2. The data centre exit is the enterprise architecture
cases' programme.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Solutions architecture cases*: [Cloud-to-cloud migration of a claims service](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/cloud-migration/index.html)
- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Enterprise cloud strategy cases*: [An infrastructure strategy on four pages and a place for 150 applications](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/infrastructure-strategy/index.html)
- *Enterprise cloud strategy cases*: [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html)
- *Enterprise cloud strategy cases*: [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/landing-zone-sovereignty/index.html)
- *Infrastructure engineering cases*: [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html)

## Documents

- [Secure the second migration wave with guardrails as a migration product](adr/0001-guardrails-as-a-migration-product/draft.md)
- [Control Matrix: The Migration Unit at the First Cut-Over](control-matrix/draft.md)
- [Thirty-one applications moved, none exposed](deck/draft.md)
- [Security Principles for Migrated Cloud Workloads](principles/draft.md)
- [Readiness Review: The Migration Unit Before Wave 2](readiness/draft.md)

Source: [Security Architecture Handbook (release v1.14.2)](https://cesarcastrocuba.github.io/handbook-security-architecture/manuscript/chapters/ch12-cloud-security-architecture.html), section 12.6.
