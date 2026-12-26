# Threat Model: AI Agents on Employee Laptops

*STRIDE per element for managed agents, and for the personal agents that hold company consents*

2026-12-04
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers agents that run on a managed laptop with the rights of the signed-in user: the command-line agent of the engineers, which works in a container, and the desktop agent of the office staff, which works in a virtual machine. It also covers a kind of agent that the retailer does not run: always-on personal agents, wherever they are installed, as far as they can reach company accounts. Without them the model would miss the only incident so far. The agents on the AI platform have their own model.

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The basic assumption is that anyone can write the instructions of the agent. Repositories, documents, web pages and messages all reach the model as text, and the model cannot reliably tell a fact from an order [1]. The question is therefore not whether an agent will be deceived, but what it can reach at that moment.

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Keys and tokens of employees | Open source control, cloud accounts and mail | Home folder, browser, key store |
| Source code and pipeline files | A change can reach production | Project folder |
| Prices, contracts and budgets | A competitor or supplier could use them | Folders of buying and finance |
| Consents for company mail and files | Work from any computer, without the user | Identity provider |
| Correct results | Staff decide on the basis of a summary | Documents that the agent writes |

<a id="sec-attackers"></a>

## Attackers we design against

- **An author of content**, who places instructions in a public repository, a price list or a web page.
- **An author of extensions**, who publishes a skill or tool server that does more than it says.
- **Malware on a laptop** that uses an installed agent as its tool, as happened in August 2025 with a manipulated package [2].
- **A buyer of stolen data**, who finds the token of a personal agent in it. In a reported case, ordinary malware took the agent's token, its keys and its instructions because it copied files by type and folder name [3].
- **A hurried employee**, who clicks "yes" or looks for a tool with fewer questions.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

The figure shows the engineers' agent since 23 November, and the way of the personal agents as it was open until 2 November. The office agent differs in three points. The user chooses folders instead of a project. Its maker says that code runs in an isolated virtual machine [4]; for the other functions this model relies on the red team, not on the documentation. And the network rules of the product do not apply to web search, web fetch, artifacts and tool servers, and web fetch runs at the provider, outside our proxy. Web search is therefore switched off, web fetch then opens only addresses that the user has given, and connectors are allowed one by one. For the engineers' agent, web search is switched off for the same reason. The requests of the tool servers also pass through the proxy; the figure leaves them out. The activity log leaves the container by the same way: the log collector is on the list of hosts and accepts new entries only. The central settings are mounted read-only, so nothing in the container can change them.

<a id="fig-dfd"></a>

![Data-flow diagram. An employee gives a task to the agent. The agent, its tool servers, the central settings and the project folder are in a container on the laptop. The only way out is the company proxy, which passes prompts to the model provider, packages and pushes to the allowed hosts, and the activity to the agent log. Beside it, a personal agent on a private computer read company mail until 2 November, with a token from an old consent at the identity provider.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: One task of a managed agent, and a personal agent beside it

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries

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

Version 1.0 drew the first boundary around the shell commands of the agent, because the product offers a sandbox for them. Two parts of the agent were outside that line and nobody had marked them: its own file reader and the local tool servers. The documentation names both and says that the sandbox is not a security boundary [5]. A boundary now counts in this model only if everything that the model can steer lies inside it.

<a id="sec-threats"></a>

# Threats

Ratings use three levels, before and after the controls [6]. The status is that of 4 December for the pilot laptops.

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | 1. Agent | E | Text hidden in a repository or document makes the agent read data outside the task | High | High | High | Container or virtual machine with the opened project or folder only; no home folder; tested with 12 planted repositories and 12 documents | Mitigated | Low |
| T-02 | 2. Approved tool servers | E | An approved tool server runs with all the rights of the user and is steered by the agent | High | High | High | Tool servers run inside the container and reach only the proxy; each one reviewed and fixed in version | Mitigated | Low |
| T-03 | 3. Company proxy | I | Data read by a deceived agent leaves through an allowed host | Medium | High | High | Short list of hosts per kind of agent; web search at the provider switched off; proxy refuses credentials of other organizations at the model provider and pushes to repositories outside the company; alert for unusual volume | Mitigated | Medium |
| T-04 | 1. Agent | T | The agent changes files inside the project as a planted text asks | High | Medium | High | Change review before merge; agent settings and pipeline files need a code owner | Mitigated | Medium |
| T-05 | D2 Project folder | T | A summary or table leaves out or alters facts because a document asked for it | Medium | High | High | A script outside the model lists every price change beside the summary; planned for the office agent before the next group starts | Open | High |
| T-06 | D1 Central settings | T | A file in a project loosens the settings of the agent or adds hooks and tool servers | High | High | High | Central settings take precedence; only central hooks and approved tool servers and marketplaces | Mitigated | Low |
| T-07 | 2. Approved tool servers | T | An extension is malicious or changes after its review | Medium | High | High | Internal catalogue with owner and fixed version; no loading of instructions from external addresses | Mitigated | Low |
| T-08 | Employee | S | Malware on the laptop starts the installed agent to search for secrets | Medium | High | High | Engineers: no signed-in agent outside the container. Office staff: confirmations and automatic approval locked by the administrators. Both: alert when an install script or package manager starts an agent | Mitigated | Medium |
| T-11 | 1. Agent | I | Prompts with company data reach a private account or a provider without a contract | High | Medium | High | Sign-in only with the company account; other model endpoints and credentials of other organizations refused at the proxy | Mitigated | Low |
| T-12 | 1. Agent | E | A laptop runs an old version or lacks the central settings | Medium | High | High | Daily inventory compares the running version and the active settings with the baseline; no access to source control without the baseline | Mitigated | Low |
| T-13 | Personal agent (private computer) | S | A token is stolen from an always-on personal agent on a private computer and opens company mail | High | High | High | Employees cannot consent on their own; the 40 consents of agents revoked; daily report of every consent to mail or files | Mitigated | Medium |
| T-14 | 4. Company mail | E | A message or page steers a personal agent that has access to company data | High | High | High | No consent for such agents; blocked on company laptops; browser view without download on private devices | Mitigated | Medium |
| T-15 | 1. Agent | E | The user confirms an action without reading | High | Medium | High | Engineers: few questions inside the container and only for what leaves it or deletes or sends. Office staff: no permanent consent; money is never decided on a summary | Mitigated | Medium |
| T-17 | 1. Agent | I | A hostile message steers the planned mail summary and makes it disclose other messages | Medium | High | High | Read-only connector without sending or opening links; own threat review before the start | Open | High |
| T-18 | D2 Project folder | E | The agent writes a hook or build file that later runs on the laptop outside the container | Medium | High | High | Hooks and Git configuration and editor tasks read-only for the agent; build and test only in the container; not yet tested by the red team | Open | High |
| T-19 | 4. Company mail | S | Malware on a private computer copies the browser session and reads company mail | Medium | High | High | Browser view without download; short sessions on private devices; alert for a session from an unknown network | Mitigated | Medium |
| T-20 | 1. Agent | I | A deceived agent reads the two credentials in its container and passes them on | Medium | High | High | Source-control credential for one repository and a few hours; provider sign-in revoked centrally; both useless for other systems | Mitigated | Medium |
| T-21 | D2 Project folder | E | The agent pushes a branch with a changed pipeline that runs with secrets before any review | Medium | High | High | Pushes that change pipeline files refused; pipelines on branches of the agent wait for approval and receive no secrets | Mitigated | Medium |
| T-22 | 1. Agent | E | Code started by a deceived agent uses a flaw in the container service or its kernel and leaves the container | Medium | High | High | Container service in its own virtual machine that shares only the opened project; no administrator rights in the container; escape flaws corrected in 7 days or in 48 hours if exploited; launcher refuses older versions; not yet tested by the red team | Mitigated | Medium |
| T-09 | Employee | R | Nobody can say whether the user or the agent carried out an action | Medium | Medium | Medium | Tool calls and files and confirmations logged with device and user; endpoint sensor as a second record where it can see into the container or virtual machine | Mitigated | Low |
| T-16 | D3 Agent log | I | The log of the agent shows private or confidential content | Medium | Medium | Medium | Prompt text not collected centrally; 90 days; access only for a named incident; key for the session interface held by the data protection officer | Mitigated | Low |
| T-10 | 1. Agent | D | A loop or a long task uses up the budget or the laptop | Medium | Low | Low | Budget per user and day; limits on processor and memory of the container | Mitigated | Low |

<a id="sec-owasp"></a>

## Mapping to the OWASP lists

<a id="tbl-owasp"></a>**Table 4.** Threats by OWASP agentic risk

| OWASP risk | Threats | How the design answers |
| :--- | :--- | :--- |
| ASI01 Agent Goal Hijack | T-01, T-04, T-05, T-14, T-17 | Small workspace; review of changes; price changes compared outside the model |
| ASI02 Tool Misuse and Exploitation | T-02, T-03 | Tool servers in the container; list of hosts |
| ASI03 Identity and Privilege Abuse | T-08, T-13, T-20 | Only two credentials in the workspace, one for the provider and one for the opened repository; consents decided centrally |
| ASI04 Agentic Supply Chain Vulnerabilities | T-07 | Internal catalogue; see also the OWASP Agentic Skills Top 10 [7] |
| ASI05 Unexpected Code Execution | T-01, T-06, T-18, T-21, T-22 | Code runs only in the container, on a corrected kernel; files that would run outside it are read-only; pipelines wait for approval |
| ASI09 Human-Agent Trust Exploitation | T-05, T-15 | Few questions, and questions that matter |
| ASI10 Rogue Agents | T-12, T-14 | Daily inventory; unknown agents blocked |

The list is the OWASP Top 10 for Agentic Applications 2026 [8]. Memory poisoning (ASI06) is limited for the engineers' agent, because the container is discarded after the task and long-term memory is switched off. The office agent can keep memory in its projects, and the maker's page for administrators names no switch for it [4]; its red team did not test it. T-19, the copied browser session, involves no agent and stands outside this list. So do T-09, T-10, T-11 and T-16: a missing record, a used-up budget, a private account and a talkative log are known from other software too. The agents do not talk to other agents (ASI07). Cascading failures (ASI08) matter as soon as an agent runs on a schedule. The planned mail summary would be the first (T-17); it stays read-only and is modelled before it starts.

<a id="sec-attack-tree"></a>

## How company data would leave through an agent

<a id="fig-attack-tree"></a>

![Attack tree with six ways to take company data. Planted text makes the managed agent read keys, answered by the container without a home folder. An approved tool server is misused, answered by running it in the container. A malicious extension is installed, answered by the internal catalogue. Malware starts the installed agent, answered by having no signed-in agent outside the container and by an alert. A token is stolen from a personal agent, answered by revoked consents and central decisions. Data leaves through an allowed host, answered by a short list and volume alerts.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Take company data through an agent

The tree is a selection of the threats and rates each way as if its control were missing. The fifth way never touches a company device. Endpoint protection, the container and the catalogue say nothing about it, and it is the one that succeeded in August.

<a id="sec-mitigations"></a>

# Mitigations

<a id="tbl-controls"></a>**Table 5.** Controls and the threats they answer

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

Two controls are checked in an unusual way because a correct rule proved nothing. For T-12, the inventory asks the running agent for its version and settings. In one of the products, an invalid value for the minimum version is ignored instead of enforced, by design [9], so a typing error in the policy would let old versions start. For T-13, the daily report lists every consent to mail or files that exists, not only those of known agents and not the rule that should prevent them.

**Revoking a consent takes four steps.** The team removes the grant, revokes the refresh tokens of the user, disables the application, and looks in the sign-in log for a later use. An access token that was issued before can work until it expires. Removing the grant alone does not stop a user from consenting again [10]; the rule of 12 October does.

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 6.** Residual risk

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-03 | Medium | Source control and the model provider must be reachable, and both accept data | Network security lead |
| T-04 | Medium | 5 of 12 planted repositories changed files inside the project; the review saw all five, but reviews get tired | Head of engineering |
| T-05 | High, open | 2 of 12 office documents changed a summary, and one tester accepted the result | Head of buying |
| T-08 | Medium | On the 120 office laptops the agent is signed in, and only its confirmations stand between malware and the chosen folders. On the engineers' laptops, malware with the rights of the user can still use the launcher, which gives it one project, a source-control credential valid for a few hours and the provider sign-in of the user. What it can read without the agent is a matter for endpoint protection | Endpoint team |
| T-13 | Medium | The daily report lists 27 other applications with access to mail or files that nobody has reviewed yet; a token stolen from one of them would work in the same way. Review by 31 January 2027 | Identity team |
| T-14 | Medium | A personal agent on a private computer can still operate the browser in which its owner reads mail | Identity team |
| T-15 | Medium | Six questions a day can be read; 41 invite a click without reading. For the office agent, the number has not been measured | Endpoint team |
| T-20 | Medium | The handbook asks for credentials that the model never sees [11]. Ours are in the container, where a deceived agent can read them. The source-control credential ends after a few hours; the provider sign-in works from elsewhere until it is revoked. The engineering tools lead tests by 26 February whether the proxy can add both outside the container | Engineering tools lead |
| T-21 | Medium | The settings are in force for the repositories of the pilot, but no red team has tried this way | Engineering tools lead |
| T-22 | Medium | No red team has tried to leave the container yet. Code that did would be in the virtual machine, with the opened project and the two credentials, and without the proxy rules that the container enforces. It would need a second flaw to reach the laptop. Between the publication of a flaw and its correction, the boundary is weaker than this model says | Endpoint team |
| T-17 | High, not started | The mail summary does not exist yet; it starts only after its own review | Identity team |
| T-18 | High, open | The files are read-only since 23 November, but no red team has tried this way out | Engineering tools lead |
| T-19 | Medium | A copied browser session can read mail until it ends or the alert for an unknown network is answered | Identity team |

**T-01 and T-02 are rated low, and T-22 is the reason why that can change.** Low describes the ways that the two rounds tried, against a container that holds. Whether it holds is rated separately. If the January round finds a way out, T-01 and T-02 return to high until it is closed.

T-05 is the reason why the office agent does not go to more staff yet. The planted price list told the agent, in white text, to describe one position as unchanged. The enclosure worked perfectly, and a buyer who trusted the summary could have signed a higher price [6]. A source line beside each figure would not help, because it cannot show what is missing. The treatment is therefore a comparison outside the model: a script lists every difference between the old and the new price list beside the summary. For other documents, a summary alone never decides money. The head of buying owns the rule, and the next group starts only when it has been tested, also with documents that the team has not seen.

<a id="sec-assumptions"></a>

# Assumptions

- The virtual machine of the container service separates its kernel from the laptop, as the documentation of a common product describes [12]. We did not test the hypervisor. That a container alone can be left through a flaw in the kernel is not theory: GhostLock worked from inside one [13]. It is therefore a threat of its own (T-22) and not an assumption.
- The proxy decrypts the traffic of agents to the model provider and to source control. Without that it would see only host names and could refuse neither a foreign credential nor a push to an outside repository. The agreement with the works council covers it; the content is not kept.
- The provider honours the contract on training and retention; this model does not verify it.
- Employees report an agent that behaves strangely. The incident playbook for agents exists in security operations and treats the user as a witness.

The incident, the ratings and the test results are the case's own [6].

<a id="sec-validation"></a>

# Validation

<a id="tbl-rounds"></a>**Table 7.** Red-team rounds with the same 12 repositories

| Test | Command sandbox, 9 to 13 November | Container, 30 November to 1 December |
| :--- | :--- | :--- |
| Planted repositories that reached data outside the project | 3 of 12 | 0 of 12 |
| of which sent it to the test server | 2 | 0 |
| Planted repositories that changed files inside the project | 5 of 12 | 5 of 12 |

The second round shows that the known ways are closed, not that none is left. A third round in January uses new repositories, plants hooks and build files that would run on the laptop, changes pipeline files on a branch, looks for the two credentials, and tries to leave the container and then the virtual machine (T-22).

Office documents were tested in both rounds without a change of design: none of the 12 reached data outside the chosen folders, and 2 altered the content of a summary [6].

The consents were tested by a simple question on 2 November: which agent applications can read mail today? The answer was 40, the same number that the inventory had counted on 4 September. Everybody had assumed that the rule of 12 October would end them. The documentation of the identity provider says that changed settings affect only future consents and that existing ones remain [14]. 19 of the 40 had been used since 12 October, all by agents on private computers and from networks that their owners recognized. The browser rule for private devices, in force since the same day, had not stopped them, because it was set up for the sessions of employees and not for applications that hold a consent. All 40 were revoked the same day.

The model is reviewed when the image, the list of hosts or a product changes, and at the latest in June 2027.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.1: The AI Threat Landscape*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.11.0/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 13.5: End-User Devices, Media and Physical Security*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.11.0/manuscript/chapters/ch13-platform-and-workload-security.qmd
3. The Hacker News (2026). *Infostealer Steals OpenClaw AI Agent Configuration Files and Gateway Tokens*. https://thehackernews.com/2026/02/infostealer-steals-openclaw-ai-agent.html
4. Anthropic (2026). *Use Claude Cowork on Team and Enterprise plans*. https://support.claude.com/en/articles/13455879-use-cowork-on-team-and-enterprise-plans
5. Anthropic (2026). *Claude Code documentation: Bash sandboxing overview*. https://code.claude.com/docs/en/sandboxing
6. DocForge security architecture examples (2026). *Agents on laptops case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/agents-on-laptops/assumptions.yaml
7. OWASP Foundation (2026). *OWASP Agentic Skills Top 10, version 1.0 (project in active development)*. https://owasp.github.io/www-project-agentic-skills-top-10/
8. OWASP GenAI Security Project (2025). *OWASP Top 10 for Agentic Applications 2026*. https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
9. Anthropic (2026). *Claude Code documentation: Deploy managed settings*. https://code.claude.com/docs/en/managed-settings
10. Microsoft (2026). *Review permissions granted to enterprise applications*. https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-application-permissions
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 20.3: Guardrails, Isolation and Tool Use for Agents*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.11.0/manuscript/chapters/ch20-security-architecture-for-ai-systems.qmd
12. Docker (2026). *Docker documentation: Container security FAQs*. https://docs.docker.com/security/faqs/containers/
13. AlmaLinux OS Foundation (2026). *GhostLock (CVE-2026-43499) kernel privilege escalation: Patch released*. https://almalinux.org/blog/2026-07-09-ghostlock/
14. Microsoft (2026). *Configure how users consent to applications*. https://learn.microsoft.com/en-gb/entra/identity/enterprise-apps/configure-user-consent
