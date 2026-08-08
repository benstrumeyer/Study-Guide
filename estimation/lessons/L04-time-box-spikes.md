# L04 — Time-Box the Unknowns as Spikes: Buy Down Uncertainty Cheaply

> **The cheapest mistake you can make is betting a month of work on an assumption you could have checked in a day.**

**Tier:** Novice  ·  **Lesson handle:** A written spike for one named unknown — one-line question, fixed time-box, and the specific decision its result unlocks — then run and recorded.

---

## Intuition

Imagine your team is marching toward a river crossing. The map shows a bridge at mile fourteen. Your plan assumes the bridge is intact — you've scheduled the whole column to arrive by nightfall and make camp on the far bank. The timeline, the supply chain, the next five days of movement — all of it rests on that bridge being there.

Now ask yourself: how long would it take to send one scout ahead to check?

An hour. Two at most. The scout goes light, moves fast, and comes back with one thing: knowledge. Either the bridge is there and you proceed with confidence, or it's out and you re-plan before committing the whole column to a march that leads nowhere. The scout does not cross the river. The scout does not build a replacement bridge. The scout does not spend three days scouting the entire region looking for alternative crossings. The scout answers the specific question you sent them to answer, within the time you gave them, and reports back — even if the report is "I couldn't get close enough to see; here's what I found and what we should try next."

That scout is a spike.

In software, the bridge is whatever assumption underlies your estimate. Maybe it's "this third-party payment API will support the transaction flow we need." Maybe it's "we can run a background job at the frequency the feature requires without hitting rate limits." Maybe it's "the two legacy systems can be made to talk to each other." You've named the unknown (that's Rung 3). Now you need to do something about it before you stand in front of a stakeholder and say "we'll ship this in six weeks."

A spike is the simplest possible investigation you can run — bounded in time, driven by a specific question, and ending in a piece of knowledge rather than a piece of shippable software. It is a deliberate, explicit purchase of information. The cost is the time-box. The return is a better estimate, a narrowed range, or an early warning that you need to re-plan.

Done well, a spike is one of the highest-return activities in software development. Done poorly — no time-box, no clear question, no report — it becomes the invisible slip that turns a confident estimate into a disaster.

---

## What's Actually Happening

### What a spike is and is not

A spike is a **fixed-budget investigation**. Every word in that phrase matters.

**Fixed-budget** means the duration is set before the investigation begins, not after it ends. You are not spiking "until you figure it out." You are spiking for two hours, or half a day, or two days — and when the clock runs out, the spike is over. The investigation stops, and you report what you learned with the time you had.

**Investigation** means the output is knowledge, not production code. The code you write during a spike is throwaway. You might write a small proof-of-concept, a quick script that hits a real API endpoint, a stripped-down prototype that exercises the risky path — but none of it ships. You are not building; you are learning. The moment you find yourself thinking "this code is actually pretty good, I'll keep it," you have turned your spike into a rabbit hole.

This is a distinction that beginners consistently blur. The pull toward building is strong. You open the codebase to investigate whether a pattern will work, you start writing, it starts to feel real, and two days later you have something that looks like a feature but isn't tested, isn't integrated, and has consumed the entire time-box you thought you were using to answer a question. The spike delivered no estimate improvement. You just started the feature without permission.

The test is simple: **at the end of the spike, can you throw away everything you wrote and lose nothing except the knowledge in your head?** If yes, you spiked. If no, you started building.

### The question drives everything

A spike without a specific question is just unstructured exploration. It might be useful, but it is not a spike — it has no natural stopping condition, no way to declare success or failure, and no clear link to a decision.

A good spike question has three properties:

1. **It is answerable in the time-box.** "Can this payment API handle refunds?" is answerable in two hours. "Is this architecture correct?" is not.

2. **It is specific enough to generate a binary or ranged answer.** "Will the batch job complete within the SLA at expected data volumes?" produces "yes," "no," or "probably, within this range." "What should we do about the database?" produces a conversation, not a decision.

3. **It unlocks a specific downstream decision.** The best way to write a spike question is to finish the sentence: "We need to know X so that we can decide Y." If you can't fill in Y, the question probably isn't sharp enough.

Examples of spike questions that work:
- "Can the vendor webhook support multiple retry strategies, so we can decide whether to build our own retry layer or depend on theirs?"
- "What is the actual query time on the production-sized dataset, so we can decide whether to pursue the simple query approach or invest in a caching layer?"
- "Does the mobile SDK support background sync on iOS 16+, so we can decide whether our target platforms are feasible within this sprint cycle?"

Notice that each question has a clear time-bounded answer and a clear decision it feeds into. The spike is not open-ended research. It is a targeted probe aimed at a specific fork in the road.

### The two honesty rules

There are exactly two rules that keep spikes honest. Break either one and the spike stops being useful.

**Rule 1: Set the time-box before you start.**

This is not a guideline. It is the load-bearing constraint of the entire technique. If you set the box after the fact — "okay, I spent four hours, I'll call that my spike" — you have not time-boxed anything. You have just renamed however long you happened to investigate. The discipline of pre-committing to a duration is what prevents a probe from silently expanding into a feature.

Before you write the first line of spike code, or open the first documentation tab, you must write down: "This spike has a budget of ___." The budget should be small. Spikes measured in days should be unusual. Spikes measured in hours are the norm. The very fact that you find yourself thinking "I need a full week to spike this" is a signal — either the question is too broad, or the unknown is large enough that a spike alone won't resolve it and you need to escalate to a conversation about re-planning.

**Rule 2: Stop when the box is spent, and report — even if you don't have a clean answer.**

This is where most developers fail. The time runs out, and nothing feels resolved, so they keep going. "I just need two more hours." Two more hours becomes a day. The box was fiction.

When the time-box expires, you stop and report. The report does not need to be a full answer. It can be:

- "The bridge is there. We can proceed. Here's the revised estimate."
- "The bridge is out. We need to re-plan. Here are two options."
- "I couldn't confirm either way. Here's what I found, and here is the smallest next step that would give us a definitive answer."

That third outcome — partial clarity — is legitimate and valuable. It is honest. It tells the team that the unknown is bigger than one spike can resolve, and it gives them something concrete to act on. What is not legitimate is silence, or continuing past the time-box without telling anyone.

### Why blowing the time-box defeats the whole purpose

The reason teams run spikes is to buy down uncertainty cheaply. Cheap is the operative word. A spike that runs over is no longer cheap.

More importantly, a spike that overruns without a report is indistinguishable from a blind start on the feature. You have spent time, the timeline has moved, and you still don't have an estimate — you have a partial implementation you can't ship. You have turned a controlled probe into exactly the kind of open-ended slip the spike was meant to prevent.

There is also a subtler cost. When developers consistently blow time-boxes on spikes, the team stops trusting spikes as a planning tool. Managers who have watched "two-day spike" become "one-week exploration" three times in a row will stop approving spikes. The technique gets discredited not because it doesn't work but because it was never enforced. The whole value of the technique depends on the time-box being real.

### When to spike: before the commitment, not after

Timing matters enormously. The value of a spike is highest before you have committed to a date. Once you have made a commitment, the spike can still improve your execution, but it can no longer improve your estimate — you already gave the estimate.

The mental model is deliberate de-risking. You have a list of named unknowns from Rung 3. Some of them are scary enough that any estimate built on top of them is essentially fiction. Your job, before you commit, is to spend the smallest amount of time necessary to convert enough of those unknowns into knowns that your estimate reflects reality rather than hope.

This is a strategic purchase. You are spending a few hours or days now to avoid spending weeks re-planning later. The math almost always favors the spike. A two-hour probe that reveals a two-week re-plan is a much better outcome than a two-hour plan that turns into a two-week slip.

The pattern to avoid is spiking after you are already committed and already late. At that point the spike is not de-risking — it is discovering, too late, what you should have discovered before you made any promises. That spike can still tell you useful things, but it cannot buy back the trust you spent on an estimate built on an untested assumption.

### The three outcomes of a spike

Every spike ends in one of three ways, and all three are useful:

**1. Confirmed approach.** The unknown resolves cleanly. The API supports what you need. The query is fast enough. The migration path is clear. You have converted a known-unknown into a known-known. Your estimate narrows and you can commit with real confidence.

**2. Narrowed range.** The spike doesn't give you a definitive answer, but it gives you much better bounds. "We know it works for up to N records; above that we haven't tested, but the failure mode would be X, and we'd catch it at stage Y." Your range estimate tightens. You may need a second, smaller spike to close the remaining gap, or you may decide the remaining uncertainty is acceptable.

**3. "This is bigger than we thought — re-plan."** The spike reveals that the unknown is not just an unknown but a blocker, a scope change, or a fundamental architectural mismatch. This is the highest-value outcome, even though it feels bad. You have discovered in two hours what would otherwise have surfaced in week five. You can re-plan now, with most of your schedule still intact, rather than re-plan then, with the deadline bearing down and the team already exhausted.

None of these outcomes is failure. The only failure mode is a spike that ends with no report, or a spike that overran its box without acknowledgment.

```mermaid
flowchart TD
    Q["Named unknown, worst case moves the estimate 20%+"] --> B["Set the time-box before starting"]
    B --> I["Investigate within the box"]
    I --> S["Time-box expires - stop"]
    S --> O1["Confirmed approach<br/>estimate narrows"]
    S --> O2["Narrowed range<br/>bounds tighten, maybe a second spike"]
    S --> O3["Bigger than thought<br/>re-plan before committing"]
```
*Every spike ends in one of three reportable outcomes — the only failure mode is silence, not any particular answer.*

### The spectrum: from blind commit to rabbit hole

Spikes live on a spectrum between two failure modes, and the goal is to stay in the middle.

On one end: **blind commit**. You name the unknown, note that it's scary, and then give an estimate anyway with no investigation. The estimate is a guess dressed up as a plan. Sometimes you get lucky. More often you discover the real complexity mid-execution, when it's too late to adjust without pain.

On the other end: **unbounded rabbit hole**. You start investigating, find interesting things, follow threads, build more and more, lose track of the original question, and emerge days or weeks later with something that feels like progress but has consumed your entire margin. The rabbit hole is seductive because it always feels productive in the moment. You are learning! You are building! But without a question and a box, you have no way to know when you have learned enough.

In the middle: **the bounded spike**. Clear question. Pre-committed time-box. Investigation stops when the box runs out. Report delivered regardless of how clean the answer is. This is the technique. It is deliberately artificial — you are imposing a constraint that the work itself does not impose — because the constraint is what makes it useful as a planning tool.

---

## The Workflow (Copy This)

This is the procedure for turning a named unknown into a spike, running it, and recording the result.

**Step 1: Pick the scariest unknown.**

From your list of named unknowns (Rung 3 output), identify the one that, if it turns out badly, most threatens the estimate or the plan. This is not necessarily the unknown you find most interesting or most tractable. It is the one whose resolution most changes what you commit to.

Ask yourself: "If this unknown resolves in the worst-case direction, how does that change my estimate?" If the answer is "by more than 20%," that unknown deserves a spike before any commitment.

**Step 2: Write the question.**

In one sentence, state exactly what the spike needs to answer. Finish this sentence: "We need to know ___ so that we can decide ___."

Check that the question is answerable within your intended time-box. If it is not, narrow it. You can always run a second spike on the remainder.

**Step 3: Set the time-box.**

Before you write a single line of code or open a single documentation tab, write down the budget. State it as a duration, not a range. "Two hours." "Half a day." Not "two to four hours" — that is a soft box and will always expand to four.

The time-box should feel slightly too short. That is correct. The discomfort of a tight box is what keeps you focused on the question rather than on exploring interesting tangents.

**Step 4: Investigate.**

Work within the box. Write throwaway code, read documentation, run experiments, talk to a colleague who has relevant experience. Stay relentlessly focused on the question. Every time you find yourself thinking "oh, this is interesting" about something other than the question, notice it and return.

Keep loose notes as you go. You will need them for the report.

**Step 5: Stop when the box is spent.**

When the time-box expires, stop. Not "five more minutes." Stop.

If you are mid-sentence in a proof-of-concept, finish the sentence, record what it showed, and stop.

**Step 6: Report what you learned and update the estimate.**

Write down, in plain language:

- What you found out (even if partial)
- What decision this resolves, narrows, or defers
- Your revised estimate range for the work the spike was de-risking

If the spike revealed that you need a second spike to close the remaining gap, say so explicitly — including what question the second spike would answer and how long it would take.

Share this report with whoever needs to make the next planning decision. Do not let it live only in your head.

---

## Produce the Artifact

Here is the spike template. Fill it out before you start, then complete the bottom half when you're done.

```
SPIKE RECORD
============

Question
--------
We need to know: [one sentence — the specific thing being investigated]
So that we can decide: [one sentence — the downstream decision this unlocks]

Time-Box
--------
Budget: [e.g., 2 hours / 4 hours / 1 day]
Starts: [date/time]
Ends:   [date/time — set this before you start]

Approach
--------
[2-4 sentences on what you'll actually do to investigate: read docs, write a
prototype, run a query, talk to X, etc. Keep it short.]

--- run the spike ---

Result
------
What I found: [plain-English summary of what the investigation showed]

Outcome type (circle one): Confirmed approach / Narrowed range / Re-plan needed

Revised estimate for the related work:
  Before spike: [range or 'unknown']
  After spike:  [range, or 'still unclear — see next step']

Remaining uncertainty (if any):
  [What is still unknown, and how significant is it?]

Next step (if spike did not fully resolve the question):
  [The smallest thing that would close the remaining gap]

Notes / throwaway artifacts:
  [Where the scratch code lives, or 'discarded']
```

The goal is a document you could hand to your team lead in thirty seconds and they would understand: what you knew before, what you learned, and what you can now commit to.

---

## Pitfalls

**Pitfall 1: No time-box set before starting.**

The tell: you start the investigation and plan to "figure out how long it takes as you go." The box appears only after the work is done, defined as however long you happened to spend.

Fix: Make filling in the "Time-Box" section of the template non-negotiable before the first line of code or the first documentation tab. If you feel resistance to committing to a duration — "I don't know how long it'll take, that's why I'm spiking" — that resistance is the point. You are forcing yourself to make a bet, which is exactly what keeps the spike bounded. If you genuinely have no idea how long a minimal investigation would take, start with one hour and report whatever you have at the end of it.

---

**Pitfall 2: Gold-plating the spike into real work.**

The tell: you start writing throwaway code, it starts looking good, and you find yourself thinking about error handling, edge cases, or how it'll integrate with the rest of the system. The spike has become a feature in disguise.

Fix: When you notice this pull, stop and ask: "Can I throw all of this away right now and still have learned what I needed to learn?" If yes, throw it away — the spike is done. If no, recognize that you have started building, not investigating, and flag it explicitly. Either time-box the building properly or surface that the task was larger than expected. Never silently continue past the spike boundary.

---

**Pitfall 3: Spiking the easy unknown instead of the scary one.**

The tell: you have three named unknowns. One of them — probably the third-party integration or the performance constraint — could sink the whole plan. The other two are uncomfortable but probably fine. You spike the comfortable ones because they feel more tractable, and leave the scary one for "after we get started."

Fix: Apply the test explicitly: "If this unknown resolves badly, how much does it change the estimate?" Spike the one with the largest answer first. Spiking easy unknowns while avoiding scary ones is a form of optimism bias. It generates the feeling of progress without actually reducing the uncertainty that threatens the commitment.

---

**Pitfall 4: Spiking after you are already committed.**

The tell: you gave a date, work has begun, and now you are "spiking" the assumption you should have checked before making the commitment. The spike reveals a problem. There is no good news here — only varying degrees of bad news delivered at a time when you have the least flexibility to act.

Fix: Make spiking the scary unknowns a prerequisite for commitment, not an activity you fit in around delivery. Treat "I haven't spiked the risky parts yet" as a blocker on giving a date — the same way you'd treat "I haven't read the requirements yet" as a blocker on writing code. The spike is not optional preparation; it is what turns a guess into an estimate.

---

**Pitfall 5: No clear question — spiking "the problem area."**

The tell: the spike is defined as "investigate the authentication system" or "explore the data migration path." These are areas, not questions. They have no natural stopping condition and no clear link to a decision.

Fix: Refuse to start a spike until you can complete both halves of the sentence: "We need to know ___ so that we can decide ___." If you cannot fill in the second blank, the spike is not ready. The discipline of linking every investigation to a downstream decision is what makes spikes pay off as planning tools rather than just expensive learning exercises.

---

**Pitfall 6: Running the spike but not reporting.**

The tell: you investigate, you learn something, you absorb it privately and update your mental model. The plan or estimate never formally updates. Weeks later, someone makes a decision based on the old assumption because they did not know you'd checked it.

Fix: The spike is not complete until the report exists in writing and has reached whoever needs it for the next planning decision. Knowledge that lives only in your head has no planning value. Write the result down, even if it is two sentences. Share it. This is not bureaucracy — it is the minimum necessary to make the spike's findings usable.

---

## Terms Used

- **Spike** — A fixed-budget investigation whose deliverable is knowledge and a decision, not shippable code. The defining properties are a pre-set time-box, a specific question, and a report at the end regardless of how clean the answer is.

- **Time-box** — A pre-committed maximum duration for an activity. The box is set before starting and is treated as a hard stop, not a guideline. Its purpose is to prevent open-ended investigation from silently consuming schedule margin.

- **De-risking** — The deliberate act of reducing uncertainty before it can affect a commitment. Running a spike is a form of de-risking: you spend a small amount of time now to avoid a larger unplanned slip later.

- **Buy down uncertainty** — The framing of investigation as a strategic purchase. You are trading a bounded cost (the spike time-box) for a reduction in estimate uncertainty. The phrase emphasizes that this is a deliberate choice with a cost-benefit logic, not just "poking around."

- **Known-unknown** — An uncertainty you are aware of and have named. You know there is a gap in your knowledge; you do not yet know what fills it. Spikes are the tool for resolving known-unknowns.

- **Estimate** — A forecast of how long work will take or what it will cost, based on the information available at the time it is made. An estimate is not a promise. Its accuracy is bounded by what you know.

- **Commitment** — A promise made to another party about what will be delivered and when. Commitments carry accountability in a way that estimates do not. You should not commit to a date before spiking the unknowns that could invalidate it.

- **Planning fallacy** — The systematic tendency to underestimate how long tasks will take and overestimate how much will go right. Spiking scary unknowns before committing is one of the few techniques that actually combats the planning fallacy, because it converts assumption into evidence.

- **Decomposition** — Breaking a large piece of work into smaller, more tractable pieces. Spikes often reveal that a task decomposes differently than originally thought — more pieces, or different pieces, than the initial breakdown assumed.

- **Optimism bias** — The tendency to weight favorable outcomes more heavily than the evidence warrants. Skipping spikes on scary unknowns and assuming they'll work out is a direct expression of optimism bias.

- **Scope cut** — The decision to remove or defer a piece of work in order to recover schedule or reduce commitment risk. A spike that reveals "this is bigger than we thought" often leads to a scope cut — which is a good outcome because it happens before the commitment, not after.

---

## Going Deeper

**Read:** Almost any writing on the XP (Extreme Programming) practice of spikes will deepen your understanding of why the technique was formalized — Kent Beck's original framing emphasizes exactly the "buy knowledge, not features" distinction. The broader literature on de-risking investment decisions (particularly in project finance and staged-gate product development) uses the same underlying logic under different names.

**Practice:** Take one named unknown from a current or recent project — something you or the team hand-waved past. Write the spike record template for it retroactively: what the question would have been, what a reasonable time-box would have been, what you'd have found. Compare it to what actually happened. Most developers discover that they either never explicitly spiked the scary unknown (and paid for it mid-execution), or they ran an unbounded investigation that cost several times a reasonable time-box and still didn't end in a clean report.

**Practice:** Next time you are about to give an estimate, list the top two or three unknowns in the work. For each one, fill in: "We need to know ___ so we can decide ___." For any unknown whose bad resolution would move your estimate by more than 20%, plan a spike before committing.

**Bridge to Rung 5:** Running a spike narrows your uncertainty, but it almost never eliminates it. After the best spike, you still have a range of plausible outcomes — not a single number. Rung 5 is about making that range explicit. Instead of collapsing your thinking to "the spike told me this will take about three weeks," you learn to say "best case two weeks, most likely three and a half, worst case six — and here is which task is carrying the fat tail." A good spike produces the raw material for a range estimate. The next rung shows you how to construct and communicate that range with enough precision to actually be useful.

The two lessons are deeply complementary: Rung 4 is about reducing the magnitude of your uncertainty before you commit. Rung 5 is about representing the uncertainty that remains after you've done your best to reduce it. Both are necessary. Neither is sufficient alone.
