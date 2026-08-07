# Design Docs & ADRs: Debugging at Staff Level

> The staff-level playbook for when the *practice itself* is failing — how a doc culture rots, how to triage a document that isn't landing, and how to corner the classic nightmares: the rubber stamp, the smuggled solution, the record that quietly went stale.

Debugging here is not chasing a stack trace — it is diagnosing when the discipline of thinking on paper has broken and correcting course. The "bugs" live in three layers: in a single document that isn't doing its job, in a review that produced the wrong outcome, and in a whole doc culture that has drifted into theater or silence. A staff engineer reads the symptom, localizes the fault to the right layer, and applies the one specific fix — not more process. The bar you debug against is the one that runs through the whole ladder: does this record survive a twelve-month review by a skeptic who wasn't in the room?

## How this layer fails

The characteristic failure modes of this practice, specific to it:

- **Documentation theater.** A doc written *after* the decision was made, restating what the code already says, produced to satisfy a checkbox. It looks identical to a real working doc from across the room; the difference is entirely in when and why it was written. This is the signature failure — the practice going through the motions with the thinking removed.
- **The smuggled solution.** The problem statement already contains its answer ("the problem is we don't have a cache"), foreclosing the alternatives before the doc has listed them. The doc *looks* like it considered options; it never actually opened the question.
- **The rigged comparison.** Real-looking options that exist only to lose — a favorite in three paragraphs flanked by two strawmen. The moment a reviewer catches one, they distrust the entire document.
- **The rubber stamp.** A review that produced approval without scrutiny. Everyone said "LGTM"; nobody found the flaw that shipped. The review ritual ran but generated no signal.
- **The bikeshed.** The group spent its energy on the trivial-but-easy (the color of the shed) and waved through the consequential-but-hard (the reactor). Lots of comments, all on the wrong things.
- **The sales pitch.** A consequences section listing only upsides. Every real decision creates new problems; a record that names none is not trusted by anyone who's been burned.
- **Silent staleness.** The doc and reality diverged and nobody noticed. The record still reads as gospel while the world it described is gone — the slow rot that eventually poisons trust in *all* the records.
- **Process metastasis.** The template grew into a twelve-section form; a doc and three approvals now guard a variable rename. People route around it because not-documenting is faster. This is the opposite-pole failure from theater, and it produces the same end state: the practice stops doing real work.
- **The document-nothing culture.** No records at all. Every quarter the team rediscovers the same argument from scratch; new hires inherit decisions with no trace of *why*.

## The triage sequence

When a document isn't landing — it's being ignored, contested, or rubber-stamped — work these in order. The order matters because each step is cheaper than the next and rules out the most common cause first.

1. **First, check the gate — should this doc exist at all?** Before debugging the doc, ask whether the decision was even doc-worthy. A doc that nobody engages with is often a doc that shouldn't have been written: a two-way door dressed up in ceremony. If the decision is reversible, local, and uncontested, the bug isn't in the writing — it's that you wrote at all. This is first because it's the cheapest possible fix (delete the doc, ship the change) and the most commonly missed.
2. **Second, read the top paragraph alone — is the decision even findable?** A correct decision buried in paragraph nine reads as no decision at all. If a skeptical reader can't get the ask and the rationale in the first thirty seconds, the problem is structure, not substance — and you fix it by hoisting the decision and its one-paragraph rationale to the top before you touch anything else. You check this second because it's the highest-frequency reason a *good* doc gets ignored.
3. **Third, read the context section with the proposal deleted — is the question actually open?** If a stranger reading only your context can arrive *only* at your answer, the solution is smuggled and every downstream option is theater. This is third because it's the root cause of the most *expensive* class of failure — a doc that looks thorough but decided nothing — and because it's invisible until you deliberately amputate the proposal and read what's left.

The logic of the order: rule out "shouldn't exist" (free), then "can't be found" (cosmetic), then "didn't actually think" (structural). Cheap and common before expensive and rare.

## Localizing the fault

The search space is "why isn't this practice working," and you halve it with deliberate cuts:

- **Cut by layer: document, review, or culture.** Is *this one doc* broken, or is *every* doc here broken the same way? One bad doc is an authoring problem; the same pathology across every doc is a template or culture problem, and fixing the single document won't help. Ask "is this doc unusually bad, or typical?" — the answer tells you which layer to work.
- **Cut the doc at the proposal line.** Everything above the proposal is context-and-options (the thinking); everything below is decision-and-consequences (the recording). Read only the top half: if the question feels foreclosed there, the fault is upstream in the thinking. Read only the bottom half: if it reads as a pitch with no downsides, the fault is downstream in the honesty. This single cut separates "didn't think hard enough" from "won't admit the cost."
- **Cut the review by who was asked what.** A rubber-stamped review usually has one root cause: nobody was given a *blocking* ask, so nobody read as if their objection mattered. Check the asks before you blame the reviewers. Bikeshedding has a different signature — check whether criteria were stated *before* options; if they weren't, that's your fault, upstream of any reviewer's behavior.
- **Cut culture by the symptom's shape.** A broken doc culture announces itself in exactly one of three shapes: *nobody reads them* (theater or wall-of-text), *everybody rubber-stamps* (no real asks, synchronous unread reviews), or *the template metastasized* (process for its own sake). Name which shape you're seeing before prescribing — the three need opposite fixes, and reaching for "more process" against a metastasis symptom makes it strictly worse.

## The hard bugs

The classic nightmares of this practice, and how a staff engineer corners each:

- **The rubber stamp (the silent no-op review).** The review ran, everyone approved, and the flaw shipped anyway. It's a heisenbug: the moment you ask "did you review this?" people say yes, because they *did* look — they just weren't asked to look for anything. Corner it by changing the observation into a demand: give exactly one named person a *blocking* ask on the one part that scares you, in writing, async, before any meeting. A blocking ask on a specific claim is the only reliable way to convert "LGTM" into a real read. If it still comes back clean, ask that person to state the strongest objection they *considered and dismissed* — that flushes out whether they engaged at all.

- **The smuggled solution (the foregone conclusion).** The hardest to see because it hides in the part you're most confident about — the problem statement, which you wrote fastest because you already held it in your head. It's a prod-only bug in the sense that it's invisible to *you*; only a fresh reader triggers it. Corner it the way you'd bisect: delete your entire proposal and hand the context alone to someone who wasn't in the room. If they can't form an independent opinion, or can only reconstruct yours, the problem is proven and located — now find the sentence doing the smuggling and rewrite the pain without its answer.

- **Silent staleness (the record that lies with a straight face).** The record still reads as authoritative while the world it described is gone. This is the clock-related nightmare of the practice — it's a function of time, not of any single reading, and it gets worse the longer nobody looks. It's insidious because a *well-formatted* stale record is more dangerous than a messy one: the tidiness reads as trustworthy. Corner it by building the tripwire *before* the rot: name revisit triggers as observable conditions at authoring time, ideally tied to a metric your monitoring already emits, so the record can announce its own expiry instead of waiting for a human to remember. For records already suspected stale, don't edit them to look current — write a superseding record that states what changed, preserving the honest history.

- **The bikeshed (energy on the trivial).** The review generated a hundred comments, all on naming and formatting, none on the irreversible interface choice. It's a race condition of attention: the easy questions everyone has an opinion on win the race for the group's energy before the hard questions get any. Corner it by controlling the sequence — state and get agreement on the *decision criteria before the options*, so "I just prefer X" has nowhere to land and the trivial has no oxygen. If the shed is already being painted in the thread, redirect explicitly: "parking the naming; the blocking question is the interface — objections there before anything else."

- **The trust cascade (one rigged comparison poisons the whole corpus).** A reviewer catches a single strawman option and now distrusts every document you've written, including the honest ones. This is the practice's cache-invalidation bug: one bad entry silently invalidates the reader's trust in the entire cache, and you often don't learn it happened. Corner it preventively — steelman the option you're about to reject *inside your own doc*, and label load-bearing claims as fact / estimate / guess so a reviewer can attack the weak joint directly instead of concluding the whole thing is rigged. Once trust is lost, you can't argue it back; you rebuild it one visibly-honest document at a time, starting with a consequences section that names a downside painful enough to prove you're not selling.

## False trails

Symptoms in this practice that reliably point people at the wrong cause:

- **"Nobody's reading our docs, so we need a stricter template."** The stricter template is almost always the *cause*, not the cure. Unread docs usually mean the decision is buried below the fold, or the docs are theater nobody needs — both made worse by more mandatory sections. Check findability and doc-worthiness before adding a single field.
- **"The review was contentious, so the decision must be wrong."** Contention is often a sign the doc is *working* — it surfaced a real disagreement cheaply, on paper, before it got expensive in code. A frictionless review is more suspicious than a heated one; silence frequently means nobody read it, not that everyone agreed.
- **"We keep re-litigating this decision, so we need more detail in the record."** More detail rarely fixes re-litigation. The usual root cause is a missing or unagreed *criteria* section — people re-argue because they never agreed what they were deciding on — or an absent revisit trigger, so nobody can tell whether re-opening is legitimate. Detail treats the symptom; criteria treat the cause.
- **"This person keeps objecting, so they're being difficult."** The repeat objector is frequently the one stakeholder whose real concern was never actually addressed in writing — only out-voted in a meeting. The fix isn't to route around them; it's to steelman their view in the doc and answer it, which usually converts a "difficult" reviewer into a signer.
- **"The doc is thorough and well-structured, so the thinking is sound."** Structure is a trust instrument, not a correctness one. A beautifully-shaped ADR can enshrine a bad decision, and its polish makes the bad call *more* likely to sail through. Don't let good formatting stand in for a checked claim.

## When to stop debugging

The same reversibility judgment that governs whether to *write* a doc governs whether to keep *fixing* one under pressure. A staff engineer stops root-causing and stabilizes when the cost of continued deliberation exceeds the cost of a wrong-but-reversible call.

- **Two-way door, clock ticking: stop and ship.** If the decision is cheaply reversible and the group is still circling, the debugging *is* the problem — you've turned a fast call into a standing meeting. Make the call, note it's reversible, and move; you can walk it back if it's wrong. The most senior move here is sometimes to declare the doc done, or to declare it was never needed.
- **Contested and one-way, but a deadline forces the issue: narrow, don't abandon.** When you can't fully converge a divided group before you must act, don't ram it through and don't stall. Ship the smallest reversible slice, and record the *unresolved* disagreement explicitly — who objected, what remains open, and the revisit trigger that will force the reckoning. A one-way door you can't fully close yet gets a documented "decided under time pressure, revisit at X," not a fake consensus.
- **The record is on fire and being cited wrong: mitigate the record first.** If a stale or wrong ADR is actively steering live work, your first move is not the perfect superseding record — it's to *flip the status* to deprecated or proposed-superseded so nobody keeps citing a dead decision as gospel while you write the replacement. Stop the bleeding, then do the honest history.

**Preserving evidence while you stabilize.** The immutability rule is exactly what protects the evidence: you never edit an accepted record to make yourself look right in hindsight. When you stabilize, you *append* — a status change, a superseding record, a note that the decision was made under time pressure — so the trail of how understanding evolved stays intact, mistakes included. That preserved history is the difference between a body of records worth reading and a graveyard nobody trusts. Mitigating fast and recording honestly are not in tension; the append-only discipline is what lets you do both at once.

## See also

- [Tools — the instrument panel for this practice](./tools.md)
- [Concepts ladder — the ten rungs](./concepts.md)
- [L07: closing bikeshedding and earning buy-in](./lessons/L07-closing-bikeshedding-buy-in.md)
- [L08: honest records as reality shifts](./lessons/L08-honest-records-as-reality-shifts.md)
- [L09: designing the practice for a team](./lessons/L09-designing-the-practice.md)
- [Code review](../code-review/_index.md)
- [Decision making](../decision-making/_index.md)
- [Staff-level thinking](../staff-level-thinking/_index.md)
