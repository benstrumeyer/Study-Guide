# Judgment: Deciding, and Being Wrong Well

> When not to experiment, the time-based threats to validity, turning results into decisions, and the organisational failure modes that misread good data.

**Tier:** Architect · **Lesson handle:** A one-page experiment charter — hypothesis, OEC, decision rule and pre-registered stopping point — plus a decision memo that turns a finished result into a ship/hold/kill call using cost, risk and reversibility, not the delta alone.

---

## Intuition

Picture a ship's captain who has just been handed a chart, a sextant, nine years of navigation training, and a storm on the horizon. Everything in the previous nine rungs of this guide taught you to use the sextant correctly — how to take a reading, how to know if the instrument is miscalibrated, how to avoid reading it while the ship is still pitching. This rung is the one where you decide whether to take the reading at all, and, once you have it, whether to trust it enough to change course.

A captain who takes a sextant reading every time the ship moves an inch is not more careful than one who reads it at planned intervals — they are seasick and useless, drowning in noise they mistake for information. A captain who refuses to change course because "the last three readings all agreed" when those readings were taken in the same five minutes during a lull has not learned anything about the voyage, only about the lull. And a captain who takes a reading, doesn't like what it says, and quietly orders the navigator to take it again until it says something better is not navigating. They are producing paperwork that will sink the ship on schedule instead of early.

The nine rungs before this one are the instrument. This rung is judgment: knowing when the instrument is the wrong tool for the question, knowing that a single reading taken at the wrong moment can be technically correct and still misleading, and knowing what to do with a reading you don't like. Kohavi, Tang and Xu's *Trustworthy Online Controlled Experiments* — the field's shared reference — spends its first nine-tenths on the machinery and its last chapters on exactly this: an experimentation program is judged not by how many tests it ran, but by how many bad ships it kept in harbor and how honestly it read the ones it sent out.

---

## What's actually happening

### The decision not to experiment

An A/B test is not free. It costs engineering time to build two code paths, calendar time to reach a sample size, opportunity cost on the traffic that could have tested something else, and — this is the part people skip — organisational trust, because every test that gets run and then ignored, re-run, or explained away teaches the organisation that testing is theatre. Before you spend any of that, ask whether an experiment is even the right tool for the question. There are five recurring reasons it is not.

**Thin traffic.** If you cannot reach a powered sample size in a defensible amount of calendar time — the arithmetic from rung 5 says six months for an effect any stakeholder would call "worth doing" — you do not have an experiment, you have a delay with statistics attached. Either find a proxy metric with enough volume to power a shorter test, aggregate across a longer time horizon deliberately (not by peeking, see rung 8), or accept that this decision has to be made on reasoning, not data, and say so out loud rather than pretending an underpowered test provides evidence.

**Effects too small to matter.** Rung 5 taught you to compute the minimum detectable effect. Rung 10 asks the harder question: even if you could detect a 0.1% lift, do you care? A test that is powered to see something is not automatically a test worth running — if the smallest effect worth shipping is 2% and the smallest effect you could detect is 0.1%, you are spending traffic to resolve a question nobody asked. The threshold for "worth it" is a business judgment, not a statistical one, and it should be set before the test, not invented afterward to justify a result you already have.

**One-way doors.** Jeff Bezos's framing of reversible ("two-way door") versus irreversible ("one-way door") decisions applies directly here. An experiment is a superb tool for a two-way door: ship it, measure it, and if it's wrong, revert the flag. It is a poor tool, or at least an insufficient one, for a one-way door: deleting a customer's data permanently, an irreversible pricing commitment communicated externally, a brand repositioning, a decision that changes what data you are legally able to collect going forward. For a one-way door, run the experiment if you can, but treat the OEC delta as one input into a decision that also requires judgment, legal review, and the humility to know that a green metric two weeks after an irreversible action tells you almost nothing about the two-year consequence.

**Legal or ethical constraints.** Some experiments should not run regardless of what they would teach you. Withholding a safety-relevant feature from a control group to measure its effect, testing a dark pattern to see how much revenue it extracts before you get complaints, running a price-discrimination test in a jurisdiction where it is illegal, or randomising a population in a way that creates disparate exposure to something predictably harmful — these are not experiments with weak power, they are experiments that should not happen. This is a case where "let the data decide" is the wrong instinct because the harm is in the act of testing, not just the act of shipping. If a proposed test needs a lawyer or an ethics reviewer before it needs a statistician, get the lawyer first.

**Decisions that would not change on either outcome.** This is the most common and most quietly wasteful reason to skip an experiment. Ask, before you build anything: "if the treatment wins, do we ship it? If it loses, do we abandon it?" If the answer to either question is "we'd ship/keep it anyway," you do not need an experiment — you need to make the decision and move on. This happens constantly with compliance changes, security fixes, accessibility remediations, and anything mandated by a partner contract. Running an A/B test on whether a required accessibility fix "hurts conversion" is not rigor, it is a stalling tactic dressed up as one, and everyone downstream can tell.

```mermaid
flowchart TD
  Q0["Proposed test"] --> Q1{"Can we reach a powered<br/>sample in a defensible<br/>calendar window?"}
  Q1 -->|"no"| X1["Not an experiment.<br/>Find a proxy metric, widen<br/>the window deliberately, or<br/>decide on reasoning and say so"]
  Q1 -->|"yes"| Q2{"Is the smallest effect<br/>we could detect actually<br/>worth shipping?"}
  Q2 -->|"no, MDE below the<br/>threshold anyone cares about"| X2["Skip it.<br/>Powered to see something<br/>nobody asked for"]
  Q2 -->|"yes"| Q3{"Is this a one-way door<br/>(irreversible, hard to undo)?"}
  Q3 -->|"yes"| Q3a["Run it if legal/ethical,<br/>but treat the OEC delta as<br/>one input, not the verdict"]
  Q3 -->|"no, reversible"| Q4{"Legal or ethical<br/>constraint on running it<br/>at all?"}
  Q4 -->|"yes, harm is in the act<br/>of testing itself"| X3["Do not run it.<br/>Get legal/ethics review first,<br/>not a statistician"]
  Q4 -->|"clear"| Q5{"Would the decision change<br/>depending on which arm won?"}
  Q5 -->|"no, we'd ship or keep<br/>it either way"| X4["Skip it.<br/>Make the call and move on —<br/>this is stalling with statistics"]
  Q5 -->|"yes, the outcome<br/>genuinely changes the call"| RUN["Run the experiment"]
```

### Threats to validity that only appear over time

Everything through rung 8 assumed a test's effect is stable across its run — that day 3's lift predicts day 10's lift, aside from noise. That assumption is frequently false, and it fails in patterns senior enough to have names.

**Novelty effects.** A change that is visually or functionally different gets attention simply because it is new. Users click the redesigned button because it's unfamiliar and they're curious, not because it's better. This produces an inflated positive effect early in the test that decays as the change becomes the new normal. Left uncorrected, a short test on a novel UI change reads as a bigger win than it will sustain.

**Primacy effects.** The mirror image: a change that disrupts a learned habit produces an artificially *negative* effect early on, because users are momentarily worse at using the product while their muscle memory catches up, even though the change is genuinely better once they adjust. A short test on a habit-breaking redesign can read as a loss that would have become a win.

**Carryover effects.** A prior experiment can contaminate the next one. If a user was in the treatment arm of last month's pricing experiment, they may behave differently in this month's checkout experiment even after that pricing test has ended — because their expectations, their trust, or their account state was permanently altered. This is especially severe when experiments touch overlapping populations without a clean re-randomisation between them, or when a "losing" treatment from a prior test left a persistent side effect (a support ticket, a refund, a changed price they still remember) that the next test's randomisation cannot erase.

**Seasonality and day-of-week effects.** Behaviour on a Tuesday afternoon is not behaviour on a Saturday night, and December is not July. A test that runs for exactly five days will systematically over- or under-represent whichever days it happened to catch. A test that starts on a promotional weekend measures the promotion as much as the treatment. The fix is boring and non-negotiable: run for whole-week multiples so every day-of-week is represented proportionally, and be explicit about whether the result should be expected to generalise outside the season it was measured in.

The shape common to all four: a short read of the effect over time can be systematically wrong in a *predictable direction*, not just noisy. That's the distinction that matters — noise averages out with more data, but a novelty effect doesn't average out, it decays, and reading it early mistakes the decay curve for the flat truth.

```mermaid
flowchart LR
  subgraph Truth["What's actually happening"]
    direction LR
    T0(("Day 0")) --> T1(("Day 7")) --> T2(("Day 14")) --> T3(("Day 21")) --> T4(("Day 28"))
  end

  N["Novelty-inflated<br/>observed effect"] -.->|"starts high,<br/>decays toward truth"| Truth
  P["Primacy-suppressed<br/>observed effect"] -.->|"starts low,<br/>rises toward truth"| Truth
  F["Flat true effect<br/>(the honest answer)"] -.->|"stable the whole way"| Truth

  R["Short read here<br/>(day 3-5)"] -.->|"catches the<br/>distorted part"| N
  R -.->|"catches the<br/>distorted part"| P
  L["Burn-in period<br/>(discard early data,<br/>then measure)"] -.->|"catches only<br/>the settled part"| Truth
```

**Designs that counter these threats:**

- **Burn-in periods.** Deliberately exclude an initial window of the experiment's data from analysis — run the test for the full duration but only count metrics after the first, say, several days once novelty/primacy has plausibly settled. The cost is that you throw away real traffic and extend the calendar time before you have a usable answer; the benefit is that the number you do read is closer to the steady-state truth.
- **Re-randomisation between sequential experiments.** When a new test follows one that touched the same surface or population, re-randomise assignment rather than reusing the prior test's buckets, so a user's history in test A doesn't correlate with their arm in test B. This doesn't erase carryover in the user's *behaviour*, but it stops carryover in the user's *assignment* from silently correlating two tests' results.
- **Long-run holdouts.** Hold a slice of traffic out of a shipped change (or a family of shipped changes) for months, not days, specifically to measure whether an effect that looked good at 14 days is still there at 90 — and to catch effects, positive or negative, that only accumulate slowly (habit formation, trust erosion, word of mouth). Rung 9 covered holdouts as a delivery-side primitive that vendors now ship natively; here they are the validity tool for exactly the decay and accumulation patterns a two-week test cannot see.

### Turning a result into a decision

The single biggest judgment failure at this rung is treating the OEC delta as the decision. It is an input to the decision, not the decision itself. A defensible call weighs three things beyond the delta:

**Cost.** What does shipping cost — engineering time to productionise the winning variant, ongoing maintenance of a more complex code path, support burden from a UX change, infrastructure cost from a heavier feature? A statistically significant +0.3% lift that requires a permanent doubling of a service's complexity may not be worth shipping even though it "won."

**Risk.** What is the downside if the effect doesn't replicate, if it was novelty-inflated, or if it interacts badly with something you haven't tested yet? A guardrail metric that moved in the wrong direction, even if not the primary metric and even if the OEC won, is a risk signal that should weigh against shipping — this is the "kill a significant win because a guardrail moved" case, and it is not timidity, it is exactly what guardrails are for (rung 4). Conversely, a flat OEC result with all guardrails clean and low downside risk can be a perfectly good reason to ship anyway, if there's a maintenance, consistency, or technical-debt reason to do so — "ship a flat result because it's cheaper to maintain going forward" is a legitimate, honest call, as long as it's labelled as a maintenance decision and not dressed up as a data-driven win.

**Reversibility.** How expensive is it to undo this if you're wrong? A flag-gated UI change is cheap to revert; a database migration that a winning treatment depended on, or a public API contract change, is not. The more reversible the decision, the more you can afford to ship on a modest but real positive signal and let the long-run holdout confirm it; the less reversible, the higher the bar the evidence needs to clear before you commit.

None of this replaces the statistics — you still need SRM clean, guardrails checked, a legitimate stopping rule respected, and an interval you can read (rungs 6-8). What changes at this rung is that "the number was significant" stops being the end of the sentence.

```mermaid
stateDiagram-v2
    [*] --> ResultIn: Trust checks passed<br/>(SRM clean, guardrails checked,<br/>read at pre-committed stop)

    ResultIn --> Ship: OEC clearly won,<br/>guardrails clean,<br/>cost and risk acceptable
    ResultIn --> ShipWithMonitoring: OEC won but risk<br/>is non-trivial or effect<br/>could be novelty-inflated
    ResultIn --> Kill: OEC won but a guardrail<br/>moved, or cost/maintenance<br/>burden outweighs the gain
    ResultIn --> ShipAnyway: OEC flat, guardrails clean,<br/>but maintenance/consistency<br/>reason favours the change
    ResultIn --> RerunNewDesign: Result is ambiguous because<br/>of a design flaw (underpowered,<br/>contaminated, wrong metric)<br/>-- not because you dislike it
    ResultIn --> Undecidable: Effect genuinely too small<br/>to separate from noise even<br/>after a legitimate rerun,<br/>and the decision is reversible<br/>enough to live with not knowing

    ShipWithMonitoring --> LongRunHoldout: Hold a slice back to confirm<br/>the effect persists past<br/>novelty/primacy decay
    LongRunHoldout --> Ship: Confirmed at 60-90 days
    LongRunHoldout --> Kill: Effect decayed to nothing<br/>or reversed

    Ship --> [*]
    Kill --> [*]
    ShipAnyway --> [*]
    Undecidable --> [*]
    RerunNewDesign --> ResultIn: New pre-registered design,<br/>not the same test replayed
```

Note the one hard rule embedded in that diagram: **rerun with a new design** is only legitimate when the *design* was flawed — wrong metric, contaminated population, genuinely underpowered — never when the design was sound and you simply didn't like the answer. That distinction is the difference between good experimental hygiene and the first organisational failure mode below.

### Organisational failure modes

The statistics in rungs 1-9 are, on their own, close to bulletproof when applied correctly. Almost every experimentation program that goes wrong does so not because the maths was wrong, but because people around the maths behaved in one of a small number of predictable, well-documented ways.

**HARKing (Hypothesising After Results are Known).** You run a test, it doesn't move the metric you expected, but it does move some other metric you notice while poking around the dashboard. You then write up the result as if that other metric had been the hypothesis all along. The tell is a write-up whose stated hypothesis suspiciously matches whatever happened to be significant. The fix is procedural, not moral: the hypothesis and OEC are written down and timestamped *before* the test launches (pre-registration), so there is a record to check the final write-up against.

**Rerunning until it wins.** A test comes back flat or negative. Rather than accepting that, the team tweaks something small — a different date range, a slightly different segment, a different metric definition — and reruns it, repeating until a version comes back positive, then reports that one. Because of the multiple-comparisons math from rung 8, if you try enough variations of a question, one will eventually cross a significance threshold by chance alone even with no real effect. The fix is the same pre-registration discipline: the metric, the population, and the analysis plan are fixed before the data comes in, and any deviation from that plan in the write-up has to be disclosed and justified, not silently substituted.

**Quietly shipping a known loser.** The test lost, or a guardrail moved, and the team ships it anyway without surfacing that fact — because the launch was already announced, because reverting is embarrassing, or because a stakeholder wants it regardless of what the data says. This isn't a statistical failure, it's an integrity one, and the only real defence is a house norm that a losing or guardrail-violating result gets written up and circulated with the same rigor as a winning one, so shipping over it is a visible decision rather than a silent one.

**Reading a post-hoc segment as if it were the test.** The overall result is flat, but "it worked for mobile users in Canada" turns up in the segment breakdown, and that becomes the headline. Rung 8 already covered why this inflates false positives mathematically; the organisational version of the failure is presenting an exploratory finding with the confidence of a confirmed one. The fix: post-hoc segments are hypotheses for the *next* pre-registered test, not results of this one.

**Treating a p-value as the probability of being right.** Covered mechanically in rung 6, but it recurs constantly at the decision-making layer specifically because it sounds so natural in a sentence: "we're 95% confident this is better." A p-value below 0.05 does not mean there's a 95% chance the treatment is better — it means the observed data would be unusual if there were truly no effect. Decision-makers who treat "significant" as "certainly true and certainly large" will systematically overweight thin wins and underweight the possibility that a significant result is still a small, fragile, or novelty-inflated one.

**Using experiments as political cover.** A decision has already been made for other reasons — a leader's preference, a roadmap commitment, a partner obligation — and a test is run afterward not to inform the decision but to produce a document that can be pointed to if the decision is later questioned. The tell is a test whose outcome, win or lose, would not have changed what shipped; this is the mirror image of the "decisions that would not change on either outcome" case from the top of this lesson, except here the dishonesty is that the test was run and its result publicised as if it *had* been decision-relevant. The only real fix is cultural: an experimentation program has to be willing, visibly and repeatedly, to kill things leadership liked and ship things nobody expected — the moment it stops doing that, everyone correctly concludes the tests are theatre and stops trusting the ones that are real.

### House standards, and their honest cost

None of the failure modes above are solved by telling people to be more careful. They're solved by structure that makes the careless version harder to do than the honest version. Four standards do most of the work, and each one has a real cost that's worth naming rather than pretending it's free.

**Pre-registered hypothesis and OEC.** Write the hypothesis, the OEC, and the guardrails down before the test launches, in a place other people can see and that has a timestamp. *Cost:* it's slower — you can't launch the moment the code is ready, you have to stop and commit to a claim in writing, and it removes the flexibility to quietly redefine success after seeing the data. That friction is the point.

**Mandatory trust checks.** No result is read until SRM is checked and guardrails are reviewed, full stop, no exceptions for urgent launches. *Cost:* it adds a step, sometimes a person, to every single experiment regardless of how obviously fine it looks, and it will occasionally delay a launch that turns out to have been fine all along. The alternative — skipping the check "just this once" for the urgent ones — is precisely how untrustworthy results ship, because the urgent ones are disproportionately the ones under pressure to be read fast and read favourably.

**A fixed early-stopping rule.** Either commit to a fixed horizon and don't look until it's over, or commit to a genuinely always-valid sequential method (rung 8) and follow its stopping rule exactly — no discretionary stopping either way. *Cost:* fixed-horizon tests waste calendar time when the effect is obviously enormous or obviously nothing well before the horizon; sequential methods require tooling and statistical sophistication a small team may not have built. Pick one, in writing, before you need it, so nobody is choosing a stopping point in the moment they're most tempted to choose favourably.

**An owner for metric definitions.** One person or team owns the canonical definition of each metric that experiments are decided on — what counts as a "conversion," what the denominator of a ratio metric is, how a session is bounded — and every experiment that claims to move that metric uses that definition, not a local reinterpretation. *Cost:* it's a bottleneck. Teams that want to move fast will chafe at needing sign-off on a metric definition, and the owner becomes a real dependency other teams have to plan around. The alternative — every team defining "conversion" slightly differently — produces a portfolio of experiment results that cannot be compared to each other, which quietly destroys the entire point of running experiments as a program rather than as one-off analyses.

Each of these standards is a deliberate trade of speed for trust. An organisation that adopts none of them will run experiments faster and believe fewer of the results. The honest pitch for adopting them is not "this makes experimentation better" — it's "this is what it costs to make experimentation *mean something*."

---

## The workflow (copy this)

**Step 1: Gate the proposal before writing any code.**
Run the proposed test through the five checks — traffic sufficiency, effect-size relevance, reversibility, legal/ethical clearance, decision-relevance. If any check fails, stop and record why in one sentence rather than silently building it anyway.

**Step 2: Pre-register the charter.**
Before launch, write down: the hypothesis in plain language, the OEC and its guardrails (rung 4), the target sample size and calendar duration (rung 5), and the stopping rule you will use (fixed horizon or a named always-valid method, rung 8). Timestamp it somewhere other people can see.

**Step 3: Design against the time-based threats you expect.**
If the change is visually novel or breaks a habit, plan a burn-in period and say in advance how many days of data you will discard. If the test follows a related recent test on overlapping population, plan explicit re-randomisation. If the effect matters over months, plan the long-run holdout now, not after the two-week read looks good.

**Step 4: Run the trust checks before reading anything else.**
SRM first (rung 7), guardrails second, stopping rule adherence third. If any of these fail, the result is not read — full stop, regardless of deadline pressure.

**Step 5: Convert the number into a decision, not a headline.**
State the OEC delta and its interval, then separately state cost, risk and reversibility. Write the decision — ship, ship with monitoring, kill, rerun with a new pre-registered design, or declare undecidable — and make sure the write-up would look the same whether the number is a win or a loss.

**Step 6: Circulate losses and guardrail violations with the same visibility as wins.**
If a stakeholder ships over a losing or guardrail-violating result, that decision is recorded as a decision, not buried.

---

## Produce the artifact

```
EXPERIMENT CHARTER & DECISION MEMO
Test:          [Name]
Owner:         [Name / team]
Pre-registered:[Date, before launch]

─────────────────────────────────────────────────────────────
SECTION 1 — SHOULD THIS BE AN EXPERIMENT AT ALL
─────────────────────────────────────────────────────────────
Traffic sufficient for a powered test in a defensible window?   [Y/N + numbers]
Minimum detectable effect vs. the smallest effect worth shipping: [MDE] vs [threshold]
One-way door?                                                    [Y/N — if Y, extra review noted below]
Legal / ethical clearance needed?                                [Y/N — reviewer name if Y]
Would the decision change on either outcome?                     [Y/N — if N, do not run this test]
Verdict:                                                          [RUN / DO NOT RUN, one sentence why]

─────────────────────────────────────────────────────────────
SECTION 2 — PRE-REGISTERED CHARTER (written before launch)
─────────────────────────────────────────────────────────────
Hypothesis:        [Plain-language claim, stated before any data exists]
OEC:               [Single metric the decision is made on]
Guardrails:        [Metrics that must not degrade, and by how much before it matters]
Sample size / MDE: [From rung 5's calculation]
Duration:          [Calendar time, in whole-week multiples]
Stopping rule:     [Fixed horizon, no early reads  OR  named always-valid method, read anytime]
Burn-in period:    [Days of early data excluded, and why — novelty/primacy expected or not]
Re-randomisation:  [Y/N — overlapping population with a recent related test?]
Long-run holdout:  [Y/N — planned duration if yes]
Metric definitions owned by: [Name / team, canonical source]

─────────────────────────────────────────────────────────────
SECTION 3 — TRUST CHECKS (completed before reading the result)
─────────────────────────────────────────────────────────────
SRM check:              [PASS/FAIL, chi-squared result]
Guardrails reviewed:    [PASS/FAIL, each guardrail's delta]
Stopping rule followed: [Y/N — was this read at the pre-committed point?]
Verdict:                [Result may be read / Result is void, do not proceed]

─────────────────────────────────────────────────────────────
SECTION 4 — RESULT AND DECISION
─────────────────────────────────────────────────────────────
OEC delta and interval:     [value, CI]
Guardrail status:           [clean / one or more moved — name them]
Cost to ship:                [engineering, maintenance, support]
Risk if wrong:                [downside scenario, novelty-inflation concern, interaction risk]
Reversibility:                 [cheap to revert / expensive / one-way door]
Decision:                     [SHIP / SHIP WITH MONITORING / KILL / RERUN WITH NEW DESIGN / UNDECIDABLE]
Rationale (cost/risk/reversibility, not delta alone):  [one paragraph]
If shipped despite a loss or guardrail violation, name who decided and why: [explicit, not buried]

─────────────────────────────────────────────────────────────
SECTION 5 — LONG-RUN CONFIRMATION (if applicable)
─────────────────────────────────────────────────────────────
Holdout duration:           [60-90+ days]
Effect at day 14:            [value]
Effect at holdout close:     [value]
Decayed, stable, or grew?    [assessment]
Final decision:               [confirmed ship / reverted]
```

---

## Pitfalls

**Pitfall 1: Treating "we ran a test" as inherently rigorous.**
The tell: a team cites "we A/B tested it" as if the phrase alone settles the argument, without anyone able to state the pre-registered hypothesis, the OEC, or whether trust checks passed.
Fix: require the charter (Section 2 above) to exist and be dated before launch. If nobody can produce it, the test's result is not evidence of anything beyond "a change was shipped and something happened."

**Pitfall 2: Reading a short test on a novel or habit-breaking change and taking the number at face value.**
The tell: a visually striking redesign shows a strong early lift, ships immediately, and the lift quietly vanishes over the following month with nobody connecting the dots.
Fix: for changes likely to trigger novelty or primacy effects, plan a burn-in period and, for anything consequential, a long-run holdout before you launch — not as a postmortem after the win evaporates.

**Pitfall 3: Confusing "reversible" with "cheap."**
The tell: a team treats every flag-gated change as low-stakes because it can technically be reverted, without accounting for the customers who already changed behaviour, the support tickets already filed, or the trust already spent by the time anyone notices the guardrail moved.
Fix: reversibility is about the code path, not the consequences. Weight risk and cost independently of whether a flag can be flipped back.

**Pitfall 4: Rerunning a test until it wins, and calling it "iterating."**
The tell: a flat or negative result is followed by a slightly different version of the same test, repeated until one version clears significance, with no written record of the ones that didn't.
Fix: pre-registration with a timestamp makes this visible — if the write-up's stated hypothesis doesn't match what was registered before launch, or if there's no record of the prior attempts, that's the tell to escalate.

**Pitfall 5: Letting a post-hoc segment become the story.**
The tell: the overall result is flat, but a slide highlights "+12% for new users on mobile" as though that were the finding, without disclosing how many other segments were checked.
Fix: post-hoc segments are hypotheses for a new pre-registered test, not conclusions of this one. State the number of segments examined alongside any segment result that gets promoted.

**Pitfall 6: Using a p-value as a size estimate.**
The tell: "it's significant, so it's a big win" — conflating statistical significance with practical significance, and greenlighting a costly rollout on a thin, fragile effect because the p-value cleared 0.05.
Fix: read the interval's width and the OEC's practical magnitude (rung 6) before deciding cost is justified, not just the significance flag.

**Pitfall 7: Running an experiment whose outcome was never going to change the decision.**
The tell: a launch was already committed to before the test ran, and the test's real function turns out to be a defensible-looking document rather than an input to a live choice.
Fix: ask "would we ship this if it lost?" before building the test. If the honest answer is yes regardless, skip the test and make the call directly — running it anyway spends traffic and trust to produce cover, not information.

**Pitfall 8: Adopting house standards as slogans instead of structure.**
The tell: the team says "we pre-register everything" but there's no actual timestamped document anyone can point to, or "we always check SRM" but no one can say what the chi-squared threshold was on the last five launches.
Fix: each standard in this lesson needs an artifact and a place it lives — a charter document, a dashboard, a named owner — not just a stated norm. A standard nobody can audit is a slogan.

---

## Terms used

- **Novelty effect**: an inflated, temporary positive response to a change caused by its unfamiliarity rather than its actual merit; decays as users habituate.

- **Primacy effect**: an artificially suppressed early response to a change that disrupts a learned habit, even when the change is genuinely an improvement once users adjust.

- **Carryover effect**: contamination of a later experiment's result caused by a user's prior participation in an earlier, related experiment — either through lingering behavioural change or, in the assignment mechanism, through reused bucketing.

- **Burn-in period**: a window of data at the start of an experiment that is deliberately excluded from analysis, used to let novelty and primacy effects settle before the read is taken.

- **Re-randomisation**: assigning users to a fresh random bucket for a new experiment rather than reusing a prior experiment's assignment, to prevent a user's arm in one test from correlating with their arm in another.

- **Long-run holdout**: a slice of traffic kept out of a shipped change for an extended period (months, not days) specifically to confirm that a short-term effect persists, decays, or reverses.

- **One-way door**: a decision that is difficult or impossible to reverse once made; contrasted with a two-way door, a decision that is cheap to undo. The distinction governs how much weight a single experiment's result should carry.

- **HARKing**: Hypothesising After the Results are Known — presenting a hypothesis as though it were formed before the data, when it was actually written to match a result already observed.

- **Pre-registration**: the practice of writing down and timestamping the hypothesis, OEC, guardrails, and analysis plan before an experiment launches, so the final write-up can be checked against a fixed prior commitment.

- **Guardrail violation**: a case where a non-primary metric that must not degrade (latency, error rate, unsubscribes) moves in the wrong direction during a test, regardless of whether the primary/OEC metric won.

- **OEC delta**: the observed difference in the Overall Evaluation Criterion between treatment and control; an input to a ship/kill decision, not the decision itself.

- **Twyman's law**: any figure that looks interesting or unusually good is probably wrong; a working reflex for treating a surprising result as a prompt to check the pipeline before believing it.

---

## Going deeper

**Read:** Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing* (Cambridge University Press, 2020, ISBN 978-1-108-72426-5). This is the field's shared reference and the direct source for the OEC, carryover effects, and Twyman's law used throughout this guide. The later chapters are written specifically for the judgment questions in this lesson — when experimentation is the wrong tool, and how organisations misread results they don't want to hear.

**Read:** Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing" (arXiv:1512.04922) and Johari et al., "Peeking at A/B Tests" (KDD 2017) — both cited in rung 8 — are worth revisiting here specifically for their framing of *why* a fixed stopping rule matters organisationally, not just statistically: the incentive to peek is strongest exactly when a result is inconvenient, which is when discipline matters most.

**Practice:** Take a real or recent experiment from your own work and write the full charter in Section 2's format retroactively, honestly. If you can't reconstruct a hypothesis that predates the result, or can't say what the stopping rule was, that's diagnostic — it names precisely which house standard your process is missing.

**Practice:** Pick one shipped change you were involved in that you believe was correct, and argue the case for *not* shipping it using the cost/risk/reversibility framework from this lesson, as rigorously as you can. This is not an exercise in reversing your opinion — it's an exercise in noticing whether your original decision actually weighed those three factors or just followed the OEC delta.

**Bridge to the whole guide:** This rung is the only one that requires all nine before it. Return to the concepts map's Rung 1 framing — an experiment is a machine for building a parallel universe you can subtract — and notice that the entire arc of this guide has been building the discipline to trust that subtraction. Rung 10 is where you learn that trusting it correctly sometimes means refusing to build the machine at all, and sometimes means throwing away what it built.
