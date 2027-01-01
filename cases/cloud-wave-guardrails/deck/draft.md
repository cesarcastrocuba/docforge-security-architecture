# Thirty-one applications moved, none exposed

*Security results of migration wave 2*

Security architecture · 2026-11-21
# Thirty-one applications moved, none exposed

<sub>DESIGN AUTHORITY</sub>

Security results of migration wave 2

Source: DocForge security architecture examples (2026). *Cloud wave case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cloud-wave-guardrails/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Wave 2 of the data centre exit ended in October. We report what the guardrails did, the one outage they caused, and ask to carry the unit and its patterns into waves 3 and 4.

</details>

## What we decided in February

Guardrails instead of a review per application

<sub>THREE WAYS TO SECURE THE WAVE</sub>

## Only guardrails met the schedule and the exposure targets together

| Option | On schedule | Exposure controlled |
|:--- |:--- |:--- |
| Review per application | No: the practice is the bottleneck | Yes, unevenly |
| Migrate first, harden later | Yes | No: exposed from the first day |
| Guardrails as a migration product | Yes | Yes: denied, or corrected within minutes |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.2*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.2 Section 12.6

<details>
<summary>Speaker notes</summary>

The cost was paid before the wave: about 120 days of security and platform effort in eight weeks. Full threat models went only to the pricing engine and the two personal-data applications.

</details>

<sub>WHAT EVERY MIGRATED WORKLOAD INHERITED</sub>

## Three layers did the work that 31 reviews would have done

### Deny

- 21 inherited preventive policies
- 3 more for migrated workloads

### Detect

- 52 detective rules
- 18 remediate automatically

### Build

- 3 patterns with templates
- Review only by exception

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.2*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.2 Section 12.6

<details>
<summary>Speaker notes</summary>

The three added policies: no public IP addresses on virtual machines, no management ports from outside the hub, customer-managed keys for personal-data storage.

</details>

## What the wave achieved

Results against the February targets

<sub>RESULTS</sub>

## Every target met, with four exceptions on the register

### Schedule

- 31 of 31 on their dates
- 27 fitted a pattern

### Exposure

- No public storage at the end of the wave
- No exposed management port at any time

### Keys and posture

- Customer-managed keys on all personal data
- Under 1 critical finding per account against 14

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.2*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.2 Section 12.6

<details>
<summary>Speaker notes</summary>

The four exceptions each have an owner and an expiry: the pricing engine's solver cluster, the refunds service's vaulted provider key, a reporting component with a file share and the supplier transfer service. The list is illustrative.

</details>

<sub>THE ONE OUTAGE THE GUARDRAILS CAUSED</sub>

## A remediation rule took product images off the website for 25 minutes

<a id="fig-deck-images"></a>

![Timeline of the product-image outage in the second week of the wave. The remediation rule removed public read access, and product images disappeared from the website. E-commerce raised an incident. The rule's alert was traced, access was restored in code and images returned about 25 minutes after they disappeared.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: Product images removed by an automatic remediation, week 2

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.2*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.2 Section 12.6

<details>
<summary>Speaker notes</summary>

The times are illustrative. The bucket was public on purpose, but nobody had tagged it so. Our readiness review had flagged the gap in March: the remediating rules had been run on two rehearsal applications, not on the wave's own designs. The rerun in non-production missed the bucket, because that copy of the website read its images from another store. Since then no bucket needs public access, a designated-public tag needs approval, and every new remediating rule runs two weeks in notification mode first: principle CSP-08. The 18 rules we already had went through the same two weeks against production, and two of them had to be changed.

</details>

<sub>WHAT WE CHANGED DURING THE WAVE</sub>

## Three changes, all now in the templates

### Public content

- Served through the CDN
- Origin access control

### Remediation

- Two weeks in notification mode
- Owner approves the switch

### Rare public cases

- Designated-public tag
- Approval required

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.2*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.2 Section 12.6

<details>
<summary>Speaker notes</summary>

The principles document records these in version 1.1.0 of the security principles for migrated workloads, in April.

</details>

<sub>WHAT REMAINS OPEN</sub>

## Three risks we carry into the next waves

### Rehosted machines

- Local administrators remain
- Replatform candidates

### Exceptions

- Four registered, all dated
- Reviewed before the next wave

### Rule changes

- New rules can still surprise
- Notification mode first

Source: DocForge security architecture examples (2026). *Cloud wave case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cloud-wave-guardrails/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Rehosted virtual machines are where the unit is weakest: the malware agent comes with the template, but local administrators can still stop it or install software. Admission control prevents both on the container platform.

</details>

<sub>WHAT WE ASK YOU TO APPROVE</sub>

## The same unit and patterns for waves 3 and 4

### Mandatory

- Every migrated workload in the unit
- Patterns first, exceptions second

### Reviews

- Crown jewels still threat-modelled
- Exceptions reviewed at each wave

### Reporting

- The wave's measures monthly
- Results after each wave

Source: DocForge security architecture examples (2026). *Cloud wave case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cloud-wave-guardrails/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Changes to the patterns for waves 3 and 4 should be minor; we bring any new pattern to this board before it is used.

</details>

## Guardrails moved the wave and kept it safe

Next: the exception review before the next wave
