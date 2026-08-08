# Rung 5 — Risk-Based Testing: Spending Effort Where Failure Hurts

> **Test effort is finite; treating all code as equally worth testing is itself a strategic error**: point the suite's intensity at the failures that cost you most, and consciously withdraw it from the ones that don't.

**Tier:** Intermediate  ·  **Lesson handle:** For one feature, list its three worst failure modes ranked by likelihood × impact (noting blast radius, reversibility, and detectability for each), state where you'd concentrate testing, and name one thing you'd deliberately not test with the justification you'd give a 100%-coverage colleague.

---

## Intuition

Picture a bank that employs five security guards. The building has a vault containing millions of dollars, a server room with customer data, a staff break room, a supply closet full of printer paper, and an unlocked side entrance that leads only to the parking lot. Now imagine the security director who insists on distributing the guards evenly — one per room — so that no area feels "undertested." The vault gets one guard. The supply closet also gets one guard.

That director isn't being thorough. They're being innumerate.

A competent security director does the opposite. They ask: what can go wrong, how likely is each bad outcome, and how bad would it be if it happened? The vault and the server room get overlapping coverage — multiple guards, cameras, motion sensors, logged access. The supply closet gets a lock and a quarterly audit. The break room gets nothing special, because the worst-case scenario is that someone steals a granola bar.

This is risk-based testing. Not "test less." Not "be lazy." It's the deliberate act of reading the terrain of your codebase — identifying which failures are expensive and which are cheap — and allocating your finite testing budget accordingly. The supply-closet guard doesn't protect the bank. All they do is guarantee that if someone steals a Post-it note, you'll know about it immediately.

Every hour you spend writing tests for low-stakes code is an hour you didn't spend writing tests for the payment processing path. Risk-based testing is the skill of knowing the difference, and defending that distinction out loud.

---

## What's actually happening

### Test effort is a budget

You have some number of engineer-hours per sprint, some amount of CI time per day, and some cognitive budget for maintaining tests over the lifetime of the codebase. These are all finite. When you spend them on one thing, you can't spend them on another. A test suite isn't a museum where everything goes on display. It's a security deployment where every guard costs money and the threat level varies by location.

This is the uncomfortable truth that "always aim for 100% coverage" obscures: the act of writing a test is not inherently virtuous. A test has a cost — authoring time, review time, maintenance time across every future refactor, CI runtime — and it only earns back that cost if it has a realistic chance of catching a real failure that would have hurt you. A test for a two-line pass-through getter pays almost nothing back. A test for a payment retry path might save you a six-figure incident.

Equal effort is misallocation. Spending the same energy on the vault and the supply closet starves one and wastes the other.

### Risk = likelihood × impact

Risk has two independent axes.

**Likelihood** is the probability that a piece of code will malfunction. This is influenced by complexity (more branches, more ways to be wrong), volatility (code that changes weekly generates more bugs than code that hasn't moved in a year), novelty (a pattern your team has never used before is more likely to be wrong than a pattern you've used fifty times), and dependency density (code that integrates with multiple external systems has more failure sources).

**Impact** is the cost when it does malfunction. This is influenced by blast radius (does this failure affect one internal user, or every customer simultaneously?), reversibility (can you push a fix in five minutes, or have you silently corrupted rows in a production database that will take days to reconstruct?), detectability (will your monitoring catch this failure in seconds, or will it rot silently until a customer emails you?), and the direct business value of the feature (a bug in checkout costs you money on every transaction; a bug in the admin export tool costs you one support ticket).

Likelihood and impact multiply. A highly likely failure with trivial impact is annoying. A low-likelihood failure with catastrophic impact is an incident that makes headlines. A high-likelihood failure with catastrophic impact is an existential risk. That multiplication is where testing intensity comes from.

### Naming the expensive failure modes first

The most important habit at this rung is one that sounds almost bureaucratic: before deciding what to test, enumerate what can go wrong and what it costs.

This is the failure-mode enumeration step. You sit down with a feature and you ask: if this is broken, in what specific ways could it be broken, and for each of those ways, what happens? The goal is to get a ranked list of scenarios where you'd be most pained by a miss. You're not writing tests yet. You're writing the brief that tells you where to aim.

This step catches a trap that junior engineers fall into constantly: testing the easy things instead of the risky things. Unit testing a formatter is easy. Testing the edge cases in your tax calculation engine is hard and requires setting up complicated scenarios. Without explicit failure-mode enumeration, human psychology naturally drifts toward the comfortable work. The failure-mode list makes the hard, risky work visible and impossible to skip.

### The high-risk classes

Some categories of code have high-risk profiles almost by definition. They deserve heavy, layered, adversarial testing.

**Payment and financial flows.** A bug here has direct monetary impact, often at scale. If a rounding error makes every transaction charge one cent too much, multiplied across millions of customers, you have a class-action lawsuit. These flows also tend to have complex edge cases: currency conversion, refunds and partial refunds, retry logic when a payment processor times out, handling of declined cards mid-flow. They deserve unit tests for every branch of the calculation, integration tests against the payment provider's sandbox, and end-to-end tests for the full happy path and the most critical failure paths.

**Authentication and authorization boundaries.** A bug here means the wrong person gets access to data that isn't theirs, or the right person gets locked out. Both are serious. The blast radius of an auth bug can be every user in the system. These boundaries deserve adversarial testing: not just "does a valid user get in" but "does a logged-out user get blocked, does a user from tenant A get blocked from tenant B's data, does an expired token get rejected, does a tampered token get rejected."

**Data migrations that can corrupt silently.** These run once, often at an irreversible inflection point, against real production data. If a migration script has a logic error that gets caught before it runs, the cost is a one-day delay. If it gets caught after it runs, the cost can be weeks of data reconstruction or data permanently lost. These deserve extensive testing against a copy of production-scale data, explicit assertions about invariants (row counts, totals, referential integrity), and dry-run modes wherever possible.

**Complex pricing and tax branches.** Tax law varies by jurisdiction, product type, customer type, date, and sometimes bizarre one-off exemptions. These branches tend to be both volatile (tax law changes) and financially impactful (every miscalculation is a real dollar error, potentially regulatory). They deserve property-based tests and exhaustive branch coverage.

```python
from hypothesis import given, strategies as st

@given(price_cents=st.integers(min_value=0, max_value=10_000_00),
       discount_pct=st.integers(min_value=0, max_value=100))
def test_discounted_price_never_negative_or_over_original(price_cents, discount_pct):
    result = apply_discount(price_cents, discount_pct)
    assert 0 <= result <= price_cents  # holds for every generated input, not just hand-picked ones
```

**Concurrency core.** Race conditions, deadlocks, and state corruption under concurrent access produce the most expensive class of bugs: intermittent, hard to reproduce, and sometimes only visible under load. The code that handles locks, queues, transactions, and shared state deserves specialized attention — and often specialized test infrastructure.

### The low-risk classes

Other categories of code have low-risk profiles. They deserve proportionally less testing, and in some cases, deliberately no testing at all.

**Settings toggles and feature flags.** A boolean setting that shows or hides a UI element, with no business logic attached, is low-risk. If it's wrong, one user sees something they shouldn't, or doesn't see something they should. The blast radius is narrow, it's immediately visible, and the fix is trivial.

**Cosmetic labels and copy.** If a button says "Submit" when it should say "Save," someone will notice immediately in a demo or QA pass. Writing automated tests for string literals creates tests that break every time someone edits copy, for zero safety benefit.

**Thin pass-throughs.** A function that takes an argument and hands it to another function without transformation is not doing anything that can go wrong except for typos that the compiler will catch.

**Internal admin tooling used by one person.** If your company has one operations engineer who uses an internal CSV export tool once a month, and the worst case of a bug is that they get a malformed CSV and re-run it, this is not where you deploy testing firepower.

### The four deciding factors

When you're triage-ranking a failure mode, four questions sharpen the ranking.

**Blast radius.** If this fails, how many users are affected, and how severely? A bug in a feature used only by internal staff has a narrow blast radius. A bug in the registration flow, which every new user must traverse, has a blast radius of your entire acquisition funnel. A bug in the database migration affects your entire existing user base simultaneously.

**Reversibility.** If this fails, can you recover quickly? A code deploy is reversible in minutes — roll back. A sent email is irreversible — you cannot un-send. A corrupted database record is partially reversible — if you have point-in-time backups, you can recover, but it takes time and human effort and some data may be lost. Irreversibility dramatically increases the cost of a bug, because time-to-fix is no longer "push a new deploy" but "reconstruct state manually."

**Detectability.** How quickly will you know if this is broken? If your monitoring fires an alert within sixty seconds, a bug's blast radius is bounded by sixty seconds of traffic. If the failure mode is a subtle data-quality issue that shows up in a monthly report, the bug might run for weeks before anyone notices, affecting everything in the meantime. Poor detectability multiplies impact.

**Volatility.** How often does this code change? Code that changes every sprint is code that introduces new bugs every sprint. Stable code that hasn't been touched in a year has had its bugs found. High-volatility code has a higher likelihood axis on the risk matrix, which pushes it up the priority list. Note that volatility also affects the maintenance cost of tests — tests for churning code get rewritten constantly, which changes the economics.

### The contrast: two bugs, wildly different costs

Consider two bugs shipped on the same day.

Bug A is a display glitch behind a feature flag that's enabled for 1% of internal employees. It shows the wrong label on a rarely-used filter control. The blast radius is five people. It's immediately visible the moment anyone looks at it. It's fixed in a one-line PR. It's reversible by flipping the flag off. Detectability is high because the affected users will report it within hours. The total cost of this bug, end to end, is maybe an hour of engineering time.

Bug B is in the public signup flow. It causes payment confirmation emails to silently fail to send when the user's name contains an apostrophe. The blast radius is every new user with an Irish or French surname. The failure is silent — no exception is thrown, no monitoring fires, and the affected users just... don't get their confirmation email. Some of them give up and churn. Others contact support. It's been running for two weeks before a support escalation makes it visible. By then you've lost some unknown number of signups, accumulated support tickets, and potentially had chargebacks from users who were never confirmed. The total cost of this bug is substantial, possibly ten thousand dollars or more in lost revenue and support overhead.

Both bugs got through the same test suite. But they did not deserve the same amount of pre-ship testing investment. The signup flow, with its payment integrations, email sends, and international character handling, deserved adversarial testing. The internal feature-flag display glitch deserved a quick visual check.

A focused 400-test suite that heavily covers the payment flow, auth boundaries, and data-integrity paths can beat a 2000-test suite that has 400 tests on those same paths and 1600 tests on cosmetic labels and pass-through getters. The 2000-test suite costs more to maintain, runs slower, fails more often on irrelevant changes, and doesn't actually provide more coverage of the things that hurt.

### The senior half: permission to deliberately under-test

This is the piece that makes engineers uncomfortable, especially engineers who've been told that 100% coverage is the goal.

Deliberate under-testing is not cutting corners. It is the explicit, reasoned decision that a specific piece of code does not warrant the cost of automated testing, with a clear articulation of why. It requires more judgment than writing the test. Writing the test is the easy default. Choosing not to write it — and being able to defend that choice in a code review — is the harder skill.

Here's the defense you give to a 100%-coverage believer. You say: every test has a cost, and that cost must be paid over the life of the codebase. A test for this getter will break every time someone renames the field, it will never catch a real bug because the function has no logic to go wrong, and the hour I spend writing and maintaining it is an hour I don't spend on the retry logic in our webhook consumer. My choice is not "test everything" or "test nothing." My choice is where to aim. I'm aiming at the webhook consumer.

This requires that you've done the failure-mode enumeration first. Deliberate under-testing is only defensible when you can show that you've thought through the failure modes and rated them as genuinely low-risk. "I didn't think about it" is not a defense. "I thought about it, ranked it, and the risk doesn't justify the cost" is.

---

## The workflow (copy this)

This is the workflow for applying risk-based testing to a feature before you write a single test.

**Step 1: Write down what the feature does.**
One or two sentences. Not the code path — the user-visible behavior and the business function it serves. "Users enter payment details and complete a purchase" or "Admins can export a CSV of all active subscriptions."

**Step 2: Enumerate the failure modes.**
For each thing the feature does, ask: what are the ways this could break, and what would a user or the business experience if it broke? Write them down without filtering. Aim for at least five to eight, including unlikely ones.

**Step 3: Score each failure mode on likelihood and impact.**
Use a simple three-point scale for each: low / medium / high. Multiply them (low × low = 1, low × medium = 2, medium × medium = 4, high × high = 9 is one rough scheme). The exact numbers don't matter; the ordering does.

**Step 4: For each high-impact failure mode, note blast radius, reversibility, and detectability.**
One phrase each. "All paying customers / irreversible if payment double-charged / silent until customer reports." This forces you to think through the dimensions that modify the raw likelihood × impact score.

**Step 5: Identify your concentration zone.**
The top two or three failure modes by score are where your testing intensity goes. Decide what kind of tests: unit tests for specific calculation branches, integration tests for the payment provider interaction, end-to-end tests for the full flow. Think about layering — multiple test types aimed at the same risk provide more confidence than a single test type.

**Step 6: Identify one deliberate non-target.**
Find one thing in the feature that you are consciously choosing not to test in depth, and write down the justification. "The field label that says 'Email address' — no logic, immediately visible if wrong, cosmetic-only, blast radius is zero, I'm not writing an assertion for it." This is the key discipline step. It forces you to make the tradeoff explicit rather than implicit.

**Step 7: Write the tests.**
Now you write tests. You already know what to aim at and why.

---

## Produce the artifact

This is the failure-mode ranking template. Fill it out for the feature you're about to test.

```
FEATURE: <one-sentence description>

FAILURE MODE RANKING
====================

Rank 1 — <failure mode name>
  What breaks: <what the user or system experiences>
  Likelihood: Low / Medium / High — <one-sentence reason>
  Impact: Low / Medium / High — <one-sentence reason>
  Blast radius: <how many affected, how severely>
  Reversibility: <rollback speed and completeness>
  Detectability: <how fast you'd know, via what signal>
  Score (L×I): <e.g., H×H = 9>
  Test concentration: <what types of tests, aimed at what specific scenarios>

Rank 2 — <failure mode name>
  What breaks:
  Likelihood:
  Impact:
  Blast radius:
  Reversibility:
  Detectability:
  Score (L×I):
  Test concentration:

Rank 3 — <failure mode name>
  What breaks:
  Likelihood:
  Impact:
  Blast radius:
  Reversibility:
  Detectability:
  Score (L×I):
  Test concentration:

DELIBERATE NON-TARGET
=====================
  What: <the thing you are not testing in depth>
  Justification: <blast radius / reversibility / detectability argument>
  Tradeoff: <what you're doing with the effort instead>
```

**Worked example (checkout flow):**

```
FEATURE: User enters payment details and completes a purchase.

FAILURE MODE RANKING
====================

Rank 1 — Payment charge succeeds but order record not created
  What breaks: Customer is charged but receives no confirmation,
               no order fulfillment, and no record of the transaction.
  Likelihood: Medium — requires a specific failure window between
              payment API response and our DB write.
  Impact: High — financial loss for customer, chargeback risk, support
                  overhead, trust damage.
  Blast radius: Every customer who hits the race window; silent until
                they complain.
  Reversibility: Partial — we can refund, but reconstruction of order
                  state is manual and error-prone.
  Detectability: Poor — no automatic alert; discovered via support ticket.
  Score (L×I): M×H = 6
  Test concentration: Integration test for the transaction boundary
                      (payment + DB write in one atomic unit or
                       compensating transaction); chaos-style test
                       injecting DB failure after payment success.

Rank 2 — Discount code applies incorrect amount
  What breaks: Customer charged wrong price; either lost revenue (under-
               charge) or customer dispute (overcharge).
  Likelihood: Medium — pricing logic has many branches; changes frequently.
  Impact: Medium-High — financial impact, potential regulatory issue.
  Blast radius: All customers using discount codes during the window.
  Reversibility: Partial — refund under-charges; fight chargebacks.
  Detectability: Poor for small errors; only visible in reconciliation.
  Score (L×I): M×MH = 5
  Test concentration: Unit tests for every discount-combination branch;
                      property tests for invariants (final price always
                      >= 0, discount never exceeds original price).

Rank 3 — User lands on error page and cannot complete purchase
  What breaks: Checkout is blocked; sale lost.
  Likelihood: Low-Medium — usually surfaced immediately in any manual QA.
  Impact: Medium — one lost transaction per occurrence; no data corruption.
  Blast radius: Affected user only; no systemic damage.
  Reversibility: Fully reversible — user retries once fixed.
  Detectability: High — error pages generate immediate 5xx metrics.
  Score (L×I): LM×M = 3
  Test concentration: One end-to-end happy-path smoke test; rely on
                      monitoring for the rest.

DELIBERATE NON-TARGET
=====================
  What: The "Order Summary" label text in the checkout sidebar.
  Justification: Zero logic attached; any text change is immediately
                 visible on first manual look; blast radius is cosmetic
                 only; reversal is one-line PR.
  Tradeoff: That effort goes into the transaction-boundary integration
            test in Rank 1, which has no test coverage today.
```

---

## Pitfalls

**Pitfall 1: Uniform coverage as a virtue signal**
The tell: the team measures success by line coverage percentage and celebrates reaching 80%. Every new feature is judged by whether it "pulls coverage up." Tests are written to cover lines, not to cover failure modes.
Fix: Separate the coverage number from the testing goal. Coverage is a diagnostic tool (rung 6 will cover this in depth), not a goal. A team with 60% coverage concentrated on their riskiest 20% of code may be better tested than a team with 85% coverage spread uniformly over everything. Ask "what failure does this test catch" before asking "what line does this test exercise."

**Pitfall 2: Ignoring reversibility**
The tell: the team rates all failures purely by user-visibility ("if a customer sees an error, that's bad"). They treat a thrown exception and a silently corrupted database record as equivalent, because both are "failures."
Fix: Add reversibility as an explicit dimension. A visible error that reverses in five minutes is orders of magnitude cheaper than a silent corruption that takes three days to diagnose and partially recover. When ranking failure modes, ask: "if this is wrong, how do we get back to correct?" If the answer involves anything other than "redeploy," the risk score goes up significantly.

**Pitfall 3: Testing the easy thing instead of the risky thing**
The tell: the test suite has comprehensive coverage of the data formatting layer and essentially no tests for the authorization logic. The formatting tests are easy to write; the auth logic requires setting up multiple user roles and security contexts.
Fix: Use the failure-mode enumeration before writing any tests. The list forces you to confront the risky code before the comfortable code gets all the attention. If the failure-mode list says auth is your top risk and you've written zero auth tests, that's visible and undeniable.

**Pitfall 4: Skipping failure-mode enumeration entirely**
The tell: the team goes directly from "we need to test this feature" to writing tests, with no intermediate step of thinking about what can go wrong and what it costs. Tests cover what the developer thought about while writing the code, which tends to be the happy path.
Fix: Make failure-mode enumeration a required step in the definition-of-done for non-trivial features. It doesn't need to be a long meeting; five minutes of structured thinking using the template above is enough. The structured pause is the whole point — it surfaces the scenarios that are easy to not think about.

**Pitfall 5: Treating all bugs as equal-cost**
The tell: post-mortems and retrospectives discuss bugs by count. "We had twelve bugs this sprint" is treated as equivalent regardless of whether they were cosmetic regressions or data-loss incidents. Test coverage is reported as a uniform percentage.
Fix: Track and discuss bugs by cost, not count. A single payment-double-charge bug costs more than a hundred wrong-label bugs. When making the case for where to invest testing effort, use cost-of-failure data. It changes the conversation from "we should have more tests" to "we should have more tests on the payment path."

**Pitfall 6: Under-testing because you didn't enumerate, not because you decided**
The tell: low-risk justifications are used as cover for "I didn't want to write the test." The "deliberate non-target" list includes genuinely risky code because framing it as low-risk is easier than writing the hard test.
Fix: The failure-mode enumeration is the check against this. You cannot claim something is low-risk if you haven't gone through the four dimensions — blast radius, reversibility, detectability, volatility — and gotten genuinely low scores on all of them. The discipline is: low-risk must be demonstrated, not asserted.

---

## Terms used

- **Risk-based testing**: The practice of allocating test effort proportionally to the risk of each piece of code, rather than uniformly. Risk is the product of likelihood of failure and cost of failure.

- **Risk = likelihood × impact**: The core formula. Likelihood is how probable a failure is; impact is what it costs when it occurs. High scores on both axes demand concentrated testing attention.

- **Expensive failure mode**: A specific way a piece of code can break where the resulting cost — in money, user trust, data integrity, or engineering time — is high. Enumerating these before writing tests is the central skill of this rung.

- **Deliberate under-testing**: The explicit, reasoned decision not to invest significant automated testing in a specific piece of code, supported by an analysis of its low blast radius, high reversibility, high detectability, or low volatility.

- **Blast radius (impact)**: How many users or systems are affected by a failure, and how severely. A bug that affects all users simultaneously has a large blast radius; a bug behind an internal feature flag has a narrow one.

- **Reversibility**: How quickly and completely a failure can be undone. A rollback-able code deploy is highly reversible. A sent email or corrupted database record is partially or fully irreversible.

- **Detectability**: How quickly and automatically a failure is discovered. Failures caught by monitoring within seconds have effectively bounded blast radius; failures that rot silently for weeks multiply their impact.

- **Volatility / change rate**: How frequently a piece of code is modified. High-volatility code introduces new bugs frequently, raising its likelihood score.

- **Risk triage**: The process of ranking failure modes by their risk score to determine where to concentrate testing effort. The output is a prioritized list, not a binary "test / don't test" decision.

- **Failure-mode enumeration**: The structured step — done before writing any tests — of listing every meaningful way a feature could break and what the consequence would be. This surfaces risky scenarios that would otherwise be tested only on the happy path.

- **Test effort budget**: The finite pool of time and resources available for writing, running, and maintaining tests. Recognizing it as finite is the premise of risk-based testing.

- **Blast radius of execution**: Sometimes used synonymously with blast radius (impact) in the context of test failures — how many tests fail when a single change is made. In the risk context here, it refers to the scope of user or system impact from a production failure.

- **Unit test**: A test that exercises a small, isolated piece of code — typically a function or class — in memory, without real external dependencies.

- **Integration test**: A test that exercises the interaction between two or more real components, such as a service calling a real database or a real external API.

- **End-to-end (e2e) test**: A test that exercises the full user-facing flow from front to back, typically through a real browser or API client against a full running system.

- **Property-based testing / invariant**: A testing style where you define properties that should always be true (e.g., "the final price is always >= 0") and the framework generates many inputs to try to violate them. Useful for complex pricing or calculation logic.

- **Feature flag**: A configuration toggle that enables or disables a code path for a subset of users. Failures behind a feature flag for a narrow audience have a naturally limited blast radius.

- **Canary / progressive release**: A deployment strategy where a new version is gradually rolled out to an increasing percentage of users, bounding the blast radius of a newly introduced bug.

- **Observability / monitoring**: The instrumentation and tooling that tells you when something in production is wrong, and how fast. High detectability depends on good observability.

- **Escaped defect**: A bug that reached production. The cost of an escaped defect varies enormously based on the four dimensions covered in this lesson.

---

## Going deeper

**Read:**
The concept of failure mode enumeration has roots in reliability engineering disciplines like FMEA (Failure Mode and Effects Analysis). You don't need to follow the formal process, but looking at how hardware engineers think about failure modes can sharpen your intuition for the software analog.

Kent Beck's writing on "Test and Commit or Revert" and his broader framing of tests as economic instruments (not moral ones) will give you language for defending deliberate under-testing to colleagues who treat coverage as a virtue.

**Practice:**
Take a feature you built in the last month. Retroactively fill out the failure-mode ranking template. Count how many of the top-ranked failure modes have tests aimed directly at them, and how many don't. The gap is your technical testing debt, ranked by cost.

Then find a test in your suite that covers something in your "deliberate non-target" category — a test for a label, a getter, a pass-through — and calculate roughly how often it has caught a real bug versus how often it has broken during a refactor. That ratio is the economic case for pruning it.

**Bridge to Rung 6:**
Rung 5 tells you where to aim. Rung 6 tells you how to read your aim honestly. Once you've concentrated testing on the high-risk paths, coverage metrics become a diagnostic: you want to know whether your high-risk code is actually being exercised by those tests, not just whether the percentage looks respectable. Rung 6 covers the negative space — what not to test at all, and why — and then digs into why line coverage can give you a false sense of security while branch coverage and mutation testing get closer to the truth. The through-line is the same: coverage measures what ran, not what was verified, and "what was verified" is the only number that matters.
