# Dictionary — Salesforce Health Cloud

> Every term this guide uses, defined plainly. Alphabetical within each heading.

## Product names and the 2025–2026 rebrand

**Agentforce for Health** — A library of prebuilt AI agent skills and actions for providers, payers, public health, and life sciences organizations, announced February 2025 and expanded through 2026. Not the same thing as "Agentforce Health" below — this is a set of agent capabilities that can be layered on top, not the underlying product.

**Agentforce Health** — The current branding for Health Cloud. The rename is branding-level: the docs URL slug, help-page titles, object and API names, and license/pricing continuity all still say "Health Cloud," and Salesforce's own help pages use both names interchangeably. Think of it as a company changing its sign out front without touching the floor plan inside.

**Data 360 (formerly Data Cloud)** — Salesforce's data-ingestion-and-unification layer, renamed from Data Cloud around October 2025 as part of a broader "Agentforce 360" umbrella. Same underlying product. Health Cloud's newer EHR-ingestion integrations route heavily through it — most new MuleSoft Direct apps land data here rather than directly in Health Cloud objects.

**Health Cloud** — Salesforce's clinical/healthcare industry product, built on the core Salesforce platform, now marketed as Agentforce Health. This is the subject of this whole guide.

**HealthCloudGA\_\_ managed package** — The original managed-package namespace Health Cloud shipped under. Salesforce has moved away from distributing new features through it, building directly on core platform objects instead, and Salesforce's own docs say most managed-package objects "have newer and better alternatives." Treat it as the old floor of the building — still standing, still load-bearing in older orgs, but nothing new gets built on it.

**Life Sciences Cloud** — A separate Salesforce product for pharma, biotech, and medtech (patient services, clinical trials, HCP engagement), GA since October 2025, distinct from Health Cloud. Work once described loosely as "Health Cloud for life sciences" now largely belongs here instead.

## Identity and domain layer

**Business Account (payer, facility, provider org)** — A standard Salesforce Account record used to represent an organization rather than a person: an insurance payer, a hospital or clinic (see also Healthcare Facility), or a provider organization. Sits alongside Person Accounts in the same object family, distinguished by record type.

**Domain layer** — The umbrella term for Health Cloud's roughly 40-plus named data models spanning 80-plus standard objects (Clinical, Care Program Management, Utilization Management, Benefits Verification, and so on). Each domain model is a set of objects purpose-built for one slice of healthcare operations; together they form the vocabulary Health Cloud speaks.

**Person Account (patient)** — The object type Health Cloud uses to model a patient: a single record that merges what would normally be a separate Account (company-like record) and Contact (person-like record) into one row representing an individual. Person Accounts must be turned on in the org via a Setup toggle before patients can be modeled this way. Providers and non-clinical staff may also be modeled as Person Accounts or as plain Contacts, depending on the org's design.

## Clinical Data Model (FHIR-aligned)

**AllergyIntolerance** — A Clinical Data Model object recording a patient's known allergy or intolerance.

**CarePerformer** — A Clinical Data Model object identifying who performed or is responsible for a clinical action (an encounter, a service, an administration).

**CareObservation** — A Clinical Data Model object holding a discrete clinical observation — a measurement, a lab result, a vital sign.

**ClinicalEncounter** — A Clinical Data Model object representing a single clinical visit or interaction, the anchor most other clinical records hang off of.

**ClinicalServiceRequest** — A Clinical Data Model object representing an order or request for a clinical service (a lab order, an imaging order, a referral).

**CodeSet / CodeSetBundle** — Clinical Data Model objects that hold standardized clinical coding values (think diagnosis codes, procedure codes) and named bundles of them, used to keep clinical data mapped to recognized terminologies rather than free text.

**DiagnosticSummary** — A Clinical Data Model object summarizing diagnostic findings, such as a lab or imaging report result.

**FHIR R4 (v4.0)** — The fourth major release of HL7's Fast Healthcare Interoperability Resources standard, the current dominant format for exchanging clinical data between systems. Health Cloud's Clinical Data Model is built to align its object shapes with FHIR R4 resources.

**FHIR-Aligned Clinical Data Model** — The name of a Setup toggle in Health Cloud that switches on the FHIR R4-aligned clinical objects (ClinicalEncounter, HealthCondition, and the rest of this section). Confirmed to exist as a named setting; its click-path, prerequisites, and whether it can be reversed once enabled are not documented here — treat those specifics as unknown rather than assuming a click-path.

**HealthCondition** — A Clinical Data Model object recording a diagnosed or suspected health condition for a patient.

**HealthcareFacility** — A Clinical Data Model object representing a physical location where care is delivered — a hospital, clinic, or lab site.

**Identifier (object)** — A Clinical Data Model object holding an external identifier value (like a medical record number or an insurance member ID) tied to a person or entity, keeping foreign identifiers distinct from the Salesforce record ID.

**MedicationAdministration** — A Clinical Data Model object recording that a medication was actually given to a patient (as opposed to merely ordered).

**MedicationDispense** — A Clinical Data Model object recording that a pharmacy filled or handed out a medication.

**MedicationRequest** — A Clinical Data Model object representing an order or prescription for a medication.

**MedicationStatement** — A Clinical Data Model object recording that a patient is or was taking a medication, independent of whether Health Cloud has the originating order — useful for medication history reported by the patient or pulled from an external source.

**PatientImmunization** — A Clinical Data Model object recording a vaccination given to a patient.

**PersonLanguage** — A Clinical Data Model object recording a language associated with a person (spoken, preferred, or needed for care communication).

**PersonName** — A Clinical Data Model object recording a structured name for a person, supporting cases where a person has multiple name forms (legal name, preferred name, name in another script).

**Projection vs. system of record** — A framing distinction, not an object: the Clinical Data Model is meant to hold a *projection* of clinical data sourced from an EHR via integration middleware, not to be the authoritative system of record for that clinical data. The EHR remains the source of truth; Health Cloud reflects it.

## HL7, integration standards, and interoperability

**C-CDA** — Consolidated Clinical Document Architecture, an HL7 document-based standard for exchanging clinical summaries (like a discharge summary or continuity-of-care document) as structured documents rather than discrete API calls. One of the interoperability standards Health Cloud's integration surface supports.

**CDS Hooks 2.0** — An HL7 specification that lets an EHR call out to an external decision-support service at defined points in a clinician's workflow (for example, when a medication order is being placed) and receive back suggestions or alerts. Supported as part of Health Cloud's integration standards.

**Da Vinci Prior Authorization Support (PAS)** — An HL7 Da Vinci implementation guide defining how prior-authorization requests and responses should be structured over FHIR. Health Cloud's Prior Authorization Submission API is aligned to this guide.

**EMR / EHR** — Electronic Medical Record / Electronic Health Record: the clinical system of record used by providers to document care, typically outside Salesforce. Health Cloud integrates with EMRs/EHRs rather than replacing them.

**FHIR Prior Authorization Submission API for Health Cloud v1.0** — A native Salesforce API aligned to the Da Vinci PAS implementation guide, letting Health Cloud submit prior-authorization requests in FHIR-compliant form.

**FHIR Questionnaire API for Health Cloud** — A native Salesforce API that exposes FHIR-compliant `Questionnaire` and `QuestionnaireResponse` resources against assessments modeled inside Health Cloud, letting external systems read and write assessment data in FHIR shape.

**HL7 v2 / v2.3 messaging** — An older, widely deployed HL7 messaging standard (predating FHIR) that many hospital systems still use to send discrete clinical messages (admit/discharge/transfer, lab results, orders). Health Cloud's Clinical Data Model supports HL7 v2.3 message types as an ingestion format.

**MuleSoft Accelerator for Healthcare** — A separate, older MuleSoft offering providing Patient 360 reference implementations against Epic and Cerner (with HL7 v2 and FHIR R4 options) plus an HL7 v2-to-FHIR converter template. Distinct from the newer MuleSoft Direct integration apps.

**MuleSoft Direct integration apps** — A set of prebuilt, named MuleSoft integration applications documented for Health Cloud, covering things like bulk EMR data ingestion, C-CDA document extraction, CDS Hooks-based EMR workflow integration, FHIR subscription handling, and prior-authorization retrieval/submission. Most of the newer apps in this set land data in Data 360 rather than directly in Health Cloud objects.

**QHIN** — Qualified Health Information Network, a network authorized to facilitate health information exchange between participating healthcare organizations under a national interoperability framework. One of the named MuleSoft Direct integration apps connects to a QHIN (Kno2) for this purpose.

## Care programs and enrolment

**CareProgram** — The object representing a defined set of activities offered to participants — therapy, financial assistance, education, or wellness/fitness programs — typically offered by an employer or insurer.

**CareProgramEligibilityRule** — An object defining a rule used to determine whether a person is eligible for a given care program.

**CareProgramEnrollee** — The junction object representing a specific participant enrolled in a CareProgram. This is the record that ties a person to the program they're in.

**CareProgramEnrollmentCard** — An object associated with the enrollment process for a CareProgramEnrollee (the confirmed dev-guide list names this object; its exact role beyond "part of enrollment" is not detailed here).

**CareProgramGoal** — An object representing a goal associated with a care program.

**CareProgramPlanTemplate** — An object representing a reusable template for a care program plan.

**CareProgramProduct** — An object linking a CareProgram to a Product record, tying program activities to the standard Salesforce product model.

**CareProgramTeamMember** — An object representing a team member associated with delivering a CareProgram. (Its precise relationship to CareTeam/CareTeamMember objects, if those exist as standard objects, is not confirmed — see the guide's uncertain-facts list.)

**EnrollmentEligibilityCriteria** — An object holding the specific criteria evaluated to determine enrollment eligibility, working alongside CareProgramEligibilityRule.

## Other named domain models (confirmed to exist, not detailed further here)

**Benefits Verification** — A Health Cloud domain model covering the process of confirming a patient's insurance benefits before a service is rendered.

**Coverage Requirement Discovery** — A Health Cloud domain model covering discovery of what coverage requirements (like prior authorization) apply to a given service or claim.

**Integrated Care Management** — A named Health Cloud domain model for coordinating care across a patient's care team and care plan. Its specific object inventory (candidates like CarePlanTemplate, CareGoal, CareIntervention, CareBarrier) is not confirmed in this guide — do not treat unconfirmed object names as real.

**Patient Segmentation** — A Health Cloud domain model for grouping patients into segments for targeting or analysis.

**Provider Network Management** — A Health Cloud domain model covering the management of a network of contracted healthcare providers.

**Remote Monitoring and Device Registration** — A Health Cloud domain model covering registration and data intake from remote patient-monitoring devices.

**Social Determinants** — A Health Cloud domain model covering non-clinical factors that affect health outcomes (housing, food access, transportation, and similar).

**Unified Health Scoring** — A Health Cloud domain model/capability for computing a unified score about a patient's health status from multiple inputs.

**Utilization Management** — A Health Cloud domain model covering the review and management of healthcare service utilization, often tied to authorization and appropriateness-of-care decisions.

## The 360 view

**Enhanced Health Timeline** — A Lightning component that can be placed on a patient's record page to show a chronological timeline of clinical and other events. Which objects appear on it is explicitly configured by an admin, not fixed.

**Health Cloud Lightning Admin app** — The admin application used to configure Health Cloud features, including where Patient Card configuration lives.

**Patient Card** — A configurable summary component showing key patient information, set up from Patient Card Configuration inside the Health Cloud Lightning Admin app. Like the Enhanced Health Timeline, it is assembled from configuration rather than shipped as a single fixed layout.

## Consent, PHI, and sharing

**BAA (Business Associate Agreement)** — The legal agreement Salesforce signs with a customer to accept responsibility, under HIPAA, as a "business associate" handling protected health information on the customer's behalf. Salesforce will sign a BAA for Health Cloud; it is a prerequisite before any PHI should enter the org, but signing it does not by itself make the org compliant — that's a shared responsibility. Whether the Health Cloud BAA automatically extends to Data 360, Agentforce, or Einstein/LLM features is not confirmed — do not assume it does.

**Break-glass access** — A general access-control pattern (referenced here as a term the reader should know) where a user can override normal access restrictions in an emergency, with the override logged for later audit. Its specific implementation in Health Cloud is not confirmed in this guide.

**Care team–based sharing** — The general Health Cloud pattern of limiting record visibility to a patient's assigned care team, layered with sharing rules that partition by facility, region, or business unit. Care team members may be internal Salesforce users, external providers, or relatives. The exact underlying sharing mechanism (Apex managed sharing, a specific share object, sharing sets, or something else) is not confirmed — treat only the behavior as established fact, not the implementation.

**ContactPointTypeConsent** — A standard Salesforce object holding channel-type consent — for example, whether a person has consented to be contacted by email or by phone. Part of the core Consent Data Model that Health Cloud uses rather than a Health Cloud-specific consent object.

**Consent Data Model (four levels)** — The core Salesforce data model for tracking consent, operating at four levels: global consent, engagement channel consent, contact point consent, and data use purpose. Health Cloud configures and uses this platform-level model rather than shipping its own separate consent system.

**Data use purpose** — One of the four levels in the Consent Data Model: consent scoped to a specific purpose for which data will be used, distinct from consent scoped to a channel or contact point.

**Is Signature Required** — A flag on an authorization form indicating whether a signature is required for that form to be considered valid consent. Authorization forms can also carry multiple text versions for different languages, regions, or situations.

**Minimum necessary** — A general privacy principle (not a specific Salesforce feature) holding that access to PHI should be limited to the minimum needed to accomplish a given purpose. Referenced here as background vocabulary; its enforcement mechanism in Health Cloud is not documented in this guide.

**PHI (protected health information)** — Individually identifiable health information protected under HIPAA. The central sensitivity concern shaping Health Cloud's data model, sharing model, and audit requirements.

## Audit, encryption, and platform mechanics

**API version 67.0 (Summer '26)** — The API version shipped with the Summer '26 Salesforce release (production rollout weekends in May and June 2026), the current release as of this guide. Notable for a major Apex security default change described below.

**Event Monitoring** — A Salesforce feature (part of the Shield product family) that logs who accessed what data, from where, and when — the audit trail for access, as distinct from Field Audit Trail's audit trail for data changes.

**Field Audit Trail** — A Shield add-on feature that raises the number of trackable fields per object (up to 200), archives field history into a big object (FieldHistoryArchive) instead of the standard History related list, and is governed by a per-object retention policy (HistoryRetentionPolicy). Default behavior archives data after 18 months in production (1 month in sandbox) and retains archived data for 10 years, configurable per object from 0 to 10 years. Once history is archived, it is removed from the standard History related list.

**Field History Tracking** — The non-Shield, baseline version of field-change tracking in Salesforce, without the extended field count, big-object archive, or configurable retention policy that Field Audit Trail adds.

**FieldHistoryArchive** — The big object that Field Audit Trail archives field-change history into, once a field's tracked history moves past the object's retention window for the standard History related list.

**HistoryRetentionPolicy** — The per-object policy object that governs how long Field Audit Trail keeps archived field history before it ages out, within the 0–10 year configurable range.

**Shield Platform Encryption** — A Salesforce Shield add-on that encrypts specific fields at rest, beyond the platform's baseline database-level encryption. Required if specific PHI fields need field-level encryption rather than relying on database-level encryption alone.

**User mode vs. system mode** — Two ways Apex database operations can run: system mode ignores the running user's field-level security and object permissions (historically the default for most SOQL/DML), while user mode enforces them as if the running user issued the query directly. Which mode is in effect determines whether a piece of Apex code can silently read or write data the running user shouldn't actually have access to.

**WITH SECURITY_ENFORCED (removed)** — A SOQL clause that previously let a query enforce field-level security at query time. Removed starting in API version 67.0; code still using it must be migrated.

**WITH USER_MODE** — The SOQL clause that replaces `WITH SECURITY_ENFORCED` starting in API version 67.0, explicitly running a query in user mode so it enforces the running user's field-level security and object permissions. Relevant to this guide because, starting in v67.0, SOQL, SOSL, DML, and Database methods default to user mode rather than system mode — a significant behavior change for any org handling PHI, since code that relied on the old system-mode default can behave differently once recompiled at the new API version.
