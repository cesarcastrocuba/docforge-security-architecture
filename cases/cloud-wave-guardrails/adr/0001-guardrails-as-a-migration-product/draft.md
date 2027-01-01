---
title: "Secure the second migration wave with guardrails as a migration product"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-02-07"
decision_makers:
  - "Chief information security officer"
  - "Design authority"
consulted:
  - "Head of cloud platform"
  - "Migration programme"
  - "Data protection officer"
  - "Owners of the wave 2 applications"
informed:
  - "Security operations"
  - "Domain security architects"
  - "Internal audit"
tags:
  - "cloud"
  - "migration"
  - "guardrails"
language: "en"
---

# Context and Problem Statement {#sec-context}

The first wave of the data centre exit moved seven applications; its second wave moves 31: test and development systems, internal applications such as the pricing engine, and the first SaaS cut-overs; customer-facing services, store replenishment and the ERP follow in later waves [@cloud-handbook-12-6] [@cloud-assumptions]. The landing zone has 42 accounts and 21 preventive policies, but they were written for new cloud-native development; migrated applications bring legacy dependencies and designs that assumed a private data centre network [@cloud-handbook-12-2] [@cloud-handbook-12-6]. The security architecture practice has eight weeks before the first migration. Two applications hold personal data at scale, and the pricing engine is a crown jewel [@cloud-handbook-12-6].

How should the wave be secured so that every application moves on its date, and none arrives with the exposures that its data centre network used to hide?

The attack tree below shows how a migrated workload ends up exposed, and which guardrail this decision puts against each path.

```diagram
type: attack-tree
id: fig-exposure
title: "A migrated workload ends up exposed"
alt: "Attack tree. An attacker exposes a migrated workload by reaching it from the internet, through storage left readable, answered by a detective rule that removes public access automatically, through a virtual machine with a public IP address or through a management port open outside the hub, both denied by preventive policy; by reusing a static secret leaked from a build log or configuration, answered by workload identity in the patterns; by reading personal data through a stolen provider-level role while the provider holds the keys, answered by customer-managed keys administered apart from the data; or by running a root or unsigned image on the container platform, answered by the admission policy the unit inherits, the same as the pipeline's."
nodes:
  - {id: goal, label: "A migrated workload is exposed"}
  - {id: net, label: "Reach it from the internet", parent: goal}
  - {id: bucket, label: "Read storage left public", parent: net, feasibility: high, mitigations: ["Detective rule removes it"]}
  - {id: vmip, label: "Use a VM public IP", parent: net, feasibility: high, mitigations: ["Preventive policy"]}
  - {id: mgmt, label: "Open a management port", parent: net, feasibility: medium, mitigations: ["Hub-only management"]}
  - {id: secret, label: "Reuse a leaked static secret", parent: goal, feasibility: high, mitigations: ["Workload identity in patterns"]}
  - {id: keys, label: "Read data with a stolen provider role", parent: goal, feasibility: low, mitigations: ["Customer-managed keys"]}
  - {id: image, label: "Run a root or unsigned image", parent: goal, feasibility: low, mitigations: ["Admission policy (inherited)"]}
```

Feasibility is rated for a lift and shift into the existing accounts, before this decision; signed-image admission already runs on the container platform, so that leaf is rated low and its control is inherited [@cloud-handbook-13-6]. The accounts that predate the landing zone carry about 14 critical findings each, which is what an unguarded move produces [@cloud-handbook-12-6] [@cloud-assumptions].

The forces:

- **The exit schedule.** The data centre exit plan and the migration teams set the dates; security work that delays a cut-over moves the exit [@cloud-handbook-12-6].
- **Volume.** Thirty-one applications in about six months cannot be reviewed one by one with the practice's people.
- **Legacy designs.** Rehosted virtual machines expect inbound support access, shared service accounts and file shares; some will not fit any policy without change.
- **Sensitive data.** Personal data must stay in EU regions under keys the retailer controls, with key administration separate from data administration [@cloud-handbook-12-5].
- **Lessons already paid for.** A pipeline check that only warned let an image through that admission later refused, costing about 40 minutes on a peak day [@cloud-handbook-13-6]; certificate renewals that failed unnoticed took the order service down for about 35 minutes [@cloud-handbook-9-6].

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

- Every wave 2 application migrates on its planned date.
- No public IP address on a virtual machine and no exposed management port at any time, from the first cut-over.
- No storage left public: public access that nobody approved lasts minutes, not weeks.
- Customer-managed keys on every personal-data store.
- Full threat models for the pricing engine and the two personal-data applications, which the business cannot afford to get wrong.
- The same controls reusable for waves 3 and 4 without redesign.

# Considered Options {#sec-considered_options}

1. A security review per application before cut-over.
2. Migrate first into the existing accounts, harden later.
3. Guardrails as a migration product: preventive policies, detective rules with automatic remediation and migration patterns, with review only for exceptions and crown jewels.

# Decision Outcome {#sec-decision_outcome}

Chosen option: **3, guardrails as a migration product**, because it is the only option that meets the schedule and the exposure targets together; its cost, about 120 days of security and platform effort, falls in the eight weeks before the wave rather than on each cut-over [@cloud-handbook-12-6].

The decision has five parts:

1. **A migration unit.** A new organizational unit for migrated workloads inherits the 21 preventive policies and adds three: no public IP addresses on virtual machines, no management ports reachable from outside the hub, and customer-managed keys for storage tagged as personal data [@cloud-handbook-12-6].
2. **Detective rules.** Fifty-two rules run in the CNAPP for the unit; 18 remediate automatically, such as removing public access from storage and enabling encryption. Public storage is detected and corrected rather than denied, because some of the 31 applications publish content from storage today and a denial would block their cut-over on the day; the price is a window of minutes in which a mistake is live. Findings go to the owning team's backlog, not to a central queue [@cloud-handbook-12-4] [@cloud-handbook-12-6].
3. **Three patterns with templates.** A rehosted virtual machine behind the application gateway, a replatformed web application on the container platform, and a database moved to a managed service with private endpoints, each as infrastructure-as-code templates that already pass the policies [@cloud-handbook-12-6]. The patterns use workload identity, so a migrated workload holds no static secrets [@cloud-handbook-9-6].
4. **Review by exception.** An application that fits a pattern needs no individual review. An application that does not gets an exception with an owner and an expiry. The pricing engine and the two personal-data applications receive full threat models whatever their pattern [@cloud-handbook-12-6].
5. **A go-live check.** Before cut-over, the platform team confirms the workload is in the unit, deployed from a template or covered by an exception, and free of critical findings; the readiness review checks the unit itself before the first cut-over.

The diagram below shows the migration unit: what deploys into it, what constrains and watches it, and where its logs go.

```diagram
type: c4-container
id: fig-unit
title: "The organizational unit for migrated workloads"
alt: "The organizational unit for migrated workloads. Its three patterns are the rehosted virtual machine behind the application gateway, the replatformed web application on the container platform, and the managed database with private endpoints. Templates from the pipeline deploy all three. Preventive organization policies constrain the unit; the CNAPP's 52 detective rules watch it and remediate 18 cases automatically; all accounts send logs to the log archive account. Management access reaches the patterns only from the hub."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: unit, label: "Migration organizational unit", contains: [vm, web, db]}
elements:
  - {id: pipe, kind: container, label: "Pipeline and templates", technology: "Infrastructure as code", description: "Three migration patterns", at: [0, 0]}
  - {id: policy, kind: container, label: "Preventive policies", technology: "21 inherited plus 3", description: "Deny before deployment", at: [0, 1]}
  - {id: cnapp, kind: container, label: "Detective rules", technology: "CNAPP, 52 rules", description: "18 remediate automatically", at: [0, 2]}
  - {id: archive, kind: container, label: "Log archive account", technology: "Immutable storage", description: "Security operations only", at: [0, 3]}
  - {id: vm, kind: container, label: "Rehosted VM", technology: "Behind the application gateway", description: "No public IP", at: [1, 1]}
  - {id: web, kind: container, label: "Replatformed web app", technology: "Container platform", description: "Signed images, workload identity", at: [1, 2]}
  - {id: db, kind: container, label: "Managed database", technology: "Private endpoints", description: "Customer-managed keys for personal data", at: [1, 3]}
  - {id: hub, kind: system, label: "Network hub", description: "Only path for management access", at: [1, 0]}
relations:
  - {from: pipe, to: vm, label: "Deploys", technology: "Templates"}
  - {from: pipe, to: web, label: "Deploys", technology: "Templates"}
  - {from: pipe, to: db, label: "Deploys", technology: "Templates"}
  - {from: policy, to: vm, label: "Constrains", technology: "Organization policy"}
  - {from: cnapp, to: db, label: "Watches", technology: "Posture rules"}
  - {from: hub, to: vm, label: "Management only", technology: "Private network"}
  - {from: db, to: archive, label: "Logs", technology: "Control plane and flow logs"}
  - {from: web, to: archive, label: "Logs", technology: "Control plane and flow logs"}
```

## Consequences {#sec-consequences}

- Good, because review effort goes to the three applications where a mistake costs most, instead of being spread over 31.
- Good, because the controls are code: the same unit and templates serve waves 3 and 4.
- Good, because public IP addresses, management ports and tagged personal data without a customer-managed key are denied before deployment, so those three targets hold from the first cut-over.
- Neutral, because public storage is found after deployment. A bucket opened by mistake stays readable until the rule acts, within about five minutes [@cloud-assumptions]. The chief information security officer accepts that window until public content no longer needs a public bucket; the rule can then become a denial.
- Bad, because the key policy trusts a tag. The tag policy refuses storage without a data class, but it cannot tell whether the class is right: personal data in a store tagged as something else is not denied. A detective rule looks for it and the owner corrects the tag and the key.
- Bad, because the 120 days come before any application has moved, while the migration teams wait for the templates.
- Bad, because some legacy designs will be blocked and need either a change before migration or an exception, which the programme sees as delay.
- Bad, because automatic remediation can remove access a migrated application still relies on; the rules alert the owning team when they act, so a person can restore what the business needs. The readiness review has to show that the rules were tried on the wave's own designs, not only on test resources.

## Failure behaviour decided here {#sec-failure-behaviour}

| When | Then |
| :--- | :--- |
| A workload fits no pattern | Exception with an owner, an expiry and a compensating control, approved by the chief security architect; for crown jewels by the CISO |
| A preventive policy blocks a cut-over on the day | The cut-over moves; the policy is not lifted for one account |
| An automatic remediation removes access an application needs | The rule's alert goes to the owning team and the platform on-call; access is restored by a change in code, not by hand |
| Certificate renewal fails for a workload | Alert at the first missed renewal, as the paved road requires [@cloud-handbook-9-6] |

: Failure behaviour {#tbl-failure}

## Confirmation {#sec-confirmation}

The decision is confirmed when, after the wave, posture management shows no publicly accessible storage and no exposed management ports in the unit, no bucket was public for longer than the rule's window without an approval, every personal-data store uses a customer-managed key, critical findings stay under one per migrated account, and every exception has an owner and an expiry [@cloud-handbook-12-6]. The chief security architect reports these measures monthly to the design authority during the wave.

# Pros and Cons of the Options {#sec-pros_and_cons}

## A security review per application before cut-over

- Good, because each design is examined by a person who understands it.
- Bad, because 31 reviews in six months make the practice the bottleneck of the exit.
- Bad, because results differ by reviewer, so the same exposure is accepted in one application and refused in another [@cloud-handbook-12-6].

## Migrate first into the existing accounts, harden later

- Good, because it costs nothing before the move and never blocks a cut-over.
- Bad, because each application is exposed from the day it moves, in accounts that already average 14 critical findings [@cloud-handbook-12-6] [@cloud-assumptions].
- Bad, because hardening after the move competes with the next wave and is rarely finished.

## Guardrails as a migration product

- Good, because controls are enforced by policy and template, the same for every workload.
- Good, because reviews concentrate on exceptions and crown jewels.
- Neutral, because the patterns must be kept current as the platform changes.
- Bad, because the design effort is paid up front, and policies may block legacy designs.

# More Information {#sec-more_information}

The principles that every migrated workload is reviewed against are in the case's principles document; the Annex A controls the unit provides are in its control matrix; the go-live check of the unit is its readiness review. The decision is revisited before wave 3 with the wave's measures. The wave calendar and the decision's date are the case's own [@cloud-assumptions].
