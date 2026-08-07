# The Authorization Seam
> Design the policy layer as a named architectural seam — one source of truth for filtering, enforcement, and capabilities — sized, audited, and explainable to the next engineer.

**Tier:** 10/10 - The Authorization Seam | **Lesson handle:** `the-authorization-seam`

## Intuition

You've spent nine lessons building pieces: a deny-by-default wall, a single policy function, query-layer checks, scope composition, capability endpoints, drift tests. Each piece was correct in isolation. This lesson is about the moment those pieces stop being "things we did" and become "the thing that is our authorization system" — a seam.

A seam, in the surgical sense, is where two tissues are joined so the join itself doesn't tear under stress. In software architecture, a seam is a boundary you can name, point at, and reason about independently of what's on either side of it. "The authorization seam" is the answer to the question: *if a new engineer joined tomorrow and asked "where does this app decide who can do what," could you point to one place?*

Most apps never get a real answer to that question. The answer is "it depends" — some checks live in middleware, some in route handlers, some in SQL WHERE clauses written by whoever touched that file last, some in React components that hide buttons. Nine lessons ago that was the two-place problem. This lesson closes the loop: it's not enough for the policy logic to be centralized in a file. The *seam* — the interface other code calls through, the tests that pin it, the review checklist that protects it — has to be a designed, sized, documented thing, or it will erode back into "it depends" within two quarters, one deadline-pressured PR at a time.

## What's actually happening

Think of the authorization seam as having three properties that must all hold simultaneously, and each one is cheap to lose without noticing:

**1. Single point of truth (structural).** Every place that needs a yes/no or a filtered set — route guards, query builders, capability responses, background jobs, admin tools — calls the same policy functions. Not "calls functions that happen to agree today." Calls *the same functions*, so agreement is guaranteed by construction, not by convention. This is lessons 3 through 7 wired together: `can(subject, action, resource)` for decisions, scope builders for filtering, and the capability serializer that reuses both.

**2. Enforced boundary (procedural).** New code cannot bypass the seam without someone noticing. This is the part most teams skip. It's not enough that the policy layer exists — you need a mechanism that makes it costly to write a raw `SELECT * FROM invoices WHERE id = ?` in a new route handler. That mechanism might be a lint rule that flags direct ORM calls in route files, a code review checklist item, a repository-pattern that only exposes scoped query methods, or an integration test suite (lesson 9) that would catch the resulting IDOR. Different teams pick different enforcement mechanisms; the point is that *some* mechanism exists and someone owns it.

**3. Auditable surface (observability).** When something goes wrong — a support ticket says "I could see another org's data" — there is one place to look, one policy function to read, one test suite to run to reproduce it, and ideally one log line that recorded the decision. If reconstructing "why did the server allow this" requires grepping five files and reading git blame, the seam has already failed even if the code happens to be correct today.

A useful mental model: the authorization seam is not a *file*, it's a *contract*. The contract says: "Every access decision in this system is computed by policy code that (a) is exercised the same way whether the caller is a filtered query, a route guard, or a capability endpoint, and (b) is tested adversarially with subject×resource×action coverage." A file can satisfy that contract today and fail it in six months if nobody's enforcing the boundary. Sizing, auditing, and explaining the seam — the three verbs in this lesson's brief — are how you keep the contract alive.

```mermaid
graph TD
    subgraph Seam["The Authorization Seam (one policy layer)"]
        POLICY["policy.can(subject, action, resource)"]
        SCOPE["policy.scopeFor(subject, resourceType)"]
    end

    ROUTE["Route guard"] --> POLICY
    QUERY["Query layer / repository"] --> SCOPE
    CAP["Capability endpoint"] --> POLICY
    JOB["Background job"] --> POLICY
    ADMIN["Admin tool"] --> SCOPE

    TESTS["Adversarial test matrix"] -.pins.-> Seam
    LINT["Lint rule / review gate"] -.guards boundary.-> ROUTE
    LINT -.guards boundary.-> QUERY

    style Seam fill:#2d3748,stroke:#63b3ed,stroke-width:2px,color:#fff
```
**Every caller reaches decisions through the same two functions — and two mechanisms (tests, boundary guard) keep it that way over time.**

> **Common misconception:** "We have a `policy.js` file, so we have an authorization seam." Having centralized logic is necessary but not sufficient. A seam that nothing prevents you from bypassing is a suggestion, not a wall. The question that separates a real seam from a policy file that's slowly being routed around is: *what happens when a new engineer, under deadline pressure, writes `db.query('SELECT * FROM orders WHERE id = ?')` directly in a route handler?* If the answer is "nothing, it merges," you have a policy file. If the answer is "the lint rule fails" or "the IDOR test catches it in CI," you have a seam.

## The workflow (copy this)

This is the workflow for designing (or auditing an existing) authorization seam — not for writing one more permission check.

1. **Inventory every access point.** List every place in the app that reads or writes a resource whose visibility depends on who's asking: HTTP routes, GraphQL resolvers, background jobs, admin CLI tools, webhooks, scheduled reports, CSV exports. This list is usually longer than people expect — exports and admin tools are the most commonly forgotten.

2. **Classify each access point by how it currently authorizes.** Three buckets: (a) calls the shared policy layer correctly, (b) has its own bespoke check, (c) has no check (relies on the UI not offering the option, or on "nobody would type that URL"). Bucket (c) is your IDOR backlog from lesson 5.

3. **Draw the seam boundary.** Decide, concretely, what sits on the policy side (subject/action/resource → decision, and subject/resourceType → scope) versus what sits on the caller side (routes, resolvers, jobs). The boundary is the API surface: usually two or three functions total. If your policy layer has thirty entry points, it's not a seam, it's a library — collapse it.

4. **Pick and install the boundary-enforcement mechanism.** Choose one that fits the codebase: a lint rule banning raw data-access calls outside the repository/query layer, a repository pattern where the only exported methods are pre-scoped, a required code-review checklist item, or (minimum viable) a CI test suite from lesson 9 with enough coverage that any bypass fails a test. Write it down somewhere a new engineer will find it — this lesson's "explain it" step.

5. **Migrate bucket (b) and close bucket (c).** For each bespoke or missing check, replace it with a call through the seam. This is mechanical once the seam API is stable — it's lessons 4-7's work applied access-point by access-point.

6. **Size the seam's test surface.** Not "add some tests" — build the subject×resource×action×tenant matrix from lesson 9 and make it a CI gate. The seam is only as trustworthy as the tests that would catch someone breaking it.

7. **Write the one-paragraph explanation.** A README section or ADR (architecture decision record) that says, in plain language: here is where authorization lives, here is the API, here is how we know it's not being bypassed, here is what to do when adding a new resource type. This is the artifact below.

```mermaid
flowchart TD
    A["Inventory every access point"] --> B["Classify: seam / bespoke / none"]
    B --> C["Draw the seam boundary\n(2-3 functions)"]
    C --> D["Install boundary enforcement\n(lint / repository pattern / CI gate)"]
    D --> E["Migrate bespoke checks\ninto the seam"]
    E --> F["Build the adversarial\ntest matrix as a CI gate"]
    F --> G["Write the seam explanation\n(README / ADR)"]
```
**This is an audit-and-consolidate loop, not a one-time build — repeat step 1 whenever a new resource type or access surface ships.**

## Produce the artifact

Write a **Seam Audit** — a single markdown document (`AUTHZ_SEAM.md` or an ADR) with four sections. Use your own app; if you don't have one handy, use a small multi-tenant SaaS example (projects, orgs, roles) to fill it in concretely.

**1. The access-point inventory table.**

| Access point | Type | Current state | Action needed |
|---|---|---|---|
| `GET /projects/:id` | route | calls `policy.can` | none |
| `GET /admin/export/all-invoices` | admin tool | no check | close IDOR gap |
| nightly `reconcile-billing` job | background job | bespoke `if (user.role === 'admin')` | migrate to `policy.can` |
| `projectsResolver` | GraphQL | calls scoped repository | none |

**2. The seam boundary definition.** Name the exact functions (signatures, not implementations) that make up the seam's public API. Two or three functions is the target. If you can't name them in one sentence each, the boundary isn't drawn yet.

**3. The enforcement mechanism, stated as a falsifiable claim.** Not "we're careful." Something like: *"Any route file that imports the ORM client directly (bypassing `repositories/`) fails `npm run lint:authz`."* Or: *"The IDOR test suite in `tests/authz-matrix.spec.ts` covers every route in the inventory table against every role × tenant combination; CI blocks merge on failure."* Write the actual command someone could run right now to verify the claim.

**4. The onboarding paragraph.** Three to five sentences a new engineer reads once: where the seam lives, why it's shaped this way, and the one rule to follow when adding a new resource ("add your resource type to the policy's resource map and a row to the test matrix — don't write a new check by hand").

Producing this document *is* the exercise — writing it forces you to discover buckets (b) and (c) from step 2 that you didn't know existed. Teams that skip writing it almost always find, on the day of an incident, that the seam had quietly grown a fourth or fifth access pattern nobody remembered to route through policy.

## Pitfalls

- **Treating "we have a policy file" as done.** The file is necessary; the enforcement mechanism that keeps new code routed through it is what actually protects you. Revisit the "what happens when someone bypasses it" question from the misconception box — if the answer is "nothing," the seam isn't real yet.
- **Forgetting non-HTTP access points.** Background jobs, admin CLIs, data exports, and webhooks are authorization surfaces too, and they're the ones without a UI reminding anyone to add a check. They're disproportionately where bucket-(c) gaps live.
- **Letting the seam's API surface sprawl.** If every new feature adds a new bespoke policy function instead of composing the existing role/org/resource scopes (lesson 6), the seam stops being one thing you can explain in a paragraph and becomes thirty things nobody remembers. Sprawl is the seam dying by a thousand additions, not one big bypass.
- **No owner.** A seam without a named owner (a person or team who reviews PRs that touch it) drifts. This doesn't need to be a full-time role — it can be "authz changes require review from X" in the CODEOWNERS file — but it needs to be someone's explicit job.
- **Confusing "audited once" with "audited."** The seam audit artifact is a snapshot. It goes stale the moment a new resource type ships without a matching row in the test matrix. The artifact's value is in being re-run, not in existing.
- **Building the seam but never testing the boundary itself.** Lesson 9 taught you to test the policy decisions. This lesson adds testing the *boundary* — a test that literally checks "does anything reach the database without going through the scoped repository," not just "does the policy function return the right answer when called correctly." A perfect policy function that half your routes forget to call is not a seam.

## Terms used

- **Seam** — an architectural boundary designed to be reasoned about, tested, and enforced independently of what's on either side of it; distinct from mere code organization.
- **Access point** — anywhere in the system a caller reads or writes a resource whose visibility should depend on who's asking (routes, resolvers, jobs, admin tools, exports).
- **Boundary enforcement mechanism** — the concrete thing (lint rule, repository pattern, CI gate, review checklist) that makes bypassing the seam costly or impossible rather than merely discouraged.
- **ADR (architecture decision record)** — a short, dated document explaining a structural decision and its rationale, meant to outlive the person who wrote it.
- **Seam audit** — the inventory + boundary + enforcement-claim + onboarding document produced by walking the workflow in this lesson.
- **Drift** (carried from lesson 8) — the state where enforcement and capability answers disagree because they were computed by separate code paths; the seam's entire purpose is making drift structurally impossible, not just tested-against.

## Going deeper

- Re-read lesson 3 ([One Policy, One Source of Truth]) and lesson 8 ([Killing Policy Drift]) back to back — this lesson is the organizational and process wrapper around what those two made technically possible. The seam is what stops the "one policy function" from becoming "one policy function, plus four exceptions" a year later.
- Look at how your team already enforces other cross-cutting boundaries — logging, error handling, database transactions — and reuse the same enforcement mechanism (lint rule, code owners, architecture test) for authorization rather than inventing a new one. Consistency in *how* boundaries are enforced makes each individual boundary easier to remember.
- If your codebase has an existing ADR (architecture decision record) practice, the seam audit from this lesson's artifact section is exactly ADR-shaped — write it as one and get it into whatever review process your other ADRs go through, so the next architectural decision that touches authorization has to reckon with it explicitly.
- Cross-reference the sibling guide on authorization models — that guide covers *what* the policy logic computes (RBAC, ABAC, ReBAC and their tradeoffs); this seam is *where* that logic lives and how it stays trustworthy regardless of which model you chose. Same for web-auth: authentication answers "who is this," the seam answers "what may they do," and the two must never be conflated in the same function.

## Check yourself

<details>
<summary>1. What's the difference between "a policy file exists" and "an authorization seam exists"?</summary>

A policy file is centralized logic. A seam additionally requires a boundary-enforcement mechanism that makes bypassing that logic costly or detectable (lint rule, repository pattern, CI test gate), plus an owner and a written explanation. Without enforcement, new code can and eventually will route around the policy file under deadline pressure, and nothing will flag it.
</details>

<details>
<summary>2. Why are background jobs and admin CLIs disproportionately likely to be in the "no check" bucket?</summary>

They have no UI reminding a developer that a permission decision is needed — there's no button to hide or route guard pattern to copy. They're often written later, by someone focused on the job's logic rather than its authorization surface, and they don't show up in a route-based audit if you only look at HTTP handlers.
</details>

<details>
<summary>3. What does it mean for a seam's API surface to "sprawl," and why is that a failure mode even if every individual check is correct?</summary>

Sprawl is when each new feature adds its own bespoke policy function instead of composing existing role/org/resource scopes, so the seam grows from two or three functions to dozens. Even if every function is individually correct, the seam stops being something one engineer can hold in their head or explain in a paragraph — which defeats the auditability property that makes it a seam rather than just more scattered logic.
</details>

<details>
<summary>4. Give a concrete, falsifiable way to state a boundary-enforcement claim (as opposed to "we're careful about this").</summary>

State the actual mechanism and how to verify it right now, e.g.: "Any file under `routes/` that imports the ORM client directly, bypassing `repositories/`, fails `npm run lint:authz`" or "`tests/authz-matrix.spec.ts` covers every access point in the inventory against every role × tenant pair and blocks merge in CI on failure." The test of a good claim is that someone could run a command today and get a pass/fail answer.
</details>

<details>
<summary>5. Why is the seam audit described as something to re-run, not something to file away after doing once?</summary>

The audit is a snapshot of access points and their state at one moment. Every new resource type, route, job, or export is a potential new access point that can land without a matching row in the test matrix or a call through the seam. Treating the audit as a one-time artifact lets exactly the kind of silent drift back in that the seam was built to prevent.
</details>

## TL;DR

- The authorization seam is a *designed, enforced boundary* — not just a centralized policy file — through which every access point (routes, jobs, admin tools, exports) reaches the same decision and scope functions.
- Three properties must all hold: single point of truth (structural), enforced boundary (procedural — bypassing costs something), and auditable surface (one place to look when something goes wrong).
- A policy file with nothing stopping new code from routing around it is a suggestion, not a seam.
- Workflow: inventory every access point → classify (seam / bespoke / none) → draw the boundary (2-3 functions) → install an enforcement mechanism → migrate the gaps → build the adversarial test matrix as a CI gate → write the one-paragraph explanation.
- The artifact is a Seam Audit: access-point inventory table, boundary API definition, a falsifiable enforcement claim with a runnable command, and a short onboarding paragraph.
- Background jobs, admin CLIs, and exports are the most commonly missed access points because nothing in the UI reminds anyone to add a check.
- Sprawl (bespoke checks accumulating instead of composing existing scopes) kills a seam's explainability even when every individual check is correct.
- The seam needs a named owner and needs to be re-audited as the system grows — it's a living contract, not a one-time build.
- This lesson closes the ladder: authentication (web-auth) answers who, the models guide answers what shape the rule takes, and this seam is where that rule lives, is enforced, and stays trustworthy.
