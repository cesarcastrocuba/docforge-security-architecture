# Reference Architecture: Zero Trust Access in a Store or Distribution Centre

*What every site must run so that each staff session is decided centrally and trading survives a lost connection*

2025-06-27
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This reference architecture describes how staff in Quillmere's 180 own stores and four distribution centres reach the store system, the stock application, the order back office and store servers under zero trust. In the terms of NIST SP 800-207 it is an enclave-based deployment: a central **policy decision point** decides each new session from identity, device and context signals, and a **policy enforcement point**, an enclave gateway in each site, enforces the decision in front of the site's resources and keeps trading when the site loses its connection [1] [2]. Every site project, network refresh and new store application builds within it.

It covers staff on shared handhelds and back-office PCs, and store support staff who administer store systems. It does not cover:

- **payment terminals**, which the enterprise roadmap already segmented from every other store system [2];
- **office staff**, who reach applications through zero trust network access, which replaced the office VPN in year one [3];
- **customer identity**;
- **the 40 stores acquired with Vantmoor**, whose flat networks are rebuilt on the standard site template, with enclave gateways, by the cardholder data environment programme; they adopt this architecture as part of that template and are not migrated by this programme [4].

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_and_context"></a>

# Problem and Context

Store devices trusted the store network: any device on it could reach the store system, the stock application and the order back office [2]. The attack-path analysis found 2,140 identities with a path to domain administrator rights, most of them through store systems [5]. A compromised back-office PC or a stolen handheld was therefore a way into every system in the store.

Four facts shape the design:

- **Shared devices, no personal ones.** About 1,900 handhelds are shared across shifts, next to about 900 back-office PCs; most staff have no corporate mailbox and no personal corporate device [6] [2].
- **The link can fail for hours.** Store sales tolerate 2 hours with offline tills, so a design that stops when the cloud is unreachable fails the business [2].
- **One identity per person.** The directory consolidation makes the cloud identity provider the only provider for interactive sign-in, with one identity per person from the human resources system [7].
- **Revocation must reach the store.** A leaver, a lost badge or a reported device must lose access within a stated time, including in a store whose link is down [3].

<a id="sec-principles_applied"></a>

# Principles Applied

- **The network location grants nothing.** A device on the store network reaches only what a decision allowed for its session.
- **Decision and enforcement are separate.** One decision point holds the only authoritative policy; gateways enforce it and decide nothing on their own beyond replaying a bounded, recent decision [2].
- **Each resource class declares how it fails.** Sales and stock use cached decisions; refunds, price changes and administration fail closed [8].
- **Every decision is evidence.** Live or cached, it is logged with its inputs and reaches security operations.
- **Policy is code.** Rules are versioned, tested against grant and deny scenarios and released in stages.

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-site-zt) shows one store and the central services it depends on. The handheld carries a device certificate from enrolment; the member of staff signs in at the start of a shift with a badge tap and a PIN. For each new session the gateway pair asks the central decision point, enforces the answer in front of the store applications and records it in its cache. Decisions are kept in the site log store and forwarded to security operations.

<a id="fig-site-zt"></a>

![Store staff sign in to a shared handheld with a badge and a PIN. The handheld opens sessions at the site gateway pair, the policy enforcement point, which asks the central policy decision point for each new session and admits the session to the store applications. The decision point takes identity and session risk from the identity provider, posture from device management and rules from the policy repository. The gateway writes every decision to the site log store, which forwards decisions to security operations.](draft_files/diagram-1.svg)

Figure 1. Container diagram: Zero trust access in one store

A distribution centre has the same blocks, with a cache service shared by all the gateways of the site, because picking waves run through the night and hundreds of devices start sessions within minutes of each other [2].

<a id="sec-resource-classes"></a>

## Resource classes, trust algorithm and failure behaviour

The decision point does not use one algorithm for everything. Each resource class has a trust algorithm, chosen from the three the handbook compares, and a declared behaviour when the decision point cannot be reached [8].

<a id="tbl-resource-classes"></a>**Table 1.** Trust algorithm and failure behaviour per resource class

| Resource class | Trust algorithm | Link down | Revocation target online | Why |
| :--- | :--- | :--- | :--- | :--- |
| Store sales | Criteria-based, singular | Cached decision while valid | 60 minutes | Decisions must be explainable to store managers; sales also continue on offline tills for 2 hours |
| Stock functions | Criteria-based, singular | Cached decision while valid | 60 minutes | Picking and replenishment must continue |
| Order refunds | Criteria-based, singular | Refused | 5 minutes | Money leaves the business; fails closed |
| Price changes | Criteria-based, singular | Refused | 5 minutes | Fraud and pricing errors; fails closed |
| Store server administration | Contextual, with behaviour history | Break-glass only | 5 minutes | High-value administration; elevation is a central decision [5] |

The revocation targets follow the handbook's guidance of 5 minutes for administration and payment and 60 minutes for low-risk tools [3]; the classification of store sales and stock as 60-minute classes is the retailer's own choice [9].

<a id="sec-cache"></a>

## How the cache works

The cache is the part of the design that can go wrong quietly, so its rules are exact.

- **Online, every new session goes to the decision point.** The cache is written, never read, while the decision point answers. A gateway that answers from its cache while online is a defect [2].
- **An entry belongs to one person, one device and one resource class**, and is valid for 4 hours from the decision that created it.
- **Active shift sessions are re-evaluated every hour while online.** The gateway asks the decision point again for each active session, which applies a revocation within the 60-minute target and keeps every entry less than about an hour old [9].
- **When the link fails, the cache is read.** A new session for sales or stock is admitted if a valid entry exists for that person, device and class. Because entries are at most about an hour old when the link fails, staff active before the outage keep working for at least about three hours of it; staff who had not signed in before the outage have no entry and are not admitted to the gateway's applications.
- **When an entry expires during an outage**, the session for that class ends. Store sales continue on offline tills within their 2-hour tolerance; stock functions stop, and the store follows its continuity procedure.
- **Refunds, price changes and administration never use the cache.**

The accepted risk is stated plainly: during an outage, a person revoked after their last re-evaluation keeps sales and stock access until their entry expires, at most 4 hours. They cannot refund, change a price or administer anything. The design accepts this because the alternative, refusing all store access when the link fails, stops trading in exactly the situations the stores fear most.

<a id="sec-shift-sequence"></a>

## A shift, online and offline

[Figure 2](#fig-shift-sequence) follows one member of staff through a shift: a live decision at the first stock session, an hourly re-evaluation, then a link failure in which a new stock session is admitted from the cache and a refund is refused.

<a id="fig-shift-sequence"></a>

![The member of staff taps a badge and enters a PIN on the handheld. The handheld opens a stock session at the gateway with its device certificate. The gateway asks the policy decision point, which allows with posture; the gateway records the decision in its cache and logs it. An hour later the gateway re-evaluates the session with the decision point. Then the store link fails: a new stock session is admitted from the cache, a refund request is refused, and both answers are written to the site log store for forwarding when the link returns.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: A shift on a shared handheld, before and during a link failure

A shared handheld changes hands at every shift. It locks after 5 minutes idle and signs the person out when it is docked; the shift session lasts at most 10 hours, and the next person starts with their own badge and PIN [2] [9].

<a id="sec-signals"></a>

## Signals

The decision point uses the eight signals of the retailer's catalogue [8]. Each has a source, an owner, a freshness target and a defined behaviour when missing, as the chapter's review checklist asks [2].

<a id="tbl-signals"></a>**Table 2.** Signal catalogue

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

The freshness column is the lesson of the pilot: a rule may require a signal only as fresh as its source can deliver. Posture was updated once a day when the first region went live; it is now hourly, and every rule is tested against the freshness of the signals it uses [2].

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 3.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-07 | Data | Decision logging | Every decision live or cached is recorded with its inputs and forwarded to security operations | Security operations |
| ABB-01 | Application | Workforce identity provider | One identity per person from the human resources system; the only provider for interactive sign-in and the source of identity and session-risk signals | Identity team |
| ABB-02 | Application | Shift authentication on shared devices | Staff sign in to a shared device at the start of a shift with a badge they hold and a PIN they know; the session ends at sign-out or docking or after 10 hours | Identity team |
| ABB-04 | Application | Policy decision point | One logical decision service that evaluates the eight signals of the catalogue for each new session and re-evaluates active sessions | Security architecture |
| ABB-06 | Application | Policy as code | Policies versioned in one repository and tested against grant and deny scenarios and against the freshness of the signals they use before each staged release | Security architecture |
| ABB-08 | Application | Privileged access path | Just-in-time elevation for store support against a ticket; approval and a privileged access workstation for the top tier | Identity team |
| ABB-03 | Technology | Device identity and posture | Each managed device carries a certificate from enrolment and reports its posture to one service | End-user computing |
| ABB-05 | Technology | Site policy enforcement point | An enclave gateway in front of a site's resources; enforces decisions and holds a bounded cache of decisions for use only when the decision point cannot be reached | Network team |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

The handbook leaves products open, and so does this document: each solution building block names a kind of product, not a vendor [9]. The retired flat store network is listed so that a site's conformance can be checked against what it replaces.

<a id="tbl-reference-sbbs"></a>**Table 4.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Cloud workforce identity provider | ABB-01 | OpenID Connect 1.0; SAML 2.0 | Current | Identity team |
| SBB-02 | Badge reader and PIN on the handheld | ABB-02 | — | Current | Identity team |
| SBB-03 | Device management with certificate enrolment | ABB-03 | X.509; RFC 7030 | Current | End-user computing |
| SBB-04 | Central policy decision service | ABB-04 | NIST SP 800-207 | Current | Security architecture |
| SBB-05 | Enclave gateway pair per site | ABB-05 | NIST SP 800-207 | Current | Network team |
| SBB-06 | Distribution centre cache service | ABB-05 | — | Current | Network team |
| SBB-07 | Policy repository and release pipeline | ABB-06 | — | Current | Security architecture |
| SBB-08 | Site log store and forwarder | ABB-07 | — | Current | Security operations |
| SBB-09 | Privileged access platform | ABB-08 | — | Current | Identity team |
| SBB-10 | Flat store network access | — | — | Retired | Network team |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 5.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-07 | Decision logging | Data | SBB-08 | Current |
| ABB-01 | Workforce identity provider | Application | SBB-01 | Current |
| ABB-02 | Shift authentication on shared devices | Application | SBB-02 | Current |
| ABB-04 | Policy decision point | Application | SBB-04 | Current |
| ABB-06 | Policy as code | Application | SBB-07 | Current |
| ABB-08 | Privileged access path | Application | SBB-09 | Current |
| ABB-03 | Device identity and posture | Technology | SBB-03 | Current |
| ABB-05 | Site policy enforcement point | Technology | SBB-05, SBB-06 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-key-decisions"></a>**Table 6.** Key decisions

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| ADR 0001: an enclave gateway per site with central decisions and a local cache | Store network as the trust zone with MFA at the back-office login; a central identity-aware proxy only | More components to run; cached decisions must expire safely; up to 4 hours of residual access for a person revoked during an outage [2] |
| Cache read only when the decision point is unreachable; hourly re-evaluation online | Cache read for every session in a shift | One central call per session; revocation reaches the store within the online target |
| Badge tap and PIN on shared handhelds, with the device certificate | Personal devices; password per application | Not phishing-resistant; accepted for store functions only, never for administration |
| One decision point for stores and offices | A separate store policy engine | Office and store rules share one repository and one release process [8] |
| Just-in-time elevation for store support against a ticket | Standing administrative rights; approval for every elevation | Depends on the privileged access platform being available [5] |

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 7.** Quality attributes

| Attribute | Target | Mechanism | Evidence |
| :--- | :--- | :--- | :--- |
| Shift sign-in time | Under 10 seconds, the store operations limit | Badge and PIN; one decision per session | Measured at about 6 seconds after rollout [2] |
| Trading continuity | Staff active before an outage keep sales and stock for at least about 3 hours | Hourly re-evaluation; 4-hour entries; gateway pair | Four-hour outage test per region; cache-expiry test in the laboratory |
| Decision point availability | 99.95% a month; a region failure invisible to stores | Two cloud regions; gateways treat an unreachable decision point as a link failure | Monthly availability report; region failover test each quarter [9] |
| Revocation | 5 minutes for money and administration, 60 minutes for sales and stock, online | Events from the identity provider; hourly re-evaluation | Revocation test per release: how long a revoked session survives [3] |
| Containment | A compromised device reaches only the store system's sign-in page | No network trust; gateway in front of every store application | Purple-team exercise [2] |
| Accountability | Every session tied to a named person and a known device | Certificates; one identity per person | 100% of store sessions [2] |
| Detection | Every decision reaches security operations | Site log store and forwarder | Alert when a site's forwarding is silent for an hour while its link is up |

<a id="sec-threats-answered"></a>

# Threats the Design Answers

The design was tested against one attacker goal: reach the stock application or the order back office from inside a store. [Figure 3](#fig-store-attack-tree) shows the four ways in and what blocks each. The purple-team exercise after rollout found that a simulated compromised back-office PC reached only the store system's sign-in page [2].

<a id="fig-store-attack-tree"></a>

![Attack tree. The goal is to reach the stock application or the order back office from inside a store. Four alternatives. Ride a legitimate staff session from a compromised back-office PC, blocked by posture in each decision, endpoint detection and session end on a posture change. Use a stolen handheld, which needs both the enrolled device and a badge with its PIN. Use a revoked identity during an outage, which needs both a link failure and a revocation after the last re-evaluation; only sales and stock are reachable, for at most 4 hours. Take over the site gateway, blocked by administration only through the privileged access path and signed policy bundles.](draft_files/diagram-3.svg)

Figure 3. Attack tree diagram: Reach store applications from inside a store

The gateway itself is a high-value target: it holds the cache and sits in front of every store application. It is administered only through the privileged access path, accepts only policy bundles signed by the release pipeline, and forwards its own administration events with its decisions [5] [9].

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Distribution centre.** Adds the shared cache service; night shifts make hundreds of sessions start at once.
- **Small store.** Still runs a gateway pair: one gateway would make a hardware fault a trading outage.
- **Supplier support.** Suppliers that maintain point-of-sale and monitoring software use named accounts on the gateway, with approval for each session [5].
- **Acquired stores.** Receive the gateway pair as part of the standard site template, with network access control using device certificates [4].

<a id="sec-constraints"></a>

# Constraints

- Payment terminals stay in their own segment and are not reached through the gateway.
- No rule may require a signal fresher than its source delivers; the release test enforces it.
- Policy releases on peak trading days need the store operations owner's approval [2].
- Stores are not changed in the peak trading weeks [9].

<a id="sec-conformance"></a>

# Conformance

A site conforms when it passes every check below. The thresholds are per site; the estate-wide figures (broad rules from 46 to 9, posture in 97% of decisions) are the sum of conforming sites, not the test of one [2].

<a id="tbl-conformance"></a>**Table 8.** Conformance checks per site

| Check | Threshold for one site | Evidence |
| :--- | :--- | :--- |
| No staff access outside the gateway | Zero firewall rules granting staff devices access to store applications | Firewall rule export for the site |
| Decisions use posture | Posture present in at least 95% of the site's decisions in the month | Decision log, by site |
| Cache used only offline | No cached decision while the site's link and the decision point were up | Decision log against link monitoring |
| Outage behaviour | Sales and stock continue; refunds, price changes and administration refused | Site outage test at go-live |
| Logging | Decisions taken during the outage test reach security operations within an hour of the link returning | Security operations platform |
| No standing store administrator | No permanent administrative rights on the site's servers and PCs | Privileged access report [5] |

<a id="sec-operations"></a>

# Operations

The network team runs the gateway pairs as one fleet: one configuration from the policy repository's release, patched in the overnight network window, with the second gateway of each pair taking traffic during the change. The cache service in each distribution centre is patched outside picking waves [9].

Security operations receives three kinds of signal from the design:

- **Decisions**, from every site's log store. A site whose forwarding falls silent for more than an hour while its link is up raises an alert, because a gateway that stops logging is either broken or tampered with.
- **Refusals by resource class.** A sudden rise in refused stock sessions across many stores is more likely a bad rule than an attack; the first person called is the policy owner, not the incident responder.
- **Cache use by site.** A store that runs on cached decisions for more than an hour has a link problem that the network team should already know about.

The pilot showed why the second signal matters. When a rule required a posture signal fresher than the device-management service delivered, handhelds were refused stock access from opening, and by mid-morning every handheld in 30 stores was refused; the cache did not help because the new rule invalidated it [2]. The refusal alert, the signal-freshness test and the hourly posture update now stand between a rule and the stores.

<a id="sec-governance"></a>

# Governance

Security architecture owns this reference architecture and the policy repository; the chief information security officer approves changes to it. Rules are proposed by pull request, reviewed by the owner of the resource class and released in stages: audit mode, one store, one region, the estate [8]. Each release runs the 140 access scenarios, the signal-freshness test and the revocation test, and a release on a peak trading day needs the store operations owner's approval [2]. The reference is reviewed every six months and after any incident in which a rule refused legitimate trading.

<a id="sec-references"></a>

# References

- *Security Architecture Handbook*, Sections 6.6 [7], 7.6 [5], 10.1 [8], 10.4 [3], 10.6 [2] and 11.6 [4], and Appendix A.6 [6].
- NIST SP 800-207, *Zero Trust Architecture* [1].

# References

1. National Institute of Standards and Technology (2020). *NIST SP 800-207: Zero Trust Architecture*. https://doi.org/10.6028/NIST.SP.800-207
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 10.6: Zero trust access for store and warehouse staff*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch10-zero-trust-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 10.4: Zero trust network access, SSE and SASE*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch10-zero-trust-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch11-network-security-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.6: Removing standing privilege from store systems*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch07-authorization-and-access-governance.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Appendix A.6: Canonical security facts (devices)*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/appendices/appendix-a-worked-security-cases.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 6.6: Consolidating three workforce directories*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch06-identity-architecture.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 10.1: Logical components and policy decisions*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch10-zero-trust-architecture.qmd
9. DocForge security architecture examples (2026). *Store zero trust case: illustrative assumptions (cases/store-zero-trust/assumptions.yaml)*.
