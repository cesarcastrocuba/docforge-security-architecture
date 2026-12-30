---
title: "Readiness Review: The Migration Unit Before Wave 2"
subtitle: "Go-live review of the guardrails, patterns and processes that secure the second migration wave"
doc_type: "readiness"
service: "Migration organizational unit and patterns 1.0"
review_date: "2026-03-28"
launch_date: "2026-04-07"
decision: "go-with-conditions"
reviewers:
  - "Chief security architect"
  - "Head of cloud platform"
  - "Migration programme director"
  - "Security operations lead"
  - "Data protection officer"
language: "en"
date: "2026-03-28"
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Chief security architect"
  reviewers:
    - "Head of cloud platform"
    - "Security operations lead"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2026-03-28"
      author: "Chief security architect"
      changes: "Review of the migration unit before the first cut-over"
---

# Summary and Decision {#sec-summary_and_decision}

The panel recommends **go with conditions** for the first cut-overs on 7 April 2026. The unit's three new preventive policies deny what they should, the 52 detective rules run against the unit with an owner each, the three pattern templates pass every policy, and the pricing engine's threat model is approved [@cloud-handbook-12-6]. Statuses and results are illustrative [@cloud-assumptions].

The condition is about order, not about the unit. The two applications that hold personal data at scale move in June, and they may not move until their threat models and impact assessments are complete (SE-09) and security operations has the runbook for a compromised workload identity (SE-10). The other open items are medium or low and have owners and dates.

<!-- standards -->

# Go/No-Go Rule {#sec-go_no_go}

The unit is reviewed once, and each application then goes through the platform team's go-live check. The rule applies per application:

- **No-go** for an application if any `high` item that applies to it is `not-met` or `partial`.
- **Go with conditions** if every applicable `high` item is `met` and every open `medium` item has an owner, a date and a control in place meanwhile.
- **Go** if every applicable `high` and `medium` item is `met`.

SE-09 applies only to the two personal-data applications; the others may proceed. The design authority signs the decision; the data protection officer can veto any cut-over of personal data.

# Scope and Service Description {#sec-scope_and_service}

The review covers what every migrated workload inherits: the organizational unit with the landing zone's 21 preventive policies and three added for migrated workloads, the CNAPP rule set of 52 detective rules, 18 of which remediate automatically, the three migration patterns with their templates (rehosted virtual machine behind the application gateway, replatformed web application on the container platform, database on a managed service with private endpoints), the exception path and the go-live check [@cloud-handbook-12-6]. The control matrix of the unit gives the Annex A view of the same scope. Each application's own migration plan is reviewed by the migration programme, not here.

# Review Method {#sec-review_method}

Items are grouped by the six Well-Architected pillars. Security carries most items because the unit's purpose is to make security inherited; the lessons the retailer has already paid for are written in as items: a pipeline check that warns where admission blocks [@cloud-handbook-13-6], and certificate renewals that fail silently [@cloud-handbook-9-6]. Each item needs evidence the panel can open; two applications were migrated in non-production as rehearsals: one rehosted on virtual machines, and one web application on the container platform with its database on the managed service, so each of the three patterns was used once. Statuses are `met`, `partial`, `not-met` or `n/a`; risks are `high`, `medium` or `low`.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

Security is ready for workloads that fit a pattern: the denials, the rules, the templates and the identity design are tested. What is not finished is the work for the most sensitive applications, which is why those applications are sequenced later rather than the whole wave held.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

SE-04 is the item the panel discussed longest. The remediating rules have been run only against the two rehearsal applications, and the wave's real applications carry legacy designs the rehearsals do not. Until each remediating rule has seen the wave's own resources, the platform on-call watches its alerts during cut-over weeks and can restore access in code within the hour; the platform team reruns the rules against each application in its non-production account before cut-over. The rerun has a limit the panel accepted: it finds only what the non-production copy shares with production.

# Rollback and Launch Plan {#sec-rollback}

| Step | When | Rollback |
| :--- | :--- | :--- |
| First four applications that fit the rehosted pattern | 2026-04-07 | Return to the data centre copy, kept until decommissioning |
| Replatformed web applications, in weekly groups | From 2026-04-14 | Same |
| Pricing engine, under its exception | May 2026 | Same; the CISO approves the cut-over |
| The two personal-data applications | June 2026, when SE-09 and SE-10 are met | Same; the data protection officer can veto |
| Remaining applications | To October 2026 | Same |

: Launch steps {#tbl-launch}

The dates are the case's own [@cloud-assumptions]. A failed go-live check moves an application's cut-over; it never lifts a policy for one account.

# Sign-off {#sec-sign_off}

| Role | Decision |
| :--- | :--- |
| Design authority (chair) | Go with conditions |
| Chief security architect | Go with conditions; SE-04 and SE-09 owned |
| Head of cloud platform | Go |
| Security operations lead | Go with conditions; SE-10 owned |
| Data protection officer | Go for non-personal data; veto reserved for June |
