# Rung 4 — Labeling Feedback by Severity: Nits, Questions, and Blockers

> **A review without labels is a to-do list where a typo and a production bug look identical**: the author either treats everything as mandatory and wastes a day, or treats everything as optional and ships the bug.

**Tier:** Novice  ·  **Lesson handle:** A review with every comment tagged nit/question/suggestion/blocker (each blocker justified), plus the author-side disposition of each: fixed, declined-with-reason, answered, or deferred.

---

## Intuition

Imagine you come home to a note from a roommate that reads:

> "There's a spider in the bathtub. The milk is low. Someone left the front door unlocked all night. The recycling goes on Wednesdays, not Thursdays. The stove burner clicks when it's not on — might want to get that checked. Also the front door was unlocked."

You read this list. You feel a low-grade anxiety. You don't know if you're being gently reminded about recycling or whether someone actually entered the house last night. Everything on the list has the same visual weight — a dash, a sentence, a period. You'll either spend the whole morning fixing everything (recycling, milk, spider, stove) before you can think about whether the door was actually a problem, or you'll skim the note, feel vaguely like you handled it, and forget the door entirely.

An unlabeled code review does exactly this. The reviewer drops fifteen comments. Some are "this variable name could be clearer." Some are "this will silently corrupt data for any locale that uses a comma as the decimal separator." From the author's perspective, looking at a wall of comments, both of those look like line items. The comment about the variable name is probably longer and more eloquent — the reviewer had opinions. The comment about locale is short because the reviewer assumed the author would immediately understand the stakes. So the author spends forty minutes bikeshedding the variable name, approves the locale bug as "understood," and ships.

This is not a failure of intelligence. It's a failure of interface design. The review thread is an interface — a set of signals the author has to parse and act on. When every signal has the same shape, the author is forced to infer weight from context, from tone, from the reviewer's personality, from how long the comment is, from whether the reviewer usually pushes hard on things. That is an enormous and unfair cognitive load, and it introduces all kinds of bias. Verbose reviewers sound more important. Terse senior engineers sound optional. Important concerns get buried under the rubble of style preferences.

The fix is simple and powerful: label every comment with its weight before you send the review. Not because labeling is a bureaucratic ritual, but because it converts an opaque wall of opinions into a clear task list — and it forces the reviewer to commit to their own convictions before asking an author to act on them.

This lesson teaches the shared vocabulary for doing that, the discipline of applying it consistently, and the reciprocal author skill of disposing of each labeled comment correctly.

---

## What's actually happening

### The four-tier severity vocabulary

Most teams that adopt explicit severity labels converge on something close to the same four-tier vocabulary, even if they use different words. Here is the vocabulary, with each level defined by what it asks of the author.

**Nit** (short for nitpick): A take-it-or-leave-it preference. The code works. The code is correct. The code is probably maintainable. The reviewer would have done it slightly differently — a variable name they find slightly more expressive, a line break that aids their personal readability, a comment they'd phrase differently. A nit is, by definition, non-blocking. The author should not feel any pressure to act on it. The reviewer should not feel slighted if the author doesn't. A review full of nits that the author ignores all of is a perfectly successful review. Nits exist to transmit taste across the team without exerting power. They're the "fwiw" of the review world.

The word "nit" earns its keep precisely because it is dismissive in the right direction. By calling something a nit, the reviewer is self-labeling: "this matters to me personally but I know it doesn't rise to the level of a requirement." That self-awareness is a gift to the author.

**Question**: A genuine request for understanding, not a rhetorical challenge. The reviewer does not understand why the code does what it does, or they want to confirm they're reading the logic correctly. This is not the same as "why on earth would you do this" dressed up in a question mark — that is a blocker wearing a costume. A real question is one where the reviewer would genuinely update their view based on the answer. If the author explains the reason and the reviewer goes "oh, got it, that makes sense," the question was legitimate. If the reviewer was always going to say "that's still not acceptable," the question was a blocker pretending to be neutral.

Questions have low-to-no action requirement on the author's side, unless the answer reveals a problem. They often produce one of two outcomes: the author clarifies in the code (a comment, a better name, restructured logic) so the question doesn't arise for the next reader, or the author clarifies in the thread and the reviewer's concern dissolves. Either is fine. Neither requires changing the code.

**Suggestion**: A proposed improvement that the reviewer believes would make the code better, but does not believe is necessary for correctness or safety. Suggestions have genuine weight — unlike nits, the reviewer is saying "I think this is worth doing" — but they are explicitly not demands. The author should weigh a suggestion on its merits. If the suggestion makes the code cleaner or more robust, take it. If it would take two hours and deliver marginal value for a time-sensitive fix, decline it gracefully and possibly file a follow-up ticket. The key is that the author is exercising judgment, not just complying or refusing reflexively.

Suggestions are where the most interesting reviewer-author dialogue happens. A suggestion invites a real conversation: "here's a better way," "here's why I didn't do it that way," "actually you're right, let me pull that thread." This is the zone where good teams get smarter together.

**Blocker / Must**: A change that must happen before merge. The reviewer is asserting that, in their view, shipping this as-is would be wrong — wrong in terms of correctness, safety, security, contracts with other systems, team standards that actually matter. Blockers require justification. An unjustified blocker is just an order. "Blocker: rename this variable" with no explanation is a reviewer abusing the severity vocabulary to launder a nit as a requirement. A justified blocker sounds like: "Blocker: this query does not sanitize user input and is injectable — must fix before merge," or "Blocker: this bypasses the authorization check that every other endpoint uses — even if the intent is different, it needs the same guard or an explicit exception with a comment."

The justification is not optional ceremony. It does three things: it forces the reviewer to check their own convictions (can I actually explain why this must change?), it gives the author enough information to fix it correctly rather than just guess at what the reviewer wants, and it makes the conversation legible to a third party — a tech lead, a future engineer reading the PR history — who can evaluate whether the block was warranted.

### The principle beats the exact words

Some teams use `nit:`, `question:`, `suggestion:`, `blocker:` as comment prefixes. Some use `minor:`, `major:`, `must:`. Some use emoji: 🔴 for blockers, 🟡 for suggestions, ⚪ for nits. Some use GitHub's built-in "comment" vs "request changes" at the review level and then add severity inline. Some write `[NIT]`, `[BLOCKING]`, `[Q]` in brackets at the start of the comment.

The exact form does not matter. What matters is that every comment in a review carries a legible signal about its weight, and that signal is consistent enough that the author can rely on it without having to decode the reviewer's personality or re-read comments multiple times to infer intent. If your team already has a convention, use it. If your team doesn't, the simplest version is a prefixed word: start every comment with the severity, then say your thing. The overhead is three to five keystrokes. The value is enormous.

The conventional comment prefix pattern (sometimes called "conventional comments" after a written proposal by a developer named Paul Slaughter, though the underlying idea predates that writeup by years) exists for exactly this reason: it gives teams a shared grammar so that comments are parsed unambiguously. You don't need to adopt any specific spec. You need to adopt the discipline of labeling.

### Layout discipline: where the labels appear matters as much as whether they exist

Imagine a reviewer who dutifully labels every comment, but opens the review with eight nits, then buries a blocker somewhere in the middle of the thread, then closes with four more nits. The author reads the first eight comments. They're all nits. They start to feel like the reviewer is being fussy. Their attention drifts slightly. They get to the blocker, but their mental model of the review is already "this is mostly style stuff." The blocker lands with diminished urgency.

This is a presentation failure, not a labeling failure. Labels help, but layout amplifies them. Two practices prevent this:

First, lead with the blockers. If there are any, mention them at the top of the review summary comment before listing anything else. "There are two blocking issues I need addressed before merge; everything else is a nit or suggestion." This sets the correct frame immediately. The author knows what the review costs before they read a single inline comment.

Second, do not use volume to manufacture urgency. A review with eleven nits and one blocker should feel like a review with one blocking issue. If the author walks away feeling like they got eleven things wrong, the labeling hasn't done its job. The summary frame carries the emotional weight; the individual labels carry the mechanical weight. Both need to point in the same direction.

### The author's side: disposing of each comment correctly

The reviewer's job ends when they submit the review. The author's job is to close every open thread with a clear disposition. Not a vague "done" on everything — a disposition that tells the reviewer what happened so they can confirm and approve without re-reading the whole diff.

Each labeled comment deserves a specific kind of response:

**Blockers: fix them, then confirm.** If you disagree with a blocker, say so clearly and with reasons — "I don't think this is injectable because the ORM parameterizes this query automatically; see the docs link" — but don't ignore it or close the thread unilaterally. The reviewer blocked for a reason; either address the reason or surface the disagreement so it can be resolved explicitly.

**Suggestions: weigh them on merit, then act or decline with one sentence.** "Good call, done" or "Opted not to — the extra abstraction would be harder to follow for a one-time transformation; opened a ticket to revisit if it recurs" are both complete dispositions. What is not complete is silently ignoring a suggestion and marking the thread resolved. The reviewer put in effort; they deserve a word.

**Questions: answer them.** If the answer reveals that the code needs to change, change it. If not, answer in the thread, and if the answer reveals that the code's intent was unclear, consider whether a comment in the code itself would prevent the same question from arising again.

**Nits: take or leave, but close the thread.** "Thanks, fixed" or "Leaving as-is — I find the current form clearer, but noted" are both fine. What erodes the system is authors who silently dismiss nits without acknowledgment and reviewers who then re-raise the same nit next PR because they never knew if it was seen. One word closes the loop. No one needs a five-paragraph essay defending a variable name choice.

The author's job is not to make the reviewer happy. It is to process their feedback honestly and leave a clean record of what happened. That record is what allows a reviewer to approve quickly on the next pass, because they can see at a glance that every thread has a disposition.

### How the convention compresses the review

Here is the actual efficiency gain, stated plainly: when severity labels are present and reliable, the entire review-to-merge loop gets shorter.

Without labels, the author has to read every comment carefully, infer its weight, make a judgment call about how much the reviewer cares, and sometimes send a message asking "is this blocking or just a suggestion?" That's a round-trip. If the reviewer is in a different time zone, that round-trip is a day. For a PR that has three ambiguous comments, you might add three days to the merge time — not because the work was hard, but because the communication was fuzzy.

With labels, the author can triage in the first thirty seconds: "Two blockers, four suggestions, eight nits. I need to fix two things to merge. Everything else is optional." The author fixes the blockers, weighs the suggestions, acknowledges the nits, and sends the re-request. The reviewer does a focused second pass: "Did the two blockers get addressed? Yes. Are there any new concerns? No. Approve." Done.

The label system also reduces the friction of declining feedback. When something is labeled a nit, the author can decline it without social anxiety because the reviewer already signaled it was take-or-leave. When something is unlabeled, declining it feels like dismissing the reviewer's concern. That asymmetry causes authors to over-comply — accepting changes they disagree with to avoid conflict — which is bad for the code and bad for the relationship, because it breeds quiet resentment rather than honest dialogue.

### Connecting to rung 3

Rung 3 built the correctness eye: reading the diff against its stated purpose, tracing the main path, probing edges, and separating "this is wrong" from "not how I'd do it." That eye is necessary but not sufficient. A reviewer who finds a real correctness issue but buries it in a list of style comments hasn't done the author a service — they've hidden the signal in noise.

Rung 4 gives the correctness eye a voice. Now when you find something wrong on the main path, you know how to say "Blocker: this will return the wrong result for empty inputs — see the test I suggested below" in a way that is impossible to miss and impossible to misread. And when you notice a style thing while tracing that same path, you can drop it as "Nit: this loop could be a `.map()` for readability" without inflating it into something the author has to fight with.

The two skills compound. Correctness without labels produces correct observations that don't land. Labels without the correctness eye produce well-formatted but shallow reviews. Together they produce reviews that are both trustworthy and actionable.

---

## The workflow (copy this)

This is the reviewer's workflow for a single comment, applied to every comment in the review.

**Step 1: Write the comment in plain English first.**
Say what you notice, what you expect, what the impact is. Don't worry about the label yet. Just get the thought out.

**Step 2: Ask yourself: if the author ships this without addressing my comment, is that acceptable?**
- If yes, it is at most a suggestion. If it is truly preference-only, it is a nit.
- If no, it is a blocker. Confirm by asking: can I write a sentence explaining concretely why? If you can't, you are not certain enough to block.

```mermaid
flowchart TD
    A["Comment drafted"] --> Q1{"Do I understand why the code does this?"}
    Q1 -->|"No"| Question["question: ask, don't assert"]
    Q1 -->|"Yes"| Q2{"Acceptable to ship unfixed?"}
    Q2 -->|"No"| Blocker["blocker: state the reason"]
    Q2 -->|"Yes"| Q3{"Worth doing, not just my taste?"}
    Q3 -->|"Yes"| Suggestion["suggestion: weigh on merit"]
    Q3 -->|"No"| Nit["nit: take or leave"]
```
*Which severity label a comment earns, worked through in order.*

**Step 3: Prepend the label.**
Start the comment with its severity: `nit:`, `question:`, `suggestion:`, `blocker:` (or your team's equivalent). Do not soften blockers into suggestions to seem collegial. Do not inflate nits into suggestions to seem thorough. Use the label that honestly represents your view.

**Step 4: For blockers, add the why immediately.**
The "why" belongs in the comment itself, not in a follow-up if the author pushes back. "Blocker: [reason]" is the minimum viable form.

**Step 5: Before submitting the full review, read the comment list as a whole.**
Are there any blockers? Mention them in the review summary before the author reads a single inline comment. Are there fifteen nits and nothing else? Consider saying so in the summary: "Nothing blocking here — mostly nits and one suggestion."

---

The author's workflow for each comment received:

**Step 1: Read all comments before acting on any of them.**
Get the full picture. Don't start fixing the first nit you see before you've found all the blockers.

**Step 2: Sort by severity.**
Blockers first. Then suggestions. Then questions. Then nits.

**Step 3: Address blockers before anything else.**
If you disagree with a blocker, surface the disagreement in the thread with reasons. Don't silently not fix it and hope the reviewer approves anyway.

**Step 4: Weigh suggestions on their merits.**
Ask: does this improve the code? Does it improve it enough to be worth the time and the diff churn? If yes, fix it. If no, decline with a sentence.

**Step 5: Answer questions; consider whether the code itself should answer the question.**
If a reviewer asked a question about why something works the way it does, and the answer is "good question, here's why," that answer might belong as a code comment more than a thread reply.

**Step 6: Acknowledge nits.**
"Fixed" or "leaving as-is" — one of those two, every time.

**Step 7: Re-request review with a summary.**
Don't make the reviewer hunt for what changed. A one-paragraph summary of what you fixed, what you declined and why, and what you deferred is the professional close.

---

## Produce the artifact

Here is the severity-tagging convention block you can drop into a team wiki or PR template, followed by a sample tagged review with author dispositions.

```
## Review Severity Convention

Every inline comment must begin with a severity prefix.

nit:        Take-or-leave preference. Non-blocking. Author may decline without comment.
question:   Genuine request for understanding. Non-blocking unless the answer reveals a problem.
suggestion: Proposed improvement. Author should weigh on merit and respond either way.
blocker:    Must be addressed before merge. Must include a reason.

Layout rule:
- List blocking issues in the review summary before any inline comments.
- Do not bury blockers in nits.

Author disposition for each comment:
- Blocker  → fixed / disagreed (with reasons)
- Suggestion → done / declined (with one sentence)
- Question  → answered (+ updated code if the answer revealed a gap)
- Nit      → fixed / leaving as-is
```

---

**Sample tagged review (reviewer side):**

> **Review summary:** Two blockers that need fixing before I can approve. Several suggestions worth considering. Rest is nits — ignore freely.
>
> ---
>
> **Line 42** — `user_id = request.params[:id]`
> `blocker:` This pulls the ID directly from request params and passes it to the database query without going through the authorization check that wraps every other endpoint in this controller. Even if the caller is authenticated, they could request any user's data by changing the ID. Must go through `authorize_resource!` or equivalent before merge.
>
> ---
>
> **Line 78** — `rescue Exception => e`
> `blocker:` Rescuing `Exception` catches Ruby's `SignalException` and `SystemExit`, which means this will swallow Ctrl+C and process termination signals. Should be `rescue StandardError`. This is a known footgun in Ruby and will cause confusing behavior in production.
>
> ---
>
> **Line 103** — `results = []`; `data.each { |d| results << transform(d) }`
> `suggestion:` This can be written as `results = data.map { |d| transform(d) }` — same behavior, conventional Ruby, and avoids the mutable accumulator. Not blocking; just cleaner.
>
> ---
>
> **Line 117** — comment says "this is called once on startup"
> `question:` Is this still true? I see it referenced in the recurring job scheduler on line 209. Want to make sure the comment isn't stale.
>
> ---
>
> **Line 134** — `tmp_result`
> `nit:` `intermediate_result` might read more clearly, but this is a minor preference. Fine as-is.

---

**Sample author dispositions (same PR, second pass):**

> **Re-request summary:** Fixed both blockers. Took the `.map()` suggestion — you're right it's cleaner. Answered the question inline and updated the comment. Left the nit as-is.
>
> ---
>
> **Line 42** — `blocker` resolved: Added `authorize_resource!` before the query. Confirmed with the test suite that all existing auth specs still pass.
>
> **Line 78** — `blocker` resolved: Changed to `rescue StandardError`. Added a comment explaining why.
>
> **Line 103** — `suggestion` taken: Refactored to `.map()`.
>
> **Line 117** — `question` answered: You're right, the comment was stale. The method is called from the recurring job now. Updated the comment to reflect that.
>
> **Line 134** — `nit` leaving as-is: I find `tmp_result` clear enough in a three-line scope; noted though.

---

## Pitfalls

**Pitfall 1: Unlabeled comments forcing the author to guess**
The tell: the author replies "is this blocking or just a suggestion?" or, worse, doesn't ask and guesses wrong in either direction.
Fix: every comment gets a label before you submit. There is no comment weight so obvious that it doesn't need to be named. A reviewer who thinks "obviously this is blocking" is the reviewer whose "obvious" blockers get silently dismissed by authors who read the unlabeled comment as a preference.

**Pitfall 2: The nit flood that reads as mandatory**
The tell: the review has fourteen nits and one blocker, but the author's re-request addresses all fourteen nits and nothing else.
Fix: put the blocker in the summary. If the author is spending time on nits while the blocker sits open, the layout failed — the author never got the right frame. Even a correctly labeled blocker can be visually swamped by volume. The summary exists to cut through that.

**Pitfall 3: The buried blocker**
The tell: the reviewer submits a review with a blocking security issue on line 200 of a 210-line diff, after 15 comments about formatting and naming. The author approves the PR without seeing the blocker, or sees it and doesn't register its weight.
Fix: if anything is blocking, it goes in the summary. "Before anything else: there's an authorization gap on line 200 that must be fixed." Inline comments are for detail; the summary is for importance hierarchy.

**Pitfall 4: The blocker with no why**
The tell: "Blocker: don't do it this way." The author either guesses at what the reviewer wants and fixes the wrong thing, or pushes back ("why not?"), which adds a round-trip.
Fix: the why is not optional. If you can't write the why, you're not certain enough to block. Write "I'm not comfortable with this because X, but I'd like to discuss before calling it a blocker" instead — that is honest and doesn't falsely escalate.

**Pitfall 5: The author who treats every nit as a fight**
The tell: the author writes a paragraph defending every nit as a matter of principle, and the review thread balloons into an argument about code style that exhausts both parties.
Fix: a nit was offered as take-or-leave. "Leaving as-is" is a complete and professional response. You do not need to justify leaving a nit. The reviewer has already said it's fine to ignore. Save your energy for disagreements that actually matter — suggestions you believe are wrong, or blockers you think are unwarranted.

**Pitfall 6: The reviewer using "blocker" for personal preference**
The tell: "Blocker: I prefer tabs to spaces," or "Blocker: this naming convention doesn't match how I would write it," with no team standard cited and no correctness implication.
Fix: ask yourself before labeling: if a senior engineer who doesn't share my preference reviewed this, would they also block? If not, it's not a blocker — it's a nit or suggestion wearing a blocker costume. Using "blocker" for preferences degrades the signal for everyone. Authors learn to dismiss blockers if they've been burned by false ones.

---

## Terms used

- **Nit**: A take-or-leave reviewer preference. Non-blocking by definition. The author may ignore it without explanation, though a one-word acknowledgment is courteous.

- **Question**: A genuine reviewer request for understanding — not rhetorical, not a disguised blocker. Non-blocking unless the answer reveals a real problem.

- **Suggestion**: A proposed improvement the reviewer believes would make the code better, but does not require for merge. The author should weigh it on merit and respond either way.

- **Blocker**: A change that must be made before the PR merges, in the reviewer's judgment. Always accompanied by a reason.

- **Severity**: The weight of a review comment — how urgently and how firmly it demands author action. The scale runs from nit (no urgency, no demand) to blocker (required before merge).

- **Conventional comment prefix**: A label prepended to each review comment to signal its severity — e.g., `nit:`, `suggestion:`, `blocker:`. The exact words can vary by team; the principle is that every comment's weight is explicit and consistent.

- **Disposition**: The author's resolution of a specific review comment: what was decided and why. Examples: fixed, declined-with-reason, answered, deferred.

- **Round-trip**: One full cycle of reviewer posts → author responds → reviewer reviews again. Each ambiguous comment that requires clarification adds a round-trip. Labeled comments reduce round-trips by eliminating the "is this blocking?" question.

---

## Going deeper

**Read:**
- The "Conventional Comments" writeup (search the phrase — it is available as a short public document) gives a specific vocabulary and format for prefixes. You don't have to adopt it verbatim, but reading it will sharpen your intuition for what a well-defined severity convention looks like.
- Any writing on code review that distinguishes "required" from "optional" feedback will reinforce this lesson. The vocabulary varies; the principle is universal.

**Practice:**
- On your next review, apply the convention mechanically: label every single comment before you post it. Pay attention to moments where you're tempted to write a preference as a suggestion or a suggestion as a blocker. The labeling forces honesty.
- On the author side: practice declining a nit with two words — "leaving as-is" — and notice whether it feels uncomfortable. If it does, ask why. The discomfort usually points to a social norm in your team that is doing work the severity label should be doing instead.
- Go back to a review you received recently and label every comment retroactively. How many were actually nits? How many were suggestions masquerading as blockers? What would you have done differently as the author if the labels had been there?

**Bridge to Rung 5:**
Rung 4 gives you the mechanics of communicating feedback weight clearly. Rung 5 raises the altitude: what do you do when your concern isn't about correctness or safety but about design — about layering, coupling, naming, abstraction level? Design concerns are genuinely harder to label because they are often legitimate and important without being blockers in any strict sense. The risk is that a reviewer who cares about design becomes a blocker on a time-sensitive change that is functionally correct. Rung 5 teaches you to raise design concerns as tradeoff-questions rather than verdicts, and to calibrate when a design issue is serious enough to hold the door versus when it belongs in a follow-up conversation.
