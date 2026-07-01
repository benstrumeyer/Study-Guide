# Likelihood × Impact: Sizing What You Found

> **The list is not the plan**: fifteen risks on a page are noise until you rank them — and ranking them well means correcting the ways your intuition lies to you.

**Tier:** Novice  ·  **Lesson handle:** Size each Rung-2 risk with coarse likelihood and impact bands, plot them on a sketched 3×3 grid, produce a defensible ranked top-five, and name one risk that feels scarier than its rank and one more dangerous than it feels — explaining the intuition distortion in each.

---

## Intuition

Picture an emergency department at two in the morning. The waiting room has fifteen patients. Some are moaning loudly. One is hunched quietly in the corner. A child is crying near the door. The charge nurse cannot treat all fifteen simultaneously, and the attending physician has finite time and finite focus. The instinct — the deeply human instinct — is to move toward the loudest noise first, the most dramatic presentation, the patient whose suffering is most visible. That instinct kills people.

Triage exists precisely to override that instinct. The nurse does a rapid sweep not asking "who looks worst?" but "who is most likely to deteriorate beyond recovery in the next hour?" A patient screaming about a sprained ankle is not triaged ahead of a pale, silent patient with internal bleeding. The drama of the presentation is deliberately discounted. The probability of serious harm, weighted by the severity of that harm, is what orders the queue.

Risk sizing on a software project is the same act. After Rung 2 you have a raw list — fifteen, twenty, sometimes thirty risks discovered by sweeping the technical, dependency, schedule, scope, people, and external categories. That raw list is not actionable. It is a pile of ingredients, not a meal. To turn it into something you can work from, you have to answer two questions for each entry: how likely is this to actually happen, and if it does happen, how bad is the damage? Then you have to order the pile by something more defensible than gut feeling, because gut feeling — as we will see — is systematically wrong in the same direction every time.

The heat map, the likelihood-by-impact grid, is the formalized triage board. It is not a sophisticated statistical instrument. It is a forcing device for a conversation that would otherwise never happen clearly, and a corrective for the cognitive biases that make raw intuition a poor risk-ranking tool.

---

## What's actually happening

### The two axes

Every risk lives on two dimensions, and you need both to know what to do with it.

**Likelihood** is the probability that the risk fires during your project's horizon — where "fires" means the uncertain event actually occurs. This is not the probability that it will be bad if it fires; that is impact. Likelihood is purely "does it happen or not?" expressed as a rough frequency or a rough chance: will this probably happen, might it happen, or is it a remote possibility?

**Impact** is the magnitude of the damage if the risk does fire. Impact is typically measured in project terms: time lost, budget consumed, scope degraded, quality compromised, stakeholder trust broken, or — at the extreme — the project stops entirely. A risk that fires and costs two hours of rework has low impact. A risk that fires and invalidates three months of architectural decisions has high impact.

These two dimensions are independent. A risk can be highly likely but low impact — the sort of background friction you manage without drama. It can be unlikely but catastrophic — the black swan scenario. It can be medium on both — the most common shape of the risks that actually sink projects. The point is that neither dimension alone tells you what you need to know. A catastrophic risk with near-zero probability deserves less of your attention than a moderate risk with near-certainty of firing.

### The risk matrix

The risk matrix — also called a heat map — is a grid where one axis is likelihood and the other is impact. Each risk gets placed at the intersection of its likelihood band and its impact band. The cells in the top-right corner (high likelihood, high impact) are the priority risks, the ones demanding an active response. The cells in the bottom-left corner (low likelihood, low impact) are the risks you acknowledge and mostly ignore. The cells along the diagonal and toward the top-left and bottom-right represent the interesting cases where the two axes are pulling in different directions.

A 3×3 grid with Low, Medium, and High bands on each axis is the right level of resolution for most engineering projects. A 5×5 grid looks more precise but introduces false confidence: the difference between a "3" and a "4" on likelihood is not a real distinction you can defend. A 2×2 grid collapses nuance you actually need — it cannot distinguish between a moderate-likelihood, high-impact risk and a high-likelihood, moderate-impact risk, which are meaningfully different situations. Three bands on each axis gives you nine cells, enough to separate the genuinely urgent from the genuinely ignorable, with a middle zone for judgment.

### Coarse bands beat false precision

The single most important discipline in risk sizing is resisting the temptation to assign precise numbers. "There is a 23% chance this dependency will break" is not a more rigorous statement than "this dependency is moderately likely to break." It is a less honest statement, because it implies a calibration you do not have. You have not run this specific project with this specific team and this specific dependency a hundred times. You have no actuarial table. You are making an informed judgment, and an informed judgment deserves to be expressed as one.

Coarse bands do several things that false precision cannot. First, they are defensible in conversation. "I put this at medium likelihood because we've seen this vendor's API break on every major release and we have a major release coming" is a statement you can argue about productively. "I put this at 37%" invites the wrong argument — about the number itself, not about the underlying evidence. Second, coarse bands are honest about the error margin in your estimate. When you say "high likelihood," you are implicitly acknowledging that you mean somewhere in the upper third of the probability range, not a specific point. Third, coarse bands are stable. Risks do not need to be repriced every time new information arrives that doesn't actually change the band. A medium-likelihood risk that you get more information about might stay medium — you don't need to move it from 37% to 41%.

The right workflow: assign one of three labels — Low, Medium, High — to each axis, for each risk. If you cannot decide between two adjacent bands, put it in the higher one. When in doubt, err toward flagging rather than suppressing. The cost of overestimating a risk that never fires is a small amount of wasted attention. The cost of underestimating a risk that does fire can be the project.

### Relative ordering matters more than absolute numbers

Even your coarse-band assignments will be imprecise. That is fine. What you are building is a relative ordering: this risk matters more than that one, that risk can probably wait, this cluster of risks near the top-right deserves the team's active focus. The absolute position of any single risk on the grid is less important than whether the top-five risks you surface are actually the top five, and whether the risks you deprioritize are actually the ones you can afford to deprioritize.

This is why the grid is a tool for conversation, not a verdict. When you place a risk and a colleague pushes back — "I think that's higher likelihood than you're showing" — that is a productive disagreement. It surfaces information. You either update your estimate, or you learn something about why your colleague's mental model differs from yours, and you both leave the conversation with a clearer picture of what you're actually risking.

### Why the grid exists: human intuition is systematically miscalibrated

Here is the uncomfortable truth at the heart of this lesson: if you trust your gut to rank risks, you will make the same mistakes every time. Not random mistakes — the same ones, in the same direction. Human intuition around uncertainty is not broken in unpredictable ways; it is broken in documented, reproducible ways. The grid exists to correct for two of these patterns in particular.

**Over-weighting the dramatic but rare.**

Imagine you are estimating risks for a project that involves integrating with a third-party payments API. One risk is that the entire payments company goes bankrupt and disappears overnight, leaving your integration as dead code and requiring a months-long emergency rewrite. Another risk is that the API's rate limits are lower than documented and your load testing will fail two weeks before launch, requiring an architectural change to your queue design.

Which of these feels riskier? Most teams, in most planning conversations, will spend more time on the first one. It is vivid. It is catastrophic. It triggers a specific kind of anxiety — the total failure, the absolute worst case. The second risk feels more like an annoyance to be dealt with when it comes up.

But run the math in coarse bands. The payments company going bankrupt: unlikely (call it Low). The damage if it happens: severe, High impact. So this risk lands somewhere in the middle-left of your grid: Low likelihood, High impact. The rate-limit problem: you have encountered rate-limit surprises on the last three integrations your team has done. Medium-High likelihood. The damage is real: architectural rework, schedule slip, stress, maybe delayed launch. Medium-High impact. That risk sits in the top-right of your grid.

The dramatic bankruptcy scenario gets more emotional attention than the unglamorous rate-limit problem, but the rate-limit problem deserves more of your planning bandwidth. The grid corrects for the vividness of the catastrophe by forcing you to also ask: how likely is this, really?

This is not an argument for ignoring low-probability catastrophes. A genuine existential risk to the project — even at low probability — may still warrant a contingency plan. But it should not crowd out the Medium/Medium and Medium/High risks that are quietly and reliably waiting to fire.

**Under-weighting the boring but common.**

The flip side of over-weighting the dramatic is under-weighting the mundane. The boring risks — the ones that happen all the time, on almost every project, in almost exactly the same way — feel less like risks and more like background noise. They are so familiar that they have lost their capacity to trigger the anxiety that would actually prompt planning.

"The integration will probably take two weeks longer than estimated" is not a thrilling risk. It is not something anyone wants to flag in a planning meeting. It has happened on the last six integrations. It will probably happen on this one. But because it is not novel, not catastrophic, not vivid, it slides off the risk list and into the category of "things we all know will happen but don't formally track." And then it fires, and the schedule slips, and everyone is surprised — even though no one should be.

Common risks deserve explicit placement on the grid. If a risk has fired on your last three projects, that is evidence of High or at least Medium-High likelihood. The fact that it is boring does not make it safe. The fact that the impact each time was moderate and survivable does not mean you should not plan for it — it means the impact is Medium, not that you ignore it.

The grid forces the boring risks into visibility alongside the dramatic ones. A High-likelihood, Medium-impact risk that was never written down now has a cell in the top row of the grid, and it has to compete for attention on equal footing with the catastrophic scenario that felt more important.

**Planning around the worst imaginable case.**

There is a third pattern — subtler than the other two — that trips up more experienced teams. It is not exactly over-weighting the dramatic. It is something more specific: planning your mitigations and contingencies around the worst case you can imagine, rather than the worst case you should reasonably expect.

Consider a team building a service that depends on an external data feed. The worst imaginable case is that the feed disappears entirely and permanently, the vendor is unreachable, and the team has to rebuild years of historical data from scratch. This scenario is technically possible. A team in the grip of worst-case planning will spend significant effort designing an elaborate local data warehouse, a sync mechanism, a complete fallback data model — essentially replicating the vendor's entire data offering internally.

The reasonably expected worst case is something much more modest: the feed has occasional outages of a few hours. The data has quality issues on the margins. The schema changes without notice a couple of times a year. Each of these is manageable with a circuit breaker, a data validation layer, and a monitoring alert. The elaborate local warehouse is months of engineering work spent on a scenario that will almost certainly never happen, at the expense of actually shipping the thing.

Gold-plating against ghosts — spending resources to defend against the most extreme scenario rather than the realistic envelope — is a form of risk misallocation. It is driven by the same vivid-catastrophe bias as over-weighting the dramatic, but it shows up as over-engineering rather than over-worrying. The grid helps here too: if you have correctly placed "vendor disappears entirely and permanently" at Low likelihood, even with High impact, you know you should not be spending months on that scenario. A documented manual fallback and a vendor health check in your monitoring is probably proportionate. The full local warehouse is not.

### Trend: the axis you almost missed

One refinement that the basic 3×3 grid does not show, but that you should track mentally and note explicitly: trend. A risk is not a static point on the grid. Risks change over time. A low-likelihood risk that has been quietly worsening — the vendor whose health signals are deteriorating, the team member whose workload is increasing toward a danger zone, the architectural decision that more and more of the codebase now depends on — is more urgent than its current grid position suggests.

When you place a risk on the grid, ask: is this risk stable, trending better, or trending worse? A Medium/Medium risk that is stable can wait for your next scheduled review. A Medium/Medium risk that has been getting worse for three weeks needs attention now, before it moves to High/High and you no longer have options.

Trend does not get its own axis in a simple 3×3 grid, but it earns a note. In your risk table, a column or annotation for trend — stable, worsening, improving — prevents the grid from being a static snapshot you forget to update.

---

## The workflow (copy this)

**Step 1: Take your raw Rung-2 list.**
You should have a list of risks from your categorical sweep — technical, dependency, schedule, scope, people/knowledge, external. Number them if you haven't. If you have more than twenty, do a quick first pass to merge duplicates and drop anything that is so remote and so low-impact that writing it down adds no value. You are not trying to be exhaustive at the expense of being actionable.

**Step 2: For each risk, assign a likelihood band.**
Work through the list and assign Low, Medium, or High to each risk's likelihood. Ask yourself: given what I know about this project, this team, and this environment, how often would this event fire? Use evidence where you have it — past projects, known patterns, vendor track record. When you genuinely don't know, default to Medium. Do not agonize over the boundary cases; coarse and fast is better than precise and slow.

**Step 3: For each risk, assign an impact band.**
Now repeat the sweep, this time asking: if this fires, how bad is it? Low means it costs hours to days and does not threaten the project timeline or quality. Medium means it costs days to a couple of weeks, causes real pain, and requires replanning. High means it threatens the project's timeline, budget, or success criteria in a significant way — or in the worst cases, could cause the project to fail.

**Step 4: Plot the grid.**
Draw or sketch a 3×3 grid. Label the horizontal axis Likelihood (Low, Medium, High, left to right). Label the vertical axis Impact (Low, Medium, High, bottom to top). Place each risk number in the appropriate cell. If multiple risks land in the same cell, stack them.

**Step 5: Read off the top-right.**
The cell at High likelihood / High impact is your hottest zone. If anything is there, it is a fire, not a risk — it needs immediate attention. The cells adjacent to it — High/Medium, Medium/High — are your critical tier, the ones that need active mitigation plans. The diagonal from Medium/Medium to Low/Low is your watch-it tier. The bottom-left corner (Low/Low) is your acknowledge-and-ignore tier.

**Step 6: Produce your ranked top-five.**
Order the risks by working from top-right to bottom-left. Within the same cell, order by trend (worsening first) and by how early the risk could fire (earlier is more urgent). Write out your top five, one sentence each: the risk, its likelihood band, its impact band, and the trend note if relevant.

**Step 7: Apply the intuition check.**
Look at your ranked top-five and ask two questions. First: is there anything on the full list that feels more frightening than its grid position suggests? Name it. What is driving the feeling — is it catastrophic but rare? Now look at your grid position and confirm or update. Second: is there anything on the full list that is ranked high but feels less alarming than a first instinct would suggest? This is often the boring-but-common risk. Name it. Articulate why it is actually ranked where it is despite not feeling urgent.

This two-question check is not optional. It is the exercise that moves you from mechanically filling in a grid to actually calibrating your intuition over time. The ability to name your distortions is the skill. The grid is just the tool that surfaces them.

---

## Produce the artifact

The artifact for this lesson has three parts: a sized table, a sketched grid, and a ranked top-five with the intuition check.

```
RISK SIZING TABLE
=================

| # | Risk (one sentence)                            | Likelihood | Impact | Trend      |
|---|------------------------------------------------|------------|--------|------------|
| 1 | <paste your risk description from Rung 2>      | Low        | High   | Stable     |
| 2 | <paste your risk description>                  | High       | Medium | Worsening  |
| 3 | <paste your risk description>                  | Medium     | High   | Stable     |
| 4 | <paste your risk description>                  | High       | High   | Stable     |
| 5 | <paste your risk description>                  | Low        | Medium | Improving  |
| 6 | <paste your risk description>                  | Medium     | Medium | Stable     |
| 7 | <paste your risk description>                  | High       | Low    | Stable     |
| 8 | <paste your risk description>                  | Low        | Low    | Stable     |
...


SKETCHED 3×3 GRID
=================

         |  Low L  |  Med L  |  High L  |
---------|---------|---------|----------|
High I   |  #1     |  #3     |  #4      |
Med I    |         |  #6     |  #2      |
Low I    |  #8     |         |  #7      |


RANKED TOP-FIVE
===============

1. Risk #4 — [description] — High likelihood / High impact / Stable
   Why it leads: confirmed by [evidence]. Response needed: [placeholder].

2. Risk #2 — [description] — High likelihood / Medium impact / Worsening
   Why it ranks above #3: trend is worsening; could escalate before we can act.

3. Risk #3 — [description] — Medium likelihood / High impact / Stable
   Why it's third: high damage but not confirmed; spike or research warranted.

4. Risk #6 — [description] — Medium likelihood / Medium impact / Stable
   Solid middle-tier risk; needs owner and check-in cadence.

5. Risk #1 — [description] — Low likelihood / High impact / Stable
   On the list for awareness; disproportionate planning not warranted.


INTUITION CHECK
===============

Feels scarier than its rank:
Risk #1 — [description]. It feels alarming because [it involves a catastrophic,
complete failure scenario — vendor disappearing, architecture collapsing entirely].
But its likelihood is genuinely Low. The drama of the failure mode is doing the
work, not the probability. On the grid it belongs at Low/High, which is a
watch-it risk, not an act-now risk.

More dangerous than it feels:
Risk #2 — [description]. This one barely registered in conversation because it's
the same integration delay we've seen on every project. But we've seen it on
every project — that is the evidence for High likelihood. The impact is Medium,
not catastrophic, but it is certain enough that it needs a plan, not just
an acknowledgment.
```

Fill in the bracketed placeholders with your actual risks from Rung 2. The grid does not need to be a polished diagram — a hand-sketch photographed, a rough ASCII table, or a simple spreadsheet cell layout all serve the same purpose. The point is that every risk has a visible position relative to every other risk, and the top-right is unmistakable.

---

## Pitfalls

**Pitfall 1: Ranking by vividness.**
The tell: your top-ranked risks are the ones with the most dramatic failure stories, not the ones with the most credible combination of likelihood and impact. You can detect this by looking at your top-five and asking: are these the risks that came up most vividly in conversation, or the ones that scored highest on both axes? If the two lists match suspiciously well, you have probably been influenced by narrative rather than structure.
Fix: Do the axes separately. Assign all likelihoods before assigning any impacts. Then assign impacts. Then draw the grid. By splitting the two assignments, you prevent the overall "scariness" of a risk from contaminating either individual axis.

**Pitfall 2: False precision.**
The tell: your risk table has percentage probabilities, decimal impact scores, or any number that implies more resolution than your evidence supports. Team members are debating whether a risk is 35% or 40% likely rather than whether it is Medium or High. The conversation has moved from risk management to theater.
Fix: Enforce three-band vocabulary in every risk conversation. If someone says "I'd put this at about 60%," translate it to "so that's Medium-High, you'd say?" and write Medium. The conversation about underlying evidence is the value. The specific number is not.

**Pitfall 3: Planning for the worst imaginable case.**
The tell: your mitigation plans are sized for failure scenarios that would require a nearly perfect storm of bad events to materialize. You are spending weeks of engineering work on defenses against scenarios you have placed at Low likelihood on your own grid. The gold-plating is being justified by "well, it could happen."
Fix: Make a rule: mitigation effort should be roughly proportional to grid position. A Low/High risk gets a documented contingency and a monitoring check — not a multi-week engineering initiative. If you find yourself proposing significant investment in a Low-likelihood scenario, write down the argument explicitly and force a team discussion about proportionality.

**Pitfall 4: Ignoring trend.**
The tell: you sized all your risks three weeks ago, one risk has been quietly getting worse since then — the vendor's status page has had more incidents, the team member's other project is consuming more of their time, the integration timeline has slipped once already — but it is still sitting at its original grid position because no one has re-rated it.
Fix: Add a Trend column to your risk table and review it at every risk check-in. Any risk marked Worsening gets re-evaluated for both axes. A risk that was Medium/Medium three weeks ago and is now trending worse might already be High/Medium. Catching this before it fires is the entire point of the risk process.

**Pitfall 5: Conflating low impact with acceptable.**
The tell: the Low-impact column of your grid is populated with risks that have been essentially dismissed. No one is tracking them. The implicit assumption is that Low impact means "not worth paying attention to." But a High-likelihood, Low-impact risk that fires repeatedly is death by a thousand cuts — it drains time, morale, and focus in aggregate even if each individual firing is survivable.
Fix: Look at your High-likelihood, Low-impact risks separately. If there are several of them, ask: what is their combined impact if they all fire, as they probably will? If the aggregate is material, treat the cluster as a Medium-impact risk and design a shared mitigation.

**Pitfall 6: Treating the grid as a verdict rather than a conversation.**
The tell: the grid is produced by one person, distributed to the team, and treated as final. No one pushes back on individual placements. The sizing exercise happens in isolation rather than as a team conversation, and therefore fails to surface disagreements about what is actually likely or actually damaging.
Fix: Do the initial sizing in a group session or circulate it explicitly for pushback. The grid's value is proportional to the quality of the conversation it generates. A grid produced in silence and accepted without discussion is a document, not a management tool.

---

## Terms used

- **Risk**: An uncertain future event that, if it occurs, would affect a project's objectives. Not a problem that has already occurred — those are incidents.
- **Likelihood**: The probability or rough frequency with which a given risk event might occur during the project's time horizon. Expressed as a coarse band (Low, Medium, High) rather than a precise percentage.
- **Impact**: The magnitude of harm — in time, cost, scope, quality, or project viability — that would result if a risk fires.
- **Risk matrix**: A grid plotting risks by their likelihood and impact bands. Also called a heat map. Used to make relative priorities visible at a glance.
- **Heat map**: Another name for the risk matrix; the "heat" refers to the concentration of high-priority risks in the top-right corner of the grid.
- **Risk sizing**: The act of assigning likelihood and impact bands to each identified risk, and deriving a relative rank from those two dimensions.
- **Risk ranking**: The ordered list of risks by priority, derived from their grid positions. The output of the sizing exercise.
- **Coarse bands**: Three-level (Low/Medium/High) categorical labels used instead of precise probabilities. Honest about the limits of estimation while still supporting ordering.
- **Trend**: The direction a risk is moving over time — improving, stable, or worsening. A worsening risk at Medium/Medium may deserve more attention than a stable risk at High/Medium.
- **Priority**: The combined urgency of a risk, derived from its likelihood, impact, and trend. Determines the order in which risks receive attention and planning resources.
- **Gold-plating**: Spending engineering or planning effort on defenses against scenarios that are far more extreme than what is realistically likely. A form of risk misallocation driven by worst-case fixation.
- **Worst case**: The most extreme version of a risk's outcome. Relevant as a check, but should not drive mitigation sizing on its own without regard to likelihood.
- **Risk appetite**: The level of risk exposure a team or organization is willing to accept deliberately in pursuit of its goals. Affects which risks are accepted versus mitigated or avoided.
- **Deliberate risk-taking**: Consciously choosing to proceed despite a known risk, with eyes open about the potential downside. The opposite of ignoring the risk.
- **Calibration**: The accuracy with which an estimate reflects the true underlying uncertainty. Good calibration means your "Medium likelihood" estimates fire at roughly the rate you would expect; poor calibration means you are systematically too optimistic or too pessimistic.
- **Known-unknown**: A risk you know exists but whose probability and impact are uncertain. The sizing exercise is largely about known-unknowns.
- **Lagging indicator**: A signal you observe after a risk has already fired — the bug report, the missed deadline, the broken deploy. You find out too late to prevent the damage.
- **Risk category**: A grouping type for risks (technical, dependency, schedule, scope, people/knowledge, external) used in Rung 2 discovery to ensure systematic coverage.

---

## Going deeper

**Read:**
Kahneman's work on availability heuristic is the academic grounding for the over-weighting of dramatic events. His broader treatment of System 1 / System 2 thinking explains why gut feel is fast and wrong in predictable directions. You do not need to read the whole book to get the relevant ideas — the chapters on heuristics and biases are self-contained.

Philip Tetlock's work on forecasting calibration is the evidence base for why coarse bands often outperform precise numerical forecasts in practice for domain experts outside their core domain. The superforecaster research is especially relevant: the most accurate forecasters tend to use moderate probabilities more than extreme ones, and they update frequently rather than anchoring.

**Practice:**
Take a project you recently completed. Reconstruct a risk list from memory — what were the things you were worried about at the start? Now place them on a grid, with the benefit of hindsight for likelihood. Were your original intuitions calibrated? Which risks did you over-weight? Which ones fired that you underweighted? Doing this retrospective a few times builds a much more accurate intuition for coarse-band assignment on future projects.

Take a current project's risk list to a team member who was not involved in creating it. Ask them to do an independent sizing on the same risks. Compare grids. Where you disagree, discuss why — the disagreements are the most valuable signal.

**Bridge to Rung 4:**
You now have a ranked list of risks with grid positions. This is where many teams stop — they have a prioritized list, and it lives in a document somewhere. That is not enough. Each risk in your top tier is waiting for a decision: what are you going to do about it? Rung 4 introduces the four deliberate responses — avoid, mitigate, transfer, and accept — and gives you the framework to match each risk to the response that is proportionate to its size and the cost of addressing it. The ranked list you built here is the direct input to that decision. A risk at High/High with no assigned response is not managed risk; it is a time bomb with documentation.
