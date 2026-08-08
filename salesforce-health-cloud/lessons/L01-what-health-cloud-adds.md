# What Health Cloud Actually Adds, and What It Is Not

> Health Cloud is a domain layer of roughly 40 data models over 80+ standard objects on core Salesforce — plus the four confusable product names and a legacy managed package still floating around underneath it.

**Tier:** 1/10 - What Health Cloud Actually Adds, and What It Is Not | **Lesson handle:** `what-health-cloud-adds`

## Intuition

Picture Salesforce as an empty warehouse: shelving, forklifts, a loading dock, a computer system that can track any box you put on any shelf. That's core Salesforce — objects, records, permissions, automation, a UI builder. It doesn't know or care whether the boxes are invoices, shipping manifests, or patient charts. It's a warehouse for data, generically.

Health Cloud is what happens when someone walks into that warehouse and installs healthcare-specific shelving. They label sections "Clinical Encounters," "Care Programs," "Medication Requests," "Provider Networks." They bolt in a conveyor belt shaped to carry FHIR-formatted boxes in from the hospital next door. They pre-build a few standard loading-dock layouts so a receiving clerk can glance at one screen and see a patient's whole recent history without hunting through every shelf by hand. None of that changes what a warehouse fundamentally is. It's still shelving, still a database, still generic infrastructure underneath — but now it's shelving that speaks the vocabulary of healthcare instead of forcing every healthcare concept to be reinvented from raw boxes and pallets.

That's the single most important thing to hold onto in this whole guide: **Health Cloud is not an application, not an electronic health record (EHR), and not a compliance certificate.** It doesn't replace Epic or Cerner sitting in a hospital's basement running clinical operations. It doesn't make an org HIPAA-compliant by itself. What it actually is: a vocabulary and a set of pre-built standard objects, screens, and integration templates, layered on top of the same core Salesforce platform every other Salesforce product is built on. Once you see it as a layer rather than a product, the rest of this guide — and a lot of confusing marketing language — gets much easier to parse.

## What's actually happening

Strip away the branding for a second and look at the mechanics. Core Salesforce gives you: custom objects, fields, page layouts, Lightning components, automation (Flow, Apex), sharing and permission models, and a general-purpose FHIR-adjacent integration story via middleware. None of that is healthcare-specific. You could build a patient-tracking system from that raw material — plenty of orgs did, before Health Cloud existed — but you'd be inventing your own object names, your own field structures, your own care-team sharing logic, from scratch, on every implementation.

Health Cloud's actual contribution is that someone already did a large chunk of that inventing, and shipped it as standard objects you turn on rather than build yourself. Concretely, that means:

- **A vocabulary.** Standard object names like `CareProgram`, `CareProgramEnrollee`, `ClinicalEncounter`, `HealthCondition`, and dozens more, so two different healthcare orgs built on Health Cloud share a common data shape instead of each reinventing "what a care program even is" as a bespoke custom object.
- **A large object surface.** On the order of 40 named data models — Clinical, Care Program Management, Provider Network Management, Medication Management, Utilization Management, Social Determinants, and many others — spanning 80+ standard objects. You are not expected to use all 40; you turn on the models relevant to what you're building, the same way you wouldn't touch every warehouse shelf on a single order.
- **Configurable, not custom-built, UI.** Components like a patient summary card and a timeline of clinical activity ship as building blocks you configure and drop onto a record page, rather than screens you write from nothing.
- **Integration templates for the EHR seam.** Pre-built middleware apps and a couple of native FHIR-aligned APIs aimed at the specific, recurring problem of getting clinical data out of an EHR and into a Salesforce-shaped record, so that problem doesn't get solved from scratch at every implementation either.

None of that is a new kind of software. It's core Salesforce objects, core Salesforce automation, and core Salesforce sharing — just pre-populated with healthcare's vocabulary and pre-wired with healthcare's common integration patterns. Anything you already know about how core Salesforce objects, permissions, or Apex behave still applies here without modification. Health Cloud doesn't get its own separate rulebook.

**What Health Cloud is explicitly not:**

- **Not an EHR.** It doesn't replace the clinical system of record that actually runs a hospital's or clinic's care delivery. The clinical data model is designed to receive a *projection* of EHR data via integration, not to be the authoritative source that clinicians chart into during a visit.
- **Not a compliance guarantee.** Turning Health Cloud on doesn't make an org HIPAA-compliant, doesn't encrypt PHI fields by default, and doesn't audit access on its own. Compliance is a shared responsibility that involves the org's own configuration choices and separate platform add-ons — that's covered later in this guide (Lesson 8 and Lesson 9), and the regulatory side of it belongs to a different guide entirely.
- **Not a single monolithic app.** There's no one "Health Cloud" screen you log into. It's a layer of objects and configurable components you assemble into whatever workflow your org needs — closer to a kit of parts than a finished product.

### The naming problem, handled directly

If you've read anything about this product recently, you've likely run into at least two different names for it, and possibly four. This is worth untangling explicitly, because the names get used loosely even in Salesforce's own materials, and mixing them up leads to real confusion about what a given feature actually does.

**1. Health Cloud is now branded "Agentforce Health."** As part of a platform-wide rebrand that swept across Salesforce's industry products in 2025–2026, Health Cloud picked up the name "Agentforce Health." This is important to get right in scope: **the rename is branding-level, not a product change.** The developer documentation URL slugs, the help-page titles for the data model objects, the object and API names themselves, and licensing continuity all still say "Health Cloud" underneath the new marketing name. Salesforce's own help content uses both names interchangeably depending on which page you land on. Treat "Health Cloud" and "Agentforce Health" as the same product wearing two labels, and describe it that way rather than picking one name and pretending the other doesn't exist — readers, teammates, and job postings will use both.

**2. "Agentforce for Health" is a different thing** — not the rebranded product itself, but a library of prebuilt AI agent skills and actions aimed at providers, payers, public health, and life sciences use cases. It's something you might layer *on top of* Health Cloud (or not), not another name for Health Cloud itself. The naming similarity to "Agentforce Health" is exactly the kind of thing that causes people to conflate the two in conversation — they are not the same thing, and one is a rebrand while the other is a feature library.

**3. Data Cloud was renamed "Data 360."** This isn't a Health Cloud product at all, but it comes up constantly in Health Cloud material because a lot of the modern EHR-ingestion story — pulling bulk clinical or claims data in from an EMR — routes through it. Same underlying product, new umbrella name, part of the same broader rebrand wave.

**4. Life Sciences Cloud is a genuinely separate product**, not an edition or flavor of Health Cloud. It's Salesforce's post-Veeva-split offering aimed at pharma, biotech, and medtech — patient services, clinical trial recruitment and e-consent, and HCP (healthcare provider) engagement. If you've seen older material describing "Health Cloud for life sciences" patient-services work, a meaningful chunk of that scope has since moved to sit under Life Sciences Cloud instead.

```mermaid
flowchart LR
    A["Health Cloud"] -->|"rebranded to"| B["Agentforce Health<br/>(same objects, same APIs,<br/>docs still say Health Cloud)"]
    C["Agentforce for Health"] -->|"is a"| D["Library of prebuilt AI<br/>agent skills for healthcare<br/>(separate from the rebrand)"]
    E["Data Cloud"] -->|"renamed to"| F["Data 360<br/>(not a Health Cloud product,<br/>but the modern EHR-ingestion path)"]
    G["Life Sciences Cloud"] -->|"is a"| H["Separate product for<br/>pharma/biotech/medtech<br/>(post-Veeva-split)"]
```
**Four names, four different things — a rebrand, a feature library, an unrelated renamed product, and a genuinely separate product.**

### The legacy managed package

Before Health Cloud built directly on core platform objects, it started life as a **managed package** — installed code living in the `HealthCloudGA__` namespace, sitting on top of core Salesforce rather than being made of core Salesforce objects itself. Salesforce's own documentation now says plainly that Health Cloud "has gradually moved away from distributing new features through the managed package," and that most managed-package-era objects "have newer and better alternatives" on the core platform.

Here's the precise language to use, and the language to avoid: the managed package is **legacy** and **superseded** — it is not receiving new feature investment, and current best practice builds on the standard objects instead. It is **not**, as far as anything confirmed here shows, formally **deprecated** or **retired**, and there is no confirmed end-of-life date. Don't write those words about it. The honest description is "older, no longer where new capability lands," not "scheduled for shutdown."

The pattern worth being able to spot and reject on sight is the managed-package-era data shape for patients: **patient modeled as an Individual, meaning a paired Account and Contact record, with a care plan hung off of a Case record.** That reuses Salesforce's generic support-ticket object (`Case`) to represent something clinical, which is a sign the org is built on the old package pattern. The modern equivalent uses standard `CarePlan` objects and a purpose-built care data model instead of overloading a ticketing object. If you inherit an org and see care plans living on Cases, or find yourself about to reach for that pattern in something new, that's your signal to look for the current standard-object equivalent instead — later lessons in this guide (particularly Lesson 4 and Lesson 10) go into what the modern shape actually looks like.

```mermaid
flowchart TD
    subgraph Platform["Core Salesforce Platform"]
        P1["Objects, sharing, automation,<br/>Apex, Lightning — generic"]
    end
    subgraph Domain["Health Cloud Domain Layer"]
        D1["~40 data models,<br/>80+ standard objects<br/>(Clinical, Care Program,<br/>Provider Network, etc.)"]
    end
    subgraph UI["Configured UI"]
        U1["Patient Card,<br/>Enhanced Health Timeline —<br/>assembled from components"]
    end
    Platform --> Domain --> UI
    Legacy["HealthCloudGA__ managed package<br/>(legacy side-branch —<br/>superseded, not deprecated)"] -.->|"older pattern,<br/>e.g. patient-as-Individual<br/>+ CarePlan on Case"| Platform
    Domain -.->|"current pattern,<br/>standard objects"| Legacy
```
**Core platform at the bottom, the domain layer of standard objects in the middle, configured UI on top — with the managed package as an older side-path that current work doesn't build on.**

### Delivery model, over time

It's worth seeing this as a progression rather than a fixed state, because it explains why you'll find both patterns in the wild depending on how old an implementation is.

```mermaid
stateDiagram-v2
    [*] --> ManagedPackage
    ManagedPackage: Managed Package Era<br/>HealthCloudGA__ namespace,<br/>patient as Individual + Case-based care plan
    ManagedPackage --> StandardObjects: New features stop landing<br/>in the package
    StandardObjects: Core-Platform Standard Objects<br/>~40 data models, purpose-built<br/>Clinical, Care Program, etc.
    StandardObjects --> [*]
```
**The delivery model moved from a bolt-on package to purpose-built standard objects — orgs built early may still show the old shape.**

## The workflow (copy this)

Use this whenever you're handed a Health Cloud org, a job description, or a vendor pitch, and need to figure out what you're actually looking at before you go any further.

1. **Ask which name is being used, and translate it.** If you hear "Agentforce Health," mentally substitute "Health Cloud" — they're the same product. If you hear "Agentforce for Health," recognize that as the separate AI skills library, not the product itself. If "Data Cloud" or "Data 360" comes up, recognize that as a different, related product, not Health Cloud's own storage.
2. **Ask what layer you're actually looking at.** Is this core-platform behavior (permissions, sharing, Apex) that would work identically in a non-healthcare org? Is it a Health Cloud standard object or data model? Or is it a configured UI component built from those objects? Most confusion collapses once you place the thing in the right layer.
3. **Check the object names for managed-package smell.** If you see the `HealthCloudGA__` namespace prefix, or a care plan hanging off a `Case`, or "Individual" used as the description of what a patient record is, you're looking at the legacy pattern. That's not necessarily wrong in an existing org — but it's not where new work should start.
4. **Never assume compliance or pricing from the product name.** Health Cloud being turned on tells you nothing about whether the org has signed a BAA, encrypted its PHI fields, or which edition or SKU it's licensed under. Those are separate questions with separate answers you have to go find, not properties implied by the product name.
5. **Ask "domain layer or full application?" before evaluating any claim about it.** Marketing language sometimes describes Health Cloud in application terms ("the platform that runs care delivery"). The accurate frame is domain layer — vocabulary and objects a real application gets built with, not a finished application on its own.

## Produce the artifact

Write a short **Health Cloud Orientation Note**, four to six sentences, that you could hand to a teammate who's about to touch a Health Cloud org for the first time:

- State plainly what layer Health Cloud sits at (core platform → domain layer → configured UI), and what it is not (not an EHR, not a compliance guarantee, not a standalone application).
- Name at least two of the four confusable product names correctly and say what each one actually is.
- State the managed-package rule in your own words: legacy and superseded, not deprecated, no EOL date claimed, and the specific old pattern (Individual + Case-based care plan) to watch for.
- End with one sentence on how you'd check, in an actual org, whether you're looking at the legacy pattern or the current standard-object pattern.

Keep this note — later lessons (especially Lesson 4 on care programs and Lesson 10 on making the Health-Cloud-or-core-objects call) build directly on the distinctions you're making here.

## Pitfalls

- **Calling Health Cloud an EHR.** It is not the clinical system of record; it's designed to receive a projection of EHR data, not replace the EHR that runs actual care delivery.
- **Assuming "Health Cloud" makes an org HIPAA-compliant.** Compliance is a separate, shared-responsibility question involving BAAs, encryption configuration, and audit setup — none of which turn on automatically because a product is installed. That gap is exactly why Lessons 8 and 9 exist.
- **Conflating "Agentforce Health" with "Agentforce for Health."** One is the rebranded product itself; the other is a separate AI agent skills library. They share almost the same name on purpose, which is precisely why people mix them up in conversation and in writing.
- **Saying the managed package is "deprecated" or giving it an end-of-life date.** Nothing confirmed here supports either claim. The accurate description is superseded and no longer where new features land — say that, not more.
- **Treating Health Cloud as one monolithic app you either "have" or "don't have."** It's ~40 data models you turn on selectively; an org might use the Clinical model and the Care Program model while never touching Provider Network Management or Utilization Management at all.
- **Reasoning about price, edition, or SKU gates from the product name.** None of that was verified for this guide, and none of it should be inferred or guessed at from what a feature sounds like it should cost.

## Terms used

- **Health Cloud (Agentforce Health)** — the healthcare domain layer built on core Salesforce: standard objects, configurable UI components, and integration templates for healthcare data. The rebrand to "Agentforce Health" is branding-level; the underlying objects, APIs, and docs still say Health Cloud.
- **Agentforce for Health** — a separate library of prebuilt AI agent skills and actions for provider, payer, public health, and life sciences use cases. Not another name for Health Cloud.
- **Data Cloud / Data 360** — a related but separate Salesforce product for data ingestion and unification, renamed to Data 360; increasingly the landing zone for EHR data before it reaches Health Cloud objects.
- **Life Sciences Cloud** — a separate Salesforce product for pharma, biotech, and medtech (patient services, clinical trials, HCP engagement), distinct from and not an edition of Health Cloud.
- **Managed package (`HealthCloudGA__`)** — the original installed-package delivery mechanism for early Health Cloud features; superseded by standard objects on the core platform, but not confirmed deprecated or given an end-of-life date.
- **Domain layer** — a set of vocabulary, objects, and pre-built structure for a specific business domain (here, healthcare), built on top of a generic platform rather than being a standalone application.
- **Data model** — in this guide's usage, a named grouping of related standard objects covering one area of healthcare functionality (e.g., the Clinical Data Model, the Care Program Management model).

## Going deeper

- Open the current Health Cloud developer documentation and note, on the page itself, every place the title says "Agentforce Health" versus every place the URL, object names, or body text still say "Health Cloud." Seeing the inconsistency directly is more convincing than being told about it.
- If you have access to an existing Health Cloud org (or screenshots/descriptions of one), look for the `HealthCloudGA__` namespace prefix on any object or field, and check whether patient care plans are represented via a `Case` record or a purpose-built `CarePlan` object. That single check tells you a lot about how old the implementation's foundations are.
- Compare, in your own words, what "Agentforce for Health" (an agent skills library) versus "Agentforce Health" (the rebranded product) would each actually do if you clicked into them — this is the distinction most likely to trip you up later, so it's worth making sure it's solid before moving to Lesson 2.
