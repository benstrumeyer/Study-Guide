# Debugging and Judgment Under Uncertainty

> **The core mental move**: debugging is the scientific method on a stack trace — observe, hypothesize, design the cheapest experiment that could falsify the hypothesis, run it, update. And surrounding it: the judgment to know when you understand enough to act, and when good enough is genuinely enough.

**Tier:** Master  ·  **Lesson handle:** Take a bug you recently fixed (or a live one). Reconstruct it as an explicit hypothesis chain: symptom → candidate explanations → the experiment that ruled each in or out → root cause. Identify the single observation that localized it fastest, and what you could have instrumented up front to find it sooner.

---

## Intuition

Everything in this guide so far has been about building well. This rung is about the other half of the job, the half that consumes more hours than writing code ever does: figuring out why something that *should* work *doesn't* — often in a system far too large to hold in your head, under time pressure, with a manager asking for an ETA.

The difference between a slow debugger and a fast one is almost never raw intelligence. It's *method*. The slow debugger reads code more or less at random, makes a change that "might fix it," runs it, and when the symptom persists, makes another change — a random walk through the codebase, hoping to stumble onto the fix. The fast debugger treats the bug as a *scientific problem*: the misbehavior is a phenomenon, and the goal is to find the theory (the root cause) that explains it, by forming hypotheses and ruling them out with evidence. They spend more time *thinking* and *narrowing* before they touch code, and they reach the answer faster because each step eliminates whole regions of possibility instead of poking at one spot.

And wrapped around the mechanics is the thing that most distinguishes a master engineer: *judgment*. Knowing when a problem is understood well enough to fix versus when you're about to "fix" something you don't understand (and create two new bugs). Knowing when to stop investigating because further certainty isn't worth its cost. Knowing when good enough is the right answer. This rung is mechanics plus that judgment.

---

## What's Actually Happening

### Debugging is hypothesis falsification

The scientific method maps almost exactly onto debugging:
1. **Observe** the symptom precisely. Not "it's broken" but "requests to `/checkout` return 500 *only* for orders with more than 10 items, *only* in production, starting Tuesday." Precision in the observation is half the work — every qualifier (only >10 items, only prod, since Tuesday) is a clue that eliminates possibilities.
2. **Hypothesize** explanations that would *account for the whole observation*. A good hypothesis explains all the qualifiers: "a query that's fine for small orders times out past some row count" explains the item-count threshold and why it's prod-only (more data).
3. **Predict & experiment**: derive something that must be true if the hypothesis holds, and test it as cheaply as possible. The best experiment is the one that *most evenly splits* the remaining possibilities — maximally informative whichever way it goes.
4. **Update**: the result confirms or kills the hypothesis. Either way you've learned; a *falsified* hypothesis is progress because it removes a region of the search space.

```mermaid
flowchart TD
    A["Observe symptom precisely"] --> B["Hypothesize an explanation<br/>that accounts for every qualifier"]
    B --> C["Design the cheapest experiment<br/>that could falsify it"]
    C --> D["Run the experiment"]
    D --> E{"Hypothesis holds?"}
    E -->|"No, falsified"| B
    E -->|"Yes"| F["Root cause found,<br/>tell the causal story"]
```
*The debugging loop: each falsified hypothesis narrows the search space until one survives.*

The discipline is to make each step explicit, especially under pressure when the temptation is to skip to "just try changing this."

### Localize before you read

The biggest lever is *localization* — narrowing *where* the fault must be before reading code in detail. You don't debug a 100,000-line system by reading it; you bisect it. Techniques:
- **Binary search the space.** Does the bad value exist at the midpoint of the pipeline? If yes, the fault is upstream of there; if no, downstream. Each check halves the search space. `git bisect` applies the same idea to *time*: binary-search the commit history to find the change that introduced the bug — often the single fastest way to localize, because it tells you *what changed*.
- **Reason from the symptom's structure.** The qualifiers localize for free: "only in production" points at config/data/scale differences, not logic (which is identical in dev). "Since Tuesday" points at what deployed Tuesday. "Only orders >10 items" points at something that scales with item count. Reading the symptom carefully often localizes better than reading code.
- **Trust the evidence over your assumptions.** The fault is usually in the place you're *sure* is fine — because if you'd suspected it, you'd have checked it. "It can't be the cache" is exactly where to look when everything else is ruled out.

### Reproduce, then reduce

A bug you can reliably reproduce is most of the way to solved; a bug you can't reproduce is a research project. Invest in reproduction first — find the exact inputs/conditions that trigger it. Then *reduce*: strip the reproduction to the minimal case that still fails (remove inputs, components, steps until it stops failing, then add the last one back). The minimal reproduction often makes the cause obvious, and it's also the regression test you'll write afterward (Rung 7). A bug without a reproduction is also a bug you can't *prove* you fixed.

### Never fix what you don't understand

The cardinal sin of debugging is making the symptom go away without understanding *why*. You add a null check and the crash stops — but if you don't know why the value was null, you've likely hidden the real bug, which will resurface elsewhere, transformed and harder to find. "The symptom disappeared" is not "the bug is fixed." A real fix requires a causal story: *this* produced *that*, and my change breaks that causal chain. If you can't tell the story, you're patching, not fixing — and patches on misunderstood systems are how small bugs become incidents. (This is Chesterton's fence again: don't remove or paper over something until you understand its role.)

### Observability: debugging is a design-time decision

How debuggable a system is in production is mostly determined *before* the bug, by how observable you made it. Logs (what happened), metrics (how much/how often), and traces (the path of one request across services) are the instruments that let you infer internal state from outside — which is the only way to debug a system you can't attach a debugger to. The masters instrument *as they build*: structured logs at decisions, metrics on the things that matter, traces across boundaries, and crucially, enough context (request ids, user ids) to correlate. The payoff is that when a bug appears, the evidence to localize it already exists, instead of requiring a deploy to add logging and a wait for it to recur. "What could I have instrumented up front to find this faster?" (the handle's last question) is how you compound debugging skill into the system itself.

### Judgment: enough certainty, and good enough

The surrounding skill is knowing how much rigor a given situation warrants — because certainty has a cost and isn't always worth it:
- **When to stop investigating.** If you've localized a bug to a subsystem, the fix is clear and safe, and full root-cause certainty would take another day — sometimes shipping the well-understood fix and moving on is correct, *if* the residual uncertainty is low-risk. Other times (data corruption, security, money) you do not stop until you're certain. The judgment is reading which situation you're in.
- **When good enough is right.** Not every system needs five-nines reliability, exhaustive tests, or a perfect abstraction. A prototype validating an idea, an internal tool with three users, a feature you might delete next month — these warrant *less* rigor, and over-investing in them is its own failure (the inverse of cutting corners on a payments system). Mature engineers *calibrate effort to stakes*: they harden what must be hardened and deliberately leave good-enough what can be good-enough, and they can defend both calls.
- **Defending the call without dogma.** The capstone is being able to walk a skeptical peer through *why* this rigor level fits this situation — "this is a two-way door on an internal tool, so I shipped the simple fix and logged the residual risk" — holding the position under pressure without either caving to "do it perfectly" reflexes or hiding behind "ship it" shortcuts.

---

## The Workflow (copy this)

**Step 1: Sharpen the observation.** Write the symptom with every qualifier: what exactly fails, for which inputs, in which environment, since when. Each qualifier is a clue.

**Step 2: Reproduce, then reduce.** Get a reliable trigger; strip it to the minimal failing case. If you can't reproduce, your first job is making it reproducible (more logging, the exact prod data/config).

**Step 3: Localize before reading.** Use the qualifiers, binary search across the pipeline, and `git bisect` across time to narrow *where* the fault is. Halve the space with each step; don't read code until you've cornered it.

**Step 4: Hypothesize explicitly.** State a hypothesis that explains the *whole* observation. Design the cheapest experiment that would *falsify* it — ideally one that splits the remaining possibilities in half.

**Step 5: Confirm the causal story.** Before fixing, be able to say "X caused Y because Z." If you can't tell that story, keep investigating — don't patch a symptom you don't understand.

**Step 6: Fix, prove, and harden.** Make the fix, prove it with the minimal reproduction (now a regression test), and add the instrumentation that would have found it faster next time.

**Step 7: Calibrate.** Match the depth of all of the above to the stakes. High-risk (money, data, security): full certainty. Low-risk, reversible: a well-understood fix may be enough — and say so explicitly.

---

## Produce the Artifact

The artifact is a **debugging post-mortem as a hypothesis chain**. Worked example.

**Symptom (sharpened):** `/checkout` returns 500 *only* for carts with >10 distinct items, *only* in production, *starting after Tuesday's 14:00 deploy*. Small carts always work; staging never fails.

**Candidate hypotheses (each must explain all three qualifiers):**
1. *A code bug in checkout logic.* — Weak: logic is identical in staging, which never fails. The "prod-only" qualifier argues against pure logic.
2. *A query that degrades with item count.* — Explains the >10-items threshold and prod-only (prod has far more rows, so a missing index bites past a row-count threshold). Strong.
3. *Tuesday's deploy introduced it.* — The "since Tuesday" qualifier; needs cross-referencing with #2.

**Experiments (cheapest, most-splitting first):**
- *`git bisect` / check Tuesday's deploy diff.* Cheapest possible — just read what shipped. Result: Tuesday's deploy added a `JOIN` to load per-item discount rules in the checkout query. This *confirms #3 and #2 simultaneously* and largely kills #1. One observation, two hypotheses resolved — this was the fastest localizer.
- *Run the new query against prod-scale data with >10 items, with `EXPLAIN`.* Prediction if #2 holds: a sequential scan / timeout past some row count. Result: confirmed — the new join hits an unindexed column; cost explodes once the per-item fan-out crosses ~10 items against the production-sized table.

**Root cause (the causal story):** Tuesday's join added a lookup on an unindexed `discount_rules.item_id`. In staging (tiny table) the scan is instant; in production (millions of rows) the scan time grows with the number of joined items, so carts past ~10 items exceed the request timeout and 500. *X (unindexed join shipped Tuesday) caused Y (500s) for Z (large carts on the large prod table).*

**Fix, proof, hardening:** add the index; prove with the minimal reproduction (a >10-item cart against prod-scale data, now green) which becomes a regression test; add a slow-query metric/alert so the next index regression is caught by instrumentation before users hit it.

**Fastest localizer:** reading *what deployed Tuesday* — the "since Tuesday" qualifier pointed straight at a small diff. **What would've found it sooner:** a query-performance metric in prod (the slow query was observable the moment it shipped; nothing was watching).

**Calibration note:** this touched revenue (checkout down), so full root-cause certainty was warranted before calling it fixed — not a "ship a guess" situation.

---

## Pitfalls

### Pitfall 1: The random walk

Making semi-random changes hoping one fixes it, with no hypothesis. The fix: stop editing; form an explicit hypothesis and design an experiment before touching code.

### Pitfall 2: Fixing the symptom, not the cause

Making the error disappear without a causal story hides the real bug to resurface later. The fix: require "X caused Y because Z" before any fix; if you can't say it, keep digging.

### Pitfall 3: Ignoring the qualifiers

Treating "only in prod" or "only large inputs" as noise instead of the biggest clues. The fix: every qualifier eliminates possibilities — mine them before reading code.

### Pitfall 4: Debugging without reproduction

Chasing a bug you can't trigger reliably means you can't test hypotheses *or* prove the fix. The fix: invest in a reliable, minimal reproduction first.

### Pitfall 5: Trusting assumptions over evidence

"It can't be that" is where bugs hide. The fix: when the usual suspects are cleared, look hardest at what you're *sure* is fine.

### Pitfall 6: Mis-calibrated rigor

Either over-investigating a low-stakes reversible bug or under-investigating a high-stakes one. The fix: explicitly match depth to stakes and reversibility, and state which regime you're in.

### Pitfall 7: No observability until it's too late

Discovering at incident time that nothing was logged or measured. The fix: instrument as you build; ask "how would I debug this in prod?" before shipping.

---

## Terms Used

- **Hypothesis-driven debugging** — treating a bug as a phenomenon to explain, ruling out hypotheses with the cheapest falsifying experiments.
- **Localization** — narrowing where the fault must be (across code or time) before detailed reading; halving the space each step.
- **`git bisect`** — binary search over commit history to find the change that introduced a bug.
- **Reproduction / reduction** — reliably triggering a bug, then stripping it to the minimal failing case.
- **Root cause** — the underlying defect whose removal prevents recurrence; backed by a causal story.
- **Observability** — the degree to which internal state can be inferred from outputs (logs, metrics, traces); set at design time.
- **Calibration of rigor** — matching investigative/engineering effort to the stakes and reversibility of the situation.
- **Good enough** — the judgment that further investment wouldn't change the decision or materially reduce risk.

---

## Going Deeper

**What to read next:**

- David Agans, *Debugging: The 9 Indispensable Rules* — a short, practical, language-agnostic field guide ("understand the system," "make it fail," "quit thinking and look," "divide and conquer"). The best single book on the mechanics.
- Julia Evans' debugging zines and blog (jvns.ca) — superb, concrete writing on real debugging and the tools (strace, tcpdump, etc.) that make systems observable.
- Charity Majors on observability ("Observability — a 3-year retrospective," honeycomb.io) — the modern case for instrumenting systems so they're debuggable in production.

**Practice:**

For your next non-trivial bug, write the hypothesis chain *as you go* — symptom, hypotheses, experiment, result — in a scratch file. It feels slow for the first three bugs and then becomes how you think, and it doubles as the post-mortem. Afterward, always ask the two compounding questions: what localized it fastest, and what instrumentation would have found it sooner?

**Closing the ladder:**

These ten rungs are one skill viewed from ten angles: managing the distance between a human mind and a system too big to hold in it. Names and locality (R1) and abstraction (R2) shrink that distance; boundaries (R3) and complexity discipline (R4) keep it from growing; contracts (R5), failure design (R6), and tests (R7) make the system trustworthy at its seams; refactoring (R8) and judicious patterns (R9) keep it changeable; and debugging with judgment (R10) is how you cope when, inevitably, the distance wins anyway. Master engineers aren't the ones who never face that distance — they're the ones who've spent their whole craft minimizing it on purpose.
