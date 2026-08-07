# Killing Policy Drift
> The enforcement path and the capability path can never disagree if — and only if — both are function calls into the same policy.

**Tier:** 8/10 - Killing Policy Drift | **Lesson handle:** `killing-policy-drift`

## Intuition

Picture two clocks on the same wall, both wound by hand. For a while they agree. Then one gets bumped, or wound a little enthusiastically, and now it's three minutes fast. Nobody notices until someone shows up early to a meeting that already ended.

That's what happens when "can the UI show this button" and "can the server let this request through" are two separate pieces of logic instead of one. They start in sync because whoever wrote them was thinking about the same feature at the same time. Then six months later someone adds a role, or a new resource type, or a "just for now" exception, and they touch one clock and not the other. The bug that results is almost never loud. It's quiet: a button that shows for someone who can't actually use it (annoying, a support ticket), or worse, a button that's hidden but the underlying request still succeeds if you know the URL (a security hole, and an audit finding).

Lesson 3 established the fix in principle: one policy function that both sides call. This lesson is about proving it — not "we designed it to be one policy," but "we can point to a test that would fail the day someone tries to make it two policies again." Designing for an invariant and defending an invariant are different jobs. This lesson is the second one.

## What's actually happening

Drift is not a bug in either path. Each path can be perfectly correct in isolation and you still get drift, because "correct" was defined twice, by two people (or by the same person on two different days), against two different mental models of the rules.

Concretely, drift shows up in a codebase as duplicated *predicates* — the same boolean question about "can this actor do this thing to this resource" answered in more than one place:

```
// capability path (renders the UI)
function canEditPost(user, post) {
  return user.id === post.authorId || user.role === 'admin';
}

// enforcement path (guards the mutation)
function assertCanEditPost(user, post) {
  if (user.role !== 'admin' && user.id !== post.authorId) {
    throw new ForbiddenError();
  }
}
```

Read those twice. They agree today. But they're two independent expressions of the same rule, written with different operators (`===` vs `!==`, `||` vs the negated `&&`), sitting in different files, probably touched by different people at different times. There is nothing in the code that forces them to keep agreeing. The compiler doesn't know they're supposed to be the same statement — it just sees two functions that happen to return the same thing for the inputs someone thought to test.

Now a product manager asks for a new rule: editors assigned to a post's team can also edit it, not just the author. Someone opens `assertCanEditPost`, adds the team check, ships it, tests pass because the test suite calls the mutation directly. Nobody opened `canEditPost`. The UI still hides the edit button from team editors. That's the *soft* failure — annoying, discoverable, cheap to fix once someone complains.

The dangerous direction is the reverse: someone updates `canEditPost` to loosen a rule (maybe for a demo, maybe because they misread the ticket) and doesn't touch `assertCanEditPost`. Nothing breaks. No test fails, because there was never a test asserting the two functions had to move together — only tests that each function does the right thing *according to itself*. The UI shows a button, the button works, and everyone moves on. The forgotten twin was the enforcement path, and it just quietly got more permissive without anyone deciding that on purpose. This is drift as a security bug, and it's the kind that survives code review because the diff looks small and reasonable in isolation.

The one-policy design from Lesson 3 removes the *possibility* of writing two predicates, by making there be only one function to import. But "we removed the possibility" is a claim about architecture, and claims about architecture rot the moment someone under deadline pressure adds a second call site "just this once, I'll refactor later." Killing drift means adding a mechanical backstop that doesn't rely on everyone remembering the architecture — a test, a lint rule, or a runtime check that fails loudly if a second predicate for the same decision ever gets written.

```mermaid
flowchart TD
    A["Feature: user wants to edit a post"] --> B{"Where is 'canEdit' decided?"}
    B -->|"One call site: policy.can(user, 'edit', post)"| C["UI capability check"]
    B -->|"Same call site"| D["Server enforcement check"]
    C --> E["Both read the same policy.ts"]
    D --> E
    E --> F["Change the rule once -> both paths update together"]
    B -->|"Two call sites: hand-written predicate in each path"| G["UI predicate v1"]
    B -->|"Two call sites"| H["Enforcement predicate v1"]
    G -.->|"edited independently"| I["UI predicate v2 (drifted)"]
    H -.->|"never touched"| J["Enforcement predicate v1 (stale)"]
    I --> K["Drift: UI and server disagree"]
    J --> K
```
**Takeaway: drift isn't a bug you catch in review — it's the structural default whenever two call sites exist for one decision; one call site is the only cure.**

> **Common misconception:** "We enforce on the server, so the UI predicate is just cosmetic and drift there doesn't matter." Drift toward the UI *showing* a forbidden action is annoying but safe — the server still blocks it. Drift the other way — the UI *hiding* an action that the server would actually allow — is invisible to users and testers alike, and it's exactly the direction that lets a stale, overly-permissive enforcement rule survive undetected for months, because nobody's poking at it through the hidden UI. The two directions of drift are not equally dangerous, and "at least the server is safe" is not evidence the server stayed correct.

## The workflow (copy this)

The goal isn't just "use one policy function" (that's Lesson 3). It's building the thing that proves you're still using it.

**1. Identify every decision the app makes about "can X do Y to Z."**
Grep for role checks, ownership checks (`.userId ===`, `.ownerId ===`), and any `if` that guards a mutation or a rendered control. Each one is a candidate policy decision. If you find the same shape of check in more than one file for the same action, you already have drift — this step alone often surfaces it before you write a single test.

**2. Confirm there is exactly one policy entry point per decision.**
Not one *file* — one *function signature* that both the capability endpoint (Lesson 7) and the query-layer / route guard (Lesson 4) call, with the same arguments, and no local re-derivation of the boolean anywhere else. If the UI check takes `(user, post)` and the server check takes `(user.role, post.authorId, post.teamId)`, they are not calling the same policy even if they live in the same file — they've each been handed a hand-picked subset of state, which is its own form of drift risk.

**3. Write a drift test: run both paths against the same fixture matrix and assert they agree.**
This is the mechanical backstop. For a representative grid of (subject, resource, action) triples, call the capability path and the enforcement path and assert their answers are identical. This test should be *agnostic* to what the policy currently says — it doesn't assert "admins can edit," it asserts "whatever the enforcement path decided, the capability path decided the same thing." That framing is what makes it catch drift instead of just re-testing the policy's content (Lesson 9 covers testing the policy's content; this test is narrower and structural).

```javascript
// drift.test.js — asserts agreement, not correctness
const subjects = [ownerUser, otherMemberUser, adminUser, outsiderUser];
const resources = [ownPost, teammatePost, otherOrgPost];
const actions = ['view', 'edit', 'delete'];

for (const subject of subjects) {
  for (const resource of resources) {
    for (const action of actions) {
      test(`${subject.role}/${action}/${resource.id}: capability and enforcement agree`, () => {
        const capabilityAnswer = policy.can(subject, action, resource);      // UI path
        const enforcementAnswer = policy.assertCan(subject, action, resource) // server path
          .then(() => true).catch(() => false);
        expect(capabilityAnswer).resolves.toBe(enforcementAnswer);
      });
    }
  }
}
```

If `policy.can` and `policy.assertCan` are two different functions, this test is really testing "did we implement both halves consistently by hand" — which is better than nothing but still lets drift creep back in on the next change. The stronger version makes `assertCan` a thin wrapper: `assertCan(...) { if (!can(...)) throw new ForbiddenError() }`. Then the drift test isn't proving two implementations agree, it's proving the wrapper still wraps — which is nearly impossible to break by accident.

**4. Add a static check that forbids a second predicate from ever being written.**
Tests catch drift once it's introduced and someone runs the suite. A lint rule or a code-review checklist item ("no `.role ===` or `.userId ===` checks outside `policy.ts`") catches it before it's merged. Grep-based CI checks are cheap here: fail the build if an authorization-shaped conditional appears outside the policy module.

**5. Re-run the drift test on every policy change, not just every code change.**
Drift often isn't introduced by refactoring — it's introduced by a one-line rule change that someone assumes is "obviously" symmetric (loosen the enforcement rule, forget the capability rule reads the same constant). Wire the drift test into CI so it runs on the same trigger as everything else; don't make it a manual step someone remembers to run.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Policy as policy.ts (single source)
    participant CI as CI: drift test
    participant Cap as Capability endpoint
    participant Enf as Query-layer enforcement

    Dev->>Policy: edits rule (e.g. add team-editor access)
    Note over Policy: one function changed
    CI->>Policy: runs fixture matrix
    Policy->>Cap: policy.can(subject, action, resource)
    Policy->>Enf: policy.assertCan(subject, action, resource)
    CI->>CI: compare Cap answer vs Enf answer, all fixtures
    alt agree on every fixture
        CI-->>Dev: green — safe to merge
    else disagree on any fixture
        CI-->>Dev: red — drift detected, blocked
    end
```
**Takeaway: the drift test's job is to fail loudly the moment the two paths could disagree, before that disagreement ships.**

## Produce the artifact

Take a resource type from your own app (or the running example: posts owned by a user, editable by the author, an assigned team member, or an admin) and produce:

1. **The single policy module** — `policy.ts` (or equivalent) exporting `can(subject, action, resource)` and a thin `assertCan` wrapper built on top of it. No other file in the app contains a role check or ownership comparison for this resource.
2. **The two consuming call sites** — the capability endpoint from Lesson 7 calling `can(...)`, and the query-layer guard from Lesson 4 calling `assertCan(...)` (or filtering with `can(...)` directly at the row level).
3. **The drift test file** — the fixture-matrix test from step 3 above, actually runnable, actually asserting agreement rather than asserting specific outcomes.
4. **One deliberately broken commit, reverted** — as a gut-check, temporarily hand-write a second predicate somewhere (simulate the mistake), run the drift test, confirm it fails, then revert. If your drift test passes with a stray second predicate in place, it isn't testing what you think it's testing — go back and tighten it before trusting it.

That fourth artifact is the actual proof. A drift test that has never been watched to fail is a test you're hoping works, not one you know works.

## Pitfalls

- **Testing agreement only at the "happy path" fixtures.** If your matrix only covers "owner can edit their own post," you've tested that the policy is non-empty, not that the two paths agree in the disagreement-prone cases: cross-org resources, soft-deleted resources, resources mid-transfer between owners. Drift hides in edges, not centers.
- **Making `assertCan` its own implementation "for performance."** A common rationalization: "the enforcement path needs to short-circuit for speed, so it can't just call `can`." Usually untrue — a boolean check is cheap — and even where it's true, wrap the fast path in a test that proves it's equivalent to the slow one, don't just diverge silently.
- **Treating the capability endpoint as advisory and skipping it in the drift test.** If the UI derives its own boolean from raw user/resource fields instead of calling the capability endpoint's `can`, you've reintroduced a second predicate through the frontend, and no server-side drift test will ever see it. The drift test has to include the actual code path the UI runs, not a server-side stand-in for it.
- **Drift tests that only run when someone remembers.** A drift test not wired into CI is a drift test that exists in the repo's history as evidence you cared once, not as a running invariant. It must fail the build.
- **Conflating "drift test" with "policy correctness test."** The drift test proves two paths agree with *each other*. It says nothing about whether the policy itself is right — an admin-can-do-everything bug would pass a drift test cleanly, because both paths would agree that admins can do everything. Lesson 9's adversarial testing is what catches that; this lesson's test is narrower on purpose, and conflating the two gives false confidence.
- **Forgetting that "one policy" includes the data it reads.** If `can()` reads `resource.orgId` from a value the capability path fetched fresh but the enforcement path fetched from a stale cache, the two paths can call the identical function and still disagree, because they handed it different inputs. Drift can live one layer below the policy function, in what feeds it.

## Terms used

- **Policy drift** — the state where the capability path and the enforcement path, which are supposed to derive from one rule, have diverged and now answer the same question differently.
- **Capability path** — the code that answers "what may this user do," consumed by the UI (Lesson 7).
- **Enforcement path** — the code that answers "is this specific request allowed," consumed by the route/query layer (Lesson 4).
- **Fixture matrix** — a deliberately constructed grid of (subject, resource, action) combinations chosen to exercise edge cases (cross-tenant, cross-role, boundary ownership), used to drive both correctness and drift tests.
- **Thin wrapper** — an enforcement function implemented as nothing but "call the capability function, throw if false," which structurally prevents the two from diverging rather than merely testing that they haven't.
- **Static check / lint rule** — a build-time (not test-time) guard that rejects a class of code pattern (e.g., a role comparison outside the policy module) before it can be merged, catching drift-by-construction earlier than a runtime test can.

## Going deeper

- Reread Lesson 3 ("One Policy, One Source of Truth") — this lesson is that one's proof obligation. If Lesson 3's design isn't in place, there's nothing here to test.
- Reread Lesson 7 ("Capability Endpoints") for what the capability path's contract actually returns — the drift test's left-hand side is exactly that contract.
- Property-based testing (if your stack has a library for it — e.g., fast-check in JS, Hypothesis in Python) is a natural fit for the fixture matrix: instead of hand-picking subject/resource/action combinations, generate random ones from your domain's real shapes and assert agreement on every generated case. This finds edge cases a hand-written matrix misses.
- The general software concept this lesson is an instance of is "single source of truth enforced by structure, verified by test" — the same pattern shows up in schema validation (one schema drives both client and server validation) and in feature flags (one evaluation function drives both what's shown and what's allowed). If you've solved drift in one of those domains before, the instinct transfers directly.

## Check yourself

<details>
<summary>1. Two functions, `canEditPost` and `assertCanEditPost`, currently return consistent answers for every case your team has thought of. Why isn't that enough to call policy drift "solved"?</summary>

Because "consistent for every case we thought of" is a property of the current moment and the current authors' attention, not a structural guarantee. The two functions are independent expressions of the same rule; nothing in the code prevents someone from editing one without the other, and nothing catches it when they do except someone happening to test the exact case that diverged. Structural guarantees (one function, or a thin wrapper) plus a drift test that would fail on divergence are what make it solved, not current agreement.
</details>

<details>
<summary>2. Which direction of drift is more dangerous: the UI showing an action the server would actually reject, or the UI hiding an action the server would actually allow? Why?</summary>

The UI hiding an allowed action is more dangerous. The UI showing-but-server-rejecting direction is self-correcting — a user clicks it, gets an error, someone files a bug, it gets fixed. The UI hiding-an-allowed-action direction is invisible: nobody clicks a button that isn't there, so nobody discovers the underlying enforcement rule has drifted permissive, and it can sit there as an unnoticed security hole (anyone who bypasses the UI, e.g. via direct API calls, gets access nobody intended).
</details>

<details>
<summary>3. A teammate says: "Our drift test passes, so our policy is definitely correct." What's wrong with that claim?</summary>

The drift test proves the capability path and the enforcement path agree with each other — it says nothing about whether what they agree on is actually right. A bug where the policy is too permissive (e.g., every authenticated user is treated as an admin) would pass a drift test cleanly, because both paths would consistently return "allowed." Proving agreement and proving correctness are different tests; correctness is Lesson 9's adversarial testing, not this lesson's drift test.
</details>

<details>
<summary>4. Why does making `assertCan` a thin wrapper around `can` (rather than a separately-written function that happens to agree) matter for the strength of your drift guarantee?</summary>

A separately-written function that "happens to agree" is only proven to agree at the moments someone tests it — the guarantee is only as strong as the test suite's coverage of the fixture space, and untested edges can silently diverge. A thin wrapper (`assertCan(...) { if (!can(...)) throw }`) makes divergence structurally impossible: there's only one implementation of the boolean logic, and the wrapper can't disagree with the thing it calls. The drift test on a thin wrapper is then testing that the wrapper still wraps (i.e., nobody sneaked custom logic into it), not re-deriving agreement from scratch every time.
</details>

<details>
<summary>5. Your CI drift test has never once failed since it was written. Is that reassuring? What's the one thing you should do to trust it?</summary>

Not automatically reassuring — a test that has never failed might be a test that can't fail, i.e., it isn't actually exercising the disagreement case it claims to catch. The one thing to do is deliberately break the invariant (hand-write a second, slightly different predicate somewhere) and confirm the test goes red, then revert. A drift test you've never watched fail is a test you're hoping works, not one you've verified works.
</details>

## TL;DR

- Policy drift happens when the UI's "what may I show" and the server's "what will I allow" are two independently-maintained predicates instead of two callers of one policy function — they start in sync and rot apart under normal, well-intentioned edits.
- Drift toward the UI over-showing is safe and self-correcting (server still blocks it, users report the error); drift toward the UI under-showing is dangerous and invisible (an unnoticed, overly-permissive server rule sits unexercised).
- The structural fix is a single policy function (`can(subject, action, resource)`) with enforcement implemented as a thin wrapper over it, not two hand-synchronized implementations.
- The proof is a drift test: run a fixture matrix of (subject, resource, action) through both the capability path and the enforcement path and assert they agree — this tests agreement, not correctness.
- Correctness (is the policy's content actually right) is a separate concern, covered by adversarial testing in Lesson 9 — don't conflate the two or you'll get false confidence from a passing drift test.
- Validate the drift test itself by deliberately breaking the invariant once, confirming red, then reverting — an untested test is an assumption, not a guarantee.
- Wire the drift test into CI so it runs on every change, especially rule-only changes that "obviously" affect both paths symmetrically — that assumption is exactly where drift sneaks in.
- Watch for drift one layer below the policy function too: identical policy code fed different (stale vs. fresh) input data will still disagree.
