# Salesforce Health Cloud (Agentforce Health): The Full Ladder

> Health Cloud isn't a new database — it's a licensed layer of clinical vocabulary, identity rules, and integration plumbing bolted onto the same core Salesforce platform you already know. This mini-course walks the whole ladder: what it adds, how patients are modeled, how the clinical data lines up with FHIR, how care programs enroll people, how the 360 view gets built, where EHR data actually lands, how clinical and non-clinical work differ, how consent and sharing express care relationships, how audit and retention work at volume, and how you decide when to reach for it versus plain core objects.

**Tier:** Mid-to-senior platform / integration engineering
**Lesson handle:** salesforce-health-cloud/high-level-lesson

---

## Part 1 — What Health Cloud Actually Adds, and What It Is Not

### Intuition

Picture core Salesforce as an empty office building: floors, wiring, elevators, a directory system (Accounts, Contacts, Cases) — a general-purpose CRM shell that could run a car dealership or a law firm. Health Cloud doesn't replace the building. It's a fit-out crew that moves in and builds clinic-shaped rooms: exam rooms with the right cabinets (clinical objects), a scheduling desk that understands care teams, a records room that speaks the hospital's paperwork format (FHIR/HL7 alignment). The building's foundation, elevators, and security system are still the same core platform — Apex, SOQL, sharing rules, Setup. What changed is the furniture and the floor plan, licensed and installed for a clinical tenant.

And, as of the 2025–2026 rebrand cycle, the sign on the door changed too — the building is now marketed as "Agentforce Health" — but the floor plan, the wiring, and the room labels underneath are still the same "Health Cloud" you'd find in developer docs and object names.

### What's actually happening

Health Cloud is a licensed product that ships **standard objects, standard automation, and pre-built UI components** on top of core Salesforce, organized into more than 40 named data models spanning 80+ objects: Clinical, Care Program Management, Integrated Care Management, Health Insurance, Provider Network Management, Provider Relationship Management, Medication Management, Utilization Management, Home Health, Social Determinants, Patient Segmentation, Disease Surveillance, Crisis Support Center Management, Advanced Therapy Management, Adverse Events, Remote Monitoring and Device Registration, Benefits Verification, Pharmacy Benefits Verification, Coverage Requirement Discovery, FHIR Subscription, Intelligent Document Automation, Health Assessments, Timeline, Unified Health Scoring, Electronic Signatures, Financial Assistance Program, and Participant Management, among others.

The product's naming has two layers you need to keep straight, because vendors and blog posts blur them constantly:

1. **The rebrand.** Health Cloud is now marketed as "Agentforce Health." The official developer guide's title literally says "Agentforce Health Developer Guide." This is a branding move that swept the whole industry-cloud lineup (Financial Services Cloud, Education Cloud, and others all got the "Agentforce" prefix). Critically, the rename is **branding-level only** — object API names, the docs URL slug, help-page titles, and license/pricing continuity all still say "Health Cloud." Salesforce's own materials use both names interchangeably. When you write or talk about this product, say "Health Cloud (now branded Agentforce Health)" and move on — don't imply the underlying API surface changed.
2. **Genuinely separate products that share a naming neighborhood.** "Agentforce for Health" is a library of prebuilt AI agent skills and actions for providers, payers, public health, and life-sciences use cases — a different thing from the rebranded product itself. "Data Cloud" was separately renamed "Data 360" (effective roughly October 2025) under the broader Agentforce 360 umbrella, and it matters here because a lot of Health Cloud's modern EHR-ingestion pattern routes through it. And "Life Sciences Cloud" is a wholly separate product — Salesforce's newer offering for pharma, biotech, and medtech (patient services, clinical trials, HCP engagement) — not a Health Cloud edition. Work that used to be described loosely as "Health Cloud for life sciences" mostly belongs to Life Sciences Cloud now.

```mermaid
flowchart TD
    Core["Core Salesforce Platform<br/>(Accounts, Apex, SOQL, sharing)"]
    HC["Health Cloud<br/>(40+ data models, 80+ objects)"]
    Rebrand["Marketed as 'Agentforce Health'<br/>(branding only, same API)"]
    AF4H["Agentforce for Health<br/>(prebuilt AI agent skill library)"]
    D360["Data 360<br/>(renamed from Data Cloud)"]
    LSC["Life Sciences Cloud<br/>(separate product, pharma/biotech)"]

    Core --> HC
    HC --> Rebrand
    HC -. "distinct product, shares name space" .-> AF4H
    HC -- "modern EHR ingestion routes through" --> D360
    HC -. "not an edition of" .-> LSC
```

The other thing worth knowing before you write a line of code: **the managed package is legacy.** Health Cloud started life as a managed package under the `HealthCloudGA__` namespace. Salesforce's own documentation now says the product "has gradually moved away from distributing new features through the managed package" and that most managed-package-era objects "have newer and better alternatives." The classic tutorial-era pattern — patient represented as an Individual (Account + Contact) with a Care Plan lookup pointing to a **Case** record — is the old way. The current pattern uses standard `CarePlan` objects and the newer data models listed above. If you land on a blog post or old training material describing patients-as-Cases, treat it as historical, not current practice.

No end-of-life date for the managed package has been published anywhere I could confirm — don't say "deprecated" or "retired," just say "superseded, no longer where new features land."

### The workflow (copy this)

When you're orienting yourself in an unfamiliar Health Cloud org, or deciding how to describe the product to someone else, run this sequence:

1. Ask which name is on the docs and the Setup menu you're looking at — "Health Cloud" and "Agentforce Health" both refer to the same underlying product; don't let the label confuse you into thinking there are two systems.
2. Check whether the org still has the managed package (`HealthCloudGA__` prefixed objects) installed and in active use, versus running on the newer standard objects. This tells you whether you're reading legacy code or current-pattern code.
3. If integration or data-ingestion work is involved, ask explicitly whether "Data Cloud" in a doc or ticket means the older name for the same thing now called Data 360 — teams mid-rename will use both.
4. If the scope touches pharma, clinical trials, or patient recruitment, stop and ask whether the actual target product is Life Sciences Cloud, not Health Cloud — they're built for adjacent but different jobs.

### Produce the artifact

A one-paragraph orientation note for a new team member or stakeholder, e.g.:

> "This org runs Health Cloud, Salesforce's clinical-industry layer on top of standard Salesforce — you'll also see it called 'Agentforce Health' in newer docs, same product, same object names. We're on the modern standard-object pattern, not the legacy managed package, so patients are Person Accounts with `CarePlan` objects, not Case-based care plans. Where we ingest EHR data, it currently lands in Data 360 (the renamed Data Cloud) before it reaches Health Cloud objects."

### Pitfalls

- Treating "Agentforce Health" as a different, newer product with different capabilities — it's the same object model with a new name on the tin.
- Copying object patterns from an old blog post or Trailhead module without checking whether it's managed-package-era (Case-based care plans) versus current standard objects.
- Confusing "Agentforce for Health" (the AI skill library) with "Agentforce Health" (the rebranded product) — they're one word apart and mean different things.
- Assuming Health Cloud and Life Sciences Cloud are interchangeable for pharma-adjacent work — they're not; check which one the actual requirement calls for.

### Terms used

- **Health Cloud** — Salesforce's clinical-industry product built on core Salesforce, marketed since 2025–2026 as "Agentforce Health."
- **Managed package** — Health Cloud's original delivery mechanism (`HealthCloudGA__` namespace); superseded by standard objects for new work.
- **Data 360** — the current name for what was Data Cloud; Health Cloud's modern EHR-ingestion path routes through it.
- **Life Sciences Cloud** — a separate Salesforce product for pharma/biotech/medtech, not a Health Cloud edition.

### Going deeper

Continue to identity modeling in [Part 2](#part-2--identity-patients-are-person-accounts), or jump to the platform-layer cross-link for Person Accounts and API-version behavior in `../salesforce-platform-development/_index.md`.

---

## Part 2 — Identity: Patients Are Person Accounts

### Intuition

Core Salesforce was built for B2B: an Account is a company, a Contact is a person who works there. Healthcare doesn't fit that shape — the "customer" is a human being, not an organization, but you still want the reporting, sharing, and record-type machinery that Accounts give you. Salesforce's answer, used heavily in Health Cloud, is the **Person Account**: a hybrid record that behaves like an Account (so it gets Account-level sharing, record types, and opportunity/relationship modeling) but represents a single human being, merging what would otherwise be a separate Account + Contact pair into one row you interact with as a person.

Think of it like a hotel that normally only has "Corporate Accounts" as guests, but adds a "Individual Guest" room type that still uses the same reservation system, same billing pipeline, same loyalty program — it just represents one person instead of a company.

### What's actually happening

In Health Cloud, **patients are modeled as Person Accounts.** This isn't automatic — Person Accounts must be explicitly turned on in the org, via a documented Setup step ("Turn on Person Accounts in Health Cloud"), and it's the kind of org-wide toggle you flip once, early, deliberately.

Around that patient identity, the org typically has several other identity shapes at once:

- **Providers and non-clinical staff** may be modeled as Person Accounts or as ordinary Contacts, depending on the org's needs.
- **Business Accounts** represent organizations — payers (insurance companies), facilities (hospitals, clinics), and provider organizations (a medical group, a practice).

```mermaid
flowchart TD
    subgraph Individuals["Individual people"]
        PA["Person Account<br/>(patient)"]
        PA2["Person Account or Contact<br/>(provider / staff)"]
    end
    subgraph Orgs["Organizations"]
        BA1["Business Account<br/>(payer / insurer)"]
        BA2["Business Account<br/>(facility)"]
        BA3["Business Account<br/>(provider organization)"]
    end
    PA -- "receives care from" --> PA2
    PA2 -- "employed by / affiliated with" --> BA3
    PA -- "coverage from" --> BA1
    PA -- "seen at" --> BA2
```

This matters more than it looks, because Person Accounts change how sharing, record types, and reporting behave compared to a plain Contact — anyone building automation, list views, or integration mappings against "the patient" needs to know they're pointing at an Account-shaped record, not a Contact-shaped one, so Account-level sharing rules and record-type logic apply to patients directly.

### The workflow (copy this)

1. Confirm Person Accounts are enabled in the org before assuming any patient-modeling pattern — check Setup, don't assume from a data dictionary alone.
2. When you look at a "patient" record, check whether it's a Person Account (Account object with a Contact merged in) versus a legacy Individual (Account + separate Contact, an older pattern) — this affects which lookups and sharing rules apply.
3. When modeling a new relationship — patient to provider, patient to payer, patient to facility — identify which side is a person (Person Account) and which side is an organization (Business Account), and build the relationship (lookup, junction object, or care team) accordingly.
4. Don't assume every human in the org is a Person Account — providers and staff may deliberately stay as plain Contacts if the org doesn't need Account-level behavior for them.

### Produce the artifact

A short identity map for a new integration or feature, in plain text:

> "Patient = Person Account. Referring physician = [check: Person Account or Contact in this org]. Insurer = Business Account (payer). Clinic location = Business Account (facility). Any new object I build that references 'the patient' should lookup to Account, not Contact."

### Pitfalls

- Building a lookup field to `Contact` when the target is actually a Person Account (which is fundamentally an Account record) — this is one of the most common Health Cloud modeling mistakes for people coming from plain-CRM Salesforce.
- Assuming Person Accounts is on by default — it's an explicit org setting, and older or non-clinical orgs may not have it enabled.
- Treating every "person-shaped" record the same way — patients, providers, and staff can each be Person Accounts or Contacts depending on org configuration, so verify per-org rather than assuming a universal pattern.

### Terms used

- **Person Account** — an Account record representing an individual human, merging Account and Contact behavior; how Health Cloud models patients.
- **Business Account** — a standard Account representing an organization (payer, facility, provider group).

### Going deeper

Person Account mechanics themselves are core-platform behavior, not Health Cloud-specific — for the underlying object mechanics, sharing implications, and setup details, cross-reference `../salesforce-platform-development/_index.md`. Next: how the clinical data itself is shaped, in [Part 3](#part-3--the-clinical-data-model-and-its-fhir-alignment).

---

## Part 3 — The Clinical Data Model and Its FHIR Alignment

### Intuition

Imagine every hospital and EHR vendor speaks a slightly different dialect of "medical record." One system calls it a "problem list," another calls it "diagnoses," a third nests it three levels deep in a proprietary schema. FHIR (Fast Healthcare Interoperability Resources) is the industry's attempt at a common language — a shared vocabulary and shape for things like "this patient has this condition," "this patient was prescribed this medication," "this patient had this encounter." Health Cloud's Clinical Data Model is built to **speak that dialect natively**, so that when clinical data flows in from an EHR, it lands in Salesforce objects shaped the same way FHIR shapes them — not translated into some Salesforce-specific clinical vocabulary you'd have to relearn.

### What's actually happening

The **Clinical Data Model is built to align with FHIR v4.0 (R4)** and also supports HL7 v2.3 message types (the older, pipe-delimited messaging standard still widely used for real-time clinical events like admissions and lab results). It isn't on by default — it's switched on via a Setup toggle called **"FHIR-Aligned Clinical Data Model."** (The exact enablement steps, prerequisites, and whether the toggle is reversible are not confirmed here — treat that mechanic as something to verify in your own org before flipping it, not something to describe confidently from memory.)

The confirmed object set includes:

- `ClinicalEncounter` — a visit or interaction (an appointment, an ER visit, a telehealth session)
- `HealthCondition` — a diagnosis or problem
- `ClinicalServiceRequest` — an order for a service (a referral, a lab order, an imaging order)
- `MedicationRequest`, `MedicationStatement`, `MedicationAdministration`, `MedicationDispense` — the different lifecycle stages of a medication (prescribed, reported-as-taken, actually-given, actually-dispensed — four distinct facts that FHIR deliberately keeps separate because they answer different questions)
- `DiagnosticSummary` — results and findings
- `CareObservation` — a clinical measurement or observation (vitals, labs)
- `PatientImmunization` — vaccination records
- `AllergyIntolerance` — allergy and intolerance records
- `CarePerformer` — who performed a clinical act
- `HealthcareFacility` — where care happened
- `Identifier`, `PersonName`, `PersonLanguage` — supporting identity/demographic structures that mirror FHIR's own way of representing these as structured sub-elements rather than flat fields
- `CodeSet`, `CodeSetBundle` — the coded-vocabulary machinery (think ICD-10, SNOMED, RxNorm codes) that clinical data is tagged with

```mermaid
erDiagram
    ClinicalEncounter ||--o{ HealthCondition : "diagnosed during"
    ClinicalEncounter ||--o{ ClinicalServiceRequest : "ordered during"
    ClinicalEncounter ||--o{ CareObservation : "recorded during"
    ClinicalEncounter }o--|| HealthcareFacility : "took place at"
    HealthCondition }o--o{ CodeSet : "coded with"
    MedicationRequest ||--o| MedicationDispense : "fulfilled by"
    MedicationDispense ||--o| MedicationAdministration : "leads to"
    MedicationRequest ||--o| MedicationStatement : "reported as taken via"
    ClinicalEncounter }o--|| CarePerformer : "performed by"
    AllergyIntolerance }o--|| CodeSet : "coded with"
    PatientImmunization }o--|| CodeSet : "coded with"
```

The important architectural point: **the intended source of this data is an EHR, reaching Salesforce via integration middleware.** This is a *projection* of the EHR into Salesforce, not the system of record. Health Cloud's clinical objects are meant to hold a working copy of clinical facts for care coordination and engagement purposes — the legal, authoritative medical record almost always still lives in the EHR itself. That distinction should shape every design decision you make around these objects: don't build workflows that assume Salesforce is the last word on a diagnosis or medication list; build workflows that assume Salesforce is a synchronized, care-team-facing view of what the EHR says.

### The workflow (copy this)

1. Before modeling any clinical fact, ask: "does this correspond to a FHIR resource?" If yes, check whether the FHIR-Aligned Clinical Data Model already has an object for it (`HealthCondition`, `MedicationRequest`, etc.) before inventing a custom object.
2. When you see four medication-related objects and aren't sure which one applies, ask which lifecycle stage you're describing — was it prescribed (`MedicationRequest`), self-reported as taken (`MedicationStatement`), actually administered by staff (`MedicationAdministration`), or actually handed over by a pharmacy (`MedicationDispense`)? These are deliberately not one object.
3. Confirm with the integration team where the EHR feed lands and how often it syncs — never assume Salesforce clinical objects are real-time or authoritative without checking.
4. Treat `CodeSet` / `CodeSetBundle` as the place coded clinical vocabulary lives, and don't invent free-text alternatives to coded fields where a code set already exists — coded data is what makes interoperability and later Data 360 pipelines actually work.

### Produce the artifact

A short "which object do I use" cheat line for a teammate:

> "Diagnosis → `HealthCondition`. Order for a test or referral → `ClinicalServiceRequest`. Prescription written → `MedicationRequest`; patient says they're taking it → `MedicationStatement`; nurse actually gives it → `MedicationAdministration`; pharmacy actually fills it → `MedicationDispense`. A visit itself → `ClinicalEncounter`. A lab value or vital → `CareObservation`. Remember: this is a synced copy of EHR truth, not the source of truth."

### Pitfalls

- Assuming Salesforce clinical objects are the authoritative medical record — they're a synchronized projection from the EHR via middleware; write-back and legal-record questions belong to the EHR.
- Collapsing the four medication objects into one because they "sound similar" — each represents a distinct real-world event with different clinical meaning.
- Building custom objects for clinical facts that already have a FHIR-aligned home in the standard model — this defeats the interoperability the model exists for.
- Flipping the "FHIR-Aligned Clinical Data Model" Setup toggle without first understanding its scope in your specific org — the enablement mechanics weren't independently confirmed here, so treat it as something to test carefully, not something to assume is trivially reversible.

### Terms used

- **FHIR (Fast Healthcare Interoperability Resources)** — the HL7 industry standard for structuring and exchanging clinical data; Health Cloud's Clinical Data Model aligns to FHIR R4 (v4.0).
- **HL7 v2** — an older, still widely used real-time clinical messaging standard, separate from FHIR.
- **Clinical Data Model** — the FHIR-aligned object set (`ClinicalEncounter`, `HealthCondition`, etc.) that represents clinical facts in Health Cloud.
- **System of record** — the authoritative source for a piece of data; for clinical facts, that's typically the EHR, not Health Cloud.

### Going deeper

For how this clinical data actually travels from the EHR into these objects, see [Part 6](#part-6--the-ehr-seam-fhir-hl7-and-where-data-actually-lands). Next up here: what happens once a patient is enrolled in a structured program, in [Part 4](#part-4--care-programs-and-enrolment).

---

## Part 4 — Care Programs and Enrolment

### Intuition

A "care program" is the Health Cloud equivalent of a gym membership tier, but for clinical or wellness services: a defined bundle of activities — a diabetes management track, a smoking-cessation program, a post-surgical recovery track, a financial-assistance program — that an employer, insurer, or health system offers, that people can be checked for eligibility against, enrolled into, and tracked through. The program is the *offering*; the enrollee record is the *membership card* that says who's in it, since when, and how they're progressing.

### What's actually happening

The confirmed Care Program Management objects are:

- `CareProgram` — the offering itself: a defined set of activities (therapy, financial assistance, education, wellness/fitness) made available to participants by an employer or insurer
- `CareProgramEnrollee` — **the junction object representing a specific participant enrolled in a specific program.** This is the load-bearing object in the whole model — almost everything else hangs off it.
- `CareProgramEnrollmentCard`, `CareProgramProduct`, `CareProgramTeamMember`
- `CareProgramEligibilityRule`, `EnrollmentEligibilityCriteria` — the rules that determine whether someone qualifies
- `CareProgramGoal`, `CareProgramProvider`, `CareProgramCampaign`, `CareProgramEnrolleeProduct`, `CareProgramPlanTemplate`

The model also touches several objects you'd recognize from plain Salesforce or Health Cloud's identity layer: Account/Person Account (who the enrollee is), Lead and Campaign (how they were recruited into the program), Product (what's being delivered), Survey Invitation, Service Appointment, Task, User, and Work Type (how the work of running the program gets scheduled and staffed).

```mermaid
flowchart LR
    Lead["Lead / Campaign<br/>(recruitment)"] --> PA["Person Account<br/>(patient)"]
    PA --> Elig{"Meets<br/>CareProgramEligibilityRule /<br/>EnrollmentEligibilityCriteria?"}
    Elig -- "yes" --> CPE["CareProgramEnrollee<br/>(the enrollment record)"]
    Elig -- "no" --> Reject["Not enrolled"]
    CP["CareProgram<br/>(the offering)"] --> CPE
    CPE --> Card["CareProgramEnrollmentCard"]
    CPE --> Goal["CareProgramGoal"]
    CPE --> Product["CareProgramEnrolleeProduct"]
    CPE --> Team["CareProgramTeamMember"]
    CPE --> Appt["Service Appointment / Task<br/>(program activities)"]
```

One thing worth flagging clearly as unverified: the exact lookup field on `CareProgramEnrollee` that points at the patient's Person Account (its precise API name) wasn't confirmed by the source material — the relationship exists conceptually (an enrollee is a person enrolled in a program), but don't state a specific field name for it without checking your own org's schema.

### The workflow (copy this)

1. When someone asks "is this patient in program X," the answer lives on `CareProgramEnrollee`, not on the `CareProgram` record itself — the program defines the offering; the enrollee record defines the relationship and its state.
2. To determine whether a person *can* be enrolled, look at `CareProgramEligibilityRule` and `EnrollmentEligibilityCriteria` before building custom eligibility logic — the model already has a place for this.
3. To track progress within a program (goals, deliverables, team assignments), attach to `CareProgramGoal`, `CareProgramEnrolleeProduct`, and `CareProgramTeamMember` rather than inventing parallel tracking fields on the Person Account.
4. When recruitment or marketing is involved, expect Lead and Campaign objects to feed into enrollment — this isn't a pure clinical workflow, it has a marketing/outreach front end (`CareProgramCampaign`).

### Produce the artifact

A short enrollment-status query description for a stakeholder:

> "To find every patient currently enrolled in the diabetes program: start from `CareProgram`, join to `CareProgramEnrollee` for that program, filter by enrollment status. Eligibility was checked at enrollment time against `CareProgramEligibilityRule`. Their progress toward program goals lives on `CareProgramGoal` records hung off their `CareProgramEnrollee`."

### Pitfalls

- Modeling enrollment as a flag or lookup field directly on the Person Account instead of using `CareProgramEnrollee` — this breaks the model's ability to represent one person enrolled in multiple programs simultaneously.
- Building bespoke eligibility-check logic in Apex or Flow when `CareProgramEligibilityRule` / `EnrollmentEligibilityCriteria` already model this.
- Assuming a specific field name for the enrollee-to-Person-Account lookup without checking the actual org schema — this detail wasn't independently confirmed here.

### Terms used

- **CareProgram** — the defined offering (a set of activities) made available to participants.
- **CareProgramEnrollee** — the junction record representing a specific person's enrollment in a specific program; the central object of this data model.
- **Eligibility rule** — configured criteria (`CareProgramEligibilityRule`, `EnrollmentEligibilityCriteria`) determining whether a person qualifies for a program.

### Going deeper

For how enrollment data and clinical facts surface together on a single patient view, continue to [Part 5](#part-5--the-360-view-is-assembled-not-shipped).

---

## Part 5 — The 360 View Is Assembled, Not Shipped

### Intuition

A lot of people picture "the Health Cloud 360 view" as a single screen that just exists the moment you turn the product on — like a dashboard that ships pre-built. It isn't. It's closer to a modular TV wall at a control room: the frame is there, but you choose which camera feeds go on which panel, and someone has to wire each feed in. Health Cloud gives you the components and the configuration surface; the specific view a clinician or care coordinator actually sees is something an admin assembles for that org's workflow.

### What's actually happening

Two named, confirmed pieces make up the "360" experience:

- **The Patient Card** is configured from the Health Cloud Lightning Admin app, under Patient Card Configuration → New. It's a summary component — the equivalent of a patient-facing header strip showing key facts at a glance — and what appears on it is a deliberate, per-org configuration choice, not a fixed template.
- **The Enhanced Health Timeline** is a Lightning component you drop onto a record page (typically the patient's Person Account page). It shows a chronological view of clinical and care events, and — critically — **which objects feed into that timeline is explicitly configured**, not automatic. If a clinical object type (say, immunizations, or a specific care program milestone) isn't configured to appear on the timeline, it won't show up there even though the underlying data exists.

```mermaid
flowchart TD
    Admin["Health Cloud Lightning Admin app"]
    PCC["Patient Card Configuration<br/>(New)"]
    PatientCard["Patient Card<br/>(on record page)"]
    Timeline["Enhanced Health Timeline<br/>(Lightning component)"]
    ObjConfig["Object selection config<br/>(which objects feed the timeline)"]

    Admin --> PCC --> PatientCard
    Timeline --> ObjConfig
    ObjConfig -- "Clinical objects" --> Timeline
    ObjConfig -- "CareProgramEnrollee events" --> Timeline
    ObjConfig -- "Tasks / Appointments" --> Timeline
    PatientCard -- "sits on same record page as" --> Timeline
```

The practical consequence: if a user says "the 360 view is missing data," the first diagnostic question is never "is Health Cloud broken" — it's "was this object type ever configured to appear on the Patient Card or the Timeline." This is a configuration gap far more often than a data or integration gap.

### The workflow (copy this)

1. When investigating a "missing data on the patient view" complaint, check the Patient Card Configuration and the Enhanced Health Timeline's object list before assuming a data-sync or permissions problem.
2. When designing a new clinical workflow that needs to surface a new object type to end users, plan for an explicit configuration step (adding it to the Patient Card or Timeline) as part of the rollout — it doesn't happen automatically just because the object has data.
3. Keep the Patient Card (summary/header-style facts) and the Enhanced Health Timeline (chronological event stream) conceptually separate when designing what goes where — they serve different reading patterns (at-a-glance versus history).

### Produce the artifact

A short rollout checklist line to hand to an admin:

> "New object type X now has real data flowing in. Before calling this feature 'live' for end users, confirm it's been added to the Patient Card Configuration and/or the Enhanced Health Timeline's configured object list — the data existing in Salesforce doesn't mean it's visible on the patient's 360 view yet."

### Pitfalls

- Assuming the 360 view is a fixed, out-of-the-box screen — it's assembled per org from configurable components.
- Debugging "missing patient data" as a data or integration issue first, when it's frequently a Patient Card / Timeline configuration gap.
- Forgetting that adding a new clinical or care-program object type to the data model doesn't automatically surface it anywhere a user can see — visibility is a separate, deliberate configuration step.

### Terms used

- **Patient Card** — a configurable summary component on the patient record page, set up via Patient Card Configuration in the Health Cloud Lightning Admin app.
- **Enhanced Health Timeline** — a configurable Lightning component showing a chronological stream of clinical/care events, with per-org control over which object types feed it.

### Going deeper

The data that populates these components frequently comes from outside Salesforce entirely — see [Part 6](#part-6--the-ehr-seam-fhir-hl7-and-where-data-actually-lands) for how it gets there.

---

## Part 6 — The EHR Seam: FHIR, HL7, and Where Data Actually Lands

### Intuition

Think of the boundary between an EHR (Epic, Cerner, athenahealth, or any hospital system) and Health Cloud as a border crossing with several different lanes, each built for a different kind of traffic: a fast lane for real-time clinical events, a bulk-cargo lane for large historical data dumps, a document lane for scanned records, and a forms lane for structured questionnaires. Salesforce and MuleSoft (Salesforce's integration platform) have built named crossings for each of these traffic types, and — this is the architecturally important part — most of the newer crossings don't drop their cargo straight into Health Cloud's clinical objects. They drop it in Data 360 first, and Health Cloud draws from there.

### What's actually happening

Salesforce ships two **native FHIR APIs specifically for Health Cloud**, not just middleware connectors:

- **FHIR Questionnaire API for Health Cloud** — a FHIR-compliant `Questionnaire` / `QuestionnaireResponse` interface against assessments modeled in Salesforce (think intake forms, screening tools).
- **FHIR Prior Authorization Submission API for Health Cloud v1.0** — aligned to the HL7 Da Vinci Prior Authorization Support implementation guide, for submitting prior-auth requests in a standardized way.

The broader set of standards supported across the health integration surface: **FHIR R4, HL7 v2, HL7 CDS Hooks 2.0 (Clinical Decision Support Hooks — real-time decision-support triggers inside an EHR workflow), C-CDA (Consolidated Clinical Document Architecture — a document-based clinical exchange format), and Da Vinci PAS (Prior Authorization Support).**

It's worth being precise about scope here: only those two named APIs (Questionnaire, Prior Authorization Submission) are confirmed. Marketing language claiming a broad, general-purpose "HL7 FHIR-compliant inbound API library" for arbitrary resource read/write came from a vendor blog, not from Salesforce directly — don't repeat that as a confirmed capability.

For the prebuilt integration path, **MuleSoft Direct integration apps** are the documented, named set of pre-built EHR connectors:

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

Separately, the older **MuleSoft Accelerator for Healthcare** provides Patient 360 reference implementations supporting HL7 v2 and FHIR R4 against Epic and Cerner, plus an HL7 v2-to-FHIR converter template based on the HL7 v2-to-FHIR Implementation Guide.

```mermaid
sequenceDiagram
    participant EHR as EHR (Epic / Cerner / athenahealth)
    participant Mule as MuleSoft Direct integration app
    participant D360 as Data 360
    participant HC as Health Cloud clinical objects
    participant UI as Patient Card / Enhanced Timeline

    EHR->>Mule: Bulk data, C-CDA document, or claims feed
    Mule->>D360: Ingest, normalize, land raw/structured data
    D360->>HC: Sync into Clinical Data Model objects
    HC->>UI: Surface via configured components

    EHR->>Mule: Real-time event (via CDS Hooks or FHIR Subscription)
    Mule->>HC: Event-based ingestion directly into Health Cloud
    HC->>UI: Surface via configured components
```

The architectural signal worth internalizing: **most of the newer MuleSoft Direct apps land data in Data 360 first, not directly in Health Cloud objects.** A handful of apps (Event-Based Ingestion into Health Cloud, EMR Synchronization with Health Cloud, FHIR Subscription for Utilization Management) do target Health Cloud objects more directly, often for real-time or event-driven cases. If you're planning an integration, the first design question is which of these two shapes — batch-through-Data-360, or event-driven-into-Health-Cloud — actually matches your latency and volume needs.

### The workflow (copy this)

1. When scoping a new EHR integration, ask which of the named MuleSoft Direct apps matches the use case before designing something custom — there's likely already a named pattern for bulk EMR data, C-CDA documents, claims, or real-time events.
2. Determine whether the target landing zone is Data 360 or Health Cloud objects directly — this changes your data-freshness expectations and what downstream components (like the Enhanced Health Timeline) can actually see.
3. For structured assessments or intake forms, check the FHIR Questionnaire API before building a custom form-and-storage mechanism.
4. For prior authorization workflows, check the FHIR Prior Authorization Submission API and the Da Vinci PAS-aligned pattern before inventing a bespoke submission flow.
5. Don't assume a general-purpose inbound FHIR server exists for arbitrary resource types — only the two named APIs are confirmed; anything else needs a named MuleSoft app or custom integration work.

### Produce the artifact

A short integration-scoping note:

> "For this EHR feed: is it bulk historical data, a document extract, a claims feed, or a real-time event? Bulk/document/claims → likely a MuleSoft Direct app landing in Data 360 first, then synced to Health Cloud. Real-time clinical event → check Event-Based Ingestion into Health Cloud or FHIR Subscription for Utilization Management. Structured assessment → FHIR Questionnaire API. Prior auth → FHIR Prior Authorization Submission API."

### Pitfalls

- Assuming Health Cloud has a general-purpose FHIR server accepting any resource type — only two specific FHIR APIs are confirmed (Questionnaire, Prior Authorization Submission).
- Designing an integration as if data always lands directly in Health Cloud objects — most modern bulk paths land in Data 360 first, which affects latency and where you query from.
- Reinventing a bulk-EMR-ingestion or C-CDA-extraction pipeline from scratch without checking whether a named MuleSoft Direct app already covers it.
- Confusing the newer MuleSoft Direct apps with the older MuleSoft Accelerator for Healthcare — they're documented separately and the Accelerator is specifically an Epic/Cerner Patient 360 reference implementation with its own HL7 v2-to-FHIR converter template.

### Terms used

- **FHIR R4** — the specific FHIR version (v4.0) Health Cloud's Clinical Data Model aligns to.
- **C-CDA** — Consolidated Clinical Document Architecture, a document-based clinical exchange format.
- **CDS Hooks** — HL7's Clinical Decision Support Hooks standard, for real-time decision-support triggers inside EHR workflows.
- **Da Vinci PAS** — the HL7 Da Vinci Prior Authorization Support implementation guide.
- **MuleSoft Direct** — Salesforce's named catalog of prebuilt integration apps for healthcare EHR/claims/document ingestion.

### Going deeper

Whether PHI flowing through Data 360 or these integration paths is covered by the same BAA as Health Cloud proper is a genuinely open, unverified question — see the consent/PHI discussion in [Part 8](#part-8--consent-phi-and-how-the-sharing-model-expresses-care-relationships) for what is and isn't confirmed there.

---

## Part 7 — Clinical Versus Non-Clinical Workflows

### Intuition

Not everyone touching a Health Cloud org is doing clinical work. A care coordinator scheduling a follow-up call, a benefits-verification specialist checking insurance coverage, a financial-assistance program administrator processing an application, and a nurse documenting a medication administration are all working in the same org — but they're doing fundamentally different kinds of work, against different parts of the data model, often with different levels of access to sensitive clinical detail. It's the difference between the people who run a hospital's front desk and billing office versus the people charting in the exam room — same building, very different jobs, very different need-to-know.

### What's actually happening

The data-model inventory from Part 1 makes this split visible in the object names themselves. Clearly clinical models: Clinical (the FHIR-aligned data model from Part 3), Medication Management, Utilization Management, Home Health, Advanced Therapy Management, Adverse Events, Remote Monitoring and Device Registration, Health Assessments. Clearly non-clinical or administrative models: Health Insurance, Provider Network Management, Provider Relationship Management, Benefits Verification, Pharmacy Benefits Verification, Coverage Requirement Discovery, Financial Assistance Program, Participant Management, Patient Segmentation. Some models sit in between and serve both audiences: Care Program Management (Part 4) mixes clinical goals with administrative enrollment and eligibility machinery; Integrated Care Management coordinates across both (though its specific object inventory wasn't independently confirmed here — treat named objects for it as unverified).

This split matters for two practical reasons. First, **role design**: a benefits-verification specialist role should typically have no business reading `HealthCondition` or `MedicationRequest` records, and a clinical role should typically have no business editing `CareProgramEligibilityRule` financial-assistance criteria — the object model gives you natural seams to build field-level security and permission sets around, matching real job functions rather than a blanket "everyone sees everything" default. Second, **workflow design**: clinical workflows tend to be event-driven and time-sensitive (an encounter happens, a medication is administered, a lab result comes back), while administrative workflows tend to be process-driven and stateful (an application moves through review stages, a benefits check runs and returns a status). These have different automation shapes — Flow-driven state machines for administrative processes, versus event-triggered logic for clinical events.

```mermaid
flowchart TB
    subgraph Clinical["Clinical data models"]
        C1["Clinical<br/>(FHIR-aligned)"]
        C2["Medication Management"]
        C3["Utilization Management"]
        C4["Home Health / Advanced Therapy"]
        C5["Remote Monitoring"]
    end
    subgraph Mixed["Mixed"]
        M1["Care Program Management"]
        M2["Integrated Care Management"]
    end
    subgraph Admin["Administrative / non-clinical data models"]
        A1["Health Insurance"]
        A2["Provider Network / Relationship Mgmt"]
        A3["Benefits Verification"]
        A4["Financial Assistance Program"]
        A5["Patient Segmentation"]
    end

    Clinical -.->|"needs FLS restriction from"| Admin
    Mixed --- Clinical
    Mixed --- Admin
```

### The workflow (copy this)

1. Before granting a permission set or profile access to a Health Cloud data model, classify it as clinical, administrative, or mixed, and design field-level security accordingly rather than granting blanket object access.
2. When designing automation, ask whether the trigger is an event (clinical, real-time) or a process stage change (administrative, workflow-driven) — this shapes whether you reach for event-triggered Apex/Flow or a stateful approval/process-driven Flow.
3. For mixed models like Care Program Management, separate the clinical-goal-tracking pieces (`CareProgramGoal`) from the administrative enrollment/eligibility pieces (`CareProgramEligibilityRule`, `EnrollmentEligibilityCriteria`) when assigning access, even though they live in the same data model.

### Produce the artifact

A short role-to-object-access mapping fragment:

> "Benefits Verification Specialist role: read/write on Health Insurance, Benefits Verification, Coverage Requirement Discovery objects; no access to Clinical Data Model objects (`HealthCondition`, `MedicationRequest`, etc.). Clinical Care Coordinator role: read/write on Clinical, Care Program Management (clinical-goal fields), Medication Management; read-only on Health Insurance for coverage context."

### Pitfalls

- Granting a single broad permission set that spans clinical and administrative objects because "it's all Health Cloud" — this is the single most common access-control mistake in these orgs and directly undermines the care-team-based sharing model discussed in Part 8.
- Building administrative processes (benefits checks, financial-assistance applications) with clinical-style event triggers when a stateful process/approval pattern fits better, or vice versa.
- Treating Integrated Care Management's object inventory as confirmed — it wasn't; don't name specific objects for it without checking your own org.

### Terms used

- **Field-level security (FLS)** — per-field read/edit permission, the mechanism for restricting clinical detail from non-clinical roles within the same org.
- **Mixed data model** — a Health Cloud model (like Care Program Management) that contains both clinical and administrative object surfaces.

### Going deeper

This access-control seam connects directly to the sharing and consent model — continue to [Part 8](#part-8--consent-phi-and-how-the-sharing-model-expresses-care-relationships).

---

## Part 8 — Consent, PHI, and How the Sharing Model Expresses Care Relationships

### Intuition

In a regular CRM, "who can see this record" is usually about sales territory or account ownership. In a clinical org, "who can see this record" is a legal and ethical question with real consequences — and the answer usually isn't "everyone on my team," it's "only the specific people currently involved in this person's care." Health Cloud expresses that idea through **care teams**: instead of sharing a patient's record broadly by department or role, the org narrows visibility down to the specific clinicians, coordinators, and sometimes even the patient's own relatives, who are actually on that patient's care team — the same way a hospital doesn't let every nurse in the building pull up every patient's chart, only the ones actually assigned to that patient's floor or case.

### What's actually happening

Two distinct topics get bundled together here, and it's worth keeping them separate:

**Consent.** Health Cloud does not have its own bespoke consent object model — it uses the **core Salesforce Consent Data Model**, the same one available platform-wide, configured for clinical use. That model operates at four levels: **global consent, engagement channel consent, contact point consent, and data use purpose.** The confirmed object for channel-type consent is `ContactPointTypeConsent`, which holds consent by channel (email, phone, etc.). Authorization forms in this model support an **Is Signature Required** flag and can hold multiple text versions per form — for different languages, regions, or situations, which matters a lot in healthcare where consent language is often legally mandated per jurisdiction. Two other objects that plausibly play a role here — `AuthorizationFormConsent` and `DataUsePurpose` — exist on the core platform and are plausible fits, but their specific role in the Health Cloud consent flow wasn't independently confirmed, so don't assert them as confirmed Health Cloud consent objects without checking. And critically: **no source confirms that consent records automatically enforce anything** — there's no evidence that a consent record blocks record access, blocks an API read, or blocks a message send just by existing. Treat consent in this model as data you're responsible for honoring through your own configuration or code, not as an automatic enforcement engine, unless you've verified otherwise in your specific org.

**Sharing / care teams.** The Health Cloud pattern is **care-team-based sharing**: record visibility is limited to the people assigned to a patient's care team, layered with record-level sharing rules that further partition access by facility, region, or business unit. Care team members can be internal Salesforce users, external providers, or even relatives of the patient. This is the practical mechanism that operationalizes the "need to know" idea from Part 7.

That said, the *exact implementation mechanism* is unverified — don't claim it uses Apex-managed sharing, sharing sets, a specific `__Share` object, or a specific reason code. Secondary sources only confirm the *behavior* (care team members get access; others generally don't) — not the underlying plumbing. Whether `CareTeam` and `CareTeamMember` are standard objects, managed-package objects, or some mix, and exactly how they relate to `CareProgramTeamMember` from Part 4, is also unconfirmed — some sources list `CarePlan`, `Condition`, `CareTeamMember`, and `Goal` together in ways that look like a blend of legacy managed-package naming and current standard naming, so treat any specific object name here as something to verify against your own org's schema rather than something to state confidently.

```mermaid
flowchart TD
    Patient["Patient (Person Account)"]
    CT["Care team<br/>(internal users, external providers, relatives)"]
    Sharing["Record-level sharing rules<br/>(facility / region / business unit)"]
    Consent["Consent Data Model<br/>(global / channel / contact point / purpose)"]
    CPTC["ContactPointTypeConsent<br/>(confirmed object)"]

    Patient -- "visible to" --> CT
    CT -- "further partitioned by" --> Sharing
    Patient -- "governed separately by" --> Consent
    Consent --> CPTC
    Consent -. "does not automatically enforce access<br/>(unverified either way)" .-> Sharing
```

The other unavoidable question in this territory is HIPAA. **HIPAA compliance is a shared-responsibility posture, not a product feature you switch on.** Salesforce will sign a **Business Associate Agreement (BAA)** for Health Cloud, and that BAA is a prerequisite before any PHI (Protected Health Information) should enter the org at all — but a signed BAA does not, by itself, make an org compliant; the org's own configuration, access controls, and processes carry real weight too. Database-level encryption at rest is included by default; **field-level encryption of specific PHI fields requires the separate Shield Platform Encryption add-on.** **Event Monitoring** (a Shield capability) covers who accessed what, from where, and when. **Field Audit Trail** (covered next in Part 9) covers retention.

A set of genuinely important, genuinely unresolved questions sits right at this seam, and none of them should be answered confidently without checking current Salesforce documentation directly: whether Data 360 is BAA-covered for PHI, whether the Health Cloud BAA automatically extends to Data 360, to Agentforce agents, or to Einstein/LLM-adjacent features, and whether Agentforce agents or the Einstein Trust Layer are HIPAA-eligible at all. Given the integration pattern from Part 6 — where most modern EHR ingestion lands in Data 360 first — this is not an academic question; it's a live design constraint. Don't assume PHI can safely flow into Data 360 or be processed by an AI agent feature just because it lives in a Health Cloud org under a signed BAA.

### The workflow (copy this)

1. When a record-visibility question comes up ("why can't this coordinator see this patient"), check care team assignment first — that's the documented behavior — but don't explain the *mechanism* to a stakeholder in specific technical terms (sharing rules type, object name) unless you've verified it in that org.
2. When consent needs to be modeled, start from the core Salesforce Consent Data Model's four levels (global, channel, contact point, purpose) rather than inventing a Health Cloud-specific consent scheme.
3. Before any PHI enters a Data 360 pipeline, an Agentforce agent flow, or any Einstein/LLM feature, treat BAA coverage as an open legal question to raise with whoever owns the Salesforce contract — do not assume the existing Health Cloud BAA extends automatically.
4. For field-level protection of specific PHI fields, know that base platform encryption-at-rest is not the same as field-level encryption — the latter needs Shield Platform Encryption specifically.

### Produce the artifact

A short escalation note for a real project:

> "Before we route [data type] through Data 360 / an Agentforce agent, we need contractual confirmation that the existing Health Cloud BAA covers that specific product surface — this is unconfirmed and carries real compliance risk if assumed. In the meantime, care team assignment governs record visibility for this patient's data; consent is tracked via the standard Consent Data Model (`ContactPointTypeConsent` for channel-level), but consent records are not confirmed to enforce access automatically, so [specific workflow] should not rely on that assumption without additional checks."

### Pitfalls

- Stating a specific sharing mechanism (a particular `__Share` object, a specific Apex managed-sharing pattern, a specific reason code) for care-team sharing — unverified, don't assert it.
- Assuming a signed consent record blocks something (access, an API read, a message send) without confirming that enforcement actually exists in that org's configuration.
- Assuming PHI is safe to route through Data 360, Agentforce, or Einstein features under the existing Health Cloud BAA — none of that extension is confirmed, and getting it wrong is a compliance failure, not a cosmetic bug.
- Treating "we signed a BAA" as equivalent to "we are HIPAA compliant" — the BAA is a prerequisite and a shared-responsibility framework, not a compliance guarantee on its own.
- Naming `CareTeam` / `CareTeamMember` as confirmed standard objects with a defined relationship to `CareProgramTeamMember` — this specific relationship is unverified.

### Terms used

- **BAA (Business Associate Agreement)** — the legal agreement Salesforce signs that must be in place before PHI enters an org; a prerequisite for compliance, not a guarantee of it.
- **Shield Platform Encryption** — the add-on required for field-level encryption of specific PHI fields (separate from default encryption at rest).
- **Care team** — the set of people (internal users, external providers, relatives) assigned to a patient, used as the basis for Health Cloud's record-sharing pattern.
- **Consent Data Model** — the core Salesforce object model (four levels: global, channel, contact point, purpose) that Health Cloud configures for consent, rather than having its own bespoke version.

### Going deeper

For the regulatory grounding behind HIPAA and PHI obligations themselves (not the Salesforce mechanics), see `../healthcare-telehealth-engineering/_index.md`. For how retention and audit trail work once you've got the access model right, continue to [Part 9](#part-9--audit-retention-and-operating-a-clinical-org-at-volume).

---

## Part 9 — Audit, Retention, and Operating a Clinical Org at Volume

### Intuition

A hospital doesn't just need to control who can see a chart today — it needs to be able to answer, months or years later, "who looked at this record, when, and what did it say at that time." That's the difference between access control (Part 8) and audit/retention (this part): access control is the lock on the door; audit and retention are the security camera footage and the archived paper trail that prove, after the fact, who came through and what the room looked like at any given moment.

### What's actually happening

Two Shield capabilities cover this ground in a Health Cloud org, and they answer different questions:

- **Event Monitoring** answers "who accessed what, from where, and when" — the access-log side of the story.
- **Field Audit Trail** answers "what did this field used to say, and for how long do we have to keep proof of that" — the field-history-retention side.

Field Audit Trail's specifics are concrete and worth knowing precisely:

- It raises the number of trackable fields to **up to 200 per object** (well beyond plain Field History Tracking's much smaller default limit).
- History is archived into the **`FieldHistoryArchive` big object** — a purpose-built storage type designed for very large volumes of historical records, distinct from a regular custom object.
- Retention is governed by a **`HistoryRetentionPolicy`** configured per object.
- Default behavior: field history is **archived after 18 months in production, 1 month in sandbox**, and archived data is retained for **10 years by default**, configurable anywhere from 0 to 10 years per object.
- Once history rows are archived into `FieldHistoryArchive`, they're **removed from the standard History related list** on the record — they still exist, just not in the same place you'd normally look.

```mermaid
stateDiagram-v2
    [*] --> ActiveField: Field change tracked
    ActiveField --> HistoryRelatedList: Change recorded on record's<br/>History related list
    HistoryRelatedList --> Archived: After 18 months (prod)<br/>or 1 month (sandbox)
    Archived --> FieldHistoryArchive: Stored in FieldHistoryArchive<br/>big object, removed from<br/>History related list
    FieldHistoryArchive --> Purged: Retained per HistoryRetentionPolicy<br/>(default 10 yrs, 0-10 configurable)
    Purged --> [*]
```

The contrast worth internalizing: plain Field History Tracking (the non-Shield baseline available in any Salesforce org) tracks fewer fields and has much thinner retention behavior. Field Audit Trail is the clinical-grade version, and in a HIPAA-adjacent org handling PHI, it's the kind of capability you'd expect to be turned on and configured deliberately per object, not left at defaults without review — object owners should decide the retention window per object based on actual regulatory or organizational retention requirements, not just accept whatever the default happens to be.

Beyond audit and retention specifically, actual data-volume ceilings in a clinical org — object record caps, how big objects like `FieldHistoryArchive` perform under heavy query load, Data 360 ingestion throughput limits — are not something confirmed here. Don't state numbers for those; they're genuinely org-size- and edition-dependent and need to be checked against current documentation or Salesforce's own guidance for the specific org in question.

### The workflow (copy this)

1. When PHI-bearing fields need historical accountability, confirm Field Audit Trail (not just plain Field History Tracking) is enabled for those objects — check the per-object field count against the 200-field ceiling if the object is heavily tracked.
2. For each object under Field Audit Trail, deliberately set the `HistoryRetentionPolicy` rather than accepting the 18-month-archive/10-year-retain default without checking whether that matches actual regulatory or contractual retention requirements for that data.
3. When someone can't find expected field history on a record, check whether it's aged into `FieldHistoryArchive` — it's still there, just not on the standard related list anymore.
4. Pair Field Audit Trail (what changed) with Event Monitoring (who looked at what) when building a full audit story — they answer different questions and neither substitutes for the other.
5. Don't quote specific volume or throughput ceilings for the org without checking current Salesforce documentation — treat any number you don't have a source for as unknown, not zero or unlimited.

### Produce the artifact

A short audit-configuration note for a compliance review:

> "PHI-bearing objects [list] have Field Audit Trail enabled, tracking up to 200 fields each. History archives to `FieldHistoryArchive` after the standard 18-month production window and is retained per each object's configured `HistoryRetentionPolicy` — currently set to [X years], reviewed against [retention requirement source]. Access-level auditing (who viewed what) is separately covered by Event Monitoring. Data-volume ceilings for this org's scale have not been independently verified against current platform limits and should be confirmed before [action] if volume is a concern."

### Pitfalls

- Assuming plain Field History Tracking is sufficient for PHI-bearing fields — it has a much lower field-count ceiling and thinner retention behavior than Field Audit Trail.
- Leaving `HistoryRetentionPolicy` at its default for every object without checking whether the default (18-month archive, 10-year retain) actually matches the org's real regulatory or contractual retention obligations.
- Looking for old field history on the standard related list after it's aged into `FieldHistoryArchive` — it's moved, not deleted.
- Quoting specific data-volume or throughput limits for a clinical org without a verified source — none were confirmed here.
- Treating Event Monitoring and Field Audit Trail as interchangeable — one is access logging, the other is field-change history and retention; a real audit story needs both.

### Terms used

- **Event Monitoring** — a Shield capability logging who accessed what, from where, and when.
- **Field Audit Trail** — a Shield capability tracking up to 200 fields per object, archiving history into the `FieldHistoryArchive` big object under a per-object `HistoryRetentionPolicy`.
- **`FieldHistoryArchive`** — the big object that stores archived field history once it ages out of the standard History related list.
- **`HistoryRetentionPolicy`** — the per-object configuration controlling how long archived field history is retained (default 10 years, configurable 0-10).

### Going deeper

For the platform-level mechanics of big objects, Shield, and Event Monitoring beyond their Health Cloud application, see `../salesforce-platform-development/_index.md`. Finally: how to decide when any of this machinery is worth reaching for at all, in [Part 10](#part-10--health-cloud-or-core-objects-making-the-call-and-owning-it).

---

## Part 10 — Health Cloud or Core Objects: Making the Call and Owning It

### Intuition

Health Cloud is a specialized toolkit, not a default. Reaching for it is like reaching for a surgical kit instead of a regular first-aid box — the right call when you're actually doing surgery, but overkill and unnecessarily complex if what you actually needed was a bandage. Every one of the previous nine parts described real, specific capability: FHIR-aligned clinical objects, care program enrollment machinery, care-team sharing, Shield-grade audit trails. All of that is licensed, configured, and operated with real weight. The question this final part answers is: when does a project actually need that weight, versus when is it solving a problem that plain core Salesforce objects (Accounts, Contacts, Cases, custom objects) already handle just fine?

### What's actually happening

There's no single documented decision tree for this — it's a judgment call informed by everything in Parts 1 through 9. But the shape of the decision follows directly from what Health Cloud actually adds versus what it costs:

**Reach for Health Cloud when:**
- The org needs to represent genuinely clinical facts (diagnoses, medications, encounters) in a way that has to interoperate with an EHR via FHIR/HL7 — Part 3's Clinical Data Model exists specifically for this, and building an equivalent from scratch on core objects means re-deriving FHIR alignment yourself, badly.
- The work involves structured program enrollment with eligibility rules, goals, and team assignment at any real scale — Part 4's Care Program Management model is purpose-built for exactly this pattern, and a custom junction-object version of the same thing tends to converge on reinventing most of it anyway.
- Patient-facing identity needs Account-level behavior (sharing, record types) rather than plain Contact behavior — Part 2's Person Account pattern.
- The org has genuine PHI-handling and compliance obligations that need Shield-grade audit trail, care-team-based sharing, and a signed BAA — Parts 8 and 9.
- Pre-built EHR integration patterns (MuleSoft Direct apps, the two native FHIR APIs) directly match the integration need — Part 6.

**Stay on core objects when:**
- The domain isn't actually clinical — it's adjacent (general customer service, non-health scheduling, a wellness product with no PHI or EHR seam) and doesn't need FHIR alignment, care-team sharing semantics, or PHI-grade audit trail.
- The volume and complexity don't justify the licensing and configuration overhead of standing up 40+ data models' worth of surface area when a handful of custom objects would do the same job with far less operational weight.
- The relationship structure doesn't actually need care-team-based sharing — standard role hierarchy, sharing rules, or simpler custom sharing already fit.
- Life Sciences Cloud, Data 360, or a different specialized product is actually the better fit for the specific job (Part 1) — picking Health Cloud reflexively because the domain is "healthcare-adjacent" is a common mis-scoping mistake.

```mermaid
flowchart TD
    Start{"Does the work involve<br/>genuine PHI, clinical facts,<br/>or EHR interoperability?"}
    Start -- "No" --> Core["Use core Salesforce objects<br/>(Accounts, Contacts, Cases,<br/>custom objects)"]
    Start -- "Yes" --> Q2{"Does it need care-team<br/>sharing, FHIR alignment,<br/>or program enrollment<br/>at real scale?"}
    Q2 -- "No, it's simpler than that" --> Core
    Q2 -- "Yes" --> Q3{"Is the actual target<br/>pharma/clinical-trials<br/>or life-sciences work?"}
    Q3 -- "Yes" --> LSC["Consider Life Sciences Cloud<br/>instead of Health Cloud"]
    Q3 -- "No" --> HC["Use Health Cloud<br/>(Clinical, Care Program,<br/>care-team sharing, Shield audit)"]
```

Owning the call also means owning its downstream consequences honestly: choosing Health Cloud commits the org to Person Account identity modeling (Part 2), FHIR-shaped clinical data with an EHR as system of record (Part 3), configuration-heavy 360 views that need deliberate object-visibility setup (Part 5), and a compliance posture that requires active attention rather than passive assumption (Part 8, Part 9). None of that is "free" just because the license is turned on. Conversely, choosing to stay on core objects for a healthcare-adjacent but non-clinical need isn't a lesser choice — it's often the more honest, lower-risk one, especially given how much of Health Cloud's real weight (BAA obligations, care-team sharing, Shield-grade retention) only pays for itself when the underlying need for it is real.

### The workflow (copy this)

1. Name the actual domain need in plain language before naming a product: "we need to track a diagnosis that syncs with an EHR" is a Health Cloud need; "we need to track a customer's health-adjacent preference with no PHI" often is not.
2. Check whether PHI is genuinely involved. If yes, the BAA, Shield-grade audit (Part 9), and care-team sharing (Part 8) considerations become mandatory, not optional — that's the point where the weight of Health Cloud starts paying for itself.
3. Check whether EHR interoperability (FHIR/HL7) is a real, near-term requirement, not a hypothetical future one — building the Clinical Data Model's FHIR alignment (Part 3) from scratch on core objects is expensive and easy to get subtly wrong; if you need it, use the purpose-built model rather than reinventing it.
4. If the domain is adjacent to healthcare but is actually pharma, clinical trials, or life-sciences patient engagement, check Life Sciences Cloud before defaulting to Health Cloud (Part 1).
5. If none of the above genuinely apply, resist the pull of "it sounds medical, so it must be Health Cloud" — plain core objects, sized to the actual requirement, are very often the more maintainable answer.

### Produce the artifact

A short scoping decision memo template:

> "Domain need: [plain description]. PHI involved: [yes/no, and why]. EHR/FHIR interoperability required: [yes/no, near-term or hypothetical]. Care-team-based sharing genuinely needed: [yes/no]. Decision: [Health Cloud / Life Sciences Cloud / core Salesforce objects], because [the specific need from Parts 1-9 that does or doesn't apply]."

### Pitfalls

- Reaching for Health Cloud because the domain "sounds medical" without checking whether PHI, FHIR interoperability, or care-team sharing are actually required.
- Building a custom, from-scratch clinical or program-enrollment model on core objects when Health Cloud's purpose-built equivalent (Parts 3, 4) would save real effort and avoid subtle correctness gaps, once the domain genuinely calls for it.
- Choosing Health Cloud for pharma/clinical-trials work that actually belongs to Life Sciences Cloud.
- Underestimating the ongoing compliance weight (BAA, Shield configuration, retention policy review) that comes bundled with a genuine Health Cloud PHI use case, and treating it as a one-time setup cost rather than an ongoing operational responsibility.

### Terms used

- **PHI (Protected Health Information)** — the class of data whose presence is the strongest single signal that Health Cloud's compliance machinery (BAA, Shield, care-team sharing) is actually warranted.
- **Scoping decision** — the deliberate, documented choice of Health Cloud versus Life Sciences Cloud versus core Salesforce objects, made against the actual domain need rather than surface-level domain resemblance.

### Going deeper

This closes the ladder. For the platform mechanics referenced throughout (Person Accounts, user-mode Apex data access, Shield, sharing), see `../salesforce-platform-development/_index.md`. For the regulatory and HIPAA grounding referenced in Parts 8-9, see `../healthcare-telehealth-engineering/_index.md`. To revisit any individual rung in isolation, the companion lesson files are `./lessons/L01-what-health-cloud-adds.md` through `./lessons/L10-health-cloud-or-core-objects.md`.
