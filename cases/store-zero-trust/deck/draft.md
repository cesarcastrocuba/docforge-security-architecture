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
Zero trust access for store and warehouse staff

Note:
Today any device on a store network reaches the store system, the stock application and the order back office [@zt-handbook, Section 10.6]. We ask the steering group to approve the design and a pilot in one region. Three parts: why the store network cannot stay a trust zone, the design we chose, and how we roll it out without stopping a till queue.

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
A compromised back-office PC or a stolen handheld reaches every store system. Removing standing privilege and consolidating the directories are already under way; staff access in stores is the remaining open door.

---

<!-- layout: section -->
# The design we chose
Central decisions, enforced in each site

---

<!-- layout: comparison -->
Kicker: Three designs compared
# Only a gateway in each site removes network trust and keeps trading

| Option | Removes network trust | Trades through an outage |
| :--- | :--- | :--- |
| Store network as trust zone, MFA at login | No | Yes |
| Central identity-aware proxy only | Yes | No |
| Enclave gateway per site with a cache {.highlight} | Yes | Yes, sales and stock for 4 hours |

Source: [@zt-handbook, Section 10.6]

Note:
The central proxy is what office staff use, and it works there. In a store, a lost connection would stop sales and stock. The gateway asks the central service for each new session and caches the decision and the device's posture for 4 hours.

---

<!-- layout: cards -->
Kicker: When the link fails
# Trading continues, money does not move on stale trust

## Sales and stock
- Known staff on known devices
- Admitted from the cache for up to 4 hours

## Refunds and price changes
- Refused while offline
- Fail closed by design

## Every decision
- Logged in the site
- Forwarded when the link returns

Source: [@zt-handbook, Section 10.6]

---

<!-- layout: content -->
Kicker: What a compromised PC reaches
# Today every store system, after the rollout only a sign-in page

```diagram
type: units
id: fig-deck-posture
title: "Store access decisions taken with device posture"
alt: "Store access decisions taken with device posture: none before the rollout, 97 percent after it, drawn as ten blocks of about ten percent."
unit: "about 10% of decisions"
steps: ["Before", "After rollout"]
series:
  - {label: "With posture", counts: [0, 10]}
```

Note:
The target is the purple-team result the design is built for: a simulated compromised back-office PC reaches only the store system's sign-in page [@zt-handbook, Section 10.6]. Posture in 97% of decisions, up from none, is how the decision service shows it; broad store-network rules fall from 46 to 9.

---

<!-- layout: section -->
# How we roll it out
A pilot region first, then the estate in waves

---

<!-- layout: content -->
Kicker: What we will measure
# Four measures decide whether the rollout worked

- Store sessions tied to a named person and a known device: 100%
- Broad store-network rules: from 46 to 9
- Access decisions taken with device posture: from none to 97%
- Shift sign-in: under the 10 seconds store operations set

Source: [@zt-handbook, Section 10.6]

Note:
These are the targets; the measures are reported to this group after each wave. The waves and dates are in the migration plan.

---

<!-- layout: cards -->
Kicker: What we ask you to approve
# A pilot region now, the estate after the pilot is accepted

## Design
- Gateway pair in every site
- One decision service for stores and offices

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
