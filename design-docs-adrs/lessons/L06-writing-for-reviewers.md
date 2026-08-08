# L06 — Writing So Reviewers Can Actually Review

> **A correct decision buried in an unreadable doc is a decision nobody will check.** The best analysis in the world fails if reviewers can't find the conclusion, can't tell what they're being asked, and bounce off a wall of prose after two paragraphs.

**Tier:** Intermediate  ·  **Lesson handle:** A restructured doc: decision-and-rationale on top, scope and non-scope stated, three adjectives replaced with numbers, open questions framed as asks, and a per-audience reviewer-ask line.

---

## Intuition

Pick up any newspaper — a physical one, broadsheet, ink on paper. Notice where the story is. The headline tells you the event. The first paragraph tells you who, what, when, where, and why. The second paragraph gives you the most important supporting detail. By the third paragraph you already have enough to make sense of the story if you fold the paper and walk away.

This is the **inverted pyramid**, journalism's oldest structural rule. The most important information sits at the top. Less critical context, supporting evidence, and background fill the middle. Fine-grained detail, methodology, and edge cases sink to the bottom. The shape is upside-down compared to how people naturally write — where you build toward a conclusion — because readers don't read to the end. Editors cut from the bottom when they run out of column inches and the story still makes sense. Readers fold the paper after three paragraphs and the story still made sense. The structure is designed for a world where readers quit early.

Your design doc or ADR lives in exactly that world. The engineering manager has twelve tabs open. The principal engineer is on her third review of the day. The person you most need to read carefully — the one who knows where the bodies are buried in the legacy service — has fifteen minutes before her next meeting. None of them will read to the bottom before they form an impression. Many will not reach the bottom at all.

The inverted pyramid tells you: **put the lede first.** In journalism the lede is the opening sentence that carries the whole story. In a design doc, the lede is the decision and the one-paragraph rationale for it. Everything else — the detailed options analysis, the migration plan, the rollback strategy — is supporting material for readers who want to go deeper. The ten-minute skimmer and the all-the-way-down reader should both leave with the same understanding of what was decided and why. The skimmer gets it from the top. The deep reader gets it confirmed and amplified by the rest.

---

## What's actually happening

### The default structure and why it fails

Most first-draft design docs follow a narrative arc: background, context, problem statement, options considered, analysis, recommendation. This is the shape of a detective story — you see all the clues, follow the reasoning, and reach the conclusion at the end. It feels satisfying to write. It's how you actually thought through the problem.

It is a terrible structure for review.

By the time a reviewer reaches your recommendation on page four, they have accumulated their own model of the problem and the options. That model may not match yours. They may have pre-committed mentally to a different conclusion. They may be tired. They may have skimmed the middle because it was dense, and now they're reading the recommendation with gaps in their understanding. Worse: if they disagree with the recommendation, they have to flip back through the document to find the evidence they want to dispute, and they're doing this while already in a defensive headspace.

The inverted pyramid fixes this by front-loading the conclusion. The reviewer reads the decision first, forms a reaction, then reads the supporting material with a specific question in mind: "does the reasoning hold up?" That's a much more productive cognitive mode than reading forward hoping to understand what you're supposed to think.

### Decision and rationale at the top

The first substantive section of any reviewer-ready doc should answer two questions in plain English:

1. What are we doing?
2. Why this and not something else — in one paragraph?

"We are migrating the notification service from polling to webhooks. Polling at our current scale generates roughly five hundred thousand unnecessary HTTP calls per hour, burdens the provider's rate limit, and adds up to three seconds of latency on low-traffic events. Webhooks eliminate the idle polling entirely, reduce provider API calls to actual events only, and bring latency to near-real-time. The migration risk is manageable because we can run both transports in parallel during rollout."

That paragraph is the whole story. A reviewer who reads only that paragraph knows what you decided and why. Everything that follows — the options analysis, the implementation plan, the risk register — is supporting detail. The document structure communicates: "if you trust this summary, you're done; if you want to verify it, keep reading."

Put the decision in a visually distinct block — a TL;DR box, a bolded summary table, a clearly labeled section titled "Decision" or "The Short Version." Make it impossible to miss on a skim.

### Layers going downward

After the decision-and-rationale block, the rest of the document can follow a natural layering:

- **What this changes** — the immediate operational reality: systems affected, teams notified, timeline
- **Options considered** — the full analysis (which rung 4 and 5 taught you to write honestly)
- **Consequences and tradeoffs** — what you're accepting by choosing this path
- **Implementation notes** — how the decision gets executed
- **Open questions** — decisions that remain to be made (more on these below)
- **Appendices** — raw data, benchmarks, rejected alternatives in full detail

Each layer down is less essential to the core decision and more detail for specific audiences. The engineering lead cares about the top three layers. The team doing the implementation cares about layer four. The future engineer reading this in eighteen months cares about all of it, including the appendices. Structure for the skim-then-drill pattern: quick readers stop where they have enough; deep readers drill wherever the summary raises a question.

```mermaid
flowchart TD
    A["Decision and rationale<br/>(the lede)"] --> B["What this changes"]
    B --> C["Options considered"]
    C --> D["Consequences and tradeoffs"]
    D --> E["Implementation notes"]
    E --> F["Open questions"]
    F --> G["Appendices"]
```
*Each layer down is less essential to the core decision and reaches a narrower slice of readers.*

### Concreteness: numbers over adjectives

This is the single most consistently violated rule in design docs, and it does more damage to review quality than almost anything else.

Adjectives — slow, fast, large, expensive, complex, significant — are placeholders for measurements. They feel precise when you write them because you have a concrete thing in your head. The reviewer does not share your head. "Slow" to you might mean "takes two seconds on a bad day." "Slow" to the reviewer might mean "takes thirty seconds intermittently." These are different problems with different solutions, and the word "slow" obscures the difference entirely.

Worse, adjectives invite argument that goes nowhere. "I don't think this is that slow." "Well, I do." That exchange has no resolution because there's no measurement to point at. Replace every adjective with a number and the conversation becomes concrete: "p99 latency is currently 400ms against a 100ms budget." Now there's something to agree or disagree about. Now the reviewer can ask a productive question: "Is the 100ms budget firm, or is that aspirational?" Now the analysis has a claim that can be checked.

The discipline is not about achieving false precision. It's about being honest about what you know and how you know it. If you don't have a measurement, say "we estimate roughly X based on Y." That's a confidence label — it tells the reviewer you're inferring, not measuring, and they can weigh it accordingly. The rung 4 lesson introduced confidence labels (fact / estimate / guess) for exactly this reason. Use them here too.

Named tradeoffs work the same way. "This approach is more expensive" is hand-waving. "This approach adds approximately twenty dollars per month in infrastructure cost at current load, scaling linearly with event volume" is a named tradeoff. One invites vague pushback. The other invites a real conversation: "Is twenty dollars per month acceptable? At what event volume does it become a problem?" That is the conversation you want to have.

### Scope: state what the doc decides and what it doesn't

Every design doc has a blast radius — the set of things it changes or commits to. Reviewers naturally try to expand that blast radius during review because adjacent decisions feel related. "While we're at it, should we also rethink the retry policy?" "This seems like a good time to address the authentication model." These expansions are not always wrong, but they're almost always unproductive during a focused review. They convert a tractable decision into an open-ended architectural session.

The antidote is an explicit scope section that names both what the document decides and what it explicitly does not decide.

**In scope:** how the notification service delivers events to subscribers; the transport protocol; the retry logic for failed deliveries; the monitoring and alerting model during rollout.

**Out of scope:** the authentication model for webhook endpoints (tracked separately in issue #4421); rate limiting strategy for subscriber endpoints (deferred to Q3 planning); the notification schema format (no change proposed).

The out-of-scope list is doing real work. It preemptively closes the feature arms race by saying: "we know that thing exists; we deliberately chose not to decide it here; if you want to discuss it, open a separate thread." A reviewer who would otherwise derail the discussion with "but what about authentication?" now sees that authentication is acknowledged and deferred. They can note it, accept the deferral, or raise an objection to the deferral — but the objection is now specific ("I think authentication must be decided before this") rather than diffuse ("there are a lot of open questions here").

Non-scope also protects the record. Six months from now, when someone asks "did this doc cover authentication?", the answer is explicit: no, deliberately, see issue #4421. Without it, the absence of coverage is ambiguous — was it overlooked, or intentionally deferred?

### Open questions as asks, not musings

Most design docs accumulate a section called "Open Questions" that reads like a list of things the author is vaguely worried about. "Will this work at scale?" "How should we handle failures?" "What's the rollout plan?" These are not open questions in the useful sense. They're anxieties dressed as questions. They invite no specific response.

An open question that serves review has three properties:

1. **It names a specific decision** that someone needs to make.
2. **It names the owner** — who is being asked to decide.
3. **It states the consequence of not deciding** — why it matters before the doc is accepted.

Compare:

- Musing: "What happens if the subscriber endpoint is down?"
- Ask: "We need a decision from the platform team on whether dead-letter queue depth should be capped, and if so, at what threshold. This must be settled before we finalize the retry policy in section 4."

The second version gives the platform team a concrete ask. It gives the author a blocking condition. It gives all reviewers a reason to care about the answer. When the question is answered, it gets updated or closed — the doc doesn't stay perpetually unresolved.

If a musing can't be turned into an ask — if you genuinely can't name a decision, an owner, or a consequence — it probably belongs in a footnote or a risks section rather than the open questions list. Open questions are decisions waiting to be made. Musings are uncertainties that don't require a decision. Keep them separate.

```mermaid
flowchart TD
    Q["Open question drafted"] --> D1{"Names a specific decision?"}
    D1 -- No --> R["Move to risks/notes<br/>(it's a musing)"]
    D1 -- Yes --> D2{"Names an owner?"}
    D2 -- No --> R
    D2 -- Yes --> D3{"States the consequence<br/>of not deciding?"}
    D3 -- No --> R
    D3 -- Yes --> A["Keep as an ask in<br/>Open Questions"]
```
*A musing that fails any of the three tests belongs in a footnote, not the open questions list.*

### The reviewer-ask: the most underused move in design docs

Here is a failure mode that almost every engineer has experienced but few have named: you send a design doc for review. Three people respond. One writes four paragraphs about a typo in the options table and a mild preference for a different variable name. One approves with a heart emoji. One — the person whose architectural concerns could actually sink the project — says nothing.

The problem is not that reviewers are bad at reviewing. The problem is that you didn't tell them what you needed. Reviewers default to the path of least resistance: they comment on what's easy to comment on (surface details, preferences, wording) and they stay quiet about things they're uncertain about (high-stakes architectural judgment calls where they might be wrong). They rubber-stamp when they don't know the stakes. They nitpick when they don't know what else to do.

The reviewer-ask move is simple: at the top of the doc, or at the top of each major section, tell each audience what kind of feedback you need from them, in one of three categories.

**Blocking objection** — "I need you to tell me if this decision has a flaw that would cause us to reverse it. If you see such a flaw, please say so explicitly and we will not proceed until it's resolved."

**Optional opinion** — "I'd value your perspective on this but it will not hold up the decision. Please comment if you have a strong view; silence is fine."

**FYI** — "You need to know this is happening, but I'm not asking for feedback. You can reply if you want, but please don't feel obligated."

These categories serve everyone. The reviewer knows what's expected of them and can calibrate their effort accordingly. The author knows which responses can block progress and which can be incorporated later or set aside. The team watching the thread knows which comments are substantive objections and which are expressions of preference.

The blocking-vs-optional distinction also changes the quality of blocking objections. When reviewers know that a blocking objection is a real escalation — that it will actually hold up the decision — they are more careful about raising one. They will not object lightly. They will make sure their objection is substantive. Conversely, they will feel more permission to raise a genuine blocking concern, because they know the mechanism exists and the author asked for it.

```mermaid
flowchart TD
    Ask["Reviewer-ask assigned"] --> B{"Ask type?"}
    B -- "Blocking objection" --> B1["Reviewer must flag flaws explicitly<br/>Doc does not proceed until resolved"]
    B -- "Optional opinion" --> B2["Comment welcome<br/>Silence is fine, decision proceeds"]
    B -- "FYI" --> B3["No feedback expected<br/>Reviewer just informed"]
```
*Naming the ask type up front tells each reviewer how much scrutiny is actually expected of them.*

A reviewer-ask might look like this in the doc:

```
## Reviewer asks

| Reviewer / Group       | Ask type         | What I need from you                                                             |
|------------------------|------------------|----------------------------------------------------------------------------------|
| Platform team          | Blocking         | Confirm the dead-letter queue approach won't conflict with your infra limits.    |
| Security               | Blocking         | Review the webhook signature verification in section 3.2 for correctness.        |
| Backend guild          | Optional opinion | Does the retry backoff in section 4 seem reasonable for our subscriber ecosystem?|
| Engineering leadership | FYI              | Heads-up that this changes the notification service SLA; no action needed.       |
```

This table takes five minutes to write. It can save hours of confused back-and-forth and prevent the specific failure mode where a blocking concern goes unraised because the right person didn't know they were being asked.

### Skimmability mechanics

Structural skimmability is not decoration. It's how the document serves both the ten-minute reader and the deep reader simultaneously.

**Headers** mark the seams between layers. A reader who wants to jump from the decision summary to the options analysis can do so without reading everything in between. Headers should be descriptive enough to navigate by — "Options considered" is better than "Section 3"; "Why not stay on polling?" is better than "Option 2 rejected."

**Summary tables** compress parallel information. If you have three options, a table with columns for cost, latency impact, and migration complexity lets a reader see the comparison at a glance before reading the detailed analysis. The table is not a replacement for the analysis — it's a navigation aid.

**Bolded decisions and key claims** let a reader skim for conclusions without reading every sentence. Bold sparingly — bold everything and nothing stands out. Bold the decision in each section. Bold the specific number that justifies a claim. Bold the explicit consequence of a tradeoff.

**Short paragraphs** reduce the cognitive load of entry. A paragraph that is six sentences long requires a commitment to read. A paragraph that is three sentences long looks tractable. When you have a long chain of reasoning, break it into labeled steps or a short numbered list. The content is the same; the apparent difficulty drops.

The goal is a document where a reader can navigate to any section, read two paragraphs, and understand the substance of that section without having read everything before it. That's a high bar — you won't always reach it — but aiming for it forces clarity that benefits every reader.

---

## The workflow (copy this)

Follow these steps in order. Earlier steps often expose problems that change later steps, so resist the urge to polish before the structure is right.

1. **Write the body first.** Don't worry about structure yet. Get the context, options, analysis, and recommendation onto the page in whatever order they come out. This is the draft — it doesn't need to be pretty.

2. **Lift the decision to the top.** Find the sentence or paragraph where you state your recommendation and move it to the very beginning of the document. Write a one-paragraph rationale immediately after it. Now read just those two elements. Does a first-time reader know what you decided and why? If not, rewrite until they would.

3. **Add the TL;DR block.** Above the decision paragraph, add a visually distinct summary block. Three to five bullet points max. Each bullet answers one of: what we decided, why, what changes, what it doesn't change, who needs to act.

4. **Write scope and non-scope.** List what this document decides. Then list at least three things it explicitly does not decide, with a pointer to where those decisions will be tracked if known. If you can't think of three non-scope items, you haven't thought about the blast radius carefully enough.

5. **Numberize the adjectives.** Read through the document and flag every evaluative adjective: fast, slow, large, small, expensive, cheap, complex, simple, significant, minor. For each one, replace it with a measurement or, if you don't have one, a labeled estimate. "Expensive" becomes "approximately forty dollars per month at current load (estimate)." "Slow" becomes "p99 latency around 400ms, against our 100ms budget (measured last Tuesday)."

6. **Convert musings to asks.** Find the open questions section. For each item, ask: does this name a specific decision, an owner, and a consequence? Rewrite the ones that do. Move the ones that don't to a risks or notes section. Delete the ones that are really just restating something already addressed in the body.

7. **Add reviewer-ask lines.** Identify who will review this document. For each audience — individual or group — assign a category: blocking objection, optional opinion, or FYI. Write the reviewer-ask table at the top of the document, before the TL;DR.

8. **Do a skim pass.** Read only the headers, the bolded text, and the first sentence of each paragraph. Do you get the full story? If a section is opaque from the first sentence, rewrite the first sentence to carry the section's conclusion.

---

## Produce the artifact

This is the reviewer-ready doc skeleton. Copy it and fill in the brackets.

```markdown
# [Decision Title]

> **Status:** [Proposed | Accepted | Superseded by L##]  ·  **Date:** [YYYY-MM-DD]  ·  **Owner:** [Name]

---

## Reviewer asks

| Reviewer / Group | Ask type         | What I need from you                          |
|------------------|------------------|-----------------------------------------------|
| [Name / team]    | Blocking         | [Specific question or area to scrutinize]     |
| [Name / team]    | Optional opinion | [Area where perspective is welcome but not blocking] |
| [Name / team]    | FYI              | [What they need to know; no action required]  |

---

## TL;DR

- **Decision:** [One sentence: what we are doing.]
- **Why:** [One sentence: the core reason this beats the alternatives.]
- **What changes:** [One sentence: the main operational change.]
- **What doesn't change:** [One sentence: most important thing staying the same.]
- **Owner / timeline:** [Who is responsible; when this goes into effect.]

---

## Decision and rationale

[Two to four paragraphs. Decision first. Then the reasoning. Use numbers, not adjectives.
A reader who stops here should understand the decision fully.]

---

## Scope

**In scope:** [Bulleted list of what this document decides.]

**Out of scope:** [Bulleted list of what it does not decide, with pointers to where those
decisions live or will be made.]

---

## Context

[The world as it is today. The pain. Who feels it. What has been tried. No solution
smuggling — describe the problem, not the solution to the problem.]

---

## Options considered

[At least three options, including do-nothing. Each steelmanned. Buys and costs stated
with numbers. Confidence labels where measurements are estimates or guesses.]

---

## Consequences

[What we are accepting by choosing this path. Explicit acknowledgment of the costs and
risks of the chosen option. Not a cheerleading section — honest accounting.]

---

## Implementation notes

[How the decision gets executed. Who does what. Key milestones or checkpoints.]

---

## Open questions

| Question                          | Owner         | Needed before            |
|-----------------------------------|---------------|--------------------------|
| [Specific decision to be made]    | [Name/team]   | [Milestone or date]      |
| [Specific decision to be made]    | [Name/team]   | [Milestone or date]      |

---

## Appendix

[Raw data, full option analyses that didn't fit above, rejected alternatives,
benchmark methodology, references.]
```

---

## Pitfalls

**Pitfall 1: Burying the conclusion**
The tell: Your document reads like a mystery novel — the recommendation appears on page four after extensive setup. Reviewers who skim report not being sure what you decided.
Fix: Move the decision to line one. The first sentence of the document should be the answer, not the question. Every other sentence supports, explains, or qualifies that answer.

**Pitfall 2: Wall of text**
The tell: Sections are three or four unbroken paragraphs with no headers, no bolding, no visual breaks. Reviewers describe the doc as "hard to get through" or "dense" without being able to say why.
Fix: Break every argument into its smallest separable claims. Put each distinct point in its own paragraph. Add descriptive headers at every logical seam. Use a list when you have three or more parallel items.

**Pitfall 3: Adjectives standing in for measurements**
The tell: The doc uses words like "significant," "minimal," "fast," "large," or "expensive" without numbers. Reviewers ask follow-up questions like "how slow is slow?" or "what's the actual cost difference?"
Fix: Flag every evaluative adjective before you send the doc. Replace each with a number. If you don't have a number, write an estimate with a confidence label: "roughly X (estimate based on Y)." If you have no basis for even an estimate, say so: "we don't have a measurement here yet."

**Pitfall 4: Missing non-scope**
The tell: The review thread fills up with adjacent questions the doc didn't intend to address. The discussion expands to cover three different decisions at once. Nothing gets decided.
Fix: Before sending, write down five things this doc deliberately does not decide. Put them in an explicit out-of-scope list. For each one, name where that decision will be made if you know it. Reviewers who want to raise those topics now have a clear place to be redirected.

**Pitfall 5: Open questions left as vibes**
The tell: The open questions section is a list of anxieties: "Will this scale?" "What if it fails?" "Should we revisit the schema?" No owner, no deadline, no decision stated.
Fix: For each item in open questions, answer three questions: what specific decision needs to be made, who is being asked to make it, and what happens if it isn't resolved before the doc is accepted. If you can't answer all three, the item doesn't belong in open questions.

**Pitfall 6: Not telling reviewers the ask**
The tell: You send the doc with a message like "please review" or "thoughts welcome." One reviewer approves instantly. Another spends forty-five minutes on wording. The person with the most relevant technical depth doesn't respond.
Fix: Write the reviewer-ask table. For each audience, name the ask type explicitly. "I need a blocking objection or explicit approval from the platform team by Thursday" is a concrete ask. It sets expectations, focuses effort, and surfaces blocking concerns before they become last-minute blockers.

**Pitfall 7: Over-formatting that hides the signal**
The tell: The doc has headers at every paragraph, excessive use of bold, tables for everything, and a color-coded priority system. Reviewers report that it looks thorough but they can't tell what actually matters.
Fix: Format serves navigation, not performance. Bold the decision, not the context. Use tables for genuine comparisons, not for single-column lists. Add headers at logical seams, not every two sentences. The question is: if a reviewer reads only the bold text and the headers, do they get the story? If yes, the formatting is working. If no, something important is hiding in prose.

---

## Terms used

- **Inverted pyramid** — A document structure borrowed from journalism in which the most important information appears first and supporting detail fills in downward. Designed for readers who may stop reading at any point and still need the essential information.

- **TL;DR** — "Too long; didn't read." In a design doc, the TL;DR is a brief summary block at the top — typically three to five bullets — that gives the full story to readers who won't read the whole document. It is not a teaser; it should actually contain the conclusion.

- **Scope / non-scope** — Scope is the set of decisions a document explicitly addresses. Non-scope (also called non-goals, out-of-scope) is the explicit list of related decisions the document deliberately does not make, often with a pointer to where those decisions will be handled. Non-scope prevents adjacent topics from colonizing the review.

- **Blocking objection** — A category of reviewer feedback that indicates a concern significant enough to prevent the document from being accepted until it is resolved. A blocking objection is not a preference or a question — it is a claim that the decision as stated has a flaw that must be addressed.

- **Optional opinion** — A category of reviewer feedback that is welcome and may influence the decision, but will not hold up acceptance. Reviewers in this category are encouraged to comment but not obligated to do so.

- **FYI feedback** — The lightest category of reviewer engagement: the reviewer needs to know the decision is being made, but is not being asked to review or respond. FYI recipients can comment if they wish, but silence is an acceptable response.

- **Open question (as ask)** — A remaining decision that must be made before the document can be fully accepted, framed with a specific decision to be made, an owner, and a consequence for not resolving it. Distinct from a "musing," which is an unresolved uncertainty that doesn't require a decision.

- **Skimmability** — The property of a document that allows a reader to understand its structure and key conclusions by reading only headers, bolded text, and opening sentences — without reading every word. High skimmability serves both quick readers and deep readers by making the document's shape legible at a glance.

- **Rubber-stamping** — Approving a document without meaningful review, typically because the reviewer didn't know what specific feedback was needed, the stakes weren't clear, or the path of least resistance was a quick approval. The reviewer-ask move exists partly to prevent rubber-stamping by making the ask explicit.

---

## Going deeper

**Read:** Any good writing on journalistic structure will reinforce the inverted pyramid. The principle transfers directly from news writing to technical documentation — lede first, most important claim first, always.

**Practice:** Take a design doc or ADR you've written in the past — or a draft you're working on now — and apply the nine-step workflow. Focus especially on steps two (lift the decision) and five (numberize the adjectives). Those two steps alone will make a measurable difference in review quality.

**Practice:** The next time you send a doc for review, write the reviewer-ask table before you hit send. Pay attention to what happens. Do you get more targeted feedback? Do blocking concerns surface earlier? Does the rubber-stamp rate drop?

**Bridge to Rung 7:** A readable doc is a precondition, not an end state. You can write a perfectly structured, concrete, skimmable document and still walk into a review where the room is divided, the objections are entrenched, and no one leaves with a shared decision. Rung 7 addresses that situation directly: how to use the document itself as a convergence tool — how to set decision criteria before options so bikeshedding can't take hold, how to steelman the strongest objection inside the doc so it loses its power to derail, and how to earn buy-in that the dissenters can genuinely live with rather than a forced consensus that unravels at implementation. A well-structured doc opens the door. Rung 7 teaches you how to walk through it with a divided group.
