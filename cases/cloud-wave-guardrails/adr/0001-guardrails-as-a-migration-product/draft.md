# Secure the second migration wave with guardrails as a migration product

2026-02-07
<a id="sec-context"></a>

# Context and Problem Statement

The first wave of the data centre exit moved seven applications; its second wave moves 31: test and development systems, internal applications such as the pricing engine, and the first SaaS cut-overs; customer-facing services, store replenishment and the ERP follow in later waves [1] [2]. The landing zone has 42 accounts and 21 preventive policies, but they were written for new cloud-native development; migrated applications bring legacy dependencies and designs that assumed a private data centre network [3] [1]. The security architecture practice has eight weeks before the first migration. Two applications hold personal data at scale, and the pricing engine is a crown jewel [1].

How should the wave be secured so that every application moves on its date, and none arrives with the exposures that its data centre network used to hide?

The attack tree below shows how a migrated workload ends up exposed, and which guardrail this decision puts against each path.

<a id="fig-exposure"></a>

![Attack tree. An attacker exposes a migrated workload by reaching it from the internet, through storage left readable, answered by a detective rule that removes public access automatically, through a virtual machine with a public IP address or through a management port open outside the hub, both denied by preventive policy; by reusing a static secret leaked from a build log or configuration, answered by workload identity in the patterns; by reading personal data through a stolen provider-level role while the provider holds the keys, answered by customer-managed keys administered apart from the data; or by running a root or unsigned image on the container platform, answered by the admission policy the unit inherits, the same as the pipeline's.](draft_files/diagram-1.svg)

Figure 1. Attack tree diagram: A migrated workload ends up exposed

Feasibility is rated for a lift and shift into the existing accounts, before this decision; signed-image admission already runs on the container platform, so that leaf is rated low and its control is inherited [4]. The accounts that predate the landing zone carry about 14 critical findings each, which is what an unguarded move produces [1] [2].

The forces:

- **The exit schedule.** The data centre exit plan and the migration teams set the dates; security work that delays a cut-over moves the exit [1].
- **Volume.** Thirty-one applications in about six months cannot be reviewed one by one with the practice's people.
- **Legacy designs.** Rehosted virtual machines expect inbound support access, shared service accounts and file shares; some will not fit any policy without change.
- **Sensitive data.** Personal data must stay in EU regions under keys the retailer controls, with key administration separate from data administration [5].
- **Lessons already paid for.** A pipeline check that only warned let an image through that admission later refused, costing about 40 minutes on a peak day [4]; certificate renewals that failed unnoticed took the order service down for about 35 minutes [6].

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

- Every wave 2 application migrates on its planned date.
- No public IP address on a virtual machine and no exposed management port at any time, from the first cut-over.
- No storage left public: public access that nobody approved lasts minutes, not weeks.
- Customer-managed keys on every personal-data store.
- Full threat models for the pricing engine and the two personal-data applications, which the business cannot afford to get wrong.
- The same controls reusable for waves 3 and 4 without redesign.

<a id="sec-considered_options"></a>

# Considered Options

1. A security review per application before cut-over.
2. Migrate first into the existing accounts, harden later.
3. Guardrails as a migration product: preventive policies, detective rules with automatic remediation and migration patterns, with review only for exceptions and crown jewels.

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: **3, guardrails as a migration product**, because it is the only option that meets the schedule and the exposure targets together; its cost, about 120 days of security and platform effort, falls in the eight weeks before the wave rather than on each cut-over [1].

The decision has five parts:

1. **A migration unit.** A new organizational unit for migrated workloads inherits the 21 preventive policies and adds three: no public IP addresses on virtual machines, no management ports reachable from outside the hub, and customer-managed keys for storage tagged as personal data [1].
2. **Detective rules.** Fifty-two rules run in the CNAPP for the unit; 18 remediate automatically, such as removing public access from storage and enabling encryption. Public storage is detected and corrected rather than denied, because some of the 31 applications publish content from storage today and a denial would block their cut-over on the day; the price is a window of minutes in which a mistake is live. Findings go to the owning team's backlog, not to a central queue [7] [1].
3. **Three patterns with templates.** A rehosted virtual machine behind the application gateway, a replatformed web application on the container platform, and a database moved to a managed service with private endpoints, each as infrastructure-as-code templates that already pass the policies [1]. The patterns use workload identity, so a migrated workload holds no static secrets [6].
4. **Review by exception.** An application that fits a pattern needs no individual review. An application that does not gets an exception with an owner and an expiry. The pricing engine and the two personal-data applications receive full threat models whatever their pattern [1].
5. **A go-live check.** Before cut-over, the platform team confirms the workload is in the unit, deployed from a template or covered by an exception, and free of critical findings; the readiness review checks the unit itself before the first cut-over.

The diagram below shows the migration unit: what deploys into it, what constrains and watches it, and where its logs go.

<a id="fig-unit"></a>

![The organizational unit for migrated workloads. Its three patterns are the rehosted virtual machine behind the application gateway, the replatformed web application on the container platform, and the managed database with private endpoints. Templates from the pipeline deploy all three. Preventive organization policies constrain the unit; the CNAPP's 52 detective rules watch it and remediate 18 cases automatically; all accounts send logs to the log archive account. Management access reaches the patterns only from the hub.](draft_files/diagram-2.svg)

Figure 2. Container diagram: The organizational unit for migrated workloads

<a id="sec-consequences"></a>

## Consequences

- Good, because review effort goes to the three applications where a mistake costs most, instead of being spread over 31.
- Good, because the controls are code: the same unit and templates serve waves 3 and 4.
- Good, because public IP addresses, management ports and tagged personal data without a customer-managed key are denied before deployment, so those three targets hold from the first cut-over.
- Neutral, because public storage is found after deployment. A bucket opened by mistake stays readable until the rule acts, within about five minutes [2]. The chief information security officer accepts that window until public content no longer needs a public bucket; the rule can then become a denial.
- Bad, because the key policy trusts a tag. The tag policy refuses storage without a data class, but it cannot tell whether the class is right: personal data in a store tagged as something else is not denied. A detective rule looks for it and the owner corrects the tag and the key.
- Bad, because the 120 days come before any application has moved, while the migration teams wait for the templates.
- Bad, because some legacy designs will be blocked and need either a change before migration or an exception, which the programme sees as delay.
- Bad, because automatic remediation can remove access a migrated application still relies on; the rules alert the owning team when they act, so a person can restore what the business needs. The readiness review has to show that the rules were tried on the wave's own designs, not only on test resources.

<a id="sec-failure-behaviour"></a>

## Failure behaviour decided here

<a id="tbl-failure"></a>**Table 1.** Failure behaviour

| When | Then |
| :--- | :--- |
| A workload fits no pattern | Exception with an owner, an expiry and a compensating control, approved by the chief security architect; for crown jewels by the CISO |
| A preventive policy blocks a cut-over on the day | The cut-over moves; the policy is not lifted for one account |
| An automatic remediation removes access an application needs | The rule's alert goes to the owning team and the platform on-call; access is restored by a change in code, not by hand |
| Certificate renewal fails for a workload | Alert at the first missed renewal, as the paved road requires [6] |

<a id="sec-confirmation"></a>

## Confirmation

The decision is confirmed when, after the wave, posture management shows no publicly accessible storage and no exposed management ports in the unit, no bucket was public for longer than the rule's window without an approval, every personal-data store uses a customer-managed key, critical findings stay under one per migrated account, and every exception has an owner and an expiry [1]. The chief security architect reports these measures monthly to the design authority during the wave.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## A security review per application before cut-over

- Good, because each design is examined by a person who understands it.
- Bad, because 31 reviews in six months make the practice the bottleneck of the exit.
- Bad, because results differ by reviewer, so the same exposure is accepted in one application and refused in another [1].

## Migrate first into the existing accounts, harden later

- Good, because it costs nothing before the move and never blocks a cut-over.
- Bad, because each application is exposed from the day it moves, in accounts that already average 14 critical findings [1] [2].
- Bad, because hardening after the move competes with the next wave and is rarely finished.

## Guardrails as a migration product

- Good, because controls are enforced by policy and template, the same for every workload.
- Good, because reviews concentrate on exceptions and crown jewels.
- Neutral, because the patterns must be kept current as the platform changes.
- Bad, because the design effort is paid up front, and policies may block legacy designs.

<a id="sec-more_information"></a>

# More Information

The principles that every migrated workload is reviewed against are in the case's principles document; the Annex A controls the unit provides are in its control matrix; the go-live check of the unit is its readiness review. The decision is revisited before wave 3 with the wave's measures. The wave calendar and the decision's date are the case's own [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.6: Security guardrails for the second migration wave*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
2. DocForge security architecture examples (2026). *Cloud wave case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cloud-wave-guardrails/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.2: Secure landing zones and organization policies*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 13.6: A hardened runtime for the checkout platform*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch13-platform-and-workload-security.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.5: Multi-cloud and sovereignty controls*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 9.6: Secretless access from the order service*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch09-workload-and-machine-identity.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 12.4: Posture management and cloud-native protection*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.14.2/manuscript/chapters/ch12-cloud-security-architecture.qmd
