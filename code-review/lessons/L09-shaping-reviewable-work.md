# Shaping Reviewable Work Before the First Line

> **Reviewability is decided before any code exists**: the most reviewable PR isn't the one you cleaned up afterward — it's the one planned to be small from the start.

**Tier:** Expert  ·  **Lesson handle:** A pre-code review plan for a multi-day feature: the decomposition into independently-shippable PRs (each one's single job), the mechanical changes split out, and whether/what early design PR or RFC locks the approach.

---

## Intuition

Imagine a butcher receiving a full side of beef. They don't cook the whole thing at once and then try to figure out how to serve it. They break it down first — separating roasts from ribs from brisket from short loin — because the cuts were determined before the heat was applied. Once you cook a side of beef whole, your options collapse. You're committed to the shape of it.

The same thing happens to software features. Most engineers treat decomposition as something that happens after the code is written — you do your work, ship a branch, and then maybe split it up if someone complains it's too big. But that reverses the order. By the time your two-week branch lands in a pull request, you've already cooked the whole side of beef. The cuts are still theoretically possible, but every one of them is now painful. You're untangling shared state, splitting commits that interleaved mechanical and behavioral changes, and asking a reviewer to mentally simulate what a smaller PR would have looked like. It rarely goes well. The reviewer rubber-stamps it, you both pretend that was review, and the defects that a focused four-hour review would have caught sail into production.

The butcher's approach — carving before cooking — is what expert-level authorship looks like. It's not about being precious or process-obsessed. It's about recognizing that the structure of your work determines the quality of the feedback you'll receive on it. A reviewer who can hold the entire change in their head will catch things that a reviewer swimming through a thousand-line diff will miss every single time. The cognitive load of review is non-negotiable. You either distribute it across several well-scoped PRs, or you concentrate it in one massive one and watch the quality of review crater.

This lesson is about the decisions you make before you write a single line of code. It's about treating your plan as a communication artifact — a thing designed to make reviewing cheap, and therefore to make thorough review the path of least resistance rather than an act of heroism.

---

## What's actually happening

### The cognitive economics of review

Code review is an act of mental simulation. A reviewer reads your diff and builds a model of the system before and after your change — what it does, what it no longer does, what could break, what edge cases weren't handled. The cost of that simulation scales roughly with the surface area of the change. A PR that touches three files in a coherent way is cheap to simulate. A PR that touches forty files across six subsystems is extremely expensive, and the mental model the reviewer builds is correspondingly shallower and less reliable.

This isn't a character flaw in reviewers — it's a fundamental constraint of working memory. Even excellent engineers reviewing in good faith will miss things in large, sprawling diffs. The defect-detection rate per line of code reviewed drops noticeably as diff size increases. This is well-established enough that most engineering cultures have developed informal norms around it ("keep PRs under 400 lines"), but the underlying insight goes deeper than a line count. The real question is not how many lines changed, but whether a human being can build an accurate model of the change in a reasonable amount of time.

Expert authors understand this and treat "cheap to review" as a design goal, not a courtesy.

### Decomposing a feature into independently-shippable slices

The first and most important planning move is decomposing a large feature into a sequence of independently-shippable changes. The key word is "independently" — each slice should be mergeable on its own without breaking production, without requiring the next slice to follow immediately, and without making the codebase worse in the interval before the sequence is complete.

This is harder than it sounds, because features have natural interdependencies. You can't ship the new API endpoint before you've added the database column. You can't add the database column before the migration runs. In practice, however, there is almost always a valid ordering that produces a sequence of individually-coherent states.

The technique is to think about your end state first — what does the system look like when this feature is fully complete? — and then work backward to find the minimal set of structural changes that each step introduces. Some patterns come up repeatedly:

**Schema before behavior.** Database migrations, new model fields, new interface definitions, and new configuration keys can almost always ship as their own PR with no behavioral change attached. The system before this PR does not use the new column; the system after this PR has the column but still doesn't use it. That is a valid, shippable state. The next PR adds the code that actually reads and writes the column.

```sql
-- Slice 1 (own PR): adds the column, nothing reads it yet
ALTER TABLE users ADD COLUMN display_name TEXT;
```
```javascript
// Slice 2 (next PR): the model starts reading and writing it
class UserProfile {
  get displayName() { return this.record.display_name; }
}
```

**Add before remove.** When you're replacing one implementation with another — replacing a REST call with a queue-based pattern, say, or refactoring a module boundary — you can often add the new thing before removing the old thing. Both exist briefly. Then you switch traffic. Then you remove the old thing. Three PRs instead of one, each of which a reviewer can fully understand.

**Scaffolding before behavior.** When a new subsystem requires a lot of infrastructure (new directories, new base classes, new routing, new middleware registration), you can often ship that infrastructure in a PR that has no behavior at all — it compiles, tests pass, nothing is different from the user's perspective. The next PR adds the first unit of behavior against that scaffolding, which is now small and focused because the reviewer already approved the structure.

**Feature flagging as a slice boundary.** When a change is behavioral but you don't want to expose it to users yet, a feature flag lets you merge and ship an otherwise-finished PR without activating it. The flag itself is often one slice; the code behind the flag is another; flipping the flag is a third.

Each slice should have one job, stated in a single sentence. If you can't describe what a PR does in one sentence, it probably has more than one job.

### Why reviewers review better in isolation

There is a second-order benefit to stacked PRs that goes beyond cognitive load. When a reviewer sees each slice on its own, they can approve it as a coherent, complete change. That approval means something — it's a shared commitment that this piece of the system is correct and intentional. When the slices are merged together, the reviewer can't make that commitment clearly. They might approve the schema change but have doubts about the behavioral change — but both are in the same diff, and voicing a concern about one feels like blocking the whole thing.

Separately, each merged slice becomes a checkpoint. If something breaks in production, you know which PR introduced it, because each PR was a coherent atomic change. With a monster diff, bisecting the breakage is much harder.

### Separating mechanical from behavioral changes

One of the most reliably useful decompositions — and one of the most frequently skipped — is separating purely mechanical changes from behavioral changes.

A mechanical change is one where the semantics of the code are unchanged. Renaming a function across forty call sites, moving a module to a new package, reformatting a file, running a codemod, upgrading a dependency with no API changes. The distinguishing characteristic is that a reviewer doesn't need to simulate the logic — they need only verify that the transformation was applied consistently and correctly.

A behavioral change is one where the logic changes. A new conditional, a new return value, a corrected off-by-one, a switched dependency.

When you mix these in the same PR, you create a hidden trust problem. The reviewer knows that a rename touching 200 files will produce a diff that is mostly noise — symbol references updating everywhere. But if the behavioral change is also in that diff, the reviewer has to either (a) read every single mechanical line to be sure no behavioral change hid in it, or (b) skim the mechanical lines and risk missing the behavioral change. In practice, option (b) wins, and review quality on the behavioral part suffers exactly because the mechanical context made it easy to skim.

The fix is simple and high-leverage: any mechanical change that touches more than a handful of files gets its own PR. The description says "This PR only renames X to Y everywhere — no behavioral changes." The reviewer can confirm that at a glance — the diff is uniform, the pattern is obvious — and merge. Then the behavioral change PR arrives, and it is small and clean and unambiguous.

This also builds something important: trust in the mechanical PR as a category. If a reviewer knows from experience that you always split mechanical from behavioral, they can process mechanical PRs much faster, reserving their full attention for the behavioral ones.

### Sequencing the conversation before the work

The slicing and splitting strategies above are about how you structure finished work. But there is an even earlier intervention: making sure the reviewer has agreed on the approach before you build anything.

The worst outcome in code review is a well-crafted, thoroughly-tested PR that a reviewer believes is solving the wrong problem or using the wrong approach. Everything is correct within the frame of the approach — but the frame is wrong. The author invested days or weeks. The reviewer now has to deliver the review equivalent of "I think we need to go back to the drawing board." This is demoralizing, expensive, and avoidable.

The antidote is to move the architectural conversation earlier in time. There are two tools for this:

**The design PR.** Before you write implementation code, write a small PR that shows the approach: the proposed interface, a sketch of the data model, the sequence of calls, the module boundary you intend to draw. This doesn't need to be compilable. It might be a markdown doc checked into the repo, or a thin skeleton of types and function signatures with no implementation. The goal is to make the approach reviewable in a form that costs the reviewer thirty minutes to read and comment on, rather than four hours. If the reviewer disagrees with the approach, you learn that before you're committed to it. If they agree, you can build with confidence.

**The RFC.** For larger architectural decisions — ones that affect multiple teams, establish patterns that will be copied, or close off future options — a request for comments is appropriate. An RFC is a structured document describing the problem, the constraints, the proposed solution, and the alternatives considered. It circulates asynchronously and collects feedback before any code is written. The value of an RFC is not the document itself but the forcing function: it requires you to articulate the tradeoffs explicitly, and it surfaces disagreements while they're still cheap to resolve.

Both design PRs and RFCs are most valuable for decisions that are expensive to reverse — what some call one-way doors. If you're adding a new REST endpoint that could be versioned or removed, that's a relatively reversible decision and might not need a design PR. If you're choosing a new data storage strategy that will require migrating production data to undo, that's a one-way door and deserves upfront agreement.

The discipline is recognizing which decisions require upfront buy-in and which don't. Spending two hours on an RFC for a low-stakes, easily-reversible change is waste. Skipping an RFC for a decision that will shape five other teams' work for two years is a much more expensive mistake.

### Commit history as a communication medium

Within each PR, commit history is a narrative device that most engineers treat as a junk drawer.

A commit message like "wip" or "fix" or "address comments" tells a reviewer nothing about the story of how the change came together. A commit message like "Add rate limiter middleware and wire to auth routes" or "Extract session store interface; no behavior change" tells the reviewer exactly what happened at each step, makes git bisect much more reliable, and makes it much easier for a future engineer to understand why the code looks the way it does.

Expert authors write commits the way they'd write a sequence of teaching steps. Each commit should be buildable and testable on its own. The commit message should name what changed and, when it isn't obvious, why. Together, the commit sequence within a PR is a condensed journal of the decision-making: here's where I laid the foundation, here's where I added the behavior, here's where I handled the edge case I found while testing.

This practice compounds. When you treat your PRs as a stacked sequence and your commits as a narrative, every piece of your work arrives with context already embedded. A reviewer in six months, a colleague debugging a regression, or an on-call engineer at 2am following a stack trace will all benefit from having found that context rather than having to reconstruct it.

### The unifying goal: make reviewing your work the path of least resistance

Every technique in this lesson points at one thing. A small, clear, well-framed change is easy to review carefully. A large, sprawling, poorly-framed change is hard to review carefully and easy to rubber-stamp. Rubber-stamping is not a reviewer failure — it is the rational response to an unreasonable ask. If you want thorough review, you must make thorough review cheaper than a careless skim. The way you do that is by doing the decomposition work yourself, upfront, before any code exists, so the reviewer never has to.

This is what makes Rung 9 expert-level: it isn't a technique for reviewing better, it's a technique for making all review better by managing the shape of the work. The skills in Rungs 1 through 8 make you a good participant in review. Rung 9 makes review itself more tractable for everyone who touches your work.

---

## The workflow (copy this)

Use this sequence at the start of any feature that will take more than a day or two.

**Step 1: Sketch the end state.**
Write down — in plain language, not code — what the system looks like when this feature is fully complete. Name the key changes: new data, new behavior, new interfaces, new dependencies. Don't worry about order yet. This is the target.

**Step 2: Identify independently-shippable slices.**
Ask: "What is the smallest piece of this end state that can merge to the main branch without breaking production and without making the codebase worse?" That's your first slice. Then ask the same question about what remains. Repeat until you've covered the full end state. Name each slice in one sentence describing its single job.

**Step 3: Identify mechanical changes.**
Scan the slices for any changes that are purely structural — renames, moves, reformats, codemods, dependency bumps with no API changes. Pull each of these out into its own slice. Label it explicitly as mechanical.

**Step 4: Decide whether you need a design PR or RFC.**
Ask: "Is there a decision here that, if a reviewer disagreed with it after I've built everything, would require me to throw away significant work?" If yes, plan a design PR or RFC before any implementation slices. If the approach is already agreed on, established pattern, or easily reversible, skip this step.

**Step 5: Order the stack.**
Arrange the slices in merge order. Schema before behavior. Add before remove. Infrastructure before logic. Mechanical before behavioral. Design PR / RFC before everything else if you identified one. Number them. You now have a review plan.

**Step 6: Sanity-check each slice.**
For each slice, ask: "Can I merge this to main on Friday afternoon and not be paged Saturday morning?" If yes, the slice is independently shippable. If not, figure out what dependency makes it unsafe and either fix the slice or merge it with its dependency.

**Step 7: Build in slice order.**
Work through your stack. When a slice is ready, open a PR and reference the plan so the reviewer understands where this piece sits in the sequence. Merge before starting the next slice where possible — it keeps your branches from diverging and confirms each step before you build on it.

---

## Produce the artifact

Below is the review plan template. Fill this out before writing any code for a multi-day feature. It becomes the document you share with your team lead or reviewer before the work starts.

```
# Review Plan: [Feature Name]

## End State
[One paragraph describing the fully-complete feature: what the system does, what data
exists, what interfaces are exposed.]

## Design PR / RFC Decision
- [ ] No design PR or RFC needed — approach is established pattern / easily reversible.
- [ ] Design PR needed — description: [what the design PR will contain and what agreement it needs]
- [ ] RFC needed — description: [scope of the architectural decision and who needs to sign off]

## Mechanical Changes (split out as their own PRs)
| # | Slice name | What it does (one sentence) |
|---|------------|-----------------------------|
| M1 | [e.g., Rename UserRecord to UserProfile everywhere] | [Mechanical rename, no behavioral change] |
| M2 | ... | ... |

## Implementation Slices (in merge order)
| # | Slice name | Single job | Independently shippable? | Depends on |
|---|------------|------------|--------------------------|------------|
| S1 | [e.g., Add users.display_name column migration] | Adds the DB column; no code reads it yet | Yes | — |
| S2 | [e.g., Expose display_name on UserProfile model] | Reads and writes display_name field | Yes | S1 merged |
| S3 | [e.g., Update profile API endpoint to include display_name] | Adds field to API response | Yes | S2 merged |
| S4 | ... | ... | ... | ... |

## Merge Order
[Design PR/RFC if needed] → M1 → M2 → S1 → S2 → S3 → ...

## Risks / Flags
[Any slice that makes you nervous about independent shippability; any place where the
decomposition feels forced; any decision in the plan that hasn't been agreed on yet.]
```

This document is the artifact for Rung 9. It should take fifteen to thirty minutes to produce. If it takes much longer, that is itself a signal that the feature needs more design thinking before implementation begins. If it takes almost no time and you produce only one or two slices, check whether you've actually decomposed anything or just given your monster PR a different name.

---

## Pitfalls

**Pitfall 1: The two-week branch dumped as one PR.**
The tell: you've been working for ten days, there are fourteen commits, the diff touches thirty files, and you're now trying to figure out how to get it reviewed. The plan to "clean it up" before opening the PR usually produces a squash commit that makes history useless, or a surface-level editorial cleanup that doesn't change the underlying size.
Fix: treat this lesson as a forcing function to happen *before* work starts. If you're already in the two-week branch, you can still split it — create a base branch off main, cherry-pick or rewrite slices onto it, and open stacked PRs — but it's substantially more work than if you'd planned ahead.

**Pitfall 2: Mixing a rename into a behavioral change.**
The tell: your PR description says "Refactor UserRecord → UserProfile and add the display name field." The rename touches 80 files; the behavioral change touches 5. A reviewer trying to verify the behavioral change has to mentally filter out the rename noise on every file.
Fix: always ask "Does this PR contain any change that is purely structural?" If yes, that change leaves the PR and gets its own.

**Pitfall 3: Building days of work before checking the direction.**
The tell: you open a large PR for a new approach — a new caching layer, a new module boundary, a new external integration — and the reviewer's first comment is "I'm not sure this is the right direction." Now the work is done and the disagreement is expensive.
Fix: before building anything that represents a meaningful architectural commitment, send a design PR or RFC. The test is the one-way door question: "If the reviewer disagrees after I've built this, do I need to throw significant work away?" If yes, get agreement first.

**Pitfall 4: Slices that aren't independently shippable.**
The tell: you plan a stacked sequence but slice S2 actually depends on S3 being merged too, because they share a transitional state that breaks production if one is present without the other. You've drawn slice lines on paper without checking whether each slice is a valid system state.
Fix: for each slice, answer the Friday afternoon question: "If I merge only this slice and nothing more, is production stable?" If not, either merge this slice with its dependency, or find a way to make it independently safe (feature flags are often the answer here).

**Pitfall 5: Over-splitting into incoherent fragments.**
The tell: you've decomposed a three-day feature into eight PRs, but several of them have descriptions like "Part 3 of 8 — adds helper method" and they don't make sense without seeing the other seven. Reviewers keep asking "why does this exist?"
Fix: each slice needs a coherent, standalone narrative. "Adds the rate limiter middleware but does not wire it to any routes yet" is coherent — a reviewer understands the full scope of this PR even without seeing the rest of the sequence. "Adds three utility functions" is not coherent unless those utility functions are themselves the point. The test: can someone review your PR without needing to read the next PR in the sequence?

**Pitfall 6: Treating commit history as a junk drawer.**
The tell: your commits are "wip", "fix", "fix2", "final", "actually final", "address review". The history of how the change came together is invisible.
Fix: before opening a PR, spend ten minutes rewriting your commits into a clean narrative sequence. Each commit: buildable, testable, named with intent. This is not about vanity — it's about leaving a trail for the next person who needs to understand what happened here and why.

---

## Terms used

- **Stacked / chained PRs** — A sequence of pull requests where each builds on the previous one's merge, intended to be reviewed and merged in order, each independently shippable to the main branch.

- **Decomposition** — The process of breaking a large feature or change into a sequence of smaller, individually-reviewable and individually-shippable units before writing code.

- **Independently-shippable** — A change that can be merged to the main branch and deployed without relying on a subsequent change to make the system coherent or production-stable.

- **Mechanical vs behavioral change** — A mechanical change alters the structure of the code without changing what it does (renames, moves, reformats, codemods). A behavioral change alters what the code does. Mixing the two in a single PR degrades review quality on the behavioral part.

- **RFC (Request for Comments)** — A structured written document that proposes a significant architectural or design decision, circulates for review before any code is written, and produces an explicit record of what was decided and why.

- **Design PR** — A pull request containing a sketch, interface stub, or architectural document rather than finished implementation — used to get reviewer agreement on an approach before investing in building it.

- **One-way vs two-way door** — A decision that is expensive or impossible to reverse once made (one-way door) vs. one that can easily be undone (two-way door). One-way door decisions warrant upfront agreement via design PR or RFC; two-way door decisions can be made and course-corrected later.

- **Commit history as communication** — The practice of writing each commit in a sequence as a coherent, buildable, intentionally-named unit so that the history of the PR reads as a narrative and is useful for future debugging, bisecting, and understanding.

- **Path of least resistance** — The option that takes the least effort in the moment. Expert authorship ensures that "review thoroughly" is the path of least resistance for your reviewer — cheaper than skimming — because the change is scoped, clear, and well-framed.

- **Rubber stamp** — Approving a PR without meaningful review, typically because the diff is too large or complex for the reviewer to engage with carefully. The rational but quality-degrading response to an oversized PR.

- **Scope** — The set of changes included in a single PR or commit. Managing scope is the central activity of review planning.

- **Pull request** — A proposal to merge a set of commits from one branch into another, typically including a description, a diff, and a review process.

- **Draft PR** — A pull request explicitly marked as not ready for merge, used to share work-in-progress or get early directional feedback without implying the code is complete.

- **Delta** — The total set of changes in a diff; the difference between the before and after state of the code.

- **Signpost** — Text in a PR description orienting reviewers to the structure of the change — where to start reading, what to focus on, what can be skimmed.

---

## Going deeper

**Read:**
- Any team's engineering blog post describing how they manage large-scale refactors through stacked PRs will give you concrete examples of this approach at scale. Look for posts on how teams handle database migrations, API versioning changes, or framework migrations.
- Kent Beck's writing on "small safe steps" as a discipline — not just for TDD but for all incremental delivery — is foundational to the philosophy behind slice-based decomposition.

**Practice:**
- Take the next feature you're about to start. Before opening your editor, write the review plan from the artifact template. Time how long it takes. Notice where the decomposition is obvious and where it's genuinely hard.
- Go back to a PR you opened in the last month that was larger than you'd have liked. Map it onto the slice framework retrospectively. How many independent slices were actually present? Could any mechanical changes have been split out? Where would a design PR have been valuable?
- Send one design PR or RFC on an upcoming architectural decision, even if your instinct is to just build it. Compare the quality of reviewer engagement on the design PR to what you'd get on a finished implementation PR.

**Bridge to Rung 10:**
Everything in this lesson is about what an individual expert author does before the work begins. Rung 10 is about scaling these practices across a team. When you're the senior engineer or tech lead, the question shifts from "how do I decompose my own work?" to "how do I build a culture where everyone decomposes their work?" That means written norms that make expectations explicit, automation that enforces mechanical-from-behavioral separation at the tooling level, modeling graceful receiving of feedback so the team sees that pushback on direction is safe and welcome, and defending the time cost of review so that the pressure to just ship the monster PR doesn't win. The habits you've built at Rung 9 become the norms you propagate at Rung 10.
