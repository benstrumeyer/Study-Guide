# Access Controls and Identity for PHI
> Every person who can see PHI needs their own login, the narrowest role that lets them do their job, a session that dies when they walk away, and a break-glass door that is watched, not just unlocked.

**Tier:** 6/10 - Intermediate | **Lesson handle:** `access-controls-and-identity`

*This lesson is education, not legal or compliance advice. It explains engineering concepts in plain terms; it does not tell you whether your specific system is compliant. Consult qualified counsel and a compliance professional for that determination.*

## Intuition

Think about a hospital building. It has one front door with a badge reader, not a shared key that every employee carries in their pocket. Each badge is tied to one named person. A nurse's badge opens patient floors but not the pharmacy vault. If someone leaves their badge on a desk and walks away, the door doesn't stay open forever — eventually it needs re-authentication. And there's a special key, kept in a glass case marked "break in case of emergency," that opens the vault when the pharmacist is unreachable and a patient needs medication now — but breaking that glass sets off an alarm and someone reviews the tape afterward.

That's access control for PHI, translated into a physical metaphor: unique identity per person (the named badge), least-privilege roles (which doors the badge opens), automatic logoff (the door doesn't stay propped), and break-glass access (the emergency key that's watched, not silent).

This lesson is the "who's allowed in, and how much" layer. Lesson 5 covered encryption — making PHI unreadable to anyone without the key. Lesson 7 covers the ledger — recording what happened after someone got in. This lesson sits between them: deciding, in real time, who gets to touch PHI at all, and how tightly that touch is scoped.

The unifying idea running through all four pieces is minimum-necessary from Lesson 2, now enforced by system design instead of by policy memo. A role that theoretically shouldn't see billing data but technically can, because nobody built the boundary, isn't following minimum-necessary — it just hasn't been caught yet.

## What's actually happening

The HIPAA Security Rule's technical safeguards include access control as one of five standards (the others: audit controls, integrity, person-or-entity authentication, and transmission security — audit logging is Lesson 7, encryption/transmission is Lesson 5). Access control has four implementation specifications, and their required-vs-addressable status matters because it changes what "compliant" even means for each one:

| Specification | Status | What it actually asks for |
|---|---|---|
| Unique user identification | **Required** | Every user gets their own identifier; no shared logins |
| Emergency access procedure | **Required** | A documented way to get to ePHI during an emergency when normal access fails |
| Automatic logoff | **Addressable** | Sessions end after inactivity |
| Encryption and decryption | **Addressable** | (Covered in Lesson 5) |

"Addressable" doesn't mean optional — it means you must implement it, or implement an equivalent alternative measure, or document a reasonable justification for why it doesn't apply, all traced back to your risk analysis (Lesson 3). Skipping automatic logoff because it's "only addressable" is a common misreading with no basis in the rule's actual text.

### Unique user identification

This one is deceptively simple to state and surprisingly easy to violate in practice. The rule: every person who touches ePHI has their own tracked identifier, and that identifier is never shared. Violations show up in real systems as:

- A generic `clinic_admin` / `nurse01` login shared across a whole shift.
- A service account with a human's password baked in "temporarily" that never got rotated out.
- Contractor access provisioned under an existing employee's account because setting up a new one was slower.
- Vendor support logging in as "root" or "support" instead of a named account.

The reason this is required, not addressable, is that everything downstream depends on it. Audit logging (Lesson 7) is worthless if the log says `clinic_admin viewed record #4471` and three different humans used that login that day. Role-based access is worthless if you can't tie a role to a specific accountable person. Unique identity is the load-bearing wall; everything else in this lesson is built on top of it.

### Role-based access control (RBAC) as minimum-necessary in code

Minimum-necessary said: don't show people PHI they don't need for their job. RBAC is the engineering mechanism that makes that statement enforceable instead of aspirational.

The pattern is familiar to any engineer who's built permissions systems: define roles (front-desk scheduler, nurse, billing clerk, physician, admin), attach a set of permissions to each role, and assign users to roles rather than granting permissions to individuals one at a time. What's specific to a healthcare context is the *granularity* the role boundaries need to reflect — not just "can view patient records" as a single on/off switch, but distinctions like:

- A scheduler can see a patient's name, contact info, and appointment slot, but not their diagnosis or chart notes.
- A billing clerk can see charges and insurance info, but doesn't need the clinical narrative.
- A nurse on the cardiology floor can see cardiology patients' charts, but a stale role config might also let them see psychiatry patients across the building — which is where "least privilege" and "minimum necessary" become the same design question asked in two vocabularies.

A frequent real-world failure mode is *role sprawl*: over time, one-off exceptions get bolted onto individual accounts ("just give Sarah billing access too, she's covering for someone this week") until the role structure no longer reflects who should actually have access, and nobody remembers why. Periodic access review — someone actually looking at who has what role and revoking what's no longer needed — is the maintenance work that keeps RBAC honest. Without it, RBAC degrades into "everyone eventually has admin."

Also worth naming precisely: **authentication** answers "who are you" (Lesson 5's key management and this lesson's unique IDs feed into it); **authorization** answers "what are you allowed to do now that we know who you are" (that's RBAC). They're separate mechanisms that are easy to conflate — a system can authenticate someone perfectly and still authorize them into far more than they need.

### Automatic logoff

An authenticated session left open indefinitely is a standing invitation. A shared workstation in a nurses' station, logged in and left unattended for twenty minutes, means anyone walking by is now looking at PHI under someone else's identity — and any access that happens is attributed to the person who logged in, not the person who's actually there.

Automatic logoff terminates or locks a session after a period of inactivity, requiring re-authentication to continue. The engineering shape of this is ordinary session-timeout logic — but the *reasoning* for where you set the timeout is healthcare-specific: shared clinical workstations (nurses' stations, shared exam-room terminals) warrant shorter timeouts than a single physician's personal laptop, because the threat model is different. A workstation many people can walk up to needs to lock fast; a device only one credentialed person ever touches has more room. This is a risk-analysis judgment call (Lesson 3), not a fixed number this lesson will invent.

### Break-glass emergency access

Sometimes the person who needs PHI right now isn't the person whose role normally grants it — a physician covering an unfamiliar patient in an emergency, an on-call provider without standing access to a particular record. Rigid RBAC that has no escape hatch creates a real patient-safety problem: a system that's *too* locked down can kill someone as surely as one that's too open.

Break-glass access is the designed escape hatch: a mechanism that lets an authorized user override normal role restrictions to reach PHI immediately, in an emergency, *without* going through the normal request-and-approval workflow first. The "emergency access procedure" specification in the Security Rule is what requires this to exist at all — required, not addressable, precisely because "no override exists" is itself a safety failure mode.

The part engineers most often build wrong isn't the override itself — it's what has to surround it for the override to be trustworthy rather than a backdoor:

1. **It must be distinguishable from normal access.** The system needs to know "this was a break-glass event," not just log it as an ordinary role-permitted read.
2. **It must be logged with extra weight**, not just recorded the same as everything else — this is a natural trigger for Lesson 7's audit review, not a substitute for it.
3. **It must trigger review, ideally proactively.** Someone should look at every break-glass event afterward and ask "was this actually necessary?" A break-glass mechanism nobody ever reviews isn't emergency access — it's a permanent bypass with a reassuring name.
4. **It should be reasonably hard to invoke accidentally**, but not so hard that a genuine emergency is slowed down chasing approvals — the whole point is removing friction *in the moment*, while adding accountability *after*.

The throughline for all four controls in this lesson is the same: minimum-necessary isn't a policy statement you write once — it's a property that has to be re-earned on every login, every role assignment, every idle session, and every emergency override. Access control is minimum-necessary enforced continuously, not minimum-necessary enforced at design time and then left alone.

```mermaid
flowchart TD
    A["User attempts to access PHI"] --> B{"Unique identity verified?"}
    B -- "No / shared login" --> Z["Deny — fix identity before anything else"]
    B -- "Yes" --> C{"Does user's role<br/>grant this specific access?"}
    C -- "Yes" --> D["Grant access scoped to role<br/>(minimum-necessary)"]
    C -- "No" --> E{"Genuine emergency,<br/>no time for normal request?"}
    E -- "No" --> F["Deny — route through<br/>normal access request"]
    E -- "Yes" --> G["Break-glass override:<br/>grant access NOW"]
    G --> H["Flag event as break-glass,<br/>log with extra weight"]
    H --> I["Mandatory post-hoc review:<br/>was this necessary?"]
    D --> J["Session runs until<br/>automatic logoff on inactivity"]
```
**The default path is role-scoped and quiet; the emergency path is fast to enter but never quiet — it always ends in review.**

## The workflow (copy this)

A practical sequence for building or auditing access control into a system that touches PHI:

1. **Eliminate every shared or generic login first.** Before anything else, confirm each human and each service account that touches ePHI has its own unique identifier. This is the required specification everything else depends on; don't move to step 2 until it's true.
2. **Define roles from job function, not from org chart or convenience.** Ask "what does this job need to see to do its work" — not "what department is this person in." Write the role's permission boundary down before you write the code.
3. **Scope each role to the narrowest field- and record-level access that still lets the job get done.** Prefer "cardiology nurse sees cardiology patients" over "nurse sees all patients." Prefer "billing sees charges" over "billing sees the chart."
4. **Implement automatic logoff, and set the timeout by threat model.** Shared/public-facing workstations get shorter timeouts than single-user trusted devices. Document the reasoning, don't just pick a number.
5. **Design the break-glass path as a first-class feature, not an afterthought.** It needs its own UI/API path, its own log entry that's flagged as an override, and it needs to exist *before* the emergency that requires it, not built in response to one.
6. **Wire break-glass events into mandatory review**, not optional review. Someone with authority to ask "was this justified?" needs to actually ask it, on a schedule, for every event — connecting forward into Lesson 7's audit-review obligation.
7. **Schedule periodic access review as ongoing maintenance**, not a one-time setup task. Roles drift; permissions granted for a temporary need outlive the need. Put a recurring "who has access to what, and do they still need it" review on the calendar.
8. **Re-run this against your risk analysis (Lesson 3).** Every choice here — timeout length, role granularity, break-glass friction — should trace back to a documented risk-based reason, especially for the addressable automatic-logoff specification.

## Produce the artifact

Sketch (on paper or in a doc — this doesn't need to be code yet) an **access control matrix** for a small telehealth practice with these roles: front-desk scheduler, medical assistant, physician, billing clerk, practice admin.

For each role, list:
- What PHI fields/record types they can see (e.g., "appointment time and patient name" vs. "full clinical notes" vs. "diagnosis codes and charges").
- What actions they can take on that data (view only, view + edit, view + edit + delete).
- Whether they need break-glass eligibility, and under what condition it would apply to them specifically.
- What automatic-logoff timeout you'd assign their typical device (shared front-desk terminal vs. physician's own laptop vs. a mobile app), and one sentence justifying why.

This exercise is the actual design work RBAC requires — most real access-control bugs trace back to nobody having done this matrix explicitly before writing permission-check code.

## Pitfalls

- **Treating "addressable" as "optional."** Automatic logoff being addressable means you must implement it or a documented, risk-justified alternative — not that you can skip it because it wasn't marked required.
- **Shared clinical logins for "convenience."** A shift-shared `frontdesk` account defeats unique identification, and every downstream control (audit logs, RBAC, break-glass tracking) inherits the ambiguity.
- **Role sprawl from one-off exceptions.** Ad hoc permission grants that were "just for this week" and never got revoked are how RBAC quietly turns into "everyone has access to everything."
- **Building break-glass with no review loop.** An override mechanism that's logged but never actually reviewed by anyone is functionally an undocumented backdoor with better PR.
- **Confusing authentication with authorization.** Strong login security (MFA, password policy) says nothing about whether the authenticated user's role is scoped correctly. Both have to be right.
- **One timeout value for every device type.** A shared nurses'-station kiosk and a single physician's personal laptop have different threat models; a single global session-timeout setting usually under-protects the shared device or over-annoys the personal one.
- **RBAC granularity that stops at "can view patient records: yes/no."** A binary switch is minimum-necessary in name only if it doesn't distinguish scheduling data from clinical notes from billing detail.

> **Common misconception:** "Break-glass access is a compliance loophole — if it exists, HIPAA doesn't apply to that access." The opposite is true: break-glass access is *required* by the Security Rule's emergency access specification precisely so emergencies don't force a choice between patient safety and having no access control at all. What makes it defensible isn't that it bypasses the rules — it's that the bypass is logged, flagged, and reviewed after the fact. An override nobody ever looks back at isn't compliant break-glass; it's just an open door with a label on it.

## Terms used

- **Unique user identification** — a Security Rule required specification: every person/service touching ePHI has a distinct, non-shared identifier.
- **Role-based access control (RBAC)** — granting permissions by assigning users to predefined roles, rather than configuring access person by person.
- **Least privilege** — giving each role only the access it needs to function, no more; the access-control expression of minimum-necessary.
- **Automatic logoff** — a Security Rule addressable specification: sessions terminate or lock after inactivity, requiring re-authentication.
- **Break-glass access** — an emergency override mechanism letting an authorized user bypass normal role restrictions immediately, paired with flagged logging and mandatory post-hoc review.
- **Authentication** — verifying who a user is (login credentials, MFA).
- **Authorization** — determining what an authenticated user is permitted to do.
- **Role sprawl** — the gradual, undocumented accumulation of one-off permission exceptions until role definitions no longer reflect actual need.
- **Access review** — periodic, deliberate re-examination of who holds which roles/permissions, to catch and revoke access that's no longer needed.

## Going deeper

- Re-read Lesson 3's required-vs-addressable framing and Lesson 2's minimum-necessary definition — this lesson is those two ideas made concrete in login and permission code.
- Look at how your own system (or one you use) actually implements session timeout today: is the duration documented anywhere as a deliberate choice, or is it just whatever the framework defaulted to?
- If you have access to any system with an emergency-override or "admin impersonation" feature, ask: is every use of it logged distinctly from normal access, and does anyone actually review that log? That question generalizes past healthcare.
- Lesson 7 picks up directly from here: once access is correctly scoped, the next question is proving — after the fact, in a tamper-evident way — who actually used it and on what.

## Check yourself

1. Why is "unique user identification" marked *required* while "automatic logoff" is marked *addressable* — and why doesn't that difference make automatic logoff optional?
2. A hospital gives every nurse on a floor the same login to speed up shift changes. Name two distinct downstream controls this breaks, beyond the login-sharing itself.
3. What are the three things that must be true of a break-glass access event for it to be defensible, beyond just "the override worked and got someone into the record"?
4. Why should a shared nurses'-station terminal and a physician's personal laptop plausibly have different automatic-logoff timeouts, even though both access the same ePHI?
5. Explain the difference between authentication and authorization in one sentence each, and give a healthcare example of a system that gets one right and the other wrong.

<details>
<summary>Answers</summary>

1. Unique user identification is the foundation every other control depends on — audit logs, RBAC, and break-glass tracking are all meaningless if you can't tie an action to one accountable person, so HIPAA leaves no room for a documented alternative. Automatic logoff is addressable because a reasonable alternative safeguard (or a documented risk-based justification) can satisfy the same underlying risk in some environments — but "addressable" still requires you to implement it, an equivalent, or document why it doesn't apply; it is not a free pass to skip it.
2. It breaks audit logging (Lesson 7) — a log entry attributed to "nurse01" can't identify which specific nurse acted — and it breaks meaningful RBAC/access review, since permissions and any future revocation can't be tied to an individual's actual role or continued need.
3. It must be (a) distinguishable in the system from ordinary role-permitted access, (b) logged with extra weight/flagged as an override, and (c) subject to mandatory post-hoc review by someone asking whether it was actually justified.
4. The threat models differ: a shared terminal is walkable-up-to by many people, so an unattended open session is a much higher-probability exposure than on a single physician's personal device that only one credentialed person typically touches — the timeout should reflect who could realistically exploit an idle session, not just what data is on screen.
5. Authentication verifies who you are (e.g., login + MFA); authorization determines what you're allowed to do once identified (e.g., role-based permissions). A system can have excellent MFA (authentication done right) but grant every authenticated user full record access regardless of role (authorization done wrong) — strong login security says nothing about whether access is properly scoped.

</details>

## TL;DR

- Access control for PHI has four Security Rule specifications: unique user identification (required), emergency access procedure (required), automatic logoff (addressable), encryption (addressable, covered in Lesson 5).
- Unique identity per person is the load-bearing wall — shared logins break audit logging, RBAC, and break-glass tracking all at once.
- RBAC is minimum-necessary enforced in code: scope roles by job function, at field/record granularity, not a binary "can view patients" switch.
- Automatic logoff timeout should be set by threat model (shared workstation vs. personal device), not a single global default — and "addressable" does not mean optional.
- Break-glass access is required, not a loophole: it must be flagged distinctly, logged with extra weight, and subject to mandatory post-hoc review to be defensible.
- Authentication (who you are) and authorization (what you can do) are separate mechanisms — getting one right doesn't guarantee the other.
- Role sprawl and skipped periodic access review are the main ways RBAC quietly decays into "everyone has access to everything."
- Every choice here should trace back to the risk analysis from Lesson 3 — this lesson is not legal or compliance advice.
