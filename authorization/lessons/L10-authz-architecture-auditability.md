# Rung 10 — Authorization Architecture: Model Fit and Auditability

> **Authorization isn't a per-endpoint feature**: it's an architecture you can explain to an auditor and to the next engineer — coherent, testable, and built for the day something goes wrong.

**Tier:** Master  ·  **Lesson handle:** A one-page authorization architecture for a real system: RBAC/ABAC/ReBAC chosen per concern by domain shape, an explainable audit-log entry for a decision, least-privilege/separation-of-duties/break-glass enforcement, and one deploy-gating policy test.

---

## Intuition

Picture a large building — a hospital, a government office, a financial institution. It has hundreds of doors. When that building was first designed, a security architect sat down and thought about the entire access model before a single lock was installed.

They did not walk from room to room and ask "who should be able to open this door?" and then bolt a different kind of lock onto each one. That would produce a nightmare: a hundred incompatible lock vendors, no one who understood the whole picture, and no way to answer the question "who currently has access to the pharmacy?" without physically checking fifty doors.

Instead the architect designed a *system*. Some doors open based on your job title — nurses can enter any patient room, doctors any operating theatre. That is a role-based model: your credential reflects your function. Other doors require context: the blood-draw suite only opens during a shift window and only if you have an active patient assignment. That is an attribute-based model: the environment and relationships matter, not just who you are. And a few doors reflect a graph of relationships: the records room is accessible to a physician if *any* of their current patients' files are stored there, and to the floor supervisor because the supervisor has access to everything the department head delegates, and so on. That is a relationship-based model: access flows down an object graph.

Every door in the building produces a tamper-evident log entry: *who opened it, when, under what credential, and — crucially — why the system permitted it.* Not just a fact but a reason. The security desk can pull up any entry and tell an investigator: "Dr. Lee entered the drug cabinet at 02:14 because she holds the on-call surgeon role, which carries the controlled-substances permission, and no time-of-day restriction applies to on-call staff." That sentence is the explainable decision.

The building also has emergency protocols. If the power dies, certain master keys can open anything — but the use of those keys triggers an immediate page to the security director. No one uses a master key quietly. And no single person can complete a high-risk act alone: dispensing a controlled substance requires both the prescribing physician *and* a pharmacist signature. That is separation of duties, not a bureaucratic annoyance but an architectural invariant.

The whole design was written down, reviewed, tested against scenarios, and stored where future architects can read it. When the IT team wants to add a new wing, they consult the design and extend it consistently — they do not invent a new lock paradigm for the new corridor.

That is what a mature authorization architecture looks like. Your job on this rung is to design the equivalent for a software system.

---

## What's actually happening

### The three models and the domains they fit

After nine rungs you have seen three authorization models in detail. The master-level move is not picking one and applying it everywhere. It is recognizing which domain *shape* each model is optimized for and then mapping your system's concerns accordingly.

**RBAC fits flat, job-function capability.** When access is fundamentally about *what kind of user you are in the organization* — your job title, your department, your clearance tier — RBAC is clean, auditable, and easy to explain. The set of roles is small and stable. The permissions attached to each role are enumerable. An auditor can print the role-permission matrix and sign off on it. RBAC breaks down when you need fine-grained conditions ("only during business hours," "only for records you personally created") or when the same logical permission means different things for different objects.

**ABAC fits runtime conditions and contextual policy.** When the right answer to "can this subject do this action?" depends on factors that cannot be captured in a static role assignment — the current time, the sensitivity classification of the resource, the geographic location of the request, the state of the user's account — you need to evaluate attributes at decision time. ABAC policies express conditions: `subject.clearance >= resource.classification AND environment.time WITHIN resource.access_window`. The payoff is expressiveness. The cost is that policies become harder to audit by inspection: you cannot print a matrix, you have to enumerate policy rules and trace them through attribute combinations. Auditability requires that every decision records not just the verdict but *which attributes were evaluated and what values they held*.

**ReBAC fits object graphs and sharing hierarchies.** When the question is fundamentally "does this user have a path through the object graph to this resource?" — a user can edit a document because they own the folder, or because someone shared the folder with a group they belong to, or because their organization has a top-level grant that flows downward — RBAC and ABAC become unwieldy. You would need to mint a new role for every sharing relationship, or write ABAC policies that must traverse the graph at evaluation time and reconstruct the path themselves. Zanzibar-style ReBAC makes the graph explicit: relationships are stored as tuples (`folder:X#parent > doc:Y`, `group:eng#member > user:alice`), and the check is a graph reachability question. The tradeoff is that the relationship store itself becomes critical infrastructure: it must be consistent, fast, and correct. Access reviews require graph traversal tooling, not just a permission matrix.

### Real systems blend models — deliberately, not accidentally

A production system almost always needs more than one model. The failure mode is *accidental blending*: RBAC is used for most things, someone adds an ABAC-style condition directly into an endpoint handler because the role system could not express it, and a ReBAC check is hard-coded into a sharing service with no relation to anything else. Now you have three incompatible paradigms with no unified view of who can do what and why.

The architect's job is *deliberate blending*. You name, explicitly, which model governs which concern:

- "Admin console permissions are RBAC: roles map to job functions, managed in the identity provider."
- "Document visibility within a workspace is ReBAC: share relationships are stored in the relationship store and checked via the PDP."
- "Export and high-risk operations are ABAC overlays: we additionally require that the request comes from a trusted network range and that the user's MFA assertion is fresh."

Each model has a designated enforcement path through the PDP. The PEP at each enforcement point knows which model to invoke. Decisions from all three models are written to the same audit log with the same structured format.

```mermaid
flowchart TD
    A["Admin console actions"] -->|RBAC| PDP["Unified PDP"]
    B["Document sharing"] -->|ReBAC| PDP
    C["Data export"] -->|"RBAC + ABAC overlay"| PDP
    PDP --> D["Single structured audit log"]
```
**Every concern keeps its own model but routes through one PDP, so every decision lands in the same audit trail.**

### Auditability designed in

Auditability is not a feature you add after the authorization system is built. It is a constraint that shapes the design from the start. It has three components.

**Explainable decisions.** Every authorization decision — allow or deny — should be reconstructable as a human-readable sentence. "Allowed: user alice has role `document-editor` which grants `document:write`; resource is owned by alice's organization; no ABAC restriction applies at this time." The structured log entry encodes the subject identifier, the resource identifier, the action, the verdict, the timestamp, the decision reason (which policy rule or role grant applied), and the attributes evaluated. If any of those fields are absent, a future investigator cannot explain the decision without re-running the query with historical data — which may not be possible.

**Logged grants and revokes.** Every change to the authorization model — a role assigned, a role removed, a relationship created, a policy deployed — is itself a log event. Not just the fact of the change but who made it, when, and under what authority. This is the authorization event log, distinct from the decision log. Together they form a complete record: you can reconstruct who had what access at any point in time.

**Periodic access review.** Standing access accumulates. A user gets a temporary elevated role for a project, the project ends, the role stays. A service account gets a broad permission to unblock a launch, the launch passes, the permission stays. An access review process — scheduled, not ad hoc — produces a list of current grants and asks designated owners to certify or revoke each one. This is certification. Without it, least privilege degrades over time regardless of how carefully the initial grants were made.

### Durable principles

These four principles appear at every rung of the ladder. On this rung you are not learning what they mean — you are designing a system that makes them *structural* rather than advisory.

**Least privilege.** Grant the minimum permissions needed to perform the task. This is only enforceable as a structural property if you have a mechanism to enumerate what is needed (the task's permission requirements), compare it to what is granted, and flag or block the excess. In practice this means: roles are defined by the permissions they need, not by the permissions someone thought were convenient; service accounts have scoped credentials, not admin tokens; temporary elevated access has a TTL and an expiry mechanism.

**Separation of duties.** No single principal can unilaterally complete a sensitive transaction. A financial transfer requires approval from someone other than the initiator. A production deployment requires a second sign-off. A user account deletion requires both the requesting admin and a secondary review. This is enforced architecturally, not by policy wording: the workflow system holds the operation in a pending state until the required second principal authorizes it. The authorization check at completion time verifies that the approver is a *different* principal from the initiator and holds the required approval role.

**Break-glass access.** Some situations require emergency elevation that bypasses normal policy: an outage, a security incident, a critical customer escalation. The break-glass mechanism grants elevated access — but it does so *loudly*. It creates an immediate alert. It logs every action taken during the elevated session. It has an automatic expiry. It is reviewed post hoc. The design of break-glass is: always available, never quiet, always reviewed. The failure mode is break-glass that is used routinely because normal access paths are too slow — that means your normal access model is too restrictive, not that break-glass should be normalized.

**Grant/revoke lifecycle.** Access has a lifecycle: it is requested, approved, provisioned, used, reviewed, and revoked. The revoke step is as important as the grant step. Revoke paths must be as reliable as grant paths. Automated provisioning without automated revocation produces access drift. Every grant should carry a maximum TTL; standing grants with no expiry are a liability.

### Policy tests in CI

Policy-as-code (rung 9) introduced the idea of expressing authorization rules as versioned, testable code. The architectural consequence is that your CI pipeline must gate deployments on policy test results. A policy change that silently widens access — grants a permission it should not, removes a denial condition — must fail the build before it reaches production.

The test suite covers: known-allow cases (this principal with these attributes on this resource must get ALLOW); known-deny cases (this principal must be denied); boundary cases (the edge of a condition: the expiry window, the exact permission needed); and regression cases (rules that were previously wrong and were fixed — never let them regress).

The deploy gate is not optional. Without it, every policy change is a manual inspection exercise. With it, policy change is as safe as code change — reviewable, testable, rollbackable.

### The spectrum: from ad-hoc to unified

Most systems start with ad-hoc authorization: a condition here, a role check there, a hard-coded user ID somewhere. They progress toward a single model applied consistently. The final stage is a *deliberately blended model* with a unified decision layer — a PDP that speaks all three model languages — and a single audit trail that covers every decision regardless of which model produced it.

The spectrum is:

1. **Ad-hoc:** Authorization logic scattered across handlers. No shared model, no audit, no tests.
2. **Single model everywhere:** RBAC or ABAC applied consistently, with a central enforcement point and basic logging.
3. **Deliberate blend:** Multiple models, each handling the domain shape it fits, all routing through a unified PDP, all writing to the same structured audit log, all gated by CI policy tests.

The architect's job is to know where on this spectrum the system currently sits and to have a coherent path to where it needs to be.

### Decision criteria: choosing models by domain shape

When you sit down to architect a system's authorization layer, you are answering a set of diagnostic questions:

- **Is access primarily about job function or organizational role?** If yes, start with RBAC for that concern.
- **Are there runtime conditions — time windows, classification levels, geographic constraints, account state — that affect access?** If yes, layer ABAC for those conditions.
- **Does access need to flow through an object hierarchy or sharing graph?** If yes, ReBAC is the right model for that concern.
- **Can you enumerate the full set of roles in a matrix an auditor can sign?** If the matrix is unmanageably large (role explosion), RBAC is being misused as a proxy for attribute logic — move those cases to ABAC.
- **Are you storing one role-per-resource-instance?** That is a sign you are simulating ReBAC with RBAC — extract the relationships into a proper relationship store.
- **Is the complexity of your ABAC policies making decisions unexplainable?** Factor out the object-graph portions into a ReBAC component with explicit relationship tuples.

```mermaid
flowchart TD
    Start["New authorization concern"] --> Q1{"Primarily about job<br/>function or org role?"}
    Q1 -->|Yes| RBAC["RBAC"]
    Q1 -->|No| Q2{"Depends on runtime conditions:<br/>time, location, classification,<br/>account state?"}
    Q2 -->|Yes| ABAC["ABAC"]
    Q2 -->|No| Q3{"Access flows through an<br/>object graph or sharing<br/>hierarchy?"}
    Q3 -->|Yes| ReBAC["ReBAC"]
```
**The three diagnostic questions, in order, are what actually pick the model — not preference.**

The output of this analysis is not a single choice — it is a map: "concern X uses model Y, enforced at PEP Z, decided by PDP component W."

---

## The workflow (copy this)

**Step 1 — Inventory the concerns.**
List the distinct authorization concerns in your system. Examples: "admin console actions," "document read/write within a workspace," "export of sensitive data," "service-to-service calls," "user account management." Each concern may have a different domain shape. Do not assume one model.

**Step 2 — Diagnose the domain shape of each concern.**
For each concern, answer: Is this primarily about job function (role)? Does it require runtime conditions (attributes)? Does access flow through an object graph (relationships)? Use the diagnostic questions above. Assign a primary model — RBAC, ABAC, or ReBAC — to each concern. Note any overlays (e.g., "RBAC primary, ABAC overlay for time-of-day restriction").

**Step 3 — Design the unified decision layer.**
Decide how the PDP will be structured. Will it be a single policy engine that handles all three models? Or three specialized components behind a routing layer? Either is valid; what matters is that all decisions flow through a single audit path. Specify: where the PDP runs, what inputs it receives (subject attributes, resource attributes, action, environment), and what output it produces (allow/deny + reason).

**Step 4 — Design the explainable audit log entry.**
Draft a structured schema for a single decision log entry. It must include at minimum: timestamp, subject identifier, resource identifier, action, verdict (allow/deny), decision reason (which rule/role/relationship applied), and the key attributes evaluated. Write a prose sentence that the entry can be rendered into for human-readable audit review.

**Step 5 — Specify least-privilege, separation-of-duties, and break-glass.**
For each sensitive operation in your system: What is the minimum permission required? Which operations require two distinct principals (SoD)? Which operations have a break-glass path, and what are its alert, expiry, and review requirements?

**Step 6 — Write one deploy-gating policy test.**
Identify the single highest-risk policy rule in your system — the one whose unintended widening would be most damaging. Write a test case: subject attributes, resource attributes, action, expected verdict. This test lives in your CI pipeline and blocks deployment if it fails.

**Step 7 — Write the one-page architecture document.**
Consolidate the outputs of steps 1–6 into a single document. This is your deliverable. It should be readable by a security auditor who has not worked on the system before.

---

## Produce the artifact

Below is the template for the one-page authorization architecture document. Fill every section; leave no section blank. A section that says "N/A" should explain *why* that concern does not apply.

```markdown
# Authorization Architecture — [System Name]
_Last reviewed: [date] · Owner: [team or person]_

---

## 1. Model Assignment by Concern

| Concern | Primary Model | Overlay / Notes | PEP Location | PDP Component |
|---------|--------------|-----------------|--------------|---------------|
| [e.g., Admin console] | RBAC | — | [e.g., API gateway middleware] | [e.g., Role evaluator] |
| [e.g., Doc visibility] | ReBAC | — | [e.g., Document service] | [e.g., Relationship store check] |
| [e.g., Data export] | ABAC overlay | Applied on top of RBAC | [e.g., Export handler] | [e.g., OPA policy] |
| ... | | | | |

_Rationale for each choice (2–3 sentences per row, or a separate section below):_

---

## 2. Audit Log Entry Schema

Every authorization decision MUST produce a log entry with the following fields:

```json
{
  "ts": "<ISO-8601 timestamp>",
  "subject": "<user or service identifier>",
  "subject_roles": ["<role1>", "..."],
  "resource": "<resource type>:<resource id>",
  "action": "<verb:resource-type>",
  "verdict": "allow | deny",
  "reason": "<human-readable explanation of why>",
  "policy_ref": "<policy rule id or role grant id that determined the outcome>",
  "attributes_evaluated": {
    "<key>": "<value at decision time>"
  },
  "request_id": "<correlation id>"
}
```

_Example rendered sentence:_
"Allowed: user alice (roles: document-editor) performed document:write on doc:123 because role document-editor grants document:write; no ABAC restriction applied; classification=internal, user clearance=internal."

---

## 3. Durable Principles Enforcement

### Least Privilege
- [How roles/permissions are scoped to minimum need]
- [How service account credentials are restricted]
- [TTL policy for temporary elevated grants]

### Separation of Duties
| Operation | Requires | Enforcer |
|-----------|----------|----------|
| [e.g., Financial transfer >$10k] | Initiator + separate approver with `finance:approve` | Workflow service holds state until second auth |
| [e.g., Production deploy] | Engineer + separate on-call lead sign-off | Deploy pipeline checks two distinct principals |

### Break-Glass
- **Mechanism:** [How elevated access is requested]
- **Alert:** [Who is notified immediately, by what channel]
- **Expiry:** [How long the elevation lasts; who can extend]
- **Post-hoc review:** [Who reviews break-glass usage and on what schedule]
- **Logging:** [Every action during an elevated session is tagged `break_glass: true` in the audit log]

### Access Review / Certification
- **Schedule:** [e.g., Quarterly]
- **Scope:** [Which roles and relationship grants are reviewed]
- **Process:** [Who certifies, what happens to uncertified grants]

---

## 4. Deploy-Gating Policy Test

**Rule being tested:** [Name and description of the highest-risk policy rule]

**Test case:**
```
subject:      { id: "test-user-1", roles: ["viewer"], clearance: "internal" }
resource:     { type: "document", id: "doc-001", classification: "confidential" }
action:       document:write
environment:  { time: "2026-01-15T14:00:00Z", network: "external" }
expected:     DENY
reason:       viewer role does not grant document:write; classification > clearance
```

**CI enforcement:** This test runs in [pipeline name] on every policy change. A FAIL blocks merge to main.

---

## 5. Grant / Revoke Lifecycle

- **Provisioning path:** [How access is requested and approved]
- **Revocation path:** [How access is removed; who can trigger; SLA]
- **Automated revocation:** [e.g., off-boarding hook removes all roles; TTL expiry on temporary grants]
- **Audit:** [Grant and revoke events written to authorization event log with approver identity]

---

## 6. Known Gaps and Open Questions

_List anything not yet resolved. A documented gap is better than a silent assumption._

- [ ] [e.g., Service-to-service authz not yet centralized — tracked in [ticket]]
- [ ] [e.g., ReBAC relationship store not yet consistent across regions — mitigation: ...]
```

---

## Pitfalls

**Pitfall 1: One model forced onto every concern.**
The tell: you are minting a new role for every resource instance ("project-123-editor", "project-124-editor") and the role count is growing unboundedly. Or you are writing ABAC policies that traverse object graphs because the ABAC engine was "already set up." Or your ReBAC relationship tuples are carrying attribute data because the relationship store was more familiar than the policy engine.
Fix: Audit your concerns against the domain-shape diagnostic. Name which model each concern actually fits. Refactor the mismatches. The cost of refactoring is always lower before the system scales than after.

**Pitfall 2: Logs that record the outcome but not the why.**
The tell: your audit log contains `user=alice action=write resource=doc:123 result=allow` and nothing else. When an auditor asks "why was alice allowed to write to that document?", you have no answer without querying the current state of the authorization model — which may have changed since the event.
Fix: Every log entry must capture the reason at decision time: which policy rule fired, which role grant applied, which relationship path was found, and the values of the attributes that were evaluated. The reason is a snapshot; the current model is not a substitute.

**Pitfall 3: Least privilege as a slogan with no enforcement.**
The tell: your security documentation says "we follow least privilege" but roles are defined by copying a senior engineer's permissions when onboarding a new one. Service accounts have admin tokens because it "was easier to set up." Temporary elevated access from six months ago is still active.
Fix: Make least privilege structural. Define roles by the specific permissions each job function requires, not by inheritance from existing users. Require justification and TTL for every elevated grant. Run access reviews on a schedule with mandatory certification.

**Pitfall 4: No separation of duties on high-stakes operations.**
The tell: a single engineer can push code to production, approve their own PR, and deploy it. A single finance user can initiate and approve a wire transfer. A single admin can create a user and assign them admin rights.
Fix: Identify the operations where unilateral action creates the most risk. For each one, specify that two distinct principals with distinct roles must participate. Enforce this in the workflow layer — the operation is not completable without the second authorization — not just in policy text.

**Pitfall 5: Break-glass with no audit.**
The tell: there is an "admin override" mechanism used during incidents. It bypasses normal policy. Nobody has reviewed the audit log for it in months, possibly because there isn't one.
Fix: Break-glass must never be quiet. Every use triggers an alert to at least two people. Every action taken during an elevated session is tagged in the audit log. Every use is reviewed post-hoc, within a defined SLA. If break-glass is being used frequently, that is a signal that the normal access model is too restrictive — fix the model, do not normalize emergency access.

**Pitfall 6: No CI gate so policy regresses silently.**
The tell: a policy was tightened after a security finding. Three months later a refactor broke the tightening condition and nobody noticed because the tests only covered the happy path. Access was wider than intended for weeks.
Fix: Policy tests for high-risk rules are not optional documentation — they are blocking CI checks. A merge to main that fails a deny-case policy test does not ship. Treat policy regression as equivalent to a test failure in application code.

**Pitfall 7: Unreviewed standing grants accumulating.**
The tell: the access review was last run at launch. Since then, dozens of role assignments have been made for projects, incidents, and temporary needs. Nobody has certified that any of them are still appropriate.
Fix: Access reviews are scheduled, not reactive. Every grant has an owner who certifies it periodically. Uncertified grants after the review window are automatically revoked or escalated. The certification log is itself part of the audit trail.

---

## Terms used

- **Authorization:** The decision about what an authenticated principal is allowed to do — distinct from authentication, which only establishes identity.
- **Subject / Principal:** The entity making a request — a user, a service account, a device. The subject carries attributes (roles, clearance level, group membership) that the authorization system evaluates.
- **Resource:** The object the subject wants to act on — a document, a record, an API endpoint, a queue message.
- **Action:** The operation requested on the resource — read, write, delete, approve, export. Typically expressed as a `verb:resource-type` permission string.
- **Permission:** A specific allowable operation on a resource type. Roles bundle permissions; ABAC policies evaluate conditions on permissions; ReBAC paths grant permissions through relationship traversal.
- **Role:** A named bundle of permissions representing a job function or capability tier. In RBAC, subjects are assigned roles; checks ask whether a role carries a given permission.
- **RBAC (Role-Based Access Control):** An authorization model where permissions are attached to roles and roles are assigned to subjects. Fits flat, job-function access patterns. Auditable via a role-permission matrix.
- **ABAC (Attribute-Based Access Control):** An authorization model where decisions evaluate conditions over attributes of subject, resource, action, and environment at decision time. Fits runtime contextual policies.
- **ReBAC (Relationship-Based Access Control):** An authorization model where access is determined by graph reachability through stored relationship tuples. Fits sharing hierarchies and object graphs. Zanzibar is the reference architecture.
- **Zanzibar:** Google's globally consistent authorization system, whose tuple-and-check design is the reference for ReBAC. The name is used as a shorthand for the ReBAC pattern of storing `object#relation > subject` tuples and answering graph reachability queries.
- **Least privilege:** The principle that a principal should hold only the permissions minimally required to perform their current task.
- **Separation of duties:** The principle that high-risk operations require two distinct principals — the initiator and an approver — so no single actor can complete a sensitive transaction unilaterally.
- **Break-glass access:** An emergency elevation mechanism that bypasses normal access policy, designed to always alert, always log, and always expire — never to be used silently or routinely.
- **Grant / Revoke:** The lifecycle events of giving and removing access. Both must be logged with who authorized the change and when.
- **Auditability:** The property that every authorization decision and every change to the authorization model can be reconstructed, explained, and reviewed after the fact.
- **Explainable decision:** An authorization decision whose log entry can be rendered as a human-readable sentence stating subject, resource, action, verdict, and the reason — which rule, role, or relationship produced the outcome.
- **Audit log:** The append-only record of authorization decisions and grant/revoke events, with enough context to reconstruct and explain each entry.
- **Access review / Certification:** A scheduled process in which current grants are enumerated and designated owners certify that each grant is still appropriate, revoking those that are not.
- **Policy-as-code:** The practice of expressing authorization rules as versioned, testable code files managed in source control, rather than as configuration in a GUI or conditions embedded in application logic.
- **Policy Decision Point (PDP):** The component that evaluates an authorization request against policy and returns a decision. Separated from the enforcement point so policy logic is centralized and testable.
- **Policy Enforcement Point (PEP):** The component that intercepts a request, calls the PDP, and acts on the decision — allowing or denying the operation.
- **CI gate:** A check in the continuous integration pipeline that blocks a merge or deployment if a condition fails — in the authorization context, a policy test that prevents regressions in access control rules.
- **Role explosion:** A failure mode of RBAC in which the number of roles grows without bound because roles are being used to express attribute logic or per-resource relationships, rather than job functions.
- **Tenant / Multi-tenancy:** In a multi-tenant system, a tenant is a customer or organizational unit whose data must be isolated from other tenants. Tenant isolation is an authorization invariant.
- **Deny-by-default:** The design principle that access is denied unless a positive rule explicitly allows it. Absence of a matching policy is a deny, not a pass-through.
- **Fail-closed:** When an authorization system encounters an error — the PDP is unreachable, policy evaluation fails — it denies the request. The safe default.
- **Defense in depth:** Layering multiple independent authorization checks so that a bypass of one layer does not automatically grant access.
- **Delegation:** Granting another principal the ability to act on your behalf, within a defined scope — as in OAuth token delegation.
- **OAuth:** An authorization framework for delegated access, in which a resource owner grants a client limited access to a resource server via tokens. Scopes constrain what the token permits.
- **Scope:** In the OAuth/token context, a coarse statement of what a token is permitted to do — "read contacts," "write calendar." Scopes are a token-level gate, not a substitute for resource-level authorization.

---

## Going deeper

**Read:**
- The original Zanzibar paper ("Zanzibar: Google's Consistent, Global Authorization System") — the primary source for ReBAC architecture and the tuple-check model. Read for the consistency and caching tradeoffs, not just the data model.
- NIST SP 800-162 (Guide to Attribute Based Access Control) — a thorough treatment of ABAC policy models and how they relate to RBAC.
- Any formal threat model for authorization systems (STRIDE applied to an authorization layer) — authorization architecture without a threat model is incomplete.

**Practice:**
- Take a real system you work on and perform the concern-inventory in step 1 of the workflow. Write down which model currently governs each concern, whether intentionally or by accident. Identify the mismatches.
- Write the audit log entry schema for one authorization decision in that system. If you cannot fill in the `reason` field from current logs, you have found your first gap.
- Write one deny-case policy test and wire it into CI. Measure how long it takes. The first one is always the hardest; subsequent ones are incremental.

**Bridge — this is the capstone:**
Rung 10 is the synthesis rung. There is no rung 11 in this ladder. The next step is not a new concept — it is application. Take the one-page architecture document template from this lesson and write a real one for a real system. Then review it with a peer who asks: "Can you explain to an auditor why user X can do action Y on resource Z?" If you can answer that question in under two minutes, from the document and the logs, without querying the current state of the system, your authorization architecture is working. If you cannot, you know which section of the document to fix first.

The durable principle behind every rung in this ladder is the same: authorization is a *decision you make deliberately and can explain*, not an accident of what code happened to check. The architecture document is the proof that the decision was deliberate. The audit log is the proof that the decision was consistently enforced. The CI gate is the proof that the decision will stay that way.
