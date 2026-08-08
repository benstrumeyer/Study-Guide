# Rung 7 — Tests as Executable Documentation

> **The only documentation that fails when it lies**: read the test suite as a precise, always-current specification of what the code actually does, and use it as an active probe to confirm you've found the right spot before touching anything.

**Tier:** Advanced  ·  **Lesson handle:** A contract learned from a component's tests alone — behaviors asserted, edge cases covered, how setup builds state — plus a probe: run one test, break the code, confirm it fails at the expected spot, note any untested branch.

---

## Intuition

Picture a cookbook that has been passed around a professional kitchen for fifteen years. The opening prose describes the dish in glowing terms — "a silky, deeply savory braise that rewards patience." The ingredient list looks reasonable. But the actual teachers in that kitchen are the photographs and the "Common Mistakes" box tucked into the margin: the photo of what the fond should look like before you deglaze, the photo of what over-reduced sauce looks like, the warning that says "if your onions haven't turned amber after 40 minutes your heat is too low — most beginners quit here." Those marginal warnings encode everything that went wrong when someone actually made the dish and failed.

Prose documentation is the opening description. It tells you the intent, the aspiration, the original design. It was written once, by someone who had the system in their head, and it has been drifting from reality ever since. Nobody runs prose documentation against the code in CI. Nobody gets a red build because the README contradicts what a function actually does. Prose rots silently.

Tests are the photographs and the warning boxes. They were written against the real code, and they break loudly the moment the code changes in a way they don't expect. When a test lies — when it asserts something the code no longer does — the build fails. The lie is surfaced. This is not a minor property. It is the whole ballgame.

When you land cold in a large codebase and need to understand what a component actually does, the test file for that component is often the most reliable thirty minutes you can spend. The test file shows you the exact inputs the author cared about, the exact outputs that were verified, the exact edge cases that someone thought through at the moment of writing. It shows you, in the setup code, how to construct a working instance of the component — something that can take hours to reverse-engineer from production wiring. And it shows you, in its silences, where nobody thought to look.

This lesson is about learning to read that documentation — and then about taking one more step and actively running it, breaking it, and using the failure as a confirmation that you have actually found the right piece of the machine before you pick up the wrench.

---

## What's actually happening

### Tests as contract

Every non-trivial function has a contract: given certain inputs and preconditions, it produces certain outputs and side effects. The test suite is the team's best attempt to write that contract down in a form the machine can verify.

When you read a test, you are reading a statement of the form: "When the system is in state S and receives input X, the component should produce output Y and have these observable effects." The assertion at the bottom of the test is the precise, committed claim. Whatever it asserts is what the code was verified to do at the time the test was written and last passed. Every assertion is a data point about the contract. A cluster of tests for the same unit gives you the full picture: the happy path, the error paths, the boundary conditions.

This is meaningfully different from reading the function itself. When you read source code, you are reading the mechanism — the how. You have to simulate execution in your head to infer the what. When you read a test, the what is stated plainly at the bottom. The assertion is the specification. The code under test is simply the mechanism that must satisfy it.

Pay attention to what is asserted and what is not. A test that checks `expect(result.status).toBe(200)` but does not check the shape of `result.body` is telling you that the author cared about the status code at that moment but did not commit to the body shape. That is information. The boundary of the contract is drawn by what is asserted, not by what the function happens to produce.

```typescript
describe("calculateDiscount", () => {
  it("returns 0 when the cart is empty", () => {
    expect(calculateDiscount({ items: [] })).toBe(0);
  });

  it("applies a 10% discount for orders over $100", () => {
    const cart = { items: [{ price: 150, qty: 1 }] };
    expect(calculateDiscount(cart)).toBeCloseTo(15);
  });
});
```
*Two assertions are the whole contract here: empty cart is 0, orders over $100 get 10% off — anything not asserted is not promised.*

### What vs. aspiration

There is a real and important distinction between what the README says the system does and what the tests say the last green build actually did. READMEs and design documents describe intent. They were written in the future tense of an earlier time. Tests describe behavior — observable, machine-verified behavior at the moment CI last turned green.

In a healthy, actively-maintained codebase these two things are mostly aligned. In a codebase that has been evolving under pressure — which is every real-world codebase — there will be gaps. Features described in the README may have been quietly deprecated or changed. Behaviors the design document rules out may have crept in. The tests are the ground truth.

This is not a criticism of any team. It is simply the physics of software development. Code changes faster than documentation. The tests are the one part of the documentation that has to stay honest or the build breaks.

When you are trying to answer a precise behavioral question — "does this function treat a null input the same as an empty array?" — you look in the tests first, not the README. The README might say "handles all falsy values identically." The tests will show you exactly which falsy values were actually tested.

### Setup as gift

The arrange block of a test — the setup code before the action — is one of the most valuable things a newcomer can read and one of the most consistently overlooked.

Construction is hard to learn from production code. In production, objects are built by a dependency injection container, a factory, a set of middleware, a sequence of module-level initializations. The wiring is spread across many files. Understanding how to get a `PaymentProcessor` into a testable state by reading the production wiring can take an afternoon.

In the test file, someone has already done that work. The arrange block shows you: here is the minimal set of dependencies this thing needs. Here is how you construct a working instance. Here is what state the database needs to be in. Here is the fake or stub you can use instead of the real external service. This is a concentrated, opinionated guide to the component's construction requirements.

Fixtures and factories are especially useful here. A fixture is preset data or state the test relies on — a database seed, a JSON file, a hardcoded object. A factory is a helper function that builds objects for tests, usually with sensible defaults and the ability to override specific fields. When you see a factory in a test file, read its implementation. It encodes the team's model of what a valid instance of that object looks like, which fields matter, and which fields can be ignored.

The arrange block is the system telling you: "if you want to work with this component, here is the recipe." You should read it as such.

### Altitudes

Not all tests answer the same question, and reading the wrong altitude is a common source of confusion.

A unit test pins a single function's or class's contract in isolation. Everything external is faked, stubbed, or mocked. This is the right altitude when your question is "what does this specific function promise?" — when you want to understand the contract at a sharp boundary.

An integration test exercises how multiple components work together. The database might be real, or a close approximation. Two or three layers might be live simultaneously. This is the right altitude when your question is "how does this service interact with storage?" or "how does this layer hand off to the next one?"

An end-to-end test drives a full user-visible flow. It starts at the transport — an HTTP request, a CLI invocation, a browser interaction — and follows the path all the way through to a visible result. This is the right altitude when your question is "what does the system actually do when a user does X?"

These altitudes give you different things. A unit test tells you the precise contract of a function in isolation. An e2e test tells you that a user flow works, but it does not tell you which of the fifteen components in that flow is responsible for which behavior. Reading an e2e test to understand the contract of a deeply internal function is like reading a film review to understand the chemistry of the film stock. The information is in there somewhere but you are at the wrong resolution.

When you sit down with a test file, orient yourself on its altitude before you start reading assertions. Look at what is mocked or stubbed. If everything external is faked, you are at unit altitude. If the test spins up a real database or makes real HTTP calls, you are higher up. Pick the altitude that answers your specific question.

### Active probe

Reading tests passively is valuable. Running a test and breaking the code is a different order of magnitude.

Here is the workflow: you have a hypothesis that a particular function is responsible for a particular behavior. You find the test that covers that behavior. You run it — it passes. Now you make a deliberate, targeted break to the function you suspect: comment out a line, change a return value, invert a condition. You run the test again. If it fails, you have confirmed your hypothesis. The test is watching exactly the code you touched. You have now located the right spot with machine-precision confidence, before you changed anything real.

This is the probe. It is not destructive — you are going to revert your deliberate break immediately. It is a confirmation step, the equivalent of a surgeon pressing on a spot and asking the patient "does it hurt here?" The patient's response is the test suite.

The value of the probe is that it eliminates a whole class of errors that plague careful but passive readers. You can read the source, trace the call graph, follow the data, and still be wrong about which code is live on the path you think you've traced. Compiled outputs, build caches, feature flags, environment variables, and runtime polymorphism can all mean that the code you are staring at is not the code being executed. A probe that fails on your break and passes on your revert is not wrong. It cannot be. The machine ran it.

Make the probe surgical. Break one thing at a time. If you change three lines and the test fails, you do not know which line mattered. If you change one line and the test fails, you know exactly.

### Absence of a test as information

The places where there are no tests are not neutral. They are signal.

An untested branch is a place where no one committed to a specific behavior. That might mean the behavior is obvious and not worth testing. More often, in practice, it means one of three things: the behavior was added quickly without tests, the behavior is genuinely uncertain and the author was not sure what it should do, or the behavior was tested at a higher altitude and the unit-level contract was left implicit.

All three of those meanings are useful when you are navigating. An untested branch is a place where a change is more likely to introduce a regression, because there is nothing watching. It is a place where the specification is missing, so you will need to infer intent from context or ask someone. It is a place where bugs are more likely to live, because nobody looked closely enough to commit to an assertion.

When you produce your lesson handle at the end of this rung, you will note coverage gaps. Not as a judgment on the team, but as a navigation signal for yourself: "the retry logic in the error handler has no tests — if my change touches that path, I am in uncorroborated territory."

---

## The workflow (copy this)

1. **Find the tests for your target.** Start from the component you identified in rung 5 or 6. Tests are typically colocated (a `__tests__/` directory next to the source, or a `.test.ts` file alongside), or mirrored in a top-level `test/` or `spec/` directory. Use your IDE's symbol search or a file-glob search (`**/*.test.ts`, `**/*_test.go`, `**/*_spec.rb`) to find them. If you can't find tests for the specific file, search the test directory for the module's name or a key function name.

2. **Read the describe blocks and test names first.** Before you read a single assertion, skim all the `describe` / `it` / `test` names. This gives you the outline of the contract at a glance. You are looking for: what behaviors were thought worth naming, what categories the author organized things into, and what edge cases appear by name. A well-named test suite reads like a specification outline. A poorly-named one (`test('works', ...)`) tells you something too, just less useful.

3. **Read assertions for the contract.** Now read the assertions at the bottom of each test. For each one, ask: what input produced this output? What is the precise claim? Is this a value equality check, a type check, a thrown-error check, a side-effect check? Build a list of the behaviors the component commits to.

4. **Read setup for construction.** Go back and read the arrange blocks and any fixtures or factories used. Ask: what does this component need to run? What are its required dependencies? What state does the world need to be in? What can be swapped out for a fake? This is your construction recipe.

5. **Pick the right altitude.** Decide whether you are reading unit, integration, or e2e tests and whether that is the altitude your question requires. If you are trying to understand a domain function's contract, a unit test is what you want. If you are trying to understand a complete flow, find the integration or e2e tests. Do not let yourself answer a unit-contract question with an e2e test — the signal-to-noise ratio is too low.

6. **Run one test and confirm pass.** Find the single most specific test for the behavior you care about. Run it in isolation. Confirm it passes. This establishes your baseline. A test that was already failing before you started cannot be used as a probe.

7. **Break the code deliberately, confirm the test fails.** Make a targeted change to the code you believe is responsible — one that should make the behavior wrong. Run the test. If it fails, you have confirmed your hypothesis. If it passes, your hypothesis is wrong: either this test is not watching the code you changed, or the code is being reached through a different path. Revert your break immediately either way.

8. **Note coverage gaps.** Look at the component you've been studying. What branches or paths were not covered by any assertion you read? What error conditions were not tested? Write these down in your artifact. These are the risky spots.

---

## Produce the artifact

At the end of this process, write a contract-and-probe summary for the component you studied. Use this template:

```
## Contract: <ComponentName>

**Source:** <path to source file>
**Tests:** <path to test file(s)>
**Altitude read:** unit / integration / e2e (circle one)

### Behaviors asserted
- <behavior 1: input → output / effect>
- <behavior 2: input → output / effect>
- <behavior 3: edge case → expected outcome>
- <behavior 4: error condition → expected error/response>
(list every distinct assertion cluster you found)

### How the component is constructed (from setup)
- Required dependencies: <list>
- Key fixture/factory used: <name and what it builds>
- Minimum wiring to instantiate: <brief description>

### Probe result
- Test run: <name of the test you ran>
- Baseline: PASS ✓
- Deliberate break: <what you changed (one line/value)>
- Result after break: FAIL ✓  (confirms this test watches this code)
- Reverted: yes

### Coverage gaps noted
- <branch or path with no covering assertion>
- <error condition not tested>
- (note "none obvious" if coverage looks complete for the behaviors you care about)
```

This artifact is your evidence that you understand the component well enough to change it safely. The probe section is particularly important: it is the difference between "I think I'm in the right place" and "the machine confirmed I'm in the right place."

---

## Pitfalls

**Pitfall 1: Assuming the test suite is exhaustive**
The tell: you change a behavior that "should be covered" and a bug slips through — or you read the tests and feel confident, then discover at code-review time that you missed a key edge case. Fix: explicitly ask what is *not* asserted, not just what is. After reading the assertions, look at the function's branches and ask whether each one has a corresponding test. Coverage gaps are invisible unless you look for them deliberately.

**Pitfall 2: Reading e2e tests to answer a unit-contract question**
The tell: you have read a dozen tests and you still can't say precisely what a single function is supposed to return in the error case, because the tests you read were driving a full HTTP flow. Fix: identify the altitude you need before you start reading. If your question is "what does `calculateDiscount` return when the cart is empty?", find the unit test for `calculateDiscount`. The e2e test that exercises a checkout flow might incidentally test this, but you are looking for a needle in a haystack.

**Pitfall 3: Trusting a skipped or disabled test**
The tell: you find a test marked `skip`, `xit`, `@Ignore`, `t.Skip()`, or similar, and treat its assertions as current contract. Fix: a disabled test is not running in CI. It may have been disabled because it started failing and nobody had time to fix it, or because the behavior it tested was intentionally changed. Read disabled tests for historical context — they tell you what someone *once* intended — but do not count them as current specification. Note them in your coverage gaps.

**Pitfall 4: Passive reading only — never running anything**
The tell: you produce a contract summary based entirely on reading, without ever running a test. When you later make a change you "understood," it breaks something you were sure was covered. Fix: run the probe. It takes five minutes and it replaces an unbounded amount of uncertainty with a binary confirmation. Reading a test tells you what someone intended. Running a test and breaking the code tells you what the machine actually enforces, right now, in your checkout.

**Pitfall 5: Making the break too broad**
The tell: you comment out an entire function, the test fails, and you say "confirmed." But you haven't confirmed which line mattered. When you later make your real change — which is narrower — you can't predict the outcome. Fix: break exactly one thing at a time. Change one return value. Invert one conditional. The more surgical the break, the more information the failure gives you.

**Pitfall 6: Ignoring test-file organization as a signal**
The tell: you read individual tests in isolation without noticing that they are grouped into describes, and you miss the fact that one describe block contains all the error-path tests while another contains happy-path tests. Fix: read the describe structure before reading individual tests. The organization encodes the author's mental model of the component's behavior space. Missing it is like reading a chapter without noticing its section headings.

---

## Terms used

- **test suite** — the collection of automated tests for a codebase; the totality of machine-verifiable specification the team has written.
- **unit test** — a test pinning a single function's or class's contract in isolation, with all external dependencies faked or stubbed.
- **integration test** — a test exercising how multiple components work together, with some or all real dependencies in play.
- **end-to-end (e2e) test** — a test driving a full user-visible flow through the system from the outside, confirming that the assembled pieces produce the right observable result.
- **fixture** — preset data or state a test relies on: a seed database row, a hardcoded JSON object, a file on disk that the test code loads.
- **factory** — a helper function that constructs objects or state for tests, typically with sane defaults and the ability to override specific fields; encodes what a valid instance looks like.
- **arrange / act / assert** — the three phases of a test: set up the world to the required state (arrange), run the code under test (act), and verify the outcome matches expectations (assert).
- **contract** — what a function or component promises its callers: given these inputs and preconditions, it produces these outputs and observable effects. The test suite is the written-down form of this promise.
- **coverage** — which code paths the tests do and do not exercise; an indication of where the contract has been specified and where it hasn't.
- **probe** — using a test actively by running it, deliberately breaking the suspected code, and watching the test fail — a machine-confirmed hypothesis that you have found the right spot.
- **regression test** — a test added to ensure a behavior that was once broken (or once correct) stays correct; locks in a specific past behavior so it can't quietly disappear.
- **describe block** — a grouping construct in many test frameworks that names the unit or scenario under test, organizing related tests into a named cluster; the outline of the contract.
- **altitude** — how granular a view the test gives you: unit tests are low altitude (one function), integration tests are mid, e2e tests are high (full flow). Reading the wrong altitude for your question wastes time.

---

## Going deeper

**Read:** If your codebase uses a major test framework (Jest, pytest, RSpec, Go's `testing` package, JUnit), spend twenty minutes reading the framework docs on how it organizes tests, how it reports failures, and how it handles test isolation. Understanding the machinery makes you faster at navigating test files.

**Practice:** Pick a component you used in the rung 5 or 6 exercises. Spend thirty minutes producing the full contract-and-probe artifact above without reading the source at all — only the tests. Then read the source. Note the gaps between what the tests committed to and what the code actually does. Those gaps are the risk zones.

**Practice:** Find a test that is disabled or skipped in your codebase. Read it, then find the corresponding source. Try to understand why it was disabled — did the behavior change? Did the test become flaky? Can you re-enable it? This exercise builds your sense of how tests decay and what that decay signals.

**Bridge to Rung 8:** The tests tell you what the code does right now. They are silent on the question of *why it came to do it that way*. Why is this edge case handled with a special branch instead of a general rule? Why was this field added to the response body? Why does the factory set this one field to an unusual default? The tests cannot answer these questions. The answers live in version control — in the commit that introduced the test, the PR that reviewed it, the ticket that prompted it. Rung 8 is about mining that layer of context: using git blame, git log, and the pickaxe to recover the reasoning behind the code, which is the thing no amount of reading current files can give you.

Tests say: here is what the code does. History says: here is why anyone decided it should do that. Both together give you a complete picture. Rung 7 gets you the first half. Rung 8 gets you the second.
