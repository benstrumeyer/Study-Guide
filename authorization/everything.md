Authorization. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/high-level-lesson.md)
5. [Authn Vs Authz](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L01-authn-vs-authz.md)
6. [Server Decides](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L02-server-decides.md)
7. [Rbac Roles Permissions](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L03-rbac-roles-permissions.md)
8. [Claims Scopes Tokens](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L04-claims-scopes-tokens.md)
9. [Resource Level Idor](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L05-resource-level-idor.md)
10. [Abac Attributes Context](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L06-abac-attributes-context.md)
11. [Privilege Escalation](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L07-privilege-escalation.md)
12. [Multi Tenant Isolation](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L08-multi-tenant-isolation.md)
13. [Policy As Code](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L09-policy-as-code.md)
14. [Authz Architecture Auditability](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/lessons/L10-authz-architecture-auditability.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/authorization/dictionary.md)


Part 1. Index.

Authorization, RBAC, ABAC & Policy as Code.
From "is this user logged in?" to "can this exact caller do this exact thing to this exact object, in this tenant, and can you prove it?", the climb from a single forgotten check to a coherent, auditable authorization architecture.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: authentication is not authorization
L02: the client lies: enforce on the server
L03: rbac: roles bundle permissions
L04: claims, scopes, and what a token can't promise
L05: idor: checking the object, not just the action
L06: abac: decisions from attributes and context
L07: privilege escalation and the enforcement gap
L08: multi tenant isolation: the unbypassable invariant
L09: policy as code: separating decision from enforcement
L10: authorization architecture: model fit and auditability


Part 2. Rubric.

Authorization, RBAC, ABAC & Policy as Code: 1, 10 Self Assessment Rubric.

Authorization is the part of security that almost everyone gets partly wrong, because the happy path always looks correct. A logged in user sees their own data, the demo works, and the bug, the one endpoint where the check was never wired in, the tenant filter that a junior dropped from a query, the admin flag a user can flip in the request body, stays invisible until someone finds it. This rubric measures the thing that actually protects a system: not whether you know what RBAC is, but whether you can guarantee that every path to every resource is checked, on the server, against the right policy, for the right tenant, and can prove it after the fact. Score yourself on what you can build and defend under adversarial conditions, not on terminology you can recite.


Part 3. Concepts.

Authorization, RBAC, ABAC & Policy as Code: The Route Up.

Authorization is where security is most often quietly broken, because the system looks correct from the inside: the logged in user sees their own data and the demo passes. The failures live in the paths nobody exercised, the endpoint where the check was forgotten, the query missing its tenant filter, the role field the client was allowed to set. This ladder climbs from the foundational distinction (authentication is not authorization) through the models (RBAC, ABAC, ReBAC), the attacks (IDOR, privilege escalation, cross tenant leaks), and up to policy as code and full authorization architecture with auditability. Each rung depends on the ones below it. Build the handle before you climb.
Beginner Authentication vs Authorization.

Cluster: The two questions, kept separate.

Authentication answers "who are you?", it establishes identity, usually by verifying a credential and issuing a session or token. Authorization answers a completely different question: "given that we know who you are, what are you allowed to do?" These run in sequence and must never be confused. A valid login is a passport, not a key; it proves identity at the border but grants entry to nothing specific. The single most common beginner mistake is to treat "is logged in" as if it meant "is allowed," which is how a perfectly authenticated user ends up reading another customer's invoices.

In a request lifecycle, authentication happens first and produces a trustworthy identity (a subject). Authorization happens next, on every protected action, and produces a yes/no decision about this identity doing this thing to this resource. The decision must be made before the action's side effects occur. Keeping these concerns physically separate in your code, identity established once, permission checked at each gate, is the precondition for everything above it on this ladder.

Handle: Take one protected endpoint you've written and annotate it: mark the exact line where identity is established (authentication) and the exact line(s) where permission is checked (authorization). If you can't find a distinct authorization line, write down what's missing.
Beginner The Server Decides, Always.

Cluster: The client is untrusted; enforcement lives on the server.

Every value that arrives from the client is attacker controlled: the resource ID in the URL, the JSON body, the headers, and especially any field that looks like role, isAdmin, tenantId, or userId. Front end authorization, hiding a button, disabling a menu, routing away from a page, is a usability feature, not a security control, because an attacker never uses your UI; they send raw HTTP requests with a tool. The only place a "no" can be enforced is on the server, after it has independently established who the caller is and looked up what they're allowed to do from a source it trusts.

This reframes how you read your own code. A disabled "Delete" button proves nothing about whether is protected. The server must assume every request is hostile and re derive every permission from trusted state, never from values the client supplied about itself. "Never trust the client" is not paranoia; it is the load bearing assumption that makes the rest of authorization meaningful.

Handle: Find one place in an app where authorization is enforced only in the UI (a hidden control, a disabled field). Write the raw HTTP request that bypasses it, and specify the server side check that must exist to actually stop it.
Novice RBAC: Roles, Permissions, and the Grant.

Cluster: Roles bundle permissions; checks ask for permissions.

Role Based Access Control is the workhorse model: users are assigned one or more roles, each role carries a set of permissions, and an authorization check asks "does this user have the permission this action requires?" The crucial discipline is to separate the role (a named bundle for humans to assign, like editor) from the permission (the fine grained capability the code actually checks, like ). Check permissions at the decision point, not role names, scatters policy across the codebase and breaks the moment you add a second role that should also be allowed.

RBAC's strength is that it's easy to reason about and audit: you can list who has what by following users becomes roles becomes permissions. Its characteristic failure is role explosion, when every contextual exception ("editors, but only in the marketing department, on weekdays") spawns a new role, the role set balloons until no one can reason about it. That pressure is exactly what motivates the attribute based model later on the ladder. For a bounded domain with clear job functions, though, RBAC is often the right and sufficient answer.

Handle: For a small app, enumerate the full permission list (verb:resource pairs), then define three to five roles as bundles of those permissions and assign sample users. Write one check at the permission level, not the role level.
Novice Claims, Scopes, and the Token's Limits.

Cluster: What the token carries, and why you can't fully trust it.

When a request arrives with an access token, the token carries claims, assertions about the subject, such as a user ID, roles, or scopes, signed by an issuer. Authorization often reads these claims, which means you are trusting whoever signed the token and trusting that the claims were accurate at issue time. Two distinctions matter. First, OAuth scopes describe what an application was delegated to do on the user's behalf, and they can only narrow access, never widen it beyond what the user themselves may do. Second, a token is a snapshot: if a user's roles change after the token is issued, the token's claims are stale until it expires or is refreshed.

This forces a real design decision. Embedding roles/permissions in the token makes checks fast and self contained but means revocation and changes lag until expiry. Looking authorization data up fresh on every request (from a database or a policy service) is always current but adds a dependency and latency to the hot path. Neither is "correct"; you choose based on how fast permission changes must take effect and how much you can tolerate stale grants. Always validate the token's signature and claims before trusting anything in it.

Handle: Decode a sample access token and list every claim it carries. For two of those claims, write where it came from and what breaks if it's stale. State whether your app reads authz data from the token or looks it up fresh, and why.
Intermediate Resource Level Authorization and IDOR.

Cluster: Can this user act on this specific object, not just this action type.

RBAC tells you a user may generally read orders. It does not tell you whether they may read order number 123, which belongs to a different customer. The gap between "may perform this action type" and "may perform it on this specific resource" is where Insecure Direct Object Reference (IDOR) lives: the endpoint authenticates the user, confirms they have the permission, fetches by ID, and returns it, never checking that the row belongs to the caller. This is one of the most common and damaging real world authorization bugs precisely because the role check passes and the code looks complete.

The fix is an object level check on every resource access: after loading the object, verify the caller's relationship to it (ownership, membership, sharing) before returning or mutating it. Unguessable IDs (UUIDs instead of ) are obfuscation, not authorization, they raise the cost of guessing but enforce nothing, and IDs leak through logs, referrers, and shared links. Treat every "get/update/delete by ID" path as guilty until it proves it checked who owns the thing.

Handle: Audit a set of "by ID" endpoints for one resource. For each, write the ownership/relationship check that proves the caller may touch that specific object. Identify at least one endpoint currently relying on the role check alone (an IDOR) and fix it.
Intermediate ABAC: Attributes, Context, and Conditions.

Cluster: Decisions computed from attributes of subject, resource, action, and environment.

Attribute Based Access Control computes the decision from attributes rather than static role membership: properties of the subject (department, clearance, manager of), the resource (owner, classification, amount), the action (read vs approve), and the environment (time of day, request IP, whether it's during business hours). This lets you express rules RBAC handles only by inventing a combinatorial mess of roles: "a manager may approve an expense only if the amount is under their approval limit and it belongs to an employee in their own department." In RBAC you'd need a role per limit per department; in ABAC it's one rule reading four attributes.

The power comes with real cost. Attribute rules are harder to reason about, harder to audit ("who can approve this?" no longer has a simple lookup answer, it depends on runtime data), and harder to test because the input space is large. A single over broad attribute condition can silently grant far more than intended, and the failure is hard to spot because no role looks suspicious. ABAC and RBAC are not enemies; mature systems often combine them, roles for coarse capability, attributes for the contextual conditions, which is why this rung sits above RBAC rather than replacing it.

Handle: Take one rule your role model can't express cleanly and write it as an ABAC policy: name the subject, resource, action, and environment attributes it reads, and the condition over them. Then write the two test cases that prove it grants and denies correctly at the boundary.
Advanced Privilege Escalation and the Enforcement Gap.

Cluster: The distance between policy as designed and policy as enforced.

A policy is only as good as its weakest enforcement point, and attackers hunt for the gap. Vertical escalation is a normal user gaining higher privilege (becoming admin); horizontal escalation is acting as a peer (touching another same level user's data). The classic vectors: mass assignment, where the client includes in a JSON body and the server blindly binds it to the model; a newly added endpoint that nobody wired the check into; trusting a client supplied tenantId or userId; the confused deputy problem, where a privileged service performs an action on behalf of unprivileged input without re checking; and TOCTOU (time of check to time of use) gaps, where state changes between the check and the use.

The defensive skill is a systematic sweep that proves every code path to a sensitive operation passes through enforcement, not just the paths the UI exposes. That means enumerating entry points (every route, job, message handler, GraphQL resolver, admin script), confirming each derives identity and permission from trusted state, and explicitly rejecting client supplied authority fields by allow listing what the client may set. The mindset shift from rung 2 ("the server decides") to here is from believing enforcement is everywhere to proving it, adversarially.

Handle: Enumerate every entry point to one sensitive operation (all routes/handlers/jobs that can trigger it). For each, document the enforcement it passes through. Find one gap (a mass assignable field, an unchecked path, a trusted client ID) and close it.
Advanced Multi Tenant Isolation.

Cluster: One customer can never reach another's data, as an invariant, not a habit.

In a multi tenant system, the most catastrophic authorization failure is cross tenant leakage: a query that returns rows belonging to a different customer because someone forgot a. Tenant isolation must be treated as an invariant enforced at a layer that cannot be bypassed, not a filter each query author remembers to add. The strategies trade off blast radius against operational cost: separate databases per tenant (strongest isolation, highest overhead), separate schemas (middle ground), or shared tables with a tenant discriminator column (cheapest, but one bad query is a breach). Database row level security or a scoped data access layer that injects the tenant filter automatically removes the chance for human error in the common case.

Tenancy interacts with everything below it: the tenant context must be derived from trusted state (the authenticated session), never from a client supplied tenant ID, or it becomes a trivial escalation vector (rung 7). Resource level checks (rung 5) must compose with tenant scope, owning an object is meaningless if the object belongs to another tenant. The architect's job is to make the default path safe: a new query, written by a new engineer who's never heard of your tenancy model, should still be scoped, because the scoping lives in the layer beneath them.

Handle: Pick a tenancy strategy for one data store and justify it by blast radius and cost. Then show where the tenant filter is enforced such that a query author cannot forget it, and trace one request proving the tenant context came from trusted state, not the client.
Expert Policy as Code: Externalizing the Decision.

Cluster: Separate deciding from enforcing; make policy a versioned, testable artifact.

Policy as code pulls authorization logic out of scattered if statements and into a dedicated, versioned, reviewable artifact, a policy expressed in a language like OPA's Rego or Amazon's Cedar. The conceptual backbone is the split between a Policy Decision Point (PDP), which answers "given this subject, action, resource, and context, allow or deny?", and a Policy Enforcement Point (PEP), the code at the resource that asks the PDP and obeys the answer. Your application code shrinks to "gather the inputs, ask, enforce the result," and the actual rules live where they can be tested, diffed in code review, and reasoned about as a whole.

The architectural tradeoff is where the decision runs. A centralized authorization service is consistent and easy to audit but adds a network hop and a dependency on the hot path. An embedded library or a co located sidecar evaluates locally (low latency, no single point of failure) but must be kept in sync with current policy and data. Either way, the hard part is feeding the decider the right data, the attributes and relationships it needs, without it becoming a distributed systems bottleneck or making N calls per request. The payoff is large: policies become testable in CI, explainable, and changeable without redeploying every service. (Verify Rego/Cedar syntax and API behavior against current docs before implementing.)

Handle: Express one real authorization rule as a standalone policy artifact (Rego/Cedar style), separating the decision from the enforcement call site. Write at least three policy tests (allow, deny, edge), and note whether you'd run it centralized or embedded, with the tradeoff that drove the choice.
Master Authorization Architecture, Auditability, and Model Fit.

Cluster: System wide authorization design, chosen by domain shape and built to be proven.

At the top, authorization is an architectural concern, not a per endpoint feature. The first judgment is model fit: RBAC for flat, job function capabilities; ABAC when decisions hinge on runtime conditions and context; ReBAC (relationship based, in the style of Google's Zanzibar) when the domain is a graph of objects and sharing, folders containing documents, teams nested in orgs, "can view because a parent was shared with my group." Picking by domain shape rather than by the model you used last time is the difference between a system that stays comprehensible and one that collapses into special cases. Most real systems blend models, and the architect names which does what and why.

The second concern is auditability designed in from the start: every decision should be explainable ("allowed because the user owns the resource and has the edit permission"), every grant and revoke logged, and access periodically reviewable and certifiable. Around this sit the durable principles, least privilege (grant the minimum), separation of duties (no single actor completes a sensitive transaction alone), break glass access (emergency elevation that is loud and logged), grant/revoke lifecycle, and policy tests running in CI so a rule change can't silently widen access. The master's deliverable is not a clever rule; it's a coherent authorization architecture whose decisions can be explained to an auditor and whose tradeoffs can be explained to other engineers.

Handle: For one real system, write a one page authorization architecture: choose RBAC/ABAC/ReBAC (or a blend) per concern with justification by domain shape, define the audit log entry for a decision (what makes it explainable), and list how least privilege, separation of duties, and break glass are enforced. Include one policy test you'd gate deploys on.


Part 4. High Level Lesson.

Authorization, RBAC, ABAC & Policy as Code: A Standalone Mini Course.

Authorization is the part of security that looks correct right up until it isn't. A logged in user sees their own data, the demo passes, and the bug, the endpoint where the check was never wired in, the tenant filter a junior dropped, the role field the client was allowed to set, stays invisible until someone finds it, usually the hard way. This lesson climbs ten levels: from the foundational split between "who are you" and "what can you do," through the models that answer "what can you do" (RBAC, ABAC, ReBAC), through the attacks that exploit the gaps between policy and enforcement (IDOR, privilege escalation, cross tenant leaks), and up to policy as code and full authorization architecture with auditability. Each level depends on the ones below it, the mental habits from level 1 ("never trust the client") are still exactly what you're checking for at level 10, just at architectural scale.

By the end you'll be able to: separate authentication from authorization correctly in any request lifecycle; design RBAC permission systems that don't explode; reason about what a token can and cannot promise; find and fix IDOR and privilege escalation bugs; design ABAC policies for contextual rules RBAC can't express; build tenant isolation that can't be forgotten; externalize authorization decisions into testable policy as code; and architect a whole system's authorization model so it can be explained to an auditor.

How to use this lesson: Read it top to bottom once for the full arc, then treat each level's "Prove it" line as a checklist item, the fastest way to actually learn this is to do the exercise against a real system you know, not just read the explanation. Ask questions out loud as you go; each level builds vocabulary the next level assumes you have.

The 10 Level Map.

Level 1, Authentication vs Authorization.

Capability: Cleanly separate "who are you?" from "what are you allowed to do?" and never conflate them.

Authentication answers "who are you?", it verifies a credential and produces a trustworthy identity, called a subject or principal. Authorization answers a completely different question, asked after: "given that we know who you are, are you allowed to do this specific thing to this specific resource?" A valid login is a passport, not a key, it proves identity at the border and grants entry to nothing specific. Treating "is logged in" as "is allowed" is the single most common beginner bug, and it's how a perfectly authenticated user ends up reading another customer's invoices.

Trace a request lifecycle: a credential arrives (untrusted input), authentication middleware validates it and attaches a trustworthy subject to the request context, if that fails, return 401 Unauthorized ("I don't know who you are"). The handler now has an identity but zero permission established. It must run a separate authorization check, a role check, an ownership check, a policy evaluation, before touching any data or side effect. If that check fails, return 403 Forbidden ("I know exactly who you are, and you can't do this"). These two codes are not interchangeable: 401 tells a client to re authenticate; 403 means re authentication will never fix anything, because the problem is permission, not identity. Collapsing them (or worse, hiding both behind a blanket 401 or 404) breaks client retry logic and muddies audits.

A valid credential only earns you past authentication (401 territory), a second, separate check still has to grant the specific action (403 territory) before anything touches data.

Authorization is a spectrum, not a toggle: coarse ("any logged in user," safe only when the underlying data is already scoped to the requester), role based ("this role can perform this action type," e.g. "only editors can publish"), and resource level ("this subject can act on this specific object," which needs the data loaded before it can be checked). A well built endpoint often chains all three. Note too that this holds regardless of mechanism, session cookies or JWTs, the authn/authz sequence is identical; tokens just add a wrinkle (claims can go stale) covered at level 4.

Prove it: Take one endpoint you've written. Mark the exact line where identity is established and the exact line(s) where permission is checked. If you can't find a distinct authorization line, write down precisely what's missing.

Level 2, The Server Decides, Always.

Capability: Internalize that the client is untrusted and every authorization decision must be enforced server side.

Every value arriving from the client, the resource ID in the URL, JSON body fields, headers, and especially anything that looks like role, isAdmin, tenantId, userId, is attacker controlled input. Front end authorization (a hidden button, a disabled menu, a route guard) is a usability feature, not a security control, because an attacker never uses your UI; they open DevTools, watch the network tab, then replay and modify the raw HTTP requests directly with curl or Postman. Hiding a Delete button proves nothing about whether is actually protected on the server.

The clean mental model: trusted state is anything the server derived itself from a source it controls, a session lookup, a database query keyed by the verified subject, a validated token's claims. Untrusted input is anything the client sent, URL params, body fields, headers, cookies (even a JWT is untrusted until its signature, issuer, audience, and expiry are verified). Authorization decisions must be derived entirely from trusted state; the client's opinion of its own permissions is never an input to that decision. This is the re derivation principle: the server re derives what a subject is allowed to do from its own data, fresh, on every request, which is also the only way revocation actually works, since a client supplied claim about itself can't be revoked by the server at all.

Defense in depth means every layer, hiding a button, disabling an input, a route guard, adds friction and reduces confused legitimate users, but only the server side check is load bearing for security; a locked display case with a broken stockroom door is still broken. And an unguessable URL (a UUID) is obfuscation, not authorization: it raises the cost of finding a resource ID but enforces nothing once that ID is known, and IDs leak constantly through logs, referrers, and shared links. The authorization check must run before any side effect (reads, writes, emails), never after.

Prove it: Find one place where authorization is enforced only in the UI. Write the raw HTTP request that bypasses it, and specify the exact server side check (with its trusted state source) that must exist to actually stop it.

Level 3, RBAC: Roles, Permissions, and the Grant.

Capability: Design a basic Role Based Access Control model, and check permissions rather than role names.

RBAC is the workhorse model. A role is a named bundle of permissions for humans to assign (editor, admin), it has no intrinsic power of its own. A permission is the fine grained capability the code actually checks, best named as a pair. The central discipline, violated constantly in real codebases: check permissions at the decision point, never role names. scatters policy across the codebase, it inverts the model (the role name is a convenience label for assigning humans, the permission is the actual capability) and breaks the moment you add a second role that should also qualify. The fix is one centralized function, that walks user becomes roles becomes permissions and returns a boolean; every check in the app calls it.

Users are assigned one or more roles; their effective permissions are the union across all roles (adding a role only expands capability, never reduces it, reducing means removing a role). Deny by default governs the whole model: absence of a permission resolves unambiguously to denied, and any error path in the permission lookup function must also fail closed (return false), never fail open. This aligns with least privilege, grant exactly what's needed, no more.

Checks should ask "does Alice hold?", never "is Alice's role editor?", because the permission, not the role name, is the actual capability.

RBAC's strength is auditability: "who can approve invoices?" is a plain graph query, find every role carrying that permission, then every user in those roles, no runtime evaluation needed, which is why access reviews (periodic certification that each user's roles are still justified) work cleanly under RBAC. Its characteristic failure is role explosion: every contextual exception ("editors, but only in marketing, on weekdays") spawns a new role until the role catalog balloons past comprehension. Watch for the tells, roles encoding data ownership  or environment conditions, these are attributes trying to squeeze through a role shaped hole, and they're exactly the pressure that motivates ABAC at level 6. For a bounded domain with clear job functions, though, RBAC is often the right, sufficient, and most auditable answer.

Prove it: Enumerate a small app's full permission list (verb:resource pairs), define three to five roles as bundles, assign sample users, and write one check at the permission level.

Level 4, Claims, Scopes, and the Token's Limits.

Capability: Read what an access token actually carries, and reason about staleness.

A token is a signed, portable statement about identity and context, a snapshot, accurate when issued, potentially stale by the time it's used. It carries claims: sub (subject/user id), iss (issuer, who signed it), aud (audience, which service it's meant for), exp/iat (expiry/issued at), plus private claims like roles, scope, tenant id. Before trusting any claim, the receiving service must run token validation in order: verify the signature (proves the issuer signed it and it wasn't tampered with), check the issuer is trusted, check the audience matches this service (a token for Service A must not be accepted by Service B, a subtle, commonly missed check), check expiry. Skipping straight to reading the payload before verification is one of the most consequential mistakes in this whole domain. (Verify specific validation library behavior against current docs, details vary by ecosystem.)

Two claims deserve special care. Scopes are not permissions. A permission belongs to the user ("what can Alice do at all"); a scope belongs to a delegation ("what did Alice let this third party app do on her behalf"). Scopes can only narrow access, never widen it beyond the user's own permission, the correct effective access is the intersection of user permissions and requested scopes, and checking only one side is a real vulnerability (an app requesting a broad scope from an unsuspecting user, or a user's underlying permission having been revoked while a wide scope token is still live).

The deeper structural issue is the snapshot problem: embedding roles/permissions/tenant id directly in a token is fast (no DB call) but goes stale the instant reality changes underneath it, a revoked admin role, a suspended account, a user who switched teams. Looking authorization data up fresh on every request stays current but adds latency and a hard dependency. Neither pole is universally correct; it's an explicit engineering tradeoff based on how fast revocation must take effect and what a stale grant would cost. A common middle ground: short lived access tokens (minutes) plus longer lived, server held refresh tokens that re fetch fresh claims on renewal, shrinking the staleness window without a per request lookup. Never put secrets, large blobs, or sensitive PII in a token, it's signed (tamper evident) but not encrypted (anyone can decode the payload).

Prove it: Decode a sample token, annotate every claim (origin + what breaks if stale) for at least two claims, and state, with rationale, whether your system embeds or freshly looks up each authz relevant claim.

Level 5, Resource Level Authorization and IDOR.

Capability: Move from "may this user perform this action type" to "may this user perform it on this specific object."

RBAC (level 3) tells you a user may generally read orders. It says nothing about whether they may read order number 123, which belongs to someone else. That gap is where IDOR (Insecure Direct Object Reference) lives: authentication passes, the role check passes (, action type authorization), the code fetches by ID and returns it, and nobody ever checked that row belongs to the caller (object level authorization, the missing third layer). This is one of the most common and damaging real bugs precisely because it looks complete on review: the query succeeds, the response looks right, nothing crashes. The gap is an absence, not an error.

The fix is a mandatory ownership check after the object is loaded and before it's returned or mutated. Note the order of operations, you must load the record to know who owns it, so the check can't be pushed entirely into upstream middleware; it lives with the data access. Unguessable IDs (UUIDs) are obfuscation, not authorization, they raise the cost of guessing an ID but enforce nothing once an ID is known, and IDs leak everywhere: URLs in logs and referrers, API responses that reveal related object IDs, shared links, webhook payloads, even error messages. Obfuscation is a speed bump; authorization is the gate, don't confuse the two.

The check spectrum runs from no check (full IDOR), through obscured IDs only (still no check), ownership check (single field comparison), membership check (caller belongs to a group authorized on the object), to relationship/sharing check (a table expressing arbitrary "X granted Y access"), the last being the doorway to ABAC. IDOR is the primary engine of horizontal escalation (a peer touching another peer's data at the same privilege level) as distinct from vertical escalation (gaining a higher tier), which is covered at level 7. Two structural pitfalls recur: the check exists on GET but not on PUT/DELETE (fix: a shared before filter covering all methods, not per method duplication that will eventually be skipped); and the check exists on the parent resource but not on sub resources reachable by their own IDs ( forgetting to verify the parent order's ownership). Also watch the 403 vs 404 tradeoff: returning 403 confirms a resource exists to someone not authorized to know that; 404 hides it, at some cost to legitimate debugging.

Prove it: Audit all "by ID" endpoints for one resource; write the ownership/relationship check that authorizes each specific object; find at least one IDOR relying on the role check alone, and fix it.

Level 6, ABAC: Attributes, Context, and Conditions.

Capability: Compute decisions from attributes of subject, resource, action, and environment rather than static role membership.

ABAC evaluates a rule over four namespaces every time: subject attributes (department, clearance, approval limit, note a role is really just one attribute among these, and ABAC encourages reaching underneath the role label to the facts it was proxying), resource attributes (owner, amount, classification, status), action attributes (read vs. bulk export are different even if both are "read" at the API layer), and environment attributes (time of day, IP, business hours flag, context independent of subject or resource). A canonical rule RBAC can't express cleanly: "a manager may approve an expense only if it's under their personal limit and belongs to their own department, during business hours." Encoding that in RBAC needs a role per department per limit combination; in ABAC it's one condition reading four attributes.

Think of RBAC to ABAC as a spectrum, not a binary switch: pure RBAC (every condition baked into role assignment, maximally auditable, brittle under dynamic conditions) becomes RBAC plus attribute guards (most common in production: roles for coarse capability, attributes for contextual gates) becomes full ABAC (roles become just one attribute among many, maximally expressive, hardest to audit). The cost of ABAC's power is real: auditability erodes ("who can approve invoice number 8842 right now?" no longer has a static answer, it depends on live attribute values), and testability gets harder (the input space is the Cartesian product of every attribute combination; you can't enumerate it, so you write boundary tests instead, exact threshold grants, one unit over denies, cross attribute mismatch denies).

The most dangerous failure mode is the silent overgrant: a condition one predicate too weak (checking organization id but forgetting team id) quietly grants a much wider set of access than intended, and, unlike RBAC's loud failure (forgot to assign a role becomes user complains), nothing looks suspicious in an access review, because there's no role to inspect, just under specified policy text. Attribute sourcing matters as much as the condition itself: attributes embedded in a token are fast but stale (level 4 problem, amplified, a stale approval limit claim after a demotion is worse than a stale role); attributes looked up live are current but add latency and a dependency; and the most dangerous source of all is trusting an attribute value supplied by the request itself (resource.owner read from a client field rather than fetched server side), attribute values must come from trusted, server side sources, never the caller. As ABAC rules accumulate, the natural evolution is to centralize evaluation into a dedicated Policy Decision Point (PDP), with application code as a thin Policy Enforcement Point (PEP) that gathers attributes, asks, and enforces, the architecture that policy as code (level 9) formalizes.

Prove it: Take one rule RBAC can't express cleanly, write it as an ABAC policy naming all four attribute namespaces and their sources, then write two boundary test cases (a grant and a deny) at the exact threshold.

Level 7, Privilege Escalation and the Enforcement Gap.

Capability: Think adversarially about the distance between designed policy and actually executing enforcement.

A policy is only as good as its weakest enforcement point. Vertical escalation is gaining a categorically higher tier (a regular user becoming admin), usually a broken role model or a skipped check. Horizontal escalation is acting as a peer against another peer's resources at the same tier, usually a broken resource level check (this is IDOR from level 5, viewed as an attack family). Five vectors recur constantly:

Mass assignment, a server binds an entire client payload directly to a model; if the model has a role or is admin field and nothing filters the binding, the caller sets it themselves. The fix is allow listing (explicitly enumerate permitted fields, reject everything else), never block listing, which fails silently the moment a new sensitive field is added and someone forgets to add it to the deny list.

The unchecked new endpoint, a route added after the "we have middleware, we're covered" assumption was made, but the middleware doesn't actually apply to it (a new port, a feature flagged path tested with a different stack, an admin API excluded "to simplify internal use"). The defense isn't trusting the belief that enforcement is everywhere, it's proving it, per entry point.

Trusting client supplied identity, reading tenantId or userId from a query param, body field, or a header passed through by an intermediate service, and using it to scope a query without verifying the caller is actually entitled to act as that entity. Identity must always be derived from trusted state (a verified token, a session lookup), never a plain field any caller or intermediary can set.

Confused deputy, a privileged component (a payment processor, a mailer, a job scheduler) acts on behalf of a less privileged caller without re validating whether that caller is authorized for the specific action; the deputy "owns" the privilege but was tricked about who it's really acting for. Fix: re validate identity and permission at every service boundary, not just at the outermost edge.

TOCTOU (time of check to time of use), the world changes between when a check runs and when the privileged action executes (a subscription lapses mid export; an ownership transfer happens between a check and a mutation). Hard to close generally; usually needs re validation at the point of effect, or binding the check to the exact state it was evaluated against.

The structural skill underlying all five is entry point enumeration: for one sensitive operation, list every code path that can trigger it, not just UI reachable routes, but every HTTP route/RPC/GraphQL resolver, background jobs, message consumers, cron tasks, admin CLI scripts, webhook handlers, DB triggers. For each, document what identity is established and from where, what permission is checked and where in the stack, and what happens on failure (fail open or fail closed?). An entry point you can't fully document, where you'd have to say "I assume the middleware handles it", is a candidate gap until proven otherwise. This is the shift from level 2's belief ("the server decides") to level 7's proof (trace every path and confirm it).

Prove it: Enumerate every entry point to one sensitive operation with the enforcement each passes through; find one real gap (a mass assignable field, an unchecked path, a trusted client ID) and close it, with a test proving the closure.

Level 8, Multi Tenant Isolation.

Capability: Design tenant isolation as an unbypassable invariant, not a habit any individual query author remembers.

In a multi tenant system, the worst authorization failure is cross tenant leakage, a query missing returns rows belonging to a different customer, silently, with no crash and no error, just the wrong data on screen. Relying on every engineer to remember the filter fails for structural reasons: new hires don't know the convention, copy pasted queries drop the clause "because it doesn't apply here," admin scripts and background jobs are assumed exempt because they're "not customer facing," and code review rarely catches one missing clause buried in a 200 line diff. If your tenancy model requires every query author to remember a filter, you don't have a tenancy model, you have a prayer.

Three physical isolation strategies trade blast radius against cost: separate database per tenant (zero cross tenant exposure from application bugs; high operational overhead, migrations and connection pooling multiply with tenant count; justified for regulated industries), separate schema per tenant (a bad query at least fails loudly rather than leaking silently; medium cost), and shared table with a tenant discriminator column (cheapest and most common; blast radius is total, one bad query exposes everyone, so the discriminator must be enforced at a layer that cannot be bypassed). The enforcement spectrum, fragile to structural: manual per query filtering (zero real enforcement) becomes ORM default scopes (centralized but has an "unscoped" escape hatch developers will eventually use) becomes a scoped data access layer that's initialized with tenant context and is the only path to the database from business logic, so there's no bypass surface becomes database row level security, where the database itself silently appends the tenant predicate to every query regardless of what SQL the application sends, enforced below the application's trust boundary entirely.

Just as identity in level 7 must come from trusted state, so must tenant context: never from a client supplied tenantId parameter or header, always derived from a validated token claim or a server side session, with the server independently verifying (against its own membership store) that the authenticated user actually belongs to whatever tenant is in play, even for users who legitimately belong to multiple tenants and switch between them. Tenant scope and object level ownership (level 5) compose rather than substitute: owning an object is meaningless if that object belongs to a different tenant, so the tenant filter should run first (structurally, at the DAL) and the ownership check runs on top of the already scoped result, if your ownership check code path accepts a raw unscoped object ID, you've reintroduced an IDOR underneath your tenant filter. The design target is default safe: a brand new engineer who's never heard of your tenancy model, using your standard patterns, should still get correctly scoped results, because the scoping lives in a layer beneath them, not in their memory. Watch cache keys too, a cached query result keyed without the tenant ID serves one tenant's data to another, and background jobs, which must serialize the tenant ID into the job payload at enqueue time (never rely on ambient worker process state, which can bleed between jobs).

Prove it: Pick a tenancy strategy for one data store and justify it by blast radius and cost; show the layer where the tenant filter cannot be forgotten; trace one real request proving tenant context came from trusted state, not the client.

Level 9, Policy as Code: Externalizing the Decision.

Capability: Separate the authorization decision from its enforcement, expressed as a versioned, testable artifact.

Once RBAC, ABAC, ownership checks, and tenant scoping are all scattered across services as hand written if statements, nobody can answer "who can do what" without reading a thousand lines of business logic, and every policy change risks being applied inconsistently across call sites. Policy as code pulls the rules out into a dedicated file (in a language like OPA's Rego or Amazon's Cedar) that's committed to source control, reviewed in PRs, and tested in CI like any other code. (Verify current Rego/Cedar syntax and API behavior against up to date docs, the concepts here are stable, the syntax details are not.)

The architecture splits into two roles. The Policy Decision Point (PDP) receives a structured query, subject, action, resource, environment, and returns allow/deny; it knows nothing about HTTP and enforces nothing itself, it only judges. The Policy Enforcement Point (PEP) lives in application code and does exactly three things: gather the inputs the PDP needs, ask the PDP, and act unconditionally on the answer (if deny, return 403; if the PDP is unreachable and you're fail closed, also return 403, never treat a failed PDP call as an implicit allow). This decision/enforcement split matters because the two concerns have different audiences and rates of change: policy is a security/business concern reviewable by non engineers reading a declarative file; enforcement is a software engineering concern about routing and status codes. Mixing them means neither group can do their job well.

The PEP never decides, it only gathers inputs, asks the PDP, and enforces the answer, including treating an unreachable PDP as a deny.

The deployment choice is the central architectural tradeoff. A centralized PDP service gives every service the same policy version simultaneously and a single, complete audit trail, and decouples policy deploys from app deploys, at the cost of a network hop per decision and a hard dependency in the request's critical path. An embedded policy engine (in process or as a sidecar) evaluates locally with no network hop and no single point of failure, at the cost of needing policy bundles synced to every instance (with a drift window while that propagates) and harder to aggregate audit logs. Most mature systems land on a hybrid: an embedded engine that periodically syncs its policy bundle from a central store, giving low latency local decisions with a centralized source of truth.

The hardest practical problem isn't the policy language, it's feeding the PDP the right attributes cheaply without turning every decision into an N call bottleneck. Mitigations: embed stable, low risk attributes (role, tenant) in the token so the PEP already has them; enrich attributes at the PEP (which already has the in flight request context) rather than making the PDP reach out for data mid evaluation; cache resource attributes with a short TTL where safe; and design policies around attributes you already have rather than inventing new expensive lookups. The payoff: a security review becomes a code review of the policy file; policy tests (allow/deny/edge cases) run in CI and block a merge that would silently widen access; rollback is a git revert; and some engines can return an evaluation trace, turning "why was I denied?" into an answerable question.

Prove it: Express one real authorization rule as a standalone policy artifact with the decision split from the enforcement call site; write three tests (allow, deny, edge); state whether you'd run it centralized or embedded, with the tradeoff that drove the choice.

Level 10, Authorization Architecture, Auditability, and Model Fit.

Capability: Treat authorization as a system wide architectural concern chosen by domain shape, and built to be proven after the fact.

The first master level judgment is picking models by domain shape, not by familiarity. RBAC fits flat, job function capability where the role set is small and stable and an auditor can sign a role permission matrix. ABAC fits domains where the right answer depends on runtime conditions, time, classification, account state, that can't be pre baked into a static assignment. ReBAC (relationship based, the Zanzibar pattern from Google's paper: access decided by graph reachability over stored tuples) fits domains that are fundamentally object graphs and sharing hierarchies, folders containing documents, teams nested in orgs, "can view because a parent was shared with my group." Real systems blend all three deliberately: name explicitly which model governs which concern ("admin console is RBAC," "document sharing is ReBAC," "export gets an ABAC overlay requiring a trusted network"), and route every decision from every model through the same unified audit trail. The failure mode to avoid is accidental blending, minting a role per resource instance (secretly simulating ReBAC badly with RBAC), or writing ABAC conditions that traverse an object graph inline (a sign the relationship logic belongs in a proper ReBAC store instead).

The second concern is auditability designed in from the start, with three parts. Explainable decisions: every allow/deny should be reconstructable as a plain sentence, "allowed because user alice holds role X which grants Y; no ABAC restriction applied", which means the decision log entry must capture not just the verdict but the policy rule or role grant that produced it and the attribute values evaluated at that moment, because the current state of the system is not a substitute for a historical snapshot. Logged grants and revokes: every change to who has what access is itself a tamper evident log event, separate from the decision log, together giving you a complete reconstructable history. Periodic access review / certification: standing access accumulates by default (a temporary project role that outlives the project); a scheduled review where designated owners certify or revoke each grant is the only thing that keeps least privilege true over time rather than just at grant time.

Around this sit four durable principles, and the master's job is making each one structural rather than a slogan. Least privilege, enforceable only if you can enumerate what a task actually needs and compare it against what's granted; roles defined by need, not copied from a senior teammate's account, with TTLs on temporary elevation. Separation of duties, no single principal completes a sensitive transaction alone (one approves, a different one executes); enforced in the workflow layer (holding state until a second, distinct principal authorizes), not just asserted in policy text. Break glass access, an emergency path that bypasses normal checks but is never quiet: it alerts immediately, expires automatically, and is reviewed post hoc every time; if it's used routinely, that's a sign the normal access model is too restrictive, not that break glass should become normal. Grant/revoke lifecycle, access has a full lifecycle (request becomes approve becomes provision becomes use becomes review becomes revoke), and the revoke half must be as reliable as the grant half, or access drifts upward forever.

Finally, policy tests in CI are the mechanism that keeps all of this true over time rather than just at design time: known allow, known deny, boundary, and regression cases, with the single highest risk rule in the system gated as a required CI check that blocks any merge silently widening access. The deliverable at this level isn't a clever rule, it's a one page architecture that names which model governs which concern and why, defines the audit log schema, and specifies exactly how least privilege, separation of duties, and break glass are enforced structurally, such that a stranger auditor could read it and get a correct, defensible answer to "why was this allowed?" without touching a debugger.

Prove it: Write a one page authorization architecture for one real system, model choice per concern justified by domain shape, the audit log entry schema for a decision, how least privilege/separation of duties/break glass are enforced, and one policy test you'd gate deploys on.

Glossary.
401 Unauthorized, the request lacks valid credentials; the server doesn't know who's asking. Despite the name, an authentication failure, not an authorization one.
403 Forbidden, the server knows exactly who you are and has decided you can't do this. The canonical authorization failure response.
ABAC, decisions computed from attributes of subject, resource, action, and environment. More expressive than RBAC, harder to audit.
Access review / certification, periodic human confirmation that a user's current access is still justified; revoking anything no longer needed.
Access token, a short lived signed credential (often a JWT) carrying claims a service can read without a callback to the issuer.
Action, the operation a subject attempts on a resource (read/write/delete/approve).
Allow listing, enumerating every permitted value and rejecting everything else by default; the safer counterpart to block listing.
Attribute, a property of subject/resource/action/environment a policy can evaluate.
Audience (aud), the token claim naming the intended recipient service; must be checked so tokens can't be replayed across services.
Audit log, an append only, tamper evident record of authorization decisions and sensitive actions.
Authentication, verifying identity; "who are you?"
Authorization, deciding what an authenticated identity may do; always follows authentication.
Blast radius, the maximum harm if a credential, role, or component is compromised.
Break glass access, an emergency escalation path that bypasses normal controls; must be loud, time bounded, and reviewed.
Cedar, AWS's open source policy language/engine, designed to be human readable and statically analyzable.
CI gate, an automated check (including policy tests) that blocks a merge or deploy on failure.
Claim, a key value assertion inside a token, trusted only as far as the signature and freshness are trusted.
Client side enforcement, authorization logic running in the browser/app; cosmetic only, never the sole enforcement point.
Condition, a predicate in an ABAC/policy rule that must be true for an allow.
Confused deputy, a less privileged caller tricking a privileged service into acting on its behalf.
Cross tenant leakage, one tenant's data becoming visible to another; the primary catastrophic multi tenant bug.
Decision/enforcement split, separating the PDP (evaluates policy) from the PEP (acts on the decision).
Defense in depth, layering independent checks so no single bypass causes total failure.
Delegation, granting a principal authority to act on behalf of another, typically within limits (OAuth).
Deny by default, access denied unless explicitly allowed; the safe starting posture.
Embedded authorization, policy logic baked into application if statements rather than an external engine.
Enforcement gap, the difference between where authorization should be checked and where it actually is.
Entry point enumeration, systematically listing every route/job/handler that can trigger a sensitive operation.
Environment attribute, request context properties independent of subject/resource (time, IP, alert level).
Explainable decision, a decision traceable to a specific rule, the attribute values that triggered it, and its owner.
Fail closed, deny access when the check itself fails or is unavailable; the safe default.
Fail open, grant access when the check fails; almost always a bug.
Grant, assigning a permission or role to a principal; should be logged and minimal.
Horizontal escalation, a user accessing another peer's data at the same privilege level (IDOR's signature pattern).
IDOR (Insecure Direct Object Reference), acting on a client supplied object ID without verifying the caller is authorized for that specific object.
Issuer (iss), the claim naming the identity provider that signed the token; must be checked against a trusted allowlist.
Least privilege, every principal holds exactly the permissions needed, no more.
Mass assignment, binding an entire client payload to a data model, letting unprivileged fields (role, is admin) be set.
Multi tenancy, one running instance serving multiple distinct customers with strict data isolation between them.
OAuth, a delegation framework letting an app act on a user's behalf via scoped access tokens.
Object level / resource level authorization, verifying access to this specific instance, not just the resource type.
OPA (Open Policy Agent), an open source policy engine evaluating Rego; a PDP embeddable as a library or sidecar.
Ownership check, verifying the caller is the owner (or authorized accessor) of the target resource.
Permission, a discrete capability; roles bundle permissions, checks ask for permissions.
Policy, a declarative statement of who may do what under which conditions; in policy as code, a versioned text artifact.
Policy Decision Point (PDP), evaluates a policy against a request; returns allow/deny.
Policy Enforcement Point (PEP), intercepts a request, calls the PDP, and enforces the response.
Policy testing, automated allow/deny/edge tests for (subject, action, resource, context) tuples, run in CI.
Policy as code, expressing authorization rules as versioned, machine readable, testable text rather than hard coded logic.
Principal, any entity (user, service account, API key, role) that can be granted permissions.
Privilege escalation, gaining more access than granted; vertical (higher tier) or horizontal (peer data).
RBAC, permissions bundled into roles, roles assigned to users; checks ask whether a role carries a permission.
ReBAC, access determined by a graph of relationships between subjects and resources; Zanzibar is the reference implementation.
Refresh token, a longer lived credential used to obtain a new access token without re authenticating.
Rego, OPA's declarative policy language.
Relationship check, traversing ownership/membership/sharing relationships to determine access; the ReBAC mechanism.
Resource, the thing being accessed (a row, endpoint, file, service).
Revoke, removing a permission, role, or token from a principal; must be prompt for compromised credentials.
Role, a named bundle of permissions representing a job function.
Role explosion, pathological role catalog growth as every edge case spawns a new role.
Row level security, a database feature filtering query results by session identity/attributes, structurally preventing cross tenant reads.
Scope, an OAuth string naming a coarse permission bundle a client app may use; narrows delegated access, never widens the user's own.
Scoped data access layer, a repository that always injects the tenant/discriminator filter, making an unscoped query structurally impossible.
Separation of duties, sensitive operations require multiple distinct principals, so no single actor can complete them alone.
Server side enforcement, authorization checks the caller cannot observe or bypass; the only enforcement that matters.
Signature verification, cryptographically confirming a token's issuer and integrity; must happen before trusting any claim.
Sidecar, a proxy process alongside an app that enforces policy centrally without modifying app code.
Snapshot (token snapshot), the claims embedded at issuance; may not reflect later permission changes.
Stale claim, a claim accurate at issuance but no longer accurate now.
Subject, the entity making a request, whose identity and attributes are evaluated.
Tenant / tenant discriminator / tenant isolation, a distinct customer sharing infrastructure; the column scoping its rows; the property that no tenant can reach another's data.
TOCTOU, a race where the conditions justifying a check change before the checked action actually executes.
Token validation, the full pre trust sequence: signature, issuer, audience, expiry.
Trusted state, data whose integrity the server itself guarantees (session, DB, verified claim), as opposed to untrusted input.
Untrusted input, any caller supplied data (URL, body, headers) that must never drive an authorization decision unvalidated.
Vertical escalation, gaining a categorically higher privilege tier than granted.
verb:resource permission, the naming convention pairing an action with a resource type.
Zanzibar, Google's relationship graph authorization system; the reference architecture for ReBAC (see also SpiceDB, OpenFGA).


Part 5. Authn Vs Authz.

Lesson 1, Authentication Is Not Authorization.
A stamped passport opens the border, not every room: proving who you are and deciding what you're allowed to do are two separate jobs, enforced at two separate points, and collapsing them into one is the single most common source of data leaks in web applications.

Tier: Beginner Lesson handle: An annotated protected endpoint that marks the exact authentication line and the exact authorization line(s), or a written note identifying what's missing.

Intuition.

Picture a busy nightclub on a Saturday night.

There is a bouncer at the front door. His job is narrow and specific: he checks your ID, confirms you are who you say you are, and decides whether you're old enough to be on the premises at all. When he waves you through, he stamps your wrist. That stamp says one thing, "this person is a verified adult who passed the door check." It does not say what you're allowed to drink, whether you're on the VIP list, whether you have a reserved booth in the back room, or whether you're allowed backstage.

Once you're inside, a completely different set of gatekeepers takes over. The host at the velvet rope by the VIP section looks at your wristband and cross checks it against the reservation list. The backstage manager asks for a laminate. The bartender checks whether your tab is open and whether your card is on file. Each of these checks is a separate, independent decision about a specific thing you want to do in a specific place.

The bouncer and the host are doing entirely different jobs, even though they're both "checking" something. If the nightclub collapsed those two jobs into one, if the bouncer just said "you're verified, you can do anything you want in here", people would walk into private rooms, help themselves to the VIP bar, and wander backstage. The bouncer's check is authentication: it establishes your identity and baseline eligibility. Every subsequent check is authorization: it decides whether this specific identity is allowed to take this specific action on this specific thing.

This is not a metaphor that breaks down at the edges. It maps almost perfectly to how web systems work:
The bouncer's stamp = your session cookie, JWT, or API key. Proof that you authenticated.
The door check = your application's authentication middleware, which validates that token.
The host, the backstage manager, the bartender = your authorization checks, which run at each endpoint before any privileged action or data access.

When you see a production incident where "user A was able to see user B's data," it almost always traces back to one failure: the application checked the stamp but forgot to check the list.

What's Actually Happening.

The two questions.

Every protected operation in a system can be understood as two sequential questions:
Who is making this request?, This is the authentication question. The answer is a subject (also called a principal): a trustworthy identity the system can reason about. "This request comes from user ID 4821, authenticated via a valid signed token." At this point, the system knows who, but has made zero commitments about what they can do.
Is this subject allowed to perform this action on this resource?, This is the authorization question. The answer is a binary decision, permit or deny, but the inputs are richer: the identity of the subject, the action they're attempting (read, write, delete, approve), and the specific resource they want to act on (this invoice, this document, this user record). "Is user 4821 allowed to DELETE invoice number 9973?"

These two questions feel related because they're both about security. But they are mechanically different:
Authentication happens once per request, at the perimeter, when the token or session is validated.
Authorization happens at every gate, potentially multiple times in a single request, once per resource or action the code touches.
Authentication is binary and stateless with respect to the domain: either the credential is valid or it isn't. Authorization is contextual: it depends on the relationship between this subject and this specific resource.

The request lifecycle.

Tracing a typical HTTP request through a server helps make the sequence concrete:

Step 1, Token arrives. The client sends a request with a credential: a Bearer token in the Authorization header, a session cookie, an API key. This credential is untrusted input. The server has not yet established who is making the request.

Step 2, Authentication middleware runs. The middleware validates the credential: checks the signature (for a JWT), looks up the session in the datastore, or verifies the API key against the database. If validation fails, the server responds with 401 Unauthorized, meaning "I don't know who you are." If validation succeeds, the middleware extracts a trustworthy subject (a user ID, a service account, an identity object) and attaches it to the request context. Authentication is now complete.

Step 3, The request reaches the handler. The handler has access to the authenticated subject. But now it must answer the authorization question before doing anything meaningful. Can this subject perform this action? On this specific resource?

Step 4, Authorization check(s) run. The handler (or a layer just before it) asks: is subject X allowed to do action Y on resource Z? This might be a simple role check ("is this user an admin?"), a resource ownership check ("does this user own this invoice?"), or a policy evaluation. If the check fails, the server responds with 403 Forbidden, meaning "I know who you are, but you're not allowed to do this." If the check passes, execution continues.

Step 5, Side effects happen. The database query runs, the record is modified, the email is sent. Side effects happen after authorization, never before.

Authentication happens once at the perimeter; authorization is checked again, per resource, inside the handler, and only after both pass do side effects run.

The critical insight is in step 3: the handler receives a trustworthy subject, but a trustworthy subject is not an authorized subject. Trustworthy means "we know who this is." Authorized means "this specific identity is allowed to do this specific thing." Those are different claims.

Why conflation is the number one beginner bug.

The most common mistake looks like this, in pseudocode:

This code successfully separates the authentication check (the guard) from the handler logic. But it has no authorization. Any authenticated user can fetch any invoice by knowing or guessing its ID. This is the classic IDOR, Insecure Direct Object Reference pattern: the only thing standing between user A and user B's data is whether user A can guess user B's resource ID. In a sequential integer system, that is trivially easy.

The fix is exactly one additional check:

Notice that the authorization check cannot happen before fetching the record, because the check depends on data inside the record (the ownerId). This is why authorization is not just a gate you add once at the front, it often lives in the handler, woven around the data access.

401 vs 403: they are not interchangeable.

This distinction matters more than it looks. Both are error responses, but they mean different things to clients:
401 Unauthorized means "I do not know who you are. Present credentials." A well behaved client receiving a 401 should prompt the user to log in, refresh the token, or re authenticate.
403 Forbidden means "I know exactly who you are, and you are not allowed to do this." No amount of re authentication will fix a 403, the problem is the permission, not the identity.

Returning 403 when you should return 401 (because authentication actually failed) confuses clients and breaks retry logic. Returning 401 when you should return 403 (because the user is authenticated but not authorized) sends the user through a pointless re login loop and leaks information, it implies that some authenticated user might be able to do this, which might be true but is often not what you want to communicate.

401 means "I don't know you"; 403 means "I know you, and the answer is no", mixing them up breaks client retry logic and leaks information about what exists.

The spectrum from coarse to fine.

Authorization is not a single dial set to "on" or "off." It is a spectrum from very coarse to very fine, and where you land on that spectrum determines what class of bugs you're exposed to.

Coarse authorization (any logged in user): The check is just "is there an authenticated subject?" This is appropriate for truly public facing authenticated content, a dashboard that shows only the current user's own summary data, with no way to specify a different user's ID. The authentication check and the authorization check are the same gate. This is the safest possible design only when the underlying data is already scoped to the requester.

Role based authorization (this role can perform this action type): The check asks whether the subject has a particular role, "admin," "editor," "viewer." This is appropriate for actions that are not resource specific: "only admins can create new user accounts," "only editors can publish articles." The check runs before or at the handler, without needing to load the specific resource.

Resource level authorization (this subject can perform this action on this specific object): The check asks whether the subject has permission to interact with the particular record being requested. This is the most precise form and the one most often missing. It cannot be pushed into generic middleware because it depends on data inside the resource.

These levels are not mutually exclusive. A well designed endpoint often performs multiple checks in sequence: "is this user authenticated? becomes do they have the 'editor' role? becomes do they own or have been granted access to this specific document?" Each check is its own authorization decision.

Session based vs token based authentication, the authz question is the same.

Beginners sometimes think that switching from session authentication to JWT authentication changes the authorization story. It does not.

With session based authentication, the server stores session state and the client sends a session ID. When the session ID arrives, the server looks it up and retrieves the subject. Authentication establishes the subject.

With token based authentication (e.g., a JWT), the server encodes claims directly into a signed token. When the token arrives, the server verifies the signature and extracts the claims. Authentication establishes the subject.

The mechanism is different. The authorization question is identical in both cases: "Is this subject, however we established it, allowed to do this thing?" Tokens add complexity around stale claims (the token was issued when the user had a certain role, but the role has since changed), but they don't change the fundamental structure of the authn/authz sequence.

The Workflow (copy this).

Use this workflow on any endpoint you're writing, reviewing, or auditing. It takes less than five minutes per endpoint and surfaces the most common beginner level authorization gaps.

Step 1, Find where identity is established.
Look for the authentication middleware or guard that runs before the handler. In most frameworks, this is a middleware function, a decorator, or a guard class. Confirm that it:
Validates the credential (signature, expiry, revocation if applicable)
Attaches a trustworthy subject to the request context (a user ID, user object, or claims map)
Returns 401 if the credential is absent or invalid

Mark this line or layer in your notes: "Authentication happens here."

Step 2, Find where permission is decided.
Scan the handler (and any service functions it calls) for the authorization check. Look for:
A check against a role attached to the subject
An ownership check comparing a resource field to the subject's identity
A call to a permission service or policy engine
A middleware that runs between authentication and the handler specifically to check permission

Mark this line or layer in your notes: "Authorization happens here."

Step 3, Check whether they are the same line.
If you cannot find a distinct authorization check, if the only check in the handler is "is the user object present?", you have no authorization. Write that down explicitly: "Authorization is missing."

Step 4, Verify the 401/403 distinction.
Confirm that authentication failures return 401 and authorization failures return 403. If both return the same status, the error semantics are incorrect.

Step 5, Identify the granularity.
Ask: what is the narrowest unit this check controls? Is it "any user," "this role," or "this specific user on this specific resource"? If it's "any user" but the data contains other users' private records, the check is too coarse.

Step 6, Annotate the endpoint.
Mark the code (or write a note) with:
Where authentication runs
Where authorization runs
The granularity of the authorization check
Any gaps

Produce the Artifact.

The artifact for this lesson is an annotated endpoint. Here is the template, fill in the blanks with your actual code and annotations.

How to use this on an endpoint with no authorization:

If you find an endpoint that is missing the authorization line entirely, fill in the GAPS section with a precise description of the bug:

This annotation is the deliverable. A senior engineer looking at this should be able to read your annotation and immediately understand whether the endpoint is safe or broken, without reading the surrounding code.

Pitfalls.

Pitfall 1: Treating "is logged in" as "is allowed"

The tell: the handler starts with and then immediately returns the requested data with no further check. The developer reasons: "only logged in users can hit this endpoint, so it's protected."

Fix: A successful authentication check establishes who is making the request, not what they're allowed to see. Add a second check that answers: is this specific user allowed to access this specific resource? The login check and the permission check are not the same check.

Pitfall 2: Checking authorization in the authentication middleware and nowhere else

The tell: the authentication middleware does something like "verify the token AND check that the user has role 'admin'", but there are no authorization checks in the handlers themselves. The logic reads: "if you get past the middleware, you're fine."

Fix: Authentication middleware is the wrong place for most authorization logic. The middleware doesn't know which resource is being requested, it hasn't seen the handler's route parameters yet. Coarse role checks are sometimes appropriate in middleware, but resource level checks must live in the handler where the resource is known. Authentication middleware establishes the subject; authorization logic uses that subject to make a contextual decision.

Pitfall 3: Using 401 and 403 interchangeably

The tell: all security related rejections return the same status code, usually 401. Or the application returns 404 for all authorization failures "to avoid leaking whether the resource exists." The HTTP semantics are collapsed into a single generic error.

Fix: 401 and 403 have distinct meanings with real downstream effects. 401 triggers re authentication flows in clients and browser credential dialogs. 403 tells the client the identity is known and the problem is permission, no amount of re authentication will fix it. Use them correctly. The "hide whether the resource exists" argument is sometimes valid (you don't want to reveal that a private resource exists to an unauthorized user), but the right tool for that is returning 404 after the 403 check fails on resources that should be invisible, not collapsing all error codes into 401.

Pitfall 4: Putting authorization in the UI and calling it done

The tell: the front end conditionally hides a button or a page based on the user's role. The API endpoint behind that button has no authorization check.

Fix: UI layer hiding is a usability feature, not a security control. Any user with basic developer tools can call the API endpoint directly, bypassing the UI entirely. Every enforcement decision must be made server side, at the API layer, on every request. The UI can mirror those decisions to create a better user experience, but the UI is never the source of truth for authorization.

Pitfall 5: One time authorization at the start of a request, nowhere else

The tell: the application checks "is this user an admin?" at the beginning of a request handler, then runs a series of operations, fetching multiple records, updating multiple fields, sending multiple messages, with no further checks. The developer reasons: "I checked at the top, we're good."

Fix: if a single request touches multiple resources, authorization must be checked for each resource independently. The check at the top established that the user is allowed to start this operation, it did not establish that every record fetched or modified along the way belongs to them or is within their scope. Each gate needs its own check.

Pitfall 6: Assuming the framework handles authorization

The tell: "I'm using framework, it handles security automatically." The developer has configured authentication (the framework's session handling, the passport strategy, the JWT middleware) and believes that authorization is included.

Fix: almost every framework that provides authentication does not provide authorization beyond the most basic role checks, and even those must be explicitly applied. Authentication and authorization are different concerns. Frameworks can provide the scaffolding, request context, middleware patterns, decorator utilities, but the actual permission logic is the developer's responsibility. Read the framework docs carefully: "requires authenticated user" and "requires permission to access this resource" are different features, and only one of them tends to be provided out of the box.

Terms Used.
Authentication (authn): The process of verifying that a credential presented by a client is valid and belongs to the identity it claims. Authentication establishes a trustworthy subject. It answers "who are you?" The output of a successful authentication is an identity the system can reason about.
Authorization (authz): The process of deciding whether a verified subject is permitted to perform a specific action on a specific resource. Authorization answers "are you allowed to do this?" It runs after authentication, potentially many times per request.
Subject / Principal: The verified identity making a request. After authentication, the subject is a trustworthy entity, a user, a service account, an API client. "Subject" emphasizes the role in an authorization decision; "principal" is a more general term for the identity.
Resource: The object of an authorization decision, the thing being accessed or modified. An invoice, a document, a user record, an API endpoint, a database row. Authorization checks are always relative to a resource.
Action: The operation being attempted on a resource. Read, write, delete, approve, publish. Authorization checks evaluate whether the subject can perform this specific action, not actions in general.
Permission: An explicit grant that a subject may perform a specific action. Permissions are what authorization checks look for. They are often bundled into roles for management convenience, but the check itself is against permissions, not role names.
IDOR (Insecure Direct Object Reference): A vulnerability where an application exposes internal identifiers (like database IDs) in URLs or parameters, and fails to check whether the requesting user is authorized to access the referenced object. Any authenticated user can reach any object by supplying its identifier.
401 Unauthorized: An HTTP status code indicating that the request lacks valid authentication credentials. The client should re authenticate. Despite the name, it signals an authentication failure, not an authorization failure.
403 Forbidden: An HTTP status code indicating that the server understood the request and knows who the requester is, but the requester does not have permission to perform the action. Re authentication will not help.
Deny by default: A security posture where access is denied unless explicitly granted. The authorization check returns "deny" if no matching permission exists, rather than "permit." This is the correct default.
Client side enforcement: An authorization check that runs in the browser or client application, typically hiding UI elements based on the user's role. Not a security control; trivially bypassed. Must be mirrored by server side enforcement.
Server side enforcement: An authorization check that runs on the server before returning data or executing mutations. The only enforcement that counts for security purposes.
Trusted state: Data or context that has been validated and can be reasoned about. After authentication, the subject identity is trusted state. Inputs from the client (request parameters, headers, body) are untrusted input until validated.
Untrusted input: Data arriving from the client that has not yet been validated. Route parameters, query strings, request bodies, and headers are all untrusted input. Resource IDs in URLs are untrusted input, they might point to records the requester does not own.

Going Deeper.

Read:
The OWASP "Broken Access Control" entry, this is consistently the top vulnerability in the OWASP Top 10, and nearly every example traces to the authn/authz conflation described in this lesson.
RFC 7235 for the formal definition of 401 and its relationship to the challenge header, compared against RFC 7231 for 403.

Practice:
Take any endpoint you have written or are working on and apply the six step workflow from this lesson. Annotate it using the template. If you cannot clearly mark two separate lines, one for authentication and one for authorization, write the annotation describing what's missing.
Find an open source project you use or admire. Pick three endpoints from its API layer and trace where authentication ends and authorization begins. Are the status codes correct? Is there resource level checking?

Bridge to Rung 2, The Server Decides, Always:
This lesson established that authentication and authorization are separate steps. But it left open a critical question: where must the authorization check run? The answer is not obvious to beginners, who often enforce permissions in the UI or in the client and believe that is sufficient. Rung 2 builds the complete case for why the server is the only trustworthy enforcement point, why client side checks are usability features not security controls, and what "the client is untrusted" means in practice. The separation you learned in this lesson is necessary, but it is only safe when both steps run on the server.


Part 6. Server Decides.

L02, The Server Decides, Always.
The disabled Delete button stops your grandmother, not your attacker: front end authorization is a UX feature; the only place a "no" is enforceable is the server.

Tier: Beginner Lesson handle: A raw HTTP request that bypasses a UI only control, paired with the server side check that must exist to stop it.

Intuition.

Picture a high end jewelry store. The display cases are locked, the velvet ropes are up, and big signs on every cabinet say "Staff Only, Do Not Touch." Out front, the salesperson only shows you pieces that match your budget. They never pull out the $50,000 rings for a customer who walked in wearing flip flops. That is your front end authorization: a thoughtful, well intentioned act of presentation.

Now picture the stockroom door at the back. It has a sign too, "Authorized Personnel Only", but the lock is broken. Anyone who ignores the sign and walks through that door has unrestricted access to every piece in the inventory.

The salesperson's careful curation is irrelevant. The stockroom is the vulnerability.

This is the exact relationship between UI controls and server side enforcement. Hiding the Delete button, greying out the Admin panel, collapsing a menu section behind a role check in your JavaScript router, these are the salesperson's careful curation. They make the experience coherent for legitimate users. They do absolutely nothing for someone who opens a terminal and types curl.

The stockroom lock is the server. If the server does not independently verify whether this subject is permitted to perform this action on this resource, the front end is theater. An attacker does not need to defeat your UI. They simply walk around it.

This lesson is about internalizing that mental model so deeply that every time you write a UI check, a small voice in your head immediately asks: "And what is the server check that enforces this?"

What's Actually Happening.

The client is fully attacker controlled.

This is the foundational fact. Everything that runs in the browser, every React component, every route guard, every conditional render, every disabled attribute on a button, executes on hardware that the attacker owns and controls. They can open DevTools and toggle disabled attributes. They can edit JavaScript at runtime. They can bypass your SPA entirely and send raw HTTP requests with curl, Postman, Burp Suite, or a few lines of Python.

There is no technical mechanism that prevents a user from sending any HTTP request they want, with any headers they want, any body fields they want, and any URL path they want. None. The browser is a convenience, not a constraint.

When you keep this fact front of mind, the implications cascade quickly.

Every client supplied value is attacker input.

Read that heading again slowly. It is not "most client supplied values" or "values from untrusted users." Every value that arrives in an HTTP request, URL path parameters, query string parameters, request body fields, HTTP headers, cookies, is attacker input. The attacker chose to send that value. They can send any value they want.

Consider the common shapes this takes:

URL path parameters. Your API has. The number comes from the client. The attacker can change it to, or. If the server does not verify that the requesting user is allowed to read document, not just "can read some documents," but specifically this one, you have an IDOR vulnerability (more on that at rung 5). The UI might not render a link to document. The server does not know that. The server sees a request. It must decide.

Request body fields. A form submission sends. The folderId is attacker input. They can send to try to create content inside a folder they do not own. The UI might only populate the dropdown with folders they have access to. The server must validate that the submitted folderId is one they are actually permitted to write to.

Role and flag fields. This is where developers make the most expensive mistakes. An API might accept on a registration endpoint, or in a profile update body. If the server reads role or isAdmin from the request and uses it to decide what the user can do, the user has simply told the server what permissions to give them. This is not a hypothetical, it has caused serious breaches in real systems.

Custom HTTP headers. Some internal architectures use headers like, or to pass identity information between services. If a client facing service passes these through without stripping and re deriving them from a trusted source, an external attacker can send whatever identity they want.

Hidden form fields. Classic web era pitfall. The server receives and bills the user zero cents. The field was hidden from the UI, not from the attacker.

Why UI controls fail as security.

Imagine a colleague telling you, "Don't worry, we removed the Admin Settings link from the navbar for regular users, so they can't access it." This is a deeply intuitive sounding but completely incorrect form of security reasoning. The reason it feels safe is that most users only interact with the system through the UI. If the link is gone, they never try the URL. Statistically, this works great, for legitimate users.

Attackers are not legitimate users. An attacker's workflow looks nothing like yours:
Open the app once to understand the general shape.
Open the browser's network tab and observe what API calls the UI makes.
Note the URL patterns, request formats, and headers.
Close the browser.
Open a terminal.
Replay and modify those requests directly.

Every UI only control, route guards, disabled buttons, hidden menus, disappears the moment the attacker leaves the browser; only the server's own check remains.

Step 4 is where your route guards, your disabled buttons, your collapsed menus, and your conditional renders all become irrelevant. The attacker has mapped the API surface. Now they probe it directly.

The question is never "did we hide it in the UI?" The question is always "what does the server do when it receives this request?"

Trusted state vs. untrusted input.

Here is the cleanest mental model to carry forward from this lesson:

Trusted state is information that the server already knows about the subject from a source it controls. The session store. The database. A lookup by the verified session token. The server issued the session token, the server controls what the session maps to, and the server can query what permissions that identity has.

Untrusted input is anything the client sent in this request. The URL. The body. The headers. Even a JWT in a header is, in a sense, untrusted until the server has cryptographically verified the signature and expiry, and even after verification, the claims inside only reflect permissions as of the time the token was issued, which may be stale.

The principle: authorization decisions must be derived entirely from trusted state. The client's opinion of its own permissions is not an input into the authorization decision. The server re derives everything from what it knows.

A concrete example. A user logs in. The server creates a session record in its own database, keyed to a session ID. The server sets a session id cookie. Now when a request arrives:
The cookie value (session id) is untrusted input, the client sent it.
But the server looks up session id in its own session store and retrieves the associated user id. That lookup result is trusted state.
The server then queries the database for what this user id is permitted to do. That query result is trusted state.
The authorization decision is made entirely from trusted state.

The client never told the server who they were or what they could do. The client only presented a token that the server used as a key to look up what the server already knows.

The client hands over only a key, every value the decision is actually based on comes back from the server's own store, never from the request.

The spectrum: defense in depth.

Hiding UI elements for unauthorized actions is not wrong. It is a legitimate part of good design. A user who cannot delete records should not see a Delete button, not because hiding it provides security, but because showing it provides a bad experience: they click it, get a 403, and are confused.

The error is treating UI hiding as a substitute for server enforcement rather than a complement to it. These two things belong in different mental buckets:

The first three rows are worth doing. They reduce support tickets, prevent accidents, and make the product feel coherent. They provide zero security because security is defined by what a determined adversary can achieve, and a determined adversary ignores all three rows entirely.

The fourth row is the only one that provides security. If you have only the first three, you have a locked display case with a broken stockroom door. If you have only the fourth, you have a slightly confusing but secure system. If you have all four, you have good design with real security underneath.

Defense in depth, in this context, means: every level adds friction, but only the server side check is load bearing for security. All other layers reduce noise and improve UX. None of them substitute for the check that happens after the HTTP request arrives.

The re derivation principle.

"Re derive" is the operative word. The server does not trust claims about identity or permissions that arrived in the request. It takes the session credential, looks up the session, gets a subject identifier, queries what that subject is permitted to do, and makes a decision, freshly, for every request.

This is slightly more expensive than "just read the role from the token." It is also the only way to ensure that when you revoke a permission, the revocation takes effect. If the server simply reads from a client supplied JWT and acts on it, then:
You cannot revoke the token early, it is valid until expiry.
You cannot change the role without reissuing the token.
An attacker who crafts a token with gets admin access (if signature verification is absent or broken).

Re deriving from trusted state sidesteps all three issues. The authoritative state of "what can this user do" lives in the server's own data store, updated in real time when you revoke, suspend, or change a role. Every request gets the current answer, not a snapshot from whenever the token was issued.

The Workflow (Copy This).

Use this process every time you are reviewing or building a feature that involves any kind of access restriction.

Step 1: Name the resource and the action.
What is the thing being acted on, and what is being done to it? "Document 4821, being read" or "Invoice 99, being deleted." Be specific. Vague action names hide gaps.

Step 2: Identify the UI control that restricts access.
Where in the front end does the product prevent an unauthorized user from doing this thing? A hidden button, a disabled input, a route guard, a conditional render, a filtered dropdown?

Step 3: Construct the raw HTTP request that bypasses it.
Ignore the UI entirely. What curl command or Postman request would let an attacker attempt this action directly? Write it down explicitly. Example:

If you cannot construct this request, look harder, there is always a direct HTTP call behind every UI action.

Step 4: Ask: "What does the server do with this request right now?"
Read the server side handler for this endpoint. Does it check authorization before executing? Specifically: does it verify that the authenticated subject is permitted to DELETE document 4821, not just that they are authenticated?

Step 5: Identify the trusted state lookup.
Where does the server get the authoritative answer? It should be querying its own data (session store, database, permissions table) with the subject's verified identity. If the check is reading a field that came from the client's request body or headers, that is not a trusted state lookup, that is an attacker input.

Step 6: Ensure the check runs before any side effects.
The authorization check must happen before the server reads the record, writes to the database, sends an email, or does anything else. An authorization check that happens after reading sensitive data is too late, you've already leaked information in error cases and timing side channels.

Step 7: Verify the failure case.
What does the server return when the check fails? It should be a (the server understood the request and the subject is authenticated, but they are not permitted to do this). The action should not be taken. No partial writes, no partial reads, no information leakage about whether the resource even exists, in some contexts, a 404 is more appropriate than a 403 to avoid confirming the resource's existence.

Any "No" branch in this flow is a concrete authorization gap, the workflow exists to force you down every branch, not just the happy path.

Produce the Artifact.

For every access controlled feature, fill out this template. Keep a copy per endpoint during a security review.

Work through this template for every endpoint in a system, especially the ones that modify state or return sensitive data. The gaps become obvious fast: if "Required server side check" is blank or says "none," that is a vulnerability.

Pitfalls.

Pitfall 1: Client side route guards treated as security boundaries.
The tell: the team says "only admins can access /admin, we have a route guard that redirects non admins." The route guard lives in JavaScript. Any request to API endpoints from a non admin is not blocked by the route guard, the route guard only controls what the SPA renders in the browser. If the API endpoints behind do not have their own server side authorization checks, every one of them is accessible to any authenticated user who calls them directly. Fix: treat the route guard as UX scaffolding only. Every API endpoint under an "admin only" path must independently verify the requesting user has the admin permission before responding.

Pitfall 2: Trusting hidden form fields or client supplied prices.
The tell: the server reads price, discount, folderId, ownerId, tenantId, or similar business critical values directly from the request body and uses them without validating them against authoritative server side state. The classic example is an e commerce checkout that accepts a unitPrice field from the client. Fix: never trust client supplied values for anything that has security or financial implications. Derive them server side: look up the price in your product table, look up the folder's owner in your folders table, derive the tenant from the authenticated session. The client's opinion of what these values should be is irrelevant.

Pitfall 3: Trusting a client sent role or permission claim.
The tell: the request body or a custom header contains, or, and the server reads that field and acts on it. This is the most direct form of privilege escalation: the attacker simply claims the role they want. Fix: the role or permission must be looked up from a server side source using the verified identity from the session. The client never states what they are allowed to do; the server looks that up independently.

Pitfall 4: Relying on unguessable or long URLs as authorization.
The tell: a resource is "protected" because its URL contains a UUID, a long random token, or some other hard to guess identifier. The reasoning is "if you don't know the URL, you can't access it." This confuses obscurity with authorization. Someone who legitimately has the URL (the document owner) might share it, log it, paste it in a bug report, or have it leak through a Referer header. Once the URL is known, the resource is fully accessible to anyone, there is no permission check, just knowledge of the URL. Fix: treat all URLs as potentially known. The authorization check must be present regardless of how the URL was discovered.

Pitfall 5: Validating input only in the SPA, not on the server.
The tell: input validation, length checks, format checks, allowed value checks, business rule checks, exists in the front end form but not in the server side handler. This is related to but distinct from authorization: even if the user is authorized to perform an action, they should not be able to supply malformed or out of range inputs. An attacker bypasses SPA validation trivially. Fix: all validation that has any security or data integrity implication must be re executed server side. Front end validation is for fast user feedback; server side validation is for correctness.

Pitfall 6: Authorization checks after side effects.
The tell: the handler reads the database record (leaking its existence), starts a transaction, or sends a notification email, and then checks authorization, rejecting unauthorized requests after the fact. In the worst case, the check never runs because an unhandled exception earlier in the flow short circuits it. Fix: the authorization check must be the first substantive thing the handler does, before any I/O, any database reads of the protected resource, and any mutations. Fail fast, fail before doing anything.

Terms Used.
Authentication: The process of verifying the identity of a subject, confirming "who are you?" before any access decisions are made. Rung 1 covers this in depth. Authentication is a prerequisite for authorization but does not imply any specific permissions.
Authorization: The process of deciding whether an authenticated subject is permitted to perform a specific action on a specific resource. This is the subject of this entire guide. A valid authentication grants nothing on its own.
Subject: The entity making the request and whose permissions are being evaluated, typically the authenticated user, a service account, or an API client.
Resource: The thing being acted on, a document, a record, an endpoint, a file, a database row. Authorization is always about a subject acting on a resource.
Action: What the subject is trying to do to the resource, read, write, delete, share, export. Authorization checks must be specific about the action, not just the resource.
Permission: A specific grant to perform a specific action, often expressed as a pair (e.g., ). Permissions are what authorization checks ask about.
Trusted state: Information that the server retrieved from a source it controls and trusts, its own session store, its own database, its own configuration. Authorization decisions must be derived entirely from trusted state.
Untrusted input: Everything the client sent in the request, URL, body, headers, cookies. Any of these values may have been crafted by an attacker. They are inputs to processing, not authoritative statements of identity or permission.
Client side enforcement: Authorization logic that executes in the browser or mobile app, route guards, hidden buttons, disabled inputs, conditional renders. Provides UX clarity for legitimate users; provides zero security because the client is attacker controlled.
Server side enforcement: Authorization logic that executes in server side code, after the request arrives and before any protected action is taken. The only mechanism that provides actual security.
Defense in depth: A security design principle where multiple independent layers of control exist, each adding friction. In authorization, UI hiding and server side checks are complementary layers, but only the server side check is load bearing for security.
IDOR (Insecure Direct Object Reference): A class of vulnerability where the server accepts a client supplied identifier for a resource and performs an operation on it without verifying the requesting subject is permitted to access that specific object. Bypassing a UI that only showed you "your" documents to access someone else's document by changing the ID is a textbook IDOR. Covered in depth at rung 5.
Deny by default: A design posture where access is denied unless explicitly granted. The secure starting position: no permission means no access. The alternative, allowing access unless explicitly denied, requires enumerating every forbidden case, which is intractable.
Obfuscation vs. authorization: Obfuscation hides a resource (long URL, unlisted page, hidden field). Authorization requires the server to independently verify that the requesting subject is permitted to access the resource regardless of how they discovered it. Obfuscation is not a substitute for authorization.
403 Forbidden: The HTTP response code that means "I know who you are, you are authenticated, and you are not permitted to do this." Distinct from 401 Unauthorized (which actually means "you are not authenticated, present credentials") and 404 Not Found (which is sometimes preferable to 403 to avoid confirming a resource exists).
401 Unauthorized: The HTTP response code meaning "you have not authenticated, I cannot determine who you are." Despite the name, this is the authentication failure code. See 403 for the authorization failure code.
Session: A server side record that maps a credential (typically a cookie or token) to an authenticated identity. Looking up the session from the credential is an example of deriving trusted state from an untrusted input (the credential itself).
Privilege escalation: An attack in which a subject gains permissions they were not granted, either vertically (gaining a higher privilege role, such as user to admin) or horizontally (accessing another user's resources at the same privilege level). Rung 7 covers this in depth.
Least privilege: The principle that every subject should operate with the minimum permissions necessary to perform their intended function, and no more. Relevant here as the design goal that server side checks enforce.

Going Deeper.

Read:
OWASP's entry on "Broken Access Control" (the top web application security risk in most recent rankings) gives a broad taxonomy of what goes wrong when server side enforcement is absent or incomplete. The IDOR specific entry under the API Security Top 10 is equally worth reading.
For the historical context on why "security through obscurity" fails reliably, the academic literature on Kerckhoffs's principle is a short and illuminating read.

Practice:
Take any application you have access to and open the browser's network tab. Record the API calls that the UI makes for an action you are authorized to do. Then ask: if someone sent this request with a different resource ID, what would the server do? Find one endpoint and trace the server side code to confirm (or discover) where the authorization check lives.
Set up a simple local API (any language, any framework) with two routes: one that checks a server side session for permissions before responding, and one that reads a role field from the request body. Send a crafted request to the second one. Experience the vulnerability directly.
Work through the Bypass + Server Check template from this lesson for five endpoints in a codebase you know. Document what you find.

Bridge to rung 3:
Now that enforcement is settled, it happens server side, derived from trusted state, the next question is: what exactly does the server check against? "Can this user do this?" requires a model for what users are allowed to do. The most common and well understood model is Role Based Access Control: users are assigned roles, roles bundle permissions, and the server checks whether the user's roles grant the required permission. Rung 3 builds that model precisely: what a role is, what a permission is, why checks should ask for permissions rather than roles, and how grants and revocations work. Carrying the mental model from this lesson into rung 3, always asking "where does the server get this from, and is that trusted state?", will immediately sharpen how you reason about RBAC implementation.


Part 7. Rbac Roles Permissions.

Lesson 3, RBAC: Roles Bundle Permissions.
Roles are job titles; permissions are the keys on the keyring that title hands you. Users get roles, roles carry permissions, and every check in your code asks for a permission, never a role name.

Tier: Novice Lesson handle: A full permission list (verb:resource pairs) for a small app, three to five roles defined as permission bundles with sample users, and one check written at the permission level.

Intuition.

Picture a mid sized office building, the kind with a ground floor lobby, open plan floors, a server room behind a steel door, a supply closet, and a rooftop access hatch.

Everyone who works there has a badge. But not all badges are equal. When you joined as a Janitor, facilities handed you a keyring with three physical keys: one for the supply closet, one for the utility corridor, and one for the freight elevator. When your colleague joined as a Software Engineer, her keyring had different keys: one for the main office floors, one for the server room, one for the rooftop (for antenna work). The building manager has a master keyring with almost everything.

Now imagine the security guard at each door. Every door has a sensor. When you badge in, the sensor does not ask: "Is this person a Janitor?" It asks: "Does this badge carry the key for this specific lock?" The title printed on your badge is irrelevant to the sensor. What matters is whether the right key is physically on the ring.

This is Role Based Access Control (RBAC) in one picture.
The role is the job title printed on the badge, "Janitor," "Engineer," "Manager."
The permission is each individual key on the keyring, "open:supply closet," "open:server room," "open:rooftop."
The grant is the act of cutting a key and adding it to a role's ring.
The check is the sensor at the door, and it asks about the key, not the title.

Why does this distinction matter so much? Because in real systems, roles change meaning over time. Maybe you promote the Janitor to Facilities Manager, now they need server room access too. If every door sensor was hard coded to ask "is this person a Janitor?" you would need to recode every sensor. But if the sensor asks "does this badge carry open:server room?" you simply add that key to the Facilities Manager ring. The sensors never change. The policy lives in the rings, not scattered across every enforcement point.

Software systems that forget this distinction end up with sprinkled across hundreds of route handlers, each encoding a slightly different assumption about what "admin" means. They are the equivalent of a building where every door has a different, hand painted rule: "JANITORS ONLY," "NO JANITORS," "ENGINEERS AND JANITORS BUT NOT AFTER 6PM." It becomes unmaintainable, contradictory, and impossible to audit. RBAC fixes this by moving the policy to one place: the role definition. Every door asks the same question in the same way.

What's Actually Happening.

The three layer stack.

RBAC rests on three entities and two relationships.

A user (or service account, or device, any principal) is assigned one or more roles. Each role is a named bundle of permissions. Each permission is a fine grained capability that code can check. The authorization decision is: does this user, through any of their roles, hold the required permission?

That's it. The elegance of RBAC is that the decision logic is uniform and trivially expressible as a graph walk: start at the user node, traverse to all role nodes, collect all permission nodes reachable from those roles, check whether the required permission is in that set.

A permission check is a graph walk, user to role to permission, never a direct lookup on the user or a comparison against the role's name.

Permissions as verb:resource pairs.

The most durable way to name permissions is as pairs, sometimes called the verb:resource permission pattern. You pick a small vocabulary of verbs (read, write, publish, delete, archive, approve, invite, export) and pair each with a resource noun (article, user, invoice, report, workspace). The result is an explicit, searchable, auditable capability list:

This naming convention earns its keep for several reasons. It forces you to enumerate every capability the system exposes, which is also a partial security audit. It makes each permission self documenting: means something to a human reviewer without needing a separate description. It makes the permission list grep able: you can find every place in the codebase where is checked, and you can find every role that carries it. Nothing is hiding.

The alternative, a single boolean flag per role, or a numeric privilege level, looks simpler at first but collapses quickly. A privilege level of "3" means nothing without a lookup table. A flag called can edit tells you nothing about what. Verb:resource pairs age well.

Roles as bundles, not values.

A role is just a human meaningful name attached to a set of permissions. Nothing more. It has no inherent power of its own; its power derives entirely from the permissions bundled inside it.

Note that roles often carry permissions the lower roles also carry, an editor can read articles, just as a viewer can. This redundancy is intentional and explicit. There is no implicit inheritance in flat RBAC; each role's bundle is fully enumerated. This explicitness is what makes the system auditable: you can hand anyone the role definitions table and they can answer "who can publish articles?" without running code.

The check: ask for permissions, not roles.

The central practice rule of RBAC, and the one most commonly violated, is this: your code checks permissions, not role names.

Compare these two implementations:

The first version encodes a policy assumption directly in the business logic: "only admins can delete articles." This is wrong for at least three reasons.

First, it scatters policy. When you later decide that a "content moderator" role should also be able to delete articles, you must find every check in the codebase and update it. You will miss some. The resulting system will have inconsistent, contradictory behavior.

Second, it makes policy invisible. You cannot look at the role definitions table and answer "who can delete articles?", you have to grep the codebase and hope nothing is hidden in a middleware layer.

Third, it inverts the model. In RBAC, roles exist to group permissions for convenient assignment. The role name is a convenience for humans managing users. The permission is the actual capability. Checking the role name is like the building sensor asking "are you a Janitor?" instead of "do you have the key?"

The right check, says exactly what it means. The implementation of has permission is a single function that walks user becomes roles becomes permissions. When you add "content moderator" to the set of roles that carry, every check in the codebase automatically reflects the change without modification.

Assigning users to roles.

Users are assigned roles out of band from the permission checks, typically at account creation, on an admin screen, or through a provisioning workflow. A user can hold multiple roles simultaneously. If Alice holds both "editor" and "billing viewer," she has the union of both role's permission sets.

The union model is standard for flat RBAC. It means role assignment is additive: adding a role can only expand a user's capabilities, never reduce them. If you need to reduce capabilities, you remove a role rather than adding a "deny" role (unless your RBAC system explicitly supports deny rules, which most simple implementations do not).

Deny by default.

An often forgotten axiom: if a user does not hold a permission, the answer is denied. There is no "maybe." There is no "check again." The absence of a permission in the user's effective set is an unambiguous no.

This means your authorization logic should never be structured as "allow unless denied", that's fail open. It should always be "deny unless allowed." The permission check returns true only when the permission is explicitly present. Every other condition, missing permission, error fetching roles, null user, resolves to denied.

This fail closed posture is one of RBAC's quiet strengths. The default state of any capability is "not granted." Granting is an explicit act. This aligns with the principle of least privilege: users start with nothing and receive only what they need.

Every branch except one explicit match resolves to denied, there is no fail open path.

Role explosion: the pressure at the edge of RBAC.

RBAC works beautifully when roles map cleanly to job functions. It begins to buckle when your domain has fine grained contextual rules that do not align with job titles.

Consider a content platform. You start with:

Clean. Then product says: "Editors should only be able to edit their own articles." Now you have contextual logic (ownership) that flat RBAC cannot express, a permission like cannot encode "but only for articles you own." You either push the ownership check into the permission check function (mixing RBAC with resource level logic), or you keep it flat.

Then: "Premium editors can publish without approval; standard editors cannot." Now you have:

Then: "Some editors are also moderators and can delete anyone's articles." Then: "Regional managers can approve invoices only for their region." Then: "Contractors have all editor permissions except workspace:configure."

Each of these contextual exceptions spawns new roles, or starts being encoded as conditions inside the permission check, or leaks into business logic as. The role list grows from four to forty. Nobody fully understands who can do what. Onboarding a new employee means a 30 minute conversation about which obscure role to assign them.

This is role explosion, and it is not a sign that you built RBAC wrong, it is a sign that your domain has outgrown what flat RBAC can express cleanly. It is the pressure that motivates Attribute Based Access Control (Rung 6), where policy is expressed as conditions over attributes rather than by enumerating named roles.

RBAC's sweet spot is domains where job functions map naturally to access needs, and where the number of distinct permission bundles is small (typically under a few dozen roles). Most CRUD apps, internal tools, SaaS platforms with a small set of plan tiers, and enterprise software with defined departments live comfortably in this range.

Hierarchical roles: a spectrum.

Flat RBAC, where each role's permission set is fully explicit, is the simplest and most auditable form. Many systems add role hierarchy: a "publisher" role inherits all permissions of the "editor" role automatically, which inherits from "viewer." This reduces redundancy in the role definitions and makes it obvious that higher roles subsume lower ones.

Hierarchical RBAC reduces the maintenance burden when you add a new base permission, you add it to "viewer" and every higher role automatically gains it, but it introduces a new reasoning burden: to understand what a "publisher" can do, you must walk the inheritance chain rather than reading a flat list. For systems with deep inheritance, this can become its own kind of opacity.

The spectrum runs:
Flat RBAC: every role's permissions listed fully. Most explicit, easiest to audit, most redundant to define.
Hierarchical RBAC: roles inherit from parent roles. More concise, slightly harder to audit.
Parameterized roles / scoped roles: roles carry a scope parameter, like. This is where flat RBAC begins to blur into ABAC.
ABAC: no roles at all (or roles as one attribute among many). Maximum expressiveness, maximum complexity. Rung 6 covers this.

The progression is a tradeoff between expressive power and auditability. RBAC audits cleanly ("who holds?") because the answer is a simple graph query. ABAC audits harder because the decision involves evaluating conditions against runtime attributes.

In hierarchical RBAC, a higher role's true permission set is the union of its own plus everything below it in the chain, you must walk the chain to know what a role can do.

Auditability: RBAC's structural strength.

One of RBAC's most underappreciated properties is how well it answers the access review question: "Who can do what?"

To answer "who can approve invoices?" in a well designed RBAC system:
Find every role that carries. (One database query or grep.)
Find every user assigned to those roles. (One more query.)

That's it. The answer is a list of names. No runtime evaluation. No attribute conditions to reason about. This makes RBAC systems friendly to compliance audits, where an auditor literally needs to sit across from you and walk through who has access to sensitive capabilities.

Access reviews, periodic certifications where a manager confirms their reports still need the roles assigned to them, are straightforward because the question "does Alice still need the editor role?" has a clear yes/no answer. There is no ambiguity about whether Alice qualified for last Tuesday because of some context that no longer applies.

This auditability advantage is meaningful enough that many teams deliberately choose to stay with RBAC even when their domain starts pushing on its edges, accepting some role explosion rather than moving to ABAC and losing the clean "who can do what" story.

The Workflow (Copy This).

Follow these steps when building RBAC into an application from scratch.

Step 1: Enumerate all resources.
List every noun your application manages. For a content platform: article, user, invoice, report, workspace. Be specific, if "document" and "template" have different access rules, they are different resources.

Step 2: Enumerate all actions per resource.
For each resource, list the verbs that make sense. Not every verb applies to every resource. A resource that can only be read gets only a read permission. Typical verbs: read, write (create/update), delete, publish, archive, approve, invite, export, configure. Keep the verb vocabulary small, if you have 20 verbs and 15 resources, you have 300 possible permissions and most combinations will be meaningless.

Step 3: Write the full permission list as verb:resource pairs.
Write them all down, one per line. This becomes your canonical permission registry. Every check in code should reference a string from this list and only from this list.

Step 4: Group permissions into roles.
Start from your real job functions or user types. Sketch each role's bundle. Verify that the role name describes a coherent identity, if you cannot explain in one sentence who belongs in this role, it may be a sign of premature role creation. Aim for the smallest set of roles that covers your real user types.

Step 5: Verify coverage.
For each permission, confirm at least one role holds it. Permissions that no role holds are dead capabilities, either delete them or add them to an appropriate role. For each role, verify no permission is obviously wrong, a "viewer" role carrying is a policy error.

Step 6: Assign sample users.
Before writing code, assign two or three sample users per role. For each user, trace their effective permissions. Ask: "Would a real person in this role be comfortable with exactly this access? Nothing more, nothing less?" This is a lightweight threat model for your authorization design.

Step 7: Implement has permission centrally.
Write one function (or one middleware) that accepts a user (or user ID) and a permission string, loads the user's roles, collects the effective permission union, and returns a boolean. This is the only place in the codebase that knows how to evaluate role membership.

Step 8: Write all checks against permissions, not role names.
Every route handler, every service method, every API endpoint that needs authorization calls. No string comparison against role names. No anywhere in business logic.

Step 9: Default deny.
Ensure that any path through has permission that does not find the permission explicitly present returns false. Verify this includes: null user, missing roles record, database error fetching roles, empty roles list.

Step 10: Document and store the role definitions.
Keep the permission list and role bundles somewhere version controlled and human readable. This is your policy document. It should be reviewable without running code.

Produce the Artifact.

Here is a complete worked example for a small content platform. This is the artifact this lesson's handle refers to, a permission list, role bundles, sample users, and one permission level check.

Pitfalls.

Pitfall 1: Checking role names instead of permissions.
The tell: your codebase contains or outside of the central has permission implementation.
Fix: Extract every role name check and replace it with the corresponding permission check. Add a lint rule or code review checklist item that flags direct role name comparisons in route handlers and service methods.

Pitfall 2: The one mega admin role.
The tell: "admin" is assigned to roughly half the company, because it is the only role with access to the specific permissions each person actually needs. New employees get assigned admin because it is easier than figuring out the right minimal role.
Fix: Audit what each "admin" user actually uses. Create narrower roles that bundle only the needed permissions. Admin should exist but should be rare and reviewed, not the default escape hatch.

Pitfall 3: Modeling data as roles.
The tell: you have roles like, role names that encode a specific data object's identity. Your role count is growing proportionally to your data.
Fix: Data scoped access is not what flat RBAC is for. Either add a resource level ownership check alongside the RBAC permission check (Rung 5), or move to a relationship based model where the edge between a user and a resource carries the permission. Roles should map to job functions, not data rows.

Pitfall 4: Baking environment conditions into roles.
The tell. Roles are proliferating because you are encoding time, geography, and account state into role names.
Fix: These conditions are attributes, not roles. When your role names start carrying conditions, you have hit RBAC's expressiveness ceiling. Consider whether ABAC, or a thin condition layer on top of RBAC, is the right next step. Do not keep spawning roles, the set will become unmanageable.

Pitfall 5: Forgetting deny by default in error paths.
The tell: has permission returns true when the database query fails, on the grounds that "the user probably has access and we don't want to break their session." Or the function returns true for unrecognized permission strings, treating unknown permissions as implicitly allowed.
Fix: All exception paths in has permission must return false. Unrecognized permission strings must return false. The cost of incorrectly denying a legitimate request (user sees a 403, contacts support) is far lower than the cost of incorrectly allowing an unauthorized one.

Pitfall 6: Treating the role list as append only.
The tell: new roles are added whenever a contextual exception arises, but old roles are never retired. The role registry has accumulated dozens of roles, some of which no user holds, some of which overlap confusingly, and nobody is sure which are still relevant.
Fix: Treat the role registry as a versioned policy artifact. When you add a role, document why it exists and what user archetype it serves. Schedule periodic reviews, at least annually, to prune roles that no current user holds and merge roles whose permission sets are now identical.

Terms Used.
Authorization, The decision about what an authenticated principal is allowed to do. Distinct from authentication (identity verification).
Principal, Any entity (user, service, device) that can be assigned roles and evaluated for permissions.
Role, A named bundle of permissions assigned to users. Represents a job function or user type. Has no intrinsic power; its power derives from its permissions.
Permission, A fine grained capability, expressed as a pair, that code checks at enforcement points.
RBAC (Role Based Access Control), An authorization model where permissions are grouped into roles and users are assigned roles. The decision logic walks user becomes roles becomes permissions.
Grant, The act of adding a permission to a role, or adding a role to a user. An explicit, auditable action.
Revoke, The removal of a permission from a role, or a role from a user.
Deny by default, The posture that access is denied unless explicitly granted. Absence of a permission resolves to denied, not "unknown."
Least privilege, The principle that a principal should hold exactly the permissions needed for their function, no more.
Verb:resource permission, A naming convention for permissions that combines an action verb with a resource noun, such as or.
Role explosion, The uncontrolled growth of the role registry as contextual exceptions are encoded as new roles rather than as attributes or conditions.
Audit log, A tamper evident record of who did what and when. RBAC's simple graph structure makes "who can do X" queries straightforward.
Access review, A periodic process where role assignments are certified as still appropriate. RBAC supports this cleanly because role membership is a first class, queryable record.
Fail closed, When a system encounters an error in the authorization path, it denies access rather than defaulting to allow.
Separation of duties, The practice of requiring more than one principal (or role) to complete a sensitive operation, preventing unilateral abuse.
Subject, In the context of an authorization check, the entity (user, service) requesting access.
Resource, The object being accessed, an article, invoice, workspace, etc.
Action, What the subject is trying to do to the resource, read, write, delete, approve.
Authorization, The decision about whether the subject may perform the action on the resource.
403 Forbidden, The HTTP status code indicating that the server understood the request but the authenticated principal is not authorized to perform it (as distinct from 401 Unauthorized, which means the request lacks valid credentials entirely).

Going Deeper.

Read:
Review the OWASP Authorization Cheat Sheet for a practitioner level checklist of common RBAC implementation mistakes.
NIST Special Publication 800 162 provides the formal taxonomy of RBAC models (flat, hierarchical, constrained), useful when you need to decide which variant your system warrants.

Practice:
Take an existing codebase you know well and grep for or roles.includes. For each match, identify the underlying permission it is trying to enforce, name that permission as a pair, and rewrite the check.
Enumerate all the permissions in a small app you have built or use. How many distinct job function shaped bundles emerge naturally? If the number exceeds fifteen before you have modeled any contextual variation, ask yourself whether some of those are really attributes rather than roles.
Try to define a role for a user who needs access to invoices only for their own department. Notice where flat RBAC forces you either to create a data keyed role  or to push the condition into a separate check. That tension is the lesson.

Bridge to Rung 4:
You now know that authorization decisions depend on what permissions a user holds. But in most modern systems, APIs, microservices, mobile apps, the server does not look up the user's roles on every request. Instead, it reads from a token: a compact, signed data structure the client presents. That token carries claims about the user, and often carries scopes that describe what the token itself is permitted to do. Rung 4 asks: what is actually inside that token, how do you read it correctly, and when are the permissions it carries stale? The gap between "user has permission" and "token says user has permission" is where a whole class of authorization bugs lives.


Part 8. Claims Scopes Tokens.

L04, Claims, Scopes, and What a Token Can't Promise.
A token is a photograph of your permissions at one moment, accurate when taken, possibly out of date when shown.

Tier: Novice Lesson handle: A decoded sample token with every claim annotated (origin + staleness risk) for at least two claims, plus a written embed vs fresh lookup decision with stated rationale.

Intuition.

Picture a hotel. You arrive at the front desk, hand over your ID, and the system confirms who you are. Then it hands you a keycard. That keycard does not know who you are, it carries a short list of encoded instructions: floors 3, 7, gym, pool, no executive lounge. Every door reader trusts the card without calling the front desk. The system is fast and distributed. Hundreds of doors can make decisions in milliseconds without any network round trip.

Now imagine the front desk upgrades you to a suite on the executive floor after you've already gone upstairs. Your old keycard still opens floors 3, 7. The executive lounge door still refuses you. The card was accurate when it was made. The hotel's database now says something different. Until you go back to the desk and get a new card, or until the old card's encoded expiry time passes and you're forced to re authenticate, the card is lying about what you're entitled to.

This is the central tension of token based authorization. The token is a signed, portable, self contained claim about who you are and what you've been granted. That's what makes it powerful: any service holding the token can verify it without calling anyone. That's also what makes it dangerous: a token is a snapshot, and snapshots go stale.

Every decision you make about tokens, how long to make them live, what to put inside them, whether to trust the embedded grants or always call back to the source of truth, is a tradeoff between that speed and that staleness. This lesson is about understanding what's inside the photograph, learning to read it critically, and making deliberate decisions about when to trust it.

What's Actually Happening.

The structure of an access token.

Access tokens used in modern systems are often JSON Web Tokens (JWTs), though the concepts here apply to any signed, structured token format. A JWT is three base64url encoded segments separated by dots: a header, a payload, and a signature. You can decode the header and payload without any secret, they are not encrypted, only signed. The signature is what makes tampering detectable.

The payload is a JSON object containing claims, key value pairs that assert facts about the token's subject and context. Some claims are registered (standardized across implementations), others are private (defined by the issuer for their own purposes).

Common registered claims include:
sub (subject): The identifier for the entity the token is about, typically a user ID or service account ID. This is who the token speaks for.
iss (issuer): Who created and signed the token, your auth server, an identity provider, a cloud platform's STS.
aud (audience): Who the token is intended for, which service or API should accept it. A token issued for your payments API should be rejected by your messaging API.
exp (expiry): Unix timestamp after which the token must not be accepted.
iat (issued at): When the token was created.
nbf (not before): Earliest time at which the token is valid (less commonly used).

Common private/application claims include:
roles or groups: A list of roles assigned to the subject at issuance time.
scope: A space separated string (or array) of OAuth scopes, the permissions delegated to the requesting application.
email, name, org id, tenant id: Profile and context data baked in for convenience.
jti (JWT ID): A unique identifier for this specific token, used in revocation schemes.

Trusting a token means trusting the issuer and the signature.

When a service receives a token, the first thing it must do, before reading a single claim, is verify the signature. The issuer signs the token with a private key; the service verifies it using the corresponding public key (for asymmetric signing, the common case). If the signature doesn't verify, the token was tampered with or forged and must be rejected outright.

After signature verification, the service must check:
Issuer (iss): Is this token from an issuer I trust? A token from an unexpected issuer could be from an attacker's auth server.
Audience (aud): Is this token addressed to me? A token meant for service A should not be accepted by service B.
Expiry (exp): Has the token expired? An expired token must be refused regardless of what else it says.

Only after all three pass is it reasonable to read the claims inside and act on them. This order matters: skipping signature verification and going straight to the payload is one of the most consequential mistakes in access control implementation. Never read claims from an unverified token.

Every check must pass, in order, before a single claim is trusted, skipping any step reopens the door to forged, misdirected, or expired tokens.
Note: The specifics of token validation, which libraries to use, how public keys are fetched or cached, how clock skew is handled, vary by ecosystem and change over time. Always check the current documentation for the JWT library you are using. The logical steps above (verify signature, check issuer, check audience, check expiry) are stable; the implementation details are not.

Scopes and permissions are not the same thing.

This is one of the most widely confused distinctions in auth, and getting it wrong leads to real security holes.

Permissions are properties of the user (or subject). They express what that user is allowed to do on the system. They come from your authorization model, roles, groups, direct grants, and they live in your database or policy store.

Scopes are properties of the delegation. When a user authorizes an OAuth client application to act on their behalf, they grant that application a scope: a ceiling on what that application may do using the user's identity. Scopes are the mechanism by which users delegate subsets of their own access to third party or first party apps.

The key insight is that scopes can only narrow what an application can do, never widen it. If a user has permission to and, but they authorize an app with only the scope, that app can only read invoices even though the user could write them. The scope restricts the delegation.

Conversely: if a user only has permission, no amount of requesting a broader scope like will give the application write access. The user cannot delegate authority they don't have. Scopes are a ceiling that sits under the user's own permission ceiling.

This means that in a properly designed system, the effective access of a request is:

Both must be checked. Checking only scopes misses the case where a user's permissions have been revoked but a previously issued token still carries a wide scope. Checking only permissions misses the case where a user authorized only a narrow delegation.

In practice, many internal applications don't use OAuth delegation at all, the user's session token or service credential carries the user's full permissions, and there is no separate scope layer. In those cases, the distinction collapses: the token carries permissions directly. But in any system involving third party integrations, OAuth flows, or fine grained app level access control, the distinction is critical.

The snapshot problem: claims go stale.

Here is the trap. Baking roles, permissions, and group memberships into a token is convenient: any service can make authorization decisions without a database call. But the moment you issue that token, it begins to diverge from reality.

Scenarios that produce stale claims:
Role revocation: A user is removed from the admin role because they changed jobs or were found to be misusing privileges. Their existing token still carries until it expires.
Account suspension: A user is suspended for policy violations. Their token is still valid; expiry could be hours away.
Organization changes: A user moves from team A to team B. The team id claim in their token still says team A.
Permission model changes: Your system adds a new sensitive permission to a role that was previously harmless. Every existing token carrying that role was issued before the change.
Data sensitivity reclassification: A resource that was broadly readable is reclassified as restricted. Tokens issued before the reclassification still imply broad access.

The token still says "admin" for up to an hour after the database says otherwise, embedded claims trust the snapshot, not the present.

The snapshot problem does not mean you should never embed claims. It means you need to be deliberate about which claims you embed and how long tokens live.

The embed vs fresh lookup tradeoff.

There are two poles:

Embed authorization data in the token. The token carries roles, scopes, maybe even full permission lists. Services make decisions entirely from the token payload. This is fast (no extra network call), resilient (works even if the auth service is down), and simple (one artifact carries everything). The cost is staleness: changes in the auth model take effect only when tokens are reissued.

Look up authorization data fresh on every request. The token carries only a stable identifier, the subject's ID. The service calls an authoritative store (database, policy service, cache) to get current roles and permissions at decision time. This is current (revocation takes effect immediately), but adds latency, creates a dependency on the lookup service, and is more complex to operate.

Between these poles is a continuous spectrum:

The right position on this spectrum depends on the system's requirements:
How fast must revocation take effect? If you fire an employee, how long is acceptable for their access to linger? Minutes is often fine for low stakes systems. Seconds or instant matters for privileged or high security contexts.
What is the cost of a stale decision? A stale theme preference claim is harmless. A stale billing admin claim is not.
What is the cost of a lookup? A lookup at every request adds latency and creates a dependency. If the lookup store goes down, do you fail open or closed? What does that mean for availability?
Can you use short lived tokens with refresh? A common middle ground: access tokens expire quickly (minutes to a short number of hours), refresh tokens are longer lived but opaque and stored server side. When the access token expires, the refresh token is used to get a new access token, which gets fresh claims. This shrinks the staleness window without requiring a per request lookup.

Neither pole is universally correct. The choice is an engineering decision that should be made explicitly, documented, and revisited when requirements change.

What must never go in a token.

Because tokens are base64url encoded and can be decoded by anyone holding them, they are not confidential. They are integrity protected (the signature prevents tampering) but not secret (anyone can read the payload).

Never put in a token:
Secrets: Private keys, API credentials, passwords. If a token is logged or leaked, these are exposed.
Large data blobs: Tokens are transmitted in HTTP headers with every request. Large tokens inflate every request. Keep them small.
Sensitive PII that doesn't need to be there: Only include the fields services actually need to make decisions.
Mutable state you'll need to revoke quickly: If you embed a user's current subscription tier, you own the staleness problem for that field.

A good mental model: a token should carry just enough identity and context for the verifying service to make a fast, safe authorization decision, and no more.

The Workflow (Copy This).

Use this procedure every time you need to understand and reason about a token used in a system you're building or reviewing.

Step 1: Decode the token.
Take a sample token from a real or test issuance. Using your ecosystem's JWT library (or a local decode tool in a safe environment, never paste real tokens into public web tools), decode the header and payload. Write out every field.

Step 2: Annotate each claim.
For each claim in the payload, record:
What type is it? (Registered standard claim, private application claim, scope string, role/group list, profile data)
Where does it come from? (Looked up from DB at issuance time? Passed in by the client? Static config?)
Is it mutable after issuance? (Can this value change while the token lives?)

Step 3: Identify the staleness candidates.
For every mutable claim, ask: what breaks if this claim is wrong? A stale sub (subject ID) would be catastrophic and should never happen. A stale roles list could allow or deny actions incorrectly. A stale email might just mean a display glitch. Rank them by the severity of a stale value.

Step 4: Check validation coverage.
Confirm that your service's token handling code verifies: signature, issuer, audience, and expiry, in that order, before trusting any claim. If any of these checks are missing or skipped conditionally, flag it immediately.

Step 5: Identify the scope vs. permission boundary.
Does your system use OAuth delegation? If so, locate where in the request handling path the intersection of user permissions and delegated scopes is computed. If only one side is being checked, document the gap.

Step 6: Make the embed vs lookup decision.
For each mutable, security relevant claim in your token, decide: should this be embedded (fast, potentially stale) or looked up fresh (current, more expensive)? Write down your reasoning, including the acceptable staleness window and the consequences of getting a stale value.

Step 7: Verify the revocation story.
For embedded claims, what is the maximum time a revoked grant can still be honored? Is that acceptable? Is there a mechanism (short expiry, token blacklist, opaque token introspection) that brings revocation time within your requirement?

Produce the Artifact.

Your deliverable is a claim inventory document. One per token type in your system. Fill in this template:

Fill this out for real tokens in your system. Where you write "fresh lookup" in the decision column, trace the code path to confirm the lookup actually happens and cannot be bypassed.

Pitfalls.

Pitfall 1: Trusting an unverified token.
The tell: Code that decodes the token payload and reads claims before calling the signature verification step, or that skips verification for tokens from "internal" services. Sometimes hidden in middleware that passes a decoded payload object downstream without the verification status being visible to downstream handlers.
Fix: Verification must happen at the boundary where the token enters the system, and the result must be unambiguous, the claim object should be unavailable if verification failed. Use a library function that both verifies and decodes in one step, returning the verified payload or throwing. Never decode first, verify later.

Pitfall 2: Treating scopes as permissions.
The tell: Authorization checks that ask only "does this token have scope?" without also checking whether the user whose token this is actually holds permission. An application that requests a broad scope from an unsuspecting user gains more access than the user intended, or more than the user should be able to delegate.
Fix: Authorization checks must compute the intersection of user permissions and delegated scopes. Neither alone is sufficient. If your system doesn't use OAuth delegation at all, document that explicitly so future maintainers don't add a scope check in isolation.

Pitfall 3: Assuming claims are current.
The tell: Authorization code that makes critical, irreversible, or high privilege decisions based solely on embedded role or permission claims, without considering when the token was issued or whether the underlying data could have changed. Often described as "fast path" authorization that skips the database.
Fix: For high stakes decisions, administrative actions, financial operations, access to sensitive data, use fresh lookup or very short token lifetimes. Document explicitly which claims are authoritative at issuance versus must be fresh verified. Don't leave this implicit.

Pitfall 4: Putting secrets or sensitive data in tokens.
The tell: Token payloads containing API keys, database connection strings, hashed passwords, or fields like ssn, credit card number, health record. Since tokens are passed around in headers and commonly appear in logs, request traces, and browser storage, anything in the payload should be treated as readable by anyone who handles the token.
Fix: Tokens carry identity and authorization context only. If a service needs a secret, deliver it through a secrets management channel, not the token. If downstream services need profile data, use the subject ID as a key and look it up from a controlled service.

Pitfall 5: No revocation story.
The tell: Long lived tokens (days, weeks) with no mechanism to invalidate them before expiry. If a credential is compromised or a user's access is revoked, the only protection is waiting for expiry. When asked "how quickly can we revoke access?" the answer is "we have to wait for the token to expire."
Fix: Every token based system needs a revocation story. Options include: short token lifetimes (minutes to one hour), opaque access tokens that can be invalidated via introspection, a token blacklist keyed on jti, or a combination. The right answer depends on the threat model and availability requirements. The wrong answer is having no answer.

Pitfall 6: Conflating audience with authorization.
The tell: Services that check only that the token is valid and not that they are the intended audience. A token issued for Service A is valid and signed, but if Service B also accepts it, an attacker who obtains a token from the less sensitive Service A context can replay it against Service B.
Fix: Always check the aud claim against the service's own identifier. Tokens intended for one service must not be accepted by another. This is standard in any audience aware JWT validation flow but is sometimes omitted or misconfigured when services are deployed in haste.

Terms Used.
Access token: A short lived, signed credential that a client presents to a service to demonstrate authorization. Carries claims about the subject and their granted access.
Audience: The service or resource that a token is intended for. Encoded in the aud claim; tokens must be rejected if their audience doesn't match the receiving service.
Authentication: The process of verifying who a principal is. Distinct from authorization (what they may do).
Authorization: The process of deciding what an authenticated principal is permitted to do.
Claim: A key value assertion in a token's payload, for example, or.
Delegation: The act of granting an application the ability to act on a user's behalf within specified limits (scopes).
Issuer: The authority that created and signed the token. Encoded in the iss claim.
OAuth: An authorization framework that enables delegated access, allowing an application to request limited access to a resource on behalf of a user without the user sharing their credentials.
Permission: A right belonging to a user or subject, what they are allowed to do in the system, as defined by the authorization model (roles, groups, grants).
Refresh token: A longer lived, opaque credential used to obtain a new access token after the current one expires. Unlike access tokens, refresh tokens are typically stored server side and can be revoked.
Role: A named collection of permissions. Users are assigned roles; roles bundle permissions.
Scope: An authorization parameter in an OAuth delegation that constrains what an application may do on the user's behalf. Scopes narrow but never widen the user's own permissions.
Signature verification: Cryptographically checking that a token was created by the expected issuer and has not been tampered with. Must happen before any claim is read.
Snapshot (token snapshot): A token is a snapshot of authorization state at the moment of issuance. It does not update if the underlying state changes.
Stale claim: A claim whose value no longer matches the current state of the system, for example, a roles claim carrying a role that has since been revoked.
Subject: The entity a token is about, typically a user or service account, identified by the sub claim.
Token validation: The full set of checks a service performs on a received token: signature, issuer, audience, expiry, in that order, before trusting claims.

Going Deeper.

Read: Look up the RFC 7519 (JWT) specification for the standardized claim names. Read the OAuth 2.0 RFC (RFC 6749) for the formal definition of scopes and how delegation is structured. For any JWT library in your stack, read its current documentation on validation, specifically, what it validates by default and what must be configured explicitly.

Practice: Take a real token from a test environment (never production) and walk through the claim inventory template above. Fill it out completely. For each mutable claim, trace the code that uses it in an authorization decision and identify whether it is being used embedded or fresh looked up. If embedded, calculate the maximum staleness window and determine whether it's within your system's acceptable range.

Practice: Write a small test that issues a token, changes a role assignment in the database, and then attempts to perform an action authorized by the old role, with and without the embedded vs fresh paths. Observe whether the system correctly denies the stale claim or incorrectly honors it.

Bridge to Rung 5: This lesson has established that tokens carry identity and coarse grained access context, roles, scopes, claims about what types of actions you may perform. But a critical dimension is entirely missing: even if your token says you have the permission, the question of whether you may read invoice 8847, a specific object belonging to a specific account, is not answered by the token at all. That is the problem of resource level authorization and Insecure Direct Object References, which is exactly what Rung 5 covers. Roles and scopes tell you what action types a user may perform in the abstract. They say nothing about which specific objects that user owns or is permitted to touch. Missing that distinction is one of the most common exploitable vulnerabilities in APIs.


Part 9. Resource Level Idor.

Lesson 5, IDOR: Checking the Object, Not Just the Action.
The role check is a category pass, not a key: passing permission tells you a user may read orders in general, it says nothing about whether this particular order belongs to them.

Tier: Intermediate Lesson handle: An audit of "by ID" endpoints for one resource, each annotated with the ownership/relationship check that authorizes the specific object, and at least one IDOR found and fixed.

Intuition.

Picture a parking garage with a valet service. When you pull in, the attendant hands you a small paper ticket, a stub with a number on it. Later that evening you walk back to the desk and hand your ticket over. The attendant glances at it and heads into the garage.

Now here is the critical question: what exactly is the attendant checking?

A naive attendant checks only that you have a ticket. You presented a valid stub, so you must be entitled to a car. They head down the row, find the car whose number matches the stub, and drive it out to you. Problem: another customer earlier in the evening lost their ticket. A third person found it on the floor. That third person now walks to the desk, presents the found ticket, and drives away in someone else's car. The attendant never asked: "Is this your car?"

A correct attendant checks two things: (1) you hold a valid ticket, you are a paying customer, and (2) the ticket number corresponds to the car you handed over when you arrived. They have a ledger. They look up your ticket in the ledger. If the car on the ledger matches what they're about to fetch, they proceed. If someone presents a ticket they did not generate at drop off, the ledger catches it.

The ticket is your role or permission. "Valid ticket holder" is. The ledger entry is the per object ownership record. Both checks are mandatory. Most authorization bugs at this rung are exactly the missing ledger check: the code confirmed you hold a ticket, found the car by number, and handed it over without consulting the ledger at all.

This is Insecure Direct Object Reference, IDOR. The object reference (the ID in the URL) is accepted and acted upon without verifying that the caller is entitled to that specific object.

What's Actually Happening.

The three layer journey of a request.

When a request like arrives at your server, it passes through roughly three conceptual checkpoints before data is returned:

Layer 1, Authentication. The server inspects the token, session cookie, or API key. It answers: who is this person? It resolves to a principal, say, user ID. If this check fails, the server returns. At this layer the server knows who is asking.

Layer 2, Action type authorization. The server checks whether this principal holds a permission that allows the action being requested on this resource type. "Does user have?" If the user is in the customer role and customer grants, this check passes. If it fails, the server returns. At this layer the server knows whether this class of action is permitted for this class of user.

Layer 3, Object level authorization. The server fetches order and asks: does have a relationship to this row that justifies this action? Ownership is the most common relationship, is the owner id on this order? If yes, proceed. If no, return. At this layer the server knows whether this specific object is accessible to this specific caller.

IDOR is the complete omission of Layer 3. Authentication passed. Action type authorization passed. The code fetched order and returned it. Customer just read an order that belongs to.

IDOR is Layer 3 silently skipped, auth and permission checks both pass while the object itself is never matched against the caller.

The reason IDOR is so prevalent is that the missing check is an absence, not a visible error. The code does not crash. The query succeeds. The response looks correct. Nothing in logs is obviously wrong. A code reviewer scanning quickly sees the permission check, sees the database fetch, sees the response, and the pattern feels complete. The gap is invisible unless you are specifically looking for it.

Why action type checks are necessary but not sufficient.

Action type checks answer a categorical question: "May users of this kind perform actions of this kind?" That is a useful and important check. Without it, any authenticated user could perform any action on any resource type, which is obviously wrong. But the categorical check treats all objects of a type as interchangeable. It says "you may read an order", it cannot say "you may read this order" because it has not consulted the object yet.

Think of it as a library card check versus a book checkout record. The card confirms you are a registered patron and may borrow books. The checkout record confirms this copy of this book is checked out to you, not to someone else. A library that checks the card but has no checkout records would let any patron walk out with any book.

Unguessable IDs are obfuscation, not authorization.

A common, and dangerously wrong, instinct when confronted with IDOR is to switch from sequential integer IDs to UUIDs or other long random identifiers. The reasoning goes: "If the attacker cannot guess the ID, they cannot access the resource."

This is obfuscation, not authorization. Here is why it fails in practice.

IDs leak constantly. They appear in:
URLs in browser history, proxy logs, CDN access logs, referrer headers when a link is followed outward to a third party service.
API responses, a user who legitimately receives one order often receives IDs of related objects: seller IDs, shipment IDs, support ticket IDs.
Shared links, users email links to each other, paste them into Slack, post them in support threads.
Webhooks and notifications, event payloads frequently embed object IDs in plaintext.
Error messages, stack traces, validation errors, and 404 messages sometimes reflect the queried ID back to the caller.

An attacker does not need to guess an ID. They need only one legitimate context in which the system revealed it, their own account, a shared link, a log they obtained through another path. Once the ID is known, the authorization failure is exploitable regardless of how random the ID looks.

The correct mental model: ID secrecy is a speed bump that raises the effort to find an exploitable ID. Authorization is the gate that prevents exploitation even when the ID is known. Speed bumps and gates serve different purposes. A speed bump alone is not a gate.

Using UUIDs is still a sensible practice for other reasons, they do not leak record counts, they are safe to generate client side in distributed systems, and they are harder to enumerate sequentially. But they must accompany an authorization check, not replace one.

The ownership check in detail.

After loading the object from the database, the server performs a relationship assertion before doing anything else with it. The simplest form is ownership:

Notice the order of operations: find, then check. You must load the record to know who owns it. The check happens on the loaded object, not in the query. Some engineers write this as a scoped fetch, and treat a nil result as an implicit ownership failure. Both patterns work. The important thing is that the check exists and that it precedes any data exposure.

Scoped fetches (building the ownership condition into the query itself) have an advantage: a nil result gives you no information about whether the record exists, which helps with the 403 vs 404 pitfall discussed later. But they can hide intent. Explicit post fetch checks are more readable and easier to audit. Choose the pattern your team can review at a glance.

Every by ID endpoint needs this full path, permission check alone stops at step B and never reaches the object level gate at G.

Horizontal vs vertical escalation.

IDOR is the primary vehicle for horizontal privilege escalation, one user reading or modifying a peer's data, with neither of them having elevated privileges. This is distinct from vertical escalation, where a user gains a higher privilege level than they were granted (for example, a customer performing an admin action).

Both are authorization failures, but they feel different. Vertical escalation is usually caught by role and permission checks if those checks exist. Horizontal escalation bypasses role checks entirely because both the attacker and the victim hold the same role, the only distinguishing factor is which objects belong to whom.

The spectrum from no check to full relationship check.

It helps to think of object level authorization on a spectrum:

No check, the code fetches by ID and returns the result to any authenticated user who holds the action type permission. This is full IDOR.

Obscured IDs only, UUIDs or other opaque identifiers replace sequential integers. The underlying check is still absent. Obfuscation only.

Ownership check, after loading the object, the server asserts that a single owner field matches the caller. Correct for simple ownership models.

Membership check, the caller is not the owner but belongs to a group (team, organization, household) that is authorized on the object. A team member reading a shared document, for example.

Relationship / sharing check, the server consults a permission or sharing table that expresses arbitrary relationships: "user X has been explicitly granted read access to this document by user Y." This handles delegation, shared access, and complex collaboration models.

Attribute + condition check, the server evaluates a richer policy: ownership, plus time window, plus resource state, plus caller attributes. This is the territory of Rung 6 (ABAC). You are not there yet at Rung 5, just recognize that ownership is the simplest point on a spectrum of relationship checks.

Most applications at the intermediate level need at least the ownership or membership check. The sharing/relationship check becomes necessary when you introduce collaboration features.

Sub resources and nested objects.

IDOR extends beyond the primary object. When you load an order and then return its line items, shipment records, payment method, or delivery address, each of those is also a resource. If those sub resources can be fetched independently via their own endpoints, or, each endpoint needs its own object level check.

A common pattern: the developer adds the ownership check to the parent resource  but forgets it on the sub resource endpoints. The attacker cannot read the order directly, but they can read any shipment by ID, and shipments contain enough context (address, tracking number, order reference) to be sensitive.

Sub resource endpoints are easy to overlook in audits because they do not feel like "the important endpoint." Every endpoint that accepts an object ID is a candidate for IDOR.

Trusting IDs in the body.

A subtler variant: the object ID arrives not in the URL path but in the request body. A endpoint that reads is equally susceptible. The attacker simply changes order id in the payload. The same check is required, load the order, verify ownership, regardless of where the ID originated.

Some frameworks perform automatic model binding: a form field or JSON property named order id is silently mapped to a column in an update query. If that column is sensitive (like owner id itself), and the framework does not strip it, the attacker may overwrite ownership records directly. This is mass assignment, a related but distinct vulnerability covered in depth at Rung 7.

The Workflow (copy this).

Use this process when auditing an existing codebase for object level authorization gaps, or when building new endpoints.

Step 1, Enumerate every "by ID" route.

List all routes that accept an object identifier. This includes path parameters, query parameters, and body parameters. Include sub resource endpoints. Look especially for generic or catch all routes that dispatch based on a type parameter, those are easy to miss.

Grep for patterns like, req.params.id, findById, getById, or your ORM's equivalent. Build a flat list.

Step 2, For each route, identify the resource type.

Name the entity being accessed. "Order", "Shipment", "Message", "PaymentMethod". Note whether the route reads the object, modifies it, or deletes it.

Step 3, Identify what relationship authorizes access.

Ask: who should be allowed to perform this action on this object? Common answers:
"The user who owns it", single field ownership.
"Any member of the organization that owns it", membership in a parent entity.
"Any user it has been explicitly shared with", sharing/permission table.
"The user who created it, or any admin", compound condition.

Write this relationship down. This is your authorization criterion.

Step 4, Find where in the code the criterion is actually checked.

Read the controller or handler for each route. Look for the ownership or relationship assertion. It should appear after the object is fetched and before any data from the object is used or returned.

If you cannot find it, that route is a candidate IDOR.

Step 5, Verify the check covers mutations as well as reads.

A common gap: the ownership check exists on but is absent from or. Each HTTP method on the same route needs its own check (or shares a before filter that applies unconditionally).

Step 6, Verify sub resource endpoints.

For each sub resource that has its own endpoint, repeat Steps 3, 5 for the sub resource. The sub resource check may verify ownership of the parent (load the shipment, then verify the associated order belongs to the caller) or may have a direct ownership field.

Step 7, Document each endpoint's status.

Produce the audit table (see "Produce the artifact" below). Mark each endpoint as: Checked (ownership/relationship check present and correct), Missing (no check found, IDOR), or Partial (check on some methods but not all, or parent checked but not sub resources).

Step 8, Fix each Missing or Partial entry.

For each IDOR or partial check, implement the appropriate ownership or relationship assertion. Write a test that demonstrates the fix: create two users, have one create an object, confirm the other cannot access it.

Produce the Artifact.

Complete this table for one resource type (e.g., "Order") and all its by ID endpoints. This is your deliverable for this lesson.

Fill in every row for your chosen resource. The point is to make the authorization criterion explicit and visible for each endpoint, even for the ones that pass, so that future reviewers can audit them at a glance rather than hunting through controller code.

Pitfalls.

Pitfall 1: Relying on unguessable IDs as the only protection.

The tell: the code review note says "we use UUIDs, so this isn't a problem." No ownership check exists anywhere on the endpoint.

Fix: UUIDs are fine to use, add the ownership check in addition to them. The check costs one field comparison after the fetch. It is not optional.

Pitfall 2: Checking ownership on reads but not on mutations.

The tell: has an ownership check; and do not, because "the user has to read it before they can update it anyway." This is a false assumption, attackers call endpoints directly.

Fix: Apply the ownership check in a shared before filter or middleware that runs for all methods on the route. Do not duplicate it per method, because per method duplication means it will be omitted when a new method is added. A centralized before filter makes omission visible.

Pitfall 3: Scoping the parent but not nested sub resources.

The tell: correctly checks that the order belongs to the caller. does not verify the shipment's parent order. The attacker hits the shipment endpoint directly.

Fix: Sub resource endpoints either inherit the parent's scope (by always fetching through the parent first) or independently verify the caller's relationship to the owning entity. Audit every endpoint independently, parent scope does not automatically protect children.

Pitfall 4: Trusting an ID in the request body over the authenticated context.

The tell: the handler reads req.body.userId to determine whose order to fetch, rather than using req.user.id from the verified token. The attacker sets req.body.userId to any value they choose.

Fix: Object ownership is always checked against the principal established by authentication, the verified identity from the token or session, never from user supplied input. Request body IDs are only used to locate the object, not to assert ownership.

Pitfall 5: Leaking existence via 403 vs. 404.

The tell: when a user requests an object they do not own, the server returns, which confirms the object exists. The attacker now knows that order is a real order belonging to someone, even though they cannot read it. Combined with sequential IDs (or trial and error on UUIDs), this leaks membership information.

Fix: When the caller is not authorized to know whether an object exists, return regardless of whether the object was found. This hides the existence signal. The downside is a less informative error for legitimate debugging, teams often accept this tradeoff for sensitive resources. For resources whose existence is not secret (a public product SKU, for example), is fine.

Pitfall 6: Forgetting that object level checks are needed for admin paths too.

The tell: an admin panel has a "view any order" feature. A privilege escalation attack or a confused deputy scenario allows a non admin to call the admin endpoint, bypassing both role and ownership checks.

Fix: Admin endpoints need their own access control, typically a vertical check that the caller holds an admin role. Object level checks on admin endpoints are often relaxed intentionally (admins should read any object), but that intentional relaxation must be explicit, documented, and guarded by a robust vertical check. Never assume that an endpoint "only admins would know about" is unexploitable.

Terms Used.
Authentication, The process of verifying who a requester is, typically by validating a credential (token, password, certificate). Authentication establishes identity; it grants nothing on its own.
Authorization, The process of deciding what an authenticated identity is permitted to do. Authorization is always a separate step from authentication.
Subject / Principal, The entity whose access is being evaluated, typically a user, a service account, or a machine identity. The terms are often used interchangeably; "principal" is more precise in formal models.
Resource, The object being protected, a database row, a file, an API endpoint, a queue. In object level authorization, the resource is a specific instance of a type (order 8821), not just the type (orders).
Action, The operation being requested: read, write, update, delete, share, approve, and so on.
Permission, A named capability that represents the right to perform an action on a resource type. For example.
RBAC (Role Based Access Control), An authorization model where permissions are bundled into roles and roles are assigned to users. RBAC answers action type questions ("may customers read orders?") but does not on its own answer object level questions ("may this customer read this order?").
Object level authorization, The practice of verifying that a specific caller is permitted to access a specific instance of a resource, not just the resource type. The check occurs after the object is fetched.
Resource level authorization, Synonym for object level authorization in most practical usage. Sometimes used to emphasize that the check applies to the resource as a whole, not just its type.
IDOR (Insecure Direct Object Reference), A vulnerability in which an application accepts a user supplied identifier (ID) and acts on the object it refers to without verifying that the caller is authorized to access that specific object. The reference is "direct" because the application uses it without mediation.
Ownership check, A post fetch assertion that a field on the loaded object (typically an owner ID or creator ID) matches the authenticated caller's identity.
Relationship check, A broader form of object level authorization that evaluates a defined relationship between caller and object, ownership, group membership, or explicit sharing, rather than just a single owner field.
Obfuscation vs. authorization, Obfuscation (e.g., using UUIDs) makes a value harder to guess or enumerate. Authorization makes unauthorized access impossible even when the value is known. They are not substitutes.
Horizontal escalation, A privilege escalation where a user accesses or modifies another user's data at the same privilege level. IDOR is the primary vehicle for horizontal escalation.
Vertical escalation, A privilege escalation where a user gains a higher privilege level than they were granted (e.g., a customer performing an admin action).
Trusted state, Data whose integrity the server can vouch for because it was established through verified, server controlled processes, the authenticated principal's ID from a verified token, the fetched database row, the server's system clock.
Untrusted input, Data supplied by the caller that could have been manipulated, URL parameters, request body fields, headers that the server did not set itself.
Server side enforcement, Authorization decisions made and enforced by server code, not by the client. Object level checks must be server side.
403 Forbidden, The HTTP status code meaning "the server understood the request but refuses to authorize it." The requester is authenticated; they simply lack permission.
401 Unauthorized, The HTTP status code meaning "the server could not authenticate the requester." Despite the name, it signals an authentication failure, not an authorization failure.
Deny by default, A design principle where access is denied unless explicitly granted. Applied to object level authorization: if the ownership check fails or cannot be determined, the default answer is "no."
Audit log, A persistent, append only record of access and mutation events, who accessed what object, when, and with what outcome. Object level authorization failures should be logged so patterns of probing can be detected.
Defense in depth, The principle of layering multiple independent security controls so that the failure of any single control does not result in a full compromise. Object level authorization is one layer; action type authorization, rate limiting, and audit logging are others.

Going Deeper.

Read:
OWASP's "Broken Object Level Authorization" (BOLA/IDOR) entry in their API Security Top 10 is the canonical short reference. It lists real world patterns and is deliberately concise.
Troy Hunt's writing on IDOR in public bug bounty reports shows how frequently this vulnerability appears in production systems at well funded companies, useful context for understanding why "we reviewed the code" is insufficient without a systematic audit.

Practice:
Take a small existing codebase (your own work, or an open source project) and complete the audit table from this lesson's artifact section for one resource type. Do not stop after finding the first IDOR, audit every route, every method, every sub resource.
Write a test that proves the fix: create two users, have one create a resource, assert that the other receives a 403 or 404 when attempting to access it, then assert the owner can still access it. A test that only verifies the happy path (owner can read their own record) does not prove the IDOR is fixed.
Deliberately introduce a UUID only "defense" to the vulnerable endpoint and verify that your test still fails, this makes the obfuscation vs authorization lesson concrete.

Bridge to Rung 6, ABAC:

Ownership is the simplest possible relationship check: one field, one comparison. But real applications quickly encounter rules that a single ownership field cannot express. "A document can be read by its owner, any member of the owner's organization, or anyone the owner has explicitly shared it with, unless the document is marked confidential, in which case only the owner and users with the flag can access it." This rule combines subject attributes (org membership, flag), resource attributes (confidentiality level), action (read), and environment (sharing table). That combination is beyond RBAC and beyond simple ownership checks. It is the domain of Attribute Based Access Control (ABAC), the subject of Rung 6. The conceptual shift: instead of checking a relationship after the fetch, you evaluate a policy that can consult any attribute of the subject, resource, action, or environment. Rung 6 shows how to compose those attributes into conditions, and what you pay in auditability for the added expressiveness.


Part 10. Abac Attributes Context.

Lesson 6, ABAC: Decisions from Attributes and Context.
"Manager" isn't enough: real world access decisions depend on who you are, what the resource is, what you're trying to do, and what the world looks like right now, and static roles can only carry one of those four.

Tier: Intermediate Lesson handle: One rule the role model can't express cleanly, written as an ABAC policy naming the subject/resource/action/environment attributes and condition, with two boundary test cases (grant and deny).

Intuition.

Picture a modern office building with a sophisticated electronic access system. There is no master key. There is no "managers can go anywhere" rule. Instead, every door makes a small computation each time a badge is presented.

The computation reads four things simultaneously. First, your badge: your department code, your clearance tier, whether you currently have an escort on record, and whether you've completed the quarterly safety certification. Second, the room: its sensitivity classification, which department owns it, the maximum clearance tier required to enter unescorted, and whether it's currently flagged as under active incident. Third, the action: are you trying to enter, or are you trying to unlock it remotely and prop it open for a delivery? Fourth, the environment: what time is it, is it a business day, what's the current alert level in the building?

The door doesn't look up your name in a table and check whether you have the "CanEnterRoom" permission. It evaluates a rule. The rule might read: a person may enter a room if their clearance is at least as high as the room's classification, their department matches the room's owning department or they appear on the room's cross department access list, the current time is within business hours or they hold an after hours exception flag, and, if the room's classification exceeds tier 3, they are currently logged as escorted.

That is ABAC. It is access control by computation over attributes, not by membership in a pre baked group.

The reason this building chose this system is that the alternative, RBAC, would require them to create a role for every meaningful combination of department, clearance tier, after hours eligibility, and escort status. With five departments, four clearance tiers, two time of day categories, and an escort flag, the pure role model needs 5 no 4 no 2 no 2 = 80 roles before accounting for cross department exceptions. Each new edge case adds more. The roles proliferate, the names grow absurd, and the team loses track of what each role actually covers. ABAC collapses all of that back into a few readable rules over named attributes.

The cost of that collapse is real and worth naming up front: you've traded transparent membership tables for runtime computation. When an auditor asks "who can approve invoices over $50,000 right now?", there is no list to hand them. The answer depends on who currently has what attributes, and attributes change. That tension, between expressive power and auditability, is what this lesson is about.

What's actually happening.

The four attribute categories.

ABAC formalizes a decision as a function of four input namespaces. Getting these categories clear in your head is the first real step to writing ABAC rules well.

Subject attributes describe the entity making the request. In a web application the subject is usually a user or a service account. Subject attributes include anything you know about them: their department, their job title, their seniority level, a numeric approval limit they've been assigned, whether they've completed a compliance training, their account status (active, suspended, probationary), and the method by which they authenticated this session (password, MFA, hardware token).

Notice that subject attributes are not the same as roles. A role is itself an attribute, you can model "the user has the role MANAGER" as one subject attribute, but ABAC encourages you to reach underneath the role label and work directly with the underlying facts that the role was trying to proxy. When you do that, you often find you need fewer rules, because you're cutting closer to the actual condition you care about.

Resource attributes describe the object of the request. In a financial application the resource might be an invoice. Its attributes include the invoicing department, the dollar amount, the status in its workflow (draft, submitted, approved, paid), the user ID of who created it, and a sensitivity flag. In a document system the resource has an owner, a visibility setting (private, team, organization, public), a classification tier, and perhaps a list of explicitly shared with user IDs.

Resource attributes are the thing RBAC completely lacks. RBAC asks "does this user have permission to approve invoices?" ABAC asks "does this user have permission to approve this invoice?" The resource's own properties participate in the decision.

Action attributes describe what is being requested. In simple systems the action is a verb: read, write, delete, approve, share. In more sophisticated systems the action itself carries attributes: "a bulk export action of more than 10,000 records" is different from "a single record read", even though both might be called "read" at the API layer. Action attributes let you express limits like "you may export records, but not more than 500 at a time" directly in the policy.

Environment attributes describe context outside the subject and the resource: the current time, the day of the week, the geographic location inferred from the request IP, whether the IP belongs to the corporate VPN range, the overall alert or incident status, and so on. Environment attributes are what make ABAC feel almost alive compared to RBAC, the same user making the same request on the same resource can get a different answer at 2 AM on a Sunday versus 10 AM on a Tuesday, and that's intentional.

Every ABAC decision is one computation over four independent attribute namespaces, not a lookup in a role table.

Why RBAC strains at contextual rules.

Consider a common finance system requirement: a manager may approve expense reports submitted by people in their own department, but only if the total is within their personal approval limit, and only during business hours. Approvals above their limit must escalate.

In a pure RBAC model you have to encode every meaningful combination as a role. You might create: manager finance limit 5k, manager finance limit 25k, manager engineering limit 5k, manager engineering limit 25k, and so on. With N departments and M limit tiers you have N no M manager roles, all before you've even started handling business hours constraints (which you probably can't express in a permission at all, since RBAC permissions are static, they don't incorporate time). The limit and business hours checks end up littered through application code instead, which means they're inconsistently applied, hard to audit, and fragile to change.

In ABAC the same requirement is one rule:

One rule. Four attribute lookups. The department and limit don't create a combinatorial explosion of roles; they're just attributes on the subject record, resolved at decision time. Business hours is an environment attribute injected by the decision engine.

This is the core of ABAC's appeal. Rules track the intent of the policy rather than encoding every precalculated intersection of conditions in a role name.

The spectrum: pure RBAC to full ABAC.

It's important to resist the framing that RBAC and ABAC are two separate worlds. Real systems live on a spectrum.

At the pure RBAC end: every condition is baked into a role at role assignment time. You assign regional admin us west instead of leaving the user's region as a runtime attribute. This is maximally auditable, you can list everyone in a role, but falls apart when conditions are dynamic or numerous.

In the middle: most capability is encoded in roles (RBAC handles coarse grained access), but attribute conditions are added as guards on top of those roles. A user needs the expense approver role and the resource must be in their department and the amount must be within their limit. This is the most common architecture in serious production systems: roles for the base capability claim, attributes for the contextual gates.

At the full ABAC end: roles themselves become just one attribute of the subject. The decision engine evaluates all attributes together without any structural privilege to roles. This is the most expressive model but also the hardest to audit, test, and reason about. It's appropriate for complex systems, government security clearance systems, multi domain healthcare records, where the contextual conditions genuinely cannot be pre enumerated.

Choosing where to sit on that spectrum is a design decision. Don't drift to full ABAC out of cleverness. The expressiveness has a real cost.

More expressiveness always costs auditability, pick the point on the spectrum deliberately, not by default.

The cost: auditability and testability.

When someone asks "who can approve invoice number 8842 right now?", the RBAC answer is clean: fetch everyone with the expense approver role, filter by any permission checks, done. The ABAC answer is: it depends on the runtime values of subject.department, subject.approval limit, and environment.is business hours. To answer it accurately you'd have to evaluate the policy against every user's current attributes, and those attributes might be stale or changing.

This erodes what security teams call an access review. In RBAC, access review is a periodic audit where a manager certifies whether each user's roles are still appropriate. In ABAC, you can still audit role assignments (if roles are still part of your model), but the attribute conditions mean that role membership doesn't fully determine who can do what. A user with the manager role might be able to approve some invoices but not others depending on amounts and departments; knowing they have the role tells you far less than you might want.

Testability also becomes harder. With RBAC you can enumerate the full test matrix: all permissions no all roles = a finite table of expected grants and denials. With ABAC the input space is the Cartesian product of all possible attribute values across all four namespaces. You cannot enumerate it completely. Instead, you write boundary tests: specific combinations that sit exactly at the edge of the condition (amount equals the limit exactly; request arrives at exactly 17:00:00 on the last second of business hours). This is not impossible, it's just less automatic than RBAC's table based testing.

The silent overgrant risk.

RBAC's failure mode is loud: you forget to assign a role, the user is denied, they file a ticket. The failure is visible and correctable.

ABAC's failure mode is silent: you write a condition that's one predicate too weak, and it quietly grants access to a much larger set of users or resources than you intended.

A concrete example: suppose you intend to let users share documents within their own team, and you write the condition as:

You remembered to check the organization but forgot to check the team. Every user in a 10,000 person organization can now share any document with any colleague, which was not the intent. No role looks suspicious in an access review, because there is no role, the condition just happens to be too broad.

RBAC makes overgrants visible as explicit role assignments. ABAC overgrants are invisible until you audit the policy text itself, or until something leaks. This is the reason attribute conditions demand more careful testing discipline than role grant tables do.

Attribute sourcing: trust and staleness.

A policy is only as trustworthy as the attribute values fed into it. Where do those values come from?

Some attributes are embedded in the access token (a JWT claim saying ). These are fast to evaluate, no extra lookup required, but they are a snapshot of the world at token issuance time. If the user's department changes and the token is long lived, the policy evaluates against stale data. Rung 4 of this guide covers token snapshots in detail; the key point here is that ABAC's reliance on subject attributes amplifies the stale claim problem relative to RBAC. A stale role claim might just mean the user lacks a capability. A stale attribute, like an approval limit that was downgraded after a demotion, could mean the user retains approval authority they should no longer have.

Some attributes are looked up live at decision time from a database or directory service. This is more current but adds latency and a dependency: if the attribute store is unavailable, the decision engine must either fail closed (deny all) or fail open (permit all). Fail open on an attribute store outage is a serious vulnerability.

The most dangerous source of attributes is the one that seems obvious but is catastrophically wrong: the request itself. If a policy condition reads and the resource.owner value comes from a user controlled request parameter rather than a server side lookup of the resource record, an attacker simply sets that parameter to their own ID and the condition is satisfied for any resource. This is discussed in the pitfalls section, but it's worth naming here as a first principle: attribute values must come from trusted sources, the session, the identity provider, the database, never from the client request.

The decision engine pattern.

As ABAC rules accumulate, it becomes untenable to evaluate them inline in application code. A natural evolution is to push all policy evaluation into a dedicated component: the Policy Decision Point (PDP). Application code acts as a Policy Enforcement Point (PEP): it collects the attribute values, serializes them into a decision request, sends that request to the PDP, and enforces the binary response (allow/deny). The PDP owns the policy text and evaluates it.

The PEP never decides, it only collects attributes, asks the PDP, and enforces the answer.

This split is foundational to the Policy as Code pattern explored in Rung 9. For now, the key insight is that ABAC's complexity is a strong forcing function toward that architecture: when policy rules are numerous, contextual, and need to be tested and versioned, keeping them inside business logic becomes unmanageable. The decision/enforcement split is ABAC's natural home.

The workflow (copy this).

Follow this sequence whenever you need to express an access rule that RBAC handles awkwardly.

Step 1: State the rule in plain English. Write out the business requirement without any technical constraints. Example: "A regional sales manager may discount a quote by up to their personal discount ceiling, but only for quotes assigned to their own region, and only during the sales cycle window (first Monday of each quarter through end of month)."

Step 2: Identify why RBAC strains. Ask: can this be expressed as a static role assignment without creating a role per meaningful combination? If the answer requires more than a handful of roles, or if it requires time based or numeric conditions, RBAC is straining. Name the specific axes that cause the strain (here: personal discount ceiling, own region, time window).

Step 3: Enumerate the four attribute namespaces. For the rule above:
Subject attributes needed: subject.role, subject.region, subject.discount ceiling
Resource attributes needed: resource.region, resource.requested discount pct, resource.status
Action attributes needed: action.verb (must be "apply discount")
Environment attributes needed: environment.is sales cycle window

Step 4: Write the condition. Express the rule as a boolean expression over those attributes. Keep it flat and readable, one condition per line, explicit AND/OR operators. Do not fold unrelated rules into the same block.

Step 5: Identify attribute sources. For each attribute, note where the value will come from: session token, live user record lookup, live resource record lookup, server computed environment value. Flag any attribute where the value could be influenced by the requester, and plan to fetch it server side instead.

Step 6: Write boundary test cases. For each condition in the rule, write at least one grant case and one deny case that sit at the exact boundary:
Grant: becomes should allow
Deny: becomes should deny
Grant: request arrives 1 second into the sales cycle window becomes should allow
Deny: request arrives 1 second before the sales cycle window opens becomes should deny
Deny: even if all other conditions pass becomes should deny

Step 7: Confirm deny by default. Verify that your policy framework's base behavior is to deny any request that does not match an explicit allow rule. Do not add a catch all allow. The absence of a matching rule must be a denial.

Produce the artifact.

The artifact for this lesson is an ABAC policy block and its boundary test cases. Use this template.

Fill every bracketed placeholder with your specific attributes. The attribute source column is mandatory, skipping it is how teams end up sourcing attributes from untrusted input.

Pitfalls.

Pitfall 1: Sourcing attributes from the client
The tell: the policy condition checks resource.owner, but resource.owner is read from a request body field rather than fetched from the database using the resource ID.
Fix: treat all resource and environment attributes as server side lookups. The client provides identifiers (a resource ID, a user ID); the server resolves the attributes. Never let the requester supply the attribute value that the policy checks.

Pitfall 2: Over broad attribute conditions
The tell: the rule checks the organization but not the team, or checks the role but not the department, one predicate short of the intended scope. The policy passes its written test cases but grants access to a much wider set than intended because no test probed the missing dimension.
Fix: for each condition in your rule, explicitly ask "what set of users/resources satisfies just this one predicate?" If that set is larger than intended, add another predicate. Write a test case that fails all conditions except the one you just questioned.

Pitfall 3: Untestable rule sprawl
The tell: over time, dozens of ABAC rules accumulate, some overlapping. No one is sure which rule fires for a given request. Testing coverage is sparse because the attribute space feels infinite.
Fix: treat each rule as a unit with its own boundary test suite. Gate policy changes on passing tests in CI (the Policy as Code pattern from Rung 9). Regularly audit for rules that duplicate or contradict each other, and remove or merge them. A policy that no one can confidently reason about is as dangerous as no policy.

Pitfall 4: Mixing decision logic into business code
The tell: attribute conditions are evaluated inline, scattered across service methods, controllers, and database queries. There is no single place to see "what are the access rules for invoice approval?"
Fix: centralize attribute based conditions into a decision layer, even if it's just a module with well named functions and a test file, before you graduate to a dedicated PDP. The goal is that every authorization decision traces back to one readable, testable location.

Pitfall 5: Forgetting the deny by default base
The tell: the policy file contains an allow rule for the new ABAC condition, but there is also an old catch all rule at the bottom that was meant as a temporary measure two years ago. The new ABAC rule is irrelevant because the catch all fires first.
Fix: establish deny by default as the explicit baseline. Every allow must be deliberate. Audit your policy for catch all allows or for rules whose conditions are satisfied by nearly every user. If the policy framework evaluates rules in order, ensure the deny base is not shadowed by any residual allow.

Pitfall 6: Stale attributes in long lived tokens
The tell: a user's approval limit is stored as a JWT claim, their limit is reduced following a demotion, but they continue making approvals above the new limit for the remaining lifetime of their token, because the ABAC rule reads the token claim, not the live user record.
Fix: for attributes that change as a result of administrative actions with security implications (limit changes, role downgrades, suspensions), either use short token lifetimes, force token invalidation on change, or look up those specific attributes live from the authoritative record at decision time rather than trusting the token snapshot.

Terms used.
Subject, The entity making the access request: a user, a service account, or a device. ABAC evaluates attributes of the subject as part of the decision.
Resource, The object being accessed. In ABAC, the resource's own attributes (owner, status, amount, classification) participate in the access decision.
Action, What the subject is trying to do: read, write, approve, delete, export. Actions can carry their own attributes (bulk vs single record) in more sophisticated models.
Attribute, A named property of a subject, resource, action, or environment used as input to an authorization rule. Examples: subject.department, resource.amount, environment.is business hours.
Environment attribute, A piece of context about the world at the moment of the request: current time, day of week, requesting IP address, VPN membership, system alert level.
Condition, The boolean expression in a policy rule that determines whether an allow (or deny) fires. A condition references attributes across one or more namespaces.
ABAC (Attribute Based Access Control), An authorization model where decisions are computed as functions of subject, resource, action, and environment attributes rather than derived from static role to permission assignments.
RBAC (Role Based Access Control), An authorization model where users are assigned roles and roles carry sets of permissions. Simpler and more auditable than ABAC; strains under contextual or fine grained conditions.
Role explosion, The combinatorial proliferation of roles that results when RBAC tries to encode conditions (department + limit + time) that are more naturally expressed as attribute predicates.
Policy, A set of rules that collectively define what is allowed and denied in a system. In ABAC, policy rules reference attributes; in RBAC, they reference role to permission mappings.
Deny by default, The baseline posture in which every access request is denied unless an explicit allow rule matches. The absence of a matching rule is a denial, never a grant.
Trusted state, Attribute values that have been fetched from an authoritative server side source (session, database, identity provider) and cannot be influenced by the requester.
Untrusted input, Data supplied by the client in a request body, URL parameter, or header. Untrusted input must never be used directly as an attribute value in a policy evaluation.
Stale claim, An attribute value embedded in a token at issuance time that no longer reflects the current state of the world. ABAC's use of subject attributes amplifies the risk relative to pure RBAC.
Policy Decision Point (PDP), The component responsible for evaluating policy rules against a decision request. The PDP is given attribute values and returns allow or deny.
Policy Enforcement Point (PEP), The component in application code that collects attributes, sends a decision request to the PDP, and enforces the resulting allow or deny on the actual operation.
Auditability, The property of an authorization system that makes it possible to determine, after the fact or in advance, who can do what and why. ABAC's runtime computation reduces auditability compared to RBAC's static tables.
Explainable decision, An authorization decision that can be traced to a specific rule and specific attribute values, enabling auditors and developers to understand why access was granted or denied.
Fail closed, The behavior of a system component that defaults to denial when it encounters an error or unavailability. The safe default for authorization components.
Fail open, The behavior of a system component that defaults to allowing access when it encounters an error. Dangerous in authorization contexts.
Subject attributes, Properties of the entity making the request used in policy conditions: department, role, approval limit, authentication method, and so on.
Resource level authorization, Authorization that considers the specific resource instance, its owner, status, sensitivity, rather than just the category of resource.
Authorization, The process of deciding whether an authenticated identity is permitted to perform a specific action on a specific resource.

Going deeper.

Read:
The original XACML specification introduced the subject/resource/action/environment taxonomy and the PDP/PEP split; even if you never use XACML, reading its data model sharpens your understanding of ABAC's structure.
NIST Special Publication 800 162 ("Guide to Attribute Based Access Control Definition and Considerations") is the authoritative reference for ABAC concepts without vendor lock in.
For the policy as code end of the ABAC spectrum, the Open Policy Agent documentation's "How Does OPA Work?" section shows how a real PDP evaluates attribute laden rules against input documents.

Practice:
Take an existing RBAC permission table in a project you know. Find one permission that implicitly requires knowing something about the resource (not just that the user has the role). Write that condition as an ABAC rule with all four attribute namespaces populated.
Write three boundary test cases for your rule: one that grants at the exact threshold, one that denies one unit over, and one that denies due to a cross attribute mismatch (subject.department ≠ resource.department with all numeric conditions satisfied).
Deliberately write an over broad version of your condition, leave out one predicate, and write a test case that the broad version passes but the correct version would deny. This is the "silent overgrant" exercise and is the single most clarifying practice in ABAC work.

Bridge to Rung 7:
The reason ABAC's expressiveness is a double edged sword is that more rules and more code paths mean more places where enforcement can silently diverge from policy. Rung 7 is entirely about that gap, the space between the policy you designed and the policy that is actually being enforced at runtime. Attackers specifically probe for that gap: endpoints that bypass the PEP, mass assignment vulnerabilities that let a caller set attributes the server should be computing, time of check to time of use races where a condition was true at evaluation but false by the time the operation executes. Everything you've learned about writing careful ABAC conditions in this lesson becomes more important once you realize how many ways the enforcement can fail to call the decision engine at all.


Part 11. Privilege Escalation.

Lesson 7, Privilege Escalation and the Enforcement Gap.
Your policy is perfect. The one endpoint nobody wired the check into is where you get owned.

Tier: Advanced Lesson handle: An enumeration of every entry point to one sensitive operation with the enforcement each passes through, and one closed gap (mass assignable field, unchecked path, or trusted client ID).

Intuition.

Picture a medieval fortress. The architects spent years designing the front gate: a portcullis, a drawbridge, a murder hole, guards checking papers at every shift change. The design document is meticulous. The gate is, genuinely, impenetrable.

Around the back, a maintenance door leads into the kitchen. It was added late in construction, after the security spec was written, and someone propped it open one afternoon to carry in grain sacks. Nobody put a guard there because the gate design said "all entry points secured." The gate is still perfect. The fortress fell through the kitchen door.

This is the enforcement gap in software: the distance between the authorization policy you believe is in place and the authorization checks that are actually executing on every live code path. The gap is not usually a design flaw. The policy might be correct, coherent, and well reviewed. The gap lives in execution, the route registered six months after the policy was written, the background job that nobody thought of as an "entry point," the GraphQL resolver added as a quick win that reuses data models but not middleware, the admin script a developer wired directly to the database and never put behind a check because "only devs have server access."

Every vector you will study in this lesson shares the same shape: a privileged operation exists, a policy governs it, and somewhere between the policy document and production code there is a path that bypasses the check. The attacker's job is to find that path. Your job is to find it first, close it, and then prove systematically that no other such paths remain.

What's actually happening.

Vertical vs horizontal escalation.

Privilege escalation divides into two families, and keeping them distinct sharpens your thinking.

Vertical escalation means gaining capabilities you were never supposed to have at any level, a regular user acquiring administrator permissions, a read only service account issuing write commands, a guest account accessing billing. The boundary crossed is a tier boundary: you end up with categorically more power than your role or trust level permits.

Horizontal escalation means operating at your permitted capability level but against resources belonging to a different peer, a user accessing another user's private documents, a customer reading a different customer's invoices, a moderator deleting posts in a community they do not moderate. The boundary crossed is an ownership or relationship boundary: you do not gain new capability types, you apply your existing capabilities against objects you are not authorized to touch.

Both are serious, but they have different root causes. Vertical escalation usually points to a broken role model, a path that skips permission checks, a field that lets you overwrite your own role, a service that does not re validate the caller's level. Horizontal escalation usually points to broken resource level checks, a query that finds the object but skips the ownership check, a direct reference that was never validated against the calling user's context. Rung 5 of this ladder covered horizontal escalation in the form of IDOR; this lesson focuses on vertical escalation and on the structural patterns that leave any check unexecuted.

Vector 1: Mass assignment.

Mass assignment is what happens when a server side model is populated directly from a client supplied payload with no filtering in between. The code looks harmless in isolation:

The intent is to let a user update their own profile fields, name, email, bio. The problem is that request.body is entirely controlled by the caller. If the User model also has a role field, a verified flag, or a subscription tier column, a caller who knows (or guesses) those field names can include them in the same request body:

If the server binds the entire payload without filtering, role gets updated. The caller just vertically escalated without touching any role assignment endpoint.

The fix is allow listing: explicitly enumerate the fields a user is permitted to set through this particular operation and bind only those. Deny everything not on the list. This is the inverse of block listing (trying to name the dangerous fields and strip them), which fails as soon as a new sensitive field is added and someone forgets to add it to the block list. Allow listing is additive; block listing is subtractive. Additive defenses win.

Mass assignment appears in every web framework that offers some form of automatic model binding. The specific syntax differs, but the pattern and the fix are universal. If your framework has a concept of "strong parameters," "permitted attributes," or an explicit field allow list on update operations, use it everywhere without exception.

Vector 2: The unchecked new endpoint.

Authorization middleware is most commonly applied at the routing layer, a function that runs before the handler and checks whether the caller has the necessary permission. This works well until a new route is added.

The pattern that creates the gap is not laziness. It is a common structural assumption: "We added authorization middleware globally, so new routes are covered." This is true only if the middleware applies to every possible route, including routes not yet written, in a way that fails closed rather than open. Many framework configurations do not guarantee this. The developer adds a new endpoint, tests the happy path, ships it, and never thinks to ask whether the check is actually running.

A variant is the route that was added behind a feature flag, tested in a restricted environment where the middleware was in place, but the flag evaluation happens before the authorization check in production, and the flag environment does not have the same middleware stack. Another variant is the admin API server running on a different port or path prefix that was excluded from the main application's middleware to simplify internal use.

The systematic defense is not to trust that "we have middleware, so we're fine", it is to prove, for every entry point, which checks it passes through. This is the core skill of this lesson and the heart of the artifact you produce.

Vector 3: Trusting client supplied identity.

This vector is simpler to state than it appears: a server trusts a value that the caller controls and uses that value as the authoritative identity for authorization decisions.

The classic form is a request that includes tenantId or userId as a query parameter or request body field, and the server uses that value to scope its data query, without verifying that the caller is allowed to act as that tenant or user. The caller changes the parameter and accesses a different entity's data.

A subtler form is a microservice that receives a structured request object containing a userId field and trusts it because "it came from an internal service." If that internal service ever accepts a caller influenced object and passes it downstream without re validating the identity fields against the original authenticated session, the trust has been delegated to the original caller, who may not deserve it.

The fix is to derive identity from trusted state, from a verified token, from the authenticated session, from a cryptographically signed claim, and never from fields in the request body or URL parameters that the caller can freely set. When identity must be passed between services, it should travel as a signed token or be re derived from the authentication context, not as a plain field that any intermediary or caller can overwrite.

Vector 4: The confused deputy.

A confused deputy is a privileged component that acts on behalf of a less privileged caller without re validating whether the caller is authorized for the action the component is about to take.

The name comes from an analogy: a sheriff (the deputy) has the authority to access things the townsfolk cannot. If the townsfolk can trick the sheriff into using that authority on their behalf, by handing the sheriff a request that looks legitimate, the townsfolk have effectively borrowed the sheriff's authority without earning it.

In software, the deputy is typically a backend service that has broad permissions: a payment processor, a file storage layer, a mailer, a job scheduler. A user facing API receives a request and calls the downstream service. If the API verifies authentication (the user is logged in) but skips authorization (the user is allowed to do this specific thing), it passes an authorized looking request to the deputy. The deputy, trusting its caller, acts on it.

The deputy trusts its immediate caller instead of re validating the original principal, so a skipped authorization check upstream becomes a completed privileged action downstream.

Confused deputy vulnerabilities tend to concentrate at service boundaries, places where one service assumes another has already checked what needs to be checked, and the other makes the same assumption in reverse. The fix is defense in depth at boundaries: each service re validates the identity and permission of the originating principal for the action being requested, not just the identity of its immediate caller.

Vector 5: TOCTOU, time of check to time of use.

A TOCTOU vulnerability occurs when the state of the world changes between the moment an authorization check runs and the moment the authorized action is executed.

A simple example: a user's subscription is checked at the start of a long operation, they are a paying subscriber, so they are allowed to export a large dataset. Midway through the export, the subscription lapses (payment failed, subscription cancelled, admin revoked it). The export completes using the permission that was valid at check time but is no longer valid at use time.

A more dangerous example: a workflow involves checking whether a resource is owned by the caller, then modifying it. Between the ownership check and the modification, another request changes the ownership (perhaps through a transfer or reassignment endpoint). The modification now runs against a resource that the caller no longer owns.

The gap between the check at t1 and the use at t2 is where a permission that was valid becomes invalid without the server noticing.

TOCTOU is harder to close than the other vectors because it requires either holding a lock across the check and use sequence (which has its own complexity costs) or re validating at the point of use rather than only at the point of check. For long running operations, the practical answer is often to bind the check and the relevant state together, capture the permission decision and the data it was evaluated against at the same moment, and reject the operation if that state has changed by the time the effect is applied.

The structural skill: entry point enumeration.

All five vectors share a single enabling condition: a path to a sensitive operation that is not passing through the expected enforcement. The adversarial mindset required to find these paths is not about memorizing attack patterns, it is about systematically doubting your own assumption that enforcement is everywhere.

The discipline is entry point enumeration: for a given sensitive operation, list every code path that can trigger it. Not just the routes a user can click through in the UI. Routes a user can reach by modifying a URL directly. Routes exposed in an API that the frontend does not use but an HTTP client can call. Background jobs. Message queue consumers. Scheduled tasks. GraphQL mutations and subscriptions. Admin command line scripts. Database triggers. Webhook handlers. Internal service to service calls. Migration scripts.

Every entry point converges on the same sensitive operation, but only the ones drawn with a solid enforcement label actually gate it, the dashed paths are undocumented or unchecked gaps.

For each entry point, document exactly what authorization check runs, where in the stack it runs, what trusted state it draws from, and what happens if the check fails (does it fail open or closed?). If you cannot document the check, if you have to say "I assume the middleware handles it", that entry point is a candidate gap until proven otherwise.

This is a shift in mindset from rung 2 of this ladder. Rung 2 established the foundational principle: the server decides, and it always enforces. That was the belief level. Rung 7 is the proof level: you do not assume enforcement exists everywhere, you trace every path and confirm it.

The difference between a security aware developer and a security thinking developer is exactly this: the first knows what good enforcement looks like and tries to add it everywhere; the second treats their own belief that enforcement is everywhere as the threat model and tries to falsify it.

Enforcement gaps in non HTTP entry points.

The HTTP routing layer is well understood territory and tends to get the most attention. The gaps that slip through most often in mature systems are elsewhere:

Background jobs are particularly fertile ground. They commonly run as a privileged service identity, accept job payloads that were enqueued by user facing code, and execute without any further identity verification. If the payload was enqueued by a path that skipped an authorization check, the job will execute the unauthorized action on behalf of whoever submitted the payload. The job itself sees only the payload, not the caller's authorization context.

GraphQL resolvers often bypass route level middleware because each resolver is a separate function. A permission check on the top level query resolver does not automatically check nested resolvers. A field that is harmless in isolation might expose privileged data when combined with a mutation resolver that was added without thinking about access control.

Webhook handlers accept requests from external systems and often get lighter scrutiny on the grounds that "the source is trusted." But trust needs to be established and scoped, a webhook from an authenticated payment provider is not the same as authorization to modify arbitrary internal records based on whatever the webhook payload contains.

Admin scripts and migrations are the most frequently overlooked. They live in the codebase, they touch the database directly, and they often have no authorization layer at all because they are assumed to be run only by authorized humans at the command line. The gap is not that the scripts are misconfigured, it is that the sensitive operation now has a code path that has zero enforcement, and if that path is ever reachable by less trusted input (a CI pipeline, a shared server, a job that calls the same underlying function), the assumption collapses.

The workflow (copy this).

Goal: Enumerate every entry point to one sensitive operation. Document the enforcement at each. Find one gap. Close it. Produce the enforcement matrix.

Step 1: Pick one sensitive operation.
Choose an operation with meaningful consequences, promoting a user to admin, exporting all customer data, deleting a resource, issuing a refund. Specificity matters; "read data" is too broad.

Step 2: Enumerate all entry points.
Go through every layer:
HTTP routes (REST, RPC, GraphQL mutations and queries)
Background jobs that eventually call the same underlying logic
Message queue consumers
Scheduled tasks and cron jobs
Admin CLI scripts
Internal service to service calls
Webhook handlers
Database triggers or stored procedures
Write them all down. If a route exists but you are not certain it is reachable in production, include it with a note, the uncertainty itself is signal.

Step 3: For each entry point, document the enforcement chain.
For each entry point, answer:
What identity is established, and from what trusted source?
What permission is checked, and where in the stack?
What happens if the check fails, 403, silent no op, exception, or nothing?
Is there a chance the check could be bypassed by state change between check and use (TOCTOU)?

Be specific. "Middleware handles it" is not documentation. Name the middleware, describe what it checks, and explain why you are confident it runs for this route.

Step 4: Identify gaps.
A gap is any entry point where:
The enforcement chain cannot be fully documented (you are guessing)
The identity comes from caller controlled input rather than trusted state
The check is on the outer layer but the inner function can be called directly
No check is documented at all

Step 5: Close one gap.
Choose the highest severity gap. Apply the fix: add the check, allow list the fields, derive identity from trusted state, or add the re validation at the boundary. Write a test that proves the gap is closed, a test that passes a request through the formerly ungated path and asserts it is rejected.

Step 6: Document.
Produce the enforcement matrix (see next section). This is your artifact.

Produce the artifact.

The artifact is an enforcement matrix for one sensitive operation, plus a closed gap section.

The matrix does not need to be exhaustive on every detail, it needs to be honest. An entry point you cannot fully document is more valuable to have in the matrix as an acknowledged gap than to have omitted because you were not sure how to describe it.

Pitfalls.

Pitfall 1: Auditing only UI reachable paths
The most common mistake is scoping the audit to what the frontend can do. The frontend is a display layer, not a security boundary. An attacker does not use your frontend. They send HTTP requests directly, enqueue jobs with crafted payloads, and look for every URL pattern in your JavaScript bundles or API documentation. If your enforcement matrix was produced by clicking through the app, it is incomplete by construction. The sweep must cover every route the server will respond to, regardless of whether any UI component links to it.

Pitfall 2: Allow listing nothing (mass assignment left open)
The fix for mass assignment is an explicit allow list, fields the caller is permitted to set, enumerated at the point of binding. The pitfall is applying no filtering at all, on the grounds that "our fields don't include anything sensitive right now." Sensitive fields get added. The allow list does not update itself. When the isVerified boolean is added to the user model six months later without anyone thinking to update the binding filter, the gap opens silently. The allow list must be the default pattern, not an after the fact addition when something obviously dangerous appears.

Pitfall 3: Background jobs with no re check
A job is enqueued by user facing code that ran an authorization check. The job later executes and performs the privileged operation. The assumption is that the check at enqueue time is sufficient. It is not, for two reasons: the caller's permissions may have changed between enqueue and execution, and the enqueue path itself may have been reachable through a gap that skipped the check. Jobs should treat their payload as untrusted input. Either the job re derives and re checks the originating principal's authorization at execution time, or the job is designed so that its payload cannot cause unintended privilege escalation regardless of what it contains.

Pitfall 4: Trusting internal callers blindly
"It came from an internal service" is not authorization. Internal network position is not the same as verified identity or scoped permission. An internal service that was compromised, misused, or called with attacker influenced input is just as dangerous as an external caller when it reaches a sensitive operation. Service to service calls should carry identity and permission information derived from the originating principal and the originating request, not just the identity of the calling service. Zero trust architecture formalizes this, but the principle is independent of any particular framework: every caller, internal or external, should be explicit about who they are acting on behalf of and what permission they are exercising.

Pitfall 5: Ignoring TOCTOU on stateful checks
A check that passes once should not be assumed to remain valid. This is especially important for long running operations (batch jobs, exports, streaming responses) and for operations that involve multiple steps (check ownership, then modify; check quota, then provision). Wherever state relevant to an authorization decision can change during the window between check and use, the check should be designed to detect that change and fail safely. This usually means re validating at the critical moment of effect, not only at the moment of entry.

Pitfall 6: Treating the matrix as a one time artifact
An enforcement matrix produced once and never updated becomes a false comfort. New routes are added, new jobs are scheduled, new resolvers are registered. The matrix must be updated alongside code changes, or better: the existence of a check on every sensitive entry point should be validated automatically, in tests that call paths directly and assert enforcement behavior, not in documents that assert what should be true. The matrix is a design document; the tests are the proof.

Terms used.
Privilege escalation, gaining access capabilities beyond what you are authorized for, either by acquiring a higher permission tier (vertical) or accessing peer level resources you do not own (horizontal).
Vertical escalation, privilege escalation that crosses tier boundaries, a regular user gaining administrative capabilities, or a read only principal gaining write access.
Horizontal escalation, privilege escalation that stays within a tier but crosses ownership or relationship boundaries, accessing another user's resources using your own permission level.
Mass assignment, a vulnerability where a server binds a caller controlled payload directly to a data model without filtering, allowing the caller to set fields they should not be able to modify.
Allow listing, explicitly enumerating the fields (or values) that are permitted, rejecting everything else. The preferred defense against mass assignment, as opposed to block listing.
Enforcement gap, the distance between where a policy says authorization should be enforced and where it is actually enforced in running code.
Entry point enumeration, the systematic process of listing every code path that can trigger a sensitive operation, regardless of whether that path is UI visible or not.
Confused deputy, a privileged component that acts on behalf of a less privileged caller without re validating whether the caller is authorized for the action, effectively lending its authority to the caller.
TOCTOU (time of check to time of use), a class of vulnerability where the state relevant to an authorization decision changes between when the check runs and when the authorized action executes.
Trusted state, data that cannot be modified by the caller and has been verified through a cryptographic mechanism (e.g., a signed token, a server side session), as opposed to untrusted input the caller supplies.
Untrusted input, any value that the caller controls and that has not been independently verified, request body fields, query parameters, HTTP headers supplied by the client.
Fail closed, the behavior of a system that denies access when it cannot determine whether access should be granted. The safe default. Opposite of fail open.
Fail open, the behavior of a system that permits access when it cannot determine whether access should be granted. Never the correct default for authorization.
Defense in depth, the security principle of applying multiple independent layers of control so that the failure of any single layer does not directly lead to a compromise.
Principal, the entity whose identity and permissions are being evaluated, typically a user, a service account, or an API client.
Permission, a named, specific capability (e.g., ) that a principal either has or does not have for a given operation on a given resource.
Deny by default, the default posture where access is denied unless explicitly granted. The correct starting assumption for any authorization system.
Server side enforcement, authorization decisions made and enforced in server controlled code, not in the client. The only kind of enforcement that counts.
Client side enforcement, access control implemented only in the UI or client application, which any attacker with HTTP access can bypass entirely.
Blast radius, the scope of damage that results from a successful exploit of a given vulnerability, how many records are exposed, how many tenants are affected, how many operations can be taken.
Audit log, a tamper evident record of authorization relevant events: who accessed what, when, with what decision outcome. Essential for detecting escalation after the fact.

Going deeper.

Read:
OWASP's Top Ten discussion of Broken Access Control covers mass assignment and path specific bypass patterns with examples from common frameworks. The OWASP Testing Guide has a chapter on authorization testing that maps closely to the entry point enumeration workflow.
STRIDE threat modeling (particularly "Elevation of Privilege") provides a structured vocabulary for thinking about escalation vectors during design, before code is written.
On confused deputy specifically, Norm Hardy's original 1988 paper is short and worth reading, the problem is older than the web and its clarity has not aged.

Practice:
Take one route in a codebase you own and trace its full authorization path from HTTP request to database write. Document it in matrix form. Then do the same for the most recently added route. Compare the two.
Write a test that attempts to send in a profile update payload as an authenticated non admin user. It should fail with a 200 that leaves the role unchanged, not a 403, because the route is legitimate, only the field is not. If it fails by escalating the role, you have found a mass assignment gap.
Enumerate every background job in one service. For each, answer: where was the identity of the originating principal last verified, and is that verification result still valid when the job runs?

Bridge to rung 8:
The most consequential form of horizontal escalation at scale is the one where the "peer" you are accessing belongs to a completely different organization. Multi tenant systems must treat tenant isolation as an invariant that is structurally enforced, not a filter that developers remember to add, not a middleware that might be bypassed by a new route, but an architectural constraint that makes cross tenant data access physically impossible without an explicit override. Rung 8 takes the enforcement gap discipline from this lesson and applies it to the hardest boundary in SaaS systems: the tenant boundary.


Part 12. Multi Tenant Isolation.

Rung 8, Multi Tenant Isolation: The Unbypassable Invariant.
One missing filter is a data breach: A single forgotten lets one customer read another customer's records, the worst headline in SaaS.

Tier: Advanced Lesson handle: A chosen tenancy strategy justified by blast radius and cost, the layer where the tenant filter cannot be forgotten, and a request trace proving tenant context came from trusted state.

Intuition.

Picture an apartment building. Every tenant has a key. The building manager issues each key from behind the front desk, tenants don't bring their own keys from home, and they don't get to carve a copy for themselves. The key physically cannot open any door except the tenant's own unit: that is a property of the lock and key design, not a property of the tenant's good intentions.

Now imagine a different building with a different security model: there is only one master key, and every locksmith who installs a door is supposed to remember to add a "tenant check" plate to the lock. If even one locksmith forgets, on one door, on one Tuesday, any key opens that door. The safety property is only as strong as the least careful worker.

Multi tenant isolation in software is that second building, and the engineer who forgets is not careless, they just didn't know the convention, or they were moving fast, or they were writing a one off admin script that "didn't need it." Your job at rung 8 is to design a system where the tenant filter is structural, not conventional: baked into the design so that the forgetful engineer still gets the right answer.

This is the difference between a security policy that relies on discipline and a security invariant that relies on physics. You want physics.

What's Actually Happening.

The anatomy of cross tenant leakage.

In a SaaS application, most data belongs to a tenant. Orders belong to a company. Documents belong to an organization. Messages belong to a workspace. When multiple tenants share infrastructure, which is the economic reality of most SaaS products, a database table holds rows for all of them, distinguished by a discriminator column: tenant id, org id, workspace id, whatever the domain calls it.

Every query that retrieves or modifies rows from that table must scope to the correct tenant. When it doesn't, you get cross tenant leakage. The leaked query returns rows from other tenants, the application surfaces them to the wrong user, and a customer reads data they have no business seeing.

Cross tenant leakage is not a subtle vulnerability. It is not a chain of five exploits. It is a single missing clause in a single query. The customer who discovers it sends a screenshot to your CTO, your security team, and your enterprise prospect's CISO, in that order. The headline writes itself.

The terrifying part is that the application looks completely correct from the perspective of the engineer who wrote that query. The query returns rows. The rows are valid. The application renders them. There is no error, no stack trace, no 500, just the wrong data silently on the screen.

Why per query discipline fails.

The naive approach: tell every engineer who writes a database query to remember to add. This works exactly as well as telling every engineer to remember to sanitize SQL inputs, which is to say, it works until it doesn't, and when it doesn't, the consequences are severe.

The per query approach fails for several reasons:

New engineers don't know. Someone joins the team on month two. The tenancy convention is in a confluence page that hasn't been updated since the initial architecture. They write a perfectly reasonable looking query. It has no tenant filter.

Copy paste propagation. A developer finds an example query, copies it, removes the tenant filter because it "doesn't apply here," and is wrong.

The admin path. An internal tool, a data migration script, a background job, something that is "not customer facing" and therefore "doesn't need the filter." Except it does, because it touches the same table.

Code review misses it. A 200 line PR has one query buried in a service layer. The reviewer checks the logic, the error handling, the tests. The missing clause is invisible to someone who isn't specifically auditing for it.

The conclusion is uncomfortable but inescapable: if your tenancy model requires every query author to remember to add a filter, you do not have a tenancy model. You have a prayer.

The spectrum: from fragile to structural.

Think of a spectrum from most fragile to most structural:

Manual filtering, the raw query layer. Engineers add in every query by hand. Zero enforcement. One bad PR = breach. The blast radius of a mistake is bounded only by how many rows the query touches.

ORM level default scopes. Many ORMs allow you to define a default scope on a model that automatically appends a condition to every query. The filter is centralized in one place, but it can be bypassed. Developers who know the "unscoped" or "without scope" escape hatch will use it, sometimes legitimately, sometimes carelessly. The filter is conventional, not structural.

Scoped data access layer, the DAL pattern. Your application never calls the database directly from business logic. All database access goes through a data access layer (repository, DAO, query builder, whatever your stack calls it). The DAL is initialized with a tenant context and physically cannot issue a query without the filter, there is no method on the DAL that accepts a raw query. New engineers can't bypass it because there is no bypass surface. This is the sweet spot for most applications.

Database row level security. The database itself enforces that every query from a given session can only see rows belonging to the current tenant. The application sets the tenant context at connection time (or in a session variable), and the database engine silently appends the predicate to every query, regardless of what SQL the application sends. No application level code can forget this. The protection is enforced outside the application's trust boundary. This is the strongest model, at the cost of some operational complexity.

The right place on this spectrum depends on your team, your stack, and how much you trust "convention." Larger teams with more engineers moving faster should lean harder toward the structural end.

The further right, the less a forgetful engineer can break, enforcement moves from convention to physics.

Separate DB vs separate schema vs shared table.

Before you can enforce tenancy, you have to choose how tenants are physically isolated. Three broad strategies exist, and each has a different blast radius when something goes wrong.

Separate database per tenant. Each tenant gets their own database instance. A bug in a query cannot reach another tenant's data because there is no other tenant's data in the same database. Blast radius: zero cross tenant exposure from application bugs. Cost: high. Operational overhead multiplies with tenant count. Schema migrations must run against every database. Connection pool management becomes complex. This model is justified for highly regulated industries (healthcare, finance, government) where the cost of a breach far exceeds the cost of the infrastructure.

Separate schema per tenant. A single database engine runs multiple schemas (namespaces), one per tenant. Tables exist in tenant acme.orders and tenant globex.orders rather than shared.orders. A query that forgets to qualify the schema name will fail or hit the wrong schema, which is at least a loud failure rather than a silent data leak. Blast radius: contained but not zero, a badly crafted cross schema join can still leak. Cost: medium. Schema migrations must still run per tenant, but the database infrastructure is shared. This is a reasonable middle ground for mid market SaaS products.

Shared table with discriminator column. All tenants share the same table. Every row has a tenant id column. Blast radius: a single bad query exposes all tenants. Cost: lowest. Schema migrations run once. Connection pooling is simple. This is the default choice for most SaaS startups, and it is fine, provided you enforce the discriminator at a layer that cannot be bypassed.

The cheaper the isolation strategy, the more weight falls on the enforcement layer to prevent a total breach.

Choosing a strategy is not purely a security decision. It is a security versus cost tradeoff, and you must justify it explicitly. The justification artifact at the end of this lesson asks you to do exactly that.

Tenant context from trusted state, never from the client.

Here is where rung 8 connects directly to rung 7. If your application derives the current tenant from something the client supplies, a tenantId query parameter, an header, a field in a JSON body, you have handed the attacker the bypass. They set and your tenant filter becomes a tenant selector. The filter is correctly applied; it is just filtering to the wrong tenant.

Tenant context must come from trusted state. The usual source is the authenticated session: the server decoded and validated the access token, extracted the tenant claim from inside it (which the issuer signed and the client cannot modify), and that claim is the tenant identity for the duration of the request. The tenant ID lives in server side session state, not in the incoming HTTP parameters.

The rule is simple: the tenant context is derived from the token the server validated, never from a field in the request that the client controls. You trust the issuer. You do not trust the client.

There is an important edge case worth naming: multi tenant users. In some platforms, a single user account belongs to multiple tenants (a consultant, an agency admin). In these cases, the token might carry multiple tenant memberships, and the user selects which tenant they are "acting as" for a given session. That selection might be made at login time (embedded in the token) or at request time (the server reads an explicit "active tenant" from a verified session store). Even then, the server verifies that the user actually belongs to the requested tenant, the client cannot manufacture that membership. The server's session store is trusted. The client's request is not.

Composition: tenant scope plus ownership scope.

Rung 5 taught you resource level authorization: owning an object is the gate to acting on it. Rung 8 adds a layer on top, but it is not a replacement. It is a composition.

Owning an object is meaningless if the object belongs to a different tenant. The check is not "does this user own this object?" in isolation. It is "does this object belong to this tenant, and does this user own it within this tenant?" Both conditions must hold. The tenant scope narrows the universe to this tenant's objects. The ownership check narrows further to objects this user controls.

In practice, this usually means: your tenant filter runs at the data access layer (structural, automatic), and your ownership check runs on top of the already scoped result (explicit, per resource). You never own a cross tenant object, because the cross tenant object is invisible to your queries before the ownership check even runs.

This composition is important. If you have a scoped DAL that injects the tenant filter, but your ownership check accepts a raw object id parameter and looks it up with an unscoped query, you have a gap. The ownership check path must also respect the tenant scope.

The default safe principle.

Good security design satisfies this property: a new engineer who has never heard of your tenancy model writes a query using your standard patterns and still gets the right answer. The safe path is the easy path.

If you've built a scoped DAL, the new engineer calls and automatically gets only orders from the current tenant. They don't have to know about tenant IDs. They can't forget something they were never asked to do. The invariant holds regardless of their knowledge.

If you've enabled row level security at the database level, the new engineer writes a raw SQL query that would have been a breach, and the database silently scopes it to the current tenant anyway. The invariant holds regardless of the quality of the query.

"Default safe" is the goal. Every design choice you make should push toward: what happens when someone does the naive, obvious thing? If the naive thing is safe, you've designed well. If the naive thing is a breach, you've built a trap.

The Workflow (Copy This).

This is the three step workflow for establishing multi tenant isolation in a service. Work through it in order when building a new service, auditing an existing one, or adding tenancy to something that wasn't multi tenant before.

Step 1: Choose and justify your tenancy strategy.

Write down which of the three strategies (separate DB, separate schema, shared table) you are using. Then write the justification in terms of blast radius and cost:
What is the worst case cross tenant exposure if a bug slips through the application layer?
What is the operational cost of this model at your current and projected tenant count?
Does your compliance posture (HIPAA, SOC 2 Type II, GDPR, contractual obligations) mandate any minimum isolation level?

If you're choosing shared table (the most common choice), be explicit that your defense is the enforcement layer, and commit to what that layer is.

Step 2: Establish the enforcement layer.

Decide where the tenant filter lives, and make sure it is the layer that cannot be bypassed:
If using database row level security: define the policy, identify how the tenant context is set in each session, and verify that there is no connection path that bypasses the policy.
If using a scoped DAL: make sure the DAL is the only way business logic reaches the database. If there are escape hatches (raw query methods, admin utilities), document them explicitly and audit their callers.
If using ORM default scopes: document the bypass mechanism and explicitly review every caller that uses it.

Draw a simple diagram: Request becomes Auth middleware becomes Tenant context set becomes DAL / RLS becomes Database. Label where the tenant filter is enforced and why it can't be skipped.

Step 3: Trace a request to verify trusted state derivation.

Pick a real request from your application, one that reads or writes tenant owned data. Walk it from the client to the database:
Where does the request enter? (HTTP handler, GraphQL resolver, gRPC handler)
Where is the token validated? What middleware or interceptor does this?
Where is the tenant context extracted from the validated token?
How is the tenant context passed to the data access layer? (Thread local, request context object, dependency injection, function parameter)
Where does the tenant filter get applied? (DAL constructor, ORM scope, RLS session variable)
What does the SQL that actually runs against the database look like? Does it have the tenant predicate?

If you can answer all six questions with specific code references, you have a verifiable trace. If you hit a "I think it works" somewhere in that chain, that is your gap.

Every hop after the token check carries tenant identity as trusted state, the client never gets to name its own tenant.

Produce the Artifact.

Your lesson handle is: a tenancy strategy justification, an enforcement layer description, and a request trace. Use this template:

This artifact is the conversation you want to have with your security reviewer, your infrastructure team, or the engineer onboarding to this service. It answers the three questions that matter: where is the data, where is the filter, and where did the tenant ID come from?

Pitfalls.

Pitfall 1: Tenant ID from the client

The tell: your application reads tenantId from a query parameter, request header, or JSON body and uses it to scope database queries without verifying that the authenticated user actually belongs to that tenant.

Fix: derive the tenant context exclusively from validated token claims or a server side session store. If you must accept a tenant hint from the client (e.g., a user switching between organizations), verify server side that the authenticated user is a member of the requested tenant before setting the context. The verification goes against your own authoritative membership store, not the client's assertion.

Pitfall 2: Filtering in application code only, with no structural guarantee

The tell: your database has no row level security, your ORM has no default scope, your DAL has no built in filter, and tenancy is enforced by "every query includes the WHERE clause."

Fix: move the enforcement to a layer that is harder to bypass. At minimum, build a scoped repository or data access object that is initialized with tenant context and adds the filter in a single, centralized method. Make it the only permitted path to the database from business logic. The investment is small; the safety gain is large.

Pitfall 3: Cross tenant joins and subqueries

The tell: a query joins across two tables where one is tenant scoped and one is global, and the join condition doesn't include the tenant discriminator. Or a subquery selects from a tenant scoped table without a tenant filter, feeding its results into a parent query that is tenant scoped.

Fix: review every join and subquery that touches tenant owned tables. If the join is between two tenant owned tables, both sides need the tenant predicate. If you're joining a tenant table to a global lookup table, the global table is safe, but verify that the lookup table actually contains no tenant specific data. Use your ORM's scoped model objects on both sides of joins, not raw table references.

Pitfall 4: Admin and background paths skipping the scope

The tell: your customer facing API correctly scopes to a tenant, but your internal admin dashboard, your data export jobs, your billing reconciliation scripts, and your support tooling all use unscoped queries because "only internal staff uses these."

Fix: internal staff can make mistakes. Admin tooling is also an attack surface (compromised admin account, SSRF, confused deputy). Require explicit, auditable justification for any query that intentionally crosses tenant boundaries. Name those places in code. Wrap them with audit logging. Review them in security audits. The default should still be tenant scoped, with deliberate, documented exceptions, not the reverse.

Pitfall 5: Cache keys not tenant scoped

The tell: you cache the result of an expensive query by a key that doesn't include the tenant ID, for example, and serve the cached result to any tenant who hits the same key.

Fix: include the tenant identifier in every cache key that wraps a tenant scoped result. The pattern is. This applies to in process caches, distributed caches (Redis, Memcached), HTTP response caches (CDN edge caching), and database query caches. Audit your cache key construction the same way you audit your query filters.

Pitfall 6: Background jobs losing tenant context

The tell: a background job is enqueued in the context of a specific tenant (e.g., "send the weekly report for tenant Acme"), but by the time it runs, the tenant context has been lost, the job runner has no tenant in scope, or it inherited the context of the previous job that ran on the same worker.

Fix: when a background job is enqueued, serialize the tenant context (the tenant ID, derived from trusted state at enqueue time) into the job payload. When the job runs, the worker reads the tenant ID from the payload and establishes the scoped context before doing any database work. The tenant context is data in the job, not ambient state in the worker process. Workers should also clear their tenant context between jobs to prevent bleed from a previous execution.

Terms Used.
Multi tenancy: An architecture where a single deployment of software serves multiple independent customers (tenants), typically sharing infrastructure.
Tenant: A distinct customer or organizational unit whose data must be isolated from all other tenants. Tenants share infrastructure but must not share data.
Tenant isolation: The property that one tenant's data is inaccessible to another tenant's users and queries, regardless of application bugs or user behavior.
Tenant discriminator: A column (or schema, or database) that identifies which tenant owns a given row or set of rows. In shared table designs, this is typically a tenant id column present on every tenant owned table.
Cross tenant leakage: A defect where a query, API response, or rendered page returns data belonging to a tenant other than the one the authenticated user belongs to.
Row level security (RLS): A database feature where access policies are defined at the table level, and the database engine automatically filters query results to rows the current session is permitted to see. The filter runs inside the database, below the application layer.
Scoped data access layer: An application layer pattern where all database access is mediated by an object or set of functions that are initialized with tenant context and automatically inject the tenant filter into every query they issue. Business logic uses only this layer, never raw database access.
Blast radius: The maximum scope of harm if a given control fails. In tenancy, the blast radius of a missing filter is the set of tenants whose data could be exposed.
Trusted state: Data that has been verified by the server and cannot be modified by the client. In authorization contexts, the claims inside a validated, server verified token are trusted state. Request parameters supplied by the client are not.
Untrusted input: Any data that arrives from outside the trust boundary, the client, an external API, a user supplied field. Must be validated before use. Must never be used directly as a security principal or tenant identifier.
Authorization: The decision of whether an authenticated principal is permitted to perform a specific action on a specific resource. Distinct from authentication (proving identity).
Principal: The authenticated entity making a request, a user, a service account, a device.
Resource: The object being acted upon, a document, an order, a message. Tenant owned resources must be scoped to their tenant before resource level authorization checks run.
Resource level authorization: The check that a principal is permitted to act on a specific instance of a resource (not just instances of that resource type in general). Covered in rung 5.
IDOR (Insecure Direct Object Reference): A vulnerability where a user can access a resource by supplying its identifier directly (e.g., ) without the server verifying ownership or tenancy. The rung 5 vulnerability that tenancy isolation compounds.
Ownership check: A verification that the requesting user controls or is associated with the specific resource being acted upon. Must be performed within the tenant scope, not across tenants.
Client side enforcement: Hiding or disabling UI elements to prevent unauthorized actions. Not a security control, the server must enforce independently.
Server side enforcement: Authorization decisions made and enforced by the server, where the client cannot interfere. The only valid location for security controls.
Defense in depth: Layering multiple independent controls so that no single failure produces a breach. In tenancy, this means RLS plus a scoped DAL plus application level checks, each catching what the others might miss.
Privilege escalation: Gaining access or capabilities beyond what is legitimately granted. Horizontal escalation (accessing another user's data) is the classic form of a cross tenant breach.
Fail closed: A design where the default behavior on any error, ambiguity, or missing context is to deny access rather than permit it.
Audit log: An immutable record of access decisions and actions, sufficient to answer "who accessed what, when, and from which tenant context."

Going Deeper.

Read:
Think carefully about the connection between this lesson and rung 5. If your scoped DAL enforces the tenant boundary but your ownership check code accepts an unscoped object ID, you have a composed vulnerability: the tenant filter holds but the ownership check is still an IDOR. Re read rung 5 with the lens of "does my ownership check respect the tenant scope?"
Study your database's row level security documentation. PostgreSQL's RLS implementation is the most widely documented; it uses statements on tables, and policies can reference session variables set by the application. Understanding how the session variable is set and cleared is critical operational knowledge.
Review how your ORM handles default scopes and "unscoped" queries. Every major ORM has a mechanism to bypass default conditions, intended for legitimate use (admin queries, cross tenant analytics). Knowing the bypass mechanism lets you audit its callers.

Practice:
Pick an existing service you work on. Walk the request trace template in this lesson for one read endpoint and one write endpoint. Write down the answers to all six questions. Note any "I think it works" gaps.
Audit your cache keys. Search your codebase for cache set/get calls that operate on tenant owned data. Verify each one includes the tenant ID in the key.
Find your background jobs. For each one that touches tenant owned data, verify that the tenant ID is serialized into the job payload at enqueue time and restored at execution time.
Ask: "What happens if a brand new engineer on my team writes a query using our standard scaffolding, without looking anything up?" If the answer is "they'd probably forget the tenant filter," plan your path to making the safe path the default path.

Bridge to Rung 9:

You now have tenant isolation as a structural invariant inside a single service. But authorization logic, including tenant checks, ownership checks, and role checks, is scattered across every service in your fleet. Each service re implements the same logic, sometimes differently. When a policy changes, you update it in twelve places and hope you get all twelve. When an auditor asks "show me your authorization policy," you gesture at a thousand lines of if statements spread across the codebase.

Rung 9 addresses this directly. Policy as code externalizes the authorization decision from the service that enforces it. A Policy Decision Point (PDP) evaluates a declarative, versioned, testable policy and returns a verdict. The service's Policy Enforcement Point (PEP) calls the PDP and acts on the verdict, without encoding the logic itself. Policy changes deploy like code: reviewed, tested, versioned, rollback able. Tenancy rules, ownership rules, role rules, all of them expressed in one place, tested in one place, audited in one place.

That is the next rung: splitting the decision from the enforcement, and expressing policy as code.


Part 13. Policy As Code.

L09, Policy as Code: Separating Decision from Enforcement.
Authorization scattered across a thousand if statements is unauditable, untestable, and unfixable at scale: pull the rules into one versioned artifact that a team can read, diff, test in CI, and reason about as a whole.

Tier: Expert Lesson handle: One real rule expressed as a standalone policy artifact (Rego/Cedar style pseudocode) with the decision split from the enforcement call site, three policy tests (allow/deny/edge), and a centralized vs embedded deployment choice with written rationale.

Intuition.

Picture a functioning court system. Before the trial begins, the bailiff goes out and collects the facts: the defendant's name, the charge, witness statements, the circumstances of the alleged act. The bailiff does not decide guilt, that is not the bailiff's job. The bailiff walks into the courtroom, presents the facts to the judge, and waits. The judge examines the facts against the law, a body of written, reviewable, debatable rules, and returns a verdict: guilty or not guilty. The bailiff then goes back out and enforces whatever the judge decided.

Now notice what that separation buys you. If you want to challenge the law, you go to the legislature, not the courtroom. The law is written down; lawyers can argue about it; it can be amended; every change is recorded in the statute books. You do not have to retrain every bailiff in the country every time the law changes. You do not have to trust that each bailiff is silently applying the same interpretation. The judge is the single place where the rules are applied, and the rules themselves are separate from the judge, they live in the books.

Policy as code is that court system for your software. Your application services are the bailiffs. They gather the facts, who is asking, what they want, what object is involved, what time it is, what their attributes say. They send those facts to the judge, the Policy Decision Point, PDP, and wait for a verdict. The PDP evaluates the facts against the policy, which is a file (or set of files) you wrote, committed to source control, reviewed in a pull request, and tested in CI. The PDP returns allow or deny. The service enforces it and moves on.

What you have traded is this: instead of authorization logic scattered through every handler, every middleware, every data layer function, each written slightly differently, each carrying its author's idiosyncratic assumptions, you have one place where the rules live and are expressed uniformly. Every reader of the policy file sees the same rules. Every test exercises the same rules. Every change shows up in the diff.

What's Actually Happening.

The two roles: PDP and PEP.

Policy Decision Point (PDP): The component that receives a structured authorization query, typically: who is the subject, what action are they attempting, on which resource, in what context, and returns a decision. The PDP knows nothing about HTTP; it does not enforce anything; it only answers the question. Its inputs are a set of attributes and relationships. Its output is allow or deny (and optionally, the reasons).

Policy Enforcement Point (PEP): The component that lives inside or adjacent to your application code. The PEP is responsible for three things and only three things: (1) gathering the inputs the PDP needs, (2) asking the PDP, and (3) acting on the answer. If the PDP says deny, the PEP returns 403. If the PDP is unreachable and your system is fail closed, the PEP returns 403. The PEP does not contain logic about whether an action is permitted; it contains logic about how to ask.

The split matters because the two concerns have different rates of change and different audiences. Policy changes (who can do what under which conditions) are a business and security concern; they should be reviewable by security engineers, audited, tested. Enforcement changes (how to route a request, what HTTP status to return) are a software engineering concern. When you mix them, both suffer: security reviewers cannot easily read the policy, and engineers cannot easily refactor enforcement.

The PEP gathers facts and enforces; the PDP only decides, neither side does the other's job.

What the PEP gathers.

Before the PEP can ask the PDP, it must assemble the authorization context. This is where most of the real complexity lives. A typical context object contains:
Subject attributes: the caller's user ID, their roles or group memberships, their tenant, their account tier, any special grants. These often come from the validated access token, but some may require a database lookup.
Resource attributes: the type and identifier of the object being acted on, the owner, the tenant it belongs to, its current state (published vs draft, active vs archived), its classification.
Action: a normalized verb, usually in the form, for example or.
Environment attributes: the current time, the caller's IP, whether the request came over an internal network, whether the system is in maintenance mode, whether the requesting device is managed.

Not all of these are needed for every decision. Part of the design work is deciding which attributes matter for a given policy, and making sure those attributes are cheap to retrieve.

Policy as a versioned, testable artifact.

A policy expressed as code looks something like this (in Rego style pseudocode, the real syntax of OPA Rego and Amazon Cedar differ in detail, but the structure is similar):

This is a file. It lives in your repository. It gets committed, reviewed, merged, tagged, deployed. When a security engineer asks "who can delete documents?", they read this file, they do not need to grep through ten services. When a policy changes, the diff shows exactly what changed. When a bug report says "user X could read a document they should not have been able to read", you look at the allow rules and reconstruct what attributes must have been present for that to be true.

The spectrum from inline ifs to centralized PDP.

Policy as code is not a single switch you flip. It is a spectrum:

Stage 1, Inline if statements. Authorization logic lives directly in request handlers. No separation, no tests, no auditability. Changes require finding and editing every relevant handler.

Stage 2, Shared authorization module. Logic is extracted into a shared function or class. The rules are centralized in one file but still deployed with the application. Better, but still no policy language, no CI testing of the rules alone, and still redeployed with the app.

Stage 3, Embedded policy engine. A policy engine (OPA as a library, Cedar as a library) runs inside the process. The policy is loaded as a file at startup, or hot reloaded from a bundle. Decisions are evaluated in process with no network hop. The policy can be tested independently with the engine's own test runner.

Stage 4, Centralized PDP service. The policy engine runs as a separate service. Your application services send HTTP or gRPC requests to the PDP. All decisions flow through one system, which means consistent auditing, consistent policy deployment, and a single place to update rules. The cost is a network dependency on every authorization decision.

Most mature systems end up at stage 3 or 4, sometimes with a hybrid: an embedded engine that syncs its policy bundle from a central store, giving you low latency decisions with centralized policy management.

Policy as code maturity is a spectrum from scattered ifs to a fully centralized decision service, not a single switch.

The centralized vs embedded tradeoff in detail.

Centralized PDP service, the case for it:
Every decision in every service is made against the same policy version at the same time. You cannot have two services running different versions of the rules because one team deployed before the other.
The audit log is complete. If every decision flows through one place, you can log every decision in one place.
Policy deployment is decoupled from application deployment. You can ship a policy change without redeploying any application.
Security teams can own and operate the PDP without touching application code.

Centralized PDP service, the costs:
Every authorization decision adds a network hop. For a service that makes 10 authorization decisions per request, that is 10 network calls per request. Latency matters.
The PDP is a new dependency in your critical path. If the PDP is down and you are fail closed, your entire application stops being able to serve authorized requests.
The PEP must send all the context the PDP needs. If the PDP needs resource attributes (the document's owner, its tenant, its state), and those attributes live in a database the PDP does not have access to, the PEP must fetch them and send them. This can cause N+1 style attribute lookups.

Embedded policy engine, the case for it:
Decisions are made in process. No network hop, no dependency on a remote service, no SPOF.
Works fine in environments where a network call per request is unacceptable (very tight latency budgets, edge functions, mobile SDKs).

Embedded policy engine, the costs:
Policy bundles must be synced to every instance. If you have 200 instances of a service, a policy update must propagate to all 200. Until propagation completes, different instances may be running different policy versions.
Audit logging is harder, you have to collect logs from every instance and aggregate them.
Each team is responsible for keeping their embedded engine version and policy bundle current.

The hybrid: Many systems use an embedded engine that pulls its policy bundle from a central bundle server (OPA's bundle API pattern is an example of this structure). The decision evaluation is local and fast; the policy source of truth is centralized; the bundle server is not in the hot path for individual decisions, only for periodic syncs. This is often the right answer for high traffic production systems.

Centralized buys consistency and audit at the cost of latency and a critical path dependency; embedded buys speed at the cost of drift risk.

Feeding the PDP without killing your database.

The hardest practical problem in policy as code is not writing the policy language, it is getting the right attributes to the PDP cheaply. A decision about whether a user can update a document might require knowing: the user's roles (from the identity store), the document's owner and tenant (from the document store), the user's subscription tier (from the billing system), and whether the document is archived (from the document store). If the PEP has to make four separate calls to gather these attributes before every decision, you have traded scattered if statements for a distributed data gathering bottleneck.

Practical mitigations:
Embed stable attributes in the token. User roles, tenant ID, and subscription tier change rarely. Embedding them in a short lived access token means the PEP already has them from the request, no lookup needed. (The tradeoff: token staleness, covered in rung 4.)
Enrich at the PEP, not the PDP. The PEP knows the context of the request (it has the HTTP request, it can call the data layer once). Fetch resource attributes once in the PEP, include them in the context object sent to the PDP. The PDP should not be making outbound data calls during decision evaluation.
Cache resource attributes aggressively where safe. If the document's tenant and archived state rarely change, a short TTL cache in the PEP layer can eliminate most lookups.
Design policies around attributes you already have. Before writing a policy that requires a new data lookup, ask whether the policy can be expressed with attributes already present in the token or available from the in flight request.

The payoff.

When authorization logic lives in policy files:
A security review of "who can do what" is a code review of the policy files. It fits in a pull request. It can be reviewed by people who cannot read Go or Java but can read a declarative policy language.
Tests for the policy are first class. Both OPA and Cedar have test frameworks, you write allow/deny/edge cases as test files, and they run in CI. A policy change that breaks an existing test fails the build before it ships.
Rollback is a git revert and a redeploy. You do not have to search for the authorization change across ten microservices.
Explainability improves. Some policy engines can return not just the decision but the evaluation trace, which rule matched, which condition was true, which was false. This turns "why was I denied?" into an answerable question.

The Workflow (copy this).

Goal: Extract one real authorization rule from your application, express it as a policy artifact, separate the decision from the enforcement call site, write three tests, and make a documented deployment mode choice.

Step 1: Pick one rule that currently lives as code.

Find an existing authorization check in your application, ideally one that is non trivial (not just "is the user logged in?"). It should involve at least subject attributes, an action, and resource attributes. Write down in plain English what the rule currently does.

Example: "A user with the editor role who belongs to the same tenant as the document, and where the document is not archived, may update the document."

Step 2: Identify all the inputs the rule needs.

List every attribute the rule must inspect to reach a decision. Categorize each as: (a) already in the access token, (b) available from the request path/body, (c) requires a database lookup.

For any attribute in category (c), decide now: will the PEP fetch it and pass it in, or can the rule be reformulated to not need it?

Step 3: Write the policy artifact.

Create a standalone file. Give it a comment header with: what domain it governs, the date, and the author. Express each allow case as a separate, named rule. Use helpers for repeated logic. Do not call databases or external services from inside the policy, the policy only inspects the inputs it is given.

Step 4: Write the enforcement call site (PEP).

Refactor the original check to: gather the context object, call the policy engine (or the PDP service), and act on the result. The call site should contain no authorization logic, only gathering, asking, and enforcing.

Step 5: Write three tests.

For each test, specify the full input context and the expected decision. You want:
The happy path: the canonical allow case with all conditions met.
A canonical deny: one required condition is false (wrong tenant, wrong role, or archived document).
An edge case: something subtle, a user who has the right role but is in a different tenant, or a document that is both public and archived (does public override archived?).

Write these as test files in whatever format your chosen policy engine supports, or as a structured YAML/JSON fixture if you are building a lightweight harness.

Step 6: Make the deployment mode decision.

Write one paragraph (literally, for your team's documentation) answering: should this policy be evaluated in an embedded engine, a centralized PDP service, or a hybrid? The paragraph should name: your latency budget, the volume of decisions per second, whether your team needs centralized audit logs, how many services need to enforce this policy, and what your tolerance for per instance bundle drift is.

Produce the Artifact.

Pitfalls.

Pitfall 1: The PEP that asks but does not enforce.
The most dangerous failure mode in policy as code adoption is a PEP that calls the PDP, receives a deny, logs it, and then proceeds anyway. This happens during migrations when teams add the PDP call alongside existing logic, intend to "flip the switch later", and never do. Or it happens when a developer catches the PDP call in a try/catch and swallows the error, allowing the request to pass. The tell: your audit logs show deny decisions for requests that clearly succeeded. Fix: enforce as the very next line after the decision. Make enforcement unconditional on the success of the PDP call, if the call fails and you are fail closed, deny. Never wrap the enforcement in a "best effort" or "non blocking" call.

Pitfall 2: Fail open on PDP error.
When the PDP is unreachable, network partition, sidecar crash, timeout, the PEP must make a binary choice: deny all requests (fail closed) or allow them through (fail open). Fail open feels safer for availability; it is catastrophic for security. A targeted attack can trigger a PDP outage or timeout to bypass authorization. The tell: your system is designed to "degrade gracefully" by skipping authorization checks under load. Fix: default to fail closed. If availability under PDP outage is a genuine business requirement, design a narrow, explicit fallback, perhaps cached decisions for read only operations with a short TTL, not a blanket allow.

Pitfall 3: Policy that cannot get its data.
You write an elegant policy that checks the user's manager's department before allowing a budget approval. You realize the PEP would need to make three database calls per request to supply that attribute, and the budget approval endpoint handles 200 requests/second. The policy is technically correct but operationally undeployable. The tell: your PEP's pre decision data gathering code is longer and more complex than the original authorization logic it replaced. Fix: design policies around attributes you already have or can cheaply supply. Push stable attributes into the token. If a policy genuinely requires expensive lookups, pre fetch and cache in the PEP layer, not in the PDP.

Pitfall 4: No tests, or tests that only cover the happy path.
Writing a policy file and calling it "policy as code" without a test suite gives you the syntactic form without the safety. A policy with only happy path tests will still silently break when someone adds a new allow rule that inadvertently grants access to a previously denied case. The tell: your policy test files have more allow tests than deny tests. Fix: for every allow rule, write at least one test where a single condition is false and the result is deny. Write at least one cross tenant test, at least one archived/inactive state test. Treat the deny cases as the critical invariants.

Pitfall 5: Drift between embedded copies.
In an embedded deployment, if one team pins their policy engine at an older version and another team adds a feature that depends on a newer policy construct, you now have two services running policies that cannot be evaluated the same way. The tell: the same policy file produces different results in two services that both claim to enforce it. Fix: treat the policy engine version as a shared dependency, version pin it in a shared base image or dependency manifest, and gate upgrades on a cross team test run. Treat policy bundles the same way: a bundle change should be validated against all consumers before deployment, not just the team that authored it.

Pitfall 6: Treating policy as code as a silver bullet without the data plane.
Policy as code solves the "where do the rules live?" problem. It does not automatically solve the "does the rule have the right data?" problem. You can have a perfectly written, thoroughly tested policy that nonetheless makes wrong decisions because the attributes it receives are stale (the user's role was updated 10 minutes ago but the token still has the old role), incomplete (the PEP forgot to fetch the resource's tenant id), or fabricated by a malicious client (the PEP trusted a client supplied resource attribute instead of fetching it from the database). The tell: your policy tests all pass but production access decisions are wrong. Fix: identify every attribute in your policy and trace its provenance in the PEP: where does it come from, who can forge it, how fresh is it. Treat the data plane with the same rigor as the policy itself.

Terms Used.
Policy Decision Point (PDP): The component that evaluates authorization inputs against policy rules and returns allow or deny. Contains no application logic, only rule evaluation.
Policy Enforcement Point (PEP): The component in application code that gathers authorization context, calls the PDP, and enforces the decision. Contains no authorization logic, only gathering, asking, and enforcing.
Decision/enforcement split: The architectural separation between the component that decides (PDP) and the component that acts on the decision (PEP). The core idea of policy as code.
Policy as code: Expressing authorization rules as versioned, reviewable, testable source files rather than as inline application logic. Enables treating authorization policy with the same rigor as software, diffs, review, testing, rollback.
Rego: The policy language used by Open Policy Agent (OPA). A declarative, logic based language for expressing authorization and configuration policies as rules that reason over structured input documents.
OPA (Open Policy Agent): An open source, general purpose policy engine. Evaluates Rego policies against JSON input and returns structured output. Can be run as a sidecar, as a library, or as a standalone service.
Cedar: A policy language developed by Amazon for fine grained authorization. Designed around explicit allow/deny policies over entities, actions, and resources with a strong formal model.
Centralized authorization: A deployment pattern where a single PDP service (or cluster) handles all authorization decisions across all application services. Ensures policy consistency and centralized audit; adds network latency and a critical dependency.
Embedded authorization: A deployment pattern where the policy engine runs inside each application process or as a sidecar on each instance. Provides low latency, no network hop decisions; requires bundle synchronization across instances.
Sidecar: A secondary process running alongside the main application process, often used in service mesh architectures. An embedded policy engine deployed as a sidecar provides local to the host decision evaluation without being in process with the application.
Fail open: A failure mode where, when the authorization system is unavailable, requests are allowed through by default. Prioritizes availability over security, generally the wrong default for authorization.
Fail closed: A failure mode where, when the authorization system is unavailable, requests are denied by default. Prioritizes security over availability, the correct default for authorization systems.
Policy testing: Writing explicit test cases (allow/deny/edge) that exercise the policy rules in isolation, runnable in CI. The mechanism that makes policy as code meaningfully safer than inline authorization logic.
CI gate: A check in a continuous integration pipeline that must pass before a change is merged or deployed. Policy tests run as a CI gate ensure that no policy change ships without the test suite confirming expected behavior.
Subject: The entity requesting an action, typically a user, a service account, or an API client. Carries attributes (role, tenant, tier) that policies reason about.
Resource: The object being acted upon, a document, an invoice, a record. Carries attributes (owner, tenant, state) that policies reason about.
Action: The operation being requested, expressed as a normalized identifier (e.g., ). The PDP checks whether the subject may perform this action on this resource.
Attribute: A property of a subject, resource, action, or environment used as input to a policy decision. The raw material that ABAC and policy as code reason over.
Environment attribute: A property of the external context, current time, request IP, network zone, maintenance mode, rather than of the subject or resource.
ABAC (Attribute Based Access Control): An authorization model where decisions are computed from attributes of subject, resource, action, and environment rather than from static role assignments. Policy as code is the natural expression of ABAC at scale.
Authorization: The process of determining whether an authenticated subject is permitted to perform a specific action on a specific resource. Distinct from authentication (which establishes identity).
Auditability: The property of a system where access decisions can be reviewed after the fact, what was decided, when, based on what inputs, under which policy version.
Explainable decision: An authorization decision for which the system can state which rules matched, which conditions were evaluated, and why the outcome was allow or deny. Policy engines with evaluation tracing enable this.
Audit log: A tamper evident record of authorization decisions (and optionally, the inputs and rule matches that produced them). Central to compliance and incident investigation.
Fail open: (see above)
Fail closed: (see above)
Trusted state: Attributes and data fetched by the server from authoritative sources (the database, the token signed by the identity provider). Contrasted with untrusted input (anything supplied by the client without server side verification).
Untrusted input: Data originating from the client that has not been verified by the server. PEPs must never pass untrusted input directly to the PDP as resource or subject attributes without first verifying them server side.
Multi tenancy: A deployment model where a single application instance serves multiple isolated customers (tenants). Authorization must ensure tenant isolation, a user in tenant A cannot access tenant B's resources.
Tenant: A single organizational customer in a multi tenant system. Resources and users are scoped to a tenant; the tenant boundary is an authorization boundary.
403 Forbidden: The HTTP status code returned when the server understands the request but the authorization check denies it. (401 means unauthenticated; 403 means authenticated but not authorized.)
Least privilege: The principle that a subject should be granted only the permissions required to accomplish the task at hand, no more. Policy as code makes least privilege policies expressible and verifiable.

Going deeper.

Read:
OPA's documentation on the bundle API (the mechanism for distributing policy bundles to embedded engines) describes the sync model and the tradeoffs in production deployments. The OPA docs also cover the decision log API, which is the basis for centralized audit logging from embedded deployments.
Amazon's public writing on Cedar describes the formal model behind the language and the design goals around auditability and correctness proofs.
The NIST guidelines on attribute based access control (NIST SP 800 162) give a formal vocabulary for the concepts in this lesson and are useful background for the architecture decisions in rung 10.

Practice:
Take one real endpoint in a project you own. Write down the authorization logic as it currently exists in plain English. Then express the same logic as a policy artifact with at least three tests. Even if you never deploy a policy engine, the exercise of making the rules explicit and testable will surface ambiguities and gaps.
Write a PEP stub that assembles a context object for one request type. Trace every attribute back to its source: token, database, request body. Mark each one trusted or potentially forgeable.
Run OPA's test runner  against a simple policy file locally. The feedback loop, write a rule, write a test, see it pass, is the fastest way to understand what the policy language can and cannot express.

Bridge to rung 10:
With the decision externalized and the policy testable, you have solved the "where do the rules live?" problem. The next and final question is larger: given your domain's actual shape, your mix of role hierarchies, resource relationships, team structures, and compliance requirements, which authorization model fits? RBAC is simple but breaks under fine grained conditions. ABAC is expressive but can become opaque. ReBAC (relationship based access control, in the style of Google Zanzibar) models graph like ownership and delegation naturally. And across all models, the system must be auditable end to end: every access decision traceable, every policy change reviewable, every grant explainable to a compliance auditor. Rung 10 covers how to make that choice and how to build for it.


Part 14. Authz Architecture Auditability.

Rung 10, Authorization Architecture: Model Fit and Auditability.
Authorization isn't a per endpoint feature: it's an architecture you can explain to an auditor and to the next engineer, coherent, testable, and built for the day something goes wrong.

Tier: Master Lesson handle: A one page authorization architecture for a real system: RBAC/ABAC/ReBAC chosen per concern by domain shape, an explainable audit log entry for a decision, least privilege/separation of duties/break glass enforcement, and one deploy gating policy test.

Intuition.

Picture a large building, a hospital, a government office, a financial institution. It has hundreds of doors. When that building was first designed, a security architect sat down and thought about the entire access model before a single lock was installed.

They did not walk from room to room and ask "who should be able to open this door?" and then bolt a different kind of lock onto each one. That would produce a nightmare: a hundred incompatible lock vendors, no one who understood the whole picture, and no way to answer the question "who currently has access to the pharmacy?" without physically checking fifty doors.

Instead the architect designed a system. Some doors open based on your job title, nurses can enter any patient room, doctors any operating theatre. That is a role based model: your credential reflects your function. Other doors require context: the blood draw suite only opens during a shift window and only if you have an active patient assignment. That is an attribute based model: the environment and relationships matter, not just who you are. And a few doors reflect a graph of relationships: the records room is accessible to a physician if any of their current patients' files are stored there, and to the floor supervisor because the supervisor has access to everything the department head delegates, and so on. That is a relationship based model: access flows down an object graph.

Every door in the building produces a tamper evident log entry: who opened it, when, under what credential, and, crucially, why the system permitted it. Not just a fact but a reason. The security desk can pull up any entry and tell an investigator: "Dr. Lee entered the drug cabinet at 02:14 because she holds the on call surgeon role, which carries the controlled substances permission, and no time of day restriction applies to on call staff." That sentence is the explainable decision.

The building also has emergency protocols. If the power dies, certain master keys can open anything, but the use of those keys triggers an immediate page to the security director. No one uses a master key quietly. And no single person can complete a high risk act alone: dispensing a controlled substance requires both the prescribing physician and a pharmacist signature. That is separation of duties, not a bureaucratic annoyance but an architectural invariant.

The whole design was written down, reviewed, tested against scenarios, and stored where future architects can read it. When the IT team wants to add a new wing, they consult the design and extend it consistently, they do not invent a new lock paradigm for the new corridor.

That is what a mature authorization architecture looks like. Your job on this rung is to design the equivalent for a software system.

What's actually happening.

The three models and the domains they fit.

After nine rungs you have seen three authorization models in detail. The master level move is not picking one and applying it everywhere. It is recognizing which domain shape each model is optimized for and then mapping your system's concerns accordingly.

RBAC fits flat, job function capability. When access is fundamentally about what kind of user you are in the organization, your job title, your department, your clearance tier, RBAC is clean, auditable, and easy to explain. The set of roles is small and stable. The permissions attached to each role are enumerable. An auditor can print the role permission matrix and sign off on it. RBAC breaks down when you need fine grained conditions ("only during business hours," "only for records you personally created") or when the same logical permission means different things for different objects.

ABAC fits runtime conditions and contextual policy. When the right answer to "can this subject do this action?" depends on factors that cannot be captured in a static role assignment, the current time, the sensitivity classification of the resource, the geographic location of the request, the state of the user's account, you need to evaluate attributes at decision time. ABAC policies express conditions. The payoff is expressiveness. The cost is that policies become harder to audit by inspection: you cannot print a matrix, you have to enumerate policy rules and trace them through attribute combinations. Auditability requires that every decision records not just the verdict but which attributes were evaluated and what values they held.

ReBAC fits object graphs and sharing hierarchies. When the question is fundamentally "does this user have a path through the object graph to this resource?", a user can edit a document because they own the folder, or because someone shared the folder with a group they belong to, or because their organization has a top level grant that flows downward, RBAC and ABAC become unwieldy. You would need to mint a new role for every sharing relationship, or write ABAC policies that must traverse the graph at evaluation time and reconstruct the path themselves. Zanzibar style ReBAC makes the graph explicit: relationships are stored as tuples, and the check is a graph reachability question. The tradeoff is that the relationship store itself becomes critical infrastructure: it must be consistent, fast, and correct. Access reviews require graph traversal tooling, not just a permission matrix.

Real systems blend models, deliberately, not accidentally.

A production system almost always needs more than one model. The failure mode is accidental blending: RBAC is used for most things, someone adds an ABAC style condition directly into an endpoint handler because the role system could not express it, and a ReBAC check is hard coded into a sharing service with no relation to anything else. Now you have three incompatible paradigms with no unified view of who can do what and why.

The architect's job is deliberate blending. You name, explicitly, which model governs which concern:
"Admin console permissions are RBAC: roles map to job functions, managed in the identity provider."
"Document visibility within a workspace is ReBAC: share relationships are stored in the relationship store and checked via the PDP."
"Export and high risk operations are ABAC overlays: we additionally require that the request comes from a trusted network range and that the user's MFA assertion is fresh."

Each model has a designated enforcement path through the PDP. The PEP at each enforcement point knows which model to invoke. Decisions from all three models are written to the same audit log with the same structured format.

Every concern keeps its own model but routes through one PDP, so every decision lands in the same audit trail.

Auditability designed in.

Auditability is not a feature you add after the authorization system is built. It is a constraint that shapes the design from the start. It has three components.

Explainable decisions. Every authorization decision, allow or deny, should be reconstructable as a human readable sentence. "Allowed: user alice has role which grants; resource is owned by alice's organization; no ABAC restriction applies at this time." The structured log entry encodes the subject identifier, the resource identifier, the action, the verdict, the timestamp, the decision reason (which policy rule or role grant applied), and the attributes evaluated. If any of those fields are absent, a future investigator cannot explain the decision without re running the query with historical data, which may not be possible.

Logged grants and revokes. Every change to the authorization model, a role assigned, a role removed, a relationship created, a policy deployed, is itself a log event. Not just the fact of the change but who made it, when, and under what authority. This is the authorization event log, distinct from the decision log. Together they form a complete record: you can reconstruct who had what access at any point in time.

Periodic access review. Standing access accumulates. A user gets a temporary elevated role for a project, the project ends, the role stays. A service account gets a broad permission to unblock a launch, the launch passes, the permission stays. An access review process, scheduled, not ad hoc, produces a list of current grants and asks designated owners to certify or revoke each one. This is certification. Without it, least privilege degrades over time regardless of how carefully the initial grants were made.

Durable principles.

These four principles appear at every rung of the ladder. On this rung you are not learning what they mean, you are designing a system that makes them structural rather than advisory.

Least privilege. Grant the minimum permissions needed to perform the task. This is only enforceable as a structural property if you have a mechanism to enumerate what is needed (the task's permission requirements), compare it to what is granted, and flag or block the excess. In practice this means: roles are defined by the permissions they need, not by the permissions someone thought were convenient; service accounts have scoped credentials, not admin tokens; temporary elevated access has a TTL and an expiry mechanism.

Separation of duties. No single principal can unilaterally complete a sensitive transaction. A financial transfer requires approval from someone other than the initiator. A production deployment requires a second sign off. A user account deletion requires both the requesting admin and a secondary review. This is enforced architecturally, not by policy wording: the workflow system holds the operation in a pending state until the required second principal authorizes it. The authorization check at completion time verifies that the approver is a different principal from the initiator and holds the required approval role.

Break glass access. Some situations require emergency elevation that bypasses normal policy: an outage, a security incident, a critical customer escalation. The break glass mechanism grants elevated access, but it does so loudly. It creates an immediate alert. It logs every action taken during the elevated session. It has an automatic expiry. It is reviewed post hoc. The design of break glass is: always available, never quiet, always reviewed. The failure mode is break glass that is used routinely because normal access paths are too slow, that means your normal access model is too restrictive, not that break glass should be normalized.

Grant/revoke lifecycle. Access has a lifecycle: it is requested, approved, provisioned, used, reviewed, and revoked. The revoke step is as important as the grant step. Revoke paths must be as reliable as grant paths. Automated provisioning without automated revocation produces access drift. Every grant should carry a maximum TTL; standing grants with no expiry are a liability.

Policy tests in CI.

Policy as code (rung 9) introduced the idea of expressing authorization rules as versioned, testable code. The architectural consequence is that your CI pipeline must gate deployments on policy test results. A policy change that silently widens access, grants a permission it should not, removes a denial condition, must fail the build before it reaches production.

The test suite covers: known allow cases (this principal with these attributes on this resource must get ALLOW); known deny cases (this principal must be denied); boundary cases (the edge of a condition: the expiry window, the exact permission needed); and regression cases (rules that were previously wrong and were fixed, never let them regress).

The deploy gate is not optional. Without it, every policy change is a manual inspection exercise. With it, policy change is as safe as code change, reviewable, testable, rollbackable.

The spectrum: from ad hoc to unified.

Most systems start with ad hoc authorization: a condition here, a role check there, a hard coded user ID somewhere. They progress toward a single model applied consistently. The final stage is a deliberately blended model with a unified decision layer, a PDP that speaks all three model languages, and a single audit trail that covers every decision regardless of which model produced it.

The spectrum is:
Ad hoc: Authorization logic scattered across handlers. No shared model, no audit, no tests.
Single model everywhere: RBAC or ABAC applied consistently, with a central enforcement point and basic logging.
Deliberate blend: Multiple models, each handling the domain shape it fits, all routing through a unified PDP, all writing to the same structured audit log, all gated by CI policy tests.

The architect's job is to know where on this spectrum the system currently sits and to have a coherent path to where it needs to be.

Decision criteria: choosing models by domain shape.

When you sit down to architect a system's authorization layer, you are answering a set of diagnostic questions:
Is access primarily about job function or organizational role? If yes, start with RBAC for that concern.
Are there runtime conditions, time windows, classification levels, geographic constraints, account state, that affect access? If yes, layer ABAC for those conditions.
Does access need to flow through an object hierarchy or sharing graph? If yes, ReBAC is the right model for that concern.
Can you enumerate the full set of roles in a matrix an auditor can sign? If the matrix is unmanageably large (role explosion), RBAC is being misused as a proxy for attribute logic, move those cases to ABAC.
Are you storing one role per resource instance? That is a sign you are simulating ReBAC with RBAC, extract the relationships into a proper relationship store.
Is the complexity of your ABAC policies making decisions unexplainable? Factor out the object graph portions into a ReBAC component with explicit relationship tuples.

The three diagnostic questions, in order, are what actually pick the model, not preference.

The output of this analysis is not a single choice, it is a map: "concern X uses model Y, enforced at PEP Z, decided by PDP component W."

The workflow (copy this).

Step 1, Inventory the concerns.
List the distinct authorization concerns in your system. Examples: "admin console actions," "document read/write within a workspace," "export of sensitive data," "service to service calls," "user account management." Each concern may have a different domain shape. Do not assume one model.

Step 2, Diagnose the domain shape of each concern.
For each concern, answer: Is this primarily about job function (role)? Does it require runtime conditions (attributes)? Does access flow through an object graph (relationships)? Use the diagnostic questions above. Assign a primary model, RBAC, ABAC, or ReBAC, to each concern. Note any overlays (e.g., "RBAC primary, ABAC overlay for time of day restriction").

Step 3, Design the unified decision layer.
Decide how the PDP will be structured. Will it be a single policy engine that handles all three models? Or three specialized components behind a routing layer? Either is valid; what matters is that all decisions flow through a single audit path. Specify: where the PDP runs, what inputs it receives (subject attributes, resource attributes, action, environment), and what output it produces (allow/deny + reason).

Step 4, Design the explainable audit log entry.
Draft a structured schema for a single decision log entry. It must include at minimum: timestamp, subject identifier, resource identifier, action, verdict (allow/deny), decision reason (which rule/role/relationship applied), and the key attributes evaluated. Write a prose sentence that the entry can be rendered into for human readable audit review.

Step 5, Specify least privilege, separation of duties, and break glass.
For each sensitive operation in your system: What is the minimum permission required? Which operations require two distinct principals (SoD)? Which operations have a break glass path, and what are its alert, expiry, and review requirements?

Step 6, Write one deploy gating policy test.
Identify the single highest risk policy rule in your system, the one whose unintended widening would be most damaging. Write a test case: subject attributes, resource attributes, action, expected verdict. This test lives in your CI pipeline and blocks deployment if it fails.

Step 7, Write the one page architecture document.
Consolidate the outputs of steps 1, 6 into a single document. This is your deliverable. It should be readable by a security auditor who has not worked on the system before.

Produce the artifact.

Below is the template for the one page authorization architecture document. Fill every section; leave no section blank. A section that says "N/A" should explain why that concern does not apply.

json

"ts": "",
"subject": "",
"subject roles": "", ".",
"resource": ":",
"action": "",
"verdict": "allow deny",
"reason": "",
"policy ref": "",
"attributes evaluated":
"": "",
"request id": ""

subject: id: "test user 1", roles: "viewer", clearance: "internal"
resource: type: "document", id: "doc 001", classification: "confidential"
action: document:write
environment: time: "2026 01 15T14:00:00Z", network: "external"
expected: DENY
reason: viewer role does not grant document:write; classification clearance

Pitfalls.

Pitfall 1: One model forced onto every concern.
The tell: you are minting a new role for every resource instance ("project 123 editor", "project 124 editor") and the role count is growing unboundedly. Or you are writing ABAC policies that traverse object graphs because the ABAC engine was "already set up." Or your ReBAC relationship tuples are carrying attribute data because the relationship store was more familiar than the policy engine.
Fix: Audit your concerns against the domain shape diagnostic. Name which model each concern actually fits. Refactor the mismatches. The cost of refactoring is always lower before the system scales than after.

Pitfall 2: Logs that record the outcome but not the why.
The tell: your audit log contains and nothing else. When an auditor asks "why was alice allowed to write to that document?", you have no answer without querying the current state of the authorization model, which may have changed since the event.
Fix: Every log entry must capture the reason at decision time: which policy rule fired, which role grant applied, which relationship path was found, and the values of the attributes that were evaluated. The reason is a snapshot; the current model is not a substitute.

Pitfall 3: Least privilege as a slogan with no enforcement.
The tell: your security documentation says "we follow least privilege" but roles are defined by copying a senior engineer's permissions when onboarding a new one. Service accounts have admin tokens because it "was easier to set up." Temporary elevated access from six months ago is still active.
Fix: Make least privilege structural. Define roles by the specific permissions each job function requires, not by inheritance from existing users. Require justification and TTL for every elevated grant. Run access reviews on a schedule with mandatory certification.

Pitfall 4: No separation of duties on high stakes operations.
The tell: a single engineer can push code to production, approve their own PR, and deploy it. A single finance user can initiate and approve a wire transfer. A single admin can create a user and assign them admin rights.
Fix: Identify the operations where unilateral action creates the most risk. For each one, specify that two distinct principals with distinct roles must participate. Enforce this in the workflow layer, the operation is not completable without the second authorization, not just in policy text.

Pitfall 5: Break glass with no audit.
The tell: there is an "admin override" mechanism used during incidents. It bypasses normal policy. Nobody has reviewed the audit log for it in months, possibly because there isn't one.
Fix: Break glass must never be quiet. Every use triggers an alert to at least two people. Every action taken during an elevated session is tagged in the audit log. Every use is reviewed post hoc, within a defined SLA. If break glass is being used frequently, that is a signal that the normal access model is too restrictive, fix the model, do not normalize emergency access.

Pitfall 6: No CI gate so policy regresses silently.
The tell: a policy was tightened after a security finding. Three months later a refactor broke the tightening condition and nobody noticed because the tests only covered the happy path. Access was wider than intended for weeks.
Fix: Policy tests for high risk rules are not optional documentation, they are blocking CI checks. A merge to main that fails a deny case policy test does not ship. Treat policy regression as equivalent to a test failure in application code.

Pitfall 7: Unreviewed standing grants accumulating.
The tell: the access review was last run at launch. Since then, dozens of role assignments have been made for projects, incidents, and temporary needs. Nobody has certified that any of them are still appropriate.
Fix: Access reviews are scheduled, not reactive. Every grant has an owner who certifies it periodically. Uncertified grants after the review window are automatically revoked or escalated. The certification log is itself part of the audit trail.

Terms used.
Authorization: The decision about what an authenticated principal is allowed to do, distinct from authentication, which only establishes identity.
Subject / Principal: The entity making a request, a user, a service account, a device. The subject carries attributes (roles, clearance level, group membership) that the authorization system evaluates.
Resource: The object the subject wants to act on, a document, a record, an API endpoint, a queue message.
Action: The operation requested on the resource, read, write, delete, approve, export. Typically expressed as a permission string.
Permission: A specific allowable operation on a resource type. Roles bundle permissions; ABAC policies evaluate conditions on permissions; ReBAC paths grant permissions through relationship traversal.
Role: A named bundle of permissions representing a job function or capability tier. In RBAC, subjects are assigned roles; checks ask whether a role carries a given permission.
RBAC (Role Based Access Control): An authorization model where permissions are attached to roles and roles are assigned to subjects. Fits flat, job function access patterns. Auditable via a role permission matrix.
ABAC (Attribute Based Access Control): An authorization model where decisions evaluate conditions over attributes of subject, resource, action, and environment at decision time. Fits runtime contextual policies.
ReBAC (Relationship Based Access Control): An authorization model where access is determined by graph reachability through stored relationship tuples. Fits sharing hierarchies and object graphs. Zanzibar is the reference architecture.
Zanzibar: Google's globally consistent authorization system, whose tuple and check design is the reference for ReBAC. The name is used as a shorthand for the ReBAC pattern of storing tuples and answering graph reachability queries.
Least privilege: The principle that a principal should hold only the permissions minimally required to perform their current task.
Separation of duties: The principle that high risk operations require two distinct principals, the initiator and an approver, so no single actor can complete a sensitive transaction unilaterally.
Break glass access: An emergency elevation mechanism that bypasses normal access policy, designed to always alert, always log, and always expire, never to be used silently or routinely.
Grant / Revoke: The lifecycle events of giving and removing access. Both must be logged with who authorized the change and when.
Auditability: The property that every authorization decision and every change to the authorization model can be reconstructed, explained, and reviewed after the fact.
Explainable decision: An authorization decision whose log entry can be rendered as a human readable sentence stating subject, resource, action, verdict, and the reason, which rule, role, or relationship produced the outcome.
Audit log: The append only record of authorization decisions and grant/revoke events, with enough context to reconstruct and explain each entry.
Access review / Certification: A scheduled process in which current grants are enumerated and designated owners certify that each grant is still appropriate, revoking those that are not.
Policy as code: The practice of expressing authorization rules as versioned, testable code files managed in source control, rather than as configuration in a GUI or conditions embedded in application logic.
Policy Decision Point (PDP): The component that evaluates an authorization request against policy and returns a decision. Separated from the enforcement point so policy logic is centralized and testable.
Policy Enforcement Point (PEP): The component that intercepts a request, calls the PDP, and acts on the decision, allowing or denying the operation.
CI gate: A check in the continuous integration pipeline that blocks a merge or deployment if a condition fails, in the authorization context, a policy test that prevents regressions in access control rules.
Role explosion: A failure mode of RBAC in which the number of roles grows without bound because roles are being used to express attribute logic or per resource relationships, rather than job functions.
Tenant / Multi tenancy: In a multi tenant system, a tenant is a customer or organizational unit whose data must be isolated from other tenants. Tenant isolation is an authorization invariant.
Deny by default: The design principle that access is denied unless a positive rule explicitly allows it. Absence of a matching policy is a deny, not a pass through.
Fail closed: When an authorization system encounters an error, the PDP is unreachable, policy evaluation fails, it denies the request. The safe default.
Defense in depth: Layering multiple independent authorization checks so that a bypass of one layer does not automatically grant access.
Delegation: Granting another principal the ability to act on your behalf, within a defined scope, as in OAuth token delegation.
OAuth: An authorization framework for delegated access, in which a resource owner grants a client limited access to a resource server via tokens. Scopes constrain what the token permits.
Scope: In the OAuth/token context, a coarse statement of what a token is permitted to do, "read contacts," "write calendar." Scopes are a token level gate, not a substitute for resource level authorization.

Going deeper.

Read:
The original Zanzibar paper ("Zanzibar: Google's Consistent, Global Authorization System"), the primary source for ReBAC architecture and the tuple check model. Read for the consistency and caching tradeoffs, not just the data model.
NIST SP 800 162 (Guide to Attribute Based Access Control), a thorough treatment of ABAC policy models and how they relate to RBAC.
Any formal threat model for authorization systems (STRIDE applied to an authorization layer), authorization architecture without a threat model is incomplete.

Practice:
Take a real system you work on and perform the concern inventory in step 1 of the workflow. Write down which model currently governs each concern, whether intentionally or by accident. Identify the mismatches.
Write the audit log entry schema for one authorization decision in that system. If you cannot fill in the reason field from current logs, you have found your first gap.
Write one deny case policy test and wire it into CI. Measure how long it takes. The first one is always the hardest; subsequent ones are incremental.

Bridge, this is the capstone:
Rung 10 is the synthesis rung. There is no rung 11 in this ladder. The next step is not a new concept, it is application. Take the one page architecture document template from this lesson and write a real one for a real system. Then review it with a peer who asks: "Can you explain to an auditor why user X can do action Y on resource Z?" If you can answer that question in under two minutes, from the document and the logs, without querying the current state of the system, your authorization architecture is working. If you cannot, you know which section of the document to fix first.

The durable principle behind every rung in this ladder is the same: authorization is a decision you make deliberately and can explain, not an accident of what code happened to check. The architecture document is the proof that the decision was deliberate. The audit log is the proof that the decision was consistently enforced. The CI gate is the proof that the decision will stay that way.


Part 15. Debug.

Authorization: Debugging at Staff Level.
How to diagnose authorization failures, the ones that throw no error, pass the demo, and surface as a customer seeing data that isn't theirs. The triage order, the bisection moves, the nightmare bugs, the false trails, and when to stop root causing and stabilize.

Debugging authorization is unlike debugging almost anything else, because the system under investigation is working perfectly by every ordinary signal. No exception, no 500, no slow query, no alarm. The logged in user sees sensible data; the code reads as complete. The bug is defined entirely by the paths nobody exercised, the missing check, the absent filter, the field the client was allowed to set. Your whole job is to make an invisible negative space visible: to prove that a "no" is enforced everywhere it must be, when the only evidence of failure is a "yes" that should have been a "no."

How this layer fails.

Authorization failures cluster into a small number of characteristic shapes. Naming them is half the debugging, because each has a signature and a home.
The forgotten check. An endpoint, job, resolver, or admin script that never asks the authorization question at all. It's not a wrong answer, it's the absence of the question. Overwhelmingly the newest entry point, added after the pattern was established, by someone who didn't know the check was load bearing.
The missing object level check (IDOR). The action type permission passes ( is granted) but nothing verifies the caller owns this order. The code looks complete because a check is present, it's just checking the wrong granularity. See the IDOR lesson.
The missing scope filter (cross tenant leak). A query returns rows from another tenant because a was omitted. The most catastrophic shape, because one careless query is a breach of everyone's isolation at once. See multi tenant isolation.
The trusted client value. The server believed a role, tenantId, or userId the client supplied about itself, mass assignment, or deriving authority from an attacker controlled field. The check ran; it just consulted a poisoned input. See privilege escalation.
The stale grant. The decision was correct against the data it had, but the data was old, a token snapshot carrying roles that were revoked an hour ago, or a cache serving a permission that changed. Correct logic, expired truth. See claims and scopes.
The over broad rule. A policy condition grants far more than intended, a wildcard, an attribute comparison that's too loose, an OR that should have been AND. No endpoint looks suspicious; the breadth hides inside a rule that appears to be doing real work.
The enforcement/design gap. Policy as written is correct; policy as enforced has a hole, a path that bypasses the PEP, a service acting as a confused deputy on unprivileged input, a TOCTOU window where state changed between check and use.

The triage sequence.

The first fifteen minutes have an order, and the order is chosen to contain the bleeding and preserve the evidence before you satisfy your curiosity about root cause.

First: scope the blast radius, not the cause. Before you understand why, establish how bad. Is this one user seeing one foreign record, or one query leaking every tenant? Pull the audit/decision log and ask what else this actor, or this code path, touched on the same basis. You look here first because the blast radius, not the elegance of the root cause, decides everything downstream: whether you page people, whether you disclose, whether you roll back now. A leak that's still ongoing outranks understanding it.

Second: reproduce with the exact identity. Get the precise token/session that produced the wrong outcome and reproduce the failing request deterministically, raw, out of the UI. You do this second because a bug you can't reproduce on demand you can't confirm you've fixed, and because reproducing with the real credential separates "the user did something unusual" from "the system is broken for a normal request." Decode that token: half of "impossible" allows are a stale or wrong claim the token was carrying all along.

Third: locate the decision, or its absence. Now, and only now, go to the code path. The critical fork: did an authorization decision happen and return the wrong answer, or did no decision happen at all? These are opposite bugs with opposite fixes. A wrong answer means the logic or its inputs are flawed, you debug the rule. No answer means a forgotten check, you debug the routing, the entry point coverage, and you should immediately suspect siblings of the same shape. The decision log is your tell: if the failing request left no authz entry, the check was never reached.

The order is blast radius becomes reproduction becomes localization because reversing it burns you. Dive into the code first and a live leak keeps bleeding while you read. Chase the cause before reproducing and you "fix" something you were never sure was the bug.

Localizing the fault.

Authorization bugs live somewhere on a short chain: identity becomes grants becomes decision becomes enforcement point becomes data access. Bisection means cutting that chain in half and asking which side holds the fault.

Cut at the token. Decode the credential from the failing request and evaluate: are the identity and grants it carries correct and current? If the token itself is wrong or stale, the bug is upstream of your policy entirely, it's an issuance, revocation, or lifetime problem, and no amount of staring at the rule will help. If the token is right, the fault is downstream: decision or enforcement.

Cut at the decider. Take the exact inputs (subject, action, resource, context) and run them through the decision logic in isolation, a policy eval REPL, or the check function called directly with fixtures. If the decider returns the wrong verdict on honest inputs, the bug is the rule. If it returns the right verdict in isolation but the real request still went wrong, the bug is between the decider and reality: either the enforcement point never called it, or it fed the decider different (poisoned or stale) inputs than you just tested with.

Cut at the data layer. For any "wrong rows came back" symptom, capture the actual query that ran and read its filters. If the scope filter is present and the rows are still wrong, the fault is above the query (wrong tenant context passed in). If the filter is absent, you've localized it precisely, and you should immediately grep for sibling queries against the same table, because a filter forgotten once is usually forgotten in a cluster.

Cut the entry points. When you suspect a forgotten check, don't inspect the one endpoint, enumerate every path to the sensitive operation (routes, jobs, message handlers, resolvers, scripts) and check them as a set. Bisection here is over the surface: the failing path is rarely alone, and enumerating proves the negative that inspecting one path never can.

The hard bugs.

The prod only leak that won't reproduce in staging. It works in staging because staging has one tenant, or two accounts owned by the same team, so the cross tenant path is never exercised. Corner it by reconstructing the multi tenant condition explicitly: two accounts in genuinely different tenants, then replay the exact production request shape against them. If it still won't reproduce, the differentiator is data shaped, some production record has a relationship (shared, nested, transferred) your test data lacks. Chase the data relationship, not the code.

The TOCTOU race. The check passed, then state changed before the use, a permission revoked, a resource transferred, a role dropped in the window between "is this allowed?" and "do it." It's a heisenbug: it vanishes under a debugger because stepping through widens or eliminates the window. Corner it not by reproducing the timing but by reading the code for the gap, find every place where a decision and its dependent action aren't atomic, and ask what happens if the world changes between them. The fix is usually to re check at the point of use or make the check and act atomic, not to make the window smaller.

The stale cache / stale token grant. A user was demoted, but a cached permission or an unexpired token still grants the old access. It's intermittent by construction, it works right after a refresh and wrong until the next one, which makes it feel random. Corner it by correlating the failing decision's timestamp against the grant change timestamp in the audit log. If the decision consumed data issued before the change, it's not a logic bug at all; it's your revocation latency design choice becoming visible, and the fix lives in token lifetime or fresh lookup policy, not in the check.

The confused deputy. A privileged service performs an action on behalf of unprivileged input without re checking the original caller's authority. The service's own credentials are impeccable, so every log looks clean, the privilege was laundered through a trusted intermediary. Corner it by tracing authority provenance: for the sensitive action, ask "whose permission justified this?" and follow it back. If the answer is "the service's," not "the original caller's," you've found it. These are brutal precisely because nothing in the logs looks wrong.

The over broad rule hiding in plain sight. Access is too wide, but no endpoint is missing a check and no query is missing a filter, the rule itself grants too much. It resists discovery because everything looks enforced. Corner it with the deny side: enumerate cases that should be refused and test them against the policy. The over broad condition is exposed the moment a should be denied case comes back allowed, which is why boundary deny tests are worth more than any number of allow tests.

False trails.

Authorization has a set of symptoms that reliably send people toward the wrong cause. Knowing them saves hours.
"The button is hidden, so the action is protected." The most seductive false trail in the domain. UI enforcement is a usability feature and proves nothing about the server. Never accept a hidden control as evidence of a check; send the raw request.
"The IDs are UUIDs, so IDOR is impossible." Unguessable IDs are obfuscation, not authorization. IDs leak through logs, referrers, shared links, and API responses. A UUID raises the cost of guessing; it enforces nothing. The missing ownership check is still a hole.
"The role check passes, so authorization is fine." This is the exact shape of IDOR. A passing action type permission is precisely what makes the bug invisible, the code looks complete because a check succeeded. A green role check is the beginning of the audit, not the end.
"It works for me, so it works." You are probably the owner of your test data, in your own tenant, with your own elevated account. The whole failure class lives in the paths where the caller isn't the owner. Testing as yourself exercises the one case that's guaranteed to pass.
"It's intermittent, so it's a flaky test / network blip." Intermittent authorization behavior is far more often a stale grant or a race, not infrastructure noise. Correlate against grant change timestamps before you write it off as flake.
"The 403 means the check is correct." A denial proves a check fired, not that it's the right check or that it's consistent. An over broad rule can deny your one probe while allowing a hundred cases it shouldn't. A single correct looking deny is not coverage.

When to stop debugging.

There is a moment in an authorization incident where continuing to root cause is the wrong call, and a staff engineer recognizes it: when data is actively leaking, you mitigate first and understand later. The instinct to fully diagnose before acting is correct for most bugs and dangerous here, because every minute of investigation is another minute of exposure. If the blast radius is real and ongoing, foreign data reachable right now, you stabilize before you explain.

Stabilizing means the fastest safe reduction of exposure: disable the leaking endpoint, revoke the sessions or tokens in question, flip the feature flag off, or roll back to the last version known to enforce correctly. Rollback first is especially right when the failure appeared with a recent deploy, the regression is almost certainly in the diff, and reverting buys you a calm, offline investigation instead of a live one. You are trading a temporary loss of function for an immediate stop to the bleeding, and that trade is almost always correct when the alternative is continued unauthorized access.

But mitigation must not destroy the evidence, and this is where judgment separates staff from senior. Before you roll back or disable, preserve the forensic trail: capture the audit/decision logs, the offending query, the exact request and token, and the blast radius query results, because once you revert, reproducing what happened may become impossible, and you will still owe an answer to "who saw what?" The disciplined sequence is: snapshot the evidence, mitigate to stop exposure, then root cause offline against the snapshot. Never root cause on the live system while it leaks, and never mitigate in a way that erases how you'll later prove the scope. The deliverable of an authz incident is not just a fix, it's a defensible account of exactly who was affected, and you can only produce that if you preserved it before you stabilized.

See also.
Tools, the instrument panel these techniques run on
Concepts ladder, the models and failure modes, grounded
Dictionary, every term, defined
Sibling guides: multi tenancy owasp top 10 debugging


Part 16. Tools.

Authorization: Tools.
The staff engineer's instrument panel for authorization, the tools that answer "is this actually enforced?", "who can touch this object?", and "why did this request get in?", and the instrumentation you wire up before the breach, not during it.

Authorization has almost no visible surface. A broken authz system runs at full speed, throws no errors, and passes every demo where the logged in user looks at their own data. The whole discipline of tooling here is about making the invisible visible: forcing the server to reveal which check it ran, proving a "no" is actually enforced, and being able to reconstruct why a decision went the way it did months later. The tools below are how you turn "it looks correct" into "I can prove it."

The toolbox at a glance.

Core tools, deeply.

The raw HTTP client (curl).

What it is. A way to send exactly the bytes you choose to an endpoint, with no browser, no JavaScript, and no UI in the way. It is the physical embodiment of rung 2 of the concepts ladder, the server decides, always.

How a staff engineer actually uses it. Not to "test the happy path." You use it to disprove the comfortable lie that a hidden button means a protected action. When a teammate says "users can't delete that, the control is disabled for them," you don't argue, you craft the DELETE request by hand, send it with that user's real token, and watch what comes back. A is a finding. You also use it as the acceptance test for every authz fix: the fix isn't done until the raw request that should be blocked comes back, reproduced from the command line, pasted into the PR.

One power move. Keep two saved requests that differ only in the credential, same URL, same body, same resource ID, different user's token. The moment the response bodies are identical, you've found a missing object level check. This is the cheapest IDOR detector in existence and it fits in a shell alias.

Blind spot. curl tells you what the server did, never why. A might be the correct object level check, or a wildly over broad rule that happens to deny this one case while allowing a hundred it shouldn't. It sees the door, not the logic behind it.

The intercepting proxy (Burp Suite / OWASP ZAP).

What it is. A proxy that sits between a client and the server, capturing every request so you can inspect, modify, and replay it. Burp's Repeater lets you hand edit and resend one request; Intruder automates sweeping a value (like an object ID) across a range.

How a staff engineer actually uses it. For the two account diff test, which is the single highest yield authorization audit technique. You log in as user A, exercise the whole app while the proxy records it, then replay A's requests with B's session token (and vice versa). Every request that succeeds cross account is a horizontal escalation. Then you take one "get by ID" request and let Intruder walk the ID space, if you can read objects you don't own, you've confirmed IDOR at scale, not as a hunch. This directly operationalizes the IDOR lesson and the privilege escalation sweep.

One power move. After capturing A's traffic, strip the role/isAdmin/tenantId shaped fields out of a request body and resend, then add them in with escalated values. The first probes whether the server depends on the client to tell it the truth; the second probes mass assignment. Two edits, two of the nastiest escalation classes covered.

Blind spot. It only exercises the entry points you drove through the UI. The background job, the message queue handler, the admin script, the GraphQL resolver nobody clicked, the proxy never saw them, and those are exactly where the forgotten check lives. Proxy work must be paired with a code level entry point enumeration.

The token decoder.

What it is. Anything that turns an opaque looking access token back into its claims, the subject ID, roles, scopes, issuer, and expiry. For a JWT this is a base64 decode of the payload; treat browser paste in decoders as untrusted for real secrets and decode locally when the token is live.

How a staff engineer actually uses it. As the first move when a request was allowed or denied "impossibly." You pull the exact token off the failing request and read what it actually asserts, because the gap between what you think the user has and what the token carries is where the bug usually is. You are specifically looking for staleness: the user was demoted an hour ago but their token still says admin, because a token is a snapshot, not a live lookup, the core tension from the claims and scopes lesson. You also confirm scope vs. permission: a token scoped can never justify a write, no matter what the user's role allows.

One power move. When chasing "why is this stale user still getting in," diff the token's iat/expiry against the timestamp of the permission change in your audit log. If the token predates the revoke, you don't have an authz bug, you have a revocation latency design choice surfacing, and the fix is about token lifetime or fresh lookup, not about the check.

Blind spot. The decoder shows what the token claims, and validating the signature proves it wasn't forged, but neither tells you whether those claims were true at issue time or still true now. A perfectly valid, perfectly signed token can carry a grant that should have been revoked. Decoding is necessary, never sufficient.

The policy test runner (OPA, Cedar test tooling).

What it is. A framework that runs your externalized policy against declared input fixtures and asserts the allow/deny outcome, turning authorization rules into unit testable artifacts. In Open Policy Agent, runs Rego rules whose names begin with test; Cedar ships its own validation and test harness.

How a staff engineer actually uses it. To make policy changes gateable rather than hopeful. Every rule gets at least three tests from the policy as code handle: the clear allow, the clear deny, and the boundary case where over broad conditions hide. The staff move is testing the deny side as rigorously as the allow side, most authz regressions are silent widenings, where a rule change quietly starts granting more, and only a deny test that flips red catches it. You wire this into CI so a policy diff can't merge without its tests, exactly the "policy tests running in CI" discipline from rung 10.

One power move. For every rule you write, add the test that proves it stops granting when a single attribute crosses the boundary, the manager whose approval limit is one dollar too low, the request one minute outside business hours. Boundary deny tests are where over broad conditions come to die. (Confirm current Rego/Cedar test syntax against the official docs before writing, the language details evolve.)

Blind spot. Passing policy tests prove the decider is correct in isolation. They say nothing about whether every enforcement point actually calls the decider, or feeds it honest inputs. A flawless policy that one endpoint forgets to consult is still a breach. Test coverage of the PDP is not coverage of the PEPs.

The structured audit / decision log.

What it is. A durable, queryable record of authorization decisions and grant/revoke events, ideally each entry carrying the subject, action, resource, the outcome, and the basis ("allowed because the caller owns the resource and holds edit").

How a staff engineer actually uses it. As the forensic backbone. When someone asks "did anyone else see this record?" the audit log is the only honest answer; memory and code reading are not evidence. During an incident you reconstruct the blast radius from it, which subjects touched which resources on what basis, and the basis field is what turns a scary log into an explainable one. This is the "designed in auditability" of the architecture rung: decisions that are explainable, grants that are logged, access that is reviewable.

One power move. Log the reason, not just the verdict. A log that says allow is nearly useless six months later; a log that says lets you answer an auditor's "why" without re deriving it from a codebase that has since changed. The reason string is the single most valuable field and the one teams most often omit.

Blind spot. The audit log only contains decisions that reached the decision point. The catastrophic failures, the query with no tenant filter, the endpoint with no check, never produced an authz decision at all, so they leave no trace here. Absence of a denial in the log is not proof the path was guarded; it may mean the path never asked.

The database query log / RLS / scoped data layer.

What it is. The layer that proves data access carried its scope. Query logs and EXPLAIN reveal the actual SQL that ran; row level security (Postgres on a table with row level security enabled) and scoped data access layers inject the tenant/owner filter so a query author physically cannot emit an unscoped query.

How a staff engineer actually uses it. Two modes. Reactively, when chasing a cross tenant leak, you pull the exact query that returned the foreign rows and look for the missing, the query log doesn't lie the way code review does. Proactively, the real staff move, you stop relying on every engineer remembering the filter and push scoping beneath them into RLS or the data layer, so the multi tenant isolation invariant holds by construction for the new hire who's never heard of your tenancy model.

One power move. Once RLS or a scoped layer is in place, prove it adversarially: write a query that deliberately omits the tenant filter and confirm the layer beneath still returns only in tenant rows. If your safety net works, the careless query is harmless; if it doesn't, you found out on your terms instead of in a breach report.

Blind spot. RLS enforces on the paths that go through the guarded data layer. A raw connection, a migration script, an analytics replica, a service account that bypasses the policy, none are covered. Scoping by construction is only as good as your ability to guarantee nothing reaches the data another way.

Choosing under pressure.

"A customer says they can see another customer's data." Reach for the database query log first, not the code. Find the exact query that returned the foreign rows and read its WHERE clause. A cross tenant leak is almost always a missing scope filter, and the query log tells you in seconds what a code review would take an hour to infer. Only after you've seen the query do you go to code to find why the filter was absent.

"I need to know if this endpoint is actually protected." Reach for curl (or Repeater). Send the raw request as a user who should be denied. Do not read the code first, code review tells you what the author intended; the raw request tells you what the server does. If it comes back, you have a finding no amount of code reading would have let you dismiss.

"Why was this specific user allowed/denied?" Reach for the token decoder plus the policy eval REPL. Decode the exact token off the request to see the identity and grants it carried, then feed those inputs to the decider in isolation ( style) to reproduce the verdict deterministically. This separates "the token was stale/wrong" from "the policy is wrong", two very different fixes.

"We're about to ship a policy change and I'm nervous." Reach for the policy test runner. Write the boundary deny test that proves the change doesn't silently widen access, run the full policy suite, and make the diff un mergeable without it. Nervousness about an authz change is a signal you lack a deny test, not a signal to ship carefully by hand.

Setup that pays rent.

The incident is not the time to add logging. Everything below is wired up before you need it, because authorization failures are silent, you don't get a stack trace inviting you to investigate; you get a customer email months later, and by then the only question is whether you instrumented enough to reconstruct what happened.
Decision logging with a reason field, from day one. Every allow/deny at your enforcement points writes subject, action, resource, outcome, and basis. Retrofitting the basis after a breach is impossible, the code that made the decision has already changed. This is the difference between "we think only the owner saw it" and "here is the log proving who saw it and why."
Grant/revoke events as first class audit records. Not just decisions, but the lifecycle: who granted what to whom, when, and who revoked it. Access reviews and "was this person ever an admin?" questions are unanswerable without it.
Two throwaway test accounts in every environment, in different tenants. The two account diff test is your highest yield audit, and it's only cheap if the accounts already exist. Provisioning them mid investigation wastes the hour when speed matters most.
Scoping pushed beneath the query author before the second engineer joins. RLS or a scoped data access layer installed while the schema is small is a refactor; installed after a hundred hand written queries exist, it's an archaeology project. Make the default path safe while "the default path" is still short.
Policy tests gating deploys before the first real policy exists. Stand up the /Cedar test harness in CI with a trivial rule, so the machinery is proven and the very first real policy lands already gated. Teams that add the CI gate "later" ship the widening regression in the meantime.
A saved, adversarial request collection. The raw requests that should be denied, the escalation attempt, the cross tenant read, the mass assignment body, kept as a runnable set. Then a suspicious deploy is a five minute replay, not a from scratch investigation.

The through line: authorization has no natural alarm. Static systems fail loud; authz fails silent and correct looking. The instrumentation is the alarm you build yourself, and you only get to build it before the fire.

See also.
Concepts ladder, the model this instrument panel serves
Debugging at staff level, using these tools when authz is actively broken
Dictionary, every term, defined
Sibling guides: multi tenancy permissions in practice owasp top 10


Part 17. Dictionary.

Authorization, RBAC, ABAC & Policy as Code, Dictionary.

Every term used across the ten rung ladder, defined in plain English so you can read any lesson without stopping to look things up.
401 Unauthorized: An HTTP response status code returned when a request lacks valid credentials, the server cannot identify who is asking. Despite the name, it is really an authentication failure, not an authorization one.
403 Forbidden: An HTTP response status code returned when the server knows who the caller is but has decided they are not allowed to perform the requested action. This is the canonical authorization failure response.
ABAC (Attribute Based Access Control): An authorization model where access decisions are computed from the attributes of the subject, the resource, the action, and the environment, combined through policy conditions. It is more expressive than RBAC but harder to audit because there is no single list of "what can this user do."
Access review: A periodic process where humans (often managers or security teams) verify that every user still deserves the access they currently hold, revoking anything no longer justified. Also called entitlement review or certification.
Access token: A short lived credential, commonly a signed JWT, that a client presents to a service to prove it is authorized to act. The token carries claims the service can read without calling back to the identity provider.
Action: The operation a subject is attempting to perform on a resource, for example, read, write, delete, or approve. Policy decisions are almost always framed as "subject + action + resource."
Allow listing: Explicitly enumerating every field, parameter, or value that is permitted, rejecting everything else by default. The opposite of block listing; the safer default for authorization and input binding.
Attribute: A property attached to a subject, resource, action, or environment that a policy can evaluate, for example, a user's department, a document's classification level, or the current time of day.
Audience: A claim inside a token that names the intended recipient service. A service should reject any token whose audience does not match its own identifier, preventing token reuse across services.
Audit log: An append only record of authorization decisions and sensitive actions: who asked, what they asked for, what the system decided, and when. Essential for forensics and compliance; must itself be tamper evident.
Authentication: The process of verifying identity, answering "who are you?" A successful login produces a verified identity; it grants nothing by itself.
Authorization: The process of deciding what an authenticated identity is allowed to do, answering "are you permitted to do this?" Authorization always follows authentication.
Blast radius: The maximum harm that can result if a given credential, role, or component is compromised. Least privilege design keeps each blast radius as small as possible.
Break glass access: An emergency only escalation path that bypasses normal authorization controls in a crisis. It should be rate limited, time bounded, fully logged, and reviewed after every use.
Cedar: An open source policy language and evaluation engine created by AWS for expressing fine grained authorization policies. Cedar policies are designed to be human readable and statically analyzable.
Certification: In access review contexts, the act of an authorized person formally confirming that a user's access is still appropriate. Certifications create a paper trail for compliance audits.
CI gate: A step in a continuous integration pipeline that runs automated checks, including policy tests, and blocks a merge or deploy if any check fails. Policy as code workflows run policy unit tests here.
Claim: A key value assertion inside a token about the subject, for example, or. Claims are trusted only as far as the token's signature and freshness are trusted.
Client side enforcement: Authorization logic that runs in the browser, mobile app, or any code the end user controls. It is cosmetic only, any user can bypass it, and must never be the sole enforcement point.
Condition: A predicate in an ABAC or policy as code rule that must evaluate to true for an allow decision, for example, or.
Confused deputy: An attack where a less privileged caller tricks a more privileged service into performing an action on the attacker's behalf. The deputy "owns" the privilege but was confused about who it was acting for.
Cross tenant leakage: A bug where one tenant's data becomes readable or writable by another tenant. This is the primary failure mode in multi tenant systems and is typically catastrophic for trust.
Decision/enforcement split: The architectural principle of separating the component that evaluates policy (PDP) from the component that acts on that decision (PEP). The split makes policy centrally testable without coupling it to application code.
Defense in depth: Layering multiple independent authorization checks so that no single bypass causes complete failure. Each layer assumes the previous one may have been compromised.
Delegation: The act of granting a principal the authority to act on behalf of another principal, typically within defined limits. OAuth is the dominant standard for delegated authorization on the web.
Deny by default: The principle that access is denied unless a policy explicitly allows it. Also called "default deny" or "closed world assumption"; the safest starting posture for any authorization system.
Embedded authorization: Policy logic baked directly into application code via if statements and hand written checks, rather than evaluated by an external engine. Easy to start with; hard to audit or change consistently at scale.
Enforcement gap: The difference between where authorization is supposed to be checked and where it actually is checked. Any route, endpoint, or code path that skips the check is inside the gap, and is exploitable.
Entry point enumeration: An attacker's technique of discovering every URL, RPC endpoint, or function in an application and testing each for missing authorization checks. Applications with a large enforcement gap are especially vulnerable.
Environment attribute: A property of the request context that is independent of the subject or resource, for example, current time, IP address, geolocation, or device trust level. ABAC policies use environment attributes to express time of day or location restrictions.
Explainable decision: An authorization decision that can be traced back to a specific policy rule, the attribute values that triggered it, and the principal who owns it. Explainability is essential for debugging denials and satisfying compliance auditors.
Fail closed: Behavior where a system denies access if the authorization check itself fails or is unavailable. The safe default; no decision is treated as a deny.
Fail open: Behavior where a system grants access if the authorization check fails or is unavailable. Almost always a bug; creates a denial of service vector where disabling the auth service unlocks everything.
Grant: The act of assigning a permission or role to a principal. Grants should be logged, minimal, and time bounded where possible.
Horizontal escalation: A privilege escalation attack where a user accesses another user's data at the same privilege level, for example, changing a URL parameter to read a different user's account. The canonical IDOR pattern.
IDOR (Insecure Direct Object Reference): A vulnerability where a user supplies an identifier for a resource and the server performs the action without verifying the caller owns or is authorized to access that resource. Prevented by ownership or relationship checks.
Issuer: A claim in a token (iss) identifying the identity provider that created and signed it. Services should accept tokens only from a known, trusted set of issuers.
Least privilege: The principle that every principal should hold exactly the permissions needed to perform their legitimate function, no more. Excess privilege is pre authorized blast radius.
Mass assignment: A vulnerability where a client supplies extra fields in a request body and the server binds them directly to a data model, allowing unprivileged fields (like role or is admin) to be set. Prevented by allow listing the fields the caller may supply.
Multi tenancy: An architecture where a single running instance of an application serves multiple distinct customers (tenants), with strict logical or physical isolation between their data.
OAuth: An open authorization delegation framework that lets a resource owner grant a third party application limited access to their resources without sharing credentials. OAuth issues access tokens that carry scopes defining what the bearer may do.
Object level authorization: See Resource level authorization. The two terms are interchangeable; "object" is the database row framing, "resource" is the API framing.
OPA (Open Policy Agent): An open source, general purpose policy engine that evaluates policies written in the Rego language. It acts as a PDP and can be embedded in services or run as a sidecar.
Ownership check: A verification that the subject performing an action is the owner, or a specifically authorized accessor, of the target resource. The primary defense against IDOR.
Permission: A discrete, nameable capability to perform a specific action on a specific resource type, for example, or. Roles bundle permissions; checks ask for permissions, not role names.
Policy: A declarative statement of who may do what under which conditions. In policy as code systems a policy is a text artifact that can be versioned, reviewed, and tested like source code.
Policy Decision Point (PDP): The component responsible for evaluating a policy against a request and returning an allow or deny decision. In externalized authorization systems, this is a dedicated service or library.
Policy Enforcement Point (PEP): The component that intercepts a request, calls the PDP with the relevant context, and either allows or blocks the request based on the PDP's response. PEPs live in application middleware, API gateways, or proxies.
Policy testing: Automated tests that assert specific (subject, action, resource, context) tuples produce the expected allow or deny decision. They run in CI and guard against policy regressions.
Policy as code: The practice of expressing authorization rules as versioned, machine readable text files rather than as hard coded application logic or database rows. Enables code review, testing, and auditability of policy changes.
Principal: A broad term for any entity, user, service account, API key, or role, that can be granted permissions and make requests. "Subject" is often used interchangeably in request context; "principal" is more common in identity store context.
Privilege escalation: Any technique that allows a principal to gain more access than they were granted. It is the primary goal of authorization attacks and the primary risk of enforcement gaps.
RBAC (Role Based Access Control): An authorization model where permissions are bundled into roles and roles are assigned to users. Access checks ask whether a user has a role that carries the required permission, not whether the user has the permission directly.
ReBAC (Relationship Based Access Control): An authorization model where access decisions depend on the graph of relationships between subjects and resources, for example, "user is a member of the group that owns this document." Google's Zanzibar paper is the canonical reference implementation.
Refresh token: A longer lived credential used to obtain a new access token without re authenticating the user. Refresh tokens must be stored securely and rotated on use; they are not presented to resource servers.
Rego: The policy language used by OPA. Rego is a declarative, logic based language designed for expressing authorization and admission control rules; policies are structured as rules that compute allow/deny sets.
Relationship check: An authorization check that traverses a graph of relationships, ownership, group membership, sharing grants, to determine whether a subject has access to a resource. The core mechanism in ReBAC systems.
Resource: The thing being accessed or operated on, a database row, an API endpoint, a file, or a service. Authorization decisions are always scoped to a specific resource (or resource type).
Resource level authorization: Verifying not just that a user may perform an action type in general, but that they may perform it on this specific instance of a resource. The missing piece that IDOR vulnerabilities exploit.
Revoke: The act of removing a permission, role, or token from a principal. Prompt revocation, especially for tokens, is essential when credentials are compromised.
Role: A named bundle of permissions assigned to users. Roles represent job functions (admin, editor, viewer) rather than individual capabilities. Assigning users to roles is simpler than assigning every permission individually.
Role explosion: The pathological growth of a role catalog when teams create a new role for every minor variation in permissions instead of composing existing roles or using ABAC conditions. Makes the system unmanageable.
Row level security: A database feature (present in PostgreSQL, SQL Server, and others) that filters query results based on the identity or attributes of the current session, ensuring application queries cannot return rows from the wrong tenant.
Scope: A string in an OAuth token that names a coarse grained bundle of permissions the client application is authorized to use, for example, or. Scopes constrain what the bearer may request; they are not fine grained resource permissions.
Scoped data access layer: A repository or data access class that always injects the current tenant identifier (or other discriminator) into every query, making it structurally impossible to write an un scoped query that leaks cross tenant data.
Separation of duties: The principle that sensitive operations require multiple distinct principals to complete, for example, one person approves a payment and a different person executes it. Prevents any single compromised account from completing a high risk action alone.
Server side enforcement: Authorization checks that execute in trusted server side code, where the caller cannot observe or tamper with the logic. The only enforcement that matters.
Signature verification: The process of cryptographically confirming that a token was issued by the claimed issuer and has not been tampered with since signing. Uses the issuer's public key (or shared secret for HMAC). Must happen before trusting any claim.
Sidecar: A small proxy process deployed alongside an application container that intercepts all inbound traffic and enforces authorization (or other cross cutting concerns) before requests reach the application. Enables centralized policy enforcement without modifying application code.
Snapshot (token snapshot): The set of claims embedded in a token at the moment it was issued. Because tokens are self contained, the snapshot may not reflect permission changes made after issuance, it is a point in time view, not a live one.
Stale claim: A claim inside a token that was accurate at issuance but is no longer accurate, for example, a role claim that persists after the user's role was revoked. Short token lifetimes and server side lookup mitigate stale claim risk.
Subject: The entity making a request, typically a user or service, whose identity and attributes are evaluated against policy to produce an allow or deny decision.
Tenant: A distinct customer organization or isolated account within a multi tenant system. Tenants share infrastructure but must never share visibility into each other's data.
Tenant discriminator: A field, usually tenant id or organization id, that every row in a shared database table carries, used to scope queries to the correct tenant. The discriminator must be set from trusted server side state, never from user input.
Tenant isolation: The property that no operation by one tenant can read, write, or affect the data of another tenant, regardless of how that operation is constructed.
TOCTOU (time of check to time of use): A race condition where an authorization check is performed and then a delay (or multiple steps) elapses before the privileged action executes, during which the conditions that justified the check may have changed. The check result is no longer valid at the time of use.
Token validation: The full set of checks a service must perform before trusting a token: verify the signature, confirm the issuer, confirm the audience, check the expiry, and optionally check a revocation list.
Trusted state: Data or context whose integrity is guaranteed by the server, for example, a session value set by server code, a database field, or a verified token claim. Authorization decisions must be grounded in trusted state, not in caller supplied input.
Untrusted input: Any data supplied by the caller, URL parameters, request bodies, headers the client can set, query strings. Untrusted input must never be used to make authorization decisions without server side validation.
Vertical escalation: A privilege escalation attack where a user gains a higher privilege level than they hold, for example, a regular user obtaining admin access. Typically achieved by exploiting an enforcement gap or a mass assignment vulnerability.
verb:resource permission: A naming convention for permissions that pairs an HTTP verb or action name with a resource type, for example, or. Makes permissions self documenting and easy to enumerate.
Zanzibar: Google's internal global authorization system, described in a 2019 research paper, that evaluates relationship based access using a graph of (user, relation, object) tuples. It became the reference architecture for ReBAC and inspired open source systems like SpiceDB and OpenFGA.
