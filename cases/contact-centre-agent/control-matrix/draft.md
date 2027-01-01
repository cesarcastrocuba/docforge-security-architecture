# Control Matrix: Acting Agents on the AI Platform

*ISO/IEC 27001:2022 Annex A for the agents that call tools, in April 2026*

2026-04-17
<a id="sec-scope_and_context"></a>

# Scope and Context

This matrix states which ISO/IEC 27001:2022 Annex A controls the retailer provides for its acting agents, the AI systems that do not only answer but call tools that change things. In April 2026 the agent registry holds four: the contact-centre agent, the customer assistant, the analytics copilot and an IT service desk triage agent [1]. All four follow the reference architecture for acting agents, whose version 1.1 of 20 March 2026 moved limits from each call to the business object's total, and has the reason for a write checked in the system of record where one holds it, after the split-refund finding of January [1].

The handbook's guidance is to keep AI controls in one statement of applicability with their information security counterparts, so that the AI management system is built on the existing one rather than beside it [2]. This matrix is that part of the retailer's statement: the governance board asked for it before it would take the reference architecture as the standard for every agent that writes.

It answers two questions. For the design authority: what does an agent get from the platform by conforming to the reference architecture? For each agent's owner: what is still theirs?

This document follows [ISO/IEC 27001:2022 (clause 6.1.3 and Annex A)](https://www.iso.org/standard/27001) and [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The control names are short labels; the full requirement of each control is in the standard. The risk column refers to the threat model of the contact-centre agent, version 2.0, the most complete of the four.

<a id="sec-method"></a>

# Method

Only the Annex A controls that the shared blocks, the agents or their owners touch are listed: 34 of the 93. Physical controls, human resources controls and most supplier controls of the platform's own infrastructure belong to the AI platform's matrix and the enterprise programme, and are left out rather than excluded. One control is listed as excluded because a reader could expect it.

<a id="tbl-sources"></a>**Table 1.** Evidence behind the statuses

| Source | What it gave the matrix |
| :--- | :--- |
| Agent registry | The four agents, their owners, tools, scopes, limits, data classes and versions |
| Reference architecture 1.1 | The shared blocks and their conformance criteria [1] |
| Threat models | The abuse scenarios each control answers; the contact-centre agent's at version 2.0 |
| Red team and re-test records | Pre-launch and monthly runs; re-runs after model and prompt changes |
| Switch-off tests | The quarterly test of disabling an agent and one tool |
| Weekly review of agent actions | What security operations looks at today, and what it found in January |
| Supplier records | The model provider's contract and the 2026 questionnaire |

A control is **implemented** when a shared block provides it to every conforming agent and the evidence comes from the platform's own tools or records; **partial** when it holds for some agents or some of the control, or depends on a person's judgement; **planned** when nobody provides it yet and the work is scheduled; **not-implemented** when nobody provides it and nothing is scheduled.

The statuses, owners and evidence are the case's own; the handbook gives the controls an agent needs, not their status at the retailer [1].

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

<a id="tbl-control-summary"></a>**Table 2.** Controls by theme and implementation

| Theme | Controls | Excluded | Implemented | Partially implemented | Planned | Not implemented |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Organizational | 18 | 0 | 11 | 7 | 0 | 0 |
| People | 1 | 0 | 1 | 0 | 0 | 0 |
| Technological | 15 | 1 | 10 | 3 | 1 | 0 |

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A.5.1 | Policies for information security | Yes | Implemented | Chief information security officer | GV.PO-01 | AI use policy v2; governance board minutes |
| A.5.2 | Information security roles and responsibilities | Yes | Implemented | AI platform team | GV.RR-02 | Registry entries with owners; RACI of the reference architecture |
| A.5.3 | Segregation of duties | Yes | Partially implemented | Head of contact centre | PR.AA-05 | Confirmation records; registry change log; sampling of confirmed refunds |
| A.5.7 | Threat intelligence | Yes | Implemented | Security architecture | ID.RA-02 | Threat intelligence notes; threat model updates |
| A.5.9 | Inventory of information and other associated assets | Yes | Implemented | AI platform team | ID.AM-02 | Registry export of 4 agents; quarterly reconciliation with the workload identity service |
| A.5.12 | Classification of information | Yes | Implemented | AI platform team | ID.AM-05 | Registry data-class field; index label inheritance |
| A.5.15 | Access control | Yes | Implemented | Identity team | PR.AA-05 | Delegation policies; API authorization tests |
| A.5.16 | Identity management | Yes | Implemented | Identity team | PR.AA-01 | Workload identity records; retired prototype accounts |
| A.5.17 | Authentication information | Yes | Implemented | AI platform team | PR.AA-01 | Orchestrator design review; log redaction tests; prompt secret scan |
| A.5.18 | Access rights | Yes | Partially implemented | AI platform team | PR.AA-05 | Registry change log; quarterly access review for tier 1 agents |
| A.5.19 | Information security in supplier relationships | Yes | Partially implemented | Procurement | GV.SC-07 | Supplier assessments; questionnaire v3 |
| A.5.20 | Addressing information security within supplier agreements | Yes | Partially implemented | Procurement | GV.SC-05 | Model provider contract; data processing agreement |
| A.5.23 | Information security for use of cloud services | Yes | Implemented | AI platform team | GV.SC-05 | Gateway routing rules; blocked direct access |
| A.5.24 | Information security incident management planning and preparation | Yes | Partially implemented | Security operations | ID.IM-04 | Runbook draft; switch-off test of March 2026 |
| A.5.25 | Assessment and decision on information security events | Yes | Partially implemented | Security operations | DE.AE-02 | Weekly review records; finding of 19 January 2026 |
| A.5.26 | Response to information security incidents | Yes | Implemented | AI platform team | RS.MI-01 | Quarterly switch-off tests |
| A.5.28 | Collection of evidence | Yes | Implemented | Security operations | RS.AN-07 | Audit log schema; immutability setting |
| A.5.34 | Privacy and protection of PII | Yes | Partially implemented | Data protection officer | GV.OC-03 | DPIA of the contact-centre agent with its impact assessment; DPIA of the customer assistant signed 2026-02-06 |
| A.6.3 | Information security awareness, education and training | Yes | Implemented | Head of contact centre | PR.AT-01 | Training records of 420 staff |
| A.8.2 | Privileged access rights | Yes | Implemented | AI platform team | PR.AA-05 | Registry approval workflow |
| A.8.3 | Information access restriction | Yes | Implemented | Owning product team | PR.AA-05 | Tool contracts; parameter validation tests |
| A.8.5 | Secure authentication | Yes | Implemented | Identity team | PR.AA-03 | Gateway configuration; token audience tests |
| A.8.6 | Capacity management | Yes | Implemented | AI platform team | PR.IR-04 | Gateway budgets; rate-limit configuration |
| A.8.9 | Configuration management | Yes | Implemented | AI platform team | PR.PS-01 | Registry version fields; gateway refusal logs |
| A.8.10 | Information deletion | Yes | Planned | Data protection officer | PR.DS-01 | — |
| A.8.11 | Data masking | No | — | — | — | — |
| A.8.12 | Data leakage prevention | Yes | Partially implemented | AI platform team | PR.DS-01 | Guardrail configuration; red team results |
| A.8.15 | Logging | Yes | Implemented | Security operations | PR.PS-04 | Log store retention policy |
| A.8.16 | Monitoring activities | Yes | Partially implemented | Security operations | DE.CM-09 | Weekly review; detection backlog item |
| A.8.22 | Segregation of networks | Yes | Implemented | AI platform team | PR.IR-01 | Sandbox network policy |
| A.8.25 | Secure development life cycle | Yes | Implemented | Design authority | PR.PS-06 | Conformance records of 4 agents |
| A.8.26 | Application security requirements | Yes | Implemented | Security architecture | ID.RA-03 | Threat models of the 4 agents |
| A.8.29 | Security testing in development and acceptance | Yes | Implemented | AI platform team | ID.IM-02 | Red team reports; re-test records |
| A.8.32 | Change management | Yes | Partially implemented | AI platform team | PR.PS-01 | Re-test records; change records for tool releases only |

<a id="sec-inclusion"></a>

## Why each control is included

A statement of applicability also gives the reason for including each control. The reasons below name a **risk** from the threat models, a **law**, a **contract** or a **policy** of the retailer; the third column says what the agents have today [1].

<a id="tbl-inclusion-1"></a>**Table 4.** Organization and people controls: reason and state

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

<a id="tbl-inclusion-2"></a>**Table 5.** Technological controls: reason and state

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

<a id="sec-exclusions"></a>

# Exclusions

Data masking (A.8.11) is excluded for agents in production: they act on a live case for the person who is serving that customer, and a masked order cannot be refunded. Agents are tested on synthetic orders, which the secure development control covers.

<a id="tbl-control-exclusions"></a>**Table 6.** Excluded controls

| ID | Control | Justification for exclusion |
| :--- | :--- | :--- |
| A.8.11 | Data masking | Agents act on live cases for the person serving the customer; masking would defeat the task; test environments use synthetic orders |

<a id="sec-implementation_status"></a>

# Implementation Status

Most implemented controls are implemented by a block, not by a team's diligence. Identity (A.5.16), access control (A.5.15), secure authentication (A.8.5) and configuration (A.8.9) hold for every agent because the tool gateway refuses a call without a registered identity, a delegated token naming a person, and registered versions [3]. Those are the controls whose absence the AI system review found in the prototypes: five service accounts that could read more than any user, and three system prompts with rules or credentials in them [4].

<a id="fig-control-coverage"></a>

![How many of 34 controls are implemented, partly implemented, planned or excluded, by theme.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Control implementation by theme

[Figure 2](#fig-agentic) shows how the shared blocks answer the OWASP Top 10 for Agentic Applications 2026 for the four agents [5]. A **full** cell is answered by a block that holds whatever the model is told; a **partial** cell depends on a person, on detection or on one agent's own design; a **not-applicable** cell describes a capability that no registered agent has.

<a id="fig-agentic"></a>

![Coverage matrix of the ten OWASP agentic risks in four groups. Authority: tool misuse and identity and privilege abuse are fully answered by the tool gateway, delegation and the policy decision point. Inputs: agent goal hijack and memory and context poisoning are partly answered, because limits contain them but detection of unusual behaviour is not in place. Execution and supply: unexpected code execution and agentic supply chain are partly answered, the sandbox only for the analytics copilot and model changes not yet in change records. Operations: human-agent trust exploitation, cascading failures and rogue agents are partly answered; inter-agent communication does not apply because no registered agent calls another.](draft_files/diagram-2.svg)

Figure 2. Coverage matrix diagram: OWASP agentic risks and the shared blocks that answer them

Only the two authority risks are full, and that is the design's intent: an agent that is hijacked can do no more than the person may, within limits it cannot change [3]. Tool misuse became full only in early 2026: on 23 January the refund limit started to count the order's total, and on 20 February the policy started to check a claimed delay against the order. Until then emails could steer the agent into splitting one refund into several, each within the person's authority and the per-call limit, and a person confirmed each one [1]. Goal hijack stays partial because that steering is still possible, for example towards a refund for damage that nobody can verify; the two checks stop the known pattern. From June a separate reading step will keep the email's text away from the step that proposes refunds. The next pattern will still be found only if security operations can see an agent behaving unlike itself.

The ten partial controls fall into four groups:

- **Depending on a person.** Segregation of duties (A.5.3) rests on staff confirming what the agent proposes. The handbook warns that approval fatigue is the risk of human oversight [6]; the head of contact centre accepted it with sampling by team leads, and the confirmation screen shows the tool call's parameters, never the model's description [1].
- **Detection not yet built.** Event assessment (A.5.25), monitoring (A.8.16) and incident planning (A.5.24) rely on a weekly review of agent actions and a draft runbook. The review found the split refunds on 19 January, three days after the last one but three weeks after the first: the reviews of 5 and 12 January had listed refused calls only, and every split refund had been accepted. A behaviour baseline per agent is meant to raise such a pattern within days [1].
- **Platform work not finished.** The tier-based access review (A.5.18), output screening that catches some but not all personal data of other customers (A.8.12) and model and prompt changes outside change management (A.8.32).
- **Outside the platform's reach.** Provider retention of agent context (A.5.20, and the planned A.8.10), supplier assessment against ETSI EN 304 223 (A.5.19) [2] and privacy (A.5.34). Both write agents had a signed DPIA before launch, the customer assistant's on 6 February 2026. What is missing is the wider assessment of effects on people that ISO/IEC 42005 describes: the contact-centre agent has it, the customer assistant does not yet [1].

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

<a id="tbl-treatment"></a>**Table 7.** Gaps and treatment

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

The treatments, owners and dates are the case's own [1]. The behaviour baselines are the one gap that needs new funding; it will be put to the governance board in May.

<a id="sec-approval"></a>

# Approval

Approved by the chief information security officer on 17 April 2026. The matrix is reviewed every six months, when an agent with a new capability is registered (code execution, memory or calls to another agent) and after any agent incident. A control moves to implemented only when a shared block provides it to every conforming agent and its evidence comes from the platform's own records.

# References

1. DocForge security architecture examples (2026). *Contact-centre agent case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/contact-centre-agent/assumptions.yaml
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.4: AI security frameworks and regulation*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.5: Identity for AI agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch09-workload-and-machine-identity.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.1: The AI threat landscape*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
5. OWASP GenAI Security Project (2025). *OWASP Top 10 for Agentic Applications 2026*. https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.3: Guardrails, isolation and tool use for agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
