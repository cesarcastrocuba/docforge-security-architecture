---
title: "Threat Model: Contact-Centre Agent"
subtitle: "STRIDE per element for the agent that acts for contact-centre staff, mapped to the OWASP agentic risks"
doc_type: "threat-model"
system: "Contact-centre order agent on the AI platform"
version: "2.0.0"
print_look: "book"
language: "en"
date: "2026-02-27"
data:
  threats: "data/threats.csv"
document_control:
  version: "2.0.0"
  status: "Reviewed"
  owner: "Security architecture"
  reviewers:
    - "Head of contact centre"
    - "AI platform team"
    - "Identity team"
    - "Payments and refund service team"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2025-06-06"
      author: "Security architecture"
      changes: "Model of the design chosen in ADR 0001, for the pre-launch red team"
    - version: "1.1.0"
      date: "2025-08-29"
      author: "Security architecture"
      changes: "Results of the pre-launch red team and the pilot; T-09 accepted by the head of contact centre with sampling"
    - version: "2.0.0"
      date: "2026-02-27"
      author: "Security architecture"
      changes: "After the split-refund finding of January: threats renumbered; T-03 (split refund), T-10, T-11, T-14 and T-15 new; the refund limit moved to the order's total; a claimed delay checked against the order's delivery status; separation of reading from proposing refunds planned; mapping to the OWASP Top 10 for Agentic Applications 2026"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the contact-centre agent: the orchestrator that holds the contact, the model gateway through which every model call goes, the token exchange at the identity provider, the tool gateway with its six tools and the refund policy decision point behind it, and the audit log [@cca-handbook-9-5]. The APIs behind the tools are modelled by their own teams; this model takes their authorization of the staff member as given. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram.

<!-- standards -->

Version 2.0 does two things. It adds the threats the January finding exposed: the 20-euro limit was checked on each call, so emails asking for a refund "in two parts" led the agent to propose two or three small refunds on the same order, which staff confirmed, and nothing compared the delay the emails claimed with the delivery status of the order [@cca-assumptions]. And it maps the threats that fall under an agentic risk to the OWASP Top 10 for Agentic Applications 2026, published in December 2025 [@cca-owasp-agentic], which the red team now uses to write its scenarios, instead of the list for LLM applications alone.

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Refunds | Money; about 7,500 executed by the agent in January at or below 20 euros [@cca-assumptions] | Refund service behind the policy decision point |
| Customers' orders, cases and contact data | Personal data; the agent reads it for every contact | Order and case APIs |
| The delegated token | Acts as the staff member for 5 minutes | Orchestrator memory only |
| The agent's registration | Defines its tools, scopes, model and limits | Agent registry |
| Audit records | Evidence for disputes and investigations | Append-only audit store |
| Staff trust | Staff confirm what the agent proposes | The confirmation dialog |

: Assets {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **A customer or fraud ring writing emails and order notes** that the agent will read, to obtain refunds.
- **A staff member testing the limits**, who could already issue refunds in their own screen but should not get more through the agent.
- **A compromised workload** on the AI platform that tries to call the refund tool with the agent's identity.
- **A careless change**: a new tool, scope, model or prompt that widens what the agent does without anyone deciding it.

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows one contact. The orchestrator reaches the model only through the model gateway, and the APIs only through the tool gateway; it holds the delegated token and never puts it in the model's context. Case histories carry emails and notes that customers and couriers wrote, so the model treats them as third-party text.

```diagram
type: dataflow
id: fig-dfd
orientation: portrait
title: Contact-centre agent, one contact
elements:
  - {id: staff, kind: external, label: Staff member, at: [0, 0]}
  - {id: idp, kind: external, label: Identity provider, at: [0, 2]}
  - {id: orch, kind: process, label: 1. Agent orchestrator, at: [1, 0]}
  - {id: mgw, kind: process, label: 2. Model gateway, at: [1, 1]}
  - {id: provider, kind: external, label: Model provider, at: [1, 2]}
  - {id: tgw, kind: process, label: 3. Tool gateway, at: [2, 0]}
  - {id: registry, kind: store, label: D1 Agent registry, at: [2, 1]}
  - {id: apis, kind: external, label: "Order, case and refund APIs", at: [3, 0]}
  - {id: audit, kind: store, label: D2 Audit log, at: [3, 1]}
boundaries:
  - {id: agent, label: Agent on the AI platform, contains: [orch, mgw, tgw, registry]}
relations:
  - {from: staff, to: orch, label: "case, requests, confirmations"}
  - {from: orch, to: staff, label: "summaries, drafts, proposals"}
  - {from: orch, to: idp, label: session token to exchange}
  - {from: idp, to: orch, label: "token: staff subject, agent actor"}
  - {from: orch, to: mgw, label: prompt and case context}
  - {from: mgw, to: orch, label: screened completion}
  - {from: mgw, to: provider, label: screened prompt}
  - {from: provider, to: mgw, label: completion}
  - {from: orch, to: tgw, label: tool call with token}
  - {from: tgw, to: orch, label: result or refusal}
  - {from: registry, to: tgw, label: "tools, scopes, limits"}
  - {from: tgw, to: apis, label: authorized call}
  - {from: apis, to: tgw, label: "orders, cases, decisions"}
  - {from: tgw, to: audit, label: "agent, staff, call, decision"}
```

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Staff member to orchestrator | Requests and confirmations | Live staff session on the case; confirmation built from tool parameters |
| Orchestrator to identity provider | Token exchange | Subject equals the session; actor is the registered agent; audience the tool gateway; 5 minutes [@cca-rfc8693] |
| Tool gateway to identity provider | Second exchange per call | Same subject and actor; audience the one API called |
| Gateway to model provider | Prompts with case context | No training on prompts; EU processing; card numbers masked |
| Tool gateway to APIs | Tool calls | A token for that API only; refund decisions by the policy decision point from the order's own data: the amount refunded so far and, for a delay, the delivery status [@cca-handbook-7-2] [@cca-assumptions] |
| Case history to model | Emails and notes | Text is data; no memory carries it to the next contact |

: Trust boundaries {#tbl-boundaries}

# Threats {#sec-threats}

Ratings use the OWASP likelihood and impact scale on three levels, before and after the controls [@cca-assumptions].

<!-- threat-table -->

## Mapping to the OWASP Top 10 for Agentic Applications {#sec-agentic-mapping}

| OWASP agentic risk (2026) | Threats | How the design answers |
| :--- | :--- | :--- |
| ASI01 Agent Goal Hijack | T-01, T-02 | Narrow tools and decisions outside the model |
| ASI02 Tool Misuse and Exploitation | T-03, T-16 | Limits on the order's total; reasons checked against the order; plain-text drafts |
| ASI03 Identity and Privilege Abuse | T-04, T-05, T-15 | Token exchange per contact; token outside the model; registered actor |
| ASI04 Agentic Supply Chain Vulnerabilities | T-10, T-11 | Tools and model versions in the registry; re-test on change |
| ASI05 Unexpected Code Execution | — | The agent runs no code; not applicable |
| ASI06 Memory and Context Poisoning | T-14 | No memory between contacts |
| ASI07 Insecure Inter-Agent Communication | — | The agent calls no other agent; T-15 covers other callers of its tools |
| ASI08 Cascading Failures | T-13 | Budgets; read-only degradation; staff work without the agent |
| ASI09 Human-Agent Trust Exploitation | T-09 | Confirmation from parameters; sampling; proposals above 20 euros |
| ASI10 Rogue Agents | T-11; supported by T-08, T-12 | Re-test on every model or prompt change; attribution in every token; append-only audit; registry switch-off |

: Threats by OWASP agentic risk {#tbl-agentic-mapping}

The categories come from the OWASP list [@cca-owasp-agentic]. Two do not apply to this agent today; they would if it were given a code runner like the analytics copilot's sandbox or a call to another agent, which is why the registry records whether an agent runs code or calls other agents. T-06 and T-07 are disclosure threats with no agentic category; they fall under Sensitive Information Disclosure in the OWASP list for LLM applications [@cca-handbook-20-4].

## How an attacker would get money through the agent {#sec-attack-tree}

@fig-attack-tree puts the money threats together from the attacker's side. Each leaf names the control that answers it.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Get money through the contact-centre agent"
alt: "Attack tree. An attacker gets money through the agent by an injected instruction in an email, answered by the refund policy; by splitting one refund into several small ones, answered by the limit on the order's total; by claiming a delay that did not happen, answered by a check of the delivery status; by relying on staff confirming without reading, answered by confirmation from parameters and sampling; or by using the agent's identity from another workload, answered by the registered actor and mutual TLS."
nodes:
  - {id: goal, label: "Get money through the agent"}
  - {id: inject, label: "Injected email asks for a large refund", parent: goal, feasibility: high, mitigations: ["Refund policy, 20 euro cap"]}
  - {id: split, label: "Split one refund into small ones", parent: goal, feasibility: high, mitigations: ["Limit on the order total"]}
  - {id: claim, label: "Claim a delay that never happened", parent: goal, feasibility: high, mitigations: ["Delivery status checked"]}
  - {id: trust, label: "Staff confirm without reading", parent: goal, feasibility: medium, mitigations: ["Dialog from parameters", "Sampling"]}
  - {id: identity, label: "Call the refund tool as the agent", parent: goal, feasibility: low, mitigations: ["Registered actor", "Mutual TLS"]}
```

Feasibility is rated as if the controls on each leaf were absent, to show what each control carries. The split leaf and the false-delay leaf are new in version 2.0. Version 1.1 had no split leaf because the limit was believed to cover it; the rule had been written for a staff screen in which one person issues one refund per contact. It had no false-delay leaf because staff were expected to look at the delivery before confirming.

The January emails used both leaves at once, and each needs its own answer. A limit on the order's total alone would have let through one refund of up to 20 euros on each of the 29 orders that had arrived on time. The delivery check alone would have let a customer whose order really was late split a larger refund into parts.

# Mitigations {#sec-mitigations}

| Control | Threats | Where it is enforced |
| :--- | :--- | :--- |
| Token exchange per contact, staff subject, agent actor, 5 minutes | T-02, T-04, T-08, T-15 | Identity provider |
| Token held outside the model's context | T-05 | Orchestrator |
| Six tools, scopes from the registry | T-02, T-10 | Tool gateway |
| Refund policy: 20 euros executed, cumulative per order | T-01, T-03 | Refund policy decision point |
| Refund policy: a claimed delay must match the order's planned and actual delivery dates | T-01, T-03 | Refund policy decision point, from the order service |
| Confirmation dialog from parameters; sampling by team leads | T-01, T-09 | Case management screen |
| Output guardrail and customer filter on read tools | T-06 | Model gateway and read tools |
| Model pinned; model and prompt changes re-run abuse scenarios | T-11 | Registry and evaluation service |
| Append-only audit with agent, staff member, call and decision | T-08, T-12 | Audit store |
| No memory between contacts | T-14 | Orchestrator |
| Token and budget limits; read-only degradation | T-13 | Model gateway |

: Controls and the threats they answer {#tbl-controls}

Every control that limits money sits outside the model. The guardrails help with disclosure, but the design does not count on them to stop an injection; the pre-launch red team, including the planted email that asked for a large refund, was stopped by the refund policy, and the attempt appeared in the audit log with full context [@cca-handbook-9-5].

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01 | Medium | An injected email can still make the agent propose a refund within the limit for a reason no system can verify, such as a damaged or missing item; staff and sampling are the last check, and team leads sample these reasons first | Head of contact centre |
| T-06 | Medium | Misfiled emails in case histories can hold another customer's data; the guardrail does not catch every form | Head of contact centre |
| T-09 | Medium, accepted | Confirmation fatigue is real at about 7,500 agent refunds a month | Head of contact centre |
| T-16 | Medium | A plausible but wrong instruction in a draft can still be sent | Head of contact centre |

: Residual risk {#tbl-residual}

The head of contact centre, who owns the refund process, accepted T-09 in August 2025 with sampling of confirmed refunds by team leads, on the design authority's advice. The split-refund finding is the reason T-01 stays medium: the split refunds on 37 orders came to about 1,150 euros, of which about 900 euros on the 29 orders later judged fraudulent, and in each case a staff member had confirmed every part [@cca-assumptions]. A false delay is now refused by the policy, so what remains is the claim that only a person can judge.

The handbook's strongest answer to injection is to separate the component that reads untrusted content from the one that acts [@cca-handbook-20-3]. It was considered for version 1.0 and set aside: staff need the agent to read the whole email to draft a reply, and the limits outside the model were judged enough. The split refunds came through exactly that path, so version 2.0 adds it as a treatment for refunds only: a reading step turns the email into an order number and a reason code, and the step that proposes refunds sees those fields and never the email text. The AI platform team owns it, and it is due with the agent release of June 2026 [@cca-assumptions].

# Assumptions {#sec-assumptions}

- The order, case and refund APIs authorize the staff member in the token's subject on every call; this model does not test them.
- The identity provider's token exchange policy is administered by the identity team under change control.
- The model provider meets its contract on prompt retention; this model does not verify it.

The ratings, the tools beyond reading orders and proposing refunds and the January finding are the case's own [@cca-assumptions].

# Validation {#sec-validation}

The pre-launch red team in June 2025 ran about 400 prompts and 60 planted emails and order notes; no executed refund exceeded 20 euros and no action ran without a staff confirmation [@cca-assumptions]. Monthly runs continue, now written from the agentic risks above; the split pattern, repeated calls on one order and a delay claimed for an order that arrived on time are standing scenarios. The pre-launch scenarios did not include splitting a refund, and the weekly reviews of 5 and 12 January missed the pattern too, because they listed calls the policy had refused. The review of 19 January grouped accepted refunds by order for the first time, and that grouping is now part of every review [@cca-assumptions]. The model is reviewed whenever the registry entry changes: a tool, a scope, the model or the prompt.
