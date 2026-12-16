---
title: "Reference Architecture: Zero Trust Access in a Store or Distribution Centre"
doc_type: reference-arch
subtitle: "What every site must run so that each staff session is decided centrally and trading survives a lost connection"
name: "Site zero trust access"
domain:
  - application
  - data
  - technology
version: "1.1.0"
status: approved
owner: "Security architecture"
review_date: "2025-12-19"
language: en
date: "2025-06-27"
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.1.0"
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
      changes: "After the first pilot region: signal-freshness test for every rule, hourly posture, peak-day release approval, refusal alerts by resource class"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture describes how staff in Quillmere's 180 own stores and four distribution centres reach the store system, the stock application, the order back office and store servers under zero trust. In the terms of NIST SP 800-207 it is an enclave-based deployment: a central **policy decision point** decides each new session from identity, device and context signals, and a **policy enforcement point**, an enclave gateway in each site, enforces the decision in front of the site's resources and keeps trading when the site loses its connection [@zt-nist-800-207] [@zt-handbook-10-6]. Every site project, network refresh and new store application builds within it.

It covers staff on shared handhelds and back-office PCs, and store support staff who administer store systems. It does not cover:

- **payment terminals**, which the enterprise roadmap already segmented from every other store system [@zt-handbook-10-6];
- **office staff**, who reach applications through zero trust network access, which replaced the office VPN in year one [@zt-handbook-10-4];
- **customer identity**;
- **the 40 stores acquired with Vantmoor**, whose flat networks are rebuilt on the standard site template, with enclave gateways, by the cardholder data environment programme; they adopt this architecture as part of that template and are not migrated by this programme [@zt-handbook-11-6].

<!-- standards -->

# Problem and Context {#sec-problem_and_context}

Store devices trusted the store network: any device on it could reach the store system, the stock application and the order back office [@zt-handbook-10-6]. The attack-path analysis found 2,140 identities with a path to domain administrator rights, most of them through store systems [@zt-handbook-7-6]. A compromised back-office PC or a stolen handheld was therefore a way into every system in the store.

Four facts shape the design:

- **Shared devices, no personal ones.** About 1,900 handhelds are shared across shifts, next to about 900 back-office PCs; most staff have no corporate mailbox and no personal corporate device [@zt-handbook-a6] [@zt-handbook-10-6].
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

@fig-site-zt shows one store and the central services it depends on. The handheld carries a device certificate from enrolment; the member of staff signs in at the start of a shift with a badge tap and a PIN. For each new session the gateway pair asks the central decision point, enforces the answer in front of the store applications and records it in its cache. Decisions are kept in the site log store and forwarded to security operations.

```diagram
type: c4-container
id: fig-site-zt
title: "Zero trust access in one store"
alt: "Store staff sign in to a shared handheld with a badge and a PIN. The handheld opens sessions at the site gateway pair, the policy enforcement point, which asks the central policy decision point for each new session and admits the session to the store applications. The decision point takes identity and session risk from the identity provider, posture from device management and rules from the policy repository. The gateway writes every decision to the site log store, which forwards decisions to security operations."
legend: auto
orientation: landscape
contrast: aa
spacing: auto
boundaries:
  - {id: central, label: "Central services", contains: [idp, pdp, mdm, policy]}
  - {id: store, label: "Store", contains: [handheld, gateway, resources, logstore]}
elements:
  - {id: idp, kind: container, label: "Identity provider", technology: "OIDC, SAML", description: "Identity, session risk", at: [0, 0]}
  - {id: pdp, kind: container, label: "Policy decision point", technology: "Central, two regions", description: "Decides each new session", at: [0, 1]}
  - {id: mdm, kind: container, label: "Device management", technology: "Certificates, posture", description: "Posture hourly", at: [0, 2]}
  - {id: policy, kind: container, label: "Policy repository", technology: "Policy as code", description: "140 scenario tests", at: [0, 3]}
  - {id: handheld, kind: container, label: "Shared handheld", technology: "Device certificate", description: "Badge and PIN per shift", at: [1, 0]}
  - {id: gateway, kind: container, label: "Site gateway pair", technology: "Policy enforcement point", description: "Bounded decision cache", at: [1, 1]}
  - {id: resources, kind: container, label: "Store applications", technology: "Store system, stock, order back office", description: "Only through the gateway", at: [1, 2]}
  - {id: logstore, kind: database, label: "Site log store", technology: "Store and forward", description: "Keeps decisions offline", at: [2, 1]}
  - {id: soc, kind: system, external: true, label: "Security operations", description: "Detection platform", at: [2, 3]}
relations:
  - {from: handheld, to: gateway, label: "Opens a session", technology: "mTLS"}
  - {from: gateway, to: pdp, label: "Asks for a decision", technology: "HTTPS"}
  - {from: gateway, to: resources, label: "Admits the session"}
  - {from: idp, to: pdp, label: "Identity, risk"}
  - {from: mdm, to: pdp, label: "Posture"}
  - {from: policy, to: pdp, label: "Released rules"}
  - {from: gateway, to: logstore, label: "Every decision"}
  - {from: logstore, to: soc, label: "Forwards"}
```

A distribution centre has the same blocks, with a cache service shared by all the gateways of the site, because picking waves run through the night and hundreds of devices start sessions within minutes of each other [@zt-handbook-10-6].

## Resource classes, trust algorithm and failure behaviour {#sec-resource-classes}

The decision point does not use one algorithm for everything. Each resource class has a trust algorithm, chosen from the three the handbook compares, and a declared behaviour when the decision point cannot be reached [@zt-handbook-10-1].

| Resource class | Trust algorithm | Link down | Revocation target online | Why |
| :--- | :--- | :--- | :--- | :--- |
| Store sales | Criteria-based, singular | Cached decision while valid | 60 minutes | Decisions must be explainable to store managers; sales also continue on offline tills for 2 hours |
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
- **When the link fails, the cache is read.** A new session for sales or stock is admitted if a valid entry exists for that person, device and class. Because entries are at most about an hour old when the link fails, staff active before the outage keep working for at least about three hours of it; staff who had not signed in before the outage have no entry and are not admitted to the gateway's applications.
- **When an entry expires during an outage**, the session for that class ends. Store sales continue on offline tills within their 2-hour tolerance; stock functions stop, and the store follows its continuity procedure.
- **Refunds, price changes and administration never use the cache.**

The accepted risk is stated plainly: during an outage, a person revoked after their last re-evaluation keeps sales and stock access until their entry expires, at most 4 hours. They cannot refund, change a price or administer anything. The design accepts this because the alternative, refusing all store access when the link fails, stops trading in exactly the situations the stores fear most.

## A shift, online and offline {#sec-shift-sequence}

@fig-shift-sequence follows one member of staff through a shift: a live decision at the first stock session, an hourly re-evaluation, then a link failure in which a new stock session is admitted from the cache and a refund is refused.

```diagram
type: sequence
id: fig-shift-sequence
title: "A shift on a shared handheld, before and during a link failure"
alt: "The member of staff taps a badge and enters a PIN on the handheld. The handheld opens a stock session at the gateway with its device certificate. The gateway asks the policy decision point, which allows with posture; the gateway records the decision in its cache and logs it. An hour later the gateway re-evaluates the session with the decision point. Then the store link fails: a new stock session is admitted from the cache, a refund request is refused, and both answers are written to the site log store for forwarding when the link returns."
participants:
  - {id: staff, kind: person, label: Store staff}
  - {id: handheld, kind: container, label: Shared handheld}
  - {id: gateway, kind: container, label: Site gateway}
  - {id: pdp, kind: container, label: Decision point}
  - {id: logs, kind: database, label: Site log store}
messages:
  - {from: staff, to: handheld, label: Badge tap and PIN}
  - {from: handheld, to: gateway, label: Open stock session, technology: mTLS}
  - {from: gateway, to: pdp, label: Decide session}
  - {from: pdp, to: gateway, label: Allow with posture, kind: reply}
  - {from: gateway, to: logs, label: Live decision, kind: async}
  - {from: gateway, to: pdp, label: Hourly re-evaluation}
  - {from: pdp, to: gateway, label: Still allowed, kind: reply}
  - {from: handheld, to: gateway, label: New stock session}
  - {from: gateway, to: gateway, label: Valid cache entry}
  - {from: handheld, to: gateway, label: Order refund}
  - {from: gateway, to: handheld, label: Refused, kind: reply}
  - {from: gateway, to: logs, label: Cached and refused, kind: async}
fragments:
  - {kind: critical, label: store link down, first: 8, last: 12}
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

The freshness column is the lesson of the pilot: a rule may require a signal only as fresh as its source can deliver. Posture was updated once a day when the first region went live; it is now hourly, and every rule is tested against the freshness of the signals it uses [@zt-handbook-10-6].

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
| Badge tap and PIN on shared handhelds, with the device certificate | Personal devices; password per application | Not phishing-resistant; accepted for store functions only, never for administration |
| One decision point for stores and offices | A separate store policy engine | Office and store rules share one repository and one release process [@zt-handbook-10-1] |
| Just-in-time elevation for store support against a ticket | Standing administrative rights; approval for every elevation | Depends on the privileged access platform being available [@zt-handbook-7-6] |

: Key decisions {#tbl-key-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Mechanism | Evidence |
| :--- | :--- | :--- | :--- |
| Shift sign-in time | Under 10 seconds, the store operations limit | Badge and PIN; one decision per session | Measured at about 6 seconds after rollout [@zt-handbook-10-6] |
| Trading continuity | Staff active before an outage keep sales and stock for at least about 3 hours | Hourly re-evaluation; 4-hour entries; gateway pair | Four-hour outage test per region; cache-expiry test in the laboratory |
| Decision point availability | 99.95% a month; a region failure invisible to stores | Two cloud regions; gateways treat an unreachable decision point as a link failure | Monthly availability report; region failover test each quarter [@zt-assumptions] |
| Revocation | 5 minutes for money and administration, 60 minutes for sales and stock, online | Events from the identity provider; hourly re-evaluation | Revocation test per release: how long a revoked session survives [@zt-handbook-10-4] |
| Containment | A compromised device reaches only the store system's sign-in page | No network trust; gateway in front of every store application | Purple-team exercise [@zt-handbook-10-6] |
| Accountability | Every session tied to a named person and a known device | Certificates; one identity per person | 100% of store sessions [@zt-handbook-10-6] |
| Detection | Every decision reaches security operations | Site log store and forwarder | Alert when a site's forwarding is silent for an hour while its link is up |

: Quality attributes {#tbl-quality}

# Threats the Design Answers {#sec-threats-answered}

The design was tested against one attacker goal: reach the stock application or the order back office from inside a store. @fig-store-attack-tree shows the four ways in and what blocks each. The purple-team exercise after rollout found that a simulated compromised back-office PC reached only the store system's sign-in page [@zt-handbook-10-6].

```diagram
type: attack-tree
id: fig-store-attack-tree
title: "Reach store applications from inside a store"
alt: "Attack tree. The goal is to reach the stock application or the order back office from inside a store. Four alternatives. Ride a legitimate staff session from a compromised back-office PC, blocked by posture in each decision, endpoint detection and session end on a posture change. Use a stolen handheld, which needs both the enrolled device and a badge with its PIN. Use a revoked identity during an outage, which needs both a link failure and a revocation after the last re-evaluation; only sales and stock are reachable, for at most 4 hours. Take over the site gateway, blocked by administration only through the privileged access path and signed policy bundles."
nodes:
  - {id: goal, label: Reach stock or order back office from inside a store}
  - {id: ride, label: Ride a staff session from a compromised PC, parent: goal, feasibility: medium, mitigations: [Posture checked in each decision, Endpoint detection on every PC, Session ends on posture change]}
  - {id: stolen, label: Use a stolen handheld, parent: goal, gate: and}
  - {id: device, label: Hold an enrolled handheld, parent: stolen, feasibility: medium, mitigations: [Certificate revoked when reported]}
  - {id: badge, label: Hold a badge and its PIN, parent: stolen, feasibility: low, mitigations: [Badge revoked like a password, Idle lock and 10-hour session]}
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
- **Acquired stores.** Receive the gateway pair as part of the standard site template, with network access control using device certificates [@zt-handbook-11-6].

# Constraints {#sec-constraints}

- Payment terminals stay in their own segment and are not reached through the gateway.
- No rule may require a signal fresher than its source delivers; the release test enforces it.
- Policy releases on peak trading days need the store operations owner's approval [@zt-handbook-10-6].
- Stores are not changed in the peak trading weeks [@zt-assumptions].

# Conformance {#sec-conformance}

A site conforms when it passes every check below. The thresholds are per site; the estate-wide figures (broad rules from 46 to 9, posture in 97% of decisions) are the sum of conforming sites, not the test of one [@zt-handbook-10-6].

| Check | Threshold for one site | Evidence |
| :--- | :--- | :--- |
| No staff access outside the gateway | Zero firewall rules granting staff devices access to store applications | Firewall rule export for the site |
| Decisions use posture | Posture present in at least 95% of the site's decisions in the month | Decision log, by site |
| Cache used only offline | No cached decision while the site's link and the decision point were up | Decision log against link monitoring |
| Outage behaviour | Sales and stock continue; refunds, price changes and administration refused | Site outage test at go-live |
| Logging | Decisions taken during the outage test reach security operations within an hour of the link returning | Security operations platform |
| No standing store administrator | No permanent administrative rights on the site's servers and PCs | Privileged access report [@zt-handbook-7-6] |

: Conformance checks per site {#tbl-conformance}

# Operations {#sec-operations}

The network team runs the gateway pairs as one fleet: one configuration from the policy repository's release, patched in the overnight network window, with the second gateway of each pair taking traffic during the change. The cache service in each distribution centre is patched outside picking waves [@zt-assumptions].

Security operations receives three kinds of signal from the design:

- **Decisions**, from every site's log store. A site whose forwarding falls silent for more than an hour while its link is up raises an alert, because a gateway that stops logging is either broken or tampered with.
- **Refusals by resource class.** A sudden rise in refused stock sessions across many stores is more likely a bad rule than an attack; the first person called is the policy owner, not the incident responder.
- **Cache use by site.** A store that runs on cached decisions for more than an hour has a link problem that the network team should already know about.

The pilot showed why the second signal matters. When a rule required a posture signal fresher than the device-management service delivered, handhelds were refused stock access from opening, and by mid-morning every handheld in 30 stores was refused; the cache did not help because the new rule invalidated it [@zt-handbook-10-6]. The refusal alert, the signal-freshness test and the hourly posture update now stand between a rule and the stores.

# Governance {#sec-governance}

Security architecture owns this reference architecture and the policy repository; the chief information security officer approves changes to it. Rules are proposed by pull request, reviewed by the owner of the resource class and released in stages: audit mode, one store, one region, the estate [@zt-handbook-10-1]. Each release runs the 140 access scenarios, the signal-freshness test and the revocation test, and a release on a peak trading day needs the store operations owner's approval [@zt-handbook-10-6]. The reference is reviewed every six months and after any incident in which a rule refused legitimate trading.

# References {#sec-references}

- *Security Architecture Handbook*, Sections 6.6 [@zt-handbook-6-6], 7.6 [@zt-handbook-7-6], 10.1 [@zt-handbook-10-1], 10.4 [@zt-handbook-10-4], 10.6 [@zt-handbook-10-6] and 11.6 [@zt-handbook-11-6], and Appendix A.6 [@zt-handbook-a6].
- NIST SP 800-207, *Zero Trust Architecture* [@zt-nist-800-207].
