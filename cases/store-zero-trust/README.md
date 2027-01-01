# Zero trust access for store and warehouse staff

This is the brief the security architecture team works from. Facts marked
*(handbook 10.6)* or similar come from the section of the *Security Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed
in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is the omnichannel retailer of the architecture trilogy's
cases: about 180 own stores, 40 more from the acquisition of a regional competitor,
four distribution centres, a web shop, an app and a marketplace channel *(handbook
Appendix A.1)*. The acquisition brought a third workforce directory *(handbook 6.6)*;
the acquired chain is called Vantmoor Stores here, and the timing is illustrative
*(assumed)*.

Store and warehouse staff do not work like office staff. Most have no corporate
mailbox and no personal corporate device. Across the 220 stores and the distribution
centres they share about 2,900 handheld scanners across shifts and use about 900 store
back-office PCs *(handbook 10.6, Chapter 10)*. Cashiers share about 1,300 tills and
self-checkouts across the 220 stores, about 1,050 of them in the 180 own stores *(assumed)*.

## 2. Business context and drivers

- **The store network is a trust zone.** Any device on a store network can reach the
  store system, the stock application and the order back office *(handbook 10.6)*.
- **Attack paths run through stores.** The attack-path analysis found 2,140 identities
  with a path to domain administrator rights, most of them through store systems
  *(handbook 7.6)*.
- **Payment terminals are already segmented.** The enterprise roadmap segmented the
  terminals from every other store system; staff access is the next step
  *(handbook 10.6)*. A store firewall holds that segment until the site gateways
  arrive *(assumed)*.
- **Trading cannot wait.** Store sales tolerate 2 hours with offline tills, and a
  store connection can fail for hours *(handbook 10.6)*.

## 3. Current state

| Area | Today |
| --- | --- |
| Directories | Three workforce directories, two identity providers, 11 trust and synchronization relationships, two of them two-way forest trusts *(handbook 6.6)* |
| Identities | About 16,500 workforce identities for about 13,800 people *(handbook 6.6)* |
| Store devices | Shared handhelds, back-office PCs *(handbook 10.6)* and tills *(assumed)* that trust the store network |
| Privilege | Store managers are local administrators; 46 store support staff hold permanent administrative rights; 1,180 standing privileged role assignments *(handbook 7.6)* |
| Store network | 46 broad store-network rules *(handbook 10.6)* |
| Device posture | Not used in store access decisions *(handbook 10.6)* |

## 4. The problem

A compromised back-office PC or a stolen handheld reaches every store system,
because the network decides who is trusted. The chief information security
officer asks: *how can each staff session be tied to a named person on a known
device, decided centrally, without stopping a till queue or a picking wave when the
store loses its connection?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Named sessions | Staff sessions in stores tied to a named person and a known device; self-checkout sessions, tied to a device only, are counted apart | 100% |
| Smaller trust zones | Broad store-network rules | from 46 to ten or fewer |
| Decisions use posture | Store access decisions taken with device posture | 95% or more |
| Revocation | Revoked sessions end, online | 5 minutes for money and administration, 60 minutes for sales and stock *(handbook 10.4)* |
| No slower shifts | Shift sign-in time | under 10 seconds, the store operations limit *(handbook 10.6)* |
| Fewer attack paths (dependency) | Identities with a path to domain administrator | below 50, delivered by the privileged access programme *(handbook 7.6)* |

The baselines come from the handbook *(handbook 10.6)*; the targets are the
programme's own *(assumed)*.

## 6. Scope

In scope: staff access in the 180 stores and the four distribution centres to the
store system, the stock application, the order back office and store servers; the
site enforcement gateways; the central policy decision service; the device and
identity signals they use.

Out of scope: payment terminals (already segmented), customer identity, office
staff, who moved from the VPN to zero trust network access in year one *(handbook
10.4)*, and the 40 acquired stores, which receive the same gateways when their flat
networks are rebuilt on the standard site template *(handbook 11.6)*.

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
| Reference architecture | Requirements 1, 2 and 4: the decision service, the site gateways, the signals and the logging path |
| ADR 0001 | Requirement 3: why an enforcement gateway per site with cached decisions |
| Migration plan | The waves, the pilot and the rollback |
| Presentation | The decision and its measures for the steering group |

## Trade-offs accepted

The design runs more components than a central proxy: a gateway pair in every site
and a cache service in each distribution centre *(handbook 10.6)*. Cached decisions
must expire safely: entries last 4 hours, are read only when the decision point
cannot be reached, and are never used for refunds, price changes or administration.
A person revoked during an outage can keep sales and stock access until their entry
expires; the architects accept that rather than stop trading.

## What happened

The rollout met its measures: every store session became named, broad rules fell
from 46 to 9, posture was used in 97% of decisions and shift sign-in took about 6
seconds *(handbook 10.6)*. In the first pilot region a Saturday policy release required
a fresh posture signal that the device-management service updated only once a day;
handhelds were refused stock access from opening, every handheld in 30 stores by
mid-morning, and the rule was rolled back within 40 minutes of the incident
*(handbook 10.6)*. The proposal had promised releases to one store first; the pipeline
could not do it, and nobody had said so *(assumed)*.

The September 2025 re-baseline cut wave 3 to the 32 stores that could finish before the
peak freeze, and the last broad rules went in June 2026 *(assumed)*. The purple-team
exercise that followed reached only the store system's sign-in page *(handbook 10.6)*.
Its success created a new dependency that nobody owned at first: once every store asks
one central service for its decisions, that service belongs in the
cyber recovery plan.

## Principles the design is reviewed against

- Never trust the network location; decide per session from signals.
- Fail closed where money moves, use the cache where trading must continue.
- One source of policy, released as tested code.

## Provenance

The figures come from Sections 6.6, 7.6, 10.1, 10.4, 10.6 and 11.6 and Appendix A
of the *Security Architecture Handbook* v1.14.1. The documents are dated in 2025, when
the work happens in the story; the handbook they cite was published later, so its
citations carry the release date. The reference architecture's current version is dated
July 2026, after the rollout, and is the only document here that reports results. The architecture trilogy's enterprise is reused, not copied: see the
[enterprise architecture cases](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/).

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Detection and incident response cases*: [Data theft at a distribution centre](https://cesarcastrocuba.github.io/docforge-detection-response/site/distribution-centre-theft/index.html)
- *Enterprise cloud strategy cases*: [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html)
- *Cloud and network architecture cases*: [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html)
- *Infrastructure engineering cases*: [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html)
- *Infrastructure engineering cases*: [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html)

## Documents

- [Enforce staff access in each site with an enclave gateway that caches central decisions](adr/0001-enclave-gateway-per-site/draft.md)
- [Every store session named, every store still trading](deck/draft.md)
- [Migration Plan: Zero Trust Access in Stores and Distribution Centres](migration-plan/draft.md)
- [Reference Architecture: Zero Trust Access in a Store or Distribution Centre](reference-arch/draft.md)

Source: [Security Architecture Handbook (release v1.14.1)](https://cesarcastrocuba.github.io/handbook-security-architecture/manuscript/chapters/ch10-zero-trust-architecture.html), section 10.6.
