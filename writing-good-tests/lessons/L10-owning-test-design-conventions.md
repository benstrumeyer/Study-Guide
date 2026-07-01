# L10 — Owning a Team's Test-Design Conventions

> **A master sets the building code, not just builds one good house**: conventions are the rails that keep five engineers from inventing five styles, and the master's job is to write, defend, and evolve those rails without becoming either a red-tape bureaucrat or a gold-plating zealot.

**Tier:** Master  ·  **Lesson handle:** A one-page test-design convention doc for a real codebase (naming, stable assertion boundaries, doubles policy, flake policy, test-data approach) plus a suite-audit naming the three worst diseases and the migration that fixes each.

---

## Intuition

Picture a neighborhood built by five different contractors who each had their own opinions about what "up to code" means. One pours footings eighteen inches deep, another twelve, another twenty-four — each convinced theirs is the right number. One uses aluminum wiring because it was cheaper when he learned the trade. The inspector comes and faces a neighborhood that is structurally inconsistent, difficult to extend, and genuinely unsafe in spots — not because anyone was incompetent, but because nobody wrote the building code first.

A building code is not a sign of distrust. It is an acknowledgment that even skilled people, working independently under pressure, drift toward inconsistency — and that inconsistency compounds. One house being wired differently from its neighbor is manageable. A whole block where every house uses a different standard is a maintenance nightmare for every electrician who works there afterward.

The same dynamic plays out in a test suite. Left to their own devices, five engineers write five naming conventions, five philosophies about when to mock versus when to use the real thing, five policies for what to do when a test starts flaking. None of their individual tests may be bad. But the suite as a whole becomes a foreign country: each section has its own dialect, and navigating it costs cognitive overhead that compounds over time.

The master's job at Rung 10 is not to write one more good test. It is to write the building code. That means making explicit what the team has been doing implicitly, deciding which implicit habits to keep and which to replace, and then — critically — building the shared infrastructure that makes the right approach the easy approach.

There is a second part to the building-code metaphor that matters just as much. A building code has two natural enemies. The first is the contractor who views any rule as red tape that slows him down ("I've been building fine without this for twenty years"). The second is the overzealous inspector who sees gold-plating as safety ("We should require reinforced concrete footings under every interior wall"). The master has to hold the line against both. Against the skeptic, the argument is not "rules are good" — it is "here is the specific cost this convention prevents." Against the zealot, the argument is "tests exist for confidence and changeability, not ceremony — a convention that imposes more cost than it prevents is a bad convention."

This lesson ties together everything from Rungs 1 through 9 and asks: given that you now understand test structure, independence, doubles, contract testing, factories, determinism, brittleness, and generative tests — what does it look like to install those skills across an entire team?

---

## What's Actually Happening

### The five policy areas worth a written convention

A test-design convention document that actually helps a team needs to cover five things. Leave any of them out and you will find that engineers make perfectly reasonable local decisions that happen to conflict with each other.

**1. Naming**

This ties directly back to Rung 2. A test name is not documentation for its own sake — it is what you read when CI goes red at two in the morning. If the name says `test1` or `testSaveUser_2`, you are in the dark. If it says `save_user_sends_welcome_email_when_email_is_new`, you have a diagnosis before you open the file.

The naming convention should specify at minimum:
- The pattern (subject, behavior, condition — or whatever fits your language idiom: `given_X_when_Y_then_Z`, `X_does_Y_when_Z`, etc.)
- The level of specificity: name what observable behavior is expected, not which method is called
- The nesting / grouping policy if your framework supports `describe` blocks

The goal is that someone can scan a CI failure list and understand what the suite is guarding without opening a single file. If your naming convention achieves that, it is good. If it does not, it is too vague.

One trap here is naming that describes the method under test rather than the behavior. `UserService_save_throwsWhenEmailIsNull` describes the code, not the behavior. `save_user_rejects_null_email_with_validation_error` describes what a caller should expect. The distinction matters because when you refactor `UserService` to `UserRepository`, the first name becomes stale, and the second remains accurate.

**2. Stable assertion boundaries**

This ties to Rungs 5 and 8. When a test asserts on internal state or internal call sequences that are not part of the observable contract, every refactor that preserves behavior still breaks tests. The suite becomes a tax on improvement.

The convention needs to specify: at what layer do tests assert? For most teams this is something like: "unit tests assert on return values, observable state changes, and the externally meaningful effects this unit is responsible for. They do not assert on which internal helpers were called, or in what order, unless that call is itself the observable contract."

"Externally meaningful effect" needs a concrete definition for your codebase. If your unit writes an audit record, the existence of that record is an observable effect worth asserting. If your unit delegates to an internal formatter, whether the formatter was called is not observable. Drawing this line explicitly in the convention prevents the pattern where mock.verify("methodX was called 3 times") proliferates and turns the test suite into a shadow-copy of the implementation.

**3. Doubles policy**

This is the most contentious policy area and the one where teams diverge the most. It ties to Rungs 4 and 8. There are several distinct questions worth answering explicitly:

*What may be mocked?* The answer that prevents the most damage is: only types you own. If you mock a third-party HTTP client directly, you are encoding unverified assumptions about its interface and behavior. When the library updates, your mock stays green while the real integration breaks. The convention should say: third-party dependencies get a thin owned wrapper; the wrapper is faked in unit tests; integration tests run against the real thing.

*What must be faked rather than mocked?* Heavy infrastructure your whole codebase touches — a database layer, a message queue, a file store — typically warrants a shared fake (an in-memory implementation) rather than per-test mocking. The reason is pragmatic: if every team writes their own mock of the database layer, they each encode their own assumptions about its behavior. A shared in-memory fake that actually implements the contract is tested once, drifts less, and produces tests that are far more trustworthy.

*What is tested for real?* Not everything needs to be doubled. Simple value objects, pure functions, stable library utilities — testing those through the real thing is cheaper and more honest than arranging a double. The convention should say explicitly what categories of collaborator get tested real, to prevent over-mocking of things that are perfectly safe to exercise directly.

**4. Flake policy**

This ties to Rung 7. The principle is simple but the convention needs to be specific enough to be enforceable: nondeterminism is a bug to fix, not a failure to retry.

The practical policy has three parts. First: what does "flaky" mean? A test that fails one in a hundred runs is flaky. Decide your threshold. Second: what happens when a flaky test is detected? The policy should say: open a bug, quarantine the test from the blocking suite immediately so it stops training people to ignore red bars, and require that the quarantine is resolved within some time window. Third: what counts as an acceptable fix? Adding a retry does not count. Identifying the nondeterminism source (wall clock, ordering, concurrency, environment) and fixing it counts.

The retry anti-pattern is particularly worth calling out explicitly in the convention, because it feels like a fix — the bar goes green, the build unblocks — but it mutes the signal instead of fixing the cause. Over time a suite with retry policies accumulates slow, unreliable tests that give false confidence. The convention should forbid retries except as an explicitly-named quarantine mechanism with a mandatory ticket.

**5. Test-data approach**

This ties to Rung 6. The convention needs to specify: how does the team produce test data? Left undefined, three things tend to happen: engineers hardcode magic values throughout tests; they copy-paste setup blocks that grow into over-shared fixtures; or they call the real database seeds and fight over whose test left what state behind.

The answer the convention should encode: use a factory (or builder) per domain object that produces valid-by-default instances and allows salient overrides. The factory lives in a shared test utilities package, not repeated in every test file. Each test calls the factory, overrides only the field its behavior depends on, and reads clearly as a result.

The convention should also address where shared fakes live. If you have an in-memory implementation of your repository, it should be in the same shared package as the factories, with a version that any test can import. This is the infrastructure that makes the right approach the easy approach.

---

### The unglamorous infrastructure

Writing the convention document is the visible work. Building the infrastructure that makes the convention easy to follow is the work that actually determines whether the convention sticks.

There are three pieces of shared infrastructure worth building:

**Shared fakes for systems everyone touches.** If your codebase has a repository layer, a message bus, or an external service gateway that dozens of tests interact with, each team building its own mock of that dependency is expensive and inconsistent. A shared fake — an in-memory implementation that actually satisfies the interface — gives every team a fixture they can import, reset, and inspect. The shared fake earns trust because it is tested against the real contract in an integration test: if the fake and the real implementation disagree on some behavior, you want to know that.

The key quality of a shared fake is that it implements the real interface, not a hand-waved approximation. If your `MessageQueue` interface has three methods and specific error semantics, the fake implements those same three methods and honors those error semantics. If it does not, tests that pass against the fake will mislead you about the real thing.

**Custom matchers for domain assertions.** Tests that assert on domain objects often end up littered with field comparisons. You write `assertEqual(order.status, "completed")` and `assertEqual(order.items.length, 2)` and `assertEqual(order.total, 49.99)` in every test that touches an order. This is verbose and it hides intent: the test's actual assertion is "this order was completed with two items for $49.99" but it reads like a data dump.

A custom matcher — `assertOrderCompleted(order, { items: 2, total: 49.99 })` — makes the domain assertion read as a domain sentence, not as a field-by-field comparison. When the domain model changes, you update the matcher in one place. And the matcher's failure message can be written to actually diagnose the problem ("Order was not completed — status was 'pending'. Expected completed.") rather than printing a generic assertion failure.

Custom matchers are the kind of thing that nobody builds because they feel like meta-work. But a handful of well-designed matchers for your core domain objects can dramatically improve the readability of a thousand tests. This is worth the investment.

**Builders for core domain objects.** Every codebase has three to five domain objects that appear in the majority of tests. An `Order`, a `User`, a `Transaction`. If creating a valid one requires setting twelve fields, tests spend half their lines in setup instead of in assertion. A builder starts from a valid default and lets a test override only what is salient. Once it exists, tests can say:

```
const order = new OrderBuilder().withStatus("pending").build();
```

and the intent is immediately legible: this test cares about the pending status and nothing else. Without the builder, the test says twelve things, only one of which matters, and the reader has to figure out which.

The master's job is to build these builders once, put them in the shared utilities package, and then evangelize that every new test domain object gets a builder when it first appears in the third or fourth test.

---

### The north star: confidence and changeability

Every convention decision should answer to one test: does this make the suite better at providing confidence that the software works, and better at enabling safe change?

Coverage is not the north star. Coverage chased as a target stops measuring confidence and starts measuring itself — this is Goodhart's Law applied to testing. A suite with ninety-five percent line coverage and a thousand vacuous assertions (assertions that can never fail) provides less confidence than a suite with seventy percent coverage and sharp, behavioral tests. The master knows this and is prepared to defend it.

The convention document should say explicitly: "we track coverage as a health indicator, not a target. Our goal is behavioral confidence." This statement protects the team from the manager who sets a coverage gate and accidentally incentivizes the wrong behavior.

The other half of the north star is changeability. A test suite that makes refactoring slower is not an asset — it is a liability. When a behavior-preserving refactor breaks sixty tests, the team learns that refactoring is expensive, and they stop doing it. The code calcifies. The conventions around stable assertion boundaries and doubles policy exist precisely to keep the suite from becoming a drag on change.

---

### The capstone skill: auditing a real suite

Conventions written for a greenfield project are easy. The harder, more valuable skill is looking at an existing suite — one that evolved without conventions, under time pressure, written by engineers who knew their local area but not the whole — and diagnosing what is wrong with it.

A suite audit has four steps.

**Name the diseases.** Real suites develop specific, recognizable pathologies. Here are the five most common:

*Brittle interaction tests.* Tests that mock every collaborator and then assert that each mock was called in a specific way. These tests restate the implementation rather than the contract. They pass while the behavior is broken (if the wiring changes) and they fail when the behavior is fine (if the implementation changes). They are the direct result of Mockist-style testing applied without judgment.

*Over-shared fixtures.* A giant `beforeAll` block or a fixture class that a hundred tests depend on. Originally written to avoid repetition, it has grown into a rigid blob. Adding setup for one test breaks three others. Removing a field that most tests don't use is impossible because two tests do use it. The fixture obscures intent because every test is surrounded by setup that is irrelevant to that test's behavior.

*Mocked-out unowned dependencies.* Tests that mock a third-party library directly, encoding assumptions about that library's interface that have never been verified. The mocks stay green when the library's behavior changes. This disease is often invisible until an integration environment reveals that the real behavior doesn't match the assumption.

*Muted flakes.* Tests with a retry count of three configured in the framework. The CI is green. The flakes are still present, accumulating, quietly corroding the team's ability to trust the bar. When you remove the retries, you discover that fifteen percent of the suite is flaky.

*Vacuous assertions.* Tests that assert on something that cannot fail — not-null on a value that's never null, length greater-than-zero on a collection that's always non-empty, a response status that always returns 200 for this code path. These tests show green, earn trust, and protect nothing. They are the hardest disease to spot because they look fine on first read.

**Quantify the trust cost and the maintenance cost.** For each disease, name what it costs. Brittle interaction tests impose maintenance cost: every refactor triggers rewrites. Over-shared fixtures impose both maintenance cost (changing them is risky) and diagnostic cost (test failures are hard to understand because the relevant setup is far away). Muted flakes impose trust cost: the team learns to ignore red bars. Vacuous assertions impose trust cost: the green bar covers less than you think. Naming the cost is what makes the audit actionable rather than just critical.

**Lay out the migration.** An audit without a migration is just complaining. The migration for each disease follows a recognizable pattern:

For brittle interaction tests: identify the stable assertion boundary for the system under test, rewrite assertions to assert on the result or the externally meaningful effect, remove the per-collaborator mocks, and replace them with a shared fake or the real lightweight thing. This takes time but it is a mechanical transformation once you understand the pattern.

For over-shared fixtures: extract only what is genuinely shared (the invariant setup that every test really needs), replace the rest with factory calls at the test level, and use salient overrides for the one thing each test cares about. This usually requires reading fifty tests to understand what they actually care about before you start rewriting anything.

For mocked-out unowned dependencies: identify the owned wrapper that should exist, write it, write a shared fake for it, update tests to use the fake, and write a separate integration test that verifies the wrapper against the real thing. This is the highest-leverage single change in this category: once the wrapper and fake exist, no new test can accidentally mock the third-party dependency directly because the interface it sees is your interface.

For muted flakes: remove the retries, watch the failures, categorize the nondeterminism source for each, fix each one. Budget this work explicitly — it is not glamorous and it takes longer than anyone wants, but the alternative is a suite that gradually loses the team's trust.

For vacuous assertions: remove them. Or, if removing them leaves the behavior unguarded, write a real assertion that could actually fail. Vacuous assertions are not neutral — they give the reader the impression that this path is tested and it is not.

**Write it down and socialize it.** The audit findings and the migration plan are only as durable as the conventions that prevent the diseases from returning. After the migration, update the convention document to explain why each policy exists, with a brief note about the disease it prevents. This gives new engineers the "why" rather than just the "what," which is what makes conventions stick when the author leaves.

---

### Honest scope

This guide is craft-level. It covers how to write and design individual tests and a suite's internal conventions. Two adjacent concerns live in sibling guides:

The question of what proportion of tests should be unit versus integration versus end-to-end — the testing pyramid, the testing trophy, the testing honeycomb — is a strategy question covered in the testing-strategy guide.

The question of how to drive development with tests from the outside in, using a failing test as a design tool, belongs to the TDD guide.

This guide has deliberately not tried to settle the classicist-versus-mockist debate. That debate is real and unresolved. The conventions this lesson recommends — stable assertion boundaries, faking rather than mocking for owned infrastructure, avoiding mocking what you don't own — are compatible with a classicist inclination, but the most important thing is that your team picks a position and writes it down, rather than having each engineer default to a different school.

Conventions also evolve. A convention that served a team of three will need revision when the team is fifteen. A convention written for a monolith will need revisiting when services are extracted. Build in a regular review cadence — a lightweight retrospective on the conventions themselves, perhaps when a new engineer joins or when a test disease recurs — and treat the document as a living artifact rather than a tablet from the mountain.

---

## The Workflow (Copy This)

**Step 1: Inventory current implicit habits**

Before writing a single line of convention, spend time in the existing suite. Pick twenty tests at random from different areas of the codebase. For each, note: how is it named? what does it assert on? what doubles does it use? where does its data come from? Is the test hermetic? Does it have a retry? After twenty tests you will have a clear picture of the implicit conventions already in play — including the contradictions.

Write a short list of what is consistent (these are the habits worth keeping), what is inconsistent (these need a decision), and what is consistently bad (these need a convention and a migration).

**Step 2: Draft each policy area**

For each of the five policy areas — naming, stable assertion boundaries, doubles policy, flake policy, test-data approach — write a draft section. Keep each section to a paragraph or two. The goal is a document someone can read in ten minutes and come away from with clear answers to the most common decisions.

For each policy, include: the rule, the rationale (one sentence), and a brief example of compliant and non-compliant behavior. The example is what turns a vague rule ("tests should be independent") into a concrete expectation ("tests must not share a module-level variable across test cases — reset or recreate in each test or its setup").

**Step 3: Build the shared infrastructure**

Identify the three to five domain objects that appear most frequently in the suite. Build a builder for each. Find the two or three external systems that every test has to deal with (the database, the queue, the mailer). If a shared fake does not exist, write one. If custom matchers would make five or more domain assertions clearer, write them.

These pieces of infrastructure belong in a shared test utilities package, not in any individual test file. Name the package something obvious (`test-support`, `testutils`, `shared-test-fixtures`) and make sure every engineer knows it exists.

**Step 4: Audit the suite against the policy**

Run through a sample of the existing suite — pick a significant area, not a tiny module — and score each test against the convention. For each disease you find, record: where it is, what it costs, and what the migration is. Group findings by disease type: "all brittle interaction tests in the order module," not "I found a problem in order_service_test.go line 47."

Prioritize the audit findings by cost. The highest-cost diseases are the ones that either (a) actively mislead you about whether the software works, or (b) make every refactor painful. Fix those first.

**Step 5: Write it down and socialize it**

Take the draft convention and the audit findings and turn them into two real documents. The convention doc goes where engineers will find it — in the repository, linked from the contributing guide, brought up in onboarding. The audit becomes a set of tickets with clear migration plans.

Socialization means more than sending a link. Walk through the convention in a team meeting. Make it the basis for one or two code review comments (not a firehose of corrections — a calibration conversation). When a new engineer joins, walk through the convention doc as part of onboarding, and update it if their questions reveal gaps.

**Step 6: Revisit as the codebase changes**

Schedule a brief convention review every quarter, or when any of these triggers occur: a new service is extracted, a new infrastructure dependency is added, a test disease recurs after being fixed, or the team doubles in size. Conventions that worked at scale N often break at scale 2N, not because they were wrong, but because the codebase changed shape.

---

## Produce the Artifact

### Part 1: Test-design convention doc template

```markdown
# Test-Design Conventions — [Codebase Name]

_Last reviewed: [date]. Owner: [team]._

---

## 1. Naming

**Pattern:** [subject]_[behavior]_[condition]
  Example: `transfer_fails_when_source_balance_is_zero`

**Rules:**
- Name the observable behavior, not the method under test.
- Name the condition that triggers the behavior, if non-obvious.
- A CI failure list should be readable as a description of what broke.

**Non-compliant:** `testSaveUser`, `UserService_save_test_2`
**Compliant:** `save_user_sends_verification_email_when_account_is_new`

---

## 2. Stable Assertion Boundaries

**Rule:** Assert on return values, resulting state the caller can observe, and
externally meaningful effects this unit is contractually responsible for.
Do not assert on internal call sequences or private collaborator invocations
unless that interaction is the observable contract.

**Non-compliant:** Asserting that `internalFormatter.format()` was called once.
**Compliant:** Asserting that the returned string matches the expected format.

---

## 3. Doubles Policy

**What may be mocked:** Only types we own. Third-party libraries get a thin
owned wrapper. Mock the wrapper, not the library.

**What must be faked:** [List the shared infrastructure here — e.g., UserRepository,
MessageQueue]. Shared fakes are in `test-support/fakes/`. Use those, do not write
per-test mocks of these systems.

**What is tested for real:** Pure functions, simple value objects, stable
utility libraries. Do not introduce a double for something safe to exercise directly.

---

## 4. Flake Policy

**Principle:** Nondeterminism is a bug to fix, not a failure to retry.

**Process:**
1. Flaky test detected (fails in CI without a behavioral change).
2. Open a defect ticket immediately.
3. Quarantine the test from the blocking suite within 24 hours.
4. Fix the nondeterminism source within [agreed window, e.g., two sprints].
5. Retries are forbidden except as an explicit quarantine mechanism. A retry
   that goes unresolved past the window is an escalation item.

---

## 5. Test-Data Approach

**Rule:** Use a factory or builder per domain object. Factories live in
`test-support/factories/`. Each test imports the factory and overrides only
the salient field.

**Non-compliant:** Hardcoding all twelve fields of a User in every test that
needs a User.
**Compliant:** `UserBuilder.withRole("admin").build()` — only the salient field
is named.

**Over-shared fixtures are forbidden** for test data. Shared setup is
acceptable only for infrastructure state that is genuinely invariant across a
test class.

---

## Coverage Policy

Coverage is tracked as a health indicator, not a target. Our goal is behavioral
confidence. A vacuous assertion that can never fail does not count as coverage
worth having.
```

---

### Part 2: Suite-audit template

```markdown
# Test Suite Audit — [Codebase Name / Module]

_Audited: [date]. Auditor: [name]._

---

## Finding 1: [Disease Name]

**Location:** [Files, test classes, or module area affected]

**Description:**
[What the disease looks like in this codebase. One specific example.]

**Trust cost:**
[How this disease misleads the team about whether the software works.]

**Maintenance cost:**
[How this disease makes the suite expensive to maintain.]

**Migration:**
1. [First concrete step]
2. [Second concrete step]
3. [Verification: how will we know the migration is complete?]

**Ticket:** [Link]

---

## Finding 2: [Disease Name]

[Same structure]

---

## Finding 3: [Disease Name]

[Same structure]

---

## Shared infrastructure gaps

| Gap | Proposed fix | Owner |
|-----|-------------|-------|
| No shared fake for [X] | Write in-memory fake, add integration test | |
| No builder for [Y] | Add to test-support/factories/ | |
| No custom matcher for [Z] | Add to test-support/matchers/ | |
```

---

## Pitfalls

**Pitfall 1: Dogma over judgment**
The tell: the convention document starts to read like commandments rather than guidelines, and engineers cite "the convention" to end conversations rather than to advance them. Every rule has a case where breaking it is the right call. The fix: phrase conventions as defaults with explicit escape hatches ("this is the default; if you have a reason to do otherwise, document it inline and bring it to the next convention review"). A convention that cannot be overridden in extreme cases is a rule that engineers will quietly ignore everywhere and loudly cite nowhere.

**Pitfall 2: Coverage-as-goal**
The tell: there is a CI gate that blocks merges below a coverage percentage, and engineers write tests specifically to clear the gate rather than to guard behavior. The suite grows with vacuous assertions and trivially-tested getters while the complex behavioral paths are uncovered. The fix: remove the hard coverage gate. Replace it with a coverage trend review in your convention check-in: is coverage going up over time? If it is dropping, is there a known reason? A trend is informative; a hard threshold is gameable.

**Pitfall 3: Conventions written but no infrastructure to make them easy**
The tell: the convention document says "use a builder for domain objects" but no builders exist. Engineers write tests the old way not out of malice but out of expedience — following the convention is harder than not following it. The fix: build the infrastructure before or immediately after publishing the convention. The convention and the infrastructure ship together. If you cannot build the infrastructure yet, note that explicitly in the document: "this convention takes effect once the builders in test-support/factories/ exist."

**Pitfall 4: Policy that ossifies and is never revisited**
The tell: the convention document has a timestamp from three years ago and three major architectural changes ago. Engineers follow parts of it faithfully and ignore the parts that no longer apply, and no one is sure which parts are live. The fix: assign an owner, schedule a quarterly review, and treat the document as code — it gets updated when the codebase changes shape. Put the last-reviewed date at the top and treat a document over six months old as requiring a review before it is cited in a code review.

**Pitfall 5: Auditing without a migration path**
The tell: the audit document names five diseases, rates them all high-severity, and ends. The team feels vaguely bad about the suite but nothing changes because there is no concrete next step. The fix: every finding in an audit must have a migration — a sequence of steps, an owner, and a ticket. An audit that produces actionable tickets is an investment. An audit that produces a written indictment is just technical debt with a nicer name.

**Pitfall 6: Copying another team's conventions without fitting them**
The tell: the convention document was lifted from a well-known engineering blog post and reads slightly foreign to the team. Rules reference tooling the team does not use, or prohibit patterns that are actually fine in this codebase's architecture. Engineers treat it as aspirational at best and ignore it at worst. The fix: start from the inventory of your actual suite, not someone else's. Use external sources for ideas and rationales, not for rules. Every rule in your convention should be traceable to a specific problem or a specific disease in your codebase.

---

## Terms Used

- **Stable assertion boundary**: A deliberately chosen layer at which tests assert, drawn so internal refactors do not cascade into mass test rewrites.
- **Doubles policy**: A team convention specifying what may be mocked, what must be faked, and what is tested for real.
- **Flake policy**: A team convention treating nondeterminism as a bug to fix rather than a failure to retry.
- **Coverage-as-goal (Goodhart)**: The trap where a coverage percentage chased as a target stops measuring confidence and starts measuring itself.
- **Confidence and changeability**: The north star of testing — tests exist to enable safe change, not to satisfy a coverage number or ceremony.
- **Suite audit**: A review that names a test suite's specific design diseases, the cost each imposes, and the migration that fixes them.
- **Custom matcher**: A reusable assertion that makes a domain-specific check read clearly in tests.
- **Shared fake**: A working in-memory implementation of a dependency interface, tested against the real contract, importable by any test.
- **Brittle test**: A test that breaks on changes that preserve behavior, imposing maintenance cost without catching real bugs.
- **Vacuous assertion**: An assertion that can never fail, which shows green and earns undeserved trust — worse than no test.
- **Over-shared fixture**: A large shared setup many tests lean on, so changing it for one test breaks others and hides each test's relevant inputs.
- **Retry-as-fix**: The anti-pattern of re-running a flaky test until it passes, which mutes the nondeterministic cause instead of fixing it.
- **Valid-by-default**: A factory or builder design where the produced object is already in a valid ordinary state so each test mutates only what is salient.
- **Salient override**: The single field a test changes from the default, which doubles as the test's statement of intent.
- **Test name as a sentence**: A name that states what happens and under what condition, turning a CI failure into a readable diagnosis.
- **Mocking what you don't own**: Stubbing a third-party or standard-library dependency directly, encoding unverified assumptions about external behavior.
- **Thin owned wrapper**: A small interface you control wrapped around a foreign dependency, faked in unit tests and verified against the real thing separately.
- **Quarantine**: Temporarily isolating a flaky test from the main suite, acceptable only as a stopgap with an obligation to find the real cause.

---

## Going Deeper

**Read:**
- The testing-strategy guide in this corpus covers the strategic layer: how to proportion unit, integration, and end-to-end tests, and how to make the suite serve the team at scale. The craft conventions here and the strategy there are complementary.
- The TDD guide in this corpus covers the red-green-refactor loop: how to drive design with tests from the outside in, and how the discipline of starting with a failing test shapes what you build. That guide is where classicist and mockist schools are discussed in depth.
- The integration-and-e2e-testing guide covers how to test across service boundaries, which is where the thin owned wrapper and its integration verification belong.

**Practice:**
- Take one real test file from your codebase — not the cleanest one, a typical one — and score it against the five policy areas in this lesson. Write down what you would change and why.
- Identify the domain object that appears in the most tests in your codebase and write a builder for it. Then update three existing tests to use it and note how their clarity changes.
- Find one flaky test in your codebase. Remove any retry configuration. Observe the failures over ten runs. Identify the nondeterminism source. Fix it.

**Bridge (this is the capstone rung):**
Rung 10 closes the ladder. The skills from Rungs 1 through 9 — test structure, independence, doubles, contract testing, test data, determinism, brittleness, and generative tests — are the vocabulary. This rung is about becoming fluent enough in that vocabulary to set the terms for others, to look at a suite in distress and name what is wrong with it, and to build the infrastructure that makes good testing the default rather than the exception. The master's work is not the next good test. It is the environment in which good tests become easy.
