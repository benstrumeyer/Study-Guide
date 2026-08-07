# Every Actor Has a Name
> Internal identity means every action traces to a specific authenticated human via SSO, never a shared admin login or team service account.

**Tier:** 2/10 - Every Actor Has a Name | **Lesson handle:** `every-actor-has-a-name`

## Intuition

Picture a support team's admin panel with one login: `admin` / `SupportTeam2024!`, taped to a monitor in a Slack pinned message, typed by whoever's shift it is. It works fine for two years. Then a refund gets issued that shouldn't have — $4,000 to an account the "customer" doesn't recognize as theirs. Everyone on the team was logged in that day. Nobody can say who clicked the button. The password gets rotated, a stern message goes out, and the incident report ends with "unable to determine root cause." That's not a security failure in the refund logic. It's a failure one layer down: the system never knew *who* was acting, so it can never answer the one question that matters after something goes wrong.

Every other control on the internal surface — audit trails, least privilege, safe impersonation, break-glass access — is built on top of one assumption: that the system can say, with certainty, which specific human did a thing. Shared logins, generic "admin" roles, and team service accounts used by people (not machines) all break that assumption at the foundation. This lesson is about making sure the foundation is actually there before you build anything on it.

## What's actually happening

"Every actor has a name" is a narrower claim than it sounds. It's not about naming conventions or UI labels — it's about the binding between a production action and a real, individually-authenticated human identity, established *before* the action happens and unforgeable *after* it happens.

Three things have to be true simultaneously:

1. **Individual authentication.** Each staff member logs in as themselves, through your organization's SSO (Okta, Google Workspace, Azure AD, whatever you run), not as a shared credential. SSO isn't chosen here for convenience — it's chosen because it's the one place your org already has a canonical mapping from "this session" to "this employee," tied to onboarding and offboarding processes that already exist for other reasons (payroll, badge access, laptop provisioning). Reusing that mapping means you don't invent a second, weaker identity system just for the admin panel.
2. **No shared identity ever touches the write path.** Not a shared login, not a generic `support-bot` API key used by five different humans, not a service account with a human sitting behind it clicking buttons. Service accounts are fine for machine-to-machine calls where the "actor" genuinely is a service. They are not fine as a way for a person to avoid having their own account.
3. **The binding is captured at the moment of action, not reconstructed later.** The system doesn't ask "whose shift was it" after the fact — it records the authenticated identity as a field on the action itself, at write time, before the action commits.

Get those three right and identity becomes a foundation the rest of the ladder can build on without re-deriving it. Get any one wrong and every downstream control inherits the gap: an audit trail that logs `admin` did something is not an audit trail, it's a diary entry with the pronoun missing. Least-privilege roles assigned to a shared login apply to everyone who has the password, which is to say they apply to no one in particular. Impersonation logging that can't say who initiated the impersonation can't be reviewed for consent or scope.

There's a second, quieter failure mode worth naming: SSO login without a durable per-action identity stamp. A team can proudly say "we use SSO for the admin panel" and still fail this rung, if the panel authenticates the session but the refund service, the user-lookup service, and the feature-flag service downstream of it don't propagate *who* initiated the call — they just see "an authenticated session did this" and log a service-account or system identity instead. SSO gets you *into* the building. Identity propagation is what makes sure your name is on the sign-in sheet at every door you walk through inside it.

```mermaid
sequenceDiagram
    participant Staff as Staff member
    participant SSO as SSO / IdP
    participant Panel as Admin panel
    participant Svc as Backend service (e.g. refund)
    participant Log as Audit record

    Staff->>SSO: Authenticate (individual credentials + MFA)
    SSO-->>Panel: Identity token (user id, name, groups)
    Staff->>Panel: Click "Issue refund"
    Panel->>Svc: Refund request + actor identity (propagated, not dropped)
    Svc->>Log: Write action, stamped with actor identity
    Svc-->>Panel: Result
```
**Identity has to survive the whole hop — from login, through the panel, into the backend service that actually writes the audit record.**

> **Common misconception:** "We require SSO to log into the admin panel, so we're covered." SSO at the login screen proves who opened the app. It says nothing about whether the refund service, the entitlement service, or the data-export job three systems downstream still know who's driving. If any hop in that chain collapses the actor back into a generic "internal-service" identity, you've lost the thread — and you won't find out until you need it and it isn't there.

## The workflow (copy this)

A practical checklist for auditing or designing internal-identity binding on an admin surface:

1. **Enumerate every write path in the admin panel.** Refunds, resets, flag toggles, data exports, impersonation starts — anything that changes state or reveals sensitive data.
2. **For each write path, trace the identity from login to the final write.** Does the token/session carry the individual's identity all the way to the service that performs the action, or does it get swapped for a generic service identity somewhere in the middle (a common pattern: the panel's backend calls internal APIs with its own service-to-service credential and drops the original user context)?
3. **Check for shared credentials anywhere in the chain.** Grep your secrets store and onboarding docs for generic admin logins, shared API keys used by more than one human, and "team" accounts. If you find one, ask: is this a machine calling this, or a person? If a person, it fails this rung regardless of how strong the password is.
4. **Verify MFA is enforced on the SSO login**, not optional. A named identity that's trivially phishable is a name attached to a weak lock.
5. **Confirm deprovisioning is wired to the same identity source.** When someone leaves or changes teams, does their admin-panel access die with their SSO account, or is there a second, parallel access list that has to be remembered separately? (This threads into least-privilege lifecycle, tier 6 — but the binding has to exist first for deprovisioning to even be meaningful.)
6. **Spot-check the audit log for a handful of past actions.** Can you name the human for each one, today, without asking anyone? If the answer requires checking a shift schedule or a Slack thread, the binding isn't real — it's inferred.
7. **For any service accounts that do call these APIs, confirm they're actually automated.** A "service account" whose credentials live in a password manager and get pasted into a terminal by rotating humans is a shared login wearing a disguise.

## Produce the artifact

Write a one-page **Actor Identity Map** for your internal admin surface. For each privileged action category (refunds, resets, impersonation, flag overrides, data export, etc.), fill a row:

| Action | Entry point (SSO-authenticated?) | Identity propagated to backend? | Any shared credential in the path? | Verified by |
|---|---|---|---|---|
| Issue refund | Yes — Okta SSO + MFA | Yes — user id passed as `actor_id` header, checked non-null by refund service | No | you, with a date |
| Password reset | Yes — Okta SSO | **No** — reset service only sees `internal-svc` API key | Yes — reset service credential shared by 3 backend jobs | you, with a date |

The point isn't the table's elegance — it's forcing yourself to trace each row past the login screen. Any row where the third column is "No" or the fourth column is "Yes" is a finding, not a footnote. If you're doing this for a real system, that finding list *is* the artifact that matters; the table is just how you surface it.

## Pitfalls

- **Mistaking SSO-at-login for identity-everywhere.** Covered above, but it's the single most common gap — the login is solid, the propagation through internal microservices is not.
- **"It's just for emergencies" shared accounts.** Break-glass access (tier 10) is a real, legitimate pattern, but it still needs to bind to an individual — typically via a checked-out, time-boxed credential tied to one person's SSO-verified request, not a static password three people know.
- **Service accounts as a laundering mechanism.** A service account is supposed to represent a non-human caller. If a human is the one actually deciding to make the call and just happens to be authenticating as the service, you've recreated the shared-login problem with better branding.
- **Treating this as a one-time setup.** New internal tools get built (a Retool app knocked together in an afternoon, a one-off script with god-mode DB access) that route around the identity binding you carefully built into the main panel. The rung has to be a standing requirement for *any* new internal write path, not a property of one app.
- **Assuming individual login implies individual accountability for reads, too.** Identity binding matters just as much for who *viewed* a customer's PII as for who *changed* something — tier 3 depends on this rung exactly as much as tier 4 does.
- **Conflating "identity" with "authorization."** Knowing who acted is a separate question from whether they were allowed to. This rung only buys you the "who" — least privilege (tier 6) is the "should they have been able to."

## Terms used

- **SSO (Single Sign-On):** Authentication where one identity provider verifies the user once and issues tokens trusted by multiple downstream applications, rather than each app managing its own username/password.
- **Identity provider (IdP):** The system of record for who an employee is (Okta, Azure AD, Google Workspace) — the canonical source SSO relies on.
- **Service account:** A non-human credential intended for machine-to-machine calls, not for a human to authenticate as.
- **Identity propagation:** Carrying the authenticated actor's identity through every downstream service call, so the service that finally performs an action still knows who initiated it.
- **Actor:** The specific authenticated human (or, for legitimate automation, the specific named machine identity) responsible for an action — the subject of the audit trail.
- **Break-glass access:** Emergency, time-boxed elevated access used outside normal workflows, still bound to an individual and heavily logged (see tier 10).

## Going deeper

- Look at how your own org's SSO tokens are structured (OIDC ID tokens, SAML assertions) and check whether the fields you'd need for an audit record (user id, email, name) are actually the ones your internal services log, versus a generic "authenticated" flag.
- Read up on how your IdP handles deprovisioning webhooks/events (e.g., SCIM) — the mechanism that's supposed to kill downstream access the moment someone's employment status changes is worth understanding concretely, since it's the enforcement arm of "every actor has a name" over time, not just at one point.
- If your organization uses an internal-tools platform (Retool, Forest Admin, Django Admin, a homegrown panel), specifically check its documentation for how it handles per-user identity versus a shared platform-level service credential when it calls your backend APIs — this is exactly the seam where propagation quietly breaks, and it's the concern that carries forward into tier 9 (build vs. buy).

## Check yourself

<details>
<summary>Q1: A support team logs into the admin panel through company SSO with MFA. But when the panel calls the internal refund API, it authenticates using a single API key that's been the same since the panel was built. Does this satisfy "every actor has a name"? Why or why not?</summary>

No. The login step is individually authenticated, but the identity doesn't propagate to the action that actually matters — the refund. The refund service only knows "the admin panel called me," not which staff member triggered it. If a refund is later disputed, there's no way to trace it to a person from that API alone (unless the panel itself logs the actor and that log is trustworthy and complete — but the binding at the service layer is still broken).
</details>

<details>
<summary>Q2: Why is a service account acceptable for machine-to-machine calls but not for a human support agent to use?</summary>

A service account represents a non-human, deterministic caller — a scheduled job, an integration, an automated pipeline — where "who acted" genuinely is the service itself and that's a meaningful, sufficient answer. When a human uses a service account, the true actor (a person making a judgment call) is hidden behind an identity that can't be individually traced, defeating the purpose of the binding: knowing which specific human is accountable for a specific decision.
</details>

<details>
<summary>Q3: Your org requires SSO login for the admin panel. Is that sufficient on its own to say you've satisfied this rung? What's missing if not?</summary>

Not sufficient on its own. SSO at login only proves who opened the session. You also need: (a) identity propagated through every backend service the panel calls, so the actual write is stamped with the individual, not a generic session or service identity; (b) no shared credentials anywhere downstream of that login; and (c) the identity captured at write time, not reconstructed later from shift schedules or memory.
</details>

<details>
<summary>Q4: Why does this rung come before the audit trail (tier 5) and least privilege (tier 6) in the ladder, rather than after?</summary>

Both of those rungs depend on being able to name the actor. An audit trail without a reliable actor identity is just an activity log with an unreliable "who" column — you can build a beautiful append-only ledger and it still won't answer the question that matters if the identity feeding it was never trustworthy. Least privilege assigns permissions to individuals or well-scoped roles; if the "individual" is actually a shared login used by a whole team, the permission boundary is fictional. This rung is the foundation those controls sit on.
</details>

## TL;DR

- Every privileged action on an internal surface must trace to one specific, individually-authenticated human — never a shared login, generic "admin" account, or a service account used by a person.
- Individual authentication happens via your org's SSO/IdP, reusing the identity mapping that already governs onboarding/offboarding, rather than inventing a second weaker system.
- SSO at the login screen is necessary but not sufficient — identity has to *propagate* through every downstream service call to the point where the write actually happens.
- The binding is captured at the moment of the action (a field on the write itself), not reconstructed afterward from memory, shift schedules, or Slack threads.
- Service accounts are for machines; a human authenticating as one to avoid individual accountability defeats the point.
- Break-glass and emergency access still need to bind to an individual — "emergency" doesn't excuse anonymity, it usually demands tighter logging.
- This rung is the foundation everything else on the ladder depends on: the audit trail, least privilege, and safe impersonation all assume a reliable actor identity already exists.
- New internal tools (Retool apps, one-off scripts, quick admin panels) route around this binding constantly — treat it as a standing requirement, not a one-time setup.
- A useful self-test: pick five past admin actions and confirm you can name the human behind each one without asking anyone or checking a schedule.
