# Writing Design Docs & ADRs — Thinking on Paper Before You Build — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and listed roughly alphabetically.

---

- **ADR (Architecture Decision Record)**: A short, single-purpose document that records one significant architectural or technical decision — the context that made it necessary, the options considered, the choice made, and the consequences expected. ADRs are meant to be small, immutable after acceptance, and superseded rather than edited when the decision changes.

- **Anchoring**: A cognitive bias in which the first number, option, or framing presented to a group pulls all subsequent discussion toward it. In design docs, anchoring happens when the "preferred" option is listed first or described in noticeably more detail, making the comparison dishonest before reviewers have read a word.

- **Async-first review**: A review practice in which written feedback is the primary channel — reviewers read the doc, leave comments, and signal their stance in their own time — rather than requiring a synchronous meeting. Async-first scales to distributed teams, creates a searchable feedback record, and often produces higher-quality input because reviewers can think before responding.

- **Audit (of records)**: A periodic check — often done six or twelve months after a decision — to verify that the written record still accurately reflects reality: whether the chosen option was actually built, whether the stated consequences materialized, and whether the decision still stands. An audit surfaces stale records and debt before it compounds.

- **Bikeshedding (Parkinson's law of triviality)**: The tendency of groups to spend disproportionate time on low-stakes, easy-to-visualize details (the color of a bikeshed) while glossing over high-stakes, hard-to-visualize ones (the nuclear reactor next door). In design reviews, bikeshedding usually means long debates about naming or formatting while architectural risks go unchallenged.

- **Blast radius**: The scope of harm if a decision turns out to be wrong — how many systems, teams, users, or data records are affected. A decision with a large blast radius is harder to reverse and justifies more thorough documentation and review than one whose failures are contained.

- **Blocking objection**: A reviewer's signal that they cannot approve the doc in its current form — not a preference, but a substantive concern (a safety risk, a logical flaw, a violated constraint) that must be resolved before the decision proceeds. Distinguishing blocking objections from optional opinions is essential for efficient review.

- **Bus factor**: The number of people who would need to be suddenly unavailable ("hit by a bus") before a team loses critical knowledge. A written decision record raises the bus factor by making context available to anyone, not just the original decision-makers.

- **Buy-in**: The state in which affected stakeholders understand a decision well enough to support — or at least not actively obstruct — its execution. Buy-in does not require agreement; it requires that dissenters feel their objections were heard and fairly considered. A well-constructed doc earns buy-in; a surprise announcement does not.

- **Confidence label (fact / estimate / guess)**: An explicit tag attached to a claim in a design doc that signals how certain the author is. "Fact" means the claim is verifiable and verified. "Estimate" means it is a reasoned projection based on data. "Guess" means it is informed intuition without hard evidence. Labeling confidence lets reviewers focus scrutiny where it matters most.

- **Consequences**: The section of an ADR or design doc that states what the chosen decision is expected to produce — benefits, costs, risks, follow-on work, and known trade-offs. Good consequences sections are honest about downsides, not just upbeat about benefits.

- **Contention**: The degree to which reasonable people on a team disagree about a decision. High contention is a strong signal that a written record is worth its cost, because it means the decision is non-obvious and the reasoning needs to be shared beyond the room where it was made.

- **Context**: The background a reader needs before they can evaluate a decision — the pain being felt, the forces at play, the constraints in effect, and the current state of the system. Writing context before any solution is a discipline because authors naturally want to jump to answers, but reviewers who lack context cannot give useful feedback.

- **Cost-of-change curve**: The observation that the cost of fixing a bad decision rises steeply the later it is caught — a wrong assumption in a doc costs seconds to delete, the same assumption baked into deployed infrastructure can cost weeks. Design docs exist precisely to exploit the flat, cheap part of this curve.

- **Current state**: A description of how things work right now, before the proposed change — the existing architecture, processes, pain points, and relevant history. Writing current state forces the author to ground the proposal in reality and prevents reviewers from having to reverse-engineer the baseline from the solution.

- **Decision criteria**: The values, requirements, and trade-offs that a good option must satisfy — written down before options are evaluated so that the evaluation is principled rather than post-hoc rationalization of a predetermined preference. Criteria might include latency targets, operational complexity, team familiarity, or cost ceilings.

- **Decision dossier**: An informal term for a richer design doc that bundles everything a senior reviewer needs: context, options, criteria, the recommended decision, consequences, open questions, and appendices. Unlike a minimal ADR, a dossier is appropriate when the decision is high-stakes enough to justify the reading investment.

- **Deprecation**: The formal notice that a decision, document, system, or API is no longer the recommended path, even if it has not yet been removed. In the context of records, a deprecated doc should say what replaced it and why, rather than silently disappearing.

- **Design doc**: A written artifact produced before or during implementation that records the problem being solved, the options considered, and the approach chosen. Design docs range from a one-page ADR to a multi-section dossier; the appropriate size depends on the stakes, reversibility, and audience of the decision.

- **Disagree-and-commit**: A team norm in which a person who opposed a decision agrees to support its execution fully once the decision is final, rather than passively resisting or relitigating it. A good design doc enables disagree-and-commit by making the decision and its rationale explicit, so dissenters know exactly what they agreed to move past.

- **Doc-reality divergence**: The condition in which a written record no longer matches what was actually built or decided — the doc says one thing, the system does another. Doc-reality divergence is the primary way documentation erodes trust; it is prevented by supersession, audits, and revisit triggers rather than by never writing docs.

- **Doc-worthiness**: Whether a particular decision justifies the cost of writing and maintaining a formal record. A decision is doc-worthy when it is sufficiently irreversible, affects enough people, or is contested enough that future readers will genuinely need the written rationale. Not every decision clears this bar.

- **Documentation theater**: The practice of writing docs to signal process compliance rather than to communicate genuine reasoning — producing documents that are technically present but so vague, boilerplate-heavy, or post-hoc that they add no real clarity. Documentation theater is worse than no docs because it creates false confidence and wastes reviewers' time.

- **Do-nothing baseline**: An option in a design doc that asks "what happens if we make no change at all?" Explicitly including do-nothing forces the author to articulate the real cost of inaction and prevents the implicit assumption that change is always better than the status quo.

- **Forces**: The pressures, incentives, constraints, and goals that make the current situation feel like a problem — organizational, technical, economic, or user-facing. Naming forces precisely helps reviewers understand why the problem is real and why obvious solutions may have already been ruled out.

- **FYI feedback**: A reviewer's signal that they have read the doc and have no blocking concerns — they may offer observations or context the author might find useful, but their feedback does not need to be resolved before the decision proceeds. Labeling feedback FYI prevents reviewers from feeling obligated to manufacture objections.

- **Hard constraint**: A requirement that is non-negotiable — a regulatory boundary, a contractual obligation, a physical limit — as opposed to a preference or a soft target. Hard constraints should be named explicitly in the context section so that options which violate them are ruled out without wasting discussion.

- **Holding the room**: The ability of a document or its author to maintain a skeptical senior audience's engagement and trust long enough to converge on a decision. A doc holds the room by being structurally clear, intellectually honest, and decision-relevant — giving reviewers exactly what they need to evaluate the proposal without burying them in noise.

- **Immutability**: The principle that an accepted ADR is not edited after the fact. When circumstances change, a new ADR supersedes the old one rather than overwriting it. Immutability preserves the honest record of what was known and decided at each point in time, which is the whole value of an ADR.

- **Independent-arrival test**: A heuristic for whether a criterion is genuinely neutral: could a thoughtful person arrive at this criterion independently, without knowing which option you plan to recommend? If the criterion seems tailor-made to favor one option, it fails the test and should be examined for motivated reasoning.

- **Inverted pyramid**: A document structure borrowed from journalism in which the most important information — the decision and its key rationale — appears first, and supporting detail appears later. Inverted-pyramid structure serves busy readers who skim: they get the essential point even if they stop reading after the first paragraph.

- **Living document**: A document intended to be updated continuously as understanding evolves. Design docs are sometimes living documents during the drafting phase; ADRs, by contrast, are explicitly not living documents once accepted — they are immutable records that get superseded, not updated.

- **Non-goal / non-scope**: An explicit statement of what the proposal is not trying to achieve. Non-goals are as important as goals because they bound the review conversation and prevent scope creep, signaling to reviewers that certain concerns — though valid — are out of scope for this decision.

- **One-way door**: A decision that is difficult or expensive to reverse once made — a database migration, a public API contract, a multi-year vendor agreement. One-way doors justify heavier documentation and broader review because the cost of a mistake is high and the window for correction is narrow.

- **Open question (as ask)**: A specific, answerable question that the author flags in the doc as needing input from reviewers — not a rhetorical gesture, but a genuine request for a piece of information or judgment the author does not yet have. Open questions give reviewers a concrete way to contribute rather than leaving them guessing what kind of feedback is useful.

- **Optional opinion**: A reviewer's substantive but non-blocking feedback — a preference, a suggestion, or an alternative the author might not have considered — that the author is free to accept or reject. Labeling feedback optional distinguishes it from blocking objections and keeps the review process from stalling on matters of taste.

- **Option**: One candidate approach to the problem being documented — a potential solution with its own trade-offs, costs, and conditions under which it would be the right choice. A design doc that presents only one option is not presenting options; it is presenting a conclusion dressed as analysis.

- **Practice weight (process weight)**: The level of documentation and review overhead a team applies to decisions — light for small, reversible, low-reach decisions; heavy for large, irreversible, wide-reach ones. Calibrating practice weight correctly is what separates a healthy doc culture from one that either documents nothing or buries engineers in process.

- **Preference**: A reviewer's opinion about what would be better, absent a hard technical or organizational reason — as distinct from a requirement or a constraint. Preferences can be named and weighed but should not block a decision the way a hard constraint or a blocking objection would.

- **Proposed / accepted / superseded status**: The three canonical lifecycle states of an ADR. "Proposed" means the record is under review. "Accepted" means the decision was made and is in force. "Superseded" means a later decision replaced this one, and the record should link to its successor. These statuses allow a corpus of ADRs to be read as a coherent, time-ordered history.

- **Reach**: The number of teams, systems, or people affected by a decision. A decision with high reach — one that changes a shared platform, a cross-team interface, or a user-facing behavior — is more doc-worthy than one whose effects are contained to a single service owned by a single team.

- **Requirement**: Something the solution must do or satisfy, as opposed to something that would be nice. Requirements should be distinguished from preferences in the context and criteria sections, because they are non-negotiable whereas preferences represent a ranking among acceptable options.

- **Revisit trigger**: A named condition — a date, an event, a metric threshold, or a team milestone — that should prompt the team to re-examine a decision. Writing revisit triggers into the record at acceptance time is the honest acknowledgment that circumstances will change, and it is the primary mechanism for preventing a good decision from becoming a stale one.

- **Rubber-stamping**: The failure mode of a review process in which approvals are granted without genuine scrutiny — reviewers sign off to avoid conflict or because the process demands a signature, not because they actually evaluated the proposal. Rubber-stamping is the organizational equivalent of documentation theater.

- **Scope**: The explicit boundary of what a decision covers — which systems, which teams, which time horizon. Stating scope prevents reviewers from expanding the conversation indefinitely and helps future readers understand what the record is and is not authoritative about.

- **Sign-off**: A reviewer's formal approval of a document — their signal that they have read it, have no blocking objections, and agree the decision can proceed. Sign-off is not the same as enthusiastic endorsement; it means the reviewer can live with the decision.

- **Single-purpose record**: An ADR or design doc that captures exactly one decision. Combining multiple decisions in a single document makes the record harder to supersede, harder to reference, and harder to audit because the unit of history is unclear. Single-purpose records can be linked to related records without merging them.

- **Skimmability**: A document's ability to communicate its essential structure and conclusions to a reader who reads only headings, bold text, and the first sentence of each section. Skimmable documents respect the reality that most readers will not read every word, and they are structured to deliver value even to readers who skim.

- **Solution-smuggling**: The practice of framing the problem statement in a way that pre-loads the preferred solution — describing the problem as "we need a Kafka queue" instead of "events are lost between services." Solution-smuggling forecloses legitimate alternatives before the options section has a chance to surface them.

- **Stale record**: A written decision whose content no longer accurately reflects reality — the decision was reversed, the system was rebuilt, or the context changed — but the document has not been updated or superseded. Stale records are a form of technical debt that actively misleads future readers.

- **Status (of a record)**: The machine- and human-readable field on an ADR that indicates where in its lifecycle the record sits — proposed, accepted, deprecated, or superseded. Status is what turns a folder of documents into a navigable, trustworthy history.

- **Steelman**: The strongest, most charitable version of an argument or objection — the version a sincere advocate would make, not a weakened version that is easy to dismiss. Steelmanning an objection inside the doc demonstrates that the author has genuinely grappled with the opposition, which is why dissenters are more likely to accept the outcome.

- **Strawman**: An initial, deliberately incomplete draft of a proposal or option — put forward not as the final answer but as a concrete starting point that invites reaction. A strawman is useful for getting a conversation unstuck when the blank-page problem is preventing the group from making progress.

- **Supersession**: The act of replacing one ADR with a newer one that makes a different decision, rather than editing the original. The superseded record is marked with a link to its successor and preserved in place. Supersession is what makes immutability practical: history is preserved, but the current authoritative answer is always findable.

- **Template metastasis**: The failure mode in which a document template grows so many required sections, sub-bullets, and boilerplate that authors fill them in mechanically rather than thoughtfully, producing documents that are structurally complete but intellectually hollow. Template metastasis is a common cause of documentation theater.

- **TL;DR**: "Too long; didn't read" — a short summary placed at the top of a document for readers who need the conclusion before committing to the full text. A well-written TL;DR is not a teaser; it is the full decision stated concisely, with the body of the doc providing supporting evidence for readers who want it.

- **Twelve-month review**: A scheduled audit of a set of ADRs or design docs conducted roughly a year after they were accepted, to check whether the decisions still stand, whether the consequences materialized as described, and whether any records have silently diverged from reality. The twelve-month cadence is a heuristic — the right interval depends on the pace of change in the system.

- **Two-way door**: A decision that is easy to reverse if it turns out to be wrong — a feature flag, an internal refactor, a config change. Two-way doors justify lighter documentation because the cost of a mistake is low and correction is cheap. Correctly identifying a decision as a two-way door is itself a skill that prevents over-documentation.
