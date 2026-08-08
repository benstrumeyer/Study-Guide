# Lesson 6 — Manual vs. Automated: Spending the Effort Where It Pays

> **The question is never "should we automate?" — it's "does automating this check pay for itself over the life of the feature?"**

**Tier:** Intermediate  ·  **Lesson handle:** A real feature's checks split into automate vs. keep-manual with per-item justification tied to frequency × stability × stakes, plus one check people want automated that should stay manual and one manual ritual that should be automated.

---

## Intuition

Picture a large office building. The fire marshal walks through every Monday morning. She opens closets, tests exit signs, checks that the stairwell doors close properly, notices that someone has propped a fire door open with a chair and that a new contractor has left paint cans in the hallway. She is looking for whatever is actually there, not for what a sensor was pre-wired to detect. She brings judgment. She adapts. She notices the new hazard nobody anticipated.

Now picture the smoke detectors in the ceiling. They run every second of every day, in every room, while the marshal is asleep at home. They don't get tired. They don't decide to skip the third-floor kitchen because the coffee smells good. They fire identically at 3am on a Tuesday as they do at 2pm on a Friday. And they are excellent — as long as smoke rises to them. But they only detect smoke. They will not notice that the new kitchen renovation accidentally blocked the sprinkler heads. They will not flag the expired extinguisher in the maintenance closet. They respond to what they were designed to respond to, and nothing else.

This is the whole lesson. Automated checks are smoke detectors: tireless, consistent, fast, cheap per-run once installed, and exactly as smart as whoever wired them. Human testers are fire marshals: expensive per-visit, slower, but capable of noticing anything at all, including the thing nobody thought to check. The discipline of QA at the intermediate level is knowing which checks belong on the ceiling and which require a marshal, and making that call based on economics, not religion.

---

## What's Actually Happening

### Automation's actual superpower is regression, not discovery

There is a persistent and damaging myth in software teams: "if we automate all our tests, we will catch all our bugs." This is wrong in a precise way. An automated check proves that the behavior you encoded is still happening. It does not — cannot — discover behavior you did not think to encode.

When you write an automated check, you are crystallizing your current understanding of what the system should do. You capture: "given these inputs, this output should appear." Every subsequent run asks the same question and checks the same answer. That is enormously valuable for regression: confirming that a change to the payment module did not accidentally break the address form you touched three months ago. The check runs in seconds, on every pull request, at no marginal cost once it exists.

But the bug that automation catches is a bug you already knew about in theory — you wrote the expectation. The bug that kills you in production is the one nobody anticipated. A user flows through a checkout with a gift card balance that happens to exactly cover the total, triggering a divide-by-zero in the gift-card-remainder calculation that nobody ever tested because nobody imagined the remainder could be zero. An automated suite of five hundred checks, none of which encode that edge case, will pass with green lights while the bug ships.

This is not an argument against automation. It is an argument for clarity about what automation is for. Automation is a ratchet on known-good behavior. Humans are the source of new knowledge about where the ratchet should grip.

### What to automate

The rule of thumb is: automate when the check is **stable, repetitive, and high-stakes enough to justify the investment**.

**Core user flows that must not regress.** Login, checkout, user creation, data save-and-load, authentication tokens expiring and refreshing. These flows are touched by nearly every change (because they touch foundational plumbing), they run every day in production, and a failure is felt immediately by everyone. A regression suite covering these flows pays for itself in days if the team ships frequently.

```javascript
test("login: valid credentials reach the dashboard", async ({ page }) => {
  await page.goto("/login");
  await page.fill("#email", "alice@example.com");
  await page.fill("#password", "SecurePass1!");
  await page.click("text=Log In");
  await expect(page).toHaveURL("/dashboard");
});
```
*A stable, high-frequency flow like this is exactly what the automation investment pays off on.*

**Calculations and contracts that must not drift.** Tax calculations, pricing rules, data transformations, API response shapes, database migrations, mathematical functions. These have no ambiguity: the output is either correct or it isn't. There is no judgment call. Automating a unit check against "the tax rate for a Louisiana purchase with $47.00 subtotal should be $3.85" gives you a permanent safety net that runs in milliseconds.

**Repetitive confirming checks.** If you find yourself checking the same thing manually every sprint because it is adjacent to frequently-changed code, automate it. The signal is: "I have checked this exact thing more than four times and it has not changed." Your time is now the limiting factor, not the check's complexity.

**Boring confirmations on stable UI.** A settings page that has not changed in six months, whose fields are well-defined, whose validation rules are documented — this is automation territory. Not because it is interesting, but because a human checking it is pure waste.

### What to keep human

**Exploratory testing.** By definition, you cannot automate a test for something you have not thought of yet. Exploratory sessions (covered in Rung 4) produce new knowledge. They surface the unanticipated. They require a human who can recognize that something feels wrong even without a specified failure mode. Automating exploratory testing is a category error: it becomes a scripted manual pass executed by a machine, which produces neither the coverage of automation nor the insight of exploration.

**Usability and visual judgment.** "The button is present" is automatable. "The button is where users expect to find it and its label makes sense" is not. A screenshot comparison tool can tell you that two pixels moved. It cannot tell you that the new onboarding flow is confusing because the first screen asks for payment information before explaining what the product does. Humans make meaning from interfaces. Machines check coordinates and colors.

**One-off verification.** A new feature ships for the first time. You want to verify, once, that it behaves correctly in production. This is not a case for automation: you will run the check once, and the cost of writing and maintaining an automated check exceeds the cost of a ten-minute manual walk-through. After the feature stabilizes and begins to be regression-tested, you can revisit.

**Specifications that are still changing.** This is the most underappreciated trap in automation. If a feature's behavior is actively being debated — the product manager is still deciding what error message should appear, the designer is rethinking the flow, the business logic is pending legal review — automating it means you are encoding a requirement that will be wrong next week. You will then spend time updating the automated check to match the new spec, and the week after, and the week after. You are now paying full maintenance cost to track a moving target. The economic calculation flips: the check costs more to maintain than to run manually.

### The economic frame: this is an investment decision

Every automated check is a small capital expenditure. You pay the setup cost up front — writing the test, wiring it into the pipeline, ensuring it runs reliably, fixing the inevitable early flakiness. Then you pay ongoing maintenance cost forever: when the UI changes slightly and locators break, when test data drifts, when a dependency is updated and the test needs adjustment. These costs are real and they compound. A large, poorly-maintained automated suite can consume more engineer time in maintenance than it saves in manual testing. This is not hypothetical; it happens to teams that automate indiscriminately.

The return on that investment is: every future manual run you avoid. If a check would cost thirty minutes of manual effort each sprint, and the team ships every two weeks, that is one hour per month of avoided cost. An automated check with a two-hour setup cost pays back in two months. One with a twelve-hour setup cost (complex integration, tricky test data, flaky environment) takes a year to pay back — if the feature is still stable by then.

The decision rule, made explicit: **estimated future runs × manual cost per run > setup cost + (estimated lifetime in years × annual maintenance cost)**. You will not run this formula with real numbers most of the time. But holding it in your head keeps you honest. For a check you will run twice and then the feature will change, the math almost never closes. For a check you will run every day for the next three years, it almost always closes.

Stated as a spectrum rather than a binary:

| Signal | Direction |
|---|---|
| Run every PR, every day | Strong automate signal |
| Run once per quarter | Strong manual or skip signal |
| Behavior stable for months | Strong automate signal |
| Spec changes weekly | Strong manual signal |
| Failure = data loss or security breach | Strong automate signal (and more) |
| Failure = cosmetic, low severity | Lean manual or skip |
| Check requires human judgment | Human only |
| Check is pure assertion of known fact | Automate |

### Frequency × stability × stakes: the three-factor lens

You can reduce the whole framework to three questions:

**Frequency:** How often does this check need to run? A check that needs to run on every pull request, multiple times a day, across a team of ten developers, runs roughly five hundred times a month. Even a fifteen-minute manual check at that cadence is a full-time job. Automate it. A check that runs once before a quarterly release runs four times a year; a one-hour manual pass costs four hours a year — probably less than the automation investment plus maintenance.

**Stability:** How likely is the underlying behavior to change? Stable behavior amortizes the automation cost over many runs. Volatile behavior re-incurs the setup cost every time you rewrite the check to match the new spec. The interaction between frequency and stability is important: a highly-frequent check against a volatile spec is the worst of both worlds — you're paying both the automation cost and the continuous rewrite cost.

**Stakes:** What is the blast radius of a miss? A check protecting a payment flow in a product processing thousands of transactions per day has enormous stakes: a regression there means real money lost, real users harmed, real urgency to find and fix. That stakes level justifies significant automation investment and ongoing maintenance. A check protecting a cosmetic formatting preference in an admin-only settings panel has low stakes: a regression is embarrassing but not damaging, and a human will likely notice it during the next manual pass anyway.

### The classic mistake: expecting automation to discover bugs

Teams that invest heavily in automation sometimes develop a false sense of coverage. "We have eight hundred automated checks, we're good." But those eight hundred checks only assert eight hundred things the team thought to encode. The surface of a real application — its data states, its user flows, its browser edge cases, its network conditions, its timing-dependent behaviors — is vastly larger than what any test suite covers.

This manifests as: the automated suite passes, the release ships, and users immediately find a bug that nobody wrote a check for. The team is confused: how did this escape? It escaped because automation is not a net; it is a fence. It only stops what you aimed it at.

The implication is not "automate more checks." It is "maintain a human testing practice alongside your automation." The smoke detectors do not replace the fire marshal's walk. They free up her time to do more walks, to go deeper, to notice the things sensors cannot detect. A healthy QA practice pairs both.

### The split is not permanent

A decision to keep a check manual today is not a lifetime commitment. As a feature stabilizes — the spec firms up, the UI stops changing, the team's understanding of the behavior matures — it may become worth automating. Conversely, a check that was automated when the spec was stable may become a maintenance burden when the feature is actively being reworked, and temporarily demoting it to a manual checklist is a legitimate choice.

The automate-vs-manual split is a living document, not a one-time architectural decision. Reviewing it when features are refactored, when the team's velocity changes, or when the maintenance cost of the suite is visibly impacting throughput is part of healthy QA practice.

---

## The Workflow (copy this)

This workflow produces the artifact: a decision table for a real feature's checks.

**Step 1: List every check you currently run (or plan to run) for the feature.**

Do not pre-sort or pre-judge. Just enumerate. For a typical intermediate-complexity feature (say, a user profile editing page), this list might include: can open edit form, can save a valid name, name field rejects empty value, name field rejects value over max length, email field validates format, email field rejects duplicates, successful save shows confirmation message, failed save shows error message, page layout looks correct on mobile, page layout looks correct on desktop, keyboard navigation through the form works, screen reader announces field labels correctly, changes persist after page reload, concurrent edits from two sessions behave correctly.

Write them all down. Every check you have ever done manually, every check you imagine running, every regression you have ever caught on this feature.

**Step 2: Score each check on three dimensions.**

Use a simple H/M/L (High/Medium/Low) rating for each of: Frequency (how often does this check need to run?), Stability (how unlikely is this check's target behavior to change?), and Stakes (what is the blast radius of missing a regression here?).

You do not need a precise formula. You need honest gut-level assessments based on your knowledge of the product and team. "This runs every PR, the behavior hasn't changed in a year, and a failure here means users can't log in" is HHH. "We check this once per quarter, the design team changes it constantly, and a failure just looks slightly off" is LLH.

**Step 3: Apply the decision rule.**

HHH → automate, full stop.
HHM or HMH → strong automate candidate; consider setup cost.
MHH → good automate candidate if setup is straightforward.
LLL → consider dropping the check entirely; it's testing nothing important.
Anything with low stability → lean manual until spec stabilizes.
Anything requiring judgment (usability, visual, accessibility semantics) → keep human regardless of other scores.

**Step 4: For each check, write a one-sentence justification.**

This is the discipline. "We automate login because it runs on every PR, has been stable for eight months, and a regression blocks all users" is a justification. "We keep mobile layout review manual because our design team ships visual changes every sprint and a pixel-diff tool would produce false positives constantly" is a justification. Vague declarations ("we automate everything we can") are not.

The justification forces you to be honest about cases where the answer is uncomfortable. If you find yourself unable to justify automating something except "it feels like we should," that's a signal to re-examine the frequency/stability/stakes scores.

**Step 5: Flag the two instructive edge cases.**

Identify one check that stakeholders want automated but should stay manual. Common examples: accessibility semantics (a tool can check presence of aria-label but not whether the label makes sense to a screen reader user), first-pass UX review of a new feature (the feature just shipped; run it manually once, then decide), a check against a spec that the product manager updated last week.

Identify one manual ritual that should be automated. Common examples: a checklist someone runs manually before every release to confirm that the login flow still works — the same five steps, every time, taking twenty minutes — which runs fifty times a year and has been stable for two years.

**Step 6: Review the table as a team.**

The exercise surfaces disagreements about stability, stakes, and what counts as "runs frequently." Those disagreements are more valuable than the table itself. When the senior engineer says "that check is stable" and the product manager says "we change that behavior every quarter," you have found a gap in shared understanding that affects every planning conversation about that feature.

---

## Produce the Artifact

```
Feature: [Name]
Date: [YYYY-MM-DD]
Reviewer(s): [Names]

| # | Check Description | Frequency | Stability | Stakes | Decision | Justification |
|---|---|---|---|---|---|---|
| 1 | [check] | H/M/L | H/M/L | H/M/L | AUTOMATE / MANUAL / DROP | [one sentence] |
| 2 | ... | | | | | |
| ... | | | | | | |

--- Edge case 1: Check to keep manual (despite automation pressure) ---
Check: [description]
Why it should stay manual: [reason tied to judgment / volatility / one-off nature]

--- Edge case 2: Manual ritual to automate ---
Check: [description]
Current manual cost: [how often × how long]
Why now: [frequency × stability × stakes calculation]
Automation approach: [unit check / integration check / smoke test / other]

--- Notes ---
[Any checks flagged for re-evaluation when spec stabilizes / feature matures]
```

Fill in every row with an actual justification. A table where the justification column says "TBD" is not done. The justification is the artifact.

---

## Pitfalls

**Pitfall 1: The automate-everything dogma.**
The tell: a team that treats automation as inherently virtuous and manual testing as a failure mode. Symptoms include a large suite with high maintenance burden, engineers spending significant time updating tests to match spec changes rather than finding bugs, and a growing gap between "tests pass" and "software works."
Fix: reframe automation as an investment with a return. Ask "does this check pay for itself?" not "is this check automated?" Some checks belong in the human column; that is not a failing.

**Pitfall 2: The just-test-it-by-hand dogma.**
The tell: a team that mistrusts automation ("tests are always lying to us") and has no regression suite. Each release involves a large manual testing cycle that repeats the same checks. Regressions that were caught last month are caught again next month, after shipping.
Fix: start with the highest-frequency, highest-stability, highest-stakes checks. Pick three. Automate those three. The goal is not coverage; it is reducing the repetitive manual burden on the most certain checks, freeing human attention for less certain ones.

**Pitfall 3: Ignoring maintenance cost.**
The tell: a team proud of its large automated suite that is nonetheless always behind on "fixing flaky tests." Engineers say things like "the test is probably fine, it fails sometimes but usually passes." Flaky tests are maintenance cost made visible. A suite where ten percent of tests require regular babysitting is consuming significant ongoing engineering time.
Fix: count the cost. Track time spent maintaining tests over a quarter. If that number exceeds the time the tests are saving, the economics have flipped. Prune, rewrite, or demote the expensive tests.

**Pitfall 4: Automating volatile specs.**
The tell: a team that writes automated checks for features under active development and then spends one to two hours per sprint updating those checks to match spec changes. The engineer who wrote the checks is now a test maintenance function rather than a testing function.
Fix: establish a stability threshold before automating. A feature that shipped last week, whose spec is still being refined, is not ready for automation. Wait until the behavior has been stable for at least two or three sprints, then automate. Manual coverage in the interim is not a failure; it is the economically correct choice.

**Pitfall 5: Expecting automation to discover bugs.**
The tell: a team that has reduced or eliminated manual testing sessions because "the automated suite has us covered," and then is surprised when bugs escape to production that the suite did not catch.
Fix: keep the fire marshal walking. Maintain a cadence of exploratory testing, usability review, and human sign-off on each release. The automated suite handles regression; humans handle discovery. Neither replaces the other.

**Pitfall 6: Never revisiting the split.**
The tell: decisions about automate-vs-manual that were made eighteen months ago are still governing the current approach, even though several features have stabilized, team velocity has changed, and some automated checks cover behavior that was deleted.
Fix: schedule a brief quarterly review of the automation split. Ask: which manual checks have become stable enough to automate? Which automated checks are covering dead code or changed specs? Which automated checks are failing more than they're catching? The split is a living document.

---

## Terms Used

- **Regression:** When a change to one part of the codebase breaks behavior that was previously working. The central threat that automation defends against.

- **Regression suite:** The collection of automated checks whose primary purpose is detecting regressions — confirming that yesterday's known-good behavior still holds today.

- **Automated check:** A machine-executable assertion that a specific input produces a specific output or behavior. Runs without human involvement, in a pipeline, at any frequency.

- **Test automation:** The practice and tooling of building and running automated checks. Broader than a single check — encompasses the strategy, tooling choices, and maintenance practices.

- **Flaky test (flakiness):** An automated check that sometimes passes and sometimes fails without any change to the code being tested. Often caused by timing issues, test data dependencies, or environmental instability. Represents ongoing maintenance cost.

- **Maintenance cost:** The ongoing engineering time required to keep automated checks functioning as the codebase, dependencies, and specifications change.

- **Exploratory testing:** Human-driven, charter-guided testing aimed at discovering unanticipated problems. Characterized by judgment, adaptation, and curiosity rather than scripted assertion.

- **Smoke test:** A lightweight set of checks covering the most critical, surface-level behaviors of a system. Designed to answer "is the application basically functional?" quickly and cheaply.

- **Manual pass:** A structured, human-executed review of a feature or set of behaviors using documented test cases or a checklist.

- **Blast radius:** The scope of harm caused if a given defect is not caught — how many users are affected, how severely, and how quickly.

- **Stability (of a spec):** How unlikely the behavior being tested is to change in the near future. High stability = the spec has been fixed for an extended period. Low stability = behavior is actively being revised.

- **Frequency (of a check):** How often the check needs to run in practice — per commit, per PR, per sprint, per release, per quarter.

- **Stakes:** The severity of consequence if the check misses a regression. A payment flow has high stakes. A cosmetic formatting preference has low stakes.

- **Pipeline:** The automated sequence of steps (build, lint, test, deploy) that runs when code is changed. Automated checks live in the pipeline.

- **Defect:** An instance of software behavior that diverges from the expected behavior — a bug.

- **Usability testing:** Human-conducted evaluation of whether a product is understandable, learnable, and efficient to use. Cannot be automated because it requires interpreting human behavior and perception.

- **Risk-based testing:** Allocating testing effort in proportion to the likelihood and impact of failure in each area — the topic of Rung 7.

- **Shift-left:** Moving quality practices earlier in the development lifecycle — writing checks before or during development rather than after.

- **Acceptance criteria:** The conditions that must be true for a feature to be considered complete. Automated checks often encode acceptance criteria.

- **Quality gate:** A defined threshold that must be passed before a piece of software moves to the next stage — for example, "all automated checks must pass before merging."

- **Cycle time:** The elapsed time from when work begins to when it is delivered. Automation typically reduces cycle time by catching regressions early.

---

## Going Deeper

**Read:** Any introductory material on the test pyramid or the testing trophy concept will reinforce the intuition about where different check types live. The economic argument for automation (amortizing up-front cost over future runs) is well-articulated in foundational agile and XP literature. James Bach's writing on exploratory testing and the distinction between scripted and unscripted testing is worth seeking out.

**Practice:** Take a feature you currently work on or test manually. Write down every check you have ever run on it. Score each one. See whether your instincts about what to automate hold up when you score them explicitly. Notice which items you feel pressured to automate but cannot justify on frequency/stability/stakes grounds.

**Practice:** Look at your current automated suite (if one exists). Find the three tests that have failed most often in the last six months for reasons unrelated to actual bugs — flaky failures, maintenance breaks, environment issues. Calculate the actual time spent on them. Compare that to the manual effort they would represent if run manually at the same cadence. The answer is often surprising.

**Bridge to Rung 7:** This lesson allocates effort check-by-check, one feature at a time. Rung 7 scales the same logic up to a whole release. Instead of asking "should I automate this check?" you ask "where in this application should I concentrate my finite QA effort — human and machine — given that I cannot test everything?" The answer is risk-based strategy: mapping the application into areas by likelihood of failure × impact of failure, and concentrating coverage accordingly. The frequency × stability × stakes lens you developed here becomes the risk = likelihood × impact lens there. The habit of making and justifying allocation decisions, built in this lesson, is the foundation everything in Rung 7 stands on.
