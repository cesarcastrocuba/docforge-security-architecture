---
title: "Every store session named, every store still trading"
subtitle: "Zero trust access for store and warehouse staff"
author: "Security architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2025-02-21"
topic: "Store zero trust"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Security and store operations steering group
# Every store session named, every store still trading
Zero trust access for store and warehouse staff: design and pilot approval

Note:
Today any device on a store network reaches the store system, the stock application and the order back office [@zt-handbook, Section 10.6]. We ask the steering group for two things: approve the design, and approve a pilot in one region of 30 stores. Everything in this deck about results is a target; nothing has been built yet. Three parts: why the store network cannot stay a trust zone, the design and what it costs us in risk, and the plan with its effort.

---

<!-- layout: section -->
# Why the store network cannot stay trusted
The network decides today, not the person or the device

---

<!-- layout: cards -->
Kicker: What the attack-path analysis found
# Most paths to domain administrator run through stores

## Attack paths
- 2,140 identities with a path to domain administrator
- Most of them through store systems

## Devices
- About 1,900 shared handhelds
- About 900 back-office PCs

## Network
- 46 broad store-network rules
- Payment terminals already segmented

Source: [@zt-handbook, Sections 7.6 and 10.6, Appendix A.6]

Note:
A compromised back-office PC or a stolen handheld reaches every store system. Removing standing privilege and consolidating the directories are already under way in their own programmes; staff access in stores is the remaining open door. This programme closes the door but does not remove the attack paths alone: the privileged access programme removes local administrator rights region by region, and our waves follow it.

---

<!-- layout: section -->
# The design we chose
Central decisions, enforced in each site

---

<!-- layout: comparison -->
Kicker: Three designs compared
# Only a gateway in each site removes network trust and keeps trading

| Option | Removes network trust | Trades through an outage | Main cost |
| :--- | :--- | :--- | :--- |
| Store network as trust zone, MFA at login | No | Yes | Leaves the attack paths open |
| Central identity-aware proxy only | Yes | No | Sales and stock stop when the link fails |
| Enclave gateway per site with a cache {.highlight} | Yes | Yes, sales and stock for 4 hours | A gateway pair in 184 sites to run and protect |

Source: [@zt-handbook, Section 10.6]

Note:
The central proxy is what office staff use, and it works there (handbook Section 10.4). The gateway's running cost is a planning assumption of this case. In a store, a lost connection would stop sales and stock. The gateway asks the central decision point for every session while the link is up. Only when the decision point is unreachable does it fall back to cached decisions, which are valid for 4 hours. The site count is 180 stores and four distribution centres.

---

<!-- layout: cards -->
Kicker: When the link fails
# Trading continues, money does not move on stale trust

## Sales and stock
- Cache read only when the decision point is unreachable
- Known staff on known devices, up to 4 hours

## Refunds, prices, administration
- Refused while offline
- Fail closed by design

## Every decision
- Logged in the site
- Forwarded when the link returns

Source: [@zt-handbook, Section 10.6]

Note:
Online, every new session is a fresh central decision. Offline, the gateway re-checks cached entries every hour against the posture it last saw, and entries expire 4 hours after the last central decision; the 4-hour and hourly figures are this case's assumptions. After that the store follows its continuity plan: offline tills carry sales for 2 hours more.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: What the design answers
# Four ways in, each one closed or bounded

```diagram
type: attack-tree
id: fig-deck-attack-tree
title: "Reach store applications from inside a store"
alt: "Attack tree with four alternatives to reach the stock application or the order back office from inside a store: ride a staff session from a compromised PC, use a stolen handheld with a badge and PIN, use a revoked identity during an outage, or take over the site gateway. Each leaf shows its main mitigation."
nodes:
  - {id: goal, label: Reach stock or order back office from inside a store}
  - {id: ride, label: Ride a staff session from a compromised PC, parent: goal, feasibility: medium, mitigations: [Posture in each decision]}
  - {id: stolen, label: Use a stolen handheld, parent: goal, gate: and}
  - {id: device, label: Hold an enrolled handheld, parent: stolen, feasibility: medium, mitigations: [Certificate revoked when reported]}
  - {id: badge, label: Hold a badge and its PIN, parent: stolen, feasibility: low, mitigations: [Idle lock and 10-hour session]}
  - {id: revoked, label: Use a revoked identity in an outage, parent: goal, gate: and}
  - {id: outage, label: Store link down, parent: revoked, feasibility: medium, mitigations: [Two links per store]}
  - {id: window, label: Revoked after last re-evaluation, parent: revoked, feasibility: low, mitigations: [Money functions fail closed]}
  - {id: gateway, label: Take over the site gateway, parent: goal, feasibility: low, mitigations: [Admin only via privileged path]}
```

Note:
The target the design is built for is the purple-team test in the handbook: a simulated compromised back-office PC reaches only the store system's sign-in page [@zt-handbook, Section 10.6]. Two branches are bounded, not closed: a revoked person can keep sales and stock access during an outage until the cache entry expires, and the gateway itself becomes a target. Both are accepted risks, listed two slides on.

---

<!-- layout: section -->
# How we roll it out, and what it takes
A pilot region first, then the estate in regional waves

---

<!-- layout: comparison -->
<!-- condensed: keep -->
Kicker: The plan
# The pilot decides by end of June, the estate follows region by region

| Stage | Scope | Decision gate |
| :--- | :--- | :--- |
| Foundations and pilot {.highlight} | Decision point with store rules; one region of 30 stores and their PCs | Outage test in every pilot store; sign-in under 10 seconds; end of June 2025 |
| Regional waves | The other 150 stores, a region at a time, never inside the peak freeze | Each wave accepted before the next starts |
| Distribution centres and suppliers | 4 sites; supplier shared accounts replaced by named ones | Night picking wave rehearsed first |
| Rule removal | Broad store-network rules retired | Ten or fewer remain; target mid-2026 |

Source: [@zt-assumptions]

Note:
Dates are the plan; the gate decides. A wave that misses its exit criteria stays open and the next one waits. The detailed waves, rates and rollback rules are in the migration plan, which follows this approval.

---

<!-- layout: cards -->
Kicker: What it takes
# Eight people centrally, two night crews, no store closes

## Hardware
- 184 gateway pairs, one per site
- A cache service in each distribution centre

## Central team
- Security architecture 2, network 4
- End-user computing 2, store support rota

## Store work
- Up to 8 stores a week, overnight only
- About 11 handhelds and 5 PCs enrolled per store

Source: [@zt-assumptions]

Note:
Device counts come from the handbook's Appendix A.6. Team sizes, crews and the cutover rate are planning figures, not handbook facts. Hardware and licence costs come to the steering group with the pilot's business case; we do not quote a figure before the vendor selection for the gateway is done.

---

<!-- layout: cards -->
Kicker: What we accept
# Three risks the design keeps, and how we bound them

## Revocation lag
- Online: 5 minutes for money, 60 for sales and stock
- Offline: sales and stock up to 4 hours

## The gateway as a target
- Administered only through the privileged path
- Signed policy bundles, logs forwarded

## Dependence on the decision point
- 99.95% a month, two cloud regions
- Unreachable is treated as a link failure

Source: [@zt-handbook, Section 10.4]

Note:
The availability target and gateway protections are this case's assumptions. A rule that wrongly refuses trading is the risk store operations care about most. Every release runs the 140 access scenarios, is staged one store, one region, then the estate, and can be rolled back within minutes by the on-call network lead with the security duty officer.

---

<!-- layout: content -->
Kicker: Targets we will report against
# Five targets decide whether the rollout worked

- Store sessions tied to a named person and a known device: 100%
- Broad store-network rules: from 46 to ten or fewer
- Access decisions taken with device posture: from none to 95% or more
- Revoked sessions end within 5 minutes for money, 60 for sales and stock
- Shift sign-in: under the 10 seconds store operations set

Source: [@zt-handbook, Section 10.6]

Note:
The revocation targets follow handbook Section 10.4; the rule and posture thresholds are this case's targets. These are targets, not results. They are measured per site, not as an estate average, and reported to this group after each wave.

---

<!-- layout: cards -->
Kicker: What we ask you to approve
# Approve the design and a 30-store pilot now

## Design
- Gateway pair in every site
- One decision point for stores and offices

## Pilot
- One region of 30 stores
- Outage test in every store before go-live

## Releases
- 140 access scenarios before each release
- Staged: one store, one region, the estate

Source: [@zt-handbook, Section 10.6]

---

<!-- layout: closing -->
# Every session named, every store trading through a lost link
Next: enrol the pilot region's handhelds and staff
