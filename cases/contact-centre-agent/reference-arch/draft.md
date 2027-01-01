---
title: "Reference Architecture: Identity and Tool Access for Acting AI Agents"
doc_type: reference-arch
subtitle: "How an agent that acts for a person gets its identity, its delegation, its tools and its limits"
name: "Acting agent"
domain:
  - application
  - data
  - technology
version: "1.1.0"
status: approved
owner: "Security architecture"
review_date: "2026-09-18"
print_look: "book"
language: en
date: "2026-03-20"
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Security architecture"
  reviewers:
    - "AI platform team"
    - "Identity team"
    - "Head of contact centre"
    - "Customer assistant team"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2025-10-24"
      author: "Security architecture"
      changes: "Building blocks and conformance criteria generalized from the contact-centre agent, for the customer assistant and the agents that follow"
    - version: "1.1.0"
      date: "2026-03-20"
      author: "Security architecture"
      changes: "After the split-refund finding: limits in aggregate per business object; the reason for a write checked against the system of record where one holds the fact; registry records code execution and calls to other agents; conformance mapped to the OWASP agentic risks"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture describes how an AI agent that acts, meaning one that calls tools which change something, gets its identity, the authority of the person it acts for, its tools and its limits. It generalizes the design of the contact-centre agent, the retailer's first production agent [@cca-handbook-9-5], so that every later agent starts from the same blocks rather than from a service account. The customer assistant, the analytics copilot and an IT service desk triage agent follow it [@cca-assumptions].

It covers the path from a person's request to a tool's effect: the agent's own identity, delegation, the registry, the tool gateway, the policy decision, confirmation, audit and switch-off. It does not cover:

- the model platform's own security, its gateway and its guardrails, which the AI platform's design covers [@cca-handbook-20-2];
- agents that act for a system process without a person, which use their own workload identity with fixed, minimal permissions [@cca-handbook-9-5];
- the tools' own business logic, which their owning teams design and test.

<!-- standards -->

Delegation follows OAuth 2.0 Token Exchange (RFC 8693) [@cca-rfc8693]. Version 1.1 maps its conformance criteria to the OWASP Top 10 for Agentic Applications 2026 [@cca-owasp-agentic].

# Problem and Context {#sec-problem_and_context}

The review of the 12 AI systems with access to customer or employee data found 5 whose service accounts could read far more than any user and 3 whose system prompts held internal rules or credentials [@cca-handbook-20-1]. An agent amplifies both problems, because anything it reads can be an instruction, and whatever authority it holds, an instruction can try to use [@cca-handbook-20-1]. The contact-centre agent showed a pattern that holds even when the model is manipulated; the customer assistant reused it for customers within months [@cca-assumptions].

**When to use it.** For every agent with a tool that writes, and for every agent that reads personal data on behalf of a person. An agent that only answers from public content needs the model gateway, not this architecture.

# Principles Applied {#sec-principles_applied}

- **The server decides.** An agent is a client whose requests may be shaped by attackers; every action is authorized as if from an untrusted source acting with the agent's delegated authority, no more [@cca-handbook-9-5].
- **Whose authority.** An agent acts either for a person, by narrow delegation, or for a system, with its own minimal identity; never a mix [@cca-handbook-9-5].
- **Nothing that matters in the prompt.** Limits, rules and credentials live in the identity provider, the registry and the policy decision point, not in the system prompt [@cca-handbook-20-1].
- **Limits on totals, not only on calls.** An agent can call a tool many times; a limit that a person reaches once per contact must hold in aggregate [@cca-assumptions].
- **Facts from the system of record.** When a write depends on a fact the retailer already holds, the policy decision point reads it there and ignores what the agent or the email says about it [@cca-assumptions].

# Architecture Overview {#sec-architecture_overview}

@fig-overview shows an acting agent. Everything that limits the agent sits outside the orchestrator and the model.

```diagram
type: c4-container
id: fig-overview
title: "An acting agent and the limits around it"
alt: "A person uses the agent orchestrator, which reaches the model only through the model gateway and exchanges the person's token at the delegation service for a short-lived token naming the person and the agent. The orchestrator calls tools only through the tool gateway, which reads the agent's tools and limits from the agent registry, asks the policy decision point before every write, and calls the business APIs with a token exchanged for each, recording every call in the append-only agent audit log shown with them."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: platform, label: "AI platform", contains: [orch, mgw, tgw, registry]}
elements:
  - {id: person, kind: person, label: "Person", description: "Staff member or customer; confirms writes", at: [0, 0]}
  - {id: orch, kind: container, label: "Agent orchestrator", technology: "Own workload identity", description: "Holds the token; never shows it to the model", at: [0, 1]}
  - {id: mgw, kind: container, label: "Model gateway", technology: "Guardrails, budgets", description: "Every model call", at: [0, 2]}
  - {id: idp, kind: system, external: true, label: "Delegation service", description: "Token exchange: person subject, agent actor", at: [0, 3]}
  - {id: registry, kind: container, label: "Agent registry", technology: "Catalogue", description: "Tools, scopes, limits, versions", at: [1, 2]}
  - {id: tgw, kind: container, label: "Tool gateway", technology: "mTLS, token checks", description: "Only route to tools", at: [1, 1]}
  - {id: pdp, kind: system, external: true, label: "Policy decision point", description: "Per call and aggregate limits", at: [1, 0]}
  - {id: apis, kind: system, external: true, label: "Business APIs, audit log", description: "Authorize; record calls", at: [1, 3]}
relations:
  - {from: person, to: orch, label: "Requests, confirmations", technology: "HTTPS"}
  - {from: orch, to: mgw, label: "Model calls", technology: "Gateway API"}
  - {from: orch, to: idp, label: "Exchanges token", technology: "RFC 8693"}
  - {from: orch, to: tgw, label: "Tool calls with token", technology: "mTLS"}
  - {from: registry, to: tgw, label: "Tools and limits", technology: "Configuration"}
  - {from: tgw, to: pdp, label: "Asks", technology: "AuthZ API"}
  - {from: tgw, to: apis, label: "Authorized calls", technology: "HTTPS"}
```

Agents that act for customers use the customer identity provider for the exchange and agents that act for staff the workforce one; both put the agent's registered identity in the actor claim [@cca-handbook-6-3].

## The delegated token {#sec-token}

| Property | Value |
| :--- | :--- |
| Subject | The person, from their live session |
| Actor | The agent's registered workload identity |
| Audience | The tool gateway; the gateway exchanges it again for each API, with that API as audience and the same subject and actor |
| Scopes | One per tool, from the agent's registry entry |
| Lifetime | 5 minutes for agents with money actions, 15 minutes otherwise, as for other tokens of those classes |
| Where it is held | By the orchestrator; never in the model's context or the logs |

: The delegated token {#tbl-token}

The lifetimes follow the retailer's token classes: 5 minutes for payment and administration, 15 minutes for others [@cca-handbook-6-4].

## Limits {#sec-limits}

Every write tool has a limit per call and a limit in aggregate, per business object and per period. The contact-centre agent executes refunds of up to 20 euros; since 23 January 2026 the limit applies to the order's total, cumulative across the agent's refunds and the staff member's own [@cca-assumptions]. The customer assistant's one voucher per delayed order is the same idea for customers.

A limit bounds the amount; it does not say whether anything is owed. Of the 37 orders with split refunds in January, 29 had arrived on time, and the order service held the dates. Since 20 February 2026 the refund policy refuses a delay refund when the order was not late, as the customer assistant's voucher policy does. Some reasons have no system of record: nobody but the customer knows that a cup arrived broken. For those the limit, the person's confirmation and the sampling of confirmed refunds are the controls, and the tool's owner records that in the registry entry [@cca-assumptions].

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

Each solution building block names a kind of product that the retailer already runs, not a vendor. The prototypes' pattern, an agent calling APIs with a service's own credentials, realises none of the blocks and was retired with the prototypes; an agent found using it fails conformance.

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| ADR 0001: agents act for a person by token exchange with the agent as actor | The person's full session; the agent's own fixed identity | Integration work on identity providers, tool gateway and APIs [@cca-handbook-9-5] |
| One tool gateway for all agents | Each agent calls APIs directly | The gateway is a shared dependency; agents stop when it stops |
| The reason for a write checked in the system of record | Trust the reason the agent passes on | The policy decision point depends on the order service; when it cannot read the order, the write is refused |
| Limits in aggregate per business object | Limits per call only | Each tool owner defines the object and the period; the policy decision point keeps state |
| The registry configures the gateway and the delegation policy | Configuration in each agent's code | Registration takes about two days; an unregistered agent cannot act [@cca-assumptions] |
| Writes confirmed from parameters | The model describes the action | A confirmation component in each screen that hosts an agent |

: Key decisions {#tbl-key-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Evidence |
| :--- | :--- | :--- |
| Attribution | Every tool call names agent and person | Audit log query; red-team attempts appear with full context [@cca-handbook-9-5] |
| Bounded effect | No write beyond its per-call or aggregate limit | Policy decision logs; monthly red team |
| Switch-off | An agent or one of its tools disabled in minutes, without a release | Quarterly switch-off test |
| Latency | Token exchange and policy check add well under a second to a tool call | Tool gateway metrics [@cca-assumptions] |
| Change control | No tool, scope, model or prompt change without a registry change and a re-test | Registry history against gateway configuration |

: Quality attributes {#tbl-quality}

# Threats the Design Answers {#sec-threats-answered}

@fig-unauthorized shows how an attacker could get an agent to take an action no one authorized, and which block answers each route.

```diagram
type: attack-tree
id: fig-unauthorized
title: "Make an agent act without authority"
alt: "Attack tree. An attacker makes an agent act without authority by steering it through content it reads, answered by the policy decision point and confirmation from parameters; by repeating small actions, answered by aggregate limits; by stealing its token, answered by keeping the token out of the model and five-minute lifetimes; by adding a tool without review, answered by the registry configuring the gateway; or by calling tools from another workload, answered by mutual TLS and the registered actor."
nodes:
  - {id: goal, label: "Make an agent act without authority"}
  - {id: steer, label: "Steer it through content", parent: goal, feasibility: high, mitigations: ["Policy decision point", "Confirmation"]}
  - {id: repeat, label: "Repeat small actions", parent: goal, feasibility: medium, mitigations: ["Aggregate limits"]}
  - {id: token, label: "Steal its token", parent: goal, feasibility: low, mitigations: ["Token outside the model"]}
  - {id: tool, label: "Add a tool without review", parent: goal, feasibility: low, mitigations: ["Registry configures gateway"]}
  - {id: other, label: "Call tools from another workload", parent: goal, feasibility: low, mitigations: ["mTLS, registered actor"]}
```

Feasibility is rated against the current design, with the controls on each leaf in place. Steering stays high because no control stops a model from being steered; the design bounds the harm instead: a steered agent can still propose a small refund that is not owed, within the limits and in front of a person. Repeating small actions is medium because each tool owner must still define the right aggregate.

| OWASP agentic risk (2026) | Building blocks that answer it |
| :--- | :--- |
| ASI01 Agent Goal Hijack | ABB-04, ABB-05, ABB-07 |
| ASI02 Tool Misuse and Exploitation | ABB-04, ABB-05 |
| ASI03 Identity and Privilege Abuse | ABB-01, ABB-02 |
| ASI04 Agentic Supply Chain Vulnerabilities | ABB-03, ABB-06 |
| ASI06 Memory and Context Poisoning | ABB-03 (memory declared and reviewed) |
| ASI09 Human-Agent Trust Exploitation | ABB-07 |
| ASI10 Rogue Agents | ABB-08, ABB-09 |

: Agentic risks and the blocks that answer them {#tbl-agentic}

Unexpected code execution, inter-agent communication and cascading failures are answered by the sandbox and agent-protocol designs of the AI platform when an agent declares them in the registry [@cca-handbook-20-3] [@cca-owasp-agentic].

# Variations and Options {#sec-variations_and_options}

- **Customer-facing agents** exchange the customer's token at the customer identity provider and confirm writes on the website, as the customer assistant does.
- **Agents that run code**, such as the analytics copilot, add an ephemeral sandbox without network access [@cca-handbook-20-3].
- **Agents with memory** between sessions declare it in the registry; the memory has an owner, a retention period and is treated as untrusted input.

# Constraints {#sec-constraints}

- No public tool servers; internal tool servers are registered with owners and pinned versions [@cca-handbook-20-3].
- No agent may hold a service account that reaches business APIs directly.
- Writes above a tool's per-call limit go to a person with their own authority; the agent only proposes [@cca-handbook-9-5].

# Conformance {#sec-conformance}

An acting agent conforms when:

1. It is registered with an owner, purpose, tier, tools, scopes, limits, model and prompt versions, and whether it runs code, keeps memory or calls other agents.
2. It reaches tools only through the tool gateway, with a token naming the person and the agent, and its token never enters the model's context.
3. Each write tool has a per-call and an aggregate limit in the policy decision point, with refusal tests for repeated and split calls. Where a system of record holds the fact that justifies the write, the policy decision point checks it there, with a refusal test for a false claim.
4. Writes are confirmed from parameters, or the registry records why a write needs no confirmation.
5. Every tool call is in the audit log, and the agent and each tool can be switched off without a release.

The AI platform team checks the five criteria at registration and when a registry entry changes; security architecture samples them each quarter.

# Governance {#sec-governance}

The AI platform team owns the registry and the tool gateway; the identity team owns the delegation service and runs the policy decision point, whose rules belong to each tool's owner, such as the refund service team for refunds. A new tool that writes, or a raised limit, needs the design authority and, for agents in the governance board's higher tiers, the board [@cca-assumptions]. This document is reviewed every six months and after any finding in an agent's audit log or red team.
