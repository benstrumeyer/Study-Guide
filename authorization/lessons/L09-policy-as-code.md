# L09 — Policy-as-Code: Separating Decision from Enforcement

> **Authorization scattered across a thousand `if` statements is unauditable, untestable, and unfixable at scale**: pull the rules into one versioned artifact that a team can read, diff, test in CI, and reason about as a whole.

**Tier:** Expert  ·  **Lesson handle:** One real rule expressed as a standalone policy artifact (Rego/Cedar-style pseudocode) with the decision split from the enforcement call site, three policy tests (allow/deny/edge), and a centralized-vs-embedded deployment choice with written rationale.

---

## Intuition

Picture a functioning court system. Before the trial begins, the bailiff goes out and collects the facts: the defendant's name, the charge, witness statements, the circumstances of the alleged act. The bailiff does not decide guilt — that is not the bailiff's job. The bailiff walks into the courtroom, presents the facts to the judge, and waits. The judge examines the facts against the law — a body of written, reviewable, debatable rules — and returns a verdict: guilty or not guilty. The bailiff then goes back out and enforces whatever the judge decided.

Now notice what that separation buys you. If you want to challenge the law, you go to the legislature, not the courtroom. The law is written down; lawyers can argue about it; it can be amended; every change is recorded in the statute books. You do not have to retrain every bailiff in the country every time the law changes. You do not have to trust that each bailiff is silently applying the same interpretation. The judge is the single place where the rules are applied, and the rules themselves are separate from the judge — they live in the books.

Policy-as-code is that court system for your software. Your application services are the bailiffs. They gather the facts — who is asking, what they want, what object is involved, what time it is, what their attributes say. They send those facts to the judge — the Policy Decision Point, PDP — and wait for a verdict. The PDP evaluates the facts against the policy, which is a file (or set of files) you wrote, committed to source control, reviewed in a pull request, and tested in CI. The PDP returns allow or deny. The service enforces it and moves on.

What you have traded is this: instead of authorization logic scattered through every handler, every middleware, every data-layer function — each written slightly differently, each carrying its author's idiosyncratic assumptions — you have one place where the rules live and are expressed uniformly. Every reader of the policy file sees the same rules. Every test exercises the same rules. Every change shows up in the diff.

---

## What's Actually Happening

### The two roles: PDP and PEP

**Policy Decision Point (PDP):** The component that receives a structured authorization query — typically: who is the subject, what action are they attempting, on which resource, in what context — and returns a decision. The PDP knows nothing about HTTP; it does not enforce anything; it only answers the question. Its inputs are a set of attributes and relationships. Its output is allow or deny (and optionally, the reasons).

**Policy Enforcement Point (PEP):** The component that lives inside or adjacent to your application code. The PEP is responsible for three things and only three things: (1) gathering the inputs the PDP needs, (2) asking the PDP, and (3) acting on the answer. If the PDP says deny, the PEP returns 403. If the PDP is unreachable and your system is fail-closed, the PEP returns 403. The PEP does not contain logic about whether an action is permitted; it contains logic about how to ask.

The split matters because the two concerns have different rates of change and different audiences. Policy changes (who can do what under which conditions) are a business and security concern; they should be reviewable by security engineers, audited, tested. Enforcement changes (how to route a request, what HTTP status to return) are a software engineering concern. When you mix them, both suffer: security reviewers cannot easily read the policy, and engineers cannot easily refactor enforcement.

```mermaid
sequenceDiagram
    participant Client
    participant PEP as PEP (application)
    participant PDP as PDP (policy engine)
    Client->>PEP: request (action, resource)
    PEP->>PEP: gather subject/resource/env attributes
    PEP->>PDP: evaluate(context)
    PDP->>PDP: apply policy rules
    PDP-->>PEP: allow / deny
    alt allow
        PEP-->>Client: proceed with action
    else deny
        PEP-->>Client: 403 Forbidden
    end
```

**The PEP gathers facts and enforces; the PDP only decides — neither side does the other's job.**

### What the PEP gathers

Before the PEP can ask the PDP, it must assemble the authorization context. This is where most of the real complexity lives. A typical context object contains:

- **Subject attributes:** the caller's user ID, their roles or group memberships, their tenant, their account tier, any special grants. These often come from the validated access token, but some may require a database lookup.
- **Resource attributes:** the type and identifier of the object being acted on, the owner, the tenant it belongs to, its current state (published vs draft, active vs archived), its classification.
- **Action:** a normalized verb, usually in the form `verb:resource-type` — for example `document:update` or `invoice:delete`.
- **Environment attributes:** the current time, the caller's IP, whether the request came over an internal network, whether the system is in maintenance mode, whether the requesting device is managed.

Not all of these are needed for every decision. Part of the design work is deciding which attributes matter for a given policy, and making sure those attributes are cheap to retrieve.

### Policy as a versioned, testable artifact

A policy expressed as code looks something like this (in Rego-style pseudocode — the real syntax of OPA Rego and Amazon Cedar differ in detail, but the structure is similar):

```
# policy: documents
# Governs who may read, update, and delete documents.

allow if {
    input.action == "document:read"
    is_member_of_tenant(input.subject, input.resource.tenant_id)
    input.resource.visibility == "internal"
}

allow if {
    input.action == "document:read"
    input.resource.visibility == "public"
}

allow if {
    input.action == "document:update"
    input.subject.role == "editor"
    is_member_of_tenant(input.subject, input.resource.tenant_id)
    not input.resource.archived
}

allow if {
    input.action == "document:delete"
    input.subject.role == "admin"
    is_member_of_tenant(input.subject, input.resource.tenant_id)
}

# helper
is_member_of_tenant(subject, tenant_id) if {
    subject.tenant_id == tenant_id
}
```

This is a file. It lives in your repository. It gets committed, reviewed, merged, tagged, deployed. When a security engineer asks "who can delete documents?", they read this file — they do not need to grep through ten services. When a policy changes, the diff shows exactly what changed. When a bug report says "user X could read a document they should not have been able to read", you look at the allow rules and reconstruct what attributes must have been present for that to be true.

### The spectrum from inline ifs to centralized PDP

Policy-as-code is not a single switch you flip. It is a spectrum:

**Stage 1 — Inline if-statements.** Authorization logic lives directly in request handlers. `if user.role == "admin" or user.id == doc.owner_id: ...`. No separation, no tests, no auditability. Changes require finding and editing every relevant handler.

**Stage 2 — Shared authorization module.** Logic is extracted into a shared function or class: `authz.can(user, "document:update", doc)`. The rules are centralized in one file but still deployed with the application. Better, but still no policy language, no CI testing of the rules alone, and still redeployed with the app.

**Stage 3 — Embedded policy engine.** A policy engine (OPA as a library, Cedar as a library) runs inside the process. The policy is loaded as a file at startup, or hot-reloaded from a bundle. Decisions are evaluated in-process with no network hop. The policy can be tested independently with the engine's own test runner.

**Stage 4 — Centralized PDP service.** The policy engine runs as a separate service. Your application services send HTTP or gRPC requests to the PDP. All decisions flow through one system, which means consistent auditing, consistent policy deployment, and a single place to update rules. The cost is a network dependency on every authorization decision.

Most mature systems end up at stage 3 or 4, sometimes with a hybrid: an embedded engine that syncs its policy bundle from a central store, giving you low-latency decisions with centralized policy management.

```mermaid
flowchart TD
    S1["Stage 1: Inline if-statements<br/>No separation, no tests"] --> S2["Stage 2: Shared authorization module<br/>Centralized logic, still bundled with app"]
    S2 --> S3["Stage 3: Embedded policy engine<br/>In-process, testable, no network hop"]
    S3 --> S4["Stage 4: Centralized PDP service<br/>Consistent, auditable, network dependency"]
```

**Policy-as-code maturity is a spectrum from scattered ifs to a fully centralized decision service, not a single switch.**

### The centralized vs embedded tradeoff in detail

**Centralized PDP service — the case for it:**

- Every decision in every service is made against the same policy version at the same time. You cannot have two services running different versions of the rules because one team deployed before the other.
- The audit log is complete. If every decision flows through one place, you can log every decision in one place.
- Policy deployment is decoupled from application deployment. You can ship a policy change without redeploying any application.
- Security teams can own and operate the PDP without touching application code.

**Centralized PDP service — the costs:**

- Every authorization decision adds a network hop. For a service that makes 10 authorization decisions per request, that is 10 network calls per request. Latency matters.
- The PDP is a new dependency in your critical path. If the PDP is down and you are fail-closed, your entire application stops being able to serve authorized requests.
- The PEP must send all the context the PDP needs. If the PDP needs resource attributes (the document's owner, its tenant, its state), and those attributes live in a database the PDP does not have access to, the PEP must fetch them and send them. This can cause N+1-style attribute lookups.

**Embedded policy engine — the case for it:**

- Decisions are made in-process. No network hop, no dependency on a remote service, no SPOF.
- Works fine in environments where a network call per request is unacceptable (very tight latency budgets, edge functions, mobile SDKs).

**Embedded policy engine — the costs:**

- Policy bundles must be synced to every instance. If you have 200 instances of a service, a policy update must propagate to all 200. Until propagation completes, different instances may be running different policy versions.
- Audit logging is harder — you have to collect logs from every instance and aggregate them.
- Each team is responsible for keeping their embedded engine version and policy bundle current.

**The hybrid:** Many systems use an embedded engine that pulls its policy bundle from a central bundle server (OPA's bundle API pattern is an example of this structure). The decision evaluation is local and fast; the policy source of truth is centralized; the bundle server is not in the hot path for individual decisions, only for periodic syncs. This is often the right answer for high-traffic production systems.

| | Centralized PDP service | Embedded policy engine |
|---|---|---|
| Consistency | Same policy version everywhere | Risk of version drift across instances |
| Latency | Network hop per decision | In-process, no hop |
| Availability | New critical-path dependency | No single point of failure from the PDP |
| Audit logging | Naturally centralized | Must aggregate logs from every instance |
| Deployment | Decoupled from application deploys | Coupled to bundle sync propagation |

**Centralized buys consistency and audit at the cost of latency and a critical-path dependency; embedded buys speed at the cost of drift risk.**

### Feeding the PDP without killing your database

The hardest practical problem in policy-as-code is not writing the policy language — it is getting the right attributes to the PDP cheaply. A decision about whether a user can update a document might require knowing: the user's roles (from the identity store), the document's owner and tenant (from the document store), the user's subscription tier (from the billing system), and whether the document is archived (from the document store). If the PEP has to make four separate calls to gather these attributes before every decision, you have traded scattered if-statements for a distributed data-gathering bottleneck.

Practical mitigations:

- **Embed stable attributes in the token.** User roles, tenant ID, and subscription tier change rarely. Embedding them in a short-lived access token means the PEP already has them from the request — no lookup needed. (The tradeoff: token staleness, covered in rung 4.)
- **Enrich at the PEP, not the PDP.** The PEP knows the context of the request (it has the HTTP request, it can call the data layer once). Fetch resource attributes once in the PEP, include them in the context object sent to the PDP. The PDP should not be making outbound data calls during decision evaluation.
- **Cache resource attributes aggressively where safe.** If the document's tenant and archived state rarely change, a short TTL cache in the PEP layer can eliminate most lookups.
- **Design policies around attributes you already have.** Before writing a policy that requires a new data lookup, ask whether the policy can be expressed with attributes already present in the token or available from the in-flight request.

### The payoff

When authorization logic lives in policy files:

- A security review of "who can do what" is a code review of the policy files. It fits in a pull request. It can be reviewed by people who cannot read Go or Java but can read a declarative policy language.
- Tests for the policy are first-class. Both OPA and Cedar have test frameworks — you write allow/deny/edge cases as test files, and they run in CI. A policy change that breaks an existing test fails the build before it ships.
- Rollback is a git revert and a redeploy. You do not have to search for the authorization change across ten microservices.
- Explainability improves. Some policy engines can return not just the decision but the evaluation trace — which rule matched, which condition was true, which was false. This turns "why was I denied?" into an answerable question.

---

## The Workflow (copy this)

**Goal:** Extract one real authorization rule from your application, express it as a policy artifact, separate the decision from the enforcement call site, write three tests, and make a documented deployment-mode choice.

**Step 1: Pick one rule that currently lives as code.**

Find an existing authorization check in your application — ideally one that is non-trivial (not just "is the user logged in?"). It should involve at least subject attributes, an action, and resource attributes. Write down in plain English what the rule currently does.

Example: "A user with the editor role who belongs to the same tenant as the document, and where the document is not archived, may update the document."

**Step 2: Identify all the inputs the rule needs.**

List every attribute the rule must inspect to reach a decision. Categorize each as: (a) already in the access token, (b) available from the request path/body, (c) requires a database lookup.

For any attribute in category (c), decide now: will the PEP fetch it and pass it in, or can the rule be reformulated to not need it?

**Step 3: Write the policy artifact.**

Create a standalone file. Give it a comment header with: what domain it governs, the date, and the author. Express each allow case as a separate, named rule. Use helpers for repeated logic. Do not call databases or external services from inside the policy — the policy only inspects the inputs it is given.

**Step 4: Write the enforcement call site (PEP).**

Refactor the original check to: gather the context object, call the policy engine (or the PDP service), and act on the result. The call site should contain no authorization logic — only gathering, asking, and enforcing.

```
// PEP pseudocode
func handleUpdateDocument(req, user, doc) {
    ctx = {
        subject: {
            id: user.id,
            role: user.role,
            tenant_id: user.tenant_id
        },
        action: "document:update",
        resource: {
            id: doc.id,
            tenant_id: doc.tenant_id,
            archived: doc.archived
        }
    }

    decision = pdp.evaluate("documents", ctx)

    if decision != "allow" {
        return 403
    }

    // proceed with update
}
```

**Step 5: Write three tests.**

For each test, specify the full input context and the expected decision. You want:

- **The happy path:** the canonical allow case with all conditions met.
- **A canonical deny:** one required condition is false (wrong tenant, wrong role, or archived document).
- **An edge case:** something subtle — a user who has the right role but is in a different tenant, or a document that is both public and archived (does public override archived?).

Write these as test files in whatever format your chosen policy engine supports, or as a structured YAML/JSON fixture if you are building a lightweight harness.

**Step 6: Make the deployment-mode decision.**

Write one paragraph (literally, for your team's documentation) answering: should this policy be evaluated in an embedded engine, a centralized PDP service, or a hybrid? The paragraph should name: your latency budget, the volume of decisions per second, whether your team needs centralized audit logs, how many services need to enforce this policy, and what your tolerance for per-instance bundle drift is.

---

## Produce the Artifact

```
# ─────────────────────────────────────────────────────────
# Policy: documents
# Domain: document read, update, delete
# Governs: which subjects may perform which actions on documents
# ─────────────────────────────────────────────────────────

# --- Allow rules ---

# Any authenticated user may read a public document.
allow if {
    input.action == "document:read"
    input.resource.visibility == "public"
}

# Tenant members may read internal documents within their tenant.
allow if {
    input.action == "document:read"
    input.resource.visibility == "internal"
    same_tenant(input.subject, input.resource)
}

# Editors within the same tenant may update non-archived documents.
allow if {
    input.action == "document:update"
    input.subject.role == "editor"
    same_tenant(input.subject, input.resource)
    not input.resource.archived
}

# Admins within the same tenant may delete documents.
allow if {
    input.action == "document:delete"
    input.subject.role == "admin"
    same_tenant(input.subject, input.resource)
}

# --- Helpers ---

same_tenant(subject, resource) if {
    subject.tenant_id == resource.tenant_id
}


# ─────────────────────────────────────────────────────────
# Tests
# ─────────────────────────────────────────────────────────

# Test 1 — ALLOW: editor updates a non-archived document in the same tenant
test_allow_editor_update {
    allow with input as {
        "action": "document:update",
        "subject": { "role": "editor", "tenant_id": "tenant-A" },
        "resource": { "tenant_id": "tenant-A", "archived": false }
    }
}

# Test 2 — DENY: editor cannot update an archived document
test_deny_editor_update_archived {
    not allow with input as {
        "action": "document:update",
        "subject": { "role": "editor", "tenant_id": "tenant-A" },
        "resource": { "tenant_id": "tenant-A", "archived": true }
    }
}

# Test 3 — EDGE: editor in tenant-A cannot update a document owned by tenant-B
test_deny_cross_tenant_update {
    not allow with input as {
        "action": "document:update",
        "subject": { "role": "editor", "tenant_id": "tenant-A" },
        "resource": { "tenant_id": "tenant-B", "archived": false }
    }
}


# ─────────────────────────────────────────────────────────
# Deployment-mode decision (document inline)
# ─────────────────────────────────────────────────────────

# CHOICE: Embedded engine with centralized bundle server.
#
# Rationale: Our document service handles ~5,000 requests/sec at peak.
# A synchronous call to a centralized PDP service on every request would
# add ~2-4ms of network latency and introduce a hard dependency on the
# PDP's availability. Instead, we run an embedded policy engine in each
# instance, syncing the policy bundle from the bundle server every 30
# seconds. This gives sub-millisecond decision latency with no remote
# call in the hot path. Bundle drift window (30s) is acceptable given our
# SLA. For audit logging, each instance emits decision logs to our
# centralized log aggregator. Policies are owned and deployed by the
# security team via the bundle server, decoupled from application deploys.
```

---

## Pitfalls

**Pitfall 1: The PEP that asks but does not enforce.**
The most dangerous failure mode in policy-as-code adoption is a PEP that calls the PDP, receives a deny, logs it — and then proceeds anyway. This happens during migrations when teams add the PDP call alongside existing logic, intend to "flip the switch later", and never do. Or it happens when a developer catches the PDP call in a try/catch and swallows the error, allowing the request to pass. The tell: your audit logs show deny decisions for requests that clearly succeeded. Fix: enforce as the very next line after the decision. Make enforcement unconditional on the success of the PDP call — if the call fails and you are fail-closed, deny. Never wrap the enforcement in a "best effort" or "non-blocking" call.

**Pitfall 2: Fail-open on PDP error.**
When the PDP is unreachable — network partition, sidecar crash, timeout — the PEP must make a binary choice: deny all requests (fail-closed) or allow them through (fail-open). Fail-open feels safer for availability; it is catastrophic for security. A targeted attack can trigger a PDP outage or timeout to bypass authorization. The tell: your system is designed to "degrade gracefully" by skipping authorization checks under load. Fix: default to fail-closed. If availability under PDP outage is a genuine business requirement, design a narrow, explicit fallback — perhaps cached decisions for read-only operations with a short TTL — not a blanket allow.

**Pitfall 3: Policy that cannot get its data.**
You write an elegant policy that checks the user's manager's department before allowing a budget approval. You realize the PEP would need to make three database calls per request to supply that attribute, and the budget approval endpoint handles 200 requests/second. The policy is technically correct but operationally undeployable. The tell: your PEP's pre-decision data-gathering code is longer and more complex than the original authorization logic it replaced. Fix: design policies around attributes you already have or can cheaply supply. Push stable attributes into the token. If a policy genuinely requires expensive lookups, pre-fetch and cache in the PEP layer, not in the PDP.

**Pitfall 4: No tests, or tests that only cover the happy path.**
Writing a policy file and calling it "policy-as-code" without a test suite gives you the syntactic form without the safety. A policy with only happy-path tests will still silently break when someone adds a new allow rule that inadvertently grants access to a previously-denied case. The tell: your policy test files have more allow tests than deny tests. Fix: for every allow rule, write at least one test where a single condition is false and the result is deny. Write at least one cross-tenant test, at least one archived/inactive state test. Treat the deny cases as the critical invariants.

**Pitfall 5: Drift between embedded copies.**
In an embedded deployment, if one team pins their policy engine at an older version and another team adds a feature that depends on a newer policy construct, you now have two services running policies that cannot be evaluated the same way. The tell: the same policy file produces different results in two services that both claim to enforce it. Fix: treat the policy engine version as a shared dependency — version-pin it in a shared base image or dependency manifest, and gate upgrades on a cross-team test run. Treat policy bundles the same way: a bundle change should be validated against all consumers before deployment, not just the team that authored it.

**Pitfall 6: Treating policy-as-code as a silver bullet without the data plane.**
Policy-as-code solves the "where do the rules live?" problem. It does not automatically solve the "does the rule have the right data?" problem. You can have a perfectly written, thoroughly tested policy that nonetheless makes wrong decisions because the attributes it receives are stale (the user's role was updated 10 minutes ago but the token still has the old role), incomplete (the PEP forgot to fetch the resource's tenant_id), or fabricated by a malicious client (the PEP trusted a client-supplied resource attribute instead of fetching it from the database). The tell: your policy tests all pass but production access decisions are wrong. Fix: identify every attribute in your policy and trace its provenance in the PEP: where does it come from, who can forge it, how fresh is it. Treat the data plane with the same rigor as the policy itself.

---

## Terms Used

- **Policy Decision Point (PDP):** The component that evaluates authorization inputs against policy rules and returns allow or deny. Contains no application logic — only rule evaluation.

- **Policy Enforcement Point (PEP):** The component in application code that gathers authorization context, calls the PDP, and enforces the decision. Contains no authorization logic — only gathering, asking, and enforcing.

- **Decision/enforcement split:** The architectural separation between the component that decides (PDP) and the component that acts on the decision (PEP). The core idea of policy-as-code.

- **Policy-as-code:** Expressing authorization rules as versioned, reviewable, testable source files rather than as inline application logic. Enables treating authorization policy with the same rigor as software — diffs, review, testing, rollback.

- **Rego:** The policy language used by Open Policy Agent (OPA). A declarative, logic-based language for expressing authorization and configuration policies as rules that reason over structured input documents.

- **OPA (Open Policy Agent):** An open-source, general-purpose policy engine. Evaluates Rego policies against JSON input and returns structured output. Can be run as a sidecar, as a library, or as a standalone service.

- **Cedar:** A policy language developed by Amazon for fine-grained authorization. Designed around explicit allow/deny policies over entities, actions, and resources with a strong formal model.

- **Centralized authorization:** A deployment pattern where a single PDP service (or cluster) handles all authorization decisions across all application services. Ensures policy consistency and centralized audit; adds network latency and a critical dependency.

- **Embedded authorization:** A deployment pattern where the policy engine runs inside each application process or as a sidecar on each instance. Provides low-latency, no-network-hop decisions; requires bundle synchronization across instances.

- **Sidecar:** A secondary process running alongside the main application process, often used in service mesh architectures. An embedded policy engine deployed as a sidecar provides local-to-the-host decision evaluation without being in-process with the application.

- **Fail-open:** A failure mode where, when the authorization system is unavailable, requests are allowed through by default. Prioritizes availability over security — generally the wrong default for authorization.

- **Fail-closed:** A failure mode where, when the authorization system is unavailable, requests are denied by default. Prioritizes security over availability — the correct default for authorization systems.

- **Policy testing:** Writing explicit test cases (allow/deny/edge) that exercise the policy rules in isolation, runnable in CI. The mechanism that makes policy-as-code meaningfully safer than inline authorization logic.

- **CI gate:** A check in a continuous integration pipeline that must pass before a change is merged or deployed. Policy tests run as a CI gate ensure that no policy change ships without the test suite confirming expected behavior.

- **Subject:** The entity requesting an action — typically a user, a service account, or an API client. Carries attributes (role, tenant, tier) that policies reason about.

- **Resource:** The object being acted upon — a document, an invoice, a record. Carries attributes (owner, tenant, state) that policies reason about.

- **Action:** The operation being requested, expressed as a normalized identifier (e.g., `document:update`). The PDP checks whether the subject may perform this action on this resource.

- **Attribute:** A property of a subject, resource, action, or environment used as input to a policy decision. The raw material that ABAC and policy-as-code reason over.

- **Environment attribute:** A property of the external context — current time, request IP, network zone, maintenance mode — rather than of the subject or resource.

- **ABAC (Attribute-Based Access Control):** An authorization model where decisions are computed from attributes of subject, resource, action, and environment rather than from static role assignments. Policy-as-code is the natural expression of ABAC at scale.

- **Authorization:** The process of determining whether an authenticated subject is permitted to perform a specific action on a specific resource. Distinct from authentication (which establishes identity).

- **Auditability:** The property of a system where access decisions can be reviewed after the fact — what was decided, when, based on what inputs, under which policy version.

- **Explainable decision:** An authorization decision for which the system can state which rules matched, which conditions were evaluated, and why the outcome was allow or deny. Policy engines with evaluation tracing enable this.

- **Audit log:** A tamper-evident record of authorization decisions (and optionally, the inputs and rule matches that produced them). Central to compliance and incident investigation.

- **Fail-open:** (see above)

- **Fail-closed:** (see above)

- **Trusted state:** Attributes and data fetched by the server from authoritative sources (the database, the token signed by the identity provider). Contrasted with untrusted input (anything supplied by the client without server-side verification).

- **Untrusted input:** Data originating from the client that has not been verified by the server. PEPs must never pass untrusted input directly to the PDP as resource or subject attributes without first verifying them server-side.

- **Multi-tenancy:** A deployment model where a single application instance serves multiple isolated customers (tenants). Authorization must ensure tenant isolation — a user in tenant A cannot access tenant B's resources.

- **Tenant:** A single organizational customer in a multi-tenant system. Resources and users are scoped to a tenant; the tenant boundary is an authorization boundary.

- **403 Forbidden:** The HTTP status code returned when the server understands the request but the authorization check denies it. (401 means unauthenticated; 403 means authenticated but not authorized.)

- **Least privilege:** The principle that a subject should be granted only the permissions required to accomplish the task at hand — no more. Policy-as-code makes least-privilege policies expressible and verifiable.

---

## Going deeper

**Read:**
- OPA's documentation on the bundle API (the mechanism for distributing policy bundles to embedded engines) describes the sync model and the tradeoffs in production deployments. The OPA docs also cover the decision log API, which is the basis for centralized audit logging from embedded deployments.
- Amazon's public writing on Cedar describes the formal model behind the language and the design goals around auditability and correctness proofs.
- The NIST guidelines on attribute-based access control (NIST SP 800-162) give a formal vocabulary for the concepts in this lesson and are useful background for the architecture decisions in rung 10.

**Practice:**
- Take one real endpoint in a project you own. Write down the authorization logic as it currently exists in plain English. Then express the same logic as a policy artifact with at least three tests. Even if you never deploy a policy engine, the exercise of making the rules explicit and testable will surface ambiguities and gaps.
- Write a PEP stub that assembles a context object for one request type. Trace every attribute back to its source: token, database, request body. Mark each one trusted or potentially-forgeable.
- Run OPA's test runner (`opa test`) against a simple policy file locally. The feedback loop — write a rule, write a test, see it pass — is the fastest way to understand what the policy language can and cannot express.

**Bridge to rung 10:**
With the decision externalized and the policy testable, you have solved the "where do the rules live?" problem. The next and final question is larger: given your domain's actual shape — your mix of role hierarchies, resource relationships, team structures, and compliance requirements — which authorization model fits? RBAC is simple but breaks under fine-grained conditions. ABAC is expressive but can become opaque. ReBAC (relationship-based access control, in the style of Google Zanzibar) models graph-like ownership and delegation naturally. And across all models, the system must be auditable end-to-end: every access decision traceable, every policy change reviewable, every grant explainable to a compliance auditor. Rung 10 covers how to make that choice and how to build for it.
