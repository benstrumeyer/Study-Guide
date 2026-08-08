# L09 — Designing the Practice for a Team

> **Writing one good doc is a personal skill; making an org write good docs reliably is a systems problem.**

**Tier:** Expert  ·  **Lesson handle:** A one-to-two-page "how we do design docs and ADRs here" guide for a specific team — weight setting and justification, where records live and how they're numbered, the review ritual with sign-off rules, and a when-to-write / when-not-to section.

---

## Intuition

Think about the plumbing in a building you've lived in. When it works, you don't think about it at all. You turn the tap, water comes out. You flush, things leave. The pipes, the pressure regulators, the shutoff valves — all of it is invisible, anonymous, unremarkable. Nobody in the building thinks "thank goodness for those copper fittings."

Then one pipe corrodes. Or someone installs a new fixture without capping the old stub. Or the most experienced plumber in the building leaves without documenting where the main shutoff is. Suddenly it's everyone's problem. It floods the apartment below. It ruins three weeks of someone's work. Everyone agrees they should have thought about this sooner, but nobody knows where to start.

A documentation practice is that plumbing. When it works, engineers make decisions confidently, new hires ramp in weeks not months, incidents trace to root causes cleanly, and the codebase doesn't silently diverge from the design while everyone assumes someone else is keeping track. Nobody praises the practice. They just build things, and the building doesn't flood.

When the practice is broken — or absent, or so heavy nobody uses it — the failures are vivid and expensive. Teams redecide the same questions every six months because no one recorded the first decision and why it won. New engineers make the exact mistake the team already made and documented a fix for, except the fix was in a Confluence page that expired and nobody re-indexed it. The senior engineer leaves and takes the architectural context entirely in their head. An incident postmortem asks "why did we pick this approach" and the answer is "we think maybe Steve decided that, but Steve left eighteen months ago."

The goal of this lesson is not to make you write better docs — you've been building that skill since rung one. The goal is to help you install a practice: a set of norms, artifacts, rituals, and defaults that make the whole team write adequately good docs, consistently, even when nobody is watching, even after the most diligent people roll off, even when the business is sprinting and nobody wants to pause.

That is a different and harder problem. It's a systems design problem. And like all systems design, it starts with accepting that you're not designing for the best case — you're designing for the median engineer on a median Tuesday with a deadline Friday.

---

## What's actually happening

### The weight dial at org scale

Rung 2 taught you to ask whether a specific decision was worth a doc. This rung asks a harder question: what is the right default level of documentation weight for this team, right now, given who they are and what they're risking?

Picture a dial that goes from **featherweight** to **heavyweight**, and acknowledge upfront that neither extreme is correct in isolation.

At the featherweight end: no templates, no mandatory review, no index, no required format. Engineers write whatever they want, when they want, if they want. In a three-person startup building quickly toward product-market fit, this is often exactly right. The overhead of a structured process genuinely exceeds the value. The team has lunch together every day; context travels verbally. Nobody is far from the decision. The cost of being wrong is a pivot, not a catastrophe.

At the heavyweight end: every decision requires a full multi-section design doc, two named approvers, a two-week comment window, and archival to a central system before a single line of code is written. In a regulated financial institution with hundreds of engineers, strict audit requirements, high-stakes data security decisions, and significant staff turnover, this is sometimes genuinely warranted. The cost of a rogue architectural decision or an undocumented data handling choice can be regulatory, reputational, irreversible.

The vast majority of teams live somewhere in the middle, and the dial should be set based on three honest variables:

**Size and turnover.** A small stable team shares context efficiently in person. A large or fast-churning team loses context rapidly. Every engineer who leaves takes undocumented reasoning with them. Every new engineer who joins rebuilds that reasoning from scratch, slowly, often incorrectly. The larger or more dynamic the team, the further right you push the dial — not because you want more bureaucracy, but because the half-life of verbal context is short.

**Risk and reversibility.** What is the blast radius of a wrong decision? A misconfigured feature flag in a low-traffic internal tool can be rolled back in an hour. A choice about how customer PII is stored, encrypted, and retained can have regulatory consequences for years. The riskier and more irreversible the decisions your team regularly makes, the more valuable a durable record of those decisions becomes.

**Audit and accountability obligations.** Does your team answer to regulators? External customers whose contracts require change management records? An internal security or compliance function that reviews architectural choices? If so, documentation is not optional — and the dial setting is at least partly set by those obligations, not your preference.

Once you've set the dial, you must be able to articulate and defend the setting. "We require an ADR for any decision that is hard to reverse, involves two or more teams, or changes a security or data-handling boundary" is a defensible dial setting. "Just write docs when you feel like it" is not a practice; it's an aspiration. "Every PR requires a linked design doc" is a process, but it may be one that crushes velocity on low-risk routine work.

The skill of this rung is choosing the dial setting deliberately, writing it down explicitly, and revisiting it when the team changes.

### Durability: where records live and how they survive

The single most common failure mode of a doc practice is what might be called **bus-factor collapse**: one person owns the practice, understands it deeply, nudges people to follow it, knows where things live, and then leaves. Within six months, the practice has quietly evaporated. The index is stale. New docs go wherever is convenient. Nobody knows the numbering scheme.

You are designing for durability, which means designing for the median engineer with no institutional memory of why the practice was set up this way.

**In-repo next to the code** is almost always the right answer for ADRs and the design docs most tightly coupled to specific systems. The docs live in a `docs/decisions/` or `docs/design/` directory alongside the code they describe. They are versioned with the code. A PR that changes architecture can and should link to an ADR in the same commit. A new engineer cloning the repository immediately has access to the decision history. There is no separate login, no expired license, no orphaned wiki page.

Wikis — whether internal tools, standalone knowledge bases, or corporate intranets — are useful for content that needs discoverability across many repositories, or for higher-level architectural overviews that cut across system boundaries. But for decisions that belong to a specific system, resist the wiki. Wiki pages drift. They outlive their accuracy. They lack the version-control discipline that keeps them honest. The code changes; the wiki page doesn't; nobody notices until someone makes a mistake the page was supposed to prevent.

**Numbering and indexing** should be simple, systematic, and automated where possible. A sequential prefix — ADR-001, ADR-002 — is enough. More elaborate schemes (ADR-2024-003, ADR-SVC-AUTH-7) add cognitive overhead without proportional value. Keep a top-level index file that lists every ADR by number, title, status, and date. Update it as a mechanical step in the process of creating a new record, not as an afterthought. The index is the front door; someone navigating the decision history should not have to read filenames to find what they need.

**What gets reviewed and by whom** should be explicit in your practice guide. Not every doc needs every person's sign-off. A three-engineer team writing an ADR for a minor database schema change probably doesn't need a two-week review window with approval from three named reviewers. An ADR proposing a new authentication boundary affecting six teams probably does. Define tiers if the variety of your decisions warrants it. "Any decision affecting external interfaces or crossing service ownership boundaries requires sign-off from both engineering leads; decisions internal to a single service require sign-off from one other engineer with knowledge of the system."

The sign-off rule exists to prevent rubber-stamping and to distribute context. It is not meant to be a gatekeeping mechanism or a power assertion. When you write the rule, be clear about what sign-off means: "I've read this, I believe the problem is correctly framed, the options are fairly weighed, and I don't have a blocking objection" — not "I approve of this decision as the better of my aesthetic preferences."

### The review ritual: the hardest part to get right

Getting a team to write docs is difficult. Getting a team to review docs well is harder. Getting a team to review docs in a way that produces real signal rather than theater is the hardest part of this problem.

The failure mode is familiar: a design doc goes out for review. Eight people are tagged. Three read it, none carefully. Five approve it without reading it. The author takes the approvals as validation. The two genuine concerns anyone had never made it into the record. Two months later, the thing the un-raised concerns predicted goes wrong. This is documentation theater: the form of rigor without the substance.

The root cause is usually not that people are lazy or irresponsible. It's that the review ritual was designed without acknowledging how people actually work.

**Async-first written review is not optional; it is the default.** The moment you make "review" mean "attend a meeting and discuss," you've already lost. People don't prepare. The discussion is dominated by whoever speaks first. The group converges on whatever sounds plausible in the room rather than what's actually best, because nobody has had time to think carefully. Anchoring — the cognitive bias toward whatever gets said first — makes early speakers disproportionately influential.

The right model: a doc goes out. Reviewers have a defined window — three business days, five, whatever matches your team's rhythm — to read it and leave written comments. Comments go in the margins of the document or as inline comments on the PR. The author responds in writing. This creates a record. It gives quieter engineers equal standing with louder ones. It forces the articulation of concerns precisely rather than verbally, which often reveals that the concern was half-formed or already addressed.

At the end of the async window, if there are unresolved blocking objections, then — and only then — you schedule a short time-boxed meeting. Its purpose is specific: work through the specific unresolved disagreement. It is not a general doc review. People entering the meeting have already read and commented. The meeting is surgery, not orientation.

```mermaid
sequenceDiagram
    participant Author
    participant Reviewers
    Author->>Reviewers: Send doc, review window opens
    Reviewers->>Reviewers: Read, leave written comments
    Reviewers->>Author: Inline comments
    Author->>Reviewers: Written responses
    alt Blocking objections remain
        Author->>Reviewers: Schedule time-boxed meeting
        Reviewers->>Author: Resolve the specific disagreement
    else No blocking objections
        Note over Author,Reviewers: Window closes, doc is signed off
    end
```

*Discussion only happens after everyone involved has already read and commented in writing.*

A synchronous meeting where nobody pre-read is just the hallway conversation with worse acoustics. You've gathered people in a room, created the social pressure of having to say something useful on the spot, and produced a discussion that will leave no written record. Do not do this and call it a review.

**The per-reviewer ask** (introduced in rung 6) matters at the practice level too. Your process guide should tell engineers that when they send a doc for review, they must specify for each reviewer whether the ask is blocking sign-off, optional input, or FYI. This is not bureaucracy — it's respect for people's time and clarity about what the author needs. An FYI reviewer who doesn't respond has done nothing wrong. A blocking reviewer who doesn't respond after the window closes is a problem the author should escalate, not wait on indefinitely.

### Teaching the reflex and the gate

A practice that only the senior engineers understand and execute is not a practice; it's a personal habit with institutional branding. For the practice to be durable, two reflexes need to be widespread:

**The writing reflex (rung 1):** when something is hard to explain in conversation, write it down. When you're making a consequential decision, putting it in writing reveals what you don't know. This is a thinking tool first, a communication tool second. New engineers need to be taught this explicitly, by example and by norms, not just by reading a process doc once during onboarding.

**The gate (rung 2):** before anyone sits down to write a doc, someone should be asking "does this decision warrant a doc at all?" A healthy practice does not produce documentation theater — docs that exist to fulfill a process requirement without doing any real work. The gate question is: is this decision irreversible enough, wide-reaching enough, or contested enough that a written record will be worth more than it costs to produce? If no, don't write the doc. Write a comment in the PR.

The practice guide should include a short section — not a flowchart, not a decision tree, just a paragraph or two — that helps engineers answer this gate question for themselves. "Write an ADR if: the decision is hard to reverse, it crosses service or team ownership boundaries, it changes a data model or external interface, or the team has meaningfully disagreed about the right path. Don't write an ADR if: it's a reversible implementation choice with no cross-team reach, it's already captured in a PR description, or it affects only one engineer."

```mermaid
flowchart TD
    A["New decision"] --> B{"Hard to reverse?"}
    B -- yes --> F["Write an ADR"]
    B -- no --> C{"Crosses service or<br/>team boundaries?"}
    C -- yes --> F
    C -- no --> D{"Team meaningfully<br/>disagreed?"}
    D -- yes --> F
    D -- no --> E["Write a PR comment instead"]
```

*The gate question is answered engineer by engineer — any single "yes" routes to a written record.*

When both reflexes are widely held, the culture self-corrects: people flag missing docs when they see decisions going unrecorded, and people push back on unnecessary docs when the process starts generating theater.

### Diagnosing broken doc cultures

Before you prescribe more process, you need to diagnose. Most broken doc cultures have one primary symptom, and each symptom has one high-leverage fix. Adding process to treat the wrong symptom makes things worse.

**Symptom: Nobody reads the docs.**
This is a visibility and timing problem. Docs are being written, but they're not reaching the people who need them, when those people need them. The fix is usually one of: docs aren't linked from the places where decisions get enacted (the PR, the ticket, the on-call runbook), or docs exist in a system nobody navigates naturally. Move the docs closer to where the work happens. Link every non-trivial PR to the ADR it's implementing. Put the index in the team README. The fix is about surface area and timing, not quality or volume.

**Symptom: Everybody rubber-stamps.**
This is a review ask problem. If reviewers are listed on every doc regardless of their actual stake in it, with no clear ask differentiated between blocking and FYI, approval becomes the path of least resistance. The fix is not to add more reviewers or more formal approval steps — that makes rubber-stamping worse. The fix is a sharper per-reviewer ask (rung 6), a shorter list of true blocking reviewers, and an explicit norm that FYI responses are optional.

**Symptom: The template has metastasized into a twelve-section form.**
This is process weight creep. Someone added a section after one doc missed a consideration. Someone else added a section after a security review found a gap. Now the template has sections for legal, security, accessibility, internationalization, rollback plan, and observability strategy — and engineers spend forty-five minutes filling in sections that don't apply before they can get to the two sections that matter. The fix is not to add guidance on which sections to skip. The fix is to cut the template back to the minimum that covers the median decision. Exceptional sections belong in specialized templates for exceptional decisions, not in the default form that every routine ADR must navigate.

Each of these prescriptions has the same shape: do less, not more. The instinct when a practice is broken is usually to add structure, add oversight, add requirements. The correct move is usually to find the one source of friction or confusion and remove it.

```mermaid
flowchart TD
    S1["Nobody reads the docs"] --> F1["Move docs closer to the work<br/>(link from PRs, tickets, runbooks)"]
    S2["Everybody rubber-stamps"] --> F2["Sharpen the per-reviewer ask,<br/>shrink the blocking list"]
    S3["Template has metastasized"] --> F3["Cut the template to the<br/>minimum for the median decision"]
```

*Each symptom has one high-leverage fix — the wrong fix is adding more process on top.*

### Lightweight tooling

You do not need specialized tooling to run a healthy doc practice. The temptation to acquire a documentation platform, a decision-management tool, or a knowledge-graph product before your practice is functional is a displacement behavior — it feels like progress but defers the actual work.

What you need:

A **templates directory** in the repository (or in a shared location for multi-repo teams), containing a short ADR template and optionally a slightly longer design doc template. Templates should be under version control and treated as living documents — when you learn that a section is never useful, you remove it.

A **numbered index file** — one flat markdown file listing every ADR with number, title, date, status, and a one-line summary. This is maintained as a step of the creation process, not separately or automatically. Simple, human-maintained, always accurate.

**Pull-request-based review** for ADR creation and status changes. The PR is the review object. Inline PR comments are the review comments. The PR merge is the sign-off. This is not a compromise; it is the right default. It gives you version history, an audit trail, linked context, and integration with the tools engineers are already in every day.

That is the full tooling stack. Everything else is optional once these three things are in place.

---

## The workflow (copy this)

The workflow for installing a doc practice is itself a design problem. Like any design problem, it benefits from being done deliberately rather than by accumulating habits. Here is the sequence:

**Step 1: Set the dial.**
Gather the team leads, or whoever owns this decision. Assess size, turnover rate, blast radius of typical decisions, and any external audit obligations. Agree on a dial setting and write one paragraph defending it. "We require an ADR for decisions that are hard to reverse, cross team or service boundaries, or involve security or data handling. We use a light one-page format. We do not require ADRs for reversible implementation choices." This paragraph becomes the opening section of your practice guide.

**Step 2: Choose the home and the numbering scheme.**
Decide: in-repo (preferred for service-specific decisions) or shared location (for cross-cutting decisions)? Agree on a directory structure. Choose a numbering scheme — sequential prefix is almost always sufficient. Create the index file. Create the templates directory. Commit this skeleton to the repository so there is a concrete artifact from day one.

**Step 3: Define the ritual and sign-off rules.**
Write down: what is the review window (in business days)? Who is the default blocking reviewer for a decision internal to a service? Who is the default blocking reviewer for a cross-team decision? What does sign-off mean? When does a synchronous meeting happen, and what is its scope? Write this in two paragraphs. It does not need to be comprehensive — it needs to be clear enough that an engineer doing this for the first time knows exactly what to do.

**Step 4: Write the when-to-write / when-not-to section.**
Use the gate logic from rung 2. Write three to five "write an ADR if" examples and three to five "don't write an ADR if" examples, drawn from real decisions your team makes. Concrete examples are worth five times as much as abstract criteria.

**Step 5: Pilot with one real decision.**
Don't wait for the perfect document or the perfect process. Pick the next real decision that warrants a doc — ideally one that is moderately consequential, moderately contested, and owned by someone who will engage seriously. Run the full process: write the doc, send it for review with explicit per-reviewer asks, do the async comment window, address comments, sign off. Observe what was clumsy. Fix it in the practice guide.

**Step 6: Onboard new hires explicitly.**
The practice guide should live somewhere new engineers encounter during onboarding — not just "here are our docs" in a stack of links, but an explicit five-minute walkthrough in the first week. The goal is not memorization; it's that new engineers know the practice exists, know where to find it, and know who to ask when they have their first real decision.

**Step 7: Adjust the dial annually.**
Team size changes. Risk profile changes. Tooling changes. The practice guide should be a living document reviewed at least once per year, with the same honesty about what isn't working as you'd bring to an ADR that needs supersession.

---

## Produce the artifact

The artifact for this lesson is your team's practice guide. It should fit in one to two pages — long enough to be useful, short enough to be read.

```markdown
# How We Do Design Docs and ADRs

## Why We Do This

[One paragraph: what problem this practice solves for this team specifically.
Reference size, turnover, risk. Be honest about what you've gotten wrong before
if that's why this practice exists.]

## Weight Setting

We require a design doc or ADR for decisions that are:
- [Criterion 1 — e.g., hard to reverse]
- [Criterion 2 — e.g., crossing service or team boundaries]
- [Criterion 3 — e.g., changing a data model or external interface]
- [Criterion 4 — e.g., genuinely contested within the team]

We do NOT require a design doc or ADR for decisions that are:
- [Example 1 — e.g., reversible implementation choices]
- [Example 2 — e.g., fully captured in a PR description]
- [Example 3 — e.g., affecting only one engineer with no cross-team reach]

## Where Records Live

ADRs live in: [path — e.g., docs/decisions/ in the service repository]
Cross-cutting design docs live in: [path — e.g., shared-docs/design/]
The index lives at: [path — e.g., docs/decisions/README.md]

Numbering scheme: ADR-NNN sequential, e.g., ADR-001, ADR-002.
The index is updated as part of the ADR creation PR, not separately.

## Templates

ADR template: [path]
Design doc template: [path — if separate]

## The Review Ritual

1. Author writes the doc and opens a PR.
2. Author tags reviewers in the PR description with explicit asks:
   - **Blocking sign-off** — [default list, e.g., one other engineer with system knowledge]
   - **Optional input** — [who to tag for non-blocking perspective]
   - **FYI** — [stakeholders who should be aware but need not respond]
3. Reviewers have [N business days] to leave inline comments.
4. Author responds to comments in writing.
5. If there are unresolved blocking objections after the window, author schedules a
   time-boxed meeting (max [N] minutes) to resolve only the specific open disagreement.
   Everyone attending has already read and commented.
6. Once all blocking reviewers have approved, the PR is merged.

**Sign-off means:** "I've read this, the problem is correctly framed, the options are
fairly weighed, and I have no blocking objection." It does not mean agreement with every
preference.

## Onboarding Path

New engineers: read this guide in your first week. Read one ADR from the index that
covers a decision relevant to the system you'll be working on. Ask [named person or
rotation] if you have questions.

## Maintenance

This guide is reviewed each [quarter / year]. Suggest edits by opening a PR against
this file.
```

---

## Pitfalls

**Pitfall 1: Copying a big-company process into a small team.**
The tell: the practice guide was written by someone who just left a large organization and is replicating what they knew there. The template has twelve sections. The review window is two weeks. Sign-off requires three named approvers. The team has four people and ships every week.
Fix: Set the dial from your team's actual size, risk, and rhythm. Strip the template to the minimum that covers a real decision. If the overhead of following the process exceeds the value of the record, engineers will route around it, and you'll have theater.

**Pitfall 2: Making the template the work.**
The tell: engineers spend more time on formatting and section-filling than on actually thinking through the problem. Sections are copied from the template and left with placeholder text because nobody knows what to put there. Docs look complete but don't contain any real thinking.
Fix: A template should prompt thinking, not replace it. If a section is regularly either empty or copy-paste boilerplate, remove it from the template. The template's job is to make sure no genuinely important element gets forgotten — not to structure the author's thinking for them.

**Pitfall 3: Review meetings where nobody pre-read.**
The tell: "let's just hop on a call to discuss the doc" is the first suggestion when a doc goes out for review. The call happens. People skim the doc during the call. Discussion is dominated by whoever speaks first. No written comments exist. The author takes silence as approval.
Fix: Enforce the async-first ritual. A synchronous meeting has a single precondition: everyone has read and commented. If that hasn't happened, the meeting doesn't happen yet. This norm must be set explicitly and enforced actively at first; after a few cycles it becomes default.

**Pitfall 4: Bus-factor-one ownership.**
The tell: one person knows where the docs live, maintains the index, reminds people to follow the process, and is the de facto reviewer on almost every doc. When that person is out, the practice pauses.
Fix: The practice guide itself must be the owner, not a person. Every step of the process must be documented well enough that any engineer can follow it cold. The index maintenance, the template location, the sign-off rules — all of it should be in the guide. Rotate the role of "who checks on the practice" so the knowledge distributes.

**Pitfall 5: Adding process to fix a culture symptom.**
The tell: docs aren't being written, so the response is to make docs mandatory for more categories of decisions, add a review checklist, assign a documentation champion, and require a doc link in every PR.
Fix: Diagnose before prescribing. If nobody is writing docs, the question is why. Is the template too heavy? Are docs not visible or useful after they're written? Is there no clear gate for when to write one? Adding more mandatory process to a team that already resists the existing process makes the resistance worse. Find the one friction point and remove it.

**Pitfall 6: No onboarding path for new hires.**
The tell: new engineers discover the ADR archive six months in, while debugging a confusing system behavior. They say "I wish I'd known this existed."
Fix: The practice guide must include an explicit onboarding step. Point to it in the team README. Assign a specific ADR to read during onboarding week — not as homework, but as orientation. The goal is not that new hires memorize the process; it's that they know the practice exists and know where the records are before they need them in a crisis.

---

## Terms used

- **Practice weight (process weight):** The total cognitive and time overhead that a documentation practice imposes on the team. Includes template length, required sections, number of required reviewers, review window, and approval ceremony. Should be calibrated to the team's size, risk, and rhythm.

- **Bus factor:** The number of people who would need to leave (or be hit by a bus, in the dark joke) for a critical piece of knowledge or process to be lost. A bus factor of one means a single departure breaks the practice. Healthy practices have a bus factor of at least two, ideally embedded in written artifacts rather than people.

- **Async-first review:** A review ritual in which written comments on the document precede any synchronous discussion. Reviewers read and write comments during an agreed window before any meeting is scheduled. A meeting is held only to resolve specific unresolved disagreements, with pre-reading as a precondition.

- **Sign-off:** Formal acknowledgment from a designated reviewer that a document is acceptable — the problem is correctly framed, the options are fairly weighed, no blocking objection remains. Sign-off is not endorsement of every preference in the doc; it is a clear statement that the author may proceed.

- **Rubber-stamping:** Approving a document without reading it, or without engaging critically with its content. The external behavior looks like sign-off but provides no real review. Usually caused by an unclear review ask, too-large reviewer lists, or a culture where approval is the path of least resistance.

- **Template metastasis:** The gradual growth of a document template through accumulated sections, each added in response to a specific past failure, until the template covers every possible scenario and is so heavy that real decisions no longer fit comfortably inside it. The fix is to cut back to the minimum and move exceptional sections into specialized templates.

- **In-repo (documentation):** Design docs and ADRs stored in the code repository, versioned alongside the code they describe. The preferred location for decisions tightly coupled to a specific service or system. Survives wiki migrations, license changes, and knowledge-base collapses.

- **Documentation theater:** The form of a documentation practice without the substance — docs written to satisfy a requirement rather than to think through a problem, reviews that produce rubber-stamp approvals rather than genuine signal, archives maintained to pass audits rather than to inform decisions.

- **ADR (Architecture Decision Record):** A short, single-purpose record documenting one architecturally significant decision: the context that forced the decision, the options that were considered, the decision made, its status, and the consequences honestly stated. Immutable once accepted; superseded rather than edited when circumstances change.

- **Design doc:** A longer-form written artifact that explores a problem, frames the constraints, analyzes options, and proposes a direction before significant implementation work begins. Wider in scope than an ADR; typically used for features, systems, or changes that affect multiple teams or span significant engineering effort.

- **Stale record:** A doc or ADR that no longer accurately reflects the current state of the system it describes, because the system has changed and the record was not updated or superseded. Stale records are actively harmful — they mislead rather than inform.

- **Supersession:** The practice of closing an outdated ADR as "superseded by ADR-NNN" rather than editing its content. Preserves the historical record of what was decided and why, while making the current authoritative decision findable. Never rewrite a superseded record.

- **Revisit trigger:** A named condition — a date, a metric threshold, a system change, an external event — at which a decision should be deliberately reconsidered. Stated up front in the doc. Prevents the passive doc-reality divergence that accumulates when nobody is watching.

- **Doc-reality divergence:** The gap that develops when systems evolve but their documentation does not. The record describes a design that no longer exists. New engineers trust the record; they're wrong; failures happen. Prevented by supersession, revisit triggers, and a culture that treats outdated records as actionable maintenance work.

---

## Going deeper

**Read:** If you haven't read the prior rungs recently, rung 2 (weight calibration), rung 6 (reviewer asks and inverted pyramid), and rung 8 (honest records over time) are the load-bearing supports for this lesson. Re-reading them with a team practice in mind is different from reading them for personal technique.

**Practice:** Draft your team's practice guide in the artifact format above. Share it as a draft — not as a policy announcement, but as a working document — with two or three colleagues who've felt the pain of missing or unread docs. Let them edit it. The goal is a guide they'd actually follow, not one you'd theoretically approve of.

**For the broken culture:** Pick one symptom from the diagnosis section that matches your team most closely. Propose exactly one change to address it, not three. Implement it for six weeks. Evaluate whether the symptom has improved before adding anything else.

**Bridge to rung 10:** With a functional practice in place — docs being written at the right weight, reviewed with real rigor, kept honest over time — the final question becomes whether a single document can carry every job at once. Rung 10 is the master synthesis: a document that thinks the problem through completely, converges a skeptical senior room that wasn't in the hallway conversations, earns buy-in from dissenters, and holds up to the twelve-month audit when the context has shifted. That is the culmination. It doesn't require a different kind of intelligence than you've already built — it requires composing everything together, under pressure, for a real audience, with real stakes. The practice you've just installed is what makes that possible: without the discipline of the system, the master-level skill is unrepeatable.
