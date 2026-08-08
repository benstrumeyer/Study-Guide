# Identity: Patients Are Person Accounts

> The identity layer — Person Accounts for patients, business accounts for payers/facilities/provider orgs, Contacts for organisational roles, plus Identifier, PersonName, PersonLanguage.

**Tier:** Novice
**Lesson handle:** `person-accounts-and-identity`

## Intuition

Think about how a hospital actually knows who you are. The registration desk doesn't have one ID for you — it has a medical record number that's local to that hospital, plus your insurance card has a completely different member ID from your payer, and if you've ever been treated somewhere else, that place has its own number too. None of these numbers is "the" number. You are the same person across all of them, but the systems that touch you each mint their own local handle and stitch it to you.

Now widen the lens. The hospital itself isn't a person, and neither is your insurance company, but both need a record in the CRM too — someone has to hold the contract, route the claim, own the network relationship. And the people who work at those organizations — the billing coordinator at the payer, the referral admin at the clinic across town — are people, but they're not patients. They're staff who happen to belong to an organization.

Salesforce's standard object model — Account for organizations, Contact for people who belong to those organizations — was built for exactly the second case: a business and the humans who work there. It was never built for the first case: a human who is the customer in their own right, not an employee of anything. That mismatch is old news in Salesforce generally (it's why **Person Accounts** exist as a platform feature at all — a nonprofit needs to track individual donors, a retailer needs to track individual shoppers). Health Cloud didn't invent Person Accounts. It picked them as the mandatory answer to "how do we represent a patient," and then built a small constellation of satellite objects around that choice to carry the parts of a person's identity that a single record can't hold cleanly — the many-numbers problem, the many-names problem, and the language-matters problem.

## What's actually happening

**The core assignment.** In Health Cloud:

- **Patients are Person Accounts.** A Person Account is a platform feature that fuses an Account and a Contact into what behaves, for most purposes, like a single record — it has Account-shaped fields (billing address, record type) and Contact-shaped fields (birthdate, personal email) on the same row. It exists specifically so a human can be a first-class customer record without being tucked inside an organization.
- **Business accounts represent organizations** — a payer, a hospital system, a provider group, an employer sponsoring a wellness program. These are ordinary Accounts.
- **Providers and non-clinical staff may be either Person Accounts or Contacts**, depending on the relationship being modeled. A physician who is an independent, directly-contracted entity in her own right might be a Person Account. A billing analyst who works for a payer, and whose entire relevance to your org is "employee of that payer," is more naturally a Contact under the payer's business Account — the classic org-and-its-people pattern that Contact was always for.

The decision isn't "clinical people get one treatment, everyone else gets another." It's "does this person's identity stand alone, or is it defined by the organization they belong to?" Patients almost always stand alone — they're not "an employee of the hospital that treats them." A referral coordinator almost always doesn't — their whole reason for being in your org is that they work at Org X.

**Why Person Accounts have to be turned on.** Person Accounts are not on by default in a Salesforce org, and Health Cloud documentation is explicit that there is a Setup step — "Turn on Person Accounts in Health Cloud" — that an admin performs before the patient model works at all. This isn't a checkbox you flip and forget. Enabling Person Accounts changes how Account fundamentally behaves in the org: record types, page layouts, and downstream configuration all key off it. Salesforce doesn't offer a clean, supported path back to "Person Accounts were never on" once real data and configuration exist on top of that decision. Treat enabling Person Accounts as effectively one-way — it's an org-shaping decision, not a feature flag. This lesson deliberately does not walk through the exact click path or claim anything about reversibility beyond that caution, because the specifics of Person Account mechanics — record types, sharing behavior, the trigger context quirks, reporting implications — are core platform behavior, not something Health Cloud reinvents. Chase those details in `salesforce-platform-development` when you need to actually administer or code against them.

**Why identity needs satellite objects, not more fields on the Account.** Here's the part that trips up anyone coming from a simpler CRM mental model: it's tempting to think "the patient is a Person Account, so I just need a `MRN__c` text field on it and I'm done." That works for exactly as long as a patient is only ever seen at one facility, under one identifier scheme, with one language, and one name. In real healthcare data, none of those things is true, so Health Cloud gives each of them its own object.

- **`Identifier`.** A patient doesn't have one ID — they accumulate a small pile of them over a lifetime. A medical record number is scoped to the facility that issued it, and two different facilities will assign two different MRNs to the same human. A payer's member ID is scoped to that payer and changes if the patient switches plans. A national identifier, a driver's license used for verification, a lab system's specimen-linked ID — each of these is real, each of them identifies the same patient, and none of them is globally unique or permanent enough to be "the" primary key. `Identifier` exists to hold this whole set as separate rows, each tagged with which system issued it, so the patient record can carry ten identifiers without needing ten custom fields — and without ever pretending one of them is authoritative for everything.
- **`PersonName`.** Names are not a fixed string. People have a legal name, a name they go by, a maiden name that shows up in old records, a name in a different script for a different-language record system — and names change: through marriage, through gender transition, through simple correction of a hospital's data-entry error. If "name" were a single field on the Account, every change would overwrite history that a clinician or a compliance reviewer might later need to reconstruct ("what name was on file when this order was placed?"). `PersonName` models name as a set of typed, potentially time-bound entries rather than one mutable string.
- **`PersonLanguage`.** In most CRM domains, what language someone prefers to read your marketing email in is a nice-to-have. In healthcare, language is a care-delivery fact with real consequences — it determines whether an interpreter needs to be scheduled for an appointment, whether consent forms and discharge instructions are legible to the patient, whether a call center routes the case to a bilingual agent. A person can also have more than one relevant language (a preferred spoken language that differs from a preferred written one, for instance). `PersonLanguage` gives this its own object so it's modeled as clinically-relevant structured data, not an afterthought field.
- **`HealthcareFacility`.** This is the anchor that many `Identifier` rows point back to — it represents a physical or organizational site (a hospital, a clinic, a lab) that can issue its own identifiers and host encounters. It's the object that makes "this MRN was issued by that specific facility" a real, queryable relationship instead of a string you have to parse.

Put together, the pattern is: **the Person Account is the stable hub, and everything that's plural, typed, or historical about a person's identity lives in a satellite object pointing at that hub.** That's a repeating shape you'll see again once you get to the Clinical Data Model in L03 — clinical facts also refuse to fit as single fields on a parent record, for the same underlying reason: real-world clinical data is inherently multi-valued and time-stamped, not a snapshot.

Here's that shape as a data model. Notice how much hangs off the Person Account as separate, pluralizable rows rather than fields:

```mermaid
erDiagram
    PersonAccount ||--o{ Identifier : "carries many"
    PersonAccount ||--o{ PersonName : "has typed names"
    PersonAccount ||--o{ PersonLanguage : "prefers languages"
    PersonAccount ||--o{ ClinicalEncounter : "is seen in"
    PersonAccount ||--o{ HealthCondition : "is diagnosed with"
    PersonAccount ||--o{ CareProgramEnrollee : "enrolls as"
    HealthcareFacility ||--o{ Identifier : "issues"
    HealthcareFacility ||--o{ ClinicalEncounter : "hosts"
    BusinessAccount ||--o{ Contact : "employs"
    BusinessAccount {
        string name "payer, facility, provider group"
    }
    Contact {
        string role "billing, admin, referral coordinator"
    }
    PersonAccount {
        string patientHub "stable identity anchor"
    }
```

And here's the decision itself as a flow — the question to ask before you create any record for a human in the org:

```mermaid
flowchart TD
    Start["New human needs a record"] --> Q1{"Does their identity stand<br/>alone, or come from an employer?"}
    Q1 -->|"Stands alone<br/>(patient, independent provider)"| Q2{"Are they receiving<br/>care or coverage?"}
    Q1 -->|"Defined by employer<br/>(staff at a payer, facility, or org)"| Contact["Contact under a<br/>business Account"]
    Q2 -->|Yes| PersonAcct["Person Account"]
    Q2 -->|"No, they ARE the org"| BizAcct["Business Account"]
    PersonAcct --> Q3{"What fact are you<br/>trying to store?"}
    Q3 -->|"An ID number"| IdObj["Identifier"]
    Q3 -->|"A name variant"| NameObj["PersonName"]
    Q3 -->|"A language preference"| LangObj["PersonLanguage"]
    Q3 -->|"A site that issues IDs<br/>or hosts encounters"| FacObj["HealthcareFacility"]
```

## The workflow (copy this)

When you're handed a "how do we model this person" question in a Health Cloud org, run it through this sequence:

1. **Ask what this human's relationship to the org actually is.** Are they receiving care or coverage in their own right (patient, subscriber), or are they relevant only because of who employs them (staff at a payer, admin at a provider group)?
2. **If they stand alone → Person Account.** This is the patient case, and often the independent-provider case too.
3. **If they're defined by their employer → Contact under a business Account.** This is the "org and its people" case Salesforce Account/Contact was originally built for, and it still applies inside Health Cloud for exactly this kind of relationship.
4. **If the record represents the organization itself, not a person → business Account.** Payer, hospital system, provider group, facility parent org.
5. **Before any patient data goes in, confirm Person Accounts is turned on** for the org, and treat that toggle as a one-time, org-shaping decision — not something to flip experimentally in a org that already has real data.
6. **When you hit a fact about the person that's plural, typed, or time-bound — an ID, a name, a language — reach for the matching satellite object.** Don't reach for a new field on the Account. If you find yourself about to type `Add a custom field for...`, stop and check whether Identifier, PersonName, or PersonLanguage already models exactly that shape.
7. **When the fact is about a location that issues its own identifiers or hosts encounters, that's `HealthcareFacility`**, not a text field describing a place.

## Produce the artifact

Sketch (on paper or in a scratch doc, doesn't need to be committed anywhere) the identity model for a single hypothetical patient scenario: a patient who has been seen at two different facilities under your org's umbrella, is covered by one payer, and prefers a language other than English for written materials. For each row below, decide which object holds it and why:

- The patient's legal name and the nickname the front desk actually calls them
- The MRN issued by Facility A
- The MRN issued by Facility B
- The payer's member ID
- The patient's preferred spoken language
- The patient's preferred written language (if different)
- Facility A itself, as a record
- The billing coordinator at the payer who handles this patient's claims

If you can place all eight without inventing a custom field, you've internalized the pattern. If you catch yourself wanting a `MRN__c` field on the Account for "the" MRN, that's the practical rule this lesson is trying to land — go back and re-read the `Identifier` paragraph above.

## Pitfalls

- **Adding an `MRN__c` text field on the Account.** This is the single most common shortcut, and it breaks the moment the patient has been seen at a second facility, because now you need a second field, then a third, and you've reinvented `Identifier` badly and without an issuing-facility relationship.
- **Treating Person Account name as a plain string and overwriting it on correction or change.** That destroys the history `PersonName` is there to preserve. If a compliance or clinical question ever needs "what name was on file on this date," a single mutable field can't answer it.
- **Modeling every staff member as a Person Account "to be safe."** A billing coordinator who works for a payer is exactly the case Contact-under-Account was designed for. Making everyone a Person Account doesn't add safety — it adds noise and makes the org harder to reason about, since Person Account and Contact carry different platform behavior (see `salesforce-platform-development` for what that behavior actually is).
- **Flipping on Person Accounts in a sandbox "just to try it" without treating it as a real decision.** Because it's effectively one-way and shapes downstream configuration, experimenting with it as if it were reversible sets up a false sense of safety.
- **Assuming language preference is a marketing nicety and skipping `PersonLanguage`.** In a clinical context this is a care-delivery fact, not a personalization detail — treat it with the same seriousness as an identifier.
- **Confusing a business Account (the organization) with the Contacts who work there.** The payer's contract, network status, and organizational attributes belong on the business Account; a specific person's day-to-day relevance belongs on their Contact record underneath it. Don't push organizational facts onto an individual's record or vice versa.

## Terms used

- **Person Account** — a platform feature that fuses an Account and a Contact into one record, used to represent a human who is a customer/patient in their own right rather than an employee of an organization. Mechanics (record types, sharing, triggers, reporting) belong to core platform knowledge, not to Health Cloud specifically.
- **Business Account** — an ordinary Account representing an organization: a payer, a facility, a provider group, an employer.
- **Contact** — the standard object for a person defined by their relationship to a business Account — the classic "org and its people" pattern.
- **`Identifier`** — the object that holds the set of external IDs (MRNs, payer member IDs, and similar) associated with a person, each tagged to the system or facility that issued it, since no single identifier is globally authoritative.
- **`PersonName`** — the object that models a person's name(s) as typed, potentially time-bound entries rather than a single overwritable string, so history and variants (legal, preferred, prior) are preserved.
- **`PersonLanguage`** — the object that models a person's language preference(s) as structured, care-relevant data rather than a general-purpose CRM field.
- **`HealthcareFacility`** — the object representing a physical or organizational site that can issue its own identifiers and host encounters; the anchor that `Identifier` rows commonly point back to.

## Going deeper

- The platform mechanics behind Person Accounts — how the Account/Contact fusion actually behaves under record types, sharing rules, trigger context, and reporting — are covered properly in [../../salesforce-platform-development/lessons/L02-schema-is-the-application.md](../../salesforce-platform-development/lessons/L02-schema-is-the-application.md).
- The same "satellite object, not a flat field" pattern shows up again, more elaborately, once clinical facts enter the picture: see [./L03-clinical-data-model-fhir.md](./L03-clinical-data-model-fhir.md).
- How a patient's Person Account becomes the anchor for program participation is covered in [./L04-care-programs-and-enrolment.md](./L04-care-programs-and-enrolment.md).
