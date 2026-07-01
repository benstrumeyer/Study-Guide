# L01 — Restate the Problem in Your Own Words

> **The most expensive engineering mistake is solving, perfectly, a problem nobody had.** Restatement is the thirty-second move that prevents hours of wrong work.

**Tier:** Beginner  ·  **Lesson handle:** A two-line "asked for / actually wants" split for a real request, plus the one-sentence restatement you'd say back to confirm.

---

## Intuition

Walk into a hardware store and ask for a quarter-inch drill bit. The sales associate walks you to aisle nine, pulls the right bit, hands it over. Transaction complete. But you didn't actually want a drill bit. You wanted a quarter-inch hole. And if you think about it for one more second: you didn't really want a hole, either. You wanted a way to hang a shelf. And behind that: you wanted the shelf up before your partner gets home tonight.

The drill bit is the stated ask. The hole is the immediate outcome. The shelf is the real want. The deadline is the constraint hiding underneath all of it.

A good hardware store associate — the kind who's been there twenty years and has seen a thousand customers ask for the wrong thing — doesn't just hand you the bit. They pause for two seconds and say, "Hanging something heavy? What's the wall made of?" That question isn't them being difficult. It's them checking whether the bit is even the right tool. If it's a concrete wall, the bit you asked for won't work at all. If it's drywall and you're hanging something heavy, you need anchors, not just a hole. The associate restates the problem — silently, internally, in two seconds — before reaching for the product.

Engineers skip this step constantly. A ticket arrives, a request lands in chat, a manager describes a bug, and the natural impulse is to start solving. Solving feels like progress. Restatement feels like delay. But that instinct has a hidden cost: the work you produce is only as valuable as the problem you aimed it at. Solve the wrong problem with perfect technique and you've burned time, created confusion, and probably have to redo everything.

Restatement is your two-second pause at the hardware store counter. It costs almost nothing. The correction, if needed, is free right now and very expensive later.

---

## What's Actually Happening

### A request is compressed

When someone asks you something — in a ticket, a Slack message, an email, a hallway conversation — they compress their full context into a handful of words. The compression is lossy. The context that made the request make sense to them — which system is slow, which users are complaining, what they already tried, what the deadline is, what "fixed" would look like — most of that doesn't survive the trip into words.

You receive the words. You don't receive the context.

This isn't carelessness on the asker's part. It's how human communication works. People compress because spelling out every assumption would take longer than they have, and they assume (sometimes rightly, sometimes not) that you share enough context to fill in the gaps. The problem is that you often don't. You have your own context, your own recent preoccupations, your own mental model of the system — and you will, automatically, use that context to fill in the gaps. Whether it's the right context is a separate question.

Restatement is the mechanism by which you make that gap-filling explicit. Instead of silently filling in the gaps and charging off, you surface your reading of the request and invite correction before any work is done.

### The asked-for / actually-wants spectrum

"What they asked for" and "what they actually want" aren't two discrete buckets. They exist on a spectrum of abstraction:

**The literal ask** — the exact words. "Can you fix the export button?" The words are a proxy for something behind them.

**The immediate outcome** — what a successful fix would produce. "A working export button." Still shallow. "Working" could mean a dozen things.

**The underlying need** — why the fix matters. "Users need to get their data out in a timely way." Now you're closer to what the problem actually is.

**The real goal** — what success looks like at the level that actually matters to the person asking. "The data export workflow should be reliable and fast enough that users stop complaining about it." This is the level where you can make genuinely good decisions — because you can weigh trade-offs against a real goal, not just against the literal ask.

Most requests land you somewhere near the literal ask. Restatement helps you walk up the abstraction ladder toward the underlying need and real goal — enough to check your work is aimed at the right thing, without getting so abstract you're solving a philosophy problem.

The movement up that ladder isn't always necessary or valuable. For a genuinely simple, unambiguous request, the literal ask and the real goal are the same thing. The skill is noticing when they diverge — and they diverge more often than you'd expect.

### Why the gap exists and why it matters

The asker has context you lack. They know:

- What they've already tried
- What the downstream effect of this problem actually is
- How urgent it is and why
- What constraints they're working under (budget, timeline, other systems)
- What a good solution looks like in their world

When they compress all of that into "the export button is broken," you lose most of it. If you silently assume the context — based on what you'd care about, what you've been working on recently, what you'd find interesting to fix — you may reconstruct something plausible but wrong.

The divergence matters because it forks your approach. "Fix the export button" could mean:

- Debug and patch whatever JavaScript error is thrown
- Replace the entire export mechanism with a more reliable one
- Add a retry with user feedback
- Investigate whether the underlying data pipeline is the real culprit
- Decide not to fix the button but instead surface a manual workaround while the real fix is planned

These are genuinely different work items with different timelines, different risks, and different outcomes. If you pick one silently and it's wrong, you may not find out until you've finished it.

Restatement surfaces the fork before you pick a path.

### Restatement does three jobs at once

When you play a request back in your own words before acting on it, three things happen simultaneously:

**Job 1: Surfaces ambiguity.** The act of translating the request into your own words forces you to make choices about what the words mean. If you can't form a clean restatement without making an assumption, the ambiguity is right there in front of you. You've caught it for free.

**Job 2: Separates the ask from the want.** Writing down what was literally said and separately writing what you think they actually want makes the gap visible. Sometimes the gap is small and your assumption is fine. Sometimes it's large and you'd have charged off in a completely wrong direction.

**Job 3: Invites correction while correction is cheap.** Saying your restatement out loud (or putting it in a reply) creates a moment where the asker can say "no, actually" — before you've written a line of code, before you've made any decisions. The cost of correction at this point is approximately zero. The cost of correction after you've built something is hours to days of rework.

These three jobs happen simultaneously and reinforce each other. That's what makes restatement disproportionately high-leverage for how little it costs.

### The correction asymmetry

Here is the core reason to build this habit: the cost of a correction is not constant. It rises steeply as work progresses.

If you misunderstand the problem and catch it in the first thirty seconds (because you restated and the person said "actually, not quite") — the cost is one short message. You've lost nothing.

If you misunderstand the problem and catch it after two hours of work — the cost is two hours plus the time to redo it. You've also created a moment of awkwardness where you have to explain why you built the wrong thing.

If you misunderstand the problem and catch it after you've shipped something to production — the cost is the rework, the communication, possibly the rollback, and some erosion of trust.

Restatement captures the correction while it's free. That asymmetry is why it's one of the highest-leverage moves in all of problem reasoning, even though it seems trivially simple.

---

## The Workflow (copy this)

Use this five-step sequence every time a non-trivial request lands:

**Step 1: Read or hear the request once without acting on it.**
Resist the impulse to start solving immediately. Let the full request land before you respond to any part of it. If it's long, read it twice.

**Step 2: Write down the literal ask — what was said, exactly.**
Not what you think they meant. Not what you'd want. What the words actually say. One to two sentences, direct paraphrase, no interpretation yet.

**Step 3: Write down what you think they actually want — the underlying need.**
Ask yourself: why would someone send this request? What outcome would make them happy? What problem is the ask a proxy for? One to two sentences.

**Step 4: Spot the gap between step 2 and step 3.**
Is there one? Is it small (your interpretation is probably fine) or large (you'd be guessing at something important)? Does the gap contain a fork — a place where two reasonable readings of the request would lead to genuinely different work?

**Step 5: Form a one-sentence restatement ending in a checkable question.**
Take your understanding from step 3 and phrase it as a confirmation, not a question. End with something that makes the desired answer "yes, exactly" — and makes it easy for them to correct you if it's wrong.

The restatement sounds like: "So it sounds like you need X so that Y — is that right?" or "My read is that the goal here is X — does that match what you're after?" The structure is: your understanding of the underlying need, plus a light invitation to correct. Not "I'm not sure what you want" (which makes you sound lost), and not "I'll just fix the export button" (which closes down the space for correction).

You don't always have to send the restatement. Sometimes restating mentally is enough — the discipline of writing down ask vs. want is itself the value, even if you keep it internal. But when the stakes are non-trivial, when you're spending more than an hour on something, or when you're even slightly uncertain about the goal: say it out loud.

---

## Produce the Artifact

Here is the template. Fill it in for any real request before you start working on it.

```
ASKED FOR:
[The literal ask — what was said, paraphrased closely. 1-2 sentences.]

ACTUALLY WANTS:
[The underlying need — why this matters, what success looks like for them. 1-2 sentences.]

GAP / FORK:
[What's ambiguous or what two readings exist. "None obvious" is a valid answer. 1 sentence.]

RESTATEMENT (to say back):
[One sentence: "So it sounds like [underlying need] — is that right?"]
```

Example — a real-ish ticket:

```
ASKED FOR:
"The export button on the invoices page is broken — users are complaining."

ACTUALLY WANTS:
Users need to be able to reliably export their invoice data; the button being 
broken is blocking that, and it's generating enough complaints that it's urgent.

GAP / FORK:
"Broken" is unspecified — could be a client-side error, a backend timeout, 
or a data issue. "Complaining" doesn't say whether this is all users or a subset.
Fork: targeted bug fix vs. diagnosing a systemic data pipeline issue.

RESTATEMENT (to say back):
"So the priority here is that users can reliably get their invoice data out — 
before I dig in, is the button broken for all users or just some, and are 
there error messages showing up on their end?"
```

Notice that the restatement at the end has evolved into a light clarifying question — because filling in the template revealed a genuine fork. That's exactly right. The restatement and the clarifying question (Rung 2) are closely related. Restatement is what you do first; it often reveals whether a clarifying question is needed.

---

## Pitfalls

**Pitfall 1: Charging off on first reading.**
The tell: You start writing code, drafting a reply, or making a decision within thirty seconds of receiving a request — before you've checked your understanding of what the request is actually for.
Fix: Treat the first thirty seconds as a mandatory parsing phase. Write down the ask and the want before touching anything else. Even if you end up with no gap and a "this is obvious" conclusion, you've only spent thirty seconds and confirmed your reading is clean.

**Pitfall 2: Restating so vaguely it confirms nothing.**
The tell: Your restatement is so high-level that any answer — correct or incorrect — would confirm it. "So you want the system to work better?" confirms nothing. The asker can only say "yes" to this even if you've completely misunderstood them.
Fix: Your restatement should be specific enough that a wrong interpretation would be clearly wrong when said out loud. Name the specific system, the specific user, the specific outcome. Specificity is what makes a restatement checkable.

**Pitfall 3: Projecting your own preference onto "what they want."**
The tell: Your "actually wants" line is suspiciously aligned with what you'd find interesting to build, what you think the system needs anyway, or what you were already planning to work on.
Fix: Ask whether your reading is based on evidence in the request, or on your own context and preferences. If it's the latter, mark it explicitly as an assumption and check it.

**Pitfall 4: Restating only the easy or comfortable part.**
The tell: You paraphrase the part of the request you understood clearly and quietly drop the part that was confusing or implied a scope you'd prefer not to deal with.
Fix: The part you're tempted to omit is often the most important part. If something in the request made you uncomfortable or uncertain, that's exactly what needs to surface in your restatement. Incomplete restatements produce incomplete solutions.

**Pitfall 5: Treating restatement as a formality you skip under time pressure.**
The tell: "We're in a hurry, I'll just start and clarify as I go." This almost always costs more time than the restatement would have taken, because you discover the misunderstanding when you're already deep in work that has to be undone.
Fix: Time pressure is when restatement is most valuable, not least valuable. The correction is free now. It will be very expensive in forty-five minutes. Ten seconds of restatement under pressure is a better trade than two hours of rework.

**Pitfall 6: Confusing the restatement with the solution.**
The tell: Your restatement describes your proposed solution rather than your understanding of the problem. "So you want me to add a retry mechanism to the export endpoint" is a solution, not a restatement of the problem.
Fix: Keep the restatement at the level of the need, not the fix. "So you need exports to be reliable, and the current behavior is blocking that" — now they can confirm the need without implicitly endorsing your solution before you've even discussed options.

---

## Terms Used

**Restate the problem** — The practice of paraphrasing a request in your own words before acting on it, with the goal of making your interpretation explicit and inviting correction while correction is free.

**Asked-for vs. wanted** — The distinction between what was literally said (the asked-for) and the underlying need the request is a proxy for (the wanted). These are the same thing in simple cases and diverge in proportion to the complexity or ambiguity of the request.

**The real problem vs. the stated problem** — Related to asked-for vs. wanted: the stated problem is the description given; the real problem is the underlying condition that, if addressed, would make the person satisfied. They often differ by a level of abstraction.

**Fork (in the approach)** — A point where two or more reasonable interpretations of a request would lead to genuinely different work. Identifying a fork is a signal that clarification is needed before proceeding.

**Checkable claim** — A statement specific enough that a person can meaningfully confirm or deny it. A restatement should be a checkable claim — vague restatements cannot be meaningfully confirmed.

**Silent failure** — A failure mode where you proceed on a wrong assumption without realizing it, produce work, and discover the misunderstanding only after the work is done.

**Clarifying question** — A targeted question aimed at resolving a specific ambiguity or fork. Restatement often precedes and motivates a clarifying question.

**Assumption** — A belief you're treating as true without having confirmed it. Restatement surfaces assumptions by making your interpretation explicit.

**Engineering judgment** — The capacity to make good decisions under uncertainty, with incomplete information, on problems that aren't cleanly specified. Restatement is one of the foundational inputs to good engineering judgment.

---

## Going Deeper

**Read:** The drill-bit / hole / shelf metaphor originates in Clayton Christensen's discussion of "jobs to be done" thinking — the idea that customers hire products to do a job, and the job exists at a level of abstraction above the product. The insight translates directly to engineering requests: people hire you to solve a problem, and the problem exists at a level of abstraction above the ticket.

**Practice:** For the next five non-trivial requests you receive — in any context, not just engineering — write down the asked-for / actually-wants / restatement before responding. Do this privately if the request is simple enough that saying it out loud would feel odd. After five attempts, notice: how often was there a gap? How often did the gap reveal something that would have affected your approach?

**Practice:** Take a closed ticket or resolved request from recent memory — something you worked on and completed. Run it through the template retroactively. Was your actual solution aimed at the asked-for or the actually-wanted? Did a gap exist that you navigated successfully, or one you missed?

**Bridge to Rung 2 — Asking the Clarifying Question:** Restatement is often enough. For a request with no meaningful gap, no fork, and a clean reading, restating and confirming is the whole move. But sometimes the restatement reveals a genuine fork: two interpretations that would lead to genuinely different work, with no basis in the request to choose between them. When that happens, you've crossed into the territory of Rung 2. A clarifying question is what you do when restatement alone can't resolve the uncertainty — when you need a specific piece of missing information, and guessing at it would be costly. The skill at Rung 2 is not asking about everything (which annoys people and signals confusion) but identifying the single missing fact that forks your approach most significantly, and asking it as a statement-plus-default so the asker can confirm or correct with minimal friction. Restatement is how you discover whether that question is necessary.
