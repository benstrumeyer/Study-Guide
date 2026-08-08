---
tags: [salesforce, health-cloud, agentforce-health, fhir, tools]
---

# Salesforce Health Cloud: Tools

> The instrument panel for building on Health Cloud (now branded Agentforce Health) — the Setup toggles, consoles, and integration surfaces you actually touch, versus the ~40 data models they configure.

Almost nothing in this domain is a tool you install. Health Cloud is a set of standard objects and pre-built Lightning components sitting on core Salesforce, so the "tools" are **Setup pages, admin consoles, and integration endpoints** that decide how those objects get populated and shown. The recurring question this instrument panel answers is: *is this a clinical-data problem, a display-configuration problem, or an integration-routing problem* — because each one has a different tool, and reaching for the wrong one wastes a design review. Nothing below is invented; where a mechanism wasn't independently confirmed (care-team sharing internals, consent enforcement, FHIR-Aligned Clinical Data Model's enablement steps), this guide says so instead of guessing at a click-path.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **FHIR-Aligned Clinical Data Model toggle** | Is this org modeling clinical facts (encounters, conditions, meds, allergies) on the modern FHIR-aligned objects, or still on managed-package leftovers? | Org setup, deciding where a new clinical field lives, migrating off the legacy `HealthCloudGA__` model. |
| **Object Manager / dev-guide data model reference** | Which of the ~40 named models (Clinical, Care Program Management, Utilization Management, …) actually owns this object? | Any time you're about to build a custom object — check the 80+ standard ones first. |
| **Patient Card Configuration (Health Cloud Lightning Admin app)** | What does a given persona see at the top of a patient record, and where does each field come from? | New persona onboarding, a user complaining "I can't see X on the patient," redesigning the summary view. |
| **Enhanced Health Timeline component** | What chronological clinical/engagement history shows on this record page, and from which objects? | Record-page design, a stakeholder asking "why isn't this event on the timeline." |
| **Care Program / enrolment objects (`CareProgram`, `CareProgramEnrollee`, …)** | Is this person enrolled in a benefit, therapy, or assistance program, and what's their eligibility/status? | Modeling any offered-to-a-population construct — not just clinical care. |
| **Core Consent Data Model (channel + purpose consent)** | Has this contact point/channel been consented for this purpose? | Before any outbound communication or data use that touches PHI or PII. |
| **MuleSoft Direct integration apps / Accelerator for Healthcare** | How does data actually get from the EHR into Salesforce (or Data 360), and in which format? | Any EHR integration project — pick the closest prebuilt app before hand-rolling. |
| **Native FHIR APIs (Questionnaire, Prior Authorization Submission)** | Can an external FHIR-speaking system read/write this specific Salesforce-modeled resource directly? | Assessment tooling that needs a real `Questionnaire`/`QuestionnaireResponse`; prior-auth submission aligned to Da Vinci PAS. |
| **Shield Platform Encryption console** | Is this specific PHI field encrypted at the field level, not just the database at rest? | Any field holding clinical narrative, diagnosis, or identifiers that needs field-level protection. |
| **Event Monitoring** | Who accessed what, from where, when — at the platform level? | Post-incident review, proving the access-log control operates, anomalous-access hunting. |
| **Field Audit Trail (`FieldHistoryArchive`, `HistoryRetentionPolicy`)** | What did this field's value used to be, and for how long must we keep proving it? | Retention requirements beyond the 18-month default, audit reconstruction, regulatory record-keeping. |
| **`WITH USER_MODE` (Apex, API v67+)** | Will this query/DML actually enforce the running user's field- and object-level permissions? | Every SOQL/SOSL/DML statement touching a clinical object, especially anything migrated pre-v67. |

---

## Core tools, deeply

### The FHIR-Aligned Clinical Data Model toggle

**What it is.** A Setup switch that turns on the modern Clinical Data Model — objects like `ClinicalEncounter`, `HealthCondition`, `MedicationRequest`, `AllergyIntolerance` — built to align with FHIR R4, in place of the legacy managed-package pattern where a patient's care plan lived on a `Case` record.

**Power move.** Treat "is the FHIR-aligned model on" as the first question in any Health Cloud design review, before anyone proposes a custom object for a clinical fact. Salesforce's own guidance is blunt that the managed package has "newer and better alternatives" — so a custom `Clinical_Note__c` object is very often reinventing an object that already exists on the aligned model (see [L03](./lessons/L03-clinical-data-model-fhir.md)).

**Blind spot.** The exact click-path, prerequisites, and whether the switch is reversible were not confirmed here — do not treat this section as an enablement runbook. Confirm the current steps in Setup/the dev guide before flipping it in a production org, and assume it is not something to toggle casually once real clinical data exists.

### Object Manager / the data-model reference itself

**What it is.** Standard Salesforce Object Manager, paired with the Health Cloud developer guide's per-model object lists (Clinical, Care Program Management, Provider Network Management, Utilization Management, Medication Management, and the rest of the ~40 named models over 80+ objects).

**Power move.** Before creating any custom object in a Health Cloud org, search the relevant named model first. The domain layer is wide enough that the object you're about to hand-roll — a provider-network relationship, a benefits-verification record, a remote-device reading — very often already exists as a standard object with page layouts, reports, and integration support ready to go. Treat "which model owns this" as a checklist item, not a hunch (see [L01](./lessons/L01-what-health-cloud-adds.md)).

**Blind spot.** Not every model's full object inventory was independently confirmed here (Integrated Care Management's objects are explicitly uncertain — see the guide's grounding). Object Manager will show you what's *actually in your org*, which is the ground truth; a blog post or diagram is not. When in doubt, look in Object Manager, not a secondary source.

### Patient Card Configuration (Health Cloud Lightning Admin app)

**What it is.** The admin surface — reached via the Health Cloud Lightning Admin app, Patient Card Configuration → New — that defines what appears on the compact patient summary shown across the org.

**Power move.** Build a distinct Patient Card per persona (case manager, care coordinator, billing) rather than one generic card everyone tolerates. The 360 view is explicitly assembled from configurable components, not shipped as a finished screen (see [L05](./lessons/L05-patient-card-and-360-view.md)) — the tool's whole value is that you can make "what a nurse needs to see in three seconds" different from "what a benefits specialist needs to see in three seconds."

**Blind spot.** The card is a display layer. Misconfiguring it doesn't create or hide records — it just makes them invisible to a given persona. A "missing" patient is very often a Patient Card gap, not a data problem; check the config before you go hunting in the data model.

### Enhanced Health Timeline

**What it is.** A configurable Lightning component you drop onto a record page to show a chronological view of a patient's clinical and engagement history — which objects feed it is an explicit configuration choice, not a fixed list.

**Power move.** Use the timeline as the forcing function for "does this new object belong in the patient's story." If a new clinical or engagement fact doesn't make sense chronologically alongside encounters, medications, and care-program events, that's often a sign it belongs somewhere other than the timeline — a report, a related list, a separate tab.

**Blind spot.** Same as the Patient Card: it's assembled, not automatic. A newly modeled fact (say, a new `CareObservation` type) does not show up on the timeline until someone configures it to. Don't assume completeness because the component exists.

### Care Program and enrolment objects

**What it is.** `CareProgram`, `CareProgramEnrollee`, `CareProgramEligibilityRule`, `CareProgramTeamMember`, and related objects that model any offered-to-a-population construct — therapy, financial assistance, education, wellness — with `CareProgramEnrollee` as the enrolment junction.

**Power move.** Reach for this model whenever the shape of the problem is "an org offers a defined program to a population, people enroll, eligibility is evaluated, a team is assigned" — even when the program is non-clinical (financial assistance, wellness). It's a general enrolment pattern, not a clinical-only one (see [L04](./lessons/L04-care-programs-and-enrolment.md)).

**Blind spot.** The exact field that links `CareProgramEnrollee` back to the Person Account was not confirmed here — don't assert a specific lookup name in code or documentation without checking the object's actual field list in your org.

### The core Consent Data Model

**What it is.** The platform-level (not Health-Cloud-specific) consent stack — global consent, engagement channel consent, contact point consent (`ContactPointTypeConsent`), and data use purpose — plus Authorization Forms with an *Is Signature Required* flag and multiple localized text versions.

**Power move.** Model consent at the *purpose* and *channel* level from day one, not as a single yes/no flag on the patient. A patient can consent to appointment-reminder texts while declining marketing email; a flat boolean can't express that, and retrofitting granularity after go-live is a painful data migration (see [L08](./lessons/L08-consent-phi-and-sharing.md)).

**Blind spot.** This is a data model you must actively honor in code and automation — nothing here was confirmed to automatically gate record access, API reads, or outbound messages just because a consent record says no. Treat consent as something your workflows must check, not a platform-enforced wall.

---

```mermaid
flowchart TD
    A["EHR / external clinical system"] -->|"FHIR R4, HL7 v2, C-CDA"| B{"Integration path"}
    B -->|"MuleSoft Direct app or Accelerator"| C["Data 360<br/>(landing zone for most newer apps)"]
    B -->|"Native FHIR Questionnaire API"| D["Health Cloud objects directly<br/>(Questionnaire / QuestionnaireResponse)"]
    B -->|"Native FHIR Prior Authorization API"| D
    C -->|"further pipeline / sync"| D
    D --> E["Clinical Data Model objects<br/>(ClinicalEncounter, MedicationRequest, etc.)"]
    E --> F["Patient Card Configuration"]
    E --> G["Enhanced Health Timeline"]
    F --> H["360 view a given persona sees"]
    G --> H
```

---

## Choosing under pressure

**"A clinical fact isn't showing up on the patient's record."** Check the Patient Card / Enhanced Health Timeline configuration first, not the data model. The record almost always exists; it's very often a display-layer gap, since the 360 view is assembled per persona rather than automatic (see [L05](./lessons/L05-patient-card-and-360-view.md)).

**"We need a new object for X."** Object Manager and the relevant named data model first. With ~40 models over 80+ standard objects, the honest default assumption is that the object exists — building a custom one first and discovering the standard equivalent later is expensive to unwind.

**"We're wiring up a new EHR feed."** MuleSoft Direct apps / the Accelerator for Healthcare first — match your scenario (bulk ingestion, real-time FHIR, C-CDA extraction, prior auth) to the closest prebuilt app before hand-rolling an integration. Then check whether the landing zone is Data 360 or Health Cloud objects directly, because that changes what downstream automation can assume is populated and when (see [L06](./lessons/L06-ehr-integration-seam.md)).

**"Someone asks if PHI can go through [new AI/analytics feature]."** Stop and check the BAA scope before building anything. Whether Data 360, Agentforce, or the Einstein Trust Layer are covered by a Health Cloud BAA for PHI was not confirmed in this guide's research — treat it as an open compliance question to escalate, not an engineering assumption to make silently (see [L08](./lessons/L08-consent-phi-and-sharing.md) and cross-link to [Healthcare & Telehealth Engineering](../healthcare-telehealth-engineering/_index.md) for the BAA posture generally).

**"Apex code that reads PHI is behaving differently since an org upgrade."** Check whether it's running on API v67.0+ and whether it used `WITH SECURITY_ENFORCED` (removed at v67) or relied on system-mode defaults. The user-mode-by-default change is the single biggest recent shift in how permission enforcement works for exactly this kind of code (see [L08](./lessons/L08-consent-phi-and-sharing.md)).

---

## Setup that pays rent

The instrument that's cheapest before you need it and most expensive after is **enforcement mode on Apex that touches PHI.** Write every new SOQL/SOSL/DML statement against clinical objects with `WITH USER_MODE` (API v67+) rather than assuming system-mode defaults still apply — retrofitting this across an existing codebase after a security review flags it is a much larger project than writing it correctly the first time.

- **Decide the clinical data model early, and migrate off the managed package deliberately.** Mixing the legacy `HealthCloudGA__` pattern (Case-based care plans) with the FHIR-aligned model in the same org creates two sources of truth for the same clinical facts. Pick one path per data type and document which.
- **Model consent by channel and purpose from the start**, even if the first release only needs a single opt-in. A flat consent flag is the kind of shortcut that becomes a migration project the moment a second communication channel or a second regulatory purpose shows up.
- **Configure the Patient Card and Timeline per persona before broad rollout**, not after users complain they can't find things. The components exist precisely so different roles see different summaries — a single generic card is leaving the tool's actual value on the table.
- **Pick your EHR integration path (Data 360 landing zone vs. direct Health Cloud objects vs. native FHIR API) deliberately, and write it down.** Since most newer MuleSoft Direct apps land data in Data 360 rather than Health Cloud objects directly, downstream automation that assumes "the object is populated the moment the EHR sends data" will quietly break unless the team agrees where that assumption is actually true.
- **Get BAA coverage confirmed in writing for every system PHI will touch — including newer AI and analytics features — before PHI reaches them,** not after. This guide could not confirm BAA coverage for Data 360, Agentforce, or the Einstein Trust Layer; that gap needs a business/compliance answer before an engineering team treats it as safe.

The pattern underneath all of it: the domain layer gives you enormous standard-object leverage, but every one of those instruments is a *configuration surface* someone has to point correctly — nothing here enforces the right choice for you.

---

## See also

- [Concepts — the route up](./concepts.md) — the 10-rung ladder these instruments serve.
- [Dictionary](./dictionary.md) — precise definitions of the object and product names used above.
- [Rubric](./rubric.md) — rate yourself 1-10.
- [Debug](./debug.md) — the debugging playbook for when these tools disagree with each other.
- [Healthcare & Telehealth Engineering](../healthcare-telehealth-engineering/_index.md) — the regulatory/BAA/HIPAA posture this guide defers to rather than re-teaching.
- [Salesforce Platform Development](../salesforce-platform-development/_index.md) — the underlying platform mechanics (sharing, encryption, `WITH USER_MODE`) Health Cloud configures rather than reinvents.
</content>
