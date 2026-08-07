# Lesson 7 — Privilege Escalation and the Enforcement Gap

> **Your policy is perfect. The one endpoint nobody wired the check into is where you get owned.**

**Tier:** Advanced  ·  **Lesson handle:** An enumeration of every entry point to one sensitive operation with the enforcement each passes through, and one closed gap (mass-assignable field, unchecked path, or trusted client ID).

---

## Intuition

Picture a medieval fortress. The architects spent years designing the front gate: a portcullis, a drawbridge, a murder hole, guards checking papers at every shift change. The design document is meticulous. The gate is, genuinely, impenetrable.

Around the back, a maintenance door leads into the kitchen. It was added late in construction, after the security spec was written, and someone propped it open one afternoon to carry in grain sacks. Nobody put a guard there because the gate design said "all entry points secured." The gate is still perfect. The fortress fell through the kitchen door.

This is the enforcement gap in software: the distance between the authorization policy you believe is in place and the authorization checks that are actually executing on every live code path. The gap is not usually a design flaw. The policy might be correct, coherent, and well-reviewed. The gap lives in execution — the route registered six months after the policy was written, the background job that nobody thought of as an "entry point," the GraphQL resolver added as a quick win that reuses data models but not middleware, the admin script a developer wired directly to the database and never put behind a check because "only devs have server access."

Every vector you will study in this lesson shares the same shape: a privileged operation exists, a policy governs it, and somewhere between the policy document and production code there is a path that bypasses the check. The attacker's job is to find that path. Your job is to find it first, close it, and then prove systematically that no other such paths remain.

---

## What's actually happening

### Vertical vs horizontal escalation

Privilege escalation divides into two families, and keeping them distinct sharpens your thinking.

**Vertical escalation** means gaining capabilities you were never supposed to have at any level — a regular user acquiring administrator permissions, a read-only service account issuing write commands, a guest account accessing billing. The boundary crossed is a tier boundary: you end up with categorically more power than your role or trust level permits.

**Horizontal escalation** means operating at your permitted capability level but against resources belonging to a different peer — a user accessing another user's private documents, a customer reading a different customer's invoices, a moderator deleting posts in a community they do not moderate. The boundary crossed is an ownership or relationship boundary: you do not gain new capability types, you apply your existing capabilities against objects you are not authorized to touch.

Both are serious, but they have different root causes. Vertical escalation usually points to a broken role model — a path that skips permission checks, a field that lets you overwrite your own role, a service that does not re-validate the caller's level. Horizontal escalation usually points to broken resource-level checks — a query that finds the object but skips the ownership check, a direct reference that was never validated against the calling user's context. Rung 5 of this ladder covered horizontal escalation in the form of IDOR; this lesson focuses on vertical escalation and on the structural patterns that leave any check unexecuted.

### Vector 1: Mass assignment

Mass assignment is what happens when a server-side model is populated directly from a client-supplied payload with no filtering in between. The code looks harmless in isolation:

```
// Pseudocode — do NOT copy
user.update(request.body)
```

The intent is to let a user update their own profile fields — name, email, bio. The problem is that `request.body` is entirely controlled by the caller. If the `User` model also has a `role` field, a `verified` flag, or a `subscription_tier` column, a caller who knows (or guesses) those field names can include them in the same request body:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "role": "admin"
}
```

If the server binds the entire payload without filtering, `role` gets updated. The caller just vertically escalated without touching any role-assignment endpoint.

The fix is **allow-listing**: explicitly enumerate the fields a user is permitted to set through this particular operation and bind only those. Deny everything not on the list. This is the inverse of block-listing (trying to name the dangerous fields and strip them), which fails as soon as a new sensitive field is added and someone forgets to add it to the block list. Allow-listing is additive; block-listing is subtractive. Additive defenses win.

Mass assignment appears in every web framework that offers some form of automatic model binding. The specific syntax differs, but the pattern and the fix are universal. If your framework has a concept of "strong parameters," "permitted attributes," or an explicit field allow-list on update operations, use it everywhere without exception.

### Vector 2: The unchecked new endpoint

Authorization middleware is most commonly applied at the routing layer — a function that runs before the handler and checks whether the caller has the necessary permission. This works well until a new route is added.

The pattern that creates the gap is not laziness. It is a common structural assumption: "We added authorization middleware globally, so new routes are covered." This is true only if the middleware applies to every possible route, including routes not yet written, in a way that fails closed rather than open. Many framework configurations do not guarantee this. The developer adds a new endpoint, tests the happy path, ships it, and never thinks to ask whether the check is actually running.

A variant is the route that was added behind a feature flag, tested in a restricted environment where the middleware was in place, but the flag evaluation happens before the authorization check in production — and the flag environment does not have the same middleware stack. Another variant is the admin API server running on a different port or path prefix that was excluded from the main application's middleware to simplify internal use.

The systematic defense is not to trust that "we have middleware, so we're fine" — it is to prove, for every entry point, which checks it passes through. This is the core skill of this lesson and the heart of the artifact you produce.

### Vector 3: Trusting client-supplied identity

This vector is simpler to state than it appears: a server trusts a value that the caller controls and uses that value as the authoritative identity for authorization decisions.

The classic form is a request that includes `tenantId` or `userId` as a query parameter or request body field, and the server uses that value to scope its data query — without verifying that the caller is allowed to act as that tenant or user. The caller changes the parameter and accesses a different entity's data.

A subtler form is a microservice that receives a structured request object containing a `userId` field and trusts it because "it came from an internal service." If that internal service ever accepts a caller-influenced object and passes it downstream without re-validating the identity fields against the original authenticated session, the trust has been delegated to the original caller — who may not deserve it.

The fix is to derive identity from trusted state — from a verified token, from the authenticated session, from a cryptographically signed claim — and never from fields in the request body or URL parameters that the caller can freely set. When identity must be passed between services, it should travel as a signed token or be re-derived from the authentication context, not as a plain field that any intermediary or caller can overwrite.

### Vector 4: The confused deputy

A confused deputy is a privileged component that acts on behalf of a less-privileged caller without re-validating whether the caller is authorized for the action the component is about to take.

The name comes from an analogy: a sheriff (the deputy) has the authority to access things the townsfolk cannot. If the townsfolk can trick the sheriff into using that authority on their behalf — by handing the sheriff a request that looks legitimate — the townsfolk have effectively borrowed the sheriff's authority without earning it.

In software, the deputy is typically a backend service that has broad permissions: a payment processor, a file storage layer, a mailer, a job scheduler. A user-facing API receives a request and calls the downstream service. If the API verifies authentication (the user is logged in) but skips authorization (the user is allowed to do this specific thing), it passes an authorized-looking request to the deputy. The deputy, trusting its caller, acts on it.

```mermaid
sequenceDiagram
    participant U as User (low privilege)
    participant API as User-facing API
    participant D as Deputy Service (high privilege)
    U->>API: Request action (authenticated only)
    API->>API: Checks authentication, skips authorization
    API->>D: Forwards request as if authorized
    D->>D: Trusts caller, does not re-validate permission
    D-->>U: Privileged action executed
```

**The deputy trusts its immediate caller instead of re-validating the original principal, so a skipped authorization check upstream becomes a completed privileged action downstream.**

Confused deputy vulnerabilities tend to concentrate at service boundaries — places where one service assumes another has already checked what needs to be checked, and the other makes the same assumption in reverse. The fix is defense in depth at boundaries: each service re-validates the identity and permission of the originating principal for the action being requested, not just the identity of its immediate caller.

### Vector 5: TOCTOU — time-of-check to time-of-use

A TOCTOU vulnerability occurs when the state of the world changes between the moment an authorization check runs and the moment the authorized action is executed.

A simple example: a user's subscription is checked at the start of a long operation — they are a paying subscriber, so they are allowed to export a large dataset. Midway through the export, the subscription lapses (payment failed, subscription cancelled, admin revoked it). The export completes using the permission that was valid at check time but is no longer valid at use time.

A more dangerous example: a workflow involves checking whether a resource is owned by the caller, then modifying it. Between the ownership check and the modification, another request changes the ownership (perhaps through a transfer or reassignment endpoint). The modification now runs against a resource that the caller no longer owns.

```mermaid
sequenceDiagram
    participant U as Caller
    participant S as Server
    participant R as Resource State
    U->>S: Request operation
    S->>R: Check authorization (t1)
    R-->>S: Allowed at t1
    Note over R: State changes — ownership transferred, subscription lapses
    S->>R: Execute action (t2)
    R-->>S: Action applied using stale permission
```

**The gap between the check at t1 and the use at t2 is where a permission that was valid becomes invalid without the server noticing.**

TOCTOU is harder to close than the other vectors because it requires either holding a lock across the check-and-use sequence (which has its own complexity costs) or re-validating at the point of use rather than only at the point of check. For long-running operations, the practical answer is often to bind the check and the relevant state together — capture the permission decision and the data it was evaluated against at the same moment, and reject the operation if that state has changed by the time the effect is applied.

### The structural skill: entry point enumeration

All five vectors share a single enabling condition: a path to a sensitive operation that is not passing through the expected enforcement. The adversarial mindset required to find these paths is not about memorizing attack patterns — it is about systematically doubting your own assumption that enforcement is everywhere.

The discipline is entry point enumeration: for a given sensitive operation, list every code path that can trigger it. Not just the routes a user can click through in the UI. Routes a user can reach by modifying a URL directly. Routes exposed in an API that the frontend does not use but an HTTP client can call. Background jobs. Message queue consumers. Scheduled tasks. GraphQL mutations and subscriptions. Admin command-line scripts. Database triggers. Webhook handlers. Internal service-to-service calls. Migration scripts.

```mermaid
graph TD
    A[HTTP: POST /users/:id/promote] -->|requirePermission middleware| S((Promote user to admin))
    B[HTTP: PUT /users/:id] -.->|role field not allow-listed - GAP| S
    C[Background job: syncRolesFromIdP] -->|validates IdP signature| S
    D[Admin CLI: promote-user] -.->|no check at all - GAP| S
    E[Webhook: partner-sync] -.->|"source trusted" only - GAP| S
```

**Every entry point converges on the same sensitive operation, but only the ones drawn with a solid enforcement label actually gate it — the dashed paths are undocumented or unchecked gaps.**

For each entry point, document exactly what authorization check runs, where in the stack it runs, what trusted state it draws from, and what happens if the check fails (does it fail open or closed?). If you cannot document the check — if you have to say "I assume the middleware handles it" — that entry point is a candidate gap until proven otherwise.

This is a shift in mindset from rung 2 of this ladder. Rung 2 established the foundational principle: the server decides, and it always enforces. That was the belief level. Rung 7 is the proof level: you do not assume enforcement exists everywhere — you trace every path and confirm it.

The difference between a security-aware developer and a security-thinking developer is exactly this: the first knows what good enforcement looks like and tries to add it everywhere; the second treats their own belief that enforcement is everywhere as the threat model and tries to falsify it.

### Enforcement gaps in non-HTTP entry points

The HTTP routing layer is well-understood territory and tends to get the most attention. The gaps that slip through most often in mature systems are elsewhere:

**Background jobs** are particularly fertile ground. They commonly run as a privileged service identity, accept job payloads that were enqueued by user-facing code, and execute without any further identity verification. If the payload was enqueued by a path that skipped an authorization check, the job will execute the unauthorized action on behalf of whoever submitted the payload. The job itself sees only the payload, not the caller's authorization context.

**GraphQL resolvers** often bypass route-level middleware because each resolver is a separate function. A permission check on the top-level query resolver does not automatically check nested resolvers. A field that is harmless in isolation might expose privileged data when combined with a mutation resolver that was added without thinking about access control.

**Webhook handlers** accept requests from external systems and often get lighter scrutiny on the grounds that "the source is trusted." But trust needs to be established and scoped — a webhook from an authenticated payment provider is not the same as authorization to modify arbitrary internal records based on whatever the webhook payload contains.

**Admin scripts and migrations** are the most frequently overlooked. They live in the codebase, they touch the database directly, and they often have no authorization layer at all because they are assumed to be run only by authorized humans at the command line. The gap is not that the scripts are misconfigured — it is that the sensitive operation now has a code path that has zero enforcement, and if that path is ever reachable by less-trusted input (a CI pipeline, a shared server, a job that calls the same underlying function), the assumption collapses.

---

## The workflow (copy this)

**Goal:** Enumerate every entry point to one sensitive operation. Document the enforcement at each. Find one gap. Close it. Produce the enforcement matrix.

**Step 1: Pick one sensitive operation.**
Choose an operation with meaningful consequences — promoting a user to admin, exporting all customer data, deleting a resource, issuing a refund. Specificity matters; "read data" is too broad.

**Step 2: Enumerate all entry points.**
Go through every layer:
- HTTP routes (REST, RPC, GraphQL mutations and queries)
- Background jobs that eventually call the same underlying logic
- Message queue consumers
- Scheduled tasks and cron jobs
- Admin CLI scripts
- Internal service-to-service calls
- Webhook handlers
- Database triggers or stored procedures
Write them all down. If a route exists but you are not certain it is reachable in production, include it with a note — the uncertainty itself is signal.

**Step 3: For each entry point, document the enforcement chain.**
For each entry point, answer:
- What identity is established, and from what trusted source?
- What permission is checked, and where in the stack?
- What happens if the check fails — 403, silent no-op, exception, or nothing?
- Is there a chance the check could be bypassed by state change between check and use (TOCTOU)?

Be specific. "Middleware handles it" is not documentation. Name the middleware, describe what it checks, and explain why you are confident it runs for this route.

**Step 4: Identify gaps.**
A gap is any entry point where:
- The enforcement chain cannot be fully documented (you are guessing)
- The identity comes from caller-controlled input rather than trusted state
- The check is on the outer layer but the inner function can be called directly
- No check is documented at all

**Step 5: Close one gap.**
Choose the highest-severity gap. Apply the fix: add the check, allow-list the fields, derive identity from trusted state, or add the re-validation at the boundary. Write a test that proves the gap is closed — a test that passes a request through the formerly-ungated path and asserts it is rejected.

**Step 6: Document.**
Produce the enforcement matrix (see next section). This is your artifact.

---

## Produce the artifact

The artifact is an enforcement matrix for one sensitive operation, plus a closed gap section.

```
# Enforcement Matrix — [Operation Name]

Operation: [e.g., "Promote user to admin role"]
Date: [YYYY-MM-DD]
Author: [name]

## Entry Points

| # | Entry Point               | Caller Type     | Identity Source           | Permission Check              | Fail Behavior | Notes                        |
|---|---------------------------|-----------------|---------------------------|--------------------------------|---------------|------------------------------|
| 1 | POST /users/:id/promote   | Authenticated   | JWT from Authorization    | requirePermission("users:write:role") in middleware | 403 | Primary path. ✓ |
| 2 | PUT /users/:id            | Authenticated   | JWT from Authorization    | requirePermission("users:write") BUT role field is not allow-listed | 200 with role mutated | GAP: mass assignment ✗ |
| 3 | adminCLI promote-user     | Server shell    | Hardcoded service account | None                          | N/A           | GAP: no check ✗             |
| 4 | job: syncRolesFromIdP     | Background job  | IdP payload               | Validates IdP signature, maps roles | Exception | Check exists but TOCTOU if user's permissions change mid-sync |
| 5 | PATCH /admin/users/:id    | Authenticated   | JWT from Authorization    | requirePermission("admin:write") in middleware | 403 | Admin panel route. ✓ |

## Gap Identified

**Entry Point 2 — Mass assignment via PUT /users/:id**

The PUT /users/:id route allows users to update their own profile. The handler binds
request.body directly to the User model. The `role` field is not excluded from this
binding. A caller can include `"role": "admin"` in the body and the field will be
persisted.

**Fix applied:**

In the user update handler, replaced full model binding with an explicit allow-list:

  Permitted fields: ["name", "email", "bio", "preferredLanguage"]

Any field outside this list is stripped before persistence. Added a test that sends
`{ "role": "admin" }` as an authenticated non-admin user and asserts the role is
unchanged after the request.

**Test:** user_update_disallows_role_escalation — PASS

## Remaining Gaps

- Entry Point 3 (adminCLI): Flagged for follow-up. Recommend wrapping CLI operations
  in the same permission model used by the API, or restricting script execution to
  a dedicated service account with the promote permission audited via access log.
```

The matrix does not need to be exhaustive on every detail — it needs to be honest. An entry point you cannot fully document is more valuable to have in the matrix as an acknowledged gap than to have omitted because you were not sure how to describe it.

---

## Pitfalls

**Pitfall 1: Auditing only UI-reachable paths**
The most common mistake is scoping the audit to what the frontend can do. The frontend is a display layer, not a security boundary. An attacker does not use your frontend. They send HTTP requests directly, enqueue jobs with crafted payloads, and look for every URL pattern in your JavaScript bundles or API documentation. If your enforcement matrix was produced by clicking through the app, it is incomplete by construction. The sweep must cover every route the server will respond to, regardless of whether any UI component links to it.

**Pitfall 2: Allow-listing nothing (mass assignment left open)**
The fix for mass assignment is an explicit allow-list — fields the caller is permitted to set, enumerated at the point of binding. The pitfall is applying no filtering at all, on the grounds that "our fields don't include anything sensitive right now." Sensitive fields get added. The allow-list does not update itself. When the `isVerified` boolean is added to the user model six months later without anyone thinking to update the binding filter, the gap opens silently. The allow-list must be the default pattern, not an after-the-fact addition when something obviously dangerous appears.

**Pitfall 3: Background jobs with no re-check**
A job is enqueued by user-facing code that ran an authorization check. The job later executes and performs the privileged operation. The assumption is that the check at enqueue time is sufficient. It is not, for two reasons: the caller's permissions may have changed between enqueue and execution, and the enqueue path itself may have been reachable through a gap that skipped the check. Jobs should treat their payload as untrusted input. Either the job re-derives and re-checks the originating principal's authorization at execution time, or the job is designed so that its payload cannot cause unintended privilege escalation regardless of what it contains.

**Pitfall 4: Trusting internal callers blindly**
"It came from an internal service" is not authorization. Internal network position is not the same as verified identity or scoped permission. An internal service that was compromised, misused, or called with attacker-influenced input is just as dangerous as an external caller when it reaches a sensitive operation. Service-to-service calls should carry identity and permission information derived from the originating principal and the originating request, not just the identity of the calling service. Zero-trust architecture formalizes this, but the principle is independent of any particular framework: every caller, internal or external, should be explicit about who they are acting on behalf of and what permission they are exercising.

**Pitfall 5: Ignoring TOCTOU on stateful checks**
A check that passes once should not be assumed to remain valid. This is especially important for long-running operations (batch jobs, exports, streaming responses) and for operations that involve multiple steps (check ownership, then modify; check quota, then provision). Wherever state relevant to an authorization decision can change during the window between check and use, the check should be designed to detect that change and fail safely. This usually means re-validating at the critical moment of effect, not only at the moment of entry.

**Pitfall 6: Treating the matrix as a one-time artifact**
An enforcement matrix produced once and never updated becomes a false comfort. New routes are added, new jobs are scheduled, new resolvers are registered. The matrix must be updated alongside code changes, or better: the existence of a check on every sensitive entry point should be validated automatically — in tests that call paths directly and assert enforcement behavior, not in documents that assert what should be true. The matrix is a design document; the tests are the proof.

---

## Terms used

- **Privilege escalation** — gaining access capabilities beyond what you are authorized for, either by acquiring a higher permission tier (vertical) or accessing peer-level resources you do not own (horizontal).

- **Vertical escalation** — privilege escalation that crosses tier boundaries — a regular user gaining administrative capabilities, or a read-only principal gaining write access.

- **Horizontal escalation** — privilege escalation that stays within a tier but crosses ownership or relationship boundaries — accessing another user's resources using your own permission level.

- **Mass assignment** — a vulnerability where a server binds a caller-controlled payload directly to a data model without filtering, allowing the caller to set fields they should not be able to modify.

- **Allow-listing** — explicitly enumerating the fields (or values) that are permitted, rejecting everything else. The preferred defense against mass assignment, as opposed to block-listing.

- **Enforcement gap** — the distance between where a policy says authorization should be enforced and where it is actually enforced in running code.

- **Entry point enumeration** — the systematic process of listing every code path that can trigger a sensitive operation, regardless of whether that path is UI-visible or not.

- **Confused deputy** — a privileged component that acts on behalf of a less-privileged caller without re-validating whether the caller is authorized for the action, effectively lending its authority to the caller.

- **TOCTOU (time-of-check to time-of-use)** — a class of vulnerability where the state relevant to an authorization decision changes between when the check runs and when the authorized action executes.

- **Trusted state** — data that cannot be modified by the caller and has been verified through a cryptographic mechanism (e.g., a signed token, a server-side session), as opposed to untrusted input the caller supplies.

- **Untrusted input** — any value that the caller controls and that has not been independently verified — request body fields, query parameters, HTTP headers supplied by the client.

- **Fail-closed** — the behavior of a system that denies access when it cannot determine whether access should be granted. The safe default. Opposite of fail-open.

- **Fail-open** — the behavior of a system that permits access when it cannot determine whether access should be granted. Never the correct default for authorization.

- **Defense in depth** — the security principle of applying multiple independent layers of control so that the failure of any single layer does not directly lead to a compromise.

- **Principal** — the entity whose identity and permissions are being evaluated — typically a user, a service account, or an API client.

- **Permission** — a named, specific capability (e.g., `users:write:role`) that a principal either has or does not have for a given operation on a given resource.

- **Deny-by-default** — the default posture where access is denied unless explicitly granted. The correct starting assumption for any authorization system.

- **Server-side enforcement** — authorization decisions made and enforced in server-controlled code, not in the client. The only kind of enforcement that counts.

- **Client-side enforcement** — access control implemented only in the UI or client application, which any attacker with HTTP access can bypass entirely.

- **Blast radius** — the scope of damage that results from a successful exploit of a given vulnerability — how many records are exposed, how many tenants are affected, how many operations can be taken.

- **Audit log** — a tamper-evident record of authorization-relevant events: who accessed what, when, with what decision outcome. Essential for detecting escalation after the fact.

---

## Going deeper

**Read:**
- OWASP's Top Ten discussion of Broken Access Control covers mass assignment and path-specific bypass patterns with examples from common frameworks. The OWASP Testing Guide has a chapter on authorization testing that maps closely to the entry point enumeration workflow.
- STRIDE threat modeling (particularly "Elevation of Privilege") provides a structured vocabulary for thinking about escalation vectors during design, before code is written.
- On confused deputy specifically, Norm Hardy's original 1988 paper is short and worth reading — the problem is older than the web and its clarity has not aged.

**Practice:**
- Take one route in a codebase you own and trace its full authorization path from HTTP request to database write. Document it in matrix form. Then do the same for the most recently added route. Compare the two.
- Write a test that attempts to send `role: admin` in a profile update payload as an authenticated non-admin user. It should fail with a 200 that leaves the role unchanged — not a 403, because the route is legitimate, only the field is not. If it fails by escalating the role, you have found a mass assignment gap.
- Enumerate every background job in one service. For each, answer: where was the identity of the originating principal last verified, and is that verification result still valid when the job runs?

**Bridge to rung 8:**
The most consequential form of horizontal escalation at scale is the one where the "peer" you are accessing belongs to a completely different organization. Multi-tenant systems must treat tenant isolation as an invariant that is structurally enforced — not a filter that developers remember to add, not a middleware that might be bypassed by a new route, but an architectural constraint that makes cross-tenant data access physically impossible without an explicit override. Rung 8 takes the enforcement gap discipline from this lesson and applies it to the hardest boundary in SaaS systems: the tenant boundary.
