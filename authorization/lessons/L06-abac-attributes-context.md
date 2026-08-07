# Lesson 6 — ABAC: Decisions from Attributes and Context

> **"Manager" isn't enough**: real-world access decisions depend on who you are, what the resource is, what you're trying to do, and what the world looks like right now — and static roles can only carry one of those four.

**Tier:** Intermediate  ·  **Lesson handle:** One rule the role model can't express cleanly, written as an ABAC policy naming the subject/resource/action/environment attributes and condition, with two boundary test cases (grant and deny).

---

## Intuition

Picture a modern office building with a sophisticated electronic access system. There is no master key. There is no "managers can go anywhere" rule. Instead, every door makes a small computation each time a badge is presented.

The computation reads four things simultaneously. First, your badge: your department code, your clearance tier, whether you currently have an escort on record, and whether you've completed the quarterly safety certification. Second, the room: its sensitivity classification, which department owns it, the maximum clearance tier required to enter unescorted, and whether it's currently flagged as under active incident. Third, the action: are you trying to enter, or are you trying to unlock it remotely and prop it open for a delivery? Fourth, the environment: what time is it, is it a business day, what's the current alert level in the building?

The door doesn't look up your name in a table and check whether you have the "CanEnterRoom" permission. It evaluates a rule. The rule might read: *a person may enter a room if their clearance is at least as high as the room's classification, their department matches the room's owning department or they appear on the room's cross-department access list, the current time is within business hours or they hold an after-hours exception flag, and — if the room's classification exceeds tier 3 — they are currently logged as escorted.*

That is ABAC. It is access control by computation over attributes, not by membership in a pre-baked group.

The reason this building chose this system is that the alternative — RBAC — would require them to create a role for every meaningful combination of department, clearance tier, after-hours eligibility, and escort status. With five departments, four clearance tiers, two time-of-day categories, and an escort flag, the pure role model needs 5 × 4 × 2 × 2 = 80 roles before accounting for cross-department exceptions. Each new edge case adds more. The roles proliferate, the names grow absurd, and the team loses track of what each role actually covers. ABAC collapses all of that back into a few readable rules over named attributes.

The cost of that collapse is real and worth naming up front: you've traded transparent membership tables for runtime computation. When an auditor asks "who can approve invoices over $50,000 right now?", there is no list to hand them. The answer depends on who currently has what attributes, and attributes change. That tension — between expressive power and auditability — is what this lesson is about.

---

## What's actually happening

### The four attribute categories

ABAC formalizes a decision as a function of four input namespaces. Getting these categories clear in your head is the first real step to writing ABAC rules well.

**Subject attributes** describe the entity making the request. In a web application the subject is usually a user or a service account. Subject attributes include anything you know about them: their department, their job title, their seniority level, a numeric approval limit they've been assigned, whether they've completed a compliance training, their account status (active, suspended, probationary), and the method by which they authenticated this session (password, MFA, hardware token).

Notice that subject attributes are not the same as roles. A role is itself an attribute — you can model "the user has the role MANAGER" as one subject attribute — but ABAC encourages you to reach underneath the role label and work directly with the underlying facts that the role was trying to proxy. When you do that, you often find you need fewer rules, because you're cutting closer to the actual condition you care about.

**Resource attributes** describe the object of the request. In a financial application the resource might be an invoice. Its attributes include the invoicing department, the dollar amount, the status in its workflow (draft, submitted, approved, paid), the user ID of who created it, and a sensitivity flag. In a document system the resource has an owner, a visibility setting (private, team, organization, public), a classification tier, and perhaps a list of explicitly shared-with user IDs.

Resource attributes are the thing RBAC completely lacks. RBAC asks "does this user have permission to approve invoices?" ABAC asks "does this user have permission to approve *this* invoice?" The resource's own properties participate in the decision.

**Action attributes** describe what is being requested. In simple systems the action is a verb: read, write, delete, approve, share. In more sophisticated systems the action itself carries attributes: "a bulk export action of more than 10,000 records" is different from "a single-record read", even though both might be called "read" at the API layer. Action attributes let you express limits like "you may export records, but not more than 500 at a time" directly in the policy.

**Environment attributes** describe context outside the subject and the resource: the current time, the day of the week, the geographic location inferred from the request IP, whether the IP belongs to the corporate VPN range, the overall alert or incident status, and so on. Environment attributes are what make ABAC feel almost alive compared to RBAC — the same user making the same request on the same resource can get a different answer at 2 AM on a Sunday versus 10 AM on a Tuesday, and that's intentional.

```mermaid
graph TD
    S["Subject attributes<br/>department, clearance, approval limit"] --> DEC{Policy decision}
    R["Resource attributes<br/>owner, classification, amount, status"] --> DEC
    A["Action attributes<br/>verb, scope, record count"] --> DEC
    E["Environment attributes<br/>time, IP/VPN, alert level"] --> DEC
    DEC -->|conditions satisfied| Allow[Allow]
    DEC -->|conditions unmet| Deny[Deny]
```
**Every ABAC decision is one computation over four independent attribute namespaces, not a lookup in a role table.**

### Why RBAC strains at contextual rules

Consider a common finance-system requirement: a manager may approve expense reports submitted by people in their own department, but only if the total is within their personal approval limit, and only during business hours. Approvals above their limit must escalate.

In a pure RBAC model you have to encode every meaningful combination as a role. You might create: `manager_finance_limit_5k`, `manager_finance_limit_25k`, `manager_engineering_limit_5k`, `manager_engineering_limit_25k`, and so on. With N departments and M limit tiers you have N × M manager roles, all before you've even started handling business-hours constraints (which you probably can't express in a permission at all, since RBAC permissions are static — they don't incorporate time). The limit and business-hours checks end up littered through application code instead, which means they're inconsistently applied, hard to audit, and fragile to change.

In ABAC the same requirement is one rule:

```
allow if:
  subject.role == "manager"
  AND resource.department == subject.department
  AND resource.amount <= subject.approval_limit
  AND environment.is_business_hours == true
```

One rule. Four attribute lookups. The department and limit don't create a combinatorial explosion of roles; they're just attributes on the subject record, resolved at decision time. Business hours is an environment attribute injected by the decision engine.

This is the core of ABAC's appeal. Rules track the *intent* of the policy rather than encoding every precalculated intersection of conditions in a role name.

### The spectrum: pure RBAC to full ABAC

It's important to resist the framing that RBAC and ABAC are two separate worlds. Real systems live on a spectrum.

At the pure RBAC end: every condition is baked into a role at role-assignment time. You assign `regional_admin_us_west` instead of leaving the user's region as a runtime attribute. This is maximally auditable — you can list everyone in a role — but falls apart when conditions are dynamic or numerous.

In the middle: most capability is encoded in roles (RBAC handles coarse-grained access), but attribute conditions are added as guards on top of those roles. A user needs the `expense_approver` role *and* the resource must be in their department *and* the amount must be within their limit. This is the most common architecture in serious production systems: roles for the base capability claim, attributes for the contextual gates.

At the full ABAC end: roles themselves become just one attribute of the subject. The decision engine evaluates all attributes together without any structural privilege to roles. This is the most expressive model but also the hardest to audit, test, and reason about. It's appropriate for complex systems — government security clearance systems, multi-domain healthcare records — where the contextual conditions genuinely cannot be pre-enumerated.

Choosing where to sit on that spectrum is a design decision. Don't drift to full ABAC out of cleverness. The expressiveness has a real cost.

| Position on spectrum | Auditability | Expressiveness | Typical use |
|---|---|---|---|
| Pure RBAC | High — list everyone in a role | Low — static, no context | Small role sets, coarse access |
| Hybrid (role + attribute guards) | Medium — role narrows the list, attributes gate it | Medium-high | Most production systems |
| Full ABAC | Low — no list, must evaluate attributes | Highest — arbitrary contextual rules | Gov't clearance, multi-domain healthcare |

**More expressiveness always costs auditability — pick the point on the spectrum deliberately, not by default.**

### The cost: auditability and testability

When someone asks "who can approve invoice #8842 right now?", the RBAC answer is clean: fetch everyone with the `expense_approver` role, filter by any permission checks — done. The ABAC answer is: *it depends on the runtime values of subject.department, subject.approval_limit, and environment.is_business_hours*. To answer it accurately you'd have to evaluate the policy against every user's current attributes, and those attributes might be stale or changing.

This erodes what security teams call an *access review*. In RBAC, access review is a periodic audit where a manager certifies whether each user's roles are still appropriate. In ABAC, you can still audit role assignments (if roles are still part of your model), but the attribute conditions mean that role membership doesn't fully determine who can do what. A user with the `manager` role might be able to approve some invoices but not others depending on amounts and departments; knowing they have the role tells you far less than you might want.

Testability also becomes harder. With RBAC you can enumerate the full test matrix: all permissions × all roles = a finite table of expected grants and denials. With ABAC the input space is the Cartesian product of all possible attribute values across all four namespaces. You cannot enumerate it completely. Instead, you write boundary tests: specific combinations that sit exactly at the edge of the condition (amount equals the limit exactly; request arrives at exactly 17:00:00 on the last second of business hours). This is not impossible — it's just less automatic than RBAC's table-based testing.

### The silent overgrant risk

RBAC's failure mode is loud: you forget to assign a role, the user is denied, they file a ticket. The failure is visible and correctable.

ABAC's failure mode is silent: you write a condition that's one predicate too weak, and it quietly grants access to a much larger set of users or resources than you intended.

A concrete example: suppose you intend to let users share documents within their own team, and you write the condition as:

```
allow if:
  action == "share"
  AND subject.organization_id == resource.organization_id
```

You remembered to check the organization but forgot to check the team. Every user in a 10,000-person organization can now share any document with any colleague, which was not the intent. No role looks suspicious in an access review, because there is no role — the condition just happens to be too broad.

RBAC makes overgrants visible as explicit role assignments. ABAC overgrants are invisible until you audit the policy text itself — or until something leaks. This is the reason attribute conditions demand more careful testing discipline than role-grant tables do.

### Attribute sourcing: trust and staleness

A policy is only as trustworthy as the attribute values fed into it. Where do those values come from?

Some attributes are embedded in the access token (a JWT claim saying `"department": "finance"`). These are fast to evaluate — no extra lookup required — but they are a snapshot of the world at token-issuance time. If the user's department changes and the token is long-lived, the policy evaluates against stale data. Rung 4 of this guide covers token snapshots in detail; the key point here is that ABAC's reliance on subject attributes amplifies the stale-claim problem relative to RBAC. A stale role claim might just mean the user lacks a capability. A stale attribute — like an approval limit that was downgraded after a demotion — could mean the user retains approval authority they should no longer have.

Some attributes are looked up live at decision time from a database or directory service. This is more current but adds latency and a dependency: if the attribute store is unavailable, the decision engine must either fail closed (deny all) or fail open (permit all). Fail-open on an attribute-store outage is a serious vulnerability.

The most dangerous source of attributes is the one that seems obvious but is catastrophically wrong: **the request itself**. If a policy condition reads `resource.owner == subject.user_id` and the `resource.owner` value comes from a user-controlled request parameter rather than a server-side lookup of the resource record, an attacker simply sets that parameter to their own ID and the condition is satisfied for any resource. This is discussed in the pitfalls section, but it's worth naming here as a first principle: *attribute values must come from trusted sources — the session, the identity provider, the database — never from the client request.*

### The decision engine pattern

As ABAC rules accumulate, it becomes untenable to evaluate them inline in application code. A natural evolution is to push all policy evaluation into a dedicated component: the Policy Decision Point (PDP). Application code acts as a Policy Enforcement Point (PEP): it collects the attribute values, serializes them into a decision request, sends that request to the PDP, and enforces the binary response (allow/deny). The PDP owns the policy text and evaluates it.

```mermaid
sequenceDiagram
    participant Client
    participant PEP as Application (PEP)
    participant PDP as Policy Decision Point
    Client->>PEP: Request (action on resource)
    PEP->>PEP: Collect subject/resource/action/environment attributes
    PEP->>PDP: Decision request (attributes)
    PDP->>PDP: Evaluate policy rules
    PDP-->>PEP: Allow / Deny
    alt Allow
        PEP-->>Client: Perform action, return result
    else Deny
        PEP-->>Client: Reject request
    end
```
**The PEP never decides — it only collects attributes, asks the PDP, and enforces the answer.**

This split is foundational to the Policy-as-Code pattern explored in Rung 9. For now, the key insight is that ABAC's complexity is a strong forcing function toward that architecture: when policy rules are numerous, contextual, and need to be tested and versioned, keeping them inside business logic becomes unmanageable. The decision/enforcement split is ABAC's natural home.

---

## The workflow (copy this)

Follow this sequence whenever you need to express an access rule that RBAC handles awkwardly.

**Step 1: State the rule in plain English.** Write out the business requirement without any technical constraints. Example: "A regional sales manager may discount a quote by up to their personal discount ceiling, but only for quotes assigned to their own region, and only during the sales cycle window (first Monday of each quarter through end of month)."

**Step 2: Identify why RBAC strains.** Ask: can this be expressed as a static role assignment without creating a role per meaningful combination? If the answer requires more than a handful of roles, or if it requires time-based or numeric conditions, RBAC is straining. Name the specific axes that cause the strain (here: personal discount ceiling, own region, time window).

**Step 3: Enumerate the four attribute namespaces.** For the rule above:
- Subject attributes needed: `subject.role`, `subject.region`, `subject.discount_ceiling`
- Resource attributes needed: `resource.region`, `resource.requested_discount_pct`, `resource.status`
- Action attributes needed: `action.verb` (must be "apply_discount")
- Environment attributes needed: `environment.is_sales_cycle_window`

**Step 4: Write the condition.** Express the rule as a boolean expression over those attributes. Keep it flat and readable — one condition per line, explicit AND/OR operators. Do not fold unrelated rules into the same block.

```
allow if:
  subject.role == "regional_sales_manager"
  AND subject.region == resource.region
  AND resource.requested_discount_pct <= subject.discount_ceiling
  AND resource.status == "draft"
  AND action.verb == "apply_discount"
  AND environment.is_sales_cycle_window == true
```

**Step 5: Identify attribute sources.** For each attribute, note where the value will come from: session token, live user-record lookup, live resource-record lookup, server-computed environment value. Flag any attribute where the value could be influenced by the requester, and plan to fetch it server-side instead.

**Step 6: Write boundary test cases.** For each condition in the rule, write at least one grant case and one deny case that sit at the exact boundary:
- Grant: `requested_discount_pct == subject.discount_ceiling` → should allow
- Deny: `requested_discount_pct == subject.discount_ceiling + 0.01` → should deny
- Grant: request arrives 1 second into the sales cycle window → should allow
- Deny: request arrives 1 second before the sales cycle window opens → should deny
- Deny: `resource.region != subject.region` even if all other conditions pass → should deny

**Step 7: Confirm deny-by-default.** Verify that your policy framework's base behavior is to deny any request that does not match an explicit allow rule. Do not add a catch-all allow. The absence of a matching rule must be a denial.

---

## Produce the artifact

The artifact for this lesson is an ABAC policy block and its boundary test cases. Use this template.

```
## Rule: [Short human-readable name]

### Business requirement (plain English)
[One or two sentences describing what this rule is meant to allow and under what constraints.]

### Why RBAC can't express this cleanly
[One sentence: what combination of conditions causes role explosion or requires dynamic evaluation.]

### Attribute inventory
| Namespace   | Attribute                   | Source                        |
|-------------|-----------------------------|-------------------------------|
| Subject     | subject.[name]              | [session token / user record] |
| Subject     | subject.[name]              | [session token / user record] |
| Resource    | resource.[name]             | [resource record in DB]       |
| Resource    | resource.[name]             | [resource record in DB]       |
| Action      | action.[verb]               | [request method/route]        |
| Environment | environment.[name]          | [server-computed]             |

### Policy condition
allow if:
  subject.[attr] [op] [value]
  AND resource.[attr] [op] subject.[attr]     # cross-namespace comparisons are valid
  AND resource.[attr] [op] [literal]
  AND action.verb == "[verb]"
  AND environment.[attr] == [value]

(implicit: deny if no allow rule matches)

### Boundary test cases

#### Test 1 — Grant (at the exact threshold)
Subject:     { role: "...", department: "...", [limit_attr]: [threshold_value] }
Resource:    { department: "...", [amount_attr]: [threshold_value], status: "..." }
Action:      [verb]
Environment: { [env_attr]: [value that satisfies condition] }
Expected:    ALLOW
Reason:      [limit_attr] equals ceiling exactly — boundary should grant.

#### Test 2 — Deny (one unit over the threshold)
Subject:     { role: "...", department: "...", [limit_attr]: [threshold_value] }
Resource:    { department: "...", [amount_attr]: [threshold_value + delta], status: "..." }
Action:      [verb]
Environment: { [env_attr]: [value that satisfies condition] }
Expected:    DENY
Reason:      [amount_attr] exceeds [limit_attr] by [delta].

#### Test 3 — Deny (cross-attribute mismatch)
Subject:     { ..., department: "engineering" }
Resource:    { ..., department: "finance" }
[all other attributes identical to Test 1]
Expected:    DENY
Reason:      Department mismatch — no ownership relationship.
```

Fill every bracketed placeholder with your specific attributes. The attribute source column is mandatory — skipping it is how teams end up sourcing attributes from untrusted input.

---

## Pitfalls

**Pitfall 1: Sourcing attributes from the client**
The tell: the policy condition checks `resource.owner`, but `resource.owner` is read from a request body field rather than fetched from the database using the resource ID.
Fix: treat all resource and environment attributes as server-side lookups. The client provides identifiers (a resource ID, a user ID); the server resolves the attributes. Never let the requester supply the attribute value that the policy checks.

**Pitfall 2: Over-broad attribute conditions**
The tell: the rule checks the organization but not the team, or checks the role but not the department — one predicate short of the intended scope. The policy passes its written test cases but grants access to a much wider set than intended because no test probed the missing dimension.
Fix: for each condition in your rule, explicitly ask "what set of users/resources satisfies just this one predicate?" If that set is larger than intended, add another predicate. Write a test case that fails all conditions except the one you just questioned.

**Pitfall 3: Untestable rule sprawl**
The tell: over time, dozens of ABAC rules accumulate, some overlapping. No one is sure which rule fires for a given request. Testing coverage is sparse because the attribute space feels infinite.
Fix: treat each rule as a unit with its own boundary test suite. Gate policy changes on passing tests in CI (the Policy-as-Code pattern from Rung 9). Regularly audit for rules that duplicate or contradict each other, and remove or merge them. A policy that no one can confidently reason about is as dangerous as no policy.

**Pitfall 4: Mixing decision logic into business code**
The tell: attribute conditions are evaluated inline, scattered across service methods, controllers, and database queries. There is no single place to see "what are the access rules for invoice approval?"
Fix: centralize attribute-based conditions into a decision layer — even if it's just a module with well-named functions and a test file, before you graduate to a dedicated PDP. The goal is that every authorization decision traces back to one readable, testable location.

**Pitfall 5: Forgetting the deny-by-default base**
The tell: the policy file contains an allow rule for the new ABAC condition, but there is also an old catch-all `allow if: subject.role != "guest"` rule at the bottom that was meant as a temporary measure two years ago. The new ABAC rule is irrelevant because the catch-all fires first.
Fix: establish deny-by-default as the explicit baseline. Every allow must be deliberate. Audit your policy for catch-all allows or for rules whose conditions are satisfied by nearly every user. If the policy framework evaluates rules in order, ensure the deny base is not shadowed by any residual allow.

**Pitfall 6: Stale attributes in long-lived tokens**
The tell: a user's approval limit is stored as a JWT claim, their limit is reduced following a demotion, but they continue making approvals above the new limit for the remaining lifetime of their token — because the ABAC rule reads the token claim, not the live user record.
Fix: for attributes that change as a result of administrative actions with security implications (limit changes, role downgrades, suspensions), either use short token lifetimes, force token invalidation on change, or look up those specific attributes live from the authoritative record at decision time rather than trusting the token snapshot.

---

## Terms used

- **Subject** — The entity making the access request: a user, a service account, or a device. ABAC evaluates attributes of the subject as part of the decision.

- **Resource** — The object being accessed. In ABAC, the resource's own attributes (owner, status, amount, classification) participate in the access decision.

- **Action** — What the subject is trying to do: read, write, approve, delete, export. Actions can carry their own attributes (bulk vs single-record) in more sophisticated models.

- **Attribute** — A named property of a subject, resource, action, or environment used as input to an authorization rule. Examples: `subject.department`, `resource.amount`, `environment.is_business_hours`.

- **Environment attribute** — A piece of context about the world at the moment of the request: current time, day of week, requesting IP address, VPN membership, system alert level.

- **Condition** — The boolean expression in a policy rule that determines whether an allow (or deny) fires. A condition references attributes across one or more namespaces.

- **ABAC (Attribute-Based Access Control)** — An authorization model where decisions are computed as functions of subject, resource, action, and environment attributes rather than derived from static role-to-permission assignments.

- **RBAC (Role-Based Access Control)** — An authorization model where users are assigned roles and roles carry sets of permissions. Simpler and more auditable than ABAC; strains under contextual or fine-grained conditions.

- **Role explosion** — The combinatorial proliferation of roles that results when RBAC tries to encode conditions (department + limit + time) that are more naturally expressed as attribute predicates.

- **Policy** — A set of rules that collectively define what is allowed and denied in a system. In ABAC, policy rules reference attributes; in RBAC, they reference role-to-permission mappings.

- **Deny-by-default** — The baseline posture in which every access request is denied unless an explicit allow rule matches. The absence of a matching rule is a denial, never a grant.

- **Trusted state** — Attribute values that have been fetched from an authoritative server-side source (session, database, identity provider) and cannot be influenced by the requester.

- **Untrusted input** — Data supplied by the client in a request body, URL parameter, or header. Untrusted input must never be used directly as an attribute value in a policy evaluation.

- **Stale claim** — An attribute value embedded in a token at issuance time that no longer reflects the current state of the world. ABAC's use of subject attributes amplifies the risk relative to pure RBAC.

- **Policy Decision Point (PDP)** — The component responsible for evaluating policy rules against a decision request. The PDP is given attribute values and returns allow or deny.

- **Policy Enforcement Point (PEP)** — The component in application code that collects attributes, sends a decision request to the PDP, and enforces the resulting allow or deny on the actual operation.

- **Auditability** — The property of an authorization system that makes it possible to determine, after the fact or in advance, who can do what and why. ABAC's runtime computation reduces auditability compared to RBAC's static tables.

- **Explainable decision** — An authorization decision that can be traced to a specific rule and specific attribute values, enabling auditors and developers to understand why access was granted or denied.

- **Fail-closed** — The behavior of a system component that defaults to denial when it encounters an error or unavailability. The safe default for authorization components.

- **Fail-open** — The behavior of a system component that defaults to allowing access when it encounters an error. Dangerous in authorization contexts.

- **Subject attributes** — Properties of the entity making the request used in policy conditions: department, role, approval limit, authentication method, and so on.

- **Resource-level authorization** — Authorization that considers the specific resource instance — its owner, status, sensitivity — rather than just the category of resource.

- **Authorization** — The process of deciding whether an authenticated identity is permitted to perform a specific action on a specific resource.

---

## Going deeper

**Read:**
- The original XACML specification introduced the subject/resource/action/environment taxonomy and the PDP/PEP split; even if you never use XACML, reading its data model sharpens your understanding of ABAC's structure.
- NIST Special Publication 800-162 ("Guide to Attribute Based Access Control Definition and Considerations") is the authoritative reference for ABAC concepts without vendor lock-in.
- For the policy-as-code end of the ABAC spectrum, the Open Policy Agent documentation's "How Does OPA Work?" section shows how a real PDP evaluates attribute-laden rules against input documents.

**Practice:**
- Take an existing RBAC permission table in a project you know. Find one permission that implicitly requires knowing something about the *resource* (not just that the user has the role). Write that condition as an ABAC rule with all four attribute namespaces populated.
- Write three boundary test cases for your rule: one that grants at the exact threshold, one that denies one unit over, and one that denies due to a cross-attribute mismatch (subject.department ≠ resource.department with all numeric conditions satisfied).
- Deliberately write an over-broad version of your condition — leave out one predicate — and write a test case that the broad version passes but the correct version would deny. This is the "silent overgrant" exercise and is the single most clarifying practice in ABAC work.

**Bridge to Rung 7:**
The reason ABAC's expressiveness is a double-edged sword is that more rules and more code paths mean more places where enforcement can silently diverge from policy. Rung 7 is entirely about that gap — the space between the policy you designed and the policy that is actually being enforced at runtime. Attackers specifically probe for that gap: endpoints that bypass the PEP, mass-assignment vulnerabilities that let a caller set attributes the server should be computing, time-of-check-to-time-of-use races where a condition was true at evaluation but false by the time the operation executes. Everything you've learned about writing careful ABAC conditions in this lesson becomes more important once you realize how many ways the enforcement can fail to call the decision engine at all.
