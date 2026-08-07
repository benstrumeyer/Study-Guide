# Least Privilege for Staff
> Internal RBAC scoped to the minimum each job needs, sensitive actions gated, and access provisioned, deprovisioned on exit, and periodically reviewed.

**Tier:** 6/10 - Least Privilege for Staff | **Lesson handle:** `least-privilege-for-staff`

## Intuition

Picture a support agent's laptop the day after they're hired, and again the day after they resign. On day one, they need to look up a customer's order status and maybe issue a small refund. That's it. But the fastest way to unblock a new hire is to hand them "the same role as everyone else on the team" — and the fastest way that role gets defined is by copying whoever already has the most access, because nobody wants to be the reason a teammate got stuck mid-ticket. Roles accrete permissions and almost never shed them. Two years later that same support agent — now also covering billing escalations because they were helpful once — can browse raw PII, override entitlements, and issue refunds of any size, none of which they've touched in months.

On day one-thousand, when they resign, the offboarding checklist disables their SSO login and calls it done. Except their API token from a personal project three years ago never got rotated. Or a "temporary" elevated role granted for a single incident last winter was never revoked, because revoking access is nobody's job in particular — it's everybody's job, which means it's nobody's.

This is the gap least privilege exists to close: permissions should mirror the job, not the org chart or the accumulated history of favors and incidents. And "the job" changes — so provisioning isn't a one-time grant, it's a lifecycle with a beginning, a middle where access is periodically checked against reality, and an end that actually arrives when the job does.

The other lessons in this guide teach you how to build the safe primitives — masked reads, audited writes, impersonation with a banner, an append-only ledger. Least privilege is the layer that decides *who gets to reach those primitives at all*, and how much of each. Get this wrong and every other control becomes theater: an audit trail is a great way to find out, after the fact, that someone who shouldn't have had access used it.

## What's actually happening

Least privilege for staff is not "give everyone the smallest role that lets them do their job on day one." It's an ongoing system with four moving parts:

**1. Roles scoped to job function, not to trust.** The instinct in a small company is to sort staff into a hierarchy of trust — junior support, senior support, admin — and give each tier a superset of the tier below. That model breaks down fast because trust and job function aren't the same axis. A senior support agent doesn't necessarily need entitlement-override power; a billing specialist doesn't necessarily need to impersonate users. The right model is role-based access control (RBAC) built around *tasks*: `support.read_orders`, `support.issue_refund_under_100`, `billing.override_entitlement`, `eng.impersonate_with_consent`. Roles are bundles of these scoped permissions assigned to a job function, not a rung on a trust ladder.

**2. Sensitive actions get an extra gate, independent of role membership.** Some actions are dangerous enough that "you have the role" isn't sufficient authorization by itself. A refund under $50 might be a single click for anyone with `support.issue_refund`. A refund over $5,000, or any entitlement override, or impersonating a user in a regulated flow, should require a second factor: a second approver, a step-up authentication prompt, or a mandatory reason field routed to a reviewer. This is the same instinct as `sensitive actions gated` in the guide brief — least privilege isn't just about *who* has a role, it's about *what inside that role* still needs friction.

**3. Provisioning and deprovisioning are lifecycle events, not one-time setup.** Access should be granted as part of a defined process tied to a defined trigger (new hire, role change, incident response) — not by a manager pinging an engineer in Slack to "just add them to the admin group." And it should be revoked by an equally defined process tied to an equally defined trigger (role change, team change, termination) — ideally automatically, wired to the same HR system that reports someone left. The dangerous failure mode isn't the getting-in; it's the never-quite-getting-out. Access that outlives its justification is the single most common way blast radius grows silently.

**4. Periodic review catches what the lifecycle misses.** Even a perfect provisioning process accumulates drift: roles that made sense for a project that ended, permissions granted for an incident that got resolved, staff who moved teams internally and kept their old access "just in case." Access reviews — a recurring, owned process where someone actually looks at who has what and asks "does this still make sense?" — are the backstop. Without them, the org's actual access map diverges from its intended one, quietly, forever.

The failure mode that ties all four together is what security people call **privilege creep**: the gap between what a role can technically do and what the job actually requires, widening over time because granting is easy and revoking is hard. Least privilege isn't a state you reach once. It's a discipline you maintain against entropy that never stops pushing the other way.

```mermaid
flowchart TD
    A[Staff member requests<br/>or is assigned a role] --> B{Does the role's<br/>scope match the<br/>job function?}
    B -->|No, too broad| C[Reject / scope down<br/>to specific permissions]
    B -->|Yes| D[Grant role]
    D --> E{Does this specific<br/>action exceed the<br/>sensitive-action threshold?}
    E -->|Yes: large refund,<br/>override, impersonation| F[Require second gate:<br/>approver, step-up auth,<br/>mandatory reason]
    E -->|No: routine action| G[Proceed, logged to<br/>audit trail]
    F --> G
    D --> H[Periodic access review]
    H --> I{Still justified?}
    I -->|No| J[Revoke]
    I -->|Yes| H
    K[Staff member leaves<br/>or changes role] --> J
```
**Every grant is scoped to a job function, every sensitive action gets a second gate regardless of role, and every grant is revisited — either by a trigger event or by a recurring review — until it's revoked.**

> **Common misconception:** "We use SSO and everyone logs in with their own account, so we already have least privilege." Individual authenticated identity (rung 2 of this ladder) tells you *who* did something. It says nothing about *what they were allowed to do*. You can have perfect per-user attribution and still hand every single user the same god-mode role — which is exactly the setup where the audit trail becomes a very well-documented record of a disaster, rather than a control that prevented one.

## The workflow (copy this)

A practical sequence for standing up or auditing least-privilege access for an internal tool:

1. **Inventory the actions, not the people.** List every sensitive action the tool exposes: read customer PII, issue refund, reset password, override entitlement, impersonate user, delete record, modify billing. Don't start from "who are our staff and what should they get" — start from the action surface. This becomes your permission catalog.

2. **Group actions into roles by job function.** For each distinct job (support tier 1, support tier 2, billing, trust & safety, engineering on-call), write down the *minimum* set of actions that job needs to function day-to-day. Resist the urge to round up "to be safe" — rounding up is how creep starts. If a role needs an action rarely, that's a signal for just-in-time elevation (see rung 10), not a standing grant.

3. **Mark the sensitive-action thresholds.** For each action, decide: does this need a second gate regardless of who holds it? Dollar thresholds on refunds, any entitlement override, any impersonation of a real (non-test) account, any bulk operation — these get an approval step, a step-up auth challenge, or a mandatory reviewed reason, layered on top of role membership.

4. **Wire provisioning to a real trigger.** Access grants should be requested and approved through a system tied to HR/IT onboarding — a ticket, a form, an identity-provider group assignment — never an ad hoc DM to whoever has admin. Each grant should record who approved it and why, and ideally an expiry or a review date, especially for anything temporary (incident response, project-scoped access).

5. **Wire deprovisioning to the same trigger, in reverse.** Termination, role change, and team change should automatically kick off revocation — ideally the SSO/identity provider deactivating the account cascades to every downstream tool rather than each tool needing its own manual cleanup. If your admin tool's access isn't derived from the same identity provider as everything else, that's the crack this falls through.

6. **Schedule recurring access reviews.** Quarterly is a common cadence for anything touching customer data; pick something your org will actually sustain rather than something that sounds thorough on paper. A review means a human with authority looks at the current role assignments and either re-affirms or revokes each one — not a rubber stamp, an actual check against "does this person's current job need this."

7. **Log every grant, revocation, and review outcome to the audit trail** (rung 5) so the access-control history is itself inspectable — who approved this role for whom, when, and whether the last review confirmed or flagged it.

## Produce the artifact

Build a **role-to-permission matrix** for a fictional internal admin tool, one page, structured like this:

| Role | Permissions granted | Sensitive-action gate required? | Provisioned by | Reviewed how often |
|---|---|---|---|---|
| Support Tier 1 | read_customer_masked, issue_refund_under_50 | No (under threshold) | Manager request → IT ticket | Quarterly |
| Support Tier 2 | read_customer_masked, issue_refund_under_500, reset_password | Yes for refunds over $200 (peer approval) | Manager request → IT ticket | Quarterly |
| Billing Specialist | read_customer_masked, override_entitlement, issue_refund_unlimited | Yes, all overrides + refunds over $500 (finance approval) | Director request → IT ticket, expiry 12mo | Monthly |
| Eng On-Call | impersonate_with_consent (24h window), read_customer_unmasked (time-boxed) | Yes, always (consent + banner + auto-expiry) | PagerDuty on-call rotation, auto-granted/revoked | Every rotation |
| Trust & Safety | read_customer_unmasked, suspend_account | Yes, suspension requires second approver | Director request → IT ticket | Monthly |

For each row, write one sentence justifying *why that role doesn't have more* — the muscle this lesson is building is saying no to the next permission, not cataloging the ones you already granted. Then add a short "offboarding trigger" note: what system event revokes this role automatically, and what happens if that system is down (manual fallback, and who owns it).

## Pitfalls

- **Copy-the-teammate provisioning.** New hire gets whatever role their onboarding buddy has, instead of a role derived from their actual job. This is how one person's accumulated exceptions become the new baseline for everyone who joins after them.
- **Permanent "temporary" access.** An incident needs someone to have elevated access for a day; the elevation has no expiry, so it just... stays. Six months later nobody remembers it was supposed to be temporary. Any elevation without an automatic expiry is a promise nobody keeps.
- **Role sprawl that defeats the purpose.** Overcorrecting into one role per employee ("Alice's role," "Bob's role") makes review impossible because there's no small, stable set of roles to reason about. The goal is a *small number of roles mapped to job functions*, not per-person snowflakes.
- **Deprovisioning that depends on someone remembering.** If offboarding access revocation is a checklist item a human has to remember to do, it will eventually be missed. It needs to be a system trigger, not a task.
- **Sensitive-action gates that live in the UI only.** If the "requires approval" step is a client-side dialog and the backend API will happily execute the action without it, the gate isn't real — it's decoration. The check has to be server-side and enforced regardless of how the request arrives.
- **Reviews that are a formality.** A quarterly access review where someone clicks "approve all" without actually reading the list isn't a control, it's a compliance artifact. If reviews consistently produce zero revocations, that's itself a signal the review isn't working, not that access is perfectly clean.
- **Confusing "has an account" with "has the right access."** SSO gives you strong identity (rung 2). It says nothing about scope. Don't let a strong identity system lull you into skipping the permission-scoping work — they solve different problems.
- **No distinction between routine and sensitive within a role.** A role that bundles "look up an order" and "issue an unlimited refund" under one grant means the low-risk action and the high-risk action get the same scrutiny — usually none, because the low-risk action is what people request the role for.

## Terms used

- **RBAC (Role-Based Access Control):** An access model where permissions are assigned to roles, and roles are assigned to users, rather than granting permissions to users directly. Makes access reviewable at the role level instead of the individual level.
- **Least privilege:** The principle that any actor (staff, service, process) should hold the minimum permissions necessary to perform its function, and no more.
- **Privilege creep:** The gradual, usually unnoticed accumulation of permissions beyond what a role currently requires, caused by easy granting and hard revoking.
- **Sensitive action / step-up gate:** An additional authorization check (second approver, re-authentication, mandatory reason) applied to a specific high-risk action, independent of whether the actor's role would otherwise permit it.
- **Provisioning:** The process of granting an actor access — creating the account, role, or permission grant — typically triggered by a defined event (hire, role change, project start).
- **Deprovisioning:** The process of revoking access, typically triggered by a defined event (termination, role change, project end); the counterpart to provisioning and the step most often neglected.
- **Access review:** A recurring, owned process of examining current role and permission assignments and confirming or revoking each one against present-day job need.
- **Just-in-time (JIT) elevation:** Granting elevated access only for the duration it's needed, with automatic expiry, rather than as a standing grant (covered fully in rung 10).
- **Blast radius:** The scope of damage a single compromised account, bug, or bad action could cause, given the access it holds — the practical quantity least privilege is trying to minimize.

## Going deeper

- Search for how identity providers (Okta, Azure AD/Entra, Google Workspace) model **groups vs. roles** and how downstream apps consume group membership via SCIM provisioning — this is the mechanism that makes "deprovisioning cascades automatically" achievable rather than aspirational.
- Look into **access review / user access certification** tooling (the category includes products built specifically for SOC 2 / ISO 27001 audit evidence) to see what a non-rubber-stamp review process looks like in practice, including how reviewers are shown "why does this person have this" context rather than a bare list.
- Read about the **principle of least privilege** in its original security-engineering context (it predates SaaS admin panels by decades — it's foundational to how Unix file permissions and mainframe access control were designed) to see that this is a general security principle being applied to one specific surface, not something invented for admin tools.
- Compare **RBAC vs. ABAC (attribute-based access control)**: RBAC assigns permissions via named roles; ABAC evaluates permissions dynamically from attributes (department, data sensitivity, time of day). Most internal tools use RBAC because it's reviewable by a human, but it's worth knowing ABAC exists for cases where role explosion becomes unmanageable.

## Check yourself

1. Why is "everyone logs in with their own SSO account, so we have least privilege" a false conclusion? What does individual identity actually give you, and what does it not give you?
2. A support role has grown, over two years, to include an entitlement-override permission that's used maybe twice a year. What's the recommended alternative to leaving it as a standing grant?
3. Name two distinct failure points in deprovisioning: one about *when* revocation happens, and one about *how completely* it happens.
4. Why is a client-side "this action requires manager approval" dialog not actually a sensitive-action gate?
5. What's the difference between provisioning being "tied to a trigger" versus provisioning being "a checklist item"? Why does that difference matter in practice?

<details><summary>Answers</summary>

1. SSO / individual authenticated identity answers *who did this action* — it's the attribution layer. It says nothing about *what that person is authorized to do*. You can have flawless per-user identity and still give every authenticated user the same unrestricted role; the audit trail would then just accurately record who caused the incident, not prevent it.
2. Convert it to just-in-time elevation: the permission is granted only when actively needed, expires automatically, and is logged each time it's used — rather than sitting as a standing part of the role where it contributes to blast radius 363 days a year for no benefit.
3. (a) *Timing* — deprovisioning that depends on a human remembering to do it, rather than firing automatically off an HR/identity-provider event, will eventually be late or missed. (b) *Completeness* — even when the primary SSO account is disabled, secondary access (API tokens, direct database credentials, access granted outside the identity provider) may not be covered, leaving lingering access after the "offboarding" checkbox is checked.
4. Because the actual enforcement point is the backend/API layer that executes the action. If the approval requirement only exists as a UI dialog, any request that bypasses the UI (a script, a direct API call, a different client) can perform the sensitive action with no gate at all. The check has to be enforced server-side to be real.
5. A trigger-based process is wired directly to an event that's guaranteed to fire (new-hire record created in HR system, termination processed) so the access change happens as a side effect of something that's already tracked and owned. A checklist item depends on a human remembering to do an extra step, which — across enough hires, role changes, and departures — statistically will eventually be skipped. The difference matters because the failure mode of a missed checklist item is exactly the failure mode least privilege exists to prevent: access that outlives its justification.

</details>

## TL;DR

- Least privilege means roles scoped to job function, not to trust level or tenure — build them from the action surface up, not from copying a colleague's access.
- Sensitive actions (large refunds, entitlement overrides, impersonation) need a gate independent of role membership — approval, step-up auth, or mandatory reviewed reason — enforced server-side, not just in the UI.
- Provisioning and deprovisioning are lifecycle events tied to real triggers (hire, role change, termination), not ad hoc grants or checklist items a human might forget.
- Periodic access reviews are the backstop against privilege creep — the slow, near-invisible accumulation of permissions beyond current need.
- Individual SSO identity (rung 2) and least privilege (rung 6) solve different problems: one answers *who did it*, the other answers *what they were allowed to do*. You need both.
- Every grant, revocation, and review outcome should land in the audit trail (rung 5) so the access-control system is itself inspectable.
- The discipline isn't a one-time setup — it's a constant fight against entropy that always pushes toward more access, held longer, by more people.
