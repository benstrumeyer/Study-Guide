# L10 — Building Durable Maps and Teaching the Method

> **The master's move**: Turn every cold landing into a permanent asset — a code-linked map that outlasts your memory and a teaching summary that multiplies your skill across your whole team.

**Tier:** Master  ·  **Lesson handle:** A durable code-linked map (architecture / how-a-request-flows / where-things-live) plus a one-page teaching summary of the full cold-reading method that a junior engineer could follow under deadline pressure.

---

## Intuition

Imagine two explorers. The first crosses an unmapped continent, navigates brilliantly, reaches the destination, and comes home. The second does the same journey — but on the way back she draws the chart: coastlines, river crossings, the pass through the mountain range that looks impassable from below, the swamp disguised as solid ground. Every expedition after hers is shorter, cheaper, and less terrifying. She didn't just complete a journey. She made future journeys unnecessary as expeditions.

That is the first mastery: when you land cold in a codebase and find your way, you write the chart.

Now imagine a third figure: the city planner. She never has to draw a map of the city because she laid out the streets. Parallel avenues, numbered blocks, landmarks on corners, districts named for what happens in them. Visitors still need a map for their first hour, but they stop needing it quickly, because the city's structure *is* the map. Turn left at Commerce Street and you are in commerce. Cross the river and you are in the warehouse district. The layout encodes the knowledge. She didn't document a system — she made the system legible.

That is the second mastery: shaping code so future cold readers spend an afternoon orienting instead of a week, because the directory structure mirrors the domain, module boundaries are named and described, and the decisions that would otherwise force someone into git archaeology are sitting in short prose files next to the code.

Rung 10 is both masteries at once. You record the map worth keeping. You improve the terrain so the next map is simpler. And you teach the full method — the whole nine-rung sequence from "I have no idea what this codebase does" to "I know exactly where to make this change and why" — so that your team can navigate any system under pressure, not just the ones you've already charted.

The ladder closes here. Cold reading stops being a feat you perform and becomes a method you propagate.

---

## What's actually happening

### Capture the map worth keeping

After a cold landing that works — you found your insertion point, you understand how a request flows, you know where things live — you are sitting on knowledge that will evaporate. Not slowly. Fast. Within two weeks most of it is gone. Within a month you'd need to re-orient. The map is in your working memory right now, while you are closest to the code and most accurate about it. This is the moment to write it down.

The map worth keeping has three parts.

**The architecture overview** describes the system's major pieces and how they fit: what the top-level directories are for, how many moving processes or services exist, where the main datastore sits, what external dependencies matter, and how the whole thing is invoked. It is not a complete description of every module. It is the coarse map — the thing you wish had existed before you started. Two to four paragraphs and a simple ASCII diagram or bulleted list of components is usually enough. The test: could a new engineer read this in ten minutes and know roughly where to start for any task?

**The how-a-request-flows walkthrough** follows one representative request from the entry point to storage and back. Not an abstract description of layers — a concrete walk: "a POST to `/api/orders` enters at `src/routes/orders.ts` line 42, is validated by `OrderSchema` in `src/schemas/order.ts`, handed to `OrderService.create` in `src/services/order.ts`, which calls `OrderRepository.insert` in `src/data/repositories/order.ts`, which writes to the `orders` table via the ORM." File names. Function names. Real paths. This walkthrough is the most valuable thing you can write, because it is the thing every future reader does manually and inefficiently on their own.

**The where-things-live guide** is a directory-level annotation: what each major directory or package is for, what naming conventions mean, where configuration lives, where tests live, what the generated directories are and why you should not read them as source. Think of it as the legend for the map. It takes maybe thirty minutes to write once you already know the answer.

Beyond those three, two more artifacts compound the value:

**Module-ownership notes** record which team or individual owns which part of the codebase. This is not about blame — it is about routing. When you need to change something in the payments module and you don't know the conventions there, you want to know who to ask. When a module is actively changing, you want to know who is watching it. These notes age quickly and should be kept light: a table or a few bullets, not a formal org chart.

**Onboarding documentation** is the document that points a newcomer at the real entry points — not the theoretical ones in an old README, the actual ones — and tells them how to get the system running and what the first meaningful task looks like. This is a different document from the architecture overview. The overview answers "how does this system work." The onboarding doc answers "what do I do on day one."

All of this should exist in the repository, in a `docs/` directory or alongside the relevant modules, checked in as code. Not in a wiki that no one remembers to update. Not in a Confluence page disconnected from the repo. In the repo, linked from the README, treated as part of the codebase.

### Keep maps honest

A map that lies is worse than no map. This sounds extreme until you have spent two hours chasing a flow described in a README that was last updated eighteen months ago and describes a system that no longer exists. The old map didn't just fail to help — it actively sent you in the wrong direction. You would have been better off with nothing.

The mechanism that makes maps lie is drift. Code changes; documentation doesn't. This is not laziness or negligence — it is the natural entropy of any system where code and its description are maintained separately, with no forcing function connecting them. Every refactor that renames a file, every service extraction that moves a function, every schema migration that adds a column — each of these is a small step toward a map that no longer matches the territory.

The defenses against drift are practical and unglamorous:

**Link to code.** Don't write "the order creation handler." Write "the order creation handler (`src/routes/orders.ts`, `OrdersRouter.post('/orders', ...)`)." When the file moves or the function is renamed, the link breaks visibly. A broken link is a signal. An abstract reference silently survives the change and silently lies.

**Name specific functions.** "The service layer validates inputs" is a claim about architecture that can survive any number of refactors without being updated. "`OrderService.create` validates the order schema before persisting" is a claim about a specific function. When `OrderService.create` changes its behavior, you have a specific target to update.

**Own the document.** Someone needs to be responsible for each piece of documentation. A document with no owner has no one who notices when it drifts. Ownership doesn't mean that person writes all updates — it means they do a lightweight review on every significant change to the area the document describes.

**Treat docs updates as part of the change.** When you change how a request flows, the how-a-request-flows walkthrough is part of the change. Update it in the same PR. Review it like code. Make drift visible the moment it would occur.

The lesson from Rung 7 — tests as executable documentation — applies here exactly. The reason tests are the most trustworthy form of documentation is that they fail when they lie. Prose docs don't fail. The best countermeasure is making divergence visible and immediately costly: linked to real paths, owned by real people, updated in the same breath as the code.

### Shape the codebase for legibility

This is the highest-leverage move on the ladder, and the least glamorous to explain, because it is almost entirely about discipline applied over time.

A legible codebase is one where the directory structure, the module names, the function names, and the layering communicate the domain. A new reader can walk into `src/billing/invoices/InvoiceService.ts` and have a reasonable expectation of what they'll find before they open it. The call graph, when sketched, looks like the domain: `OrderService` calls `PaymentService` calls `PaymentGatewayClient`. The layers don't leak into each other. The names are domain names, not implementation names.

An illegible codebase is one where the structure reflects accidents of growth: the first engineer put everything in `utils/`, the second added `helpers/`, the third added `common/`, and now there are three directories that might contain the thing you're looking for and one directory called `misc/`. Function names are technical descriptions (`processData`, `handleRequest`, `doTheThing`) rather than domain descriptions (`calculateInvoiceTotals`, `authorizePayment`, `scheduleDelivery`). Layers leak: the HTTP handler knows about database connection strings, the service layer constructs raw SQL. The call graph, when sketched, looks like a ball of string.

The practical moves:

**Clear directory structure.** Each directory should have a name that tells you what belongs in it and — equally important — what does not. If you have a directory named `services/`, it should contain services and only services. If it contains utilities, schemas, and two unrelated scripts, rename or reorganize. The goal is: when a reader asks "where would X be?", the directory structure gives a confident answer.

**Module-boundary READMEs.** A short `README.md` at the root of each significant module or package — a few sentences on what the module does, what it does not do (the boundary), what its main entry points are, and what it depends on. This is not a comprehensive description of every function. It is the orientation that turns "I'm reading this module cold" into a one-minute task. The README for `src/billing/` should tell you what billing means in this system, what the public interface is, and whether it talks to external services. A reader can scan three READMEs in ten minutes and know roughly where they are.

**ADRs.** Architecture decision records are short documents (one to two pages) capturing a decision, the context that made it hard, the options considered, and the rationale for the choice. They are not specs. They are not changelogs. They are the answer to "why is it done this way?" — the question that currently requires a git blame → commit → PR → four-year-old Slack thread that is no longer searchable chain to answer. ADRs sit in `docs/decisions/` or `adr/`, numbered sequentially, never edited after the decision is made (a superseding decision gets a new ADR). The discipline is writing them at the moment of decision, not retroactively. A new engineer can read ten ADRs and understand the architectural history of a system in an afternoon, compared to the days or weeks of git archaeology that produce incomplete and uncertain answers.

**Code organized so the call graph mirrors the domain.** This is harder to prescribe than directory structure because it is about the shape of abstractions, not just the shape of files. The guidance is concrete: when you name a function, use the domain term for what it does, not the mechanical description of how it does it. When you extract a service, name it for the domain concept it owns. When you choose what a module depends on, ask whether that dependency would make sense to someone who understands the domain but not the implementation. If the answer is no, the dependency is leaking implementation details upward.

None of this is perfectionism. You are not redesigning the system. You are applying small, consistent discipline to the places you touch: rename the function you're modifying if its name is misleading, add the module README when you've just learned enough to write it, write the ADR for the decision you're making right now. Legibility compounds. A codebase that is fifteen percent better each time someone lands in it is materially better within a year.

### Propagate the method

The most durable investment in cold-reading is not a map, not a legible directory structure, and not a set of ADRs. It is a team of engineers who can navigate any unfamiliar system quickly, under pressure, without you present.

Teaching the method is not the same as documenting it. Documentation is a static artifact. Teaching is a dynamic transfer of on-demand behavior. The junior who can recite the nine-rung sequence but freezes at the keyboard when they land in an unfamiliar repo has received vocabulary, not skill. The junior who has been watched and coached through two or three cold landings — where you sat alongside them, named what they were doing and why, asked what they expected to find before they searched, debriefed what the signal told them — has skill.

The teaching one-pager is a scaffolding tool, not a substitute for that experience. Its job is to give the learner a sequence to follow before the experience ingrains the instinct. Think of it as a checklist for a pilot who knows how to fly but hasn't yet internalized the pre-flight routine: not the knowledge, but the order.

What the teaching one-pager must do:

It must capture the full sequence as a series of specific, executable steps: not "understand the architecture" (untestable) but "read the README and the package manifest's scripts section; draw a box for each major directory; identify the entry points; write down your first question before you search for anything." Each step should be something the learner can do right now, not something that requires prior knowledge of the specific codebase.

It must distinguish the tool for each question: when to use content search (you have a user-visible string or a literal value), when to use symbol search (you have a name and want its declaration), when to use git blame (you need to know why), when to use the test suite (you need to know the contract or you want to verify you've found the right spot).

It must name the two failure modes explicitly: reading too broadly (trying to understand everything before acting) and reading too narrowly (jumping straight to code before knowing what question you're answering). The method is the corridor between those two failure modes.

It must close with the handoff: after you've found the insertion point and understood the blast radius, write the pre-implementation claim before you change a line. What file, what function, what you're adding, why, what you're not touching, and what you're still uncertain about. Commit that claim to the PR description. This is the discipline that turns individual understanding into reviewable, transferable knowledge.

Watch a junior use the one-pager. Not read it — use it. The gaps between the written procedure and the actual behavior are your teaching data. Where they hesitate, the document is incomplete. Where they skip a step, it isn't concrete enough. Where they get the right answer but don't know why, you need to add the "because" that makes the step memorable.

### Recognition

The frame that closes the ladder:

A master navigator in an unmapped territory is impressive. A master cartographer who maps it so the next ten navigators don't need those skills is more valuable. A master city planner who lays out streets so the first twenty minutes of any visit are self-explanatory is more valuable still.

The spectrum this lesson lives on: at one end, tribal knowledge — every new engineer re-discovers the same things, cold landings take a week for everyone, the knowledge walks out the door when engineers leave. At the other end, domain-mirroring structure plus living documentation plus a team that has internalized the method — cold landings take an afternoon, knowledge compounds in the codebase, and the system becomes progressively easier to navigate as it grows.

The individual feat of reading a codebase cold quickly is useful. Building the systems and teams where cold reading is a short walk is lasting.

---

## The workflow (copy this)

Follow these steps immediately after a cold landing that has gone well — meaning you've found your insertion point and understand the flow:

**1. Write the map while it's hot.**
You have thirty minutes after a successful cold landing where your understanding is most accurate and most complete. Use them. Open a file: `docs/architecture.md` if it doesn't exist, or update the existing one. Write the three parts: architecture overview (what pieces exist and how they fit), how-a-request-flows walkthrough (concrete file names and function names following one representative request end to end), where-things-live guide (directory annotations and naming conventions). Don't aim for perfection. Aim for the document you wish had existed when you started.

**2. Link every claim to code.**
Go through what you've written. Every claim about how the system works should be anchored to a file and, where possible, a function. "Requests enter at `src/server.ts` via `createExpressApp()`" not "Requests enter the server module." This takes fifteen extra minutes. It makes the document a maintenance target rather than a ghost.

**3. Capture decisions as ADRs.**
If your exploration surfaced a surprising architectural choice — a library selection that seemed odd until you understood the constraint, a layering decision that looked wrong until you read the commit that introduced it, a pattern that appears everywhere but isn't explained — write an ADR. One to two pages: what the decision is, what drove it, what the alternatives were, why this one. File it as `docs/decisions/NNN-short-title.md`. Link to it from the architecture overview.

**4. Improve naming and READMEs where you touched.**
In the modules you modified, look at two things: are the function names domain names or implementation names? Does a `README.md` exist at the module root? If a function you called has a misleading name and you now know what it actually does, rename it in your PR. If the module has no README and you now know enough to write one, write it — three to five sentences. This is the compounding step. Every engineer who touches an area and leaves it slightly more legible multiplies the investment.

**5. Write the teaching one-pager.**
If you are onboarding others into this codebase, or if you anticipate it: write the one-page method summary. The full sequence (question → map → search → trace → graph → data → tests → history → insertion point) as concrete steps. Name the tool for each question. Name the two failure modes. End with the pre-implementation claim template. Keep it to one page so it stays usable.

**6. Verify a newcomer can follow it.**
Give the architecture document and the teaching one-pager to someone who hasn't seen this codebase. Ask them to find a specific thing — not a thing you guided them to, a real task. Sit beside them and watch without helping. The places they get stuck are the places your map is wrong or incomplete. Revise. This is the iteration that separates a document written for yourself from a document that actually transfers knowledge.

---

## Produce the artifact

Two artifacts. Both go in the repository.

```markdown
# [System Name] — Architecture Overview
_Last updated: YYYY-MM-DD. Owner: [name or team]. Links verified against commit [short SHA]._

## What this system does
[Two to three sentences on the domain purpose. Not the technical description — the domain description.]

## Major components
- **[Component A]** (`path/to/component-a/`) — [one sentence on what it does and what it owns]
- **[Component B]** (`path/to/component-b/`) — [one sentence]
- **[Component C]** (`path/to/component-c/`) — [one sentence]
[Add as many as exist; trim to the ones that matter for orientation]

## How a request flows (representative path)
1. Request enters at `[file]`, function `[FunctionName]`, line ~[N]
2. [File] calls `[OtherFile].[FunctionName]` which [does what in one clause]
3. [Continue hop by hop, naming files and functions, until storage]
4. Response returns via [path]

## Where things live
| Directory | Purpose | What doesn't belong here |
|---|---|---|
| `src/routes/` | HTTP route handlers — parameter extraction and response shaping only | Business logic |
| `src/services/` | Domain logic — the verbs of the system | HTTP details, raw SQL |
| `src/data/` | Data access — all storage reads and writes | Business rules |
| `src/schemas/` | Data shapes and validation | [anything else] |
| `docs/` | Architecture and decisions | Code |
| `tests/` | All test files | Source files |
[Add/remove rows to match the actual structure]

## External dependencies worth knowing
- **[Service or library]**: [one sentence on what it's for and any notable constraint]

## ADRs
- [ADR 001](docs/decisions/001-title.md) — [one sentence on the decision]
- [ADR 002](docs/decisions/002-title.md) — [one sentence]
```

---

```markdown
# Reading a Codebase Cold — Method Summary
_One page. For use under deadline. Read once; follow the steps._

## The failure modes to avoid
- **Too broad**: trying to understand everything before acting. You'll never start.
- **Too narrow**: opening source files before you have a question. You'll read forever.
The method is the corridor between these.

## The sequence

### 1. Name your question first
Before opening any file, write down the specific question you are trying to answer.
"Where does invoice generation happen?" is a question. "Understand the system" is not.

### 2. Read the map the repo gives you (10–20 min)
- Read README and any docs/ files
- Read the package manifest's scripts section (how to build, test, run)
- Sketch a box per top-level directory; annotate what you think each does
- Identify the entry points (main, server bootstrap, CLI commands, queue subscribers)
- Note what to ignore: generated directories, vendored deps, test fixtures

### 3. Search toward your question
- Have a user-visible string or literal? → content search (ripgrep)
- Have a symbol name? → go-to-definition or symbol search (LSP / IDE)
- Know the shape but not the literal? → regex search
- Have a user-facing behavior? → find the string in the UI, search for it in code

### 4. Trace one path inward
- Start at the entry point closest to your question
- Follow the load-bearing call one hop at a time
- Don't descend into a call until you know it's the one you need
- Stop when you've answered the question; don't read for completeness

### 5. Sketch the call graph
- Externalize who calls whom as a diagram or bulleted list
- Identify which layer each function lives in (transport / service / data)
- Read the contract from the signature before reading the body

### 6. Follow the data
- Trace your key value from creation to persistence to consumption
- Ask: if this field changes, what breaks? (find-references on the field name)
- Check the schema for the stored shape

### 7. Read the tests as documentation
- Find the test file for the module you're in
- Read describe-block and test names before reading test bodies
- Run a targeted test and break the code to confirm you've found the right spot

### 8. Mine git history for why
- `git blame [file]` → commit → PR → ticket for the line you're suspicious about
- `git log -S"[string]" -- [path]` to find where a behavior was introduced
- Read the PR description; that's where the constraint lives

### 9. Triangulate the insertion point
- Combine signals: search result + trace + data-flow + test + history
- Confirm with a second signal before committing to a location
- Assess blast radius: find-references on everything you'd change

### 10. Write the pre-implementation claim
Before changing a line, write:
- The file and function where the change goes
- Why this is the right place
- What adjacent code you are deliberately not touching
- What you are still uncertain about

Commit this claim to the PR description.

---

## Tool quick reference
| Question | Tool |
|---|---|
| Where is this string used? | ripgrep / content search |
| Where is this function defined? | go-to-definition (LSP) |
| What calls this function? | find-references (LSP) |
| Where was this introduced? | git log -S / pickaxe |
| Why was this decision made? | git blame → commit → PR |
| What does this function promise? | test suite for the module |
| Is this the right spot? | run the test, break the code, watch it fail |
```

---

## Pitfalls

**Pitfall 1: The map that rots immediately**
You write a beautiful architecture overview, check it in, and never touch it again. Six months later it describes a system that no longer exists. Every module it mentions has been renamed; the service it says is a monolith is now three services. A new engineer reads it and spends two days oriented to the wrong map.
The tell: the document mentions file names or function names that no longer exist in the repo, or describes a flow that doesn't match what a search reveals.
Fix: link every claim to a specific file and function at write time. Set a calendar reminder to review linked documentation whenever a major refactor is merged. Treat a broken link in documentation the same way you'd treat a failing test: it is a signal that requires action, not a cosmetic problem.

**Pitfall 2: Documenting aspiration, not reality**
The architecture overview describes the clean layering the team intended to build: handlers that only do HTTP, services that only do business logic, repositories that only do data access. The actual code has none of this. Services directly query the database. Handlers contain business rules. But the document confidently describes the ideal.
The tell: a new engineer following the map can't find things where the map says they should be, or finds things the map doesn't account for.
Fix: document what the code does, not what it should do. If the aspiration is worth capturing, write it in a separate ADR explaining the intended direction and the current state of migration. Never present the target as the current reality.

**Pitfall 3: Over-documenting trivia while the architecture stays unwritten**
Every utility function has an inline comment. Every type has a JSDoc block. Every configuration option has a three-sentence explanation. The README describes every command-line flag. But there is no document anywhere that tells you how a request flows from entry point to storage, or what the major components are, or where to look for billing logic. You have excellent micro-level documentation and no macro-level map.
The tell: you can find the behavior of any individual function in thirty seconds, but answering "where does payment processing happen?" requires an hour of exploration.
Fix: write the macro-level map first, before micro-level documentation. The architecture overview, the request-flow walkthrough, and the where-things-live guide are worth more than any number of inline comments. Inline comments explain the how; the map explains the where.

**Pitfall 4: ADRs no one can find**
You write careful ADRs capturing three important architectural decisions. You put them in `docs/decisions/`. You don't mention them in the README, don't link to them from the architecture overview, don't reference them in the modules they affect. New engineers re-discover the same questions and solve them differently, inconsistently, without knowing the decisions were already made.
The tell: you find ADRs deep in a docs directory that bear no relationship to the code they were written about, and no code links back to them.
Fix: link from the architecture overview to the ADR index. Link from the relevant module's README to the ADR that explains the decision governing that module. Reference ADRs in PR descriptions when a change relates to a documented decision. Make ADRs discoverable at multiple entry points, not just from their own directory.

**Pitfall 5: Teaching vocabulary instead of on-demand behavior**
You walk a junior through the method verbally. They can recite the sequence. They understand what "triangulation" means and can explain the difference between content search and symbol search. Then they sit down in front of an unfamiliar codebase and freeze. They know the words; they don't have the reflex.
The tell: the junior can describe the method accurately but hesitates at each step when actually applying it, or applies steps in the wrong order, or abandons the method when the first search returns too many results.
Fix: teaching the method means watching someone do it. Sit alongside a junior during their first two cold landings. Before they search, ask: "What question are you trying to answer?" Before they trace a call, ask: "What do you expect to find?" After they land on a spot, ask: "What's the second signal that confirms this?" The debrief is the lesson. The one-pager is the pre-read.

**Pitfall 6: Gold-plating structure on code nobody else reads**
You spend two days reorganizing a module that only you maintain, adding module READMEs, renaming functions, writing ADRs for decisions you made alone. The module is now beautifully legible. It is also a script runner that nobody else will ever open.
The tell: the documentation investment is proportional to your own aesthetic satisfaction rather than proportional to the number of future readers and the cost of disorientation.
Fix: calibrate documentation to expected traffic. The core domain model, the entry points, the service layer — these get the full treatment. The one-off migration script, the personal utility, the prototype that may never ship — leave those alone. The question is not "could this be documented?" but "how much does disorientation in this area cost the team?"

---

## Terms used

- **Architecture overview** — a durable document describing a system's major components and how they fit together, written to give a new engineer a coarse map before they open any source file.

- **ADR (architecture decision record)** — a short document capturing a significant decision: the context that made it hard, the alternatives considered, and the rationale for the choice. Filed once, never edited; a superseding decision gets a new ADR.

- **Module README** — brief orientation prose placed at a module's root directory, describing what the module owns, what its boundary is, what its main entry points are, and what it depends on.

- **Onboarding doc** — documentation that points a newcomer at the actual entry points of a system, explains how to get it running, and describes what a first meaningful task looks like. Distinct from an architecture overview, which is conceptual; an onboarding doc is operational.

- **Tribal knowledge** — understanding that exists only in people's heads: the rationale for an architectural choice, the history of a module, the constraint that explains an odd convention. When those people leave, the knowledge leaves with them.

- **Legibility** — the property of a codebase being easy for a newcomer to orient in and navigate: the structure communicates the domain, names are domain names, layers don't leak, and cold reading takes hours rather than days.

- **Code-linked documentation** — documentation tied to specific files and functions, naming them explicitly, so that when code drifts the documentation visibly breaks rather than silently lying.

- **Domain-mirroring structure** — organizing code so that the directory layout, module names, and call graph reflect the problem domain rather than the accidents of the codebase's growth. A reader who understands the domain should be able to predict where to find things.

- **Drift** — the gradual divergence of documentation from the code it describes, caused by code changing while documentation stays static. Drift makes documentation a liability rather than an asset.

- **Runbook** — operational documentation for running or recovering a system: how to deploy, how to roll back, what to do when a specific alarm fires, what commands to run in a degraded state. Distinct from architectural documentation, which is conceptual; a runbook is for people responding to events.

---

## Going deeper

**Read:** Look at the `docs/` directories of large, well-maintained open-source projects. The Go standard library, Kubernetes, PostgreSQL, and SQLite all have different documentation philosophies worth examining. Notice what they explain at the architecture level versus what they leave for readers to discover from code. Notice what decisions are explained and what are simply exhibited. Notice how the directory structure alone communicates domain structure (or doesn't).

**Practice:** After your next cold landing — even in a codebase you visit briefly — write the three-part map. Give yourself a time limit: thirty minutes total. At the end of the month, read back what you wrote. Ask: does it still match the code? Where did it drift? What would you write differently knowing what you know now? The discipline of writing the map is a skill that improves with practice separately from the skill of reading the codebase.

**Practice:** Onboard the next junior engineer using only the documentation you've written, without explaining anything verbally. Sit beside them. Don't help. Watch where they get stuck. Those are the gaps in your map. Fix them.

**Bridge — the ladder closes:** There is no Rung 11. The master move is not a new technique; it is the recognition that the goal was never to be fast at cold reading. The goal was to make cold reading unnecessary — to work on teams and in codebases where orientation takes an afternoon, where the question "why is it done this way?" has a written answer, where a junior following a one-page checklist finds their insertion point without needing you. Every technique in the ladder exists to recover information that legibility would have made free. Building legible systems and legible people is the work the ladder was pointing at all along.
