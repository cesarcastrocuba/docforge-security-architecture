---
title: "Enforce staff access in each site with an enclave gateway that caches central decisions"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2025-02-14"
decision_makers:
  - "Chief information security officer"
  - "Security design authority"
consulted:
  - "Store operations owner"
  - "Network team"
  - "Identity team"
  - "End-user computing"
informed:
  - "Store and distribution centre managers"
  - "Security operations"
  - "Store support"
tags:
  - "zero-trust"
  - "stores"
  - "access"
language: "en"
---

# Context and Problem Statement {#sec-context}

Store and warehouse staff use shared handhelds and back-office PCs that trust the store network: any device on it reaches the store system, the stock application and the order back office [@zt-handbook-10-6]. Most of the 2,140 identities with a path to domain administrator rights run through store systems [@zt-handbook-7-6]. Payment terminals are already segmented; staff access in the 180 stores and the distribution centres is next. Where should access decisions be taken and enforced so that every session is tied to a named person on a known device, without slowing a till queue or a picking wave when a store loses its connection for hours?

The forces:

- **Trading.** Store sales tolerate 2 hours with offline tills; a store link can fail for longer [@zt-handbook-10-6].
- **Shared devices.** Handhelds are shared across shifts, and most staff have no corporate mailbox or personal corporate device.
- **Sign-in time.** Store operations set 10 seconds as the limit for a shift sign-in.
- **One policy.** Offices already decide access through an identity-aware proxy; two policy sources would drift.

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

In order of weight:

- A compromised device on the store network reaches nothing it was not granted.
- Sales and stock keep running through a lost connection; money-moving functions never run on stale trust.
- One authoritative source of policy, separate from enforcement [@zt-handbook-10-6].
- Shift sign-in under 10 seconds.
- Components the network and store support teams can run in 184 sites.

# Considered Options {#sec-considered_options}

- Keep the store network as the trust zone and add MFA at the back-office login
- A central identity-aware proxy only
- An enclave gateway per site with central decisions and a local cache

# Decision Outcome {#sec-decision_outcome}

Chosen option: "An enclave gateway per site with central decisions and a local cache", because it is the only option that both removes network trust and keeps stores trading when the link fails [@zt-handbook-10-6].

Each site gets a gateway pair in front of its store applications. The gateway asks the central policy decision service for each new session and caches the decision and the device's posture for 4 hours. When the link fails, it admits known staff on known devices to sales and stock functions from the cache and refuses order refunds and price changes. Every decision, live or cached, is logged in the site and forwarded when the link returns. Handhelds receive a device certificate at enrolment; staff sign in for a shift with a badge tap and a PIN, and the shift session lasts at most 10 hours.

## Consequences {#sec-consequences}

- Good, because a device on the store network no longer reaches the store applications without a session decision.
- Good, because stores keep selling and counting stock through a 4-hour outage.
- Good, because stores and offices share one decision service and one policy repository.
- Bad, because the retailer runs two gateways in every site and a cache service in each distribution centre [@zt-handbook-10-6].
- Bad, because cached decisions must expire safely, and a rule change can invalidate the cache for every device at once.
- Neutral, because the badge becomes a credential, revoked like a password when lost.

The cost is mostly hardware and operation: 184 gateway pairs, four cache services, and a policy repository that now carries store rules beside office rules. The decision moves effort from the network team's rule sets, which fall from 46 broad rules to 9, to the security architecture team's policy releases, which must be tested and staged [@zt-handbook-10-6].

## Confirmation {#sec-confirmation}

| Evidence | When | Expected |
| :--- | :--- | :--- |
| Store sessions tied to a named person and a known device | Monthly | 100% |
| Broad store-network rules | At each wave's close | From 46 to 9 at the end of rollout |
| Decisions taken with device posture | Monthly | 97% |
| Shift sign-in time | Per pilot store, then monthly | Under 10 seconds |
| Outage test | Each site before go-live | Sales and stock continue; refunds and price changes refused |
| Purple-team exercise | Yearly | A compromised back-office PC reaches only the store system's sign-in page |

: Confirmation evidence {#tbl-confirmation}

The figures in the expected column are the outcomes the handbook reports after rollout [@zt-handbook-10-6]. Review trigger: an outage longer than the cache lifetime in a site, or a rule that refuses legitimate trading.

## Failure behaviour decided here {#sec-failure-behaviour}

The decision fixes how each resource class behaves when the store link fails, so that no later design reopens it:

| Resource class | Link down | Reason |
| :--- | :--- | :--- |
| Store sales | Cached decision, up to 4 hours | Sales tolerate 2 hours on offline tills; the cache outlasts most outages |
| Stock functions | Cached decision, up to 4 hours | Picking and replenishment continue |
| Order refunds, price changes | Refused | Money and prices never move on stale trust |

: Failure behaviour per resource class {#tbl-failure-behaviour}

# Pros and Cons of the Options {#sec-pros_and_cons}

## Keep the store network as the trust zone and add MFA at the back-office login

- Good, because it is the cheapest and changes nothing in the stores' network.
- Bad, because any compromised device on the store network still reaches every store system [@zt-handbook-10-6].
- Bad, because MFA at one login does nothing for the stock application and the handhelds.

## A central identity-aware proxy only

Every request goes to a cloud proxy that decides and enforces, as for office staff.

- Good, because it reuses the office design and runs no component in stores.
- Bad, because store operations stop when the connection fails [@zt-handbook-10-6].
- Bad, because every scan on a handheld crosses the store link, which adds latency to picking.

## An enclave gateway per site with central decisions and a local cache

- Good, because decisions stay central while enforcement is local and survives an outage.
- Good, because each resource class can declare its own failure behaviour.
- Bad, because there are more components to run, and cached decisions must expire safely [@zt-handbook-10-6].

# More Information {#sec-more_information}

The reference architecture describes the building blocks this decision introduces; the migration plan takes the sites to it in waves. In the first pilot region a Saturday rule that required a fresh posture signal for stock functions invalidated the cache, and 30 stores lost stock access for 40 minutes; the decision stands, and the release process gained a signal-freshness test, hourly posture and peak-day approval [@zt-handbook-10-6].
