---
title: "Migration Plan: Zero Trust Access in Stores and Distribution Centres"
subtitle: "From store-network trust to a gateway in every site, in five waves"
doc_type: "migration-plan"
program: "Store zero trust programme"
version: "1.2.0"
status: "Approved"
owner: "Security architecture"
start: "2025-03-03"
end: "2026-06-26"
language: "en"
date: "2025-09-26"
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Security architecture"
  reviewers:
    - "Network team"
    - "Identity team"
    - "End-user computing"
    - "Store operations owner"
    - "Security operations"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2025-03-14"
      author: "Security architecture"
      changes: "Waves, entry and exit criteria, outage test, rollback per wave"
    - version: "1.1.0"
      date: "2025-06-27"
      author: "Security architecture"
      changes: "After the pilot-region failure: signal-freshness test, hourly posture, peak-day approval as wave entry criteria"
    - version: "1.2.0"
      date: "2025-09-26"
      author: "Security architecture"
      changes: "Wave 2 accepted; distribution centres moved after the peak freeze"
---

# Context and Scope {#sec-context_and_scope}

Quillmere's store and warehouse staff reach the store system, the stock application and the order back office from devices that trust the store network [@zt-handbook-10-6]. ADR 0001 decided that each site gets an enclave gateway pair that enforces central decisions and caches them for 4 hours; the reference architecture lists what each site must run. This plan takes the 180 stores and four distribution centres there, in waves, without stopping trading.

In scope: the handheld fleet and back-office PCs, shift sign-in, the gateways in every site, the cache services in the distribution centres, supplier support access and the retirement of the broad store-network rules. Out of scope: payment terminals, already segmented, and the removal of standing privilege, which runs as its own programme on the same calendar [@zt-handbook-7-6].

The waves, regions and dates are illustrative; the handbook gives the design, the pilot and the outcome, not the calendar [@zt-assumptions].

<!-- standards -->

# Baseline {#sec-baseline}

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Store network | 46 broad rules; any device on it reaches every store application | Payment terminals already segmented [@zt-handbook-10-6] |
| Devices | About 1,900 shared handhelds and 900 back-office PCs [@zt-handbook-a-devices] | Handhelds shared across shifts; no personal corporate devices |
| Identities | Three workforce directories being consolidated into one cloud provider [@zt-handbook-6-6] | Store wave needs one identity per person for its staff |
| Privilege | Store managers are local administrators; store support holds standing rights [@zt-handbook-7-6] | Removed by the privileged access programme |
| Posture | Not used in access decisions; the device-management service updates handheld posture once a day | A rule cannot require a fresher signal than its source |

: Baseline and constraints {#tbl-baseline}

# Target {#sec-target}

Every staff session in a store or distribution centre passes through the site's gateway pair and is tied to a named person and a known device. Sales and stock continue from cached decisions through a 4-hour outage; refunds and price changes fail closed. Every decision reaches security operations. The broad store-network rules fall from 46 to 9 [@zt-handbook-10-6].

Acceptance for a wave means: every site of the wave passes the outage test, its staff sign in under 10 seconds, its decisions appear in security operations, and the store-network rules the wave replaced are removed.

# Strategy by Workload {#sec-strategy_by_workload}

Sites are moved, not rebuilt: their applications stay where they are and the gateway is placed in front of them, which the inventory counts as a replatform. The decision service is retained from the office design. Shift sign-in is new and counts as a refactor of how staff authenticate.

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

## Entry and exit criteria {#sec-wave_criteria}

Dates are the plan; criteria decide. A wave that misses its exit criteria stays open and the next one waits.

| Wave | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| 1 Foundations and pilot region | Decision service carries store rules; 140 scenarios pass | 30 stores on gateways; outage test passed in each; sign-in under 10 seconds | 2025-06-27 |
| 2 Northern and central regions | Wave 1 accepted; signal-freshness test in the release pipeline; posture hourly | 75 stores and their back-office PCs on gateways; no store manager is a local administrator | 2025-09-26 |
| 3 Southern and western regions | Wave 2 accepted | All 180 stores on gateways | 2025-11-07 |
| 4 Distribution centres and suppliers | Peak freeze over; night picking rehearsal passed | Four distribution centres with cache services; supplier shared accounts removed | 2026-04-24 |
| 5 Store network rules | All sites accepted | Broad rules from 46 to 9; decisions with posture at 97% | 2026-06-26 |

: Entry and exit criteria per wave {#tbl-wave-criteria}

The criteria of wave 2 were added after the pilot region's failure: they are the review's three actions [@zt-handbook-10-6].

# Dependencies {#sec-dependencies}

- A store's staff need one identity each from the directory consolidation before the store's wave [@zt-handbook-6-6].
- Handhelds carry certificates before any gateway enforces.
- Distribution centres follow the stores, because their cache service is sized from the stores' measured session rates.
- The broad store-network rules are removed only when every site's traffic passes through a gateway.

# Pilot {#sec-pilot}

The first region ran with the gateways enforcing from the start, with no monitor-only period, because a monitor-only gateway would not show whether cached decisions kept stores trading [@zt-assumptions]. Each store passed an outage test before go-live.

On a Saturday in the pilot, a rule that required a fresh posture signal for stock functions was released. Handheld posture was updated only once a day, so by mid-morning every handheld in 30 stores was refused stock access; the new rule invalidated the cache, so the cache did not help. The rule was rolled back from the policy repository within 40 minutes [@zt-handbook-10-6]. The review added a test that checks each rule against the freshness of its signals, moved posture updates to hourly, and made releases on peak trading days need the store operations owner's approval. Wave 2 did not start until all three were in place.

# Cutover {#sec-cutover}

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Week −2 | Gateway pair installed in bypass; handhelds enrolled | Network team, end-user computing | Every device of the site has a certificate |
| Week −1 | Staff badge and PIN enrolment in the shift briefing | Store manager | Every rostered person enrolled |
| Day 0, after close | Gateway switched to enforce; outage test with the store link cut for 30 minutes | Network team | Sales and stock run; refunds and price changes refused |
| Day 1, opening | Store support on site for the first shift | Store support | Sign-in under 10 seconds |
| Day 1 to 14 | Decision log reviewed daily for refusals of legitimate trading | Security architecture | No unexplained refusal |
| Day 14 | Site's store-network rules for staff access removed | Network team | No traffic to store applications outside the gateway |

: Cutover per site {#tbl-cutover}

# Rollback {#sec-rollback}

| What | How | Effect |
| :--- | :--- | :--- |
| A policy rule | Revert the rule in the policy repository and release | Minutes; the pilot rollback took 40 [@zt-handbook-10-6] |
| A site, before day 14 | Gateway back to bypass; store-network rules still in place | Site back to network trust |
| A site, after day 14 | Gateway in bypass with an emergency rule set restoring the removed rules | Needs the chief information security officer's approval |

: Rollback {#tbl-rollback}

# Validation and Acceptance {#sec-validation_and_acceptance}

| Test | Wave | Pass condition |
| :--- | :--- | :--- |
| Outage test | Every site | Sales and stock continue; refunds and price changes refused; decisions forwarded when the link returns |
| Sign-in time | Every site | Under 10 seconds; about 6 seconds measured after rollout [@zt-handbook-10-6] |
| Signal freshness | Every release from wave 2 | No rule requires a signal fresher than its source delivers |
| Night picking rehearsal | 4 | A full picking wave starts sessions on every handheld without queueing |
| Purple-team exercise | After wave 5 | A compromised back-office PC reaches only the store system's sign-in page [@zt-handbook-10-6] |

: Acceptance tests {#tbl-acceptance-tests}

# Decommissioning {#sec-decommissioning}

A site's flat access counts as retired when its store-network rules for staff access are removed and the firewall export shows no traffic to store applications outside the gateway. The supplier shared accounts are disabled, then deleted after 30 days without use. The estate-wide count of broad rules is reported each wave until it reaches 9.

# Risks {#sec-risks}

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| A rule refuses legitimate trading | High | Signal-freshness test; staged release; peak-day approval; rollback in minutes |
| A gateway fails in a store | High | Gateway pair in every site; failover in the outage test |
| An outage outlasts the 4-hour cache | Medium | Sales continue on offline tills within the 2-hour tolerance, then the store follows its continuity plan |
| Staff share badges to save time | Medium | Badge tied to the person; shift sessions logged per device |
| Distribution centre sessions queue at the start of a picking wave | High | Cache service per site; night rehearsal before go-live |

: Migration risks {#tbl-migration-risks}

# Communication {#sec-communication}

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Security and store operations steering group | Wave, measures, open risks | Monthly | Chief information security officer |
| Store managers | Their store's date, enrolment, what happens when the link fails | Four weeks before the site's wave | Store operations |
| Store staff | Badge and PIN sign-in | Shift briefing in week −1 | Store manager |
| Store support | Cutover, rollback, the privileged access path | Two weeks before each wave | Store support lead |
| Suppliers | Named accounts and approval per session | Six weeks before wave 4 | Identity team |

: Communication plan {#tbl-communication}

# References {#sec-references}

- *Security Architecture Handbook*, Sections 6.6 [@zt-handbook-6-6], 7.6 [@zt-handbook-7-6] and 10.6 [@zt-handbook-10-6], and Appendix A [@zt-handbook-a-devices].
