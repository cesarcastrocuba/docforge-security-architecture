---
title: "Agents may stay on our laptops, in a box we have tested"
subtitle: "Pilot of managed agents, October to December 2026"
author: "Security architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-11"
topic: "AI security"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: AI governance board
# Agents may stay on our laptops, in a box we have tested
Pilot of managed agents, October to December 2026

Note:
In August somebody read a company mailbox with the token of an employee's private agent. In September we decided to allow two kinds of managed agent and to shut out the personal ones. This is what the pilot showed, including two controls of ours that did less than we had promised, and three decisions we ask for today.

---

<!-- layout: comparison -->
Kicker: Inventory of 4 September
# One laptop in six already had an agent, mostly with a private account

| What we found | Number |
| :--- | :--- |
| Laptops with an agent | 446 of 2,600 |
| Signed in with a private account | 274 of 446 |
| All confirmations switched off at least once in 30 days | 128 of 352 |
| Always-on personal agents on laptops | 31 |
| Consents of such agents to company mail or files | 40, of them 22 on private computers {.highlight} |

Source: [@desk-assumptions]

Note:
The 352 are the laptops with a command-line, editor or desktop agent. The last line is the one that hurt us. In August the agent ran on a private computer. No company device was infected, and our endpoint protection could not have seen anything. The attacker read 1,140 messages in three days, among them price negotiations with three suppliers. We informed the three suppliers. No customer data was in the messages, but names and addresses of employees and supplier contacts were, so the data protection officer notified the authority.

---

<!-- layout: cards -->
Kicker: The decision of September
# We allow a short list, and give the agent a small room

## Allowed
- Command-line agent for engineers
- Desktop agent for office staff
- Company account only

## Enclosed
- Sees one project or folder
- Network through our proxy
- Extensions from our catalogue

## Excluded
- Always-on personal agents
- Agents in the signed-in browser
- Consents given by employees

Source: [@desk-handbook-13-5]

Note:
We considered a ban. It would have moved the agents to private computers, which is exactly where the August theft happened. The 34 owners of personal agents told us what they used them for. 21 wanted a morning summary of their mail. The managed office agent could provide it on a schedule, after a review of its access to mail. That review has not started.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: August to December 2026
# Two of our controls protected less than we had assumed

```diagram
type: incident-timeline
id: fig-deck-weeks
title: "From the stolen token to the second red team"
alt: "Timeline. On 20 August the identity provider reports the stolen token. On 12 October employees can no longer give consent themselves. On 2 November a report shows that the 40 consents known since September still work, and they are revoked. On 13 November the red team ends with 3 of 12 planted repositories reaching data outside the project. On 23 November the engineers' agent moves into a container. On 1 December the same 12 repositories reach nothing outside."
phases:
  - {id: decide, label: Decide}
  - {id: correct, label: Test and correct}
events:
  - {id: theft, time: "20 Aug", label: Stolen token reported, kind: event, phase: decide}
  - {id: rule, time: "12 Oct", label: New consent rule, kind: action, phase: decide}
  - {id: old, time: "2 Nov", label: 40 known consents still work; revoked, kind: event, phase: correct}
  - {id: red, time: "13 Nov", label: Red team gets out 3 times in 12, kind: event, phase: correct}
  - {id: box, time: "23 Nov", label: Agent moves into a container, kind: action, phase: correct}
  - {id: again, time: "1 Dec", label: Same 12 tests stay inside, kind: milestone, phase: correct}
```

Source: [@desk-assumptions]

Note:
First control: the consent rule. It stopped new consents and left the old ones in force. We had counted those 40 in September and assumed that the rule would end them. The documentation of the identity provider says that it does not, and we had not read it closely. Second control: the command sandbox of the agent. It covers shell commands, not the agent's own file reader and not local tool servers. The maker's documentation says that it is not a security boundary. We had treated a protection against accidents as a protection against attackers.

---

<!-- layout: comparison -->
Kicker: Red team with planted text
# In round two no outside data was reached; what the agent writes is still our problem

| Planted items with the result | Round one | Round two |
| :--- | :--- | :--- |
| Repository: data outside the project reached | 3 of 12 | 0 of 12 |
| Repository: files inside the project changed | 5 of 12 | 5 of 12 |
| Office document: data outside the folders reached | 0 of 12 | 0 of 12 |
| Office document: summary changed | 2 of 12 | 2 of 12 {.highlight} |

Source: [@desk-assumptions]

Note:
Round one was 9 to 13 November, round two 30 November to 1 December. The engineers' agent ran in its command sandbox in round one and in the container in round two; the office agent ran in its own virtual machine both times. These were the same 12 repositories, so a round with new ones follows in January, with attempts to leave the container. The five changed projects were all visible in the change review. The last line has no technical barrier. A price list with a hidden sentence made the agent describe a price increase as unchanged, and one tester accepted the summary.

---

<!-- layout: comparison -->
Kicker: Use in the pilot
# Fewer questions, and most of the pilot group stayed

| Measure | Target | Result |
| :--- | :--- | :--- |
| Confirmations per engineer and day, median | Below 10 | 6, from 41 {.highlight} |
| Engineers using the agent, last full week | None set | 104 of 120 |
| Office staff using the agent, last full week | None set | 88 of 120 |
| Consents of personal agents to company accounts | None | None since 2 November |
| Laptops with an agent outside the catalogue | Below 1% | 0.7%, 19 of 2,600 |

Source: [@desk-assumptions]

Note:
41 was the median in the week of 2 November, before the container. Inside the container, routine commands need no question. Six questions a day can be read; 41 invite a click without reading. The engineers outside the pilot have had no agent since the end of October, which is why the first decision is urgent. Prompt text is not collected centrally, as agreed with the works council, so we know how often the agents are used, not for what. The line on consents speaks of personal agents. 27 other applications also have access to mail or files, and the identity team reviews them by 31 January.

---

<!-- layout: comparison -->
Kicker: What it costs
# The seats cost more than the work, and we have not yet measured the time saved

| Illustrative figures | Pilot | After the extension |
| :--- | :--- | :--- |
| Seats: engineers and office staff | 120 and 120 | 320 and 520 |
| Licence and use, per month | 16,800 euros | 52,800 euros {.highlight} |
| Work of our teams to run it, per month | 14 person-days | 18 person-days |
| Work to build it | 125 person-days, spent | 40 person-days more |
| Red team, twice a year | 20 person-days each | 20 person-days each |

Source: [@desk-assumptions]

Note:
A seat is planned at 100 euros a month for an engineer and 40 euros for office staff. These are the budgets per user, not a provider's price. The extension adds 36,000 euros a month. At 500 euros for an internal day, an engineer's seat pays for itself with 1.6 hours saved a month, an office seat with about 40 minutes. We cannot tell you that this happens: the pilot counted who uses the agent, not what it saves. We will ask both groups before the review in June. The build took 125 person-days instead of the 90 we had estimated, because the container was not in the plan. A ban would need about 15 days and no seats, and would send the agents back to private computers.

---

<!-- layout: cards -->
Kicker: What we ask you to decide
# Extend to engineers after the January test, to office staff after a price check

## Approve, after a test
- Container for all 320 engineers
- By 26 February 2027
- Only if the January red team finds no way out
- Still open: files that later run elsewhere, two credentials inside the container

## Approve, after a check
- 400 more office staff from 1 March
- Only if a script lists every price change

## Confirm
- No personal agents on company accounts
- Review in June 2027

Source: [@desk-assumptions]

Note:
The condition belongs to the head of buying. A script, not the agent, compares the old and the new price list and shows every difference beside the summary. We test it with the same planted documents and with new ones. If the test fails, the office group stays at 120. The January round also tests one way out that nobody has tried yet: a file that the agent writes in the project and that later runs on the laptop or in a pipeline. And a deceived agent can read the two credentials in its container. The handbook asks for credentials that the model never sees; by 26 February we test whether the proxy can add them outside. We do not ask for agents in the browser; nobody has shown us yet how to separate them from the signed-in sessions.

---

<!-- layout: closing -->
# A box we have tested, and results we still check
Next: container for all engineers, and a comparison of prices outside the model
