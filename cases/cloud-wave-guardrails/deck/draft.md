---
title: "Thirty-one applications moved, none exposed"
subtitle: "Security results of migration wave 1"
author: "Security architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2025-11-21"
topic: "Cloud migration security"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Design authority
# Thirty-one applications moved, none exposed
Security results of migration wave 1

Note:
Wave 1 of the data centre exit ended in October [@cloud-assumptions]. We report what the guardrails did, the one outage they caused, and ask to carry the unit and its patterns into waves 2 and 3.

---

<!-- layout: section -->
# What we decided in February
Guardrails instead of a review per application

---

<!-- layout: comparison -->
Kicker: Three ways to secure the wave
# Only guardrails met the schedule and the exposure targets together

| Option | On schedule | Exposure controlled |
| :--- | :--- | :--- |
| Review per application | No: the practice is the bottleneck | Yes, unevenly |
| Migrate first, harden later | Yes | No: exposed from the first day |
| Guardrails as a migration product {.highlight} | Yes | Yes: denied, or corrected within minutes |

Source: [@cloud-handbook, Section 12.6]

Note:
The cost was paid before the wave: about 120 days of security and platform effort in eight weeks. Full threat models went only to the pricing engine and the two personal-data applications.

---

<!-- layout: cards -->
Kicker: What every migrated workload inherited
# Three layers did the work that 31 reviews would have done

## Deny
- 21 inherited preventive policies
- 3 more for migrated workloads

## Detect
- 52 detective rules
- 18 remediate automatically

## Build
- 3 patterns with templates
- Review only by exception

Source: [@cloud-handbook, Section 12.6]

Note:
The three added policies: no public IP addresses on virtual machines, no management ports from outside the hub, customer-managed keys for personal-data storage.

---

<!-- layout: section -->
# What the wave achieved
Results against the February targets

---

<!-- layout: cards -->
Kicker: Results
# Every target met, with four exceptions on the register

## Schedule
- 31 of 31 on their dates
- 27 fitted a pattern

## Exposure
- No public storage at the end of the wave
- No exposed management port at any time

## Keys and posture
- Customer-managed keys on all personal data
- Under 1 critical finding per account against 14

Source: [@cloud-handbook, Section 12.6]

Note:
The four exceptions each have an owner and an expiry: the pricing engine's solver cluster, the refunds service's vaulted provider key, a reporting component with a file share and the supplier transfer service. The list is illustrative.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: The one outage the guardrails caused
# A remediation rule took product images off the website for 25 minutes

```diagram
type: incident-timeline
id: fig-deck-images
title: "Product images removed by an automatic remediation, week 2"
alt: "Timeline of the product-image outage in the second week of the wave. The remediation rule removed public read access, and product images disappeared from the website. E-commerce raised an incident. The rule's alert was traced, access was restored in code and images returned about 25 minutes after they disappeared."
phases:
  - {id: detect, label: Detect}
  - {id: respond, label: Respond}
  - {id: recover, label: Recover}
events:
  - {id: removed, time: "10:05", label: Rule removes public read, phase: detect}
  - {id: gone, time: "10:06", label: Images gone from website, phase: detect}
  - {id: declared, time: "10:14", label: Incident raised, kind: milestone, phase: respond}
  - {id: traced, time: "10:24", label: Alert traced to the rule, kind: action, phase: respond}
  - {id: restored, time: "10:29", label: Access restored in code, kind: action, phase: recover}
  - {id: back, time: "10:31", label: Images back, kind: milestone, phase: recover}
```

Source: [@cloud-handbook, Section 12.6]

Note:
The times are illustrative. The bucket was public on purpose, but nobody had tagged it so. Our readiness review had flagged the gap in March: the remediating rules had been run on two rehearsal applications, not on the wave's own designs. The rerun in non-production missed the bucket, because that copy of the website read its images from another store. Since then no bucket needs public access, a designated-public tag needs approval, and every new remediating rule runs two weeks in notification mode first: principle CSP-08. The 18 rules we already had went through the same two weeks against production, and two of them had to be changed.

---

<!-- layout: cards -->
Kicker: What we changed during the wave
# Three changes, all now in the templates

## Public content
- Served through the CDN
- Origin access control

## Remediation
- Two weeks in notification mode
- Owner approves the switch

## Rare public cases
- Designated-public tag
- Approval required

Source: [@cloud-handbook, Section 12.6]

Note:
The principles document records these in version 1.1.0 of the security principles for migrated workloads, in April.

---

<!-- layout: cards -->
Kicker: What remains open
# Three risks we carry into the next waves

## Rehosted machines
- Local administrators remain
- Replatform candidates

## Exceptions
- Four registered, all dated
- Reviewed before the next wave

## Rule changes
- New rules can still surprise
- Notification mode first

Source: [@cloud-assumptions]

Note:
Rehosted virtual machines are where the unit is weakest: the malware agent comes with the template, but local administrators can still stop it or install software. Admission control prevents both on the container platform.

---

<!-- layout: cards -->
Kicker: What we ask you to approve
# The same unit and patterns for waves 2 and 3

## Mandatory
- Every migrated workload in the unit
- Patterns first, exceptions second

## Reviews
- Crown jewels still threat-modelled
- Exceptions reviewed at each wave

## Reporting
- The wave's measures monthly
- Results after each wave

Source: [@cloud-assumptions]

Note:
Changes to the patterns for waves 2 and 3 should be minor; we bring any new pattern to this board before it is used.

---

<!-- layout: closing -->
# Guardrails moved the wave and kept it safe
Next: the exception review before the next wave
