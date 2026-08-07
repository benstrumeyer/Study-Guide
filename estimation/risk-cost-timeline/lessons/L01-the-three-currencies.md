# L01 — The Three Currencies: Why Risk, Cost, and Timeline Are the Only Things an Operator Can Act On

> **A decision is a choice among options, and options differ only in three ways: how likely they are to go wrong, what they cost, and when they land.** Those three — risk, cost, timeline — exhaust the decision space. Any technical fact you need an operator to act on must be converted into one of them, or it doesn't register.

**Tier:** Foundational  ·  **Lesson handle:** A translation table taking five technical concerns you actually raised this month and re-denominating each into a risk, cost, or timeline statement an operator could decide on.

---

## Intuition

A President of Growth tells you, plainly, "I can't judge engineering." He's not being modest and he's not fishing. He means it literally: he cannot look at your schema, your test suite, or your service boundaries and tell whether they're good. If you explain your architecture to him in architecture's own vocabulary, you are handing him a menu printed in a language he doesn't read.

But hand him the same fact denominated differently — "there's maybe a one-in-five chance this drops orders during the client demo, and hardening it costs three days" — and he can decide instantly. Nothing about the underlying reality changed. You converted it into a currency he holds.

Think about traveling somewhere with a currency you don't use daily. The price tag on a jacket is meaningless as a string of unfamiliar numbers; it becomes a decision the instant you convert it into money you understand. You don't need to become fluent in the local currency to shop — you need a clean exchange rate. Operators are shopping among your options. Risk, cost, and timeline are the exchange rate.

---

## What's actually happening

### Two vocabularies, one fact

Engineers narrate the world in the currency of *implementation*: coupling, tech debt, coverage, latency, idempotency, cache invalidation. These words describe mechanisms — how the machine is built and how it behaves. They are precise and necessary among engineers.

Operators narrate the world in the currency of *outcomes*: will it work, what does it cost, when is it done. These are the terms in which business decisions are actually made, because a business decision is a bet about outcomes.

Translation between the two is not simplification and it is not condescension. The fact is conserved. "This endpoint has no input validation" and "there's a real chance bad data corrupts the results table, and each corruption means a manual cleanup and a shaken client" are the *same fact* — one denominated in mechanism, one in risk. You are not dumbing anything down. You are changing the unit so the number means something to the person holding it.

### Why exactly three

It is worth seeing that the three currencies are not an arbitrary list — they're exhaustive. An operator's job is to choose among options. Strip away everything two options have in common and what remains — the only things that can distinguish one path from another — are: how likely each is to fail (risk), what each consumes (cost), and how long each takes (timeline). There is no fourth axis a decision can turn on. "Quality," "elegance," "correctness," "maintainability" all reduce to these: elegance that doesn't reduce risk, cost, or time is elegance the operator has no reason to buy.

This is liberating. It means you never have to wonder whether a technical point is worth raising with a non-technical decision-maker. You ask: which currency does this land in? If the honest answer is "none — it's just cleaner and I like it better," that's a fine thing to want, but it's not a business argument, and dressing it as one erodes trust.

### The three, briefly

**Risk** is likelihood × impact: the chance a thing goes wrong times how bad it is when it does. (Rung 2.)

**Cost** is resources consumed — and the resource that matters most on a small team is engineering time, not dollars. Every choice spends a fixed budget of engineer-hours. (Rung 3.)

**Timeline** is *when*: the honest range for when the thing lands, and what would move that date. (Rung 4.)

They are coupled — you generally cannot improve one without spending another — which is the whole subject of rung 5. For now, just hold that any of the three, cleanly stated, is something an operator can act on, and a mechanism-level statement is not.

### Lead with the currency, not the mechanism

The single highest-leverage habit is ordering. Engineers instinctively lead with the mechanism ("the problem is we're doing an N+1 query in the aggregation loop") and, if there's time, arrive at the consequence. Operators need the reverse. Lead with the consequence in its currency ("this will get slow and then fall over once we're past a few hundred concurrent users"), and offer the mechanism only if they want it ("the underlying cause is a query pattern I know how to fix").

The consequence-first order does two things. It puts the decidable part first, so a busy person can act without wading through detail. And it demonstrates — to exactly the person deciding whether to trust you with technical calls — that you understand what actually matters to the business, not just to the codebase.

---

## The workflow (copy this)

1. **Catch yourself before the mechanism.** When you're about to raise a technical point to a non-technical person, stop before the first noun. That noun is usually a mechanism.
2. **Ask: which currency?** Does this land as risk, cost, or timeline? Most points land primarily in one. If you can't name one, it may not be a business point.
3. **Lead with the currency statement.** One plain sentence naming the consequence in its currency.
4. **Offer the mechanism as optional depth.** "The cause is X, which I can go into if useful." Let them pull.
5. **If it lands in more than one currency, name them — briefly.** Some concerns are both a risk and a cost. Say so in two sentences, not ten.

---

## Produce the artifact

Take five technical concerns you actually raised (or wanted to raise) this month. Fill this in:

```
| Technical concern (mechanism)        | Primary currency | Operator-facing statement                                   |
|--------------------------------------|------------------|-------------------------------------------------------------|
| [e.g. no input validation on ingest] | Risk             | ["Real chance bad data corrupts results; each one is a..."] |
| [e.g. hand-rolled auth]              | Risk + Cost      | ["Chance of a breach, plus we maintain it forever, vs..."]  |
| [e.g. N+1 in the hot path]           | Timeline/Risk    | ["Fine now; falls over past ~500 users during a session."]  |
| [...]                                |                  |                                                             |
| [...]                                |                  |                                                             |
```

If any row's operator-facing statement still contains a word the operator couldn't define, it isn't translated yet. Rewrite until every statement is in plain outcome language.

---

## Pitfalls

**Pitfall 1: Leading with the mechanism.**
The tell: your first sentence to a non-technical person contains a noun like "coupling," "migration," or "the queue." Fix: front-load the consequence in its currency; make the mechanism the optional second layer they can ask for.

**Pitfall 2: Using jargon as a shield.**
The tell: you reach for technical vocabulary precisely when you're unsure or want to sound authoritative. Fix: if you can't say it in plain language, you may not understand it well enough to recommend on it — which is worth knowing.

**Pitfall 3: Dressing preference as a business argument.**
The tell: you frame "I'd find this cleaner" as risk or cost when it reduces neither. Fix: it's legitimate to want maintainable code; argue for it honestly (usually as future cost or future risk) rather than inventing a consequence.

**Pitfall 4: Over-denominating.**
The tell: you give all three currencies plus a mechanism for a decision that only needed one number. Fix: match the volume to the decision. A small reversible call needs one clean sentence.

---

## Terms used

- **Currency (of a decision):** one of risk, cost, timeline — the terms an operator can act on.
- **Denominate:** express a technical fact in one of the three currencies without changing the fact.
- **Operator:** a decision-maker who owns an outcome but not the implementation.
- **Jargon shield:** using technical vocabulary to sound authoritative or dodge a plain claim.

---

## Going deeper

**Practice:** For a week, before every message to a non-technical stakeholder, delete your first sentence and check whether the replacement leads with a currency. You'll be surprised how often the original led with a mechanism.

**Bridge to rung 2:** "Risk" is the currency engineers most often gesture at and least often state precisely. "This is fragile" feels like a risk statement but isn't — it has no likelihood and no impact. Rung 2 makes risk sayable.
