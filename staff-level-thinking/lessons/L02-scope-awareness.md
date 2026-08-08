# Scope Awareness: Altitude, Blast Radius, and the Four Archetypes

> **Same title, wildly different altitude**: two engineers both called "staff" — one writes flawless code for one team, the other makes a call that shapes five teams for two years. The difference isn't competence. It's scope.

**Tier:** Beginner  ·  **Lesson handle:** A scope self-portrait — your current altitude in concrete terms (decisions owned, teams affected, blast radius), the archetype your context is actually asking for, and the one ring of scope just beyond your reach.

---

## Intuition

Picture two aircraft over the same city.

The first is a hobbyist drone. The pilot is skilled — really skilled. They can thread the drone through a gap in a fence, hold a hover in a crosswind, and land it on a dime. Their view from thirty feet up is detailed and vivid. They can see exactly which garden bed needs water and which fence post is rotting. But they can only see one backyard at a time. If a problem is happening three streets over, they have no idea. Their decisions affect the patch of ground directly below them.

The second is an air-traffic controller at altitude. They can't see individual fence posts. They're not trying to. What they can see is every aircraft in the airspace, the flows between them, the downstream ripple if one runway closes. A single decision they make — "hold that flight at gate B for twelve minutes" — cascades through departure slots, connection windows, and crew scheduling across a dozen aircraft. They aren't necessarily more skilled than the drone pilot at the precise craft of flying. They're operating at a different altitude, with a different blast radius.

Here is the thing that trips up most engineers: you don't get to choose your altitude once and wear it. Altitude is a function of which problem you pick up in a given moment. The air-traffic controller can crouch down and inspect a fence post. The drone pilot can, if they choose, start thinking about airspace flows. The altitude is not a badge. It's a mode of engagement, and it changes problem by problem.

When we talk about "staff-level scope," we're really asking: when you operate, what altitude are you flying at? How many people's work ripples when your judgment lands? How far does damage spread if you're wrong? And — crucially — are you choosing that altitude deliberately, or are you defaulting to the drone because you're good at the drone?

---

## What's actually happening

### The three honest questions of scope

Scope is not a feeling. It's not "I feel like I have broad scope this quarter." It's not your title, your total years of experience, or how many meetings you're in. Scope is the aggregate answer to three concrete questions, asked honestly:

**1. Which decisions do you genuinely own?**

Owning a decision means: if you make it and you're wrong, the correction is yours to make. Not someone else's. It means you are the tiebreaker, not the recommendation-maker. It means when you say "we're doing X," work starts without a second sign-off.

The honest version of this question is uncomfortable, because most of us — if we're being rigorous about it — own fewer decisions than we think. We influence many. We are consulted widely. We recommend things that usually get approved. But ownership means you hold the decision and its consequences, not that you shaped the process.

There is nothing wrong with being the person who shapes rather than owns — that is actually a large part of how senior technical influence works. But you need to be clear-eyed about which is which. Claiming ownership you only have influence over is one of the most common scope-inflation errors.

**2. Whose work does your judgment affect?**

If you make a call, whose tickets change? Whose sprint plans shift? Whose assumptions get invalidated? This is not the same as who you talked to. It's whose actual work — the thing in the queue, the thing getting built — depends on the quality of your thinking.

A staff engineer who sets the data-modeling convention for three teams is affecting the work of every engineer on those teams, every time they write a migration or design a new table. Even if they haven't spoken to most of those engineers this month. The judgment they exercised when they made that call is inside those engineers' daily work.

**3. How far does damage spread if you're wrong?**

This is the blast-radius question. Wrong in what way? You made an architecture call that makes scaling painful at 10x load — how many teams hit that wall? You set a testing philosophy that quietly decreases coverage over six months — how many systems get flaky? You gave the wrong read on a hiring decision — how many years does that shape?

Notice that blast radius is different from activity blast radius. You might send a lot of Slack messages that touch a lot of people. That's not blast radius in the scope sense. Blast radius is: when your *judgment* is wrong, how far does the damage propagate before anyone can catch and correct it?

These three questions — decisions owned, teams affected, blast-radius when wrong — give you a concrete, accurate picture of your current scope altitude.

### Scope is altitude, not title

Here is one of the more liberating and more unsettling ideas in this guide: your scope altitude is not fixed by your title. It's determined by the altitude at which you're actually operating on the problems you pick up.

A senior engineer who consistently picks up cross-team architectural decisions, owns them through execution, and whose judgment shapes two years of platform work is operating at staff altitude — regardless of their title. A staff engineer who consistently picks up only the problems on their immediate team, whose calls are reviewed and amended by others before anything ships, and whose blast radius is one team's sprint — is operating at senior altitude, regardless of what their badge says.

This sounds like it might be flattering to the senior and harsh to the staff. It's actually neither. It's clarifying for both. The senior engineer who discovers they're already operating at staff altitude can start advocating for that recognition from a grounded position. The staff engineer who discovers their operating altitude is lower than their title can diagnose why without shame — maybe the environment is constraining them, maybe they haven't yet been granted the room, maybe they're defaulting to what's comfortable — and then do something about it.

The practical implication is that you can shift your altitude problem by problem. You can't declare that you're operating at a higher scope. But you can choose to pick up a problem that, if you solve it well, will affect more teams, require you to own a real decision, and have a larger blast radius when wrong. Scope is grown by demonstrating judgment at a higher altitude, not by asserting it.

### The four classic archetypes

One of the most useful frameworks that has emerged from practitioners thinking carefully about senior technical work is the observation that "staff engineer" is not one job — it is several different shapes of job. The following four archetypes appear repeatedly in how organizations describe what their most senior individual contributors actually do. These are qualitative descriptions drawn from widely-shared practitioner thinking, not a formal taxonomy with sharp edges.

**Tech Lead**

The Tech Lead is rooted in a team. Their scope is, at its core, the technical execution of a product team or engineering team. They are the one who sets technical direction for that team's work, ensures the quality of what the team ships, unblocks team members, and carries the technical context that keeps the team moving coherently.

The scope shape here is deep and bounded. It's intense in the vertical dimension — the Tech Lead may hold enormous influence over every technical decision the team makes — but it's bounded by the team's surface area. A great Tech Lead is not trying to reach past the team; they're trying to make the team's execution as good as possible.

This is not a lesser scope than the others. The depth of impact inside a single high-leverage team can dwarf the shallow touch of a broader-but-thinner role. But it is a specific shape, and it matters to know that's the shape you're in.

**Architect**

The Architect operates across teams. Their scope is not bounded by any single team's work; it spans a platform, a domain, or a technical surface that multiple teams all build on. The Architect's currency is decisions that constrain or enable many teams simultaneously — an API contract, a data model, a security boundary, a build system design.

The scope shape is wide and relatively shallow in any one place. The Architect is typically not embedded in any single team's day-to-day; they're working at the level of where the teams' work has to cohere. They spend a lot of time in the seams between teams.

This shape carries a specific risk: without careful attention, the Architect becomes someone who influences without accountably owning. Good Architects solve this by being explicit about what decisions they own versus where they're consulting.

**Solver**

The Solver parachutes into the hardest problem. They're not defined by a team or a platform — they're defined by a category of difficulty. The organization has a problem that is genuinely intractable: a performance cliff that nobody has been able to crack, a migration that's been stuck for a year, an ambiguous technical bet that needs someone to go figure it out and come back with an answer. The Solver goes there, works the problem to ground, and then comes out.

The scope shape here is episodic and high-intensity. The blast radius of the Solver is large during the engagement — they may reshape the direction of something significant — but it's not continuous in the way the Tech Lead's or Architect's is. They're not maintaining an ongoing sphere of influence; they're landing force multipliers on specific hard problems.

This shape suits people who are genuinely energized by novelty and depth, and it suits organizations that have a recurring backlog of hard technical problems. The failure mode is an organization that says it has Solver problems but actually has Tech Lead vacancies — the Solver role becomes a way to avoid building leadership bench.

**Right Hand**

The Right Hand extends the reach of a senior organizational leader — a VP, a CTO, a Director who has more surface area than their attention can cover. They're not making independent decisions so much as making their principal's decisions land more precisely, more quickly, and with better technical grounding.

This scope shape is derivative in a specific way: the Right Hand's influence flows from and amplifies someone else's authority. This sounds like a limitation, but in practice it can be an enormously high-leverage position. The principal's decisions touch many things. The Right Hand's ability to carry those decisions accurately and helpfully across a large surface area is genuinely valuable scope — it's just scope that is bounded by the principal's mandate.

The failure mode is a Right Hand who drifts into executing their principal's whims rather than exercising their own technical judgment. The best Right Hands are not messengers; they're trusted translators who will push back when the principal's call is wrong.

### Each archetype is a shape, not an amount

It's tempting to rank these. Architect sounds bigger than Tech Lead. Right Hand sounds like it's just helping someone else. Solver sounds the most dramatic.

These are the wrong readings. Each archetype is a different shape of scope, and which shape is most valuable depends entirely on what your context is asking for.

An organization that has strong Architects but weak Tech Leads will see their platform decisions never actually land in execution. An organization with strong Tech Leads but no one capable of setting cross-team direction will fragment into well-executed silos. A company that has an enormous intractable problem blocking its roadmap may be getting more value from a single Solver than from ten other people. A CTO who trusts their Right Hand implicitly and delegates effectively can multiply their reach across a department in ways that no amount of direct attention could match.

The question is not "which archetype is highest level?" The question is "which shape does my context need right now, and is that the shape I'm actually occupying?"

### Reading which shape your environment is asking for

Every engineering organization is, at any given time, implicitly requesting certain shapes of scope. The request is rarely made explicit. You have to read it.

Signs the context is asking for a Tech Lead: there is a team that is technically coherent but under-directed; engineers are doing good work but in slightly different directions; there is no single person who owns the technical shape of what's being built.

Signs the context is asking for an Architect: two or more teams are building things that will have to interoperate but are making independent assumptions; there is no shared model for a domain that multiple teams need; seams are becoming visible as integration points fail or require escalation.

Signs the context is asking for a Solver: a problem has been on the priority list for a long time with no progress; attempts to staff it as a team project have not worked; the ambiguity or difficulty of the problem requires someone to go heads-down and not come up until there's an answer.

Signs the context is asking for a Right Hand: a senior leader has more surface area than their attention can hold; decisions are bottlenecking on that person; the organization would benefit from someone who can carry the leader's intent accurately into more places.

The quiet failure mode is archetype mismatch: you're doing excellent Architect work in a context that desperately needed a Tech Lead. You're being a hands-on Tech Lead when the organization actually needed you coordinating across three teams. You're solving the hard technical problem when the real need was someone to hold the seams together.

Mismatch is not always your fault. Organizations often don't know what they're asking for, or ask for the wrong thing. But if you can read the shape clearly, you can at least make a conscious choice — "I understand the context wants a Tech Lead shape, but here's why I think Architect work is what will actually help, and here's my case for that" — rather than drifting into mismatch by default.

### Scope is granted and grown, not declared

You cannot unilaterally expand your scope altitude. You can pick up higher-altitude work, but whether that work is acknowledged as yours — whether you're allowed to own decisions at that level, whether your calls are accepted rather than routed up — depends on whether you've demonstrated the judgment that earns that grant.

This plays out gradually. You make a call. It lands well. You make another call. It lands well again. People start deferring to you on those kinds of calls without routing them up. You have effectively been granted that scope ring — not by anyone announcing it, but by the accumulation of demonstrated judgment.

The inverse is also true. You can be given a title with broad scope, but if your judgment calls are frequently revisited, amended, or rejected, the actual operating scope you hold is narrower than the title suggests. The title is a hypothesis. The demonstrated judgment either confirms or disconfirms it over time.

This means two things practically. First: the way to grow your scope altitude is to handle the current ring well — not to skip past it. Showing that you can make good calls at the level you're at is what earns the next level. Trying to leap past it tends to produce calls that don't land, which pushes scope back down. Second: patience is structurally correct here, not just virtuous. You are building a track record. Track records take reps.

### The visibility-versus-importance trap

There is a specific gravitational pull that works against scope clarity, and it's worth naming explicitly here even though it gets a full lesson at Rung 4.

Problems near you are visible. Problems on your team, in your codebase, touching your immediate surface area — you can see them vividly. They announce themselves. They have names and tickets and people asking you about them. They are also often quite interesting, because they are problems in domains you know well.

Problems that would genuinely expand your scope altitude are frequently less visible. They're over there in the seams between teams, where nobody has quite named them yet. They're in the cross-cutting concern nobody owns. They're in the organizational dynamic that's quietly degrading alignment. They don't announce themselves with a ticket. They announce themselves as a general haze of friction that nobody has yet sharpened into a problem statement.

The result is a predictable pull: you solve the visible problem in front of you, which is also often the interesting problem in front of you, and you don't go find the higher-altitude problem that nobody gave you a ticket for. Your altitude stays low not because you can't operate higher, but because you're not looking for the higher-altitude work.

This is a foreshadowing of Rung 4, which is entirely about how to pick the highest-leverage problem rather than the most visible or most interesting one. For now, the point is simpler: when you do your scope self-portrait, notice whether your current work is primarily visible-and-interesting versus genuinely-high-altitude. The gap between those two is often diagnostic.

---

## The workflow (copy this)

This is the workflow for producing your scope self-portrait. Go through it slowly and honestly. The value is in the friction — if a step feels hard, that friction is the information.

**Step 1: Inventory your decisions.**

Write down every significant technical or organizational decision you've made in the last three months. Not opinions you shared. Not recommendations you gave. Decisions — where you were the one who called it, and where others proceeded on the basis of your call without a second sign-off.

For each one, mark it: Did you OWN this, or did you INFLUENCE this? Be ruthless. "I recommended X and they agreed" is influence. "I decided X and they built from that" is ownership — but only if there was no one above you who could have overridden it and didn't need to review it. If it went up the chain, you influenced.

**Step 2: Map who was affected.**

For each decision you owned, list the teams or people whose actual work was affected by it. Not who you talked to. Whose tickets changed? Whose designs were bounded or enabled by your call?

Count the distinct teams. Count the approximate headcount whose day-to-day work is shaped by your judgment.

**Step 3: Estimate your blast radius.**

For each decision you owned, ask: if I got this wrong, how far would the damage spread before it was caught and corrected? Would it be caught in the next sprint? The next quarter? Would one team feel it, or multiple? Would it be easy to reverse, or would it compound over time before anyone noticed?

You're not looking for a precise number. You're looking for a rough size class: blast radius contained to one team and reversible quickly; blast radius across two to three teams with medium reversal cost; blast radius across many teams or lasting more than a year.

**Step 4: Name your dominant archetype.**

Looking at your inventory — the shape of decisions you're owning, the surface area of your influence, the scope of your blast radius — which of the four archetypes most closely describes the shape of your actual work? Be honest. You might be doing Architect-flavored thinking but actually operating as a Tech Lead in terms of bounded scope. Name the shape you're actually in, not the shape you aspire to.

**Step 5: Read the context's request.**

Step back from your own role and look at your organization. What is it actually asking for right now? Which of the four shapes is it crying out for? Where are the seams breaking, the vacuums forming, the problems stuck?

This is a judgment call and it's okay if you're uncertain. Write down your best read and mark it as a read-in-progress, not a final answer.

**Step 6: Name the gap.**

Is there a mismatch between the shape you're occupying and the shape the context is asking for? Is the context asking for something you're not doing? Are you doing something the context doesn't actually need right now?

Also: what is the one ring of scope just beyond your current altitude? Not three rungs up. One. What is the smallest expansion of decisions owned, teams affected, or blast radius that would represent genuine scope growth for you?

---

## Produce the artifact

The scope self-portrait is a single document you can write in thirty to sixty minutes. Keep it to one page. Resist the temptation to make it comprehensive — this is a snapshot, not a memoir.

```
SCOPE SELF-PORTRAIT
As of: [date]

## Current Altitude

Decisions I genuinely own (not just influence):
- [Decision 1] — [who it affected] — [blast radius size class]
- [Decision 2] — [who it affected] — [blast radius size class]
- [Decision 3] — [who it affected] — [blast radius size class]

(If this list is short or the decisions are small, that is useful data, not a failure.)

Whose work my judgment currently shapes:
- Teams: [list teams]
- Approximate headcount whose daily work is bounded by my calls: [rough number]

Blast radius when I'm wrong:
- Largest blast radius I currently hold: [describe]
- Typical recovery window if I'm wrong: [days / weeks / months / years]

## My Dominant Archetype

The shape I am actually occupying right now:
[ ] Tech Lead (driving one team's technical execution)
[ ] Architect (setting direction across multiple teams)
[ ] Solver (parachuting into the hardest problem)
[ ] Right Hand (extending a senior leader's reach)

Why I named this shape (one or two sentences of honest evidence):
[...]

## The Context's Request

What shape my environment is actually asking for right now:
[ ] Tech Lead   [ ] Architect   [ ] Solver   [ ] Right Hand

Evidence for this read:
[...]

Match / mismatch: [Do these align? If not, what is the cost of the mismatch?]

## The Next Ring

One concrete expansion of scope that would represent genuine growth:
- New decisions to own: [...]
- New teams affected: [...]
- New blast radius: [...]

What would have to be true for that ring to be granted to me:
[...]
```

---

## Pitfalls

**Pitfall 1: Title inflation — "I'm staff so my scope is staff"**

The tell: You describe your scope by citing your title or level, not by listing decisions owned and teams affected. When asked to name a decision you genuinely owned last quarter, the examples are smaller than the title implies.

Fix: Separate the title from the operating altitude entirely. Do the scope self-portrait with your name and title redacted. If you'd give yourself the same scope rating with no title context, you're being accurate. If you'd score yourself lower, you're letting the title do work it shouldn't.

**Pitfall 2: Claiming ownership you only have influence over**

The tell: You describe decisions as "mine" that, if you trace the chain honestly, were ultimately made by someone above you who could have gone a different direction. Your calls were recommendations that got approved, not decisions that landed without review.

Fix: Apply the counterfactual question: "If I had given the opposite recommendation, what would have happened?" If the answer is "they would have thought about it harder and might have gone a different way," you have influence, not ownership. If the answer is "the same direction would have landed," your scope is even smaller than you thought. If the answer is "work would have started in the opposite direction," you have ownership.

**Pitfall 3: Archetype mismatch — doing excellent work in the wrong shape**

The tell: You're proud of what you're producing but the organization doesn't feel the impact you expect. You feel underrecognized even though you're working hard. Your work is technically excellent but doesn't seem to be what's actually needed.

Fix: Ask the context question explicitly. Talk to your manager or a senior peer: "I've been doing X. Is that the shape of contribution this team most needs right now? What would be most valuable?" Be genuinely open to the answer. If the context is asking for a Tech Lead and you've been doing Architect work, even excellent Architect work is misallocated.

**Pitfall 4: Reaching only for adjacent legible problems**

The tell: All the problems you're working on are ones that were handed to you, are visible on your team's board, or are in domains you already know deeply. Your scope self-portrait hasn't changed in two years. The problems you solve are uniformly interesting to you.

Fix: Deliberately look for the problems that nobody has yet named, in the seams between teams, in the cross-cutting concerns, in the frictions that people mention in passing but haven't escalated. High-altitude work tends not to arrive with a ticket. You have to go find it.

**Pitfall 5: Confusing activity blast radius with decision blast radius**

The tell: You cite how many people you interact with, how many meetings you're in, how many systems you've touched. The scope evidence is primarily about presence and visibility, not about the quality and consequences of your judgment.

Fix: For every piece of scope evidence you'd include in your self-portrait, ask: "Is this evidence of my decisions landing, or evidence of my presence?" Presence is a prerequisite for impact but it is not impact. The blast radius that counts is the radius of your *judgment* when it's wrong — not the radius of your activity.

**Pitfall 6: Treating the four archetypes as a ranking**

The tell: You describe yourself as "just a Tech Lead" or aspire to "become an Architect" as though Architect is categorically bigger. You have an internal hierarchy where Solver > Architect > Tech Lead > Right Hand.

Fix: Ask what the context needs. A brilliant Tech Lead in a context that desperately needed one is doing more valuable scope work than a mediocre Architect in a context that had no shortage of Architects. The question is always fit, not rank.

---

## Terms used

- **Scope**: The aggregate of decisions you own, teams whose work your judgment affects, and blast radius when you're wrong. Not a feeling; a concrete measure.

- **Altitude**: A metaphor for the level at which you're operating — how many people your decisions ripple through, how large your blast radius is. Altitude is not fixed; it changes problem by problem.

- **Blast radius**: How far damage spreads when your judgment is wrong, before it can be caught and corrected. Distinct from activity radius (how many people you interact with).

- **Decision ownership vs influence**: Ownership means you are the tiebreaker and the consequences are yours to correct. Influence means you shaped the process but someone else held final authority. Most engineers influence more than they own.

- **Staff archetypes (Tech Lead, Architect, Solver, Right Hand)**: Four qualitatively distinct shapes that senior individual contributor work takes in organizations, each with a different scope profile. Shapes, not rankings.

- **Tech Lead archetype**: The archetype rooted in a single team — driving that team's technical execution, coherence, and quality. Deep and bounded scope.

- **Architect archetype**: The archetype that spans multiple teams — setting direction on shared platforms, APIs, or technical surfaces that many teams build on. Wide and relatively shallow in any one place.

- **Solver archetype**: The archetype that parachutes into the hardest problem episodically. High-intensity, high-blast-radius during the engagement, not maintained continuously.

- **Right Hand archetype**: The archetype that extends a senior leader's reach — carrying their intent accurately and helpfully across a larger surface area than the leader can personally cover.

- **Scope is granted and grown, not declared**: You cannot unilaterally expand your operating scope altitude. The actual scope you hold is determined by whether others defer to your judgment on calls of a given altitude, which is earned through demonstrated judgment, not asserted.

- **Visibility vs importance**: The tendency for visible problems (nearby, well-named, interesting) to crowd out more important but less legible problems that may exist at higher altitude. A persistent pull against scope growth.

- **Counterfactual test**: "Would this have happened without me?" Applied to decision ownership: "If I had given the opposite recommendation, would the outcome have been different?" A way to separate real ownership from participation.

- **Archetype mismatch**: The failure mode of occupying one archetype shape while the context is asking for a different shape. Produces excellent work in the wrong direction.

- **Activity blast radius vs decision blast radius**: The difference between how many people you interact with (activity) and how far damage propagates when your *judgment* is wrong (decision blast radius). Only the latter counts for scope.

---

## Going deeper

**Read:**

Will Larson's writing on staff engineering archetypes offers more nuanced portraits of how these shapes play out across different organizational sizes and structures — particularly the tensions between them in growing companies. His qualitative framing has influenced how many practitioners think about this.

Tanya Reilly's "The Staff Engineer's Path" goes deep on the structural components of scope, especially how organizational context shapes which archetypes are viable and how scope gets constrained or expanded by team topology.

**Practice:**

Do the scope self-portrait now, before you feel ready. The discomfort of doing it with imperfect information is exactly the point — you want to surface where your picture of your own altitude is fuzzy, not wait until everything is clear.

Repeat it quarterly. The most useful signal from the self-portrait is not the snapshot itself but the delta — whether your owned decisions are growing, whether your blast radius is expanding, whether the gap between your archetype and the context's request is narrowing.

**Bridge to Rung 3 — Thinking in Leverage:**

Once you can see your altitude accurately — once you know which decisions you own, whose work you affect, and which archetype shape you're in — the natural next question is: of all the possible problems at your current altitude and the ring above it, which ones are worth picking up? That requires a different lens: not "what is my altitude?" but "which work at my altitude multiplies the most people's effectiveness?" That is the leverage question, and it's the subject of Rung 3.

The move from scope awareness to leverage thinking is the move from map-reading to navigation. First you get a clear picture of where you are and what altitude you can operate at. Then you start evaluating every piece of possible work by whether it adds your own output to the pile or multiplies the output of everyone around you. That distinction — additive versus multiplicative impact — is the central idea of the next rung, and your scope self-portrait is the foundation it stands on.
