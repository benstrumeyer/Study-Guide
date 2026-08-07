# Dictionary — Risk, Cost, Timeline

Every term used across the ladder, defined once.

**Currency (of a decision)** — One of the three terms an operator can actually act on: risk, cost, or timeline. A technical fact "lands" only once it's denominated in one of these.

**Denominate** — To express a technical fact in one of the three currencies without changing the underlying fact. The opposite of jargon: same content, different unit.

**Operator** — A decision-maker who owns a business outcome but not the implementation — a founder, a president of growth, a product lead. They can price risk, cost, and timeline; they cannot evaluate a schema.

**Risk** — Likelihood × impact. The probability that something goes wrong multiplied by how bad it is when it does. Expressible qualitatively (unlikely / possible / likely × minor / serious / severe) when numbers aren't available.

**Trigger** — The specific condition under which a risk materializes ("at peak concurrent load," "if the third-party API changes its response shape"). A risk without a named trigger is just dread.

**Blast radius** — How much breaks, and who is affected, when a risk materializes. The "impact" half of risk, made concrete.

**Residual risk** — The risk that remains after you've done the mitigation you're proposing. Operators need this to decide whether the mitigation is worth it.

**Reversible vs. irreversible (one-way vs. two-way door)** — Whether a decision can be cheaply undone. Irreversible decisions deserve more caution and more explicit risk framing; reversible ones can be made fast and revised.

**Carrying cost (maintenance tax)** — The ongoing cost of keeping something alive after it ships: patching, monitoring, fixing, keeping up with dependencies. Often dwarfs the build cost over time.

**Opportunity cost** — The value of the best thing you did *not* build because you spent the engineer-hours here. A real cost, even though it never appears on any invoice.

**Cost of delay** — The value lost per unit time that a thing is late: revenue not earned, learning not gained, a competitor's head start. Converts timeline into cost and makes "just a bit later" quantifiable.

**Engineering time (as currency)** — On a small team, the true scarce resource. Every decision spends a fixed budget of engineer-hours; naming what those hours are *not* going toward is how you make cost legible.

**Sunk cost** — Resources already spent and unrecoverable. Irrelevant to the forward decision; treating it as relevant is the sunk-cost fallacy.

**Total cost of ownership (TCO)** — Build cost + carrying cost + the cost of everything the choice commits you to over its life. The honest denominator for build-vs-buy.

**Critical path** — The sequence of dependent tasks that determines the earliest possible finish. Work off the critical path can slip without moving the date; work on it cannot.

**Lever (on a date)** — One of the three things that genuinely move a delivery date: cut scope, add capable hands (net of ramp cost), or accept more risk. Wishing, pressure, and optimism are not levers.

**Estimate / Target / Commitment** — An estimate is a forecast of what's likely; a target is what you'd like to be true; a commitment is a promise. Conflating them is how honest forecasts become broken promises. (See sibling lesson L01.)

**Trade triangle** — The model that risk, cost, and timeline are three corners of one system and cannot all be optimized at once. Improving one corner generally costs you at another.

**Option (in a decision memo)** — A genuine, buildable alternative sitting at a different point on the trade triangle, denominated in all three currencies. Two of three options should not be strawmen.

**BLUF (bottom line up front)** — Leading with the recommendation and the trade, then supporting it — rather than building up to a conclusion the listener has to wait for.

**Jargon shield** — Using technical vocabulary to sound authoritative or to avoid committing to a plain-language claim. The habit this whole ladder is designed to break.

**Advise-and-hand-over** — The stance where the engineer makes the trade explicit and recommends, but the operator owns the decision. Distinct from both hoarding the decision and abdicating the recommendation.
