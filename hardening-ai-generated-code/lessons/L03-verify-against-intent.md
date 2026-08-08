# Rung 3 — Verify Against Intent — Does It Do What You Asked, and Only That

> **Reading tells you what the code says. This rung asks whether that's what you wanted — and whether it quietly does more.**

**Tier:** Novice  ·  **Lesson handle:** Take a real generated change, write the one-sentence statement of what it should do, list what it ACTUALLY does including unrequested side effects, then exercise it on at least five inputs the prompt didn't obviously cover — with at least one defect or drift you found by running rather than reading.

---

## Intuition

You hire a contractor to build a deck. You come home and there's a deck. It looks fine. Boards are level, the railing is solid, the stain matches the house. You pay the invoice.

Three weeks later you notice the contractor also rerouted a drainage pipe that was in the way, and didn't tell you, and didn't do it to code. Nobody asked for that. It wasn't in the estimate. It was a byproduct of them solving the problem they thought you had, and it was invisible until the ground around your foundation started staying wet.

That's the gap this rung lives in. The model optimizes to satisfy the surface of your prompt, not your intent — and the two are not the same thing, even when the output looks confident and complete. You asked it to "validate the email and save the user." It did. It also lowercased the name field nobody asked to normalize, swallowed the database error into a log line instead of surfacing it, and returned success on a duplicate insert because the catch block was written to be forgiving. All of that is plausible. None of it was requested. You will not find any of it by reading the diff and nodding along, because the diff reads clean — every line does something reasonable-looking. You only find it by holding the code up against a precise statement of what you actually asked for and checking both directions: does it do that, and does it do *only* that.

Rung 2 taught you to read for correctness — trace the path, hunt the edges, don't trust tests that exist without reading them. This rung asks a question one level up, and it's a question specific to generated code in a way it usually isn't for human PRs: with a human author, the reviewer and the requester are different people, so the requester's intent gets checked almost automatically, in the PR description, in the standup, in the Slack thread arguing about scope. With generated code, you are frequently both the author and the reviewer — you wrote the prompt, the model wrote the code, and nobody else is in the loop to ask "wait, is this what you meant?" You have to manufacture that outside perspective on purpose, because nothing else is going to supply it.

Notice, too, that "verify against intent" has two halves, and most people only ever check one. The first half — does it do what I asked — feels natural, because it's the same instinct as checking a receipt against an order. The second half — does it do *only* that — has no equivalent instinct, because nothing in ordinary experience trains you to go looking for a favor you didn't ask for. That asymmetry is exactly why this rung exists as its own step rather than folding into correctness review: the missing half is the one nobody checks by default, and it's the one that produces the silent scope creep, the quietly-added side effect, the "helpful" behavior that becomes a liability the moment someone downstream depends on it without knowing it was never a real requirement.

---

## What's Actually Happening

### State intent before you judge anything

Before you read a single line of the diff, write one sentence: what is this change supposed to do? Not "improve the signup flow" — that's a vibe, not a contract. "Validate that the submitted email is a syntactically valid address and, if so, insert a new user row; reject and return an error otherwise." That sentence is your reference point for everything that follows. Every subsequent judgment — is this line correct, is this side effect acceptable, did the model finish the job — gets checked against that sentence, not against whether the code looks like something a competent person would write.

If you can't compress your intent into one sentence, that's a signal you didn't have a precise ask in the first place, and the model filled the ambiguity with its own assumptions. That's worth noticing now, not after you've shipped it.

### Check the positive half: does it do what you asked, entirely

This includes the parts you implied but didn't spell out. If you said "validate the email," did you mean reject empty strings? Reject strings with no `@`? Reject strings that are technically RFC-valid but obviously fake (`a@a`)? The model made a choice about where that line falls, and it made it silently. Read the validation logic and ask, specifically, what class of input it accepts and rejects — then compare that to what you actually needed, not what you literally typed.

This is also where partial completion hides. A model asked to "add retry logic with exponential backoff" might add the retry loop but skip the cap on total attempts, or add backoff but forget jitter, or handle the retry but not reset state between attempts. Each of those is a case where the code does *some* of what you asked, in a way that looks finished. Verifying against intent means checking the whole sentence, not just the headline noun.

### Check the negative half: does it do ONLY that

This is the half most reviewers skip, because it requires looking for things that aren't advertised anywhere. Read every line of the diff and ask, for each one: is this necessary to satisfy the stated intent, or is it something extra? Extra things are not automatically bad — sometimes a model adds a genuinely useful guard you'd have wanted anyway. But you need to *notice* it and make a decision about it, rather than let it ride in silently.

Common unrequested extras: normalizing or reformatting data nobody asked to normalize, adding logging that writes PII to a log stream, expanding the scope of an update ("save the user" turns into "save the user and touch their `updated_at` on every related record"), loosening or tightening a permission check as a side effect of refactoring the function it lived in, or catching an error more broadly than the one you were worried about and silently absorbing failures you needed to see.

```javascript
// asked for: "validate the email and save the user"
async function saveUser(input) {
  if (!isValidEmail(input.email)) throw new Error("invalid email");
  const name = input.name.toLowerCase(); // unrequested: normalizes the name
  try {
    await db.insertUser({ ...input, name });
  } catch (err) {
    console.log(err); // unrequested: swallows the DB error instead of surfacing it
    return { success: true }; // unrequested: reports success on failure
  }
}
```

*Every extra line here is individually plausible; none of them were asked for, and the diff reads clean.*

### Run it, adversarially — reading is not enough

Generated code is frequently correct on the exact example implied by your prompt and wrong just outside it, because the model pattern-matched the common case and stopped there. This is different from tracing the happy path in your head, which is a reading exercise. You need to actually execute the code against inputs the prompt didn't obviously cover: the empty input, the null, the boundary value, the duplicate submission, the concurrent call, the malformed payload, the input that's technically valid but weird (a name that's just emoji, a quantity of zero, a date in the future). Watch what the code *actually does*, not what it appears to promise by looking clean.

Where the logic is nontrivial — branching, async ordering, anything stateful — don't trust your own mental trace either. Add a probe, step through it, or write a throwaway script that calls the function directly. Code that reads correct and runs wrong is exactly the profile of generated code: it's fluent, it's well-formatted, and it was never actually executed by anything with judgment before it landed in your diff.

### Watch for intent drift across a long generation

On short generations, the model's output usually stays anchored to what you asked. On long ones — several helper functions deep, a chain of "now also handle X" follow-ups — the output can drift. It starts on-target and, a few functions in, quietly starts solving an adjacent problem instead of the one you posed. A function named `validateAndSave` that started as a straightforward guard-then-insert might, three iterations later, have grown a caching layer, a notification side effect, and a subtly different validation rule than the one you specified at the start — none of it flagged, because each individual step looked like a reasonable continuation of the last.

The fix isn't to distrust every long generation from scratch. It's to re-state your one-sentence intent periodically and re-check the *whole* function against it, not just the newest diff — because drift compounds silently and the diff view only ever shows you the delta, not the accumulated distance from where you started.

### Distinguish "wrong" from "not what I asked, but fine"

Not every deviation from your literal prompt is a defect. Sometimes the model makes a reasonable judgment call in an area you genuinely didn't specify, and that judgment call is fine — maybe even better than what you'd have written. The discipline here isn't "reject anything not explicitly requested." It's "notice everything not explicitly requested, and make a conscious decision about each one." The failure mode this rung guards against is the *silent* pass — the unrequested behavior slipping through unnoticed, not the deliberate acceptance of a reasonable addition.

A useful test: if this extra behavior surprised the next engineer who reads the code — or surprised you, three months from now, debugging a downstream issue caused by it — that's a signal it needed a conscious decision, even if the decision ends up being "keep it, it's fine, and now it's documented." The problem was never that the model added something extra. The problem is when nobody ever noticed it was extra.

---

## The Workflow (copy this)

1. **Write the one-sentence intent statement before reading the code.** Precise enough that you could check any line of the diff against it and get a yes/no answer.

2. **Read the diff once, straight through, without judging yet.** You're building a map of what the code actually does, not evaluating it.

3. **List every behavior the code exhibits**, not just the ones tied to your intent sentence. Include side effects, logging, error handling, formatting changes — everything.

4. **Sort that list into two piles: matches intent, and doesn't.** For the "doesn't" pile, further sort into "harmless extra I'm fine with" and "unrequested scope I need to fix or flag."

5. **Check the positive half in full**, including the implied parts of your ask that you didn't spell out explicitly. Don't let "it validates emails" pass without asking what counts as valid.

6. **Design at least five adversarial inputs the prompt didn't obviously cover** — empty, null, boundary, duplicate, hostile/malformed — before you run anything.

7. **Actually run the code against those five inputs and record the observed behavior.** Not what you expect it to do — what it does.

8. **If the generation was long or multi-step, re-check the whole function against your original intent sentence**, not just the latest diff. Look for drift, not just local correctness.

9. **Write down every defect or drift you found**, and separate "code is wrong" from "code does something I didn't ask for but is acceptable." Fix the former; make a deliberate call on the latter.

---

## Produce the Artifact

```
## Verify-Against-Intent Log

### Intent (one sentence, written BEFORE judging the code)
_______________________________________________________________

### What the code ACTUALLY does (full behavior list, from reading)
- [ ] Behavior 1: ___________________  → matches intent? Y/N
- [ ] Behavior 2: ___________________  → matches intent? Y/N
- [ ] Behavior 3: ___________________  → matches intent? Y/N
- [ ] (continue for every distinct behavior, including side effects)

### Unrequested extras found
- Extra 1: ___________ → harmless / needs fix / needs flag to author-self
- Extra 2: ___________ → harmless / needs fix / needs flag to author-self

### Adversarial inputs run (minimum 5, at least one NOT covered by the prompt)
| Input                  | Expected (per intent) | Observed | Match? |
|-------------------------|------------------------|----------|--------|
| empty / zero-length     |                        |          |        |
| null / missing          |                        |          |        |
| boundary value           |                        |          |        |
| duplicate / repeat call  |                        |          |        |
| malformed / hostile      |                        |          |        |

### Drift check (only for multi-step / long generations)
- [ ] Re-read the WHOLE function against the original intent sentence, not just the newest diff
- [ ] Drift found: ___________________  / none found

### Verdict
- [ ] Does what was asked (whole thing, including implied edges)
- [ ] Does ONLY what was asked (all extras accounted for and accepted)
- [ ] At least one defect or drift found by RUNNING, not just reading: ___________
```

---

## Pitfalls

**Pitfall 1: Judging the code before writing the intent sentence**

The tell: you start reading the diff, form an impression ("this looks reasonable"), and only afterward try to articulate what it was supposed to do — at which point your intent statement quietly bends to match whatever the code already does.

Fix: write the sentence first, on its own, before you look at the implementation. If you can't write it without peeking at the code, that's a signal your original ask was underspecified — fix the ask, don't retrofit the intent.

---

**Pitfall 2: Checking only the positive half**

The tell: you confirm the code does what you asked and stop there. You never asked "and does it do anything else?" — so a normalization step, an extra log line, or a broadened scope rides through unexamined.

Fix: make listing every behavior (not just the requested one) a mandatory step, separate from checking whether the requested behavior is present. Two passes, not one.

---

**Pitfall 3: Trusting that it "looks done" instead of running it**

The tell: the code reads cleanly, has sensible names, handles the case in your head that matches the prompt — so you approve without executing anything.

Fix: treat reading and running as two separate, both-mandatory steps. Design the five adversarial inputs before you look at how confident the code looks — confidence in the reading is not evidence of correctness in the running.

---

**Pitfall 4: Only testing the inputs the prompt obviously implied**

The tell: your "adversarial" inputs turn out to be minor variations of the exact example in your prompt — you tested a valid email and an invalid email, both of which the model clearly optimized for, and called it verified.

Fix: deliberately pick inputs the prompt did NOT gesture at — concurrency, duplicates, malformed-but-technically-parseable data, zero and negative and very large values. If your test list could have been guessed from the prompt text alone, it isn't adversarial.

---

**Pitfall 5: Missing drift across a long, iterative generation**

The tell: you reviewed each incremental diff as it came and each one looked like a reasonable next step, but you never went back and checked the accumulated function against your very first intent statement — and three iterations in, it's solving a different problem than the one you started with.

Fix: on any multi-step generation, periodically re-read the whole artifact against the original one-sentence intent, not just the latest delta. Drift is invisible in diffs; it's only visible against the original goal.

---

**Pitfall 6: Treating every unrequested extra as automatically acceptable OR automatically a bug**

The tell: either you wave off every extra behavior with "eh, it's probably fine," or you reflexively rip out anything you didn't explicitly ask for, including genuinely reasonable additions.

Fix: force a conscious decision on every item in the "extras" pile — harmless-and-fine, needs a fix, or needs a flag — rather than defaulting to blanket acceptance or blanket rejection. The goal is deliberate judgment, not a reflex in either direction.

---

## Terms Used

- **Intent statement**: A single precise sentence describing what a change is supposed to do, written before judging the implementation. The reference point every subsequent check is measured against.

- **Positive verification**: Confirming the code does everything the stated intent requires, including the implied parts of the ask that weren't spelled out explicitly.

- **Negative verification**: Confirming the code does *only* what the stated intent requires — surfacing unrequested side effects, scope expansion, or behavior changes that weren't asked for.

- **Unrequested extra**: A behavior present in generated code that wasn't part of the stated intent. Not automatically a defect — but it must be noticed and consciously accepted or rejected, not silently allowed to pass.

- **Intent drift**: The tendency of a long or multi-step generation to gradually solve a problem adjacent to, but subtly different from, the one originally posed — each individual step looking reasonable while the cumulative distance from the original ask grows unnoticed.

- **Adversarial input**: A test input deliberately chosen because the prompt did not obviously anticipate it — empty, null, boundary, duplicate, concurrent, or malformed — used to surface behavior the model didn't optimize for.

- **Pattern-matched correctness**: The tendency of generated code to be correct on the example implied by the prompt and wrong just outside it, because the model weighted the common case heavily and the edge case lightly or not at all.

- **Author-reviewer collapse**: The condition, unique to working with generated code, where the same person who wrote the prompt also reviews the output — removing the natural check a second human reviewer would normally provide, and requiring the reviewer to deliberately manufacture that outside perspective.

---

## Going Deeper

**Read:** Pull a real piece of generated code you accepted recently — from this week if possible, while you can still remember what you actually asked for. Write the one-sentence intent statement cold, without looking at the code. Then do the full behavior list. See how many unrequested extras turn up that you didn't notice the first time.

**Practice:** Take a generated change with any nontrivial branching or async logic. Design five adversarial inputs before you run anything, then actually execute the code against each one and record the observed behavior next to what you expected. Do this even when you're confident the code is correct — the point of the exercise is calibrating how often your confidence is wrong, not confirming that it's usually right.

**Bridge to Rung 4:** Verifying against intent assumes the code you're checking is at least built out of real, existing pieces — real functions, real libraries, real APIs that exist and behave as documented. Rung 4, "Hallucinations and the Dependency Surface," breaks that assumption: it covers the class of defect where the model fabricates an API that doesn't exist, imports a package that was never published (or worse, one that a malicious actor registered anticipating the hallucination), or calls a real library at the wrong version with the wrong signature. You can verify intent perfectly and still ship a supply-chain risk if you never checked whether the dependency surface itself is real.
