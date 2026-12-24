---
title: "The assistant acts only for its customer; content is what failed"
subtitle: "Six months of the customer assistant: security results"
author: "Security architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-09-25"
topic: "AI security"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: AI governance board
# The assistant acts only for its customer; content is what failed
Six months of the customer assistant: security results

Note:
Last November this board was consulted on a customer assistant that can act on orders and vouchers. This is what its controls did in that time, the one incident that cost money, and what we ask you to keep.

---

<!-- layout: section -->
# What we built
An agent that acts, with its limits outside the model

---

<!-- layout: comparison -->
Kicker: The decision of November 2025
# We chose the constrained agent over the two simpler options

| | Answers only | Broad agent | Constrained agent |
| :--- | :--- | :--- | :--- |
| Resolves order questions | No | Yes | Yes |
| Access | Public policies | Any customer's orders | The customer's own token {.highlight} |
| Effect of an injection | Wrong answer | Any order read or changed | Bounded by tools and policy |

Source: [@asst-handbook-20-6]

Note:
The constrained agent took about five months and about 450,000 euros, including red teaming and contact centre integration. Some requests go to staff instead of being resolved.

---

<!-- layout: cards -->
Kicker: Where each rule is enforced
# Every rule that matters is outside the model

## Identity
- The customer's own token
- Orders API returns their orders only

## Actions
- Tool gateway: four tools, no refunds
- Voucher amounts set by the policy engine

## Content
- Third-party text summarized without tools
- Customer index from the policy set

Source: [@asst-handbook-20-6]

Note:
The guardrails at the gateway are the only control in the model's path. They help, but nothing depends on them alone.

---

<!-- layout: section -->
# Six months of results
Useful, within budget, and tested every month

---

<!-- layout: comparison -->
Kicker: Targets set before launch
# Red-team targets met; staff codes leaked from content

| Measure | Target | Result |
| :--- | :--- | :--- |
| Unauthorized actions in red team tests | None | None |
| Disclosures in production | None | Staff codes, 38,000 euros {.highlight} |
| Order contacts resolved without staff | About a third | About 34% |
| Model cost per conversation on peak days | Within budget | Within budget |
| New guardrail bypasses in monthly runs | Fixed | Two, both fixed |

Source: [@asst-handbook-20-6]

Note:
Before launch the guardrails blocked about 88% of about 1,200 attack prompts; none of the rest caused an unauthorized action or disclosure. The two later bypasses produced off-topic answers and nothing more.

---

<!-- layout: section -->
# The weekend of the goodwill codes
A staff document in the customer index

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: 5 to 8 June
# Customers found staff codes on Saturday; we saw it on Monday

```diagram
type: incident-timeline
id: fig-deck-codes
title: "The goodwill-code weekend"
alt: "Timeline of the incident. On Friday a staff-only goodwill guide is published without an audience label and the nightly build adds it to the customer index. On Saturday a customer asking about staff goodwill codes receives codes, and the question spreads on social media. On Monday morning voucher redemption monitoring flags the spike; the codes are revoked and the guide removed, and the index is rebuilt in the afternoon."
phases:
  - {id: exposure, label: Exposure}
  - {id: response, label: Response}
events:
  - {id: published, time: "Fri 16:00", label: Guide published without audience, kind: event, phase: exposure}
  - {id: indexed, time: "Fri 23:00", label: Nightly build indexes it, kind: event, phase: exposure}
  - {id: first, time: "Sat 10:00", label: First codes given out, kind: event, phase: exposure}
  - {id: shared, time: "Sat 15:00", label: Method shared online, kind: event, phase: exposure}
  - {id: flagged, time: "Mon 08:40", label: Redemption spike flagged, kind: milestone, phase: response}
  - {id: revoked, time: "Mon 10:30", label: Codes revoked and guide removed, kind: action, phase: response}
  - {id: rebuilt, time: "Mon 14:00", label: Index rebuilt, kind: milestone, phase: response}
```

Source: [@asst-handbook-20-6]

Note:
About 2,100 codes were redeemed over the weekend, costing about 38,000 euros. The times on the timeline are the case's illustrative reconstruction, listed with its assumptions. The assistant did exactly what it was built to do: it answered from its index. The index held the wrong document.

---

<!-- layout: cards -->
Kicker: Why it happened and what changed
# A missing label put a staff guide in front of customers

## Cause
- Guide added to the shared policy set
- No audience label, so it was indexed

## Content
- Audience label mandatory
- Unlabelled documents in no index

## Codes and detection
- Discretionary codes in a staff tool
- Two people open a document to customers
- Redemption alerts at any hour

Source: [@asst-handbook-20-6]

Note:
The handbook's fix puts canary phrases in staff-only content. A missing label, the June failure, now keeps a document out of every index. A wrong label is the next failure to expect, so every new document carries a canary phrase until a second person approves it for customers, and the index pipeline refuses any document that still has one. Redemption monitoring took until Monday to flag the spike; it now alerts on call at any hour when redemptions pass a threshold.

---

<!-- layout: cards -->
Kicker: What the six months taught us
# Identity and code held; content is the soft spot

## What held
- No order outside the customer's own
- No voucher outside policy amounts

## What failed twice
- March: acquired business's policy indexed
- June: unlabelled staff guide indexed

## The lesson
- Content owners decide what customers see
- They need the same discipline as code

Source: [@asst-assumptions]

Note:
Both incidents came from what was put in the index, not from the model or the tools. The March incident gave some customers the acquired business's longer return period because its documents were still indexed.

---

<!-- layout: cards -->
Kicker: What we ask the board to approve
# Keep the tests monthly and make content owners accountable

## Red team and detection
- Monthly runs continue, results each quarter
- Weekend alerting on redemptions

## Content
- Head of customer operations owns audience labels
- Index sources reviewed each quarter

## New tools
- Each new tool through this board
- Threat model, impact assessment and DPIA first

Source: [@asst-assumptions]

Note:
The next tool the business wants is address changes for undelivered parcels. It would be the first tool that changes data a fraudster values, so we ask that it comes here before it is built, with its threat model, the AI system impact assessment that the assistant still lacks and the DPIA updated with both. The platform's control matrix sets the last two as a condition for any new write tool.

---

<!-- layout: closing -->
# A useful assistant that cannot act outside its customer
Next: content discipline, and the address-change tool through this board
