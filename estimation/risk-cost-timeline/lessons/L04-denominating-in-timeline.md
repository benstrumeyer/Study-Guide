# L04 — Denominating in Timeline: Connect the Work to a Date Honestly, and Name What Moves It

> **The date is the most-demanded and most-abused currency.** Translating into timeline means connecting technical work to *when* — as a range, not a point (this is the estimation ladder's core discipline) — identifying the critical path that actually gates the date, and handing the operator the three levers that genuinely move it.

**Tier:** Intermediate  ·  **Lesson handle:** A timeline for one real piece of work showing the critical path, an honest range, and the specific levers that would pull the date in — with what each lever costs.

---

## Intuition

A GPS never tells you "you'll arrive at 4:52." It tells you "4:45–5:05, depending on traffic near the bridge," and it updates as it learns. The width of that window is not vagueness — it's the honest shape of what's knowable right now, and the bridge is the part that could blow the estimate. Everyone accepts this from a navigation app and then demands a single dot from an engineer.

And think about a wedding cake. You cannot decorate it until it's baked, and you cannot bake it until it's mixed. Those steps are a chain — the *critical path* — and the delivery time is set by the chain, not by the fast little tasks hanging off the side. Buying the candles can happen any time; it never gates the cake. Most of what makes a date move (or not) is understanding which of your tasks are the baking and which are the candles.

---

## What's actually happening

### Ranges, not points — the discipline carries over

This rung does not re-teach what the sibling ladder already established: that a point estimate is a weather cone collapsed to a dot, that the honest unit of an estimate is a range, and that the range width *is* the information. (See [estimation / L05 — ranges, not points](../../estimation/lessons/L05-ranges-not-points.md).) Assume all of that. What's new here is the operator layer on top: once you have an honest range, how do you present a *date* in a way a non-technical decision-maker can act on?

### The critical path is what you actually range

A feature is a graph of tasks, some dependent, some parallel. The date is set by the longest chain of dependent tasks — the critical path — because everything off that path has slack. This matters enormously for the operator conversation, because it tells you *what to talk about*. You don't range all twenty tasks in the room; you identify the critical path (usually the fat-tail, high-unknown tasks from the estimation ladder sit here), range that, and note that the rest fits inside its shadow.

It also tells the operator where their attention is worth spending. "The thing gating this date is the payment integration; everything else fits around it" tells them precisely where a decision of theirs could help — and where it can't. Pouring urgency on a candle task moves nothing.

### What actually moves a date — the three levers

Here is the single most useful thing you can hand an operator, and the thing engineers most often fail to make explicit. A delivery date can be pulled in by exactly three levers, and nothing else:

1. **Cut scope.** Ship less. The most reliable lever and usually the cheapest — but it's the operator's call what to drop, so you have to surface it as a choice.
2. **Add capable hands.** More people *can* help — net of ramp-up cost, and only on parallelizable work. Adding a person to a single critical-path task often slows it (the classic result that throwing bodies at a late project makes it later). Say this honestly.
3. **Accept more risk.** Skip the tests, defer the hardening, take the shortcut. This genuinely moves the date — by borrowing against the risk currency. It's a legitimate lever *if the operator chooses it knowingly*, which means you must name the risk you'd be trading away.

What is *not* a lever: pressure, wishing, optimism, or an engineer quietly working weekends to hit a number they never should have committed to. When an operator says "can we go faster," the professional answer is not "I'll try" — it's "yes, via one of these three, and here's what each costs you." That sentence hands them the controls.

### Estimate, target, commitment — keep them distinct

The sibling ladder's first rung draws a line the timeline conversation lives or dies on: an **estimate** is your honest forecast of what's likely; a **target** is a date someone would like to be true; a **commitment** is a promise you'll be held to. Under pressure these collapse into each other — a manager states a target, you give a most-likely estimate in response, and somewhere in the conversation it silently becomes a commitment. Your job is to keep the words separate out loud: "My *estimate* is three-to-five weeks. If the *target* is four, that's achievable but assumes the integration goes cleanly — I can *commit* to four only if we agree now to cut [scope] if it doesn't."

---

## The workflow (copy this)

1. **Sequence the work.** Lay out tasks and their dependencies.
2. **Find the critical path.** The longest chain of dependent tasks. That chain sets the date; the rest has slack.
3. **Range the critical path.** Apply ranges-not-points to the chain, concentrating on the fat-tail tasks. This is your honest date range.
4. **Separate estimate / target / commitment.** Name which is which in the conversation.
5. **Surface the three levers.** For a requested earlier date, spell out: what scope you'd cut, whether hands help here (often they don't), and what risk you'd accept — with the price of each.
6. **Hand over the date and the levers together.** Never a bare number. A number plus its levers is a decision; a bare number is a trap.

---

## Produce the artifact

```
Work: [name]

Critical path (the chain that gates the date):
  [Task A] → [Task B, fat-tail] → [Task C]
Off-path (has slack, doesn't gate): [Task D], [Task E]

Honest range for the critical path: [X–Y weeks]
  Most likely: [Z]. Wide because: [the fat-tail task's unknown].

Estimate / target / commitment:
  Estimate: [X–Y]. Target (if any): [ ]. Commitment I can make: [ , under what condition].

Levers to pull the date in:
  - Cut scope: drop [feature] → saves ~[N]; costs us [what we lose].
  - Add hands: [helps / doesn't — critical path isn't parallelizable here].
  - Accept risk: skip [hardening/tests] → saves ~[N]; costs us [named risk].
```

If your artifact is a single date with no critical path and no levers, you've denominated nothing — you've just made a promise.

---

## Pitfalls

**Pitfall 1: The point date under pressure.**
The tell: "so, when?" and you answer with one number. Fix: answer with the range and the most-likely, exactly as the estimation ladder trained — the pressure doesn't change what's knowable.

**Pitfall 2: Confusing target with estimate.**
The tell: someone states the date they want and you nod as though you forecasted it. Fix: name the three words separately, out loud.

**Pitfall 3: Silent padding instead of honest ranging.**
The tell: you pad the number secretly to protect yourself. Fix: a visible range is more defensible and more trusted than a padded point that later looks either sandbagged or blown.

**Pitfall 4: A date with no levers.**
The tell: you hand over "four weeks" and stop. Fix: always pair the date with the three levers; that's what converts a number into a decision the operator can own.

---

## Terms used

- **Critical path:** the longest chain of dependent tasks; it sets the earliest finish.
- **Slack:** room for an off-path task to slip without moving the date.
- **Lever (on a date):** cut scope, add capable hands, or accept more risk — the only three things that move a date.
- **Estimate / target / commitment:** a forecast / a wish / a promise; keep them distinct.

---

## Going deeper

**Cross-reference:** Re-read the sibling ladder's L05 (ranges) and L01 (estimate/target/commitment) — this rung is their operator-facing application.

**Bridge to rung 5:** Notice that every lever spends a different currency: cutting scope spends nothing but the feature, adding hands spends cost, accepting risk spends risk. That's the tell that the three currencies are one coupled system — you can't pull one without paying at another. Rung 5 makes that triangle explicit.
