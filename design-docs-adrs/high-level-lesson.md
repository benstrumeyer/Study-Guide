# Writing Design Docs & ADRs — Thinking on Paper Before You Build

A design doc is a thinking tool before it's a communication tool. This is a ten-level mini-course that takes you from "writing forces precision conversation lets you skip" to producing a master-grade decision dossier that converges a skeptical room and survives a twelve-month audit by a stranger. Each level builds on the vocabulary of the ones below it. One standard runs through all ten, and it never changes: **would this record survive a twelve-month review by a skeptic who wasn't in the room when it was written?**

## How to use this lesson

Read it top to bottom once, then use it as a reference during live back-and-forth — ask to go deeper on any level's concepts, ask for a worked example, or ask to be quizzed against the Handles. Every concept from the source ladder is here; depth is compressed evenly so the whole course fits one sitting, but nothing is dropped.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Know a design doc is a thinking tool; feel the difference between real writing and documentation theater |
| 2 | Beginner | Decide whether a decision even earns a doc, using irreversibility/reach/contention |
| 3 | Novice | Write context — pain, forces, current state — without smuggling the solution into the problem |
| 4 | Novice | Lay out ≥3 honestly-weighed options, including do-nothing, with steelmans and confidence labels |
| 5 | Intermediate | Assemble the canonical ADR: context, options, decision, honest consequences, status/date |
| 6 | Intermediate | Structure the doc so real humans — skimmers and deep readers alike — can actually review it |
| 7 | Advanced | Use the doc to close bikeshedding and earn buy-in from a divided, skeptical group |
| 8 | Advanced | Keep records honest as reality shifts: revisit triggers, honest supersession |
| 9 | Expert | Design the org-level practice: weight, ritual, durability, diagnosing broken cultures |
| 10 | Master | Synthesize all nine jobs at once in a single decision dossier, under real pressure |

---

## Level 1 — Thinking on Paper

**Capability:** You know a design doc is a thinking tool first, a communication tool second — you write to find flaws while they're still cheap.

**Cluster:** what a design doc is actually for; documentation theater; the cost-of-change curve; precision-forcing; writing-to-think vs. writing-to-perform.

**Teaching**

Picture laying every part of a flat-pack wardrobe on a table before you touch the glue: you notice the mismatched rails, the missing bracket, the drawer slide that blocks the shelf — all for free, because nothing is permanent yet. Writing a design doc is that table. Spoken conversation is optimized for speed and social cohesion, not precision — "we'll just put a queue in front of it" survives a hallway nod because everyone privately fills in their own mental model of "queue," and nobody's model gets checked. Prose doesn't let you off the hook. The sentence "we will add a queue between the ingestor and the processor" is not finished — it opens obligations: which technology, what schema, what happens when it fills, who owns the dead-letter messages. Each obligation is a question your plan must answer before it's actually a plan.

This matters because of the **cost-of-change curve**: a flaw caught while writing costs a sentence — you delete a paragraph. The same flaw caught during implementation costs days — code, interfaces, other people's work are already coupled to it. Caught in production, it can cost an incident, a migration, a rollout plan. The curve is steep, not linear, and the design doc is the cheapest possible place on it to find out you're wrong.

The opposite of real writing is **documentation theater**: a doc written *after* the decision is already locked, to perform process compliance rather than to think. It can look identical to a working doc from across the room — same headings, same "alternatives" section — but the alternatives were never real, the risks section is reassuring, the open questions are empty, because nothing about the doc was ever going to change the outcome. The tell that separates the two is not form, it's *when and why* it was written. A working-doc author is the document's first and most important reader, actively hunting for what doesn't fit. A theater-doc author is writing for an audience to impress, so gaps become embarrassments to hide rather than findings to surface — they write around hard questions instead of into them.

The practical reflex this level installs: when an idea matters, get it onto paper — real prose, not bullet fragments — before you get it into code, and treat every "wait, what about…" the prose forces as a finding, not a failure.

**Prove it:** Take one decision your team recently made by talking it out; write it up as a single page as if deciding it now, in present tense. At the bottom, list every "wait, what happens when…" the prose exposed that the hallway conversation skipped. An empty list almost always means the decision was trivial or you didn't examine it thoroughly enough — be honest about which.

---

## Level 2 — When a Doc Earns Its Cost

**Capability:** You can decide *whether* a decision deserves a doc at all, instead of documenting reflexively or skipping recklessly.

**Cluster:** doc-worthiness; irreversibility (one-way vs. two-way door); reach/blast radius; contention; the document-nothing and document-everything failure modes; practice weight.

**Teaching**

A doc has a real, multiplied cost: your hours to write plus everyone's hours to read. Six engineers spending twenty minutes each on a doc you spent three hours writing is four-plus hours of collective attention — a real expenditure charged against real work. That cost is only worth paying when the decision's own cost of being wrong, or re-litigated, is higher. Three signals — any one, fired strongly enough, is sufficient — say a doc is owed:

**Irreversibility** — is this a **one-way door**? Public API contracts, production schema migrations, vendor lock-in, wire protocols shared across teams: hard or expensive to reverse. The check: "if we wanted to reverse this in six months, how hard would that be?" If it touches production data, breaks external interfaces, or needs multi-team coordination, it's one-way enough to write down — even if it feels obviously right *today*, because obvious-in-the-room is not obvious-in-twelve-months. A **two-way door** — a feature flag, an internal refactor — is cheap to reverse and generally doesn't need a doc.

**Reach (blast radius)** — not headcount, but the full spread of people, teams, and systems that would feel it if the decision turns out wrong, including future hires not yet in the picture. A decision four teams will integrate against has high reach even with two people in the room deciding it.

**Contention** — either live disagreement (reasonable people picking different answers now) or an anticipated future auditor (a new hire, a post-mortem, a compliance review) who will reasonably ask "why did we do it this way?" If you can picture that specific future question and the answer isn't in the code, that's a contention signal.

Absent all three — reversible, local, uncontested — writing a doc is overkill and is its own flavor of theater. Two failure modes bracket the dial: **document-nothing** (a team runs on tribal memory; every quarter re-litigates the same argument; new hires inherit unexplained decisions) and **document-everything** (a doc and three approvals to rename a variable; the process becomes the work; people route around it because it's faster not to). Neither extreme is a policy worth having — "always write" or "never write" is a substitute for judgment, and judgment, applied per-decision, is the actual skill.

One asymmetry matters when in doubt: skipping a doc for a genuine one-way door is reckless (the cost compounds for years); writing a short, unnecessary doc for a trivial decision is merely wasteful (a couple of wasted hours). When uncertain, lean toward writing something — but "something" can mean a two-paragraph note, not a twenty-page dossier. Don't conflate "should this be documented at all" with "does this need the full design-doc treatment."

**Prove it:** Sort 8–10 real recent decisions (mix of big and small) into doc-worthy vs. not, naming the one deciding signal — irreversibility, reach, or contention — for each doc-worthy call, specific enough that a teammate would sort them the same way.

---

## Level 3 — Context Before Solution

**Capability:** You can write the half of a doc everyone skips — context — so a reader who wasn't in the room can independently arrive at a reasonable answer.

**Cluster:** context (pain-and-who, forces, current state); solution-smuggling; hard constraint vs. requirement vs. preference; non-goals; the independent-arrival test.

**Teaching**

Once you've lived with a problem long enough to be designing its solution, you've absorbed context you no longer consciously carry — this is the "curse of knowledge." "The current approach doesn't scale" compresses weeks of observation into seven words that feel full to you and empty to a reader who joined three months ago, or will join three months from now. Good context is the establishing shot a film editor gives you before scene three — it slows down at the front so the reader gets their footing before the stakes matter.

Context has three parts. **The problem as pain-and-who**: what's wrong, and who is hurt by it — not "we don't have a cache" but "dashboard reads time out under peak load, and roughly a third of checkout attempts fail Friday evenings." **Forces**: everything pressing on the decision from outside — hard requirements, deadlines, existing systems, team reality. **Current state**: what's handling this today, what works, where exactly it breaks — even if the honest answer is "nothing handles this, that's the gap."

The cardinal sin is **solution-smuggling**: framing the problem as an absent solution — "the problem is we don't have a message queue" — which quietly forecloses every alternative before the options section exists. The fix: delete the technology from the sentence; whatever pain remains is the real problem. "Reads time out under peak load" leaves caching, pooling, a denormalized read model, and a queue all still on the table.

Forces divide into three flavors, and conflating them narrows your option space unnecessarily. A **hard constraint** is genuinely non-negotiable (a regulation, a locked API contract) — and for each one you call a constraint, ask "what happens if a solution violates this — is there really no path through?" If there's a path, even a costly one, it's a **preference**, not a constraint, and preferences should be labeled honestly so reviewers keep room to propose things you hadn't considered. A **requirement** is a verifiable success condition derived from the pain itself.

**Non-goals** — explicit statements of what this decision is *not* trying to solve — prevent review-conversation scope creep and tell the twelve-month reader where the decision's reach ended, rather than leaving them to guess.

The quality check is the **independent-arrival test**: hand your context section (and nothing past it) to someone who wasn't in the room, and ask what they'd do. If they can form a genuine opinion — even a rough one — the context is doing its job. If they can only arrive at your answer, or say they have no idea, you've either solution-smuggled or left something out.

**Prove it:** Write the context section only — pain-and-who, forces/constraints, current state — for a real decision, and stop before proposing anything. Hand it to someone; if they can't form an opinion, or can only arrive at your answer, find what you smuggled or omitted and fix it.

---

## Level 4 — Options, Honestly Weighed

**Capability:** You lay out real alternatives — including the one you don't like and doing nothing — and argue each one fairly enough that a reviewer can dispute a specific claim, not just your conclusion.

**Cluster:** ≥3 genuine options; the do-nothing baseline; buys/costs/when-it-wins; anchoring; steelman vs. strawman; confidence labels (fact/estimate/guess); the rigged-comparison tell; false trichotomy.

**Teaching**

A one-option doc is a memo announcing a decision dressed as analysis. A rigged options section — a favorite flanked by two sacrificial alternatives, each in a sentence while the favorite gets three paragraphs — is instantly recognizable to experienced reviewers, and once caught once, they distrust every doc you write afterward. The floor is **three genuine options**, meaningfully different along a real axis (cost, reversibility, scope, risk) — not three flavors of the same idea (a **false trichotomy**).

The **do-nothing baseline** is mandatory, and argued honestly, not as a straw man. It's the honesty test for your whole problem statement: if you can't articulate what continuing costs, your Level-3 context wasn't sharp enough. Do-nothing sometimes wins — low-stakes problem, bad timing, stretched team — and a doc that pretends otherwise is schedule pressure wearing a document's clothes.

For every option, write three separate things: **what it buys** (concrete, specific — not "it's simpler," but simpler in what way, measured how); **what it costs** (every option has costs; an option with none was sold, not analyzed); and **when it wins** — the real-world condition under which a reasonable, informed person would prefer it. This last one is the honesty test: if you can't answer it, either you don't understand the option well enough to reject it, or you've strawmanned it.

**Anchoring** is the cognitive pull of whatever's presented first — listing your favorite first, or giving it three paragraphs to everyone else's one, biases the reader before they've seen the alternatives. A good default fix: list do-nothing first, since every other option then answers "what does this buy beyond doing nothing," which is the right frame anyway.

**Steelmanning** each rejected option — one or two honest sentences stating its strongest possible case, in the terms most favorable to it — is what separates a real comparison from advocacy. It's the opposite of a **strawman** (describing an option at its weakest so it's easy to dismiss). If a reviewer sees you've genuinely grappled with the strongest version of the option they favor, they either accept your conclusion with clear eyes, or they raise a specific, concrete objection instead of a vague "this feels rigged" — both outcomes are good.

Finally, tag your load-bearing claims — the ones that, if wrong, would flip the recommendation — as **fact** (established, verified), **estimate** (a reasoned projection a reasonable person might size differently but not wildly so), or **guess** (genuinely thin evidence). This false uniformity of voice ("Option B will take six weeks" reads the same whether it's a careful estimate or a shower thought) is what makes bad decisions get made with great confidence. Tagging forces you to confront your own uncertainty before a reader has to.

**Prove it:** Write an options section for one decision: three real alternatives including do-nothing, each with buys/costs/when-it-wins and a one-sentence steelman, every load-bearing claim tagged fact/estimate/guess. A reader who disagrees with your pick should be able to point at a specific cell or claim they'd dispute — not just say "I don't buy it."

---

## Level 5 — The Decision Record (Problem / Options / Decision / Consequences)

**Capability:** You can write a complete, self-contained ADR — context, options, decision, consequences — with status and date, that a colleague reads cold a year later and understands fully.

**Cluster:** the four-part ADR spine; consequences as the credibility test; status lifecycle (proposed/accepted/superseded/deprecated); immutability via supersession; single-purpose records.

**Teaching**

Think of an ADR as a receipt, not a pitch deck: what was bought, what it cost, when, and the return policy — small, dated, itemized, kept. The **four-part spine**: **Context** (Level 3 — the world as it was, past-tense or present-at-the-time, so the record stays evaluable even after circumstances move on); **Options** (Level 4 — at minimum three, steelmanned, confidence-labeled); **Decision** — the shortest section, two sentences plus a date: which option, and the one decisive factor that tipped it (if this section needs paragraphs to defend itself, the defense belongs in Options, or the process was incomplete); **Consequences**.

**Consequences is where a record earns or loses its credibility.** Most writers restate benefits in slightly different words — that's a sales pitch, not a record. Real consequences name three things honestly: the **trade-offs accepted** (what you gave up by not choosing another option), the **new problems created** (decisions don't solve problems, they trade one set for a hopefully-smaller set — naming this is the single highest-trust move a doc author has), and **ongoing obligations** (work that doesn't end on decision day). A consequences section with only upsides tells every experienced reader the author was protecting the decision, not documenting it — and once caught, readers stop trusting the whole record.

**Status** is not cosmetic. **Proposed** = under review, still live for input. **Accepted** = decided, dated, in force — the date is part of the citation. **Superseded** = a newer record replaced it; the old one gets a header note pointing forward, but its text never changes. **Deprecated** = no longer applicable, no direct replacement, still kept for history.

**Immutability via supersession** is the discipline: once accepted, a record is never edited in place. If the world changes, you write a *new* record that supersedes the old one. The temptation to "just update it" is strong and wrong — anyone who cited the original is now silently citing something different, the people who accepted the decision under disagree-and-commit are owed visibility into what changed, and once one record is known to have been quietly altered, every record becomes suspect. Supersession, not editing, is what keeps a body of records trustworthy as citations.

**Single-purpose**: one decision per record. A record deciding ten things can't be superseded cleanly (reversing one part means the whole document's status is ambiguous), can't be reviewed in one sitting, and gets cited but never actually read ("see the big Q3 doc" tells you nothing). Splitting is cheap; a record that can never be cleanly superseded is expensive forever.

**Prove it:** Write a complete one-page ADR for a real decision using the four-part spine, with status and date. The consequences section must include at least two honest downsides or newly-created problems. Someone reading it cold a year from now should know what was chosen, why, what was given up, and where it sits in the timeline.

---

## Level 6 — Writing So Reviewers Can Actually Review

**Cluster:** the inverted pyramid; TL;DR; numbers over adjectives; scope/non-scope; open questions as asks (not musings); the reviewer-ask (blocking/optional/FYI); skimmability mechanics.

**Capability:** You shape the document around the actual humans who must read it, so a busy reviewer gets the gist in two minutes and a careful one can go all the way down.

**Teaching**

A correct decision in an unreadable doc is a decision nobody checks. Borrow journalism's **inverted pyramid**: decision and one-paragraph rationale at the very top, supporting detail layered downward — options analysis, then consequences, then implementation notes, then open questions, then appendices. The skimmer who quits after one paragraph still leaves knowing the ask; the deep reader gets it confirmed and expanded below. This inverts the natural narrative order (background → problem → options → conclusion), which is how you thought it through, but a terrible order for a reader forming an opinion before they hit page four already primed to disagree.

Put the decision and its rationale in a visually distinct block — a **TL;DR** with three to five bullets: what we decided, why, what changes, what doesn't, who acts. A good TL;DR is the full decision stated concisely, not a teaser.

**Numbers over adjectives** is the single most consistently violated and most damaging rule. "Slow" means different things to different readers and invites arguments that go nowhere ("I don't think it's that slow" / "well I do"). "p99 latency is 400ms against a 100ms budget" is a claim reviewers can actually check and argue productively about. If you don't have a measurement, say so with a confidence label ("roughly X, estimate based on Y") — that's honesty, not weakness.

State **scope and non-scope** explicitly: what this decision covers, and — just as important — at least three things it deliberately does *not* decide, with a pointer to where those live if known. This preempts the review thread expanding into an open-ended architecture session and gives the twelve-month reader an unambiguous answer to "did this cover X?"

**Open questions** should be **asks**, not musings. A musing ("will this scale?") invites nothing. A real open question names a specific decision, an owner, and the consequence of not resolving it before acceptance — "we need a decision from the platform team on dead-letter queue depth cap, needed before we finalize section 4's retry policy." If you can't attach an owner and a consequence, it's not an open question — move it to a risks or notes section.

The **reviewer-ask** is the most underused move in design docs: tell each audience explicitly what you need — **blocking objection** (a substantive concern that must resolve before proceeding), **optional opinion** (welcome, non-blocking), or **FYI** (no response needed). Without this, reviewers default to nitpicking the easy stuff (naming, formatting) while staying silent on the high-stakes judgment calls they're uncertain about — which is exactly backwards from what you need.

Mechanically: headers mark seams for navigation; summary tables compress parallel comparisons; bold sparingly (the decision, the load-bearing number) so it actually stands out; short paragraphs (three sentences, not six) lower the reader's activation energy to start.

**Prove it:** Restructure a doc you've written (or a deliberately bad wall-of-text one): decision-and-rationale at the top, scope and non-scope stated, at least three adjectives replaced with numbers, open questions reframed as asks, and a reviewer-ask line per audience. Test with a stopwatch: a senior reader should get the gist in under two minutes and know exactly what you want from them.

---

## Level 7 — Closing Bikeshedding and Earning Buy-In

**Capability:** You use the document itself to converge a divided group — not by out-voting dissenters, but by earning a decision the losers can genuinely live with.

**Cluster:** bikeshedding/Parkinson's law of triviality; decision criteria before options; two-way vs. one-way door ceremony; async-first review and the late-dissent tax; steelmanning the opposition in-doc; disagree vs. wrong; disagree-and-commit; the named skeptic.

**Teaching**

**Bikeshedding** (Parkinson's law of triviality): a committee waves the nuclear reactor through in eleven minutes and spends ninety minutes on the bike shed's paint color, because everyone can form an intuitive opinion about paint and few can about reactors. Design reviews do the same — the irreversible database migration gets a rubber-stamp "looks fine," the config flag's name generates a forty-message thread.

The root cause is the absence of explicit **decision criteria** — without them, the implicit criterion becomes "comfort with arguing," and easy-to-argue-about things displace hard-to-evaluate ones. The written antidote is sequence: **state criteria before options.** Once criteria exist and are provisionally agreed, "I just prefer X" has nowhere to land — an objector must show the option fails a stated criterion, argue a criterion is wrong or mis-weighted, or introduce a missed criterion. All three are productive; bare taste is not.

Calibrate ceremony to reversibility. A **two-way door** (a flag name, a timeout value) gets a short record and a fast async sign-off — elaborate deliberation here wastes everyone's time and often produces worse outcomes through over-analysis. A **one-way door** (a datastore migration, a public API retirement) earns full criteria-before-options deliberation, multiple reviewers, and a durable record. State the classification near the top of the doc, explicitly — this gives reviewers permission to calibrate their own scrutiny.

**Async-first written review** beats a synchronous meeting for contested decisions because it avoids the **late-dissent tax**: an objection raised during draft review costs hours to address; the same objection surfacing six months later, after three teams built on the decision, can cost weeks to unwind. A clear deadline plus a clear reviewer-ask (Level 6) prompts objections onto a schedule where they're still cheap to fix.

The single most disarming move: **steelman the strongest objection to your own recommendation, inside the doc, and answer it.** Not a dismissive one-liner ("some might worry about scale, but we don't expect to hit limits" — that's a strawman) but the real concern, named specifically, with the conditions under which it would be decisive and why those conditions don't apply (or what the monitoring/revisit plan is if they might). This preempts "you didn't consider X" from derailing the review — the conversation shifts from "you missed something" to "your answer to X isn't satisfying because…", which is far more tractable.

Distinguish **"I disagree"** (a legitimate differing weighing of a genuine tradeoff — an input to weigh, not a veto) from **"this is wrong"** (a factual error, missed constraint, or unresolved risk — a blocking objection that must be resolved before closing). Conflating these breaks review culture: treating every preference as a blocker stalls everything; treating every factual objection as a mere preference ships broken decisions.

Earning a **named skeptic** — the senior engineer who keeps raising real concerns — is different from out-voting them. A false consensus (larger coalition, dissenter simply outnumbered, objection never addressed) looks like agreement and isn't; it's social pressure with better branding. The real move: engage their concern on the merits in writing, and if you still disagree, explain why given the stated criteria, with a revisit trigger if their model might be right. **Disagree-and-commit** is the legitimate close for this: the dissenter's concern was genuinely engaged (not merely acknowledged), it wasn't found decisive, and they agree to support execution while their objection stays on the record — they're not asked to pretend they agreed, only to stop relitigating.

**Prove it:** Take a genuinely contested decision and write the doc that closes it: criteria stated before options, the strongest opposing view steelmanned and answered in-doc, a clear two-way/one-way door classification with matching ceremony, and an explicit log of who objected and how each objection was resolved. The named skeptic, reading it, should say "I still wouldn't have chosen this, but I understand why we did, and I can live with it."

---

## Level 8 — Honest Records as Reality Shifts

**Capability:** You keep the record true as the world moves — naming your own expiration conditions and superseding honestly rather than quietly rewriting history.

**Cluster:** revisit triggers (observable/causal/finite); honest supersession; doc-reality divergence; stale records; record audits (still valid / needs superseding / safe to deprecate); sustainable (light) maintenance.

**Teaching**

A design doc is a photograph, not a live feed: it captured the light accurately for one moment, and nobody blames an old photo for the skyline changing. Two symmetric failure modes both destroy trust. **Failure A**: leave the stale doc untouched and unretired — new engineers treat it as ground truth, get confused when reality doesn't match, and start distrusting all docs. **Failure B**: quietly edit the old doc to match new reality, erasing the evidence it was ever different — future readers can no longer see what was actually understood at the time, and the record now lies by omission.

The forward-looking half is **revisit triggers**: name, at writing time, the specific conditions that should reopen the decision. A good trigger is **observable** (two engineers can independently agree it fired — "if sustained write volume exceeds X for 30 days," not "if things feel slow"), **causal** (it actually breaks the reasoning the decision rests on, not just tangentially related), and **finite** (two or three triggers, not twelve — nobody maintains a doc with twelve). Writing triggers also makes your assumptions legible even if none ever fire — "if write volume grows" reveals you assumed a read-heavy workload, which is worth knowing regardless.

The backward-looking half is **honest supersession**: when a trigger fires, write a *new* record — referencing the old one by ID, stating specifically **what changed in the world** (dated, concrete: "write volume crossed the threshold in July; the engineer who knew Postgres left in August" — not "requirements evolved," which is vague enough to have been written before anything happened), explaining **why the prior reasoning no longer holds**, and recording the new decision. The old record's status field updates to "Superseded by ADR-N" — nothing else about it changes. Preserving the wrong-then-corrected history isn't an embarrassment; it's evidence the team was paying attention, and it's an asset for onboarding and for avoiding the same mistake under a different label next time.

**Doc-reality divergence** is the silent-accumulation failure: one stale record goes unnoticed, then another, until a new hire acts on a wrong one, something breaks, and the discovery poisons trust in the entire archive at once — one contaminated record can contaminate all of them. This is the document-nothing failure mode of Level 2, arrived at by a longer, more expensive road (you did the writing work, then skipped the cheap maintenance).

The antidote is a lightweight periodic **audit**: classify every record as **still valid** (no triggers fired, no action needed beyond confirming), **needs superseding** (a trigger fired or reasoning has clearly moved — assign an owner this cycle), or **safe to deprecate** (the system/context it governed no longer exists — archive, don't delete). This should take under an hour for twenty or thirty records; elaborate monthly review cycles get built with enthusiasm and abandoned within two sprints. The goal is not a perfectly current archive — no living system has one — it's an archive **"honest enough to be worth reading."**

**Prove it:** Take an existing record and add a revisit-triggers section with at least two specific, observable conditions. Then, for a decision your team actually changed, write the superseding record — referencing the original, stating concretely what changed in the world, and explaining why the old reasoning no longer holds — without rewriting the original to hide that it was once right.

---

## Level 9 — Designing the Practice for a Team

**Capability:** You install and run a documentation practice for a whole team, not just write good docs yourself — one that survives the departure of its most diligent author.

**Cluster:** practice weight at org scale (size/turnover, risk/reversibility, audit obligations); durability (in-repo vs. wiki, numbering/indexing, sign-off tiers); the async-first review ritual; teaching the Level-1 reflex and Level-2 gate; diagnosing broken doc cultures; lightweight tooling; bus factor.

**Teaching**

A documentation practice is plumbing — invisible when it works, catastrophic when it fails silently (a pipe corrodes, or the one person who knew where the shutoff valve was leaves). Making a whole team write good docs reliably, consistently, even when nobody's watching, is a systems-design problem distinct from writing one good doc yourself.

Set the **practice weight dial** deliberately from three honest variables: **size and turnover** (a small stable team shares context verbally efficiently; a large or fast-churning one loses context fast — the half-life of verbal context is short, so bigger/churnier pushes the dial toward more formal); **risk and reversibility** (what's the blast radius of a wrong decision — a rollback in an hour, or a regulatory consequence for years?); and **audit/accountability obligations** (regulators, contractual change-management requirements, internal compliance — these aren't optional inputs, they partly set the dial for you). Then *defend the setting in writing*: "we require an ADR for decisions hard to reverse, crossing team boundaries, or changing a security/data boundary" is a real, defensible policy; "write docs when you feel like it" is an aspiration, not a practice.

**Durability** means designing for the median engineer with zero institutional memory of why the practice exists, because the single most common failure is **bus-factor collapse** — one person owns the whole practice and it evaporates when they leave. Store ADRs **in-repo**, next to the code, versioned with it — a new engineer cloning the repo gets the decision history for free, with none of a wiki's drift, expired logins, or orphaned pages. Reserve wikis for cross-cutting overviews that genuinely span repositories. Use simple sequential numbering (ADR-001, ADR-002) and maintain a flat index (number, title, status, date) as a mechanical step of creating each record, not an afterthought. Define **sign-off tiers** explicitly — not every doc needs every senior person's blessing; a minor internal schema tweak needs one knowledgeable reviewer, a cross-team auth boundary change needs both leads — and be clear that sign-off means "I read this, the problem's correctly framed, the options are fair, I have no blocking objection," not "I love it."

The **review ritual** is the hardest part. **Async-first written review is the default, not an option**: a doc goes out with a defined window (three to five business days is typical); reviewers leave written, inline comments; the author responds in writing. This gives quiet engineers equal standing with loud ones and creates a searchable record. Only if unresolved blocking objections remain after the window do you schedule a short, time-boxed meeting whose sole purpose is that specific disagreement — never a general "let's hop on a call to discuss the doc" with nobody having pre-read, which just rebuilds the hallway conversation with worse acoustics and zero written trace.

For the practice to survive turnover, two reflexes must be widespread, not senior-only: the **writing reflex** (Level 1 — write to think when a decision is consequential) and the **gate** (Level 2 — ask whether it's even doc-worthy before writing). Teach both explicitly during onboarding, not just via a link in a stack of docs.

**Diagnosing broken doc cultures** — treat the symptom, don't add generic process:
- *Nobody reads them* → a visibility/timing problem; link every non-trivial PR to its ADR, put the index in the README — fix surface area, not volume.
- *Everybody rubber-stamps* → a review-ask problem; sharpen the per-reviewer ask (Level 6), shrink the true-blocking-reviewer list — don't add more reviewers, that makes it worse.
- *The template has metastasized* into a twelve-section form → process-weight creep from accumulated one-off additions; cut back to the median-decision minimum, move exceptional sections into a separate specialized template.

**Lightweight tooling** is genuinely sufficient: a templates directory under version control, a flat human-maintained index file, and PR-based review (the PR *is* the review object, its merge *is* the sign-off). Acquiring a dedicated documentation platform before the practice itself is functional is a displacement behavior.

**Prove it:** Write a one-to-two-page "how we do design docs and ADRs here" guide for a specific team: the weight setting with its justification, where records live and how they're numbered, the review ritual (async-first, meeting only for real disagreement) with sign-off rules, and a when-to-write/when-not-to section. A new hire should be able to read it and participate correctly in their first week, and you should be able to name which broken-culture symptom this design specifically prevents.

---

## Level 10 — The Doc That Holds the Room and the Year

**Capability:** Synthesis — a single document, or dossier, that does every job from Levels 1–8 simultaneously, under the conditions where each is hardest, and holds up when walked aloud to a skeptical room.

**Cluster:** the synthesis problem (jobs pulling against each other); the decision dossier (master ADR + dissent-resolution record + placement in the record set + spoken defense); managing a body of records (navigability vs. the graveyard); holding the room in person; the deepest judgment — knowing when *not* to write; the twelve-month standard.

**Teaching**

Think of a stone arch: every stone under compression, pushing its neighbors — remove the keystone and the whole thing collapses, not because it's the heaviest stone but because it's the one holding every other force in equilibrium at once. A master-grade doc is the keystone. Each earlier level trained one discrete skill, learnable in isolation with unlimited revision time. The mastery here isn't a new eleventh skill — it's holding all nine simultaneously, because **they actively pull against each other**: making a doc readable for an executive (Level 6) tempts you to smooth over the painful specificity that makes consequences honest (Level 5); converging a divided room (Level 7) tempts you to shade the options so your favorite looks better, which breaks honest weighing (Level 4); keeping a record immutable (Level 8) means you can't fix embarrassing parts later, so you'd better get them right the first time, under pressure, in a contested room.

At this level the output is a **decision dossier**, not a single document: the core **master ADR** (context, criteria-before-options, ≥3 steelmanned options, decision with status/date, honest consequences, named revisit triggers); a **dissent-resolution record** — not a sanitized summary, but a table naming each blocking objector, their objection in its steelmanned strongest form, what accommodation was offered, and the resolution (disagree-and-commit / changed the decision / unresolved); a **placement record** showing where this decision sits among related ones (what it depends on, what it constrains); and a **spoken defense outline** — a one-page skeleton you could walk a skeptical principal through in about fifteen minutes, from memory, no slides.

Managing a **body of records** is architecture, not a pile: a single dossier is a stone, a coherent set is a cathedral, and the failure mode is the **graveyard** — individually-fine records that have lost their relationship to each other, some superseded-in-practice-but-not-in-status, a new reader forced to reconstruct logic across thirty files. The antidote is **navigability**: a lightweight maintained index in decision order, superseded records clearly marked and linked forward, explicit "depends on / constrains" relationships written into each record. Budget the five minutes of index maintenance every time — it's the difference between load-bearing architecture and vines.

**Holding the room in person** is qualitatively different from async approval, because a skeptical principal sitting across from you can challenge the framing, the criteria, or claim a fatal flaw live. Three things must work together: the doc must be unimpeachable on the facts (one inflated claim or softened consequence and a sharp skeptic dismisses the whole thing); you must be able to walk it out loud from memory, in sequence, in about fifteen minutes — if you need the slides to hold the narrative, the logic wasn't load-bearing enough; and you must distinguish, live, a legitimate blocking objection (introduces real new information or a missed constraint — engage it fully, sometimes it changes the decision, that's the process working) from a preference dressed as an objection (held for ego, history, or aesthetics, and failing the criteria the room already agreed to) — naming that distinction clearly, without embarrassing the objector, often does more work than any counter-argument. Appeal to the criteria, not to your own authority or tenure — "the VP approved this" is not a response to a substantive objection.

The rarest and deepest judgment is **knowing when not to write at all**. Apply Level 2's test explicitly: a two-way door, small blast radius, no genuine contention — writing a full ADR here is documentation theater, consuming attention and adding noise without signal. The senior move is naming this choice out loud ("this doesn't warrant a formal record, here's the lightweight note instead, here's the threshold that would flip my judgment") — visible judgment reads as maturity; invisible omission reads as laziness. A master dossier includes a **deliberate omission paragraph**: one decision from the same effort you chose not to formally document, the criteria (irreversibility/reach/contention) that made it undocumented-worthy, the lightweight record left instead, and the threshold that would change the call.

Every level has pointed at one constant: the **twelve-month standard**. A skeptic with no memory of the room, no investment in the outcome, reading a year later when some estimates turned out wrong and the rejected option looks better in hindsight, asks only: was this a reasonable decision, given what was known? It survives if context was honest, options were genuinely weighed, consequences were acknowledged including the painful ones, dissent was recorded rather than erased, and revisit triggers were specific rather than vague. It fails if any of those were faked. That standard doesn't get bigger at Level 10 — what changes is that you're holding it simultaneously with eight other jobs, under real pressure, without letting any one of them erode the honesty that makes the record worth reading at all.

**Prove it:** Produce a complete decision dossier for a genuinely hard, contested, consequential decision: a master-grade ADR (criteria-before-options, three honestly-weighed alternatives, painful consequences, status/date, revisit triggers), a dissent-resolution record, its place in a coherent set of related records, and a one-page spoken defense. Add a final paragraph naming one decision from the same effort you deliberately chose *not* to document, and why that was the right call.

---

## Glossary

- **ADR (Architecture Decision Record)**: A short, single-purpose document recording one significant decision — context, options, decision, consequences. Small, immutable once accepted, superseded rather than edited.
- **Anchoring**: The first option/framing presented pulls all subsequent discussion toward it — a rigged-comparison risk when the favorite is listed first or in more detail.
- **Async-first review**: Written feedback as the primary review channel, before any synchronous meeting; scales to distributed teams, creates a searchable record, and produces better input because reviewers think before responding.
- **Audit (of records)**: A periodic check — often 6–12 months out — of whether a record still reflects reality; classifies each as still valid, needs superseding, or safe to deprecate.
- **Bikeshedding (Parkinson's law of triviality)**: Groups spend disproportionate time on low-stakes, easy-to-argue details while glossing over high-stakes ones that are harder to evaluate.
- **Blast radius**: The scope of harm if a decision is wrong — how many systems, teams, or people are affected. Larger blast radius justifies more documentation/review.
- **Blocking objection**: A substantive concern that must be resolved before a decision proceeds — distinct from a preference or optional opinion.
- **Bus factor**: The number of people who'd need to leave before a team loses critical knowledge. A written record raises it by making context available to anyone.
- **Buy-in**: Stakeholders understanding a decision well enough to support (or not obstruct) it — doesn't require agreement, requires that dissent was heard and fairly considered.
- **Confidence label (fact/estimate/guess)**: A tag on a claim signaling how certain the author is, so reviewers can focus scrutiny where it matters.
- **Consequences**: The ADR section stating what a decision produces — benefits, costs, risks, follow-on work — honestly, not just the upsides.
- **Contention**: The degree reasonable people disagree about a decision, or the degree a future auditor would ask "why." A strong signal a doc is owed.
- **Context**: The background a reader needs before evaluating a decision — pain, forces, constraints, current state — written before any solution appears.
- **Cost-of-change curve**: The steep rise in the cost of fixing a flaw the later it's caught — cheap on paper, expensive in production.
- **Current state**: How things work today, before the proposed change — grounds the proposal in reality rather than a reverse-engineered baseline.
- **Decision criteria**: The values/tradeoffs a good option must satisfy, written down *before* options are evaluated, so evaluation is principled rather than post-hoc.
- **Decision dossier**: A richer bundle — context, options, criteria, decision, consequences, dissent record, placement, spoken defense — appropriate for high-stakes decisions.
- **Deprecation**: Formal notice that a decision/record is no longer recommended, though not directly replaced; kept, not deleted.
- **Design doc**: A written artifact recording a problem, options, and chosen approach — ranges from a one-page ADR to a multi-section dossier.
- **Disagree-and-commit**: A dissenter, having been genuinely heard and engaged, agrees to support execution fully while their objection stays on record.
- **Doc-reality divergence**: The record no longer matches what was actually built or decided — the primary way documentation erodes trust.
- **Doc-worthiness**: Whether a decision justifies the cost of a formal record — driven by irreversibility, reach, or contention.
- **Documentation theater**: Writing to signal process compliance rather than to think — worse than no docs, because it creates false confidence.
- **Do-nothing baseline**: The option of making no change — mandatory in an honest options section; forces the real cost of inaction into view.
- **Forces**: The pressures, constraints, and goals acting on a decision from outside — named in context so reviewers understand why obvious solutions may already be ruled out.
- **FYI feedback**: A reviewer signal that no blocking action is needed — prevents manufactured objections.
- **Hard constraint**: A non-negotiable requirement (regulatory, contractual, physical) — as opposed to a preference.
- **Holding the room**: Maintaining a skeptical senior audience's trust and engagement long enough to converge on a decision, in person, under pressure.
- **Immutability**: An accepted ADR is not edited after the fact; changes come via a new, superseding record.
- **Independent-arrival test**: Could a thoughtful person read only your context section and arrive at a reasonable option on their own? If not, context is incomplete or rigged.
- **Inverted pyramid**: Most important information (the decision) first, supporting detail layered downward — serves skimmers and deep readers with the same document.
- **Living document**: A doc meant to be continuously updated — appropriate during drafting, explicitly *not* how accepted ADRs work (those get superseded, not edited).
- **Non-goal / non-scope**: An explicit statement of what a decision is *not* trying to address — bounds review and signals deliberate deferral.
- **One-way door**: A decision difficult or expensive to reverse — justifies heavier documentation and review.
- **Open question (as ask)**: A specific, answerable question with a named owner and a stated consequence for not resolving it — distinct from a vague musing.
- **Optional opinion**: Substantive but non-blocking reviewer feedback the author may accept or reject.
- **Option**: A genuinely different candidate approach — steelmanned, not staged to lose.
- **Practice weight (process weight)**: The overhead a documentation practice imposes — calibrated to team size, risk, and turnover.
- **Preference**: Something the team cares about but could trade away — as distinct from a requirement or hard constraint.
- **Proposed/accepted/superseded status**: The three canonical ADR lifecycle states, letting a corpus read as a coherent, time-ordered history.
- **Reach**: The number of teams/systems/people affected by a decision — measured as blast radius, not headcount.
- **Requirement**: Something a solution must satisfy, verifiable, distinct from a preference.
- **Revisit trigger**: A named, observable, causal condition that should prompt reopening a decision — the primary defense against a decision quietly going stale.
- **Rubber-stamping**: Approving without genuine scrutiny — the organizational sibling of documentation theater.
- **Scope**: The explicit boundary of what a decision covers, preventing indefinite conversation expansion.
- **Sign-off**: Formal approval signaling "I read this and have no blocking objection" — not enthusiastic endorsement.
- **Single-purpose record**: An ADR capturing exactly one decision — supersedes cleanly, reviews in one sitting, cites precisely.
- **Skimmability**: A document's ability to convey its structure and conclusions to a reader who reads only headers, bold text, and opening sentences.
- **Solution-smuggling**: Framing the problem statement as an absent solution, which forecloses alternatives before they're considered.
- **Stale record**: A record that no longer matches reality but hasn't been superseded or deprecated — actively misleading.
- **Status (of a record)**: The lifecycle field that turns a folder of docs into a navigable, trustworthy history.
- **Steelman**: The strongest, most charitable version of an argument or option — the opposite of a strawman.
- **Strawman**: A deliberately weak version of an argument, set up to be dismissed easily — destroys trust once caught.
- **Supersession**: Replacing an ADR with a new one that references it, rather than editing it — preserves the true history of reasoning.
- **Template metastasis**: A template growing so many sections that authors fill them mechanically rather than thoughtfully.
- **TL;DR**: A short, complete-in-itself summary at the top of a document for readers who won't read further.
- **Twelve-month review**: The standard test — would a skeptic, reading a record a year later with no memory of the room, judge it as a reasonable decision honestly made?
- **Two-way door**: A decision cheap to reverse — justifies lighter documentation and faster process.
