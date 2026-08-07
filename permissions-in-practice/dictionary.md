# Permissions in Practice — Dictionary

**403 vs 404 (existence leak)** — The choice of whether an unauthorized request gets a 403 (forbidden, resource confirmed to exist) or a 404 (not found, existence not confirmed). Returning 403 for resources a user shouldn't even know about leaks their existence; returning 404 for genuinely missing resources when you meant 403 hides real bugs. The two failure modes cut in opposite directions, so the choice has to be deliberate per-resource, not accidental.

**action / verb** — The thing being attempted on a resource (read, write, delete, approve, export). Authorization decisions are always a triple: can this subject perform this action on this resource? The verb is the middle term of that triple.

**audit log** — An append-only record of who did what, to what, and when — especially authorization-sensitive actions (grants, denials, ownership changes). Distinct from an application log; its job is to answer "who could see/change this and when" after the fact, often for compliance or incident response.

**authorization matrix** — A table mapping roles (or subjects) against resources/actions, showing which combinations are allowed. Useful as a design and test artifact: it makes the intended policy legible and gives you a checklist to turn into negative tests.

**authorization seam** — The single boundary in the system where "is this allowed?" gets decided, sitting between the request and the data. The core idea of this guide: there should be one seam, not one seam per layer, so that what the UI is allowed to show and what the server is allowed to return come from the same decision.

**Backend-for-Frontend (BFF)** — A backend layer built specifically to serve one frontend's needs, often used as the place to compute and shape capability data (what a given screen should render) before handing it to the client. Useful for keeping capability-shaping logic out of the client without turning every service into a general-purpose API.

**batch capability resolution** — Computing "can I do X" for a whole list of resources in one pass (e.g., one query with joins) instead of one permission check per item. The fix for the N+1 permission check problem.

**Broken Function Level Authorization (BFLA)** — An OWASP API Security category where a user can invoke an endpoint or function they shouldn't be able to (e.g., a regular user hitting an admin-only action) because the server checked authentication but not whether this subject may perform this function. Distinct from BOLA, which is about which specific object, not which function.

**Broken Object Level Authorization (BOLA)** — An OWASP API Security category, and the formal name for IDOR: the server authenticates the user but fails to verify they're allowed to access the specific object identified in the request. The most common API-layer authorization failure.

**can() function** — Shorthand name for a policy function with the signature `can(subject, action, resource) -> boolean`, callable from anywhere in the code (route handler, query layer, template) so the same yes/no decision is reused instead of re-implemented.

**capability endpoint** — An API endpoint whose job is to tell the client what the current subject is allowed to do (e.g., `GET /documents/42/capabilities` returning `{canEdit: true, canDelete: false}`), rather than the client guessing from role names or duplicating policy logic in the UI.

**capability layer** — The part of the system that exposes "what may I do" to the client — capability endpoints, per-resource permissions, rendering hints — as opposed to the enforcement layer, which actually blocks disallowed actions. The capability layer can lag or be wrong without being a security bug, since it's UX only; the enforcement layer cannot.

**confused deputy** — A vulnerability pattern where a program with legitimate elevated privileges is tricked by a less-privileged caller into misusing that privilege on the caller's behalf (e.g., a server-side service account performing an action a direct user couldn't, because the request forwarded the caller's intent without re-checking their authorization). The fix is to authorize using the original caller's identity, not the deputy's.

**cross-tenant fixture** — A test fixture that seeds two (or more) tenants/orgs with overlapping resource shapes (e.g., both have a "document id 1") specifically so tests can assert that tenant A can never reach tenant B's data.

**data-access layer** — The code layer responsible for actually reading/writing the data store (repositories, query builders, ORM calls). The natural place to enforce scoped queries, because every caller — routes, jobs, scripts — passes through it.

**decision caching** — Storing the result of an authorization check for a short time or a request's lifetime so it isn't recomputed on every call. Must be scoped carefully (per-request or short-TTL) since stale cached "yes" decisions after a permission change are a fail-open risk.

**default-deny CI gate** — An automated check (often a test or lint rule) that fails the build if a new route, resolver, or query doesn't have an explicit authorization check attached — operationalizing deny-by-default so it can't silently regress.

**deny by default** — A design stance where any request without an explicit "allowed" decision is rejected, rather than any request without an explicit "denied" decision being accepted. New routes, new fields, and new resource types are unreachable until someone deliberately grants access to them.

**effective permissions** — The final, resolved set of things a subject may do on a resource after all applicable rules (role, org, tenant, resource-specific grants, denies) have been combined. What a `can()` call or capability endpoint actually returns.

**enforcement layer** — Alias/complement to Policy Enforcement Point: the layer(s) in the codebase that actually stop or allow the action, as opposed to layers that merely inform the UI. Enforcement must happen at the query layer to be trustworthy.

**explainability / decision reason** — Attaching a machine-readable (or human-readable) reason to an authorization decision — e.g., "denied: not org member" vs "denied: role lacks permission" — so denials are debuggable and auditable instead of an opaque boolean.

**fail closed** — When a policy check errors, times out, or hits an unhandled case, the system treats it as denied. The safe failure mode for authorization; pairs with deny-by-default.

**fail open** — When a policy check errors or is skipped, the system treats it as allowed. Almost always a bug in an authorization system — it turns any failure of the policy layer into a security hole.

**field-level authorization** — Authorization scoped below the object level, to individual fields on a resource (e.g., any team member can view a customer record, but only finance can see the `annual_revenue` field). Requires the policy layer to return per-field, not just per-object, decisions.

**function-level authorization** — Whether a subject may invoke a given operation/endpoint at all, independent of which specific object it targets (e.g., "can this role call the delete-user function"). See Broken Function Level Authorization for its classic failure mode.

**grant / share** — An explicit, resource-specific record that gives a subject access to a particular object outside of what their role/org/tenant scope would otherwise provide (e.g., "share this document with this one user"). Grants are usually the most specific and highest-priority layer in scope composition.

**GraphQL resolver authorization** — Enforcing authorization inside each field resolver (or a shared layer resolvers call into) rather than only at the top-level query, since GraphQL lets a single request traverse into nested objects the top-level check never examined.

**IDOR (Insecure Direct Object Reference)** — A vulnerability where an application exposes a direct reference to an internal object (a database id, filename, key) in a URL or parameter, and lets a request substitute a different id without checking that the caller is allowed to access that object. The classic, colloquial name for what OWASP formally calls BOLA.

**IDOR regression test** — An automated test that takes an existing, working request and swaps in a resource id belonging to a different subject/tenant, asserting the response is a denial — written specifically to prevent an IDOR from being reintroduced.

**least privilege** — The principle that a subject should be granted only the access required for its task, no more. Drives design choices like narrow roles, scoped tokens, and writable-field allow-lists rather than broad "just in case" grants.

**mass assignment** — A vulnerability where an endpoint blindly applies all fields in a request body to a model, letting an attacker set fields they shouldn't control (e.g., `role: "admin"` or `isVerified: true`) because the server never restricted which fields are writable. Prevented by a writable-field allow-list.

**multi-tenant isolation** — The guarantee that one tenant's data is never visible or reachable from another tenant's requests, regardless of ids, joins, or bugs elsewhere in the app. Usually enforced via a tenant discriminator column plus scoped queries at the data-access layer.

**N+1 permission check** — An anti-pattern where a list of N resources triggers N separate authorization checks (often N separate queries), one per item, instead of one batched check — mirroring the classic N+1 query problem and causing the same performance pain.

**negative test** — A test asserting that a disallowed action is in fact denied (as opposed to positive tests, which assert allowed actions succeed). Authorization logic is disproportionately proven by its negative tests, since "it works when allowed" is the easy case.

**object-level authorization** — Whether a subject may act on this specific instance of a resource (this document, this order), as distinct from function-level authorization (may they call this operation at all). See Broken Object Level Authorization for the failure mode.

**org-scoped authorization** — Authorization limited to members of a particular organization — broader than resource ownership, narrower than "any authenticated user." A common middle layer in scope composition.

**OWASP API Security Top 10** — A published, regularly updated list of the most critical API security risks, maintained by the Open Web Application Security Project. BOLA and BFLA are consistently at or near the top of that list, which is why they anchor this dictionary's authz-failure terms.

**ownership check** — The specific, common case of an object-level authorization rule that says "the subject may act on this resource only if they own/created it" (e.g., `resource.ownerId === subject.id`). Simple to state, easy to forget to enforce.

**per-resource permissions** — Permission data computed and exposed for a specific resource instance (e.g., "can I edit this document"), as opposed to global role information. What capability endpoints typically return.

**policy decision point (PDP)** — The component that evaluates policy and produces an allow/deny decision — the `can()`/policy function itself. Separated conceptually from the Policy Enforcement Point, which is where that decision is acted on.

**policy drift** — The gradual divergence between what different enforcement points believe the rules are, because the rules are duplicated in more than one place (e.g., route-layer checks and UI checks evolve independently) and no longer agree. The core failure this guide's "single policy source of truth" design prevents.

**policy enforcement point (PEP)** — The place in the request path where the PDP's decision is actually applied — the code that returns a 403, filters a query, or hides a field. For it to be trustworthy, it has to sit at the query layer, not just the route.

**policy function** — General term for a piece of code that encodes an authorization rule and can be called from multiple layers (route, query, UI capability computation) so the rule is defined once. See can() function for the common concrete form.

**policy source of truth** — The single place in the codebase (or service) where authorization rules are defined, which every other layer — data filtering, route guards, capability endpoints, UI rendering — reads from rather than re-implementing. The organizing idea of this guide.

**privilege escalation** — Gaining access to actions or data beyond what was granted, either by exploiting a bug (vertical: user becomes admin) or by moving sideways into another subject's/tenant's scope (horizontal: user reaches another user's data). BFLA and BOLA are the two most common routes to it in APIs.

**query-layer authorization** — Enforcing authorization by shaping the database query itself (adding a `WHERE owner_id = ? AND tenant_id = ?` clause) so that unauthorized rows are never fetched in the first place, rather than fetching everything and filtering/checking afterward. The guide's recommended enforcement point, because a bug here fails closed (empty result) rather than leaking data.

**rendering hint** — A piece of capability data used purely to decide what the UI shows or enables (e.g., hide the delete button), which is not itself a security control — the same action must still be blocked server-side if attempted directly.

**resource / object** — The thing an action is performed on (a document, an order, a user record). The target term in the subject–action–resource authorization triple.

**role-scoped authorization** — Authorization derived from a subject's assigned role (admin, editor, viewer) rather than from ownership or organizational membership specifically. One layer commonly composed with org- and tenant-scoping.

**route-layer authorization** — Enforcing authorization only in the route/controller handler, checking "is this user allowed to hit this endpoint" without further restricting what data the query underneath returns. Necessary but insufficient on its own — it catches function-level failures but not object-level ones, which is why the guide insists enforcement also happen at the query layer.

**scope composition** — Combining multiple scoping layers (resource ownership, role, org, tenant) into one final authorization decision, typically by requiring all applicable scopes to pass (deny if any layer denies) rather than any one layer being sufficient alone.

**scoped query** — A database query that has authorization constraints (owner id, org id, tenant id) built into its `WHERE` clause, so it structurally cannot return rows the caller isn't allowed to see, rather than relying on a check to run after fetching. See query-layer authorization.

**scoped repository** — A data-access-layer construct (e.g., a repository class) that is instantiated with a subject/tenant context and automatically applies scoped queries to every method it exposes, so callers can't accidentally bypass scoping by calling the "wrong" method.

**session-derived identity** — The subject identity used for authorization decisions, taken from trusted server-side session/token state rather than from any client-supplied field (a request body's `userId`, a header). Using anything else opens the door to spoofing who the "subject" is.

**subject / principal** — The "who" in an authorization decision — the authenticated user, service account, or API client attempting an action. The first term in the subject–action–resource triple.

**tenant discriminator column** — A column present on tenant-owned tables (e.g., `tenant_id`) used to filter every query to a single tenant's rows. The mechanical backbone of multi-tenant isolation; omitting it from a `WHERE` clause is one of the most common causes of cross-tenant data leaks.

**tenant-scoped authorization** — Authorization limited to a single tenant in a multi-tenant system — the broadest common scoping layer, usually enforced first (before org- or role-scoping) via the tenant discriminator column.

**trusted state** — Any value used in an authorization decision that the server itself established and controls (session data, database-derived role, server-side computed org membership), as opposed to values a client could tamper with. Authorization decisions must be built only from trusted state.

**two-place problem** — The failure mode where "what the UI shows the user they can do" and "what the server actually allows" are implemented as two separate pieces of logic that can disagree — the structural problem this guide's single-policy-source design exists to eliminate.

**writable-field allow-list** — An explicit list of which fields a given request/subject/role is permitted to set, used to build the update payload instead of trusting the request body wholesale. The standard defense against mass assignment.
