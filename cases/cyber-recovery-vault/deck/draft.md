---
title: "Central systems back within a day, from the vault alone"
subtitle: "Results of the second full recovery exercise"
author: "Security architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-04"
topic: "Cyber recovery"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Risk committee
# Central systems back within a day, from the vault alone
Results of the second full recovery exercise

Note:
You asked last year how our central systems would recover from a destructive attack. This is the answer for the central systems, measured rather than estimated. It also has a gap we found in the same exercise: stores cannot trade through the whole recovery yet. We ask you to approve closing it.

---

<!-- layout: section -->
# Why we built the vault
A board objective that we could not meet

---

<!-- layout: comparison -->
Kicker: Recovery of central systems after a full compromise
# From five days to under the board's 24 hours

| | Before the vault | Exercise 2 |
| :--- | :--- | :--- |
| Recovery of the central systems | About 5 days, estimated | About 22 hours, measured |
| Copies out of production's reach | No | Yes, pulled daily |
| Keys available without production | No | Escrowed in the vault {.highlight} |

Source: [@vault-handbook, Section 21.6]

Note:
Before the vault, replication copied any encryption, some backup policies could be changed through the production cloud organization, and the keys of the order database and customer data product lived only in production.

---

<!-- layout: cards -->
Kicker: What the vault holds
# Everything a rebuild needs, nothing production can reach

## Copies
- Daily, pulled by the vault
- 35 days locked, monthly for a year

## Rebuild material
- Code and golden images
- Identity and PKI configuration

## Control
- Own organization and identity
- Two of four custodians approve

Source: [@vault-handbook, Section 21.6]

Note:
It cost about 1.9 million euros over about ten months and runs at about 420,000 euros a year.

---

<!-- layout: section -->
# What the exercises showed
Two full exercises, one failure

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Exercise 2, 7 November
# Online ordering took orders at hour 20

```diagram
type: incident-timeline
id: fig-deck-recovery
title: "Recovery sequence measured in the second exercise"
alt: "Timeline of the second full exercise. The destructive attack is declared at hour 0. Identity is restored at hour 6, PKI and secrets at hour 9, platforms and data at hour 16. Online ordering takes its first orders at hour 20, and the central systems of the minimum viable company are restored at hour 22."
phases:
  - {id: respond, label: Respond}
  - {id: recover, label: Recover}
events:
  - {id: declared, time: "T+0h", label: Attack declared, kind: milestone, phase: respond}
  - {id: identity, time: "T+6h", label: Identity restored, kind: action, phase: recover}
  - {id: pki, time: "T+9h", label: PKI and secrets restored, kind: action, phase: recover}
  - {id: data, time: "T+16h", label: Platforms and data restored, kind: action, phase: recover}
  - {id: orders, time: "T+20h", label: First online orders, kind: milestone, phase: recover}
  - {id: done, time: "T+22h", label: Central systems restored, kind: milestone, phase: recover}
```

Source: [@vault-handbook, Section 21.6]

Note:
Data took seven hours and identity six; identity comes first, so everything waits for it. The orders were test orders, card payments ran in the provider's test environment, and a controller played the bank. The restore is proven; the live connections to the provider and the bank are not.

---

<!-- layout: cards -->
Kicker: Exercise 1, August
# The first exercise stopped for nine hours on a missing key

## What happened
- Order database copies were fine
- Their key was never escrowed

## Why
- Key created after the scope was set
- Only in production

## What changed
- Escrow when a key is created
- Daily check of keys in use

Source: [@vault-handbook, Section 21.6]

Note:
The vault's scope drifts as the estate changes. The fix makes escrow automatic, so the scope of keys follows the data rather than a list.

---

<!-- layout: cards -->
Kicker: What remains open
# Stores can trade for hours, not yet for the whole recovery

## Store trading
- Signed-in staff: 3 to 4 hours; no new sign-ins
- Central recovery takes 22

## Live connections
- Payment provider and bank simulated
- Test with each in 2027

## Identity
- Six of the 22 hours
- Every service waits for it

Source: [@vault-assumptions]

Note:
Since June, store staff sign in through the central decision point. The vault does not hold it, because its scope was set earlier. Staff already signed in keep working for three to four hours on cached decisions, the next shift cannot sign in, and offline tills carry sales for about two hours more. An attack before opening would leave only those two hours. It is the first exercise's lesson again: something in-scope services need was added and the vault did not follow. The fix is to add the decision point to the vault and to prepare a signed emergency policy for sales only.

---

<!-- layout: cards -->
Kicker: What we ask you to approve
# Close the store gap before May, and keep testing

## Store trading
- Decision point in the vault by February
- Emergency sales policy by March

## Exercises
- Two full exercises a year
- May: stores trade for all 24 hours

## Scope
- Asked at every design review
- Gaps reported to this committee

Source: [@vault-assumptions]

---

<!-- layout: closing -->
# A destructive attack no longer means days without central systems
Next: stores that trade through the whole recovery, proven in May
