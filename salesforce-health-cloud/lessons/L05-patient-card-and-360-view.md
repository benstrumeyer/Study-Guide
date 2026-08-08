# L05 — The 360 View Is Assembled, Not Shipped

> There is no "patient 360 screen" hiding in Health Cloud waiting to be turned on. There is a record page, a set of configurable components, and a series of decisions — some of them clinical-safety decisions — about which of dozens of objects get to show up on it.

**Tier:** Intermediate
**Lesson handle:** Configure a Patient Card, drop an Enhanced Health Timeline on a record page, and decide — by persona, not by default — which objects populate it.

---

## Intuition

Imagine you inherit a hospital's central nursing station. On day one you might picture something like an airline cockpit: one console, every gauge visible at once, nothing hidden. That is not what you get, and it is not what you'd actually want. What you get instead is a station with a wall of mounting brackets. Someone has to decide which monitors go on the wall, in what order, showing which feed, at what refresh rate — and someone has to decide that a monitor showing "every lab draw from the last five years, unfiltered" is worse than useless: it's actively dangerous, because the one abnormal result gets lost in five hundred normal ones.

That's the correct mental model for what people casually call "the patient 360 view" in Health Cloud. It isn't a screen. It's an assembly: a **Patient Card** you configure from an admin app, an **Enhanced Health Timeline** component you drop onto a record page and then tell explicitly which object types it's allowed to show, and a scattering of related lists and other Lightning components around them. Nothing about this is monolithic. Nothing ships pre-filled with sensible defaults for your organization, because your organization's definition of "sensible" — what a care coordinator needs to see versus what a pharmacist needs to see versus what an intake agent needs to see — is not something Salesforce can know in advance.

This matters more than it sounds like it should, because the instinct of a new admin (or a new engineer being handed the task) is to try to be comprehensive: drop every object type in the timeline configuration, show every related list, give everyone the same maximal page so nobody complains they're missing something. That instinct is exactly backwards, and this lesson exists to talk you out of it.

---

## What's actually happening

### The record page is the canvas, not the artifact

A Health Cloud patient record — the Person Account for that patient — is, underneath everything, an ordinary Salesforce record with an ordinary Lightning record page. Record pages in Salesforce are themselves compositions: a grid of regions, and each region holds a component. Some of those components are generic platform components (a related list, a highlights panel, a Chatter feed). Some of them are Health Cloud–specific components built for this domain, and the two that matter most for the "360 view" mental picture are the **Patient Card** and the **Enhanced Health Timeline**.

Neither of these is "the patient record." They are both views over the patient record and the various clinical, program, and administrative objects connected to it. You could, in principle, delete both of them from a page and the patient's data would be completely unaffected — you'd just have lost your assembled view of it. That's the tell that you're dealing with a presentation-layer artifact, not a data-layer one, and it's worth holding onto that distinction for the rest of this lesson.

### The Patient Card: configured, not generated

The Patient Card is the compact identity-and-context summary that typically anchors the top of a patient's record page — the equivalent of the chart cover sheet a clinician glances at before opening the full record. What fields and information appear on it is not inferred by Salesforce from your org's schema. It is built explicitly, from the **Health Cloud Lightning Admin app**, through a **Patient Card Configuration → New** flow. An admin creates a configuration record that says, in effect, "for this card, show these fields, in this arrangement." That configuration is then associated with the record page (or pages) where the card should appear.

Because it's a configuration record rather than hardcoded markup, you can build more than one Patient Card configuration and apply different ones to different contexts — a shorter card for a triage view, a more detailed one for a care coordinator's workspace. The card is a template you fill in, not a fixed layout you inherit.

### The Enhanced Health Timeline: a component, not a data model, that draws on a data model

This is where people most often blur two different things together, so it's worth separating them precisely.

There is a **Timeline data model** — a named data model in Health Cloud's domain layer, alongside things like Unified Health Scoring. This lesson is not going to claim internals for either of these that weren't independently confirmed; what's confirmed is that they exist as named models in the domain layer, and their job, at the concept level, is to support the idea of "events over time" and "a computed summary score" respectively as first-class domain concepts rather than something every org has to invent from scratch. Treat them as concepts to be aware of, not as object schemas to memorize from this lesson.

Separately, and more concretely useful day to day, there is the **Enhanced Health Timeline** — a Lightning component. You drop it onto a record page the same way you'd drop any other component: drag it into a region in the page builder. Once it's there, it does not automatically know what to show. You configure it — explicitly telling it which object types are eligible to appear as timeline entries. This is the single most important operational fact in this lesson: **the timeline shows what you configured it to show, not "everything that happened to this patient."**

Why does that configuration step exist at all, instead of the component just introspecting the schema and showing every related clinical object it can find? Because a timeline that includes literally everything is not more informative than a curated one — it's less informative, in the way that a search engine returning every page on the internet is less useful than one returning ten relevant ones. Concretely:

- If you configure the timeline to include every `CareObservation` your integration pipeline ever ingests, you can end up with a scroll of routine vitals entries so long that the one entry that actually mattered — a flagged result, a status change — is buried on page six of an infinite-scroll list nobody reaches. A timeline that's unreadable is a timeline nobody reads, which is functionally the same as no timeline.
- If you configure the timeline to *exclude* `AllergyIntolerance` because it seemed like a "point in time" fact rather than a "timeline event," you have created a genuine safety gap. A clinician or care coordinator scanning a patient's timeline for context, who never sees the allergy because it was never surfaced there, can act on incomplete information. This is not a hypothetical edge case — it is exactly the kind of omission that timeline curation is supposed to prevent, and exactly the kind it can also cause if done carelessly.

So the two failure modes sit on opposite ends of the same dial: too much noise buries the signal; too little coverage hides something that matters. There is no universal correct setting for that dial. It has to be reasoned about, object by object, for the population and the persona the page serves — which is precisely why the Enhanced Health Timeline is a configuration surface and not a fixed report.

### The other pieces around the edges

Beyond the Patient Card and the timeline, a typical assembled patient view also leans on ordinary Lightning building blocks: related lists (a `CareProgramEnrollee` related list showing active enrollments, a related list of open `ClinicalServiceRequest` records), path components, Chatter, and whatever custom Lightning Web Components an org has built for its own workflows. None of this is exotic — it's the same record-page composition model used everywhere else on the platform. The domain-specific part is only in *which* Health Cloud components (Patient Card, Enhanced Health Timeline) you're composing alongside the generic ones, and which objects you've told those domain components to draw from.

```mermaid
flowchart LR
    subgraph Sources["Underlying objects"]
        CE["ClinicalEncounter"]
        HC["HealthCondition"]
        MR["MedicationRequest"]
        AI["AllergyIntolerance"]
        CO["CareObservation"]
        CPE["CareProgramEnrollee"]
        CSR["ClinicalServiceRequest"]
    end

    subgraph Page["One Lightning record page"]
        PC["Patient Card<br/>(Patient Card Configuration)"]
        THL["Enhanced Health Timeline<br/>(configured object list)"]
        RL["Related Lists<br/>(standard Lightning components)"]
    end

    CE --> THL
    HC --> THL
    MR --> THL
    AI --> THL
    CO --> THL
    CPE --> PC
    CPE --> RL
    CSR --> RL
    HC --> PC

    PC --> Record["Patient Record Page<br/>(what the user actually sees)"]
    THL --> Record
    RL --> Record
```

The point of that diagram isn't the specific object names — it's the shape: several distinct objects, each with its own storage and its own lifecycle, converging through configured components onto a single page. Nothing in that diagram is "the patient's data." It's several sources funneled through a view.

### Per-persona pages: the design move this all sets up

Once you accept that the view is assembled rather than shipped, the next question answers itself faster than it seems like it should: if you're going to configure a Patient Card and a timeline anyway, why would you configure exactly one of each for every user in the org?

A care coordinator managing a `CareProgramEnrollee`'s ongoing plan needs to see enrollment status, goals, upcoming service appointments, and a timeline weighted toward program milestones and care-team activity. A pharmacist reviewing medication safety needs `MedicationRequest`, `MedicationStatement`, `MedicationAdministration`, `MedicationDispense`, and — non-negotiably — `AllergyIntolerance`, front and center, with program enrollment status probably irrelevant to their task. An intake agent doing initial registration needs identity fields, insurance/coverage basics, and almost nothing clinical. A benefits specialist working prior authorization or eligibility needs coverage and program objects and has no legitimate reason to be looking at clinical encounter notes at all.

Two different arguments push you toward building distinct pages for these personas rather than one shared page everyone tolerates:

1. **Usability.** A page trying to serve every persona at once either becomes enormous — scroll fatigue, cognitive overload, the important thing for *this* user's task buried among things relevant only to other roles — or it gets trimmed down to a lowest-common-denominator view that underserves everyone. Neither outcome is acceptable when the page is used all day, every day, by people making decisions under time pressure.
2. **Minimum-necessary.** This is the same principle that governs consent and PHI access generally (covered properly in the next lesson): a person should see what their role requires and not more. An intake agent's page showing full clinical history isn't just cluttered — it's exposing PHI that role has no operational need to see, purely because it was easier to build one page than several. Page-level scoping is a practical, everyday way that "minimum necessary" gets enforced in the interface, even when it doesn't touch record-level sharing at all.

Concretely, this means multiple record pages (or multiple Lightning App Builder page variations assigned by app, profile, or record type), each carrying its own Patient Card configuration and its own Enhanced Health Timeline object list, tuned to what that persona actually does. It's more setup work than one shared page. It is worth it in the same way that a hospital having a separate pharmacy dispensing screen and a separate front-desk check-in screen is worth it, even though both screens ultimately touch "the same patient."

```mermaid
flowchart TD
    Start["New page or page review"] --> Who{"Who is the primary user<br/>of this page?"}

    Who -->|"Care coordinator"| CC["Emphasize:<br/>CareProgramEnrollee, goals,<br/>service appointments,<br/>care-team timeline entries"]
    Who -->|"Intake / registration agent"| IA["Emphasize:<br/>identity fields, coverage basics<br/>De-emphasize or omit:<br/>clinical encounter detail"]
    Who -->|"Pharmacist"| PH["Emphasize:<br/>MedicationRequest/Statement/<br/>Administration/Dispense,<br/>AllergyIntolerance (always shown)"]
    Who -->|"Benefits specialist"| BS["Emphasize:<br/>coverage, prior authorization,<br/>program eligibility<br/>De-emphasize or omit:<br/>clinical notes"]

    CC --> Check{"Does the resulting timeline<br/>still surface every<br/>safety-relevant object<br/>for this persona's task?"}
    IA --> Check
    PH --> Check
    BS --> Check

    Check -->|"No — something safety-relevant<br/>got trimmed for tidiness"| Fix["Add it back.<br/>Readability never wins<br/>over safety-relevant coverage."]
    Check -->|"Yes"| Ship["Configure Patient Card +<br/>Enhanced Health Timeline<br/>for this persona's page"]
    Fix --> Check
```

### Why this is unavoidably a fan-out, and where the performance conversation actually lives

It's worth naming the shape of the problem plainly: any assembled 360-style view, by construction, is a query fan-out. The Patient Card and Enhanced Health Timeline are both, structurally, "go collect records from several different objects, related to this one patient, and render them together." That's true regardless of how carefully you scope the object list — even a well-curated timeline is still querying multiple objects and joining the results into one visual stream.

The techniques for making that fan-out fast — indexing strategy, query selectivity, caching, pagination, lazy-loading components, avoiding N+1-style patterns in custom Lightning components — are core Salesforce platform techniques, not something specific to Health Cloud. They belong with `salesforce-platform-development`, and this lesson isn't going to reinvent that material here.

What *is* specific to this domain, and worth stating clearly so it doesn't get lost in a performance conversation, is the constraint that governs how far you're allowed to go in solving the performance problem: **you cannot trim safety-relevant data out of the view in order to make it faster.** If a timeline is slow because it's pulling in allergy, medication, and condition data alongside everything else, the fix is better engineering of the fan-out — not quietly dropping `AllergyIntolerance` from the configured object list because it's one fewer query. Performance and safety-relevant coverage are separate axes. You are allowed to be clever about the first one. You are not allowed to trade away the second one to buy speed on the first.

---

## The workflow (copy this)

1. **Start from the persona, not from the object list.** Before opening any configuration screen, write down: who uses this page, what task are they doing, what decision does this page need to support. If you can't answer that in a sentence, you're not ready to configure anything yet.
2. **Configure a Patient Card** in the Health Cloud Lightning Admin app (Patient Card Configuration → New) with the fields that identity-check and orient this persona for their task — not every field that exists on the patient record.
3. **Drop the Enhanced Health Timeline component** onto the record page (or page variation) for this persona, then explicitly configure which object types feed it. Don't accept a default you haven't reasoned about.
4. **Run the safety check before the readability check.** For this persona's task, list every object type that would be dangerous to omit (allergies, active medications, open service requests — whatever applies to the task). Confirm every one of them is in the configured object list. Only after that's satisfied, trim for readability.
5. **Add related lists and other components** for anything structured that doesn't belong in the timeline narrative but still needs to be visible — enrollment status, coverage details, open cases.
6. **Repeat per persona**, rather than converging everyone back onto one shared page out of expedience. If two personas' pages end up nearly identical, that's fine — it means they were already well-aligned, not that you wasted effort building two.
7. **Treat "we added a new object type to the org" as a trigger to revisit every existing timeline configuration**, not just the page someone happened to be working on. A new clinically significant object (a new kind of allergy record, a new medication-related object) that isn't retrofitted into the relevant timelines is a silent gap, not a deferred task.

---

## Produce the artifact

Write down, for one persona relevant to your context (pick care coordinator, pharmacist, intake agent, or benefits specialist — or a real one from your own org if you have one):

1. A one-paragraph description of that persona's core task on this page.
2. The Patient Card field list you'd configure for them — five to ten fields, not fifty.
3. The Enhanced Health Timeline object list you'd configure for them, with one sentence per object justifying why it's in scope for this persona's task.
4. One object you deliberately *excluded* from the timeline for this persona, and why excluding it doesn't create a safety gap for the task this persona actually performs (as opposed to a task some other persona performs, which is a different page's problem).

That last item is the exercise that matters most. Anyone can list what to include. Justifying an exclusion, specifically enough that you'd be comfortable defending it if a patient were harmed by something not appearing on that page, is the actual skill this lesson is teaching.

---

## Pitfalls

- **Treating "the patient 360" as a single named thing you can go turn on.** It isn't a feature toggle. It's an ongoing configuration exercise across the Patient Card, the Enhanced Health Timeline, and whatever else you compose onto the page. Anyone who asks "did we build the 360 view yet" needs to be asking a more specific question.
- **Configuring one maximal timeline and reusing it everywhere.** This is the most common failure mode because it's the path of least resistance — one configuration to build and maintain instead of several. It produces exactly the unreadable, everything-included timeline this lesson warned about, and it means every persona is looking at data scoped for someone else's job.
- **Configuring a minimal timeline for readability without doing the safety pass first.** The inverse mistake, and arguably worse: trimming aggressively to keep the timeline clean, without deliberately checking that nothing safety-relevant got cut. A short, readable, *unsafe* timeline is worse than a long, cluttered, complete one.
- **Confusing the Timeline and Unified Health Scoring data models with the Enhanced Health Timeline component.** The models are named domain concepts in the data layer; the component is a configurable UI element you drop on a page. They're related in spirit but not the same kind of thing, and this lesson deliberately didn't claim internals for the models that weren't independently confirmed — don't fill that gap with guesses when you go looking at your own org.
- **Assuming a slow assembled view has to be fixed by removing data.** It's tempting, under pressure from a slow page, to quietly narrow the configured object list. Check with `salesforce-platform-development` techniques (indexing, selectivity, caching, lazy loading) before you touch what's safety-relevant. Speed is negotiable. Coverage of allergies, active medications, and open clinical requests generally is not.
- **Building per-persona pages once and never revisiting them.** New objects get added to orgs over time — new integration feeds, new domain models turned on. A timeline configuration that was complete on the day it was built silently drifts out of date if nobody re-checks it against what's new in the schema.

---

## Terms used

- **Patient Card** — a compact, configured identity-and-context summary component, typically anchored near the top of a patient's record page; built via Patient Card Configuration in the Health Cloud Lightning Admin app, not auto-generated from the schema.
- **Patient Card Configuration** — the admin-app object/flow (New → configure fields and arrangement) used to define what a given Patient Card shows.
- **Enhanced Health Timeline** — a Lightning component placed on a record page that renders a chronological stream of events; which object types are eligible to appear in it is explicitly configured, not automatic.
- **Timeline (data model)** — a named data model in Health Cloud's domain layer supporting the general concept of "events over time" as a first-class construct. Internals not covered here beyond its existence as a named model.
- **Unified Health Scoring (data model)** — a named data model in Health Cloud's domain layer supporting computed summary scoring. Internals not covered here beyond its existence as a named model.
- **Lightning record page** — the standard Salesforce page-composition surface (a grid of regions, each holding a component) that hosts the Patient Card, the Enhanced Health Timeline, related lists, and any custom components.
- **Related list** — a standard Lightning component showing records related to the current record via a lookup or master-detail relationship; not Health Cloud–specific, but a common building block on assembled patient pages.
- **Persona-scoped page** — a record page (or page variation, assigned by app/profile/record type) built for a specific role's task rather than shared across all roles.
- **Minimum-necessary** — the principle that a user should be able to see the data their role requires to do its task, and no more; applied here at the interface-design level rather than the record-sharing level.
- **Query fan-out** — the structural pattern where a single view is assembled by querying and joining several distinct objects; inherent to any 360-style view regardless of how well the object list is curated.

---

## Going deeper

- The performance mechanics of a query fan-out like this — indexing, selectivity, caching, and lazy-loading patterns for components like the Enhanced Health Timeline — are core-platform material, not domain-specific. See `../../salesforce-platform-development/_index.md`.
- The minimum-necessary and safety-coverage reasoning in this lesson is the interface-design half of a bigger conversation. The record-sharing half — how care-team-based access, consent, and the platform's Consent Data Model interact to control who can even query these objects in the first place — is [L08 — Consent, PHI, and How the Sharing Model Expresses Care Relationships](./L08-consent-phi-and-sharing.md).
- Where the objects that feed the timeline actually come from — the Clinical Data Model and its FHIR alignment — is covered in [L03 — The Clinical Data Model and Its FHIR Alignment](./L03-clinical-data-model-fhir.md).
- The enrollment-side objects (`CareProgramEnrollee` and friends) that a care-coordinator persona's page would lean on are covered in [L04 — Care Programs and Enrolment](./L04-care-programs-and-enrolment.md).
- How data actually arrives from an EHR to populate any of this in the first place is covered in [L06 — The EHR Seam: FHIR, HL7, and Where Data Actually Lands](./L06-ehr-integration-seam.md).
