# Feature & Entitlement Overrides
> A per-account override is a promise your future self has to keep — treat every one as debt you can see, not a flag you forget.

**Tier:** 8/10 - Feature & Entitlement Overrides | **Lesson handle:** `feature-and-entitlement-overrides`

## Intuition

Picture the support queue. A customer's trial expired but their card failed silently, and they're locked out mid-demo to a prospect. Sales wants to close a deal and needs the enterprise SSO feature turned on for one account, today, before the contract is signed. A customer hit a usage cap because of a billing bug that isn't their fault. In every one of these cases, the fix is the same shape: someone with admin access reaches into the data model and flips a switch that isn't supposed to be flipped by hand. `beta_features: ["sso"]`. `seat_limit: 500`. `plan_override: "enterprise_trial"`.

The switch works. That's exactly the problem. It works so well, and so immediately, that nobody builds the second half of the feature — the part where the override goes away, or gets accounted for, or even gets noticed again. Six months later the account is on a legacy plan that technically doesn't include SSO, paying for 50 seats, using 500, and nobody remembers why, because the override was a `UPDATE` statement, not a decision anyone had to revisit.

This lesson is about the discipline that keeps a one-off exception from becoming permanent, invisible policy. Not "don't grant overrides" — sales and support need this lever, and pretending they don't is how staff route around your system with direct database access instead. The discipline is: every override is a record with an owner, a reason, an expiration, and a place it shows up until it's resolved. An override without those four things isn't flexibility. It's drift you haven't discovered yet.

## What's actually happening

An entitlement is the system's answer to "what is this account allowed to do or have." Normally that answer is derived — computed from the plan they're on, the contract they signed, the usage they've paid for. Derived state is self-consistent by construction: change the plan, and every entitlement that depends on the plan updates automatically.

An override breaks that derivation on purpose, for one account, for a reason that lives outside the normal plan logic. It's a patch applied directly to the output instead of a change to the inputs. That's precisely why it's dangerous: the system can no longer explain, from its own source of truth, why this account has this entitlement. The plan says X. The account has Y. The only record of *why* is whatever the person who did it happened to write down — or didn't.

Three things go wrong when overrides aren't governed, and they compound:

**Silent drift.** The override was meant to be temporary — "just until the invoice clears," "just for the demo this week" — but nothing ever revisits it. There's no clock counting down, so it doesn't expire, it just persists. A year later, an account audit or a billing reconciliation finds a mismatch between what's being paid for and what's being granted, and nobody can reconstruct why. This is the single most common failure mode of override systems, and it's structural, not a matter of staff carelessness: if the system doesn't force revisitation, revisitation doesn't happen. Humans are bad at remembering to undo things that currently look fine.

**Unaccountable grants.** Without a reason field that's actually required (not optional, not free-text nobody reads), overrides become untraceable. "Why does this account have unlimited API calls?" has no answer except "someone must have set that at some point." This is a support and security liability at once — support can't tell a customer why their account behaves the way it does, and security can't tell whether an override was a legitimate business decision or a staff member helping a friend.

**Reconciliation blindness.** If overrides live only as scattered boolean flags and ad-hoc columns, there's no way to answer basic operational questions: how many active overrides do we have right now? Which ones are overdue for review? What's our exposure if we had to honor every override as if it were a real commitment (because legally, once granted, it often is)? Without a queryable, centralized override *model* — not just implementation but a genuine list you can enumerate — that question requires someone hand-grepping the database.

The fix is to treat overrides as first-class records, not incidental state mutations. A dedicated table (or equivalent), not just a flag jammed onto the user or account row. Each override row carries: what it grants or changes, who granted it and when, why (a real reason, ideally from a constrained set plus free text, tied to a ticket or deal), and — this is the load-bearing field — when it expires or what condition resolves it. An override with no expiry isn't an override, it's a permanent, undocumented amendment to your pricing.

```mermaid
erDiagram
    ACCOUNT ||--o{ ENTITLEMENT_OVERRIDE : "has active"
    ACCOUNT ||--|| PLAN : "subscribes to"
    PLAN ||--o{ PLAN_ENTITLEMENT : defines
    ENTITLEMENT_OVERRIDE {
        string account_id
        string entitlement_key
        string granted_value
        string reason
        string ticket_ref
        string granted_by
        datetime granted_at
        datetime expires_at
        string status
    }
    STAFF_ACTOR ||--o{ ENTITLEMENT_OVERRIDE : grants
    ENTITLEMENT_OVERRIDE ||--|| AUDIT_LOG_ENTRY : "recorded as"
```
**Effective entitlements are Plan-derived state plus an explicit, expiring, attributed override layer on top — never a silent edit to the plan-derived state itself.**

The runtime resolution order matters too: when the system needs to know "can this account use SSO," it should check for an active, non-expired override first, then fall back to the plan. That resolution logic has to live in one place (the entitlement-check function, not scattered `if account.beta_flag` checks across the codebase) so that expiry actually takes effect everywhere at once, and so a new feature check doesn't accidentally forget to look at overrides at all.

> **Common misconception:** "It's just a flag, it's not really a financial commitment." Once a customer has been using enterprise SSO for eight months because support flipped it on during a trial extension, taking it away reads to them as a broken promise and a downgrade — regardless of what the contract says. Overrides that live long enough become de facto entitlements customers will fight to keep, and legal/finance may agree with them. Track overrides like liabilities because eventually someone will treat them as one.

## The workflow (copy this)

This is the shape of an override system regardless of stack — Retool-built, bespoke internal tool, or a feature-flag vendor with per-account targeting.

1. **Define entitlements as data, not code branches.** Every overridable thing — feature access, a numeric limit, a plan tier — has a stable key (`entitlement.sso_enabled`, `entitlement.seat_limit`) and a documented default source (which plan tier grants it, and at what value). If you can't name the entitlement, you can't override it safely.
2. **Route every override through one creation path.** No direct database edits, no "just update the column" from an engineer doing a favor. One form, one API, one function — `grantOverride(accountId, entitlementKey, value, reason, ticketRef, expiresAt, grantedBy)`. This is where you enforce the required fields.
3. **Make expiry mandatory, not optional.** The form should not let staff submit without either a concrete expiration date or a small enum of "acceptable indefinite" categories (e.g., "until contract renewal," resolved by an automated check, not a human remembering). Default the date picker to something short — 30 days — and require an explicit reason to go longer, the same way you'd require justification for widening any other blast radius.
4. **Require a reason and a reference.** Free text is fine as a supplement but the primary reason should be a constrained choice ("billing issue," "sales exception," "support goodwill," "beta participant") plus a link to the ticket, deal, or case that motivated it. This is what makes the override answerable later, by someone who wasn't in the room.
5. **Write the override, then write the audit entry — same transaction.** The override table entry and the audit log entry for "staff X granted Y to account Z because W" are two views of the same event; they should never be able to exist independently (see Lesson 5, The Audit Trail).
6. **Resolve entitlements through override-aware logic everywhere.** One function checks "is there an active override for this key on this account," falls back to plan-derived default if not. No feature check anywhere in the codebase should read the plan directly and ignore the possibility of an override, or vice versa.
7. **Run expiry as a real process, not a hope.** A scheduled job flips expired overrides to `expired` status and, critically, *notifies someone* — the original granter, their team, or a queue — rather than just quietly reverting access. Silent auto-revocation surprises customers exactly like silent auto-grant surprised finance.
8. **Surface a live dashboard of active overrides.** Anyone who asks "what overrides are currently live, who granted them, and when do they expire" should get an answer from a query, not an archaeology project. This is your reconciliation surface — it's what an account manager checks before a renewal call, and what finance checks before recognizing revenue.
9. **Review periodically, not just on expiry.** A recurring pass (monthly or quarterly, depending on volume) where someone looks at all overrides older than N days and asks "should this become a real plan change, or does it need to end." Long-lived overrides are usually one of two things: a pricing decision nobody formalized, or a bug nobody fixed. Both need to graduate out of "override" into something intentional.

```mermaid
sequenceDiagram
    actor Staff
    participant Panel as Admin Panel
    participant OS as Override Service
    participant DB as Override Store
    participant Audit as Audit Log
    participant Job as Expiry Job

    Staff->>Panel: Request override (key, value, reason, ticket, expiry)
    Panel->>Panel: Validate reason + expiry required
    Panel->>OS: grantOverride(...)
    OS->>DB: Insert override row (status=active)
    OS->>Audit: Write audit entry (same transaction)
    OS-->>Panel: Confirmation
    Note over Job,DB: Time passes
    Job->>DB: Scan for expires_at <= now
    Job->>DB: Set status=expired
    Job->>Staff: Notify granter (not silent)
```
**An override is created through one gated path and dies through one scheduled path — never through an untracked edit in either direction.**

## Produce the artifact

Design the `entitlement_override` record and its lifecycle for a product you know (or the one from earlier lessons). Produce two things:

**1. The schema**, as a short table:

| Field | Type | Required | Notes |
|---|---|---|---|
| `account_id` | ref | yes | |
| `entitlement_key` | enum/string | yes | must match a known entitlement |
| `granted_value` | varies | yes | boolean, number, or tier depending on key |
| `reason_category` | enum | yes | constrained list |
| `reason_note` | text | optional | supplements the category |
| `ticket_ref` | string | yes | link to the deal/case/ticket |
| `granted_by` | staff ref | yes (system-set) | never client-editable |
| `granted_at` | timestamp | yes (system-set) | |
| `expires_at` | timestamp | yes* | *or a resolved-by condition |
| `status` | enum | yes | active / expired / revoked / superseded |

**2. The lifecycle**, as a short state diagram in your own product's terms — active, expired, revoked (someone ended it early), and superseded (a real plan change made it moot). Note, for each transition, whether it's human-triggered or job-triggered, and who gets notified.

```mermaid
stateDiagram-v2
    [*] --> active: staff grants (reason + expiry required)
    active --> expired: expiry job fires
    active --> revoked: staff ends it early
    active --> superseded: plan change absorbs it
    expired --> [*]
    revoked --> [*]
    superseded --> [*]
```
**Every override has exactly one way in and three distinct, logged ways out — none of them "it just sat there."**

Write one paragraph on which of the three exit paths your product's overrides most often *should* take, and one paragraph on which one they most often *actually* take today (if you have a real system in mind) or would drift toward if left unbuilt.

## Pitfalls

- **The flag with no expiry.** `is_beta_user = true` on the account row, set once, checked forever, expiring never. This is the default failure mode of any override system that doesn't force a date at creation time.
- **The override that isn't a record.** A boolean or numeric column bolted onto the accounts table instead of a separate table with its own audit trail. You lose the ability to ask "who granted this and why" the moment the value gets overwritten by the next override.
- **Free-text-only justification.** "per email w/ john" typed once, unsearchable, unqueryable, and useless six months later when nobody remembers who John is or what email.
- **Direct database writes bypassing the granted path.** An engineer with prod access "just fixes it real quick" for a customer. No reason, no expiry, no audit trail, and now the override system has a hole staff will route through whenever the UI is slower than a `psql` session.
- **Auto-revocation with no notification.** The expiry job runs, the feature vanishes from under the customer with zero warning, and support finds out only when the ticket comes in. Expiry should page or notify before or at the moment it fires, not leave it to the customer to discover.
- **Overrides that silently mask a real bug.** A billing bug caps a customer's usage incorrectly, support overrides the cap instead of routing the underlying bug to be fixed, and now there's a permanent workaround hiding a permanent defect. The override treats the symptom; nobody tracks that the root cause is still open.
- **No aggregate view.** Overrides exist only as scattered per-account state with no dashboard or query surface. This is the reconciliation-blindness failure: the organization cannot answer "what are we on the hook for right now" without a manual sweep.
- **Confusing override with impersonation or a support write-action.** An override changes what an account *is entitled to*, persistently, until resolved. It's a different animal from acting on a customer's behalf for one transaction (Lesson 4) or viewing as them (Lesson 7) — don't reuse the same audit shape uncritically; overrides need a *duration* and *resolution state* that one-off actions don't.

## Terms used

- **Entitlement** — what an account is allowed to have or do; normally derived from its plan/contract.
- **Override** — an explicit, recorded exception that supersedes the plan-derived entitlement for one account.
- **Drift** — the gap that opens between what a system's source-of-truth says should be true and what's actually true, growing unnoticed over time.
- **Reconciliation** — the periodic process of comparing granted state against intended/paid-for state and resolving mismatches.
- **Expiry job** — a scheduled process that finds overrides past their expiration and transitions their status, ideally with notification.
- **Blast radius** — how much damage or scope a single action or override can reach; a recurring frame across this ladder (see Lesson 10).
- **Supersede** — when a formal plan or contract change absorbs what an override was temporarily granting, making the override obsolete rather than expired or revoked.

## Going deeper

- Look at how commercial feature-flag platforms (LaunchDarkly-class tools) separate *targeting rules* (who gets what, with rollout percentages and expiry-adjacent scheduling) from the flag definition itself — it's a closely related but distinct problem (feature rollout vs. account-specific entitlement exception), and comparing the two data models sharpens what's specific to entitlements versus what's general to any per-account override.
- If your product has a billing system, walk through what happens when an override changes a value that finance also tracks (like seat count or plan tier) — trace whether an override can silently desynchronize what the customer is billed from what they're granted, and who would catch that.
- Read your own team's most recent postmortem or support escalation involving "why does this account have access to X" (most orgs have one) and map it against the lifecycle diagram above — which step was missing.

## Check yourself

<details><summary>Questions</summary>

1. Why is an override fundamentally different from a normal plan-derived entitlement, and why does that difference make it dangerous if left ungoverned?
2. Name the four fields an override record needs at minimum, and explain what failure mode each one prevents.
3. Why is a mandatory expiry date more important than a mandatory reason field, if you could only enforce one?
4. What's wrong with silently auto-revoking an override the moment it expires, with no notification?
5. How does an override differ from a support write-action (Lesson 4) or an impersonation session (Lesson 7) in terms of what its audit record needs to capture?

</details>

<details><summary>Answers</summary>

1. A plan-derived entitlement is computed from the system's own source of truth (the plan/contract), so it's self-consistent and self-explanatory — change the plan, everything downstream updates. An override breaks that derivation for one account on purpose, meaning the system can no longer explain from its own logic why that account has that access. If ungoverned, that gap between "what the account has" and "what the account should have per its plan" grows invisibly — that's drift, and it's discovered only by accident (an audit, a billing mismatch), often far too late to easily unwind.
2. Who granted it, why, when it expires, and what it grants/to whom. The "who" and "why" prevent unaccountable grants (nobody can explain the access later). The expiry prevents silent permanent drift (temporary becomes permanent by default, not by decision). The "what/to whom" as a structured record (not a loose flag) enables reconciliation — you can enumerate and query all active overrides instead of hand-searching account rows.
3. Reason is valuable for accountability, but a missing reason just means a mystery grant that at least someone will eventually notice and ask about. A missing expiry means the override never surfaces for review at all — it doesn't just lack an explanation, it structurally never gets revisited, which is how permanent, undocumented policy accumulates. Expiry is what forces the system to force a human decision point; reason just informs that decision when it happens.
4. It surprises the customer (and often support) at the worst possible moment — mid-use, with no warning — and it makes revocation as unaccountable as ungoverned granting was, just in the other direction. The fix isn't "never auto-expire," it's "auto-expire with notification to the granter/team before or as it happens," so a human can catch a case that actually needed renewal instead of quiet, unexplained breakage.
5. A write-action or impersonation session is a bounded, one-off event — it happens, it's logged, it ends, and the audit record just needs who/what/when/why for that single act. An override is ongoing state — it has a duration and a *current status* that needs to be queryable at any point in time ("is this still active right now"), plus an explicit resolution path (expired/revoked/superseded). The audit trail for an override has to support both "what happened at grant time" and "what is true right now, and until when" — a two-part record a one-off action doesn't need.

</details>

## TL;DR

- An override is a deliberate exception to plan-derived entitlements — not a bug fix, a real, trackable liability.
- Every override needs four non-negotiable fields: who granted it, why, when it expires, and exactly what it grants.
- Route all overrides through one creation path — never direct database edits, never a bare boolean bolted onto the account row.
- Expiry must be mandatory at creation and enforced by a real scheduled job — silent permanence is the default failure mode if you don't force a date.
- Auto-revocation on expiry should notify, not silently vanish the access out from under the customer.
- Resolve entitlements through one override-aware function everywhere in the codebase — never let some checks see overrides and others read the plan directly.
- Keep a live, queryable dashboard of all active overrides — this is your reconciliation surface, not an archaeology project.
- Periodically review long-lived overrides: each one is either an unformalized pricing decision or a bug hiding behind a workaround — both need to graduate out of "override" status.
- Overrides are a different audit shape from one-off support actions or impersonation: they carry ongoing status and a resolution path, not just a single event.
