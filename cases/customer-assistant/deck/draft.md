# The assistant acts only for its customer; content is what failed

*Six months of the customer assistant: security results*

Security architecture · 2026-09-25
# The assistant acts only for its customer; content is what failed

<sub>AI GOVERNANCE BOARD</sub>

Six months of the customer assistant: security results

<details>
<summary>Speaker notes</summary>

Last November this board was consulted on a customer assistant that can act on orders and vouchers. This is what its controls did in that time, the one incident that cost money, and what we ask you to keep.

</details>

## What we built

An agent that acts, with its limits outside the model

<sub>THE DECISION OF NOVEMBER 2025</sub>

## We chose the constrained agent over the two simpler options

| | Answers only | Broad agent | Constrained agent |
|:--- |:--- |:--- |:--- |
| Resolves order questions | No | Yes | Yes |
| Access | Public policies | Any customer's orders | The customer's own token |
| Effect of an injection | Wrong answer | Any order read or changed | Bounded by tools and policy |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd

<details>
<summary>Speaker notes</summary>

The constrained agent took about five months and about 450,000 euros, including red teaming and contact centre integration. Some requests go to staff instead of being resolved.

</details>

<sub>WHERE EACH RULE IS ENFORCED</sub>

## Every rule that matters is outside the model

### Identity

- The customer's own token
- Orders API returns their orders only

### Actions

- Tool gateway: four tools, no refunds
- Voucher amounts set by the policy engine

### Content

- Third-party text summarized without tools
- Customer index from the policy set

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd

<details>
<summary>Speaker notes</summary>

The guardrails at the gateway are the only control in the model's path. They help, but nothing depends on them alone.

</details>

## Six months of results

Useful, within budget, and tested every month

<sub>TARGETS SET BEFORE LAUNCH</sub>

## Red-team targets met; staff codes leaked from content

| Measure | Target | Result |
|:--- |:--- |:--- |
| Unauthorized actions in red team tests | None | None |
| Disclosures in production | None | Staff codes, 38,000 euros |
| Order contacts resolved without staff | About a third | About 34% |
| Model cost per conversation on peak days | Within budget | Within budget |
| New guardrail bypasses in monthly runs | Fixed | Two, both fixed |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd

<details>
<summary>Speaker notes</summary>

Before launch the guardrails blocked about 88% of about 1,200 attack prompts; none of the rest caused an unauthorized action or disclosure. The two later bypasses produced off-topic answers and nothing more.

</details>

## The weekend of the goodwill codes

A staff document in the customer index

<sub>5 TO 8 JUNE</sub>

## Customers found staff codes on Saturday; we saw it on Monday

<a id="fig-deck-codes"></a>

![Timeline of the incident. On Friday a staff-only goodwill guide is published without an audience label and the nightly build adds it to the customer index. On Saturday a customer asking about staff goodwill codes receives codes, and the question spreads on social media. On Monday morning voucher redemption monitoring flags the spike; the codes are revoked and the guide removed, and the index is rebuilt in the afternoon.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: The goodwill-code weekend

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd

<details>
<summary>Speaker notes</summary>

About 2,100 codes were redeemed over the weekend, costing about 38,000 euros. The times on the timeline are the case's illustrative reconstruction, listed with its assumptions. The assistant did exactly what it was built to do: it answered from its index. The index held the wrong document.

</details>

<sub>WHY IT HAPPENED AND WHAT CHANGED</sub>

## A missing label put a staff guide in front of customers

### Cause

- Guide added to the shared policy set
- No audience label, so it was indexed

### Content

- Audience label mandatory
- Unlabelled documents in no index

### Codes and detection

- Discretionary codes in a staff tool
- Two people open a document to customers
- Redemption alerts at any hour

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.6: Securing the customer service assistant*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd

<details>
<summary>Speaker notes</summary>

The handbook's fix puts canary phrases in staff-only content. A missing label, the June failure, now keeps a document out of every index. A wrong label is the next failure to expect, so every new document carries a canary phrase until a second person approves it for customers, and the index pipeline refuses any document that still has one. Redemption monitoring took until Monday to flag the spike; it now alerts on call at any hour when redemptions pass a threshold.

</details>

<sub>WHAT THE SIX MONTHS TAUGHT US</sub>

## Identity and code held; content is the soft spot

### What held

- No order outside the customer's own
- No voucher outside policy amounts

### What failed twice

- March: acquired business's policy indexed
- June: unlabelled staff guide indexed

### The lesson

- Content owners decide what customers see
- They need the same discipline as code

Source: DocForge security architecture examples (2026). *Customer assistant case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/customer-assistant/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Both incidents came from what was put in the index, not from the model or the tools. The March incident gave some customers the acquired business's longer return period because its documents were still indexed.

</details>

<sub>WHAT WE ASK THE BOARD TO APPROVE</sub>

## Keep the tests monthly and make content owners accountable

### Red team and detection

- Monthly runs continue, results each quarter
- Weekend alerting on redemptions

### Content

- Head of customer operations owns audience labels
- Index sources reviewed each quarter

### New tools

- Each new tool through this board
- Threat model, impact assessment and DPIA first

Source: DocForge security architecture examples (2026). *Customer assistant case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/customer-assistant/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The next tool the business wants is address changes for undelivered parcels. It would be the first tool that changes data a fraudster values, so we ask that it comes here before it is built, with its threat model, the AI system impact assessment that the assistant still lacks and the DPIA updated with both. The platform's control matrix sets the last two as a condition for any new write tool.

</details>

## A useful assistant that cannot act outside its customer

Next: content discipline, and the address-change tool through this board
