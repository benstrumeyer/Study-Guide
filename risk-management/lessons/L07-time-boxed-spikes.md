# Lesson 7 — Spikes: Buying Down Unknowns on Purpose

> **The map is not the territory**: When you cannot even place a risk on the grid because you don't understand it well enough to estimate it, you don't have a risk — you have a fiction dressed as a number.

**Tier:** Advanced  ·  **Lesson handle:** A spike card for one genuine unknown-unknown on a real project — crisp question, hard time box in days, answer-shaped definition of done, plus two sentences on what decision the answer informs and why this unknown warrants a spike while another is cheap enough to accept.

---

## Intuition

Picture a medieval army massing behind a ridge, preparing to march into territory the general has never personally scouted. The maps they have are hand-drawn from travellers' descriptions. The river crossing is marked with a confident line, but nobody in the column has actually forded it. The forest on the other side is shown as a tidy, crossable wood. The supply road is rumoured to be sound.

A wise general does not send sixty thousand soldiers, three weeks of supplies, and the entire spring campaign budget into that uncertainty. She sends three scouts — fast riders, travelling light, with a specific question to answer: "Is the river crossable at the ford in this season?" They go out for two days. They come back with an answer, not a bridge. The column does not move until they return.

That is a spike.

A spike is not a prototype you ship. It is not a tech investigation that slowly mutates into the real implementation. It is scouts going out with a question, a deadline, and the understanding that what they bring back is knowledge — not momentum, not code, not sunk cost. The army stays put until the answer arrives. If the ford is unpassable, you pivot cheaply now instead of discovering it with your boots already wet and supply lines stretched.

The deeper version of this analogy is a geological core sample. Before a construction company pours foundations for a skyscraper, geotechnical engineers drill narrow boreholes — sometimes dozens of them — extracting cylinders of earth they can hold and read. The drill rig is expensive. The boreholes are small. But they are infinitely cheaper than pouring a foundation and discovering mid-build that the bedrock is fifty feet lower than the soil survey suggested. The core sample's product is not a foundation. It is the answer to: "What are we actually building on?" That answer changes every downstream decision — foundation depth, materials, schedule, cost.

This is the spirit of the spike: a small, deliberate, time-bounded investigation designed to convert an unknown-unknown into a known quantity before you have committed irreversibly to the path that depends on it.

---

## What's actually happening

### The two flavors of ignorance

In risk management we talk about known-unknowns and unknown-unknowns, and the distinction matters enormously.

A **known-unknown** is a gap you are aware of. "We don't know exactly how long the migration will take, but we know it involves three steps and we've done similar migrations before." You can put this on the risk grid. You have enough surface area to estimate likelihood and impact, even roughly. Rungs 3 and 4 of this guide deal primarily with known-unknowns — ranking them, choosing responses.

An **unknown-unknown** is a gap you are not even aware of. You don't know what you don't know. Your mental model of the system, vendor, team, or technology has a blind spot you cannot see. The estimate you produce for the work downstream of this blind spot is not a real estimate — it's a fiction that happens to have a number attached. The number isn't wrong by ten percent; it might be wrong by a factor of five, or it might be categorically wrong in a direction you haven't imagined.

Unknown-unknowns are not equally dangerous. Some of them, if they bite you, cost a day of rework. Others invalidate the entire plan — the architecture has to change, the vendor can't support the use case, the integration is fundamentally incompatible with your security model. These are the ones you need to find before the army has marched. The rest you can accept: the cost of finding them proactively is greater than the cost of absorbing them if they materialize.

This is the first act of spike reasoning: distinguishing the **plan-invalidating** unknowns from the **absorb-and-continue** unknowns.

### Why you can't just estimate around them

The human instinct when facing an unknown is to apply a buffer. "I don't know how the third-party authentication system works, so I'll add twenty percent to the estimate." This is a trap. Buffers work on things you understand but can't perfectly predict — construction finishing times, review cycles, testing thoroughness. They don't work on blind spots.

If you have never integrated with a particular vendor's API and you don't know whether their rate limits will accommodate your use case, adding a time buffer does not reduce that risk. It just means you'll discover the problem later, with more code written, more architecture crystallized, and more stakeholder expectation set. The buffer bought you nothing except the feeling of having done something.

A spike attacks the uncertainty directly. Instead of estimating around it, you run a bounded investigation to collapse the unknown into a known. After the spike, you have an answer. The answer might be good news or bad news, but it's real information you can act on.

### What a spike actually is

A spike is a **time-boxed investigation whose product is an answer, not a feature**.

Every word in that definition is load-bearing.

**Time-boxed**: It has a hard end date, agreed in advance. Not "we'll look into this until we feel confident." Two days. Three days. A week at the outside for genuinely deep unknowns. The time box forces focus. It forces the team to define in advance what question they are actually asking, because you cannot know when to stop unless you know what done looks like.

**Investigation**: The activity is reading, experimenting, measuring, building throwaway proofs. It is not building the thing. The disposition of the person running the spike is fundamentally different from the disposition of someone implementing a feature. The implementer is building to keep. The investigator is building to learn, then discard.

**Whose product is an answer**: This is the hardest discipline. The output of a spike is a written answer to the question the spike was opened to answer. It is not a pull request, not a working prototype ready to merge, not a Jira ticket marked done because some code exists. It is a document — even if it's three paragraphs — that says: "We asked X. We found Y. Here is the evidence. This means Z for the plan."

### Examples of what spikes look like in practice

**Throwaway prototype**: The team suspects a particular rendering approach might be too slow for mobile devices at the data volumes the product will actually use. Nobody knows for certain. A spike: spend two days building the absolute minimum version of the rendering path — no real data, no production architecture — and measure it. Answer: "At ten thousand rows, frame rate drops below acceptable on mid-range Android. Our current architecture plan will not work." The prototype gets deleted. The plan changes. The cost was two days, not six weeks of implementation discovered to be wrong.

**Real load test**: An integration with a third-party service has been estimated on the assumption that the service can handle the call volume the application will generate. Nobody has verified this assumption. A spike: read the vendor's documented limits carefully, then run a synthetic load test against their sandbox environment within the documented test policies. Answer: "Their free tier caps at X requests per minute; our expected volume at launch is Y; we need to be on the paid tier and need to understand their burst behavior." This is factual, it changes the budget conversation, and it arrived before any production architecture was locked in.

**Integration end-to-end once**: A new data pipeline depends on a vendor's export format that the team has read documentation for but never actually seen in a live system. A spike: get access to a real export, even a small one, and trace it through the proposed transformation. Answer: "The documentation omits three fields that appear in real exports. One of them is critical to our deduplication logic and the format is not what we expected." Two days to find this. Potentially months of rework if found after the pipeline was built on the wrong assumption.

**Vendor documented limits**: Sometimes the spike is not running any code at all. It's reading the actual vendor documentation, the actual pricing pages, the actual SLA terms, and the actual support policies — not the marketing overview, the technical reference. Engineers routinely build on assumptions about third-party services that a careful two-hour reading of the real documentation would correct. This counts as a spike if it's the right unit of work to answer the question.

### Discipline one: The crisp question with an answer-shaped definition of done

A spike without a crisp question will wander. It will expand to fill the time. It will produce interesting exploration rather than decisive answers. The investigation team will learn things, but they will not necessarily learn the specific thing the plan depends on.

The discipline is to write the question before the spike starts, in a form that has a natural answer shape.

A bad spike question: "Investigate how the messaging service handles load."

A good spike question: "Can the messaging service sustain five hundred concurrent connections with less than two hundred milliseconds median latency at our projected launch volume, given their published rate limits?"

The good question has a yes-or-no answer with evidence. "Yes, tested in sandbox, median latency was ninety milliseconds at six hundred concurrent connections" or "No, we hit their connection ceiling at three hundred and latency spiked to eight hundred milliseconds." Either answer is actionable. The team knows what the answer looks like before the spike starts, which means they know when to stop.

This is called an **answer-shaped definition of done**. It is not "we feel confident" or "we've done enough research." It is: the question has been answered, and here is the evidence. The spike closes when the evidence exists.

### Discipline two: The sacred time box

The time box is the discipline that separates a spike from an implementation that starts before the real work is budgeted.

Here is what happens to spikes that don't have a sacred time box: The team starts investigating. The investigation is going well. It would be a shame to throw away the working code they've written to answer the question. The code is almost working end-to-end — why not just finish it? The spike becomes the implementation. The investigation's throwaway code becomes the production code, with all the shortcuts, the lack of error handling, the missing tests, the architectural compromises that are fine for a two-day experiment and disastrous in a five-year production system.

And crucially: you have not actually answered the question. You have built a thing, under the cover of a spike, without the cost of the spike appearing in the plan, and without the plan ever being revisited in light of what the spike was supposed to reveal.

A spike that stretches into the real implementation has failed. It has produced expensive work under a misleading name, usually on code that is not production-quality, in a process that bypassed the review and planning that would have caught the problems.

```mermaid
stateDiagram-v2
  [*] --> Open: crisp question + time box written
  Open --> Running: investigator begins
  Running --> Closed: time box expires
  Closed --> GoodNews: evidence supports the plan
  Closed --> BadNews: new risk added to register
  Closed --> Inconclusive: follow-up action defined
```
*A spike is in exactly one state — Running does not become Closed until the time box expires, whether or not the answer is ready.*

The sacred time box rule is: when the time box expires, the spike closes. If the answer is not yet available, that itself is information — "we needed more than three days to answer this question, which suggests the unknown is deeper than we thought." That's a signal to re-plan. If the code is in good shape and the team wants to keep it, that conversation happens in the open, with the plan in front of stakeholders, not by default because nobody stopped.

### Strategic sequencing: spend spikes where they hurt most

You cannot spike everything you don't know. There are always more unknowns than there is time to investigate them. The strategic question is: which unknowns are worth a spike?

The answer is: the ones that are simultaneously **high uncertainty** and **high impact** — specifically, plan-invalidating impact.

High uncertainty means your current estimate is genuinely a guess. You have no reference class, no prior experience, no analogous project to reason from. You're not saying "this will take two weeks, give or take." You're saying "this will take two weeks" while privately knowing you have no real basis for that number.

High impact means that if the guess is wrong, it doesn't just cost you days — it invalidates the architecture, the vendor relationship, the timeline, the business case. These are the unknown-unknowns where wrong news is news you need now, when the project is young and pivotable, not later when you are committed.

The sequencing rule is: spend spikes on the highest-uncertainty, highest-impact unknowns first. Run the scariest one before you start the real work. If it comes back with bad news, you want that bad news to arrive before you've made irreversible decisions. A project-killing finding at week two is a setback. The same finding at month six, with a full team staffed and architecture locked, might end the project entirely rather than redirecting it.

This is a form of options management. The earlier bad news arrives, the more options you still have. Pivot the architecture. Change vendors. Descope the feature. Kill the project before more money goes in. Every week of committed work is a week of optionality consumed. Spikes buy optionality back, but only if you run them before the options close.

### Not every unknown deserves a spike

The flip side of "spike your plan-invalidating unknowns" is that spiking everything is waste.

If an unknown is genuinely cheap to absorb — the cost of being wrong is a day of rework, the affected code is isolated, the fix is straightforward — spending three days investigating it upfront is a poor trade. Accept the risk. Build. If you're wrong, you'll fix it in an afternoon.

The test for whether an unknown deserves a spike:
- If the answer is "bad news," does it change the architecture, the vendor, the timeline, or the business case?
- Is my current estimate genuinely a guess, not a rough estimate with reasonable basis?
- Is the cost of the spike substantially less than the cost of discovering this wrong late?

If the answer to all three is yes, you have a spike candidate. If the first question is "no — it just costs us a couple of days," accept the risk and move on.

This is why spike strategy is an advanced skill rather than a beginner one. It requires you to have already done the work of rungs 1 through 6 — categorizing your risks, sizing them, choosing responses, building a register, watching for indicators — so that you can distinguish the plan-invalidating unknowns from the noise. Without that foundation, everything feels scary and nothing gets a spike, or everything gets a spike and nothing gets built.

---

## The workflow (copy this)

1. **Enumerate your unknowns** — Do a sweep of the current plan and find every place where your estimate is genuinely a guess. Not a rough estimate, not an estimate with uncertainty bounds — a fiction. Write each one down as a plain-English description of what you don't know.

2. **Filter for plan-invalidating ones** — For each unknown, ask: if the answer is worse than we assumed, does it invalidate the architecture, the vendor choice, the timeline, or the business case? If yes, it's a spike candidate. If no, it's an accept candidate.

3. **Write the crisp question** — For each spike candidate, write the question in answer-shaped form. It should be possible to answer it with "yes/no with evidence" or "it is X, and here is the measurement." If you can't write the question in this form, spend more time on step 3 before moving forward.

4. **Write the answer-shaped definition of done** — Define what done looks like before the spike starts. What specific evidence will close the spike? A measurement, a documented limit, a working (throwaway) integration, a read of actual contract terms? Write this down.

5. **Set the time box** — Assign a specific number of days, not a range. Agree on the hard stop before anyone starts. The time box should feel slightly uncomfortable — not so long that it becomes an investigation project, not so short that it produces no signal.

6. **Sequence by priority** — Order your spike candidates: highest uncertainty × highest impact first. Run the scariest spike before starting committed implementation. If the scariest spike comes back with bad news, let that reshape the plan before you've locked in architecture downstream of it.

7. **Run the spike** — The person assigned to the spike is in investigation mode, not implementation mode. They are building to learn and discard, not to keep. No production architecture decisions get locked during the spike.

8. **Produce the written answer** — At the close of the time box (not before, not after), the spike produces a written answer. At minimum: the question, the evidence gathered, the answer, and what it means for the plan. This answer gets reviewed and the plan gets updated before implementation begins.

9. **Update the risk register** — The spike's answer either retires the unknown (good news, we can proceed on solid ground) or surfaces a new known risk (bad news, which now goes on the register with a response) or changes priority on existing risks. Close the loop.

10. **Decide and proceed** — Make the explicit decision the spike was set up to inform. Don't let the answer just sit in a document while implementation continues on the old assumption. The spike only has value if its answer changes something.

---

## Produce the artifact

A spike card. Copy this template and fill it in for a real unknown-unknown on your current project.

```
SPIKE CARD

Title: [One-line name for the unknown]

Question:
[Write the exact question the spike will answer. It should be answerable
with "yes/no with evidence" or "the measured value is X." If you can't
write it in this form, keep rewriting until you can.]

Why this warrants a spike (not just accept):
[Two sentences: what plan-invalidating consequence would follow if the
answer is "bad news"? Why is the cost of finding out proactively worth
more than the cost of absorbing it later?]

Answer-shaped definition of done:
[What specific evidence closes this spike? A measurement, a documented
limit read from primary source, a working throwaway prototype with output
logged, a review of actual contract terms? "We feel confident" is not
a definition of done.]

Time box: [N] days   Assigned to: [Name]   Opens: [Date]   Closes: [Date]

What the answer informs:
[One sentence: which specific architectural decision, vendor choice,
timeline, or plan assumption does this answer update?]

Priority sequencing note:
[Is this the highest-uncertainty, highest-impact spike you have open?
If not, why is it being run before higher-priority ones?]

--- AT CLOSE ---

Answer:
[Yes / No / The value is X — with evidence]

Evidence:
[What was actually tested, measured, or read to produce this answer?]

Plan impact:
[What changes in the plan as a result of this answer? If nothing changes,
explain why not.]

Spike outcome:   [ ] Good news — proceed on solid ground
                 [ ] Bad news — new risk added to register: [link]
                 [ ] Inconclusive — reason: [note]; follow-up action: [action]
```

---

## Pitfalls

**Pitfall 1: A spike with no time box**
The tell: The spike is assigned but the closing date is "whenever we feel we've learned enough" or "when the prototype is working." No date exists in the ticket.
Fix: Before the spike opens, write the closing date on the card. Make it a hard stop, agreed by the team. If the spike can't be time-boxed because the question is too open-ended, the problem is not the time box — the problem is that you haven't written a crisp enough question yet. Go back to step 3.

**Pitfall 2: The output is code, not an answer**
The tell: The spike closes with a pull request, a merged prototype, or a ticket status of "done" because something was committed. The written answer to the spike's question does not exist, or exists only as a comment in the PR.
Fix: Make the written answer the only acceptable closing artifact. The spike is not done when code exists — it's done when the question is answered in writing with evidence attached. If code is the evidence, that's fine; the code can be in the PR, but the written answer must exist separately and explicitly.

**Pitfall 3: Spiking a cheap unknown while ignoring the expensive one**
The tell: The team is running spikes on things that are interesting and technically fun — UI rendering performance, a new database query optimizer — while a genuinely plan-invalidating unknown sits untouched because it's uncomfortable or politically difficult to raise.
Fix: Force the sequencing question: "Is this the highest-uncertainty, highest-impact unknown we have?" If the honest answer is no, pause and ask why the higher-priority spike is not open. Often the answer is discomfort — the expensive unknown might come back with bad news that someone doesn't want to hear. That is exactly the unknown you must spike first.

**Pitfall 4: Letting the spike become the implementation**
The tell: The spike time box expires. The code is "almost working." The engineer says "it would be a waste to throw this away." The spike ticket is closed and the same code is promoted to the implementation branch.
Fix: Before the spike opens, agree explicitly that the code produced by the spike will be deleted unless there is an explicit, conscious decision to promote it — made in the open, with the plan updated to reflect the scope. Throwaway code that becomes production code without review is one of the more reliable ways to accumulate production debt under time pressure.

**Pitfall 5: Never deciding what the answer changes**
The tell: The spike produces a thorough written answer. Everyone reads it. It gets filed. Implementation continues on the original plan. Six weeks later, someone asks "didn't we spike this?" and discovers the answer was never acted on.
Fix: The spike card must include "what the answer informs" — the specific decision it unlocks — and that decision must be explicitly revisited the day the spike closes. The answer only has value if it updates something. If the answer genuinely changes nothing about the plan, either the spike was answering the wrong question or the unknown was actually cheap enough to accept.

**Pitfall 6: Running all spikes serially when they could overlap**
The tell: The team has five spike candidates. They run them one by one, waiting for each to close before starting the next. The discovery phase takes five weeks.
Fix: Some spikes are independent of each other. If two unknowns don't feed into each other's answer, they can run in parallel with different owners. The constraint is only on spikes where one answer is a prerequisite for framing another question.

---

## Terms used

- **Unknown-unknown**: A gap in your understanding that you are not even aware of — you don't know what you don't know. Contrast with a known-unknown, where you are aware of the gap and can reason about it.

- **Known-unknown**: A gap in your knowledge that you are aware of. You can put it on the risk grid and apply a response strategy, even if the estimate is rough.

- **Spike**: A time-boxed investigation whose product is a written answer to a specific question, not a shippable feature or production code. Used to convert a plan-invalidating unknown-unknown into a known quantity.

- **Time box**: A hard, pre-agreed deadline for a spike or investigation. The box cannot be extended without an explicit, open decision. A spike that overruns its time box has failed a key discipline.

- **Definition of done**: For a spike, the specific evidence that closes the investigation. It is answer-shaped ("yes/no with evidence," or "the measured value is X") rather than effort-shaped ("we've done enough research").

- **Plan-invalidating unknown**: An unknown whose bad-news answer would require changing the architecture, vendor, timeline, or business case — not just adding a buffer or doing minor rework.

- **Risk register**: A living artifact (typically a table) tracking identified risks with owners, responses, and last-reviewed dates. Spike outcomes feed back into the register.

- **Risk**: An uncertain future event with a likelihood and an impact — not yet a problem, not yet an incident.

- **Accept**: A deliberate, conscious decision to take a risk without mitigation, because the cost of reducing it exceeds the expected cost of it materializing. Distinct from ignoring the risk.

- **Mitigate**: Taking action to reduce either the likelihood or the impact of a risk before it fires.

- **Concentration risk**: Excessive dependence on a single point — a person, vendor, system, or knowledge holder. Relevant to the bridge to Rung 8.

- **Single point of failure (SPOF)**: A component or dependency where failure cascades to total failure of the system, because there is no redundancy or fallover path.

- **Options with tradeoffs**: The framing used when communicating risk or unknowns to stakeholders — presenting multiple paths forward with their costs and consequences rather than a single answer.

- **Dependency**: An external system, service, vendor, or person whose behavior your plan depends on but does not control.

- **Stakeholder**: Anyone with a stake in the outcome of the project — not just users, but managers, downstream teams, executives, and customers.

---

## Going deeper

**Read:**
The XP/Agile literature on spikes (the term originated in Extreme Programming) is worth reading in primary sources. The key discipline — that spikes produce knowledge, not features — is simple to state and consistently violated in practice. Reading case studies of projects that let spikes become implementations gives you vocabulary for catching the pattern in your own team.

**Practice:**
Take your current project and do a genuine unknown-unknown sweep. Don't look for risks you already know about — those go on the register. Look specifically for places where your estimate is a fiction, where you have no real basis. For each one you find, practice writing the crisp question in answer-shaped form. Most people find this surprisingly hard the first few times. The difficulty of writing the question is a signal: if you can't write it, you don't understand the unknown well enough yet to spike it, and that's valuable information in itself.

**Practice:**
Run one spike card to completion — including the written answer and the explicit "what does this change" decision. The discipline of writing the closing answer before moving on is the hardest part and the most important. Do it once all the way through before you try to build it into team process.

**Bridge to Rung 8:**
Once you've sharpened your eye for unknowns with the spike lens, a particular class of structural risk becomes visible: not just "we don't know how this will behave" but "everything depends on this one thing." The integration that only one engineer understands. The vendor that handles all your authentication with no documented exit path. The architectural decision that, if it turns out to be wrong, requires rebuilding from the ground up.

This is **concentration risk** — risk that lives not in uncertainty about an external event, but in how tightly everything is coupled to a single point. You can spike an uncertain integration. You cannot spike your way out of an architecture where one component has no redundancy and one person holds all the knowledge. That requires a different analysis: mapping your single points of failure, measuring your bus factor, and reasoning about the cost of spreading the load before the load concentrates to breaking.

Rung 8 takes you into that terrain.
