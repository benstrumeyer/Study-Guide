# L05 — The Trade Triangle: Risk, Cost, and Timeline Are Three Corners You Trade Against Each Other

> **You cannot optimize risk, cost, and timeline all at once — they're three corners of one triangle.** Pull the date in and you spend more or accept more; reduce risk and you spend time or money. The operator's job is to choose which corner to sacrifice; your job is to make the trade explicit and hand them the choice — not to silently optimize for the corner you personally care about.

**Tier:** Advanced  ·  **Lesson handle:** A one-page decision memo for a real decision: 2-3 genuine options at different points on the triangle, each denominated in all three currencies, with a recommendation and its reasoning.

---

## Intuition

"Fast, cheap, good — pick two" is a cliché because it's true, and it's the trade triangle in three words. The contractor who tells you that up front is the one you trust: "I can do it fast and cheap, but not to the finish you want; or fast and good, but it'll cost; or cheap and good, but not by your date. Which corner gives?" The contractor you end up furious with is the one who silently picked *good* — built you something beautiful, over budget, three weeks late — because they optimized for the corner *they* cared about and never told you a trade was being made.

Engineers are very often that second contractor. Left alone, most of us optimize for the risk corner — robustness, correctness, low-fragility — because that's what our craft rewards. And we do it silently, so the operator discovers only at the deadline that their timeline was quietly traded away for a robustness they never asked us to prioritize. The fix is not to stop caring about robustness. It's to put the trade on the table.

---

## What's actually happening

### Every decision is a point on the triangle

The three currencies are coupled. This is not a metaphor — it's mechanical, and rung 4 already showed it: the three levers that move a date each spend a different currency. Cut scope and you've held cost and risk while moving timeline. Add hands and you've bought timeline with cost. Skip the hardening and you've bought timeline with risk. There is no free direction. Any real engineering decision sits somewhere on this triangle, and moving toward one corner moves you away from another.

Once you see this, the operator conversation reframes. You're not delivering *a* plan; you're locating the operator's chosen point on a triangle they didn't know they were standing on. The decision that's theirs to make is *which corner gives*.

### The silent-optimization failure

The characteristic engineering failure is choosing a corner on the operator's behalf without telling them. It usually isn't malice — it's that the trade feels obvious to you ("of course we do it right") and you don't register that "right" spent a timeline the operator was counting on. The damage is twofold: the operator gets an outcome they didn't choose, and — worse for you — they learn they can't predict what you'll deliver, which is precisely the trust a first engineer needs to earn to become head of engineering.

The antidote is a discipline: whenever you notice yourself about to make a trade, stop and externalize it. The trade you were about to make silently becomes an option you present.

### Making the trade explicit: 2-3 real options

The deliverable is a small set of genuine options, each a different point on the triangle, each denominated in all three currencies. "Genuine" is load-bearing: three options where two are obvious strawmen is not a choice, it's a rigged vote, and operators can smell it. Each option should be something you'd actually be willing to build.

A good option set for, say, a real-time feature under time pressure might be: (A) full build — lower risk, higher cost, later; (B) thin version now, harden later — accept some risk, lower cost, sooner; (C) buy a vendor for the hard part — lowest risk on that part, ongoing cost, soonest. Three real points on the triangle, each with its risk / cost / timeline stated, and the operator can see exactly what each corner costs them.

### Recommend — and then hand over

Presenting options without a recommendation is its own failure: it dumps the cognitive load back on the person who came to you *because* they can't judge engineering. You have information they don't; withholding your read in the name of neutrality is abdication. So recommend one, and give the reasoning — the reasoning is what lets them overrule you intelligently.

But having recommended, hand the decision over. This is the **advise-and-hand-over** stance, and it's the same shape as "disagree and commit": you make the strongest case you can, the operator decides, and then you own the outcome regardless of which option they picked — without relitigating it later or slow-walking a choice you argued against. Advise like it matters; commit like it's yours. This posture, more than any single technical skill, is what reads as head-of-engineering material: it shows you can put the business's decision authority above your own preference while still bringing real judgment to it.

---

## The workflow (copy this)

1. **Frame the decision in one sentence.** What's actually being chosen.
2. **Locate the tension.** Which corner is under pressure — is the operator short on time, on money, or on tolerance for risk?
3. **Generate 2-3 genuine options at different triangle points.** Each one buildable, each favoring a different corner.
4. **Denominate every option in all three currencies.** Risk, cost, timeline for each — no blanks.
5. **Recommend one, with reasoning.** State your pick and *why*, in terms of the operator's pressured corner.
6. **Hand over the decision.** Make explicit that it's theirs, and commit to owning whichever they choose.

---

## Produce the artifact

A one-page decision memo:

```
Decision: [one sentence]
The corner under pressure: [time / cost / risk], because [context]

| Option              | Risk                    | Cost                      | Timeline        |
|---------------------|-------------------------|---------------------------|-----------------|
| A: [full build]     | [low — hardened]        | [high — N days]           | [later — X wks] |
| B: [thin now]       | [medium — defer hard.]  | [low — M days]            | [soon — Y wks]  |
| C: [buy the hard bit]| [low on that part]     | [ongoing $ + integration] | [soonest]       |

Recommendation: [Option B], because [it protects the timeline you're short on
  while keeping the deferred risk small and reversible — we can harden in a
  fast-follow once the client's committed].

Your call. Whichever you pick, I'll own it.
```

If you can't fill every cell, you haven't finished denominating — an option with a blank currency is not yet a real option.

---

## Pitfalls

**Pitfall 1: Silent optimization.**
The tell: you make the trade in your head and deliver one plan. Fix: externalize the trade as options the moment you notice yourself choosing a corner.

**Pitfall 2: Strawman options.**
The tell: three options, two of which no one would pick. Fix: every option must be one you'd genuinely build; otherwise it's a rigged vote.

**Pitfall 3: Recommending nothing (false neutrality).**
The tell: you present options and refuse to advise. Fix: you have information they lack; withholding your read is abdication, not neutrality. Recommend, with reasoning.

**Pitfall 4: Recommending but not committing.**
The tell: the operator picks the option you argued against and you slow-walk or relitigate it. Fix: advise-and-hand-over means you own whichever they choose, fully.

---

## Terms used

- **Trade triangle:** risk, cost, timeline as three corners of one system; you can't optimize all three.
- **Silent optimization:** choosing a corner on the operator's behalf without surfacing the trade.
- **Option:** a genuine, buildable alternative at a distinct triangle point, denominated in all three currencies.
- **Advise-and-hand-over:** recommend with reasoning, let the operator decide, own the outcome either way.

---

## Going deeper

**Practice:** Take a decision you recently made alone and reconstruct it as a three-option memo. Would the operator have picked what you picked? If not, you made a call that wasn't yours to make.

**Bridge to rung 6:** You now have the content — a clean trade, denominated, with a recommendation. The last rung is delivery: getting it across in a live room, bottom-line-first, in plain language, defending every number with no copilot beside you. The memo is only as good as your ability to carry it in the conversation where your judgment is actually assessed.
