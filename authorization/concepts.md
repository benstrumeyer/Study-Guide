# Authorization — RBAC, ABAC & Policy-as-Code: The Route Up

Authorization is where security is most often quietly broken, because the system *looks* correct from the inside: the logged-in user sees their own data and the demo passes. The failures live in the paths nobody exercised — the endpoint where the check was forgotten, the query missing its tenant filter, the role field the client was allowed to set. This ladder climbs from the foundational distinction (authentication is not authorization) through the models (RBAC, ABAC, ReBAC), the attacks (IDOR, privilege escalation, cross-tenant leaks), and up to policy-as-code and full authorization architecture with auditability. Each rung depends on the ones below it. Build the handle before you climb.

---

## 1. [Beginner] Authentication vs Authorization

**Cluster: The two questions, kept separate.**

Authentication answers "who are you?" — it establishes identity, usually by verifying a credential and issuing a session or token. Authorization answers a completely different question: "given that we know who you are, what are you allowed to do?" These run in sequence and must never be confused. A valid login is a passport, not a key; it proves identity at the border but grants entry to nothing specific. The single most common beginner mistake is to treat "is logged in" as if it meant "is allowed," which is how a perfectly authenticated user ends up reading another customer's invoices.

In a request lifecycle, authentication happens first and produces a trustworthy identity (a subject). Authorization happens next, on every protected action, and produces a yes/no decision about *this* identity doing *this* thing to *this* resource. The decision must be made before the action's side effects occur. Keeping these concerns physically separate in your code — identity established once, permission checked at each gate — is the precondition for everything above it on this ladder.

**Handle:** Take one protected endpoint you've written and annotate it: mark the exact line where identity is established (authentication) and the exact line(s) where permission is checked (authorization). If you can't find a distinct authorization line, write down what's missing.

---

## 2. [Beginner] The Server Decides, Always

**Cluster: The client is untrusted; enforcement lives on the server.**

Every value that arrives from the client is attacker-controlled: the resource ID in the URL, the JSON body, the headers, and especially any field that looks like `role`, `isAdmin`, `tenantId`, or `userId`. Front-end authorization — hiding a button, disabling a menu, routing away from a page — is a usability feature, not a security control, because an attacker never uses your UI; they send raw HTTP requests with a tool. The only place a "no" can be enforced is on the server, after it has independently established who the caller is and looked up what they're allowed to do from a source it trusts.

This reframes how you read your own code. A disabled "Delete" button proves nothing about whether `DELETE /things/42` is protected. The server must assume every request is hostile and re-derive every permission from trusted state, never from values the client supplied about itself. "Never trust the client" is not paranoia; it is the load-bearing assumption that makes the rest of authorization meaningful.

**Handle:** Find one place in an app where authorization is enforced only in the UI (a hidden control, a disabled field). Write the raw HTTP request that bypasses it, and specify the server-side check that must exist to actually stop it.

---

## 3. [Novice] RBAC: Roles, Permissions, and the Grant

**Cluster: Roles bundle permissions; checks ask for permissions.**

Role-Based Access Control is the workhorse model: users are assigned one or more roles, each role carries a set of permissions, and an authorization check asks "does this user have the permission this action requires?" The crucial discipline is to separate the *role* (a named bundle for humans to assign, like `editor`) from the *permission* (the fine-grained capability the code actually checks, like `article:publish`). Check permissions at the decision point, not role names — `if user.role == "admin"` scatters policy across the codebase and breaks the moment you add a second role that should also be allowed.

RBAC's strength is that it's easy to reason about and audit: you can list who has what by following users → roles → permissions. Its characteristic failure is role explosion — when every contextual exception ("editors, but only in the marketing department, on weekdays") spawns a new role, the role set balloons until no one can reason about it. That pressure is exactly what motivates the attribute-based model later on the ladder. For a bounded domain with clear job functions, though, RBAC is often the right and sufficient answer.

**Handle:** For a small app, enumerate the full permission list (verb:resource pairs), then define three to five roles as bundles of those permissions and assign sample users. Write one check at the permission level, not the role level.

---

## 4. [Novice] Claims, Scopes, and the Token's Limits

**Cluster: What the token carries, and why you can't fully trust it.**

When a request arrives with an access token, the token carries *claims* — assertions about the subject, such as a user ID, roles, or scopes — signed by an issuer. Authorization often reads these claims, which means you are trusting whoever signed the token and trusting that the claims were accurate at issue time. Two distinctions matter. First, OAuth *scopes* describe what an *application* was delegated to do on the user's behalf (`read:orders`), and they can only narrow access, never widen it beyond what the user themselves may do. Second, a token is a *snapshot*: if a user's roles change after the token is issued, the token's claims are stale until it expires or is refreshed.

This forces a real design decision. Embedding roles/permissions in the token makes checks fast and self-contained but means revocation and changes lag until expiry. Looking authorization data up fresh on every request (from a database or a policy service) is always current but adds a dependency and latency to the hot path. Neither is "correct"; you choose based on how fast permission changes must take effect and how much you can tolerate stale grants. Always validate the token's signature and claims before trusting anything in it.

**Handle:** Decode a sample access token and list every claim it carries. For two of those claims, write where it came from and what breaks if it's stale. State whether your app reads authz data from the token or looks it up fresh, and why.

---

## 5. [Intermediate] Resource-Level Authorization and IDOR

**Cluster: Can this user act on *this specific object*, not just this action type.**

RBAC tells you a user may *generally* read orders. It does not tell you whether they may read order #123 — which belongs to a different customer. The gap between "may perform this action type" and "may perform it on this specific resource" is where Insecure Direct Object Reference (IDOR) lives: the endpoint authenticates the user, confirms they have the `order:read` permission, fetches `/orders/123` by ID, and returns it — never checking that the row belongs to the caller. This is one of the most common and damaging real-world authorization bugs precisely because the role check passes and the code looks complete.

The fix is an object-level check on every resource access: after loading the object, verify the caller's relationship to it (ownership, membership, sharing) before returning or mutating it. Unguessable IDs (UUIDs instead of `123`) are obfuscation, not authorization — they raise the cost of guessing but enforce nothing, and IDs leak through logs, referrers, and shared links. Treat every "get/update/delete by ID" path as guilty until it proves it checked who owns the thing.

**Handle:** Audit a set of "by-ID" endpoints for one resource. For each, write the ownership/relationship check that proves the caller may touch that specific object. Identify at least one endpoint currently relying on the role check alone (an IDOR) and fix it.

---

## 6. [Intermediate] ABAC: Attributes, Context, and Conditions

**Cluster: Decisions computed from attributes of subject, resource, action, and environment.**

Attribute-Based Access Control computes the decision from *attributes* rather than static role membership: properties of the subject (department, clearance, manager-of), the resource (owner, classification, amount), the action (read vs approve), and the environment (time of day, request IP, whether it's during business hours). This lets you express rules RBAC handles only by inventing a combinatorial mess of roles: "a manager may approve an expense only if the amount is under their approval limit and it belongs to an employee in their own department." In RBAC you'd need a role per limit per department; in ABAC it's one rule reading four attributes.

The power comes with real cost. Attribute rules are harder to reason about, harder to audit ("who can approve this?" no longer has a simple lookup answer — it depends on runtime data), and harder to test because the input space is large. A single over-broad attribute condition can silently grant far more than intended, and the failure is hard to spot because no role looks suspicious. ABAC and RBAC are not enemies; mature systems often combine them — roles for coarse capability, attributes for the contextual conditions — which is why this rung sits above RBAC rather than replacing it.

**Handle:** Take one rule your role model can't express cleanly and write it as an ABAC policy: name the subject, resource, action, and environment attributes it reads, and the condition over them. Then write the two test cases that prove it grants and denies correctly at the boundary.

---

## 7. [Advanced] Privilege Escalation and the Enforcement Gap

**Cluster: The distance between policy as designed and policy as enforced.**

A policy is only as good as its weakest enforcement point, and attackers hunt for the gap. *Vertical* escalation is a normal user gaining higher privilege (becoming admin); *horizontal* escalation is acting as a peer (touching another same-level user's data). The classic vectors: mass-assignment, where the client includes `role: "admin"` in a JSON body and the server blindly binds it to the model; a newly-added endpoint that nobody wired the check into; trusting a client-supplied `tenantId` or `userId`; the confused-deputy problem, where a privileged service performs an action on behalf of unprivileged input without re-checking; and TOCTOU (time-of-check-to-time-of-use) gaps, where state changes between the check and the use.

The defensive skill is a systematic sweep that proves *every* code path to a sensitive operation passes through enforcement — not just the paths the UI exposes. That means enumerating entry points (every route, job, message handler, GraphQL resolver, admin script), confirming each derives identity and permission from trusted state, and explicitly rejecting client-supplied authority fields by allow-listing what the client may set. The mindset shift from rung 2 ("the server decides") to here is from *believing* enforcement is everywhere to *proving* it, adversarially.

**Handle:** Enumerate every entry point to one sensitive operation (all routes/handlers/jobs that can trigger it). For each, document the enforcement it passes through. Find one gap (a mass-assignable field, an unchecked path, a trusted client ID) and close it.

---

## 8. [Advanced] Multi-Tenant Isolation

**Cluster: One customer can never reach another's data — as an invariant, not a habit.**

In a multi-tenant system, the most catastrophic authorization failure is cross-tenant leakage: a query that returns rows belonging to a different customer because someone forgot a `WHERE tenant_id = ?`. Tenant isolation must be treated as an invariant enforced at a layer that cannot be bypassed — not a filter each query author remembers to add. The strategies trade off blast radius against operational cost: separate databases per tenant (strongest isolation, highest overhead), separate schemas (middle ground), or shared tables with a tenant discriminator column (cheapest, but one bad query is a breach). Database row-level security or a scoped data-access layer that injects the tenant filter automatically removes the chance for human error in the common case.

Tenancy interacts with everything below it: the tenant context must be derived from trusted state (the authenticated session), never from a client-supplied tenant ID, or it becomes a trivial escalation vector (rung 7). Resource-level checks (rung 5) must compose with tenant scope — owning an object is meaningless if the object belongs to another tenant. The architect's job is to make the *default* path safe: a new query, written by a new engineer who's never heard of your tenancy model, should still be scoped, because the scoping lives in the layer beneath them.

**Handle:** Pick a tenancy strategy for one data store and justify it by blast radius and cost. Then show where the tenant filter is enforced such that a query author *cannot* forget it, and trace one request proving the tenant context came from trusted state, not the client.

---

## 9. [Expert] Policy-as-Code: Externalizing the Decision

**Cluster: Separate deciding from enforcing; make policy a versioned, testable artifact.**

Policy-as-code pulls authorization logic out of scattered `if` statements and into a dedicated, versioned, reviewable artifact — a policy expressed in a language like OPA's Rego or Amazon's Cedar. The conceptual backbone is the split between a Policy Decision Point (PDP), which answers "given this subject, action, resource, and context — allow or deny?", and a Policy Enforcement Point (PEP), the code at the resource that asks the PDP and obeys the answer. Your application code shrinks to "gather the inputs, ask, enforce the result," and the actual rules live where they can be tested, diffed in code review, and reasoned about as a whole.

The architectural tradeoff is *where* the decision runs. A centralized authorization service is consistent and easy to audit but adds a network hop and a dependency on the hot path. An embedded library or a co-located sidecar evaluates locally (low latency, no single point of failure) but must be kept in sync with current policy and data. Either way, the hard part is feeding the decider the right data — the attributes and relationships it needs — without it becoming a distributed-systems bottleneck or making N calls per request. The payoff is large: policies become testable in CI, explainable, and changeable without redeploying every service. *(Verify Rego/Cedar syntax and API behavior against current docs before implementing.)*

**Handle:** Express one real authorization rule as a standalone policy artifact (Rego/Cedar-style), separating the decision from the enforcement call site. Write at least three policy tests (allow, deny, edge), and note whether you'd run it centralized or embedded, with the tradeoff that drove the choice.

---

## 10. [Master] Authorization Architecture, Auditability, and Model Fit

**Cluster: System-wide authorization design, chosen by domain shape and built to be proven.**

At the top, authorization is an architectural concern, not a per-endpoint feature. The first judgment is model fit: RBAC for flat, job-function capabilities; ABAC when decisions hinge on runtime conditions and context; ReBAC (relationship-based, in the style of Google's Zanzibar) when the domain is a graph of objects and sharing — folders containing documents, teams nested in orgs, "can view because a parent was shared with my group." Picking by domain shape rather than by the model you used last time is the difference between a system that stays comprehensible and one that collapses into special cases. Most real systems blend models, and the architect names which does what and why.

The second concern is auditability designed in from the start: every decision should be *explainable* ("allowed because the user owns the resource and has the `edit` permission"), every grant and revoke logged, and access periodically reviewable and certifiable. Around this sit the durable principles — least privilege (grant the minimum), separation of duties (no single actor completes a sensitive transaction alone), break-glass access (emergency elevation that is loud and logged), grant/revoke lifecycle, and policy tests running in CI so a rule change can't silently widen access. The master's deliverable is not a clever rule; it's a coherent authorization architecture whose decisions can be explained to an auditor and whose tradeoffs can be explained to other engineers.

**Handle:** For one real system, write a one-page authorization architecture: choose RBAC/ABAC/ReBAC (or a blend) per concern with justification by domain shape, define the audit log entry for a decision (what makes it explainable), and list how least privilege, separation of duties, and break-glass are enforced. Include one policy test you'd gate deploys on.
