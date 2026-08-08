# Salesforce Health Cloud — Concepts

> **Who this is for.** An engineer who already builds on Salesforce — Apex, SOQL, LWC, flows, sharing rules, deployment — and has just been dropped into a clinical org. You do not need the platform re-taught. You need to know what the health domain layer adds on top of it, what the clinical nouns mean, and which of your normal instincts become dangerous when the records contain protected health information.
>
> **What this guide is not.** It is not a platform tutorial — for Apex, sharing mechanics, Person Accounts, Shield, and release/API-version behaviour, read [salesforce-platform-development](../salesforce-platform-development/_index.md). It is not a regulatory course — for HIPAA, PHI handling obligations, and the wider healthcare compliance landscape, read [healthcare-telehealth-engineering](../healthcare-telehealth-engineering/_index.md). This guide sits in the seam between them: what the *product* gives you, and what it deliberately does not.
>
> **Naming, up front, because it will confuse you.** Salesforce rebranded the industry cloud line under the Agentforce banner during 2025–2026. The developer guide now renders as the **Agentforce Health Developer Guide**, and third-party catalogues list the product as "Agentforce Health (formerly Salesforce Health Cloud)." **The rename is branding-level.** The docs URL slug, many Salesforce Help page titles, the object and API names, and licence continuity all still say Health Cloud, and Salesforce's own pages use both names interchangeably. Nothing in the API surface changed. Separately, **Data Cloud was renamed Data 360** (announced at Dreamforce 2025, effective around 14 Oct 2025) under the Agentforce 360 umbrella — same product underneath, and it matters here because the modern EHR ingestion story routes through it. This guide says "Health Cloud" throughout and means the product now branded Agentforce Health.

---

## The engineering thesis

Health Cloud is **not an application**. It is a **domain layer**: roughly forty-plus named data models spanning eighty-plus health objects, shipped as standard objects on the core platform, plus a set of configurable UI components and integration templates that assume those objects exist.

That single sentence generates almost every judgment call in this guide. Three consequences dominate:

1. **You are adopting a vocabulary, not a system.** `CareProgram`, `CareProgramEnrollee`, `ClinicalEncounter`, `HealthCondition`, `MedicationRequest` are *nouns Salesforce has already named for you*. The value is not that they do something — most of them do very little on their own — it is that they align with how the industry, and specifically HL7 FHIR, already names things. Adopting them buys you integration compatibility, hireability, and a shared language with clinical stakeholders. Building the equivalent as custom objects buys you a schema nobody else can read.

2. **The clinical data is a projection, not a system of record.** The EHR — Epic, Cerner, athenahealth, whatever the health system runs — is where clinical truth lives and where clinicians document care. Salesforce holds a copy, shaped for engagement, coordination, outreach, and service. Every architecture decision follows from taking that seriously. If you ever find yourself designing Salesforce as the authoritative store for a clinical fact, stop and re-derive the requirement.

3. **The compliance posture is yours, not the product's.** Salesforce will sign a Business Associate Agreement for Health Cloud, and the BAA must be in place before any PHI enters the org. A signed BAA does not make an org compliant. Nothing in the object model automatically encrypts a field, automatically restricts a query, or automatically honours a consent record. The product gives you *places to put the facts* and *platform controls you must configure*. See [healthcare-telehealth-engineering](../healthcare-telehealth-engineering/_index.md) for the obligations themselves.

A fourth theme runs underneath all of it: **the platform layer is where the sharp edges are.** The single most consequential fact of 2026 for a clinical org is not a Health Cloud feature at all. In **Summer '26, API version 67.0**, SOQL, SOSL, DML, and `Database` methods **default to user mode**, enforcing the running user's field-level security and object permissions, and `WITH SECURITY_ENFORCED` is **removed** in favour of `WITH USER_MODE`. Apex written against older API versions that quietly relied on system-mode defaults to read PHI behaves differently once recompiled at v67. In a clinical org that is not a refactor; it is an access-control change to regulated data.

**How to use the ladder.** Rungs 01–03 are orientation and the data model — an evening each, and you stop being lost. Rungs 04–06 are the working surface most projects actually build on. Rungs 07–09 are where clinical orgs differ from every other Salesforce org you have worked in, and deserve slow reading. Rung 10 is the judgment call that gets asked in architecture review, and it has no single right answer.

---

```mermaid
flowchart TD
    subgraph EHR["Clinical system of record"]
        E["EHR<br/>Epic / Cerner / athenahealth"]
    end
    subgraph MW["Integration seam"]
        M["MuleSoft Direct apps,<br/>generic FHIR client,<br/>HL7 v2 to FHIR conversion"]
    end
    subgraph SF["Salesforce org"]
        D["Data 360<br/>(formerly Data Cloud)"]
        HC["Health Cloud domain layer<br/>~40 data models, 80+ standard objects"]
        CORE["Core platform<br/>Accounts, sharing, Apex, Flow, Shield"]
    end
    E -->|"FHIR R4, HL7 v2, C-CDA"| M
    M --> D
    M --> HC
    D --> HC
    HC --> CORE
    CORE --> UI["Patient Card,<br/>Enhanced Health Timeline,<br/>console apps"]
```

---

## Rung 01 — [Beginner] What Health Cloud Actually Adds, and What It Is Not

**Cluster:** Health Cloud as a domain layer of standard objects on core Salesforce. The Agentforce Health rebrand and the Data 360 rename. The distinction between *Agentforce Health* (the rebranded product) and *Agentforce for Health* (a library of prebuilt AI agent skills for providers, payers, public health, and life sciences, announced Feb 2025 and expanded in 2026). Life Sciences Cloud as a separate product, not a Health Cloud edition. The legacy managed package (`HealthCloudGA__`) versus the modern core-platform delivery.

**Handle:** In a kickoff meeting, say what Health Cloud gives you that a well-modelled custom org would not — a FHIR-aligned vocabulary, prebuilt integration templates, and configurable clinical UI — without claiming it gives you compliance, an EHR, or clinical logic. And when a stakeholder or a blog post uses one of the four confusingly adjacent names, correctly identify which product they mean.

Health Cloud started life as a **managed package** in the `HealthCloudGA__` namespace, layered on core Salesforce. Salesforce's own documentation now states that Health Cloud "has gradually moved away from distributing new features through the managed package," building directly on the core platform instead, and that most features and objects in the managed-package section "have newer and better alternatives." **Do not treat that as a deprecation announcement** — no retirement date or end-of-life has been published, and plenty of orgs still run managed-package configuration in production. Treat it as a directional fact with one very practical consequence: **most tutorials and blog posts you will find are describing the old model.**

The specific pattern you must recognise and reject when you meet it in a search result: the old managed-package model where a patient is an *Individual* (an Account plus Contact pairing) and a care plan is a **Case** record with a lookup. Modern Health Cloud uses standard `CarePlan` objects and Person Accounts. If an article tells you to build care plans on Case, it is describing a superseded era.

Four names, four different things — learn the distinctions once:

| Name | What it is |
|---|---|
| **Health Cloud / Agentforce Health** | The industry cloud. Same product, rebranded. API names unchanged. |
| **Agentforce for Health** | A library of prebuilt AI agent skills and actions for health use cases. Not the product rename. |
| **Data Cloud / Data 360** | The data platform, renamed Oct 2025. Increasingly the landing zone for EHR data. |
| **Life Sciences Cloud** | A *separate* product for pharma, biotech, and medtech — patient services, clinical trials, HCP engagement. GA for Customer Engagement since Oct 2025. Patient-services work formerly described as "Health Cloud for life sciences" now largely belongs here. |

**What this means for scoping.** The prebuilt value is in the vocabulary, the integration templates, and the clinical UI components. Anything you were going to write in Apex, you will still write in Apex.

---

## Rung 02 — [Novice] Identity: Patients Are Person Accounts

**Cluster:** Person Accounts as the patient representation. Business accounts for organisations — payers, facilities, provider organisations. Providers and non-clinical staff as either Person Accounts or Contacts. `HealthcareFacility`, `PersonName`, `PersonLanguage`, `Identifier`. Why enabling Person Accounts is a decision with consequences you cannot easily reverse.

**Handle:** Draw the identity layer for a scenario — a patient, her primary care physician, the physician's practice, the payer, and the hospital where she was admitted — and correctly say which of those is a Person Account, which is a business Account, and which is a Contact under a business Account. Then explain to a Salesforce developer who has never used Person Accounts why the patient is not just a Contact.

Health Cloud models **patients as Person Accounts**, and Person Accounts must be turned on in the org — Salesforce documents this specifically as "Turn on Person Accounts in Health Cloud." Person Accounts are a core-platform feature with well-known implications for record types, sharing, triggers, and reporting; those mechanics belong to [salesforce-platform-development](../salesforce-platform-development/_index.md) and are not re-taught here. What matters domain-side is the *shape*:

- **Person Account** — a human who is the subject of care. The patient.
- **Business Account** — an organisation. A payer, a hospital, a provider group, an employer sponsoring a programme.
- **Contact under a business Account** — a person in their organisational role. A benefits coordinator at the payer, an office manager at the practice.
- **Provider** — may be modelled either way depending on whether the provider is being treated as an individual party or as a role within an organisation. Health Cloud's Provider Network Management and Provider Relationship Management data models exist for the network side of this.

The clinical data model then adds satellite objects that exist precisely because healthcare identity is messier than CRM identity. `Identifier` exists because a patient carries many identifiers — medical record numbers per facility, payer member IDs, national identifiers — and none of them is *the* key. `PersonName` exists because names have types, prefixes, use periods, and change. `PersonLanguage` exists because language is a care-delivery fact, not a preference field.

```mermaid
erDiagram
    PERSON_ACCOUNT_PATIENT ||--o{ IDENTIFIER : "has many identifiers"
    PERSON_ACCOUNT_PATIENT ||--o{ PERSON_NAME : "has name records"
    PERSON_ACCOUNT_PATIENT ||--o{ PERSON_LANGUAGE : "has languages"
    PERSON_ACCOUNT_PATIENT ||--o{ CLINICAL_ENCOUNTER : "is subject of"
    PERSON_ACCOUNT_PATIENT ||--o{ HEALTH_CONDITION : "is subject of"
    PERSON_ACCOUNT_PATIENT ||--o{ CARE_PROGRAM_ENROLLEE : "enrols as"
    BUSINESS_ACCOUNT_PAYER_OR_PROVIDER_ORG ||--o{ CONTACT : "employs"
    HEALTHCARE_FACILITY ||--o{ CLINICAL_ENCOUNTER : "hosts"
    CARE_PROGRAM ||--o{ CARE_PROGRAM_ENROLLEE : "enrols"
```

**What this means for the schema.** Do not add an `MRN__c` text field to the patient record. The multi-identifier problem is already modelled; using `Identifier` is what makes cross-system matching tractable later. And do not assume the patient record is the *only* representation of that human in the org — a patient who is also a caregiver for another patient will show up in more than one relationship.

---

## Rung 03 — [Novice] The Clinical Data Model and Its FHIR Alignment

**Cluster:** The FHIR-Aligned Clinical Data Model and its Setup toggle. Alignment to **FHIR v4.0 (R4)** and support for HL7 v2.3 message types. The core clinical objects: `ClinicalEncounter`, `HealthCondition`, `ClinicalServiceRequest`, `MedicationRequest`, `MedicationStatement`, `MedicationAdministration`, `MedicationDispense`, `DiagnosticSummary`, `CareObservation`, `PatientImmunization`, `AllergyIntolerance`, `CarePerformer`, `HealthcareFacility`, `CodeSet`, `CodeSetBundle`. The projection principle.

**Handle:** Given a clinical fact stated in plain English — "she was prescribed metformin," "she is taking metformin," "the pharmacy filled it," "the nurse gave her a dose" — pick the right object every time, and explain why those are four different objects rather than one with a status picklist.

The Clinical Data Model is **built to align with FHIR R4** and is enabled via a Setup toggle named **"FHIR-Aligned Clinical Data Model."** (Confirm the current enablement prerequisites and click path in Salesforce Help before you plan the work — this guide does not describe the steps, and does not claim the toggle is or is not reversible.)

The FHIR alignment is the whole point of the rung. FHIR draws distinctions that CRM modelling instinct wants to collapse, and it draws them because clinicians and safety systems need them:

| Object | The fact it records |
|---|---|
| `MedicationRequest` | A prescriber ordered a medication. An intent. |
| `MedicationStatement` | A record that the patient is (or reports being) on a medication. Possibly self-reported. |
| `MedicationDispense` | A pharmacy supplied it. |
| `MedicationAdministration` | A dose was actually given to the patient. |
| `HealthCondition` | A diagnosis or problem, with clinical and verification status. |
| `ClinicalEncounter` | An interaction between patient and provider — a visit, an admission, a call. |
| `CareObservation` | A measurement or finding — vitals, lab values, scores. |
| `DiagnosticSummary` | A report interpreting observations. |
| `AllergyIntolerance` | A risk of adverse reaction to a substance. |
| `ClinicalServiceRequest` | An order for a service, procedure, or investigation. |
| `CarePerformer` | Who did the thing, in what role. |
| `CodeSet` / `CodeSetBundle` | The terminology layer — the codes clinical values are drawn from. |

**Terminology is not decoration.** Clinical data is coded — conditions, procedures, observations, medications all carry codes from external code systems, and `CodeSet`/`CodeSetBundle` exist so that a value can be carried with its system and version rather than as a bare string. An architecture that stores "Type 2 diabetes" as free text has thrown away the only thing that makes the record interoperable.

**The projection principle, stated plainly.** These objects are designed to be **populated from an EHR through integration middleware**. Salesforce is the engagement and coordination layer; it holds a shaped copy. Two rules fall out of that, and they are the rules you will actually be defending in design review:

- **Never present a Salesforce clinical record as authoritative.** If a clinician needs the truth, they go to the EHR. Your UI should not invite the opposite belief.
- **Every clinical object needs provenance and freshness.** Where did this come from, when was it synced, what happens when the source changes it. Design that in at rung 03, not at go-live.

---

## Rung 04 — [Intermediate] Care Programs and Enrolment

**Cluster:** `CareProgram` and the Care Program Management model — `CareProgramEnrollee`, `CareProgramEnrollmentCard`, `CareProgramProduct`, `CareProgramTeamMember`, `CareProgramEligibilityRule`, `EnrollmentEligibilityCriteria`, `CareProgramGoal`, `CareProgramProvider`, `CareProgramCampaign`, `CareProgramEnrolleeProduct`, `CareProgramPlanTemplate`. The enrolment lifecycle and its junction record. Where the model touches core CRM — Lead, Campaign, Product, Survey Invitation, Service Appointment, Task, User, Work Type.

**Handle:** Model an employer-sponsored wellness programme end to end — eligibility rules, a campaign that sources candidates, enrolment, the care team assigned to each enrollee, the goals tracked, the products or services delivered — using the standard objects and without inventing a custom junction. Then explain why `CareProgramEnrollee` is the record everything else hangs off.

A **`CareProgram`** represents a set of activities offered to participants — therapy programmes, financial assistance, education, wellness and fitness — typically offered by an employer or an insurer. It is the most CRM-shaped part of Health Cloud, and that is why it is the part most projects actually build on: it is where clinical concerns meet marketing, service, scheduling, and product.

**`CareProgramEnrollee` is the junction that represents a participant enrolled in a programme**, and it is the load-bearing record of the whole model. Almost everything programme-specific about a person — their team, their products, their enrolment card, their progress — attaches to the enrollee rather than to the patient. This is deliberate and correct: a person may be enrolled in several programmes with different teams and different consent, and programme-scoped facts must not leak between them.

> The exact lookup field on `CareProgramEnrollee` that points at the Person Account is not documented in the sources this guide was built from. Check the object reference in your own org's schema browser before writing code against it — do not assume the field name.

```mermaid
stateDiagram-v2
    [*] --> Candidate
    Candidate --> Screened : "eligibility rules evaluated"
    Screened --> Ineligible : "criteria not met"
    Screened --> Enrolled : "CareProgramEnrollee created"
    Enrolled --> Active : "care team assigned, goals set"
    Active --> Paused : "participant opts out temporarily"
    Paused --> Active
    Active --> Completed : "programme goals met"
    Active --> Withdrawn : "participant leaves"
    Ineligible --> [*]
    Completed --> [*]
    Withdrawn --> [*]
```

**The CRM seam is the interesting part.** Candidates arrive as Leads or through a Campaign. Eligibility is expressed through `CareProgramEligibilityRule` and `EnrollmentEligibilityCriteria` rather than in Apex. Services delivered map to Product and `CareProgramProduct`. Follow-up uses Task, Service Appointment, and Work Type — meaning **field service and scheduling machinery is available to a care programme without you building it.** Assessments reach participants as Survey Invitations. An engineer who reaches for custom objects here is rebuilding a model that already ships.

**Do not confuse programme enrolment with care management.** Health Cloud also has an **Integrated Care Management** data model, distinct from Care Program Management. This guide does not enumerate its objects — the authoritative object list was not verifiable when this was written, so treat the Integrated Care Management inventory as something to read out of the current developer guide rather than from memory or from a blog.

---

## Rung 05 — [Intermediate] The 360 View Is Assembled, Not Shipped

**Cluster:** The **Patient Card**, configured from the Health Cloud Lightning Admin app (Patient Card Configuration → New). The **Enhanced Health Timeline** as a Lightning component with explicitly configured object participation. The Timeline and Unified Health Scoring data models. Console app design for care coordinators.

**Handle:** When a stakeholder says "we want a 360 view of the patient," decompose that request into the specific components and the specific objects each one must surface — and push back on the implicit assumption that a single screen can be everything to everyone.

There is no monolithic "patient 360" screen you switch on. The 360 view is **assembled from configurable components**, and the assembly is the design work.

The **Patient Card** is configured in the Health Cloud Lightning Admin app: Patient Card Configuration → New. It is the at-a-glance summary — what a user must see about this person before doing anything. The **Enhanced Health Timeline** is a Lightning component you place on a record page, and **which objects appear on it is explicitly configured**. That configuration is a clinical decision disguised as an admin task: a timeline showing every `CareObservation` is unreadable, a timeline missing `AllergyIntolerance` is unsafe.

```mermaid
flowchart LR
    subgraph Sources["Objects feeding the view"]
        A["Person Account<br/>demographics, identifiers"]
        B["HealthCondition,<br/>AllergyIntolerance"]
        C["ClinicalEncounter,<br/>CareObservation"]
        D["MedicationRequest,<br/>MedicationStatement"]
        E["CareProgramEnrollee,<br/>programme status"]
        F["Cases, Tasks,<br/>Service Appointments"]
    end
    A --> PC["Patient Card<br/>(admin-configured)"]
    B --> PC
    B --> TL["Enhanced Health Timeline<br/>(configured object set)"]
    C --> TL
    D --> TL
    E --> REL["Related lists /<br/>custom LWC"]
    F --> REL
    PC --> PAGE["Record page for the care coordinator"]
    TL --> PAGE
    REL --> PAGE
```

**Design for the role, not for the patient.** A care coordinator, an intake agent, a pharmacist, and a benefits specialist need genuinely different first screens. The temptation is one page with everything and component visibility rules; the better answer is usually distinct app + page assignments per persona. This also has a compliance dimension you will meet at rung 08 — the less PHI a role sees by default, the smaller your minimum-necessary problem.

**Performance is a real constraint here**, because a 360 view is by construction a fan-out of queries across many objects for one record. The techniques are core-platform techniques; see [salesforce-platform-development](../salesforce-platform-development/_index.md). What is domain-specific is that you cannot solve it by showing less clinically important data — the safety-relevant items are non-negotiable, so the trimming has to happen elsewhere.

---

## Rung 06 — [Intermediate] The EHR Seam: FHIR, HL7, and Where Data Actually Lands

**Cluster:** Supported standards — **FHIR R4, HL7 v2, HL7 CDS Hooks 2.0, C-CDA, Da Vinci PAS**. Salesforce's two named native FHIR APIs. **MuleSoft Direct** integration apps. The older **MuleSoft Accelerator for Healthcare** with Patient 360 reference implementations against Epic and Cerner, and an HL7 v2 to FHIR converter template. The architectural signal that newer apps land data in Data 360 rather than directly in Health Cloud objects.

**Handle:** Sketch the integration architecture for a new clinical org — which standard carries which payload, which prebuilt app (if any) applies, where the data lands first, and what has to happen before it reaches a Health Cloud object — and be honest about which parts are prebuilt versus which you are writing.

Salesforce ships **two named FHIR APIs** for Health Cloud: the **FHIR Questionnaire API** (FHIR-compliant `Questionnaire` and `QuestionnaireResponse` against assessments modelled in Salesforce) and the **FHIR Prior Authorization Submission API v1.0**, aligned to HL7 **Da Vinci Prior Authorization Support**. Those are the confirmed native FHIR endpoints.

> **Do not repeat the vendor-blog claim** that Health Cloud offers a broad "HL7 FHIR-compliant inbound API library" or a general-purpose inbound FHIR R4 server accepting arbitrary resource reads and writes. That claim did not come from Salesforce documentation. If an architecture depends on it, verify it against current Salesforce docs before committing — otherwise assume the general FHIR ingress is *your* middleware's job.

**MuleSoft Direct** is the documented prebuilt EHR path. The published app list is worth reading as a map of what Salesforce considers the standard health integration problems:

- Bulk Claims Data Ingestion into Data Cloud
- Bulk Data Ingestion from an EMR into Data Cloud
- C-CDA Document Extraction and Ingestion into Data Cloud
- EMR Workflow Integration Using Clinical Decision Support Hooks
- Claims (Blue Button) Synchronization with Health Cloud and Data Cloud
- Event-Based Ingestion into Health Cloud
- FHIR System Integration in Real Time Using Generic FHIR Client
- FHIR Subscription for Utilization Management
- EMR Synchronization with Health Cloud
- Prior Authorization EMR Retrieval / Prior Authorization Claim Submission
- QHIN (Kno2) Integration
- athenahealth Integration Client

Separately, the older **MuleSoft Accelerator for Healthcare** provides Patient 360 reference implementations with HL7 v2 and FHIR R4 options against **Epic and Cerner**, plus an HL7 v2 to FHIR converter template based on the HL7 v2-to-FHIR Implementation Guide. That converter matters more than it sounds: a great deal of real hospital traffic is still HL7 v2 messaging, and the Clinical Data Model supports HL7 v2.3 message types for exactly that reason.

**Read the app list for the architectural signal.** Most of the newer apps land data in **Data Cloud / Data 360**, not directly in Health Cloud objects. That is the direction of travel: bulk clinical and claims data goes to the data platform, and Health Cloud objects hold the subset that operational users act on.

> **Unresolved and consequential:** whether Data 360 is BAA-covered for PHI, and whether a Health Cloud BAA extends to it, to Agentforce, or to Einstein/LLM features, was not confirmed for this guide. **Do not assume PHI may be placed in Data 360 or processed by an Agentforce agent under your existing BAA.** Get that answered in writing by whoever owns the Salesforce contract before you design an ingestion path through it. This is a contract question, not an engineering one, and it is the kind of question that invalidates an architecture late if you defer it.

```mermaid
sequenceDiagram
    participant EHR as EHR (Epic/Cerner)
    participant MW as MuleSoft integration app
    participant D360 as Data 360
    participant HC as Health Cloud objects
    participant U as Care coordinator
    EHR->>MW: HL7 v2 message or FHIR R4 resource
    MW->>MW: map and convert to target shape
    MW->>D360: bulk clinical and claims ingestion
    MW->>HC: event-based sync of operational subset
    D360->>HC: harmonized data surfaced for action
    U->>HC: opens patient record
    HC-->>U: timeline and card assembled from the projection
    Note over HC,U: Salesforce shows a copy, the EHR remains the source of truth
```

---

## Rung 07 — [Advanced] Clinical Versus Non-Clinical Workflows

**Cluster:** Where the clinical boundary sits in a Salesforce org. Utilization Management, Benefits Verification, Pharmacy Benefits Verification, Coverage Requirement Discovery, Provider Network Management, Health Insurance, Social Determinants, Patient Segmentation, Home Health, Remote Monitoring and Device Registration, Disease Surveillance, Crisis Support Center Management, Financial Assistance Program, Intelligent Document Automation, Health Assessments, Electronic Signatures. Why most Health Cloud work is legitimately non-clinical, and why the distinction changes your review bar.

**Handle:** Given a backlog of twenty requirements, sort them into clinical and non-clinical, justify each call, and state what the clinical ones need that the non-clinical ones do not — different review, different testing, different failure analysis, different stakeholders signing off.

The forty-plus data models are not all clinical. A large share of the surface area is **administrative healthcare**: eligibility, benefits, coverage, prior authorisation, provider networks, financial assistance, document handling, outreach and segmentation. Those are recognisably CRM, service, and operations problems that happen to sit in a healthcare context.

The distinction is not academic. It sets your engineering bar:

| | Non-clinical | Clinical |
|---|---|---|
| Example | Benefits verification, provider directory upkeep, programme outreach | Surfacing an allergy list, showing current medications, driving a care intervention |
| Failure mode | Rework, cost, annoyance | Patient harm |
| Review | Normal code review | Clinical stakeholder sign-off on what is displayed and how |
| Testing | Functional | Functional, plus explicit tests for stale, missing, and partial data |
| Display rule | Show your best guess | Show absence as absence, never as "none" |

That last row is the one engineers get wrong. **In clinical display, an empty result and "no known allergies" are different facts**, and rendering the first as the second is a safety defect. Similarly, a medication list that failed to sync must say so rather than render an incomplete list silently. This is the same discipline as never displaying an unknown cost basis as zero in a financial system — but with a worse consequence.

**Decision support deserves particular care.** Health Cloud's supported standards include **CDS Hooks 2.0**, and MuleSoft Direct ships an EMR workflow integration app using clinical decision support hooks. Anything that surfaces a recommendation into a clinician's workflow is a category of software that carries regulatory weight; that is a question for [healthcare-telehealth-engineering](../healthcare-telehealth-engineering/_index.md) and for your compliance function, and it is not one an engineer should answer alone.

---

## Rung 08 — [Advanced] Consent, PHI, and How the Sharing Model Expresses Care Relationships

**Cluster:** The core Salesforce **Consent Data Model** — global consent, engagement channel consent, contact point consent, data use purpose. `ContactPointTypeConsent`. Authorization forms with an **Is Signature Required** flag and multiple text versions per language, region, and situation. **Care team–based sharing**: visibility limited to assigned care team members, layered with record-level sharing rules partitioning by facility, region, or business unit. Care team members as internal users, external providers, or relatives. The v67 user-mode default as an access-control change to PHI.

**Handle:** Design the access model for a multi-facility provider org — a patient's record visible to her assigned care team, partitioned so that clinicians at one facility do not see another facility's patients by default, with an auditable break-glass path — and separately design how a marketing message checks consent before it sends. Then articulate why those are two different problems that people constantly conflate.

**Consent and access control are not the same thing, and Health Cloud does not merge them.**

**Consent** uses the **core Salesforce Consent Data Model**, not a Health-Cloud-specific one. It operates at four levels: global consent, engagement channel consent, contact point consent, and data use purpose. `ContactPointTypeConsent` holds channel-type consent — email, phone. Authorization forms support an **Is Signature Required** flag, and a single form can carry multiple text versions for different languages, regions, and situations, which is exactly what a real consent programme needs. The mechanics are platform mechanics; see [salesforce-platform-development](../salesforce-platform-development/_index.md).

> **The critical caveat.** Nothing verified for this guide says Health Cloud **enforces** consent automatically. Do not assume consent records gate record access, API reads, or outbound messages without explicit configuration or code. **Treat consent as a data model you are obliged to honour, not as an enforcement engine.** If your design relies on the platform stopping a message, prove that it does, in your org, with a test.

**Access control** is a separate stack. The Health Cloud pattern is **care team–based sharing**: record visibility limited to assigned care team members, layered with record-level sharing rules that partition by facility, region, or business unit. Care team members may be internal Salesforce users, external providers, or relatives — which is why this cannot be modelled as role hierarchy alone; a patient's daughter is not in your role hierarchy.

> **What this guide will not tell you: the mechanism.** Whether care team sharing is implemented with Apex managed sharing, sharing sets, a particular `__Share` object, or a specific sharing reason was **not verifiable**. Secondary sources support only the *behaviour*. Before you build on it, open your org and determine the actual mechanism empirically — because whether it is manual, Apex managed, or criteria-based determines recalculation cost, deployability, and whether an ownership change silently drops access. Likewise, whether `CareTeam` and `CareTeamMember` are standard objects, managed-package objects, or both, and how they relate to `CareProgramTeamMember`, is unresolved; verify against your own schema rather than a blog post.

```mermaid
flowchart TD
    Q1{"Is the question<br/>who may see this record?"} -->|yes| ACC["Access control path"]
    Q1 -->|no| Q2{"Is the question<br/>may we contact this person<br/>for this purpose?"}
    Q2 -->|yes| CON["Consent path"]
    Q2 -->|no| OTHER["Neither, likely a<br/>minimum-necessary<br/>data-design question"]
    ACC --> A1["Org-wide defaults: private"]
    A1 --> A2["Partition by facility / region /<br/>business unit via sharing rules"]
    A2 --> A3["Grant to assigned care team members<br/>(verify the mechanism in your org)"]
    A3 --> A4["External providers and relatives<br/>are not in the role hierarchy"]
    A4 --> A5["Break-glass path must be<br/>explicit and audited"]
    CON --> C1["Which of the four levels?<br/>global, channel, contact point, purpose"]
    C1 --> C2["ContactPointTypeConsent<br/>for channel type"]
    C2 --> C3["Authorization form version<br/>matching language and region"]
    C3 --> C4["Your code must check it,<br/>do not assume enforcement"]
```

**The v67 fact belongs here.** With SOQL, SOSL, DML, and `Database` methods defaulting to **user mode** in API v67.0, and `WITH SECURITY_ENFORCED` **removed** in favour of `WITH USER_MODE`, Apex that previously read PHI in system mode may now return fewer rows or fewer fields once recompiled at the new version. In a clinical org this cuts both ways: it is a genuine tightening in your favour, *and* it is a behaviour change in code that touches regulated data, so it needs the testing you would give a migration rather than the testing you would give a version bump.

---

## Rung 09 — [Advanced] Audit, Retention, and Operating a Clinical Org at Volume

**Cluster:** The shared-responsibility posture and the **BAA** as a precondition. Encryption at rest as included, versus **Shield Platform Encryption** for field-level encryption of specific PHI fields. **Event Monitoring** for who accessed what, from where, when. **Field Audit Trail**: up to **200 tracked fields per object**, archival into the **`FieldHistoryArchive`** big object, governed by a per-object **`HistoryRetentionPolicy`**, with defaults of archive after **18 months in production** and **1 month in sandbox**, archived data retained **10 years** (configurable 0–10 years per object), and archived rows removed from the History related list once copied. Contrast with plain Field History Tracking as the non-Shield baseline.

**Handle:** Given a retention and auditability requirement from a compliance officer, translate it into a concrete configuration — which fields are tracked, what `HistoryRetentionPolicy` each object carries, what Event Monitoring is collected and where it goes, which fields are Shield-encrypted and what that costs you in filtering and search — and be able to say plainly which parts of the requirement the platform does not satisfy.

**A signed BAA is a precondition, not an achievement.** Salesforce will sign a Business Associate Agreement for Health Cloud, and it must be in place before PHI enters the org. It does not make the org compliant. The obligations themselves belong to [healthcare-telehealth-engineering](../healthcare-telehealth-engineering/_index.md); what belongs *here* is the mapping from obligation to platform control.

| Obligation, roughly | Platform control | Sharp edge |
|---|---|---|
| Data encrypted at rest | Included with the platform | Does not give you field-level control |
| Specific PHI fields encrypted | **Shield Platform Encryption** | Add-on. Constrains filtering, sorting, and search on encrypted fields — design queries around it, not after it |
| Who accessed what, when, from where | **Event Monitoring** | Log data has its own retention and needs somewhere to go and someone to read it |
| Long-horizon change history | **Field Audit Trail** | Shield add-on; archived rows leave the History related list |
| Minimum necessary access | Sharing model + user mode (rung 08) | Enforcement is yours to configure and test |

**Field Audit Trail is the piece engineers under-plan.** It raises tracked fields to **up to 200 per object**, archives history into the **`FieldHistoryArchive` big object**, and is governed per object by a **`HistoryRetentionPolicy`**. Defaults: archive after **18 months in production**, **1 month in sandbox**, and retain archived data for **10 years**, configurable 0–10 years per object. Once rows are copied to the archive they **disappear from the History related list** — which means any UI or report your users rely on for "what changed" must be built with the archive in mind, or it will silently start returning less after eighteen months. Big object query characteristics are their own discipline; treat archived history as a different access pattern, not as a longer table.

Plain **Field History Tracking** is the non-Shield baseline. Knowing where that baseline ends is how you tell a compliance officer honestly whether the org already meets a requirement or needs an add-on purchase.

> **On volume numbers.** This guide deliberately quotes none. Object record ceilings, big object query behaviour, skinny table applicability, and Data 360 ingestion throughput in a clinical org were not verified here. Get current numbers from Salesforce for your edition and your contract before you design around them — and be suspicious of any architecture whose viability depends on a limit you read in a blog post.

**The operational posture that actually matters.** Clinical orgs accumulate more history per record than commercial orgs, keep it longer, and are asked about it under adversarial conditions. Design for the audit request you will receive in year three, not the demo you are giving next month. Concretely: know, before go-live, how you would answer "who viewed this patient's record between these dates," and whether the answer requires Event Monitoring you have not bought.

---

## Rung 10 — [Architect] Health Cloud or Core Objects: Making the Call and Owning It

**Cluster:** The genuine tradeoff. What adopting the domain layer costs and buys. Where custom objects on core Salesforce are the honest answer. Managed-package-era inheritance in an existing org. Rebrand and product-boundary churn as an architectural risk. Sequencing an adoption so the irreversible decisions come last where possible.

**Handle:** Walk into an architecture review with a health-adjacent product and defend either answer — adopt Health Cloud, or build on core objects — on the merits of *this* org, this data, this team, and this contract. Change your mind when the facts change. Name the decisions that are hard to reverse and say when each must be made.

There is no default answer. Here is the honest shape of it.

**Adopt Health Cloud when:**

- You exchange clinical data with EHRs, payers, or HIEs. FHIR alignment is the whole ballgame; a custom schema means writing and maintaining the mapping layer forever.
- You need more than one of the shipped domains — care programmes *and* utilization management *and* provider networks. The marginal cost of the second and third is near zero; the marginal cost of the second and third custom domain is not.
- Prebuilt integration templates map to your actual sources. A MuleSoft Direct app that matches your EMR is real delivered work.
- You want to hire people who already know the vocabulary, and you want your model to survive the team that built it.
- Your clinical UI needs — patient card, timeline — are close to what ships. Rebuilding a configurable timeline is a project.

**Build on core objects when:**

- Your product is health-*adjacent* rather than clinical. Scheduling, billing, member service, or an employer wellness app that never holds a diagnosis may not need eighty objects and their configuration surface.
- You hold no PHI, and can credibly keep it that way. This is a much stronger reason than it first appears — it changes your compliance posture, your contract, and your hiring.
- The domain models you would use are the ones this guide flagged as unresolved. If the load-bearing objects for your use case are ones whose behaviour you cannot verify from documentation, that is a real risk with a real cost.
- Your org already has significant managed-package-era investment and the migration cost dominates. "Superseded" is not "must migrate this year." There is no published retirement date — do not let anyone tell you there is.

**The decisions that are expensive to reverse.** Rank your sequencing by this, not by feature order:

```mermaid
flowchart TD
    S1["1. BAA scope confirmed in writing<br/>including Data 360 and Agentforce"] --> S2
    S2["2. Person Accounts enabled?<br/>org-shaping, treat as one-way"] --> S3
    S3["3. Health Cloud vs core objects<br/>for the clinical domain"] --> S4
    S4["4. FHIR-Aligned Clinical Data Model<br/>verify prerequisites before enabling"] --> S5
    S5["5. Sharing architecture<br/>mechanism verified empirically"] --> S6
    S6["6. Integration topology<br/>Data 360 landing vs direct to objects"] --> S7
    S7["7. Shield and Field Audit Trail<br/>purchased and configured"] --> S8
    S8["8. UI assembly per persona"]
    S1 -.->|"if unanswered, everything<br/>downstream is provisional"| S6
```

**Three architect-level judgments worth stating explicitly.**

*First: the naming churn is a risk signal, not just an annoyance.* Health Cloud became Agentforce Health, Data Cloud became Data 360, and patient-services scope migrated to Life Sciences Cloud — all inside roughly a year. Product boundaries in this portfolio are moving. Depend on **object and API names**, which stayed stable through all of it, and be sceptical of architectures that depend on a product boundary staying where it is today.

*Second: refuse to design PHI into anything whose coverage you have not confirmed.* The unresolved BAA scope around Data 360, Agentforce, and Einstein/LLM features is the single most likely thing to invalidate a 2026 clinical architecture late. An architect's job here is to convert that from a technical unknown into a contractual answer, in writing, before the ingestion path is built. Being the person who asked early is cheap; being the person who asked at UAT is not.

*Third: adopt the vocabulary even when you customise.* The worst outcome is not "we used Health Cloud and it was heavy," nor "we built custom and it was work." It is a hybrid where half the model uses FHIR-aligned standard objects and half uses custom objects that mean almost-but-not-quite the same thing, with no documented boundary. If you extend, extend *from* the standard objects and write down where the line is. The line, written down, is worth more than either choice.

---

## Where to go next

- [rubric.md](./rubric.md) — self-rate against these ten rungs.
- [dictionary.md](./dictionary.md) — the vocabulary, including the four confusable product names.
- [salesforce-platform-development](../salesforce-platform-development/_index.md) — Apex, sharing mechanics, Person Accounts, Shield, API versions and release behaviour.
- [healthcare-telehealth-engineering](../healthcare-telehealth-engineering/_index.md) — HIPAA, PHI obligations, and the regulatory landscape this guide deliberately defers to.
- [data-modeling](../data-modeling/_index.md) and [domain-driven-design](../domain-driven-design/_index.md) — for rungs 03 and 10, where the real modelling arguments happen.
- [authorization](../authorization/_index.md) and [permissions-in-practice](../permissions-in-practice/_index.md) — for rung 08.
- [data-privacy-pii-lifecycle](../data-privacy-pii-lifecycle/_index.md) — for rung 09 retention thinking.
