# AI agents on employee laptops

This is the brief the security architecture team works from. Facts marked
*(handbook 13.5)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`. Product names are labelled examples, not recommendations.

## 1. Enterprise and background

Quillmere Retail Group manages about 2,600 laptops, 1,900 shared handhelds and 900
back-office PCs *(handbook 13.5)*. Its AI platform serves agents that the retailer
builds itself. The agents in this case are different: employees installed them. They run
on the laptop, read files and execute commands with the rights of the signed-in
user, and arrived without a project, an owner or a purchase order *(assumed)*.

On 20 August 2026 the identity provider reported mail requests for a category
manager's mailbox from an unknown network. The manager had connected an always-on
personal agent to the company mailbox, on a private computer. Ordinary
password-stealing malware on that computer had copied the agent's folder, with the
token for the mailbox in it. In three days, somebody read 1,140 messages, including the
price negotiations with three suppliers. The messages also held names and addresses of
employees and supplier contacts, so the data protection officer notified the authority
within 72 hours and informed the people concerned *(assumed)*.

## 2. Business context and drivers

- **The agents are useful.** Engineers use them every day, and buying and finance
  ask for them *(assumed)*.
- **The mailbox was opened without any attack on the retailer.** No company device was
  infected, and the sign-in had been approved by the user months before *(assumed)*.
- **A ban alone moves the problem.** Personal agents then run on private computers that
  are signed in to company mail *(handbook 13.5)*.

## 3. Current state

An inventory of 4 September 2026 looked for agent programs on the managed laptops and
for consents at the identity provider *(assumed)*.

| Finding | Number |
| --- | --- |
| Laptops with at least one agent | 446 of 2,600, 17% |
| of which command-line or editor agent | 271 |
| of which desktop agent | 81 |
| of which browser agent only | 63 |
| of which always-on personal agent | 31 |
| Laptops whose agent is signed in with a private account | 274 of 446 |
| Laptops where all confirmations were switched off at least once in 30 days | 128 of the 352 with a command-line, editor or desktop agent |
| Consents that give an always-on agent access to mail or files | 40, by 34 employees; 22 for agents on private computers |

Each laptop is counted once, under the agent that reaches furthest: always-on before
desktop, desktop before command line, browser last.

## 4. The problem

*How can employees use agents that work with their files, when every document such an
agent reads may contain an instruction, and when the agents nobody manages already
hold keys to company accounts?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Contained agents | Red-team documents that make an agent reach data outside its workspace | none *(assumed)* |
| No unmanaged access | Consents of always-on personal agents to company mail or files | none *(assumed)* |
| Known agents | Laptops with an agent that is not in the catalogue | below 1% *(assumed)* |
| Usable | Confirmations per engineer and day, median | below 10 *(assumed)* |

## 6. Scope

In scope: agents that run on managed laptops, their settings, extensions, network and
logs, and the consents that personal agents hold. Out of scope: agents built on the AI
platform, which have their own case, the background coding agent of the platform
team, and handhelds and back-office PCs, where no agent is allowed.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Heads of engineering, buying and finance | Agents that save time |
| Endpoint team | Installation, settings, inventory |
| Identity team | Consents and conditional access |
| Security operations | Logs and detections |
| Works council and data protection officer | What the logs show about employees |
| AI governance board | Whether the pilot is extended, and to whom |

## 8. Requirements

1. Decide which agents may run on company laptops, and in what kind of enclosure.
2. Model the threats of a local agent, with the unmanaged agents included.
3. State which agent software is allowed, with settings that can be checked.
4. Report the pilot honestly and ask for the next step.

## 9. Constraints

- An agent with the user's rights is treated as if anyone could write its
  instructions *(handbook 20.1)*.
- Consent rules, not only device rules, must cover private computers
  *(handbook 13.5)*.
- Logs of prompts need a purpose, a period and an agreement with the works council
  *(assumed)*.

## 10. Assumptions and open questions

The incident, the counts, the pilot, the red-team results and the dates are illustrative;
`assumptions.yaml` lists them. The behaviour of the named products was read in their
makers' documentation in December 2026 and changes often.

## 11. What is asked of the architects

1. An **architecture decision record** on the agents and their enclosure.
2. A **threat model** of agents on laptops.
3. A **catalogue of standards** for agent software, with the settings baseline.
4. A **presentation** of the pilot to the AI governance board.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| ADR 0001 | Requirement 1 |
| Threat model | Requirement 2 |
| Technology standards | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

Engineers work in a container that contains the project and little else, so tools must be
added to an image before an agent can use them. Employees lose a kind of agent
that some of them liked, and get only part of its function back. The chosen option needs more
work from the retailer's own teams than any other: 125 person-days to build, and 14 a month
to run *(assumed)*.

## What happened

Two controls protected less than the team had assumed, and both gaps were described in
public documentation that nobody had read closely *(assumed)*.

The new consent rule of 12 October stopped new consents. It did not touch the old ones.
The inventory of 4 September had already counted 40 consents of always-on agents. The team
assumed that the new rule would end them, and nobody checked until a report on 2 November
showed all 40 still in force. They were revoked that day. In the identity provider that the
retailer uses, changed consent settings affect only future consents, as its documentation
says.

In the pilot, the engineers' agent first relied on its built-in command sandbox. In the
red team of 9 to 13 November, 3 of 12 planted repositories still reached data outside
the project: two through an approved tool server that ran outside that sandbox, one because
the agent's own file reader opened a token file that no rule had named. The maker's
documentation says that the command sandbox is not a security boundary. Since
23 November the whole agent runs in a container that holds only the project. The same
12 repositories then reached nothing outside it.

One weakness remains, and no enclosure removes it. A price list with a hidden
instruction made the office agent describe a price increase as unchanged, and the
tester accepted the summary.

The replacement for the most popular use of the private agents, a morning summary of mail,
is not offered yet. It would give an agent access to a mailbox again, so it needs its own
threat review first.

## Provenance

The design follows Sections 13.5 and 20.3 of the *Security Architecture Handbook*
v1.11.0. Quillmere and its devices are those of the other security cases.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [A coding agent that opens pull requests](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/coding-agent/index.html)
- *Detection and incident response cases*: [When the agent is the incident](https://cesarcastrocuba.github.io/docforge-detection-response/site/agent-incident/index.html)
- *Secure software delivery cases*: [19 of 19: an emergency patch that was not running](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/emergency-patch/index.html)

## Documents

- [Allow managed agents in an isolated workspace, and keep always-on personal agents away from company accounts](adr/0001-managed-agents-in-an-isolated-workspace/draft.md)
- [Agents may stay on our laptops, in a box we have tested](deck/draft.md)
- [Technology Standards: AI Agents on Laptops](tech-standards/draft.md)
- [Threat Model: AI Agents on Employee Laptops](threat-model/draft.md)

Source: [Security Architecture Handbook (release v1.11.0)](https://cesarcastrocuba.github.io/handbook-security-architecture/manuscript/chapters/ch13-platform-and-workload-security.html), section 13.5.
