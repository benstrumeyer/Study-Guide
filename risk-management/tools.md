# Risk Management: Tools

> The staff engineer's instrument panel for seeing risk early, sizing it honestly, and watching it wake up — the concrete artifacts and techniques that turn the [concepts ladder](./concepts.md) from good intentions into a living practice.

The tools of risk management are not CLIs; they are artifacts and rituals. But treat them exactly the way you'd treat a debugger or a profiler: something you set up *before* the trouble, reach for by reflex, and know the blind spots of. A junior fills these instruments in once to look diligent. A staff engineer keeps them *worked* — current enough to trust, short enough to read — because the whole discipline lives or dies on upkeep, not on the initial burst of clarity.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Category sweep** | "What could go wrong that we haven't even *noticed*?" | At kickoff and whenever scope shifts — before you can size anything |
| **Risk matrix / heat map** | "Of everything we found, what deserves attention *first*?" | Right after a sweep, to turn a raw list into a ranked one |
| **Risk register (RAID log)** | "What's the current, owned, living picture of our risk?" | Continuously — the spine that every other tool feeds |
| **Four-responses decision** | "What are we actually going to *do* about this one?" | Once a risk is sized and worth acting on |
| **Leading-indicator watch** | "Is this risk starting to *move* toward firing?" | For every risk you chose to accept or merely mitigate |
| **Time-boxed spike** | "We can't even size this — what's the *truth*?" | On unknown-unknowns that could invalidate the plan |
| **SPOF / bus-factor map** | "What single failure — in the system or the team — is fatal?" | Periodically, and before any launch or reorg |
| **Dependency / supply-chain map** | "What risk flows in from what we don't control?" | When choosing vendors, and on a standing review cadence |
| **Pre-mortem** | "Assume we failed — *why*?" | Before committing to a plan, to surface risks instinct hides |
| **Risk communication one-pager** | "What does this stakeholder need to decide?" | Whenever a real risk crosses the threshold of "they must know" |

---

## Core tools, deeply

### The risk register (RAID log)

**What it is.** A small, disciplined table — one row per risk — carrying ID, a cause-and-effect description, category, likelihood, impact, derived priority, chosen response, a single named owner, status, and the date last reviewed. RAID is the same instrument scaled up: Risks, Assumptions, Issues, Dependencies in one place, so that an assumption that curdles into a risk, or a risk that fires into an issue, moves cell to cell instead of getting lost.

**How a staff engineer actually uses it.** Not as a document produced to satisfy a process, but as the agenda for a short recurring walk. The tutorial version is "make a spreadsheet." The real version is a *cadence*: every week or two, someone owns walking the top handful and asking of each — still true? still ranked right? still being handled? Risks get **retired** when they're past (the launch went fine; strike it), **re-rated** as you learn (the spike came back reassuring; drop the likelihood), and **added** as the project reveals dangers that weren't visible at kickoff. The "last reviewed" column is the one you actually read first, because it's the tell that the register has quietly died.

**Power move.** Write every description as a strict cause-and-effect sentence: *"because* X, *there's a chance* Y, *which would* Z." Vague entries ("scalability concerns") can't be sized, owned, or watched. Forcing the causal shape makes the leading indicator and the response almost fall out of the sentence.

**Blind spot.** The register only contains risks *someone thought to write down*. It is silent about the entire category your team doesn't habitually watch. It measures your diligence, not reality — a beautiful register can sit next to an unexamined SPOF that kills you. Pair it with sweeps and pre-mortems that deliberately look where the register isn't.

### The risk matrix (heat map)

**What it is.** A grid — likelihood on one axis, impact on the other — where each risk lands in a cell, and the top-right corner (likely *and* severe) is where attention goes first. A corrective lens for the fact that human risk intuition is systematically miscalibrated.

**How a staff engineer actually uses it.** As a debiasing device, not a precision instrument. Coarse bands — low / medium / high — are the point; pretending to two-decimal probabilities is a trap that launders a guess into a number. The real value is the *conversation the grid forces*: it drags the dramatic-but-rare catastrophe down out of the top-right where dread had put it, and it pulls the boring-but-near-certain integration slip *up* where it belongs. Staff engineers use it to defend a ranking out loud — "yes this one is scarier to imagine, but that one is nearly certain and still expensive."

**Power move.** After ranking, run the two-question audit from the ladder: name one risk that *feels* scarier than its cell, and one that's *more dangerous than it feels*. Those two are where your team's intuition is lying to it, and they're worth more than the whole rest of the grid.

**Blind spot.** The grid cannot place a risk you don't understand well enough to size — the unknown-unknowns. Any number you write for those is fiction. When a cell is really a shrug, that's a signal to spike, not to guess.

### The time-boxed spike

**What it is.** A bounded investigation whose *product is knowledge, not shipped features* — a throwaway prototype, a real load test, reading the vendor's documented limits instead of assuming them — spent to replace a guess with a fact before you've bet the project on the guess.

**How a staff engineer actually uses it.** Two disciplines, both sacred. First, the spike is framed as a **crisp question with a definition of done that's an answer**: "Can this queue sustain 10k writes/sec at our payload size — yes or no, with evidence?" If the output is "we built part of the feature," it wasn't a spike. Second, the **time box holds**; a spike that stretches into the real implementation has become the expensive build under a misleading name, usually on throwaway code. The staff-level layer is *sequencing*: spend spikes on the highest-uncertainty, highest-impact unknowns *first*, so that project-killing news arrives while the project is young and pivotable.

**Power move.** Write the definition of done as the answer *before* you start, and name the decision it unblocks. "This spike exists to decide whether we commit to Kafka or fall back to the managed queue by Friday." A spike with no downstream decision is procrastination with a Jira ticket.

**Blind spot.** A spike tells you the truth *at spike time*. It cannot promise the answer stays true at production scale, under real data, six months later. It buys down a specific uncertainty; treat its result as a dated fact, not a permanent guarantee.

### The leading-indicator watch

**What it is.** For each significant risk, an observable signal that the bad thing is *starting to move* before it fully arrives — error rates creeping, dependency latency degrading, a burndown flattening, the one expert taking more time off — paired with a pre-decided threshold and action.

**How a staff engineer actually uses it.** By asking of every live risk, "what would I *see* before this fires?" and then making that thing observable — a cheap alert where a metric exists, a recurring human glance where it doesn't. The other half is **pre-deciding the response**: "if error rate crosses X for ten minutes, we roll back." The whole value is moving the hard decision into the cool light of planning, so it isn't improvised in the heat of the moment when judgment is worst. This is what sorts risks into a *watch-it* tier (indicators defined, monitoring) and an *act-now* tier (indicators tripped, response fires) — by evidence, not by anxiety.

**Power move.** Instrument the *leading* signal, not the lagging one everyone already alerts on. A pager that fires when the outage happens is a smoke detector in a house that's already burning; the staff move is the alert on the *slow rise* that precedes it by hours.

**Blind spot.** Indicators watch risks you *anticipated*. A genuine surprise arrives with no watch on it. And a threshold set too tight trains alert fatigue; set too loose, it fires after it's too late to matter. The watch is only as good as the causal model behind the "what would I see" question.

### The pre-mortem

**What it is.** A structured exercise run *before* committing: the team imagines it's the future and the project has failed, then works backward to explain *why*. It surfaces risks that the optimism of kickoff and the politeness of a group reliably suppress.

**How a staff engineer actually uses it.** As the antidote to the category blind spot. A brilliant team war-games technical failure exhaustively and then gets blindsided by the vendor going bankrupt or the scope quietly tripling. The pre-mortem's framing — "we already failed, now explain it" — gives people social permission to voice the dependency, people, and scope risks they'd otherwise swallow. Staff engineers harvest the output straight into the register as cause-and-effect rows.

**Power move.** Have everyone write their failure story *silently and independently first*, then read them out. This kills the anchoring where the first loud voice sets the frame and the rare, fatal risk never gets said.

**Blind spot.** A pre-mortem generates *candidate* risks; it doesn't size or rank them. Run it and stop there and you've got a longer worry list, not a plan. It feeds the matrix and register — it doesn't replace them.

---

## Choosing under pressure

**"We're kicking off and the risk picture is blank."** Sweep first, then pre-mortem, then size. Reach for the **category sweep** to force breadth across technical / dependency / schedule / scope / people / external, run a **pre-mortem** to shake loose what the sweep's checklist misses, and only *then* open the **matrix** to rank. Don't start a register with three risks off the top of your head — that just formalizes your blind spot.

**"There's one thing we genuinely can't size."** Don't argue about its likelihood in a meeting. That's a **spike**, not a debate. Write the crisp question, box the time, name the decision, and go get the fact. Guessing at an unknown-unknown on the grid is the most common way a killable project stays alive three months too long.

**"A risk just started moving."** Go to the **leading-indicator watch** and the pre-decided threshold, not your gut. Is the indicator actually tripped, or does it just *feel* scary? If tripped, the response was already chosen in calm — fire it. If not, it stays in the watch-it tier and you resist the urge to scramble the team over a risk that hasn't woken up.

**"A stakeholder needs to hear about this."** Reach for the **risk communication one-pager** — impact and the decision they own for an executive, the technical trigger for an engineer — and lead with options-and-tradeoffs, never bare alarm. A risk raised late is a betrayal; a risk raised with no path forward is just anxiety transferred.

---

## Setup that pays rent

The staff move is that the incident is not the time to add logging — and the risk equivalent is that the crisis is not the time to start the register. Instrument these *before* you need them:

- **Stand up the register at kickoff, and schedule its walk in the same breath.** An unowned, uncadenced register is theater. Put a recurring 20-minute review on the calendar with a named owner *before* there's anything urgent to review, so the ritual already exists when a real risk needs it.
- **Wire leading indicators while the system is calm.** Add the alert on the slow-rising signal, the weekly schedule-trend glance, the note to watch the vendor's release cadence — *now*, when you can think clearly about thresholds. Defining "if X then roll back" mid-incident guarantees you pick the wrong X.
- **Draw the dependency and SPOF maps before a launch or reorg, not after an outage.** Trace the graph asking "what single failure here is fatal?" and "where is the bus factor one?" while nobody's paging you. Keep a rough **exit plan** on file for your most critical, least-substitutable vendors — cheap insurance against the day one changes pricing or disappears.
- **Pre-write the risk communication template.** Have the one-pager shape ready — biggest risk, impact, options-with-tradeoffs, the decision owned — so that raising a risk *early and plainly* is low-friction. Friction is why risks get raised late, and late is the betrayal.
- **Agree the stopping criteria up front.** Decide, while everyone is calm and unattached, what combination of signals — indicators all blinking, spikes returning bad news, register filling faster than it empties, bus factor stuck at one — would make you recommend pausing or killing. Pre-committing to a kill line is the only real defense against the sunk-cost pull that arrives later.

---

## See also

- [Debugging at Staff Level](./debug.md) — diagnosing when the risk practice itself is going wrong
- [Concepts ladder](./concepts.md) — the ten-rung route these tools serve
- [Dictionary](./dictionary.md) — every term, defined
- Sibling guides: [incident-response](../incident-response/_index.md) · [resilience & failure handling](../resilience-failure-handling/_index.md) · [decision-making](../decision-making/_index.md)
