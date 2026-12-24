---
title: "The agent can do no more than its staff member; the limits must count totals"
subtitle: "Ten months of the contact-centre agent: security results"
author: "Security architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-05-29"
topic: "AI security"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: AI governance board
# The agent can do no more than its staff member; the limits must count totals
Ten months of the contact-centre agent: security results

Note:
A year ago this board was consulted on the tier of the retailer's first agent that acts: it reads orders and proposes refunds for contact-centre staff. This is what its controls did, the one pattern that got through, and three things we ask you to decide.

---

<!-- layout: section -->
# What we built
An agent that acts with the staff member's authority, never its own

---

<!-- layout: comparison -->
Kicker: The decision of May 2025
# We gave the agent delegated tokens, not a service account

| | Service account | Staff session | Token exchange |
| :--- | :--- | :--- | :--- |
| Whose authority | The order service's | All of the staff member's | The staff member's, one scope per tool {.highlight} |
| Who the logs name | The service | The staff member | Staff member and agent |
| Effect of an injection | Any order | Anything the staff member can do | Six tools, within policy limits |

Source: [@cca-handbook-9-5]

Note:
The two prototypes used the order service's own account; the AI system review counted them among the five over-broad accounts. Token exchange was already used by the order, payment and customer services, so the agent reused it rather than inventing a pattern.

---

<!-- layout: cards -->
Kicker: Where each limit is enforced
# Every limit sits outside the model

## Identity
- Own workload identity
- Token names staff member and agent

## Actions
- Six tools, none that sends or edits payment details
- Refunds above 20 euros only proposed

## Oversight
- Staff confirm from the call's parameters
- Every call in an append-only log
- Switch-off in minutes

Source: [@cca-handbook-9-5]

Note:
The model never sees the token. The tool gateway refuses any call that is not in the agent's registry entry, and the policy decision point decides each refund from the order's own data: what has been refunded so far and, since February, whether the delivery was really late.

---

<!-- layout: section -->
# Ten months of results
Useful; the planted large refund was blocked, the split refunds were not

---

<!-- layout: comparison -->
Kicker: Ten months against launch targets
# The agent is used; one pattern got through every check

| Measure | Target | Result |
| :--- | :--- | :--- |
| Refunds above 20 euros executed by the agent | None | None |
| Actions without a staff confirmation | None | None |
| Order contacts handled with the agent | Half | About 58% |
| Median handling time | Under 6 minutes | About 5:50, from 7:40 |
| Lost on fraudulent split refunds | None | About 900 euros {.highlight} |

Source: [@cca-assumptions]

Note:
About 7,800 refunds a month are now executed by the agent at or below 20 euros and about 2,100 are proposed above it for staff to issue. The handbook's planted large-refund email was blocked by the refund policy before launch, as designed.

---

<!-- layout: section -->
# The split refunds
Every call was within limits; the total was not

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: December 2025 to March 2026
# Emails split refunds in parts; a weekly review found them

```diagram
type: incident-timeline
id: fig-deck-split
title: "The split-refund weeks"
alt: "Timeline. On 29 December emails start asking for a delayed-delivery refund in two parts because of a bank limit; the agent proposes mostly two refunds of about 15 euros on the same order and staff confirm them. The last such email arrives on 16 January. On 19 January, three weeks after the first email, the third weekly review of agent actions finds the pattern on 37 orders. On 23 January the refund limit starts to count the order's total. In February the threat model is updated and in March the reference architecture."
phases:
  - {id: exposure, label: Exposure}
  - {id: response, label: Response}
events:
  - {id: first, time: "29 Dec", label: First split request confirmed, kind: event, phase: exposure}
  - {id: last, time: "16 Jan", label: Last split request, kind: event, phase: exposure}
  - {id: found, time: "19 Jan", label: Third weekly review finds 37 orders, kind: milestone, phase: response}
  - {id: rule, time: "23 Jan", label: Limit counts the order total, kind: action, phase: response}
  - {id: tm, time: "27 Feb", label: Threat model 2.0, kind: action, phase: response}
  - {id: ra, time: "20 Mar", label: Reference architecture 1.1, kind: milestone, phase: response}
```

Source: [@cca-assumptions]

Note:
Each email asked for a delayed-delivery refund in two parts because of a bank limit. The agent proposed mostly two refunds of about 15 euros on the same order; staff confirmed each one; the per-call limit allowed each. 29 of the 37 orders, about 900 euros of the 1,150 refunded, were later judged fraudulent.

---

<!-- layout: cards -->
Kicker: Why it happened and what changed
# The limit was written for one person, one refund, one contact

## Cause
- Limit checked on each call
- Claimed delay never checked
- Staff confirmed what looked routine

## Fix
- Limit on the order's total
- Delay checked against the order
- June: email read apart from refund step

## For every agent
- Aggregate limits in the reference architecture
- Behaviour baselines still missing

Source: [@cca-assumptions]

Note:
The handbook's own customer assistant has the same idea for customers: one voucher per delayed order. Our rule had been written for a staff screen, where one person issues one refund per contact. The weekly review found the pattern on 19 January, three days after the last email but three weeks after the first. The two reviews before it had listed refused calls, and none of these was refused. Two rules changed. The limit counts all refunds on the order, by agent and staff together. And a refund for a delay needs a late delivery in the order system: 29 of the 37 orders had arrived on time, and nothing had looked. A claim of damage cannot be checked that way, so it still rests on the staff member and on sampling. With the June release a separate step reads the email and hands over only an order number and a reason code, so the step that proposes a refund no longer sees the customer's text. A behaviour baseline would have shown repeated refunds on one order within days, which is why we ask you to fund it.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Against the OWASP agentic list
# Authority is fully answered; detection is what is missing

```diagram
type: coverage-matrix
id: fig-deck-agentic
title: "OWASP agentic risks for the four registered agents"
alt: "Coverage matrix. Tool misuse and identity and privilege abuse are fully answered. Goal hijack, memory and context poisoning, code execution, supply chain, human-agent trust and rogue agents are partly answered; cascading failures, also partly answered, is left out of the figure. Inter-agent communication does not apply because no registered agent calls another."
legend: none
columns:
  - {id: authority, label: Authority, items: [{label: "ASI02 Tool misuse", coverage: full}, {label: "ASI03 Identity abuse", coverage: full}]}
  - {id: inputs, label: Inputs, items: [{label: "ASI01 Goal hijack", coverage: partial}, {label: "ASI06 Context poisoning", coverage: partial}]}
  - {id: execution, label: Execution and supply, items: [{label: "ASI05 Code execution", coverage: partial}, {label: "ASI04 Supply chain", coverage: partial}]}
  - {id: operations, label: Operations, items: [{label: "ASI09 Human-agent trust", coverage: partial}, {label: "ASI10 Rogue agents", coverage: partial}, {label: "ASI07 Inter-agent", coverage: not-applicable}]}
```

Source: [@cca-owasp-agentic]

Note:
The control matrix of April maps the four registered agents to the OWASP Top 10 for Agentic Applications. Cascading failures, also partial, is left off this slide for space. Goal hijack stays partial because the split refunds were a hijack that every block allowed.

---

<!-- layout: cards -->
Kicker: What we ask the board to approve
# Keep the limit, make the pattern mandatory, fund detection

## Keep
- 20-euro limit for executed refunds
- Proposals above it go to staff

## Require
- Reference architecture for every agent that writes
- Registration before production

## Fund
- Behaviour baselines per agent
- In security operations from Q3

Source: [@cca-assumptions]

Note:
The contact centre asks to raise the limit to 50 euros. We recommend keeping 20 until behaviour baselines are in place: the split refunds showed that the limit is the control that holds when people stop reading.

---

<!-- layout: closing -->
# An agent with its staff member's authority, and limits that count totals
Next: behaviour baselines, and every writing agent on the reference architecture
