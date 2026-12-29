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
      changes: "Wave 2 accepted; wave 3 cut to 32 stores so that its rule removals finish before the peak freeze; western region and distribution centres after it"
---

# Context and Scope {#sec-context_and_scope}

Quillmere's store and warehouse staff reach the store system, the stock application and the order back office from devices that trust the store network [@zt-handbook-10-6]. ADR 0001 decided that each site gets an enclave gateway pair that enforces central decisions and caches them for 4 hours; the reference architecture lists what each site must run. This plan takes the 180 own stores and four distribution centres there, in waves, without stopping trading. The 40 stores acquired with Vantmoor receive the same gateways through the standard site template, rebuilt by the cardholder data environment programme, and are not part of these waves [@zt-handbook-11-6].

In scope: the handheld fleet, back-office PCs and tills, shift sign-in, the gateways in every site, the cache services in the distribution centres, supplier support access and the retirement of the broad store-network rules. Out of scope: payment terminals, already segmented, and the removal of standing privilege, which runs as its own programme on the same calendar [@zt-handbook-7-6]. That programme is a dependency, not a deliverable: a store's wave does not close while its managers are still local administrators.

The waves, regions and dates are illustrative; the handbook gives the design, the pilot and the outcome, not the calendar [@zt-assumptions].

<!-- standards -->

# Baseline {#sec-baseline}

@fig-baseline shows a store today. Every device on the store network reaches the three store applications directly; the only segment of its own is the payment terminals'.

```diagram
type: c4-container
id: fig-baseline
title: "A store today: the network decides"
alt: "In a store today, handhelds, back-office PCs, tills and any other device on the store network reach the store system, the stock application and the order back office directly over the flat store network. Payment terminals sit on their own segment and reach only the payment provider."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: flat, label: "Store network (46 broad rules)", contains: [handheld, pc, other, resources]}
  - {id: pay, label: "Terminal segment", contains: [terminal]}
elements:
  - {id: handheld, kind: container, label: "Shared handhelds", technology: "Shared across shifts", description: "No device identity used", at: [0, 0]}
  - {id: pc, kind: container, label: "PCs and tills", technology: "PCs with local admins", description: "Trusted by location", at: [1, 0]}
  - {id: resources, kind: container, label: "Store applications", technology: "Store system, stock, order back office", description: "Open to the store network", at: [0, 1]}
  - {id: other, kind: container, label: "Any other device", technology: "Cameras, signage, guests", description: "Same network", at: [1, 1]}
  - {id: terminal, kind: container, label: "Payment terminals", technology: "Own segment", description: "Out of scope here", at: [1, 2]}
  - {id: provider, kind: system, external: true, label: "Payment provider", description: "Card authorization", at: [0, 2]}
relations:
  - {from: handheld, to: resources, label: "Direct", technology: "Any port"}
  - {from: pc, to: resources, label: "Direct", technology: "Any port"}
  - {from: other, to: resources, label: "Direct", technology: "Any port"}
  - {from: terminal, to: provider, label: "Payments", technology: "TLS"}
```

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Store network | 46 broad rules; any device on it reaches every store application | Payment terminals already segmented [@zt-handbook-10-6] |
| Devices | About 2,900 shared handhelds and 900 back-office PCs [@zt-handbook-a6]; about 1,300 tills and self-checkouts across the 220 stores [@zt-assumptions] | Handhelds and tills shared across shifts; no personal corporate devices |
| Identities | Three workforce directories being consolidated into one cloud provider [@zt-handbook-6-6] | Store wave needs one identity per person for its staff |
| Privilege | Store managers are local administrators; store support holds standing rights [@zt-handbook-7-6] | Removed by the privileged access programme |
| Posture | Not used in access decisions; the device-management service updates handheld posture once a day | A rule cannot require a fresher signal than its source |

: Baseline and constraints {#tbl-baseline}

# Target {#sec-target}

Every staff session in a store or distribution centre passes through the site's gateway pair and is tied to a named person and a known device. Staff who are signed in when the link fails keep sales and stock for three to four hours from cached decisions; refunds and price changes fail closed. A cashier without a cached decision can still sell in the till's offline mode for up to 2 hours. Every decision reaches security operations. The broad store-network rules fall from 46 to ten or fewer; those that remain serve terminals and building systems, not staff [@zt-handbook-10-6].

@fig-target shows the same store after its wave. No device reaches a store application except through the gateway pair, and the gateway admits a session only with a decision, live or cached.

```diagram
type: c4-container
id: fig-target
title: "The same store after its wave: a decision for every session"
alt: "After the wave, handhelds, tills and back-office PCs open sessions at the site gateway pair with device certificates. The gateway asks the central policy decision point for each new session, keeps a bounded cache for use when the decision point cannot be reached, and admits sessions to the store applications. Any other device reaches nothing."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: site, label: "Store", contains: [devices, gateway, resources, other]}
elements:
  - {id: pdp, kind: container, label: "Policy decision point", technology: "Central, two regions", description: "Decides each new session", at: [0, 1]}
  - {id: devices, kind: container, label: "Handhelds, tills, PCs", technology: "Device certificate", description: "Badge and PIN per shift; no local admins", at: [1, 0]}
  - {id: gateway, kind: container, label: "Site gateway pair", technology: "Enforcement gateway", description: "Bounded cache", at: [1, 1]}
  - {id: resources, kind: container, label: "Store applications", technology: "Store system, stock, order back office", description: "Only through the gateway", at: [1, 2]}
  - {id: other, kind: container, label: "Any other device", technology: "No certificate", description: "Reaches nothing", at: [1, 3]}
relations:
  - {from: devices, to: gateway, label: "Session", technology: "mTLS"}
  - {from: gateway, to: pdp, label: "Asks", technology: "HTTPS"}
  - {from: gateway, to: resources, label: "Admits", technology: "HTTPS"}
```


Acceptance for a wave means: every site of the wave passes the outage test, its staff sign in under 10 seconds, its decisions appear in security operations, and the store-network rules the wave replaced are removed.

# Strategy by Workload {#sec-strategy_by_workload}

The inventory uses the migration strategies DocForge knows, which were made for applications; for an access programme they read as follows. A site is **replatformed**: its applications stay where they are and its access moves from the network to the gateway. The decision point is **retained** from the office design and given store rules. Shift sign-in is **refactored**: the way staff authenticate changes. Supplier shared accounts and the broad store-network rules are **retired**. Back-office PCs and tills move with their store, not as a fleet, because neither can be cut over before its store's gateway exists.

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

## Entry and exit criteria {#sec-wave_criteria}

Dates are the plan; criteria decide. A wave that misses its exit criteria stays open and no gateway of the next one enforces. The two weeks of preparation in a store may overlap the previous wave's acceptance, because a gateway in bypass changes nothing.

| Wave | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| 1 Foundations and pilot region | Decision point carries store rules; 140 scenarios pass; revocation test passes | 30 stores and their PCs on gateways; outage test passed in each; sign-in under 10 seconds | 2025-06-27 |
| 2 Northern and central regions | Wave 1 accepted; signal-freshness test in the release pipeline; posture hourly; local administrator rights removed in the region by the privileged access programme | 75 stores and their PCs on gateways; 4-hour outage test passed in one store of each region | 2025-09-26 |
| 3 Southern region | Wave 2 accepted | 32 stores on gateways and their old rules removed before the peak freeze | 2025-11-14 |
| 4 Western region, distribution centres and suppliers | Peak freeze over; night picking rehearsal passed | 43 stores and four distribution centres on gateways; supplier shared accounts removed | 2026-04-24 |
| 5 Store network rules | All sites accepted | Broad rules down from 46 to ten or fewer; posture in 95% or more of decisions | 2026-06-26 |

: Entry and exit criteria per wave {#tbl-wave-criteria}

The signal-freshness and posture criteria of wave 2 were added after the pilot region's failure [@zt-handbook-10-6].

Wave 3 was cut to 32 stores when the plan was re-baselined in September, and the calendar decides that number. The peak freeze starts on Monday 17 November and a site's old rules go on day 14, so the last cutover must happen by 31 October. That leaves five cutover weeks from 29 September. At 8 stores a week, 32 stores need four of them and the fifth is reserve; the 75 stores of the two remaining regions would need more than nine. The other 43 move in wave 4, which has 13 cutover weeks between 12 January and 10 April 2026 and needs six for its stores [@zt-assumptions].

## Rate and effort {#sec-rate-effort}

| Item | Plan | Basis |
| :--- | :--- | :--- |
| Cutover rate | Up to 8 stores a week: two crews, two nights a week, two stores a night | Overnight work only; no store closes |
| Device enrolment | 2 weeks ahead of each store; at most 14 handhelds, 5 PCs and 6 tills in an average store | About 2,400 handhelds, 900 PCs and 1,050 tills over 180 stores, prorated from about 2,900 handhelds and 1,300 tills over 220 stores; an upper bound, because the distribution centres' handhelds are in the 2,900 [@zt-handbook-a6] [@zt-assumptions] |
| Staff enrolment | One shift briefing per store | Badge and PIN for every rostered person |
| Central team | Security architecture 2, network 4, end-user computing 2, store support rota | For the programme's duration |
| Hardware | 184 gateway pairs and four cache services | One pair per site [@zt-handbook-10-6] |

: Cutover rate and effort {#tbl-rate-effort}

The rate, crews and team sizes are planning figures, not handbook facts [@zt-assumptions].

# Dependencies {#sec-dependencies}

- A store's staff need one identity each from the directory consolidation before the store's wave [@zt-handbook-6-6].
- Handhelds carry certificates before any gateway enforces.
- Distribution centres follow the stores, because their cache service is sized from the stores' measured session rates.
- The broad store-network rules are removed only when every site's traffic passes through a gateway.

# Pilot {#sec-pilot}

The first region ran with the gateways enforcing from the start, with no monitor-only period, because a monitor-only gateway would not show whether cached decisions kept stores trading [@zt-assumptions]. Each store passed an outage test before go-live.

On a Saturday in the pilot, a rule that required a fresh posture signal for stock functions was released to the whole region at once. Handheld posture was updated only once a day, so by mid-morning every handheld in 30 stores was refused stock access. Sales were a separate class, and the tills kept selling. The cache could not help: the decision point was reachable, so gateways followed its refusals, and the new rule had invalidated the cached entries as well. The rule was rolled back from the policy repository within 40 minutes [@zt-handbook-10-6].

The rule had passed its access scenarios, because the test devices in them always carried a current posture report. Real handhelds report overnight at different times, so their reports passed the rule's age limit one after another during the morning [@zt-assumptions].

The February proposal had promised that every release would go to one store, then one region, then the estate. The stage that would have limited the damage to one store was missing: the pipeline could release to a region but not to a single store, and the team counted the whole pilot region as its first stage. Nobody told the steering group that the promise was not in place, and no release check looked for it [@zt-assumptions].

The review added a test that checks each rule against the freshness of its signals, moved posture updates to hourly, and made releases on peak trading days need the store operations owner's approval [@zt-handbook-10-6]. This plan adds two more: an audit stage, in which a new rule is evaluated without refusing anyone, and a pipeline that can release to one store and refuses to skip a stage. Wave 2 did not start until all five were in place. @fig-pilot-timeline lays out the day.

```diagram
type: incident-timeline
id: fig-pilot-timeline
title: "The pilot-region Saturday, from release to the review's actions"
alt: "Timeline of the pilot failure. Before trading, a rule requiring fresh posture for stock functions is released. Posture was updated only once a day, so handhelds are refused stock access as stores open; by mid-morning every handheld in 30 stores is refused and an incident is declared. The rule is reverted from the policy repository and stock access returns within 40 minutes. The review then adds a signal-freshness test, an audit stage and a one-store stage, moves posture to hourly, adds a refusal alert by resource class and requires the store operations owner's approval for peak-day releases."
phases:
  - {id: change, label: Change}
  - {id: detect, label: Detect}
  - {id: respond, label: Respond}
  - {id: recover, label: Recover}
events:
  - {id: release, time: "Before opening", label: Rule needing fresh posture released, phase: change}
  - {id: refused, time: "Opening", label: Refusals start; no alert by class, phase: detect}
  - {id: thirty, time: "Mid-morning", label: All handhelds in 30 stores refused, kind: milestone, phase: detect}
  - {id: revert, time: "Within 40 min", label: Rule reverted; stock access back, kind: action, phase: respond}
  - {id: test, time: "Review", label: "Freshness test; audit, one-store stages", kind: action, phase: recover}
  - {id: hourly, time: "Review", label: Hourly posture; refusal alert, kind: action, phase: recover}
  - {id: approval, time: "Review", label: Peak-day release approval, kind: action, phase: recover}
```

The exact times were not recorded, so the figure uses relative ones [@zt-assumptions]. It shows a detection gap: refusals grew from opening, but nothing distinguished a bad rule from staff mistakes until whole stores were refused. The refusal alert by resource class closes that gap.

# Cutover {#sec-cutover}

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Week −2 | Gateway pair installed in bypass; handhelds, PCs and tills enrolled | Network team, end-user computing | Every device of the site has a certificate |
| Week −1 | Staff badge and PIN enrolment in the shift briefing | Store manager | Every rostered person enrolled |
| Day 0, after close | Gateway switched to enforce; test staff sign in on a handheld, a PC and a till; then the store link is cut for 30 minutes | Network team | Sales and stock run from the cache; a second cashier, not signed in, sells in the till's offline mode; refunds, price changes and administration refused; decisions forwarded when the link returns |
| Day 1, opening | Store support on site for the first shift | Store support | Sign-in under 10 seconds |
| Day 1 to 14 | Decision log reviewed daily for refusals of legitimate trading | Security architecture | No unexplained refusal |
| Day 14 | Site's store-network rules for staff access removed | Network team | No traffic to store applications outside the gateway |

: Cutover per site {#tbl-cutover}

The outage test on day 0 is the decision point of the night. If sales and stock do not run from the cache, or a refund is not refused, the gateway goes back to bypass before the site opens, security architecture finds the cause and the site gets a new night in the wave's reserve.

# Rollback {#sec-rollback}

| What | How | Effect |
| :--- | :--- | :--- |
| A policy rule | Revert the rule in the policy repository and release | Within 40 minutes in the pilot [@zt-handbook-10-6] |
| A site, before day 14 | Gateway back to bypass; store-network rules still in place | Site back to network trust |
| A site, after day 14 | Gateway in bypass with an emergency rule set restoring the removed rules | Decided by the on-call network lead with the security duty officer; reported to the chief information security officer the next morning |

: Rollback {#tbl-rollback}

# Validation and Acceptance {#sec-validation_and_acceptance}

| Test | Wave | Pass condition |
| :--- | :--- | :--- |
| Outage test, 30 minutes | Every site | Sales and stock continue; refunds, price changes and administration refused; decisions forwarded when the link returns |
| Outage test, 4 hours | One store per region, before the region's wave closes | Staff signed in before the cut keep sales and stock for at least 3 hours; at entry expiry stock is refused and sales move to offline tills; all decisions forwarded |
| Cache expiry and revocation | Laboratory, every release | Entries expire at 4 hours; a revocation online ends sessions within its class target; a revocation during an outage is applied at reconnection |
| Sign-in time | Every site | Under 10 seconds, measured in the first week after cutover |
| Signal freshness | Every release from wave 2 | No rule requires a signal fresher than its source delivers |
| Night picking rehearsal | 4 | A full picking wave starts sessions on every handheld without queueing |
| Purple-team exercise | After wave 5 | A compromised back-office PC reaches only the store system's sign-in page [@zt-handbook-10-6] |

: Acceptance tests {#tbl-acceptance-tests}

# Decommissioning {#sec-decommissioning}

A site's flat access counts as retired when its store-network rules for staff access are removed and the firewall export shows no traffic to store applications outside the gateway. The supplier shared accounts are disabled, then deleted after 30 days without use. The estate-wide count of broad rules is reported at each wave's close until wave 5 brings it to ten or fewer.

# Risks {#sec-risks}

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| A rule refuses legitimate trading | Medium | High | Signal-freshness test; audit mode, then one store, one region, the estate, enforced by the pipeline; refusal alert by resource class; peak-day approval; rollback within minutes |
| A revoked person keeps access during an outage | Low | Medium | Hourly re-evaluation; money functions fail closed; entries expire at 4 hours |
| The decision point is unreachable from many sites at once | Low | High | Two regions; gateways treat it as a link failure; region failover tested each quarter |
| A gateway is compromised | Low | High | Administration only through the privileged access path; signed policy bundles; gateway logs forwarded |
| A gateway fails in a store | Medium | Medium | Gateway pair in every site; failover in the outage test |
| An outage outlasts the cache entries | Low | Medium | Sales continue on offline tills within the 2-hour tolerance, then the store follows its continuity plan |
| A till cannot open its session on the first morning | Low | High | Till sign-on in the day 0 test; offline mode carries the queue for 2 hours; gateway back to bypass |
| Staff share badges to save time | Medium | Medium | Badge tied to the person; sessions logged per device; idle lock |
| Distribution centre sessions queue at the start of a picking wave | Medium | High | Cache service per site; night rehearsal before go-live |
| Wave 3 runs into the peak freeze | Medium | High | Wave 3 limited to 32 stores with one reserve week; western region after the freeze |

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


