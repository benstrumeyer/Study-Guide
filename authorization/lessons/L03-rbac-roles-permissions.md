# Lesson 3 — RBAC: Roles Bundle Permissions

> **Roles are job titles; permissions are the keys on the keyring that title hands you.** Users get roles, roles carry permissions, and every check in your code asks for a permission — never a role name.

**Tier:** Novice  ·  **Lesson handle:** A full permission list (verb:resource pairs) for a small app, three-to-five roles defined as permission bundles with sample users, and one check written at the permission level.

---

## Intuition

Picture a mid-sized office building — the kind with a ground-floor lobby, open-plan floors, a server room behind a steel door, a supply closet, and a rooftop access hatch.

Everyone who works there has a badge. But not all badges are equal. When you joined as a **Janitor**, facilities handed you a keyring with three physical keys: one for the supply closet, one for the utility corridor, and one for the freight elevator. When your colleague joined as a **Software Engineer**, her keyring had different keys: one for the main office floors, one for the server room, one for the rooftop (for antenna work). The building manager has a master keyring with almost everything.

Now imagine the security guard at each door. Every door has a sensor. When you badge in, the sensor does not ask: "Is this person a Janitor?" It asks: "Does this badge carry the key for *this specific lock*?" The title printed on your badge is irrelevant to the sensor. What matters is whether the right key is physically on the ring.

This is Role-Based Access Control (RBAC) in one picture.

- The **role** is the job title printed on the badge — "Janitor," "Engineer," "Manager."
- The **permission** is each individual key on the keyring — "open:supply-closet," "open:server-room," "open:rooftop."
- The **grant** is the act of cutting a key and adding it to a role's ring.
- The **check** is the sensor at the door, and it asks about the key, not the title.

Why does this distinction matter so much? Because in real systems, roles change meaning over time. Maybe you promote the Janitor to Facilities Manager — now they need server room access too. If every door sensor was hard-coded to ask "is this person a Janitor?" you would need to recode every sensor. But if the sensor asks "does this badge carry open:server-room?" you simply add that key to the Facilities Manager ring. The sensors never change. The policy lives in the rings, not scattered across every enforcement point.

Software systems that forget this distinction end up with `if user.role == "admin"` sprinkled across hundreds of route handlers, each encoding a slightly different assumption about what "admin" means. They are the equivalent of a building where every door has a different, hand-painted rule: "JANITORS ONLY," "NO JANITORS," "ENGINEERS AND JANITORS BUT NOT AFTER 6PM." It becomes unmaintainable, contradictory, and impossible to audit. RBAC fixes this by moving the policy to one place: the role definition. Every door asks the same question in the same way.

---

## What's Actually Happening

### The three-layer stack

RBAC rests on three entities and two relationships.

```
User  ──assigned──>  Role  ──carries──>  Permission
```

A **user** (or service account, or device — any principal) is assigned one or more roles. Each **role** is a named bundle of permissions. Each **permission** is a fine-grained capability that code can check. The authorization decision is: *does this user, through any of their roles, hold the required permission?*

That's it. The elegance of RBAC is that the decision logic is uniform and trivially expressible as a graph walk: start at the user node, traverse to all role nodes, collect all permission nodes reachable from those roles, check whether the required permission is in that set.

```mermaid
graph LR
    U["User: alice@example.com"] -->|assigned| R["Role: editor"]
    R -->|carries| P1[article:read]
    R -->|carries| P2[article:write]
    R -->|carries| P3[report:read]
```

**A permission check is a graph walk — user to role to permission — never a direct lookup on the user or a comparison against the role's name.**

### Permissions as verb:resource pairs

The most durable way to name permissions is as `verb:resource` pairs — sometimes called the **verb:resource permission** pattern. You pick a small vocabulary of verbs (read, write, publish, delete, archive, approve, invite, export) and pair each with a resource noun (article, user, invoice, report, workspace). The result is an explicit, searchable, auditable capability list:

```
article:read
article:write
article:publish
article:delete
user:read
user:invite
user:deactivate
invoice:read
invoice:approve
report:export
workspace:configure
```

This naming convention earns its keep for several reasons. It forces you to enumerate every capability the system exposes — which is also a partial security audit. It makes each permission self-documenting: `invoice:approve` means something to a human reviewer without needing a separate description. It makes the permission list grep-able: you can find every place in the codebase where `invoice:approve` is checked, and you can find every role that carries it. Nothing is hiding.

The alternative — a single boolean flag per role, or a numeric privilege level — looks simpler at first but collapses quickly. A privilege level of "3" means nothing without a lookup table. A flag called `can_edit` tells you nothing about what. Verb:resource pairs age well.

### Roles as bundles, not values

A role is just a human-meaningful name attached to a set of permissions. Nothing more. It has no inherent power of its own; its power derives entirely from the permissions bundled inside it.

```
Role: viewer
Permissions: article:read, report:read

Role: editor
Permissions: article:read, article:write, report:read

Role: publisher
Permissions: article:read, article:write, article:publish, report:read, report:export

Role: admin
Permissions: article:read, article:write, article:publish, article:delete,
             user:read, user:invite, user:deactivate,
             invoice:read, invoice:approve,
             report:read, report:export,
             workspace:configure
```

Note that roles often carry permissions the lower roles also carry — an editor can read articles, just as a viewer can. This redundancy is intentional and explicit. There is no implicit inheritance in flat RBAC; each role's bundle is fully enumerated. This explicitness is what makes the system auditable: you can hand anyone the role definitions table and they can answer "who can publish articles?" without running code.

### The check: ask for permissions, not roles

The central practice rule of RBAC, and the one most commonly violated, is this: **your code checks permissions, not role names.**

Compare these two implementations:

```python
# Wrong — checking role name
def delete_article(user, article_id):
    if user.role != "admin":
        raise Forbidden()
    ...

# Right — checking permission
def delete_article(user, article_id):
    if not user.has_permission("article:delete"):
        raise Forbidden()
    ...
```

The first version encodes a policy assumption directly in the business logic: "only admins can delete articles." This is wrong for at least three reasons.

First, it scatters policy. When you later decide that a "content-moderator" role should also be able to delete articles, you must find every `role == "admin"` check in the codebase and update it. You will miss some. The resulting system will have inconsistent, contradictory behavior.

Second, it makes policy invisible. You cannot look at the role definitions table and answer "who can delete articles?" — you have to grep the codebase and hope nothing is hidden in a middleware layer.

Third, it inverts the model. In RBAC, roles exist to group permissions for convenient assignment. The role name is a convenience for humans managing users. The permission is the actual capability. Checking the role name is like the building sensor asking "are you a Janitor?" instead of "do you have the key?"

The right check — `user.has_permission("article:delete")` — says exactly what it means. The implementation of `has_permission` is a single function that walks user → roles → permissions. When you add "content-moderator" to the set of roles that carry `article:delete`, every check in the codebase automatically reflects the change without modification.

### Assigning users to roles

Users are assigned roles out-of-band from the permission checks — typically at account creation, on an admin screen, or through a provisioning workflow. A user can hold multiple roles simultaneously. If Alice holds both "editor" and "billing-viewer," she has the union of both role's permission sets.

```
User: alice@example.com
  Roles: [editor, billing-viewer]
  Effective permissions (union):
    article:read, article:write,
    report:read,
    invoice:read        ← from billing-viewer
```

The union model is standard for flat RBAC. It means role assignment is additive: adding a role can only expand a user's capabilities, never reduce them. If you need to reduce capabilities, you remove a role rather than adding a "deny" role (unless your RBAC system explicitly supports deny rules, which most simple implementations do not).

### Deny-by-default

An often-forgotten axiom: if a user does not hold a permission, the answer is **denied**. There is no "maybe." There is no "check again." The absence of a permission in the user's effective set is an unambiguous no.

This means your authorization logic should never be structured as "allow unless denied" — that's fail-open. It should always be "deny unless allowed." The permission check returns true only when the permission is explicitly present. Every other condition — missing permission, error fetching roles, null user — resolves to denied.

```python
def has_permission(user, permission: str) -> bool:
    if user is None:
        return False              # no user → denied
    try:
        user_permissions = get_effective_permissions(user)
        return permission in user_permissions
    except Exception:
        return False              # error → fail-closed, not fail-open
```

This fail-closed posture is one of RBAC's quiet strengths. The default state of any capability is "not granted." Granting is an explicit act. This aligns with the principle of least privilege: users start with nothing and receive only what they need.

```mermaid
flowchart TD
    A[has_permission called] --> B{user is None?}
    B -->|Yes| DENY[Return False — denied]
    B -->|No| C{fetch effective permissions}
    C -->|Exception raised| DENY
    C -->|Success| D{permission in effective set?}
    D -->|No| DENY
    D -->|Yes| ALLOW[Return True — allowed]
```

**Every branch except one explicit match resolves to denied — there is no fail-open path.**

### Role explosion: the pressure at the edge of RBAC

RBAC works beautifully when roles map cleanly to job functions. It begins to buckle when your domain has fine-grained contextual rules that do not align with job titles.

Consider a content platform. You start with:

```
viewer, editor, publisher, admin
```

Clean. Then product says: "Editors should only be able to edit their own articles." Now you have contextual logic (ownership) that flat RBAC cannot express — a permission like `article:write` cannot encode "but only for articles you own." You either push the ownership check into the permission-check function (mixing RBAC with resource-level logic), or you keep it flat.

Then: "Premium editors can publish without approval; standard editors cannot." Now you have:

```
viewer, editor, editor-premium, editor-standard, publisher, admin
```

Then: "Some editors are also moderators and can delete anyone's articles." Then: "Regional managers can approve invoices only for their region." Then: "Contractors have all editor permissions except workspace:configure."

Each of these contextual exceptions spawns new roles, or starts being encoded as conditions inside the permission check, or leaks into business logic as `if user.role == "editor-premium" and article.tier == "premium"`. The role list grows from four to forty. Nobody fully understands who can do what. Onboarding a new employee means a 30-minute conversation about which obscure role to assign them.

This is role explosion, and it is not a sign that you built RBAC wrong — it is a sign that your domain has outgrown what flat RBAC can express cleanly. It is the pressure that motivates Attribute-Based Access Control (Rung 6), where policy is expressed as conditions over attributes rather than by enumerating named roles.

RBAC's sweet spot is domains where job functions map naturally to access needs, and where the number of distinct permission bundles is small (typically under a few dozen roles). Most CRUD apps, internal tools, SaaS platforms with a small set of plan tiers, and enterprise software with defined departments live comfortably in this range.

### Hierarchical roles: a spectrum

Flat RBAC — where each role's permission set is fully explicit — is the simplest and most auditable form. Many systems add role hierarchy: a "publisher" role inherits all permissions of the "editor" role automatically, which inherits from "viewer." This reduces redundancy in the role definitions and makes it obvious that higher roles subsume lower ones.

Hierarchical RBAC reduces the maintenance burden when you add a new base permission — you add it to "viewer" and every higher role automatically gains it — but it introduces a new reasoning burden: to understand what a "publisher" can do, you must walk the inheritance chain rather than reading a flat list. For systems with deep inheritance, this can become its own kind of opacity.

The spectrum runs:

- **Flat RBAC:** every role's permissions listed fully. Most explicit, easiest to audit, most redundant to define.
- **Hierarchical RBAC:** roles inherit from parent roles. More concise, slightly harder to audit.
- **Parameterized roles / scoped roles:** roles carry a scope parameter, like `editor:workspace-42`. This is where flat RBAC begins to blur into ABAC.
- **ABAC:** no roles at all (or roles as one attribute among many). Maximum expressiveness, maximum complexity. Rung 6 covers this.

The progression is a tradeoff between expressive power and auditability. RBAC audits cleanly ("who holds `article:publish`?") because the answer is a simple graph query. ABAC audits harder because the decision involves evaluating conditions against runtime attributes.

```mermaid
graph BT
    Viewer["viewer: article:read, report:read"]
    Editor["editor: + article:write"] -->|inherits| Viewer
    Publisher["publisher: + article:publish, report:export"] -->|inherits| Editor
```

**In hierarchical RBAC, a higher role's true permission set is the union of its own plus everything below it in the chain — you must walk the chain to know what a role can do.**

### Auditability: RBAC's structural strength

One of RBAC's most underappreciated properties is how well it answers the access review question: "Who can do what?"

To answer "who can approve invoices?" in a well-designed RBAC system:

1. Find every role that carries `invoice:approve`. (One database query or grep.)
2. Find every user assigned to those roles. (One more query.)

That's it. The answer is a list of names. No runtime evaluation. No attribute conditions to reason about. This makes RBAC systems friendly to compliance audits, where an auditor literally needs to sit across from you and walk through who has access to sensitive capabilities.

Access reviews — periodic certifications where a manager confirms their reports still need the roles assigned to them — are straightforward because the question "does Alice still need the editor role?" has a clear yes/no answer. There is no ambiguity about whether Alice qualified for `article:write` last Tuesday because of some context that no longer applies.

This auditability advantage is meaningful enough that many teams deliberately choose to stay with RBAC even when their domain starts pushing on its edges, accepting some role explosion rather than moving to ABAC and losing the clean "who can do what" story.

---

## The Workflow (Copy This)

Follow these steps when building RBAC into an application from scratch.

**Step 1: Enumerate all resources.**
List every noun your application manages. For a content platform: `article`, `user`, `invoice`, `report`, `workspace`. Be specific — if "document" and "template" have different access rules, they are different resources.

**Step 2: Enumerate all actions per resource.**
For each resource, list the verbs that make sense. Not every verb applies to every resource. A resource that can only be read gets only a `read` permission. Typical verbs: `read`, `write` (create/update), `delete`, `publish`, `archive`, `approve`, `invite`, `export`, `configure`. Keep the verb vocabulary small — if you have 20 verbs and 15 resources, you have 300 possible permissions and most combinations will be meaningless.

**Step 3: Write the full permission list as verb:resource pairs.**
Write them all down, one per line. This becomes your canonical permission registry. Every check in code should reference a string from this list and only from this list.

**Step 4: Group permissions into roles.**
Start from your real job functions or user types. Sketch each role's bundle. Verify that the role name describes a coherent identity — if you cannot explain in one sentence who belongs in this role, it may be a sign of premature role creation. Aim for the smallest set of roles that covers your real user types.

**Step 5: Verify coverage.**
For each permission, confirm at least one role holds it. Permissions that no role holds are dead capabilities — either delete them or add them to an appropriate role. For each role, verify no permission is obviously wrong — a "viewer" role carrying `workspace:configure` is a policy error.

**Step 6: Assign sample users.**
Before writing code, assign two or three sample users per role. For each user, trace their effective permissions. Ask: "Would a real person in this role be comfortable with exactly this access? Nothing more, nothing less?" This is a lightweight threat model for your authorization design.

**Step 7: Implement `has_permission` centrally.**
Write one function (or one middleware) that accepts a user (or user ID) and a permission string, loads the user's roles, collects the effective permission union, and returns a boolean. This is the only place in the codebase that knows how to evaluate role membership.

**Step 8: Write all checks against permissions, not role names.**
Every route handler, every service method, every API endpoint that needs authorization calls `has_permission(user, "verb:resource")`. No string comparison against role names. No `if user.role == "..."` anywhere in business logic.

**Step 9: Default deny.**
Ensure that any path through `has_permission` that does not find the permission explicitly present returns `false`. Verify this includes: null user, missing roles record, database error fetching roles, empty roles list.

**Step 10: Document and store the role definitions.**
Keep the permission list and role bundles somewhere version-controlled and human-readable. This is your policy document. It should be reviewable without running code.

---

## Produce the Artifact

Here is a complete worked example for a small content platform. This is the artifact this lesson's handle refers to — a permission list, role bundles, sample users, and one permission-level check.

```
# === PERMISSION REGISTRY ===
# Format: verb:resource
# All authorization checks reference this list and only this list.

article:read
article:write
article:publish
article:delete
article:archive

user:read
user:invite
user:deactivate

invoice:read
invoice:approve

report:read
report:export

workspace:configure


# === ROLE DEFINITIONS ===
# Each role is a bundle of permissions from the registry above.

Role: viewer
  Description: Read-only access to published content.
  Permissions:
    article:read
    report:read

Role: editor
  Description: Can draft and edit articles; no publishing rights.
  Permissions:
    article:read
    article:write
    report:read

Role: publisher
  Description: Full article lifecycle including publish and archive.
  Permissions:
    article:read
    article:write
    article:publish
    article:archive
    report:read
    report:export

Role: billing-manager
  Description: Read and approve invoices; no content permissions.
  Permissions:
    invoice:read
    invoice:approve

Role: admin
  Description: Full platform control including user management.
  Permissions:
    article:read
    article:write
    article:publish
    article:delete
    article:archive
    user:read
    user:invite
    user:deactivate
    invoice:read
    invoice:approve
    report:read
    report:export
    workspace:configure


# === SAMPLE USER ASSIGNMENTS ===

alice@example.com    → [editor]
bob@example.com      → [viewer]
carol@example.com    → [publisher]
dave@example.com     → [editor, billing-manager]   # editor + billing, no overlap
eve@example.com      → [admin]

# Dave's effective permissions (union of editor + billing-manager):
#   article:read, article:write, report:read,
#   invoice:read, invoice:approve


# === PERMISSION-LEVEL CHECK (Python pseudocode) ===

def get_effective_permissions(user_id: str) -> set[str]:
    """
    Load user's roles and return the union of all permissions.
    This is the only function that knows about role → permission mapping.
    """
    roles = db.query("SELECT role FROM user_roles WHERE user_id = ?", user_id)
    permissions = set()
    for role in roles:
        role_permissions = ROLE_DEFINITIONS[role.name]  # dict from role registry
        permissions.update(role_permissions)
    return permissions


def has_permission(user_id: str, permission: str) -> bool:
    """
    Deny-by-default: returns True only if permission is explicitly present.
    All authorization checks call this function — never check role names directly.
    """
    if not user_id:
        return False
    try:
        return permission in get_effective_permissions(user_id)
    except Exception:
        return False   # fail-closed: errors resolve to denied


# Example: protecting an API endpoint
def approve_invoice(current_user_id: str, invoice_id: str):
    if not has_permission(current_user_id, "invoice:approve"):
        raise HTTP403Forbidden("You do not have permission to approve invoices.")
    invoice = db.get_invoice(invoice_id)
    invoice.mark_approved(by=current_user_id)
    return invoice


# Note: this check is at the permission level — "invoice:approve" — not
# "if user.role == 'billing-manager' or user.role == 'admin'". If you later
# add a 'finance-officer' role that also carries invoice:approve, this
# check requires zero changes.
```

---

## Pitfalls

**Pitfall 1: Checking role names instead of permissions.**
The tell: your codebase contains `user.role == "admin"` or `"editor" in user.roles` outside of the central `has_permission` implementation.
Fix: Extract every role-name check and replace it with the corresponding permission check. Add a lint rule or code review checklist item that flags direct role-name comparisons in route handlers and service methods.

**Pitfall 2: The one mega-admin role.**
The tell: "admin" is assigned to roughly half the company, because it is the only role with access to the specific permissions each person actually needs. New employees get assigned admin because it is easier than figuring out the right minimal role.
Fix: Audit what each "admin" user actually uses. Create narrower roles that bundle only the needed permissions. Admin should exist but should be rare and reviewed — not the default escape hatch.

**Pitfall 3: Modeling data as roles.**
The tell: you have roles like `tenant-42-editor`, `project-99-viewer`, `region-west-approver` — role names that encode a specific data object's identity. Your role count is growing proportionally to your data.
Fix: Data-scoped access is not what flat RBAC is for. Either add a resource-level ownership check alongside the RBAC permission check (Rung 5), or move to a relationship-based model where the edge between a user and a resource carries the permission. Roles should map to job functions, not data rows.

**Pitfall 4: Baking environment conditions into roles.**
The tell: `editor-daytime`, `approver-US`, `viewer-free-tier`, `manager-after-probation`. Roles are proliferating because you are encoding time, geography, and account state into role names.
Fix: These conditions are attributes, not roles. When your role names start carrying conditions, you have hit RBAC's expressiveness ceiling. Consider whether ABAC, or a thin condition layer on top of RBAC, is the right next step. Do not keep spawning roles — the set will become unmanageable.

**Pitfall 5: Forgetting deny-by-default in error paths.**
The tell: `has_permission` returns `true` when the database query fails, on the grounds that "the user probably has access and we don't want to break their session." Or the function returns `true` for unrecognized permission strings, treating unknown permissions as implicitly allowed.
Fix: All exception paths in `has_permission` must return `false`. Unrecognized permission strings must return `false`. The cost of incorrectly denying a legitimate request (user sees a 403, contacts support) is far lower than the cost of incorrectly allowing an unauthorized one.

**Pitfall 6: Treating the role list as append-only.**
The tell: new roles are added whenever a contextual exception arises, but old roles are never retired. The role registry has accumulated dozens of roles, some of which no user holds, some of which overlap confusingly, and nobody is sure which are still relevant.
Fix: Treat the role registry as a versioned policy artifact. When you add a role, document why it exists and what user archetype it serves. Schedule periodic reviews — at least annually — to prune roles that no current user holds and merge roles whose permission sets are now identical.

---

## Terms Used

- **Authorization** — The decision about what an authenticated principal is allowed to do. Distinct from authentication (identity verification).
- **Principal** — Any entity (user, service, device) that can be assigned roles and evaluated for permissions.
- **Role** — A named bundle of permissions assigned to users. Represents a job function or user type. Has no intrinsic power; its power derives from its permissions.
- **Permission** — A fine-grained capability, expressed as a `verb:resource` pair, that code checks at enforcement points.
- **RBAC (Role-Based Access Control)** — An authorization model where permissions are grouped into roles and users are assigned roles. The decision logic walks user → roles → permissions.
- **Grant** — The act of adding a permission to a role, or adding a role to a user. An explicit, auditable action.
- **Revoke** — The removal of a permission from a role, or a role from a user.
- **Deny-by-default** — The posture that access is denied unless explicitly granted. Absence of a permission resolves to denied, not "unknown."
- **Least privilege** — The principle that a principal should hold exactly the permissions needed for their function — no more.
- **Verb:resource permission** — A naming convention for permissions that combines an action verb with a resource noun, such as `invoice:approve` or `article:publish`.
- **Role explosion** — The uncontrolled growth of the role registry as contextual exceptions are encoded as new roles rather than as attributes or conditions.
- **Audit log** — A tamper-evident record of who did what and when. RBAC's simple graph structure makes "who can do X" queries straightforward.
- **Access review** — A periodic process where role assignments are certified as still appropriate. RBAC supports this cleanly because role membership is a first-class, queryable record.
- **Fail-closed** — When a system encounters an error in the authorization path, it denies access rather than defaulting to allow.
- **Separation of duties** — The practice of requiring more than one principal (or role) to complete a sensitive operation, preventing unilateral abuse.
- **Subject** — In the context of an authorization check, the entity (user, service) requesting access.
- **Resource** — The object being accessed — an article, invoice, workspace, etc.
- **Action** — What the subject is trying to do to the resource — read, write, delete, approve.
- **Authorization** — The decision about whether the subject may perform the action on the resource.
- **403 Forbidden** — The HTTP status code indicating that the server understood the request but the authenticated principal is not authorized to perform it (as distinct from 401 Unauthorized, which means the request lacks valid credentials entirely).

---

## Going Deeper

**Read:**
- Review the OWASP Authorization Cheat Sheet for a practitioner-level checklist of common RBAC implementation mistakes.
- NIST Special Publication 800-162 provides the formal taxonomy of RBAC models (flat, hierarchical, constrained), useful when you need to decide which variant your system warrants.

**Practice:**
- Take an existing codebase you know well and grep for `role ==` or `roles.includes`. For each match, identify the underlying permission it is trying to enforce, name that permission as a `verb:resource` pair, and rewrite the check.
- Enumerate all the permissions in a small app you have built or use. How many distinct job-function-shaped bundles emerge naturally? If the number exceeds fifteen before you have modeled any contextual variation, ask yourself whether some of those are really attributes rather than roles.
- Try to define a role for a user who needs access to invoices only for their own department. Notice where flat RBAC forces you either to create a data-keyed role (`invoice:approve:dept-west`) or to push the condition into a separate check. That tension is the lesson.

**Bridge to Rung 4:**
You now know that authorization decisions depend on what permissions a user holds. But in most modern systems — APIs, microservices, mobile apps — the server does not look up the user's roles on every request. Instead, it reads from a token: a compact, signed data structure the client presents. That token carries **claims** about the user, and often carries **scopes** that describe what the token itself is permitted to do. Rung 4 asks: what is actually inside that token, how do you read it correctly, and when are the permissions it carries stale? The gap between "user has permission" and "token says user has permission" is where a whole class of authorization bugs lives.
