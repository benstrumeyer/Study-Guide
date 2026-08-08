# L04 — CCPA/CPRA and the US State-Law Patchwork

> **The US compliance picture**: unlike the EU's single GDPR, the US has a patchwork of state laws with different thresholds, different rights, different opt-in vs. opt-out defaults, and no single unifying framework — which means you need a strategy, not just a checklist.

**Tier:** Novice · **Lesson handle:** A framework comparison matrix showing CCPA/CPRA obligations against your current product, with gaps identified.

---

## Intuition

You have built GDPR compliance for your EU panelists. You have a consent ledger, a DSAR pipeline, documented lawful bases. You ship to the US. Someone on the team says: "CCPA — we need a 'Do Not Sell My Personal Information' link in the footer." You add the link. Done?

Not quite. CCPA/CPRA is not just a link in the footer. It is a framework with:
- A specific definition of "selling" and "sharing" that is broader than most people assume.
- A right to know, a right to delete, a right to correct, and a right to opt out of sale/sharing.
- A separate opt-in regime for sensitive personal information.
- A separate opt-in regime for minors under 16.
- Obligations for the contracts you sign with service providers.
- A private right of action for data breaches.

And CCPA/CPRA is now one of more than a dozen US state privacy laws. As of 2024, Virginia (VCDPA), Colorado (CPA), Connecticut (CTDPA), Utah (UCPA), Texas (TDPSA), Montana, Tennessee, Oregon, and others have all passed comprehensive privacy laws. Each has different thresholds for applicability, different definitions, and different details. There is no federal US privacy law that preempts them (as of 2024–2025).

For a panel company with participants in multiple US states: you are probably subject to CCPA at minimum, and potentially to several other state laws depending on where your participants live and your revenue/data thresholds.

---

## What's Actually Happening

### CCPA/CPRA: who it applies to

CCPA (as amended by CPRA) applies to for-profit businesses that:
- Do business in California, AND
- Meet any ONE of: (a) annual gross revenue > $25 million; (b) annually buy, sell, receive, or share for commercial purposes the personal information of 100,000+ California consumers or households; (c) derive 50%+ of annual revenue from selling California consumers' personal information.

Note: even if you do not have a California office, if you have California users and meet any threshold, you are subject. For a panel company with thousands of US participants: threshold (b) is the most likely trigger and is lower than most engineers assume.

### The CCPA/CPRA rights

**Right to know (Sec. 1798.100):** Consumers can request disclosure of: (a) the categories of personal information collected, (b) the purposes, (c) the categories of third parties it is disclosed to, (d) the specific pieces of personal information collected. Must respond within 45 days (extendable to 90 days with notice).

**Right to delete (Sec. 1798.105):** Consumers can request deletion of personal information. Exceptions similar to GDPR: legal obligation to retain, necessary for certain legitimate uses. Must also direct service providers and contractors to delete. 45-day deadline.

**Right to correct (Sec. 1798.106):** Consumers can request correction of inaccurate personal information. 45-day deadline.

**Right to opt out of sale/sharing (Sec. 1798.120):** Consumers can opt out of the "sale" or "sharing" of their personal information. "Sale" includes exchange for monetary or other valuable consideration. "Sharing" means providing personal information to a third party for cross-context behavioral advertising — regardless of whether money changes hands. This is the most common trap: passing user identifiers to an ad network or an analytics platform with advertising features is "sharing" under CCPA even if you do not consider it a sale.

**Right to limit use of sensitive personal information (Sec. 1798.121):** Consumers can direct you to limit use of SPI to what is necessary to provide services. Must provide a "Limit the Use of My Sensitive Personal Information" link.

**Right to no retaliation (Sec. 1798.125):** Businesses cannot penalize consumers for exercising their rights (e.g., charging a higher price or providing worse service).

### Opt-in requirements for minors

**Under 16, over 13:** Before selling or sharing the personal information of a consumer known to be between 13 and 16, you must obtain opt-in consent from the consumer.

**Under 13:** Must comply with COPPA (verifiable parental consent) before any collection.

For a gaming panel that may include teen participants: this is an active engineering requirement, not a hypothetical.

```mermaid
flowchart TD
    A["Consumer's age is known"] --> B{"Under 13?"}
    B -->|Yes| C["COPPA applies<br/>Verifiable parental consent<br/>required before any collection"]
    B -->|No| D{"13 to under 16?"}
    D -->|Yes| E["Opt-in consent required<br/>before selling or sharing"]
    D -->|No| F["Standard CCPA opt-out regime<br/>applies"]
```
*The consent default flips from opt-out to opt-in as soon as the consumer is known to be under 16.*

### Sale vs. sharing vs. service provider: the critical distinction

CCPA creates three categories of third-party relationships:

**Service provider:** A third party that processes personal information on your behalf under a written contract that prohibits them from using the data for their own purposes. If the contract limits the use to services you specified, sharing data with this entity is not a "sale" or "sharing." Your analytics vendor, your cloud hosting provider, your email delivery service — if the contract is right, these are service providers.

**Contractor:** Similar to service provider for CPRA purposes — an entity that collects or processes personal information on your behalf under a contract that prohibits sale, sharing, or retention beyond the service.

**Third party:** Everyone else. Sharing personal information with a third party (not a service provider or contractor) is potentially a "sale" or "sharing" that triggers the opt-out right. Ad networks, analytics platforms that use the data for their own models, data brokers — these are often third parties, not service providers.

Engineering implication: review every API call, SDK, and webhook that sends user data to an external service. Determine whether the contract qualifies it as a service provider or a third party. This is supply-chain analysis.

```mermaid
flowchart TD
    A["External entity receives personal data"] --> B{"Written contract in place?"}
    B -->|No| C["Third party<br/>Potential sale/sharing"]
    B -->|Yes| D{"Contract prohibits use for<br/>the entity's own purposes?"}
    D -->|No| C
    D -->|Yes| E{"CPRA-style contractor terms<br/>(no sale, share, or retention<br/>beyond the service)?"}
    E -->|Yes| F["Contractor<br/>Not a sale or sharing"]
    E -->|No| G["Service provider<br/>Not a sale or sharing"]
    C --> H["Opt-out right applies"]
```
*Whether an integration triggers the opt-out right turns entirely on what the contract says, not on what the vendor does with the data.*

### The state law patchwork

Beyond California, the other state laws are broadly similar in structure but differ in detail:

| State | Law | Threshold | Opt-in for sensitive PI? | Right to cure? |
|---|---|---|---|---|
| California | CCPA/CPRA | 100K consumers or $25M revenue | Yes | No (as of 2023) |
| Virginia | VCDPA | 100K consumers | Yes | Yes (30 days) |
| Colorado | CPA | 100K consumers | Yes | Yes (60 days) |
| Connecticut | CTDPA | 100K consumers | Yes | Yes (60 days) |
| Utah | UCPA | 100K consumers + $25M revenue | No (opt-out only) | Yes (30 days) |
| Texas | TDPSA | Does business in Texas | Yes | Yes (30 days) |

The pattern: most laws have similar consumer rights but vary on (a) revenue/volume thresholds, (b) opt-in vs. opt-out for sensitive PI, (c) right to cure before enforcement. A compliance architecture that satisfies CCPA tends to cover most others, but details matter.

### CCPA vs. GDPR: where they differ

| Dimension | GDPR | CCPA/CPRA |
|---|---|---|
| Default | Opt-in (need lawful basis) | Opt-out for sale/sharing; opt-in for SPI and minors |
| Lawful basis | Required for every processing activity | No equivalent concept for non-sale processing |
| Data-subject rights deadline | 30 days | 45 days |
| Special category / SPI | Explicit consent required | Right to limit use; opt-in for sale/sharing |
| Right to object | Yes (legitimate interests processing) | Right to opt out of sale/sharing |
| Private right of action | No general private right of action | Yes, for data breaches |
| Employees | Covered | Partially carved out (CPRA expanded coverage) |

For a system serving both EU and US users, you generally need: the GDPR consent and lawful-basis machinery (which is more demanding), plus the CCPA sale/sharing opt-out and the SPI limit mechanisms. Building GDPR-first usually gets you most of the way to CCPA compliance, but the sale/sharing opt-out is CCPA-specific.

---

## The Workflow

**Step 1: Determine applicability.**
Do you do business in California? Do you meet any CCPA threshold? Do you have users in other states covered by state privacy laws? Document this.

**Step 2: Audit third-party data flows for sale/sharing.**
For every third-party integration that receives personal data: is there a written contract that qualifies this entity as a "service provider"? If not, this is potentially a "sale" or "sharing" requiring opt-out.

**Step 3: Identify sensitive personal information.**
Under CPRA, SPI includes: government IDs, financial account credentials, precise geolocation, racial/ethnic origin, religious beliefs, union membership, contents of communications, genetic/biometric data, health data, sexual orientation. Map where you hold SPI and ensure the "limit use" option exists.

**Step 4: Implement the opt-out mechanism.**
"Do Not Sell or Share My Personal Information" link or button on homepage and privacy page. Connecting that opt-out to your data flows: when a user opts out, stop passing their identifiers to third-party ad networks, analytics with advertising features, and data brokers.

**Step 5: Build the rights pipeline.**
Same pattern as GDPR DSAR, but 45-day deadline and covering right to know, delete, and correct. If you have already built a GDPR DSAR pipeline, adapt it for CCPA format.

**Step 6: Review contracts.**
Every contract with a service provider should include CCPA-required terms: the service provider cannot sell/share the data, can only use it to provide the service, must notify you of any subcontractors. Existing contracts that lack this language need amendment.

---

## Produce the Artifact

A compliance matrix comparing your current product against CCPA/CPRA obligations:

```markdown
## CCPA/CPRA Compliance Matrix: [Product Name]

### Applicability
- California users? Yes / No
- Revenue threshold met? Yes / No / Unknown
- Consumer threshold (100K)? Yes / No / Unknown
- CCPA applies: [Yes / No / Probably]

### Consumer Rights Implementation
| Right | Deadline | Implemented? | Gap / Notes |
|---|---|---|---|
| Right to know | 45 days | Partial | Missing from mobile app entry points |
| Right to delete | 45 days | Yes | Backup deletion not implemented |
| Right to correct | 45 days | No | Build needed |
| Right to opt out | On request | Yes | Footer link; need to verify propagation |
| Right to limit SPI use | On request | No | SPI identified but limit mechanism missing |

### Third-Party Data Flows
| Vendor | Data shared | Service provider contract? | Sale/sharing risk? |
|---|---|---|---|
| [Analytics vendor] | user_id, events | Yes (DPA signed) | Low — contract restricts use |
| [Ad network] | device_id, segments | No | HIGH — sharing without opt-out mechanism |

### Priority Gaps
1. [highest priority gap]
2. [next]
```

---

## Pitfalls

**Pitfall 1: The footer link without the plumbing.**
Adding "Do Not Sell My Personal Information" to the footer without wiring it to the actual data flows is theater. If the opt-out request does not propagate to every third-party integration that was receiving the user's data, the right is not honored.

```mermaid
sequenceDiagram
    participant U as Consumer
    participant App as Product
    participant Ad as Ad network
    participant An as Analytics platform
    participant Br as Data broker

    U->>App: Click "Do Not Sell or Share My Personal Information"
    App->>App: Record opt-out preference
    App->>Ad: Stop sending identifiers
    App->>An: Stop sending identifiers
    App->>Br: Stop sending identifiers
    Note over App,Br: Opt-out is only honored if every<br/>third-party flow actually stops
```
*The footer link is only the trigger, the right is only honored once the preference reaches every integration that was receiving the data.*

**Pitfall 2: Assuming "we don't sell data" means CCPA doesn't apply.**
CCPA's "sharing" definition covers passing data to a third party for cross-context behavioral advertising. Many ad-supported products share data in this sense without thinking of it as a sale.

**Pitfall 3: Missing the minor opt-in requirements.**
For 13–16-year-olds, you need opt-in consent before sale/sharing — not just an opt-out option. For a gaming panel where teen participants are likely, this is a live requirement, not a theoretical one.

**Pitfall 4: Treating the 45-day deadline the same as GDPR's 30-day deadline.**
If you built one rights pipeline for both GDPR and CCPA, make sure the deadline logic handles both. A CCPA request that you process in 45 days is compliant; the same timeline applied to a GDPR DSAR is a violation.

**Pitfall 5: Ignoring the patchwork.**
CCPA compliance does not cover Virginia, Colorado, Connecticut, or Texas residents. If you have significant user populations in multiple states, audit applicability for each law. The details matter (especially opt-in vs. opt-out for sensitive PI).

---

## Terms Used

- **CCPA**: California Consumer Privacy Act. The primary California privacy law, effective 2020.
- **CPRA**: California Privacy Rights Act. 2023 amendment to CCPA, adding right to correct, SPI protections, and creating the CPPA.
- **CPPA**: California Privacy Protection Agency. The dedicated enforcement body created by CPRA.
- **Sale (CCPA)**: Disclosing personal information to a third party for money or other valuable consideration.
- **Sharing (CCPA)**: Disclosing personal information to a third party for cross-context behavioral advertising, regardless of payment.
- **Service provider (CCPA)**: A third party that processes personal information on your behalf under a contract that restricts use to the services provided. Not a "sale" or "sharing."
- **Sensitive personal information (SPI)**: CPRA's high-sensitivity tier. Consumers have the right to limit its use and right to opt into sale/sharing.
- **Right to cure**: A grace period some state laws provide (Virginia: 30 days, Colorado: 60 days) for businesses to fix a violation before enforcement proceeds. California does not have this.

---

## Going Deeper

**Read:** The CCPA statute (Cal. Civ. Code § 1798.100–1798.199) and the CPRA regulations from the CPPA. The CPPA's regulations are more detailed on implementation requirements.

**Read:** The IAPP's US State Privacy Law Comparison Chart — updated regularly as new state laws pass, and the fastest way to maintain a current picture of the patchwork.

**Practice:** Audit your third-party integrations for sale/sharing status. Find one vendor that is receiving personal data without a service-provider contract. Either get the contract amended or implement an opt-out gate for data flowing to that vendor.

**Bridge to L05 — COPPA & Minors:**
Both GDPR and CCPA have special protections for minors — but COPPA is the foundational US law specifically governing children under 13. A gaming panel is a textbook COPPA risk surface. L05 covers what COPPA actually requires technically and how to design an age-gating and parental-consent system that meets the standard.
