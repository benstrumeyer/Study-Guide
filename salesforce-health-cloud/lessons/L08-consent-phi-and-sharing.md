# Consent, PHI, and How the Sharing Model Expresses Care Relationships

> The core four-level Consent Data Model versus care team–based sharing — two different problems people constantly conflate — plus the v67 user-mode change.

**Tier:** Advanced
**Lesson handle:** In a design review, draw the line between "may we contact this person" and "who can see this record" as two separate stacks with two separate owners, refuse to guess at the sharing mechanism in an unfamiliar org, and know why a PHI-reading Apex class that compiled clean last year might silently change behaviour this year.

---

## Intuition

Picture a hospital's medical records department and its front desk as two entirely different rooms, run by two entirely different sets of rules.

The front desk keeps a binder of contact preferences: this patient agreed to receive appointment reminders by text but not by email; this patient's Spanish-language authorization form is on file and signed; this one revoked marketing contact last spring. The binder answers exactly one question — **may we reach out to this person, on this channel, for this purpose** — and nothing about the binder decides who in the building is allowed to walk into the records room and read a chart.

The records room is a different problem. A badge system decides who gets through the door: the attending physician, the assigned nurse, the case manager on this patient's care team — yes. A physician two floors up who has never treated this patient — no, even though they carry a badge and work in the same hospital. The badge system doesn't care whether the patient wants a text reminder. It cares who is on the care team for *this* patient, and maybe also which wing, which department, which region the record belongs to.

Two rooms, two rulebooks, two people who own the keys. Health Cloud gives you an equivalent split: a **consent model** that governs whether you may contact someone, and a **sharing model** that governs who may see the record at all. New engineers on a clinical org routinely reach for consent logic to solve an access problem, or reach for sharing rules to solve a "should we text this person" problem. The two systems are not interchangeable, and this lesson exists mostly to stop you from wiring them together by accident.

## What's actually happening

### The consent stack is core platform, not Health Cloud-specific

The first thing to unlearn: there is no Health-Cloud-only consent object model. Consent in a Health Cloud org runs on the **core Salesforce Consent Data Model** — the same one available to any org, health-related or not. Health Cloud doesn't reinvent it; it configures and relies on it. That matters practically: when you need to understand the mechanics — how consent records are structured, how they relate to contact points, how authorization forms version — the authoritative reference is the platform layer, not the health domain layer. This guide will tell you the shape of the thing; for the mechanics, go read [salesforce-platform-development](../../salesforce-platform-development/_index.md).

The model operates at four distinct levels, and the level is the first design decision you make whenever a consent requirement shows up:

1. **Global consent** — the broadest grant or denial, not scoped to any particular channel or purpose.
2. **Engagement channel consent** — consent scoped to a category of channel (say, all electronic communications versus all phone contact), broader than a single address or number.
3. **Contact point consent** — consent scoped to one specific contact point: this email address, this phone number, this mailing address.
4. **Data use purpose** — consent scoped to *why* the data would be used, independent of channel — marketing versus care coordination versus billing, for instance.

Notice what these four levels are answering, together: not "can we see this person's chart" but "assuming we already have legitimate access to this person's data, are we allowed to act on it in this particular way, through this particular channel, for this particular reason." Consent is a **permission to act outward**, not a **permission to look**.

The confirmed object that sits at the channel-type layer is `ContactPointTypeConsent` — it holds consent scoped to a *type* of contact point, such as email versus SMS versus voice. That's the one piece of concrete object naming this guide will assert with confidence, because it's the one that was directly confirmed against Salesforce's own documentation. Do not assume every level above has an equally clean, equally confirmed object name — some plausible candidates exist on the core platform (objects that represent a specific authorization-form grant, or a specific data-use-purpose record) but which object Health Cloud's own consent flow actually threads through was not verified here, so this guide is not going to hand you a name it can't stand behind. If you need the exact object for a level other than contact-point-type consent, check the current Salesforce Help documentation for your API version before you build against it.

Authorization forms carry two features worth knowing by name, because they show up constantly in real intake and enrollment work:

- **Is Signature Required** — a flag on the authorization form indicating whether a signature is mandatory before the consent it grants is considered valid. This is how a "verbal consent noted, signature pending" state and a "fully executed" state get distinguished in the data.
- **Multiple text versions per form** — an authorization form isn't one fixed block of legal text. It supports multiple versions, so the same logical form can carry different wording for different languages, different regions, and different situations (a general care-coordination consent form reads differently than a research-participation one, even if both are "authorization forms" in the abstract).

### Consent is a model, not an enforcement engine

This is the single most important sentence in this lesson, and it is worth resisting the urge to skim past it: **nothing confirmed here says that a consent record automatically stops anything from happening.** No verified source says that a `ContactPointTypeConsent` record with a "denied" status will silently block an email send, filter a report, or gate an API read. Salesforce gives you a place to record that a patient declined SMS contact. It does not, as far as anything here can confirm, make that recording *load-bearing* on its own. If a text message goes out anyway, the consent record didn't fail — the code that was supposed to check it, and didn't, failed.

Treat the consent model the way you'd treat a well-organized filing cabinet: it holds the facts faithfully, in a structure smart people designed for exactly this purpose, and it is completely inert until a person or a piece of code opens the drawer and reads what's in it. Any outbound-messaging feature you build — a batch reminder job, a flow that fires an SMS, an integration that syncs a mailing list to an external vendor — has to explicitly query consent before it acts. That check is your application's responsibility, every time, in every code path that sends something to someone. There is no ambient guarantee sitting underneath it.

```mermaid
flowchart TD
    Q{"New requirement touches<br/>a person's data"}
    Q -->|"Who is allowed to<br/>see this record at all?"| A["Access control path"]
    Q -->|"May we contact them,<br/>on this channel, for this reason?"| B["Consent path"]

    A --> A1["Care team assignment"]
    A --> A2["Record-level sharing rules<br/>(facility / region / business unit)"]
    A1 --> A3["Determine empirically in your org —<br/>mechanism not asserted here"]
    A2 --> A3

    B --> B1["Consent level: global,<br/>channel, contact point,<br/>or data use purpose"]
    B1 --> B2["ContactPointTypeConsent<br/>(confirmed) or related<br/>consent objects (verify in org)"]
    B2 --> B3["Code must query consent<br/>explicitly before acting —<br/>no ambient enforcement"]

    A3 -.->|"different question,<br/>different owner"| B1
```

### Care team–based sharing is the other stack entirely

Now the records-room problem. Health Cloud's documented pattern for who can see a patient record is **care team–based sharing**: visibility is limited to the people assigned to that patient's care team, and that base grant is layered with record-level sharing rules that further partition access by facility, region, or business unit. A care team member isn't necessarily an employee logged into your org with a license — the pattern explicitly includes internal Salesforce users, external providers who may or may not have full platform access, and relatives or other non-clinical people with a legitimate stake in the patient's care.

Here is where this guide is going to deliberately stop, and you should notice why. It would be easy — and wrong — to tell you "care team sharing works via Apex managed sharing" or "there's a `CareTeamMember__Share` object with a reason code" or any other specific mechanism. None of that was verified. The behavior — care team members get access, others don't, absent a signed-off source describing exactly how — is as far as confirmed research goes. **The implementation could be Apex-managed sharing, it could be a sharing set, it could be something else entirely, and it may differ by release or by which parts of the object model you're using.** Anyone who states the mechanism to you with confidence, including a study guide, should be treated with suspicion unless they can point at the current Salesforce Help page or Apex reference for your API version.

What this means for you in practice: **before you build anything that depends on how care team sharing actually propagates access, go find out empirically, in your own org, at your own API version.** Create a test care team, add and remove members, and watch what actually changes in the sharing UI or in a `SELECT ... FROM UserRecordAccess`-style check. Don't design around an assumption you read somewhere. This is not a minor caveat — a sharing mechanism you got wrong doesn't fail loudly. It fails as a patient record silently visible to someone who shouldn't have it, or invisible to a care team member who needs it, and you find out from an incident, not a test failure.

The same caution applies to a naming question that looks trivial but isn't: **whether `CareTeam` and `CareTeamMember` are standard objects, managed-package objects, or both.** Secondary sources casually list "CarePlan, Condition, CareTeamMember, Goal" together in a way that looks like it's mixing legacy managed-package naming with modern standard-object naming — exactly the trap Lesson 1 warned about. Do not assume either object is standard, managed-package-only, or safely interchangeable with `CareProgramTeamMember` (the confirmed Care Program Management object from Lesson 4) until you've checked the object reference for your org's actual configuration. They may be related concepts wearing similar names, or they may be the same thing under two doors — verify before you build a data model on the assumption either way.

```mermaid
erDiagram
    CONTACT ||--o{ CONTACT_POINT_TYPE_CONSENT : "has consent for"
    CONTACT_POINT_TYPE_CONSENT }o--|| CHANNEL_TYPE : "scoped to (email, SMS, voice)"
    CONTACT ||--o{ AUTHORIZATION_FORM_GRANT : "signed"
    AUTHORIZATION_FORM ||--o{ AUTHORIZATION_FORM_VERSION : "has versions"
    AUTHORIZATION_FORM_VERSION {
        string language
        string region
        string situation
        boolean is_signature_required
    }
    AUTHORIZATION_FORM_GRANT }o--|| AUTHORIZATION_FORM_VERSION : "grants against a specific version"
    CONTACT ||--o{ CARE_TEAM_MEMBERSHIP : "assigned to"
    CARE_TEAM_MEMBERSHIP }o--|| CARE_TEAM : "belongs to"
    CARE_TEAM ||--o{ PATIENT_RECORD : "may access, mechanism unverified"
```

A note on that diagram: the entity names for authorization-form-related objects (`AUTHORIZATION_FORM_GRANT`, `AUTHORIZATION_FORM_VERSION`) are drawn schematically to show the *shape* of the relationship — a form with multiple versions, a grant that points at a specific version, a signature-required flag on the version. They are not asserted here as the literal API names of Health Cloud's consent objects; verify actual names against current documentation before referencing them in code or a design doc.

### Watch consent get checked in application code

Here's the shape of what a responsible outbound-message path looks like, in sequence — not because this guide is naming a specific API to call, but because the *order of operations* is the part worth internalizing: access is established first, consent is checked second, and the send only happens if both hold.

```mermaid
sequenceDiagram
    participant Job as Reminder batch job
    participant Sharing as Org sharing / FLS
    participant Consent as Consent records
    participant Channel as SMS or email provider

    Job->>Sharing: Query patient records this user/context can see
    Sharing-->>Job: Records the running context has access to
    Job->>Consent: Look up ContactPointTypeConsent for this channel
    Consent-->>Job: Consent status, active or opted-out
    alt Consent active for this channel and purpose
        Job->>Channel: Send reminder
        Channel-->>Job: Delivery confirmed
    else Consent missing, expired, or opted-out
        Job->>Job: Skip this patient, log the skip
    end
```

The point of drawing it this way: **access control (top half) and consent checking (bottom half) are two separate queries against two separate models, and the code has to do both, in this order, every time.** A batch job that only checks sharing and assumes consent because "the record was visible" will happily text someone who opted out. A batch job that only checks consent and skips the sharing question could leak into records the running context was never supposed to touch in the first place. Neither shortcut is safe.

### The v67 user-mode change lands directly on this material

Summer '26, API version 67.0, changed something that sits underneath everything in this lesson: **SOQL, SOSL, DML, and `Database` methods now default to user mode**, meaning they enforce the running user's field-level security and object permissions instead of running with elevated system-mode access by default. The old escape hatch for opting into enforcement, `WITH SECURITY_ENFORCED`, is **removed** in v67.0 and later — the replacement is `WITH USER_MODE`.

Why this belongs in a consent-and-sharing lesson specifically: both of the stacks above are enforced through the platform's permission and sharing layer, and that enforcement is exactly what user mode governs. Apex written before v67, especially anything that reads PHI-bearing fields, may have been relying — often without anyone realizing it — on system-mode defaults to read past field-level security restrictions that a running user wouldn't otherwise have. Recompile that same code at API 67.0 or later and it starts honoring the running user's actual FLS and object permissions, which can mean fields silently return null, records silently vanish from a query, or a batch process silently processes fewer rows than before. Nothing crashes. Nothing throws. The behavior just changes, quietly, on a code path that touches protected health information.

Treat any org's migration to API 67.0+ as a mandatory audit point for every piece of Apex that reads clinical or consent data: find every `WITH SECURITY_ENFORCED` reference and replace it with `WITH USER_MODE`, and — more importantly — find every SOQL/SOSL/DML statement that was implicitly relying on system mode and decide, deliberately, whether it should now run in user mode (respecting the running user's care-team-based sharing and FLS) or explicitly `WITH SYSTEM_MODE` (bypassing it, which for PHI-adjacent code should require a very good, very documented reason).

## The workflow (copy this)

When a requirement lands that touches a person's data, work it in this order:

1. **Classify the question first.** Is this "who can see the record" or "may we act on the record toward this person"? Write the answer down before writing any code — the two questions have different owners, different objects, and different failure modes if you get them mixed up.
2. **For an access question:** identify the care team assignment path and any layered sharing rules (facility, region, business unit) that apply. Do not assume the underlying mechanism. Go verify it empirically in the target org — create a test scenario, add/remove a care team member, and observe what actually changes.
3. **For a consent question:** identify which of the four levels applies (global, channel, contact point, or data-use-purpose), and check the current object reference for the object that governs that level in this org's configuration. Only rely on `ContactPointTypeConsent` as confirmed for channel-type consent; verify anything else.
4. **In code that acts outward** (sends, syncs, exports): explicitly query consent before acting. Never assume a consent record is enforced by the platform on your behalf.
5. **Before deploying to or recompiling on API 67.0+:** audit every PHI-touching query for `WITH SECURITY_ENFORCED` (replace with `WITH USER_MODE`) and for implicit system-mode reliance, and decide deliberately, per statement, whether user mode or explicit system mode is correct.
6. **When in doubt about either stack, name the uncertainty out loud** in the design doc or PR description, rather than asserting a mechanism you haven't verified. "Sharing mechanism confirmed by testing in sandbox X" is a stronger sentence than "care team sharing uses Apex managed sharing" stated from memory.

## Produce the artifact

Write a one-page **access-versus-consent map** for one real or hypothetical patient-facing feature (a reminder system, an outreach campaign, a portal record view — anything with both a "who sees it" and a "may we contact them" dimension). The page should have two columns:

- **Left column, access:** who needs to see this record (roles, care team relationships), what layering (facility/region/business unit) applies, and — critically — a line that says "sharing mechanism verified by: [empirical test you actually ran, or 'not yet verified — do before building']."
- **Right column, consent:** which of the four consent levels governs the outward action, which object you're checking against (with a note on whether it's confirmed or needs verification), and the exact point in the code path where the check happens.

Below the two columns, write the sequence of a single outbound action (a reminder send, a portal notification) as a numbered list showing access-check-then-consent-check-then-act, matching the sequence diagram above. If you can't fill in every line honestly — if "sharing mechanism verified by" would have to say "assumed" — that gap is the artifact's real output. It tells you exactly what to go test before you write the feature.

## Pitfalls

- **Treating a consent record as if it enforces itself.** A "denied" consent status sitting in the database does nothing until a specific line of code queries it and branches on it. Every outward-acting code path needs its own explicit check.
- **Reaching for consent logic to solve an access problem.** "This patient hasn't consented to data sharing" is not the same fact as "this user shouldn't see this record." Consent governs outward action; sharing governs visibility. Using one to patch the other leaves the actual gap open.
- **Asserting a specific sharing mechanism you haven't verified.** Confidently telling a teammate "it's Apex managed sharing" or naming a specific `__Share` object or reason code, when you got that from a blog post or half-remembered training, is worse than saying "I don't know, let me check the org." The former can pass code review and still be wrong.
- **Assuming `CareTeamMember` and `CareProgramTeamMember` are the same object, or that either is definitely standard versus managed-package.** They look similar, they sound similar, and conflating them in a data model produces integrations that silently write to the wrong place.
- **Shipping PHI-reading Apex through an API 67.0+ recompile without an audit pass.** The code doesn't error. It just starts respecting FLS it used to bypass, and the first sign of a problem is usually a support ticket about missing data, not a failed deployment.
- **Assuming the Health Cloud BAA covers every place PHI might end up.** This lesson doesn't cover that ground in detail — see Lesson 9 and [healthcare-telehealth-engineering](../../healthcare-telehealth-engineering/_index.md) — but the instinct to assume broad coverage is the same instinct that causes people to over-trust the consent and sharing stacks. Verify scope; don't assume it.

## Terms used

- **Consent Data Model** — the core Salesforce object model for recording whether a person has agreed to be contacted, on what channel, and for what purpose. Not Health Cloud-specific; Health Cloud configures and relies on it.
- **Global consent** — the broadest consent level, not scoped to a specific channel or purpose.
- **Engagement channel consent** — consent scoped to a category of channel (e.g., all electronic communication), broader than one specific address or number.
- **Contact point consent** — consent scoped to one specific contact point (a given email address or phone number).
- **Data use purpose** — consent scoped to why the data would be used (marketing, care coordination, billing), independent of channel.
- **`ContactPointTypeConsent`** — the confirmed core-platform object holding consent at the channel-type level.
- **Authorization form** — a consent instrument that can carry an "Is Signature Required" flag and multiple text versions for different languages, regions, and situations.
- **Care team–based sharing** — the Health Cloud pattern where record visibility is limited to a patient's assigned care team, layered with record-level sharing rules by facility, region, or business unit. Mechanism unverified in this guide — determine empirically per org.
- **Care team member** — a person granted access via care team assignment; may be an internal Salesforce user, an external provider, or a relative, not necessarily someone with full platform access.
- **User mode (API v67.0+)** — the new default execution mode for SOQL, SOSL, DML, and `Database` methods, enforcing the running user's field-level security and object permissions.
- **`WITH USER_MODE`** — the SOQL clause that replaces the removed `WITH SECURITY_ENFORCED` in API v67.0 and later, to explicitly enforce user-mode access on a query.
- **System mode** — execution mode that bypasses the running user's permissions; the historical Apex default, still available but no longer the default at v67.0+, and something PHI-adjacent code should use only deliberately and with documented justification.

## Going deeper

- The consent model's mechanics — object relationships, setup, and how it's configured across the platform generally — belong to [salesforce-platform-development](../../salesforce-platform-development/_index.md); this lesson only teaches the shape as it appears in a clinical org.
- The regulatory weight behind why consent and access control matter this much for PHI specifically — HIPAA obligations, breach consequences, the compliance posture around BAAs — belongs to [healthcare-telehealth-engineering](../../healthcare-telehealth-engineering/_index.md).
- For how `CareProgramTeamMember` fits into the Care Program Management model (the confirmed object, distinct from the unverified `CareTeamMember` question raised here), see [L04](./L04-care-programs-and-enrolment.md).
- For the audit and retention layer that sits alongside access control — Event Monitoring, Field Audit Trail, `FieldHistoryArchive`, `HistoryRetentionPolicy` — see [L09](./L09-audit-retention-and-volume.md).
- For the broader judgment call of when Health Cloud's patterns are the right tool at all, see [L10](./L10-health-cloud-or-core-objects.md).
