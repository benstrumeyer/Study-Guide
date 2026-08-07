# Authorization — RBAC, ABAC & Policy-as-Code: A Standalone Mini-Course

Authorization is the part of security that looks correct right up until it isn't. A logged-in user sees their own data, the demo passes, and the bug — the endpoint where the check was never wired in, the tenant filter a junior dropped, the `role` field the client was allowed to set — stays invisible until someone finds it, usually the hard way. This lesson climbs ten levels: from the foundational split between "who are you" and "what can you do," through the models that answer "what can you do" (RBAC, ABAC, ReBAC), through the attacks that exploit the gaps between policy and enforcement (IDOR, privilege escalation, cross-tenant leaks), and up to policy-as-code and full authorization architecture with auditability. Each level depends on the ones below it — the mental habits from level 1 ("never trust the client") are still exactly what you're checking for at level 10, just at architectural scale.

By the end you'll be able to: separate authentication from authorization correctly in any request lifecycle; design RBAC permission systems that don't explode; reason about what a token can and cannot promise; find and fix IDOR and privilege-escalation bugs; design ABAC policies for contextual rules RBAC can't express; build tenant isolation that can't be forgotten; externalize authorization decisions into testable policy-as-code; and architect a whole system's authorization model so it can be explained to an auditor.

**How to use this lesson:** Read it top to bottom once for the full arc, then treat each level's "Prove it" line as a checklist item — the fastest way to actually learn this is to do the exercise against a real system you know, not just read the explanation. Ask questions out loud as you go; each level builds vocabulary the next level assumes you have.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Cleanly separate authentication ("who are you") from authorization ("what can you do") |
| 2 | Beginner | Know the client is untrusted; enforcement lives on the server, always |
| 3 | Novice | Design RBAC: roles bundle permissions; checks ask for permissions, not role names |
| 4 | Novice | Read what a token actually carries; know claims and scopes go stale |
| 5 | Intermediate | Check authorization on the specific object, not just the action type (defeat IDOR) |
| 6 | Intermediate | Design ABAC: compute decisions from subject/resource/action/environment attributes |
| 7 | Advanced | Think like an attacker about the enforcement gap; find privilege escalation vectors |
| 8 | Advanced | Design multi-tenant isolation as a structural invariant, not a habit |
| 9 | Expert | Externalize authorization into policy-as-code: separate decision from enforcement |
| 10 | Master | Architect the whole system: model fit by domain shape, plus full auditability |

---

## Level 1 — Authentication vs Authorization

**Capability:** Cleanly separate "who are you?" from "what are you allowed to do?" and never conflate them.

Authentication answers "who are you?" — it verifies a credential and produces a trustworthy identity, called a **subject** or **principal**. Authorization answers a completely different question, asked *after*: "given that we know who you are, are you allowed to do *this specific thing* to *this specific resource*?" A valid login is a passport, not a key — it proves identity at the border and grants entry to nothing specific. Treating "is logged in" as "is allowed" is the single most common beginner bug, and it's how a perfectly authenticated user ends up reading another customer's invoices.

Trace a request lifecycle: a credential arrives (untrusted input), authentication middleware validates it and attaches a trustworthy subject to the request context — if that fails, return **401 Unauthorized** ("I don't know who you are"). The handler now has an identity but zero permission established. It must run a separate authorization check — a role check, an ownership check, a policy evaluation — before touching any data or side effect. If that check fails, return **403 Forbidden** ("I know exactly who you are, and you can't do this"). These two codes are not interchangeable: 401 tells a client to re-authenticate; 403 means re-authentication will never fix anything, because the problem is permission, not identity. Collapsing them (or worse, hiding both behind a blanket 401 or 404) breaks client retry logic and muddies audits.

```mermaid
sequenceDiagram
    participant C as Client
    participant AuthN as Authentication (middleware)
    participant H as Handler / Authorization check
    participant D as Data

    C->>AuthN: Request + credential
    alt credential invalid
        AuthN-->>C: 401 Unauthorized
    else credential valid
        AuthN->>H: subject attached to context
        H->>H: run separate authorization check
        alt not permitted
            H-->>C: 403 Forbidden
        else permitted
            H->>D: perform action
            D-->>H: result
            H-->>C: 200 OK
        end
    end
```
**A valid credential only earns you past authentication (401 territory) — a second, separate check still has to grant the specific action (403 territory) before anything touches data.**

Authorization is a spectrum, not a toggle: coarse ("any logged-in user," safe only when the underlying data is already scoped to the requester), role-based ("this role can perform this action type," e.g. "only editors can publish"), and resource-level ("this subject can act on this specific object," which needs the data loaded before it can be checked). A well-built endpoint often chains all three. Note too that this holds regardless of mechanism — session cookies or JWTs, the authn/authz sequence is identical; tokens just add a wrinkle (claims can go stale) covered at level 4.

**Prove it:** Take one endpoint you've written. Mark the exact line where identity is established and the exact line(s) where permission is checked. If you can't find a distinct authorization line, write down precisely what's missing.

---

## Level 2 — The Server Decides, Always

**Capability:** Internalize that the client is untrusted and every authorization decision must be enforced server-side.

Every value arriving from the client — the resource ID in the URL, JSON body fields, headers, and especially anything that looks like `role`, `isAdmin`, `tenantId`, `userId` — is attacker-controlled input. Front-end authorization (a hidden button, a disabled menu, a route guard) is a usability feature, not a security control, because an attacker never uses your UI; they open DevTools, watch the network tab, then replay and modify the raw HTTP requests directly with `curl` or Postman. Hiding a Delete button proves nothing about whether `DELETE /things/42` is actually protected on the server.

The clean mental model: **trusted state** is anything the server derived itself from a source it controls — a session lookup, a database query keyed by the verified subject, a validated token's claims. **Untrusted input** is anything the client sent — URL params, body fields, headers, cookies (even a JWT is untrusted until its signature, issuer, audience, and expiry are verified). Authorization decisions must be derived *entirely* from trusted state; the client's opinion of its own permissions is never an input to that decision. This is the **re-derivation principle**: the server re-derives what a subject is allowed to do from its own data, fresh, on every request — which is also the only way revocation actually works, since a client-supplied claim about itself can't be revoked by the server at all.

Defense in depth means every layer — hiding a button, disabling an input, a route guard — adds friction and reduces confused legitimate users, but only the server-side check is load-bearing for security; a locked display case with a broken stockroom door is still broken. And an unguessable URL (a UUID) is obfuscation, not authorization: it raises the cost of finding a resource ID but enforces nothing once that ID is known — and IDs leak constantly through logs, referrers, and shared links. The authorization check must run *before* any side effect (reads, writes, emails), never after.

**Prove it:** Find one place where authorization is enforced only in the UI. Write the raw HTTP request that bypasses it, and specify the exact server-side check (with its trusted-state source) that must exist to actually stop it.

---

## Level 3 — RBAC: Roles, Permissions, and the Grant

**Capability:** Design a basic Role-Based Access Control model, and check permissions rather than role names.

RBAC is the workhorse model: `User —assigned→ Role —carries→ Permission`. A **role** is a named bundle of permissions for humans to assign (`editor`, `admin`) — it has no intrinsic power of its own. A **permission** is the fine-grained capability the code actually checks, best named as a `verb:resource` pair (`article:publish`, `invoice:approve`). The central discipline, violated constantly in real codebases: **check permissions at the decision point, never role names.** `if user.role == "admin"` scatters policy across the codebase — it inverts the model (the role name is a convenience label for assigning humans, the permission is the actual capability) and breaks the moment you add a second role that should also qualify. The fix is one centralized function, `has_permission(user, "invoice:approve")`, that walks user → roles → permissions and returns a boolean; every check in the app calls it.

Users are assigned one or more roles; their effective permissions are the union across all roles (adding a role only expands capability, never reduces it — reducing means removing a role). Deny-by-default governs the whole model: absence of a permission resolves unambiguously to denied, and any error path in the permission-lookup function must also fail closed (return `false`), never fail open. This aligns with **least privilege** — grant exactly what's needed, no more.

```mermaid
flowchart LR
    U[User: Alice] -->|assigned| R1[Role: editor]
    U -->|assigned| R2[Role: reviewer]
    R1 -->|carries| P1[Permission: article:publish]
    R1 -->|carries| P2[Permission: article:edit]
    R2 -->|carries| P3[Permission: article:approve]
```
**Checks should ask "does Alice hold `article:publish`?" — never "is Alice's role `editor`?" — because the permission, not the role name, is the actual capability.**

RBAC's strength is auditability: "who can approve invoices?" is a plain graph query — find every role carrying that permission, then every user in those roles — no runtime evaluation needed, which is why access reviews (periodic certification that each user's roles are still justified) work cleanly under RBAC. Its characteristic failure is **role explosion**: every contextual exception ("editors, but only in marketing, on weekdays") spawns a new role until the role catalog balloons past comprehension. Watch for the tells — roles encoding data ownership (`project-99-viewer`) or environment conditions (`editor-daytime`) — these are attributes trying to squeeze through a role-shaped hole, and they're exactly the pressure that motivates ABAC at level 6. For a bounded domain with clear job functions, though, RBAC is often the right, sufficient, and most auditable answer.

**Prove it:** Enumerate a small app's full permission list (verb:resource pairs), define three to five roles as bundles, assign sample users, and write one check at the permission level.

---

## Level 4 — Claims, Scopes, and the Token's Limits

**Capability:** Read what an access token actually carries, and reason about staleness.

A token is a signed, portable statement about identity and context — a snapshot, accurate when issued, potentially stale by the time it's used. It carries **claims**: `sub` (subject/user id), `iss` (issuer, who signed it), `aud` (audience — which service it's meant for), `exp`/`iat` (expiry/issued-at), plus private claims like `roles`, `scope`, `tenant_id`. Before trusting *any* claim, the receiving service must run **token validation** in order: verify the signature (proves the issuer signed it and it wasn't tampered with), check the issuer is trusted, check the audience matches this service (a token for Service A must not be accepted by Service B — a subtle, commonly-missed check), check expiry. Skipping straight to reading the payload before verification is one of the most consequential mistakes in this whole domain. *(Verify specific validation library behavior against current docs — details vary by ecosystem.)*

Two claims deserve special care. **Scopes** are not permissions. A permission belongs to the *user* ("what can Alice do at all"); a scope belongs to a *delegation* ("what did Alice let this third-party app do on her behalf"). Scopes can only narrow access, never widen it beyond the user's own permission — the correct effective access is the intersection of `user_permissions` and `requested_scopes`, and checking only one side is a real vulnerability (an app requesting a broad scope from an unsuspecting user, or a user's underlying permission having been revoked while a wide-scope token is still live).

The deeper structural issue is the **snapshot problem**: embedding roles/permissions/tenant-id directly in a token is fast (no DB call) but goes stale the instant reality changes underneath it — a revoked admin role, a suspended account, a user who switched teams. Looking authorization data up fresh on every request stays current but adds latency and a hard dependency. Neither pole is universally correct; it's an explicit engineering tradeoff based on how fast revocation must take effect and what a stale grant would cost. A common middle ground: short-lived access tokens (minutes) plus longer-lived, server-held **refresh tokens** that re-fetch fresh claims on renewal, shrinking the staleness window without a per-request lookup. Never put secrets, large blobs, or sensitive PII in a token — it's signed (tamper-evident) but not encrypted (anyone can decode the payload).

**Prove it:** Decode a sample token, annotate every claim (origin + what breaks if stale) for at least two claims, and state — with rationale — whether your system embeds or freshly looks up each authz-relevant claim.

---

## Level 5 — Resource-Level Authorization and IDOR

**Capability:** Move from "may this user perform this action type" to "may this user perform it on *this specific object*."

RBAC (level 3) tells you a user may *generally* read orders. It says nothing about whether they may read order #123, which belongs to someone else. That gap is where **IDOR (Insecure Direct Object Reference)** lives: authentication passes, the role check passes (`order:read` — action-type authorization), the code fetches `/orders/123` by ID and returns it — and nobody ever checked that row belongs to the caller (object-level authorization, the missing third layer). This is one of the most common and damaging real bugs precisely because it looks complete on review: the query succeeds, the response looks right, nothing crashes. The gap is an absence, not an error.

The fix is a mandatory **ownership check** after the object is loaded and before it's returned or mutated: `raise Forbidden unless order.customer_id == current_user.id`. Note the order of operations — you must load the record to know who owns it, so the check can't be pushed entirely into upstream middleware; it lives with the data access. **Unguessable IDs (UUIDs) are obfuscation, not authorization** — they raise the cost of *guessing* an ID but enforce nothing once an ID is *known*, and IDs leak everywhere: URLs in logs and referrers, API responses that reveal related object IDs, shared links, webhook payloads, even error messages. Obfuscation is a speed bump; authorization is the gate — don't confuse the two.

The check spectrum runs from no check (full IDOR), through obscured-IDs-only (still no check), ownership check (single-field comparison), membership check (caller belongs to a group authorized on the object), to relationship/sharing check (a table expressing arbitrary "X granted Y access") — the last being the doorway to ABAC. IDOR is the primary engine of **horizontal escalation** (a peer touching another peer's data at the same privilege level) as distinct from **vertical escalation** (gaining a higher tier), which is covered at level 7. Two structural pitfalls recur: the check exists on `GET` but not on `PUT`/`DELETE` (fix: a shared before-filter covering all methods, not per-method duplication that will eventually be skipped); and the check exists on the parent resource but not on sub-resources reachable by their own IDs (`/shipments/:id` forgetting to verify the parent order's ownership). Also watch the 403-vs-404 tradeoff: returning 403 confirms a resource exists to someone not authorized to know that; 404 hides it, at some cost to legitimate debugging.

**Prove it:** Audit all "by-ID" endpoints for one resource; write the ownership/relationship check that authorizes each specific object; find at least one IDOR relying on the role check alone, and fix it.

---

## Level 6 — ABAC: Attributes, Context, and Conditions

**Capability:** Compute decisions from attributes of subject, resource, action, and environment rather than static role membership.

ABAC evaluates a rule over four namespaces every time: **subject attributes** (department, clearance, approval limit — note a role is really just one attribute among these, and ABAC encourages reaching underneath the role label to the facts it was proxying), **resource attributes** (owner, amount, classification, status), **action attributes** (read vs. bulk-export are different even if both are "read" at the API layer), and **environment attributes** (time of day, IP, business-hours flag — context independent of subject or resource). A canonical rule RBAC can't express cleanly: "a manager may approve an expense only if it's under their personal limit and belongs to their own department, during business hours." Encoding that in RBAC needs a role per department-per-limit combination; in ABAC it's one condition reading four attributes: `subject.role == "manager" AND resource.department == subject.department AND resource.amount <= subject.approval_limit AND environment.is_business_hours`.

Think of RBAC-to-ABAC as a spectrum, not a binary switch: pure RBAC (every condition baked into role assignment, maximally auditable, brittle under dynamic conditions) → RBAC-plus-attribute-guards (most common in production: roles for coarse capability, attributes for contextual gates) → full ABAC (roles become just one attribute among many, maximally expressive, hardest to audit). The cost of ABAC's power is real: auditability erodes ("who can approve invoice #8842 right now?" no longer has a static answer — it depends on live attribute values), and testability gets harder (the input space is the Cartesian product of every attribute combination; you can't enumerate it, so you write **boundary tests** instead — exact-threshold grants, one-unit-over denies, cross-attribute-mismatch denies).

The most dangerous failure mode is the **silent overgrant**: a condition one predicate too weak (checking `organization_id` but forgetting `team_id`) quietly grants a much wider set of access than intended, and — unlike RBAC's loud failure (forgot to assign a role → user complains) — nothing looks suspicious in an access review, because there's no role to inspect, just under-specified policy text. Attribute sourcing matters as much as the condition itself: attributes embedded in a token are fast but stale (level-4 problem, amplified — a stale approval-limit claim after a demotion is worse than a stale role); attributes looked up live are current but add latency and a dependency; and the most dangerous source of all is trusting an attribute value supplied by the request itself (`resource.owner` read from a client field rather than fetched server-side) — attribute values must come from trusted, server-side sources, never the caller. As ABAC rules accumulate, the natural evolution is to centralize evaluation into a dedicated **Policy Decision Point (PDP)**, with application code as a thin **Policy Enforcement Point (PEP)** that gathers attributes, asks, and enforces — the architecture that policy-as-code (level 9) formalizes.

**Prove it:** Take one rule RBAC can't express cleanly, write it as an ABAC policy naming all four attribute namespaces and their sources, then write two boundary test cases (a grant and a deny) at the exact threshold.

---

## Level 7 — Privilege Escalation and the Enforcement Gap

**Capability:** Think adversarially about the distance between designed policy and actually-executing enforcement.

A policy is only as good as its weakest enforcement point. **Vertical escalation** is gaining a categorically higher tier (a regular user becoming admin) — usually a broken role model or a skipped check. **Horizontal escalation** is acting as a peer against another peer's resources at the *same* tier — usually a broken resource-level check (this is IDOR from level 5, viewed as an attack family). Five vectors recur constantly:

**Mass assignment** — a server binds an entire client payload directly to a model (`user.update(request.body)`); if the model has a `role` or `is_admin` field and nothing filters the binding, the caller sets it themselves. The fix is **allow-listing** (explicitly enumerate permitted fields, reject everything else) — never block-listing, which fails silently the moment a new sensitive field is added and someone forgets to add it to the deny list.

**The unchecked new endpoint** — a route added after the "we have middleware, we're covered" assumption was made, but the middleware doesn't actually apply to it (a new port, a feature-flagged path tested with a different stack, an admin API excluded "to simplify internal use"). The defense isn't trusting the belief that enforcement is everywhere — it's proving it, per entry point.

**Trusting client-supplied identity** — reading `tenantId` or `userId` from a query param, body field, or a header passed through by an intermediate service, and using it to scope a query without verifying the caller is actually entitled to act as that entity. Identity must always be derived from trusted state (a verified token, a session lookup), never a plain field any caller or intermediary can set.

**Confused deputy** — a privileged component (a payment processor, a mailer, a job scheduler) acts on behalf of a less-privileged caller without re-validating whether that caller is authorized for the specific action; the deputy "owns" the privilege but was tricked about who it's really acting for. Fix: re-validate identity and permission at every service boundary, not just at the outermost edge.

**TOCTOU (time-of-check-to-time-of-use)** — the world changes between when a check runs and when the privileged action executes (a subscription lapses mid-export; an ownership transfer happens between a check and a mutation). Hard to close generally; usually needs re-validation at the point of effect, or binding the check to the exact state it was evaluated against.

The structural skill underlying all five is **entry point enumeration**: for one sensitive operation, list *every* code path that can trigger it — not just UI-reachable routes, but every HTTP route/RPC/GraphQL resolver, background jobs, message consumers, cron tasks, admin CLI scripts, webhook handlers, DB triggers. For each, document what identity is established and from where, what permission is checked and where in the stack, and what happens on failure (fail-open or fail-closed?). An entry point you can't fully document — where you'd have to say "I assume the middleware handles it" — is a candidate gap until proven otherwise. This is the shift from level 2's *belief* ("the server decides") to level 7's *proof* (trace every path and confirm it).

**Prove it:** Enumerate every entry point to one sensitive operation with the enforcement each passes through; find one real gap (a mass-assignable field, an unchecked path, a trusted client ID) and close it, with a test proving the closure.

---

## Level 8 — Multi-Tenant Isolation

**Capability:** Design tenant isolation as an unbypassable invariant, not a habit any individual query author remembers.

In a multi-tenant system, the worst authorization failure is **cross-tenant leakage** — a query missing `WHERE tenant_id = ?` returns rows belonging to a different customer, silently, with no crash and no error, just the wrong data on screen. Relying on every engineer to remember the filter fails for structural reasons: new hires don't know the convention, copy-pasted queries drop the clause "because it doesn't apply here," admin scripts and background jobs are assumed exempt because they're "not customer facing," and code review rarely catches one missing clause buried in a 200-line diff. If your tenancy model requires every query author to remember a filter, you don't have a tenancy model — you have a prayer.

Three physical isolation strategies trade blast radius against cost: **separate database per tenant** (zero cross-tenant exposure from application bugs; high operational overhead — migrations and connection pooling multiply with tenant count; justified for regulated industries), **separate schema per tenant** (a bad query at least fails loudly rather than leaking silently; medium cost), and **shared table with a tenant discriminator column** (cheapest and most common; blast radius is total — one bad query exposes everyone — so the discriminator must be enforced at a layer that cannot be bypassed). The enforcement spectrum, fragile to structural: manual per-query filtering (zero real enforcement) → ORM default scopes (centralized but has an "unscoped" escape hatch developers will eventually use) → a **scoped data-access layer** that's initialized with tenant context and is the *only* path to the database from business logic, so there's no bypass surface → database **row-level security**, where the database itself silently appends the tenant predicate to every query regardless of what SQL the application sends, enforced below the application's trust boundary entirely.

Just as identity in level 7 must come from trusted state, so must **tenant context**: never from a client-supplied `tenantId` parameter or header, always derived from a validated token claim or a server-side session, with the server independently verifying (against its own membership store) that the authenticated user actually belongs to whatever tenant is in play — even for users who legitimately belong to multiple tenants and switch between them. Tenant scope and object-level ownership (level 5) compose rather than substitute: owning an object is meaningless if that object belongs to a different tenant, so the tenant filter should run first (structurally, at the DAL) and the ownership check runs on top of the already-scoped result — if your ownership-check code path accepts a raw unscoped object ID, you've reintroduced an IDOR underneath your tenant filter. The design target is **default-safe**: a brand-new engineer who's never heard of your tenancy model, using your standard patterns, should still get correctly-scoped results, because the scoping lives in a layer beneath them, not in their memory. Watch cache keys too — a cached query result keyed without the tenant ID serves one tenant's data to another — and background jobs, which must serialize the tenant ID into the job payload at enqueue time (never rely on ambient worker-process state, which can bleed between jobs).

**Prove it:** Pick a tenancy strategy for one data store and justify it by blast radius and cost; show the layer where the tenant filter cannot be forgotten; trace one real request proving tenant context came from trusted state, not the client.

---

## Level 9 — Policy-as-Code: Externalizing the Decision

**Capability:** Separate the authorization *decision* from its *enforcement*, expressed as a versioned, testable artifact.

Once RBAC, ABAC, ownership checks, and tenant scoping are all scattered across services as hand-written `if` statements, nobody can answer "who can do what" without reading a thousand lines of business logic, and every policy change risks being applied inconsistently across call sites. Policy-as-code pulls the rules out into a dedicated file (in a language like OPA's **Rego** or Amazon's **Cedar**) that's committed to source control, reviewed in PRs, and tested in CI like any other code. *(Verify current Rego/Cedar syntax and API behavior against up-to-date docs — the concepts here are stable, the syntax details are not.)*

The architecture splits into two roles. The **Policy Decision Point (PDP)** receives a structured query — subject, action, resource, environment — and returns allow/deny; it knows nothing about HTTP and enforces nothing itself, it only judges. The **Policy Enforcement Point (PEP)** lives in application code and does exactly three things: gather the inputs the PDP needs, ask the PDP, and act unconditionally on the answer (if deny, return 403; if the PDP is unreachable and you're fail-closed, also return 403 — never treat a failed PDP call as an implicit allow). This decision/enforcement split matters because the two concerns have different audiences and rates of change: policy is a security/business concern reviewable by non-engineers reading a declarative file; enforcement is a software-engineering concern about routing and status codes. Mixing them means neither group can do their job well.

```mermaid
sequenceDiagram
    participant App as Application (PEP)
    participant PDP as Policy Decision Point
    participant Store as Policy Store

    App->>App: gather subject, action, resource, environment
    App->>PDP: evaluate(subject, action, resource, environment)
    PDP->>Store: load current policy version
    Store-->>PDP: policy rules
    PDP-->>App: allow / deny
    alt deny, or PDP unreachable (fail-closed)
        App-->>App: return 403
    else allow
        App-->>App: perform action
    end
```
**The PEP never decides — it only gathers inputs, asks the PDP, and enforces the answer, including treating an unreachable PDP as a deny.**

The deployment choice is the central architectural tradeoff. A **centralized PDP service** gives every service the same policy version simultaneously and a single, complete audit trail, and decouples policy deploys from app deploys — at the cost of a network hop per decision and a hard dependency in the request's critical path. An **embedded policy engine** (in-process or as a **sidecar**) evaluates locally with no network hop and no single point of failure, at the cost of needing policy bundles synced to every instance (with a drift window while that propagates) and harder-to-aggregate audit logs. Most mature systems land on a **hybrid**: an embedded engine that periodically syncs its policy bundle from a central store, giving low-latency local decisions with a centralized source of truth.

The hardest *practical* problem isn't the policy language — it's feeding the PDP the right attributes cheaply without turning every decision into an N-call bottleneck. Mitigations: embed stable, low-risk attributes (role, tenant) in the token so the PEP already has them; enrich attributes at the PEP (which already has the in-flight request context) rather than making the PDP reach out for data mid-evaluation; cache resource attributes with a short TTL where safe; and design policies around attributes you already have rather than inventing new expensive lookups. The payoff: a security review becomes a code review of the policy file; policy tests (allow/deny/edge cases) run in CI and block a merge that would silently widen access; rollback is a git revert; and some engines can return an evaluation trace, turning "why was I denied?" into an answerable question.

**Prove it:** Express one real authorization rule as a standalone policy artifact with the decision split from the enforcement call site; write three tests (allow, deny, edge); state whether you'd run it centralized or embedded, with the tradeoff that drove the choice.

---

## Level 10 — Authorization Architecture, Auditability, and Model Fit

**Capability:** Treat authorization as a system-wide architectural concern chosen by domain shape, and built to be proven after the fact.

The first master-level judgment is picking models by **domain shape**, not by familiarity. **RBAC** fits flat, job-function capability where the role set is small and stable and an auditor can sign a role-permission matrix. **ABAC** fits domains where the right answer depends on runtime conditions — time, classification, account state — that can't be pre-baked into a static assignment. **ReBAC** (relationship-based, the Zanzibar pattern from Google's paper: access decided by graph reachability over stored `(subject, relation, object)` tuples) fits domains that are fundamentally object graphs and sharing hierarchies — folders containing documents, teams nested in orgs, "can view because a parent was shared with my group." Real systems blend all three *deliberately*: name explicitly which model governs which concern ("admin console is RBAC," "document sharing is ReBAC," "export gets an ABAC overlay requiring a trusted network"), and route every decision from every model through the same unified audit trail. The failure mode to avoid is *accidental* blending — minting a role per resource instance (secretly simulating ReBAC badly with RBAC), or writing ABAC conditions that traverse an object graph inline (a sign the relationship logic belongs in a proper ReBAC store instead).

The second concern is **auditability designed in from the start**, with three parts. **Explainable decisions**: every allow/deny should be reconstructable as a plain sentence — "allowed because user alice holds role X which grants Y; no ABAC restriction applied" — which means the decision log entry must capture not just the verdict but the policy rule or role grant that produced it and the attribute values evaluated at that moment, because the current state of the system is not a substitute for a historical snapshot. **Logged grants and revokes**: every change to who has what access is itself a tamper-evident log event, separate from the decision log, together giving you a complete reconstructable history. **Periodic access review / certification**: standing access accumulates by default (a temporary project role that outlives the project); a scheduled review where designated owners certify or revoke each grant is the only thing that keeps least privilege true over time rather than just at grant time.

Around this sit four durable principles, and the master's job is making each one *structural* rather than a slogan. **Least privilege** — enforceable only if you can enumerate what a task actually needs and compare it against what's granted; roles defined by need, not copied from a senior teammate's account, with TTLs on temporary elevation. **Separation of duties** — no single principal completes a sensitive transaction alone (one approves, a different one executes); enforced in the workflow layer (holding state until a second, distinct principal authorizes), not just asserted in policy text. **Break-glass access** — an emergency path that bypasses normal checks but is never quiet: it alerts immediately, expires automatically, and is reviewed post-hoc every time; if it's used routinely, that's a sign the normal access model is too restrictive, not that break-glass should become normal. **Grant/revoke lifecycle** — access has a full lifecycle (request → approve → provision → use → review → revoke), and the revoke half must be as reliable as the grant half, or access drifts upward forever.

Finally, **policy tests in CI** are the mechanism that keeps all of this true over time rather than just at design time: known-allow, known-deny, boundary, and regression cases, with the single highest-risk rule in the system gated as a required CI check that blocks any merge silently widening access. The deliverable at this level isn't a clever rule — it's a one-page architecture that names which model governs which concern and why, defines the audit-log schema, and specifies exactly how least privilege, separation of duties, and break-glass are enforced structurally, such that a stranger auditor could read it and get a correct, defensible answer to "why was this allowed?" without touching a debugger.

**Prove it:** Write a one-page authorization architecture for one real system — model choice per concern justified by domain shape, the audit-log entry schema for a decision, how least privilege/separation-of-duties/break-glass are enforced, and one policy test you'd gate deploys on.

---

## Glossary

- **401 Unauthorized** — the request lacks valid credentials; the server doesn't know who's asking. Despite the name, an authentication failure, not an authorization one.
- **403 Forbidden** — the server knows exactly who you are and has decided you can't do this. The canonical authorization-failure response.
- **ABAC** — decisions computed from attributes of subject, resource, action, and environment. More expressive than RBAC, harder to audit.
- **Access review / certification** — periodic human confirmation that a user's current access is still justified; revoking anything no longer needed.
- **Access token** — a short-lived signed credential (often a JWT) carrying claims a service can read without a callback to the issuer.
- **Action** — the operation a subject attempts on a resource (read/write/delete/approve).
- **Allow-listing** — enumerating every permitted value and rejecting everything else by default; the safer counterpart to block-listing.
- **Attribute** — a property of subject/resource/action/environment a policy can evaluate.
- **Audience (`aud`)** — the token claim naming the intended recipient service; must be checked so tokens can't be replayed across services.
- **Audit log** — an append-only, tamper-evident record of authorization decisions and sensitive actions.
- **Authentication** — verifying identity; "who are you?"
- **Authorization** — deciding what an authenticated identity may do; always follows authentication.
- **Blast radius** — the maximum harm if a credential, role, or component is compromised.
- **Break-glass access** — an emergency escalation path that bypasses normal controls; must be loud, time-bounded, and reviewed.
- **Cedar** — AWS's open-source policy language/engine, designed to be human-readable and statically analyzable.
- **CI gate** — an automated check (including policy tests) that blocks a merge or deploy on failure.
- **Claim** — a key-value assertion inside a token, trusted only as far as the signature and freshness are trusted.
- **Client-side enforcement** — authorization logic running in the browser/app; cosmetic only, never the sole enforcement point.
- **Condition** — a predicate in an ABAC/policy rule that must be true for an allow.
- **Confused deputy** — a less-privileged caller tricking a privileged service into acting on its behalf.
- **Cross-tenant leakage** — one tenant's data becoming visible to another; the primary catastrophic multi-tenant bug.
- **Decision/enforcement split** — separating the PDP (evaluates policy) from the PEP (acts on the decision).
- **Defense in depth** — layering independent checks so no single bypass causes total failure.
- **Delegation** — granting a principal authority to act on behalf of another, typically within limits (OAuth).
- **Deny-by-default** — access denied unless explicitly allowed; the safe starting posture.
- **Embedded authorization** — policy logic baked into application if-statements rather than an external engine.
- **Enforcement gap** — the difference between where authorization should be checked and where it actually is.
- **Entry point enumeration** — systematically listing every route/job/handler that can trigger a sensitive operation.
- **Environment attribute** — request-context properties independent of subject/resource (time, IP, alert level).
- **Explainable decision** — a decision traceable to a specific rule, the attribute values that triggered it, and its owner.
- **Fail-closed** — deny access when the check itself fails or is unavailable; the safe default.
- **Fail-open** — grant access when the check fails; almost always a bug.
- **Grant** — assigning a permission or role to a principal; should be logged and minimal.
- **Horizontal escalation** — a user accessing another peer's data at the same privilege level (IDOR's signature pattern).
- **IDOR (Insecure Direct Object Reference)** — acting on a client-supplied object ID without verifying the caller is authorized for that specific object.
- **Issuer (`iss`)** — the claim naming the identity provider that signed the token; must be checked against a trusted allowlist.
- **Least privilege** — every principal holds exactly the permissions needed, no more.
- **Mass assignment** — binding an entire client payload to a data model, letting unprivileged fields (`role`, `is_admin`) be set.
- **Multi-tenancy** — one running instance serving multiple distinct customers with strict data isolation between them.
- **OAuth** — a delegation framework letting an app act on a user's behalf via scoped access tokens.
- **Object-level / resource-level authorization** — verifying access to this specific instance, not just the resource type.
- **OPA (Open Policy Agent)** — an open-source policy engine evaluating Rego; a PDP embeddable as a library or sidecar.
- **Ownership check** — verifying the caller is the owner (or authorized accessor) of the target resource.
- **Permission** — a discrete capability (`invoice:read`); roles bundle permissions, checks ask for permissions.
- **Policy** — a declarative statement of who may do what under which conditions; in policy-as-code, a versioned text artifact.
- **Policy Decision Point (PDP)** — evaluates a policy against a request; returns allow/deny.
- **Policy Enforcement Point (PEP)** — intercepts a request, calls the PDP, and enforces the response.
- **Policy testing** — automated allow/deny/edge tests for (subject, action, resource, context) tuples, run in CI.
- **Policy-as-code** — expressing authorization rules as versioned, machine-readable, testable text rather than hard-coded logic.
- **Principal** — any entity (user, service account, API key, role) that can be granted permissions.
- **Privilege escalation** — gaining more access than granted; vertical (higher tier) or horizontal (peer data).
- **RBAC** — permissions bundled into roles, roles assigned to users; checks ask whether a role carries a permission.
- **ReBAC** — access determined by a graph of relationships between subjects and resources; Zanzibar is the reference implementation.
- **Refresh token** — a longer-lived credential used to obtain a new access token without re-authenticating.
- **Rego** — OPA's declarative policy language.
- **Relationship check** — traversing ownership/membership/sharing relationships to determine access; the ReBAC mechanism.
- **Resource** — the thing being accessed (a row, endpoint, file, service).
- **Revoke** — removing a permission, role, or token from a principal; must be prompt for compromised credentials.
- **Role** — a named bundle of permissions representing a job function.
- **Role explosion** — pathological role-catalog growth as every edge case spawns a new role.
- **Row-level security** — a database feature filtering query results by session identity/attributes, structurally preventing cross-tenant reads.
- **Scope** — an OAuth string naming a coarse permission bundle a client app may use; narrows delegated access, never widens the user's own.
- **Scoped data-access layer** — a repository that always injects the tenant/discriminator filter, making an unscoped query structurally impossible.
- **Separation of duties** — sensitive operations require multiple distinct principals, so no single actor can complete them alone.
- **Server-side enforcement** — authorization checks the caller cannot observe or bypass; the only enforcement that matters.
- **Signature verification** — cryptographically confirming a token's issuer and integrity; must happen before trusting any claim.
- **Sidecar** — a proxy process alongside an app that enforces policy centrally without modifying app code.
- **Snapshot (token snapshot)** — the claims embedded at issuance; may not reflect later permission changes.
- **Stale claim** — a claim accurate at issuance but no longer accurate now.
- **Subject** — the entity making a request, whose identity and attributes are evaluated.
- **Tenant / tenant discriminator / tenant isolation** — a distinct customer sharing infrastructure; the column scoping its rows; the property that no tenant can reach another's data.
- **TOCTOU** — a race where the conditions justifying a check change before the checked action actually executes.
- **Token validation** — the full pre-trust sequence: signature, issuer, audience, expiry.
- **Trusted state** — data whose integrity the server itself guarantees (session, DB, verified claim), as opposed to untrusted input.
- **Untrusted input** — any caller-supplied data (URL, body, headers) that must never drive an authorization decision unvalidated.
- **Vertical escalation** — gaining a categorically higher privilege tier than granted.
- **verb:resource permission** — the naming convention pairing an action with a resource type (`invoice:approve`).
- **Zanzibar** — Google's relationship-graph authorization system; the reference architecture for ReBAC (see also SpiceDB, OpenFGA).
