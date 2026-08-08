# L04 — Options, Honestly Weighed

> **A one-option doc is a memo announcing a decision**: real alternatives are an invitation to think — and the difference shows.

**Tier:** Novice  ·  **Lesson handle:** An options section with three real alternatives (including do-nothing), each with buys/costs/when-it-wins and a one-sentence steelman, every load-bearing claim tagged fact/estimate/guess.

---

## Intuition

Imagine you're on a hiring panel. The recruiter sends over three candidates. You skim the packets. Candidate A gets a full two-page writeup: detailed project history, glowing quotes from references, a worked example of how they'd solve your actual problem. Candidate B gets a paragraph. Candidate C gets two sentences, one of which is "may not be a cultural fit."

You haven't even met them yet and you already know how this ends. The comparison wasn't designed to help you choose — it was designed to shepherd you to a conclusion someone had already reached. The other two candidates are warm bodies, there to make the headcount look like a real search.

That is exactly what a rigged options section feels like to an experienced reader. The author has a preferred option. They need the doc to look like it considered alternatives. So they conjure two sacrificial choices — one too expensive, one too risky, neither genuinely argued — and then walk the reader through why the preferred option wins. Every time.

Experienced reviewers recognize this pattern instantly, and when they do, something quietly breaks. They stop reading the options as analysis and start reading them as advocacy. They stop asking "which choice is best" and start asking "what is this person trying to get me to approve." The doc loses its function as a thinking tool and becomes a political document. Worse: once you catch a writer rigging one comparison, you carry that suspicion into every doc they ever write. The trust cost compounds.

```mermaid
stateDiagram-v2
    [*] --> TrustingReader
    TrustingReader --> ReadingAsAnalysis : opens the doc
    ReadingAsAnalysis --> DetectsRigging : spots sacrificial options
    DetectsRigging --> ReadingAsAdvocacy : "what is this selling me?"
    ReadingAsAdvocacy --> PermanentSuspicion : carried into every future doc
```
*Once a reviewer catches the rig, they don't just distrust this doc — they distrust the next one too.*

The antidote is not elaborate. It is three things:

First, generate at least three options that are genuinely different from each other — not three flavors of the same idea wearing different hats.

Second, argue each one as if you were its advocate. What does it buy? What does it cost? Under what real-world conditions would a reasonable person choose it? If you cannot describe a world where the rejected option wins, you do not understand it well enough to reject it, or you are strawmanning it.

Third, label your load-bearing claims by confidence — fact, estimate, or guess — so reviewers can attack your weakest reasoning instead of your conclusion.

That is the whole lesson. The rest of this doc is the mechanics.

---

## What's actually happening

### Why three options, and why do-nothing must be one of them

The minimum viable options section contains three entries. Not two, not five — three as a floor.

Two options is a false binary. "We either do X or we do Y" almost always papers over a richer possibility space. When a reader sees only two choices, the natural question is "what else?" and that question derails the review into brainstorming mode instead of evaluation mode. Three options signals that the author explored the space enough to find meaningfully different positions.

But the count is less important than the content. The three options need to be genuinely different along at least one important axis — cost, reversibility, speed, risk, scope. Three options that are all "rebuild the thing at different levels of ambition" are a false trichotomy: three flavors of the same idea, dressed up to look like real choice.

The mandatory option is do-nothing — or more precisely, do-nothing-new: keep the current approach, accept the current pain, and let the problem ride. This option must be argued honestly, not as a straw man.

Do-nothing earns its place for two reasons. Practically, it is almost always available, which means omitting it is a subtle form of scope manipulation — the reader is not told what continuing costs actually are. Intellectually, do-nothing is the honesty test: if you cannot articulate why the status quo is actually painful and what it concretely costs to stay there, your problem statement (from rung 3) was not sharp enough. The do-nothing option forces you to make the cost of inaction visible. That, in turn, sharpens the bar your chosen option has to clear.

Do-nothing also wins sometimes. If the problem is genuinely low-stakes, or if the timing is wrong, or if the team is stretched, "wait and watch" is the correct call. A doc that pretends otherwise is not honest analysis — it is schedule pressure wearing a document's clothes.

### The three-part argument: buys, costs, when-it-wins

For each option, write three things. Not a single paragraph that blurs them together — three distinct entries that can be read independently.

**What it buys** is the genuine upside, argued charitably. Not "option B is cheaper" — that is a lazy summary. "Option B buys us a working integration in two weeks with no new infrastructure, letting us validate the core user behavior before committing to a build-out" is useful. Buys should be concrete and specific to your situation. Generic advantages ("it's simpler," "it's faster") are nearly useless because every option will claim them. The question is simpler in what way, under what conditions, measured how.

**What it costs** is the genuine downside, again argued honestly. Every option has costs. An option with no listed costs was not analyzed — it was sold. Costs include obvious things like engineering time and operational burden, but also subtler things: what capability you give up, what future options this closes off, what the migration path looks like if this turns out to be wrong, what the blast radius is if it fails. Naming costs is not weakness. Hiding costs is.

**When it wins** is the most important entry and the most commonly omitted. It answers the question: under what real-world conditions would a reasonable, well-informed person prefer this option to the others?

This is the honesty test. If you cannot answer "when does option B win," one of two things is true: either you do not understand option B well enough to evaluate it, which means you should study it more before publishing the doc; or you are strawmanning it — you described it badly on purpose so that it would lose. Both are problems.

When-it-wins forces intellectual honesty because it requires you to take the option seriously on its own terms, not on the terms most favorable to your preferred choice. "Option B wins if we need to ship by Q2 and cannot afford a full rebuild" is a real answer. "Option B wins if you don't care about quality" is a tell — that is an insult wearing the costume of an analysis.

### The anchoring problem

The order you list options in is not neutral. The first option sets the frame. Every subsequent option gets evaluated relative to it. This is anchoring, and it is pervasive in options sections even when the author does not intend it.

Common anchoring moves: listing your preferred option first ("the obvious approach is X, which we could contrast with Y and Z"); describing the preferred option in three paragraphs and the others in one; giving the preferred option vivid concrete examples and the others abstract descriptions; listing costs for alternatives that you did not list for the preferred option.

The fix is not to list your preferred option last (that's just anchoring from the other direction). The fix is to notice when you are giving options unequal treatment and rebalance the coverage. Each option should get roughly the same depth of analysis. If your preferred option genuinely requires more space to explain, that space should be in the "what it buys" entry, not smuggled in through asymmetric coverage.

Listing do-nothing first is often a good default. It establishes the baseline clearly, forces the reader to internalize current costs, and means every other option is evaluated as "what does this buy us beyond doing nothing" — which is the right frame.

### Steelmanning: state the best case against yourself

After you have laid out all three options with their buys/costs/when-wins, there is one more thing to do for each rejected option: write a steelman.

A steelman is a one-sentence (or at most two-sentence) statement of the strongest possible case for the option you are not choosing. It is the opposite of a strawman. A strawman describes an option in its weakest form so it is easy to dismiss. A steelman describes it in its strongest form, acknowledges the genuine appeal, and then explains why — given your specific situation, your actual constraints, your stated decision criteria — your preferred option still wins.

Here is why this matters. When a reviewer reads your doc and sees that you have genuinely grappled with the strongest version of the alternative they favor, one of two things happens. Either they conclude that you are right and their preferred option loses on the stated criteria, and they can commit to your decision with clear eyes. Or they conclude that your steelman missed something important — and now they have a concrete, specific objection to raise instead of a vague sense that the analysis felt rigged. Both outcomes are good. The first is agreement. The second is productive disagreement that surfaces real information.

Steelmanning is also intellectually self-protecting. The world is full of situations where the author of a design doc chose wrong and the person who raised the objection was right. A doc that steelmanned the objection and then chose anyway is a doc that contains evidence of the reasoning error — which makes it much easier to learn from after the fact. A doc that dismissed the objection with a strawman is a doc that hides the reasoning error.

### Labeling claims: fact, estimate, guess

Every options section rests on claims. Some of those claims are facts — things that are empirically established and not seriously disputed. Some are estimates — things that are reasoned projections based on evidence, where a reasonable person might arrive at a different number but not a wildly different one. Some are guesses — things that are genuinely uncertain, where the evidence is thin, the analogy is imperfect, or the territory is unmapped.

The problem is that options sections tend to present all three categories in the same declarative voice. "Option B will take six weeks" reads identically whether that estimate is based on a team's careful breakdown of the work or on a hunch the author had in the shower. "Option C will create operational complexity" reads identically whether that's based on experience running similar systems or on a suspicion the author can't quite articulate. This false uniformity makes it impossible for reviewers to know where to focus their scrutiny.

The fix is simple: tag load-bearing claims by confidence level. You don't need to tag every sentence. You need to tag the claims that, if wrong, would change the recommendation. Those are the load-bearing claims.

A reasonable tagging vocabulary is three labels: **[fact]** for established, empirically grounded claims; **[estimate]** for reasoned projections with a plausible evidence base; **[guess]** for genuinely uncertain assertions where the author is reasoning under thin information.

Tagging has a secondary benefit beyond helping reviewers. It forces the author to confront their own uncertainty. When you go back through your options section to tag claims and you realize that four of the five claims supporting your preferred option are guesses, that is a signal — not necessarily a signal to change the recommendation, but a signal that the doc is not yet ready to publish, or that it needs explicit acknowledgment of its uncertainty, or that one of those guesses is load-bearing enough to go verify before writing any of this down.

A guess that is load-bearing is not automatically a problem. Sometimes you have to decide under uncertainty. But an unlabeled guess that is presented as fact, which then drives a decision, is how organizations make expensive mistakes with great confidence.

### The tell: how to recognize a rigged comparison

Rigged comparisons have recognizable signatures. Once you know them, they are hard to unsee — both in docs others write and in drafts you are reviewing yourself.

**Asymmetric depth.** The preferred option gets three paragraphs; the alternatives get one sentence each. Even if every sentence is technically accurate, the imbalance signals that the alternatives were not seriously considered.

**Alternatives exist only to lose.** The buys entry for each alternative is weak or generic. The costs entry is vivid and specific. There is no when-it-wins entry, or the when-it-wins is something no one would want ("Option B wins if you don't care about reliability"). The alternatives read like they were constructed to lose, not to be evaluated.

**Missing do-nothing.** The options section skips the status quo. This omission almost always means that the cost of inaction is uncomfortable — either it is low (which would weaken the case for changing anything) or it is politically sensitive (someone has been living with this problem for years and naming the cost publicly would be awkward).

**Three flavors of one idea.** The options are all conceptually similar — three different implementation approaches to the same general strategy — with no option that challenges the underlying framing. A doc comparing three ways to build a new service, with no option questioning whether a new service is the right unit, has anchored on the solution before the options section started.

**Costs for alternatives, not for preferred.** The preferred option's costs are listed vaguely or not at all. The alternatives' costs are listed specifically. This is the most common asymmetry and the hardest to catch on your own draft because you naturally have more concrete concerns about the options you're not choosing.

---

## The workflow (copy this)

Follow these steps in order. The sequence matters — most rigging happens when steps are done out of order or skipped.

**Step 1: Brainstorm wide before committing to three.**
Generate five to seven options without evaluating them. Include do-nothing. Include at least one option that feels wrong or too expensive — you want to explore the edges of the possibility space before you narrow. Do this before you write anything in the doc, and do it before you've privately committed to a preferred option. You don't have to list all seven in the final doc, but you need to have considered them.

**Step 2: Identify the genuinely different ones.**
From your list of five to seven, identify the three (or four, if the space is genuinely complex) that are most different from each other along meaningful axes: cost, reversibility, scope, speed, risk profile. Cut options that are minor variations of something already on the list. Keep do-nothing.

**Step 3: Write buys/costs/when-wins for each, in that order.**
For each option, write the three entries separately. Don't blend them into a flowing paragraph — the separate structure forces completeness. Write all three entries for option A before moving to option B. Do not write the comparison ("compared to option A, option B...") at this stage. Each option gets argued on its own terms first.

**Step 4: Check for asymmetric coverage.**
Read back through. Do all options have roughly equivalent depth? Does your preferred option have a costs entry that is as specific as its buys entry? Do the alternatives have when-it-wins entries that are genuine? If the coverage is lopsided, rebalance before continuing.

**Step 5: Write the steelman for each rejected option.**
For every option you are not recommending, write one sentence: the strongest possible argument for choosing it, in the terms most favorable to it. If you cannot write this sentence, you do not understand the option well enough to reject it. Go back to step 1.

**Step 6: Tag load-bearing claims.**
Go through each entry and tag the claims that, if wrong, would change the recommendation. Label them [fact], [estimate], or [guess]. If you find that a key claim is [guess], decide: can you go verify it before publishing? If not, name the uncertainty explicitly in the doc — "we are guessing that X; if X turns out to be false, option B becomes more attractive."

**Step 7: Draft the recommendation note (optional at this stage).**
You do not need a recommendation in the options section — that belongs in the decision record (rung 5). But if you are writing a design doc that includes a recommendation, write a one-paragraph note after the options block that states which option you are recommending, the primary criterion it wins on, and the key condition under which you would revisit that recommendation.

```mermaid
flowchart TD
    S1["Step 1: Brainstorm 5-7 options,<br/>include do-nothing"]
    S2["Step 2: Identify the 3-4<br/>genuinely different ones"]
    S3["Step 3: Write buys/costs/when-wins<br/>for each, in that order"]
    S4["Step 4: Check for asymmetric coverage"]
    S5{"Step 5: Write the steelman<br/>for each rejected option"}
    S6["Step 6: Tag load-bearing claims<br/>fact / estimate / guess"]
    S7["Step 7: Draft recommendation note<br/>(optional)"]

    S1 --> S2 --> S3 --> S4 --> S5
    S5 -- "can't write it" --> S1
    S5 -- "steelman written" --> S6 --> S7
```
*Step 5 is a checkpoint, not just a task — failing to write a steelman sends you back to the brainstorm.*

---

## Produce the artifact

The options block. Copy this template and fill it in. Every bracketed item is required.

```markdown
## Options

### Option A — [Name / short label]

**What it buys:** [2-4 sentences. Concrete, specific to your situation. Avoid generic advantages.]

**What it costs:** [2-4 sentences. Engineering time, operational burden, capability tradeoffs, blast radius, migration risk. Every option has costs — list them.]

**When it wins:** [1-2 sentences. The real-world condition under which a reasonable person would prefer this option. If you cannot fill this in, the option is a strawman.]

**Steelman:** [1 sentence. The strongest possible argument for this option, in its own terms.] *(omit for the recommended option — or write it as "the case for this option is [X]")*

---

### Option B — [Name / short label]

**What it buys:** [...]

**What it costs:** [...]

**When it wins:** [...]

**Steelman:** [...]

---

### Option C — Do nothing / Keep current approach

**What it buys:** [No engineering cost. No new risk introduced. Team bandwidth preserved for other priorities. Current approach has known failure modes — they are understood and currently tolerable.]

**What it costs:** [[estimate] The problem described in the context section continues. [fact/estimate/guess as appropriate] Current pain compounds at roughly [X] rate. We remain blocked from [Y capability] indefinitely.]

**When it wins:** [If the problem is genuinely lower-priority than it currently appears, or if the timing is wrong (team is stretched, adjacent system is in flux), or if a better solution is likely to emerge in [timeframe].]

**Steelman:** [The current system has survived [N years/incidents/scale events]; the cost of change may exceed the cost of continuing.]

---

### Load-bearing claims

| Claim | Confidence | What would change the recommendation |
|---|---|---|
| [Key claim from option A analysis] | [fact/estimate/guess] | [If wrong, option B or C becomes more attractive] |
| [Key claim from option B analysis] | [fact/estimate/guess] | [...] |
| [...] | [...] | [...] |
```

**Notes on using the template:**

The load-bearing claims table at the end is the most important part to fill in honestly. If you cannot populate it with at least two rows, either the options are not genuinely different (in which case the comparison is not doing real work) or you have not been specific enough in your buys/costs analysis.

The do-nothing option text in Option C above is a starting point — replace the bracketed items with specifics from your actual situation. Do not leave generic placeholder text in a published doc.

Keep each entry to four sentences maximum. If you find yourself writing more, ask whether you are explaining the option or arguing for it. Explanation belongs in the options section. Argumentation belongs in the recommendation.

---

## Pitfalls

**Pitfall 1: Strawman alternatives**
The tell: the alternatives have no when-it-wins entry, or when-it-wins is something absurd ("Option B wins if you are comfortable with losing data"). The costs are specific and alarming; the buys are vague and uninspiring. The options read like they were invented to lose.
Fix: write the when-it-wins entry first, before buys or costs. If you cannot complete that entry for an option, cut the option and replace it with one you can argue honestly.

**Pitfall 2: Omitting do-nothing**
The tell: the options section contains two or three build/change options with no status-quo baseline. The reader has no way to evaluate what inaction costs, which means they cannot evaluate whether any option clears the bar.
Fix: always include do-nothing as an explicit option, argued honestly. If do-nothing is genuinely untenable (a compliance deadline, a hard dependency failure), say so in the costs entry — that specificity is useful information, not obvious.

**Pitfall 3: Unlabeled guesses presented as facts**
The tell: the options section contains confident declarative claims about performance, timeline, or adoption with no indication of how certain they are. The claims happen to support the preferred option.
Fix: run the labeling pass (step 6 of the workflow) as a separate editing step after writing. Do not try to tag while writing — the tagging pass requires a different mental posture than the drafting pass.

**Pitfall 4: False trichotomy (three flavors of one idea)**
The tell: all three options are conceptually similar — three implementation approaches to the same general strategy. There is no option that challenges the framing of the problem, no option at a meaningfully different scope or cost level, no option that solves the problem through a completely different mechanism.
Fix: at the brainstorming stage (step 1), explicitly ask: "what option would challenge the premise of this whole discussion?" Add it to the list even if it feels wrong. Often it either surfaces a genuine alternative you had not considered, or it sharpens your articulation of why the shared assumption is correct.

**Pitfall 5: Anchoring on the first option**
The tell: the first option is the preferred option, and it is described in substantially more depth than the others. The reader's reference frame is set by the first option, and every subsequent option is evaluated against it rather than on its own terms.
Fix: list do-nothing first. It has the advantage of being the obvious baseline, so leading with it feels natural rather than like a rhetorical trick. Alternatively, list options in reverse cost order (cheapest first) or reverse scope order — any principled ordering that is not "preferred first."

**Pitfall 6: Costs asymmetry**
The tell: the preferred option's costs entry is vague or short ("some engineering effort required"). The alternatives' costs entries are specific and vivid. This asymmetry is almost always unconscious — the author has spent more time thinking about what could go wrong with the options they don't want.
Fix: after writing all three entries, read only the costs sections for all options in sequence. If one costs entry is noticeably shorter or vaguer than the others, expand it. If you genuinely cannot think of specific costs for the preferred option, ask a skeptical colleague what they would be worried about.

---

## Terms used

- **Option**: A distinct, genuinely different approach to the problem at hand. In a design doc, options are not rhetorical — they are real candidates that have been considered and argued on their own terms before being accepted or rejected.

- **Do-nothing baseline**: The option of keeping the current state — accepting current costs, continuing current behavior, making no change. Always available; should always be listed and argued honestly. Omitting it is a form of scope manipulation.

- **Steelman**: The strongest possible formulation of an argument, especially one you intend to reject. The opposite of a strawman. Writing a steelman for a rejected option demonstrates that you understood it in its best form before deciding against it.

- **Strawman**: A deliberately weak or distorted version of an argument, set up to be easily dismissed. In an options section, a strawman alternative is one described in its worst form so the preferred option looks better by comparison. Recognized easily by experienced reviewers; destroys trust in the analysis.

- **Confidence label (fact / estimate / guess)**: A tag on a claim indicating how well-grounded it is. **Fact**: empirically established, not seriously disputed. **Estimate**: reasoned projection with an evidence base, where a reasonable person might arrive at a different number but not a wildly different one. **Guess**: genuinely uncertain assertion where evidence is thin or the analogy is imperfect. Load-bearing claims — those that, if wrong, would change the recommendation — should always be labeled.

- **Anchoring**: The cognitive effect where the first option presented sets the reference frame against which all subsequent options are evaluated. In options sections, anchoring happens when the preferred option is listed first and described in the most depth, biasing the reader before they have seen the alternatives.

- **False trichotomy**: Three options that are presented as genuinely different but are actually variations of the same underlying idea — three flavors of one approach, differing only in degree or implementation detail. Produces the appearance of analysis without the substance.

- **Load-bearing claim**: A claim within the options analysis that, if false, would change which option is preferred. These claims warrant the highest scrutiny and should always be labeled by confidence level.

- **Blast radius**: The scope of harm if an option turns out to be wrong or fails. An option with a small blast radius is recoverable; one with a large blast radius is a one-way door. Relevant to the costs entry for each option.

- **When-it-wins**: The real-world condition under which a reasonable person would prefer a given option to the alternatives. The honesty test for an options section: if you cannot describe when a rejected option wins, you are not analyzing it — you are dismissing it.

---

## Going deeper

**Read:** Before you move to rung 5, re-read your options section with one question in mind: "Could a reviewer reconstruct my reasoning from this, or does it only make sense if they already agree with me?" If the answer is the latter, the options section is not doing its job — it is asking reviewers to trust the conclusion rather than inspect the path.

**Practice:** Take a past decision — one that has already been made and implemented. Write the options section for it from scratch, including do-nothing, with honest buys/costs/when-wins for each. Then compare what you wrote to what actually happened. Where were your estimates off? What costs did you not anticipate? What did the do-nothing option actually cost by not being chosen?

This is the best practice exercise because it removes the pressure of an open decision and lets you evaluate your analysis against ground truth.

**Practice (live):** For your next technical decision that would clear the bar from rung 2 (irreversible, wide-reaching, or contested), write the options section before any discussion. Bring it to a colleague who will push back. Watch where they push. The places they push are the places your analysis was thinnest — and that is where the confidence labels and when-it-wins entries will have done the most to focus the conversation.

**Bridge to Rung 5:** A strong options section is one component of the canonical decision record. In rung 5 you will learn to assemble the full ADR spine: context (from rung 3) + options (this rung) + decision with status and date + honestly-stated consequences. The options section you have built here slots directly into that structure. The main thing that changes is formality: in a standalone ADR, the decision is recorded as an immutable fact with a date, and the consequences (not just the anticipated costs, but what actually changes as a result of the decision) are named explicitly. Rung 5 also introduces the practice of supersession — what you do when circumstances change and the decision needs to be revisited — which depends on having an honest options record to look back at.

```mermaid
flowchart TD
    C["Context<br/>(Rung 3)"] --> O["Options<br/>(Rung 4, this doc)"]
    O --> D["Decision<br/>(status + date)"]
    D --> Cons["Consequences<br/>honestly stated"]
    Cons -.->|"circumstances change"| Super["Supersession"]
```
*The options section doesn't stand alone — it's the load-bearing middle of the ADR spine.*
