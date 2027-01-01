---
title: "Control Matrix: Acting Agents on the AI Platform"
subtitle: "ISO/IEC 27001:2022 Annex A for the agents that call tools, in April 2026"
doc_type: "control-matrix"
scope: "The four acting agents in the agent registry and the shared blocks of the reference architecture they use: workload identity, delegation, registry, tool gateway, policy decision point, model gateway, confirmation, audit log and switch-off"
framework: "iso27001-2022"
version: "1.0.0"
status: "Approved"
owner: "Chief security architect"
review_date: "2026-10-16"
print_look: "book"
language: "en"
date: "2026-04-17"
data:
  controls: "data/controls.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief security architect"
  reviewers:
    - "AI platform team"
    - "Security operations"
    - "Data protection officer"
    - "Head of contact centre"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-04-17"
      author: "Chief security architect"
      changes: "First Annex A statement for acting agents, after reference architecture 1.1 and threat model 2.0"
---

# Scope and Context {#sec-scope_and_context}

This matrix states which ISO/IEC 27001:2022 Annex A controls the retailer provides for its acting agents, the AI systems that do not only answer but call tools that change things. In April 2026 the agent registry holds four: the contact-centre agent, the customer assistant, the analytics copilot and an IT service desk triage agent [@cca-assumptions]. All four follow the reference architecture for acting agents, whose version 1.1 of 20 March 2026 moved limits from each call to the business object's total, and has the reason for a write checked in the system of record where one holds it, after the split-refund finding of January [@cca-assumptions].

The handbook's guidance is to keep AI controls in one statement of applicability with their information security counterparts, so that the AI management system is built on the existing one rather than beside it [@cca-handbook-20-4]. This matrix is that part of the retailer's statement: the governance board asked for it before it would take the reference architecture as the standard for every agent that writes.

It answers two questions. For the design authority: what does an agent get from the platform by conforming to the reference architecture? For each agent's owner: what is still theirs?

<!-- standards -->

The control names are short labels; the full requirement of each control is in the standard. The risk column refers to the threat model of the contact-centre agent, version 2.0, the most complete of the four.

# Method {#sec-method}

Only the Annex A controls that the shared blocks, the agents or their owners touch are listed: 34 of the 93. Physical controls, human resources controls and most supplier controls of the platform's own infrastructure belong to the AI platform's matrix and the enterprise programme, and are left out rather than excluded. One control is listed as excluded because a reader could expect it.

| Source | What it gave the matrix |
| :--- | :--- |
| Agent registry | The four agents, their owners, tools, scopes, limits, data classes and versions |
| Reference architecture 1.1 | The shared blocks and their conformance criteria [@cca-assumptions] |
| Threat models | The abuse scenarios each control answers; the contact-centre agent's at version 2.0 |
| Red team and re-test records | Pre-launch and monthly runs; re-runs after model and prompt changes |
| Switch-off tests | The quarterly test of disabling an agent and one tool |
| Weekly review of agent actions | What security operations looks at today, and what it found in January |
| Supplier records | The model provider's contract and the 2026 questionnaire |

: Evidence behind the statuses {#tbl-sources}

A control is **implemented** when a shared block provides it to every conforming agent and the evidence comes from the platform's own tools or records; **partial** when it holds for some agents or some of the control, or depends on a person's judgement; **planned** when nobody provides it yet and the work is scheduled; **not-implemented** when nobody provides it and nothing is scheduled.

The statuses, owners and evidence are the case's own; the handbook gives the controls an agent needs, not their status at the retailer [@cca-assumptions].

# Statement of Applicability {#sec-statement_of_applicability}

<!-- control-summary -->

<!-- control-matrix -->

## Why each control is included {#sec-inclusion}

A statement of applicability also gives the reason for including each control. The reasons below name a **risk** from the threat models, a **law**, a **contract** or a **policy** of the retailer; the third column says what the agents have today [@cca-assumptions].

| Control | Why it is included | State in April 2026 |
| :--- | :--- | :--- |
| A.5.1 | Policy: the governance board wants one rule for every agent that writes | The AI use policy states that an agent which writes follows the reference architecture and is registered before production |
| A.5.2 | Risk: about a third of the retailer's machine identities had no owner; an agent must have one | Every agent has a business owner in the registry; the AI platform team owns the shared blocks and security operations the audit log |
| A.5.3 | Risk: an agent that approves its own proposals removes the human check (T-09) | The agent proposes and a person confirms; the agent cannot approve its own proposal or change its own limits |
| A.5.7 | Risk: attack techniques against agents change faster than threat models are reviewed | The team tracks agent attack techniques from MITRE ATLAS and the OWASP agentic list |
| A.5.9 | Risk: an unregistered agent or tool acts without limits (T-10) | The registry lists each acting agent with tools; scopes; data classes; model and prompt versions |
| A.5.12 | Risk: a tool that returns more sensitive data than expected exposes it (T-06) | Each agent's registry entry names the data classes its tools return; retrieval indexes inherit document labels |
| A.5.15 | Risk: an agent with rights of its own can be steered beyond the person's (T-02) | Every tool call carries the person's authority and is authorized by the business API as if the person made it |
| A.5.16 | Risk: the prototypes shared a service's account, so no action could be traced (T-08) | Each agent has its own workload identity issued at registration and revoked at retirement; no agent uses a service's credentials |
| A.5.17 | Risk: a token in the model's context can be talked out of it (T-05) | Delegated tokens live in the orchestrator only; never in the model's context; prompts or logs; prompt scanning finds credentials |
| A.5.18 | Risk: tools and scopes pile up on an agent after launch | Tools and scopes are granted per agent in the registry and reviewed with the agent's tier |
| A.5.19 | Risk: a supplier's model or tool change alters what an agent does (T-11) | The model provider and the tool servers' suppliers are assessed; ETSI EN 304 223 questions added to the questionnaire in 2026 |
| A.5.20 | Law and contract: GDPR requires processor terms for the personal data in prompts (T-07) | Provider terms exclude training on prompts; retention of agent tool-call context by the provider is not yet limited in the contract |
| A.5.23 | Law: the model is a cloud service that processes personal data | The model is provider-hosted and reached only through the model gateway in EU regions |
| A.5.24 | Risk: misuse through injected content needs steps the general runbooks lack (T-01) | An agent incident runbook covers misuse through injected content; switch-off; token revocation and refund reversal |
| A.5.25 | Risk: misuse looks like normal work, call by call (T-01, T-03) | The weekly review of agent actions is how the split refunds were found; it is not yet a detection use case |
| A.5.26 | Risk: every minute an abused agent stays on costs money (T-01, T-03) | The registry switch-off disables an agent or one tool in minutes without a release |
| A.5.28 | Risk: refund disputes and fraud cases need proof of who confirmed what (T-08) | The append-only audit log holds each call with agent; person; parameters; policy decision and result |
| A.5.34 | Law: GDPR; agents read customers' personal data on every contact (T-06, T-07) | Agents read personal data for the person they serve; both write agents had a signed DPIA before launch; the AI system impact assessment with ISO/IEC 42005 guidance exists for the contact-centre agent only |
| A.6.3 | Risk: staff who confirm without reading add no control (T-09) | Staff who confirm agent proposals are trained on what an unusual proposal looks like |

: Organization and people controls: reason and state {#tbl-inclusion-1}

| Control | Why it is included | State in April 2026 |
| :--- | :--- | :--- |
| A.8.2 | Risk: whoever can raise an agent's limit can remove the control (T-10) | No agent holds administrative tools; changes to an agent's limits need the owner and the design authority |
| A.8.3 | Law and risk: GDPR data minimization; other customers' data in a case (T-06) | Read tools return only the fields a task needs and only for the case the person has open |
| A.8.5 | Risk: another workload could call a tool as the agent (T-15) | Agents reach the tool gateway with mutual TLS on their workload identity; each API receives a token exchanged for it alone |
| A.8.6 | Risk: long inputs or loops exhaust the shared model budget (T-13) | Token budgets per person and per agent at the model gateway; rate limits per tool at the tool gateway |
| A.8.9 | Risk: an unregistered version changes behaviour unseen (T-11) | Model; prompt and tool versions are pinned in the registry and the gateway refuses unregistered versions |
| A.8.10 | Law: GDPR storage limitation covers copies at the model provider (T-07) | Model provider retention follows its contract; deletion of agent context at the provider cannot be verified |
| A.8.12 | Risk: an answer or draft shows another customer's data (T-06) | Output screening at the model gateway; draft replies are sent by staff not by the agent |
| A.8.15 | Policy: money actions need 13 months of evidence (T-12) | Tool gateway records go to the security log store: 13 months for money actions; 90 days for reads |
| A.8.16 | Risk: the split refunds ran for three weeks unseen (T-03) | No behaviour baseline per agent yet; aggregate limits stop the known pattern but unusual sequences of calls are not detected |
| A.8.22 | Risk: generated code could reach internal systems | The analytics copilot's code runs in an ephemeral sandbox without network access; no other agent runs code |
| A.8.25 | Policy: no agent goes live without passing the conformance criteria | An agent passes the reference architecture's conformance criteria before production |
| A.8.26 | Risk: each agent's tools bring abuse cases of their own | Each agent has a threat model with its abuse scenarios; the contact-centre agent's is at version 2.0 |
| A.8.29 | Risk: limits that nobody attacks before launch fail afterwards, as the refund rule did (T-03, T-11) | Red team before launch and monthly; abuse scenarios re-run when the model or prompt changes |
| A.8.32 | Risk: a model or prompt change is a change of behaviour (T-11) | Model and prompt changes trigger a re-test but are not yet recorded in the change management system |

: Technological controls: reason and state {#tbl-inclusion-2}

# Exclusions {#sec-exclusions}

Data masking (A.8.11) is excluded for agents in production: they act on a live case for the person who is serving that customer, and a masked order cannot be refunded. Agents are tested on synthetic orders, which the secure development control covers.

<!-- control-exclusions -->

# Implementation Status {#sec-implementation_status}

Most implemented controls are implemented by a block, not by a team's diligence. Identity (A.5.16), access control (A.5.15), secure authentication (A.8.5) and configuration (A.8.9) hold for every agent because the tool gateway refuses a call without a registered identity, a delegated token naming a person, and registered versions [@cca-handbook-9-5]. Those are the controls whose absence the AI system review found in the prototypes: five service accounts that could read more than any user, and three system prompts with rules or credentials in them [@cca-handbook-20-1].

<!-- control-coverage -->

@fig-agentic shows how the shared blocks answer the OWASP Top 10 for Agentic Applications 2026 for the four agents [@cca-owasp-agentic]. A **full** cell is answered by a block that holds whatever the model is told; a **partial** cell depends on a person, on detection or on one agent's own design; a **not-applicable** cell describes a capability that no registered agent has.

```diagram
type: coverage-matrix
id: fig-agentic
title: "OWASP agentic risks and the shared blocks that answer them"
alt: "Coverage matrix of the ten OWASP agentic risks in four groups. Authority: tool misuse and identity and privilege abuse are fully answered by the tool gateway, delegation and the policy decision point. Inputs: agent goal hijack and memory and context poisoning are partly answered, because limits contain them but detection of unusual behaviour is not in place. Execution and supply: unexpected code execution and agentic supply chain are partly answered, the sandbox only for the analytics copilot and model changes not yet in change records. Operations: human-agent trust exploitation, cascading failures and rogue agents are partly answered; inter-agent communication does not apply because no registered agent calls another."
legend: none
columns:
  - id: authority
    label: Authority
    items:
      - {label: "ASI02 Tool misuse", coverage: full}
      - {label: "ASI03 Identity and privilege abuse", coverage: full}
  - id: inputs
    label: Inputs
    items:
      - {label: "ASI01 Agent goal hijack", coverage: partial}
      - {label: "ASI06 Memory and context poisoning", coverage: partial}
  - id: execution
    label: Execution and supply
    items:
      - {label: "ASI05 Unexpected code execution", coverage: partial}
      - {label: "ASI04 Agentic supply chain", coverage: partial}
  - id: operations
    label: Operations
    items:
      - {label: "ASI09 Human-agent trust", coverage: partial}
      - {label: "ASI08 Cascading failures", coverage: partial}
      - {label: "ASI10 Rogue agents", coverage: partial}
      - {label: "ASI07 Inter-agent communication", coverage: not-applicable}
```

Only the two authority risks are full, and that is the design's intent: an agent that is hijacked can do no more than the person may, within limits it cannot change [@cca-handbook-9-5]. Tool misuse became full only in early 2026: on 23 January the refund limit started to count the order's total, and on 20 February the policy started to check a claimed delay against the order. Until then emails could steer the agent into splitting one refund into several, each within the person's authority and the per-call limit, and a person confirmed each one [@cca-assumptions]. Goal hijack stays partial because that steering is still possible, for example towards a refund for damage that nobody can verify; the two checks stop the known pattern. From June a separate reading step will keep the email's text away from the step that proposes refunds. The next pattern will still be found only if security operations can see an agent behaving unlike itself.

The ten partial controls fall into four groups:

- **Depending on a person.** Segregation of duties (A.5.3) rests on staff confirming what the agent proposes. The handbook warns that approval fatigue is the risk of human oversight [@cca-handbook-20-3]; the head of contact centre accepted it with sampling by team leads, and the confirmation screen shows the tool call's parameters, never the model's description [@cca-assumptions].
- **Detection not yet built.** Event assessment (A.5.25), monitoring (A.8.16) and incident planning (A.5.24) rely on a weekly review of agent actions and a draft runbook. The review found the split refunds on 19 January, three days after the last one but three weeks after the first: the reviews of 5 and 12 January had listed refused calls only, and every split refund had been accepted. A behaviour baseline per agent is meant to raise such a pattern within days [@cca-assumptions].
- **Platform work not finished.** The tier-based access review (A.5.18), output screening that catches some but not all personal data of other customers (A.8.12) and model and prompt changes outside change management (A.8.32).
- **Outside the platform's reach.** Provider retention of agent context (A.5.20, and the planned A.8.10), supplier assessment against ETSI EN 304 223 (A.5.19) [@cca-handbook-20-4] and privacy (A.5.34). Both write agents had a signed DPIA before launch, the customer assistant's on 6 February 2026. What is missing is the wider assessment of effects on people that ISO/IEC 42005 describes: the contact-centre agent has it, the customer assistant does not yet [@cca-assumptions].

# Gaps and Treatment {#sec-gaps_and_treatment}

| Controls | Gap | Treatment | Owner | Due |
| :--- | :--- | :--- | :--- | :--- |
| A.8.16, A.5.25 | No behaviour baseline per agent | Detection use cases from the audit log: calls per object, value near limits, sequences unlike the agent's own | Security operations | Q3 2026, subject to funding |
| A.5.24 | Agent incident runbook in draft | Runbook approved and exercised with the contact centre | Security operations | June 2026 |
| A.8.32 | Model and prompt changes not in change records | Registry version changes raise a standard change with the re-test attached | AI platform team | July 2026 |
| A.5.20, A.8.10 | Provider may retain tool-call context beyond the prompt terms | Contract amendment limiting retention; deletion confirmation | Procurement, data protection officer | Contract renewal, October 2026 |
| A.5.19 | Model and tool suppliers not yet assessed against ETSI EN 304 223 | Questionnaire v3 sent to the model provider and the tool servers' suppliers | Procurement | September 2026 |
| A.5.34 | Customer assistant has a DPIA but no AI system impact assessment | Assessment with ISO/IEC 42005 guidance, and the DPIA updated with it, before its next tool is added | Data protection officer | Before the next write tool |
| A.5.18 | Access reviews cover tier 1 agents only | Every agent reviewed with its tier: quarterly for tier 1, every six months for the others | AI platform team | September 2026 |
| A.8.12 | Output screening misses some forms of other customers' data | Misfiled emails flagged to the case team; missed forms from the red team added to the guardrail tests | AI platform team | Each monthly red-team run |
| A.5.3 | The agent that reads the customer's email also proposes the refund, so an injected claim that no system can verify still reaches the staff member (T-01) | Separate reading step for refunds: it turns the email into an order number and a reason code, and the step that proposes sees only those fields | AI platform team | Agent release of June 2026 |
| A.5.3 | Confirmation fatigue | Sampling stays; proposals within 10% of a limit highlighted on the screen | Head of contact centre | May 2026 |

: Gaps and treatment {#tbl-treatment}

The treatments, owners and dates are the case's own [@cca-assumptions]. The behaviour baselines are the one gap that needs new funding; it will be put to the governance board in May.

# Approval {#sec-approval}

Approved by the chief information security officer on 17 April 2026. The matrix is reviewed every six months, when an agent with a new capability is registered (code execution, memory or calls to another agent) and after any agent incident. A control moves to implemented only when a shared block provides it to every conforming agent and its evidence comes from the platform's own records.
