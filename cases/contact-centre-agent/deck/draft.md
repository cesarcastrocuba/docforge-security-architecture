# The agent can do no more than its staff member; the limits must count totals

*Ten months of the contact-centre agent: security results*

Security architecture · 2026-05-29
# The agent can do no more than its staff member; the limits must count totals

<sub>AI GOVERNANCE BOARD</sub>

Ten months of the contact-centre agent: security results

<details>
<summary>Speaker notes</summary>

A year ago this board was consulted on the tier of the retailer's first agent that acts: it reads orders and proposes refunds for contact-centre staff. This is what its controls did, the one pattern that got through, and three things we ask you to decide.

</details>

## What we built

An agent that acts with the staff member's authority, never its own

<sub>THE DECISION OF MAY 2025</sub>

## We gave the agent delegated tokens, not a service account

| | Service account | Staff session | Token exchange |
|:--- |:--- |:--- |:--- |
| Whose authority | The order service's | All of the staff member's | The staff member's, one scope per tool |
| Who the logs name | The service | The staff member | Staff member and agent |
| Effect of an injection | Any order | Anything the staff member can do | Six tools, within policy limits |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.5: Identity for AI agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch09-workload-and-machine-identity.qmd

<details>
<summary>Speaker notes</summary>

The two prototypes used the order service's own account; the AI system review counted them among the five over-broad accounts. Token exchange was already used by the order, payment and customer services, so the agent reused it rather than inventing a pattern.

</details>

<sub>WHERE EACH LIMIT IS ENFORCED</sub>

## Every limit sits outside the model

### Identity

- Own workload identity
- Token names staff member and agent

### Actions

- Six tools, none that sends or edits payment details
- Refunds above 20 euros only proposed

### Oversight

- Staff confirm from the call's parameters
- Every call in an append-only log
- Switch-off in minutes

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.5: Identity for AI agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch09-workload-and-machine-identity.qmd

<details>
<summary>Speaker notes</summary>

The model never sees the token. The tool gateway refuses any call that is not in the agent's registry entry, and the policy decision point decides each refund from the order's own data: what has been refunded so far and, since February, whether the delivery was really late.

</details>

## Ten months of results

Useful; the planted large refund was blocked, the split refunds were not

<sub>TEN MONTHS AGAINST LAUNCH TARGETS</sub>

## The agent is used; one pattern got through every check

| Measure | Target | Result |
|:--- |:--- |:--- |
| Refunds above 20 euros executed by the agent | None | None |
| Actions without a staff confirmation | None | None |
| Order contacts handled with the agent | Half | About 58% |
| Median handling time | Under 6 minutes | About 5:50, from 7:40 |
| Lost on fraudulent split refunds | None | About 900 euros |

Source: DocForge security architecture examples (2026). *Contact-centre agent case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/assumptions.yaml

<details>
<summary>Speaker notes</summary>

About 7,800 refunds a month are now executed by the agent at or below 20 euros and about 2,100 are proposed above it for staff to issue. The handbook's planted large-refund email was blocked by the refund policy before launch, as designed.

</details>

## The split refunds

Every call was within limits; the total was not

<sub>DECEMBER 2025 TO MARCH 2026</sub>

## Emails split refunds in parts; a weekly review found them

<a id="fig-deck-split"></a>

![Timeline. On 29 December emails start asking for a delayed-delivery refund in two parts because of a bank limit; the agent proposes mostly two refunds of about 15 euros on the same order and staff confirm them. The last such email arrives on 16 January. On 19 January, three weeks after the first email, the third weekly review of agent actions finds the pattern on 37 orders. On 23 January the refund limit starts to count the order's total. In February the threat model is updated and in March the reference architecture.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: The split-refund weeks

Source: DocForge security architecture examples (2026). *Contact-centre agent case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Each email asked for a delayed-delivery refund in two parts because of a bank limit. The agent proposed mostly two refunds of about 15 euros on the same order; staff confirmed each one; the per-call limit allowed each. 29 of the 37 orders, about 900 euros of the 1,150 refunded, were later judged fraudulent.

</details>

<sub>WHY IT HAPPENED AND WHAT CHANGED</sub>

## The limit was written for one person, one refund, one contact

### Cause

- Limit checked on each call
- Claimed delay never checked
- Staff confirmed what looked routine

### Fix

- Limit on the order's total
- Delay checked against the order
- June: email read apart from refund step

### For every agent

- Aggregate limits in the reference architecture
- Behaviour baselines still missing

Source: DocForge security architecture examples (2026). *Contact-centre agent case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The handbook's own customer assistant has the same idea for customers: one voucher per delayed order. Our rule had been written for a staff screen, where one person issues one refund per contact. The weekly review found the pattern on 19 January, three days after the last email but three weeks after the first. The two reviews before it had listed refused calls, and none of these was refused. Two rules changed. The limit counts all refunds on the order, by agent and staff together. And a refund for a delay needs a late delivery in the order system: 29 of the 37 orders had arrived on time, and nothing had looked. A claim of damage cannot be checked that way, so it still rests on the staff member and on sampling. With the June release a separate step reads the email and hands over only an order number and a reason code, so the step that proposes a refund no longer sees the customer's text. A behaviour baseline would have shown repeated refunds on one order within days, which is why we ask you to fund it.

</details>

<sub>AGAINST THE OWASP AGENTIC LIST</sub>

## Authority is fully answered; detection is what is missing

<a id="fig-deck-agentic"></a>

![Coverage matrix. Tool misuse and identity and privilege abuse are fully answered. Goal hijack, memory and context poisoning, code execution, supply chain, human-agent trust and rogue agents are partly answered; cascading failures, also partly answered, is left out of the figure. Inter-agent communication does not apply because no registered agent calls another.](draft_files/diagram-2.svg)

Figure 2. Coverage matrix diagram: OWASP agentic risks for the four registered agents

Source: OWASP GenAI Security Project (2025). *OWASP Top 10 for Agentic Applications 2026*. https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/

<details>
<summary>Speaker notes</summary>

The control matrix of April maps the four registered agents to the OWASP Top 10 for Agentic Applications. Cascading failures, also partial, is left off this slide for space. Goal hijack stays partial because the split refunds were a hijack that every block allowed.

</details>

<sub>WHAT WE ASK THE BOARD TO APPROVE</sub>

## Keep the limit, make the pattern mandatory, fund detection

### Keep

- 20-euro limit for executed refunds
- Proposals above it go to staff

### Require

- Reference architecture for every agent that writes
- Registration before production

### Fund

- Behaviour baselines per agent
- In security operations from Q3

Source: DocForge security architecture examples (2026). *Contact-centre agent case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The contact centre asks to raise the limit to 50 euros. We recommend keeping 20 until behaviour baselines are in place: the split refunds showed that the limit is the control that holds when people stop reading.

</details>

## An agent with its staff member's authority, and limits that count totals

Next: behaviour baselines, and every writing agent on the reference architecture
