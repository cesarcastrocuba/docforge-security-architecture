# Delegated authority for the contact-centre agent

This is the brief the security architecture team works from. Facts marked
*(handbook 9.5)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's AI governance board, chaired by the chief risk officer, holds
an inventory of 47 AI systems. A first review of the 12 systems with access to customer
or employee data found 5 whose service accounts could read far more than any user, and
3 whose system prompts contained internal rules or credentials *(handbook 20.1)*. The
AI platform, the retailer's fifth shared platform, provides a model gateway with three
approved models, evaluation services and curated retrieval *(handbook 20.2)*.

The contact centre answers about 95,000 order contacts a month *(assumed, as in the
enterprise architecture cases)*. Its team wants an agent that reads a customer's
orders and case history, drafts replies and proposes refunds, so that staff spend
their time on the contact rather than on six screens. It will be the retailer's first
production agent: an AI system that does not only answer but calls tools that change
things *(handbook 9.5)*.

## 2. Business context and drivers

- **Time per contact.** Staff look up the same facts in the order, payment and
  delivery screens for most contacts *(assumed)*.
- **Refunds are money.** The contact centre issues refunds every day; the agent must
  never be the weak point of that process *(handbook 9.5)*.
- **More agents are coming.** The customer assistant, the analytics copilot and
  others will follow; whatever this agent gets becomes the precedent
  *(assumed)*.

## 3. Current state

| Area | Before the agent |
| --- | --- |
| AI systems with data access | 12 reviewed; 5 with over-broad service accounts; 3 with rules or credentials in the prompt *(handbook 20.1)* |
| Non-human identities | About 9,400, 31% without an owner *(handbook 9.1)* |
| Token exchange | Already used by the order, payment and customer services *(handbook 6.3)* |
| Refund authorization | Externalized to a policy decision point beside the refund service *(handbook 7.2)* |
| Agent pilots | Two prototypes call the order service with its own service account *(assumed)* |

## 4. The problem

*Under whose authority should an agent act when it works for a person, and how can
the retailer make sure that whatever the agent is told by the content it reads, it
can do no more than that person may, within limits the model cannot change?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Attributable actions | Agent actions logged with agent, staff member, parameters and policy decision | all *(handbook 9.5)* |
| Bounded refunds | Refunds the agent executes above the policy limit | none *(handbook 9.5)* |
| Injection is contained | Red-team injections that cause an action the staff member did not confirm | none *(assumed)* |
| One pattern for all agents | Agents with tools that follow the reference architecture | all new agents from 2026 *(assumed)* |

## 6. Scope

In scope: the agent's identity, its delegation from the staff member, its tools and
their authorization, the tool gateway, the agent registry, the audit log and the
response to agent misuse. Out of scope: the AI platform itself, the customer
assistant (its own case) and the contact centre's case management system.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Head of contact centre | Time per contact; refund policy; owns the agent |
| AI platform team | Gateway, tool gateway, registry |
| Identity team | Workload identity, token exchange, actor claims |
| Payments and refund service team | Refund policy decision point and limits |
| AI governance board | Tier of the agent; precedent for later agents |
| Security operations | Detection and response on agent actions |

## 8. Requirements

1. Decide under whose authority the agent acts.
2. Model the threats to the agent, including those catalogued for agentic applications.
3. Describe the identity and tool access architecture every acting agent must follow.
4. State which controls cover agents on the AI platform and which are still gaps.

## 9. Constraints

- The agent reads through existing APIs and gets no copy of customer data; the
  contact centre already reads contact details only through the customer data
  product's re-identification interface, and copies outside the platform are
  being removed *(handbook 14.6)*.
- Refunds above 20 euros are proposed, never executed, by the agent
  *(handbook 9.5)*.
- No public tool servers *(handbook 20.3)*.

## 10. Assumptions and open questions

Dates, volumes, the tools beyond reading orders and proposing refunds, the threat
ratings and the split-refund incident are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. An **architecture decision record** on the agent's authority.
2. A **threat model** of the agent.
3. A **reference architecture** for identity and tool access of acting agents.
4. A **control matrix** for agents on the AI platform.
5. A **presentation** of the first year to the AI governance board.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| ADR 0001 | Requirement 1 |
| Threat model | Requirement 2 |
| Reference architecture | Requirement 3 |
| Control matrix | Requirement 4 |
| Presentation | The first year |

## Trade-offs accepted

Token exchange and a policy check on every tool call took longer than the pilots'
service account, and refunds above 20 euros still need a person *(handbook 9.5)*.

## What happened

Before launch, a red team planted instructions in a customer email to issue a large
refund; the refund policy blocked it and the attempt appeared in the agent audit log
with full context *(handbook 9.5)*. In January 2026 the weekly review of agent actions
found that the 20-euro limit was checked per call, not per order: injected emails had
made the agent issue several small refunds on the same order, for three weeks and on 37
orders, about 900 euros of them fraudulent *(assumed)*.

Two checks had failed. The limit did not add up the refunds on an order, and since
23 January it applies to the order's total. Nor had anything compared the reason given
with the facts: 29 of the 37 deliveries had not been late, and the retailer's own order
system said so. Since 20 February the refund policy checks a claimed delay against the
order's delivery status *(assumed)*. A claim that no system can verify, such as a
damaged item, still rests on the staff member who confirms it.

## Provenance

The figures come from Sections 6.3, 7.2, 9.1, 9.5, 14.6, 20.1, 20.2 and 20.3 of the
*Security Architecture Handbook* v1.14.1. Quillmere and its contact volumes are those of
the enterprise architecture cases.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise AI governance cases*: [The first store agents](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/first-store-agents/index.html)
- *AI systems architecture cases*: [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html)
- *Detection and incident response cases*: [When the agent is the incident](https://cesarcastrocuba.github.io/docforge-detection-response/site/agent-incident/index.html)
- *Enterprise AI governance cases*: [Flows that nobody had ordered](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/flows-built-by-employees/index.html)

## Documents

- [Let the contact-centre agent act for each staff member through token exchange, never with its own privileges](adr/0001-delegated-authority-by-token-exchange/draft.md)
- [Control Matrix: Acting Agents on the AI Platform](control-matrix/draft.md)
- [The agent can do no more than its staff member; the limits must count totals](deck/draft.md)
- [Reference Architecture: Identity and Tool Access for Acting AI Agents](reference-arch/draft.md)
- [Threat Model: Contact-Centre Agent](threat-model/draft.md)

Source: [Security Architecture Handbook (release v1.14.1)](https://cesarcastrocuba.github.io/handbook-security-architecture/manuscript/chapters/ch09-workload-and-machine-identity.html), section 9.5.
