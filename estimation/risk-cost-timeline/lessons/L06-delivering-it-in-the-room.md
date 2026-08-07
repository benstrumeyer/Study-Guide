# L06 — Delivering It in the Room: BLUF, Plain Language, and Defending Every Number With the AI Turned Off

> **The translation is worthless if it doesn't survive a live conversation.** Lead with the bottom line, speak in plain sentences, leave behind a one-page memo — and be able to defend every number with no copilot in the room. The person who can't judge your code can absolutely judge whether you talk like someone they'd put in front of the business, and that judgment happens live.

**Tier:** Advanced  ·  **Lesson handle:** A spoken opening (three to four sentences, bottom-line-first) plus a one-page written memo for a real decision — rehearsed until you can deliver the opening and field "why that number?" on each figure without notes.

---

## Intuition

Everything in the previous five rungs is preparation for a room. It might be a walkthrough call at the end of a trial, a planning meeting, a Slack thread with a founder. The content can be perfect and still die on delivery: buried under preamble, wrapped in jargon, or collapsing the moment someone asks "wait, why three days?"

And notice who's in that room. A President of Growth who has told you outright he can't judge engineering is not going to assess your schema. He's going to assess whether you sound like someone he can hand a technical decision to and put in front of a client or an investor. That assessment is made almost entirely on *how you talk about the work* — which means the delivery is not the packaging around the judgment. For this listener, the delivery substantially *is* the signal.

---

## What's actually happening

### Bottom line up front

Engineers narrate chronologically: here's the context, here's what I explored, here's what I found, and therefore — finally — here's what I think. Operators need the reverse. Lead with the recommendation and the trade; supply the support only if they want it. "I'd go with the thin build now and harden later — it protects your demo date and the risk we defer is small and reversible. Happy to walk through the alternatives." That's the whole decision in two sentences; everything else is available on demand.

BLUF is not oversimplification — the depth is still there, you've just inverted the order so the decidable part comes first. A busy decision-maker can act on sentence one and pull on the rest only as needed.

### Plain language, and no jargon shield

Every term the listener can't define is a small tax on their attention and a small dent in their ability to decide. Strip the vocabulary down; where a technical term is genuinely necessary, define it in the same breath ("idempotent — meaning if the request runs twice it doesn't double-charge"). Watch especially for jargon used defensively — the reach for an impressive word right at the moment you're least sure. That move fools other engineers occasionally and operators never; they just register that you got harder to follow exactly when it mattered.

### Defending every number — with the copilot turned off

Here is the part worth sitting with. Modern tooling can raise your *build* ceiling dramatically — you can ship more, cleaner, and better-tested than your raw level alone would produce, and you should absolutely use that. But the room where your level actually gets assessed is not the build. It's the conversation, live, where someone asks "why that number?" and there is no copilot to consult. The tool compresses the gap between mid and senior on *output*; it does almost nothing for the gap on *judgment*, and the walkthrough is pure judgment.

So the standard to rehearse to is: for every figure in your memo, you know the reasoning cold. Why three days and not one? Why do you rate that risk "possible" and not "likely"? What's the trigger? What breaks first at scale? If you can answer those in plain language on the spot, you demonstrate the judgment tier that no tool hands you. And when you genuinely don't know, the strong move is not fabrication — it's "I don't know yet; here's exactly how I'd find out and roughly what it'd cost to find out." That answer reads as more senior than a confident guess, because it shows you know the boundary of your own knowledge, which is itself a judgment skill.

### Leave a durable artifact

Spoken decisions evaporate and get misremembered. After the conversation, leave the one-page memo from rung 5 — the options table, the recommendation, the reasoning. It does three things: it lets people who weren't in the room decide, it protects everyone from divergent memories of what was agreed, and it models the communication standard the whole function will run on once you're leading it. A head of engineering is, among other things, the person who sets how engineering talks to the business — and you set that by example, starting now.

### Read the room's currency

Different operators hold different currencies most tightly. A President of Growth is weighing revenue risk and time-to-market far more than architectural elegance; a CFO-type weighs cost and downside risk; a founder chasing a demo weighs timeline above almost everything. Lead with the corner *they* hold. Same memo, same trade — but the sentence you open with should name the currency that decision-maker feels most.

---

## The workflow (copy this)

1. **Open with the bottom line.** Recommendation + the trade, in one or two sentences, in the currency this operator holds most tightly.
2. **Offer the support, don't force it.** "Happy to walk through the alternatives / the reasoning." Let them pull the depth.
3. **Speak plain; define any necessary term in the same breath.**
4. **Field "why that number?" on every figure — from your own head.** Rehearse until you don't need notes or a copilot.
5. **Say "I don't know yet, here's how I'd find out" when true.** It beats a confident fabrication every time.
6. **Leave the one-page memo behind.** Durable, decidable by absentees, and a model for the team.

---

## Produce the artifact

Two things — a spoken open and a written leave-behind.

```
SPOKEN OPEN (3-4 sentences, rehearsed):
  "My recommendation is [option], because [the corner they hold] — [one clause of trade].
   The main thing we'd be accepting is [named residual risk], which is [small/reversible].
   I can walk through the other two options and the reasoning if useful."

DEFENSE PREP (fill before the room; do not read from it in the room):
  - Figure: [3 days for X] — reasoning: [why]
  - Figure: [risk rated 'possible'] — reasoning: [trigger + base rate]
  - Figure: [falls over ~500 users] — reasoning: [where the bottleneck is]
  - Known unknown: [the thing I'd need a spike for] — how I'd find out: [ ]

LEAVE-BEHIND: the rung-5 one-page decision memo.
```

Rehearse the spoken open aloud. If it takes more than about twenty seconds or contains an undefined term, cut it down.

---

## Pitfalls

**Pitfall 1: Burying the lede.**
The tell: you build up chronologically and the recommendation arrives last. Fix: invert — recommendation and trade first, support on demand.

**Pitfall 2: The jargon shield.**
The tell: your vocabulary gets denser exactly where you're least certain. Fix: plain language throughout; define any necessary term in the same breath; treat the urge to reach for an impressive word as a signal to slow down.

**Pitfall 3: Fabricated confidence.**
The tell: asked "why that number?", you produce a confident answer you can't actually back. Fix: "I don't know yet, here's how I'd find out" — it reads as more senior, not less.

**Pitfall 4: Leaning on the copilot for judgment.**
The tell: you can produce the artifact with tooling but stumble the moment you're asked to defend it live and unaided. Fix: rehearse the defense with everything closed; the walkthrough is the one room the tool can't sit in for you.

**Pitfall 5: No leave-behind.**
The tell: a great conversation with nothing written down; a week later no one agrees on what was decided. Fix: always leave the one-page memo.

---

## Terms used

- **BLUF (bottom line up front):** lead with the recommendation and the trade, support afterward.
- **Jargon shield:** dense vocabulary used to sound authoritative or dodge a plain claim.
- **Leave-behind:** the durable one-page memo left after a spoken decision.
- **Known unknown:** a gap you can name and have a plan to close — honestly stating one out-seniors a fabricated answer.

---

## Going deeper

**Practice:** Record yourself delivering the spoken open and answering three "why that number?" questions with everything closed. Watch it back. Every place you reached for jargon or couldn't back a figure is a place the room would have marked you down.

**Close the loop:** This is the last rung. Re-read [L01](./L01-the-three-currencies.md): the whole ladder is one move — take a technical fact, denominate it in risk, cost, or timeline, and deliver it so the person who can't judge engineering can still make the call. Do that consistently and you stop being someone whose level has to be *assumed* and become someone whose judgment is visible in every conversation.
