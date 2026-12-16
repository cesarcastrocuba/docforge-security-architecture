---
title: Zero trust access for store and warehouse staff
summary: The retailer replaces store-network trust with per-session decisions for staff on shared handhelds and back-office PCs, using an enforcement gateway in each site that keeps trading through a lost connection, after consolidating its directories and removing standing privilege.
source:
  title: Security Architecture Handbook (release v1.0.0)
  url: https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.0.0/manuscript/chapters/ch10-zero-trust-architecture.qmd
  section: "10.6"
---
# Zero trust access for store and warehouse staff

This is the brief the security architecture team works from. Facts marked
*(handbook 10.6)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is the omnichannel retailer of the architecture trilogy's
cases: about 180 stores, four distribution centres, a web shop, an app and a
marketplace channel *(handbook 10.6, 18.1, 23.6)*. It acquired Vantmoor Stores, and with it
a third workforce directory, about a year before this work starts *(handbook 6.6)*.

Store and warehouse staff do not work like office staff. Most have no corporate
mailbox and no personal corporate device. They share about 1,900 handheld scanners
across shifts and use about 900 store back-office PCs *(handbook 10.6, Chapter 10)*.

## 2. Business context and drivers

- **The store network is a trust zone.** Any device on a store network can reach the
  store system, the stock application and the order back office *(handbook 10.6)*.
- **Attack paths run through stores.** The attack-path analysis found 2,140 identities
  with a path to domain administrator rights, most of them through store systems
  *(handbook 7.6)*.
- **Payment terminals are already segmented.** The enterprise roadmap segmented the
  terminals from every other store system; staff access is the next step
  *(handbook 10.6)*.
- **Trading cannot wait.** Store sales tolerate 2 hours with offline tills, and a
  store connection can fail for hours *(handbook 10.6)*.

## 3. Current state

| Area | Today |
| --- | --- |
| Directories | Three workforce directories, two identity providers, 11 trust and synchronization relationships, two of them two-way forest trusts *(handbook 6.6)* |
| Identities | About 16,500 workforce identities for about 13,800 people *(handbook 6.6)* |
| Store devices | Shared handhelds and back-office PCs that trust the store network *(handbook 10.6)* |
| Privilege | Store managers are local administrators; 46 store support staff hold permanent administrative rights; 1,180 standing privileged role assignments *(handbook 7.6)* |
| Store network | 46 broad store-network rules *(handbook 10.6)* |
| Device posture | Not used in store access decisions *(handbook 10.6)* |

## 4. The problem

A compromised back-office PC or a stolen handheld reaches every store system,
because the network decides who is trusted. The chief information security
officer's question: *how can each staff session be tied to a named person on a known
device, decided centrally, without stopping a till queue or a picking wave when the
store loses its connection?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Named sessions | Store sessions tied to a named person and a known device | 100% *(handbook 10.6)* |
| Smaller trust zones | Broad store-network rules | 46 to 9 *(handbook 10.6)* |
| Decisions use posture | Store access decisions taken with device posture | 97% *(handbook 10.6)* |
| No slower shifts | Shift sign-in time | under 10 seconds, the store operations limit *(handbook 10.6)* |
| Fewer attack paths | Identities with a path to domain administrator | below 50 *(handbook 7.6)* |

## 6. Scope

In scope: staff access in the 180 stores and the four distribution centres to the
store system, the stock application, the order back office and store servers; the
site enforcement gateways; the central policy decision service; the device and
identity signals they use.

Out of scope: payment terminals (already segmented), customer identity, office
staff access through the identity-aware proxy that replaced the office VPN
*(handbook Chapter 10)*.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Chief information security officer | Sponsor; owns the protect surfaces and the policy |
| Store operations owner | Trading continuity; approves policy releases on peak days *(handbook 10.6)* |
| Identity team | One workforce identity per person, badge and PIN sign-in |
| Network team | Site gateways, segmentation, the store links |
| Store support | Elevation through the privileged access path *(handbook 7.6)* |
| Security operations | Every decision logged and forwarded *(handbook 10.6)* |

## 8. Requirements

1. Separate the policy decision from its enforcement, with one authoritative source
   of policy *(handbook 10.6, review checklist)*.
2. Decide each new staff session from identity, device and context signals; each
   signal has an owner, a freshness target and a defined behaviour when missing.
3. Keep store sales and stock running through a lost connection; refunds and price
   changes fail closed *(handbook 10.6)*.
4. Log every decision, live or cached, and forward it to security operations.
5. Release policy as code, tested against grant and deny scenarios before each
   release.

## 9. Constraints

- Shared handhelds and no personal corporate devices for most staff.
- Shift sign-in under 10 seconds *(handbook 10.6)*.
- The directory consolidation and the removal of standing privilege run in parallel
  *(handbook 6.6, 7.6)*.
- The rollout cannot touch stores during peak trading weeks *(assumed)*.

## 10. Assumptions and open questions

The rollout calendar, the order of the pilot regions and the gateway sizing are
illustrative; `assumptions.yaml` lists them. Open question: how far can the cache
lifetime grow for distribution centres, whose picking waves run through the night?

## 11. What is asked of the architects

1. A **reference architecture** for staff access in a site: the building blocks, how
   they connect and what each site must have.
2. An **architecture decision record** for the enforcement model in sites.
3. A **migration plan** that takes stores and distribution centres to the new model
   in waves.
4. A **presentation** for the security and store operations steering group.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| [Reference architecture](reference-arch/draft.md) | Requirements 1, 2 and 4: the decision service, the site gateways, the signals and the logging path |
| [ADR 0001](adr/0001-enclave-gateway-per-site/draft.md) | Requirement 3: why an enforcement gateway per site with cached decisions |
| [Migration plan](migration-plan/draft.md) | The waves, the pilot and the rollback |
| [Presentation](deck/draft.md) | The decision and its measures for the steering group |

## Trade-offs accepted

The design runs more components than a central proxy: a gateway pair in every site
and a cache service in each distribution centre *(handbook 10.6)*. Cached decisions
must expire safely, so the cache lasts 4 hours and refunds and price changes never
use it.

## What happened

The rollout met its measures: every store session became named, broad rules fell
from 46 to 9 and shift sign-in took about 6 seconds. In the first pilot region a
Saturday policy release required a fresh posture signal that the device-management
service updated only once a day; 30 stores lost stock access until the rule was
rolled back 40 minutes later *(handbook 10.6)*.

## Principles the design is reviewed against

- Never trust the network location; decide per session from signals.
- Fail closed where money moves, use the cache where trading must continue.
- One source of policy, released as tested code.

## Provenance

The figures come from Sections 6.6, 7.6 and 10.6 of the *Security Architecture
Handbook* v1.0.0. The architecture trilogy's enterprise is reused, not copied: see the
[enterprise architecture cases](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/).
