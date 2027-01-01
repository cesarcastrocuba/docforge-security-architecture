---
title: "Security Principles for Migrated Cloud Workloads"
subtitle: "The rules every workload of the data centre exit is designed and reviewed against"
doc_type: principles
scope: "Workloads migrated from the owned data centre into the migration unit of the landing zone, from wave 2 on"
owner: "Chief security architect"
language: en
date: "2026-11-14"
data:
  principles: "data/principles.yaml"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Chief security architect"
  reviewers:
    - "Head of cloud platform"
    - "Migration programme"
    - "Domain security architects"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2026-02-21"
      author: "Chief security architect"
      changes: "Seven principles for the migration unit, agreed with the platform team and the migration programme"
    - version: "1.1.0"
      date: "2026-04-25"
      author: "Chief security architect"
      changes: "CSP-08 after the product-image outage in the second week; CSP-02 implications: content through the content delivery network and the designated-public tag with approval"
    - version: "1.2.0"
      date: "2026-11-14"
      author: "Chief security architect"
      changes: "Use of the principles in wave 2; review questions sharpened for waves 3 and 4"
---

# Purpose and Scope {#sec-purpose}

Quillmere's cloud strategy moves 75% of its workloads to the cloud within three years, up from 35%, together with the exit from its owned data centre. Wave 1 moved seven applications; wave 2 moved 31, among them test and development systems, internal applications such as the pricing engine, and the first SaaS cut-overs; customer-facing services, store replenishment and the ERP follow in later waves [@cloud-handbook-12-6] [@cloud-assumptions]. These principles say how those workloads, and the workloads of waves 2 and 3, are secured. They bind every migrated workload, the patterns and guardrails of the migration unit, and every exception to them.

They sit below the enterprise principles and the information security policy, and above the cloud standards that make them testable. Each one passed the same tests as the enterprise principles: a sensible team could choose the opposite, it decided at least one real question in the wave, and its costs are stated. "Migrated workloads must be secure" was rejected because it decides nothing. The wording is the security architecture team's own; the handbook gives the guardrails, not a principle set [@cloud-assumptions].

<!-- standards -->

# Principles {#sec-principles}

The principles below are generated from the data file and grouped by TOGAF domain, so the pattern templates, the exception form and this document quote the same wording.

<!-- principles -->

# Applying the Principles {#sec-applying}

## How a review tests each principle {#sec-review_tests}

A domain security architect uses these questions for the workloads that need a review: the exceptions and the crown jewels. For the others, the go-live check asks the same questions of the template and the posture report.

| Principle | Review question | Evidence | A design that fails |
| :--- | :--- | :--- | :--- |
| CSP-01 | Which pattern does the workload fit, and what in it differs from the template? | Template version in the repository; drift report | A hand-built network for one rehosted application |
| CSP-02 | What is reachable from the internet, and through what? | Posture report: no public storage, no public IPs, no exposed ports | A virtual machine with a public IP for a supplier's remote support |
| CSP-03 | Which key encrypts each personal-data store, and who administers it? | Key policy, storage tags, region | Customer data in storage with provider-managed keys |
| CSP-04 | How does the workload authenticate to each dependency? | Identity design; secret scanning of the repository and build logs | A database password in an environment variable |
| CSP-05 | Is the pipeline check the same policy version as admission, and blocking? | Policy versions in both | A repository onboarded with checks in warning mode |
| CSP-06 | Can the service's key exchange change without a rebuild? | TLS settings from the platform profile; supplier roadmap | An appliance with no route to hybrid key exchange |
| CSP-07 | Which exceptions does it run under, and when do they expire? | Exception register | An exception with no expiry or no compensating control |
| CSP-08 | How long did each remediating rule run in notification mode? | Rule history and its would-have-fired alerts | A remediation enabled on the day it was written |

: Review questions and evidence {#tbl-review-tests}

## How the principles pull against each other {#sec-tensions}

When two principles conflict, the exception or the design record names both and says which prevails.

- **CSP-01 against the crown jewels.** Patterns remove reviews, but the pricing engine and the two personal-data applications still received full threat models [@cloud-handbook-12-6]. A pattern says how a workload is built, not how much harm its compromise would do.
- **CSP-08 against CSP-02.** Waiting two weeks before a remediation leaves a misconfiguration open longer. During the notification period the rule still alerts, and a person fixes what the rule would have fixed; for the three preventive policies of the unit no waiting applies, because they deny before deployment.
- **CSP-04 against legacy products.** Some bought products accept only a password. The password is then vaulted, rotated and held under an exception; CSP-07 sets its expiry to the product's next major version or replacement.
- **CSP-06 against store devices.** Terminals and handhelds have fixed firmware roots and refresh cycles of seven and five years [@cloud-handbook-15-6]. The principle binds new procurement and the services in the cloud, not devices in the field, which follow the post-quantum plan's later phases.

## How the principles were used {#sec-usage}

All 31 applications migrated on schedule; 27 fitted a pattern and four needed exceptions, each with an owner and an expiry [@cloud-handbook-12-6]. The four exceptions are the pricing engine's optimisation solver, which needs its own compute cluster until it moves to the container platform; the refunds service, which authenticates to the payment provider with a vaulted API key until it adopts the private-key client authentication the order service already uses [@cloud-handbook-9-6]; a reporting component that needs a file share; and a supplier-facing transfer service that accepts inbound connections from fixed partner addresses [@cloud-assumptions].

| Principle | Questions it decided in wave 2 |
| :--- | :--- |
| CSP-01 | 25 workloads deployed from a template without a review; 2 personal-data applications fitted a pattern and were still threat-modelled |
| CSP-02 | 2 support designs with public IPs changed to access through the hub |
| CSP-03 | 1 store retagged as personal data and moved to a customer-managed key |
| CSP-04 | 9 applications moved from passwords to workload identity |
| CSP-05 | 3 migrated repositories onboarded to the pipeline with blocking checks from their first build |
| CSP-06 | 1 load balancer type replaced before migration |
| CSP-07 | 4 exceptions registered; none expired unreviewed |
| CSP-08 | 18 remediating rules sent back to two weeks in notification mode after the outage; 2 of them changed before they remediated again |

: Questions decided in wave 2 (illustrative counts) {#tbl-usage}

The counts are illustrative [@cloud-assumptions]. CSP-08 was added after the second week, when a remediation rule removed public read access from the bucket that served product images, and the images disappeared from the website for about 25 minutes [@cloud-handbook-12-6]. Public content then moved behind the content delivery network with origin access control, and CSP-02's implications changed with it. The principle also applied to the rules already in use, since the other 17 had passed the same incomplete rehearsal. From 25 April all 18 only alerted for two weeks, now against production, and the platform on-call fixed by hand what they reported. The chief information security officer accepted the slower correction for those two weeks. Sixteen rules returned to remediation unchanged on 9 May; two would have removed access a migrated application needed, and returned after a change. After the wave, posture management showed no publicly accessible storage, no exposed management ports and customer-managed keys on all personal-data storage, with under one critical finding per migrated account against 14 in the older accounts [@cloud-handbook-12-6]. Use is reviewed after each wave: a principle that decides nothing is merged or removed.

# Standards and Guidelines {#sec-standards}

| Standard | Principle | Status |
| :--- | :--- | :--- |
| 21 inherited preventive policies plus three for migrated workloads | CSP-02, CSP-03 | Mandatory, enforced by guardrail [@cloud-handbook-12-6] |
| 52 detective rules, 18 with automatic remediation | CSP-02, CSP-08 | Mandatory [@cloud-handbook-12-6] |
| Three migration patterns with infrastructure-as-code templates | CSP-01 | Mandatory for workloads that fit [@cloud-handbook-12-6] |
| Restricted pod security and signed-image admission, same policy in the pipeline | CSP-05 | Mandatory [@cloud-handbook-13-6] |
| Workload identity, mTLS and dynamic database credentials | CSP-04 | Paved road [@cloud-handbook-9-6] |
| Personal data in EU regions; customer-managed keys | CSP-03 | Mandatory [@cloud-handbook-12-5] |
| Post-quantum clauses in procurement; TLS profiles from the platform | CSP-06 | Mandatory [@cloud-handbook-15-6] |
| Exception register with owner, expiry and compensating control | CSP-07 | Mandatory |

: Standards that make the principles testable {#tbl-principle-standards}

# Exceptions and Waivers Process {#sec-exceptions}

1. The application owner requests an exception naming the principle or policy, the workload, the reason, the compensating control and the duration.
2. The chief security architect approves it; for the pricing engine and the personal-data applications, the CISO does.
3. The exception is registered and tagged on the workload's resources, so posture management reports its findings against it rather than as new.
4. An expired exception is a critical finding for the owning team. A policy that collects repeated exceptions is reviewed: the rule may be wrong, or a pattern may be missing.
