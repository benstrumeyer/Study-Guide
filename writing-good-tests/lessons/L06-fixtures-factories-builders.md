# L06 — Fixtures, Factories, and Builders: Test Data With Intent

> **The invisible argument**: The test data you don't show is the design decision you'll regret.

**Tier:** Intermediate  ·  **Lesson handle:** A factory or builder for a domain object that returns a valid default, two tests rewritten to override only the field their behavior cares about, and one over-shared fixture identified for retirement.

---

## Intuition

Imagine walking into a coffee shop and ordering a latte. You do not say: "I would like water heated to approximately ninety-three degrees Celsius, combined with two shots of espresso extracted from beans ground at setting seven, served in a ceramic cup with a handle, at a ratio of one part espresso to five parts steamed whole milk, topped with a thin layer of microfoam, in a twelve-ounce vessel." You say: "A latte, please. Oat milk. No sugar."

You start from a default — the shop's canonical latte — and you state only what differs from that default for you, right now, in this moment. Everything else is assumed. The barista does not need you to specify the cup or the machine or the water temperature. Those are invariants of every latte. Your override — oat milk, no sugar — is the sentence. It is the thing that makes your order yours.

This is exactly how good test data works.

When you write a test for the rule "a transfer fails when the source account balance is zero," the test cares about one field: the balance. It does not care about the account holder's name, address, creation date, account number format, currency code, or timezone. Those fields need to be valid — the object must pass its own invariants, or the code under test will crash on precondition checks before you get to the behavior you care about — but they are not the subject of this test. They are the water, the cup, the machine.

A factory or builder is the barista. You call it, and you get back a valid, ordinary account. Then you say "balance zero," and that single override becomes the test's statement of intent. Anyone reading the test sees instantly: this test is about what happens when the balance is zero. Everything else is noise that has been safely moved off-screen.

When your tests do not have this, you feel it. The arrange section balloons into a twelve-line construction project. Every field gets a value, most of them arbitrary. You copy the block into the next test, change one field, and now the two tests are structurally identical except for one value — but neither announces clearly which field is the point. Six months later, a new developer reads both tests and cannot tell whether the name or the address or the balance is what drives the difference. The test has lost its voice.

The lesson from this rung is simple to state and surprisingly hard to apply consistently: make the default valid, and make the override salient.

---

## What's actually happening

### Three tools, three tradeoffs

There are three distinct mechanisms for producing test data, and they exist on a spectrum from maximum locality to maximum reuse. Understanding the tradeoffs lets you pick the right tool for each test.

**Inline literal data** is the most local: you construct the object directly in the test body, spelling out every field. The benefit is that everything the test depends on is visible in the test. The cost is verbosity. For a two-field value object this is fine. For a domain entity with fifteen fields — half of which have validation constraints — it is a wall of noise that buries the signal.

**Fixtures** are shared setup blocks that run before one or more tests, typically in a `beforeEach`, a `setUp` method, or an `@Before` annotation. Their purpose is to amortize the construction cost when many tests genuinely need the same starting state. A fixture is appropriate when the shared state is conceptually cohesive and the tests using it are all exercising variations on the same scenario. The risk is that fixtures attract scope creep: as more tests are added, the fixture grows to accommodate them, and it begins to serve too many masters. Once a fixture is load-bearing for fifty tests, you cannot change it for a new test without auditing whether any of the other forty-nine break. The fixture has become a rigid contract that outlives its usefulness.

**Factories** are functions (or static methods) that build a valid object with sensible defaults and return it. The caller does not need to specify anything unless they want to deviate from the default. A factory is the foundational step up from inline construction: it centralizes the "what does a valid object look like" knowledge, so if the object's required fields change, you update one place instead of every test that constructs one. Factories are what most mature codebases arrive at naturally once the pain of copy-pasted construction becomes obvious.

**Builders** take this one step further with a fluent interface: the caller starts from a valid default and chains override calls to customize exactly the fields the test cares about. The canonical form is something like `aUser().withBalance(0).build()`. The builder pattern is especially valuable when objects have many optional dimensions and different tests need to vary different combinations. It also reads naturally: the chain of `.with` calls is a sentence describing the relevant characteristics of the test subject.

### The Object Mother pattern

The **Object Mother** is an older named pattern from the early 2000s XP community. An Object Mother is a class or module full of named factory methods for canonical test objects: `anActiveUser()`, `aSuspendedUser()`, `aUserWithExpiredPassword()`. Each method returns a ready-made object for a common scenario. Object Mothers are useful when a small vocabulary of canonical states covers most of your test needs. Their limitation is combinatorial: if you need an active user with a zero balance *and* a suspended user with a zero balance, you need two separate factory methods, or you start passing parameters into the mother — at which point you have reinvented the builder.

In practice, many teams blend the approaches: a factory handles the valid-by-default baseline, a builder handles ad-hoc field overrides, and a small number of Object Mother-style named helpers handle the two or three canonical scenarios that appear constantly.

### Making the default valid

This is the point that almost everyone misses the first time they write a factory. The factory must return an object that would pass all domain validation. If the object has a constraint that `email` must be a valid address, the default email must be a valid address. If `createdAt` must be in the past, the default must be in the past. If `balance` must be non-negative, the default must be non-negative.

The reason this matters is subtle. If the factory produces an invalid object, every single test that uses the factory has to fix it up before it can exercise the behavior it cares about. The fix-ups scatter across test bodies and soon become invisible noise that developers copy without reading. The factory has failed at its one job — removing the construction ceremony — and has instead exported the ceremony to a hundred callsites.

A valid-by-default factory means the test only has to state what is unusual. The valid remainder stays silent.

### Making the override salient

Salience is about signal-to-noise ratio. When a test overrides one field from the factory default, that override is the loudest thing in the arrange section. It is loud because it is the only thing — everything else is compressed into the factory call. The reader's eye lands on the override first, and they understand immediately: this test is about *that field*.

If instead the test specifies every field explicitly, the override drowns in a sea of equally-weighted assignments. The reader has to do archaeology to find what is different from the adjacent test and why.

The discipline is: every field you specify in a test that is not the subject of that test is a noise word. A factory and a builder are the tools that let you suppress the noise and amplify the signal.

### The over-shared fixture trap

The over-shared fixture is the gradual decay product of a fixture that was reasonable when it was created and slowly became unreasonable as tests accumulated around it.

Consider a shared setup block that builds a `User`, an `Account`, an `Order`, and three `LineItems`, then inserts all of them into an in-memory repository. When the fixture was written, five tests needed all of that state. Over time, thirty more tests were added to the same test class or file because they were "related." Twenty of those thirty tests only care about the `Account`. Ten only care about the `Order`. But they all inherit the full fixture because it is already there.

Now the fixture is doing three things wrong simultaneously.

First, it is creating objects for tests that do not need them, wasting time and making setup brittle. If the `LineItem` constructor changes, all forty tests fail in setup, including the ones that never looked at a `LineItem`.

Second, it is hiding the relevant data from each test. The test that cares about the account balance cannot show you "account with zero balance" because the account was built by the fixture with an unspecified (probably non-zero) default balance. The relevant setup is invisible and remote.

Third, it creates accidental coupling between tests. If you need one test to start with a different account state, you cannot change the fixture (because it would break the others), so you add a second setup block, or you mutate the fixture's result in the test body (which is worse), or you copy the whole thing into a new test class — and now you have maintenance fragmentation.

The fix is always the same direction: replace the over-shared fixture with a factory or builder, and have each test build exactly the state it needs. The cost of this is slightly more code per test. The benefit is that each test is a complete local story. A reader can understand it without scrolling to a distant setup block.

This connects directly to Rung 3's **mystery guest** smell: when the test body refers to data that was defined far away, in setup you have to read separately to understand what the test is doing. A factory call with a salient override is the cure. The object is built right there, in the arrange phase, and the override announces the scenario.

### The spectrum, not a binary

These approaches are not mutually exclusive, and choosing between them is a matter of judgment, not doctrine.

Inline construction is correct for very simple objects, especially value objects with two or three fields. Forcing those through a factory is over-engineering.

A fixture is correct when multiple tests genuinely share a complex starting state and the state is stable. An integration test class where every test exercises the same repository implementation against the same seeded database schema is a reasonable place for a shared setup.

A factory is correct for most domain entity construction across a test suite. It is the workhorse tool.

A builder is correct when tests need to vary many different combinations of fields and you want the override to read clearly in the test body.

The mistake is not using any of these tools. The mistake is letting inline construction sprawl, or letting a fixture absorb more and more tests until it becomes a monolith.

### Determinism and factories

There is one subtle danger in factories that deserves its own callout because it leads directly to the topic of Rung 7.

If your factory generates values using randomness or the wall clock — a random account ID, a `createdAt` of `DateTime.now()` — it will behave correctly most of the time and fail mysteriously sometimes. A random ID might collide with another randomly-generated ID in the same test run. A current timestamp might fall on a boundary that a date-range check treats differently depending on when the test runs. These failures are intermittent, hard to reproduce, and almost impossible to debug unless you know to look at how the factory generates its fields.

The rule: factories that produce data for deterministic tests must themselves be deterministic. Use fixed, literal values for anything that could vary — a specific date, a specific ID format, a specific numeric value. If you need variation, inject it explicitly or use a deterministic sequence. Do not let the factory reach out to the clock or a random number generator silently.

This is the bridge to Rung 7. Once you understand that factories can silently introduce nondeterminism, you understand why controlled time sources and seeded random generators matter. The discipline of valid-by-default, salient-override factories is the prerequisite to the discipline of fully deterministic test data.

---

## The workflow (copy this)

Follow these four steps any time you find yourself constructing domain objects in tests.

**Step 1: Write a factory that produces a valid default.**

Identify the domain object you construct most often across your test suite. Write a single function — call it `aUser()`, `anAccount()`, `anOrder()` — that returns a fully valid instance of that object with sensible, hardcoded defaults for every required field. The defaults should be realistic-looking but obviously synthetic (a name like "Test User", an email like "test@example.com", a date like 2000-01-01). Run your test suite to confirm the factory produces valid objects — nothing should be failing on validation constraints.

**Step 2: Add builder-style overrides for commonly-varied fields.**

Identify the three or four fields that different tests most often need to set differently. Add override parameters or chaining methods. If you are writing a language with method chaining, make each override return a new copy of the builder rather than mutating it — immutability in the builder prevents a test from accidentally affecting another test that shares the same builder instance.

If your language or style makes fluent builders cumbersome, a simple object-spread or keyword-argument pattern achieves the same result: `aUser({ balance: 0 })`. The mechanism matters less than the outcome: the test states only the salient field.

**Step 3: Rewrite your noisiest tests to override only what is salient.**

Go to two or three tests with verbose arrange sections. For each, ask: "Of all the fields this test specifies, which one is the behavior under test actually sensitive to?" Everything else should move to the factory default. Rewrite the arrange as a factory call with a single override. Read the rewritten test aloud. If the override is the first thing you read, and the behavior-under-test is obvious from that override, the refactor succeeded.

**Step 4: Hunt and retire an over-shared fixture.**

Find a setup block that more than a handful of tests depend on. Check whether each test actually needs everything the fixture provides. If you find tests that only care about a subset of the fixture's state, those tests are candidates for refactoring: replace the fixture dependency with a direct factory call inside the test body. Start with the tests that are most obviously over-relying on the fixture. You do not have to migrate everything at once — incrementally decomposing an over-shared fixture is the right approach.

---

## Produce the artifact

Below is a skeleton in a generic pseudocode style. Adapt the syntax to your language; the shape is what matters.

```
// ── Factory with valid defaults ──────────────────────────────────────────────

function aUser(overrides = {}) {
  return new User({
    id:        "user-001",
    name:      "Test User",
    email:     "test@example.com",
    createdAt: date(2000, 1, 1),   // fixed date, never DateTime.now()
    balance:   100,
    status:    "active",
    ...overrides                   // caller overrides only what is salient
  })
}

// ── Optional builder wrapper (useful when overrides are many or chained) ─────

class UserBuilder {
  constructor() {
    this._data = aUser()           // start from the factory default
  }
  withBalance(amount) {
    this._data = { ...this._data, balance: amount }
    return this
  }
  withStatus(status) {
    this._data = { ...this._data, status: status }
    return this
  }
  build() {
    return new User(this._data)
  }
}

function aUserBuilder() {
  return new UserBuilder()
}


// ── BEFORE: verbose arrange hides intent ─────────────────────────────────────

test("transfer fails when source balance is zero") {
  // Why are name, email, createdAt here? They are noise.
  const source = new User({
    id:        "user-001",
    name:      "Alice",
    email:     "alice@example.com",
    createdAt: date(2022, 3, 15),
    balance:   0,
    status:    "active",
  })
  const destination = new User({
    id:        "user-002",
    name:      "Bob",
    email:     "bob@example.com",
    createdAt: date(2021, 7, 4),
    balance:   500,
    status:    "active",
  })

  const result = transfer(source, destination, amount: 50)

  assert(result.isFailure)
  assert(result.reason == "insufficient_funds")
}

// ── AFTER: salient-only override announces intent immediately ────────────────

test("transfer fails when source balance is zero") {
  const source      = aUser({ balance: 0 })   // ← the entire story, one line
  const destination = aUser()                 // ← destination state irrelevant

  const result = transfer(source, destination, amount: 50)

  assert(result.isFailure)
  assert(result.reason == "insufficient_funds")
}


// ── BEFORE: second test equally noisy ────────────────────────────────────────

test("transfer fails when source account is suspended") {
  const source = new User({
    id:        "user-001",
    name:      "Alice",
    email:     "alice@example.com",
    createdAt: date(2022, 3, 15),
    balance:   500,            // non-zero this time, but you have to scan to notice
    status:    "suspended",
  })
  const destination = new User({
    id:        "user-002",
    name:      "Bob",
    email:     "bob@example.com",
    createdAt: date(2021, 7, 4),
    balance:   500,
    status:    "active",
  })

  const result = transfer(source, destination, amount: 50)

  assert(result.isFailure)
  assert(result.reason == "account_suspended")
}

// ── AFTER: intent is the first word ──────────────────────────────────────────

test("transfer fails when source account is suspended") {
  const source      = aUser({ status: "suspended" })  // ← the story
  const destination = aUser()

  const result = transfer(source, destination, amount: 50)

  assert(result.isFailure)
  assert(result.reason == "account_suspended")
}


// ── Over-shared fixture candidate for retirement ─────────────────────────────
//
//  BEFORE — shared beforeEach that all 40 tests in this file inherit:
//
//  beforeEach {
//    this.user    = new User({ id: "u1", name: "Alice", email: "...", balance: 500, status: "active" })
//    this.account = new Account({ id: "a1", owner: this.user, type: "checking", limit: 1000 })
//    this.order   = new Order({ id: "o1", account: this.account, items: [...three LineItems...] })
//  }
//
//  Problem: tests that only care about balance inherit the Order and LineItems.
//           If LineItem's constructor signature changes, all 40 tests break in setup.
//           The balance field is invisible — you can't tell what "500" means from each test.
//
//  AFTER — each test builds what it needs:
//
//  test("applies discount when balance exceeds threshold") {
//    const user = aUser({ balance: 600 })    // salient: balance above threshold
//    const result = applyDiscount(user, discount: 0.10)
//    assert(result.discountApplied == true)
//  }
//
//  The order and account never appear. They were never needed.
```

---

## Pitfalls

**Pitfall 1: The over-shared rigid fixture.**
The tell: a `beforeEach` or `setUp` that has grown beyond three or four objects, where individual tests only need a fraction of what the fixture provides, and where you are afraid to modify the fixture because changing it might break tests you haven't looked at yet.
Fix: move fixture construction into the test bodies that actually need it, using a factory. Do not delete the fixture at once — decompose it incrementally, test by test, as you touch each area.

**Pitfall 2: The invalid default.**
The tell: your factory is called in a test, but before the test can do anything, it has to set three more fields to make the object valid. You see lines like `user.email = "test@example.com"` in test bodies after the factory call, or assertions that fail with "email is required" before they even reach the behavior under test.
Fix: go back to the factory and make those fields part of the default. Every field with a domain validity constraint must have a valid default value in the factory. The test body should never need to fix up an invalid factory product.

**Pitfall 3: Factories with random or time-based fields.**
The tell: tests using the factory pass consistently in local development but occasionally fail in CI, with errors like "duplicate key" or "date must be in the past." You realize the factory calls `Math.random()` or `new Date()` to populate an ID or timestamp.
Fix: replace random or time-based generation in factories with fixed, literal values. If you need uniqueness across many objects built in the same test, use a deterministic counter (a module-level integer you increment) rather than a random generator. Foreshadow: Rung 7 covers seeded random sources and injected clocks for code under test — the same discipline applies to test data factories.

**Pitfall 4: Builders that over-abstract trivial data.**
The tell: you create a full fluent builder class for a two-field `Point` object. The builder is fifty lines of code. The test that uses it is five. The cognitive overhead of the builder pattern outweighs any benefit.
Fix: match the mechanism to the complexity. For simple value objects with two or three fields, an inline literal or a one-line factory function is correct. A builder earns its keep when the object has many fields, many dimensions of variation, or when the construction logic is complex enough to warrant a dedicated class. Apply the simplest tool that achieves a salient override.

**Pitfall 5: Data defined far from use.**
The tell: the factory call is at the top of a long test body or in a beforeEach, and the assertion is twenty lines later. By the time you reach the assertion, you have forgotten what values the factory produced. The test has recreated the mystery guest problem at a smaller scale.
Fix: keep factory calls close to the assertion they enable. In the arrange phase of the test, not in a shared setup block. If the arrange is still long because multiple objects need to be built, consider whether the test is doing too much, or whether helper functions local to that test file would compress it.

**Pitfall 6: Treating the factory as a documentation substitute.**
The tell: tests rely on the factory to provide meaningful default values, but the factory's defaults are not documented, and new developers cannot tell what "a valid user" means without reading the factory source. They start writing tests that depend on specific defaults without knowing those defaults are arbitrary choices, not domain invariants.
Fix: make factory defaults obviously synthetic, not realistic. A name like "Test User" signals clearly that the value is a placeholder. A realistic-looking name like "John Smith" invites readers to wonder whether the name matters. Obvious placeholders announce themselves as defaults and do not mislead.

---

## Terms used

- **Fixture**: Shared test setup, useful when many tests need the same state and dangerous when it becomes a rigid blob many tests depend on.

- **Factory**: A function that builds a valid object with sensible defaults so tests get a working object without specifying every field.

- **Builder**: A construct that starts from a valid default and lets a test fluently override only the one field its behavior depends on.

- **Object Mother**: A named-helper pattern that returns ready-made canonical test objects for common scenarios, such as `anActiveUser()` or `aSuspendedUser()`.

- **Valid-by-default**: A factory or builder design where the produced object is already in a valid ordinary state so each test mutates only what is salient.

- **Salient override**: The single field a test changes from the default, which doubles as the test's statement of intent.

- **Over-shared fixture**: A large shared setup many tests lean on, so changing it for one test breaks others and hides each test's relevant inputs.

- **Mystery guest**: A test whose driving data lives far away in distant setup, making the test body incomprehensible on its own. The salient-override pattern is its direct cure.

- **Determinism**: The property that a test gives the same verdict on every run and every machine, depending only on the behavior under test.

- **Flaky test**: A test that sometimes passes and sometimes fails without a behavioral change, training the team to ignore red bars. Factories with random or time-based fields are a hidden source of flakiness.

- **Arrange-Act-Assert (AAA)**: The three-phase shape of a test — set up the situation (arrange), perform the one behavior under test (act), then assert on an observable result. A factory call with a salient override is the ideal arrangement step.

- **Test independence**: The property that a test passes or fails the same way alone, in any order, and in parallel, regardless of other tests. Over-shared fixtures frequently break test independence.

---

## Going deeper

**Read:**
- Martin Fowler's "ObjectMother" bliki entry gives the original articulation of the pattern and its motivations. His "Test Data Builders" entry from Gerard Meszaros's work covers the builder evolution.
- In *xUnit Test Patterns* (Meszaros), the chapters on "Fresh Fixture" vs. "Shared Fixture" explain the tradeoff at length with concrete state-machine diagrams. Even if you read only those two chapters, the vocabulary for discussing fixture design becomes precise.
- Nat Pryce's original post on Test Data Builders explains the pattern from the perspective of someone who had already lived the Object Mother limitations.

**Practice:**
- Take any test file in your current codebase that has a `beforeEach` or `setUp` touching more than three objects. Run a ten-minute exercise: for each test in that file, highlight the fields it actually asserts on or whose values affect the assertion. Delete everything in the arrange section that is not highlighted. Then write a factory that would have produced that minimal object. Count how many lines the arrange section shrinks to.
- Write a factory for your most-tested domain entity. Make every default a fixed, obviously-synthetic value. Run your suite. Note how many tests you could now rewrite with a single-line arrange.
- Find one test where the arrange section is longer than the act and assert sections combined. Rewrite it using a factory and a single salient override. Show it to a colleague who did not write the test and ask them what it is testing. If they answer correctly within ten seconds, the factory has done its job.

**Bridge to Rung 7 — Deterministic Tests:**
The discipline you have just learned — make factories produce fixed, literal values — is the entry point to a broader discipline: every aspect of your test environment must be deterministic. Factories handle the data you construct. But the code under test may itself reach out to sources of nondeterminism: the wall clock (to stamp a `createdAt`), a random number generator (to produce an ID), file system ordering (to iterate a directory), or concurrent timers (to schedule a retry). Rung 7 addresses each of these sources directly. The pattern is always the same: find the point where the nondeterministic value enters the system, replace the direct call with an injected dependency, and in tests inject a controlled, deterministic version — a fixed clock, a seeded generator, a sorted file list. Once you understand that valid-by-default factories are simply the test-data expression of that same principle, Rung 7's techniques will feel like a natural extension rather than a new idea.
