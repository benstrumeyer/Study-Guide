# L03 — Denominating in Cost: Surface the Invisible Costs

> **The sticker price is almost never the real cost.** The real cost of an engineering decision is engineering time (the scarce resource on a small team), the carrying cost of maintaining what you build, the opportunity cost of what you didn't build, and the cost of delay. Make the invisible costs visible or every choice will look free.

**Tier:** Intermediate  ·  **Lesson handle:** A total-cost-of-ownership comparison for one real build-vs-buy or now-vs-later decision, with all four cost types named for each option.

---

## Intuition

The cheap printer is a trap everyone has fallen into. It costs almost nothing on the shelf, and then it costs a fortune in ink for years. The purchase price was the smallest part of the total cost, and it was the only part on display. Anyone who compared printers on sticker price alone bought the expensive one.

Engineering decisions are full of cheap printers. The "free" open-source library that costs you an afternoon every month keeping it from breaking. The hand-rolled solution that seemed cheaper than the vendor until you count the years you'll maintain it. The quick feature you shipped instead of the one that would have moved revenue. In each case the visible cost was small and the real cost was somewhere the operator couldn't see — which means your job is to make it visible.

---

## What's actually happening

### Engineering time is the real currency

On a small team — a solo founder, a first engineer, a shop of three — dollars are rarely the binding constraint. Engineer-hours are. There is a fixed, small budget of them per week, and every decision spends from it. This reframing is the heart of costing: when you quote the cost of something, the honest denominator is not "$X" but "Y days of the one engineer we have, which is Y days not spent on Z."

That last clause is what makes cost land. "This will take a week" is abstract. "This is a week of my time, which is the week I'd otherwise spend on the onboarding flow we said was the priority" is a decision. You have converted an hour count into a choice.

### The four costs

**One-time (build) cost:** the engineer-hours to build the thing. The only cost most people count, and usually the smallest over the life of the decision.

**Carrying cost (the maintenance tax):** what it costs to keep the thing alive after it ships — patching, monitoring, dependency upgrades, the bug it throws next quarter. Carrying cost is recurring and compounding: every system you own is a small standing tax on all future weeks. This is the ink. A hand-rolled thing that took three days to build might cost half a day a month forever; over two years that's the build cost several times over.

**Opportunity cost:** the value of the best thing you *didn't* build because these hours went here. It never appears on an invoice, which is exactly why it's dangerous. Every yes is a no to something else, and on a small team the something-else is usually visible and namable. Naming it is what turns a plan into a tradeoff.

**Cost of delay:** the value lost per unit time that a thing is late — revenue not earned, a competitor's head start, learning deferred. Cost of delay is what connects timeline to cost: "two weeks later" is abstract until it's "two weeks later is roughly one sales cycle, which is N deals we can't influence yet." (Rung 4 handles timeline itself; this is its price tag.)

### Build vs. buy, in cost terms

Most build-vs-buy arguments go wrong because they compare the build cost of building against the sticker price of buying, and building usually looks cheaper on that line. The honest comparison is total cost of ownership on both sides. Buying costs the subscription plus the integration plus the cost of being locked in. Building costs the build plus the carrying tax forever plus the opportunity cost of every future hour spent maintaining it instead of shipping product. Framed that way, "we can build that ourselves" often stops looking free — and sometimes it genuinely is the right call, but now for real reasons the operator can see.

### The sunk-cost trap

One cost that should never enter the decision: the money and hours already spent and unrecoverable. "We've already put three weeks into this approach" is emotionally heavy and logically irrelevant to whether continuing is the best use of the *next* hour. Operators fall into this as readily as engineers; part of denominating cost honestly is refusing to let sunk cost masquerade as a reason. The only costs that matter are the ones still ahead of you.

---

## The workflow (copy this)

1. **Convert to engineer-hours, then to a choice.** State the build cost in days of your actual, scarce capacity — and name what those days are *not* going toward.
2. **Add the carrying cost.** Estimate the recurring maintenance tax. Even a rough "about half a day a month" changes the picture.
3. **Name the opportunity cost.** What's the best thing displaced? Say it out loud.
4. **Price the delay, if timing matters.** What does each week of lateness cost in revenue or learning?
5. **For build-vs-buy, compare total cost of ownership — both sides fully loaded.** Not build cost vs. sticker price.
6. **Exclude sunk cost explicitly.** If someone raises "but we've already spent...," name it as sunk and set it aside.

---

## Produce the artifact

A total-cost-of-ownership comparison for one decision:

```
Decision: [Build X ourselves] vs. [Buy/use Y]  (or: [Do it now] vs. [Do it later])

| Cost type        | Option A (build)                     | Option B (buy)                    |
|------------------|--------------------------------------|-----------------------------------|
| One-time (build) | [~N days of our one engineer]        | [~M days to integrate]            |
| Carrying (tax)   | [~X days/month, forever]             | [$/month + occasional upgrade]    |
| Opportunity      | [The [feature] we don't ship this Q] | [Fewer hours displaced]           |
| Cost of delay    | [N weeks later = ~one sales cycle]   | [Live in days]                    |
| Lock-in / exit   | [None, but we own it forever]        | [Migration pain if we leave]      |

Honest read: [one or two sentences on which is cheaper once fully loaded, and why]
Sunk cost deliberately excluded: [what we've already spent that does NOT count]
```

If your comparison only has the "one-time" row filled in, you're comparing sticker prices — keep going.

---

## Pitfalls

**Pitfall 1: Quoting the sticker price only.**
The tell: your cost comparison has one line — build hours — and building wins. Fix: load in carrying, opportunity, and delay before comparing.

**Pitfall 2: Ignoring the carrying tax.**
The tell: "it's just three days to build" with no thought to the years of upkeep. Fix: every system you own is a standing tax; estimate it, even roughly.

**Pitfall 3: Treating opportunity cost as unreal because it's not invoiced.**
The tell: you count only what you spend, never what you forgo. Fix: name the displaced work explicitly — it makes the yes into a visible tradeoff.

**Pitfall 4: Sunk-cost reasoning.**
The tell: "we've already invested so much" as an argument to continue. Fix: only forward costs matter; name the sunk cost and set it aside.

---

## Terms used

- **Engineering time (as currency):** the scarce resource on a small team; the true denominator of cost.
- **Carrying cost (maintenance tax):** the recurring cost of keeping a thing alive after it ships.
- **Opportunity cost:** the value of the best thing not built because these hours went here.
- **Cost of delay:** the value lost per unit time a thing is late.
- **Total cost of ownership (TCO):** build + carrying + commitment costs over the life of a choice.
- **Sunk cost:** already-spent, unrecoverable resources; irrelevant to the forward decision.

---

## Going deeper

**Practice:** Take a "we'll just build it" decision from your past and reconstruct its total cost of ownership with hindsight. Was the thing you built actually cheaper than buying, once you count the carrying tax you've paid since?

**Bridge to rung 4:** Cost of delay only means something once you can say honestly *when* things land. Rung 4 takes the estimation ladder's ranges-not-points discipline and adds the operator layer — the critical path, and the levers that actually move a date.
