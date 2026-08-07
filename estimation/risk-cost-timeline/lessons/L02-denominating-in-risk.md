# L02 — Denominating in Risk: Turn "This Is Fragile" Into Likelihood × Impact

> **"Fragile," "hacky," and "tech debt" are aesthetic complaints, not risk statements.** A risk an operator can price has three parts: a named trigger, a banded likelihood, and a sized blast radius — plus a recommendation, because a risk raised without one just transfers dread.

**Tier:** Intermediate  ·  **Lesson handle:** A lightweight risk register for one real decision: three to five risks, each with trigger / likelihood / impact / mitigation / residual risk / recommendation.

---

## Intuition

A good home inspector never says "the wiring is ugly." Ugly isn't actionable and isn't their job. They say: "this panel is the kind that's been linked to fires; it's not on fire now, but under heavy load it could overheat, and if it does the damage is to the whole house — here's what replacing it costs." That sentence has a trigger (heavy load), a likelihood (elevated, not certain), a blast radius (the whole house), and a recommendation (replace, at a stated cost). The buyer can now decide.

Engineers feel fragility the way an inspector sees a bad panel — viscerally, immediately. The failure is stopping at the feeling. "This is fragile" communicates your discomfort, not the risk. The operator hears an aesthetic objection and, reasonably, discounts it. You have to do the conversion the inspector does: from felt fragility to a priced risk.

---

## What's actually happening

### Risk = likelihood × impact, both made concrete

Every technical worry worth raising is a risk, and every risk decomposes into two questions: how likely, and how bad. Neither has to be a precise number — qualitative bands are fine and often more honest — but both have to be *named*.

**Likelihood** can be banded: unlikely / possible / likely, or rare / occasional / frequent. What matters is that you commit to a band and can say why. "Possible — it needs the third-party API to change its response shape, which they've done twice in a year" is a real likelihood claim. "It might break" is not.

**Impact** is the blast radius: what breaks, who's affected, and how recoverable it is. "A user sees a stale number for a few seconds" and "the results table silently corrupts and we can't tell which client's data is wrong" are wildly different impacts, and the operator can only weigh the risk once you've sized this.

### Name the trigger

The trigger is the specific condition under which the risk fires. It is the part engineers most often omit and the part operators most need, because the trigger tells them whether the risk is even reachable in their world. "Falls over past ~500 concurrent users" is only alarming if sessions actually get that big — the trigger lets the operator judge that. A risk with no trigger is free-floating dread; a risk with a trigger is a condition the operator can reason about, plan around, or knowingly accept.

### Don't cry wolf — calibrate the alarm

There is a direct parallel to the estimation ladder's warning against summing every task's worst case: inflate every risk to catastrophic and you train people to ignore all of them. If every concern you raise is framed as a five-alarm fire, the operator learns to discount your framing — and then, when you're sitting on a genuinely severe risk, your alarm no longer works.

Calibration is a professional asset. Reserve severe language for severe risks. Let minor risks be visibly minor. The engineer whose "this one actually worries me" still moves the room is the engineer who spent the small risks cheaply.

### Reversible vs. irreversible risk

Not all risk deserves equal caution. A useful axis the operator understands instantly: is this a one-way door or a two-way door? A reversible decision — one you can cheaply undo — can be made fast and revised if it turns out wrong; the cost of being wrong is small. An irreversible decision — a data model everything will depend on, a public API other teams will build against, a vendor lock-in — carries risk that's expensive to unwind, and deserves both more caution and more explicit framing. Telling an operator "this one's a two-way door, so I'd just try it" versus "this one's hard to reverse, so it's worth an hour of thought now" is itself risk denomination, and it's exactly the judgment a first engineer is hired for.

### Always attach a recommendation and the residual

A risk handed over bare — "just so you know, this could break" — is not help; it's a transfer of anxiety and a quiet transfer of blame. The operator can't do anything with it except worry. Attach two things:

- **A recommendation:** what you'd do about it (mitigate now / accept and monitor / accept outright), and why.
- **The residual risk:** what remains *after* your proposed mitigation. Operators need this to judge whether the mitigation earns its cost. "Adding validation drops this from likely-and-severe to rare-and-minor, for about a day of work" is a decidable proposition; "we should add validation" is not.

---

## The workflow (copy this)

1. **Start from the felt fragility.** Notice the thing that makes you uneasy. That instinct is good data — it's just not yet a statement.
2. **Name the trigger.** Under exactly what condition does it fire? If you can't name one, probe until you can, or downgrade the concern.
3. **Band the likelihood.** Unlikely / possible / likely, with a one-clause reason.
4. **Size the blast radius.** What breaks, who's hit, how recoverable.
5. **Classify the door.** Reversible or not? This sets how much caution the risk deserves.
6. **Propose mitigation and state the residual.** What you'd do, and what risk remains after.
7. **Recommend.** Mitigate / accept-and-monitor / accept. Make the call; the operator can overrule it, but you owe them a starting position.

---

## Produce the artifact

A risk register for one real decision:

```
Decision: [what's being decided]

| Risk            | Trigger              | Likelihood | Impact (blast radius)        | Door       | Mitigation        | Residual        | Recommendation      |
|-----------------|----------------------|------------|------------------------------|------------|-------------------|-----------------|---------------------|
| [Data corrupts] | [Malformed ingest]   | Possible   | [Wrong results, manual fix]  | Reversible | [Boundary valid.] | Rare/minor      | Mitigate now (~1d)  |
| [Breach]        | [Any auth bug]       | Unlikely   | [Client data exposed; legal] | One-way    | [Use vendor auth] | Low             | Mitigate now        |
| [Slow at scale] | [>500 concurrent]    | Likely     | [Session degrades, laggy]    | Reversible | [Fix query later] | Deferred        | Accept + monitor    |
```

If every row says "severe" and "likely," you haven't calibrated — go back and be honest about which risks are actually small.

---

## Pitfalls

**Pitfall 1: Unquantified dread.**
The tell: "this is fragile / hacky / scary" with no trigger, likelihood, or impact. Fix: run the felt fragility through the five questions until it's a statement.

**Pitfall 2: Catastrophizing everything.**
The tell: every risk is severe and likely. Fix: calibrate; spend small risks cheaply so your big alarm still works.

**Pitfall 3: Hiding risk to look competent.**
The tell: you soft-pedal a real risk because naming it feels like admitting a flaw. Fix: naming risk early is what competence looks like to an operator; the flaw only becomes yours if it surfaces unannounced.

**Pitfall 4: Risk without a recommendation.**
The tell: you flag and stop. Fix: always attach what you'd do and what residual remains — otherwise you've transferred dread, not information.

---

## Terms used

- **Risk:** likelihood × impact.
- **Trigger:** the specific condition under which a risk fires.
- **Blast radius:** what breaks and who's affected when it does.
- **Residual risk:** what remains after the proposed mitigation.
- **Reversible / irreversible (two-way / one-way door):** whether the decision can be cheaply undone.

---

## Going deeper

**Practice:** Take the last risk you raised as "this is fragile." Rebuild it as trigger / likelihood / impact / door / mitigation / residual / recommendation. Notice how much more the operator can do with the second version.

**Bridge to rung 3:** Mitigation costs something, and "about a day of work" is a cost claim you just made in passing. Rung 3 makes cost — especially the invisible kinds — as sayable as risk.
