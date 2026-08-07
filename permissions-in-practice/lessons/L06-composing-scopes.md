# Composing Scopes: Role, Org, Resource
> A real permission decision is never one check — it's the AND of role, org, and resource scopes, each pulled from state the server trusts.

**Tier:** 6/10 - Composing Scopes: Role, Org, Resource | **Lesson handle:** `composing-scopes`

## Intuition

Picture a support agent named Priya at a company that sells project-management software to other companies. Priya works support tickets. Can she open the ticket at `/tickets/4821`?

The honest answer is "it depends on at least three separate things," and none of them alone is sufficient:

- **Role scope** — is "support agent" even a role that's allowed to view tickets at all? (A billing-only role wouldn't be.)
- **Org scope** — does ticket 4821 belong to a customer org Priya's team is assigned to? Support agents at a multi-tenant SaaS company usually can't see every customer's tickets — just the ones in their queue.
- **Resource scope** — is this ticket specifically excluded for some reason — flagged confidential, escalated to a different team, owned by a customer who opted out of third-party support access?

Every one of those has to hold. If Priya's role allows ticket access, and she's on the right org's support rotation, but the specific ticket is flagged confidential, she still can't open it. One "no" among three "yes"es is still a "no."

This is the shape of almost every real authorization decision past a toy app: it is not "does this user have permission," singular. It's an **AND of independent scopes**, each answering a narrower question, each pulling from data the server itself trusts — not from anything the client asserted.

The previous lesson taught you to push authorization into the query layer so a query only returns rows the caller may see. This lesson teaches you what goes *into* that filter when the filter needs to reason about more than one axis of "who is this and what do they touch."

## What's actually happening

Go back to lesson 3's policy function. In its simplest form it might have looked like:

```
can(user, action, resource) -> boolean
```

That's the right shape, but it hides a trap: it's tempting to implement `can` as a single flat lookup — "does this user's role include this action" — and stop there. That works for toy apps with one tenant and no resource-level nuance. It breaks the moment you have:

- **Multi-tenancy.** Users belong to an org (or team, or workspace), and most resources belong to exactly one org. A user with the "editor" role should never edit another org's documents just because their role token says "editor" — role is necessary, not sufficient.
- **Resource-level exceptions.** Individual documents get shared outside the default org boundary, marked private within a team, locked by an admin, or assigned to a specific owner who has extra rights over it. Role and org get you to "probably," resource-level facts get you to "actually."
- **Multiple roles or role hierarchies.** A user might be an org admin in one workspace and a plain member in another. "What's my role" isn't even a single fact — it's a fact *scoped to* an org.

The fix is to stop treating "permission" as one boolean and start treating it as a composition of independently-checkable scopes, each of which narrows the space of allowed resources, and the actual decision is their intersection.

```mermaid
flowchart TD
    A["Request: user U wants action A on resource R"] --> B{Role scope:<br/>does U's role permit action A<br/>at all, anywhere?}
    B -- no --> D[DENY]
    B -- yes --> C{Org scope:<br/>does R belong to an org<br/>U is a member of?}
    C -- no --> D
    C -- yes --> E{Resource scope:<br/>does R itself allow this<br/>action for U — ownership,<br/>sharing, resource-level flags?}
    E -- no --> D
    E -- yes --> F[ALLOW]
```

**Each scope is a separate no-vote; any one veto denies the whole request, and all three must pass to reach allow.**

Why three separate checks instead of one combined query? Two reasons, and both matter more as the system grows:

1. **They come from different trust sources and change at different rates.** Role assignments live in an identity/role table and change when someone's job changes. Org membership lives in a membership table and changes when someone joins or leaves a team. Resource-level facts (owner, sharing list, lock flag) live on the resource itself and change per-record, constantly. Bundling all three into one giant conditional means every time one axis's rules change, you're editing a monolith that also encodes the other two axes — and you're one careless edit away from a rule for org-scope leaking into a change meant only for role-scope.

2. **They compose predictably.** AND-of-independent-checks is a shape you can test exhaustively (lesson 9 leans directly on this). A flat "one big rule per role" is not — you can't enumerate "all the ways this could go wrong" because the axes aren't separated, so a test suite can't cover them independently either.

### The three scopes, concretely

**Role scope** answers: *is this class of user, generically, ever allowed to perform this action?* It's the coarsest filter and the cheapest to check — usually a lookup against a small, mostly-static table (roles -> permitted actions). Role scope alone is rarely sufficient, but it's a fast way to short-circuit obviously-denied requests before touching the database for anything more expensive.

**Org scope** answers: *is the resource within the boundary the user is even allowed to reach?* In a multi-tenant system this is almost always "does resource.org_id match one of the orgs this user belongs to." This is the check that prevents cross-tenant data leaks — the SaaS-scale version of IDOR from the last lesson, except instead of "another user's row" it's "another company's entire dataset." Get this one wrong and you don't leak one record, you leak a competitor's whole account.

**Resource scope** answers: *given everything above already passed, does this specific resource carry any fact that changes the answer?* Ownership ("only the ticket's assignee can close it"), sharing ("this doc was explicitly shared with user X outside their normal org access"), and state flags ("this record is locked/archived/under legal hold") all live here. This is the finest-grained and most volatile scope, and it's the one people forget to write tests for because it feels like "just business logic" rather than "authorization."

> **Common misconception:** "If I've already checked org scope, resource scope is redundant — the resource is already in the org, what more is there to check?" Org scope tells you the resource is *reachable*, not that this *particular* user may touch *this particular* resource. A doc can be in the right org and still be private to one team, locked by an admin, or owned by someone who hasn't shared it with this user. Org scope narrows the pool; resource scope decides membership within it. Skipping resource scope because org scope passed is exactly how a support agent, correctly scoped to the right customer, still ends up reading another agent's private notes on that customer's account.

### Where trusted state comes from

Every scope check above says "derived from trusted server state." That phrase is doing real work and is worth pinning down, because it's the difference between composing scopes safely and composing scopes that look safe.

- Role: read from the authenticated session/token claims that the server itself issued (or a role table keyed by the authenticated user id) — never from a role field the client sent in the request body.
- Org: read from a membership table keyed by the authenticated user id — never from an `orgId` the client passed in a header or query param, unless that value is cross-checked against the membership table anyway (in which case the client-passed value is redundant, not authoritative).
- Resource: read from the resource row itself, fetched by the server, using an id the client provided — the id is fine to take from the client (you have to, that's what "which resource" means), but every *fact about* that resource has to come from the database record, not from anything else the client asserted about it.

The pattern across all three: **the client may say *which* thing it wants; it may never say *what is true* about who it is or what that thing is.** That's the same deny-by-default, server-is-the-wall principle from lesson 2, just applied per-axis instead of once globally.

## The workflow (copy this)

1. **Enumerate the scopes that apply to this resource type.** Not every resource needs all three. A purely personal, single-tenant resource (like a user's own profile settings) might only need "is this the authenticated user's own row" — that's resource scope alone. A global admin action might only need role scope. Don't add scopes speculatively; add exactly the ones the data model actually has.
2. **Write each scope as an independent, named function** that takes trusted server state and returns true/false (or, better, returns *why* it failed — see lesson 8 for surfacing that to the client). Resist the urge to inline them into one big conditional.
3. **Compose with AND, and make the composition itself a named thing** — not scattered `if` statements repeated at every call site. One function, `canAccessTicket(user, ticket)`, that calls the three scope checks and ANDs them, living in the one policy module from lesson 3.
4. **Push the composed check into the query layer** (lesson 4), not just the route guard. The org-scope condition in particular should usually become a `WHERE org_id IN (...)` clause on the query itself, not a post-fetch filter — that's what makes the query return only rows the caller may see, rather than fetching everything and throwing some away after the fact.
5. **Test each scope in isolation, then test the composition.** Lesson 9 goes deep on this, but the practical habit starts here: for every resource type, write a fixture matrix that varies role, org membership, and resource ownership independently, so a bug in one axis can't hide behind a coincidentally-correct result on another.

## Produce the artifact

Take one resource type from a system you're building or maintaining (or the ticket example above if you don't have one handy) and write out its scope composition explicitly. A minimal, honest version looks like this:

```
Resource: SupportTicket
Action: view

Role scope:
  user.role in {"support_agent", "support_lead", "org_admin"}

Org scope:
  ticket.org_id in user.assigned_org_ids
  (support_lead and org_admin see all orgs they're assigned to;
   support_agent sees only orgs on their active queue)

Resource scope:
  ticket.confidential == false
  OR user.id == ticket.assigned_agent_id
  OR user.role == "org_admin"

Decision: role_scope AND org_scope AND resource_scope
```

Notice this artifact does three things a single flat rule couldn't: it names each axis, it shows that role scope alone under-specifies "which orgs," and it shows resource scope carrying a real exception (confidential tickets) that neither of the other two axes could express. That's the artifact — a written-down scope table per resource type, checked into the same place your policy code lives, so the code and the documentation can't drift apart from each other.

## Pitfalls

- **Collapsing scopes into one giant conditional.** The moment "can this user see this ticket" becomes a 40-line `if` with role checks, org checks, and resource checks all tangled together, nobody can safely change one axis without risking the other two. Keep them as separate named functions even when the composition is trivial.
- **Trusting a client-supplied org id.** A request that says `?orgId=42` is not evidence the user belongs to org 42 — it's a request to *check* whether they do. This is the multi-tenant version of IDOR, and it's the single most common real-world breach pattern in B2B SaaS: swap the org id in a request and see if the server actually checks membership or just filters cosmetically.
- **Doing org-scope filtering in application code after an unscoped query.** `SELECT * FROM tickets WHERE id = ?` followed by an in-memory check of `ticket.org_id === user.orgId` technically enforces the rule, but it means you fetched a row you had no right to fetch, and it's an easy pattern to accidentally skip in a code path that forgets the check. Put the org condition in the query itself (lesson 4's lesson, applied here).
- **Treating resource scope as "just business logic" that doesn't need the same rigor as role/org checks.** A discount rule ("only the assigned rep can apply a discount over 20%") is authorization even if it feels like a feature requirement. If it decides who can do what to a specific record, it belongs in the policy layer and needs the same test coverage as the other scopes.
- **Assuming role scope alone is enough because "it worked in the demo."** Single-tenant demos and internal tools often don't have an org axis, so role-scope-only code gets written and then copy-pasted into a multi-tenant product where it silently drops the org check. If you're not sure whether a system is single- or multi-tenant today, write the org scope anyway — a no-op org check (`true`) documents the assumption instead of hiding it.
- **Forgetting that "no explicit deny" isn't "allow" across a composition.** Because the composition is an AND, a missing or unimplemented scope check is not neutral — if you forget to write the resource-scope check entirely, the composition silently becomes role AND org, which may be far too permissive. Deny-by-default (lesson 2) applies per-scope, too: an unimplemented scope should fail closed, not be skipped.

## Terms used

- **Scope** — a named, independently-checkable boundary on who may act on what (role, org, resource are the three covered here; some systems add others, like time-of-day or IP-range scopes for especially sensitive actions).
- **Multi-tenancy** — an architecture where one deployed system serves multiple separate customer organizations ("tenants") whose data must never cross.
- **Trusted server state** — data the server itself fetched or derived (session claims, database rows keyed by the authenticated identity) as opposed to values the client asserted in the request.
- **Composition (of checks)** — combining independent boolean checks, here via logical AND, into one decision.
- **Resource-level exception** — a fact recorded on a specific record (ownership, sharing, a lock flag) that overrides what role and org scope alone would suggest.

## Going deeper

- Re-read lesson 4 ("Check at the Query Layer") side by side with this lesson: the AND-of-scopes composition described here is exactly what should compile down into the `WHERE` clause that lesson taught you to push into the query.
- Look at how your own system's role table is structured. If "role" is a single global field on the user record with no per-org dimension, ask whether that's actually true of your product — most B2B products need role-per-org (an "admin" in workspace A being a "member" in workspace B), and that's a data-modeling decision, not just a policy-function decision.
- The companion authorization guide's material on role-based vs. attribute-based access control (RBAC vs. ABAC) is the deeper theory behind why "role scope alone" under-specifies real systems — resource scope is, in effect, an attribute-based check layered on top of a role-based one.

## Check yourself

<details>
<summary>1. Why is "role scope alone" usually insufficient in a multi-tenant product, even if the role table is perfectly correct?</summary>

Answers:

1. Role scope only answers "is this class of user ever allowed to do this action, generically" — it says nothing about *which org's* data the user may touch. A user with an "editor" role in one org has no inherent right to edit a different org's resources; that boundary is enforced by org scope, not role scope. Without org scope, a correct role check can still let a user reach another tenant's data.
</details>

<details>
<summary>2. A request arrives with a header `X-Org-Id: 42`. Is it safe to use that value directly in the org-scope check? Why or why not?</summary>

Answers:

2. No. The header is client-supplied and unverified — a client can set it to any value. The server must instead look up which orgs the authenticated user actually belongs to (from a trusted membership table) and check that the resource's real `org_id` is among them. A client-supplied org id can be used to know *which* org the user claims to be asking about, but never to establish that they belong to it.
</details>

<details>
<summary>3. Why should role, org, and resource scope be written as three separate functions instead of one combined conditional?</summary>

Answers:

3. They come from different trust sources that change at different rates (role/identity data, membership data, per-record resource facts), so bundling them makes every edit to one axis risk breaking another. Separate, named functions are independently testable (you can build a fixture matrix that varies each axis on its own), independently auditable, and composable via a simple AND — which is exactly the shape a test suite and a future reader can verify.
</details>

<details>
<summary>4. A ticket passes role scope and org scope but is marked `confidential`. Should the request be allowed?</summary>

Answers:

4. Not necessarily — it depends on what the resource-scope rule says about confidential tickets (in the worked example, only the assigned agent or an org admin may view a confidential ticket even though role and org scope passed). Because the overall decision is an AND across all three scopes, a single failing scope denies the request regardless of how the other two came out.
</details>

<details>
<summary>5. What does it mean for an authorization decision to "fail closed" when a scope check is missing or unimplemented, and why does it matter here specifically?</summary>

Answers:

5. It means that if a scope isn't implemented yet, the composed decision should default to deny rather than silently evaluating as "true" or being skipped. Because the composition is an AND of scopes, an accidentally-omitted check doesn't leave the system "a little less strict" — it removes an entire veto, so the effective policy becomes whatever the *remaining* scopes allow, which can be far more permissive than intended. This is lesson 2's deny-by-default principle applied at the level of each individual scope, not just the top-level route.
</details>

## TL;DR

- A real permission decision is rarely one check — it's typically the **AND of role scope, org scope, and resource scope**, each answering a narrower question than the last.
- **Role scope**: is this class of user ever allowed to do this action, generically? Cheapest check, least sufficient alone.
- **Org scope**: is the resource within a tenant boundary this user actually belongs to? This is the check that prevents cross-tenant data leaks in multi-tenant systems.
- **Resource scope**: given the above passed, does this specific record carry an exception (ownership, sharing, a lock/confidential flag) that changes the answer?
- Each scope must be derived from **trusted server state** — client-supplied values may say *which* resource or org is meant, never *what is true* about the user's membership or the resource's facts.
- Write each scope as an **independent, named, testable function**; compose them with AND in one policy function; push that composition into the **query layer**, not a post-fetch filter.
- A missing or unimplemented scope should **fail closed** — an unwritten check is not a neutral no-op, it's a silent grant of everything the remaining scopes allow.
- Document the composition per resource type as a **written scope table** — it doubles as the test-fixture matrix the next lesson builds on.
