Design Docs Adrs. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/high-level-lesson.md)
5. [Thinking On Paper](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L01-thinking-on-paper.md)
6. [When A Doc Earns Its Cost](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L02-when-a-doc-earns-its-cost.md)
7. [Context Before Solution](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L03-context-before-solution.md)
8. [Options Honestly Weighed](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L04-options-honestly-weighed.md)
9. [The Decision Record](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L05-the-decision-record.md)
10. [Writing For Reviewers](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L06-writing-for-reviewers.md)
11. [Closing Bikeshedding Buy In](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L07-closing-bikeshedding-buy-in.md)
12. [Honest Records As Reality Shifts](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L08-honest-records-as-reality-shifts.md)
13. [Designing The Practice](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L09-designing-the-practice.md)
14. [The Doc That Holds The Room](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/lessons/L10-the-doc-that-holds-the-room.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/design-docs-adrs/dictionary.md)


Part 1. Index.

Writing Design Docs & ADRs, Thinking on Paper Before You Build.
Thinking on paper before you build: when a doc earns its cost, how to give reviewers a real choice, close bikeshedding, and write a record that survives the twelve month review.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: thinking on paper
L02: when a doc earns its cost
L03: context before solution
L04: options, honestly weighed
L05: the decision record: problem, options, decision, consequences
L06: writing so reviewers can actually review
L07: closing bikeshedding and earning buy in
L08: honest records as reality shifts
L09: designing the practice for a team
L10: the doc that holds the room and the year


Part 2. Rubric.

Writing Design Docs & ADRs, Thinking on Paper Before You Build.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on demand, on a real decision your team faces this week, not by what you've read or could draft with a weekend and a template. The levels are capability anchors, not knowledge checklists. The honest test for every rung is the same: would a doc you write at this level survive a twelve month review by a skeptic who wasn't in the room when you wrote it? Inflating your score just means you'll keep writing docs that nobody reads and nobody can defend.


Part 3. Concepts.

Writing Design Docs & ADRs, Thinking on Paper Before You Build.

A guided ladder from first principles to architect level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle, a small deliverable that forces you to do the thinking, not just read about it. Work them in order; every rung assumes the vocabulary of the ones below it. The bar that runs through all ten is the same: a record that survives a twelve month review by a skeptic who wasn't in the room.

Rung 1, Beginner Thinking on Paper.

Cluster: What a design doc is actually for

A design doc is a thinking tool before it is a communication tool. The deepest reason to write one is selfish and immediate: writing forces a precision that conversation lets you skip. "We'll just put a queue in front of it" survives a hallway chat and a confident gesture at a whiteboard; it does not survive being written as a paragraph that has to say which queue, what it buys, and what breaks when it fills. The act of writing surfaces the flaws in an idea while they are still a sentence you can delete, not a system you have to migrate off of. The cost of finding a problem rises by orders of magnitude as it moves from paper to code to production, and the doc is the cheapest place on that curve.

The opposite of a real design doc is documentation theater, a doc written after the decision is already made, restating what the code already says, produced to satisfy a checkbox rather than to do any thinking. The theater doc and the working doc can look identical from across the room; the difference is entirely in when and why they were written. Learning to feel that difference, to notice when you're writing to think versus writing to perform, is the foundation everything else is built on. At this rung you are not learning a structure; you are learning a reflex: when an idea matters, get it onto paper before you get it into code.

Handle: Take one decision you (or your team) made recently by talking it out, and write it up as a single page as if you were deciding it now. Note in one sentence at the bottom every place where writing it down forced a question the conversation had skipped, every "wait, what happens when." the prose exposed that the hallway chat didn't.

Rung 2, Beginner When a Doc Earns Its Cost.

Cluster: The decision to write, or not

Not every decision deserves a document, and the skill of when is as important as the skill of how. A doc has a real cost: your hours to write it and, multiplied across the team, everyone's hours to read it. That cost is only worth paying when the decision's own cost, of getting it wrong, or of re litigating it later, is higher. The signals that a doc is owed cluster around three things: irreversibility (a one way door you can't cheaply walk back), reach (many people or teams depend on the outcome), and contention (there's a live disagreement, or a future auditor who will ask "why did you do it this way?"). When none of those hold, the change is reversible, local, and uncontested, a doc is usually overkill, and writing one anyway is its own small flavor of theater.

Any one of the three signals firing is enough to earn the doc; none firing means skip it.

The two failure modes sit at opposite ends of a dial. At one end is the team that documents nothing: every quarter it rediscovers the same argument from scratch because the reasoning was never written down, and new hires inherit decisions with no trace of why. At the other end is the team that documents everything until the process becomes the work, a doc and three approvals to rename a variable, and people route around it because it's faster to just not. The senior move is setting the dial consciously for the decision in front of you, not adopting a blanket policy of "always" or "never." This rung is the gatekeeper for the whole ladder: the best design doc is sometimes the one you decided not to write.

Handle: Take a list of 8, 10 real decisions from your team's recent history (mix of big and small) and sort each into doc worthy or not, writing the one specific signal, irreversibility, reach, or contention, that put each on the worthy side, or the reason it stays off. The sheet should be specific enough that a teammate would sort the same decisions the same way.

Rung 3, Novice Context Before Solution.

Cluster: Writing the half everyone skips

The most common reason a design doc fails its twelve month review is that it recorded a solution and forgot to record the world the solution was answering. Context is the part writers rush past because they already hold it in their heads, and it's the part every future reader, and every reviewer who wasn't in the room, needs most. Context means the problem stated as the pain it causes and who feels it, plus the forces acting on the decision: the requirements, the hard constraints, the deadline, the systems that already exist, the team's actual size and skills. It means writing down what is true today, before what you want to change, so a reader a year from now can reconstruct the situation rather than guessing at it.

The characteristic sin at this rung is smuggling the solution into the problem statement. "The problem is we don't have a cache" is not a problem; it's a solution wearing a problem's clothes, and it quietly forecloses every alternative before the doc has even listed them. The honest version, "dashboard reads are slow enough that the page times out under peak load", names the pain and leaves the solution space open. Learning to write problems that don't presume their answers is the move that makes the rest of the doc honest. A reader should be able to read your context section, stop before your proposal, and independently arrive at a reasonable solution of their own; if they can't, your context is incomplete or already rigged.

Handle: Write the context section only for a real decision, problem stated as pain and who, the forces and constraints, and the current state of the world, and stop before proposing anything. Then hand it to someone and ask them what they'd do; if they can't form an opinion, or if they can only arrive at your answer, find what you left out or smuggled in, and fix it.

Rung 4, Novice Options, Honestly Weighed.

Cluster: Giving reviewers a real choice

A doc that presents one option is a memo announcing a decision; a doc that presents real alternatives is an invitation to think. The discipline here is to generate at least three genuine options, typically your preferred approach, a meaningfully different alternative, and the "do nothing / keep what we have" baseline, and to argue each one fairly. For every option you state what it buys, what it costs, and the conditions under which it would genuinely be the right call. That last part is the honesty test: if you cannot describe a world in which the option you're rejecting would win, you either haven't understood it or you're building a strawman.

The tell of a rigged comparison is that the alternatives exist only to lose, a favorite flanked by two obviously worse options, each described in a sentence while the preferred one gets three paragraphs. Reviewers smell this immediately, and the cost is steep: once a reader catches one rigged comparison, they distrust the whole document. The antidote is to steelman the option you're about to reject, state its strongest possible case, and then show why, on the explicit criteria, your recommendation still wins. Alongside this comes the habit of labeling claims: marking each as fact, estimate, or guess, so a reviewer can attack the weak reasoning directly instead of arguing with your conclusion. The goal is not to win the comparison; it's to make the comparison trustworthy enough that winning it means something.

Handle: For one decision, write the options section with three real alternatives including "do nothing." For each, give buys / costs / when it wins, and write one sentence steelmanning it. Mark every load bearing claim as fact, estimate, or guess. The test: a reader who disagrees with your pick should be able to point at the exact cell or claim they'd dispute, not just say "I don't buy it."

Rung 5, Intermediate The Decision Record (Problem / Options / Decision / Consequences).

Cluster: The canonical ADR spine

This rung assembles the previous three into the standard, self contained shape of an Architecture Decision Record. The spine is four parts: the context and forces (Rung 3), the options considered (Rung 4), the decision made, stated plainly, with a status and a date, and the consequences accepted. The consequences section is where most records earn or lose their credibility. A doc that lists only the upsides of its decision is a sales pitch, and a reviewer who's been burned once learns to distrust it; an honest record names the bad consequences and the new problems the decision creates, because every real decision creates some. Writing the consequences you don't like is the single highest trust move available to a doc author.

Two properties make an ADR durable. First, status and immutability: a record carries a state, proposed, accepted, superseded, deprecated, and once accepted it is not silently edited. When the decision changes, you write a new record that supersedes the old one, preserving the history of the thinking rather than overwriting it. This is what lets a future reader trace not just what is true now but how the team's understanding evolved. Second, focus: each record decides one thing and stays small. A sprawling doc that decides ten things at once cannot be superseded cleanly, cannot be reviewed in one sitting, and becomes the kind of document people cite but never actually read. The ADR is deliberately humble, small, dated, honest, single purpose, and that humility is exactly what makes it survive.

Once accepted, a record isn't edited, the decision changing means a new record is written instead.

Handle: Write a complete ADR for a real decision using the four part spine, giving it a status and a date. The consequences section must include at least two honest downsides or newly created problems. Keep it to one decision and one page. The test: someone reading it cold a year from now knows what was chosen, why, what was given up, and where it sits in the timeline.

Rung 6, Intermediate Writing So Reviewers Can Actually Review.

Cluster: Document craft for real readers

A correct decision in an unreadable doc is a decision nobody will check. This rung is about shaping the document around the specific humans who must read it and the specific work you need from them. The core move is the inverted pyramid: the decision and its one paragraph rationale go at the top, so a reader who quits after thirty seconds still leaves knowing the ask, and the supporting detail layers downward for the readers who go deeper. A busy senior engineer should be able to review the thing in ten minutes; a careful one should be able to go all the way to the bottom. Both are served by the same document only if it's structured for skimming then drilling, not as an undifferentiated wall of text that buries the conclusion in paragraph nine.

Craft at this rung is concrete and learnable. You replace adjectives with numbers ("slow" becomes "p99 of 400ms against a 100ms budget"). You state scope explicitly, what this doc decides and, just as important, what it doesn't. You convert vague musings into named open questions framed as decisions you want made. And, the most underused move, you tell each reviewer what kind of feedback you actually need from them: a blocking objection that must be resolved before you proceed, an optional opinion you'll weigh, or an FYI where you're just keeping them informed. Reviewers default to either rubber stamping or nitpicking when they don't know what's being asked of them; naming the ask is what turns a review into signal. The doc's job is to make reviewing it cheap, and cheap review is what gets you real scrutiny instead of polite approval.

Handle: Take a doc you've written (or a deliberately bad wall of text one) and restructure it: decision and rationale at the top, scope and non scope stated, at least three adjectives replaced with numbers, open questions framed as asks, and a reviewer ask line per audience (blocking / optional / FYI). The test: a stopwatch, a senior reader gets the gist in under two minutes and knows exactly what you want from them.

Rung 7, Advanced Closing Bikeshedding and Earning Buy In.

Cluster: Using the doc to converge a divided group

Up to here the doc has served the author's thinking and the reviewer's scrutiny; now it does political work, converging a divided group around a decision. The signature dysfunction this rung defeats is bikeshedding (Parkinson's law of triviality): a group spends its energy on the trivial but easy parts of a decision, the color of the bike shed, and waves through the consequential but hard parts, because everyone has an opinion on paint and few have one on reactor design. The written antidote is sequence: you state the decision criteria before the options, so the argument is forced onto evidence and weights rather than taste. When the criteria are agreed first, "I just prefer X" has nowhere to land; the discussion becomes "does X actually score better on the criteria we agreed?"

Stating criteria before options leaves "I just prefer X" nowhere to land.

Earning buy in is distinct from winning a vote. The goal is a decision the people who lost can live with, because their actual concern was heard and addressed in writing, not out voted in a meeting they'll resent. The moves are concrete: solicit objections early and cheaply (an async written review surfaces dissent before it's expensive), steelman the strongest opposing view inside your own doc and answer it, and explicitly separate "I disagree with this choice" from "this choice is wrong", the former is an input you weigh, the latter is a claim you must resolve. You also calibrate ceremony to reversibility: a two way door gets a fast call and a short doc; a one way door earns the full deliberation. The mark of mastery at this rung is winning over a named skeptic by addressing their real concern in the document, and driving a contested decision to a documented close that the dissenters accept even though they didn't get their way.

Handle: Take a genuinely contested decision and write the doc that closes it: criteria stated before options, the strongest opposing view steelmanned and answered in doc, a clear two way/one way door classification with matching ceremony, and an explicit record of who objected and how each objection was resolved (accepted, addressed, or overruled with reason). The test: the named skeptic, reading it, would say "I still wouldn't have chosen this, but I understand why we did and I can live with it."

Rung 8, Advanced Honest Records as Reality Shifts.

Cluster: Keeping the record true over time

A design doc is a snapshot of reasoning under a particular reality, and reality moves. The advanced skill is keeping the record honest as the world changes, which is also the skill that makes the twelve month review survivable, because by month twelve the world has changed. The forward looking half is building expiration into the doc when you write it: naming the specific, observable revisit triggers ("if write volume crosses X," "if the vendor sunsets this API," "if we add a second region") that should reopen the decision. A doc that names its own triggers can tell its readers when it has expired, instead of quietly rotting while everyone keeps citing it as gospel.

The backward looking half is honest supersession. When a trigger fires or the ground simply shifts, you do not edit the old record to look as though you'd been right all along, you write a new record that references the old one, states what changed in the world, and explains why the prior reasoning no longer holds. This preserves the most valuable thing a body of records can offer: a true history of how understanding evolved, mistakes included. The failure mode this rung guards against is the silent divergence between docs and reality, the slow accumulation of stale records nobody trusts, which eventually poisons trust in all of them, returning the team to the document nothing world of Rung 2 by a longer road. The maintenance discipline has to be light enough to actually sustain; the goal is "honest enough to be worth reading," not "perfectly current," which no living system ever is.

The old record isn't rewritten to look prescient, a new one supersedes it and says why.

Handle: Take an existing decision record (yours or your team's) and do two things: add a revisit triggers section with at least two specific, observable conditions; then, for a decision your team has actually changed, write the superseding record, referencing the original, stating what changed in the world, and explaining why the old reasoning no longer holds, without rewriting the original to hide that it was once right.

Rung 9, Expert Designing the Practice for a Team.

Cluster: Installing the practice, not just writing the doc

Writing one good doc is a personal skill; making an organization write good docs reliably is a systems problem. At this rung you design the practice, and the first decision is the weight dial from Rung 2 applied at the org level: a heavy template with mandatory approvals will kill a five person startup's velocity, and the absence of any record will sink a regulated enterprise that has to answer to auditors. You choose where on that dial the team sits and you can defend the setting from the team's actual size, risk profile, and turnover rate. Then you make the practice durable: where records live (in the repo next to the code, or a wiki), how they're numbered and indexed, what gets reviewed and by whom, and who must sign off on what. The aim is a practice that survives the departure of its most diligent author, one that doesn't depend on a single person caring.

The hardest part is the review ritual. The whole point of writing the decision down is that the document does the convergence work, so the meeting doesn't have to: an async first written review, where people object in the margins before anyone gathers, with a short time boxed meeting reserved only for genuine, unresolved disagreement. A team that reviews docs in a synchronous meeting where nobody read them ahead of time has rebuilt the hallway conversation the doc was supposed to replace, with worse acoustics. Finally, you teach the team the Rung 1 reflex and the Rung 2 gate, writing to think, not to perform; writing when the decision earns it, so the culture self corrects rather than ossifying into theater. The expert can diagnose a broken doc culture by its symptom (nobody reads them; everybody rubber stamps; the template has metastasized into a twelve section form) and prescribe the one specific change that addresses that failure rather than reaching for more process.

Handle: Write a one to two page "how we do design docs and ADRs here" guide for a specific team: the weight setting and its justification, where records live and how they're numbered, the review ritual (async first, meeting only for real disagreement) with sign off rules, and a short "when to write one / when not to" section. The test: a new hire could read it and participate correctly in their first week, and you could name which of the three broken culture symptoms this design is built to prevent.

Rung 10, Master The Doc That Holds the Room and the Year.

Cluster: Synthesis at architect level

The final rung is not a new technique, it is the composition of all nine into a single document that does every job at once, under the conditions where each job is hardest. The master level doc takes an organization's most contested and most consequential decision and: thinks the problem through honestly (Rungs 1, 3), gives a senior and skeptical room a real and fair choice (Rung 4), records it durably with its painful consequences intact (Rung 5), reads cleanly for executives and engineers alike (Rung 6), converges a divided group and earns the buy in of the people who'll live with the loss (Rung 7), and stays an honest, auditable record a year later when the people and the context have moved on (Rung 8). Holding all of those simultaneously, rather than trading one off against another, is the synthesis.

Beyond the single doc, the master manages the body of records as an asset: sequencing the decisions in a large effort so each doc stands alone yet the set coheres, keeping the collection navigable rather than letting it become a graveyard of stale files nobody trusts. And the master holds the room in person, walking a skeptical principal or an executive through every option, every tradeoff, every accepted consequence, and the conditions that would force a revisit, under pressure, without either capitulating to the loudest voice or steamrolling legitimate dissent. The deepest judgment at this rung loops all the way back to Rung 2: knowing when the most senior move is not to write the doc at all, when the decision is reversible and uncontested and the team should just go build, and being able to say so without anyone mistaking it for laziness. The standard never changes from the one the ladder opened with: every record is held to whether it survives the twelve month review by a skeptic who wasn't in the room.

Handle: Produce a complete decision dossier for a genuinely hard, contested, consequential decision: a master grade ADR (criteria before options, three honestly weighed alternatives, painful consequences, status and date, revisit triggers), a record of how dissent was surfaced and resolved, the place it sits in a coherent set of related records, and a one page defense you could deliver aloud to a skeptical principal or executive. Then add a final paragraph naming one decision in the same effort you deliberately chose not to document, and why that was the right call.


Part 4. High Level Lesson.

Writing Design Docs & ADRs, Thinking on Paper Before You Build.

A design doc is a thinking tool before it's a communication tool. This is a ten level mini course that takes you from "writing forces precision conversation lets you skip" to producing a master grade decision dossier that converges a skeptical room and survives a twelve month audit by a stranger. Each level builds on the vocabulary of the ones below it. One standard runs through all ten, and it never changes: would this record survive a twelve month review by a skeptic who wasn't in the room when it was written?

How to use this lesson.

Read it top to bottom once, then use it as a reference during live back and forth, ask to go deeper on any level's concepts, ask for a worked example, or ask to be quizzed against the Handles. Every concept from the source ladder is here; depth is compressed evenly so the whole course fits one sitting, but nothing is dropped.

The 10 Level Map.

Level 1, Thinking on Paper.

Capability: You know a design doc is a thinking tool first, a communication tool second, you write to find flaws while they're still cheap.

Cluster: what a design doc is actually for; documentation theater; the cost of change curve; precision forcing; writing to think vs. writing to perform.

Teaching

Picture laying every part of a flat pack wardrobe on a table before you touch the glue: you notice the mismatched rails, the missing bracket, the drawer slide that blocks the shelf, all for free, because nothing is permanent yet. Writing a design doc is that table. Spoken conversation is optimized for speed and social cohesion, not precision, "we'll just put a queue in front of it" survives a hallway nod because everyone privately fills in their own mental model of "queue," and nobody's model gets checked. Prose doesn't let you off the hook. The sentence "we will add a queue between the ingestor and the processor" is not finished, it opens obligations: which technology, what schema, what happens when it fills, who owns the dead letter messages. Each obligation is a question your plan must answer before it's actually a plan.

This matters because of the cost of change curve: a flaw caught while writing costs a sentence, you delete a paragraph. The same flaw caught during implementation costs days, code, interfaces, other people's work are already coupled to it. Caught in production, it can cost an incident, a migration, a rollout plan. The curve is steep, not linear, and the design doc is the cheapest possible place on it to find out you're wrong.

The opposite of real writing is documentation theater: a doc written after the decision is already locked, to perform process compliance rather than to think. It can look identical to a working doc from across the room, same headings, same "alternatives" section, but the alternatives were never real, the risks section is reassuring, the open questions are empty, because nothing about the doc was ever going to change the outcome. The tell that separates the two is not form, it's when and why it was written. A working doc author is the document's first and most important reader, actively hunting for what doesn't fit. A theater doc author is writing for an audience to impress, so gaps become embarrassments to hide rather than findings to surface, they write around hard questions instead of into them.

The practical reflex this level installs: when an idea matters, get it onto paper, real prose, not bullet fragments, before you get it into code, and treat every "wait, what about." the prose forces as a finding, not a failure.

Prove it: Take one decision your team recently made by talking it out; write it up as a single page as if deciding it now, in present tense. At the bottom, list every "wait, what happens when." the prose exposed that the hallway conversation skipped. An empty list almost always means the decision was trivial or you didn't examine it thoroughly enough, be honest about which.

Level 2, When a Doc Earns Its Cost.

Capability: You can decide whether a decision deserves a doc at all, instead of documenting reflexively or skipping recklessly.

Cluster: doc worthiness; irreversibility (one way vs. two way door); reach/blast radius; contention; the document nothing and document everything failure modes; practice weight.

Teaching

A doc has a real, multiplied cost: your hours to write plus everyone's hours to read. Six engineers spending twenty minutes each on a doc you spent three hours writing is four plus hours of collective attention, a real expenditure charged against real work. That cost is only worth paying when the decision's own cost of being wrong, or re litigated, is higher. Three signals, any one, fired strongly enough, is sufficient, say a doc is owed:

Irreversibility, is this a one way door? Public API contracts, production schema migrations, vendor lock in, wire protocols shared across teams: hard or expensive to reverse. The check: "if we wanted to reverse this in six months, how hard would that be?" If it touches production data, breaks external interfaces, or needs multi team coordination, it's one way enough to write down, even if it feels obviously right today, because obvious in the room is not obvious in twelve months. A two way door, a feature flag, an internal refactor, is cheap to reverse and generally doesn't need a doc.

Reach (blast radius), not headcount, but the full spread of people, teams, and systems that would feel it if the decision turns out wrong, including future hires not yet in the picture. A decision four teams will integrate against has high reach even with two people in the room deciding it.

Contention, either live disagreement (reasonable people picking different answers now) or an anticipated future auditor (a new hire, a post mortem, a compliance review) who will reasonably ask "why did we do it this way?" If you can picture that specific future question and the answer isn't in the code, that's a contention signal.

Absent all three, reversible, local, uncontested, writing a doc is overkill and is its own flavor of theater. Two failure modes bracket the dial: document nothing (a team runs on tribal memory; every quarter re litigates the same argument; new hires inherit unexplained decisions) and document everything (a doc and three approvals to rename a variable; the process becomes the work; people route around it because it's faster not to). Neither extreme is a policy worth having, "always write" or "never write" is a substitute for judgment, and judgment, applied per decision, is the actual skill.

One asymmetry matters when in doubt: skipping a doc for a genuine one way door is reckless (the cost compounds for years); writing a short, unnecessary doc for a trivial decision is merely wasteful (a couple of wasted hours). When uncertain, lean toward writing something, but "something" can mean a two paragraph note, not a twenty page dossier. Don't conflate "should this be documented at all" with "does this need the full design doc treatment."

Prove it: Sort 8, 10 real recent decisions (mix of big and small) into doc worthy vs. not, naming the one deciding signal, irreversibility, reach, or contention, for each doc worthy call, specific enough that a teammate would sort them the same way.

Level 3, Context Before Solution.

Capability: You can write the half of a doc everyone skips, context, so a reader who wasn't in the room can independently arrive at a reasonable answer.

Cluster: context (pain and who, forces, current state); solution smuggling; hard constraint vs. requirement vs. preference; non goals; the independent arrival test.

Teaching

Once you've lived with a problem long enough to be designing its solution, you've absorbed context you no longer consciously carry, this is the "curse of knowledge." "The current approach doesn't scale" compresses weeks of observation into seven words that feel full to you and empty to a reader who joined three months ago, or will join three months from now. Good context is the establishing shot a film editor gives you before scene three, it slows down at the front so the reader gets their footing before the stakes matter.

Context has three parts. The problem as pain and who: what's wrong, and who is hurt by it, not "we don't have a cache" but "dashboard reads time out under peak load, and roughly a third of checkout attempts fail Friday evenings." Forces: everything pressing on the decision from outside, hard requirements, deadlines, existing systems, team reality. Current state: what's handling this today, what works, where exactly it breaks, even if the honest answer is "nothing handles this, that's the gap."

The cardinal sin is solution smuggling: framing the problem as an absent solution, "the problem is we don't have a message queue", which quietly forecloses every alternative before the options section exists. The fix: delete the technology from the sentence; whatever pain remains is the real problem. "Reads time out under peak load" leaves caching, pooling, a denormalized read model, and a queue all still on the table.

Forces divide into three flavors, and conflating them narrows your option space unnecessarily. A hard constraint is genuinely non negotiable (a regulation, a locked API contract), and for each one you call a constraint, ask "what happens if a solution violates this, is there really no path through?" If there's a path, even a costly one, it's a preference, not a constraint, and preferences should be labeled honestly so reviewers keep room to propose things you hadn't considered. A requirement is a verifiable success condition derived from the pain itself.

Non goals, explicit statements of what this decision is not trying to solve, prevent review conversation scope creep and tell the twelve month reader where the decision's reach ended, rather than leaving them to guess.

The quality check is the independent arrival test: hand your context section (and nothing past it) to someone who wasn't in the room, and ask what they'd do. If they can form a genuine opinion, even a rough one, the context is doing its job. If they can only arrive at your answer, or say they have no idea, you've either solution smuggled or left something out.

Prove it: Write the context section only, pain and who, forces/constraints, current state, for a real decision, and stop before proposing anything. Hand it to someone; if they can't form an opinion, or can only arrive at your answer, find what you smuggled or omitted and fix it.

Level 4, Options, Honestly Weighed.

Capability: You lay out real alternatives, including the one you don't like and doing nothing, and argue each one fairly enough that a reviewer can dispute a specific claim, not just your conclusion.

Cluster: ≥3 genuine options; the do nothing baseline; buys/costs/when it wins; anchoring; steelman vs. strawman; confidence labels (fact/estimate/guess); the rigged comparison tell; false trichotomy.

Teaching

A one option doc is a memo announcing a decision dressed as analysis. A rigged options section, a favorite flanked by two sacrificial alternatives, each in a sentence while the favorite gets three paragraphs, is instantly recognizable to experienced reviewers, and once caught once, they distrust every doc you write afterward. The floor is three genuine options, meaningfully different along a real axis (cost, reversibility, scope, risk), not three flavors of the same idea (a false trichotomy).

The do nothing baseline is mandatory, and argued honestly, not as a straw man. It's the honesty test for your whole problem statement: if you can't articulate what continuing costs, your Level 3 context wasn't sharp enough. Do nothing sometimes wins, low stakes problem, bad timing, stretched team, and a doc that pretends otherwise is schedule pressure wearing a document's clothes.

For every option, write three separate things: what it buys (concrete, specific, not "it's simpler," but simpler in what way, measured how); what it costs (every option has costs; an option with none was sold, not analyzed); and when it wins, the real world condition under which a reasonable, informed person would prefer it. This last one is the honesty test: if you can't answer it, either you don't understand the option well enough to reject it, or you've strawmanned it.

Anchoring is the cognitive pull of whatever's presented first, listing your favorite first, or giving it three paragraphs to everyone else's one, biases the reader before they've seen the alternatives. A good default fix: list do nothing first, since every other option then answers "what does this buy beyond doing nothing," which is the right frame anyway.

Steelmanning each rejected option, one or two honest sentences stating its strongest possible case, in the terms most favorable to it, is what separates a real comparison from advocacy. It's the opposite of a strawman (describing an option at its weakest so it's easy to dismiss). If a reviewer sees you've genuinely grappled with the strongest version of the option they favor, they either accept your conclusion with clear eyes, or they raise a specific, concrete objection instead of a vague "this feels rigged", both outcomes are good.

Finally, tag your load bearing claims, the ones that, if wrong, would flip the recommendation, as fact (established, verified), estimate (a reasoned projection a reasonable person might size differently but not wildly so), or guess (genuinely thin evidence). This false uniformity of voice ("Option B will take six weeks" reads the same whether it's a careful estimate or a shower thought) is what makes bad decisions get made with great confidence. Tagging forces you to confront your own uncertainty before a reader has to.

Prove it: Write an options section for one decision: three real alternatives including do nothing, each with buys/costs/when it wins and a one sentence steelman, every load bearing claim tagged fact/estimate/guess. A reader who disagrees with your pick should be able to point at a specific cell or claim they'd dispute, not just say "I don't buy it."

Level 5, The Decision Record (Problem / Options / Decision / Consequences).

Capability: You can write a complete, self contained ADR, context, options, decision, consequences, with status and date, that a colleague reads cold a year later and understands fully.

Cluster: the four part ADR spine; consequences as the credibility test; status lifecycle (proposed/accepted/superseded/deprecated); immutability via supersession; single purpose records.

Teaching

Think of an ADR as a receipt, not a pitch deck: what was bought, what it cost, when, and the return policy, small, dated, itemized, kept. The four part spine: Context (Level 3, the world as it was, past tense or present at the time, so the record stays evaluable even after circumstances move on); Options (Level 4, at minimum three, steelmanned, confidence labeled); Decision, the shortest section, two sentences plus a date: which option, and the one decisive factor that tipped it (if this section needs paragraphs to defend itself, the defense belongs in Options, or the process was incomplete); Consequences.

Consequences is where a record earns or loses its credibility. Most writers restate benefits in slightly different words, that's a sales pitch, not a record. Real consequences name three things honestly: the trade offs accepted (what you gave up by not choosing another option), the new problems created (decisions don't solve problems, they trade one set for a hopefully smaller set, naming this is the single highest trust move a doc author has), and ongoing obligations (work that doesn't end on decision day). A consequences section with only upsides tells every experienced reader the author was protecting the decision, not documenting it, and once caught, readers stop trusting the whole record.

Status is not cosmetic. Proposed = under review, still live for input. Accepted = decided, dated, in force, the date is part of the citation. Superseded = a newer record replaced it; the old one gets a header note pointing forward, but its text never changes. Deprecated = no longer applicable, no direct replacement, still kept for history.

Immutability via supersession is the discipline: once accepted, a record is never edited in place. If the world changes, you write a new record that supersedes the old one. The temptation to "just update it" is strong and wrong, anyone who cited the original is now silently citing something different, the people who accepted the decision under disagree and commit are owed visibility into what changed, and once one record is known to have been quietly altered, every record becomes suspect. Supersession, not editing, is what keeps a body of records trustworthy as citations.

Single purpose: one decision per record. A record deciding ten things can't be superseded cleanly (reversing one part means the whole document's status is ambiguous), can't be reviewed in one sitting, and gets cited but never actually read ("see the big Q3 doc" tells you nothing). Splitting is cheap; a record that can never be cleanly superseded is expensive forever.

Prove it: Write a complete one page ADR for a real decision using the four part spine, with status and date. The consequences section must include at least two honest downsides or newly created problems. Someone reading it cold a year from now should know what was chosen, why, what was given up, and where it sits in the timeline.

Level 6, Writing So Reviewers Can Actually Review.

Cluster: the inverted pyramid; TL;DR; numbers over adjectives; scope/non scope; open questions as asks (not musings); the reviewer ask (blocking/optional/FYI); skimmability mechanics.

Capability: You shape the document around the actual humans who must read it, so a busy reviewer gets the gist in two minutes and a careful one can go all the way down.

Teaching

A correct decision in an unreadable doc is a decision nobody checks. Borrow journalism's inverted pyramid: decision and one paragraph rationale at the very top, supporting detail layered downward, options analysis, then consequences, then implementation notes, then open questions, then appendices. The skimmer who quits after one paragraph still leaves knowing the ask; the deep reader gets it confirmed and expanded below. This inverts the natural narrative order (background becomes problem becomes options becomes conclusion), which is how you thought it through, but a terrible order for a reader forming an opinion before they hit page four already primed to disagree.

Put the decision and its rationale in a visually distinct block, a TL;DR with three to five bullets: what we decided, why, what changes, what doesn't, who acts. A good TL;DR is the full decision stated concisely, not a teaser.

Numbers over adjectives is the single most consistently violated and most damaging rule. "Slow" means different things to different readers and invites arguments that go nowhere ("I don't think it's that slow" / "well I do"). "p99 latency is 400ms against a 100ms budget" is a claim reviewers can actually check and argue productively about. If you don't have a measurement, say so with a confidence label ("roughly X, estimate based on Y"), that's honesty, not weakness.

State scope and non scope explicitly: what this decision covers, and, just as important, at least three things it deliberately does not decide, with a pointer to where those live if known. This preempts the review thread expanding into an open ended architecture session and gives the twelve month reader an unambiguous answer to "did this cover X?"

Open questions should be asks, not musings. A musing ("will this scale?") invites nothing. A real open question names a specific decision, an owner, and the consequence of not resolving it before acceptance, "we need a decision from the platform team on dead letter queue depth cap, needed before we finalize section 4's retry policy." If you can't attach an owner and a consequence, it's not an open question, move it to a risks or notes section.

The reviewer ask is the most underused move in design docs: tell each audience explicitly what you need, blocking objection (a substantive concern that must resolve before proceeding), optional opinion (welcome, non blocking), or FYI (no response needed). Without this, reviewers default to nitpicking the easy stuff (naming, formatting) while staying silent on the high stakes judgment calls they're uncertain about, which is exactly backwards from what you need.

Mechanically: headers mark seams for navigation; summary tables compress parallel comparisons; bold sparingly (the decision, the load bearing number) so it actually stands out; short paragraphs (three sentences, not six) lower the reader's activation energy to start.

Prove it: Restructure a doc you've written (or a deliberately bad wall of text one): decision and rationale at the top, scope and non scope stated, at least three adjectives replaced with numbers, open questions reframed as asks, and a reviewer ask line per audience. Test with a stopwatch: a senior reader should get the gist in under two minutes and know exactly what you want from them.

Level 7, Closing Bikeshedding and Earning Buy In.

Capability: You use the document itself to converge a divided group, not by out voting dissenters, but by earning a decision the losers can genuinely live with.

Cluster: bikeshedding/Parkinson's law of triviality; decision criteria before options; two way vs. one way door ceremony; async first review and the late dissent tax; steelmanning the opposition in doc; disagree vs. wrong; disagree and commit; the named skeptic.

Teaching

Bikeshedding (Parkinson's law of triviality): a committee waves the nuclear reactor through in eleven minutes and spends ninety minutes on the bike shed's paint color, because everyone can form an intuitive opinion about paint and few can about reactors. Design reviews do the same, the irreversible database migration gets a rubber stamp "looks fine," the config flag's name generates a forty message thread.

The root cause is the absence of explicit decision criteria, without them, the implicit criterion becomes "comfort with arguing," and easy to argue about things displace hard to evaluate ones. The written antidote is sequence: state criteria before options. Once criteria exist and are provisionally agreed, "I just prefer X" has nowhere to land, an objector must show the option fails a stated criterion, argue a criterion is wrong or mis weighted, or introduce a missed criterion. All three are productive; bare taste is not.

Calibrate ceremony to reversibility. A two way door (a flag name, a timeout value) gets a short record and a fast async sign off, elaborate deliberation here wastes everyone's time and often produces worse outcomes through over analysis. A one way door (a datastore migration, a public API retirement) earns full criteria before options deliberation, multiple reviewers, and a durable record. State the classification near the top of the doc, explicitly, this gives reviewers permission to calibrate their own scrutiny.

Async first written review beats a synchronous meeting for contested decisions because it avoids the late dissent tax: an objection raised during draft review costs hours to address; the same objection surfacing six months later, after three teams built on the decision, can cost weeks to unwind. A clear deadline plus a clear reviewer ask (Level 6) prompts objections onto a schedule where they're still cheap to fix.

The single most disarming move: steelman the strongest objection to your own recommendation, inside the doc, and answer it. Not a dismissive one liner ("some might worry about scale, but we don't expect to hit limits", that's a strawman) but the real concern, named specifically, with the conditions under which it would be decisive and why those conditions don't apply (or what the monitoring/revisit plan is if they might). This preempts "you didn't consider X" from derailing the review, the conversation shifts from "you missed something" to "your answer to X isn't satisfying because.", which is far more tractable.

Distinguish "I disagree" (a legitimate differing weighing of a genuine tradeoff, an input to weigh, not a veto) from "this is wrong" (a factual error, missed constraint, or unresolved risk, a blocking objection that must be resolved before closing). Conflating these breaks review culture: treating every preference as a blocker stalls everything; treating every factual objection as a mere preference ships broken decisions.

Earning a named skeptic, the senior engineer who keeps raising real concerns, is different from out voting them. A false consensus (larger coalition, dissenter simply outnumbered, objection never addressed) looks like agreement and isn't; it's social pressure with better branding. The real move: engage their concern on the merits in writing, and if you still disagree, explain why given the stated criteria, with a revisit trigger if their model might be right. Disagree and commit is the legitimate close for this: the dissenter's concern was genuinely engaged (not merely acknowledged), it wasn't found decisive, and they agree to support execution while their objection stays on the record, they're not asked to pretend they agreed, only to stop relitigating.

Prove it: Take a genuinely contested decision and write the doc that closes it: criteria stated before options, the strongest opposing view steelmanned and answered in doc, a clear two way/one way door classification with matching ceremony, and an explicit log of who objected and how each objection was resolved. The named skeptic, reading it, should say "I still wouldn't have chosen this, but I understand why we did, and I can live with it."

Level 8, Honest Records as Reality Shifts.

Capability: You keep the record true as the world moves, naming your own expiration conditions and superseding honestly rather than quietly rewriting history.

Cluster: revisit triggers (observable/causal/finite); honest supersession; doc reality divergence; stale records; record audits (still valid / needs superseding / safe to deprecate); sustainable (light) maintenance.

Teaching

A design doc is a photograph, not a live feed: it captured the light accurately for one moment, and nobody blames an old photo for the skyline changing. Two symmetric failure modes both destroy trust. Failure A: leave the stale doc untouched and unretired, new engineers treat it as ground truth, get confused when reality doesn't match, and start distrusting all docs. Failure B: quietly edit the old doc to match new reality, erasing the evidence it was ever different, future readers can no longer see what was actually understood at the time, and the record now lies by omission.

The forward looking half is revisit triggers: name, at writing time, the specific conditions that should reopen the decision. A good trigger is observable (two engineers can independently agree it fired, "if sustained write volume exceeds X for 30 days," not "if things feel slow"), causal (it actually breaks the reasoning the decision rests on, not just tangentially related), and finite (two or three triggers, not twelve, nobody maintains a doc with twelve). Writing triggers also makes your assumptions legible even if none ever fire, "if write volume grows" reveals you assumed a read heavy workload, which is worth knowing regardless.

The backward looking half is honest supersession: when a trigger fires, write a new record, referencing the old one by ID, stating specifically what changed in the world (dated, concrete: "write volume crossed the threshold in July; the engineer who knew Postgres left in August", not "requirements evolved," which is vague enough to have been written before anything happened), explaining why the prior reasoning no longer holds, and recording the new decision. The old record's status field updates to "Superseded by ADR N", nothing else about it changes. Preserving the wrong then corrected history isn't an embarrassment; it's evidence the team was paying attention, and it's an asset for onboarding and for avoiding the same mistake under a different label next time.

Doc reality divergence is the silent accumulation failure: one stale record goes unnoticed, then another, until a new hire acts on a wrong one, something breaks, and the discovery poisons trust in the entire archive at once, one contaminated record can contaminate all of them. This is the document nothing failure mode of Level 2, arrived at by a longer, more expensive road (you did the writing work, then skipped the cheap maintenance).

The antidote is a lightweight periodic audit: classify every record as still valid (no triggers fired, no action needed beyond confirming), needs superseding (a trigger fired or reasoning has clearly moved, assign an owner this cycle), or safe to deprecate (the system/context it governed no longer exists, archive, don't delete). This should take under an hour for twenty or thirty records; elaborate monthly review cycles get built with enthusiasm and abandoned within two sprints. The goal is not a perfectly current archive, no living system has one, it's an archive "honest enough to be worth reading."

Prove it: Take an existing record and add a revisit triggers section with at least two specific, observable conditions. Then, for a decision your team actually changed, write the superseding record, referencing the original, stating concretely what changed in the world, and explaining why the old reasoning no longer holds, without rewriting the original to hide that it was once right.

Level 9, Designing the Practice for a Team.

Capability: You install and run a documentation practice for a whole team, not just write good docs yourself, one that survives the departure of its most diligent author.

Cluster: practice weight at org scale (size/turnover, risk/reversibility, audit obligations); durability (in repo vs. wiki, numbering/indexing, sign off tiers); the async first review ritual; teaching the Level 1 reflex and Level 2 gate; diagnosing broken doc cultures; lightweight tooling; bus factor.

Teaching

A documentation practice is plumbing, invisible when it works, catastrophic when it fails silently (a pipe corrodes, or the one person who knew where the shutoff valve was leaves). Making a whole team write good docs reliably, consistently, even when nobody's watching, is a systems design problem distinct from writing one good doc yourself.

Set the practice weight dial deliberately from three honest variables: size and turnover (a small stable team shares context verbally efficiently; a large or fast churning one loses context fast, the half life of verbal context is short, so bigger/churnier pushes the dial toward more formal); risk and reversibility (what's the blast radius of a wrong decision, a rollback in an hour, or a regulatory consequence for years?); and audit/accountability obligations (regulators, contractual change management requirements, internal compliance, these aren't optional inputs, they partly set the dial for you). Then defend the setting in writing: "we require an ADR for decisions hard to reverse, crossing team boundaries, or changing a security/data boundary" is a real, defensible policy; "write docs when you feel like it" is an aspiration, not a practice.

Durability means designing for the median engineer with zero institutional memory of why the practice exists, because the single most common failure is bus factor collapse, one person owns the whole practice and it evaporates when they leave. Store ADRs in repo, next to the code, versioned with it, a new engineer cloning the repo gets the decision history for free, with none of a wiki's drift, expired logins, or orphaned pages. Reserve wikis for cross cutting overviews that genuinely span repositories. Use simple sequential numbering (ADR 001, ADR 002) and maintain a flat index (number, title, status, date) as a mechanical step of creating each record, not an afterthought. Define sign off tiers explicitly, not every doc needs every senior person's blessing; a minor internal schema tweak needs one knowledgeable reviewer, a cross team auth boundary change needs both leads, and be clear that sign off means "I read this, the problem's correctly framed, the options are fair, I have no blocking objection," not "I love it."

The review ritual is the hardest part. Async first written review is the default, not an option: a doc goes out with a defined window (three to five business days is typical); reviewers leave written, inline comments; the author responds in writing. This gives quiet engineers equal standing with loud ones and creates a searchable record. Only if unresolved blocking objections remain after the window do you schedule a short, time boxed meeting whose sole purpose is that specific disagreement, never a general "let's hop on a call to discuss the doc" with nobody having pre read, which just rebuilds the hallway conversation with worse acoustics and zero written trace.

For the practice to survive turnover, two reflexes must be widespread, not senior only: the writing reflex (Level 1, write to think when a decision is consequential) and the gate (Level 2, ask whether it's even doc worthy before writing). Teach both explicitly during onboarding, not just via a link in a stack of docs.

Diagnosing broken doc cultures, treat the symptom, don't add generic process:
Nobody reads them becomes a visibility/timing problem; link every non trivial PR to its ADR, put the index in the README, fix surface area, not volume.
Everybody rubber stamps becomes a review ask problem; sharpen the per reviewer ask (Level 6), shrink the true blocking reviewer list, don't add more reviewers, that makes it worse.
The template has metastasized into a twelve section form becomes process weight creep from accumulated one off additions; cut back to the median decision minimum, move exceptional sections into a separate specialized template.

Lightweight tooling is genuinely sufficient: a templates directory under version control, a flat human maintained index file, and PR based review (the PR is the review object, its merge is the sign off). Acquiring a dedicated documentation platform before the practice itself is functional is a displacement behavior.

Prove it: Write a one to two page "how we do design docs and ADRs here" guide for a specific team: the weight setting with its justification, where records live and how they're numbered, the review ritual (async first, meeting only for real disagreement) with sign off rules, and a when to write/when not to section. A new hire should be able to read it and participate correctly in their first week, and you should be able to name which broken culture symptom this design specifically prevents.

Level 10, The Doc That Holds the Room and the Year.

Capability: Synthesis, a single document, or dossier, that does every job from Levels 1, 8 simultaneously, under the conditions where each is hardest, and holds up when walked aloud to a skeptical room.

Cluster: the synthesis problem (jobs pulling against each other); the decision dossier (master ADR + dissent resolution record + placement in the record set + spoken defense); managing a body of records (navigability vs. the graveyard); holding the room in person; the deepest judgment, knowing when not to write; the twelve month standard.

Teaching

Think of a stone arch: every stone under compression, pushing its neighbors, remove the keystone and the whole thing collapses, not because it's the heaviest stone but because it's the one holding every other force in equilibrium at once. A master grade doc is the keystone. Each earlier level trained one discrete skill, learnable in isolation with unlimited revision time. The mastery here isn't a new eleventh skill, it's holding all nine simultaneously, because they actively pull against each other: making a doc readable for an executive (Level 6) tempts you to smooth over the painful specificity that makes consequences honest (Level 5); converging a divided room (Level 7) tempts you to shade the options so your favorite looks better, which breaks honest weighing (Level 4); keeping a record immutable (Level 8) means you can't fix embarrassing parts later, so you'd better get them right the first time, under pressure, in a contested room.

At this level the output is a decision dossier, not a single document: the core master ADR (context, criteria before options, ≥3 steelmanned options, decision with status/date, honest consequences, named revisit triggers); a dissent resolution record, not a sanitized summary, but a table naming each blocking objector, their objection in its steelmanned strongest form, what accommodation was offered, and the resolution (disagree and commit / changed the decision / unresolved); a placement record showing where this decision sits among related ones (what it depends on, what it constrains); and a spoken defense outline, a one page skeleton you could walk a skeptical principal through in about fifteen minutes, from memory, no slides.

Managing a body of records is architecture, not a pile: a single dossier is a stone, a coherent set is a cathedral, and the failure mode is the graveyard, individually fine records that have lost their relationship to each other, some superseded in practice but not in status, a new reader forced to reconstruct logic across thirty files. The antidote is navigability: a lightweight maintained index in decision order, superseded records clearly marked and linked forward, explicit "depends on / constrains" relationships written into each record. Budget the five minutes of index maintenance every time, it's the difference between load bearing architecture and vines.

Holding the room in person is qualitatively different from async approval, because a skeptical principal sitting across from you can challenge the framing, the criteria, or claim a fatal flaw live. Three things must work together: the doc must be unimpeachable on the facts (one inflated claim or softened consequence and a sharp skeptic dismisses the whole thing); you must be able to walk it out loud from memory, in sequence, in about fifteen minutes, if you need the slides to hold the narrative, the logic wasn't load bearing enough; and you must distinguish, live, a legitimate blocking objection (introduces real new information or a missed constraint, engage it fully, sometimes it changes the decision, that's the process working) from a preference dressed as an objection (held for ego, history, or aesthetics, and failing the criteria the room already agreed to), naming that distinction clearly, without embarrassing the objector, often does more work than any counter argument. Appeal to the criteria, not to your own authority or tenure, "the VP approved this" is not a response to a substantive objection.

The rarest and deepest judgment is knowing when not to write at all. Apply Level 2's test explicitly: a two way door, small blast radius, no genuine contention, writing a full ADR here is documentation theater, consuming attention and adding noise without signal. The senior move is naming this choice out loud ("this doesn't warrant a formal record, here's the lightweight note instead, here's the threshold that would flip my judgment"), visible judgment reads as maturity; invisible omission reads as laziness. A master dossier includes a deliberate omission paragraph: one decision from the same effort you chose not to formally document, the criteria (irreversibility/reach/contention) that made it undocumented worthy, the lightweight record left instead, and the threshold that would change the call.

Every level has pointed at one constant: the twelve month standard. A skeptic with no memory of the room, no investment in the outcome, reading a year later when some estimates turned out wrong and the rejected option looks better in hindsight, asks only: was this a reasonable decision, given what was known? It survives if context was honest, options were genuinely weighed, consequences were acknowledged including the painful ones, dissent was recorded rather than erased, and revisit triggers were specific rather than vague. It fails if any of those were faked. That standard doesn't get bigger at Level 10, what changes is that you're holding it simultaneously with eight other jobs, under real pressure, without letting any one of them erode the honesty that makes the record worth reading at all.

Prove it: Produce a complete decision dossier for a genuinely hard, contested, consequential decision: a master grade ADR (criteria before options, three honestly weighed alternatives, painful consequences, status/date, revisit triggers), a dissent resolution record, its place in a coherent set of related records, and a one page spoken defense. Add a final paragraph naming one decision from the same effort you deliberately chose not to document, and why that was the right call.

Glossary.
ADR (Architecture Decision Record): A short, single purpose document recording one significant decision, context, options, decision, consequences. Small, immutable once accepted, superseded rather than edited.
Anchoring: The first option/framing presented pulls all subsequent discussion toward it, a rigged comparison risk when the favorite is listed first or in more detail.
Async first review: Written feedback as the primary review channel, before any synchronous meeting; scales to distributed teams, creates a searchable record, and produces better input because reviewers think before responding.
Audit (of records): A periodic check, often 6, 12 months out, of whether a record still reflects reality; classifies each as still valid, needs superseding, or safe to deprecate.
Bikeshedding (Parkinson's law of triviality): Groups spend disproportionate time on low stakes, easy to argue details while glossing over high stakes ones that are harder to evaluate.
Blast radius: The scope of harm if a decision is wrong, how many systems, teams, or people are affected. Larger blast radius justifies more documentation/review.
Blocking objection: A substantive concern that must be resolved before a decision proceeds, distinct from a preference or optional opinion.
Bus factor: The number of people who'd need to leave before a team loses critical knowledge. A written record raises it by making context available to anyone.
Buy in: Stakeholders understanding a decision well enough to support (or not obstruct) it, doesn't require agreement, requires that dissent was heard and fairly considered.
Confidence label (fact/estimate/guess): A tag on a claim signaling how certain the author is, so reviewers can focus scrutiny where it matters.
Consequences: The ADR section stating what a decision produces, benefits, costs, risks, follow on work, honestly, not just the upsides.
Contention: The degree reasonable people disagree about a decision, or the degree a future auditor would ask "why." A strong signal a doc is owed.
Context: The background a reader needs before evaluating a decision, pain, forces, constraints, current state, written before any solution appears.
Cost of change curve: The steep rise in the cost of fixing a flaw the later it's caught, cheap on paper, expensive in production.
Current state: How things work today, before the proposed change, grounds the proposal in reality rather than a reverse engineered baseline.
Decision criteria: The values/tradeoffs a good option must satisfy, written down before options are evaluated, so evaluation is principled rather than post hoc.
Decision dossier: A richer bundle, context, options, criteria, decision, consequences, dissent record, placement, spoken defense, appropriate for high stakes decisions.
Deprecation: Formal notice that a decision/record is no longer recommended, though not directly replaced; kept, not deleted.
Design doc: A written artifact recording a problem, options, and chosen approach, ranges from a one page ADR to a multi section dossier.
Disagree and commit: A dissenter, having been genuinely heard and engaged, agrees to support execution fully while their objection stays on record.
Doc reality divergence: The record no longer matches what was actually built or decided, the primary way documentation erodes trust.
Doc worthiness: Whether a decision justifies the cost of a formal record, driven by irreversibility, reach, or contention.
Documentation theater: Writing to signal process compliance rather than to think, worse than no docs, because it creates false confidence.
Do nothing baseline: The option of making no change, mandatory in an honest options section; forces the real cost of inaction into view.
Forces: The pressures, constraints, and goals acting on a decision from outside, named in context so reviewers understand why obvious solutions may already be ruled out.
FYI feedback: A reviewer signal that no blocking action is needed, prevents manufactured objections.
Hard constraint: A non negotiable requirement (regulatory, contractual, physical), as opposed to a preference.
Holding the room: Maintaining a skeptical senior audience's trust and engagement long enough to converge on a decision, in person, under pressure.
Immutability: An accepted ADR is not edited after the fact; changes come via a new, superseding record.
Independent arrival test: Could a thoughtful person read only your context section and arrive at a reasonable option on their own? If not, context is incomplete or rigged.
Inverted pyramid: Most important information (the decision) first, supporting detail layered downward, serves skimmers and deep readers with the same document.
Living document: A doc meant to be continuously updated, appropriate during drafting, explicitly not how accepted ADRs work (those get superseded, not edited).
Non goal / non scope: An explicit statement of what a decision is not trying to address, bounds review and signals deliberate deferral.
One way door: A decision difficult or expensive to reverse, justifies heavier documentation and review.
Open question (as ask): A specific, answerable question with a named owner and a stated consequence for not resolving it, distinct from a vague musing.
Optional opinion: Substantive but non blocking reviewer feedback the author may accept or reject.
Option: A genuinely different candidate approach, steelmanned, not staged to lose.
Practice weight (process weight): The overhead a documentation practice imposes, calibrated to team size, risk, and turnover.
Preference: Something the team cares about but could trade away, as distinct from a requirement or hard constraint.
Proposed/accepted/superseded status: The three canonical ADR lifecycle states, letting a corpus read as a coherent, time ordered history.
Reach: The number of teams/systems/people affected by a decision, measured as blast radius, not headcount.
Requirement: Something a solution must satisfy, verifiable, distinct from a preference.
Revisit trigger: A named, observable, causal condition that should prompt reopening a decision, the primary defense against a decision quietly going stale.
Rubber stamping: Approving without genuine scrutiny, the organizational sibling of documentation theater.
Scope: The explicit boundary of what a decision covers, preventing indefinite conversation expansion.
Sign off: Formal approval signaling "I read this and have no blocking objection", not enthusiastic endorsement.
Single purpose record: An ADR capturing exactly one decision, supersedes cleanly, reviews in one sitting, cites precisely.
Skimmability: A document's ability to convey its structure and conclusions to a reader who reads only headers, bold text, and opening sentences.
Solution smuggling: Framing the problem statement as an absent solution, which forecloses alternatives before they're considered.
Stale record: A record that no longer matches reality but hasn't been superseded or deprecated, actively misleading.
Status (of a record): The lifecycle field that turns a folder of docs into a navigable, trustworthy history.
Steelman: The strongest, most charitable version of an argument or option, the opposite of a strawman.
Strawman: A deliberately weak version of an argument, set up to be dismissed easily, destroys trust once caught.
Supersession: Replacing an ADR with a new one that references it, rather than editing it, preserves the true history of reasoning.
Template metastasis: A template growing so many sections that authors fill them mechanically rather than thoughtfully.
TL;DR: A short, complete in itself summary at the top of a document for readers who won't read further.
Twelve month review: The standard test, would a skeptic, reading a record a year later with no memory of the room, judge it as a reasonable decision honestly made?
Two way door: A decision cheap to reverse, justifies lighter documentation and faster process.


Part 5. Thinking On Paper.

L01, Thinking on Paper.
Writing is the cheapest debugger you have: a design doc finds the flaws in your plan while they are still a deletable sentence, not a deployed system.

Tier: Beginner Lesson handle: A one page write up of a decision your team made by talking, plus a list of every question the prose exposed that the conversation skipped.

Intuition.

Imagine you are building a model of a complicated piece of furniture, a wardrobe with sliding doors, adjustable shelves, and a hidden drawer, from a bag of parts. Before you open the glue, you lay every piece out on a big table. You hold the left rail next to the right rail and notice they are mirror images, not identical. You line up the shelf brackets and see you have seven when the design calls for eight. You test fit the drawer slide and realize it blocks the lower shelf if the shelf sits at standard height. None of these discoveries cost you anything, you have not committed a single drop of glue. The table gave you a low stakes arena to find the fit problems before they became permanent problems.

Writing a design doc is that tabletop. The act of laying your plan out in full sentences, not bullet fragments, not a verbal sketch, but actual prose that has to parse, forces you to hold the parts next to each other in a way that a twenty minute hallway chat never does. The conversation felt complete because everyone nodded at the right moments and nobody had to name the thing precisely. The prose does not let you off that easily. It insists: what exactly is the queue? What does it buy you? What happens when it fills? What is the retry behavior? Who owns the dead letter messages? Each of those questions is a part you have to pick up and examine, and some of them will not fit the way you thought they did.

This is the core reflex the entire guide rests on: a design doc is a thinking tool first and a communication tool second. You write it before you build, not to produce an artifact, but to find the things that are wrong with your plan while the cost of finding them is still essentially zero.

What's actually happening.

Conversation is low resolution by design.

Spoken conversation is optimized for speed and social cohesion, not precision. When you say "we'll add a queue between the ingestor and the processor," everyone in the room maps that onto their own mental model of what a queue is, how big it is, what the consumer behavior looks like, and what happens under load. If those mental models differ, and they almost always differ in at least one important dimension, nobody notices, because nobody had to make their model explicit. The nods are agreement on the high level shape, not on the details. The details are where systems fail.

This is not a failure of intelligence or care. It is just how spoken language works. Ambiguity is the grease that makes conversation flow. "We'll cache that" is a fine thing to say in a meeting. It is a catastrophic thing to leave unresolved in a system that handles payment data.

Prose has obligations that conversation doesn't.

When you write "we will add a queue between the ingestor and the processor," the sentence is not done. A reader who knows nothing else about your system will ask: which queue technology? what are the message schemas? what is the consumer group strategy? what happens when the consumer falls behind? what is the maximum queue depth before we shed load? The sentence opened obligations it has not yet met.

This is not a bug in prose, it is the feature. Each obligation the sentence opens is a question your plan must answer before it is actually a plan. Some of those questions have obvious answers you can state in one line. Some of them reveal that you assumed something that was never actually decided. Some of them expose a genuine tradeoff that the hallway chat glossed over because stopping to discuss it would have made the conversation awkward.

The point is that you would rather surface those questions now, on paper, than later, in a code review where the structural decision is already baked into three services, or, much worse, in an on call incident at 2 a.m. where the queue you never sized is full and nothing is moving.

The cost of change curve.

There is a rough but reliable relationship between how late in the lifecycle you discover a flaw and how much it costs to fix it. The curve is not linear, it is closer to exponential, or at least steeply stepped.

A flaw discovered while writing the plan costs a sentence. You delete the paragraph, reconsider the approach, rewrite it. No code changes hands. No one is blocked. The total cost is the time it took you to notice and revise, plus perhaps a short conversation with a colleague.

The same flaw discovered during implementation costs more. You have scaffolding up. You may have built a service boundary around the wrong abstraction, committed to an interface that other engineers are already writing against, or picked a data model that does not actually accommodate the edge case you just ran into. Fixing it means backing out work, possibly coordinating with other people whose work is now coupled to the decision that turned out to be wrong. The cost is measured in hours or days, not minutes.

The same flaw discovered in production costs more still. Now there is live traffic to protect, possibly live data that was written under the wrong assumption. A fix requires a rollout plan, possibly a migration, possibly a communication to users or stakeholders. If it is a serious enough flaw, a data loss scenario, a security gap, a capacity assumption that did not survive contact with real load, the cost can be enormous.

The design doc is the cheapest possible place to find the flaw. This is not a philosophical claim about documentation being virtuous. It is a purely practical claim about when in the lifecycle it is cheapest to find things that are wrong with your plan.

Each stage of discovery is meaningfully more expensive than the last, the curve is steeply stepped, not flat.

The spectrum: working doc vs. documentation theater.

It is important to be precise about what makes a design doc useful, because there is a failure mode that looks exactly like a design doc but provides none of the benefit. That failure mode is documentation theater.

Documentation theater is a document written after the decision is already made, for the purpose of demonstrating that a process was followed. It has all the sections a design doc should have. It may be quite long. But because it was written after the decision, the author was not using it to think, they were using it to perform. The alternatives section lists two options that were never seriously considered alongside the option that was already chosen. The risks section is reassuring. The open questions section is empty. The document was never going to change anything, because everything was already decided when the first word was typed.

The same artifact, a markdown file with headings, alternatives, and a recommendation, can be either a working doc or documentation theater. The difference is entirely in when and why it was written. A working doc is written before the decision is locked, while uncertainty is still real and questions are still open, by someone who is genuinely using the act of writing to clarify their own thinking. Documentation theater is written after the decision, to satisfy a requirement or protect the author, by someone who already knows what the document will say.

Same headings, same shape, the difference is entirely whether the writing happened before or after the decision was locked.

This distinction matters because documentation theater is not just useless, it is actively costly. It takes time to write and time to read. It trains reviewers to skim because they learn that the "alternatives" section never contains genuine alternatives. It gives the appearance of rigor while providing none of the substance. Over time, a culture of documentation theater produces a large corpus of records that nobody trusts, because everyone knows the records describe the world as the author wished it had been deliberated, not as it actually was.

The goal of this lesson, and this guide, is to help you write working docs, not theater.

Why writing to think beats writing to perform.

When you write to think, you are the first and most important reader of the document. You are not trying to persuade anyone yet. You are trying to find out whether your plan actually holds together. This means you are actively looking for the parts that do not fit, the assumptions you cannot defend, the questions you do not have answers to. You want to find the problems, because finding them on paper is cheap.

When you write to perform, you are writing for an audience you want to impress or satisfy. This flips the incentive. Now the gaps in your plan are embarrassments to hide rather than findings to surface. You write around the hard questions instead of into them. You present the decision as more certain than it was. You make the alternatives look weaker than they were.

The practical tell is what you do when the prose exposes a genuine uncertainty. A working doc author stops, notes the uncertainty explicitly, "open question: we have not decided whether to use a pull or push consumer model; this matters because.", and either resolves it or flags it for review. A theater doc author writes through the uncertainty, presenting a veneer of confidence that the underlying plan does not support.

The list of questions the prose exposed is not a sign that your thinking was sloppy. It is the entire point of the exercise. A plan that produced no open questions during the writing process was almost certainly not examined thoroughly enough.

The workflow (copy this).

This workflow is designed for the lesson's handle: taking a decision your team already made by talking and writing it up as if you were deciding now. The purpose is to train the reflex of noticing what the prose forces you to name that the conversation left implicit.

Step 1: Pick the decision.
Choose a recent decision, made in the last week or two, that your team reached through conversation rather than a written doc. It should be consequential enough that it involved at least two people and some back and forth, but small enough that you can describe the outcome in a paragraph. A good example: "we decided to add a caching layer in front of the user profile service." A less useful example: "we decided to use tabs instead of spaces" (too trivial) or "we decided to rewrite the entire backend" (too large for a first practice).

Step 2: Write the decision as if you are deciding now.
Open a blank document. Write in present tense, as if the decision has not yet been made. Write the problem first, what is the pain, who feels it, what does the current state cost? Then write the proposed approach, what will you do, at a high level, and why? Do not look at your notes or Slack history yet. Write from your mental model of the decision.

Step 3: Watch for the "wait, what about." moments.
As you write, you will hit sentences that force a choice you did not consciously make. "We will add a caching layer", what layer? In front of the database? In front of the service? Both? With what TTL? Invalidation strategy? Every time you hit one of these, do not skip over it. Either answer it in the prose ("we will add an in memory cache at the service layer with a 60 second TTL and cache aside invalidation") or note it explicitly as an open question.

Step 4: Log the questions the writing exposed.
Keep a running list at the bottom of the document. Every time the prose forces a question you cannot answer, or reveals an assumption you made that might not be true, add it to the list. Don't judge the questions as they arrive. Just collect them.

Step 5: Compare to what actually happened.
Now look at your notes, the Slack thread, the pull request description, whatever record exists of how the decision was actually made. For each question your writing exposed: was it addressed somewhere? Was it never addressed? Was it addressed by someone who made a unilateral call without the rest of the team knowing? This comparison is informative in its own right, it shows you where the conversation was thorough and where it relied on implicit agreement.

Step 6: Reflect on the cost.
For each open question your writing exposed that was never addressed in the actual decision: what would it cost if that question turns out to matter? Some will be trivial. Some will be non trivial. The purpose of this step is not to reopen the decision, it is to calibrate your intuition about what the writing found.

Steps 3 and 4 are where the exercise earns its keep, everything before and after is setup and reflection.

Produce the artifact.

The artifact for this lesson is a minimal one pager. Use this template as a starting point. The goal is not to fill every field exhaustively, the goal is to write enough that the prose starts forcing questions, and to capture those questions in the footer.

A few notes on using this template:

The "questions" footer is the most important section. It is the proof that you were writing to think rather than to perform. A working doc with five real open questions is more valuable than a polished document with none.

Resist the urge to answer all the questions before finishing. Part of the exercise is sitting with the incompleteness. The questions you cannot answer are the places where the plan is actually incomplete, that is information worth having.

Length is not a proxy for quality. A one pager that surfaced four genuine open questions is better than four pages that surfaced none. The goal is precision, not volume.

Pitfalls.

Pitfall 1: Writing after deciding
This is the documentation theater trap. You already know what the decision is, so the writing feels pointless, you are just transcribing what your brain already concluded. The prose will not expose questions because you unconsciously write around them to avoid reopening a settled matter.
The tell: The "questions exposed" footer is empty, or the alternatives section contains options that were never seriously considered.
Fix: Notice when you are writing in past tense about a decision ("we decided to.") rather than present tense about a choice ("we need to decide."). If the decision is already made, the most you can do is the Rung 1 exercise: write it up retrospectively and at least let the prose audit the decision for gaps.

Pitfall 2: Restating the code instead of capturing the decision
Once implementation is underway, it is tempting to describe the implementation in the doc, the class names, the interface signatures, the sequence of API calls. This is not a design doc; it is a code summary. Code summaries go stale immediately and provide no thinking value.
The tell: The doc contains specific function names, variable names, or code snippets. It describes what the system does, not why it was built that way.
Fix: Ask yourself: "If we threw away all the code and started over, would this document help us make the same decisions?" If no, you are describing implementation, not capturing a decision.

Pitfall 3: Gold plating a trivial decision
Not every decision earns a written doc. If you spend two hours writing a design doc for a decision that could have been an emoji reaction in Slack, you have created process overhead without commensurate value, and you have trained your team to distrust docs as a bureaucratic burden.
The tell: The decision is reversible in an afternoon with no downstream impact. The document is longer than the implementation would be. Nobody will read it.
Fix: Ask: "If this turns out to be wrong, how hard is it to undo?" If the answer is "trivially easy," the decision probably does not need a doc. Rung 2 of this guide goes deep on this calibration.

Pitfall 4: Confusing length with rigor
A long document feels thorough. It is often not. Length is easy to produce; precision is hard. A five page doc full of hedged generalities has done less thinking than a one page doc with three specific, honest claims and two named open questions.
The tell: You read it and feel informed but cannot answer a specific question about the decision, what exactly will be built, what constraint is it working within, what would make it wrong.
Fix: After writing, ask: "Can a new engineer on this team read this and make a downstream decision without coming back to ask me questions?" If no, the doc is not yet precise enough, and adding more words is not the fix.

Pitfall 5: Treating the doc as a deliverable rather than a tool
Some engineers, once they learn that design docs are expected, start writing them for the wrong reason: to show they did the process, not to do the thinking. The doc becomes a deliverable, something to check off, rather than a tool. This is documentation theater by another route.
The tell: You feel relief when the doc is "done" rather than when the decision is clear. You measure your work by the existence of the document rather than by what you learned from writing it.
Fix: The question to ask is not "did I write the doc?" but "did writing it change what I think, surface a question I did not have before, or reveal a flaw in the plan?" If the answer is no, you were performing, not thinking.

Pitfall 6: Leaving the "questions exposed" section empty out of embarrassment
Open questions feel like admissions of incompleteness. Some people clean them up before sharing the doc because they do not want to look like they did not think it through.
The tell: The final version of the doc has no open questions, but when you read it honestly, you know there were things you glossed over.
Fix: Reframe open questions as a sign of rigor, not sloppiness. An engineer who writes five honest open questions has done more thinking than one who wrote zero, they just found more of the incomplete parts. Surface the questions. That is the point.

Terms used.
Design doc: A written record of a decision or plan, produced before or during implementation, used to force precision, surface questions, and communicate intent to stakeholders. In this lesson, it is treated primarily as a thinking tool, the communication value is secondary.
Documentation theater: A document that has the form of a working doc but none of the function, written after the decision is already made, for the purpose of demonstrating that a process was followed rather than to genuinely examine the plan. The alternatives are not real; the risks are reassuring; the open questions are absent.
Cost of change curve: The relationship between how late in the lifecycle a flaw is discovered and how much it costs to fix. A flaw found on paper costs a sentence. The same flaw found during implementation costs hours or days. Found in production, it can cost incidents, migrations, and downstream coordination. The curve is not linear, each stage is meaningfully more expensive than the last.
Precision forcing: The property of writing, as opposed to conversation, that requires the author to name things explicitly, resolve ambiguities, and follow chains of implication to their conclusions. Conversation can proceed on shared nods; prose must be parseable by a reader who holds no shared context with the author.

Going deeper.

You can now write to think, you have the reflex. The next question the guide asks is: which decisions are even worth writing about?

Not every choice earns a doc. Writing takes time; reading takes time. A practice of documenting everything produces a corpus nobody trusts and a process nobody respects. A practice of documenting nothing means decisions are made in hallway conversations that leave no trace, cannot be revisited, and cannot inform the person who joins the team six months from now.

Rung 2, When a Doc Earns Its Cost, gives you the calibration tool: a small set of questions about irreversibility, reach, and contention that help you decide quickly whether a decision is worth the overhead of a written doc. Once you have both the writing reflex (Rung 1) and the triage reflex (Rung 2), you have the foundation the rest of the guide builds on.

Before moving to Rung 2, one practice worth doing once: take the one pager you produced for this lesson's handle and share it with whoever was in the original hallway conversation. Walk through the "questions exposed" list together. Notice which questions they find obvious (you have an answer, you just did not know it was a question) and which they find genuinely open (nobody had an answer). That conversation, the one the doc made possible, is the working doc paying its dividend.


Part 6. When A Doc Earns Its Cost.

L02, When a Doc Earns Its Cost.
The best design doc is sometimes the one you decided not to write: before you open a blank document, ask whether this decision is worth the multiplied cost of writing and reading it, and let three signals answer honestly.

Tier: Beginner Lesson handle: A sort of 8, 10 real recent decisions into doc worthy vs not, each tagged with the one signal, irreversibility, reach, or contention, that decided it.

Intuition.

Think about a meeting. Not a good meeting, just a meeting. Someone schedules it, twelve people accept, calendars fill up, and everyone shows up somewhat prepared and somewhat not. The meeting takes an hour. That is not one hour spent. That is twelve hours of human attention consumed, plus the switching cost of everyone coming in and out of flow. A meeting has to clear a bar proportional to what it costs, and that bar scales with the headcount in the room.

A design doc is the same arithmetic, but the denominator is hidden. When you write a doc, you see the cost to you: the hour or three you spend drafting, revising, cleaning up. What you do not see as vividly is the cost to everyone who reads it. If six engineers read a two thousand word doc, each spending twenty minutes, you have spent two hours of your time to consume two hours of theirs. The doc cost four hours total, minimum. A longer doc read by a larger audience over multiple review cycles can easily cost twenty or thirty hours of collective attention. That is a real expenditure. It comes out of real work.

This does not mean do not write docs. It means a doc must clear a bar, and the bar is this: the cost of writing and reading it must be less than the cost of not writing it. The cost of not writing it is some mixture of: making the wrong decision silently, re litigating the same argument every few months, new team members inheriting a choice with no explanation of why it was made, or a future incident revealing that nobody knew a constraint existed. Those costs are also real. They are just quieter and more diffuse, which makes them easy to undercount.

The skill this lesson teaches is that gating decision, the moment before you open a new doc where you ask: does this decision actually owe us a document? Three signals tell you yes. Several signals tell you no. And two failure modes bracket the dial.

What's Actually Happening.

The core tradeoff.

Every documentation decision is a bet. You are betting that the future costs of not having a record, rediscovery, miscommunication, lost context, repeated argument, will exceed the present and future costs of creating and maintaining one. This is a genuine tradeoff, not a question with an obvious answer. Getting it right means developing an instinct for when documentation pays and when it is expensive theater.

The costs of writing a doc are front loaded and visible:
Your time drafting
Reviewer time reading and commenting
Time in review sync or async comment threads
Ongoing cost of keeping it from going stale

The costs of not writing a doc are back loaded and invisible until they land:
Engineers re derive the same constraints when they revisit the area
A new hire makes a decision that contradicts an old one, triggering an incident that nobody can fully explain because nobody remembered the original reasoning
Two teams disagree about an interface contract that was "obviously" agreed verbally somewhere, sometime, by someone who may or may not still be at the company
A post mortem surfaces a constraint nobody knew, and the implicit question in the room is "why didn't anyone write this down"

Neither side of the ledger is fake. The question is which side is larger, for this specific decision, right now.

The three signals that say "this doc is owed".

These three signals are not a checklist where all three must be true. Any one of them, if strong enough, is sufficient to tip the balance toward documentation.

Signal 1: Irreversibility (the one way door)

Some decisions can be revisited cheaply. You pick a variable name, you change it later in an afternoon. You choose an internal folder structure, you move files, you update imports, done. These decisions are two way doors: you can walk back through them without serious pain.

Other decisions are one way doors. Once you have shipped a public API contract and external consumers have integrated against it, changing the signature breaks them. Once you have migrated a production database from one schema to another, rolling back is a multi step, risky, potentially data lossy operation. Once you have chosen a third party vendor and built a significant system on their primitives, switching costs are enormous. Once you have committed to a particular wire protocol between distributed services, changing it requires coordinating deployments across many teams simultaneously.

One way doors earn a doc even when the decision feels obvious and uncontested right now. The problem is not whether the decision is clear today. The problem is that in twelve months, when someone asks "why did we choose this," or when a new constraint makes you wonder if you can revisit it, the absence of a record forces expensive archaeology, reading old code, pulling Slack threads, hunting down the three people who might remember the conversation. That archaeology costs more than the doc would have. And sometimes the archaeology fails: the original reasoning is simply lost, and you are left either trusting an undocumented choice or re deciding it with incomplete information.

A useful mental check: "If we wanted to reverse this in six months, how hard would that be?" If the honest answer involves coordinating more than one team, touching production data, breaking external interfaces, or requiring a multi week migration project, the door is one way enough to warrant a record.

Signal 2: Reach (blast radius)

Reach is about how many people or systems are affected by this decision, not as a headcount but as a blast radius. A decision that touches only your own code, that no other team depends on, that no external surface is affected by, that decision has low reach. A decision that determines how an API contract is shaped, and that three other teams will build integrations against, has high reach even if only two engineers are in the room when it is made.

Blast radius is the right frame because it captures something headcount misses: the severity and spread of the impact, not just the count of people. A decision affecting one team of forty people all working on the same surface might be local. A decision affecting four teams of five people each, all integrating against the same interface from different directions, has higher reach even though fewer people are involved.

Reach also includes temporal blast radius: decisions that will shape the work of people who are not yet hired, not yet on the project, not yet aware that this decision exists. If you are making a foundational architecture choice today that every engineer who joins the project for the next three years will inherit, that decision has enormous reach even if only two people are making it.

The reach signal says: when a decision's blast radius extends meaningfully beyond the people in the room making it, a doc closes the information gap between the people who decided and the people who will live with it.

Signal 3: Contention (live disagreement or future auditor)

Contention comes in two flavors, both of which earn a doc.

The first is live contention: there is actual disagreement in the room. Two reasonable engineers hold different views on the right approach, and both views have merit. When you make a decision under live contention without a doc, the minority position often resurfaces: the dissenting engineer mentions it again three months later, a new team member independently arrives at the same dissenting view and raises it as if it is fresh, or an incident prompts a post mortem where someone says "we should have done it the other way." Without a record of why you chose what you chose and what the trade was, you are relitigating the argument from scratch every time it resurfaces. A doc converts the disagreement from a recurring argument into a settled record with a return address.

The second flavor is anticipated contention from a future auditor. Even if everyone in the room is aligned today, some decisions will attract "why did we do it this way?" scrutiny in the future, from a new engineer, a post mortem reviewer, a compliance audit, a technical lead joining later, or your future self. These are decisions where the reasoning is non obvious, where the constraints that drove the choice are not self evident from the code, where someone looking at the outcome without context would reasonably wonder why the apparently worse option was taken.

If you can imagine a specific future question, "why do we not use X for this?", "why did we pick this vendor over the obvious alternative?", "why is this service responsible for that concern?", and the answer requires knowing context that is not in the code, that is a contention signal. The future auditor is real; the cost of not having a record is real; a doc prevents that cost.

Any one of the three signals firing strongly is enough to tip the decision toward writing something down.

The signals that say "this is overkill".

The absence of the three signals above is the primary indicator that documentation is overkill. If a decision is:
Reversible: changing it later costs an hour or a day, not a week or a migration project
Local: only your team or your service is affected, with no external integration points or dependencies
Uncontested: everyone agrees, the reasoning is obvious from the code or context, and no future auditor would be confused.then writing a doc creates cost without commensurate value. You spend two hours drafting a record of an obvious, local, cheap to revisit decision that nobody will ever need to consult. That time is genuinely lost.

The common mistake is writing docs for decisions that feel big to you in the moment but are actually local and reversible. Choosing between two libraries for an internal script that is not on any critical path. Deciding the naming convention for variables in a file only your team touches. Structuring the folder layout for a prototype nobody outside the team will run. These decisions might feel weighty while you are making them, you care about code quality, you want to do it right, but they do not clear the bar.

The two failure modes.

The dial runs from "document nothing" to "document everything," and both ends are broken.

Document nothing looks like a team that operates entirely on tribal knowledge and Slack memory. Decisions get made in conversations, the reasoning lives in people's heads, and nothing is written down. This works for a while when the team is small, stable, and everyone was in the room. It breaks as soon as: anyone new joins, anyone leaves, the team splits across time zones, the team grows past the size where everyone was in every decision, or time passes far enough that memory fades. The failure mode is: every significant decision becomes archaeology. Engineers re derive constraints that were already discovered. Disagreements recur because the original resolution left no record. New team members make choices that contradict established ones because they had no way to know. Incidents surface undocumented assumptions. The team is paying the cost of every decision repeatedly, because nothing was captured the first time.

Document everything looks like a team that has made documentation into a liturgy. Every decision requires a design doc. Every choice requires sign off. Every change requires an ADR entry. The process becomes the work. Engineers spend more time in review cycles on documentation than in the code itself. Docs proliferate so fast that nobody can keep up; most docs go unread because there are simply too many of them. The review process for docs becomes a rubber stamp because reviewers cannot give real attention to every document. Docs start to serve the writer's desire for cover, "I documented my decision, so I am not responsible for the outcome", rather than genuinely helping readers. The team routes around the process: important decisions get made informally and documented after the fact, or not at all. The form of documentation exists; the function is absent.

Both failure modes arise from applying a blanket policy. "Always write a doc before any significant change" will over document local reversible decisions. "Never slow down for docs" will under document the one way doors that shape the system for years. The right answer is neither always nor never. It is: calibrate per decision, using the three signals as your sensor.

The dial runs between two failure modes; the three signals are what keep a team calibrated near the middle instead of drifting to either edge.

Why blanket policies fail.

Teams that have been burned by under documentation sometimes institute a "we always write a doc" policy as a corrective. This is well intentioned but miscalibrated. The problem was not a missing policy, the problem was specific decisions being under documented. The fix is developing judgment about which decisions, not requiring documentation for all of them.

Similarly, teams that have been burned by documentation overhead, where the process genuinely slowed them down without commensurate benefit, sometimes swing to "we just ship" cultures. This also overcorrects. The problem was over documenting low stakes decisions. The fix is raising the bar, not eliminating the practice.

Blanket policies are appealing because they eliminate the judgment call. You do not have to decide; you just follow the rule. But the judgment call is the point. Learning to make it well is the skill. A team that has internalized the three signals can make fast, consistent documentation decisions without a policy to consult, and that is more robust than any rule, because it handles novel cases the rule never anticipated.

Skipping a doc you should write vs. writing one you should skip.

These are not symmetric mistakes. Skipping a doc for a genuine one way door is reckless. The decision has high blast radius, potentially affects everyone who will ever work on this system, and you are betting that the reasoning will stay recoverable forever through memory and archaeology. That is a bad bet. The cost of getting it wrong is paid by everyone who ever touches this code, potentially for years.

Writing a doc for a trivially reversible local decision is wasteful but not catastrophic. You spent two hours; the team spent two hours in review; the decision got documented. The outcome is fine, just expensive. Nobody will be harmed by the existence of the doc.

This asymmetry matters when you are in doubt. If you genuinely cannot tell whether a decision clears the bar, leaning toward writing a short doc is the lower risk error. A lightweight record of a low stakes decision costs you a couple hours. An absent record of a high stakes decision can cost the team years.

The word "short" is doing work in that sentence. When in doubt, a brief record, context, options considered briefly, choice and why, is almost always the right hedge. The mistake is treating "write a doc" as meaning "write a twenty page detailed design doc." The threshold for a short decision note is much lower than the threshold for a full design doc. Many decisions that do not warrant a full design doc do warrant a two paragraph ADR entry.

The Workflow (copy this).

This workflow takes roughly thirty to sixty minutes the first time you run it. After a few iterations it becomes a near instant mental check.

Step 1: List recent decisions.

Pull up the last two or three weeks of work, your commit history, Slack, tickets, PR descriptions, meeting notes. Extract every decision that was made, no matter how small. You are looking for choices: "we decided to use X," "we chose Y over Z," "we agreed not to do W yet." Aim for eight to twelve decisions. Do not filter yet.

Step 2: For each decision, ask the three signals.

For each item on your list, work through three quick questions:
Irreversibility: How hard would it be to reverse this in six months? (Easy / Moderate / Very hard)
Reach: Who else is affected? Does the blast radius extend beyond this team and service? (Local / Cross team / Cross org or external)
Contention: Was there disagreement? Would a future auditor reasonably ask "why"? (Clear and obvious / Some explanation needed / Strong "why" required)

You do not need to score these on a precise scale. You are pattern matching: are any of these signals strong?

Step 3: Sort into two buckets.

For each decision, call it either "doc worthy" or "not doc worthy" based on whether any of the three signals fired strongly. If you are uncertain, lean toward doc worthy but flag it.

Step 4: For each doc worthy decision, name the deciding signal.

Write one line per doc worthy decision: the decision itself, and the single signal that most clearly earns it a record. Often one signal dominates. Sometimes two are close, pick the one that would be most persuasive to a skeptic.

Step 5: For decisions you called not doc worthy, gut check one more time.

Before closing the list, re examine each not doc worthy call and ask: "If this decision turned out to be wrong, or if we revisited it in a year, would I wish we had written something down?" If the answer is yes, move it to doc worthy. If the answer is genuinely no, leave it.

Step 6: Act on the sort.

For each doc worthy decision, decide whether it needs a full design doc (for decisions still in progress or being made now) or a brief ADR entry (for decisions already made). Create the record. For not doc worthy decisions, close the loop and move on.

Step 5 is a loop back, not a formality: a not doc worthy call that fails the gut check moves back into the doc worthy pile before you act.

Produce the Artifact.

The artifact for this lesson is a doc worthiness sort sheet. Here is a template you can copy into a text file, spreadsheet, or doc:

A worked example row might look like:

Or:

The point of the artifact is not the spreadsheet itself. The point is the act of making the sort explicit. Most engineers have never laid out their recent decisions in a list and asked each one whether it deserved a record. Doing it once trains the intuition that catches the question automatically going forward.

Pitfalls.

Pitfall 1: Process cargo culting

The tell: your team has a "we write ADRs for everything" norm inherited from a previous tech lead, a blog post, or a company that operates at a very different scale. Engineers write ADR entries for trivially reversible local decisions because the process says to, not because the decision warrants it. The ADR repository fills with noise, nobody reads it, and the actual signal, the genuine one way doors, gets buried.

Fix: audit the last ten ADRs. For each one, ask the three signals honestly. If more than half fail all three, the dial is turned too high. Propose raising the bar: not eliminating ADRs, but requiring that at least one signal is present before creating one. The goal is a record that people actually consult, which requires it to contain things worth consulting.

Pitfall 2: Documenting to cover yourself rather than to think

The tell: you write the doc after the decision is made, not to think through it but to create a paper trail that shows you considered alternatives. The options section lists two strawman alternatives that were never seriously considered. The decision section describes what you already built. The doc reads like a rationalization, not a record of reasoning.

Fix: recognize that documentation theater does not actually protect you. In a post mortem, a doc that was written to cover rather than to think is visible, reviewers can tell the difference between a genuine exploration of options and a retrospective justification. The function of a design doc is to make you think more clearly, not to archive the appearance of having thought. If you catch yourself writing a doc to cover rather than to think, either do the genuine thinking now (and the doc becomes real) or ask whether the decision was low stakes enough to not need a doc at all.

Pitfall 3: Under documenting one way doors because they feel obvious now

The tell: the team looks at a foundational architecture decision, the choice of data model, the wire protocol, the external API shape, and says "this is so clearly right that we do not need to write it down." The obviousness is real in the moment: you have all just spent three weeks deeply immersed in the constraints, you all understand why this is the right choice, the alternatives feel clearly wrong.

Fix: obvious in the room does not mean obvious forever. In twelve months, half the people in the room may have moved to different teams. A new engineer joins who did not get the three weeks of immersion. The constraint that made the choice obvious changes, and now someone is wondering whether the original choice can be revisited. The obviousness of a decision in the moment when you are making it is the least reliable predictor of whether a future reader will need context. Write the record precisely when it feels unnecessary, that is often when it will matter most.

Pitfall 4: Treating reach as headcount rather than blast radius

The tell: you evaluate reach by counting the people in the room. "Only four of us are affected, this is low reach." But the decision affects an external facing API that fifty third party integrators have built against, or it determines the data model that every future feature of the product will be built on top of.

Fix: blast radius is not about who you are aware of right now; it is about the full set of people and systems that will feel the consequences of this decision, including those who are not yet in the picture. Ask: "If this turns out to be the wrong decision, who pays?" If the answer includes people outside your team, external partners, future engineers, or production systems owned by other teams, the blast radius is wide enough to warrant a record regardless of how many people made the decision.

Pitfall 5: Treating "write a doc" as an all or nothing commitment

The tell: when someone suggests a decision is doc worthy, the team responds as if that means a full multi section design doc with a two week review cycle. The perceived overhead of documentation makes people resist calling things doc worthy even when they are, because they are mentally committing to the full process.

Fix: unbundle the question "should this be documented?" from the question "what kind of documentation?" A two paragraph decision note with context and a brief "why we did not do X" is legitimate documentation. It costs thirty minutes, not two weeks. Many decisions that warrant a record do not warrant a full design doc, they warrant a brief ADR entry, a decision note in the ticket, or a short addition to a service's README. The bar for "write something down" is much lower than the bar for "write a full design doc." Do not conflate them.

Pitfall 6: Retroactively documenting everything at once

The tell: the team decides to improve their documentation practices and immediately tries to write ADRs for every significant decision made in the last two years. This feels thorough. It is mostly a waste of time. Retroactive records of settled decisions that nobody is questioning have low value, they are expensive to write (because nobody fully remembers the reasoning), low fidelity (because the memory has degraded), and unlikely to be read (because the decisions are not live).

Fix: focus documentation effort on decisions that are in progress right now, or on areas where you are actively seeing the costs of undocumented choices, a recurring argument, a confusing constraint, an area where every new hire asks the same question. Retroactive documentation is only worth the cost when the record will actually be consulted, which means the decision needs to be in an area of active work or live disagreement.

Terms Used.
Blast radius: The full spread of people, teams, and systems that would feel the consequences of a decision turning out to be wrong, including those not present when the decision was made. Wider than headcount; captures severity and reach together.
Contention: A signal that a doc is owed. Comes in two forms: live disagreement among decision makers, and anticipated scrutiny from a future auditor who would reasonably ask "why this choice?"
Doc worthiness: The quality of a decision that earns the cost of writing and reading a document about it, typically because it fires one or more of the three signals: irreversibility, reach, or contention.
Documentation theater: Writing a doc to create the appearance of having thought rigorously, rather than to actually think rigorously or to give future readers genuine context. A doc to cover yourself that reads as rationalization rather than reasoning.
One way door: A decision that is difficult or costly to reverse, one where walking back the choice would require significant engineering work, coordination across teams, or disruption to external integrations. One way doors earn a record even when the choice feels obvious.
Practice weight (process weight): The overall overhead burden of a documentation practice on a team, how much time and friction the process consumes relative to the value it returns. A practice with high weight requires high justification.
Reach: The breadth of a decision's impact, how many people, teams, and systems are affected by it, measured as blast radius rather than headcount. One of the three signals that a doc is owed.
Two way door: A decision that is cheap to revisit, where changing direction later costs an hour or a day, not a migration project. Two way doors generally do not earn formal documentation.

Going Deeper.

Read: If you want to sharpen your intuition for one way vs two way door thinking, look into how product and engineering leaders at Amazon have written about the distinction, the framing has been widely discussed in engineering culture writing, though be skeptical of any version that claims to be a direct quote. The underlying concept is solid even if the provenance of specific phrasings is often garbled.

Practice: Run the doc worthiness sort sheet on last quarter's decisions, not just the last two weeks. You will almost certainly find at least one genuine one way door that was never documented, and at least two decisions that got documented unnecessarily. That ratio tells you which direction your team's dial is miscalibrated.

Practice: Next time your team makes a decision in a meeting, immediately after the meeting runs a thirty second mental check: one way or two way door? Local or wide blast radius? Contested or clear? The goal is to make this a reflexive check, not a formal process.

Bridge to Rung 3: You now know when a doc is owed. The next question is what to put in it, and the part that most writers skip, or get wrong, is the beginning. Context: the problem as pain and who, the forces and constraints, the world as it is today before any solution appears. Rung 3 teaches you to write that half without smuggling the solution into the problem statement, and why getting the context right is the difference between a doc that converges people and one that generates noise.


Part 7. Context Before Solution.

L03, Context Before Solution.
The half everyone skips is the half that makes the doc worth reading twelve months later: write the problem as the pain it causes, name who feels it, catalog the forces acting on the decision, and describe the world as it is today, before you let yourself reach for a solution.

Tier: Novice Lesson handle: A context section, problem as pain and who, forces and constraints, current state, that a colleague can read independently and propose a reasonable solution from.

Intuition.

Picture a film editor who drops you into scene three without any establishing shot. You don't know the city, the era, the characters' relationship, or what they want from each other. The dialogue plays, the actors are good, and yet you feel nothing, because you have no ground beneath your feet. You're watching events without stakes. The editor knew all of that backstory while cutting, so they didn't notice it was missing. To them, the context was obvious. To you, it's not there at all.

That is exactly what happens when an engineer writes a design doc while already holding the solution in their head. The context section becomes a few obligatory sentences, rushed through so the writer can get to the part they find interesting: the architecture diagram, the schema, the API surface. The writer knows the backstory, so they don't notice it's thin. The reviewer, who wasn't in the three hallway conversations that led here, reads the doc and feels like they've been dropped into scene three. They can follow the sentences, but they can't feel the stakes. They can't push back usefully, because they don't know what world this decision is trying to answer.

The worst part: the writer isn't wrong or lazy. They genuinely believe the context is there, because in their head it is. The omission is invisible to the person most responsible for fixing it.

Good context is an establishing shot. It slows the doc down at the front so the reader can get their bearings: here is the world, here is the pain, here is who is hurting, here are the constraints we can't move, here is where we are standing right now. Once the reader has that ground underfoot, everything that follows, the options, the tradeoffs, the eventual decision, lands with weight. Without it, everything is floating.

What's actually happening.

The writer's curse.

When you've lived with a problem long enough to be designing a solution, you've absorbed enormous amounts of context that you no longer consciously carry. You know that the current system was written before the company crossed a thousand users, that the original database schema predates the multi tenant pivot, that the team tried a queue based approach two years ago and it collapsed under the specific way customers burst traffic on Monday mornings. That knowledge shapes every choice you're about to propose. But it lives in your head, not in the document.

This is sometimes called the curse of knowledge: once you know something, it becomes nearly impossible to remember what it was like not to know it. When you write "the current approach doesn't scale," you are compressing weeks of observation, a production incident, a performance profile, and a conversation with customer success into seven words. To you, those seven words feel full. To a reader who joined three months ago, or who will join three months from now, they are empty.

The future reader and the absent reviewer are not you. They need what you've stopped noticing.

What context actually contains.

A complete context section has three distinct pieces. Most writers include fragments of all three; few include all three cleanly. Naming the pieces makes it easier to check whether you have them.

Piece one: the problem as pain and who. This is the answer to "what is wrong, and who is being hurt by it?" It is not the same as "what are we missing?" Stating a problem as an absence of a solution, "we don't have a cache," "we lack a notification system," "there's no rate limiting layer", forecloses alternatives before they've been considered. It is the single most common and most damaging form of bad context writing, and it gets its own section below. The honest version names a symptom and attaches a person: "API reads time out under peak load, and roughly a third of checkout attempts fail on Friday evenings." The who can be a user ("customers see errors"), a business function ("customer success spends three hours a week manually retrying failed exports"), or an internal team ("the on call engineer is paged twice a week at 2 a.m. for a problem that resolves itself by morning"). Whoever is hurting, name them.

Piece two: the forces. Forces are everything acting on the decision from outside the decision itself. They include hard requirements ("we must stay within the existing cloud vendor contract"), hard constraints ("we cannot migrate the production database during business hours"), deadlines ("the compliance audit is in six weeks"), existing systems ("any new service must speak the authentication protocol the gateway already uses"), and team reality ("we have one person who has written Rust in production; everyone else has not"). Forces are different from preferences, preferences are things the team cares about but could trade away if the tradeoffs were good enough. Forces are things that are genuinely non negotiable, at least for this decision window. Conflating preferences with forces is a common mistake that narrows the option space unnecessarily (more on this in Pitfall 3).

Piece three: current state. This is a plain description of the world as it is today, before the proposed change. It answers: what system, process, or approach is handling this problem right now? What is it doing well enough, and where exactly does it break? If the honest answer is "nothing handles this today and that's the gap," say that. Current state is not an indictment of the past; it is orientation for the future reader who can't know the system's history from memory. A good current state section is the difference between a doc that ages and a doc that rots. A year from now, when someone tries to understand why you made this decision, current state is the only section of the document that tells them what world you were navigating. If it's missing, the logic of the decision becomes opaque.

The cardinal sin: solution smuggling.

Solution smuggling is when the problem statement contains the solution hidden inside it, disguised as a description of a gap.

"The problem is we don't have a message queue."
"The problem is the database is not replicated."
"The problem is there's no caching layer."
"The problem is we're not using a CDN."

Each of these looks like a problem statement. None of them is. They are all solution statements with the word "not" stuck in front. The actual problems they are pointing at, response latency, read scalability, hot path load, geographic performance, have multiple possible solutions. A message queue is one option. Adding read replicas is one option. A CDN is one option. By writing the problem as an absent solution, you've cut off every alternative before the document even reaches the options section.

The damage is real. Reviewers who read a solution smuggled problem statement often spend their review energy evaluating whether the named solution is the right one, rather than questioning whether the problem is correctly understood. The decision process becomes narrower than it should be, and the review misses the level where it could add the most value.

The fix is not complicated. Ask yourself: "If I delete the technology from this sentence, what pain remains?" That pain is the problem. "Reads time out under peak load" names a pain without smuggling a solution. "API calls that touch user data are slow enough that mobile clients time out, and about fifteen percent of session startup requests fail on weekday mornings" is even better, it has a rate, a context, and a who. A reader holding only that sentence has genuine freedom to propose caching, connection pooling, a denormalized read model, a queue, an architecture change, or a half dozen other things. That freedom is what makes the review valuable.

Deleting the named technology is the test for whether a "problem" is actually a solution in disguise.

The independent arrival test.

Here is the most useful test for a context section: hand it to a colleague who was not in the conversations that led here, and ask them to stop reading after the context section. Before they see any options or proposed solutions, ask: "Based on what you've read, what approaches would you consider?"

If they can form a genuine opinion, even a rough one, your context section is doing its job. If they say "I don't know, I'd need to understand the system better," ask yourself what they would need to know and whether it's in the section. If they immediately name the same approach you're proposing, you may have solution smuggled. Their arrival at your answer without being pushed there is fine; their feeling that they had no other choice is a warning sign.

The independent arrival test is not a real gate you have to literally pass every doc through. It is a mental model for writing. Ask yourself, while writing: "Could a smart person read this and form their own opinion about what to do?" If no, your context section needs more. If yes, proceed.

The test isn't whether they agree with you, it's whether they could have arrived somewhere on their own.

Requirements, constraints, and preferences, briefly.

Forces come in different flavors, and treating them the same narrows your option space unnecessarily. Three categories matter here, and Rung 4 expands on them when you're evaluating options.

A hard constraint is something you genuinely cannot change within the scope of this decision. The compliance regulation exists. The existing API contract is locked because other teams depend on it. The launch date was set by leadership and changing it requires escalation beyond this doc's scope. Hard constraints should be stated as such, with a brief note on why they are non movable. If you can't say why, the constraint might actually be a preference in disguise.

A requirement is something the solution must satisfy for the problem to be solved. It is derived from the pain: if reads are timing out, a requirement is that the solution must reduce read latency below the timeout threshold. Requirements are verifiable, you can, in principle, check whether a solution meets them. They are different from constraints because they describe the success condition, not the boundaries.

A preference is something the team cares about but could trade away for other benefits. Using a language the whole team knows is a strong preference, but if the only available solution uses an unfamiliar one, the preference can yield. Staying on the existing infrastructure is often a preference. Keeping the blast radius small is usually a preference, not a constraint, unless there is a specific reason it cannot be violated.

Distinguishing these matters because hard constraints close options and preferences should not. When you list forces in the context section, try to label them honestly. You don't need elaborate tagging, a phrase like "hard constraint: cannot change" or "strong preference but not binding" is enough. It signals to reviewers which things they should take as given and which things are negotiable.

Non goals.

One underrated element of a strong context section is the non goal list. Non goals state explicitly what this decision is not trying to solve. They are not failures or limitations, they are scope declarations. "This decision addresses read latency for the session startup path; it does not address write performance or background job throughput" is a gift to the reviewer. It prevents scope creep in the review comments, it prevents the author from feeling obligated to solve every related problem at once, and it signals that the author has thought about where the problem ends.

Non goals also serve the twelve month reader. A year from now, when someone is trying to understand whether this decision applies to a new problem they are facing, a clear non goal list tells them where the original decision's reach ended. Without it, they have to guess.

The workflow (copy this).
Name the pain first, before anything else. Write one to three sentences describing what is going wrong in the world right now, phrased as a symptom rather than an absent solution. If you find yourself writing "we lack X" or "there is no Y," stop and rewrite: "who is hurting, and how are they hurting?"
Attach the pain to a person or function. Your problem statement should answer: who experiences this? A user, a team, an on call rotation, a business process? If the pain is abstract ("system performance degrades"), make it concrete ("checkout conversions drop by measurable amounts on Friday evenings when traffic spikes"). Pain without a face is easy to deprioritize.
Write current state as a neutral tour. Describe the existing system, process, or absence of one. Be honest about what works, not just what doesn't, it helps calibrate how big a change is needed. A reader who has never touched the system should be able to orient themselves from this description.
List forces, labeled by type. Work through: what hard constraints are non negotiable here? What requirements does any solution have to satisfy? What are strong preferences versus genuine constraints? Be honest about the distinction. If you're unsure whether something is a constraint or a preference, write it as a preference, it's easier to upgrade a preference to a constraint in review than to discover mid implementation that a "constraint" was actually negotiable.
Write non goals. What related problems is this doc explicitly not addressing? Two to four bullet points is usually enough. If you catch yourself wanting to solve everything, pick the most adjacent and declare it out of scope.
Stop. Do not write the options section yet. Hand the context section to someone who was not in the conversations. Ask them to tell you what approaches they would consider. Listen without steering. If they reach a reasonable answer on their own, the context is working. If they ask questions, those questions are missing context, add it. If they reach only your answer and feel like they had no choice, look for solution smuggling.
Revise based on the feedback. This is the most valuable loop in writing a design doc. It costs five minutes and saves hours of confused review later.

Produce the artifact.

Below is a context section template. Fill it in and stop, do not write the options section until the context section passes the independent arrival test. The bracketed notes are prompts; remove them in your actual document.

Pitfalls.

Pitfall 1: Solution smuggling
The tell: your problem statement contains the word "lack," "missing," "no," or "without" followed by a technology or architecture ("the problem is we lack caching," "the problem is there is no event bus"). The solution has been embedded in the framing, closing off alternatives before they're considered.
Fix: delete the technology from the sentence. What pain remains? Name that. "Reads are slow under load" is a problem. "We lack Redis" is a solution dressed up as a problem.

Pitfall 2: Assuming shared context that won't survive turnover
The tell: phrases like "as everyone knows," "given our existing setup," or "obviously the legacy system." You are writing for the reader who will open this document in eighteen months, who was not in those meetings, and who cannot ask you what you meant.
Fix: write the context section as if for a smart new hire on their first week. Everything that shapes the decision goes on the page. If it feels too basic, put it in a footnote or a "background" subsection, but put it somewhere.

Pitfall 3: Listing preferences as hard constraints
The tell: a forces list where every item is framed as non negotiable, but when you push on them in a conversation they turn out to be defaults or preferences. "Must use the existing database" is often a preference, not a constraint. "Must not require a new vendor relationship" is often a preference.
Fix: for each item you call a constraint, ask: "What would happen if a solution violated this? Is there genuinely no path through?" If there is a path, even a costly one, it is a preference. Label it honestly. It gives reviewers room to propose options you hadn't considered.

If you can't say why a "constraint" can't be violated, it's probably a preference wearing a disguise.

Pitfall 4: Omitting current state
The tell: the context section explains the problem but doesn't describe the current system or process. The doc goes straight from "here's the pain" to "here are the options."
Fix: write a current state paragraph even when the current state is "nothing." "Today there is no solution for this; the failure mode is X" is useful context. It tells reviewers the baseline they are comparing options against, and it tells the twelve month reader what world the decision was made in.

Pitfall 5: Vague pain with no measurement or frequency
The tell: "performance is bad," "it's too slow," "users are unhappy," "reliability is poor." These are directionally true but too vague to act on or review against.
Fix: attach a rate, a threshold, a frequency, or a user report count, anything that gives the pain a shape. You don't need a precise benchmark. "Roughly once a week, the job queue backs up and stays backed up for hours" is much more useful than "the queue has reliability issues." Qualitative is fine; zero is not.

Pitfall 6: A context section so long it buries the lede
The tell: the context section runs to five hundred words of system history and background before it states the actual problem. By the time the reader reaches the forces, they've lost the thread.
Fix: problem and who first, always. Background and current state can follow; they exist to support the problem statement, not to precede it. If there is important history, consider a "Background" subsection that comes after the problem is clearly stated.

Terms used.
Context: the section of a design doc or ADR that establishes the world in which the decision is being made, the problem, the forces, and the current state, before any options or solutions are introduced.
Forces: the full set of pressures acting on the decision from outside: requirements, hard constraints, deadlines, existing system dependencies, team capabilities, and business realities. Forces are what the decision has to answer to.
Hard constraint: a condition that any solution must satisfy and that cannot be changed within the scope of this decision. Examples: a regulatory requirement, a locked API contract, a non negotiable deadline. Should be clearly distinguished from preferences.
Preference: something the team cares about and would like a solution to honor, but that could be traded away if the tradeoffs were strong enough. Often mislabeled as a constraint. Honest labeling keeps the option space open.
Current state: a description of how the problem is being handled today, by a system, a process, manual work, or not at all. Establishes the baseline that proposed solutions will change.
Non goal: an explicit declaration that a particular related problem is out of scope for this decision. Non goals prevent scope creep in review and clarify the decision's reach for future readers.
Solution smuggling: embedding a specific solution inside the problem statement, usually by framing the problem as the absence of that solution ("the problem is we don't have X"). The cardinal sin of context writing, it forecloses alternatives before they are listed.
Independent arrival test: a quality check in which a reader encounters only the context section, stops before reading the options or decision, and is asked what approaches they would consider. If they can form a genuine opinion, the context is adequate. If they feel forced to one answer, solution smuggling may be present.

Going deeper.

Read: Once your context section is honest and complete, the natural next question is: what do you do with it? Rung 4, Options, Honestly Weighed, takes the open problem space you just established and populates it with real choices. The central discipline of Rung 4 is giving reviewers a genuine menu: at least three options including the do nothing baseline, each steelmanned with its genuine best case, and each honest about its costs. The context section you just wrote is what makes that honest weighing possible. Without a clean problem statement, every option gets evaluated against a phantom, the solution that was smuggled into the framing, rather than against the actual pain.

Practice: Take a recent doc you wrote or reviewed, any doc, a technical proposal, a project brief, a design review. Find the context section or its equivalent. Apply the independent arrival test to yourself: if you strip away everything after the problem framing, does a reader have enough to propose a solution? Count how many forces are listed. Check whether any of them are preferences masquerading as constraints. Look for the words "lack," "missing," and "no" in the problem statement, are any of them smuggling a solution?

Bridge to Rung 4: With a context section that passes the independent arrival test, you have done something unusual and valuable: you have stated an open problem. Rung 4 is about honoring that openness by filling the option space honestly, not reaching immediately for the solution you had in mind before you started writing, but giving the problem a fair hearing against at least two or three genuine alternatives. The discipline is the same as it is here: don't let the conclusion arrive early.


Part 8. Options Honestly Weighed.

L04, Options, Honestly Weighed.
A one option doc is a memo announcing a decision: real alternatives are an invitation to think, and the difference shows.

Tier: Novice Lesson handle: An options section with three real alternatives (including do nothing), each with buys/costs/when it wins and a one sentence steelman, every load bearing claim tagged fact/estimate/guess.

Intuition.

Imagine you're on a hiring panel. The recruiter sends over three candidates. You skim the packets. Candidate A gets a full two page writeup: detailed project history, glowing quotes from references, a worked example of how they'd solve your actual problem. Candidate B gets a paragraph. Candidate C gets two sentences, one of which is "may not be a cultural fit."

You haven't even met them yet and you already know how this ends. The comparison wasn't designed to help you choose, it was designed to shepherd you to a conclusion someone had already reached. The other two candidates are warm bodies, there to make the headcount look like a real search.

That is exactly what a rigged options section feels like to an experienced reader. The author has a preferred option. They need the doc to look like it considered alternatives. So they conjure two sacrificial choices, one too expensive, one too risky, neither genuinely argued, and then walk the reader through why the preferred option wins. Every time.

Experienced reviewers recognize this pattern instantly, and when they do, something quietly breaks. They stop reading the options as analysis and start reading them as advocacy. They stop asking "which choice is best" and start asking "what is this person trying to get me to approve." The doc loses its function as a thinking tool and becomes a political document. Worse: once you catch a writer rigging one comparison, you carry that suspicion into every doc they ever write. The trust cost compounds.

Once a reviewer catches the rig, they don't just distrust this doc, they distrust the next one too.

The antidote is not elaborate. It is three things:

First, generate at least three options that are genuinely different from each other, not three flavors of the same idea wearing different hats.

Second, argue each one as if you were its advocate. What does it buy? What does it cost? Under what real world conditions would a reasonable person choose it? If you cannot describe a world where the rejected option wins, you do not understand it well enough to reject it, or you are strawmanning it.

Third, label your load bearing claims by confidence, fact, estimate, or guess, so reviewers can attack your weakest reasoning instead of your conclusion.

That is the whole lesson. The rest of this doc is the mechanics.

What's actually happening.

Why three options, and why do nothing must be one of them.

The minimum viable options section contains three entries. Not two, not five, three as a floor.

Two options is a false binary. "We either do X or we do Y" almost always papers over a richer possibility space. When a reader sees only two choices, the natural question is "what else?" and that question derails the review into brainstorming mode instead of evaluation mode. Three options signals that the author explored the space enough to find meaningfully different positions.

But the count is less important than the content. The three options need to be genuinely different along at least one important axis, cost, reversibility, speed, risk, scope. Three options that are all "rebuild the thing at different levels of ambition" are a false trichotomy: three flavors of the same idea, dressed up to look like real choice.

The mandatory option is do nothing, or more precisely, do nothing new: keep the current approach, accept the current pain, and let the problem ride. This option must be argued honestly, not as a straw man.

Do nothing earns its place for two reasons. Practically, it is almost always available, which means omitting it is a subtle form of scope manipulation, the reader is not told what continuing costs actually are. Intellectually, do nothing is the honesty test: if you cannot articulate why the status quo is actually painful and what it concretely costs to stay there, your problem statement (from rung 3) was not sharp enough. The do nothing option forces you to make the cost of inaction visible. That, in turn, sharpens the bar your chosen option has to clear.

Do nothing also wins sometimes. If the problem is genuinely low stakes, or if the timing is wrong, or if the team is stretched, "wait and watch" is the correct call. A doc that pretends otherwise is not honest analysis, it is schedule pressure wearing a document's clothes.

The three part argument: buys, costs, when it wins.

For each option, write three things. Not a single paragraph that blurs them together, three distinct entries that can be read independently.

What it buys is the genuine upside, argued charitably. Not "option B is cheaper", that is a lazy summary. "Option B buys us a working integration in two weeks with no new infrastructure, letting us validate the core user behavior before committing to a build out" is useful. Buys should be concrete and specific to your situation. Generic advantages ("it's simpler," "it's faster") are nearly useless because every option will claim them. The question is simpler in what way, under what conditions, measured how.

What it costs is the genuine downside, again argued honestly. Every option has costs. An option with no listed costs was not analyzed, it was sold. Costs include obvious things like engineering time and operational burden, but also subtler things: what capability you give up, what future options this closes off, what the migration path looks like if this turns out to be wrong, what the blast radius is if it fails. Naming costs is not weakness. Hiding costs is.

When it wins is the most important entry and the most commonly omitted. It answers the question: under what real world conditions would a reasonable, well informed person prefer this option to the others?

This is the honesty test. If you cannot answer "when does option B win," one of two things is true: either you do not understand option B well enough to evaluate it, which means you should study it more before publishing the doc; or you are strawmanning it, you described it badly on purpose so that it would lose. Both are problems.

When it wins forces intellectual honesty because it requires you to take the option seriously on its own terms, not on the terms most favorable to your preferred choice. "Option B wins if we need to ship by Q2 and cannot afford a full rebuild" is a real answer. "Option B wins if you don't care about quality" is a tell, that is an insult wearing the costume of an analysis.

The anchoring problem.

The order you list options in is not neutral. The first option sets the frame. Every subsequent option gets evaluated relative to it. This is anchoring, and it is pervasive in options sections even when the author does not intend it.

Common anchoring moves: listing your preferred option first ("the obvious approach is X, which we could contrast with Y and Z"); describing the preferred option in three paragraphs and the others in one; giving the preferred option vivid concrete examples and the others abstract descriptions; listing costs for alternatives that you did not list for the preferred option.

The fix is not to list your preferred option last (that's just anchoring from the other direction). The fix is to notice when you are giving options unequal treatment and rebalance the coverage. Each option should get roughly the same depth of analysis. If your preferred option genuinely requires more space to explain, that space should be in the "what it buys" entry, not smuggled in through asymmetric coverage.

Listing do nothing first is often a good default. It establishes the baseline clearly, forces the reader to internalize current costs, and means every other option is evaluated as "what does this buy us beyond doing nothing", which is the right frame.

Steelmanning: state the best case against yourself.

After you have laid out all three options with their buys/costs/when wins, there is one more thing to do for each rejected option: write a steelman.

A steelman is a one sentence (or at most two sentence) statement of the strongest possible case for the option you are not choosing. It is the opposite of a strawman. A strawman describes an option in its weakest form so it is easy to dismiss. A steelman describes it in its strongest form, acknowledges the genuine appeal, and then explains why, given your specific situation, your actual constraints, your stated decision criteria, your preferred option still wins.

Here is why this matters. When a reviewer reads your doc and sees that you have genuinely grappled with the strongest version of the alternative they favor, one of two things happens. Either they conclude that you are right and their preferred option loses on the stated criteria, and they can commit to your decision with clear eyes. Or they conclude that your steelman missed something important, and now they have a concrete, specific objection to raise instead of a vague sense that the analysis felt rigged. Both outcomes are good. The first is agreement. The second is productive disagreement that surfaces real information.

Steelmanning is also intellectually self protecting. The world is full of situations where the author of a design doc chose wrong and the person who raised the objection was right. A doc that steelmanned the objection and then chose anyway is a doc that contains evidence of the reasoning error, which makes it much easier to learn from after the fact. A doc that dismissed the objection with a strawman is a doc that hides the reasoning error.

Labeling claims: fact, estimate, guess.

Every options section rests on claims. Some of those claims are facts, things that are empirically established and not seriously disputed. Some are estimates, things that are reasoned projections based on evidence, where a reasonable person might arrive at a different number but not a wildly different one. Some are guesses, things that are genuinely uncertain, where the evidence is thin, the analogy is imperfect, or the territory is unmapped.

The problem is that options sections tend to present all three categories in the same declarative voice. "Option B will take six weeks" reads identically whether that estimate is based on a team's careful breakdown of the work or on a hunch the author had in the shower. "Option C will create operational complexity" reads identically whether that's based on experience running similar systems or on a suspicion the author can't quite articulate. This false uniformity makes it impossible for reviewers to know where to focus their scrutiny.

The fix is simple: tag load bearing claims by confidence level. You don't need to tag every sentence. You need to tag the claims that, if wrong, would change the recommendation. Those are the load bearing claims.

A reasonable tagging vocabulary is three labels: fact for established, empirically grounded claims; estimate for reasoned projections with a plausible evidence base; guess for genuinely uncertain assertions where the author is reasoning under thin information.

Tagging has a secondary benefit beyond helping reviewers. It forces the author to confront their own uncertainty. When you go back through your options section to tag claims and you realize that four of the five claims supporting your preferred option are guesses, that is a signal, not necessarily a signal to change the recommendation, but a signal that the doc is not yet ready to publish, or that it needs explicit acknowledgment of its uncertainty, or that one of those guesses is load bearing enough to go verify before writing any of this down.

A guess that is load bearing is not automatically a problem. Sometimes you have to decide under uncertainty. But an unlabeled guess that is presented as fact, which then drives a decision, is how organizations make expensive mistakes with great confidence.

The tell: how to recognize a rigged comparison.

Rigged comparisons have recognizable signatures. Once you know them, they are hard to unsee, both in docs others write and in drafts you are reviewing yourself.

Asymmetric depth. The preferred option gets three paragraphs; the alternatives get one sentence each. Even if every sentence is technically accurate, the imbalance signals that the alternatives were not seriously considered.

Alternatives exist only to lose. The buys entry for each alternative is weak or generic. The costs entry is vivid and specific. There is no when it wins entry, or the when it wins is something no one would want ("Option B wins if you don't care about reliability"). The alternatives read like they were constructed to lose, not to be evaluated.

Missing do nothing. The options section skips the status quo. This omission almost always means that the cost of inaction is uncomfortable, either it is low (which would weaken the case for changing anything) or it is politically sensitive (someone has been living with this problem for years and naming the cost publicly would be awkward).

Three flavors of one idea. The options are all conceptually similar, three different implementation approaches to the same general strategy, with no option that challenges the underlying framing. A doc comparing three ways to build a new service, with no option questioning whether a new service is the right unit, has anchored on the solution before the options section started.

Costs for alternatives, not for preferred. The preferred option's costs are listed vaguely or not at all. The alternatives' costs are listed specifically. This is the most common asymmetry and the hardest to catch on your own draft because you naturally have more concrete concerns about the options you're not choosing.

The workflow (copy this).

Follow these steps in order. The sequence matters, most rigging happens when steps are done out of order or skipped.

Step 1: Brainstorm wide before committing to three.
Generate five to seven options without evaluating them. Include do nothing. Include at least one option that feels wrong or too expensive, you want to explore the edges of the possibility space before you narrow. Do this before you write anything in the doc, and do it before you've privately committed to a preferred option. You don't have to list all seven in the final doc, but you need to have considered them.

Step 2: Identify the genuinely different ones.
From your list of five to seven, identify the three (or four, if the space is genuinely complex) that are most different from each other along meaningful axes: cost, reversibility, scope, speed, risk profile. Cut options that are minor variations of something already on the list. Keep do nothing.

Step 3: Write buys/costs/when wins for each, in that order.
For each option, write the three entries separately. Don't blend them into a flowing paragraph, the separate structure forces completeness. Write all three entries for option A before moving to option B. Do not write the comparison ("compared to option A, option B.") at this stage. Each option gets argued on its own terms first.

Step 4: Check for asymmetric coverage.
Read back through. Do all options have roughly equivalent depth? Does your preferred option have a costs entry that is as specific as its buys entry? Do the alternatives have when it wins entries that are genuine? If the coverage is lopsided, rebalance before continuing.

Step 5: Write the steelman for each rejected option.
For every option you are not recommending, write one sentence: the strongest possible argument for choosing it, in the terms most favorable to it. If you cannot write this sentence, you do not understand the option well enough to reject it. Go back to step 1.

Step 6: Tag load bearing claims.
Go through each entry and tag the claims that, if wrong, would change the recommendation. Label them fact, estimate, or guess. If you find that a key claim is guess, decide: can you go verify it before publishing? If not, name the uncertainty explicitly in the doc, "we are guessing that X; if X turns out to be false, option B becomes more attractive."

Step 7: Draft the recommendation note (optional at this stage).
You do not need a recommendation in the options section, that belongs in the decision record (rung 5). But if you are writing a design doc that includes a recommendation, write a one paragraph note after the options block that states which option you are recommending, the primary criterion it wins on, and the key condition under which you would revisit that recommendation.

Step 5 is a checkpoint, not just a task, failing to write a steelman sends you back to the brainstorm.

Produce the artifact.

The options block. Copy this template and fill it in. Every bracketed item is required.

Notes on using the template:

The load bearing claims table at the end is the most important part to fill in honestly. If you cannot populate it with at least two rows, either the options are not genuinely different (in which case the comparison is not doing real work) or you have not been specific enough in your buys/costs analysis.

The do nothing option text in Option C above is a starting point, replace the bracketed items with specifics from your actual situation. Do not leave generic placeholder text in a published doc.

Keep each entry to four sentences maximum. If you find yourself writing more, ask whether you are explaining the option or arguing for it. Explanation belongs in the options section. Argumentation belongs in the recommendation.

Pitfalls.

Pitfall 1: Strawman alternatives
The tell: the alternatives have no when it wins entry, or when it wins is something absurd ("Option B wins if you are comfortable with losing data"). The costs are specific and alarming; the buys are vague and uninspiring. The options read like they were invented to lose.
Fix: write the when it wins entry first, before buys or costs. If you cannot complete that entry for an option, cut the option and replace it with one you can argue honestly.

Pitfall 2: Omitting do nothing
The tell: the options section contains two or three build/change options with no status quo baseline. The reader has no way to evaluate what inaction costs, which means they cannot evaluate whether any option clears the bar.
Fix: always include do nothing as an explicit option, argued honestly. If do nothing is genuinely untenable (a compliance deadline, a hard dependency failure), say so in the costs entry, that specificity is useful information, not obvious.

Pitfall 3: Unlabeled guesses presented as facts
The tell: the options section contains confident declarative claims about performance, timeline, or adoption with no indication of how certain they are. The claims happen to support the preferred option.
Fix: run the labeling pass (step 6 of the workflow) as a separate editing step after writing. Do not try to tag while writing, the tagging pass requires a different mental posture than the drafting pass.

Pitfall 4: False trichotomy (three flavors of one idea)
The tell: all three options are conceptually similar, three implementation approaches to the same general strategy. There is no option that challenges the framing of the problem, no option at a meaningfully different scope or cost level, no option that solves the problem through a completely different mechanism.
Fix: at the brainstorming stage (step 1), explicitly ask: "what option would challenge the premise of this whole discussion?" Add it to the list even if it feels wrong. Often it either surfaces a genuine alternative you had not considered, or it sharpens your articulation of why the shared assumption is correct.

Pitfall 5: Anchoring on the first option
The tell: the first option is the preferred option, and it is described in substantially more depth than the others. The reader's reference frame is set by the first option, and every subsequent option is evaluated against it rather than on its own terms.
Fix: list do nothing first. It has the advantage of being the obvious baseline, so leading with it feels natural rather than like a rhetorical trick. Alternatively, list options in reverse cost order (cheapest first) or reverse scope order, any principled ordering that is not "preferred first."

Pitfall 6: Costs asymmetry
The tell: the preferred option's costs entry is vague or short ("some engineering effort required"). The alternatives' costs entries are specific and vivid. This asymmetry is almost always unconscious, the author has spent more time thinking about what could go wrong with the options they don't want.
Fix: after writing all three entries, read only the costs sections for all options in sequence. If one costs entry is noticeably shorter or vaguer than the others, expand it. If you genuinely cannot think of specific costs for the preferred option, ask a skeptical colleague what they would be worried about.

Terms used.
Option: A distinct, genuinely different approach to the problem at hand. In a design doc, options are not rhetorical, they are real candidates that have been considered and argued on their own terms before being accepted or rejected.
Do nothing baseline: The option of keeping the current state, accepting current costs, continuing current behavior, making no change. Always available; should always be listed and argued honestly. Omitting it is a form of scope manipulation.
Steelman: The strongest possible formulation of an argument, especially one you intend to reject. The opposite of a strawman. Writing a steelman for a rejected option demonstrates that you understood it in its best form before deciding against it.
Strawman: A deliberately weak or distorted version of an argument, set up to be easily dismissed. In an options section, a strawman alternative is one described in its worst form so the preferred option looks better by comparison. Recognized easily by experienced reviewers; destroys trust in the analysis.
Confidence label (fact / estimate / guess): A tag on a claim indicating how well grounded it is. Fact: empirically established, not seriously disputed. Estimate: reasoned projection with an evidence base, where a reasonable person might arrive at a different number but not a wildly different one. Guess: genuinely uncertain assertion where evidence is thin or the analogy is imperfect. Load bearing claims, those that, if wrong, would change the recommendation, should always be labeled.
Anchoring: The cognitive effect where the first option presented sets the reference frame against which all subsequent options are evaluated. In options sections, anchoring happens when the preferred option is listed first and described in the most depth, biasing the reader before they have seen the alternatives.
False trichotomy: Three options that are presented as genuinely different but are actually variations of the same underlying idea, three flavors of one approach, differing only in degree or implementation detail. Produces the appearance of analysis without the substance.
Load bearing claim: A claim within the options analysis that, if false, would change which option is preferred. These claims warrant the highest scrutiny and should always be labeled by confidence level.
Blast radius: The scope of harm if an option turns out to be wrong or fails. An option with a small blast radius is recoverable; one with a large blast radius is a one way door. Relevant to the costs entry for each option.
When it wins: The real world condition under which a reasonable person would prefer a given option to the alternatives. The honesty test for an options section: if you cannot describe when a rejected option wins, you are not analyzing it, you are dismissing it.

Going deeper.

Read: Before you move to rung 5, re read your options section with one question in mind: "Could a reviewer reconstruct my reasoning from this, or does it only make sense if they already agree with me?" If the answer is the latter, the options section is not doing its job, it is asking reviewers to trust the conclusion rather than inspect the path.

Practice: Take a past decision, one that has already been made and implemented. Write the options section for it from scratch, including do nothing, with honest buys/costs/when wins for each. Then compare what you wrote to what actually happened. Where were your estimates off? What costs did you not anticipate? What did the do nothing option actually cost by not being chosen?

This is the best practice exercise because it removes the pressure of an open decision and lets you evaluate your analysis against ground truth.

Practice (live): For your next technical decision that would clear the bar from rung 2 (irreversible, wide reaching, or contested), write the options section before any discussion. Bring it to a colleague who will push back. Watch where they push. The places they push are the places your analysis was thinnest, and that is where the confidence labels and when it wins entries will have done the most to focus the conversation.

Bridge to Rung 5: A strong options section is one component of the canonical decision record. In rung 5 you will learn to assemble the full ADR spine: context (from rung 3) + options (this rung) + decision with status and date + honestly stated consequences. The options section you have built here slots directly into that structure. The main thing that changes is formality: in a standalone ADR, the decision is recorded as an immutable fact with a date, and the consequences (not just the anticipated costs, but what actually changes as a result of the decision) are named explicitly. Rung 5 also introduces the practice of supersession, what you do when circumstances change and the decision needs to be revisited, which depends on having an honest options record to look back at.

The options section doesn't stand alone, it's the load bearing middle of the ADR spine.


Part 9. The Decision Record.

The Decision Record: Problem, Options, Decision, Consequences.
The consequences section is where a record earns or loses its credibility: anyone can document a decision that worked out, only an honest writer documents what it costs.

Tier: Intermediate Lesson handle: A complete one page ADR using the four part spine, with a status and date, whose consequences section names at least two honest downsides or newly created problems.

Intuition.

Think about a receipt.

When you buy something, the receipt does four things and nothing else. It tells you what you bought, what you paid, when the transaction happened, and what the terms are going forward, including the return policy, which is the part nobody reads until they need it. The receipt is not a brochure. It does not try to convince you the purchase was a good idea. It does not list the features of the product or explain why the store is great. It is a dated, itemized, signed record of an exchange that already happened.

An Architecture Decision Record is a receipt for a decision.

Not a pitch deck. Not a retrospective blog post. Not a design doc still trying to convince people. A receipt: here is the context we were in, here are the options we evaluated, here is the choice we made and on what date, and here, and this is the part most people skip, is what it costs. What we gave up. What new problems we created. What we now owe the future.

The receipt metaphor earns its keep in another way: receipts are small. A receipt for a sandwich is not the size of a novel. It does not include the entire menu, the restaurant's history, or a philosophical defense of lunch. It covers one transaction, briefly and completely. An ADR that sprawls across dozens of decisions, hypothetical futures, and cascading "and also" considerations is not an ADR, it is a receipt that has eaten the whole filing cabinet.

And receipts are kept. You do not go back and alter a receipt to reflect your current feelings about the purchase. If you return the item, you get a new receipt, a supersession, that references the original. The history of the transaction is preserved. The record is immutable not because of some ideological commitment to immutability, but because the record's entire value is that it can be trusted. An alterable receipt is worthless; so is an alterable ADR.

That is the whole mental model for this lesson. Small, dated, itemized, kept.

What's actually happening.

The four part spine.

An ADR has four named sections. They are not decorative. Each section does one job that the others cannot do.

Context (assembled from rung 3) is the problem as it actually existed at the time of the decision. The pain and who, the forces pulling in different directions, the constraints that were real versus the ones that were preferences, the state of the world as it was on the day the decision was made. Context is written in the past tense or present at the time tense, because the world may have changed. Future readers need to see what you saw, not what you know now. Context is also where you can name any hard constraints, things that were not negotiable regardless of the option chosen. Without the context section, the decision is a conclusion floating in air. With it, a reader can evaluate whether the decision was sound given what was known, even if circumstances have changed.

Options (assembled from rung 4) is the honest menu. At minimum three real options, including do nothing. Each steelmanned, meaning written to make it look as good as it actually was, not sandbagged to make the chosen option look better by comparison. Options without steelmanning are not options, they are the illusion of a choice staged to make the conclusion feel inevitable. If a reader cannot look at Option B and say "I can see why a reasonable team would choose that," Option B was not written honestly. Each option should note what it buys, what it costs, and under what conditions it wins. Confidence labels (fact, estimate, guess) help readers calibrate how solid each claim is.

Decision is two sentences and a date. Which option you chose. Why, briefly, the single decisive factor that tipped the balance. And the date it was decided and who holds the status. This section is almost always the shortest, and that is correct. If the decision requires paragraphs to defend, the defense belongs in the options section as steelman, or it suggests the decision making process was incomplete. The decision section should be citable: you should be able to write "per ADR 0027, accepted 2024 03 14, we use X" and have that mean something.

Consequences is where the record earns its credibility.

Consequences: the credibility test.

Most people treat the consequences section as a place to restate the benefits of the chosen option in mildly different words. "This gives us better performance, enables future scalability, and simplifies the codebase." That is not a consequences section. That is the last slide of a sales pitch.

Real consequences are honest about three things:

First, the trade offs accepted. Every real decision involves giving something up. If you chose Option A, you did not get what Option B would have given you. Name that explicitly. "We accepted higher operational complexity in exchange for lower latency." "We gave up flexibility for this class of future requirements to get simplicity now." If there are no trade offs, the decision was not a real decision, it was an obvious move that did not need a record.

Second, the new problems created. This is the most important and most often omitted part. Decisions do not solve problems; they trade one set of problems for another, hopefully smaller, set. Choosing a particular data store does not eliminate data access concerns, it creates new ones specific to that store: migration patterns, consistency guarantees, backup procedures, vendor dependency. Writing those new problems down is not a sign of weakness in the decision. It is a sign of maturity in the writer. It tells the reader "we saw this coming, we accepted it, here is where to watch." It is the highest trust move available: demonstrating that you thought past the happy path.

Third, the ongoing obligations. Some decisions create work that does not end on the day of the decision. "Someone needs to own the migration path when this version goes end of life." "We have increased the cognitive load for new engineers onboarding to this subsystem." "This choice requires a design review if we ever expand to more than N clients." These are not reasons the decision was wrong. They are honest accountings of what the team signed up for.

A consequences section that lists only upsides tells every experienced reader exactly one thing: the author was trying to protect the decision, not document it. That protection has the opposite effect, readers stop trusting the record, and eventually stop reading records at all.

Status and the lifecycle.

Every ADR has a status field, and the status is not cosmetic.

Proposed means the record is in review. The decision has not been made; the document is a proposal for a decision. This is the state during the review period. It tells reviewers "this is still live for input." It tells casual readers "this may change."

Accepted means the decision is made. The record is now fixed. Work can proceed on the basis of this decision. The date of acceptance belongs next to or just below the status field. That date is not a formality, it is part of the citation. "We made this call in March 2024" has different weight than "we made this call in December 2021" when you are auditing whether the decision still makes sense.

Superseded means a newer decision has replaced this one. The superseded record is not deleted. It is not edited. It gets a note at the top: "Status: Superseded by ADR 0041 (2025 09 02)." The reasoning that led to the original decision is still there. Future readers can trace the whole arc: what we thought in 2024, what changed, what we decided in 2025, and why. That trace is the entire value of keeping records at all. If you delete or silently edit superseded records, you have the appearance of a paper trail without the substance of one.

Deprecated is a softer form of superseded, for decisions that are no longer applicable but not directly replaced. A technology was retired. A product line was shut down. A constraint was lifted. The record is still kept, still readable, but marked as no longer operative.

The lifecycle is: Proposed becomes Accepted becomes (Superseded or Deprecated). That is the whole state machine. You cannot go backwards. An accepted record is not un accepted; it is superseded by a new one that may well reverse it. This is not bureaucracy. It is the thing that makes the records worth keeping.

There is no arrow back to Proposed or Accepted, the only way to change a decision is a new record.

Immutability via supersession.

This principle is worth slowing down on, because the impulse to edit in place is strong and feels harmless.

Imagine you made a decision eighteen months ago, accepted it, documented it. The world has changed. The decision was reasonable then but is wrong now. The obvious move seems to be: open the ADR, update it to reflect current reality, commit the change.

The problem is that anyone who cited that ADR, in code comments, in other design docs, in meeting notes, in Slack threads, is now citing something different from what they cited. The link is the same but the content changed. Future readers reading the original citation see a document that does not match what the original citer was responding to. The history of how the team's thinking evolved has been erased.

More practically: the people who disagreed with the original decision, who accepted it in the spirit of disagree and commit, who said "okay, the record says we go this way, I'll trust the process", they are now owed an explanation. The decision changed. The process that changed it should be visible. A new record that supersedes the old one gives them that visibility.

Immutability via supersession is not about being precious about old files. It is about maintaining the trustworthiness of the record system. Once you establish that old records can be quietly changed, every record becomes suspect. How do I know this is what you decided in 2023, and not what you decided to claim you decided in 2023 after seeing how things turned out?

Neither record is deleted or rewritten, the old one gets a pointer, the new one gets a citation.

Single purpose.

One decision per record.

Not "the database choice and the caching strategy and the session management approach." Not "all the infrastructure decisions we made during Q3." One decision, its context, its options, its conclusion, its consequences.

The reason is not aesthetic. It is practical in at least three ways.

First, a multi decision record cannot be superseded cleanly. If you later want to reverse only the caching strategy, you need to supersede the whole document, but the database choice in that same document is still valid. You end up writing a new record that says "supersedes ADR 0012 except for the database section," which is a mess. Single purpose records supersede cleanly: ADR 0019 supersedes ADR 0007. Done.

Second, a multi decision record cannot be reviewed in a sitting. The ADR format earns its name partly because it is short. Reviewers will read a one page record in the time it takes their coffee to cool. They will save a ten decision document for later, and later often means never. The format's velocity advantage disappears the moment a record tries to cover too much ground.

Third, a multi decision record gets cited but not read. "We made these choices in the big Q3 infra doc" is a citation that tells you nothing about which choice applies to which question. Single purpose records are directly citable: "ADR 0027 says we use X for this class of problems."

Focus is not a constraint on thoroughness. It is the thing that makes thoroughness possible: one context, one set of options, one decision, one honest set of consequences, fully developed, rather than ten decisions each developed at a tenth of the depth.

Brief history of the format.

The ADR format has a lineage in the software craft community going back at least to the early 2010s, associated most often with Michael Nygard's writing on lightweight decision records. The core insight was that architecture decisions were consistently being made and consistently being forgotten, not because engineers were irresponsible, but because there was no standard, lightweight place to put them. Heavyweight formal architecture documents were too costly for most decisions; leaving decisions implicit in code and conversation meant new team members had no way to understand why things were the way they were.

The four part spine, context, options, decision, consequences, was a deliberate simplification. It captured everything necessary for a decision to be recoverable and nothing that made the format costly to maintain. The result has been widely adopted in forms that vary in small ways (some teams add a "drivers" or "decision makers" field; some add a structured options table) but share the essential structure.

What matters is not the specific field names or the exact template. What matters is the practice: record decisions when they are made, in a standard place, with honest consequences, kept immutably. The specific format is a vehicle for that practice, not the practice itself.

The workflow (copy this).

Follow these steps each time you write an ADR.

Step 1: Confirm this decision earns a record.
Run the doc worthiness check from rung 2. Is this decision irreversible or hard to reverse? Does it affect multiple teams, components, or future engineers? Is there genuine contention about the right answer? If yes to any of these, proceed. If it is a two way door that affects only you and can be undone in an afternoon, a Slack message may be enough.

Most everyday decisions fall through both questions to "no", the record is for the ones that don't.

Step 2: Assign a sequential identifier and title.
ADR NNNN, where NNNN is the next number in sequence. Title should be a decision statement, not a topic: "Use PostgreSQL for the billing database" rather than "Database selection." The title should read like a headline that tells you the outcome, not a question waiting to be answered.

Step 3: Set status to Proposed and record today's date.
You will change the date to the acceptance date when the decision is made. For now, Proposed + today's date lets reviewers know this is live.

Step 4: Write the Context section.
Describe the situation that forced a decision. Name the pain: who is experiencing it, in what form. List the forces, the competing pressures that make this non obvious. Name any hard constraints that were non negotiable. Write in present at the time tense. Do not smuggle the solution into the problem statement. If you find yourself writing "we need to choose X because." in the context section, stop, that belongs in the decision section.

Step 5: Write the Options section.
At minimum three genuine options, including do nothing. For each: what it buys, what it costs, when it wins. Steelman each one. Label uncertain claims as estimate or guess rather than presenting everything as established fact. Resist the urge to make the non chosen options look obviously bad, if a reader cannot see why someone would choose each option, you have not steelmanned.

Step 6: Write the Decision section.
State the chosen option plainly. One or two sentences on the decisive factor. Do not re argue the case; the case was made in the options section. Do not apologize for the decision or hedge excessively. The decision section should be confident and brief.

Step 7: Write the Consequences section, force two honest downsides.
Start by listing the benefits, briefly. Then stop and ask: what did we give up? What new problems did we create? What obligations does this create going forward? Write at least two honest downsides or newly created problems. If you cannot name two, you have not thought through the decision fully enough to record it. If writing the downsides makes you want to revisit the decision, do that now, not after acceptance.

Step 8: Trim to one page, one decision.
Read the whole record. If it is longer than roughly one screen or a dense printed page, look for what to cut. Cut restating things already established. Cut hedges and qualifications that do not add information. Cut options that were never seriously considered. If the record is covering multiple decisions, split it. One decision. One page.

Step 9: Circulate as Proposed.
Share with reviewers. Give them a specific ask: is there an option you didn't consider? Is any context wrong or missing? Is there a consequence we didn't name? A specific ask gets you signal; an open ended "PTAL" gets you rubber stamping.

Step 10: Accept with a date.
When the decision is made, change status to Accepted and set the date. From this point, the record is immutable. If the decision later changes, write a new ADR that supersedes this one, do not edit this one.

Produce the artifact.

Usage notes on the template:

The status line is not optional. "Proposed" tells reviewers the decision is live for input. "Accepted" with a date makes the record citable. Without status and date, the record is an undated assertion that could have been written yesterday or three years ago.

The Options section benefits from parallel structure, the same three questions for each option. Parallel structure lets readers compare options directly rather than hunting for the relevant claim in each option's prose.

The Consequences section has four named subsections deliberately. If you only write "Consequences:" and a bullet list, the benefits tend to crowd out the trade offs and new problems. Named subsections make the omissions visible: if the "New problems created" subsection is blank, that blankness is conspicuous and invites scrutiny.

The template fits on one page if you keep each bullet to one or two sentences. If it is spilling across three pages, something is wrong, either the scope is too broad (split it), or each section has become an essay (tighten it).

Pitfalls.

Pitfall 1: Upside only consequences
The tell: the consequences section lists three or four benefits and nothing else. Every bullet starts with "This enables," "This gives us," or "This improves." There is no mention of trade offs, new problems, or ongoing obligations.
Fix: After writing the benefits, treat the section as incomplete until you have named at least two honest downsides. Ask explicitly: "What did we give up?" and "What new problem did we create?" If you cannot answer either question, you have not thought about the decision carefully enough to record it. A consequences section that reads like a product brochure tells experienced readers the record cannot be trusted.

Pitfall 2: Editing accepted records in place
The tell: the record has status "Accepted" and a date, but the content has clearly been updated after the fact, context references events that postdate the acceptance date, or the decision section has been hedged in ways that suggest second guessing. Sometimes it is more subtle: a small clarification that quietly shifts the meaning.
Fix: Once a record is accepted, it is frozen. Small typo corrections are fine. Substantive changes require a new record. If the decision has changed or the context has materially shifted, write a new ADR that supersedes the old one. Put a note at the top of the old one pointing to its successor. Preserve the original. The integrity of the system depends on accepted records being exactly what they said on the day they were accepted.

Pitfall 3: Deciding ten things in one record
The tell: the title is vague ("Infrastructure Architecture for Q3"), the context section mentions several unrelated pain points, the options section has different options for different sub problems mixed together, and the decision section says "we will use X for A, Y for B, and Z for C."
Fix: Split. Each distinct decision gets its own record. The splitting criterion is: can this decision be superseded independently? If you later change only one of the three choices, can you write a clean supersession? If not, split now. The work of splitting is less than the confusion of maintaining a record that can never be cleanly superseded.

Pitfall 4: Missing status or date
The tell: the record has a title and four sections but no status field, or no date, or just "Date: TBD." Readers cannot tell whether this decision was made, is under consideration, or was abandoned. The record gets cited inconsistently, some people treat it as settled, others as still open.
Fix: Status and date are part of the record, not metadata you add later. Put them at the top, in the template, from the first draft. Proposed + today's date is fine. Accepted + acceptance date is the goal. Never leave a record in circulation without a status.

Pitfall 5: Consequences that are just restated benefits
The tell: the trade offs section says things like "We accept that this approach requires PostgreSQL knowledge, which our team already has." That is not a trade off, it is a non cost. Or the "new problems created" section says "We will need to write tests for this, which is good practice anyway." That is not a new problem; it is an obligation that would exist regardless of this decision.
Fix: A trade off names something you gave up or took on that has a real cost, something another reasonable option would not have required. A new problem names something that did not exist before this decision and now requires active management. If the item you are listing would be true no matter what decision you made, it is not a consequence of this decision specifically and should not be in the consequences section.

Pitfall 6: The options section as a foregone conclusion
The tell: Option A (the chosen one) has four substantive bullets under "Buys" and one vague sentence under "Costs." Options B and C have two sentences total and are described in terms that make them obviously wrong. The steelmanning is performative rather than genuine.
Fix: Read each option and ask whether a reasonable engineer could advocate for it given what you wrote. If they could not, the option has not been steelmanned. Go back and find the strongest case for each non chosen option, the scenario in which it wins, the team profile or constraint set that would have led a rational decision maker to pick it. Write that. It does not change the decision; it makes the record honest.

Terms used.

ADR (Architecture Decision Record): A short, structured document that records a single significant architecture or engineering decision: the context that forced it, the options considered, the decision made, and the consequences accepted. Intended to be small, dated, and immutable once accepted.

Consequences: The section of an ADR that names what the chosen option buys, what it costs, what new problems it creates, and what ongoing obligations it introduces. The credibility test for the record, a consequences section listing only upsides signals a sales pitch rather than an honest record.

Deprecation: A status assigned to a decision record that is no longer operative but has not been directly replaced by a new decision. The decision is kept for historical reference, marked as no longer active.

Immutability: The property of an accepted ADR that it is not edited in place after acceptance. Corrections are made by writing a new record that supersedes the old one. Immutability is what makes records trustworthy as citations.

Option: One of the genuine alternatives considered in a decision. A real option is steelmanned, written to show the strongest case for it, not sandbagged to make the chosen option look better by comparison.

Proposed / Accepted / Superseded status: The three primary states of an ADR's lifecycle. Proposed means the decision is under review. Accepted means it has been made and is operative. Superseded means a newer decision has replaced it. Each state has specific implications for how the record should be treated.

Single purpose record: An ADR that covers exactly one decision. Single purpose records can be superseded cleanly, reviewed in a sitting, and cited precisely. Multi decision records suffer on all three dimensions.

Status: The field on an ADR that indicates where the decision is in its lifecycle. Not cosmetic, it tells readers whether the decision is live for input (Proposed), settled (Accepted), or replaced (Superseded/Deprecated).

Steelman: Writing the strongest honest case for an option, not the weakest case, the opposite of a strawman. Options sections require steelmanning to give reviewers a genuine choice rather than a staged conclusion.

Supersession: The mechanism by which an accepted ADR is replaced. A new ADR is written, explicitly referencing the one it supersedes. The old record gets a header note pointing to the new one. Neither record is deleted. The history of the team's thinking is preserved.

Do nothing baseline: The option of maintaining the current state rather than making any change. Always included in an honest options section. Sometimes the right answer; always a legitimate choice that should be evaluated honestly rather than dismissed.

Forces: The competing pressures present in the context of a decision, technical, organizational, operational, financial, that explain why the decision was non obvious. Named in the context section.

Context: The section of an ADR that describes the situation at the time of the decision: the pain, the forces, the constraints. Written as the world was then, not as it is now. The foundation without which the decision cannot be evaluated by future readers.

Going deeper.

You have built the complete record: context grounded in the real situation, options honestly weighed, a decision stated plainly with status and date, and consequences that name the costs without flinching. The artifact is technically correct.

But a technically correct record in a document that real reviewers skip or skim unproductively is a decision that nobody checks. Status says Accepted; reviewers rubber stamped; important objections were never surfaced.

Rung 6 addresses this: writing so reviewers can actually review. That means structuring the document so the most important information reaches readers who skim, using the inverted pyramid so a one minute reader comes away with the decision and the decisive trade off. It means giving every reviewer a specific, tiered ask, blocking, optional, FYI, rather than a generic "PTAL" that produces noise or silence in roughly equal proportions. And it means using numbers over adjectives, explicit scope statements, and a summary that can be read in ninety seconds and understood in full.

The four part spine from this lesson is the content skeleton. The next rung is the presentation layer, the difference between a record that is technically complete and one that actually gets read, challenged, and trusted.

Read: Michael Nygard's original writing on lightweight architecture decision records is the lineage source for this format, search for "Documenting Architecture Decisions" (2011). Jochen Mader and others have extended the format in the adr tools and MADR projects, which are worth reading once the core discipline is solid.

Practice: Take a decision your team made in the last six months that was not formally recorded. Reconstruct an ADR for it: what was the context at the time, what options existed (including do nothing), what was actually decided and when, and what consequences, especially downsides, have emerged since. Note how the exercise reveals gaps in collective memory. That gap is what ADRs prevent prospectively.

Bridge to rung 6: Write a one paragraph summary of your ADR, then read it as if you are a time pressed senior engineer who will decide in thirty seconds whether to read the rest. Does the most important information, the decision and the key trade off, survive that cut? If not, rung 6 teaches you how to restructure so it does.


Part 10. Writing For Reviewers.

L06, Writing So Reviewers Can Actually Review.
A correct decision buried in an unreadable doc is a decision nobody will check. The best analysis in the world fails if reviewers can't find the conclusion, can't tell what they're being asked, and bounce off a wall of prose after two paragraphs.

Tier: Intermediate Lesson handle: A restructured doc: decision and rationale on top, scope and non scope stated, three adjectives replaced with numbers, open questions framed as asks, and a per audience reviewer ask line.

Intuition.

Pick up any newspaper, a physical one, broadsheet, ink on paper. Notice where the story is. The headline tells you the event. The first paragraph tells you who, what, when, where, and why. The second paragraph gives you the most important supporting detail. By the third paragraph you already have enough to make sense of the story if you fold the paper and walk away.

This is the inverted pyramid, journalism's oldest structural rule. The most important information sits at the top. Less critical context, supporting evidence, and background fill the middle. Fine grained detail, methodology, and edge cases sink to the bottom. The shape is upside down compared to how people naturally write, where you build toward a conclusion, because readers don't read to the end. Editors cut from the bottom when they run out of column inches and the story still makes sense. Readers fold the paper after three paragraphs and the story still made sense. The structure is designed for a world where readers quit early.

Your design doc or ADR lives in exactly that world. The engineering manager has twelve tabs open. The principal engineer is on her third review of the day. The person you most need to read carefully, the one who knows where the bodies are buried in the legacy service, has fifteen minutes before her next meeting. None of them will read to the bottom before they form an impression. Many will not reach the bottom at all.

The inverted pyramid tells you: put the lede first. In journalism the lede is the opening sentence that carries the whole story. In a design doc, the lede is the decision and the one paragraph rationale for it. Everything else, the detailed options analysis, the migration plan, the rollback strategy, is supporting material for readers who want to go deeper. The ten minute skimmer and the all the way down reader should both leave with the same understanding of what was decided and why. The skimmer gets it from the top. The deep reader gets it confirmed and amplified by the rest.

What's actually happening.

The default structure and why it fails.

Most first draft design docs follow a narrative arc: background, context, problem statement, options considered, analysis, recommendation. This is the shape of a detective story, you see all the clues, follow the reasoning, and reach the conclusion at the end. It feels satisfying to write. It's how you actually thought through the problem.

It is a terrible structure for review.

By the time a reviewer reaches your recommendation on page four, they have accumulated their own model of the problem and the options. That model may not match yours. They may have pre committed mentally to a different conclusion. They may be tired. They may have skimmed the middle because it was dense, and now they're reading the recommendation with gaps in their understanding. Worse: if they disagree with the recommendation, they have to flip back through the document to find the evidence they want to dispute, and they're doing this while already in a defensive headspace.

The inverted pyramid fixes this by front loading the conclusion. The reviewer reads the decision first, forms a reaction, then reads the supporting material with a specific question in mind: "does the reasoning hold up?" That's a much more productive cognitive mode than reading forward hoping to understand what you're supposed to think.

Decision and rationale at the top.

The first substantive section of any reviewer ready doc should answer two questions in plain English:
What are we doing?
Why this and not something else, in one paragraph?

"We are migrating the notification service from polling to webhooks. Polling at our current scale generates roughly five hundred thousand unnecessary HTTP calls per hour, burdens the provider's rate limit, and adds up to three seconds of latency on low traffic events. Webhooks eliminate the idle polling entirely, reduce provider API calls to actual events only, and bring latency to near real time. The migration risk is manageable because we can run both transports in parallel during rollout."

That paragraph is the whole story. A reviewer who reads only that paragraph knows what you decided and why. Everything that follows, the options analysis, the implementation plan, the risk register, is supporting detail. The document structure communicates: "if you trust this summary, you're done; if you want to verify it, keep reading."

Put the decision in a visually distinct block, a TL;DR box, a bolded summary table, a clearly labeled section titled "Decision" or "The Short Version." Make it impossible to miss on a skim.

Layers going downward.

After the decision and rationale block, the rest of the document can follow a natural layering:
What this changes, the immediate operational reality: systems affected, teams notified, timeline
Options considered, the full analysis (which rung 4 and 5 taught you to write honestly)
Consequences and tradeoffs, what you're accepting by choosing this path
Implementation notes, how the decision gets executed
Open questions, decisions that remain to be made (more on these below)
Appendices, raw data, benchmarks, rejected alternatives in full detail

Each layer down is less essential to the core decision and more detail for specific audiences. The engineering lead cares about the top three layers. The team doing the implementation cares about layer four. The future engineer reading this in eighteen months cares about all of it, including the appendices. Structure for the skim then drill pattern: quick readers stop where they have enough; deep readers drill wherever the summary raises a question.

Each layer down is less essential to the core decision and reaches a narrower slice of readers.

Concreteness: numbers over adjectives.

This is the single most consistently violated rule in design docs, and it does more damage to review quality than almost anything else.

Adjectives, slow, fast, large, expensive, complex, significant, are placeholders for measurements. They feel precise when you write them because you have a concrete thing in your head. The reviewer does not share your head. "Slow" to you might mean "takes two seconds on a bad day." "Slow" to the reviewer might mean "takes thirty seconds intermittently." These are different problems with different solutions, and the word "slow" obscures the difference entirely.

Worse, adjectives invite argument that goes nowhere. "I don't think this is that slow." "Well, I do." That exchange has no resolution because there's no measurement to point at. Replace every adjective with a number and the conversation becomes concrete: "p99 latency is currently 400ms against a 100ms budget." Now there's something to agree or disagree about. Now the reviewer can ask a productive question: "Is the 100ms budget firm, or is that aspirational?" Now the analysis has a claim that can be checked.

The discipline is not about achieving false precision. It's about being honest about what you know and how you know it. If you don't have a measurement, say "we estimate roughly X based on Y." That's a confidence label, it tells the reviewer you're inferring, not measuring, and they can weigh it accordingly. The rung 4 lesson introduced confidence labels (fact / estimate / guess) for exactly this reason. Use them here too.

Named tradeoffs work the same way. "This approach is more expensive" is hand waving. "This approach adds approximately twenty dollars per month in infrastructure cost at current load, scaling linearly with event volume" is a named tradeoff. One invites vague pushback. The other invites a real conversation: "Is twenty dollars per month acceptable? At what event volume does it become a problem?" That is the conversation you want to have.

Scope: state what the doc decides and what it doesn't.

Every design doc has a blast radius, the set of things it changes or commits to. Reviewers naturally try to expand that blast radius during review because adjacent decisions feel related. "While we're at it, should we also rethink the retry policy?" "This seems like a good time to address the authentication model." These expansions are not always wrong, but they're almost always unproductive during a focused review. They convert a tractable decision into an open ended architectural session.

The antidote is an explicit scope section that names both what the document decides and what it explicitly does not decide.

In scope: how the notification service delivers events to subscribers; the transport protocol; the retry logic for failed deliveries; the monitoring and alerting model during rollout.

Out of scope: the authentication model for webhook endpoints (tracked separately in issue number 4421); rate limiting strategy for subscriber endpoints (deferred to Q3 planning); the notification schema format (no change proposed).

The out of scope list is doing real work. It preemptively closes the feature arms race by saying: "we know that thing exists; we deliberately chose not to decide it here; if you want to discuss it, open a separate thread." A reviewer who would otherwise derail the discussion with "but what about authentication?" now sees that authentication is acknowledged and deferred. They can note it, accept the deferral, or raise an objection to the deferral, but the objection is now specific ("I think authentication must be decided before this") rather than diffuse ("there are a lot of open questions here").

Non scope also protects the record. Six months from now, when someone asks "did this doc cover authentication?", the answer is explicit: no, deliberately, see issue number 4421. Without it, the absence of coverage is ambiguous, was it overlooked, or intentionally deferred?

Open questions as asks, not musings.

Most design docs accumulate a section called "Open Questions" that reads like a list of things the author is vaguely worried about. "Will this work at scale?" "How should we handle failures?" "What's the rollout plan?" These are not open questions in the useful sense. They're anxieties dressed as questions. They invite no specific response.

An open question that serves review has three properties:
It names a specific decision that someone needs to make.
It names the owner, who is being asked to decide.
It states the consequence of not deciding, why it matters before the doc is accepted.

Compare:
Musing: "What happens if the subscriber endpoint is down?"
Ask: "We need a decision from the platform team on whether dead letter queue depth should be capped, and if so, at what threshold. This must be settled before we finalize the retry policy in section 4."

The second version gives the platform team a concrete ask. It gives the author a blocking condition. It gives all reviewers a reason to care about the answer. When the question is answered, it gets updated or closed, the doc doesn't stay perpetually unresolved.

If a musing can't be turned into an ask, if you genuinely can't name a decision, an owner, or a consequence, it probably belongs in a footnote or a risks section rather than the open questions list. Open questions are decisions waiting to be made. Musings are uncertainties that don't require a decision. Keep them separate.

A musing that fails any of the three tests belongs in a footnote, not the open questions list.

The reviewer ask: the most underused move in design docs.

Here is a failure mode that almost every engineer has experienced but few have named: you send a design doc for review. Three people respond. One writes four paragraphs about a typo in the options table and a mild preference for a different variable name. One approves with a heart emoji. One, the person whose architectural concerns could actually sink the project, says nothing.

The problem is not that reviewers are bad at reviewing. The problem is that you didn't tell them what you needed. Reviewers default to the path of least resistance: they comment on what's easy to comment on (surface details, preferences, wording) and they stay quiet about things they're uncertain about (high stakes architectural judgment calls where they might be wrong). They rubber stamp when they don't know the stakes. They nitpick when they don't know what else to do.

The reviewer ask move is simple: at the top of the doc, or at the top of each major section, tell each audience what kind of feedback you need from them, in one of three categories.

Blocking objection, "I need you to tell me if this decision has a flaw that would cause us to reverse it. If you see such a flaw, please say so explicitly and we will not proceed until it's resolved."

Optional opinion, "I'd value your perspective on this but it will not hold up the decision. Please comment if you have a strong view; silence is fine."

FYI, "You need to know this is happening, but I'm not asking for feedback. You can reply if you want, but please don't feel obligated."

These categories serve everyone. The reviewer knows what's expected of them and can calibrate their effort accordingly. The author knows which responses can block progress and which can be incorporated later or set aside. The team watching the thread knows which comments are substantive objections and which are expressions of preference.

The blocking vs optional distinction also changes the quality of blocking objections. When reviewers know that a blocking objection is a real escalation, that it will actually hold up the decision, they are more careful about raising one. They will not object lightly. They will make sure their objection is substantive. Conversely, they will feel more permission to raise a genuine blocking concern, because they know the mechanism exists and the author asked for it.

Naming the ask type up front tells each reviewer how much scrutiny is actually expected of them.

A reviewer ask might look like this in the doc:

This table takes five minutes to write. It can save hours of confused back and forth and prevent the specific failure mode where a blocking concern goes unraised because the right person didn't know they were being asked.

Skimmability mechanics.

Structural skimmability is not decoration. It's how the document serves both the ten minute reader and the deep reader simultaneously.

Headers mark the seams between layers. A reader who wants to jump from the decision summary to the options analysis can do so without reading everything in between. Headers should be descriptive enough to navigate by, "Options considered" is better than "Section 3"; "Why not stay on polling?" is better than "Option 2 rejected."

Summary tables compress parallel information. If you have three options, a table with columns for cost, latency impact, and migration complexity lets a reader see the comparison at a glance before reading the detailed analysis. The table is not a replacement for the analysis, it's a navigation aid.

Bolded decisions and key claims let a reader skim for conclusions without reading every sentence. Bold sparingly, bold everything and nothing stands out. Bold the decision in each section. Bold the specific number that justifies a claim. Bold the explicit consequence of a tradeoff.

Short paragraphs reduce the cognitive load of entry. A paragraph that is six sentences long requires a commitment to read. A paragraph that is three sentences long looks tractable. When you have a long chain of reasoning, break it into labeled steps or a short numbered list. The content is the same; the apparent difficulty drops.

The goal is a document where a reader can navigate to any section, read two paragraphs, and understand the substance of that section without having read everything before it. That's a high bar, you won't always reach it, but aiming for it forces clarity that benefits every reader.

The workflow (copy this).

Follow these steps in order. Earlier steps often expose problems that change later steps, so resist the urge to polish before the structure is right.
Write the body first. Don't worry about structure yet. Get the context, options, analysis, and recommendation onto the page in whatever order they come out. This is the draft, it doesn't need to be pretty.
Lift the decision to the top. Find the sentence or paragraph where you state your recommendation and move it to the very beginning of the document. Write a one paragraph rationale immediately after it. Now read just those two elements. Does a first time reader know what you decided and why? If not, rewrite until they would.
Add the TL;DR block. Above the decision paragraph, add a visually distinct summary block. Three to five bullet points max. Each bullet answers one of: what we decided, why, what changes, what it doesn't change, who needs to act.
Write scope and non scope. List what this document decides. Then list at least three things it explicitly does not decide, with a pointer to where those decisions will be tracked if known. If you can't think of three non scope items, you haven't thought about the blast radius carefully enough.
Numberize the adjectives. Read through the document and flag every evaluative adjective: fast, slow, large, small, expensive, cheap, complex, simple, significant, minor. For each one, replace it with a measurement or, if you don't have one, a labeled estimate. "Expensive" becomes "approximately forty dollars per month at current load (estimate)." "Slow" becomes "p99 latency around 400ms, against our 100ms budget (measured last Tuesday)."
Convert musings to asks. Find the open questions section. For each item, ask: does this name a specific decision, an owner, and a consequence? Rewrite the ones that do. Move the ones that don't to a risks or notes section. Delete the ones that are really just restating something already addressed in the body.
Add reviewer ask lines. Identify who will review this document. For each audience, individual or group, assign a category: blocking objection, optional opinion, or FYI. Write the reviewer ask table at the top of the document, before the TL;DR.
Do a skim pass. Read only the headers, the bolded text, and the first sentence of each paragraph. Do you get the full story? If a section is opaque from the first sentence, rewrite the first sentence to carry the section's conclusion.

Produce the artifact.

This is the reviewer ready doc skeleton. Copy it and fill in the brackets.

Pitfalls.

Pitfall 1: Burying the conclusion
The tell: Your document reads like a mystery novel, the recommendation appears on page four after extensive setup. Reviewers who skim report not being sure what you decided.
Fix: Move the decision to line one. The first sentence of the document should be the answer, not the question. Every other sentence supports, explains, or qualifies that answer.

Pitfall 2: Wall of text
The tell: Sections are three or four unbroken paragraphs with no headers, no bolding, no visual breaks. Reviewers describe the doc as "hard to get through" or "dense" without being able to say why.
Fix: Break every argument into its smallest separable claims. Put each distinct point in its own paragraph. Add descriptive headers at every logical seam. Use a list when you have three or more parallel items.

Pitfall 3: Adjectives standing in for measurements
The tell: The doc uses words like "significant," "minimal," "fast," "large," or "expensive" without numbers. Reviewers ask follow up questions like "how slow is slow?" or "what's the actual cost difference?"
Fix: Flag every evaluative adjective before you send the doc. Replace each with a number. If you don't have a number, write an estimate with a confidence label: "roughly X (estimate based on Y)." If you have no basis for even an estimate, say so: "we don't have a measurement here yet."

Pitfall 4: Missing non scope
The tell: The review thread fills up with adjacent questions the doc didn't intend to address. The discussion expands to cover three different decisions at once. Nothing gets decided.
Fix: Before sending, write down five things this doc deliberately does not decide. Put them in an explicit out of scope list. For each one, name where that decision will be made if you know it. Reviewers who want to raise those topics now have a clear place to be redirected.

Pitfall 5: Open questions left as vibes
The tell: The open questions section is a list of anxieties: "Will this scale?" "What if it fails?" "Should we revisit the schema?" No owner, no deadline, no decision stated.
Fix: For each item in open questions, answer three questions: what specific decision needs to be made, who is being asked to make it, and what happens if it isn't resolved before the doc is accepted. If you can't answer all three, the item doesn't belong in open questions.

Pitfall 6: Not telling reviewers the ask
The tell: You send the doc with a message like "please review" or "thoughts welcome." One reviewer approves instantly. Another spends forty five minutes on wording. The person with the most relevant technical depth doesn't respond.
Fix: Write the reviewer ask table. For each audience, name the ask type explicitly. "I need a blocking objection or explicit approval from the platform team by Thursday" is a concrete ask. It sets expectations, focuses effort, and surfaces blocking concerns before they become last minute blockers.

Pitfall 7: Over formatting that hides the signal
The tell: The doc has headers at every paragraph, excessive use of bold, tables for everything, and a color coded priority system. Reviewers report that it looks thorough but they can't tell what actually matters.
Fix: Format serves navigation, not performance. Bold the decision, not the context. Use tables for genuine comparisons, not for single column lists. Add headers at logical seams, not every two sentences. The question is: if a reviewer reads only the bold text and the headers, do they get the story? If yes, the formatting is working. If no, something important is hiding in prose.

Terms used.
Inverted pyramid, A document structure borrowed from journalism in which the most important information appears first and supporting detail fills in downward. Designed for readers who may stop reading at any point and still need the essential information.
TL;DR, "Too long; didn't read." In a design doc, the TL;DR is a brief summary block at the top, typically three to five bullets, that gives the full story to readers who won't read the whole document. It is not a teaser; it should actually contain the conclusion.
Scope / non scope, Scope is the set of decisions a document explicitly addresses. Non scope (also called non goals, out of scope) is the explicit list of related decisions the document deliberately does not make, often with a pointer to where those decisions will be handled. Non scope prevents adjacent topics from colonizing the review.
Blocking objection, A category of reviewer feedback that indicates a concern significant enough to prevent the document from being accepted until it is resolved. A blocking objection is not a preference or a question, it is a claim that the decision as stated has a flaw that must be addressed.
Optional opinion, A category of reviewer feedback that is welcome and may influence the decision, but will not hold up acceptance. Reviewers in this category are encouraged to comment but not obligated to do so.
FYI feedback, The lightest category of reviewer engagement: the reviewer needs to know the decision is being made, but is not being asked to review or respond. FYI recipients can comment if they wish, but silence is an acceptable response.
Open question (as ask), A remaining decision that must be made before the document can be fully accepted, framed with a specific decision to be made, an owner, and a consequence for not resolving it. Distinct from a "musing," which is an unresolved uncertainty that doesn't require a decision.
Skimmability, The property of a document that allows a reader to understand its structure and key conclusions by reading only headers, bolded text, and opening sentences, without reading every word. High skimmability serves both quick readers and deep readers by making the document's shape legible at a glance.
Rubber stamping, Approving a document without meaningful review, typically because the reviewer didn't know what specific feedback was needed, the stakes weren't clear, or the path of least resistance was a quick approval. The reviewer ask move exists partly to prevent rubber stamping by making the ask explicit.

Going deeper.

Read: Any good writing on journalistic structure will reinforce the inverted pyramid. The principle transfers directly from news writing to technical documentation, lede first, most important claim first, always.

Practice: Take a design doc or ADR you've written in the past, or a draft you're working on now, and apply the nine step workflow. Focus especially on steps two (lift the decision) and five (numberize the adjectives). Those two steps alone will make a measurable difference in review quality.

Practice: The next time you send a doc for review, write the reviewer ask table before you hit send. Pay attention to what happens. Do you get more targeted feedback? Do blocking concerns surface earlier? Does the rubber stamp rate drop?

Bridge to Rung 7: A readable doc is a precondition, not an end state. You can write a perfectly structured, concrete, skimmable document and still walk into a review where the room is divided, the objections are entrenched, and no one leaves with a shared decision. Rung 7 addresses that situation directly: how to use the document itself as a convergence tool, how to set decision criteria before options so bikeshedding can't take hold, how to steelman the strongest objection inside the doc so it loses its power to derail, and how to earn buy in that the dissenters can genuinely live with rather than a forced consensus that unravels at implementation. A well structured doc opens the door. Rung 7 teaches you how to walk through it with a divided group.


Part 11. Closing Bikeshedding Buy In.

L07, Closing Bikeshedding and Earning Buy In.
Winning a vote isn't buy in: buy in is a decision the losers can live with, and a doc is the most reliable tool for getting there.

Tier: Advanced Lesson handle: A contested decision doc with criteria stated before options, the strongest objection steelmanned and answered in doc, a two way/one way door classification, and a named log of objections with their resolutions.

Intuition.

Picture a committee responsible for approving the construction of a nuclear power plant. The agenda item is enormous, reactor design, coolant systems, containment protocols, regulatory compliance. The committee approves it in eleven minutes. Nobody has a strong opinion; the subject is too large and too technical and too unfamiliar for casual argument to gain traction. The committee moves to the next item: the design of the employee bicycle shed. Should the roof be aluminum or asbestos cement? Should it be painted red, blue, or green? Should the bicycle hooks be horizontal or vertical? Now everyone has a view. The meeting runs ninety minutes. The shed is thoroughly designed.

This is Parkinson's law of triviality, popularized under the nickname "bikeshedding." C. Northcote Parkinson observed it in organizational committees in the 1950s and the pattern has not changed since. The energy in any group discussion flows toward things people can form an intuitive opinion about quickly, color, naming, formatting, the length of a timeout constant, and away from decisions that are consequentially large but require sustained abstract reasoning to evaluate. The nuclear reactor gets waved through. The bike shed absorbs the meeting.

Design reviews suffer from exactly this. The proposed database migration strategy, irreversible, load bearing, likely to affect every team downstream, gets a round of "looks fine" from people who did not fully engage. The name of the configuration flag, trivially changeable, affects nothing at runtime, generates a forty message thread. Decisions with real blast radius get rubber stamped. Decisions with near zero stakes get relitigated until someone declares victory by attrition.

A well shaped design doc is the antidote. Not because it prevents people from having opinions, it doesn't, but because it redirects the energy of disagreement toward the right objects. It does this by settling what the decision criteria are before it presents what the options are. Once criteria are on the table and provisionally agreed, an argument about options has to engage with evidence and tradeoff weights rather than taste. "I just prefer X" has nowhere to land when the group has already agreed that the criteria are latency, blast radius on rollback, and engineer weeks of implementation work. You can still prefer X, but now you have to explain how X wins on those dimensions, or make a case for changing the criteria, both of which are productive.

What's actually happening.

Bikeshedding is a symptom of unclear criteria.

The fundamental reason bikeshedding happens is that in the absence of explicit decision criteria, the implicit criterion becomes comfort with argument. Easy things to argue about displace hard things to evaluate. The group does not decide to bikeshed; it slides into bikeshedding because the structure of the discussion gave it no other affordance.

"Which database should we use?" invites bikeshedding. "Given that our write volume is expected to double every six months, our team has no operational experience with document stores, and our data model has strong referential integrity requirements, which database should we use?" does not invite bikeshedding in the same way, because the criteria create a surface for arguments to attach to. Someone who wants to advocate for a document store now has to address the referential integrity requirement or argue it doesn't apply. Someone who wants to advocate for staying with the current system has to address the write volume trend. The argument becomes about evidence rather than preference.

Writing criteria before options is the structural move that transforms a taste fight into a tradeoff evaluation.

The written antidote: criteria first structure.

A design doc that wants to close a contested decision does this in sequence:
State the problem and its constraints (Rung 3 territory, context before solution).
State the decision criteria explicitly, with weights or relative priorities if they're contested.
Present options as responses to those criteria, not as free standing proposals.
Record the decision and the reasoning that connects criteria to choice.

Criteria come before options, the sequence is what keeps the argument on tradeoffs instead of taste.

Steps 1, 2 are where most of the real work happens. Criteria are things like: "must be operationally manageable by a team of three with no specialized expertise," "must degrade gracefully rather than fail hard under load," "must be reversible within ninety days if the assumption about traffic turns out to be wrong." These are not the same as requirements (which are binary pass/fail constraints); they are the axes of the tradeoff evaluation. Explicitly writing them gives reviewers something to push back on before options appear, which is the right time to argue, because changing criteria later is much cheaper than re evaluating options or, worse, relitigating after a decision.

Once criteria exist in writing and have been tentatively accepted, the structure of the document carries normative weight. A reviewer who wants to object to the recommended option has to either (a) show that the option fails to satisfy a stated criterion, (b) argue that a criterion was misstated or weighted wrong, or (c) introduce a new criterion the author missed. All three are legitimate and productive. "I just don't like this approach" is still possible as a feeling, but it cannot do work in a written review unless it becomes one of those three.

Ceremony calibrated to reversibility.

Not every decision deserves the same weight of process. The right dial is reversibility.

A two way door is a decision you can walk back without catastrophic cost. Choosing a feature flag name, picking the initial timeout value, selecting a logging format, these are two way doors. You can open the door, realize you want to be back in the previous room, and return. The cost is bounded. For two way doors, ceremony should be minimal: a short record, a quick async review, a fast call. Elaborate deliberation on a reversible decision wastes everyone's time and often produces worse outcomes by encouraging over analysis.

A one way door is a decision where going back is expensive enough that you effectively can't. Migrating to a new database engine, retiring a public API, restructuring a core data model, these are one way doors, or close to it. The cost of change curve has a step function in it: cheap before the door, very expensive after. For one way doors, full deliberation earns its cost. You want the full criteria before options structure, multiple reviewers, explicit objection handling, and a durable record.

The dial that decides how much ceremony a decision deserves.

The failure mode is applying equal ceremony to both types. A team that runs every minor config change through a full ADR process will burn out on documentation and start cutting corners on the decisions that actually warrant it. A team that treats every decision as a two way door will eventually make an irreversible call too casually and live with the consequences.

Your doc should say which type it is, explicitly, near the top. "This is a one way door: once we migrate the legacy table structure, reverting will require a multi week project." or "This is a two way door: the feature flag can be removed or changed in any sprint." Naming it gives reviewers permission to calibrate their scrutiny appropriately.

The late dissent tax.

Async written review has one big advantage over synchronous meetings for contested decisions: it surfaces objections before they're expensive.

When a decision is made in a meeting, objections that weren't raised in the room often surface afterward, sometimes at implementation, sometimes at production incident, sometimes at the twelve month retrospective. Each of these has a higher cost than raising the objection before the decision closed. A concern raised during the review of a draft doc costs the author a few hours to address. The same concern raised six months later, when three teams have built on top of the decision, may cost weeks to unwind. This is the late dissent tax.

Async written review is a forcing function for surfacing objections early. When a doc goes out for review with a clear deadline and a clear list of what the reviewers are asked to provide (blocking objection, optional opinion, or FYI, see Rung 6), the reviewers who have concerns are prompted to voice them on a schedule that still allows the author to address them without major rework. Reviewers who didn't voice a concern in the review window have, implicitly, accepted the decision. This creates closure in a way that informal verbal discussion rarely does.

The author has a responsibility here too: the review process only works if the doc actually presents enough context for reviewers to surface concerns. A doc that buries the implications of the decision in footnotes is not a neutral failure, it's a structure that increases the chance of objections surfacing late.

Steelmanning the opposition inside your own doc.

The most disarming move available to a design doc author is to steelman the strongest objection to their own recommendation, inside the doc, and answer it.

A steelman is the strongest possible version of an opposing argument, not a caricature you can easily dismiss (that's a strawman), but the version that, if you're honest, you actually find somewhat compelling. Writing the steelman version of the best objection forces two things. First, it forces the author to engage honestly with the real risks of their recommendation rather than only presenting its upsides. Second, it preempts the most common social dynamic that undermines written reviews: "you didn't consider X."

When a reviewer believes they've seen something the author missed, they're not just providing information, they're also implicitly signaling that the decision might be premature. That social pressure can derail a review even when the reviewer's concern is actually answerable. If the doc has already presented the concern, attributed it fairly ("the strongest case against this approach is."), and answered it, the reviewer's position shifts from "you missed this" to "your answer to X isn't satisfying because.", which is a much more tractable conversation, and one that can't derail the whole decision without new evidence.

What does a proper steelman look like in a doc? Not a dismissive sentence: "Some might worry about scalability, but we don't expect to hit those limits." That's a strawman, it invokes the concern only to brush it aside without engaging it. A real steelman names the concern specifically, explains the conditions under which it would be decisive, and then explains why those conditions don't apply in this case (or, if they might apply, what the monitoring and revisit plan is). It reads more like: "The strongest case against approach B is that it introduces a new operational dependency on service X, which has historically had reliability issues in our environment. This concern would be decisive if we expected to be on this architecture for more than two years with no migration path. We think this is unlikely because reasons, but we've added a revisit trigger at the twelve month mark if service X's reliability record doesn't improve."

Disagree versus wrong.

There are two different things a reviewer can mean when they object to a recommended decision, and conflating them is a common cause of review dysfunction.

"I disagree" means: I've weighed the tradeoffs and I'd make a different call. This is a legitimate input that the author should take seriously, weigh against the criteria, and either incorporate or explicitly address. But it does not automatically mean the recommendation is wrong. Reasonable engineers with the same information can make different calls on genuinely uncertain tradeoffs. Disagreement is an input to the decision, not a veto.

"This is wrong" means: there is a factual error, a missed constraint, a violated requirement, or an unresolved risk that will cause the approach to fail. This is a blocking objection that must be resolved before the decision closes. It's not a matter of weighing preferences, if the claim is accurate, the recommendation is invalid and must change.

The distinction matters because the appropriate response is different. For disagreement, the author's job is to acknowledge the concern, explain the reasoning behind the weight they gave it, and either update the recommendation or document why they didn't. For a claim of wrongness, the author's job is to either correct the error or demonstrate it isn't an error, and if they can't do either, the decision should not close.

Disagreement is an input to weigh; wrongness is a blocker that must be resolved before the decision closes.

A good review culture preserves this distinction. It treats legitimate disagreement with respect without treating it as equivalent to a blocking issue. It takes claims of wrongness seriously without letting every expression of preference become a blocker. The doc is the right place to make this distinction visible: an objection log that records each raised concern and classifies it as "addressed by updating recommendation," "noted as disagreement, decision stands with added context," or "resolved as non applicable" is doing real work.

Earning a skeptic versus out voting them.

There's a version of "consensus" that is not actually consensus: the author has a larger coalition than the dissenter, the dissenter is outnumbered in the meeting or review thread, and the decision closes with the dissenter's objection unaddressed. This looks like consensus from a distance. It is not consensus. It is social pressure substituting for reasoning.

The named skeptic, the senior engineer who consistently raises concerns about the proposed approach, the architect who thinks the team is underestimating operational complexity, is not an obstacle to be neutralized by coalition building. They are a source of information. The correct response to a named skeptic is not to outvote them. It is to read their objection carefully, ask yourself whether it is a legitimate concern you have not fully addressed, address it in writing if so, and if you genuinely believe it's a disagreement rather than a blocking issue, explain in the doc why you made the call you made given that disagreement.

An engineer who reads "We are aware that Skeptic believes the operational overhead is underestimated. Our estimate is based on specific evidence. If Skeptic 's model is right and throughput reaches X within 18 months, the revisit trigger at 12 months will catch it before it becomes a crisis" is much more likely to accept the decision, even if they still disagree, than an engineer whose concern was brushed aside or whose name doesn't appear in the record. The doc doesn't just document the decision, it documents that the author took the dissent seriously. That is what buy in feels like.

Disagree and commit.

Disagree and commit is the formal close for a situation where a dissenter's concern has been heard, engaged, and not found decisive. The dissenter accepts the decision for purposes of execution while their objection is preserved in the record.

This is not capitulation and it is not suppression. It is a recognition that once a decision has been made through a legitimate process, with the dissenter's concern on the record and addressed, continued active resistance to the decision has costs that outweigh the value of the disagreement. The dissenter remains free to say "I disagreed with this at the time", the record supports them. They are not asked to pretend they think the decision was right. They are asked to stop relitigating it and help make the chosen approach succeed.

For disagree and commit to be legitimate, the dissenter's concern must have actually been engaged, not merely acknowledged. "We heard your concern" is not disagree and commit; it's social pressure with better branding. "We heard your concern, here is how we weighed it against the criteria, here is our answer to the specific risk you named, here is the revisit trigger that will surface the problem if your model is right" is the foundation for a genuine disagree and commit.

The doc is the record of that engagement. The dissenter's name, the concern, the author's response, the resolution status, and the revisit condition, all of it in writing, so that twelve months later there is no ambiguity about what was agreed and what was accepted under protest.

The workflow (copy this).

Step 1, Agree on criteria before writing options.
Before you write any options, draft the decision criteria and circulate them to key stakeholders. Ask: "These are the dimensions we'll evaluate options on, are there criteria missing, or criteria that shouldn't be here?" Get that narrower conversation closed before the broader options conversation opens. Even informal async agreement here saves hours later.

Step 2, Classify the door.
Decide explicitly: is this decision reversible at reasonable cost (two way door) or not (one way door)? State it near the top of the doc in one sentence. Calibrate your planned ceremony accordingly: a two way door needs a short record and a quick sign off; a one way door needs the full treatment.

Step 3, Write options against the criteria.
For each option, evaluate it explicitly against each stated criterion. Don't write "Option A is fast and clean." Write "Option A has lower implementation cost (estimated 2, 3 engineer weeks vs. 6, 8 for Option C) but requires a new operational dependency that our SRE team has not managed before." The criteria structure keeps the evaluation honest and gives reviewers a specific surface to push back on.

Step 4, Steelman the strongest objection to your recommendation.
Before you publish the doc for review, identify the strongest case against your recommended option, not the easiest case to dismiss, the hardest one. Write it in the doc. Answer it. If your answer relies on an assumption, name the assumption. If you're uncertain whether the assumption holds, say so and add a revisit trigger.

Step 5, Circulate for async review with a clear ask and deadline.
Specify who should give blocking objections, who should give optional opinions, and who is FYI. Give a response deadline that is tight enough to maintain momentum but long enough to allow real engagement (one to three days is usually right for most teams). Make it clear what "no response by deadline" means, typically, implicit acceptance.

Step 6, Log all objections with resolution status.
As responses come in, record each objection in the doc: who raised it, what the concern was, whether it was classified as a blocking issue or a disagreement, and how it was resolved. Update the doc rather than managing this in a separate thread. The doc is the record.

Step 7, Address blocking issues; engage disagreements; close the decision.
Blocking issues require the recommendation to change or the issue to be demonstrably refuted. Disagreements require acknowledgment, engagement, and honest explanation of how you weighted them. When both are handled, update the doc's status to Accepted and add the disagree and commit language if applicable: "This decision was accepted with Name 's objection on record as a disagreement; see Objection Log."

Step 8, Distribute the closed record.
Send the final accepted doc to everyone who was in scope, not just the reviewers, but anyone downstream who needs to understand what was decided and why. The record should be findable by someone who wasn't in the room.

Produce the artifact.

A contested decision doc has this structure. Copy and adapt:

Pitfalls.

Pitfall 1: Options before criteria, the invitation to a taste fight.
The most common structural mistake: the doc presents three options and then tries to explain why one is better. Reviewers read the options first and form a preference before they've agreed on what the decision should be optimizing for. Now the criteria feel like post hoc rationalizations for the author's preferred option, because they appeared after the options. The argument becomes about taste rather than tradeoffs. Fix: always write and circulate the criteria section first. Even if it's just a draft that reviewers can push back on, having an agreed criteria baseline before options appear changes the character of the entire review.

Pitfall 2: Strawmanning the objection you "addressed."
Writing a weak version of the opposing view, attributing it to unnamed skeptics, and dismissing it in a sentence is worse than not addressing it at all. It signals that the author is not engaging in good faith, which makes real skeptics more adversarial, not less. The tell: your "strongest objection" section is shorter than a paragraph, it doesn't name any specific risks or conditions, and you dismiss it with a qualitative reassurance. Fix: identify the actual concern your most thoughtful critic would raise. Write it the way they would write it, not the way you'd like it to be so you can dismiss it easily. Then answer it with specifics.

Pitfall 3: Over ceremony on a two way door.
Running a full one way door process on a reversible decision has real costs: it slows the team down, it creates process fatigue that reduces engagement on the decisions that actually warrant it, and it trains people to treat the documentation process as bureaucratic overhead. The tell: a doc that runs five hundred words and involves four blocking reviewers for a decision that could be undone in an afternoon. Fix: classify the door explicitly at the top of the doc and let the classification determine the process. A two way door needs a record, not a deliberation.

Pitfall 4: Treating disagreement as insubordination.
When a reviewer raises a genuine concern and the author's response is to be dismissive, to go around them to a more senior stakeholder, or to close the decision without addressing the concern, the reviewer learns that the review process is a formality. Future reviews get rubber stamped because the signal is that real engagement is unwelcome. The tell: an objection log where every entry is "Noted, decision stands" with no explanation of how the concern was weighed. Fix: engage the concern on its merits. If you think it's a disagreement rather than a blocking issue, explain why with reference to the stated criteria. The explanation is what earns the disagree and commit.

Pitfall 5: Declaring consensus that doesn't exist.
Closing a decision as "accepted by consensus" when a significant reviewer's blocking objection was not resolved, only overruled or ignored, stores up a debt that comes due later. The dissenter remembers. When the decision shows signs of trouble, the unresolved objection surfaces again, now with "I told you so" force. Fix: don't close a decision with blocking objections unresolved. Either address the blocking issue (update the recommendation, demonstrate the issue is not real, or accept a modification), or have an explicit conversation about whether the concern is actually blocking versus a strong disagreement. The latter can close with a disagree and commit; the former cannot.

Pitfall 6: Bikeshedding your own doc's formatting.
A review thread that spends ten messages debating whether the options table should have four columns or five, whether the recommendation should appear before or after the options, or whether the doc should use bold headers or H3 tags is bikeshedding the doc. The tell: more words in the review thread about presentation than about substance. Fix: use a template (like the one above) and declare formatting questions out of scope for the review. The template's purpose is partly to eliminate these discussions by having made the formatting choices in advance.

Terms used.
Bikeshedding (Parkinson's law of triviality): The tendency for group discussion to spend disproportionate energy on trivial, easy to argue about details at the expense of consequential, hard to evaluate ones. Named after C. Northcote Parkinson's observation that a committee will spend minutes on a nuclear reactor and hours on a bicycle shed.
Decision criteria: The explicit dimensions on which options will be evaluated, the axes of the tradeoff, stated before options are presented. Not the same as requirements (which are binary pass/fail); criteria are the weights and priorities used to navigate genuine tradeoffs.
Two way door: A decision that can be reversed at reasonable cost if it turns out to be wrong. Warrants less ceremony and a shorter record.
One way door: A decision where reverting is expensive enough to be practically infeasible within any near term horizon. Warrants full deliberation, explicit criteria, and a durable record.
Steelman: The strongest possible version of an opposing argument, the one that, if honest, the author finds genuinely challenging. The opposite of a strawman. Writing the steelman of your own recommendation's opposition is a move that earns credibility and disarms the "you didn't consider X" objection.
Strawman: A weak or caricatured version of an opposing argument, set up to be easily dismissed. Writing a strawman when you claim to be steelmanning is a trust destroying move that makes real skeptics more adversarial.
Dissent: A formally raised objection to a proposed decision, made through the review process. Preserved in the record whether or not it changes the outcome.
Buy in: A decision the dissenters can live with and will support in execution, not just a decision the majority prefers. Earned by engaging objections seriously, not by outnumbering dissenters.
Disagree and commit: The close for a situation where a dissenter's concern has been heard, engaged, and not found decisive. The dissenter accepts the decision for purposes of execution while their objection remains on the record. Legitimate only when the dissenter's concern was actually engaged, not merely acknowledged.
Blocking objection: An objection that must be resolved before the decision can close, because it identifies a factual error, a missed constraint, a violated requirement, or an unresolvable risk. Distinguished from a disagreement, which is a legitimate differing judgment on a tradeoff that does not prevent the decision from closing.
Rubber stamping: A review process where objections are not genuinely engaged and the outcome is predetermined, consensus theater rather than real deliberation. A sign of a broken doc culture.
Contention: The degree to which reasonable people disagree about the right choice. High contention decisions are better candidates for the full criteria before options structure.
Reach: The number of teams, systems, or people affected by a decision. High reach decisions warrant more deliberation and a more durable record.

Going deeper.

Read:
Parkinson's original "Parkinson's Law" (1957) is short, funny, and still accurate. The triviality observation appears in the chapter on committees. Reading the original is worth the twenty minutes.

For the two way/one way door framing, Jeff Bezos's 2015 and 2016 Amazon shareholder letters articulate the distinction clearly and in a practical operational context. The framing has become common in engineering culture because it is genuinely useful, not because it is novel.

Practice:
Take the last three decisions your team made in a meeting and ask: were the criteria stated before the options were presented? If not, try writing a retroactive criteria list for each and see whether it would have changed the conversation. This is useful both as a diagnostic and as a way to build the habit of thinking criteria first.

Pick a decision you're currently facing and write the steelman of the opposing view before you write your recommendation. If writing the steelman makes you update your recommendation, the exercise has already paid off. If it doesn't, you now have the material for your doc's strongest objection section.

Bridge to Rung 8:
Rung 7 is about closing a decision cleanly, getting to a converged outcome a divided group can live with. Rung 8 is about what happens next. The world does not stand still after a decision closes. Assumptions get falsified. Constraints change. Teams that built on top of the decision move in unexpected directions. A doc that converged a room on day one can quietly become a lie by month twelve, not because anyone was dishonest, but because nobody maintained it. The next rung is about keeping the record honest over time: naming revisit triggers up front, superseding honestly rather than silently editing, and preventing the doc reality divergence that poisons trust in a documentation practice.


Part 12. Honest Records As Reality Shifts.

L08, Honest Records as Reality Shifts.
The twelve month test: A doc that looked prescient at month one but quietly diverged from reality by month twelve has not served you, it has misled you.

Tier: Advanced Lesson handle: An existing record extended with two specific revisit triggers, plus a superseding record for a decision the team actually changed, referencing the original, stating what changed, without rewriting history.

Intuition.

Think of a design doc as a photograph.

When you take a photograph, you capture one instant of light hitting one scene from one angle. The image is an honest record of that moment. Nobody accuses a 1987 photo of a city skyline of being wrong just because the skyline looks different today. The photo is right, for then. The skyline moved on. The photo did not.

Design docs work the same way. When you write "we chose Postgres because our read to write ratio is roughly 80/20 and we have one engineer who knows it well," you are capturing the light as it fell on a particular scene in a particular month. That sentence was true. The reasoning was sound. The decision was correct given those conditions.

Then time passes. The read to write ratio flips because you added a high write event pipeline. The engineer who knew Postgres left. A second region went live and cross region Postgres replication turns out to be painful in ways nobody anticipated. The photo has not changed. The skyline has moved enormously.

Here is where the metaphor gets sharp: you have two failure modes, and they feel opposite but land in the same place.

Failure mode A is pretending the photo is still accurate. You leave the original doc untouched, stop referring to it because everyone knows it's stale, but never officially retire it. New engineers read it as ground truth. They make decisions based on it. They are confused when reality doesn't match. They start to distrust all the docs.

Failure mode B is editing the original photo to match the new skyline, quietly updating the old doc to remove the embarrassing parts, making it look like you always knew the engineer would leave and the write volume would spike. You erase the historical record. Future engineers cannot see what was understood at the time and why. The doc looks current, but the reasoning is now a lie. When someone eventually asks "why did we think Postgres was right for this?" there is no honest answer in the record.

The craft of rung 8 is a third path: name the conditions that would make the photo obsolete before you take it, so readers know when to stop trusting it. And when those conditions arrive, take a new photo, one that references the old, explains how the light changed, and lets both images coexist as an honest timeline of understanding.

What's actually happening.

The lifecycle of a record.

Every design decision exists on a timeline that has at least three phases, and most docs only acknowledge the first.

Phase 1, The moment of writing. The team has a specific problem, specific constraints, specific knowledge. They deliberate. They choose. They write it down. The record is maximally accurate here. It reflects the real tradeoffs as understood by real people with real information.

Phase 2, The drift. The world moves. Load patterns shift. Vendors change pricing. The team gains or loses expertise. External dependencies evolve. A regulatory requirement appears. A second team starts depending on the system. Each of these events pushes the reality of the system further from the reasoning captured in the doc. This drift is invisible, no alarm sounds, no file changes. The doc sits there looking unchanged while the gap between it and reality widens.

Phase 3, The reckoning. Someone reads the doc and acts on it. Or a new engineer asks "why did we do this?" and receives an outdated answer. Or a twelve month review surfaces how far things have drifted. The reckoning is when the invisible gap becomes visible, usually at the worst possible time, when you need the record most.

Most teams manage only phase 1. Rung 8 is about managing all three.

Most teams manage only phase 1, drift and reckoning happen unwatched.

The forward half: revisit triggers.

A revisit trigger is a specific, observable condition you name in the doc at writing time that should prompt the team to reopen the decision.

The word "specific" is doing heavy lifting in that sentence. A trigger like "if circumstances change" is not a trigger, it is a platitude. It fires for everything and therefore for nothing. A trigger like "if our p95 write latency sustained over 30 days exceeds 50ms" is a trigger. It is observable. It is unambiguous. It fires only when the named condition actually occurs.

Good revisit triggers have three properties:

Observable. You can check whether the condition has occurred without interpretation. "If we add a second region" is observable, either you have a second region or you don't. "If the system feels slow" is not observable. Different people will give different answers on whether the system "feels slow," and the trigger will silently misfire in both directions.

Causal. The trigger should name a condition that actually breaks the reasoning of the decision. If you chose your message queue because it handles up to roughly ten thousand events per second and your workload stays well under that, the trigger is "if sustained throughput approaches that ceiling." The trigger is causal because exceeding the capacity assumption is exactly the condition under which the choice needs revisiting.

Finite in number. A doc with twelve revisit triggers is a doc that nobody will maintain. Two or three is the right number. Force yourself to name only the conditions that would genuinely collapse the reasoning, not every possible future that might be vaguely relevant.

Here is what a concrete revisit trigger block looks like in practice:

Notice the structure: a named condition, a causal explanation of why that condition breaks the reasoning. A reader encountering the doc six months later can scan this block and immediately know whether the doc is still valid or whether one of the triggers has fired.

Revisit triggers serve another function beyond maintenance: they make your reasoning legible. They force you, at writing time, to articulate which assumptions your decision rests on. "If write volume grows" reveals that your decision assumed a predominantly read workload. Making that assumption explicit is valuable even if the trigger never fires, it tells readers what the decision is actually betting on.

The backward half: honest supersession.

When a revisit trigger fires, or when you revisit a decision for any reason and conclude it needs to change, you do not edit the old record. You write a new one.

The new record is called a superseding record. It references the original by number or identifier, states what changed in the world since the original was written, explains why the prior reasoning no longer holds given those changes, and documents the new decision.

The original record's status is updated to "Superseded by ADR 042" (or whatever identifier). The text of the original record does not change. Both records now coexist in the archive.

The old photo is never retouched, only its status label changes.

This feels counterintuitive to people who have been trained to keep documentation "up to date." The instinct is to go fix the old doc so readers don't get confused by outdated information. Resist this instinct. The instinct is wrong for several reasons that compound.

Reason 1: You cannot fix the old doc without rewriting history. The old doc was accurate at the time it was written. If you edit it to reflect current reality, you are changing a statement that was true into a statement that is currently true, while erasing the evidence that it was ever different. Future readers cannot tell whether the doc was always this way or whether it evolved. The historical record is destroyed.

Reason 2: The reasoning in the old doc is often still instructive. Understanding why you chose Postgres three years ago, and what conditions made that choice reasonable, is genuinely valuable when you are deciding whether to migrate away from it. If you silently update the doc to say you always intended to use CockroachDB, you have erased the context that makes the current decision legible.

Reason 3: Silent edits destroy trust. When engineers discover that accepted records have been edited after the fact, they stop trusting all records. If this doc was quietly changed, which other ones were? The whole archive becomes suspect. Immutability of accepted records is the foundation that makes the archive trustworthy.

A superseding record has a simple structure:

The key discipline is in the "What changed in the world" section. This is where teams most often slip into vagueness or revisionist framing. The honest version says: "Write volume crossed our stated threshold in July. The engineer with deep Postgres knowledge left in August. Cross region replication has required three on call incidents since we opened the EU region." The revisionist version says: "We have grown and our requirements have evolved." The revisionist version could have been written before anything happened. It tells readers nothing. The honest version gives readers the actual history.

Why preserving wrong then corrected history matters.

There is a temptation to view superseded decisions as embarrassments, evidence that the team was wrong. This gets the epistemology exactly backwards.

A superseded decision is evidence that the team was paying attention. The decision was right when it was made. The world changed. The team noticed, revisited, and updated. This is not a failure of judgment. This is the system working correctly.

The alternative, never superseding anything, or silently editing instead of superseding, produces one of two artifacts. Either a team that never changed its mind regardless of what the world did (brittle), or a team whose records show a suspiciously clean record of always being right from the beginning (dishonest). Neither is a team you want to work with.

The true record, including the wrong bets, the assumptions that didn't hold, the decisions that were reasonable and then obsolete, is an enormous asset for any team doing retrospectives, onboarding new engineers, or preparing to make the next major architectural change. "We went down this road before, here is why it made sense then, here is what broke the reasoning, here is what we did instead" is exactly the kind of institutional memory that prevents teams from making the same mistake twice under different labels.

The failure mode: silent divergence.

Silent divergence is the accumulation of small, unacknowledged gaps between what the records say and what the system actually does. It happens slowly, without any individual decision that is obviously wrong, and it ends somewhere very bad.

The mechanism looks like this. A team writes solid records for two years. Then one record gets stale, a trigger fires but nobody writes the superseding record because the sprint is full and the decision seemed obvious and everyone on the current team knows what the real situation is. That's one stale doc. No immediate harm.

Six months later, a second record diverges. Then a third. Each one individually seems minor. The team knows the real state of things. The docs are just a bit behind.

Then a new engineer joins. Or the team turns over. Or a senior engineer who "just knows" how the system actually works leaves. Now the records are the only artifact of reasoning, and several of them are wrong. The new engineer makes a decision based on a stale record. Something breaks. Someone investigates and discovers the record was wrong. Now the new engineer, and everyone watching, has learned that the records cannot be trusted.

This is the critical contagion point. One discovered stale record contaminates trust in all records. The rational response, from any individual engineer's perspective, is to stop relying on the records as authoritative. They start asking around instead. They maintain their own informal notes. The records get fewer readers, which means fewer people notice when they diverge further, which means more stale records accumulate, which means trust continues to erode.

The team has, by this road, arrived back at rung 2, the document nothing failure mode, but by a longer and more demoralizing path. They did the work of writing the records. They just didn't do the maintenance. The cost was the same as never writing them, but they burned more time and more trust getting there.

The antidote is not perfect maintenance. Perfect maintenance is a fantasy. The antidote is honest maintenance: a culture where superseding a decision is as normal and unstigmatized as making one, where stale records are acknowledged and classified rather than silently tolerated, and where the explicit goal is "honest enough to be worth reading" rather than "perfectly current."

Auditing stale records: three classifications.

A periodic record audit, quarterly, semi annually, whatever frequency fits your team, produces a classification of every record in the archive into one of three states.

Still valid. The record reflects current reality. The assumptions it rests on are still intact. The triggers have not fired. A reader encountering this record today would be correctly informed. No action needed except possibly confirming the triggers are still the right ones.

Needs superseding. The decision or its reasoning has changed in ways that matter. Someone should write a superseding record this sprint. The old record gets its status updated to reflect that supersession is in progress. This is not a crisis, it is the normal cycle working.

Safe to deprecate. The record covers a decision that is no longer relevant, the system it governed has been decommissioned, the feature was removed, the context no longer exists. Deprecating a record is different from superseding it: deprecation signals "this is no longer applicable" rather than "this has been replaced with a better decision." The record should be marked deprecated and archived rather than deleted, the history of why the system existed and what governed it during its lifetime is still part of the record of the organization.

The audit is most valuable when it is lightweight. A spreadsheet or a simple table works. File name, decision summary, date written, status (still valid / needs superseding / deprecate). Run through the list in a meeting, update statuses, assign superseding records to owners. This does not need to take more than an hour for a corpus of twenty or thirty records.

The audit's only job is to sort each record into one of these three bins.

Sustainable maintenance.

The maintenance burden is where most good intentions die. Teams agree in principle that records should be kept honest. They design elaborate review processes, monthly audits, quarterly retrospectives, annual deep dives. They execute once with great enthusiasm. Then the sprint fills up, the audit slips a month, then another, and the whole maintenance rhythm quietly collapses. The records drift. The failure mode proceeds as described above.

The sustainable version of record maintenance is deliberately light. It needs to be light enough to actually happen, repeatedly, under normal sprint pressure.

The single most important maintenance act is writing the superseding record promptly when a trigger fires. Not eventually. Not after the sprint clears. When the trigger fires. The superseding record does not need to be long, it needs to be honest. A page that says "ADR 018 is superseded. Here is what changed. Here is why the old reasoning fails. Here is the new decision." That is enough. The effort is low. The value is high. Doing it promptly means the context is fresh, the people who made the new decision are available, the reasons are clear, the history is easy to reconstruct.

Revisit triggers are the mechanism that makes "promptly" possible. Without triggers, you have to rely on someone noticing that a record has drifted, which requires comparing the record to reality, which requires someone to read the record, which happens rarely. With triggers, the condition itself is the alarm. When write volume crosses the threshold, the trigger fires. Someone on the team notices. The superseding record gets written. The maintenance happens because the system surfaced the need, not because someone remembered to check.

The goal is not a perfectly current archive. No living system has one. The goal is an archive that is honest enough to be worth reading, where readers can trust that records marked "still valid" have actually been checked recently, where superseded records exist for decisions that changed, and where the status on each record means something real.

The workflow (copy this).

Step 1: At writing time, draft the revisit trigger block.

Before you finalize any design doc or ADR, add a "Revisit Triggers" section. Force yourself to name two or three specific, observable, causal conditions that would collapse the reasoning of this decision. Write them as complete sentences. Include both the condition and the causal link, why does this condition break the decision?

Resist triggers that are too broad ("if the team grows significantly") or too vague ("if performance degrades"). Rewrite until each trigger could be evaluated as true or false by any engineer on the team without interpretation.

Step 2: At writing time, set a review date.

Even if no trigger fires, decide when this record should be checked regardless. Six months is a reasonable default for fast moving systems. Twelve months for more stable ones. Add it as a field in the record header. This is the backstop, the trigger based maintenance handles known risks, but the review date catches the unknown unknowns.

Step 3: When a trigger fires, act promptly.

The trigger firing is the signal to start a superseding record, not to finish the sprint first. Capture the context while it is fresh. Note exactly which condition occurred, when, and who noticed. This becomes the "what changed in the world" section of the superseding record.

Step 4: Write the superseding record honestly.

Open a new file. Give it the next sequential identifier. Populate: status (Accepted, with date), supersedes (reference to old record), what changed in the world (specific, honest), why the old reasoning fails (causal, not vague), the new decision, and its consequences.

Do not write the superseding record as a vindication of the new decision. Write it as a report: these were the conditions, this is what the team decided, these are the tradeoffs accepted. Future readers will evaluate it on its own terms.

Step 5: Update the original record's status, only.

Go to the original record and change only the status field: "Superseded by ADR 042, 2025 09 15." Do not touch anything else. The reasoning, the options considered, the context, the decision, all of it stays exactly as written. If the original decision now looks embarrassing or wrong, good. That is what honest history looks like.

Step 6: Run a periodic audit.

On whatever cadence fits your team, quarterly is usually achievable, walk through the archive and classify each record: still valid, needs superseding, or safe to deprecate. The audit is a triage, not a deep review. For each record: have any triggers fired? Is the review date past? Does the summary still match what the system actually does? Assign owners to any records that need superseding.

Step 7: Deprecate, don't delete.

When a system is decommissioned or a decision is no longer applicable, mark the record deprecated and move it to an archive section or folder. The record stays readable. Its history is preserved. Future engineers doing "why did we ever build X?" archaeology will thank you.

Produce the artifact.

Part A, Revisit trigger block (add to existing record).

Part B, Superseding record template.

Part C, Audit triage table (use in periodic audit).

Pitfalls.

Pitfall 1: No triggers written, the doc rots silently.
The tell: the record has no "Revisit Triggers" section, or has one that says only "if the system grows." No one knows when to reopen it. The record stays marked "Accepted" indefinitely regardless of what the world does. Engineers either over trust it (acting on stale reasoning) or give up on it (maintaining informal knowledge instead).
Fix: Add the triggers at the moment of writing, not after. Make it part of the template. If you are retrofitting triggers to an existing record, think hard about what conditions the decision rests on, those are your triggers.

Pitfall 2: Editing accepted records to hide being wrong.
The tell: an accepted record has been edited after adoption with no note in the status line, or the edit timestamp is months after the adoption date, or the record now reads as prescient in ways that seem too clean. The original reasoning has been quietly revised to match current reality. The immutability contract has been broken.
Fix: Establish a team norm: accepted records are never edited for substance. Status updates and minor typo corrections are acceptable; content changes are not. If the record needs to change, write a superseding record. The discomfort of having the wrong reasoning visible in the archive is the cost of honest history. Pay it.

Pitfall 3: Triggers too vague to fire.
The tell: triggers like "if our scale changes," "if the team grows," or "if the performance isn't meeting needs." These trigger for everything and therefore for nothing. Any engineer can rationalize that the condition has or hasn't been met depending on what they want to conclude. The trigger provides false comfort, it exists in the doc but cannot actually be evaluated.
Fix: Every trigger should pass this test: could two engineers on the team, independently, evaluate this trigger and agree on whether it has fired? If not, rewrite it until it can. Quantify where possible. Name the observable signal explicitly.

Pitfall 4: Hoarding stale docs nobody trusts.
The tell: the archive has dozens of records, many of them obviously outdated (they reference systems that no longer exist, teams that have changed names, decisions that everyone knows were reversed). Nobody cites the archive anymore. New engineers are told to "ask around" rather than read the docs. The archive exists but is not used.
Fix: Run an audit. Classify records into still valid, needs superseding, safe to deprecate. Deprecate the ones that are no longer applicable. Write superseding records for the ones that need them. Visibly cleaning the archive signals to the team that the remaining records can be trusted, that when a record says "Accepted" it means something.

Pitfall 5: Maintenance so heavy it gets abandoned.
The tell: the team built an elaborate review process, monthly in depth record reviews, formal sign off cycles, required re approvals. It ran for two sprints. Then it got skipped once, then again, and now nobody touches it. The process was designed for a team that had record maintenance as a primary job, not a side responsibility.
Fix: Design maintenance to be as light as possible while still being honest. The minimum viable process: write the superseding record promptly when a trigger fires; run a lightweight audit once or twice a year. That is enough. The review date and the triggers do the work of surfacing what needs attention, the human effort is just responding to what they surface.

Pitfall 6: Deprecating instead of superseding when the reasoning is still instructive.
The tell: a decision was reversed, so the team marks the old record deprecated rather than superseded. The new decision exists somewhere (maybe as a ticket comment, maybe in someone's memory, maybe as an unlinked doc), but there is no record that references the old reasoning and explains what changed. Engineers who later ask "why did we change this?" have no path back to the original context.
Fix: If a decision was genuinely superseded, the reasoning changed because the world changed, write a superseding record even if the original system is being decommissioned. Deprecation is for records where the context has entirely ceased to exist. Supersession is for records where the reasoning evolved. When in doubt, supersede. The extra page is cheap. The lost context is expensive.

Terms used.
Revisit trigger: A specific, observable condition named in a record at writing time that should prompt the team to reopen and evaluate the decision. A good trigger is causal (connected to the assumptions of the decision), observable (evaluable without interpretation), and finite in number.
Supersession: The act of replacing an accepted record with a new record that references the original, states what changed in the world, explains why the prior reasoning no longer holds, and documents the new decision. The original record's text is not modified; only its status field is updated.
Stale record: A record whose stated reasoning or decision no longer reflects the actual state of the system, but which has not been formally superseded or deprecated. Stale records are the primary vector for doc reality divergence.
Doc reality divergence: The accumulated gap between what the records say about a system and what the system actually does or why it does it. Divergence is gradual, invisible, and self reinforcing, each stale record makes the archive less trustworthy, which reduces readership, which allows more records to go stale unnoticed.
Audit (of records): A periodic review of the record archive that classifies each record as still valid, needs superseding, or safe to deprecate. The output is a triage table and a set of assigned actions, not a deep re evaluation of every decision.
Deprecation: Marking a record as no longer applicable, typically because the system or context it governed has ceased to exist. A deprecated record is archived, not deleted. Deprecation is distinct from supersession: deprecation ends relevance, supersession transfers reasoning.
Living document: A document that is expected to be updated continuously as circumstances change. Design docs and ADRs are deliberately not living documents, they are immutable records that are superseded rather than edited. Calling a design doc a "living document" usually signals an intention to avoid the discipline of formal supersession.
Immutability: The property of accepted records that their content does not change after adoption. Immutability is what makes the archive trustworthy, a reader can rely on the record reflecting what was actually decided at the time it was written.
Twelve month review: A point in time check of whether a record's reasoning still holds approximately one year after adoption. The review either confirms the record as still valid (updating the review date) or initiates a supersession process.
Proposed / accepted / superseded status: The status lifecycle of a record. "Proposed" means under review. "Accepted" means the decision was ratified and the record is the canonical statement of that decision. "Superseded" means a new record has replaced this one; the superseded record includes a reference to its successor.

Going deeper.

Read:
Michael Nygard's original ADR essay (available as a GitHub gist under "documenting architecture decisions") establishes the core principle of supersession over editing and the single responsibility constraint. It is short and worth reading verbatim.
The Architecture Decision Records GitHub organization (adr.github.io) maintains templates, the Nygard template, the MADR template, and others, each with slightly different conventions around triggers and status. Reading them side by side clarifies what each convention optimizes for.
Any retrospective writing on large scale system migrations will surface the cost of doc reality divergence, often described as "we didn't have a clear record of why we made the original choice, which made the migration much harder to scope and explain to stakeholders." Look for migration post mortems from organizations that publish engineering blogs.

Practice:
Take one existing accepted record from your team's archive (or an ADR you have written personally). Read it cold. Without checking any other source, write down: what assumptions does this decision rest on? What conditions would falsify those assumptions? Now compare what you wrote to any triggers the record contains. If the record has no triggers, you have just written them, add them. If the record already has triggers, evaluate whether yours and the record's align.
Find a decision in your system that was reversed or modified in the past year. Locate any record that governed the original decision. Write the superseding record for it, even retroactively. Practice the "what changed in the world" section, making it concrete and honest rather than vague.

Bridge to rung 9: Rung 8 treats honest record keeping as a personal discipline, something one engineer does on one decision. But at any non trivial scale, the discipline breaks down unless it is embedded in a practice the whole team shares. Who decides when a trigger has fired? Who writes the superseding record, the original authors, or the team making the new decision? Where do records live so that triggers are actually visible when the condition occurs? How do you onboard new engineers into the norm of immutability? Rung 9 is about designing the practice itself: the lightweight process, the norms, the tooling, and the cultural diagnosis that makes honest records survivable at team scale rather than dependent on one careful engineer.


Part 13. Designing The Practice.

L09, Designing the Practice for a Team.
Writing one good doc is a personal skill; making an org write good docs reliably is a systems problem.

Tier: Expert Lesson handle: A one to two page "how we do design docs and ADRs here" guide for a specific team, weight setting and justification, where records live and how they're numbered, the review ritual with sign off rules, and a when to write / when not to section.

Intuition.

Think about the plumbing in a building you've lived in. When it works, you don't think about it at all. You turn the tap, water comes out. You flush, things leave. The pipes, the pressure regulators, the shutoff valves, all of it is invisible, anonymous, unremarkable. Nobody in the building thinks "thank goodness for those copper fittings."

Then one pipe corrodes. Or someone installs a new fixture without capping the old stub. Or the most experienced plumber in the building leaves without documenting where the main shutoff is. Suddenly it's everyone's problem. It floods the apartment below. It ruins three weeks of someone's work. Everyone agrees they should have thought about this sooner, but nobody knows where to start.

A documentation practice is that plumbing. When it works, engineers make decisions confidently, new hires ramp in weeks not months, incidents trace to root causes cleanly, and the codebase doesn't silently diverge from the design while everyone assumes someone else is keeping track. Nobody praises the practice. They just build things, and the building doesn't flood.

When the practice is broken, or absent, or so heavy nobody uses it, the failures are vivid and expensive. Teams redecide the same questions every six months because no one recorded the first decision and why it won. New engineers make the exact mistake the team already made and documented a fix for, except the fix was in a Confluence page that expired and nobody re indexed it. The senior engineer leaves and takes the architectural context entirely in their head. An incident postmortem asks "why did we pick this approach" and the answer is "we think maybe Steve decided that, but Steve left eighteen months ago."

The goal of this lesson is not to make you write better docs, you've been building that skill since rung one. The goal is to help you install a practice: a set of norms, artifacts, rituals, and defaults that make the whole team write adequately good docs, consistently, even when nobody is watching, even after the most diligent people roll off, even when the business is sprinting and nobody wants to pause.

That is a different and harder problem. It's a systems design problem. And like all systems design, it starts with accepting that you're not designing for the best case, you're designing for the median engineer on a median Tuesday with a deadline Friday.

What's actually happening.

The weight dial at org scale.

Rung 2 taught you to ask whether a specific decision was worth a doc. This rung asks a harder question: what is the right default level of documentation weight for this team, right now, given who they are and what they're risking?

Picture a dial that goes from featherweight to heavyweight, and acknowledge upfront that neither extreme is correct in isolation.

At the featherweight end: no templates, no mandatory review, no index, no required format. Engineers write whatever they want, when they want, if they want. In a three person startup building quickly toward product market fit, this is often exactly right. The overhead of a structured process genuinely exceeds the value. The team has lunch together every day; context travels verbally. Nobody is far from the decision. The cost of being wrong is a pivot, not a catastrophe.

At the heavyweight end: every decision requires a full multi section design doc, two named approvers, a two week comment window, and archival to a central system before a single line of code is written. In a regulated financial institution with hundreds of engineers, strict audit requirements, high stakes data security decisions, and significant staff turnover, this is sometimes genuinely warranted. The cost of a rogue architectural decision or an undocumented data handling choice can be regulatory, reputational, irreversible.

The vast majority of teams live somewhere in the middle, and the dial should be set based on three honest variables:

Size and turnover. A small stable team shares context efficiently in person. A large or fast churning team loses context rapidly. Every engineer who leaves takes undocumented reasoning with them. Every new engineer who joins rebuilds that reasoning from scratch, slowly, often incorrectly. The larger or more dynamic the team, the further right you push the dial, not because you want more bureaucracy, but because the half life of verbal context is short.

Risk and reversibility. What is the blast radius of a wrong decision? A misconfigured feature flag in a low traffic internal tool can be rolled back in an hour. A choice about how customer PII is stored, encrypted, and retained can have regulatory consequences for years. The riskier and more irreversible the decisions your team regularly makes, the more valuable a durable record of those decisions becomes.

Audit and accountability obligations. Does your team answer to regulators? External customers whose contracts require change management records? An internal security or compliance function that reviews architectural choices? If so, documentation is not optional, and the dial setting is at least partly set by those obligations, not your preference.

Once you've set the dial, you must be able to articulate and defend the setting. "We require an ADR for any decision that is hard to reverse, involves two or more teams, or changes a security or data handling boundary" is a defensible dial setting. "Just write docs when you feel like it" is not a practice; it's an aspiration. "Every PR requires a linked design doc" is a process, but it may be one that crushes velocity on low risk routine work.

The skill of this rung is choosing the dial setting deliberately, writing it down explicitly, and revisiting it when the team changes.

Durability: where records live and how they survive.

The single most common failure mode of a doc practice is what might be called bus factor collapse: one person owns the practice, understands it deeply, nudges people to follow it, knows where things live, and then leaves. Within six months, the practice has quietly evaporated. The index is stale. New docs go wherever is convenient. Nobody knows the numbering scheme.

You are designing for durability, which means designing for the median engineer with no institutional memory of why the practice was set up this way.

In repo next to the code is almost always the right answer for ADRs and the design docs most tightly coupled to specific systems. The docs live in a or directory alongside the code they describe. They are versioned with the code. A PR that changes architecture can and should link to an ADR in the same commit. A new engineer cloning the repository immediately has access to the decision history. There is no separate login, no expired license, no orphaned wiki page.

Wikis, whether internal tools, standalone knowledge bases, or corporate intranets, are useful for content that needs discoverability across many repositories, or for higher level architectural overviews that cut across system boundaries. But for decisions that belong to a specific system, resist the wiki. Wiki pages drift. They outlive their accuracy. They lack the version control discipline that keeps them honest. The code changes; the wiki page doesn't; nobody notices until someone makes a mistake the page was supposed to prevent.

Numbering and indexing should be simple, systematic, and automated where possible. A sequential prefix, ADR 001, ADR 002, is enough. More elaborate schemes (ADR 2024 003, ADR SVC AUTH 7) add cognitive overhead without proportional value. Keep a top level index file that lists every ADR by number, title, status, and date. Update it as a mechanical step in the process of creating a new record, not as an afterthought. The index is the front door; someone navigating the decision history should not have to read filenames to find what they need.

What gets reviewed and by whom should be explicit in your practice guide. Not every doc needs every person's sign off. A three engineer team writing an ADR for a minor database schema change probably doesn't need a two week review window with approval from three named reviewers. An ADR proposing a new authentication boundary affecting six teams probably does. Define tiers if the variety of your decisions warrants it. "Any decision affecting external interfaces or crossing service ownership boundaries requires sign off from both engineering leads; decisions internal to a single service require sign off from one other engineer with knowledge of the system."

The sign off rule exists to prevent rubber stamping and to distribute context. It is not meant to be a gatekeeping mechanism or a power assertion. When you write the rule, be clear about what sign off means: "I've read this, I believe the problem is correctly framed, the options are fairly weighed, and I don't have a blocking objection", not "I approve of this decision as the better of my aesthetic preferences."

The review ritual: the hardest part to get right.

Getting a team to write docs is difficult. Getting a team to review docs well is harder. Getting a team to review docs in a way that produces real signal rather than theater is the hardest part of this problem.

The failure mode is familiar: a design doc goes out for review. Eight people are tagged. Three read it, none carefully. Five approve it without reading it. The author takes the approvals as validation. The two genuine concerns anyone had never made it into the record. Two months later, the thing the un raised concerns predicted goes wrong. This is documentation theater: the form of rigor without the substance.

The root cause is usually not that people are lazy or irresponsible. It's that the review ritual was designed without acknowledging how people actually work.

Async first written review is not optional; it is the default. The moment you make "review" mean "attend a meeting and discuss," you've already lost. People don't prepare. The discussion is dominated by whoever speaks first. The group converges on whatever sounds plausible in the room rather than what's actually best, because nobody has had time to think carefully. Anchoring, the cognitive bias toward whatever gets said first, makes early speakers disproportionately influential.

The right model: a doc goes out. Reviewers have a defined window, three business days, five, whatever matches your team's rhythm, to read it and leave written comments. Comments go in the margins of the document or as inline comments on the PR. The author responds in writing. This creates a record. It gives quieter engineers equal standing with louder ones. It forces the articulation of concerns precisely rather than verbally, which often reveals that the concern was half formed or already addressed.

At the end of the async window, if there are unresolved blocking objections, then, and only then, you schedule a short time boxed meeting. Its purpose is specific: work through the specific unresolved disagreement. It is not a general doc review. People entering the meeting have already read and commented. The meeting is surgery, not orientation.

Discussion only happens after everyone involved has already read and commented in writing.

A synchronous meeting where nobody pre read is just the hallway conversation with worse acoustics. You've gathered people in a room, created the social pressure of having to say something useful on the spot, and produced a discussion that will leave no written record. Do not do this and call it a review.

The per reviewer ask (introduced in rung 6) matters at the practice level too. Your process guide should tell engineers that when they send a doc for review, they must specify for each reviewer whether the ask is blocking sign off, optional input, or FYI. This is not bureaucracy, it's respect for people's time and clarity about what the author needs. An FYI reviewer who doesn't respond has done nothing wrong. A blocking reviewer who doesn't respond after the window closes is a problem the author should escalate, not wait on indefinitely.

Teaching the reflex and the gate.

A practice that only the senior engineers understand and execute is not a practice; it's a personal habit with institutional branding. For the practice to be durable, two reflexes need to be widespread:

The writing reflex (rung 1): when something is hard to explain in conversation, write it down. When you're making a consequential decision, putting it in writing reveals what you don't know. This is a thinking tool first, a communication tool second. New engineers need to be taught this explicitly, by example and by norms, not just by reading a process doc once during onboarding.

The gate (rung 2): before anyone sits down to write a doc, someone should be asking "does this decision warrant a doc at all?" A healthy practice does not produce documentation theater, docs that exist to fulfill a process requirement without doing any real work. The gate question is: is this decision irreversible enough, wide reaching enough, or contested enough that a written record will be worth more than it costs to produce? If no, don't write the doc. Write a comment in the PR.

The practice guide should include a short section, not a flowchart, not a decision tree, just a paragraph or two, that helps engineers answer this gate question for themselves. "Write an ADR if: the decision is hard to reverse, it crosses service or team ownership boundaries, it changes a data model or external interface, or the team has meaningfully disagreed about the right path. Don't write an ADR if: it's a reversible implementation choice with no cross team reach, it's already captured in a PR description, or it affects only one engineer."

The gate question is answered engineer by engineer, any single "yes" routes to a written record.

When both reflexes are widely held, the culture self corrects: people flag missing docs when they see decisions going unrecorded, and people push back on unnecessary docs when the process starts generating theater.

Diagnosing broken doc cultures.

Before you prescribe more process, you need to diagnose. Most broken doc cultures have one primary symptom, and each symptom has one high leverage fix. Adding process to treat the wrong symptom makes things worse.

Symptom: Nobody reads the docs.
This is a visibility and timing problem. Docs are being written, but they're not reaching the people who need them, when those people need them. The fix is usually one of: docs aren't linked from the places where decisions get enacted (the PR, the ticket, the on call runbook), or docs exist in a system nobody navigates naturally. Move the docs closer to where the work happens. Link every non trivial PR to the ADR it's implementing. Put the index in the team README. The fix is about surface area and timing, not quality or volume.

Symptom: Everybody rubber stamps.
This is a review ask problem. If reviewers are listed on every doc regardless of their actual stake in it, with no clear ask differentiated between blocking and FYI, approval becomes the path of least resistance. The fix is not to add more reviewers or more formal approval steps, that makes rubber stamping worse. The fix is a sharper per reviewer ask (rung 6), a shorter list of true blocking reviewers, and an explicit norm that FYI responses are optional.

Symptom: The template has metastasized into a twelve section form.
This is process weight creep. Someone added a section after one doc missed a consideration. Someone else added a section after a security review found a gap. Now the template has sections for legal, security, accessibility, internationalization, rollback plan, and observability strategy, and engineers spend forty five minutes filling in sections that don't apply before they can get to the two sections that matter. The fix is not to add guidance on which sections to skip. The fix is to cut the template back to the minimum that covers the median decision. Exceptional sections belong in specialized templates for exceptional decisions, not in the default form that every routine ADR must navigate.

Each of these prescriptions has the same shape: do less, not more. The instinct when a practice is broken is usually to add structure, add oversight, add requirements. The correct move is usually to find the one source of friction or confusion and remove it.

Each symptom has one high leverage fix, the wrong fix is adding more process on top.

Lightweight tooling.

You do not need specialized tooling to run a healthy doc practice. The temptation to acquire a documentation platform, a decision management tool, or a knowledge graph product before your practice is functional is a displacement behavior, it feels like progress but defers the actual work.

What you need:

A templates directory in the repository (or in a shared location for multi repo teams), containing a short ADR template and optionally a slightly longer design doc template. Templates should be under version control and treated as living documents, when you learn that a section is never useful, you remove it.

A numbered index file, one flat markdown file listing every ADR with number, title, date, status, and a one line summary. This is maintained as a step of the creation process, not separately or automatically. Simple, human maintained, always accurate.

Pull request based review for ADR creation and status changes. The PR is the review object. Inline PR comments are the review comments. The PR merge is the sign off. This is not a compromise; it is the right default. It gives you version history, an audit trail, linked context, and integration with the tools engineers are already in every day.

That is the full tooling stack. Everything else is optional once these three things are in place.

The workflow (copy this).

The workflow for installing a doc practice is itself a design problem. Like any design problem, it benefits from being done deliberately rather than by accumulating habits. Here is the sequence:

Step 1: Set the dial.
Gather the team leads, or whoever owns this decision. Assess size, turnover rate, blast radius of typical decisions, and any external audit obligations. Agree on a dial setting and write one paragraph defending it. "We require an ADR for decisions that are hard to reverse, cross team or service boundaries, or involve security or data handling. We use a light one page format. We do not require ADRs for reversible implementation choices." This paragraph becomes the opening section of your practice guide.

Step 2: Choose the home and the numbering scheme.
Decide: in repo (preferred for service specific decisions) or shared location (for cross cutting decisions)? Agree on a directory structure. Choose a numbering scheme, sequential prefix is almost always sufficient. Create the index file. Create the templates directory. Commit this skeleton to the repository so there is a concrete artifact from day one.

Step 3: Define the ritual and sign off rules.
Write down: what is the review window (in business days)? Who is the default blocking reviewer for a decision internal to a service? Who is the default blocking reviewer for a cross team decision? What does sign off mean? When does a synchronous meeting happen, and what is its scope? Write this in two paragraphs. It does not need to be comprehensive, it needs to be clear enough that an engineer doing this for the first time knows exactly what to do.

Step 4: Write the when to write / when not to section.
Use the gate logic from rung 2. Write three to five "write an ADR if" examples and three to five "don't write an ADR if" examples, drawn from real decisions your team makes. Concrete examples are worth five times as much as abstract criteria.

Step 5: Pilot with one real decision.
Don't wait for the perfect document or the perfect process. Pick the next real decision that warrants a doc, ideally one that is moderately consequential, moderately contested, and owned by someone who will engage seriously. Run the full process: write the doc, send it for review with explicit per reviewer asks, do the async comment window, address comments, sign off. Observe what was clumsy. Fix it in the practice guide.

Step 6: Onboard new hires explicitly.
The practice guide should live somewhere new engineers encounter during onboarding, not just "here are our docs" in a stack of links, but an explicit five minute walkthrough in the first week. The goal is not memorization; it's that new engineers know the practice exists, know where to find it, and know who to ask when they have their first real decision.

Step 7: Adjust the dial annually.
Team size changes. Risk profile changes. Tooling changes. The practice guide should be a living document reviewed at least once per year, with the same honesty about what isn't working as you'd bring to an ADR that needs supersession.

Produce the artifact.

The artifact for this lesson is your team's practice guide. It should fit in one to two pages, long enough to be useful, short enough to be read.

Pitfalls.

Pitfall 1: Copying a big company process into a small team.
The tell: the practice guide was written by someone who just left a large organization and is replicating what they knew there. The template has twelve sections. The review window is two weeks. Sign off requires three named approvers. The team has four people and ships every week.
Fix: Set the dial from your team's actual size, risk, and rhythm. Strip the template to the minimum that covers a real decision. If the overhead of following the process exceeds the value of the record, engineers will route around it, and you'll have theater.

Pitfall 2: Making the template the work.
The tell: engineers spend more time on formatting and section filling than on actually thinking through the problem. Sections are copied from the template and left with placeholder text because nobody knows what to put there. Docs look complete but don't contain any real thinking.
Fix: A template should prompt thinking, not replace it. If a section is regularly either empty or copy paste boilerplate, remove it from the template. The template's job is to make sure no genuinely important element gets forgotten, not to structure the author's thinking for them.

Pitfall 3: Review meetings where nobody pre read.
The tell: "let's just hop on a call to discuss the doc" is the first suggestion when a doc goes out for review. The call happens. People skim the doc during the call. Discussion is dominated by whoever speaks first. No written comments exist. The author takes silence as approval.
Fix: Enforce the async first ritual. A synchronous meeting has a single precondition: everyone has read and commented. If that hasn't happened, the meeting doesn't happen yet. This norm must be set explicitly and enforced actively at first; after a few cycles it becomes default.

Pitfall 4: Bus factor one ownership.
The tell: one person knows where the docs live, maintains the index, reminds people to follow the process, and is the de facto reviewer on almost every doc. When that person is out, the practice pauses.
Fix: The practice guide itself must be the owner, not a person. Every step of the process must be documented well enough that any engineer can follow it cold. The index maintenance, the template location, the sign off rules, all of it should be in the guide. Rotate the role of "who checks on the practice" so the knowledge distributes.

Pitfall 5: Adding process to fix a culture symptom.
The tell: docs aren't being written, so the response is to make docs mandatory for more categories of decisions, add a review checklist, assign a documentation champion, and require a doc link in every PR.
Fix: Diagnose before prescribing. If nobody is writing docs, the question is why. Is the template too heavy? Are docs not visible or useful after they're written? Is there no clear gate for when to write one? Adding more mandatory process to a team that already resists the existing process makes the resistance worse. Find the one friction point and remove it.

Pitfall 6: No onboarding path for new hires.
The tell: new engineers discover the ADR archive six months in, while debugging a confusing system behavior. They say "I wish I'd known this existed."
Fix: The practice guide must include an explicit onboarding step. Point to it in the team README. Assign a specific ADR to read during onboarding week, not as homework, but as orientation. The goal is not that new hires memorize the process; it's that they know the practice exists and know where the records are before they need them in a crisis.

Terms used.
Practice weight (process weight): The total cognitive and time overhead that a documentation practice imposes on the team. Includes template length, required sections, number of required reviewers, review window, and approval ceremony. Should be calibrated to the team's size, risk, and rhythm.
Bus factor: The number of people who would need to leave (or be hit by a bus, in the dark joke) for a critical piece of knowledge or process to be lost. A bus factor of one means a single departure breaks the practice. Healthy practices have a bus factor of at least two, ideally embedded in written artifacts rather than people.
Async first review: A review ritual in which written comments on the document precede any synchronous discussion. Reviewers read and write comments during an agreed window before any meeting is scheduled. A meeting is held only to resolve specific unresolved disagreements, with pre reading as a precondition.
Sign off: Formal acknowledgment from a designated reviewer that a document is acceptable, the problem is correctly framed, the options are fairly weighed, no blocking objection remains. Sign off is not endorsement of every preference in the doc; it is a clear statement that the author may proceed.
Rubber stamping: Approving a document without reading it, or without engaging critically with its content. The external behavior looks like sign off but provides no real review. Usually caused by an unclear review ask, too large reviewer lists, or a culture where approval is the path of least resistance.
Template metastasis: The gradual growth of a document template through accumulated sections, each added in response to a specific past failure, until the template covers every possible scenario and is so heavy that real decisions no longer fit comfortably inside it. The fix is to cut back to the minimum and move exceptional sections into specialized templates.
In repo (documentation): Design docs and ADRs stored in the code repository, versioned alongside the code they describe. The preferred location for decisions tightly coupled to a specific service or system. Survives wiki migrations, license changes, and knowledge base collapses.
Documentation theater: The form of a documentation practice without the substance, docs written to satisfy a requirement rather than to think through a problem, reviews that produce rubber stamp approvals rather than genuine signal, archives maintained to pass audits rather than to inform decisions.
ADR (Architecture Decision Record): A short, single purpose record documenting one architecturally significant decision: the context that forced the decision, the options that were considered, the decision made, its status, and the consequences honestly stated. Immutable once accepted; superseded rather than edited when circumstances change.
Design doc: A longer form written artifact that explores a problem, frames the constraints, analyzes options, and proposes a direction before significant implementation work begins. Wider in scope than an ADR; typically used for features, systems, or changes that affect multiple teams or span significant engineering effort.
Stale record: A doc or ADR that no longer accurately reflects the current state of the system it describes, because the system has changed and the record was not updated or superseded. Stale records are actively harmful, they mislead rather than inform.
Supersession: The practice of closing an outdated ADR as "superseded by ADR NNN" rather than editing its content. Preserves the historical record of what was decided and why, while making the current authoritative decision findable. Never rewrite a superseded record.
Revisit trigger: A named condition, a date, a metric threshold, a system change, an external event, at which a decision should be deliberately reconsidered. Stated up front in the doc. Prevents the passive doc reality divergence that accumulates when nobody is watching.
Doc reality divergence: The gap that develops when systems evolve but their documentation does not. The record describes a design that no longer exists. New engineers trust the record; they're wrong; failures happen. Prevented by supersession, revisit triggers, and a culture that treats outdated records as actionable maintenance work.

Going deeper.

Read: If you haven't read the prior rungs recently, rung 2 (weight calibration), rung 6 (reviewer asks and inverted pyramid), and rung 8 (honest records over time) are the load bearing supports for this lesson. Re reading them with a team practice in mind is different from reading them for personal technique.

Practice: Draft your team's practice guide in the artifact format above. Share it as a draft, not as a policy announcement, but as a working document, with two or three colleagues who've felt the pain of missing or unread docs. Let them edit it. The goal is a guide they'd actually follow, not one you'd theoretically approve of.

For the broken culture: Pick one symptom from the diagnosis section that matches your team most closely. Propose exactly one change to address it, not three. Implement it for six weeks. Evaluate whether the symptom has improved before adding anything else.

Bridge to rung 10: With a functional practice in place, docs being written at the right weight, reviewed with real rigor, kept honest over time, the final question becomes whether a single document can carry every job at once. Rung 10 is the master synthesis: a document that thinks the problem through completely, converges a skeptical senior room that wasn't in the hallway conversations, earns buy in from dissenters, and holds up to the twelve month audit when the context has shifted. That is the culmination. It doesn't require a different kind of intelligence than you've already built, it requires composing everything together, under pressure, for a real audience, with real stakes. The practice you've just installed is what makes that possible: without the discipline of the system, the master level skill is unrepeatable.


Part 14. The Doc That Holds The Room.

L10, The Doc That Holds the Room and the Year.
The master doc does every job at once, under the conditions where each job is hardest: thinking honestly, giving skeptics a real choice, recording durably, converging a divided room, earning buy in from the people who'll live with the loss, and surviving the twelve month audit by a stranger.

Tier: Master Lesson handle: A full decision dossier for a hard, contested, consequential decision, master grade ADR, dissent resolution record, its place in a coherent set of records, and a one page spoken defense, plus a paragraph naming one decision deliberately left undocumented and why.

Intuition.

Think about a stone arch, the kind you see in Roman aqueducts, still standing two thousand years later. Every stone in the arch is under compression. Every stone pushes against its neighbors. The whole structure is in tension with itself, and that tension is what makes it strong. Now look at the very top: the keystone. It is the last stone placed, wedged between the two rising sides. Pull it out and the arch collapses immediately. Not because the keystone is the heaviest stone, or the most carefully carved, but because it is the stone that holds every other force in equilibrium simultaneously.

A master grade design document is the keystone.

The nine rungs below this one each trained you on a single job the doc has to do. Rung 1: write to think, not to announce. Rung 2: earn the cost before you write at all. Rung 3: get the context honest before the solution appears. Rung 4: give reviewers genuine options, steelmanned. Rung 5: assemble the canonical decision record with status, date, and consequences. Rung 6: shape the prose so real humans can actually review it. Rung 7: use the doc to converge a divided room without letting the loudest voice win. Rung 8: keep the record honest as reality shifts, superseding without rewriting history. Rung 9: install the practice for a team that will outlast you.

Each of those jobs, practiced in isolation, is learnable in a month. The mastery is not learning job ten; there is no job ten. The mastery is holding all nine simultaneously, in the conditions where each one is hardest, without trading one off against another. The room is skeptical. The stakes are real. The timeline is compressing. The dissenter is senior. The decision is a one way door. The record will be read twelve months from now by someone who wasn't there, who doesn't have your context, and who will be trying to understand why things are the way they are.

Under those conditions, a doc that does eight of the nine jobs collapses like an arch missing its keystone.

What's actually happening.

The synthesis problem.

Every rung below this one had a discrete skill to acquire. You learn to steelman an option. You learn to write consequences honestly. You learn to hold criteria before options to prevent bikeshedding. These are learnable because you can do them one at a time, in a quiet moment, with unlimited revision.

The synthesis problem is that these jobs are not independent. They pull against each other. Making a doc readable for an executive (rung 6) tends to smooth over the painful specificity that makes consequences honest (rung 5). Writing to converge a divided room (rung 7) tempts you to shade the options so the preferred one looks better than it is, which breaks the honest weighing that rung 4 demands. Keeping a record durable and immutable (rung 8) means you cannot go back and fix the parts that look embarrassing in hindsight, which means you had better get them right the first time, under pressure, in a contested room.

The master doc holds all nine jobs simultaneously. It is direct enough for an executive to read, yet specific enough for an engineer to implement from. It gives dissenting voices a genuine steelman, yet still arrives at a clear decision. It names painful consequences without softening them, yet is written in language that won't trigger defensiveness in the people who proposed the path not taken. It is short enough to be read by a skeptic who is already skeptical of the time cost, yet complete enough to survive the twelve month audit.

This is not a list of techniques to combine. It is a discipline of simultaneous attention.

What a decision dossier is.

At the master level, the output is no longer a single document. It is a dossier, a coherent packet of related records that together tell the complete story of a consequential decision.

The core is the ADR itself: context, options weighed with criteria, decision with status and date, consequences stated honestly. Around the core sit the supporting pieces. A dissent resolution record, not a summary that sanitizes the objections, but a document that names each blocking objection, who raised it, what accommodation was offered, and whether the dissenter reached disagree and commit or remained unresolved. A placement record that shows where this decision sits in the sequence of related decisions, what it depends on, what depends on it. A spoken defense outline, a one page skeleton you could walk a skeptical principal through in fifteen minutes, in a hallway, under pressure.

And then, deliberately, a paragraph about what you chose not to document, a specific decision that was reversible enough, uncontested enough, or low blast radius enough that writing a formal record would have been documentation theater, not thinking. Not lazy omission. Deliberate omission, explained.

Managing the body of records.

A single decision dossier is a stone. A coherent set of dossiers is a cathedral. And like a cathedral, the whole can be magnificent or it can be an incoherent pile of individually fine stones that don't know they're supposed to form arches.

At the architect level, you are not just writing individual records. You are sequencing decisions in a large effort so that each record stands alone, any stranger can pick it up and understand it without reading twenty predecessors, yet the set coheres. A reader who does read the set sees a logical progression: the earlier decisions constrain and enable the later ones; the later ones supersede and extend the earlier ones in a traceable way.

The failure mode here is the graveyard. A graveyard is a collection of individually correct ADRs that have lost their relationship to each other. Records pile up. Some are superseded but aren't marked as such. Some are accepted but refer to a context that has completely changed. Some were accepted, abandoned in practice, and never superseded, technically active, practically dead. A reader trying to understand why the system is the way it is has to read thirty records and reconstruct the logic themselves.

Navigability is the antidote to the graveyard. A navigable record set has a lightweight index, not elaborate tooling, just a document that lists active records in decision order, marks superseded ones, and links related records to each other. A new engineer joining the team can read the index in ten minutes and then pull the five records most relevant to the work they're about to do. The index is itself a living document, maintained as part of the practice (rung 9), not maintained by one hero who will eventually leave.

The sequencing discipline means you think ahead. Before writing a record, you ask: what decision must be true before this one can be made? What decisions will this one unlock or constrain? The answers become explicit dependencies in the record. The record says "this decision presupposes ADR 007 (data storage strategy) and constrains ADR 012 (caching policy)." Now the set has structure. The graveyard grows vines; the cathedral has load bearing walls.

Explicit dependency and supersession links are what separate a navigable set from a graveyard.

Holding the room in person.

A doc that can hold a room in person is a qualitatively different artifact from a doc that gets approved asynchronously by people who didn't read it carefully.

The difference is adversarial. In an async review, a reader who disagrees can close the tab and let the decision happen without them. In a room, a skeptical principal, someone with real authority, real experience, and a genuine objection, is sitting across from you. They have read the doc, or more likely read the TL;DR and skimmed the options section, and they have a position. They may challenge the framing. They may object to the criteria. They may say the preferred option has a fatal flaw you haven't acknowledged. They may simply be the highest status person in the room and used to getting their way.

Holding the room under those conditions requires three things working together.

First, the doc itself must be unimpeachable on the facts. Every claim labeled. Every option genuinely steelmanned. Every consequence honestly stated, including the painful ones. A skeptic who checks your work and finds it accurate will start from a posture of respect, even in disagreement. A skeptic who finds one inflated claim or one softened consequence will dismiss the entire document.

Second, you must be able to walk the doc out loud, not read it. You should be able to say: "Here is the problem, here is who it hurts and how. Here are the forces that constrain our options. Here are three genuine paths forward, here is what each one buys, here is what each one costs, here is when each one wins. Here is why we are proposing option two. Here are the consequences we are accepting. Here is the condition under which we would revisit." You say all of that in fifteen minutes, from memory, in sequence, without the slides. If you need the slides to hold the narrative, the doc is doing compensatory work that should be load bearing knowledge.

Third, and this is the hardest part, you must be able to distinguish between a legitimate blocking objection and a preference dressed as an objection. A legitimate blocking objection is one that, if correct, changes the decision. It introduces new information, surfaces a constraint the doc didn't account for, or identifies a consequence the doc missed. You engage it fully, on the merits, in front of the room. Sometimes it changes the decision. That is not a failure; that is the process working.

A preference dressed as an objection is a position held because of history, ego, sunk cost, or aesthetic disagreement that does not meet the decision criteria the room agreed to before the options were presented. You name it honestly, not in a way designed to embarrass the objector, but clearly enough that the room can see the distinction. "I think what you're describing is a real cost, and I want to make sure I'm understanding it correctly. Is this a case where you believe the consequence I've described is understated, or is it more that you'd weigh this criterion differently?" That question often does more work than any argument.

The deepest judgment: knowing when not to write.

Every technique in this guide points toward writing. That is appropriate, because most teams err toward writing too little, too late, too vaguely, too politely. The preceding nine rungs have armed you against those failures.

But at the master level, the rarest skill is recognizing when the senior move is not to write at all.

The test is rung 2's framework: irreversibility, reach, and contention. A decision scores low on all three when it is a two way door, you can reverse it without significant cost, when its blast radius is small, the people affected can be informed informally, and when there is no genuine disagreement about what to do. A team choosing which of two equivalent HTTP client libraries to use for a new side service is not making an architecture decision in any meaningful sense. Writing a full ADR for it is documentation theater: it looks like rigor, it consumes time and attention, and it adds noise to the record set without adding signal.

The master level move is to say: "This is a two way door with low reach and no genuine contention. We will decide in the standup, implement it this sprint, and note the choice in the PR description. We are not writing a formal record." And then to say it in a way that cannot be read as laziness, specifically, to name the criteria you used, the factors that would flip the judgment (if the reach grows, if contention emerges, if we discover it's actually a one way door), and the lightweight record you are leaving instead.

The deliberately undocumented decision is not a gap in the record. It is a positive choice. Including it in your dossier, as a paragraph that names the decision, names the criteria you used to judge it undocumented worthy, and names the threshold at which you would revisit, is itself evidence of a mature practice. A record set that documents everything with equal weight has lost the ability to signal what matters.

Irreversibility, reach, and contention are the three gates rung 2 uses to decide whether writing at all is the senior move.

The twelve month standard.

Every rung in this guide has pointed toward a single standard: the twelve month review.

Imagine a skeptic who was not in the room when the decision was made. They have no memory of the context, no emotional investment in the outcome, no gratitude toward the people who made the hard call, and no patience for the social dynamics that shaped the process. They are reading your record twelve months later, in a world where the consequences have become visible, where some of the estimates turned out to be wrong, where the option you didn't choose looks better in hindsight than it did at the time. They are trying to understand: was this a reasonable decision, given what was known? Could a reasonable team, working honestly, have reached this conclusion?

This is the standard. Not "does it look good." Not "does it make us look smart in hindsight." Not "does it match what we actually ended up doing." Does it survive the twelve month review by that skeptic?

The doc survives if: the context was stated honestly. The options were genuinely weighed, not staged. The consequences were acknowledged, not minimized. The dissent was recorded, not erased. The revisit triggers were named, not vague. The status was updated when the world changed.

The doc fails if: the problem statement smuggled the solution. The options were a strawman contest. The consequences section listed only the costs of the options not taken. The dissenter was steamrolled and their objection doesn't appear in the record. The revisit trigger was "we'll know it when we see it."

At the master level, you write every sentence of every section with the twelve month skeptic in your mind. Not as an exercise in defensive self protection. As a discipline of honesty. A record that a stranger can trust a year later is a record that is actually true. That standard does not change whether you are writing rung 5 or rung 10. What changes at rung 10 is that you hold that standard simultaneously with all the other jobs the doc is doing, the persuasion, the convergence, the navigability, the spoken defense, without letting any one of them erode the honesty that makes the whole thing worth reading.

The workflow (copy this).

Step 1: Establish decision criteria before touching options.

Write down, in a shared space before the options are drafted, the criteria by which a good decision will be recognized. Be specific. "Performance" is not a criterion. "P99 latency under 200ms at 10k concurrent users" is a criterion. "Team familiarity" is not a criterion. "Ability to hire and onboard engineers in our current market without retraining" is a criterion. Criteria should be enumerable, debatable, and ideally orderable by weight. Get rough agreement on the criteria from the people who will be in the decision room before those people see the options. This is the single most powerful tool for killing bikeshedding before it starts.

Step 2: Write context as pain and forces, not solution setup.

State the problem as who is hurting and how. State the forces that constrain you, hard technical limits, organizational realities, timeline pressure, dependencies you cannot move. State the current state of the system as it actually is, not as you wish it were. Do not let the option you prefer appear in the problem statement dressed as a constraint. Read your own context section and ask: could a reasonable person read this and conclude the right answer is option B (not your preferred option A)? If not, revise.

Step 3: Draft at least three genuine options, including do nothing.

The do nothing baseline is not a joke option. It is the honest answer to: what happens if we make no decision today? Sometimes the do nothing baseline is actually fine, and naming that forces a harder conversation about whether the problem is real. Each option gets a steelman, the strongest possible case for it, written as if by its most thoughtful advocate. Each option gets an honest costs section, including costs that hurt your preferred option. Label every claim: fact (you know it), estimate (you've reasoned about it), or guess (you're not sure). Reviewers who see confidence labels trust the analysis more, not less.

Step 4: Assemble the master ADR.

Header: title, status (proposed), date, decision owner, stakeholders. Context section (from step 2). Decision criteria (from step 1, with weights if you have them). Options section (from step 3, three genuine options). Decision section: which option, stated plainly, with a date. Consequences section: what gets better, what gets worse, what we are accepting. Revisit triggers: specific, named conditions under which this record should be reopened, not "if things change" but "if daily active users exceed 500k" or "if the vendor announces end of life." Status line: Proposed.

Step 5: Write the dissent resolution record.

Before the decision is marked Accepted, document every blocking objection raised. Name the objector (or their role, if the record will be public and naming feels punitive). State the objection in its strongest form, steelman it, do not summarize it dismissively. State what accommodation was offered or considered. State the resolution: did the objector reach disagree and commit? Did the objection change the decision? Did the objection remain unresolved, and if so, does that affect the status? A dissent resolution record that says "one senior engineer disagreed with the data storage consequence and was not persuaded; they have agreed to proceed under disagree and commit and will raise the question at the six month review" is honest and durable. A record set with no dissent in it is a record set that was never contested, which means either the decisions were trivial or the dissent was erased.

Every blocking objection lands in exactly one of these three resolved states, not left ambiguous.

Step 6: Place the record in the set.

Update the record index. Mark what this decision depends on. Mark what decisions this decision unlocks or constrains. If this decision supersedes an earlier one, mark the earlier one superseded (status: Superseded by ADR N) and link forward. Do not leave a record as Accepted when the world has moved on. The five minutes of index maintenance now is the difference between a navigable set and a graveyard.

Step 7: Draft the spoken defense.

Write a one page outline, not a script. Five sections: problem (two sentences), forces (three bullets), options (one sentence each, with the single most important tradeoff per option), decision and why (three sentences max), consequences accepted (two bullets). Practice saying it out loud to someone who hasn't read the doc. You should be able to do it in twelve minutes. If you can't, the doc has a structure problem, the logic is not load bearing enough to be walkable from memory.

Step 8: Write the deliberate omission paragraph.

Name one decision that was made in the same period that you deliberately did not write a formal record for. State the decision in one sentence. State the criteria that made it undocumented worthy, specifically, which of the rung 2 factors (irreversibility, reach, contention) were low enough that formal documentation would have been theater. State the lightweight record left instead (PR description, team note, Slack decision thread). State the threshold that would flip the judgment. This paragraph belongs at the end of the index, not buried in an individual record. It demonstrates that the practice has judgment, not just compliance.

Produce the artifact.

The decision dossier is four parts. Below is the skeleton for each.

Pitfalls.

Pitfall 1: A doc that nails one job and fails another

The tell: the review comes back with "great writeup, but we don't actually agree on option B", or, a year later, someone reads the record and says "this is well written but it doesn't say what consequences we accepted." A doc that is beautifully readable but fails the twelve month review. A doc that achieved perfect consensus but through option staging, not honest deliberation. A doc that recorded the decision faithfully but in language so technical that the executive team never understood what they approved.

Fix: After drafting, read the doc through each of the nine rung lenses in sequence. Does it think honestly (rung 1)? Earn its cost (rung 2)? State context without smuggling (rung 3)? Give genuine options (rung 4)? Record durably (rung 5)? Read cleanly (rung 6)? Converge honestly (rung 7)? Survive time (rung 8)? Each check takes two minutes. Together they catch the single job failures before the doc goes out.

Pitfall 2: A record set that's individually fine but collectively incoherent

The tell: a new team member reads six ADRs trying to understand the system and comes away more confused than they started. Records refer to contexts that no longer exist. Records are superseded in practice but not in status. The set has no index, no dependency graph, no sequencing logic. The cathedral has turned into a graveyard.

Fix: Maintain the index as a first class artifact, not a nice to have. Treat status updates (marking a record Superseded, adding a dependency link) as part of the cost of writing any new record. Budget the five minutes. The index is what turns a pile of stones into load bearing architecture.

Pitfall 3: Defending by authority instead of reasoning

The tell: when challenged in the room, you appeal to your role, your tenure, or the seniority of the people who already agreed, rather than walking back through the evidence and the criteria. "We've already aligned on this" is not a response to a legitimate blocking objection. "The VP approved this last week" is not an argument.

Fix: Treat every challenge in the room as a chance to either strengthen the record or update the decision. If the challenge is a legitimate new constraint, say so out loud: "That's new information that the doc didn't account for. Let me take that away and revise." If the challenge is a preference that doesn't meet the agreed criteria, explain that distinction clearly and return to the criteria. The criteria are the ref. You appeal to the ref, not the crowd.

Pitfall 4: Writing the doc when the senior move was to skip it

The tell: the team spends two hours in a doc review for a decision that took two minutes to make, is trivially reversible, and had zero disagreement. Everyone's frustration is audible. The doc exists because "we do design docs for things like this," not because the decision warranted one. The practice has become compliance theater.

Fix: Apply the rung 2 test explicitly before initiating a formal record. Make the judgment call visible, say in the team channel or standup: "I considered writing an ADR for this and decided the blast radius and reversibility don't warrant it. Here's the lightweight record instead." Visible judgment is not laziness. Invisible judgment looks like laziness.

Pitfall 5: Mistaking length or polish for mastery

The tell: a thirty page document with a beautiful table of contents, professional formatting, numbered subsections, and a bibliography. The consequences section is two sentences. The dissent resolution record doesn't exist. The revisit triggers are "as circumstances warrant." The doc looks like architecture. It is not.

Fix: Length is not a signal of quality. The master doc is exactly as long as it needs to be and no longer. Every section earns its place by answering a specific reader question that the twelve month skeptic will have. If a section exists for appearance, cut it. If a section is thin where it should be load bearing, strengthen it regardless of length.

Pitfall 6: Never marking the decision's own expiry

The tell: a record from three years ago, marked Accepted, sitting in the index next to records from last month. The context it describes no longer exists. The system it addresses has been replaced. The team members it names have all left. Nobody superseded it because "it's not technically wrong." It is technically wrong. It describes a world that is gone. Readers who trust the record set will be misled.

Fix: Every record should have a revisit by date or a named trigger, and one of those triggers should be "the thing this decision is about no longer exists." When a system is decommissioned, the ADRs that governed it should be marked with a terminal status, Superseded, Retired, or at minimum a note that the context no longer applies. A graveyard of zombie records is a trust erosion event waiting to happen.

Terms used.
ADR (Architecture Decision Record): A single purpose, immutable record of one consequential technical or organizational decision, context, options weighed, decision with date and status, and honest consequences.
Decision dossier: The full packet for one consequential decision: the master ADR, the dissent resolution record, its placement in the record set, and the spoken defense outline.
Record set / body of records: The collection of all ADRs and design docs for a system or team, the cathedral rather than the individual stones. Healthy when navigable and sequenced; unhealthy when a graveyard.
Navigability: The property of a record set that allows a new reader to find the records relevant to their work in minutes, understand the progression of decisions, and identify what is active versus superseded. Requires a maintained index.
Holding the room: The live skill of walking a skeptical, senior group through a decision, options, tradeoffs, accepted consequences, revisit conditions, under pressure, without capitulating to authority and without steamrolling legitimate objection.
Twelve month review: The standard test for a record: can a skeptic who was not in the room, reading twelve months later in a world where consequences are visible, determine that this was a reasonable decision made honestly by reasonable people?
Knowing when not to: The master level judgment that identifies decisions too reversible, uncontested, or low blast radius to warrant a formal record, and names that omission explicitly rather than leaving a gap.
Dissent resolution record: A document separate from or appended to the ADR that names each blocking objection, its steelmanned form, the accommodation offered, and the resolution (disagree and commit, changed decision, or unresolved).
Disagree and commit: The resolution mode in which a dissenter, not persuaded but out of legitimate objections, agrees to proceed and not relitigate the decision passively.
Supersession: The act of marking an older record as replaced by a newer one, updating its status to Superseded, linking forward, rather than editing the older record. Preserves the historical truth of what was decided and why.
Blocking objection: An objection that, if correct, would change the decision. Distinct from a preference or an aesthetic disagreement. Must be engaged on the merits, not dismissed by authority.
Steelman: The strongest possible version of an argument or option, written as if by its most thoughtful advocate, not as a strawman to be easily dismissed.
Consequences: The honest downstream effects of the decision, what improves, what gets worse, what is accepted, what is deferred. The most commonly minimized section of a real ADR and the most scrutinized in a twelve month review.
Revisit trigger: A specific, named condition under which a closed record should be reopened. Not "if things change." A named threshold, event, or date.
Documentation theater: The practice of writing formal records because the process requires them, not because the decisions warrant them, consuming time and attention, adding noise to the record set, and eroding trust in the practice.
Do nothing baseline: The option of making no decision and letting the current state persist. Always a genuine option. Often the honest answer to "what happens if we don't act."
Inverted pyramid: Writing structure that leads with the decision and conclusion, then provides supporting evidence, the opposite of the suspense structure that buries the conclusion. Required for skimmability with senior readers.
Buy in: Not enthusiastic agreement, but genuine acceptance, including from the people who didn't get their preferred option. Buy in from dissenters requires that their objection was heard, steelmanned in the record, and resolved through the process, not steamrolled.
Practice weight: The calibration of how formal the team's documentation practice is, set to match the team's risk profile, reversibility of decisions, and cost of writing. Too heavy for low risk work is theater; too light for high risk work is negligence.

Going deeper.

Read:
Go back to the rubric for this guide and use it against a real document you have written or been party to. Not a practice doc, a real one, for a real decision, where real consequences landed. Score it honestly against the twelve month standard. The gap between where you scored it and where it actually lands under audit is your next learning edge.
Read decision records from open source projects that have published their ADR history. Several large projects maintain public ADR directories. Read the oldest records in the set and the newest, and look for the change in quality and navigability over time. Notice what degrades without maintenance.

Practice:
Take the hardest contested decision you have been part of in the last year, one that was messy, where someone left the room unhappy, where the context has shifted since. Write the decision dossier for it now, retroactively, as if you were writing it at the time. Include the dissent resolution record. Include the deliberate omission paragraph for something adjacent that you chose not to document. Then ask: does it survive the twelve month review? What would the person who disagreed say if they read it?
Practice the spoken defense. Find a colleague who wasn't involved in a real decision you made. Give them the one page outline. Ask them to push back on the hardest part. Do it without the doc in front of you. If you lose the thread, that's the signal about where the doc's logic is weakest.

Bridge:

There is no rung eleven. The capstone synthesis is not a destination you arrive at, it is a standard you hold. Every decision you write from here forward is an opportunity to hold all nine jobs simultaneously, under the conditions where each one is hardest, and to check the result against the twelve month standard.

The standard never changed from rung 1: does it survive the twelve month review by a skeptic who wasn't in the room?

At rung 1, that question was aspirational. At rung 10, it is the only question that matters.


Part 15. Debug.

Design Docs & ADRs: Debugging at Staff Level.
The staff level playbook for when the practice itself is failing, how a doc culture rots, how to triage a document that isn't landing, and how to corner the classic nightmares: the rubber stamp, the smuggled solution, the record that quietly went stale.

Debugging here is not chasing a stack trace, it is diagnosing when the discipline of thinking on paper has broken and correcting course. The "bugs" live in three layers: in a single document that isn't doing its job, in a review that produced the wrong outcome, and in a whole doc culture that has drifted into theater or silence. A staff engineer reads the symptom, localizes the fault to the right layer, and applies the one specific fix, not more process. The bar you debug against is the one that runs through the whole ladder: does this record survive a twelve month review by a skeptic who wasn't in the room?

How this layer fails.

The characteristic failure modes of this practice, specific to it:
Documentation theater. A doc written after the decision was made, restating what the code already says, produced to satisfy a checkbox. It looks identical to a real working doc from across the room; the difference is entirely in when and why it was written. This is the signature failure, the practice going through the motions with the thinking removed.
The smuggled solution. The problem statement already contains its answer ("the problem is we don't have a cache"), foreclosing the alternatives before the doc has listed them. The doc looks like it considered options; it never actually opened the question.
The rigged comparison. Real looking options that exist only to lose, a favorite in three paragraphs flanked by two strawmen. The moment a reviewer catches one, they distrust the entire document.
The rubber stamp. A review that produced approval without scrutiny. Everyone said "LGTM"; nobody found the flaw that shipped. The review ritual ran but generated no signal.
The bikeshed. The group spent its energy on the trivial but easy (the color of the shed) and waved through the consequential but hard (the reactor). Lots of comments, all on the wrong things.
The sales pitch. A consequences section listing only upsides. Every real decision creates new problems; a record that names none is not trusted by anyone who's been burned.
Silent staleness. The doc and reality diverged and nobody noticed. The record still reads as gospel while the world it described is gone, the slow rot that eventually poisons trust in all the records.
Process metastasis. The template grew into a twelve section form; a doc and three approvals now guard a variable rename. People route around it because not documenting is faster. This is the opposite pole failure from theater, and it produces the same end state: the practice stops doing real work.
The document nothing culture. No records at all. Every quarter the team rediscovers the same argument from scratch; new hires inherit decisions with no trace of why.

The triage sequence.

When a document isn't landing, it's being ignored, contested, or rubber stamped, work these in order. The order matters because each step is cheaper than the next and rules out the most common cause first.
First, check the gate, should this doc exist at all? Before debugging the doc, ask whether the decision was even doc worthy. A doc that nobody engages with is often a doc that shouldn't have been written: a two way door dressed up in ceremony. If the decision is reversible, local, and uncontested, the bug isn't in the writing, it's that you wrote at all. This is first because it's the cheapest possible fix (delete the doc, ship the change) and the most commonly missed.
Second, read the top paragraph alone, is the decision even findable? A correct decision buried in paragraph nine reads as no decision at all. If a skeptical reader can't get the ask and the rationale in the first thirty seconds, the problem is structure, not substance, and you fix it by hoisting the decision and its one paragraph rationale to the top before you touch anything else. You check this second because it's the highest frequency reason a good doc gets ignored.
Third, read the context section with the proposal deleted, is the question actually open? If a stranger reading only your context can arrive only at your answer, the solution is smuggled and every downstream option is theater. This is third because it's the root cause of the most expensive class of failure, a doc that looks thorough but decided nothing, and because it's invisible until you deliberately amputate the proposal and read what's left.

The logic of the order: rule out "shouldn't exist" (free), then "can't be found" (cosmetic), then "didn't actually think" (structural). Cheap and common before expensive and rare.

Localizing the fault.

The search space is "why isn't this practice working," and you halve it with deliberate cuts:
Cut by layer: document, review, or culture. Is this one doc broken, or is every doc here broken the same way? One bad doc is an authoring problem; the same pathology across every doc is a template or culture problem, and fixing the single document won't help. Ask "is this doc unusually bad, or typical?", the answer tells you which layer to work.
Cut the doc at the proposal line. Everything above the proposal is context and options (the thinking); everything below is decision and consequences (the recording). Read only the top half: if the question feels foreclosed there, the fault is upstream in the thinking. Read only the bottom half: if it reads as a pitch with no downsides, the fault is downstream in the honesty. This single cut separates "didn't think hard enough" from "won't admit the cost."
Cut the review by who was asked what. A rubber stamped review usually has one root cause: nobody was given a blocking ask, so nobody read as if their objection mattered. Check the asks before you blame the reviewers. Bikeshedding has a different signature, check whether criteria were stated before options; if they weren't, that's your fault, upstream of any reviewer's behavior.
Cut culture by the symptom's shape. A broken doc culture announces itself in exactly one of three shapes: nobody reads them (theater or wall of text), everybody rubber stamps (no real asks, synchronous unread reviews), or the template metastasized (process for its own sake). Name which shape you're seeing before prescribing, the three need opposite fixes, and reaching for "more process" against a metastasis symptom makes it strictly worse.

The hard bugs.

The classic nightmares of this practice, and how a staff engineer corners each:
The rubber stamp (the silent no op review). The review ran, everyone approved, and the flaw shipped anyway. It's a heisenbug: the moment you ask "did you review this?" people say yes, because they did look, they just weren't asked to look for anything. Corner it by changing the observation into a demand: give exactly one named person a blocking ask on the one part that scares you, in writing, async, before any meeting. A blocking ask on a specific claim is the only reliable way to convert "LGTM" into a real read. If it still comes back clean, ask that person to state the strongest objection they considered and dismissed, that flushes out whether they engaged at all.
The smuggled solution (the foregone conclusion). The hardest to see because it hides in the part you're most confident about, the problem statement, which you wrote fastest because you already held it in your head. It's a prod only bug in the sense that it's invisible to you; only a fresh reader triggers it. Corner it the way you'd bisect: delete your entire proposal and hand the context alone to someone who wasn't in the room. If they can't form an independent opinion, or can only reconstruct yours, the problem is proven and located, now find the sentence doing the smuggling and rewrite the pain without its answer.
Silent staleness (the record that lies with a straight face). The record still reads as authoritative while the world it described is gone. This is the clock related nightmare of the practice, it's a function of time, not of any single reading, and it gets worse the longer nobody looks. It's insidious because a well formatted stale record is more dangerous than a messy one: the tidiness reads as trustworthy. Corner it by building the tripwire before the rot: name revisit triggers as observable conditions at authoring time, ideally tied to a metric your monitoring already emits, so the record can announce its own expiry instead of waiting for a human to remember. For records already suspected stale, don't edit them to look current, write a superseding record that states what changed, preserving the honest history.
The bikeshed (energy on the trivial). The review generated a hundred comments, all on naming and formatting, none on the irreversible interface choice. It's a race condition of attention: the easy questions everyone has an opinion on win the race for the group's energy before the hard questions get any. Corner it by controlling the sequence, state and get agreement on the decision criteria before the options, so "I just prefer X" has nowhere to land and the trivial has no oxygen. If the shed is already being painted in the thread, redirect explicitly: "parking the naming; the blocking question is the interface, objections there before anything else."
The trust cascade (one rigged comparison poisons the whole corpus). A reviewer catches a single strawman option and now distrusts every document you've written, including the honest ones. This is the practice's cache invalidation bug: one bad entry silently invalidates the reader's trust in the entire cache, and you often don't learn it happened. Corner it preventively, steelman the option you're about to reject inside your own doc, and label load bearing claims as fact / estimate / guess so a reviewer can attack the weak joint directly instead of concluding the whole thing is rigged. Once trust is lost, you can't argue it back; you rebuild it one visibly honest document at a time, starting with a consequences section that names a downside painful enough to prove you're not selling.

False trails.

Symptoms in this practice that reliably point people at the wrong cause:
"Nobody's reading our docs, so we need a stricter template." The stricter template is almost always the cause, not the cure. Unread docs usually mean the decision is buried below the fold, or the docs are theater nobody needs, both made worse by more mandatory sections. Check findability and doc worthiness before adding a single field.
"The review was contentious, so the decision must be wrong." Contention is often a sign the doc is working, it surfaced a real disagreement cheaply, on paper, before it got expensive in code. A frictionless review is more suspicious than a heated one; silence frequently means nobody read it, not that everyone agreed.
"We keep re litigating this decision, so we need more detail in the record." More detail rarely fixes re litigation. The usual root cause is a missing or unagreed criteria section, people re argue because they never agreed what they were deciding on, or an absent revisit trigger, so nobody can tell whether re opening is legitimate. Detail treats the symptom; criteria treat the cause.
"This person keeps objecting, so they're being difficult." The repeat objector is frequently the one stakeholder whose real concern was never actually addressed in writing, only out voted in a meeting. The fix isn't to route around them; it's to steelman their view in the doc and answer it, which usually converts a "difficult" reviewer into a signer.
"The doc is thorough and well structured, so the thinking is sound." Structure is a trust instrument, not a correctness one. A beautifully shaped ADR can enshrine a bad decision, and its polish makes the bad call more likely to sail through. Don't let good formatting stand in for a checked claim.

When to stop debugging.

The same reversibility judgment that governs whether to write a doc governs whether to keep fixing one under pressure. A staff engineer stops root causing and stabilizes when the cost of continued deliberation exceeds the cost of a wrong but reversible call.
Two way door, clock ticking: stop and ship. If the decision is cheaply reversible and the group is still circling, the debugging is the problem, you've turned a fast call into a standing meeting. Make the call, note it's reversible, and move; you can walk it back if it's wrong. The most senior move here is sometimes to declare the doc done, or to declare it was never needed.
Contested and one way, but a deadline forces the issue: narrow, don't abandon. When you can't fully converge a divided group before you must act, don't ram it through and don't stall. Ship the smallest reversible slice, and record the unresolved disagreement explicitly, who objected, what remains open, and the revisit trigger that will force the reckoning. A one way door you can't fully close yet gets a documented "decided under time pressure, revisit at X," not a fake consensus.
The record is on fire and being cited wrong: mitigate the record first. If a stale or wrong ADR is actively steering live work, your first move is not the perfect superseding record, it's to flip the status to deprecated or proposed superseded so nobody keeps citing a dead decision as gospel while you write the replacement. Stop the bleeding, then do the honest history.

Preserving evidence while you stabilize. The immutability rule is exactly what protects the evidence: you never edit an accepted record to make yourself look right in hindsight. When you stabilize, you append, a status change, a superseding record, a note that the decision was made under time pressure, so the trail of how understanding evolved stays intact, mistakes included. That preserved history is the difference between a body of records worth reading and a graveyard nobody trusts. Mitigating fast and recording honestly are not in tension; the append only discipline is what lets you do both at once.

See also.
Tools, the instrument panel for this practice
Concepts ladder, the ten rungs
L07: closing bikeshedding and earning buy in
L08: honest records as reality shifts
L09: designing the practice for a team
Code review
Decision making
Staff level thinking


Part 16. Tools.

Design Docs & ADRs: Tools.
The staff engineer's instrument panel for thinking on paper, the templates, matrices, registers, and review rituals that force the thinking and hold the record honest across the twelve month review.

This is a practice, not a technology, so its "tools" are not binaries you install, they are the concrete instruments you reach for when a decision is on the table: the shapes you pour thinking into, the artifacts that make a review cheap, and the light machinery that keeps a body of records from rotting into a graveyard. A staff engineer treats these the way a surgeon treats a tray: laid out, labeled, and reached for without hunting, because the moment you need them is the moment you have the least attention to spare.

The toolbox at a glance.

Core tools, deeply.

The doc worthiness gate.

What it is. A three signal filter you run before writing: irreversibility, reach, contention. If none fire, the decision is reversible, local, and uncontested, and the doc is overhead.

How a staff engineer actually uses it. Not as a form, but as a five second reflex before opening the template. The tutorial framing is "decide whether to write a doc." The real use is inverted: you assume you are not writing one, and you make the decision force you across the gate. This is deliberate friction against the most expensive failure of the practice, process metastasis, where a template and three approvals guard the renaming of a variable. The staff move is being visibly comfortable saying "this is a two way door, we'll just build it and write nothing," because that sentence is what gives your heavy docs their credibility. A team that documents everything can't tell you what actually mattered.

One power move. When you decline to write a doc for a decision someone expected one for, leave a single line in the pull request or the chat thread: "one way check, reversible, local, no live disagreement, so no ADR." That one sentence is the record that you considered it, and it inoculates you against the later accusation that you skipped diligence.

Blind spot. The gate can't see contention that hasn't surfaced yet. A decision that looks uncontested to you may be quietly disputed by someone who hasn't spoken. Reach and irreversibility you can assess alone; contention you can only partly see, which is why the async review thread exists downstream.

The ADR spine.

What it is. The four part shape, context and forces, options considered, the decision with a status and date, and the consequences accepted, that makes a record self contained.

How a staff engineer actually uses it. Backwards from where the beginner uses it. A beginner fills the sections top to bottom and treats consequences as a formality. A staff engineer drafts the consequences section early and lets the pain it exposes talk them out of the decision. The consequences block is the honesty organ of the whole document: a record that lists only upsides is a sales pitch, and one burned reviewer will distrust every doc you write after. Writing the downside you don't like, the new problem this decision creates, is the single highest trust move available to you, so you spend real effort there, not on polishing the pitch.

One power move. Write the consequences section as if the decision has already gone wrong and you're explaining to next year's on call why. That framing drags out the failure modes a hopeful author skips.

Blind spot. The spine records a decision cleanly but says nothing about whether it was a good one, a beautifully structured ADR can enshrine a bad call. Structure is a trust instrument, not a correctness instrument. Correctness comes from the options work and the review, not the shape.

The context block.

What it is. The problem stated as pain and who, plus the forces: requirements, hard constraints, the deadline, the systems that already exist, the team's real size and skills, the world as it is today, before anything you want to change.

How a staff engineer actually uses it. As a trap for smuggled solutions. The characteristic sin is "the problem is we don't have a cache", a solution wearing a problem's clothes that forecloses the alternatives before the doc has listed them. The staff habit is to read your own context section and ask: could a competent stranger read this, stop before my proposal, and independently arrive at a reasonable answer? If they can only arrive at your answer, the context is rigged; if they can't form an opinion at all, it's incomplete. You write context to open the solution space, not to narrow it.

One power move. Hand the context section alone, proposal deleted, to someone who wasn't in the room and ask what they'd do. Their answer is a free audit of what you left out or smuggled in.

Blind spot. Context captures the forces you can name. It cannot capture the constraint nobody thought to state, the unwritten assumption everyone in the room shared and therefore never wrote. Those are exactly the ones that make a year later reader misunderstand the whole document.

The options matrix.

What it is. At least three genuine alternatives, your preferred approach, a meaningfully different one, and the "do nothing / keep what we have" baseline, each with what it buys, what it costs, and the conditions under which it would genuinely win.

How a staff engineer actually uses it. As a strawman detector aimed at their own draft. The tell of a rigged comparison is alternatives that exist only to lose: a favorite in three paragraphs, flanked by two throwaways in a sentence each. Reviewers smell it instantly and the cost is the whole document's credibility. So the staff move is to steelman the option you're about to reject, state its strongest possible case in your own doc, and only then show why your pick still wins on the agreed criteria. The goal isn't to win the comparison; it's to make winning it mean something.

One power move. For the option you like least, write the one sentence world in which it's obviously the right call. If you can't, you don't understand it yet, and you're not ready to reject it.

Blind spot. The matrix compares the options you thought of. It is silent on the option nobody raised, the fourth approach that would have beaten all three. No amount of fairness within the table protects you from a missing row.

The criteria list, stated first.

What it is. The decision criteria, the weighted things you actually care about, written down before the options are compared.

How a staff engineer actually uses it. As the antidote to bikeshedding. When the criteria are agreed first, "I just prefer X" has nowhere to land: the conversation is forced onto "does X actually score better on the criteria we agreed?" The sequence is the whole trick. State criteria after the options and they'll be quietly reverse engineered to justify the favorite; state them first and they discipline the argument onto evidence and weights instead of taste.

One power move. Get explicit agreement on the criteria in a first, cheap round before anyone argues options. A stakeholder who signs off on the criteria has spent their veto, they can no longer relitigate on pure preference later.

Blind spot. Criteria can be gamed by weighting. Two people can agree on the same four criteria and still reach opposite decisions by disagreeing on their weights, and the weights are where the real values hide. Naming the criteria doesn't settle the argument; it just moves it somewhere honest.

The claim label.

What it is. A tag on each load bearing sentence marking it fact, estimate, or guess.

How a staff engineer actually uses it. To route a reviewer's scrutiny to the weak joints. An unlabeled comparison forces a skeptic to argue with your conclusion; a labeled one lets them attack the specific guess your conclusion rests on. Marking your own reasoning "guess" is not weakness, it's the move that makes the facts around it believable. The staff engineer labels down, not up: when in doubt, call it an estimate, never dress a guess as a fact.

One power move. Find the single guess your recommendation most depends on and label it loudly, then say what would turn it into a fact. You've just written the reviewer's most useful comment for them, and pre empted your harshest critic.

Blind spot. Labels describe your confidence, not your accuracy. A sentence marked "fact" can still be wrong; the label only tells the reader how surprised you'd be. Confident and wrong looks identical to confident and right on the page.

The reviewer ask line.

What it is. A per audience line naming the feedback you need: a blocking objection that must be resolved before you proceed, an optional opinion you'll weigh, or an FYI where you're only keeping someone informed.

How a staff engineer actually uses it. As the cure for the two default reviewer failure modes, rubber stamping and nitpicking, both of which come from a reviewer not knowing what's being asked. Naming the ask turns a review into signal. The staff move is to route by person: the principal who owns the system gets a blocking ask on the interface; the neighboring team gets an FYI on the timeline; the junior gets an optional ask that also happens to teach them how the decision was made.

One power move. Give exactly one person a blocking ask and everyone else optional or FYI. Diffuse "please review" gets diffuse attention; a named blocker gets a real read from the one person whose objection could actually stop you.

Blind spot. The ask line manages the review you invited. It's blind to the stakeholder you forgot to invite, and their objection tends to arrive latest and most expensively, after the decision feels settled.

The status header and the revisit trigger register.

What they are. The status header is the one word state on every record, proposed, accepted, superseded, deprecated, plus a date. The revisit trigger register is the set of specific, observable conditions ("if write volume crosses X," "if the vendor sunsets this API," "if we add a second region") that should reopen the decision.

How a staff engineer actually uses them. Together, to build expiration into the record so it can tell its own readers when it has gone stale, instead of rotting silently while everyone cites it as gospel. The immutability rule is load bearing: once accepted, a record is not silently edited; when the decision changes you write a new record that supersedes it, referencing the old one and stating what changed in the world. That preserves the most valuable thing a body of records offers, a true history of how understanding evolved, mistakes included.

One power move. Write at least one revisit trigger as a number your monitoring already emits, so the register can in principle page you rather than waiting for a human to remember. A trigger tied to an existing metric is a trigger that will actually fire.

Blind spot. Triggers only catch the futures you imagined. The change that actually invalidates the decision is often one you never listed, a shift in a dimension you didn't think to watch. The register narrows the blind spot; it never closes it.

The decision log / index and the async review thread.

What they are. The log is where records live (in the repo beside the code, or a wiki), how they're numbered, and how they're found. The async thread is the written review where people object in the margins before anyone gathers.

How a staff engineer actually uses them. As the practice's durable spine, the part that has to survive the departure of its most diligent author. The staff instinct is to keep both light enough to actually sustain: an index nobody updates is worse than none, because it lies about being complete. The async thread does the convergence work so the meeting doesn't have to; a synchronous review where nobody read ahead has rebuilt the hallway conversation the doc was meant to replace, with worse acoustics.

One power move. Put the records next to the code they govern and link them from the pull request that implements them, so the decision and its execution are one click apart forever. Distance between a decision and its code is how both drift.

Blind spot. The log tells you a decision was recorded, not that it's still true. A tidy, well numbered index of stale records is the most dangerous kind, it looks trustworthy, which is exactly what lets a dead decision keep steering live work.

Choosing under pressure.
A decision just landed in your lap and you don't know if it's doc worthy. Reach for the gate first, always. Run the three signals; if none fire, write the one line "no ADR" note and go build. Spending an hour on a template for a two way door is the failure the gate exists to prevent.
The room is split and the argument keeps circling. Reach for the criteria list before you touch the options. State and get agreement on what you're deciding on, first, the circling is almost always people arguing options while privately disagreeing about criteria they never named.
You need a real read from busy people and keep getting rubber stamps. Reach for the reviewer ask line and the async thread. Name one blocking ask to one person, put it in writing, and reserve the meeting for genuine unresolved disagreement. Undirected "please review" is what rubber stamps are made of.
The decision is made and correct but nobody will read the doc. Reach for the inverted pyramid and the status header: decision and one paragraph rationale at the very top, everything else layered below. A correct decision in an unreadable doc is a decision nobody checks.

Setup that pays rent.

The staff move is that the incident is not the time to add logging, and the contested meeting is not the time to invent your template. Configure these before you need them:
A house ADR template, checked into the repo. One agreed shape, context, options, decision, consequences, status, date, revisit triggers, so nobody negotiates structure while a decision is hot. The template is where the practice's standards live; make it the path of least resistance.
A numbered, indexed home for records, next to the code. Decide once where decisions live and how they're numbered, so the fiftieth record files itself. Retrofitting an index onto a scattered pile of decisions is far more work than starting one empty.
A default reviewer ask convention. Agree as a team on what blocking / optional / FYI mean, so the labels carry weight the first time someone uses them under pressure.
A standing revisit trigger habit. Make "what would reopen this?" a required line in the template, so expiration is built in at authoring time rather than bolted on during a painful year later audit. The cheapest moment to name a decision's expiry is the moment you make it.
A light supersession ritual. Decide in advance that changed decisions get a new record, never a silent edit, so when reality shifts, the honest move is also the easy, obvious one, and your history stays true.

See also.
Concepts ladder, the ten rungs
Debugging the practice at staff level
Code review as a sibling review discipline
Staff level thinking
Engineering communication


Part 17. Dictionary.

Writing Design Docs & ADRs, Thinking on Paper Before You Build, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English and listed roughly alphabetically.
ADR (Architecture Decision Record): A short, single purpose document that records one significant architectural or technical decision, the context that made it necessary, the options considered, the choice made, and the consequences expected. ADRs are meant to be small, immutable after acceptance, and superseded rather than edited when the decision changes.
Anchoring: A cognitive bias in which the first number, option, or framing presented to a group pulls all subsequent discussion toward it. In design docs, anchoring happens when the "preferred" option is listed first or described in noticeably more detail, making the comparison dishonest before reviewers have read a word.
Async first review: A review practice in which written feedback is the primary channel, reviewers read the doc, leave comments, and signal their stance in their own time, rather than requiring a synchronous meeting. Async first scales to distributed teams, creates a searchable feedback record, and often produces higher quality input because reviewers can think before responding.
Audit (of records): A periodic check, often done six or twelve months after a decision, to verify that the written record still accurately reflects reality: whether the chosen option was actually built, whether the stated consequences materialized, and whether the decision still stands. An audit surfaces stale records and debt before it compounds.
Bikeshedding (Parkinson's law of triviality): The tendency of groups to spend disproportionate time on low stakes, easy to visualize details (the color of a bikeshed) while glossing over high stakes, hard to visualize ones (the nuclear reactor next door). In design reviews, bikeshedding usually means long debates about naming or formatting while architectural risks go unchallenged.
Blast radius: The scope of harm if a decision turns out to be wrong, how many systems, teams, users, or data records are affected. A decision with a large blast radius is harder to reverse and justifies more thorough documentation and review than one whose failures are contained.
Blocking objection: A reviewer's signal that they cannot approve the doc in its current form, not a preference, but a substantive concern (a safety risk, a logical flaw, a violated constraint) that must be resolved before the decision proceeds. Distinguishing blocking objections from optional opinions is essential for efficient review.
Bus factor: The number of people who would need to be suddenly unavailable ("hit by a bus") before a team loses critical knowledge. A written decision record raises the bus factor by making context available to anyone, not just the original decision makers.
Buy in: The state in which affected stakeholders understand a decision well enough to support, or at least not actively obstruct, its execution. Buy in does not require agreement; it requires that dissenters feel their objections were heard and fairly considered. A well constructed doc earns buy in; a surprise announcement does not.
Confidence label (fact / estimate / guess): An explicit tag attached to a claim in a design doc that signals how certain the author is. "Fact" means the claim is verifiable and verified. "Estimate" means it is a reasoned projection based on data. "Guess" means it is informed intuition without hard evidence. Labeling confidence lets reviewers focus scrutiny where it matters most.
Consequences: The section of an ADR or design doc that states what the chosen decision is expected to produce, benefits, costs, risks, follow on work, and known trade offs. Good consequences sections are honest about downsides, not just upbeat about benefits.
Contention: The degree to which reasonable people on a team disagree about a decision. High contention is a strong signal that a written record is worth its cost, because it means the decision is non obvious and the reasoning needs to be shared beyond the room where it was made.
Context: The background a reader needs before they can evaluate a decision, the pain being felt, the forces at play, the constraints in effect, and the current state of the system. Writing context before any solution is a discipline because authors naturally want to jump to answers, but reviewers who lack context cannot give useful feedback.
Cost of change curve: The observation that the cost of fixing a bad decision rises steeply the later it is caught, a wrong assumption in a doc costs seconds to delete, the same assumption baked into deployed infrastructure can cost weeks. Design docs exist precisely to exploit the flat, cheap part of this curve.
Current state: A description of how things work right now, before the proposed change, the existing architecture, processes, pain points, and relevant history. Writing current state forces the author to ground the proposal in reality and prevents reviewers from having to reverse engineer the baseline from the solution.
Decision criteria: The values, requirements, and trade offs that a good option must satisfy, written down before options are evaluated so that the evaluation is principled rather than post hoc rationalization of a predetermined preference. Criteria might include latency targets, operational complexity, team familiarity, or cost ceilings.
Decision dossier: An informal term for a richer design doc that bundles everything a senior reviewer needs: context, options, criteria, the recommended decision, consequences, open questions, and appendices. Unlike a minimal ADR, a dossier is appropriate when the decision is high stakes enough to justify the reading investment.
Deprecation: The formal notice that a decision, document, system, or API is no longer the recommended path, even if it has not yet been removed. In the context of records, a deprecated doc should say what replaced it and why, rather than silently disappearing.
Design doc: A written artifact produced before or during implementation that records the problem being solved, the options considered, and the approach chosen. Design docs range from a one page ADR to a multi section dossier; the appropriate size depends on the stakes, reversibility, and audience of the decision.
Disagree and commit: A team norm in which a person who opposed a decision agrees to support its execution fully once the decision is final, rather than passively resisting or relitigating it. A good design doc enables disagree and commit by making the decision and its rationale explicit, so dissenters know exactly what they agreed to move past.
Doc reality divergence: The condition in which a written record no longer matches what was actually built or decided, the doc says one thing, the system does another. Doc reality divergence is the primary way documentation erodes trust; it is prevented by supersession, audits, and revisit triggers rather than by never writing docs.
Doc worthiness: Whether a particular decision justifies the cost of writing and maintaining a formal record. A decision is doc worthy when it is sufficiently irreversible, affects enough people, or is contested enough that future readers will genuinely need the written rationale. Not every decision clears this bar.
Documentation theater: The practice of writing docs to signal process compliance rather than to communicate genuine reasoning, producing documents that are technically present but so vague, boilerplate heavy, or post hoc that they add no real clarity. Documentation theater is worse than no docs because it creates false confidence and wastes reviewers' time.
Do nothing baseline: An option in a design doc that asks "what happens if we make no change at all?" Explicitly including do nothing forces the author to articulate the real cost of inaction and prevents the implicit assumption that change is always better than the status quo.
Forces: The pressures, incentives, constraints, and goals that make the current situation feel like a problem, organizational, technical, economic, or user facing. Naming forces precisely helps reviewers understand why the problem is real and why obvious solutions may have already been ruled out.
FYI feedback: A reviewer's signal that they have read the doc and have no blocking concerns, they may offer observations or context the author might find useful, but their feedback does not need to be resolved before the decision proceeds. Labeling feedback FYI prevents reviewers from feeling obligated to manufacture objections.
Hard constraint: A requirement that is non negotiable, a regulatory boundary, a contractual obligation, a physical limit, as opposed to a preference or a soft target. Hard constraints should be named explicitly in the context section so that options which violate them are ruled out without wasting discussion.
Holding the room: The ability of a document or its author to maintain a skeptical senior audience's engagement and trust long enough to converge on a decision. A doc holds the room by being structurally clear, intellectually honest, and decision relevant, giving reviewers exactly what they need to evaluate the proposal without burying them in noise.
Immutability: The principle that an accepted ADR is not edited after the fact. When circumstances change, a new ADR supersedes the old one rather than overwriting it. Immutability preserves the honest record of what was known and decided at each point in time, which is the whole value of an ADR.
Independent arrival test: A heuristic for whether a criterion is genuinely neutral: could a thoughtful person arrive at this criterion independently, without knowing which option you plan to recommend? If the criterion seems tailor made to favor one option, it fails the test and should be examined for motivated reasoning.
Inverted pyramid: A document structure borrowed from journalism in which the most important information, the decision and its key rationale, appears first, and supporting detail appears later. Inverted pyramid structure serves busy readers who skim: they get the essential point even if they stop reading after the first paragraph.
Living document: A document intended to be updated continuously as understanding evolves. Design docs are sometimes living documents during the drafting phase; ADRs, by contrast, are explicitly not living documents once accepted, they are immutable records that get superseded, not updated.
Non goal / non scope: An explicit statement of what the proposal is not trying to achieve. Non goals are as important as goals because they bound the review conversation and prevent scope creep, signaling to reviewers that certain concerns, though valid, are out of scope for this decision.
One way door: A decision that is difficult or expensive to reverse once made, a database migration, a public API contract, a multi year vendor agreement. One way doors justify heavier documentation and broader review because the cost of a mistake is high and the window for correction is narrow.
Open question (as ask): A specific, answerable question that the author flags in the doc as needing input from reviewers, not a rhetorical gesture, but a genuine request for a piece of information or judgment the author does not yet have. Open questions give reviewers a concrete way to contribute rather than leaving them guessing what kind of feedback is useful.
Optional opinion: A reviewer's substantive but non blocking feedback, a preference, a suggestion, or an alternative the author might not have considered, that the author is free to accept or reject. Labeling feedback optional distinguishes it from blocking objections and keeps the review process from stalling on matters of taste.
Option: One candidate approach to the problem being documented, a potential solution with its own trade offs, costs, and conditions under which it would be the right choice. A design doc that presents only one option is not presenting options; it is presenting a conclusion dressed as analysis.
Practice weight (process weight): The level of documentation and review overhead a team applies to decisions, light for small, reversible, low reach decisions; heavy for large, irreversible, wide reach ones. Calibrating practice weight correctly is what separates a healthy doc culture from one that either documents nothing or buries engineers in process.
Preference: A reviewer's opinion about what would be better, absent a hard technical or organizational reason, as distinct from a requirement or a constraint. Preferences can be named and weighed but should not block a decision the way a hard constraint or a blocking objection would.
Proposed / accepted / superseded status: The three canonical lifecycle states of an ADR. "Proposed" means the record is under review. "Accepted" means the decision was made and is in force. "Superseded" means a later decision replaced this one, and the record should link to its successor. These statuses allow a corpus of ADRs to be read as a coherent, time ordered history.
Reach: The number of teams, systems, or people affected by a decision. A decision with high reach, one that changes a shared platform, a cross team interface, or a user facing behavior, is more doc worthy than one whose effects are contained to a single service owned by a single team.
Requirement: Something the solution must do or satisfy, as opposed to something that would be nice. Requirements should be distinguished from preferences in the context and criteria sections, because they are non negotiable whereas preferences represent a ranking among acceptable options.
Revisit trigger: A named condition, a date, an event, a metric threshold, or a team milestone, that should prompt the team to re examine a decision. Writing revisit triggers into the record at acceptance time is the honest acknowledgment that circumstances will change, and it is the primary mechanism for preventing a good decision from becoming a stale one.
Rubber stamping: The failure mode of a review process in which approvals are granted without genuine scrutiny, reviewers sign off to avoid conflict or because the process demands a signature, not because they actually evaluated the proposal. Rubber stamping is the organizational equivalent of documentation theater.
Scope: The explicit boundary of what a decision covers, which systems, which teams, which time horizon. Stating scope prevents reviewers from expanding the conversation indefinitely and helps future readers understand what the record is and is not authoritative about.
Sign off: A reviewer's formal approval of a document, their signal that they have read it, have no blocking objections, and agree the decision can proceed. Sign off is not the same as enthusiastic endorsement; it means the reviewer can live with the decision.
Single purpose record: An ADR or design doc that captures exactly one decision. Combining multiple decisions in a single document makes the record harder to supersede, harder to reference, and harder to audit because the unit of history is unclear. Single purpose records can be linked to related records without merging them.
Skimmability: A document's ability to communicate its essential structure and conclusions to a reader who reads only headings, bold text, and the first sentence of each section. Skimmable documents respect the reality that most readers will not read every word, and they are structured to deliver value even to readers who skim.
Solution smuggling: The practice of framing the problem statement in a way that pre loads the preferred solution, describing the problem as "we need a Kafka queue" instead of "events are lost between services." Solution smuggling forecloses legitimate alternatives before the options section has a chance to surface them.
Stale record: A written decision whose content no longer accurately reflects reality, the decision was reversed, the system was rebuilt, or the context changed, but the document has not been updated or superseded. Stale records are a form of technical debt that actively misleads future readers.
Status (of a record): The machine and human readable field on an ADR that indicates where in its lifecycle the record sits, proposed, accepted, deprecated, or superseded. Status is what turns a folder of documents into a navigable, trustworthy history.
Steelman: The strongest, most charitable version of an argument or objection, the version a sincere advocate would make, not a weakened version that is easy to dismiss. Steelmanning an objection inside the doc demonstrates that the author has genuinely grappled with the opposition, which is why dissenters are more likely to accept the outcome.
Strawman: An initial, deliberately incomplete draft of a proposal or option, put forward not as the final answer but as a concrete starting point that invites reaction. A strawman is useful for getting a conversation unstuck when the blank page problem is preventing the group from making progress.
Supersession: The act of replacing one ADR with a newer one that makes a different decision, rather than editing the original. The superseded record is marked with a link to its successor and preserved in place. Supersession is what makes immutability practical: history is preserved, but the current authoritative answer is always findable.
Template metastasis: The failure mode in which a document template grows so many required sections, sub bullets, and boilerplate that authors fill them in mechanically rather than thoughtfully, producing documents that are structurally complete but intellectually hollow. Template metastasis is a common cause of documentation theater.
TL;DR: "Too long; didn't read", a short summary placed at the top of a document for readers who need the conclusion before committing to the full text. A well written TL;DR is not a teaser; it is the full decision stated concisely, with the body of the doc providing supporting evidence for readers who want it.
Twelve month review: A scheduled audit of a set of ADRs or design docs conducted roughly a year after they were accepted, to check whether the decisions still stand, whether the consequences materialized as described, and whether any records have silently diverged from reality. The twelve month cadence is a heuristic, the right interval depends on the pace of change in the system.
Two way door: A decision that is easy to reverse if it turns out to be wrong, a feature flag, an internal refactor, a config change. Two way doors justify lighter documentation because the cost of a mistake is low and correction is cheap. Correctly identifying a decision as a two way door is itself a skill that prevents over documentation.
