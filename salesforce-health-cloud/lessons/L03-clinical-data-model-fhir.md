# Lesson 3 — The Clinical Data Model and Its FHIR Alignment

> **A prescription is not a pill, and Health Cloud makes you say so out loud**: the Clinical Data Model is built to align with FHIR v4.0 (R4) and switched on through a dedicated Setup toggle, and its terminology forces you to represent clinical facts with the same granularity clinicians and interoperability standards already use.

**Tier:** Novice  ·  **Lesson handle:** A one-page worksheet that places a short clinical scenario onto the correct four medication objects, names which object each clinical fact belongs on, and diagrams the projection boundary between the EHR and Salesforce.

---

## Intuition

Think about how a general contractor talks about a house versus how a structural engineer talks about the same house. The contractor says "we're doing the kitchen." That single sentence covers demolition, framing, plumbing rough-in, electrical, drywall, and finish carpentry — six different trades, six different permits, six different inspection sign-offs, all flattened into one conversational unit because "the kitchen" is a useful unit of thought for someone planning a renovation.

The structural engineer cannot talk that way. If an inspector asks "is the load-bearing wall between the kitchen and the dining room supported," the engineer cannot answer with "the kitchen's done." The engineer has to say which beam, which span, which load calculation, signed by whom, on which date. The vocabulary is more granular not because engineers are pedantic, but because the questions asked of that vocabulary are different: liability questions, safety questions, questions that get asked by a third party years later who was not in the room when the work happened.

CRM vocabulary is contractor vocabulary. A CRM person, describing a patient's medication, will happily say "the patient is on metformin." That is a perfectly good sentence for a call center agent scheduling a refill reminder. But it collapses four genuinely different facts into one: somebody *intended* metformin to be prescribed, somebody *filled* that prescription at a pharmacy, somebody *actually gave or the patient actually took* a dose, and the patient *reports*, in their own words, that they take metformin at breakfast. Those four facts have different owners, different timestamps, different levels of certainty, and — this is the part that matters for a system of record — they can disagree with each other. A doctor can prescribe a drug the pharmacy never fills. A patient can report taking a drug that was never formally prescribed in this system at all, because they got it from a different doctor before you ever met them.

FHIR is the structural engineer's vocabulary for healthcare data, arrived at over years of standards work across the entire industry, precisely so that "which fact is this, exactly" has an unambiguous answer that a hospital system, an insurer, and a CRM can all agree on when they hand data to each other. The Clinical Data Model is Health Cloud's adoption of that vocabulary inside Salesforce. Learning it is less like learning a new set of object names and more like learning to stop saying "the kitchen" and start saying which beam.

---

## What's actually happening

### The alignment, and the toggle

The Clinical Data Model is built to align with **FHIR v4.0, known as FHIR R4**, and it supports **HL7 v2.3 message types** as well. FHIR (Fast Healthcare Interoperability Resources) is the dominant modern standard for representing clinical information — patients, conditions, medications, observations — as discrete, addressable resources with a defined shape. HL7 v2 is an older, message-oriented standard still widely used for real-time clinical messaging (admit/discharge/transfer feeds, lab result deliveries) between hospital systems. Health Cloud's clinical objects are shaped so that data arriving in either format has a natural home.

This alignment is not automatic in every Health Cloud org. There is a Setup toggle named **"FHIR-Aligned Clinical Data Model"** that turns it on. That is the extent of what can be said with confidence here — the click path, the prerequisites for flipping it, and whether the choice is reversible once made are not confirmed, and you should not treat any specific sequence of steps as known. What you should take away as an engineer is the shape of the decision: this is not a passive schema that exists the moment you provision an org, it is something an admin deliberately activates, and deliberate activation is the kind of thing that belongs in a design review and a change ticket, not something quietly discovered three sprints into a project when someone's list view comes up empty.

### The core objects, and what each one actually represents

Here is the confirmed object set, organized around the shape of a real clinical encounter rather than alphabetically, because the alphabetical order hides the story.

**`ClinicalEncounter`** is the anchor. It represents a bounded interaction between a patient and the care system — a visit, an admission, a telehealth session. Almost everything else in the clinical picture either happened *during* an encounter or is *about* something that was first noted during one.

**`HealthCondition`** represents a diagnosis or clinical condition attributed to the patient — "type 2 diabetes," "hypertension." Notice this is a condition, not a symptom and not a single lab value. It is the clinician's conclusion, and conclusions have their own lifecycle: onset, resolution, recurrence.

**`ClinicalServiceRequest`** represents an order for something to be done — a lab test to run, an imaging study to perform, a referral to another provider. This is a request for a *service*, distinct from a request for a *medication*, which gets its own object family below.

**`DiagnosticSummary`** and **`CareObservation`** hold the results side of the ledger. A `CareObservation` is a discrete measured or reported fact — a blood pressure reading, a lab value, a symptom the patient reports. `DiagnosticSummary` sits at a higher level, summarizing the outcome of a diagnostic process. The distinction mirrors the real workflow: individual observations get collected, and then a diagnostic conclusion gets written up from them.

**`PatientImmunization`** records a vaccine administered to the patient — its own object because immunization has its own regulatory reporting requirements, its own schedule logic, and its own standard code sets, distinct from ordinary medication administration.

**`AllergyIntolerance`** records a documented allergy or intolerance. This one deserves a beat of respect: an allergy record is one of the few clinical facts that, if wrong or missing, can directly injure a patient within minutes. It is a small object with an outsized responsibility.

**`CarePerformer`** and **`HealthcareFacility`** are the "who and where" objects. `CarePerformer` represents the clinician or care team member responsible for or involved in a clinical act. `HealthcareFacility` represents the physical location — a hospital, a clinic, a specific department — where care was delivered. Neither of these is exotic; they are the FHIR-flavored equivalent of "which employee, which office," except shaped to interoperate with facility and provider identifiers that come from outside Salesforce entirely.

**`CodeSet`** and **`CodeSetBundle`** are not clinical facts at all — they are the terminology infrastructure that makes every object above meaningful across systems. More on these below, because they are easy to skip past and expensive to skip past.

The four medication objects — `MedicationRequest`, `MedicationStatement`, `MedicationAdministration`, `MedicationDispense` — get their own section, because they are the single best teaching example in this whole model for *why* FHIR draws distinctions that CRM instinct wants to collapse.

### The worked example: four medication objects, one drug, four different truths

Picture a single, ordinary clinical event: a patient goes to see their doctor for a check-up and comes away being managed for high blood pressure with a common medication — call it drug X. A CRM-minded engineer, asked to model this, reaches for one table: `Medications`, with a `patient_id`, a `drug_name`, a `dosage`, and a `status` field that gets updated in place as things happen. That one table cannot honestly represent what actually occurs, because what actually occurs is four separate facts, generated by four separate parties, at four separate times, any of which can happen without the others:

**`MedicationRequest`** is created the moment the doctor decides to prescribe drug X. This is the *order* — an instruction, not an event that happened to the patient's body. It exists the instant the doctor clicks "prescribe," before the patient has left the building, before any pharmacy has seen it. If the patient never fills the prescription, the `MedicationRequest` still exists and is still true — it accurately records that a request was made. Deleting or hiding it because the patient didn't fill it would erase the doctor's decision, which is exactly the kind of decision a malpractice review or a quality-of-care audit needs to see.

**`MedicationDispense`** is created when the pharmacy actually hands the patient a bottle of pills. This is a fulfillment event owned by the pharmacy, not the prescriber. It can happen days after the request, at a pharmacy the prescribing doctor has no visibility into, and it can partially fulfill the request — thirty days of a ninety-day prescription, say, because that's what insurance authorized this cycle. `MedicationDispense` answers "did the patient get the physical medication," which is a different question from "did the doctor want them to have it."

**`MedicationAdministration`** is created when someone documents that a specific dose was actually given — most relevant in a clinical setting like a hospital or infusion center where a nurse administers medication directly and charts it, dose by dose, time by time. In an outpatient setting where the patient self-administers at home, this event often does not get documented in the clinical system at all, which is itself informative: the absence of `MedicationAdministration` records for a home medication is normal, not a data-quality bug.

**`MedicationStatement`** is created from the patient's own report — "I've been taking drug X every morning with breakfast for the last six months." This is self-reported and can originate entirely outside this care episode: a new doctor doing an intake interview records what the patient says they take, including drugs prescribed by other doctors the system has no `MedicationRequest` for at all. `MedicationStatement` is deliberately lower-certainty than the other three — it is what the patient believes is true about their own regimen, which is valuable precisely because it can catch cases where the "official" record and lived reality have drifted apart.

Four objects, one drug, and at any given moment they can tell four different, all individually true, stories: the doctor requested a 90-day supply (`MedicationRequest`), the pharmacy has so far dispensed 30 days of it (`MedicationDispense`), a nurse charted two doses during a hospital stay in the middle of that period (`MedicationAdministration`), and the patient, when asked, reports taking it "usually" (`MedicationStatement`). A single-table CRM model has no way to hold all four of those without one of them silently overwriting another, or without inventing ad hoc status flags that nobody outside the original developer will ever fully understand. The FHIR-aligned model refuses to collapse them, because clinically, they are not the same fact, and conflating them is exactly the kind of error that produces a wrong medication list at the moment it matters most.

The lifecycle across these four is not strictly linear — a `MedicationStatement` can exist with no corresponding `MedicationRequest` at all, and a `MedicationRequest` can exist and be discontinued with no `MedicationDispense` ever created. Treat the diagram below as the common path through a system that in practice branches constantly.

```mermaid
stateDiagram-v2
    [*] --> Requested: Prescriber creates MedicationRequest
    Requested --> Dispensed: Pharmacy creates MedicationDispense
    Requested --> Discontinued: Prescriber cancels order
    Dispensed --> Administered: Clinician documents dose given<br/>via MedicationAdministration
    Dispensed --> [*]: Patient self-administers,<br/>no chart entry expected
    Administered --> [*]
    Discontinued --> [*]

    [*] --> SelfReported: Patient reports use during intake
    SelfReported --> SelfReported: Restated at later visits
    SelfReported --> [*]

    note right of Requested
        MedicationRequest = the order
        Owned by prescriber
    end note
    note right of Dispensed
        MedicationDispense = the fill
        Owned by pharmacy
    end note
    note right of Administered
        MedicationAdministration = the dose given
        Owned by administering clinician
    end note
    note right of SelfReported
        MedicationStatement = what the patient says
        Owned by the patient's own report
    end note
```

### Why terminology is not decoration: `CodeSet` and `CodeSetBundle`

It is tempting to treat `CodeSet` and `CodeSetBundle` as a minor, technical footnote — "some kind of picklist infrastructure" — and move on to the objects that feel like they hold the real clinical content. That instinct is backwards, and it is worth spending a paragraph on why.

A `HealthCondition` record that stores the free-text string "diabetes" is nearly useless the moment it needs to interoperate with anything outside the one screen a human is looking at. Is it type 1 or type 2? Gestational? In remission? A downstream system — a quality-reporting program, an insurer's eligibility engine, a public-health surveillance feed — cannot safely act on a free-text string. What it needs is a coded value from a recognized terminology: an ICD-10 code, a SNOMED CT concept, an RxNorm identifier for a drug. `CodeSet` is the object family that holds these standard coded terms, and `CodeSetBundle` groups related codes together — the kind of grouping you'd want when a single clinical concept has equivalent representations across multiple terminology systems, or when a workflow needs a curated subset of a much larger code system.

This matters for a very concrete reason: **the terminology is what makes the record portable.** A `HealthCondition` coded correctly against a recognized standard can be understood, unambiguously, by a system that has never seen your org before — an insurer's claims engine, a public-health registry, a specialist's EHR on the other side of an integration. A `HealthCondition` with a free-text description can only be understood by a human reading that specific screen. In a domain where records routinely need to leave the org they were created in — for claims, for care coordination, for regulatory reporting — terminology is not a nice-to-have field. It is the mechanism that determines whether the record can do its job at all once it leaves your screen.

### The 360 view of a patient, assembled

Putting the objects together, a single patient's clinical picture in Salesforce looks roughly like this — one Person Account at the center, with encounters as the hub connecting conditions, observations, medication objects, and immunizations, all optionally coded against standard terminology.

```mermaid
erDiagram
    PATIENT ||--o{ CLINICAL_ENCOUNTER : "has"
    CLINICAL_ENCOUNTER ||--o{ HEALTH_CONDITION : "notes"
    CLINICAL_ENCOUNTER ||--o{ CARE_OBSERVATION : "records"
    CLINICAL_ENCOUNTER ||--o{ CLINICAL_SERVICE_REQUEST : "orders"
    CLINICAL_ENCOUNTER ||--o{ MEDICATION_REQUEST : "prescribes"
    CLINICAL_ENCOUNTER }o--|| HEALTHCARE_FACILITY : "occurs at"
    CLINICAL_ENCOUNTER }o--|| CARE_PERFORMER : "attended by"

    MEDICATION_REQUEST ||--o{ MEDICATION_DISPENSE : "fulfilled by"
    MEDICATION_DISPENSE ||--o{ MEDICATION_ADMINISTRATION : "leads to"
    PATIENT ||--o{ MEDICATION_STATEMENT : "self-reports"

    PATIENT ||--o{ ALLERGY_INTOLERANCE : "has documented"
    PATIENT ||--o{ PATIENT_IMMUNIZATION : "received"
    CLINICAL_ENCOUNTER ||--o{ DIAGNOSTIC_SUMMARY : "concludes with"

    HEALTH_CONDITION }o--|| CODE_SET : "coded against"
    CARE_OBSERVATION }o--|| CODE_SET : "coded against"
    MEDICATION_REQUEST }o--|| CODE_SET : "coded against"
    ALLERGY_INTOLERANCE }o--|| CODE_SET : "coded against"
    CODE_SET }o--o{ CODE_SET_BUNDLE : "grouped into"
```

### The projection principle

Here is the idea to hold onto after every object name has blurred together: **none of this data originates in Salesforce.** The intended source of the Clinical Data Model is an EHR (electronic health record) — the hospital's or clinic's actual clinical system of record — arriving via integration middleware. Salesforce is not where the doctor charts the encounter. Salesforce is where a shaped, timed copy of that charting lands, for the purposes Salesforce is good at: giving a care coordinator or a call-center agent a usable picture, powering outreach workflows, feeding a patient-facing portal.

Treat every clinical object as a **projection**, not a source of truth, and two engineering habits follow immediately. First, every clinical record needs **provenance** — some way of knowing which system it came from and, ideally, an identifier that lets you trace it back to the original EHR record, because "I have a `HealthCondition` record" is a much weaker claim than "I have a `HealthCondition` record that traces to encounter 48213 in the hospital's EHR, ingested at 3:14 AM today." Second, every clinical record needs a notion of **freshness** — some way of knowing how stale it might be, because a projection that silently falls out of sync with its source is worse than no projection at all: it looks authoritative on screen while quietly being wrong. A blood-pressure reading from six months ago displayed with the same visual weight as one from this morning is a UX bug with clinical consequences.

This is the single most important habit shift this lesson is trying to produce: when you look at a `MedicationRequest` record in Salesforce, the correct question is never just "what does this say," it is "what does this say, as of when, according to which system, and how do I know if it's still true." A projection that forgets it is a projection eventually gets treated as ground truth by someone downstream who had no way of knowing otherwise.

```mermaid
flowchart TD
    A["Clinical fact happens:<br/>doctor prescribes, nurse charts a dose,<br/>lab result comes back"] --> B{"Where does this<br/>fact live?"}
    B -->|"System of record"| C["EHR<br/>(hospital / clinic clinical system)"]
    C --> D["Integration middleware<br/>FHIR / HL7 v2 message"]
    D --> E["Salesforce Clinical Data Model<br/>ClinicalEncounter, HealthCondition,<br/>MedicationRequest, etc."]
    E --> F["Care coordinator view,<br/>outreach workflow,<br/>patient-facing portal"]

    C -.->|"remains authoritative"| C
    E -.->|"is a shaped, timed COPY<br/>needs provenance + freshness"| E

    style C fill:#2b6cb0,color:#fff
    style E fill:#805ad5,color:#fff
```

---

## The workflow (copy this)

Use this sequence any time you are handed a clinical requirement — "show the patient's current medications," "flag patients with an active diagnosis of X," "surface today's vitals" — and need to figure out which object actually holds the fact.

1. **Ask which party generated the fact.** A prescriber's decision, a pharmacy's fulfillment, a clinician's charted dose, or the patient's own report? This single question resolves most of the medication-object confusion immediately — if the answer is "the patient told us," you are looking for `MedicationStatement`, full stop, regardless of what the requirement's author called it.

2. **Ask whether the fact is an order, an event, or a conclusion.** Orders (`ClinicalServiceRequest`, `MedicationRequest`) represent intent. Events (`CareObservation`, `MedicationAdministration`, `MedicationDispense`, `PatientImmunization`) represent something that actually happened. Conclusions (`HealthCondition`, `DiagnosticSummary`) represent a clinical judgment reached from evidence. A requirement phrased loosely — "track the patient's diagnoses" — almost always means the conclusion object, `HealthCondition`, not an event object.

3. **Check whether the fact needs to travel outside the org.** If a downstream system (payer, registry, another provider) will ever need to consume this fact, it needs a `CodeSet` reference, not just a label field. If it only ever needs to be read by a human on one screen inside this org, coding is still good practice but the cost of skipping it is lower.

4. **Trace the fact back to its encounter, if it has one.** Most clinical facts are not free-floating — they belong to a `ClinicalEncounter`. If your requirement can't answer "which visit did this come from," that's worth raising before you build anything, because it usually means the source system's context got lost somewhere in the integration.

5. **Ask "how do I know this is current."** For any clinical object you're about to surface in a UI, identify what tells you the data's age and source. If nothing does, flag it — this is a gap that will eventually produce a wrong answer shown with full confidence.

6. **Do not assume the toggle is on, or reversible.** If a requirement depends on the FHIR-aligned Clinical Data Model being active, confirm with whoever owns the org's Setup configuration rather than assuming. This is an org-level decision, not a per-feature one.

---

## Produce the artifact

The deliverable for this lesson is a one-page worksheet: a short clinical scenario, mapped onto the correct objects, with the projection boundary explicitly drawn.

```
CLINICAL SCENARIO WORKSHEET
============================

Scenario (2-4 sentences, plain language):
  [Describe a realistic sequence of clinical events involving a patient,
   e.g.: "Patient visits clinic, is diagnosed with a condition, is
   prescribed a medication, picks it up from the pharmacy a week later,
   and reports at a follow-up visit that they've been taking it daily."]

Fact-by-fact mapping:

  Clinical fact                          | Object                  | Why this object, not another
  ----------------------------------------|--------------------------|-------------------------------------
  [e.g. Doctor diagnoses condition]       | HealthCondition          | [Conclusion reached by clinician]
  [e.g. Doctor orders lab test]           | ClinicalServiceRequest   | [Order, not yet performed]
  [e.g. Lab result comes back]            | CareObservation          | [Discrete measured/reported fact]
  [e.g. Doctor prescribes medication]     | MedicationRequest        | [Order/intent, prescriber-owned]
  [e.g. Pharmacy fills prescription]      | MedicationDispense       | [Fulfillment event, pharmacy-owned]
  [e.g. Patient reports taking it daily]  | MedicationStatement      | [Self-report, may predate/exceed
                                          |                          |  what was formally ordered here]
  (add rows as needed)

Encounter anchor:
  Which ClinicalEncounter does this scenario belong to?
  [Name/describe the visit these facts trace back to]

Terminology check:
  Which facts above would break if handed to an outside system
  (insurer, registry, another provider) without a CodeSet reference?
  [List them and name a plausible terminology, e.g. "the diagnosis
   would need an ICD-10 or SNOMED CT code to be understood downstream"]

Projection boundary:
  Source of truth (EHR system, described generically): ____________
  How does this record know it's current?
    Provenance signal: ____________ (what tells you where it came from)
    Freshness signal:  ____________ (what tells you how stale it might be)
  What happens today if the EHR source updates but Salesforce doesn't
  get the update? [One or two honest sentences.]
```

Fill this out for a scenario from a system you're working on, or invent a plausible one if you don't have one yet. The value is in forcing yourself to name the object for each fact and defend the choice in one sentence — if you can't defend it, you probably haven't actually distinguished the facts yet.

---

## Pitfalls

**Pitfall 1: Collapsing the four medication objects into "the patient's medication list."**
The single most common mistake, and the one this lesson spent the most time on. A UI that shows "current medications" without distinguishing requested, dispensed, administered, and self-reported will eventually show something false with full confidence — a drug the doctor discontinued last month but the patient still reports taking, displayed as if it's the current active regimen.
*The tell:* a single medications table or list view with one status field that gets overwritten as things change.
*Fix:* keep the four objects distinct in the data model and make an explicit UI decision about which one (or which combination) answers the specific question a screen is asking — "what's prescribed" and "what's the patient actually taking" are different screens with different answers.

**Pitfall 2: Treating a Salesforce clinical record as authoritative.**
It is easy to forget, three integrations and one migration later, that the `HealthCondition` record on screen is a copy. Once someone builds a workflow that writes back to it as if it were the source of truth, you have created two systems that can silently diverge with no reconciliation process.
*The tell:* a Salesforce user or automation editing a clinical object's core clinical fields directly, with no corresponding update flowing back to the EHR.
*Fix:* be explicit in design about which fields are EHR-owned (read-only projections) versus which are Salesforce-native additions (notes, outreach status) that are genuinely owned here.

**Pitfall 3: Storing diagnoses, conditions, or drugs as free text instead of coded values.**
Free text is fast to build and feels fine in a demo. It becomes a liability the first time the record needs to leave the org or be aggregated for a report.
*The tell:* a picklist or text field for "condition" or "medication" that was populated by whoever built the form, not sourced from a recognized terminology.
*Fix:* route clinical values through `CodeSet` / `CodeSetBundle` wherever the fact might ever need to be understood outside this one screen — which, for most clinical data, is nearly always eventually.

**Pitfall 4: Assuming the FHIR-aligned model is already active.**
Because the toggle exists at the Setup level and its enablement details aren't fully documented here, it's tempting to just assume every Health Cloud org has it on. Building against objects or field expectations that depend on the toggle, without confirming it, risks a nasty surprise mid-project.
*The tell:* a data-model design doc that references the Clinical Data Model objects with no line acknowledging that the toggle's state needs to be confirmed with the org's admin.
*Fix:* treat "is the FHIR-aligned Clinical Data Model on in this org" as a discovery question to answer explicitly and early, the same way you'd confirm which edition or which integration middleware is in play.

**Pitfall 5: Confusing an event object with a conclusion object.**
`CareObservation` (a discrete measured fact) and `DiagnosticSummary` (a conclusion drawn from evidence) get blurred together because both feel like "results." But a single observation is not the same thing as the diagnostic story built from a series of them.
*The tell:* a requirement that says "show the diagnostic result" and gets implemented against raw observation records with no summarization step.
*Fix:* ask whether the requirement wants the raw measured data points or the clinical conclusion drawn from them, and pick the object that matches.

**Pitfall 6: Ignoring provenance and freshness because "the data's already there."**
Once a clinical record exists in Salesforce, it's easy to treat its mere presence as sufficient — the hard part (getting it there) is done, so why worry further. This ignores that the record's usefulness depends entirely on trusting its age and origin.
*The tell:* a patient-facing or care-team-facing screen displaying a clinical value with no indication of when it was last updated or where it came from.
*Fix:* design provenance and freshness display in from the start for any clinical projection — even a simple "last updated" timestamp and source label materially changes how a clinician or coordinator should trust what they're looking at.

---

## Terms used

- **FHIR (Fast Healthcare Interoperability Resources)** — the modern standard for representing clinical data as discrete, addressable resources with defined shapes, designed to let different healthcare systems exchange data with a shared, unambiguous vocabulary. The Clinical Data Model is built to align with **FHIR v4.0, known as FHIR R4**.

- **HL7 v2** — an older, message-oriented clinical data standard, still widely used for real-time messaging between hospital systems (e.g., admit/discharge/transfer feeds). The Clinical Data Model supports HL7 v2.3 message types alongside its FHIR alignment.

- **`ClinicalEncounter`** — the anchor object representing a bounded patient interaction (a visit, admission, or telehealth session) that most other clinical objects attach to.

- **`HealthCondition`** — a diagnosed or clinical condition attributed to the patient; a clinical conclusion with its own onset/resolution lifecycle, not a single symptom or lab value.

- **`ClinicalServiceRequest`** — an order for a non-medication clinical service: a lab test, an imaging study, a referral.

- **`MedicationRequest`** — the prescriber's order/intent for a medication; exists the moment the prescribing decision is made, independent of whether it's ever filled.

- **`MedicationDispense`** — the pharmacy's fulfillment event; records that physical medication was handed to the patient, potentially partially and potentially with a delay from the request.

- **`MedicationAdministration`** — a charted record that a specific dose was actually given, typically in settings where a clinician administers and documents dose-by-dose (e.g., hospital, infusion center).

- **`MedicationStatement`** — the patient's self-report of what they take; lower-certainty by nature, and can exist independent of any `MedicationRequest` in this system.

- **`DiagnosticSummary`** — a higher-level summary of a diagnostic process's outcome, distinct from the individual data points that fed it.

- **`CareObservation`** — a discrete measured or reported clinical fact (a vital sign, a lab value, a patient-reported symptom).

- **`PatientImmunization`** — a recorded vaccine administration, kept distinct from ordinary medication administration due to its own regulatory and scheduling requirements.

- **`AllergyIntolerance`** — a documented patient allergy or intolerance; a small object whose accuracy carries outsized clinical-safety weight.

- **`CarePerformer`** — the clinician or care team member responsible for or involved in a clinical act.

- **`HealthcareFacility`** — the physical location (hospital, clinic, department) where care was delivered.

- **`CodeSet`** / **`CodeSetBundle`** — the terminology infrastructure: standard coded terms (e.g., from recognized clinical terminologies) and curated groupings of related codes, which make clinical objects portable and interoperable outside the org rather than legible only on one screen.

- **Projection** — the framing that Salesforce clinical objects are a shaped, timed copy of data whose system of record is an EHR reached via integration middleware, not the clinical source of truth itself; every projected record needs provenance (where it came from) and freshness (how current it is) designed in.

- **FHIR-Aligned Clinical Data Model (Setup toggle)** — the named Setup control that activates FHIR-aligned clinical objects in a Health Cloud org. Its click path, prerequisites, and reversibility are not addressed here; confirm its state with the org's admin before building against it.

---

## Going deeper

**Read:** Salesforce's own developer documentation for the Clinical Data Model is the primary reference for exact object relationships and field-level detail as your org's version evolves — treat it as the authority over any secondary summary, including this lesson, once you're doing hands-on configuration. Alongside it, spending an hour with the plain-language FHIR R4 resource descriptions for `MedicationRequest`, `MedicationDispense`, `MedicationAdministration`, and `MedicationStatement` on the standard's own reference site will make the four-object distinction feel less like Salesforce arbitrariness and more like industry-wide consensus — because it is.

**Practice:** Take a clinical scenario you've heard described casually — even a personal one, like "I take my blood pressure medication every morning but I ran out last week" — and force yourself to name which of the four medication objects each clause maps to. "I take it every morning" is a `MedicationStatement`. "I ran out" implies a `MedicationDispense` happened in the past and the supply is now exhausted, which is itself informative: the absence of a recent dispense record is a fact, not a gap.

**Reflect:** Pick one clinical field you've seen displayed in a UI — real or hypothetical — and ask: if I could not see any timestamp or source label next to this value, would I still trust it enough to act on it? If the honest answer is no, that field is a candidate for the provenance-and-freshness treatment described in this lesson's closing section, and probably needs a design conversation before it needs more code.

**Bridge to Lesson 4:** This lesson stayed inside a single encounter's worth of clinical facts — one patient, one diagnosis, one prescription, traced carefully object by object. But Health Cloud's clinical picture is only half the story; the other half is not about what happened clinically at all, but about which structured *program* a patient or member is enrolled in — a wellness program, a financial assistance program, a disease-management track — and how that enrolment is tracked, eligibility-checked, and reported on over time. Lesson 4 turns from the clinical vocabulary you just learned to the care-program vocabulary that sits alongside it, with its own objects and its own logic for who's enrolled in what.
