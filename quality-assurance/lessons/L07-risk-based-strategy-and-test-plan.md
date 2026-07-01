# L07 — Risk-Based Quality Strategy and the Test Plan

> **You have finite time and infinite surface area**: the only rational move is to guard the vault harder than the supply closet.

**Tier:** Advanced  ·  **Lesson handle:** A one-page test plan for a real release: scope/out-of-scope, risk-ranked areas with approach (automated/manual/exploratory), environments and data, entry/exit criteria, top-three risks with mitigations, and one consciously light-touched area.

---

## Intuition

Imagine a bank. The building has a vault that holds millions of dollars, a back office with personnel files, a break room with a coffee maker, and a utility closet full of cleaning supplies. The security director has a fixed budget: eight cameras, three guards, two locks that require dual keys. Where does she deploy them?

She doesn't split them evenly. She puts the dual-key lock on the vault. She puts two guards near the vault during business hours. She runs a camera on the server room. She puts a single lock on the back office. The break room gets nothing. The supply closet gets nothing. If someone steals a bag of coffee, that's annoying. If someone alters account balances, the bank fails. The security director doesn't treat all space as equal because all space is not equal.

Risk-based quality strategy is that security director's logic applied to software. You have a fixed budget of QA time, automation runway, and human attention. You're going to allocate it unevenly — on purpose, defensibly, and in writing. You're going to guard the vault: the payment flow, the data migration that runs once and is hard to reverse, the authentication boundary, the integration with a third-party system whose behavior you don't fully control, the gnarly multi-branch business rule that took six months to get right and lives in one engineer's head. And you're going to let the supply closet mostly fend for itself: the stable read-only help page, the about screen, the color picker that hasn't changed in two years and whose bugs are cosmetic.

The test plan is the document that makes this allocation visible, debatable, and revisable. It is not a ceremony. It is not a deliverable you produce so your manager can file it away. It is a living hypothesis about where the dangerous bugs live and what you're going to do about it. When the hypothesis turns out to be wrong — and it will, in small ways, every release — you update it.

---

## What's Actually Happening

### Risk Is a Product, Not a Single Axis

The formula is simple: **risk = likelihood of failure × impact of failure**. Both factors matter. High likelihood with low impact is a nuisance. Low likelihood with catastrophic impact is a horror film waiting to happen. The interesting cases are always in the tension between them.

Likelihood is driven by a handful of signals: how much churn (new or modified code)? how complex is the logic (many branches, many inputs)? how well-understood is the spec (was it written clearly, or was it four Slack messages and a shrug)? does this area have a history of bugs? is the code touched by multiple people who may have conflicting mental models? how many external dependencies does it lean on?

Impact is driven by different signals: what does the user lose if this fails? money, data, access, or just inconvenience? how many users does this surface touch? is the failure loud and immediate or silent and cumulative? can it be reversed — is there a rollback path, an undo, a data restore — or is the damage permanent? can the user find a workaround? would a failure here make the news, create a legal liability, or simply annoy one user on a rarely-used settings screen?

You combine these signals qualitatively — a 3x3 matrix of High/Medium/Low is usually enough for a single release. You're not computing a precise number. You're making a defensible argument about relative priority.

### Mapping the Product: Where Dangerous Bugs Live

Before you can rank areas by risk you have to name them. A useful exercise: list every distinct surface or behavior in this release. Then mark each with a risk trigger.

Common risk triggers that should push an area toward high:

**Money path.** Any code that handles payments, billing, subscriptions, refunds, credits, or pricing calculations. Bugs here are felt immediately, generate support tickets, and may have legal consequences. Even a small rounding error compounded over many transactions is a serious problem.

**Data migration.** Any code that transforms or moves existing data — a schema migration, an import, a backfill, a format conversion. These often run once, are hard to roll back cleanly, and can corrupt data silently. A bug that surfaces a week after the migration ran, when the backup window has passed, is a crisis.

**Auth and authz boundary.** Authentication (who are you) and authorization (what are you allowed to do). Bugs here don't just affect individual users — they can expose one user's data to another, allow privilege escalation, or lock legitimate users out. The blast radius can be very large even if the likelihood feels low.

**Unowned or poorly understood integration.** A third-party API you call, a legacy service you depend on but no one on your team fully understands, a webhook that fires from a system outside your control. These are risky because your tests can only simulate what you know about that system's behavior, and the system can change without warning.

**Gnarly multi-branch business rule.** The code that implements a complex discount structure, a tiered permission model, a multi-step workflow with many edge conditions. These are risky because they're hard to spec completely, easy to misread, and usually have interactions between branches that even the author didn't fully anticipate.

**New code touching old code.** The intersection of fresh work and legacy code is a classic bug neighborhood. The new author doesn't know all the invariants the old code assumed. The old code may rely on side effects that the new code accidentally disrupts. This is where integration bugs live.

**Stable backwaters, by contrast.** The help documentation page. The user avatar upload that hasn't changed in eighteen months and whose only failure mode is a minor visual glitch. The currency formatter that has passing unit tests and hasn't been touched. These can be light-touched — not ignored, but given a quick smoke test rather than deep exploratory attention.

### Allocating Effort: Depth Where It Matters

Once you have a rough risk ranking, you assign an approach to each area. The three tools are scripted/automated testing, structured manual testing, and exploratory testing. They're not interchangeable.

**Deep automation** is well-spent on the payment flow, the auth boundary, and the gnarly business rule — precisely because these areas are high-risk, and automation lets you run them every single build without human cost. But this only works if the behavior is well-specified and stable enough that tests won't need constant rewriting.

**Structured manual testing** — running a specific test case list — is useful when the spec is clear but the code is new and you want a deliberate first-pass confirmation before trusting automation to cover the regression.

**Exploratory testing** — charter-driven, time-boxed, adversarial — is best spent on the areas where the danger is precisely that you don't know what shape the bugs take. The data migration. The complex multi-branch rule. The new integration. These are areas where your scripted tests will miss things not because the tests are bad, but because you couldn't know what to test for when you wrote them.

**Light touch** — a smoke test, maybe a quick happy-path manual run — is the conscious allocation for stable low-risk areas. Saying "we're doing less here on purpose" is not laziness. It's the same reasoning the security director used about the coffee maker. If a colleague pushes back — "shouldn't we test everything equally?" — you have a defensible answer: the cost of a thorough pass here, times the probability of finding something serious, times the impact if we do find something, is lower than any other investment we could make with that same hour. That's the math.

### The Test Plan as a Working Document

The test plan captures this reasoning in a form others can read, challenge, and revise. It has six parts.

**Scope.** What is in. Which features, flows, surfaces, or behaviors are being validated in this release. Scoped tightly enough to be actionable.

**Out-of-scope.** What is explicitly not being tested, and why. This is the most frequently skipped section, and the most valuable one. Unstated scope is where escaped bugs hide — someone assumes it was covered, someone else assumes it was excluded, and no one explicitly decided. Writing out-of-scope forces that decision into the open. If a bug escapes from something you put explicitly out-of-scope, at least you made a deliberate choice. If it escapes from something that was just never mentioned, that's a process failure.

**Approach per area.** For each area in scope, a brief statement of what kind of testing you're doing and roughly how much depth. "Payment flow — automated integration tests + manual session on edge cases (partial refund, retry on failure)." "Help center page — quick smoke test, no dedicated pass." This is where your risk ranking drives real decisions.

**Environments and test data.** Which environment are tests running in? Staging? A dedicated QA environment? Production-like synthetic data? Real anonymized data? Is the environment stable and controlled, or shared and noisy? If tests require specific data states (an account with an outstanding balance, a user mid-subscription-cycle), how is that data set up and by whom? Vague environment plans are a common source of wasted effort — hours spent debugging a "failure" that turned out to be a misconfigured staging environment.

**Entry criteria.** What must be true before testing starts? Usually: a deployable build exists, the environment is stable, the relevant code is merged and visible to QA. Entry criteria prevent the situation where a tester starts a three-hour session only to discover the build they're testing against is broken at the start-up screen.

**Exit criteria.** What must be true before you call this release tested? "All gating defects resolved or accepted" is a criterion. "All P1/P2 bugs fixed or explicitly deferred with owner sign-off" is a criterion. "Critical flows pass end-to-end on staging" is a criterion. "Exploratory session completed for data migration area" is a criterion. Vague exit criteria — "all testing done," "QA approved" — are worse than useless because they put no pressure on real outcomes and make retrospective analysis impossible.

**Known risks and mitigations.** The top two or three things that could make this plan fail. "Staging environment is shared with another team's release and may be unstable — mitigation: confirm environment freeze with the other team lead before testing starts." "Test data for legacy account types is hard to generate — mitigation: DBA creates a data fixture by Monday." These aren't defects; they're plan-level threats. Naming them means someone is responsible for tracking them.

### The Plan Is a Hypothesis — Revise It

You write the plan before you test. You are making predictions about where the bugs are. Those predictions are educated, but they're still predictions.

As you test, evidence arrives. You do your exploratory session on the data migration area and find nothing. You run a quick smoke test on the help page and find three visual glitches. This is information. If a supposedly low-risk area keeps yielding bugs — more than one in a short pass — that's a signal to re-weight it. The plan should be updated. Not because you were incompetent to start with, but because the hypothesis was wrong and you now have data.

A plan that is never revised after being written is a plan that stopped being useful on day two. The value isn't in the document existing. The value is in the team's shared understanding of priorities, and that understanding has to track reality.

---

## The Workflow (copy this)

**Step 1 — List the areas.**
Write down every distinct feature, flow, component, or behavior that will change or be affected by this release. Include downstream areas that are touched only indirectly. Aim for five to fifteen named areas for a typical release; fewer for a small patch, more for a large one.

**Step 2 — Score each area for risk.**
For each area, ask two questions: how likely is this to have a defect (churn, complexity, history, spec clarity)? and how bad would a defect here be (user impact, financial impact, blast radius, reversibility)? Mark each area H/M/L on each axis. The areas with H/H or H/M belong in your vault. The M/L and L/L areas are your supply closets.

**Step 3 — Assign an approach to each area.**
For vault areas: what combination of automated scripted coverage, structured manual pass, and exploratory charter are you committing to? For backwater areas: what's the minimum credible pass — a smoke test? a single happy-path run? Write it down.

**Step 4 — Define scope and out-of-scope explicitly.**
Name what you're covering. Then — critically — name what you're not covering and why. At minimum: features that are unchanged and have stable automation coverage (state the regression suite), and features that are deliberately deferred.

**Step 5 — Nail down environments and data.**
Which environment? What data setup is required? Who owns the environment? Who owns the data fixtures? Is anything shared that could introduce noise?

**Step 6 — Write entry and exit criteria.**
Entry: what must be true before the test pass starts? Exit: what must be true before you call it done? Make the exit criteria concrete and checkable — not "all testing complete" but "all P1 bugs resolved, P2 bugs triaged with owner, smoke test clean on staging."

**Step 7 — List the top risks to the plan itself.**
Not defect risks — plan execution risks. What could prevent you from completing this test pass as written? Name two or three, with a mitigation for each.

**Step 8 — Share the plan.**
Send it to the team — engineering, product, whoever will be involved in the go/no-go. The purpose is to surface disagreements about scope and priority before testing starts, not after. If a product manager says "I assumed the reporting dashboard was in scope" and you say "I put it out-of-scope because it hasn't changed" — that's a conversation you want on day one, not after release.

**Step 9 — Execute, and revise as evidence arrives.**
As you test, track what you find and where. If an area that felt low-risk starts surprising you, revisit the risk ranking and the approach for that area. Update the plan. It's a working document.

---

## Produce the Artifact

```
# Test Plan — [Release Name / Feature Name]
# Date: [YYYY-MM-DD]   Author: [Name]   Reviewer: [Name]

---

## Scope
What this test pass covers:
- [Area 1: brief description]
- [Area 2: brief description]
- [Area N: brief description]

## Out of Scope
What is explicitly NOT covered, and why:
- [Area / feature] — reason: [unchanged + regression suite covers / deferred to next cycle / no changes in this release]
- [Area / feature] — reason: [...]

---

## Risk-Ranked Areas and Approach

| Area | Likelihood | Impact | Risk Level | Approach |
|------|------------|--------|------------|----------|
| [Payment flow] | H | H | HIGH | Automated integration suite (full) + manual session: partial refund, retry-on-failure edge cases |
| [Data migration script] | M | H | HIGH | Exploratory session (90 min charter) + manual dry-run on staging with production-copy data |
| [Auth / permissions boundary] | M | H | HIGH | Automated auth tests + manual privilege-escalation checks |
| [New feature: X] | H | M | HIGH | Structured manual pass (test case list) + short exploratory charter |
| [Legacy settings screen] | L | L | LOW | Smoke test: happy-path open + save (one pass, ~10 min) |

Consciously light-touched area: [Name the backwater and state why — e.g., "Help center page: static content, no logic changes, cosmetic bugs acceptable, single smoke test only."]

---

## Environments and Test Data

Environment: [staging / QA env name / URL]
Stability: [dedicated / shared — if shared, note any freeze agreement]

Data requirements:
- [Account type X with Y state] — owner: [name], ready by: [date]
- [Test card numbers for payment scenarios] — owner: [name]
- [Legacy account fixture for migration dry-run] — owner: [name]

---

## Entry Criteria
Testing begins when ALL of the following are true:
- [ ] Build [version/SHA] is deployed to [environment]
- [ ] Environment is stable (smoke test passes)
- [ ] Test data fixtures are in place (per above)
- [ ] Feature flag [X] is enabled on [environment]

## Exit Criteria
Release is considered tested when ALL of the following are true:
- [ ] All P1 defects resolved (or explicitly accepted by [owner] with rationale)
- [ ] All P2 defects triaged — each has a disposition and owner
- [ ] Critical flows pass end-to-end on [environment]: [list 2-3 flows]
- [ ] Exploratory session for [high-risk area] completed and session notes filed
- [ ] Entry criteria re-confirmed on final build before sign-off

---

## Known Plan Risks and Mitigations

1. **[Risk: e.g., staging env instability]**
   Mitigation: [e.g., confirm environment freeze with team X by Monday; fallback: dedicated env]

2. **[Risk: e.g., production-copy data not ready in time]**
   Mitigation: [e.g., DBA creates minimal fixture by Tuesday; escalate to [name] if blocked]

3. **[Risk: e.g., spec for multi-branch discount rule is incomplete]**
   Mitigation: [e.g., 1-hour spec review with PM and engineer before exploratory session starts]

---

## Revision Log
| Date | Change | Reason |
|------|--------|--------|
| [date] | Initial draft | — |
| [date] | Re-weighted [area] from LOW to MEDIUM | Found 2 bugs in smoke test |
```

---

## Pitfalls

**Pitfall 1: Uniform coverage — "We test everything equally."**
The tell: your approach column says "manual pass" for every area with no variation in depth. You've allocated the same effort to the payment flow and the color picker.
Fix: force yourself to name at least one consciously light-touched area and one area getting deep exploratory attention. If you can't, you haven't made a risk decision — you've just listed tasks.

**Pitfall 2: Skipping out-of-scope.**
The tell: your test plan has a scope section but no out-of-scope section. Or it says "out of scope: n/a."
Fix: for every item you're *not* testing, write a line with the reason. At minimum: unchanged features with regression coverage, and features explicitly deferred. Unstated scope assumptions are where post-release "I thought someone was testing that" conversations come from.

**Pitfall 3: Vague exit criteria.**
The tell: exit criteria read "testing complete" or "QA sign-off obtained." These pass no matter what happens.
Fix: make every exit criterion checkable with a yes/no. "All P1 bugs resolved or explicitly accepted" is checkable. "All P2 bugs triaged with a disposition and owner on each" is checkable. "Team feels good about quality" is not.

**Pitfall 4: The plan frozen after week one.**
The tell: the plan was written before testing started, and it hasn't been touched since, even though the exploratory session on the data migration turned up five bugs and the supposedly stable settings screen turned up zero.
Fix: treat the plan as a hypothesis. Add a revision log section. When evidence contradicts your risk predictions, update the plan. A plan that has never been revised is a plan that stopped tracking reality.

**Pitfall 5: Risk ranking by gut without stating the impact reasoning.**
The tell: you've marked an area HIGH but when asked why, the answer is "it just feels risky" or "we always test this heavily."
Fix: for each high-risk area, write one sentence stating the specific failure mode and what it would cost. "If the migration script runs on production data and drops a column silently, account history becomes unreadable for all legacy users with no clean rollback path." That sentence is the reasoning. It also makes the argument defensible to a colleague who thinks you're over-investing there.

**Pitfall 6: No environment or data plan.**
The tell: the plan says "test on staging" and nothing else. No mention of what data is needed, who sets it up, or whether the environment is shared.
Fix: for every area that requires a specific data state or environment condition, name the requirement, the owner, and the "ready by" date. Test sessions that start with "I need to go find/create the test data first" are expensive and often incomplete.

---

## Terms Used

- **Risk (likelihood × impact):** A combined measure of how probable a failure in a given area is, multiplied by how severe the consequences of that failure would be. The basis for allocating unequal QA effort across a product.

- **Risk-based testing:** An approach that concentrates the deepest testing effort on the areas with the highest risk scores, and intentionally reduces effort on low-risk areas, rather than distributing effort uniformly.

- **Test plan:** A working document that captures the scope, out-of-scope, risk-ranked approach per area, environments, test data, entry criteria, exit criteria, and known plan risks for a specific test pass or release.

- **Scope:** The explicitly defined set of features, flows, or behaviors that a test pass will cover.

- **Out of scope:** The explicitly defined set of things a test pass will not cover, with stated reasons. The absence of an out-of-scope section leaves scope undefined, which is a process risk.

- **Entry criteria:** The conditions that must be true before a test pass begins — typically: a deployable build, a stable environment, and required test data in place.

- **Exit criteria:** The conditions that must be true before a test pass is declared complete — typically: gating defects resolved, critical flows passing, and any required exploratory sessions finished.

- **Test data:** The specific data states, accounts, records, or fixtures that test cases require to be executable. Setting up test data correctly is a prerequisite to credible testing.

- **Mitigation:** A concrete action taken to reduce the probability or impact of a known risk. In a test plan, mitigations address plan-level risks (things that could prevent the plan from being executed), not defects.

- **Blast radius:** The scope of users or systems affected if a given defect occurs. High blast radius pushes an area toward high impact in the risk scoring.

- **Reversibility:** Whether the effects of a failure can be undone. Irreversible failures (a data migration that corrupts records, a transaction that charges users incorrectly) carry higher impact than failures that are easily corrected.

- **Smoke test:** A minimal, fast pass over the most critical behaviors to confirm that the build is basically functional before deeper testing begins.

- **Exploratory testing:** Unscripted, adversarial, charter-driven testing where the tester actively tries to break the software and discover unknown failure modes.

- **Charter (test charter):** A short statement of scope and goal for an exploratory testing session: what area, what questions, what's the session trying to learn.

- **Regression:** A defect where behavior that previously worked correctly has been broken by a new change.

- **Regression suite:** A set of automated or scripted tests that verify existing behavior has not regressed.

- **Triage:** The process of evaluating and assigning a priority, severity, and disposition to known defects. In the context of a test plan, triage decisions appear in the exit criteria — e.g., "all P1 bugs resolved, P2 bugs triaged."

- **Disposition:** A decision about what to do with a specific defect — fix now, defer, accept as known, won't-fix, etc.

- **Severity:** How bad a defect's effect is when it occurs — data loss, crash, wrong behavior, cosmetic.

- **Priority:** How urgently a defect needs to be addressed, which may differ from severity based on user exposure, workaround availability, and release timing.

- **Workaround:** An alternative path a user can take to accomplish their goal despite a defect being present. Availability of a workaround reduces effective impact.

- **Escaped defect:** A defect that reaches production without being caught in testing. The post-mortem question is always whether it was in a tested area (the tests missed it) or an untested area (the plan missed it).

- **Environment (test environment):** The infrastructure — servers, services, configuration — in which tests are executed. Unstable or misconfigured environments are a leading cause of false results.

---

## Going deeper

**Read:**
- The concept of risk-based testing is covered well in any edition of the ISTQB Foundation Level syllabus — not as a certification goal, but as a vocabulary reference for the underlying ideas. Read the section on risk analysis and test strategy.
- Rex Black's *Pragmatic Software Testing* has good chapters on test planning that stay concrete and practitioner-focused.
- For the economics underlying the allocation decisions (why does it cost more to fix a bug late?), look at research on defect cost amplification — the general principle is well-established, though specific multipliers vary by context and should not be cited as hard numbers.

**Practice:**
- Take a release you've worked on recently and write the test plan retrospectively. Where did you actually spend effort? Does it match what a risk ranking would have predicted? Where did escaped defects come from — vault areas or supply closets?
- On your next release, write the plan before testing starts, share it with one engineer, and ask them whether the risk ranking matches their intuition about the code. Engineers who wrote the code usually have strong prior knowledge about which areas are fragile.
- Practice the out-of-scope section specifically — it's the hardest to write because it requires naming something you're not doing. Write it and share it. See whether it generates the useful conversation it should.

**Bridge to rung 8:**
A test plan tells you what to test and how deeply. But it doesn't tell you what "done" means at the level of the release decision. Rung 8 takes the exit criteria concept further: it asks what it means for a feature to be *done* in a way that applies across the whole team — engineering, QA, product — and what quality gates block a build from moving through the pipeline. The test plan answers "what did we test and what did we find?" The definition of done and quality gates answer "given what we found, are we allowed to ship?"
