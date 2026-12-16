# Central systems back within a day, from the vault alone

*Results of the second full recovery exercise*

Security architecture · 2026-12-04
# Central systems back within a day, from the vault alone

<sub>RISK COMMITTEE</sub>

Results of the second full recovery exercise

<details>
<summary>Speaker notes</summary>

You asked last year how our central systems would recover from a destructive attack. This is the answer, measured rather than estimated, and what we ask to keep it true.

</details>

## Why we built the vault

A board objective that we could not meet

<sub>RECOVERY OF CENTRAL SYSTEMS AFTER A FULL COMPROMISE</sub>

## From five days to under the board's 24 hours

| | Before the vault | Exercise 2 |
|:--- |:--- |:--- |
| Recovery of the minimum viable company | About 5 days, estimated | About 22 hours, measured |
| Copies out of production's reach | No | Yes, pulled daily |
| Keys available without production | No | Escrowed in the vault |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.0.0 Section 21.6

<details>
<summary>Speaker notes</summary>

Before the vault, replication copied any encryption, some backup policies could be changed through the production cloud organization, and the keys of the order database and customer data product lived only in production.

</details>

<sub>WHAT THE VAULT HOLDS</sub>

## Everything a rebuild needs, nothing production can reach

### Copies

- Daily, pulled by the vault
- 35 days locked, monthly for a year

### Rebuild material

- Code and golden images
- Identity and PKI configuration

### Control

- Own organization and identity
- Two of four custodians approve

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.0.0 Section 21.6

<details>
<summary>Speaker notes</summary>

It cost about 1.9 million euros over about ten months and runs at about 420,000 euros a year.

</details>

## What the exercises showed

Two full exercises, one failure

<sub>EXERCISE 2, 7 NOVEMBER</sub>

## Online ordering took orders at hour 20

<a id="fig-deck-recovery"></a>

![Timeline of the second full exercise. The destructive attack is declared at hour 0. Identity is restored at hour 6, PKI and secrets at hour 9, platforms and data at hour 16. Online ordering takes its first orders at hour 20, and the central systems of the minimum viable company are restored at hour 22.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: Recovery sequence measured in the second exercise

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.0.0 Section 21.6

<details>
<summary>Speaker notes</summary>

Identity took longest, as it always does: six of the 22 hours. That is where the next reductions should come from.

</details>

<sub>EXERCISE 1, AUGUST</sub>

## The first exercise stopped for nine hours on a missing key

### What happened

- Order database copies were fine
- Their key was never escrowed

### Why

- Key created after the scope was set
- Only in production

### What changed

- Escrow when a key is created
- Daily check of keys in use

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.0.0 Section 21.6

<details>
<summary>Speaker notes</summary>

The vault's scope drifts as the estate changes. The fix makes escrow automatic, so the scope of keys follows the data rather than a list.

</details>

<sub>WHAT REMAINS OPEN</sub>

## Identity is the step to shorten; scope is the thing to watch

### Identity

- Six of the 22 hours
- Every service waits for it

### Scope drift

- New dependencies of services
- Reviewed when a service changes

Source: DocForge security architecture examples (2026). *Cyber recovery vault case: illustrative assumptions (cases/cyber-recovery-vault/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cyber-recovery-vault/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The next exercise in May aims to shorten the identity step; the scope review is what stops the first exercise's failure from coming back.

</details>

<sub>WHAT WE ASK YOU TO APPROVE</sub>

## Keep the vault current and keep testing it

### Exercises

- Two full exercises a year
- Next one in May

### Scope

- Review at every new dependency
- Board told of any gap

### Reporting

- Recovery time after each exercise
- Reported to the board

Source: DocForge security architecture examples (2026). *Cyber recovery vault case: illustrative assumptions (cases/cyber-recovery-vault/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cyber-recovery-vault/assumptions.yaml

## A destructive attack no longer means days without central systems

Next: the May exercise and a shorter identity step
