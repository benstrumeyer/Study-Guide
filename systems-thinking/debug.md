# Systems Thinking: Debugging at Staff Level

> How to diagnose when your *analysis of a system* — or the intervention you shipped from it — is the thing that's broken, and how to corner the classic backfires before they cost you another quarter.

"Debugging" in this domain is not stepping through code. It is the architect's core skill from [L10](./lessons/L10-the-architect-intervening-humbly.md): reading the wreckage of a change that backfired and *naming the mechanism* — because until you name it correctly, you'll keep firing innocent parts while the structure that produced the behavior sits untouched, ready to produce it again through whatever you drop in next. This page is the staff-level playbook for that diagnosis: how systems analyses fail, the order in which you look for the fault, how to cut the search space, the nightmare bugs of the discipline, the false trails that reliably mislead, and when to stop root-causing and stabilize. It assumes the vocabulary of [the concepts ladder](./concepts.md) and the instruments of [the toolbox](./tools.md).

## How this layer fails

The failures here are not bugs in a program — they're failures of *seeing*, and each has a distinct signature you can learn to recognize.

- **Wrong boundary.** You modeled the system, but the loop actually causing the behavior lives *outside* the box you drew. Your map is internally correct and still can't explain the symptom, because the cause was something you declared an "external given." This is the single most common analysis failure and the first one to suspect.
- **Stock/flow confusion.** You reasoned about a level as if it were a rate (or vice versa) — expecting a backlog to drop the instant you touched a faucet, or predicting the wrong *direction* of change because you compared a stock to a flow. The plan mispredicts not by degree but by sign.
- **Ignored delay.** You judged an intervention before its effect could arrive, or acted a second time before the first action landed. The system oscillates, or a good fix gets cancelled right before payoff, and you conclude "it didn't work" when the truth was "it hasn't arrived yet."
- **Fought a balancing loop.** You pushed a stock toward a level the system's implicit goal doesn't want, and the loop quietly undid your fix and steered back. It *feels* like the system is fighting you because, structurally, it is.
- **Low-leverage push.** You spent real force on a parameter — a threshold, a budget, a staffing number — and the system's character didn't change, because you pushed where leverage is weakest. The intervention "did nothing" not because it was too small but because it landed in the wrong *place*.
- **Right leverage, wrong direction.** You found a genuine high-leverage point and pushed it the wrong way — strengthening a runaway reinforcing loop, or weakening the balancing loop that was holding the system stable. This is worse than doing nothing; it's an accelerant.
- **Goodhart / gaming.** You set a measure as a target and the system optimized the *measure* instead of the goal it stood for. The number went green while the thing it represented went red, or the incentive worsened the very problem it targeted (the cobra effect).
- **Local optimization starving the whole.** You made a part better on its own metric and coupled it — through a shared resource, a hand-off, or a common loop — to a whole that got worse. Every scorecard is green and the customer still suffers.

## The triage sequence

When a change has backfired and you have fifteen minutes, the *order* matters as much as the moves, because the cheap-to-check, high-frequency causes come first and each rules out a whole class before you spend effort on the next.

1. **First: has the effect even had time to arrive?** Before anything structural, account for the **delay**. A good intervention is indistinguishable from a failed one for exactly as long as its lag lasts. Ask "how long until this *should* show up, and has that long passed?" You check this first because it's the highest-frequency cause of "it didn't work" and the cheapest to rule out — and because if you skip it, you'll go re-engineer a fix that was actually working.

2. **Second: is this an event or a pattern?** Draw the **behavior-over-time graph** and zoom the time axis out. You do this second because it decides *what kind of problem you have*: a one-off event and a recurring pattern demand completely different responses, and reacting to a point on a curve as if it were a singular event is the defining beginner error. The shape also hands you your first hypothesis about which loops are involved.

3. **Third: is the cause even inside my boundary?** Before you interrogate the loops you drew, drag the **boundary** outward one ring and ask whether the mechanism lives in a loop you exiled. You check this before deep loop analysis because a beautiful investigation *inside* the wrong box will confidently produce the wrong answer — there's no point tracing internal loops if the culprit is an upstream hand-off you declared external.

4. **Fourth: which mechanism's signature does the wreckage match?** Now, and only now, match the symptom to the failure taxonomy above — balancing loop, Goodhart, local optimization, low-leverage push, wrong direction. By this point you've ruled out "too early to tell," established event-vs-pattern, and confirmed the cause is in-frame, so the structural diagnosis is being done on a real, in-boundary, established pattern rather than on noise.

The logic of the order is triage-by-frequency-and-cost: rule out the delay (common, cheap), then the event/pattern confusion (decides the whole response), then the boundary (or your loop analysis is void), *then* the specific structural mechanism (expensive, and only meaningful once the first three are cleared).

## Localizing the fault

The search space in a systems problem is "which of many loops, delays, and couplings is producing this?" Here's how you cut it in half.

- **Bisect by loop polarity using the curve's shape.** The BOTG shape immediately halves the search: accelerating growth or collapse points at a *reinforcing* loop and lets you ignore the balancing ones; oscillation points at a *balancing loop with a delay* and lets you ignore the pure reinforcing structures; an S-curve says a reinforcing loop is hitting a constraint, so you go find *both* the engine and the brake. You've eliminated half the candidate structures before examining a single arrow.

- **Bisect in time: when did the shape change?** Find the inflection point on the curve — the moment growth turned to oscillation, or flat turned to steep. Whatever structural change happened *near that time* (a new incentive, a removed buffer, a policy) is your prime suspect. This converts "search all of structure" into "search what changed around date X."

- **Bisect the boundary: halve the map, not the code.** When you can't tell which region of a large map holds the fault, cut the map in two along its weakest coupling and ask which half could produce the symptom *alone*. Often one half obviously can't, and you've halved the system. Repeat.

- **Trace the coupling backward from the harmed whole.** For local-optimization bugs, start at the thing that got worse and walk *upstream* along shared resources and hand-offs until you reach the part that was locally optimized. The coupling is the wire; follow it back from the victim to the "winner."

- **Follow the incentive, not the person.** For gaming bugs, don't audit individuals — ask "given the measure we set, what is the locally rational move?" The gaming behavior is almost always the *rational* response to the structure, which means you can predict *where* it's happening by asking where the incentive points, not by hunting for bad actors.

## The hard bugs

These are the classic nightmares of the discipline — the ones that eat weeks — and how a staff engineer corners each.

- **The delayed backfire (the slow-motion heisenbug).** A change looks fine for weeks, then the system turns on you, and by the time the damage shows the original change is long forgotten and blamed on something recent. The delay severed cause from effect in time. *Cornering it:* build a timeline that reaches back *past* the delay length, not just the recent past. When you find a symptom, ask "what changed one delay-length *ago*?" — not "what changed yesterday." Delay accounting done up front (per [the toolbox](./tools.md)) is what makes this timeline possible.

- **The fix that won't stick.** You solve it, it comes back; you solve it again, it comes back again — a balancing loop is steering the stock to its implicit goal and quietly undoing you each time. *Cornering it:* stop re-applying the fix and instead *find the goal*. What level does the system keep returning to, and who or what is holding that as its (usually unspoken) target? You can't out-push a balancing loop; you have to change its goal or weaken the loop itself, which means you must first name it.

- **The green-dashboard disaster (Goodhart in the wild).** Every metric is healthy and the actual outcome is rotting — the proxies decoupled from the goal the moment they became targets. This is a heisenbug of measurement: the act of watching (rewarding) the metric changed the behavior it measured. *Cornering it:* stop trusting the dashboard and go watch the *raw behavior* the metric was supposed to represent. Then find the paired metric that gaming would light up (reopens behind closures, errors behind latency). If you have to add the pair now, you've learned the setup lesson the hard way.

- **The "all parts pass, system fails" emergent bug.** Every component is individually correct and the whole behaves badly — because the behavior *is not in any part*, it's in the interactions. Decomposition, the engineer's reflex, actively hides it. *Cornering it:* stop testing parts harder and instrument the *relationships* — the hand-offs, the shared resources, the timing between components. The bug lives in the wiring, so you have to look at the wiring, which means resisting the strong pull to keep zooming into the parts.

- **The oscillation nobody ordered.** Supply lurches between glut and shortage; autoscaling flaps; hiring whipsaws frantic-to-frozen — and each actor swears they're responding sensibly. This is a balancing loop plus a delay, amplified by everyone over-correcting during the lag. *Cornering it:* measure the delay explicitly and look for the second action taken *before the first landed*. The cure is almost always to slow down the correction or shorten the delay — not to push harder, which makes the swings bigger.

## False trails

Some symptoms in this domain reliably point competent people at the wrong cause. Learn them as traps.

- **"The intervention failed" — when it just hasn't arrived.** The most expensive false trail in the discipline. A flat metric after a good change screams "failure," so people cancel it right before the delayed effect would have landed. The tell: has enough time passed for the effect to *possibly* show? If not, "failed" is unprovable.
- **"That person / team is the problem" — when the structure is.** Blaming the part is the default human move and almost always wrong for a structural behavior. The tell: would a *different* person in that same seat, facing the same incentives and hand-offs, likely behave the same way? If yes, you're looking at the structure wearing a person's face.
- **"The number's green, we're fine" — surrogation.** Mistaking the proxy for the goal sends you managing the dashboard while the business rots. The tell: has anyone looked at the *actual outcome* the metric stands for, recently, directly? A healthy proxy with an unexamined goal is a trap, not a status.
- **"The last thing we changed broke it" — recency bias against delay.** When a delayed effect finally surfaces, the nearest recent change gets blamed, and you'll "fix" an innocent change while the real culprit sits one delay-length back. The tell: does the blamed change have a *plausible mechanism*, or is it just the most recent thing you can see?
- **"We tested every component, so the system is fine."** Emergent failures live in the interactions, so exhaustive part-testing can be 100% green while the whole is broken. The tell: are you testing parts in isolation and inferring the whole? The whole has behaviors no part has — you have to test the whole.
- **"Reported incidents dropped, so we're safer."** Sometimes you didn't reduce incidents, you reduced *reporting* — the cobra effect on a safety metric. The tell: did the underlying thing improve, or only the count of the thing that's now incentivized to be low?

## When to stop debugging

Root-causing a system is open-ended — there's always one more loop to trace — and the staff judgment is knowing when to *stop analyzing and stabilize*, because a system that's actively harming users or burning trust is not waiting for your perfect map.

**Mitigate first when the bleeding is structural and ongoing.** If a reinforcing loop is running downhill — a death spiral, a cascading outage where each failure loads the survivors until they fail too, a trust drain that's compounding — you do *not* finish the diagnosis first. You interrupt the loop *now* with whatever blunt instrument breaks the circle (shed load, roll back the change, pause the incentive), even a crude one, because every minute the reinforcing loop runs it gets harder to stop. Elegance is for after the curve stops accelerating.

**Rollback beats forward-fix when you can't yet name the mechanism.** If a change backfired and you haven't diagnosed *which* mechanism, reverting is usually safer than shipping a forward fix built on a guess — because a forward fix aimed at the wrong mechanism is itself a fresh intervention that can backfire, and you've now got two changes tangled in the same delay. Undo first, diagnose second, re-intervene third.

**But preserve the evidence while you stabilize.** The trap is that mitigating destroys the very data you need to root-cause, and then the pattern recurs and you're blind. So a staff engineer stabilizes *and* preserves in the same motion: snapshot the behavior-over-time graph and the current metric levels *before* you roll back; note the exact timestamp of every mitigating action (so you can later separate its effect from the original fault, mindful of delays); and record what you *expected* the mitigation to do so you can check it against what actually happened. The discipline is that stabilizing is itself an intervention — it has its own second-order effects and its own delay — so you treat it with the same rigor: small, observed, reversible, logged.

**Then resume the diagnosis with the wreckage intact.** Once the system is stable, you go back and finish naming the mechanism — because the incident you didn't root-cause is the incident you'll have again, and the log you preserved is what turns this one-off fire into a diagnosed pattern you can actually design out.

## See also
- [Tools](./tools.md) — the instruments (maps, graphs, the iceberg, leverage ranking, pre-mortems) this playbook uses.
- [The concepts ladder](./concepts.md) — the underlying vocabulary of stocks, flows, loops, delays, and leverage.
- [Incident response](../incident-response/_index.md) — the operational discipline of stabilizing under fire.
- [Debugging](../debugging/_index.md) — the code-level sibling craft of cornering a bug.
- [Staff-level thinking](../staff-level-thinking/_index.md) — the judgment that decides when to stop and stabilize.
