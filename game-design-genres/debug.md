# Game Design & Genres: Debugging at Staff Level

> Diagnosing a design that isn't working — when the loop won't hold, the balance collapses, or the fun quietly leaked out — and knowing when to stop root-causing and stabilize.

Debugging a game design is not debugging code. There is no exception, no failing assertion, no line number. The "bug" is a gap between the experience you intended and the experience the player actually had, and that gap hides behind a symptom as vague as "it drags" or "it feels cheap." This playbook is about closing that gap systematically instead of thrashing. It assumes the vocabulary of [the concepts ladder](./concepts.md) — core loop, MDA, game feel, reward schedules, economies, dominant strategies — and the instruments in [the tools guide](./tools.md).

## How this layer fails

Design failures are not random; they cluster into characteristic modes. Learning the taxonomy is half the diagnosis, because naming the failure mode tells you which instrument to reach for.

- **Dead loop.** The core loop is technically complete but nobody wants to run it twice. The action fires, the feedback lands, the consequence resolves — and the player feels no pull to do it again. This is the most fundamental failure and the hardest to admit, because everything "works."
- **Feel deadness.** The rules are sound but the verb feels mushy, floaty, or unresponsive. Identical mechanics to a game that feels great, yet dead in the hand — usually input latency, missing feedback layers, or absent forgiveness features (coyote time, input buffering).
- **The dominant strategy.** One option is strictly better than all others, so the interesting decision space collapses into a single correct answer and every other choice becomes a trap. The game still functions; it just stopped being a game, because there's nothing left to decide.
- **Difficulty spike / valley.** The challenge curve breaks the flow channel — a wall that spikes players out into anxiety and quitting, or a trough that drops them into boredom. Often local to one encounter, sometimes a systemic mis-pacing.
- **Economy inflation (or starvation).** Sources outrun sinks and currency becomes meaningless, trivializing choices; or sinks outrun sources and the player is perpetually broke and frustrated. Both hollow out the mid-to-late game and are invisible in a short session.
- **The teaching failure.** The player doesn't understand the mechanic, the goal, or where to go — not because they're slow, but because the level, signposting, or introduction failed to teach it through play. Manifests as confusion, backtracking, and silent five-second pauses.
- **Motivational cliff.** The moment-to-moment is fine but the long arc gives out — the progression stops promising anything, the reward schedule goes flat, and retention bleeds after the novelty burns off.
- **Emergence gone wrong.** In systemic designs, two mechanics interact to produce a degenerate strategy or an unreadable mess instead of interesting depth — combinatorial play the designer never intended and can't easily corner.

## The triage sequence

When a design is visibly failing and you have fifteen minutes to form a hypothesis, the order matters. You move from the cheapest, most fundamental question to the most specific, because fixing a downstream symptom while the upstream cause festers is the signature waste of this domain.

**First: name the target aesthetic, then the actual one.** Before touching anything, answer — what was the player *supposed* to feel here, and what did they feel instead? This is the MDA reversal, and it comes first because every other move is uninterpretable without it. "It's not fun" is not a diagnosis; "they were supposed to feel mastery and they felt cheated" is. If you can't state the intended emotion, you have no target to debug against, and you'll fix random things.

**Second: check the core loop is alive.** Before blaming content, balance, or art, confirm the ~30-second cycle actually pulls. Would the player run this loop with no rewards, no story, no progression attached? If the naked loop is dead, nothing downstream can save it, and tuning numbers or adding content is rearranging furniture in a house with no foundation. This is second because it's the most common root cause masquerading as a hundred surface complaints.

**Third: localize the layer with MDA.** Now that you know the felt gap and that the loop is or isn't alive, walk the layers: is the *mechanic* (rule) wrong, is the *dynamic* (emergent runtime behavior) drifting from intent, or was the *aesthetic* target itself misconceived? This converts the mood into a coordinate and tells you which instrument to reach for next — a feel checklist, an observed playtest, an economy model, or a hard design conversation.

The order is aesthetic → loop → layer because each step makes the next interpretable, and because the failures that live earlier in the sequence are both more common and more catastrophic. Fixing feel on a game whose core loop is dead is the design equivalent of optimizing a function that's never called.

## Localizing the fault

The core skill is cutting the search space in half. Design bugs feel diffuse ("the whole second act drags"), and the amateur move is to rework the whole thing. The staff move is bisection.

**Bisect in time.** Retention and pacing failures have a *when*. Pull the telemetry funnel or the session recording and find the exact moment the player's engagement broke — the encounter they quit at, the level where session length collapses, the unlock after which churn spikes. A retention curve is a bisection tool: a day-1 cliff isolates onboarding and first-session feel; a day-7-to-30 bleed isolates the long-term loop or economy; a churn spike right after a specific unlock isolates *that unlock* as the thing that trivialized the game. You've cut "the game has a retention problem" down to one screen.

**Bisect in space.** For level and encounter problems, the fault is usually one room, one sightline, one jump. Watch where hands hesitate and where deaths cluster (a heatmap if you have telemetry, direct observation if you don't). A five-second pause at a doorway localizes a signposting failure to that doorway; a death cluster localizes a difficulty spike to that encounter. Do not redesign the level — find the meter of it that's broken.

**Bisect across systems.** For balance and emergence bugs, disable or neutralize one mechanic at a time. If a dominant strategy exists, ask which single mechanic it leans on — remove or nerf that lever in isolation and see if the strategy dies without collapsing everything else. Orthogonal mechanics make this clean: because each does something the others can't, you can pull one and read its contribution. Tangled, redundant mechanics make it hard, which is itself a diagnosis.

**Bisect the player population.** When "some players love it, some bounce," segment before you generalize. Is the bounce concentrated in newcomers (a teaching failure) or veterans (a depth ceiling)? Achievers, explorers, or the socially motivated? The complaint that looks contradictory in aggregate often resolves cleanly once you split the population.

## The hard bugs

Every domain has its nightmare bugs — the ones that resist the triage sequence and humble experienced people. Here are this domain's, and how a staff designer corners each.

**The "fun on paper, dead in hand" bug.** The design is elegant, the systems interlock, the spreadsheet is beautiful — and it's boring to play. This is the game-design heisenberg: the more you analyze it as a system, the more it looks correct, because the failure lives in the felt texture, not the structure. Corner it by refusing to evaluate on paper. Put it in a real hand, watch the face, and trust the thumb over the diagram. Nine times out of ten the fix is feel — latency, feedback, forgiveness — not systems.

**The dominant strategy that only emerges at mastery.** Early playtests look balanced; then the community finds the one optimal loop and the game collapses into a single correct answer. This is the design equivalent of a bug that only appears at scale — it's invisible until players are better than your testers. Corner it by playtesting with *degenerate optimizers*, not average players: hand the build to the person who will try to break it, and treat "what's the cheesiest thing I can do?" as a first-class test. The spreadsheet won't catch it because the spreadsheet assumes the average player; only an adversarial hand finds it.

**The economy that inflates in the third hour.** Every short playtest feels balanced; the failure only appears over a full session or campaign as sources quietly outrun sinks and currency goes worthless. This is the prod-only bug of game design — it doesn't reproduce in the short slice where all your testing happens. Corner it with the economy model, not more short playtests: plot net faucet-minus-drain across a full session and find where it crosses zero. The crossing point is the bug's address.

**The teaching failure the designer can't see.** You built the mechanic, so you cannot un-know it — every introduction looks obvious to you, and you're blind to the player's confusion. This is the curse-of-knowledge heisenbug: your own understanding changes the thing you're trying to observe. Corner it with fresh players and total silence. The first-time player who has never seen the game is the only valid instrument, and the instant you coach them you destroy the reading. Timestamp the confusion; do not explain it away.

**Emergence you can't reproduce.** In systemic games a player reports a wild, broken, or magical situation and you can't make it happen again — the interaction of many rules produced a one-off you didn't script. This is the genuine race condition of design: order-dependent, state-dependent, rare. Corner it by capturing state, not by reasoning forward. Get the replay, the save, the sequence of inputs; reconstruct the exact conditions rather than trying to imagine your way to the combination. If you can't capture it, add the instrumentation that will catch it next time, and stop guessing.

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves you from confident, expensive mistakes.

- **"Players said make it faster / harder / add more."** Stated fixes are almost always mislabeled feelings. "Faster" usually means "I was bored" — which could be pacing, feedback, or difficulty, none of which are speed. Treat player prescriptions as symptom reports, never as diagnoses. The player is a sensor, not an engineer.
- **"It's too hard" at a spike.** The complaint says difficulty; the cause is often *legibility*. Players call a fight unfair when they couldn't read the attack, see the threat, or understand why they died — a feedback and signposting problem wearing a difficulty costume. Nerfing the numbers "fixes" the complaint while leaving the real wound open.
- **"The late game is boring, add content."** More content is the reflex and usually the wrong fix. A boring late game is typically a dead long-term loop or a collapsed economy — the structure stopped promising anything. Pouring content into a broken motivational arc just gives players more of what already isn't working.
- **A metric moved, so the last change caused it.** Telemetry shows a drop right after your patch, so you blame the patch. But funnels are blind to counterfactuals — the drop might be a seasonal dip, a marketing change, or a cohort shift. Correlation in a funnel is a hypothesis, not a verdict; confirm with an observed player before you revert.
- **One loud playtester.** The vivid rage-quit you watched feels like *the* problem, but five players is a qualitative instrument with no base rate. Fixing the outlier you happened to witness can wreck the experience for the silent majority who were fine. Existence is not frequency.

## When to stop debugging

The staff-level judgment is knowing that root-causing and stabilizing are different jobs, and that sometimes stability comes first. In a live game, a dominant strategy trending across the community, an economy visibly inflating, or a difficulty wall spiking your retention is actively bleeding players *while you investigate*. Root cause is a luxury the bleed doesn't always afford.

Stop root-causing and stabilize when the failure is *ongoing and compounding*: every hour the dominant strategy spreads, more of the community learns it and the meta calcifies harder; every day the economy inflates, more players bank worthless currency that a later fix will feel like a takeaway. In those cases the staff move is mitigate-first — hotfix the number, gate the exploit, flatten the spike — to stop the loss, *then* root-cause at leisure. The mirror case: hold off on a "fix" when you don't yet understand the cause and the change is systemic. Rewriting a whole system on a hunch destroys the balance data you've gathered and often trades a known bug for an unknown one. A single lever you can reverse beats a redesign you can't.

Preserve evidence while you stabilize. Before you patch the number, snapshot the telemetry, save the replays, and record the current balance state — because the mitigation *changes the thing you were trying to diagnose*, and if you don't capture the failing state first, you lose the only data that could have explained it. The discipline is: stop the bleeding, but photograph the wound on your way to the tourniquet. Tune one reversible lever rather than rewriting the system, so that if the mitigation is wrong you can back it out and still hold the evidence you saved.

## See also

- [Tools](./tools.md) — the instruments referenced throughout this playbook: prototypes, playtests, telemetry, economy models, MDA decomposition.
- [Concepts ladder](./concepts.md) — the vocabulary every diagnosis here depends on, from core loop to systems and emergence.
- [Balancing and economies (L06)](./lessons/L06-balancing-and-economies.md) — deep dive on dominant strategies, feedback loops, and economy tuning.
- [Game Development Fundamentals](../game-development-fundamentals/_index.md) — the engineering layer beneath the design (game loop, timing, input handling).
- [Game Programming Patterns](../game-programming-patterns/_index.md) — implementation patterns for the systems this guide designs.
- [Game AI](../game-ai/_index.md) — designing and debugging the agents that populate your encounters.
