# Testing Authorization
> If you can't prove it denies, you don't know that it denies.

**Tier:** 9/10 - Testing Authorization | **Lesson handle:** `testing-authorization`

## Intuition

Most test suites are written by people who are trying to make the feature work. That's exactly the wrong posture for authorization tests, because authorization only exists to stop things from working — for the *wrong* caller. A test suite optimized for "does the happy path succeed" will pass forever while a broken-object-level-authorization hole sits three lines away, because nobody wrote the test that tries to fail on purpose.

Testing authorization is adversarial by nature. You are not the feature's advocate here — you are its attacker. You write the request that shouldn't work, and you assert that it doesn't. Every other kind of test in your suite asks "does this do what it's supposed to." Authorization tests ask "does this refuse what it's *not* supposed to" — and that requires a completely different mindset, because a missing negative test doesn't fail loudly. It just quietly leaves a door unlocked, and nothing turns red until someone opens it in production.

This lesson is about building that adversarial posture into a repeatable structure: a matrix that forces you to enumerate every subject × resource × action combination instead of trusting your memory, cross-tenant fixtures that catch the single most common real-world authz bug, and a CI gate that makes "no test coverage for this endpoint" a build failure instead of a silent gap.

## What's actually happening

By the time you're testing authorization, you already have (from earlier rungs in this ladder) a single policy function that both your query layer and your capability endpoints call — one source of truth, checked deep in the data layer, composing role/org/resource scopes, and immune to IDOR by construction. Testing authorization is not about re-deriving whether that policy is *correct* in the abstract; it's about proving, with executable assertions, that the policy actually produces the access decisions you believe it produces, for every combination of caller and target you care about — and that it keeps producing them after the next refactor.

There are three distinct things worth testing, and conflating them is why authz test suites end up both bloated and full of holes:

**1. Policy unit tests.** Call the policy function directly, in isolation, with synthetic subjects and resources. No HTTP, no database round-trip (or a minimal in-memory one). This is where the subject × resource × action matrix lives — it's cheap to run, cheap to extend, and it's the only place where testing every combination is actually tractable.

**2. Query-layer / repository tests.** Prove that the scoped query actually filters rows, not just that the policy function returns the right boolean. This catches the gap between "the policy says no" and "the SQL still joined across the tenant boundary." This is where cross-tenant fixtures earn their keep — two orgs, overlapping resource IDs, and an assertion that querying as org A never returns org B's rows.

**3. Endpoint / integration tests.** A smaller set of tests that hit the actual route with an authenticated-but-unauthorized request and assert the HTTP-layer behavior: status code, no data leakage in the error body, and — critically — that the capability the UI would have shown matches the enforcement result. This is where you catch policy drift at the seam between enforcement and capability-serving.

The temptation is to only write #3, because it feels the most "real" — you're hitting the actual API. But #3 is the most expensive to write and the slowest to run, so it's also the one people under-invest in once the deadline is close. The matrix belongs at layer #1, where it's cheap. Layer #3 should be a thin confirming slice, not where you first discover a subject×resource×action gap.

```mermaid
flowchart TD
    A[Policy unit tests] -->|cheap, exhaustive| B[Subject x Resource x Action matrix]
    C[Query-layer tests] -->|catches scoping bugs| D[Cross-tenant fixtures]
    E[Endpoint tests] -->|catches drift| F[Enforcement vs capability parity]
    B --> G[CI gate: coverage required per action]
    D --> G
    F --> G
    G -->|fails build| H[Merge blocked]
    G -->|passes| I[Merge allowed]
```
**Three layers of authz tests feed one CI gate — the matrix does the heavy lifting because it's the cheapest to make exhaustive.**

### The subject × resource × action matrix

The reason ad-hoc authz tests miss cases is that nobody sat down and enumerated the space. A matrix forces enumeration. The axes:

- **Subject** — every distinct role/relationship your policy branches on: owner, org-admin, org-member, org-member-of-a-different-org, unauthenticated, a user who was removed from the org after the resource was created (stale membership), a service account, etc.
- **Resource** — every distinct state the resource can be in that the policy cares about: draft vs. published, owned-by-self vs. owned-by-other, in-org vs. cross-org, soft-deleted, archived.
- **Action** — every distinct action the policy exposes: read, list, create, update, delete, and any resource-specific verbs (approve, publish, export).

You don't need the full Cartesian product of every possible value — you need every *policy branch* covered at least once, plus the adjacent cases that are one field-flip away from a correct branch (this is where bugs hide: the boundary, not the interior). A useful discipline: for every `if` in the policy function, there should be at least one test that exercises the true branch and one that exercises the false branch with as small a perturbation as possible from a passing case.

```mermaid
flowchart TD
    Start[Pick one policy branch] --> Q1{Does a test exist\nfor the true case?}
    Q1 -->|No| Fail1[Add it]
    Q1 -->|Yes| Q2{Does a test exist\nfor the false case,\none field away?}
    Q2 -->|No| Fail2[Add it]
    Q2 -->|Yes| Done[Branch covered]
```
**A policy branch isn't covered until both its grant case and its nearest-neighbor deny case have tests.**

> **Common misconception:** "I tested that an admin can do X and a regular user can't — that's authz tested." Role-only matrices miss the far more common bug class: a user with the *right role* but the *wrong scope* — an org-admin of Org A trying to touch a resource in Org B, or an owner whose ownership was revoked but whose session token is stale. Role alone is one axis of three. If your matrix only varies role while holding org and resource-state constant, you have not tested authorization — you've tested role-gating, which is a strict subset.

### Cross-tenant fixtures

IDOR and broken object-level authorization (rung 5) are the single most common authz bug in real systems, and the reason they slip through is almost always the same: single-tenant test fixtures. If your test database has one org, one set of users, and resource IDs that are never ambiguous, you can never write a test that catches "the query forgot to filter by org_id" — because there's nothing else for the query to accidentally return.

The fix is structural, not clever: every authz-relevant test suite needs a fixture set with **at least two tenants that overlap in every dimension except tenancy** — same resource shape, similar-looking IDs (ideally IDs that are adjacent or sequential if your system uses them, to catch enumeration), same role names, users with the same display name if your system allows that. The point is to make "same org" the *only* thing that distinguishes access, so any test that leaks across tenants is unambiguously a scoping bug, not a coincidence of the fixture data.

```mermaid
erDiagram
    ORG ||--o{ USER : has
    ORG ||--o{ RESOURCE : owns
    ORG {
        string id "org_a, org_b"
    }
    USER {
        string id
        string org_id FK
        string role
    }
    RESOURCE {
        string id "e.g. resource_42 in BOTH orgs"
        string org_id FK
        string owner_id FK
    }
```
**Two orgs with structurally identical, overlapping data is what makes a cross-tenant test capable of catching a real scoping bug.**

A minimal cross-tenant fixture test looks like this in pseudocode:

```
given: org_a with user alice (member), resource_42 owned by alice
given: org_b with user bob (admin), resource_42 owned by bob  // same local ID, different org
when: alice requests GET /resources/42 using org_a session
then: returns alice's resource_42, never bob's

when: alice requests GET /resources/42 using org_b's resource's real ID (bob's actual UUID)
then: 403 or 404 — not bob's data, regardless of alice's role in org_a

when: bob (org_b admin) requests GET /resources/42 using alice's real ID
then: 403 or 404 — org_b admin has no authority over org_a resources
```

That third case is the one people forget. It's tempting to assume "admin" implies broad access, but a well-scoped policy composes role with org — an org-admin's authority stops at their org's boundary (rung 6). If your cross-tenant fixtures don't include an admin-of-the-wrong-org case, you haven't actually tested that composition; you've only tested that regular members are scoped, and quietly assumed admins are exempt from needing the same proof.

### The default-deny CI gate

Deny-by-default (rung 2) is a design principle for the policy. A CI gate is what makes it an *enforced* principle for the test suite — because a design principle that nobody checks decays the first time someone is in a hurry.

There are two distinct gates worth having, and they catch different failure modes:

1. **Coverage gate: every action has a negative test.** For each route or query-layer function guarded by the policy, CI fails if there is no test asserting a denied case. This is a linting-style check, not a correctness check — it can be as simple as a script that walks your route table and cross-references it against a manifest of "authz test exists for this action" that your test suite populates as it runs. It won't tell you the test is *good*, but it will stop someone from shipping a new mutating endpoint with only a happy-path test.

2. **Regression gate: the deny-by-default property itself.** A single, cheap test (or small set of them) that doesn't test any specific feature but tests the *shape* of the policy function: call it with a subject/resource/action triple that matches nothing in the policy's rule table, and assert the result is deny, not throw-and-500, not undefined-behavior-that-happens-to-403. If someone later refactors the policy into a big `switch` and forgets a `default: deny`, this is the test that catches it — and it should catch it in isolation, without needing to know about any specific feature's rules.

```mermaid
flowchart TD
    PR[Pull request opened] --> T1{New/changed route\ntouches policy-guarded action?}
    T1 -->|No| Pass1[Gate passes]
    T1 -->|Yes| T2{Negative test exists\nfor this action?}
    T2 -->|No| Block1[CI fails: add denial test]
    T2 -->|Yes| T3{Default-deny regression\ntest still passing?}
    T3 -->|No| Block2[CI fails: policy fell through to allow]
    T3 -->|Yes| Pass2[Gate passes, merge allowed]
```
**Two independent gates: one demands coverage exists, the other proves the fallback is still deny.**

The coverage gate is the one teams skip because it feels like process overhead, but it's cheap to build once you already have the matrix — the matrix *is* the manifest. If your matrix is a data table (subject, resource-state, action, expected-result) that generates test cases programmatically, then "does every action appear at least once with expected-result = deny" is a one-line assertion over that same table, run as its own CI step separate from the feature tests themselves. That separation matters: you want the gate to fail on "nobody thought about the deny case for this new endpoint," not to be buried inside a feature test file where it's easy to silently skip.

## The workflow (copy this)

1. **Build the matrix as data, not as test functions.** A table of `{ subject, resourceState, action, expected }` rows, ideally in a format your test runner can iterate over (a fixture file, a `describe.each`/parameterized-test construct — whatever your framework supports). Data-first means adding a new case is adding a row, not writing new boilerplate.
2. **Enumerate axes from the policy function itself, not from memory.** Walk every conditional branch in the policy. For each branch, write down what subject property, resource property, and action it inspects. That list *is* your axis inventory — don't brainstorm axes separately from the code that will be tested.
3. **For every branch, add a true-case row and a nearest-neighbor false-case row.** The false case should differ from the true case by exactly one field where possible (same user, resource moved to a different org; same resource, user's role downgraded). This is what catches boundary bugs instead of only interior bugs.
4. **Build the two-tenant fixture set once, reuse everywhere.** Org A / Org B, overlapping resource shapes, overlapping-looking IDs. Every query-layer test and every endpoint test that touches authz pulls from this fixture set instead of ad-hoc single-tenant data.
5. **Write the cross-tenant IDOR tests explicitly**, including the "right role, wrong org" case (admin-of-B touching A's resource) — not just "user, wrong org."
6. **Write the query-layer tests separately from the policy-function tests.** Assert the policy function returns the correct boolean *and*, separately, that the actual scoped query never returns a cross-tenant row even when asked. These can disagree even when both individually look correct — that disagreement is exactly what you're testing for.
7. **Write the default-deny regression test** — an unmatched subject/resource/action triple must deny, tested in isolation from any specific feature.
8. **Write a thin slice of endpoint tests that assert enforcement and capability agree.** Same subject/resource combination, once through the actual guarded route (expect 403), once through the capability endpoint (expect the capability to say "not allowed"). This is the drift check from rung 8, made concrete as a test rather than an architectural claim.
9. **Wire the coverage check into CI as its own step**, failing the build if a policy-guarded action has zero deny-case rows in the matrix.
10. **Re-run the whole suite after any policy refactor** before merging, and treat a matrix test going from fail-then-pass (i.e., you had to fix something) as a signal to ask whether the same class of bug exists elsewhere in the matrix.

## Produce the artifact

Write an `authz-test-plan.md` (or inline PR description, if the surface is small) with these sections:

- **Axis inventory** — subject values, resource-state values, action values, each traced to the policy-function line/branch it corresponds to.
- **The matrix itself** — as an actual table or a link to the fixture file, not a description of one.
- **Cross-tenant fixture description** — what Org A / Org B look like, and explicitly list the "right role, wrong org" cases included.
- **The two CI gates** — where the coverage check lives, what the default-deny regression test asserts, and what "fails" looks like in CI output.
- **One paragraph naming what's deliberately out of scope** — e.g., rate-limiting, session-fixation, or other adjacent security concerns this test plan does not cover, so nobody mistakes "authz tested" for "auth tested" or "secure."

If you can produce that document for a real endpoint in your own codebase — not a toy example — you've internalized this rung. If you find yourself unable to fill in the axis inventory because the policy function doesn't have clean branches to enumerate, that's a signal to go back to rung 3 before writing more tests: you can't build an exhaustive matrix against policy logic that isn't itself structured enough to enumerate.

## Pitfalls

- **Testing only the happy path and one 403.** A single "unauthorized user gets 403" test gives false confidence — it proves the gate exists, not that it's positioned correctly for every subject/resource combination.
- **Single-tenant fixtures.** If your test data has one org, you structurally cannot write a test that catches cross-tenant leakage, no matter how many assertions you add.
- **Testing the policy function but never the query.** A policy function can return `false` correctly in a unit test while the actual repository method it's supposed to gate still executes an unscoped query — because nobody wired the check into the query layer at all. This is why layer #2 (query-layer tests) must exist independently of layer #1.
- **Mocking the policy function in endpoint tests.** If your endpoint tests stub out the policy check to always return `true` or `false`, you've disconnected the test from the actual enforcement code path — you're testing that your route calls *something*, not that the real policy produces the right answer. Endpoint-level authz tests should exercise the real policy function, not a mock of it.
- **Coverage theater.** A code-coverage percentage on the policy file tells you lines executed, not decisions verified — 100% line coverage is trivially achievable by calling the function once with any input while still missing the entire cross-tenant matrix.
- **Treating the default-deny test as redundant with feature tests.** It isn't. Feature tests exercise cases you thought of. The default-deny regression test exercises the case you didn't — an input matching no rule at all — which is exactly the shape of bug a refactor introduces silently.
- **Letting the CI gate be advisory.** A coverage check that logs a warning instead of failing the build gets ignored within a sprint. If the gate doesn't block merge, it isn't a gate.
- **Conflating "tested authz" with "tested auth."** Verifying a token is valid, a session hasn't expired, or a password is correct is authentication testing. None of it proves the right resources are scoped to the right callers once someone is logged in. Keep the two test surfaces distinct, and say so explicitly in your test plan so reviewers don't assume authn tests imply authz coverage.

## Terms used

- **Subject × resource × action matrix** — a systematic enumeration of every combination of caller identity/role, target-resource state, and requested operation that a policy needs to decide on, used to drive parameterized authz tests.
- **Cross-tenant fixture** — test data deliberately constructed with two or more tenants (orgs) that overlap in every dimension except tenancy, so that any test failure across tenants is unambiguously a scoping bug.
- **Broken object-level authorization (BOLA/IDOR)** — an authz bug where the server checks that the caller is authenticated but doesn't check that the caller is entitled to the *specific object* referenced by an ID in the request (rung 5).
- **Default-deny regression test** — a test that calls the policy with an input matching no explicit rule, asserting the fallback behavior is denial, independent of any feature-specific test.
- **Coverage gate** — a CI check verifying that every policy-guarded action has at least one negative (deny) test associated with it, distinct from code-coverage percentage.
- **Policy drift** — divergence between what the enforcement path denies and what the capability-serving path claims is allowed (rung 8); tested here via paired enforcement/capability assertions on the same input.
- **Nearest-neighbor false case** — a deny-case test constructed by changing exactly one field from a known-passing grant case, designed to catch boundary bugs rather than only interior ones.

## Going deeper

- Re-read rung 5 (IDOR & Broken Object-Level Authorization) before writing cross-tenant fixtures — the test plan here assumes you already understand *why* the bug happens at the query layer, not just how to assert against it.
- Re-read rung 8 (Killing Policy Drift) alongside the "endpoint tests" section above — the paired enforcement/capability test described here is the executable form of that rung's architectural claim.
- OWASP's API Security project maintains ongoing public material specifically on broken object-level authorization as a top real-world API vulnerability class; worth a look for concrete historical examples if you want more worked cases than fit in this lesson (verify current specifics yourself — exact rankings and examples change across editions).
- If your framework supports property-based testing, consider generating subject/resource/action combinations rather than hand-writing every matrix row — useful once the axis count grows past what's comfortable to enumerate by hand, though hand-enumeration of policy branches (step 2 in the workflow) is still the right starting discipline even if generation takes over later.

## Check yourself

1. Why is a single "unauthorized user gets a 403" test insufficient evidence that authorization is correctly tested?
2. What specifically does a cross-tenant fixture need to contain that a single-tenant fixture cannot provide, and what class of bug does that unlock testing for?
3. Why should query-layer tests exist separately from policy-function unit tests, given that the policy function is the single source of truth?
4. What does a default-deny regression test assert, and why is it not redundant with your feature-specific negative tests?
5. What's the difference between a coverage gate and a code-coverage percentage on the policy file — why is line coverage insufficient here?

<details><summary>Answers</summary>

1. It proves the gate exists somewhere, but says nothing about whether it's positioned correctly across every subject/resource combination — it doesn't catch the far more common bug of a wrong-scope grant (right role, wrong org/owner) rather than a fully unauthenticated request.
2. It needs two (or more) tenants with structurally overlapping data — similar or identical local resource shapes, overlapping-looking IDs, comparable roles — so that "same org" is the only thing distinguishing legitimate access. This unlocks testing for cross-tenant leakage / IDOR, which single-tenant fixtures cannot expose because there's no other tenant's data to accidentally leak.
3. Because the policy function returning the correct boolean in isolation doesn't prove the query layer actually calls it, or that the resulting scoped query is constructed correctly — a query can forget to apply a WHERE org_id clause even while the policy function itself is perfectly correct. The two can diverge, so both need independent proof.
4. It asserts that an input matching no explicit rule in the policy results in denial, not an accidental allow or a crash. It's not redundant with feature tests because feature tests only exercise cases someone thought to write — the default-deny test covers the case of *anything unanticipated*, which is exactly what a careless refactor (e.g., a switch statement missing its default branch) breaks silently.
5. A coverage gate checks that every policy-guarded action has at least one test asserting a *denied* outcome — a decision-coverage check. Code-coverage percentage only measures which lines executed, which can hit 100% by calling the policy function once with any single input, without ever proving a cross-tenant or wrong-role case was denied.

</details>

## TL;DR

- Authz testing is adversarial: you write the request that shouldn't work and prove it doesn't — this is a different posture from feature testing.
- Test at three layers: policy-function unit tests (cheap, exhaustive), query-layer tests (catch scoping gaps), and a thin slice of endpoint tests (catch drift between enforcement and capabilities).
- Build a subject × resource × action matrix as *data*, derived from the actual branches in your policy function — not from memory.
- For every policy branch, test the true case and a nearest-neighbor false case (one field flipped) to catch boundary bugs, not just interior ones.
- Cross-tenant fixtures need two tenants with overlapping data shapes and IDs — this is the only way to structurally test for IDOR/BOLA leakage.
- Always include the "right role, wrong org" case — an admin of Org B touching Org A's resource — not just "wrong-org regular user."
- A default-deny regression test (unmatched input → deny, tested in isolation) catches what feature tests can't: the case nobody thought of.
- Wire a coverage gate into CI that fails the build if a policy-guarded action has no negative test — advisory checks get ignored.
- Don't mock the policy function in endpoint tests, and don't mistake code-coverage percentage for decision coverage.
- Keep authn tests and authz tests explicitly separate — proving login works proves nothing about whether the right resources are scoped to the right caller.
