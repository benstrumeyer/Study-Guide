# Writing Design Docs & ADRs — Thinking on Paper Before You Build

A guided ladder from first principles to architect-level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle — a small deliverable that forces you to do the thinking, not just read about it. Work them in order; every rung assumes the vocabulary of the ones below it. The bar that runs through all ten is the same: a record that survives a twelve-month review by a skeptic who wasn't in the room.

---

## Rung 1 — [Beginner] Thinking on Paper

**Cluster: What a design doc is actually for**

A design doc is a thinking tool before it is a communication tool. The deepest reason to write one is selfish and immediate: writing forces a precision that conversation lets you skip. "We'll just put a queue in front of it" survives a hallway chat and a confident gesture at a whiteboard; it does not survive being written as a paragraph that has to say *which* queue, *what* it buys, and *what breaks* when it fills. The act of writing surfaces the flaws in an idea while they are still a sentence you can delete, not a system you have to migrate off of. The cost of finding a problem rises by orders of magnitude as it moves from paper to code to production, and the doc is the cheapest place on that curve.

The opposite of a real design doc is *documentation theater* — a doc written after the decision is already made, restating what the code already says, produced to satisfy a checkbox rather than to do any thinking. The theater doc and the working doc can look identical from across the room; the difference is entirely in *when* and *why* they were written. Learning to feel that difference — to notice when you're writing to think versus writing to perform — is the foundation everything else is built on. At this rung you are not learning a structure; you are learning a reflex: when an idea matters, get it onto paper before you get it into code.

**Handle:** Take one decision you (or your team) made recently by talking it out, and write it up as a single page *as if you were deciding it now*. Note in one sentence at the bottom every place where writing it down forced a question the conversation had skipped — every "wait, what happens when…" the prose exposed that the hallway chat didn't.

---

## Rung 2 — [Beginner] When a Doc Earns Its Cost

**Cluster: The decision to write — or not**

Not every decision deserves a document, and the skill of *when* is as important as the skill of *how*. A doc has a real cost: your hours to write it and, multiplied across the team, everyone's hours to read it. That cost is only worth paying when the decision's own cost — of getting it wrong, or of re-litigating it later — is higher. The signals that a doc is owed cluster around three things: irreversibility (a one-way door you can't cheaply walk back), reach (many people or teams depend on the outcome), and contention (there's a live disagreement, or a future auditor who will ask "why did you do it this way?"). When none of those hold — the change is reversible, local, and uncontested — a doc is usually overkill, and writing one anyway is its own small flavor of theater.

```mermaid
flowchart TD
    A[Decision] --> B{"Irreversible?<br/>(one-way door)"}
    B -- yes --> W[Doc-worthy]
    B -- no --> C{"High reach?<br/>(many teams depend)"}
    C -- yes --> W
    C -- no --> D{"Contested, or will be<br/>audited later?"}
    D -- yes --> W
    D -- no --> N[Skip the doc]
```
*Any one of the three signals firing is enough to earn the doc; none firing means skip it.*

The two failure modes sit at opposite ends of a dial. At one end is the team that documents nothing: every quarter it rediscovers the same argument from scratch because the reasoning was never written down, and new hires inherit decisions with no trace of *why*. At the other end is the team that documents everything until the process becomes the work — a doc and three approvals to rename a variable — and people route around it because it's faster to just not. The senior move is setting the dial consciously for the decision in front of you, not adopting a blanket policy of "always" or "never." This rung is the gatekeeper for the whole ladder: the best design doc is sometimes the one you decided not to write.

**Handle:** Take a list of 8–10 real decisions from your team's recent history (mix of big and small) and sort each into *doc-worthy* or *not*, writing the one specific signal — irreversibility, reach, or contention — that put each on the worthy side, or the reason it stays off. The sheet should be specific enough that a teammate would sort the same decisions the same way.

---

## Rung 3 — [Novice] Context Before Solution

**Cluster: Writing the half everyone skips**

The most common reason a design doc fails its twelve-month review is that it recorded a solution and forgot to record the world the solution was answering. Context is the part writers rush past because they already hold it in their heads — and it's the part every future reader, and every reviewer who wasn't in the room, needs most. Context means the problem stated as the *pain it causes and who feels it*, plus the forces acting on the decision: the requirements, the hard constraints, the deadline, the systems that already exist, the team's actual size and skills. It means writing down what is true *today*, before what you want to change, so a reader a year from now can reconstruct the situation rather than guessing at it.

The characteristic sin at this rung is smuggling the solution into the problem statement. "The problem is we don't have a cache" is not a problem; it's a solution wearing a problem's clothes, and it quietly forecloses every alternative before the doc has even listed them. The honest version — "dashboard reads are slow enough that the page times out under peak load" — names the pain and leaves the solution space open. Learning to write problems that don't presume their answers is the move that makes the rest of the doc honest. A reader should be able to read your context section, stop before your proposal, and independently arrive at a reasonable solution of their own; if they can't, your context is incomplete or already rigged.

**Handle:** Write the context section *only* for a real decision — problem stated as pain-and-who, the forces and constraints, and the current state of the world — and stop before proposing anything. Then hand it to someone and ask them what they'd do; if they can't form an opinion, or if they can only arrive at your answer, find what you left out or smuggled in, and fix it.

---

## Rung 4 — [Novice] Options, Honestly Weighed

**Cluster: Giving reviewers a real choice**

A doc that presents one option is a memo announcing a decision; a doc that presents real alternatives is an invitation to think. The discipline here is to generate at least three genuine options — typically your preferred approach, a meaningfully different alternative, and the "do nothing / keep what we have" baseline — and to argue each one *fairly*. For every option you state what it buys, what it costs, and the conditions under which it would genuinely be the right call. That last part is the honesty test: if you cannot describe a world in which the option you're rejecting would win, you either haven't understood it or you're building a strawman.

The tell of a rigged comparison is that the alternatives exist only to lose — a favorite flanked by two obviously-worse options, each described in a sentence while the preferred one gets three paragraphs. Reviewers smell this immediately, and the cost is steep: once a reader catches one rigged comparison, they distrust the whole document. The antidote is to *steelman* the option you're about to reject — state its strongest possible case — and then show why, on the explicit criteria, your recommendation still wins. Alongside this comes the habit of labeling claims: marking each as fact, estimate, or guess, so a reviewer can attack the weak reasoning directly instead of arguing with your conclusion. The goal is not to win the comparison; it's to make the comparison trustworthy enough that winning it means something.

**Handle:** For one decision, write the options section with three real alternatives including "do nothing." For each, give buys / costs / when-it-wins, and write one sentence steelmanning it. Mark every load-bearing claim as fact, estimate, or guess. The test: a reader who disagrees with your pick should be able to point at the exact cell or claim they'd dispute, not just say "I don't buy it."

---

## Rung 5 — [Intermediate] The Decision Record (Problem / Options / Decision / Consequences)

**Cluster: The canonical ADR spine**

This rung assembles the previous three into the standard, self-contained shape of an Architecture Decision Record. The spine is four parts: the **context** and forces (Rung 3), the **options** considered (Rung 4), the **decision** made — stated plainly, with a status and a date — and the **consequences** accepted. The consequences section is where most records earn or lose their credibility. A doc that lists only the upsides of its decision is a sales pitch, and a reviewer who's been burned once learns to distrust it; an honest record names the bad consequences and the new problems the decision *creates*, because every real decision creates some. Writing the consequences you don't like is the single highest-trust move available to a doc author.

Two properties make an ADR durable. First, **status and immutability**: a record carries a state — proposed, accepted, superseded, deprecated — and once accepted it is not silently edited. When the decision changes, you write a *new* record that supersedes the old one, preserving the history of the thinking rather than overwriting it. This is what lets a future reader trace not just what is true now but how the team's understanding evolved. Second, **focus**: each record decides *one* thing and stays small. A sprawling doc that decides ten things at once cannot be superseded cleanly, cannot be reviewed in one sitting, and becomes the kind of document people cite but never actually read. The ADR is deliberately humble — small, dated, honest, single-purpose — and that humility is exactly what makes it survive.

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Accepted
    Accepted --> Superseded : a new record replaces it
    Accepted --> Deprecated
    Superseded --> [*]
    Deprecated --> [*]
```
*Once accepted, a record isn't edited — the decision changing means a new record is written instead.*

**Handle:** Write a complete ADR for a real decision using the four-part spine, giving it a status and a date. The consequences section must include at least two honest downsides or newly-created problems. Keep it to one decision and one page. The test: someone reading it cold a year from now knows what was chosen, why, what was given up, and where it sits in the timeline.

---

## Rung 6 — [Intermediate] Writing So Reviewers Can Actually Review

**Cluster: Document craft for real readers**

A correct decision in an unreadable doc is a decision nobody will check. This rung is about shaping the document around the specific humans who must read it and the specific work you need from them. The core move is the inverted pyramid: the decision and its one-paragraph rationale go at the *top*, so a reader who quits after thirty seconds still leaves knowing the ask, and the supporting detail layers downward for the readers who go deeper. A busy senior engineer should be able to review the thing in ten minutes; a careful one should be able to go all the way to the bottom. Both are served by the same document only if it's structured for skimming-then-drilling, not as an undifferentiated wall of text that buries the conclusion in paragraph nine.

Craft at this rung is concrete and learnable. You replace adjectives with numbers ("slow" becomes "p99 of 400ms against a 100ms budget"). You state scope explicitly — what this doc decides and, just as important, what it doesn't. You convert vague musings into named open questions framed as decisions you want made. And — the most underused move — you tell each reviewer what kind of feedback you actually need from them: a *blocking* objection that must be resolved before you proceed, an *optional* opinion you'll weigh, or an *FYI* where you're just keeping them informed. Reviewers default to either rubber-stamping or nitpicking when they don't know what's being asked of them; naming the ask is what turns a review into signal. The doc's job is to make reviewing it cheap, and cheap review is what gets you real scrutiny instead of polite approval.

**Handle:** Take a doc you've written (or a deliberately bad wall-of-text one) and restructure it: decision-and-rationale at the top, scope and non-scope stated, at least three adjectives replaced with numbers, open questions framed as asks, and a reviewer-ask line per audience (blocking / optional / FYI). The test: a stopwatch — a senior reader gets the gist in under two minutes and knows exactly what you want from them.

---

## Rung 7 — [Advanced] Closing Bikeshedding and Earning Buy-In

**Cluster: Using the doc to converge a divided group**

Up to here the doc has served the author's thinking and the reviewer's scrutiny; now it does political work — converging a divided group around a decision. The signature dysfunction this rung defeats is *bikeshedding* (Parkinson's law of triviality): a group spends its energy on the trivial-but-easy parts of a decision — the color of the bike shed — and waves through the consequential-but-hard parts, because everyone has an opinion on paint and few have one on reactor design. The written antidote is sequence: you state the **decision criteria before the options**, so the argument is forced onto evidence and weights rather than taste. When the criteria are agreed first, "I just prefer X" has nowhere to land; the discussion becomes "does X actually score better on the criteria we agreed?"

```mermaid
flowchart TD
    subgraph Bikeshed["Bikeshedding order"]
        B1[Options presented first] --> B2["Group debates taste<br/>(the trivial, easy parts)"]
        B2 --> B3[Consequential parts waved through]
    end
    subgraph Criteria["Criteria-first order"]
        C1[Decision criteria agreed first] --> C2[Options presented]
        C2 --> C3["Argument forced onto<br/>evidence and weights"]
    end
```
*Stating criteria before options leaves "I just prefer X" nowhere to land.*

Earning buy-in is distinct from winning a vote. The goal is a decision the people who lost can *live with*, because their actual concern was heard and addressed in writing — not out-voted in a meeting they'll resent. The moves are concrete: solicit objections early and cheaply (an async written review surfaces dissent before it's expensive), steelman the strongest opposing view *inside your own doc* and answer it, and explicitly separate "I disagree with this choice" from "this choice is wrong" — the former is an input you weigh, the latter is a claim you must resolve. You also calibrate ceremony to reversibility: a two-way door gets a fast call and a short doc; a one-way door earns the full deliberation. The mark of mastery at this rung is winning over a *named* skeptic by addressing their real concern in the document, and driving a contested decision to a documented close that the dissenters accept even though they didn't get their way.

**Handle:** Take a genuinely contested decision and write the doc that closes it: criteria stated *before* options, the strongest opposing view steelmanned and answered in-doc, a clear two-way/one-way-door classification with matching ceremony, and an explicit record of who objected and how each objection was resolved (accepted, addressed, or overruled-with-reason). The test: the named skeptic, reading it, would say "I still wouldn't have chosen this, but I understand why we did and I can live with it."

---

## Rung 8 — [Advanced] Honest Records as Reality Shifts

**Cluster: Keeping the record true over time**

A design doc is a snapshot of reasoning under a particular reality, and reality moves. The advanced skill is keeping the record honest *as the world changes* — which is also the skill that makes the twelve-month review survivable, because by month twelve the world has changed. The forward-looking half is building expiration into the doc when you write it: naming the specific, observable **revisit triggers** ("if write volume crosses X," "if the vendor sunsets this API," "if we add a second region") that should reopen the decision. A doc that names its own triggers can tell its readers when it has expired, instead of quietly rotting while everyone keeps citing it as gospel.

The backward-looking half is **honest supersession**. When a trigger fires or the ground simply shifts, you do not edit the old record to look as though you'd been right all along — you write a *new* record that references the old one, states what changed in the world, and explains why the prior reasoning no longer holds. This preserves the most valuable thing a body of records can offer: a true history of how understanding evolved, mistakes included. The failure mode this rung guards against is the silent divergence between docs and reality — the slow accumulation of stale records nobody trusts, which eventually poisons trust in *all* of them, returning the team to the document-nothing world of Rung 2 by a longer road. The maintenance discipline has to be light enough to actually sustain; the goal is "honest enough to be worth reading," not "perfectly current," which no living system ever is.

```mermaid
flowchart TD
    A[Decision record written] --> B["Revisit triggers named<br/>(e.g. write volume crosses X)"]
    B --> C{Trigger fires or<br/>ground shifts?}
    C -- no --> B
    C -- yes --> D[Write a new record]
    D --> E["References the original,<br/>states what changed,<br/>explains why old reasoning no longer holds"]
    E --> F["Original left untouched<br/>(not edited to look right)"]
```
*The old record isn't rewritten to look prescient — a new one supersedes it and says why.*

**Handle:** Take an existing decision record (yours or your team's) and do two things: add a revisit-triggers section with at least two specific, observable conditions; then, for a decision your team has actually changed, write the superseding record — referencing the original, stating what changed in the world, and explaining why the old reasoning no longer holds, without rewriting the original to hide that it was once right.

---

## Rung 9 — [Expert] Designing the Practice for a Team

**Cluster: Installing the practice, not just writing the doc**

Writing one good doc is a personal skill; making an organization write good docs reliably is a systems problem. At this rung you design the *practice* — and the first decision is the weight dial from Rung 2 applied at the org level: a heavy template with mandatory approvals will kill a five-person startup's velocity, and the absence of any record will sink a regulated enterprise that has to answer to auditors. You choose where on that dial the team sits and you can defend the setting from the team's actual size, risk profile, and turnover rate. Then you make the practice *durable*: where records live (in the repo next to the code, or a wiki), how they're numbered and indexed, what gets reviewed and by whom, and who must sign off on what. The aim is a practice that survives the departure of its most diligent author — one that doesn't depend on a single person caring.

The hardest part is the review *ritual*. The whole point of writing the decision down is that the document does the convergence work, so the meeting doesn't have to: an async-first written review, where people object in the margins before anyone gathers, with a short time-boxed meeting reserved only for genuine, unresolved disagreement. A team that reviews docs in a synchronous meeting where nobody read them ahead of time has rebuilt the hallway conversation the doc was supposed to replace, with worse acoustics. Finally, you teach the team the Rung 1 reflex and the Rung 2 gate — writing to think, not to perform; writing when the decision earns it — so the culture self-corrects rather than ossifying into theater. The expert can diagnose a broken doc culture by its symptom (nobody reads them; everybody rubber-stamps; the template has metastasized into a twelve-section form) and prescribe the one specific change that addresses *that* failure rather than reaching for more process.

**Handle:** Write a one-to-two-page "how we do design docs and ADRs here" guide for a specific team: the weight setting and its justification, where records live and how they're numbered, the review ritual (async-first, meeting only for real disagreement) with sign-off rules, and a short "when to write one / when not to" section. The test: a new hire could read it and participate correctly in their first week, and you could name which of the three broken-culture symptoms this design is built to prevent.

---

## Rung 10 — [Master] The Doc That Holds the Room and the Year

**Cluster: Synthesis at architect level**

The final rung is not a new technique — it is the composition of all nine into a single document that does every job at once, under the conditions where each job is hardest. The master-level doc takes an organization's most contested and most consequential decision and: thinks the problem through honestly (Rungs 1, 3), gives a senior and skeptical room a real and fair choice (Rung 4), records it durably with its painful consequences intact (Rung 5), reads cleanly for executives and engineers alike (Rung 6), converges a divided group and earns the buy-in of the people who'll live with the loss (Rung 7), and stays an honest, auditable record a year later when the people and the context have moved on (Rung 8). Holding all of those simultaneously — rather than trading one off against another — is the synthesis.

Beyond the single doc, the master manages the *body* of records as an asset: sequencing the decisions in a large effort so each doc stands alone yet the set coheres, keeping the collection navigable rather than letting it become a graveyard of stale files nobody trusts. And the master holds the room in person — walking a skeptical principal or an executive through every option, every tradeoff, every accepted consequence, and the conditions that would force a revisit, under pressure, without either capitulating to the loudest voice or steamrolling legitimate dissent. The deepest judgment at this rung loops all the way back to Rung 2: knowing when the most senior move is *not* to write the doc at all — when the decision is reversible and uncontested and the team should just go build — and being able to say so without anyone mistaking it for laziness. The standard never changes from the one the ladder opened with: every record is held to whether it survives the twelve-month review by a skeptic who wasn't in the room.

**Handle:** Produce a complete decision dossier for a genuinely hard, contested, consequential decision: a master-grade ADR (criteria-before-options, three honestly-weighed alternatives, painful consequences, status and date, revisit triggers), a record of how dissent was surfaced and resolved, the place it sits in a coherent set of related records, and a one-page defense you could deliver aloud to a skeptical principal or executive. Then add a final paragraph naming one decision in the same effort you deliberately chose *not* to document, and why that was the right call.
