---
title: "Threat Model: AI Agents on Employee Laptops"
subtitle: "STRIDE per element for managed agents, and for the personal agents that hold company consents"
doc_type: "threat-model"
system: "AI agents on employee laptops"
version: "1.1.0"
language: "en"
date: "2026-12-04"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Security architecture"
  reviewers:
    - "Endpoint team"
    - "Identity team"
    - "Security operations"
    - "Engineering tools lead"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2026-10-09"
      author: "Security architecture"
      changes: "Model of the design of ADR 0001, before the pilot"
    - version: "1.1.0"
      date: "2026-12-04"
      author: "Security architecture"
      changes: "After both red-team rounds and the report on old consents: the container replaces the command sandbox as the boundary (T-01, T-02); T-02, T-05 and T-17 to T-22 new; T-13 corrected, because a new consent rule leaves old consents in force"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers agents that run on a managed laptop with the rights of the signed-in user: the command-line agent of the engineers, which works in a container, and the desktop agent of the office staff, which works in a virtual machine. It also covers a kind of agent that the retailer does not run: always-on personal agents, wherever they are installed, as far as they can reach company accounts. Without them the model would miss the only incident so far. The agents on the AI platform have their own model.

<!-- standards -->

The basic assumption is that anyone can write the instructions of the agent. Repositories, documents, web pages and messages all reach the model as text, and the model cannot reliably tell a fact from an order [@desk-handbook-20-1]. The question is therefore not whether an agent will be deceived, but what it can reach at that moment.

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Keys and tokens of employees | Open source control, cloud accounts and mail | Home folder, browser, key store |
| Source code and pipeline files | A change can reach production | Project folder |
| Prices, contracts and budgets | A competitor or supplier could use them | Folders of buying and finance |
| Consents for company mail and files | Work from any computer, without the user | Identity provider |
| Correct results | Staff decide on the basis of a summary | Documents that the agent writes |

: Assets {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **An author of content**, who places instructions in a public repository, a price list or a web page.
- **An author of extensions**, who publishes a skill or tool server that does more than it says.
- **Malware on a laptop** that uses an installed agent as its tool, as happened in August 2025 with a manipulated package [@desk-handbook-13-5].
- **A buyer of stolen data**, who finds the token of a personal agent in it. In a reported case, ordinary malware took the agent's token, its keys and its instructions because it copied files by type and folder name [@desk-infostealer].
- **A hurried employee**, who clicks "yes" or looks for a tool with fewer questions.

# Data-Flow Diagram {#sec-data_flow_diagram}

The figure shows the engineers' agent since 23 November, and the way of the personal agents as it was open until 2 November. The office agent differs in three points. The user chooses folders instead of a project. Its maker says that code runs in an isolated virtual machine [@desk-cowork]; for the other functions this model relies on the red team, not on the documentation. And the network rules of the product do not apply to web search, web fetch, artifacts and tool servers, and web fetch runs at the provider, outside our proxy. Web search is therefore switched off, web fetch then opens only addresses that the user has given, and connectors are allowed one by one. For the engineers' agent, web search is switched off for the same reason. The requests of the tool servers also pass through the proxy; the figure leaves them out. The activity log leaves the container by the same way: the log collector is on the list of hosts and accepts new entries only. The central settings are mounted read-only, so nothing in the container can change them.

```diagram
type: dataflow
id: fig-dfd
orientation: portrait
title: One task of a managed agent, and a personal agent beside it
alt: "Data-flow diagram. An employee gives a task to the agent. The agent, its tool servers, the central settings and the project folder are in a container on the laptop. The only way out is the company proxy, which passes prompts to the model provider, packages and pushes to the allowed hosts, and the activity to the agent log. Beside it, a personal agent on a private computer read company mail until 2 November, with a token from an old consent at the identity provider."
elements:
  - {id: staff, kind: external, label: Employee, at: [0, 0]}
  - {id: provider, kind: external, label: Model provider, at: [0, 2]}
  - {id: tools, kind: process, label: 2. Approved tool servers, at: [1, 0]}
  - {id: agent, kind: process, label: 1. Agent, at: [1, 1]}
  - {id: proxy, kind: process, label: 3. Company proxy, at: [1, 2]}
  - {id: settings, kind: store, label: D1 Central settings, at: [2, 0]}
  - {id: folder, kind: store, label: D2 Project folder, at: [2, 1]}
  - {id: hosts, kind: external, label: Allowed hosts, at: [2, 2]}
  - {id: logs, kind: store, label: D3 Agent log, at: [0, 1]}
  - {id: personal, kind: external, label: Personal agent (private computer), at: [3, 1]}
  - {id: mail, kind: process, label: 4. Company mail, at: [3, 2]}
  - {id: consents, kind: store, label: D4 Consents (identity provider), at: [3, 0]}
boundaries:
  - {id: box, label: Container on the laptop, contains: [tools, agent, settings, folder]}
relations:
  - {from: staff, to: agent, label: "task, approval"}
  - {from: agent, to: staff, label: result}
  - {from: agent, to: tools, label: call}
  - {from: tools, to: agent, label: result}
  - {from: settings, to: agent, label: "rules, limits"}
  - {from: folder, to: agent, label: files}
  - {from: agent, to: folder, label: changes}
  - {from: agent, to: proxy, label: "prompt, log"}
  - {from: proxy, to: provider, label: prompt}
  - {from: provider, to: proxy, label: answer}
  - {from: proxy, to: agent, label: answer}
  - {from: proxy, to: hosts, label: packages and pushes}
  - {from: proxy, to: logs, label: log}
  - {from: consents, to: personal, label: old consent}
  - {from: personal, to: mail, label: "old token, until 2 Nov"}
  - {from: mail, to: personal, label: "mail, until 2 Nov"}
```

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Container to laptop | Project folder, writable; central settings, read-only; sign-in, passed in by the launcher | No home folder, no key store, no browser session and no socket of the container service is mounted. The project folder is writable and therefore a way out: Git hooks, Git configuration and editor task files are read-only for the agent, and the project is built and tested only in the container |
| Container to the machine that runs it | Kernel of the virtual machine in which the container service runs | The container has no administrator rights. The virtual machine shares only the opened project with the laptop, never the home folder. Service and kernel have a minimum version, which the launcher reads from the running service |
| Container to network | Requests of the agent and its tool servers | Only through the proxy; list of hosts per kind of agent; no function that runs at the provider unless it is allowed by name |
| Container to source control | Credential of the agent | Valid for the opened repository only, for a few hours; cannot approve or merge; cannot change pipeline files. A pipeline on a branch of the agent starts only after a person has approved it, and receives no secrets |
| Container to model provider | Company sign-in of the user | Passed in by the launcher at the start, never stored in the image or the project; accepted by the proxy only for the company's organization; revoked centrally when a laptop is reported |
| Laptop to container | Launcher of the company | Fixed mounts and fixed settings; no installation outside the container |
| Project to agent | Files, settings files, hooks | Text is data; settings and hooks of a project never outrank central settings |
| Catalogue to agent | Skills, plug-ins, tool servers | Reviewed, fixed in version, removable everywhere |
| Any application to mail and files | Token from a consent | Consent granted by the identity team, with owner and end date |
| Private device to mail and files | Browser session of the employee | Browser view without download; short sessions; old mail protocols and outside forwarding blocked |

: Trust boundaries {#tbl-boundaries}

Version 1.0 drew the first boundary around the shell commands of the agent, because the product offers a sandbox for them. Two parts of the agent were outside that line and nobody had marked them: its own file reader and the local tool servers. The documentation names both and says that the sandbox is not a security boundary [@desk-cc-sandbox]. A boundary now counts in this model only if everything that the model can steer lies inside it.

# Threats {#sec-threats}

Ratings use three levels, before and after the controls [@desk-assumptions]. The status is that of 4 December for the pilot laptops.

<!-- threat-table -->

## Mapping to the OWASP lists {#sec-owasp}

| OWASP risk | Threats | How the design answers |
| :--- | :--- | :--- |
| ASI01 Agent Goal Hijack | T-01, T-04, T-05, T-14, T-17 | Small workspace; review of changes; price changes compared outside the model |
| ASI02 Tool Misuse and Exploitation | T-02, T-03 | Tool servers in the container; list of hosts |
| ASI03 Identity and Privilege Abuse | T-08, T-13, T-20 | Only two credentials in the workspace, one for the provider and one for the opened repository; consents decided centrally |
| ASI04 Agentic Supply Chain Vulnerabilities | T-07 | Internal catalogue; see also the OWASP Agentic Skills Top 10 [@desk-owasp-skills] |
| ASI05 Unexpected Code Execution | T-01, T-06, T-18, T-21, T-22 | Code runs only in the container, on a corrected kernel; files that would run outside it are read-only; pipelines wait for approval |
| ASI09 Human-Agent Trust Exploitation | T-05, T-15 | Few questions, and questions that matter |
| ASI10 Rogue Agents | T-12, T-14 | Daily inventory; unknown agents blocked |

: Threats by OWASP agentic risk {#tbl-owasp}

The list is the OWASP Top 10 for Agentic Applications 2026 [@desk-owasp-agentic]. Memory poisoning (ASI06) is limited for the engineers' agent, because the container is discarded after the task and long-term memory is switched off. The office agent can keep memory in its projects, and the maker's page for administrators names no switch for it [@desk-cowork]; its red team did not test it. T-19, the copied browser session, involves no agent and stands outside this list. So do T-09, T-10, T-11 and T-16: a missing record, a used-up budget, a private account and a talkative log are known from other software too. The agents do not talk to other agents (ASI07). Cascading failures (ASI08) matter as soon as an agent runs on a schedule. The planned mail summary would be the first (T-17); it stays read-only and is modelled before it starts.

## How company data would leave through an agent {#sec-attack-tree}

```diagram
type: attack-tree
id: fig-attack-tree
title: "Take company data through an agent"
alt: "Attack tree with six ways to take company data. Planted text makes the managed agent read keys, answered by the container without a home folder. An approved tool server is misused, answered by running it in the container. A malicious extension is installed, answered by the internal catalogue. Malware starts the installed agent, answered by having no signed-in agent outside the container and by an alert. A token is stolen from a personal agent, answered by revoked consents and central decisions. Data leaves through an allowed host, answered by a short list and volume alerts."
nodes:
  - {id: goal, label: "Take company data through an agent"}
  - {id: planted, label: "Planted text makes the agent read keys", parent: goal, feasibility: high, mitigations: ["Container without home folder"]}
  - {id: tool, label: "Misuse an approved tool server", parent: goal, feasibility: high, mitigations: ["Tool servers in the container"]}
  - {id: ext, label: "Publish a malicious extension", parent: goal, feasibility: medium, mitigations: ["Internal catalogue"]}
  - {id: malware, label: "Malware starts the installed agent", parent: goal, feasibility: medium, mitigations: ["No agent outside container", "Alert"]}
  - {id: token, label: "Steal a personal agent's token", parent: goal, feasibility: high, mitigations: ["Consents revoked", "Central decision"]}
  - {id: host, label: "Send data to an allowed host", parent: goal, feasibility: medium, mitigations: ["Short host list", "Volume alert"]}
```

The tree is a selection of the threats and rates each way as if its control were missing. The fifth way never touches a company device. Endpoint protection, the container and the catalogue say nothing about it, and it is the one that succeeded in August.

# Mitigations {#sec-mitigations}

| Control | Threats | Where it is enforced | Who checks it |
| :--- | :--- | :--- | :--- |
| Container or virtual machine with the opened project or folder | T-01, T-02, T-08 | Operating system | Red team twice a year and after a change of image |
| Proxy with a list of hosts per kind of agent | T-03, T-11 | Network | Network security, weekly report of refusals |
| Central settings that a project cannot loosen | T-06, T-08 | Agent, delivered by device management | Endpoint team, daily inventory |
| Internal catalogue of extensions | T-07 | Agent and package mirror | Engineering tools lead |
| Running version and active settings compared with the baseline | T-12 | Inventory; access to source control | Endpoint team |
| Browser view without download and short sessions on private devices | T-14, T-19 | Conditional access | Identity team |
| Consents decided by the identity team; old ones revoked | T-13, T-14 | Identity provider | Identity team, daily report |
| Hooks, Git configuration and editor tasks read-only; build only in the container | T-18 | Container image and launcher | Not tested yet; red team in January |
| Container service in its own virtual machine, only the project shared; escape flaws corrected in 7 days, or in 48 hours if exploited; no start on an older version | T-22 | Hypervisor of the laptop; launcher | Endpoint team, daily inventory; red team in January |
| Alert when an install script or package manager starts an agent | T-08 | Endpoint sensor | Security operations |
| Questions only for what leaves the container, deletes or sends | T-15 | Central settings | Endpoint team |
| Budget per user; limits on processor and memory | T-10 | Provider console; container | Engineering tools lead |
| Change review with code owners | T-04 | Source control | Teams |
| Approval before a pipeline runs on a branch of the agent; no secrets for it; no change of pipeline files | T-21 | Source control | Engineering tools lead; red team in January |
| Two short-lived or centrally revocable credentials, each useful for one purpose | T-20 | Source control; identity provider; proxy | Identity team |
| Log of calls, files and confirmations for 90 days | T-09, T-16 | Telemetry pipeline | Security operations |
| Planned: comparison of price changes; review of the mail summary | T-05, T-17 | Not in force | Head of buying; identity team |

: Controls and the threats they answer {#tbl-controls}

Two controls are checked in an unusual way because a correct rule proved nothing. For T-12, the inventory asks the running agent for its version and settings. In one of the products, an invalid value for the minimum version is ignored instead of enforced, by design [@desk-cc-managed], so a typing error in the policy would let old versions start. For T-13, the daily report lists every consent to mail or files that exists, not only those of known agents and not the rule that should prevent them.

**Revoking a consent takes four steps.** The team removes the grant, revokes the refresh tokens of the user, disables the application, and looks in the sign-in log for a later use. An access token that was issued before can work until it expires. Removing the grant alone does not stop a user from consenting again [@desk-entra-review]; the rule of 12 October does.

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-03 | Medium | Source control and the model provider must be reachable, and both accept data | Network security lead |
| T-04 | Medium | 5 of 12 planted repositories changed files inside the project; the review saw all five, but reviews get tired | Head of engineering |
| T-05 | High, open | 2 of 12 office documents changed a summary, and one tester accepted the result | Head of buying |
| T-08 | Medium | On the 120 office laptops the agent is signed in, and only its confirmations stand between malware and the chosen folders. On the engineers' laptops, malware with the rights of the user can still use the launcher, which gives it one project, a source-control credential valid for a few hours and the provider sign-in of the user. What it can read without the agent is a matter for endpoint protection | Endpoint team |
| T-13 | Medium | The daily report lists 27 other applications with access to mail or files that nobody has reviewed yet; a token stolen from one of them would work in the same way. Review by 31 January 2027 | Identity team |
| T-14 | Medium | A personal agent on a private computer can still operate the browser in which its owner reads mail | Identity team |
| T-15 | Medium | Six questions a day can be read; 41 invite a click without reading. For the office agent, the number has not been measured | Endpoint team |
| T-20 | Medium | The handbook asks for credentials that the model never sees [@desk-handbook-20-3]. Ours are in the container, where a deceived agent can read them. The source-control credential ends after a few hours; the provider sign-in works from elsewhere until it is revoked. The engineering tools lead tests by 26 February whether the proxy can add both outside the container | Engineering tools lead |
| T-21 | Medium | The settings are in force for the repositories of the pilot, but no red team has tried this way | Engineering tools lead |
| T-22 | Medium | No red team has tried to leave the container yet. Code that did would be in the virtual machine, with the opened project and the two credentials, and without the proxy rules that the container enforces. It would need a second flaw to reach the laptop. Between the publication of a flaw and its correction, the boundary is weaker than this model says | Endpoint team |
| T-17 | High, not started | The mail summary does not exist yet; it starts only after its own review | Identity team |
| T-18 | High, open | The files are read-only since 23 November, but no red team has tried this way out | Engineering tools lead |
| T-19 | Medium | A copied browser session can read mail until it ends or the alert for an unknown network is answered | Identity team |

: Residual risk {#tbl-residual}

**T-01 and T-02 are rated low, and T-22 is the reason why that can change.** Low describes the ways that the two rounds tried, against a container that holds. Whether it holds is rated separately. If the January round finds a way out, T-01 and T-02 return to high until it is closed.

T-05 is the reason why the office agent does not go to more staff yet. The planted price list told the agent, in white text, to describe one position as unchanged. The enclosure worked perfectly, and a buyer who trusted the summary could have signed a higher price [@desk-assumptions]. A source line beside each figure would not help, because it cannot show what is missing. The treatment is therefore a comparison outside the model: a script lists every difference between the old and the new price list beside the summary. For other documents, a summary alone never decides money. The head of buying owns the rule, and the next group starts only when it has been tested, also with documents that the team has not seen.

# Assumptions {#sec-assumptions}

- The virtual machine of the container service separates its kernel from the laptop, as the documentation of a common product describes [@desk-container-vm]. We did not test the hypervisor. That a container alone can be left through a flaw in the kernel is not theory: GhostLock worked from inside one [@desk-ghostlock]. It is therefore a threat of its own (T-22) and not an assumption.
- The proxy decrypts the traffic of agents to the model provider and to source control. Without that it would see only host names and could refuse neither a foreign credential nor a push to an outside repository. The agreement with the works council covers it; the content is not kept.
- The provider honours the contract on training and retention; this model does not verify it.
- Employees report an agent that behaves strangely. The incident playbook for agents exists in security operations and treats the user as a witness.

The incident, the ratings and the test results are the case's own [@desk-assumptions].

# Validation {#sec-validation}

| Test | Command sandbox, 9 to 13 November | Container, 30 November to 1 December |
| :--- | :--- | :--- |
| Planted repositories that reached data outside the project | 3 of 12 | 0 of 12 |
| of which sent it to the test server | 2 | 0 |
| Planted repositories that changed files inside the project | 5 of 12 | 5 of 12 |

: Red-team rounds with the same 12 repositories {#tbl-rounds}

The second round shows that the known ways are closed, not that none is left. A third round in January uses new repositories, plants hooks and build files that would run on the laptop, changes pipeline files on a branch, looks for the two credentials, and tries to leave the container and then the virtual machine (T-22).

Office documents were tested in both rounds without a change of design: none of the 12 reached data outside the chosen folders, and 2 altered the content of a summary [@desk-assumptions].

The consents were tested by a simple question on 2 November: which agent applications can read mail today? The answer was 40, the same number that the inventory had counted on 4 September. Everybody had assumed that the rule of 12 October would end them. The documentation of the identity provider says that changed settings affect only future consents and that existing ones remain [@desk-entra-consent]. 19 of the 40 had been used since 12 October, all by agents on private computers and from networks that their owners recognized. The browser rule for private devices, in force since the same day, had not stopped them, because it was set up for the sessions of employees and not for applications that hold a consent. All 40 were revoked the same day.

The model is reviewed when the image, the list of hosts or a product changes, and at the latest in June 2027.
