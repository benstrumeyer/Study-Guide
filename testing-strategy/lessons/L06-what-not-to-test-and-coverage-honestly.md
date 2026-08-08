# L06 — What NOT to Test, and Reading Coverage Honestly

> **Saying "no test" with reasons is a senior skill, not laziness**: the negative space of your suite — the things you deliberately choose not to test — is just as load-bearing as what you do test, and the coverage percentage is the most widely misread number in software development.

**Tier:** Intermediate  ·  **Lesson handle:** From a real coverage report, produce (1) three covered things needing no test with a one-sentence justification for each, and (2) two uncovered gaps that are genuinely risky and deserve tests; then one sentence explaining why the headline percentage is a worse signal than either list.

---

## Intuition

Picture a junk drawer in a kitchen. You know the kind: it collects takeout menus from restaurants that closed years ago, pens with no ink, a battery of unknown charge, a key to a lock that no longer exists, three phone chargers for phones you don't own. In theory, everything in that drawer once had a reason to be there. In practice, the drawer has become so cluttered that whenever you actually need something — a working pen, a rubber band, the spare key to the car — you dread opening it. You root around, pull out dead weight, and eventually find what you need, but you've lost thirty seconds of your life and gained a mild headache.

A test suite that tests everything — trivial getters, third-party framework internals, auto-generated boilerplate, change-detector tests that just restate what the implementation does — is that junk drawer. It is slow to run, expensive to maintain, and nobody trusts it. Engineers on the team start treating test failures as noise. They click "re-run" on a failing CI job reflexively, because they've learned that half the failures are not real signals. When real signals appear, they're buried in the clutter.

Leanness is not laziness. A suite that tests exactly the things that can hurt you, and skips the things that cannot, is faster to run, cheaper to maintain, and — critically — trusted. A trusted suite is one that engineers actually read when it fails. A trusted suite is one where a red build means something. That trust is what makes the whole investment in testing pay off. Bloat destroys trust. A deliberate negative space preserves it.

The second half of this lesson is about the most misunderstood number in software development: the coverage percentage. It appears on dashboards, in code-review checklists, in engineering manager reports, and in pull request gates. It feels scientific. It is not. Or rather: it measures something real, but that something is much weaker than what people assume. Understanding exactly what it measures — and what it conspicuously does not — is the difference between using coverage as a genuine diagnostic tool and being lulled by a number that can be gamed to 100% while your code is completely unverified.

---

## What's actually happening

### The negative space: things you should deliberately not test

#### Trivial pass-throughs, getters, and setters

Some code contains no logic whatsoever. A method that reads a field and returns it. A constructor that assigns three parameters to three instance variables. A property getter with no computation. These are not behaviors — they are transcription. There is nothing to verify because there is no decision being made.

Writing a test for `getName()` that calls `getName()` and asserts that the name it returns equals the name you just set is not checking anything interesting. If the code were wrong in that method, the class would fail loudly the first time any other test or any real usage touched the object at all. The value of the test is essentially zero. Its maintenance cost is not zero: every rename, every signature change, every refactor of that field ripples into your test file. You are paying an ongoing price for a check that catches nothing.

The rule is not "never test simple things." The rule is that a test earns its place by being capable of detecting a meaningful failure. A test for a no-logic pass-through is incapable of that detection. It goes in the negative space.

#### Third-party and framework internals

Your ORM has been tested by its maintainers, by its community, and by the thousands of applications running it in production. Your web framework's routing engine has been exercised by millions of requests. Your JSON serialization library has been verified against the JSON specification. You do not need to test that these work.

What you do need to test is your use of them. There is a crucial difference. "Does Django's ORM filter correctly?" is not your test to write. "Does my `active_users` query filter by the `is_active` flag I defined?" is your test to write. The first tests an internal of a third-party library. The second tests a behavior your application owns.

This distinction matters even more for framework features that feel like your code because you wrote them in your codebase. If you're using an annotation, a decorator, or a configuration value provided by a framework to register a route or a middleware or a validator, the framework's dispatch machinery is not your test target. The behavior that runs inside that machinery — your handler, your business logic — is. Test the meat. Trust the pan.

Violating this principle produces tests that break whenever you upgrade a dependency, tests that duplicate the library's own test suite, and tests that provide zero information about whether your application works.

#### Generated code

If code was emitted by a tool — a code generator, a protobuf compiler, a GraphQL schema codegen, an ORM migration autogenerator — it is not yours to test. The generator's output should be verified by testing the generator, and that is someone else's job (usually the tool's own test suite). Your job is to test the inputs you feed the generator and the downstream behavior your application exhibits because of what was generated.

Testing generated code is doubly wasteful: first, because you're testing something you didn't write and whose correctness is the tool's responsibility; second, because any re-generation will silently invalidate your tests if the output format changes even slightly. You'll find yourself either perpetually updating tests that you didn't write against code you didn't write, or silencing failures in tests that no longer match the real generated output.

#### Genuine throwaway prototypes

A prototype exists to learn something: does this API feel usable? Can this architecture handle the throughput? Is this UX intuitive? It is explicitly not production code. It is not expected to survive. Writing a test suite for a throwaway prototype is borrowing against time you will never pay back — the prototype will either be discarded (making the tests useless) or be promoted to production (at which point it needs a real design, not a hasty test-after-the-fact).

This is not a license to avoid tests in production code that started as a prototype and was never re-examined. That is a different problem — that's technical debt, and it belongs in risk-based testing. The point is: if something is genuinely, deliberately, explicitly throwaway, its negative space is everything.

#### Change-detector tests

This is the subtlest and most insidious category. A change-detector test is one whose assertion restates the implementation rather than verifying a behavior. It does not check that the code does the right thing — it checks that the code does the same thing it did yesterday.

An example: you have a function that builds a URL by concatenating several fields. Your test calls the function and asserts that the result equals `"https://example.com/api/v1/users/42"`. That looks like a real test. But if you renamed the path from `/api/v1/` to `/v1/` — a legitimate product change — the test fails, not because behavior broke, but because the test was encoding the internal detail of what the URL looks like rather than verifying a contract (e.g., "the URL contains the user's ID" or "the URL is a valid HTTP URL pointing to the users resource"). When you make any change to the function, you must also change the test. The test adds no safety net; it is a speed bump.

Change-detector tests are the code equivalent of photocopying your filing system and calling it a backup. They create the feeling of test coverage without the substance. They are particularly common when engineers write tests after the fact — they look at what the code does and write assertions that match that, rather than starting from what the code should do. They also proliferate when people are chasing coverage numbers, because they are easy to write and immediately cause lines to go green.

The tell is: when you change the implementation for a legitimate reason — a refactor, a renamed constant, a changed format that the product asked for — the test breaks. If a test reliably breaks on refactors that don't change observable behavior, it is a change-detector and it belongs in the negative space.

### Why negative space matters: cost is forever, value is near zero

Every test you write costs twice: once to write it, and once forever. Maintenance is not optional. Every test you write will be read when it fails. Every test in your suite adds to the run time of your CI pipeline. Every test that must be updated when unrelated code changes is a friction point that makes engineers reluctant to refactor. The tests in the negative space categories above share a common property: their maintenance cost accumulates without a commensurate return in defect detection.

A lean suite — one that tests exactly the things that can fail in meaningful ways — has a compounding advantage. It is fast enough to run on every save during development. Engineers trust it. When it goes red, people act. The signal-to-noise ratio is high enough that the suite genuinely changes behavior. A bloated suite fails at all of this. The cost is not just efficiency; it is the erosion of the suite's cultural value.

### Coverage: the most misread number in software

#### What line coverage actually measures

Line coverage (also called statement coverage) answers one question: which lines of source code were executed at least once during the test run? It produces a ratio: lines executed divided by lines reachable. That's it.

Notice what it does not answer: did anything verify that those lines produced correct output? A test that calls a function but asserts nothing — it just calls the function and checks that it doesn't throw — will show 100% line coverage for that function. Every line ran. Nothing was verified. The line coverage number looks identical to a suite that thoroughly checked every return value and side effect.

This is not a hypothetical edge case. It is something that happens constantly in real codebases, especially ones with coverage gates, because engineers learn quickly that adding a call to a function (without asserting anything) is the fastest way to satisfy a coverage requirement. The coverage number goes up. The test suite gets no stronger.

Line coverage can also be gamed structurally. A method with three early-return paths based on conditions might show 100% line coverage if you happen to hit the return on line 5 every time — but lines 8 and 12 (the other branches) never ran. In most line-coverage tools, a line is covered if any execution path reaches it, and the branching is not tracked separately.

#### What branch coverage adds

Branch coverage goes one level deeper. It asks: for each conditional decision in the code, did at least one test exercise the true branch and at least one test exercise the false branch? A two-way `if/else` contributes two branches, both of which must be covered. A `switch` with four cases contributes four branches.

This is meaningfully stronger than line coverage. It forces tests to care about the conditions that gate behavior. If you have code that handles an empty list differently from a non-empty list, branch coverage will catch the case where you only ever tested the non-empty path. The empty-list branch, which might be where your bug lives, would show as uncovered.

Branch coverage does not eliminate the assertion problem. A test that reaches both branches of a condition but asserts nothing about the outcome in each case will show 100% branch coverage. The metric got stronger, but the fundamental gap — coverage measures execution, not verification — persists.

#### Mutation testing: the expensive, honest measure

Mutation testing approaches the verification problem directly. The idea is to programmatically inject small, plausible bugs — called mutants — into the source code, one at a time, and then run the test suite against each mutated version. If the test suite fails (i.e., it detects the mutation), the mutant is "killed." If the test suite passes despite the injected bug, the mutant "survives."

Some examples of typical mutations: changing `>` to `>=` in a comparison; negating a boolean condition; replacing a `+` with a `-`; replacing a `return true` with `return false`; deleting a method call. These are exactly the kinds of bugs that real code contains. If your tests don't catch them, your tests are not actually verifying the behavior those lines are supposed to produce.

The mutation score — the ratio of killed mutants to total mutants — is a much more honest measure of test suite quality than line or branch coverage. A suite with 90% line coverage might have a mutation score of 40% if the tests are poorly written. A suite with 70% line coverage that covers only the riskiest paths, with excellent assertions, might kill 80% of mutants on those paths.

The reason mutation testing is not universally adopted is cost. Injecting and testing every mutant in a large codebase is computationally expensive — it multiplies the test run time by the number of mutations. Tools exist that address this with selective mutation and incremental runs, but it remains more of an audit technique than an always-on practice. That said, running mutation testing even once against a suspicious part of your codebase can be revelatory: surviving mutants in code you thought was well-tested are a concrete, unambiguous signal that your tests are weaker than they appear.

```python
def shipping_cost(weight_kg, express):
    if weight_kg > 20:
        return 45.00
    return 12.00 if express else 6.00

# This single test gives shipping_cost 100% LINE coverage...
def test_shipping_cost():
    assert shipping_cost(weight_kg=5, express=True) == 12.00

# ...but the `weight_kg > 20` branch and the `express=False` branch never ran —
# branch coverage would flag both as untested. And a mutant that changes
# `>` to `>=`, or `12.00` to `6.00`, still passes this suite: a surviving
# mutant mutation testing would catch that neither coverage metric can see.
```

#### The decisive insight: coverage measures what ran, not what was verified

This is worth saying plainly, separately, so it lands: coverage — line, branch, path, any coverage metric — measures which parts of the code were executed during the test run. It does not and cannot tell you whether any assertion was made about the output of that execution. A test file that instantiates every class and calls every method with no `assert` statements at all can achieve 100% line coverage. That suite is not a test suite. It is a smoke test that checks that the code doesn't crash. It says nothing about correctness.

This is not a failure of the coverage tool. The tool is doing exactly what it says. The failure is in the interpretation. When an engineering team reads "87% coverage" and thinks "87% of our code is verified," they are drawing a conclusion the number does not support. What the number actually says is "87% of our lines were touched by at least one test run." The verification — the quality of the assertions, the meaningfulness of the inputs, the care with which edge cases were explored — is invisible to the metric.

#### Goodhart's law and the coverage gate

Goodhart's law, stated simply: when a measure becomes a target, it ceases to be a good measure. The moment you put a coverage percentage in a pull request gate — "PRs that drop coverage below 80% are blocked from merging" — you have created a metric to be optimized, not a quality bar to be exceeded. Engineers will optimize it, rationally, in the ways that require the least effort: assertion-free tests, tests of trivial code that was previously excluded by convention, change-detector tests of existing behavior. The coverage number holds. The suite quality degrades.

This is not a cynical observation about engineer behavior. It is a predictable outcome of incentives. If the gate blocks your work, you will find the fastest path through the gate. If the fastest path through the gate is a test that calls a method and asserts nothing, that is what you will write. The gate, intended to protect quality, actively corrodes it.

This does not mean coverage is worthless as an input. It means coverage should not be a target. The right use of coverage is diagnostic: you read the report, you look for uncovered branches in code you believe is risky, and you treat those uncovered branches as leads to investigate. "The payment-failure error branch has no coverage" is a real and actionable finding. "Our coverage is 73%" is not.

### The right use: coverage as a diagnostic for untested risk

Open your coverage report with a specific question: is there code in here that could hurt us if it broke, that isn't being exercised? That question reframes the entire tool. Instead of reading the headline percentage, you are scanning for the shape of the uncovered space. An uncovered line in a rarely-executed utility function is different from an uncovered branch in the function that determines whether a financial transaction is approved or declined.

The workflow is triage: identify uncovered code, assess whether the uncovered code is in the negative space (trivial, third-party, generated, throwaway) or in genuinely risky territory. For the risky territory, write a test. For the negative space, deliberately exclude it (most coverage tools support exclusion annotations or configuration). The exclusion is not cheating — it is documentation. It says: "we looked at this, we decided it's not our testing responsibility, and we are being explicit about that decision."

When you do this, the coverage number becomes meaningful again, in a narrow way: the covered percentage now refers only to the code you decided to own. A rise in that number reflects genuine testing work. A fall is a real signal worth investigating. But the number is still secondary to the two-list read.

---

## The workflow (copy this)

This is the procedure for reading a coverage report honestly. Use it whenever a coverage report appears in your work — after writing new tests, during a code review, or when auditing a new codebase.

1. **Open the coverage report and navigate to the file or module you care about.** Do not start with the headline percentage. Start with the uncovered lines and branches.

2. **For each uncovered area, ask: what kind of code is this?** Run a quick mental triage:
   - Is this a no-logic getter, setter, or pass-through? → Negative space (trivial pass-through).
   - Is this the internals of a framework or library we depend on? → Negative space (third-party internals).
   - Was this code emitted by a generator or migration tool? → Negative space (generated code).
   - Is this a prototype or a module explicitly marked as experimental? → Negative space (throwaway).
   - Does the "test" covering this code make a meaningful assertion? → If not, it's effectively negative space too (change-detector / assertion-free).

3. **For each uncovered area that is NOT negative space, assess the risk.** What breaks if this path is wrong? How hard is it to detect? How often does this code change? How broad is the blast radius if it fails in production?

4. **Rank the genuinely risky gaps.** You don't have to fix everything today. The two or three highest-risk uncovered branches are your action items.

5. **For the negative space items, annotate or configure exclusions.** This keeps the coverage report clean so future readers aren't misled. Most tools support inline annotations (e.g., `# pragma: no cover` in Python, `/* istanbul ignore next */` in JavaScript) or file-level exclusion configs.

6. **Write the two-list artifact** (described in the next section). This forces you to articulate your reasoning in a form that can be reviewed and challenged by a teammate.

7. **Resist the percentage.** After you've done all of the above, note what the headline percentage is. Ask whether it went up, down, or sideways. Then set it aside. The two lists are the real deliverable. The percentage is a side effect.

---

## Produce the artifact

The deliverable for this lesson is a coverage-read document. Here is the template. Fill it out against a real coverage report — even a small one from a side project or an open-source repository is sufficient.

```markdown
## Coverage Read — [Module or File Name] — [Date]

### Three things covered that belong in the negative space

1. **[Class/method/line range]**
   Why it's negative space: [one sentence — is it trivial, third-party, generated, throwaway, or a change-detector?]

2. **[Class/method/line range]**
   Why it's negative space: [one sentence]

3. **[Class/method/line range]**
   Why it's negative space: [one sentence]

### Two uncovered gaps that are genuinely risky

1. **[File/function/branch description]**
   Why it's risky: [what breaks if this path is wrong, blast radius, how detectable in production]
   Suggested test: [one sentence — what inputs and assertions would cover this gap]

2. **[File/function/branch description]**
   Why it's risky: [same format]
   Suggested test: [one sentence]

### Why the headline percentage is a worse signal than these two lists

[One sentence. Example: "The 78% headline includes assertion-free smoke tests for the generated client code and tells us nothing about whether the payment-failure path is verified."]
```

When you produce this artifact for a real report, resist the temptation to pick the easiest uncovered lines for the "risky gaps" list. The exercise works only if you pick the gaps that actually scare you.

---

## Pitfalls

**Pitfall 1: Coverage-as-gate**
The tell: your pull request pipeline blocks merges if coverage drops below a fixed percentage, and engineers are writing tests specifically to satisfy that gate rather than to find bugs.
Fix: remove the hard gate, or replace it with a policy gate that compares the coverage of changed lines only (not total coverage). Better yet, replace the gate with a team norm: "when coverage drops in a PR, the author explains why in the PR description." This preserves the intent without creating a target to game.

**Pitfall 2: Chasing 100%**
The tell: engineers celebrate reaching 100% line coverage as an achievement and treat it as a destination.
Fix: recognize that 100% line coverage is achievable with zero meaningful assertions. Share the mutation score concept with the team. A 100% line coverage, 30% mutation score suite is not a win — it is a false sense of security. The goal is not a number; it is the ability to refactor and ship with confidence.

**Pitfall 3: Conflating "line executed" with "behavior verified"**
The tell: code review feedback says "this code isn't tested" and the author responds "it shows as covered in the report." Both parties think they're talking about the same thing.
Fix: establish a shared vocabulary. "Covered" means a line ran during a test. "Tested" means a meaningful assertion was made about the behavior of that code. Review the assertions, not just the coverage highlights.

**Pitfall 4: Testing trivia to pad the number**
The tell: the test file for a data class or value object has dozens of tests that each verify that `object.fieldName == value` after construction.
Fix: read each test and ask "what bug would this catch that a real usage wouldn't catch immediately?" If the answer is "nothing," delete the test. The rule: every test earns its place by being capable of catching a failure that would otherwise reach a user.

**Pitfall 5: Ignoring branch coverage in favor of line coverage**
The tell: the team reports line coverage and considers it sufficient; nobody has checked whether the `else` branches in the core logic are exercised.
Fix: configure your coverage tool to report branch coverage as the primary metric. Any branch with no test exercising it is a decision path that has never been verified. Uncovered branches in business logic are where bugs live.

**Pitfall 6: Treating mutation testing as optional for critical paths**
The tell: the payment processing module, the authentication logic, or the access-control checks have high line coverage but nobody has ever run a mutation test against them.
Fix: run mutation testing against your highest-stakes code at least once per major feature cycle. It doesn't need to be continuous. Even a single run will reveal surviving mutants — bugs your tests won't catch — that you can then write targeted tests to kill.

---

## Terms used

- **Assertion**: the part of a test that makes a verifiable claim about output or behavior; a test with no assertion checks only that the code doesn't crash.
- **Change-detector test**: a test whose assertion restates the implementation rather than verifying a behavioral contract; it breaks on legitimate refactors and catches nothing that matters.
- **Code coverage**: the family of metrics that measure which parts of source code were executed during a test run; coverage measures execution, not verification.
- **Line coverage**: the proportion of source lines that were executed at least once during the test run; the weakest and most widely gamed coverage metric.
- **Branch coverage**: the proportion of conditional branches (each side of each `if`, `switch`, ternary, etc.) that were exercised during the test run; stronger than line coverage because it forces tests to care about conditions.
- **Mutation testing**: a technique that injects small, plausible bugs (mutants) into the source code and checks whether the test suite detects them; the mutation score (killed / total) is a direct measure of test suite strength.
- **Mutant (surviving / killed)**: a surviving mutant is an injected bug your tests did not catch; a killed mutant is one they did catch.
- **Coverage measures what ran, not what was verified**: the decisive insight that coverage metrics cannot distinguish between a test that asserts nothing and a test with thorough assertions; both look identical to the coverage tool.
- **Goodhart's law**: when a measure becomes a target, it ceases to be a good measure; applying this to coverage means that a coverage gate actively corrodes suite quality by incentivizing assertion-free tests.
- **Coverage target / gate**: a policy that blocks or flags work when coverage falls below a fixed threshold; well-intentioned but systematically counterproductive when used as a hard gate.
- **Negative space (what not to test)**: the set of code that does not belong in a test suite because its maintenance cost exceeds its defect-detection value.
- **Trivial pass-through / getter-setter**: code with no logic — it transcribes or retrieves without deciding — that offers no meaningful failure mode to verify.
- **Third-party / framework internals**: code owned and tested by an external library; you test your use of the library, not the library itself.
- **Generated code**: source code emitted by a tool; testing it is the tool's responsibility, not yours.
- **Throwaway prototype**: code explicitly not intended to survive to production; testing it borrows time you won't recoup.
- **Coverage as floor not goal**: the correct framing for coverage — it is a minimum diagnostic, not an optimization target; the floor is "we have coverage on risky code," not "we have a high percentage."
- **Risk-based testing**: allocating test effort in proportion to the risk (likelihood × impact) of failure in a given area.
- **Blast radius (impact)**: how widely a failure in one component propagates — a broad blast radius makes that component higher-priority to test.
- **Regression / tripwire**: a test that catches a previously fixed bug if it re-appears; valuable precisely because it verifies a real failure mode.
- **Test pyramid**: the heuristic that a healthy suite has many fast unit tests, fewer integration tests, and few end-to-end tests; the right proportions maximize confidence per unit of cost.
- **Confidence per dollar**: the ratio of behavioral assurance a test provides to its total cost (write time + run time + maintenance); the basis for choosing where and how to test.
- **Marginal test value**: the additional defect-detection capability a new test adds to the suite; tests in the negative space have near-zero marginal value.

---

## Going deeper

**Read:**
- Kent Beck's writing on "test until fear turns to boredom" — a heuristic for where to stop testing that anticipates the negative-space concept before it was formalized.
- The Goodhart's law literature in engineering management contexts; Patrick McKenzie's essays on metrics and incentives are practical and well-grounded.
- Any mutation testing tool's documentation for your language (Pitest for Java, Stryker for JavaScript/TypeScript, mutmut for Python) — the "getting started" guide typically includes a worked example that makes the surviving-mutant concept concrete immediately.

**Practice:**
- Take the coverage report of any project you have access to — even a toy project — and produce the two-list artifact from the template above. The exercise of explaining in one sentence why each negative-space item is negative space is more valuable than it sounds; it surfaces assumptions you hold tacitly.
- Run a mutation test on a small, well-covered module. Look at the surviving mutants. For each one, ask: "could this bug reach a user?" If yes, write the test that would kill it.
- Find three change-detector tests in a real codebase. For each one, rewrite the assertion to verify behavior rather than implementation. Notice how the rewrite sometimes requires rethinking what the test is actually for.

**Bridge to Rung 7 — Choosing the Test Level for Confidence per Dollar:**
Rung 6 gives you the negative space and a clear-eyed view of what coverage does and doesn't tell you. Rung 7 asks the next question: for the things that do belong in your suite, at which level of the pyramid should each test live? The same behavior can be tested as a unit test, an integration test, or an end-to-end test — and these choices have wildly different costs and confidence profiles. You'll meet the testing trophy (Kent C. Dodds' reframing of the pyramid for integration-heavy frontends), work through the confidence-per-dollar calculus for specific scenarios, and confront the hidden cost in test doubles: every mock or stub is a frozen assumption about a collaborator that can drift silently as the real collaborator changes.
