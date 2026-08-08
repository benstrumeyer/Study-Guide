# Salesforce Health Cloud — Rubric

A self-rating instrument, levels 1–10, mapped to the ten rungs in [concepts.md](./concepts.md).

**How to use it.** Health Cloud competence does not show up in a code review — the Apex looks like any other Apex. It shows up in a **design conversation**, usually with a clinical stakeholder, a compliance officer, or an integration architect from the health system. So every level here is anchored to something you can or cannot do out loud, unaided, without stalling or hedging. Rate yourself at the highest level whose observable you clear cleanly. If you have to open the object reference mid-sentence, you are not there yet.

**Honest calibration note.** This ladder assumes you already have working Salesforce platform skills — see [salesforce-platform-development](../salesforce-platform-development/_index.md). Levels 1–3 are a weekend of reading the developer guide. Levels 4–6 need contact with a real Health Cloud org. Levels 7–9 come from shipping something a clinician or a compliance officer actually looked at. Level 10 comes from having owned an adoption decision and lived with it.

**A calibration warning specific to this domain.** More than in most subjects, confident-sounding wrong information is everywhere here. Much of the searchable material describes the legacy managed-package era, and a fair amount of vendor marketing describes capabilities Salesforce documentation does not claim. **At every level from 4 upward, part of the assessment is whether you know which of your beliefs are verified.** Someone who says "I'd check that in the current object reference before designing on it" is scoring higher than someone who answers fluently from memory.

---

## Level 1 — Oriented

**Can, unaided:** Say that Health Cloud is a domain layer of standard objects and configurable components on core Salesforce, not a separate application and not an EHR. Follow a meeting where people say "Health Cloud," "Agentforce Health," "Data 360," and "Life Sciences Cloud" without silently assuming they are all the same thing.

**Cannot yet:** Name the core clinical objects. Say how a patient is represented.

**Observable:** When a stakeholder asks "does Health Cloud handle X," instinctively asks whether X is a data model, a UI component, an integration, or an expectation the product does not meet — rather than answering yes or no.

**Stuck between 1 and 2 looks like:** You can recite that it is "a domain layer" but cannot say a single concrete thing it adds.

---

## Level 2 — Handles the Naming, Knows the Delivery Model

**Can, unaided:** Distinguish the four confusable names — Health Cloud / Agentforce Health (the rebranded product), Agentforce *for* Health (the prebuilt AI agent skills library), Data Cloud / Data 360, and Life Sciences Cloud (a separate product) — and state that the Health Cloud rename is branding-level with object and API names unchanged. Explain that the `HealthCloudGA__` managed package is superseded and no longer receives new features, **without** calling it deprecated or inventing an end-of-life date.

**Cannot yet:** Read a clinical schema. Judge whether a blog post is describing the current model.

**Observable:** Reads a tutorial that builds a care plan on **Case** with an Individual (Account + Contact) patient, immediately identifies it as managed-package-era, and does not follow it.

**Stuck between 2 and 3 looks like:** You know the package is legacy but still cannot tell modern from legacy patterns when you meet them in the wild.

---

## Level 3 — Reads the Clinical Data Model

**Can, unaided:** State that patients are **Person Accounts**, that Person Accounts must be enabled in the org, and that business accounts represent payers, facilities, and provider organisations. Name the FHIR R4 alignment of the Clinical Data Model and that it is switched on via the "FHIR-Aligned Clinical Data Model" Setup toggle. Given a plain-English clinical fact, pick the right object among `MedicationRequest`, `MedicationStatement`, `MedicationDispense`, and `MedicationAdministration` and say why they are four objects. Explain `Identifier`, `PersonName`, and `CodeSet` as answers to problems CRM modelling does not have.

**Cannot yet:** Design a care programme. Reason about where the data comes from.

**Observable:** In a data-model review, someone proposes an `MRN__c` text field on the patient record and this person names `Identifier` and explains the many-identifiers problem before the analyst has to.

**Stuck between 3 and 4 looks like:** You can list the clinical objects but treat Salesforce as the place clinical facts are *created* rather than copied.

---

## Level 4 — Builds Care Programs Correctly

**Can, unaided:** Model an employer- or payer-sponsored programme with `CareProgram`, `CareProgramEnrollee`, eligibility via `CareProgramEligibilityRule` and `EnrollmentEligibilityCriteria`, delivery via `CareProgramProduct`, and the team via `CareProgramTeamMember` — and explain why `CareProgramEnrollee` is the junction everything programme-scoped hangs off rather than the patient record. Name the CRM objects the model touches: Lead, Campaign, Product, Survey Invitation, Service Appointment, Task, Work Type, User. Distinguish Care Program Management from Integrated Care Management **and decline to enumerate the Integrated Care Management objects from memory.**

**Cannot yet:** Assemble a patient 360 view. Reason about the integration seam.

**Observable:** Stops a teammate from creating a custom `Program_Member__c` junction object, and can name the three programme-scoped facts (team, products, consent posture) that would leak between programmes if enrolment were modelled on the patient.

**Stuck between 4 and 5 looks like:** You use the standard objects but attach programme-specific data to the Person Account "because it's simpler."

---

## Level 5 — Assembles the 360 View

**Can, unaided:** Explain that the 360 view is assembled from configurable components rather than shipped whole. Name the **Patient Card** (configured in the Health Cloud Lightning Admin app via Patient Card Configuration → New) and the **Enhanced Health Timeline** (a Lightning component with an explicitly configured set of participating objects). Decompose "we want a patient 360" into per-persona page designs, and argue that the timeline's object configuration is a clinical safety decision, not an admin chore.

**Cannot yet:** Design the EHR integration. Reason about consent or sharing.

**Observable:** Given a request for "one screen with everything," proposes distinct pages for the care coordinator, the intake agent, and the benefits specialist — and justifies it on both usability *and* minimum-necessary grounds.

**Stuck between 5 and 6 looks like:** You configure the components competently but cannot say where any of the data on them came from or how stale it might be.

---

## Level 6 — Owns the EHR Seam

**Can, unaided:** Name the supported standards — **FHIR R4, HL7 v2, CDS Hooks 2.0, C-CDA, Da Vinci PAS**. Name Salesforce's two confirmed native FHIR APIs for Health Cloud (Questionnaire, and Prior Authorization Submission v1.0) and **refuse to claim a general-purpose inbound FHIR R4 server**. Describe MuleSoft Direct as the documented prebuilt path, name several of its apps, and identify the older MuleSoft Accelerator for Healthcare with its Epic/Cerner Patient 360 reference implementations and HL7 v2 to FHIR converter. State the architectural signal that most newer apps land data in **Data 360, not directly in Health Cloud objects**. Articulate the projection principle: the EHR is the system of record, Salesforce holds a shaped copy.

**Cannot yet:** Set the review bar per workflow type. Design the access model.

**Observable:** In an integration design session, **asks where the BAA coverage boundary sits before agreeing to route PHI through Data 360** — and treats "I'll check with whoever owns the contract" as the correct answer rather than a delay.

**Stuck between 6 and 7 looks like:** You can draw the pipeline but every clinical object in your design lacks provenance and freshness fields.

---

## Level 7 — Distinguishes Clinical from Non-Clinical

**Can, unaided:** Sort a backlog into clinical and non-clinical work and justify each call. Name several non-clinical Health Cloud domains — utilization management, benefits verification, coverage requirement discovery, provider network management, financial assistance, patient segmentation — and explain that most Health Cloud work legitimately is not clinical. State what changes for clinical work: stakeholder sign-off on what is displayed, explicit tests for stale/missing/partial data, and the rule that **absence must render as absence, never as "none."** Recognise clinical decision support as a category with regulatory weight and escalate it rather than deciding alone.

**Cannot yet:** Design consent and sharing together. Translate a compliance requirement into configuration.

**Observable:** Rejects a pull request whose medication component renders an empty list identically whether the sync succeeded with no medications or failed — and explains the difference in terms of patient harm, not code quality.

**Stuck between 7 and 8 looks like:** You apply the clinical bar to everything, which reads as rigour but is actually an inability to triage, and it burns the team's patience before it is needed.

---

## Level 8 — Designs Consent and Access Separately

**Can, unaided:** State that consent uses the **core Salesforce Consent Data Model** at four levels — global, engagement channel, contact point, data use purpose — that `ContactPointTypeConsent` holds channel-type consent, and that authorization forms carry an **Is Signature Required** flag and multiple text versions per language, region, and situation. **Refuse to assert that Health Cloud enforces consent automatically**; treat it as a model you must honour in code. Separately, design care team–based sharing layered with record-level rules partitioning by facility, region, or business unit, accounting for care team members who are external providers or relatives and therefore outside the role hierarchy. Explain that the v67 **user-mode default** and the removal of `WITH SECURITY_ENFORCED` in favour of `WITH USER_MODE` is an access-control change to PHI-touching code, not a routine version bump.

**Cannot yet:** Plan retention and audit at volume. Own the adoption decision.

**Observable:** When asked "can we send this outreach — she consented," separates the two questions: does a consent record exist at the right level for this channel and purpose, and does anything in the send path actually check it. **Then verifies the second one empirically instead of assuming.**

**Stuck between 8 and 9 looks like:** You can state the care-team sharing *behaviour* but have never determined the *mechanism* in your own org — so you cannot predict recalculation cost, deployability, or what an ownership change does to access.

---

## Level 9 — Plans Audit, Retention, and Volume

**Can, unaided:** Frame HIPAA as shared responsibility: a Salesforce **BAA** is a precondition before PHI enters the org, and a signed BAA does not make an org compliant. Map obligations to controls — encryption at rest is included, **field-level encryption of specific PHI fields needs Shield Platform Encryption** (with its filtering, sorting, and search constraints), **Event Monitoring** answers who accessed what from where and when, **Field Audit Trail** answers retention. Give the Field Audit Trail specifics: up to **200 tracked fields per object**, archival to the **`FieldHistoryArchive`** big object, per-object **`HistoryRetentionPolicy`**, defaults of 18 months in production and 1 month in sandbox with 10-year retention configurable 0–10 years, and archived rows leaving the History related list. Contrast with plain Field History Tracking as the non-Shield baseline. **Quote no unverified volume limits.**

**Cannot yet:** Defend the adopt-or-build decision on the merits of a specific org.

**Observable:** Before go-live, can answer "how would we respond to a request for everyone who viewed this patient's record between these dates" — and says out loud whether that answer requires an add-on the org has not purchased.

**Stuck between 9 and 10 looks like:** You configure the controls correctly but cannot tell a compliance officer which part of their requirement the platform simply does not satisfy. Fluency in the controls without honesty about the gaps is the failure mode here.

---

## Level 10 — Owns the Adopt-or-Build Judgment

**Can, unaided:** Argue **either** side of Health Cloud versus core objects on the merits of a specific org — its data exchange obligations, how many of the shipped domains it needs, whether prebuilt integrations match its sources, its existing managed-package investment, its hiring, and its contract — and change position when the facts change. Sequence an adoption by reversibility rather than by feature order, naming BAA scope, Person Accounts enablement, the FHIR-aligned model toggle, and the sharing architecture as the expensive-to-reverse decisions. Treat the 2025–2026 naming and product-boundary churn as a risk signal, and anchor architecture on object and API names, which stayed stable through it.

**The three judgments that separate this level:**

1. **Converting the unresolved BAA scope around Data 360, Agentforce, and Einstein/LLM features into a written contractual answer *before* the ingestion path is built** — rather than discovering it at UAT.
2. **Refusing the undocumented hybrid.** Extending standard objects is fine; a half-standard, half-custom model with two almost-synonymous vocabularies and no written boundary is worse than either pure choice.
3. **Being able to recommend *not* adopting Health Cloud** for a health-adjacent product that holds no PHI, and defending that as the compliance-cheapest architecture rather than as a shortcut.

**Observable:** In an architecture review, states plainly which of their own claims are verified from Salesforce documentation and which are inference — and the room trusts the verified ones more as a result.

**Stuck at 10 looks like:** Having a house answer. An architect who always recommends adopting, or always recommends custom, is not exercising judgment; they are applying a preference and calling it experience.

---

## Using this rubric with the concepts guide

Each level maps to the correspondingly numbered rung in [concepts.md](./concepts.md). If you clear a level's observable but the rung still surprises you, the gap is usually one of the three things this domain punishes hardest: mistaking a copy for a system of record, mistaking consent for access control, or mistaking a signed contract for a compliant org.
