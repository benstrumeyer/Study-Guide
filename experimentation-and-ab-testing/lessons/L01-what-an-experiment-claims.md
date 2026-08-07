# What an Experiment Claims

> An A/B test buys a causal claim about a change; control vs treatment, the counterfactual, and why before/after or cohort comparisons are not experiments.

**Tier:** Beginner
**Lesson handle:** Write a one-page "claim card" for a real or hypothetical change — control, treatment, unit, metric, hypothesis, and OEC, all fixed before any data exists.

## Intuition

Picture two identical twins raised apart from birth. One grows up in a house where the parents read to her every night. The other grows up in a house where they don't. Twenty years later, the first twin has a bigger vocabulary. Can you say the reading caused the vocabulary gap?

You actually can, and this is the whole trick of an experiment: you have two versions of the same starting population, one thing was deliberately different between them, everything else was left to chance, and you watch what happens after. The "randomized twin study" is a cartoon of a randomized controlled trial. Nobody can rerun history to check what would have happened to the *same* twin if she'd been raised the other way — that person, in that alternate timeline, is called the counterfactual, and it's permanently unobservable for any single individual. But if you have thousands of pairs of twins and you randomly assign half the pairs to "read every night" and half to "don't," the group-level comparison becomes a legitimate stand-in for the impossible individual-level one. Randomization is what lets a comparison between two different groups of people answer a question about what would have happened to the *same* group under two different treatments.

Now contrast that with a much more common but much weaker kind of evidence. Suppose you notice that customers who click a "Learn More" button on your pricing page convert to paid at three times the rate of customers who don't click it. It is extremely tempting to conclude "the button causes conversions, let's push more people to click it." But the customers who clicked were not handed a coin flip. They chose to click, and the thing that made them choose to click — more interest, more budget, more urgency, more research already done — is very likely the same thing that made them more likely to convert anyway. You didn't create two versions of the same population and split a coin; you carved an already-different population into "the more-interested half" and "the less-interested half," using their own self-selection as the knife. The button didn't create the interest. The interest created the click.

This is the difference this entire lesson exists to nail down. An experiment is not "a comparison between two numbers." An experiment is a *machine for building a parallel universe you can subtract.* One arm of that machine gets the change. One arm doesn't. The only thing that decided which arm anyone landed in was a coin flip that had nothing to do with who they already were. Everything downstream in this guide — the hashing, the exposure logging, the metrics, the p-values, the SRM checks — exists purely to protect that one property: that the two groups were the same in every way *except* the thing you changed, at the moment you changed it.

## What's actually happening

### The causal claim, precisely stated

When you say "the new checkout flow increased conversion," what you are actually claiming — whether you've said it out loud or not — is something much more specific: *if we take this population, and we changed nothing about them except which checkout flow they saw, the group that saw the new flow would convert at a higher rate than the group that saw the old flow, and the only reason for the difference is the flow itself.*

That is a causal claim. It says the treatment produced the difference. It is a much stronger and much more useful statement than a correlational one, which only says two things moved together and stays silent on why. Causal claims are what let you act: if the new flow *causes* more conversions, you should ship it everywhere. If the new flow merely *correlates* with more conversions — because, say, it happened to launch during a seasonal spike, or it was shown disproportionately to a segment that already converts well — shipping it everywhere might do nothing, or might even hurt you once the coincidence stops holding.

An A/B test is a specific, well-understood mechanism for buying that stronger claim. It is not the only mechanism (natural experiments, instrumental variables, and other quasi-experimental designs exist for situations where you truly cannot randomize), but it is the cleanest one available to a team that controls its own product surface, and it's the one this entire guide is built around.

### Correlational evidence: three shapes of the same trap

Before you can appreciate why an experiment is special, you need a clear-eyed look at what everyday product analytics gives you instead, because these numbers are seductive and they show up on every dashboard.

**Before/after comparisons.** You ship a change on a Tuesday. The following week, the metric is up 8%. It is very natural to attribute that 8% to the change. But between "before" and "after," a huge number of other things also happened: seasonality (weekday vs weekend mix, a holiday, payday), marketing pushes, a competitor's outage, a totally unrelated bug fix that shipped the same week, or simple regression to the mean if last week happened to be unusually bad. None of these are visible in a single before/after line. The comparison has no control group living through the same week without the change, so there's no way to subtract out everything that changed *besides* your change.

**Clickers vs. non-clickers.** This is the pricing-page example above, generalized. Any time you compare "people who engaged with X" to "people who didn't," you are comparing two groups that differ in ways beyond X itself — motivation, prior knowledge, existing intent, technical sophistication (people using ad-blockers or with JavaScript disabled behave differently and may not even fire the click event), time of day they happen to browse. The gap you observe is contaminated by all of these differences, which are collectively called **confounders** — variables that influence both whether someone "gets the treatment" (clicks) and the outcome you care about (converts), without you having assigned the treatment yourself.

**Self-selected cohorts.** You look at users who opted into a beta feature and find they retain better than users who didn't. Tempting conclusion: the feature drives retention. Just as likely explanation: the kind of user who opts into a beta — curious, engaged, already invested in your product — was always going to retain better, feature or no feature. Opt-in is a decision the user made, and that decision is itself evidence about who they are. You've split the population by *something correlated with the outcome* rather than by something independent of it.

In every one of these three shapes, the same structural problem appears: **the group someone ends up in is not independent of who they already are.** That dependency is what a mermaid diagram can make vivid — it's a path from "who you are" into both "which group you're in" and "the outcome," running underneath the comparison and biasing it in a direction nobody can see just by staring at the topline number.

```mermaid
flowchart TD
    subgraph OBS["Observational comparison"]
        direction TB
        U1["Underlying user traits<br/>(interest, intent, skill, timing)"] --> G1["Which group they end up in<br/>(clicked / didn't click)"]
        U1 -.->|"confounding path"| O1["Outcome<br/>(converted / didn't)"]
        G1 --> O1
        O1 --> C1["Observed gap between groups"]
        C1 --> Q1{"Caused by the treatment,<br/>or by the confounder?"}
        Q1 --> AMB["Cannot tell — the comparison<br/>is contaminated"]
    end

    subgraph RCT["Randomised comparison"]
        direction TB
        U2["Underlying user traits<br/>(interest, intent, skill, timing)"] --> R["Random assignment<br/>(coin flip, independent of traits)"]
        R --> G2["Control"]
        R --> G3["Treatment"]
        U2 -.->|"same distribution<br/>in both arms, on average"| G2
        U2 -.->|"same distribution<br/>in both arms, on average"| G3
        G2 --> O2["Outcome, control"]
        G3 --> O3["Outcome, treatment"]
        O2 --> C2["Observed gap between arms"]
        O3 --> C2
        C2 --> Q2{"Caused by the treatment,<br/>or by the confounder?"}
        Q2 --> CLEAN["Confounders wash out —<br/>gap is attributable to the treatment"]
    end
```

Read the two subgraphs side by side. In the observational comparison, "underlying user traits" has two arrows leaving it: one into which group someone ends up in, one into the outcome. That fork is the confound, and it means the observed gap is a mix of "effect of the treatment" and "effect of whatever made this person the type to end up in this group." In the randomized comparison, the arrow from traits goes into "random assignment," and assignment is deliberately built to be *independent* of those traits — a coin flip doesn't care how motivated you are. Because assignment doesn't depend on traits, the two arms end up with statistically the same mix of traits (on average, given enough people), so when the outcome differs, the only remaining explanation is the thing that actually did differ between the arms: the treatment.

This is the entire reason experiments cost more to run than pulling a dashboard number. You are paying for that independence. Rung 2 of this guide is entirely about how that coin flip actually gets implemented in code and where it breaks.

### The five load-bearing parts

Every experiment, no matter how simple or elaborate the product surface, is built from the same five parts. If you can't name all five for a test you're about to run, you don't have an experiment yet — you have an idea for one.

**Control.** The group that experiences the world as it currently exists. Not "nothing happens to them" — they still use the product, still see something — just not the change under test. The control group is what lets you answer "compared to what?"

**Treatment.** The group that experiences the change under test. In more elaborate designs there can be multiple treatment arms (A/B/n), but the beginner shape is one control, one treatment.

**Unit of randomisation.** The thing the coin gets flipped on — almost always a user, but sometimes a session, an account, or a device, and the choice matters enormously (this is the entire subject of Rung 2). For now, just note that "unit" has to be a single, specific, nameable thing, not a vague "people."

**A metric.** The number you will read to decide whether the treatment did anything. It has to be defined precisely enough that two different people, given the same raw data, compute the identical value. "Engagement went up" is not a metric. "Conversion rate, defined as (accounts that complete checkout within 7 days of first assignment) divided by (accounts assigned)" is a metric.

**A hypothesis fixed before the data.** A one-sentence prediction, written down before you look at a single result: "Changing the checkout button color from gray to blue will increase checkout completion rate, because the current gray button has low visual contrast against the background and users may not notice it." Notice this has a mechanism attached ("because…") — a hypothesis without a reason is just a guess dressed up as a hypothesis, and it's much easier to convince yourself after the fact that any result "proves" a mechanism-free guess.

These five parts are the skeleton. The diagram below lays them out as a pipeline: a population gets split by randomization into the two arms, each arm produces a metric value, and the comparison of those two values against the pre-registered hypothesis is what produces a decision.

```mermaid
flowchart LR
    P["Population<br/>(eligible users)"] --> R{"Randomisation<br/>(coin flip per unit)"}
    R -->|"50%"| C["Control<br/>(existing experience)"]
    R -->|"50%"| T["Treatment<br/>(the change)"]
    C --> MC["Metric, control arm"]
    T --> MT["Metric, treatment arm"]
    MC --> D["Compare arms"]
    MT --> D
    H["Hypothesis<br/>(written before data exists)"] -.->|"predicts direction<br/>and rough size"| D
    D --> DEC{"Decision"}
```

Hold this diagram next to the observational one above it. The observational comparison has no box labeled "Randomisation" — the split into groups happens organically, driven by user behavior, which is exactly the leak that lets confounders in. The experiment inserts a randomization step as a deliberate, artificial gate between the population and the two arms. That gate is the entire product this guide teaches you to build and defend.

### The OEC: the one number the decision hangs on

A single experiment can produce dozens of numbers — clicks, time on page, bounce rate, revenue, support tickets, a dozen segment cuts of each. If you let yourself pick whichever number looks best after the fact, you will always find one, and you will have learned nothing except that random noise has many dimensions to be lucky in (Rung 8 covers exactly how this goes wrong, formally).

The discipline that prevents this is choosing, in advance, a single number that the ship/kill/iterate decision will actually hang on. Kohavi, Tang and Xu, in *Trustworthy Online Controlled Experiments* (Cambridge University Press, 2020), give this number a name: the **Overall Evaluation Criterion**, or **OEC**. The OEC is not necessarily the single most exciting metric, and it is not necessarily easy to move — it is the metric the team has agreed, ahead of time, is the actual measure of whether this change was good for the business or the user. Everything else collected during the experiment is secondary or guardrail information: useful for understanding *why* the OEC moved, or for catching a change that helped the OEC while quietly breaking something else, but not the thing the decision is made on.

You don't need the full machinery of primary/secondary/guardrail tiers yet — that's Rung 4's job. For this rung, the only thing to internalize is that the OEC is named *before* the test runs, in the same sentence as the hypothesis, and it does not move once data starts arriving. If the checkout-button hypothesis above is "blue will increase checkout completion," the OEC is checkout completion rate — decided in advance, not selected afterward from whichever of the fifteen metrics on the dashboard happened to go up.

### The lifecycle: hypothesis to decision

Put the pieces in motion and an experiment has a shape over time, not just a snapshot. It starts as an idea, becomes a specified test, runs, and then resolves into exactly one of a small number of end states.

```mermaid
stateDiagram-v2
    [*] --> Hypothesis: "observation or idea"
    Hypothesis --> Designed: "control, treatment, unit,<br/>metric and OEC fixed"
    Designed --> Running: "launch, randomisation begins"
    Running --> Running: "data accrues<br/>(no peeking at the OEC yet)"
    Running --> Analysed: "pre-committed<br/>stopping point reached"
    Analysed --> Ship: "OEC moved favourably,<br/>guardrails held"
    Analysed --> Kill: "OEC moved unfavourably,<br/>or guardrails broke"
    Analysed --> Inconclusive: "no detectable difference,<br/>or trust checks failed"
    Ship --> [*]
    Kill --> [*]
    Inconclusive --> Hypothesis: "redesign and re-test,<br/>or abandon the idea"
```

Two things about this lifecycle are worth calling out even at this early rung, because they preview almost everything that follows.

First: **"Designed" has to be complete before "Running" starts.** Every one of the five parts — control, treatment, unit, metric, hypothesis — plus the OEC, gets locked in before a single user is randomized. This is not bureaucracy for its own sake. If you decide what counts as "success" after you've already seen how the data is trending, you are no longer running an experiment; you are rationalizing a result you've already seen, using the vocabulary of an experiment to make it sound more rigorous than it is.

Second: **"Inconclusive" is a real, legitimate outcome, not a failure of the test.** A test that lands in "no detectable difference" told you something true: with the traffic and time you gave it, you couldn't distinguish the treatment from the control. That's a completely different situation from "the treatment does nothing," which you are not entitled to conclude without knowing whether the test even had a chance of detecting the effect size you cared about — that's Rung 5's subject, and conflating "not significant" with "no effect" is one of the most common misreads in this entire discipline.

### Twyman's law, previewed

Here is a piece of hard-earned folklore worth carrying with you from lesson one onward, even though its full weight won't land until Rung 7: **any figure that looks interesting or different is usually wrong.** This is Twyman's law, and it is the correct default posture toward a surprising experiment result. A 40% lift is more likely to be a tracking bug, a broken randomization, or a segment artifact than it is to be a genuinely enormous real effect. This isn't cynicism — genuinely large effects do happen — but the base rate strongly favors "something in the pipeline is broken" over "we stumbled onto something huge," and the rest of this guide is largely a set of tools for telling the two apart before you act on the number.

## The workflow (copy this)

Use this sequence any time you're about to propose an A/B test, on paper or in conversation, before any implementation work starts.

1. **State the observation or belief that's prompting this.** One or two sentences. "Support tickets mention confusion about which plan includes what" is an observation. Write it down before you touch the metric definitions — it keeps you honest about whether the test downstream actually addresses the thing you noticed.

2. **Write the hypothesis with a mechanism.** "Changing X will move Y, because Z." If you can't fill in a plausible Z, you don't yet understand the problem well enough to test a fix for it.

3. **Name the unit of randomisation.** Say it explicitly: user, session, account, device. Don't leave it implicit — Rung 2 will show you how easily this choice goes wrong, but even at this stage, naming it forces you to think about who actually experiences the change as a coherent, continuous thing.

4. **Define control and treatment as concretely as you would define them to an engineer who's never seen the product.** "Treatment sees the new blue button at the same position the gray button currently occupies; nothing else on the page changes."

5. **Name the OEC in one sentence, and name it before any secondary metrics.** Force yourself to answer: if this number moves favorably and nothing else changes, do we ship? If yes, you've found your OEC. If you hesitate, you haven't picked the real one yet.

6. **Write down, in advance, what result would make you kill the idea.** This is the sentence people skip most often, and it's the one that separates "test" from "hoping for validation." If you can't articulate a losing outcome, you're not running an experiment — you're looking for permission.

7. **Ask, out loud: is this actually testable as an experiment, or is it a before/after, a clicker/non-clicker split, or a self-selected cohort in disguise?** If the honest answer is that you can't randomize — the change is a company-wide policy, a pricing change with legal implications, a one-time event — say so now. Not every question needs, or can get, an A/B test, and forcing one where randomization isn't possible produces a false sense of rigor. (Rung 10 covers this decision properly; for now, just notice when you're in that situation.)

## Produce the artifact

Write a one-page **claim card** for a real change you're considering (or a plausible hypothetical one on a product you know) using this template. Fill in every field — the discipline is in refusing to leave any of them vague.

```markdown
## Claim Card: [name of the change]

**Observation / motivating belief:**
[1-2 sentences — what prompted this idea]

**Hypothesis:**
[If we do X, then Y will change, because Z]

**Unit of randomisation:**
[user / session / account / device — pick one, and say why]

**Control:**
[exactly what the control arm experiences]

**Treatment:**
[exactly what the treatment arm experiences — and only that difference]

**OEC (Overall Evaluation Criterion):**
[the single metric, defined precisely enough that two people
computing it from the same raw data get the same number]

**Result that would make us ship:**
[stated in advance]

**Result that would make us kill it:**
[stated in advance — this field is not optional]

**Is this actually experiment-shaped?**
[Yes — random assignment to two arms is possible / No — explain
what kind of decision this really is, e.g. before/after,
cohort comparison, one-way-door policy call]

**What correlational evidence prompted this, and why it isn't
sufficient on its own:**
[name the before/after, clicker/non-clicker, or cohort signal
that got you here, and say explicitly what confound it can't
rule out]
```

Fill this out for one change you'd genuinely consider proposing. If the honest answer to "is this actually experiment-shaped" is no, that's not a failed exercise — recognizing that up front is exactly the skill this rung is teaching.

## Pitfalls

**Pitfall 1: Treating a before/after comparison as if it were an experiment.**
The tell: someone says "we launched X and the metric went up 12% the following week" as evidence X worked, with no mention of a control group living through the same week without X. Fix: ask what else changed during that window — seasonality, other launches, marketing, a competitor event — and ask whether anyone was *not* exposed to X during the same period who could serve as a comparison.

**Pitfall 2: Picking the metric after seeing which one moved.**
The tell: the OEC gets named in a retro, after the dashboard is already open, and it's suspiciously the metric that happened to look best. Fix: the OEC has to be written down in the hypothesis-writing step, before launch, full stop. If you don't have that written record, you don't actually have an OEC — you have a post-hoc story.

**Pitfall 3: Confusing "the group that engaged" with "the group that was randomly assigned."**
The tell: a report says "users who used feature X retained 20% better," where "used feature X" was a choice the user made, not something a coin flip assigned. Fix: ask directly, "was who used X determined by us, or by them?" If the answer is "by them," you're looking at a confounded comparison no matter how big the sample size is — more data does not fix a broken assignment mechanism.

**Pitfall 4: Skipping the "what would make us kill it" question.**
The tell: every experiment write-up in the org describes what success looks like and never describes what failure looks like. Fix: make the losing-result sentence a mandatory field in whatever template your team uses to propose a test — Kohavi, Tang and Xu's Twyman's law is a useful line to keep close by here: a result you desperately want to believe is exactly the one to distrust hardest.

**Pitfall 5: Naming "users" as the unit without saying it out loud.**
The tell: nobody in the design conversation ever says the word "unit of randomisation" — it's assumed to obviously be "users" and left unexamined. Fix: say it in the room. In many real products the natural unit is ambiguous (logged-out vs logged-in, one account with multiple devices, a B2B seat inside a company account), and naming it explicitly is what surfaces the ambiguity before it becomes a Rung 2 or Rung 7 problem.

**Pitfall 6: Treating "inconclusive" as a failed experiment rather than a real result.**
The tell: a test comes back with no detectable difference and gets written off as "the test didn't work" rather than "we learned the effect, if any, is smaller than we could detect." Fix: before concluding "no effect," check whether the test was even powered to detect an effect size worth caring about — that's the whole subject of Rung 5, and jumping to "it doesn't matter" without that check is its own quiet form of resulting.

## Terms used

- **Causal claim**: A statement that a change *produces* a difference in outcome, as opposed to merely being associated with one. Experiments exist to license causal claims; observational analytics generally cannot.
- **Correlational evidence**: A statistical association between two things (a click and a conversion, a launch date and a metric bump) with no guarantee about which, if either, causes the other.
- **Counterfactual**: What would have happened to the same unit under the alternative condition. Unobservable for any single individual; the entire purpose of a control group is to approximate it at the population level.
- **Confounder**: A variable that influences both which group a unit ends up in and the outcome being measured, without being deliberately assigned by the experimenter. The source of bias in every observational comparison.
- **Control**: The arm of an experiment that experiences the existing product, not the change under test.
- **Treatment**: The arm of an experiment that experiences the change under test.
- **Unit of randomisation**: The entity the coin flip is applied to — user, session, account, or device. Covered in full in Rung 2.
- **Metric**: A number defined precisely enough that two different people, given the same raw data, compute the same value from it.
- **Hypothesis**: A prediction, with a stated mechanism, written down before any experimental data exists.
- **OEC (Overall Evaluation Criterion)**: The single metric a ship/kill/iterate decision is made on, named by Kohavi, Tang and Xu in *Trustworthy Online Controlled Experiments* (Cambridge, 2020). Chosen before launch and not substituted afterward.
- **Twyman's law**: Any figure that looks interesting or different is usually wrong. A default posture of suspicion toward surprising results, fully developed in Rung 7.
- **Self-selected cohort**: A group defined by a choice its members made (opting in, clicking, signing up), rather than by random assignment — subject to the same confounding problem as any other observational split.

## Going deeper

This rung is the foundation the entire ladder stands on, so the most useful next step is not more reading but more noticing: for the next week, every time you see a metric presented as evidence that some change "worked," ask silently which of the five parts — control, treatment, unit, metric, or a hypothesis fixed in advance — is missing. Most dashboard claims are missing at least one, and usually the control.

The vocabulary introduced here — OEC, and the general framing of an experiment as a claim that needs machinery to defend it — comes from Kohavi, Tang and Xu, *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing* (Cambridge University Press, 2020), written by experimentation leaders from Microsoft, Google and LinkedIn drawing on organisations running tens of thousands of experiments a year. It is the shared reference for this whole guide and comes back explicitly in Rung 10.

From here, the natural next question is: given that a coin flip is what makes the causal claim possible, how does that coin flip actually get implemented in running code, and what does it cost you when it's implemented wrong? That's [Randomisation & Assignment](./L02-randomisation-and-assignment.md).
