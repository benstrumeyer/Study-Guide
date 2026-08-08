# L08 — DPAs, Sub-Processors & Vendor Contract Obligations

> **The supply-chain problem**: your compliance obligations do not end at the boundary of your own system — every vendor you send personal data to is either under your contractual control or it is a liability.

**Tier:** Intermediate · **Lesson handle:** A sub-processor registry with DPA status, data categories, and audit dates for one product.

---

## Intuition

An engineering team integrates a new analytics vendor. The vendor's website says "GDPR compliant." Someone clicks "Accept" on the vendor's standard terms. The SDK goes into production. The vendor receives panelist IDs, session events, and device identifiers for EU users.

Six months later, a DSAR arrives. The panelist wants all their data. The engineering team queries their own systems. They forget to query the analytics vendor. The DSAR response is incomplete — it omits data the vendor holds about the panelist. That is a GDPR violation independent of the underlying analytics use.

A year after that, the vendor announces a new AI feature that uses customer data to train their shared ML model. The vendor's updated terms say the training use is permitted unless you opt out (buried in the settings). Nobody on the team noticed. The panelist's data was used to train a third party's model without authorization.

Both failures trace to the same root cause: the relationship with the vendor was not managed as a compliance obligation. It was managed as a commercial relationship with an implied privacy policy.

```mermaid
sequenceDiagram
    participant V as Analytics Vendor
    participant T as Engineering Team
    participant O as Own Systems
    participant P as Panelist

    V->>T: SDK integrated, sends panelist IDs, session events, device IDs
    Note over T,V: no DSAR process registered for vendor
    P->>T: DSAR, give me all my data
    T->>O: query own systems
    O-->>T: data returned
    Note over T: vendor never queried
    T-->>P: response, incomplete, vendor data omitted
```
*The gap isn't in querying the wrong system — it's in forgetting the vendor holds a copy at all.*

---

## What's Actually Happening

### Controller, processor, sub-processor: the legal structure

**Controller**: you. You determine the purpose and means of processing. You are the primary GDPR obligor.

**Processor**: a vendor that processes personal data on your behalf, following your instructions, for the purposes you define. Your cloud hosting provider, your analytics vendor, your email delivery service, your payment processor — all processors. They can only use the data to provide the service you contracted for. They cannot use it for their own purposes.

**Sub-processor**: a processor that the processor engages to help perform the service. Your analytics vendor uses AWS to host their infrastructure. AWS is a sub-processor. Your email delivery vendor uses a US-based anti-spam service. That service is a sub-processor. Under GDPR Article 28, you as controller must authorize sub-processors (either individually or by approving a class), and the processor must impose the same obligations on sub-processors that you imposed on the processor.

Critical: if a vendor uses your data for their own purposes — training their AI model, enriching their own product, selling aggregated insights — they are acting as a controller for those uses, not a processor. The controller-processor relationship does not cover uses the vendor makes for their own benefit.

```mermaid
flowchart TD
    A["Controller<br/>(you)"] -->|instructs| B["Processor<br/>(e.g. analytics vendor)"]
    B -->|engages, controller must authorize| C["Sub-processor<br/>(e.g. AWS)"]
    B --> D{"Does the vendor use the data<br/>for its own purposes?"}
    D -->|No, only your instructions| E[Processor relationship holds]
    D -->|Yes, training, enrichment, resale| F["Vendor is acting as<br/>a controller for that use"]
```
*A processor becomes a controller the moment it uses your data for its own benefit — the DPA no longer covers that use.*

### What a DPA must contain (GDPR Article 28)

A Data Processing Agreement must specify:

1. **Subject matter and duration** of processing.
2. **Nature and purpose** of processing.
3. **Type of personal data** and categories of data subjects.
4. **Obligations and rights** of the controller.
5. **The processor's obligations**, specifically:
   - Process only on documented instructions from the controller.
   - Ensure persons authorized to process data are bound by confidentiality.
   - Implement appropriate technical and organizational security measures (Article 32).
   - Respect conditions for engaging sub-processors.
   - Assist the controller with DSARs and data-subject rights.
   - Assist the controller with security obligations, breach notification, DPIAs.
   - Delete or return all personal data at the end of the service relationship.
   - Make available to the controller all information necessary to demonstrate compliance, and allow for audits.

Most large vendors publish standard DPA terms that satisfy Article 28. AWS, Google Cloud, Microsoft Azure, Salesforce, Stripe — all publish DPAs you can accept (often via a self-service portal). Smaller vendors may not, or may publish DPAs that are inadequate. Review the DPA before accepting.

### The sub-processor management problem

Your analytics vendor discloses their sub-processors in their DPA or on a webpage. They can add sub-processors by giving you advance notice and an opportunity to object. When you signed the DPA, you accepted their sub-processor list as it existed at that time.

In practice: vendor sub-processor lists change regularly. Vendors add new cloud regions, new third-party services, new infrastructure partners. Your obligation is to track these changes and object if a new sub-processor creates a compliance issue (e.g., a sub-processor in a country with poor data-protection law, without an adequate SCC in the chain).

The engineering problem: there is no automatic mechanism for tracking sub-processor changes across dozens of vendors. You need a periodic review process — quarterly or semi-annual — that checks each vendor's sub-processor list, compares it to the last reviewed version, and flags changes for review.

### CCPA service provider contracts

For CCPA, the equivalent of a DPA is a service provider contract. It must:
- Prohibit the service provider from retaining, using, or disclosing personal information for any purpose outside the services specified.
- Prohibit the service provider from selling or sharing the personal information.
- Grant the business the right to audit the service provider's compliance.

Without this contract, the vendor is a "third party" under CCPA, and sharing data with them is a "sale" or "sharing" that requires a consumer opt-out. The service provider contract is what makes it not a sale.

Note that many vendor standard terms are drafted for the vendor's benefit and do not satisfy the CCPA service provider standard. The vendor's privacy policy saying "we don't sell your data" is not a service provider contract. You need a signed agreement with the specific prohibitions.

### Vendor onboarding as a compliance gate

The most effective approach is to build DPA and contract review into the vendor onboarding process — before any personal data is sent to the vendor, not after. The checklist:

1. **Does this vendor receive personal data?** If yes, proceed. If no, no DPA needed.
2. **What data categories will be shared?** PII only? Special-category data? EU data?
3. **Is there a signed DPA?** Check the vendor's DPA portal or request a DPA. If no DPA exists and the vendor is not willing to sign one, do not send personal data to this vendor.
4. **Are SCCs in the DPA?** If EU data will be transferred to a non-adequate country (including where the vendor hosts).
5. **What are the vendor's sub-processors?** Are any sub-processors in countries with poor data-protection law?
6. **Does the DPA satisfy CCPA service provider requirements?** If California data will be shared.
7. **What is the vendor's data retention/deletion policy?** Can they honor deletion requests within your regulatory deadlines?
8. **What is the vendor's breach notification commitment?** GDPR requires processors to notify controllers "without undue delay" after becoming aware of a breach. What is their actual SLA?

```mermaid
flowchart TD
    Q1{"Does vendor receive<br/>personal data?"} -->|No| N1[No DPA needed]
    Q1 -->|Yes| Q3{"Signed DPA exists?"}
    Q3 -->|No, vendor won't sign| STOP["Do not send<br/>personal data"]
    Q3 -->|Yes| Q4{"EU data to non-adequate country?<br/>Are SCCs in this DPA?"}
    Q4 -->|Missing| GAP1["Transfer-mechanism gap"]
    Q4 -->|Present or N/A| Q5["Check sub-processors for<br/>poor data-protection countries"]
    Q5 --> Q6{"California data shared?<br/>CCPA service-provider terms met?"}
    Q6 -->|No| GAP2["Counts as a 'sale' or 'sharing'<br/>under CCPA"]
    Q6 -->|Yes| Q7["Check retention/deletion policy<br/>and breach notification SLA"]
    Q7 --> OK["Proceed to onboard"]
```
*Each gate is a separate compliance requirement — passing the DPA check doesn't clear the CCPA or sub-processor checks.*

### Managing the vendor list at scale

For a fast-growing engineering team, new vendor integrations happen regularly. The compliance gate must be part of engineering culture, not just a legal process:

- **In the infrastructure/vendor onboarding Jira template**: add a "Privacy review" field that must be completed before the PR that adds the integration can be merged.
- **In the incident-response runbook**: add "notify affected vendor processors" as a step.
- **Quarterly vendor audit**: review the sub-processor registry, check each vendor's sub-processor list for changes, verify DPA status is still current.

---

## The Workflow

**Step 1: Inventory all current vendors that receive personal data.**
For every external service your system sends data to (including SDKs, webhooks, APIs): does personal data flow to them? List each one.

**Step 2: Check DPA status for each.**
Is there a signed DPA or accepted DPA terms? For each gap, either accept the vendor's standard DPA terms (if adequate), negotiate a DPA, or stop sending personal data.

**Step 3: Check CCPA service provider contract status.**
For each vendor receiving California consumer personal information: does the contract prohibit resale/sharing and limit use to the contracted service? If not, this is a "sharing" under CCPA.

**Step 4: Record sub-processors for each vendor.**
For each vendor's DPA, find their sub-processor list. Record it in your registry with the date reviewed.

**Step 5: Implement the onboarding gate.**
Any new vendor integration that involves personal data requires a completed privacy review before go-live.

**Step 6: Schedule quarterly vendor audit.**
Check sub-processor lists for changes. Verify DPA status for new vendor relationships added in the quarter. Flag any new sub-processors for review.

---

## Produce the Artifact

A sub-processor registry:

```markdown
## Sub-Processor Registry: [Product]
Last audited: [date] | Next audit due: [date]

| Vendor | Service | Data categories shared | DPA signed? | SCCs? | CCPA SP contract? | Sub-processors reviewed | Last reviewed |
|---|---|---|---|---|---|---|---|
| AWS (eu-west-1) | Cloud hosting | All (infrastructure) | Yes — AWS DPA | N/A (EU region) | Yes | Yes — see AWS sub-processors page | 2024-Q3 |
| Datadog | Log aggregation | Panelist IDs, IP, logs | Yes — Datadog DPA | Yes (in DPA) | Yes | Partial review | 2024-Q3 |
| Snowflake (us-east-1) | Analytics warehouse | Panelist IDs, events | Yes | Needed — MISSING | Yes | Not reviewed | OVERDUE |
| SendGrid | Email delivery | Email address, name | Yes — SendGrid DPA | Yes | Yes | Reviewed | 2024-Q2 |
| [New vendor] | [Service] | [Data] | NO — BLOCKING | N/A | NO — BLOCKING | N/A | Never |
```

---

## Pitfalls

**Pitfall 1: Vendor says "GDPR compliant" — no DPA exists.**
"GDPR compliant" is a marketing claim. A DPA is a legal requirement. A vendor can be operationally excellent at protecting data and still not have a DPA with you. The DPA is a contract; it requires execution, not just a policy statement.

**Pitfall 2: The DPA is signed but not for EU data transfers.**
Some vendor standard DPAs do not include SCCs, or include them only for certain service tiers. If EU personal data is going to a US-based vendor, check whether SCCs are in the specific DPA you accepted, not just whether the vendor has SCCs in some version of their documentation.

**Pitfall 3: Not reading the sub-processor list.**
A vendor's DPA may list twenty sub-processors, some of which are in countries with poor data protection. If any sub-processor receives EU personal data without SCCs in their chain, you have a transfer-mechanism gap. This is not automatic just because you signed SCCs with the primary vendor.

**Pitfall 4: Treating SaaS DPA acceptance as permanent.**
Vendors update their DPA terms, add sub-processors, and change data-handling practices. The DPA you accepted two years ago may not reflect current practices. Annual review of material vendor DPAs is not excessive.

**Pitfall 5: The vendor is acting as a controller, not a processor.**
If the analytics vendor uses your users' data to train their own shared model, improve their product for other clients, or build their own insights, they are acting as a controller for those purposes. A processor DPA does not cover this use. If you send data to a vendor under a processor DPA while the vendor is actually acting as a controller, both parties have a GDPR problem.

---

## Terms Used

- **Processor**: A vendor processing personal data on behalf of and under the instructions of the controller.
- **Sub-processor**: A vendor engaged by a processor to assist in providing the service. Must be authorized by the controller.
- **DPA (Data Processing Agreement)**: The contract required by GDPR Article 28 between controller and processor. Specifies the processor's obligations.
- **Service provider (CCPA)**: The CCPA equivalent of a processor. Defined by the written contract restricting use to the contracted service.
- **Article 28 checklist**: The specific requirements a DPA must contain per GDPR Article 28.
- **Breach notification SLA**: The processor's commitment to notify the controller after a breach. GDPR requires "without undue delay."
- **Sub-processor list**: The list of sub-processors a vendor discloses in their DPA. Must be reviewed for compliance gaps.

---

## Going Deeper

**Read:** GDPR Article 28 in full. It is short, specific, and directly translates into DPA checklist items.

**Practice:** Pull the DPA for your three most significant data-handling vendors. Check each one for: SCCs (if applicable), the Article 28 obligations, the sub-processor list, and the breach notification commitment. Find a gap.

**See also:** [../secrets-management/_index.md](../../secrets-management/_index.md) for how vendor API keys and credentials are managed in relation to data access control.

**Bridge to L09 — SOC 2 / ISO 27001:**
DPAs require processors to implement "appropriate technical and organizational security measures" per GDPR Article 32. SOC 2 and ISO 27001 are the frameworks that define what "appropriate" looks like and how to demonstrate it to auditors and enterprise customers. L09 translates those frameworks into engineering controls.
