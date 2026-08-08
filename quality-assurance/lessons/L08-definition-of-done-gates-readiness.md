# L08 — Definition of Done, Quality Gates, and Release Readiness

> **Quality is not a final inspection**: it is a series of agreed preconditions that must be true before work is allowed to move forward — and a courageous judgment call at the end about whether the risk is acceptable.

**Tier:** Advanced  ·  **Lesson handle:** A written definition of done for a real team, a pipeline quality-gates table (each gate marked block-or-warn with a justification), and a release-readiness checklist that weighs open defects by severity, confirms regression status, names the rollback plan, and names the monitoring plan — producing an explicit, signed-off go/no-go decision.

---

## Intuition

Imagine a building under construction. Framing goes up, electrical is rough-wired, plumbing is roughed in, insulation is stuffed between studs, drywall is hung, mudded, sanded, primed, and painted. The wall looks beautiful. It looks done. But the jurisdiction requires inspections at each stage, and the inspector hasn't been called since the rough framing. The electrician ran a wire through the wrong chase. The plumber used a material that doesn't meet code in this climate. Neither problem is visible through the paint. The wall looks done. The wall is not done.

A **definition of done** is the inspection sign-off system for software. It is the team's written agreement that "done" is not when the feature looks finished to the developer who built it, or when QA finished clicking through the happy path, or when a ticket is moved to a "done" column by someone who wasn't paying close attention. "Done" is when every condition on the list is true: the code compiles, passes automated checks, has been reviewed by a second set of eyes, meets every acceptance criterion written before work began, passes accessibility requirements if user-facing, has been explored for obvious failure modes, and the build is green. All of it. Not most of it.

The reason this matters is the same reason a building inspector matters: the cheapest moment to find a problem is before the next layer goes on top. A wiring problem caught before drywall costs an hour of rework. The same problem caught after the Certificate of Occupancy is issued, after the family has moved in, after one of the kids sticks a fork in an outlet — that costs orders of magnitude more in money, time, and trust. In software, each layer that goes on top of an unverified assumption — more features built on a broken data model, releases shipped on top of untested infrastructure, customers onboarded before a security review — multiplies the cost of the original defect. The definition of done is a formal mechanism to stop that multiplication before it starts.

Quality gates are the checkpoints built into the pipeline itself. Where a definition of done is a checklist a human consults before calling something done, a quality gate is an automated or semi-automated condition that prevents a change from advancing if the condition fails. And the advanced judgment here — the thing that separates the rung-8 practitioner from someone who simply read about quality gates in a blog post — is deciding which gates should **block** and which should **warn**. A gate that cries wolf destroys the culture of taking gates seriously. A gate that only warns about something genuinely dangerous is no gate at all. Threading that needle requires thinking clearly about what each check is actually measuring and what the consequence of letting a failure through looks like.

At the top of the ladder sits **release readiness**: the final go/no-go before software ships to users. This is not "did QA finish?" Release readiness is an honest, multi-factor assessment: What defects are still open, and what is their severity? Did regression testing confirm that the things which worked before still work? What are the known risks? If something goes wrong after shipping, how quickly can we undo it? Will we even know something went wrong? These are the questions that separate teams who ship with confidence from teams who ship while holding their breath and hoping.

---

## What's actually happening

### The definition of done as a team contract

A definition of done is not a personal checklist. It is a team contract — an explicit, written, shared agreement about what "complete" means for any unit of work before it moves downstream. Without it, every developer on the team carries a slightly different mental model of done. One developer thinks done means the feature works on their laptop. Another thinks done means the PR is approved. A third thinks done means QA signed off. A fourth thinks done means deployed to staging. These four people can have the same ticket in "done" and mean four entirely different things, with none of them wrong according to their own mental model.

The definition of done dissolves that ambiguity. It answers the question "is this done?" with a checklist, not an opinion. When someone wants to call something done, they go through the list. If any item is not true, it is not done. The subjectivity collapses.

A well-crafted definition of done typically includes:

- **Compiles and runs** — the change does not break the build locally or in CI. (This sounds obvious; it is violated constantly.)
- **Automated checks pass** — unit tests, integration tests, linting, type-checking, whatever the team has agreed runs in the pipeline. Not "the tests I think matter pass" — all of them.
- **Code reviewed** — a second human being, with appropriate context, has looked at the change and approved it. Not rubber-stamped, reviewed.
- **Acceptance criteria met** — every condition that was written down before development started has been verified. If the ticket said "user can reset their password via email," someone confirmed that a user can, in fact, reset their password via email — in a real environment, not just in imagination.
- **Accessible where user-facing** — if the change touches something a user can see or interact with, it meets the team's accessibility standard. Keyboard operable, screen-reader semantic, contrast ratios checked.
- **Documented where needed** — if the change affects a public API, an integration, or an operational process, the relevant documentation is updated.
- **No regressions introduced** — the developer ran or reviewed the relevant automated regression suite and nothing newly broke.

Some teams add more conditions depending on their context: security review for sensitive changes, performance benchmarks for critical paths, product-owner sign-off for features with ambiguous acceptance criteria. The exact list matters less than the fact that it exists, the whole team agreed to it, and it is actually followed.

One of the most important properties of a definition of done is that it should be the same for everyone. Not "this is the definition of done except when we're in crunch mode" or "except for hot-fixes" or "except when the feature is small." Exceptions erode the contract. If the team genuinely needs a faster path for hot-fixes, write a separate, explicit definition of done for hot-fixes — don't just let the standard one quietly not apply under time pressure.

### Quality gates: conditions built into the pipeline

Where the definition of done is a checklist a human consults, a quality gate is a condition enforced by the pipeline. When code is pushed, the CI system runs automated checks. If they fail, the change cannot merge. That is a blocking gate. When a PR is opened, the policy requires at least one reviewer approval before merge. That is a blocking gate. When a release candidate is created, a set of smoke tests run in the staging environment. If they fail, the release does not proceed. That is a blocking gate.

Quality gates are powerful because they shift enforcement from individual discipline to system constraint. A developer who is exhausted and under deadline pressure might forget to run the tests before pushing. A gate that runs tests automatically and blocks the merge if they fail means that slip does not propagate downstream. The gate is not punitive — it is protective, of the developer and of the team.

Gates typically appear at several stages:

- **Pre-commit or pre-push hooks** — fast local checks (compilation, linting, formatting) that catch obvious problems before they even leave the developer's machine.
- **Pull request / merge request gates** — CI runs the full automated test suite, checks code coverage, runs static analysis, enforces review requirements. These are the workhorses of most teams' quality infrastructure.
- **Merge to main gates** — some teams run a longer, more thorough test pass after merge but before deployment. Slower tests, integration suites, performance benchmarks.
- **Deployment gates** — conditions that must be true before a build is promoted to staging, or from staging to production. Smoke tests, manual sign-off for high-risk changes, security scanning results.

```mermaid
flowchart TD
    A[Developer pushes code] --> B{"Pre-commit hooks pass?"}
    B -- No --> B1[Push blocked locally]
    B -- Yes --> C[Pull request opened]
    C --> D{"CI suite and review pass?"}
    D -- No --> D1[Merge blocked]
    D -- Yes --> E[Merged to main]
    E --> F{"Deployment smoke tests pass?"}
    F -- No --> F1[Deployment halted]
    F -- Yes --> G[Released to production]
```
*A blocking gate halts the pipeline on failure; a warning gate would let the same failure through with a flag instead.*

### The advanced judgment: blocking vs. warning

This is where the lesson gets hard.

A gate that blocks on something it should not block on is not just annoying — it trains developers to work around it. If flaky tests cause the CI build to show red 30% of the time at random, and developers learn that they can re-run and it will go green eventually, the gate has taught the team that red does not mean danger. It means "try again." That learned behavior bleeds over to real failures. Gates that cry wolf do not get respected. They get bypassed, first in edge cases, then routinely.

The test for whether a gate should block: **if a change that fails this condition reaches production, is there a material chance of a bad outcome?** Build failure — yes, block. Type errors or linting errors that are categorically wrong — depends on your standard, but probably block. A single flaky test that fails intermittently with no correlation to the change — warn, and route to a flakiness backlog. A security scan that finds a critical vulnerability — block, absolutely. A performance benchmark that is 2% slower than baseline due to noise — warn. A performance benchmark that is 40% slower — block.

```yaml
- name: Unit tests
  run: npm test
  # no continue-on-error: a failure here blocks the merge

- name: Known-flaky integration suite
  run: npm run test:integration
  continue-on-error: true   # surfaces a failure but does not block the merge
```
*`continue-on-error` is the mechanical difference between a gate that blocks and one that only warns.*

The symmetrical error is the warning-only gate on something that genuinely matters. If your pipeline warns that a change has no test coverage but does not block it, teams under pressure will ship untested code indefinitely and the warning becomes wallpaper. If your pipeline warns that a secret was committed but does not block the merge, the first time it matters it will not be caught. A warning is appropriate when the signal is noisy and the consequence is low. A block is appropriate when the signal is reliable and the consequence of letting it through is material.

There is also a latency dimension. Every gate has a cost in time. A pre-commit hook that takes fifteen seconds is noticeable but acceptable. A full integration test suite that takes forty-five minutes on every PR will become a bottleneck that the team starts to optimize around — running it less often, batching changes to amortize the wait, skipping it when "obviously safe." Fast gates run often and are respected. Slow gates accumulate pressure to be skipped. This is not a reason to have fewer gates; it is a reason to invest in keeping them fast, and to think carefully about which gates belong at which stage.

### Release readiness: the genuine go/no-go

Release readiness is distinct from quality gates. Gates are automated conditions enforced at the moment of change. Release readiness is a human judgment at the moment of release, informed by data, that asks: given everything we know right now, is the risk of shipping this acceptable?

The answer requires looking at several things honestly.

**Open defects by severity.** This is the most common place teams get this wrong. "Are there open bugs?" is the wrong question. "What is the severity distribution of open bugs?" is the right question. A release with twenty open cosmetic defects — text misalignment, minor color inconsistencies, tooltips that say the wrong thing — is a different risk profile than a release with one open defect that can silently corrupt a user's data. A cosmetic pile is a signal about process quality, but it does not make a release dangerous. A single severity-1 corruption bug makes a release dangerous regardless of how small it is. Evaluating release readiness means being specific: for each open defect above a threshold of severity, what is its blast radius, does a workaround exist, and what is the consequence of shipping with it?

**Regression status.** Before a release, the team should be able to answer: "Did we run regression coverage on the things most likely to have been affected by these changes, and do they still pass?" A regression suite that hasn't been run since the last release, or that was run but several failures were dismissed without investigation, is not a regression pass. Regression confirmation is one of the most important signals in the release-readiness assessment because it speaks to the question of "did we accidentally break something that was working?" — which is often the category of bug that blindsides teams at release time.

**Known risks and their mitigations.** What are the highest-risk changes in this release, and what is the plan if they cause problems in production? This is not pessimism; it is the mark of a team that has thought carefully about what it is doing. If a release includes a database migration, what is the plan if the migration fails or performs badly under production load? If it includes a significant change to the authentication flow, what happens if there is a regression that locks users out? Having explicit answers to these questions is part of readiness.

**Rollback plan.** Can you undo this release quickly if something goes wrong? What does "undo" actually look like? For a stateless application behind a feature flag, rollback might mean flipping a flag off — a matter of seconds. For a release that includes a destructive database migration, rollback might be impossible without data loss, which radically changes the risk calculus. The rollback assessment is not about whether rollback is possible — sometimes it genuinely isn't — it is about ensuring the team has thought through what happens if the release needs to be reversed, and has made a conscious decision about that risk.

**Monitoring and observability.** Will you know if something is wrong after shipping? If your error tracking is not set up for the new code path, if your dashboards don't cover the affected feature, if there are no alerts on the metrics that would degrade under a regression, then you are flying blind. Shipping without monitoring is shipping with your eyes closed and hoping. The readiness assessment should confirm: what signals will tell us in the first hour if something is wrong, and who is watching them?

### The two forms of courage

There are two courage moments in release readiness, and teams routinely fail at one or both.

The first is the courage to say **no-go under pressure**. Stakeholders want to ship. Marketing has announced the date. Engineering has been working toward this for three weeks. The release-readiness meeting surfaces a severity-2 defect that no one had noticed. The pressure in the room is intense to call it acceptable and ship anyway. Saying "no, this is not ready" in that environment requires genuine professional courage — the ability to hold a quality standard against social pressure. This is harder than it sounds. Teams that lack this courage end up with release-readiness processes that are rubber stamps.

The second is the courage to **ship with a known low-severity bug rather than slip**. This is the mirror image. A team that has three open severity-3 cosmetic bugs and no severity-1 or severity-2 issues should ship. Holding a release because a tooltip has the wrong label is not quality discipline — it is quality theater. The goal is not zero known defects; the goal is an acceptable risk profile. A practitioner at rung 8 understands that shipping a known cosmetic bug is sometimes the right call, that slipping for insufficient reason has real costs (delayed value delivery, team morale, stakeholder trust), and that the definition of "releasable" is not "perfect."

The go/no-go decision should be explicit and recorded. Not "we kind of agreed to ship in the hallway" — a documented decision with the open defects listed, their severities, the regression status, the rollback plan, the monitoring plan, and a named accountable decision-maker who signed off. This creates organizational memory, enables blameless post-mortems when something goes wrong, and makes the release-readiness process legible to people who weren't in the room.

---

## The workflow (copy this)

**Step 1: Write or audit the team's definition of done.**
If the team has no written definition of done, write one. If one exists, review it honestly. Does it currently include: build green, automated checks pass, code reviewed, acceptance criteria verified, accessibility checked where user-facing, relevant docs updated? If items are missing, propose adding them. If items are on the list but not actually followed, surface that gap — a definition of done that is observed in theory but not in practice is worse than no definition of done, because it creates false confidence.

**Step 2: Inventory current quality gates.**
List every automated or semi-automated check that currently runs in the pipeline. For each gate: what does it check, at what stage does it run, and is failure currently treated as blocking or warning? If you don't know for certain, look at the actual CI/CD configuration rather than relying on memory or assumption.

**Step 3: Classify each gate as block or warn, with a reason.**
For each gate on your list, apply the test: if a change that fails this condition reaches production, what is the likely consequence? If the consequence is material and the signal is reliable, it should block. If the signal is noisy or the consequence is low, it should warn. Write the reason next to each gate. If you cannot articulate a clear reason for a gate's block/warn classification, that is a signal the team has not thought carefully about it.

**Step 4: Identify missing gates.**
After classifying existing gates, ask: what are the highest-risk categories of change for this team, and is each one gated? Security-sensitive code paths — is there a scan? Accessibility changes — is there a check? Performance-critical paths — is there a benchmark? Missing gates are usually more dangerous than miscategorized existing gates.

**Step 5: Build the release-readiness checklist for the upcoming release.**
Before the release, compile: the list of open defects with their severity and blast-radius notes, the regression suite run status and results, the specific known risks in this release with their mitigations, the rollback plan (what it is, how long it takes, whether it is reversible), and the monitoring plan (what signals you will watch, who is watching, for how long after release).

**Step 6: Run the go/no-go.**
Bring the populated checklist to the decision-maker(s). For each open defect above a threshold, get an explicit disposition: "shipping with known risk, acceptable because ___" or "this blocks release." Confirm regression status is satisfactory. Confirm rollback plan is viable. Confirm monitoring is in place. Produce a documented go or no-go decision with names and timestamp. If the decision is no-go, document what must be true before the next go/no-go.

---

## Produce the artifact

Below is a template for the full rung-8 artifact: a definition of done, a gates table, and a release-readiness checklist.

```markdown
# Team Definition of Done

_Agreed by: [team name] on [date]. Updated when: team retrospective._

A unit of work (story, task, bug fix) is DONE when ALL of the following are true:

- [ ] Code compiles locally and in CI without errors or warnings flagged by team standard
- [ ] All automated checks pass (unit tests, integration tests, linting, type-checking)
- [ ] Code reviewed and approved by at least one team member who was not the author
- [ ] Every acceptance criterion written in the ticket has been verified in a real environment (not just locally)
- [ ] For user-facing changes: keyboard operability confirmed, screen-reader semantics checked, color contrast passes team standard
- [ ] Any API, integration, or operational change is reflected in updated documentation
- [ ] No regressions introduced in the directly affected area (developer ran or reviewed relevant automated coverage)
- [ ] Build is green in CI on the branch being merged

_Not done until all boxes are checked. Time pressure does not override this list._

---

# Quality Gates — Pipeline Table

| Gate | Stage | What It Checks | Classification | Reason |
|---|---|---|---|---|
| Compilation | Pre-push | Code builds without errors | **BLOCK** | Non-compiling code cannot be reviewed or tested meaningfully |
| Linting / formatting | PR open | Style and static correctness rules | **BLOCK** | Team standard; noisy unlinted diffs obscure real changes |
| Unit tests | PR open | Fast isolated logic checks | **BLOCK** | Reliable signal; failure indicates broken logic |
| Integration tests | PR merge | Multi-component correctness | **BLOCK** | Catches contract breaks between components |
| Code coverage threshold | PR open | Minimum coverage maintained | **WARN** | Coverage is a proxy, not a guarantee; block would reward gaming |
| Flaky test suite (known flaky) | PR open | Historical flakes | **WARN** | Signal is unreliable; block would cause bypass behavior |
| Security scan — critical/high findings | PR merge | Known vulnerability patterns | **BLOCK** | Material risk if ignored; signal is reliable enough to gate |
| Security scan — medium findings | PR merge | Lower-severity patterns | **WARN** | Requires review but not always a stopper; context matters |
| Accessibility automated check | PR open (UI changes) | a11y rule violations | **BLOCK** | Automated a11y checks have low false-positive rate; violations indicate real problems |
| Performance benchmark | Merge to main | Key-path latency / throughput | **WARN** unless >20% regression, then BLOCK | Noise in benchmarks; block only on material degradation |
| Manual QA sign-off | Pre-release | High-risk feature areas | **BLOCK** | Automated coverage does not reach all risk for complex changes |

---

# Release Readiness Checklist — [Release Name / Version] — [Date]

## Open Defects

| ID | Title | Severity | Blast Radius | Workaround? | Disposition |
|---|---|---|---|---|---|
| [ID] | [short title] | [1–4] | [who / how many affected] | [yes/no/partial] | [ship / block / defer] |

_Severity key: 1 = data loss / security / total failure. 2 = major feature broken, no workaround. 3 = degraded experience, workaround exists. 4 = cosmetic / low impact._

## Regression Status

- Regression suite last run: [date / commit]
- Results: [pass / N failures — list any failures and their dispositions]
- Areas confirmed unaffected: [list the highest-risk areas checked]
- Areas NOT covered by automated regression (and how they were handled): [list]

## Known Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| [risk description] | [high/med/low] | [high/med/low] | [what we're doing about it] |

## Rollback Plan

- Rollback mechanism: [feature flag flip / redeploy previous build / database rollback procedure / other]
- Estimated time to rollback: [e.g., under 5 minutes / 30 minutes / requires downtime]
- Reversibility: [fully reversible / partially reversible — data written between deploy and rollback may be affected / not reversible without data loss]
- Who initiates rollback: [named person or role]

## Monitoring Plan

- Error tracking: [what tool, what alerts are configured, who receives them]
- Key metrics to watch post-release: [list]
- Watch window: [e.g., first 2 hours post-release, then normal on-call]
- On-call / first responder: [named person]

## Go / No-Go Decision

- Decision: [ ] GO   [ ] NO-GO
- Decision made by: [name, role]
- Timestamp: [date and time]
- If NO-GO: conditions required before next assessment: [list]
- Open defects shipped with known risk: [IDs and one-line justifications]
```

---

## Pitfalls

**Pitfall 1: "Works on my machine" as the definition of done**
The tell: developers move tickets to done after confirming locally, and bugs are regularly discovered only in CI or staging environments. Fix: make "build green in CI" and "verified in a shared environment" explicit items on the definition of done. Local confirmation is necessary but not sufficient. The developer's machine is not the environment that matters.

**Pitfall 2: Gates that block on noise**
The tell: developers routinely re-run CI without making any code changes, expecting it to go green the second or third time. Conversations in pull requests include "it's just a flaky test, merge it." Fix: aggressively quarantine flaky tests into a warn-only category and create a dedicated backlog for fixing them. A flaky test that blocks is not protecting you — it is training your team that red does not mean danger.

**Pitfall 3: Warn-only on something genuinely dangerous**
The tell: the pipeline has been warning about a category of problem for months. Nobody has acted on the warnings. The warnings are ignored by convention. Fix: audit your warning gates. For each one, ask whether a warning that nobody is acting on is providing any value at all. If the problem the gate detects is actually dangerous, escalate it to blocking. If it is not dangerous enough to act on, consider removing it — it is just noise that makes other signals harder to see.

**Pitfall 4: Release readiness treated as "did QA finish"**
The tell: the go/no-go meeting consists of someone asking "are we good?" and QA saying "we're done testing" and the release proceeding. No one discusses open defects by severity, regression confirmation, rollback, or monitoring. Fix: replace the informal "are we good?" with the explicit checklist. "QA finished testing" is one input into the checklist, not a substitute for it. Readiness is a multi-factor judgment, not a single-person sign-off.

**Pitfall 5: No rollback or monitoring check**
The tell: a post-mortem reveals that the team did not know something was wrong until a customer reported it several hours after release, and by that time the process of reverting was unclear and took much longer than expected. Fix: make rollback plan and monitoring plan explicit items in the release-readiness checklist. "We'll figure it out if something goes wrong" is not a plan; it is a hope. Deciding in advance what rollback looks like, and confirming monitoring is in place, takes twenty minutes and is worth considerably more than twenty minutes when something goes wrong at 11pm.

**Pitfall 6: Slipping for cosmetic bugs**
The tell: a release is delayed because of a list of severity-3 and severity-4 defects that collectively represent no material risk to users. Stakeholders are frustrated. The engineering team has lost a week. The cosmetic bugs are fixed, a new round of regression runs, new cosmetic bugs are found, and the cycle repeats. Fix: define explicitly what severity level blocks a release. A team that has never written down "we will not ship with open severity-1 or severity-2 defects, and we will ship on schedule if only severity-3 and below are open" has no principled basis for deciding when to slip and when to ship. Without that principled basis, every release is a negotiation, and negotiations under time pressure favor shipping too risky things or slipping for insufficient reason in equal measure.

---

## Terms used

- **Definition of done** — A team's written agreement on the complete set of conditions that must be true before a unit of work is considered complete and can move downstream. Not a personal checklist; a shared contract.

- **Acceptance criteria** — Conditions written before development begins that specify what the completed feature must do. The definition of done requires that all acceptance criteria are verified.

- **Quality gate** — An automated or semi-automated condition in the pipeline that must be satisfied for a change to advance. Can be blocking (failure halts progress) or warning (failure is surfaced but does not halt).

- **Blocking gate** — A quality gate whose failure prevents the change from advancing. Appropriate when the signal is reliable and the consequence of letting a failure through is material.

- **Warning gate** — A quality gate whose failure is surfaced to the team but does not prevent advancement. Appropriate when the signal is noisy or the consequence is low. Warn-only gates on genuinely dangerous signals provide false safety.

- **Pipeline** — The automated sequence of steps (build, test, scan, deploy) a change moves through from commit to production. Quality gates are embedded in this sequence.

- **Flaky test (flakiness)** — A test that produces different results on successive runs without any change to the code it tests. Flaky tests in blocking gates train teams to ignore red signals.

- **Release readiness** — A multi-factor human assessment, made at the moment of release, of whether the risk of shipping is acceptable. Distinct from quality gates; includes defect severity analysis, regression status, known risks, rollback plan, and monitoring plan.

- **Go/no-go** — The explicit, recorded decision at the end of a release-readiness assessment: ship (go) or hold (no-go). Should name a decision-maker and timestamp.

- **Regression** — A defect in which a capability that previously worked correctly no longer works correctly, introduced by a subsequent change.

- **Regression suite** — A collection of tests designed to confirm that previously working functionality has not been broken by recent changes. Running and reviewing the regression suite is a key release-readiness input.

- **Rollback** — The process of reverting a deployment to a previous state. Release readiness requires a named rollback plan: mechanism, estimated time, reversibility, and responsible party.

- **Monitoring** — The ongoing observation of a system's behavior in production, typically via metrics, logs, and alerts. Release readiness requires confirming that monitoring is in place and someone is watching.

- **Severity** — A rating of how much damage a defect causes, independent of timing or prioritization. Severity-1 defects cause data loss, security exposure, or complete failure. Severity-4 defects are cosmetic. The severity distribution of open defects is the primary input to the release-readiness defect assessment.

- **Blast radius** — The scope of users or data affected if a defect occurs. A defect affecting every user who attempts to log in has a much larger blast radius than one affecting users on a specific legacy configuration.

- **Workaround** — An alternative approach that lets affected users accomplish their goal despite the defect. A defect with a workaround has lower effective severity than one without.

- **Smoke test** — A small set of critical tests run quickly to confirm the most essential functions of the system are working. Often used as a deployment gate.

- **Code review** — The process of having a second human being examine a change for correctness, clarity, and standards compliance before it merges. A required item in most definitions of done.

- **Accessibility (a11y)** — The degree to which software is usable by people with disabilities, including those using keyboard navigation, screen readers, or other assistive technology. A first-class definition-of-done item for user-facing changes.

- **Entry criteria** — Conditions that must be true before a phase of work can begin. The definition of done acts as exit criteria for development; entry criteria define what must be true to start the next phase.

- **Exit criteria** — Conditions that must be true before a phase of work ends and the next begins. A definition of done is a form of exit criteria for development.

- **Feature flag** — A configuration mechanism that allows a feature to be toggled on or off in production without a code deployment. Can dramatically simplify the rollback plan.

---

## Going deeper

**Read:**
The concept of shift-left quality — moving quality checks earlier in the process — is the intellectual foundation beneath both the definition of done and quality gates. If you want to understand why these mechanisms exist and what they're trying to prevent, the framing of "the cost of a defect rises with time" is the key economic argument. Rung 10 of this guide addresses how to make that economic case to leadership.

**Practice:**
Take a real, recently shipped feature from your team. Reconstruct what the definition of done was — explicitly or implicitly — and compare it to the template in this lesson. How many items from the template were not met before the feature shipped? Which ones would have caught defects that were found later?

Take a recent production incident and ask: was there a quality gate that, if it had existed and been set to block, would have caught this? Was there a release-readiness item — rollback, monitoring, defect severity assessment — that, if it had been checked, would have changed the go/no-go decision?

**Bridge to Rung 9 — Regression Strategy, Cross-Surface and Accessibility Quality:**
A release that passes your quality gates today must keep passing them as the product grows. The definition of done you wrote this week protects this release. What protects the next release, and the one after that, when the codebase is larger, the team has turned over, and the original test coverage has not kept pace with the feature additions? Rung 9 takes on regression strategy as a designed, maintained artifact: how to scope regression so it doesn't become a monolithic block that takes days to run, how to use usage data to decide which surfaces and devices actually matter, and how to treat accessibility not as a checkbox applied at the end of a feature but as a continuous quality dimension that is part of the regression strategy itself. The courage to say no-go at this rung is the prerequisite; the infrastructure to keep saying yes with confidence over time is what rung 9 builds.
