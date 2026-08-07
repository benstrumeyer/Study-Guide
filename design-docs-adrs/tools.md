# Design Docs & ADRs: Tools

> The staff engineer's instrument panel for thinking on paper — the templates, matrices, registers, and review rituals that force the thinking and hold the record honest across the twelve-month review.

This is a practice, not a technology, so its "tools" are not binaries you install — they are the concrete instruments you reach for when a decision is on the table: the shapes you pour thinking into, the artifacts that make a review cheap, and the light machinery that keeps a body of records from rotting into a graveyard. A staff engineer treats these the way a surgeon treats a tray: laid out, labeled, and reached for without hunting, because the moment you need them is the moment you have the least attention to spare.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| The doc-worthiness gate | "Does this decision even deserve a document?" | Before you write a word — the first and cheapest instrument on the tray |
| The ADR spine (context / options / decision / consequences) | "What was chosen, why, and what did we give up?" | Any one-way-door, high-reach, or contested decision |
| The context block | "What was the world this was answering?" | Before proposing anything — always drafted first, read first |
| The options matrix | "Was this a real choice or a foregone conclusion?" | Whenever more than one credible approach exists |
| The criteria list (stated first) | "On what basis are we actually deciding?" | Contested decisions, before options are compared |
| The claim label (fact / estimate / guess) | "Which parts of this reasoning can I trust?" | On every load-bearing sentence in a comparison |
| The reviewer-ask line (blocking / optional / FYI) | "What do you need from me, specifically?" | Every time you send a doc to more than one reader |
| The status header | "Is this record live, dead, or replaced?" | On every ADR, from the first draft onward |
| The revisit-trigger register | "When does this decision expire?" | On any decision whose ground is likely to shift |
| The decision log / index | "Where do our decisions live and how do I find one?" | Standing infrastructure — set up once, maintained forever |
| The async review thread | "How does a divided group converge without a meeting?" | Contested decisions with three or more stakeholders |

## Core tools, deeply

### The doc-worthiness gate

**What it is.** A three-signal filter you run before writing: irreversibility, reach, contention. If none fire, the decision is reversible, local, and uncontested — and the doc is overhead.

**How a staff engineer actually uses it.** Not as a form, but as a five-second reflex before opening the template. The tutorial framing is "decide whether to write a doc." The real use is inverted: you assume you are *not* writing one, and you make the decision force you across the gate. This is deliberate friction against the most expensive failure of the practice — process metastasis, where a template and three approvals guard the renaming of a variable. The staff move is being visibly comfortable saying "this is a two-way door, we'll just build it and write nothing," because that sentence is what gives your *heavy* docs their credibility. A team that documents everything can't tell you what actually mattered.

**One power move.** When you decline to write a doc for a decision someone expected one for, leave a single line in the pull request or the chat thread: "one-way check — reversible, local, no live disagreement, so no ADR." That one sentence *is* the record that you considered it, and it inoculates you against the later accusation that you skipped diligence.

**Blind spot.** The gate can't see contention that hasn't surfaced yet. A decision that looks uncontested to you may be quietly disputed by someone who hasn't spoken. Reach and irreversibility you can assess alone; contention you can only partly see, which is why the async review thread exists downstream.

### The ADR spine

**What it is.** The four-part shape — context and forces, options considered, the decision with a status and date, and the consequences accepted — that makes a record self-contained.

**How a staff engineer actually uses it.** Backwards from where the beginner uses it. A beginner fills the sections top to bottom and treats consequences as a formality. A staff engineer drafts the *consequences* section early and lets the pain it exposes talk them out of the decision. The consequences block is the honesty organ of the whole document: a record that lists only upsides is a sales pitch, and one burned reviewer will distrust every doc you write after. Writing the downside you don't like — the new problem this decision creates — is the single highest-trust move available to you, so you spend real effort there, not on polishing the pitch.

**One power move.** Write the consequences section as if the decision has already gone wrong and you're explaining to next year's on-call why. That framing drags out the failure modes a hopeful author skips.

**Blind spot.** The spine records a decision cleanly but says nothing about whether it was a *good* one — a beautifully structured ADR can enshrine a bad call. Structure is a trust instrument, not a correctness instrument. Correctness comes from the options work and the review, not the shape.

### The context block

**What it is.** The problem stated as pain-and-who, plus the forces: requirements, hard constraints, the deadline, the systems that already exist, the team's real size and skills — the world *as it is today*, before anything you want to change.

**How a staff engineer actually uses it.** As a trap for smuggled solutions. The characteristic sin is "the problem is we don't have a cache" — a solution wearing a problem's clothes that forecloses the alternatives before the doc has listed them. The staff habit is to read your own context section and ask: could a competent stranger read this, stop before my proposal, and independently arrive at a reasonable answer? If they can only arrive at *your* answer, the context is rigged; if they can't form an opinion at all, it's incomplete. You write context to open the solution space, not to narrow it.

**One power move.** Hand the context section alone — proposal deleted — to someone who wasn't in the room and ask what they'd do. Their answer is a free audit of what you left out or smuggled in.

**Blind spot.** Context captures the forces you can name. It cannot capture the constraint nobody thought to state — the unwritten assumption everyone in the room shared and therefore never wrote. Those are exactly the ones that make a year-later reader misunderstand the whole document.

### The options matrix

**What it is.** At least three genuine alternatives — your preferred approach, a meaningfully different one, and the "do nothing / keep what we have" baseline — each with what it buys, what it costs, and the conditions under which it would genuinely win.

**How a staff engineer actually uses it.** As a strawman detector aimed at their own draft. The tell of a rigged comparison is alternatives that exist only to lose: a favorite in three paragraphs, flanked by two throwaways in a sentence each. Reviewers smell it instantly and the cost is the whole document's credibility. So the staff move is to *steelman the option you're about to reject* — state its strongest possible case in your own doc — and only then show why your pick still wins on the agreed criteria. The goal isn't to win the comparison; it's to make winning it mean something.

**One power move.** For the option you like least, write the one-sentence world in which it's obviously the right call. If you can't, you don't understand it yet — and you're not ready to reject it.

**Blind spot.** The matrix compares the options you thought of. It is silent on the option nobody raised — the fourth approach that would have beaten all three. No amount of fairness *within* the table protects you from a missing row.

### The criteria list, stated first

**What it is.** The decision criteria — the weighted things you actually care about — written down *before* the options are compared.

**How a staff engineer actually uses it.** As the antidote to bikeshedding. When the criteria are agreed first, "I just prefer X" has nowhere to land: the conversation is forced onto "does X actually score better on the criteria we agreed?" The sequence is the whole trick. State criteria after the options and they'll be quietly reverse-engineered to justify the favorite; state them first and they discipline the argument onto evidence and weights instead of taste.

**One power move.** Get explicit agreement on the *criteria* in a first, cheap round before anyone argues options. A stakeholder who signs off on the criteria has spent their veto — they can no longer relitigate on pure preference later.

**Blind spot.** Criteria can be gamed by weighting. Two people can agree on the same four criteria and still reach opposite decisions by disagreeing on their weights — and the weights are where the real values hide. Naming the criteria doesn't settle the argument; it just moves it somewhere honest.

### The claim label

**What it is.** A tag on each load-bearing sentence marking it fact, estimate, or guess.

**How a staff engineer actually uses it.** To route a reviewer's scrutiny to the weak joints. An unlabeled comparison forces a skeptic to argue with your conclusion; a labeled one lets them attack the specific guess your conclusion rests on. Marking your own reasoning "guess" is not weakness — it's the move that makes the facts around it believable. The staff engineer labels down, not up: when in doubt, call it an estimate, never dress a guess as a fact.

**One power move.** Find the single guess your recommendation most depends on and label it loudly, then say what would turn it into a fact. You've just written the reviewer's most useful comment for them, and pre-empted your harshest critic.

**Blind spot.** Labels describe your confidence, not your accuracy. A sentence marked "fact" can still be wrong; the label only tells the reader how surprised *you'd* be. Confident and wrong looks identical to confident and right on the page.

### The reviewer-ask line

**What it is.** A per-audience line naming the feedback you need: a *blocking* objection that must be resolved before you proceed, an *optional* opinion you'll weigh, or an *FYI* where you're only keeping someone informed.

**How a staff engineer actually uses it.** As the cure for the two default reviewer failure modes — rubber-stamping and nitpicking — both of which come from a reviewer not knowing what's being asked. Naming the ask turns a review into signal. The staff move is to *route by person*: the principal who owns the system gets a blocking ask on the interface; the neighboring team gets an FYI on the timeline; the junior gets an optional ask that also happens to teach them how the decision was made.

**One power move.** Give exactly one person a blocking ask and everyone else optional-or-FYI. Diffuse "please review" gets diffuse attention; a named blocker gets a real read from the one person whose objection could actually stop you.

**Blind spot.** The ask line manages the review you invited. It's blind to the stakeholder you forgot to invite — and their objection tends to arrive latest and most expensively, after the decision feels settled.

### The status header and the revisit-trigger register

**What they are.** The status header is the one-word state on every record — proposed, accepted, superseded, deprecated — plus a date. The revisit-trigger register is the set of specific, observable conditions ("if write volume crosses X," "if the vendor sunsets this API," "if we add a second region") that should reopen the decision.

**How a staff engineer actually uses them.** Together, to build expiration into the record so it can tell its own readers when it has gone stale — instead of rotting silently while everyone cites it as gospel. The immutability rule is load-bearing: once accepted, a record is *not* silently edited; when the decision changes you write a *new* record that supersedes it, referencing the old one and stating what changed in the world. That preserves the most valuable thing a body of records offers — a true history of how understanding evolved, mistakes included.

**One power move.** Write at least one revisit trigger as a number your monitoring already emits, so the register can in principle *page you* rather than waiting for a human to remember. A trigger tied to an existing metric is a trigger that will actually fire.

**Blind spot.** Triggers only catch the futures you imagined. The change that actually invalidates the decision is often one you never listed — a shift in a dimension you didn't think to watch. The register narrows the blind spot; it never closes it.

### The decision log / index and the async review thread

**What they are.** The log is where records live (in the repo beside the code, or a wiki), how they're numbered, and how they're found. The async thread is the written review where people object in the margins before anyone gathers.

**How a staff engineer actually uses them.** As the practice's durable spine — the part that has to survive the departure of its most diligent author. The staff instinct is to keep both *light enough to actually sustain*: an index nobody updates is worse than none, because it lies about being complete. The async thread does the convergence work so the meeting doesn't have to; a synchronous review where nobody read ahead has rebuilt the hallway conversation the doc was meant to replace, with worse acoustics.

**One power move.** Put the records next to the code they govern and link them from the pull request that implements them, so the decision and its execution are one click apart forever. Distance between a decision and its code is how both drift.

**Blind spot.** The log tells you a decision was recorded, not that it's still true. A tidy, well-numbered index of stale records is the most dangerous kind — it *looks* trustworthy, which is exactly what lets a dead decision keep steering live work.

## Choosing under pressure

- **A decision just landed in your lap and you don't know if it's doc-worthy.** Reach for the gate first, always. Run the three signals; if none fire, write the one-line "no ADR" note and go build. Spending an hour on a template for a two-way door is the failure the gate exists to prevent.
- **The room is split and the argument keeps circling.** Reach for the criteria list before you touch the options. State and get agreement on what you're deciding *on*, first — the circling is almost always people arguing options while privately disagreeing about criteria they never named.
- **You need a real read from busy people and keep getting rubber stamps.** Reach for the reviewer-ask line and the async thread. Name one blocking ask to one person, put it in writing, and reserve the meeting for genuine unresolved disagreement. Undirected "please review" is what rubber stamps are made of.
- **The decision is made and correct but nobody will read the doc.** Reach for the inverted pyramid and the status header: decision and one-paragraph rationale at the very top, everything else layered below. A correct decision in an unreadable doc is a decision nobody checks.

## Setup that pays rent

The staff move is that the incident is not the time to add logging — and the contested meeting is not the time to invent your template. Configure these *before* you need them:

- **A house ADR template, checked into the repo.** One agreed shape — context, options, decision, consequences, status, date, revisit triggers — so nobody negotiates structure while a decision is hot. The template is where the practice's standards live; make it the path of least resistance.
- **A numbered, indexed home for records, next to the code.** Decide once where decisions live and how they're numbered, so the fiftieth record files itself. Retrofitting an index onto a scattered pile of decisions is far more work than starting one empty.
- **A default reviewer-ask convention.** Agree as a team on what blocking / optional / FYI mean, so the labels carry weight the first time someone uses them under pressure.
- **A standing revisit-trigger habit.** Make "what would reopen this?" a required line in the template, so expiration is built in at authoring time rather than bolted on during a painful year-later audit. The cheapest moment to name a decision's expiry is the moment you make it.
- **A light supersession ritual.** Decide in advance that changed decisions get a *new* record, never a silent edit — so when reality shifts, the honest move is also the easy, obvious one, and your history stays true.

## See also

- [Concepts ladder — the ten rungs](./concepts.md)
- [Debugging the practice at staff level](./debug.md)
- [Code review as a sibling review discipline](../code-review/_index.md)
- [Staff-level thinking](../staff-level-thinking/_index.md)
- [Engineering communication](../engineering-communication/_index.md)
