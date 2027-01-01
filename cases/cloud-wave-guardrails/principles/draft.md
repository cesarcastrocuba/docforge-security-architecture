# Security Principles for Migrated Cloud Workloads

*The rules every workload of the data centre exit is designed and reviewed against*

2026-11-14
<a id="sec-purpose"></a>

# Purpose and Scope

Quillmere's cloud strategy moves 75% of its workloads to the cloud within three years, up from 35%, together with the exit from its owned data centre. Wave 1 moved seven applications; wave 2 moved 31, among them test and development systems, internal applications such as the pricing engine, and the first SaaS cut-overs; customer-facing services, store replenishment and the ERP follow in later waves [1] [2]. These principles say how those workloads, and the workloads of waves 2 and 3, are secured. They bind every migrated workload, the patterns and guardrails of the migration unit, and every exception to them.

They sit below the enterprise principles and the information security policy, and above the cloud standards that make them testable. Each one passed the same tests as the enterprise principles: a sensible team could choose the opposite, it decided at least one real question in the wave, and its costs are stated. "Migrated workloads must be secure" was rejected because it decides nothing. The wording is the security architecture team's own; the handbook gives the guardrails, not a principle set [2].

This document follows [TOGAF Standard, 10th Edition, architecture principles](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-principles"></a>

# Principles

The principles below are generated from the data file and grouped by TOGAF domain, so the pattern templates, the exception form and this document quote the same wording.

## CSP-07 · Every exception has an owner and an expiry

**Domain:** Business

### Statement

A migrated workload that cannot meet a principle or policy runs under a registered exception with a named owner, an expiry and a compensating control.

### Rationale

Without an expiry an exception becomes the design; the accounts that predate the landing zone show where that ends.

### Implications

The chief security architect approves exceptions, the CISO for crown jewels; an expired exception is a critical finding; a policy that collects repeated exceptions is reviewed.

### Status

Approved

## CSP-03 · Personal data is encrypted with keys the retailer controls

**Domain:** Data

### Statement

Storage tagged as holding personal data is encrypted with customer-managed keys in EU regions.

### Rationale

Two applications of the wave hold personal data at scale; key control and location are the evidence regulators and customers ask for.

### Implications

A preventive policy refuses personal-data storage without a customer-managed key; key administration is separate from data administration; storage without a data-class tag is refused, and storage that holds personal data under another class is a finding.

### Status

Approved

## CSP-04 · Workloads hold no static secrets

**Domain:** Application

### Statement

A workload authenticates with its own identity: federation to the cloud, mTLS to services and dynamic database credentials.

### Rationale

Static secrets leak into build logs and are rarely rotated; the order service once held 23 of them, one of which appeared in a build log.

### Implications

Migration patterns use workload identity; a design that needs a static secret is an exception with the secret vaulted and rotated; renewal failures alert at the first missed renewal.

### Status

Approved

## CSP-01 · Guardrails before reviews

**Domain:** Technology

### Statement

A migrated workload that fits an approved pattern inherits the migration unit's guardrails and needs no individual security review.

### Rationale

Thirty-one applications in one wave cannot be reviewed one by one: reviews per application are slow and their results differ by reviewer.

### Implications

Patterns come with infrastructure-as-code templates that already pass the policies; a workload outside a pattern needs an exception; crown jewels and personal data at scale are threat-modelled in full whatever their pattern.

### Status

Approved

## CSP-02 · Nothing reachable from the internet by default

**Domain:** Technology

### Statement

Virtual machines have no public IP address, management ports are reachable only from the hub, and public content is served through the content delivery network.

### Rationale

Migrated applications bring designs that assumed the data centre's private network would hide them.

### Implications

Preventive policies deny public IP addresses and exposed management ports; content is served through the content delivery network with origin access control, so no bucket needs public access; the rare remaining case carries an approved designated-public tag.

### Status

Approved

## CSP-05 · One policy from pipeline to runtime

**Domain:** Technology

### Statement

The same policy version runs in the pipeline and at admission, and a pipeline check blocks what admission would refuse.

### Rationale

A check that warns in the pipeline and blocks at admission fails the team at the worst moment, as a peak-day fix to the checkout once showed.

### Implications

New checks start in audit mode everywhere and become blocking everywhere at once; emergency fixes have a fast path that still meets the policies.

### Status

Approved

## CSP-06 · New cryptography is migratable

**Domain:** Technology

### Statement

Migrated services and new procurements support updatable algorithms, and hybrid key exchange where the edge offers it.

### Rationale

Customer, order and employee data is kept for up to ten years, longer than classical key exchange is expected to stay safe.

### Implications

Procurement contracts carry post-quantum clauses; services take TLS settings from the platform profile rather than hard-coding them; edge services enable hybrid key exchange first.

### Status

Approved

## CSP-08 · Automatic remediation is earned

**Domain:** Technology

### Statement

A new detective rule runs in notification mode for two weeks before it may remediate automatically.

### Rationale

A remediation that removes access the business needs is an outage caused by security, as the product images showed in the second week of the wave.

### Implications

The rules that already remediated when this principle was adopted go back to notification mode for the same two weeks; each remediating rule records its notification period and the alerts it would have raised; the rule's owner and the platform team approve the switch; remediation is reverted in code, not by hand.

### Status

Approved

<a id="sec-applying"></a>

# Applying the Principles

<a id="sec-review_tests"></a>

## How a review tests each principle

A domain security architect uses these questions for the workloads that need a review: the exceptions and the crown jewels. For the others, the go-live check asks the same questions of the template and the posture report.

<a id="tbl-review-tests"></a>**Table 1.** Review questions and evidence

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

<a id="sec-tensions"></a>

## How the principles pull against each other

When two principles conflict, the exception or the design record names both and says which prevails.

- **CSP-01 against the crown jewels.** Patterns remove reviews, but the pricing engine and the two personal-data applications still received full threat models [1]. A pattern says how a workload is built, not how much harm its compromise would do.
- **CSP-08 against CSP-02.** Waiting two weeks before a remediation leaves a misconfiguration open longer. During the notification period the rule still alerts, and a person fixes what the rule would have fixed; for the three preventive policies of the unit no waiting applies, because they deny before deployment.
- **CSP-04 against legacy products.** Some bought products accept only a password. The password is then vaulted, rotated and held under an exception; CSP-07 sets its expiry to the product's next major version or replacement.
- **CSP-06 against store devices.** Terminals and handhelds have fixed firmware roots and refresh cycles of seven and five years [3]. The principle binds new procurement and the services in the cloud, not devices in the field, which follow the post-quantum plan's later phases.

<a id="sec-usage"></a>

## How the principles were used

All 31 applications migrated on schedule; 27 fitted a pattern and four needed exceptions, each with an owner and an expiry [1]. The four exceptions are the pricing engine's optimisation solver, which needs its own compute cluster until it moves to the container platform; the refunds service, which authenticates to the payment provider with a vaulted API key until it adopts the private-key client authentication the order service already uses [4]; a reporting component that needs a file share; and a supplier-facing transfer service that accepts inbound connections from fixed partner addresses [2].

<a id="tbl-usage"></a>**Table 2.** Questions decided in wave 2 (illustrative counts)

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

The counts are illustrative [2]. CSP-08 was added after the second week, when a remediation rule removed public read access from the bucket that served product images, and the images disappeared from the website for about 25 minutes [1]. Public content then moved behind the content delivery network with origin access control, and CSP-02's implications changed with it. The principle also applied to the rules already in use, since the other 17 had passed the same incomplete rehearsal. From 25 April all 18 only alerted for two weeks, now against production, and the platform on-call fixed by hand what they reported. The chief information security officer accepted the slower correction for those two weeks. Sixteen rules returned to remediation unchanged on 9 May; two would have removed access a migrated application needed, and returned after a change. After the wave, posture management showed no publicly accessible storage, no exposed management ports and customer-managed keys on all personal-data storage, with under one critical finding per migrated account against 14 in the older accounts [1]. Use is reviewed after each wave: a principle that decides nothing is merged or removed.

<a id="sec-standards"></a>

# Standards and Guidelines

<a id="tbl-principle-standards"></a>**Table 3.** Standards that make the principles testable

| Standard | Principle | Status |
| :--- | :--- | :--- |
| 21 inherited preventive policies plus three for migrated workloads | CSP-02, CSP-03 | Mandatory, enforced by guardrail [1] |
| 52 detective rules, 18 with automatic remediation | CSP-02, CSP-08 | Mandatory [1] |
| Three migration patterns with infrastructure-as-code templates | CSP-01 | Mandatory for workloads that fit [1] |
| Restricted pod security and signed-image admission, same policy in the pipeline | CSP-05 | Mandatory [5] |
| Workload identity, mTLS and dynamic database credentials | CSP-04 | Paved road [4] |
| Personal data in EU regions; customer-managed keys | CSP-03 | Mandatory [6] |
| Post-quantum clauses in procurement; TLS profiles from the platform | CSP-06 | Mandatory [3] |
| Exception register with owner, expiry and compensating control | CSP-07 | Mandatory |

<a id="sec-exceptions"></a>

# Exceptions and Waivers Process

1. The application owner requests an exception naming the principle or policy, the workload, the reason, the compensating control and the duration.
2. The chief security architect approves it; for the pricing engine and the personal-data applications, the CISO does.
3. The exception is registered and tagged on the workload's resources, so posture management reports its findings against it rather than as new.
4. An expired exception is a critical finding for the owning team. A policy that collects repeated exceptions is reviewed: the rule may be wrong, or a pattern may be missing.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.6: Security guardrails for the second migration wave*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
2. DocForge security architecture examples (2026). *Cloud wave case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cloud-wave-guardrails/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 15.6: A post-quantum migration plan*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch15-cryptography-and-key-management.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.6: Secretless access from the order service*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch09-workload-and-machine-identity.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 13.6: A hardened runtime for the checkout platform*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch13-platform-and-workload-security.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.5: Multi-cloud and sovereignty controls*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
