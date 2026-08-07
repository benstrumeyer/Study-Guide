# Risk Management: Debugging at Staff Level

> When risk management fails, it usually fails *silently* — the register looks fine, the meeting felt productive, and the thing that ends up hurting you was never on the list. This is the playbook for diagnosing when the *practice itself* is broken and correcting course before it costs you.

"Debugging" here is not chasing a stack trace. The bug is in the discipline: a risk that was found but never sized, sized but never owned, owned but never watched, or watched by an indicator that measures the wrong thing. These failures are quiet by nature — a dead register raises no exception — so the staff skill is knowing the *symptoms* of a practice going wrong and the *order* to check them in.

---

## How this layer fails

The characteristic failure modes of risk management, specific to this domain:

- **The dead register.** Written once at kickoff to look diligent, never reopened. The "last reviewed" dates are all the project's start date. It provides the *feeling* of control with none of the substance — the most common failure of all, and the most dangerous because it's disguised as best practice.
- **The blind category.** The team exhaustively war-games the risks it's comfortable with (usually technical) and is structurally blind to a whole class — vendor, scope, people/knowledge — that never gets swept. The risk that kills you almost always lives in the category you don't habitually watch.
- **Fiction sizing.** Unknown-unknowns get a confident low/medium/high on the grid because a blank cell felt uncomfortable. The number launders a guess into apparent knowledge, and the project proceeds as if a genuine uncertainty had been resolved when it was only *hidden*.
- **Theater mitigation.** Effort pours into defending against the dramatic-but-rare catastrophe (gold-plating against ghosts) while the boring-but-near-certain slip goes unmanaged. Over-mitigation is a real failure; it just hides as diligence.
- **Ownerless risk.** A risk assigned to "the team" is owned by no one. It sits in the register, technically tracked, and no single human is actually watching it.
- **Lagging-only awareness.** The only signals wired are lagging ones — you find out the deadline slipped *after* it slipped. There's no leading indicator, so every risk arrives as an incident with zero warning.
- **Accept-means-ignore.** A risk was "accepted," but there's no contingency plan and no indicator — which means it wasn't accepted, it was abandoned. When it fires, the team is as surprised as if they'd never looked.
- **The zombie project.** Every signal says pause or kill, but sunk cost keeps it alive. The register fills faster than it empties, spikes return bad news, and the plan doesn't change — the practice is producing truth the organization refuses to act on.

---

## The triage sequence — the first fifteen minutes

When you suspect the risk practice is broken (a nasty surprise landed, a stakeholder is blindsided, a project feels off but you can't say why), work in this order — and the order is not arbitrary.

1. **Check the register's pulse first: read the "last reviewed" column.** Before anything else, is this artifact alive? If the review dates are stale or all identical, you already know the practice stopped and every downstream question is moot until it restarts. This is first because a dead register makes all other analysis untrustworthy — you'd be reasoning off a fossil.
2. **Second, check for the blind category.** Lay the actual risks against the six categories. Are entire categories empty? An all-technical register on a project with three critical vendors isn't a good register — it's evidence of a systematic blind spot. This is second because a missing category is a hole that no amount of sizing or watching can fill; you have to *find* before you can manage.
3. **Third, check ownership and indicators on the top risks.** For the handful that matter most: does each have a *single named human* and a *leading* indicator? Ownerless or lagging-only risks are tracked in name only. This is third because a found, sized risk with no owner and no watch is functionally the same as an unfound one — it will still ambush you.

The logic of the order: you move from "is the instrument on?" to "is it pointed at the whole field?" to "is anyone actually reading it?" Each step is pointless if the one before it failed.

---

## Localizing the fault — cutting the search space

When a risk *surprised* you and you want to know where the practice broke, bisect along the risk lifecycle — find → size → decide → watch → communicate — and ask at each joint whether the risk made it through:

- **Was it ever *found*?** If it never appeared in any sweep, register, or pre-mortem, the fault is upstream in discovery — a blind category or a skipped pre-mortem. Everything downstream is irrelevant; fix the sweep.
- **Found but not *sized* — or sized as fiction?** If it was on the list but ranked far too low, ask whether it was a genuine unknown dressed up as a confident low. The fault is in sizing, and the fix is a spike you skipped.
- **Sized but no *decision*?** If it was ranked high and *still* nothing was done, the fault is in the response step — no owner picked a response, or "accept" was chosen without a contingency.
- **Decided but not *watched*?** If the response was "mitigate later" or "accept and monitor" but no leading indicator existed, the fault is in the watch — it fired with no warning because nothing was looking.
- **Watched but not *communicated*?** If the indicator tripped and the owner knew, but the stakeholder found out at the deadline, the fault is the last mile — the risk was managed technically and hidden socially.

Cutting the lifecycle in half this way tells you *which discipline* to repair, so you don't "improve risk management" in general (useless) but fix the specific broken joint. The bisection is powerful because most surprises die at exactly one joint — and it's rarely the one people assume.

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

- **The slow-boil register death.** No single day kills it; it decays one skipped review at a time until it's a fossil nobody trusts. *Corner it* by making the review a scheduled ritual with a named owner and a hard rule for retiring risks — the cadence is the load-bearing thing, not the document. A register with an owner and a recurring 20 minutes survives; one without dies every time.
- **The invisible dependency.** A quiet, deeply-embedded vendor or library that nobody thinks about *because* it always works — until it changes pricing, degrades, or vanishes and becomes a five-alarm crisis. *Corner it* by treating the dependency graph as part of the risk surface: periodically trace it asking "what would become a crisis if it disappeared tomorrow?" and keep a rough exit plan for the critical, least-substitutable ones. The danger is proportional to how *unnoticed* it is.
- **The heroic single point of knowledge.** The one person who understands payments feels like an asset, so the bus-factor-of-one never gets logged as a risk — it's wearing the disguise of a strength. *Corner it* by naming concentration explicitly and mapping it, then spreading load through pairing, docs, and review *before* the vacation or resignation, without insulting the expert.
- **The sunk-cost zombie.** The project everyone knows is failing but no one will stop, because of what's already been spent. *Corner it* by evaluating on *future* expected value and treating the past as gone regardless — and, crucially, by having *pre-committed* the stopping criteria while everyone was calm, so the kill decision isn't invented in the emotional moment.
- **The false-precision trap.** A guess written as "likelihood: low" on the grid, which then propagates through every downstream decision as if it were known. *Corner it* by keeping bands coarse *on purpose* and flagging any cell that's really a shrug as a spike candidate rather than a fact.

---

## False trails — symptoms that point at the wrong cause

These reliably send people chasing the wrong fix:

- **"The register is huge, so we're on top of risk."** Size is not health. A bloated register where every conceivable hazard is logged is *worse* than a short one, because it's unreadable and people stop opening it in self-defense. The real signal is currency and ranking, not length.
- **"That risk feels terrifying, so it must be our top priority."** Vividness is not probability. The dramatic total-failure scenario that will almost certainly never fire pulls attention away from the mundane near-certainty that actually deserves it. Feeling scary is a false trail; the grid is the corrective.
- **"Nothing's gone wrong, so our risk management is working."** A quiet stretch is indistinguishable from a dead practice that hasn't been tested yet. Absence of incidents proves nothing about whether you'd *see the next one coming*. Check the leading indicators, not the incident count.
- **"We accepted that risk, so it's handled."** Acceptance without a contingency and an indicator is abandonment wearing a respectable word. The false trail is the checkbox; the truth is whether there's a plan for when it fires.
- **"The technical risks are all covered, so we're safe."** The most thorough technical war-gaming in the world says nothing about the scope that tripled or the vendor going bankrupt. Depth in one category masquerades as breadth.

---

## When to stop debugging — mitigate first, root-cause later

Sometimes the honest move is to stop diagnosing the *practice* and stabilize the *situation*. If a risk is actively firing — the indicator has tripped, orders are dropping, the outage is spreading — you are no longer managing a risk; you have a **problem**, and the reflex must switch from deliberation to fighting the fire. Roll back to the pre-decided threshold action, execute the contingency, mitigate first. Untangling *why the practice let this through* is important, but it is a retrospective, not a live task, and doing it mid-incident steals attention the fire needs.

The staff judgment is telling the two apart in real time: is this an uncertain future you're still managing, or a present problem you must now fight? Deliberating over a firing risk is negligence; scrambling the team over one that's merely been *watched* is panic. The tell is the indicator, not the adrenaline.

And when you *do* stabilize first, **preserve the evidence while you do it** — the same discipline as any incident. Snapshot the register state, the indicator readings, and the timeline *as they were when it fired*, before the scramble overwrites them. The most valuable output of a risk that got through is a corrected practice: which joint of find→size→decide→watch→communicate failed, and what you'll change so the next one doesn't slip the same way. That learning is only available if you didn't trample the scene while putting out the fire.

Finally, the rarest stop of all: knowing when to stop the *project*, not just the debugging. When the accumulated signals — indicators all blinking, spikes returning bad news, the register filling faster than it empties, the bus factor stuck at one in three critical places — say the future expected value no longer justifies the cost, the master move is to recommend pausing or killing. That's not defeatism; it's the same rigor you'd use to argue for continuing, pointed the other way, and it's often the single most valuable judgment a senior engineer offers.

---

## See also

- [Tools](./tools.md) — the instruments this playbook diagnoses
- [Concepts ladder](./concepts.md) — the ten-rung route up
- [L05: the risk register](./lessons/L05-risk-register.md) · [L06: leading indicators](./lessons/L06-leading-indicators.md) · [L10: communicating and stopping](./lessons/L10-communicating-and-stopping.md)
- Sibling guides: [incident-response](../incident-response/_index.md) · [resilience & failure handling](../resilience-failure-handling/_index.md) · [decision-making](../decision-making/_index.md)
