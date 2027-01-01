# Reference Architecture: Identity and Tool Access for Acting AI Agents

*How an agent that acts for a person gets its identity, its delegation, its tools and its limits*

2026-03-20
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This reference architecture describes how an AI agent that acts, meaning one that calls tools which change something, gets its identity, the authority of the person it acts for, its tools and its limits. It generalizes the design of the contact-centre agent, the retailer's first production agent [1], so that every later agent starts from the same blocks rather than from a service account. The customer assistant, the analytics copilot and an IT service desk triage agent follow it [2].

It covers the path from a person's request to a tool's effect: the agent's own identity, delegation, the registry, the tool gateway, the policy decision, confirmation, audit and switch-off. It does not cover:

- the model platform's own security, its gateway and its guardrails, which the AI platform's design covers [3];
- agents that act for a system process without a person, which use their own workload identity with fixed, minimal permissions [1];
- the tools' own business logic, which their owning teams design and test.

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

Delegation follows OAuth 2.0 Token Exchange (RFC 8693) [4]. Version 1.1 maps its conformance criteria to the OWASP Top 10 for Agentic Applications 2026 [5].

<a id="sec-problem_and_context"></a>

# Problem and Context

The review of the 12 AI systems with access to customer or employee data found 5 whose service accounts could read far more than any user and 3 whose system prompts held internal rules or credentials [6]. An agent amplifies both problems, because anything it reads can be an instruction, and whatever authority it holds, an instruction can try to use [6]. The contact-centre agent showed a pattern that holds even when the model is manipulated; the customer assistant reused it for customers within months [2].

**When to use it.** For every agent with a tool that writes, and for every agent that reads personal data on behalf of a person. An agent that only answers from public content needs the model gateway, not this architecture.

<a id="sec-principles_applied"></a>

# Principles Applied

- **The server decides.** An agent is a client whose requests may be shaped by attackers; every action is authorized as if from an untrusted source acting with the agent's delegated authority, no more [1].
- **Whose authority.** An agent acts either for a person, by narrow delegation, or for a system, with its own minimal identity; never a mix [1].
- **Nothing that matters in the prompt.** Limits, rules and credentials live in the identity provider, the registry and the policy decision point, not in the system prompt [6].
- **Limits on totals, not only on calls.** An agent can call a tool many times; a limit that a person reaches once per contact must hold in aggregate [2].
- **Facts from the system of record.** When a write depends on a fact the retailer already holds, the policy decision point reads it there and ignores what the agent or the email says about it [2].

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-overview) shows an acting agent. Everything that limits the agent sits outside the orchestrator and the model.

<a id="fig-overview"></a>

![A person uses the agent orchestrator, which reaches the model only through the model gateway and exchanges the person's token at the delegation service for a short-lived token naming the person and the agent. The orchestrator calls tools only through the tool gateway, which reads the agent's tools and limits from the agent registry, asks the policy decision point before every write, and calls the business APIs with a token exchanged for each, recording every call in the append-only agent audit log shown with them.](draft_files/diagram-1.svg)

Figure 1. Container diagram: An acting agent and the limits around it

Agents that act for customers use the customer identity provider for the exchange and agents that act for staff the workforce one; both put the agent's registered identity in the actor claim [7].

<a id="sec-token"></a>

## The delegated token

<a id="tbl-token"></a>**Table 1.** The delegated token

| Property | Value |
| :--- | :--- |
| Subject | The person, from their live session |
| Actor | The agent's registered workload identity |
| Audience | The tool gateway; the gateway exchanges it again for each API, with that API as audience and the same subject and actor |
| Scopes | One per tool, from the agent's registry entry |
| Lifetime | 5 minutes for agents with money actions, 15 minutes otherwise, as for other tokens of those classes |
| Where it is held | By the orchestrator; never in the model's context or the logs |

The lifetimes follow the retailer's token classes: 5 minutes for payment and administration, 15 minutes for others [8].

<a id="sec-limits"></a>

## Limits

Every write tool has a limit per call and a limit in aggregate, per business object and per period. The contact-centre agent executes refunds of up to 20 euros; since 23 January 2026 the limit applies to the order's total, cumulative across the agent's refunds and the staff member's own [2]. The customer assistant's one voucher per delayed order is the same idea for customers.

A limit bounds the amount; it does not say whether anything is owed. Of the 37 orders with split refunds in January, 29 had arrived on time, and the order service held the dates. Since 20 February 2026 the refund policy refuses a delay refund when the order was not late, as the customer assistant's voucher policy does. Some reasons have no system of record: nobody but the customer knows that a cup arrived broken. For those the limit, the person's confirmation and the sampling of confirmed refunds are the controls, and the tool's owner records that in the registry entry [2].

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 2.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-03 | Data | Agent registry | Records each agent with owner; purpose; risk tier; data classes; tools and scopes; limits; model and prompt versions; whether it runs code or calls other agents; status | AI platform team |
| ABB-08 | Data | Agent audit log | An append-only record of each tool call with agent; principal; parameters; policy decision and result; outside the agent's reach | Security operations |
| ABB-02 | Application | Delegation service | Exchanges the principal's token for one naming the principal as subject and the agent as actor; limited to the tool gateway as audience; minutes of lifetime; scopes from the registry | Identity team |
| ABB-04 | Application | Tool gateway | The only route from an agent to a tool; checks the token against the registry entry and asks the policy decision point before every call that writes; exchanges the delegated token for one per API with the same subject and actor | AI platform team |
| ABB-05 | Application | Policy decision point | Decides each write from the business object's own data; checks the reason against the system of record where one holds the fact; limits by value per call and in aggregate per object and per period | Identity team |
| ABB-07 | Application | Confirmation from parameters | Shows the principal what a write will do using the tool call's parameters; never the model's description of it | Owning product team |
| ABB-09 | Application | Agent switch-off | Disables an agent or one of its tools at the registry and the tool gateway without a release | AI platform team |
| ABB-01 | Technology | Agent workload identity | An identity issued by the platform to each registered agent; it can do nothing on its own except request delegated tokens | Identity team |
| ABB-06 | Technology | Model gateway | The only route to a model; screens inputs and outputs; pins model versions; applies token budgets per principal and in total | AI platform team |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

Each solution building block names a kind of product that the retailer already runs, not a vendor. The prototypes' pattern, an agent calling APIs with a service's own credentials, realises none of the blocks and was retired with the prototypes; an agent found using it fails conformance.

<a id="tbl-reference-sbbs"></a>**Table 3.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Platform workload identity with mutual TLS | ABB-01 | SPIFFE | Current | Identity team |
| SBB-02 | Token exchange at the workforce and customer identity providers | ABB-02 | RFC 8693 | Current | Identity team |
| SBB-03 | Registry in the AI platform catalogue | ABB-03 | — | Current | AI platform team |
| SBB-04 | Internal tool gateway | ABB-04, ABB-09 | — | Current | AI platform team |
| SBB-05 | Policy decision service with sidecars | ABB-05 | — | Current | Identity team |
| SBB-06 | AI platform model gateway | ABB-06 | — | Current | AI platform team |
| SBB-07 | Shared confirmation component | ABB-07 | — | Current | AI platform team |
| SBB-08 | Security log store with an append-only bucket | ABB-08 | — | Current | Security operations |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 4.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-03 | Agent registry | Data | SBB-03 | Current |
| ABB-08 | Agent audit log | Data | SBB-08 | Current |
| ABB-02 | Delegation service | Application | SBB-02 | Current |
| ABB-04 | Tool gateway | Application | SBB-04 | Current |
| ABB-05 | Policy decision point | Application | SBB-05 | Current |
| ABB-07 | Confirmation from parameters | Application | SBB-07 | Current |
| ABB-09 | Agent switch-off | Application | SBB-04 | Current |
| ABB-01 | Agent workload identity | Technology | SBB-01 | Current |
| ABB-06 | Model gateway | Technology | SBB-06 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-key-decisions"></a>**Table 5.** Key decisions

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| ADR 0001: agents act for a person by token exchange with the agent as actor | The person's full session; the agent's own fixed identity | Integration work on identity providers, tool gateway and APIs [1] |
| One tool gateway for all agents | Each agent calls APIs directly | The gateway is a shared dependency; agents stop when it stops |
| The reason for a write checked in the system of record | Trust the reason the agent passes on | The policy decision point depends on the order service; when it cannot read the order, the write is refused |
| Limits in aggregate per business object | Limits per call only | Each tool owner defines the object and the period; the policy decision point keeps state |
| The registry configures the gateway and the delegation policy | Configuration in each agent's code | Registration takes about two days; an unregistered agent cannot act [2] |
| Writes confirmed from parameters | The model describes the action | A confirmation component in each screen that hosts an agent |

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 6.** Quality attributes

| Attribute | Target | Evidence |
| :--- | :--- | :--- |
| Attribution | Every tool call names agent and person | Audit log query; red-team attempts appear with full context [1] |
| Bounded effect | No write beyond its per-call or aggregate limit | Policy decision logs; monthly red team |
| Switch-off | An agent or one of its tools disabled in minutes, without a release | Quarterly switch-off test |
| Latency | Token exchange and policy check add well under a second to a tool call | Tool gateway metrics [2] |
| Change control | No tool, scope, model or prompt change without a registry change and a re-test | Registry history against gateway configuration |

<a id="sec-threats-answered"></a>

# Threats the Design Answers

[Figure 2](#fig-unauthorized) shows how an attacker could get an agent to take an action no one authorized, and which block answers each route.

<a id="fig-unauthorized"></a>

![Attack tree. An attacker makes an agent act without authority by steering it through content it reads, answered by the policy decision point and confirmation from parameters; by repeating small actions, answered by aggregate limits; by stealing its token, answered by keeping the token out of the model and five-minute lifetimes; by adding a tool without review, answered by the registry configuring the gateway; or by calling tools from another workload, answered by mutual TLS and the registered actor.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Make an agent act without authority

Feasibility is rated against the current design, with the controls on each leaf in place. Steering stays high because no control stops a model from being steered; the design bounds the harm instead: a steered agent can still propose a small refund that is not owed, within the limits and in front of a person. Repeating small actions is medium because each tool owner must still define the right aggregate.

<a id="tbl-agentic"></a>**Table 7.** Agentic risks and the blocks that answer them

| OWASP agentic risk (2026) | Building blocks that answer it |
| :--- | :--- |
| ASI01 Agent Goal Hijack | ABB-04, ABB-05, ABB-07 |
| ASI02 Tool Misuse and Exploitation | ABB-04, ABB-05 |
| ASI03 Identity and Privilege Abuse | ABB-01, ABB-02 |
| ASI04 Agentic Supply Chain Vulnerabilities | ABB-03, ABB-06 |
| ASI06 Memory and Context Poisoning | ABB-03 (memory declared and reviewed) |
| ASI09 Human-Agent Trust Exploitation | ABB-07 |
| ASI10 Rogue Agents | ABB-08, ABB-09 |

Unexpected code execution, inter-agent communication and cascading failures are answered by the sandbox and agent-protocol designs of the AI platform when an agent declares them in the registry [9] [5].

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Customer-facing agents** exchange the customer's token at the customer identity provider and confirm writes on the website, as the customer assistant does.
- **Agents that run code**, such as the analytics copilot, add an ephemeral sandbox without network access [9].
- **Agents with memory** between sessions declare it in the registry; the memory has an owner, a retention period and is treated as untrusted input.

<a id="sec-constraints"></a>

# Constraints

- No public tool servers; internal tool servers are registered with owners and pinned versions [9].
- No agent may hold a service account that reaches business APIs directly.
- Writes above a tool's per-call limit go to a person with their own authority; the agent only proposes [1].

<a id="sec-conformance"></a>

# Conformance

An acting agent conforms when:

1. It is registered with an owner, purpose, tier, tools, scopes, limits, model and prompt versions, and whether it runs code, keeps memory or calls other agents.
2. It reaches tools only through the tool gateway, with a token naming the person and the agent, and its token never enters the model's context.
3. Each write tool has a per-call and an aggregate limit in the policy decision point, with refusal tests for repeated and split calls. Where a system of record holds the fact that justifies the write, the policy decision point checks it there, with a refusal test for a false claim.
4. Writes are confirmed from parameters, or the registry records why a write needs no confirmation.
5. Every tool call is in the audit log, and the agent and each tool can be switched off without a release.

The AI platform team checks the five criteria at registration and when a registry entry changes; security architecture samples them each quarter.

<a id="sec-governance"></a>

# Governance

The AI platform team owns the registry and the tool gateway; the identity team owns the delegation service and runs the policy decision point, whose rules belong to each tool's owner, such as the refund service team for refunds. A new tool that writes, or a raised limit, needs the design authority and, for agents in the governance board's higher tiers, the board [2]. This document is reviewed every six months and after any finding in an agent's audit log or red team.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.5: Identity for AI agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch09-workload-and-machine-identity.qmd
2. DocForge security architecture examples (2026). *Contact-centre agent case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.2: Securing models, data and retrieval*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
4. IETF (2020). *RFC 8693: OAuth 2.0 Token Exchange*. https://www.rfc-editor.org/rfc/rfc8693
5. OWASP GenAI Security Project (2025). *OWASP Top 10 for Agentic Applications 2026*. https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.1: The AI threat landscape*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.3: Federation architecture*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch06-identity-architecture.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.4: Session and token architecture*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch06-identity-architecture.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.3: Guardrails, isolation and tool use for agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
