# Rung 6 — Designing for Testability

> **Test pain is a design signal**: when a unit is hard to test, the test is not the problem — the coupling is.

**Tier:** Intermediate  ·  **Lesson handle:** A unit that was hard to test because it built its own dependency or read the clock directly, refactored to introduce a seam (inject the dependency / inject a clock), with the previously-impossible test now made trivial.

---

## Intuition

Imagine two dishwashers sitting side by side in a repair shop. The first one is a sleek sealed unit. No access panels, no removable spray arms, no exposed pump housing. The motor is buried under three layers of welded sheet metal. The repair technician can run it, watch it cycle, and infer that something inside is failing — but to actually reach the broken part, they have to cut the machine open. Any test they run is end-to-end: fill it, run a cycle, and check whether the dishes come out clean. That works, mostly, but it's slow, it requires real dishes and real water, and when it fails you cannot tell whether the problem was the pump, the heating element, or the spray arm without further surgery.

The second dishwasher has access panels. The pump housing has a quarter-turn cap. The spray arms unclip. The heating element plugs in on a connector. The technician can pull the pump out, hook it to a test bench, drive it at a known voltage, and measure its output in thirty seconds. They don't need dishes. They don't need water. They substitute a controlled input and observe a controlled output. The machine was designed to be serviced.

A seam is an access panel. It is a place in your code where you can reach in and swap a part — a collaborator, a clock, a random number source, a file system call — without rebuilding the surrounding machine. When a unit has seams, you can test it in isolation. When it has no seams, you can only test it end-to-end, and every test brings the whole real world along: the real database, the real clock, the real random number generator, the real network. That is not impossible, but it is slow, fragile, and nondeterministic. More importantly, it is a symptom. The unit is telling you it cannot be pried apart from the world it was welded to.

The lesson of this rung is simple to state and takes years of repetition to internalize: **feel the test pain early, read it as a design message, and respond by introducing the seam before you write another line of logic.** The test is not being difficult. The test is being honest.

---

## What's actually happening

### Test pain as a design signal

When you sit down to write a unit test and you find yourself writing setup code that takes fifty lines before you can call the function under test, something is wrong. When you discover that calling the function fires a network request, writes to a file, or branches on the current day of the week, something is wrong. When you realise that to isolate the behavior you care about you would need to mock out fifteen things, something is wrong.

The natural temptation is to blame the test. "This just isn't unit-testable code. We'll write an integration test instead." That is the wrong conclusion. The right conclusion is: this code has embedded assumptions about the world, and those assumptions are not visible at its interface. The code is coupled to its environment in ways that are invisible from the outside. The test has revealed that coupling; the test is the messenger.

The professional response is to go fix the coupling. Not to shoot the messenger.

Coupling, in this context, means that a unit of code reaches out and grabs the things it needs rather than receiving them. It says "I will decide what database I use," "I will decide what time it is," "I will generate my own identifiers." That reaching-out behavior is what makes the unit impossible to drive in isolation. You cannot give it a different database. You cannot freeze time. You cannot replay a known sequence of identifiers. The unit controls those things, not you.

A testable unit says the opposite. It says: "Tell me what database to use. Tell me what time it is. Give me a random source." The control has inverted. Now the caller — including the test — is in charge of the environment the unit sees.

### Seams defined

A seam is a place where you can change the behavior of a program without editing the code at that place.

That definition comes from Michael Feathers's *Working Effectively with Legacy Code*, and it is worth sitting with for a moment. The key phrase is "without editing the code at that place." A seam is not just any point where you could add an `if`. It is a structural feature of the code — a parameter slot, a constructor argument, an interface boundary, a module boundary, a virtual method — that allows you to plug in a different behavior from outside. You do not have to touch the unit under test to change what it does with its database; you just hand it a different one.

Seams come in several shapes. A parameter is a seam: the function accepts the thing it needs, so the caller can supply anything. A constructor argument is a seam: the object accepts its collaborators at birth, so the test can supply fakes. An interface (or protocol, or duck-typed contract) is a seam: the unit knows only the shape of its collaborator, not its identity, so anything fitting that shape can be substituted. A module boundary is a seam: if the unit imports by name rather than hardwiring a concrete class, you can swap the module in a test context. A subclass hook (a virtual method or overridable behavior) is a seam: a test subclass can intercept behavior at that point.

The most useful seams in day-to-day TDD are the simple ones: parameters and constructor arguments. You do not need a dependency injection framework to get the benefit. A function that takes a `clock` argument instead of calling `Date.now()` directly has a seam. A class that receives a `database` in its constructor instead of instantiating one internally has a seam. Those are the moves that dissolve the common obstacles.

### Dependency injection

Dependency injection is the practice of passing a unit its collaborators rather than having the unit construct them internally. That is the whole idea. Everything else — frameworks, containers, annotations, configuration files — is infrastructure built on top of that one idea.

There are three common forms, and they exist on a spectrum rather than as rigid categories.

**Constructor injection** is the most visible and the most explicit. The unit's constructor declares what it needs, and nothing works until those things are provided. This is good for long-lived collaborators — the database, the email sender, the feature-flag client — that are configured once and used throughout the object's lifetime. The benefit is that you cannot instantiate the object without providing its dependencies; there is no hidden state. The test creates the object with a fake collaborator and the object never knows the difference.

```
// Before: the unit decides what logger to use
class OrderProcessor {
  constructor() {
    this.logger = new ProductionLogger();  // welded in
  }
}

// After: the caller decides
class OrderProcessor {
  constructor(logger) {
    this.logger = logger;
  }
}
```

**Parameter injection** (sometimes called method injection) passes the dependency to the specific function that needs it rather than to the constructor. This is appropriate for dependencies that vary call-by-call rather than object-by-object — a timestamp that should reflect when the call was made, a request-scoped tracing context, a source of randomness for a single operation. It is lighter-weight than constructor injection and requires no change to the constructor; you just add a parameter.

```
// Before
function generateOrderId() {
  return `ORD-${Date.now()}-${Math.random()}`;
}

// After
function generateOrderId(now, random) {
  return `ORD-${now}-${random}`;
}
```

**Factory function injection** sits between the two. Instead of passing an instance, you pass a factory — a function that creates the instance — and the unit calls the factory when it is ready. This is useful when the unit needs to create several short-lived instances of a collaborator over its lifetime, but you still want to control what gets created. The factory is the seam; the test passes a factory that returns a fake.

None of these forms requires a framework. A framework automates the wiring — it figures out what to pass where — but the design pattern works without it. The pattern is just "receive, don't construct."

### The usual obstacles and their standard moves

Most test pain falls into a small number of recurring patterns. Once you can name the obstacle, the cure is almost mechanical.

**`new` on a concrete dependency inside a constructor or function body.** The unit hard-codes a specific class. The fix is to move the construction outside the unit and pass the resulting instance in. If you cannot change the calling code easily, a factory parameter or a provider function is a middle ground.

**Reading the wall clock directly.** `Date.now()`, `new Date()`, `datetime.now()`, `time.time()` — all of these grab the ambient system clock. Tests that depend on real time are nondeterministic: they pass at 3 AM and may fail on leap years, they are sensitive to machine slowness, and they cannot simulate "what happens at midnight" or "what happens after a thirty-day window has passed." The fix is to introduce a clock seam — a `now` parameter, a `getClock()` collaborator, a `Clock` interface with a single `now()` method. In the test, you pass a function that returns a fixed timestamp. In production, you pass the real clock. The unit is oblivious to the difference.

**Calling a random number generator directly.** Like the clock, `Math.random()` and its equivalents make tests nondeterministic. You cannot reproduce a failure. You cannot verify that the unit behaves correctly for a specific sequence of values. The fix is the same: inject a source of randomness. In tests, you inject a seeded or pre-scripted source. In production, you inject the real one.

**Accessing a global or singleton directly.** Singletons are test-hostile because there is one of them and you cannot replace it. If your unit reaches into a global `config` object, a global event bus, or a global registry, every test shares that state. The fix is to pass the thing you need rather than reaching for it by name. If the singleton is truly global (a logging framework, say) and you cannot inject it, at minimum introduce a thin wrapper that you can inject.

```javascript
// Before: reaches for the global config directly — a hidden dependency
function shippingCost(order) {
  return order.weight * globalConfig.ratePerKg;
}

// After: the rate arrives as a parameter — the test controls it
function shippingCost(order, ratePerKg) {
  return order.weight * ratePerKg;
}
```

**Direct network or filesystem access.** A function that opens a file or makes an HTTP call cannot be driven in isolation; it requires the file to exist and the network to be up. The fix is to introduce a boundary — an interface, an abstract client, a simple function parameter — and in tests pass something that returns canned data without touching the real resource. This is covered in more depth at rung 7 (test doubles), but the seam — the boundary — is what makes it possible at all.

**Static method calls on a concrete class.** Static methods in many languages cannot be overridden or intercepted. If your unit calls `EmailService.send(...)` as a static method, there is no hook for a test to intercept it. The fix is either to make the service injectable as an instance, or to wrap the static call in a thin injectable collaborator.

### Design the boundary first

The single biggest shift in perspective that this rung asks for is this: decide on the seams **before** you write the logic, not after you discover the test pain.

When you are writing test-first (as rung 2 established), this happens almost automatically. You sit down to write a test for a function that needs to know the current time. You immediately notice: how will I control the time in this test? That question forces you to design a `now` parameter before the function exists. The function is born with a seam.

When you write implementation-first, the seam is never designed in; it must be cut in later. That is more work and more risk. The refactoring to introduce a seam in existing code is generally safe but always more expensive than building with the seam from the start.

The discipline is: at the moment you decide a unit will need a collaborator — a database, a clock, a random source, an HTTP client — stop and decide how that collaborator will arrive. Not where it will come from in production; that is a configuration detail. Just: will it be a constructor argument? A parameter? A factory? Make that decision explicit before you write the unit's logic. The test will then confirm your decision by actually exercising the seam.

---

## The workflow (copy this)

Follow these five steps whenever test pain shows up — or, better, whenever you are about to write a unit that will touch the world.

**Step 1 — Feel the test pain.**
Write the test first, or attempt to. If you find yourself reaching for the real clock, the real database, or the real random generator to set up your test, pause. If setup requires more than a handful of lines before you can call the thing under test, pause. Name the friction aloud or in a comment: "I can't write this test because the unit reads `Date.now()` directly."

**Step 2 — Name the obstacle.**
Classify it precisely. Is it:
- a dependency constructed with `new` inside the unit?
- the wall clock or current timestamp?
- a random number generator?
- a global or singleton?
- a direct file or network call?
- a static method on a concrete class?

Naming it exactly tells you which standard move to apply.

**Step 3 — Apply the matching seam.**
- `new` in constructor → move construction out; inject the instance.
- Wall clock → inject a `now` function or a `Clock` object.
- Random generator → inject a `random` function or a seeded source.
- Global state → pass the state in; don't reach for it by name.
- File/network → introduce an interface/abstract client; inject it.
- Static method → wrap in a thin injectable instance.

Do only this. Do not refactor anything else yet. You want a minimal structural change that opens the access panel.

**Step 4 — Inject a controllable substitute in the test.**
The test now controls the seam. Pass a fake clock that returns a fixed timestamp. Pass a fake random source that returns a preset sequence. Pass an in-memory implementation of the database interface. The substitute should be the simplest thing that satisfies the contract the unit expects — often just a function, a plain object, or a minimal struct.

**Step 5 — Write the test that was impossible before.**
Assert on the behavior that was previously obscured by the real dependency. Verify that "when the clock says Tuesday, the unit refuses orders placed after 5 PM." Verify that "given this specific sequence of random values, the shuffle produces this specific permutation." The test is now deterministic and expressive. It will never fail due to timing, machine speed, or external state.

---

## Produce the artifact

The handle for this lesson is a before/after transformation: a unit with an obstacle, the seam introduced, and the now-trivial test. Here is a template for the three-panel artifact.

```
// ── BEFORE: obstacle ──────────────────────────────────────────────

// The unit reads the wall clock directly.
// Impossible to test "what happens on a weekend" without waiting for Saturday.

class PromotionEngine {
  isEligibleForWeekendDeal(user) {
    const day = new Date().getDay();          // 0 = Sunday, 6 = Saturday
    const isWeekend = day === 0 || day === 6;
    return isWeekend && user.accountAgeDays > 30;
  }
}

// To test the weekend path, you must run this on a weekend.
// To test the weekday path, you must run it on a weekday.
// Both paths cannot be covered in a single deterministic test run.


// ── SEAM INTRODUCED: inject a clock ───────────────────────────────

class PromotionEngine {
  constructor(clock) {
    // clock is any object (or function) with a .now() method.
    // Production: pass { now: () => new Date() }
    // Test: pass { now: () => new Date('2024-01-06') }  // a Saturday
    this.clock = clock;
  }

  isEligibleForWeekendDeal(user) {
    const day = this.clock.now().getDay();
    const isWeekend = day === 0 || day === 6;
    return isWeekend && user.accountAgeDays > 30;
  }
}


// ── THE NOW-TRIVIAL TEST ───────────────────────────────────────────

describe('PromotionEngine.isEligibleForWeekendDeal', () => {

  function makeClock(isoString) {
    return { now: () => new Date(isoString) };
  }

  const longStandingUser   = { accountAgeDays: 60 };
  const newUser            = { accountAgeDays: 10 };

  it('returns true for a long-standing user on a Saturday', () => {
    const engine = new PromotionEngine(makeClock('2024-01-06T12:00:00Z'));
    expect(engine.isEligibleForWeekendDeal(longStandingUser)).toBe(true);
  });

  it('returns false on a weekday even for a long-standing user', () => {
    const engine = new PromotionEngine(makeClock('2024-01-08T12:00:00Z')); // Monday
    expect(engine.isEligibleForWeekendDeal(longStandingUser)).toBe(false);
  });

  it('returns false for a new user even on a weekend', () => {
    const engine = new PromotionEngine(makeClock('2024-01-06T12:00:00Z'));
    expect(engine.isEligibleForWeekendDeal(newUser)).toBe(false);
  });
});

// Three distinct behavioral claims. All deterministic. None requires a specific day.
// The seam — the clock constructor argument — made all three possible.
```

Notice what changed structurally: exactly one line in the constructor (`this.clock = clock`) and one line in the method (replacing `new Date()` with `this.clock.now()`). The logic itself is untouched. The access panel costs almost nothing to install, and it makes the entire interior reachable.

---

## Pitfalls

**Pitfall 1: Blaming the test instead of the coupling.**
The tell: you write "this code isn't really unit-testable" in a comment, or you reach for an integration test because the unit test "would be too complicated." You have accepted the coupling as a fixed constraint and adapted the test to it.
Fix: reverse the frame. The test is not the problem. Ask "what would I have to change about the unit to make this test trivial?" That question almost always has a short answer.

**Pitfall 2: Injecting everything indiscriminately.**
The tell: your constructor takes eight parameters, most of which never vary between tests or between production configurations. You have a `Clock`, a `UuidGenerator`, a `Logger`, a `MetricsReporter`, a `FeatureFlagClient`, a `ConfigReader`, and a `RetryPolicy` — for a function that validates an email address.
Fix: only introduce a seam where you actually need to control behavior from the outside. A logger that just writes to stdout rarely needs to be injectable in unit tests. A clock that the logic branches on always does. Ask: "Do I ever need to control this from the outside?" If the answer is no, `new` it internally. Reserve injection for things that genuinely vary.

**Pitfall 3: Newing dependencies deep inside methods, not just constructors.**
The tell: the constructor looks fine — it accepts its collaborators — but inside a method body there is a `new DatabaseConnection()` or a `new ApiClient()`. The constructor is clean but the interior is still welded.
Fix: trace every `new` inside the class. Any `new` that creates a collaborator with side-effects or nondeterminism is a seam waiting to be cut. Either inject the instance or inject a factory.

**Pitfall 4: Reading time or randomness directly, anywhere in the call chain.**
The tell: your injected collaborators are clean, but somewhere five calls deep a utility function calls `Date.now()` directly. The test for the top-level unit is nondeterministic in ways you cannot see.
Fix: the clock and the random source should propagate through the dependency chain just like any other collaborator. If you have injected a `clock` at the boundary, make sure it flows down to wherever time is actually consumed, rather than having inner functions reach past it.

**Pitfall 5: Using a service locator instead of explicit injection.**
The tell: instead of accepting a collaborator as a parameter, the unit calls a global registry: `ServiceLocator.get('clock')` or `Container.resolve('IEmailSender')`. The dependencies are still hidden; they are just hidden inside a different global. The test must configure the registry before running, and other tests can corrupt it.
Fix: explicit injection over implicit resolution. Make dependencies visible at the unit's interface. If you are using a DI framework, configure it to wire the graph at the composition root (main, app startup) and let units receive plain constructor arguments. The framework does the wiring; the unit does not know the framework exists.

**Pitfall 6: Testing through a giant integrated setup because the seam was never cut.**
The tell: you have a test that takes several hundred milliseconds to run, spins up a real database and a real HTTP server, seeds data, makes requests, and checks responses — for a behavior that is really just a date comparison in a domain object.
Fix: cut the seam, test the logic in isolation, and push the integration test down to cover only the integration risk (that the wiring between components is correct), not the logic. The integration test should be thin; the unit test should be where the behavioral claims live.

---

## Terms used

- **Seam** — a place in a codebase where behavior can be changed without editing the code at that place; a structural slot for substituting a different implementation from the outside.

- **Coupling** — the degree to which a unit reaches out and grabs the things it needs rather than receiving them; high coupling means the unit cannot be moved or tested without dragging its dependencies with it.

- **Dependency injection** — the practice of passing a unit its collaborators rather than having the unit construct or locate them; the unit declares what it needs, and the caller decides what to provide.

- **Constructor injection** — a form of dependency injection where collaborators are passed as arguments to the class constructor and stored for the lifetime of the object.

- **Parameter injection** — a form of dependency injection where a collaborator is passed as an argument to the specific method that needs it, rather than to the constructor; appropriate for dependencies that vary call-by-call.

- **Collaborator** — any object or function that a unit depends on to do its work; the things you would need to substitute in a test to isolate the unit's behavior.

- **Clock injection** — the practice of passing a clock (or a `now()` function) as a dependency so that tests can freeze or control time rather than relying on the real system clock.

- **Deterministic time** — time values that are fixed and known at test design time rather than read from the running system; produced by injecting a clock that always returns a preset value.

- **Seeded randomness** — random number generation initialized with a fixed seed so that the sequence of values it produces is reproducible across test runs; used to make tests involving randomness deterministic.

- **Nondeterminism** — behavior that produces different results across runs for reasons outside the test's control: real clocks, real random numbers, thread scheduling, network timing; the enemy of a reliable test suite.

- **Global state** — state that is accessible from anywhere in the program by name without being passed explicitly; tests that share global state can interfere with each other in ways that are hard to diagnose.

- **Singleton** — an object of which only one instance exists globally; like global state, singletons resist replacement in tests and allow test-to-test interference.

- **Boundary** — a defined edge between two units or layers where the interface is explicitly declared and dependencies flow across it in one direction; the place where a seam is cut and injection happens.

- **Port** — a named slot at a unit's boundary that accepts a specific type of collaborator; the term is common in hexagonal architecture (ports and adapters) and makes the seam explicit by giving it a name and a shape.

- **Service locator** — a global registry from which units fetch their dependencies by name; an antipattern from a testability perspective because it hides dependencies and requires global mutation to configure in tests.

---

## Going deeper

**Read:**
The foundational text for this rung is Michael Feathers, *Working Effectively with Legacy Code* — particularly the chapters on seam types and dependency-breaking techniques. Even if you are working on greenfield code, the vocabulary of seams, sensing variables, and enabling points is essential. For the dependency injection pattern specifically, the relevant chapters of *Growing Object-Oriented Software, Guided by Tests* (Freeman and Pryce) cover how to introduce boundaries as you build, not after.

**Practice:**
Take one unit in your current codebase that reads the wall clock or calls a random generator directly. Apply the clock injection move: extract the time-reading to a `now` parameter or a `Clock` collaborator, then write three tests that were previously impossible — one for each interesting time-boundary in the logic. You should find that this takes less than thirty minutes including the test-writing, and that the tests reveal at least one case the original code did not handle correctly.

A second practice: find a class that instantiates a collaborator with side effects inside its constructor or a method body. Apply constructor injection. Wire the production graph by hand in a `main` or factory function. Run the existing tests. The suite should be green with no behavior changes; you have only opened the access panel.

**Bridge to rung 7:**
You have now learned to introduce a seam and inject a controllable substitute. The substitute in this lesson was almost trivially simple — a frozen clock, a preset random function. At rung 7, the substitutes get more sophisticated. You will name the full family of test doubles: dummies, stubs, fakes, spies, and mocks. You will see that each type makes different claims about what it controls and what it verifies. And you will encounter the deep disagreement between the London (mockist) school and the Detroit (classicist) school about whether collaborators should be replaced at all, or whether real objects should be preferred wherever possible. The seam you cut at rung 6 is the prerequisite for that conversation: you cannot choose between a mock and a fake if there is no seam to plug either one into.
