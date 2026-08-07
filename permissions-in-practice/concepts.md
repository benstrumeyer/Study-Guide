# Permissions in Practice — The Full-Stack Authorization Seam: The Route Up

You already know the models — roles, attributes, ownership, tenants. This ladder is about the part that actually breaks in production: the **seam**. Authorization has to be answered in more than one place — the server that *allows* an action and the client that *shows* it; the route that receives the request and the query that returns the rows — and the instant those places compute the answer independently, they drift into two answers. The result is either a button that hides a feature the server would have allowed, or, far worse, a request the UI hid but the server happily performed. This guide climbs from naming that two-place problem, through the discipline of one server-side policy called from everywhere, down into the query layer where object-level bugs are killed by construction, out to the capability endpoints that let the client render from the server's own answer, and up to proving the two ends can never disagree, testing it adversarially, and designing the whole seam as an architectural invariant. It sits **above** the [Authorization models ladder](../authorization/_index.md) (which teaches RBAC / ABAC / ReBAC / policy-as-code) and **beside** [Web Auth & Identity](../web-auth/_index.md) (which teaches how you know *who* the caller is). Assume both of those; this is where the check lives and how the ends stay in sync. Each rung leans on the one below it. Build the handle before you climb.

---

## 1. [Beginner] The Two-Place Problem

**Cluster: Every app answers "what may this user do?" in two places — the UI and the server — and they must come from one rule.**

Open any authenticated app and there are always at least two answers to the same permission question. The frontend answers it to decide whether to render the "Delete" button, enable the "Approve" menu item, or route the user away from the admin page. The server answers it again — or is supposed to — when `DELETE /things/42` actually arrives. These are the same question, "may this user do this?", asked by two different layers, and the entire discipline of full-stack authorization is the practice of making sure both answers come from *one* underlying rule. When they diverge, exactly two things go wrong, in opposite directions. If the UI is *stricter* than the server, you get a usability bug and a confused, over-restricted user (and a false sense that the feature is protected). If the UI is *looser* than the server — it shows an action the server would refuse — best case is an ugly error when the button 403s; but the mirror failure is the dangerous one: the UI *hides* an action, the team assumes it's therefore unavailable, and no server check is ever written, so anyone who sends the raw request succeeds.

The reframing that starts this whole ladder is to stop seeing "frontend permissions" and "backend permissions" as two features and start seeing them as two *consumers of one decision*. The button's visibility and the endpoint's allow/deny are two faces of the same coin, and your job across the next nine rungs is to mint that coin once, on the server, and hand the same face to both. Before you can do that, you have to be able to see the seam: to look at a feature and point precisely at where the client decides to show it and where (or whether) the server decides to allow it.

**Handle:** The button and the endpoint are two faces of one coin — mint it once.

**Lesson:** [L01 — The Two-Place Problem](./lessons/L01-the-two-place-problem.md)

---

## 2. [Beginner] Deny by Default

**Cluster: The server is the only wall; the UI is a hint; and the wall denies unless something explicitly allows.**

An attacker never uses your interface. They send raw HTTP with a script, so every control you enforce only in the browser — a hidden button, a disabled field, a guarded route — is a usability nicety and protects nothing. The server is the single place a "no" can be made real, because it is the only layer that can independently re-derive who the caller is (from a trusted session or token, never from a value the client sent about itself) and what they may do (from state it trusts). This much you carry over from web-auth and the authorization models guide. The new emphasis at the seam is *posture*: **deny by default.** The safe design makes "no policy found" mean "denied," so that an endpoint someone adds next quarter, and forgets to wire a check into, *fails closed* — it refuses everyone — rather than failing open and exposing itself to everyone. Deny-by-default turns the most common authorization failure (a forgotten check) from a silent breach into a visible, testable outage.

This principle has a precise operational tell: does your code *fail closed* or *fail open*? A guard that allows the action when the permission lookup returns nothing, throws, or times out is failing open — one flaky dependency and everyone is an admin. A guard that denies on absence, error, or ambiguity is failing closed. The same idea scales up to the whole system: the default answer to "is this allowed?" for any subject-action-resource triple you have not explicitly granted is *no*. Least privilege is the same rule stated as a goal — grant the minimum — and deny-by-default is how you make the code enforce it even when a human forgets.

**Handle:** No rule means no — the wall refuses everyone the policy didn't explicitly let in.

**Lesson:** [L02 — Deny by Default](./lessons/L02-deny-by-default.md)

---

## 3. [Novice] One Policy, One Source of Truth

**Cluster: Pull every permission decision into one server-side function that both enforcement and UI call.**

The two-place problem is only solvable if the two places call the *same* code. That means refusing to scatter `if (user.role === 'admin')` and `if (order.userId === user.id)` inline across routes, service methods, and React components, and instead centralizing every decision behind one server-side policy surface — conventionally a single function, `can(user, action, resource)` (some stacks call it a policy object, an ability, or a guard). This function is the source of truth. The enforcement path calls it before mutating. The capability path (rung 7) calls it to tell the client what to render. A background job calls it before acting on a user's behalf. Because there is exactly one implementation of "may Alice publish this article?", there is exactly one answer, and the seam cannot drift by construction — every consumer reads the same coin.

Centralizing also makes the policy *legible and testable as a unit*, which is what makes rungs 8 and 9 possible: you can read the whole authorization surface in one module instead of grepping a hundred call sites, review a policy change as a diff, and unit-test the decision function directly with no HTTP in the way. The discipline is not about a specific library — Pundit, CASL, Oso, a hand-rolled module, or a policy-as-code engine all serve — it's about the *shape*: decisions computed in one place, enforcement and rendering reduced to "gather the inputs, ask `can()`, obey the answer." Keep the function pure and dependent only on trusted inputs (the authenticated subject, the loaded resource, the action) and everything above it composes cleanly.

**Handle:** One `can()` to rule them all — every layer asks the same oracle, so every layer gets the same answer.

**Lesson:** [L03 — One Policy, One Source of Truth](./lessons/L03-one-policy-source-of-truth.md)

---

## 4. [Novice] Check at the Query Layer

**Cluster: Push authorization down from the route into the data access, so the query returns only rows the caller may see.**

A route-level check — a middleware guard that asks "is this caller an editor?" — answers the *action-type* question and nothing more. It cannot answer "may this caller read *this order*," because at the route the object hasn't been loaded yet and the check has no idea whose order #123 is. So the classic broken shape is: authenticate the user, confirm the `order:read` role, fetch `findById(123)` straight from the URL, return it — and hand back a stranger's data. The structural fix is to move the authorization *down to where the data is accessed* and scope the query itself: instead of "fetch order 123, then hope to check it," you write "fetch order 123 *that belongs to this caller's org and is owned-or-shared to this caller*." If the row doesn't match the scope, the query returns nothing, and there is no unauthorized object to leak because one was never loaded. Authorization stops being an `if` you might forget after the fetch and becomes a `WHERE` clause the fetch cannot happen without.

This is the highest-leverage structural move in the guide. A scoped data-access layer — a repository, query builder, or ORM scope that injects the caller's org and ownership constraints automatically — makes the *default* fetch safe, so that a new engineer who has never heard of your tenancy model still can't write an unscoped read, because the only `findOrder` available is the scoped one. It also composes upward: list endpoints get filtering for free (you return the rows the scope allows, not "all rows minus a post-filter"), and single-object endpoints get their ownership check as a side effect of loading. The route check for coarse action-type still has its place; the point is that object-level authorization belongs at the query, not the router.

**Handle:** Authorization is a `WHERE` clause, not an afterthought — scope the query and the unauthorized row never loads.

**Lesson:** [L04 — Check at the Query Layer](./lessons/L04-check-at-the-query-layer.md)

---

## 5. [Intermediate] IDOR & Broken Object-Level Authorization

**Cluster: The single most common real-world authz bug, and how query-layer scoping kills it by construction.**

Insecure Direct Object Reference (IDOR) — the same failure the API-security world now calls Broken Object Level Authorization (BOLA), and consistently the #1 entry on the OWASP API Security Top 10 — is what rung 4 exists to prevent, and it deserves its own rung because it is *everywhere* and it *looks correct*. The shape: an endpoint authenticates the user, confirms they hold the right role, reads an identifier straight from the request (`/orders/123`, `?accountId=456`, an ID in the JSON body), fetches that object, and returns or mutates it — never verifying the caller's relationship to *that specific object*. The role check passes, the code reads as complete, the demo works because the developer only ever looks at their own data, and the bug ships. Attackers find it in minutes by incrementing an ID. Unguessable UUIDs raise the guessing cost but enforce nothing — IDs leak through logs, referrer headers, shared links, and the client itself — so "hard to guess" is never "authorized."

The reason this rung sits directly on rung 4 is that query-layer scoping is the *structural* cure: if every fetch is scoped to the caller's org and ownership, `/orders/123` for someone else's order returns nothing, and IDOR is impossible by construction rather than by a check you remembered. But there is a companion failure to know by name: Broken Function Level Authorization (BFLA), where the *object* check is fine but a privileged *action* (an admin-only route, a bulk operation) is exposed without an action-level check — often a new endpoint no one wired a guard into, which is exactly why deny-by-default (rung 2) matters. The practical skill is the audit: enumerate every "by-ID" and every state-changing endpoint, and for each, name the ownership/relationship check and the action check that must hold, then find the one relying on the role check alone and close it.

**Handle:** If you can read your neighbor's record by changing a number in the URL, the role check lied — ownership lives at the query.

**Lesson:** [L05 — IDOR & Broken Object-Level Authorization](./lessons/L05-idor-broken-object-authorization.md)

---

## 6. [Intermediate] Composing Scopes: Role, Org, Resource

**Cluster: A real decision is the AND of independent scopes — role-scoped, org-scoped, resource-scoped — each from trusted state.**

Real authorization decisions are rarely one check; they are the *composition* of several independent scopes that must all hold. **Role-scoped:** does the caller's role permit this action type at all (`invoice:approve`)? **Org/tenant-scoped:** does the target object live inside the caller's organization, so that even a legitimate admin of Org A can't touch Org B? **Resource-scoped:** does the caller own this specific object, or hold a grant/share/membership on it? The decision is the logical AND of these — deny if *any* scope fails — and the discipline is that each scope is derived only from trusted server state: the org from the authenticated session, ownership from the loaded row, the role from your policy store, *never* from a `tenantId` or `ownerId` the client supplied about itself (trusting a client-supplied tenant ID is a one-line cross-tenant breach). This is the concrete, code-level version of the composition that the models guide covers abstractly: here you're wiring role + tenant + ownership into one predicate and one scoped query.

The scopes interact in ways that matter. Org scope and resource scope are not redundant: ownership without a tenant filter still leaks across tenants if two orgs can somehow reference the same object space, and a tenant filter without ownership lets any member of your org read every colleague's private records. They also compose with the query layer (rung 4) — the cleanest implementation applies org scope and ownership *as query constraints* and reserves role checks for the coarse action gate — and they set up the capability layer (rung 7), because "what may I do to this object?" is answered by evaluating the same composed predicate. When you can look at a rule like "a team lead may reassign a ticket only within their own team and only if the ticket isn't locked" and decompose it into role ∧ org ∧ resource ∧ state, each sourced from trusted data, you have the intermediate skill this rung certifies.

**Handle:** Role ∧ org ∧ resource, every term from trusted state — one AND that's false denies the whole request.

**Lesson:** [L06 — Composing Scopes: Role, Org, Resource](./lessons/L06-composing-scopes.md)

---

## 7. [Advanced] Capability Endpoints

**Cluster: Serve the client the server's own permission answers so the frontend renders from them instead of re-deriving the rules.**

Now cross to the other side of the seam. The client genuinely needs to know what the user may do — to show or hide the "Delete" button, gray out "Approve," reveal the admin nav — and the wrong way to give it that is to reimplement the policy in JavaScript, which instantly creates a second source of truth that drifts from the server's. The right way is a **capability endpoint**: the server evaluates its own policy and *hands the client the answers*. Two common shapes. A coarse, per-user map: `GET /me/capabilities` returns something like `{ "invoice:create": true, "user:admin": false }` for global/action-type abilities, fetched once and used to gate navigation and top-level buttons. And per-resource capabilities: each object in a response carries its own permission block — `{ id: 42, ..., "_permissions": { "edit": true, "delete": false, "reassign": true } }` — computed by the same `can()` the enforcement path uses, so the row's action buttons render from the server's verdict on *that* row. The frontend's job collapses to "read the flag, render accordingly," carrying zero policy logic.

The engineering care here is real. Capabilities must be computed by the *same* policy function as enforcement (rung 3) — if you fork the logic to "make the capability response convenient," you have rebuilt the drift you're trying to kill. You have to avoid an N+1 permission explosion when attaching `_permissions` to a list of a hundred rows: batch the decision, resolve relationships in bulk, and cache within the request. And you must hold the security line — capabilities are a *rendering hint for a cooperating client*, never the enforcement; the server still checks on every mutation, because an attacker will call the mutation endpoint directly regardless of what the capability map said. Done well, capability endpoints are what let a rich UI stay perfectly in step with server policy while writing none of it.

**Handle:** Don't reimplement the rules in the client — ship the answers; the frontend reads flags, the server keeps the truth.

**Lesson:** [L07 — Capability Endpoints](./lessons/L07-capability-endpoints.md)

---

## 8. [Advanced] Killing Policy Drift

**Cluster: Prove the enforcement path and the capability path can never disagree, because both consume one policy — and test that invariant.**

The seam's defining risk now has a name: **policy drift** — the enforcement answer and the capability answer diverging until the UI promises something the server refuses, or hides something the server allows. Rungs 3 and 7 make drift *structurally* hard by routing both paths through one `can()`, but "hard" is not "proven," and drift creeps back in through convenient shortcuts: a capability response hand-computed for one screen, an enforcement check that adds a condition the capability forgot, a new action shown by the client but guarded by a subtly different predicate on the server. The advanced skill is to treat *consistency between the two ends as an explicit invariant you assert*: for every action on every resource, if the capability response says `allow`, the corresponding mutation endpoint must allow the identical request, and if it says `deny`, the endpoint must 403. When those two are wired to the same predicate this is true by construction; the test exists to catch the moment someone re-forks the logic.

Concretely, this means designing the enforcement point and the capability point to *reference the same action identifiers and the same policy function*, so the mapping is mechanical, and then writing a consistency test that, for a matrix of subjects and resources, asks the capability endpoint and then fires the real mutation and asserts they agree. This is also where you enforce the "capabilities are hints, not enforcement" contract from the other direction: the test proves the server *would have* denied even though the capability said deny — i.e., that hiding the button was backed by a real wall. Killing drift is the payoff of the whole guide: it's the reason to have done the centralization and the capability work, and it's what lets you change a policy in one place and trust that both the button and the endpoint moved together.

**Handle:** If the button says yes, the endpoint must say yes — and a test, not a hope, is what guarantees it.

**Lesson:** [L08 — Killing Policy Drift](./lessons/L08-killing-policy-drift.md)

---

## 9. [Expert] Testing Authorization

**Cluster: Authorization is invisible on the happy path, so it must be tested adversarially — negative cases, matrices, cross-tenant fixtures, and a default-deny CI gate.**

Authorization has a cruel property: the happy path always passes. The logged-in user sees their own data, the demo works, and every bug — the forgotten check, the dropped tenant filter, the mass-assignable role field — lives exclusively in paths no one exercised. So authorization cannot be tested the way features are; it has to be tested *adversarially*, and the real assertions are the **negative** ones: the requests that must return 403 or 404. The core artifact is an **authorization matrix** — subjects (owner, peer in same org, admin, user in a *different* org, unauthenticated) crossed with resources and actions — where you deliberately populate and assert the cells that must be denied, because those are the ones production forgets. You back it with fixtures that make cross-tenant and cross-user access *easy to attempt in a test* (two orgs, two users, seeded objects), and you keep a permanent regression test for every IDOR you ever fixed, because the same missing scope grows back.

Two refinements distinguish the expert. First, make **deny-by-default executable**: a CI check (a route inventory that fails the build when an endpoint ships with no policy binding, or a test harness that hits every route unauthenticated and asserts none returns 200) turns "we should always add a check" from a code-review hope into a gate that *cannot* be forgotten — the rung-2 posture as an automated guarantee. Second, know the **403-versus-404** decision: returning 403 ("forbidden") on a resource the caller may not even know exists leaks its existence; returning 404 hides it. Which you choose is a real information-disclosure decision, and your tests must assert the chosen behavior consistently so an attacker can't distinguish "doesn't exist" from "exists but not yours." Test the seam too: the consistency test from rung 8 belongs in this suite. When your authorization tests are mostly assertions about what is *refused*, and a new unguarded endpoint turns the build red, you have this rung.

**Handle:** Test what's *refused*, not what works — and make a policy-less endpoint fail the build, not the pentest.

**Lesson:** [L09 — Testing Authorization](./lessons/L09-testing-authorization.md)

---

## 10. [Master] The Authorization Seam

**Cluster: One policy layer as the sole source of truth for filtering, enforcement, and capabilities — designed as an architectural invariant, sized, audited, and explained.**

At the top, the seam is architecture. The master design is a single **policy layer** that is the undisputed source of truth, deliberately consumed by three collaborators: the **query layer** that filters rows to what the caller may see, the **enforcement layer** that allows or refuses mutations, and the **capability layer** that tells the client what to render — all three reading the same decisions, provably unable to disagree, with deny-by-default as the floor and the whole thing tested adversarially. The architect's first judgment is *where the seam physically lives* in a given stack, because the mechanism differs: a scoped repository or ORM policy in a monolith; field- and object-level resolver authorization in GraphQL; a BFF that holds tokens and re-derives capabilities for a browser it keeps token-free (the pattern from the web-auth ladder); a shared policy module or a policy-as-code sidecar across services. Each places the query/enforcement/capability trio differently, and choosing by the shape of your architecture — not by habit — is the master call.

The remaining concerns are the ones that separate a design that works in the demo from one that survives production. **Performance:** attaching per-resource capabilities to large lists is an N+1 permission trap, so you batch decisions, resolve relationships in bulk, and cache decisions within a request (and know when a decision is safely cacheable across requests and when staleness would be a breach). **Auditability and explainability:** every consequential decision should be reconstructable ("denied because the object's org ≠ the caller's org"), grants and revokes logged, and access reviewable — designed in, not bolted on. **Composition with the neighbors:** this seam consumes identity from [Web Auth & Identity](../web-auth/_index.md) (the trusted subject) and a policy model from [Authorization](../authorization/_index.md) (RBAC/ABAC/ReBAC), and the master can say exactly where each fits. The deliverable is not a clever check; it is a one-page design of the seam — policy source of truth, its three consumers, where it lives, how drift is prevented and tested, how it performs and audits — that another engineer can read and trust as a single invariant.

**Handle:** One policy, three consumers, zero drift — the seam is an invariant you can draw on one page and defend to an auditor.

**Lesson:** [L10 — The Authorization Seam](./lessons/L10-the-authorization-seam.md)
