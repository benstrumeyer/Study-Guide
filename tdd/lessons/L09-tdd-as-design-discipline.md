# Lesson 9 — TDD as a Design Discipline

> **The test is not the end product; it is the first design decision.** TDD at expert level means using the test to grow a design, managing the resulting suite as a codebase in its own right, and knowing when to prune what you built.

**Tier:** Expert  ·  **Lesson handle:** One feature sketched both outside-in (mock-driven, top-down) and inside-out (compose-up), plus one over-specified or brittle test in an existing suite identified and rewritten to assert behavior at a stabler boundary.

---

## Intuition

Imagine you are building a house. There are two ways to approach it.

The first way: you draw the floor plan first. You mark where the living room goes, where the kitchen goes, where the bedrooms sit. Before a single brick is laid, you know the shape of every room and how they connect. Then you start framing. Each room gets framed out as a stub — four walls, a door opening, rough plumbing blocked in — and you furnish it later. You discover the architecture of the house by working top-down from the experience you want the occupant to have.

The second way: you do not start with the floor plan. You start with the materials. You hand-form each brick, test its tensile strength, stack beams you have measured and cut yourself. You build the kitchen independently, the bathroom independently, each room a well-crafted unit. When every piece is solid, you assemble them into the whole. You discover the house by composing upward from things you trust completely.

Both approaches produce the same house. They are not different philosophies about what a house should be. They are different *orders of discovery* — and each order surfaces different information, catches different mistakes early, and leaves different blind spots.

Outside-in development (sometimes called London-style TDD) is the floor-plan method. You write an acceptance test or an entry-point test first, mock the collaborators you wish you had, and let each mock define the next interface to build. You work downward through the layers of the system, letting the tests pull the architecture into being.

Inside-out development (sometimes called classicist or Detroit-style TDD) is the brickmaking method. You grow a vocabulary of small, fully-tested primitives and compose them upward into the feature. You trust each layer because you built it from the ground up, test-first.

At rung 9, your job is not to pick one method and commit to it forever. Your job is to hold both, understand what each one is good at discovering, and be able to switch deliberately when the problem calls for it. You are also responsible for a second thing that the earlier rungs did not demand: managing the suite you have built as an *asset with maintenance cost*, not as a pile that only ever grows.

---

## What's actually happening

### TDD shapes design through order of discovery

When you write a test before the code, you are forced to take on one mental stance you never have to take if you write code first: you must pretend to be the caller. You must write `result = compute_tax(order)` without knowing what `compute_tax` does or how it is built. That act — imagining the API from the outside — exerts a steady pressure on your design toward interfaces that make sense to callers, not toward structures that are convenient for implementers.

But there is a second, subtler pressure: the *direction* in which you let tests pull code into being shapes the decomposition of the whole feature. This is what separates the expert from the advanced practitioner. Rungs 7 and 8 taught you the names of the doubles and the fit of TDD across problem types. Rung 9 teaches you to consciously choose the direction of pull as a design instrument.

### Outside-in (London-style)

You start at the top. Write an acceptance test — a test that exercises the whole feature from its public entry point, asserting the outcome the user cares about. The test fails, obviously, because nothing exists. Now you ask: what collaborators would I need to make this pass? Name them. Mock them. Let each mock define an interface. Drive that interface down one level. Repeat.

The characteristic shape of outside-in work is a sequence like this: write the controller test, mock the service it needs; write the service test, mock the repository it needs; write the repository test, hit the real database or mock the driver. Each layer's tests define what the layer below must look like. The interfaces emerge from the outside, shaped by what callers need, not by what is convenient to implement.

What outside-in reveals early: the API shape at each layer, the collaboration topology of the feature, and any place where the design is awkward to call. If you find yourself writing a complicated mock setup, that is a signal — the interface is hard to use, or the collaborator has too many responsibilities. You get that feedback before you have written any real implementation.

```mermaid
sequenceDiagram
    participant AcceptanceTest
    participant Controller
    participant Service as ServiceMock
    participant Repository as RepositoryMock

    AcceptanceTest->>Controller: handle(request)
    Controller->>Service: mocked collaborator, defines next interface
    Service->>Repository: mocked collaborator, defines interface below that
    Repository-->>Service: canned result
    Service-->>Controller: canned result
    Controller-->>AcceptanceTest: response
```
*Outside-in works downward — each mock names the interface the next layer must build.*

The risk of outside-in: because you are mocking aggressively, you can end up with a test suite that describes a collaboration structure that does not match how the real objects behave. Mocks are contracts you invent; if the mocked behavior diverges from the real behavior, your tests pass while the system fails. This is the over-mocking disease covered in rung 7. The antidote is contract tests — tests that verify the real implementations honor the interfaces the mocks described — and integration tests that exercise real wiring. Outside-in does not exempt you from those; it makes them more important.

### Inside-out (classicist)

You start at the bottom. Find the smallest useful domain concept in the feature. Build it fully — test it, make it pass, refactor. Then find the next concept. Build it. Find where they compose. Build that composition. Work upward until the feature is complete.

The characteristic shape of inside-out work is the discovery of a domain vocabulary. You find yourself writing `Money`, `Discount`, `OrderLine`, `TaxRule` — small, fully-tested value objects and small services — and the composition of those things into a `PriceCalculator` feels natural because each piece is already solid.

What inside-out reveals early: the domain primitives the feature actually needs, the natural seams in the domain model, and any place where a concept is overloaded. Because you are testing each primitive in isolation with real objects (not mocks), you get high confidence that the pieces work. Refactoring a well-tested primitive is easy.

The risk of inside-out: you might build primitives the top doesn't end up needing. When you compose upward, you may discover that the feature's actual entry point needs a collaboration shape you did not anticipate, and some of what you built is either wrong or redundant. Inside-out can produce beautiful, tested code that solves the wrong decomposition. The antidote is keeping a loose sketch of the feature's acceptance shape in mind while building bottom-up, so you are not flying completely blind.

### Running both on the same problem

This is the expert exercise. Take one feature. Sketch how you would decompose it outside-in: what is the entry-point test, what collaborators would you mock, what is the chain of interfaces from top to bottom? Write it out as a mock chain. Then sketch how you would decompose it inside-out: what are the domain primitives, how do they compose, what is the path from primitive to feature? Write it out as a composition path.

Compare the two sketches. They will not be identical. Outside-in will usually produce more interfaces, a clearer collaboration topology, and better names for the boundaries between layers. Inside-out will usually produce more reusable primitives, a richer domain vocabulary, and higher confidence in the individual pieces.

Neither sketch is "right." The point of the exercise is that you are now reasoning about your design from two angles simultaneously. Real expert work often does both: you do a lightweight outside-in sketch to understand the collaboration shape, then build inside-out with that shape as a guide, then write a thin acceptance test at the top to confirm the whole thing wires together.

### The suite as a managed asset

Everything up to rung 8 has been about building the suite. Rung 9 adds a second mandate: *managing* it. Tests have maintenance cost. Every test you write is a commitment — it must be kept green as the code evolves. If the test is testing the right thing at the right boundary, that cost is low and the value is high. If the test is testing the wrong thing at a too-fine boundary, the cost is high and the value is low or negative.

Three pathologies define a suite that has grown past its useful size:

**Over-specified tests** pin mechanism rather than behavior. An over-specified test does not merely assert that the feature works; it asserts the exact sequence of method calls, the precise data structure of an intermediate result, or the exact log message emitted along the way. When you refactor — change the structure without changing the behavior — these tests break. Breaking tests during a refactor is not a signal that you broke the behavior; it is a signal that your tests were specifying more than they should. The result is that developers dread refactoring, because refactoring means rewriting tests. When the cost of refactoring is high enough, people stop refactoring. The design decays.

**Brittle mock-heavy tests** are a close relative of over-specification but specific to mock usage. A brittle test sets up a mock that expects `calculateDiscount` to be called exactly once with exactly these arguments in exactly this order. The real behavior — the discount is correctly applied to the order total — never changes. The implementation rearranges two private calls. The test breaks. You now have a test that punishes you for the kind of internal reorganization that improves the code, while doing nothing to catch bugs that actually matter.

**Coverage-as-goal** is the metrics trap. Coverage is a useful diagnostic: if coverage drops sharply in a module that handles complex business rules, that is a signal to investigate. But when coverage becomes a target — when someone on the team says "we need to hit 90%" — it starts measuring itself rather than measuring confidence. Developers write tests that execute lines without asserting anything meaningful. Tests get written for trivially simple code (getters, one-line utilities) while genuinely complex paths go under-tested because they are hard to reach. This is Goodhart's law operating in a test suite: when a measure becomes a target, it ceases to be a good measure.

### Step size and boundary diagnosis

When you look at a colleague's TDD work that has produced a tangle — tests that are hard to understand, a suite that breaks constantly during refactors, a feature that took three times as long as it should — the cause is almost always one of two things.

The first is wrong step size. TDD's power comes from working in small, verifiable increments. Steps that are too big produce a situation where you are holding too much in your head at once, you cannot triangulate from concrete examples to general logic, and when something breaks you are not sure which assumption was wrong. Steps that are too small produce ceremony — you are writing tests for code that is so trivially simple that the test adds no information, you are breaking features into so many micro-units that understanding the whole requires reading dozens of files, and the overhead of the test-writing process swamps the thinking-about-design process.

The expert can look at a messy TDD session and say: "You were working at the wrong grain size here." The fix is not to write more tests. The fix is to find the natural grain of the feature — the size of the steps at which you learn something useful — and work at that grain.

The second is the wrong boundary. Every test lives at a boundary: a point in the system where you freeze the outside and examine what the inside does. The right boundary is one that *matches where the code actually changes*. If the code changes at the level of the public API of a module, your tests should assert on that public API. If you are instead testing a private method two levels inside the module, your tests are at the wrong boundary. Every time someone refactors the internals — even correctly, even improving the code — your tests break. The tests are not wrong about the behavior; they are wrong about where to observe it.

### Pruning and ratios

A healthy suite has a low ratio of test-churn to behavior-change. If a behavior change of ten lines causes fifty lines of test changes, the suite is over-specified. If a behavior change of fifty lines causes no test changes, you either have a coverage gap or the feature was truly internal refactoring — but you should know which one it is.

Watch the ratio. When test-churn is high relative to behavior-change, the fix is almost never to write more tests. It is to audit the tests that are breaking, identify whether they are testing mechanism or behavior, and rewrite them at a stabler boundary — one that expresses what the code *does* from the perspective of a caller, not *how it does it* internally.

Deleting tests is healthy. Developers who have internalized "more tests = more confidence" find this uncomfortable. But a test that breaks on every refactor is not providing confidence; it is providing friction. A test that duplicates three other tests is not providing additional protection; it is providing three ways for the same false alarm to fire. Delete redundant tests. Rewrite brittle tests. The suite should be smaller and more trustworthy every quarter, not just larger.

---

## The workflow (copy this)

1. **Choose a feature.** Pick something with at least two or three collaborating parts — not so simple that decomposition is trivial, not so large that a sketch takes all day.

2. **Sketch the outside-in decomposition.** Write out the entry-point test in prose or pseudocode. Name the collaborators you would mock. Draw the chain: entry → mock A → mock B → real leaf. Note what interfaces you are inventing and what the mocks are asserting. Do not write code yet; just map the shape.

3. **Sketch the inside-out decomposition.** Identify the domain primitives the feature needs. Name them. List how they compose into the feature. Draw the path: primitive₁ + primitive₂ → composition → feature. Note which parts you would build first and which depend on which.

4. **Compare what each sketch revealed.** Does outside-in name interfaces that inside-out never surfaced? Does inside-out identify domain concepts that outside-in collapsed into a single mock? Write two or three sentences on what each approach emphasized.

5. **Find a brittle or over-specified test in an existing suite.** Look for tests that have broken during recent refactors without any behavior changing. Look for tests with long mock setup chains. Look for tests whose names describe implementation steps rather than outcomes. Pick one.

6. **Identify the stabler boundary.** Ask: what does this code *do* from the perspective of a caller? Where should I observe the behavior so that the observation survives internal reorganization?

7. **Rewrite the test at the stabler boundary.** Assert on state or outcome, not on interaction sequence. Remove mock expectations that pin mechanism. The rewritten test should pass before and after a typical internal refactor.

8. **Note the ratio.** How many lines did the rewrite remove? How much more (or less) does the new test tell you about the behavior?

---

## Produce the artifact

A fenced dual decomposition sketch, followed by a before/after of one brittle test rewritten to behavior.

```
## Dual Decomposition: [Feature Name]

### Outside-in sketch
Entry-point test: [Describe what the acceptance/entry test asserts]

Mock chain:
  [EntryPoint]
    -> mock [CollaboratorA] (returns [what])
         -> mock [CollaboratorB] (returns [what])
              -> [LeafObject / real DB / real calculation]

What this surfaced:
- [Interface or collaboration shape you discovered]
- [Any awkward call site that signaled a design problem]
- [Risk area: which mocks are most likely to diverge from reality]

### Inside-out sketch
Domain primitives:
  - [Primitive1]: [what it represents, what tests cover it]
  - [Primitive2]: [what it represents, what tests cover it]

Composition path:
  [Primitive1] + [Primitive2] -> [Composition] -> [Feature]

What this surfaced:
- [Domain concept the outside-in sketch collapsed or elided]
- [Reusable piece that emerged naturally]
- [Risk area: any primitive that might not match what the top actually needs]

### What each approach emphasized
Outside-in: [1-2 sentences]
Inside-out: [1-2 sentences]

---

## Brittle Test: Before / After

### Before (brittle — pins mechanism)
test("[implementation step description]", () => {
  const discountService = mock(DiscountService);
  when(discountService.calculateDiscount(order)).thenReturn(10);
  const taxService = mock(TaxService);
  when(taxService.computeTax(order, 10)).thenReturn(5);

  const result = priceCalculator.total(order);

  verify(discountService.calculateDiscount(order)).calledOnce();
  verify(taxService.computeTax(order, 10)).calledOnce();
  expect(result).toBe(95);
});

Why it is brittle:
- Pins the call order between discount and tax services
- Pins the exact argument passed to computeTax (the intermediate discount value)
- Breaks on any internal reorganization that does not change the final total

### After (stable — asserts behavior)
test("applies discount and tax to produce the correct total", () => {
  // Use real lightweight collaborators or fakes with known behavior
  const calculator = new PriceCalculator(
    new FixedDiscountService(10),
    new FixedTaxService(5)
  );

  expect(calculator.total(order)).toBe(95);
});

Why it is stable:
- Asserts the outcome a caller cares about (the correct total)
- Does not pin how discount and tax interact internally
- Survives any internal reorganization that preserves the total
- Uses simple in-memory fakes instead of strict mocks

Ratio: [N lines removed, M lines added, test still covers the same behavior]
```

---

## Pitfalls

**Pitfall 1: Outside-in collapses into all-mocks**
The tell: the suite has no tests that exercise two real objects together. Every test mocks every collaborator. You have described a collaboration topology with high fidelity, but you have no evidence that any of the real pieces honor the contracts the mocks describe.
Fix: add contract tests for the real implementations of your mocked interfaces, and at least one integration test per significant wiring point. Outside-in is a design driver, not a license to skip integration.

**Pitfall 2: Inside-out builds unused primitives**
The tell: after completing the feature, you discover that two or three of the primitives you carefully built and tested are not called by the top-level composition. The feature took a different shape than you anticipated from the bottom.
Fix: keep a lightweight sketch of the acceptance shape before going inside-out. You do not need a full outside-in plan; you need enough of a map to know what the top actually needs, so you are not building in a vacuum.

**Pitfall 3: Chasing a coverage number**
The tell: the team celebrates hitting 85% coverage while important business logic paths remain untested, because the coverage was achieved by testing getters, constructors, and one-line utilities. Alternatively, tests are written that execute lines without asserting anything meaningful.
Fix: treat coverage as a diagnostic, not a target. Ask: "What are the highest-risk, highest-complexity paths in this module?" Test those deliberately. Let coverage be a side effect of thoughtful testing, not a goal that shapes which tests you write.

**Pitfall 4: Never deleting tests**
The tell: the suite has tests that were written for an early design, tests that duplicate each other, and tests that break during every refactor. Nobody deletes them because "more tests = safer."
Fix: treat the suite as a codebase. Dead code gets deleted. Redundant tests get consolidated. Tests at the wrong boundary get rewritten. The suite should earn its maintenance cost. A test that reliably produces false alarms during correct refactoring is a liability.

**Pitfall 5: Testing at a boundary finer than the code's true change-unit**
The tell: private methods are tested directly, or tests import internal modules that are never exposed to callers. Every internal reorganization breaks multiple tests, even when behavior is unchanged.
Fix: identify the natural change-unit — the granularity at which your module's public contract is expressed — and test at that level. Private methods and internal structures are implementation details. Test the observable behavior at the public seam.

**Pitfall 6: Treating the suite as append-only**
The tell: the suite has never shrunk. It grows with every sprint. Nobody asks whether an existing test still earns its place, whether two tests are testing the same thing, or whether a test written for a now-deleted feature is still in the suite.
Fix: schedule deliberate suite audits. When a test breaks during a refactor, ask not just "how do I fix this test" but "should this test exist at this level of specificity at all?" Budget time for test deletion alongside test writing.

**Pitfall 7: Mistaking many tests for good tests**
The tell: a PR adds a feature with forty new tests. Ten of them are substantive; thirty are variations that add no new failure modes and do not test any edge case not already covered.
Fix: ask of every test: "Does this test catch a bug that none of the other tests catch?" If no, it is decorative. Decorative tests have a maintenance cost with no corresponding confidence benefit.

---

## Terms used

- **Outside-in development**: A TDD approach where you start at the entry point or acceptance test, mock the collaborators you wish you had, and let each mock define the next interface to build, working downward through the system.

- **Inside-out development**: A TDD approach where you build and test domain primitives first, then compose them upward into the complete feature.

- **Top-down decomposition**: Breaking a feature apart by starting from the user-facing entry point and discovering what collaborators are needed at each successive layer.

- **Bottom-up decomposition**: Building a feature by assembling small, independently-tested pieces into progressively larger compositions.

- **Acceptance test**: A test that exercises a feature from its public entry point and asserts the outcome a user or caller cares about, without specifying how the internals are organized.

- **Over-specified test**: A test that asserts on mechanism (the exact sequence of calls, the exact intermediate data structures) rather than on behavior (the observable outcome), causing it to break during correct refactors.

- **Brittle test**: A test that breaks due to changes that do not alter the behavior it is supposed to protect — typically caused by tight coupling to implementation details via mocks or direct access to internals.

- **Test churn**: The number of test changes required by a behavior change or refactor. High test churn relative to behavior change is a signal of over-specification.

- **Coverage**: A metric measuring what percentage of the codebase's lines, branches, or paths are executed by the test suite. Useful as a diagnostic for gaps; dangerous as a target.

- **Goodhart's law**: The principle that when a measure becomes a target, it ceases to be a good measure. Applied to testing: coverage chased as a goal tends to be achieved in ways that do not actually improve confidence.

- **Step size**: The grain of the increments in which you work during TDD. Steps too large lose the triangulation benefit; steps too small produce ceremony without insight.

- **Stable boundary**: The point in the system at which you observe behavior such that the observation survives internal reorganization — typically the public API of a module or component.

- **Suite as asset**: The framing that the test suite is a codebase with maintenance cost, not a one-way accumulation. It should be pruned, audited, and improved, not only grown.

- **Contract test**: A test that verifies a real implementation honors the interface that a mock was invented to represent, used to close the gap between mock-described contracts and real behavior.

- **Classicist (Detroit/Chicago) school**: The TDD style that prefers real objects over mocks wherever possible, testing the behavior of integrated units rather than isolated collaborations.

- **Mockist (London) school**: The TDD style that mocks all collaborators and tests each unit in strict isolation, using mocks to define and verify collaboration contracts.

---

## Going deeper

**Read:** The distinction between outside-in and inside-out TDD is discussed most clearly in the literature around the London vs. Detroit split. Steve Freeman and Nat Pryce's *Growing Object-Oriented Software, Guided by Tests* is the canonical outside-in text — its core argument is that TDD is fundamentally about design, and that the outside-in direction is the right way to grow an object-oriented system from needs to implementation. Kent Beck's *Test-Driven Development: By Example* takes the classicist view and is worth reading as a complement.

**Practice:** Take a feature from your current codebase — one that already has tests. Sketch both decompositions without changing any code. Then audit the existing test suite for the feature: find one test that is brittle or over-specified. Rewrite it at the stabler boundary. Measure how many lines changed and whether the rewrite caught anything the original test was catching. If it caught nothing the original was catching, you have found a test that was adding maintenance cost without adding protection.

**Practice:** Run a London-vs-Detroit decomposition with a colleague on the same problem. Each person sketches their chosen approach, then you compare. The point is not to determine which is better for that problem; it is to develop the habit of reasoning about decomposition direction as a first-class design choice.

**Bridge to rung 10:** Everything in this lesson is about applying these judgments to one feature at a time, in your own work. Rung 10 is about making these judgments at scale — across a whole team, across a whole codebase, across different levels of the testing pyramid simultaneously. At rung 10, the question is not "how do I grow this feature with TDD?" It is "how do I set a testing strategy that a team of developers can follow consistently, that holds up under the full range of feature types the product has, that balances confidence against maintenance cost across thousands of tests, and that stays honest about what is known versus what is fashion?" The design discipline you built in rung 9 is the raw material. Rung 10 is the institutional question of how to transmit and defend it.
