# Rung 2 — Writing the Test First

> **Test-first is a design act**: typing the call you wish you could make, before writing the code that answers it, makes you the first user of an interface that does not exist yet.

**Tier:** Beginner  ·  **Lesson handle:** A test written first for an un-implemented behavior (referencing the not-yet-existing function), plus a short note on how writing the call shaped the signature, argument order, and return type you chose.

---

## Intuition

Imagine you are an architect who has been handed an empty lot and told to build a house. You could start by pouring a concrete foundation and seeing what wall lengths feel natural, then cut doorways wherever the walls leave a gap. That approach is not wrong exactly — but the door ends up wherever the concrete dried, not where people actually want to walk.

The other way is to stand on the lot and mime your daily life. You walk in from the street, arms full of groceries, and notice that you want a door here — wide enough for the bags, at the end of the short path from the parking strip, not on the awkward side where the neighbor's fence is. You sketch the doorway first. The door's position comes from how you wish the house would behave when you live in it, not from what is easiest to pour.

Writing a test before writing production code is exactly this. You stand in the position of the caller — someone who does not yet know how the code is built, who only knows what they want to do — and you write the line of code you wish you could run. You pick the function name that reads naturally. You choose the argument order that makes sense at the call site. You decide what the return value should look like by writing the assertion on it. Every decision happens in this moment of pretend usage, before any concrete has been poured.

The house analogy earns its keep because it captures the cost of doing it backward. If you implement first and write the test after, you are cutting doorways through walls that have already cured. You get a door, but it is in the wall's preferred location, not yours. Worse, the test written after an implementation almost always conforms to whatever the implementation did — it asserts what is true, not what you wanted to be true. The door fits the wall, not the occupant.

Writing the test first ensures the interface serves the caller. That is the entire point. Everything else in this lesson is elaboration on that one idea.

---

## What's actually happening

### The test as the first consumer

When you open a blank test file and type a function call, you are making a real design decision before anyone has stopped you. Consider:

```js
const result = formatCurrency(1999, 'USD');
expect(result).toBe('$19.99');
```

That one line commits you to several things simultaneously. The function is called `formatCurrency`, not `toCurrency`, `currencyFormat`, or `CurrencyFormatter.format`. The amount comes first, then the currency code — not the other way around. The function returns a string, not an object with a `display` field. The dollar sign is part of the string, not separate. Cents are implied by the integer input being in the smallest unit.

None of those decisions were written down anywhere. They emerged from the act of writing the call you wished you could make. This is what people mean when they say tests drive design: you are not just testing code, you are deciding what shape the code should have.

The test runner or compiler will then enumerate everything that is missing. It will tell you `formatCurrency is not defined`. That error is not a failure — it is the system answering your question: "what do I need to build next?" The failing test is a precise specification. It names the function, describes the input, and states the expected output. You now have a target.

### Design pressure

The moment writing the test feels hard, pay attention. Difficulty in the test almost always points at difficulty in the interface, and you are catching it at the cheapest possible moment — before any callers depend on it.

Here are common forms of design pressure:

**Too many arguments to set up.** If you write `new PaymentProcessor(db, logger, mailer, configService, retryPolicy, featureFlags)` to create the object under test, that constructor signature is demanding attention. In a test you feel this as annoyance: you have to build six things you do not care about before you can get to the one assertion you do care about. After the code ships, your callers feel this as friction every time they instantiate the class. The test felt it first.

**Hard-to-construct inputs.** If you need to build a deeply nested object graph just to pass an argument, ask whether the function should actually receive the whole graph, or just the slice it needs. A function that demands a full `User` object when it only reads `user.email` is advertising its real dependency poorly. The test's awkward setup reveals the mismatch.

**Unclear return shape.** When you sit down to write the assertion and you are not sure what to assert — does it return a string? an object? does it throw? — that uncertainty belongs to your future callers too. Writing the assertion forces you to commit, which forces the interface to be explicit about what it promises.

**An assertion that reads like an implementation.** If your first instinct is to write `expect(emailSender.smtpClient.lastPayload.to).toBe('user@example.com')`, you have skipped to mechanism. The test-first discipline asks: what does the caller care about? If the caller cares that an email was sent, say so at that level. The deeper path is a symptom of designing the internals before designing the contract. The test pulled you into the implementation before the contract was clear.

All of this is design feedback, arriving for free, before a single production line is committed.

### Keeping it small and honest

One test should pin one behavior. One assertion of record should be responsible for a red bar if things go wrong, so that when the bar is red, you know exactly what broke.

This is harder than it sounds because the tempting move is to write a thorough test covering everything you can think of. Resist. You are writing the first example of a behavior, not the complete specification of a function. The general law — the rule that covers all inputs — comes via triangulation (rung 3). Right now you are writing one concrete case.

Concrete means specific numbers, specific strings, specific objects. Not "a user with valid fields" but `{ name: 'Ada', age: 29 }`. Not "some amount" but `1999`. Specific inputs make the test readable as a story: "given this, expect that." They also make failures readable: "I gave it 1999 and expected '$19.99' but got '$19.990'." Abstract inputs make failures confusing.

One assertion of record means: if there are three things you want to verify, write three tests, not one test with three assertions. (Technically you may include setup assertions — checking a precondition is valid, for instance — but there is one behavioral claim per test.) When three assertions live in one test, and the first one fails, the test runner often stops there, and you do not know whether the second and third pass. When each behavior has its own test, a red bar names the behavior that broke.

### The two beginner failure shapes

There are two ways beginners avoid the discomfort of writing the test first:

**Blank-file paralysis.** You stare at the empty test file and cannot start because you do not know what the function should look like yet. You want to understand the full design before you commit anything. This feeling is real — test-first is uncomfortable because you are writing a call to code that does not exist, and that triggers a low-grade sense of wrongness. The fix is to notice that the discomfort is the point. You are deliberately making a commitment before you are ready, so that the commitment shapes what you build. Start with the name. `it('formats a dollar amount with two decimal places', ...)`. That sentence alone breaks the paralysis. Now write the ideal call. Now write the assertion. The test does not have to be perfect; it has to exist.

**Implement in head, then rubber-stamp.** You figure out the implementation first — mentally or actually — and then write a test that confirms what you already built. This produces a test that can only pass. It cannot fail because you wrote it to match the code, not to specify what the code should do. This is test-after wearing a test-first costume. The tell is that writing the test feels easy, almost mechanical. There is no discomfort, no design pressure, because all the decisions were already made. If writing the test feels like transcription, you have probably already implemented.

The genuine test-first path sits between these. Some uncertainty is present — you do not yet know how the code will work — but you have a clear behavioral claim. You name what you want, you write the call, you assert the outcome, and you let the runner tell you what is missing.

---

## The workflow (copy this)

Follow these steps in order, without skipping:

1. **Name the behavior in a sentence.** Write a plain-English description of what you want this code to do, in the form "it [verb] [what]." Example: "it formats a dollar amount with a currency symbol and two decimal places." This sentence becomes the test name. If you cannot write this sentence, you do not yet know what you are building — stop and think before continuing.

2. **Write the ideal call with ideal inputs.** Imagine you are a caller who knows nothing about how the code works. Write the line of code you wish you could run. Choose the function name that reads well. Choose argument order that makes sense left-to-right at the call site. Use concrete input values. Do not think about the implementation yet.

3. **Write the single assertion on the ideal result.** What does the caller need to be true after the call? Write one assertion, at the level of behavior, not mechanism. If you are unsure what to assert, ask: "what would I, as a caller, check in order to feel confident this did what I wanted?"

4. **Run it and let the runner enumerate what is missing.** The test will fail, probably with a reference error or import error. That error is informative: it names the first thing you need to build. Read it literally. Build only what the error asks for — do not build more.

5. **Record what the test-writing shaped.** Before you build anything, write two or three sentences (in a comment, a notebook, or a sticky note) about how writing the call influenced your choices. What name did you pick and why? What argument order felt right? What return shape did the assertion imply? This is the lesson's artifact: the test plus the note on how writing it shaped the interface.

---

## Produce the artifact

Copy this template and fill it in for the behavior you are working on. This is your wish-driven test.

```
// ── Wish-driven test template ──────────────────────────────────

// 1. Behavior sentence (becomes the test name)
//    "it [verb] [what under what condition]"
//
//    it('formats a dollar amount with a currency symbol and two decimal places', () => {
//
//      // 2. Ideal call — write the call you WISH you could make.
//      //    Pick the name, argument order, and input values that feel right to a caller.
//      const result = formatCurrency(1999, 'USD');
//
//      // 3. Single assertion of record — what must be true?
//      //    Assert on the outcome (behavior), not on internals.
//      expect(result).toBe('$19.99');
//
//    });

// ── Signature note (fill this in before writing the implementation) ──
//
// Function name chosen: formatCurrency
// Reason: reads naturally as a verb phrase; matches how a caller thinks about the action.
//
// Argument order: amount first, currency code second.
// Reason: the amount is the primary data; currency qualifies it.
//
// Return type implied by assertion: string
// Reason: '$19.99' is a display value; callers read it, they don't compute with it.
//
// What I almost got wrong:
//   - Nearly put the currency code first (alphabetical instinct); writing the call showed
//     that felt backward.
//   - Nearly returned an object { symbol, amount }; the assertion showed a flat string
//     is all this caller needs.
```

The signature note is not ceremonial. It records the design decisions the test made on your behalf. When a teammate asks "why does amount come before currency code?", you have an answer grounded in caller experience, not habit.

---

## Pitfalls

**Pitfall 1: Writing the implementation first, then a confirming test.**

The tell: writing the test feels easy and mechanical. The assertion matches the code line for line. No design decisions feel open.

Fix: If you notice this, throw the test away and start over from the behavior sentence. The test you write after an implementation is not useless — it provides regression coverage — but it has already lost the design feedback it could have given you. For this lesson, the goal is to experience writing the call before any implementation exists. If you have already implemented, fake it: delete or comment out the implementation, run the test to watch it fail, and feel the experience of the call existing without the code behind it.

---

**Pitfall 2: Over-specifying inputs you do not need.**

The tell: your test setup builds more input data than the assertion uses. You construct a full `Order` object with twelve fields when the function you are testing only reads `order.totalCents`.

Fix: Trim the input to the minimum that makes the test honest. Pass only what the function needs. This is not about laziness — it is about making the dependency explicit. A function that only needs `totalCents` should probably receive `totalCents`, not a full `Order`. The test-first moment is when you catch that. If you cannot trim the input without making the call look wrong, that is design feedback: the function's dependency is legitimately broad, and you should understand why.

---

**Pitfall 3: Asserting multiple behaviors in one test.**

The tell: your test has three or more `expect` calls, each checking a different aspect of the result, and they are not setup-guards — they are all behavioral claims.

Fix: Split the test. One behavioral claim per test. It is fine to have ten small tests covering ten aspects of the same function. Each test names one thing that can break, and when it breaks the name tells you exactly what failed. A multi-claim test is harder to name accurately ("it does X and Y and also Z when W"), harder to debug when red, and harder to maintain as the code evolves.

---

**Pitfall 4: Designing the whole class up front instead of letting the test pull one method into being.**

The tell: before writing the first test, you have sketched out a class with six methods, two helper functions, and a configuration object. You are now writing tests to cover the design you already decided on.

Fix: write one test for one behavior, then build the minimum to pass it, then write the next test. Let the tests pull the design out of you incrementally. You do not need to know the whole shape of the class before writing the first test. The class takes shape as the tests accumulate. This feels risky — what if you paint yourself into a corner? — but in practice, designs pulled out by tests are usually simpler and more focused than designs laid out in advance, because each method exists to satisfy a specific, named claim.

---

**Pitfall 5: Mocking everything before any real call exists.**

The tell: in your test setup, you are building test doubles for collaborators before you have written the call to the thing under test. You are already deciding that the function will have collaborators, what they will be called, and how it will call them — before you have written the assertion that defines what the function should do.

Fix: write the call and assertion first, using whatever feels natural at the call site, without any mocking infrastructure. Let the test run and fail. Only after you have a red test for a real behavioral claim should you think about whether the implementation will need collaborators and how to handle them. Mocking before the call exists is speculative infrastructure — building walls before sketching the doorway. (This is a known tension with outside-in development; rung 7 addresses it in depth.)

---

**Pitfall 6: Writing a test so abstract it does not pin any specific behavior.**

The tell: your test uses variables for all inputs and expected outputs, reads more like documentation than an example, and would pass for a wide range of implementations.

Fix: use concrete values. Write `formatCurrency(1999, 'USD')` not `formatCurrency(amount, currencyCode)`. Write `expect(result).toBe('$19.99')` not `expect(result).toMatch(currencyPattern)`. The specific example is the test's value. It is a demonstration that one real case works. The general rule comes from accumulating several specific examples (rung 3 — triangulation). At rung 2, your job is to write one real example, not the law.

---

## Terms used

- **Test-first**: The practice of writing a test that calls non-existent code before writing the production code that makes the call valid. The test names and shapes the interface before any implementation commits to it.

- **Interface / contract**: The visible surface of a function or module — its name, parameters, return type, and behavioral promises — as seen by a caller. The interface is what callers depend on; the implementation is how those promises are fulfilled. Writing a test first is an act of designing the interface, because you are playing the role of a caller deciding what the surface should look like.

- **Signature**: The specific declaration of a function's name, parameter types and order, and return type. The test-first moment forces you to choose a signature by writing a call to a function that does not yet have one.

- **Arrange-Act-Assert (AAA)**: A three-part structure for organizing a test. Arrange: set up the inputs and context. Act: call the code under test. Assert: verify the outcome. This lesson introduces the pattern; rung 4 and beyond will use it routinely. In a small test-first test, all three parts are often just a few lines.

- **First caller**: The person or code that uses a function before anyone else. In test-first development, the test is the first caller. Because the first caller defines what is convenient, the test's experience of calling the function shapes the interface.

- **Design feedback**: Information about the quality of an interface or design that arrives during the act of writing tests. Awkward arrangement, hard-to-construct inputs, and unclear return types are all forms of design feedback. Test-first makes design feedback available early, before callers depend on the interface.

- **Behavioral claim**: A statement about what a piece of code does, expressed at the level of inputs and observable outputs. "Given 1999 and 'USD', it returns '$19.99'" is a behavioral claim. "It calls `Intl.NumberFormat` with these options" is not a behavioral claim — it is a mechanistic claim about implementation. Tests of behavioral claims survive refactoring; tests of mechanistic claims do not.

- **Behavior vs example**: The general behavior is the rule that covers all inputs. The example is one specific demonstration of the rule. At rung 2, you are writing examples, not general rules. "It formats 1999 as '$19.99'" is an example. "It formats any integer number of cents as a dollar string with symbol and two decimal places" is the general behavior. The general behavior emerges from accumulating examples (rung 3).

---

## Going deeper

### Practice

Pick three behaviors from something you are currently building — or from a small utility problem (date formatting, string parsing, simple arithmetic). For each behavior:

1. Write the behavior sentence.
2. Write the test-first call and assertion without touching any production code.
3. Watch the test fail for a reference or import error.
4. Fill in the signature note: what name did you pick, why, what argument order, what return type does the assertion imply?

Do this three times before moving to rung 3. The discomfort of writing a call to nothing is the thing you are training away. By the third behavior, the discomfort should be noticeably smaller.

### Read

If you want the original articulation of test-first as a design discipline, Kent Beck's *Test-Driven Development: By Example* covers these mechanics directly. The first half of the book is a worked example in which every decision — naming, signature, return shape — is driven by the act of writing the call before the code. Reading it alongside your own practice exercises is valuable because Beck is explicit about the mental moves, not just the mechanical steps.

For a more essay-length treatment of the idea that tests are specifications and that writing them first is a design act, the XP community's writing from the early 2000s (Ward Cunningham, Ron Jeffries, and Beck together) captures the original enthusiasm for the idea without the later over-formalization.

### Bridge to Rung 3

At this point you can write a failing test for a behavior that does not exist yet, and you understand why that is a design act. The test is red. Now what?

Rung 3 — "The Smallest Change to Pass" — takes you into the counterintuitive discipline of making that red bar go green with the absolute minimum code possible. Not the right code, not the general implementation, not the code you already have in your head: the literal minimum. Even a hardcoded constant. Then, when the test passes, you write a second test for a slightly different input and watch it fail, and now you have two examples that the general rule must satisfy. This is triangulation: using multiple specific examples to force the implementation toward the real logic.

The bridge is this: your artifact from this lesson — a test-first call with a signature note — is exactly the input to rung 3. You have a red test. The next question is: what is the least code that turns it green? Go there next.
