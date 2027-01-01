# Enforce staff access in each site with an enclave gateway that caches central decisions

2025-02-14
<a id="sec-context"></a>

# Context and Problem Statement

Store and warehouse staff use shared handhelds, tills and back-office PCs that trust the store network: any device on it reaches the store system, the stock application and the order back office [1]. Most of the 2,140 identities with a path to domain administrator rights run through store systems [2]. Payment terminals are already segmented; staff access in the 180 own stores and four distribution centres is next. The 40 acquired stores are being rebuilt on the standard site template since January, and that template already contains a gateway pair that filters traffic between store segments [3] [4]. This decision settles whether the same pair, in every site, also decides staff sessions.

Where should access decisions be taken and enforced so that every staff session is tied to a named person on a known device, without slowing a till queue or a picking wave when a store loses its connection for hours?

The forces:

- **Trading.** Store sales tolerate 2 hours with offline tills; a store link can fail for longer [1].
- **Shared devices.** Handhelds and tills are shared across shifts, and most staff have no corporate mailbox or personal corporate device.
- **Sign-in time.** Store operations set 10 seconds as the limit for a shift sign-in.
- **One policy.** Offices already decide access through zero trust network access; two policy sources would drift [5].
- **Revocation.** A leaver or a lost device must lose access within a stated time, also in a store [6].

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

- A compromised device on the store network reaches nothing it was not granted.
- Sales and stock keep running through a lost connection; money-moving functions never run on stale trust.
- One authoritative source of policy, separate from enforcement, in the sense of NIST SP 800-207 [7].
- Revocation reaches a store within the targets of its resource class.
- Shift sign-in under 10 seconds.
- Components the network and store support teams can run in every site.

<a id="sec-considered_options"></a>

# Considered Options

- Keep the store network as the trust zone and add MFA at the back-office login
- A central identity-aware proxy only
- An enclave gateway per site with central decisions and a local cache

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "An enclave gateway per site with central decisions and a local cache", because it is the only option that both removes network trust and keeps stores trading when the link fails [1].

Each site gets a gateway pair, a policy enforcement point in front of its store applications. In the acquired stores the pair is already part of the template; staff session enforcement is switched on there once the pilot region has been accepted [4]. While the central policy decision point can be reached, the gateway asks it for every new session and re-evaluates active sessions every hour; it records each decision in a cache whose entries are valid for 4 hours. Only when the decision point cannot be reached does the gateway read the cache: it admits known staff on known devices to sales and stock functions with a valid entry, and refuses order refunds, price changes and administration. Every decision, live or cached, is logged in the site and forwarded when the link returns. Handhelds, PCs and tills receive a device certificate at enrolment; staff sign in for a shift with a badge tap and a PIN, and the shift session lasts at most 10 hours [1]. During an outage the device checks the PIN of the person already signed in on it, so an idle lock does not end a shift; nobody else can start one there. The exception is the till, whose own offline mode sells for up to 2 hours to any cashier on the store's signed roster. The hourly re-evaluation, and the rule that the cache is read only while the decision point is unreachable, are this decision's own refinements of the handbook design [4].

<a id="sec-consequences"></a>

## Consequences

- Good, because a device on the store network no longer reaches the store applications without a session decision.
- Good, because staff active before an outage keep selling and counting stock for at least about three hours of it.
- Good, because each resource class declares its own failure behaviour, so money never moves on stale trust.
- Bad, because a person revoked during an outage keeps sales and stock access until their cache entry expires, at most 4 hours. This is the central security cost of the option, accepted because refusing all access when the link fails would stop trading.
- Bad, because the gateway becomes a high-value target: it holds the cache and sits in front of every store application. It is administered only through the privileged access path and accepts only signed policy bundles.
- Bad, because the central decision point becomes a dependency of every new session in every site; it runs in two regions, with an availability target of 99.95% a month, and an unreachable decision point is treated as a link failure [4].
- Bad, because the retailer runs two gateways in every site and a cache service in each distribution centre [1].
- Neutral, because the badge becomes a credential, revoked like a password when lost; badge and PIN are not phishing-resistant and are accepted for store functions only.

The effort moves from the network team's rule sets, which should fall from 46 broad rules to a handful, to the security architecture team's policy releases, which must be tested and staged.

<a id="sec-failure-behaviour"></a>

## Failure behaviour decided here

<a id="tbl-failure-behaviour"></a>**Table 1.** Failure behaviour per resource class

| Resource class | Decision point unreachable | Reason |
| :--- | :--- | :--- |
| Store sales | Valid cache entry admits; at expiry, offline tills | Sales tolerate 2 hours on offline tills |
| Stock functions | Valid cache entry admits; at expiry, refused | Picking and replenishment continue for most outages |
| Order refunds, price changes | Refused | Money and prices never move on stale trust |
| Store server administration | Break-glass only | Elevation is a central decision [2] |

<a id="sec-confirmation"></a>

## Confirmation

The targets below were set when the decision was taken; the pilot and the rollout report against them.

<a id="tbl-confirmation"></a>**Table 2.** Confirmation evidence

| Evidence | When | Target |
| :--- | :--- | :--- |
| Staff sessions in stores tied to a named person and a known device; self-checkouts counted apart | Monthly | 100% |
| Broad store-network rules | At each wave's close | Ten or fewer at the end of rollout, from 46 |
| Decisions taken with device posture | Monthly | 95% or more |
| Shift sign-in time | Per pilot store, then monthly | Under 10 seconds |
| Outage test | Each site before go-live; a 4-hour test per region | Sales and stock continue; refunds, price changes and administration refused |
| Revocation test | Each release | Revoked sessions end within 5 minutes for money and administration, 60 minutes for sales and stock |
| Purple-team exercise | Yearly | A compromised back-office PC reaches only the store system's sign-in page |

The targets are the decision makers' choices [4]. Review trigger: an outage longer than the cache lifetime in a site, a rule that refuses legitimate trading, or a gateway compromise.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Keep the store network as the trust zone and add MFA at the back-office login

- Good, because it changes nothing in the stores' network and adds one control.
- Bad, because any compromised device on the store network still reaches every store system [1].
- Bad, because MFA at one login does nothing for the stock application and the handhelds.

## A central identity-aware proxy only

Every request goes to a cloud proxy that decides and enforces, as for office staff.

- Good, because it reuses the office design and runs no component in stores.
- Good, because revocation is immediate: there is no cache to outlive it.
- Bad, because store operations stop when the connection fails [1].
- Bad, because every scan on a handheld crosses the store link, which adds latency to picking.

## An enclave gateway per site with central decisions and a local cache

- Good, because decisions stay central while enforcement is local and survives an outage.
- Good, because each resource class can declare its own failure behaviour.
- Bad, because there are more components to run, cached decisions must expire safely, and revocation can lag during an outage [1].

<a id="sec-more_information"></a>

# More Information

The reference architecture describes the building blocks this decision introduces and the exact rules of the cache; the migration plan takes the sites to it in waves.

**Amendment, 2025-06-27.** In the first pilot region a Saturday rule that required a fresh posture signal for stock functions was released. Handheld posture was updated only once a day, so handhelds were refused stock access from opening, and by mid-morning every handheld in 30 stores was refused. The cache could not help: the decision point was reachable, so the gateways followed its refusals, and the new rule had invalidated the cached entries as well. The rule was rolled back within 40 minutes of the incident being declared [1]. The one-store stage announced to the steering group in February did not exist in the pipeline, so the first stage was 30 stores. The decision stands. The release process gained a signal-freshness test, an audit stage before enforcement and a one-store stage the pipeline cannot skip, posture moved to hourly, and releases on peak trading days need the store operations owner's approval.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 10.6: Zero trust access for store and warehouse staff*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch10-zero-trust-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 7.6: Removing standing privilege from store systems*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch07-authorization-and-access-governance.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 11.6: Segmenting the cardholder data environment*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch11-network-security-architecture.qmd
4. DocForge security architecture examples (2026). *Store zero trust case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/store-zero-trust/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 10.1: Logical components and policy decisions*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch10-zero-trust-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 10.4: Zero trust network access, SSE and SASE*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.1/manuscript/chapters/ch10-zero-trust-architecture.qmd
7. National Institute of Standards and Technology (2020). *NIST SP 800-207: Zero Trust Architecture*. https://doi.org/10.6028/NIST.SP.800-207
