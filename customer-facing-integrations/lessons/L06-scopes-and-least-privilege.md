# Scopes & Least Privilege
> An OAuth token that can do anything is a bug wearing a feature's clothes.

**Tier:** 6/10 - Scopes & Least Privilege | **Lesson handle:** `scopes-and-least-privilege`

## Intuition

You handed a valet your car key. Not your house key, not your office badge, not the key to the safe deposit box — your *car* key, and only because you're standing right there watching them park it. If the valet company got breached tomorrow and every key they'd ever collected leaked, you'd want to know: could a stranger now get into your house? If the answer is no, it's because the key you gave out only opened one door.

That's what a scope is. When you built the OAuth app model in the last lesson, you gave third-party apps a way to act on a user's behalf — but "act on a user's behalf" is dangerously vague until you say *which* behalf, for *what*. A scope is the sentence that finishes that thought: `read:contacts`, `write:invoices`, `read:orders`. It's the difference between "this app can act as you" and "this app can read your calendar and nothing else, and the user watched us say so in plain English before they clicked Allow."

Least privilege is the discipline behind the mechanism: default to granting the smallest set of permissions that lets the integration do its job, and make it structurally awkward for an integrator to ask for more than they need. Not because you don't trust developers — because you don't trust *breaches*, and you can't un-leak a token. If a token only ever had `read:orders`, a compromised integration is a bad afternoon. If it had full account access because nobody bothered to scope it, a compromised integration is a breach notification email to every one of your users.

## What's actually happening

Every API call made with an OAuth access token carries two layers of authorization that have to both say yes:

1. **What the user could theoretically permit** — their own role, plan tier, or account permissions inside your product.
2. **What the user actually did permit for this specific app** — the scopes attached to the token, decided at consent time.

The token's authority is the *intersection* of those two, never the union. A user who is themselves an admin with full account access can still install an integration and grant it only `read:orders` — the app then gets read-only order access even though the user who authorized it could see everything. Scopes are a ceiling the user places on the app, not a grant of the user's own ceiling.

This means your authorization check at request time isn't just "is this token valid" — it's "is this token valid, AND does it carry the scope this specific endpoint requires, AND does the user who granted it still have the underlying permission themselves." That third check matters more than people expect: if a user's role gets downgraded after they authorized an app, the app's token shouldn't suddenly retain access the user no longer has. Scopes are necessary but not sufficient; the user's live permissions are still the outer bound.

Where teams get this wrong is treating scopes as a checkbox UI feature bolted onto login, rather than as the actual authorization model enforced on every single endpoint. If your API has fifty endpoints and your scope check only covers ten of them, the other forty are running on ambient trust — "well, they got a valid token, so..." — and that's the same unscoped-blast-radius problem you were trying to solve, just hidden one layer down.

```mermaid
flowchart TD
    A[Request arrives with access token] --> B{Token valid and not expired?}
    B -- No --> R1[401 Unauthorized]
    B -- Yes --> C{Does token's scope set include<br/>the scope this endpoint requires?}
    C -- No --> R2[403 insufficient_scope]
    C -- Yes --> D{Does the authorizing user still<br/>hold this permission themselves?}
    D -- No --> R3[403 - grant no longer valid]
    D -- Yes --> E[Request proceeds]
```
**Caption: a scope check is three gates, not one — token validity, granted scope, and the user's own live permission all have to pass.**

## The workflow (copy this)

Designing a scope system for a new API surface, in order:

1. **Inventory your endpoints by data sensitivity and action type**, not by feature name. Group them into read vs. write, and within that, by resource family (contacts, orders, billing, admin settings). This inventory is the raw material for scope names — don't design scopes before you've listed what they'll gate.

2. **Name scopes as `verb:resource`**, and keep the resource granularity coarse enough to be memorable but fine enough to matter. `read:orders` and `write:orders` beat a single `orders` scope (which conflates read and write) and beat `read:orders:line-items:pricing` (which no integrator will ever request correctly). If you're unsure how fine to go, go coarser — you can always split a scope later; merging two scopes that integrators already depend on separately is a breaking change.

3. **Separate genuinely dangerous actions into their own scopes**, even if that means a scope with exactly one endpoint behind it. Deleting a customer, issuing a refund, changing billing plan, exporting all data — these deserve `delete:customers` or `admin:billing` on their own, never folded into a general `write:*` scope, because you want the consent screen to say the scary sentence out loud.

4. **Write the user-facing scope description before you ship the scope**, not after. If you can't describe `write:orders` in one sentence a non-technical user will understand ("Create and update orders on your behalf"), the scope boundary is probably wrong. This description is what appears on the consent screen — it's the actual security control users interact with, so it needs to survive being read in three seconds by someone who wants to get back to what they were doing.

5. **Enforce every scope at the endpoint, not just at the UI.** Middleware that checks `token.scopes.includes(requiredScope)` before the handler runs, on every route, with no route exempted by default. New endpoints should require an explicit scope declaration to even compile/register — missing scope declarations should fail loud, not fail open.

6. **Design for incremental authorization from day one.** Don't force an app to request every scope it might ever need at initial install. Let it request a minimal set up front, then ask for additional scopes later, in context, when the user is about to use a feature that needs them (see the pitfalls section — this one is easy to bolt on badly).

7. **Version your scope list the way you version your API.** Adding a new scope is safe. Renaming or removing one that integrators hold is a breaking change to their tokens — treat it with the same deprecation lifecycle rigor as an endpoint removal (that's rung 10's territory, but the seam starts here).

## Produce the artifact

Write the actual scope table you'd ship in your docs. Not a placeholder — the real list for a plausible API surface, since this is the artifact integrators will read before they write a line of code.

```markdown
## Available scopes

| Scope              | Grants                                          | Sensitivity |
|---------------------|--------------------------------------------------|-------------|
| `read:profile`      | Read the authorizing user's name and email       | Low         |
| `read:contacts`      | List and read contact records                    | Low         |
| `write:contacts`     | Create, update, and delete contact records        | Medium      |
| `read:orders`        | List and read order records, excluding payment details | Medium |
| `write:orders`       | Create and update orders                          | Medium      |
| `read:invoices`      | Read invoice records and PDFs                     | Medium      |
| `write:invoices`     | Issue and void invoices                           | High        |
| `delete:customers`   | Permanently delete a customer record and their data | High     |
| `admin:billing`      | Change the account's subscription plan and payment method | High |

Scopes are requested at authorization time and shown to the user as plain-language
descriptions, not raw scope strings. An app that only needs `read:contacts` must not
request `write:contacts` "just in case" — over-broad requests are the single biggest
reason users abandon consent screens.
```

Then write the incremental-authorization sequence for a concrete case: an app that starts with read-only contact sync and later wants to add invoice creation.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Third-party App
    participant Auth as Your Authorization Server
    participant API as Your API

    Note over U,App: Initial install
    App->>Auth: Authorize request, scope=read:contacts
    Auth->>U: Consent screen - "Read your contacts"
    U->>Auth: Approve
    Auth->>App: Token A (scope: read:contacts)
    App->>API: GET /contacts (Token A)
    API->>App: 200 OK

    Note over U,App: Weeks later, user turns on invoicing feature
    App->>Auth: Authorize request, scope=read:contacts write:invoices
    Auth->>U: Consent screen - "Also: create and void invoices"
    U->>Auth: Approve additional scope
    Auth->>App: Token B (scope: read:contacts write:invoices)
    App->>API: POST /invoices (Token B)
    API->>App: 201 Created
```
**Caption: incremental authorization means the consent screen only ever asks for what the user is about to use, when they're about to use it.**

## Pitfalls

- **The "just give it admin scope" shortcut.** Under deadline pressure, someone adds a new endpoint and gates it behind an existing broad scope instead of minting the right narrow one, because minting a new scope means updating docs, the consent UI, and the token-issuance code. This is how a `write:orders` scope quietly starts also granting refund issuance. Every new endpoint needs its own scope decision, not an inherited one.

- **Confusing scopes with roles.** A scope is what an *app* can do; a role is what a *user* can do. Trying to reuse your internal RBAC role names as OAuth scopes usually produces scopes too coarse for third parties (`editor`, `admin`) and too tied to your internal product structure to survive a redesign. Build the scope taxonomy separately, even if it starts by mirroring roles loosely.

- **Re-requesting all scopes on every re-auth.** If a token expires or a refresh fails and your flow forces the user back through the *entire* original scope list instead of just refreshing the grant they already approved, you're needlessly re-exposing the user to a full consent screen — and training them to click "Approve" without reading it, which erodes the value of consent screens for every app on your platform, not just this one.

- **Incremental authorization that isn't actually incremental.** Some platforms implement "incremental" auth by silently escalating a token's scope server-side when the app hits a 403, without a fresh, visible consent step. That's not incremental authorization — that's a scope bypass with extra steps. The user has to see and approve the new scope, every time, full stop.

- **No scope in the audit log.** When something goes wrong with an integration, "which scope authorized this write" is the first question a support engineer or a user asks. If your access logs record the token ID but not the scopes it carried at time of use, you can't answer "did this app do something it wasn't supposed to be able to do" — which is exactly the question least privilege exists to make answerable.

> **Common misconception:** "We'll add scopes later once we see which integrations need fine-grained access." Scopes are far easier to *split* than to *retrofit*. If you ship with one giant `full_access` scope and integrators build against it, narrowing access later means either breaking every existing integration's token or leaving the door open forever for backward compatibility. Ship at least a read/write split from day one, even if you think you'll never need more.

## Terms used

- **Scope** — a named permission string attached to an OAuth token that limits which API actions it can perform, independent of the underlying user's own permissions.
- **Least privilege** — the design principle of granting the minimum access necessary to perform a task, and no more, by default.
- **Consent screen** — the user-facing prompt, shown during the OAuth authorization code flow, that lists the scopes being requested in plain language and asks the user to approve or deny.
- **Incremental authorization** — requesting additional scopes after initial install, in context, only when the user is about to use a feature that needs them, rather than front-loading every possible scope at first consent.
- **Scope check / enforcement** — the server-side logic, ideally centralized in middleware, that verifies a request's token carries a required scope before the handler executes.
- **Blast radius** — the total set of actions and data a single leaked or compromised credential can reach; the quantity least privilege is designed to shrink.

## Going deeper

- The OAuth 2.0 core specification (RFC 6749) defines scope as a space-delimited, case-sensitive string list negotiated between client and authorization server — it deliberately leaves scope *naming* and *granularity* entirely up to the API provider, which is why the design work in this lesson is yours to do, not something a spec hands you.
- OAuth 2.0's incremental authorization pattern (used by large platform providers like Google's identity APIs) is the reference model for the "ask again, in context, when needed" flow — look at how a major provider structures its scope catalog and consent copy for a sense of the granularity that scales to thousands of third-party integrators.
- Once you're issuing scoped tokens, the natural next question is what happens when an integrator legitimately needs *more* access than any single scope grants for a batch job — that's where scope bundling or app-level "scope sets" tied to a plan tier start to matter, and it connects directly to rung 7's per-app quotas.

## Check yourself

**Q1.** A user with full admin access in your product authorizes a third-party app and grants it only `read:contacts`. Can that app's token ever be used to delete a customer record?

<details><summary>Answer</summary>
No. The token's authority is the intersection of what the user could permit and what they actually granted at consent time — not the user's own ceiling. Even though the user could delete customers themselves, the token only carries `read:contacts`, so any endpoint requiring `delete:customers` (or any write scope at all) must reject it with a 403, regardless of the user's underlying role.
</details>

**Q2.** Why is folding a dangerous action like refund issuance into an existing broad scope (say, `write:orders`) a worse mistake than it looks?

<details><summary>Answer</summary>
Because the consent screen for `write:orders` never mentions refunds, so users approve refund-issuance capability without ever seeing that sentence — and a leaked token for what looks like a routine order-sync integration now carries the ability to move money. The fix is giving genuinely dangerous actions their own named scope even when only one endpoint sits behind it.
</details>

**Q3.** What's wrong with a platform that silently upgrades a token's scope server-side the moment an app's request hits a 403, instead of sending the user back through consent?

<details><summary>Answer</summary>
That's a scope bypass, not incremental authorization. The entire value of scopes comes from the user seeing and approving each grant of new capability. Auto-escalating access without a visible consent step means the app effectively decides its own permissions, which defeats the point of asking in the first place.
</details>

**Q4.** Your access logs record which token made a request but not which scopes that token carried at the time. Why does this matter during an incident?

<details><summary>Answer</summary>
Without the scope recorded per request, you can't answer "was this action within the app's authorized boundary or outside it" after the fact — which is the exact question an audit needs answered when investigating whether an integration behaved correctly or was compromised/misused.
</details>

**Q5.** Why is it safer to launch a new API with even a coarse read/write scope split than with one single `full_access` scope, even if you're confident you won't need fine-grained scopes soon?

<details><summary>Answer</summary>
Splitting a scope later than you should is easy; narrowing an existing single scope that live integrations already depend on is a breaking change — you either break every existing token or leave the old broad grant permanently available for backward compatibility, defeating the narrowing. Starting with at least a minimal split costs little and preserves your ability to add finer scopes later without breaking anyone.
</details>

## TL;DR

- A scope is what an *app* can do with a token; it's always the intersection of the user's own permissions and what they granted at consent — never a grant of the user's full access.
- Name scopes `verb:resource`, coarse enough to be memorable, fine enough that dangerous actions (delete, refund, billing changes) get their own scope rather than riding along in a broad one.
- Write the plain-language consent-screen description for a scope before shipping it — if you can't explain it in one sentence, the boundary is probably wrong.
- Enforce scopes centrally at every endpoint via middleware; a scope system with unscoped endpoints is ambient trust wearing a security label.
- Support incremental authorization: request minimal scopes at install, ask for more in context later — visibly, through a real consent step, never a silent server-side escalation.
- Scopes are far easier to split later than to retrofit — launch with at least a read/write split even if you don't yet need fine granularity.
- Log the scopes a token carried per request; without that, incident response can't tell authorized action from overreach.
- Removing or renaming a scope integrators already hold is a breaking change — govern it like an API version deprecation.
