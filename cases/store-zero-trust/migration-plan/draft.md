# Migration Plan: Zero Trust Access in Stores and Distribution Centres

*From store-network trust to a gateway in every site, in five waves*

2025-09-26
<a id="sec-context_and_scope"></a>

# Context and Scope

Quillmere's store and warehouse staff reach the store system, the stock application and the order back office from devices that trust the store network [1]. ADR 0001 decided that each site gets an enclave gateway pair that enforces central decisions and caches them for 4 hours; the reference architecture lists what each site must run. This plan takes the 180 own stores and four distribution centres there, in waves, without stopping trading. The 40 stores acquired with Vantmoor receive the same gateways through the standard site template, rebuilt by the cardholder data environment programme, and are not part of these waves [2].

In scope: the handheld fleet, back-office PCs and tills, shift sign-in, the gateways in every site, the cache services in the distribution centres, supplier support access and the retirement of the broad store-network rules. Out of scope: payment terminals, already segmented, and the removal of standing privilege, which runs as its own programme on the same calendar [3]. That programme is a dependency, not a deliverable: a store's wave does not close while its managers are still local administrators.

The waves, regions and dates are illustrative; the handbook gives the design, the pilot and the outcome, not the calendar [4].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

[Figure 1](#fig-baseline) shows a store today. Every device on the store network reaches the three store applications directly; the only segment of its own is the payment terminals'.

<a id="fig-baseline"></a>

![In a store today, handhelds, back-office PCs, tills and any other device on the store network reach the store system, the stock application and the order back office directly over the flat store network. Payment terminals sit on their own segment and reach only the payment provider.](draft_files/diagram-1.svg)

Figure 1. Container diagram: A store today: the network decides

<a id="tbl-baseline"></a>**Table 1.** Baseline and constraints

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Store network | 46 broad rules; any device on it reaches every store application | Payment terminals already segmented [1] |
| Devices | About 2,900 shared handhelds and 900 back-office PCs [5]; about 1,300 tills and self-checkouts across the 220 stores [4] | Handhelds and tills shared across shifts; no personal corporate devices |
| Identities | Three workforce directories being consolidated into one cloud provider [6] | Store wave needs one identity per person for its staff |
| Privilege | Store managers are local administrators; store support holds standing rights [3] | Removed by the privileged access programme |
| Posture | Not used in access decisions; the device-management service updates handheld posture once a day | A rule cannot require a fresher signal than its source |

<a id="sec-target"></a>

# Target

Every staff session in a store or distribution centre passes through the site's gateway pair and is tied to a named person and a known device. Staff who are signed in when the link fails keep sales and stock for three to four hours from cached decisions; refunds and price changes fail closed. A cashier without a cached decision can still sell in the till's offline mode for up to 2 hours. Every decision reaches security operations. The broad store-network rules fall from 46 to ten or fewer; those that remain serve terminals and building systems, not staff [1].

[Figure 2](#fig-target) shows the same store after its wave. No device reaches a store application except through the gateway pair, and the gateway admits a session only with a decision, live or cached.

<a id="fig-target"></a>

![After the wave, handhelds, tills and back-office PCs open sessions at the site gateway pair with device certificates. The gateway asks the central policy decision point for each new session, keeps a bounded cache for use when the decision point cannot be reached, and admits sessions to the store applications. Any other device reaches nothing.](draft_files/diagram-2.svg)

Figure 2. Container diagram: The same store after its wave: a decision for every session

Acceptance for a wave means: every site of the wave passes the outage test, its staff sign in under 10 seconds, its decisions appear in security operations, and the store-network rules the wave replaced are removed.

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

The inventory uses the migration strategies DocForge knows, which were made for applications; for an access programme they read as follows. A site is **replatformed**: its applications stay where they are and its access moves from the network to the gateway. The decision point is **retained** from the office design and given store rules. Shift sign-in is **refactored**: the way staff authenticate changes. Supplier shared accounts and the broad store-network rules are **retired**. Back-office PCs and tills move with their store, not as a fleet, because neither can be cut over before its store's gateway exists.

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | Policy decision point and policy repository | Retain | 1 | Medium | Security architecture | The office decision point also decides store sessions; store rules in the same repository with 140 access scenarios | — |
| WL-02 | Handheld fleet (about 2400 devices in the own stores and distribution centres) | Replatform | 1 | High | End-user computing | Device certificate at enrolment; posture published to the decision point | — |
| WL-03 | Shift sign-in on handhelds, PCs and tills | Refactor | 1 | Medium | Identity team | Badge tap and PIN; idle lock; shift session of at most 10 hours; tills keep their offline mode | WL-02 |
| WL-04 | Pilot region (30 stores with their PCs and tills) | Replatform | 1 | High | Network team | Gateway pair per store; sales and stock from cached decisions only when the decision point is unreachable | WL-01, WL-02, WL-03 |
| WL-05 | Northern and central regions (75 stores with their PCs and tills) | Replatform | 2 | Medium | Network team | Gateway pair per store | WL-04 |
| WL-06 | Southern region (32 stores with their PCs and tills) | Replatform | 3 | Medium | Network team | Gateway pair per store; finished before the peak freeze | WL-05 |
| WL-07 | Western region (43 stores with their PCs and tills) | Replatform | 4 | Medium | Network team | Gateway pair per store; after the peak freeze | WL-06 |
| WL-08 | Distribution centres (4 sites) | Replatform | 4 | High | Network team | Gateway pairs and a cache service per site; night picking waves rehearsed | WL-04 |
| WL-09 | Supplier shared support accounts | Retire | 4 | Medium | Identity team | Named supplier accounts on the gateway with approval per session | WL-04 |
| WL-10 | Broad store-network rules (46) | Retire | 5 | Medium | Network team | Staff traffic only through the gateways; remaining broad rules serve terminals and building systems | WL-05, WL-07, WL-08 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 2 | 20.0% |
| Retain | 1 | 10.0% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 6 | 60.0% |
| Refactor | 1 | 10.0% |
| **Total** | **10** | **100.0%** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Policy decision point and policy repository; WL-02 — Handheld fleet (about 2400 devices in the own stores and distribution centres); WL-03 — Shift sign-in on handhelds, PCs and tills; WL-04 — Pilot region (30 stores with their PCs and tills) | 4 |
| 2 | WL-05 — Northern and central regions (75 stores with their PCs and tills) | 1 |
| 3 | WL-06 — Southern region (32 stores with their PCs and tills) | 1 |
| 4 | WL-07 — Western region (43 stores with their PCs and tills); WL-08 — Distribution centres (4 sites); WL-09 — Supplier shared support accounts | 3 |
| 5 | WL-10 — Broad store-network rules (46) | 1 |

<a id="sec-wave_criteria"></a>

## Entry and exit criteria

Dates are the plan; criteria decide. A wave that misses its exit criteria stays open and no gateway of the next one enforces. The two weeks of preparation in a store may overlap the previous wave's acceptance, because a gateway in bypass changes nothing.

<a id="tbl-wave-criteria"></a>**Table 5.** Entry and exit criteria per wave

| Wave | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| 1 Foundations and pilot region | Decision point carries store rules; 140 scenarios pass; revocation test passes | 30 stores and their PCs on gateways; outage test passed in each; sign-in under 10 seconds | 2025-06-27 |
| 2 Northern and central regions | Wave 1 accepted; signal-freshness test in the release pipeline; posture hourly; local administrator rights removed in the region by the privileged access programme | 75 stores and their PCs on gateways; 4-hour outage test passed in one store of each region | 2025-09-26 |
| 3 Southern region | Wave 2 accepted | 32 stores on gateways and their old rules removed before the peak freeze | 2025-11-14 |
| 4 Western region, distribution centres and suppliers | Peak freeze over; night picking rehearsal passed | 43 stores and four distribution centres on gateways; supplier shared accounts removed | 2026-04-24 |
| 5 Store network rules | All sites accepted | Broad rules down from 46 to ten or fewer; posture in 95% or more of decisions | 2026-06-26 |

The signal-freshness and posture criteria of wave 2 were added after the pilot region's failure [1].

Wave 3 was cut to 32 stores when the plan was re-baselined in September, and the calendar decides that number. The peak freeze starts on Monday 17 November and a site's old rules go on day 14, so the last cutover must happen by 31 October. That leaves five cutover weeks from 29 September. At 8 stores a week, 32 stores need four of them and the fifth is reserve; the 75 stores of the two remaining regions would need more than nine. The other 43 move in wave 4, which has 13 cutover weeks between 12 January and 10 April 2026 and needs six for its stores [4].

<a id="sec-rate-effort"></a>

## Rate and effort

<a id="tbl-rate-effort"></a>**Table 6.** Cutover rate and effort

| Item | Plan | Basis |
| :--- | :--- | :--- |
| Cutover rate | Up to 8 stores a week: two crews, two nights a week, two stores a night | Overnight work only; no store closes |
| Device enrolment | 2 weeks ahead of each store; at most 14 handhelds, 5 PCs and 6 tills in an average store | About 2,400 handhelds, 900 PCs and 1,050 tills over 180 stores, prorated from about 2,900 handhelds and 1,300 tills over 220 stores; an upper bound, because the distribution centres' handhelds are in the 2,900 [5] [4] |
| Staff enrolment | One shift briefing per store | Badge and PIN for every rostered person |
| Central team | Security architecture 2, network 4, end-user computing 2, store support rota | For the programme's duration |
| Hardware | 184 gateway pairs and four cache services | One pair per site [1] |

The rate, crews and team sizes are planning figures, not handbook facts [4].

<a id="sec-dependencies"></a>

# Dependencies

- A store's staff need one identity each from the directory consolidation before the store's wave [6].
- Handhelds carry certificates before any gateway enforces.
- Distribution centres follow the stores, because their cache service is sized from the stores' measured session rates.
- The broad store-network rules are removed only when every site's traffic passes through a gateway.

<a id="sec-pilot"></a>

# Pilot

The first region ran with the gateways enforcing from the start, with no monitor-only period, because a monitor-only gateway would not show whether cached decisions kept stores trading [4]. Each store passed an outage test before go-live.

On a Saturday in the pilot, a rule that required a fresh posture signal for stock functions was released to the whole region at once. Handheld posture was updated only once a day, so by mid-morning every handheld in 30 stores was refused stock access. Sales were a separate class, and the tills kept selling. The cache could not help: the decision point was reachable, so gateways followed its refusals, and the new rule had invalidated the cached entries as well. The rule was rolled back from the policy repository within 40 minutes [1].

The rule had passed its access scenarios, because the test devices in them always carried a current posture report. Real handhelds report overnight at different times, so their reports passed the rule's age limit one after another during the morning [4].

The February proposal had promised that every release would go to one store, then one region, then the estate. The stage that would have limited the damage to one store was missing: the pipeline could release to a region but not to a single store, and the team counted the whole pilot region as its first stage. Nobody told the steering group that the promise was not in place, and no release check looked for it [4].

The review added a test that checks each rule against the freshness of its signals, moved posture updates to hourly, and made releases on peak trading days need the store operations owner's approval [1]. This plan adds two more: an audit stage, in which a new rule is evaluated without refusing anyone, and a pipeline that can release to one store and refuses to skip a stage. Wave 2 did not start until all five were in place. [Figure 3](#fig-pilot-timeline) lays out the day.

<a id="fig-pilot-timeline"></a>

![Timeline of the pilot failure. Before trading, a rule requiring fresh posture for stock functions is released. Posture was updated only once a day, so handhelds are refused stock access as stores open; by mid-morning every handheld in 30 stores is refused and an incident is declared. The rule is reverted from the policy repository and stock access returns within 40 minutes. The review then adds a signal-freshness test, an audit stage and a one-store stage, moves posture to hourly, adds a refusal alert by resource class and requires the store operations owner's approval for peak-day releases.](draft_files/diagram-3.svg)

Figure 3. Incident timeline diagram: The pilot-region Saturday, from release to the review's actions

The exact times were not recorded, so the figure uses relative ones [4]. It shows a detection gap: refusals grew from opening, but nothing distinguished a bad rule from staff mistakes until whole stores were refused. The refusal alert by resource class closes that gap.

<a id="sec-cutover"></a>

# Cutover

<a id="tbl-cutover"></a>**Table 7.** Cutover per site

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Week −2 | Gateway pair installed in bypass; handhelds, PCs and tills enrolled | Network team, end-user computing | Every device of the site has a certificate |
| Week −1 | Staff badge and PIN enrolment in the shift briefing | Store manager | Every rostered person enrolled |
| Day 0, after close | Gateway switched to enforce; test staff sign in on a handheld, a PC and a till; then the store link is cut for 30 minutes | Network team | Sales and stock run from the cache; a second cashier, not signed in, sells in the till's offline mode; refunds, price changes and administration refused; decisions forwarded when the link returns |
| Day 1, opening | Store support on site for the first shift | Store support | Sign-in under 10 seconds |
| Day 1 to 14 | Decision log reviewed daily for refusals of legitimate trading | Security architecture | No unexplained refusal |
| Day 14 | Site's store-network rules for staff access removed | Network team | No traffic to store applications outside the gateway |

The outage test on day 0 is the decision point of the night. If sales and stock do not run from the cache, or a refund is not refused, the gateway goes back to bypass before the site opens, security architecture finds the cause and the site gets a new night in the wave's reserve.

<a id="sec-rollback"></a>

# Rollback

<a id="tbl-rollback"></a>**Table 8.** Rollback

| What | How | Effect |
| :--- | :--- | :--- |
| A policy rule | Revert the rule in the policy repository and release | Within 40 minutes in the pilot [1] |
| A site, before day 14 | Gateway back to bypass; store-network rules still in place | Site back to network trust |
| A site, after day 14 | Gateway in bypass with an emergency rule set restoring the removed rules | Decided by the on-call network lead with the security duty officer; reported to the chief information security officer the next morning |

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

<a id="tbl-acceptance-tests"></a>**Table 9.** Acceptance tests

| Test | Wave | Pass condition |
| :--- | :--- | :--- |
| Outage test, 30 minutes | Every site | Sales and stock continue; refunds, price changes and administration refused; decisions forwarded when the link returns |
| Outage test, 4 hours | One store per region, before the region's wave closes | Staff signed in before the cut keep sales and stock for at least 3 hours; at entry expiry stock is refused and sales move to offline tills; all decisions forwarded |
| Cache expiry and revocation | Laboratory, every release | Entries expire at 4 hours; a revocation online ends sessions within its class target; a revocation during an outage is applied at reconnection |
| Sign-in time | Every site | Under 10 seconds, measured in the first week after cutover |
| Signal freshness | Every release from wave 2 | No rule requires a signal fresher than its source delivers |
| Night picking rehearsal | 4 | A full picking wave starts sessions on every handheld without queueing |
| Purple-team exercise | After wave 5 | A compromised back-office PC reaches only the store system's sign-in page [1] |

<a id="sec-decommissioning"></a>

# Decommissioning

A site's flat access counts as retired when its store-network rules for staff access are removed and the firewall export shows no traffic to store applications outside the gateway. The supplier shared accounts are disabled, then deleted after 30 days without use. The estate-wide count of broad rules is reported at each wave's close until wave 5 brings it to ten or fewer.

<a id="sec-risks"></a>

# Risks

<a id="tbl-migration-risks"></a>**Table 10.** Migration risks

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

<a id="sec-communication"></a>

# Communication

<a id="tbl-communication"></a>**Table 11.** Communication plan

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Security and store operations steering group | Wave, measures, open risks | Monthly | Chief information security officer |
| Store managers | Their store's date, enrolment, what happens when the link fails | Four weeks before the site's wave | Store operations |
| Store staff | Badge and PIN sign-in | Shift briefing in week −1 | Store manager |
| Store support | Cutover, rollback, the privileged access path | Two weeks before each wave | Store support lead |
| Suppliers | Named accounts and approval per session | Six weeks before wave 4 | Identity team |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 10.6: Zero trust access for store and warehouse staff*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch10-zero-trust-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch11-network-security-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.6: Removing standing privilege from store systems*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch07-authorization-and-access-governance.qmd
4. DocForge security architecture examples (2026). *Store zero trust case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/store-zero-trust/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Appendix A.6: Canonical security facts (devices)*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/appendices/appendix-a-worked-security-cases.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.6: Consolidating three workforce directories*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch06-identity-architecture.qmd
