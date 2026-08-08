# Rung 3 — Reviewing for Correctness First

> **The reviewer's first job, before design or style**: does the code do what it claims and not what it shouldn't?

**Tier:** Novice  ·  **Lesson handle:** A correctness-only review of a real diff: traced main path, written edge-case checklist, a tests-would-fail-if-wrong judgment, and at least one specific-line correctness comment kept separate from any preference.

---

## Intuition

Imagine a contract has just landed on your desk. Two parties are about to sign. Your job — before you admire the layout, the font choice, the elegant phrasing in paragraph four — is to answer one question: does this document actually say what everyone thinks it says, and does it accidentally promise something dangerous?

That is correctness review.

The contract analogy holds tighter than you might expect. A contract can look professional, be well-organized, and still contain a clause that triggers in the wrong conditions, omits a condition it needed, or silently hands over something neither party intended. Nobody notices during the pleasant signing ceremony. Everybody notices when the edge case arrives: the empty collection, the null input, the request that comes in at one second past midnight on a timezone boundary, the user who submits a form field containing a single apostrophe.

A code diff is a contract between the author and the rest of the system. It promises: "I will do X when called. I will not do Y. I will release what I acquire. I will tell you when something goes wrong." Correctness review is the job of reading that contract against what it promises — not against how you would have written it, not against whether you like the variable names, not against the abstract ideal of perfect architecture. Against the stated purpose. Against the edges where the promise breaks.

The reason correctness comes first is not because design and style don't matter — they do, and later rungs cover them in depth. Correctness comes first because a beautifully designed system that silently gives the wrong answer, drops errors, or leaks resources is worse than an ugly one that works. You can refactor later. You cannot un-ship a production incident.

The other reason it comes first is focus. Reviewing for correctness and reviewing for design simultaneously creates a kind of review blur — you end up half-examining everything and fully examining nothing. Correctness review is a lens, and for this rung you wear only that lens.

---

## What's Actually Happening

### Start from the stated purpose

Every PR should arrive with a description. Before reading a single line of code, read the description carefully and reduce it to one sentence: what does this change claim to do?

If there is no description, that is information too — stop, ask for one, or write your best reconstruction and verify it in your review comment. A diff without a purpose statement is a contract with the signature page torn off. You can still review it, but you'll be working harder than you should, and you are more likely to miss something because you have no authoritative statement to check the code against.

Once you have the purpose statement, your first correctness question is: does the code actually do this? Not roughly, not in spirit — precisely. If the description says "validates that the discount percentage is between 0 and 100 inclusive," does the code enforce both bounds, with the correct operators, for the correct data type? If it says "sends an email when a subscription expires," does it send exactly one email per expiration, or could it send zero, or two?

The second correctness question is the one authors most often forget to ask themselves: does the code only do this? Side effects that are not in the description are often bugs. A function that "fetches user preferences" should not be modifying a cache in a way that affects downstream calls. A "read-only" endpoint that silently logs every access to a billing audit table might be exactly what was intended — or it might be a surprise. You cannot know without the stated purpose as a reference point.

### Trace the main path the way the program executes, not diff order

This is the most important mechanical skill in correctness review, and it is the one most reviewers skip.

A diff is presented as a set of hunks in file order, or sometimes in the arbitrary order your diff tool chooses to surface them. That order has almost nothing to do with how the code actually runs. If you read a diff purely in the order it appears on screen, you are reading a parts list, not a machine. You will miss the interaction between the early validation and the late transformation. You will miss the loop that was introduced in one hunk and the break condition that was modified in another.

Trace the execution path instead. Find the entry point: the function that gets called, the route handler that fires, the event that triggers the process. Follow it. When it calls a helper, follow that helper. When it branches, ask which branch matters for the stated purpose and follow that one. When it returns, ask what the caller does with the value. Go end to end at least once on the main path before you look at anything else.

This is not the same as reading every function in the diff. Some functions in the diff may be utilities that are called from many places; they matter, but they matter in the context of how the main path calls them, with the specific values the main path passes. Some functions in the diff may be dead code paths for this change; they still deserve a glance, but they are not the main path.

The practical technique: open a scratch buffer or a piece of paper and literally write the call chain. `handleCheckout → validateCart → applyDiscount → chargePayment → sendConfirmation`. Now read the diff in that order, not hunk order. You will catch things you would otherwise miss.

### Hunt at the boundaries

Correctness does not die in the middle of the happy path. It dies at the edges. Every time you trace a call, ask what happens at the extremes of the input space.

**Empty collection.** The loop runs zero times — is the result of zero iterations correct? An average of an empty slice is often a divide-by-zero. A "find the minimum" over an empty list often returns a nonsense sentinel value that propagates silently.

**Null or missing value.** What happens if an optional field is absent? What happens if a database lookup returns nothing? The difference between "this can never be null here" (a local assumption the author has in their head) and "this is guaranteed by the type system or an earlier explicit check" (a structural guarantee the code actually provides) is the difference between a bug waiting to happen and a bug that cannot happen.

**Maximum value.** Integer overflow is the textbook case, but the real world is full of subtler versions: a pagination offset that overflows into negative territory, a timeout that wraps around, an index that reaches the last element and then increments one more time. Off-by-one errors cluster here.

**Huge input.** Does a loop over "all the users" still work when there are ten million users? Does a string operation that's fine for a hundred characters still work for a megabyte? You are not being asked to do full performance analysis — you are asking whether the code is structurally capable of handling real-world scale, or whether it has a quiet assumption that inputs are small.

**Hostile input.** What does an attacker send? A string of maximum length plus one. A negative number where only positive numbers make sense. A carefully crafted input that contains characters that have special meaning in the target context. This is a preview of rung 7, but even at the novice level, the correctness question is simple: has the author considered what a non-cooperative caller sends, or did they only think about cooperative callers?

The goal of hunting edges is not to find every possible edge — that would take infinite time. The goal is to develop the instinct of asking the edge question at each call site and each data structure access, so that you catch the ones the author forgot.

### Classic on-the-page defects

These are the bugs that appear over and over, in every language, in every codebase. Training your eye to spot them is a skill that compounds.

**Off-by-one.** A loop that should process elements 0 through N-1 uses `<= N`. A slice that should exclude the last element uses the wrong endpoint. A "last N days" query uses `>` instead of `>=`. Off-by-one errors are almost always invisible at the point where they are written — the author's mental model said "up to and including" and the code said "up to but not including" and both felt the same in the moment. Reading slowly, out loud if necessary, is often the only way to catch them.

```javascript
// "last 7 days" but excludes anything exactly 7 days old
const recent = orders.filter(o => o.daysAgo < 7); // should be <= 7
```

**Swallowed error.** The function returns an error. The caller ignores it, or logs it and continues as if it succeeded, or catches it in a broad exception handler that also catches things that are not errors. Swallowed errors cause a special class of bugs: the failure happened silently, the system continued in a degraded state, and the symptom appears far downstream in a way that is very hard to trace back to the original cause.

```javascript
try {
  await chargeCard(order);
} catch (err) {
  console.log(err); // swallowed: caller believes the payment succeeded
}
```

**Resource opened but not closed on failure.** A file is opened, then some processing happens, then the file is closed. But if the processing throws an exception, the close never runs. The file descriptor leaks. This pattern is so common that most modern languages have a structured answer for it (Python's `with`, Go's `defer`, Java's try-with-resources, Rust's `Drop`) — but the pattern still appears in code that doesn't use those constructs, and even in code that does use them incorrectly.

```python
f = open(path)
data = process(f)  # if process() raises, f.close() never runs
f.close()
```

**Inverted condition.** The guard that was supposed to let valid requests through is written backwards and lets invalid requests through. The error check that was supposed to catch failures succeeds on failures and fails on successes. These are often the hardest bugs to spot because the surrounding code looks completely normal — the condition is inverted, not missing.

```javascript
// Inverted: banned users pass the guard, everyone else is rejected
if (user.isBanned) {
  return next();
}
return reject();
```

**Missing await.** In async codebases, forgetting an `await` (or its equivalent in whatever async model the language uses) means the code proceeds with a promise or future rather than the resolved value. The function may appear to succeed while actually doing nothing useful, or it may crash in a way that looks unrelated to the missing await. This one is worth scanning for explicitly in every async diff you review.

```javascript
async function handleCheckout(order) {
  chargePayment(order); // missing await: resolves later, order confirms first
  return sendConfirmation(order);
}
```

None of these defects require architectural knowledge to spot. They require slow, careful reading and the habit of asking "what does this actually do?" rather than "what does this look like it does?"

### The tests: don't approve because tests exist

This is where many novice reviewers stop being reviewers and start being approvers. Tests exist. Tests pass. Ship it.

The correct question is not "are there tests?" The correct question is "would these tests fail if the code were wrong?"

A test that asserts `result != null` would pass even if the result is the wrong value. A test that asserts the happy path would pass even if every edge case is broken. A test of an untouched code path does not tell you anything about the code that was changed. A test that mocks out the very thing it's supposed to be testing proves only that the mock works correctly.

When you read tests in a correctness review, read them as contracts in the same way you read the implementation. For each test, ask: what specific behavior does this test guarantee? Does that behavior match a correctness claim in the description? If the implementation were wrong in the way I'm worried about, would this test catch it?

Mentally execute tricky logic. If a test sets up state, calls a function, and asserts a result, trace through the function with the test's inputs in your head. Sometimes you will realize the assertion is trivially true regardless of the implementation — a tautological test. Sometimes you will realize the test would pass for a subtly different reason than the one the author intended.

When the logic is complex enough that mental execution is unreliable, pull the branch and run it. This is not a failure of review skill — it is a recognition that some code is better verified by execution than by inspection. The review standard is correctness confidence, not review speed.

Watch specifically for tests that assert the wrong thing. A common pattern: a function is supposed to return a list sorted in ascending order. The test asserts that the first element is the smallest, which passes. But if the sort were broken and returned the list in descending order, the test would still pass for a list whose first element happened to be the smallest anyway. The test doesn't actually test the thing it claims to test.

### The load-bearing distinction: this is wrong vs not how I'd do it

This distinction is the difference between a reviewer who makes a team faster and one who makes it slower.

"This is wrong" means: under a real, nameable circumstance, this code produces an incorrect result, propagates an error it should catch, leaks a resource, silently does nothing, or violates a contract the system depends on. It is a correctness claim. It requires a specific scenario — "if the user submits an empty cart, line 47 will divide by zero."

"Not how I'd do it" means: given the same constraints, I would have made a different choice. Different variable name. Different loop style. Different data structure. Extracted into a helper rather than inlined. The code as written is correct — it does the right thing under all the inputs that matter — but it doesn't match my preference or my prior pattern.

The reason this distinction is load-bearing is not that preferences are wrong to have or wrong to share. They are worth sharing, and rung 4 covers how to share them in a way that helps the team rather than slowing it down. The reason it's load-bearing in correctness review is that conflating them destroys trust.

When you say "this is wrong" and you mean "not how I'd do it," the author hears a correctness complaint, checks their code carefully, finds that it's actually correct, and wonders whether you know what you're talking about. They start to distrust your correctness comments — which are the most important ones — because they've learned that your correctness flag sometimes just means "different from my taste." The next time you say "this is wrong" and mean it, they're less likely to take it seriously.

The exercise is simple: before you write any correctness comment, force yourself to name the scenario. "If X, then Y happens, which is wrong because Z." If you cannot name the scenario, you do not have a correctness comment. You have a preference. Mark it accordingly, or save it for rung 4.

There is a gray zone: code that is technically correct today but brittle in a way that is very likely to cause a correctness failure when the adjacent code changes. "This works now because `users` is always non-empty by the time we reach line 34, but that assumption isn't enforced anywhere — if someone changes the upstream code, this will silently produce wrong output." That is a legitimate correctness-adjacent concern. Name it as such: "This is correct now, but it relies on an assumption that isn't enforced. Consider adding an explicit guard." That is honest and useful.

---

## The Workflow (copy this)

This is the sequence to follow for every correctness review. Do not skip steps. Do not reorder them.

1. **Read the description and reduce it to one sentence.** What does this change claim to do? Write it down. If there is no description, write your reconstruction and include it in your opening comment so the author can correct it.

2. **Scan the diff for scope before reading any code.** What files changed? What is the rough shape of the change — new function, modification to existing logic, refactor, new tests? This takes sixty seconds and prevents you from getting lost when you start reading.

3. **Find the entry point and trace the main path in execution order.** Write the call chain on paper or in a scratch buffer. Follow the code the way the program follows it, not the way the diff presents it. Go end to end. Verify that the main path, followed to completion, does what the description says it does.

4. **Walk the edges at each call site and data access.** At each place where data enters or is transformed, ask: what if it's empty? What if it's null? What if it's the maximum valid value? What if it's one past the maximum? What if it's hostile? Note every edge that the code does not handle.

5. **Scan for classic on-the-page defects.** Off-by-one. Swallowed error. Resource opened but not closed on failure. Inverted condition. Missing await. You are pattern-matching at this step, not tracing execution.

6. **Read the tests as contracts.** For each test, ask: what behavior does this guarantee? Would it fail if the code were wrong in the way I'm worried about? Flag trivially-true assertions, tests of untouched paths, and missing edge coverage. If logic is complex, pull and run.

7. **Write your correctness comments.** Each comment must name: the specific line or block, the scenario under which it fails, and what the correct behavior should be. Keep these separate from preferences. If you have preferences too, note them but do not label them as correctness issues.

8. **Make your verdict explicit.** Approve if you are satisfied the code is correct under all inputs that matter. Request changes if there is a real correctness issue. Do not leave the review in an ambiguous state.

---

## Produce the Artifact

Copy this checklist into your review notes for every diff you review. Fill it out before writing a single comment. It is your insurance against the most common correctness misses.

```
## Correctness Review Checklist

### Purpose match
- [ ] I reduced the description to one sentence: ________________________________
- [ ] The code does what the description says it does
- [ ] The code does ONLY what the description says (no unintended side effects)

### Main path
- [ ] I traced execution order (not diff order): ________________________________
- [ ] The main path runs start to finish and produces the correct result
- [ ] Every branch on the main path has been accounted for

### Edge cases
- [ ] Empty collection / zero-length input: handled correctly? ___________________
- [ ] Null / missing / absent value: handled correctly? __________________________
- [ ] Maximum valid value: handled correctly? ___________________________________
- [ ] Input of one past maximum: handled correctly? _____________________________
- [ ] Hostile / adversarial input: considered? __________________________________

### Error paths
- [ ] Every error return / exception is caught or intentionally propagated
- [ ] No errors are swallowed silently
- [ ] Caller handles error returns from this code correctly

### Resource management
- [ ] Every resource opened is closed, including on failure paths
- [ ] No file descriptors, connections, or locks that can leak

### Tests
- [ ] Tests exist for the behavior described
- [ ] Each test would FAIL if the code were wrong
- [ ] No trivially-true assertions
- [ ] Edge cases from above are covered (or I've noted which are missing)

### Distinction check
- [ ] Every comment I plan to write names a specific scenario
- [ ] I have separated correctness issues from preferences
```

---

## Pitfalls

**Pitfall 1: Reviewing diff order as execution order**

The tell: you read top to bottom through the diff, finish, and write comments — but you described a problem in the helper function without checking how the main path calls it, or you missed that the validation in hunk three is actually the guard for the logic in hunk one.

Fix: before reading any code in detail, find the entry point and write the call chain. Read the diff in call-chain order, not file order. Keep a physical scratch buffer for this — it takes three minutes and prevents the most common miss.

---

**Pitfall 2: Trusting that tests exist without reading them**

The tell: you look at the tests section of the diff, see that new tests were added, and feel a sense of comfort without reading what they actually assert. Your review notes say "tests added — good."

Fix: read every assertion. For each one, ask the adversarial question: could this assertion pass even if the code were wrong in the way I'm worried about? A single tautological assertion should make you slow down and read more carefully, not just flag the one assertion and move on.

---

**Pitfall 3: Cosmetic-first reviewing**

The tell: the first five comments you write are about variable names, formatting, or style. You have not yet written a single comment about correctness. The author resolves your cosmetic comments and re-requests review; you approve without having ever checked whether the logic is sound.

Fix: hold all cosmetic comments until after you have finished the correctness pass. Write them last, after you have confirmed the code is correct. Better yet, hold cosmetic comments for a separate, clearly-labeled pass. Correctness is the first job. Everything else comes after.

---

**Pitfall 4: Vague "this seems off" comments instead of named scenarios**

The tell: your comment says "I'm not sure this handles all the cases" or "this looks like it might have an issue" or "is this correct?" without specifying what case, what issue, or what correctness claim you're questioning.

Fix: force yourself to complete the sentence: "If [specific input or scenario], this code will [specific wrong behavior], because [specific reason]." If you cannot complete the sentence, you do not yet have a correctness comment. Do more tracing, or ask a clarifying question rather than issuing a vague warning.

---

**Pitfall 5: Raising preference as correctness**

The tell: you write a correctness comment about the choice to use a `for` loop instead of a `map`, or the decision to use an early return instead of a nested condition, or the name of an intermediate variable — all of which are correct implementations, just not the ones you would have chosen.

Fix: apply the scenario test before every comment. "If X, then Y happens, which is wrong." If your concern cannot be reduced to that form, it is not a correctness concern. Label it as a preference or suggestion, or save it for after the correctness issues are resolved. This protects your credibility: when you say "this is wrong," people will know you mean it.

---

**Pitfall 6: Assuming the happy path is the only path**

The tell: you trace the main path successfully, confirm it produces the right result, and approve the PR. You did not ask what happens when the database is unavailable, when the network call times out, when the user sends a payload that is missing a required field, or when the service is called twice concurrently with the same ID.

Fix: after tracing the happy path, explicitly ask "what are the failure modes?" Write them down. The main path is your baseline. The failure modes are where correctness review earns its value.

---

## Terms Used

- **Correctness**: The property of code that it does what it is intended to do — returns the right output for the given input, handles errors appropriately, and does not produce unintended side effects. Correctness is always relative to a stated purpose.

- **Edge case**: An input or condition at the boundary of the expected input space — empty, null, maximum, minimum, or adversarially constructed — where code is especially likely to behave incorrectly. Most production bugs live in edge cases, not on the happy path.

- **Off-by-one**: A class of defect in which a loop bound, index, or range is wrong by exactly one — iterating one time too many, accessing the element one past the end, or excluding an element that should be included. Off-by-one errors are extremely common and often invisible to authors because they feel correct during writing.

- **Error path**: The execution branch taken when something goes wrong — a function returns an error, an exception is thrown, a network call fails. Error paths are distinct from the happy path and require explicit review; they are where swallowed errors and resource leaks most often appear.

- **Resource leak**: A defect in which a resource — file descriptor, database connection, network socket, lock — is acquired but not released, either because cleanup code is missing entirely or because an unexpected failure path bypasses the cleanup.

- **Test coverage vs test efficacy**: Test coverage measures whether tests execute a given line or branch. Test efficacy measures whether tests would actually fail if the code under test were wrong. A test can achieve high coverage while having low efficacy — it executes the code but asserts the wrong thing, or asserts something trivially true.

- **Happy path**: The execution path for a well-formed, cooperative input — the case where everything goes as expected and no errors occur. The happy path is the path authors think about most carefully and test most thoroughly; it is also the path least likely to contain bugs.

- **Hunk**: A contiguous block of changed lines in a diff, typically preceded by a `@@` header showing the line range. Hunks appear in file order, not in execution order, and reviewing them in hunk order is one of the most common correctness review mistakes.

- **Idempotence** (preview): The property of an operation that it produces the same result whether it is called once or many times — relevant to correctness when reviewing operations that might be retried or called concurrently. Covered in depth at rung 7.

---

## Going Deeper

**Read:** Take a PR that was merged to your main branch in the last month — one you did not author. Read it cold, using the workflow in this lesson. Write a correctness checklist. What would you have caught? What did the original reviewers catch? What did everyone miss?

**Practice:** The wrong-vs-preference split is hard to internalize without deliberate practice. After your next real review, go back through every comment you wrote and classify each one: is this a correctness issue (I can name a scenario where it fails), a preference (I would have done it differently, but it's correct), or something else (a question, a suggestion)? Notice the ratio. For most reviewers early in this practice, the ratio of preferences-labeled-as-correctness is surprisingly high.

**Practice:** Write five correctness comments about a real or imagined function, each one naming a specific scenario. Then try to write five preference comments about the same function. Notice how the format differs: correctness comments have a "if X then Y" structure; preference comments have an "I would have..." structure. Training your fingers to reach for the right format before you think too hard about which category it is will make you a faster and more trustworthy reviewer.

**Bridge to Rung 4:** Now that you can find correctness issues, the next question is how to communicate them — and how to communicate everything that is not a correctness issue — in a way that is honest about their weight. A blocker buried after three nits gets missed. A nit labeled as a blocker destroys trust. Rung 4 introduces the severity labeling system that makes your review comments legible: nits, questions, suggestions, and blockers, each with its own format and its own expectation for how the author responds. Once you can separate what is wrong from what is merely different, you are ready to communicate that separation explicitly.
