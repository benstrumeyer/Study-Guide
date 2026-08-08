# The Security Model and the v67 User-Mode Shift

> Object/field permissions, record access, and the API 67.0 change that made Apex enforce them by default.

**Tier:** Advanced  ·  **Lesson handle:** Trace a query through object access, field-level security, and record-access checks, then explain what changes about that trace when the executing Apex class is compiled at API 67.0 versus an earlier version.

---

## Intuition

Picture a large corporate archive with two independent security systems layered on top of each other, run by two different departments that don't talk to each other.

The first system is at the door of each *room*. Every room in the archive is labeled — "Contracts," "Payroll," "Customer Complaints" — and before you can even turn the handle, a badge reader checks whether your badge is provisioned for that room at all, and if it is, whether it's provisioned to read the payroll room's employee-ID cabinet specifically, or only the vacation-request cabinet. This is a yes/no gate per room and per cabinet. It doesn't care which specific folder you want — it cares whether your badge type is allowed anywhere in that room, touching that cabinet.

The second system is inside the room, and it's about the individual *folders* once you're standing there with a legitimately opened cabinet drawer. Some folders are marked "restricted to the Northeast team." Some are marked "your manager can see this even though you can't." Some are shared one-off, with a sticky note: "Dana, you personally may read this one." The badge reader has nothing to do with this — you already passed it. This is entirely about *which rows in the cabinet* you're allowed to pull, not whether the cabinet exists for you.

Salesforce's security model is built exactly this way, as two genuinely independent axes:

1. **Can you see the object/field at all** — the badge-reader question. Answered by profiles, permission sets, permission set groups, and field-level security.
2. **Can you see this particular row** — the folder question. Answered by organization-wide defaults, role hierarchy, sharing rules, manual sharing, Apex-managed sharing, and teams.

A user can pass axis 1 completely — full read/write on the Contact object, every field visible — and still see zero rows, because axis 2 locked every record away from them. Conversely a generous org-wide default can expose every row in the org, but a user with no field-level security on the SSN field will never see that column's contents no matter how open the sharing model is. The two systems never override each other. They both have to say yes.

For a long time there was a third, separate question layered underneath both of those: when your Apex code runs, does it even *check* either of these systems, or does it quietly run as an all-powerful admin regardless of who clicked the button? That third question is what changed, sharply, in API version 67.0 — and it's the headline of this lesson.

---

## What's actually happening

### Axis 1: object and field access — the badge reader

**Profiles** are the original, mandatory access-control container. Every user has exactly one profile. A profile bundles object permissions (Create/Read/Edit/Delete/View All/Modify All, per object), field-level security (FLS, per field: visible or not, editable or not), Apex class and Visualforce page access, tab visibility, login-hour and IP restrictions, and a handful of user-level toggles like "API Enabled." Nothing about a profile deals with individual records — a profile answers "can this user, in principle, touch this object/field at all."

**Permission sets** grant additional object permissions, FLS, and app/tab access on top of a profile — they only add, they never take away what the profile grants (a bare permission set can't revoke something the profile already opened up). This is why the platform-recommended pattern is a minimal, mostly-empty base profile plus a stack of granular permission sets assigned per role or responsibility — it's additive and composable in a way a single monolithic profile isn't.

**Permission set groups** bundle multiple permission sets into one assignable unit, so an admin assigns one group instead of five individual permission sets to a new hire. The one wrinkle worth knowing: permission set groups support **muting permission sets** — a component permission set inside the group that would normally grant something, but the group definition explicitly suppresses ("mutes") that specific grant for members of this group. It's the one place in the whole additive model where something behaves like a subtraction — useful when you want 90% of a bundle's grants but need to hold back one sensitive piece for this particular group.

**Field-level security (FLS)** is its own independent layer within axis 1, not a sub-feature of object permissions. A user can have full Edit access on the Account object and still be blind to the "Annual Revenue" field specifically, because FLS on that field says "not visible" for their profile/permission sets. FLS is enforced by the Lightning UI and by Lightning Data Service automatically. Historically it was *not* automatically enforced by Apex SOQL/DML unless the developer explicitly checked for it — which is the seam that the v67 change closes for database operations (more below).

### Axis 2: record access — the folder system

Record-level access is a genuinely separate stack, and it's built to be restrictive by default and then deliberately widened:

**Organization-wide defaults (OWD)** are the floor. Set per object, OWD says what the *baseline* visibility is for a record the user doesn't own and has no other grant to: Private, Public Read Only, Public Read/Write, or (for some objects) Controlled by Parent. OWD is deliberately the most restrictive layer — everything else in axis 2 exists to widen access *above* the OWD floor, never below it. If OWD is Private, nobody sees anyone else's records except through an explicit grant.

**Role hierarchy** opens access upward. If OWD is Private, a user's manager (and their manager, up the chain) automatically gets access to records the subordinate owns — visibility flows up the org chart, not sideways or down. This mirrors how a real management structure works: your manager can see your work; you don't automatically see theirs.

**Sharing rules** widen access based on criteria or ownership, declaratively — "all Accounts owned by the East Region queue are visible to the West Region role," for example. These are configured in Setup, evaluated automatically, and don't require code.

**Manual sharing** is a one-off, user-initiated grant — the "share this specific record with this specific person" button on a record's sharing detail page. It's the sticky note on one folder.

**Apex-managed sharing** is programmatic — code inserts rows into an object's `Share` table to grant access based on logic too complex for declarative sharing rules (e.g., "share this Case with everyone who has ever been assigned to any Case for this Account"). It survives even without a running user context, and it's the escape hatch when the criteria-based sharing rule UI can't express the condition you need.

**Teams** (Account Teams, Opportunity Teams, Case Teams) are a structured, purpose-built form of sharing where specific users get specific access roles (Read Only, Read/Write) on a record, surfaced through a dedicated related list rather than a generic sharing grant.

None of axis 2 has any opinion about whether the user can see the Account object at all, or whether they can see the "Annual Revenue" field. That's still fully governed by axis 1. Both axes have to open the gate.

```mermaid
stateDiagram-v2
    [*] --> QueryIssued
    QueryIssued --> ObjectCheck: "SELECT Name, SSN__c FROM Contact"

    ObjectCheck --> FieldCheck: object Read permission present
    ObjectCheck --> Denied: no object Read permission

    FieldCheck --> RecordCheck: field visible per FLS
    FieldCheck --> FieldStripped: field hidden per FLS<br/>(field silently omitted, other fields proceed)

    FieldStripped --> RecordCheck
    RecordCheck --> Returned: OWD/role/sharing/team grants access
    RecordCheck --> Filtered: no grant reaches this row<br/>(row silently excluded, not an error)

    Denied --> [*]: exception or empty result,<br/>class-dependent
    Filtered --> [*]: row absent from result set
    Returned --> [*]: row and visible fields returned

    note right of ObjectCheck
        Enforced automatically in user mode
        (API 67.0+ classes, all triggers are system mode)
    end note
```

```mermaid
flowchart TD
    OWD["Org-Wide Default<br/>(the restrictive floor: Private,<br/>Public Read Only, Public Read/Write)"]
    OWD --> Role["Role hierarchy<br/>(owner's manager and above<br/>gain automatic access)"]
    Role --> Rules["Sharing rules<br/>(criteria- or ownership-based,<br/>declarative, org-wide)"]
    Rules --> Manual["Manual sharing<br/>(one record, one user,<br/>added by hand)"]
    Manual --> ApexShare["Apex-managed sharing<br/>(code inserts rows into<br/>the object's Share table)"]
    ApexShare --> Teams["Teams<br/>(Account/Opportunity/Case Team,<br/>role-scoped access on one record)"]
    Teams --> Final["Effective record access<br/>for this user, this row"]

    style OWD fill:#8b2020,color:#fff
    style Final fill:#206b2f,color:#fff
```

### The correction: profiles were not retired

For years, the platform's stated direction — announced around January 2023, targeted for the Spring '26 release — was that permissions would be **removed from profiles entirely**, forcing every org onto a pure permission-set-led model where profiles handled only login/session settings and record types, and all object/field/Apex/tab access moved to permission sets and permission set groups.

That retirement was **cancelled on June 6, 2026**. Salesforce cited customer feedback and feature gaps and officially walked it back. Profiles continue to carry permissions with no announced end-of-life. Salesforce still *recommends* migrating toward a permission-set-led model — it's better practice, more composable, easier to audit — but it is no longer a deadline. A guide, a migration plan, or an architectural writeup that asserts "profiles are being retired, permissions are moving exclusively to permission sets by such-and-such date" is stating something that used to be true and no longer is. If you inherit an org that already did a full profile-to-permission-set migration in anticipation of the retirement, that work wasn't wasted — it's still the recommended pattern. But nobody is *forced* onto it, and profiles-with-permissions is not legacy debt to be apologized for.

### The headline: API 67.0 makes Apex enforce both axes by default

Everything above — object permissions, FLS, sharing — has always existed and always applied to the *user interface*. Standard Lightning pages, Lightning Data Service, and declarative tools like Flow have always respected them. Apex was the exception. Historically, Apex database operations ran in **system mode**: SOQL, SOSL, and DML executed with full object/field/record access regardless of the running user's actual permissions, unless the developer went out of their way to check otherwise (an explicit `WITH SECURITY_ENFORCED` clause, manual `Schema.sObjectType.isAccessible()` checks, or the `with sharing` keyword for record-level enforcement). A junior developer writing a plain `SELECT Name, SSN__c FROM Contact` inside an Apex class, with no special keywords, would get every row and every field back — even for a running user whose profile hid the SSN field and whose sharing model excluded most of those Contacts entirely.

**From API version 67.0, that default flips.** A class compiled at 67.0 runs its SOQL, SOSL, DML, and `Database` methods in **user mode** by default: object permissions, field-level security, and sharing rules are enforced against the actual running user, automatically, with no extra syntax required. The same query that used to silently return every field and every row for every user now returns only what that specific user is actually allowed to see.

This cascades into a few concrete, specific changes:

- **The `with sharing` default flips too.** A class compiled at 67.0 that declares no sharing keyword at all now defaults to `with sharing` (record-level enforcement on), where previously an undeclared class behaved, in most entry-point situations, effectively like `without sharing`.
- **`WITH SECURITY_ENFORCED` no longer compiles at 67.0 and above.** It's not deprecated-but-working — it is a compile error. The replacement is the `WITH USER_MODE` / `WITH SYSTEM_MODE` clause pair, which is also a meaningfully better tool than what it replaces: it correctly handles polymorphic fields (which `SECURITY_ENFORCED` handled poorly), it checks fields referenced in the `WHERE` clause and not just the `SELECT` list, and it reports every field-level-security violation on a query rather than throwing on just the first one it finds.
- **Triggers are the standing exception, and this doesn't change with version.** Apex triggers always execute in system mode. A trigger has no sharing keyword to declare and no access-mode clause to set — it cannot be made to run in user mode by bumping its API version, because triggers don't participate in this mechanism at all. If a class you call *from* a trigger is itself compiled at 67.0, that class enforces user mode as normal; the trigger body itself does not.

The practical, non-obvious consequence writers and reviewers need to internalize: **bumping an existing class's API version to 67.0 is not a no-op.** It's tempting to treat an API version bump as housekeeping — "just picking up new language features" — but for a class with `SELECT`/DML statements and no `WITH SYSTEM_MODE` override, the bump is a security-behavior change. The exact same code, unmodified, can start silently returning fewer rows (because sharing now filters them), silently returning fewer fields (because FLS now strips them), or throwing a new exception on a DML statement that used to succeed (because the running user lacks Create/Edit on that object). A regression that shows up after nothing but a version-number edit in the class header is the signature of this change, and it is worth testing explicitly, as a restricted, non-admin user, whenever a class crosses into 67.0.

What is **not** confirmed, and should not be asserted: whether this same user-mode default applies to Flow's Apex-invoking actions, to Apex invoked indirectly through process-style automation, or to anonymous Apex execution. The confirmed scope is classes compiled at API 67.0+ (with the trigger exception above) — extending the claim further than that is speculation this guide won't make.

```mermaid
sequenceDiagram
    participant U as Restricted user<br/>(no FLS on SSN__c,<br/>sharing excludes 60% of Contacts)
    participant C66 as ContactExportService<br/>(API 66.0, no sharing keyword)
    participant C67 as ContactExportService<br/>(API 67.0, no sharing keyword)
    participant DB as Contact table

    U->>C66: calls exportContacts()
    C66->>DB: SELECT Name, SSN__c FROM Contact
    DB-->>C66: all rows, all fields, system mode
    C66-->>U: 1000 rows returned, SSN__c populated

    U->>C67: calls exportContacts()
    C67->>DB: SELECT Name, SSN__c FROM Contact
    DB-->>C67: only sharing-visible rows,<br/>SSN__c stripped per FLS, user mode
    C67-->>U: 400 rows returned, SSN__c blank

    Note over C66,C67: identical Apex source,<br/>only the declared API version differs
```

---

## The workflow (copy this)

Use this checklist any time you're evaluating why a user can or can't see something, or auditing a class before/after an API version bump.

1. **Ask the object/field question first, in isolation.** Does this user's profile plus permission sets plus permission set groups (minus any muted grants) give Read/Edit on the object? Does FLS on the specific field say visible/editable? Answer this without thinking about which record — it's a yes/no per object and per field, not per row.

2. **Ask the record question second, independently.** Start from OWD as the floor. Does role hierarchy open it (is the requester above the owner)? Does a sharing rule apply? Is there manual sharing on this specific record? Does Apex-managed sharing grant it? Is the user on a team for this record? Any one "yes" among these widens access above the OWD floor; none of them override axis 1.

3. **Both axes must say yes.** A "no" on either one is a "no" overall. If a user reports "I can't see the Annual Revenue field" but they clearly own the Account record, the bug is almost certainly axis 1 (FLS), not axis 2 (sharing) — don't go debugging sharing rules for a field-visibility complaint.

4. **When the question involves Apex, add a third check: what mode is this code running in, and by version.** Find the class's declared API version in its metadata. If it's below 67.0, check for an explicit `with sharing`/`without sharing` declaration and any `WITH SECURITY_ENFORCED` or manual FLS checks — absence of those means the query is running with elevated, unchecked access. If it's 67.0+, the query enforces user mode by default unless it explicitly opts into `WITH SYSTEM_MODE`.

5. **If the code path runs through a trigger body directly**, remember system mode is unconditional there regardless of version — don't expect a version bump to change trigger behavior, only the behavior of classes the trigger calls into.

6. **Before bumping any existing class's API version to 67.0 or higher, test as a representative restricted user**, not as a system administrator. Confirm row counts and field values you expect are still returned. Treat any diff as either an intentional security fix (the class was over-permissive before) or a bug to fix by adding an appropriate `WITH SYSTEM_MODE` clause where deliberately elevated access is actually required (e.g., a trusted integration class that legitimately needs to bypass the running user's restrictions).

---

## Produce the artifact

Write down, for one Apex class you maintain (or a representative example), a short security-mode statement — the kind of thing that belongs in a code comment or a migration-review note:

```
Class: ContactExportService
Declared API version: 66.0
Sharing keyword: none declared
Explicit FLS/CRUD check: none
Effective behavior today: runs in system mode; ignores running user's
  object/field/record permissions entirely.

Plan for 67.0 bump:
  - Bumping alone will flip this to user-mode enforcement (SOQL/DML)
    and to an implicit `with sharing`.
  - This class is called from a scheduled batch job with no running
    user context tied to record ownership — it is INTENDED to see all
    Contacts regardless of caller. Elevated access is deliberate here,
    not an oversight.
  - Action: add explicit `WITH SYSTEM_MODE` to its SOQL and keep
    `without sharing` declared explicitly (not left implicit), so the
    intent survives the version bump and reads clearly to the next
    developer.
  - Verified: ran class as a restricted-profile test user in sandbox;
    confirmed record/field results unchanged after adding WITH SYSTEM_MODE
    versus the pre-bump behavior.
```

This is the artifact this lesson is training you to produce: not a diagram, but a written, reviewable statement of *which mode this code intends to run in, and why*, made explicit rather than left as an accident of whatever version the class happened to be created at.

---

## Pitfalls

**Treating "the user can't see the record" and "the user can't see the field" as the same bug.** They have completely disjoint fix paths — one is a sharing/OWD/role-hierarchy problem, the other is a profile/permission-set FLS problem. Debugging the wrong axis wastes time and can lead to dangerous overcorrection (e.g., loosening OWD org-wide to fix what was actually a field-visibility complaint for one user).

**Assuming a permission set can revoke something.** Permission sets are additive on top of the profile; they cannot take away an object permission or field access the profile already grants. If a user has more access than they should, the fix is on the profile (or a muting permission set inside a permission set group), not "just add a restrictive permission set" — that won't do anything.

**Believing profiles are being deprecated and building a migration plan around a deadline that no longer exists.** The permissions-on-profiles retirement was cancelled June 6, 2026. Migrating to a permission-set-led model is still good practice and still recommended, but it is not urgent compliance work with an expiration date. Don't scope a project around a retirement date that was walked back.

**Assuming a version bump to API 67.0 is purely cosmetic.** This is the single most consequential pitfall in this lesson. Nothing about bumping `apiVersion` in a class's metadata *looks* like a security change — there's no diff in the Apex body itself. But for any class doing SOQL/SOSL/DML without an explicit `WITH SYSTEM_MODE`, the bump silently switches from system mode to user mode. Treat every 67.0+ version bump on a class touching the database as a change that needs a restricted-user regression pass, not a no-op metadata edit.

**Writing or porting `WITH SECURITY_ENFORCED` into new code targeting 67.0+.** It doesn't compile there. If you're referencing older code samples, blog posts, or your own muscle memory, swap in `WITH USER_MODE` (or `WITH SYSTEM_MODE` where elevated access is deliberate).

**Assuming triggers inherit the user-mode default because "the class they're attached to is on 67.0."** Triggers don't have a version-driven mode switch at all — they are unconditionally system mode, full stop. If a trigger body itself does DML without delegating to a version-aware handler class, that DML runs with elevated access no matter what API version anything nearby is set to.

**Extending the user-mode default to Flow, process-invoked Apex, or anonymous Apex without verification.** Only classes (with the trigger exception) are confirmed to have this default-flip behavior tied to API version. Don't assume anonymous Apex windows in the developer console, or Apex actions invoked from Flow, behave identically — that hasn't been confirmed here, and asserting it without checking current documentation risks shipping wrong guidance.

---

## Terms used

- **Object permission** — Per-object Create/Read/Edit/Delete/View All/Modify All grants, set on a profile or permission set. Axis 1.
- **Field-level security (FLS)** — Per-field visible/editable grants, independent of object-level CRUD. Axis 1.
- **Profile** — The single mandatory permission container every user has exactly one of; historically the sole home for object/field/Apex/tab access plus login and session settings.
- **Permission set** — An additive grant of object permissions, FLS, and app/tab access layered on top of a profile; cannot revoke what the profile grants.
- **Permission set group** — A bundle of permission sets assigned as one unit, supporting **muting** — explicitly suppressing a specific grant a member permission set would otherwise provide.
- **Organization-wide default (OWD)** — The restrictive record-visibility floor per object (Private / Public Read Only / Public Read/Write / Controlled by Parent), which every other record-access mechanism widens above.
- **Role hierarchy** — Automatic upward record-visibility grant from a record's owner to that owner's manager and above.
- **Sharing rule** — A declarative, criteria- or ownership-based rule widening record access above OWD.
- **Manual sharing** — A one-off, user-initiated share of a single record with a specific user or group.
- **Apex-managed sharing** — Programmatic sharing grants inserted into an object's Share table by code, for logic too complex for declarative sharing rules.
- **Teams (Account/Opportunity/Case Team)** — A structured sharing mechanism assigning specific users a specific access role on a record via a dedicated related list.
- **System mode** — Apex database execution that ignores the running user's object permissions, FLS, and sharing — full access regardless of who triggered the code.
- **User mode** — Apex database execution that enforces the running user's actual object permissions, FLS, and sharing — the API 67.0+ default for classes.
- **`WITH USER_MODE` / `WITH SYSTEM_MODE`** — Inline SOQL clauses explicitly forcing a query's enforcement mode, replacing the retired `WITH SECURITY_ENFORCED`; correctly handle polymorphic fields, `WHERE`-clause fields, and report all FLS violations rather than just the first.
- **`with sharing` / `without sharing`** — Class-level keywords controlling record-level (not field-level) sharing enforcement; a 67.0+ class with neither declared now defaults to `with sharing`.

---

## Going deeper

The natural next question, once you can trace whether a given piece of Apex enforces both axes correctly, is what the *user interface* layer built on top of all this actually looks like — and how much of it is genuinely current versus how much is legacy you inherit and must not mistake for the recommended path. L08 — "Lightning Web Components and the Legacy UI You Inherit" — picks that up directly: Lightning Data Service (which has always respected both axes automatically, unlike raw Apex before 67.0), LWC as the current UI layer, and Aura/Visualforce as still-maintained but no-longer-invested-in predecessors.

To go deeper on this lesson specifically: read the record-access and sharing-architecture material directly rather than a paraphrase of it, since the interaction between role hierarchy, sharing rules, and Apex-managed sharing has enough edge cases (queues, portal/community users, territory management) that this lesson deliberately did not cover in order to stay within what's confirmed. When you next touch a class that's still below API 67.0, treat the bump itself as a small project: read the class for every SOQL/SOSL/DML statement, decide per-statement whether user mode or system mode is the *actually intended* behavior, and make that intent explicit in code rather than accidental by version number.
