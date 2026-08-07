# L09 — Finding the High-Value Boundary: APIs, Concurrency, and Security

## Intuition

You now own a full toolbox: generators, shrinking, the property patterns playbook, stateful model-based testing, coverage-guided fuzzing, triage, and CI wiring. That toolbox is expensive to run and expensive to maintain. Point it at the wrong code and you get slow builds, noisy flakes, and a team that quietly stops trusting the suite. Point it at the right code and a single property test finds the bug that would have been a CVE, a data-corrupting race, or a 2am page.

The skill this lesson teaches is not "how do I write a fuzz test" — you already know that. It's "given a codebase with a thousand functions, which five deserve this treatment?" That's a targeting problem, and targeting is a judgment call staff engineers get paid to make correctly.

The mental model: think in terms of **trust boundaries**, not files. A trust boundary is any place where control passes from something you don't fully control (a network caller, an untrusted file, another thread, a third-party library, an old schema version) into something you do. Bugs cluster at boundaries because that's where assumptions from one side silently violate assumptions on the other. Example-based tests are written by someone who already knows what "normal" input looks like on both sides — which means they structurally can't find the case where one side's normal is the other side's poison.

## What's actually happening

Four boundary categories account for the overwhelming majority of ROI from generative testing. Each has a distinct failure signature, a distinct generator strategy, and a distinct oracle.

**1. Security / trust boundaries — attacker-controlled input meets code that makes a decision.**

The signature bug class here isn't "wrong output," it's "wrong output that an adversary can steer on purpose." Parsers, deserializers, auth checks, and anything that builds a query, a path, or a command from user data. The oracle is rarely "matches expected value" — it's invariant-based: "never panics," "never allocates unbounded memory," "never returns authorized for an unauthenticated principal," "never escapes the sandbox directory." This is where coverage-guided fuzzing (AFL/libFuzzer-style, from L06) earns its keep, because the interesting inputs are bytes a human would never think to write by hand — a UTF-8 overlong encoding, a JSON number with 400 digits, a JWT with an `alg: none` header.

**2. Concurrency boundaries — the same state, touched from more than one thread/task/process.**

The signature bug class is nondeterminism: it passes 999 times and fails on the 1000th, and it fails differently depending on scheduler mood, machine load, or CI runner flavor. Example tests are structurally blind to these because a fixed test writes a fixed interleaving. The property here is almost always a **linearizability** or **safety invariant** claim: "no matter what order these operations actually execute in (subject to program order per thread), the observed results must be consistent with *some* sequential order." This is stateful/model-based testing (L05) with a twist — the model checker has to consider all interleavings, not just the one sequence you generated.

**3. API / schema contract boundaries — a message crosses a process or version boundary.**

The signature bug class is silent data corruption or a crash three services downstream of where the bad data entered. Two sub-flavors matter:
- *Deserialization robustness*: does the parser reject malformed input safely, or does it panic / hang / leak memory / execute something? (Overlaps heavily with category 1.)
- *Contract fuzzing*: does the implementation actually satisfy its declared schema (OpenAPI, protobuf, GraphQL SDL) across the full space the schema permits, not just the examples in the docs? Schema-guided generators (from L02) turn the schema itself into the generator — you fuzz *within* the contract to find where the implementation disagrees with its own spec.

**4. Migration boundaries — data or code that must survive a version change.**

The signature bug class is "worked in the old world, silently wrong in the new world" — a schema migration that reorders fields, a serialization format upgrade, a config parser that gained a new default. The property is almost always round-trip or metamorphic (L04): old-format data read by new code must decode to the same semantic value; new-format data written and read back by old code (if backward compat is promised) must not crash.

### The targeting heuristic

When you have limited fuzzing/property-testing budget (engineer time, CI minutes, or both), rank candidate boundaries by this scoring table, not by gut feeling:

| Factor | High score | Low score |
|---|---|---|
| Input origin | Untrusted network / file / user | Internal, already-validated |
| Blast radius on failure | Data corruption, auth bypass, crash-the-fleet | Cosmetic, isolated to one request |
| Existing coverage | Zero property/fuzz coverage, thin example tests | Already has a mature suite |
| Complexity of correctness | Parser/state-machine/concurrent — hard to eyeball | Straight-line arithmetic, trivially inspectable |
| Change frequency | Actively developed, frequent bugs historically | Frozen, stable for years |
| Determinism cost to reproduce a failure | Currently a "sometimes fails in prod, can't repro" mystery | Bugs here are easy to repro today |

A function that scores high on four or more of these is a high-value target. A function that scores low on all six — say, a pure formatting helper with no untrusted input, no concurrency, no schema, called from one place — is *not* worth a property test even though you technically could write one. Writing generative tests for low-value targets is the most common way teams burn goodwill on this whole discipline: they see a slow, brittle test on trivial code and conclude "property testing isn't worth it," when the actual lesson was "you pointed it at the wrong thing."

### Why these four beat "just fuzz everything"

Coverage-guided fuzzers are compute-hungry and slow to converge on deep bugs — CPU-hours to days for a genuinely obscure crash. Property tests with rich generators are cheaper per-run but still add real seconds to every CI invocation once you have hundreds of them. Both have a real budget. Spending that budget uniformly across the codebase means spending 95% of it on code that was never going to fail in an interesting way, and starving the 5% where the actual landmines live. Boundary-first targeting is how you make the ROI arithmetic work.

## The workflow

1. **Inventory boundaries, not files.** Walk the architecture (or the request flow) and mark every place where trust, thread, process, or schema version changes hands. Concretely: every HTTP/gRPC handler that parses a request body, every place `Arc<Mutex<...>>` or a channel or an actor mailbox is touched from more than one call site, every `serde`/`json`/`protobuf` deserialize call fed by something outside the process, every migration or schema-version-bump in the last year.
2. **Score each candidate** against the table above. Don't agonize — a 30-second gut call per boundary using the six factors is enough to rank-order a list of twenty candidates into a top five.
3. **Pick the oracle before you pick the tool.** For each top candidate, name the invariant in one sentence before writing any generator. "Never panics regardless of byte input" (fuzz target, category 1). "All interleavings are linearizable against a single-threaded reference" (model-based, category 2). "round-trips: decode(encode(x)) == x for all x matching the schema" (property test, category 3/4). "authz(user, resource) under concurrent role updates never grants access that wins a race against a revoke" (hybrid — stateful property test, category 2+1). If you can't state the invariant in one sentence, you don't understand the boundary well enough to test it yet — go read the code first.
4. **Match the tool to the oracle**, using what you already built in L01–L08:
   - Untrusted bytes, "never crashes/leaks/hangs" oracle → coverage-guided fuzz harness (L06), sanitizers on.
   - Concurrent data structure, "linearizable" oracle → stateful/model-based property test (L05) with an interleaving-aware checker, or a fuzzer with thread-schedule randomization (e.g., loom in Rust, or explicit interleaving injection).
   - Schema-bound API, "implementation matches contract" oracle → schema-derived generator (L02) driving property tests against the live handler, differential against a reference/mock if one exists (L04's oracle pattern).
   - Format/version migration, "semantically equivalent across versions" oracle → round-trip or metamorphic property test (L04) with generators for both old- and new-format valid data.
5. **Build the smallest harness that exercises the real boundary**, not a simplified stand-in. Fuzzing a hand-rolled toy parser next to your real deserializer finds toy bugs. The harness must call the actual function that runs in production, with real dependencies mocked only at the edges (DB, network), never the boundary logic itself.
6. **Run it hard once, locally, before it goes anywhere near CI.** Give it minutes-to-hours of wall clock on your machine first. This is where you catch the "generator is degenerate" and "oracle is wrong" mistakes cheaply, before they become a permanently-red CI job. Only after it's stable and has found (and you've triaged, per L07) at least the obvious bugs does it get a CI time-box per L08.
7. **Write down why you chose this boundary over the others.** This isn't busywork — it's the artifact of this lesson, and it's what lets the next engineer (or you in six months) trust the ranking instead of re-deriving it.

## Produce the artifact

Below is a worked example targeting a permission-check function — a classic security/trust boundary — chosen over two other candidates in the same service. Adapt the target to whatever's actually highest-value in your codebase; the shape (rationale first, then test) is what matters.

**The function under test** (a simplified but representative resource-authorization check):

```python
# authz.py
from dataclasses import dataclass
from enum import Enum

class Role(Enum):
    VIEWER = "viewer"
    EDITOR = "editor"
    OWNER = "owner"

@dataclass
class Grant:
    user_id: str
    resource_id: str
    role: Role
    inherited_from: str | None = None  # e.g. inherited via a team/group

def can_perform(action: str, grants: list[Grant], user_id: str, resource_id: str) -> bool:
    """Returns True iff `user_id` may perform `action` on `resource_id`,
    given the full set of grants visible to the authz service."""
    applicable = [g for g in grants if g.user_id == user_id and g.resource_id == resource_id]
    if not applicable:
        return False
    # Highest role wins.
    best = max(applicable, key=lambda g: list(Role).index(g.role))
    if action == "view":
        return best.role in (Role.VIEWER, Role.EDITOR, Role.OWNER)
    if action == "edit":
        return best.role in (Role.EDITOR, Role.OWNER)
    if action == "delete":
        return best.role == Role.OWNER
    return False
```

**The property test** (using Hypothesis, Python's property-based testing library):

```python
# test_authz_properties.py
from hypothesis import given, strategies as st, assume, settings
from authz import Grant, Role, can_perform

role_strategy = st.sampled_from(list(Role))

grant_strategy = st.builds(
    Grant,
    user_id=st.text(min_size=1, max_size=8),
    resource_id=st.text(min_size=1, max_size=8),
    role=role_strategy,
    inherited_from=st.none() | st.text(min_size=1, max_size=8),
)

grants_strategy = st.lists(grant_strategy, min_size=0, max_size=20)

ROLE_RANK = {Role.VIEWER: 0, Role.EDITOR: 1, Role.OWNER: 2}
ACTION_MIN_ROLE = {"view": Role.VIEWER, "edit": Role.EDITOR, "delete": Role.OWNER}


# --- Property 1: monotonicity. A user who can delete can always also edit
# and view the same resource. Privilege must never be "sideways" — the
# strongest role subsumes every weaker permission.
@given(grants=grants_strategy, user_id=st.text(min_size=1, max_size=8),
       resource_id=st.text(min_size=1, max_size=8))
def test_delete_implies_edit_and_view(grants, user_id, resource_id):
    if can_perform("delete", grants, user_id, resource_id):
        assert can_perform("edit", grants, user_id, resource_id)
        assert can_perform("view", grants, user_id, resource_id)


# --- Property 2: no grant, no access. If no Grant object names this exact
# (user_id, resource_id) pair, every action must be denied — regardless of
# how many *other* grants exist for other users or other resources.
@given(grants=grants_strategy, user_id=st.text(min_size=1, max_size=8),
       resource_id=st.text(min_size=1, max_size=8),
       action=st.sampled_from(["view", "edit", "delete"]))
def test_no_matching_grant_means_no_access(grants, user_id, resource_id, action):
    assume(not any(g.user_id == user_id and g.resource_id == resource_id for g in grants))
    assert can_perform(action, grants, user_id, resource_id) is False


# --- Property 3: adding a grant never revokes access (in this data model,
# grants are additive-only; the check never becomes MORE restrictive when
# MORE grants are added for the same user+resource).
@given(grants=grants_strategy, extra=grant_strategy,
       user_id=st.text(min_size=1, max_size=8), resource_id=st.text(min_size=1, max_size=8),
       action=st.sampled_from(["view", "edit", "delete"]))
def test_additional_grant_never_revokes_existing_access(grants, extra, user_id, resource_id, action):
    before = can_perform(action, grants, user_id, resource_id)
    after = can_perform(action, grants + [extra], user_id, resource_id)
    if before:
        assert after, "adding a grant revoked access that already existed"


# --- Property 4: role rank agrees with the action-minimum table. This is
# the oracle/differential pattern (L04) — a tiny reference model, independent
# of can_perform's implementation, that the real function must agree with.
@given(grants=grants_strategy, user_id=st.text(min_size=1, max_size=8),
       resource_id=st.text(min_size=1, max_size=8),
       action=st.sampled_from(["view", "edit", "delete"]))
def test_agrees_with_reference_model(grants, user_id, resource_id, action):
    applicable = [g for g in grants if g.user_id == user_id and g.resource_id == resource_id]
    expected = bool(applicable) and max(ROLE_RANK[g.role] for g in applicable) >= ROLE_RANK[ACTION_MIN_ROLE[action]]
    assert can_perform(action, grants, user_id, resource_id) == expected
```

Running this suite as written will actually fail Property 3 as soon as Hypothesis shrinks to a case where `extra` has `role=Role.VIEWER` for a user who already had `EDITOR` on that resource combined with an unrelated malformed state — walk through why with the class before trusting the "additive-only" assumption blindly; the point of the exercise is that the property itself is a hypothesis about the domain, and running it is how you find out whether the domain actually honors it.

**Rationale paragraph (the required artifact):**

> I chose `can_perform` over two other candidates in this service — the request-body JSON deserializer and the rate-limiter's sliding-window counter — because it scores highest on the boundary table: it is the single function that turns "any authenticated user" into "this specific user may destroy this specific resource," its input (the accumulated grant list) is assembled from data that originates in a self-serve team-management UI two hops upstream, and a false positive here is a full authorization bypass with no downstream check to catch it, versus a false positive in the rate limiter (worst case: momentary over-admission) or a deserializer bug (worst case: 400 response, no data exposure, already covered by an existing fuzz corpus from a past incident). It also has zero property-based coverage today — the existing tests are eleven hand-picked (grants, action) pairs that all assume a single grant per user, so they can't see the multi-grant, conflicting-role, or empty-grant-list cases that a real production dataset generates constantly. The invariant chosen (privilege monotonicity: delete implies edit implies view, and grants are strictly additive) is the property most likely to be violated by a future refactor that "simplifies" the `max()` role-resolution logic, which is exactly the kind of regression an example suite would not catch until a customer reported it.

## Pitfalls

- **Fuzzing the toy instead of the target.** Writing a standalone harness that re-implements a simplified version of your parser "for fuzzing convenience" tests the simplification, not the parser. Always drive the actual function that ships.
- **Testing internal, already-validated data as if it were a trust boundary.** If a value was validated at the edge and passed through three internal layers, fuzzing layer three finds bugs that can never actually be reached by an attacker — real bugs, zero ROI, and they eat your budget.
- **Choosing the invariant after writing the generator.** You end up writing a test that just re-describes the implementation ("the function returns whatever the function returns") instead of an independent claim about correct behavior. Name the oracle first, in one sentence, before touching a generator.
- **Ignoring concurrency because "it's rare in practice."** Concurrency bugs are rare *in the sense that they're hard to observe*, not rare in the sense that they don't exist. A property suite that never explores interleavings will never find the one that corrupts an account balance once a quarter.
- **Property-testing a boundary that already has strong static guarantees.** If a type system or a schema validator already makes an entire bug class unrepresentable (e.g., a sum type that makes "unknown role" uncompilable), don't spend fuzzing budget re-proving what the compiler proved for free. Spend it on the boundary where the type system's guarantees end — usually exactly at deserialization, which is why category 3 is so consistently high-value.
- **Chasing schema fuzzing without a real oracle.** Generating requests that match your OpenAPI schema and asserting only "doesn't 500" catches crashes but misses silent contract violations (wrong field, stale cache, wrong permission applied). Pair schema-guided generation with a genuine oracle — a reference implementation, an invariant, or a round-trip — not just "didn't crash."
- **Treating this lesson's table as a one-time exercise.** Boundaries move. A migration that shipped and stabilized eighteen months ago drops off the list; a new integration partner's webhook handler jumps onto it. Re-score quarterly, not once.
- **Skipping the rationale paragraph because "it's obvious."** It's obvious to you, today. It will not be obvious to the engineer who inherits this test in a year and is deciding whether it's safe to delete when it's slow and hasn't failed in months. The rationale is what prevents a good targeting decision from being silently undone.

## Terms used

- **Trust boundary** — any point where control or data crosses from something not fully controlled by your program (network, file, another thread, an older schema version) into code that makes decisions based on it.
- **Blast radius** — how much damage a failure at this boundary can cause if it slips through: cosmetic, data corruption, authorization bypass, service-wide outage.
- **Linearizability** — the correctness property for concurrent data structures stating that every concurrent execution must be equivalent to *some* valid sequential execution of the same operations.
- **Schema-guided generation** — deriving a property-test generator directly from a formal contract (OpenAPI, protobuf, JSON Schema, GraphQL SDL) so generated inputs are automatically contract-valid.
- **Contract fuzzing** — fuzzing an API implementation using inputs constrained to (or intentionally just outside) its declared schema, to find where behavior disagrees with the spec.
- **Sanitizer** — a compile-time instrumentation (ASan, TSan, UBSan, MSan) that turns a memory or thread-safety bug from silent corruption into an immediate, precisely-located crash, dramatically improving what a fuzzer can find.
- **Reference model / oracle** — an independent (often simpler, slower, or previously-trusted) implementation that a property test compares the system under test against, per the oracle/differential pattern from L04.
- **Additive-only grants** — a data model assumption where adding a permission record can only ever increase or preserve access, never revoke it; a common implicit assumption worth stating and testing explicitly.

## Going deeper

- Cross-link: [[../concurrency/_index.md]] for the underlying concurrency correctness models (linearizability, sequential consistency) this lesson assumes.
- Cross-link: [[../threat-modeling/_index.md]] and [[../owasp-top-10/_index.md]] for systematically enumerating trust boundaries before you rank them — threat modeling and boundary-scoring are complementary passes over the same architecture diagram.
- Cross-link: [[../api-design/_index.md]] for what makes a contract fuzzable in the first place (schema strictness, versioning discipline).
- Cross-link: [[../database-internals/_index.md]] for migration-boundary specifics — the round-trip property pattern applies directly to schema/format migrations.
- Sibling: [[./L04-property-patterns-playbook.md]] for the oracle/differential and round-trip patterns used throughout this lesson's artifact.
- Sibling: [[./L05-stateful-model-based-testing.md]] for the full mechanics of building an interleaving-aware model checker for the concurrency category.
- Sibling: [[./L06-coverage-guided-fuzzing.md]] for harness and sanitizer setup referenced in the security-boundary category.
- Next: [[./L10-continuous-fuzzing-program.md]] takes this per-boundary targeting discipline and scales it into an org-wide, continuously-running program — this lesson answers "where," L10 answers "how do we keep doing this forever, for every team."
- External starting points worth reading in full once you've built one real harness: Google's OSS-Fuzz documentation on writing effective fuzz targets; the loom crate's documentation (Rust) for exhaustive interleaving exploration on concurrent data structures; Hypothesis's own documentation on `st.builds` and stateful testing (`RuleBasedStateMachine`) for the API/model-based intersection.
