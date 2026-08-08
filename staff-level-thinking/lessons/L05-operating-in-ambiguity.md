# L05 — Operating in Ambiguity: Clarity as the Deliverable

> **The fog doesn't lift on its own**: at staff level, the assignment is rarely a problem to solve — it's a fog to navigate, and the first deliverable is a beacon that lets everyone else move.

**Tier:** Intermediate  ·  **Lesson handle:** An ambiguity-to-clarity brief on a genuinely fuzzy problem — the problem framed in one paragraph, top unknowns listed, the assumptions you're proceeding on, an explicit success definition, and the uncertainties you're deliberately leaving unresolved.

---

## Intuition

Picture a harbor on a foggy morning. Ships are waiting offshore. Some captains know roughly where the dock is; others are guessing. No one can see the channel markers, and the fog shows no sign of burning off on its own. You have two options. You can wait — maybe the sun will come out, maybe someone else will figure it out, maybe you'll get better information eventually. Or you can row to where you think the channel entrance is and light a beacon. The beacon doesn't need to be perfect. Even a slightly misplaced beacon is better than nothing, because the other captains can now triangulate, argue about whether it's in the right spot, and collectively home in on the real entrance faster than any one of them would have alone.

That's what operating in ambiguity looks like at staff level. The fog is the situation: "deploys feel slow," "the architecture is fighting us," "those two teams keep colliding." No ticket. No acceptance criteria. No agreement that there's even a problem worth naming. You don't wait for the fog to lift. You light a beacon — you write down a framed version of what you think is happening, and suddenly everyone who has been silently confused has something to aim at, argue with, and improve.

Now switch analogies. You're a sculptor handed a rough block of marble and told "make something beautiful." A less experienced sculptor stares at it, unsure where to begin. A master sculptor looks at the block and says "there's a figure in there — I can see the shoulders and the tilt of the head." They name what they see inside the block. That naming is not the final sculpture, and it might be slightly wrong. But it lets everyone who's holding a chisel understand what to remove and what to preserve. Without the named figure, all the chiseling is just chipping. With it, it's carving.

Your job at rung 5 is to be the person who names the figure.

---

## What's Actually Happening

### Ambiguity at this altitude is the assignment, not a defect in it

At junior and senior levels, most of your work arrives pre-framed. Someone has already decided there is a bug, there is a feature, there is a refactor. The problem statement might be rough, but it exists. You get a ticket. You get a Slack message that at minimum has a subject. The framing was done upstream, usually by a manager, a tech lead, or whoever first got annoyed enough to put the issue into words.

At staff level, you're often the person farthest upstream. Problems reach you as vibes before they become statements. "Something feels off about how we're scaling this service." "Teams keep stepping on each other's migrations." "Our on-call burden has been creeping up and nobody knows why." These aren't underspecified tickets — they're pre-ticket. The problem hasn't been named yet. The question isn't "how do I solve this?" The question is "is there even a problem here, and if so, what is it?"

That ambiguity is not a defect in your working conditions. It's the reason you're in the room. Junior engineers solve defined problems. Senior engineers solve hard problems. Staff engineers define the problems worth solving. The ambiguity is the job.

### The senior reflex and why it fails here

If you arrived at staff from a strong senior engineering background — and most people do — you have a well-trained reflex that serves you constantly: when you see a problem, you start solving. You look for the first concrete thing you can act on. You find the thread you can pull. You write the code, or the design doc, or the proposal.

This reflex is genuinely good. It's what made you a strong engineer. But at rung 5 it has a failure mode that will quietly wreck your impact if you don't notice it.

The failure mode is this: you find the first concrete sub-problem inside a vague situation and you go deep on it, mistaking forward motion on a specific thing for progress on the actual problem. Your deploys feel slow, so you investigate the CI pipeline, find a flaky test suite that's adding seven minutes of wall time, and you fix it. Good work! Except the real reason deploys feel slow is that the deployment process requires three manual approvals across two teams who are never online at the same time, and shaving seven minutes off CI does nothing about that. You solved a real thing. You didn't solve the problem. And because you spent two weeks on CI, nobody spent two weeks on the approval bottleneck, which means the approval bottleneck is now two weeks more entrenched.

The senior reflex — find the concrete thread, pull it — will always give you somewhere to go in an ambiguous situation. That's its appeal. But motion isn't progress. Pulling a thread that feels real isn't the same as pulling the right thread.

### The staff move: frame before solving

The staff response to ambiguity looks almost passive from the outside, which is why it gets undervalued. You sit with the vague situation. You write things down. You talk to people — not to gather data for your already-formed hypothesis, but to let the hypothesis form. You make the problem legible before you try to make it smaller.

Concretely, the staff move has five components:

**Frame the problem in writing.** One paragraph. What is happening, why it seems to matter, and why it's a problem worth naming at all. This sounds easy. It is not. Most vague situations resist a single-paragraph framing because the paragraph will expose exactly what you don't yet understand. That exposure is useful. The paragraph doesn't need to be perfect; it needs to exist.

**Enumerate the unknowns.** Write down the things you don't know. Not a brainstorm — a deliberate list of the specific questions that currently make it impossible to know whether your framing is right or what the best response is. "We don't know if the slowness is perceived or measured." "We don't know whether Teams A and B are colliding on purpose or by accident." "We don't know if this has ever been different." Externalizing the unknowns does something important: it turns your private confusion into a shared map of the territory.

**Separate gating from non-gating uncertainty.** This is the move most people skip. Of your list of unknowns, some must be resolved before anything sensible can happen — these are gating. Others are interesting but won't change what you'd do next regardless of how they resolve — these are non-gating. Your job is to spend energy resolving the gating unknowns and explicitly, deliberately leave the non-gating ones fuzzy. This is not intellectual laziness. Resolving non-gating uncertainty for the comfort of knowing things is one of the most common ways smart people waste weeks.

**State your assumptions.** Every framing rests on assumptions you haven't verified. Write them down explicitly: "I'm assuming the pain is widespread and not just felt by one team." "I'm assuming this problem exists today and isn't a prediction about scale we haven't reached." Stated assumptions serve two functions. First, they allow other people to tell you when you're wrong — which is how you learn fastest. Second, they give everyone watching your work a clear signal about where the analysis might break.

**Define what success looks like.** Before any solution exists, write down how you'd know the problem was solved. This is harder than it sounds because vague problems produce vague success criteria. "The architecture stops fighting us" is not a success definition. "A team can make a schema change and deploy it in under two hours without coordinating with more than one other team" is a success definition. The specificity reveals what you actually care about. It also, usefully, exposes disagreements: sometimes two people have been working toward the same vague goal and discover they had completely different concrete pictures of what done looks like.

### Clarity as a deliverable, not a warm-up

Here is the hardest mindset shift at rung 5: the brief you produce at the end of this process is the deliverable. It is not a precursor to the real deliverable. It is not homework before the interesting work begins. It is, often, the highest-leverage thing you will produce in a given week.

This sounds wrong. Writing a document about what you don't know doesn't feel like shipping. But consider what happens when you don't do it. Twelve engineers and three managers are all working from private, slightly different mental models of what the problem is. Each of them is making decisions — about what to prioritize, what to deprioritize, what to mention in their one-on-ones, what to flag as risk — based on their own private framing. None of those framings are coordinated. Some contradict each other. Some are so thin that they're not really framings at all, just vibes.

Your brief doesn't give those twelve engineers a correct answer. It gives them a shared object to argue about. Suddenly the disagreements are visible. Suddenly the assumptions are on the table. Suddenly someone can say "I think your success definition is off because it doesn't account for the migration cost," and that feedback is worth three weeks of undirected work by everyone involved.

Code you write unblocks one engineer (you, deploying it) or maybe one team. A clarity brief unblocks everyone who was stuck on the same fog. That's a leverage ratio most individual technical contributions can't touch.

### The straw-man technique: start obviously wrong on purpose

There is a specific technique that experienced staff engineers reach for in ambiguous situations that seems backwards until you understand the psychology. When the problem is too undefined to get traction — when every discussion stays at the level of abstract principles, when nobody can agree on what to even write down — you write something deliberately wrong and put it in front of people.

This is called a straw-man proposal. You take a position you don't necessarily believe, you make it concrete and specific, and you put it in front of the room. "Here's one way to interpret this: the teams are colliding because we've never established who owns the shared migration table. Solution: we give Team A permanent ownership. They're accountable, they consult, but they have final say."

That proposal might be wrong. It's probably too simple. It definitely ignores something. But something interesting happens the moment it exists: people who couldn't articulate what they wanted can suddenly articulate why your proposal is wrong. "We can't give Team A ownership because they're the ones causing the collisions." "The table isn't really the problem — it's the deploy order." "That misses the part where the infra team also touches that table monthly."

People who struggle to produce a vision can respond fluently to a wrong concrete proposal. The straw-man converts their tacit, hard-to-verbalize knowledge into explicit, articulated objections. Those objections, collectively, are an extremely fast path to the real framing. You get more useful information in thirty minutes of reaction to a bad concrete proposal than in three hours of abstract discussion about what the problem might be.

The critical thing: everyone must understand that the straw-man is a navigation tool, not a recommendation. If you present it wrong — if it reads like a real proposal — you'll spend your time defending it instead of harvesting the reactions. Label it clearly. "This is a starting shape to react to, not a real proposal."

### Deciding what not to resolve: infinity vs. traction

Ambiguity is infinite. Any real problem, examined carefully enough, will produce a list of unknowns longer than you can address in a reasonable timeframe. You will never have complete information. The question isn't "when will I know enough?" — it's "what do I need to know to move forward responsibly?"

The skill here is gatedness. A gating uncertainty is one where the two possible answers would lead you to materially different actions. If the answer to "was this better eighteen months ago?" is yes, you investigate what changed. If the answer is no, you reframe whether this is regression or baseline. The answer matters to what happens next. That makes it gating.

A non-gating uncertainty is one where both possible answers leave you doing the same thing. "Was this a deliberate architectural decision or did it just accumulate?" is interesting and satisfying to know, but regardless of the answer, you're still going to document the current behavior, map the pain points, and propose some options. The answer doesn't change the next action. Don't spend a week on it.

This is uncomfortable because humans generally prefer resolution to ambiguity, especially engineers who are used to being right and thorough. Deliberately leaving things unresolved feels like incompleteness. It feels like you might look unprepared if someone asks. But leaving non-gating uncertainty unresolved is not incompleteness — it's triage. Acknowledging it explicitly in your brief ("we're not resolving this because it won't affect what we do next") is actually a signal of sophistication, not a gap. It shows you understand the difference between knowing things and needing to know things.

### The private-clarity failure mode

There is a failure mode that is so quiet and so common that many engineers never notice it happening to them. You do the work. You sit with the ambiguous situation, you think hard about it, you develop a real understanding of the problem, you can hold the whole thing in your head. You know what the gating unknowns are. You know which assumptions are load-bearing. You know what success looks like. You have clarity.

And you keep it to yourself.

Not intentionally. Not from hoarding. You just... move on to the next thing. You got the clarity you needed to proceed, and proceeding seems more important than writing anything down. Or you share it verbally in a meeting, once, and assume it's landed. Or you put it in a doc that nobody knows exists.

This is private clarity, and it does not count. Clarity that lives in one person's head does not unblock anyone else. It doesn't resolve the disagreements other people are silently having. It doesn't surface the assumptions others are making. It doesn't survive that person changing teams, going on vacation, or just getting too busy to repeat themselves.

Shared clarity is a social artifact. It has to be written down, in a place people can find it, with enough context that a person who wasn't in the original conversation can pick it up and actually understand the situation. The deliverable is not the thinking. The deliverable is the document that transfers the thinking.

This is also where the "resolved in my head" trap bites. You've been thinking about a problem for two weeks. Your internal model of it is rich and nuanced and has resolved a lot of the ambiguity. You write a brief that makes sense given your internal model, but which doesn't include enough of that model for a reader to follow your reasoning. To you it seems obvious. To them it reads like a conclusion without a case. The brief fails not because your thinking was wrong, but because the transfer failed.

---

## The Workflow (copy this)

This is the sequence to follow when you're handed a foggy situation — or when you notice you're in one.

**Step 1: Resist the first concrete thread for 24–48 hours.**
When a vague situation arrives, notice the first concrete sub-problem your brain reaches for. Don't pull it yet. Give yourself a short window to ask whether it's the right thread before committing to it. This doesn't mean doing nothing; it means doing reconnaissance instead of execution.

**Step 2: Talk to three to five people who are closest to the pain.**
Don't share your hypothesis yet. Ask questions that let them describe the situation in their own words. "What does it feel like from where you sit?" "When did this start mattering to you?" "What would better look like?" "What have you tried?" You're mapping the problem space, not confirming your model of it. Inconsistencies between what different people say are not noise — they're information.

**Step 3: Write the problem paragraph.**
One paragraph. What is happening, what it affects, and why it matters now. Write it for a reader who is smart but doesn't have context. This is harder than a list of bullets. The paragraph form forces you to express relationships and causality, not just list symptoms. If you can't write a coherent paragraph, you don't understand the problem well enough yet.

**Step 4: List the unknowns.**
Brainstorm everything you don't know that might bear on the problem. Don't filter yet. Get them all out. Aim for ten to fifteen items.

**Step 5: Sort the unknowns into gating and non-gating.**
For each unknown: "If the answer were X instead of Y, would I do anything materially different?" If yes, it's gating. If no, it's non-gating. Move the non-gating ones to a separate section. You're explicitly parking them, not pretending they don't exist.

**Step 6: Write your assumptions.**
What are you treating as true even though you haven't verified it? These are often the inverse of your gating unknowns — the things you're assuming away because you'd have to pause to verify them. Surface them. "I'm assuming the latency is server-side, not client-side." "I'm assuming both teams agree there's a problem." Label them as assumptions, not facts.

**Step 7: Write the success definition.**
Not "the problem is solved" — what specifically is true when the problem is solved? Make it concrete enough that two reasonable engineers reading it would agree on whether you'd hit it. If you can't write this, go back to step 3.

**Step 8: Draft the straw-man (if the group is stuck).**
If you've shared the brief and the response is still too abstract to make progress, write a concrete proposal you don't necessarily endorse and put it in front of the right people. Label it clearly as a navigation tool. Harvest the reactions.

**Step 9: Circulate the brief.**
Don't email it into a void. Walk it to the people who need to act on it. Let them push back. Update the brief with what you learn. The brief is not a press release; it's a live object until the situation resolves.

---

## Produce the Artifact

This is the ambiguity-to-clarity brief template. Fill in each section honestly. The power is in the constraints: one paragraph for the problem, five or fewer gating unknowns (if you have more, you haven't sorted ruthlessly enough), explicit assumptions, and a success definition specific enough to be falsifiable.

```markdown
## Ambiguity-to-Clarity Brief

**Date:** [date]  
**Author:** [your name]  
**Situation:** [one or two words — e.g., "Deploy latency" or "Team collision on migrations"]

---

### Problem (one paragraph)

[Describe what is happening, what it affects, and why it warrants attention now. Write for a
smart reader who has no context. Include the approximate scope — how many teams, services,
or people are affected. Do not propose a solution here.]

---

### Top Unknowns

**Gating** (must resolve before we can act sensibly):
1. [Unknown — frame as a question]
2. [Unknown]
3. [Unknown]

**Non-gating** (interesting but won't change next actions — explicitly parked):
- [Unknown]
- [Unknown]

---

### Assumptions I'm Proceeding On

- [Assumption — phrase as a statement, e.g., "The latency is server-side, not client-side"]
- [Assumption]
- [Assumption]
- [Assumption — flag if especially load-bearing]

---

### Success Definition

When this problem is resolved, the following is specifically true:

> [One to three sentences. Make it concrete enough that two engineers would agree on whether
> you've hit it. Prefer measurable or observable outcomes over adjectives like "better" or
> "improved."]

---

### Straw-Man (optional — use when group discussion is stuck)

[One concrete interpretation of the problem and a possible response. Label as a navigation
tool, not a recommendation. Include at least one reason you think it might be wrong.]

---

### What I'm Not Resolving (and why)

[List the non-gating unknowns you're deliberately leaving fuzzy. One sentence per item on
why they don't gate the decision. This section signals triage sophistication, not
incompleteness.]
```

---

## Pitfalls

**Pitfall 1: Analysis paralysis — researching instead of framing.**
The tell: you've been "gathering information" for two weeks and haven't written a paragraph about the problem yet. The research feels productive because you're learning things. But you're learning without structure, which means you'll need to repeat most of it once you do write the frame.
Fix: time-box the reconnaissance phase. Two to three days is usually enough to write a first paragraph and a first list of unknowns. You can do more research in response to specific gaps the brief surfaces. Don't make the brief contingent on finishing the research — make the research responsive to the brief.

**Pitfall 2: Solving before framing.**
The tell: you've already written a technical proposal and you're now writing the problem paragraph as the introduction to it. The framing is reverse-engineered from the solution you've already decided on.
Fix: write the problem paragraph and get one other person to read it before you open a design doc. If you can't explain the problem without referencing your solution, the framing isn't done yet.

**Pitfall 3: Resolving non-gating uncertainties for comfort.**
The tell: you're three weeks in and your list of unknowns is getting longer, not shorter, because every answer surfaces new questions. You feel like you're making progress because you're learning things. The brief hasn't moved.
Fix: apply the gatedness test explicitly. For every new unknown: "If the answer were different, would I do anything different?" If no, park it and move on. The goal is traction, not completeness.

**Pitfall 4: Private clarity — never making it legible.**
The tell: you can answer any question about the problem fluently in conversation, but there's no document anyone could read to get there independently. Your clarity lives in your head and in a series of Slack threads.
Fix: before you consider the framing phase done, ask yourself: "If I got hit by a bus tomorrow, could someone else pick up this brief and understand the situation well enough to take the next step?" If not, keep writing.

**Pitfall 5: The straw-man treated as a final proposal.**
The tell: you draft a straw-man, present it in a meeting, and the discussion immediately becomes about whether to implement it — people start adding requirements, raising implementation concerns, asking about timelines. The proposal has escaped its scaffolding.
Fix: state the straw-man's status explicitly and repeatedly. "This is a shape to react to — I want to know what's wrong with it, not whether to build it." Put it in the document header. If the conversation keeps treating it as a recommendation, stop the meeting and restate the frame.

**Pitfall 6: No explicit success definition.**
The tell: the brief describes the problem well, lists the unknowns, names the assumptions, but the "done" state is something like "the architecture feels better" or "teams are less frustrated." People sign off on the framing and work begins, but six months later there's a disagreement about whether the problem was solved.
Fix: write the success definition before anyone starts acting on the brief. If you genuinely can't write a concrete one, treat that as a red flag that the problem framing is still too abstract. The inability to define success is the fog telling you it's not done lifting.

---

## Terms Used

- **Ambiguity**: A state in which a problem's boundaries, causes, or correct response are genuinely unclear — not as a defect of communication but as the natural condition of problems at staff-and-above altitude.

- **Underspecified mandate**: An assignment that arrives without defined success criteria, acceptance conditions, or sometimes even agreement that a problem exists. The normal input at staff level.

- **Clarity as a deliverable**: The idea that a well-framed problem brief — enumerating unknowns, stating assumptions, defining success — is itself a shippable output with real leverage, not merely a warm-up to "real" work.

- **Framing the problem**: Writing down what is happening, what it affects, and why it matters in a form legible to someone who wasn't in the original conversation. The core act of operating in ambiguity.

- **Surfacing unknowns**: Externalizing — in writing — the specific questions whose answers you currently lack and that bear on what should happen next.

- **Stating assumptions**: Making explicit the things you're treating as true without verification. Stated assumptions let others correct you early and let future readers understand where your reasoning might break.

- **Success definition**: A concrete, specific description of what is true when the problem is resolved, specific enough that two engineers would agree whether it has been reached.

- **Straw-man proposal**: A deliberately concrete, possibly wrong proposal used to surface tacit knowledge and generate focused objections. A navigation tool, not a recommendation.

- **Gating vs. non-gating uncertainty**: A gating uncertainty is one whose resolution would materially change what you do next. A non-gating uncertainty is interesting but leaves your next action the same regardless of the answer. Non-gating uncertainties should be explicitly parked.

- **Private clarity vs. shared clarity**: Private clarity lives in one person's head and does not unblock others. Shared clarity is written, findable, and transferable to a reader who wasn't in the original conversation.

- **Analysis paralysis**: Sustained research or exploration that defers the act of framing, often because gathering information feels more productive than committing to a position.

- **Motion vs. progress**: Motion is activity — things happening, work being done. Progress is movement toward the actual goal. Pulling the wrong thread is motion without progress.

- **Leverage**: The ratio of impact produced to effort expended. A clarity brief has high leverage when it unblocks many people; individual code has lower leverage when others could have written it.

- **Multiplier**: Work or output that increases the effectiveness of others rather than merely adding your own contribution.

- **Opportunity cost**: What you give up by doing one thing instead of another. Spending three weeks resolving non-gating uncertainty has an opportunity cost of not resolving the gating uncertainty that actually matters.

---

## Going Deeper

**Read:**
The brief you produce in this rung — framed problem, ranked unknowns, stated assumptions, explicit success definition — is structurally very close to the artifact you'll produce in Rung 6: a technical direction document. The difference is that at Rung 5 the output is "here's what the problem is and what we need to know," and at Rung 6 the output is "here's the direction we should take, defended by explicit tradeoffs, with a real migration path." But they're built from the same instinct: make the invisible explicit, in writing, in a form that survives you not being in the room.

**Practice:**
Find a situation in your current work that has been discussed in meetings but not written down. It doesn't need to be enormous. Write the brief: one paragraph, unknowns sorted into gating and non-gating, assumptions, success definition. Share it with two or three people involved. Notice where they push back — that pushback is the fastest map you have to what the brief got wrong and what it got right.

**Bridge to Rung 6:** The document that thins the fog in Rung 5 is usually the seed of the technical direction document in Rung 6. Once you've framed the problem and enumerated the gating unknowns, the next question is: given what we now know, what direction should we take? That's where you move from "here's the problem clearly stated" to "here's a direction defended by explicit tradeoffs, with a concrete migration path, and a first-class option to build nothing." The brief and the direction document are the same genre of thinking, one step further along.
