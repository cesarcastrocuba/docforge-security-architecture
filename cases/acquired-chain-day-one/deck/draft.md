---
title: "Protected from Day 1, connected step by step"
subtitle: "Security for the acquired chain"
author: "Security architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2024-07-05"
topic: "Acquisition security"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Integration board
# Protected from Day 1, connected step by step
Security for the acquired chain

Note:
Four months to closing, and no access to their systems until then [@day1-handbook, Section 19.6]. We ask the board to approve a Day-1 baseline and a connection zone, and their cost. Everything about results here is a target.

---

<!-- layout: section -->
# What we are buying
An estate we have only seen from outside

---

<!-- layout: cards -->
Kicker: What due diligence found
# An estate we cannot see, with doors already open

## Exposure
- 14 internet-exposed services
- 2 of them remote desktop

## Credentials
- Leaked credentials for 9 accounts
- One directory for everything

## Visibility
- Endpoint detection on about 61% of devices
- A security team of three

Source: [@day1-handbook, Section 19.6]

Note:
This is from the data room, interviews and the external assessment; we will know more only after closing, including how the store networks are built. One finding will outlast Day 1: the webshop, with 1.4 million customer accounts, runs on a platform out of vendor support and must keep trading until its customers have moved. Customers pay on a payment provider's page, but the shop still has a PCI DSS duty that an unsupported platform cannot fully meet, so its card-acquiring bank has to agree to any interim solution. We will report how we protect it with the 30-day assessment.

---

<!-- layout: comparison -->
Kicker: Three ways to connect the estates
# Only a baseline and a connection zone are both safe and usable on Day 1

| Option | Safe on Day 1 | Business works together |
| :--- | :--- | :--- |
| Full connection and two-way trust | No | Yes |
| No connection for six months | Yes | No |
| Day-1 baseline and connection zone {.highlight} | Yes | Yes, nine flows from week one |

Source: [@day1-handbook, Section 19.6]

Note:
Full connection spreads any compromise of the acquired estate at once. No connection blocks email, collaboration and finance reporting, which the integration plan needs from the first week.

---

<!-- layout: section -->
# The design for closing day
Detection first, connection later

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: How a compromise could cross on Day 1
# Every way in has an answer before the first flow opens

```diagram
type: attack-tree
id: fig-deck-cross
title: "A compromise crosses into the acquirer on Day 1"
alt: "Attack tree. A compromise could cross into the acquirer through an exposed remote desktop service, closed before closing as a deal condition; through leaked credentials, which the target resets before closing, with every privileged credential reset again on Day 1 and multi-factor authentication added; from an unmonitored device, answered by endpoint detection rolled out from Day 1, with uncovered devices kept out of the connection zone; by using access an attacker planted before closing, answered by detection before any connection; or by abusing the link between the estates, answered by a trust limited to three applications and nine filtered flows."
nodes:
  - {id: goal, label: A compromise crosses into the acquirer}
  - {id: rdp, label: Use an exposed remote desktop, parent: goal, feasibility: high, mitigations: [Closed before closing]}
  - {id: creds, label: Sign in with leaked credentials, parent: goal, feasibility: high, mitigations: ["Reset before closing; MFA on Day 1"]}
  - {id: device, label: Act from an unmonitored device, parent: goal, feasibility: medium, mitigations: [Detection from Day 1]}
  - {id: planted, label: Use access already planted, parent: goal, feasibility: medium, mitigations: [Detection before connection]}
  - {id: link, label: Abuse the link between estates, parent: goal, feasibility: medium, mitigations: [One-way trust; nine flows]}
```

Source: [@day1-handbook, Section 19.6]

Note:
Feasibility is rated as things stand today, before any of these controls exist. The nine leaked accounts are reset by the target before closing. On Day 1 we reset every privileged credential ourselves, because we cannot verify the target's work until then. Of the five answers, the connection zone comes last: no flow opens until detection reports from every system behind it. Reaching 99% of the estate takes about three weeks, and a device without detection stays outside the zone until it has it.

---

<!-- layout: cards -->
Kicker: Three moments
# Prepared before closing, enforced on Day 1, assessed in 30 days

## Before closing
- Licences, collector and retainer pre-staged
- Runbook agreed under clean-team rules

## Day 1
- Detection rollout to every device
- Privileged resets; MFA on remote access and email

## First 30 days
- Gap assessment against 18 standards
- Work packages for the tranches

Source: [@day1-handbook, Section 19.6]

Note:
The target closes the exposed services and resets the nine leaked credentials as a deal condition. The privileged resets of Day 1 are a second, wider step that we run ourselves. The 30-day assessment uses what Day 1 gives us, detection and logs, rather than a questionnaire.

---

<!-- layout: cards -->
Kicker: What could go wrong
# Three risks we plan for

## Breaking trading
- Credential resets hit hidden dependencies
- Owners named for each reset

## Slowing the integration
- Flows wait for checks
- One owner approves each widening

## Something already inside
- A dormant tool or account
- Detection before connection

Source: [@day1-handbook, Section 19.6]

Note:
Stores tolerate two hours offline at most (handbook Section 6.6), so every store change runs overnight. The chief information security officer approves each widening of the connection zone.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Targets we will report against
# Four targets for the first year

- Endpoint detection on the acquired estate: from 61% to 99% within three weeks
- Internet-exposed services: none before closing
- Incidents crossing between the estates in the first year: none
- Gaps with owners and dates in the tranches: within 30 days

Source: [@day1-handbook, Section 19.6]

Note:
We report against these to the board monthly during the first tranche.

---

<!-- layout: cards -->
Kicker: What we ask you to approve
# About 1.3 million euros for the first six months

## Baseline
- Licences and log collector
- Incident response retainer

## Team
- Eight people for six months
- A Day-1 runbook with the target

## Plan
- Gap assessment in 30 days
- Work packages in the tranches

Source: [@day1-handbook, Section 19.6]

---

<!-- layout: closing -->
# Both estates protected from the first hour
Next: the closing-day runbook with the target's security team
