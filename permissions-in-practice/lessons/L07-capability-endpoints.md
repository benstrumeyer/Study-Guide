# Capability Endpoints
> Serve the client the server's own permission answers so the frontend renders from them instead of re-deriving the rules.

**Tier:** 7/10 - Capability Endpoints | **Lesson handle:** `capability-endpoints`

## Intuition

Picture a hotel front desk instead of a keycard. Every time you want to know if you can enter the pool area, the gym, or the executive lounge, you could carry around a printed copy of the hotel's access rules and reason through them yourself ("I'm a Gold member, it's before 10pm, the gym allows Gold after 6am..."). That's what most frontends do: they pull the user's role and a few flags out of a JWT or a `/me` endpoint, then run a parallel copy of the permission logic in JavaScript to decide whether to show the "Delete" button.

The keycard approach is different. You walk up to a door, tap the card, and the door itself tells you yes or no — encoded right there, already evaluated, by the same system that will also stop you at the door for real. You never reasoned about the rule. You just asked "can I?" and got an answer you could trust enough to act on.

A capability endpoint is the keycard. Instead of shipping the *rules* to the client and asking it to compute permissions, the server computes the permissions itself — using the exact same policy function that will enforce them later — and ships the client the *answers*: `canEdit: true`, `canDelete: false`, `canInvite: true`. The UI's job shrinks to reading booleans and rendering accordingly. It never re-implements "what does 'owner' mean" or "is this invoice locked once it's paid." It just asks, and trusts what it's told, because the thing telling it is the thing that will also say yes or no when the real request comes in.

This lesson is entirely about that handoff — how you shape it, what goes wrong when you skip it, and why it's the piece that finally lets the UI and the server stop being two separate brains guessing at the same answer.

## What's actually happening

By this point in the ladder you already have the load-bearing piece: a single server-side policy function (Lesson 3) that both your query-layer filtering (Lesson 4) and your route-level enforcement consult before doing anything. That policy function takes a subject, a resource, and an action, and returns allow or deny, composed from role, org, and resource scopes (Lesson 6).

The problem this lesson solves is narrower but extremely common: **the UI still needs to know things before it makes a request.** Should the "Delete" button even render? Should the "Invite teammate" menu item be greyed out? Should the invoice's amount field be editable, or read-only because it's already been paid? None of that can wait for a failed request to come back with a 403 — that's a broken user experience, not a security control. The UI needs *foreknowledge*, and until now, the only way teams have known how to give it that foreknowledge is to teach it the rules.

Teaching the UI the rules is the mistake. The moment permission logic exists in two places — a policy function on the server and an `if (user.role === 'admin' || (user.role === 'editor' && doc.ownerId === user.id))` scattered through React components — you have recreated the Two-Place Problem (Lesson 1) one layer up. The server and the UI can drift, and they *will* drift, because someone will add a new role, or a new resource state, or a new org-level override, and update it in one place and forget the other.

The fix is structural, not disciplinary. You don't solve drift by writing better comments or code review checklists that say "remember to update both places." You solve it by making it *impossible* for the second place to exist: the UI is not allowed to have permission logic. Its only legal move is to call an endpoint that runs the real policy function against the real subject and the real resource, and read off the result.

There are two shapes this takes in practice, and most real systems use both:

**1. Per-resource capabilities, attached to the resource payload.** When the server returns an invoice, a document, or a project, it doesn't just return the data — it returns a `permissions` (or `capabilities`, or `_actions`) object alongside it, computed by calling the policy function once per relevant action for that specific resource and the current subject.

```json
GET /api/invoices/482

{
  "id": 482,
  "amount": 1200,
  "status": "paid",
  "orgId": "org_9",
  "capabilities": {
    "canView": true,
    "canEdit": false,
    "canDelete": false,
    "canMarkPaid": false,
    "canRefund": true
  }
}
```

The UI renders the amount field as read-only because `canEdit` is `false` — not because it independently figured out that paid invoices are locked. If the business rule for "when can an invoice be edited" changes next month, it changes in one function, and every client — web, mobile, an internal admin tool — picks it up automatically the next time it fetches the resource. No client redeploy required to fix a stale permission check.

**2. Bulk/global capability endpoints, for chrome that isn't tied to one resource.** Some UI decisions aren't about a specific record — "should the top nav show a Billing tab," "should this org's admin see the 'Invite user' button at all" — regardless of which project or document is currently open. These are usually served by one endpoint, hit once per session or once per navigation, that evaluates a fixed set of "can this subject do X anywhere in this org" questions.

```json
GET /api/me/capabilities

{
  "canManageBilling": true,
  "canInviteUsers": true,
  "canCreateProject": true,
  "canViewAuditLog": false
}
```

Both shapes share the same non-negotiable property: every value in that JSON came from calling the *same* policy function that route handlers and query filters call. A capability endpoint is not a second opinion. It is the first opinion, published early, so the UI doesn't have to guess.

```mermaid
sequenceDiagram
    participant UI as Browser/UI
    participant API as API Route
    participant Policy as Policy Function
    participant DB as Database

    UI->>API: GET /api/invoices/482
    API->>Policy: can(user, "view", invoice)
    Policy-->>API: allow
    API->>Policy: can(user, "edit", invoice)
    Policy-->>API: deny (status=paid)
    API->>Policy: can(user, "refund", invoice)
    Policy-->>API: allow
    API->>DB: fetch invoice 482
    DB-->>API: invoice row
    API-->>UI: { invoice, capabilities: {canEdit:false, canRefund:true, ...} }
    Note over UI: renders Edit button disabled,<br/>Refund button enabled — no local logic

    UI->>API: POST /api/invoices/482/edit
    API->>Policy: can(user, "edit", invoice)
    Policy-->>API: deny (status=paid)
    API-->>UI: 403 Forbidden
    Note over API: same policy call, same answer —<br/>the button being disabled was not the only defense
```
**The capability shown to the UI and the check enforced on the write are two calls to one function — never two implementations of one rule.**

Notice the last two steps deliberately: the UI *also* tried to send an edit request and got a 403. That's not a bug in the diagram — that's the point of Lesson 2 showing up again here. Capability endpoints are a UX convenience layered on top of deny-by-default enforcement, never a replacement for it. A capability endpoint that isn't backed by the same enforced check at write-time is just a fancier way to leak information: it tells an attacker exactly which doors are locked, without your server insisting on the lock. Capability endpoints answer "should I *show* this," never "should I *allow* this." Those are different questions, and only the write path answers the second one for real.

## The workflow (copy this)

1. **Start from the policy function you already have.** If Lesson 3 didn't leave you with `can(subject, action, resource)` returning allow/deny, stop and build that first — a capability endpoint with no real policy behind it is just a second place to define permissions, which is the exact bug this lesson exists to prevent.

2. **Enumerate the actions the UI actually needs to gate.** Don't expose every action your policy function supports — expose the ones that change what renders. Walk your UI screen by screen: which buttons, fields, and nav items need to conditionally show, hide, enable, or disable? That list is your capability set for that screen or resource type. Resist the urge to make it exhaustive "just in case" — every extra capability is a call to `can()` on every request, and an extra field for the client to trust correctly.

3. **Decide per-resource vs. global for each capability.** If the answer depends on the specific record (this invoice, this document), attach it to that resource's response. If it's org-wide or account-wide and doesn't vary per record, put it on a `/me/capabilities` style endpoint fetched once per session.

4. **Compute capabilities by calling the real policy function, not a shortcut.** The implementation of a capabilities block should look like this — a thin loop over actions, each one a real call:

```js
function buildInvoiceCapabilities(user, invoice) {
  return {
    canView:      can(user, "view", invoice),
    canEdit:      can(user, "edit", invoice),
    canDelete:    can(user, "delete", invoice),
    canMarkPaid:  can(user, "markPaid", invoice),
    canRefund:    can(user, "refund", invoice),
  };
}
```

   The temptation is to write a faster, "smarter" version that special-cases the common outcomes to avoid a handful of function calls. Don't. The whole value of this pattern is that every boolean traces to one function; a "faster" reimplementation is a second policy in a trench coat.

5. **Attach capabilities to every response that represents a resource the UI acts on**, and serve global capabilities from a dedicated endpoint the client fetches on login/session start and re-fetches when role or org membership could plausibly have changed (e.g., after accepting an invite, after an admin changes your role).

6. **Enforce independently at every mutating route**, using the identical `can()` calls, so a stale or tampered capability payload can never grant more than the server itself would allow. The capability response is advisory to the UI; the enforcement check is authoritative. Never let a client-supplied capability value (e.g., a `canEdit: true` echoed back in a form submission) substitute for a fresh server-side check.

7. **Test that the capability values and the enforcement outcomes cannot disagree** — this is set up here and paid off fully in Lesson 8, but start now: for each capability, assert that when it's `false`, the corresponding write returns 403, and when it's `true`, the write succeeds (subject to input validity).

8. **Keep the UI dumb.** Grep your frontend for role checks (`user.role === `), permission arrays, or hand-rolled `if` chains that decide what to show based on anything other than a capability field from the server. Every one you find is a place drift can creep back in.

## Produce the artifact

Take one resource type from your own project (or a plausible one — "Project," "Invoice," "Document," whatever fits) and produce:

1. A `capabilities` block definition — the actual list of boolean fields you'd attach to that resource's API response, each one named for a real UI decision (`canEdit`, `canArchive`, `canInviteCollaborator`, etc.). For each field, write one sentence naming the exact policy rule it reflects (e.g., "`canRefund` is true only when `invoice.status === 'paid'` and the subject has the `finance` role in the invoice's org").

2. The `buildXCapabilities(user, resource)` function that computes it, written as real code, calling a `can()` function you can leave as a stub signature — the point is the shape, not reimplementing Lesson 3's whole policy.

3. One paragraph describing where in your UI this block gets consumed, and naming at least one piece of frontend logic it replaces (a role check, an ownership comparison, a status-based `if`) that you are deleting because the capability field now carries that decision.

If you don't have a project handy, do this exercise against a "Document" resource in a shared-docs app: owner, editors, viewers, org admin override, and a `locked` state that blocks edits regardless of role. That's enough real complexity to make the exercise non-trivial without inventing anything you can't justify.

## Pitfalls

> **Common misconception:** "Capability endpoints are a caching layer for permissions, so I can compute them less often than the real checks." No — they are computed *by* the real checks, every time, for the resources and actions they cover. What you cache (carefully, with short TTLs and invalidation on role/org change) is the *result*, not a divergent shortcut. If you ever find yourself writing a second, faster function to "approximate" what the policy function would say, you've reintroduced the Two-Place Problem with extra steps.

- **Treating the capability response as authorization.** The single most dangerous mistake: a client that saw `canEdit: true` sends an edit request, and a lazy route handler skips its own check because "the capability already said yes." Capabilities are UI hints computed at read time; the resource can change state (get paid, get archived, get reassigned) between the read and the write. Every mutating route must call `can()` again, independently, at request time.

- **Trusting client-echoed capabilities.** Never accept a `canEdit` field sent back from the client in a request body as evidence of anything. It's advisory data you handed out; treat it with the same suspicion as any other client input. The server-side check must be re-derived from server-side state, not from what the client claims it was told.

- **Over-fetching capabilities the UI doesn't use.** A capabilities block with forty fields, most unused, both bloats every response and signals to future developers that "add a field here" is the default move for any new gate — encouraging the exact permission sprawl you're trying to avoid. Keep the list matched to real UI decisions; delete fields when the UI stops using them.

- **Computing capabilities with a shortcut that skips scopes.** A common shortcut bug: computing `canEdit` from role alone ("editors can always edit") and forgetting the resource-scope or org-scope composition from Lesson 6 (a `locked` document, a cross-org resource). If your policy function composes role × org × resource, your capability computation must call the *whole* composed function, not a role-only fast path.

- **Global capabilities that go stale mid-session.** If a user's role changes (demoted, org-switched, invite revoked) while they have a tab open, a capabilities payload fetched at login can be wrong for the rest of the session. This isn't a security hole — the enforcement check will still catch it — but it's a bad UX bug (buttons that look enabled but 403 on click) that erodes trust in the capability system. Re-fetch capabilities on events that can invalidate them, not just once at login.

- **Capabilities that leak existence.** Returning `canView: false` alongside a full resource body (name, amount, other fields) defeats the point — if the subject shouldn't see the resource, the response shouldn't include its data at all; that's a query-layer job (Lesson 4), not something a capability flag patches over after the fact.

## Terms used

- **Capability endpoint** — an API response (or block within one) that returns the server's already-computed permission answers for a subject, expressed as named booleans or an actions list, so the client doesn't re-derive them.
- **Policy function** — the single server-side function (`can(subject, action, resource)`) that is the one source of truth for every permission decision; see Lesson 3.
- **Advisory vs. authoritative** — a capability response is advisory (a hint for rendering); the enforcement check on the actual write is authoritative (the real gate). Confusing the two is the core pitfall of this lesson.
- **Capability drift** — the state where a capability shown to the UI and the outcome of the real enforcement check disagree, because they were computed by different logic. The subject of Lesson 8.
- **Resource-scoped capability** — a permission answer tied to one specific record (`canEdit` on invoice #482), delivered attached to that resource's response.
- **Global capability** — a permission answer that doesn't vary per record (`canInviteUsers` for this org), delivered from a session-level endpoint.

## Going deeper

- Compare this pattern to how OAuth scopes work at the token level: a scope like `invoices:write` is itself a coarse, pre-computed capability baked into a token, checked by the resource server on every request rather than re-derived from first principles each time. Capability endpoints are the same idea applied at the UI layer instead of the token layer — pre-computed answers, re-verified where it matters.
- Look at how your framework or API style already half-supports this: GraphQL schemas often carry per-field or per-type resolvers that are a natural place to compute capabilities alongside data; REST APIs following HATEOAS conventions attach available "actions" or "links" to a resource for a closely related reason — telling the client what it may legally do next, rather than making it guess from out-of-band knowledge of the state machine.
- If your system has heavily nested UI (a document with sections, each independently permissioned), think about whether capabilities should be computed per-node or inherited, and where that boundary lives — this is the same role/org/resource composition question from Lesson 6, just applied recursively.
- The next lesson (8, Killing Policy Drift) is the direct sequel: it takes the "same policy function" claim this lesson makes and shows how to prove it holds under CI, not just under code review.

## Check yourself

1. Why is it wrong to say a capability endpoint is "a cache of permissions"? What's the difference between caching a result and computing a shortcut?
2. A code review shows this handler: `if (req.body.canEdit) { updateInvoice(...) }`. What's wrong with it, and what should replace `req.body.canEdit`?
3. Give one concrete example of a UI decision that belongs on a resource-scoped capability (attached to the resource response) versus one that belongs on a global capability endpoint (`/me/capabilities`), and explain why swapping them would be a mistake.
4. A capabilities block returns `canView: false` but the same response includes the resource's full field data. What's broken, and which earlier lesson's mechanism should have prevented the data from ever being in the response?
5. Your policy function composes role × org × resource scope (Lesson 6). Someone writes `buildCapabilities` using only the user's role, as a "quick win" for performance. What specific class of bug does this introduce, and how would you catch it in a test?

<details><summary>Answers</summary>

1. A cache stores the *output* of the real computation and serves it again cheaply, invalidated when the underlying state changes. A shortcut recomputes the answer with different, usually simpler, logic — which means it can diverge from the real policy function whenever the two aren't kept in perfect sync. Capability endpoints must always be backed by real calls to the policy function; only the *result* of those calls may be cached, not the logic.

2. Trusting a client-supplied `canEdit` boolean as authorization. A client can send any value it wants in a request body, so this line lets an attacker bypass authorization entirely by setting `canEdit: true` on the request. It should be replaced with a fresh server-side call: `if (can(user, "edit", invoice)) { updateInvoice(...) }`, re-deriving the answer from trusted server state at request time.

3. Resource-scoped: "can this user refund *this specific* invoice" — depends on that invoice's status and org, so it belongs on the invoice response. Global: "can this user see the Billing tab in the nav at all" — doesn't depend on any one record, so it belongs on `/me/capabilities`. Swapping them would mean either re-fetching a whole resource just to know whether to show global nav chrome (wasteful, and wrong if no resource is loaded yet), or trying to cram per-record nuance into a single global flag that can't express "yes for invoice A, no for invoice B."

4. The response leaks the existence and content of a resource the subject isn't authorized to view — the capability flag says no, but the data is already there for anyone reading the response, capability check or not. This is a query-layer failure: Lesson 4's mechanism (scoping the query itself so unauthorized rows are never fetched or returned) should have prevented the resource from appearing in the response at all; a capability flag is not a substitute for that filtering.

5. It introduces exactly the class of bug Lesson 6 exists to prevent: a role-only capability check ignores org-scope and resource-scope composition, so it will report `canEdit: true` for a role that should be blocked by, say, a `locked` resource state or an org boundary — capability drift between what's shown and what the real (fully composed) policy function would allow on write. Catch it with a test matrix that varies role, org, and resource state independently and asserts the capability value matches `can()`'s real output for every combination — not just the role dimension.

</details>

## TL;DR

- A capability endpoint returns the server's already-computed permission answers (`canEdit`, `canDelete`, ...) so the UI reads booleans instead of re-deriving rules.
- Every capability value must come from calling the real policy function (Lesson 3) — never a faster, parallel reimplementation.
- Two shapes: resource-scoped capabilities attached to a resource's response, and global capabilities from a session-level `/me/capabilities` endpoint.
- Capabilities are advisory (for rendering); enforcement checks at write time are authoritative and must run independently, every time.
- Never trust a client-echoed capability value as proof of authorization on a write.
- Keep the capability set matched to real UI decisions — don't expose every action your policy supports "just in case."
- A capability of `false` alongside full resource data in the same response is a query-layer bug (Lesson 4), not something the flag fixes.
- Capability computation must call the fully composed policy (role × org × resource, Lesson 6), not a role-only shortcut.
- Re-fetch global capabilities on events that can invalidate them (role change, org switch), not just once at login.
- This lesson sets up Lesson 8: proving, not just hoping, that the capability path and the enforcement path can never disagree.
