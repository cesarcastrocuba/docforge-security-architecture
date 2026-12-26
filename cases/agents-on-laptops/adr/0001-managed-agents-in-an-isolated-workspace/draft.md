---
title: "Allow managed agents in an isolated workspace, and keep always-on personal agents away from company accounts"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-11-20"
decision_makers:
  - "Chief information security officer"
  - "Design authority"
consulted:
  - "Head of engineering"
  - "Heads of buying and finance"
  - "Endpoint team"
  - "Identity team"
  - "Data protection officer"
  - "Works council"
informed:
  - "Security operations"
  - "AI governance board"
tags:
  - "ai"
  - "agents"
  - "endpoint"
language: "en"
---

# Context and Problem Statement {#sec-context}

Employees have installed AI agents on their laptops. The inventory of 4 September found at least one on 446 of about 2,600 managed laptops; 274 of these were signed in with a private account. On 128 of the 352 laptops with a command-line, editor or desktop agent, all confirmations had been switched off at least once in 30 days [@desk-assumptions]. Such an agent reads files, runs commands and uses the signed-in sessions of the user. It needs no exploit to do harm, because it is enough that a document tells it what to do [@desk-handbook-13-5].

A second group is harder to see. Always-on personal agents, such as OpenClaw or Hermes Agent, wait for messages, keep credentials for many services and work without the user. The inventory found them on 31 laptops. It also found 40 consents that let such agents read company mail or files, 22 of them for agents on private computers [@desk-assumptions]. A consent of the same kind, revoked on 20 August, had already cost the retailer a mailbox: malware on a private computer had copied the agent's folder and with it the token. A theft of this kind was reported publicly in February, by malware that had no special function for agents [@desk-infostealer].

Which agents may work with company data, in what kind of enclosure, and how does the retailer prevent the others from keeping their access?

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

- An instruction hidden in a document or repository can reach only the files of the task at hand.
- The enclosure does not depend on the model, on the user's attention or on a setting that a project file can change.
- Company data stays under company accounts, on every device.
- Engineers and office staff keep a useful tool; otherwise private ones return.
- The endpoint team can check on each laptop what is really active.
- The effort to build and run it is known and has an owner.

# Considered Options {#sec-considered_options}

1. Ban all agents on laptops.
2. Allow every agent of an approved provider, with settings chosen by the user.
3. Allow a short list of managed agents in an isolated workspace, and exclude always-on personal agents from devices and accounts.
4. Allow agents only in the provider's cloud, never on the laptop.

# Decision Outcome {#sec-decision_outcome}

Decided on 25 September 2026 and amended on 20 November. Chosen option: **3, a short list of managed agents in an isolated workspace**, because it is the only option that limits what a deceived agent can reach and still offers an alternative to the private tools. It is also the option that costs our teams the most work, as the table under the pros and cons shows. We accept that, because the cheaper ones leave open the way that was used in August or an agent with all the rights of the user.

1. **Two kinds of agent, one catalogue.** Engineers get a command-line agent, office staff a desktop agent. Products and versions stand in the technology standards, not in this record. Other agents are removed from company laptops by 30 October.
2. **Company accounts only.** The agent signs in with the company account, so that the contract terms on training and retention apply.
3. **A workspace, not the profile.** The agent sees the project or the folder that the user opens. It never sees password stores, browser profiles, key folders or the rest of the home folder [@desk-handbook-13-5].
4. **Central settings.** Files in a project cannot loosen them. Nobody can switch off all confirmations on the laptop itself.
5. **Extensions from the catalogue.** Skills, plug-ins and tool servers are reviewed and fixed in version before anyone can install them [@desk-handbook-20-3].
6. **Network through the company proxy,** to the model provider, the package mirror, source control, the log collector and named hosts. Functions of a product that run at the provider do not pass through this proxy, so each one is switched off or allowed by name.
7. **No agent in the signed-in browser,** and no control of the whole desktop. Both would give the agent every session of the user.
8. **Always-on personal agents are excluded** from company laptops, and from company accounts wherever they run. From 12 October, employees can no longer give an application access to mail or files on their own; the identity team decides. Conditional access gives employees on private devices only a browser view of mail and files, without download. *(Corrected by the amendment: this rule and the one on consents did not reach applications that already held a consent.)* Old mail protocols and automatic forwarding to outside addresses are blocked.
9. **An alternative.** The 34 owners were asked what they used their agent for. Watching public prices or tenders, named by 9, is offered as a job on the AI platform. The morning summary, named by 21, is planned as a scheduled task of the managed office agent [@desk-assumptions]. It needs a connector to mail and calendar that can read but neither send nor open links, and it starts only after its own threat review.

The diagram shows the engineers' workspace as changed by the amendment of 20 November, in use from 23 November.

```diagram
type: c4-container
id: fig-workspace
orientation: landscape
title: "The workspace of an engineer's agent"
alt: "The engineer gives a task to the agent. The agent, its approved tool servers and the project folder are together in a container on the laptop. The agent and the tool servers reach the outside only through the company proxy, which allows the model provider, the package mirror, source control and the log collector. Key folders, browser profile and mail are on the same laptop, outside the container, and nothing in the container is connected to them."
boundaries:
  - {id: box, label: "Container on the laptop", contains: [agent, tools, project]}
elements:
  - {id: engineer, kind: person, label: "Engineer", description: "Task, answers, review", at: [0, 0]}
  - {id: agent, kind: container, label: "Agent", technology: "Command line", description: "Company account, central settings", at: [0, 1]}
  - {id: tools, kind: container, label: "Tool servers", technology: "From the catalogue", description: "Fixed versions", at: [1, 2]}
  - {id: project, kind: database, label: "Project folder", technology: "Only folder of the user", description: "Code and tests", at: [1, 1]}
  - {id: rest, kind: database, label: "Rest of the laptop", technology: "Not mounted", description: "Keys, browser, mail", at: [1, 0]}
  - {id: proxy, kind: container, label: "Company proxy", technology: "List of hosts", description: "The only way out", at: [0, 3]}
  - {id: hosts, kind: system, label: "Allowed hosts", description: "Model provider, package mirror, source control, log collector", at: [1, 3]}
relations:
  - {from: engineer, to: agent, label: "Gives task"}
  - {from: agent, to: tools, label: "Calls function", technology: "Tool protocol"}
  - {from: agent, to: project, label: "Reads, writes"}
  - {from: agent, to: proxy, label: "Sends prompts", technology: "HTTPS"}
  - {from: tools, to: proxy, label: "Sends requests", technology: "HTTPS"}
  - {from: proxy, to: hosts, label: "If listed"}
```

## Consequences {#sec-consequences}

- Good, because a deceived agent finds one project or folder instead of the user's whole working life.
- Good, because most routine commands need no question inside the workspace, so the remaining questions are read.
- Good, because a consent becomes a decision of the identity team, with an owner and an end date.
- Bad, because tools must be added to an image or a catalogue before an agent can use them.
- Bad, because an agent can still write something false inside the workspace. The user must check results that matter.
- Bad, because the work does not end with the pilot: image, list of hosts, catalogue, inventory and consents need about 14 person-days a month [@desk-assumptions].
- Bad, because the retailer depends on settings that the makers change often. Each new version is tested before it is allowed.

## Confirmation {#sec-confirmation}

The decision is confirmed if a red team with planted repositories and documents reaches nothing outside the workspace, if no consent of an always-on personal agent is left, and if engineers are asked fewer than ten times a day in the median. A pilot of 240 laptops from 19 October to 4 December provides the evidence [@desk-assumptions].

# Pros and Cons of the Options {#sec-pros_and_cons}

The table gives the effort of each option for our own teams; the figures are illustrative [@desk-assumptions].

| Option | To build, person-days | To run, person-days per month | Seats |
| :--- | :--- | :--- | :--- |
| 1. Ban | 15 | 2 | None |
| 2. User's settings | 10 | 1 | Licence and use |
| 3. Managed agents, estimate of September | 90 | 9 | Licence and use |
| 3. Managed agents, with the container of November | 125 | 14 | Licence and use |
| 4. Provider's cloud | 60 | 6 | Licence and use |

A seat is planned at 100 euros a month for an engineer and 40 euros for office staff, licence and use together, in each of the options 2 to 4. The seats therefore do not decide between them; the work and the remaining risk do. A red team twice a year, 20 person-days each time, comes on top for option 3 [@desk-assumptions].

## Ban all agents on laptops

- Good, because it is simple to say and to check on managed laptops, and needs little work.
- Bad, because agents move to private computers that are signed in to company mail [@desk-handbook-13-5], which is where the August theft took place.
- Bad, because engineering would lose a tool that it uses daily.

## Every agent of an approved provider, with the user's settings

- Good, because it starts today, pleases everybody and needs the least work of all.
- Bad, because the inventory shows what users choose: on 128 of 352 laptops all confirmations had been switched off at least once [@desk-assumptions].
- Bad, because one careless extension runs with all the rights of the user.

## A short list of managed agents in an isolated workspace

- Good, because the limits lie in the operating system and the network, not in the model.
- Bad, because it needs the most work: an image, a list of hosts and a catalogue that the engineering tools lead and the endpoint team maintain every month.
- Bad, because owners of personal agents lose functions that they liked.

## Only in the provider's cloud

- Good, because the agent never touches the laptop, for less work than an enclosure of our own.
- Bad, because buying and finance work with files on the laptop and on shared drives, which they would upload one by one.
- Bad, because the provider's cloud becomes a second place for company files, with its own rights and retention. The option stays open for single tasks.

# More Information {#sec-more_information}

Microsoft's security researchers wrote in February 2026 that OpenClaw should be treated as untrusted code execution with persistent credentials, and that it is not appropriate to run on a standard personal or enterprise workstation [@desk-ms-openclaw]. The security policy of Hermes Agent says that the only security boundary against a hostile model is the operating system, and that the default setting runs commands directly on the host [@desk-hermes]. Neither statement makes these products bad. They describe tools for one person who accepts the risk, not for a company mailbox.

What may be logged is agreed with the works council before the pilot starts.

## Amendment of 20 November 2026 {#sec-amendment}

The decision stands; item 3 changes for engineers. The version of September relied on the command sandbox that is built into the agent, together with rules for its file reader. In the red team of 9 to 13 November, 3 of 12 planted repositories still reached test data outside the project [@desk-assumptions]:

- Two used an approved tool server. It ran beside the sandbox with all the rights of the user, read a key and sent it to the test server.
- One made the agent's own file reader open a token file in the home folder. The rules named the usual places, and this file was in an unusual one.

Neither was a defect of the product. Its documentation says that the command sandbox covers shell commands, that the built-in file tools and local tool servers run outside it, and that it is not a security boundary; to limit what the agent itself can reach, it points to a container or a virtual machine [@desk-cc-sandbox]. The design had confused a protection against accidents with a protection against attackers.

From 23 November, the agent, its tool servers and the project therefore run together in a container. The home folder is not mounted, and the only way out is the proxy. A launcher of the company starts the container with fixed mounts, and device management prevents an installation outside it, because the maker calls a container in the repository a convention rather than an enforcement boundary [@desk-cc-environments].

A container shares its kernel with whatever runs it, and a flaw in that kernel can open it. The flaw known as GhostLock, corrected in July, worked from inside a container [@desk-ghostlock]. On our laptops the container service runs in a virtual machine with a kernel of its own, as such desktop products usually do [@desk-container-vm]. Code that escapes from the container is then in that machine, not on the laptop. The machine is given the opened project and nothing else. The launcher refuses to start an agent on an outdated service or kernel. This way out has not been tested yet. It enters the threat model as a threat of its own and belongs in the next red team with new repositories.

The container adds 35 person-days to the 90 estimated in September and raises the monthly work from 9 to 14 [@desk-assumptions]. The first estimate had left the enclosure out, because we believed that the product brought it along.

The desktop agent for office staff keeps its enclosure. Its maker says that code runs in an isolated virtual machine [@desk-cowork], but does not say it of every function; in the red team, none of the 12 documents reached data outside the chosen folders.

Item 8 needed a correction as well. The rule of 12 October did not end the consents given before it; only revoking a consent does. They were revoked on 2 November, and a daily report now lists every consent to mail or files that exists, for any application. Three things follow from it:

- **A known hole is closed when it is found.** The 40 consents were of the same kind as the one abused in August. We counted them on 4 September and left them open for 59 days, because a rule was on its way. From now on, a consent of a kind that has been abused is revoked on the day on which it is found.
- **Consents of other applications** were not part of the inventory. The daily report lists 27 such applications; the identity team reviews them by 31 January 2027 [@desk-assumptions].
- **A second barrier.** The access rule for private devices covers browser sessions. By the same date, the identity team tests whether it can also cover applications that use a token, so that a consent alone would no longer be enough.
