# Rung 3 — Thinking in Leverage: Multipliers Over Addition

> **The central mental model shift of the role**: doing the task yourself gives the org one task's worth of value; the document, the default, or the decision that lets twenty people each go faster is a categorically different kind of contribution.

**Tier:** Novice  ·  **Lesson handle:** A leverage inventory of five moves available to you now, each tagged additive or multiplicative, the multiplier estimated (how many people, how much faster), and the cheapest high-leverage move starred.

---

## Intuition

Picture Archimedes standing at the edge of the sea, staring at a beached ship that forty men cannot budge. He does not recruit a forty-first man. He finds a long enough lever and a place to stand.

The lever does not make Archimedes stronger. It changes the relationship between his effort and the outcome. One pound of force at the long end moves many pounds of ship at the short end. The geometry of the system is doing work that no amount of additional pushing could do.

Now picture a stone arch — one of the Roman kind that has stood for two thousand years. Every stone in that arch matters. But the keystone at the top is not just "one more stone." Remove any of the lower blocks and you weaken the arch; remove the keystone and the whole thing falls. The keystone is load-bearing in a way that is not proportional to its size. Its position in the system gives it force-multiplying properties that an equivalent stone set somewhere else in the wall simply would not have.

This is the intuition you are building in this lesson. Most engineering work is bricklaying: valuable, necessary, honorable, additive. You put in a block, the wall gets one block taller. But some work is keystone work: it holds up, or speeds up, or un-blocks a large structure that could not function as well without it. The question staff-level engineers learn to ask before touching their keyboard is: "Am I about to lay a brick, or am I about to place a keystone?"

The honest answer is often "brick." That is fine. Bricks are necessary. The problem is when you are *always* laying bricks — when you never stop to ask whether the right move is to find the lever, find the fulcrum, and move a ship.

---

## What's actually happening

### Addition versus multiplication, defined concretely

When you write code, fix a bug, review a pull request, or investigate a production incident yourself, you are contributing *additively*. The output of your effort is one unit of work done. If you stop, the unit stops. Your throughput is bounded by your hours.

When you write a runbook that ten on-call engineers use every time a certain class of incident fires, you are contributing *multiplicatively*. You spent maybe four hours writing it. Over the next year, ten engineers each save thirty minutes of confusion on three incidents apiece. That is ninety hours of time you did not personally spend, but which your four hours unlocked. You contributed roughly twenty-three times your input.

The math does not have to be that clean. The point is that there is a structural difference between *I did the work* and *I made the work easier for many people to do*. One scales with your hours; the other scales with the size and effectiveness of the people using what you made.

Here are five engineering examples set side by side:

**Additive:**
- You implement the feature.
- You fix the flaky test.
- You review the PR and leave comments.
- You answer the question in Slack.
- You attend the meeting and give your perspective.

**Multiplicative:**
- You write the design document that tells three teams what the feature is supposed to do, so all their implementations align without further coordination.
- You find and fix the root cause of the class of flakiness, eliminating a dozen future tests from ever going flaky.
- You write a code review checklist that lets six engineers review at your standard without you being in the loop.
- You write a one-page FAQ that answers the question once, permanently, for everyone who will ever ask it.
- You cancel the meeting, write a decision record, and give everyone back ninety minutes a week.

Both columns produce value. The first column is not wrong. But a person whose contribution is entirely from the first column is not operating at staff level, because staff-level scope requires that your output compounds beyond your own throughput.

### The senior reflex versus the staff question

There is a reflex that gets you promoted to senior engineer: you see a problem, you fix it. You see a gap, you fill it. You see confusion, you resolve it. This reflex is reliable and fast, and it has served you well.

At staff level, this same reflex becomes a trap you have to consciously resist.

The senior reflex says: *there is a problem; I can solve it; I will solve it.*

The staff question says: *there is a problem; I could solve it; but is me solving it the highest-leverage use of me right now — or is the highest-leverage thing to make this problem get solved well without me?*

These sound similar but they produce very different behavior. The senior engineer dives in and does excellent work. The staff engineer first asks whether diving in is actually the right move. Maybe the right move is to write a guide so the next engineer can solve this class of problem unaided. Maybe it is to sit with the engineer who is already working on it and teach, rather than displace. Maybe it is to notice that this problem keeps recurring and document the decision that would prevent it from recurring at all.

None of those things feel as satisfying as solving the problem yourself. They are slower, they are less visible, and in the short term they look like "not working." The senior reflex resists them. The staff question forces you to sit with them.

This is not about ego suppression. It is about arithmetic. If you have thirty engineers around you, and you are the only person who solves this kind of problem, you have one problem-solver. If you make it possible for ten of those engineers to solve this kind of problem without you, you have ten problem-solvers. The org just got ten times better at this problem at the cost of you doing the slower, less visible thing.

### Forms of leverage

Leverage is not one thing. It takes several distinct forms, and recognizing all of them matters because you are likely systematically blind to some of them:

**Tools and automation.** A CI check that catches a whole class of mistake on every PR from every engineer forever. A script that automates a manual process each engineer runs six times a month. These multiply through repetition across people and time.

**Documents.** A design document. An onboarding guide. A decision record. An architectural overview. These multiply by eliminating the repeated cost of re-explaining, re-deciding, and re-aligning. Their leverage is asymmetric with their apparent glamour: a well-written one-page decision record can align three teams and eliminate a month of back-and-forth, but nobody is going to give you a promotion for it.

**Defaults.** A project template, a linter configuration, a starter repo, a standard library pattern — anything that makes the right choice the easy choice without requiring anyone to stop and think. These multiply through default behavior: people do not actively use them, they simply do not do the wrong thing.

**Removed obstacles.** A recurring meeting that was eating everyone's afternoons but producing nothing. An approval gate that required three signatures for a change that never actually needed review. A process step that made sense two years ago but now just adds latency. These multiply by giving back time to many people simultaneously.

**Decisions.** Resolving an ambiguity that has been silently blocking three teams. Calling a clear answer on a question that kept spawning meetings. These multiply by unblocking work that was stalled, often work you did not know was stalled because nobody escalated it.

**Taught skills.** Making an engineer capable of doing something they could not do before. Unlike the other forms, this one scales through the engineer's future output, not just a specific task. A skill taught well multiplies indefinitely.

### The math: why multipliers eventually dominate

At small scales, the difference between additive and multiplicative contribution is not dramatic. If you have five engineers and you eliminate one recurring meeting, the savings are modest. If you teach one of the five engineers a new skill, the compounding is limited.

At meaningful org size — tens of engineers, hundreds of dependent users, multiple teams working in the same codebase — the arithmetic flips entirely. A multiplier that gives thirty engineers an average of twenty minutes per day back is saving more than a hundred engineering-hours per week. Nothing you could accomplish additively in a week comes close.

But there is a critical qualifier, and it is one that engineers who think about leverage abstractly routinely miss: **the multiplier only counts if the multiplied people actually exist and actually go faster.**

This is the phantom multiplier problem. You built a tool that *theoretically* saves everyone an hour a week. But only two people adopted it because the setup was painful. You wrote a document that *in principle* answers the recurring question. But it is buried in a Confluence tree nobody navigates, so people keep asking in Slack. You made a decision that *could* unblock three teams. But you made it quietly in a design doc thread, and two of the three teams never saw it.

Leverage is potential energy until it is realized. The check is always: did the multiplied people actually move faster? If not, you built leverage-theater — the appearance of a multiplier without the substance.

### Sophistication bias: the subtle trap

Here is the trap that catches skilled engineers repeatedly: **you over-value sophisticated multipliers and under-value humble ones.**

The sophisticated multiplier is the internal platform, the clever abstraction layer, the generalized framework that "any team could use." It requires real engineering. It is interesting to design. It will make a good story in a performance review. You are proud of it.

The humble multiplier is the one-page decision record you write in an afternoon. The recurring meeting you propose cancelling. The FAQ document you draft for the most-repeated Slack question. The default project template you set up so new services start with the right configuration.

The humble multiplier is not interesting. It is not technically sophisticated. It will not win you admiration in a design review. Nobody will cite it as a great piece of engineering work.

It will also very frequently outperform the sophisticated multiplier on every metric that matters, because:

1. It ships in an afternoon instead of a quarter.
2. It requires zero adoption friction — people do not have to "use" a decision record; it just exists and they reference it.
3. It does not create a maintenance burden that eventually consumes the value it created.
4. It addresses a real, demonstrated pain point (the recurring question, the repeated meeting) rather than a hypothetical one.

The boring document that aligns three teams is not the same as a quarter of platform work in dollar terms, but in leverage terms it may beat it. The platform work takes three months and achieves adoption by two of the five intended teams, who use forty percent of its surface area and require ongoing support. The alignment document takes four hours and moves three teams out of a stall they have been in for six weeks. The arithmetic is not subtle.

This does not mean platform work is wrong. It means you should apply the same leverage analysis to it that you apply to everything else, and not give it a free pass because it feels important.

### Leverage as a spectrum, and estimation as the discipline

Leverage is not binary. It is a spectrum, and you should think about it as a rough quantitative estimate rather than a qualitative label.

The estimate has two components: *how many people* does this affect, and *how much faster* does each of them go (or: how much latency does it remove, or how much error does it prevent)?

You are not going to get these numbers right. That is not the point. The point is that making yourself put a number on it forces you to think. "This document will help maybe fifteen engineers avoid re-answering a question they each get twice a month, saving maybe ten minutes each time" is a rough estimate that you can reason about. "This platform will help teams ship faster" is not.

When you compare two potential investments and one has a real estimated multiplier and the other is vague, the vague one is usually the more sophisticated-sounding one. The discipline of estimation is a check on sophistication bias. It makes you honest about phantom multipliers before you commit your time.

The estimates should be honest and rough: "maybe five to ten people," "probably saves thirty minutes per instance," "unclear if this will actually get used." Uncertainty is fine; it should be stated. What you are avoiding is the soothing hand-wave of "this will help everyone" with no thought behind it.

### Distinguishing leverage from leverage-theater

Leverage-theater happens when the form of a multiplier exists but the substance does not.

The tell is usually: the work produces an artifact (a tool, a platform, a document, a framework) but there is no evidence that it moved anyone. Sometimes there is vanity-metric evidence — fifty engineers technically have access to the tool, the document has been viewed forty times — but no evidence of actual behavior change.

The test for real leverage is always counterfactual: *would those engineers have been slower, more error-prone, or more confused if this did not exist?* And the harder version: *are they actually faster, less error-prone, and less confused because it does exist?*

The counterfactual test is uncomfortable because sometimes the answer is "not really." The platform went mostly unused. The document answered a question nobody was actually asking. The cancelled meeting turned out to have been doing invisible coordination work that now falls back on individuals. Real leverage requires closing the loop — not just shipping the multiplier but checking whether it multiplied.

---

## The workflow (copy this)

This workflow produces the lesson's artifact: a leverage inventory. Run it whenever you have a block of discretionary time and want to decide what to work on next, or whenever you feel yourself defaulting to the most visible or most technically interesting problem at hand.

**Step 1: List your candidate moves.**
Write down five to seven things you could plausibly work on in the near term — a week or two of horizon. These can be tasks you already have, problems you have noticed, or investments you have been meaning to make. Do not filter yet. Include the glamorous and the unglamorous.

**Step 2: Tag each additive or multiplicative.**
For each candidate, ask: if I do this, who benefits — just me, or others too? If the benefit is mostly contained to one instance of one task, tag it additive. If the benefit repeats across people or time without proportional additional effort from you, tag it multiplicative.

**Step 3: Estimate the multiplier.**
For each multiplicative candidate, write two rough numbers: *N people affected* and *X hours/faster/errors-prevented per person per period*. Do not agonize over precision. Use ranges. Note explicitly if you are uncertain whether people will actually adopt or use the output. Mark phantom-multiplier risk where it exists.

**Step 4: Estimate the cost.**
How long does this take you? Is it a two-hour afternoon or a three-month project? Simpler and faster is not always better, but it matters enormously for the leverage ratio.

**Step 5: Find the cheapest high-leverage move.**
Look across your tagged and estimated list. Is there a multiplicative move with a meaningful multiplier that you could ship in a day or a week? If yes, that is almost always the one to start with. Star it. The insight here is that the cheapest high-leverage move is frequently one of the humble ones — the doc, the default, the decision — and it is frequently not the one you were planning to work on.

**Step 6: Gut-check for phantom multipliers.**
For each multiplicative candidate, ask: do the people I am estimating actually exist and are they actually blocked or slowed by the thing I am solving? If the answer is "I assume so but I have not checked," that is phantom-multiplier risk. Talk to one of those people before investing.

**Step 7: Commit, ship, and verify.**
Do the starred move. Then, two to four weeks later, ask: did it actually help? Did the multiplied people use it, move faster, avoid the error? If not, why not? Update your model of what leverage actually looks like in your context.

---

## Produce the artifact

Copy this template and fill it in for your current situation. You are looking for the starred row — the cheapest high-leverage move available to you right now.

```
LEVERAGE INVENTORY
Date: ___________
Context (team / project / horizon): ___________

| # | Candidate Move | Tag (A/M) | People Affected (N) | Faster/Saves (X) | My Cost | Phantom Risk? | Notes |
|---|----------------|-----------|---------------------|------------------|---------|---------------|-------|
| 1 |                |           |                     |                  |         |               |       |
| 2 |                |           |                     |                  |         |               |       |
| 3 |                |           |                     |                  |         |               |       |
| 4 |                |           |                     |                  |         |               |       |
| 5 |                |           |                     |                  |         |               |       |

STARRED MOVE (cheapest high-leverage): #___

Reason for star: ___________

Phantom-multiplier check: Have I talked to at least one of the N people to confirm they exist and are actually slowed/blocked? [ ] Yes — [ ] No, do this before starting.

Verification plan (how I will check, 2-4 weeks out, whether this actually moved people): ___________
```

**How to read the table:**
- Tag A = additive (value stays with you). Tag M = multiplicative (value copies to N people).
- "People Affected" for additive moves is 1 (you). For multiplicative, be honest: is this 3 people or 30?
- "Phantom Risk" is high if adoption requires people to change behavior, learn a new tool, or find and read something. Low if the benefit is automatic (a default, a removed blocker).
- The star does not always go to the highest N × X score. It goes to the best leverage *ratio* given your cost, weighted by phantom risk. A high-N move with high phantom risk often loses to a modest-N move with near-zero adoption friction.

**Example filled row:**
```
| 2 | Write FAQ for "how do I add a new service?" — asked 3x/week in Slack | M | ~12 engineers/quarter | ~45 min/instance, ~3 instances/eng/quarter | 3 hours | Low — they already have the question | Will ask 2 engineers to review before posting |
```
This row would get the star over a row like:
```
| 5 | Build internal scaffolding CLI for new services | M | ~12 engineers/quarter | ~90 min/instance | 3 weeks | High — requires install + learning new workflow | |
```
The scaffolding CLI has a larger per-instance savings, but the FAQ ships in three hours versus three weeks and has near-zero adoption friction. The FAQ is the cheapest high-leverage move.

---

## Pitfalls

**Pitfall 1: Sophistication bias**
The tell: you keep gravitating toward the platform, the framework, the clever abstraction — and the humble doc or the cancelled meeting feels beneath you.
Fix: Run the cost/leverage ratio explicitly. If the three-hour doc has a better ratio than the three-month platform, and the platform cannot articulate a concrete advantage other than "it's more elegant," do the doc. Elegance is not leverage.

**Pitfall 2: Phantom multipliers — people who will not actually use it**
The tell: your leverage estimate is based on "everyone could use this" rather than "I have talked to specific people who are specifically slowed by the thing I am solving and they have confirmed they would use this."
Fix: Before committing to any multiplicative investment larger than a day, talk to at least two of the people you are claiming as your N. Ask them directly: are you slowed by X? Would you use Y if it existed? Their answers will recalibrate your estimate and surface adoption risk early.

**Pitfall 3: Confusing your own speed-up with org speed-up**
The tell: your leverage argument is "this will make me so much faster that it's worth the time" — but the thing you are building is only used by you.
Fix: A personal productivity tool is additive by definition. It can still be the right call, but do not count it as a multiplier in your leverage inventory. If you want org leverage, the thing you build must be genuinely accessible and genuinely useful to others.

**Pitfall 4: Leverage that creates a maintenance tax**
The tell: the tool/platform/abstraction you shipped three months ago is now consuming ongoing support, bug-fix cycles, and documentation time at a rate that is eating the value it created.
Fix: Estimate lifetime cost, not just build cost. A tool that takes two weeks to build but requires four hours per month of maintenance in perpetuity is a different investment than one that runs untouched. Factor ongoing cost into your leverage ratio before you commit. And recognize that "I will keep maintaining it" is a bet on your own future availability — which is not guaranteed.

**Pitfall 5: Ignoring the cheapest move because it is unimpressive**
The tell: you look at the doc or the cancelled meeting and think "that is too simple, it cannot really be the right answer" — so you keep looking for a more technically interesting intervention.
Fix: The leverage inventory exercise is specifically designed to surface this. When you fill in the table and the cheapest high-leverage move is the humble one, trust the table. The test is not whether the move is impressive; it is whether it actually moves people. A three-hour document that aligns three teams is a better use of your next three hours than starting a project that will take three months and might not get adopted.

**Pitfall 6: Shipping the multiplier and never checking if it multiplied**
The tell: you write the doc, cancel the meeting, ship the tool — and then move on without ever asking whether it actually helped.
Fix: Every leverage investment should have a verification plan written before you start. "In three weeks I will ask two of the N people whether they used this and whether it saved them time." Close the loop. If the answer is "not really," that is not a failure — it is data. Update your model of what produces real leverage in your specific context.

---

## Terms used

- **Additive vs multiplicative impact:** Additive work produces value proportional to the time you spend on it. Multiplicative work produces value that scales with the number of people or instances it affects, beyond your direct time input.

- **Leverage:** The ratio of output (org value created) to input (your time and effort). High leverage means a small investment from you produces a large change in others' effectiveness. Low leverage means the ratio approaches one-to-one.

- **Multiplier:** The factor by which a piece of work amplifies an outcome. A multiplier of ten means roughly ten people moved faster, or one person moved ten times faster, because of what you made. Multipliers are always estimates.

- **Humble multipliers (docs, defaults, deleted meetings):** High-leverage moves that appear technically unimpressive — a written decision, a cancelled meeting, a default configuration — but which often produce better leverage ratios than more sophisticated investments because they are cheap to build and have low adoption friction.

- **Sophistication bias:** The tendency to over-value technically complex or impressive multipliers (platforms, frameworks, abstractions) and under-value simple ones (documents, decisions, removed process) because the simple ones feel beneath the role.

- **Leverage-theater:** Work that produces the *form* of a multiplier (a tool, a platform, a document) without the substance — because the multiplied people did not actually use it, did not actually exist in the numbers estimated, or did not actually move faster because of it.

- **Phantom multipliers:** A leverage estimate based on people who will not actually use or benefit from the work — because of adoption friction, lack of awareness, or a problem that was not real for them.

- **Counterfactual test:** The discipline of asking "would this have happened anyway without me?" applied to leverage: "would those engineers have been slower or more confused if this did not exist?" It is the check on whether you produced real leverage or just performed it.

- **Maintenance burden:** The ongoing cost (time, attention, support) required to keep a piece of infrastructure, tooling, or documentation alive and useful. High maintenance burden can consume the leverage value a multiplier created.

- **Output vs outcome:** Output is what you produced (a document, a tool, a commit). Outcome is what actually changed because you produced it (engineers moved faster, fewer errors, a decision unblocked). Leverage lives at the outcome level.

- **Who-else-could-do-it test:** A check on whether your time is truly required for a given piece of work, or whether someone else could do it adequately — freeing you for work that genuinely requires your specific position or judgment.

- **Opportunity cost:** What you give up by choosing one investment over another. Every hour spent on additive work is an hour not spent on multiplicative work. Leverage thinking is largely opportunity-cost thinking.

---

## Going deeper

**Read:**
The concept of leverage is not unique to engineering. You will find the same idea articulated in management literature under "force multipliers," in economics under "returns to scale," and in personal productivity under "high-leverage activities." What makes it staff-engineering-specific is that you are multiplying *other engineers' effectiveness*, which has a very different anatomy than multiplying revenue or personal output.

**Practice:**
Fill out a leverage inventory right now, before you go back to your normal work queue. Use whatever is sitting in front of you — the Slack messages, the sprint board, the things you have been meaning to get to. Just five rows. Tag each additive or multiplicative. Put a rough N and X on the multiplicative ones. Look for the starred move. Notice whether it is the thing you were planning to do next.

Do this exercise once a week for a month. The goal is not to always find a brilliant multiplier. The goal is to make the question automatic: *am I about to lay a brick, or is there a keystone move available to me right now?*

**Bridge to Rung 4:**
Perceiving leverage is a prerequisite for the next rung — *choosing* among leveraged options. Once you can look at a situation and see several multiplicative moves of varying cost and impact, you face a harder problem: how do you decide which one to prioritize? The answer turns out to require more than just a leverage ratio. It requires thinking about expected value, about which problems are actually important versus merely interesting, and about the cost of *not* solving a problem now versus deferring it. That is the work of Rung 4: Choosing the Highest-Leverage Problem.
