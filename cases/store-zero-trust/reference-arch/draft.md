---
title: "Reference Architecture: Zero Trust Access in a Store or Distribution Centre"
doc_type: reference-arch
subtitle: "What every site must run so that each staff session is decided centrally and trading survives a lost connection"
name: "Site zero trust access"
domain:
  - application
  - data
  - technology
version: "1.2.0"
status: approved
owner: "Security architecture"
review_date: "2027-01-29"
language: en
date: "2026-07-31"
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Security architecture"
  reviewers:
    - "Identity team"
    - "Network team"
    - "End-user computing"
    - "Security operations"
    - "Store operations owner"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2025-02-28"
      author: "Security architecture"
      changes: "Building blocks, signal catalogue, trust algorithm and failure behaviour per resource class, logging path"
    - version: "1.1.0"
      date: "2025-06-27"
      author: "Security architecture"
      changes: "After the first pilot region: signal-freshness test for every rule, audit stage, hourly posture, peak-day release approval, refusal alerts by resource class"
    - version: "1.2.0"
      date: "2026-07-31"
      author: "Security architecture"
      changes: "After the rollout closed on 26 June 2026 and the July purple-team exercise: measured results next to each target; building blocks and rules unchanged"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture describes how staff in Quillmere's 180 own stores and four distribution centres reach the store system, the stock application, the order back office and store servers under zero trust. In the terms of NIST SP 800-207 it is an enclave-based deployment: a central **policy decision point** decides each new session from identity, device and context signals, and a **policy enforcement point**, an enclave gateway in each site, enforces the decision in front of the site's resources and keeps trading when the site loses its connection [@zt-nist-800-207] [@zt-handbook-10-6]. Every site project, network refresh and new store application builds within it.

It covers staff on shared handhelds, back-office PCs and tills, and store support staff who administer store systems. @sec-devices says how each kind of device is identified and how its user signs in. It does not cover:

- **payment terminals**, which the enterprise roadmap already segmented from every other store system [@zt-handbook-10-6]; the gateway pair filters their traffic to the payment provider and to terminal management, but takes no session decision for them;
- **office staff**, who reach applications through zero trust network access, which replaced the office VPN in year one [@zt-handbook-10-4];
- **customer identity**;
- **the 40 stores acquired with Vantmoor**, whose flat networks were rebuilt on the standard site template, with enclave gateways, by the cardholder data environment programme; they adopted this architecture as part of that template and were not migrated by the store zero trust programme [@zt-handbook-11-6].

<!-- standards -->

# Problem and Context {#sec-problem_and_context}

Before the programme, store devices trusted the store network: any device on it could reach the store system, the stock application and the order back office [@zt-handbook-10-6]. The attack-path analysis found 2,140 identities with a path to domain administrator rights, most of them through store systems [@zt-handbook-7-6]. A compromised back-office PC or a stolen handheld was therefore a way into every system in the store.

Four facts shape the design:

- **Shared devices, no personal ones.** About 2,900 handhelds are shared across shifts, next to about 900 back-office PCs and about 1,300 tills and self-checkouts across the 220 stores; most staff have no corporate mailbox and no personal corporate device [@zt-handbook-a6] [@zt-handbook-10-6] [@zt-assumptions].
- **The link can fail for hours.** Store sales tolerate 2 hours with offline tills, so a design that stops when the cloud is unreachable fails the business [@zt-handbook-10-6].
- **One identity per person.** The directory consolidation makes the cloud identity provider the only provider for interactive sign-in, with one identity per person from the human resources system [@zt-handbook-6-6].
- **Revocation must reach the store.** A leaver, a lost badge or a reported device must lose access within a stated time, including in a store whose link is down [@zt-handbook-10-4].

# Principles Applied {#sec-principles_applied}

- **The network location grants nothing.** A device on the store network reaches only what a decision allowed for its session.
- **Decision and enforcement are separate.** One decision point holds the only authoritative policy; gateways enforce it and decide nothing on their own beyond replaying a bounded, recent decision [@zt-handbook-10-6].
- **Each resource class declares how it fails.** Sales and stock use cached decisions; refunds, price changes and administration fail closed [@zt-handbook-10-1].
- **Every decision is evidence.** Live or cached, it is logged with its inputs and reaches security operations.
- **Policy is code.** Rules are versioned, tested against grant and deny scenarios and released in stages.

# Architecture Overview {#sec-architecture_overview}

@fig-site-zt shows one store and the central services it depends on. Every handheld, till and PC carries a device certificate from enrolment; the member of staff signs in at the start of a shift with a badge tap and a PIN. For each new session the gateway pair asks the central decision point, enforces the answer in front of the store applications and records it in its cache. Decisions are kept in the site's local log and forwarded to security operations.

```diagram
type: c4-container
id: fig-site-zt
title: "Zero trust access in one store"
alt: "Store staff sign in to a handheld, a till or a back-office PC with a badge and a PIN. The device opens sessions at the site gateway pair, the policy enforcement point, which asks the central policy decision point for each new session and admits the session to the store applications. The decision point takes identity and session risk from the identity provider, posture from device management and rules from the policy repository. The gateway keeps every decision in a local log and forwards it to security operations."
legend: auto
orientation: landscape
contrast: aa
spacing: auto
boundaries:
  - {id: central, label: "Central services", contains: [idp, pdp, mdm, policy]}
  - {id: store, label: "Store", contains: [handheld, gateway, resources]}
elements:
  - {id: idp, kind: container, label: "Identity provider", technology: "OIDC, SAML", description: "Identity, session risk", at: [0, 0]}
  - {id: pdp, kind: container, label: "Policy decision point", technology: "Central, two regions", description: "Decides each new session", at: [0, 1]}
  - {id: mdm, kind: container, label: "Device management", technology: "Certificates, posture", description: "Posture hourly", at: [0, 2]}
  - {id: policy, kind: container, label: "Policy repository", technology: "Policy as code", description: "140 scenario tests", at: [0, 3]}
  - {id: handheld, kind: container, label: "Handhelds, tills, PCs", technology: "Device certificate", description: "Badge and PIN per shift", at: [1, 0]}
  - {id: gateway, kind: container, label: "Site gateway pair", technology: "Policy enforcement point", description: "Decision cache and local log", at: [1, 1]}
  - {id: resources, kind: container, label: "Store applications", technology: "Store system, stock, order back office", description: "Only through the gateway", at: [1, 2]}
  - {id: soc, kind: container, label: "Security operations", technology: "Log platform", description: "Alerts, incidents", at: [1, 3]}
relations:
  - {from: handheld, to: gateway, label: "Opens a session", technology: "mTLS"}
  - {from: gateway, to: pdp, label: "Asks", technology: "mTLS"}
  - {from: gateway, to: resources, label: "Admits", technology: "HTTPS"}
  - {from: idp, to: pdp, label: "Identity, risk", technology: "OIDC, events"}
  - {from: mdm, to: pdp, label: "Posture", technology: "API"}
  - {from: policy, to: pdp, label: "Rules", technology: "Signed bundle"}
  - {from: gateway, to: soc, label: "Decisions", technology: "Stored, then forwarded"}
```

A distribution centre has the same blocks, with a cache service shared by all the gateways of the site, because picking waves run through the night and hundreds of devices start sessions within minutes of each other [@zt-handbook-10-6].

## Devices and staff sign-in {#sec-devices}

The device proves itself with its certificate and the person with a badge and a PIN. What differs is what each device can still do when the link is down.

| Device | Reaches | Sign-in, link up | Sign-in, link down |
| :--- | :--- | :--- | :--- |
| Shared handheld | Sales and stock functions | Badge tap and PIN at the start of the shift | The person already signed in unlocks with the PIN; nobody else can start |
| Back-office PC | Order back office, refunds, price changes, stock | Badge reader and PIN; same shift session and idle lock as a handheld | As a handheld; refunds and price changes are refused |
| Till | Sales; refunds and price overrides as their own classes | The cashier's badge and PIN open the till and its store-sales session | Cached decision for a cashier already signed in; otherwise the till's own offline mode |
| Self-checkout | Sales, by device certificate only | No staff session for the customer; the attendant who overrides an item signs in with a badge and PIN | Offline mode, without attendant overrides |

: Devices, sign-in and behaviour without a link {#tbl-devices}

Tills need the last column because a queue cannot wait for a sign-in problem. **Offline mode** is a function of the till software, separate from the gateway's cache. The till sells from its last price file, accepts any cashier on the store's roster, which it receives each day as a signed list, and holds the sales until the store system answers again. It refuses refunds and price overrides. The mode is limited to the 2 hours that store sales tolerate [@zt-handbook-10-6]. The till talks to the store system only through the gateway, and passes the amount to the payment terminal without ever seeing the card, so putting tills behind the gateway leaves the terminal segment as it was [@zt-assumptions].

A PIN is short, so a stolen device must not become a place to guess it. Handhelds, PCs and tills keep the offline verifier in the hardware-backed key store, from which it cannot be copied. Five wrong attempts erase it, and the device then waits for the link [@zt-assumptions].

## Resource classes, trust algorithm and failure behaviour {#sec-resource-classes}

The decision point does not use one algorithm for everything. Each resource class has a trust algorithm, chosen from the three the handbook compares, and a declared behaviour when the decision point cannot be reached [@zt-handbook-10-1].

| Resource class | Trust algorithm | Link down | Revocation target online | Why |
| :--- | :--- | :--- | :--- | :--- |
| Store sales | Criteria-based, singular | Cached decision while valid, then the tills' offline mode for 2 hours | 60 minutes | Decisions must be explainable to store managers; a queue must keep moving |
| Stock functions | Criteria-based, singular | Cached decision while valid | 60 minutes | Picking and replenishment must continue |
| Order refunds | Criteria-based, singular | Refused | 5 minutes | Money leaves the business; fails closed |
| Price changes | Criteria-based, singular | Refused | 5 minutes | Fraud and pricing errors; fails closed |
| Store server administration | Contextual, with behaviour history | Break-glass only | 5 minutes | High-value administration; elevation is a central decision [@zt-handbook-7-6] |

: Trust algorithm and failure behaviour per resource class {#tbl-resource-classes}

The revocation targets follow the handbook's guidance of 5 minutes for administration and payment and 60 minutes for low-risk tools [@zt-handbook-10-4]; the classification of store sales and stock as 60-minute classes is the retailer's own choice [@zt-assumptions].

## How the cache works {#sec-cache}

The cache is the part of the design that can go wrong quietly, so its rules are exact.

- **Online, every new session goes to the decision point.** The cache is written, never read, while the decision point answers. A gateway that answers from its cache while online is a defect [@zt-handbook-10-6].
- **An entry belongs to one person, one device and one resource class**, and is valid for 4 hours from the decision that created it.
- **Active shift sessions are re-evaluated every hour while online.** The gateway asks the decision point again for each active session, which applies a revocation within the 60-minute target and keeps every entry less than about an hour old [@zt-assumptions].
- **When the link fails, the cache is read.** A new session for sales or stock is admitted if a valid entry exists for that person, device and class. Because entries are at most about an hour old when the link fails, staff active before the outage keep working for at least about three hours of it; staff who had not signed in before the outage have no entry and are not admitted to the gateway's applications. If the next shift starts during the outage, it can only work the tills' offline mode.
- **Offline, a handheld or PC unlocks only for the person signed in on it.** It checks the PIN against the verifier stored for that shift and deleted at sign-out, so the 5-minute idle lock does not end the shift. Nobody else can sign in on that device until the link returns [@zt-assumptions].
- **When an entry expires during an outage**, the session for that class ends. Store sales continue on offline tills within their 2-hour tolerance; stock functions stop, and the store follows its continuity procedure.
- **Refunds, price changes and administration never use the cache.**

One risk is accepted: during an outage, a person revoked after their last re-evaluation keeps sales and stock access until their entry expires, at most 4 hours. They cannot refund, change a price or administer anything. Refusing all store access when the link fails would remove this risk and stop trading in every outage, so the design accepts it.

The cache was sized for a lost link of a few hours. It does not cover a destructive attack in which the central decision point itself is gone for most of a day: from the expiry of the last entry, a store has only its offline tills and their two-hour tolerance. That scenario belongs to the cyber recovery plan, and the decision point is a dependency that plan must know about.

## A shift, online and offline {#sec-shift-sequence}

@fig-shift-sequence follows one member of staff through a shift: a live decision at the first stock session, then a link failure in which a new stock session is admitted from the cache and a refund is refused. While the link is up the gateway repeats the first exchange every hour for each active session, which renews the cache entry; when the link returns, it forwards the decisions it kept, live and cached.

```diagram
type: sequence
id: fig-shift-sequence
title: "A shift on a shared handheld, before and during a link failure"
alt: "After a badge tap and a PIN, the handheld opens a stock session at the gateway. The gateway asks the policy decision point, which allows it with posture. Then the store link fails: a new stock session is admitted from the cache entry and a refund request is refused."
participants:
  - {id: handheld, kind: container, label: Shared handheld}
  - {id: gateway, kind: container, label: Site gateway}
  - {id: pdp, kind: container, label: Decision point}
messages:
  - {from: handheld, to: gateway, label: "Stock session, badge and PIN"}
  - {from: gateway, to: pdp, label: Decide session}
  - {from: pdp, to: gateway, label: Allow with posture, kind: reply}
  - {from: handheld, to: gateway, label: New stock session}
  - {from: gateway, to: handheld, label: "Admitted, cache entry", kind: reply}
  - {from: handheld, to: gateway, label: Order refund}
  - {from: gateway, to: handheld, label: Refused, kind: reply}
fragments:
  - {kind: critical, label: store link down, first: 4, last: 7}
```

A shared handheld changes hands at every shift. It locks after 5 minutes idle and signs the person out when it is docked; the shift session lasts at most 10 hours, and the next person starts with their own badge and PIN [@zt-handbook-10-6] [@zt-assumptions].

## Signals {#sec-signals}

The decision point uses the eight signals of the retailer's catalogue [@zt-handbook-10-1]. Each has a source, an owner, a freshness target and a defined behaviour when missing, as the chapter's review checklist asks [@zt-handbook-10-6].

| Signal | Source | Owner | Freshness | When missing |
| :--- | :--- | :--- | :--- | :--- |
| Workforce identity | Identity provider | Identity team | At sign-in | Session refused |
| Group and role entitlements | Identity provider | Identity team | At sign-in; hourly re-evaluation | Session refused |
| Managed-device posture | Device management | End-user computing | Hourly | Refused online; last cached posture offline |
| Shared-device identity | Device certificate | End-user computing | Certificate lifetime | Device refused |
| Store network zone | Gateway | Network team | Per request | Session refused |
| Session risk | Identity provider | Identity team | Per sign-in; pushed on change | Treated as elevated: refunds and price changes refused |
| Threat intelligence on malicious addresses | Security operations | Security operations | Daily | Rule skipped, logged |
| Resource classification | Policy repository | Security architecture | Per release | Resource treated as the highest class |

: Signal catalogue {#tbl-signals}

A rule may require a signal only as fresh as its source can deliver. The pilot taught this: posture was updated once a day when the first region went live. It is now hourly, and every rule is tested against the freshness of the signals it uses [@zt-handbook-10-6].

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

The handbook leaves products open, and so does this document: each solution building block names a kind of product, not a vendor [@zt-assumptions]. The retired flat store network is listed so that a site's conformance can be checked against what it replaces.

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| ADR 0001: an enclave gateway per site with central decisions and a local cache | Store network as the trust zone with MFA at the back-office login; a central identity-aware proxy only | More components to run; cached decisions must expire safely; up to 4 hours of residual access for a person revoked during an outage [@zt-handbook-10-6] |
| Cache read only when the decision point is unreachable; hourly re-evaluation online | Cache read for every session in a shift | One central call per session; revocation reaches the store within the online target |
| Badge tap and PIN on handhelds, PCs and tills, with the device certificate | Personal devices; password per application | Not phishing-resistant; accepted for store functions only, never for administration |
| One decision point for stores and offices | A separate store policy engine | Office and store rules share one repository and one release process [@zt-handbook-10-1] |
| Just-in-time elevation for store support against a ticket | Standing administrative rights; approval for every elevation | Depends on the privileged access platform being available [@zt-handbook-7-6] |

: Key decisions {#tbl-key-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Mechanism | Evidence |
| :--- | :--- | :--- | :--- |
| Shift sign-in time | Under 10 seconds, the store operations limit | Badge and PIN; one decision per session | About 6 seconds, measured after the rollout [@zt-handbook-10-6] |
| Trading continuity | Staff active before an outage keep sales and stock for at least about 3 hours | Hourly re-evaluation; 4-hour entries; gateway pair | Four-hour outage test per region; cache-expiry test in the laboratory |
| Decision point availability | 99.95% a month; a region failure invisible to stores | Two cloud regions; gateways treat an unreachable decision point as a link failure | Monthly availability report; region failover test each quarter [@zt-assumptions] |
| Revocation | 5 minutes for money and administration, 60 minutes for sales and stock, online | The decision point pushes a session end to the gateways when the identity provider reports a revocation; hourly re-evaluation as the backstop | Revocation test per release: how long a revoked session survives [@zt-handbook-10-4] |
| Containment | A compromised device reaches only the store system's sign-in page | No network trust; gateway in front of every store application | Purple-team exercise [@zt-handbook-10-6] |
| Accountability | Every staff session tied to a named person and a known device | Certificates; one identity per person | 100% of staff sessions in stores after the rollout [@zt-handbook-10-6]. Self-checkout sales sessions have no staff member and are counted apart: each is tied to an enrolled device, and each attendant override to a person |
| Decisions with posture | 95% or more | Hourly posture from device management | 97% after the rollout, from none [@zt-handbook-10-6] |
| Detection | Every decision reaches security operations | Site log store and forwarder | Alert when a site's forwarding is silent for an hour while its link is up |

: Quality attributes {#tbl-quality}

# Threats the Design Answers {#sec-threats-answered}

The design was tested against one attacker goal: reach the stock application or the order back office from inside a store. @fig-store-attack-tree shows the four ways in and what blocks each. In the purple-team exercise of July 2026, after the rollout, a simulated compromised back-office PC reached only the store system's sign-in page; the previous design had let it reach the stock application and the order back office [@zt-handbook-10-6] [@zt-assumptions].

```diagram
type: attack-tree
id: fig-store-attack-tree
title: "Reach store applications from inside a store"
alt: "Attack tree. The goal is to reach the stock application or the order back office from inside a store. Four alternatives. Ride a legitimate staff session from a compromised back-office PC, blocked by posture in each decision, endpoint detection and session end on a posture change. Use a stolen handheld, which needs both the enrolled device and a badge with its PIN; the PIN cannot be guessed on the device, because five wrong attempts erase the verifier. Use a revoked identity during an outage, which needs both a link failure and a revocation after the last re-evaluation; only sales and stock are reachable, for at most 4 hours. Take over the site gateway, blocked by administration only through the privileged access path and signed policy bundles."
nodes:
  - {id: goal, label: Reach stock or order back office from inside a store}
  - {id: ride, label: Ride a staff session from a compromised PC, parent: goal, feasibility: medium, mitigations: [Posture checked in each decision, Endpoint detection on every PC, Session ends on posture change]}
  - {id: stolen, label: Use a stolen handheld, parent: goal, gate: and}
  - {id: device, label: Hold an enrolled handheld, parent: stolen, feasibility: medium, mitigations: [Certificate revoked when reported]}
  - {id: badge, label: Hold a badge and its PIN, parent: stolen, feasibility: low, mitigations: [Badge revoked like a password, Five attempts then verifier erased]}
  - {id: revoked, label: Use a revoked identity in an outage, parent: goal, gate: and}
  - {id: outage, label: Store link down, parent: revoked, feasibility: medium, mitigations: [Gateway pair; two links per store]}
  - {id: window, label: Revoked after last re-evaluation, parent: revoked, feasibility: low, mitigations: [Hourly re-evaluation, Money functions fail closed]}
  - {id: gateway, label: Take over the site gateway, parent: goal, feasibility: low, mitigations: [Admin only via privileged path, Signed policy bundles, Gateway logs forwarded]}
```

The gateway itself is a high-value target: it holds the cache and sits in front of every store application. It is administered only through the privileged access path, accepts only policy bundles signed by the release pipeline, and forwards its own administration events with its decisions [@zt-handbook-7-6] [@zt-assumptions].

# Variations and Options {#sec-variations_and_options}

- **Distribution centre.** Adds the shared cache service; night shifts make hundreds of sessions start at once.
- **Small store.** Still runs a gateway pair: one gateway would make a hardware fault a trading outage.
- **Supplier support.** Suppliers that maintain point-of-sale and monitoring software use named accounts on the gateway, with approval for each session [@zt-handbook-7-6].
- **Self-checkout.** Enrolled like a till; the customer has no identity in this design, so the device certificate alone opens the sales session.
- **Acquired stores.** Received the gateway pair as part of the standard site template, with network access control using device certificates [@zt-handbook-11-6].

# Constraints {#sec-constraints}

- Payment terminals stay in their own segment. The gateway pair filters that segment's traffic; no staff session is ever admitted to it.
- No rule may require a signal fresher than its source delivers; the release test enforces it.
- Policy releases on peak trading days need the store operations owner's approval [@zt-handbook-10-6].
- Stores are not changed in the peak trading weeks [@zt-assumptions].

# Conformance {#sec-conformance}

A site conforms when it passes every check below. The thresholds are per site; the estate-wide figures (broad rules from 46 to 9, posture in 97% of decisions) describe the 180 stores and four distribution centres together after the rollout and are not the test of one site [@zt-handbook-10-6].

| Check | Threshold for one site | Evidence |
| :--- | :--- | :--- |
| No staff access outside the gateway | Zero firewall rules granting staff devices access to store applications | Firewall rule export for the site |
| Decisions use posture | Posture present in at least 95% of the site's decisions in the month | Decision log, by site |
| Cache used only offline | No cached decision while the site's link and the decision point were up | Decision log against link monitoring |
| Outage behaviour | Sales and stock continue; refunds, price changes and administration refused; one till sells in offline mode to a cashier without a cached decision | Site outage test at go-live |
| Logging | Decisions taken during the outage test reach security operations within an hour of the link returning | Security operations platform |
| No standing store administrator | No permanent administrative rights on the site's servers and PCs | Privileged access report [@zt-handbook-7-6] |

: Conformance checks per site {#tbl-conformance}

# Operations {#sec-operations}

The network team runs the gateway pairs as one fleet: one configuration from the policy repository's release, patched in the overnight network window, with the second gateway of each pair taking traffic during the change. The cache service in each distribution centre is patched outside picking waves [@zt-assumptions].

Security operations receives three kinds of signal from the design:

- **Decisions**, from every site's log store. A site whose forwarding falls silent for more than an hour while its link is up raises an alert, because a gateway that stops logging is either broken or tampered with.
- **Refusals by resource class.** A sudden rise in refused stock sessions across many stores is more likely a bad rule than an attack; the first person called is the policy owner, not the incident responder.
- **Cache use by site.** A store that runs on cached decisions for more than two hours has a link problem that the network team should already know about.

The pilot showed why the second signal matters. When a rule required a posture signal fresher than the device-management service delivered, handhelds were refused stock access from opening, and by mid-morning every handheld in 30 stores was refused; the cache could not help, because the decision point was reachable and refusing, and the new rule had invalidated the entries as well [@zt-handbook-10-6]. The rule covered stock functions only, so the tills kept selling. A rule now meets the signal-freshness test and an audit stage before it can refuse anyone, and a refusal alert if it still does.

# Governance {#sec-governance}

Security architecture owns this reference architecture and the policy repository; the chief information security officer approves changes to it. Rules are proposed by pull request, reviewed by the owner of the resource class and released in stages: audit mode, one store, one region, the estate [@zt-handbook-10-1]. Each release runs the 140 access scenarios, the signal-freshness test and the revocation test, and a release on a peak trading day needs the store operations owner's approval [@zt-handbook-10-6].

@fig-rule-release shows who can stop a rule. The pipeline refuses to skip a stage: in the pilot, one region was the smallest target it could release to, and the one-store stage existed only on paper.

```diagram
type: swimlane
orientation: landscape
id: fig-rule-release
title: "The path of a rule from proposal to every store"
alt: "Swimlane with four lanes. Security architecture proposes a rule. The owner of the resource class reviews it. The release pipeline runs the access scenarios and the freshness and revocation tests, then evaluates the rule in audit mode without refusing anyone. The resource class owner decides whether the audit shows refusals of legitimate work. If so, security architecture corrects the rule and it starts again. If not, the store operations owner approves the release when it falls on a peak trading day, and the pipeline enforces it in one store, one region and then the estate."
lanes:
  - {id: sec, label: Security architecture}
  - {id: owner, label: Resource class owner}
  - {id: pipe, label: Release pipeline}
  - {id: ops, label: Store operations owner}
steps:
  - {id: propose, lane: sec, kind: task, label: "Propose the rule", at: 0}
  - {id: review, lane: owner, kind: task, label: "Review the rule", at: 0}
  - {id: audit, lane: pipe, kind: task, label: "Tests, then audit mode", at: 1}
  - {id: check, lane: owner, kind: decision, label: "Blocks work?", at: 2}
  - {id: fix, lane: sec, kind: task, label: "Correct the rule; start again", at: 2}
  - {id: peak, lane: ops, kind: task, label: "Approve if a peak day", at: 3}
  - {id: enforce, lane: pipe, kind: task, label: "Enforce: one store, region, estate", at: 4}
flows:
  - {from: propose, to: review}
  - {from: review, to: audit}
  - {from: audit, to: check}
  - {from: check, to: fix, label: "yes"}
  - {from: check, to: peak, label: "no"}
  - {from: peak, to: enforce}
```

The reference is reviewed every six months and after any incident in which a rule refused legitimate trading.


