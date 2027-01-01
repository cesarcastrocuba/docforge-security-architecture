# Protected from Day 1, connected step by step

*Security for the acquired chain*

Security architecture · 2024-07-05
# Protected from Day 1, connected step by step

<sub>INTEGRATION BOARD</sub>

Security for the acquired chain

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 19.6

<details>
<summary>Speaker notes</summary>

Four months to closing, and no access to their systems until then. We ask the board to approve a Day-1 baseline and a connection zone, and their cost. Everything about results here is a target.

</details>

## What we are buying

An estate we have only seen from outside

<sub>WHAT DUE DILIGENCE FOUND</sub>

## An estate we cannot see, with doors already open

### Exposure

- 14 internet-exposed services
- 2 of them remote desktop

### Credentials

- Leaked credentials for 9 accounts
- One directory for everything

### Visibility

- Endpoint detection on about 61% of devices
- A security team of three

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 19.6

<details>
<summary>Speaker notes</summary>

This is from the data room, interviews and the external assessment; we will know more only after closing, including how the store networks are built. One finding will outlast Day 1: the webshop, with 1.4 million customer accounts, runs on a platform out of vendor support and must keep trading until its customers have moved. Customers pay on a payment provider's page, but the shop still has a PCI DSS duty that an unsupported platform cannot fully meet, so its card-acquiring bank has to agree to any interim solution. We will report how we protect it with the 30-day assessment.

</details>

<sub>THREE WAYS TO CONNECT THE ESTATES</sub>

## Only a baseline and a connection zone are both safe and usable on Day 1

| Option | Safe on Day 1 | Business works together |
|:--- |:--- |:--- |
| Full connection and two-way trust | No | Yes |
| No connection for six months | Yes | No |
| Day-1 baseline and connection zone | Yes | Yes, nine flows from week one |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 19.6

<details>
<summary>Speaker notes</summary>

Full connection spreads any compromise of the acquired estate at once. No connection blocks email, collaboration and finance reporting, which the integration plan needs from the first week.

</details>

## The design for closing day

Detection first, connection later

<sub>HOW A COMPROMISE COULD CROSS ON DAY 1</sub>

## Every way in has an answer before the first flow opens

<a id="fig-deck-cross"></a>

![Attack tree. A compromise could cross into the acquirer through an exposed remote desktop service, closed before closing as a deal condition; through leaked credentials, which the target resets before closing, with every privileged credential reset again on Day 1 and multi-factor authentication added; from an unmonitored device, answered by endpoint detection rolled out from Day 1, with uncovered devices kept out of the connection zone; by using access an attacker planted before closing, answered by detection before any connection; or by abusing the link between the estates, answered by a trust limited to three applications and nine filtered flows.](draft_files/diagram-1.svg)

Figure 1. Attack tree diagram: A compromise crosses into the acquirer on Day 1

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 19.6

<details>
<summary>Speaker notes</summary>

Feasibility is rated as things stand today, before any of these controls exist. The nine leaked accounts are reset by the target before closing. On Day 1 we reset every privileged credential ourselves, because we cannot verify the target's work until then. Of the five answers, the connection zone comes last: no flow opens until detection reports from every system behind it. Reaching 99% of the estate takes about three weeks, and a device without detection stays outside the zone until it has it.

</details>

<sub>THREE MOMENTS</sub>

## Prepared before closing, enforced on Day 1, assessed in 30 days

### Before closing

- Licences, collector and retainer pre-staged
- Runbook agreed under clean-team rules

### Day 1

- Detection rollout to every device
- Privileged resets; MFA on remote access and email

### First 30 days

- Gap assessment against 18 standards
- Work packages for the tranches

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 19.6

<details>
<summary>Speaker notes</summary>

The target closes the exposed services and resets the nine leaked credentials as a deal condition. The privileged resets of Day 1 are a second, wider step that we run ourselves. The 30-day assessment uses what Day 1 gives us, detection and logs, rather than a questionnaire.

</details>

<sub>WHAT COULD GO WRONG</sub>

## Three risks we plan for

### Breaking trading

- Credential resets hit hidden dependencies
- Owners named for each reset

### Slowing the integration

- Flows wait for checks
- One owner approves each widening

### Something already inside

- A dormant tool or account
- Detection before connection

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 19.6

<details>
<summary>Speaker notes</summary>

Stores tolerate two hours offline at most (handbook Section 6.6), so every store change runs overnight. The chief information security officer approves each widening of the connection zone.

</details>

<sub>TARGETS WE WILL REPORT AGAINST</sub>

## Four targets for the first year

- Endpoint detection on the acquired estate: from 61% to 99% within three weeks
- Internet-exposed services: none before closing
- Incidents crossing between the estates in the first year: none
- Gaps with owners and dates in the tranches: within 30 days

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 19.6

<details>
<summary>Speaker notes</summary>

We report against these to the board monthly during the first tranche.

</details>

<sub>WHAT WE ASK YOU TO APPROVE</sub>

## About 1.3 million euros for the first six months

### Baseline

- Licences and log collector
- Incident response retainer

### Team

- Eight people for six months
- A Day-1 runbook with the target

### Plan

- Gap assessment in 30 days
- Work packages in the tranches

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 19.6

## Both estates protected from the first hour

Next: the closing-day runbook with the target's security team
