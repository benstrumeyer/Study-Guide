# Health Cloud or Core Objects: Making the Call and Owning It

> The genuine adopt-or-build tradeoff, sequencing by reversibility, and the three architect judgments that decide whether the org survives its own choices.

**Tier:** Architect  ·  **Lesson handle:** Write an adopt-or-build decision memo for a hypothetical clinical-adjacent product, sequence the rollout by reversibility with the BAA scope gating the integration topology, and draw the boundary line for any part of the model you extend rather than adopt wholesale.

---

## Intuition

Imagine you're a general contractor and a client asks you to build a commercial kitchen. You have two paths. You can buy a prefabricated modular kitchen unit — walls, hoods, plumbing, electrical, health-code compliance all pre-solved by a manufacturer who ships thousands of these — and bolt it into your building. Or you can frame it yourself from raw lumber, run your own gas lines, and get your own inspector sign-off.

The prefab unit is obviously faster and safer if you're building a kitchen. It is obviously the wrong choice if what you're actually building is a nail salon that happens to want a small break-room sink. Nobody would frame a custom kitchen from scratch for a break-room sink, and nobody would buy the industrial modular kitchen for a nail salon either. The mistake isn't picking the wrong answer — it's not asking the question. Teams default to "we're in Salesforce, so obviously Health Cloud" or "we're not a hospital, so obviously build it ourselves," without ever pricing out what each path actually costs and what it locks them into.

This lesson refuses that default. It gives you the actual axes the decision turns on — data exchange, PHI exposure, domain breadth, existing investment — and then, because picking the model is only the first move, it gives you the order to build in so that every step you take is the cheapest one to undo if you're wrong. You'll close by learning to spot the failure mode that looks like a compromise but is actually the worst of both options: a hybrid model with no written boundary, where nobody can say with confidence which fields are governed by the standard object's assumptions and which are just custom columns wearing a clinical object's name tag.

---

## What's actually happening

### The two things being decided are not the same decision

"Should we adopt Health Cloud" and "should we hold PHI at all" are two separate questions that get collapsed into one conversation constantly, and collapsing them is where teams go wrong. A product can be clinical-adjacent — scheduling, care coordination logistics, provider directories — without ever touching a diagnosis code, a lab result, or a medication. A product can also be undeniably clinical and still choose to keep PHI out of Salesforce entirely, storing only pointers and letting a dedicated system of record hold the sensitive payload. Health Cloud's data model — the Clinical Data Model in particular — exists to make FHIR-aligned clinical data easy to represent *inside* Salesforce. If your product's honest shape doesn't require that, adopting the domain models buys you objects, page layouts, and vocabulary you don't need, and it buys you the operational weight of protecting a category of data you didn't have to bring in-house.

So the first move in any adopt-or-build conversation is naming, out loud, whether this product actually needs to hold protected health information as a system of record, or whether it's adjacent — touching health workflows, patient-facing UX, or provider relationships without being the authoritative store for clinical facts.

### What adoption actually buys you

Health Cloud (branded Agentforce Health, still the same underlying platform and API surface) earns its cost in a specific, narrow set of situations, and being honest about how narrow that set is matters more than being enthusiastic about the product.

**You are exchanging clinical data with EHRs, payers, or health information exchanges.** This is the strongest signal by a wide margin. The Clinical Data Model is built to align with FHIR v4.0 (R4) and supports HL7 v2.3 message types — objects like `ClinicalEncounter`, `HealthCondition`, `MedicationRequest`, `AllergyIntolerance`, and `DiagnosticSummary` exist specifically to be shaped like the FHIR resources that EHR systems already speak. If your integration story is "receive clinical facts from an external system, hold them, surface them to a case worker or care coordinator," you are the target user of this model. Building your own version of a FHIR-shaped clinical object set — getting the resource boundaries, the coding-system fields, and the reference relationships right — is a multi-year standards-tracking effort that a small platform team should not take on as a side project.

**You need more than one shipped domain, not just one object.** Health Cloud ships around 40 named data models across roughly 80 objects — Clinical, Care Program Management, Utilization Management, Provider Network Management, Medication Management, and more. If your product genuinely spans two or three of these — say, care program enrollment *and* clinical encounter history *and* provider network data — the value compounds, because the domains are designed to reference each other (a `CareProgramEnrollee` sitting alongside clinical history on the same Person Account, surfaced together on a configured Enhanced Health Timeline). If you only need one narrow slice of one domain, that compounding value mostly evaporates and you're paying for the other 39 models you'll never touch.

**Prebuilt MuleSoft Direct integration apps match your real sources.** Salesforce documents a specific, named list of integration apps — bulk EMR data ingestion, C-CDA document extraction, CDS Hooks-based EMR workflow integration, FHIR Subscription for utilization management, athenahealth's integration client, QHIN integration, and others. If the system on the other end of your integration is one this list already targets, you are buying a maintained mapping instead of hand-rolling one, and you inherit fixes when the vendor's API changes instead of owning that maintenance yourself. If your actual source is a bespoke internal system or a EHR vendor with no app on that list, this advantage disappears — you'd be writing custom integration code either way, on top of either object model.

**Hiring and model longevity matter to you.** A domain model that a large ecosystem of admins, consultants, and ISVs already knows how to configure is a real asset when you need to staff a team or hand the org to someone else later. Object names, field names, and API contracts in the Clinical and Care Program data models have stayed stable through the entire 2025–2026 rebrand — the branding churned, the schema didn't. That stability is itself a hiring and longevity signal: you're not betting on a model that might be pulled out from under you.

**Your clinical UI needs are close to what ships.** The Patient Card is configured from the Health Cloud Lightning Admin app, and the Enhanced Health Timeline is a drop-in Lightning component where you choose which objects appear. If a configured 360-view of a patient — care team, conditions, medications, encounters, timeline — is close to what the product needs, you are assembling from parts that already exist. If your UI vision is a fundamentally different shape (a kanban board, a map-based provider directory, a consumer-facing app with no admin-configured record page at all), the configuration surface stops being a shortcut and starts being something you're fighting.

### What building on core objects actually buys you

The pull toward "just use standard Account, Contact, Case, and Custom Objects" is not laziness when it is grounded in one of these honest conditions.

**The product is health-adjacent, not clinical.** A scheduling tool for physical therapy appointments, a provider-review directory, an internal tool for tracking credentialing paperwork — none of these need a FHIR-aligned clinical model. Modeling a `Contact` as a patient and a `Case` as an appointment request is not a compromise; it is the correctly-sized solution, and reaching for Health Cloud's Clinical Data Model here is over-fitting the tool to a fantasy of the product's future rather than its actual shape today.

**You hold no PHI and can credibly keep it that way.** This is a design commitment, not just a current-state observation — it has to be true by architecture (no field anywhere stores a diagnosis, a lab value, a medication, a mental-health flag) and defensible under audit, not just true today by accident. If a product is credibly PHI-free, none of Health Cloud's PHI-shaped protections — the domain objects, the FHIR alignment, the care-team sharing pattern — are buying you anything, because there's nothing sensitive for them to protect.

**The domain models you'd depend on are the ones whose behavior is unverifiable.** This is the honest, uncomfortable version of "build it yourself": sometimes the reason to avoid a standard object isn't that core objects are better, it's that you cannot get a straight answer on how the standard model actually behaves, and shipping a clinical-adjacent feature on a mechanism you can't verify is worse than shipping something simpler you fully understand. Concretely, in this domain: the exact sharing mechanism behind care-team-based visibility is not documented anywhere verifiable, and neither is the full Integrated Care Management object inventory. If your feature's correctness would depend on exactly how `CareTeam` access propagates, or on objects like `CarePlanTemplate` or `CareGoal` whose fields were never confirmed, you are building on sand no matter how official the object names sound. Build the narrower, verifiable thing on core objects instead, and revisit the domain model once its behavior is confirmed through direct testing in your own org or an authoritative source you can point to.

**Existing managed-package investment dominates migration cost.** Some orgs already have years of business logic, reporting, and integration wired to the legacy managed package (the `HealthCloudGA__` namespace) — the older pattern where a patient is an Individual (Account plus Contact) with a Care Plan lookup to a Case record. Salesforce has moved feature development away from that package toward standard objects, but nothing confirmed says the package is deprecated or gives it an end-of-life date — do not claim otherwise, and do not let a migration plan assume a retirement clock that hasn't been set. If ripping out that investment costs more than the standard model would ever save you, staying is a legitimate engineering call, made with eyes open, not inertia dressed up as a decision.

### Deciding: the tree

```mermaid
flowchart TD
    Start(["New clinical-adjacent<br/>product or feature"]) --> Q1{"Does this hold PHI<br/>as a system of record?"}

    Q1 -- "No — adjacent only" --> Q1b{"Can that stay true<br/>by design, not luck?"}
    Q1b -- "Yes, credibly" --> Core1["Build on core objects<br/>Account / Contact / Case / Custom"]
    Q1b -- "Not sure — scope creep likely" --> Reassess1["Stop. Get product scope<br/>pinned down before choosing a model"]

    Q1 -- "Yes" --> Q2{"Do you exchange clinical<br/>data with an EHR, payer, or HIE?"}
    Q2 -- "Yes, FHIR/HL7 shaped" --> Q3
    Q2 -- "No external clinical feed" --> Q2b{"Multiple shipped domains<br/>needed at once?"}

    Q2b -- "Yes, 2+ domains" --> Q3
    Q2b -- "No, one narrow slice" --> Q2c{"Legacy managed-package<br/>investment already exists?"}
    Q2c -- "Yes, migration cost dominates" --> Legacy["Extend the existing<br/>managed-package model"]
    Q2c -- "No prior investment" --> Core2["Build narrow feature<br/>on standard/custom objects"]

    Q3{"Would correctness depend on<br/>an unverified domain object<br/>or sharing mechanism?"}
    Q3 -- "Yes" --> Verify["Do not build on it yet.<br/>Verify behavior in your own org<br/>or fall back to core objects<br/>for that slice"]
    Q3 -- "No, confirmed objects only" --> Adopt["Adopt Health Cloud<br/>Clinical + relevant domain models"]

    style Adopt fill:#1a5f3f,color:#fff
    style Core1 fill:#1a3f5f,color:#fff
    style Core2 fill:#1a3f5f,color:#fff
    style Legacy fill:#5f4f1a,color:#fff
    style Verify fill:#5f1a1a,color:#fff
    style Reassess1 fill:#5f1a1a,color:#fff
```

Read the tree as a series of refusals, not a single yes/no gate. The right-hand branches keep asking "but is the specific thing you'd depend on actually solid," because the failure mode this lesson cares about most isn't picking Health Cloud when core objects would do — it's adopting the *name* of a domain model while depending on behavior nobody can confirm.

### Sequencing by reversibility

Once you've made the adopt-or-build call, the order you execute in matters as much as the call itself, because some of these steps are cheap to undo and some are effectively permanent. The rule: do the reversible, information-gathering steps first, and let their answers gate the expensive, hard-to-reverse steps later.

```mermaid
flowchart TD
    S1["1. Confirm BAA scope in writing<br/>What is covered? Data 360? Agentforce? Einstein/LLM features?<br/>Fully reversible — it's a document, not a build step"]
    S2["2. Enable Person Accounts<br/>Reversible in principle but disruptive once records exist —<br/>do it before real patient data accumulates"]
    S3["3. Make the adopt-or-build call<br/>Reversible before code is written against either model,<br/>expensive after"]
    S4["4. Toggle FHIR-Aligned Clinical Data Model<br/>only if adopting the Clinical Data Model<br/>Exact reversibility unconfirmed — treat as a checkpoint,<br/>get written confirmation of prerequisites before flipping it"]
    S5["5. Design the sharing architecture<br/>care-team-based visibility layered with<br/>facility/region/business-unit rules<br/>Hard to change once roles and records are live"]
    S6["6. Set the integration topology<br/>direct into Health Cloud objects, or<br/>via Data 360, per confirmed BAA scope<br/>Gated by step 1's answer, not a guess"]
    S7["7. Turn on Shield Platform Encryption<br/>and Field Audit Trail<br/>Retention policy, tracked-field list —<br/>changeable but costly to reconfigure after volume builds"]
    S8["8. Build the UI<br/>Patient Card configuration, Enhanced Health Timeline<br/>Cheapest and most reversible step — do it last"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8

    S1 -. "gates" .-> S6

    style S1 fill:#1a5f3f,color:#fff
    style S8 fill:#1a3f5f,color:#fff
```

The load-bearing edge in that diagram is the dotted one: BAA scope confirmed in step 1 gates the integration topology in step 6, not the other way around. Teams get this backwards constantly — they build the ingestion pipeline into Data 360 first because it's the interesting engineering problem, and only afterward ask legal whether PHI is allowed to land there under the existing agreement. By the time that question gets asked, there's a working pipeline and political pressure to find a way to say yes. Ask the question when the answer costs you nothing to hear, which is before you've built anything that depends on it.

Notice, too, that the FHIR-aligned model toggle sits in the middle of the sequence, not at the start. It's tempting to flip it early because it feels foundational, but you don't actually know you want it until you've made the adopt-or-build call in step 3. And because the exact enablement path, prerequisites, and reversibility of that toggle were not confirmed by any source available here, treat step 4 as a hold point: get the actual mechanics confirmed against your own org or an authoritative source before you flip it, not after.

### The hybrid failure mode

The single most common way this decision goes wrong isn't picking build when you should have adopted, or adopting when you should have built. It's doing both, silently, on the same object — extending a standard Health Cloud object with a pile of custom fields until nobody can say anymore which parts of the record are governed by the platform's clinical semantics and which parts are just custom columns that happen to live on a clinical-sounding object. This is worse than either pure option because it inherits the compliance surface of the standard object (PHI protections, FHIR alignment expectations, whatever downstream integration assumes about that object's shape) while behaving, in the parts that matter to your product, like an undocumented custom system that nobody wrote down.

```mermaid
classDiagram
    class StandardClinicalObject {
        <<Health Cloud standard>>
        +Id
        +PatientId
        +ClinicalStatus
        +confirmed fields per dev guide
        FHIR-aligned semantics
        governed by platform docs
    }

    class ExtendedObject {
        <<same object, extended>>
        +Id
        +PatientId
        +ClinicalStatus
        +CustomRiskScore__c
        +InternalWorkflowStage__c
        +LegacyImportFlag__c
        undocumented meaning
        no owner of record
    }

    class WrittenBoundary {
        <<the missing artifact>>
        which fields are platform-governed
        which fields are product-owned
        who may add a field here
        what "clinical meaning" this object still carries
    }

    StandardClinicalObject <|-- ExtendedObject : extends without a line
    ExtendedObject ..> WrittenBoundary : should depend on,\nusually does not exist

    note for ExtendedObject "The failure mode: PHI-protection\nobligations inherited from the\nstandard object, actual meaning\nof custom fields known only\nto whoever added them last"
```

The fix is not "never extend a standard object" — extension is normal and expected, and Health Cloud's own domain models assume you will layer program-specific fields onto `CareProgramEnrollee` or facility-specific fields onto `HealthcareFacility`. The fix is that every extension gets a written boundary: a short document, living next to the object, that states which fields are platform-governed (don't touch, their meaning is defined by the dev guide and whatever integration reads them) and which are product-owned (yours, document their meaning yourself, and put someone's name on who may add the next one). Refuse to ship the alternative — a standard object silently grown a dozen custom fields deep with no line drawn anywhere — because six months later nobody on the team, including the person who wrote it, will be able to answer "is this field part of the clinical model or did we just bolt it on."

---

## The workflow (copy this)

**Step 1 — Name the product's actual relationship to PHI.**
Write one sentence: "This product [holds / does not hold] protected health information as a system of record." If you wrote "does not hold" but can't explain, in one more sentence, why that will stay true as the product grows, you don't have an answer yet — you have a hope. Go get the real answer before continuing.

**Step 2 — Run the adopt-or-build tree above against your actual scope.**
Answer each question in the tree with a citation, not a guess: which data model objects, which integration app, which confirmed fact from your grounding material supports the branch you're taking. If a branch depends on something you can't cite, that's the tree telling you to route to the "verify first" or "build on core objects" leaf, not license to assume the friendlier answer.

**Step 3 — Confirm BAA scope in writing before building anything.**
Get an explicit answer, in writing, to: does the Business Associate Agreement cover Health Cloud only, or does it extend to Data 360, to Agentforce, to any Einstein or LLM feature you're considering routing PHI through? Do not proceed to design an ingestion path that assumes any of these are covered. This is the cheapest step in the whole sequence and the one with the largest blast radius if skipped.

**Step 4 — Sequence the remaining build by reversibility, using the diagram above as the default order.**
Adjust for your org's actual constraints, but keep the ordering principle: information-gathering and structurally foundational steps (Person Accounts, the adopt/build call) before configuration toggles, configuration toggles before sharing architecture, sharing architecture before integration topology (gated by step 3's answer), integration before Shield/Field Audit Trail tuning, and UI last.

**Step 5 — For every object you extend rather than adopt wholesale, write the boundary before you write the field.**
One short document per extended object: which fields are platform-governed, which are yours, who owns adding the next one, and what clinical meaning (if any) the object still carries after your extensions. If you can't write that document, you don't understand your own extension well enough to ship it.

**Step 6 — Draft the memo and get it reviewed before implementation starts.**
Use the Produce the Artifact template below. The memo's job is to make the decision inspectable by someone who wasn't in the room — a reviewer should be able to read it and know exactly which facts you're leaning on and which parts of the platform you deliberately chose not to depend on.

---

## Produce the artifact

```
ADOPT-OR-BUILD MEMO — [Product/Feature Name]
Date: [YYYY-MM-DD]
Author: [name]
Status: DRAFT / DECIDED

## PHI Relationship
This product [holds / does not hold] PHI as a system of record.
Why that will remain true (or why it doesn't need to): [one paragraph]

## Signals Checked

| Signal                                            | Present? | Evidence / citation                          |
|----------------------------------------------------|----------|-----------------------------------------------|
| Exchanges clinical data with EHR/payer/HIE          | Y/N      | [which integration, which data shape]         |
| Needs 2+ shipped domain models simultaneously       | Y/N      | [which domains, why both are load-bearing]    |
| A named MuleSoft Direct app matches our real source | Y/N      | [app name, source system]                     |
| Hiring/longevity value from a known model matters   | Y/N      | [team size, staffing plan, handoff horizon]   |
| Clinical UI need is close to shipped components     | Y/N      | [Patient Card / Enhanced Health Timeline fit] |
| Product is health-adjacent, not clinical            | Y/N      | [what it actually does]                       |
| Credibly PHI-free by design                         | Y/N      | [what structurally prevents PHI from landing] |
| Dependency would rest on an unverified object/mechanism | Y/N  | [name the object/mechanism, why unverified]   |
| Legacy managed-package investment dominates cost     | Y/N      | [what exists today, migration cost estimate]  |

## Decision
[Adopt Health Cloud domain model(s): list which. / Build on core objects. / Extend legacy managed package.]

Decisive signals: [the 2-3 rows above that actually drove this]

## BAA Scope Confirmation
Confirmed in writing on [date] by [who]:
- Health Cloud: covered — Y/N
- Data 360: covered — Y/N
- Agentforce: covered — Y/N
- Einstein / LLM features: covered — Y/N
If any answer is "unconfirmed," no PHI may flow through that surface until it is.

## Sequencing Plan
1. [ ] BAA scope confirmed in writing
2. [ ] Person Accounts enabled
3. [ ] Adopt-or-build call finalized (this memo)
4. [ ] FHIR-Aligned Clinical Data Model toggle — needed? [Y/N] — prerequisites confirmed? [Y/N]
5. [ ] Sharing architecture designed (care-team + record-level rules)
6. [ ] Integration topology set, consistent with confirmed BAA scope
7. [ ] Shield Platform Encryption / Field Audit Trail configuration
8. [ ] UI (Patient Card / Enhanced Health Timeline / custom)

## Extended Objects and Their Written Boundaries
| Object              | Platform-governed fields | Product-owned fields | Boundary doc link |
|----------------------|---------------------------|------------------------|--------------------|
| [object name]        | [fields]                  | [fields]               | [link]             |

## Dissenting Case
[What would have to be true for the rejected option to be the right call? Write this honestly —
it's the condition under which you'd reverse yourself, not a formality.]

## Reviewed by
[Names, dates]
```

---

## Pitfalls

**Pitfall: Treating the Agentforce Health rebrand as if the product changed.**
Teams see "Agentforce Health" in current docs, assume something new shipped, and either delay adoption waiting to understand "the new thing" or rewrite existing integration code assuming names changed underneath them. The rename is branding-level — object names, the API surface, and the docs URL slug all still say Health Cloud, and Salesforce Help mixes both names interchangeably.

**Fix:** Anchor your team's internal documentation and code comments on the stable technical name and object names, note the branding alias once, and move on. Object and API naming stability through this entire churn period is itself evidence this is a maturing platform, not a shifting one — treat it as a positive signal, not a reason to hesitate.

**Pitfall: Building the Data 360 ingestion pipeline before the BAA question is answered.**
This is the single most consequential ordering mistake available in this domain. Whether Data 360 is covered under an existing Health Cloud BAA, and whether that coverage extends to Agentforce or Einstein/LLM features, is a genuinely unresolved question with real legal weight — and it's tempting to treat it as a formality to clear later because the engineering problem is more interesting than the paperwork.

**Fix:** Do not let engineering get ahead of the contract. Convert "we assume this is fine" into a written yes/no from whoever owns the BAA before a single record with PHI touches that pipeline. This is step 1 in the sequencing diagram for a reason — it's the cheapest step to do right and the most expensive to skip.

**Pitfall: Calling the managed package "deprecated" to justify a migration.**
It's a common shortcut in migration proposals to inflate the case for change by claiming the old thing is on its way out. Nothing confirmed gives the legacy managed package a deprecation status or an end-of-life date — only that it no longer receives new features and has documented modern alternatives.

**Fix:** Make the migration case on its actual merits — feature gaps, maintenance cost, alignment with where new capability lands — not on a manufactured urgency. If the honest case doesn't hold up without an invented deadline, the migration probably isn't ready to justify yet.

**Pitfall: Depending on unverified domain objects because the names sound official.**
`CareTeam`, `CareTeamMember`, and the deeper Integrated Care Management objects (`CarePlanTemplate`, `CareGoal`, and similar) show up in blog posts and secondary sources looking exactly as authoritative as the confirmed Clinical Data Model objects. They are not confirmed here as standard objects, and the exact sharing mechanism behind care-team visibility is unverified.

**Fix:** Before a feature's correctness depends on one of these, verify its actual behavior directly — in your own org, or against an authoritative Salesforce source you can point to — rather than inheriting a secondary source's confidence. If you can't verify it in time, build that slice on a core object you fully understand instead.

**Pitfall: Extending a standard clinical object with custom fields and never writing down the boundary.**
This is the hybrid failure mode from the classDiagram above, and it's the outcome of dozens of individually reasonable decisions — "just add one field for our workflow" — made without anyone stepping back to ask what the object's shape means anymore.

**Fix:** Every time a standard object gains a custom field, the boundary document gets updated in the same change. If there is no boundary document yet, the first custom field on that object is the trigger to write one, not the fifth.

**Pitfall: Flipping the FHIR-Aligned Clinical Data Model toggle speculatively, "in case we need it."**
Because its enablement mechanics and reversibility are not documented anywhere verifiable in this research, flipping it before you're sure you need it converts an unknown risk into a live one, on data you may already have started collecting.

**Fix:** Sequence this toggle after the adopt-or-build call is final, not before, and treat the absence of confirmed reversibility information as a reason to get that confirmation directly — from Salesforce, from a partner who has done it, or from a sandbox test — before flipping it in an org with real records.

---

## Terms used

- **Adopt-or-build decision** — The choice between using Health Cloud's shipped domain models and objects versus modeling a product's needs on standard or custom Salesforce objects.
- **Agentforce Health** — The current branding of Health Cloud as of the 2025–2026 platform-wide rebrand. Same underlying product, API surface, and object names as Health Cloud.
- **BAA (Business Associate Agreement)** — The contract Salesforce signs that is a prerequisite before PHI may enter an org. A signed BAA is necessary but not sufficient for compliance, and its scope (which products and features it covers) must be confirmed explicitly rather than assumed.
- **Clinical Data Model** — Health Cloud's FHIR v4.0 (R4)-aligned object set for clinical facts (encounters, conditions, medications, allergies), enabled via the "FHIR-Aligned Clinical Data Model" Setup toggle.
- **Data 360** — The current name for Data Cloud, effective the 2025 rename. Frequently the landing zone for newer EHR-ingestion integration apps rather than Health Cloud objects directly.
- **Expand-contract-style sequencing by reversibility** — Ordering build steps so that cheap-to-undo, information-gathering steps (confirming contract scope, making the model decision) happen before expensive-to-undo steps (schema toggles, sharing architecture, integration topology), so early mistakes cost little to correct.
- **Hybrid failure mode** — Extending a standard object with custom fields until the boundary between platform-governed and product-owned meaning is undocumented and effectively unknown to the team.
- **Legacy managed package** — Health Cloud's original delivery mechanism (`HealthCloudGA__` namespace), superseded in new-feature investment by standard objects but not confirmed deprecated or given an end-of-life date.
- **MuleSoft Direct integration apps** — Salesforce's named, prebuilt integration app catalog for EHR, claims, and clinical data ingestion, several of which land data in Data 360 rather than Health Cloud objects directly.
- **Written boundary** — A short document, maintained alongside an extended standard object, stating which fields are platform-governed and which are product-owned, and who may add the next field.

---

## Going deeper

This lesson closes the ladder, so "going deeper" means going outward to the two guides this material has been pointing at throughout: platform-layer mechanics (Person Account behavior, `WITH USER_MODE` and Apex sharing internals, Shield Platform Encryption configuration) belong in `../../salesforce-platform-development/_index.md`, and the regulatory posture behind HIPAA, the BAA, and how it's evolving belong in `../../healthcare-telehealth-engineering/_index.md`. Read both if the product you're deciding on is genuinely clinical — this lesson gives you the shape of the decision, not the full depth of either supporting discipline.

**Practice:** Take a real or hypothetical product idea that touches health data in some way, and run it through the full workflow above — the PHI relationship sentence, the signals table, the BAA-scope confirmation you'd actually need to request, and the sequencing plan. Then pick one object you'd have to extend rather than adopt wholesale, and write its boundary document before you'd let yourself add the first custom field. If you get through that exercise without having to write "unconfirmed, need to verify" anywhere, you were probably too generous with yourself somewhere in the signals table — go back and find it.
