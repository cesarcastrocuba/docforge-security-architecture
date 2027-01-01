# Central systems restored in 22 hours; a trusted recovery needs at least three more

*Results of the second full recovery exercise*

Security architecture · 2026-12-04
# Central systems restored in 22 hours; a trusted recovery needs at least three more

<sub>RISK COMMITTEE</sub>

Results of the second full recovery exercise

<details>
<summary>Speaker notes</summary>

You asked last year how our central systems would recover from a destructive attack. This is the answer for the central systems, measured rather than estimated. It also has gaps we found in the same exercise. The restored accounts and secrets kept their old values, and replacing them would take the recovery to at least 25 hours. And stores cannot trade through the whole recovery yet. We ask you to approve version 1.1 of the recovery plan, which closes both, and to accept the store risk until May.

</details>

## Why we built the vault

A board objective that we could not meet

<sub>RECOVERY OF CENTRAL SYSTEMS AFTER A FULL COMPROMISE</sub>

## From five days to 22 hours, in an exercise

| | Before the vault | Exercise 2 |
|:--- |:--- |:--- |
| Recovery of the central systems | About 5 days, estimated | About 22 hours, measured |
| Copies out of production's reach | No | Yes, pulled daily |
| Keys available without production | No | Escrowed in the vault |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 21.6

<details>
<summary>Speaker notes</summary>

Before the vault, replication copied any encryption, some backup policies could be changed through the production cloud organization, and the keys of the order database and customer data product lived only in production. The 22 hours restore the systems; they do not include replacing credentials an attacker may hold, which is on a later slide.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 21.6

<details>
<summary>Speaker notes</summary>

It cost about 1.9 million euros over about ten months and runs at about 420,000 euros a year. The build cost is the estimate before optimism bias. Part of the contingency paid for unplanned work: the move to keys generated in our own HSM in September and the re-encryption of the monthly copies. The business case promised a full loss simulation for the yearly risk review. It has not been run; it is now due at next year's review.

</details>

## What the exercises showed

Two full exercises, one failure, two real restores

<sub>EXERCISE 2, 7 NOVEMBER</sub>

## Online ordering took orders at hour 20

<a id="fig-deck-recovery"></a>

![Timeline of the second full exercise. The destructive attack is declared at hour 0. Identity is restored at hour 6, PKI and secrets at hour 9, platforms and data at hour 16. Online ordering takes its first orders at hour 20, and the central systems of the minimum viable company are restored at hour 22.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: Recovery sequence measured in the second exercise

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 21.6

<details>
<summary>Speaker notes</summary>

Data took seven hours and identity six; identity comes first, so everything waits for it. The orders were test orders, card payments ran in the provider's test environment, and a controller played the bank. The restore is proven; the live connections to the provider and the bank are not. Between the exercises the vault was used twice for real. In the September ransomware incident it restored the northern distribution centre's label printing and warehouse system; the warehouse system took thirty-one hours, because its restore had not been rehearsed since an upgrade. In early October its clean room restored click and collect in just under fourteen hours. That service had joined the vault's scope in September, the first outside the minimum viable company.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, release v1.14.1*. https://github.com/cesarcastrocuba/handbook-security-architecture/releases/tag/v1.14.1 Section 21.6

<details>
<summary>Speaker notes</summary>

The vault's scope drifts as the estate changes. The fix makes escrow automatic, so the scope of keys follows the data rather than a list.

</details>

<sub>WHAT REMAINS OPEN</sub>

## Three gaps stand between the exercise and a full real recovery

### Store trading

- Signed-in staff: 3 to 4 hours; no new sign-ins
- Central recovery takes 22

### Credentials and data

- Old credentials: at least 3 more hours
- Orders ten days old, to be rebuilt

### Live connections

- Payment provider and bank simulated
- Test with each in 2027

Source: DocForge security architecture examples (2026). *Cyber recovery vault case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cyber-recovery-vault/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Accounts, secrets and certificates came back as they were in the copies. An attacker may hold them, so a real recovery replaces them first. We estimate three hours, which makes at least 25 and misses your objective by one hour or more until we shorten the sequence. The checks before we reconnect stores, the payment provider and the bank come on top, and nobody has timed them. The last clean copy was ten days old. Orders since then are rebuilt from confirmation messages, carriers' manifests and payment records, and the owner of each data set has accepted what stays lost.

Since June, store staff sign in through the central decision point. The vault does not hold it, because its scope was set earlier. Staff already signed in keep working for three to four hours on cached decisions, the next shift cannot sign in, and offline tills carry sales for about two hours more. An attack before opening would leave only those two hours. It is the first exercise's lesson again: something in-scope services need was added and the vault did not follow. The store architecture had named the dependency in July, and nobody sent that document to the owner of the recovery plan. The fix is to add the decision point to the vault and to prepare a signed emergency policy for sales only.

</details>

<sub>WHAT WE ASK YOU TO APPROVE</sub>

## Close the gaps before May, and keep testing

### Store trading

- Decision point in the vault by February
- Emergency sales policy by March
- Risk accepted until May; paper fallback now

### Trusted recovery

- Credential replacement scripted by March
- Order journal in the vault by April

### Exercises

- May: 24 hours with new credentials
- May: stores trade throughout

Source: DocForge security architecture examples (2026). *Cyber recovery vault case: illustrative assumptions*. https://github.com/cesarcastrocuba/docforge-security-architecture/blob/main/cases/cyber-recovery-vault/assumptions.yaml

<details>
<summary>Speaker notes</summary>

These are the actions of version 1.1 of the recovery plan, which is before you with this deck. The store risk needs your explicit acceptance: until May, an attack could leave stores with little or nothing to sell for most of a day, also in this month's peak. The stopgap, in every store by 11 December, is a printed price list of its 300 best-selling articles, with amounts typed into the payment terminals. If an action misses its date, we come back to you.

</details>

## Restoring central systems now takes hours, not days

Next: new credentials inside 24 hours and stores that keep trading, proven in May
