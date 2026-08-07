# Interface Craft: Debugging at Staff Level

> How motion actually breaks — flicker on unmount, jank that only shows on real hardware, springs that fight your own CSS, gestures that snap on release — and the ordered, evidence-first way a staff engineer corners each one instead of nudging numbers until it looks okay.

Debugging motion is strange because half the failures aren't crashes or wrong output — they're *feelings*. "It feels cheap." "It hitches." "It fights me." The novice trap is to treat these as taste problems and respond by nudging durations and easing values semi-randomly until the feeling goes away, which sometimes works and never teaches you anything. The staff engineer's move is to convert every one of these felt failures into a measurable one — a dropped frame, a repaint, a key change, a velocity discontinuity — because a measurable failure has a location, and a location has a fix. This playbook is about that conversion.

## How this layer fails

Motion has its own characteristic failure modes. Naming them precisely is half the battle, because each one has a different first move.

- **Jank (dropped frames).** The animation's math is fine but the browser can't render it in 16ms, so frames drop and the motion stutters. Almost always caused by animating a layout-triggering property (width, top, margin), doing expensive work on the main thread during the animation, or promoting so many layers that the compositor itself chokes.

- **Exit flicker and mount/unmount glitches.** An element that should animate *out* instead vanishes instantly, or double-renders, or flashes. In React this is the unmount problem (L05): the DOM node is gone before the exit animation can run, or `AnimatePresence` lost track because a `key` changed unexpectedly.

- **Spring-vs-tween conflicts.** Two motion systems fight over the same property — a Motion `layout` animation and your own CSS transition both trying to own an element's position, or a spring redirecting into a duration tween. The symptom is a stutter, a snap, or a visible "double move."

- **Interruption failures.** The animation looks perfect fired once, cleanly, and falls apart the instant a human interrupts it — spams a toggle, flicks a drawer open-and-closed, changes their mind mid-drag. It restarts from zero, jumps, or fights the new input. This is the exact gap between "good" and "great" (L08).

- **Velocity-handoff seams.** A dragged surface follows the finger perfectly, then on release there's a visible discontinuity — the spring starts from zero velocity instead of inheriting the finger's momentum, so the motion "hits a wall" at the moment of release.

- **Device-specific jank (prod-only feel).** Buttery on your laptop, stuttery on a real mid-range phone. The single most common way motion "passes review" and still ships broken, because the reviewer's hardware had budget the user's doesn't.

- **Reduced-motion breakage.** With `prefers-reduced-motion` on, the interface either still swings large distracting movement (ignored the setting) or goes completely dead and stops communicating state changes (over-applied it). Both are failures.

## The triage sequence — the first 15 minutes

Order matters, and the order is driven by a single principle: **separate "is it broken" from "does it feel wrong," and separate "the math" from "the render," before you touch a single value.**

**First: reproduce it deliberately and name the failure mode.** Trigger the exact interaction that feels wrong and match it against the taxonomy above. Is this jank, a flicker, an interruption failure, a handoff seam? You cannot debug "it feels off" — you *can* debug "the exit flickers when I close it twice fast." Naming it picks your next move for you.

**Second: decide whether it's a render problem or a logic problem — with a measurement, not a guess.** Open the Rendering tab, turn on paint flashing, and trigger it. If the element repaints every frame, this is a render/cost problem — go to the Performance panel next. If it renders cheaply but *still feels wrong*, this is a logic/timing problem — the values, the keys, or the physics are wrong, and profiling won't help you. This one branch saves you from the most common wasted hour in motion debugging: profiling a problem that was never about performance, or eyeballing timing on a problem that was actually dropped frames.

**Third, if it's a render problem: profile a throttled recording and read which frame stage blew the budget.** Long layout blocks mean you're animating geometry — the fix is transform/opacity (L03). Long script blocks mean main-thread contention. You look at *which stage* before you look at *which line*, because the stage tells you the category of fix.

**Third, if it's a logic problem: slow it down until you can see it.** Animations inspector to 10% global speed, or your own slow-motion toggle, and watch the failure unfold frame by frame. A flicker that's invisible at 200ms is obvious at 2000ms. *Why this order:* you always cut the problem in half (render vs logic) with a cheap measurement before you invest in the expensive tool for either half.

## Localizing the fault

The domain-specific bisection question is always: **can I cut the search space in half with one cheap toggle?** Motion gives you unusually sharp ones.

- **The paint-flashing cut.** One toggle tells you compositor vs main-thread. That's the biggest single bisection in the domain — it eliminates half of all possible causes in ten seconds.

- **The isolation cut.** Rip the suspect animation out of the page and reproduce it alone on a bench (your L04 playground is built for exactly this). If it misbehaves in isolation, the bug is in the animation itself — the values, the physics, the keys. If it behaves perfectly alone but breaks in the page, the bug is an *interaction*: something adjacent is invalidating layout, contending for the main thread, or fighting for the same property. This cut separates "my spring is wrong" from "my spring is fine but something else is stepping on it," which are completely different investigations.

- **The property cut.** When you can't tell which property is expensive, animate them one at a time. Comment out the transform, leave the opacity; then swap. Whichever one, animated alone, still janks is your culprit.

- **The one-vs-many cut.** For a choreographed sequence (L06) that stutters, drop it to a single element. If one element is smooth and the group janks, your problem is orchestration cost — too many simultaneous layers or staggered timers — not any individual animation.

- **The hardware cut.** Reproduce on throttled CPU, then on a real device. If it only breaks throttled/on-device, it's a budget problem, not a logic problem — no amount of re-reading the code will reveal it, because the code is correct and the machine is just slower.

## The hard bugs

**The exit-animation heisenbug (key churn).** An element flickers or fails to animate out, but only sometimes, and never when you're watching closely. The cause is almost always a `key` that changes when you didn't expect — a re-render regenerates an ID, or a list re-keys, and `AnimatePresence` (L05) sees the old element as *gone* and a *new* one arriving rather than one element leaving. **How a staff engineer corners it:** stop watching the animation and start watching the keys. Log or inspect the key across the renders that bracket the flicker. A stable key is the fix; the animation was never the problem. This is a heisenbug precisely because the observation (slowing down, adding logging) changes the render timing enough to hide it — so instrument the *key*, which is stable to observe, not the *motion*, which isn't.

**The prod-only phone jank.** Flawless in review, janky for users. It's a heisenbug of *hardware*, not timing. **How to corner it:** never trust your own machine as the last word. Profile throttled by default, and keep one genuinely mid-range physical device around to test on. The frame budget that's invisible on your laptop is the entire problem on the phone — you can only see it by removing the budget, either by throttling or by using the slower hardware.

**The spring-CSS turf war.** An element stutters or double-moves because two systems both believe they own its position — a Motion `layout` animation and a CSS `transition` on the same property, most classically. **How to corner it:** the isolation cut plus the property cut. Establish that exactly one system should own each animating property, then find the second owner and remove it. The tell is a motion that looks like two slightly-offset copies of the same move; that's two controllers, not one bug.

**The velocity-handoff seam.** A dragged surface hits a wall on release instead of flowing into its settle. The finger's motion and the spring's motion are two segments that don't share a velocity at the seam (L08). **How to corner it:** slow it to 10% and watch the exact release frame. If the surface is moving fast under the finger and then momentarily *stops* before the spring pulls it, the release velocity isn't being handed to the spring — the spring is starting from zero. The fix is conceptual (the spring must inherit the gesture's velocity at release), and the slow-motion view is how you *see* the seam you're feeling.

**The rapid-repeat collapse.** Everything's fine until a user spams the trigger, and then animations pile up, fight, or freeze. **How to corner it:** reproduce it *on purpose* — this is the whole point of L08's hardening. Fire the trigger as fast as you can and watch with the FPS meter and slow-motion. The failure is usually that each new trigger starts a fresh animation instead of redirecting the in-flight one, which is the structural argument for springs (L04): a spring redirects, a queued tween pile-up doesn't.

## False trails

Motion has a few symptoms that reliably point people at the wrong cause. Knowing them saves hours.

- **"The animation is too slow, so I'll shorten the duration."** Often the real problem is dropped frames, not duration — a 300ms animation that drops half its frames *feels* slow and laggy, and shortening it to 200ms just gives you a shorter laggy animation. Measure for jank before you touch duration.

- **"It janks, so my easing is wrong."** Easing and jank are unrelated axes. Easing is how the motion *spends* its time; jank is the browser failing to *render* the frames. A janky animation with perfect easing still janks. Check the render path first; only tune easing once the frames are landing.

- **"`will-change` will fix the stutter, so I'll add it everywhere."** `will-change` promotes layers, and layers cost memory; sprinkle it widely and you can *cause* jank by overwhelming the compositor, producing the exact symptom you were trying to cure. If adding it made things worse, that's your answer — it's a scalpel, not a seasoning (L03).

- **"It's smooth for me, so it's fine."** The most expensive false trail in the domain. Your machine's spare budget is hiding the problem, not proving its absence. "Smooth for me" is never evidence until it's "smooth throttled" or "smooth on the phone."

- **"Reduced-motion is broken, so I'll disable all motion when it's set."** Over-correction. The user asked for *reduced* movement, not a dead interface (L09); killing the state-change feedback trades one failure for another. The tell that you've over-applied is that the reduced path stops communicating what changed.

## When to stop debugging

A staff engineer knows that motion bugs are almost never incidents — a janky drawer is a quality problem, not a page-down — so the calculus is different from a production outage. But the mitigate-first instinct still applies in two shapes:

**Ship the reduced version, keep root-causing the full one.** If a specific animation janks on real hardware and you can't corner it before the release, the staff move is to gate it: ship the interaction with the motion simplified or removed (which the `prefers-reduced-motion` path you already built gives you for free), and keep the janky version behind a flag or on a branch to fix properly. A missing animation is invisible to users; a stuttering one actively cheapens the whole product. Degrade to still, not to broken.

**Stop chasing the last 5% of feel when it's stopped being a bug and become a preference.** L07 is explicit that the final 20% of a rebuild is where the craft lives — but there's a point past which you're no longer closing a measurable gap and are instead relitigating taste against a reference that maybe you shouldn't match exactly anyway. When the frame-by-frame diff shows you're within a frame or two and the remaining difference is arguable, that's a stopping point, not a failure. Log what you tried so the next person doesn't rediscover the same dead ends.

**How you preserve evidence while stabilizing.** Before you gate or simplify a broken animation, capture the proof: save the throttled Performance recording that shows the dropped frames, and screen-record the failure itself at high frame rate so the misbehavior is scrubable later. The instinct to just "turn it off and move on" throws away exactly the evidence the real fix will need — and motion bugs are heisenbugs often enough (key churn, hardware-specific jank) that a reproduction you captured today may be one you cannot reproduce on demand next week. Capture first, then stabilize.

## See also

- [Tools](./tools.md) — the instrument panel these investigations run on
- [Concepts ladder](./concepts.md) — the rung structure this playbook keeps pointing back into
- [../web-performance/_index.md](../web-performance/_index.md) — the 60fps budget, the frame lifecycle, and profiling mechanics underneath the jank work
- [../browser-rendering-pipeline/_index.md](../browser-rendering-pipeline/_index.md) — layout / paint / composite, the model behind every render-vs-logic cut
- [../accessibility/_index.md](../accessibility/_index.md) — the `prefers-reduced-motion` contract and what "reduced, not none" actually owes users
