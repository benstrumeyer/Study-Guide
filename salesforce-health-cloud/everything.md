Salesforce Health Cloud. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/high-level-lesson.md)
5. [What Health Cloud Adds](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L01-what-health-cloud-adds.md)
6. [Person Accounts And Identity](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L02-person-accounts-and-identity.md)
7. [Clinical Data Model Fhir](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L03-clinical-data-model-fhir.md)
8. [Care Programs And Enrolment](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L04-care-programs-and-enrolment.md)
9. [Patient Card And 360 View](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L05-patient-card-and-360-view.md)
10. [Ehr Integration Seam](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L06-ehr-integration-seam.md)
11. [Clinical Vs Nonclinical Workflows](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L07-clinical-vs-nonclinical-workflows.md)
12. [Consent Phi And Sharing](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L08-consent-phi-and-sharing.md)
13. [Audit Retention And Volume](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L09-audit-retention-and-volume.md)
14. [Health Cloud Or Core Objects](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/lessons/L10-health-cloud-or-core-objects.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-health-cloud/dictionary.md)


Part 1. Index.

Salesforce Health Cloud.
Health Cloud as a domain layer on top of the Salesforce platform.

The ladder.
What Health Cloud Actually Adds, and What It Is Not, Health Cloud as a domain layer of 40 data models over 80+ standard objects on core Salesforce, plus the four confusable product names and the legacy managed package.
Identity: Patients Are Person Accounts, The identity layer, Person Accounts for patients, business accounts for payers/facilities/provider orgs, Contacts for organisational roles, plus Identifier, PersonName, PersonLanguage.
The Clinical Data Model and Its FHIR Alignment, The FHIR R4 aligned Clinical Data Model, its Setup toggle, the core clinical objects, terminology via CodeSet, and the projection principle.
Care Programs and Enrolment, CareProgram, the enrolment junction CareProgramEnrollee, eligibility rules, team, products, goals, and the CRM objects the model reaches into.
The 360 View Is Assembled, Not Shipped, Patient Card configuration, the Enhanced Health Timeline as a configured Lightning component, and per persona page design.
The EHR Seam: FHIR, HL7, and Where Data Actually Lands, Supported standards, the two confirmed native FHIR APIs, MuleSoft Direct apps, the Accelerator for Healthcare, and the Data 360 landing zone signal.
Clinical Versus Non Clinical Workflows, Where the clinical boundary sits, why most Health Cloud work is legitimately administrative, and what changes when it is not.
Consent, PHI, and How the Sharing Model Expresses Care Relationships, The core four level Consent Data Model versus care team, based sharing, two different problems people constantly conflate, plus the v67 user mode change.
Audit, Retention, and Operating a Clinical Org at Volume, BAA as precondition, Shield encryption, Event Monitoring, and Field Audit Trail with FieldHistoryArchive and HistoryRetentionPolicy.
Health Cloud or Core Objects: Making the Call and Owning It, The genuine adopt or build tradeoff, sequencing by reversibility, and the three architect judgments that decide whether the org survives its own choices.

Reference.
Rubric, rate yourself 1 10
Concepts, the route up
Dictionary, every term
Tools, the instrument panel
Debug, the debugging playbook
High level lesson, the whole guide as one standalone file


Part 2. Rubric.

Salesforce Health Cloud, Rubric.

A self rating instrument, levels 1, 10, mapped to the ten rungs in concepts.md.

How to use it. Health Cloud competence does not show up in a code review, the Apex looks like any other Apex. It shows up in a design conversation, usually with a clinical stakeholder, a compliance officer, or an integration architect from the health system. So every level here is anchored to something you can or cannot do out loud, unaided, without stalling or hedging. Rate yourself at the highest level whose observable you clear cleanly. If you have to open the object reference mid sentence, you are not there yet.

Honest calibration note. This ladder assumes you already have working Salesforce platform skills, see salesforce platform development. Levels 1, 3 are a weekend of reading the developer guide. Levels 4, 6 need contact with a real Health Cloud org. Levels 7, 9 come from shipping something a clinician or a compliance officer actually looked at. Level 10 comes from having owned an adoption decision and lived with it.

A calibration warning specific to this domain. More than in most subjects, confident sounding wrong information is everywhere here. Much of the searchable material describes the legacy managed package era, and a fair amount of vendor marketing describes capabilities Salesforce documentation does not claim. At every level from 4 upward, part of the assessment is whether you know which of your beliefs are verified. Someone who says "I'd check that in the current object reference before designing on it" is scoring higher than someone who answers fluently from memory.

Level 1, Oriented.

Can, unaided: Say that Health Cloud is a domain layer of standard objects and configurable components on core Salesforce, not a separate application and not an EHR. Follow a meeting where people say "Health Cloud," "Agentforce Health," "Data 360," and "Life Sciences Cloud" without silently assuming they are all the same thing.

Cannot yet: Name the core clinical objects. Say how a patient is represented.

Observable: When a stakeholder asks "does Health Cloud handle X," instinctively asks whether X is a data model, a UI component, an integration, or an expectation the product does not meet, rather than answering yes or no.

Stuck between 1 and 2 looks like: You can recite that it is "a domain layer" but cannot say a single concrete thing it adds.

Level 2, Handles the Naming, Knows the Delivery Model.

Can, unaided: Distinguish the four confusable names, Health Cloud / Agentforce Health (the rebranded product), Agentforce for Health (the prebuilt AI agent skills library), Data Cloud / Data 360, and Life Sciences Cloud (a separate product), and state that the Health Cloud rename is branding level with object and API names unchanged. Explain that the HealthCloudGA managed package is superseded and no longer receives new features, without calling it deprecated or inventing an end of life date.

Cannot yet: Read a clinical schema. Judge whether a blog post is describing the current model.

Observable: Reads a tutorial that builds a care plan on Case with an Individual (Account + Contact) patient, immediately identifies it as managed package era, and does not follow it.

Stuck between 2 and 3 looks like: You know the package is legacy but still cannot tell modern from legacy patterns when you meet them in the wild.

Level 3, Reads the Clinical Data Model.

Can, unaided: State that patients are Person Accounts, that Person Accounts must be enabled in the org, and that business accounts represent payers, facilities, and provider organisations. Name the FHIR R4 alignment of the Clinical Data Model and that it is switched on via the "FHIR Aligned Clinical Data Model" Setup toggle. Given a plain English clinical fact, pick the right object among MedicationRequest, MedicationStatement, MedicationDispense, and MedicationAdministration and say why they are four objects. Explain Identifier, PersonName, and CodeSet as answers to problems CRM modelling does not have.

Cannot yet: Design a care programme. Reason about where the data comes from.

Observable: In a data model review, someone proposes an MRN c text field on the patient record and this person names Identifier and explains the many identifiers problem before the analyst has to.

Stuck between 3 and 4 looks like: You can list the clinical objects but treat Salesforce as the place clinical facts are created rather than copied.

Level 4, Builds Care Programs Correctly.

Can, unaided: Model an employer or payer sponsored programme with CareProgram, CareProgramEnrollee, eligibility via CareProgramEligibilityRule and EnrollmentEligibilityCriteria, delivery via CareProgramProduct, and the team via CareProgramTeamMember, and explain why CareProgramEnrollee is the junction everything programme scoped hangs off rather than the patient record. Name the CRM objects the model touches: Lead, Campaign, Product, Survey Invitation, Service Appointment, Task, Work Type, User. Distinguish Care Program Management from Integrated Care Management and decline to enumerate the Integrated Care Management objects from memory.

Cannot yet: Assemble a patient 360 view. Reason about the integration seam.

Observable: Stops a teammate from creating a custom Program Member c junction object, and can name the three programme scoped facts (team, products, consent posture) that would leak between programmes if enrolment were modelled on the patient.

Stuck between 4 and 5 looks like: You use the standard objects but attach programme specific data to the Person Account "because it's simpler."

Level 5, Assembles the 360 View.

Can, unaided: Explain that the 360 view is assembled from configurable components rather than shipped whole. Name the Patient Card (configured in the Health Cloud Lightning Admin app via Patient Card Configuration becomes New) and the Enhanced Health Timeline (a Lightning component with an explicitly configured set of participating objects). Decompose "we want a patient 360" into per persona page designs, and argue that the timeline's object configuration is a clinical safety decision, not an admin chore.

Cannot yet: Design the EHR integration. Reason about consent or sharing.

Observable: Given a request for "one screen with everything," proposes distinct pages for the care coordinator, the intake agent, and the benefits specialist, and justifies it on both usability and minimum necessary grounds.

Stuck between 5 and 6 looks like: You configure the components competently but cannot say where any of the data on them came from or how stale it might be.

Level 6, Owns the EHR Seam.

Can, unaided: Name the supported standards, FHIR R4, HL7 v2, CDS Hooks 2.0, C CDA, Da Vinci PAS. Name Salesforce's two confirmed native FHIR APIs for Health Cloud (Questionnaire, and Prior Authorization Submission v1.0) and refuse to claim a general purpose inbound FHIR R4 server. Describe MuleSoft Direct as the documented prebuilt path, name several of its apps, and identify the older MuleSoft Accelerator for Healthcare with its Epic/Cerner Patient 360 reference implementations and HL7 v2 to FHIR converter. State the architectural signal that most newer apps land data in Data 360, not directly in Health Cloud objects. Articulate the projection principle: the EHR is the system of record, Salesforce holds a shaped copy.

Cannot yet: Set the review bar per workflow type. Design the access model.

Observable: In an integration design session, asks where the BAA coverage boundary sits before agreeing to route PHI through Data 360, and treats "I'll check with whoever owns the contract" as the correct answer rather than a delay.

Stuck between 6 and 7 looks like: You can draw the pipeline but every clinical object in your design lacks provenance and freshness fields.

Level 7, Distinguishes Clinical from Non Clinical.

Can, unaided: Sort a backlog into clinical and non clinical work and justify each call. Name several non clinical Health Cloud domains, utilization management, benefits verification, coverage requirement discovery, provider network management, financial assistance, patient segmentation, and explain that most Health Cloud work legitimately is not clinical. State what changes for clinical work: stakeholder sign off on what is displayed, explicit tests for stale/missing/partial data, and the rule that absence must render as absence, never as "none." Recognise clinical decision support as a category with regulatory weight and escalate it rather than deciding alone.

Cannot yet: Design consent and sharing together. Translate a compliance requirement into configuration.

Observable: Rejects a pull request whose medication component renders an empty list identically whether the sync succeeded with no medications or failed, and explains the difference in terms of patient harm, not code quality.

Stuck between 7 and 8 looks like: You apply the clinical bar to everything, which reads as rigour but is actually an inability to triage, and it burns the team's patience before it is needed.

Level 8, Designs Consent and Access Separately.

Can, unaided: State that consent uses the core Salesforce Consent Data Model at four levels, global, engagement channel, contact point, data use purpose, that ContactPointTypeConsent holds channel type consent, and that authorization forms carry an Is Signature Required flag and multiple text versions per language, region, and situation. Refuse to assert that Health Cloud enforces consent automatically; treat it as a model you must honour in code. Separately, design care team, based sharing layered with record level rules partitioning by facility, region, or business unit, accounting for care team members who are external providers or relatives and therefore outside the role hierarchy. Explain that the v67 user mode default and the removal of in favour of is an access control change to PHI touching code, not a routine version bump.

Cannot yet: Plan retention and audit at volume. Own the adoption decision.

Observable: When asked "can we send this outreach, she consented," separates the two questions: does a consent record exist at the right level for this channel and purpose, and does anything in the send path actually check it. Then verifies the second one empirically instead of assuming.

Stuck between 8 and 9 looks like: You can state the care team sharing behaviour but have never determined the mechanism in your own org, so you cannot predict recalculation cost, deployability, or what an ownership change does to access.

Level 9, Plans Audit, Retention, and Volume.

Can, unaided: Frame HIPAA as shared responsibility: a Salesforce BAA is a precondition before PHI enters the org, and a signed BAA does not make an org compliant. Map obligations to controls, encryption at rest is included, field level encryption of specific PHI fields needs Shield Platform Encryption (with its filtering, sorting, and search constraints), Event Monitoring answers who accessed what from where and when, Field Audit Trail answers retention. Give the Field Audit Trail specifics: up to 200 tracked fields per object, archival to the FieldHistoryArchive big object, per object HistoryRetentionPolicy, defaults of 18 months in production and 1 month in sandbox with 10 year retention configurable 0, 10 years, and archived rows leaving the History related list. Contrast with plain Field History Tracking as the non Shield baseline. Quote no unverified volume limits.

Cannot yet: Defend the adopt or build decision on the merits of a specific org.

Observable: Before go live, can answer "how would we respond to a request for everyone who viewed this patient's record between these dates", and says out loud whether that answer requires an add on the org has not purchased.

Stuck between 9 and 10 looks like: You configure the controls correctly but cannot tell a compliance officer which part of their requirement the platform simply does not satisfy. Fluency in the controls without honesty about the gaps is the failure mode here.

Level 10, Owns the Adopt or Build Judgment.

Can, unaided: Argue either side of Health Cloud versus core objects on the merits of a specific org, its data exchange obligations, how many of the shipped domains it needs, whether prebuilt integrations match its sources, its existing managed package investment, its hiring, and its contract, and change position when the facts change. Sequence an adoption by reversibility rather than by feature order, naming BAA scope, Person Accounts enablement, the FHIR aligned model toggle, and the sharing architecture as the expensive to reverse decisions. Treat the 2025, 2026 naming and product boundary churn as a risk signal, and anchor architecture on object and API names, which stayed stable through it.

The three judgments that separate this level:
Converting the unresolved BAA scope around Data 360, Agentforce, and Einstein/LLM features into a written contractual answer before the ingestion path is built, rather than discovering it at UAT.
Refusing the undocumented hybrid. Extending standard objects is fine; a half standard, half custom model with two almost synonymous vocabularies and no written boundary is worse than either pure choice.
Being able to recommend not adopting Health Cloud for a health adjacent product that holds no PHI, and defending that as the compliance cheapest architecture rather than as a shortcut.

Observable: In an architecture review, states plainly which of their own claims are verified from Salesforce documentation and which are inference, and the room trusts the verified ones more as a result.

Stuck at 10 looks like: Having a house answer. An architect who always recommends adopting, or always recommends custom, is not exercising judgment; they are applying a preference and calling it experience.

Using this rubric with the concepts guide.

Each level maps to the correspondingly numbered rung in concepts.md. If you clear a level's observable but the rung still surprises you, the gap is usually one of the three things this domain punishes hardest: mistaking a copy for a system of record, mistaking consent for access control, or mistaking a signed contract for a compliant org.


Part 3. Concepts.

Salesforce Health Cloud, Concepts.
Who this is for. An engineer who already builds on Salesforce, Apex, SOQL, LWC, flows, sharing rules, deployment, and has just been dropped into a clinical org. You do not need the platform re taught. You need to know what the health domain layer adds on top of it, what the clinical nouns mean, and which of your normal instincts become dangerous when the records contain protected health information.
What this guide is not. It is not a platform tutorial, for Apex, sharing mechanics, Person Accounts, Shield, and release/API version behaviour, read salesforce platform development. It is not a regulatory course, for HIPAA, PHI handling obligations, and the wider healthcare compliance landscape, read healthcare telehealth engineering. This guide sits in the seam between them: what the product gives you, and what it deliberately does not.
Naming, up front, because it will confuse you. Salesforce rebranded the industry cloud line under the Agentforce banner during 2025, 2026. The developer guide now renders as the Agentforce Health Developer Guide, and third party catalogues list the product as "Agentforce Health (formerly Salesforce Health Cloud)." The rename is branding level. The docs URL slug, many Salesforce Help page titles, the object and API names, and licence continuity all still say Health Cloud, and Salesforce's own pages use both names interchangeably. Nothing in the API surface changed. Separately, Data Cloud was renamed Data 360 (announced at Dreamforce 2025, effective around 14 Oct 2025) under the Agentforce 360 umbrella, same product underneath, and it matters here because the modern EHR ingestion story routes through it. This guide says "Health Cloud" throughout and means the product now branded Agentforce Health.

The engineering thesis.

Health Cloud is not an application. It is a domain layer: roughly forty plus named data models spanning eighty plus health objects, shipped as standard objects on the core platform, plus a set of configurable UI components and integration templates that assume those objects exist.

That single sentence generates almost every judgment call in this guide. Three consequences dominate:
You are adopting a vocabulary, not a system. CareProgram, CareProgramEnrollee, ClinicalEncounter, HealthCondition, MedicationRequest are nouns Salesforce has already named for you. The value is not that they do something, most of them do very little on their own, it is that they align with how the industry, and specifically HL7 FHIR, already names things. Adopting them buys you integration compatibility, hireability, and a shared language with clinical stakeholders. Building the equivalent as custom objects buys you a schema nobody else can read.
The clinical data is a projection, not a system of record. The EHR, Epic, Cerner, athenahealth, whatever the health system runs, is where clinical truth lives and where clinicians document care. Salesforce holds a copy, shaped for engagement, coordination, outreach, and service. Every architecture decision follows from taking that seriously. If you ever find yourself designing Salesforce as the authoritative store for a clinical fact, stop and re derive the requirement.
The compliance posture is yours, not the product's. Salesforce will sign a Business Associate Agreement for Health Cloud, and the BAA must be in place before any PHI enters the org. A signed BAA does not make an org compliant. Nothing in the object model automatically encrypts a field, automatically restricts a query, or automatically honours a consent record. The product gives you places to put the facts and platform controls you must configure. See healthcare telehealth engineering for the obligations themselves.

A fourth theme runs underneath all of it: the platform layer is where the sharp edges are. The single most consequential fact of 2026 for a clinical org is not a Health Cloud feature at all. In Summer '26, API version 67.0, SOQL, SOSL, DML, and Database methods default to user mode, enforcing the running user's field level security and object permissions, and is removed in favour of. Apex written against older API versions that quietly relied on system mode defaults to read PHI behaves differently once recompiled at v67. In a clinical org that is not a refactor; it is an access control change to regulated data.

How to use the ladder. Rungs 01, 03 are orientation and the data model, an evening each, and you stop being lost. Rungs 04, 06 are the working surface most projects actually build on. Rungs 07, 09 are where clinical orgs differ from every other Salesforce org you have worked in, and deserve slow reading. Rung 10 is the judgment call that gets asked in architecture review, and it has no single right answer.

Rung 01, Beginner What Health Cloud Actually Adds, and What It Is Not.

Cluster: Health Cloud as a domain layer of standard objects on core Salesforce. The Agentforce Health rebrand and the Data 360 rename. The distinction between Agentforce Health (the rebranded product) and Agentforce for Health (a library of prebuilt AI agent skills for providers, payers, public health, and life sciences, announced Feb 2025 and expanded in 2026). Life Sciences Cloud as a separate product, not a Health Cloud edition. The legacy managed package (HealthCloudGA ) versus the modern core platform delivery.

Handle: In a kickoff meeting, say what Health Cloud gives you that a well modelled custom org would not, a FHIR aligned vocabulary, prebuilt integration templates, and configurable clinical UI, without claiming it gives you compliance, an EHR, or clinical logic. And when a stakeholder or a blog post uses one of the four confusingly adjacent names, correctly identify which product they mean.

Health Cloud started life as a managed package in the HealthCloudGA namespace, layered on core Salesforce. Salesforce's own documentation now states that Health Cloud "has gradually moved away from distributing new features through the managed package," building directly on the core platform instead, and that most features and objects in the managed package section "have newer and better alternatives." Do not treat that as a deprecation announcement, no retirement date or end of life has been published, and plenty of orgs still run managed package configuration in production. Treat it as a directional fact with one very practical consequence: most tutorials and blog posts you will find are describing the old model.

The specific pattern you must recognise and reject when you meet it in a search result: the old managed package model where a patient is an Individual (an Account plus Contact pairing) and a care plan is a Case record with a lookup. Modern Health Cloud uses standard CarePlan objects and Person Accounts. If an article tells you to build care plans on Case, it is describing a superseded era.

Four names, four different things, learn the distinctions once:

What this means for scoping. The prebuilt value is in the vocabulary, the integration templates, and the clinical UI components. Anything you were going to write in Apex, you will still write in Apex.

Rung 02, Novice Identity: Patients Are Person Accounts.

Cluster: Person Accounts as the patient representation. Business accounts for organisations, payers, facilities, provider organisations. Providers and non clinical staff as either Person Accounts or Contacts. HealthcareFacility, PersonName, PersonLanguage, Identifier. Why enabling Person Accounts is a decision with consequences you cannot easily reverse.

Handle: Draw the identity layer for a scenario, a patient, her primary care physician, the physician's practice, the payer, and the hospital where she was admitted, and correctly say which of those is a Person Account, which is a business Account, and which is a Contact under a business Account. Then explain to a Salesforce developer who has never used Person Accounts why the patient is not just a Contact.

Health Cloud models patients as Person Accounts, and Person Accounts must be turned on in the org, Salesforce documents this specifically as "Turn on Person Accounts in Health Cloud." Person Accounts are a core platform feature with well known implications for record types, sharing, triggers, and reporting; those mechanics belong to salesforce platform development and are not re taught here. What matters domain side is the shape:
Person Account, a human who is the subject of care. The patient.
Business Account, an organisation. A payer, a hospital, a provider group, an employer sponsoring a programme.
Contact under a business Account, a person in their organisational role. A benefits coordinator at the payer, an office manager at the practice.
Provider, may be modelled either way depending on whether the provider is being treated as an individual party or as a role within an organisation. Health Cloud's Provider Network Management and Provider Relationship Management data models exist for the network side of this.

The clinical data model then adds satellite objects that exist precisely because healthcare identity is messier than CRM identity. Identifier exists because a patient carries many identifiers, medical record numbers per facility, payer member IDs, national identifiers, and none of them is the key. PersonName exists because names have types, prefixes, use periods, and change. PersonLanguage exists because language is a care delivery fact, not a preference field.

What this means for the schema. Do not add an MRN c text field to the patient record. The multi identifier problem is already modelled; using Identifier is what makes cross system matching tractable later. And do not assume the patient record is the only representation of that human in the org, a patient who is also a caregiver for another patient will show up in more than one relationship.

Rung 03, Novice The Clinical Data Model and Its FHIR Alignment.

Cluster: The FHIR Aligned Clinical Data Model and its Setup toggle. Alignment to FHIR v4.0 (R4) and support for HL7 v2.3 message types. The core clinical objects: ClinicalEncounter, HealthCondition, ClinicalServiceRequest, MedicationRequest, MedicationStatement, MedicationAdministration, MedicationDispense, DiagnosticSummary, CareObservation, PatientImmunization, AllergyIntolerance, CarePerformer, HealthcareFacility, CodeSet, CodeSetBundle. The projection principle.

Handle: Given a clinical fact stated in plain English, "she was prescribed metformin," "she is taking metformin," "the pharmacy filled it," "the nurse gave her a dose", pick the right object every time, and explain why those are four different objects rather than one with a status picklist.

The Clinical Data Model is built to align with FHIR R4 and is enabled via a Setup toggle named "FHIR Aligned Clinical Data Model." (Confirm the current enablement prerequisites and click path in Salesforce Help before you plan the work, this guide does not describe the steps, and does not claim the toggle is or is not reversible.)

The FHIR alignment is the whole point of the rung. FHIR draws distinctions that CRM modelling instinct wants to collapse, and it draws them because clinicians and safety systems need them:

Terminology is not decoration. Clinical data is coded, conditions, procedures, observations, medications all carry codes from external code systems, and CodeSet/CodeSetBundle exist so that a value can be carried with its system and version rather than as a bare string. An architecture that stores "Type 2 diabetes" as free text has thrown away the only thing that makes the record interoperable.

The projection principle, stated plainly. These objects are designed to be populated from an EHR through integration middleware. Salesforce is the engagement and coordination layer; it holds a shaped copy. Two rules fall out of that, and they are the rules you will actually be defending in design review:
Never present a Salesforce clinical record as authoritative. If a clinician needs the truth, they go to the EHR. Your UI should not invite the opposite belief.
Every clinical object needs provenance and freshness. Where did this come from, when was it synced, what happens when the source changes it. Design that in at rung 03, not at go live.

Rung 04, Intermediate Care Programs and Enrolment.

Cluster: CareProgram and the Care Program Management model, CareProgramEnrollee, CareProgramEnrollmentCard, CareProgramProduct, CareProgramTeamMember, CareProgramEligibilityRule, EnrollmentEligibilityCriteria, CareProgramGoal, CareProgramProvider, CareProgramCampaign, CareProgramEnrolleeProduct, CareProgramPlanTemplate. The enrolment lifecycle and its junction record. Where the model touches core CRM, Lead, Campaign, Product, Survey Invitation, Service Appointment, Task, User, Work Type.

Handle: Model an employer sponsored wellness programme end to end, eligibility rules, a campaign that sources candidates, enrolment, the care team assigned to each enrollee, the goals tracked, the products or services delivered, using the standard objects and without inventing a custom junction. Then explain why CareProgramEnrollee is the record everything else hangs off.

A CareProgram represents a set of activities offered to participants, therapy programmes, financial assistance, education, wellness and fitness, typically offered by an employer or an insurer. It is the most CRM shaped part of Health Cloud, and that is why it is the part most projects actually build on: it is where clinical concerns meet marketing, service, scheduling, and product.

CareProgramEnrollee is the junction that represents a participant enrolled in a programme, and it is the load bearing record of the whole model. Almost everything programme specific about a person, their team, their products, their enrolment card, their progress, attaches to the enrollee rather than to the patient. This is deliberate and correct: a person may be enrolled in several programmes with different teams and different consent, and programme scoped facts must not leak between them.
The exact lookup field on CareProgramEnrollee that points at the Person Account is not documented in the sources this guide was built from. Check the object reference in your own org's schema browser before writing code against it, do not assume the field name.

The CRM seam is the interesting part. Candidates arrive as Leads or through a Campaign. Eligibility is expressed through CareProgramEligibilityRule and EnrollmentEligibilityCriteria rather than in Apex. Services delivered map to Product and CareProgramProduct. Follow up uses Task, Service Appointment, and Work Type, meaning field service and scheduling machinery is available to a care programme without you building it. Assessments reach participants as Survey Invitations. An engineer who reaches for custom objects here is rebuilding a model that already ships.

Do not confuse programme enrolment with care management. Health Cloud also has an Integrated Care Management data model, distinct from Care Program Management. This guide does not enumerate its objects, the authoritative object list was not verifiable when this was written, so treat the Integrated Care Management inventory as something to read out of the current developer guide rather than from memory or from a blog.

Rung 05, Intermediate The 360 View Is Assembled, Not Shipped.

Cluster: The Patient Card, configured from the Health Cloud Lightning Admin app (Patient Card Configuration becomes New). The Enhanced Health Timeline as a Lightning component with explicitly configured object participation. The Timeline and Unified Health Scoring data models. Console app design for care coordinators.

Handle: When a stakeholder says "we want a 360 view of the patient," decompose that request into the specific components and the specific objects each one must surface, and push back on the implicit assumption that a single screen can be everything to everyone.

There is no monolithic "patient 360" screen you switch on. The 360 view is assembled from configurable components, and the assembly is the design work.

The Patient Card is configured in the Health Cloud Lightning Admin app: Patient Card Configuration becomes New. It is the at a glance summary, what a user must see about this person before doing anything. The Enhanced Health Timeline is a Lightning component you place on a record page, and which objects appear on it is explicitly configured. That configuration is a clinical decision disguised as an admin task: a timeline showing every CareObservation is unreadable, a timeline missing AllergyIntolerance is unsafe.

Design for the role, not for the patient. A care coordinator, an intake agent, a pharmacist, and a benefits specialist need genuinely different first screens. The temptation is one page with everything and component visibility rules; the better answer is usually distinct app + page assignments per persona. This also has a compliance dimension you will meet at rung 08, the less PHI a role sees by default, the smaller your minimum necessary problem.

Performance is a real constraint here, because a 360 view is by construction a fan out of queries across many objects for one record. The techniques are core platform techniques; see salesforce platform development. What is domain specific is that you cannot solve it by showing less clinically important data, the safety relevant items are non negotiable, so the trimming has to happen elsewhere.

Rung 06, Intermediate The EHR Seam: FHIR, HL7, and Where Data Actually Lands.

Cluster: Supported standards, FHIR R4, HL7 v2, HL7 CDS Hooks 2.0, C CDA, Da Vinci PAS. Salesforce's two named native FHIR APIs. MuleSoft Direct integration apps. The older MuleSoft Accelerator for Healthcare with Patient 360 reference implementations against Epic and Cerner, and an HL7 v2 to FHIR converter template. The architectural signal that newer apps land data in Data 360 rather than directly in Health Cloud objects.

Handle: Sketch the integration architecture for a new clinical org, which standard carries which payload, which prebuilt app (if any) applies, where the data lands first, and what has to happen before it reaches a Health Cloud object, and be honest about which parts are prebuilt versus which you are writing.

Salesforce ships two named FHIR APIs for Health Cloud: the FHIR Questionnaire API (FHIR compliant Questionnaire and QuestionnaireResponse against assessments modelled in Salesforce) and the FHIR Prior Authorization Submission API v1.0, aligned to HL7 Da Vinci Prior Authorization Support. Those are the confirmed native FHIR endpoints.
Do not repeat the vendor blog claim that Health Cloud offers a broad "HL7 FHIR compliant inbound API library" or a general purpose inbound FHIR R4 server accepting arbitrary resource reads and writes. That claim did not come from Salesforce documentation. If an architecture depends on it, verify it against current Salesforce docs before committing, otherwise assume the general FHIR ingress is your middleware's job.

MuleSoft Direct is the documented prebuilt EHR path. The published app list is worth reading as a map of what Salesforce considers the standard health integration problems:
Bulk Claims Data Ingestion into Data Cloud
Bulk Data Ingestion from an EMR into Data Cloud
C CDA Document Extraction and Ingestion into Data Cloud
EMR Workflow Integration Using Clinical Decision Support Hooks
Claims (Blue Button) Synchronization with Health Cloud and Data Cloud
Event Based Ingestion into Health Cloud
FHIR System Integration in Real Time Using Generic FHIR Client
FHIR Subscription for Utilization Management
EMR Synchronization with Health Cloud
Prior Authorization EMR Retrieval / Prior Authorization Claim Submission
QHIN (Kno2) Integration
athenahealth Integration Client

Separately, the older MuleSoft Accelerator for Healthcare provides Patient 360 reference implementations with HL7 v2 and FHIR R4 options against Epic and Cerner, plus an HL7 v2 to FHIR converter template based on the HL7 v2 to FHIR Implementation Guide. That converter matters more than it sounds: a great deal of real hospital traffic is still HL7 v2 messaging, and the Clinical Data Model supports HL7 v2.3 message types for exactly that reason.

Read the app list for the architectural signal. Most of the newer apps land data in Data Cloud / Data 360, not directly in Health Cloud objects. That is the direction of travel: bulk clinical and claims data goes to the data platform, and Health Cloud objects hold the subset that operational users act on.
Unresolved and consequential: whether Data 360 is BAA covered for PHI, and whether a Health Cloud BAA extends to it, to Agentforce, or to Einstein/LLM features, was not confirmed for this guide. Do not assume PHI may be placed in Data 360 or processed by an Agentforce agent under your existing BAA. Get that answered in writing by whoever owns the Salesforce contract before you design an ingestion path through it. This is a contract question, not an engineering one, and it is the kind of question that invalidates an architecture late if you defer it.

Rung 07, Advanced Clinical Versus Non Clinical Workflows.

Cluster: Where the clinical boundary sits in a Salesforce org. Utilization Management, Benefits Verification, Pharmacy Benefits Verification, Coverage Requirement Discovery, Provider Network Management, Health Insurance, Social Determinants, Patient Segmentation, Home Health, Remote Monitoring and Device Registration, Disease Surveillance, Crisis Support Center Management, Financial Assistance Program, Intelligent Document Automation, Health Assessments, Electronic Signatures. Why most Health Cloud work is legitimately non clinical, and why the distinction changes your review bar.

Handle: Given a backlog of twenty requirements, sort them into clinical and non clinical, justify each call, and state what the clinical ones need that the non clinical ones do not, different review, different testing, different failure analysis, different stakeholders signing off.

The forty plus data models are not all clinical. A large share of the surface area is administrative healthcare: eligibility, benefits, coverage, prior authorisation, provider networks, financial assistance, document handling, outreach and segmentation. Those are recognisably CRM, service, and operations problems that happen to sit in a healthcare context.

The distinction is not academic. It sets your engineering bar:

That last row is the one engineers get wrong. In clinical display, an empty result and "no known allergies" are different facts, and rendering the first as the second is a safety defect. Similarly, a medication list that failed to sync must say so rather than render an incomplete list silently. This is the same discipline as never displaying an unknown cost basis as zero in a financial system, but with a worse consequence.

Decision support deserves particular care. Health Cloud's supported standards include CDS Hooks 2.0, and MuleSoft Direct ships an EMR workflow integration app using clinical decision support hooks. Anything that surfaces a recommendation into a clinician's workflow is a category of software that carries regulatory weight; that is a question for healthcare telehealth engineering and for your compliance function, and it is not one an engineer should answer alone.

Rung 08, Advanced Consent, PHI, and How the Sharing Model Expresses Care Relationships.

Cluster: The core Salesforce Consent Data Model, global consent, engagement channel consent, contact point consent, data use purpose. ContactPointTypeConsent. Authorization forms with an Is Signature Required flag and multiple text versions per language, region, and situation. Care team, based sharing: visibility limited to assigned care team members, layered with record level sharing rules partitioning by facility, region, or business unit. Care team members as internal users, external providers, or relatives. The v67 user mode default as an access control change to PHI.

Handle: Design the access model for a multi facility provider org, a patient's record visible to her assigned care team, partitioned so that clinicians at one facility do not see another facility's patients by default, with an auditable break glass path, and separately design how a marketing message checks consent before it sends. Then articulate why those are two different problems that people constantly conflate.

Consent and access control are not the same thing, and Health Cloud does not merge them.

Consent uses the core Salesforce Consent Data Model, not a Health Cloud specific one. It operates at four levels: global consent, engagement channel consent, contact point consent, and data use purpose. ContactPointTypeConsent holds channel type consent, email, phone. Authorization forms support an Is Signature Required flag, and a single form can carry multiple text versions for different languages, regions, and situations, which is exactly what a real consent programme needs. The mechanics are platform mechanics; see salesforce platform development.
The critical caveat. Nothing verified for this guide says Health Cloud enforces consent automatically. Do not assume consent records gate record access, API reads, or outbound messages without explicit configuration or code. Treat consent as a data model you are obliged to honour, not as an enforcement engine. If your design relies on the platform stopping a message, prove that it does, in your org, with a test.

Access control is a separate stack. The Health Cloud pattern is care team, based sharing: record visibility limited to assigned care team members, layered with record level sharing rules that partition by facility, region, or business unit. Care team members may be internal Salesforce users, external providers, or relatives, which is why this cannot be modelled as role hierarchy alone; a patient's daughter is not in your role hierarchy.
What this guide will not tell you: the mechanism. Whether care team sharing is implemented with Apex managed sharing, sharing sets, a particular Share object, or a specific sharing reason was not verifiable. Secondary sources support only the behaviour. Before you build on it, open your org and determine the actual mechanism empirically, because whether it is manual, Apex managed, or criteria based determines recalculation cost, deployability, and whether an ownership change silently drops access. Likewise, whether CareTeam and CareTeamMember are standard objects, managed package objects, or both, and how they relate to CareProgramTeamMember, is unresolved; verify against your own schema rather than a blog post.

The v67 fact belongs here. With SOQL, SOSL, DML, and Database methods defaulting to user mode in API v67.0, and removed in favour of, Apex that previously read PHI in system mode may now return fewer rows or fewer fields once recompiled at the new version. In a clinical org this cuts both ways: it is a genuine tightening in your favour, and it is a behaviour change in code that touches regulated data, so it needs the testing you would give a migration rather than the testing you would give a version bump.

Rung 09, Advanced Audit, Retention, and Operating a Clinical Org at Volume.

Cluster: The shared responsibility posture and the BAA as a precondition. Encryption at rest as included, versus Shield Platform Encryption for field level encryption of specific PHI fields. Event Monitoring for who accessed what, from where, when. Field Audit Trail: up to 200 tracked fields per object, archival into the FieldHistoryArchive big object, governed by a per object HistoryRetentionPolicy, with defaults of archive after 18 months in production and 1 month in sandbox, archived data retained 10 years (configurable 0, 10 years per object), and archived rows removed from the History related list once copied. Contrast with plain Field History Tracking as the non Shield baseline.

Handle: Given a retention and auditability requirement from a compliance officer, translate it into a concrete configuration, which fields are tracked, what HistoryRetentionPolicy each object carries, what Event Monitoring is collected and where it goes, which fields are Shield encrypted and what that costs you in filtering and search, and be able to say plainly which parts of the requirement the platform does not satisfy.

A signed BAA is a precondition, not an achievement. Salesforce will sign a Business Associate Agreement for Health Cloud, and it must be in place before PHI enters the org. It does not make the org compliant. The obligations themselves belong to healthcare telehealth engineering; what belongs here is the mapping from obligation to platform control.

Field Audit Trail is the piece engineers under plan. It raises tracked fields to up to 200 per object, archives history into the FieldHistoryArchive big object, and is governed per object by a HistoryRetentionPolicy. Defaults: archive after 18 months in production, 1 month in sandbox, and retain archived data for 10 years, configurable 0, 10 years per object. Once rows are copied to the archive they disappear from the History related list, which means any UI or report your users rely on for "what changed" must be built with the archive in mind, or it will silently start returning less after eighteen months. Big object query characteristics are their own discipline; treat archived history as a different access pattern, not as a longer table.

Plain Field History Tracking is the non Shield baseline. Knowing where that baseline ends is how you tell a compliance officer honestly whether the org already meets a requirement or needs an add on purchase.
On volume numbers. This guide deliberately quotes none. Object record ceilings, big object query behaviour, skinny table applicability, and Data 360 ingestion throughput in a clinical org were not verified here. Get current numbers from Salesforce for your edition and your contract before you design around them, and be suspicious of any architecture whose viability depends on a limit you read in a blog post.

The operational posture that actually matters. Clinical orgs accumulate more history per record than commercial orgs, keep it longer, and are asked about it under adversarial conditions. Design for the audit request you will receive in year three, not the demo you are giving next month. Concretely: know, before go live, how you would answer "who viewed this patient's record between these dates," and whether the answer requires Event Monitoring you have not bought.

Rung 10, Architect Health Cloud or Core Objects: Making the Call and Owning It.

Cluster: The genuine tradeoff. What adopting the domain layer costs and buys. Where custom objects on core Salesforce are the honest answer. Managed package era inheritance in an existing org. Rebrand and product boundary churn as an architectural risk. Sequencing an adoption so the irreversible decisions come last where possible.

Handle: Walk into an architecture review with a health adjacent product and defend either answer, adopt Health Cloud, or build on core objects, on the merits of this org, this data, this team, and this contract. Change your mind when the facts change. Name the decisions that are hard to reverse and say when each must be made.

There is no default answer. Here is the honest shape of it.

Adopt Health Cloud when:
You exchange clinical data with EHRs, payers, or HIEs. FHIR alignment is the whole ballgame; a custom schema means writing and maintaining the mapping layer forever.
You need more than one of the shipped domains, care programmes and utilization management and provider networks. The marginal cost of the second and third is near zero; the marginal cost of the second and third custom domain is not.
Prebuilt integration templates map to your actual sources. A MuleSoft Direct app that matches your EMR is real delivered work.
You want to hire people who already know the vocabulary, and you want your model to survive the team that built it.
Your clinical UI needs, patient card, timeline, are close to what ships. Rebuilding a configurable timeline is a project.

Build on core objects when:
Your product is health adjacent rather than clinical. Scheduling, billing, member service, or an employer wellness app that never holds a diagnosis may not need eighty objects and their configuration surface.
You hold no PHI, and can credibly keep it that way. This is a much stronger reason than it first appears, it changes your compliance posture, your contract, and your hiring.
The domain models you would use are the ones this guide flagged as unresolved. If the load bearing objects for your use case are ones whose behaviour you cannot verify from documentation, that is a real risk with a real cost.
Your org already has significant managed package era investment and the migration cost dominates. "Superseded" is not "must migrate this year." There is no published retirement date, do not let anyone tell you there is.

The decisions that are expensive to reverse. Rank your sequencing by this, not by feature order:

Three architect level judgments worth stating explicitly.

First: the naming churn is a risk signal, not just an annoyance. Health Cloud became Agentforce Health, Data Cloud became Data 360, and patient services scope migrated to Life Sciences Cloud, all inside roughly a year. Product boundaries in this portfolio are moving. Depend on object and API names, which stayed stable through all of it, and be sceptical of architectures that depend on a product boundary staying where it is today.

Second: refuse to design PHI into anything whose coverage you have not confirmed. The unresolved BAA scope around Data 360, Agentforce, and Einstein/LLM features is the single most likely thing to invalidate a 2026 clinical architecture late. An architect's job here is to convert that from a technical unknown into a contractual answer, in writing, before the ingestion path is built. Being the person who asked early is cheap; being the person who asked at UAT is not.

Third: adopt the vocabulary even when you customise. The worst outcome is not "we used Health Cloud and it was heavy," nor "we built custom and it was work." It is a hybrid where half the model uses FHIR aligned standard objects and half uses custom objects that mean almost but not quite the same thing, with no documented boundary. If you extend, extend from the standard objects and write down where the line is. The line, written down, is worth more than either choice.

Where to go next.
rubric.md, self rate against these ten rungs.
dictionary.md, the vocabulary, including the four confusable product names.
salesforce platform development, Apex, sharing mechanics, Person Accounts, Shield, API versions and release behaviour.
healthcare telehealth engineering, HIPAA, PHI obligations, and the regulatory landscape this guide deliberately defers to.
data modeling and domain driven design, for rungs 03 and 10, where the real modelling arguments happen.
authorization and permissions in practice, for rung 08.
data privacy pii lifecycle, for rung 09 retention thinking.


Part 4. High Level Lesson.

Salesforce Health Cloud (Agentforce Health): The Full Ladder.
Health Cloud isn't a new database, it's a licensed layer of clinical vocabulary, identity rules, and integration plumbing bolted onto the same core Salesforce platform you already know. This mini course walks the whole ladder: what it adds, how patients are modeled, how the clinical data lines up with FHIR, how care programs enroll people, how the 360 view gets built, where EHR data actually lands, how clinical and non clinical work differ, how consent and sharing express care relationships, how audit and retention work at volume, and how you decide when to reach for it versus plain core objects.

Tier: Mid to senior platform / integration engineering
Lesson handle: salesforce health cloud/high level lesson

Part 1, What Health Cloud Actually Adds, and What It Is Not.

Intuition.

Picture core Salesforce as an empty office building: floors, wiring, elevators, a directory system (Accounts, Contacts, Cases), a general purpose CRM shell that could run a car dealership or a law firm. Health Cloud doesn't replace the building. It's a fit out crew that moves in and builds clinic shaped rooms: exam rooms with the right cabinets (clinical objects), a scheduling desk that understands care teams, a records room that speaks the hospital's paperwork format (FHIR/HL7 alignment). The building's foundation, elevators, and security system are still the same core platform, Apex, SOQL, sharing rules, Setup. What changed is the furniture and the floor plan, licensed and installed for a clinical tenant.

And, as of the 2025, 2026 rebrand cycle, the sign on the door changed too, the building is now marketed as "Agentforce Health", but the floor plan, the wiring, and the room labels underneath are still the same "Health Cloud" you'd find in developer docs and object names.

What's actually happening.

Health Cloud is a licensed product that ships standard objects, standard automation, and pre built UI components on top of core Salesforce, organized into more than 40 named data models spanning 80+ objects: Clinical, Care Program Management, Integrated Care Management, Health Insurance, Provider Network Management, Provider Relationship Management, Medication Management, Utilization Management, Home Health, Social Determinants, Patient Segmentation, Disease Surveillance, Crisis Support Center Management, Advanced Therapy Management, Adverse Events, Remote Monitoring and Device Registration, Benefits Verification, Pharmacy Benefits Verification, Coverage Requirement Discovery, FHIR Subscription, Intelligent Document Automation, Health Assessments, Timeline, Unified Health Scoring, Electronic Signatures, Financial Assistance Program, and Participant Management, among others.

The product's naming has two layers you need to keep straight, because vendors and blog posts blur them constantly:
The rebrand. Health Cloud is now marketed as "Agentforce Health." The official developer guide's title literally says "Agentforce Health Developer Guide." This is a branding move that swept the whole industry cloud lineup (Financial Services Cloud, Education Cloud, and others all got the "Agentforce" prefix). Critically, the rename is branding level only, object API names, the docs URL slug, help page titles, and license/pricing continuity all still say "Health Cloud." Salesforce's own materials use both names interchangeably. When you write or talk about this product, say "Health Cloud (now branded Agentforce Health)" and move on, don't imply the underlying API surface changed.
Genuinely separate products that share a naming neighborhood. "Agentforce for Health" is a library of prebuilt AI agent skills and actions for providers, payers, public health, and life sciences use cases, a different thing from the rebranded product itself. "Data Cloud" was separately renamed "Data 360" (effective roughly October 2025) under the broader Agentforce 360 umbrella, and it matters here because a lot of Health Cloud's modern EHR ingestion pattern routes through it. And "Life Sciences Cloud" is a wholly separate product, Salesforce's newer offering for pharma, biotech, and medtech (patient services, clinical trials, HCP engagement), not a Health Cloud edition. Work that used to be described loosely as "Health Cloud for life sciences" mostly belongs to Life Sciences Cloud now.

The other thing worth knowing before you write a line of code: the managed package is legacy. Health Cloud started life as a managed package under the HealthCloudGA namespace. Salesforce's own documentation now says the product "has gradually moved away from distributing new features through the managed package" and that most managed package era objects "have newer and better alternatives." The classic tutorial era pattern, patient represented as an Individual (Account + Contact) with a Care Plan lookup pointing to a Case record, is the old way. The current pattern uses standard CarePlan objects and the newer data models listed above. If you land on a blog post or old training material describing patients as Cases, treat it as historical, not current practice.

No end of life date for the managed package has been published anywhere I could confirm, don't say "deprecated" or "retired," just say "superseded, no longer where new features land."

The workflow (copy this).

When you're orienting yourself in an unfamiliar Health Cloud org, or deciding how to describe the product to someone else, run this sequence:
Ask which name is on the docs and the Setup menu you're looking at, "Health Cloud" and "Agentforce Health" both refer to the same underlying product; don't let the label confuse you into thinking there are two systems.
Check whether the org still has the managed package (HealthCloudGA prefixed objects) installed and in active use, versus running on the newer standard objects. This tells you whether you're reading legacy code or current pattern code.
If integration or data ingestion work is involved, ask explicitly whether "Data Cloud" in a doc or ticket means the older name for the same thing now called Data 360, teams mid rename will use both.
If the scope touches pharma, clinical trials, or patient recruitment, stop and ask whether the actual target product is Life Sciences Cloud, not Health Cloud, they're built for adjacent but different jobs.

Produce the artifact.

A one paragraph orientation note for a new team member or stakeholder, e.g.:
"This org runs Health Cloud, Salesforce's clinical industry layer on top of standard Salesforce, you'll also see it called 'Agentforce Health' in newer docs, same product, same object names. We're on the modern standard object pattern, not the legacy managed package, so patients are Person Accounts with CarePlan objects, not Case based care plans. Where we ingest EHR data, it currently lands in Data 360 (the renamed Data Cloud) before it reaches Health Cloud objects."

Pitfalls.
Treating "Agentforce Health" as a different, newer product with different capabilities, it's the same object model with a new name on the tin.
Copying object patterns from an old blog post or Trailhead module without checking whether it's managed package era (Case based care plans) versus current standard objects.
Confusing "Agentforce for Health" (the AI skill library) with "Agentforce Health" (the rebranded product), they're one word apart and mean different things.
Assuming Health Cloud and Life Sciences Cloud are interchangeable for pharma adjacent work, they're not; check which one the actual requirement calls for.

Terms used.
Health Cloud, Salesforce's clinical industry product built on core Salesforce, marketed since 2025, 2026 as "Agentforce Health."
Managed package, Health Cloud's original delivery mechanism (HealthCloudGA namespace); superseded by standard objects for new work.
Data 360, the current name for what was Data Cloud; Health Cloud's modern EHR ingestion path routes through it.
Life Sciences Cloud, a separate Salesforce product for pharma/biotech/medtech, not a Health Cloud edition.

Going deeper.

Continue to identity modeling in Part 2, or jump to the platform layer cross link for Person Accounts and API version behavior in.

Part 2, Identity: Patients Are Person Accounts.

Intuition.

Core Salesforce was built for B2B: an Account is a company, a Contact is a person who works there. Healthcare doesn't fit that shape, the "customer" is a human being, not an organization, but you still want the reporting, sharing, and record type machinery that Accounts give you. Salesforce's answer, used heavily in Health Cloud, is the Person Account: a hybrid record that behaves like an Account (so it gets Account level sharing, record types, and opportunity/relationship modeling) but represents a single human being, merging what would otherwise be a separate Account + Contact pair into one row you interact with as a person.

Think of it like a hotel that normally only has "Corporate Accounts" as guests, but adds a "Individual Guest" room type that still uses the same reservation system, same billing pipeline, same loyalty program, it just represents one person instead of a company.

What's actually happening.

In Health Cloud, patients are modeled as Person Accounts. This isn't automatic, Person Accounts must be explicitly turned on in the org, via a documented Setup step ("Turn on Person Accounts in Health Cloud"), and it's the kind of org wide toggle you flip once, early, deliberately.

Around that patient identity, the org typically has several other identity shapes at once:
Providers and non clinical staff may be modeled as Person Accounts or as ordinary Contacts, depending on the org's needs.
Business Accounts represent organizations, payers (insurance companies), facilities (hospitals, clinics), and provider organizations (a medical group, a practice).

This matters more than it looks, because Person Accounts change how sharing, record types, and reporting behave compared to a plain Contact, anyone building automation, list views, or integration mappings against "the patient" needs to know they're pointing at an Account shaped record, not a Contact shaped one, so Account level sharing rules and record type logic apply to patients directly.

The workflow (copy this).
Confirm Person Accounts are enabled in the org before assuming any patient modeling pattern, check Setup, don't assume from a data dictionary alone.
When you look at a "patient" record, check whether it's a Person Account (Account object with a Contact merged in) versus a legacy Individual (Account + separate Contact, an older pattern), this affects which lookups and sharing rules apply.
When modeling a new relationship, patient to provider, patient to payer, patient to facility, identify which side is a person (Person Account) and which side is an organization (Business Account), and build the relationship (lookup, junction object, or care team) accordingly.
Don't assume every human in the org is a Person Account, providers and staff may deliberately stay as plain Contacts if the org doesn't need Account level behavior for them.

Produce the artifact.

A short identity map for a new integration or feature, in plain text:
"Patient = Person Account. Referring physician = check: Person Account or Contact in this org. Insurer = Business Account (payer). Clinic location = Business Account (facility). Any new object I build that references 'the patient' should lookup to Account, not Contact."

Pitfalls.
Building a lookup field to Contact when the target is actually a Person Account (which is fundamentally an Account record), this is one of the most common Health Cloud modeling mistakes for people coming from plain CRM Salesforce.
Assuming Person Accounts is on by default, it's an explicit org setting, and older or non clinical orgs may not have it enabled.
Treating every "person shaped" record the same way, patients, providers, and staff can each be Person Accounts or Contacts depending on org configuration, so verify per org rather than assuming a universal pattern.

Terms used.
Person Account, an Account record representing an individual human, merging Account and Contact behavior; how Health Cloud models patients.
Business Account, a standard Account representing an organization (payer, facility, provider group).

Going deeper.

Person Account mechanics themselves are core platform behavior, not Health Cloud specific, for the underlying object mechanics, sharing implications, and setup details, cross reference. Next: how the clinical data itself is shaped, in Part 3.

Part 3, The Clinical Data Model and Its FHIR Alignment.

Intuition.

Imagine every hospital and EHR vendor speaks a slightly different dialect of "medical record." One system calls it a "problem list," another calls it "diagnoses," a third nests it three levels deep in a proprietary schema. FHIR (Fast Healthcare Interoperability Resources) is the industry's attempt at a common language, a shared vocabulary and shape for things like "this patient has this condition," "this patient was prescribed this medication," "this patient had this encounter." Health Cloud's Clinical Data Model is built to speak that dialect natively, so that when clinical data flows in from an EHR, it lands in Salesforce objects shaped the same way FHIR shapes them, not translated into some Salesforce specific clinical vocabulary you'd have to relearn.

What's actually happening.

The Clinical Data Model is built to align with FHIR v4.0 (R4) and also supports HL7 v2.3 message types (the older, pipe delimited messaging standard still widely used for real time clinical events like admissions and lab results). It isn't on by default, it's switched on via a Setup toggle called "FHIR Aligned Clinical Data Model." (The exact enablement steps, prerequisites, and whether the toggle is reversible are not confirmed here, treat that mechanic as something to verify in your own org before flipping it, not something to describe confidently from memory.)

The confirmed object set includes:
ClinicalEncounter, a visit or interaction (an appointment, an ER visit, a telehealth session)
HealthCondition, a diagnosis or problem
ClinicalServiceRequest, an order for a service (a referral, a lab order, an imaging order)
MedicationRequest, MedicationStatement, MedicationAdministration, MedicationDispense, the different lifecycle stages of a medication (prescribed, reported as taken, actually given, actually dispensed, four distinct facts that FHIR deliberately keeps separate because they answer different questions)
DiagnosticSummary, results and findings
CareObservation, a clinical measurement or observation (vitals, labs)
PatientImmunization, vaccination records
AllergyIntolerance, allergy and intolerance records
CarePerformer, who performed a clinical act
HealthcareFacility, where care happened
Identifier, PersonName, PersonLanguage, supporting identity/demographic structures that mirror FHIR's own way of representing these as structured sub elements rather than flat fields
CodeSet, CodeSetBundle, the coded vocabulary machinery (think ICD 10, SNOMED, RxNorm codes) that clinical data is tagged with

The important architectural point: the intended source of this data is an EHR, reaching Salesforce via integration middleware. This is a projection of the EHR into Salesforce, not the system of record. Health Cloud's clinical objects are meant to hold a working copy of clinical facts for care coordination and engagement purposes, the legal, authoritative medical record almost always still lives in the EHR itself. That distinction should shape every design decision you make around these objects: don't build workflows that assume Salesforce is the last word on a diagnosis or medication list; build workflows that assume Salesforce is a synchronized, care team facing view of what the EHR says.

The workflow (copy this).
Before modeling any clinical fact, ask: "does this correspond to a FHIR resource?" If yes, check whether the FHIR Aligned Clinical Data Model already has an object for it (HealthCondition, MedicationRequest, etc.) before inventing a custom object.
When you see four medication related objects and aren't sure which one applies, ask which lifecycle stage you're describing, was it prescribed (MedicationRequest), self reported as taken (MedicationStatement), actually administered by staff (MedicationAdministration), or actually handed over by a pharmacy (MedicationDispense)? These are deliberately not one object.
Confirm with the integration team where the EHR feed lands and how often it syncs, never assume Salesforce clinical objects are real time or authoritative without checking.
Treat CodeSet / CodeSetBundle as the place coded clinical vocabulary lives, and don't invent free text alternatives to coded fields where a code set already exists, coded data is what makes interoperability and later Data 360 pipelines actually work.

Produce the artifact.

A short "which object do I use" cheat line for a teammate:
"Diagnosis becomes HealthCondition. Order for a test or referral becomes ClinicalServiceRequest. Prescription written becomes MedicationRequest; patient says they're taking it becomes MedicationStatement; nurse actually gives it becomes MedicationAdministration; pharmacy actually fills it becomes MedicationDispense. A visit itself becomes ClinicalEncounter. A lab value or vital becomes CareObservation. Remember: this is a synced copy of EHR truth, not the source of truth."

Pitfalls.
Assuming Salesforce clinical objects are the authoritative medical record, they're a synchronized projection from the EHR via middleware; write back and legal record questions belong to the EHR.
Collapsing the four medication objects into one because they "sound similar", each represents a distinct real world event with different clinical meaning.
Building custom objects for clinical facts that already have a FHIR aligned home in the standard model, this defeats the interoperability the model exists for.
Flipping the "FHIR Aligned Clinical Data Model" Setup toggle without first understanding its scope in your specific org, the enablement mechanics weren't independently confirmed here, so treat it as something to test carefully, not something to assume is trivially reversible.

Terms used.
FHIR (Fast Healthcare Interoperability Resources), the HL7 industry standard for structuring and exchanging clinical data; Health Cloud's Clinical Data Model aligns to FHIR R4 (v4.0).
HL7 v2, an older, still widely used real time clinical messaging standard, separate from FHIR.
Clinical Data Model, the FHIR aligned object set (ClinicalEncounter, HealthCondition, etc.) that represents clinical facts in Health Cloud.
System of record, the authoritative source for a piece of data; for clinical facts, that's typically the EHR, not Health Cloud.

Going deeper.

For how this clinical data actually travels from the EHR into these objects, see Part 6. Next up here: what happens once a patient is enrolled in a structured program, in Part 4.

Part 4, Care Programs and Enrolment.

Intuition.

A "care program" is the Health Cloud equivalent of a gym membership tier, but for clinical or wellness services: a defined bundle of activities, a diabetes management track, a smoking cessation program, a post surgical recovery track, a financial assistance program, that an employer, insurer, or health system offers, that people can be checked for eligibility against, enrolled into, and tracked through. The program is the offering; the enrollee record is the membership card that says who's in it, since when, and how they're progressing.

What's actually happening.

The confirmed Care Program Management objects are:
CareProgram, the offering itself: a defined set of activities (therapy, financial assistance, education, wellness/fitness) made available to participants by an employer or insurer
CareProgramEnrollee, the junction object representing a specific participant enrolled in a specific program. This is the load bearing object in the whole model, almost everything else hangs off it.
CareProgramEnrollmentCard, CareProgramProduct, CareProgramTeamMember
CareProgramEligibilityRule, EnrollmentEligibilityCriteria, the rules that determine whether someone qualifies
CareProgramGoal, CareProgramProvider, CareProgramCampaign, CareProgramEnrolleeProduct, CareProgramPlanTemplate

The model also touches several objects you'd recognize from plain Salesforce or Health Cloud's identity layer: Account/Person Account (who the enrollee is), Lead and Campaign (how they were recruited into the program), Product (what's being delivered), Survey Invitation, Service Appointment, Task, User, and Work Type (how the work of running the program gets scheduled and staffed).

One thing worth flagging clearly as unverified: the exact lookup field on CareProgramEnrollee that points at the patient's Person Account (its precise API name) wasn't confirmed by the source material, the relationship exists conceptually (an enrollee is a person enrolled in a program), but don't state a specific field name for it without checking your own org's schema.

The workflow (copy this).
When someone asks "is this patient in program X," the answer lives on CareProgramEnrollee, not on the CareProgram record itself, the program defines the offering; the enrollee record defines the relationship and its state.
To determine whether a person can be enrolled, look at CareProgramEligibilityRule and EnrollmentEligibilityCriteria before building custom eligibility logic, the model already has a place for this.
To track progress within a program (goals, deliverables, team assignments), attach to CareProgramGoal, CareProgramEnrolleeProduct, and CareProgramTeamMember rather than inventing parallel tracking fields on the Person Account.
When recruitment or marketing is involved, expect Lead and Campaign objects to feed into enrollment, this isn't a pure clinical workflow, it has a marketing/outreach front end (CareProgramCampaign).

Produce the artifact.

A short enrollment status query description for a stakeholder:
"To find every patient currently enrolled in the diabetes program: start from CareProgram, join to CareProgramEnrollee for that program, filter by enrollment status. Eligibility was checked at enrollment time against CareProgramEligibilityRule. Their progress toward program goals lives on CareProgramGoal records hung off their CareProgramEnrollee."

Pitfalls.
Modeling enrollment as a flag or lookup field directly on the Person Account instead of using CareProgramEnrollee, this breaks the model's ability to represent one person enrolled in multiple programs simultaneously.
Building bespoke eligibility check logic in Apex or Flow when CareProgramEligibilityRule / EnrollmentEligibilityCriteria already model this.
Assuming a specific field name for the enrollee to Person Account lookup without checking the actual org schema, this detail wasn't independently confirmed here.

Terms used.
CareProgram, the defined offering (a set of activities) made available to participants.
CareProgramEnrollee, the junction record representing a specific person's enrollment in a specific program; the central object of this data model.
Eligibility rule, configured criteria (CareProgramEligibilityRule, EnrollmentEligibilityCriteria) determining whether a person qualifies for a program.

Going deeper.

For how enrollment data and clinical facts surface together on a single patient view, continue to Part 5.

Part 5, The 360 View Is Assembled, Not Shipped.

Intuition.

A lot of people picture "the Health Cloud 360 view" as a single screen that just exists the moment you turn the product on, like a dashboard that ships pre built. It isn't. It's closer to a modular TV wall at a control room: the frame is there, but you choose which camera feeds go on which panel, and someone has to wire each feed in. Health Cloud gives you the components and the configuration surface; the specific view a clinician or care coordinator actually sees is something an admin assembles for that org's workflow.

What's actually happening.

Two named, confirmed pieces make up the "360" experience:
The Patient Card is configured from the Health Cloud Lightning Admin app, under Patient Card Configuration becomes New. It's a summary component, the equivalent of a patient facing header strip showing key facts at a glance, and what appears on it is a deliberate, per org configuration choice, not a fixed template.
The Enhanced Health Timeline is a Lightning component you drop onto a record page (typically the patient's Person Account page). It shows a chronological view of clinical and care events, and, critically, which objects feed into that timeline is explicitly configured, not automatic. If a clinical object type (say, immunizations, or a specific care program milestone) isn't configured to appear on the timeline, it won't show up there even though the underlying data exists.

The practical consequence: if a user says "the 360 view is missing data," the first diagnostic question is never "is Health Cloud broken", it's "was this object type ever configured to appear on the Patient Card or the Timeline." This is a configuration gap far more often than a data or integration gap.

The workflow (copy this).
When investigating a "missing data on the patient view" complaint, check the Patient Card Configuration and the Enhanced Health Timeline's object list before assuming a data sync or permissions problem.
When designing a new clinical workflow that needs to surface a new object type to end users, plan for an explicit configuration step (adding it to the Patient Card or Timeline) as part of the rollout, it doesn't happen automatically just because the object has data.
Keep the Patient Card (summary/header style facts) and the Enhanced Health Timeline (chronological event stream) conceptually separate when designing what goes where, they serve different reading patterns (at a glance versus history).

Produce the artifact.

A short rollout checklist line to hand to an admin:
"New object type X now has real data flowing in. Before calling this feature 'live' for end users, confirm it's been added to the Patient Card Configuration and/or the Enhanced Health Timeline's configured object list, the data existing in Salesforce doesn't mean it's visible on the patient's 360 view yet."

Pitfalls.
Assuming the 360 view is a fixed, out of the box screen, it's assembled per org from configurable components.
Debugging "missing patient data" as a data or integration issue first, when it's frequently a Patient Card / Timeline configuration gap.
Forgetting that adding a new clinical or care program object type to the data model doesn't automatically surface it anywhere a user can see, visibility is a separate, deliberate configuration step.

Terms used.
Patient Card, a configurable summary component on the patient record page, set up via Patient Card Configuration in the Health Cloud Lightning Admin app.
Enhanced Health Timeline, a configurable Lightning component showing a chronological stream of clinical/care events, with per org control over which object types feed it.

Going deeper.

The data that populates these components frequently comes from outside Salesforce entirely, see Part 6 for how it gets there.

Part 6, The EHR Seam: FHIR, HL7, and Where Data Actually Lands.

Intuition.

Think of the boundary between an EHR (Epic, Cerner, athenahealth, or any hospital system) and Health Cloud as a border crossing with several different lanes, each built for a different kind of traffic: a fast lane for real time clinical events, a bulk cargo lane for large historical data dumps, a document lane for scanned records, and a forms lane for structured questionnaires. Salesforce and MuleSoft (Salesforce's integration platform) have built named crossings for each of these traffic types, and, this is the architecturally important part, most of the newer crossings don't drop their cargo straight into Health Cloud's clinical objects. They drop it in Data 360 first, and Health Cloud draws from there.

What's actually happening.

Salesforce ships two native FHIR APIs specifically for Health Cloud, not just middleware connectors:
FHIR Questionnaire API for Health Cloud, a FHIR compliant Questionnaire / QuestionnaireResponse interface against assessments modeled in Salesforce (think intake forms, screening tools).
FHIR Prior Authorization Submission API for Health Cloud v1.0, aligned to the HL7 Da Vinci Prior Authorization Support implementation guide, for submitting prior auth requests in a standardized way.

The broader set of standards supported across the health integration surface: FHIR R4, HL7 v2, HL7 CDS Hooks 2.0 (Clinical Decision Support Hooks, real time decision support triggers inside an EHR workflow), C CDA (Consolidated Clinical Document Architecture, a document based clinical exchange format), and Da Vinci PAS (Prior Authorization Support).

It's worth being precise about scope here: only those two named APIs (Questionnaire, Prior Authorization Submission) are confirmed. Marketing language claiming a broad, general purpose "HL7 FHIR compliant inbound API library" for arbitrary resource read/write came from a vendor blog, not from Salesforce directly, don't repeat that as a confirmed capability.

For the prebuilt integration path, MuleSoft Direct integration apps are the documented, named set of pre built EHR connectors:
Bulk Claims Data Ingestion into Data Cloud
Bulk Data Ingestion from an EMR into Data Cloud
C CDA Document Extraction and Ingestion into Data Cloud
EMR Workflow Integration Using Clinical Decision Support Hooks
Claims (Blue Button) Synchronization with Health Cloud and Data Cloud
Event Based Ingestion into Health Cloud
FHIR System Integration in Real Time Using Generic FHIR Client
FHIR Subscription for Utilization Management
EMR Synchronization with Health Cloud
Prior Authorization EMR Retrieval
Prior Authorization Claim Submission
QHIN (Kno2) Integration
athenahealth Integration Client

Separately, the older MuleSoft Accelerator for Healthcare provides Patient 360 reference implementations supporting HL7 v2 and FHIR R4 against Epic and Cerner, plus an HL7 v2 to FHIR converter template based on the HL7 v2 to FHIR Implementation Guide.

The architectural signal worth internalizing: most of the newer MuleSoft Direct apps land data in Data 360 first, not directly in Health Cloud objects. A handful of apps (Event Based Ingestion into Health Cloud, EMR Synchronization with Health Cloud, FHIR Subscription for Utilization Management) do target Health Cloud objects more directly, often for real time or event driven cases. If you're planning an integration, the first design question is which of these two shapes, batch through Data 360, or event driven into Health Cloud, actually matches your latency and volume needs.

The workflow (copy this).
When scoping a new EHR integration, ask which of the named MuleSoft Direct apps matches the use case before designing something custom, there's likely already a named pattern for bulk EMR data, C CDA documents, claims, or real time events.
Determine whether the target landing zone is Data 360 or Health Cloud objects directly, this changes your data freshness expectations and what downstream components (like the Enhanced Health Timeline) can actually see.
For structured assessments or intake forms, check the FHIR Questionnaire API before building a custom form and storage mechanism.
For prior authorization workflows, check the FHIR Prior Authorization Submission API and the Da Vinci PAS aligned pattern before inventing a bespoke submission flow.
Don't assume a general purpose inbound FHIR server exists for arbitrary resource types, only the two named APIs are confirmed; anything else needs a named MuleSoft app or custom integration work.

Produce the artifact.

A short integration scoping note:
"For this EHR feed: is it bulk historical data, a document extract, a claims feed, or a real time event? Bulk/document/claims becomes likely a MuleSoft Direct app landing in Data 360 first, then synced to Health Cloud. Real time clinical event becomes check Event Based Ingestion into Health Cloud or FHIR Subscription for Utilization Management. Structured assessment becomes FHIR Questionnaire API. Prior auth becomes FHIR Prior Authorization Submission API."

Pitfalls.
Assuming Health Cloud has a general purpose FHIR server accepting any resource type, only two specific FHIR APIs are confirmed (Questionnaire, Prior Authorization Submission).
Designing an integration as if data always lands directly in Health Cloud objects, most modern bulk paths land in Data 360 first, which affects latency and where you query from.
Reinventing a bulk EMR ingestion or C CDA extraction pipeline from scratch without checking whether a named MuleSoft Direct app already covers it.
Confusing the newer MuleSoft Direct apps with the older MuleSoft Accelerator for Healthcare, they're documented separately and the Accelerator is specifically an Epic/Cerner Patient 360 reference implementation with its own HL7 v2 to FHIR converter template.

Terms used.
FHIR R4, the specific FHIR version (v4.0) Health Cloud's Clinical Data Model aligns to.
C CDA, Consolidated Clinical Document Architecture, a document based clinical exchange format.
CDS Hooks, HL7's Clinical Decision Support Hooks standard, for real time decision support triggers inside EHR workflows.
Da Vinci PAS, the HL7 Da Vinci Prior Authorization Support implementation guide.
MuleSoft Direct, Salesforce's named catalog of prebuilt integration apps for healthcare EHR/claims/document ingestion.

Going deeper.

Whether PHI flowing through Data 360 or these integration paths is covered by the same BAA as Health Cloud proper is a genuinely open, unverified question, see the consent/PHI discussion in Part 8 for what is and isn't confirmed there.

Part 7, Clinical Versus Non Clinical Workflows.

Intuition.

Not everyone touching a Health Cloud org is doing clinical work. A care coordinator scheduling a follow up call, a benefits verification specialist checking insurance coverage, a financial assistance program administrator processing an application, and a nurse documenting a medication administration are all working in the same org, but they're doing fundamentally different kinds of work, against different parts of the data model, often with different levels of access to sensitive clinical detail. It's the difference between the people who run a hospital's front desk and billing office versus the people charting in the exam room, same building, very different jobs, very different need to know.

What's actually happening.

The data model inventory from Part 1 makes this split visible in the object names themselves. Clearly clinical models: Clinical (the FHIR aligned data model from Part 3), Medication Management, Utilization Management, Home Health, Advanced Therapy Management, Adverse Events, Remote Monitoring and Device Registration, Health Assessments. Clearly non clinical or administrative models: Health Insurance, Provider Network Management, Provider Relationship Management, Benefits Verification, Pharmacy Benefits Verification, Coverage Requirement Discovery, Financial Assistance Program, Participant Management, Patient Segmentation. Some models sit in between and serve both audiences: Care Program Management (Part 4) mixes clinical goals with administrative enrollment and eligibility machinery; Integrated Care Management coordinates across both (though its specific object inventory wasn't independently confirmed here, treat named objects for it as unverified).

This split matters for two practical reasons. First, role design: a benefits verification specialist role should typically have no business reading HealthCondition or MedicationRequest records, and a clinical role should typically have no business editing CareProgramEligibilityRule financial assistance criteria, the object model gives you natural seams to build field level security and permission sets around, matching real job functions rather than a blanket "everyone sees everything" default. Second, workflow design: clinical workflows tend to be event driven and time sensitive (an encounter happens, a medication is administered, a lab result comes back), while administrative workflows tend to be process driven and stateful (an application moves through review stages, a benefits check runs and returns a status). These have different automation shapes, Flow driven state machines for administrative processes, versus event triggered logic for clinical events.

The workflow (copy this).
Before granting a permission set or profile access to a Health Cloud data model, classify it as clinical, administrative, or mixed, and design field level security accordingly rather than granting blanket object access.
When designing automation, ask whether the trigger is an event (clinical, real time) or a process stage change (administrative, workflow driven), this shapes whether you reach for event triggered Apex/Flow or a stateful approval/process driven Flow.
For mixed models like Care Program Management, separate the clinical goal tracking pieces (CareProgramGoal) from the administrative enrollment/eligibility pieces (CareProgramEligibilityRule, EnrollmentEligibilityCriteria) when assigning access, even though they live in the same data model.

Produce the artifact.

A short role to object access mapping fragment:
"Benefits Verification Specialist role: read/write on Health Insurance, Benefits Verification, Coverage Requirement Discovery objects; no access to Clinical Data Model objects (HealthCondition, MedicationRequest, etc.). Clinical Care Coordinator role: read/write on Clinical, Care Program Management (clinical goal fields), Medication Management; read only on Health Insurance for coverage context."

Pitfalls.
Granting a single broad permission set that spans clinical and administrative objects because "it's all Health Cloud", this is the single most common access control mistake in these orgs and directly undermines the care team based sharing model discussed in Part 8.
Building administrative processes (benefits checks, financial assistance applications) with clinical style event triggers when a stateful process/approval pattern fits better, or vice versa.
Treating Integrated Care Management's object inventory as confirmed, it wasn't; don't name specific objects for it without checking your own org.

Terms used.
Field level security (FLS), per field read/edit permission, the mechanism for restricting clinical detail from non clinical roles within the same org.
Mixed data model, a Health Cloud model (like Care Program Management) that contains both clinical and administrative object surfaces.

Going deeper.

This access control seam connects directly to the sharing and consent model, continue to Part 8.

Part 8, Consent, PHI, and How the Sharing Model Expresses Care Relationships.

Intuition.

In a regular CRM, "who can see this record" is usually about sales territory or account ownership. In a clinical org, "who can see this record" is a legal and ethical question with real consequences, and the answer usually isn't "everyone on my team," it's "only the specific people currently involved in this person's care." Health Cloud expresses that idea through care teams: instead of sharing a patient's record broadly by department or role, the org narrows visibility down to the specific clinicians, coordinators, and sometimes even the patient's own relatives, who are actually on that patient's care team, the same way a hospital doesn't let every nurse in the building pull up every patient's chart, only the ones actually assigned to that patient's floor or case.

What's actually happening.

Two distinct topics get bundled together here, and it's worth keeping them separate:

Consent. Health Cloud does not have its own bespoke consent object model, it uses the core Salesforce Consent Data Model, the same one available platform wide, configured for clinical use. That model operates at four levels: global consent, engagement channel consent, contact point consent, and data use purpose. The confirmed object for channel type consent is ContactPointTypeConsent, which holds consent by channel (email, phone, etc.). Authorization forms in this model support an Is Signature Required flag and can hold multiple text versions per form, for different languages, regions, or situations, which matters a lot in healthcare where consent language is often legally mandated per jurisdiction. Two other objects that plausibly play a role here, AuthorizationFormConsent and DataUsePurpose, exist on the core platform and are plausible fits, but their specific role in the Health Cloud consent flow wasn't independently confirmed, so don't assert them as confirmed Health Cloud consent objects without checking. And critically: no source confirms that consent records automatically enforce anything, there's no evidence that a consent record blocks record access, blocks an API read, or blocks a message send just by existing. Treat consent in this model as data you're responsible for honoring through your own configuration or code, not as an automatic enforcement engine, unless you've verified otherwise in your specific org.

Sharing / care teams. The Health Cloud pattern is care team based sharing: record visibility is limited to the people assigned to a patient's care team, layered with record level sharing rules that further partition access by facility, region, or business unit. Care team members can be internal Salesforce users, external providers, or even relatives of the patient. This is the practical mechanism that operationalizes the "need to know" idea from Part 7.

That said, the exact implementation mechanism is unverified, don't claim it uses Apex managed sharing, sharing sets, a specific Share object, or a specific reason code. Secondary sources only confirm the behavior (care team members get access; others generally don't), not the underlying plumbing. Whether CareTeam and CareTeamMember are standard objects, managed package objects, or some mix, and exactly how they relate to CareProgramTeamMember from Part 4, is also unconfirmed, some sources list CarePlan, Condition, CareTeamMember, and Goal together in ways that look like a blend of legacy managed package naming and current standard naming, so treat any specific object name here as something to verify against your own org's schema rather than something to state confidently.

The other unavoidable question in this territory is HIPAA. HIPAA compliance is a shared responsibility posture, not a product feature you switch on. Salesforce will sign a Business Associate Agreement (BAA) for Health Cloud, and that BAA is a prerequisite before any PHI (Protected Health Information) should enter the org at all, but a signed BAA does not, by itself, make an org compliant; the org's own configuration, access controls, and processes carry real weight too. Database level encryption at rest is included by default; field level encryption of specific PHI fields requires the separate Shield Platform Encryption add on. Event Monitoring (a Shield capability) covers who accessed what, from where, and when. Field Audit Trail (covered next in Part 9) covers retention.

A set of genuinely important, genuinely unresolved questions sits right at this seam, and none of them should be answered confidently without checking current Salesforce documentation directly: whether Data 360 is BAA covered for PHI, whether the Health Cloud BAA automatically extends to Data 360, to Agentforce agents, or to Einstein/LLM adjacent features, and whether Agentforce agents or the Einstein Trust Layer are HIPAA eligible at all. Given the integration pattern from Part 6, where most modern EHR ingestion lands in Data 360 first, this is not an academic question; it's a live design constraint. Don't assume PHI can safely flow into Data 360 or be processed by an AI agent feature just because it lives in a Health Cloud org under a signed BAA.

The workflow (copy this).
When a record visibility question comes up ("why can't this coordinator see this patient"), check care team assignment first, that's the documented behavior, but don't explain the mechanism to a stakeholder in specific technical terms (sharing rules type, object name) unless you've verified it in that org.
When consent needs to be modeled, start from the core Salesforce Consent Data Model's four levels (global, channel, contact point, purpose) rather than inventing a Health Cloud specific consent scheme.
Before any PHI enters a Data 360 pipeline, an Agentforce agent flow, or any Einstein/LLM feature, treat BAA coverage as an open legal question to raise with whoever owns the Salesforce contract, do not assume the existing Health Cloud BAA extends automatically.
For field level protection of specific PHI fields, know that base platform encryption at rest is not the same as field level encryption, the latter needs Shield Platform Encryption specifically.

Produce the artifact.

A short escalation note for a real project:
"Before we route data type through Data 360 / an Agentforce agent, we need contractual confirmation that the existing Health Cloud BAA covers that specific product surface, this is unconfirmed and carries real compliance risk if assumed. In the meantime, care team assignment governs record visibility for this patient's data; consent is tracked via the standard Consent Data Model (ContactPointTypeConsent for channel level), but consent records are not confirmed to enforce access automatically, so specific workflow should not rely on that assumption without additional checks."

Pitfalls.
Stating a specific sharing mechanism (a particular Share object, a specific Apex managed sharing pattern, a specific reason code) for care team sharing, unverified, don't assert it.
Assuming a signed consent record blocks something (access, an API read, a message send) without confirming that enforcement actually exists in that org's configuration.
Assuming PHI is safe to route through Data 360, Agentforce, or Einstein features under the existing Health Cloud BAA, none of that extension is confirmed, and getting it wrong is a compliance failure, not a cosmetic bug.
Treating "we signed a BAA" as equivalent to "we are HIPAA compliant", the BAA is a prerequisite and a shared responsibility framework, not a compliance guarantee on its own.
Naming CareTeam / CareTeamMember as confirmed standard objects with a defined relationship to CareProgramTeamMember, this specific relationship is unverified.

Terms used.
BAA (Business Associate Agreement), the legal agreement Salesforce signs that must be in place before PHI enters an org; a prerequisite for compliance, not a guarantee of it.
Shield Platform Encryption, the add on required for field level encryption of specific PHI fields (separate from default encryption at rest).
Care team, the set of people (internal users, external providers, relatives) assigned to a patient, used as the basis for Health Cloud's record sharing pattern.
Consent Data Model, the core Salesforce object model (four levels: global, channel, contact point, purpose) that Health Cloud configures for consent, rather than having its own bespoke version.

Going deeper.

For the regulatory grounding behind HIPAA and PHI obligations themselves (not the Salesforce mechanics), see. For how retention and audit trail work once you've got the access model right, continue to Part 9.

Part 9, Audit, Retention, and Operating a Clinical Org at Volume.

Intuition.

A hospital doesn't just need to control who can see a chart today, it needs to be able to answer, months or years later, "who looked at this record, when, and what did it say at that time." That's the difference between access control (Part 8) and audit/retention (this part): access control is the lock on the door; audit and retention are the security camera footage and the archived paper trail that prove, after the fact, who came through and what the room looked like at any given moment.

What's actually happening.

Two Shield capabilities cover this ground in a Health Cloud org, and they answer different questions:
Event Monitoring answers "who accessed what, from where, and when", the access log side of the story.
Field Audit Trail answers "what did this field used to say, and for how long do we have to keep proof of that", the field history retention side.

Field Audit Trail's specifics are concrete and worth knowing precisely:
It raises the number of trackable fields to up to 200 per object (well beyond plain Field History Tracking's much smaller default limit).
History is archived into the FieldHistoryArchive big object, a purpose built storage type designed for very large volumes of historical records, distinct from a regular custom object.
Retention is governed by a HistoryRetentionPolicy configured per object.
Default behavior: field history is archived after 18 months in production, 1 month in sandbox, and archived data is retained for 10 years by default, configurable anywhere from 0 to 10 years per object.
Once history rows are archived into FieldHistoryArchive, they're removed from the standard History related list on the record, they still exist, just not in the same place you'd normally look.

The contrast worth internalizing: plain Field History Tracking (the non Shield baseline available in any Salesforce org) tracks fewer fields and has much thinner retention behavior. Field Audit Trail is the clinical grade version, and in a HIPAA adjacent org handling PHI, it's the kind of capability you'd expect to be turned on and configured deliberately per object, not left at defaults without review, object owners should decide the retention window per object based on actual regulatory or organizational retention requirements, not just accept whatever the default happens to be.

Beyond audit and retention specifically, actual data volume ceilings in a clinical org, object record caps, how big objects like FieldHistoryArchive perform under heavy query load, Data 360 ingestion throughput limits, are not something confirmed here. Don't state numbers for those; they're genuinely org size and edition dependent and need to be checked against current documentation or Salesforce's own guidance for the specific org in question.

The workflow (copy this).
When PHI bearing fields need historical accountability, confirm Field Audit Trail (not just plain Field History Tracking) is enabled for those objects, check the per object field count against the 200 field ceiling if the object is heavily tracked.
For each object under Field Audit Trail, deliberately set the HistoryRetentionPolicy rather than accepting the 18 month archive/10 year retain default without checking whether that matches actual regulatory or contractual retention requirements for that data.
When someone can't find expected field history on a record, check whether it's aged into FieldHistoryArchive, it's still there, just not on the standard related list anymore.
Pair Field Audit Trail (what changed) with Event Monitoring (who looked at what) when building a full audit story, they answer different questions and neither substitutes for the other.
Don't quote specific volume or throughput ceilings for the org without checking current Salesforce documentation, treat any number you don't have a source for as unknown, not zero or unlimited.

Produce the artifact.

A short audit configuration note for a compliance review:
"PHI bearing objects list have Field Audit Trail enabled, tracking up to 200 fields each. History archives to FieldHistoryArchive after the standard 18 month production window and is retained per each object's configured HistoryRetentionPolicy, currently set to X years, reviewed against retention requirement source. Access level auditing (who viewed what) is separately covered by Event Monitoring. Data volume ceilings for this org's scale have not been independently verified against current platform limits and should be confirmed before action if volume is a concern."

Pitfalls.
Assuming plain Field History Tracking is sufficient for PHI bearing fields, it has a much lower field count ceiling and thinner retention behavior than Field Audit Trail.
Leaving HistoryRetentionPolicy at its default for every object without checking whether the default (18 month archive, 10 year retain) actually matches the org's real regulatory or contractual retention obligations.
Looking for old field history on the standard related list after it's aged into FieldHistoryArchive, it's moved, not deleted.
Quoting specific data volume or throughput limits for a clinical org without a verified source, none were confirmed here.
Treating Event Monitoring and Field Audit Trail as interchangeable, one is access logging, the other is field change history and retention; a real audit story needs both.

Terms used.
Event Monitoring, a Shield capability logging who accessed what, from where, and when.
Field Audit Trail, a Shield capability tracking up to 200 fields per object, archiving history into the FieldHistoryArchive big object under a per object HistoryRetentionPolicy.
FieldHistoryArchive, the big object that stores archived field history once it ages out of the standard History related list.
HistoryRetentionPolicy, the per object configuration controlling how long archived field history is retained (default 10 years, configurable 0 10).

Going deeper.

For the platform level mechanics of big objects, Shield, and Event Monitoring beyond their Health Cloud application, see. Finally: how to decide when any of this machinery is worth reaching for at all, in Part 10.

Part 10, Health Cloud or Core Objects: Making the Call and Owning It.

Intuition.

Health Cloud is a specialized toolkit, not a default. Reaching for it is like reaching for a surgical kit instead of a regular first aid box, the right call when you're actually doing surgery, but overkill and unnecessarily complex if what you actually needed was a bandage. Every one of the previous nine parts described real, specific capability: FHIR aligned clinical objects, care program enrollment machinery, care team sharing, Shield grade audit trails. All of that is licensed, configured, and operated with real weight. The question this final part answers is: when does a project actually need that weight, versus when is it solving a problem that plain core Salesforce objects (Accounts, Contacts, Cases, custom objects) already handle just fine?

What's actually happening.

There's no single documented decision tree for this, it's a judgment call informed by everything in Parts 1 through 9. But the shape of the decision follows directly from what Health Cloud actually adds versus what it costs:

Reach for Health Cloud when:
The org needs to represent genuinely clinical facts (diagnoses, medications, encounters) in a way that has to interoperate with an EHR via FHIR/HL7, Part 3's Clinical Data Model exists specifically for this, and building an equivalent from scratch on core objects means re deriving FHIR alignment yourself, badly.
The work involves structured program enrollment with eligibility rules, goals, and team assignment at any real scale, Part 4's Care Program Management model is purpose built for exactly this pattern, and a custom junction object version of the same thing tends to converge on reinventing most of it anyway.
Patient facing identity needs Account level behavior (sharing, record types) rather than plain Contact behavior, Part 2's Person Account pattern.
The org has genuine PHI handling and compliance obligations that need Shield grade audit trail, care team based sharing, and a signed BAA, Parts 8 and 9.
Pre built EHR integration patterns (MuleSoft Direct apps, the two native FHIR APIs) directly match the integration need, Part 6.

Stay on core objects when:
The domain isn't actually clinical, it's adjacent (general customer service, non health scheduling, a wellness product with no PHI or EHR seam) and doesn't need FHIR alignment, care team sharing semantics, or PHI grade audit trail.
The volume and complexity don't justify the licensing and configuration overhead of standing up 40+ data models' worth of surface area when a handful of custom objects would do the same job with far less operational weight.
The relationship structure doesn't actually need care team based sharing, standard role hierarchy, sharing rules, or simpler custom sharing already fit.
Life Sciences Cloud, Data 360, or a different specialized product is actually the better fit for the specific job (Part 1), picking Health Cloud reflexively because the domain is "healthcare adjacent" is a common mis scoping mistake.

Owning the call also means owning its downstream consequences honestly: choosing Health Cloud commits the org to Person Account identity modeling (Part 2), FHIR shaped clinical data with an EHR as system of record (Part 3), configuration heavy 360 views that need deliberate object visibility setup (Part 5), and a compliance posture that requires active attention rather than passive assumption (Part 8, Part 9). None of that is "free" just because the license is turned on. Conversely, choosing to stay on core objects for a healthcare adjacent but non clinical need isn't a lesser choice, it's often the more honest, lower risk one, especially given how much of Health Cloud's real weight (BAA obligations, care team sharing, Shield grade retention) only pays for itself when the underlying need for it is real.

The workflow (copy this).
Name the actual domain need in plain language before naming a product: "we need to track a diagnosis that syncs with an EHR" is a Health Cloud need; "we need to track a customer's health adjacent preference with no PHI" often is not.
Check whether PHI is genuinely involved. If yes, the BAA, Shield grade audit (Part 9), and care team sharing (Part 8) considerations become mandatory, not optional, that's the point where the weight of Health Cloud starts paying for itself.
Check whether EHR interoperability (FHIR/HL7) is a real, near term requirement, not a hypothetical future one, building the Clinical Data Model's FHIR alignment (Part 3) from scratch on core objects is expensive and easy to get subtly wrong; if you need it, use the purpose built model rather than reinventing it.
If the domain is adjacent to healthcare but is actually pharma, clinical trials, or life sciences patient engagement, check Life Sciences Cloud before defaulting to Health Cloud (Part 1).
If none of the above genuinely apply, resist the pull of "it sounds medical, so it must be Health Cloud", plain core objects, sized to the actual requirement, are very often the more maintainable answer.

Produce the artifact.

A short scoping decision memo template:
"Domain need: plain description. PHI involved: yes/no, and why. EHR/FHIR interoperability required: yes/no, near term or hypothetical. Care team based sharing genuinely needed: yes/no. Decision: Health Cloud / Life Sciences Cloud / core Salesforce objects, because the specific need from Parts 1 9 that does or doesn't apply."

Pitfalls.
Reaching for Health Cloud because the domain "sounds medical" without checking whether PHI, FHIR interoperability, or care team sharing are actually required.
Building a custom, from scratch clinical or program enrollment model on core objects when Health Cloud's purpose built equivalent (Parts 3, 4) would save real effort and avoid subtle correctness gaps, once the domain genuinely calls for it.
Choosing Health Cloud for pharma/clinical trials work that actually belongs to Life Sciences Cloud.
Underestimating the ongoing compliance weight (BAA, Shield configuration, retention policy review) that comes bundled with a genuine Health Cloud PHI use case, and treating it as a one time setup cost rather than an ongoing operational responsibility.

Terms used.
PHI (Protected Health Information), the class of data whose presence is the strongest single signal that Health Cloud's compliance machinery (BAA, Shield, care team sharing) is actually warranted.
Scoping decision, the deliberate, documented choice of Health Cloud versus Life Sciences Cloud versus core Salesforce objects, made against the actual domain need rather than surface level domain resemblance.

Going deeper.

This closes the ladder. For the platform mechanics referenced throughout (Person Accounts, user mode Apex data access, Shield, sharing), see. For the regulatory and HIPAA grounding referenced in Parts 8 9, see. To revisit any individual rung in isolation, the companion lesson files are through.


Part 5. What Health Cloud Adds.

What Health Cloud Actually Adds, and What It Is Not.
Health Cloud is a domain layer of roughly 40 data models over 80+ standard objects on core Salesforce, plus the four confusable product names and a legacy managed package still floating around underneath it.

Tier: 1/10 What Health Cloud Actually Adds, and What It Is Not Lesson handle:

Intuition.

Picture Salesforce as an empty warehouse: shelving, forklifts, a loading dock, a computer system that can track any box you put on any shelf. That's core Salesforce, objects, records, permissions, automation, a UI builder. It doesn't know or care whether the boxes are invoices, shipping manifests, or patient charts. It's a warehouse for data, generically.

Health Cloud is what happens when someone walks into that warehouse and installs healthcare specific shelving. They label sections "Clinical Encounters," "Care Programs," "Medication Requests," "Provider Networks." They bolt in a conveyor belt shaped to carry FHIR formatted boxes in from the hospital next door. They pre build a few standard loading dock layouts so a receiving clerk can glance at one screen and see a patient's whole recent history without hunting through every shelf by hand. None of that changes what a warehouse fundamentally is. It's still shelving, still a database, still generic infrastructure underneath, but now it's shelving that speaks the vocabulary of healthcare instead of forcing every healthcare concept to be reinvented from raw boxes and pallets.

That's the single most important thing to hold onto in this whole guide: Health Cloud is not an application, not an electronic health record (EHR), and not a compliance certificate. It doesn't replace Epic or Cerner sitting in a hospital's basement running clinical operations. It doesn't make an org HIPAA compliant by itself. What it actually is: a vocabulary and a set of pre built standard objects, screens, and integration templates, layered on top of the same core Salesforce platform every other Salesforce product is built on. Once you see it as a layer rather than a product, the rest of this guide, and a lot of confusing marketing language, gets much easier to parse.

What's actually happening.

Strip away the branding for a second and look at the mechanics. Core Salesforce gives you: custom objects, fields, page layouts, Lightning components, automation (Flow, Apex), sharing and permission models, and a general purpose FHIR adjacent integration story via middleware. None of that is healthcare specific. You could build a patient tracking system from that raw material, plenty of orgs did, before Health Cloud existed, but you'd be inventing your own object names, your own field structures, your own care team sharing logic, from scratch, on every implementation.

Health Cloud's actual contribution is that someone already did a large chunk of that inventing, and shipped it as standard objects you turn on rather than build yourself. Concretely, that means:
A vocabulary. Standard object names like CareProgram, CareProgramEnrollee, ClinicalEncounter, HealthCondition, and dozens more, so two different healthcare orgs built on Health Cloud share a common data shape instead of each reinventing "what a care program even is" as a bespoke custom object.
A large object surface. On the order of 40 named data models, Clinical, Care Program Management, Provider Network Management, Medication Management, Utilization Management, Social Determinants, and many others, spanning 80+ standard objects. You are not expected to use all 40; you turn on the models relevant to what you're building, the same way you wouldn't touch every warehouse shelf on a single order.
Configurable, not custom built, UI. Components like a patient summary card and a timeline of clinical activity ship as building blocks you configure and drop onto a record page, rather than screens you write from nothing.
Integration templates for the EHR seam. Pre built middleware apps and a couple of native FHIR aligned APIs aimed at the specific, recurring problem of getting clinical data out of an EHR and into a Salesforce shaped record, so that problem doesn't get solved from scratch at every implementation either.

None of that is a new kind of software. It's core Salesforce objects, core Salesforce automation, and core Salesforce sharing, just pre populated with healthcare's vocabulary and pre wired with healthcare's common integration patterns. Anything you already know about how core Salesforce objects, permissions, or Apex behave still applies here without modification. Health Cloud doesn't get its own separate rulebook.

What Health Cloud is explicitly not:
Not an EHR. It doesn't replace the clinical system of record that actually runs a hospital's or clinic's care delivery. The clinical data model is designed to receive a projection of EHR data via integration, not to be the authoritative source that clinicians chart into during a visit.
Not a compliance guarantee. Turning Health Cloud on doesn't make an org HIPAA compliant, doesn't encrypt PHI fields by default, and doesn't audit access on its own. Compliance is a shared responsibility that involves the org's own configuration choices and separate platform add ons, that's covered later in this guide (Lesson 8 and Lesson 9), and the regulatory side of it belongs to a different guide entirely.
Not a single monolithic app. There's no one "Health Cloud" screen you log into. It's a layer of objects and configurable components you assemble into whatever workflow your org needs, closer to a kit of parts than a finished product.

The naming problem, handled directly.

If you've read anything about this product recently, you've likely run into at least two different names for it, and possibly four. This is worth untangling explicitly, because the names get used loosely even in Salesforce's own materials, and mixing them up leads to real confusion about what a given feature actually does.

1. Health Cloud is now branded "Agentforce Health." As part of a platform wide rebrand that swept across Salesforce's industry products in 2025, 2026, Health Cloud picked up the name "Agentforce Health." This is important to get right in scope: the rename is branding level, not a product change. The developer documentation URL slugs, the help page titles for the data model objects, the object and API names themselves, and licensing continuity all still say "Health Cloud" underneath the new marketing name. Salesforce's own help content uses both names interchangeably depending on which page you land on. Treat "Health Cloud" and "Agentforce Health" as the same product wearing two labels, and describe it that way rather than picking one name and pretending the other doesn't exist, readers, teammates, and job postings will use both.

2. "Agentforce for Health" is a different thing, not the rebranded product itself, but a library of prebuilt AI agent skills and actions aimed at providers, payers, public health, and life sciences use cases. It's something you might layer on top of Health Cloud (or not), not another name for Health Cloud itself. The naming similarity to "Agentforce Health" is exactly the kind of thing that causes people to conflate the two in conversation, they are not the same thing, and one is a rebrand while the other is a feature library.

3. Data Cloud was renamed "Data 360." This isn't a Health Cloud product at all, but it comes up constantly in Health Cloud material because a lot of the modern EHR ingestion story, pulling bulk clinical or claims data in from an EMR, routes through it. Same underlying product, new umbrella name, part of the same broader rebrand wave.

4. Life Sciences Cloud is a genuinely separate product, not an edition or flavor of Health Cloud. It's Salesforce's post Veeva split offering aimed at pharma, biotech, and medtech, patient services, clinical trial recruitment and e consent, and HCP (healthcare provider) engagement. If you've seen older material describing "Health Cloud for life sciences" patient services work, a meaningful chunk of that scope has since moved to sit under Life Sciences Cloud instead.

Four names, four different things, a rebrand, a feature library, an unrelated renamed product, and a genuinely separate product.

The legacy managed package.

Before Health Cloud built directly on core platform objects, it started life as a managed package, installed code living in the HealthCloudGA namespace, sitting on top of core Salesforce rather than being made of core Salesforce objects itself. Salesforce's own documentation now says plainly that Health Cloud "has gradually moved away from distributing new features through the managed package," and that most managed package era objects "have newer and better alternatives" on the core platform.

Here's the precise language to use, and the language to avoid: the managed package is legacy and superseded, it is not receiving new feature investment, and current best practice builds on the standard objects instead. It is not, as far as anything confirmed here shows, formally deprecated or retired, and there is no confirmed end of life date. Don't write those words about it. The honest description is "older, no longer where new capability lands," not "scheduled for shutdown."

The pattern worth being able to spot and reject on sight is the managed package era data shape for patients: patient modeled as an Individual, meaning a paired Account and Contact record, with a care plan hung off of a Case record. That reuses Salesforce's generic support ticket object (Case) to represent something clinical, which is a sign the org is built on the old package pattern. The modern equivalent uses standard CarePlan objects and a purpose built care data model instead of overloading a ticketing object. If you inherit an org and see care plans living on Cases, or find yourself about to reach for that pattern in something new, that's your signal to look for the current standard object equivalent instead, later lessons in this guide (particularly Lesson 4 and Lesson 10) go into what the modern shape actually looks like.

Core platform at the bottom, the domain layer of standard objects in the middle, configured UI on top, with the managed package as an older side path that current work doesn't build on.

Delivery model, over time.

It's worth seeing this as a progression rather than a fixed state, because it explains why you'll find both patterns in the wild depending on how old an implementation is.

The delivery model moved from a bolt on package to purpose built standard objects, orgs built early may still show the old shape.

The workflow (copy this).

Use this whenever you're handed a Health Cloud org, a job description, or a vendor pitch, and need to figure out what you're actually looking at before you go any further.
Ask which name is being used, and translate it. If you hear "Agentforce Health," mentally substitute "Health Cloud", they're the same product. If you hear "Agentforce for Health," recognize that as the separate AI skills library, not the product itself. If "Data Cloud" or "Data 360" comes up, recognize that as a different, related product, not Health Cloud's own storage.
Ask what layer you're actually looking at. Is this core platform behavior (permissions, sharing, Apex) that would work identically in a non healthcare org? Is it a Health Cloud standard object or data model? Or is it a configured UI component built from those objects? Most confusion collapses once you place the thing in the right layer.
Check the object names for managed package smell. If you see the HealthCloudGA namespace prefix, or a care plan hanging off a Case, or "Individual" used as the description of what a patient record is, you're looking at the legacy pattern. That's not necessarily wrong in an existing org, but it's not where new work should start.
Never assume compliance or pricing from the product name. Health Cloud being turned on tells you nothing about whether the org has signed a BAA, encrypted its PHI fields, or which edition or SKU it's licensed under. Those are separate questions with separate answers you have to go find, not properties implied by the product name.
Ask "domain layer or full application?" before evaluating any claim about it. Marketing language sometimes describes Health Cloud in application terms ("the platform that runs care delivery"). The accurate frame is domain layer, vocabulary and objects a real application gets built with, not a finished application on its own.

Produce the artifact.

Write a short Health Cloud Orientation Note, four to six sentences, that you could hand to a teammate who's about to touch a Health Cloud org for the first time:
State plainly what layer Health Cloud sits at (core platform becomes domain layer becomes configured UI), and what it is not (not an EHR, not a compliance guarantee, not a standalone application).
Name at least two of the four confusable product names correctly and say what each one actually is.
State the managed package rule in your own words: legacy and superseded, not deprecated, no EOL date claimed, and the specific old pattern (Individual + Case based care plan) to watch for.
End with one sentence on how you'd check, in an actual org, whether you're looking at the legacy pattern or the current standard object pattern.

Keep this note, later lessons (especially Lesson 4 on care programs and Lesson 10 on making the Health Cloud or core objects call) build directly on the distinctions you're making here.

Pitfalls.
Calling Health Cloud an EHR. It is not the clinical system of record; it's designed to receive a projection of EHR data, not replace the EHR that runs actual care delivery.
Assuming "Health Cloud" makes an org HIPAA compliant. Compliance is a separate, shared responsibility question involving BAAs, encryption configuration, and audit setup, none of which turn on automatically because a product is installed. That gap is exactly why Lessons 8 and 9 exist.
Conflating "Agentforce Health" with "Agentforce for Health." One is the rebranded product itself; the other is a separate AI agent skills library. They share almost the same name on purpose, which is precisely why people mix them up in conversation and in writing.
Saying the managed package is "deprecated" or giving it an end of life date. Nothing confirmed here supports either claim. The accurate description is superseded and no longer where new features land, say that, not more.
Treating Health Cloud as one monolithic app you either "have" or "don't have." It's 40 data models you turn on selectively; an org might use the Clinical model and the Care Program model while never touching Provider Network Management or Utilization Management at all.
Reasoning about price, edition, or SKU gates from the product name. None of that was verified for this guide, and none of it should be inferred or guessed at from what a feature sounds like it should cost.

Terms used.
Health Cloud (Agentforce Health), the healthcare domain layer built on core Salesforce: standard objects, configurable UI components, and integration templates for healthcare data. The rebrand to "Agentforce Health" is branding level; the underlying objects, APIs, and docs still say Health Cloud.
Agentforce for Health, a separate library of prebuilt AI agent skills and actions for provider, payer, public health, and life sciences use cases. Not another name for Health Cloud.
Data Cloud / Data 360, a related but separate Salesforce product for data ingestion and unification, renamed to Data 360; increasingly the landing zone for EHR data before it reaches Health Cloud objects.
Life Sciences Cloud, a separate Salesforce product for pharma, biotech, and medtech (patient services, clinical trials, HCP engagement), distinct from and not an edition of Health Cloud.
Managed package (HealthCloudGA ), the original installed package delivery mechanism for early Health Cloud features; superseded by standard objects on the core platform, but not confirmed deprecated or given an end of life date.
Domain layer, a set of vocabulary, objects, and pre built structure for a specific business domain (here, healthcare), built on top of a generic platform rather than being a standalone application.
Data model, in this guide's usage, a named grouping of related standard objects covering one area of healthcare functionality (e.g., the Clinical Data Model, the Care Program Management model).

Going deeper.
Open the current Health Cloud developer documentation and note, on the page itself, every place the title says "Agentforce Health" versus every place the URL, object names, or body text still say "Health Cloud." Seeing the inconsistency directly is more convincing than being told about it.
If you have access to an existing Health Cloud org (or screenshots/descriptions of one), look for the HealthCloudGA namespace prefix on any object or field, and check whether patient care plans are represented via a Case record or a purpose built CarePlan object. That single check tells you a lot about how old the implementation's foundations are.
Compare, in your own words, what "Agentforce for Health" (an agent skills library) versus "Agentforce Health" (the rebranded product) would each actually do if you clicked into them, this is the distinction most likely to trip you up later, so it's worth making sure it's solid before moving to Lesson 2.


Part 6. Person Accounts And Identity.

Identity: Patients Are Person Accounts.
The identity layer, Person Accounts for patients, business accounts for payers/facilities/provider orgs, Contacts for organisational roles, plus Identifier, PersonName, PersonLanguage.

Tier: Novice
Lesson handle:

Intuition.

Think about how a hospital actually knows who you are. The registration desk doesn't have one ID for you, it has a medical record number that's local to that hospital, plus your insurance card has a completely different member ID from your payer, and if you've ever been treated somewhere else, that place has its own number too. None of these numbers is "the" number. You are the same person across all of them, but the systems that touch you each mint their own local handle and stitch it to you.

Now widen the lens. The hospital itself isn't a person, and neither is your insurance company, but both need a record in the CRM too, someone has to hold the contract, route the claim, own the network relationship. And the people who work at those organizations, the billing coordinator at the payer, the referral admin at the clinic across town, are people, but they're not patients. They're staff who happen to belong to an organization.

Salesforce's standard object model, Account for organizations, Contact for people who belong to those organizations, was built for exactly the second case: a business and the humans who work there. It was never built for the first case: a human who is the customer in their own right, not an employee of anything. That mismatch is old news in Salesforce generally (it's why Person Accounts exist as a platform feature at all, a nonprofit needs to track individual donors, a retailer needs to track individual shoppers). Health Cloud didn't invent Person Accounts. It picked them as the mandatory answer to "how do we represent a patient," and then built a small constellation of satellite objects around that choice to carry the parts of a person's identity that a single record can't hold cleanly, the many numbers problem, the many names problem, and the language matters problem.

What's actually happening.

The core assignment. In Health Cloud:
Patients are Person Accounts. A Person Account is a platform feature that fuses an Account and a Contact into what behaves, for most purposes, like a single record, it has Account shaped fields (billing address, record type) and Contact shaped fields (birthdate, personal email) on the same row. It exists specifically so a human can be a first class customer record without being tucked inside an organization.
Business accounts represent organizations, a payer, a hospital system, a provider group, an employer sponsoring a wellness program. These are ordinary Accounts.
Providers and non clinical staff may be either Person Accounts or Contacts, depending on the relationship being modeled. A physician who is an independent, directly contracted entity in her own right might be a Person Account. A billing analyst who works for a payer, and whose entire relevance to your org is "employee of that payer," is more naturally a Contact under the payer's business Account, the classic org and its people pattern that Contact was always for.

The decision isn't "clinical people get one treatment, everyone else gets another." It's "does this person's identity stand alone, or is it defined by the organization they belong to?" Patients almost always stand alone, they're not "an employee of the hospital that treats them." A referral coordinator almost always doesn't, their whole reason for being in your org is that they work at Org X.

Why Person Accounts have to be turned on. Person Accounts are not on by default in a Salesforce org, and Health Cloud documentation is explicit that there is a Setup step, "Turn on Person Accounts in Health Cloud", that an admin performs before the patient model works at all. This isn't a checkbox you flip and forget. Enabling Person Accounts changes how Account fundamentally behaves in the org: record types, page layouts, and downstream configuration all key off it. Salesforce doesn't offer a clean, supported path back to "Person Accounts were never on" once real data and configuration exist on top of that decision. Treat enabling Person Accounts as effectively one way, it's an org shaping decision, not a feature flag. This lesson deliberately does not walk through the exact click path or claim anything about reversibility beyond that caution, because the specifics of Person Account mechanics, record types, sharing behavior, the trigger context quirks, reporting implications, are core platform behavior, not something Health Cloud reinvents. Chase those details in when you need to actually administer or code against them.

Why identity needs satellite objects, not more fields on the Account. Here's the part that trips up anyone coming from a simpler CRM mental model: it's tempting to think "the patient is a Person Account, so I just need a MRN c text field on it and I'm done." That works for exactly as long as a patient is only ever seen at one facility, under one identifier scheme, with one language, and one name. In real healthcare data, none of those things is true, so Health Cloud gives each of them its own object.
Identifier. A patient doesn't have one ID, they accumulate a small pile of them over a lifetime. A medical record number is scoped to the facility that issued it, and two different facilities will assign two different MRNs to the same human. A payer's member ID is scoped to that payer and changes if the patient switches plans. A national identifier, a driver's license used for verification, a lab system's specimen linked ID, each of these is real, each of them identifies the same patient, and none of them is globally unique or permanent enough to be "the" primary key. Identifier exists to hold this whole set as separate rows, each tagged with which system issued it, so the patient record can carry ten identifiers without needing ten custom fields, and without ever pretending one of them is authoritative for everything.
PersonName. Names are not a fixed string. People have a legal name, a name they go by, a maiden name that shows up in old records, a name in a different script for a different language record system, and names change: through marriage, through gender transition, through simple correction of a hospital's data entry error. If "name" were a single field on the Account, every change would overwrite history that a clinician or a compliance reviewer might later need to reconstruct ("what name was on file when this order was placed?"). PersonName models name as a set of typed, potentially time bound entries rather than one mutable string.
PersonLanguage. In most CRM domains, what language someone prefers to read your marketing email in is a nice to have. In healthcare, language is a care delivery fact with real consequences, it determines whether an interpreter needs to be scheduled for an appointment, whether consent forms and discharge instructions are legible to the patient, whether a call center routes the case to a bilingual agent. A person can also have more than one relevant language (a preferred spoken language that differs from a preferred written one, for instance). PersonLanguage gives this its own object so it's modeled as clinically relevant structured data, not an afterthought field.
HealthcareFacility. This is the anchor that many Identifier rows point back to, it represents a physical or organizational site (a hospital, a clinic, a lab) that can issue its own identifiers and host encounters. It's the object that makes "this MRN was issued by that specific facility" a real, queryable relationship instead of a string you have to parse.

Put together, the pattern is: the Person Account is the stable hub, and everything that's plural, typed, or historical about a person's identity lives in a satellite object pointing at that hub. That's a repeating shape you'll see again once you get to the Clinical Data Model in L03, clinical facts also refuse to fit as single fields on a parent record, for the same underlying reason: real world clinical data is inherently multi valued and time stamped, not a snapshot.

Here's that shape as a data model. Notice how much hangs off the Person Account as separate, pluralizable rows rather than fields:

And here's the decision itself as a flow, the question to ask before you create any record for a human in the org:

The workflow (copy this).

When you're handed a "how do we model this person" question in a Health Cloud org, run it through this sequence:
Ask what this human's relationship to the org actually is. Are they receiving care or coverage in their own right (patient, subscriber), or are they relevant only because of who employs them (staff at a payer, admin at a provider group)?
If they stand alone becomes Person Account. This is the patient case, and often the independent provider case too.
If they're defined by their employer becomes Contact under a business Account. This is the "org and its people" case Salesforce Account/Contact was originally built for, and it still applies inside Health Cloud for exactly this kind of relationship.
If the record represents the organization itself, not a person becomes business Account. Payer, hospital system, provider group, facility parent org.
Before any patient data goes in, confirm Person Accounts is turned on for the org, and treat that toggle as a one time, org shaping decision, not something to flip experimentally in a org that already has real data.
When you hit a fact about the person that's plural, typed, or time bound, an ID, a name, a language, reach for the matching satellite object. Don't reach for a new field on the Account. If you find yourself about to type, stop and check whether Identifier, PersonName, or PersonLanguage already models exactly that shape.
When the fact is about a location that issues its own identifiers or hosts encounters, that's HealthcareFacility, not a text field describing a place.

Produce the artifact.

Sketch (on paper or in a scratch doc, doesn't need to be committed anywhere) the identity model for a single hypothetical patient scenario: a patient who has been seen at two different facilities under your org's umbrella, is covered by one payer, and prefers a language other than English for written materials. For each row below, decide which object holds it and why:
The patient's legal name and the nickname the front desk actually calls them
The MRN issued by Facility A
The MRN issued by Facility B
The payer's member ID
The patient's preferred spoken language
The patient's preferred written language (if different)
Facility A itself, as a record
The billing coordinator at the payer who handles this patient's claims

If you can place all eight without inventing a custom field, you've internalized the pattern. If you catch yourself wanting a MRN c field on the Account for "the" MRN, that's the practical rule this lesson is trying to land, go back and re read the Identifier paragraph above.

Pitfalls.
Adding an MRN c text field on the Account. This is the single most common shortcut, and it breaks the moment the patient has been seen at a second facility, because now you need a second field, then a third, and you've reinvented Identifier badly and without an issuing facility relationship.
Treating Person Account name as a plain string and overwriting it on correction or change. That destroys the history PersonName is there to preserve. If a compliance or clinical question ever needs "what name was on file on this date," a single mutable field can't answer it.
Modeling every staff member as a Person Account "to be safe." A billing coordinator who works for a payer is exactly the case Contact under Account was designed for. Making everyone a Person Account doesn't add safety, it adds noise and makes the org harder to reason about, since Person Account and Contact carry different platform behavior (see for what that behavior actually is).
Flipping on Person Accounts in a sandbox "just to try it" without treating it as a real decision. Because it's effectively one way and shapes downstream configuration, experimenting with it as if it were reversible sets up a false sense of safety.
Assuming language preference is a marketing nicety and skipping PersonLanguage. In a clinical context this is a care delivery fact, not a personalization detail, treat it with the same seriousness as an identifier.
Confusing a business Account (the organization) with the Contacts who work there. The payer's contract, network status, and organizational attributes belong on the business Account; a specific person's day to day relevance belongs on their Contact record underneath it. Don't push organizational facts onto an individual's record or vice versa.

Terms used.
Person Account, a platform feature that fuses an Account and a Contact into one record, used to represent a human who is a customer/patient in their own right rather than an employee of an organization. Mechanics (record types, sharing, triggers, reporting) belong to core platform knowledge, not to Health Cloud specifically.
Business Account, an ordinary Account representing an organization: a payer, a facility, a provider group, an employer.
Contact, the standard object for a person defined by their relationship to a business Account, the classic "org and its people" pattern.
Identifier, the object that holds the set of external IDs (MRNs, payer member IDs, and similar) associated with a person, each tagged to the system or facility that issued it, since no single identifier is globally authoritative.
PersonName, the object that models a person's name(s) as typed, potentially time bound entries rather than a single overwritable string, so history and variants (legal, preferred, prior) are preserved.
PersonLanguage, the object that models a person's language preference(s) as structured, care relevant data rather than a general purpose CRM field.
HealthcareFacility, the object representing a physical or organizational site that can issue its own identifiers and host encounters; the anchor that Identifier rows commonly point back to.

Going deeper.
The platform mechanics behind Person Accounts, how the Account/Contact fusion actually behaves under record types, sharing rules, trigger context, and reporting, are covered properly in././salesforce platform development/lessons/L02 schema is the application.md.
The same "satellite object, not a flat field" pattern shows up again, more elaborately, once clinical facts enter the picture: see./L03 clinical data model fhir.md.
How a patient's Person Account becomes the anchor for program participation is covered in./L04 care programs and enrolment.md.


Part 7. Clinical Data Model Fhir.

Lesson 3, The Clinical Data Model and Its FHIR Alignment.
A prescription is not a pill, and Health Cloud makes you say so out loud: the Clinical Data Model is built to align with FHIR v4.0 (R4) and switched on through a dedicated Setup toggle, and its terminology forces you to represent clinical facts with the same granularity clinicians and interoperability standards already use.

Tier: Novice Lesson handle: A one page worksheet that places a short clinical scenario onto the correct four medication objects, names which object each clinical fact belongs on, and diagrams the projection boundary between the EHR and Salesforce.

Intuition.

Think about how a general contractor talks about a house versus how a structural engineer talks about the same house. The contractor says "we're doing the kitchen." That single sentence covers demolition, framing, plumbing rough in, electrical, drywall, and finish carpentry, six different trades, six different permits, six different inspection sign offs, all flattened into one conversational unit because "the kitchen" is a useful unit of thought for someone planning a renovation.

The structural engineer cannot talk that way. If an inspector asks "is the load bearing wall between the kitchen and the dining room supported," the engineer cannot answer with "the kitchen's done." The engineer has to say which beam, which span, which load calculation, signed by whom, on which date. The vocabulary is more granular not because engineers are pedantic, but because the questions asked of that vocabulary are different: liability questions, safety questions, questions that get asked by a third party years later who was not in the room when the work happened.

CRM vocabulary is contractor vocabulary. A CRM person, describing a patient's medication, will happily say "the patient is on metformin." That is a perfectly good sentence for a call center agent scheduling a refill reminder. But it collapses four genuinely different facts into one: somebody intended metformin to be prescribed, somebody filled that prescription at a pharmacy, somebody actually gave or the patient actually took a dose, and the patient reports, in their own words, that they take metformin at breakfast. Those four facts have different owners, different timestamps, different levels of certainty, and, this is the part that matters for a system of record, they can disagree with each other. A doctor can prescribe a drug the pharmacy never fills. A patient can report taking a drug that was never formally prescribed in this system at all, because they got it from a different doctor before you ever met them.

FHIR is the structural engineer's vocabulary for healthcare data, arrived at over years of standards work across the entire industry, precisely so that "which fact is this, exactly" has an unambiguous answer that a hospital system, an insurer, and a CRM can all agree on when they hand data to each other. The Clinical Data Model is Health Cloud's adoption of that vocabulary inside Salesforce. Learning it is less like learning a new set of object names and more like learning to stop saying "the kitchen" and start saying which beam.

What's actually happening.

The alignment, and the toggle.

The Clinical Data Model is built to align with FHIR v4.0, known as FHIR R4, and it supports HL7 v2.3 message types as well. FHIR (Fast Healthcare Interoperability Resources) is the dominant modern standard for representing clinical information, patients, conditions, medications, observations, as discrete, addressable resources with a defined shape. HL7 v2 is an older, message oriented standard still widely used for real time clinical messaging (admit/discharge/transfer feeds, lab result deliveries) between hospital systems. Health Cloud's clinical objects are shaped so that data arriving in either format has a natural home.

This alignment is not automatic in every Health Cloud org. There is a Setup toggle named "FHIR Aligned Clinical Data Model" that turns it on. That is the extent of what can be said with confidence here, the click path, the prerequisites for flipping it, and whether the choice is reversible once made are not confirmed, and you should not treat any specific sequence of steps as known. What you should take away as an engineer is the shape of the decision: this is not a passive schema that exists the moment you provision an org, it is something an admin deliberately activates, and deliberate activation is the kind of thing that belongs in a design review and a change ticket, not something quietly discovered three sprints into a project when someone's list view comes up empty.

The core objects, and what each one actually represents.

Here is the confirmed object set, organized around the shape of a real clinical encounter rather than alphabetically, because the alphabetical order hides the story.

ClinicalEncounter is the anchor. It represents a bounded interaction between a patient and the care system, a visit, an admission, a telehealth session. Almost everything else in the clinical picture either happened during an encounter or is about something that was first noted during one.

HealthCondition represents a diagnosis or clinical condition attributed to the patient, "type 2 diabetes," "hypertension." Notice this is a condition, not a symptom and not a single lab value. It is the clinician's conclusion, and conclusions have their own lifecycle: onset, resolution, recurrence.

ClinicalServiceRequest represents an order for something to be done, a lab test to run, an imaging study to perform, a referral to another provider. This is a request for a service, distinct from a request for a medication, which gets its own object family below.

DiagnosticSummary and CareObservation hold the results side of the ledger. A CareObservation is a discrete measured or reported fact, a blood pressure reading, a lab value, a symptom the patient reports. DiagnosticSummary sits at a higher level, summarizing the outcome of a diagnostic process. The distinction mirrors the real workflow: individual observations get collected, and then a diagnostic conclusion gets written up from them.

PatientImmunization records a vaccine administered to the patient, its own object because immunization has its own regulatory reporting requirements, its own schedule logic, and its own standard code sets, distinct from ordinary medication administration.

AllergyIntolerance records a documented allergy or intolerance. This one deserves a beat of respect: an allergy record is one of the few clinical facts that, if wrong or missing, can directly injure a patient within minutes. It is a small object with an outsized responsibility.

CarePerformer and HealthcareFacility are the "who and where" objects. CarePerformer represents the clinician or care team member responsible for or involved in a clinical act. HealthcareFacility represents the physical location, a hospital, a clinic, a specific department, where care was delivered. Neither of these is exotic; they are the FHIR flavored equivalent of "which employee, which office," except shaped to interoperate with facility and provider identifiers that come from outside Salesforce entirely.

CodeSet and CodeSetBundle are not clinical facts at all, they are the terminology infrastructure that makes every object above meaningful across systems. More on these below, because they are easy to skip past and expensive to skip past.

The four medication objects, MedicationRequest, MedicationStatement, MedicationAdministration, MedicationDispense, get their own section, because they are the single best teaching example in this whole model for why FHIR draws distinctions that CRM instinct wants to collapse.

The worked example: four medication objects, one drug, four different truths.

Picture a single, ordinary clinical event: a patient goes to see their doctor for a check up and comes away being managed for high blood pressure with a common medication, call it drug X. A CRM minded engineer, asked to model this, reaches for one table: Medications, with a patient id, a drug name, a dosage, and a status field that gets updated in place as things happen. That one table cannot honestly represent what actually occurs, because what actually occurs is four separate facts, generated by four separate parties, at four separate times, any of which can happen without the others:

MedicationRequest is created the moment the doctor decides to prescribe drug X. This is the order, an instruction, not an event that happened to the patient's body. It exists the instant the doctor clicks "prescribe," before the patient has left the building, before any pharmacy has seen it. If the patient never fills the prescription, the MedicationRequest still exists and is still true, it accurately records that a request was made. Deleting or hiding it because the patient didn't fill it would erase the doctor's decision, which is exactly the kind of decision a malpractice review or a quality of care audit needs to see.

MedicationDispense is created when the pharmacy actually hands the patient a bottle of pills. This is a fulfillment event owned by the pharmacy, not the prescriber. It can happen days after the request, at a pharmacy the prescribing doctor has no visibility into, and it can partially fulfill the request, thirty days of a ninety day prescription, say, because that's what insurance authorized this cycle. MedicationDispense answers "did the patient get the physical medication," which is a different question from "did the doctor want them to have it."

MedicationAdministration is created when someone documents that a specific dose was actually given, most relevant in a clinical setting like a hospital or infusion center where a nurse administers medication directly and charts it, dose by dose, time by time. In an outpatient setting where the patient self administers at home, this event often does not get documented in the clinical system at all, which is itself informative: the absence of MedicationAdministration records for a home medication is normal, not a data quality bug.

MedicationStatement is created from the patient's own report, "I've been taking drug X every morning with breakfast for the last six months." This is self reported and can originate entirely outside this care episode: a new doctor doing an intake interview records what the patient says they take, including drugs prescribed by other doctors the system has no MedicationRequest for at all. MedicationStatement is deliberately lower certainty than the other three, it is what the patient believes is true about their own regimen, which is valuable precisely because it can catch cases where the "official" record and lived reality have drifted apart.

Four objects, one drug, and at any given moment they can tell four different, all individually true, stories: the doctor requested a 90 day supply (MedicationRequest), the pharmacy has so far dispensed 30 days of it (MedicationDispense), a nurse charted two doses during a hospital stay in the middle of that period (MedicationAdministration), and the patient, when asked, reports taking it "usually" (MedicationStatement). A single table CRM model has no way to hold all four of those without one of them silently overwriting another, or without inventing ad hoc status flags that nobody outside the original developer will ever fully understand. The FHIR aligned model refuses to collapse them, because clinically, they are not the same fact, and conflating them is exactly the kind of error that produces a wrong medication list at the moment it matters most.

The lifecycle across these four is not strictly linear, a MedicationStatement can exist with no corresponding MedicationRequest at all, and a MedicationRequest can exist and be discontinued with no MedicationDispense ever created. Treat the diagram below as the common path through a system that in practice branches constantly.

Why terminology is not decoration: CodeSet and CodeSetBundle.

It is tempting to treat CodeSet and CodeSetBundle as a minor, technical footnote, "some kind of picklist infrastructure", and move on to the objects that feel like they hold the real clinical content. That instinct is backwards, and it is worth spending a paragraph on why.

A HealthCondition record that stores the free text string "diabetes" is nearly useless the moment it needs to interoperate with anything outside the one screen a human is looking at. Is it type 1 or type 2? Gestational? In remission? A downstream system, a quality reporting program, an insurer's eligibility engine, a public health surveillance feed, cannot safely act on a free text string. What it needs is a coded value from a recognized terminology: an ICD 10 code, a SNOMED CT concept, an RxNorm identifier for a drug. CodeSet is the object family that holds these standard coded terms, and CodeSetBundle groups related codes together, the kind of grouping you'd want when a single clinical concept has equivalent representations across multiple terminology systems, or when a workflow needs a curated subset of a much larger code system.

This matters for a very concrete reason: the terminology is what makes the record portable. A HealthCondition coded correctly against a recognized standard can be understood, unambiguously, by a system that has never seen your org before, an insurer's claims engine, a public health registry, a specialist's EHR on the other side of an integration. A HealthCondition with a free text description can only be understood by a human reading that specific screen. In a domain where records routinely need to leave the org they were created in, for claims, for care coordination, for regulatory reporting, terminology is not a nice to have field. It is the mechanism that determines whether the record can do its job at all once it leaves your screen.

The 360 view of a patient, assembled.

Putting the objects together, a single patient's clinical picture in Salesforce looks roughly like this, one Person Account at the center, with encounters as the hub connecting conditions, observations, medication objects, and immunizations, all optionally coded against standard terminology.

The projection principle.

Here is the idea to hold onto after every object name has blurred together: none of this data originates in Salesforce. The intended source of the Clinical Data Model is an EHR (electronic health record), the hospital's or clinic's actual clinical system of record, arriving via integration middleware. Salesforce is not where the doctor charts the encounter. Salesforce is where a shaped, timed copy of that charting lands, for the purposes Salesforce is good at: giving a care coordinator or a call center agent a usable picture, powering outreach workflows, feeding a patient facing portal.

Treat every clinical object as a projection, not a source of truth, and two engineering habits follow immediately. First, every clinical record needs provenance, some way of knowing which system it came from and, ideally, an identifier that lets you trace it back to the original EHR record, because "I have a HealthCondition record" is a much weaker claim than "I have a HealthCondition record that traces to encounter 48213 in the hospital's EHR, ingested at 3:14 AM today." Second, every clinical record needs a notion of freshness, some way of knowing how stale it might be, because a projection that silently falls out of sync with its source is worse than no projection at all: it looks authoritative on screen while quietly being wrong. A blood pressure reading from six months ago displayed with the same visual weight as one from this morning is a UX bug with clinical consequences.

This is the single most important habit shift this lesson is trying to produce: when you look at a MedicationRequest record in Salesforce, the correct question is never just "what does this say," it is "what does this say, as of when, according to which system, and how do I know if it's still true." A projection that forgets it is a projection eventually gets treated as ground truth by someone downstream who had no way of knowing otherwise.

The workflow (copy this).

Use this sequence any time you are handed a clinical requirement, "show the patient's current medications," "flag patients with an active diagnosis of X," "surface today's vitals", and need to figure out which object actually holds the fact.
Ask which party generated the fact. A prescriber's decision, a pharmacy's fulfillment, a clinician's charted dose, or the patient's own report? This single question resolves most of the medication object confusion immediately, if the answer is "the patient told us," you are looking for MedicationStatement, full stop, regardless of what the requirement's author called it.
Ask whether the fact is an order, an event, or a conclusion. Orders (ClinicalServiceRequest, MedicationRequest) represent intent. Events (CareObservation, MedicationAdministration, MedicationDispense, PatientImmunization) represent something that actually happened. Conclusions (HealthCondition, DiagnosticSummary) represent a clinical judgment reached from evidence. A requirement phrased loosely, "track the patient's diagnoses", almost always means the conclusion object, HealthCondition, not an event object.
Check whether the fact needs to travel outside the org. If a downstream system (payer, registry, another provider) will ever need to consume this fact, it needs a CodeSet reference, not just a label field. If it only ever needs to be read by a human on one screen inside this org, coding is still good practice but the cost of skipping it is lower.
Trace the fact back to its encounter, if it has one. Most clinical facts are not free floating, they belong to a ClinicalEncounter. If your requirement can't answer "which visit did this come from," that's worth raising before you build anything, because it usually means the source system's context got lost somewhere in the integration.
Ask "how do I know this is current." For any clinical object you're about to surface in a UI, identify what tells you the data's age and source. If nothing does, flag it, this is a gap that will eventually produce a wrong answer shown with full confidence.
Do not assume the toggle is on, or reversible. If a requirement depends on the FHIR aligned Clinical Data Model being active, confirm with whoever owns the org's Setup configuration rather than assuming. This is an org level decision, not a per feature one.

Produce the artifact.

The deliverable for this lesson is a one page worksheet: a short clinical scenario, mapped onto the correct objects, with the projection boundary explicitly drawn.

Fill this out for a scenario from a system you're working on, or invent a plausible one if you don't have one yet. The value is in forcing yourself to name the object for each fact and defend the choice in one sentence, if you can't defend it, you probably haven't actually distinguished the facts yet.

Pitfalls.

Pitfall 1: Collapsing the four medication objects into "the patient's medication list."
The single most common mistake, and the one this lesson spent the most time on. A UI that shows "current medications" without distinguishing requested, dispensed, administered, and self reported will eventually show something false with full confidence, a drug the doctor discontinued last month but the patient still reports taking, displayed as if it's the current active regimen.
The tell: a single medications table or list view with one status field that gets overwritten as things change.
Fix: keep the four objects distinct in the data model and make an explicit UI decision about which one (or which combination) answers the specific question a screen is asking, "what's prescribed" and "what's the patient actually taking" are different screens with different answers.

Pitfall 2: Treating a Salesforce clinical record as authoritative.
It is easy to forget, three integrations and one migration later, that the HealthCondition record on screen is a copy. Once someone builds a workflow that writes back to it as if it were the source of truth, you have created two systems that can silently diverge with no reconciliation process.
The tell: a Salesforce user or automation editing a clinical object's core clinical fields directly, with no corresponding update flowing back to the EHR.
Fix: be explicit in design about which fields are EHR owned (read only projections) versus which are Salesforce native additions (notes, outreach status) that are genuinely owned here.

Pitfall 3: Storing diagnoses, conditions, or drugs as free text instead of coded values.
Free text is fast to build and feels fine in a demo. It becomes a liability the first time the record needs to leave the org or be aggregated for a report.
The tell: a picklist or text field for "condition" or "medication" that was populated by whoever built the form, not sourced from a recognized terminology.
Fix: route clinical values through CodeSet / CodeSetBundle wherever the fact might ever need to be understood outside this one screen, which, for most clinical data, is nearly always eventually.

Pitfall 4: Assuming the FHIR aligned model is already active.
Because the toggle exists at the Setup level and its enablement details aren't fully documented here, it's tempting to just assume every Health Cloud org has it on. Building against objects or field expectations that depend on the toggle, without confirming it, risks a nasty surprise mid project.
The tell: a data model design doc that references the Clinical Data Model objects with no line acknowledging that the toggle's state needs to be confirmed with the org's admin.
Fix: treat "is the FHIR aligned Clinical Data Model on in this org" as a discovery question to answer explicitly and early, the same way you'd confirm which edition or which integration middleware is in play.

Pitfall 5: Confusing an event object with a conclusion object.
CareObservation (a discrete measured fact) and DiagnosticSummary (a conclusion drawn from evidence) get blurred together because both feel like "results." But a single observation is not the same thing as the diagnostic story built from a series of them.
The tell: a requirement that says "show the diagnostic result" and gets implemented against raw observation records with no summarization step.
Fix: ask whether the requirement wants the raw measured data points or the clinical conclusion drawn from them, and pick the object that matches.

Pitfall 6: Ignoring provenance and freshness because "the data's already there."
Once a clinical record exists in Salesforce, it's easy to treat its mere presence as sufficient, the hard part (getting it there) is done, so why worry further. This ignores that the record's usefulness depends entirely on trusting its age and origin.
The tell: a patient facing or care team facing screen displaying a clinical value with no indication of when it was last updated or where it came from.
Fix: design provenance and freshness display in from the start for any clinical projection, even a simple "last updated" timestamp and source label materially changes how a clinician or coordinator should trust what they're looking at.

Terms used.
FHIR (Fast Healthcare Interoperability Resources), the modern standard for representing clinical data as discrete, addressable resources with defined shapes, designed to let different healthcare systems exchange data with a shared, unambiguous vocabulary. The Clinical Data Model is built to align with FHIR v4.0, known as FHIR R4.
HL7 v2, an older, message oriented clinical data standard, still widely used for real time messaging between hospital systems (e.g., admit/discharge/transfer feeds). The Clinical Data Model supports HL7 v2.3 message types alongside its FHIR alignment.
ClinicalEncounter, the anchor object representing a bounded patient interaction (a visit, admission, or telehealth session) that most other clinical objects attach to.
HealthCondition, a diagnosed or clinical condition attributed to the patient; a clinical conclusion with its own onset/resolution lifecycle, not a single symptom or lab value.
ClinicalServiceRequest, an order for a non medication clinical service: a lab test, an imaging study, a referral.
MedicationRequest, the prescriber's order/intent for a medication; exists the moment the prescribing decision is made, independent of whether it's ever filled.
MedicationDispense, the pharmacy's fulfillment event; records that physical medication was handed to the patient, potentially partially and potentially with a delay from the request.
MedicationAdministration, a charted record that a specific dose was actually given, typically in settings where a clinician administers and documents dose by dose (e.g., hospital, infusion center).
MedicationStatement, the patient's self report of what they take; lower certainty by nature, and can exist independent of any MedicationRequest in this system.
DiagnosticSummary, a higher level summary of a diagnostic process's outcome, distinct from the individual data points that fed it.
CareObservation, a discrete measured or reported clinical fact (a vital sign, a lab value, a patient reported symptom).
PatientImmunization, a recorded vaccine administration, kept distinct from ordinary medication administration due to its own regulatory and scheduling requirements.
AllergyIntolerance, a documented patient allergy or intolerance; a small object whose accuracy carries outsized clinical safety weight.
CarePerformer, the clinician or care team member responsible for or involved in a clinical act.
HealthcareFacility, the physical location (hospital, clinic, department) where care was delivered.
CodeSet / CodeSetBundle, the terminology infrastructure: standard coded terms (e.g., from recognized clinical terminologies) and curated groupings of related codes, which make clinical objects portable and interoperable outside the org rather than legible only on one screen.
Projection, the framing that Salesforce clinical objects are a shaped, timed copy of data whose system of record is an EHR reached via integration middleware, not the clinical source of truth itself; every projected record needs provenance (where it came from) and freshness (how current it is) designed in.
FHIR Aligned Clinical Data Model (Setup toggle), the named Setup control that activates FHIR aligned clinical objects in a Health Cloud org. Its click path, prerequisites, and reversibility are not addressed here; confirm its state with the org's admin before building against it.

Going deeper.

Read: Salesforce's own developer documentation for the Clinical Data Model is the primary reference for exact object relationships and field level detail as your org's version evolves, treat it as the authority over any secondary summary, including this lesson, once you're doing hands on configuration. Alongside it, spending an hour with the plain language FHIR R4 resource descriptions for MedicationRequest, MedicationDispense, MedicationAdministration, and MedicationStatement on the standard's own reference site will make the four object distinction feel less like Salesforce arbitrariness and more like industry wide consensus, because it is.

Practice: Take a clinical scenario you've heard described casually, even a personal one, like "I take my blood pressure medication every morning but I ran out last week", and force yourself to name which of the four medication objects each clause maps to. "I take it every morning" is a MedicationStatement. "I ran out" implies a MedicationDispense happened in the past and the supply is now exhausted, which is itself informative: the absence of a recent dispense record is a fact, not a gap.

Reflect: Pick one clinical field you've seen displayed in a UI, real or hypothetical, and ask: if I could not see any timestamp or source label next to this value, would I still trust it enough to act on it? If the honest answer is no, that field is a candidate for the provenance and freshness treatment described in this lesson's closing section, and probably needs a design conversation before it needs more code.

Bridge to Lesson 4: This lesson stayed inside a single encounter's worth of clinical facts, one patient, one diagnosis, one prescription, traced carefully object by object. But Health Cloud's clinical picture is only half the story; the other half is not about what happened clinically at all, but about which structured program a patient or member is enrolled in, a wellness program, a financial assistance program, a disease management track, and how that enrolment is tracked, eligibility checked, and reported on over time. Lesson 4 turns from the clinical vocabulary you just learned to the care program vocabulary that sits alongside it, with its own objects and its own logic for who's enrolled in what.


Part 8. Care Programs And Enrolment.

L04, Care Programs and Enrolment.
The junction, not the patient, holds the truth: everything about this program stay of this person hangs off the enrolment record, because the same patient can be enrolled in five programs at once, and each one needs its own story.

Tier: Intermediate Lesson handle: Model a diabetes management program from candidate sourcing through eligibility, enrolment, team assignment, and goal tracking, and be able to say, for every fact you store, which object it hangs off and why it isn't the Person Account.

Intuition.

Think about a gym that also happens to run a corporate wellness plan, a physical therapy referral track, and a smoking cessation course. All three programs share the same building, the same front desk, and, crucially, some of the same members. A member enrolled in the wellness plan and also referred to physical therapy is one person, but they have two entirely separate folders at the front desk. The wellness folder tracks their weigh ins and their employer's subsidy tier. The PT folder tracks their referring physician, their session count, and their discharge criteria. If the front desk clerk filed all of that under one folder, "this member", the PT intake information would get mixed up with the wellness program's employer subsidy data, and neither folder would make sense on its own.

Care Program Management in Health Cloud is built exactly this way. CareProgram is the offering, the wellness plan, the PT track, the cessation course. It is not tied to one patient; it is a template of activities an employer, insurer, or health system makes available to a population. CareProgramEnrollee is the individual folder, one per person, per program, per enrolment. That is the load bearing idea of this lesson: the enrollee record, not the Person Account, is where program scoped facts live. Ask "which program is this weigh in for?" and the answer has to come from which enrollee record it's attached to, not from the patient record, because the patient record doesn't know which program you mean.

This is also the most CRM shaped corner of Health Cloud. If you've worked in Sales Cloud or Service Cloud, CareProgramEnrollee will feel like an Opportunity or a Case, a stateful record that a person moves through a lifecycle, gets assigned a team, accrues activity against, and eventually closes out. The vocabulary is clinical (enrolment, care team, goals), but the shape underneath, junction object, eligibility screening, team assignment, lifecycle stages, is standard CRM engineering. This is deliberate: much of what a care program actually needs to do (track who's in, who's serving them, whether they're hitting milestones, whether they should graduate or drop out) is a relationship management problem wearing a clinical coat.

What's actually happening.

CareProgram: the offering, not the participant.

CareProgram represents a defined set of activities, therapy, financial assistance, education, wellness/fitness, offered to participants by an employer or insurer. It's the catalog entry: "12 Week Diabetes Management Program," "Smoking Cessation Track," "New Parent Financial Assistance." A given CareProgram exists once, independent of who's in it. It defines what the program is, not who's currently doing it.

Programs are commonly organized with a CareProgramPlanTemplate, a reusable shape for the plan of care participants follow inside the program (what phases, what checkpoints), so that every enrollee in "12 Week Diabetes Management" starts from the same structured plan rather than a blank page. Programs can also carry a CareProgramCampaign association, which is the visible seam into standard Salesforce Campaigns: a program can be the thing a marketing or outreach campaign is driving people toward.

CareProgramEnrollee: the junction that carries the truth.

CareProgramEnrollee is the object that represents one participant enrolled in one program. It is the junction, conceptually similar to how an OpportunityContactRole or a course enrolment record ties a person to a specific instance of a thing, except here the enrolment record itself is central enough to be a genuine hub, not a thin join table.

Why does this matter enough to be the headline of the lesson? Because the alternative, attaching program scoped facts directly to the Person Account, breaks the moment a patient is in more than one program, which in a real deployment is the common case, not the edge case. If a member's weight, engagement score, or assigned care team is a field on their Person Account, then being enrolled in both the wellness plan and the PT referral track means those two programs are silently sharing state. The wellness team sees PT engagement data they have no business seeing (and depending on the program, may not be authorized to see); the PT clinicians see gym check in data that's irrelevant to discharge criteria. Worse, when the wellness enrolment ends but the PT enrolment continues, you don't have a clean way to say "this fact stopped being true when this program ended" if the fact was never scoped to the program in the first place.

So the design discipline is: if a fact only makes sense in the context of one specific enrolment, it hangs off CareProgramEnrollee (or an object that itself hangs off the enrollee), not off the Person Account. The Person Account stays the durable identity, name, demographics, contact info, that's true regardless of which programs the person happens to be in this year. Program scoped state lives downstream of the enrollee record.

The objects that hang off the enrollee.

A handful of confirmed objects extend what a CareProgramEnrollee looks like in practice:
CareProgramEnrollmentCard, a summarized, presentable view of the enrollment, the kind of thing a care coordinator glances at to get the current status of a participant without opening every related record.
CareProgramEnrolleeProduct, links an enrollee to the specific CareProgramProduct(s) they're receiving. A program might offer several products (a device, a service tier, an educational module), and an individual enrollee's product assignment is enrollee scoped, not program wide.
CareProgramGoal, the goals set for this participant, in this program (lose weight, complete X sessions, hit an A1C target). Goals are a natural candidate for looking like they belong to the patient generally, but they don't, the smoking cessation program's goals and the PT program's goals are different objects with different owners and different completion criteria, even for the same person.
CareProgramTeamMember, who is actively serving this particular enrollee in this particular program. A patient's PT team and their wellness coaching team are different rosters, assigned independently.

Two more objects sit at the program level rather than the enrollee level, because they describe the program's rules rather than any one participant's state:
CareProgramProvider, providers associated with delivering the program (a clinic, a specific practitioner network), this is about who can deliver the program, distinct from CareProgramTeamMember, which is about who is actually assigned to a given enrollee.
CareProgramEligibilityRule, paired with EnrollmentEligibilityCriteria, the rules that determine whether a candidate qualifies for the program at all, evaluated before or during the enrolment attempt. This is screening logic: age range, diagnosis code, insurance status, employer group, whatever the program requires, expressed as data the system can evaluate rather than a coordinator's private judgment call.

The CRM seam: where this model reaches into familiar objects.

This is the part of Health Cloud that will feel most immediately legible if you've built on core Salesforce before. Care Program Management doesn't invent a parallel universe of objects for everything adjacent to enrolment, it reaches into the standard CRM objects you already know:
Account / Person Account, the enrollee's durable identity, as established in L02. The enrolment points back to this, but doesn't store program scoped facts on it.
Lead, a program candidate before they're a known patient or member can be sourced as a Lead, the same way a sales prospect is, before conversion.
Campaign, outreach that drives candidates toward a program (a mailer, a community health fair, an employer benefits push) is a standard Campaign, connected to CareProgram via CareProgramCampaign.
Product, the items or service tiers a program offers (CareProgramProduct) are modeled against the standard Product object, the same infrastructure Sales Cloud uses for a price book.
Survey Invitation, screening questionnaires, satisfaction surveys, and outcome assessments sent to candidates or enrollees ride on the standard Survey/Survey Invitation infrastructure.
Service Appointment, scheduled visits, coaching calls, or check ins for an enrollee use the standard Field Service / Service Appointment object, not a program specific scheduling object.
Task, day to day follow up work (call the candidate back, verify insurance, chase a missing form) is ordinary Task, assigned to a User.
User, care team members who are internal staff are standard Users, same as any other Salesforce user.
Work Type, used to characterize the kind of work a Service Appointment represents (an intake visit vs. a follow up coaching session), same object Field Service uses elsewhere.

The takeaway: Care Program Management is less "a new subsystem" and more "a small number of new junction and rule objects (CareProgramEnrollee, CareProgramEligibilityRule, CareProgramTeamMember, and friends) wired into the CRM objects that already do sourcing, scheduling, and task management." If you already know how Leads convert, how Campaigns attribute, and how Service Appointments schedule, most of the mechanical work here is recognizing where those pieces get invoked, not learning a new paradigm.

Two things this lesson will not tell you, on purpose.

The exact lookup field on CareProgramEnrollee that points at the Person Account was not confirmed in the research behind this guide, the dev guide excerpt describing the object didn't state whether it's a generically named AccountId or a specifically named patient field. Verify this against your own org's schema before writing code or SOQL against it; don't assume a field name from this lesson.

Separately, this lesson deliberately does not enumerate the Integrated Care Management object inventory (things like a care plan template object, goal/intervention/barrier objects at the broader care plan level, distinct from CareProgramGoal). That object family sits adjacent to Care Program Management, addresses a related but distinct problem (the general clinical care plan, as opposed to a specific program's enrolment), and its object list wasn't confirmed here. If your work touches that area, look it up directly rather than assuming it mirrors the objects in this lesson.

The workflow (copy this).

Use this sequence when you're standing up or reasoning about a new care program in Health Cloud.
Define the CareProgram first, as a catalog entry, not a workflow. Name it, describe what it offers, and, if the program follows a standard structured path, attach a CareProgramPlanTemplate. Resist the urge to think about individual participants yet; this step is entirely about what the program is.
Define eligibility before you define enrolment. Write out the CareProgramEligibilityRule(s) and the EnrollmentEligibilityCriteria that back them: what makes someone a candidate versus not. Do this as an explicit, reviewable list, age bands, diagnosis codes, employer group, insurance status, whatever the real program requires, before any candidate touches the system. Screening logic written after candidates start arriving tends to get bent to fit whoever showed up first.
Decide how candidates are sourced, and model that as Lead/Campaign, not as a half enrolled CareProgramEnrollee. If outreach happens through a mailer or a health fair booth, that's a Campaign. If a person responds and isn't yet a known patient, they're a Lead. Don't create an enrollee record for someone who hasn't cleared eligibility, that conflates "we're talking to this person" with "this person is in the program," and it will corrupt your enrolment metrics later.
Run eligibility evaluation and convert the qualifying candidate into a CareProgramEnrollee. This is the moment the CRM sourcing pattern (Lead/Campaign) hands off to the clinical/program pattern (enrollee). Everything from here forward is program scoped and hangs off this enrollee record.
Assign the care team via CareProgramTeamMember, scoped to this enrollee. Don't reuse a team assignment from a different program the same patient happens to be in. Each enrolment gets its own roster, even when some humans overlap across rosters.
Attach products via CareProgramEnrolleeProduct, and set goals via CareProgramGoal, both scoped to the enrollee. These are the facts that describe what this specific participation looks like, never write them back to the Person Account.
Use CareProgramEnrollmentCard as the at a glance view, and standard objects (Service Appointment, Task, Work Type) for the operational cadence, scheduling visits, tracking follow up work.
When the program ends for this person, graduation, withdrawal, disenrollment, close out the enrollee record, not the patient. The Person Account persists. Only this specific enrolment closes. If the same person re enrolls later, or enrolls in a different program, that's a new CareProgramEnrollee, cleanly separated from the one that just closed.

Produce the artifact.

Model a 12 week diabetes management program end to end, using the workflow above, and check every fact you'd store against the rule: does this belong to the program in general, or to this person's participation?

Step 1, the offering. CareProgram: "12 Week Diabetes Management Program." Attach a CareProgramPlanTemplate describing the standard three phase structure (education, monitoring, maintenance) every enrollee follows. This is one record, regardless of how many people eventually join.

Step 2, eligibility. CareProgramEligibilityRule for this program says, roughly: active Type 2 diabetes diagnosis on file, enrolled in a qualifying insurance plan, age 18+. EnrollmentEligibilityCriteria expresses the specific checkable conditions. Write this down before candidate number 1 shows up.

Step 3, sourcing. The health plan runs a Campaign, a mailer to members with a recent diabetes related claim. Members who respond and aren't yet in the CRM come in as Lead records. One responder, Maria, already exists as a Person Account (she's a member of the health plan already), so she skips the Lead step and goes straight to candidacy against her existing Account.

Step 4, enrolment. Maria's eligibility is evaluated against the program's CareProgramEligibilityRule, she has the diagnosis on file and qualifying insurance. A CareProgramEnrollee record is created for her, linked to the diabetes program and (by whatever field your org uses, verify locally) back to her Person Account.

Step 5, team. Two CareProgramTeamMember records are created against Maria's enrollee: a diabetes educator and a care coordinator. Note this team is specific to this enrolment, if Maria also happened to be in a separate PT referral track, that track has its own team, assigned to its own enrollee record, and the two rosters don't need to share members or even know about each other.

Step 6, products and goals. A CareProgramEnrolleeProduct record links Maria's enrollee to a continuous glucose monitor the program provides. A CareProgramGoal record is set: A1C below 7.0 within 12 weeks. Both of these are meaningless outside the context of this specific enrolment, the monitor assignment and the target only make sense as "what Maria is doing in the diabetes program," not as general facts about Maria.

Step 7, operational cadence. Weekly check ins are modeled as records, tagged with a of "Diabetes Coaching Check in." Follow up items ("call Maria, she missed Tuesday's check in") are ordinary Task records assigned to her care coordinator User.

Step 8, close out. At week 12, Maria hits her A1C target. The CareProgramGoal is marked complete, the CareProgramEnrollee is closed out as a successful completion. Her Person Account is untouched by any of this, no field on it says "completed diabetes program" directly; that fact lives, correctly, on the closed enrollee record, queryable by walking from the Account to its enrollments.

Walking through this, notice that at no point did a program specific fact, the eligibility basis, the team, the device, the A1C target, the check in cadence, get written to the Person Account. Every one of them hangs off CareProgramEnrollee or an object one hop downstream of it. That's the discipline this lesson is teaching, applied.

Pitfalls.

1. Storing program state on the Person Account "because it's easier to query."
It's tempting to add a Current A1C Target c style field directly to the Account so a report doesn't need a join. This works fine until the patient is in two programs with two different targets, or the program changes and the old target needs to be historized. Fix: keep program scoped facts on the enrollee (or downstream of it), and build reports that join through the enrollee. The extra join is cheap; untangling two programs' data that got merged onto one Account field is not.

2. Treating CareProgramEnrollee as a status flag rather than a real record with its own team, goals, and products.
Some builds under use the object, creating it, setting a status, and hanging everything else off the patient anyway, as if the enrollee record were just a checkbox that says "yes, enrolled." Fix: if you find yourself reaching for the Account to store something that only applies during this enrolment, that's a signal the enrollee object (or a child of it) is where that data belongs.

3. Confusing CareProgramProvider (who can deliver the program) with CareProgramTeamMember (who is actually assigned to this enrollee).
These answer different questions, the provider network is a program level fact; the team assignment is enrollee level. Writing team assignment logic against the provider list, or vice versa, produces a model that can't distinguish "this clinic is in network for the program" from "this clinician is Maria's assigned coordinator."
Fix: keep the two questions separate in your data model and in whatever code evaluates them, program level eligibility of a provider is not the same fact as an individual assignment.

4. Creating an enrollee record before eligibility has actually been evaluated.
It's convenient to create the CareProgramEnrollee the moment someone expresses interest, then walk it back if they don't qualify. This blurs "candidate" and "enrolled," and it pollutes your enrolment funnel metrics, every report on "how many people are enrolled" now has to filter out the ones who never actually qualified. Fix: keep candidates as Leads (or as evaluated but not yet enrolled Person Accounts) until eligibility clears, and only then create the enrollee.

5. Assuming CareProgramEnrollee behaves like a single global "is this patient in our system" flag.
Especially for teams coming from a simpler CRM background, it's natural to expect one enrolment record per patient, full stop. In practice a patient can and often does have several concurrent CareProgramEnrollee records, one per program. Code, reports, and sharing rules that assume "one enrollee per patient" will silently drop or merge data the moment a patient is in a second program. Fix: always design and query with the possibility of multiple concurrent enrollments in mind, even if your first program launch only has one.

6. Guessing the Person Account lookup field name on CareProgramEnrollee instead of checking the org.
Because this fact wasn't confirmed in the research behind this lesson, assuming it's called AccountId, PatientId, or anything else without checking is a good way to write SOQL that either fails or silently queries the wrong field. Fix: inspect the actual object schema (Setup becomes Object Manager, or a describe call) before writing code against it.

7. Naming Integrated Care Management objects (a general care plan template, goal, intervention, or barrier object outside CareProgramGoal) as if they were part of this model.
That object family is adjacent, not identical, and its inventory wasn't confirmed here. Treating it as interchangeable with Care Program Management's objects risks modeling the wrong thing, a general clinical care plan is not the same artifact as a specific program's enrolment plan.
Fix: if the work calls for general care planning outside a named program, research that object family separately rather than reusing this lesson's object list.

Terms used.
CareProgram: The catalog level offering, a defined set of activities (therapy, financial assistance, education, wellness/fitness) made available to a population by an employer or insurer. Exists independently of any individual participant.
CareProgramEnrollee: The junction object representing one participant's enrolment in one program. The central hub for program scoped facts about that participation, team, products, goals, as distinct from durable identity, which stays on the Person Account.
CareProgramEnrollmentCard: A summarized, presentable view of an enrollment's current state, meant for quick review by a coordinator or clinician.
CareProgramProduct: A product or service tier offered by a program (a device, a service level, an educational module), modeled against the standard Product object.
CareProgramEnrolleeProduct: Links a specific enrollee to the specific product(s) they're receiving, enrollee scoped, not program wide.
CareProgramTeamMember: A person (internal User, external provider, or otherwise) actively assigned to serve a specific enrollee within a specific program. Distinct from CareProgramProvider.
CareProgramProvider: A provider associated with delivering a program at the program level, describes who can deliver the program, not who is assigned to a given enrollee.
CareProgramEligibilityRule / EnrollmentEligibilityCriteria: The rule and its checkable criteria that determine whether a candidate qualifies for a program, evaluated before or during enrolment.
CareProgramGoal: A goal set for a specific participant within a specific program (e.g., a target A1C, a session completion count). Scoped to the enrollee, not the patient generally.
CareProgramCampaign: The association between a CareProgram and a standard Salesforce Campaign driving outreach toward it.
CareProgramPlanTemplate: A reusable structured plan (phases, checkpoints) that a program's enrollees follow, so enrolment doesn't start from a blank page each time.
Person Account: As established in L02, the durable identity record for a patient, demographics and contact info that remain true regardless of which programs the person is currently enrolled in. Program scoped facts do not belong here.
Lead: The standard Salesforce object used to represent a program candidate who is not yet a known patient or member, prior to conversion.

Going deeper.

Before moving to L05, sit with two exercises.

First, take the diabetes program walkthrough from this lesson and add a second, concurrent program for the same patient, say, a financial assistance program tied to her employer. Write out, object by object, which records are new versus shared. You should end up with two separate CareProgramEnrollee records, two separate team rosters (possibly overlapping in personnel, but not in assignment records), and zero new fields on the Person Account. If you find yourself wanting to add anything to the Account to make this work, that's the pitfall from this lesson showing up in practice, resist it and find the enrollee scoped home instead.

Second, sketch the enrolment lifecycle for a program you know something about, gym membership, a subscription box, a course platform, anything with a "some people are candidates, fewer become active, fewer still complete" shape. Map its stages onto the state diagram below. The shape recurs constantly outside healthcare because it's a general CRM pattern, not a clinical one; recognizing it will make the next Health Cloud object you encounter easier to place.

The next lesson, L05, picks up where this one lets go: once a patient has one or more active enrollments, team assignments, and goals, how does a clinician or coordinator actually see all of it in one place? That's the Patient Card and the Enhanced Health Timeline, both of which are configured views assembled from the objects you've now met, not new data you need to populate. What you modeled here is exactly the material that view will be built on top of.


Part 9. Patient Card And 360 View.

L05, The 360 View Is Assembled, Not Shipped.
There is no "patient 360 screen" hiding in Health Cloud waiting to be turned on. There is a record page, a set of configurable components, and a series of decisions, some of them clinical safety decisions, about which of dozens of objects get to show up on it.

Tier: Intermediate
Lesson handle: Configure a Patient Card, drop an Enhanced Health Timeline on a record page, and decide, by persona, not by default, which objects populate it.

Intuition.

Imagine you inherit a hospital's central nursing station. On day one you might picture something like an airline cockpit: one console, every gauge visible at once, nothing hidden. That is not what you get, and it is not what you'd actually want. What you get instead is a station with a wall of mounting brackets. Someone has to decide which monitors go on the wall, in what order, showing which feed, at what refresh rate, and someone has to decide that a monitor showing "every lab draw from the last five years, unfiltered" is worse than useless: it's actively dangerous, because the one abnormal result gets lost in five hundred normal ones.

That's the correct mental model for what people casually call "the patient 360 view" in Health Cloud. It isn't a screen. It's an assembly: a Patient Card you configure from an admin app, an Enhanced Health Timeline component you drop onto a record page and then tell explicitly which object types it's allowed to show, and a scattering of related lists and other Lightning components around them. Nothing about this is monolithic. Nothing ships pre filled with sensible defaults for your organization, because your organization's definition of "sensible", what a care coordinator needs to see versus what a pharmacist needs to see versus what an intake agent needs to see, is not something Salesforce can know in advance.

This matters more than it sounds like it should, because the instinct of a new admin (or a new engineer being handed the task) is to try to be comprehensive: drop every object type in the timeline configuration, show every related list, give everyone the same maximal page so nobody complains they're missing something. That instinct is exactly backwards, and this lesson exists to talk you out of it.

What's actually happening.

The record page is the canvas, not the artifact.

A Health Cloud patient record, the Person Account for that patient, is, underneath everything, an ordinary Salesforce record with an ordinary Lightning record page. Record pages in Salesforce are themselves compositions: a grid of regions, and each region holds a component. Some of those components are generic platform components (a related list, a highlights panel, a Chatter feed). Some of them are Health Cloud, specific components built for this domain, and the two that matter most for the "360 view" mental picture are the Patient Card and the Enhanced Health Timeline.

Neither of these is "the patient record." They are both views over the patient record and the various clinical, program, and administrative objects connected to it. You could, in principle, delete both of them from a page and the patient's data would be completely unaffected, you'd just have lost your assembled view of it. That's the tell that you're dealing with a presentation layer artifact, not a data layer one, and it's worth holding onto that distinction for the rest of this lesson.

The Patient Card: configured, not generated.

The Patient Card is the compact identity and context summary that typically anchors the top of a patient's record page, the equivalent of the chart cover sheet a clinician glances at before opening the full record. What fields and information appear on it is not inferred by Salesforce from your org's schema. It is built explicitly, from the Health Cloud Lightning Admin app, through a Patient Card Configuration becomes New flow. An admin creates a configuration record that says, in effect, "for this card, show these fields, in this arrangement." That configuration is then associated with the record page (or pages) where the card should appear.

Because it's a configuration record rather than hardcoded markup, you can build more than one Patient Card configuration and apply different ones to different contexts, a shorter card for a triage view, a more detailed one for a care coordinator's workspace. The card is a template you fill in, not a fixed layout you inherit.

The Enhanced Health Timeline: a component, not a data model, that draws on a data model.

This is where people most often blur two different things together, so it's worth separating them precisely.

There is a Timeline data model, a named data model in Health Cloud's domain layer, alongside things like Unified Health Scoring. This lesson is not going to claim internals for either of these that weren't independently confirmed; what's confirmed is that they exist as named models in the domain layer, and their job, at the concept level, is to support the idea of "events over time" and "a computed summary score" respectively as first class domain concepts rather than something every org has to invent from scratch. Treat them as concepts to be aware of, not as object schemas to memorize from this lesson.

Separately, and more concretely useful day to day, there is the Enhanced Health Timeline, a Lightning component. You drop it onto a record page the same way you'd drop any other component: drag it into a region in the page builder. Once it's there, it does not automatically know what to show. You configure it, explicitly telling it which object types are eligible to appear as timeline entries. This is the single most important operational fact in this lesson: the timeline shows what you configured it to show, not "everything that happened to this patient."

Why does that configuration step exist at all, instead of the component just introspecting the schema and showing every related clinical object it can find? Because a timeline that includes literally everything is not more informative than a curated one, it's less informative, in the way that a search engine returning every page on the internet is less useful than one returning ten relevant ones. Concretely:
If you configure the timeline to include every CareObservation your integration pipeline ever ingests, you can end up with a scroll of routine vitals entries so long that the one entry that actually mattered, a flagged result, a status change, is buried on page six of an infinite scroll list nobody reaches. A timeline that's unreadable is a timeline nobody reads, which is functionally the same as no timeline.
If you configure the timeline to exclude AllergyIntolerance because it seemed like a "point in time" fact rather than a "timeline event," you have created a genuine safety gap. A clinician or care coordinator scanning a patient's timeline for context, who never sees the allergy because it was never surfaced there, can act on incomplete information. This is not a hypothetical edge case, it is exactly the kind of omission that timeline curation is supposed to prevent, and exactly the kind it can also cause if done carelessly.

So the two failure modes sit on opposite ends of the same dial: too much noise buries the signal; too little coverage hides something that matters. There is no universal correct setting for that dial. It has to be reasoned about, object by object, for the population and the persona the page serves, which is precisely why the Enhanced Health Timeline is a configuration surface and not a fixed report.

The other pieces around the edges.

Beyond the Patient Card and the timeline, a typical assembled patient view also leans on ordinary Lightning building blocks: related lists (a CareProgramEnrollee related list showing active enrollments, a related list of open ClinicalServiceRequest records), path components, Chatter, and whatever custom Lightning Web Components an org has built for its own workflows. None of this is exotic, it's the same record page composition model used everywhere else on the platform. The domain specific part is only in which Health Cloud components (Patient Card, Enhanced Health Timeline) you're composing alongside the generic ones, and which objects you've told those domain components to draw from.

The point of that diagram isn't the specific object names, it's the shape: several distinct objects, each with its own storage and its own lifecycle, converging through configured components onto a single page. Nothing in that diagram is "the patient's data." It's several sources funneled through a view.

Per persona pages: the design move this all sets up.

Once you accept that the view is assembled rather than shipped, the next question answers itself faster than it seems like it should: if you're going to configure a Patient Card and a timeline anyway, why would you configure exactly one of each for every user in the org?

A care coordinator managing a CareProgramEnrollee's ongoing plan needs to see enrollment status, goals, upcoming service appointments, and a timeline weighted toward program milestones and care team activity. A pharmacist reviewing medication safety needs MedicationRequest, MedicationStatement, MedicationAdministration, MedicationDispense, and, non negotiably, AllergyIntolerance, front and center, with program enrollment status probably irrelevant to their task. An intake agent doing initial registration needs identity fields, insurance/coverage basics, and almost nothing clinical. A benefits specialist working prior authorization or eligibility needs coverage and program objects and has no legitimate reason to be looking at clinical encounter notes at all.

Two different arguments push you toward building distinct pages for these personas rather than one shared page everyone tolerates:
Usability. A page trying to serve every persona at once either becomes enormous, scroll fatigue, cognitive overload, the important thing for this user's task buried among things relevant only to other roles, or it gets trimmed down to a lowest common denominator view that underserves everyone. Neither outcome is acceptable when the page is used all day, every day, by people making decisions under time pressure.
Minimum necessary. This is the same principle that governs consent and PHI access generally (covered properly in the next lesson): a person should see what their role requires and not more. An intake agent's page showing full clinical history isn't just cluttered, it's exposing PHI that role has no operational need to see, purely because it was easier to build one page than several. Page level scoping is a practical, everyday way that "minimum necessary" gets enforced in the interface, even when it doesn't touch record level sharing at all.

Concretely, this means multiple record pages (or multiple Lightning App Builder page variations assigned by app, profile, or record type), each carrying its own Patient Card configuration and its own Enhanced Health Timeline object list, tuned to what that persona actually does. It's more setup work than one shared page. It is worth it in the same way that a hospital having a separate pharmacy dispensing screen and a separate front desk check in screen is worth it, even though both screens ultimately touch "the same patient."

Why this is unavoidably a fan out, and where the performance conversation actually lives.

It's worth naming the shape of the problem plainly: any assembled 360 style view, by construction, is a query fan out. The Patient Card and Enhanced Health Timeline are both, structurally, "go collect records from several different objects, related to this one patient, and render them together." That's true regardless of how carefully you scope the object list, even a well curated timeline is still querying multiple objects and joining the results into one visual stream.

The techniques for making that fan out fast, indexing strategy, query selectivity, caching, pagination, lazy loading components, avoiding N+1 style patterns in custom Lightning components, are core Salesforce platform techniques, not something specific to Health Cloud. They belong with, and this lesson isn't going to reinvent that material here.

What is specific to this domain, and worth stating clearly so it doesn't get lost in a performance conversation, is the constraint that governs how far you're allowed to go in solving the performance problem: you cannot trim safety relevant data out of the view in order to make it faster. If a timeline is slow because it's pulling in allergy, medication, and condition data alongside everything else, the fix is better engineering of the fan out, not quietly dropping AllergyIntolerance from the configured object list because it's one fewer query. Performance and safety relevant coverage are separate axes. You are allowed to be clever about the first one. You are not allowed to trade away the second one to buy speed on the first.

The workflow (copy this).
Start from the persona, not from the object list. Before opening any configuration screen, write down: who uses this page, what task are they doing, what decision does this page need to support. If you can't answer that in a sentence, you're not ready to configure anything yet.
Configure a Patient Card in the Health Cloud Lightning Admin app (Patient Card Configuration becomes New) with the fields that identity check and orient this persona for their task, not every field that exists on the patient record.
Drop the Enhanced Health Timeline component onto the record page (or page variation) for this persona, then explicitly configure which object types feed it. Don't accept a default you haven't reasoned about.
Run the safety check before the readability check. For this persona's task, list every object type that would be dangerous to omit (allergies, active medications, open service requests, whatever applies to the task). Confirm every one of them is in the configured object list. Only after that's satisfied, trim for readability.
Add related lists and other components for anything structured that doesn't belong in the timeline narrative but still needs to be visible, enrollment status, coverage details, open cases.
Repeat per persona, rather than converging everyone back onto one shared page out of expedience. If two personas' pages end up nearly identical, that's fine, it means they were already well aligned, not that you wasted effort building two.
Treat "we added a new object type to the org" as a trigger to revisit every existing timeline configuration, not just the page someone happened to be working on. A new clinically significant object (a new kind of allergy record, a new medication related object) that isn't retrofitted into the relevant timelines is a silent gap, not a deferred task.

Produce the artifact.

Write down, for one persona relevant to your context (pick care coordinator, pharmacist, intake agent, or benefits specialist, or a real one from your own org if you have one):
A one paragraph description of that persona's core task on this page.
The Patient Card field list you'd configure for them, five to ten fields, not fifty.
The Enhanced Health Timeline object list you'd configure for them, with one sentence per object justifying why it's in scope for this persona's task.
One object you deliberately excluded from the timeline for this persona, and why excluding it doesn't create a safety gap for the task this persona actually performs (as opposed to a task some other persona performs, which is a different page's problem).

That last item is the exercise that matters most. Anyone can list what to include. Justifying an exclusion, specifically enough that you'd be comfortable defending it if a patient were harmed by something not appearing on that page, is the actual skill this lesson is teaching.

Pitfalls.
Treating "the patient 360" as a single named thing you can go turn on. It isn't a feature toggle. It's an ongoing configuration exercise across the Patient Card, the Enhanced Health Timeline, and whatever else you compose onto the page. Anyone who asks "did we build the 360 view yet" needs to be asking a more specific question.
Configuring one maximal timeline and reusing it everywhere. This is the most common failure mode because it's the path of least resistance, one configuration to build and maintain instead of several. It produces exactly the unreadable, everything included timeline this lesson warned about, and it means every persona is looking at data scoped for someone else's job.
Configuring a minimal timeline for readability without doing the safety pass first. The inverse mistake, and arguably worse: trimming aggressively to keep the timeline clean, without deliberately checking that nothing safety relevant got cut. A short, readable, unsafe timeline is worse than a long, cluttered, complete one.
Confusing the Timeline and Unified Health Scoring data models with the Enhanced Health Timeline component. The models are named domain concepts in the data layer; the component is a configurable UI element you drop on a page. They're related in spirit but not the same kind of thing, and this lesson deliberately didn't claim internals for the models that weren't independently confirmed, don't fill that gap with guesses when you go looking at your own org.
Assuming a slow assembled view has to be fixed by removing data. It's tempting, under pressure from a slow page, to quietly narrow the configured object list. Check with techniques (indexing, selectivity, caching, lazy loading) before you touch what's safety relevant. Speed is negotiable. Coverage of allergies, active medications, and open clinical requests generally is not.
Building per persona pages once and never revisiting them. New objects get added to orgs over time, new integration feeds, new domain models turned on. A timeline configuration that was complete on the day it was built silently drifts out of date if nobody re checks it against what's new in the schema.

Terms used.
Patient Card, a compact, configured identity and context summary component, typically anchored near the top of a patient's record page; built via Patient Card Configuration in the Health Cloud Lightning Admin app, not auto generated from the schema.
Patient Card Configuration, the admin app object/flow (New becomes configure fields and arrangement) used to define what a given Patient Card shows.
Enhanced Health Timeline, a Lightning component placed on a record page that renders a chronological stream of events; which object types are eligible to appear in it is explicitly configured, not automatic.
Timeline (data model), a named data model in Health Cloud's domain layer supporting the general concept of "events over time" as a first class construct. Internals not covered here beyond its existence as a named model.
Unified Health Scoring (data model), a named data model in Health Cloud's domain layer supporting computed summary scoring. Internals not covered here beyond its existence as a named model.
Lightning record page, the standard Salesforce page composition surface (a grid of regions, each holding a component) that hosts the Patient Card, the Enhanced Health Timeline, related lists, and any custom components.
Related list, a standard Lightning component showing records related to the current record via a lookup or master detail relationship; not Health Cloud, specific, but a common building block on assembled patient pages.
Persona scoped page, a record page (or page variation, assigned by app/profile/record type) built for a specific role's task rather than shared across all roles.
Minimum necessary, the principle that a user should be able to see the data their role requires to do its task, and no more; applied here at the interface design level rather than the record sharing level.
Query fan out, the structural pattern where a single view is assembled by querying and joining several distinct objects; inherent to any 360 style view regardless of how well the object list is curated.

Going deeper.
The performance mechanics of a query fan out like this, indexing, selectivity, caching, and lazy loading patterns for components like the Enhanced Health Timeline, are core platform material, not domain specific. See.
The minimum necessary and safety coverage reasoning in this lesson is the interface design half of a bigger conversation. The record sharing half, how care team based access, consent, and the platform's Consent Data Model interact to control who can even query these objects in the first place, is L08, Consent, PHI, and How the Sharing Model Expresses Care Relationships.
Where the objects that feed the timeline actually come from, the Clinical Data Model and its FHIR alignment, is covered in L03, The Clinical Data Model and Its FHIR Alignment.
The enrollment side objects (CareProgramEnrollee and friends) that a care coordinator persona's page would lean on are covered in L04, Care Programs and Enrolment.
How data actually arrives from an EHR to populate any of this in the first place is covered in L06, The EHR Seam: FHIR, HL7, and Where Data Actually Lands.


Part 10. Ehr Integration Seam.

The EHR Seam: FHIR, HL7, and Where Data Actually Lands.
Supported standards, the two confirmed native FHIR APIs, MuleSoft Direct apps, the Accelerator for Healthcare, and the Data 360 landing zone signal.

Tier: Intermediate
Lesson handle: L06 ehr integration seam

Intuition.

Think of an EHR (Epic, Cerner, athenahealth, whatever a given care organization runs) as a foreign country with its own currency, language, and customs office. Health Cloud is a different country. Nothing crosses the border in its native form, it goes through a customs process that translates currency, checks paperwork, and stamps it before it's allowed to enter. That customs process is the integration seam this lesson is about.

The mistake newcomers make is picturing Health Cloud as if it directly opens the EHR's front door and reads records off the shelf. It doesn't. Nothing in the confirmed record supports that picture. What's confirmed is narrower and more interesting: a small number of purpose built doors (two named FHIR APIs), a documented set of prebuilt customs agents (MuleSoft Direct integration apps) who each know how to process a specific kind of shipment, an older but still standing customs house (the MuleSoft Accelerator for Healthcare) built specifically for the two biggest trading partners (Epic and Cerner), and a pattern where an increasing share of the traffic gets warehoused at a border depot (Data Cloud, now Data 360) before anyone in Health Cloud ever looks at it.

And then there's the one door that matters more than any technical fact in this lesson: who is legally allowed to bring PHI across that border at all, and under what contract. That door is currently locked, and nobody handed you a key in this research. You'll need to go get one before you build anything real.

What's actually happening.

The standards that carry the payload.

Five standards are confirmed as the integration surface for Health Cloud:
FHIR R4, the modern, resource based clinical data exchange standard (patients, conditions, medications, observations, etc. as structured resources). This is the standard the Clinical Data Model (see L03) was built to align with.
HL7 v2, the older pipe delimited messaging standard that most hospital systems still emit for real time clinical events (admit/discharge/transfer, lab results, orders). HL7 v2 predates FHIR by decades and is still the workhorse of live hospital messaging even in 2026.
HL7 CDS Hooks 2.0, a standard for triggering clinical decision support at specific points in an EHR's workflow (e.g., when a clinician is about to place an order). This is a hook based, event driven standard, not a bulk data transfer one.
C CDA (Consolidated Clinical Document Architecture), a document based standard (think: a structured, computable version of a discharge summary or continuity of care document), commonly used for record exchange between organizations.
Da Vinci PAS (Prior Authorization Support), an HL7 implementation guide, part of the Da Vinci project, specifically for the prior authorization workflow between providers and payers.

Notice these five standards are not interchangeable, they carry different shapes of data for different purposes. A CDS Hooks call is not going to move a patient's full medication history; a C CDA document is not going to fire in real time when a nurse enters a vital sign. Matching the standard to the job is the actual skill here, not memorizing the list.

The two confirmed native FHIR APIs.

Salesforce ships exactly two named FHIR compliant APIs as part of Health Cloud itself:
FHIR Questionnaire API for Health Cloud. This exposes Questionnaire and QuestionnaireResponse, the two FHIR resources for structured assessments, over data that is modeled inside Salesforce. In plain terms: if you've built a health risk assessment, an intake form, or a screening tool inside Health Cloud, this API lets an outside FHIR aware system read the questionnaire definition and post back a filled in response using standard FHIR shapes, instead of a Salesforce proprietary format.
FHIR Prior Authorization Submission API for Health Cloud v1.0. Aligned to the Da Vinci PAS implementation guide. This is the API used when a submission for prior authorization needs to move in a FHIR standard shape, consistent with how payers and clearinghouses increasingly expect PAS traffic to look.

That's it. That's the full confirmed list. Do not repeat, cite, or imply that Health Cloud offers a broad, general purpose inbound FHIR R4 server, something that would let an external system read or write arbitrary FHIR resource types (Patient, Encounter, Condition, Observation, and so on) directly against Health Cloud data. A vendor blog made that broader claim, but it is not something Salesforce's own documentation confirms, and it directly contradicts the specific, narrow, named API pattern that Salesforce actually documents. When you see marketing language like "FHIR compliant inbound API library" applied to Health Cloud, treat it as unverified until you find the specific resource types and endpoints named in Salesforce's own docs.

Why does Salesforce ship only two named FHIR APIs rather than a general server? The confirmed record doesn't say, but the shape of the rest of the integration story (below) is consistent with an answer: Salesforce's architecture increasingly routes bulk clinical data through Data Cloud/Data 360 rather than exposing Health Cloud objects themselves as a general FHIR endpoint. The Questionnaire and Prior Auth APIs are narrow, specific workflows where FHIR native surface makes sense; broad object access goes through a different door.

The prebuilt path: MuleSoft Direct integration apps.

For everything else, the documented, prebuilt path is a named catalog of MuleSoft Direct integration apps, pre packaged connectors built for specific integration jobs. The confirmed list:
Bulk Claims Data Ingestion into Data Cloud
Bulk Data Ingestion from an EMR into Data Cloud
C CDA Document Extraction and Ingestion into Data Cloud
EMR Workflow Integration Using Clinical Decision Support Hooks
Claims (Blue Button) Synchronization with Health Cloud and Data Cloud
Event Based Ingestion into Health Cloud
FHIR System Integration in Real Time Using Generic FHIR Client
FHIR Subscription for Utilization Management
EMR Synchronization with Health Cloud
Prior Authorization EMR Retrieval
Prior Authorization Claim Submission
QHIN (Kno2) Integration
athenahealth Integration Client

Read that list closely and a pattern jumps out immediately: count how many say "into Data Cloud" versus "with Health Cloud" versus straight "into Health Cloud." Bulk data, claims, EMR extracts, C CDA documents, mostly lands in Data Cloud/Data 360. Only a minority of the named apps write directly into Health Cloud objects, and those tend to be either event based/real time (Event Based Ingestion, FHIR Subscription, CDS Hooks) or narrowly scoped (Prior Authorization). This is the single most important architectural fact in this lesson, and it's covered as its own subsection below.

The older path: MuleSoft Accelerator for Healthcare.

Separate from the Direct apps catalog, there's an older, still standing offering: the MuleSoft Accelerator for Healthcare. It provides Patient 360 reference implementations, pre built integration templates, specifically against Epic and Cerner, offered in both HL7 v2 and FHIR R4 flavors. It also includes an HL7 v2 to FHIR converter template, based on the published HL7 v2 to FHIR Implementation Guide (a real, industry standard mapping effort, not a Salesforce invention).

Practically, this matters because a huge share of real world hospital data still arrives as HL7 v2 messages (ADT feeds, lab results, orders) even in organizations that have also adopted FHIR for newer integrations. The Accelerator's converter template exists because "just require everyone to send FHIR" is not how the actual provider landscape works in 2026, Epic and Cerner between them cover the overwhelming majority of U.S. hospital EHR market share, and both still speak HL7 v2 heavily alongside FHIR.

The architectural signal: Data 360 is the landing zone.

Put the MuleSoft Direct app list next to the platform rebrand fact from earlier in this guide (Data Cloud renamed to Data 360, under the Agentforce 360 umbrella) and a clear signal emerges: the newer integration apps are increasingly built to land bulk EHR data in Data Cloud/Data 360, not directly in Health Cloud's clinical objects.

Think of it like a shipping port with a bonded warehouse. Bulk containers off the boat (bulk EMR extracts, claims files, C CDA documents) go into the bonded warehouse first, inspected, staged, harmonized, before anything gets released into the country's regular retail supply chain (Health Cloud's clinical objects, the ones that back the Patient Card and Timeline from L05). Only specific, narrower categories of traffic, real time events, subscriptions, prior auth submissions, get expedited straight through to the retail shelves.

This has a real consequence for how a coordinator or care team member experiences the data: what they see in Health Cloud's UI (the assembled 360 view from L05) is not necessarily a live mirror of the EHR. It may be a projection of a projection, EHR to Data 360 to Health Cloud objects, if and when that second hop happens at all, or EHR to Data 360 with Health Cloud consuming it in place without ever copying it into Health Cloud's own object model. The exact mechanics of that second hop (does it always happen? on what schedule? which objects?) are not confirmed here and depend on how a given org configures its MuleSoft flows, don't assume a specific cadence or completeness.

The workflow (copy this).

This is the decision process for choosing how to move clinical data across the EHR seam, in the order you should actually ask these questions.

The dotted line from Data Cloud/Data 360 to Health Cloud objects is deliberately drawn as uncertain, whether and how that second hop happens is org specific configuration, not a guaranteed platform behavior.

Produce the artifact.

The artifact for this lesson is a mental map of one real request moving across the seam, end to end, from the EHR, through a MuleSoft Direct app, into the landing zone, and finally read by a human.

The bracketed note at the bottom is the point of the whole exercise: notice that PHI is flowing across every one of those hops, and every one of those hops is a place where the "is this covered by our BAA" question needs an answer before real data flows through it.

Now the standards map, which standard actually carries which kind of payload, so you stop reaching for FHIR when the job calls for HL7 v2, or vice versa:

Keep this map handy any time you're asked "can we just get this over FHIR", the honest answer is often "which of the five things do you actually mean, and does one of the two named APIs cover it, or does this need a MuleSoft app instead."

Pitfalls.

Assuming Health Cloud is a general purpose FHIR server. This is the single most damaging misconception this lesson exists to prevent. Two named APIs, Questionnaire and Prior Authorization Submission, is the confirmed surface. If a design depends on an outside system reading or writing arbitrary FHIR resource types directly against Health Cloud, that is not a documented capability and needs to be built (likely via the Generic FHIR Client integration app, or custom work), not assumed to already exist.

Repeating vendor blog claims about a broad inbound FHIR library as if they were Salesforce's own documentation. A secondary source made that claim; Salesforce's own docs support only the two named APIs. Treat any claim of a broader FHIR surface as unverified until you can point to the specific resource types and endpoints in Salesforce's own reference material.

Treating the Patient Card / Timeline as a live mirror of the EHR. Given how much bulk data routes through Data Cloud/Data 360 as a landing zone, what a coordinator sees in Health Cloud may be a staged, possibly delayed projection, not a real time read of the source EHR. Whether a given org's data is fresh depends on how that org configured the sync between Data 360 and Health Cloud objects, which is not something you can assume from the product alone.

Building the PHI path before getting the contractual answer. This is the hard unresolved question from this guide's grounding, and it belongs squarely in this lesson because this is where PHI actually crosses organizational and system boundaries. Whether Data Cloud/Data 360, Agentforce, or Einstein/LLM features are covered under a Health Cloud BAA is not confirmed. Do not assume a signed BAA for Health Cloud automatically extends to Data 360, to Agentforce agents, or to any Einstein/LLM backed feature that might touch clinical data landing there. If your integration design routes PHI through Data Cloud/Data 360, and per the pattern above, most of the newer MuleSoft Direct apps do exactly that, the question of whether that's contractually permitted has to be answered in writing, by the people who signed the BAA, before a single real patient record flows through that path. This is not a technical detail to defer; it is a gating condition on the whole architecture.

Confusing HL7 v2 with FHIR because both have "HL7" in the name. They are different generations of a different shape entirely, v2 is pipe delimited messages, FHIR is structured resources over REST like APIs. The Accelerator's HL7 v2 to FHIR converter template exists precisely because you cannot treat them as the same standard with a different serialization.

Picking a MuleSoft Direct app by name matching alone. Several of the named apps sound similar (Prior Authorization EMR Retrieval vs. Prior Authorization Claim Submission; EMR Synchronization with Health Cloud vs. Bulk Data Ingestion from an EMR into Data Cloud). Read past the name to what it actually moves and where it lands, retrieval versus submission, and Data Cloud versus Health Cloud objects, are different jobs with different downstream consequences.

Terms used.
FHIR R4, Fast Healthcare Interoperability Resources, version 4.0, the modern resource based clinical data exchange standard.
HL7 v2, an older, still widely used pipe delimited messaging standard for real time clinical events.
HL7 CDS Hooks 2.0, a standard for triggering clinical decision support at specific points in a clinician's workflow.
C CDA, Consolidated Clinical Document Architecture, a structured document standard for clinical record exchange.
Da Vinci PAS, the HL7 Da Vinci Prior Authorization Support implementation guide, defining a standard prior authorization workflow between providers and payers.
FHIR Questionnaire API for Health Cloud, a confirmed native API exposing FHIR Questionnaire/QuestionnaireResponse over Salesforce modeled assessments.
FHIR Prior Authorization Submission API for Health Cloud v1.0, a confirmed native API aligned to Da Vinci PAS for submitting prior authorization requests in FHIR shape.
MuleSoft Direct integration apps, a named catalog of prebuilt connectors for specific Health Cloud/Data Cloud integration jobs.
MuleSoft Accelerator for Healthcare, an older, separate MuleSoft offering providing Patient 360 reference implementations against Epic and Cerner, plus an HL7 v2 to FHIR converter template.
Data Cloud / Data 360, Salesforce's data harmonization platform (renamed Data 360 in the 2025 Agentforce 360 rebrand), increasingly the landing zone for bulk EHR data before it reaches Health Cloud objects, if it does at all.
BAA, Business Associate Agreement, the HIPAA required contract that must be in place before PHI can be handled by a vendor; whether it extends to Data 360/Agentforce/Einstein is unconfirmed and must be settled contractually, not assumed.

Going deeper.
For the shape of the data that lands on the Health Cloud side of this seam, the Clinical Data Model objects like ClinicalEncounter, MedicationRequest, and AllergyIntolerance, see L03 The Clinical Data Model and Its FHIR Alignment.
For how the assembled 360 view actually consumes whatever lands here, the Patient Card and Enhanced Health Timeline, see L05 The 360 View Is Assembled, Not Shipped.
For the regulatory weight behind the BAA question raised in this lesson's pitfalls, HIPAA obligations, the shared responsibility model, and where Salesforce's coverage stops, see L08 Consent, PHI, and How the Sharing Model Expresses Care Relationships in this guide, and defer to the sibling guide for the full regulatory grounding.
For how audit and retention treat data that has crossed this seam over time, see L09 Audit, Retention, and Operating a Clinical Org at Volume.


Part 11. Clinical Vs Nonclinical Workflows.

Lesson 7, Clinical Versus Non Clinical Workflows.
A shorter list and an empty list are different facts, and your code must never let them look the same.

Tier: Advanced Lesson handle: Where the clinical boundary sits, why most Health Cloud work is legitimately administrative, and what changes when it is not.

Intuition.

Picture two people working in the same hospital building. One is a claims analyst in an office on the third floor, reconciling which insurance plan covers which procedure code before a patient's knee surgery is scheduled. The other is a nurse on the second floor, glancing at a medication list before administering a dose. Both of them are, in a loose sense, "working with health data." Both of them might be looking at screens built on the same Salesforce org, the same license, the same rebranded product. But if the claims analyst's screen has a bug and shows the wrong insurance plan, the fix is an apology email and a corrected batch job. If the nurse's screen has a bug and silently drops one row from an allergy list, someone can die.

This is the single fact that should organize how you think about almost everything in Health Cloud engineering: the platform is one product, but the work it supports splits into two categories with completely different failure physics. Most of the 40 plus data models this guide has walked through, Utilization Management, Benefits Verification, Provider Network Management, Health Insurance, Home Health, Patient Segmentation, are administrative healthcare. They are staffing, paying for, scheduling, and coordinating care, not delivering it. A smaller set of models, the Clinical Data Model from L03, health assessments feeding a care plan, anything a clinician reads at the bedside or the point of decision, is clinical. It informs a decision about a specific patient's body, right now.

Think of it like an airport. The vast majority of airport software is administrative: gate assignment, baggage routing, crew scheduling, boarding pass validation, loyalty point accrual. If the gate assignment system glitches, passengers get annoyed and airlines eat a delay cost. Then there's air traffic control, a much smaller slice of "airport software" by object count, but the one slice where a stale read or a dropped update is a different category of event entirely. Nobody would build ATC with the same review process as the loyalty program, even though both are, technically, "airline software." The skill this lesson teaches is recognizing which building you're standing in before you write a line of code, because the building determines the review bar, not the ticket description.

What's actually happening.

The sorting rule.

Ask one question about any given ticket, field, or data model: does this data or workflow inform a decision about what happens to a specific patient's body, right now or in the near term clinical encounter?

If yes, it's clinical. A medication list a physician reads before prescribing. An allergy record a nurse checks before administering. A diagnostic summary a specialist reviews before ordering a follow up test. A care observation feeding a treatment decision. These all gate an action taken on a person's body.

If no, it's administrative healthcare, even though the subject matter is unmistakably "health." Whether a claim is payable. Whether a provider is in network. Whether a prior authorization has been submitted and is pending. Whether an enrollee is eligible for a wellness program. Whether a facility's contract renews next quarter. Whether a patient's fitness tracker step count synced into a remote monitoring dashboard for a population health report. None of this determines what a clinician does to a body in the next ten minutes. It determines whether care gets paid for, staffed, scheduled, tracked, or reported.

Apply the rule to the model families now, because seeing it laid out removes the ambiguity that causes engineers to either over engineer trivial admin screens or, worse, under engineer something that quietly touches a clinical decision.

Clearly administrative (confirmed model names from the Health Cloud domain layer):
Utilization Management, whether a requested service is authorized under a health plan's rules before or after it happens. This decides money and process, not treatment.
Benefits Verification and Pharmacy Benefits Verification, whether a plan covers a service or a drug, and at what cost share. Insurance mechanics.
Coverage Requirement Discovery, figuring out what a payer requires before a claim or authorization will be accepted. Paperwork logistics.
Provider Network Management and Provider Relationship Management, which providers are contracted, credentialed, and in network. Business relationship data.
Health Insurance, plan design, coverage structures, member enrollment in a plan. Insurance product data.
Social Determinants, housing, food access, transportation barriers that correlate with health outcomes but are not, themselves, a bedside decision input in the immediate sense.
Patient Segmentation, grouping populations for outreach, program targeting, or risk stratification at a population level, not an individual encounter.
Home Health, scheduling and coordinating in home visits and services; an operations and logistics model layered on top of care delivery, not the delivery itself.
Disease Surveillance, aggregate, population level tracking for public health reporting, not an individual bedside decision.
Crisis Support Center Management, staffing, routing, and operating a crisis line or center; the operational shell around crisis response, not the clinical judgment made during a call.
Financial Assistance Program, whether a patient qualifies for subsidized or free care. A financial eligibility workflow.
Intelligent Document Automation, extracting structured data out of unstructured documents (referrals, faxes, forms). A document processing utility that happens to sit in a health org.
Electronic Signatures, capturing consent or authorization signatures. A compliance mechanism, not a clinical input.

Mixed, administrative in ownership, but with a clinical tripwire inside them:
Remote Monitoring and Device Registration, registering a glucose monitor or a wearable and ingesting its readings is, on its face, a data pipeline problem: device identity, reading cadence, sync status. But if that data stream is what a clinician is relying on to catch a dangerous trend (a diabetic patient's glucose spiking, a cardiac patient's irregular rhythm readings), the ingestion pipeline's reliability becomes clinical adjacent even though the object model itself is administrative. The rule here: the data model is admin, but a failed or delayed sync must be escalated and reviewed like a clinical incident, not logged and forgotten like a batch job hiccup.
Health Assessments, a screening questionnaire (depression screening, fall risk assessment, social needs screening) looks like a form builder problem: questions, response options, scoring. But the output of an assessment, a risk score, a flag, is frequently read by a clinician to make an immediate decision (does this patient need same day intervention?). The form authoring and administration side is administrative engineering; the score calculation and its display to a clinician is clinical weight work and needs the corresponding review.

Notice the shape of the mixed category: it's never "this whole model is sort of clinical." It's "this model is administrative, but one seam inside it, a sync, a score, a display, feeds a clinical decision, and that seam needs to be treated differently than the rest of the model." Learning to spot the seam, not just the model name, is the actual skill.

Why the distinction changes the engineering bar.

It would be tempting to treat this as a labeling exercise, tag the ticket "clinical" or "admin" and move on. That's not the point. The label determines four concrete things that change how you build.

Failure mode. In an administrative workflow, a bug produces an operational cost: a claim gets kicked back and resubmitted, a report is late, a provider directory shows a stale phone number for a week. Annoying, sometimes expensive, always recoverable. In a clinical workflow, a bug can produce direct patient harm: a clinician acts on data that was wrong, missing, or stale, and there may be no second chance to catch it before an irreversible action happens. The failure mode isn't "we'll fix it in the next sprint", it's "someone downstream already acted on it."

Review process. Administrative code gets the review process any well run engineering org already has: a peer review, standard test coverage, normal release cadence. Clinical adjacent code needs a heavier bar, the kind of scrutiny this guide can gesture at but not fully specify, because clinical software governance (who signs off, what documentation is required, what regulatory framework applies) is a discipline of its own. The engineering signal to internalize is: if you find yourself writing code that touches a clinical data model, or that decides what a clinician sees on the Enhanced Health Timeline or Patient Card, escalate the review requirement rather than assuming your normal PR process is sufficient. That's a decision for the people who own clinical safety review, not something an individual engineer should quietly decide is "probably fine."

Testing depth. An admin feature gets tested the way any CRUD feature gets tested: happy path, common edge cases, maybe a load test if volume matters. A clinical adjacent feature needs tests that specifically probe the failure modes that matter to safety: what happens when the upstream EHR sync fails partway through? What happens when a record has a null where a value is expected, does the UI show "none" or does it show nothing, and can a reader tell the difference? What happens under a race condition where two updates land close together, does the reader see a torn, half updated state? These aren't hypothetical edge cases you might get to eventually; they are the actual test plan.

Display rules. This is the one to internalize hardest, because it's the rule most likely to be silently violated by a well intentioned engineer trying to keep a UI clean.

The display rule, in full.

Consider the allergy list on a patient's chart. There are three possible states that list can be in, and a clinician needs to be able to tell them apart at a glance, every single time:
The patient has no known allergies, and the system successfully confirmed this, a clinician documented "no known allergies" or the data pipeline successfully queried the source and got back an empty, valid result.
The system does not know whether the patient has allergies, because no one has ever asked, or the relevant data hasn't been captured yet.
The system tried to find out and failed, a sync from the EHR errored, timed out, or returned a partial result, and the list you're looking at is unreliable.

An engineer who is not thinking carefully will render all three of these as an empty list, or as a list with fewer items than it should have. That is the single most dangerous UI decision available in this entire domain. "No known allergies" is a clinical fact, actively asserted. An empty list because nobody asked is an absence of information. An empty or short list because a sync failed is a system error masquerading as clinical information. Collapsing any two of these three into the same visual state means a clinician reading that screen cannot tell "this patient is safe from allergens A and B" from "I have no idea, don't rely on this" from "this dropped a row and doesn't know it." All three render identically as a shorter list, and a shorter list is the most dangerous possible output of a broken sync, because it looks correct.

The engineering discipline this demands is not exotic, it just has to be applied without exception on anything clinical adjacent:
Model "known empty" distinctly from "unknown." If your data model doesn't already have a way to represent "we asked and there is nothing," you need one before you ship a clinical display. A null/absent record and an explicit "confirmed none" record are different facts and need different storage, not just different UI copy layered on top of the same missing row.
A failed or partial sync must announce itself, loudly, in the UI the clinician is looking at, not just in a log a platform engineer might notice hours later. "Medication data last synced 3 days ago, sync failed on last attempt" sitting directly on the timeline component is the bar. A silently stale or silently truncated list is not an acceptable degradation; it's a hazard that looks like a working feature.
Never let a partial result render as if it were complete. If a query against ClinicalEncounter, AllergyIntolerance, MedicationStatement, or any other clinical object times out after returning some rows, the UI must show that it timed out, not just the rows it got. A component that "gracefully degrades" by quietly showing fewer records than exist is not graceful. It's silently lying to a clinician.
Distinguish "loading" from "empty" from "error" as three separate, visually distinct states everywhere on a clinical surface, the same discipline any well built application applies to network calls, except here the cost of collapsing those three states isn't a confused user, it's a clinician making a decision on bad information without knowing it's bad.

This rule is why the mixed category above, Remote Monitoring, Health Assessments, earns extra scrutiny even though its object models are administrative. A device sync pipeline that silently drops readings is an admin bug everywhere else in the org. On a component a clinician is reading to catch a dangerous trend, the same silent drop is a clinical safety bug wearing an admin data model's clothes.

Clinical decision support is a category you escalate, not a category you build alone.

There's a more specific case inside the clinical bucket worth naming precisely: clinical decision support, or CDS. This is software that actively surfaces a recommendation, alert, or suggested action to a clinician in the moment of care, not just displaying a chart, but nudging a decision. HL7 CDS Hooks 2.0 is a supported standard in the Health Cloud integration surface, and one of the documented MuleSoft Direct integration apps is built specifically around EMR workflow integration using clinical decision support hooks. That confirms the pattern exists and is a real integration point, not a hypothetical.

What this guide will not do is teach you the rules for building CDS logic yourself, because that's not an engineering judgment call, it's a domain with its own regulatory weight (software as a medical device considerations, clinical validation requirements, liability questions) that belongs to and to the clinical and regulatory stakeholders in an actual organization, not to an individual engineer's discretion. The engineering relevant takeaway is narrower and more actionable: if a ticket asks you to build something that evaluates patient data and produces a recommendation, alert, or suggested action that a clinician will act on, that is not a normal feature ticket. It is a request that needs to be routed to whoever owns clinical safety and regulatory review before a single line of logic gets written, the same way a payments feature gets routed to whoever owns PCI compliance before an engineer starts moving money. Recognizing that a ticket has crossed into CDS territory, and stopping to escalate rather than shipping a plausible looking first draft, is the actual skill being taught here.

The workflow (copy this).

Use this each time a ticket, story, or data model touches anything with "health," "care," "clinical," or "patient" in its name and you're not sure which bucket it's in.

Step 1, Ask the sorting question directly.
Does this data or workflow inform a decision about what happens to a specific patient's body, right now or in the near term clinical encounter? Write the answer down as one sentence before writing any code. If you can't answer confidently, treat it as clinical until someone who owns clinical safety review tells you otherwise, the cost of over caution here is a slower ticket; the cost of under caution is a patient safety incident.

Step 2, Identify the family and check for a mixed seam.
Which of the confirmed model families does this belong to? If it's clearly one of the administrative families (Utilization Management, Benefits Verification, Provider Network Management, etc.), confirm there's no clinical seam hiding inside it, a sync feeding a clinical display, a score a clinician reads, a data feed a decision depends on.

Step 3, If administrative, build it like any well engineered admin feature.
Normal review, normal test depth, normal release process. Don't gold plate an eligibility rule screen with clinical grade paranoia it doesn't need, that's wasted engineering effort that could go toward the features that actually carry that risk.

Step 4, If clinical or mixed, raise the bar explicitly before writing code.
Flag the ticket for the heavier review process your organization has for clinical adjacent work. Don't assume your normal PR reviewer is equipped or authorized to be the safety check, ask.

Step 5, Design the three state display before touching a component.
For every list, field, or summary a clinician will read: sketch what "confirmed empty," "unknown/never asked," and "error/stale/partial" each look like, and confirm they are visually and textually distinguishable. If your data model can't currently represent all three states, that's a data model gap to raise, not a UI problem to paper over.

Step 6, Write tests for the failure states, not just the happy path.
A partial sync. A timeout mid query. A null where data is expected. A stale data threshold being crossed. These are the actual test plan for clinical adjacent code, not an afterthought appended to CRUD tests.

Step 7, If the ticket asks for a recommendation, alert, or suggested action a clinician will act on, stop and escalate.
That's CDS territory. Route it to whoever owns clinical safety and regulatory review in your organization before writing logic. This is not a call an individual engineer makes alone.

Step 8, Document which bucket you decided on, and why, in the ticket or PR.
Future engineers touching this code, including you in six months, need to know it was deliberately classified, not accidentally left under reviewed.

Produce the artifact.

The artifact for this lesson is a one page triage memo for a specific feature request. Use a real or plausible ticket from your own work, or one of the model families above, and fill this out completely.

Pitfalls.

Pitfall 1: Treating "has the word health in it" as the sorting criterion
The tell: an engineer assumes every ticket in a Health Cloud org needs the heavy review process, or conversely assumes nothing does because "it's just Salesforce." Both are wrong, and the first wastes engineering capacity on genuinely low risk work while the second is how real risk slips through.
Fix: Always apply the actual sorting question, does it inform a bedside decision, right now, not the presence of health flavored vocabulary in the object or ticket name.

Pitfall 2: Collapsing "confirmed none" and "never asked" into one empty state
The tell: a list component renders identically whether the underlying query returned zero rows because nothing was ever recorded, or because a clinician explicitly documented "no known allergies." A reviewer has to go dig in the data to find out which one it is.
Fix: Model and display these as genuinely distinct states, per the three state display rule above. If the data model itself can't distinguish them, that's the actual bug to fix, not the UI.

Pitfall 3: A failed sync degrading silently into a shorter, plausible looking list
The tell: a medication list, allergy list, or observation feed has fewer entries than it should after an upstream sync error, but nothing on screen indicates that. It looks like a complete, current list.
Fix: Every clinical adjacent data feed needs an explicit, visible sync health indicator on the same surface the clinician reads, last successful sync time, and a loud failure state if the last attempt didn't complete cleanly. A shorter list must never be indistinguishable from a complete one.

Pitfall 4: Building a "helpful" scoring or alerting feature without recognizing it's CDS
The tell: a well meaning engineer notices a pattern in the data (a risk score trending up, a threshold being crossed) and adds a banner or notification suggesting the clinician take a specific action, shipped as a normal feature with normal review.
Fix: Any code that evaluates patient data and produces a recommendation or suggested action for a clinician is CDS territory the moment it does that, regardless of how small or well intentioned it started. Escalate before building, every time, this is not a judgment call an individual engineer makes solo.

Pitfall 5: Applying clinical grade paranoia to genuinely administrative work
The tell: a benefits verification screen or a provider directory admin panel gets the same heavyweight review process, exhaustive failure state testing, and escalation gating as a medication list, slowing down low risk work for no safety benefit.
Fix: Apply the sorting question honestly in both directions. Administrative healthcare work deserves solid, professional engineering, it does not need the clinical safety review bar, and over applying it burns capacity you'll want for the work that actually carries that risk.

Terms used.
Clinical workflow, a process where data directly informs a decision about what happens to a specific patient's body, at or near the point of care.
Administrative healthcare workflow, a process that supports the business of delivering care (paying for it, staffing it, scheduling it, tracking it, reporting on it) without itself being a bedside decision input.
Mixed model, a data model family that is administrative in ownership but contains a specific seam (a sync, a score, a display) that carries clinical weight and needs the corresponding review.
Clinical decision support (CDS), software that surfaces a recommendation, alert, or suggested action to a clinician in the moment of care; a regulatory weight category to escalate, not a category to build unilaterally.
CDS Hooks, a supported HL7 standard (version 2.0 confirmed in the Health Cloud integration surface) for triggering clinical decision support calls from within an EHR or clinical workflow.
The three state display rule, the requirement that "confirmed empty," "unknown," and "error/partial/stale" render as visually and textually distinct states everywhere a clinician reads data, because collapsing them turns a system failure into a false clinical fact.
Silent degradation, a failure mode where a partial or failed data fetch renders as a shorter, plausible looking result instead of announcing that something went wrong; the most dangerous UI failure in a clinical context because it looks correct.
Sync health indicator, an explicit, visible marker of when a data feed last succeeded and whether its last attempt failed, placed directly on the surface a clinician is reading rather than buried in a log.

Going deeper.

Read:
Review the Care Program Management and Clinical Data Model lessons in this guide (L03, L04) side by side and re sort every object named there using the sorting question in this lesson, confirm for yourself which objects are administrative scaffolding (enrollment, eligibility, program structure) versus clinical substance (encounters, conditions, medications, observations).
Read for the regulatory grounding this lesson deliberately defers, HIPAA posture, software as a medical device boundaries, and where clinical decision support sits under current regulatory frameworks.

Practice:
Take the full list of 40 plus data model names from L01/L03/L04 of this guide and sort every single one into Administrative, Clinical, or Mixed using the sorting question, without looking at the grouping given in this lesson first. Compare your list against this lesson's grouping and interrogate every disagreement, most of the learning is in figuring out why you sorted something differently.
Pick any list style UI component you've built in the past (in any domain, not necessarily health) and audit it against the three state display rule: does it currently distinguish "confirmed empty" from "unknown" from "error"? If not, sketch what it would take to fix.

Bridge to Lesson 8, Consent, PHI, and How the Sharing Model Expresses Care Relationships:
This lesson drew the line between clinical and administrative work and set the display and review bar that clinical adjacent code has to meet. Lesson 8 picks up the next layer of that same discipline: who is even allowed to see the data in the first place. Care team based sharing, the platform Consent Data Model, and the honest limits of what Salesforce enforces automatically versus what your team must configure and code, all of it sits on top of the clinical/administrative boundary this lesson taught you to recognize.


Part 12. Consent Phi And Sharing.

Consent, PHI, and How the Sharing Model Expresses Care Relationships.
The core four level Consent Data Model versus care team, based sharing, two different problems people constantly conflate, plus the v67 user mode change.

Tier: Advanced
Lesson handle: In a design review, draw the line between "may we contact this person" and "who can see this record" as two separate stacks with two separate owners, refuse to guess at the sharing mechanism in an unfamiliar org, and know why a PHI reading Apex class that compiled clean last year might silently change behaviour this year.

Intuition.

Picture a hospital's medical records department and its front desk as two entirely different rooms, run by two entirely different sets of rules.

The front desk keeps a binder of contact preferences: this patient agreed to receive appointment reminders by text but not by email; this patient's Spanish language authorization form is on file and signed; this one revoked marketing contact last spring. The binder answers exactly one question, may we reach out to this person, on this channel, for this purpose, and nothing about the binder decides who in the building is allowed to walk into the records room and read a chart.

The records room is a different problem. A badge system decides who gets through the door: the attending physician, the assigned nurse, the case manager on this patient's care team, yes. A physician two floors up who has never treated this patient, no, even though they carry a badge and work in the same hospital. The badge system doesn't care whether the patient wants a text reminder. It cares who is on the care team for this patient, and maybe also which wing, which department, which region the record belongs to.

Two rooms, two rulebooks, two people who own the keys. Health Cloud gives you an equivalent split: a consent model that governs whether you may contact someone, and a sharing model that governs who may see the record at all. New engineers on a clinical org routinely reach for consent logic to solve an access problem, or reach for sharing rules to solve a "should we text this person" problem. The two systems are not interchangeable, and this lesson exists mostly to stop you from wiring them together by accident.

What's actually happening.

The consent stack is core platform, not Health Cloud specific.

The first thing to unlearn: there is no Health Cloud only consent object model. Consent in a Health Cloud org runs on the core Salesforce Consent Data Model, the same one available to any org, health related or not. Health Cloud doesn't reinvent it; it configures and relies on it. That matters practically: when you need to understand the mechanics, how consent records are structured, how they relate to contact points, how authorization forms version, the authoritative reference is the platform layer, not the health domain layer. This guide will tell you the shape of the thing; for the mechanics, go read salesforce platform development.

The model operates at four distinct levels, and the level is the first design decision you make whenever a consent requirement shows up:
Global consent, the broadest grant or denial, not scoped to any particular channel or purpose.
Engagement channel consent, consent scoped to a category of channel (say, all electronic communications versus all phone contact), broader than a single address or number.
Contact point consent, consent scoped to one specific contact point: this email address, this phone number, this mailing address.
Data use purpose, consent scoped to why the data would be used, independent of channel, marketing versus care coordination versus billing, for instance.

Notice what these four levels are answering, together: not "can we see this person's chart" but "assuming we already have legitimate access to this person's data, are we allowed to act on it in this particular way, through this particular channel, for this particular reason." Consent is a permission to act outward, not a permission to look.

The confirmed object that sits at the channel type layer is ContactPointTypeConsent, it holds consent scoped to a type of contact point, such as email versus SMS versus voice. That's the one piece of concrete object naming this guide will assert with confidence, because it's the one that was directly confirmed against Salesforce's own documentation. Do not assume every level above has an equally clean, equally confirmed object name, some plausible candidates exist on the core platform (objects that represent a specific authorization form grant, or a specific data use purpose record) but which object Health Cloud's own consent flow actually threads through was not verified here, so this guide is not going to hand you a name it can't stand behind. If you need the exact object for a level other than contact point type consent, check the current Salesforce Help documentation for your API version before you build against it.

Authorization forms carry two features worth knowing by name, because they show up constantly in real intake and enrollment work:
Is Signature Required, a flag on the authorization form indicating whether a signature is mandatory before the consent it grants is considered valid. This is how a "verbal consent noted, signature pending" state and a "fully executed" state get distinguished in the data.
Multiple text versions per form, an authorization form isn't one fixed block of legal text. It supports multiple versions, so the same logical form can carry different wording for different languages, different regions, and different situations (a general care coordination consent form reads differently than a research participation one, even if both are "authorization forms" in the abstract).

Consent is a model, not an enforcement engine.

This is the single most important sentence in this lesson, and it is worth resisting the urge to skim past it: nothing confirmed here says that a consent record automatically stops anything from happening. No verified source says that a ContactPointTypeConsent record with a "denied" status will silently block an email send, filter a report, or gate an API read. Salesforce gives you a place to record that a patient declined SMS contact. It does not, as far as anything here can confirm, make that recording load bearing on its own. If a text message goes out anyway, the consent record didn't fail, the code that was supposed to check it, and didn't, failed.

Treat the consent model the way you'd treat a well organized filing cabinet: it holds the facts faithfully, in a structure smart people designed for exactly this purpose, and it is completely inert until a person or a piece of code opens the drawer and reads what's in it. Any outbound messaging feature you build, a batch reminder job, a flow that fires an SMS, an integration that syncs a mailing list to an external vendor, has to explicitly query consent before it acts. That check is your application's responsibility, every time, in every code path that sends something to someone. There is no ambient guarantee sitting underneath it.

Care team, based sharing is the other stack entirely.

Now the records room problem. Health Cloud's documented pattern for who can see a patient record is care team, based sharing: visibility is limited to the people assigned to that patient's care team, and that base grant is layered with record level sharing rules that further partition access by facility, region, or business unit. A care team member isn't necessarily an employee logged into your org with a license, the pattern explicitly includes internal Salesforce users, external providers who may or may not have full platform access, and relatives or other non clinical people with a legitimate stake in the patient's care.

Here is where this guide is going to deliberately stop, and you should notice why. It would be easy, and wrong, to tell you "care team sharing works via Apex managed sharing" or "there's a CareTeamMember Share object with a reason code" or any other specific mechanism. None of that was verified. The behavior, care team members get access, others don't, absent a signed off source describing exactly how, is as far as confirmed research goes. The implementation could be Apex managed sharing, it could be a sharing set, it could be something else entirely, and it may differ by release or by which parts of the object model you're using. Anyone who states the mechanism to you with confidence, including a study guide, should be treated with suspicion unless they can point at the current Salesforce Help page or Apex reference for your API version.

What this means for you in practice: before you build anything that depends on how care team sharing actually propagates access, go find out empirically, in your own org, at your own API version. Create a test care team, add and remove members, and watch what actually changes in the sharing UI or in a style check. Don't design around an assumption you read somewhere. This is not a minor caveat, a sharing mechanism you got wrong doesn't fail loudly. It fails as a patient record silently visible to someone who shouldn't have it, or invisible to a care team member who needs it, and you find out from an incident, not a test failure.

The same caution applies to a naming question that looks trivial but isn't: whether CareTeam and CareTeamMember are standard objects, managed package objects, or both. Secondary sources casually list "CarePlan, Condition, CareTeamMember, Goal" together in a way that looks like it's mixing legacy managed package naming with modern standard object naming, exactly the trap Lesson 1 warned about. Do not assume either object is standard, managed package only, or safely interchangeable with CareProgramTeamMember (the confirmed Care Program Management object from Lesson 4) until you've checked the object reference for your org's actual configuration. They may be related concepts wearing similar names, or they may be the same thing under two doors, verify before you build a data model on the assumption either way.

A note on that diagram: the entity names for authorization form related objects (AUTHORIZATION FORM GRANT, AUTHORIZATION FORM VERSION) are drawn schematically to show the shape of the relationship, a form with multiple versions, a grant that points at a specific version, a signature required flag on the version. They are not asserted here as the literal API names of Health Cloud's consent objects; verify actual names against current documentation before referencing them in code or a design doc.

Watch consent get checked in application code.

Here's the shape of what a responsible outbound message path looks like, in sequence, not because this guide is naming a specific API to call, but because the order of operations is the part worth internalizing: access is established first, consent is checked second, and the send only happens if both hold.

The point of drawing it this way: access control (top half) and consent checking (bottom half) are two separate queries against two separate models, and the code has to do both, in this order, every time. A batch job that only checks sharing and assumes consent because "the record was visible" will happily text someone who opted out. A batch job that only checks consent and skips the sharing question could leak into records the running context was never supposed to touch in the first place. Neither shortcut is safe.

The v67 user mode change lands directly on this material.

Summer '26, API version 67.0, changed something that sits underneath everything in this lesson: SOQL, SOSL, DML, and Database methods now default to user mode, meaning they enforce the running user's field level security and object permissions instead of running with elevated system mode access by default. The old escape hatch for opting into enforcement, is removed in v67.0 and later, the replacement is.

Why this belongs in a consent and sharing lesson specifically: both of the stacks above are enforced through the platform's permission and sharing layer, and that enforcement is exactly what user mode governs. Apex written before v67, especially anything that reads PHI bearing fields, may have been relying, often without anyone realizing it, on system mode defaults to read past field level security restrictions that a running user wouldn't otherwise have. Recompile that same code at API 67.0 or later and it starts honoring the running user's actual FLS and object permissions, which can mean fields silently return null, records silently vanish from a query, or a batch process silently processes fewer rows than before. Nothing crashes. Nothing throws. The behavior just changes, quietly, on a code path that touches protected health information.

Treat any org's migration to API 67.0+ as a mandatory audit point for every piece of Apex that reads clinical or consent data: find every reference and replace it with, and, more importantly, find every SOQL/SOSL/DML statement that was implicitly relying on system mode and decide, deliberately, whether it should now run in user mode (respecting the running user's care team based sharing and FLS) or explicitly (bypassing it, which for PHI adjacent code should require a very good, very documented reason).

The workflow (copy this).

When a requirement lands that touches a person's data, work it in this order:
Classify the question first. Is this "who can see the record" or "may we act on the record toward this person"? Write the answer down before writing any code, the two questions have different owners, different objects, and different failure modes if you get them mixed up.
For an access question: identify the care team assignment path and any layered sharing rules (facility, region, business unit) that apply. Do not assume the underlying mechanism. Go verify it empirically in the target org, create a test scenario, add/remove a care team member, and observe what actually changes.
For a consent question: identify which of the four levels applies (global, channel, contact point, or data use purpose), and check the current object reference for the object that governs that level in this org's configuration. Only rely on ContactPointTypeConsent as confirmed for channel type consent; verify anything else.
In code that acts outward (sends, syncs, exports): explicitly query consent before acting. Never assume a consent record is enforced by the platform on your behalf.
Before deploying to or recompiling on API 67.0+: audit every PHI touching query for (replace with ) and for implicit system mode reliance, and decide deliberately, per statement, whether user mode or explicit system mode is correct.
When in doubt about either stack, name the uncertainty out loud in the design doc or PR description, rather than asserting a mechanism you haven't verified. "Sharing mechanism confirmed by testing in sandbox X" is a stronger sentence than "care team sharing uses Apex managed sharing" stated from memory.

Produce the artifact.

Write a one page access versus consent map for one real or hypothetical patient facing feature (a reminder system, an outreach campaign, a portal record view, anything with both a "who sees it" and a "may we contact them" dimension). The page should have two columns:
Left column, access: who needs to see this record (roles, care team relationships), what layering (facility/region/business unit) applies, and, critically, a line that says "sharing mechanism verified by: empirical test you actually ran, or 'not yet verified, do before building'."
Right column, consent: which of the four consent levels governs the outward action, which object you're checking against (with a note on whether it's confirmed or needs verification), and the exact point in the code path where the check happens.

Below the two columns, write the sequence of a single outbound action (a reminder send, a portal notification) as a numbered list showing access check then consent check then act, matching the sequence diagram above. If you can't fill in every line honestly, if "sharing mechanism verified by" would have to say "assumed", that gap is the artifact's real output. It tells you exactly what to go test before you write the feature.

Pitfalls.
Treating a consent record as if it enforces itself. A "denied" consent status sitting in the database does nothing until a specific line of code queries it and branches on it. Every outward acting code path needs its own explicit check.
Reaching for consent logic to solve an access problem. "This patient hasn't consented to data sharing" is not the same fact as "this user shouldn't see this record." Consent governs outward action; sharing governs visibility. Using one to patch the other leaves the actual gap open.
Asserting a specific sharing mechanism you haven't verified. Confidently telling a teammate "it's Apex managed sharing" or naming a specific Share object or reason code, when you got that from a blog post or half remembered training, is worse than saying "I don't know, let me check the org." The former can pass code review and still be wrong.
Assuming CareTeamMember and CareProgramTeamMember are the same object, or that either is definitely standard versus managed package. They look similar, they sound similar, and conflating them in a data model produces integrations that silently write to the wrong place.
Shipping PHI reading Apex through an API 67.0+ recompile without an audit pass. The code doesn't error. It just starts respecting FLS it used to bypass, and the first sign of a problem is usually a support ticket about missing data, not a failed deployment.
Assuming the Health Cloud BAA covers every place PHI might end up. This lesson doesn't cover that ground in detail, see Lesson 9 and healthcare telehealth engineering, but the instinct to assume broad coverage is the same instinct that causes people to over trust the consent and sharing stacks. Verify scope; don't assume it.

Terms used.
Consent Data Model, the core Salesforce object model for recording whether a person has agreed to be contacted, on what channel, and for what purpose. Not Health Cloud specific; Health Cloud configures and relies on it.
Global consent, the broadest consent level, not scoped to a specific channel or purpose.
Engagement channel consent, consent scoped to a category of channel (e.g., all electronic communication), broader than one specific address or number.
Contact point consent, consent scoped to one specific contact point (a given email address or phone number).
Data use purpose, consent scoped to why the data would be used (marketing, care coordination, billing), independent of channel.
ContactPointTypeConsent, the confirmed core platform object holding consent at the channel type level.
Authorization form, a consent instrument that can carry an "Is Signature Required" flag and multiple text versions for different languages, regions, and situations.
Care team, based sharing, the Health Cloud pattern where record visibility is limited to a patient's assigned care team, layered with record level sharing rules by facility, region, or business unit. Mechanism unverified in this guide, determine empirically per org.
Care team member, a person granted access via care team assignment; may be an internal Salesforce user, an external provider, or a relative, not necessarily someone with full platform access.
User mode (API v67.0+), the new default execution mode for SOQL, SOSL, DML, and Database methods, enforcing the running user's field level security and object permissions., the SOQL clause that replaces the removed in API v67.0 and later, to explicitly enforce user mode access on a query.
System mode, execution mode that bypasses the running user's permissions; the historical Apex default, still available but no longer the default at v67.0+, and something PHI adjacent code should use only deliberately and with documented justification.

Going deeper.
The consent model's mechanics, object relationships, setup, and how it's configured across the platform generally, belong to salesforce platform development; this lesson only teaches the shape as it appears in a clinical org.
The regulatory weight behind why consent and access control matter this much for PHI specifically, HIPAA obligations, breach consequences, the compliance posture around BAAs, belongs to healthcare telehealth engineering.
For how CareProgramTeamMember fits into the Care Program Management model (the confirmed object, distinct from the unverified CareTeamMember question raised here), see L04.
For the audit and retention layer that sits alongside access control, Event Monitoring, Field Audit Trail, FieldHistoryArchive, HistoryRetentionPolicy, see L09.
For the broader judgment call of when Health Cloud's patterns are the right tool at all, see L10.


Part 13. Audit Retention And Volume.

Audit, Retention, and Operating a Clinical Org at Volume.
BAA as precondition, Shield encryption, Event Monitoring, and Field Audit Trail with FieldHistoryArchive and HistoryRetentionPolicy.

Tier: Advanced
Lesson handle: salesforce health cloud/L09 audit retention and volume

Intuition.

Think about what a hospital does with a paper chart. The chart itself is locked in a records room, that's encryption at rest. Who's allowed to pull the chart is a badge policy, that's field level access control. Every time someone actually opens the chart, a sign out sheet gets a new line, that's audit logging. And the hospital doesn't keep every sign out sheet forever in the front office; after a while, old sign out sheets get boxed up and moved to an off site archive, still retrievable if a lawyer asks, but no longer sitting on the desk, that's retention.

Health Cloud's compliance story is exactly this stack, built out of platform pieces that already exist for every Salesforce org, not health specific magic. The mistake engineers make is treating "we signed a BAA" as the finish line. A BAA is the permission slip that lets PHI walk in the door. It says nothing about whether the room behind the door is locked, whether someone's watching who goes in, or whether there's a record of who touched what. Those are three separate systems you have to actually configure: Shield Platform Encryption for the lock, Event Monitoring for the watcher, and Field Audit Trail for the sign out sheet. This lesson is about those three systems, and about the one piece, Field Audit Trail's archival behavior, that engineers reliably under plan, because the sign out sheet doesn't stay on the desk forever, and if you build a "what changed" screen assuming it does, that screen quietly breaks the day the data ages out.

What's actually happening.

HIPAA is shared responsibility, not a checkbox. Salesforce will sign a Business Associate Agreement (BAA) covering Health Cloud, and that BAA has to be in place before PHI enters the org, it's a precondition, not a formality you can backfill. But the BAA only establishes that Salesforce, as a vendor, accepts its share of HIPAA obligations for the platform capabilities it's attesting to. It does not mean the org is compliant the moment the BAA is signed. Whether the org is actually compliant depends on how you configure sharing, encryption, field level security, audit logging, and retention on top of that platform, the obligations themselves (what HIPAA actually requires, the Security Rule's specific safeguards, breach notification timelines) belong to, not here. What belongs here is the mapping: for each obligation category, which platform control you actually turn on to satisfy it, and where the gaps are if you don't.

Encryption at rest is a baseline you get, not a feature you configure per field. The underlying database is encrypted at rest as part of the platform. That's table stakes and it's not selective, it doesn't let you say "encrypt this diagnosis field but not that demographic field." If you need field level encryption of specific PHI fields, the kind of granular control where a diagnosis code or a clinical note field is encrypted independently and only decrypted for authorized access, that requires Shield Platform Encryption, a separate licensed add on. And Shield encryption is not free of tradeoffs: encrypted fields have real constraints on filtering, sorting, and search. You cannot treat an encrypted field the way you treat a plain one in a report filter or a SOQL WHERE clause the same way, and list views, some search features, and certain automation patterns behave differently against encrypted data. The lesson here isn't "always encrypt everything", it's that encryption is a design decision with query shape consequences, made per field, and it has to be made deliberately for the specific fields that actually carry PHI, not applied as an afterthought once the object model is built.

Event Monitoring answers "who did what, from where, when." This is the watcher at the door. It's the platform capability that gives you visibility into user activity, logins, record views, report exports, API calls, the access pattern side of compliance. If an auditor or a security incident asks "did anyone outside the care team look at this patient's record, and from what location," Event Monitoring is the system built to answer that. It's a different concern from Field Audit Trail: Event Monitoring is about access, Field Audit Trail is about change. A clinical org needs both, because "who looked" and "what got edited" are different questions with different answers.

Field Audit Trail is the piece that gets under planned, and here's the actual lifecycle. Plain Field History Tracking, the non Shield baseline every org has some version of, tracks a limited number of fields per object and keeps that history for a limited time before it's just gone. Field Audit Trail, a Shield add on, raises the ceiling to up to 200 tracked fields per object and, critically, changes what happens to old history: instead of disappearing, it's archived into a big object called FieldHistoryArchive.

That archival behavior is governed per object by a HistoryRetentionPolicy, and the defaults matter a lot if you don't override them: history is archived out of the standard History related list after 18 months in production and after just 1 month in sandbox, and once archived, that data is retained for 10 years by default, though the retention window is configurable anywhere from 0 to 10 years per object. The part that trips people up: once a change record is copied into FieldHistoryArchive, it's removed from the object's History related list. It isn't deleted, it's still queryable, it's still there for compliance purposes, but it is no longer sitting in the place your Lightning page layout shows by default. If you built a "what changed on this record" panel that just renders the standard History related list, that panel silently goes blind on anything older than the retention policy's cutoff, and nobody notices until an auditor or a clinician asks about a change from two years ago and the UI shows nothing.

This is why any "what changed" experience in a clinical org has to be built with the archive in mind from day one, not bolted on later when someone discovers the related list has a horizon.

What this lesson will not do is invent numbers that weren't verified. There is no confirmed platform limit on total records per object, no confirmed detail on how big objects behave under heavy query load, no confirmed word on whether skinny tables apply to any of this, and no confirmed throughput figures for Data 360 ingestion into a clinical org. Where a source didn't give a number, this lesson says so instead of guessing, because a made up ceiling is worse than no ceiling, it gives you false confidence in a capacity plan that was never actually verified.

Obligation to control mapping, with the gaps named.

The three red boxes are the ones worth staring at. Each one is a place where an engineer who stops at "we have the control" is still exposed. A BAA without configured sharing and FLS is a permission slip nobody used. Shield encryption without a plan for its filter/sort/search constraints is a feature nobody can query. Field Audit Trail without an archive aware UI is history that technically exists but that nobody can see.

The lifecycle of a single tracked field change.

Notice the branch point: the moment a change record is copied into FieldHistoryArchive, it disappears from the related list your page layout renders by default. That's not a bug, it's the archive doing its job, but it means the related list was never a complete picture of "everything that ever changed," only a recent window of it. Anything that needs the full picture has to go looking in both places.

How HistoryRetentionPolicy governs the archive, per object.

The relationship worth internalizing: HistoryRetentionPolicy isn't one global setting, it's per object. A ClinicalEncounter object and a CareProgramEnrollee object can have different archival timing and different retention windows. That means a "what changed" experience that spans multiple objects can't assume one uniform archive horizon, it has to check the policy for each object it's showing history from.

The workflow (copy this).

This is the sequence for standing up the audit and retention layer on a clinical org, in the order the pieces actually depend on each other.
Confirm the BAA is signed and covers the systems you intend to put PHI into. Do this before any PHI bearing record is created, not after. Treat it as a hard gate on go live, not a paperwork item running in parallel with development.
Inventory which fields actually carry PHI. Not "which objects", which fields. A ClinicalEncounter record might have a dozen fields and only three are PHI in the sense that matters for encryption decisions.
Decide, field by field, whether platform baseline encryption at rest is sufficient or whether the field needs Shield Platform Encryption. For each field you put behind Shield encryption, check how your org actually queries that field today, reports, list views, SOQL filters, search, because Shield's filtering/sorting/search constraints will change how those have to work.
Turn on Event Monitoring and decide who's actually watching it. Logging access without a defined review cadence or alerting is audit theater, the data exists but nobody's looking at it until after an incident, when it's forensics instead of prevention.
Decide which fields need Field Audit Trail versus plain Field History Tracking. You have up to 200 tracked fields per object with Field Audit Trail, that's generous, but it's not infinite, so this is a real prioritization decision, not "just track everything."
Set the HistoryRetentionPolicy per object deliberately, don't leave every object on the default. The default (archive after 18 months production / 1 month sandbox, retain 10 years) is a reasonable starting point, but a clinical org may have regulatory or contractual retention requirements that push some objects longer or shorter within the 0, 10 year configurable window.
Build any "what changed" UI against both the History related list and the FieldHistoryArchive big object, not just the related list. If a clinician or auditor needs to see a full change history for a record, and that record is older than the archival window, a UI that only queries the related list will show an incomplete, and silently incomplete, picture.
Document the obligation to control mapping for your specific org, the way the flowchart above sketches it generically. Where you have a gap, a control that exists but isn't fully configured, a field that should be encrypted but isn't yet, write it down as a known gap, not as a silent assumption someone will eventually trip over.

Produce the artifact.

Write a short internal reference doc, this is the artifact a real team would actually keep, with three sections:

Section 1: PHI field inventory. A table: object name, field name, is it PHI, is it Shield encrypted, is it Field Audit Trail tracked. This is the thing an auditor will ask for, and it's also the thing that keeps a growing data model honest as new objects and fields get added.

Section 2: Retention policy per object. A table: object name, archive after window, retention years setting, and a one line reason if it deviates from the 18 month/10 year defaults. This is what makes "why does this object retain history for 7 years instead of 10" answerable in thirty seconds instead of an archaeology project.

Section 3: Known gaps. An honest list of every place the obligation to control mapping isn't fully closed yet, a field that's PHI but not yet Shield encrypted, an object with Field Audit Trail on but no one reviewing the Event Monitoring data tied to it, a "what changed" screen that still only reads the related list. This section is the point of the exercise. A compliance posture that pretends to have no gaps is less trustworthy than one that names them plainly, because named gaps get fixed and hidden ones get discovered during an incident.

Pitfalls.
Treating the signed BAA as proof of compliance. It's a precondition that lets PHI enter the org legally. Whether the org's actual configuration, sharing, field level security, encryption, audit, retention, is compliant is a completely separate and ongoing question.
Assuming database encryption at rest covers your field level encryption needs. It covers the database, uniformly. If you need a specific diagnosis or note field encrypted with its own access controls, that's Shield Platform Encryption, a distinct add on with distinct constraints.
Turning on Shield Platform Encryption on a field without checking what already filters, sorts, or searches on it. Reports, list views, and some automation can behave differently against encrypted fields. Discovering this after a report silently stops working is a bad way to find out.
Building a "what changed" panel that only reads the standard History related list. The related list has a horizon, production defaults to 18 months, after which the data has moved to FieldHistoryArchive and the panel goes quietly, invisibly incomplete.
Assuming the default HistoryRetentionPolicy is right for every object without checking. It's a sensible default, not a regulatory requirement. Some objects in a clinical org may need longer or shorter retention for reasons specific to that object's role.
Confusing Event Monitoring with Field Audit Trail. One tells you who accessed a record; the other tells you what changed on it. A clinical org needs both, and they answer different questions in an incident review.
Quoting a specific record count ceiling, a big object query characteristic, or a Data 360 throughput number as if it were confirmed. None of these were verified for this guide. If a capacity question comes up, say plainly that the number isn't confirmed rather than estimating one that sounds plausible.
Treating "we have Field Audit Trail turned on" as equivalent to "we have an audit trail." Turning it on without deciding which fields matter, without setting retention policy deliberately, and without building UI that actually surfaces the archive, gets you a feature that's technically active and practically useless during an actual audit.

Terms used.
BAA (Business Associate Agreement): the contract Salesforce signs that accepts its share of HIPAA obligations for a covered product; a precondition for PHI entering the org, not proof the org is compliant.
Shield Platform Encryption: a licensed Salesforce add on providing field level encryption of specific fields, distinct from platform baseline encryption at rest, with constraints on filtering, sorting, and search of encrypted fields.
Event Monitoring: platform capability that logs user activity, logins, record views, exports, API calls, answering who accessed what, from where, and when.
Field History Tracking: the non Shield baseline capability for tracking changes to a limited number of fields per object, without the extended retention or archival behavior of Field Audit Trail.
Field Audit Trail: a Shield add on that extends field history tracking to up to 200 fields per object and archives aged out history into FieldHistoryArchive under a configurable HistoryRetentionPolicy.
FieldHistoryArchive: the big object that Field Audit Trail archives field change history into once it ages out of the standard History related list.
HistoryRetentionPolicy: the per object configuration governing when field history is archived out of the related list (default 18 months production, 1 month sandbox) and how long archived data is retained (default 10 years, configurable 0, 10 years).
Big object: a Salesforce data storage type built for very large volumes of data, used here as the storage layer for FieldHistoryArchive. (No specific capacity or query performance figures for big objects are confirmed in this guide.)

Going deeper.
The regulatory content behind "HIPAA", what the Security Rule actually requires, breach notification obligations, the required versus addressable safeguard distinction, belongs to, not to this platform focused lesson. Go there for the compliance obligations themselves.
Shield Platform Encryption's behavior and general platform security posture, including the broader Apex user mode by default change relevant to any code reading PHI, is covered in.
For how consent and care team based sharing shape who can even see a record in the first place, the access control layer this audit and retention layer sits on top of, see L08 Consent, PHI, and How the Sharing Model Expresses Care Relationships.
For the broader question of when Health Cloud's audit and retention machinery is worth adopting versus building the same guarantees on core objects, see L10 Health Cloud or Core Objects: Making the Call and Owning It.


Part 14. Health Cloud Or Core Objects.

Health Cloud or Core Objects: Making the Call and Owning It.
The genuine adopt or build tradeoff, sequencing by reversibility, and the three architect judgments that decide whether the org survives its own choices.

Tier: Architect Lesson handle: Write an adopt or build decision memo for a hypothetical clinical adjacent product, sequence the rollout by reversibility with the BAA scope gating the integration topology, and draw the boundary line for any part of the model you extend rather than adopt wholesale.

Intuition.

Imagine you're a general contractor and a client asks you to build a commercial kitchen. You have two paths. You can buy a prefabricated modular kitchen unit, walls, hoods, plumbing, electrical, health code compliance all pre solved by a manufacturer who ships thousands of these, and bolt it into your building. Or you can frame it yourself from raw lumber, run your own gas lines, and get your own inspector sign off.

The prefab unit is obviously faster and safer if you're building a kitchen. It is obviously the wrong choice if what you're actually building is a nail salon that happens to want a small break room sink. Nobody would frame a custom kitchen from scratch for a break room sink, and nobody would buy the industrial modular kitchen for a nail salon either. The mistake isn't picking the wrong answer, it's not asking the question. Teams default to "we're in Salesforce, so obviously Health Cloud" or "we're not a hospital, so obviously build it ourselves," without ever pricing out what each path actually costs and what it locks them into.

This lesson refuses that default. It gives you the actual axes the decision turns on, data exchange, PHI exposure, domain breadth, existing investment, and then, because picking the model is only the first move, it gives you the order to build in so that every step you take is the cheapest one to undo if you're wrong. You'll close by learning to spot the failure mode that looks like a compromise but is actually the worst of both options: a hybrid model with no written boundary, where nobody can say with confidence which fields are governed by the standard object's assumptions and which are just custom columns wearing a clinical object's name tag.

What's actually happening.

The two things being decided are not the same decision.

"Should we adopt Health Cloud" and "should we hold PHI at all" are two separate questions that get collapsed into one conversation constantly, and collapsing them is where teams go wrong. A product can be clinical adjacent, scheduling, care coordination logistics, provider directories, without ever touching a diagnosis code, a lab result, or a medication. A product can also be undeniably clinical and still choose to keep PHI out of Salesforce entirely, storing only pointers and letting a dedicated system of record hold the sensitive payload. Health Cloud's data model, the Clinical Data Model in particular, exists to make FHIR aligned clinical data easy to represent inside Salesforce. If your product's honest shape doesn't require that, adopting the domain models buys you objects, page layouts, and vocabulary you don't need, and it buys you the operational weight of protecting a category of data you didn't have to bring in house.

So the first move in any adopt or build conversation is naming, out loud, whether this product actually needs to hold protected health information as a system of record, or whether it's adjacent, touching health workflows, patient facing UX, or provider relationships without being the authoritative store for clinical facts.

What adoption actually buys you.

Health Cloud (branded Agentforce Health, still the same underlying platform and API surface) earns its cost in a specific, narrow set of situations, and being honest about how narrow that set is matters more than being enthusiastic about the product.

You are exchanging clinical data with EHRs, payers, or health information exchanges. This is the strongest signal by a wide margin. The Clinical Data Model is built to align with FHIR v4.0 (R4) and supports HL7 v2.3 message types, objects like ClinicalEncounter, HealthCondition, MedicationRequest, AllergyIntolerance, and DiagnosticSummary exist specifically to be shaped like the FHIR resources that EHR systems already speak. If your integration story is "receive clinical facts from an external system, hold them, surface them to a case worker or care coordinator," you are the target user of this model. Building your own version of a FHIR shaped clinical object set, getting the resource boundaries, the coding system fields, and the reference relationships right, is a multi year standards tracking effort that a small platform team should not take on as a side project.

You need more than one shipped domain, not just one object. Health Cloud ships around 40 named data models across roughly 80 objects, Clinical, Care Program Management, Utilization Management, Provider Network Management, Medication Management, and more. If your product genuinely spans two or three of these, say, care program enrollment and clinical encounter history and provider network data, the value compounds, because the domains are designed to reference each other (a CareProgramEnrollee sitting alongside clinical history on the same Person Account, surfaced together on a configured Enhanced Health Timeline). If you only need one narrow slice of one domain, that compounding value mostly evaporates and you're paying for the other 39 models you'll never touch.

Prebuilt MuleSoft Direct integration apps match your real sources. Salesforce documents a specific, named list of integration apps, bulk EMR data ingestion, C CDA document extraction, CDS Hooks based EMR workflow integration, FHIR Subscription for utilization management, athenahealth's integration client, QHIN integration, and others. If the system on the other end of your integration is one this list already targets, you are buying a maintained mapping instead of hand rolling one, and you inherit fixes when the vendor's API changes instead of owning that maintenance yourself. If your actual source is a bespoke internal system or a EHR vendor with no app on that list, this advantage disappears, you'd be writing custom integration code either way, on top of either object model.

Hiring and model longevity matter to you. A domain model that a large ecosystem of admins, consultants, and ISVs already knows how to configure is a real asset when you need to staff a team or hand the org to someone else later. Object names, field names, and API contracts in the Clinical and Care Program data models have stayed stable through the entire 2025, 2026 rebrand, the branding churned, the schema didn't. That stability is itself a hiring and longevity signal: you're not betting on a model that might be pulled out from under you.

Your clinical UI needs are close to what ships. The Patient Card is configured from the Health Cloud Lightning Admin app, and the Enhanced Health Timeline is a drop in Lightning component where you choose which objects appear. If a configured 360 view of a patient, care team, conditions, medications, encounters, timeline, is close to what the product needs, you are assembling from parts that already exist. If your UI vision is a fundamentally different shape (a kanban board, a map based provider directory, a consumer facing app with no admin configured record page at all), the configuration surface stops being a shortcut and starts being something you're fighting.

What building on core objects actually buys you.

The pull toward "just use standard Account, Contact, Case, and Custom Objects" is not laziness when it is grounded in one of these honest conditions.

The product is health adjacent, not clinical. A scheduling tool for physical therapy appointments, a provider review directory, an internal tool for tracking credentialing paperwork, none of these need a FHIR aligned clinical model. Modeling a Contact as a patient and a Case as an appointment request is not a compromise; it is the correctly sized solution, and reaching for Health Cloud's Clinical Data Model here is over fitting the tool to a fantasy of the product's future rather than its actual shape today.

You hold no PHI and can credibly keep it that way. This is a design commitment, not just a current state observation, it has to be true by architecture (no field anywhere stores a diagnosis, a lab value, a medication, a mental health flag) and defensible under audit, not just true today by accident. If a product is credibly PHI free, none of Health Cloud's PHI shaped protections, the domain objects, the FHIR alignment, the care team sharing pattern, are buying you anything, because there's nothing sensitive for them to protect.

The domain models you'd depend on are the ones whose behavior is unverifiable. This is the honest, uncomfortable version of "build it yourself": sometimes the reason to avoid a standard object isn't that core objects are better, it's that you cannot get a straight answer on how the standard model actually behaves, and shipping a clinical adjacent feature on a mechanism you can't verify is worse than shipping something simpler you fully understand. Concretely, in this domain: the exact sharing mechanism behind care team based visibility is not documented anywhere verifiable, and neither is the full Integrated Care Management object inventory. If your feature's correctness would depend on exactly how CareTeam access propagates, or on objects like CarePlanTemplate or CareGoal whose fields were never confirmed, you are building on sand no matter how official the object names sound. Build the narrower, verifiable thing on core objects instead, and revisit the domain model once its behavior is confirmed through direct testing in your own org or an authoritative source you can point to.

Existing managed package investment dominates migration cost. Some orgs already have years of business logic, reporting, and integration wired to the legacy managed package (the HealthCloudGA namespace), the older pattern where a patient is an Individual (Account plus Contact) with a Care Plan lookup to a Case record. Salesforce has moved feature development away from that package toward standard objects, but nothing confirmed says the package is deprecated or gives it an end of life date, do not claim otherwise, and do not let a migration plan assume a retirement clock that hasn't been set. If ripping out that investment costs more than the standard model would ever save you, staying is a legitimate engineering call, made with eyes open, not inertia dressed up as a decision.

Deciding: the tree.

Read the tree as a series of refusals, not a single yes/no gate. The right hand branches keep asking "but is the specific thing you'd depend on actually solid," because the failure mode this lesson cares about most isn't picking Health Cloud when core objects would do, it's adopting the name of a domain model while depending on behavior nobody can confirm.

Sequencing by reversibility.

Once you've made the adopt or build call, the order you execute in matters as much as the call itself, because some of these steps are cheap to undo and some are effectively permanent. The rule: do the reversible, information gathering steps first, and let their answers gate the expensive, hard to reverse steps later.

The load bearing edge in that diagram is the dotted one: BAA scope confirmed in step 1 gates the integration topology in step 6, not the other way around. Teams get this backwards constantly, they build the ingestion pipeline into Data 360 first because it's the interesting engineering problem, and only afterward ask legal whether PHI is allowed to land there under the existing agreement. By the time that question gets asked, there's a working pipeline and political pressure to find a way to say yes. Ask the question when the answer costs you nothing to hear, which is before you've built anything that depends on it.

Notice, too, that the FHIR aligned model toggle sits in the middle of the sequence, not at the start. It's tempting to flip it early because it feels foundational, but you don't actually know you want it until you've made the adopt or build call in step 3. And because the exact enablement path, prerequisites, and reversibility of that toggle were not confirmed by any source available here, treat step 4 as a hold point: get the actual mechanics confirmed against your own org or an authoritative source before you flip it, not after.

The hybrid failure mode.

The single most common way this decision goes wrong isn't picking build when you should have adopted, or adopting when you should have built. It's doing both, silently, on the same object, extending a standard Health Cloud object with a pile of custom fields until nobody can say anymore which parts of the record are governed by the platform's clinical semantics and which parts are just custom columns that happen to live on a clinical sounding object. This is worse than either pure option because it inherits the compliance surface of the standard object (PHI protections, FHIR alignment expectations, whatever downstream integration assumes about that object's shape) while behaving, in the parts that matter to your product, like an undocumented custom system that nobody wrote down.

The fix is not "never extend a standard object", extension is normal and expected, and Health Cloud's own domain models assume you will layer program specific fields onto CareProgramEnrollee or facility specific fields onto HealthcareFacility. The fix is that every extension gets a written boundary: a short document, living next to the object, that states which fields are platform governed (don't touch, their meaning is defined by the dev guide and whatever integration reads them) and which are product owned (yours, document their meaning yourself, and put someone's name on who may add the next one). Refuse to ship the alternative, a standard object silently grown a dozen custom fields deep with no line drawn anywhere, because six months later nobody on the team, including the person who wrote it, will be able to answer "is this field part of the clinical model or did we just bolt it on."

The workflow (copy this).

Step 1, Name the product's actual relationship to PHI.
Write one sentence: "This product holds / does not hold protected health information as a system of record." If you wrote "does not hold" but can't explain, in one more sentence, why that will stay true as the product grows, you don't have an answer yet, you have a hope. Go get the real answer before continuing.

Step 2, Run the adopt or build tree above against your actual scope.
Answer each question in the tree with a citation, not a guess: which data model objects, which integration app, which confirmed fact from your grounding material supports the branch you're taking. If a branch depends on something you can't cite, that's the tree telling you to route to the "verify first" or "build on core objects" leaf, not license to assume the friendlier answer.

Step 3, Confirm BAA scope in writing before building anything.
Get an explicit answer, in writing, to: does the Business Associate Agreement cover Health Cloud only, or does it extend to Data 360, to Agentforce, to any Einstein or LLM feature you're considering routing PHI through? Do not proceed to design an ingestion path that assumes any of these are covered. This is the cheapest step in the whole sequence and the one with the largest blast radius if skipped.

Step 4, Sequence the remaining build by reversibility, using the diagram above as the default order.
Adjust for your org's actual constraints, but keep the ordering principle: information gathering and structurally foundational steps (Person Accounts, the adopt/build call) before configuration toggles, configuration toggles before sharing architecture, sharing architecture before integration topology (gated by step 3's answer), integration before Shield/Field Audit Trail tuning, and UI last.

Step 5, For every object you extend rather than adopt wholesale, write the boundary before you write the field.
One short document per extended object: which fields are platform governed, which are yours, who owns adding the next one, and what clinical meaning (if any) the object still carries after your extensions. If you can't write that document, you don't understand your own extension well enough to ship it.

Step 6, Draft the memo and get it reviewed before implementation starts.
Use the Produce the Artifact template below. The memo's job is to make the decision inspectable by someone who wasn't in the room, a reviewer should be able to read it and know exactly which facts you're leaning on and which parts of the platform you deliberately chose not to depend on.

Produce the artifact.

Pitfalls.

Pitfall: Treating the Agentforce Health rebrand as if the product changed.
Teams see "Agentforce Health" in current docs, assume something new shipped, and either delay adoption waiting to understand "the new thing" or rewrite existing integration code assuming names changed underneath them. The rename is branding level, object names, the API surface, and the docs URL slug all still say Health Cloud, and Salesforce Help mixes both names interchangeably.

Fix: Anchor your team's internal documentation and code comments on the stable technical name and object names, note the branding alias once, and move on. Object and API naming stability through this entire churn period is itself evidence this is a maturing platform, not a shifting one, treat it as a positive signal, not a reason to hesitate.

Pitfall: Building the Data 360 ingestion pipeline before the BAA question is answered.
This is the single most consequential ordering mistake available in this domain. Whether Data 360 is covered under an existing Health Cloud BAA, and whether that coverage extends to Agentforce or Einstein/LLM features, is a genuinely unresolved question with real legal weight, and it's tempting to treat it as a formality to clear later because the engineering problem is more interesting than the paperwork.

Fix: Do not let engineering get ahead of the contract. Convert "we assume this is fine" into a written yes/no from whoever owns the BAA before a single record with PHI touches that pipeline. This is step 1 in the sequencing diagram for a reason, it's the cheapest step to do right and the most expensive to skip.

Pitfall: Calling the managed package "deprecated" to justify a migration.
It's a common shortcut in migration proposals to inflate the case for change by claiming the old thing is on its way out. Nothing confirmed gives the legacy managed package a deprecation status or an end of life date, only that it no longer receives new features and has documented modern alternatives.

Fix: Make the migration case on its actual merits, feature gaps, maintenance cost, alignment with where new capability lands, not on a manufactured urgency. If the honest case doesn't hold up without an invented deadline, the migration probably isn't ready to justify yet.

Pitfall: Depending on unverified domain objects because the names sound official.
CareTeam, CareTeamMember, and the deeper Integrated Care Management objects (CarePlanTemplate, CareGoal, and similar) show up in blog posts and secondary sources looking exactly as authoritative as the confirmed Clinical Data Model objects. They are not confirmed here as standard objects, and the exact sharing mechanism behind care team visibility is unverified.

Fix: Before a feature's correctness depends on one of these, verify its actual behavior directly, in your own org, or against an authoritative Salesforce source you can point to, rather than inheriting a secondary source's confidence. If you can't verify it in time, build that slice on a core object you fully understand instead.

Pitfall: Extending a standard clinical object with custom fields and never writing down the boundary.
This is the hybrid failure mode from the classDiagram above, and it's the outcome of dozens of individually reasonable decisions, "just add one field for our workflow", made without anyone stepping back to ask what the object's shape means anymore.

Fix: Every time a standard object gains a custom field, the boundary document gets updated in the same change. If there is no boundary document yet, the first custom field on that object is the trigger to write one, not the fifth.

Pitfall: Flipping the FHIR Aligned Clinical Data Model toggle speculatively, "in case we need it."
Because its enablement mechanics and reversibility are not documented anywhere verifiable in this research, flipping it before you're sure you need it converts an unknown risk into a live one, on data you may already have started collecting.

Fix: Sequence this toggle after the adopt or build call is final, not before, and treat the absence of confirmed reversibility information as a reason to get that confirmation directly, from Salesforce, from a partner who has done it, or from a sandbox test, before flipping it in an org with real records.

Terms used.
Adopt or build decision, The choice between using Health Cloud's shipped domain models and objects versus modeling a product's needs on standard or custom Salesforce objects.
Agentforce Health, The current branding of Health Cloud as of the 2025, 2026 platform wide rebrand. Same underlying product, API surface, and object names as Health Cloud.
BAA (Business Associate Agreement), The contract Salesforce signs that is a prerequisite before PHI may enter an org. A signed BAA is necessary but not sufficient for compliance, and its scope (which products and features it covers) must be confirmed explicitly rather than assumed.
Clinical Data Model, Health Cloud's FHIR v4.0 (R4) aligned object set for clinical facts (encounters, conditions, medications, allergies), enabled via the "FHIR Aligned Clinical Data Model" Setup toggle.
Data 360, The current name for Data Cloud, effective the 2025 rename. Frequently the landing zone for newer EHR ingestion integration apps rather than Health Cloud objects directly.
Expand contract style sequencing by reversibility, Ordering build steps so that cheap to undo, information gathering steps (confirming contract scope, making the model decision) happen before expensive to undo steps (schema toggles, sharing architecture, integration topology), so early mistakes cost little to correct.
Hybrid failure mode, Extending a standard object with custom fields until the boundary between platform governed and product owned meaning is undocumented and effectively unknown to the team.
Legacy managed package, Health Cloud's original delivery mechanism (HealthCloudGA namespace), superseded in new feature investment by standard objects but not confirmed deprecated or given an end of life date.
MuleSoft Direct integration apps, Salesforce's named, prebuilt integration app catalog for EHR, claims, and clinical data ingestion, several of which land data in Data 360 rather than Health Cloud objects directly.
Written boundary, A short document, maintained alongside an extended standard object, stating which fields are platform governed and which are product owned, and who may add the next field.

Going deeper.

This lesson closes the ladder, so "going deeper" means going outward to the two guides this material has been pointing at throughout: platform layer mechanics (Person Account behavior, and Apex sharing internals, Shield Platform Encryption configuration) belong in, and the regulatory posture behind HIPAA, the BAA, and how it's evolving belong in. Read both if the product you're deciding on is genuinely clinical, this lesson gives you the shape of the decision, not the full depth of either supporting discipline.

Practice: Take a real or hypothetical product idea that touches health data in some way, and run it through the full workflow above, the PHI relationship sentence, the signals table, the BAA scope confirmation you'd actually need to request, and the sequencing plan. Then pick one object you'd have to extend rather than adopt wholesale, and write its boundary document before you'd let yourself add the first custom field. If you get through that exercise without having to write "unconfirmed, need to verify" anywhere, you were probably too generous with yourself somewhere in the signals table, go back and find it.


Part 15. Debug.

Debugging Playbook: Health Cloud.
When patient data goes missing, looks wrong, or won't move, the bug is rarely "in the code", it's in one of four seams: FLS/sharing, the FHIR aligned data model, the EHR integration path, or component configuration.

Tier: Reference / cross cutting
Lesson handle: debug

Intuition.

Picture a hospital's medical records department, but the "department" is actually four separate rooms connected by pneumatic tubes: a room where the EHR drops off paperwork, a mail sorting room (integration middleware) that decides which tray each document goes in, a filing room (the Salesforce objects) where clerks refuse to hand you a folder unless your badge clears them for it, and a front desk (the Patient Card and Timeline) that only displays what someone configured it to display. When a clinician says "I don't see the patient's latest lab result," the bug could be sitting in any of those four rooms, the EHR never sent it, the mail sorter dropped it in the wrong tray, the filing clerk is legitimately withholding it because your badge doesn't clear, or the front desk was never told to display that kind of paperwork at all.

Most Health Cloud debugging time is not spent reading stack traces. It's spent figuring out which room the problem is in, because each room has a completely different debugging technique and a completely different owner. A great Apex debugger who doesn't think to ask "was this record even ingested by the MuleSoft app, or is it sitting in Data Cloud/Data 360 and never made it into a Health Cloud object at all?" will spend a day stepping through code that was never going to touch the missing data.

What's actually happening.

Health Cloud (rebranded Agentforce Health, API surface unchanged) is not one system, it's a data model layered on the core Salesforce platform, fed by an integration layer that increasingly lands data in Data Cloud/Data 360 rather than directly in Health Cloud objects, displayed through components that are explicitly configured rather than automatic, and gated by the platform's standard sharing and field level security. A "the data isn't showing up" bug can originate in any layer, and the layers don't share a debugging surface, you can't set an Apex breakpoint inside a MuleSoft Direct integration app, and you can't inspect FLS from the Patient Card configuration screen.

Two platform facts change how you should read most Health Cloud symptoms in 2026:

First, Apex now defaults to user mode in API 67.0, SOQL, SOSL, DML, and Database methods enforce the running user's object and field permissions unless code explicitly opts into system mode. Code that read PHI fine under an older API version, or that never needed because it ran in system mode by default, can silently return fewer rows or throw on write after a recompile at the new version, with no code change at all. This is the single most likely explanation for "it worked yesterday" bugs in a clinical org that recently moved to Summer '26.

Second, most of the newer EHR ingestion apps land data in Data Cloud/Data 360, not in Health Cloud objects directly. If a clinician expects a lab result to appear on the Enhanced Health Timeline and it doesn't, the honest first question is not "why is the Timeline broken" but "did this data ever reach a Health Cloud object, or is it sitting one layer upstream in Data 360 waiting on a mapping/sync step nobody finished." Confusing "the record is missing" with "the record display is broken" wastes enormous time.

The rest of the taxonomy follows from the object model itself. Health Cloud began life as a managed package (HealthCloudGA namespace) with patients modeled as Individual (Account+Contact) and care plans lookup'd to Case. That pattern is superseded, but it's still what a lot of blog posts, Stack Exchange answers, and older internal documentation describe. If you're debugging an org built years ago, you may genuinely be looking at legacy managed package objects; if you're debugging a modern build, you're looking at the FHIR aligned Clinical Data Model and standard Care Program objects instead. Treating these as interchangeable, searching for HealthCloudGA fields in an org that was built on the newer model, or vice versa, is a common false trail (see below).

The workflow (copy this).

1. Restate the symptom as a data location question, not a UI question.
"The Timeline is broken" is not debuggable. "The clinician expected to see a MedicationRequest for patient X and doesn't" is. Get the exact object, the exact patient, and the exact place the data was expected to appear.

2. Bisect the pipeline before touching Apex.
Work backward from the UI: does the component render at all for other patients? Does the record exist as a Health Cloud object (query it directly, bypassing the UI)? If it doesn't exist as a Health Cloud object, does it exist in Data Cloud/Data 360? If it doesn't exist there either, did the EHR side ever send it? Each "no" tells you which room the bug is in, and you stop climbing the pipeline the moment you find the layer where the data disappears.

3. Separate "can't see it" from "isn't there."
Before assuming a sharing or FLS problem, re run the same query as an admin or with elevated access. If the record appears, you have a permissions bug, not a data bug, and given the API 67.0 user mode default, permissions bugs are now the first thing to suspect after any recent API version bump, not the last.

4. Check configuration before code.
The Patient Card is built from components configured in the Health Cloud Lightning Admin app; the Enhanced Health Timeline only shows object types it's been explicitly told to show. A missing entry is a one line configuration change, not a defect. Confirm the object type is in the configured list before you go looking for a bug in how it's populated.

5. Confirm which data model you're actually looking at.
If the org predates the FHIR aligned Clinical Data Model, you may be dealing with managed package objects (HealthCloudGA namespace, Case based care plans) rather than the modern ClinicalEncounter/HealthCondition/MedicationRequest family. Don't debug one model's problem by reading documentation for the other.

6. Reproduce with the smallest possible actor.
A single Apex anonymous execution query (or equivalent minimal read) run as the affected user, isolating one object and one record, tells you more in thirty seconds than reading through Flow or LWC logic. If the minimal query already fails to return the record, the bug is upstream of every layer of UI you were about to debug.

7. Only after locating the layer, debug that layer with its native tools.
Apex layer: debug logs, behavior, standard SOQL/SOSL tooling. Integration layer: the MuleSoft Direct app's own run/error history. Configuration layer: Setup screens, not code. Don't reach for Apex debug logs to diagnose a MuleSoft mapping problem, or vice versa, you'll find nothing, because the failure isn't in the layer you're instrumenting.

Produce the artifact.

For any nontrivial Health Cloud bug, write down a short pipeline trace before proposing a fix, even three or four lines. It forces the bisection step and gives whoever reads it (including future you) a record of which layer was actually at fault, since the surface symptom ("data missing") is compatible with causes in any of four unrelated systems.

This is deliberately boring. That's the point, a bisection trace turns "I spent two days in Apex and found nothing" into "I spent ten minutes and ruled out three of four layers before I even opened the debugger."

Pitfalls.

Debugging the display layer when the data never arrived. The Patient Card and Timeline are the most visible surface, so they're where people start looking. But they can only show what exists as a Health Cloud object and is configured to display it. If the record was never ingested, or landed in Data Cloud/Data 360 and never made it across into a Health Cloud object, no amount of component debugging will find it.

Assuming the managed package model when the org is on the FHIR aligned model, or vice versa. These are two different generations of the same product with overlapping but different object names and patterns. Mixing them, for instance searching for a Case based care plan lookup in an org that uses standard CarePlan objects, or expecting HealthCloudGA namespaced fields in a modern build, sends you looking in the wrong schema entirely.

Treating the API 67.0 user mode default as "someone changed permissions." The actual cause is often that nobody changed anything, the platform default changed underneath code that was written assuming the old default, or that relied on, which no longer exists as of v67.0 and must be replaced with. Don't go hunting through permission set change history before checking the API version the org is running against.

Assuming a broad inbound FHIR API exists. Only two named FHIR compliant APIs are confirmed for Health Cloud: the FHIR Questionnaire API and the FHIR Prior Authorization Submission API. If a bug report assumes some general purpose FHIR resource endpoint that isn't one of those two, verify the integration is actually going through a MuleSoft Direct app or custom integration rather than a native FHIR server that may not exist for that use case.

Guessing at the care team sharing mechanism. It's confirmed that care team members get access and that record level sharing rules can partition by facility, region, or business unit, but the underlying mechanism (Apex managed sharing, a sharing object, a specific reason code) is not confirmed anywhere in this guide's research. If a sharing bug looks like it involves care team visibility, don't debug it by assuming a specific implementation you haven't verified in the actual org, inspect the org's own sharing configuration directly rather than pattern matching to a blog post.

Confusing a licensing/edition gap for a bug. If a feature genuinely doesn't exist for the org's edition or SKU, no amount of debugging will produce it. Pricing and edition gating for Health Cloud were not verified in this guide's research, if a symptom looks like "this capability just isn't available," escalate to confirm licensing before continuing to debug it as a defect.

Assuming PHI can safely flow into Data 360 or an Agentforce/LLM feature because "it's all Salesforce." Whether the Health Cloud BAA extends to Data 360, Agentforce agents, or the Einstein Trust Layer was not confirmed. A pipeline that quietly routes PHI through one of those surfaces is a compliance question to raise, not a data flow inefficiency to silently accept once you've traced it.

Terms used.
BAA (Business Associate Agreement): the HIPAA contract Salesforce signs before PHI may enter an org; a prerequisite for compliance, not a guarantee of it.
FLS (Field Level Security): per field read/write permission on the platform, enforced automatically under user mode Apex execution.
User mode / system mode (Apex): whether a database operation enforces the running user's object and field permissions (user mode, the API 67.0 default) or bypasses them (system mode).: the SOQL clause that replaces the removed as of API v67.0, explicitly enforcing user mode security on a query.
Managed package (HealthCloudGA ): the original, now superseded way Health Cloud shipped features, distinct from the modern standard object build.
FHIR Aligned Clinical Data Model: the modern Health Cloud clinical object set (ClinicalEncounter, MedicationRequest, etc.), aligned to FHIR R4 and enabled via a Setup toggle.
Data Cloud / Data 360: the renamed unified data platform many newer EHR ingestion integration apps land data into, upstream of Health Cloud objects rather than inside them.
Patient Card / Enhanced Health Timeline: configurable display components that show only the object types and fields they've been explicitly set up to show.
Bisection (in this context): working backward through the EHR to integration to object to sharing to display pipeline one layer at a time to isolate where data or access actually breaks down.

Going deeper.

This playbook assumes familiarity with where data is supposed to live and flow in a Health Cloud org. For the object models referenced above, see the clinical data model lesson and the care programs lesson in this guide's ladder, and. For the integration pipeline itself, see. For the sharing, consent, and PHI posture referenced throughout the pitfalls above, see, and for the audit/retention angle on "why can't I see history for this field," see.

For the underlying platform mechanics, user mode vs. system mode Apex, FLS, and sharing generally, which apply far beyond Health Cloud, see. For the regulatory and BAA questions that show up as "is this actually allowed," not "is this actually broken," see.


Part 16. Tools.

Salesforce Health Cloud: Tools.
The instrument panel for building on Health Cloud (now branded Agentforce Health), the Setup toggles, consoles, and integration surfaces you actually touch, versus the 40 data models they configure.

Almost nothing in this domain is a tool you install. Health Cloud is a set of standard objects and pre built Lightning components sitting on core Salesforce, so the "tools" are Setup pages, admin consoles, and integration endpoints that decide how those objects get populated and shown. The recurring question this instrument panel answers is: is this a clinical data problem, a display configuration problem, or an integration routing problem, because each one has a different tool, and reaching for the wrong one wastes a design review. Nothing below is invented; where a mechanism wasn't independently confirmed (care team sharing internals, consent enforcement, FHIR Aligned Clinical Data Model's enablement steps), this guide says so instead of guessing at a click path.

The toolbox at a glance.

Core tools, deeply.

The FHIR Aligned Clinical Data Model toggle.

What it is. A Setup switch that turns on the modern Clinical Data Model, objects like ClinicalEncounter, HealthCondition, MedicationRequest, AllergyIntolerance, built to align with FHIR R4, in place of the legacy managed package pattern where a patient's care plan lived on a Case record.

Power move. Treat "is the FHIR aligned model on" as the first question in any Health Cloud design review, before anyone proposes a custom object for a clinical fact. Salesforce's own guidance is blunt that the managed package has "newer and better alternatives", so a custom Clinical Note c object is very often reinventing an object that already exists on the aligned model (see L03).

Blind spot. The exact click path, prerequisites, and whether the switch is reversible were not confirmed here, do not treat this section as an enablement runbook. Confirm the current steps in Setup/the dev guide before flipping it in a production org, and assume it is not something to toggle casually once real clinical data exists.

Object Manager / the data model reference itself.

What it is. Standard Salesforce Object Manager, paired with the Health Cloud developer guide's per model object lists (Clinical, Care Program Management, Provider Network Management, Utilization Management, Medication Management, and the rest of the 40 named models over 80+ objects).

Power move. Before creating any custom object in a Health Cloud org, search the relevant named model first. The domain layer is wide enough that the object you're about to hand roll, a provider network relationship, a benefits verification record, a remote device reading, very often already exists as a standard object with page layouts, reports, and integration support ready to go. Treat "which model owns this" as a checklist item, not a hunch (see L01).

Blind spot. Not every model's full object inventory was independently confirmed here (Integrated Care Management's objects are explicitly uncertain, see the guide's grounding). Object Manager will show you what's actually in your org, which is the ground truth; a blog post or diagram is not. When in doubt, look in Object Manager, not a secondary source.

Patient Card Configuration (Health Cloud Lightning Admin app).

What it is. The admin surface, reached via the Health Cloud Lightning Admin app, Patient Card Configuration becomes New, that defines what appears on the compact patient summary shown across the org.

Power move. Build a distinct Patient Card per persona (case manager, care coordinator, billing) rather than one generic card everyone tolerates. The 360 view is explicitly assembled from configurable components, not shipped as a finished screen (see L05), the tool's whole value is that you can make "what a nurse needs to see in three seconds" different from "what a benefits specialist needs to see in three seconds."

Blind spot. The card is a display layer. Misconfiguring it doesn't create or hide records, it just makes them invisible to a given persona. A "missing" patient is very often a Patient Card gap, not a data problem; check the config before you go hunting in the data model.

Enhanced Health Timeline.

What it is. A configurable Lightning component you drop onto a record page to show a chronological view of a patient's clinical and engagement history, which objects feed it is an explicit configuration choice, not a fixed list.

Power move. Use the timeline as the forcing function for "does this new object belong in the patient's story." If a new clinical or engagement fact doesn't make sense chronologically alongside encounters, medications, and care program events, that's often a sign it belongs somewhere other than the timeline, a report, a related list, a separate tab.

Blind spot. Same as the Patient Card: it's assembled, not automatic. A newly modeled fact (say, a new CareObservation type) does not show up on the timeline until someone configures it to. Don't assume completeness because the component exists.

Care Program and enrolment objects.

What it is. CareProgram, CareProgramEnrollee, CareProgramEligibilityRule, CareProgramTeamMember, and related objects that model any offered to a population construct, therapy, financial assistance, education, wellness, with CareProgramEnrollee as the enrolment junction.

Power move. Reach for this model whenever the shape of the problem is "an org offers a defined program to a population, people enroll, eligibility is evaluated, a team is assigned", even when the program is non clinical (financial assistance, wellness). It's a general enrolment pattern, not a clinical only one (see L04).

Blind spot. The exact field that links CareProgramEnrollee back to the Person Account was not confirmed here, don't assert a specific lookup name in code or documentation without checking the object's actual field list in your org.

The core Consent Data Model.

What it is. The platform level (not Health Cloud specific) consent stack, global consent, engagement channel consent, contact point consent (ContactPointTypeConsent), and data use purpose, plus Authorization Forms with an Is Signature Required flag and multiple localized text versions.

Power move. Model consent at the purpose and channel level from day one, not as a single yes/no flag on the patient. A patient can consent to appointment reminder texts while declining marketing email; a flat boolean can't express that, and retrofitting granularity after go live is a painful data migration (see L08).

Blind spot. This is a data model you must actively honor in code and automation, nothing here was confirmed to automatically gate record access, API reads, or outbound messages just because a consent record says no. Treat consent as something your workflows must check, not a platform enforced wall.

Choosing under pressure.

"A clinical fact isn't showing up on the patient's record." Check the Patient Card / Enhanced Health Timeline configuration first, not the data model. The record almost always exists; it's very often a display layer gap, since the 360 view is assembled per persona rather than automatic (see L05).

"We need a new object for X." Object Manager and the relevant named data model first. With 40 models over 80+ standard objects, the honest default assumption is that the object exists, building a custom one first and discovering the standard equivalent later is expensive to unwind.

"We're wiring up a new EHR feed." MuleSoft Direct apps / the Accelerator for Healthcare first, match your scenario (bulk ingestion, real time FHIR, C CDA extraction, prior auth) to the closest prebuilt app before hand rolling an integration. Then check whether the landing zone is Data 360 or Health Cloud objects directly, because that changes what downstream automation can assume is populated and when (see L06).

"Someone asks if PHI can go through new AI/analytics feature." Stop and check the BAA scope before building anything. Whether Data 360, Agentforce, or the Einstein Trust Layer are covered by a Health Cloud BAA for PHI was not confirmed in this guide's research, treat it as an open compliance question to escalate, not an engineering assumption to make silently (see L08 and cross link to Healthcare & Telehealth Engineering for the BAA posture generally).

"Apex code that reads PHI is behaving differently since an org upgrade." Check whether it's running on API v67.0+ and whether it used (removed at v67) or relied on system mode defaults. The user mode by default change is the single biggest recent shift in how permission enforcement works for exactly this kind of code (see L08).

Setup that pays rent.

The instrument that's cheapest before you need it and most expensive after is enforcement mode on Apex that touches PHI. Write every new SOQL/SOSL/DML statement against clinical objects with (API v67+) rather than assuming system mode defaults still apply, retrofitting this across an existing codebase after a security review flags it is a much larger project than writing it correctly the first time.
Decide the clinical data model early, and migrate off the managed package deliberately. Mixing the legacy HealthCloudGA pattern (Case based care plans) with the FHIR aligned model in the same org creates two sources of truth for the same clinical facts. Pick one path per data type and document which.
Model consent by channel and purpose from the start, even if the first release only needs a single opt in. A flat consent flag is the kind of shortcut that becomes a migration project the moment a second communication channel or a second regulatory purpose shows up.
Configure the Patient Card and Timeline per persona before broad rollout, not after users complain they can't find things. The components exist precisely so different roles see different summaries, a single generic card is leaving the tool's actual value on the table.
Pick your EHR integration path (Data 360 landing zone vs. direct Health Cloud objects vs. native FHIR API) deliberately, and write it down. Since most newer MuleSoft Direct apps land data in Data 360 rather than Health Cloud objects directly, downstream automation that assumes "the object is populated the moment the EHR sends data" will quietly break unless the team agrees where that assumption is actually true.
Get BAA coverage confirmed in writing for every system PHI will touch, including newer AI and analytics features, before PHI reaches them, not after. This guide could not confirm BAA coverage for Data 360, Agentforce, or the Einstein Trust Layer; that gap needs a business/compliance answer before an engineering team treats it as safe.

The pattern underneath all of it: the domain layer gives you enormous standard object leverage, but every one of those instruments is a configuration surface someone has to point correctly, nothing here enforces the right choice for you.

See also.
Concepts, the route up, the 10 rung ladder these instruments serve.
Dictionary, precise definitions of the object and product names used above.
Rubric, rate yourself 1 10.
Debug, the debugging playbook for when these tools disagree with each other.
Healthcare & Telehealth Engineering, the regulatory/BAA/HIPAA posture this guide defers to rather than re teaching.
Salesforce Platform Development, the underlying platform mechanics (sharing, encryption, ) Health Cloud configures rather than reinvents.


Part 17. Dictionary.

Dictionary, Salesforce Health Cloud.
Every term this guide uses, defined plainly. Alphabetical within each heading.

Product names and the 2025, 2026 rebrand.

Agentforce for Health, A library of prebuilt AI agent skills and actions for providers, payers, public health, and life sciences organizations, announced February 2025 and expanded through 2026. Not the same thing as "Agentforce Health" below, this is a set of agent capabilities that can be layered on top, not the underlying product.

Agentforce Health, The current branding for Health Cloud. The rename is branding level: the docs URL slug, help page titles, object and API names, and license/pricing continuity all still say "Health Cloud," and Salesforce's own help pages use both names interchangeably. Think of it as a company changing its sign out front without touching the floor plan inside.

Data 360 (formerly Data Cloud), Salesforce's data ingestion and unification layer, renamed from Data Cloud around October 2025 as part of a broader "Agentforce 360" umbrella. Same underlying product. Health Cloud's newer EHR ingestion integrations route heavily through it, most new MuleSoft Direct apps land data here rather than directly in Health Cloud objects.

Health Cloud, Salesforce's clinical/healthcare industry product, built on the core Salesforce platform, now marketed as Agentforce Health. This is the subject of this whole guide.

HealthCloudGA managed package, The original managed package namespace Health Cloud shipped under. Salesforce has moved away from distributing new features through it, building directly on core platform objects instead, and Salesforce's own docs say most managed package objects "have newer and better alternatives." Treat it as the old floor of the building, still standing, still load bearing in older orgs, but nothing new gets built on it.

Life Sciences Cloud, A separate Salesforce product for pharma, biotech, and medtech (patient services, clinical trials, HCP engagement), GA since October 2025, distinct from Health Cloud. Work once described loosely as "Health Cloud for life sciences" now largely belongs here instead.

Identity and domain layer.

Business Account (payer, facility, provider org), A standard Salesforce Account record used to represent an organization rather than a person: an insurance payer, a hospital or clinic (see also Healthcare Facility), or a provider organization. Sits alongside Person Accounts in the same object family, distinguished by record type.

Domain layer, The umbrella term for Health Cloud's roughly 40 plus named data models spanning 80 plus standard objects (Clinical, Care Program Management, Utilization Management, Benefits Verification, and so on). Each domain model is a set of objects purpose built for one slice of healthcare operations; together they form the vocabulary Health Cloud speaks.

Person Account (patient), The object type Health Cloud uses to model a patient: a single record that merges what would normally be a separate Account (company like record) and Contact (person like record) into one row representing an individual. Person Accounts must be turned on in the org via a Setup toggle before patients can be modeled this way. Providers and non clinical staff may also be modeled as Person Accounts or as plain Contacts, depending on the org's design.

Clinical Data Model (FHIR aligned).

AllergyIntolerance, A Clinical Data Model object recording a patient's known allergy or intolerance.

CarePerformer, A Clinical Data Model object identifying who performed or is responsible for a clinical action (an encounter, a service, an administration).

CareObservation, A Clinical Data Model object holding a discrete clinical observation, a measurement, a lab result, a vital sign.

ClinicalEncounter, A Clinical Data Model object representing a single clinical visit or interaction, the anchor most other clinical records hang off of.

ClinicalServiceRequest, A Clinical Data Model object representing an order or request for a clinical service (a lab order, an imaging order, a referral).

CodeSet / CodeSetBundle, Clinical Data Model objects that hold standardized clinical coding values (think diagnosis codes, procedure codes) and named bundles of them, used to keep clinical data mapped to recognized terminologies rather than free text.

DiagnosticSummary, A Clinical Data Model object summarizing diagnostic findings, such as a lab or imaging report result.

FHIR R4 (v4.0), The fourth major release of HL7's Fast Healthcare Interoperability Resources standard, the current dominant format for exchanging clinical data between systems. Health Cloud's Clinical Data Model is built to align its object shapes with FHIR R4 resources.

FHIR Aligned Clinical Data Model, The name of a Setup toggle in Health Cloud that switches on the FHIR R4 aligned clinical objects (ClinicalEncounter, HealthCondition, and the rest of this section). Confirmed to exist as a named setting; its click path, prerequisites, and whether it can be reversed once enabled are not documented here, treat those specifics as unknown rather than assuming a click path.

HealthCondition, A Clinical Data Model object recording a diagnosed or suspected health condition for a patient.

HealthcareFacility, A Clinical Data Model object representing a physical location where care is delivered, a hospital, clinic, or lab site.

Identifier (object), A Clinical Data Model object holding an external identifier value (like a medical record number or an insurance member ID) tied to a person or entity, keeping foreign identifiers distinct from the Salesforce record ID.

MedicationAdministration, A Clinical Data Model object recording that a medication was actually given to a patient (as opposed to merely ordered).

MedicationDispense, A Clinical Data Model object recording that a pharmacy filled or handed out a medication.

MedicationRequest, A Clinical Data Model object representing an order or prescription for a medication.

MedicationStatement, A Clinical Data Model object recording that a patient is or was taking a medication, independent of whether Health Cloud has the originating order, useful for medication history reported by the patient or pulled from an external source.

PatientImmunization, A Clinical Data Model object recording a vaccination given to a patient.

PersonLanguage, A Clinical Data Model object recording a language associated with a person (spoken, preferred, or needed for care communication).

PersonName, A Clinical Data Model object recording a structured name for a person, supporting cases where a person has multiple name forms (legal name, preferred name, name in another script).

Projection vs. system of record, A framing distinction, not an object: the Clinical Data Model is meant to hold a projection of clinical data sourced from an EHR via integration middleware, not to be the authoritative system of record for that clinical data. The EHR remains the source of truth; Health Cloud reflects it.

HL7, integration standards, and interoperability.

C CDA, Consolidated Clinical Document Architecture, an HL7 document based standard for exchanging clinical summaries (like a discharge summary or continuity of care document) as structured documents rather than discrete API calls. One of the interoperability standards Health Cloud's integration surface supports.

CDS Hooks 2.0, An HL7 specification that lets an EHR call out to an external decision support service at defined points in a clinician's workflow (for example, when a medication order is being placed) and receive back suggestions or alerts. Supported as part of Health Cloud's integration standards.

Da Vinci Prior Authorization Support (PAS), An HL7 Da Vinci implementation guide defining how prior authorization requests and responses should be structured over FHIR. Health Cloud's Prior Authorization Submission API is aligned to this guide.

EMR / EHR, Electronic Medical Record / Electronic Health Record: the clinical system of record used by providers to document care, typically outside Salesforce. Health Cloud integrates with EMRs/EHRs rather than replacing them.

FHIR Prior Authorization Submission API for Health Cloud v1.0, A native Salesforce API aligned to the Da Vinci PAS implementation guide, letting Health Cloud submit prior authorization requests in FHIR compliant form.

FHIR Questionnaire API for Health Cloud, A native Salesforce API that exposes FHIR compliant Questionnaire and QuestionnaireResponse resources against assessments modeled inside Health Cloud, letting external systems read and write assessment data in FHIR shape.

HL7 v2 / v2.3 messaging, An older, widely deployed HL7 messaging standard (predating FHIR) that many hospital systems still use to send discrete clinical messages (admit/discharge/transfer, lab results, orders). Health Cloud's Clinical Data Model supports HL7 v2.3 message types as an ingestion format.

MuleSoft Accelerator for Healthcare, A separate, older MuleSoft offering providing Patient 360 reference implementations against Epic and Cerner (with HL7 v2 and FHIR R4 options) plus an HL7 v2 to FHIR converter template. Distinct from the newer MuleSoft Direct integration apps.

MuleSoft Direct integration apps, A set of prebuilt, named MuleSoft integration applications documented for Health Cloud, covering things like bulk EMR data ingestion, C CDA document extraction, CDS Hooks based EMR workflow integration, FHIR subscription handling, and prior authorization retrieval/submission. Most of the newer apps in this set land data in Data 360 rather than directly in Health Cloud objects.

QHIN, Qualified Health Information Network, a network authorized to facilitate health information exchange between participating healthcare organizations under a national interoperability framework. One of the named MuleSoft Direct integration apps connects to a QHIN (Kno2) for this purpose.

Care programs and enrolment.

CareProgram, The object representing a defined set of activities offered to participants, therapy, financial assistance, education, or wellness/fitness programs, typically offered by an employer or insurer.

CareProgramEligibilityRule, An object defining a rule used to determine whether a person is eligible for a given care program.

CareProgramEnrollee, The junction object representing a specific participant enrolled in a CareProgram. This is the record that ties a person to the program they're in.

CareProgramEnrollmentCard, An object associated with the enrollment process for a CareProgramEnrollee (the confirmed dev guide list names this object; its exact role beyond "part of enrollment" is not detailed here).

CareProgramGoal, An object representing a goal associated with a care program.

CareProgramPlanTemplate, An object representing a reusable template for a care program plan.

CareProgramProduct, An object linking a CareProgram to a Product record, tying program activities to the standard Salesforce product model.

CareProgramTeamMember, An object representing a team member associated with delivering a CareProgram. (Its precise relationship to CareTeam/CareTeamMember objects, if those exist as standard objects, is not confirmed, see the guide's uncertain facts list.)

EnrollmentEligibilityCriteria, An object holding the specific criteria evaluated to determine enrollment eligibility, working alongside CareProgramEligibilityRule.

Other named domain models (confirmed to exist, not detailed further here).

Benefits Verification, A Health Cloud domain model covering the process of confirming a patient's insurance benefits before a service is rendered.

Coverage Requirement Discovery, A Health Cloud domain model covering discovery of what coverage requirements (like prior authorization) apply to a given service or claim.

Integrated Care Management, A named Health Cloud domain model for coordinating care across a patient's care team and care plan. Its specific object inventory (candidates like CarePlanTemplate, CareGoal, CareIntervention, CareBarrier) is not confirmed in this guide, do not treat unconfirmed object names as real.

Patient Segmentation, A Health Cloud domain model for grouping patients into segments for targeting or analysis.

Provider Network Management, A Health Cloud domain model covering the management of a network of contracted healthcare providers.

Remote Monitoring and Device Registration, A Health Cloud domain model covering registration and data intake from remote patient monitoring devices.

Social Determinants, A Health Cloud domain model covering non clinical factors that affect health outcomes (housing, food access, transportation, and similar).

Unified Health Scoring, A Health Cloud domain model/capability for computing a unified score about a patient's health status from multiple inputs.

Utilization Management, A Health Cloud domain model covering the review and management of healthcare service utilization, often tied to authorization and appropriateness of care decisions.

The 360 view.

Enhanced Health Timeline, A Lightning component that can be placed on a patient's record page to show a chronological timeline of clinical and other events. Which objects appear on it is explicitly configured by an admin, not fixed.

Health Cloud Lightning Admin app, The admin application used to configure Health Cloud features, including where Patient Card configuration lives.

Patient Card, A configurable summary component showing key patient information, set up from Patient Card Configuration inside the Health Cloud Lightning Admin app. Like the Enhanced Health Timeline, it is assembled from configuration rather than shipped as a single fixed layout.

Consent, PHI, and sharing.

BAA (Business Associate Agreement), The legal agreement Salesforce signs with a customer to accept responsibility, under HIPAA, as a "business associate" handling protected health information on the customer's behalf. Salesforce will sign a BAA for Health Cloud; it is a prerequisite before any PHI should enter the org, but signing it does not by itself make the org compliant, that's a shared responsibility. Whether the Health Cloud BAA automatically extends to Data 360, Agentforce, or Einstein/LLM features is not confirmed, do not assume it does.

Break glass access, A general access control pattern (referenced here as a term the reader should know) where a user can override normal access restrictions in an emergency, with the override logged for later audit. Its specific implementation in Health Cloud is not confirmed in this guide.

Care team, based sharing, The general Health Cloud pattern of limiting record visibility to a patient's assigned care team, layered with sharing rules that partition by facility, region, or business unit. Care team members may be internal Salesforce users, external providers, or relatives. The exact underlying sharing mechanism (Apex managed sharing, a specific share object, sharing sets, or something else) is not confirmed, treat only the behavior as established fact, not the implementation.

ContactPointTypeConsent, A standard Salesforce object holding channel type consent, for example, whether a person has consented to be contacted by email or by phone. Part of the core Consent Data Model that Health Cloud uses rather than a Health Cloud specific consent object.

Consent Data Model (four levels), The core Salesforce data model for tracking consent, operating at four levels: global consent, engagement channel consent, contact point consent, and data use purpose. Health Cloud configures and uses this platform level model rather than shipping its own separate consent system.

Data use purpose, One of the four levels in the Consent Data Model: consent scoped to a specific purpose for which data will be used, distinct from consent scoped to a channel or contact point.

Is Signature Required, A flag on an authorization form indicating whether a signature is required for that form to be considered valid consent. Authorization forms can also carry multiple text versions for different languages, regions, or situations.

Minimum necessary, A general privacy principle (not a specific Salesforce feature) holding that access to PHI should be limited to the minimum needed to accomplish a given purpose. Referenced here as background vocabulary; its enforcement mechanism in Health Cloud is not documented in this guide.

PHI (protected health information), Individually identifiable health information protected under HIPAA. The central sensitivity concern shaping Health Cloud's data model, sharing model, and audit requirements.

Audit, encryption, and platform mechanics.

API version 67.0 (Summer '26), The API version shipped with the Summer '26 Salesforce release (production rollout weekends in May and June 2026), the current release as of this guide. Notable for a major Apex security default change described below.

Event Monitoring, A Salesforce feature (part of the Shield product family) that logs who accessed what data, from where, and when, the audit trail for access, as distinct from Field Audit Trail's audit trail for data changes.

Field Audit Trail, A Shield add on feature that raises the number of trackable fields per object (up to 200), archives field history into a big object (FieldHistoryArchive) instead of the standard History related list, and is governed by a per object retention policy (HistoryRetentionPolicy). Default behavior archives data after 18 months in production (1 month in sandbox) and retains archived data for 10 years, configurable per object from 0 to 10 years. Once history is archived, it is removed from the standard History related list.

Field History Tracking, The non Shield, baseline version of field change tracking in Salesforce, without the extended field count, big object archive, or configurable retention policy that Field Audit Trail adds.

FieldHistoryArchive, The big object that Field Audit Trail archives field change history into, once a field's tracked history moves past the object's retention window for the standard History related list.

HistoryRetentionPolicy, The per object policy object that governs how long Field Audit Trail keeps archived field history before it ages out, within the 0, 10 year configurable range.

Shield Platform Encryption, A Salesforce Shield add on that encrypts specific fields at rest, beyond the platform's baseline database level encryption. Required if specific PHI fields need field level encryption rather than relying on database level encryption alone.

User mode vs. system mode, Two ways Apex database operations can run: system mode ignores the running user's field level security and object permissions (historically the default for most SOQL/DML), while user mode enforces them as if the running user issued the query directly. Which mode is in effect determines whether a piece of Apex code can silently read or write data the running user shouldn't actually have access to.

WITH SECURITY ENFORCED (removed), A SOQL clause that previously let a query enforce field level security at query time. Removed starting in API version 67.0; code still using it must be migrated.

WITH USER MODE, The SOQL clause that replaces starting in API version 67.0, explicitly running a query in user mode so it enforces the running user's field level security and object permissions. Relevant to this guide because, starting in v67.0, SOQL, SOSL, DML, and Database methods default to user mode rather than system mode, a significant behavior change for any org handling PHI, since code that relied on the old system mode default can behave differently once recompiled at the new API version.
