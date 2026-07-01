# Testing as a Design Tool

> **The core mental move**: a test is the first client of your code. When a test is hard to write, the pain is feedback about your design, not about testing — hard-to-test almost always means hard-to-use.

**Tier:** Advanced  ·  **Lesson handle:** Take an existing function and try to write a unit test with no mocking and no I/O setup. If you can't, identify the coupling or I/O entanglement in the way and refactor until the test is trivial. Write down what the test difficulty revealed about the design.

---

## Intuition

Most people meet testing as a chore: write the code, then write tests to prove it works, ideally hitting some coverage number a manager cares about. Framed that way, testing is a tax on shipping — something you do because you're supposed to.

There's a more useful frame. A test is just *code that uses your code*. It's the very first caller of the interface you designed in Rung 5. And because of that, the experience of writing a test is a direct, honest measurement of what it's like to *use* your code. If a test needs fifty lines of setup, ten mock objects, and a running database before it can check one behavior, that's not a testing problem — it's telling you that *using* this code in any context requires fifty lines of setup, ten collaborators, and a database. The test difficulty is the design difficulty, surfaced early.

This reframe changes what testing is *for*. Verification — "does it work?" — is the obvious benefit and a real one. But the deeper benefit is *design feedback*: tests exert a constant pressure toward low coupling (Rung 3), separated I/O (Rung 4), and clean interfaces (Rung 5), because code with those properties is easy to test and code without them is agony to test. Listen to that pressure and your designs improve. Fight it (with ever-heavier mocking) and you've silenced your best early-warning system.

---

## What's Actually Happening

### Testability is a proxy for good design

The properties that make code testable are the same properties that make it good:
- **Low coupling** — a unit you can test in isolation is a unit that doesn't drag ten others along with it.
- **Separated side effects** — logic you can test without I/O is logic that isn't tangled with the network or disk, which means it's reusable and reasoned-about independently.
- **Clear contracts** — a unit with well-defined inputs, outputs, and errors (Rungs 5–6) is one whose test you can actually write, because you know what to assert.
- **Determinism** — a unit that gives the same output for the same input is testable; one that depends on the clock, randomness, or global state is flaky to test *and* hard to reason about.

So when testing hurts, don't ask "how do I force this into a test?" Ask "what about this design is the test complaining about?" Usually the answer is one of the four above, and fixing it improves the code for every caller, not just the test.

### Test behavior, not implementation

The single most important discipline for a test suite that *helps* rather than *hinders*: assert on observable behavior (what the code does, from a caller's perspective) rather than implementation details (how it does it internally). A test that says "calling `withdraw(50)` on a \$100 account leaves a \$50 balance" tests behavior — it stays green through any refactor that preserves that behavior. A test that says "calling `withdraw` invokes `this._ledger.append()` exactly once with these arguments" tests implementation — it goes red the moment you refactor the internals, *even though the behavior is unchanged*.

Implementation-coupled tests are why so many people hate tests: they turn the test suite into a cast that fights every change, the opposite of what tests are for. Tests should give you the *confidence to refactor* (Rung 8); implementation tests do the reverse. The rule of thumb: if a behavior-preserving refactor breaks your test, your test was testing the wrong thing.

### The test pyramid as an economic argument

The "pyramid" — many fast unit tests at the base, fewer integration tests in the middle, a thin layer of end-to-end tests on top — isn't an arbitrary ratio. It's an argument about the economics of feedback:
- **Unit tests** are milliseconds, run on every save, pinpoint the failure to one unit. Cheap to write, cheap to run, precise. So you want lots.
- **Integration tests** exercise real collaborators (a real database, real wiring), catching the bugs units-in-isolation miss — but they're slower and less precise about *where* it broke. Valuable, but you want fewer.
- **End-to-end tests** drive the whole system as a user. They give the highest confidence that the thing actually works, but they're slow, flaky, and when they fail they tell you *something* is wrong without saying what. So you want only a thin layer covering critical user journeys.

The shape follows from speed × precision × confidence. Inverting it (mostly E2E, few units — the "ice cream cone") gives you a slow, flaky suite that everyone learns to ignore.

### Test-driven design (the design half of TDD)

Writing the test *first* — before the implementation — is most valuable not as a workflow ritual but as a design forcing-function. To write a test before the code exists, you must answer: what does the caller want to pass in, what do they want back, and how do they want to handle failure? That's exactly designing the interface from the caller's side (Rung 5). The test is the first caller, written first, so the interface comes out caller-shaped. You don't have to be a TDD purist to use this; even writing one usage example before implementing tends to produce a better interface.

### Mocking: a tool with a sharp edge

Mocks (and stubs/fakes) let you replace a real collaborator with a controllable stand-in, so you can test a unit without its dependencies. They're necessary at boundaries — you don't want a unit test charging a real credit card. But heavy mocking is a code smell: if you need to mock five things to test one unit, the unit is too coupled (Rung 3). And mocking *internal* collaborators tends to produce implementation-coupled tests (above). Prefer designs where the core logic is pure (no collaborators to mock) and I/O is pushed to the edges where a thin integration test covers it. Reach for mocks at real boundaries, not as a way to live with bad coupling.

---

## The Workflow (copy this)

**Step 1: Try the trivial test first.** Before adding any mock or fixture, try to test the behavior with plain inputs and outputs. If that works, your design is already clean.

**Step 2: When it's hard, diagnose, don't brute-force.** If you can't test without heavy setup, stop and ask which property is missing: too coupled? I/O entangled? non-deterministic? unclear contract?

**Step 3: Refactor for the missing property.** Push I/O to the edges so the core is pure. Inject dependencies instead of reaching for globals. Split the unit so each piece has one testable job. The refactor that makes the test easy makes the code better.

**Step 4: Assert on behavior.** Write assertions a caller would care about (outputs, state changes, errors), not internal call sequences. Imagine refactoring the internals — your test should survive.

**Step 5: Place the test on the pyramid.** Pure logic → unit test. Real wiring/persistence → a few integration tests. Critical user journey → one E2E test. Don't push everything to E2E.

**Step 6: Mock only at boundaries.** If you're mocking internal collaborators, treat it as a coupling signal and reconsider the design before reaching for the mock.

---

## Produce the Artifact

The artifact is a **"the test told me to refactor" writeup**. Worked example.

**The function (hard to test):**
```js
async function sendWeeklyDigest(userId) {
  const user = await db.users.find(userId);            // I/O
  const posts = await db.posts.since(user.lastSeen);   // I/O
  const unread = posts.filter(p => !p.readBy.includes(userId) && p.score > 10);
  const html = renderDigestTemplate(user, unread);
  await emailClient.send(user.email, 'Your digest', html); // I/O
}
```
**Trying to unit-test it:** I can't assert "the right posts are selected" without standing up a fake database, a fake email client, and a user fixture — three mocks to verify one line of actual logic (the `filter`). The test difficulty is screaming that the *interesting logic is buried between three I/O calls* (Rung 4: essential logic tangled with side effects; Rung 3: coupled to db and email).

**What the difficulty revealed:** the post-selection rule — the only part with real domain logic and real risk of being wrong — has no independent existence. It can't be tested, reused, or reasoned about without the whole I/O apparatus.

**The refactor (extract the pure core):**
```js
// Pure: no I/O, deterministic, trivially testable.
function selectDigestPosts(posts, userId, minScore = 10) {
  return posts.filter(p => !p.readBy.includes(userId) && p.score > minScore);
}

// Thin shell: orchestrates I/O, almost no logic.
async function sendWeeklyDigest(userId) {
  const user = await db.users.find(userId);
  const posts = await db.posts.since(user.lastSeen);
  const unread = selectDigestPosts(posts, userId);
  await emailClient.send(user.email, 'Your digest', renderDigestTemplate(user, unread));
}
```
**The test, now trivial — no mocks, no I/O:**
```js
test('selects unread posts above the score threshold', () => {
  const posts = [
    { id: 1, score: 20, readBy: [] },
    { id: 2, score: 20, readBy: ['u1'] },  // read -> excluded
    { id: 3, score: 5,  readBy: [] },       // low score -> excluded
  ];
  expect(selectDigestPosts(posts, 'u1').map(p => p.id)).toEqual([1]);
});
```
**Writeup:** The difficulty of testing forced the valuable logic out of the I/O sandwich and into a pure function. Now the risky part (selection rules) is exhaustively unit-tested in milliseconds with zero setup; the I/O shell gets one integration test. The code is also *better* independent of testing: the selection rule is now named, reusable, and reasoned-about in isolation. The test was right.

---

## Pitfalls

### Pitfall 1: Testing implementation details

Asserting on internal calls/structure makes tests break on refactors that preserve behavior, turning the suite into a cage. The fix: assert on observable behavior only.

### Pitfall 2: Brute-forcing past test pain with mocks

Piling on mocks to test badly-coupled code silences the design feedback and produces brittle tests. The fix: treat heavy mocking as a coupling signal; refactor instead.

### Pitfall 3: Chasing coverage numbers

100% coverage of trivial getters while the risky logic is untested optimizes a proxy, not the goal. The fix: target tests at risk and complexity, not at line counts.

### Pitfall 4: The inverted pyramid (ice-cream cone)

Relying mostly on slow, flaky E2E tests produces a suite people ignore. The fix: push logic into fast unit tests; keep E2E thin and focused on critical journeys.

### Pitfall 5: Non-deterministic tests

Tests that depend on real time, randomness, or shared state are flaky and erode trust in the whole suite. The fix: inject the clock/seed; isolate state so each test is independent and repeatable.

### Pitfall 6: Testing after, never before

Always writing tests last forfeits the design feedback of writing the first caller first. The fix: at least sketch the usage/test before implementing non-trivial interfaces.

---

## Terms Used

- **Unit test** — a fast, isolated test of one unit's behavior, ideally without I/O.
- **Integration test** — a test exercising several units with real collaborators (e.g., a real database).
- **End-to-end (E2E) test** — a test driving the whole system as a user would.
- **Test pyramid** — many unit, fewer integration, few E2E — a ratio justified by speed × precision × confidence.
- **Behavior vs implementation testing** — asserting on observable outcomes (refactor-safe) vs internal details (brittle).
- **Test-driven design** — writing the test first to force a caller-shaped interface.
- **Mock / stub / fake** — a controllable stand-in for a real collaborator, best used at true boundaries.
- **Pure function** — deterministic, side-effect-free; the easiest possible thing to test.
- **Flaky test** — one that passes or fails non-deterministically, usually from time/randomness/shared state.

---

## Going Deeper

**What to read next:**

- Kent Beck, *Test-Driven Development by Example* — the source; read it for the design rhythm, not as dogma.
- "Write tests. Not too many. Mostly integration." (Kent C. Dodds) and Google's Testing Blog on the pyramid — two views on the right ratio; the tension between them is instructive.
- Search "London vs Detroit / mockist vs classicist TDD" for the debate on how much to mock — understanding both schools clarifies your own defaults.

**Practice:**

Pick the function in your codebase you'd least like to test. Try to test it without mocks. Whatever stops you is your next refactor — and it's almost certainly making the code hard to *use*, not just hard to test.

**Bridge to Rung 8:**

Tests are what make change safe — they're the harness that lets you alter a system's structure while proving its behavior is unchanged. That safety is the precondition for the next rung: refactoring and the disciplined management of technical debt.
