# Readiness Review: The Migration Unit Before Wave 2

*Go-live review of the guardrails, patterns and processes that secure the second migration wave*

2026-03-28
<a id="sec-summary_and_decision"></a>

# Summary and Decision

The panel recommends **go with conditions** for the first cut-overs on 7 April 2026. The unit's three new preventive policies deny what they should, the 52 detective rules run against the unit with an owner each, the three pattern templates pass every policy, and the pricing engine's threat model is approved [1]. Statuses and results are illustrative [2].

The condition is about order, not about the unit. The two applications that hold personal data at scale move in June, and they may not move until their threat models and impact assessments are complete (SE-09) and security operations has the runbook for a compromised workload identity (SE-10). The other open items are medium or low and have owners and dates.

This document follows [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and [Google SRE production readiness review](https://sre.google/sre-book/evolving-sre-engagement-model/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-go_no_go"></a>

# Go/No-Go Rule

The unit is reviewed once, and each application then goes through the platform team's go-live check. The rule applies per application:

- **No-go** for an application if any `high` item that applies to it is `not-met` or `partial`.
- **Go with conditions** if every applicable `high` item is `met` and every open `medium` item has an owner, a date and a control in place meanwhile.
- **Go** if every applicable `high` and `medium` item is `met`.

SE-09 applies only to the two personal-data applications; the others may proceed. The design authority signs the decision; the data protection officer can veto any cut-over of personal data.

<a id="sec-scope_and_service"></a>

# Scope and Service Description

The review covers what every migrated workload inherits: the organizational unit with the landing zone's 21 preventive policies and three added for migrated workloads, the CNAPP rule set of 52 detective rules, 18 of which remediate automatically, the three migration patterns with their templates (rehosted virtual machine behind the application gateway, replatformed web application on the container platform, database on a managed service with private endpoints), the exception path and the go-live check [1]. The control matrix of the unit gives the Annex A view of the same scope. Each application's own migration plan is reviewed by the migration programme, not here.

<a id="sec-review_method"></a>

# Review Method

Items are grouped by the six Well-Architected pillars. Security carries most items because the unit's purpose is to make security inherited; the lessons the retailer has already paid for are written in as items: a pipeline check that warns where admission blocks [3], and certificate renewals that fail silently [4]. Each item needs evidence the panel can open; two applications were migrated in non-production as rehearsals: one rehosted on virtual machines, and one web application on the container platform with its database on the managed service, so each of the three patterns was used once. Statuses are `met`, `partial`, `not-met` or `n/a`; risks are `high`, `medium` or `low`.

<a id="sec-results_by_pillar"></a>

# Results by Pillar

<a id="tbl-readiness-summary"></a>**Table 1.** Results by pillar

| Pillar | Items | Met | Partial | Not met | % met |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Operational excellence | 5 | 4 | 1 | 0 | 80.0% |
| Security | 11 | 8 | 3 | 0 | 72.7% |
| Reliability | 3 | 3 | 0 | 0 | 100.0% |
| Performance efficiency | 1 | 1 | 0 | 0 | 100.0% |
| Cost optimization | 1 | 0 | 1 | 0 | 0.0% |
| Sustainability | 1 | 1 | 0 | 0 | 100.0% |
| **Total** | **22** | **17** | **5** | **0** | **77.3%** |

Security is ready for workloads that fit a pattern: the denials, the rules, the templates and the identity design are tested. What is not finished is the work for the most sensitive applications, which is why those applications are sequenced later rather than the whole wave held.

<a id="sec-open_items"></a>

# Open Items and Conditions

<a id="tbl-readiness-open-items"></a>**Table 2.** Open items and conditions

| ID | Pillar | Question | Status | Risk | Owner | Due |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SE-09 | Security | Are the two personal-data applications threat-modelled and their impact assessments current? | Partial | High | Chief security architect | 2026-05-30 |
| SE-04 | Security | Have the remediating rules been run against migrated designs and not only against test resources? | Partial | Medium | Chief security architect | 2026-04-18 |
| SE-10 | Security | Can security operations respond to an incident in a migrated account? | Partial | Medium | Security operations | 2026-05-30 |
| OE-05 | Operational excellence | Are the migration teams trained on the patterns and the exception path? | Partial | Low | Migration programme | 2026-04-11 |
| CO-01 | Cost optimization | Are the unit's security tooling costs allocated to the migrating applications? | Partial | Low | Cloud cost lead | 2026-05-02 |

SE-04 is the item the panel discussed longest. The remediating rules have been run only against the two rehearsal applications, and the wave's real applications carry legacy designs the rehearsals do not. Until each remediating rule has seen the wave's own resources, the platform on-call watches its alerts during cut-over weeks and can restore access in code within the hour; the platform team reruns the rules against each application in its non-production account before cut-over. The rerun has a limit the panel accepted: it finds only what the non-production copy shares with production.

<a id="sec-rollback"></a>

# Rollback and Launch Plan

<a id="tbl-launch"></a>**Table 3.** Launch steps

| Step | When | Rollback |
| :--- | :--- | :--- |
| First four applications that fit the rehosted pattern | 2026-04-07 | Return to the data centre copy, kept until decommissioning |
| Replatformed web applications, in weekly groups | From 2026-04-14 | Same |
| Pricing engine, under its exception | May 2026 | Same; the CISO approves the cut-over |
| The two personal-data applications | June 2026, when SE-09 and SE-10 are met | Same; the data protection officer can veto |
| Remaining applications | To October 2026 | Same |

The dates are the case's own [2]. A failed go-live check moves an application's cut-over; it never lifts a policy for one account.

<a id="sec-sign_off"></a>

# Sign-off

| Role | Decision |
| :--- | :--- |
| Design authority (chair) | Go with conditions |
| Chief security architect | Go with conditions; SE-04 and SE-09 owned |
| Head of cloud platform | Go |
| Security operations lead | Go with conditions; SE-10 owned |
| Data protection officer | Go for non-personal data; veto reserved for June |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.6: Security guardrails for the second migration wave*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
2. DocForge security architecture examples (2026). *Cloud wave case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cloud-wave-guardrails/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 13.6: A hardened runtime for the checkout platform*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch13-platform-and-workload-security.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.6: Secretless access from the order service*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch09-workload-and-machine-identity.qmd
