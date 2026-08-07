# Defining & Instrumenting the Activation Metric
> Activation stops being a vibe and starts being a number when you can say "a user is activated if they do X actions within Y days" — and you can only say that after you've built the event taxonomy that lets you check.

**Tier:** 9/10 - Defining & Instrumenting the Activation Metric | **Lesson handle:** `defining-and-instrumenting-activation`

## Intuition

Every lesson so far has used the word "activation" as if everyone agrees what it means. They don't. Ask five people on a team "is this user activated?" and you'll get five different answers: one means "they finished onboarding," one means "they logged in twice," one means "they'd be sad to lose the product," one means "they hit the aha moment," one just shrugs and says "I don't know, but I'd know it if I saw it."

That last answer is actually the right starting point — and the wrong place to stop. Humans are good at recognizing a "real user" anecdotally. The job of this lesson is to turn that gut feeling into a metric definition precise enough that a dashboard can compute it, an experiment can move it, and a new hire can look it up without asking you.

The shape of a good activation metric is almost always: **N specific actions within Y days of signup.** Not "engaged," not "active," not "successful" — a countable set of events, in a bounded window. "Created 3 projects and invited 1 teammate within 7 days." "Sent 1 message in a channel with another human within the first day." "Completed a workout within 3 days of creating an account." The metric is boring by design. Boring is what makes it computable.

## What's actually happening

Three things have to happen in order, and teams that skip step one usually end up with a metric that's either too easy (everyone "activates," the number is useless) or too hard (nobody "activates," the number is useless in the other direction).

**1. Find the candidate actions through cohort analysis, not committee vote.** You don't decide the activation metric in a meeting by asking "what feels important." You look at your retained users — the cohort that came back weeks or months later and is still paying, still using the product, still a "real user" by whatever fuzzy definition you'd apply eyeballing an account list — and you ask: what did they do in their first days that the churned cohort didn't do? This is retrospective. You're mining historical behavior for the action (or small set of actions) that most cleanly separates "stuck around" from "vanished."

**2. Turn the strongest signal into a bounded rule.** The cohort analysis gives you a correlation — "users who did X within Y days retained at a much higher rate than users who didn't." You then write that down as a formal metric: "Activated = completed action X (or X and Z) within Y days of signup." This is the "X actions in Y time" shape. It needs a specific count, specific actions, and a specific window — not "uses the product regularly," which can't be queried.

**3. Instrument it so it's actually measurable going forward.** A metric definition is worthless if the events it references don't exist in your analytics pipeline, aren't named consistently, or fire inconsistently across platforms. This is where the event taxonomy and tracking plan come in — the unglamorous infrastructure work that makes "76% of Tuesday's signups activated" a query instead of a guess.

Skipping step 1 and jumping straight to "let's call activation 3 actions in 7 days" because it sounds reasonable is how teams end up optimizing a metric that was never actually correlated with retention. Skipping step 3 is how teams end up with a metric definition on a slide that nobody can actually compute.

```mermaid
flowchart TD
    A[Retained cohort:<br/>users still active/paying<br/>weeks-months later] --> C{Cohort analysis}
    B[Churned cohort:<br/>users who signed up<br/>then vanished] --> C
    C --> D[Behaviors that differ<br/>sharply between the two groups]
    D --> E[Candidate signal:<br/>action X, done N times,<br/>within Y days]
    E --> F[Formal metric definition:<br/>'Activated = did X, N times, within Y days']
    F --> G[Event taxonomy +<br/>tracking plan]
    G --> H[Instrumented events firing<br/>consistently in analytics]
    H --> I[Activation rate becomes<br/>a queryable number]
    I -.caveat: still correlation,<br/>not proven cause.-> F
```
**Caption: the metric is mined from what retained users actually did, then hardened into a rule, then wired into events — and even then it started life as a correlation, not a proven cause.**

### The correlation trap

This is worth its own callout because it's the single most common way activation metrics go wrong after they're defined.

Cohort analysis tells you that users who did X within Y days were far more likely to retain. It does not tell you that doing X *caused* them to retain. The obvious confound: X might just be a proxy for "this user was already a good-fit, motivated user who was always going to stick around" — a power user self-selects into doing X quickly, not the other way around. If that's true, forcing every user through X (harder onboarding nudges, gating features behind it, guilt-tripping them into it) won't manufacture more retained users. It'll just annoy the users who weren't going to do X anyway, without changing who retains.

You can't resolve this with cohort analysis alone — cohort analysis is observational. Confirming that X actually *drives* retention (not just correlates with it) requires an experiment: change how many users reach X (via a nudge, a checklist, a default) and see if retention moves. That's lesson 10's territory. For this lesson, the discipline is: **hold the causal claim loosely.** Write "correlates with retention" in your metric doc, not "causes retention," until an experiment has actually tested it.

> **Common misconception:** "We found the action that correlates with retention, so now we should push every user toward doing it as hard as possible." Correlation-mining tells you where to *look*, not what to *force*. A metric born from cohort analysis is a hypothesis about what to test, not a finished causal fact — treating it as proven cause before you've A/B tested it is the single most expensive mistake teams make with activation metrics.

### What makes a good candidate action

Not every behavior that correlates with retention makes a good activation metric. Filter candidates against a few properties:

- **It's an action, not a state.** "Created a project" is an action. "Is engaged" is a state and can't be an event.
- **It's close to the value, not just correlated with it.** If "opened the settings page" correlates with retention because power users poke around settings, that's a symptom of being a power user, not a path to becoming one. Prefer actions that are plausibly *load-bearing* for value (see lesson 2's aha moment and lesson 3's first-run design) over actions that are merely downstream fingerprints of the kind of user who was already going to succeed.
- **It's something the product can realistically drive.** If the winning signal is "invited 5 teammates," that's actionable — you can build an invite flow around it (lesson 8). If the winning signal is "works at a company with over 200 employees," that's a fact about the user, not a lever you can pull.
- **The window is short enough to be useful.** "Retained users eventually did X within their first year" isn't an activation metric — it's just retention with extra steps. Activation windows are usually days, sometimes a couple of weeks, rarely longer.

## The workflow (copy this)

1. **Pull two cohorts.** Retained (still active/paying at your standard retention checkpoint — 30, 60, 90 days, whatever your business uses) vs. churned (signed up, then went dark or canceled within the same period). Match your usual cohorting window to how your business actually measures retention — don't invent a new one just for this exercise.
2. **List candidate early actions.** Every distinct action a new user could plausibly take in their first days — the events you already log, plus a few you suspect matter but haven't instrumented yet (note those as gaps).
3. **Compare completion rates between cohorts, action by action.** For each candidate action, what fraction of the retained cohort did it (and how many times, how fast) versus the churned cohort? Look for the biggest gap, not just any gap — a lot of actions will show *some* difference; you want the one (or small combination) where the gap is stark.
4. **Sanity-check for the correlation trap.** For your top candidate(s), ask: is this plausibly a *driver* of value, or just a fingerprint of a user who was already going to succeed? Read lesson 2's aha-moment definition again — the strongest candidates are usually actions that are close to or identical to the "job done" moment you already identified there.
5. **Draft the metric in the "X actions in Y time" shape.** Be specific: name the exact action(s), the count if more than one, and the day/hour window. Write the SQL-shaper's version in plain English first: "A user is activated if they [action] at least [N] time(s) within [Y] days of signing up."
6. **Write the caveat into the doc itself.** State plainly that this is a correlation found via cohort analysis, not a proven causal driver, and that it's a candidate for A/B validation (lesson 10) before the org leans on it for big bets.
7. **Build the event taxonomy** for everything the metric (and its supporting funnel) needs to reference.
8. **Write the tracking plan** and get it implemented and QA'd across every platform that fires it.
9. **Land it in a single source of truth** — the metric definition, the taxonomy, and the tracking plan should all live in one place a PM, an engineer, and a data analyst can each find without asking around.

```mermaid
sequenceDiagram
    participant PM as PM / Growth
    participant Data as Data analyst
    participant Eng as Engineer
    participant Doc as Metric doc (source of truth)

    PM->>Data: Pull retained vs churned cohorts
    Data->>Data: Compare early-action completion rates
    Data->>PM: "Users who did X 3x in 7 days retained 2x more" (correlation only)
    PM->>PM: Sanity-check against aha-moment definition
    PM->>Doc: Draft metric: "Activated = X, N times, Y days" + causal caveat
    PM->>Eng: Request event taxonomy for X and its funnel
    Eng->>Doc: Define event names, properties, triggers
    Eng->>Eng: Instrument events across web/mobile/API
    Eng->>Data: QA event firing against tracking plan
    Data->>Doc: Confirm activation rate is now queryable
    Doc-->>PM: Ready for lesson 10 (A/B test to confirm causation)
```
**Caption: the metric moves from a data finding, to a written definition with a causal caveat, to instrumented events, to a queryable number — never skipping straight from finding to dashboard.**

## Produce the artifact

Two artifacts come out of this lesson, and both belong together in one doc: the **activation metric definition** and the **event taxonomy + tracking plan** that makes it real.

### Part A — Activation metric definition (one page)

```markdown
# Activation Metric Definition

## The metric
A user is ACTIVATED if they: [complete action(s)] at least [N] time(s)
within [Y days] of signup.

Example: "Created at least 1 project AND invited at least 1 teammate
within 7 days of signup."

## How we found it
Cohort analysis comparing users retained at [30/60/90]-day mark vs.
users churned by that point. This action showed the largest gap in
early completion rate between the two cohorts: [X]% of retained users
did it vs. [Y]% of churned users. [Cite the analysis / dashboard link.]

## Caveat
This is a CORRELATION found through observational cohort analysis, not
a proven causal driver of retention. It is a strong hypothesis, not a
verified lever. Before this metric is used to justify large onboarding
investments, it should be validated with an A/B test (see: activation
loop / lesson 10) that manipulates completion of this action and checks
whether retention actually moves.

## Why this action (not a fingerprint)
[1-2 sentences on why this is plausibly load-bearing for value, tied
back to the product's aha moment — not just a symptom of already-good
users.]

## Owner & review cadence
[Who owns this definition. When it gets re-validated — e.g. re-run the
cohort analysis whenever the product or ICP changes meaningfully.]
```

### Part B — Event taxonomy (the naming rules)

A taxonomy is the naming convention every event has to follow, decided once so fifty engineers don't invent fifty conventions.

```markdown
# Event Taxonomy

## Naming convention
[Object]_[Action], past tense, snake_case (or your team's chosen style —
pick ONE and write it down).
Examples: project_created, teammate_invited, message_sent, workout_completed

## Standard properties on every event
- user_id
- account_id / workspace_id
- timestamp (server-side, UTC)
- platform (web / ios / android / api)
- signup_date (for computing "days since signup" downstream)

## Event-specific properties
project_created: { project_id, template_used: bool, source: "checklist" | "nav" | "empty_state_cta" }
teammate_invited: { invited_email_domain, invite_method: "email" | "link" | "sso_bulk" }

## Events required for the activation metric
- project_created — fires the moment a project record is persisted server-side
- teammate_invited — fires when an invite is sent (not when accepted; track
  teammate_invite_accepted separately if you need it for lesson 8's flow)

## Events required for the surrounding funnel (context, not the metric itself)
signup_completed, first_login, onboarding_checklist_item_completed,
empty_state_viewed
```

### Part C — Tracking plan (who implements what, and how it's checked)

```markdown
# Tracking Plan

| Event               | Trigger point (code)              | Platforms       | Owner       | QA status |
|----------------------|-----------------------------------|------------------|-------------|-----------|
| project_created      | Server-side, on successful INSERT | web, ios, api    | @eng-name   | pending   |
| teammate_invited     | Server-side, on invite email send | web              | @eng-name   | pending   |

## QA checklist before shipping
- [ ] Event fires exactly once per real action (no double-fires on retry/refresh)
- [ ] Event does NOT fire on failed/rejected actions
- [ ] user_id and signup_date are present and correct on every event
- [ ] Fires consistently across every platform that supports the action
- [ ] Verified in the analytics tool (not just "the code shipped") with a
      real test account before marking done
```

Fire this off to whoever owns the analytics implementation (often an engineer, sometimes a dedicated analytics/growth engineer) with the taxonomy as the contract. The tracking plan is the thing that turns "we should track that" into a checked-off engineering task with an owner and a QA gate — without it, half of tracking plans rot as an unimplemented wishlist.

## Pitfalls

- **Skipping the cohort analysis and just guessing.** Picking "3 actions in 7 days" because it sounds like a reasonable onboarding goal, with no data behind it, means you've defined a checklist, not a metric grounded in what actually predicts retention.
- **Treating the correlation as proven cause.** Covered above, but it bears repeating because it's the trap senior teams fall into too: a metric doc that says "X causes activation" instead of "X correlates with activation, pending validation" quietly misleads every roadmap decision built on top of it.
- **Picking a metric that's really just a fingerprint of good-fit users.** If the winning signal is something like company size or a firmographic trait rather than an in-product action, you haven't found an activation lever — you've found a targeting insight. Keep those separate.
- **Defining the metric with events that don't exist yet — and never circling back to instrument them.** The metric doc says "activated = did X in Y days" but nobody ever built the event, so the dashboard just shows a permanent zero or, worse, a stale approximation nobody trusts.
- **Inconsistent event firing across platforms.** `project_created` fires on web but not on the mobile app's offline-sync path, silently undercounting activation for a whole segment of users and skewing every downstream analysis.
- **No standard properties, so nothing joins.** An event without `user_id`, `account_id`, and a timestamp tied to signup can't be joined against your user table, which means it can't answer "did this specific user hit the metric within Y days" — the whole point of the exercise.
- **Redefining the metric every quarter without re-running the analysis.** If the definition changes because someone had a hunch, not because you re-ran the cohort comparison, you lose the ability to compare activation rate over time — you're comparing apples to a different, undocumented fruit.
- **Overfitting to noise.** With enough candidate actions, cohort comparisons will always turn up *something* that looks like a gap by chance. Sanity-check any candidate against product intuition (does this plausibly relate to value?) and, ideally, check that it holds up on a second time period or a held-out sample before enshrining it.

## Terms used

- **Cohort analysis** — grouping users by a shared starting point (usually signup week/month) and comparing their behavior or outcomes over time; here, used to compare a retained cohort against a churned cohort.
- **Activation metric** — the specific, computable rule (typically "N actions within Y days") that defines whether a user counts as activated.
- **Correlation vs. causation** — a statistical relationship between two things (they move together) is not proof that one causes the other; cohort analysis can only establish correlation, an experiment is needed to test causation.
- **Event taxonomy** — the naming and structuring convention for analytics events (object/action naming, standard properties, event-specific properties) that keeps tracking consistent across a codebase and team.
- **Tracking plan** — the implementation document mapping each event to its trigger point, owning engineer, platforms, and QA status; turns a taxonomy into shipped, verified instrumentation.
- **Confound** — a hidden third factor (like "was already a motivated, good-fit user") that can make two unrelated things appear correlated.

## Going deeper

- Look up how growth teams at products you use publicly describe their "aha moment" or activation metric (many have shared blog posts on this) — compare the shape of their metric ("X actions in Y days") against the one you'd draft for your own product, and notice how specific and boring the good ones are.
- If your team has an existing analytics tool (Amplitude, Mixpanel, PostHog, or similar), look at how it natively supports cohort comparison and retention curves — this lesson's workflow is usually a built-in report type, not something you need custom SQL for.
- Read up on "North Star Metric" frameworks, which sit one level above activation metrics — they're useful for understanding how an activation metric should roll up into a single company-wide health number without confusing the two.

## Check yourself

<details><summary>Questions</summary>

1. Why does a good activation metric take the specific shape "N actions within Y days" rather than something like "user is engaged"?
2. Describe the three-step process for arriving at an activation metric, in order, and explain why doing them out of order causes problems.
3. What is the correlation trap, and what's the one thing that can actually resolve it (that cohort analysis alone cannot)?
4. Name three properties of a "good candidate action" for an activation metric, and explain why an action like "opened the settings page" might correlate with retention without being a good candidate.
5. What's the difference between an event taxonomy and a tracking plan, and why do you need both?

</details>

<details><summary>Answers</summary>

1. Because it's computable. "Engaged" is a fuzzy state that different people define differently and no dashboard can query directly; "did X, N times, within Y days" is a precise rule any analyst can turn into a query and any engineer can instrument events against.
2. First, mine retained-vs-churned cohorts for the action(s) that most sharply separate the two groups. Second, formalize the strongest signal into a bounded "X actions in Y time" rule. Third, instrument it with an event taxonomy and tracking plan so it's actually measurable going forward. Skipping step 1 gets you a guessed metric not grounded in real behavior; skipping step 3 gets you a metric definition nobody can compute.
3. The correlation trap is mistaking "this action correlates with retention" for "this action causes retention" — the action might just be a fingerprint of users who were already going to succeed (a confound). Cohort analysis alone can't resolve it because it's observational; only an experiment that manipulates completion of the action and checks whether retention actually moves (an A/B test) can test causation.
4. Any three of: it's an action not a state; it's plausibly close to the value delivered (not just a downstream symptom of being a good user); it's something the product can actually drive with a lever like a flow or nudge; the window is short enough to be useful for onboarding, not just long-run retention restated. "Opened the settings page" likely correlates because power users poke around settings out of general engagement — it's a fingerprint of already-committed users, not a step that plausibly creates that commitment.
5. The event taxonomy is the naming and structure convention — what events are called, what standard and event-specific properties they carry. The tracking plan is the implementation document that maps each taxonomy event to a real trigger point in the code, an owner, the platforms it needs to fire on, and a QA status. You need the taxonomy so events are named and shaped consistently; you need the tracking plan so the taxonomy actually gets built, shipped, and verified rather than staying a wishlist.

</details>

## TL;DR

- An activation metric should take the shape "user did X (N times) within Y days of signup" — specific, bounded, and computable, not a vibe like "engaged."
- Find the candidate action(s) via cohort analysis: compare what your retained cohort did in their early days against what your churned cohort did, and look for the sharpest gap.
- That gap is a correlation, not proof of cause — write the caveat into the metric doc itself, and treat the metric as a hypothesis pending an A/B test (lesson 10), not a settled fact.
- Watch for confounds: an action can correlate with retention just because it's a fingerprint of already-motivated users, not because it drives value.
- Good candidate actions are actions (not states), plausibly close to the product's aha moment, drivable by the product, and measured in a short window.
- Once you've drafted the metric, build the event taxonomy (naming convention + standard/event-specific properties) that gives it a vocabulary.
- Then write the tracking plan — trigger points, owners, platforms, and a QA checklist — so the taxonomy actually gets implemented and verified, not just documented.
- Consistent standard properties (user_id, account_id, timestamp, signup_date) are what let activation events join back to your user table and become a real, queryable rate.
- Keep the metric definition, taxonomy, and tracking plan in one shared doc so product, engineering, and data are all working off the same source of truth.
