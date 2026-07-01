# Authorization — RBAC, ABAC & Policy-as-Code — Dictionary

Every term used across the ten-rung ladder, defined in plain English so you can read any lesson without stopping to look things up.

---

- **401 Unauthorized**: An HTTP response status code returned when a request lacks valid credentials — the server cannot identify who is asking. Despite the name, it is really an authentication failure, not an authorization one.

- **403 Forbidden**: An HTTP response status code returned when the server knows who the caller is but has decided they are not allowed to perform the requested action. This is the canonical authorization-failure response.

- **ABAC (Attribute-Based Access Control)**: An authorization model where access decisions are computed from the attributes of the subject, the resource, the action, and the environment, combined through policy conditions. It is more expressive than RBAC but harder to audit because there is no single list of "what can this user do."

- **Access review**: A periodic process where humans (often managers or security teams) verify that every user still deserves the access they currently hold, revoking anything no longer justified. Also called entitlement review or certification.

- **Access token**: A short-lived credential — commonly a signed JWT — that a client presents to a service to prove it is authorized to act. The token carries claims the service can read without calling back to the identity provider.

- **Action**: The operation a subject is attempting to perform on a resource — for example, read, write, delete, or approve. Policy decisions are almost always framed as "subject + action + resource."

- **Allow-listing**: Explicitly enumerating every field, parameter, or value that is permitted, rejecting everything else by default. The opposite of block-listing; the safer default for authorization and input binding.

- **Attribute**: A property attached to a subject, resource, action, or environment that a policy can evaluate — for example, a user's department, a document's classification level, or the current time of day.

- **Audience**: A claim inside a token that names the intended recipient service. A service should reject any token whose audience does not match its own identifier, preventing token reuse across services.

- **Audit log**: An append-only record of authorization decisions and sensitive actions: who asked, what they asked for, what the system decided, and when. Essential for forensics and compliance; must itself be tamper-evident.

- **Authentication**: The process of verifying identity — answering "who are you?" A successful login produces a verified identity; it grants nothing by itself.

- **Authorization**: The process of deciding what an authenticated identity is allowed to do — answering "are you permitted to do this?" Authorization always follows authentication.

- **Blast radius**: The maximum harm that can result if a given credential, role, or component is compromised. Least-privilege design keeps each blast radius as small as possible.

- **Break-glass access**: An emergency-only escalation path that bypasses normal authorization controls in a crisis. It should be rate-limited, time-bounded, fully logged, and reviewed after every use.

- **Cedar**: An open-source policy language and evaluation engine created by AWS for expressing fine-grained authorization policies. Cedar policies are designed to be human-readable and statically analyzable.

- **Certification**: In access-review contexts, the act of an authorized person formally confirming that a user's access is still appropriate. Certifications create a paper trail for compliance audits.

- **CI gate**: A step in a continuous-integration pipeline that runs automated checks — including policy tests — and blocks a merge or deploy if any check fails. Policy-as-code workflows run policy unit tests here.

- **Claim**: A key-value assertion inside a token about the subject — for example, `sub: "user-42"`, `email: "alice@example.com"`, or `roles: ["editor"]`. Claims are trusted only as far as the token's signature and freshness are trusted.

- **Client-side enforcement**: Authorization logic that runs in the browser, mobile app, or any code the end user controls. It is cosmetic only — any user can bypass it — and must never be the sole enforcement point.

- **Condition**: A predicate in an ABAC or policy-as-code rule that must evaluate to true for an allow decision — for example, `resource.owner == subject.id` or `env.time_of_day < 18`.

- **Confused deputy**: An attack where a less-privileged caller tricks a more-privileged service into performing an action on the attacker's behalf. The deputy "owns" the privilege but was confused about who it was acting for.

- **Cross-tenant leakage**: A bug where one tenant's data becomes readable or writable by another tenant. This is the primary failure mode in multi-tenant systems and is typically catastrophic for trust.

- **Decision/enforcement split**: The architectural principle of separating the component that evaluates policy (PDP) from the component that acts on that decision (PEP). The split makes policy centrally testable without coupling it to application code.

- **Defense in depth**: Layering multiple independent authorization checks so that no single bypass causes complete failure. Each layer assumes the previous one may have been compromised.

- **Delegation**: The act of granting a principal the authority to act on behalf of another principal, typically within defined limits. OAuth is the dominant standard for delegated authorization on the web.

- **Deny-by-default**: The principle that access is denied unless a policy explicitly allows it. Also called "default-deny" or "closed world assumption"; the safest starting posture for any authorization system.

- **Embedded authorization**: Policy logic baked directly into application code via if-statements and hand-written checks, rather than evaluated by an external engine. Easy to start with; hard to audit or change consistently at scale.

- **Enforcement gap**: The difference between where authorization is supposed to be checked and where it actually is checked. Any route, endpoint, or code path that skips the check is inside the gap — and is exploitable.

- **Entry point enumeration**: An attacker's technique of discovering every URL, RPC endpoint, or function in an application and testing each for missing authorization checks. Applications with a large enforcement gap are especially vulnerable.

- **Environment attribute**: A property of the request context that is independent of the subject or resource — for example, current time, IP address, geolocation, or device trust level. ABAC policies use environment attributes to express time-of-day or location restrictions.

- **Explainable decision**: An authorization decision that can be traced back to a specific policy rule, the attribute values that triggered it, and the principal who owns it. Explainability is essential for debugging denials and satisfying compliance auditors.

- **Fail-closed**: Behavior where a system denies access if the authorization check itself fails or is unavailable. The safe default; no decision is treated as a deny.

- **Fail-open**: Behavior where a system grants access if the authorization check fails or is unavailable. Almost always a bug; creates a denial-of-service vector where disabling the auth service unlocks everything.

- **Grant**: The act of assigning a permission or role to a principal. Grants should be logged, minimal, and time-bounded where possible.

- **Horizontal escalation**: A privilege-escalation attack where a user accesses another user's data at the same privilege level — for example, changing a URL parameter to read a different user's account. The canonical IDOR pattern.

- **IDOR (Insecure Direct Object Reference)**: A vulnerability where a user supplies an identifier for a resource and the server performs the action without verifying the caller owns or is authorized to access that resource. Prevented by ownership or relationship checks.

- **Issuer**: A claim in a token (`iss`) identifying the identity provider that created and signed it. Services should accept tokens only from a known, trusted set of issuers.

- **Least privilege**: The principle that every principal should hold exactly the permissions needed to perform their legitimate function — no more. Excess privilege is pre-authorized blast radius.

- **Mass assignment**: A vulnerability where a client supplies extra fields in a request body and the server binds them directly to a data model, allowing unprivileged fields (like `role` or `is_admin`) to be set. Prevented by allow-listing the fields the caller may supply.

- **Multi-tenancy**: An architecture where a single running instance of an application serves multiple distinct customers (tenants), with strict logical or physical isolation between their data.

- **OAuth**: An open authorization delegation framework that lets a resource owner grant a third-party application limited access to their resources without sharing credentials. OAuth issues access tokens that carry scopes defining what the bearer may do.

- **Object-level authorization**: See *Resource-level authorization*. The two terms are interchangeable; "object" is the database-row framing, "resource" is the API framing.

- **OPA (Open Policy Agent)**: An open-source, general-purpose policy engine that evaluates policies written in the Rego language. It acts as a PDP and can be embedded in services or run as a sidecar.

- **Ownership check**: A verification that the subject performing an action is the owner — or a specifically authorized accessor — of the target resource. The primary defense against IDOR.

- **Permission**: A discrete, nameable capability to perform a specific action on a specific resource type — for example, `invoice:read` or `user:delete`. Roles bundle permissions; checks ask for permissions, not role names.

- **Policy**: A declarative statement of who may do what under which conditions. In policy-as-code systems a policy is a text artifact that can be versioned, reviewed, and tested like source code.

- **Policy Decision Point (PDP)**: The component responsible for evaluating a policy against a request and returning an allow or deny decision. In externalized authorization systems, this is a dedicated service or library.

- **Policy Enforcement Point (PEP)**: The component that intercepts a request, calls the PDP with the relevant context, and either allows or blocks the request based on the PDP's response. PEPs live in application middleware, API gateways, or proxies.

- **Policy testing**: Automated tests that assert specific (subject, action, resource, context) tuples produce the expected allow or deny decision. They run in CI and guard against policy regressions.

- **Policy-as-code**: The practice of expressing authorization rules as versioned, machine-readable text files rather than as hard-coded application logic or database rows. Enables code review, testing, and auditability of policy changes.

- **Principal**: A broad term for any entity — user, service account, API key, or role — that can be granted permissions and make requests. "Subject" is often used interchangeably in request context; "principal" is more common in identity-store context.

- **Privilege escalation**: Any technique that allows a principal to gain more access than they were granted. It is the primary goal of authorization attacks and the primary risk of enforcement gaps.

- **RBAC (Role-Based Access Control)**: An authorization model where permissions are bundled into roles and roles are assigned to users. Access checks ask whether a user has a role that carries the required permission, not whether the user has the permission directly.

- **ReBAC (Relationship-Based Access Control)**: An authorization model where access decisions depend on the graph of relationships between subjects and resources — for example, "user is a member of the group that owns this document." Google's Zanzibar paper is the canonical reference implementation.

- **Refresh token**: A longer-lived credential used to obtain a new access token without re-authenticating the user. Refresh tokens must be stored securely and rotated on use; they are not presented to resource servers.

- **Rego**: The policy language used by OPA. Rego is a declarative, logic-based language designed for expressing authorization and admission-control rules; policies are structured as rules that compute allow/deny sets.

- **Relationship check**: An authorization check that traverses a graph of relationships — ownership, group membership, sharing grants — to determine whether a subject has access to a resource. The core mechanism in ReBAC systems.

- **Resource**: The thing being accessed or operated on — a database row, an API endpoint, a file, or a service. Authorization decisions are always scoped to a specific resource (or resource type).

- **Resource-level authorization**: Verifying not just that a user may perform an action type in general, but that they may perform it on this specific instance of a resource. The missing piece that IDOR vulnerabilities exploit.

- **Revoke**: The act of removing a permission, role, or token from a principal. Prompt revocation — especially for tokens — is essential when credentials are compromised.

- **Role**: A named bundle of permissions assigned to users. Roles represent job functions (admin, editor, viewer) rather than individual capabilities. Assigning users to roles is simpler than assigning every permission individually.

- **Role explosion**: The pathological growth of a role catalog when teams create a new role for every minor variation in permissions instead of composing existing roles or using ABAC conditions. Makes the system unmanageable.

- **Row-level security**: A database feature (present in PostgreSQL, SQL Server, and others) that filters query results based on the identity or attributes of the current session, ensuring application queries cannot return rows from the wrong tenant.

- **Scope**: A string in an OAuth token that names a coarse-grained bundle of permissions the client application is authorized to use — for example, `read:documents` or `openid profile`. Scopes constrain what the bearer may request; they are not fine-grained resource permissions.

- **Scoped data-access layer**: A repository or data-access class that always injects the current tenant identifier (or other discriminator) into every query, making it structurally impossible to write an un-scoped query that leaks cross-tenant data.

- **Separation of duties**: The principle that sensitive operations require multiple distinct principals to complete — for example, one person approves a payment and a different person executes it. Prevents any single compromised account from completing a high-risk action alone.

- **Server-side enforcement**: Authorization checks that execute in trusted server-side code, where the caller cannot observe or tamper with the logic. The only enforcement that matters.

- **Signature verification**: The process of cryptographically confirming that a token was issued by the claimed issuer and has not been tampered with since signing. Uses the issuer's public key (or shared secret for HMAC). Must happen before trusting any claim.

- **Sidecar**: A small proxy process deployed alongside an application container that intercepts all inbound traffic and enforces authorization (or other cross-cutting concerns) before requests reach the application. Enables centralized policy enforcement without modifying application code.

- **Snapshot (token snapshot)**: The set of claims embedded in a token at the moment it was issued. Because tokens are self-contained, the snapshot may not reflect permission changes made after issuance — it is a point-in-time view, not a live one.

- **Stale claim**: A claim inside a token that was accurate at issuance but is no longer accurate — for example, a role claim that persists after the user's role was revoked. Short token lifetimes and server-side lookup mitigate stale-claim risk.

- **Subject**: The entity making a request — typically a user or service — whose identity and attributes are evaluated against policy to produce an allow or deny decision.

- **Tenant**: A distinct customer organization or isolated account within a multi-tenant system. Tenants share infrastructure but must never share visibility into each other's data.

- **Tenant discriminator**: A field — usually `tenant_id` or `organization_id` — that every row in a shared database table carries, used to scope queries to the correct tenant. The discriminator must be set from trusted server-side state, never from user input.

- **Tenant isolation**: The property that no operation by one tenant can read, write, or affect the data of another tenant, regardless of how that operation is constructed.

- **TOCTOU (time-of-check-to-time-of-use)**: A race condition where an authorization check is performed and then a delay (or multiple steps) elapses before the privileged action executes, during which the conditions that justified the check may have changed. The check result is no longer valid at the time of use.

- **Token validation**: The full set of checks a service must perform before trusting a token: verify the signature, confirm the issuer, confirm the audience, check the expiry, and optionally check a revocation list.

- **Trusted state**: Data or context whose integrity is guaranteed by the server — for example, a session value set by server code, a database field, or a verified token claim. Authorization decisions must be grounded in trusted state, not in caller-supplied input.

- **Untrusted input**: Any data supplied by the caller — URL parameters, request bodies, headers the client can set, query strings. Untrusted input must never be used to make authorization decisions without server-side validation.

- **Vertical escalation**: A privilege-escalation attack where a user gains a higher privilege level than they hold — for example, a regular user obtaining admin access. Typically achieved by exploiting an enforcement gap or a mass-assignment vulnerability.

- **verb:resource permission**: A naming convention for permissions that pairs an HTTP verb or action name with a resource type — for example, `GET:invoice`, `DELETE:user`, or `invoice:read`. Makes permissions self-documenting and easy to enumerate.

- **Zanzibar**: Google's internal global authorization system, described in a 2019 research paper, that evaluates relationship-based access using a graph of (user, relation, object) tuples. It became the reference architecture for ReBAC and inspired open-source systems like SpiceDB and OpenFGA.
