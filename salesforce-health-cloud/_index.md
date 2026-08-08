# Salesforce Health Cloud

> Health Cloud as a domain layer on top of the Salesforce platform.

## The ladder

1. [What Health Cloud Actually Adds, and What It Is Not](./lessons/L01-what-health-cloud-adds.md) — Health Cloud as a domain layer of ~40 data models over 80+ standard objects on core Salesforce — plus the four confusable product names and the legacy managed package.
2. [Identity: Patients Are Person Accounts](./lessons/L02-person-accounts-and-identity.md) — The identity layer — Person Accounts for patients, business accounts for payers/facilities/provider orgs, Contacts for organisational roles, plus Identifier, PersonName, PersonLanguage.
3. [The Clinical Data Model and Its FHIR Alignment](./lessons/L03-clinical-data-model-fhir.md) — The FHIR R4-aligned Clinical Data Model, its Setup toggle, the core clinical objects, terminology via CodeSet, and the projection principle.
4. [Care Programs and Enrolment](./lessons/L04-care-programs-and-enrolment.md) — CareProgram, the enrolment junction CareProgramEnrollee, eligibility rules, team, products, goals — and the CRM objects the model reaches into.
5. [The 360 View Is Assembled, Not Shipped](./lessons/L05-patient-card-and-360-view.md) — Patient Card configuration, the Enhanced Health Timeline as a configured Lightning component, and per-persona page design.
6. [The EHR Seam: FHIR, HL7, and Where Data Actually Lands](./lessons/L06-ehr-integration-seam.md) — Supported standards, the two confirmed native FHIR APIs, MuleSoft Direct apps, the Accelerator for Healthcare, and the Data 360 landing-zone signal.
7. [Clinical Versus Non-Clinical Workflows](./lessons/L07-clinical-vs-nonclinical-workflows.md) — Where the clinical boundary sits, why most Health Cloud work is legitimately administrative, and what changes when it is not.
8. [Consent, PHI, and How the Sharing Model Expresses Care Relationships](./lessons/L08-consent-phi-and-sharing.md) — The core four-level Consent Data Model versus care team–based sharing — two different problems people constantly conflate — plus the v67 user-mode change.
9. [Audit, Retention, and Operating a Clinical Org at Volume](./lessons/L09-audit-retention-and-volume.md) — BAA as precondition, Shield encryption, Event Monitoring, and Field Audit Trail with FieldHistoryArchive and HistoryRetentionPolicy.
10. [Health Cloud or Core Objects: Making the Call and Owning It](./lessons/L10-health-cloud-or-core-objects.md) — The genuine adopt-or-build tradeoff, sequencing by reversibility, and the three architect judgments that decide whether the org survives its own choices.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
</content>
</invoke>
