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
review_date: "2026-03-27"
language: en
date: "2025-09-26"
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
      date: "2025-03-28"
      author: "Security architecture"
      changes: "Building blocks, signals, cache behaviour per resource class, logging path"
    - version: "1.1.0"
      date: "2025-09-26"
      author: "Security architecture"
      changes: "After the first pilot region: signal freshness test for every rule, hourly posture, peak-day release approval"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture describes how staff in Quillmere's 180 stores and four distribution centres reach the store system, the stock application, the order back office and store servers under zero trust: each new session is decided by a central policy decision service from identity, device and context signals, and enforced by a gateway in the site that keeps trading when the connection fails [@zt-handbook-10-6]. Every site project, network refresh and new store application builds within it.

It covers staff on shared handhelds and back-office PCs, and store support staff elevating to administer store systems. It does not cover payment terminals, which the enterprise roadmap already segmented from every other store system, customer identity, or office staff, who reach applications through the identity-aware proxy that replaced the office VPN [@zt-handbook-10-6].

<!-- standards -->

# Problem and Context {#sec-problem_and_context}

Store devices trusted the store network: any device on it could reach the store system, the stock application and the order back office [@zt-handbook-10-6]. The attack-path analysis found 2,140 identities with a path to domain administrator rights, most of them through store systems [@zt-handbook-7-6]. A compromised back-office PC or a stolen handheld was therefore a way into every system in the store.

Three facts shape the design:

- **Shared devices, no personal ones.** About 1,900 handhelds are shared across shifts, next to about 900 back-office PCs; most staff have no corporate mailbox and no personal corporate device [@zt-handbook-a-devices] [@zt-handbook-10-6].
- **The link can fail for hours.** Store sales tolerate 2 hours with offline tills, so a design that stops when the cloud is unreachable fails the business [@zt-handbook-10-6].
- **One identity per person.** The directory consolidation makes the cloud identity provider the only provider for interactive sign-in, with one identity per person from the human resources system [@zt-handbook-6-6].

# Principles Applied {#sec-principles_applied}

- **The network location grants nothing.** A device on the store network reaches only what a decision allowed for its session.
- **Decision and enforcement are separate.** One decision service holds the only authoritative policy; gateways enforce it and never decide on their own beyond a cached decision [@zt-handbook-10-6].
- **Each resource class declares how it fails.** Sales and stock use cached decisions; refunds and price changes fail closed.
- **Every decision is evidence.** Live or cached, it is logged with its inputs and reaches security operations.
- **Policy is code.** Rules are versioned, tested against grant and deny scenarios and released in stages.

# Architecture Overview {#sec-architecture_overview}

@fig-site-zt shows one store. The handheld carries a device certificate from enrolment; the member of staff signs in at the start of a shift with a badge tap and a PIN. The site gateway asks the central decision service for each new session, enforces the answer in front of the store resources and caches it with the device's posture. Decisions are kept in the site log store and forwarded to security operations.

```diagram
type: c4-container
id: fig-site-zt
title: "Zero trust access in one store"
alt: "A member of staff signs in to a shared handheld with a badge and a PIN. The handheld connects to the site enforcement gateway, which asks the central policy decision service for a decision and enforces it in front of the store system, the stock application and the order back office. The decision service reads identity from the workforce identity provider and posture from device management, and loads its rules from the policy repository. The gateway writes every decision to the site log store, which forwards decisions to security operations."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: store, label: "Store", contains: [handheld, gateway, logstore, resources]}
  - {id: central, label: "Central services", contains: [pdp, idp, mdm, policy]}
elements:
  - {id: staff, kind: person, label: "Store staff", description: "Badge tap and PIN per shift", at: [0, 0]}
  - {id: handheld, kind: container, label: "Shared handheld", technology: "Managed device", description: "Device certificate", at: [1, 0]}
  - {id: gateway, kind: container, label: "Site gateway pair", technology: "Enforcement gateway", description: "Caches decisions 4 hours", at: [1, 1]}
  - {id: resources, kind: container, label: "Store applications", technology: "Store system, stock, order back office", description: "Reached only through the gateway", at: [1, 2]}
  - {id: logstore, kind: database, label: "Site log store", technology: "Store and forward", description: "Keeps decisions offline", at: [2, 1]}
  - {id: pdp, kind: container, label: "Policy decision service", technology: "Central", description: "Decides each new session", at: [0, 1]}
  - {id: idp, kind: container, label: "Identity provider", technology: "OIDC, SAML", description: "One identity per person", at: [0, 2]}
  - {id: mdm, kind: container, label: "Device management", technology: "Posture, certificates", description: "Posture hourly", at: [0, 3]}
  - {id: policy, kind: container, label: "Policy repository", technology: "Policy as code", description: "140 scenario tests", at: [0, 4]}
  - {id: soc, kind: system, external: true, label: "Security operations", description: "Detection platform", at: [2, 3]}
relations:
  - {from: staff, to: handheld, label: "Signs in for a shift"}
  - {from: handheld, to: gateway, label: "Opens a session", technology: "Mutual TLS"}
  - {from: gateway, to: pdp, label: "Asks for a decision", technology: "HTTPS"}
  - {from: gateway, to: resources, label: "Admits the session"}
  - {from: pdp, to: idp, label: "Identity and groups"}
  - {from: pdp, to: mdm, label: "Device posture"}
  - {from: policy, to: pdp, label: "Released rules"}
  - {from: gateway, to: logstore, label: "Every decision"}
  - {from: logstore, to: soc, label: "Forwards when online"}
```

A distribution centre has the same blocks, with a cache service that holds decisions for all the gateways of the site, because picking waves run through the night and many devices start sessions at once [@zt-handbook-10-6].

## A shift, online and offline {#sec-shift-sequence}

@fig-shift-sequence follows one member of staff through a shift. The first session of the shift goes to the central decision service; later sessions on the same device and the same shift reuse nothing but the cached decision for the same resource class, and only while it is under 4 hours old. When the link fails mid-shift, the gateway answers from the cache for sales and stock and refuses a refund, and every answer is written to the site log store.

```diagram
type: sequence
id: fig-shift-sequence
title: "A shift on a shared handheld, before and during a link failure"
alt: "The member of staff taps a badge and enters a PIN on the handheld. The handheld opens a session at the site gateway with its device certificate. The gateway asks the policy decision service, which returns a decision with the device posture; the gateway caches it and admits the session to the stock application. Later the store link fails: a new stock session is admitted from the cache, a refund request is refused, and both answers are written to the site log store, which forwards them to security operations when the link returns."
participants:
  - {id: staff, kind: person, label: Store staff}
  - {id: handheld, kind: container, label: Shared handheld}
  - {id: gateway, kind: container, label: Site gateway}
  - {id: pdp, kind: container, label: Policy decision service}
  - {id: logs, kind: database, label: Site log store}
messages:
  - {from: staff, to: handheld, label: Badge tap and PIN}
  - {from: handheld, to: gateway, label: Open stock session, technology: mTLS}
  - {from: gateway, to: pdp, label: Decide session}
  - {from: pdp, to: gateway, label: Allow with posture, kind: reply}
  - {from: gateway, to: gateway, label: Cache for 4 hours}
  - {from: gateway, to: logs, label: Live decision, kind: async}
  - {from: handheld, to: gateway, label: New stock session}
  - {from: gateway, to: gateway, label: Allow from cache}
  - {from: handheld, to: gateway, label: Order refund}
  - {from: gateway, to: handheld, label: Refused, kind: reply}
  - {from: gateway, to: logs, label: Cached and refused decisions, kind: async}
fragments:
  - {kind: critical, label: store link down, first: 7, last: 11}
```

The shift session itself lasts at most 10 hours; a new shift starts with a new badge tap and PIN, whatever the cache holds [@zt-handbook-10-6].

## Behaviour when the connection fails {#sec-offline}

| Resource class | Online | Link down | Why |
| :--- | :--- | :--- | :--- |
| Store sales | Live decision | Cached decision for known staff on known devices, up to 4 hours | Sales tolerate 2 hours offline; the cache covers a long outage |
| Stock functions | Live decision | Cached decision, up to 4 hours | Picking and replenishment must continue |
| Order refunds | Live decision | Refused | Money leaves the business; fails closed |
| Price changes | Live decision | Refused | Fraud and pricing errors; fails closed |
| Store servers (administration) | Privileged access path | Break-glass only | Elevation is a central decision |

: Failure behaviour per resource class {#tbl-offline}

## Signals {#sec-signals}

| Signal | Source | Owner | Freshness | When missing |
| :--- | :--- | :--- | :--- | :--- |
| Person and role | Workforce identity provider | Identity team | At sign-in | Session refused |
| Shift authentication | Badge tap and PIN on the handheld | Identity team | At most 10 hours | New sign-in required |
| Device identity | Device certificate from enrolment | End-user computing | Certificate lifetime | Device refused |
| Device posture | Device management service | End-user computing | Hourly | Last cached posture up to 4 hours, then refused |
| Site and time | Gateway | Network team | Per request | Session refused |

: Signals with owner, freshness and behaviour when missing {#tbl-signals}

The freshness column is the lesson of the pilot: a rule may require a signal only as fresh as its source can deliver. Posture was updated once a day when the first region went live; it is now hourly, and every rule is tested against the freshness of the signals it uses [@zt-handbook-10-6].

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

The handbook leaves products open, and so does this document: each solution building block names a kind of product, not a vendor [@zt-assumptions].

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| ADR 0001: an enclave gateway per site with central decisions and a local cache | Store network as the trust zone with MFA at the back-office login; a central identity-aware proxy only | More components to run; cached decisions must expire safely [@zt-handbook-10-6] |
| Badge tap and PIN on shared handhelds, shift session of at most 10 hours | Personal devices; password per application | The badge becomes a credential: a lost badge is reported and revoked like a password |
| One decision service for stores and offices | A separate store policy engine | Office and store rules share one repository and one release process |
| Just-in-time elevation for store support against a ticket | Standing administrative rights; approval for every elevation | Depends on the privileged access platform being available [@zt-handbook-7-6] |

: Key decisions {#tbl-key-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Mechanism | Evidence |
| :--- | :--- | :--- | :--- |
| Shift sign-in time | Under 10 seconds, the store operations limit | Badge and PIN; one decision per session, not per request | Measured at about 6 seconds after rollout [@zt-handbook-10-6] |
| Trading continuity | Sales and stock through a 4-hour outage | Cached decisions and posture in the gateway pair | Outage test per site before go-live |
| Containment | A compromised device reaches only the sign-in page | No network trust; gateway in front of every store application | Purple-team exercise [@zt-handbook-10-6] |
| Accountability | Every session tied to a named person and a known device | Certificates, one identity per person | 100% of store sessions [@zt-handbook-10-6] |
| Detection | Every decision reaches security operations | Site log store and forwarder | Forwarding gap alert after the link returns |

: Quality attributes {#tbl-quality}

# Threats the Design Answers {#sec-threats-answered}

## What a compromised device can still reach {#sec-attack-tree}

The design was tested against one attacker goal: reach the stock application or the order back office from a device in the store. @fig-store-attack-tree shows the paths and what blocks each; the purple-team exercise after rollout found that a compromised back-office PC reached only the store system's sign-in page [@zt-handbook-10-6].

```diagram
type: attack-tree
id: fig-store-attack-tree
title: "Reach store applications from a device in the store"
alt: "Attack tree. The goal is to reach the stock application or the order back office from a device in a store. Three alternatives: use a compromised back-office PC, blocked because the gateway admits no session without a decision; use a stolen handheld, which needs both the device and a badge with its PIN, blocked by the 10-hour shift session and badge revocation; or abuse the cache during an outage, which needs both a link failure and a request for a refund or price change, blocked because those functions fail closed."
nodes:
  - {id: goal, label: Reach stock or order back office from a store device}
  - {id: pc, label: Use a compromised back-office PC, parent: goal, feasibility: medium, mitigations: [No session without a decision, Posture in 97% of decisions]}
  - {id: stolen, label: Use a stolen handheld, parent: goal, gate: and}
  - {id: device, label: Hold an enrolled handheld, parent: stolen, feasibility: medium, mitigations: [Device certificate revoked when reported]}
  - {id: badge, label: Hold a badge and its PIN, parent: stolen, feasibility: low, mitigations: [Shift session at most 10 hours, Badge revoked like a password]}
  - {id: cache, label: Abuse the cache in an outage, parent: goal, gate: and}
  - {id: outage, label: Cut or wait for a link failure, parent: cache, feasibility: medium, mitigations: [Gateway pair; cache 4 hours]}
  - {id: money, label: Request a refund or price change, parent: cache, feasibility: low, mitigations: [Refunds and price changes fail closed]}
```

# Variations and Options {#sec-variations_and_options}

- **Distribution centre.** Adds the cache service for all gateways of the site; night shifts make many sessions start at once.
- **Small store.** Still runs a gateway pair: one gateway would make a hardware fault a trading outage.
- **Supplier support.** Suppliers that maintain point-of-sale and monitoring software use named accounts on the gateway, with approval for each session [@zt-handbook-7-6].

# Constraints {#sec-constraints}

- Payment terminals stay in their own segment and are not reached through the gateway.
- No rule may require a signal fresher than its source delivers; the release test enforces it.
- Policy releases on peak trading days need the store operations owner's approval [@zt-handbook-10-6].
- Stores are not changed in the peak trading weeks [@zt-assumptions].

# Conformance {#sec-conformance}

A site conforms when every staff session to a store application passes through the gateway pair, every ABB is realised by a current SBB, and the flat store-network access is retired in the site.

| Check | Evidence |
| :--- | :--- |
| Broad store-network rules removed | Firewall rule export: broad store-network rules down from 46 to 9 [@zt-handbook-10-6] |
| Decisions use posture | Share of decisions with posture, monthly; 97% at the end of rollout |
| Outage behaviour | Site test: sales and stock continue, refunds and price changes refused |
| Logging | Decisions taken during the outage test appear in security operations within an hour of the link returning |
| No standing store administrator | Privileged access report for the site's servers and PCs [@zt-handbook-7-6] |

: Conformance checks {#tbl-conformance}

# Operations {#sec-operations}

A reference architecture that every site runs needs an operating model as much as a design. The network team runs the gateway pairs as one fleet: one configuration from the policy repository's release, patched in the same overnight window as the store network, with the second gateway of each pair taking traffic during the change. The cache service in each distribution centre is patched outside picking waves, which run through the night [@zt-assumptions].

Security operations receives three kinds of signal from the design. **Decisions** arrive from every site's log store; a site whose forwarding falls silent for more than an hour while its link is up raises an alert, because a gateway that stops logging is either broken or tampered with. **Refusals** are watched by resource class: a sudden rise in refused stock sessions across many stores is more likely a bad rule than an attack, and the first person called is the policy owner, not the incident responder. **Cache use** is watched by site: a store that runs on cached decisions for more than two hours has a link problem that the network team must already know about [@zt-assumptions].

The pilot showed why the second signal matters. When a rule required a posture signal fresher than the device-management service delivered, 30 stores lost stock access by mid-morning, and the cache did not help because the new rule invalidated it [@zt-handbook-10-6]. The refusal alert by resource class, the signal-freshness test in the release pipeline and the hourly posture update now stand between a rule and the stores.

# Governance {#sec-governance}

Security architecture owns this reference architecture and the policy repository; the chief information security officer approves changes to it. Rules are proposed by pull request, reviewed by the owner of the resource class and released in stages: one store, one region, the estate. Each release runs the 140 access scenarios and the signal-freshness test, and a release on a peak trading day needs the store operations owner's approval [@zt-handbook-10-6]. The reference is reviewed every six months and after any incident in which a rule refused legitimate trading.

# References {#sec-references}

- *Security Architecture Handbook*, Sections 6.6 [@zt-handbook-6-6], 7.6 [@zt-handbook-7-6] and 10.6 [@zt-handbook-10-6], and Appendix A [@zt-handbook-a-devices].
- NIST SP 800-207, *Zero Trust Architecture* [@zt-nist-800-207].
