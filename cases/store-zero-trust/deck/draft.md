# Every store session named, every store still trading

*Zero trust access for store and warehouse staff*

Security architecture · 2025-02-21
# Every store session named, every store still trading

<sub>SECURITY AND STORE OPERATIONS STEERING GROUP</sub>

Zero trust access for store and warehouse staff: design and pilot approval

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 10.6

<details>
<summary>Speaker notes</summary>

Today any device on a store network reaches the store system, the stock application and the order back office. We ask the steering group for two things: approve the design, and approve a pilot in one region of 30 stores. Everything in this deck about results is a target; nothing has been built yet. Three parts: why the store network cannot stay a trust zone, the design and what it costs us in risk, and the plan with its effort.

</details>

## Why the store network cannot stay trusted

The network decides today, not the person or the device

<sub>WHAT THE ATTACK-PATH ANALYSIS FOUND</sub>

## Most paths to domain administrator run through stores

### Attack paths

- 2,140 identities with a path to domain administrator
- Most of them through store systems

### Devices

- About 2,900 shared handhelds
- 900 back-office PCs, 1,300 tills

### Network

- 46 broad store-network rules
- Payment terminals already segmented

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Sections 7.6 and 10.6, Appendix A.6

<details>
<summary>Speaker notes</summary>

A compromised back-office PC or a stolen handheld reaches every store system. Removing standing privilege and consolidating the directories are already under way in their own programmes; staff access in stores is the remaining open door. This programme closes the door but does not remove the attack paths alone: the privileged access programme removes local administrator rights region by region, and our waves follow it.

</details>

## The design we chose

Central decisions, enforced in each site

<sub>THREE DESIGNS COMPARED</sub>

## Only a gateway in each site removes network trust and keeps trading

| Option | Removes network trust | Trades through an outage | Main cost |
|:--- |:--- |:--- |:--- |
| Store network as trust zone, MFA at login | No | Yes | Leaves the attack paths open |
| Central identity-aware proxy only | Yes | No | Sales and stock stop when the link fails |
| Enclave gateway per site with a cache | Yes | Yes, sales and stock for 3 to 4 hours | A gateway pair in 184 sites to run and protect |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 10.6

<details>
<summary>Speaker notes</summary>

The central proxy is what office staff use, and it works there (handbook Section 10.4). In a store, a lost connection would stop sales and stock. The gateway asks the central decision point for every session while the link is up. Only when the decision point is unreachable does it fall back to cached decisions, which are valid for 4 hours. The site count is 180 stores and four distribution centres.

</details>

<sub>WHEN THE LINK FAILS</sub>

## Trading continues, money does not move on stale trust

### Sales and stock

- Cache read only when the decision point is unreachable
- Staff already signed in, for 3 to 4 hours

### Refunds, prices, administration

- Refused while offline
- Fail closed by design

### Every decision

- Logged in the site
- Forwarded when the link returns

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 10.6

<details>
<summary>Speaker notes</summary>

Online, every new session is a fresh central decision, and active sessions are re-decided every hour, so an entry is at most about an hour old when the link fails. It expires 4 hours after its decision, which leaves staff at least about 3 hours. After that, and for a cashier who was not signed in, the tills' offline mode carries sales within the 2-hour tolerance; stock functions stop. The 4 hours come from the handbook; the hourly re-decision is our own choice.

</details>

<sub>WHAT THE DESIGN ANSWERS</sub>

## Four ways in, each one closed or bounded

<a id="fig-deck-attack-tree"></a>

![Attack tree with four alternatives to reach the stock application or the order back office from inside a store: ride a staff session from a compromised PC, use a stolen handheld with a badge and PIN, use a revoked identity during an outage, or take over the site gateway. Each leaf shows its main mitigation.](draft_files/diagram-1.svg)

Figure 1. Attack tree diagram: Reach store applications from inside a store

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 10.6

<details>
<summary>Speaker notes</summary>

The target the design is built for is the purple-team test in the handbook: a simulated compromised back-office PC reaches only the store system's sign-in page. Two branches are bounded, not closed: a revoked person can keep sales and stock access during an outage until the cache entry expires, and the gateway itself becomes a target. Both are accepted risks, listed two slides on.

</details>

## How we roll it out, and what it takes

A pilot region first, then the estate in regional waves

<sub>THE PLAN</sub>

## The pilot decides by end of June, the estate follows region by region

| Stage | Scope | Decision gate |
|:--- |:--- |:--- |
| Foundations and pilot | Decision point with store rules; one region of 30 stores and their PCs | Outage test in every pilot store; sign-in under 10 seconds; end of June 2025 |
| Regional waves | The other 150 stores, a region at a time, never inside the peak freeze | Each wave accepted before the next starts |
| Distribution centres and suppliers | 4 sites; supplier shared accounts replaced by named ones | Night picking wave rehearsed first |
| Rule removal | Broad store-network rules retired | Ten or fewer remain; target mid-2026 |

Source: DocForge security architecture examples (2026). *Store zero trust case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/store-zero-trust/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Dates are the plan; the gate decides. A wave that misses its exit criteria stays open and the next one waits. The detailed waves, rates and rollback rules are in the migration plan, which follows this approval.

</details>

<sub>WHAT IT TAKES</sub>

## Eight people centrally, two night crews, no store closes

### Hardware

- 184 gateway pairs, one per site
- A cache service in each distribution centre

### Central team

- Security architecture 2, network 4
- End-user computing 2, store support rota

### Store work

- Up to 8 stores a week, overnight only
- Up to 14 handhelds, 5 PCs, 6 tills each

Source: DocForge security architecture examples (2026). *Store zero trust case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/store-zero-trust/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Handheld and PC counts come from the handbook's Appendix A.6; the till count is the whole-estate figure of the cloud and network architecture handbook, prorated for our own stores. Team sizes, crews and the cutover rate are planning figures, not handbook facts. Hardware and licence costs come to the steering group with the pilot's business case; we do not quote a figure before the vendor selection for the gateway is done.

</details>

<sub>WHAT WE ACCEPT</sub>

## Three risks the design keeps, and how we bound them

### Revocation lag

- Online: 5 minutes for money, 60 for sales and stock
- Offline: sales and stock up to 4 hours

### The gateway as a target

- Administered only through the privileged path
- Signed policy bundles, logs forwarded

### Dependence on the decision point

- 99.95% a month, two cloud regions
- Unreachable is treated as a link failure

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 10.4

<details>
<summary>Speaker notes</summary>

The availability target and gateway protections are this case's assumptions. A rule that wrongly refuses trading is the risk store operations care about most. Every release runs the 140 access scenarios, is staged one store, one region, then the estate, and can be reverted from the policy repository.

</details>

<sub>TARGETS WE WILL REPORT AGAINST</sub>

## Five targets decide whether the rollout worked

- Staff sessions tied to a named person and known device: 100%
- Broad store-network rules: from 46 to ten or fewer
- Access decisions taken with device posture: from none to 95% or more
- Revoked sessions end: 5 minutes for money, 60 for sales
- Shift sign-in: under the 10 seconds store operations set

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 10.6

<details>
<summary>Speaker notes</summary>

The revocation targets follow handbook Section 10.4; the rule and posture thresholds are this case's targets. These are targets, not results. They are measured per site, not as an estate average, and reported to this group after each wave.

</details>

<sub>WHAT WE ASK YOU TO APPROVE</sub>

## Approve the design and a 30-store pilot now

### Design

- Gateway pair in every site
- One decision point for stores and offices

### Pilot

- One region of 30 stores
- Outage test in every store before go-live

### Releases

- 140 access scenarios per release
- One store, one region, the estate

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 10.6

## Every session named, every store trading through a lost link

Next: enrol the pilot region's handhelds and staff
