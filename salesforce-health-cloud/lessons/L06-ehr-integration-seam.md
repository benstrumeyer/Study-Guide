# The EHR Seam: FHIR, HL7, and Where Data Actually Lands

> Supported standards, the two confirmed native FHIR APIs, MuleSoft Direct apps, the Accelerator for Healthcare, and the Data 360 landing-zone signal.

**Tier:** Intermediate
**Lesson handle:** L06-ehr-integration-seam

## Intuition

Think of an EHR (Epic, Cerner, athenahealth, whatever a given care organization runs) as a foreign country with its own currency, language, and customs office. Health Cloud is a different country. Nothing crosses the border in its native form — it goes through a customs process that translates currency, checks paperwork, and stamps it before it's allowed to enter. That customs process is the integration seam this lesson is about.

The mistake newcomers make is picturing Health Cloud as if it directly opens the EHR's front door and reads records off the shelf. It doesn't. Nothing in the confirmed record supports that picture. What's confirmed is narrower and more interesting: a small number of purpose-built doors (two named FHIR APIs), a documented set of prebuilt customs agents (MuleSoft Direct integration apps) who each know how to process a specific kind of shipment, an older but still-standing customs house (the MuleSoft Accelerator for Healthcare) built specifically for the two biggest trading partners (Epic and Cerner), and a pattern where an increasing share of the traffic gets warehoused at a border depot (Data Cloud, now Data 360) before anyone in Health Cloud ever looks at it.

And then there's the one door that matters more than any technical fact in this lesson: who is legally allowed to bring PHI across that border at all, and under what contract. That door is currently locked, and nobody handed you a key in this research. You'll need to go get one before you build anything real.

## What's actually happening

### The standards that carry the payload

Five standards are confirmed as the integration surface for Health Cloud:

- **FHIR R4** — the modern, resource-based clinical data exchange standard (patients, conditions, medications, observations, etc. as structured resources). This is the standard the Clinical Data Model (see L03) was built to align with.
- **HL7 v2** — the older pipe-delimited messaging standard that most hospital systems still emit for real-time clinical events (admit/discharge/transfer, lab results, orders). HL7 v2 predates FHIR by decades and is still the workhorse of live hospital messaging even in 2026.
- **HL7 CDS Hooks 2.0** — a standard for triggering clinical decision support at specific points in an EHR's workflow (e.g., when a clinician is about to place an order). This is a hook-based, event-driven standard, not a bulk data-transfer one.
- **C-CDA** (Consolidated Clinical Document Architecture) — a document-based standard (think: a structured, computable version of a discharge summary or continuity-of-care document), commonly used for record exchange between organizations.
- **Da Vinci PAS** (Prior Authorization Support) — an HL7 implementation guide, part of the Da Vinci project, specifically for the prior-authorization workflow between providers and payers.

Notice these five standards are not interchangeable — they carry different shapes of data for different purposes. A CDS Hooks call is not going to move a patient's full medication history; a C-CDA document is not going to fire in real time when a nurse enters a vital sign. Matching the standard to the job is the actual skill here, not memorizing the list.

### The two confirmed native FHIR APIs

Salesforce ships exactly two named FHIR-compliant APIs as part of Health Cloud itself:

1. **FHIR Questionnaire API for Health Cloud.** This exposes `Questionnaire` and `QuestionnaireResponse` — the two FHIR resources for structured assessments — over data that is modeled inside Salesforce. In plain terms: if you've built a health risk assessment, an intake form, or a screening tool inside Health Cloud, this API lets an outside FHIR-aware system read the questionnaire definition and post back a filled-in response using standard FHIR shapes, instead of a Salesforce-proprietary format.

2. **FHIR Prior Authorization Submission API for Health Cloud v1.0.** Aligned to the Da Vinci PAS implementation guide. This is the API used when a submission for prior authorization needs to move in a FHIR-standard shape, consistent with how payers and clearinghouses increasingly expect PAS traffic to look.

That's it. That's the full confirmed list. **Do not repeat, cite, or imply that Health Cloud offers a broad, general-purpose inbound FHIR R4 server** — something that would let an external system read or write arbitrary FHIR resource types (Patient, Encounter, Condition, Observation, and so on) directly against Health Cloud data. A vendor blog made that broader claim, but it is not something Salesforce's own documentation confirms, and it directly contradicts the specific, narrow, named-API pattern that Salesforce actually documents. When you see marketing language like "FHIR-compliant inbound API library" applied to Health Cloud, treat it as unverified until you find the specific resource types and endpoints named in Salesforce's own docs.

Why does Salesforce ship only two named FHIR APIs rather than a general server? The confirmed record doesn't say, but the shape of the rest of the integration story (below) is consistent with an answer: Salesforce's architecture increasingly routes bulk clinical data through Data Cloud/Data 360 rather than exposing Health Cloud objects themselves as a general FHIR endpoint. The Questionnaire and Prior Auth APIs are narrow, specific workflows where FHIR-native surface makes sense; broad object access goes through a different door.

### The prebuilt path: MuleSoft Direct integration apps

For everything else, the documented, prebuilt path is a named catalog of **MuleSoft Direct integration apps** — pre-packaged connectors built for specific integration jobs. The confirmed list:

- Bulk Claims Data Ingestion into Data Cloud
- Bulk Data Ingestion from an EMR into Data Cloud
- C-CDA Document Extraction and Ingestion into Data Cloud
- EMR Workflow Integration Using Clinical Decision Support Hooks
- Claims (Blue Button) Synchronization with Health Cloud and Data Cloud
- Event-Based Ingestion into Health Cloud
- FHIR System Integration in Real Time Using Generic FHIR Client
- FHIR Subscription for Utilization Management
- EMR Synchronization with Health Cloud
- Prior Authorization EMR Retrieval
- Prior Authorization Claim Submission
- QHIN (Kno2) Integration
- athenahealth Integration Client

Read that list closely and a pattern jumps out immediately: count how many say "into Data Cloud" versus "with Health Cloud" versus straight "into Health Cloud." Bulk data — claims, EMR extracts, C-CDA documents — mostly lands in Data Cloud/Data 360. Only a minority of the named apps write directly into Health Cloud objects, and those tend to be either event-based/real-time (Event-Based Ingestion, FHIR Subscription, CDS Hooks) or narrowly scoped (Prior Authorization). This is the single most important architectural fact in this lesson, and it's covered as its own subsection below.

### The older path: MuleSoft Accelerator for Healthcare

Separate from the Direct apps catalog, there's an older, still-standing offering: the **MuleSoft Accelerator for Healthcare**. It provides **Patient 360 reference implementations** — pre-built integration templates — specifically against **Epic** and **Cerner**, offered in both HL7 v2 and FHIR R4 flavors. It also includes an **HL7 v2-to-FHIR converter template**, based on the published HL7 v2-to-FHIR Implementation Guide (a real, industry-standard mapping effort, not a Salesforce invention).

Practically, this matters because a huge share of real-world hospital data still arrives as HL7 v2 messages (ADT feeds, lab results, orders) even in organizations that have also adopted FHIR for newer integrations. The Accelerator's converter template exists because "just require everyone to send FHIR" is not how the actual provider landscape works in 2026 — Epic and Cerner between them cover the overwhelming majority of U.S. hospital EHR market share, and both still speak HL7 v2 heavily alongside FHIR.

### The architectural signal: Data 360 is the landing zone

Put the MuleSoft Direct app list next to the platform rebrand fact from earlier in this guide (Data Cloud renamed to Data 360, under the Agentforce 360 umbrella) and a clear signal emerges: **the newer integration apps are increasingly built to land bulk EHR data in Data Cloud/Data 360, not directly in Health Cloud's clinical objects.**

Think of it like a shipping port with a bonded warehouse. Bulk containers off the boat (bulk EMR extracts, claims files, C-CDA documents) go into the bonded warehouse first — inspected, staged, harmonized — before anything gets released into the country's regular retail supply chain (Health Cloud's clinical objects, the ones that back the Patient Card and Timeline from L05). Only specific, narrower categories of traffic — real-time events, subscriptions, prior-auth submissions — get expedited straight through to the retail shelves.

This has a real consequence for how a coordinator or care team member experiences the data: what they see in Health Cloud's UI (the assembled 360 view from L05) is not necessarily a live mirror of the EHR. It may be a **projection of a projection** — EHR to Data 360 to Health Cloud objects, if and when that second hop happens at all, or EHR to Data 360 with Health Cloud consuming it in place without ever copying it into Health Cloud's own object model. The exact mechanics of that second hop (does it always happen? on what schedule? which objects?) are not confirmed here and depend on how a given org configures its MuleSoft flows — don't assume a specific cadence or completeness.

## The workflow (copy this)

This is the decision process for choosing how to move clinical data across the EHR seam, in the order you should actually ask these questions.

```mermaid
flowchart TD
    Start(["New EHR integration need"]) --> Q1{"Does one of the named<br/>MuleSoft Direct apps<br/>already match this job?"}
    Q1 -->|"Yes"| Direct["Use the prebuilt MuleSoft<br/>Direct app for that job<br/>(e.g. Bulk EMR Ingestion,<br/>CDS Hooks Workflow,<br/>Prior Auth Submission)"]
    Q1 -->|"No"| Q2{"Is the source system<br/>Epic or Cerner, and do you<br/>need a Patient 360<br/>reference implementation?"}
    Q2 -->|"Yes"| Accelerator["Use the MuleSoft<br/>Accelerator for Healthcare<br/>(HL7 v2 or FHIR R4 flavor)"]
    Q2 -->|"No"| Q3{"Is the source emitting<br/>HL7 v2 messages that need<br/>to become FHIR resources?"}
    Q3 -->|"Yes"| Converter["Use the HL7 v2-to-FHIR<br/>converter template<br/>(from the Accelerator)"]
    Q3 -->|"No"| Q4{"Is this a narrow, well-defined<br/>workflow already covered by<br/>a named native API -<br/>assessments or prior auth?"}
    Q4 -->|"Yes, assessments"| QAPI["Use the FHIR Questionnaire<br/>API for Health Cloud"]
    Q4 -->|"Yes, prior auth"| PAAPI["Use the FHIR Prior<br/>Authorization Submission<br/>API v1.0 - Da Vinci PAS"]
    Q4 -->|"No, it's bespoke"| Generic["Build with the Generic<br/>FHIR Client integration app<br/>as your real-time custom path"]

    Direct --> Landing{"Where does this<br/>app land data?"}
    Accelerator --> Landing
    Converter --> Landing
    Landing -->|"Most bulk/EMR apps"| DataCloud["Data Cloud / Data 360<br/>(landing zone, staged)"]
    Landing -->|"Event/subscription apps"| HCObjects["Health Cloud objects<br/>directly"]

    DataCloud -.->|"org-configured,<br/>not guaranteed"| HCObjects

    style QAPI fill:#1f6feb,color:#fff
    style PAAPI fill:#1f6feb,color:#fff
    style DataCloud fill:#8957e5,color:#fff
```

The dotted line from Data Cloud/Data 360 to Health Cloud objects is deliberately drawn as uncertain — whether and how that second hop happens is org-specific configuration, not a guaranteed platform behavior.

## Produce the artifact

The artifact for this lesson is a mental map of one real request moving across the seam, end to end — from the EHR, through a MuleSoft Direct app, into the landing zone, and finally read by a human.

```mermaid
sequenceDiagram
    participant EHR as EHR (e.g. Epic)
    participant Mule as MuleSoft Direct App
    participant DC as Data Cloud / Data 360
    participant HC as Health Cloud Objects
    participant Coord as Coordinator (Patient Card)

    EHR->>Mule: Emit bulk clinical extract, HL7 v2 or FHIR R4
    Mule->>Mule: Transform, map, validate against source app's job
    Mule->>DC: Land staged records, Data 360
    DC->>DC: Harmonize, identity resolution
    DC-->>HC: Sync or reference into standard objects, if configured
    Coord->>HC: Open Patient Card for a patient
    HC-->>Coord: Render assembled 360 view, from Health Cloud objects
    Note over Coord,HC: What Coord sees is a projection,<br/>possibly stale relative to the EHR

    rect rgb(255, 235, 205)
    Note over EHR,Coord: Every hop above must respect the<br/>as-yet-unconfirmed BAA boundary for PHI
    end
```

The bracketed note at the bottom is the point of the whole exercise: notice that PHI is flowing across every one of those hops, and every one of those hops is a place where the "is this covered by our BAA" question needs an answer before real data flows through it.

Now the standards map — which standard actually carries which kind of payload, so you stop reaching for FHIR when the job calls for HL7 v2, or vice versa:

```mermaid
flowchart LR
    subgraph Standards["Integration Standards"]
        FHIR["FHIR R4"]
        HL7v2["HL7 v2"]
        CDS["HL7 CDS Hooks 2.0"]
        CCDA["C-CDA"]
        PAS["Da Vinci PAS"]
    end

    subgraph Payloads["What each one carries"]
        Resources["Structured clinical resources<br/>Patient, Condition, MedicationRequest,<br/>Observation, Questionnaire"]
        Messages["Real-time hospital events<br/>admit/discharge/transfer,<br/>lab results, orders"]
        Triggers["In-workflow decision support<br/>triggers, fired at a specific<br/>point in the clinician's workflow"]
        Documents["Structured clinical documents<br/>discharge summary,<br/>continuity-of-care document"]
        PriorAuth["Prior authorization requests<br/>and determinations,<br/>provider to payer"]
    end

    FHIR --> Resources
    HL7v2 --> Messages
    CDS --> Triggers
    CCDA --> Documents
    PAS --> PriorAuth

    Resources -.->|"Questionnaire API"| QAPI2["Assessments, Health Cloud"]
    PriorAuth -.->|"Prior Auth Submission API"| PAAPI2["Prior auth, Health Cloud"]
```

Keep this map handy any time you're asked "can we just get this over FHIR" — the honest answer is often "which of the five things do you actually mean, and does one of the two named APIs cover it, or does this need a MuleSoft app instead."

## Pitfalls

**Assuming Health Cloud is a general-purpose FHIR server.** This is the single most damaging misconception this lesson exists to prevent. Two named APIs — Questionnaire and Prior Authorization Submission — is the confirmed surface. If a design depends on an outside system reading or writing arbitrary FHIR resource types directly against Health Cloud, that is not a documented capability and needs to be built (likely via the Generic FHIR Client integration app, or custom work), not assumed to already exist.

**Repeating vendor-blog claims about a broad inbound FHIR library as if they were Salesforce's own documentation.** A secondary source made that claim; Salesforce's own docs support only the two named APIs. Treat any claim of a broader FHIR surface as unverified until you can point to the specific resource types and endpoints in Salesforce's own reference material.

**Treating the Patient Card / Timeline as a live mirror of the EHR.** Given how much bulk data routes through Data Cloud/Data 360 as a landing zone, what a coordinator sees in Health Cloud may be a staged, possibly-delayed projection — not a real-time read of the source EHR. Whether a given org's data is fresh depends on how that org configured the sync between Data 360 and Health Cloud objects, which is not something you can assume from the product alone.

**Building the PHI path before getting the contractual answer.** This is the hard unresolved question from this guide's grounding, and it belongs squarely in this lesson because this is where PHI actually crosses organizational and system boundaries. Whether Data Cloud/Data 360, Agentforce, or Einstein/LLM features are covered under a Health Cloud BAA is **not confirmed**. Do not assume a signed BAA for Health Cloud automatically extends to Data 360, to Agentforce agents, or to any Einstein/LLM-backed feature that might touch clinical data landing there. If your integration design routes PHI through Data Cloud/Data 360 — and per the pattern above, most of the newer MuleSoft Direct apps do exactly that — the question of whether that's contractually permitted has to be answered in writing, by the people who signed the BAA, before a single real patient record flows through that path. This is not a technical detail to defer; it is a gating condition on the whole architecture.

**Confusing HL7 v2 with FHIR because both have "HL7" in the name.** They are different generations of a different shape entirely — v2 is pipe-delimited messages, FHIR is structured resources over REST-like APIs. The Accelerator's HL7 v2-to-FHIR converter template exists precisely because you cannot treat them as the same standard with a different serialization.

**Picking a MuleSoft Direct app by name-matching alone.** Several of the named apps sound similar (Prior Authorization EMR Retrieval vs. Prior Authorization Claim Submission; EMR Synchronization with Health Cloud vs. Bulk Data Ingestion from an EMR into Data Cloud). Read past the name to what it actually moves and where it lands — retrieval versus submission, and Data Cloud versus Health Cloud objects, are different jobs with different downstream consequences.

## Terms used

- **FHIR R4** — Fast Healthcare Interoperability Resources, version 4.0, the modern resource-based clinical data exchange standard.
- **HL7 v2** — an older, still widely used pipe-delimited messaging standard for real-time clinical events.
- **HL7 CDS Hooks 2.0** — a standard for triggering clinical decision support at specific points in a clinician's workflow.
- **C-CDA** — Consolidated Clinical Document Architecture, a structured document standard for clinical record exchange.
- **Da Vinci PAS** — the HL7 Da Vinci Prior Authorization Support implementation guide, defining a standard prior-authorization workflow between providers and payers.
- **FHIR Questionnaire API for Health Cloud** — a confirmed native API exposing FHIR `Questionnaire`/`QuestionnaireResponse` over Salesforce-modeled assessments.
- **FHIR Prior Authorization Submission API for Health Cloud v1.0** — a confirmed native API aligned to Da Vinci PAS for submitting prior-authorization requests in FHIR shape.
- **MuleSoft Direct integration apps** — a named catalog of prebuilt connectors for specific Health Cloud/Data Cloud integration jobs.
- **MuleSoft Accelerator for Healthcare** — an older, separate MuleSoft offering providing Patient 360 reference implementations against Epic and Cerner, plus an HL7 v2-to-FHIR converter template.
- **Data Cloud / Data 360** — Salesforce's data-harmonization platform (renamed Data 360 in the 2025 Agentforce 360 rebrand), increasingly the landing zone for bulk EHR data before it reaches Health Cloud objects, if it does at all.
- **BAA** — Business Associate Agreement, the HIPAA-required contract that must be in place before PHI can be handled by a vendor; whether it extends to Data 360/Agentforce/Einstein is unconfirmed and must be settled contractually, not assumed.

## Going deeper

- For the shape of the data that lands on the Health Cloud side of this seam — the Clinical Data Model objects like `ClinicalEncounter`, `MedicationRequest`, and `AllergyIntolerance` — see [L03 The Clinical Data Model and Its FHIR Alignment](./L03-clinical-data-model-fhir.md).
- For how the assembled 360 view actually consumes whatever lands here — the Patient Card and Enhanced Health Timeline — see [L05 The 360 View Is Assembled, Not Shipped](./L05-patient-card-and-360-view.md).
- For the regulatory weight behind the BAA question raised in this lesson's pitfalls — HIPAA obligations, the shared-responsibility model, and where Salesforce's coverage stops — see [L08 Consent, PHI, and How the Sharing Model Expresses Care Relationships](./L08-consent-phi-and-sharing.md) in this guide, and defer to the sibling guide `../../healthcare-telehealth-engineering/_index.md` for the full regulatory grounding.
- For how audit and retention treat data that has crossed this seam over time, see [L09 Audit, Retention, and Operating a Clinical Org at Volume](./L09-audit-retention-and-volume.md).
