# What PHI Is and Who HIPAA Binds
> Before you write a line of code touching patient data, know whether HIPAA applies to you and what counts as the thing it protects.

**Tier:** 1/10 - Beginner | **Lesson handle:** `what-phi-is-and-who-hipaa-binds`

> This lesson is education for engineers, not legal or compliance advice. Whether HIPAA applies to your specific system, and what your organization must do about it, is a question for a lawyer or compliance officer who has seen your actual data flows and contracts.

## Intuition

Every engineer who has worked near healthcare software has heard "that's PHI" said like a warning siren. Most of them could not tell you, precisely, what makes a piece of data PHI versus just... data. That gap matters because the answer changes what you're allowed to log, cache, email, put in an error message, or paste into a support ticket.

Think of HIPAA the way you'd think of a scope boundary in code: it doesn't regulate "health stuff" in general, and it doesn't regulate everyone who touches health stuff. It regulates a specific category of information (PHI) when it's held or transmitted by a specific category of organization (covered entities and business associates). Get either half wrong — the "what" or the "who" — and you'll either over-engineer protections nobody legally required, or ship a gap that matters a great deal to a real patient.

This lesson is the entry gate to the whole guide: everything else — encryption, access control, audit logs, telehealth video, breach response — is downstream of correctly answering two questions: *Is this PHI?* and *Does HIPAA bind us here?*

## What's actually happening

**PHI, defined.** Protected Health Information is individually identifiable health information: information that (1) relates to a person's past, present, or future physical or mental health condition, the provision of health care to them, or payment for that health care, and (2) either identifies the individual or could reasonably be used to identify them. Both halves have to be true. A public health statistic ("14% of ER visits last month were respiratory") is health information but not identifiable — not PHI. A person's name alone, with no health context, is identifiable but not health information — not PHI. It's the combination that triggers protection.

**ePHI** is just PHI in electronic form — the form nearly all of it takes now: database rows, API payloads, log lines, S3 objects, chat transcripts, video streams. The Security Rule (covered in Lesson 3) specifically governs ePHI; the Privacy Rule (Lesson 2) governs PHI in any form.

**The 18 identifiers.** HIPAA's Safe Harbor de-identification standard (we'll cover de-identification properly in Lesson 9) lists 18 categories of identifiers that, combined with health information, make it identifiable — and this list is the single most useful mental checklist for engineers deciding "is this field dangerous." They are:

1. Names
2. Geographic subdivisions smaller than a state (street address, city, county, precinct, zip — with a narrow exception for the first three digits of a zip code in some cases)
3. All elements of dates (except year) directly related to an individual — birth date, admission date, discharge date, death date — and all ages over 89
4. Telephone numbers
5. Fax numbers
6. Email addresses
7. Social Security numbers
8. Medical record numbers
9. Health plan beneficiary numbers
10. Account numbers
11. Certificate/license numbers
12. Vehicle identifiers and serial numbers, including license plates
13. Device identifiers and serial numbers
14. URLs
15. IP addresses
16. Biometric identifiers (fingerprints, voiceprints, retinal scans)
17. Full-face photographs and comparable images
18. Any other unique identifying number, characteristic, or code

Notice what's on that list that engineers routinely forget: IP addresses, device serial numbers, and URLs. A request log that captures `user_ip + endpoint hit ("/patients/4471/labs")` is arguably ePHI even though nobody typed a name anywhere. The 18th category — "any other unique identifying number, characteristic, or code" — is the catch-all that should make you pause before assuming a clever pseudonymous ID is safe. If it maps 1:1 back to a person inside your system, treat it as an identifier.

**A useful engineering rule of thumb:** if a field appears on that list, or a field could be joined against other data you hold to re-identify someone, and it sits next to any health, treatment, or payment context, treat it as PHI. Err toward "yes, it's PHI" — the cost of over-protecting a field is a bit of engineering friction; the cost of under-protecting one is a breach.

```mermaid
flowchart TD
    A["Data element in question"] --> B{"Does it relate to health,\ntreatment, or payment for care?"}
    B -- No --> Z1["Not PHI"]
    B -- Yes --> C{"Does it identify a person,\nor is it one of the 18 identifiers\n(or joinable to one)?"}
    C -- No --> Z2["De-identified health data\n(not PHI, but handle with care)"]
    C -- Yes --> D["PHI / ePHI\nHIPAA protections apply\nIF an in-scope entity holds it"]
```
**Whether something is PHI is a two-part test: health-related AND identifiable — both must be true.**

**Now the "who."** HIPAA does not apply to everyone who has PHI. It binds three categories of organization:

- **Covered entities (CEs).** Health care providers who transmit health information electronically in connection with certain standard transactions (billing, eligibility checks), health plans (insurers), and health care clearinghouses. If you're building the core clinical or billing system for a provider or payer, you're likely inside a CE.
- **Business associates (BAs).** Any organization that performs a function or service on behalf of a covered entity that involves creating, receiving, maintaining, or transmitting PHI — and that is not the CE's own workforce. Cloud hosting for a health app, a scheduling SaaS a clinic uses, a billing vendor, an analytics vendor that processes patient data — all likely BAs. Lesson 4 goes deep on this.
- **Subcontractors of business associates.** If your BA hands PHI to a sub-vendor (a logging service, a transcription API, an email provider), that sub-vendor is itself treated as a business associate under HIPAA — obligations flow downstream, not just to the first vendor in the chain.

If none of those three describe you or your employer, HIPAA very likely does not bind you directly — even if you're building software that happens to be about health. A consumer fitness app that isn't working on behalf of a doctor or insurer, a wellness blog, a symptom-checker that doesn't share data with a provider — these commonly fall *outside* HIPAA's reach, which surprises people. (Other laws — FTC Act, state health-privacy statutes, GDPR if you have EU users — may still apply. HIPAA is not the only game in town, just the one this guide focuses on.)

```mermaid
flowchart TD
    A["Who are you / your org?"] --> B{"Health care provider doing\nelectronic standard transactions,\nhealth plan, or clearinghouse?"}
    B -- Yes --> CE["Covered Entity\nHIPAA applies directly"]
    B -- No --> C{"Doing work FOR a covered entity\nthat involves creating, receiving,\nmaintaining, or transmitting PHI?"}
    C -- Yes --> BA["Business Associate\nHIPAA applies via BAA"]
    C -- No --> D{"Receiving PHI from a\nbusiness associate\nas a sub-vendor?"}
    D -- Yes --> SUB["BA Subcontractor\nHIPAA obligations flow through"]
    D -- No --> OUT["Likely outside HIPAA\n(other laws may still apply)"]
```
**HIPAA binds you by role in the chain — CE, BA, or BA subcontractor — not by "we touch health data."**

> **Common misconception:** "We store health-related data, so HIPAA applies to us." Not necessarily. HIPAA is triggered by *who* holds the data (a covered entity, a business associate, or their subcontractor) as much as by *what* the data is. A direct-to-consumer wellness app with no provider or insurer relationship can process deeply personal health data — sleep, cycle tracking, mental health journaling — and sit entirely outside HIPAA's jurisdiction. That doesn't mean "anything goes" (see the other laws mentioned above), but it does mean "is this PHI" and "does HIPAA bind us" are genuinely separate questions, and engineers often only ask the first one.

**Why this matters for you as an engineer, day one.** This classification decision usually gets made once, early, by legal or a compliance lead — but engineers are the ones who inherit its consequences in every schema, every log statement, every third-party API call for years afterward. If your team is a business associate, that status should already be flowing into your engineering decisions: which fields get encrypted, what goes in logs, what vendors need a signed agreement before you send them a single API call with real patient data. If you don't know your org's status, that's the first question to ask before touching a healthcare codebase — not "what's the tech stack" but "are we a covered entity, a business associate, or neither, for this specific system?" The answer can genuinely differ system-by-system inside the same company (a marketing site vs. a patient portal, for instance).

## The workflow (copy this)

A lightweight process for approaching a new healthcare-adjacent codebase or feature:

1. **Establish org status first.** Ask (don't assume): is this product/system operated as a covered entity, a business associate, or neither? If unsure, this is a compliance/legal question to escalate before writing PHI-touching code — don't guess and don't proceed as if the answer is "neither" just because no one told you otherwise.
2. **Inventory the data model.** For every field in scope, ask: does it relate to health, treatment, or payment for care? If yes, check it against the 18-identifier list (or ask whether it's joinable to something on that list within your system). Flag PHI/ePHI fields explicitly — a code comment, a schema annotation, a data dictionary entry.
3. **Trace where flagged fields travel.** Logs, analytics events, error trackers, support tooling, email notifications, third-party SDKs, chat widgets. Anywhere a PHI field can leak into a system that wasn't designed to hold it is a place minimum-necessary and safeguards (later lessons) need to apply.
4. **Check every third party against the BA question.** Any vendor that will create, receive, maintain, or transmit PHI on your organization's behalf needs a Business Associate Agreement before that data flows to them — this is Lesson 4's territory, but the trigger point starts here, at data-flow design time.
5. **Default to minimum-necessary even before Lesson 2 formalizes it.** If a feature doesn't need a PHI field to function, don't fetch it, don't log it, don't pass it downstream just because it's convenient.

## Produce the artifact

Build a **PHI field inventory** for a system you work on (or a hypothetical telehealth scheduling app if you don't have a live one handy). A simple table works:

| Field | Health/payment-related? | Matches an 18-identifier category? | PHI? | Where it flows (log/analytics/vendor) |
|---|---|---|---|---|
| `patient_name` | context-dependent | Names (#1) | Yes if paired with health context | app DB, appointment emails |
| `appointment_reason` | Yes | — | Yes | app DB, calendar sync vendor |
| `user_ip_address` | No on its own | IP address (#15) | Yes if tied to a patient session | request logs, CDN logs |
| `zip_code` | context-dependent | Geographic subdivision (#2) | Yes if paired with health context | signup form, analytics vendor |

Do this for 10-15 real or plausible fields in your system. The exercise is deliberately mechanical — the goal is to build the reflex of checking every field against the 18-identifier list rather than trusting a gut feeling about what "counts."

## Pitfalls

- **Assuming "no name field, so no PHI."** IP addresses, device IDs, precise dates, and free-text notes ("patient mentioned recent hospitalization for...") are all identifiers or identifying-enough content on their own or in combination.
- **Treating "de-identified" as a state you reach by deleting the name column.** Real de-identification (Lesson 9) is a rigorous standard, not "we removed the obvious stuff."
- **Assuming your whole company's status applies uniformly to every system.** A company can be a covered entity for its clinical product and have a completely separate marketing site or internal tool that touches no PHI at all — and vice versa, a "just internal tooling" system can quietly become a business associate the moment it starts processing patient data on behalf of a client.
- **Skipping the "who" question because the "what" answer is obviously yes.** Confirming data is health-related doesn't tell you HIPAA applies — you still need to confirm your organization's role. Plenty of clearly-health-related data sits outside HIPAA's reach because of who's holding it.
- **Guessing instead of escalating.** If you genuinely don't know whether your system is operated as a covered entity or business associate, that's not an engineering judgment call — ask compliance or legal. Building as if the answer is "neither" when it might be "yes" is the expensive mistake.

## Terms used

- **PHI (Protected Health Information):** Individually identifiable health information held by a covered entity or business associate.
- **ePHI:** PHI in electronic form.
- **Covered entity (CE):** A health care provider (doing certain electronic transactions), health plan, or health care clearinghouse.
- **Business associate (BA):** An organization performing a function involving PHI on behalf of a covered entity.
- **Business associate subcontractor:** A vendor a BA relies on that itself creates, receives, maintains, or transmits PHI.
- **Safe Harbor 18 identifiers:** The list of identifier categories used to determine whether health data is identifiable (and, in de-identification, whether removing them is sufficient — see Lesson 9).
- **Minimum-necessary:** The principle of only accessing/using/disclosing the PHI needed for the task at hand (fully covered in Lesson 2).

## Going deeper

- Read the U.S. Department of Health and Human Services (HHS) Office for Civil Rights (OCR) summary of the HIPAA Privacy Rule and its definitions section directly — primary source, not a summary blog post.
- Look up your own organization's Notice of Privacy Practices (if it's a healthcare provider) or your BA agreements (if your org is a vendor) to see how "PHI" is defined in your actual contracts — definitions can be tailored contractually within HIPAA's bounds.
- Skim a few real BAAs (many companies post redacted templates) to see how covered entities describe the PHI categories flowing to a specific vendor — it's a very concrete way to see the abstract definition applied.

## Check yourself

<details><summary>Questions</summary>

1. A dataset contains only IP addresses and precise timestamps of when users viewed pages on a hospital's public "conditions we treat" marketing page (no login, no patient accounts involved). Is this PHI? Why or why not?
2. Your company builds a consumer meditation app. It has never contracted with any hospital, clinic, or insurer, and doesn't share data with any of them. A user logs detailed mental-health journal entries. Does HIPAA bind your company here?
3. Name three of the 18 Safe Harbor identifier categories that engineers most commonly forget to treat as identifiers.
4. Your company is a business associate to a hospital system. You use a third-party error-tracking SaaS that receives full stack traces, including request payloads containing patient names, from your production app. Is that error-tracking vendor likely a business associate subcontractor?
5. True or false: If your organization is a covered entity for its clinical EHR product, every other system your organization operates is automatically also bound by HIPAA.

</details>

<details><summary>Answers</summary>

1. Likely not PHI as described — there's no identifiable connection to an individual's health condition or care; anonymous browsing of a public marketing page isn't "individually identifiable health information" in the HIPAA sense. (If those visits were tied to a logged-in patient portal instead, the analysis would flip.)
2. Likely no — absent a relationship with a covered entity (the app isn't operating on behalf of a provider, plan, or clearinghouse), this consumer app is likely outside HIPAA's direct reach, even though the data is deeply sensitive. Other laws may still apply.
3. Any three of: IP addresses, URLs, device identifiers/serial numbers, full-face photographs, all elements of dates besides year, vehicle identifiers, biometric identifiers.
4. Yes, likely — it's creating/receiving PHI (the payloads) on behalf of the business associate in the course of providing a service, which makes it a subcontractor business associate requiring its own BAA.
5. False — HIPAA status is typically evaluated system-by-system based on the actual data flows and role of that specific system, not blanket-applied across an entire organization.

</details>

## TL;DR

- **PHI = health/treatment/payment information + identifiability.** Both conditions must be true; neither alone is enough.
- **The 18 Safe Harbor identifiers** are the practical checklist — commonly missed ones: IP addresses, device IDs, URLs, precise dates, biometrics.
- **HIPAA binds by role, not by data type**: covered entities, business associates, and BA subcontractors. Everyone else is generally outside its direct reach (other laws may still apply).
- **Obligations flow downstream** — a BA's subcontractor that touches PHI is itself bound as a business associate.
- **A company's HIPAA status can differ system-by-system** — don't assume org-wide coverage.
- **When in doubt about org status, escalate to compliance/legal** — don't guess and don't default to "we're fine."
- **Default engineering posture: flag PHI fields explicitly and trace where they flow** — logs, analytics, vendors, error trackers are the classic leak points.
- This lesson is education, not legal or compliance advice — confirm real determinations with qualified counsel.
