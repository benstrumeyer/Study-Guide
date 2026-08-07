# Safe Impersonation
> View-as/act-as a user done right: audited, scoped, time-boxed, banner-visible, consented where required, and the real actor is always recoverable.

**Tier:** 7/10 - Safe Impersonation | **Lesson handle:** `safe-impersonation`

## Intuition

A support engineer gets a ticket: "My checkout button does nothing." The fastest way to see what the customer sees is to become the customer — log in as them, click around, watch the button do nothing yourself. That instinct is correct. The feature that satisfies it — impersonation, sometimes called "view as" or "act as" or "log in as user" — is one of the most powerful tools in an admin panel, and one of the most dangerous.

Powerful, because it collapses the gap between "customer describes a bug in a support ticket" and "engineer sees the bug." No amount of screenshots or log-reading substitutes for sitting in the actual session with the actual account state. Dangerous, because impersonation is a superpower with the subtlety of a skeleton key: once you're "in" as the user, you generally have everything the user has. You can read their private messages, see their payment methods, place orders, change their settings, message their contacts — all while the system, and possibly the user, has no idea it isn't them.

The lesson isn't "don't build impersonation." Support teams need it and will build ad-hoc, worse versions of it if you don't (a shared password reset "just to check," a raw database session swap, a support engineer asking the customer to screen-share their session token). The lesson is that impersonation has to be treated as a formal, first-class capability with its own guardrails — not a debug backdoor that happens to work.

Think of it like a hotel master key. Housekeeping needs it to do their job. But a master key that's unlogged, never expires, and looks identical to a guest's own key to anyone watching the door is a very different object from a master key that's checked out by name, timestamped, geofenced to a shift, and displays a giant "STAFF ACCESS" light on the door the whole time it's in the lock. Same capability. Wildly different risk.

## What's actually happening

Impersonation sits at the intersection of three things you've already learned in this ladder: identity (Lesson 2 — every action traces to a real staff human), the audit trail (Lesson 5 — every act is logged), and safe reading/writing (Lessons 3-4 — scoped access, captured intent). Impersonation is the moment all three get stress-tested at once, because for the duration of the session, the system is being asked to act as if the staff member *is* the customer while still knowing, underneath, that they aren't.

There are two fundamentally different modes, and conflating them is where most implementations go wrong:

**View-as (read-only impersonation).** The staff member sees exactly what the customer would see — their dashboard, their data, their broken button — but every write action is disabled or routed elsewhere. This is the lower-risk mode and should be the default for "let me see what they're seeing" tickets.

**Act-as (write-capable impersonation).** The staff member can actually perform actions as the customer — click the broken button, complete a checkout, change a setting — because reproducing or fixing the bug requires it. This is strictly more dangerous and needs everything view-as needs, plus more.

Both modes need the same skeleton, which is worth internalizing as a mental checklist before you look at any diagram:

- **Scoped**: impersonation grants access to *this one account*, not "customer data" broadly. It shouldn't be a lever a staff member pulls once and then can wander anywhere with.
- **Time-boxed**: the session has a hard expiry — minutes to a couple hours, not "until I click end session" (because people forget to click that).
- **Audited**: start, every meaningful action taken during the session, and end are all written to the tamper-evident log from Lesson 5, tagged as impersonation events with both the real actor and the impersonated subject recorded on every line.
- **Banner-visible**: while impersonating, the UI itself must make it unmistakable — to the staff member, and often to the customer — that this is not the customer's own session.
- **Consented where required**: for some products, some jurisdictions, some data sensitivities, the customer needs to actively grant permission before a staff member can enter their account, not just be notified after the fact.
- **Recoverable**: the real actor's identity, permissions, and session are never destroyed or overwritten — ending impersonation should always cleanly return the staff member to being themselves, and the system should never lose track of who "themselves" is even while impersonation is active.

Let's take these one at a time, because "audited" and "recoverable" in particular hide real engineering decisions.

### Scoping: a grant, not a mode switch

The naive implementation treats impersonation as a global mode: staff member flips a switch, picks any user ID, and the whole app now serves them the customer's data everywhere. That's a single point of failure — one compromised or malicious staff session can act as *any* customer.

The safer shape is a scoped grant: the staff member requests impersonation of one specific account (usually initiated from that account's detail page, not from a generic "impersonate" search box), the system issues a short-lived, purpose-bound credential — often literally a separate token, distinct from the staff member's own session token — that is valid only for that account, only for the impersonation window, and ideally only for the permissions that role is allowed to exercise while impersonating (which may be narrower than what the customer themselves can do — e.g., a support impersonation session might be barred from changing the customer's email or payment method even though the customer could do both).

### Time-boxing: expiry is a feature, not a nag

An impersonation session that lingers is a liability that grows the longer it's open. Hard expiry (auto-terminate after N minutes of the grant being issued, or M minutes of inactivity, whichever is shorter) means a forgotten tab doesn't become a standing backdoor. When the session expires, the staff member should be bounced back to their own identity, not left in a broken half-state.

### The audit requirement, specifically for impersonation

Lesson 5 established the audit trail as an append-only ledger recording who did what to whom, when, and why. Impersonation adds a wrinkle: during an impersonation session, "who did it" is ambiguous unless you record it deliberately. If a staff member impersonating a customer issues a refund, and your write-action logging (Lesson 4) only captures "user requested refund," the log will say the *customer* requested it — which is false, and which destroys the audit trail's value exactly when you need it most (an investigation into a suspicious refund).

The correct log shape carries both identities on every action taken during impersonation: the real actor (the staff member) and the effective subject (the customer being impersonated), plus the impersonation session ID tying the whole window together. The start and end of the session are themselves audited events, independent of whatever actions happened inside it — an impersonation session with zero actions taken is still a fact worth recording, because "staff member looked at customer's account for eleven minutes and did nothing" is itself sometimes the answer to "what happened to my account."

### Banner-visible: making the invisible visible

The single most common real-world failure mode in impersonation isn't a security bypass — it's a UI failure where the staff member forgets they're impersonating and acts as if it's their own account. They send a message meant for a teammate through the customer's chat widget. They change a setting they meant to change on their own test account. Nothing about the underlying access control failed; the human just lost track of which "self" they were.

The fix is aggressively visual: a persistent, hard-to-miss banner (fixed position, high-contrast color, present on every screen, ideally with a live countdown to expiry) stating who is being impersonated and by whom, with a one-click "exit impersonation" control always in reach. Treat this the way you'd treat a "recording" indicator on a call — it exists as much to protect the staff member from their own autopilot as it does to protect the customer.

There's a second audience for visibility: the customer. Depending on your product and its sensitivity, the customer may also need to know, either in real time (their own UI shows "a support agent is viewing your account") or after the fact (a notification: "Support accessed your account on [date] regarding ticket #1234"). Financial, health, and legal products often treat this as non-negotiable; a low-stakes SaaS dashboard might treat it as a nice-to-have. This is a product and legal decision, not a pure engineering one — but the mechanism needs to exist before the decision can be "no, we won't show it," rather than defaulting silently to invisible because nobody built the notification.

### Consent: sometimes a checkbox, sometimes a gate

For some products, staff can impersonate unilaterally as part of normal support operation (a project-management SaaS tool helping a confused customer, say) — the terms of service already cover it, and post-hoc audit visibility is the control. For others — anything touching health records, financial accounts, or anywhere a regulator or contract requires it — impersonation without the customer's active, in-the-moment consent is not a lesser-audited version of the feature, it's a different feature that shouldn't exist. The mechanism there looks like: staff requests access, customer gets a prompt ("Support agent Priya wants to view your account for ticket #1234 — Allow / Deny"), and only an explicit "Allow" issues the grant. Know which regime your product lives in before you build the button — "we'll just log it well" is not a substitute for consent when consent is actually required.

### Recoverable: the real actor never disappears

This is the property that's easy to get right by accident and catastrophically wrong on purpose. The temptation, especially in a quick implementation, is to have "impersonate" literally swap the session — overwrite the staff member's session data with the customer's, log them in as the customer, and treat "stop impersonating" as logging back in as themselves.

Don't do this. The staff member's own authenticated session should remain intact and primary throughout; impersonation should be a capability layered on top of it (an additional token, an additional claim, an additional context passed through the request), not a replacement for it. If impersonation is implemented as a true session swap, then a crash, a closed tab, or a network blip mid-session can strand the staff member logged in as the customer with no easy way back — or worse, leave the *next* person who opens that browser looking at the customer's account under the previous staff member's login. "Recoverable" means the exit path is always structurally available, not dependent on the staff member successfully clicking a button before something goes wrong.

## The workflow (copy this)

```mermaid
sequenceDiagram
    actor Staff as Staff Member (own session)
    participant Panel as Admin Panel
    participant Auth as Impersonation Service
    participant Audit as Audit Log
    actor Cust as Customer (optional)

    Staff->>Panel: Request impersonation (account ID, reason, ticket ref)
    Panel->>Auth: Validate staff permission for this scope
    alt consent required
        Auth->>Cust: Push consent request
        Cust-->>Auth: Allow / Deny
    end
    Auth->>Audit: Log SESSION_START (actor=staff, subject=customer, reason)
    Auth-->>Panel: Issue scoped, time-boxed impersonation token
    Panel-->>Staff: Enter impersonated view + persistent banner + countdown

    loop within session, before expiry
        Staff->>Panel: Perform action (view or write)
        Panel->>Audit: Log ACTION (actor=staff, subject=customer, session_id, detail)
        Panel-->>Staff: Reflect result
    end

    alt staff exits manually
        Staff->>Panel: Click "Exit impersonation"
    else time expires
        Panel->>Panel: Auto-terminate on expiry
    end
    Panel->>Audit: Log SESSION_END (duration, action count)
    Panel-->>Staff: Return to own identity, own session intact
```
**Every action inside the window carries both identities and a shared session ID; the session itself is a logged event independent of what happens inside it.**

Concretely, when you build this:

1. **Entry point is scoped, not global.** Impersonation is initiated from a specific customer record, not a generic "log in as any user" search — this keeps the grant naturally bound to one account.
2. **Check the permission, not just the role.** "Support staff can impersonate" is too coarse — check whether *this* staff member's role is allowed to impersonate *this* account (a junior agent probably shouldn't be able to impersonate an enterprise customer's admin user).
3. **Issue a separate, scoped, short-lived token** rather than mutating the staff member's own session.
4. **Gate on consent if your product/regulatory posture requires it** — build the request/approve mechanism, don't assume post-hoc audit is sufficient.
5. **Log session start before any action is possible**, so even a zero-action session that ends abnormally still has a record.
6. **Render the banner as a layout-level concern**, not a per-page afterthought — it should be structurally impossible to render an impersonated view without it.
7. **Log every write with both actor and subject**, reusing the write-action pattern from Lesson 4 (reason, confirmation, idempotency) — impersonated writes are not exempt from those controls, they need them more.
8. **Enforce expiry server-side**, not just as a client-side countdown — the token itself should stop being valid, not just stop being displayed.
9. **Log session end unconditionally**, including forced/automatic termination, with a summary (duration, action count) that makes later review fast.

## Produce the artifact

Write a one-page **Impersonation Design Doc** for a feature area in a system you know (real or hypothetical — a support tool, an e-commerce admin, a SaaS dashboard). Cover:

1. **Mode**: view-as, act-as, or both — and why. If both, what's different about act-as's guardrails?
2. **Scope of the grant**: exactly what does the staff member gain access to, and what's explicitly excluded (e.g., "cannot view stored payment methods even while impersonating")?
3. **Time box**: session duration, idle timeout, and what happens on expiry mid-action.
4. **Consent model**: unilateral-with-audit, or explicit customer approval — state which, and why, given your product's stakes.
5. **Banner/visibility spec**: what the staff member sees, and whether/how the customer is notified.
6. **Audit line shape**: sketch the fields your audit log records for a single impersonated action (actor, subject, session ID, action, reason, timestamp — what else?).
7. **Recovery path**: describe, in one paragraph, what happens if the staff member's browser crashes mid-session. Trace it through to confirm the real actor's own session survives untouched and the impersonation token simply expires inert.

This is deliberately not code — the point is that these decisions need to be made and written down *before* implementation, because retrofitting consent or fixing a session-swap architecture after the fact is a painful rebuild, not a config change.

## Pitfalls

- **Session swap instead of a layered grant.** If "impersonate" is implemented as literally logging in as the customer, the staff member's real identity disappears for the duration — audit attribution gets murky, and recovery from a crash is not guaranteed. Keep the staff session primary and layer the impersonation context on top.
- **No expiry, or client-side-only expiry.** A banner countdown that hits zero but a token that's still valid server-side is theater, not a control. Enforce the boundary where the request is actually authorized.
- **Treating view-as and act-as as the same risk level.** A team that builds one flag ("impersonating: true/false") without separating read from write ends up either over-restricting support (can't reproduce write bugs) or under-restricting it (view-as tickets casually become full account takeover). Decide per use case, and prefer defaulting to view-as unless act-as is specifically justified.
- **Logging the session but not the actions inside it.** "Staff member X impersonated customer Y from 2:03pm to 2:19pm" without a record of *what happened* in those sixteen minutes is close to useless when a customer disputes a charge that appeared during that window.
- **Banner that can be dismissed or navigated away from.** If the impersonation indicator is a toast that fades after five seconds, or lives on one page but not others, it stops doing its job the moment the staff member forgets. It needs to be structurally persistent.
- **No permission check on *who* can impersonate *whom*.** Broad "any support staff can impersonate any customer" grants recreate the god-mode risk this whole ladder is building toward avoiding (Lesson 10) — pair impersonation with the least-privilege model from Lesson 6.
- **Assuming audit logging alone satisfies consent requirements.** In regulated contexts, "we recorded that we did it" is not the same control as "the customer agreed we could do it." Confirm which one your product actually needs — don't default to the cheaper one because it's easier to build.

> **Common misconception:** "We log every impersonation session, so we're covered." Logging the session boundary (start/end, who/whom) is necessary but not sufficient — without per-action attribution *inside* the session, you know a staff member was in the account for fifteen minutes but not what they did there, which is exactly the gap an investigation needs closed. The log has to reach into the session, not just bracket it.

## Terms used

- **View-as**: read-only impersonation — staff sees the customer's data/UI but cannot perform write actions as them.
- **Act-as**: write-capable impersonation — staff can perform actions (clicks, submissions, changes) as the customer.
- **Scoped grant**: an impersonation authorization limited to one specific account and a defined set of allowed actions, rather than a global mode switch.
- **Time-boxed**: bounded by a hard expiry (absolute and/or idle timeout), after which the grant is no longer valid regardless of UI state.
- **Banner-visible**: a persistent, layout-level UI indicator that impersonation is active, present on every screen for the duration.
- **Consented impersonation**: a mode requiring the customer's explicit, in-the-moment approval before a staff member's access is granted.
- **Effective subject**: the customer being impersonated, as distinct from the real actor (the staff member) — both must appear on every logged action.
- **Session ID (impersonation)**: a unique identifier tying session start, every in-session action, and session end together in the audit log.
- **Layered grant**: an architecture where impersonation is an additional capability attached to the staff member's own intact session, rather than a replacement for it.

## Going deeper

- Compare impersonation to **"break-glass" access** (Lesson 10) — impersonation is scoped to one account by design; break-glass is a broader, rarer emergency-elevation pattern. Notice how similar their guardrails are (time-box, audit, visible) even though the trigger and blast radius differ.
- Look at how regulated industries (healthcare, finance) handle "minimum necessary access" doctrines — many jurisdictions' data-protection rules effectively mandate the consent and audit properties described here as a legal floor, not just good practice.
- If your org uses an identity provider with delegated/impersonated-token support (a token that carries both an "actor" and an "act on behalf of" claim), that's the same layered-grant idea implemented at the protocol level rather than bolted onto application code — worth knowing that pattern has a name (actor tokens / delegation) if you're building this from scratch.

## Check yourself

<details>
<summary>1. Why is a "session swap" implementation of impersonation risky, even if every action gets logged correctly?</summary>

Because the staff member's own authenticated session is destroyed rather than preserved — if something goes wrong mid-session (crash, closed tab, network failure), there's no guaranteed clean path back to being themselves, and the next use of that browser/session could inherit the customer's identity instead. Impersonation should layer on top of an intact staff session, not replace it.
</details>

<details>
<summary>2. What's the difference between "audited" and "banner-visible," and why do you need both?</summary>

Audited means every action is recorded after the fact for later review/investigation. Banner-visible means the staff member (and possibly the customer) can see, in real time, that impersonation is active. Audit protects the record; the banner protects against the staff member's own autopilot causing a mistake in the moment. One without the other leaves a gap: audit-only means mistakes aren't prevented, just discovered later; banner-only with no audit means there's no way to investigate afterward.
</details>

<details>
<summary>3. When is consent (versus audit-only) the right model, and what marks the difference?</summary>

Consent is required when the product/regulatory context treats account access itself — not just misuse of it — as something the customer must actively agree to (health, financial, legal contexts, or contractual/regulatory mandate). Audit-only is acceptable where the terms of service already cover support access as part of normal service, and post-hoc visibility (a log entry, a notification) is judged sufficient. The marker is whether "we recorded that we did it" satisfies your legal/product obligations, or whether "the customer agreed we could" is actually required.
</details>

<details>
<summary>4. Why should an impersonation grant be scoped to one account rather than being a global staff mode?</summary>

A global mode means any single impersonation session (or compromised staff credential) can reach any customer account, turning impersonation into a much larger blast-radius risk. Scoping the grant to one account at initiation — tied to that specific customer record — keeps the capability bounded to what the support task actually requires.
</details>

<details>
<summary>5. A refund is issued during an impersonation session. What does a correct audit log line need to capture that a naive write-action log wouldn't?</summary>

It needs both identities: the real actor (the staff member who actually performed the action) and the effective subject (the customer on whose behalf/account it happened), plus the impersonation session ID linking it to the session's start/end. A naive log that only records "customer requested refund" would misattribute the action to the customer and break the audit trail's value exactly when it's needed — investigating a disputed action.
</details>

## TL;DR

- Impersonation lets staff see or act as a customer to resolve support issues — powerful, and dangerous if treated as a casual debug backdoor.
- Separate **view-as** (read-only) from **act-as** (write-capable) — default to view-as, justify act-as per use case.
- Every grant must be **scoped** to one account, **time-boxed** with server-enforced expiry, and **audited** at both the session level and the per-action level (recording both real actor and effective subject).
- The UI must be **banner-visible**, persistently, structurally — not a dismissible toast — so staff never lose track of which identity they're acting as.
- Use **consent** (explicit customer approval) instead of audit-only when your product/regulatory context requires it — know which regime you're in before you build.
- Architect impersonation as a **layered grant** on top of the staff member's intact session, never a session swap — this is what makes the real actor always **recoverable**, even after a crash.
- Impersonated writes still need the full write-action discipline from Lesson 4 (reason, confirmation, idempotency) — impersonation doesn't exempt them, it raises the stakes.
