---
tags: [code-review, collaboration, engineering-practice, tools]
---

# Code Review: Tools

> The staff engineer's instrument panel for review — the concrete instruments of the craft (checklists, templates, severity conventions, review dashboards, automation gates) and how to reach for the right one under pressure.

Code review has no compiler and no stack trace, so its "tools" are not CLIs — they are the instruments of a discipline: the conventions, templates, checklists, dashboards, and automation that turn a vague social ritual into a fast, reliable loop. A junior thinks the tool is the *approve button*. A staff engineer knows the real toolkit is everything that makes the conversation cheap to have well: a PR description template that carries intent, a severity vocabulary that stops preferences from masquerading as blockers, a self-review pass that never wastes a reviewer's round-trip, and a wall of automation that deletes whole categories of comment before a human ever types them. This page is the instrument panel. It assumes the vocabulary of [the concepts ladder](./concepts.md) — conversation-not-gate, reviewable PRs, severity labels, targeting security scrutiny where blast radius lives.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **PR description template** | *Why* does this change exist, and where should the reviewer start? | Every PR, authored before requesting review |
| **Self-review pass** | What would waste the reviewer's first round-trip? | Every PR, before you tag a human |
| **Severity vocabulary** (nit / question / suggestion / blocker) | How much does each comment weigh? | Every comment you leave as a reviewer |
| **Correctness checklist** | Does it do what it claims, and nothing it shouldn't? | Reviewing any behavioral change |
| **Security / failure-mode checklist** | How does it break, and who gets hurt? | Any change at a trust boundary or with real blast radius |
| **Stacked / chained PRs** | How do I make a big change reviewable at all? | A feature too large to review in one sitting |
| **Design PR / RFC** | Will a reviewer reject the *premise* after I build it? | Expensive-to-build, contested-direction work |
| **Linters + formatters** | Is this a comment a machine should make instead? | Configured once; runs on every PR forever |
| **CI gates** | Does it build and pass tests before a human vouches for it? | Configured once; blocks merge automatically |
| **CODEOWNERS / ownership rules** | Who are the right eyes for this change? | Configured once; routes review automatically |
| **Review dashboard / metrics** | Where is the review loop stalling, and who's the bottleneck? | Reading team health, not a single PR |
| **The escalate-to-call move** | Has async failed for this thread? | A thread past ~4 round-trips or a design judgment call |

---

## Core tools, deeply

### The PR description template

**What it is.** A short, fixed shape the author fills before requesting review: the problem, the approach, what was deliberately left out, a linked ticket, and a "start here" pointer at the risky part.

**How a staff engineer actually uses it.** Not as a form to satisfy, but as the *routing layer for the reviewer's attention*. The diff already shows what changed; the description exists to carry the one thing the diff cannot — intent. The staff move is to write the description *for the specific reviewer's next fifteen minutes*: "the tricky part is the retry backoff in `client.ts`; I'm unsure the jitter is right — everything else is mechanical." That single sentence spends the reviewer's scrutiny where it pays and lets them skim the rest with a clear conscience. A staff author also writes the "what I left out" line honestly, because unstated omissions are what turn a clean review into a three-round argument about scope.

**One power move.** Put a "what I *didn't* do and why" section in every non-trivial PR. It pre-empts the entire class of "why didn't you also fix…" comments, converts scope creep into a recorded decision, and signals that the omission was a choice, not an oversight.

**Blind spot.** A description cannot tell you whether the code is *correct* — a beautifully-argued description can wrap a broken change, and a persuasive "why" can lull a reviewer into skimming the "what." The template routes attention; it does not verify anything.

### The self-review pass

**What it is.** Reading your own diff in the same web interface the reviewer will use, before you request anyone.

**How a staff engineer actually uses it.** They read the diff as a hostile stranger who has never seen the branch — because the reviewer *is* that stranger. This single habit catches the leftover debug print, the commented-out experiment, the accidentally-staged file, the unresolved TODO, and — more valuably — the places where the change is confusing, which is the cheapest possible moment to add a clarifying comment or restructure. The staff engineer treats every defect the self-review catches as one they *didn't* spend a reviewer's round-trip on. Ownership of the reviewer's time is the whole point.

**One power move.** Leave *author comments on your own diff* during self-review — inline notes on the two or three lines a reviewer will pause at ("this cast is safe because the caller validates upstream"). You answer the reviewer's question before they ask it, collapsing a would-be round-trip into a read.

**Blind spot.** You cannot un-know your own intent. Self-review is blind to the assumption you never questioned — the input you never imagined being null because in your head it never is. It catches noise and confusion reliably; it catches your own blind logic rarely. That's exactly the gap a second reviewer exists to fill.

### The severity vocabulary

**What it is.** An explicit label on every comment — **nit** (take or leave), **question** (I genuinely don't understand), **suggestion** (a better idea, not a demand), **blocker** (must change before merge, and here's why).

**How a staff engineer actually uses it.** As the tool that keeps their *preferences from spending the author's trust*. Without labels, an author either treats every comment as mandatory (slow, resentful) or every comment as optional (and misses the real bug). The staff reviewer labels ruthlessly, batches the nits ("all nits below, none blocking"), and never lets a genuine blocker drown in a stack of whitespace comments. Critically, they attach a *reason* to every blocker — an unjustified blocker is just an order, and orders train authors to stop reasoning.

**One power move.** Lead the review with a one-line verdict summary: "Two blockers (the auth check and the unbounded query), rest is nits — approving once those two land." The author immediately knows the exact distance to merge, and the round-trips collapse.

**Blind spot.** The label is self-assigned, so it's only as honest as the reviewer. A reviewer who marks a personal style preference as a "blocker" has weaponized the vocabulary, not used it. The tool makes weight *explicit*; it cannot make your calibration *correct* — that's the judgment of [Rung 5](./lessons/L05-reviewing-for-design.md).

### The correctness and security checklists

**What they are.** Two mental (or written) lists you run against a diff. Correctness: does it do what the description claims and only that — trace the main execution path, probe the boundaries (empty / null / max / concurrent / hostile), confirm the tests would actually fail if the code were wrong. Security/failure-mode: untrusted input into a query/shell/template/path, missing authorization, a secret about to be committed, sensitive data logged, half-completed writes, non-idempotent retries, unbounded input, races.

**How a staff engineer actually uses them.** Not as a rote sweep applied uniformly, but as *targeted* instruments. The staff skill is knowing which checklist a change even deserves — a copy tweak gets a glance; a change on the public signup path gets the full adversarial pass. They weigh blast radius explicitly before deciding how hard to look: how many users, exploitable or merely stumble-into-able, reversible or not. They read tests for whether they'd *fail on wrong code*, not for whether they exist.

**One power move.** Review at the *trust boundary*, not the diff order. Follow the data from outside-the-system inward and stop wherever untrusted data crosses into a privileged operation — that crossing is where most real vulnerabilities and most real correctness bugs live, and it's rarely where the diff's biggest hunk is.

**Blind spot.** A checklist enumerates the failure families you already know. It is structurally blind to the novel failure mode nobody has named yet, and it can lull you into a false "all boxes ticked" confidence on a change whose real risk was never on any list. Checklists raise the floor; they don't cap the ceiling.

### Stacked PRs, design PRs, and the automation wall

**What they are.** Structural instruments. *Stacked/chained PRs* decompose a big feature into a sequence of independently-reviewable, independently-shippable changes. *Design PRs / RFCs* get architectural agreement before days of code exist. The *automation wall* — formatters, linters, CI gates, CODEOWNERS — deletes entire categories of human comment.

**How a staff engineer actually uses them.** They decide reviewability *before writing code* (the [Rung 9](./lessons/L09-shaping-reviewable-work.md) insight): carve the work so each PR has one job and a reviewer can hold it entirely in their head. They split mechanical changes (a 200-file rename) from behavioral ones so the behavior gets reviewed for real instead of skimmed past the noise. And they send the cheap design sketch *first* when the direction is contestable — because the worst review outcome is a correct, well-tested, beautifully-described PR whose premise the reviewer rejects after the work is done. On automation: they treat every class of comment a machine can make as a class of comment that must never again consume human attention.

**One power move.** Make thorough review the *path of least resistance*. A reviewer facing a small, clear, well-sequenced change reviews it well; the same reviewer facing your 2,000-line surprise rubber-stamps it and you both pretend that was review. Shrinking the diff is the highest-leverage quality tool you own.

**Blind spot.** Automation only catches the mechanical. A green CI run and a clean linter say nothing about whether the design is right or the logic sound — and their very greenness can manufacture false confidence that lets a subtle behavioral bug sail through under a wall of passing checks.

---

## Choosing under pressure

**"This PR is huge and I have twenty minutes."** Don't skim it evenly — that produces a rubber stamp wearing a reviewer's name. Reach for the *scope* tool: ask the author to split it, or explicitly review only the highest-blast-radius slice and say so out loud ("I reviewed the auth path thoroughly; the UI changes I skimmed — someone should look at those"). An honest partial review beats a dishonest whole one.

**"It's on the critical path and time-sensitive."** Reach for the correctness and security checklists *first*, design last. A correct, reversible, time-sensitive change should not be held hostage to an architecture debate — mark the design concern non-blocking, file a ticket, and let it merge. Blocking working code on your preferred abstraction is the most common way good reviewers become the bottleneck.

**"I keep going back and forth with the author in comments."** After roughly four round-trips, stop typing and reach for the escalate-to-call tool. When two people are talking past each other, or the disagreement is really a design judgment that needs interactive reasoning, the comment box is the wrong instrument — and the staff move is to write the *outcome* back into the PR afterward so the decision is recorded for the next reader.

**"This touches auth / payments / user data."** Reach straight for the security and failure-mode checklist and slow down deliberately. This is where targeting matters most: spend the rigor here that you'd never spend on a copy tweak, and put an explicit blast-radius line on your worst finding so its severity is legible.

---

## Setup that pays rent

The staff move is that *the incident is not the time to add logging*, and the review equivalent is that the stalled, miserable review loop is not the time to invent the norms. You configure the instruments before you need them.

- **Write the norms down before you need to invoke them.** What blocks merge versus what's advisory, the expected response-time window, the severity convention itself, which changes get heavy versus light review, who must approve what. Culture that lives only in senior heads dies with turnover and confuses every new hire. A written standard turns a hundred individual judgment calls into a shared reflex.
- **Stand up the automation wall once.** Auto-formatter and linter so no human ever comments on style again. CI gates so no one can approve code that doesn't build or pass tests. Ownership rules (CODEOWNERS-style) so the right experts are pulled into the right changes without anyone remembering to. Every one of these deletes a recurring class of friction permanently.
- **Adopt the severity vocabulary as a team, not privately.** A convention only compresses reviews when *both* sides read the labels the same way. Agree on the words before the heated PR, not during it.
- **Agree the response-time expectation up front.** "Reviews get a full pass within one business day" is worth more written and shared than any individual's good intentions, because it converts a silent, resentful wait into a legible contract.
- **Instrument the loop before you diagnose it.** Have a way to see time-to-first-review, time-to-merge, and PR size *before* the loop feels slow — you can't corner a bottleneck you can't measure. See [debug.md](./debug.md) for reading those signals.

---

## See also

- [Debugging at Staff Level](./debug.md) — diagnosing when the review practice itself is going wrong
- [Concepts ladder](./concepts.md) — the ten-rung route up, both sides of the table
- [Rubric](./rubric.md) — rate yourself 1–10 on each rung
- [../staff-level-thinking/_index.md](../staff-level-thinking/_index.md) — the judgment these instruments serve
- [../engineering-communication/_index.md](../engineering-communication/_index.md) — the written-word skill review runs on
- [../git-workflow/_index.md](../git-workflow/_index.md) — the branch and PR mechanics underneath
