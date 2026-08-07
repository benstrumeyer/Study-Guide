# L10 — Designing a Secure SDLC for an Organization

## Intuition

Every lesson before this one handed you a lever: write better security requirements, catch secrets before merge, gate a pipeline, harden a runtime, close a feedback loop. Each lever, pulled well, makes one phase of the SDLC safer. None of them tells you which lever to pull *this quarter*, with the three engineers and one part-time security hire you actually have.

That's a different job. It's the job of a staff engineer or security lead who's been asked to "own" secure SDLC for an org of, say, 40-200 engineers spread across a dozen services. You don't get to demand a rewrite. You don't get a blank check. You get a maturity snapshot that's mediocre in every phase, a backlog of things people have been meaning to do, and a leadership team that wants to know "are we secure" answered in a sentence they can repeat to a board or an auditor.

The skill this lesson teaches is portfolio management for security investment, not more security technique. You already know the techniques (L01-L09). Now: how do you look at five uneven phases, decide where a marginal hour of engineering time buys the most risk reduction, build an ownership model that survives you leaving the company, pick metrics that can't be gamed into meaninglessness, and — this is the part almost nobody does — build a way to catch your own program lying to you.

Security theater at the individual-control level looks like a SAST tool nobody reads the output of. Security theater at the *program* level looks like a slide with five green checkmarks that everyone in the room knows is fiction, and nobody says so, because saying so is a career risk and the deck is due Friday.

Every other lesson in this guide, you could do alone at your desk — write the ADR, wire the gate, harden the deploy config, and the artifact is done when the code merges. This one you cannot do alone. The artifact here is a decision that other people have to fund, staff, and live inside of for the next six months, which means the real skill being tested is whether you can make a security argument that survives contact with a budget conversation, not whether you know the right controls. That's what makes this the architect-rung lesson: everything upstream builds your technical credibility, this lesson spends it.

## What's actually happening

A secure SDLC program has three moving parts that fight each other, and program design is the discipline of managing the fight.

**1. Coverage vs. depth vs. speed.** You can go broad (every team does a little bit of everything — light threat-modeling, light scanning, light gating), or deep (one team gets a fully mature pipeline with hard gates and dedicated champions while others get nothing), or fast (ship the org-wide policy today, accept it's shallow, iterate). Real programs are a portfolio allocation across these three, and the allocation should be *visible and justified*, not accidental. Most immature programs default to broad-and-shallow because it's the path of least resistance for a policy document — write one policy, email it to everyone, declare victory. That produces exactly the theater this lesson exists to name.

**2. Centralized control vs. distributed ownership.** A five-person security team cannot review every PR in a 150-engineer org. The only way security scales past a certain headcount ratio (roughly: past ~1 security engineer per 20-30 developers, the math stops working for centralized review) is to push judgment out to the teams that own the code, while keeping enough centralized visibility to catch systemic drift. This is what "security champions" programs are trying to solve, and most of them fail — not because the idea is wrong, but because they're implemented as a title with no time budget, no escalation path, and no feedback loop back to the center.

**3. Maturity is not a single number.** "We're at level 3 out of 5" is a marketing sentence, not an engineering one. Real programs are uneven by phase — you might have excellent CI/CD gates (L07) and terrible runtime monitoring (L08), because two years ago a pen test scared everyone into fixing the pipeline and nobody has revisited operations since. Program design means scoring each phase honestly, on its own axis, and resisting the urge to average them into a single comforting number.

The organizational failure mode that ties all three together: leadership wants a status they can report upward, security teams want credit for effort, and engineering teams want to be left alone to ship. Absent deliberate design, the system converges on the artifact that satisfies all three cheaply — a policy doc, a dashboard of green checkmarks, a "security champions" Slack channel with a pinned intro message from 14 months ago. That convergence is what you're designing against.

Picture a concrete case: a 90-engineer fintech, two years post-Series-B, with a 3-person security team. Eighteen months ago a pen test found a broken-access-control issue in the billing service, so leadership funded a hard CI/CD gate (L07) — it's excellent now, blocking real issues weekly. Nobody has touched threat modeling (L02) since the one workshop that followed the pen test; it produced a Confluence page that's cited in onboarding decks and read by no one during actual feature work. Runtime monitoring (L08) is "handled" by a WAF a platform engineer configured once and never revisited. If you asked this org "are we secure," the honest answer is: unevenly, in a way that's invisible from the outside, and getting *more* uneven every quarter because the well-funded phase keeps improving while the neglected ones don't even get maintenance. That unevenness — not the absence of any single control — is the actual risk a program design has to manage.

This isn't a fintech-scale-only problem, and the shape doesn't fundamentally change with headcount — only the levers do. At 15 engineers with no dedicated security hire, "the program" might be one senior engineer spending 4 hours a week across all five phases, and the honest maturity snapshot is going to show mostly 0s and 1s — that's fine, as long as it's *honest* 0s and 1s with a plan, not a policy doc pretending otherwise. At 2,000 engineers with a 40-person security org, the same five-phase snapshot still applies, but now it's federated across dozens of sub-orgs, each potentially at a different maturity level, and the program-design job becomes as much about *not* forcing false consistency across teams with genuinely different risk profiles (a marketing site vs. a payments API) as it is about raising any single number. The framework in this lesson scales down further than it scales up cleanly — past a few hundred engineers, expect to need per-business-unit variants of the same memo rather than one org-wide snapshot.

## The workflow

Program design is a repeatable loop, not a one-time exercise. Run it roughly every 2 quarters, or after any material incident.

**Step 1 — Score each phase honestly, independently.**

Use a simple 0-4 scale per phase, and force yourself to write the *evidence*, not the vibe:

| Level | Meaning |
|---|---|
| 0 | Doesn't exist. No one owns it. |
| 1 | Exists on paper / in one team's practice. Not enforced, not consistent. |
| 2 | Tooling exists and runs, but output is largely ignored or unactionable. |
| 3 | Enforced with real consequences (blocks, required sign-off) for most teams, most of the time. Has an exception process. |
| 4 | Enforced everywhere, self-improving via a feedback loop (L09), and champions/owners can operate it without the central team. |

Score against the five phases this guide has been building toward: (1) design/requirements (L02), (2) implementation/code (L03, L04, L05), (3) testing (L06), (4) delivery/CI-CD (L07), (5) deploy/runtime (L08). Do this scoring with people from at least two different teams in the room, not just the security team — self-grading by the people who built the thing is the single most common source of an inflated snapshot.

Expect disagreement, and treat it as signal rather than noise to resolve quickly. If the platform team scores CI/CD delivery a 3 and a product team scores the same phase a 1, the gap itself is the finding — it usually means the gate is genuinely enforced for services on the golden path and effectively absent for anything off it (a legacy service, a contractor-built integration, a recently-acquired team's codebase). Write the score as the *lower* of the two until you've verified which team is right, and record the disagreement in the evidence column rather than settling on a number that averages away the disagreement. An org-wide score that hides a two-tier reality is worse than an honest split score, because it tells leadership the floor is higher than it actually is for the team least equipped to compensate.

**Step 2 — Find the phase where the next dollar buys the most.**

This is a cost-curve argument, the same shape as L01's cost-of-fix curve, but applied to *program* investment instead of a single bug. Ask three questions per phase:

- **Leverage**: does raising this phase from its current level prevent classes of bugs from ever reaching later, more expensive phases? (Design and implementation-phase investment has the highest leverage — a fixed vulnerability class never even ships. Runtime monitoring has the lowest leverage on prevention, though it's essential for containment.)
- **Cost to raise one level**: is this an engineering-hours problem (write a linter rule, wire a gate) or an organizational-change problem (get 12 team leads to agree to a new required review)? Org-change problems cost 5-10x more calendar time for the same nominal effort.
- **Current pain**: is this phase's weakness actively causing incidents, or is it theoretical? A phase scoring "1" that has never caused a production issue is a lower priority than a phase scoring "2" that caused two incidents last quarter.

Plot phases on leverage vs. cost. The phase you invest in next is the one in the upper-left — high leverage, low cost to move one level — not the one that's most embarrassing on a slide. This is the same shift-left logic as L01, but the "bug" is now "the next unit of program maturity."

Worked example, continuing the fintech from above:

| Phase | Current level | Leverage of +1 | Cost of +1 | Current pain | Verdict |
|---|:--:|---|---|---|---|
| Design/requirements | 1 | High — a threat-model trigger catches whole vuln classes before code exists | Medium — needs a written trigger rule + 2-hour review habit, but no new tooling | Real: the pen-test finding originated here | **Invest next** |
| Implementation (code) | 2 | Medium — SAST already runs, gap is triage not detection | Low — needs a triage SLA and a person, not new tooling | Moderate: findings pile up, real ones get lost in noise | Cheap follow-on, not the headline |
| Testing | 1 | Medium — catches abuse cases before ship, but only for services that get to this phase at all | High — needs new test infrastructure and staff time per service | Low so far: no incident traced here yet | Defer |
| CI/CD delivery | 3 | Low — already strong, marginal gain is small | High — going from 3 to 4 (champion-operable, self-tuning) needs real org buy-in | None — this phase is working | Maintain, don't over-invest |
| Deploy/runtime | 2 | Medium — better logging shortens detection time in an incident | Medium — mostly a config and staffing question | Unknown — no way to tell if there's pain because monitoring is weak | Second priority |

The honest verdict here is design/requirements, precisely because it's *not* the phase leadership is most anxious about (that's CI/CD, because that's what the pen test touched) — it's the phase where a fixed rule this quarter prevents the next pen-test finding from ever being written as code. Writing this table down, with real numbers instead of gut feel, is what makes Step 2 defensible when someone in the room wants to fund the phase that feels most urgent instead of the one with the best return.

**Step 3 — Design the ownership model for the phase you're investing in.**

Every phase-level improvement needs an owner who isn't the central security team, or it won't survive the security team member who championed it leaving. This is where security champions come in — but a champions program only works if it has four concrete things, not a title:

1. **Explicit time allocation.** "10% of your sprint capacity" written into the role, defended by their manager, not squeezed in around feature work. A champion with zero protected time is a name on a wiki page.
2. **A narrow, named scope.** "Champion for dependency hygiene in the payments team's services" is a job. "Security champion" with no scope is a diffusion of responsibility that nobody actually holds.
3. **A two-way feedback channel to the center.** Champions surface friction ("this gate blocks legitimate work weekly") and the center actually changes the gate in response. Without this, champions become unpaid enforcers of rules they don't believe in, and they quit the role within two quarters.
4. **Visible standing**, e.g., in promotion packets, a recurring show-and-tell, or budget for training — something that makes the role a credential, not a chore.

The failure mode worth naming explicitly: a well-meaning security lead recruits five champions in one enthusiastic kickoff meeting, sets up a Slack channel, and calls it done. Six months later, three of the five have changed teams, nobody backfilled the role, the two remaining champions have never once used the feedback channel because the one time they did, the friction they raised sat unanswered for five weeks, and the central team is still reporting "5 champions across the org" on the maturity dashboard. The program looks alive on paper and is dead in practice — which is exactly the gap Step 5's theater-detection test exists to catch.

**Step 4 — Choose 2-4 metrics that measure outcome, not activity.** (Detail in the next section.)

**Step 5 — Build one theater-detection test and run it before you trust the dashboard.** (Detail two sections down.)

**Step 6 — Write the memo, get it reviewed by someone who didn't write it, and set the next review date.** A program design that isn't dated for re-evaluation quietly calcifies into policy.

**Sequencing across quarters, not just picking one phase.** A single memo answers "what's next," but the program is a multi-year investment, and it helps to sketch — even loosely, even non-bindingly — the two or three moves after this one, so the current investment reads as a step in a sequence rather than an isolated ask. For the fintech example: Q3 invests in design/requirements (cheap, high-leverage); Q1 the following year, once threat-model triggers are running, the natural next move is implementation-phase triage (already scored as a "cheap follow-on" in the Step 2 table); the phase intentionally deferred — testing — waits until there's budget for real test infrastructure, and gets re-scored at every checkpoint in case an incident moves it up the queue. Nothing in that sequence is a commitment; it's there so that when someone asks "what about testing," the answer is "deliberately deferred, here's why, here's roughly when," not silence.

## Produce the artifact

Write a **secure-SDLC program memo**. Keep it to something a VP of Engineering will actually read — 1-2 pages, plus an appendix if you need one. Structure:

```markdown
# Secure SDLC Program — Q3 2026 Snapshot & Plan

## 1. Maturity snapshot (honest, evidenced, phase-by-phase)

| Phase                    | Level (0-4) | Evidence                                              |
|---------------------------|:-----------:|--------------------------------------------------------|
| Design & requirements      | 1           | Threat-model doc exists for 2 of 14 services; no trigger rule for when it's required |
| Implementation (code)      | 2           | SAST + secret scanning run on every PR; ~80% of findings closed without triage (dismissed, not fixed) |
| Testing                    | 1           | No abuse-case tests exist outside auth service; DAST run manually before major releases only |
| CI/CD delivery             | 3           | Hard gate on critical CVEs and leaked secrets, org-wide, since Feb; exception process exists and is used ~4x/month |
| Deploy & runtime           | 2           | Infra-as-code with least-privilege IAM on new services; 6 legacy services still on broad IAM roles; no security-relevant alerting beyond the WAF |

## 2. Next investment: [Phase name]

**Why this phase, not another:** [leverage / cost / current-pain argument —
name the specific incidents or near-misses if any, and name the specific
cost driver, e.g. "org-change cost is low: one linter rule change, no new
process to sell."]

**What "level N+1" looks like concretely:** [the 2-3 specific things that
move the needle, e.g. "every service with a threat-model trigger (auth
change, new external endpoint, new data class) gets a lightweight ADR
review before merge, not before launch."]

**Cost-curve justification:** [one paragraph connecting this to L01's
shift-left economics — what does a defect caught at this phase cost
versus caught two phases later, with a real number or a believable
estimate if you don't have real data yet.]

## 3. Ownership model

- **Central team owns:** policy, tooling, the exception process, and the
  quarterly re-scoring.
- **Champions own:** [named list — "Priya (payments), Denis (search),
  the on-call rotation for platform" — never an unstaffed abstract role].
- **Time budget:** 10% sprint capacity, defended in planning.
- **Feedback channel:** biweekly 30-min champions sync; gate-friction
  issues get a same-sprint SLA for a response (fix, defer with reason,
  or explain why not).

## 4. Metrics that matter (not vanity metrics)

1. **% of services with a threat model updated within the last 2 major
   releases** — currently 14%, target 60% by next review, tracked from
   the design/requirements investment above.
2. **Mean time to triage a SAST finding** — currently untracked (no
   labeling discipline exists); first target is simply instrumenting
   this, second-quarter target is 5 business days.
3. **Escaped-defect rate** (security bugs found in prod / total found
   across all phases) — currently 1-in-4 escape to prod based on the
   last 12 months of incident + finding data; target is a downward
   trend line, not a fixed number, reviewed quarterly alongside this
   memo.

## 5. Theater-detection test

**Test run:** "ask five engineers" — pulled 5 engineers at random from
outside the security team and asked what happens if they commit an AWS
key to a repo. 4 of 5 correctly named the secret-scanning gate; 1
described a process that was retired 6 months ago. Result: implementation-
phase (L04) score of 2 stands, not inflated to 3 — the control works but
isn't uniformly understood, which matches the "output largely ignored"
character of level 2 more than the "enforced and known" character of
level 3.

## Next review: [date, ~2 quarters out]
```

Fill in real content, not placeholders — this memo is graded on whether a skeptical VP believes it, not on whether it's formatted correctly. Notice in the filled example above that the theater-detection test result actively *disciplined* a score — this is what separates a memo that will survive scrutiny from one that's just restating the writer's prior belief in different words.

### Picking metrics that matter vs. vanity metrics

The single most damaging habit in security programs is measuring *activity* and reporting it as *outcome*. A table to keep on your desk:

| Vanity metric (looks good, means little) | Why it's hollow | Real metric (harder to game, tracks outcome) |
|---|---|---|
| "# of SAST scans run" | Scans running proves the CI job works, not that anyone looks at output | **Mean time to triage** a SAST finding (opened → labeled real/false-positive) |
| "# of security trainings completed" | Click-through completion, no behavior change | **% of PRs from champions' teams that self-report a security consideration** in the PR description, sampled quarterly |
| "100% of services have a threat model" | Says nothing about whether it's current or was read since | **% of services with a threat model updated within the last 2 major releases** |
| "0 critical vulns in production" (as reported by the scanner) | Scanner coverage may itself be the gap | **Escaped-defect rate**: security bugs found in production / total security bugs found across all phases (falling ratio = shifting left is working) |
| "# of PRs blocked by security gate" | High count could mean the gate is too noisy, not that it's protecting anything | **Gate false-positive rate**, tracked from the exception log — if >20% of blocks are overridden as false positives, the gate is losing trust, not adding safety |
| "Champions program headcount" | A number of names on a list | **% of champions who used their feedback channel in the last quarter** — an unused channel means the role is decorative |

The general rule: a vanity metric counts something that's easy to produce regardless of whether security improved. A real metric measures either (a) how fast the org detects and fixes a real problem, or (b) how much of the *right kind* of problem is escaping to a more expensive phase. Pick metrics you'd be embarrassed to fake.

### The theater-detection test

Pick one test you can run in an afternoon that would falsify your own dashboard if the program were theater. Some that work well:

- **The "kill a real PR" test**: take a PR you know introduces a real, moderate-severity issue (a slightly-too-broad IAM permission, a dependency with a known non-critical CVE) and push it through the normal flow. Does the gate actually catch it, or does everyone wave it through because the SLA pressure is real and the gate is soft? If it sails through, your CI/CD gate score (Step 1) is inflated.
- **The "ask five engineers" test**: pull five engineers, not from the security team, and ask them to name the one security control that would fire if they made a specific unsafe change (e.g., "what happens if I commit an AWS key?"). If fewer than 4 of 5 can answer correctly, the control exists on paper but not in the org's working knowledge — that's theater regardless of what the dashboard says.
- **The "champion silence" test**: check whether any champion has raised friction or a false positive in the last 60 days. Total silence from every champion is not evidence of a smoothly running program — it's usually evidence the feedback channel is dead and champions have quietly stopped engaging.
- **The "exception pile" test**: pull the exception log for a hard gate. If exceptions are granted routinely, without an expiry date, and by the same two people rubber-stamping without reading, the gate has become a formality — it blocks nothing that anyone actually contests.

Run one of these before you finalize the maturity snapshot in Step 1. If it contradicts your scores, believe the test, lower the score, and say so in the memo. A memo that admits a downgrade after a theater test is more credible than one that doesn't mention having looked.

A quick-reference for what you're listening for when you run these tests:

| Signal | Healthy program | Theater |
|---|---|---|
| When asked, engineers... | ...describe the control in their own words, unprompted | ...point at a wiki page they haven't opened recently |
| Exception requests | Occasional, specific, expire, get reviewed | Routine, generic, rubber-stamped, never expire |
| Champions' feedback channel | Used irregularly but genuinely, with visible responses | Silent, or used only for announcements from the center |
| Metrics trend | Some metrics get worse before better (more findings surfaced as triage improves) | Every metric is green, every quarter, with no explanation of why |
| Response to a bad finding in a demo | "Good, let's see if the gate catches it" | Discomfort, deflection, or a request to use a different example |

If most rows land in the right column, the memo you're about to write is describing a program that doesn't yet exist as much as leadership believes it does — say that plainly rather than smoothing it into the snapshot.

## Pitfalls

- **Averaging the five phase scores into one number.** A program at "2.6 out of 4 average" hides that testing is at 0 and CI/CD is at 4. Leadership will anchor on the single number and stop asking about the weak phase. Report the vector, not the mean.
- **Naming a champion with no time budget.** This is the single most common cause of champions programs dying quietly within a year. If you can't get a manager to sign off on 10% protected time, you don't have a champions program — you have a list of names.
- **Investing where the CISO is scared, not where the leverage is.** Post-incident, the instinct is to over-invest in whatever the incident touched, even if that phase was already at level 3 and the marginal dollar has more leverage elsewhere. Use the leverage/cost framework from Step 2 to check the instinct, not to override the incident's real lessons (L09) — both matter, but they answer different questions.
- **Treating the champions program as a substitute for centralized ownership, instead of a complement.** Distributed ownership without any center means every team invents its own bar, and inconsistency becomes its own risk (one team's "secure" is another team's "we didn't get to that"). The center still owns policy, tooling, and the exception process; champions execute and feed back.
- **Picking metrics your own program controls the definition of, unaudited.** If the security team both sets the bar for "critical" vulnerability and reports "0 criticals in prod," the metric can be gamed by redefining "critical" quietly over time. Prefer metrics with an external or at least cross-team definition (e.g., CVSS score bands, not an internal ad hoc severity label).
- **Running the theater-detection test once and then never again.** A test run once at program launch and never repeated becomes its own piece of theater — "we checked, it's fine" from 18 months ago proves nothing about today. Put it on the same cadence as the maturity re-scoring.
- **Confusing "we wrote a policy" with "we changed a phase's maturity level."** A policy document with no enforcement mechanism and no owner is a level-1 artifact no matter how thorough it reads. Don't let memo-writing itself become the deliverable that satisfies the program-design urge — the deliverable is a changed level, evidenced next quarter.
- **Scoring your own phase.** Teams and individuals scoring the maturity of the practices they themselves built have a structural conflict of interest, even with the best intentions. Cross-team scoring (Step 1) isn't bureaucratic overhead — it's the control against this specific bias.
- **Building a champions program before you have a floor everyone can execute on.** If phase 1 (design/requirements) is at level 0 org-wide, deputizing champions to enforce a threat-model trigger they've never seen documented sets them up to fail and burns their credibility. Sequence: floor practice defined centrally first (even at level 1), then push execution to champions.
- **Letting the loudest incident set the whole program's priorities.** A single dramatic near-miss can pull the entire next quarter's budget toward one phase, even when the leverage/cost table says otherwise — treat the incident as one data point feeding Step 2's "current pain" column, not as a veto over the framework itself.
- **Writing the memo for security people instead of for the budget-holder.** A memo full of control names and CVE counts that a VP can't restate in their own words won't survive the next re-org or budget cycle. If the reader can't repeat the "why this phase, not another" paragraph back to you in their own words, rewrite it plainer.

## Terms used

- **Secure-SDLC maturity model** — a framework (this lesson uses a simple 0-4 scale per phase) for scoring how consistently and how effectively security practices are embedded across the software delivery lifecycle, as opposed to whether they merely exist somewhere.
- **Security champion** — an engineer embedded in a product/feature team who holds a named, scoped, time-budgeted responsibility for security practice in that team's code, distinct from being a full-time security engineer.
- **Distributed ownership** — a program design where responsibility for day-to-day security judgment sits with the teams producing the code, with a small central team owning policy, tooling, and cross-cutting visibility rather than doing all the review itself.
- **Vanity metric** — a measurement that is easy to produce and looks favorable, but doesn't correlate with the actual outcome (fewer/faster-caught vulnerabilities) it's meant to represent.
- **Escaped-defect rate** — the proportion of security defects discovered after a given phase (most commonly, in production) versus the total found across all phases; a falling rate over time is the clearest sign a program is genuinely shifting left rather than just doing more activity.
- **Security theater (program-level)** — practices, dashboards, or programs that create the visible appearance of security assurance without measurably reducing risk; distinguished from individual-control theater (L04-L08) by operating at the scale of the whole program and often surviving specifically because it satisfies political incentives for every party involved.
- **Cost curve (applied to program investment)** — the same shift-left economic argument from L01, generalized from "cost to fix one bug" to "cost to raise one phase's maturity by one level," used to rank where the next unit of investment has the highest risk-reduction return.
- **Exception process** — the accountable, logged, expiring mechanism by which a hard security gate can be overridden for a specific, justified case, as opposed to an ad hoc or undocumented override that erodes the gate's meaning over time.
- **Maturity vector** — reporting a program's status as five independent per-phase scores rather than one averaged number, so an org can't hide a weak phase behind a strong one; the antidote to the "single-number maturity" habit named in Pitfalls.
- **Federated program design** — running the phase-by-phase snapshot and investment decision per business unit or sub-org rather than once for the whole company, used once an org is large enough (roughly hundreds of engineers) that a single org-wide score would flatten genuinely different risk profiles into false consistency.

## Going deeper

- Revisit **[[../threat-modeling/_index]]** and **L02** for the design-phase floor a champions program needs before it can push threat-model triggers out to teams.
- Revisit **[[../cicd-pipelines/_index]]** and **L07** for what "hard gate with an accountable exception process" concretely requires in tooling before Step 3's ownership model can rely on it.
- Revisit **[[../incident-response/_index]]** and **L09** for how the feedback loop this lesson assumes is running actually gets built — program design without a working feedback loop is scoring a system that can't self-correct.
- Revisit **[[../risk-management/_index]]** for how to translate a phase-by-phase maturity snapshot into the risk-register language a CISO or board actually consumes, and for more formal treatments of leverage-vs-cost prioritization than the quadrant sketch in Step 2.
- Revisit **[[../release-management/_index]]** for how program-level gate decisions (Step 3, CI/CD phase) interact with release cadence and rollback practice — a gate that's right for security but wrong for release velocity gets quietly bypassed.
- Revisit **[[../engineering-safely/_index]]** for the broader organizational-safety patterns (blameless postmortems, error budgets) that the champions feedback channel and the theater-detection tests in this lesson borrow their spirit from.
- Revisit **[[../code-review/_index]]** for what champions actually do day-to-day once the ownership model in Step 3 is live — the champion role mostly cashes out as a specific kind of review judgment on their team's PRs, not a separate process.
- Revisit **[[../testing-in-ci/_index]]** and **[[../quality-assurance/_index]]** for the concrete work behind raising the testing phase, which the worked example in Step 2 deliberately defers — useful to read before that phase becomes the next investment.
- Revisit **[[../privacy-compliance-law/_index]]** for how the same phase-by-phase maturity snapshot doubles as evidence for a SOC 2 or similar compliance audit — auditors ask nearly the same "show me the evidence, phase by phase" question this memo is built to answer.
- For an external reference point on maturity scoring beyond the simple 0-4 scale here, look at OWASP SAMM (Software Assurance Maturity Model) and BSIMM (Building Security In Maturity Model) — both formalize phase-by-phase scoring at a level of detail this memo intentionally simplifies for a first pass.
