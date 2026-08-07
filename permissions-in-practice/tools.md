# Permissions in Practice: Tools

> The staff engineer's instrument panel for the authorization seam — the concrete things you build, run, and read to keep the button and the endpoint answering with one voice.

Authorization has almost no CLI. The "tools" of this domain are not commands you install; they are **artifacts you build into the system** — a policy function, a scoped repository, a capability endpoint, an authorization matrix, a route inventory — plus a handful of **reading techniques** for interrogating a live seam. A staff engineer's edge is knowing which instrument answers which question, and having wired most of them in *before* the incident, because the seam fails silently and you cannot grep your way to "who was allowed to do what, and why."

Everything below assumes the vocabulary of [the route up](./concepts.md): the *seam* (the same permission question answered in two places), *deny by default*, the one `can(user, action, resource)` policy function, query-layer scoping, capability endpoints, and *policy drift*.

---

## The toolbox at a glance

| Instrument | What question it answers | When to reach for it |
|---|---|---|
| The `can()` policy function | "May this subject take this action on this resource — right now, by the one rule?" | Every enforcement point, every capability computation. The oracle both ends consult. |
| Scoped repository / query scope | "Which rows may this caller even load?" | Any read or list touching per-object data; the structural cure for IDOR. |
| Capability endpoint (`/me/capabilities`, `_permissions` blocks) | "What should the client render as allowed?" | When the UI needs to show/hide/disable without re-deriving policy. |
| Authorization matrix | "For subject × resource × action, which cells must be *denied*?" | Designing tests, auditing a feature, proving coverage of the negative space. |
| Consistency test (capability ↔ enforcement) | "Can the button and the endpoint ever disagree?" | Guarding against drift after any policy or capability change. |
| Route / endpoint inventory | "Does every route have a policy binding, or did one ship naked?" | CI gate for deny-by-default; periodic audit of the action surface. |
| Decision log / audit trail | "Why was *this specific request* allowed or denied?" | Post-incident forensics, compliance review, debugging a live 403/leak. |
| A raw HTTP client (curl / Postman / REST client) | "What does the server do when I skip the UI entirely?" | Confirming the wall is real — attacking your own endpoints directly. |

---

## Core tools, deeply

### The `can()` policy function — the mint

**What it is.** One server-side function — `can(user, action, resource)` returning allow/deny — that is the single source of truth for every permission decision (rung 3). Enforcement calls it before mutating; the capability layer calls it to tell the client what to render; a background job calls it before acting on a user's behalf. Whether it's Pundit, CASL, Oso, a policy-as-code engine, or a hand-rolled module doesn't matter — the *shape* is what matters: decisions computed in one place, everyone else reduced to "gather inputs, ask, obey."

**How a staff engineer actually uses it.** Not as a library choice — as a **discipline of purity and inputs**. The senior move is to keep `can()` a pure function of *trusted* inputs only: the authenticated subject (from session/token, never a client-asserted identity), the *loaded* resource (the real row, not an ID off the URL), and the action. The moment `can()` reaches out to re-fetch, reads request headers, or trusts a `tenantId` from the body, it stops being testable in isolation and starts being a place bugs hide. A staff engineer reviews policy changes as a *diff of this one module* and can read the entire authorization surface here instead of grepping a hundred call sites.

**One power move.** Make `can()` return not just a boolean but a *reason* on deny ("org mismatch", "not owner", "resource locked"). That single change turns your audit log, your capability responses, and your debugging sessions from "no" into "no, because X" — and reason codes are what make rung 10's explainability real instead of aspirational.

**Blind spot.** `can()` tells you the verdict for inputs *you actually pass it*. It cannot tell you about the call site that never called it — the new endpoint that forgot to ask, the list query that filtered in the wrong place. A perfect policy function with one un-wired route is still a breach. Coverage is the inventory's job, not `can()`'s.

### The scoped repository / query scope — the wall built into the fetch

**What it is.** A data-access layer — repository, query builder, or ORM scope — that injects the caller's org and ownership constraints into the query itself (rung 4), so authorization becomes a `WHERE` clause the fetch cannot happen without. `findOrder(123)` becomes "find order 123 *that belongs to this caller's org and is owned-or-shared to this caller*." A non-matching row returns nothing, so no unauthorized object is ever loaded to leak.

**How a staff engineer actually uses it.** The real move is to make the scoped path the *only* path — to delete or quarantine the unscoped `findById` so a new engineer who has never heard of your tenancy model *cannot* write an unscoped read, because the safe query is the only one on the menu. Tutorial usage adds a scope to one query; staff usage makes unscoped access a compile-time or lint-time impossibility, so safety is the default and unsafety takes deliberate effort.

**One power move.** Thread the caller's scope through a request-scoped context object that the repository reads automatically, so individual call sites can't *forget* to pass the org — the scope rides along invisibly and every query is filtered whether the author thought about it or not.

**Blind spot.** The scope only guards data that flows *through* it. Raw SQL, a reporting replica, an admin console on a different code path, a cache keyed only by object ID (not by viewer), or a background job running as a superuser all bypass it. The scoped repo makes the main path safe; it says nothing about the side doors.

### The capability endpoint — shipping the answers, not the rules

**What it is.** The server evaluates its own policy and hands the client the results (rung 7), so the frontend renders from verdicts instead of reimplementing policy in JavaScript. Two shapes: a coarse per-user map (`GET /me/capabilities` → global action-type abilities for gating nav and top-level buttons) and per-resource blocks attached to each object (`_permissions: { edit, delete, reassign }`) computed by the *same* `can()` the enforcement path uses.

**How a staff engineer actually uses it.** As a **rendering hint with a hard security boundary underneath it, never as enforcement**. The senior discipline is to compute capabilities from the identical policy function as enforcement — never a convenience fork "to make the response cleaner," because that fork *is* the drift you're trying to kill. And they design the per-resource block to be batched from day one, because attaching `_permissions` to a hundred-row list the naive way is an N+1 permission explosion.

**One power move.** Reuse action identifiers verbatim between the capability block and the enforcement check (`invoice:approve` means the same string in both), so the consistency test's mapping is mechanical and a mismatch is a typo you can lint for, not a semantic gap you have to reason about.

**Blind spot.** A capability endpoint describes what a *cooperating* client should draw. It has zero authority over an attacker who calls the mutation directly. If you ever start trusting the capability response as the reason you skipped a server check, you've inverted the whole model — capabilities are downstream of the wall, never the wall.

### The authorization matrix — the map of the negative space

**What it is.** A grid of subjects (owner, peer in the same org, admin, user in a *different* org, unauthenticated) crossed with resources and actions, where you deliberately mark and assert the cells that must be **denied** (rung 9). It's a design artifact first and a test generator second.

**How a staff engineer actually uses it.** As the thing they draw *before* writing the feature, to make the seam's negative space visible. The happy-path cells fill themselves in; the value is forcing yourself to name what the cross-tenant user, the same-org peer, and the unauthenticated caller must *not* be able to do — because those are precisely the cells production forgets. A staff engineer keeps the matrix close to the code so it evolves with the feature instead of rotting in a wiki.

**One power move.** Turn the matrix directly into a parameterized test table — one row per (subject, resource, action, expected) tuple — so "the design" and "the test suite" are the same artifact and a new action with no denial cells is visibly, embarrassingly empty.

**Blind spot.** A matrix only covers the axes you thought to list. A subject class you didn't imagine (the service account, the impersonating support agent, the API token with a stale scope) has no row, so it has no assertion. The matrix disciplines known actors; it can't warn you about one you never modeled.

### The consistency test — the drift alarm

**What it is.** A test that, for a matrix of subjects and resources, asks the capability endpoint what it claims, then fires the *real* mutation, and asserts they agree: if capability says allow, the endpoint must allow the identical request; if it says deny, the endpoint must 403 (rung 8). When both are wired to the same predicate this passes by construction — the test exists to catch the moment someone re-forks the logic.

**How a staff engineer actually uses it.** As the *proof* that replaces the *hope*. Rungs 3 and 7 make drift structurally hard; this test is what converts "hard" into "guaranteed until CI turns red." It also enforces the hint-not-enforcement contract from the other side: it proves the server *would have* denied even when the capability said deny, i.e. that hiding the button was backed by a real wall.

**One power move.** Run it over generated subject/resource fixtures rather than hand-picked cases, so it explores cells a human wouldn't hand-write — the drift usually lives in the combination nobody thought to enumerate.

**Blind spot.** It only checks the actions and resources it iterates. A capability you expose but forget to include in the test's action list drifts freely. Consistency testing narrows the gap; it doesn't prove the action set is complete — that's the inventory's job again.

### The route / endpoint inventory — the deny-by-default enforcer

**What it is.** A machine-readable list of every route (or resolver, or handler) paired with whether it has a policy binding, wired as a CI gate that **fails the build when an endpoint ships with no check** — the executable form of deny-by-default (rungs 2 and 9). A companion harness hits every route unauthenticated and asserts none returns 200.

**How a staff engineer actually uses it.** To move "we should always add a check" from a code-review hope to a gate that *cannot* be forgotten. The staff insight is that the most common authorization failure isn't a wrong check — it's a *missing* one on an endpoint added last quarter — and no amount of policy sophistication catches an endpoint that never asks. The inventory is the only tool that sees the un-wired route.

**One power move.** Make the gate require an *explicit* opt-out annotation for genuinely public endpoints (a visible `@public` marker), so "no policy" is always a build failure and "intentionally open" is always a reviewable, greppable decision — never an accident that looks identical to a bug.

**Blind spot.** The inventory proves a check *exists*, not that it's *correct*. A route bound to a policy that always returns allow passes the gate while leaking everything. Presence is necessary, not sufficient — the matrix and consistency tests cover correctness.

### The decision log / audit trail — the black box recorder

**What it is.** A record of consequential authorization decisions — who, what action, which resource, allow or deny, and *why* (the reason code from `can()`) — plus a log of grants and revokes (rung 10's auditability). Not verbose request logging; a deliberate, queryable trail of the verdicts that matter.

**How a staff engineer actually uses it.** As the instrument that answers "why did *this* request get allowed/denied?" during an incident, when reproducing the exact subject+resource state locally is impossible. A staff engineer designs the log so every denial is reconstructable ("denied because object.org ≠ caller.org") — which is only possible if `can()` emits reasons — and treats access review as a query over this trail, not a spelunking expedition through app logs.

**One power move.** Log the *reason code and the resolved scopes*, not just the boolean. "Allowed" tells you nothing when you're hunting a leak; "allowed via share-grant #88 on org 12" tells you exactly which grant to revoke.

**Blind spot.** The log only captures decisions that went *through* `can()`. The dangerous breach — the endpoint that never asked — leaves no denial and no allow, just a successful response indistinguishable from a legitimate one. Audit trails explain decisions made; they're blind to decisions skipped.

### The raw HTTP client — the attacker's-eye view

**What it is.** curl, Postman, an editor REST client — any way to send requests *without your frontend*. The instrument that lets you do what every attacker does: ignore the UI and hit the endpoint directly.

**How a staff engineer actually uses it.** To test the wall, not the hint. The whole domain rests on "an attacker never uses your interface," so the staff habit is to confirm every guard by attacking it raw: send `DELETE /things/42` with a peer's token, increment an ID, replay a request with a different `tenantId` in the body, call the mutation the capability map said `deny`. If it doesn't 403 or 404, the button was theater.

**One power move.** Keep a small saved collection of "should-be-denied" raw requests (cross-tenant read, ID increment, capability-said-no mutation) and re-run it after every auth change — a two-minute manual mirror of the consistency test for the paths you haven't automated yet.

**Blind spot.** Manual poking finds the bug you thought to try. It doesn't scale to the full matrix, it isn't a regression net, and a green manual check today says nothing about the endpoint someone adds tomorrow. It confirms; it doesn't guarantee. That's why the automated inventory and matrix exist.

---

## Choosing under pressure

- **"Is this endpoint actually protected, or just hidden?"** → Raw HTTP client first. Send the request the UI won't let you send, with the wrong user's token. If it succeeds, nothing else matters until it 403s. Then find whether it's a missing check (inventory) or a wrong one (`can()` + matrix).
- **"A user is seeing / can touch data that isn't theirs."** → Query layer first. Almost every real object-level leak is an unscoped fetch (IDOR/BOLA). Find the query, confirm it's scoped to org *and* ownership, and check whether a side door (raw SQL, cache keyed by ID, admin path) bypassed the scope.
- **"The button shows but the action 403s (or vice-versa)."** → That's policy drift. Consistency test first — does it even cover this action? Then check whether the capability path and enforcement path call the *same* `can()` with the *same* action identifier, or whether someone forked the logic for convenience.
- **"We're adding a new feature with new permissions."** → Authorization matrix first, before code. Draw the subject × action grid, name the cells that must be denied, and wire those into the test table so the feature can't ship with an empty negative space.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add logging** — or the policy function, or the test harness. The seam fails silently, so the instruments have to exist before the failure. Wire these in early:

- **One `can()`, emitting reasons, from day one.** Retrofitting a hundred scattered `if (role === 'admin')` checks into a single policy function *after* you have drift is a migration; starting with one oracle is a decision. Make it emit reason codes immediately — you cannot add explainability to an audit trail that only ever logged booleans.
- **A scoped repository as the only data path.** Establish the scoped fetch before the codebase grows the unscoped habit. Every unscoped `findById` written this month is an IDOR you'll hunt next quarter.
- **The route inventory / deny-by-default gate in CI.** Add it while you have three routes, not three hundred. Its entire value is catching the endpoint someone forgets — and someone forgets from the very first sprint.
- **A cross-tenant fixture in the test harness.** Two orgs, two users, seeded objects — so that *attempting* unauthorized access in a test is a one-liner. If cross-tenant access is hard to write as a test, nobody writes the negative assertions, and the negative space is exactly where the bugs live.
- **The decision log, queryable, before you need forensics.** During an incident you cannot retroactively record why yesterday's request was allowed. Instrument the verdicts now so the black box has tape in it when the crash happens.
- **A saved "should-be-denied" request collection.** Cheap insurance: a handful of raw cross-tenant and ID-increment requests you re-run after every auth change, covering the paths your automation hasn't reached yet.

Wire these before the pressure, and a permission incident becomes a query against instruments you already have — instead of an archaeology dig through logs that never recorded the one thing you need.

---

## See also

- [Debugging at Staff Level](./debug.md) — how to diagnose the seam when it's already broken.
- [The route up (concepts)](./concepts.md) — the ten-rung ladder these instruments serve.
- [Authorization models](../authorization/_index.md) — RBAC / ABAC / ReBAC / policy-as-code, the models `can()` implements.
- [Web Auth & Identity](../web-auth/_index.md) — how you know *who* the trusted subject is before you ask what they may do.
