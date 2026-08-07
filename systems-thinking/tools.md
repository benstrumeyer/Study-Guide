# Systems Thinking: Tools

> The staff engineer's instrument panel for seeing structure — the diagrams, graphs, and thinking-moves you reach for when a change keeps backfiring and nobody can say why.

Systems thinking has no CLI. Its instruments are ways of drawing and interrogating a system so that your mental model becomes visible, contestable, and wrong in *known* ways instead of hidden ways. That is the whole game: the tools here do not compute answers, they *externalize* the model in your head so a skeptical colleague can point at an arrow and say "that's wrong." Everything below assumes you already have the vocabulary from [the concepts ladder](./concepts.md) — stocks, flows, reinforcing and balancing loops, delays, leverage. If those words feel loose, start there. This page is about *which instrument you pick up when*, and how a staff-level practitioner actually uses it under pressure — not the tutorial version.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Stock-and-flow map** | *What is actually accumulating, and what fills or drains it?* | Someone is treating a level like a rate, or a plan assumes a stock will drop the instant you touch a faucet. |
| **Causal-loop diagram (CLD)** | *Why do the flows change in response to the stocks — which loops drive this?* | The behavior repeats, resists fixes, or runs away, and you need to see the feedback that produces it. |
| **Behavior-over-time graph (BOTG)** | *Is this a one-off event, or the latest point on a curve — and what shape?* | A dramatic event just happened and the room wants to react to *it* instead of the pattern behind it. |
| **The iceberg** | *Which altitude am I working at — event, pattern, structure, or mental model?* | Discussion is stuck in firefighting and you want to move the conversation down to where leverage lives. |
| **Boundary sketch** | *What did I decide to count as inside the system vs. an external given?* | Before any mapping — and again whenever the map "can't explain" the behavior. |
| **Leverage-point ranking** | *Where would a small shift produce a large change — and where am I wasting force?* | You have a map and a list of candidate interventions and must choose which to actually try. |
| **Second-order pre-mortem ("and then what?")** | *How will the system respond to my change, two or three ripples out?* | Anytime you're about to add a metric, incentive, rule, or "obvious" fix. |
| **Delay accounting** | *When will this effect actually show up, and what will people do while they wait?* | Before you judge whether an intervention "worked," and before you act a second time. |

The instruments are ordered roughly by how zoomed-in they are: stock-and-flow maps and CLDs describe structure; BOTGs and the iceberg diagnose *which* structure from observed behavior; boundary sketches, leverage ranking, pre-mortems, and delay accounting are the decision instruments you use to intervene. Most real work loops through several of them.

## Core tools, deeply

### Stock-and-flow map

**What it is.** A picture of the accumulations in a system (drawn as boxes) and the rates that fill or drain them (drawn as pipes with valves), with clouds at the edges for sources and sinks you've chosen not to model. It is the bathtub from [L02](./lessons/L02-stocks-and-flows.md) made explicit and multi-tub.

**How a staff engineer actually uses it.** Not to model everything — to settle *one specific confusion*: someone in the room is quietly conflating a stock with a flow, and it's poisoning the plan. "We'll clear the 500-ticket backlog by hiring two people" treats a stock (500 tickets) as if it responds directly to a flow change (resolution rate), ignoring that the arrival faucet is still running. The staff move is to draw the tub in ninety seconds on a whiteboard, label the *level* separately from each *rate*, and ask the one question that reframes the whole conversation: "which flow is bigger right now, and by how much?" You are not building a simulation; you are forcing the distinction between the water and the faucet so the plan stops predicting the wrong direction.

**Power move.** Label every flow with its *current rate*, not just its name. The instant you write "arrivals: ~50/day, resolutions: ~40/day" next to the pipes, the argument about whether the backlog will shrink evaporates — it's rising by ten a day and no amount of urgency changes that arithmetic. Rates on the pipes turn a vibes debate into a subtraction.

**Blind spot.** A stock-and-flow map shows you *what* moves but is silent on *why the rates change*. It cannot tell you that faster resolution will pull in suppressed demand and raise arrivals — that's a feedback loop, and for that you need a CLD. A stock-and-flow map read alone will let you believe a faucet is independent of the drain when a loop secretly ties them together.

### Causal-loop diagram (CLD)

**What it is.** A directed graph of variables connected by labeled arrows, where each arrow says whether the two move *together* (same direction) or *opposite*, and where closed loops are tagged as reinforcing (self-amplifying) or balancing (goal-seeking). This is the core instrument of [L09](./lessons/L09-map-the-system-find-leverage.md) and the thing people mean when they say "map the system."

**How a staff engineer actually uses it.** The naive use is to draw the "true" diagram of the system. The staff use is to draw the diagram *fast and wrong on purpose* to surface the loop everyone forgot. You sketch what you believe, then hunt specifically for the closing arrow — the one that turns a tidy left-to-right cause chain into a circle. The value is almost never the finished picture; it's the moment someone says "wait, doesn't faster shipping *also* raise the bug rate, which slows shipping?" and a hidden balancing loop appears. A CLD is a machine for making your mental model contestable. If nobody can attack it, you drew it too vaguely to be useful.

**Power move.** Walk each loop out loud as a story and check its sign by counting. A loop is reinforcing if it has an even number of "opposite" arrows (including zero), balancing if odd. Staff engineers verify loop polarity by narration — "more users → more content → more users, that closes same-direction, it's reinforcing" — because a mislabeled loop inverts every prediction you'll make from the map. The narration also catches arrows that don't actually exist.

**Blind spot.** A CLD shows structure but is nearly mute about *timing and magnitude*. It tells you a balancing loop exists; it does not tell you the loop takes six weeks to bite, which is the difference between a stable system and one that oscillates wildly. A CLD also flattens *which loop currently dominates* — most systems contain both kinds, and the diagram looks identical whether the reinforcing loop is winning or the balancing one is. Pair it with delay accounting and a BOTG before you trust a prediction.

### Behavior-over-time graph (BOTG)

**What it is.** A rough plot of the variable you care about against time — often hand-drawn, often without precise data — where the *shape* of the curve is the payload, not the numbers. This is the second-level-of-the-iceberg tool from [L06](./lessons/L06-read-the-behavior-not-the-event.md).

**How a staff engineer actually uses it.** As the antidote to event-reaction. Something dramatic happens — an outage, a churned whale, a missed quarter — and the room wants to litigate the event. The staff move is to draw the curve *first*: "roughly, over the last year, this went like *this*." The shape immediately tells you which structure to go hunting for, because shape is a fingerprint. Accelerating growth → a reinforcing loop. Oscillation → a balancing loop *with a delay*. An S-curve → a reinforcing loop hitting a constraint. Overshoot-and-collapse → a reinforcing loop that ate the resource feeding it. You don't need clean telemetry; a sketch that captures the *shape* is enough to redirect the entire investigation from "whose fault was the event" to "what structure keeps producing this pattern."

**Power move.** When you have real telemetry, deliberately zoom the time axis *out* until you can see whether today's spike is the first of its kind or the newest tooth on a saw. Teams reason about the last 24 hours; the shape only reveals itself at the last 24 *weeks*. Widening the window is how you tell an event from a pattern, and the two demand completely different responses.

**Blind spot.** A BOTG tells you the shape but not the *mechanism*, and several different structures can produce similar-looking curves (a slow reinforcing loop and a delayed balancing loop can both look flat-then-steep early on). It's a pointer toward the loops to investigate, never proof of which one. And a BOTG of a single variable hides couplings — the interesting story is often in *two* curves plotted together (the metric that went green while the thing it proxied went red).

### The iceberg

**What it is.** A four-level ladder — events at the tip, patterns of behavior below the waterline, structure below that, mental models at the bottom — that names the altitude at which you're currently thinking. From [L06](./lessons/L06-read-the-behavior-not-the-event.md).

**How a staff engineer actually uses it.** As a *conversational* instrument, not a private one. When a meeting is thrashing at the event level ("the site went down, who's on it"), the staff move is to name the altitude out loud and deliberately drop the conversation one level: "that's the event — what's the pattern? this is the third time this quarter." Naming the level does real work: it gives everyone permission to stop firefighting long enough to ask what structure keeps generating the fires, and it locates the deepest lever (mental models — the beliefs and goals holding the structure in place) that nobody was even looking at. Reacting to events is firefighting; the iceberg is how you announce you're going to stop.

**Power move.** After any incident, force the retro to touch all four levels explicitly and refuse to close it at level one. Most postmortems fix the event ("we added a null check") and maybe the pattern ("we added an alert"), then stop — leaving the structure and the mental model that produced the whole class of incident untouched, guaranteeing the next one. Writing one sentence at each level is the cheapest structural intervention there is.

**Blind spot.** The iceberg tells you *where* you're thinking but gives you no content — it won't draw the structure or name the loop, it only insists you go looking. It's a framing and facilitation tool, and in the wrong hands it becomes an excuse to philosophize at the "mental models" level while the event is still on fire. Altitude is a choice, not always a virtue; sometimes the event genuinely needs firefighting *now* (see [when to stop debugging](./debug.md)).

### Boundary sketch

**What it is.** An explicit line — often literally a dotted rectangle on the map — declaring what you've chosen to count as *inside* the system you'll model versus what you're treating as an external given. Central to [L09](./lessons/L09-map-the-system-find-leverage.md).

**How a staff engineer actually uses it.** Before drawing a single loop, and as the *first suspect* whenever a map fails to explain the behavior. Boundary choice is the highest-stakes decision in the whole practice and the one people skip: drawn too tight, it amputates the loop that's actually causing your problem (you model your team's throughput but exclude the upstream team whose hand-off is the real constraint); drawn too wide, the map sprawls into uselessness and you never finish. The staff move is to make the boundary *visible and defended*: "I'm treating hiring rate as external — is that fair, or is it endogenous to the very morale loop we're mapping?" A boundary you drew unconsciously is a boundary you can't reconsider.

**Power move.** When a map can't reproduce the behavior you observe, don't add more detail inside — first drag the boundary *outward* by one ring and look for the loop you exiled. The missing explanation is far more often a loop you drew outside the box than a variable you drew too simply inside it.

**Blind spot.** The boundary sketch is a decision, not a fact, and it can't tell you if you chose right — only reality can, when the map either predicts or fails. It also creates a seductive false confidence: everything inside the box feels rigorous and everything outside feels safely ignorable, right up until an "external given" turns out to be part of the loop.

### Leverage-point ranking

**What it is.** A ranking of candidate interventions by *how much change they'd produce per unit of push*, informed by the classic least-to-most-powerful ordering: parameters and numbers are low leverage; buffer and stock sizes, feedback-loop strength, and delay lengths are higher; information flows, rules, and self-organization are higher still; and the system's goals and paradigm are highest. From [L09](./lessons/L09-map-the-system-find-leverage.md).

**How a staff engineer actually uses it.** To fight the room's overwhelming gravity toward the lowest-leverage, most-tangible knob. People reliably reach first for parameters — budgets, staffing, thresholds — because they feel concrete and controllable, and they reliably ignore the higher-leverage goals, rules, and information flows because those feel abstract and political. The staff move is to rank the candidates by leverage read *off the map* and then say out loud, "the thing we're all itching to do — bump the threshold — is the lowest-leverage option here; the highest is changing who can see the queue depth." You're not banning the cheap move; you're refusing to let ease masquerade as impact.

**Power move.** For your top candidate, explicitly check the *direction* before the magnitude. The classic expensive mistake is finding a genuine high-leverage point and then pushing it the *wrong way* — strengthening a reinforcing loop that's already running downhill, or weakening the balancing loop that was keeping the system stable. High leverage in the wrong direction is worse than low leverage; it's an accelerant.

**Blind spot.** Leverage ranking tells you where power *is*, not what's *achievable*. The highest-leverage points (goals, paradigm) are exactly the ones most fiercely resisted and slowest to move, so a ranking read naively will send you charging at an immovable wall. It's an input to a decision that must also weigh cost, politics, and reversibility — which is the architect's explicit-trade-off work in [L10](./lessons/L10-the-architect-intervening-humbly.md).

### Second-order pre-mortem ("and then what?")

**What it is.** A structured forecast that refuses to stop at the intended first effect and walks the ripples outward — first order, second order, third — with special attention to gaming and to which healthy behavior a change will quietly kill. This is the discipline of [L08](./lessons/L08-goodhart-metric-gaming-second-order.md).

**How a staff engineer actually uses it.** As a mandatory gate on any new metric, incentive, or rule — because those are the changes the system will *adapt to* the moment it can see what you reward. The move is literal and repetitive: state the intended effect, then ask "and then what?" and keep asking. Bonus for closed tickets → more closures (intended); *and then* agents close prematurely and reopens spike; *and then* customers learn the queue is a runaround and trust drains. You run it as a pre-mortem, assuming the change already shipped and backfired, and reason backward to how. The staff signature is treating every proxy as something that will be optimized *instead of* the goal it stood for, per Goodhart's law.

**Power move.** For any metric you're about to set, name in advance the *paired metric* that would light up if this one is gamed — closures paired with reopen rate, latency paired with error rate, coverage paired with escaped-defect count. Designing the guardrail *before* the metric goes live is the difference between catching the gaming and discovering it a quarter later in a trust crisis.

**Blind spot.** A pre-mortem is imagination, not observation — it will miss the second-order effect you couldn't think of, and systems specialize in surprising you. It's necessary but never sufficient; you still have to instrument the change and watch reality (see [Setup that pays rent](#setup-that-pays-rent)). Run too eagerly, it also becomes an excuse for analysis paralysis, forecasting infinite ripples until nothing ships.

## Choosing under pressure

Real situations don't announce which tool they need. Here's the first reach for the most common ones in this domain.

- **"A fix we made isn't working / stopped working."** Reach for **delay accounting first**, not the CLD. The single most common cause is that the effect simply hasn't arrived yet — a good intervention looks identical to a failed one for exactly as long as its delay lasts, and cancelling right before payoff is the classic error. Only after you've ruled out "it hasn't landed yet" do you draw the CLD to check whether a **balancing loop** is quietly steering the system back to its implicit goal.

- **"Something dramatic just happened and everyone's reacting."** Reach for the **BOTG** to establish whether this is an event or a pattern, then the **iceberg** to move the conversation down off the event. Drawing the curve first prevents the room from spending the meeting litigating a single data point.

- **"We're about to add a metric / incentive / rule."** Reach for the **second-order pre-mortem** every time, and don't let the change ship without a paired guardrail metric. This is the highest-regret category in the whole domain because the system adapts *to* the change — the failure is baked in at design time.

- **"We have a map and a list of things we could do."** Reach for **boundary sketch first** (is the loop causing the problem even inside your box?), then **leverage-point ranking** to order the candidates by impact rather than by how tempting or easy they are — and check direction on the top pick before committing.

## Setup that pays rent

The staff move is that the incident is not the time to start instrumenting — by the time behavior is confusing, the evidence you needed was three weeks upstream. Configure these *before* you need them.

- **Keep behavior-over-time history, not just current dashboards.** A dashboard shows you the level right now; a BOTG needs *shape over months*. Retain enough history (and at a coarse-enough rollup) that you can zoom the time axis out and tell an event from a pattern. If your metrics evaporate after two weeks, you have permanently blinded yourself to the fingerprint of the structure.

- **Pair your metrics at design time.** Never ship a metric alone. The moment you define closures, define reopen rate beside it; the moment you define latency, define error rate. Retrofitting the guardrail *after* gaming appears means you spend a quarter blind. Paired metrics are cheap to add up front and nearly impossible to add credibly in the middle of a trust crisis.

- **Make delays observable.** Instrument not just the metric but the *lag* — how long between an action and its visible effect. Teams that don't track their own delays over-correct constantly, acting again before the first action has landed, and oscillate. Knowing "hires take ~10 weeks to full productivity" up front stops the whipsaw between frantic and frozen.

- **Write the boundary and the map down where others can attack them.** A map that lives only in your head can't be challenged, and its errors stay invisible until they cost you. Keeping the CLD and its explicit boundary in a shared, editable place turns your model into a contestable artifact — which is the entire point of drawing it — and means the loop you forgot can be added by the colleague who spots it, before the next backfire instead of after.

- **Track past interventions and their diagnosed backfires.** The architect's core skill is reading wreckage and naming the mechanism (balancing loop, delay, Goodhart, local optimization, low-leverage push). That skill compounds only if you *record* what you tried and what happened. A running log of "we changed X, expected Y, got Z, mechanism was W" turns one-off pain into a pattern library — and it's the raw material for [the debugging playbook](./debug.md).

## See also
- [Debugging at staff level](./debug.md) — diagnosing when your analysis or intervention is the thing that's broken.
- [The concepts ladder](./concepts.md) — the route up through stocks, flows, loops, delays, and leverage.
- [Staff-level thinking](../staff-level-thinking/_index.md) — the broader judgment these instruments feed into.
- [Decision-making](../decision-making/_index.md) — choosing under uncertainty once the map is drawn.
