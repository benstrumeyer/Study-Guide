# Writing a PR Someone Can Actually Review

> **The author's craft**: most bad reviews are caused by bad pull requests, and the author owns that entirely.

**Tier:** Beginner  ·  **Lesson handle:** A reviewable PR scoped to one logical change, with a problem/approach/left-out description, a linked ticket, a where-to-start note, and a list of at least three things self-review caught.

---

## Intuition

Imagine you need a colleague to sign off on a package before it ships. You could hand them an unlabeled cardboard box — two thousand items jammed inside, no packing list, no return address, no indication of what's fragile. Or you could hand them a small, clearly labeled box with a note on top: "Three items. The glass one needs checking. Nothing else changed."

Which box gets opened carefully? Which one gets shoved in a drawer until they have three hours of uninterrupted time that never quite materializes — and then gets a quick shake and a "yep, feels fine" before being taped shut and tossed on the truck?

A pull request is exactly that package. You are mailing it to a busy colleague who has their own work, their own context, their own mental overhead. When they open GitHub or your code review tool, they have maybe twenty to forty focused minutes before something else pulls their attention. The shape of your package — its size, its label, the note on top — determines whether they can actually do the job you're asking of them.

The unlabeled two-thousand-line box is not a request for a review. It is a request for a rubber stamp. It communicates, loudly and unintentionally: "I don't expect you to understand this, I just need your name on it." Most reviewers, being reasonable humans who don't want to block their colleagues, will comply. They'll skim, approve, and move on. The code ships. The bugs ship with it. The knowledge stays locked in your head. The whole point of review — catching defects, spreading understanding, creating shared ownership — evaporates.

The small, labeled box communicates the opposite: "I've thought about this carefully. I've scoped it tightly. I've told you exactly what to look at and why. I respect your time enough to have done my homework first." That's the package that gets opened, inspected, and returned with useful feedback.

Everything in this lesson flows from one commitment: you, the author, are responsible for creating the conditions that make a good review possible. Not your reviewer. You.

---

## What's actually happening

### Bad reviews trace back to bad pull requests

When a review produces nothing useful — a two-word "LGTM," a handful of nit-picks about variable names while a real bug hides in the logic, or a three-day wait followed by a reluctant approval — it's tempting to blame the reviewer. They were too busy. They didn't care enough. They rubber-stamped it.

Sometimes that's true. But far more often, the reviewer was set up to fail. The diff was too large to hold in working memory. The description didn't explain what problem was being solved. There was no indication of where to start. The reviewer had to reverse-engineer intent from code — a slow, error-prone process that exhausts attention before the interesting parts even begin. Then, once that attention was exhausted, they approved just to unblock you.

The author controls all of this. You decide how large the diff is. You write the description. You choose when to request review. You decide whether to do a self-review pass first. The reviewer's job is to bring a fresh eye and expertise. Your job is to make that fresh eye as productive as possible.

### Property one: scope

A reviewable PR does one logical thing.

"One logical thing" doesn't mean one file or one function — a feature might span a dozen files and still be a single coherent unit of behavior. What it means is that the changes share a single purpose. A reviewer can hold that purpose in their head while reading and ask "does this change serve that purpose?" for every hunk they encounter.

The opposite of one logical thing is the kitchen-sink PR: a new feature bundled with a refactor you needed to do to make the feature work, some formatting fixes you noticed along the way, a dependency version bump, and a couple of unrelated bug fixes you happened to have sitting in a branch. Each of those changes might be individually correct. Together they are incoherent. The reviewer cannot evaluate them with a single lens because they have different purposes, different risk profiles, and different reviewers who care about them.

Bundling feature work with a large mechanical refactor causes a specific failure mode: the reviewer can no longer tell which changes are behavioral. Every line could be a meaningful change or a purely mechanical rename. They have to read all of it with maximum attention — which means they won't, because maximum attention over two thousand lines is unsustainable. The feature hides in the refactor. The refactor hides bugs.

The practical test for scope is this: can you write a one-sentence title for this PR that accurately describes everything in it? "Add rate limiting to the login endpoint" is one logical thing. "Add rate limiting, clean up auth module, update logging library" is three things. Split them.

Splitting feels slower. It is not. A three-hundred-line PR gets reviewed in twenty minutes. A nine-hundred-line PR that is three logical changes bundled together gets reviewed in three days and the review is shallow. Split the changes and all three land faster than the bundle would have.

The two-thousand-line diff as a request for a rubber stamp is not hyperbole — it is a description of what actually happens when reviewers face a diff that size. No human can maintain careful attention over that much context. They approve not because they're careless but because they're realistic. If you want a real review, make a real review possible.

### Property two: the description carries the why

The diff shows what changed. Only the author can supply why.

A reviewer looking at a diff sees the new code and the old code. They do not see the bug report that motivated the change, the two approaches you considered and rejected, the constraint that forced you away from the obvious solution, the ticket in the backlog that scoped the work, or the thing you deliberately chose not to fix because it belongs in a separate PR.

Without that context, they have to reverse-engineer intent from code. That takes time and produces guesses. A reviewer who is guessing at intent cannot evaluate whether your implementation is correct — they can only evaluate whether it compiles and passes tests, which is a much weaker check.

A good description has four components:

**The problem.** One to three sentences describing what was broken, missing, or needed. This is not "we need to add rate limiting." It is "the login endpoint has no rate limiting, which means a credential-stuffing attack can attempt thousands of passwords per second without any throttling." The difference is causality and stakes. A reviewer who understands the problem can evaluate whether your solution actually solves it.

**The approach.** A brief explanation of how you solved it and, when relevant, what you considered and rejected. "Added a sliding-window rate limiter at the middleware layer, keyed by IP address. I looked at using the Redis-based solution we use for the API but it was overkill for a single endpoint — this is in-memory and resets on restart, which is acceptable because we restart infrequently and an attacker would need to wait out the window anyway." That last sentence does enormous work. It tells the reviewer why you made a tradeoff, which is exactly what they need to evaluate whether the tradeoff is sound.

**What you left out.** This is underused and undervalued. Explicitly naming what is out of scope in this PR does three things: it prevents reviewers from blocking over things you already know about, it shows you've thought about the boundaries, and it gives you a natural place to note what should come next. "Not included: alerting when the rate limit is hit (tracked in issue 847), per-user limits (deferred until we have better account enumeration protection)." A reviewer who was about to leave a comment saying "shouldn't we add alerting?" can instead confirm you've thought about it and move on.

**The linked ticket.** Always link the issue or ticket that motivated the change. This is not bureaucracy. It gives the reviewer one click to reach the full context — the original bug report, the product discussion, the acceptance criteria. It also makes the PR browsable six months from now when someone asks why this change exists.

A description that says only "fixes login" or pastes the ticket URL with no text is not a description. It is the equivalent of mailing the package with no note inside — the reviewer has to open every box to figure out what they're looking at.

A description that explains what the code already shows is also a failure, just in the other direction. "This PR adds a function called `applyRateLimit` that applies rate limiting" is not useful information. The diff shows that. The description is for information the diff cannot show.

### Property three: signpost the reviewer

Once you have a well-scoped PR with a clear description, the last piece is a signpost: a short note telling the reviewer where to start and what kind of feedback you actually want.

Where to start matters because large-but-appropriately-scoped PRs often have a natural reading order that the file list in the review tool does not surface. The data model changed first, then the service layer, then the API handler, then the tests. If the reviewer starts with the API handler, the data model changes look mysterious. If they start with the data model, everything else follows naturally. Tell them: "Best to start with `schema.ts` — the new `SessionAttempt` type is the core of this change, everything else follows from it."

What kind of feedback you want is equally useful. "Mainly looking for correctness on the Redis interactions — the approach and structure are already agreed on with the team." or "This is my first time touching the payment code — would appreciate extra scrutiny on the Stripe webhook handler." Both of those tell the reviewer where to concentrate effort. A reviewer who knows you're confident in the structure but uncertain about the concurrency behavior will look hard at the concurrency and not spend fifteen minutes suggesting a refactor you've already discussed.

When you're genuinely unsure about something, say so explicitly in the PR description or as an inline comment on the relevant code: "I'm not certain this lock is in the right place — happy to be wrong about this." That comment invites engagement. It also communicates that you've thought about it, which is different from not having noticed.

### Self-review: the step most authors skip

Before you click "Request review," open your diff in the review tool — the same interface your reviewer will use — and read it as if you are seeing it for the first time.

Not in your editor, where you have the full context of having written it. In the review tool, where you see hunks of diff in file order with no other context. This switch in interface is not cosmetic. Your editor renders your code; the review tool renders your changes. Those are different things, and they reveal different problems.

Self-review reliably catches several categories of issues that authors are blind to while writing:

**Debug artifacts.** The `console.log("HERE")` you added at line 47. The `debugger;` statement. The `print(f"response: {response}")` you forgot to remove. These are embarrassing and universal — every experienced engineer has shipped one — and they take thirty seconds to remove before review and five minutes of shame to fix after.

**Commented-out code.** The block you tried first, commented out when you took a different approach, and forgot to delete. Your reviewer will ask about it. Delete it before they have to.

**Stray staged files.** The config file you edited temporarily to test something locally. The `.env.local` that somehow got added to the index. The unrelated file that was dirty when you ran `git add .`. These are the equivalent of packing someone else's mail in your package. Check your file list.

**Unresolved TODOs.** The `// TODO: handle error here` you wrote when you were moving fast. Decide before review: is this a known gap you'll note in the description as out of scope, or is it something you should resolve now? If it's a gap, say so explicitly. If it's unfinished work, finish it or move it to a follow-up ticket.

**Places where the code is clear to you but will be confusing to your reviewer.** This is the most valuable thing self-review produces. When you read your own diff as a stranger, you will find places where context that lives in your head is nowhere in the code. A comment explaining a non-obvious decision takes thirty seconds to write and saves your reviewer ten minutes of confusion. Add it.

**Scope creep.** You set out to fix one thing and along the way fixed three other things. Self-review is when you notice this and decide: split it out, or note it explicitly as intentional.

Self-review is not optional. It is the minimum courtesy you owe your reviewer. Asking someone to spend their focused attention on a diff you haven't read yourself is a form of disrespect, even when unintentional.

### Draft status: signal when you're not ready

Most code review tools support a draft or work-in-progress PR state that prevents reviewers from being notified or blocked. Use it.

Opening a PR early can be useful — it starts CI running, gives you a URL to share for early feedback, lets you see the diff accumulate. But opening a PR and requesting review before the work is done wastes your reviewer's time: they show up, read a partial implementation, and either have to wait or review something they'll have to re-review.

The rule is simple: the PR is in draft until it is ready for a complete, single-pass review. When you move it out of draft and click "Request review," you are representing that it is complete, self-reviewed, and described. Treat that representation seriously.

---

## The workflow (copy this)

1. **Write the code.** Get to a state you believe is complete and correct.

2. **Stage your changes deliberately.** Review `git diff --staged` or the equivalent before committing. Remove debug artifacts, stray files, and commented-out blocks now, before they hit the diff.

3. **Open the PR in draft.** Do this even if you plan to request review immediately — draft state prevents accidental pings.

4. **Read your diff in the review tool from top to bottom, as a stranger.** For each file, ask: "If I had never seen this codebase, would I understand why this change exists?" Add inline comments where the answer is no.

5. **Fix what self-review found.** Debug prints, commented-out blocks, stray files, TODOs you should resolve now. Push the fixes.

6. **Write the description.** Cover the problem, the approach, what you left out, and the linked ticket. Be specific about tradeoffs you made and why. Do not describe what the diff already shows.

7. **Add the signpost.** Tell the reviewer where to start and what kind of feedback you need. Call out anywhere you're uncertain.

8. **Do a final scope check.** Does every changed file belong to the same logical change? If you find something that doesn't fit, move it to a new branch.

9. **Mark ready for review and request your reviewer(s).** You're done with your part. Now respect the time you just asked for by not pushing more commits while they're reviewing.

---

## Produce the artifact

Copy this template into every PR you open. Fill in every section; leave none blank.

```markdown
## Why

<!-- What problem does this change solve, or what need does it serve?
     Be specific: what was broken/missing/needed and why does it matter? -->

## Approach

<!-- How did you solve it?
     If you considered alternatives, say which ones and why you chose this path.
     If there's a non-obvious tradeoff, explain it here — not in code comments alone. -->

## Out of scope

<!-- What did you deliberately not fix in this PR?
     List any known gaps, follow-up tickets, or adjacent issues you chose to defer.
     A reviewer should not block this PR on items listed here. -->

## Ticket

<!-- Link to the issue/ticket/story that tracks this work. -->
Closes #

## Where to start

<!-- Tell the reviewer which file or section to read first, and why.
     If the PR is small and any order works, say so. -->

## What kind of feedback I want

<!-- "Full review — anything goes."
     "Mainly correctness on X, structure already agreed."
     "Extra scrutiny on Y — first time touching this area."
     Delete whichever doesn't apply. -->

## Testing

<!-- How did you verify this works?
     "Tests added: <describe what they cover>"
     "Manual steps: <describe what you did>"
     "No automated test because: <reason>" -->
```

---

**Self-review catch list** — before requesting review, check every item:

```
Self-review checklist
---------------------
[ ] No debug prints (console.log, print(), debugger, pp, etc.)
[ ] No commented-out code blocks left behind
[ ] No stray staged files (configs, .env, unrelated changes)
[ ] All TODO/FIXME comments are either: resolved, moved to a ticket, or explicitly noted as known gaps in the description
[ ] Every file change belongs to this PR's scope; unrelated changes are on a separate branch
[ ] At least one place where I added a clarifying comment because it was clear to me but won't be to a stranger
[ ] Description written: problem, approach, out-of-scope, linked ticket
[ ] Signpost written: where to start, what feedback I want
[ ] Three or more items found and fixed during this self-review pass (if zero, you read too fast)
```

That last item is a forcing function. If you completed the checklist and found nothing, you almost certainly read too quickly. Slow down. Read every line of the diff as if your name isn't on it.

---

## Pitfalls

**Pitfall 1: The kitchen-sink PR**
The tell: the title requires an "and" — "Fix login bug and refactor auth module and update dependencies." The diff contains behavioral changes tangled with mechanical ones. Reviewers can't tell what to scrutinize.
Fix: Before opening the PR, list every logical change in the diff. If there's more than one, split into separate PRs. Ship the mechanical change (rename, reformat, restructure without behavior change) first; it's fast to review because it carries no risk. Then ship the behavior change against the clean base.

**Pitfall 2: The empty description (or the ticket-link-only description)**
The tell: the description reads "Fixes #342" or "See ticket" with nothing else. Or the description explains what the code does ("This adds a function that applies rate limiting") rather than why.
Fix: A reviewer who has to open the ticket to understand what they're reviewing is already losing time you could have saved. Copy the relevant context into the PR description. The description should be self-contained: if the ticket disappeared, the description should still explain why this change exists.

**Pitfall 3: No self-review**
The tell: the reviewer's first comment is "there's a `console.log` at line 47." Or: "what is this commented-out block?" Or: "I think this file got added by mistake." These are author errors, not reviewer findings.
Fix: Make self-review non-negotiable. Open the review tool. Read the diff. Find at least three things to improve before requesting anyone's time. The checklist above makes this concrete.

**Pitfall 4: Requesting review on a half-done branch**
The tell: the PR description includes "WIP" or "not done yet." Or there are TODOs in the code for core functionality. Or you're planning to push more commits after the reviewer starts.
Fix: Use draft status until the PR is complete and self-reviewed. Requesting review is a representation that the work is done; treat it that way. If you want early feedback on direction before the code is complete, ask explicitly for a "direction check" or "quick sanity check" — not a full review — and say so in the description.

**Pitfall 5: Burying the interesting change in mechanical noise**
The tell: a large formatting or refactoring change lives in the same diff as a small but critical behavioral change. The reviewer spends most of their attention on the mechanical noise and misses the behavior change.
Fix: Split the mechanical change into its own PR. A formatting PR is trivially reviewable — it should take five minutes to approve because the risk is near zero. The behavioral change then gets the full attention it deserves.

**Pitfall 6: A description that explains what the code already shows**
The tell: "This PR adds the `applyRateLimit` function" (the diff clearly shows this). Or "Changed the database query to use an index" (visible in the SQL). The description re-narrates the diff instead of explaining why it exists.
Fix: As you write the description, ask: "Can a reviewer learn this from the diff?" If yes, cut it. Replace it with what the diff cannot show: the reason, the tradeoff, the constraint, the rejected alternative.

---

## Terms used

- **Scope**: The logical boundary of a PR — what it does and does not include. A well-scoped PR makes one coherent change; the reviewer can hold a single purpose in mind while reading.

- **Self-review**: Reading your own diff in the reviewer's interface before requesting review, with the explicit goal of finding and fixing issues before a reviewer's time is spent.

- **Draft PR**: A pull request marked as a work in progress in your code review tool. Draft status prevents automatic review requests and signals the work is not yet ready for feedback. Use it until the PR is complete and self-reviewed.

- **Description**: The text body of a pull request, separate from the title and the diff. The description is where the author supplies context the diff cannot show: the problem, the approach, tradeoffs, what was left out, and the linked ticket.

- **Ticket / issue link**: A reference (usually a URL or a `#number` shorthand) connecting the PR to the issue tracker item that motivated the change. Provides full context one click away and makes the change history auditable.

- **Hunk**: A contiguous block of changed lines within a diff — a section of additions and deletions that appear together in the review tool. A PR's diff is made up of many hunks across one or more files.

- **Signpost**: A note in the PR description telling the reviewer where to begin reading and what kind of feedback the author needs. Reduces reviewer startup cost and concentrates feedback where it matters most.

- **Reviewable PR**: A pull request that gives a reviewer everything they need to do their job: a coherent scope, a clear description with the why, a signpost, and no noise from a missing self-review pass.

- **Rubber stamp**: An approval given without real scrutiny — the reviewer clicks "Approve" to unblock the author rather than because they've evaluated the change. Caused most often by PRs that are too large, too confusing, or too undescribed to review carefully in the time available.

- **Request review**: The action of formally asking one or more people to review your PR. A representation that the work is complete, self-reviewed, and ready for a full review pass.

---

## Going deeper

**Read:**
Find two or three merged PRs in your codebase — ideally ones that touched code you know. Read the descriptions. Ask: did you understand the why before opening the diff? Did the description tell you anything the diff didn't? Would you have known where to start without clicking around? This exercise calibrates your eye for what a good description looks like in your specific context.

**Practice:**
For your next three PRs, complete the self-review checklist above and record every item you found. After three PRs, look at the list. Which categories appear most often? That's your personal self-review blind spot — the thing your hands do automatically that your eyes skip over when reading.

**Practice:**
Write the description before writing any code for a small upcoming change. Describing the problem and approach before implementation forces clarity about what you're actually doing and why. If you can't write the description, you don't understand the scope yet.

**Bridge to Rung 3:**
You now know how to give a reviewer a fair shot by writing a well-scoped, well-described, self-reviewed PR. Rung 3 is the other side of that transaction: how does a reviewer use that well-prepared package effectively? Rung 3 teaches you to review for correctness first — tracing the main execution path, probing edge cases, distinguishing "this is wrong" from "this is not how I'd do it," and checking whether the tests would actually fail if the code were broken. The skills reinforce each other: having written a good PR yourself, you'll know exactly what context a reviewer needs and where the effort should concentrate.
