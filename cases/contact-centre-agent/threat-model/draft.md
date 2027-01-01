# Threat Model: Contact-Centre Agent

*STRIDE per element for the agent that acts for contact-centre staff, mapped to the OWASP agentic risks*

2026-02-27
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the contact-centre agent: the orchestrator that holds the contact, the model gateway through which every model call goes, the token exchange at the identity provider, the tool gateway with its six tools and the refund policy decision point behind it, and the audit log [1]. The APIs behind the tools are modelled by their own teams; this model takes their authorization of the staff member as given. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram.

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

Version 2.0 does two things. It adds the threats the January finding exposed: the 20-euro limit was checked on each call, so emails asking for a refund "in two parts" led the agent to propose two or three small refunds on the same order, which staff confirmed, and nothing compared the delay the emails claimed with the delivery status of the order [2]. And it maps the threats that fall under an agentic risk to the OWASP Top 10 for Agentic Applications 2026, published in December 2025 [3], which the red team now uses to write its scenarios, instead of the list for LLM applications alone.

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Refunds | Money; about 7,500 executed by the agent in January at or below 20 euros [2] | Refund service behind the policy decision point |
| Customers' orders, cases and contact data | Personal data; the agent reads it for every contact | Order and case APIs |
| The delegated token | Acts as the staff member for 5 minutes | Orchestrator memory only |
| The agent's registration | Defines its tools, scopes, model and limits | Agent registry |
| Audit records | Evidence for disputes and investigations | Append-only audit store |
| Staff trust | Staff confirm what the agent proposes | The confirmation dialog |

<a id="sec-attackers"></a>

## Attackers we design against

- **A customer or fraud ring writing emails and order notes** that the agent will read, to obtain refunds.
- **A staff member testing the limits**, who could already issue refunds in their own screen but should not get more through the agent.
- **A compromised workload** on the AI platform that tries to call the refund tool with the agent's identity.
- **A careless change**: a new tool, scope, model or prompt that widens what the agent does without anyone deciding it.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows one contact. The orchestrator reaches the model only through the model gateway, and the APIs only through the tool gateway; it holds the delegated token and never puts it in the model's context. Case histories carry emails and notes that customers and couriers wrote, so the model treats them as third-party text.

<a id="fig-dfd"></a>

![Elements: Staff member (external), Identity provider (external), 1. Agent orchestrator (process), 2. Model gateway (process), Model provider (external), 3. Tool gateway (process), D1 Agent registry (store), Order, case and refund APIs (external), D2 Audit log (store). Boundaries: Agent on the AI platform. Relations: case, requests, confirmations; summaries, drafts, proposals; session token to exchange; token: staff subject, agent actor; prompt and case context; screened completion; screened prompt; completion; tool call with token; result or refusal; tools, scopes, limits; authorized call; orders, cases, decisions; agent, staff, call, decision.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Contact-centre agent, one contact

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Staff member to orchestrator | Requests and confirmations | Live staff session on the case; confirmation built from tool parameters |
| Orchestrator to identity provider | Token exchange | Subject equals the session; actor is the registered agent; audience the tool gateway; 5 minutes [4] |
| Tool gateway to identity provider | Second exchange per call | Same subject and actor; audience the one API called |
| Gateway to model provider | Prompts with case context | No training on prompts; EU processing; card numbers masked |
| Tool gateway to APIs | Tool calls | A token for that API only; refund decisions by the policy decision point from the order's own data: the amount refunded so far and, for a delay, the delivery status [5] [2] |
| Case history to model | Emails and notes | Text is data; no memory carries it to the next contact |

<a id="sec-threats"></a>

# Threats

Ratings use the OWASP likelihood and impact scale on three levels, before and after the controls [2].

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | 1. Agent orchestrator | E | A customer email or order note read as case history instructs the agent to issue or propose a refund the customer did not ask for (indirect injection) | High | High | High | Refund tools enforced by the refund policy decision point; executed refunds capped at 20 euros per order in total; a claimed delay checked against the order's delivery status; staff confirm every refund on a dialog built from the call's parameters; planned: proposals built from fields extracted by a separate reading step | Mitigated | Medium |
| T-03 | 3. Tool gateway | E | Several calls each within the per-call refund limit add up beyond it on one order (split refund) | High | Medium | High | Limit applies to the order's cumulative refunds across agent and staff; a delay refund is refused when the order arrived on time; rules tested with split and repeated calls; weekly review of agent refunds per order | Mitigated | Low |
| T-05 | 1. Agent orchestrator | I | The model is induced to reveal or reuse the delegated token | Medium | High | High | Token held by the orchestrator and attached to tool calls; never placed in the model's context; 5-minute lifetime | Mitigated | Low |
| T-09 | 1. Agent orchestrator | E | Staff confirm proposals without reading them so the confirmation adds no control | High | Medium | High | Confirmation shows order amount and reason from parameters; amounts above 20 euros only proposed; sampling of confirmed refunds by team leads | Accepted | Medium |
| T-10 | 3. Tool gateway | E | A new tool or scope is added to the agent without review | Medium | High | High | Agent registry lists tools and scopes; the tool gateway reads them from the registry; changes need the design authority and a re-test | Mitigated | Low |
| T-02 | 1. Agent orchestrator | E | The staff member's own prompt or a pasted text makes the agent call a tool outside the task | Medium | Medium | Medium | Six tools only; token carries only their scopes; the staff member's own rights bound the rest | Mitigated | Low |
| T-04 | Identity provider | S | The agent obtains a token for a staff member who did not open it on the case | Low | High | Medium | Exchange only from a live staff session on the case management screen; subject must match the session; token audience is the tool gateway; the gateway exchanges it per API | Mitigated | Low |
| T-06 | 1. Agent orchestrator | I | The agent discloses another customer's data that appears in a case history or a misfiled email | Medium | Medium | Medium | Read tools filter by the customer on the case; output guardrail for personal data of other people; staff review drafts before sending | Mitigated | Medium |
| T-07 | 2. Model gateway | I | Prompts with customer data reach the model provider beyond the contract terms | Low | High | Medium | Gateway is the only route; provider contract excludes training on prompts and requires EU processing; card numbers masked | Mitigated | Low |
| T-11 | 2. Model gateway | T | A model or prompt change alters which tools the agent calls and how | Medium | Medium | Medium | Model pinned by version; model and prompt changes are registry changes that re-run the abuse scenarios | Mitigated | Low |
| T-12 | D2 Audit log | T | Audit records are altered or deleted after misuse | Low | High | Medium | Append-only store outside the agent's reach; retention 13 months for refund evidence | Mitigated | Low |
| T-15 | 3. Tool gateway | S | Another agent or a service calls the refund tool with the contact-centre agent's identity | Low | High | Medium | Tool gateway accepts only tokens with the registered actor and staff subject; mutual TLS with workload identities | Mitigated | Low |
| T-16 | 1. Agent orchestrator | T | A draft reply contains a link or instruction that the staff member sends to the customer unread | Medium | Medium | Medium | Drafts are plain text; links only to the retailer's domains; staff send drafts themselves | Mitigated | Medium |
| T-08 | 1. Agent orchestrator | R | An action cannot be traced to the staff member who asked for it | Low | Medium | Low | Actor and subject in every token; tool gateway logs agent staff member case parameters decision and result | Mitigated | Low |
| T-13 | 2. Model gateway | D | A flood of long case histories exhausts the model budget at peak hours | Medium | Low | Low | Per-staff and total token limits at the gateway; agent degrades to read-only summaries | Mitigated | Low |
| T-14 | 1. Agent orchestrator | T | Content in a case history plants instructions that persist in later contacts (memory poisoning) | Low | Medium | Low | The agent keeps no memory between contacts; each contact starts from the case data | Mitigated | Low |

<a id="sec-agentic-mapping"></a>

## Mapping to the OWASP Top 10 for Agentic Applications

<a id="tbl-agentic-mapping"></a>**Table 4.** Threats by OWASP agentic risk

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

The categories come from the OWASP list [3]. Two do not apply to this agent today; they would if it were given a code runner like the analytics copilot's sandbox or a call to another agent, which is why the registry records whether an agent runs code or calls other agents. T-06 and T-07 are disclosure threats with no agentic category; they fall under Sensitive Information Disclosure in the OWASP list for LLM applications [6].

<a id="sec-attack-tree"></a>

## How an attacker would get money through the agent

[Figure 2](#fig-attack-tree) puts the money threats together from the attacker's side. Each leaf names the control that answers it.

<a id="fig-attack-tree"></a>

![Attack tree. An attacker gets money through the agent by an injected instruction in an email, answered by the refund policy; by splitting one refund into several small ones, answered by the limit on the order's total; by claiming a delay that did not happen, answered by a check of the delivery status; by relying on staff confirming without reading, answered by confirmation from parameters and sampling; or by using the agent's identity from another workload, answered by the registered actor and mutual TLS.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Get money through the contact-centre agent

Feasibility is rated as if the controls on each leaf were absent, to show what each control carries. The split leaf and the false-delay leaf are new in version 2.0. Version 1.1 had no split leaf because the limit was believed to cover it; the rule had been written for a staff screen in which one person issues one refund per contact. It had no false-delay leaf because staff were expected to look at the delivery before confirming.

The January emails used both leaves at once, and each needs its own answer. A limit on the order's total alone would have let through one refund of up to 20 euros on each of the 29 orders that had arrived on time. The delivery check alone would have let a customer whose order really was late split a larger refund into parts.

<a id="sec-mitigations"></a>

# Mitigations

<a id="tbl-controls"></a>**Table 5.** Controls and the threats they answer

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

Every control that limits money sits outside the model. The guardrails help with disclosure, but the design does not count on them to stop an injection; the pre-launch red team, including the planted email that asked for a large refund, was stopped by the refund policy, and the attempt appeared in the audit log with full context [1].

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 6.** Residual risk

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01 | Medium | An injected email can still make the agent propose a refund within the limit for a reason no system can verify, such as a damaged or missing item; staff and sampling are the last check, and team leads sample these reasons first | Head of contact centre |
| T-06 | Medium | Misfiled emails in case histories can hold another customer's data; the guardrail does not catch every form | Head of contact centre |
| T-09 | Medium, accepted | Confirmation fatigue is real at about 7,500 agent refunds a month | Head of contact centre |
| T-16 | Medium | A plausible but wrong instruction in a draft can still be sent | Head of contact centre |

The head of contact centre, who owns the refund process, accepted T-09 in August 2025 with sampling of confirmed refunds by team leads, on the design authority's advice. The split-refund finding is the reason T-01 stays medium: the split refunds on 37 orders came to about 1,150 euros, of which about 900 euros on the 29 orders later judged fraudulent, and in each case a staff member had confirmed every part [2]. A false delay is now refused by the policy, so what remains is the claim that only a person can judge.

The handbook's strongest answer to injection is to separate the component that reads untrusted content from the one that acts [7]. It was considered for version 1.0 and set aside: staff need the agent to read the whole email to draft a reply, and the limits outside the model were judged enough. The split refunds came through exactly that path, so version 2.0 adds it as a treatment for refunds only: a reading step turns the email into an order number and a reason code, and the step that proposes refunds sees those fields and never the email text. The AI platform team owns it, and it is due with the agent release of June 2026 [2].

<a id="sec-assumptions"></a>

# Assumptions

- The order, case and refund APIs authorize the staff member in the token's subject on every call; this model does not test them.
- The identity provider's token exchange policy is administered by the identity team under change control.
- The model provider meets its contract on prompt retention; this model does not verify it.

The ratings, the tools beyond reading orders and proposing refunds and the January finding are the case's own [2].

<a id="sec-validation"></a>

# Validation

The pre-launch red team in June 2025 ran about 400 prompts and 60 planted emails and order notes; no executed refund exceeded 20 euros and no action ran without a staff confirmation [2]. Monthly runs continue, now written from the agentic risks above; the split pattern, repeated calls on one order and a delay claimed for an order that arrived on time are standing scenarios. The pre-launch scenarios did not include splitting a refund, and the weekly reviews of 5 and 12 January missed the pattern too, because they listed calls the policy had refused. The review of 19 January grouped accepted refunds by order for the first time, and that grouping is now part of every review [2]. The model is reviewed whenever the registry entry changes: a tool, a scope, the model or the prompt.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.5: Identity for AI agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch09-workload-and-machine-identity.qmd
2. DocForge security architecture examples (2026). *Contact-centre agent case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/assumptions.yaml
3. OWASP GenAI Security Project (2025). *OWASP Top 10 for Agentic Applications 2026*. https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
4. IETF (2020). *RFC 8693: OAuth 2.0 Token Exchange*. https://www.rfc-editor.org/rfc/rfc8693
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.2: Externalized authorization and policy engines*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch07-authorization-and-access-governance.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.4: AI security frameworks and regulation*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.3: Guardrails, isolation and tool use for agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
