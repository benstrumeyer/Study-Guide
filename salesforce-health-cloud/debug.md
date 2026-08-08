# Debugging Playbook: Health Cloud

> When patient data goes missing, looks wrong, or won't move, the bug is rarely "in the code" — it's in one of four seams: FLS/sharing, the FHIR-aligned data model, the EHR integration path, or component configuration.

**Tier:** Reference / cross-cutting
**Lesson handle:** `debug`

## Intuition

Picture a hospital's medical records department, but the "department" is actually four separate rooms connected by pneumatic tubes: a room where the EHR drops off paperwork, a mail-sorting room (integration middleware) that decides which tray each document goes in, a filing room (the Salesforce objects) where clerks refuse to hand you a folder unless your badge clears them for it, and a front desk (the Patient Card and Timeline) that only displays what someone configured it to display. When a clinician says "I don't see the patient's latest lab result," the bug could be sitting in any of those four rooms — the EHR never sent it, the mail sorter dropped it in the wrong tray, the filing clerk is legitimately withholding it because your badge doesn't clear, or the front desk was never told to display that kind of paperwork at all.

Most Health Cloud debugging time is not spent reading stack traces. It's spent figuring out *which room* the problem is in, because each room has a completely different debugging technique and a completely different owner. A great Apex debugger who doesn't think to ask "was this record even ingested by the MuleSoft app, or is it sitting in Data Cloud/Data 360 and never made it into a Health Cloud object at all?" will spend a day stepping through code that was never going to touch the missing data.

## What's actually happening

Health Cloud (rebranded Agentforce Health, API surface unchanged) is not one system — it's a data model layered on the core Salesforce platform, fed by an integration layer that increasingly lands data in Data Cloud/Data 360 rather than directly in Health Cloud objects, displayed through components that are explicitly configured rather than automatic, and gated by the platform's standard sharing and field-level security. A "the data isn't showing up" bug can originate in any layer, and the layers don't share a debugging surface — you can't set an Apex breakpoint inside a MuleSoft Direct integration app, and you can't inspect FLS from the Patient Card configuration screen.

Two platform facts change how you should read most Health Cloud symptoms in 2026:

First, **Apex now defaults to user mode in API 67.0** — SOQL, SOSL, DML, and `Database` methods enforce the running user's object and field permissions unless code explicitly opts into system mode. Code that read PHI fine under an older API version, or that never needed `WITH SECURITY_ENFORCED` because it ran in system mode by default, can silently return fewer rows or throw on write after a recompile at the new version — with no code change at all. This is the single most likely explanation for "it worked yesterday" bugs in a clinical org that recently moved to Summer '26.

Second, **most of the newer EHR-ingestion apps land data in Data Cloud/Data 360, not in Health Cloud objects directly.** If a clinician expects a lab result to appear on the Enhanced Health Timeline and it doesn't, the honest first question is not "why is the Timeline broken" but "did this data ever reach a Health Cloud object, or is it sitting one layer upstream in Data 360 waiting on a mapping/sync step nobody finished." Confusing "the record is missing" with "the record display is broken" wastes enormous time.

The rest of the taxonomy follows from the object model itself. Health Cloud began life as a managed package (`HealthCloudGA__` namespace) with patients modeled as Individual (Account+Contact) and care plans lookup'd to `Case`. That pattern is superseded, but it's still what a lot of blog posts, Stack Exchange answers, and older internal documentation describe. If you're debugging an org built years ago, you may genuinely be looking at legacy managed-package objects; if you're debugging a modern build, you're looking at the FHIR-aligned Clinical Data Model and standard Care Program objects instead. Treating these as interchangeable — searching for `HealthCloudGA__` fields in an org that was built on the newer model, or vice versa — is a common false trail (see below).

```mermaid
flowchart TD
    A["Symptom: clinician says<br/>data is missing or wrong"] --> B{"Does the record exist<br/>anywhere in Salesforce?"}
    B -- "No" --> C{"Did it ever leave<br/>the EHR?"}
    C -- "Unknown" --> D["Check MuleSoft Direct app<br/>run history / logs"]
    C -- "Yes, confirmed sent" --> E{"Did it land in<br/>Data Cloud/Data 360<br/>instead of a Health<br/>Cloud object?"}
    E -- "Yes" --> F["Mapping/sync step from<br/>Data 360 into Health Cloud<br/>objects is the suspect"]
    E -- "No, nowhere" --> D
    B -- "Yes, record exists" --> G{"Does the current user<br/>have FLS + object access<br/>+ sharing to it?"}
    G -- "No" --> H["Permissions/sharing bug<br/>not a data bug -<br/>check API 67 user-mode<br/>Apex behavior first"]
    G -- "Yes" --> I{"Is the object type<br/>configured to appear on<br/>the Patient Card or<br/>Timeline component?"}
    I -- "No" --> J["Configuration gap,<br/>not a code bug"]
    I -- "Yes" --> K["Now it's an actual<br/>application bug -<br/>start real debugging"]
```

## The workflow (copy this)

**1. Restate the symptom as a data-location question, not a UI question.**
"The Timeline is broken" is not debuggable. "The clinician expected to see a `MedicationRequest` for patient X and doesn't" is. Get the exact object, the exact patient, and the exact place the data was expected to appear.

**2. Bisect the pipeline before touching Apex.**
Work backward from the UI: does the component render at all for other patients? Does the record exist as a Health Cloud object (query it directly, bypassing the UI)? If it doesn't exist as a Health Cloud object, does it exist in Data Cloud/Data 360? If it doesn't exist there either, did the EHR side ever send it? Each "no" tells you which room the bug is in, and you stop climbing the pipeline the moment you find the layer where the data disappears.

**3. Separate "can't see it" from "isn't there."**
Before assuming a sharing or FLS problem, re-run the same query as an admin or with elevated access. If the record appears, you have a permissions bug, not a data bug — and given the API 67.0 user-mode default, permissions bugs are now the first thing to suspect after any recent API version bump, not the last.

**4. Check configuration before code.**
The Patient Card is built from components configured in the Health Cloud Lightning Admin app; the Enhanced Health Timeline only shows object types it's been explicitly told to show. A missing entry is a one-line configuration change, not a defect. Confirm the object type is in the configured list before you go looking for a bug in how it's populated.

**5. Confirm which data model you're actually looking at.**
If the org predates the FHIR-aligned Clinical Data Model, you may be dealing with managed-package objects (`HealthCloudGA__` namespace, Case-based care plans) rather than the modern `ClinicalEncounter`/`HealthCondition`/`MedicationRequest` family. Don't debug one model's problem by reading documentation for the other.

**6. Reproduce with the smallest possible actor.**
A single Apex anonymous-execution query (or equivalent minimal read) run as the affected user, isolating one object and one record, tells you more in thirty seconds than reading through Flow or LWC logic. If the minimal query already fails to return the record, the bug is upstream of every layer of UI you were about to debug.

**7. Only after locating the layer, debug that layer with its native tools.**
Apex layer: debug logs, `WITH USER_MODE` behavior, standard SOQL/SOSL tooling. Integration layer: the MuleSoft Direct app's own run/error history. Configuration layer: Setup screens, not code. Don't reach for Apex debug logs to diagnose a MuleSoft mapping problem, or vice versa — you'll find nothing, because the failure isn't in the layer you're instrumenting.

## Produce the artifact

For any nontrivial Health Cloud bug, write down a short pipeline trace before proposing a fix — even three or four lines. It forces the bisection step and gives whoever reads it (including future-you) a record of which layer was actually at fault, since the surface symptom ("data missing") is compatible with causes in any of four unrelated systems.

```text
Symptom: Patient X, expected MedicationRequest record, not visible on Timeline

Trace:
1. Record exists as Health Cloud object?      -> YES (confirmed via direct query as admin)
2. Current user has FLS/sharing to it?         -> NO  (query as affected user returns 0 rows)
3. Conclusion: sharing/FLS issue, not a data or config problem
4. Suspect: org recently moved to API 67.0 (Summer '26); check whether the
   Apex class serving this query relied on system-mode defaults or an
   explicit WITH SECURITY_ENFORCED clause that no longer compiles/behaves
   the same way under WITH USER_MODE.
```

This is deliberately boring. That's the point — a bisection trace turns "I spent two days in Apex and found nothing" into "I spent ten minutes and ruled out three of four layers before I even opened the debugger."

## Pitfalls

**Debugging the display layer when the data never arrived.** The Patient Card and Timeline are the most visible surface, so they're where people start looking. But they can only show what exists as a Health Cloud object and is configured to display it. If the record was never ingested — or landed in Data Cloud/Data 360 and never made it across into a Health Cloud object — no amount of component debugging will find it.

**Assuming the managed-package model when the org is on the FHIR-aligned model, or vice versa.** These are two different generations of the same product with overlapping-but-different object names and patterns. Mixing them — for instance searching for a Case-based care plan lookup in an org that uses standard `CarePlan` objects, or expecting `HealthCloudGA__`-namespaced fields in a modern build — sends you looking in the wrong schema entirely.

**Treating the API 67.0 user-mode default as "someone changed permissions."** The actual cause is often that nobody changed anything — the platform default changed underneath code that was written assuming the old default, or that relied on `WITH SECURITY_ENFORCED`, which no longer exists as of v67.0 and must be replaced with `WITH USER_MODE`. Don't go hunting through permission-set change history before checking the API version the org is running against.

**Assuming a broad inbound FHIR API exists.** Only two named FHIR-compliant APIs are confirmed for Health Cloud: the FHIR Questionnaire API and the FHIR Prior Authorization Submission API. If a bug report assumes some general-purpose FHIR resource endpoint that isn't one of those two, verify the integration is actually going through a MuleSoft Direct app or custom integration rather than a native FHIR server that may not exist for that use case.

**Guessing at the care-team sharing mechanism.** It's confirmed that care team members get access and that record-level sharing rules can partition by facility, region, or business unit — but the underlying mechanism (Apex managed sharing, a sharing object, a specific reason code) is not confirmed anywhere in this guide's research. If a sharing bug looks like it involves care team visibility, don't debug it by assuming a specific implementation you haven't verified in the actual org — inspect the org's own sharing configuration directly rather than pattern-matching to a blog post.

**Confusing a licensing/edition gap for a bug.** If a feature genuinely doesn't exist for the org's edition or SKU, no amount of debugging will produce it. Pricing and edition gating for Health Cloud were not verified in this guide's research — if a symptom looks like "this capability just isn't available," escalate to confirm licensing before continuing to debug it as a defect.

**Assuming PHI can safely flow into Data 360 or an Agentforce/LLM feature because "it's all Salesforce."** Whether the Health Cloud BAA extends to Data 360, Agentforce agents, or the Einstein Trust Layer was not confirmed. A pipeline that quietly routes PHI through one of those surfaces is a compliance question to raise, not a data-flow inefficiency to silently accept once you've traced it.

## Terms used

- **BAA (Business Associate Agreement):** the HIPAA contract Salesforce signs before PHI may enter an org; a prerequisite for compliance, not a guarantee of it.
- **FLS (Field-Level Security):** per-field read/write permission on the platform, enforced automatically under user-mode Apex execution.
- **User mode / system mode (Apex):** whether a database operation enforces the running user's object and field permissions (user mode, the API 67.0 default) or bypasses them (system mode).
- **`WITH USER_MODE`:** the SOQL clause that replaces the removed `WITH SECURITY_ENFORCED` as of API v67.0, explicitly enforcing user-mode security on a query.
- **Managed package (`HealthCloudGA__`):** the original, now-superseded way Health Cloud shipped features, distinct from the modern standard-object build.
- **FHIR-Aligned Clinical Data Model:** the modern Health Cloud clinical object set (`ClinicalEncounter`, `MedicationRequest`, etc.), aligned to FHIR R4 and enabled via a Setup toggle.
- **Data Cloud / Data 360:** the renamed unified data platform many newer EHR-ingestion integration apps land data into, upstream of Health Cloud objects rather than inside them.
- **Patient Card / Enhanced Health Timeline:** configurable display components that show only the object types and fields they've been explicitly set up to show.
- **Bisection (in this context):** working backward through the EHR-to-integration-to-object-to-sharing-to-display pipeline one layer at a time to isolate where data or access actually breaks down.

## Going deeper

This playbook assumes familiarity with where data is supposed to live and flow in a Health Cloud org. For the object models referenced above, see the clinical data model lesson and the care programs lesson in this guide's ladder — `./lessons/L03-clinical-data-model-fhir.md` and `./lessons/L04-care-programs-and-enrolment.md`. For the integration pipeline itself, see `./lessons/L06-ehr-integration-seam.md`. For the sharing, consent, and PHI posture referenced throughout the pitfalls above, see `./lessons/L08-consent-phi-and-sharing.md`, and for the audit/retention angle on "why can't I see history for this field," see `./lessons/L09-audit-retention-and-volume.md`.

For the underlying platform mechanics — user-mode vs. system-mode Apex, FLS, and sharing generally, which apply far beyond Health Cloud — see `../salesforce-platform-development/_index.md`. For the regulatory and BAA questions that show up as "is this actually allowed," not "is this actually broken," see `../healthcare-telehealth-engineering/_index.md`.
