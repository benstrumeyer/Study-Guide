# One Policy, One Source of Truth
> Every layer that needs a permission answer asks the same function — that's the whole trick.

**Tier:** 3/10 - One Policy, One Source of Truth | **Lesson handle:** `one-can-to-rule-them-all`

## Intuition

Picture a mid-size app after eighteen months of feature work. Somewhere in a route handler there's `if (user.role === 'admin' || user.id === post.authorId)`. Somewhere in a service class there's `if (user.orgId !== post.orgId) throw new ForbiddenError()`. Somewhere in a React component there's `{user.role === 'admin' && <DeleteButton />}`. Somewhere in a background job that republishes scheduled posts there's no check at all, because nobody thought a cron job needed one.

None of these people are wrong on their own terms. Each one solved the problem in front of them. But now there are four independent guesses about what "may this user delete this post?" means, written by four people (or the same person on four different days) who were not looking at each other's code. They will not stay in sync. Someone adds a "co-author" role next quarter and updates the route handler, forgets the React component, and now co-authors see a delete button that 403s. Someone fixes the org check in the service class but the cron job still has none, and a scheduled post from Org A gets silently republished under Org B's account because nobody re-derives the org boundary there either.

This is the natural failure mode of authorization logic: it is short, it is tempting to inline, and it is needed in a dozen unrelated places, so it gets copy-pasted and subtly re-derived a dozen times. The fix is not "be more careful." The fix is structural: write the decision *once*, as a function every one of those four call sites invokes instead of reasoning for itself. If there is only one place where "may Alice delete this post?" gets computed, there is only one answer, and the four call sites cannot disagree because none of them is allowed to have an opinion — they can only ask.

## What's actually happening

Rung 1 named the two-place problem: the UI and the server both answer the same permission question, and when they answer it independently they drift. Rung 2 established the posture the server-side answer must take: deny unless something explicitly grants access. This rung is where those two ideas become a concrete piece of software: a **policy function**, conventionally something like `can(subject, action, resource)`, that is the *only* code in the entire system allowed to decide permission questions.

The shape is almost embarrassingly simple:

```
can(user, "post:delete", post) -> boolean
```

Every place that used to contain an inline permission check instead calls this function and obeys the answer. The route handler calls it before performing the delete. The capability endpoint (which you'll build in rung 7) calls it to tell the frontend whether to render the delete button. The background job calls it before republishing on someone's behalf. A future GraphQL resolver, a future CLI admin tool, a future webhook handler — all of them call the same function. None of them re-derive the rule.

This does three things at once, and it's worth separating them because they're easy to conflate:

**It kills drift by construction, not by discipline.** The two-place problem doesn't get solved by everyone remembering to keep their checks in sync — that's the discipline that already failed in the opening scenario. It gets solved by removing the *opportunity* to diverge. If there is physically only one `if` statement in the codebase that decides `post:delete`, two call sites cannot compute different answers to it, because there is only one computation. This is the same move as "single source of truth" in data modeling, applied to logic instead of state.

**It makes the policy legible.** Before centralization, "what can a co-author do?" is a question you answer by grepping the codebase for every place that mentions roles, ownership, or org IDs, reading each one in context, and mentally reconstructing the rule. After centralization, it's a question you answer by opening one file. This matters more than it sounds like it should — a policy you can't read in one sitting is a policy nobody can safely change, because nobody can be confident they've found every place it needs updating.

**It makes the policy testable as a unit.** A permission rule buried inside a route handler can only be tested by simulating an HTTP request, standing up middleware, and inspecting a response code — slow, indirect, and coupled to transport concerns that have nothing to do with the actual decision. A permission rule that's a pure function taking a user, an action, and a resource can be tested by calling it with fixtures and asserting on the return value. This is what makes rung 9's adversarial testing (dozens of subject × resource × action combinations) tractable instead of a maintenance nightmare — you're testing one function, not simulating dozens of code paths that each happen to contain a permission check.

None of this requires a specific library. Ruby shops reach for Pundit, JS/TS shops reach for CASL, some teams adopt a policy-as-code engine like Oso or OPA, and plenty of teams just hand-roll a module of functions. The library is a convenience, not the point. The point is the *shape*: one function (or one tightly-scoped module of functions with one entry point per resource type) that every consumer calls, and nowhere else in the codebase reasoning independently about roles, ownership, or org membership.

```mermaid
graph TD
    subgraph Before["Before: four independent guesses"]
        A1[Route handler] -.inline check.-> D1[(decision A)]
        A2[Service class] -.inline check.-> D2[(decision B)]
        A3[React component] -.inline check.-> D3[(decision C)]
        A4[Background job] -.no check.-> D4[(no decision)]
    end
```
**Four call sites, four independently re-derived — or absent — answers to the same question.**

```mermaid
graph TD
    subgraph After["After: one policy, four callers"]
        P["can(user, action, resource)"]
        B1[Route handler] --> P
        B2[Service class] --> P
        B3[Capability endpoint] --> P
        B4[Background job] --> P
        P --> R{allow / deny}
    end
```
**Same four consumers, but now they all ask the same oracle instead of guessing.**

> **Common misconception:** "I've centralized my auth logic — I have an `auth.js` file with a bunch of permission-checking functions in it." Having permission code *collected in one file* is not the same as having *one function every caller invokes*. If `auth.js` exports `canDeletePost()`, `isOwnerOfPost()`, and `canModerate()`, and the route handler calls one of them while the capability endpoint composes a different combination of them, you still have drift — you've just moved the divergence point from "scattered across the codebase" to "scattered across one file." The test isn't proximity, it's whether there's a single call, with a single signature, that both enforcement and rendering pass through unmodified.

## The workflow (copy this)

1. **Inventory every place a permission decision currently gets made.** Grep for role checks, ownership comparisons (`.userId === user.id`), org/tenant comparisons, and any conditional that gates a mutation or a UI element. Don't fix anything yet — just list the call sites and, for each, write in plain English what question it's answering ("may this user edit this invoice?").
2. **Group the questions by resource and action**, not by where the code happens to live. You'll usually find the same question — "may this user delete this post?" — asked in three or four places with three or four slightly different implementations. That's your evidence for centralizing.
3. **Design the policy function's signature before writing any logic.** Decide what a "subject" is (the authenticated user, plus whatever trusted attributes — role, org ID — travel with them), what an "action" is (a string identifier like `"post:delete"`, not a free-form description), and what a "resource" is (the loaded object the action targets, or `null` for actions that aren't object-scoped, like `"post:create"`). Keep the signature uniform across every resource type so callers don't need resource-specific knowledge to call it.
4. **Write the policy function so it depends only on trusted inputs.** It should read the subject's role and org from the authenticated session/token — never from a value the client is asserting about itself — and read the resource's ownership/org fields from the record the server loaded, not from request parameters. A pure function of `(subject, action, resource) -> boolean` with no I/O of its own is easiest to test and hardest to get wrong; if it needs to look something up, pass that data in already-loaded rather than having the policy function reach out and fetch it.
5. **Migrate one call site at a time, starting with the one you trust least.** Replace the inline check with a call to the policy function, run the existing tests, and confirm behavior is unchanged before moving to the next site. Resist rewriting the policy's actual rules mid-migration — first get everyone asking the same oracle, then improve what the oracle says.
6. **Delete the old inline logic as you go — don't leave it "just in case."** A dead `if (user.role === 'admin')` sitting next to a new `can()` call is exactly the kind of orphaned logic that gets reawakened by a careless merge six months from now.
7. **Add a lint rule or code-review checklist item that flags new inline permission checks.** Centralizing once is easy; the discipline that keeps it centralized is catching the next `if (user.id === resource.ownerId)` that someone adds under time pressure instead of importing `can()`.

## Produce the artifact

Take one resource type from a real or example app (posts, invoices, tickets — pick something with at least an owner, a role-gated action, and an org boundary) and produce:

1. **The inventory** — a short table of every place in the (real or hypothetical) codebase that currently answers a permission question about that resource, what question it answers, and whether it currently agrees with the others.
2. **The policy function**, written out in your language of choice, with a signature like `can(user, action, resource)`, covering at least three actions (e.g., `read`, `update`, `delete`) and demonstrating the role ∧ ownership composition (full composition with org scope arrives in rung 6 — for now, at least ownership plus one role-gated action).
3. **Two call sites rewritten to use it** — one enforcement call (inside a route handler or service method, throwing/returning 403 on `false`) and one rendering call (deciding whether to show a UI affordance) — showing that both consume the identical function with no resource-specific duplication.

The artifact should make it obvious, to someone who didn't write it, that there is exactly one place the actual rule lives.

## Pitfalls

- **Fake centralization.** As covered in the misconception above: a folder of loosely related permission helper functions is not a single source of truth unless every caller goes through the *same* entry point. If two callers can each pick a different helper and get a different answer for the same conceptual question, you haven't solved the problem.
- **Letting the policy function fetch its own data.** If `can()` reaches into the database to load the resource or look up the user's org, it becomes slow, hard to test without mocking a database, and tempts callers to pass in stale or client-supplied IDs "for convenience." Load the resource with your normal, already-scoped data access, then pass the loaded object into `can()`. Keep the function pure.
- **Trusting client-supplied fields inside the policy.** If `can()` checks `resource.orgId === subject.orgId` but `subject.orgId` was read from a request body instead of the authenticated session, you've built a policy function that a client can defeat by lying about its own org. Every input to the policy must trace back to something the server independently verified.
- **Special-casing "just this once."** The route that skips the policy check because "it's just an internal endpoint" or "the frontend already filters this" is exactly the gap rung 2's deny-by-default posture exists to close, and it's the gap that turns into an IDOR in rung 5. If an action needs a permission decision, it goes through `can()` — no exceptions carved out for convenience.
- **Conflating "centralized" with "simple."** Centralizing the policy doesn't mean flattening genuinely different rules into one giant conditional. It's fine — expected, even — for the policy module to have per-resource-type logic internally. The invariant isn't "one line of code," it's "one call site per decision, everywhere that decision is needed."
- **Forgetting non-HTTP callers.** Background jobs, scheduled tasks, admin scripts, and message-queue consumers all perform actions on behalf of users or the system, and they need to call the same policy function as the HTTP path. It's easy to build the policy layer, wire it into your routes, and ship — while a cron job still contains the old inline check, or none at all.

## Terms used

- **Policy function** — the single function (commonly named `can()`, sometimes an "ability" or "guard" object) that every part of the system calls to answer "may this subject perform this action on this resource?"
- **Subject** — the authenticated actor whose permissions are being evaluated: a user, plus whatever trusted attributes (role, org membership) the server has verified about them.
- **Action** — a stable identifier for what's being attempted (e.g., `"post:delete"`), not a free-form string that varies between call sites.
- **Resource** — the specific object the action targets, loaded from trusted server-side data access, or `null` for actions with no single target (like creating a new record).
- **Enforcement path** — the code that actually performs (or refuses) the mutation; it must call the policy function and obey `false` by refusing the action.
- **Capability path** — the code that tells the client what it may do, so the UI can render accordingly (built out fully in rung 7); it must call the *same* policy function as the enforcement path.
- **Drift** — the state where two consumers of "permission logic" produce different answers to what should be the same question, because they're not actually asking the same underlying function.

## Going deeper

- Read the source of a real authorization library in a language you know — Pundit's `Scope`/policy classes for Ruby, or CASL's `Ability` definitions for JS — not to adopt the library necessarily, but to see how a mature project drew the line between "policy definition" and "everything that consumes it."
- Look at how your own team's codebase (or any open-source app you have handy) currently answers permission questions. Do the grep-for-role-checks exercise from step 1 of the workflow for real, on real code, and see how many independent implementations of the same rule you find. It's usually more than expected.
- Rung 6 (Composing Scopes) revisits this policy function and shows how to compose role, org, and resource scopes inside it cleanly rather than as one large tangled conditional — worth previewing once this rung's single-function discipline feels solid.

## Check yourself

<details>
<summary>1. Why doesn't collecting all your permission-checking helper functions into one `auth.js` file solve the two-place problem?</summary>

Because collecting them in one location doesn't force every caller to go through the same entry point. If different callers can invoke different helper functions (or combine them differently) to answer what's conceptually the same question, they can still compute different answers — the divergence has just moved into one file instead of being scattered across many.

</details>

<details>
<summary>2. What should the policy function's inputs be, and where should each one come from?</summary>

Subject, action, resource. The subject's identity and trusted attributes (role, org) come from the authenticated session/token, never from client-supplied fields. The resource comes from an object the server already loaded via its normal (scoped) data access, not from raw request parameters. The action is a fixed identifier, not something derived at the call site.

</details>

<details>
<summary>3. Why is it valuable for the policy function to be a pure function with no database access of its own?</summary>

It makes the function trivially unit-testable (call it with fixtures, assert on the return value, no mocking a database or simulating HTTP), it keeps the decision fast since it doesn't add its own I/O, and it forces every input to arrive as an already-loaded, already-trusted value rather than tempting callers to let the policy function fetch (and potentially trust) something on its own.

</details>

<details>
<summary>4. A code review finds a background job with an inline permission check that predates the new `can()` function. Why does this matter even though the job "isn't user-facing"?</summary>

Because it's still performing an action that needs an authorization decision, and it's now a second, unsynchronized source of truth. If the policy rules change (a new role, a tightened ownership rule), this job won't inherit the change, and it can silently diverge — acting on behalf of a user or org in a way the centralized policy would now refuse.

</details>

<details>
<summary>5. What's the practical payoff, later in this ladder, of having centralized the policy now?</summary>

Rung 7's capability endpoints can call the exact same function the enforcement path uses, so the UI's "what can I do" answer and the server's "what will I allow" answer are structurally the same computation. Rung 8's drift-prevention and rung 9's adversarial testing both become tractable because there's one function to test and one place to prove the enforcement and capability paths agree, instead of an unbounded number of scattered checks to audit.

</details>

## TL;DR

- Every permission decision in the system should be computed by exactly one function — conventionally `can(subject, action, resource)` — and nowhere else.
- Enforcement (route handlers, service methods, background jobs) and rendering (capability endpoints, UI gating) must call that *same* function, not independently-written equivalents.
- This kills the two-place drift problem structurally: if there's only one computation, there's only one answer, so divergence isn't a discipline problem anymore, it's architecturally impossible.
- The policy function should be pure: subject attributes from the authenticated session, resource data from already-loaded server-side objects, never from client-supplied fields.
- Centralizing doesn't mean flattening all rules into one conditional — internal per-resource-type logic is fine, as long as there's one call site per decision across the whole system.
- Collecting checks into one file isn't the same as centralizing them — the test is whether every caller invokes the same entry point, not whether the code is nearby.
- Watch for non-HTTP callers (jobs, scripts, queue consumers) that quietly keep their own inline checks after the "main" migration is done.
- This rung is what makes rung 7 (capability endpoints), rung 8 (drift-proofing), and rung 9 (adversarial testing) tractable — they all lean on there being exactly one function to call and to test.
