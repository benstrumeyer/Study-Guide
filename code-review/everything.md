Code Review. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/high-level-lesson.md)
5. [Review Is A Conversation](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L01-review-is-a-conversation.md)
6. [Writing A Reviewable Pr](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L02-writing-a-reviewable-pr.md)
7. [Reviewing For Correctness](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L03-reviewing-for-correctness.md)
8. [Labeling Feedback Severity](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L04-labeling-feedback-severity.md)
9. [Reviewing For Design](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L05-reviewing-for-design.md)
10. [Receiving Without Defensiveness](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L06-receiving-without-defensiveness.md)
11. [Reviewing For Security And Edge Cases](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L07-reviewing-for-security-and-edge-cases.md)
12. [Async Review Etiquette](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L08-async-review-etiquette.md)
13. [Shaping Reviewable Work](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L09-shaping-reviewable-work.md)
14. [Building Review Culture](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/lessons/L10-building-review-culture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/code-review/dictionary.md)


Part 1. Index.

Code Review, Both Sides: Giving and Receiving Review That Ships Better Software.
Review is two skills wearing one name, authoring work someone can review, and reviewing it well, and you climb both at once, from "approve isn't a grade" to building a team where good code merges fast and bad code gets caught.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: review is a conversation, not a gate
L02: writing a pr someone can actually review
L03: reviewing for correctness first
L04: labeling feedback by severity, nits, questions, and blockers
L05: reviewing for design without becoming a blocker
L06: receiving feedback without defensiveness
L07: reviewing for security, edge cases, and failure modes
L08: async review etiquette and keeping work moving
L09: shaping reviewable work before the first line
L10: building a review culture that scales


Part 2. Rubric.

Code Review, Both Sides: Giving and Receiving Review That Ships Better Software.

Self Assessment Rubric (1, 10).

Rate yourself honestly, and rate yourself on both sides of the table, because code review is two skills wearing one name. Most engineers are lopsided: a sharp reviewer who writes sprawling, undescribed pull requests, or a disciplined author who reviews by rubber stamping or by nitpicking whitespace. The real test is not whether you can spot a bug or write a clear description in the calm of a demo, it is what you do under deadline pressure, on a teammate's code you disagree with, when the diff is large and the reviewer is senior to you and possibly wrong. If you cannot point to a recent pull request where you actually performed a given level's behavior, not admired it, not intended it, you are likely a rung below where pride places you. Read each level for the observable actions in real review threads, and find the highest rung whose every sentence describes what you reliably do, on both sides, when it is inconvenient.


Part 3. Concepts.

Code Review, Both Sides: Giving and Receiving Review That Ships Better Software: The CONCEPTS Ladder.

Code review is the most frequent collaboration most engineers ever do, and almost nobody is taught it. We learn the tools, the pull request, the approve button, the comment box, and then improvise the human part, badly, for years. This ladder treats review as a learnable, two sided craft: the author's job of making work reviewable, and the reviewer's job of reviewing it well, are different skills that meet in the same thread, and you need both. It climbs from the mindset that review is a conversation rather than a gate, through the concrete mechanics of writing a small PR and reviewing it for correctness, design, and security, into the harder human work of receiving criticism without flinching and keeping asynchronous work moving, and out to shaping how an entire team reviews. The later rungs assume the earlier ones, you cannot review for design before you can review for correctness, you cannot keep async review fast if your PRs are unreviewable, and you cannot build a review culture until you have personally mastered both sides of the table. Each rung names a cluster of ideas and a handle: a concrete artifact that proves you own it.

Rung 1, Beginner Review Is a Conversation, Not a Gate.

Cluster: The purpose and the social contract of review

Code review feels, to the newcomer, like an exam you submit to a judge, you write code, an authority pronounces it good or bad, and the approval is the grade. That framing poisons everything downstream, on both sides. Review is not a gate where a gatekeeper passes verdict; it is a conversation between two people who both want the same thing, which is good software shipped without nasty surprises. Its real purposes are plural and worth naming: catching defects before they reach users, yes, but also spreading knowledge so the change isn't understood by exactly one person, building shared ownership so the codebase belongs to the team rather than to islands, and teaching, junior to senior and senior to junior, through the most concrete medium engineering has, which is real code in real context. When you hold the conversation framing, an "approve" stops being a grade and becomes what it actually is: a shared commitment, where the reviewer is saying "I'm willing to put my name next to this merging too."

The other half of this rung is the social posture that makes the conversation survivable: the author is not their diff. A comment on the code is information about the code, not a referendum on the person who wrote it, and both sides have to hold that or review becomes a status fight. The reviewer practices it by commenting on the code, not the coder ("this loop allocates every iteration," not "you don't understand allocation"). The author practices it by not hearing every note as an accusation. And both sides honor the contract that "looks good to me" without actually reading the change is a quiet lie that defeats the whole point, an approval you didn't earn by reading is worse than no approval, because it launders unreviewed code with a name. This rung is unglamorous and it is load bearing: every mechanical skill above it sits on top of the question "what is this conversation for, and who am I being in it?"

Handle: Write a short statement, in your own words, of the four purposes review serves on your team and one sentence on how you'll separate "comment on the code" from "judgment of the coder" the next time you review and the next time you're reviewed.

Rung 2, Beginner Writing a PR Someone Can Actually Review.

Cluster: Scope, description, and self review as the author's craft

Most bad reviews are caused by bad pull requests, and the author controls that entirely. A reviewable PR has three properties the author builds in before anyone else looks. First, scope: it does one logical thing. Bundling a feature, an unrelated refactor, and a formatting sweep into one diff forces the reviewer to untangle them in their head and guarantees a shallow review, because a 2,000 line mixed diff is not a request for review, it is a request for a rubber stamp, and most reviewers, under pressure, will give it. Second, a description that carries the why: what problem this solves, what approach you took, what you deliberately left out, and a link to the ticket. The diff shows what changed; only the author can supply why, and a reviewer who has to reverse engineer intent from code reviews slower and worse. Third, you tell the reviewer where to start and what kind of feedback you want, "the tricky part is the retry logic in client.ts; I'm unsure about the backoff" routes attention to where it pays off.

The discipline that ties these together is self review: you read your own diff in the same web interface the reviewer will use, before requesting anyone. This single habit catches an astonishing fraction of what reviewers would otherwise waste a round trip on, the leftover debug print, the commented out experiment, the console.log, the file you didn't mean to stage, the TODO you meant to resolve. Reading your change as a stranger would also reveals where it's confusing, and that's the cheapest moment to add a clarifying comment or restructure. The author's mindset shift here is ownership of the reviewer's time: every minute you spend making the diff smaller, the description clearer, and the noise lower is repaid many times over in faster, deeper review and fewer round trips. Marking work as draft when it isn't ready, rather than requesting review on a half built change, is part of the same respect.

Handle: Take a real change and produce a reviewable PR: scoped to one logical thing, with a description stating problem/approach/what was left out, a linked ticket, and a note on where to start, plus a written list of at least three things your self review pass caught before you requested anyone.

Rung 3, Novice Reviewing for Correctness First.

Cluster: Does it do what it claims, and not what it shouldn't

Once you can author a reviewable diff, you have to be able to review one, and the first job, before design, before style, before anything cosmetic, is correctness. Correctness review starts by reading the change against its stated purpose: the description says it does X, so does the code actually do X, and only X? You trace the main path the way the program will execute it, not the way the diff is laid out, because the order of hunks in a PR is not the order of execution. Then you go hunting at the boundaries, because that's where correctness dies: what happens when this collection is empty, this value is null, this number is the maximum, this string is enormous, this input is hostile? You look for the classic defects a careful reader can see on the page, the off by one, the error that's caught and silently swallowed, the file or connection opened but never closed on the failure path, the condition that's inverted, the await that's missing.

The second half of correctness review is the tests, and the trap is approving because tests exist. You read the tests to confirm they actually exercise the new behavior, that they'd fail if the code were wrong, rather than asserting something trivially true or testing a path the change didn't touch. For the genuinely tricky logic, you don't trust that it works; you mentally execute it, or pull the branch and run it, or ask the author to walk you through a case you can't follow. Crucially, this rung demands a distinction you'll lean on for the rest of the ladder: "this is wrong" versus "this is not how I would do it." Only the first is a correctness issue. Conflating them, raising your stylistic preference with the urgency of a bug, is the single most common way reviewers lose authors' trust and slow the team. Correctness review is where you earn the right to be listened to, by being right about things that matter.

Handle: Review a real diff for correctness only: trace the main path, write down the edge cases you checked (empty/null/max/concurrent/hostile), assess whether the tests would actually fail if the code were wrong, and produce at least one comment that names a correctness issue at a specific line, kept strictly separate from any "I'd do it differently" preference.

Rung 4, Novice Labeling Feedback by Severity, Nits, Questions, and Blockers.

Cluster: Making the weight of every comment explicit

A review thread is a stream of comments of wildly different weights, a typo, a genuine question, a proposed improvement, a must fix bug, and if the author can't tell which is which, they either treat everything as mandatory (slow, resentful) or treat everything as optional (and miss the blocker). The fix is a convention both sides understand: label every comment by severity. The common vocabulary, which many teams adopt explicitly, runs roughly: a nit is a minor preference the author can take or leave; a question means you genuinely don't understand and want to learn, not a rhetorical "why on earth did you"; a suggestion is a better approach you're proposing without demanding; and a blocker (sometimes "must" or "needs change") means this has to change before merge, and you say why, because an unjustified blocker is just an order. Some teams formalize this further with conventional prefixes, but the principle matters more than the exact words: the author should never have to guess how much a comment weighs.

The labeling discipline has a layout dimension too. Don't let ten nits read as a wall of mandatory work, say "all nits, none blocking" up top, or batch them. And never bury a real blocker in the middle of a stack of whitespace comments where it drowns; surface the things that block merge so they're impossible to miss. The author's side of this rung is reading the labels correctly and acting accordingly: fix the blockers, weigh the suggestions on their merits, answer the questions, and feel free to decline a nit with a single word ("skipping, prefer to keep consistent with the file") without guilt or argument. When both sides honor the convention, the review compresses: the author knows exactly what stands between them and merge, the reviewer's preferences don't masquerade as requirements, and the round trips drop because nobody is guessing intent. This is the rung that converts the correctness eye of Rung 3 into feedback an author can act on cleanly.

Handle: Take a review you wrote (or write one) and tag every comment with an explicit severity, nit / question / suggestion / blocker, with a one line justification on each blocker, then as the author, write the disposition of each: fixed, declined with reason, answered, or pushed to follow up.

Rung 5, Intermediate Reviewing for Design Without Becoming a Blocker.

Cluster: Reviewing above the line, and knowing when to let go

Above correctness sits design: not "is this line right" but "does this change fit the system?" Design review asks whether the new code sits at the right layer, names things so the next reader understands them, introduces the right abstractions rather than premature or leaky ones, couples things that should stay independent, and avoids painting the team into a corner that's expensive to back out of later. The skill is to raise these as tradeoffs framed as questions, not verdicts handed down, "this reaches into the database directly from the controller; was that deliberate, or would a repository keep the layers clean?" invites reasoning, where "this is wrong, use a repository" invites a fight. Design concerns are higher leverage than correctness nits because a structural mistake compounds: it shapes every change built on top of it. So they're worth raising early, even on a small PR, when the pattern will be copied.

But design review is where good reviewers most often become the bottleneck, and the antidote is calibration: knowing when a design concern blocks merge and when it's a follow up. A correct, working, time sensitive change should not be held hostage to a debate about the perfect architecture, especially when the imperfect version is reversible and the author's judgment is reasonable even if it isn't yours. The mature reviewer says so explicitly, "non blocking, but I think we'll regret this coupling; let's file a ticket", which records the concern without stalling the work. This requires the hardest distinction on the ladder: a design flaw that will genuinely hurt versus a design preference that is merely yours. Authors own the decisions inside their reasonable judgment; a reviewer who overrides every choice teaches the author to stop thinking and just wait for instructions, which is worse for the team than a slightly imperfect but owned design. Resisting scope creep in your review, not demanding the PR also fix three adjacent things you noticed, is the same discipline pointed inward.

Handle: Review a real diff for design: raise at least one structural concern framed as a tradeoff question rather than a verdict, and explicitly mark each design comment as blocking or non blocking/follow up with your reasoning, including at least one place where you consciously let the author's reasonable choice stand even though you'd have done it differently.

Rung 6, Intermediate Receiving Feedback Without Defensiveness.

Cluster: The author's hardest skill, responding to criticism well

Everything so far has a reviewer heavy center of gravity; this rung is the author's, and it's the one that quietly wrecks careers and teams when it's missing. Receiving review well starts with a reframe: a comment on your code is information about the code, not a verdict on you, and the sting you feel is ego, not data. The discipline is to read the whole review before replying, so you respond to the shape of it, not to the first note that stung, and to assume good intent even when the wording is curt, because most curtness is haste, not contempt. Then you sort the feedback into three piles, because they demand different responses and treating them all the same is the failure mode. There's feedback you should simply act on (the catch, the better idea, the thing you missed). There's feedback you should push back on, with reasons and evidence, because the reviewer is wrong or missing context, and pushing back is not defensiveness; capitulating to feedback you believe is wrong is its own failure, because it ships code you think is broken to avoid a hard conversation. And there's feedback that's a genuine misunderstanding, where the right move is to clarify, not argue.

The behaviors that distinguish a graceful receiver are concrete and observable. You don't perform agreement you don't feel, a stream of "good point!" that you don't mean trains reviewers to distrust you. You don't relitigate points that were already decided, and you don't let ego inflate a thirty second change into a three day standoff over who's right. When a comment is unclear, you ask what the reviewer means instead of guessing wrong and arguing past each other for two rounds. You thank reviewers for real catches, genuinely, because a reviewer who finds your bug just saved you from an incident. And you separate the question "is this suggestion correct?" from "do I want to admit I was wrong?", the second is irrelevant and the conflation is what makes smart people defend bad code. This rung is the human counterweight to all the reviewing rungs: a team full of excellent reviewers and defensive authors ships slowly and miserably.

Handle: Take a real review you received (or a hard one) and write your dispositions: for each comment, mark act on / push back with reasons / clarify, draft the actual response you'd post for one of each, and identify one place where your first instinct was defensive and what you'd write instead.

Rung 7, Advanced Reviewing for Security, Edge Cases, and Failure Modes.

Cluster: The adversarial lens, applied where the risk actually lives

Correctness review asks "does it work?"; this rung asks "how does it break, and who gets hurt?", and it brings a deliberately adversarial posture to the changes that deserve it. The security eye looks for the recognizable danger families at trust boundaries: untrusted input flowing into a query, a shell command, an HTML template, or a file path without validation or escaping; a missing authorization check on an endpoint that assumes the caller is allowed; a secret, key, token, password, about to be committed to history where it lives forever; sensitive data being logged or returned where it shouldn't be. You watch the data flow from outside the system to inside, because that crossing is where most vulnerabilities live. The failure mode eye asks what happens when things go wrong rather than right: the write that half completes and leaves inconsistent state, the request that's retried and double charges because it isn't idempotent, the unbounded input that exhausts memory, the two concurrent callers racing on shared state, the dependency that times out and takes the whole request with it.

The mark of skill here is not paranoia but targeting, knowing which changes deserve this scrutiny and which don't, so you spend rigor where risk lives instead of treating a copy tweak like a payment path. You weigh blast radius explicitly: if this is wrong, how bad is it, how many users are exposed, can it be exploited or only stumbled into, and is it reversible? A bug in an internal admin tool used by three people is a different severity than the same bug on the public signup path, and your review intensity should track that. You also check the edges the author tested past, the empty collection, the single element case, the timezone and daylight saving boundary, the maximum and the off by one beyond it, the Unicode in the name field, the concurrent access nobody simulated, because authors test the happy path they were thinking about, and the bug hides in the case they weren't. This rung depends on the correctness foundation of Rung 3 but extends it from "the case the author considered" to "the case an adversary or an unlucky production moment will find."

Handle: Review a change that touches a trust boundary or external input and produce a focused security/failure mode pass: name the specific risks (injection, missing authz, leaked secret, race, non idempotent retry, unbounded input) you checked for, the edge cases you probed beyond the author's tests, and an explicit blast radius assessment of the worst comment you raised.

Rung 8, Advanced Async Review Etiquette and Keeping Work Moving.

Cluster: Review as a fast, low friction loop across time and people

Review is almost always asynchronous and distributed, different time zones, different focus blocks, constant interruption, and the difference between a team where review is a fast loop and one where it's a stalled queue is mostly etiquette, not talent. The reviewer's side: respond within a predictable window the team agrees on, because a change blocked on review for two days is two days of value not shipped and an author context switched away from their own work. Do a full pass rather than dribbling three comments now and three tomorrow, which forces the author to re engage repeatedly and stretches a one hour review across a week. And state your verdict unambiguously, approving, requesting changes, or just commenting, so the author is never stuck guessing whether they're cleared to merge; an ambiguous review is a silent block. The author's side: batch your responses instead of replying comment by comment in real time, resolve threads when you've addressed them so the reviewer sees what's left, and re request review explicitly rather than assuming the reviewer is watching. Don't make a reviewer re read a 40 file diff to find the three things you changed, point them at the delta.

The meta skill of this rung is recognizing when async has failed and switching channels. When a thread has gone four round trips and the two of you are clearly talking past each other, or the disagreement is really about a design judgment that needs interactive reasoning, you abandon the comment box and get on a call, and then, crucially, you write the outcome back into the PR so the decision is recorded for the next reader and not lost in a hallway. The other behavior that defines a good async citizen is unblocking before extending: a teammate's finished change waiting on your review is worth more to the team than your own half finished one, so you clear your review queue before starting new work. This rung depends on Rung 2, async review only stays fast if the PRs are small and self reviewed in the first place; an unreviewable diff turns every etiquette rule into damage control. Speed and quality are not opposites here; the friction this rung removes is friction that was never buying you quality, only delay.

Handle: Document your async review loop on a real PR: as reviewer, a single full pass review with an explicit verdict and a stated response time expectation; as author, batched responses with resolved threads and an explicit re request; and one case where you (or you'd) escalate a stalled thread to a call and write the outcome back.

Rung 9, Expert Shaping Reviewable Work Before the First Line.

Cluster: Designing the review surface before you write the code

The expert insight is that reviewability is decided before any code exists, in how you carve the work. The most reviewable pull request is not the one you cleaned up afterward, it's the one that was planned to be small. Faced with a large feature, the expert decomposes it into a sequence of independently reviewable, independently shippable changes, each with a single job, each building on the last: a stacked or chained series rather than a single monster diff dumped at the end of a two week branch. Each link in the chain can be reviewed thoroughly in one sitting, merged on its own, and reasoned about in isolation, and a reviewer who can hold the whole change in their head reviews far better than one drowning in it. A close cousin is separating mechanical changes from behavioral ones: a rename, a file move, or a formatting pass that touches 200 files should be its own PR the reviewer can trust at a glance, so the behavioral change it would otherwise have buried is reviewed for real instead of skimmed past the noise.

The other half of this rung is sequencing the conversation, not just the diffs. When an approach is expensive to build and a reviewer might reject the whole direction, you send a small design pull request, a sketch, or an RFC to get architectural agreement before sinking days into code, because the worst review outcome is a correct, well tested, beautifully described PR that a reviewer fundamentally disagrees with the premise of, after the work is done. You treat commit history and PR boundaries as a communication medium, ordering and grouping changes so they tell the story of how the system evolved. The unifying goal is to make the cost of reviewing your work small enough that thorough review is the path of least resistance, because a reviewer facing a small, clear, well sequenced change will review it well, while the same reviewer facing your 2,000 line surprise will rubber stamp it and you'll both pretend that was review. This rung is the author side mastery that makes every reviewer side rung above it actually achievable.

Handle: Take a multi day feature and produce a review plan before writing it: the decomposition into a sequence of independently shippable PRs (with each one's single job), which mechanical changes you'll split out, and whether/what early design PR or RFC you'd send to lock the approach before building, with one sentence on how this lowers the reviewer's cost.

Rung 10, Master Building a Review Culture That Scales.

Cluster: Shaping how an entire team reviews so quality and speed rise together

The master no longer optimizes their own reviews; they shape the system so everyone's reviews get better and the team stops trading quality against speed. That starts with explicit, written norms, because culture that lives only in senior heads dies with turnover and confuses every new hire: what blocks merge versus what's advisory, expected response times, the comment severity convention from Rung 4, what changes get a heavy review versus a light one, who must approve what. Writing it down turns a hundred individual judgment calls into a shared standard people can learn and lean on. Alongside norms, the master deletes whole categories of friction with automation: auto formatters and linters so no human ever comments on style again, CI gates so no one can approve code that doesn't build or pass tests, ownership rules (like CODEOWNERS) so the right experts are pulled into the right changes automatically. Every class of comment a machine can make is a class of comment that should never consume human review attention.

The deeper master work is human and exemplary. Because juniors calibrate their own defensiveness off the most senior person in the room, the master models receiving criticism gracefully on their own PRs, visibly thanking a junior for a catch, visibly changing their mind, which does more to build a healthy review culture than any document. They mentor reviewers up the ladder, pulling them from nitpicking toward correctness, design, and security thinking, and they watch for the structural pathologies: the single reviewer who's become a bottleneck, the PRs that sit for days, the rubber stamp approvals that mean review has quietly stopped happening. And they can make the business case to a deadline pressured manager: that review time is cheaper than the production incidents, the on call pages, and the rewrites it prevents, and that the team should be measured by whether good code merges fast and bad code gets caught, not by approval speed or comment counts, both of which are easy to game in ways that make the system worse. This rung folds every prior one, purpose, authoring, correctness, severity, design, receiving, security, async, decomposition, into the design of a system where doing review well is the default, not the heroic exception.

Handle: Author a one page review standard for a real or hypothetical team: the written norms (what blocks merge, response time expectation, severity convention, heavy vs light review criteria), the automation that removes friction (format/lint, CI gates, ownership rules), a note on how you'll model graceful receiving as a senior, and a short defense of review time's cost against a deadline pressured objection.


Part 4. High Level Lesson.

Code Review, Both Sides: Giving and Receiving Review That Ships Better Software.

Code review is the most frequent collaboration most engineers ever do, and almost nobody is taught it, we learn the tools (the PR, the approve button, the comment box) and improvise the human part, badly, for years. This is a ten level mini course that treats review as a learnable, two sided craft: the author's job of making work reviewable, and the reviewer's job of reviewing it well. After level 10 you will be able to write PRs that get reviewed fast and deeply, review for correctness/design/security with calibrated rigor, receive feedback without ego wrecking it, keep async work moving instead of stalling, and shape both your own work and a whole team's culture so that good review is the default rather than a heroic exception.

The levels build strictly on each other. You can't review for design before you can review for correctness. You can't keep async review fast if your PRs are unreviewable. You can't build a review culture until you've personally mastered both sides of the table. Read it in order.

How to use this lesson: Read it top to bottom once, then use it as a reference to talk through with your own recent PRs, as author and as reviewer. Ask to be quizzed on the pitfalls; they're the fastest way to spot where you're actually operating versus where you think you are.

The 10 Level Map.

Level 1, Review Is a Conversation, Not a Gate.

Capability: You separate the person from the code, understand review's four real purposes, and know what an approval actually commits you to.

Cluster: the exam model vs. the conversation model; the four purposes of review; what "approval" means; the LGTM without reading anti pattern; the author is not their diff social contract; both sides as learnable skills.

Teaching

The newcomer's instinct is to treat review as an exam: you submit code, an authority grades it, the grade is the approval. This framing poisons everything downstream. Authors either over explain defensively or capitulate silently to feedback they think is wrong. Reviewers either become gatekeepers (turning every preference into a blocker) or rubber stampers (approving to be nice, to avoid conflict, or because they're out of time), two failure modes that look opposite but share a root cause: treating review as a social transaction rather than a technical one.

The better model is a co pilot running a pre flight checklist with you. The author knows the code best; the reviewer brings fresh eyes and a different list of things that tend to go wrong. Neither is grading the other, both want the same outcome, which is shipping good software without nasty surprises. Under this model, review has four real purposes, and leading with only the first one is what produces the exam framing:
Catch defects before users do, but review is one layer in defense in depth (alongside tests, CI, staging), not the last line of defense. That reframe takes pressure off both sides.
Spread knowledge so a change isn't a one person island, every codebase has areas only one person understands; review forces at least one more person to understand each change well enough to approve it, and reviewers often learn something from the author's choices too.
Build shared ownership, reading code carefully enough to approve it creates real investment in it; code only ever touched by one person tends to drift into private idioms.
Teach through real code in real context, no document teaches like a comment on code you actually wrote, in both directions (senior to junior and junior to senior).

Approval is a shared commitment, not a formality or a favor. Pressing "approve" says: "I have read this carefully enough to believe it's ready to live in the codebase, and if it causes a problem, that's partly on me too." An approval you haven't earned by reading, rubber stamping, the LGTM without reading anti pattern, isn't neutral. It's an active act of lending your credibility to something you don't understand, and if it becomes the norm, the whole review process becomes theater: authors stop writing good descriptions, reviewers stop blocking on real concerns, and nobody notices the slow deterioration until something goes badly wrong. The honest alternative to a rushed rubber stamp is saying so: "I skimmed this and it looked okay, but you may want another reviewer."

The single most practically important idea in the whole ladder: the author is not their diff. A comment on the code is information about the code, not a referendum on the person. "This loop allocates every iteration" is information; "you don't understand allocation" is an attack, even unintentionally. Practice the test on both sides, before writing a comment, ask "is this about the code or the person?"; before reacting to one, remind yourself "this is about my diff, not about me." Both giving and receiving review well are learnable skills, not fixed personality traits, believing that is the precondition for getting better at either.

Prove it: Write a short statement, in your own words, of the four purposes review serves on your team and one sentence on how you'll separate "comment on the code" from "judgment of the coder" the next time you review and the next time you're reviewed.

Level 2, Writing a PR Someone Can Actually Review.

Capability: You produce reviewable PRs by design, scoped, described, self reviewed, so a reviewer's fresh eyes are spent on substance, not archaeology.

Cluster: scope as one logical thing; the description's four components (problem, approach, what was left out, ticket link); signposting where to start and what feedback you want; self review as the highest leverage author habit; draft status.

Teaching

Most bad reviews trace back to bad pull requests, and the author controls that entirely. A reviewer facing a 2,000 line, undescribed diff isn't being asked to review, they're being asked for a rubber stamp, and most reasonable, busy people will comply. A reviewable PR has three properties the author builds in before anyone looks.

Scope: the PR does one logical thing. This doesn't mean one file, a feature can span a dozen files and still be coherent, it means a reviewer can hold a single purpose in their head while reading every hunk. The kitchen sink PR (feature + refactor + formatting sweep) forces the reviewer to untangle purposes they can't separate, and specifically it hides whether any given line is behavioral or purely mechanical, which means the reviewer either reads everything at maximum, unsustainable attention, or (realistically) skims and approves. Splitting feels slower; it isn't. A 300 line PR reviews in 20 minutes; a 900 line bundle of three changes reviews in three days, shallowly.

Description carries the why, which the diff cannot show. Four components: the problem (what was broken/missing, with stakes, not "add rate limiting" but "the login endpoint has no throttling, so credential stuffing can hit thousands of passwords per second"); the approach (what you did and, critically, what you considered and rejected, because that tells the reviewer why a tradeoff was made); what you left out (explicitly naming out of scope items prevents reviewers from blocking over things you already know about); and the linked ticket (one click to full context, and makes the PR auditable months later). A description that just restates what the diff already shows is a failure in the other direction, cut anything the reviewer could learn by reading the code.

Signposting: tell the reviewer where to start (large PRs often have a natural reading order the file list doesn't reveal, "start with schema.ts, everything else follows from it") and what kind of feedback you want ("mainly correctness on the Redis interactions; structure is already agreed"). This routes their limited attention to where it pays off.

Self review is the discipline that ties it together and the step most authors skip: read your own diff in the review tool itself (not your editor, which renders code with context you have and the reviewer doesn't) before requesting anyone. This reliably catches debug prints, commented out blocks, stray staged files, unresolved TODOs, and, the most valuable catch, places that are clear to you but will confuse a stranger. If your self review pass finds nothing, you read too fast.

Use draft PR status to signal "not ready for a full pass", requesting review is a representation that the work is complete and self reviewed; treat that representation seriously.

Prove it: Take a real change and produce a reviewable PR: scoped to one logical thing, with a description stating problem/approach/what was left out, a linked ticket, and a note on where to start, plus a written list of at least three things your self review pass caught before you requested anyone.

Level 3, Reviewing for Correctness First.

Capability: Before design, before style, you can determine whether code does exactly what it claims and nothing else, and you can tell "wrong" from "not how I'd do it."

Cluster: purpose match; tracing the main path in execution order, not diff order; hunting boundaries (empty/null/max/huge/hostile); classic on the page defects; reading tests as contracts (coverage vs. efficacy); the wrong vs preference distinction.

Teaching

A diff is a contract: it promises to do X, not do Y, release what it acquires, and report failure honestly. Correctness review reads that contract against its stated purpose, not against your taste, not against ideal architecture. It comes first because a beautifully designed system that silently gives wrong answers is worse than an ugly one that works, and because mixing correctness hunting with design/style critique produces blur, half examining everything, fully examining nothing.

Start by reducing the PR description to one sentence: what does this claim to do? Then ask two things: does the code do this, precisely, and does it do only this (unintended side effects are often bugs)?

Trace the main path the way the program executes it, not the order hunks appear in the diff, diff order has almost nothing to do with runtime order. Find the entry point, write the call chain on paper, and follow it end to end before looking at anything else. This is the single most skipped mechanical skill and the one most likely to catch what matters.

Hunt at the boundaries, because correctness dies at the edges, not in the middle of the happy path: empty collections (divide by zero, nonsense minimums), null/missing values (is "can't be null here" a structural guarantee or just the author's head assumption?), maximum values (off by ones cluster here), huge input (does the code assume small scale?), and hostile input (a preview of level 7, has the author considered a non cooperative caller?).

Train your eye on the classic on the page defects: the off by one ( where belongs, "up to and including" vs "up to but not including"); the swallowed error (caught and ignored, or caught too broadly, so a failure continues silently); the resource leak (opened but not closed on the failure path, a problem structured languages solve with with/defer/try with resources, but which still shows up); the inverted condition (a guard written backwards, often invisible because the surrounding code looks totally normal); and the missing await in async code.

Then the tests. The trap is approving because tests exist. The real question is test efficacy, not test coverage: would this test fail if the code were wrong? A test asserting passes on a wrong value. A test that a sorted list's first element is smallest passes even if the sort is reversed, provided that element happens to be smallest anyway. Read every assertion adversarially; for tricky logic, mentally execute it or pull the branch and run it, review standard is correctness confidence, not review speed.

The load bearing distinction that governs your credibility for the rest of the ladder: "this is wrong" vs. "this is not how I'd do it." "Wrong" requires a nameable scenario, "if the cart is empty, line 47 divides by zero." "Not how I'd do it" is a correct implementation you'd have shaped differently. Conflating them, raising taste with the urgency of a bug, is the single fastest way to lose an author's trust, because once they catch you calling a preference a bug, your real "this is wrong" comments stop landing. Force the scenario test on every comment before you write it.

Prove it: Review a real diff for correctness only: trace the main path, write down the edge cases you checked, assess whether the tests would actually fail if the code were wrong, and produce at least one comment naming a correctness issue at a specific line, kept strictly separate from any "I'd do it differently" preference.

Level 4, Labeling Feedback by Severity: Nits, Questions, Blockers.

Capability: Every comment you write carries an explicit, honest weight, so authors never have to guess what's mandatory.

Cluster: the four tier vocabulary (nit / question / suggestion / blocker); layout discipline (lead with blockers, don't let volume manufacture urgency); the author's disposition of each labeled comment; how labeling compresses the review loop.

Teaching

An unlabeled review thread forces the author to infer weight from tone, comment length, or the reviewer's reputation, an unfair cognitive load that lets terse senior engineers sound optional and verbose reviewers sound urgent, while an important concern gets buried under a pile of style notes. The fix is a shared vocabulary applied to every comment, before it's sent.

Nit: a take it or leave it preference. The code is correct; the reviewer would just phrase it differently. Explicitly non blocking, the author can decline with one word, no guilt.

Question: a genuine request for understanding, not a rhetorical challenge dressed up with a question mark. The test: would you actually update your view based on the answer? If you'd say "still not acceptable" regardless, it's a blocker in a costume, not a question.

Suggestion: a proposed improvement the reviewer believes matters but doesn't require for merge. The author should weigh it on its merits, not comply or refuse reflexively, this is where the most interesting reviewer author dialogue happens.

Blocker / must: must change before merge, and it must carry a stated reason. An unjustified blocker is just an order. The why is not ceremony, it forces the reviewer to check their own conviction, gives the author enough to fix it correctly, and makes the call legible to a third party later.

The exact prefix words don't matter (/, emoji, brackets), what matters is that every comment carries a legible, consistent signal. Layout discipline matters as much as labels: lead with blockers in the review summary before any inline comment, and never let volume manufacture false urgency, eleven nits and one blocker should feel like one blocking issue, not eleven problems.

The author's side is disposing of every comment with a clear response: fix blockers (or surface disagreement with reasons, never silently ignore); weigh suggestions and decline with one sentence if declining; answer questions (and consider whether the answer belongs as a code comment); acknowledge nits with "fixed" or "leaving as is." This convention compresses the whole loop, without it, an ambiguous comment costs a full async round trip (potentially a day) just to clarify weight; with it, the author triages in thirty seconds.

Prove it: Take a review you wrote (or write one) and tag every comment with an explicit severity, with a one line justification on each blocker, then, as the author, write the disposition of each: fixed, declined with reason, answered, or pushed to follow up.

Level 5, Reviewing for Design Without Becoming a Blocker.

Capability: You review above the line, does this fit the system?, framing concerns as tradeoff questions, and you calibrate when a design concern actually justifies blocking merge.

Cluster: the five design dimensions (layering, naming, coupling, abstraction level/timing, one way door decisions); tradeoff questions vs. verdicts; the bottleneck trap; blocking vs. follow up calibration; the flaw vs preference distinction; resisting reviewer scope creep.

Teaching

If correctness review checks whether each brick is sound, design review asks whether the bricks are in the right wall, whether the new code sits at the right layer, whether it's named honestly, whether it couples things that should stay independent, whether it introduces the right abstraction (or a premature or leaky one), and whether it paints the team into an expensive to reverse corner. None of that shows up in a per line check; a structural mistake compounds because every future change built on top inherits it, which is why design concerns are higher leverage than nits, raising one on a small PR, before the pattern gets copied, is cheap; raising it on the hundredth instance is not.

The five dimensions, concretely: layering (does logic leak across boundaries, a controller hitting the database directly?); naming (does the name tell the truth about what the code does, or will the next reader trust a lie?); coupling (is a dependency inherent to the problem, or incidental, a function that imports a large object to use one field?); abstraction (premature, introduced before two concrete cases justify it, or leaky, callers still need to know the internals?); and one way vs. two way doors (schema changes, public APIs, wire formats, expensive or impossible to reverse, so they deserve deliberate attention even if not an automatic block).

The core skill is framing concerns as tradeoff questions, not verdicts. "This is wrong, use a repository" is a verdict, it assumes you've weighed tradeoffs you may not actually know about (time pressure, a deliberately temporary decision) and it invites a fight. "I see the controller querying directly, was that intentional, or would a repository keep the layering clean?" invites reasoning and is epistemically honest about what you might be missing, while still surfacing the concern.

Design review is where good reviewers most often become the bottleneck, because unlike a bug, a design concern rarely has one clean resolution, reasonable people can disagree about how much improvement is warranted, and the PR can sit and accrue rounds while an architecture debate consumes more energy than the original work. The antidote is calibration: is this a flaw that will cause real, compounding pain, or a preference that's merely yours? The test for a flaw: can you name the specific concrete bad outcome? "This will make it impossible to test X without spinning up Y, causing Z" passes; "I find this less clean" doesn't. Conflating preference with flaw teaches the author to stop making judgment calls and just wait for your instructions, worse for the team than a slightly imperfect but owned design.

Once you've found a real concern, decide blocking vs. follow up explicitly, never leave it ambiguous: is the design actually incorrect or dangerous (not just suboptimal)? Will the pattern compound if it ships? Is it a one way door? Can the fix land within the current PR's scope without expanding it? If any answer is no, it's very likely non blocking, name the concern, mark it explicitly non blocking, and file a follow up ticket so it doesn't just evaporate ("reversible" governs whether to block, not whether the concern gets addressed). Finally, and non optionally: find at least one place to explicitly let the author's reasonable choice stand even though you'd have done it differently, this signals genuine engagement rather than pattern matching for departures from your own style. And resist reviewer scope creep: adjacent problems you notice while reviewing are not this PR's job to fix.

Prove it: Review a real diff for design: raise at least one structural concern framed as a tradeoff question rather than a verdict, and explicitly mark each design comment as blocking or non blocking/follow up with your reasoning, including at least one place where you consciously let the author's reasonable choice stand.

Level 6, Receiving Feedback Without Defensiveness.

Capability: You treat a review comment as a sensor reading on your code, not a verdict on you, and you can prove it by how you actually respond, not just how you feel.

Cluster: the biology of being reviewed; reading the whole review before reacting; the three piles (act on / push back / clarify); capitulation as the opposite failure to defensiveness; observable graceful receiver behaviors; the ego vs data separation.

Teaching

A review comment is a smoke detector, not a judge, it says something tripped, not that you're a bad cook. The sting you feel when your code is questioned is a real, biological threat detection response (your brain doesn't cleanly distinguish "a colleague flagged a missing null check" from "the group is questioning my standing"), which is why the first draft of your response is usually generated by threat detection, not engineering judgment, and often shouldn't be sent.

The single most useful mechanical habit: read every comment before responding to any of them. Reviews have shape, five nits, one real structural concern, a genuinely positive note, and reacting to the first sting means you respond to bark instead of the forest, missing context that might reframe the whole thing (including gratitude, which is a much better state to answer from than defensiveness). Assume good intent by default: curtness in review comments is overwhelmingly haste, not contempt.

Sort every comment into one of three piles before acting: act on (a real catch, fix it cleanly, and actually thank the reviewer when it mattered, not performed politeness); push back with reasons (the reviewer is wrong or missing context, this is not defensiveness, it's the responsible move, because shipping code you believe is broken to avoid an argument is its own failure; state your reason, not your feeling); clarify (you genuinely don't understand, ask, rather than guessing the least or most threatening interpretation and arguing against your own guess). The trap on pile 2: your gut's first instinct after a sting is almost always "the reviewer is wrong", steelman their position before you commit to push back; if the steelman reveals a point, you've migrated to pile 1.

The mirror image failure to defensiveness is capitulation: changing code you believe is wrong just to end the conversation, because the reviewer is senior or persistence feels easier than a hard conversation. Capitulation ships code nobody believes in and quietly resents; the test for whether to push back isn't confidence or seniority, it's whether you have an articulable reason, if you do, you're obligated to say so.

Observable behaviors that mark a graceful receiver: no performative agreement ("great point!" you don't mean trains reviewers to distrust your responses); don't relitigate settled team decisions inside a review thread; don't let a thirty second fix balloon into a three day standoff over being right; ask when unclear instead of guessing and arguing past each other; and genuinely thank reviewers for real catches.

The one separation that resolves most defensive reactions before they become responses: "is this suggestion correct?" is an engineering question with an answer that doesn't care about your feelings. "Do I want to admit I was wrong?" is an ego question, completely irrelevant to software quality. Defensiveness is what happens when your brain substitutes the second question for the first. Catching that substitution, "am I thinking about the code right now, or my standing?", is the entire skill.

Prove it: Take a real review you received (or a hard one) and write your dispositions: for each comment, mark act on / push back with reasons / clarify, draft the actual response you'd post for one of each, and identify one place where your first instinct was defensive and what you'd write instead.

Level 7, Reviewing for Security, Edge Cases, and Failure Modes.

Capability: You bring a targeted adversarial lens to changes that touch real risk, asking not "does it work" but "how does it break, and who gets hurt", without turning every diff into a security audit.

Cluster: trust boundaries; the security risk families (injection, missing authorization, leaked secrets, sensitive data exposure, unbounded input); data flow tracing; the failure mode eye (partial writes, non idempotent retries, unbounded input, races, dependency timeouts); targeting vs. paranoia; blast radius; edges the author tested past.

Teaching

Correctness review asks "does it work?" This level asks "how does it break, and who gets hurt?", and it requires deliberately wearing the hat the author cannot wear while designing: the attacker, the automated scanner, the unlucky 3am on call engineer.

Most vulnerabilities are born at a trust boundary, the line where data crosses from a domain you control to one you don't: a new API endpoint accepting user input, a query or file operation incorporating user supplied values, a change to authorization logic, a background job processing input assembled earlier. If a diff touches none of these, keep the pass brief; if it touches one, it earns full attention.

The recognizable risk families: injection (untrusted input assembled into a query, shell command, template, or path without escaping or parameterization, the tell is any string built from parts where one part came from outside); missing authorization (the endpoint checks who you are but not whether you're allowed to touch this specific resource, authentication and authorization are different checks, and codebases frequently do the first while forgetting the second); leaked secrets (a key/token/password about to enter git history, where it's compromised forever even if later deleted); sensitive data logged or returned where it shouldn't be (a debug log capturing a full request body captures passwords from login requests); and missing input validation (no bound on size/length/depth, opening the door to resource exhaustion).

The practical technique is data flow tracing: pick up untrusted data at its entry point and follow it forward. Is it validated at entry, or only assumed valid deeper in? Parameterized or concatenated before a query? Does it get "trusted" once it's in the database, without re validation on the way back out? Where does it end up, a log, a response, a queue?

The failure mode eye covers scenarios that aren't attacks at all, just the world behaving the way it does: half completed writes leaving inconsistent state (fails after the first of two writes, is the state recoverable?); non idempotent operations on retry paths (a network timeout triggers a client retry, does the server double charge, double send, double create?); unbounded input exhausting memory or time (no ceiling on list length, file size, nesting depth); race conditions on shared state (check then act patterns where two concurrent callers both pass the check); and dependency timeouts with no bound, hanging the whole request pool.

The mark of skill here is targeting, not paranoia: applying this full pass uniformly to every diff, a copy tweak and a payment path alike, is noise, not rigor, and it makes you the bottleneck. Scan in the first thirty seconds for trust boundary surface area; reserve the adversarial checklist for what earns it.

Once you've found something, assess blast radius explicitly along four dimensions: scope (all users or a subset?), exploitability (deliberately probed, or accidentally stumbled into?), reversibility (can you undo the damage, or is data corrupted / a secret compromised?), and surface (public vs. internal). Blast radius drives severity, a high blast radius issue is a blocker; a low one might be a suggestion or ticket.

Finally, probe the edges the author tested past, they wrote the test for the case they were thinking about. Check the empty and single element collection, the boundary value and one past it, Unicode and special characters in text fields, the timezone/DST boundary in date arithmetic, and concurrent access (almost never simulated in unit tests).

Prove it: Review a change that touches a trust boundary or external input and produce a focused security/failure mode pass: name the specific risks you checked for, the edge cases you probed beyond the author's tests, and an explicit blast radius assessment of the worst comment you raised.

Level 8, Async Review Etiquette and Keeping Work Moving.

Capability: You run review as a fast relay across time zones and interruptions, clear verdicts, batched responses, explicit handoffs, and you know when to abandon text for a call.

Cluster: reviewer duties (predictable response window, full pass not dribbled comments, unambiguous verdict, unblock before extending); author duties (batch responses, resolve threads, explicit re request, point at the delta); the escalation signal and outcome writeback; dependency on level 2.

Teaching

Async review is a relay race: the PR is the baton, and every handoff, request, comment, response, re request, is a place it can be fumbled. The fumbles are rarely dramatic: a reviewer who reads three files today and three tomorrow; an author who replies comment by comment in real time so the reviewer never sees a clean state to re review; a thread going four rounds because the disagreement is really a design judgment that text can't resolve; a review that leaves substantive comments with no stated verdict, so the author guesses whether they can merge. None of this is malicious, it's the natural entropy of latency by design, and every extra round trip costs a full context switch on both sides, on top of two days of unshipped value sitting behind a stalled queue.

Reviewer duties: respond within a predictable, agreed window (not necessarily fast, predictable, so authors can plan around it); do a full pass then post rather than dribbling comments across days (the exception: a fundamental blocker found in the first ten minutes that makes the rest moot); state the verdict unambiguously, approve, request changes, or comment, chosen deliberately, never left blank, because a silent or ambiguous verdict is a silent block that the author discovers only after merging into a surprise; and unblock before extending, a teammate's finished PR sitting in your queue is worth more to the team than your own half started feature, so clear the queue before opening a new branch.

Author duties: batch your responses, read the whole review, then respond to everything together, because comment by comment real time replies notify the reviewer repeatedly for no benefit and miss patterns visible only across the full set; resolve threads you've addressed so the reviewer's return trip shows exactly what's still live; re request review explicitly, this is the most commonly skipped step and the single biggest cause of "we were both waiting on each other without knowing it," because a silent push of new commits reads to the reviewer as "still working," not "your turn"; and point at the delta, not the whole diff, a thirty second note on what moved saves the reviewer minutes of archaeology.

The meta skill is recognizing when async has failed: if a single thread has gone three plus round trips without convergence, or the disagreement is a design judgment needing interactive reasoning, the ceiling of text has been hit. The fix is a short call (fifteen minutes, time boxed), and, the step most people skip, writing the outcome back into the PR thread afterward, so the decision is recorded rather than living only in two people's memories that will later diverge.

Everything in this level assumes level 2's discipline: async etiquette is a force multiplier on a well scoped, well described PR, and damage control at best on an 800 line undescribed one. If every etiquette rule is failing, the fix is upstream, smaller PRs, better descriptions, real self review, not more process on top of an unreasonable ask.

Prove it: Document your async review loop on a real PR: as reviewer, a single full pass review with an explicit verdict and a stated response time expectation; as author, batched responses with resolved threads and an explicit re request; and one case where you escalate a stalled thread to a call and write the outcome back.

Level 9, Shaping Reviewable Work Before the First Line.

Capability: You design how a body of work will be reviewed before you write it, because the most reviewable PR is the one planned to be small, not cleaned up afterward.

Cluster: the cognitive economics of review; decomposing into independently shippable slices (schema before behavior, add before remove, scaffolding before behavior, feature flags as slice boundaries); separating mechanical from behavioral changes; the design PR / RFC as a pre commitment tool; commit history as communication; making review the path of least resistance.

Teaching

Reviewability is decided before any code exists. Review is an act of mental simulation, the reviewer builds a model of the system before and after your change, and the cost of that simulation scales with the surface area of the diff, not just its line count. This is a hard constraint of working memory, not a character flaw in reviewers; defect detection rate per line reviewed drops as diff size grows. Treating "cheap to review" as a design goal, not an afterthought courtesy, is what separates expert authorship.

The central move is decomposing a feature into a sequence of independently shippable slices, each mergeable on its own, without breaking production, without requiring the next slice to follow immediately. Think about the end state first, then work backward. Recurring patterns: schema before behavior (a migration or new field can ship with zero behavior change, the system just doesn't use it yet); add before remove (when replacing one implementation with another, both can exist briefly, then you switch traffic, then remove the old one, three small reviewable PRs instead of one large risky one); scaffolding before behavior (infrastructure with no behavior yet, so the next PR is small because the structure is already approved); and feature flagging as a slice boundary (the flag, the code behind it, and flipping it, as three separate reviewable moments). Each slice should have one job describable in one sentence, if you can't, it probably has more than one job.

A second order benefit: when a reviewer sees each slice alone, their approval means something specific; when slices are merged together, voicing doubt about one part feels like blocking the whole thing. Each merged slice also becomes a bisection checkpoint if something breaks in production.

Separately, split mechanical changes from behavioral ones. A mechanical change (rename, move, reformat, codemod) doesn't change semantics, the reviewer just verifies the transformation was applied consistently. Mixing mechanical noise with a behavioral change creates a hidden trust problem: the reviewer either reads every mechanical line in full (unsustainable) or skims it (and the behavioral change hides inside the noise they skimmed past). Any mechanical change touching more than a handful of files earns its own PR, explicitly labeled, building trust in "mechanical PR" as a category the reviewer can process fast.

Before any of this, ask whether the approach itself needs upfront agreement. The worst review outcome is a correct, well tested, beautifully described PR the reviewer fundamentally disagrees with the direction of, after the work is sunk. The remedy: a design PR (a thin, uncompiled sketch of the interface or data model that costs a reviewer thirty minutes instead of four hours) or, for bigger architectural decisions affecting multiple teams, an RFC (a structured document of problem/constraints/proposed solution/alternatives, circulated before code exists). The test for whether you need one: is this a one way door, would disagreement after building require throwing away significant work?

Within each PR, treat commit history as a communication medium, not a junk drawer of "wip"/"fix"/"fix2" but a narrative where each commit is buildable, testable, and named with intent, useful to a future engineer or a 2am on call debugger reconstructing why the code looks the way it does.

Every technique here serves one unifying goal: make thorough review the path of least resistance for your reviewer. Rubber stamping isn't a reviewer failure, it's the rational response to an unreasonable ask, so if you want real review, you make it cheaper than a careless skim, by doing the decomposition work yourself, upfront.

Prove it: Take a multi day feature and produce a review plan before writing it: the decomposition into a sequence of independently shippable PRs (with each one's single job), which mechanical changes you'll split out, and whether/what early design PR or RFC you'd send to lock the approach, with one sentence on how this lowers the reviewer's cost.

Level 10, Building a Review Culture That Scales.

Capability: You stop optimizing your own reviews and shape the system so everyone's reviews get better, quality, speed, and learning rising together instead of trading off.

Cluster: written review norms (merge criteria, severity convention, response time expectations, heavy vs light criteria, ownership rules); automation that deletes friction (formatters, linters, CI gates, CODEOWNERS); modeling graceful receiving as the senior; mentoring reviewers up the ladder; structural pathologies (bottleneck, stalled PRs, rubber stamping); the business case against metric gaming.

Teaching

A busy intersection can run on one skilled traffic director, until they go home, or a new driver arrives who's never seen their hand signals, or two experienced drivers disagree with no rule to consult. Review culture that lives only in senior heads is that intersection: it works for the team of two or eight where the seniors are in every thread, and it silently collapses as the team grows, a senior leaves, or new hires arrive with no document to learn from. The fix at scale is traffic lights, not a better traffic cop: written norms that turn a hundred individual judgment calls into a shared, learnable standard.

The norms document (short, existence matters more than length) should cover: merge criteria (what must be true, CI green, N approvals, extra sign off for sensitive paths); the severity convention from level 4, written down so "blocker" means the same thing from every reviewer; response time expectations from level 8, stated in hours, not "soon"; heavy vs. light review criteria (what earns the full adversarial pass from level 7 versus a quick sanity check); and ownership rules (who must approve changes to auth, payments, infra, otherwise informal knowledge only seniors hold).

Alongside norms, delete whole categories of friction with automation: every review comment a machine could have made is a tax on the team's scarcest resource, attention. Auto formatters eliminate the entire style comment category. Linters enforced in CI catch naming, complexity, deprecated APIs, freeing reviewers to focus on what machines can't check. CI gates are the non negotiable baseline: no one should be able to approve code that doesn't build or pass tests, because an approval on red CI is a meaningless, confusing signal. CODEOWNERS automates reviewer assignment so the right experts land on the right changes without an author needing to know the org's social graph.

The deeper, human work is modeling: juniors calibrate their own defensiveness off the most senior person in the room, almost entirely unconsciously. A senior who visibly bristles at pushback teaches that defensiveness signals confidence; a senior who visibly says "you're right, I didn't think about that path" teaches that updating on evidence is professional integrity, not weakness. This costs nothing except genuine humility on your own PRs and has an enormous return.

Mentoring reviewers up the ladder means reviewing the reviews, not just the code: when a junior's feedback is all nits and no design thinking, ask "what did you think about the fact that this function now does three things?" rather than lecturing, the goal is shifting reviewers from what's easy to see toward what actually matters, and it's one of the highest leverage uses of senior time.

Watch for three structural pathologies: the single reviewer bottleneck (one person becomes the de facto required approver for everything, and either burns out or starts rubber stamping to keep up, fixed by multiple CODEOWNERS and explicitly telling other engineers "you're qualified to approve this without me"); PRs sitting for days (diagnose whether the delay is in first response, author follow up, or re review, each has a different fix); and rubber stamp approvals, the most dangerous because they're invisible, a 20 line PR approved in under a minute with zero comments either means the code was remarkably clean or review has quietly stopped happening.

Finally, the business case: when a deadline pressured stakeholder asks "can we just skip review," the weak answer is "quality matters." The strong answer reframes review as risk mitigation proportional to blast radius, "can we afford to skip it on this specific change, given what it touches", with your written heavy/light criteria as the thing you point to instead of your own judgment in the moment. Measure the system by whether good code merges fast and bad code gets caught, never by approval speed or comment counts alone, both are trivially gameable (rubber stamping games speed; nit inflation games comment counts) in ways that make the underlying system worse while the metric looks fine.

Prove it: Author a one page review standard for a real or hypothetical team: the written norms, the automation that removes friction, a note on how you'll model graceful receiving as a senior, and a short defense of review time's cost against a deadline pressured objection.

Glossary.
Abstraction, A simplification hiding implementation behind a stable interface. Good abstractions compress complexity; premature or leaky ones add cognitive load without payoff.
Approval, A reviewer's explicit signal that a PR is ready to merge, carrying an implicit commitment that they actually read and understood it.
Asynchronous review, A review workflow where author and reviewer are not online simultaneously; demands extra care with completeness, tone, and explicit verdicts.
Authorization vs. authentication, Authentication answers "who are you?"; authorization answers "what are you allowed to do?" Security review must probe both.
Base, The branch a PR is merging into.
Blast radius, How many users/services/records are affected if a change contains a bug; drives review depth and comment severity.
Blameless culture, Post mortems and reviews focused on systems, not personal fault, making honest review possible.
Blocker, A comment that must be resolved before merge, always with a stated reason.
CI gate, An automated build/test/lint check that must pass before merge, making "it runs and passes" a precondition rather than a manual judgment call.
Calibration, The team process of aligning on what's a blocker vs. suggestion vs. nit, and how much design scrutiny fits which stage.
Capitulation, Changing code to match feedback you believe is wrong, to end the conversation rather than because you were persuaded.
CODEOWNERS, A file mapping paths to owning reviewers; automates reviewer assignment.
Cohesion, How focused a module/function is on a single responsibility.
Comment only review, A verdict that leaves feedback without approving or blocking; useful for light input, risky when it avoids committing to a verdict.
Commit history as communication, Writing commit messages that explain why, not just what, so future readers don't need the original ticket.
Conventional comment prefix, A label (, etc.) prepended to a comment so its weight is unambiguous.
Correctness, Whether code does what it's supposed to, handles errors appropriately, and fulfills its stated contract. The first lens of review.
Coupling, How much one module depends on another's internals; necessary coupling is fine, incidental coupling is a design smell.
Data flow, The path data takes through a system; tracing it surfaces unvalidated input reaching sensitive operations.
Decomposition, Breaking a large change into smaller, independently reviewable/shippable pieces.
Defensiveness, Treating review comments as personal attacks rather than information; the primary social failure mode on the receiving end.
Delta, The set of changes a PR introduces relative to base; what reviewers actually read.
Description, The PR's textual body explaining problem/approach/left out/context, everything the diff can't show on its own.
Design PR, A PR with little or no production code, proposing an architecture/interface for review before implementation is sunk.
Design review, Review above the correctness line: layering, naming, coupling, abstraction, permanence.
Disposition, What an author does with a comment: fix, decline with reason, clarify, or defer.
Draft PR, A PR explicitly marked not ready, preventing premature review requests.
DST / timezone boundary, A clock offset shift that's a classic source of date/time edge case bugs.
Edge case, An input or state at the boundary of normal operation (empty, null, max, concurrent) where code is most likely to break.
Ego vs. data, Defending a choice because you wrote it (ego) vs. because you have a reasoned argument (data); good culture trains arguing from the latter.
Error path, Code branches executed on failure; frequently under tested and under reviewed, yet where systems fail visibly in production.
Escalation, Moving a stalled disagreement to a synchronous channel, then writing the outcome back to the thread.
Fail safe vs. fail open, A system that denies access on error (fail safe/closed) vs. one that continues (fail open); security checks should default fail safe.
Follow up ticket, A tracked issue capturing valid but out of scope feedback so it isn't lost.
Gate, A required check, automated or human, a PR must pass before merging.
Good faith / assume good intent, The default assumption that comments and choices are honest, not malicious or lazy.
Happy path, The execution path assuming everything goes right; necessary but insufficient to review.
Heavy vs. light review, Review depth calibrated to risk, complexity, and reversibility.
Hunk, A contiguous block of changed lines in a diff; hunk order is not execution order.
Idempotence, An operation producing the same result whether run once or many times; critical on retried write paths.
Independently shippable, A PR that can merge and deploy without depending on another in flight PR to be safe.
Injection, Untrusted input interpreted as a command/query because data and instructions weren't separated.
Layering, Organizing code so each level only talks to adjacent levels; layering violations are a common design finding.
Linter / formatter, Automated tools enforcing style/mistakes, removing an entire category of comment from human review.
LGTM, "Looks Good To Me"; fine when earned by a genuine read, a quiet lie as a reflexive rubber stamp.
Mechanical vs. behavioral change, A mechanical change alters form without changing behavior (rename, reformat); a behavioral change alters what code does. Mixing them hides signal in noise.
Mentoring, Using review as deliberate teaching, explaining the why, not just flagging the what.
Metric gaming, Optimizing a measurable proxy (review count, comment volume) at the expense of the real goal it was meant to represent.
Nit, A minor, non blocking style/naming preference the author is free to take or leave.
Non blocking, A comment worth considering but that doesn't prevent merge.
Off by one, A boundary error: one too many/few iterations, wrong comparison operator, wrong index base.
One way vs. two way door, A hard to reverse decision (schema, public API, wire format) vs. an easily reversed one; one way doors earn more upfront scrutiny.
Path of least resistance, The default behavior when not actively choosing otherwise; expert authors make thorough review the easy default.
Performative agreement, Saying "you're right" without meaning it, to end a conversation; erodes trust over time.
Premature abstraction, An interface generalized before two concrete cases justify it; expensive to walk back.
Pull request, A proposal to merge a branch into a base branch, bundled with description, diff, and review thread.
Push back, Substantive, reasoned disagreement with a comment; healthy, distinct from defensiveness.
Question, A genuine request for clarification, not a disguised blocker.
Race condition, A bug where correctness depends on the timing/interleaving of concurrent operations.
Re request, An author's explicit signal that feedback has been addressed and another look is wanted.
Relitigate, Reopening an already settled debate without new information.
Resolve thread, Marking a comment thread complete so the reviewer sees what's still open.
Resource leak, Failing to release a held resource (file handle, connection, lock) especially on an error path.
Reviewable PR, A PR shaped for easy review: one scope, a clear description, self reviewed, manageable size.
Review bottleneck, PRs queuing faster than they're reviewed, often from too few reviewers or oversized PRs.
Review norms / standard, Written team agreements on blockers, response times, approvals required, escalation.
Request changes, A formal verdict blocking merge until the reviewer approves again; should always carry at least one blocker comment.
Reversible decision, A choice changeable later at low cost; warrants lighter scrutiny than a one way door.
RFC, A document circulated before/during implementation to collect structured feedback on a design, ahead of building it.
Round trip, One cycle of feedback becomes response becomes re check; every ambiguous or incomplete cycle adds async lag.
Rubber stamp, An approval given without a genuine read.
Scope, The set of changes a PR is intended to contain; the review contract.
Scope creep, Changes slipping beyond a PR's or a review's stated purpose.
Secret / credential, A sensitive value that must never appear in source, history, or descriptions; compromised the instant it's committed.
Self review, The author's own pass over their diff, in the reviewer's tool, before requesting review.
Severity, The weight of a comment: nit becomes question becomes suggestion becomes blocker.
Shared ownership, The norm that everyone who approves shares responsibility for what merges.
Signpost, A note guiding reviewers to where to start and what to focus on.
Stacked / chained PRs, A series of PRs each building on the last, enabling large features to ship in reviewable slices.
Suggestion, A proposed improvement, non blocking by default.
Test coverage vs. test efficacy, Coverage measures what a test executes; efficacy measures whether it would actually fail on wrong code.
Ticket / issue link, A reference connecting the PR's "what" to the tracked "why."
Time zone, Regional clock offset; a persistent source of subtle date/time bugs and of async review latency.
Trust boundary, Where data crosses from a more trusted context to a less trusted one (or back); every crossing needs validated input and checked permissions.
Unbounded input, Input with no enforced maximum size/length/depth, risking resource exhaustion.
Verdict, A reviewer's explicit conclusion: approve, request changes, or comment only.


Part 5. Review Is A Conversation.

Lesson 1, Review Is a Conversation, Not a Gate.
The framing you start with determines everything that follows: code review done as an exam produces fear, rubber stamps, and status fights; done as a conversation it catches real bugs, spreads knowledge, and builds a team that owns what it ships.

Tier: Beginner Lesson handle: A written statement of the four purposes review serves on your team, plus one sentence, from both perspectives, on separating "comment on the code" from "judgment of the coder."

Intuition.

Picture the first time you submitted a pull request to a codebase you cared about. You opened the diff, read it over once, winced at a variable name, shrugged, and clicked "Create." Then you waited. The reviewer's name sat there in the "Requested" column like a judge's nameplate on a bench. Every notification ping felt like a verdict arriving. When the comments came back, even routine ones, your stomach tightened. "Is this code bad? Am I bad?"

Now picture the reviewer's side of that same moment. They have three other things due today. They open your diff. It's eight hundred lines, no description, no ticket link. They skim it. Nothing looks obviously broken. They leave two small style notes so it doesn't look like they rubber stamped it, click Approve, and get back to their own work. Nobody's happy. The code ships with the subtle logic error neither of them caught because the reviewer never understood what the code was supposed to do.

That's the exam model. Author submits work. Judge grades it. Grade arrives. Author defends or surrenders. The exam model is intuitive because most of us have been through school, we know what submitting work to a grader feels like. But it is the wrong mental model for code review, and it poisons everything downstream.

Here is a better picture: a co pilot doing a pre flight checklist with you.

You're the pilot in command. You've done your preflight walkaround, you know the destination, you've filed the plan. Your co pilot doesn't question whether you can fly. They run the same checklist you ran, not to catch you out, but because two sets of eyes on the fuel gauge, the altimeter setting, the trim tabs, have caught actual problems on actual flights. When the co pilot says "airspeed indicator looks sluggish," that is not an accusation. It's information. You both want to land safely. You both know the checklist isn't about who is the better pilot, it's about making sure this particular flight goes well.

That's what code review is. The author knows the code best, they wrote it, they thought through the problem, they made dozens of small decisions along the way. The reviewer brings a fresh read, different context, and a different list of things that tend to go wrong. Together they are more likely to catch what matters than either is alone. The checklist is the shared artifact. The goal, ship correct software without surprises, belongs to both of them.

Once you internalize that model, everything else in this ladder follows naturally. Comments become information rather than verdicts. Approval becomes a shared commitment rather than a grade. An unread "LGTM" becomes a genuine problem rather than a kindness. And both sides can get better at this, because it's a learnable skill, not a personality trait.

What's actually happening.

The exam model and why it fails.

The exam model is not just uncomfortable, it actively produces bad outcomes.

When the author treats review as a judgment of their competence, they respond to every comment as a threat to manage rather than information to process. They either over explain defensively ("I did it this way because." before anyone asked) or they capitulate silently to feedback they think is wrong just to end the discomfort. Neither response serves the code.

When the reviewer treats review as grading, they fall into two failure modes that seem opposite but share a root cause. The first is becoming a gatekeeper, someone who holds the merge button as a form of power, who turns every design preference into a blocker, who makes authors feel like they need permission rather than a second set of eyes. The second is rubber stamping, approving to be nice, to avoid conflict, or because they ran out of time. Both are products of framing review as a social transaction (who gets the grade, who grants the favor) rather than a technical one (does this code do what it should without surprising the team later).

The exam model also breeds status fights. When approval feels like a judgment from above, the relative seniority of reviewer and author starts mattering more than it should. Junior engineers stop pushing back on feedback they think is wrong because they feel outranked. Senior engineers stop learning from junior engineers' review comments because they feel the grade should flow in one direction. The whole system tilts toward hierarchy when it should tilt toward correctness.

The conversation model.

In the conversation model, both sides are trying to answer the same question: "Is this change ready to live in the codebase?" The author has more context. The reviewer has fresh eyes. Neither has the full picture alone.

A conversation has turns. Each person says something, the other responds, information accumulates, and eventually both people know more than they did when they started. In a code review conversation, the author's turn is the pull request, the diff, the description, the test coverage, the self review pass. The reviewer's turn is their reading of it, questions about things they don't understand, flags on things that look wrong, notes on things that could be clearer. The author's response is addressing those things, fixing what's worth fixing, explaining what was intentional, asking about what's unclear. Back and forth. Two people getting smarter about this particular piece of code together.

That back and forth is not a weakness or an inefficiency. It's the mechanism. The conversation is where knowledge spreads, where defects surface before they reach users, where a junior engineer learns something about the codebase they couldn't have learned from documentation. Compressing it to "submit, approve, merge" destroys all of that.

The four real purposes of code review.

When someone asks "why do we do code reviews," the most common answer is "to catch bugs." That's true, but it's one quarter of the story, and leading with it creates the exam framing. Here are all four.

1. Catch defects before users do.

This is the most obvious purpose and the easiest to quantify. A reviewer who actually reads the code has a real chance of catching the off by one error, the missing null check, the API call that doesn't handle the error case. That's valuable. But it's important to notice that "catch defects" doesn't mean "reviewer is the last line of defense." You have tests. You have CI. You have staging environments. Review is one layer in a defense in depth, not a security gate where everything rides on one person's vigilance. That reframe matters, it takes some of the pressure off reviewers and authors alike, and makes it possible to have honest, lightweight conversations instead of exhausting adversarial ones.

2. Spread knowledge so the change isn't a one person island.

Every codebase has areas where only one person understands what's happening. When that person is on vacation and something breaks, the team is stuck. When that person leaves, the knowledge walks out with them. Code review is a structured moment where at least one other person has to understand the change well enough to approve it. Not perfectly, they won't remember every detail six months later, but well enough that they're not completely blind if they need to work in that area. Over time, across dozens of reviews, this distributes understanding across the team in a way that makes the codebase survivable by more than one person.

This also runs in the other direction: a reviewer often learns something from the code they're reviewing. The author made a decision, perhaps an interesting one, and the review is a natural opportunity to ask why. "I see you used X here, I've always reached for Y in this situation, what was your reasoning?" That question might turn up a good reason, and the reviewer learns something. It might turn up "I didn't know about Y," and the author learns something. Either way, the team gets smarter.

3. Build shared ownership, the codebase belongs to the team.

There's a psychological thing that happens when you've read a piece of code carefully enough to approve it: you feel some ownership over it. Not jealous ownership, but the kind that makes you notice when something nearby is going wrong, makes you care about maintaining it, makes you feel invested in the system rather than just in your own little corner. Code that has only ever been touched by one person tends to drift, it accumulates local idioms, undocumented assumptions, private conventions. Code that has been through real review tends to be more legible to the team because someone outside the author's head had to understand it.

Shared ownership also changes how post merge accountability works. When the reviewer approved a change and that change causes a problem, it's not "whose bug is this", it's a team problem. The reviewer put their name next to the merge too. That shared responsibility is healthy. It makes reviewers take their role seriously rather than treating approval as a low stakes rubber stamp.

4. Teach through real code in real context.

No tutorial, blog post, or architecture document teaches the way a review comment on code you actually wrote does. When a reviewer says "this loop creates a new object on every iteration, if this runs in a hot path, that's a lot of GC pressure," the lesson lands in a way that "avoid allocations in loops" in an abstract document never quite does. You wrote the code. You see exactly where it is. You understand the specific tradeoff. You're much more likely to carry that pattern forward.

This teaching runs both ways. Senior engineers reviewing junior engineers' code have an enormous opportunity to accelerate growth, but only if the comments are framed as information ("here's what I notice and why it matters") rather than corrections ("here's what you got wrong"). Junior engineers reviewing senior engineers' code have an opportunity to ask questions that expose assumptions and occasionally catch real problems, but only if they trust that asking a question won't be read as an accusation.

What "approve" actually means.

In most review tools there's a button. It says "Approve" or "Looks good to me" or something similar. It's easy to treat pressing that button as a formality, the last step before merge, a green light, a rubber stamp that says "I looked at it."

That's not what it means. Approval is a shared commitment. When you approve a pull request, you are saying: "I have read this change carefully enough to believe it is ready to live in the codebase. I stand behind that claim. If something in this change causes a problem later, that's partly on me." You are putting your name next to the merge.

That's a real thing to say. It should feel like a real thing. It doesn't mean you've proven the code is correct, you can't prove that, and you're not expected to. It means you've brought genuine attention to it, understood what it's doing and why, thought about the ways it could go wrong, and concluded it's ready. That's all. But that's not nothing.

The corollary is that an approval you haven't earned, one you issued without actually reading the code, isn't a neutral act. It's an active one. You've lent your credibility to a change you don't actually understand. You've laundered unreviewed code with a name. If something goes wrong, you've contributed to a false sense of confidence. This is the "LGTM without reading" anti pattern, and it's worth understanding why it's worse than no approval at all.

The LGTM without reading anti pattern.

LGTM, "Looks Good To Me", is a shorthand that's been in developer culture for a long time. Used honestly, it's fine. A reviewer who has genuinely read a change, thought about it, and has no concerns expresses that with LGTM. That's a good use of the shorthand.

The problem is when LGTM becomes a social lubricant, something you say to move things along, to avoid conflict, to be helpful to a colleague who's been waiting, to get through a review that feels too big to really read. In those situations, LGTM is a lie. Not a dramatic, malicious lie, usually just a small, social one. But it has real consequences.

When a reviewer approves without reading, a few things happen. First, the defect catching purpose of review is completely bypassed, the most important thing review is supposed to do, and it doesn't happen. Second, the approval creates a false paper trail: if someone later asks "did anyone review this before it merged?", the answer looks like yes. Third, the reviewer has missed the knowledge transfer, the shared ownership, the teaching, all of the value that review can provide.

There's also a subtler problem: if LGTM without reading becomes the norm on a team, the team gradually stops expecting real review to happen. Authors stop writing good PR descriptions because nobody reads them anyway. Reviewers stop blocking on real concerns because they know the norm is to approve quickly. The review process becomes theater, it looks like it's happening from the outside, but the actual work of catching problems and spreading knowledge has stopped. That's a slow deterioration, and it's hard to notice until something goes badly wrong.

The antidote isn't to make review heavier or more formal. It's to take the commitment seriously, and to be honest when you can't. "I don't have bandwidth to review this carefully today, can someone else take it?" is a legitimate thing to say. "I skimmed it and it looked okay" is a honest statement that appropriately calibrates what you're vouching for. "LGTM" when you haven't read it is not.

The social posture: author is not their diff.

This is probably the most practically important thing in this entire lesson, and it applies equally to both sides.

An author is not their diff. The code you write is not a direct expression of your intelligence, your competence, your worth as an engineer. It is a thing you made, at a particular time, with the information you had, in the context you were in. It is separable from you. That separability is what makes review possible and useful.

When a reviewer says "this function is doing three different things, I think it should be split," that is a statement about a function. It is not a statement about the author's intelligence or judgment. The author might agree and split it. The author might disagree and explain why the three things are cohesive, and the reviewer might be persuaded. Either way, the conversation is about the function. The author's ego shouldn't need to be involved.

On the reviewer's side, the same logic applies in reverse. Comments should be about the code, not the coder. "This loop allocates on every iteration" is a statement about the loop. "You don't understand allocation" is a statement about the person. The first is information. The second is an attack, even if unintended. Reviewers who consistently frame comments as information about code, what it does, what could go wrong, what alternatives exist, make it much easier for authors to hear those comments without defensiveness.

The practical test: before you write a review comment, ask "is this a statement about the code or about the person?" If it's about the person, rephrase it until it's about the code. Before you read a review comment, remind yourself "this person is commenting on my diff, not on me." That mental move, practiced on both sides, every review, is the single most effective thing you can do to make review a productive conversation rather than a stressful one.

Both sides are learnable skills.

There's a temptation to treat review ability as a personality trait. Some people are "good at giving feedback", diplomatic, insightful, constructive. Others aren't. Some people are "thick skinned" about receiving feedback. Others take everything personally. This framing is not helpful.

Giving good review is a skill. It involves reading code carefully, asking good questions, framing observations as information rather than verdicts, calibrating what's worth flagging versus what's noise, and communicating clearly under time pressure. None of those things are innate. They can all be practiced.

Receiving review is also a skill. It involves reading a full set of comments before reacting to any individual one, sorting comments by type rather than by emotional charge, distinguishing "I disagree with this" from "this is factually wrong and here's why," and knowing when to push back with reasons versus when to accept and move on. Also all learnable.

The reason this matters at rung 1 is that framing these as skills, not traits, is the precondition for getting better. If you believe you're "just a defensive person" then every tense review moment confirms that belief. If you believe receiving review is a learnable skill, then every tense moment is practice.

The workflow (copy this).

These are two parallel checklists, one for the author entering review, one for the reviewer entering review. Run them before you engage. They take less than two minutes. They do a lot to reset the framing from exam to conversation.

Before you request review (author):
Name the purpose of this change in one sentence. Can you say what problem it solves or what behavior it adds? If not, write the description until you can.
Name what you'd want a reviewer to look at most closely. Is there a tricky section? A decision you were unsure about? Put it in the description.
Run the author/diff separation. Say to yourself: "Comments on this code are about the code. They are not about me." This sounds trivial. Do it anyway.
Check: have you reviewed your own diff before requesting? At least once through, as a reviewer would see it?

Before you leave your first comment (reviewer):
Name the four purposes of review to yourself. Which ones apply here? Are you here to catch defects? Spread knowledge? Both? Neither (are you asked only for a quick sanity check)? Knowing your goal shapes what you look for.
Read the description before reading the diff. What is this change supposed to do? If there's no description, that's the first thing to note, but still try to understand the intent before commenting on the code.
Run the code/coder separation. Remind yourself: your comments are going to land on a person. Frame them as information about the code. Never as judgments of the author.
Plan a full pass. Don't leave your first comment until you've read the whole thing at least once. You'll comment better when you have the full picture.

Produce the artifact.

Write the following. Keep it short, the goal is clarity, not completeness.

The artifact doesn't need to be perfect. It needs to be written down. The act of writing it forces you to commit to a framing, and having it written down means you can refer back to it, and update it, as your understanding of review evolves.

Pitfalls.

Pitfall 1: Review as gatekeeping.
The tell: a reviewer regularly holds merges on style preferences, naming opinions, or architecture debates that don't affect correctness. Comments are written as requirements ("you must") rather than observations ("I notice"). Authors feel they need permission rather than a second set of eyes.
Fix: Before blocking a merge, ask "is this wrong, or is this just not how I'd do it?" Wrong things can block. Preferences should be labeled clearly as preferences and left non blocking, or saved for a follow up conversation.

Pitfall 2: The rubber stamp LGTM.
The tell: approvals come back within minutes on complex changes. Comments are all nits. There are no questions about intent or design. The reviewer never asks "what does this do."
Fix: If you don't have time to read it properly, say so. Route it to someone who does. If you skimmed it, say "I skimmed this and it looked okay but I didn't go deep, you may want another reviewer." That's honest and useful. A fake approval is not.

Pitfall 3: Hearing every note as an attack.
The tell: the author responds to questions with defensive explanations before anyone accused them of anything. Or they give short, clipped responses that signal irritation. Or they accept all feedback silently but submit a new PR two weeks later that re does everything their way.
Fix: Before responding to any comment, read the whole review. Then, for each comment, ask "is this person trying to make me look bad, or are they trying to make the code better?" In the vast majority of cases it's the latter. Start from that assumption.

Pitfall 4: Reviewer showing off cleverness.
The tell: review comments reference obscure algorithms, unusual language features, or abstract design patterns that aren't relevant to the change at hand. The comments are more about demonstrating knowledge than improving the code.
Fix: Ask "does this comment make the code better for the team, or does it make me look smart?" If it's the second, cut it. A good review comment teaches something relevant, not something impressive.

Pitfall 5: Approving to be nice.
The tell: the reviewer approves because the author has been waiting a long time, or because they're a friend, or because declining feels unkind. The approval comes with a private thought of "it's probably fine."
Fix: Approval is a commitment, not a favor. If you're approving because you feel social pressure to, you're not doing the author a kindness, you're handing them a risk and calling it help. If the code isn't ready, say what specifically needs to change. That's the kind thing to do.

Pitfall 6: Treating approval as a one way favor.
The tell: the author thanks the reviewer profusely, as if review were a gift the reviewer was doing out of generosity rather than a shared responsibility. Or the reviewer talks about "giving" a review. The language makes one party the benefactor and the other the supplicant.
Fix: Both parties are serving the codebase. The author made the change; the reviewer is their partner in deciding whether it's ready. Neither is doing the other a favor. Both are doing the job.

Terms used.
Pull request (PR): A proposal to merge a set of commits from one branch into another. The unit of work that goes through code review. Also called a "merge request" in some tools.
Diff: The set of changes between two states of the code, what was added, what was removed, what was modified. What a reviewer reads during review.
Base: The branch or commit a pull request targets for merge. The starting point the diff is measured against.
LGTM: "Looks Good To Me." A shorthand for approval. Meaningful when it reflects genuine review; an anti pattern when used to bypass reading.
Approval: A formal verdict in a review tool indicating the reviewer considers the change ready to merge. Carries the meaning of a shared commitment, the reviewer is putting their name next to the merge.
Gate: A control point that must be passed before something can proceed. The exam model treats review as a gate; the conversation model treats it as a checkpoint two people run together.
Shared ownership: The state in which multiple people on a team feel responsible for a piece of code, not just the person who wrote it. Review is one mechanism by which ownership spreads.
Rubber stamp: An approval given without genuine review, the physical metaphor of stamping something approved without examining it. An LGTM without reading is a rubber stamp.
Delta: The difference a change introduces, similar to diff, but sometimes used more loosely to mean "what's new here." Understanding the delta is the first job of a reviewer.

Going deeper.

Read:
Your team's contributing guide or review norms document, if one exists. What does it say review is for? Does it match the four purposes above? Where does it differ, and why might that be?
If your team doesn't have a written review norm, that's a useful observation to carry forward. Rung 10 of this ladder is about building exactly that.

Practice:
The next time you receive a review comment that triggers any defensiveness at all, pause before responding. Write out the author/diff separation sentence, in a scratch doc, not in the PR comment. Then write your response. You don't have to send both, but writing the separation sentence first usually changes what you send.
The next time you write a review comment, read it back once and ask: "is this about the code or about the person?" If it's about the person in any way, rephrase.
Write your four purposes artifact this week, even if it's just for yourself. Having it written down changes how you approach your next review.

Bridge to Rung 2:
The conversation model only works if there's something reviewable to have a conversation about. A pull request with no description, eight hundred lines of unrelated changes, and no context is a conversation that can't start, the reviewer has no idea what they're supposed to be looking at or why. Rung 2 is about the author's side of that contract: writing a PR that someone can actually review. That means one logical scope, a description that carries the why, a signpost to the tricky parts, and a self review pass before you request anyone else's attention. The best thing you can do after this lesson is go write a PR description as if the reviewer knows nothing about why you made these changes, because they don't.


Part 6. Writing A Reviewable Pr.

Writing a PR Someone Can Actually Review.
The author's craft: most bad reviews are caused by bad pull requests, and the author owns that entirely.

Tier: Beginner Lesson handle: A reviewable PR scoped to one logical change, with a problem/approach/left out description, a linked ticket, a where to start note, and a list of at least three things self review caught.

Intuition.

Imagine you need a colleague to sign off on a package before it ships. You could hand them an unlabeled cardboard box, two thousand items jammed inside, no packing list, no return address, no indication of what's fragile. Or you could hand them a small, clearly labeled box with a note on top: "Three items. The glass one needs checking. Nothing else changed."

Which box gets opened carefully? Which one gets shoved in a drawer until they have three hours of uninterrupted time that never quite materializes, and then gets a quick shake and a "yep, feels fine" before being taped shut and tossed on the truck?

A pull request is exactly that package. You are mailing it to a busy colleague who has their own work, their own context, their own mental overhead. When they open GitHub or your code review tool, they have maybe twenty to forty focused minutes before something else pulls their attention. The shape of your package, its size, its label, the note on top, determines whether they can actually do the job you're asking of them.

The unlabeled two thousand line box is not a request for a review. It is a request for a rubber stamp. It communicates, loudly and unintentionally: "I don't expect you to understand this, I just need your name on it." Most reviewers, being reasonable humans who don't want to block their colleagues, will comply. They'll skim, approve, and move on. The code ships. The bugs ship with it. The knowledge stays locked in your head. The whole point of review, catching defects, spreading understanding, creating shared ownership, evaporates.

The small, labeled box communicates the opposite: "I've thought about this carefully. I've scoped it tightly. I've told you exactly what to look at and why. I respect your time enough to have done my homework first." That's the package that gets opened, inspected, and returned with useful feedback.

Everything in this lesson flows from one commitment: you, the author, are responsible for creating the conditions that make a good review possible. Not your reviewer. You.

What's actually happening.

Bad reviews trace back to bad pull requests.

When a review produces nothing useful, a two word "LGTM," a handful of nit picks about variable names while a real bug hides in the logic, or a three day wait followed by a reluctant approval, it's tempting to blame the reviewer. They were too busy. They didn't care enough. They rubber stamped it.

Sometimes that's true. But far more often, the reviewer was set up to fail. The diff was too large to hold in working memory. The description didn't explain what problem was being solved. There was no indication of where to start. The reviewer had to reverse engineer intent from code, a slow, error prone process that exhausts attention before the interesting parts even begin. Then, once that attention was exhausted, they approved just to unblock you.

The author controls all of this. You decide how large the diff is. You write the description. You choose when to request review. You decide whether to do a self review pass first. The reviewer's job is to bring a fresh eye and expertise. Your job is to make that fresh eye as productive as possible.

Property one: scope.

A reviewable PR does one logical thing.

"One logical thing" doesn't mean one file or one function, a feature might span a dozen files and still be a single coherent unit of behavior. What it means is that the changes share a single purpose. A reviewer can hold that purpose in their head while reading and ask "does this change serve that purpose?" for every hunk they encounter.

The opposite of one logical thing is the kitchen sink PR: a new feature bundled with a refactor you needed to do to make the feature work, some formatting fixes you noticed along the way, a dependency version bump, and a couple of unrelated bug fixes you happened to have sitting in a branch. Each of those changes might be individually correct. Together they are incoherent. The reviewer cannot evaluate them with a single lens because they have different purposes, different risk profiles, and different reviewers who care about them.

Bundling feature work with a large mechanical refactor causes a specific failure mode: the reviewer can no longer tell which changes are behavioral. Every line could be a meaningful change or a purely mechanical rename. They have to read all of it with maximum attention, which means they won't, because maximum attention over two thousand lines is unsustainable. The feature hides in the refactor. The refactor hides bugs.

The practical test for scope is this: can you write a one sentence title for this PR that accurately describes everything in it? "Add rate limiting to the login endpoint" is one logical thing. "Add rate limiting, clean up auth module, update logging library" is three things. Split them.

Splitting feels slower. It is not. A three hundred line PR gets reviewed in twenty minutes. A nine hundred line PR that is three logical changes bundled together gets reviewed in three days and the review is shallow. Split the changes and all three land faster than the bundle would have.

The two thousand line diff as a request for a rubber stamp is not hyperbole, it is a description of what actually happens when reviewers face a diff that size. No human can maintain careful attention over that much context. They approve not because they're careless but because they're realistic. If you want a real review, make a real review possible.

Property two: the description carries the why.

The diff shows what changed. Only the author can supply why.

A reviewer looking at a diff sees the new code and the old code. They do not see the bug report that motivated the change, the two approaches you considered and rejected, the constraint that forced you away from the obvious solution, the ticket in the backlog that scoped the work, or the thing you deliberately chose not to fix because it belongs in a separate PR.

Without that context, they have to reverse engineer intent from code. That takes time and produces guesses. A reviewer who is guessing at intent cannot evaluate whether your implementation is correct, they can only evaluate whether it compiles and passes tests, which is a much weaker check.

A good description has four components:

The problem. One to three sentences describing what was broken, missing, or needed. This is not "we need to add rate limiting." It is "the login endpoint has no rate limiting, which means a credential stuffing attack can attempt thousands of passwords per second without any throttling." The difference is causality and stakes. A reviewer who understands the problem can evaluate whether your solution actually solves it.

The approach. A brief explanation of how you solved it and, when relevant, what you considered and rejected. "Added a sliding window rate limiter at the middleware layer, keyed by IP address. I looked at using the Redis based solution we use for the API but it was overkill for a single endpoint, this is in memory and resets on restart, which is acceptable because we restart infrequently and an attacker would need to wait out the window anyway." That last sentence does enormous work. It tells the reviewer why you made a tradeoff, which is exactly what they need to evaluate whether the tradeoff is sound.

What you left out. This is underused and undervalued. Explicitly naming what is out of scope in this PR does three things: it prevents reviewers from blocking over things you already know about, it shows you've thought about the boundaries, and it gives you a natural place to note what should come next. "Not included: alerting when the rate limit is hit (tracked in issue 847), per user limits (deferred until we have better account enumeration protection)." A reviewer who was about to leave a comment saying "shouldn't we add alerting?" can instead confirm you've thought about it and move on.

The linked ticket. Always link the issue or ticket that motivated the change. This is not bureaucracy. It gives the reviewer one click to reach the full context, the original bug report, the product discussion, the acceptance criteria. It also makes the PR browsable six months from now when someone asks why this change exists.

A description that says only "fixes login" or pastes the ticket URL with no text is not a description. It is the equivalent of mailing the package with no note inside, the reviewer has to open every box to figure out what they're looking at.

A description that explains what the code already shows is also a failure, just in the other direction. "This PR adds a function called applyRateLimit that applies rate limiting" is not useful information. The diff shows that. The description is for information the diff cannot show.

Property three: signpost the reviewer.

Once you have a well scoped PR with a clear description, the last piece is a signpost: a short note telling the reviewer where to start and what kind of feedback you actually want.

Where to start matters because large but appropriately scoped PRs often have a natural reading order that the file list in the review tool does not surface. The data model changed first, then the service layer, then the API handler, then the tests. If the reviewer starts with the API handler, the data model changes look mysterious. If they start with the data model, everything else follows naturally. Tell them: "Best to start with schema.ts, the new SessionAttempt type is the core of this change, everything else follows from it."

What kind of feedback you want is equally useful. "Mainly looking for correctness on the Redis interactions, the approach and structure are already agreed on with the team." or "This is my first time touching the payment code, would appreciate extra scrutiny on the Stripe webhook handler." Both of those tell the reviewer where to concentrate effort. A reviewer who knows you're confident in the structure but uncertain about the concurrency behavior will look hard at the concurrency and not spend fifteen minutes suggesting a refactor you've already discussed.

When you're genuinely unsure about something, say so explicitly in the PR description or as an inline comment on the relevant code: "I'm not certain this lock is in the right place, happy to be wrong about this." That comment invites engagement. It also communicates that you've thought about it, which is different from not having noticed.

Self review: the step most authors skip.

Before you click "Request review," open your diff in the review tool, the same interface your reviewer will use, and read it as if you are seeing it for the first time.

Not in your editor, where you have the full context of having written it. In the review tool, where you see hunks of diff in file order with no other context. This switch in interface is not cosmetic. Your editor renders your code; the review tool renders your changes. Those are different things, and they reveal different problems.

Self review reliably catches several categories of issues that authors are blind to while writing:

Debug artifacts. The you added at line 47. The statement. The you forgot to remove. These are embarrassing and universal, every experienced engineer has shipped one, and they take thirty seconds to remove before review and five minutes of shame to fix after.

Commented out code. The block you tried first, commented out when you took a different approach, and forgot to delete. Your reviewer will ask about it. Delete it before they have to.

Stray staged files. The config file you edited temporarily to test something locally. The that somehow got added to the index. The unrelated file that was dirty when you ran. These are the equivalent of packing someone else's mail in your package. Check your file list.

Unresolved TODOs. The you wrote when you were moving fast. Decide before review: is this a known gap you'll note in the description as out of scope, or is it something you should resolve now? If it's a gap, say so explicitly. If it's unfinished work, finish it or move it to a follow up ticket.

Places where the code is clear to you but will be confusing to your reviewer. This is the most valuable thing self review produces. When you read your own diff as a stranger, you will find places where context that lives in your head is nowhere in the code. A comment explaining a non obvious decision takes thirty seconds to write and saves your reviewer ten minutes of confusion. Add it.

Scope creep. You set out to fix one thing and along the way fixed three other things. Self review is when you notice this and decide: split it out, or note it explicitly as intentional.

Self review is not optional. It is the minimum courtesy you owe your reviewer. Asking someone to spend their focused attention on a diff you haven't read yourself is a form of disrespect, even when unintentional.

Draft status: signal when you're not ready.

Most code review tools support a draft or work in progress PR state that prevents reviewers from being notified or blocked. Use it.

Opening a PR early can be useful, it starts CI running, gives you a URL to share for early feedback, lets you see the diff accumulate. But opening a PR and requesting review before the work is done wastes your reviewer's time: they show up, read a partial implementation, and either have to wait or review something they'll have to re review.

The rule is simple: the PR is in draft until it is ready for a complete, single pass review. When you move it out of draft and click "Request review," you are representing that it is complete, self reviewed, and described. Treat that representation seriously.

The workflow (copy this).
Write the code. Get to a state you believe is complete and correct.
Stage your changes deliberately. Review or the equivalent before committing. Remove debug artifacts, stray files, and commented out blocks now, before they hit the diff.
Open the PR in draft. Do this even if you plan to request review immediately, draft state prevents accidental pings.
Read your diff in the review tool from top to bottom, as a stranger. For each file, ask: "If I had never seen this codebase, would I understand why this change exists?" Add inline comments where the answer is no.
Fix what self review found. Debug prints, commented out blocks, stray files, TODOs you should resolve now. Push the fixes.
Write the description. Cover the problem, the approach, what you left out, and the linked ticket. Be specific about tradeoffs you made and why. Do not describe what the diff already shows.
Add the signpost. Tell the reviewer where to start and what kind of feedback you need. Call out anywhere you're uncertain.
Do a final scope check. Does every changed file belong to the same logical change? If you find something that doesn't fit, move it to a new branch.
Mark ready for review and request your reviewer(s). You're done with your part. Now respect the time you just asked for by not pushing more commits while they're reviewing.

Produce the artifact.

Copy this template into every PR you open. Fill in every section; leave none blank.

Self review catch list, before requesting review, check every item:

That last item is a forcing function. If you completed the checklist and found nothing, you almost certainly read too quickly. Slow down. Read every line of the diff as if your name isn't on it.

Pitfalls.

Pitfall 1: The kitchen sink PR
The tell: the title requires an "and", "Fix login bug and refactor auth module and update dependencies." The diff contains behavioral changes tangled with mechanical ones. Reviewers can't tell what to scrutinize.
Fix: Before opening the PR, list every logical change in the diff. If there's more than one, split into separate PRs. Ship the mechanical change (rename, reformat, restructure without behavior change) first; it's fast to review because it carries no risk. Then ship the behavior change against the clean base.

Pitfall 2: The empty description (or the ticket link only description)
The tell: the description reads "Fixes number 342" or "See ticket" with nothing else. Or the description explains what the code does ("This adds a function that applies rate limiting") rather than why.
Fix: A reviewer who has to open the ticket to understand what they're reviewing is already losing time you could have saved. Copy the relevant context into the PR description. The description should be self contained: if the ticket disappeared, the description should still explain why this change exists.

Pitfall 3: No self review
The tell: the reviewer's first comment is "there's a console.log at line 47." Or: "what is this commented out block?" Or: "I think this file got added by mistake." These are author errors, not reviewer findings.
Fix: Make self review non negotiable. Open the review tool. Read the diff. Find at least three things to improve before requesting anyone's time. The checklist above makes this concrete.

Pitfall 4: Requesting review on a half done branch
The tell: the PR description includes "WIP" or "not done yet." Or there are TODOs in the code for core functionality. Or you're planning to push more commits after the reviewer starts.
Fix: Use draft status until the PR is complete and self reviewed. Requesting review is a representation that the work is done; treat it that way. If you want early feedback on direction before the code is complete, ask explicitly for a "direction check" or "quick sanity check", not a full review, and say so in the description.

Pitfall 5: Burying the interesting change in mechanical noise
The tell: a large formatting or refactoring change lives in the same diff as a small but critical behavioral change. The reviewer spends most of their attention on the mechanical noise and misses the behavior change.
Fix: Split the mechanical change into its own PR. A formatting PR is trivially reviewable, it should take five minutes to approve because the risk is near zero. The behavioral change then gets the full attention it deserves.

Pitfall 6: A description that explains what the code already shows
The tell: "This PR adds the applyRateLimit function" (the diff clearly shows this). Or "Changed the database query to use an index" (visible in the SQL). The description re narrates the diff instead of explaining why it exists.
Fix: As you write the description, ask: "Can a reviewer learn this from the diff?" If yes, cut it. Replace it with what the diff cannot show: the reason, the tradeoff, the constraint, the rejected alternative.

Terms used.
Scope: The logical boundary of a PR, what it does and does not include. A well scoped PR makes one coherent change; the reviewer can hold a single purpose in mind while reading.
Self review: Reading your own diff in the reviewer's interface before requesting review, with the explicit goal of finding and fixing issues before a reviewer's time is spent.
Draft PR: A pull request marked as a work in progress in your code review tool. Draft status prevents automatic review requests and signals the work is not yet ready for feedback. Use it until the PR is complete and self reviewed.
Description: The text body of a pull request, separate from the title and the diff. The description is where the author supplies context the diff cannot show: the problem, the approach, tradeoffs, what was left out, and the linked ticket.
Ticket / issue link: A reference (usually a URL or a shorthand) connecting the PR to the issue tracker item that motivated the change. Provides full context one click away and makes the change history auditable.
Hunk: A contiguous block of changed lines within a diff, a section of additions and deletions that appear together in the review tool. A PR's diff is made up of many hunks across one or more files.
Signpost: A note in the PR description telling the reviewer where to begin reading and what kind of feedback the author needs. Reduces reviewer startup cost and concentrates feedback where it matters most.
Reviewable PR: A pull request that gives a reviewer everything they need to do their job: a coherent scope, a clear description with the why, a signpost, and no noise from a missing self review pass.
Rubber stamp: An approval given without real scrutiny, the reviewer clicks "Approve" to unblock the author rather than because they've evaluated the change. Caused most often by PRs that are too large, too confusing, or too undescribed to review carefully in the time available.
Request review: The action of formally asking one or more people to review your PR. A representation that the work is complete, self reviewed, and ready for a full review pass.

Going deeper.

Read:
Find two or three merged PRs in your codebase, ideally ones that touched code you know. Read the descriptions. Ask: did you understand the why before opening the diff? Did the description tell you anything the diff didn't? Would you have known where to start without clicking around? This exercise calibrates your eye for what a good description looks like in your specific context.

Practice:
For your next three PRs, complete the self review checklist above and record every item you found. After three PRs, look at the list. Which categories appear most often? That's your personal self review blind spot, the thing your hands do automatically that your eyes skip over when reading.

Practice:
Write the description before writing any code for a small upcoming change. Describing the problem and approach before implementation forces clarity about what you're actually doing and why. If you can't write the description, you don't understand the scope yet.

Bridge to Rung 3:
You now know how to give a reviewer a fair shot by writing a well scoped, well described, self reviewed PR. Rung 3 is the other side of that transaction: how does a reviewer use that well prepared package effectively? Rung 3 teaches you to review for correctness first, tracing the main execution path, probing edge cases, distinguishing "this is wrong" from "this is not how I'd do it," and checking whether the tests would actually fail if the code were broken. The skills reinforce each other: having written a good PR yourself, you'll know exactly what context a reviewer needs and where the effort should concentrate.


Part 7. Reviewing For Correctness.

Rung 3, Reviewing for Correctness First.
The reviewer's first job, before design or style: does the code do what it claims and not what it shouldn't?

Tier: Novice Lesson handle: A correctness only review of a real diff: traced main path, written edge case checklist, a tests would fail if wrong judgment, and at least one specific line correctness comment kept separate from any preference.

Intuition.

Imagine a contract has just landed on your desk. Two parties are about to sign. Your job, before you admire the layout, the font choice, the elegant phrasing in paragraph four, is to answer one question: does this document actually say what everyone thinks it says, and does it accidentally promise something dangerous?

That is correctness review.

The contract analogy holds tighter than you might expect. A contract can look professional, be well organized, and still contain a clause that triggers in the wrong conditions, omits a condition it needed, or silently hands over something neither party intended. Nobody notices during the pleasant signing ceremony. Everybody notices when the edge case arrives: the empty collection, the null input, the request that comes in at one second past midnight on a timezone boundary, the user who submits a form field containing a single apostrophe.

A code diff is a contract between the author and the rest of the system. It promises: "I will do X when called. I will not do Y. I will release what I acquire. I will tell you when something goes wrong." Correctness review is the job of reading that contract against what it promises, not against how you would have written it, not against whether you like the variable names, not against the abstract ideal of perfect architecture. Against the stated purpose. Against the edges where the promise breaks.

The reason correctness comes first is not because design and style don't matter, they do, and later rungs cover them in depth. Correctness comes first because a beautifully designed system that silently gives the wrong answer, drops errors, or leaks resources is worse than an ugly one that works. You can refactor later. You cannot un ship a production incident.

The other reason it comes first is focus. Reviewing for correctness and reviewing for design simultaneously creates a kind of review blur, you end up half examining everything and fully examining nothing. Correctness review is a lens, and for this rung you wear only that lens.

What's Actually Happening.

Start from the stated purpose.

Every PR should arrive with a description. Before reading a single line of code, read the description carefully and reduce it to one sentence: what does this change claim to do?

If there is no description, that is information too, stop, ask for one, or write your best reconstruction and verify it in your review comment. A diff without a purpose statement is a contract with the signature page torn off. You can still review it, but you'll be working harder than you should, and you are more likely to miss something because you have no authoritative statement to check the code against.

Once you have the purpose statement, your first correctness question is: does the code actually do this? Not roughly, not in spirit, precisely. If the description says "validates that the discount percentage is between 0 and 100 inclusive," does the code enforce both bounds, with the correct operators, for the correct data type? If it says "sends an email when a subscription expires," does it send exactly one email per expiration, or could it send zero, or two?

The second correctness question is the one authors most often forget to ask themselves: does the code only do this? Side effects that are not in the description are often bugs. A function that "fetches user preferences" should not be modifying a cache in a way that affects downstream calls. A "read only" endpoint that silently logs every access to a billing audit table might be exactly what was intended, or it might be a surprise. You cannot know without the stated purpose as a reference point.

Trace the main path the way the program executes, not diff order.

This is the most important mechanical skill in correctness review, and it is the one most reviewers skip.

A diff is presented as a set of hunks in file order, or sometimes in the arbitrary order your diff tool chooses to surface them. That order has almost nothing to do with how the code actually runs. If you read a diff purely in the order it appears on screen, you are reading a parts list, not a machine. You will miss the interaction between the early validation and the late transformation. You will miss the loop that was introduced in one hunk and the break condition that was modified in another.

Trace the execution path instead. Find the entry point: the function that gets called, the route handler that fires, the event that triggers the process. Follow it. When it calls a helper, follow that helper. When it branches, ask which branch matters for the stated purpose and follow that one. When it returns, ask what the caller does with the value. Go end to end at least once on the main path before you look at anything else.

This is not the same as reading every function in the diff. Some functions in the diff may be utilities that are called from many places; they matter, but they matter in the context of how the main path calls them, with the specific values the main path passes. Some functions in the diff may be dead code paths for this change; they still deserve a glance, but they are not the main path.

The practical technique: open a scratch buffer or a piece of paper and literally write the call chain. Now read the diff in that order, not hunk order. You will catch things you would otherwise miss.

Hunt at the boundaries.

Correctness does not die in the middle of the happy path. It dies at the edges. Every time you trace a call, ask what happens at the extremes of the input space.

Empty collection. The loop runs zero times, is the result of zero iterations correct? An average of an empty slice is often a divide by zero. A "find the minimum" over an empty list often returns a nonsense sentinel value that propagates silently.

Null or missing value. What happens if an optional field is absent? What happens if a database lookup returns nothing? The difference between "this can never be null here" (a local assumption the author has in their head) and "this is guaranteed by the type system or an earlier explicit check" (a structural guarantee the code actually provides) is the difference between a bug waiting to happen and a bug that cannot happen.

Maximum value. Integer overflow is the textbook case, but the real world is full of subtler versions: a pagination offset that overflows into negative territory, a timeout that wraps around, an index that reaches the last element and then increments one more time. Off by one errors cluster here.

Huge input. Does a loop over "all the users" still work when there are ten million users? Does a string operation that's fine for a hundred characters still work for a megabyte? You are not being asked to do full performance analysis, you are asking whether the code is structurally capable of handling real world scale, or whether it has a quiet assumption that inputs are small.

Hostile input. What does an attacker send? A string of maximum length plus one. A negative number where only positive numbers make sense. A carefully crafted input that contains characters that have special meaning in the target context. This is a preview of rung 7, but even at the novice level, the correctness question is simple: has the author considered what a non cooperative caller sends, or did they only think about cooperative callers?

The goal of hunting edges is not to find every possible edge, that would take infinite time. The goal is to develop the instinct of asking the edge question at each call site and each data structure access, so that you catch the ones the author forgot.

Classic on the page defects.

These are the bugs that appear over and over, in every language, in every codebase. Training your eye to spot them is a skill that compounds.

Off by one. A loop that should process elements 0 through N 1 uses. A slice that should exclude the last element uses the wrong endpoint. A "last N days" query uses instead of. Off by one errors are almost always invisible at the point where they are written, the author's mental model said "up to and including" and the code said "up to but not including" and both felt the same in the moment. Reading slowly, out loud if necessary, is often the only way to catch them.

Swallowed error. The function returns an error. The caller ignores it, or logs it and continues as if it succeeded, or catches it in a broad exception handler that also catches things that are not errors. Swallowed errors cause a special class of bugs: the failure happened silently, the system continued in a degraded state, and the symptom appears far downstream in a way that is very hard to trace back to the original cause.

Resource opened but not closed on failure. A file is opened, then some processing happens, then the file is closed. But if the processing throws an exception, the close never runs. The file descriptor leaks. This pattern is so common that most modern languages have a structured answer for it (Python's with, Go's defer, Java's try with resources, Rust's Drop), but the pattern still appears in code that doesn't use those constructs, and even in code that does use them incorrectly.

Inverted condition. The guard that was supposed to let valid requests through is written backwards and lets invalid requests through. The error check that was supposed to catch failures succeeds on failures and fails on successes. These are often the hardest bugs to spot because the surrounding code looks completely normal, the condition is inverted, not missing.

Missing await. In async codebases, forgetting an await (or its equivalent in whatever async model the language uses) means the code proceeds with a promise or future rather than the resolved value. The function may appear to succeed while actually doing nothing useful, or it may crash in a way that looks unrelated to the missing await. This one is worth scanning for explicitly in every async diff you review.

None of these defects require architectural knowledge to spot. They require slow, careful reading and the habit of asking "what does this actually do?" rather than "what does this look like it does?"

The tests: don't approve because tests exist.

This is where many novice reviewers stop being reviewers and start being approvers. Tests exist. Tests pass. Ship it.

The correct question is not "are there tests?" The correct question is "would these tests fail if the code were wrong?"

A test that asserts would pass even if the result is the wrong value. A test that asserts the happy path would pass even if every edge case is broken. A test of an untouched code path does not tell you anything about the code that was changed. A test that mocks out the very thing it's supposed to be testing proves only that the mock works correctly.

When you read tests in a correctness review, read them as contracts in the same way you read the implementation. For each test, ask: what specific behavior does this test guarantee? Does that behavior match a correctness claim in the description? If the implementation were wrong in the way I'm worried about, would this test catch it?

Mentally execute tricky logic. If a test sets up state, calls a function, and asserts a result, trace through the function with the test's inputs in your head. Sometimes you will realize the assertion is trivially true regardless of the implementation, a tautological test. Sometimes you will realize the test would pass for a subtly different reason than the one the author intended.

When the logic is complex enough that mental execution is unreliable, pull the branch and run it. This is not a failure of review skill, it is a recognition that some code is better verified by execution than by inspection. The review standard is correctness confidence, not review speed.

Watch specifically for tests that assert the wrong thing. A common pattern: a function is supposed to return a list sorted in ascending order. The test asserts that the first element is the smallest, which passes. But if the sort were broken and returned the list in descending order, the test would still pass for a list whose first element happened to be the smallest anyway. The test doesn't actually test the thing it claims to test.

The load bearing distinction: this is wrong vs not how I'd do it.

This distinction is the difference between a reviewer who makes a team faster and one who makes it slower.

"This is wrong" means: under a real, nameable circumstance, this code produces an incorrect result, propagates an error it should catch, leaks a resource, silently does nothing, or violates a contract the system depends on. It is a correctness claim. It requires a specific scenario, "if the user submits an empty cart, line 47 will divide by zero."

"Not how I'd do it" means: given the same constraints, I would have made a different choice. Different variable name. Different loop style. Different data structure. Extracted into a helper rather than inlined. The code as written is correct, it does the right thing under all the inputs that matter, but it doesn't match my preference or my prior pattern.

The reason this distinction is load bearing is not that preferences are wrong to have or wrong to share. They are worth sharing, and rung 4 covers how to share them in a way that helps the team rather than slowing it down. The reason it's load bearing in correctness review is that conflating them destroys trust.

When you say "this is wrong" and you mean "not how I'd do it," the author hears a correctness complaint, checks their code carefully, finds that it's actually correct, and wonders whether you know what you're talking about. They start to distrust your correctness comments, which are the most important ones, because they've learned that your correctness flag sometimes just means "different from my taste." The next time you say "this is wrong" and mean it, they're less likely to take it seriously.

The exercise is simple: before you write any correctness comment, force yourself to name the scenario. "If X, then Y happens, which is wrong because Z." If you cannot name the scenario, you do not have a correctness comment. You have a preference. Mark it accordingly, or save it for rung 4.

There is a gray zone: code that is technically correct today but brittle in a way that is very likely to cause a correctness failure when the adjacent code changes. "This works now because users is always non empty by the time we reach line 34, but that assumption isn't enforced anywhere, if someone changes the upstream code, this will silently produce wrong output." That is a legitimate correctness adjacent concern. Name it as such: "This is correct now, but it relies on an assumption that isn't enforced. Consider adding an explicit guard." That is honest and useful.

The Workflow (copy this).

This is the sequence to follow for every correctness review. Do not skip steps. Do not reorder them.
Read the description and reduce it to one sentence. What does this change claim to do? Write it down. If there is no description, write your reconstruction and include it in your opening comment so the author can correct it.
Scan the diff for scope before reading any code. What files changed? What is the rough shape of the change, new function, modification to existing logic, refactor, new tests? This takes sixty seconds and prevents you from getting lost when you start reading.
Find the entry point and trace the main path in execution order. Write the call chain on paper or in a scratch buffer. Follow the code the way the program follows it, not the way the diff presents it. Go end to end. Verify that the main path, followed to completion, does what the description says it does.
Walk the edges at each call site and data access. At each place where data enters or is transformed, ask: what if it's empty? What if it's null? What if it's the maximum valid value? What if it's one past the maximum? What if it's hostile? Note every edge that the code does not handle.
Scan for classic on the page defects. Off by one. Swallowed error. Resource opened but not closed on failure. Inverted condition. Missing await. You are pattern matching at this step, not tracing execution.
Read the tests as contracts. For each test, ask: what behavior does this guarantee? Would it fail if the code were wrong in the way I'm worried about? Flag trivially true assertions, tests of untouched paths, and missing edge coverage. If logic is complex, pull and run.
Write your correctness comments. Each comment must name: the specific line or block, the scenario under which it fails, and what the correct behavior should be. Keep these separate from preferences. If you have preferences too, note them but do not label them as correctness issues.
Make your verdict explicit. Approve if you are satisfied the code is correct under all inputs that matter. Request changes if there is a real correctness issue. Do not leave the review in an ambiguous state.

Produce the Artifact.

Copy this checklist into your review notes for every diff you review. Fill it out before writing a single comment. It is your insurance against the most common correctness misses.

Pitfalls.

Pitfall 1: Reviewing diff order as execution order

The tell: you read top to bottom through the diff, finish, and write comments, but you described a problem in the helper function without checking how the main path calls it, or you missed that the validation in hunk three is actually the guard for the logic in hunk one.

Fix: before reading any code in detail, find the entry point and write the call chain. Read the diff in call chain order, not file order. Keep a physical scratch buffer for this, it takes three minutes and prevents the most common miss.

Pitfall 2: Trusting that tests exist without reading them

The tell: you look at the tests section of the diff, see that new tests were added, and feel a sense of comfort without reading what they actually assert. Your review notes say "tests added, good."

Fix: read every assertion. For each one, ask the adversarial question: could this assertion pass even if the code were wrong in the way I'm worried about? A single tautological assertion should make you slow down and read more carefully, not just flag the one assertion and move on.

Pitfall 3: Cosmetic first reviewing

The tell: the first five comments you write are about variable names, formatting, or style. You have not yet written a single comment about correctness. The author resolves your cosmetic comments and re requests review; you approve without having ever checked whether the logic is sound.

Fix: hold all cosmetic comments until after you have finished the correctness pass. Write them last, after you have confirmed the code is correct. Better yet, hold cosmetic comments for a separate, clearly labeled pass. Correctness is the first job. Everything else comes after.

Pitfall 4: Vague "this seems off" comments instead of named scenarios

The tell: your comment says "I'm not sure this handles all the cases" or "this looks like it might have an issue" or "is this correct?" without specifying what case, what issue, or what correctness claim you're questioning.

Fix: force yourself to complete the sentence: "If specific input or scenario, this code will specific wrong behavior, because specific reason." If you cannot complete the sentence, you do not yet have a correctness comment. Do more tracing, or ask a clarifying question rather than issuing a vague warning.

Pitfall 5: Raising preference as correctness

The tell: you write a correctness comment about the choice to use a for loop instead of a map, or the decision to use an early return instead of a nested condition, or the name of an intermediate variable, all of which are correct implementations, just not the ones you would have chosen.

Fix: apply the scenario test before every comment. "If X, then Y happens, which is wrong." If your concern cannot be reduced to that form, it is not a correctness concern. Label it as a preference or suggestion, or save it for after the correctness issues are resolved. This protects your credibility: when you say "this is wrong," people will know you mean it.

Pitfall 6: Assuming the happy path is the only path

The tell: you trace the main path successfully, confirm it produces the right result, and approve the PR. You did not ask what happens when the database is unavailable, when the network call times out, when the user sends a payload that is missing a required field, or when the service is called twice concurrently with the same ID.

Fix: after tracing the happy path, explicitly ask "what are the failure modes?" Write them down. The main path is your baseline. The failure modes are where correctness review earns its value.

Terms Used.
Correctness: The property of code that it does what it is intended to do, returns the right output for the given input, handles errors appropriately, and does not produce unintended side effects. Correctness is always relative to a stated purpose.
Edge case: An input or condition at the boundary of the expected input space, empty, null, maximum, minimum, or adversarially constructed, where code is especially likely to behave incorrectly. Most production bugs live in edge cases, not on the happy path.
Off by one: A class of defect in which a loop bound, index, or range is wrong by exactly one, iterating one time too many, accessing the element one past the end, or excluding an element that should be included. Off by one errors are extremely common and often invisible to authors because they feel correct during writing.
Error path: The execution branch taken when something goes wrong, a function returns an error, an exception is thrown, a network call fails. Error paths are distinct from the happy path and require explicit review; they are where swallowed errors and resource leaks most often appear.
Resource leak: A defect in which a resource, file descriptor, database connection, network socket, lock, is acquired but not released, either because cleanup code is missing entirely or because an unexpected failure path bypasses the cleanup.
Test coverage vs test efficacy: Test coverage measures whether tests execute a given line or branch. Test efficacy measures whether tests would actually fail if the code under test were wrong. A test can achieve high coverage while having low efficacy, it executes the code but asserts the wrong thing, or asserts something trivially true.
Happy path: The execution path for a well formed, cooperative input, the case where everything goes as expected and no errors occur. The happy path is the path authors think about most carefully and test most thoroughly; it is also the path least likely to contain bugs.
Hunk: A contiguous block of changed lines in a diff, typically preceded by a header showing the line range. Hunks appear in file order, not in execution order, and reviewing them in hunk order is one of the most common correctness review mistakes.
Idempotence (preview): The property of an operation that it produces the same result whether it is called once or many times, relevant to correctness when reviewing operations that might be retried or called concurrently. Covered in depth at rung 7.

Going Deeper.

Read: Take a PR that was merged to your main branch in the last month, one you did not author. Read it cold, using the workflow in this lesson. Write a correctness checklist. What would you have caught? What did the original reviewers catch? What did everyone miss?

Practice: The wrong vs preference split is hard to internalize without deliberate practice. After your next real review, go back through every comment you wrote and classify each one: is this a correctness issue (I can name a scenario where it fails), a preference (I would have done it differently, but it's correct), or something else (a question, a suggestion)? Notice the ratio. For most reviewers early in this practice, the ratio of preferences labeled as correctness is surprisingly high.

Practice: Write five correctness comments about a real or imagined function, each one naming a specific scenario. Then try to write five preference comments about the same function. Notice how the format differs: correctness comments have a "if X then Y" structure; preference comments have an "I would have." structure. Training your fingers to reach for the right format before you think too hard about which category it is will make you a faster and more trustworthy reviewer.

Bridge to Rung 4: Now that you can find correctness issues, the next question is how to communicate them, and how to communicate everything that is not a correctness issue, in a way that is honest about their weight. A blocker buried after three nits gets missed. A nit labeled as a blocker destroys trust. Rung 4 introduces the severity labeling system that makes your review comments legible: nits, questions, suggestions, and blockers, each with its own format and its own expectation for how the author responds. Once you can separate what is wrong from what is merely different, you are ready to communicate that separation explicitly.


Part 8. Labeling Feedback Severity.

Rung 4, Labeling Feedback by Severity: Nits, Questions, and Blockers.
A review without labels is a to do list where a typo and a production bug look identical: the author either treats everything as mandatory and wastes a day, or treats everything as optional and ships the bug.

Tier: Novice Lesson handle: A review with every comment tagged nit/question/suggestion/blocker (each blocker justified), plus the author side disposition of each: fixed, declined with reason, answered, or deferred.

Intuition.

Imagine you come home to a note from a roommate that reads:
"There's a spider in the bathtub. The milk is low. Someone left the front door unlocked all night. The recycling goes on Wednesdays, not Thursdays. The stove burner clicks when it's not on, might want to get that checked. Also the front door was unlocked."

You read this list. You feel a low grade anxiety. You don't know if you're being gently reminded about recycling or whether someone actually entered the house last night. Everything on the list has the same visual weight, a dash, a sentence, a period. You'll either spend the whole morning fixing everything (recycling, milk, spider, stove) before you can think about whether the door was actually a problem, or you'll skim the note, feel vaguely like you handled it, and forget the door entirely.

An unlabeled code review does exactly this. The reviewer drops fifteen comments. Some are "this variable name could be clearer." Some are "this will silently corrupt data for any locale that uses a comma as the decimal separator." From the author's perspective, looking at a wall of comments, both of those look like line items. The comment about the variable name is probably longer and more eloquent, the reviewer had opinions. The comment about locale is short because the reviewer assumed the author would immediately understand the stakes. So the author spends forty minutes bikeshedding the variable name, approves the locale bug as "understood," and ships.

This is not a failure of intelligence. It's a failure of interface design. The review thread is an interface, a set of signals the author has to parse and act on. When every signal has the same shape, the author is forced to infer weight from context, from tone, from the reviewer's personality, from how long the comment is, from whether the reviewer usually pushes hard on things. That is an enormous and unfair cognitive load, and it introduces all kinds of bias. Verbose reviewers sound more important. Terse senior engineers sound optional. Important concerns get buried under the rubble of style preferences.

The fix is simple and powerful: label every comment with its weight before you send the review. Not because labeling is a bureaucratic ritual, but because it converts an opaque wall of opinions into a clear task list, and it forces the reviewer to commit to their own convictions before asking an author to act on them.

This lesson teaches the shared vocabulary for doing that, the discipline of applying it consistently, and the reciprocal author skill of disposing of each labeled comment correctly.

What's actually happening.

The four tier severity vocabulary.

Most teams that adopt explicit severity labels converge on something close to the same four tier vocabulary, even if they use different words. Here is the vocabulary, with each level defined by what it asks of the author.

Nit (short for nitpick): A take it or leave it preference. The code works. The code is correct. The code is probably maintainable. The reviewer would have done it slightly differently, a variable name they find slightly more expressive, a line break that aids their personal readability, a comment they'd phrase differently. A nit is, by definition, non blocking. The author should not feel any pressure to act on it. The reviewer should not feel slighted if the author doesn't. A review full of nits that the author ignores all of is a perfectly successful review. Nits exist to transmit taste across the team without exerting power. They're the "fwiw" of the review world.

The word "nit" earns its keep precisely because it is dismissive in the right direction. By calling something a nit, the reviewer is self labeling: "this matters to me personally but I know it doesn't rise to the level of a requirement." That self awareness is a gift to the author.

Question: A genuine request for understanding, not a rhetorical challenge. The reviewer does not understand why the code does what it does, or they want to confirm they're reading the logic correctly. This is not the same as "why on earth would you do this" dressed up in a question mark, that is a blocker wearing a costume. A real question is one where the reviewer would genuinely update their view based on the answer. If the author explains the reason and the reviewer goes "oh, got it, that makes sense," the question was legitimate. If the reviewer was always going to say "that's still not acceptable," the question was a blocker pretending to be neutral.

Questions have low to no action requirement on the author's side, unless the answer reveals a problem. They often produce one of two outcomes: the author clarifies in the code (a comment, a better name, restructured logic) so the question doesn't arise for the next reader, or the author clarifies in the thread and the reviewer's concern dissolves. Either is fine. Neither requires changing the code.

Suggestion: A proposed improvement that the reviewer believes would make the code better, but does not believe is necessary for correctness or safety. Suggestions have genuine weight, unlike nits, the reviewer is saying "I think this is worth doing", but they are explicitly not demands. The author should weigh a suggestion on its merits. If the suggestion makes the code cleaner or more robust, take it. If it would take two hours and deliver marginal value for a time sensitive fix, decline it gracefully and possibly file a follow up ticket. The key is that the author is exercising judgment, not just complying or refusing reflexively.

Suggestions are where the most interesting reviewer author dialogue happens. A suggestion invites a real conversation: "here's a better way," "here's why I didn't do it that way," "actually you're right, let me pull that thread." This is the zone where good teams get smarter together.

Blocker / Must: A change that must happen before merge. The reviewer is asserting that, in their view, shipping this as is would be wrong, wrong in terms of correctness, safety, security, contracts with other systems, team standards that actually matter. Blockers require justification. An unjustified blocker is just an order. "Blocker: rename this variable" with no explanation is a reviewer abusing the severity vocabulary to launder a nit as a requirement. A justified blocker sounds like: "Blocker: this query does not sanitize user input and is injectable, must fix before merge," or "Blocker: this bypasses the authorization check that every other endpoint uses, even if the intent is different, it needs the same guard or an explicit exception with a comment."

The justification is not optional ceremony. It does three things: it forces the reviewer to check their own convictions (can I actually explain why this must change?), it gives the author enough information to fix it correctly rather than just guess at what the reviewer wants, and it makes the conversation legible to a third party, a tech lead, a future engineer reading the PR history, who can evaluate whether the block was warranted.

The principle beats the exact words.

Some teams use, as comment prefixes. Some use. Some use emoji: 🔴 for blockers, 🟡 for suggestions, ⚪ for nits. Some use GitHub's built in "comment" vs "request changes" at the review level and then add severity inline. Some write, in brackets at the start of the comment.

The exact form does not matter. What matters is that every comment in a review carries a legible signal about its weight, and that signal is consistent enough that the author can rely on it without having to decode the reviewer's personality or re read comments multiple times to infer intent. If your team already has a convention, use it. If your team doesn't, the simplest version is a prefixed word: start every comment with the severity, then say your thing. The overhead is three to five keystrokes. The value is enormous.

The conventional comment prefix pattern (sometimes called "conventional comments" after a written proposal by a developer named Paul Slaughter, though the underlying idea predates that writeup by years) exists for exactly this reason: it gives teams a shared grammar so that comments are parsed unambiguously. You don't need to adopt any specific spec. You need to adopt the discipline of labeling.

Layout discipline: where the labels appear matters as much as whether they exist.

Imagine a reviewer who dutifully labels every comment, but opens the review with eight nits, then buries a blocker somewhere in the middle of the thread, then closes with four more nits. The author reads the first eight comments. They're all nits. They start to feel like the reviewer is being fussy. Their attention drifts slightly. They get to the blocker, but their mental model of the review is already "this is mostly style stuff." The blocker lands with diminished urgency.

This is a presentation failure, not a labeling failure. Labels help, but layout amplifies them. Two practices prevent this:

First, lead with the blockers. If there are any, mention them at the top of the review summary comment before listing anything else. "There are two blocking issues I need addressed before merge; everything else is a nit or suggestion." This sets the correct frame immediately. The author knows what the review costs before they read a single inline comment.

Second, do not use volume to manufacture urgency. A review with eleven nits and one blocker should feel like a review with one blocking issue. If the author walks away feeling like they got eleven things wrong, the labeling hasn't done its job. The summary frame carries the emotional weight; the individual labels carry the mechanical weight. Both need to point in the same direction.

The author's side: disposing of each comment correctly.

The reviewer's job ends when they submit the review. The author's job is to close every open thread with a clear disposition. Not a vague "done" on everything, a disposition that tells the reviewer what happened so they can confirm and approve without re reading the whole diff.

Each labeled comment deserves a specific kind of response:

Blockers: fix them, then confirm. If you disagree with a blocker, say so clearly and with reasons, "I don't think this is injectable because the ORM parameterizes this query automatically; see the docs link", but don't ignore it or close the thread unilaterally. The reviewer blocked for a reason; either address the reason or surface the disagreement so it can be resolved explicitly.

Suggestions: weigh them on merit, then act or decline with one sentence. "Good call, done" or "Opted not to, the extra abstraction would be harder to follow for a one time transformation; opened a ticket to revisit if it recurs" are both complete dispositions. What is not complete is silently ignoring a suggestion and marking the thread resolved. The reviewer put in effort; they deserve a word.

Questions: answer them. If the answer reveals that the code needs to change, change it. If not, answer in the thread, and if the answer reveals that the code's intent was unclear, consider whether a comment in the code itself would prevent the same question from arising again.

Nits: take or leave, but close the thread. "Thanks, fixed" or "Leaving as is, I find the current form clearer, but noted" are both fine. What erodes the system is authors who silently dismiss nits without acknowledgment and reviewers who then re raise the same nit next PR because they never knew if it was seen. One word closes the loop. No one needs a five paragraph essay defending a variable name choice.

The author's job is not to make the reviewer happy. It is to process their feedback honestly and leave a clean record of what happened. That record is what allows a reviewer to approve quickly on the next pass, because they can see at a glance that every thread has a disposition.

How the convention compresses the review.

Here is the actual efficiency gain, stated plainly: when severity labels are present and reliable, the entire review to merge loop gets shorter.

Without labels, the author has to read every comment carefully, infer its weight, make a judgment call about how much the reviewer cares, and sometimes send a message asking "is this blocking or just a suggestion?" That's a round trip. If the reviewer is in a different time zone, that round trip is a day. For a PR that has three ambiguous comments, you might add three days to the merge time, not because the work was hard, but because the communication was fuzzy.

With labels, the author can triage in the first thirty seconds: "Two blockers, four suggestions, eight nits. I need to fix two things to merge. Everything else is optional." The author fixes the blockers, weighs the suggestions, acknowledges the nits, and sends the re request. The reviewer does a focused second pass: "Did the two blockers get addressed? Yes. Are there any new concerns? No. Approve." Done.

The label system also reduces the friction of declining feedback. When something is labeled a nit, the author can decline it without social anxiety because the reviewer already signaled it was take or leave. When something is unlabeled, declining it feels like dismissing the reviewer's concern. That asymmetry causes authors to over comply, accepting changes they disagree with to avoid conflict, which is bad for the code and bad for the relationship, because it breeds quiet resentment rather than honest dialogue.

Connecting to rung 3.

Rung 3 built the correctness eye: reading the diff against its stated purpose, tracing the main path, probing edges, and separating "this is wrong" from "not how I'd do it." That eye is necessary but not sufficient. A reviewer who finds a real correctness issue but buries it in a list of style comments hasn't done the author a service, they've hidden the signal in noise.

Rung 4 gives the correctness eye a voice. Now when you find something wrong on the main path, you know how to say "Blocker: this will return the wrong result for empty inputs, see the test I suggested below" in a way that is impossible to miss and impossible to misread. And when you notice a style thing while tracing that same path, you can drop it as "Nit: this loop could be a for readability" without inflating it into something the author has to fight with.

The two skills compound. Correctness without labels produces correct observations that don't land. Labels without the correctness eye produce well formatted but shallow reviews. Together they produce reviews that are both trustworthy and actionable.

The workflow (copy this).

This is the reviewer's workflow for a single comment, applied to every comment in the review.

Step 1: Write the comment in plain English first.
Say what you notice, what you expect, what the impact is. Don't worry about the label yet. Just get the thought out.

Step 2: Ask yourself: if the author ships this without addressing my comment, is that acceptable?
If yes, it is at most a suggestion. If it is truly preference only, it is a nit.
If no, it is a blocker. Confirm by asking: can I write a sentence explaining concretely why? If you can't, you are not certain enough to block.

Which severity label a comment earns, worked through in order.

Step 3: Prepend the label.
Start the comment with its severity, (or your team's equivalent). Do not soften blockers into suggestions to seem collegial. Do not inflate nits into suggestions to seem thorough. Use the label that honestly represents your view.

Step 4: For blockers, add the why immediately.
The "why" belongs in the comment itself, not in a follow up if the author pushes back. "Blocker: reason " is the minimum viable form.

Step 5: Before submitting the full review, read the comment list as a whole.
Are there any blockers? Mention them in the review summary before the author reads a single inline comment. Are there fifteen nits and nothing else? Consider saying so in the summary: "Nothing blocking here, mostly nits and one suggestion."

The author's workflow for each comment received:

Step 1: Read all comments before acting on any of them.
Get the full picture. Don't start fixing the first nit you see before you've found all the blockers.

Step 2: Sort by severity.
Blockers first. Then suggestions. Then questions. Then nits.

Step 3: Address blockers before anything else.
If you disagree with a blocker, surface the disagreement in the thread with reasons. Don't silently not fix it and hope the reviewer approves anyway.

Step 4: Weigh suggestions on their merits.
Ask: does this improve the code? Does it improve it enough to be worth the time and the diff churn? If yes, fix it. If no, decline with a sentence.

Step 5: Answer questions; consider whether the code itself should answer the question.
If a reviewer asked a question about why something works the way it does, and the answer is "good question, here's why," that answer might belong as a code comment more than a thread reply.

Step 6: Acknowledge nits.
"Fixed" or "leaving as is", one of those two, every time.

Step 7: Re request review with a summary.
Don't make the reviewer hunt for what changed. A one paragraph summary of what you fixed, what you declined and why, and what you deferred is the professional close.

Produce the artifact.

Here is the severity tagging convention block you can drop into a team wiki or PR template, followed by a sample tagged review with author dispositions.

Sample tagged review (reviewer side):
Review summary: Two blockers that need fixing before I can approve. Several suggestions worth considering. Rest is nits, ignore freely.

Line 42, This pulls the ID directly from request params and passes it to the database query without going through the authorization check that wraps every other endpoint in this controller. Even if the caller is authenticated, they could request any user's data by changing the ID. Must go through or equivalent before merge.

Line 78, Rescuing Exception catches Ruby's SignalException and SystemExit, which means this will swallow Ctrl+C and process termination signals. Should be. This is a known footgun in Ruby and will cause confusing behavior in production.

Line 103;
This can be written as, same behavior, conventional Ruby, and avoids the mutable accumulator. Not blocking; just cleaner.

Line 117, comment says "this is called once on startup"
Is this still true? I see it referenced in the recurring job scheduler on line 209. Want to make sure the comment isn't stale.

Line 134, tmp result
intermediate result might read more clearly, but this is a minor preference. Fine as is.

Sample author dispositions (same PR, second pass):
Re request summary: Fixed both blockers. Took the suggestion, you're right it's cleaner. Answered the question inline and updated the comment. Left the nit as is.

Line 42, blocker resolved: Added before the query. Confirmed with the test suite that all existing auth specs still pass.
Line 78, blocker resolved: Changed to. Added a comment explaining why.
Line 103, suggestion taken: Refactored to.
Line 117, question answered: You're right, the comment was stale. The method is called from the recurring job now. Updated the comment to reflect that.
Line 134, nit leaving as is: I find tmp result clear enough in a three line scope; noted though.

Pitfalls.

Pitfall 1: Unlabeled comments forcing the author to guess
The tell: the author replies "is this blocking or just a suggestion?" or, worse, doesn't ask and guesses wrong in either direction.
Fix: every comment gets a label before you submit. There is no comment weight so obvious that it doesn't need to be named. A reviewer who thinks "obviously this is blocking" is the reviewer whose "obvious" blockers get silently dismissed by authors who read the unlabeled comment as a preference.

Pitfall 2: The nit flood that reads as mandatory
The tell: the review has fourteen nits and one blocker, but the author's re request addresses all fourteen nits and nothing else.
Fix: put the blocker in the summary. If the author is spending time on nits while the blocker sits open, the layout failed, the author never got the right frame. Even a correctly labeled blocker can be visually swamped by volume. The summary exists to cut through that.

Pitfall 3: The buried blocker
The tell: the reviewer submits a review with a blocking security issue on line 200 of a 210 line diff, after 15 comments about formatting and naming. The author approves the PR without seeing the blocker, or sees it and doesn't register its weight.
Fix: if anything is blocking, it goes in the summary. "Before anything else: there's an authorization gap on line 200 that must be fixed." Inline comments are for detail; the summary is for importance hierarchy.

Pitfall 4: The blocker with no why
The tell: "Blocker: don't do it this way." The author either guesses at what the reviewer wants and fixes the wrong thing, or pushes back ("why not?"), which adds a round trip.
Fix: the why is not optional. If you can't write the why, you're not certain enough to block. Write "I'm not comfortable with this because X, but I'd like to discuss before calling it a blocker" instead, that is honest and doesn't falsely escalate.

Pitfall 5: The author who treats every nit as a fight
The tell: the author writes a paragraph defending every nit as a matter of principle, and the review thread balloons into an argument about code style that exhausts both parties.
Fix: a nit was offered as take or leave. "Leaving as is" is a complete and professional response. You do not need to justify leaving a nit. The reviewer has already said it's fine to ignore. Save your energy for disagreements that actually matter, suggestions you believe are wrong, or blockers you think are unwarranted.

Pitfall 6: The reviewer using "blocker" for personal preference
The tell: "Blocker: I prefer tabs to spaces," or "Blocker: this naming convention doesn't match how I would write it," with no team standard cited and no correctness implication.
Fix: ask yourself before labeling: if a senior engineer who doesn't share my preference reviewed this, would they also block? If not, it's not a blocker, it's a nit or suggestion wearing a blocker costume. Using "blocker" for preferences degrades the signal for everyone. Authors learn to dismiss blockers if they've been burned by false ones.

Terms used.
Nit: A take or leave reviewer preference. Non blocking by definition. The author may ignore it without explanation, though a one word acknowledgment is courteous.
Question: A genuine reviewer request for understanding, not rhetorical, not a disguised blocker. Non blocking unless the answer reveals a real problem.
Suggestion: A proposed improvement the reviewer believes would make the code better, but does not require for merge. The author should weigh it on merit and respond either way.
Blocker: A change that must be made before the PR merges, in the reviewer's judgment. Always accompanied by a reason.
Severity: The weight of a review comment, how urgently and how firmly it demands author action. The scale runs from nit (no urgency, no demand) to blocker (required before merge).
Conventional comment prefix: A label prepended to each review comment to signal its severity, e.g. The exact words can vary by team; the principle is that every comment's weight is explicit and consistent.
Disposition: The author's resolution of a specific review comment: what was decided and why. Examples: fixed, declined with reason, answered, deferred.
Round trip: One full cycle of reviewer posts becomes author responds becomes reviewer reviews again. Each ambiguous comment that requires clarification adds a round trip. Labeled comments reduce round trips by eliminating the "is this blocking?" question.

Going deeper.

Read:
The "Conventional Comments" writeup (search the phrase, it is available as a short public document) gives a specific vocabulary and format for prefixes. You don't have to adopt it verbatim, but reading it will sharpen your intuition for what a well defined severity convention looks like.
Any writing on code review that distinguishes "required" from "optional" feedback will reinforce this lesson. The vocabulary varies; the principle is universal.

Practice:
On your next review, apply the convention mechanically: label every single comment before you post it. Pay attention to moments where you're tempted to write a preference as a suggestion or a suggestion as a blocker. The labeling forces honesty.
On the author side: practice declining a nit with two words, "leaving as is", and notice whether it feels uncomfortable. If it does, ask why. The discomfort usually points to a social norm in your team that is doing work the severity label should be doing instead.
Go back to a review you received recently and label every comment retroactively. How many were actually nits? How many were suggestions masquerading as blockers? What would you have done differently as the author if the labels had been there?

Bridge to Rung 5:
Rung 4 gives you the mechanics of communicating feedback weight clearly. Rung 5 raises the altitude: what do you do when your concern isn't about correctness or safety but about design, about layering, coupling, naming, abstraction level? Design concerns are genuinely harder to label because they are often legitimate and important without being blockers in any strict sense. The risk is that a reviewer who cares about design becomes a blocker on a time sensitive change that is functionally correct. Rung 5 teaches you to raise design concerns as tradeoff questions rather than verdicts, and to calibrate when a design issue is serious enough to hold the door versus when it belongs in a follow up conversation.


Part 9. Reviewing For Design.

Rung 5, Reviewing for Design Without Becoming a Blocker.
Above correctness sits structure: once you know a change is right, you have to ask whether it fits, and whether saying so out loud will help or just slow the team down.

Tier: Intermediate Lesson handle: A design review of a real diff with at least one structural concern framed as a tradeoff question, each design comment marked blocking or follow up with reasoning, including one place you let a reasonable choice stand.

Intuition.

Picture a building under construction. The first inspection is simple: do the bricks hold together? Is the mortar mixed right? Does each individual brick meet spec? That is correctness review, rung 3 work. You are checking the units.

Design review is the second kind of inspection, and it asks different questions: Are the bricks in the right wall? Is that wall loadbearing when the architect said it shouldn't be? Can a second floor be added without tearing out the staircase? Is the plumbing running through the structural core in a way that means every future renovation costs three times as much?

None of those problems will show up on a per brick check. A brick can be perfect and still be in the wrong place. The building can stand today and be nearly impossible to modify tomorrow. This is why design review exists as a distinct discipline, it operates at a higher altitude than correctness, asking about the shape of the solution rather than the correctness of each piece.

The catch is that design review carries a unique danger that correctness review does not. When you catch a bug, you are right or wrong and the evidence is right there in the diff. When you raise a design concern, you are almost always raising a tradeoff, a judgment call about which of several reasonable shapes serves the future better. And because design is inherently more subjective, it is much easier for a design reviewer to become a blocker without realizing it: the reviewer who insists on their preferred architecture, who withholds approval until the code looks the way they would have written it, who treats every structural judgment call as a flaw rather than a decision.

This lesson is about developing the altitude to see design concerns, the vocabulary to raise them as questions rather than verdicts, and the calibration to know when a concern actually blocks merge versus when it is better tracked and handled later. The goal is to make you a reviewer whose structural feedback consistently makes software better, without making it slower to ship.

What's Actually Happening.

The five things design review examines.

Design review is not a vague "does this feel right" intuition, though experienced reviewers sometimes make it look that way. There are specific structural dimensions worth examining, and naming them makes your feedback more useful and less arbitrary.

Layering. Most systems have some explicit or implicit notion of layers, a presentation layer, a business logic layer, a persistence layer, an integration layer. Layering exists so that each part of the system can be understood, tested, and replaced without tangling everything else. A common design flaw is when logic leaks across layer boundaries: a controller that reaches directly into a database query, a model that formats strings for a UI, a test that imports production configuration. The question is not "does this code work" but "does this code live in the right place, and does its placement preserve the layer boundaries we rely on?"

When layers leak, the immediate damage is small. The compounding damage is large: the next person who needs similar logic follows the pattern they see, and in six months you have business logic scattered across a dozen controllers, none of it testable in isolation.

Naming. Names are one of the most consequential design decisions in a codebase, and they are also one of the cheapest to change early and most expensive to change late. A name is a contract between the author and every reader who comes after. When a function named getUser also writes an audit log, or a class named UserService handles payment processing, the name is lying, and every future developer who encounters it will spend mental energy reconciling the name with the behavior. Naming review is not about style preferences; it is about whether the name creates or destroys understanding.

Coupling. Two things are coupled when a change to one requires a change to the other. Some coupling is unavoidable and correct, a payment form should know what a payment looks like. But unnecessary coupling is a slow tax: it makes changes harder to reason about, harder to test in isolation, and harder to deploy independently. In a review, coupling shows up as: a class that imports fifteen other classes to do its job; a function that takes a large object and only uses one field; a module that reaches sideways into another module's internals rather than going through a public interface. The design question is whether this coupling is inherent to the problem or incidental to the implementation.

Abstraction level and timing. Abstractions exist to hide complexity and let you work at a higher level. The failure modes are two: premature abstraction, where an interface is introduced before there are two concrete cases to justify it, locking in a design before the real shape of the problem is understood; and leaky abstraction, where the abstraction fails to actually hide the underlying complexity and callers need to understand the internals anyway. Both are worth raising, premature abstraction is expensive to back out of once more code depends on it, and leaky abstraction provides the cost of indirection without the benefit.

Corners that are expensive to back out of. Some design choices are two way doors, easily reversed if they turn out to be wrong. Others are one way doors: they shape the schema, the public API, the wire protocol, or the file format in ways that are hard or impossible to change after the fact. A design reviewer's job includes flagging one way door decisions and asking whether they have been made with appropriate deliberateness. This is not the same as blocking them, it is surfacing them so the author has the chance to confirm they meant to make a permanent choice.

Why design concerns are higher leverage than nits.

Nits matter. Consistency and clarity in small things does add up. But a nit in one file affects one file. A structural mistake in one PR, if it becomes the pattern, affects every PR that follows. The controller writes to the database pattern does not live in isolation; it gets copied the next time someone needs a similar result. The misleading name does not stay isolated; it seeds future code that trusts the name over the behavior. This compounding is why raising a design concern on a small PR is worth the friction, you are not just reviewing this diff, you are influencing the shape of all the code that comes after it.

The leverage also runs in the other direction. If you can name a structural pattern before it becomes established, "I notice we're adding database calls to controllers; should we talk about a repository layer?", you can prevent an entire category of technical debt. That conversation costs almost nothing when the first instance appears and a great deal when it is the hundredth.

Framing as tradeoff questions, not verdicts.

This is the core skill of design review and the place where most reviewers, even experienced ones, drift into the wrong mode.

A verdict sounds like this: "This is wrong. The controller shouldn't be hitting the database directly. Use a repository." It is stated as a fact. It leaves no room for the author's judgment. It implies the reviewer has considered all the tradeoffs and the verdict is settled. Even if the reviewer is right, this framing creates friction: the author's back goes up, the conversation becomes adversarial, and the reviewer is now the obstacle rather than a collaborator.

A tradeoff question sounds like this: "I notice the controller is calling the query directly here, is that intentional, or would routing it through a repository help keep the layer boundary clean? Either way I want to understand the choice." This does several things at once: it names what you saw, it names the concern, it signals that you might be missing context, and it genuinely invites the author's reasoning. If the author has a good reason, "this is a one time migration script, not production code", they can give it, and you can learn something. If they don't, the question has already surfaced the concern and they are now thinking about it.

The distinction matters even when you are confident you are right. Being right about the design flaw does not mean you know everything about the tradeoffs the author navigated: time pressure, deliberate temporary decisions, constraints you cannot see from the diff. A tradeoff question is epistemically honest, it acknowledges that the author knows things you don't, and practically effective, because it gets you to the right outcome faster.

One useful framing device: state what you observe, name the concern it creates, then ask whether the author considered the alternative. "I see X. One thing X tends to cause is Y. Was Z considered?" This is concrete, names the risk without asserting it as definitive, and opens the door.

The bottleneck trap.

Design review is where good reviewers most often accidentally stall the team. It is worth being direct about why this happens.

A correctness problem has a clear resolution condition: fix the bug, and the blocker is gone. A design concern often does not. "The abstraction is too thin" or "these things are more coupled than they should be" do not have a single correct resolution, there are multiple ways to improve them, reasonable people can disagree about the degree of improvement required, and the reviewer's mental image of the ideal solution may not match what the author is willing or able to produce in a reasonable time. The result is a PR that sits, accrues comments, gets revised, sits again, and eventually ships after an argument that consumed more energy than the original coding.

The antidote is calibration: the disciplined practice of sorting design concerns by whether they actually justify blocking the merge. The question to ask is not "is this the best possible design?" but "does this design create a problem serious enough that shipping it now makes future work materially harder?" For many concerns, the honest answer is no, the change works, it is correct, it is a reasonable judgment call, and the design question is worth discussing but not worth delaying a two day review cycle over.

Blocking versus follow up.

This is the most operationally important distinction in design review, and it is worth spending time on.

A blocking design concern is one that satisfies several conditions: the current design will create real, not hypothetical, future pain; the cost of fixing it grows significantly if it ships as is; and the fix is within the scope of the current PR (it does not require a separate redesign). The paradigm case is a one way door decision being made without full awareness, a schema migration, a new public API, a serialization format that will be baked into stored data. These warrant blocking because once they ship, you cannot take them back without disproportionate effort.

A follow up concern is one where the design is suboptimal but correct, the change is reversible or the issue is contained, and fixing it now would require expanding the PR scope or the author's time in a way that is not proportionate to the risk. In this case the right move is to name the concern explicitly, mark it as non blocking, and create a ticket so it does not disappear. "Non blocking, but I'd love a follow up ticket for this, the layering concern here is going to keep surfacing until we address it."

Making the blocking/non blocking call explicit in your comment is important. It removes ambiguity. Without it, the author does not know whether you are holding approval or just musing, and the PR stalls while they try to figure that out. With it, you have given them the information they need to act: fix this before merging, or log it and merge.

The hardest distinction: flaw versus preference.

Every reviewer who has been doing design review for a while has a moment of honest self examination where they realize: some of what I've been calling design concerns are actually just how I would have done it.

A design flaw is a structural problem that will cause real pain, bugs, compounding complexity, inability to test, difficulty adding the next feature, production incidents. It has identifiable consequences that are not dependent on personal style.

A design preference is a choice you would make differently, but where the author's choice is also reasonable and does not create the kind of damage above. Different names for the same thing. A slightly different partition of responsibilities. An architectural style that is unfamiliar to you but coherent in its own terms.

Conflating these two is one of the most common and most corrosive mistakes in design review. When a reviewer overrides preferences as though they were flaws, the damage is not just to this PR, it is to the author's sense of ownership and agency. If every judgment call you make gets replaced with the reviewer's judgment call, you stop making judgment calls. You start writing code you think the reviewer wants rather than code you've thought through. The reviewer has effectively made themselves the de facto architect, but without any of the context or accountability of that role.

The test for flaw versus preference is: can I describe the specific, concrete bad outcome that the author's choice will produce? Not "I find this less clean" or "I would have done it differently", but "this will make it impossible to test X without spinning up Y, which will cause Z." If you cannot pass that test, you may be looking at a preference.

This does not mean you cannot share preferences. You can. But mark them as preferences: "Personal taste, feel free to ignore, I'd have split this differently, but I can see the logic in how you've grouped it." That comment adds value without overriding the author's judgment.

The Workflow (Copy This).

Step 1: Read the description first. Before looking at a single line of code, read the PR description. What problem is it solving? What approach did the author choose, and did they say why? What explicitly was left out? You cannot evaluate whether the design fits the system without knowing what the author was trying to do. A design comment that would be correct about code written for one purpose may be wrong about code written for another.

Step 2: Form a fit hypothesis before diving in. After reading the description, ask yourself: based on what I know about this codebase, what design shape do I expect? Where should the new logic live? What should it be coupled to? What layer should it be in? Having a hypothesis before you read makes you a better reader, you notice divergences when they appear rather than absorbing the code passively.

Step 3: Read the diff looking for layer, name, coupling, abstraction, and permanence. Go through the diff actively, holding the five design dimensions in mind. Do not look for bugs at this stage, you did that at rung 3. Ask: does each piece live in the right place? Do the names tell the truth about what the code does? Are new dependencies introduced, and are they appropriate? Is any new abstraction earning its indirection? Are any one way door choices being made?

Step 4: For each concern, write a tradeoff question, not a verdict. Draft your comment with: what you observe, the concern it creates, and an invitation for the author's reasoning. "I see X. One consequence of X is Y. Was Z considered, or is there context I'm missing?" Keep it short. Do not write a design document in the comment, name the concern and ask.

Step 5: For each concern, decide blocking or non blocking. Is the design choice creating a one way door problem? Will it make the next feature materially harder? Is it incorrect or leaking in a way that will cause real production problems? If yes, blocking, say so explicitly. If the concern is real but the change is reversible, correct, and time sensitive, non blocking, say so explicitly, and make a note to file or suggest a ticket.

Step 6: Find one place to explicitly let a reasonable choice stand. This is not optional. Finding a choice you might have made differently and naming it as reasonable is part of reviewing well. It signals to the author that you have genuinely engaged with their decisions rather than pattern matched for departures from your own style. "I'd have kept these in separate files, but this works and I can see the cohesion argument for grouping them together, leaving it."

Step 7: Record non blocking concerns as tickets before approving. If you are marking something non blocking and intending to approve, do not let the concern dissolve. Create a ticket, paste the link in the comment, and request it be referenced in the PR. This is how non blocking concerns get followed up rather than forgotten.

Produce the Artifact.

The lesson handle is: a design review of a real diff with at least one structural concern framed as a tradeoff question, each design comment marked blocking or follow up with reasoning, including one place you let a reasonable choice stand.

Use these two reference tools to produce it.

Design Review Lens Checklist.

Work through this against any diff before leaving design comments.

Blocking vs. Non Blocking Decision Rubric.

For each design concern you've identified, run it through this rubric.

Stop at the first "No", that's the blocking/non blocking rubric as a decision path.

Pitfalls.

Pitfall 1: Design verdicts instead of questions.
The tell: your comment uses declarative language, "this is wrong," "you should use X," "this doesn't belong here", without asking about the author's reasoning or naming the tradeoff.
Fix: before posting any design comment, read it back and ask whether it could be mistaken for a verdict. If it could, rewrite it as an observation + concern + question. You lose nothing, if you are right, the author will see it; if you are wrong, you learn something.

Pitfall 2: Blocking a correct, working change over a preference.
The tell: you are withholding approval, but when you try to pass the "flaw vs. preference test", describe the specific concrete bad outcome, you cannot articulate one. Your concern is that you would have done it differently.
Fix: mark the comment as a preference explicitly, let the change merge, and either drop the concern or file it as a low priority style conversation. Do not use your approval as leverage to enforce your preferred style.

Pitfall 3: Rewriting the author's design in your head and demanding it.
The tell: your review includes multi paragraph descriptions of how you would have architected the solution, with implicit or explicit requests for the author to implement your version instead.
Fix: describe the problem you see, not the solution you would implement. "The controller knowing about the schema directly makes it harder to test" is useful. A three paragraph alternative architecture in the comment is scope creep in reviewer form, you are expanding the PR into something the author didn't sign up for.

Pitfall 4: Scope creeping the PR with adjacent fixes.
The tell: you find a real design concern in the PR, and while describing it you realize there are related problems in adjacent code, so you ask the author to fix those too.
Fix: review what is in the diff. Adjacent code that was broken before this PR is not the author's problem to fix in this PR. If you want it fixed, file a separate ticket. Expanding PR scope mid review creates resentment and delays; it also makes the PR less reviewable, which hurts future review quality.

Pitfall 5: Never raising design concerns until the code is too established to change.
The tell: you notice a structural issue but think "it's just one PR, I'll raise it later", and "later" never comes because the pattern has shipped in five more places by then.
Fix: the first instance is the cheapest time to name a pattern. You do not need to block the first PR; you need to name the concern and create a ticket. "I want to flag that this is the second time we've added a query directly in a controller, I don't think it's a crisis yet, but worth a team conversation before it becomes a pattern."

Pitfall 6: Confusing "reversible" with "fine to ignore."
The tell: you categorize a concern as non blocking because it is technically reversible, and then assume it will therefore get fixed, when in fact it will not.
Fix: "reversible" governs whether to block merge, it does not mean the concern will be addressed unless you take explicit action. Non blocking concerns that matter need tickets, owners, and follow up. If you are not willing to do that work, ask yourself whether you actually believe the concern matters.

Terms Used.
Abstraction: A design element that hides the details of an implementation behind an interface, allowing callers to work at a higher level. Abstractions add value when they genuinely hide complexity; they add cost without value when callers still need to understand the internals (leaky) or when they are introduced before there is more than one concrete use case (premature).
Blocking: A review verdict or comment that indicates the concern must be resolved before the change merges. In design review, blocking is reserved for concerns that will create real, compounding pain and cannot be cheaply reversed if shipped.
Cohesion: The degree to which the elements inside a module, class, or function belong together, that is, they serve a single, coherent purpose. High cohesion makes code easier to understand and test; low cohesion means a unit is doing multiple unrelated things.
Coupling: The degree to which one piece of code depends on the internals of another. Necessary coupling (a payment form depends on the payment model) is unavoidable. Incidental coupling (a function takes a large object to use one field) adds fragility without adding clarity.
Design review: A review pass that operates above the correctness level, asking whether the change fits the system's structure, whether it respects layer boundaries, introduces appropriate abstractions, names things accurately, and avoids one way door decisions made without deliberateness.
Follow up ticket: A recorded work item created to track a concern that did not block the current merge but should not be forgotten. A non blocking design comment without a follow up ticket is a comment that will be ignored.
Layering: The practice of organizing code into layers (presentation, business logic, persistence, etc.) so that each layer can be understood and modified without tangling the others. Layering review asks whether new logic lives in the appropriate layer and whether any layer boundaries are being crossed without a stated reason.
Non blocking: A comment or concern that is raised but does not prevent the change from merging. Explicitly marking a comment as non blocking removes ambiguity and lets the author act without waiting for a separate signal about whether approval is being held.
One way vs. two way door decision: A framing for decision reversibility. Two way door decisions can be undone cheaply if they turn out to be wrong. One way door decisions, schema changes, public API shapes, wire formats, stored data structures, are difficult or impossible to reverse after the fact. Design review flags one way door decisions so they are made deliberately.
Premature abstraction: An interface, class, or layer introduced before there are at least two concrete use cases that justify it. Premature abstraction locks in a design before the real shape of the problem is understood, making the abstraction expensive to change when the second use case turns out to be different from what was assumed.
Reversible decision: A design choice that can be changed later with proportionate effort. Reversibility is the key input to the blocking/non blocking decision: a concern about a reversible decision can often be tracked as a follow up rather than blocking merge.
Review bottleneck: The condition where the review process, rather than the quality of the code, becomes the limiting factor in how fast the team ships. Design review is the most common source of bottlenecks, because design concerns are harder to resolve unambiguously than correctness concerns.
Scope creep: The expansion of a PR or task beyond its original stated purpose. In review, reviewer scope creep happens when a reviewer asks the author to fix problems that are adjacent to the diff rather than part of it. This delays the current PR and damages the author reviewer relationship.
Verdict: A review comment that states a conclusion as fact rather than asking a question or naming a tradeoff. Verdicts are appropriate for clear correctness bugs; they are almost always wrong for design concerns, where the author may have context the reviewer lacks.

Going Deeper.

Read: Find a closed PR in your own codebase that had a multi round design conversation. Read the full comment history: which comments were framed as questions, which as verdicts? Which ones blocked merge, and was blocking justified by the criteria in this lesson? What happened to the concerns that were marked non blocking, were they followed up? This is one of the most instructive exercises available to an intermediate reviewer.

Practice: Take any PR you're currently reviewing or have recently reviewed, and run it through the Design Review Lens Checklist. For each concern you find, write out both the verdict form and the tradeoff question form. Notice how much the conversation changes when you read them side by side. Then apply the Blocking/Non Blocking Rubric to each concern and see whether your initial instinct, to block or not, survives the structured test.

Practice the flaw vs. preference call specifically: For each design concern in that PR, try to complete this sentence: "If this ships as is, the specific concrete bad outcome will be." If you cannot complete it precisely, you may be looking at a preference. Do this for five PRs and you will develop much faster intuition for where the line is.

Bridge to Rung 6: This lesson has been about how to give design feedback well, how to raise concerns that serve the author rather than frustrating them. Rung 6 flips the perspective entirely: now you are the author, and the design feedback is coming at you. The skills transfer in unexpected ways. Having practiced framing concerns as questions rather than verdicts will help you recognize when incoming feedback is framed that way, and when it is not. Rung 6 is about how to read the full review before reacting, how to distinguish genuine concerns from preferences you can push back on gracefully, and how to respond without performing agreement you don't feel or capitulating to feedback you believe is wrong. The hardest part of receiving design review is the same as the hardest part of giving it: the flaw versus preference distinction, from the other side of the table.


Part 10. Receiving Without Defensiveness.

Receiving Feedback Without Defensiveness.
The author's hardest skill: A comment is a sensor reading on your code, not a verdict on your character, learning to hear the difference is what separates engineers who get better from engineers who just get bitter.

Tier: Intermediate Lesson handle: Dispositions for a real review received, each comment marked act on / push back / clarify, a drafted response for one of each, and one defensive first instinct rewritten.

Intuition.

Picture a smoke detector. When it goes off, you do not argue with the detector. You do not say "you misread the situation" or "I've been cooking in this kitchen for years and nothing has ever actually caught fire." You walk over, look at the stove, and check whether something is burning. If there's smoke, you deal with it. If there's no smoke and the battery is dying, you swap the battery and move on. The detector was still doing its job. It was never insulting you.

A code review comment is the same instrument. Your reviewer scanned your diff and something tripped, a pattern that looked wrong, a name that confused them, an edge case their eye caught. The comment is the alarm. It is a data signal about the state of the code. The comment says nothing about whether you are a good engineer, whether you are smart, whether you worked hard, whether you deserve to be on this team. It says: "Here is something the detector noticed."

The reason this reframe is hard is that you wrote the code. You spent time on it. You made tradeoff decisions that involved real thinking. And now someone is pointing at your thinking and saying it might be wrong. The sting you feel at that moment is your ego waking up, not a reliable indicator that the comment is bad. The ego's job is to protect your self image. The code's job is to work correctly and be maintainable by people who aren't you. Those are entirely different jobs, and your ego is not qualified to do the second one.

Here is what years of receiving reviews poorly looks like at the team level: brilliant engineers who are painful to review because they treat every comment as a personal challenge. Reviewers who learn, over months, to soften everything, hedge everything, say "maybe consider" when they mean "this is broken", because direct language causes a standoff. A review culture that degrades into careful diplomacy around the one or two people who can't separate feedback from verdict. Work that ships slower than it should because the feedback loop got clogged with ego management.

Here is what receiving review well looks like: fast merges, reviewer trust that their catches matter, authors who get visibly better over time, a team where saying "I missed that" is a normal Tuesday, not a confession of inadequacy.

The skill is not about being passive. It is not about agreeing with everything. It is about routing each comment through the right question: is this suggestion correct?, not the question your ego wants to answer, which is: does agreeing with this make me look bad? The second question is completely irrelevant to shipping good software, and the habit of confusing it with the first is the thing that wrecks teams quietly and slowly.

What's actually happening.

The biology of being reviewed.

There is a real reason receiving feedback is hard, and it is worth naming plainly rather than pretending it is just a matter of professionalism. When someone points out a mistake in something you made, your threat detection activates. Your body does not cleanly distinguish between "a colleague noted a missing null check" and "a member of the group is questioning your standing." Both feel, at a low level, like social risk. The instinct to defend is genuinely automatic, not a character flaw.

Knowing this helps, because it means the first draft response you feel like typing is often not the response you should type. The first draft is generated by the threat detection system, not by your engineering judgment. The skill you're building in this lesson is the ability to insert a pause between the sting and the response, long enough to ask the right question.

Reading the whole review before you touch anything.

The single most useful mechanical habit in receiving review is: read every comment before you respond to any comment. This sounds obvious and almost nobody does it by default.

Here is why it matters. Reviews have a shape. A reviewer who leaves twelve comments may have five nits at the top, one real structural concern in the middle, and a genuinely positive note at the end. If you read the first nit, react to it, fix it, and come back to the next one, you're responding to the tree bark instead of the forest. You miss that the structural concern in the middle might invalidate three of the fixes you already made. You miss that the reviewer actually liked what you were trying to do and is trying to help you land it well.

More importantly: reading the full review before responding resets your state. You walked in primed for a fight because the first comment stung. After reading all twelve, you may find the reviewer caught something real and saved you real trouble. Gratitude is a much better state to respond from than defensiveness.

The shape reading also protects you from over indexing on tone. Reviewers are humans writing under time pressure. Curtness in review comments is overwhelmingly a product of haste, not contempt. "This will break on empty input" is not a dressing down; it is a person trying to communicate a fact in fewer words than you'd use if you had more time. Assume haste. Assume good intent. You will be right most of the time, and on the rare occasions you're wrong, you'll have lost nothing by giving the benefit of the doubt.

The three piles.

Every comment in a review belongs to one of three piles. Sorting before responding is the core workflow of this lesson.

Pile 1: Act on. The reviewer caught something real. A bug, a missing case, a name that genuinely misleads, a test that would pass when the code is wrong, a design problem you hadn't seen. These are the catches. Your job here is simple: fix it, acknowledge it clearly, and, this matters, actually thank the reviewer when the catch was real and significant. Not performed politeness. Actual acknowledgment that they found something you missed and that this is valuable. This trains the reviewer that their catches land, which makes future reviews better.

The failure mode on pile 1 is subtle: you agree with the comment but you do not actually make the fix, or you make a partial fix, or you make a different fix that doesn't address the root issue. This often happens when the fix is embarrassing or takes real work. The comment was in pile 1; the action failed to match. Reviewers notice when their catches don't get clean fixes.

Pile 2: Push back with reasons. The reviewer is wrong, or working from incomplete context, or applying a heuristic that doesn't fit this case. This happens. Reviewers are not infallible. Your job here is to push back with evidence, not with feeling.

Pushing back is not defensiveness. It is actually the responsible behavior. If the reviewer is wrong and you ship their change anyway, you have shipped a worse version of the code to avoid a hard conversation. That is its own failure, we'll come back to it under capitulation. The way to push back in pile 2 is: explain what the reviewer may be missing, cite the constraint or the reason that drove your choice, offer an alternative if there is one, and do it without escalating the emotional temperature. "I think this approach is necessary because X, happy to discuss" is a complete pile 2 response. The reasoning is the point.

One trap here: sometimes you'll feel like a comment is in pile 2 and it's actually in pile 1. Your first instinct after a sting is almost always "the reviewer is wrong." Before you write a push back, check: did you actually think about the comment, or did you just feel the sting and look for reasons to dismiss it? If you can steelman the reviewer's position and it still doesn't hold up, you're in pile 2. If the steelman revealed they might have a point, you've migrated to pile 1.

Pile 3: Clarify. You don't understand what the reviewer is getting at. The comment is ambiguous, the concern isn't clear, you can't tell what fix they're imagining, or the comment seems to be based on a misread of what the code is doing. This pile is for asking questions, not making arguments.

The failure mode here is arguing with a comment you haven't actually understood. You read the comment, felt defensive, constructed an interpretation that supported your existing code, and pushed back against that interpretation, while the reviewer was saying something else entirely. A clarifying question dissolves this whole class of standoff. "I want to make sure I'm reading this right, are you saying X or Y?" is a sentence that saves more review rounds than almost anything else.

The emotional trick with pile 3 is that asking for clarification can feel like admitting you missed something. It isn't. It is a sign that you are engaging seriously with the comment instead of batting it away.

The capitulation failure mode.

Defensiveness gets most of the attention in conversations about receiving review, but the equal and opposite failure is quieter and more insidious: capitulating to feedback you believe is wrong in order to avoid a hard conversation.

This looks like: reviewer suggests a change, you think the change is a bad idea, you make the change anyway because you want to be done, or you don't want to seem difficult, or the reviewer is senior to you and it feels risky to push back. The PR merges. The code you didn't believe in ships. In six months, someone has to debug it, and the thing that makes it hard to debug is the change you didn't believe in.

Capitulation is a failure of the same kind as defensiveness, just in the opposite direction. Defensiveness protects ego by refusing to update when wrong. Capitulation sacrifices the code to protect social comfort. Both put something other than "what's correct here" in the driver's seat.

The test for whether you should push back is not "am I confident enough" or "is the reviewer junior enough." The test is: do you have a reason? Not a feeling, a reason. If you can articulate why your approach is better for this case, you have an obligation to say so, clearly, with that reasoning visible. If you can't articulate a reason, maybe look harder at pile 1.

Observable graceful receiver behaviors.

There are behaviors that signal you have received a review well, and they are worth naming concretely because they are the level at which your teammates form their model of you.

No performed agreement. If you write "great point!" on a comment you're not going to act on, or on a comment you think is wrong, you are training your reviewer to distrust your responses. Reviewers who have been lied to by false enthusiasm start writing hedgier comments, softening real blockers because they don't know if you'll act on them anyway. If you agree, show it by acting. If you don't agree, say so. The asymmetry here favors honest disagreement over fake positivity.

Don't relitigate settled points. There are things your team has decided. Conventions that are already in the codebase. Decisions that were made before this PR, documented somewhere, alive in the culture. When a reviewer flags your violation of one of these, the response is to fix it, not to argue that the convention should be different. If you have a genuine architectural objection, that conversation belongs outside the review thread, after the PR merges. Using a PR comment thread to reopen a settled architectural debate makes the PR slower for everyone and makes the reviewer feel like their time is being disrespected.

Don't let a 30 second fix become a 3 day standoff. This happens constantly. A reviewer leaves a comment about something minor. The author feels stung and writes a long defensive reply. The reviewer responds. The thread grows. Three days later, both people have invested enough in the thread that neither wants to back down, and the actual fix would have taken half a minute. The expansion of a minor comment into a standoff is almost always driven by ego on the author's side, the original sting was minor but the response to the response became about being right. If the fix takes 30 seconds, make the fix and write "done." The reply does not need to be long.

Ask when unclear, don't guess and argue. This was in the three piles, but it bears repeating as a behavioral pattern. When you're unsure what a comment means, your default should be to ask. Not to guess the least threatening interpretation and run with it, not to guess the most challenging interpretation and push back against that. Ask. It is the faster path in almost every case.

Thank real catches. When a reviewer finds something that would have caused a real problem, a bug, a security hole, a race condition, a missing test, say so. Not "nice catch!" as a verbal tic, but actual acknowledgment: "this would have broken the retry path, good catch." This is good for the team and good for you. It models the behavior you want from others when you find their catches. It also, concretely, makes the reviewer feel like their careful reading was worth it, which means they'll read carefully next time.

The key separation.

There is one distinction that, if you can hold it clearly, resolves most defensive reactions before they become responses.

"Is this suggestion correct?", This is an engineering question. It has an answer. It involves looking at the code, thinking about the domain, considering the constraints. Your feelings do not affect the answer. This is the question that matters.

"Do I want to admit I was wrong?", This is an ego question. It has nothing to do with software quality. It does not affect whether the bug exists. It does not affect whether the name is confusing. It does not affect whether the test covers the edge case. This question is completely irrelevant to your job.

The conflation of these two questions is the entire mechanism of defensiveness. The sting you feel maps to the second question. The reason you find yourself writing a defensive reply is that your brain has substituted the second question for the first and is now trying to answer the wrong one. The intervention is to catch the substitution: "Wait. Am I thinking about the code right now, or am I thinking about my standing?"

Senior engineers who receive review gracefully are not people who have no ego. They are people who have learned to catch the substitution faster, route the comment to the correct question, and get an answer before they type.

The workflow (copy this).

Step 1, Read everything first.
Open the review. Read every comment from top to bottom without touching any of them. If something stings, note it and keep reading. Do not begin formulating a response until you have the full picture. Read for the shape of the review, where are the real concerns? Where are the nits? What is the reviewer trying to help you do?

Step 2, Take one breath (literally).
This sounds facile but is not. You read the review. Some of it stung. Your first draft responses are currently being generated by your threat detection system. Before you touch any response field, ask: "Am I in an ego state right now, or an engineering state?" If the former, wait. Get water. Write your responses in a scratch document first. Whatever it takes to get to engineering state.

Step 3, Sort every comment into a pile.
Go through each comment and assign it a pile: act on, push back, or clarify. Write the pile label in a scratch document if it helps. Flag the ones that your gut wants to push back on, those get extra scrutiny, because your gut's pile 2 instinct is statistically over triggered.

Step 4, For each pile 1 comment, make the fix.
Fix it cleanly. Don't make a partial fix. Don't make a different fix that sidesteps the issue. If the fix reveals a larger problem, say so, open a follow up ticket and note it in the thread. Acknowledge the catch with genuine words if it was a real one.

Step 5, For each pile 2 comment, draft a push back with evidence.
Write the reason your approach is correct for this case. Include the constraint or context the reviewer may not have had. Offer an alternative if there is one. Keep the emotional temperature level. "I kept this approach because X; happy to discuss if you see it differently" is a complete push back.

Step 6, For each pile 3 comment, draft a clarifying question.
Write what you understood the comment to mean, and what you're unsure about. "Wanting to make sure I'm reading this right, are you saying A or B?" Keep it specific.

Step 7, Look for any standoffs in the making.
Before you post your responses, scan: is there a thread that has already grown past two exchanges? Is there something you've been going back and forth on that could be resolved faster in a five minute call? If yes, suggest the call and write the outcome back into the thread afterward.

Step 8, Post and re request.
Post all your responses in one pass where possible, batching shows you read the whole review, not just your favorite comment. If all comments are addressed, mark the review as ready and re request from the reviewer. Don't leave it sitting with open threads and no signal.

Produce the artifact.

The deliverable for this lesson is applied to a real review you have received or can retrieve. For each comment in that review, you will produce a disposition, a drafted response, and one rewrite of a defensive first instinct.

Pitfalls.

Pitfall 1: Defending the first stinging note.
The tell: You read the first comment, it stings, and you immediately start composing a reply before reading anything else. The rest of the review might contain context that reframes that comment, or a real catch that softens the emotional state, or a note that the reviewer actually liked the overall approach. You'll miss all of it.
Fix: Read everything first. No exceptions. It takes five minutes and it changes the entire response.

Pitfall 2: Performative agreement.
The tell: You write "great point!" or "totally agree!" on comments you haven't actually internalized, either because you want to seem agreeable or because you're moving fast. The fix doesn't match the comment. Or you write the words but don't make the change.
Fix: Agreement without action is noise and trains your reviewer to distrust you. Only write agreement if you mean it. If you're going to act on it, act on it. Let the action speak.

Pitfall 3: Capitulating to feedback you believe is wrong.
The tell: You change the code to match a reviewer's suggestion, but you think the suggestion is a mistake. You do it anyway to end the conversation or because it feels risky to disagree with someone senior.
Fix: Cargo culting a reviewer's opinion onto a codebase is a failure of engineering integrity. If you have a reason, a constraint, a domain fact, a tradeoff the reviewer didn't see, say it out loud, clearly, with the evidence visible. You might be wrong and learn something. Or the reviewer might be wrong and you save the codebase. Either outcome is better than shipping code you don't believe in.

Pitfall 4: Relitigating settled points.
The tell: The reviewer flags something that matches an existing convention in the codebase, or a decision the team already made. Instead of fixing it, you write a reply explaining why the convention should be different.
Fix: The review thread is not the forum for architectural revisionism. Fix the current PR, then raise the convention question separately if you genuinely think it matters. Using a PR thread to reopen settled debates disrespects the reviewer's time and slows the merge.

Pitfall 5: Arguing with a comment you haven't understood.
The tell: The comment is ambiguous. Instead of asking what it means, you pick the interpretation that sounds most challenging to your code and argue against that. The reviewer was saying something else entirely. Multiple rounds of confusion follow.
Fix: Ask. "Wanting to make sure I'm reading this right, are you saying X or Y?" is one sentence that dissolves entire argument spirals.

Pitfall 6: Treating curtness as contempt.
The tell: The reviewer writes short, direct comments with no softening language. You read them as hostile or dismissive and respond defensively.
Fix: Most review curtness is haste. Assume good intent. A short comment is usually a reviewer's respect for your time, they're giving you the signal, not writing a dissertation. Respond to the content, not the tone.

Pitfall 7: Never thanking the reviewer for real catches.
The tell: Your reviews end with every comment resolved and no acknowledgment of the catches that actually helped you. The reviewer feels like a linting tool, not a collaborator.
Fix: When someone catches something real, something that would have caused a bug, a security issue, a bad customer experience, say so. Not as a verbal tic, but as a clear statement that their careful reading produced value. This is good team hygiene and costs nothing.

Terms used.
Defensiveness, The behavior of responding to code feedback as if it were an attack on your identity or competence, rather than a signal about the code itself. Defensiveness routes comments through ego protection instead of engineering judgment.
Good faith / assume good intent, The default interpretive posture toward a reviewer: their comments come from a genuine desire to improve the code, even if their phrasing is blunt, rushed, or unclear. Assuming good intent keeps the emotional temperature low and lets you respond to the content rather than the tone.
Push back, Disagreeing with a reviewer's suggestion by offering a clear reason, a domain constraint, a tradeoff, missing context, rather than a feeling. Pushing back with evidence is the responsible response to a comment you believe is wrong; it is not defensiveness.
Capitulation, Changing the code to match a reviewer's suggestion you believe is incorrect, in order to end the conversation rather than because you believe the change is right. The equal and opposite failure to defensiveness: sacrifices code quality for social comfort.
Performative agreement, Writing agreeable sounding responses ("great point!") without actually internalizing or acting on the feedback. Trains reviewers to distrust your responses over time.
Relitigate, Re opening a debate that the team has already settled, a convention, an architectural decision, a style rule, in the context of a PR review thread, rather than in the appropriate separate forum.
Clarify, The act of asking a reviewer to restate or explain a comment you haven't fully understood, rather than guessing at its meaning and arguing against your guess.
Ego vs data, The core distinction of this lesson: "is this suggestion correct?" is an engineering question that deserves an engineering answer; "does agreeing with this make me look bad?" is an ego question that is irrelevant to software quality. Conflating them is the mechanism of defensiveness.
Disposition, The decision you make about how to handle a specific review comment: act on it, push back with reasons, or ask for clarification. Sorting comments into dispositions before responding is the foundational habit of graceful review receipt.
Act on, The disposition applied to a comment where the reviewer caught something real and you should fix it or act on it. Distinguished from the others by the presence of genuine new information or a real improvement.
Verdict, The framing to avoid: treating a review comment as a final judgment on you or your work, rather than as a data point about the code. A comment is not a verdict; it is a signal.
Round trip, One full cycle of: author posts becomes reviewer responds becomes author addresses becomes reviewer re reviews. Graceful receiving compresses round trips by responding clearly and completely, reducing the back and forth caused by misread comments or incomplete fixes.

Going deeper.

Re read a review you reacted badly to.
Find a PR from the past several months where you felt defensive or remember being frustrated with the reviewer. Read the comments now, cold. Sort each one into a pile. Were any of them in pile 1 that you treated as pile 2 at the time? Were any of them unclear comments you argued with instead of asking about? This retrospective is more useful than most practice exercises because it uses real data.

Practice the three pile sort on your next real review.
Before you respond to your next incoming review, copy the sort table from the artifact and fill it out. Actually write down the pile for each comment before you begin responding. Notice when your gut is pointing at pile 2 and check whether a steelman moves it to pile 1.

Notice the ego/data substitution in real time.
For the next two weeks, when a review comment stings, catch the substitution. Literally ask yourself out loud (or in writing): "Am I asking 'is this correct' right now, or am I asking 'does this make me look bad'?" The goal is to shorten the lag between sting and routing. Eventually this happens fast enough that it's invisible.

Bridge to Rung 7, Reviewing for Security, Edge Cases, and Failure Modes.
Rung 7 puts you on the other side: you are the reviewer, and your job is to bring an adversarial lens, injection, authorization boundaries, race conditions, unbounded input, non idempotent retries. Understanding what makes a rigorous reviewer helps you receive their comments better. When a reviewer is probing your error paths and edge cases carefully, they are doing exactly what Rung 7 asks. Receiving those comments well, reading them as a security and correctness check on your code, not as an accusation, is easier when you understand the mindset they're coming from.


Part 11. Reviewing For Security And Edge Cases.

Rung 7, Reviewing for Security, Edge Cases, and Failure Modes.
Correctness asks "does it work?"; this asks "how does it break and who gets hurt?": Bring an adversarial lens to trust boundaries, injection, missing authorization, leaked secrets, races, non idempotent retries, unbounded input, probe the edges authors tested past, and weigh blast radius so your rigor lands where risk actually lives.

Tier: Advanced Lesson handle: A focused security/failure mode pass on a trust boundary change: named risks checked, edges probed beyond the author's tests, and an explicit blast radius assessment of the worst issue raised.

Intuition.

Picture two different people standing in front of the same pull request.

The first is the author. They have been living inside this code for days. They know what it is supposed to do. When they trace through it mentally, they trace the happy path, the path they designed, the path they tested, the path that ends with the feature working. They are not incapable of spotting problems; they are just wearing the wrong hat. Their mental model of the system fills in gaps that aren't actually filled in the code.

The second person is someone trying to break in. Maybe that is a bored external attacker probing your API. Maybe it is an automated scanner that knows nothing about intent and only follows data. Maybe it is the unlucky on call engineer at 3am who gets paged because a retry storm started double charging customers. None of these people care what the code was supposed to do. They only care what it actually does when the world stops cooperating.

When you do a rung 7 review, you are the second person. Not because you distrust the author, the author is almost certainly competent and careful, but because no one can wear both hats at once. The reviewer's job is to be the person the author could not be: the one who was not inside the design, the one who does not share the optimistic assumptions, the one who asks "yes, but what if someone sends this field as a hundred megabyte string, or calls this endpoint twice in rapid succession, or never calls the cleanup step at all?"

Think of it like a building inspector showing up after a skilled crew has framed a house. The crew did excellent work. The inspector is not there to admire it. They are there to open every wall cavity and ask "what happens when the pipe behind this drywall freezes?" They are not paranoid. They are targeted, they know which joints to probe, which materials to check, which load bearing walls to examine twice. They do not tap every square inch of flooring; they go directly to the places where failure would be structural.

That is the discipline this lesson teaches: not uniform suspicion, but targeted adversarial attention, applied to the places in a diff where the real risks live.

What's actually happening.

The trust boundary is where most vulnerabilities are born.

A trust boundary is the line where data crosses from a domain you control to one you don't, or vice versa. The outside world sends a request body: that data is untrusted. A user supplied filename is untrusted. A value read from a third party webhook is untrusted. A job queued hours ago by a user who has since been deprovisioned is untrusted in a different way: the user was trusted when they queued it, but circumstances have changed.

Most vulnerabilities happen not because engineers wrote obviously wrong code, but because they forgot to treat a crossing as a crossing. They handled the data correctly once it was inside the system, but they never put up the checkpoint at the door.

When you review a diff, the first thing to ask is: does this change touch a trust boundary? Common examples:
A new API endpoint or webhook handler that accepts user input
A new query, command, or file system operation that incorporates user supplied values
A new place where the system reads from a configuration source, environment variable, or external dependency
A change to authorization logic, what users are allowed to do, not just how they authenticate
A new background job, queue consumer, or scheduled task that processes input assembled earlier

If the diff touches none of these, the adversarial pass can be brief. If it touches one or more, it earns close attention.

The security risk families.

There are a handful of risk families that show up across languages and stacks. You do not need to memorize a thousand CVEs. You need to recognize these families and ask whether this specific diff is protected against them.

Injection. Untrusted input is placed into a query, command, template, or file path without validation, escaping, or parameterization. The classic example is a SQL query built by string concatenation; the same problem exists in shell commands, HTML templates, LDAP queries, XML documents, and file paths. The tell in a diff is any string that gets assembled from parts, where at least one part came from outside the system. The question to ask: is this ever escaped or parameterized, or is the author relying on the caller to have validated it first?

Missing authorization. The endpoint authenticates (proves who the user is) but does not check whether that user is allowed to perform this action on this specific resource. An authenticated user who changes the ID parameter in a request body and retrieves another user's data is exploiting a missing authorization check. In a diff, this shows up as a new handler that verifies the request's JWT but never verifies that the resource being fetched belongs to the caller. Authentication and authorization are different checks, and codebases frequently do the first while forgetting the second.

Leaked secrets. A credential, API key, token, or private key is committed to git history, written into a log line, or returned in an API response where it should not be. In a diff, this shows up as a string literal that looks like a key, a log statement that logs an entire object including its auth fields, or a serialized response object that includes a field marked as internal. Secrets in git are particularly insidious because deleting the file in a follow up commit does not remove the secret from history, it stays accessible indefinitely.

Sensitive data logged or returned. PII (email addresses, phone numbers, health data), session tokens, and internal system details are written to logs or returned to a caller who should not receive them. The log case is dangerous because logs are often aggregated into systems with broader access than the original endpoint. A debug log line that captures the full request body may capture passwords from login requests.

Missing input validation. The system accepts input without bounds checking, type checking, or content validation. A text field that accepts a string of arbitrary length can be used to exhaust memory or trigger pathological behavior in downstream parsers. A numeric field that accepts negative values may produce nonsensical results in business logic that assumes positivity.

Follow the data flow.

The practical technique for finding these issues is data flow tracing. Pick up the untrusted data at its entry point, the line where it crosses from outside the system to inside, and follow it forward through the diff.

Where does it go? Does it get validated at the entry point, or does validation happen inconsistently at a later step? Does it get parameterized before being passed to a query, or concatenated? Does it get stored somewhere? If stored, does it get re validated when it comes back out, or is it trusted because "we put it in the database, so it must be safe"? Does it end up in a log, a response, or a queue?

The goal is to trace every path the data can take and ask, at each step, whether the assumptions that step relies on are actually guaranteed. Often you will find that validation happens in the route handler, but the underlying service function accepts the data without checking, which means any caller of that service function, including new callers added months later, skips the validation.

The failure mode eye.

Security is not the only adversarial lens. Failure modes are just as important, and they cover scenarios that are not attacks at all, just the system encountering the world as it actually is.

Half completed writes leaving inconsistent state. A function writes to two places, updates a record and sends a notification, or inserts a row and updates a counter. If it fails after the first write and before the second, what state is the system in? Is the inconsistency recoverable? Is there a compensating transaction or a cleanup path? Or does the system silently drift into a state it was never designed to handle?

Non idempotent operations on retry paths. If a network call times out, the client will typically retry. If the server processed the request and then the network failed before returning the response, the retry causes the operation to execute twice. For read operations this is harmless. For write operations, especially operations that charge a customer, send an email, create a record, or consume a credit, it is a serious bug. The question for any write and retry path is: is this operation idempotent? Does the server deduplicate on a request ID? Or does it execute blindly on every receipt?

Unbounded input exhausting memory or time. A function that processes a list, reads a file, or accepts a pagination parameter needs a ceiling. If a user can request ten thousand items in a single call, or upload a file with no size limit, or pass a deeply nested JSON object that causes quadratic parsing, they can exhaust the server's resources, accidentally or deliberately. The tell is any place where the code iterates or allocates based on a value the caller controls, without checking that value against a maximum.

Race conditions on shared state. Two concurrent requests both read a value, both compute a new value based on the old one, and both write it back, the second write silently overwrites the first. Or a check then act pattern: a function checks whether a resource exists, then creates it, but between the check and the create another caller also checked and is now also about to create. In reviews, this shows up as multi step operations on shared state without locking or atomic operations, especially in high concurrency paths.

Dependency timeout taking the whole request down. A function calls an external service or database with no timeout configured, or with a timeout so generous it is effectively absent. When the dependency is slow or unavailable, the caller hangs, accumulates open connections, and eventually takes down the whole request pool. The fix is explicit, short timeouts with a graceful fallback or a clear failure.

Targeting, not paranoia.

The reason this lesson comes at rung seven rather than rung three is that applying this scrutiny uniformly across every diff would make you a review bottleneck without proportionate benefit. The adversarial lens is expensive to apply well. It should be deployed where the risk justifies it.

Most changes do not touch trust boundaries or critical failure paths. A copy tweak, a component rename, a test addition, a documentation fix, an internal refactor of a non networked utility function, these deserve a correctness review (rung three) and a design glance (rung five), not a full adversarial pass. Applying the same scrutiny to a button label change as to a payment processing route is not rigor; it is noise.

The skill is calibration. You are scanning the diff quickly and asking: does this change touch a surface where the consequences of failure are large? Trust boundaries, payment flows, authentication and authorization, user data storage, infrastructure configuration, external integrations, and job queues all earn the full adversarial pass. Everything else gets a proportionate amount of attention.

Blast radius.

Once you have identified a potential issue, the next question is: if this is actually a bug, how bad is it?

Blast radius has several dimensions:

Scope. Does this affect all users or only users who take a specific path? A bug in the default landing page affects everyone. A bug in an admin only configuration panel affects a handful of internal users.

Exploitability. Can this be triggered accidentally by normal usage, or does someone need to deliberately probe the system to hit it? An off by one in a list that only surfaces on exactly one item is likely to be stumbled into. A missing authorization check on a public endpoint is likely to be found and exploited.

Reversibility. If this happens, can you fix it after the fact? A bug that corrupts data in place is worse than a bug that causes an incorrect read. A bug that charges a customer twice is recoverable (issue a refund); a bug that silently drops a payment record may not be. A leaked credential requires rotation and an audit of what was accessed, that is a costly, time consuming remediation.

Surface type. An internal admin tool bug and a public signup flow bug are not the same severity, even if the code defect is identical. The internal tool is behind authentication, accessed by a small number of trusted users, and likely monitored. The public flow is exposed to the world.

Blast radius drives how you comment. A high blast radius issue should be a blocker, you are not approving this until it is addressed. A low blast radius issue in a non critical path might be a suggestion or a follow up ticket. Weighting your comments by blast radius is what separates rigorous review from paranoid review.

Edges the author tested past.

Authors test the case they were thinking about. They write the test that matches the happy path they designed. They may write a couple of error cases, the obvious ones, the ones the product manager mentioned in the ticket. What they almost never write is the test for the case they were not thinking about.

These are the edges to probe:

Empty and single element collections. A function that processes a list has almost certainly been tested with two or three items. Has it been tested with zero? With one? The first item and last item in a list are different from middle items in the majority of algorithms, and zero length inputs often take a completely different code path than any non zero input.

Off by one and max. A field that accepts a maximum of one hundred characters, what happens at one hundred and one? What happens at zero? What happens at exactly one hundred? Boundary conditions are statistically overrepresented in bugs.

Unicode, special characters, and encoding. A name field that accepts free text may receive an emoji, a bidirectional control character, a null byte, a string that is valid UTF 8 but causes issues in a downstream system that assumes ASCII, or a string that is valid in a database column but causes issues when rendered in a template. The author almost certainly tested with "Jane Doe."

Timezone and DST boundaries. Any code that does date arithmetic, scheduling, or timestamp comparison is vulnerable to timezone bugs, especially around DST transitions. An event scheduled for "1:30am" in a timezone that springs forward skips that time entirely; an event scheduled for "1:30am" in a timezone that falls back hits that time twice. Date comparisons that work in UTC may produce unexpected results when localized.

Concurrent access. If the function is called once in a test, it may work correctly. If it is called by fifty concurrent requests in production, the hidden state assumptions may break immediately. Unit tests almost never simulate concurrent access; this edge is almost always the reviewer's responsibility to flag.

The goal is not to list every conceivable edge. The goal is to ask yourself: what is the case the author was not thinking about when they wrote this? What assumption does this code make that the world will not always respect?

The workflow (copy this).
Scan the diff for trust boundaries. Before reading any code in detail, skim the changed files and ask: does this diff touch an API endpoint, a database query, a file operation, an auth check, a third party call, a queue consumer, or a scheduled job? Mark the files where the answer is yes. These get the full pass. Everything else gets a proportionate pass.
Trace untrusted data flow on marked files. For each trust boundary you identified, find where the data enters the system and follow it forward. Ask at each step: is this validated? Is this parameterized before use in a query or command? Is this logged? Is this returned in a response? Does it end up in a second write that might not be covered by the same validation?
Run the failure mode checklist. For each write operation or state mutation in the diff: Is this idempotent, or does retrying cause a double effect? If this function fails halfway through, what state does the system end up in? Is that state recoverable? Is there any unbounded input (list length, string length, nesting depth, pagination size) without a ceiling? Is there shared state being read then written without coordination?
Probe untested edges. For each function that processes a collection or a user supplied value: What happens with zero items? What happens at the documented maximum, and one beyond it? What happens with a Unicode string in a text field? What happens if two callers execute this simultaneously?
Assess blast radius for each issue. For each issue you are considering flagging: What is the scope (all users, some users, edge case)? Is it exploitable deliberately or only stumbled into accidentally? If it fires, is the damage reversible? Is this an internal surface or a public surface? This assessment drives severity, blocker, suggestion, or follow up ticket.
Comment with explicit severity and the specific risk. When you raise a security or failure mode concern, name the risk family ("this looks like a missing authorization check, a user who changes the resource ID in the body can access any user's data"), explain the scenario ("specifically, POST /items with another user's item ID"), and give the blast radius ("this is on a public authenticated endpoint; anyone with an account can exploit it"). Do not hint vaguely that something "might be an issue." Be specific. The author cannot fix an unspecified concern.

Produce the artifact.

The output of this review pass is a written checklist, either in your review comments or in a personal review scratch pad, documenting what you checked, what you found, and what the blast radius of the worst issue is.

You do not need to file this checklist in every review comment. Its value is the habit, forcing yourself to go through each section rather than stopping once you've admired the happy path. The explicit blast radius assessment at the bottom is the part that should always surface in your review comment when you find something, because it gives the author and the rest of the team the information they need to prioritize the fix.

Pitfalls.

Pitfall 1: Paranoid uniform scrutiny that slows everything.
The tell: you apply the full adversarial pass to every diff, including trivial changes that have no trust boundaries, no state mutations, and no external interactions. Every review takes thirty minutes. Authors stop requesting your reviews.
Fix: Train yourself to scan for trust boundary surface area in the first thirty seconds. If the diff changes a CSS class, a copy string, a test fixture, or an internal pure function with no I/O, note that and do a proportionate correctness pass. Reserve the full adversarial checklist for diffs that earn it.

Pitfall 2: Missing the authorization check because the happy path is authorized.
The tell: you look at the endpoint handler, see that it requires a valid JWT, and mark the auth check as passing. But the check only verifies authentication (is this a real user?) not authorization (is this user allowed to access this specific resource?). The bug is that any authenticated user can substitute any other user's resource ID.
Fix: When you see an auth check, explicitly ask two separate questions: "Does this verify identity?" and "Does this verify that the caller owns or has permission for the specific resource being acted upon?" The second question is the one that gets missed.

Pitfall 3: Ignoring retries and idempotence.
The tell: you see a function that writes to a database and calls an external service, and you review it for correctness (does it write the right thing?) without asking what happens when the network call times out and the caller retries.
Fix: For every write and call pattern, explicitly ask: "Is this operation idempotent? If this executes twice, what happens?" If the answer is "it would create two charges" or "it would send the email twice," that is a blocker on any path that is exposed to retries, which is almost every networked path.

Pitfall 4: Trusting that the author's tests cover the edges.
The tell: you see a test file in the diff, note that it has good coverage of the main cases, and assume the edge cases are handled. You do not look at what the tests do not test.
Fix: When reviewing tests, ask what is conspicuously absent. Is there a test for the zero item case? For the maximum and one beyond? For concurrent execution? Tests that pass are evidence the happy path works. They are not evidence that the edges work. The edges are your job.

Pitfall 5: No blast radius weighting in comments.
The tell: you flag a dozen issues in a review, some of them potentially blocking, others cosmetic, and you write them all in the same matter of fact tone with no indication of relative severity. The author must guess which ones to fix now and which ones to defer.
Fix: Every security or failure mode comment should include an explicit severity signal and a brief blast radius note. "This is a blocker, a missing authz check on a public endpoint that any authenticated user can exploit, and the data it exposes is PII" is actionable. "Might want to check if the auth is right here" is not.

Pitfall 6: Treating internal and public surfaces identically.
The tell: you flag a missing input validation on an internal admin endpoint with the same urgency as a missing input validation on the public signup flow, and you block both reviews until fixed.
Fix: Apply blast radius weighting. An internal admin tool behind VPN used by five engineers is not the same attack surface as a public API called by millions of users. Both deserve to be correct, but the internal tool's issue might be a follow up ticket while the public endpoint's issue is a blocker. Severity should track actual risk.

Terms used.
Trust boundary, the line between a domain you control and one you don't; where data crosses from outside the system to inside, or between components with different trust levels. Most vulnerabilities originate at trust boundaries.
Injection, a class of vulnerability where untrusted input is placed into a query, command, template, or file path without proper validation, escaping, or parameterization, allowing the input to be interpreted as code or instructions rather than data.
Authorization vs authentication, authentication proves who the caller is (valid user, valid token); authorization checks whether that caller is allowed to perform this specific action on this specific resource. They are separate checks; having one does not imply the other.
Secret / credential, a value that grants access: API keys, tokens, passwords, private keys. Secrets committed to version control history remain accessible indefinitely even if later deleted from the working tree.
Idempotence, a property of an operation such that executing it multiple times produces the same result as executing it once. Reads are naturally idempotent; writes that charge, create, or decrement are not idempotent unless explicitly designed to deduplicate.
Race condition, a bug that occurs when two concurrent callers interact with shared state and the result depends on the order of execution. Typical form: read compute write by two callers whose writes silently overwrite each other.
Blast radius, the scope and severity of the damage if a bug is triggered: how many users are affected, whether the bug is exploitable or only stumbled into, whether the damage is reversible, and whether the surface is public or internal.
Unbounded input, input with no enforced ceiling on size, length, depth, or count, which can exhaust memory, saturate CPU, or trigger pathological behavior in downstream systems.
Data flow, the path data takes through a system from its entry point to its ultimate destination; tracing data flow from outside the system to inside is the primary technique for finding security vulnerabilities.
Fail safe vs fail open, a fail safe system denies access or refuses to operate when it encounters an error; a fail open system allows access or continues operating. For security relevant decisions, fail safe is almost always the correct default.
DST / timezone boundary, a point in time where clocks change due to daylight saving transitions; a frequent source of date arithmetic bugs because a local time may not exist (spring forward) or may occur twice (fall back).
Edge case, an input or condition at the boundary of what the code handles, typically not represented in the author's tests: zero items, maximum value, concurrent access, unexpected encoding.
Happy path, the execution path that results in the intended outcome under normal conditions; what the author designed and tested for. Security and failure mode review exists to find the paths the happy path analysis missed.

Going deeper.

Read:
The OWASP Top Ten is the most useful structured reference for the security risk families described in this lesson. You do not need to read all the supporting material, the top level category descriptions for injection, broken access control, and sensitive data exposure map directly onto the checks in this lesson. Find the version relevant to your stack (web, API, mobile) and read the categories that match your most common trust boundary types.
For failure modes specifically, the literature on distributed systems reliability, particularly writing on retries, idempotency, and partial failure, covers the theoretical basis for why non idempotent retries and half completed writes are pervasive. The concepts generalize far beyond distributed systems.

Practice:
On your next three reviews that touch a trust boundary, explicitly write out the data flow in a comment to yourself before reading the code in detail. "Data enters here, flows to this query, is returned here." The act of writing it out forces you to trace it rather than skim it.
Pick one recent bug from your team's history, a production incident or a bug report, and ask: was this a trust boundary issue, a failure mode issue, or an edge case issue? What would the adversarial review pass have caught?
Practice naming the blast radius of hypothetical bugs on your current codebase: pick three endpoints and ask, "If there were a missing authz check here, how bad would it be?" The habit of estimating blast radius before you find bugs makes you faster at prioritizing when you do find them.

Bridge to Rung 8:
Rung 7 teaches you what to look for. Rung 8 teaches you how to keep looking for it without grinding the team's velocity to a halt. A thorough adversarial pass is only valuable if it completes in time to matter, before the author has moved on to the next feature, before the merge window has passed, before the reviewer has accumulated so much in flight review debt that every response is delayed. Async review etiquette, explicit verdicts, predictable response times, and the skill of keeping the review loop fast are what transform a good adversarial reviewer into one the team actually wants to request.


Part 12. Async Review Etiquette.

Async Review Etiquette and Keeping Work Moving.
Review is a relay race, not a monologue: the baton is a blocked change, and every dropped handoff costs the whole team time it cannot get back.

Tier: Advanced Lesson handle: A documented async loop on a real PR, a single full pass review with an explicit verdict and stated response time expectation, batched author responses with resolved threads and an explicit re request, and one stalled thread escalation with the outcome written back.

Intuition.

Picture a four by one hundred relay race. Four runners, four legs, one baton. The team wins or loses together, not runner by runner. What kills a relay team is not a slow third leg, it is a fumbled exchange. The baton hits the ground for half a second and the whole race is over. Everyone else ran perfectly and it does not matter.

Async code review is that race. Your PR is the baton. The moment you open it for review, you hand it off. Now it is in someone else's lane. The instant the reviewer finishes and posts their feedback, they hand it back. Your lane again. Then you respond and hand it back. Every exchange is a handoff, and every handoff is a potential fumble.

The fumbles are not dramatic. They look like small, unremarkable delays: a reviewer who glances at the first three files and leaves a comment but does not finish the review today, then tomorrow, then maybe Friday. An author who sees a comment come in and fires off a reply in real time rather than reading the full review first, then sends three more individual replies over the next hour, so the reviewer never sees a clean state to re review. A thread that goes four rounds of text and is still unresolved because the underlying disagreement is a design judgment that text cannot settle. A reviewer who finishes the full review and types "some thoughts here" without an explicit approve or request changes, so the author stares at the PR wondering whether they can merge.

None of these are malicious. They are the natural entropy of asynchronous work. Left unmanaged they turn a two day feature into a two week one, not because the code was hard but because the loop was slow.

This lesson is about making the loop fast. Not reckless, fast. There is a difference. A sloppy review that misses a bug makes the loop fast once and slow forever after (rework, incidents, postmortems). A well run async loop with clear norms means good code ships in hours and bad code gets caught before it lands.

The relay baton lands in clean hands, gets carried, and lands clean again. That is the whole game.

What's actually happening.

The fundamental problem: async has latency by design.

When you are both in the same room, review is nearly instant. You look over someone's shoulder, you point, you talk, the change happens. Latency is zero. Async review introduces latency at every handoff by definition, the reviewer is not sitting there watching your PR open, and you are not watching their feedback arrive. This is not a bug. Async is what makes distributed teams possible. But it means you have to manage the loop deliberately, because no one is going to do it for you.

The invisible cost of a slow loop is context switching. An author who opens a PR and then waits two days before seeing feedback has spent those two days partly in a fog. They have started something else, they have mentally filed away the details of the change, and when the review comes back they have to reconstruct the mental model they had on the day they wrote it. Every additional round trip multiplies this cost. By the fourth round trip on the same PR, both parties are spending more cognitive energy on the loop itself than on the actual question being discussed.

The visible cost is simpler: unshipped value. A finished feature sitting behind a stalled review queue is not delivering anything to anyone. Two days of blocked change is two days of value the business did not receive. On a team of ten engineers, if every PR sits for two days before first review, the team is permanently running behind by the aggregate of all that wait time.

Reviewer duties.

Respond within a predictable, agreed window. The single most important thing a reviewer can do is be predictable. Not fast, predictable. If your team has agreed that reviews get a first response within one business day, then authors can plan around that. They know when to expect feedback, they can context switch cleanly, and they can set their own pace. If response time is random, sometimes two hours, sometimes five days, authors cannot plan, and every PR opens with an anxious unknown.

The window your team agrees on should be realistic. One business day is a common standard on teams that care about throughput. Two days is survivable. "Whenever I get to it" is not a norm, it is an absence of one. The window should account for time zones: if your team spans San Francisco and Berlin, a Monday morning PR from Berlin might reasonably wait until Tuesday morning Berlin time, not because anyone is being slow, but because the overlap window is short and sleep happens.

Do a full pass, then post. A reviewer who reads the first three files, posts three comments, then comes back tomorrow for the next two files, then posts two more, then comes back Friday for the rest, that reviewer has turned one review into three serial handoffs. The author has no idea whether they can respond yet. Every partial comment batch is a false signal. The author either ignores it and waits (losing momentum) or responds in real time and starts a comment thread while the reviewer is still reading (chaos). Neither is good.

The discipline is: read the whole change, hold your notes, then post everything at once. This is not always achievable. If you find a fundamental blocker in the first ten minutes, something that makes the rest of the review irrelevant, it is reasonable to post that immediately and stop. But that is the exception, not the rhythm. In the normal case, full pass first, then post.

This matters doubly when a change is large. The reviewer who skips to the end of a four hundred line diff and starts commenting on implementation details before seeing the architectural shape of the whole thing is working against themselves. The shape of the whole determines which details are noise and which are signal.

State the verdict unambiguously. Most review tools offer three states: approve, request changes, and comment. These are not stylistic choices. They are protocol. An author needs to know, at a glance, what they are supposed to do next.

Approve means: I have reviewed this and it is ready to merge pending whatever nits I mentioned. Request changes means: I have reviewed this and there is something you must address before I will approve. Comment means: I am leaving notes but I am not formally blocking and I am not formally approving.

The ambiguous review, the one that posts six substantive comments and then submits without choosing a state, or clicks "comment" when they mean "block", is a silent disaster. The author reads the comments, addresses them, and clicks merge, assuming no explicit block means approval. The reviewer intended to block. Now there is a conversation about what just happened instead of a working feature in production.

If you are not sure whether you are approving or blocking, that uncertainty is itself information. Say it out loud: "I am leaving this as a comment rather than approving because I want to see how you resolve the caching question before I formally sign off." That is honest and actionable. "Some thoughts" is neither.

Unblock before extending. There is a prioritization principle that experienced engineers learn the hard way: a teammate's finished work waiting for your review is worth more than your half finished work. When you have a PR queued for review and you also have a new feature to start, the review is the higher value task. The change in the queue is done. It is ready. It is waiting. Starting new work instead of clearing the queue is choosing to leave shippable value on the table in order to add to the pile of unshipped work. On a deadline, this is a bad trade. On any day, it is a bad habit.

The practice is: at the start of your day, check your review queue before opening a new branch. If there are reviews waiting, do them first. This takes discipline because new work feels productive and reviewing feels like overhead. It is not overhead. It is the last step of your teammate's work. Treat it accordingly.

Author duties.

Batch your responses. When a review comes in, the natural impulse is to respond comment by comment in real time, the way you would in a chat conversation. Resist this. The reviewer is not watching your PR. They posted the review and moved on. Each individual response you fire off does not notify them in a meaningful way, or if it does, it notifies them ten times for ten separate comments, pulling them back ten times when they could have been pulled back once for a complete response.

Read the whole review first. Sit with it. Some comments will cancel each other out when you read them together. Some will reveal a pattern, the reviewer is concerned about your error handling everywhere, not just in one place, that you would miss if you read them one at a time. Batch your responses once you have that full picture, push the changes, then re request review. One clean handoff back, not a stream of pings.

Resolve threads when addressed. Review tools have a mechanism for marking a thread as resolved. Use it. When you have addressed a comment, fixed the code, answered the question, or explained why you are not making the change and why, mark that thread resolved. What the reviewer should see when they return is: open threads with things still needing discussion, and resolved threads showing what was handled. They should not have to read twenty five threads to figure out which five are still live.

An unresolved thread on a change you already made is noise that costs the reviewer time and creates confusion about whether you actually addressed the comment. An unresolved thread on a change you are declining to make, with your reasoning written in the thread, is a record. Both outcomes need the thread to stay open or be resolved appropriately. Resolved means handled. Not resolved means still under discussion.

Re request review explicitly. This is the most commonly omitted step in async review, and it is the single biggest cause of "we were waiting on each other without knowing it." You push your changes after a review round. You assume the reviewer will see the new commits and come back. The reviewer sees a notification about new commits, interprets it as "the author is still working," and does not come back. The PR sits.

Most review tools have an explicit re request button. Use it. Every time. After you have addressed a round of feedback and pushed, hit re request. This signals unambiguously: I am done, the baton is in your hands, your turn. Without it, there is no handoff. The baton is on the ground between you.

Point at the delta, not the whole change. When responding to a reviewer after making changes, do not make them re read the entire diff to find what moved. Write a brief note in your response or in the PR description update: "I restructured the retry logic in the service layer (commits abc and def) and added the missing null check in the handler (commit ghi). The tests are the same shape but now cover the empty collection case." That is thirty seconds of writing that saves the reviewer five minutes of archaeology. They are already doing you a favor by reviewing. Make the re review as easy as possible.

The clean handoff loop, each arrow is a baton pass, and the note marks where text gives way to a call.

The meta skill: recognizing when async has failed.

Async is a tool, not a law. For most code changes, straightforward features, bug fixes, iterative improvements, async works fine. The back and forth is manageable and the resolution is obvious. But some conversations cannot be resolved by text alone, and the discipline of knowing when you have hit that ceiling is what separates engineers who move fast from engineers who thrash.

The signal is round trip count. If a single thread has gone three back and forth exchanges and the two parties are still not aligned, not converging, not making progress, genuinely talking past each other, that thread has hit the ceiling of what text can do. It is not that either party is wrong or being difficult. It is that the question requires interactive reasoning, the kind where you can ask a clarifying question and get an answer in two seconds rather than two hours, and build on that answer in real time.

The correct response to this signal is to switch to a call. Not a long meeting. A fifteen minute video call where both parties pull up the code and talk through it. Most of these calls end with one party saying "oh, I see what you mean" about five minutes in. The misunderstanding that took four rounds of text to entrench takes thirty seconds to dissolve when you can actually talk.

The crucial next step, and the one that most people skip, is to write the outcome back into the PR. After the call, whoever owns the change posts a comment: "We talked through the caching approach. The decision: keep the current approach because the data volume does not justify the complexity of a separate cache layer. Will follow up with a ticket if that changes as scale increases." That comment does three things. It resolves the thread so the reviewer knows it is handled. It records the reasoning so the next person who reads this code in six months does not wonder why this approach was chosen. And it closes the loop on the async thread with a definitive answer rather than a trailing off silence.

If you do not write it back, the decision exists only in the memories of the two people on the call. Those memories will diverge over time and may conflict when the question comes up again. Write it back every time, without exception.

The dependency on small, self reviewed PRs.

Everything in this lesson assumes a reasonably sized, reasonably self contained change. A PR that is eight hundred lines across forty files, with no description explaining the approach, and touching four different concerns, breaks every etiquette rule by its existence. The reviewer cannot do a full pass in under an hour. The author cannot batch responses because they do not even know what the reviewer is confused about. Escalating to a call takes an hour because there is too much ground to cover.

Rung 2 of this ladder, writing a PR someone can actually review, is the precondition for everything at rung 8. Async etiquette is a force multiplier on good PRs. On bad PRs, it is damage control at best. If your PRs are routinely triggering every pitfall in this lesson, the intervention is upstream: make the changes smaller, write better descriptions, do your self review pass before requesting anyone else's time. The etiquette rules exist to keep the loop fast on a reasonable change. They cannot rescue an unreasonable one.

The workflow (copy this).

Reviewer workflow.

Step 1, Acknowledge receipt within your team's window.
If you cannot do the full review today, send a brief note: "I will have a full review by tomorrow morning." This single message prevents the author from wondering whether you saw it and prevents the PR from silently aging.

Step 2, Read the description first, completely.
Before looking at a single line of code, understand what the change is trying to do and why. The description is your orientation. If the description is absent or insufficient, that is the first comment you should leave, and it is a blocker, because you cannot review a change you do not understand.

Step 3, Read the full diff in one sitting.
Resist posting as you go. Take notes in a scratch file if you need to, but read to the end before posting anything. You are looking for the shape of the whole: what changed, how the pieces relate, where the risk concentrates.

Step 4, Review against correctness, then design, then style, in that order.
Correctness first: does it do what the description claims? Does it handle the edges that matter? Design second: is the structure sensible given the codebase it lives in? Style/nits last and labeled as nits.

Step 5, Post your full review with an explicit verdict.
Approve if it is ready. Request changes if something must be addressed before merge. Comment if you are leaving notes without formally blocking. Never leave the verdict field blank. State your response time expectation if this is round one: "I will re review within one business day of your response."

Step 6, Clear the queue before starting new work.
Before you open a new branch, check your review queue. If there are re reviews waiting, the author has responded and re requested, do them first.

Author workflow.

Step 1, Read the complete review before responding to anything.
Sit with the whole picture. Resist the urge to fire off replies immediately.

Step 2, Sort comments into three buckets.
Bucket A: will fix. Bucket B: will not fix, will explain why. Bucket C: need clarification before deciding.

Step 3, Address Bucket A in code, then Bucket B in thread replies, then ask Bucket C questions.
Push all your changes in one commit or a small set of clearly labeled commits. Do not push incrementally while responding, post everything together.

Step 4, Write a summary response.
In the PR (either a top level comment or the PR description update), write a brief summary: what you changed and where, what you declined and why, and what you are still asking about.

Step 5, Resolve threads you have addressed.
Mark resolved every thread where you made the change or posted your decline with reason. Leave open threads where discussion is ongoing.

Step 6, Re request review explicitly.
Hit the button. Do not assume the reviewer is watching. The handoff is not complete until you re request.

Step 7, If a thread has gone three rounds without resolution, escalate to a call.
Send a one line message: "I think this needs a quick call, do you have fifteen minutes?" After the call, write the outcome back into the thread.

Produce the artifact.

Pitfalls.

Pitfall 1: The dribbled review
The tell: a reviewer posts two comments Monday, three more Tuesday, one more Wednesday. The author does not know whether the review is complete. They either respond to each batch in real time (creating chaos) or wait indefinitely (losing time). The final "LGTM" arrives Friday, one week after the PR opened.
Fix: full pass first, post everything at once. If you genuinely cannot finish in one sitting, acknowledge receipt and give the author a time when the full review will arrive. Do not post partial batches.

Pitfall 2: The verdict free review
The tell: the reviewer posts six substantive comments and submits as "comment", or submits with no state at all, and the author merges thinking approval was implicit. Later the reviewer says "I was not done."
Fix: choose a state every time. If you are commenting without blocking, say so explicitly. If you are blocking, request changes. The author should never have to guess whether they have permission to merge.

Pitfall 3: The silent re request assumption
The tell: the author pushes changes after a review round, does not re request, and assumes the reviewer will notice. The reviewer does not notice. The PR sits for three days. Both parties are waiting on the other.
Fix: always re request explicitly after responding to a review round. The re request is the handoff. Without it, the baton is on the ground.

Pitfall 4: Making the reviewer re read everything
The tell: the author pushes ten new commits spread across three days of incremental tweaks, with no summary of what changed or why, and re requests review. The reviewer now has to diff the new state against the old state in their head.
Fix: write a summary response with every re request. Point at the delta. Tell the reviewer specifically what moved and where. Thirty seconds of writing saves them five minutes of archaeology and signals that you respect their time.

Pitfall 5: Thrashing text on a call shaped problem
The tell: a thread on a design decision has six replies from each party. Both parties are restating their original positions in increasingly elaborate ways. The conversation is going in circles. The PR has aged two weeks and this one thread is the last unresolved thing.
Fix: recognize the three round trip signal. Send a meeting invite. Talk through it in fifteen minutes. Write the outcome back. The text thread had useful information in it, it surfaced that the two parties had a real disagreement, but it was never going to resolve a judgment call. Calls are not a failure mode. They are a tool.

Pitfall 6: Hoarding the review queue
The tell: an engineer has two PRs from teammates sitting in their queue. They also have a new feature they want to start. They start the feature. The PRs sit. Two teammates are blocked. The team's unshipped work pile grows by three (the two waiting plus the new one).
Fix: review queue before new work, every day. Your teammates' finished changes are closer to shipping than anything you are about to start. Clearing the queue is not generosity, it is the highest leverage thing you can do for team throughput.

Pitfall 7: The call that never gets written back
The tell: author and reviewer have a call, reach a decision, feel good about it, and move on. The PR merges. Six months later, a new engineer reads the code and wonders why this approach was chosen. No comment. No record. No trail. They re litigate the decision.
Fix: after every call that resolves a review thread, post the outcome writeback template before you do anything else. The decision is not made until it is written down.

Terms used.
Asynchronous review: a review loop where the reviewer and author are not working simultaneously; feedback is left and picked up at different times, introducing latency at each handoff.
Approve: a formal review verdict stating the change is ready to merge; a commitment from the reviewer that they have read the whole diff and consider it sound.
Request changes: a formal review verdict that blocks merge until the author addresses the reviewer's concerns; equivalent to saying "I cannot sign off yet."
Comment only review: a review submission that leaves notes without issuing a formal approve or request changes verdict; appropriate when the reviewer is providing input but not holding gate authority; ambiguous and potentially harmful if used instead of a clear verdict.
Resolve thread: the act of marking a comment thread as handled; signals to the reviewer that the author addressed this point and it no longer needs attention.
Re request: the explicit act of asking a reviewer to return to a PR after the author has responded to a review round; the handoff signal that tells the reviewer the baton is back in their lane.
Round trip: one complete exchange cycle in a review loop, reviewer posts, author responds, reviewer comes back; each round trip adds latency proportional to response time.
Delta: the specific changes made in response to a review round, as distinct from the full diff; pointing the reviewer at the delta means saying "here is what moved since your last look."
Blocked / unblock: a change is blocked when it cannot progress without action from someone else; unblocking means taking that action, completing a review, merging a dependency, resolving a thread, before moving on to other work.
Time zone: the geographic offset between a reviewer and an author that introduces natural latency into async loops; relevant when agreeing on response time windows.
Escalation: the deliberate decision to upgrade a stalled text conversation to a richer medium (voice or video call) when text has demonstrated it cannot resolve the disagreement.
Verdict: the formal outcome of a review submission, approve, request changes, or comment; the signal the author uses to determine what to do next.

Going deeper.

Agree a response time norm with your team.
The single highest leverage change most teams can make is writing down their response time expectation. Not as a rule, but as an agreement: "We try to give first review within one business day. We flag when we cannot." Document it in your contributing guide, your team's working norms doc, or your PR template. Once it is written, it is a shared commitment rather than an individual courtesy. When it slips, you can name it without blaming anyone.

Practice the explicit re request.
If you have been skipping re requests, start doing them on every PR this week. Notice how much faster the loop closes when the handoff is unambiguous. This is one of the easiest etiquette changes to make and one of the fastest to show results.

Practice the outcome writeback after calls.
After your next call to resolve, post the outcome before you do anything else. Make it a reflex. The comment takes two minutes to write. The context it preserves is worth hours over the lifetime of the codebase.

Read: Camille Fournier's writing on engineering management and throughput addresses how slow review queues compound into delivery problems at the team level. Gergely Orosz's writing on engineering effectiveness includes extensive treatment of how cycle time, the time from a change being ready to it being in production, is often dominated by review latency, not implementation time.

Practice: On your next PR, run the full reviewer workflow and the full author workflow from this lesson, checking off each step. Note where the friction is. The friction points are the etiquette norms your team is missing.

Bridge to Rung 9, Shaping Reviewable Work Before the First Line.
Everything in this lesson is about managing the async loop on a change that already exists. Rung 9 moves the leverage point upstream: how do you decompose features before you write a line of code so that each individual PR is small, focused, and independently reviewable? A stacked set of four small PRs is not four times slower than one large one, it is often four times faster, because each leg of the relay is short and the handoffs are clean. The fastest async loop is the one where there is almost nothing to disagree about because the change is so focused that every question has an obvious answer. That is not an accident. That is a skill.


Part 13. Shaping Reviewable Work.

Shaping Reviewable Work Before the First Line.
Reviewability is decided before any code exists: the most reviewable PR isn't the one you cleaned up afterward, it's the one planned to be small from the start.

Tier: Expert Lesson handle: A pre code review plan for a multi day feature: the decomposition into independently shippable PRs (each one's single job), the mechanical changes split out, and whether/what early design PR or RFC locks the approach.

Intuition.

Imagine a butcher receiving a full side of beef. They don't cook the whole thing at once and then try to figure out how to serve it. They break it down first, separating roasts from ribs from brisket from short loin, because the cuts were determined before the heat was applied. Once you cook a side of beef whole, your options collapse. You're committed to the shape of it.

The same thing happens to software features. Most engineers treat decomposition as something that happens after the code is written, you do your work, ship a branch, and then maybe split it up if someone complains it's too big. But that reverses the order. By the time your two week branch lands in a pull request, you've already cooked the whole side of beef. The cuts are still theoretically possible, but every one of them is now painful. You're untangling shared state, splitting commits that interleaved mechanical and behavioral changes, and asking a reviewer to mentally simulate what a smaller PR would have looked like. It rarely goes well. The reviewer rubber stamps it, you both pretend that was review, and the defects that a focused four hour review would have caught sail into production.

The butcher's approach, carving before cooking, is what expert level authorship looks like. It's not about being precious or process obsessed. It's about recognizing that the structure of your work determines the quality of the feedback you'll receive on it. A reviewer who can hold the entire change in their head will catch things that a reviewer swimming through a thousand line diff will miss every single time. The cognitive load of review is non negotiable. You either distribute it across several well scoped PRs, or you concentrate it in one massive one and watch the quality of review crater.

This lesson is about the decisions you make before you write a single line of code. It's about treating your plan as a communication artifact, a thing designed to make reviewing cheap, and therefore to make thorough review the path of least resistance rather than an act of heroism.

What's actually happening.

The cognitive economics of review.

Code review is an act of mental simulation. A reviewer reads your diff and builds a model of the system before and after your change, what it does, what it no longer does, what could break, what edge cases weren't handled. The cost of that simulation scales roughly with the surface area of the change. A PR that touches three files in a coherent way is cheap to simulate. A PR that touches forty files across six subsystems is extremely expensive, and the mental model the reviewer builds is correspondingly shallower and less reliable.

This isn't a character flaw in reviewers, it's a fundamental constraint of working memory. Even excellent engineers reviewing in good faith will miss things in large, sprawling diffs. The defect detection rate per line of code reviewed drops noticeably as diff size increases. This is well established enough that most engineering cultures have developed informal norms around it ("keep PRs under 400 lines"), but the underlying insight goes deeper than a line count. The real question is not how many lines changed, but whether a human being can build an accurate model of the change in a reasonable amount of time.

Expert authors understand this and treat "cheap to review" as a design goal, not a courtesy.

Decomposing a feature into independently shippable slices.

The first and most important planning move is decomposing a large feature into a sequence of independently shippable changes. The key word is "independently", each slice should be mergeable on its own without breaking production, without requiring the next slice to follow immediately, and without making the codebase worse in the interval before the sequence is complete.

This is harder than it sounds, because features have natural interdependencies. You can't ship the new API endpoint before you've added the database column. You can't add the database column before the migration runs. In practice, however, there is almost always a valid ordering that produces a sequence of individually coherent states.

The technique is to think about your end state first, what does the system look like when this feature is fully complete?, and then work backward to find the minimal set of structural changes that each step introduces. Some patterns come up repeatedly:

Schema before behavior. Database migrations, new model fields, new interface definitions, and new configuration keys can almost always ship as their own PR with no behavioral change attached. The system before this PR does not use the new column; the system after this PR has the column but still doesn't use it. That is a valid, shippable state. The next PR adds the code that actually reads and writes the column.

Add before remove. When you're replacing one implementation with another, replacing a REST call with a queue based pattern, say, or refactoring a module boundary, you can often add the new thing before removing the old thing. Both exist briefly. Then you switch traffic. Then you remove the old thing. Three PRs instead of one, each of which a reviewer can fully understand.

Scaffolding before behavior. When a new subsystem requires a lot of infrastructure (new directories, new base classes, new routing, new middleware registration), you can often ship that infrastructure in a PR that has no behavior at all, it compiles, tests pass, nothing is different from the user's perspective. The next PR adds the first unit of behavior against that scaffolding, which is now small and focused because the reviewer already approved the structure.

Feature flagging as a slice boundary. When a change is behavioral but you don't want to expose it to users yet, a feature flag lets you merge and ship an otherwise finished PR without activating it. The flag itself is often one slice; the code behind the flag is another; flipping the flag is a third.

Each slice should have one job, stated in a single sentence. If you can't describe what a PR does in one sentence, it probably has more than one job.

Why reviewers review better in isolation.

There is a second order benefit to stacked PRs that goes beyond cognitive load. When a reviewer sees each slice on its own, they can approve it as a coherent, complete change. That approval means something, it's a shared commitment that this piece of the system is correct and intentional. When the slices are merged together, the reviewer can't make that commitment clearly. They might approve the schema change but have doubts about the behavioral change, but both are in the same diff, and voicing a concern about one feels like blocking the whole thing.

Separately, each merged slice becomes a checkpoint. If something breaks in production, you know which PR introduced it, because each PR was a coherent atomic change. With a monster diff, bisecting the breakage is much harder.

Separating mechanical from behavioral changes.

One of the most reliably useful decompositions, and one of the most frequently skipped, is separating purely mechanical changes from behavioral changes.

A mechanical change is one where the semantics of the code are unchanged. Renaming a function across forty call sites, moving a module to a new package, reformatting a file, running a codemod, upgrading a dependency with no API changes. The distinguishing characteristic is that a reviewer doesn't need to simulate the logic, they need only verify that the transformation was applied consistently and correctly.

A behavioral change is one where the logic changes. A new conditional, a new return value, a corrected off by one, a switched dependency.

When you mix these in the same PR, you create a hidden trust problem. The reviewer knows that a rename touching 200 files will produce a diff that is mostly noise, symbol references updating everywhere. But if the behavioral change is also in that diff, the reviewer has to either (a) read every single mechanical line to be sure no behavioral change hid in it, or (b) skim the mechanical lines and risk missing the behavioral change. In practice, option (b) wins, and review quality on the behavioral part suffers exactly because the mechanical context made it easy to skim.

The fix is simple and high leverage: any mechanical change that touches more than a handful of files gets its own PR. The description says "This PR only renames X to Y everywhere, no behavioral changes." The reviewer can confirm that at a glance, the diff is uniform, the pattern is obvious, and merge. Then the behavioral change PR arrives, and it is small and clean and unambiguous.

This also builds something important: trust in the mechanical PR as a category. If a reviewer knows from experience that you always split mechanical from behavioral, they can process mechanical PRs much faster, reserving their full attention for the behavioral ones.

Sequencing the conversation before the work.

The slicing and splitting strategies above are about how you structure finished work. But there is an even earlier intervention: making sure the reviewer has agreed on the approach before you build anything.

The worst outcome in code review is a well crafted, thoroughly tested PR that a reviewer believes is solving the wrong problem or using the wrong approach. Everything is correct within the frame of the approach, but the frame is wrong. The author invested days or weeks. The reviewer now has to deliver the review equivalent of "I think we need to go back to the drawing board." This is demoralizing, expensive, and avoidable.

The antidote is to move the architectural conversation earlier in time. There are two tools for this:

The design PR. Before you write implementation code, write a small PR that shows the approach: the proposed interface, a sketch of the data model, the sequence of calls, the module boundary you intend to draw. This doesn't need to be compilable. It might be a markdown doc checked into the repo, or a thin skeleton of types and function signatures with no implementation. The goal is to make the approach reviewable in a form that costs the reviewer thirty minutes to read and comment on, rather than four hours. If the reviewer disagrees with the approach, you learn that before you're committed to it. If they agree, you can build with confidence.

The RFC. For larger architectural decisions, ones that affect multiple teams, establish patterns that will be copied, or close off future options, a request for comments is appropriate. An RFC is a structured document describing the problem, the constraints, the proposed solution, and the alternatives considered. It circulates asynchronously and collects feedback before any code is written. The value of an RFC is not the document itself but the forcing function: it requires you to articulate the tradeoffs explicitly, and it surfaces disagreements while they're still cheap to resolve.

Both design PRs and RFCs are most valuable for decisions that are expensive to reverse, what some call one way doors. If you're adding a new REST endpoint that could be versioned or removed, that's a relatively reversible decision and might not need a design PR. If you're choosing a new data storage strategy that will require migrating production data to undo, that's a one way door and deserves upfront agreement.

The discipline is recognizing which decisions require upfront buy in and which don't. Spending two hours on an RFC for a low stakes, easily reversible change is waste. Skipping an RFC for a decision that will shape five other teams' work for two years is a much more expensive mistake.

Commit history as a communication medium.

Within each PR, commit history is a narrative device that most engineers treat as a junk drawer.

A commit message like "wip" or "fix" or "address comments" tells a reviewer nothing about the story of how the change came together. A commit message like "Add rate limiter middleware and wire to auth routes" or "Extract session store interface; no behavior change" tells the reviewer exactly what happened at each step, makes git bisect much more reliable, and makes it much easier for a future engineer to understand why the code looks the way it does.

Expert authors write commits the way they'd write a sequence of teaching steps. Each commit should be buildable and testable on its own. The commit message should name what changed and, when it isn't obvious, why. Together, the commit sequence within a PR is a condensed journal of the decision making: here's where I laid the foundation, here's where I added the behavior, here's where I handled the edge case I found while testing.

This practice compounds. When you treat your PRs as a stacked sequence and your commits as a narrative, every piece of your work arrives with context already embedded. A reviewer in six months, a colleague debugging a regression, or an on call engineer at 2am following a stack trace will all benefit from having found that context rather than having to reconstruct it.

The unifying goal: make reviewing your work the path of least resistance.

Every technique in this lesson points at one thing. A small, clear, well framed change is easy to review carefully. A large, sprawling, poorly framed change is hard to review carefully and easy to rubber stamp. Rubber stamping is not a reviewer failure, it is the rational response to an unreasonable ask. If you want thorough review, you must make thorough review cheaper than a careless skim. The way you do that is by doing the decomposition work yourself, upfront, before any code exists, so the reviewer never has to.

This is what makes Rung 9 expert level: it isn't a technique for reviewing better, it's a technique for making all review better by managing the shape of the work. The skills in Rungs 1 through 8 make you a good participant in review. Rung 9 makes review itself more tractable for everyone who touches your work.

The workflow (copy this).

Use this sequence at the start of any feature that will take more than a day or two.

Step 1: Sketch the end state.
Write down, in plain language, not code, what the system looks like when this feature is fully complete. Name the key changes: new data, new behavior, new interfaces, new dependencies. Don't worry about order yet. This is the target.

Step 2: Identify independently shippable slices.
Ask: "What is the smallest piece of this end state that can merge to the main branch without breaking production and without making the codebase worse?" That's your first slice. Then ask the same question about what remains. Repeat until you've covered the full end state. Name each slice in one sentence describing its single job.

Step 3: Identify mechanical changes.
Scan the slices for any changes that are purely structural, renames, moves, reformats, codemods, dependency bumps with no API changes. Pull each of these out into its own slice. Label it explicitly as mechanical.

Step 4: Decide whether you need a design PR or RFC.
Ask: "Is there a decision here that, if a reviewer disagreed with it after I've built everything, would require me to throw away significant work?" If yes, plan a design PR or RFC before any implementation slices. If the approach is already agreed on, established pattern, or easily reversible, skip this step.

Step 5: Order the stack.
Arrange the slices in merge order. Schema before behavior. Add before remove. Infrastructure before logic. Mechanical before behavioral. Design PR / RFC before everything else if you identified one. Number them. You now have a review plan.

Step 6: Sanity check each slice.
For each slice, ask: "Can I merge this to main on Friday afternoon and not be paged Saturday morning?" If yes, the slice is independently shippable. If not, figure out what dependency makes it unsafe and either fix the slice or merge it with its dependency.

Step 7: Build in slice order.
Work through your stack. When a slice is ready, open a PR and reference the plan so the reviewer understands where this piece sits in the sequence. Merge before starting the next slice where possible, it keeps your branches from diverging and confirms each step before you build on it.

Produce the artifact.

Below is the review plan template. Fill this out before writing any code for a multi day feature. It becomes the document you share with your team lead or reviewer before the work starts.

This document is the artifact for Rung 9. It should take fifteen to thirty minutes to produce. If it takes much longer, that is itself a signal that the feature needs more design thinking before implementation begins. If it takes almost no time and you produce only one or two slices, check whether you've actually decomposed anything or just given your monster PR a different name.

Pitfalls.

Pitfall 1: The two week branch dumped as one PR.
The tell: you've been working for ten days, there are fourteen commits, the diff touches thirty files, and you're now trying to figure out how to get it reviewed. The plan to "clean it up" before opening the PR usually produces a squash commit that makes history useless, or a surface level editorial cleanup that doesn't change the underlying size.
Fix: treat this lesson as a forcing function to happen before work starts. If you're already in the two week branch, you can still split it, create a base branch off main, cherry pick or rewrite slices onto it, and open stacked PRs, but it's substantially more work than if you'd planned ahead.

Pitfall 2: Mixing a rename into a behavioral change.
The tell: your PR description says "Refactor UserRecord becomes UserProfile and add the display name field." The rename touches 80 files; the behavioral change touches 5. A reviewer trying to verify the behavioral change has to mentally filter out the rename noise on every file.
Fix: always ask "Does this PR contain any change that is purely structural?" If yes, that change leaves the PR and gets its own.

Pitfall 3: Building days of work before checking the direction.
The tell: you open a large PR for a new approach, a new caching layer, a new module boundary, a new external integration, and the reviewer's first comment is "I'm not sure this is the right direction." Now the work is done and the disagreement is expensive.
Fix: before building anything that represents a meaningful architectural commitment, send a design PR or RFC. The test is the one way door question: "If the reviewer disagrees after I've built this, do I need to throw significant work away?" If yes, get agreement first.

Pitfall 4: Slices that aren't independently shippable.
The tell: you plan a stacked sequence but slice S2 actually depends on S3 being merged too, because they share a transitional state that breaks production if one is present without the other. You've drawn slice lines on paper without checking whether each slice is a valid system state.
Fix: for each slice, answer the Friday afternoon question: "If I merge only this slice and nothing more, is production stable?" If not, either merge this slice with its dependency, or find a way to make it independently safe (feature flags are often the answer here).

Pitfall 5: Over splitting into incoherent fragments.
The tell: you've decomposed a three day feature into eight PRs, but several of them have descriptions like "Part 3 of 8, adds helper method" and they don't make sense without seeing the other seven. Reviewers keep asking "why does this exist?"
Fix: each slice needs a coherent, standalone narrative. "Adds the rate limiter middleware but does not wire it to any routes yet" is coherent, a reviewer understands the full scope of this PR even without seeing the rest of the sequence. "Adds three utility functions" is not coherent unless those utility functions are themselves the point. The test: can someone review your PR without needing to read the next PR in the sequence?

Pitfall 6: Treating commit history as a junk drawer.
The tell: your commits are "wip", "fix", "fix2", "final", "actually final", "address review". The history of how the change came together is invisible.
Fix: before opening a PR, spend ten minutes rewriting your commits into a clean narrative sequence. Each commit: buildable, testable, named with intent. This is not about vanity, it's about leaving a trail for the next person who needs to understand what happened here and why.

Terms used.
Stacked / chained PRs, A sequence of pull requests where each builds on the previous one's merge, intended to be reviewed and merged in order, each independently shippable to the main branch.
Decomposition, The process of breaking a large feature or change into a sequence of smaller, individually reviewable and individually shippable units before writing code.
Independently shippable, A change that can be merged to the main branch and deployed without relying on a subsequent change to make the system coherent or production stable.
Mechanical vs behavioral change, A mechanical change alters the structure of the code without changing what it does (renames, moves, reformats, codemods). A behavioral change alters what the code does. Mixing the two in a single PR degrades review quality on the behavioral part.
RFC (Request for Comments), A structured written document that proposes a significant architectural or design decision, circulates for review before any code is written, and produces an explicit record of what was decided and why.
Design PR, A pull request containing a sketch, interface stub, or architectural document rather than finished implementation, used to get reviewer agreement on an approach before investing in building it.
One way vs two way door, A decision that is expensive or impossible to reverse once made (one way door) vs. one that can easily be undone (two way door). One way door decisions warrant upfront agreement via design PR or RFC; two way door decisions can be made and course corrected later.
Commit history as communication, The practice of writing each commit in a sequence as a coherent, buildable, intentionally named unit so that the history of the PR reads as a narrative and is useful for future debugging, bisecting, and understanding.
Path of least resistance, The option that takes the least effort in the moment. Expert authorship ensures that "review thoroughly" is the path of least resistance for your reviewer, cheaper than skimming, because the change is scoped, clear, and well framed.
Rubber stamp, Approving a PR without meaningful review, typically because the diff is too large or complex for the reviewer to engage with carefully. The rational but quality degrading response to an oversized PR.
Scope, The set of changes included in a single PR or commit. Managing scope is the central activity of review planning.
Pull request, A proposal to merge a set of commits from one branch into another, typically including a description, a diff, and a review process.
Draft PR, A pull request explicitly marked as not ready for merge, used to share work in progress or get early directional feedback without implying the code is complete.
Delta, The total set of changes in a diff; the difference between the before and after state of the code.
Signpost, Text in a PR description orienting reviewers to the structure of the change, where to start reading, what to focus on, what can be skimmed.

Going deeper.

Read:
Any team's engineering blog post describing how they manage large scale refactors through stacked PRs will give you concrete examples of this approach at scale. Look for posts on how teams handle database migrations, API versioning changes, or framework migrations.
Kent Beck's writing on "small safe steps" as a discipline, not just for TDD but for all incremental delivery, is foundational to the philosophy behind slice based decomposition.

Practice:
Take the next feature you're about to start. Before opening your editor, write the review plan from the artifact template. Time how long it takes. Notice where the decomposition is obvious and where it's genuinely hard.
Go back to a PR you opened in the last month that was larger than you'd have liked. Map it onto the slice framework retrospectively. How many independent slices were actually present? Could any mechanical changes have been split out? Where would a design PR have been valuable?
Send one design PR or RFC on an upcoming architectural decision, even if your instinct is to just build it. Compare the quality of reviewer engagement on the design PR to what you'd get on a finished implementation PR.

Bridge to Rung 10:
Everything in this lesson is about what an individual expert author does before the work begins. Rung 10 is about scaling these practices across a team. When you're the senior engineer or tech lead, the question shifts from "how do I decompose my own work?" to "how do I build a culture where everyone decomposes their work?" That means written norms that make expectations explicit, automation that enforces mechanical from behavioral separation at the tooling level, modeling graceful receiving of feedback so the team sees that pushback on direction is safe and welcome, and defending the time cost of review so that the pressure to just ship the monster PR doesn't win. The habits you've built at Rung 9 become the norms you propagate at Rung 10.


Part 14. Building Review Culture.

Lesson 10, Building a Review Culture That Scales.
The master stops being a great individual reviewer and becomes an architect of a system where doing review well is the default, not the heroic exception.

Tier: Master Lesson handle: A one page team review standard: written norms, the automation that removes friction, how you will model graceful receiving as a senior, and a defense of review time's cost against a deadline objection.

Intuition.

Imagine a busy city intersection without traffic lights. Traffic still moves, when a skilled driver is in the middle, directing with confident hand signals, cars route around each other, pedestrians find gaps, nothing crashes. The intersection works. But it only works because that one person is standing there, paying constant attention. When they go home, the intersection reverts to chaos. When a new driver arrives who has never seen the hand signals before, they have no idea what the gestures mean. When two experienced drivers disagree about who has right of way, there is no rule to consult, just the social weight of whoever is louder.

Now imagine replacing that person with a properly timed traffic light, lane markings painted on the road, a crosswalk button, and a sign listing the turning rules. Traffic still flows, but now it flows when no expert is present. The new driver reads the sign. The disagreement is resolved by looking at the light. Nobody has to be heroic for the intersection to work.

This is exactly the transition a master level engineer makes with code review. Rungs one through nine taught you to be an excellent individual participant: a clear author, a sharp reviewer, a graceful recipient, a system designer who decomposes work so it is reviewable before the first line is written. All of that is necessary. None of it scales.

The team of two where you and one colleague share standards works fine. The team of eight with two senior engineers also works, as long as both seniors are in every review thread. But when the team grows to fifteen, when one senior is on leave, when a wave of new hires arrives who have never heard the unspoken conventions, the whole thing falls apart. Review quietly stops being meaningful. PRs sit for days. Blockers get buried in noise. Juniors get mauled by inconsistent feedback from three different seniors who each hold different standards. Approved code breaks production. Everyone is confused about why this keeps happening.

The master's job at this rung is to design the traffic lights: the written norms that turn judgment calls into learnable standards, the automation that removes entire categories of friction from human attention, the personal modeling that calibrates the culture from the top, the mentoring that grows reviewers instead of just doing the reviewing, and the business case that defends review's cost against the deadline pressure that will inevitably come.

You are not trying to be a better reviewer. You are trying to make the system one in which everyone reviews better by default, and in which you could be hit by a bus tomorrow and review quality would not meaningfully drop.

What's actually happening.

The knowledge problem: culture lives in senior heads and dies with turnover.

Every team develops review culture organically. Standards accumulate in the minds of the people who were there at the beginning. What counts as a blocker versus a suggestion? How long is a reviewer expected to turn around a PR? Does a two hundred line change warrant one reviewer or two? Which files are sensitive enough to require a senior sign off? Should UI changes get a designer pass?

None of these questions are obviously answered by the code itself. They are judgment calls that senior engineers make the same way every time, not because they have thought them through recently, but because they have always made them that way. This feels like culture. It is actually institutional memory masquerading as culture.

When a new hire arrives, they learn by watching. They submit a PR, get feedback, and infer the norms from how they were treated. If they are lucky, those inferences are correct. If they are unlucky, different reviewers send different signals and the new hire spends months in a fog, never quite sure whether a given comment is a blocking concern or a personal preference.

When a senior leaves, the standards they were personally enforcing leave with them. A replacement arrives with different standards, and now the same change that would have been approved last quarter gets blocked by three new concerns nobody raised before. The team cannot tell whether the standards genuinely changed or whether this is just one person's style. There is no document to consult.

Written review norms are the fix. Not a verbose policy manual, a single, readable document that answers the questions every team member actually has. What must be true for a PR to merge? What is the expected response time from a reviewer? What does "blocker" mean here, and what does "nit" mean? When is one approval enough and when do you need two? Which parts of the codebase require a subject matter expert? This document does not have to be long. It has to exist.

What the norms document covers.

Merge criteria. The most important question is the simplest: what must be true for a PR to merge? Some teams require passing CI and one approval. Others require two approvals for anything touching the database schema or authentication layer. Others require an explicit QA sign off for user facing changes. None of these is wrong, but the criteria need to be written down so reviewers and authors share the same mental model of what they are working toward.

Severity convention. Rung four introduced the nit / question / suggestion / blocker taxonomy. The value of that convention scales directly with how consistently the whole team applies it. If three different reviewers use "blocker" to mean three different things, authors cannot trust the signal. Write down what each label means in your team's context, what is required when a blocker is raised, and what happens when author and reviewer disagree about whether something is a blocker.

Response time expectations. Async review etiquette was rung eight's subject. The norm needs to be explicit: reviewers are expected to give a first pass response within a stated window (a specific number of business hours is more useful than "soon"). Authors are expected to respond to a reviewer's comments within a stated window after getting them. This is not about being rigid, it is about making the loop predictable so work does not silently stall.

Heavy versus light review criteria. Not every change deserves the same depth of scrutiny. A one line typo fix in a comment needs a human to click approve, not a thirty minute security audit. A change to the payment processing path warrants slow, careful, adversarial reading. Write down what makes a review heavy, size, risk, sensitive path, new system dependency, so reviewers can calibrate their effort appropriately and authors can signal when they know their change warrants extra attention.

Ownership rules. Who must approve changes to the authentication module? Who reviews infrastructure changes? Whose sign off is required on public API changes? These are often informal, known only to the seniors involved. Writing them down (and encoding them in tooling, covered next) removes the tax on authors who have to figure out the right reviewer from scratch every time.

Writing these norms is not a one time event. They should be treated as living documentation, reviewed quarterly or after any incident where an unclear norm contributed to a problem. The first draft will be imperfect. That is fine. The discipline of writing it at all is most of the value.

Automation deletes entire categories of friction.

There is a class of review comment that should never exist: the comment a machine could have made. "This file uses tabs but the rest of the project uses spaces." "Function name should be camelCase per our convention." "This import is unused." "The build is broken, there's a syntax error on line 40."

Every time a human reviewer writes one of these comments, something worse than a waste of time has occurred. The reviewer's finite attention, which should be reserved for correctness, design, security, and maintainability, has been spent on something a linter or formatter could have caught in milliseconds. The author, who is probably a capable engineer, is now reading feedback that amounts to "you pressed the wrong key" rather than "this design decision has a consequence you haven't thought about." The signal to noise ratio of the review drops. Authors learn to scan for style comments first and sometimes miss the buried design concern. The whole interaction is subtly degraded.

Auto formatters solve the whitespace and style class of problem completely. If your team uses a formatter that runs automatically before commit or as a CI step, there is literally nothing to argue about regarding style. The formatter is the style guide. Authors cannot accidentally submit wrong style code. Reviewers cannot accidentally comment on wrong style code. This entire category of friction is deleted. The minor cost is the initial setup and the initial argument about the formatter's defaults (which you will have once and then never again).

Linters with enforced rules handle the next class: import order, naming conventions, complexity thresholds, deprecated API usage, common error patterns. Anything a linter can catch reliably should not be a human review comment. Configure the linter to run in CI and fail the build on violations. Now reviewers know that by the time a PR arrives for review, it has already passed the linter. They do not have to check for linting problems. They are freed to focus on what machines cannot check.

CI gates are the non negotiable baseline. No one should be able to approve a PR that fails its build or fails its test suite, because doing so removes the reviewer's ability to rely on the safety net. If CI is optional, a reviewer who approves a failing build has made a judgment call that the failures are acceptable, but they probably have not read the failures carefully, and the next reviewer who sees the green approval mark on a broken PR will be confused. Make CI pass a hard requirement for merge. This is not about distrust; it is about making the approval signal meaningful. An approval on a green CI PR means "I have reviewed this and it looks good." An approval on a red CI PR means something murkier, and murk is the enemy of a functioning review culture.

CODEOWNERS (or your platform's equivalent) encodes ownership into the repository itself. When a PR touches a file covered by an ownership rule, the platform automatically requests a review from the designated owner. This removes the tax of figuring out who to ask. It ensures the right experts are in the loop without requiring the author to know the whole social graph of the engineering org. It makes sure that the security team sees security relevant changes, that the infrastructure team sees infrastructure changes, and that the payments team sees payments changes, not because authors are diligent about tagging people, but because the rule is automatic.

The general principle: if a comment could be generated by running a command, it should be. Every machine makeable comment that a human makes instead is a small tax on the whole team's attention, and attention is the scarcest resource in any engineering organization.

Modeling graceful receiving as the senior.

Everything in this section is useless if you personally behave badly on your own PRs.

Juniors calibrate their emotional responses to feedback by watching the most senior person in the room. If that person visibly bristles when their code is questioned, argues every comment into the ground, or gives curt dismissive replies when a junior reviewer catches something, the juniors learn that this is how senior engineers behave. They internalize that defensiveness is a sign of confidence, that accepting feedback is a sign of weakness, that the goal of the author in a review is to get the change approved with minimal changes, not to ship the best possible version of the change.

This learning is almost entirely unconscious. Nobody is teaching it explicitly. It spreads through observation, the same way children learn tone of voice from parents before they learn words.

The inverse is also true. When a senior engineer visibly thanks a junior for a catch, not a performative, patronizing "good catch!" but a genuine "you're right, I didn't think about that path, let me fix it", the junior learns that this is how professionals behave. When the senior changes their mind in response to a reasoned pushback, and says so explicitly, the junior learns that being persuaded by evidence is a sign of intellectual integrity, not weakness. When the senior says "this is a nit, feel free to take it or leave it" instead of "this is wrong," the junior learns that severity labeling is an act of respect for the author's time.

This modeling is cheap. It costs nothing except the willingness to be genuinely humble on your own work. The return is enormous: a team where authors treat feedback as information rather than judgment, where reviewers trust that their comments will be considered honestly, and where the whole process feels collaborative rather than adversarial.

There is a specific version of this that senior engineers often fail at: being defensive on large, technically complex changes where the senior is clearly the domain expert. The temptation is to treat reviewer pushback as a failure to understand the full context, and to respond in a way that communicates this. "You don't have the full picture here" might be true, but saying it closes down the conversation. The better response is "let me explain the constraint that drove this design, because it's not obvious from the diff", and then genuinely listening to whether the reviewer's concern survives that explanation. Sometimes the reviewer did not have the full picture. Sometimes the reviewer, seeing the change fresh, has spotted a real problem that familiarity blinded you to.

Mentoring reviewers up the ladder.

Left to themselves, most reviewers will stay at the level they reached naturally. Nitpicking is easy and feels productive. Correctness review requires more attention but has a clear target. Design review is harder and less certain. Security thinking requires a mental model of attack surfaces that takes deliberate practice to develop.

The master's job is to push reviewers up the ladder, not by assigning reading or giving lectures, but by reviewing the reviews. When a junior reviewer's feedback on a PR is all nits and no design thinking, say so, not "you should comment on design more" but "I noticed you flagged the variable names but didn't say anything about the fact that this function is now doing three distinct things. What did you think about that?" Ask questions that make them realize what they looked past. When a mid level engineer finally notices a coupling problem and raises it well, say so explicitly: "This is exactly the kind of observation that matters."

The goal is to shift reviewers from reviewing what they can see easily to reviewing what matters. This is a mentoring relationship, and it requires the master to spend time not just giving their own review but looking at other people's reviews with the same attention they bring to code. This is uncomfortable and unfamiliar for many senior engineers who have never thought of a review as an artifact worth examining. It is also one of the highest leverage uses of senior time in a healthy engineering organization.

Watching for structural pathologies.

Even with good norms and good automation, teams develop structural problems that a master needs to notice and fix. These tend to be invisible until they are large.

The single reviewer bottleneck is the most common. One person, often the tech lead or the most senior engineer, becomes the de facto required reviewer for everything. Authors learn that an approval from anyone else does not feel sufficient. The bottleneck person spends more and more time in review. PRs wait increasingly long for their attention. Eventually the bottleneck breaks: either the person burns out, or they go on vacation and everything stalls, or they simply cannot keep up and start rubber stamping to clear the queue.

The fix is CODEOWNERS with multiple owners per area, explicit norms that define when junior approval is sufficient, and deliberate effort to build review confidence in the next tier of engineers. The bottleneck often exists because the bottleneck person has never explicitly said "you are qualified to approve this without me." Saying it, once, is often enough.

PRs sitting for days indicate that response time norms are either absent or not being followed. The first step is to look at where the delay lives: is it in the first review response, in the author's follow up after review, or in the re review after changes? Different causes require different interventions. Unreviewed PRs usually mean reviewers are overloaded; the fix is either better ownership distribution or a team agreement that review time is protected calendar time, not something done when everything else is done.

Rubber stamp approvals are the most dangerous pathology because they are invisible from the outside. A PR gets approved in two minutes by a reviewer who clearly did not read it carefully. The author does not complain, they got their approval. The reviewer does not complain, they cleared an item. Nobody's metric looks bad. But review has quietly stopped happening. The next time that codebase produces an incident, the root cause will trace to something a careful reviewer would have caught, and the team will not understand why.

The signal for rubber stamping is a combination of very short review times on non trivial changes and very low comment rates on a given reviewer's approvals. If someone is approving twenty line PRs in under a minute with zero comments, either those PRs are remarkably clean or the review is not real. You can test this by submitting a change with a deliberate, non obvious bug to a reviewer you suspect of rubber stamping. If they approve it without comment, you have your answer, and the conversation you need to have is about what review actually means and what they are being asked to do.

The business case for review time.

At some point, guaranteed, not hypothetical, a deadline pressured manager or stakeholder will look at your team's review process and ask whether it is worth the cost. The feature is due Friday. The PR has been in review since Tuesday. Can we just merge it?

The weak answer is "review is important, that's how we ensure quality." This answer is correct and loses the argument every time, because it does not speak the language the question is asked in.

The strong answer requires understanding what review time is buying. Review is not a quality tax applied uniformly to all changes, it is risk mitigation applied proportionally to the risk of a change. The cost of a review is measured in hours. The cost of shipping unreviewed code is measured in the probability weighted expected cost of the outcomes it prevents: the incident at three in the morning, the security breach that requires a customer notification, the data migration that went wrong and requires a week of recovery, the architectural decision that locks the team into a painful path for two years.

These costs are hard to measure precisely. But they are not hard to estimate directionally. Every engineering team has war stories, the bug that cost a week to debug, the security issue that got disclosed, the migration that had to be rolled back. The question to ask in the moment of pressure is not "can we afford the review?" but "can we afford to skip it on this specific change, given what this change touches?"

The answer is sometimes yes. A one line documentation fix can safely skip the full review process. A config change to a non production environment is probably low risk. Knowing the answer requires the heavy versus light criteria from your norms document, which is exactly why having that document matters.

The answer for a change that touches authentication, payment processing, data migration, or public API surfaces is almost always no, and having that position written in the norms document gives you something to point to besides your own judgment when the deadline pressure comes. "Our norms say that changes to the payments module require two approvals and senior sign off, because of the risk profile. We can expedite the review, but we cannot skip it."

Beyond the individual case, the broader argument is this: measure the team not by approval speed or comment counts, both of which can be gamed in ways that make the system worse (faster approvals via rubber stamping, higher comment counts via nit inflation), but by the compound metric of "good code merges fast AND bad code gets caught." A team where good code merges fast is a productive team. A team where bad code gets caught is a reliable team. The goal is both, because a team that is fast but unreliable is not actually fast when you account for the recovery time.

This is the cost of quality argument, and it is worth making explicitly to managers who have not heard it framed this way. Review is not overhead added to development. It is the mechanism by which development cost stays predictable over time, instead of spiking erratically when unreviewed problems compound into incidents.

The workflow (copy this).
Write the norms. Produce a one page review standard (template in the next section) covering merge criteria, severity convention, response time expectations, heavy versus light criteria, and ownership rules. Circulate it for comment from the whole team. Publish it where new hires will find it.
Automate the mechanical. Audit the last thirty comments in your team's review threads. Mark every comment a machine could have made (style, formatting, unused imports, build failures). For each category: either the tool is already configured and not being enforced in CI (fix the enforcement) or the tool is not configured (configure it). When done, those comment categories should never appear again.
Model graceful receiving. On your next PR, when you receive feedback, respond in a way that is visibly generous, thank the commenter by name, explain your reasoning when you decline rather than just declining, change your mind openly when persuaded. Do this not as a performance but as a practice. It will feel different from what you normally do, and that difference is the point.
Review the reviews. Once a week, pick one PR where a junior or mid level engineer was the reviewer and read their comments. Ask yourself: are they reviewing for correctness, design, and security, or only for style and convention? In your next 1:1 with that person, ask them one design question about a change they recently reviewed, to surface what they noticed and what they did not.
Watch for bottlenecks. Check: is there one person whose approval is informally required on everything? Are PRs sitting unreviewed for more than a day routinely? Are any reviewers approving complex changes in under three minutes? Investigate each signal and fix the structural cause.
Make the cost case when needed. When deadline pressure arrives, do not frame the choice as "quality vs. speed." Frame it as "what is the probability weighted cost of shipping this unreviewed, given what it touches?" Have your norms document ready to point to for the changes where the answer is clear.

Produce the artifact.

The one page team review standard. Copy and fill in the bracketed sections.

Pitfalls.

Pitfall 1: Norms that live only in senior heads
The tell: new hires get inconsistent feedback from different reviewers and cannot tell what the actual standard is. The two year engineer knows the unspoken rules; the two month engineer is lost.
Fix: Write the norms document before the team grows to the point where the problem is visible. The document does not have to be long or perfect. It has to exist. Every time you find yourself explaining "how we do it here" to a new hire, ask whether that explanation belongs in the document.

Pitfall 2: Humans commenting on style a formatter could fix
The tell: review threads contain comments about indentation, trailing whitespace, import ordering, brace placement, or variable naming conventions that are covered by the style guide.
Fix: Add a formatter and configure it to run in CI as a hard gate. The first time a human writes one of these comments after the formatter is configured, reply with "let's configure the linter to catch this automatically" and then do it. Within a month, the comments stop.

Pitfall 3: No CI gate so broken code gets approved
The tell: occasionally a PR is approved and merged that breaks the build or causes test failures, which someone notices only on the next build or deploy.
Fix: Make CI pass a hard merge requirement at the platform level, not a convention. If your platform allows merging without CI, change the setting. An approval on a failing build is a meaningless signal, and meaningless signals erode the whole system's credibility.

Pitfall 4: The senior who is defensive on their own PRs
The tell: when the senior's PRs receive pushback, the response is curt, dismissive, or escalatory. Juniors observe this and internalize that defensiveness is acceptable senior behavior.
Fix: The senior has to change their behavior on their own PRs, not in response to feedback, but as a deliberate practice. Treat feedback as data. Say "you're right, I'll fix that" when you agree. Say "here's why I did it this way, and here's the constraint that makes the obvious alternative not work" when you disagree. Say "I see your point and I'm going to think about this more" when you are not sure. None of this requires being a pushover. It requires being an adult.

Pitfall 5: Mentoring nobody, so reviewers stay nitpickers
The tell: the review culture is high volume and low signal. Lots of comments about style and naming, few comments about design and correctness. The comment count is high but the review is not providing real safety net value.
Fix: Review the reviews. Pick one PR per week from a junior or mid level reviewer and look at what they said and what they did not say. In 1:1s, ask design questions about changes they recently reviewed. Assign more senior reviewers to shadow complex PRs, adding their perspective alongside the less experienced reviewer's. Over six months, the depth of review in the whole team will improve.

Pitfall 6: The unnoticed single reviewer bottleneck
The tell: when the tech lead or most senior engineer is unavailable, PRs sit. Authors have learned, without being told, that approval from other reviewers does not count.
Fix: Explicitly designate multiple owners per area in CODEOWNERS. Explicitly tell the engineers you want to expand approval authority: "You are qualified to approve changes in this module without my involvement." Create a written norm that says when junior or mid level approval is sufficient. Track PR wait times and look for PRs whose wait was due to waiting for one specific person.

Pitfall 7: Measuring approval speed or comment counts and getting gamed
The tell: leadership starts tracking average time to merge or average comments per PR as a proxy for review health. Reviewers approve faster to hit the metric. Comment counts go up because reviewers add nits to hit the count.
Fix: Do not use approval speed or comment counts as metrics. Use compound metrics that are harder to game: the rate of production incidents attributable to bugs a reviewer should have caught, the fraction of regressions caught in review versus caught in production, the time between PR open and first substantive review comment (which captures reviewer engagement without rewarding rubber stamping). These are harder to measure but they point at the right thing.

Terms used.
Blameless culture: An organizational posture in which post incident analysis focuses on what failed in the system rather than who is at fault, so that engineers feel safe surfacing problems without fear of punishment.
Calibration: The process by which a person's internal standards are adjusted to match a shared external standard. In review culture, juniors calibrate their sense of what "normal" looks like by observing senior engineers.
CI gate: A hard requirement that a continuous integration check (build, tests, linter) must pass before a pull request can be merged. Contrasted with a soft check, which can be overridden.
CODEOWNERS: A file (supported natively by major git hosting platforms) that maps file paths or patterns to owning individuals or teams, causing the platform to automatically request review from those owners when a matching file is changed.
Cost of quality: A framing that treats defect prevention (review, testing, design discussion) as an investment whose return is reduced defect recovery cost (incident response, hotfixes, rewrites). Review time is not overhead, it is deferred recovery cost.
Heavy vs. light review: A distinction in the expected depth and rigor of a review based on the risk profile of the change. Heavy review applies to changes touching sensitive, high risk, or high blast radius paths; light review applies to low risk changes.
Linter / formatter: Static analysis tools that automatically enforce code style and convention. A formatter rewrites code to match style rules. A linter flags violations without rewriting. Both remove style from the domain of human review judgment.
Mentoring: The practice of actively developing a less experienced person's skills by asking questions, reviewing their work product, giving targeted feedback, and expanding their scope of responsibility over time.
Metric gaming: The behavior that emerges when people optimize for a proxy metric rather than the underlying goal. In review, measuring approval speed produces rubber stamping; measuring comment counts produces nit inflation.
Review bottleneck: A structural condition in which one person is the de facto required approver for a wide class of changes, causing PR wait times to track that person's availability and creating a single point of failure for the review process.
Review norms / standard: A written document stating what must be true for a PR to merge, the severity convention used by the team, expected response times for reviewers and authors, criteria for heavy versus light review, and ownership rules.
Rubber stamp: An approval given without meaningful review, scanning the title, glancing at the diff, clicking approve. Creates the appearance of review without the substance.

Going deeper.

Read: Pick up any writing on technical leadership that addresses team process rather than individual skill. The goal is to understand how written standards and automation compound over time in ways that individual excellence cannot.

Practice: Draft your team's review norms document this week. Do not wait for it to be perfect, ship a draft, circulate it, iterate. A one page imperfect document that exists is worth more than a comprehensive perfect one that is still in your head. Then audit your last thirty PR comments and count how many a machine could have made. Fix the tooling to automate those categories.

Bridge to the capstone: This is the top of the ladder. The bridge is not to a new rung, it is back to the beginning, with new eyes. Re read rung one: review is a conversation, not a gate. Now read it as a system designer. Every principle in every rung is a lever you can pull at the team level. The author who writes a reviewable PR is easier to build a norm around than to train individually. The reviewer who labels by severity is easy to support with a convention your whole team uses. The graceful recipient is a cultural norm you can model and mentor, not just a personal virtue. Walk the ladder again, not to learn it, but to see how to encode it.


Part 15. Debug.

Code Review: Debugging at Staff Level.
When the review practice itself is broken, stalled queues, rubber stamps, defensive authors, reviewers who've become bottlenecks, this is the playbook for diagnosing the failure, localizing its cause, and stabilizing before you root cause.

Most guides teach you to review code. This one teaches you to debug the review process when it stops working, because a review culture fails the same way a system does, and a staff engineer diagnoses it the same way: by symptom, in order, resisting the obvious wrong cause. The failures here are social and structural, not syntactic, but they are just as real and just as diagnosable. A review loop that has quietly stopped catching bugs while everyone keeps clicking approve is exactly like a monitoring system that's been silently dropping alerts: green on the surface, rotten underneath. This page assumes the vocabulary of the concepts ladder and the instruments of tools.md.

How this layer fails.

The review practice has characteristic failure modes, and naming them precisely is half the diagnosis:
The rubber stamp. Approvals arrive without reading. The tell is velocity without findings: large diffs approved in two minutes, "LGTM" with zero comments on a 600 line change. This is the most dangerous failure because it looks like health, high throughput, fast merges, while review has silently stopped happening. The unreviewed code is now laundered with a name next to it.
The stalled queue. PRs sit for days. Authors context switch away, branches rot, merge conflicts pile up, and the cost compounds: every day a change waits is a day of value not shipped and a day of the author's context evaporating.
The bottleneck reviewer. One person's approval is required on everything, and the whole team's velocity is gated on their attention. Often the most senior person, often unaware they've become a single point of failure.
The nitpick spiral. Reviews are dominated by style and preference comments while correctness and design go unexamined. High comment count, low signal, the reviewer is busy being present rather than being useful, and often style comments that a linter should have made.
The defensive author. Every comment triggers a rebuttal; a thirty second change becomes a three day standoff over who's right. Reviewers learn to stop leaving real feedback because it isn't worth the fight, so review degrades toward rubber stamping to keep the peace.
The preference as blocker. A reviewer's stylistic taste is raised with the urgency of a bug, so authors can't tell what actually stands between them and merge. Trust erodes; the author starts discounting all the reviewer's comments, including the real ones.
The premise rejection after the fact. A correct, well tested, beautifully described PR gets its whole direction rejected, after days of work, because no one agreed the approach up front.
The scope monster. A 2,000 line mixed diff, feature plus refactor plus formatting, that cannot be reviewed thoroughly by anyone, so it is skimmed and stamped. The unreviewable PR is the root cause of half the other failures on this list.

The triage sequence.

When someone says "our review process is broken," resist the urge to propose a fix. Look, in this order, and understand why the order:
First, look at merge velocity versus finding density together. Not either alone, both, side by side. High velocity with near zero findings is the rubber stamp; low velocity is the stalled queue; high findings with low velocity may be healthy rigor or the nitpick spiral. You look here first because these two numbers, read as a pair, tell you which failure family you're in before you spend any time on causes. A single number lies; the ratio talks.
Second, look at where time actually goes, time to first review versus time in back and forth. A queue can stall because reviews never start (a capacity or ownership problem) or because they start fast but never finish (a round trip or defensiveness problem). These have opposite fixes, so you separate them before touching anything. If first review is fast but merge is slow, your problem is in the conversation, not the queue.
Third, look at the distribution across people. Is the pain uniform, or concentrated? One reviewer holding every approval is a bottleneck; one author generating every standoff is a defensiveness problem; one team area where everything rots is an ownership gap. The shape of the concentration names the cause.
Fourth, and only now, read actual review threads. Once the metrics have pointed you at a failure family and a location, read the raw conversations there, because the numbers tell you where to read but never why. The why is always in the human texture: the curt comment that started a fight, the blocker with no reason attached, the nit that a linter should have caught.

The discipline is the same as any incident: symptom and blast radius first, raw logs last. Reading threads first is like tailing production logs before you know which service is down, you drown in detail with no frame.

Localizing the fault.

The search space is "everything about how the team reviews." You halve it with targeted cuts:
Cut by side of the table. Is the failure on the author side (unreviewable PRs, defensiveness, no description) or the reviewer side (rubber stamps, nitpicks, slow response)? A ten minute read of three recent PRs usually settles it. This is the highest value first cut because the two halves have almost disjoint fixes.
Cut by whether a machine should own it. If the review threads are full of style and formatting comments, the fault isn't the reviewers, it's a missing linter/formatter. You've just moved the whole problem from "retrain humans" to "configure a tool." Always test this cut early; it's cheap and it eliminates an entire category.
Cut by PR size. Pull the size distribution. If the painful reviews are all the huge ones, the root cause is upstream in how work is carved (Rung 9), not in the reviewing itself. Fixing the review behavior on unreviewable diffs is treating the symptom.
Cut by change type. Is the failure uniform, or concentrated in a risk class, auth, payments, migrations? Concentrated failure in high blast radius changes points at a missing targeting discipline or a missing ownership rule, not a general review problem.
Cut one PR into "would a linter/CI have caught this?" For a specific bug that escaped review, ask whether automation could have caught it. If yes, the fix is a gate, not a lecture. If no, you're in genuinely human territory and the question becomes which checklist lens missed it.

The meta move: at every cut, prefer the hypothesis that converts a human behavior problem into a tooling or structural one, because those fixes stick and behavior fixes drift.

The hard bugs.

The silent rubber stamp. The nightmare because it's invisible, throughput looks great right up until the incident. You corner it by inverting the metric: instead of measuring approval speed (which it optimizes), sample recently merged diffs and ask "was this actually reviewed?" Look for approvals with zero comments on non trivial changes, and for review durations too short to have read the diff. The staff engineer treats "fast approvals, no findings, then a production bug that a careful read would've caught" as a near certain fingerprint, and confirms by re reviewing a stamped PR to see what was missed.

The defensiveness deadlock (a social heisenbug). It changes when observed: the author is reasonable one on one and combative in the thread, so the moment you investigate directly it evaporates. You corner it not by confronting the author but by reading the reviewers' behavior, when good reviewers go quiet on one author's PRs, the deadlock is real even though every individual thread looks defensible. The fix lives in Rung 6, and the staff lever is modeling graceful receiving on your own PRs, because juniors calibrate defensiveness off the most senior person in the room.

The bottleneck that everyone has normalized. Like a slow query nobody profiled, the team has routed around it so long they've stopped seeing it. You corner it by asking "if this one person were out for two weeks, what stops?" The honest answer exposes the single point of failure. The fix is redistributing review load and ownership rules, but the diagnosis is the hard part because the pain has been absorbed as "just how it is."

The premise rejection blowup. Days of good work killed at review because no one agreed the direction. It's a nightmare because the PR is individually excellent, you can't fault the code, only the sequencing. You corner it by looking upstream of the PR entirely: was there a design PR, an RFC, a sketch, any cheap agreement before the expensive build? Its absence is the bug. The fix is a process change (Rung 9), not a code change, which is why it's easy to misdiagnose as "the reviewer was too harsh."

The metric that got gamed. You started measuring the team on comment count or approval speed, and, predictably, got more comments and faster approvals and worse review. A classic prod only bug: it only appears once real incentives touch the metric. You corner it by watching what the number displaced: comment count breeds nitpicks, approval speed breeds rubber stamps. The only durable measure is whether good code merges fast and bad code gets caught, hard to game because it's the actual goal, not a proxy.

False trails.
"Reviews are slow, so reviewers are lazy." Usually wrong. The dominant cause of slow review is unreviewable PRs, the diffs are too big to review fast without rubber stamping. Blaming the reviewers treats the symptom and leaves the scope monster alive upstream.
"Lots of comments means rigorous review." Often the opposite. A wall of style nits is low signal review masquerading as diligence, and it frequently means a missing linter, not a thorough reviewer. High comment count with escaped correctness bugs is the tell.
"Fast approvals mean an efficient team." The single most dangerous false trail, because it points away from the rubber stamp, the failure it's actually a symptom of. Velocity feels like health, so this misread is emotionally sticky.
"The author is difficult." Sometimes true, but frequently the author is reacting to unlabeled preferences as blockers or curt comments that read as contempt. Check the reviewer's wording before concluding the author is defensive, the fault often crosses the table.
"We need more process / another required approver." The reflex that makes bottlenecks and stalls worse. Adding a required reviewer to a slow queue lengthens it; the real fix is usually smaller PRs and automation removing friction, not more human gates.
"A senior disagreed, so the direction was wrong." Not necessarily, it may be a preference the senior raised with a blocker's weight, or a premise that was never surfaced early enough to agree on. Separate "genuinely wrong direction" from "reviewed too late to change cheaply."

When to stop debugging.

The review process equivalent of mitigate first is real: sometimes you stop root causing the culture and stabilize the loop first, because the bleeding is worse than the wound.

When a critical, time sensitive, correct, and reversible change is stuck in a review standoff, the staff move is to unblock the merge and root cause the process separately. You don't hold shippable value hostage to a debate about how the team should review, you get the change out (with the design concern filed as a follow up ticket, not lost), then fix the process on your own time. Rollback first thinking applies too: if a bad change merged because review broke, revert it before you diagnose why review broke. Stabilize, then investigate.

The judgment call is reversibility and blast radius, the same lens you'd use on production. A reversible change stuck in a stalled review should usually merge now and be re examined later; an irreversible one (a data migration, a public API) earns the wait even under deadline pressure, because the cost of getting it wrong doesn't roll back.

And you preserve evidence while stabilizing, exactly as you would in an incident. Before you unblock a contested PR, write the disagreement into the thread, what was contested, what you decided, why, and what follow up it generated. Before you revert a bad merge, capture what review missed and how. The temptation under pressure is to just make the pain stop and move on, but a review process failure you stabilized without recording is a review process failure you will relive. The write up is the root cause investigation's raw material, the near miss log for building a review culture that scales.

See also.
Tools, the instruments you diagnose with
Concepts ladder, the ten rungs whose absence these failures expose./debugging/ index.md, the general systematic debugging discipline this borrows its order from./incident response/ index.md, mitigate first, preserve evidence, blast radius thinking applied to outages./software quality metrics/ index.md, measuring quality without the metric getting gamed./mentoring coaching/ index.md, the human levers for defensiveness and reviewer growth


Part 16. Tools.

Code Review: Tools.
The staff engineer's instrument panel for review, the concrete instruments of the craft (checklists, templates, severity conventions, review dashboards, automation gates) and how to reach for the right one under pressure.

Code review has no compiler and no stack trace, so its "tools" are not CLIs, they are the instruments of a discipline: the conventions, templates, checklists, dashboards, and automation that turn a vague social ritual into a fast, reliable loop. A junior thinks the tool is the approve button. A staff engineer knows the real toolkit is everything that makes the conversation cheap to have well: a PR description template that carries intent, a severity vocabulary that stops preferences from masquerading as blockers, a self review pass that never wastes a reviewer's round trip, and a wall of automation that deletes whole categories of comment before a human ever types them. This page is the instrument panel. It assumes the vocabulary of the concepts ladder, conversation not gate, reviewable PRs, severity labels, targeting security scrutiny where blast radius lives.

The toolbox at a glance.

Core tools, deeply.

The PR description template.

What it is. A short, fixed shape the author fills before requesting review: the problem, the approach, what was deliberately left out, a linked ticket, and a "start here" pointer at the risky part.

How a staff engineer actually uses it. Not as a form to satisfy, but as the routing layer for the reviewer's attention. The diff already shows what changed; the description exists to carry the one thing the diff cannot, intent. The staff move is to write the description for the specific reviewer's next fifteen minutes: "the tricky part is the retry backoff in client.ts; I'm unsure the jitter is right, everything else is mechanical." That single sentence spends the reviewer's scrutiny where it pays and lets them skim the rest with a clear conscience. A staff author also writes the "what I left out" line honestly, because unstated omissions are what turn a clean review into a three round argument about scope.

One power move. Put a "what I didn't do and why" section in every non trivial PR. It pre empts the entire class of "why didn't you also fix." comments, converts scope creep into a recorded decision, and signals that the omission was a choice, not an oversight.

Blind spot. A description cannot tell you whether the code is correct, a beautifully argued description can wrap a broken change, and a persuasive "why" can lull a reviewer into skimming the "what." The template routes attention; it does not verify anything.

The self review pass.

What it is. Reading your own diff in the same web interface the reviewer will use, before you request anyone.

How a staff engineer actually uses it. They read the diff as a hostile stranger who has never seen the branch, because the reviewer is that stranger. This single habit catches the leftover debug print, the commented out experiment, the accidentally staged file, the unresolved TODO, and, more valuably, the places where the change is confusing, which is the cheapest possible moment to add a clarifying comment or restructure. The staff engineer treats every defect the self review catches as one they didn't spend a reviewer's round trip on. Ownership of the reviewer's time is the whole point.

One power move. Leave author comments on your own diff during self review, inline notes on the two or three lines a reviewer will pause at ("this cast is safe because the caller validates upstream"). You answer the reviewer's question before they ask it, collapsing a would be round trip into a read.

Blind spot. You cannot un know your own intent. Self review is blind to the assumption you never questioned, the input you never imagined being null because in your head it never is. It catches noise and confusion reliably; it catches your own blind logic rarely. That's exactly the gap a second reviewer exists to fill.

The severity vocabulary.

What it is. An explicit label on every comment, nit (take or leave), question (I genuinely don't understand), suggestion (a better idea, not a demand), blocker (must change before merge, and here's why).

How a staff engineer actually uses it. As the tool that keeps their preferences from spending the author's trust. Without labels, an author either treats every comment as mandatory (slow, resentful) or every comment as optional (and misses the real bug). The staff reviewer labels ruthlessly, batches the nits ("all nits below, none blocking"), and never lets a genuine blocker drown in a stack of whitespace comments. Critically, they attach a reason to every blocker, an unjustified blocker is just an order, and orders train authors to stop reasoning.

One power move. Lead the review with a one line verdict summary: "Two blockers (the auth check and the unbounded query), rest is nits, approving once those two land." The author immediately knows the exact distance to merge, and the round trips collapse.

Blind spot. The label is self assigned, so it's only as honest as the reviewer. A reviewer who marks a personal style preference as a "blocker" has weaponized the vocabulary, not used it. The tool makes weight explicit; it cannot make your calibration correct, that's the judgment of Rung 5.

The correctness and security checklists.

What they are. Two mental (or written) lists you run against a diff. Correctness: does it do what the description claims and only that, trace the main execution path, probe the boundaries (empty / null / max / concurrent / hostile), confirm the tests would actually fail if the code were wrong. Security/failure mode: untrusted input into a query/shell/template/path, missing authorization, a secret about to be committed, sensitive data logged, half completed writes, non idempotent retries, unbounded input, races.

How a staff engineer actually uses them. Not as a rote sweep applied uniformly, but as targeted instruments. The staff skill is knowing which checklist a change even deserves, a copy tweak gets a glance; a change on the public signup path gets the full adversarial pass. They weigh blast radius explicitly before deciding how hard to look: how many users, exploitable or merely stumble into able, reversible or not. They read tests for whether they'd fail on wrong code, not for whether they exist.

One power move. Review at the trust boundary, not the diff order. Follow the data from outside the system inward and stop wherever untrusted data crosses into a privileged operation, that crossing is where most real vulnerabilities and most real correctness bugs live, and it's rarely where the diff's biggest hunk is.

Blind spot. A checklist enumerates the failure families you already know. It is structurally blind to the novel failure mode nobody has named yet, and it can lull you into a false "all boxes ticked" confidence on a change whose real risk was never on any list. Checklists raise the floor; they don't cap the ceiling.

Stacked PRs, design PRs, and the automation wall.

What they are. Structural instruments. Stacked/chained PRs decompose a big feature into a sequence of independently reviewable, independently shippable changes. Design PRs / RFCs get architectural agreement before days of code exist. The automation wall, formatters, linters, CI gates, CODEOWNERS, deletes entire categories of human comment.

How a staff engineer actually uses them. They decide reviewability before writing code (the Rung 9 insight): carve the work so each PR has one job and a reviewer can hold it entirely in their head. They split mechanical changes (a 200 file rename) from behavioral ones so the behavior gets reviewed for real instead of skimmed past the noise. And they send the cheap design sketch first when the direction is contestable, because the worst review outcome is a correct, well tested, beautifully described PR whose premise the reviewer rejects after the work is done. On automation: they treat every class of comment a machine can make as a class of comment that must never again consume human attention.

One power move. Make thorough review the path of least resistance. A reviewer facing a small, clear, well sequenced change reviews it well; the same reviewer facing your 2,000 line surprise rubber stamps it and you both pretend that was review. Shrinking the diff is the highest leverage quality tool you own.

Blind spot. Automation only catches the mechanical. A green CI run and a clean linter say nothing about whether the design is right or the logic sound, and their very greenness can manufacture false confidence that lets a subtle behavioral bug sail through under a wall of passing checks.

Choosing under pressure.

"This PR is huge and I have twenty minutes." Don't skim it evenly, that produces a rubber stamp wearing a reviewer's name. Reach for the scope tool: ask the author to split it, or explicitly review only the highest blast radius slice and say so out loud ("I reviewed the auth path thoroughly; the UI changes I skimmed, someone should look at those"). An honest partial review beats a dishonest whole one.

"It's on the critical path and time sensitive." Reach for the correctness and security checklists first, design last. A correct, reversible, time sensitive change should not be held hostage to an architecture debate, mark the design concern non blocking, file a ticket, and let it merge. Blocking working code on your preferred abstraction is the most common way good reviewers become the bottleneck.

"I keep going back and forth with the author in comments." After roughly four round trips, stop typing and reach for the escalate to call tool. When two people are talking past each other, or the disagreement is really a design judgment that needs interactive reasoning, the comment box is the wrong instrument, and the staff move is to write the outcome back into the PR afterward so the decision is recorded for the next reader.

"This touches auth / payments / user data." Reach straight for the security and failure mode checklist and slow down deliberately. This is where targeting matters most: spend the rigor here that you'd never spend on a copy tweak, and put an explicit blast radius line on your worst finding so its severity is legible.

Setup that pays rent.

The staff move is that the incident is not the time to add logging, and the review equivalent is that the stalled, miserable review loop is not the time to invent the norms. You configure the instruments before you need them.
Write the norms down before you need to invoke them. What blocks merge versus what's advisory, the expected response time window, the severity convention itself, which changes get heavy versus light review, who must approve what. Culture that lives only in senior heads dies with turnover and confuses every new hire. A written standard turns a hundred individual judgment calls into a shared reflex.
Stand up the automation wall once. Auto formatter and linter so no human ever comments on style again. CI gates so no one can approve code that doesn't build or pass tests. Ownership rules (CODEOWNERS style) so the right experts are pulled into the right changes without anyone remembering to. Every one of these deletes a recurring class of friction permanently.
Adopt the severity vocabulary as a team, not privately. A convention only compresses reviews when both sides read the labels the same way. Agree on the words before the heated PR, not during it.
Agree the response time expectation up front. "Reviews get a full pass within one business day" is worth more written and shared than any individual's good intentions, because it converts a silent, resentful wait into a legible contract.
Instrument the loop before you diagnose it. Have a way to see time to first review, time to merge, and PR size before the loop feels slow, you can't corner a bottleneck you can't measure. See debug.md for reading those signals.

See also.
Debugging at Staff Level, diagnosing when the review practice itself is going wrong
Concepts ladder, the ten rung route up, both sides of the table
Rubric, rate yourself 1, 10 on each rung./staff level thinking/ index.md, the judgment these instruments serve./engineering communication/ index.md, the written word skill review runs on./git workflow/ index.md, the branch and PR mechanics underneath


Part 17. Dictionary.

Code Review, Both Sides: Giving and Receiving Review That Ships Better Software, Dictionary.

Every term used across the ten lessons, defined in plain English, a single reference to bookmark when a word from the ladder stops you cold.
Abstraction: A simplification that hides implementation details behind a stable interface, so callers don't need to know how something works, only what it does. Good abstractions compress complexity; premature or leaky abstractions add cognitive load without payoff.
Approval: A reviewer's explicit signal that a pull request is ready to merge as is, carrying the implicit commitment that the reviewer has actually read and understood the change. An approval given without a genuine read, a rubber stamp, transfers responsibility without the scrutiny that makes that transfer meaningful.
Asynchronous review: A review workflow where author and reviewer are not online at the same time; comments, responses, and verdicts are exchanged across time gaps. Async is the default in distributed teams and demands extra care with completeness, tone, and explicit verdicts to avoid long lag cycles.
Authorization vs authentication: Authentication answers "who are you?", verifying identity via a credential. Authorization answers "what are you allowed to do?", checking permissions after identity is established. A security focused reviewer probes both: authenticated users can still attempt actions they aren't authorized for.
Base: The branch or commit a pull request is merging into, representing the current state of the codebase before the change is applied. Reviewers read the diff relative to the base; authors rebase onto the base to stay current and reduce merge conflicts.
Blast radius: The scope of damage if a change contains a bug or causes a failure, how many users, services, or data records are affected. High blast radius justifies heavier review; a change that only touches an internal admin endpoint has a much smaller blast radius than one that rewrites the payment flow.
Blameless culture: A team norm where post mortems and code reviews focus on systems, processes, and code, not on assigning personal fault. Blameless culture makes honest review possible: authors share context freely, reviewers name real problems directly, and neither party treats a found defect as an indictment.
Blocker: A review comment that must be resolved before the pull request can safely merge, typically a correctness defect, security flaw, broken contract, or violation of a hard team standard. Blockers are distinguished from suggestions and nits by carrying an explicit statement of why they stop the merge.
CI gate: An automated check, build, test suite, linter, security scanner, that must pass before a PR is allowed to merge. CI gates remove low value reviewer work (formatting, obvious broken builds) and make the baseline of "it runs and tests pass" a precondition, not a manual question.
Calibration: The ongoing team process of aligning on what counts as a blocker versus a suggestion versus a nit, and how much design scrutiny is appropriate at which stages. Without calibration, reviewers apply different standards, authors get inconsistent feedback, and review becomes unpredictable.
Capitulation: Changing code not because a reviewer's argument convinced you, but because the social pressure to end the thread was easier than defending your position. Capitulation pollutes the codebase with changes nobody actually believes in and teaches reviewers that persistence beats reasoning.
CODEOWNERS: A file (typically or equivalent) that maps file paths to the team members or groups responsible for reviewing changes to those paths. CODEOWNERS automates reviewer assignment and makes ownership explicit, reducing "nobody reviewed this" gaps.
Cohesion: The degree to which the code inside a module, class, or function is focused on a single, well defined responsibility. High cohesion means every piece belongs there; low cohesion means the unit does too many unrelated things and is harder to understand, test, and change.
Comment only review: A review verdict where the reviewer leaves feedback without approving or requesting changes, useful for light questions or context sharing, but overused as a way to avoid committing to a verdict. Comment only reviews can stall PRs by leaving the author unsure whether they need to act.
Commit history as communication: The practice of writing commit messages that explain why a change was made, not just what changed, so that future readers can understand the reasoning without hunting down the original ticket. A clean, descriptive commit history is a form of documentation that survives long after the PR is merged.
Conventional comment prefix: A labeling convention, typically, prepended to review comments, that tells the author immediately what weight the comment carries and what response is expected. Prefixes eliminate the guessing game of "is this something I must fix or just something the reviewer mentioned?"
Correctness: Whether the code does what it is supposed to do, produces the right output for the right inputs, handles errors appropriately, and fulfills the contract stated in the PR description. Correctness is the first lens of review; design and style are secondary to a change that is simply wrong.
Coupling: The degree to which one module, class, or function depends on the internals of another. Tight coupling means a change in one place forces changes in many others; loose coupling means components can evolve independently. High coupling is a common design concern surfaced in review.
Data flow: The path data takes through a system, from input, through transformations and storage, to output. Tracing data flow in review helps catch issues like unvalidated input reaching a sensitive operation, or a value being mutated in a place that silently affects a distant caller.
Decomposition: Breaking a large change, feature, or problem into smaller, independently understandable and ideally independently shippable pieces. Good decomposition makes each PR reviewable in a single sitting and reduces the risk that a reviewer misses something because the diff is overwhelming.
Defensiveness: An author's emotional or behavioral resistance to review feedback, interpreting comments as personal attacks, arguing against every suggestion, or shutting down discussion. Defensiveness is the primary social failure mode on the receiving end of review and the trait most corrosive to a healthy review culture.
Delta: The set of changes a pull request introduces relative to the base, what is added, removed, or modified. Reviewers read the delta, not the entire codebase; authors shape the delta to be as easy to read as possible.
Description: The textual body of a pull request that explains the problem being solved, the approach taken, what was intentionally left out, and any context a reviewer needs that isn't obvious from the code. A good description lets a reviewer understand the "why" before they look at a single line of diff.
Design PR: A pull request that contains little or no production code change and instead proposes a design, an architecture doc, interface sketch, or data model, as a concrete artifact for reviewers to comment on. Design PRs front load alignment before implementation work is sunk.
Design review: Review focused above the line of individual implementation choices, on structure, layering, naming, contracts between components, and long term maintainability, as opposed to correctness or style. Design review asks "is this the right shape?" rather than "is this correct?"
Disposition: What an author does with each review comment, fix it, decline it with reasoning, ask for clarification, or defer it to a follow up ticket. Every comment deserves an explicit disposition; silently ignoring a comment leaves the reviewer uncertain whether it was read.
Draft PR: A pull request explicitly marked as not ready for review, used to share early work, trigger CI, or get informal early eyes without requesting a formal review pass. Draft status signals to reviewers that a full read is premature and prevents premature approvals.
DST / timezone boundary: A shift in clock offset between two time zones due to daylight saving time, which can cause calendar misalignments and is a classic off by one hour edge case in date/time code. Reviewers of time sensitive code probe whether DST transitions, UTC offsets, and timezone aware vs naive datetimes are handled correctly.
Edge case: An input or state at the boundary of normal operation, empty collections, null values, maximum sizes, negative numbers, concurrent access, where code is most likely to behave incorrectly. Systematic edge case review goes beyond the happy path to ask "what if the input is the worst legal thing it could be?"
Ego vs data: The distinction between defending a code choice because you wrote it (ego) versus defending it because you have a reasoned argument for why it is better (data). Good review culture trains both authors and reviewers to argue from data and update on evidence rather than on status or seniority.
Error path: The code branches that execute when something goes wrong, a network failure, a missing record, an invalid input. Error paths are frequently undertested and under reviewed, yet they are where systems fail visibly in production; reviewers give them explicit attention.
Escalation: Moving a stalled or unresolvable review disagreement to a higher bandwidth channel, a synchronous call, a team discussion, or a senior decision maker, and then writing the outcome back to the PR thread. Escalation is a tool for unblocking, not a punishment; the goal is a decision, not a verdict on who was right.
Fail safe vs fail open: A system is fail safe (also called fail closed) if it denies access or stops operating when something goes wrong; it is fail open if it allows access or continues when an error occurs. Security focused reviewers check that auth, permission, and safety checks default to fail safe so a bug doesn't accidentally grant access.
Follow up ticket: A tracked issue created to capture review feedback that is valid but out of scope for the current PR, deferring the work without losing it. Follow up tickets let reviews land without being held hostage to every improvement, while ensuring improvements are not simply forgotten.
Gate: A required check, automated or human, that a PR must pass before it can merge. Gates define the merge bar; the set of gates a team uses reflects what it considers non negotiable.
Good faith / assume good intent: The default assumption that a reviewer's comment is an honest attempt to improve the code, or that an author's choice was reasonable given what they knew, not malicious, lazy, or personal. Assuming good intent is the social precondition for productive review; losing it turns every comment into a confrontation.
Happy path: The execution path through code that assumes everything goes right, valid inputs, successful network calls, records that exist. Happy path review is necessary but insufficient; correctness requires probing the unhappy paths too.
Heavy vs light review: A spectrum of review depth calibrated to risk, complexity, and reversibility. A heavy review involves tracing data flow, probing security, and scrutinizing design; a light review checks correctness, obvious mistakes, and style. Applying heavy review to every change is a bottleneck; applying light review to high risk changes is negligence.
Hunk: A contiguous block of changed lines in a diff, typically displayed with a few lines of context above and below. Reviewers read hunk by hunk; authors structure commits so each hunk is self explanatory rather than requiring the reader to mentally reassemble scattered changes.
Idempotence: The property of an operation that produces the same result whether it is executed once or many times. Reviewers probe for idempotence in retried operations, queue consumers, and API handlers, a non idempotent retry can double charge a customer or duplicate a record.
Independently shippable: A PR that can be merged and deployed without depending on another in flight PR to make it safe or correct. Independently shippable decomposition is the gold standard for stacked PRs; it means each piece adds value or at least does no harm on its own.
Injection: A class of security vulnerabilities where untrusted input is interpreted as a command or query, SQL injection, shell injection, template injection, because the code fails to separate data from instructions. Reviewers check that user supplied values are parameterized, escaped, or sanitized before being composed into commands.
Layering: The architectural principle that components at one level of abstraction should only communicate with adjacent layers, not reach across multiple levels. Layering violations, a controller directly querying the database, a utility module importing from the application layer, are a common design review finding.
Linter / formatter: Automated tools that enforce style, detect common mistakes, or canonicalize code formatting without human review. Delegating formatting to a linter/formatter removes an entire class of nit level comments from human review, freeing reviewer attention for meaning rather than whitespace.
LGTM: "Looks Good To Me", a shorthand approval. When earned after a genuine read it is fine; as a reflexive rubber stamp it is a quiet lie that trades short term friction reduction for long term quality and safety.
Mechanical vs behavioral change: A mechanical change alters the form of code without changing what it does, a rename, a reformat, a variable extraction. A behavioral change alters what the code does. Mixing them in a single PR makes it hard to verify correctness because the reviewer cannot tell signal from noise.
Mentoring: Using review as a deliberate teaching opportunity, explaining the "why" behind a comment, pointing to documentation, or framing a nit as a learning moment rather than a demand. Mentoring in review compounds skill across the team over time.
Metric gaming: Optimizing for a measurable proxy of review health, review count, time to merge, comment volume, in a way that satisfies the number without producing the underlying value. Teams that measure "reviews per engineer" without measuring quality get fast rubber stamps; teams that measure "comments per PR" get nitpicking.
Nit: Short for "nitpick", a comment about a minor style, naming, or formatting preference that has no material impact on correctness, safety, or maintainability. Nits should be labeled as such so the author knows they are free to take or leave them without blocking the merge.
Non blocking: A comment that the author should consider but that does not prevent merging, suggestions, questions, nits, and observations that improve the code if acted on but do not make it wrong or dangerous if deferred. Marking comments as non blocking gives authors agency and keeps review from becoming a veto machine.
Off by one: An error in boundary conditions, iterating one step too many or too few, using where is correct, indexing from 1 in a 0 based system. Off by one errors are among the most common correctness bugs and are easiest to catch by tracing through boundary inputs at review time.
One way vs two way door: A decision is a one way door if it is difficult or costly to reverse, a schema migration, a public API contract, a data format used by downstream clients. Two way doors can be walked back cheaply. Reviewers apply more scrutiny to one way doors and are more willing to let two way doors go without a fight.
Path of least resistance: The default behavior a system or person falls into when not actively choosing otherwise. Expert authors shape their PRs so reviewing and approving is the path of least resistance for their teammates, clear descriptions, small diffs, good tests, rather than creating friction that makes reviewers want to defer or skim.
Performative agreement: Saying "you're right, I'll fix that" in a review thread without actually believing it, to end the conversation and move on. Performative agreement is a form of capitulation that poisons the codebase and erodes trust when the same problem recurs.
Premature abstraction: An abstraction introduced before there is enough evidence that it is the right shape, often generalized for hypothetical future uses that never arrive. Premature abstractions add indirection and complexity without present payoff and are a recurring design review finding.
Pull request: A proposal to merge a branch of changes into a base branch, bundled with a description, diff, and review thread. The pull request is the primary unit of code review in most modern workflows.
Push back: An author's substantive disagreement with a review comment, accompanied by a reasoned argument for why the current code is correct or the suggested change is not warranted. Pushing back is healthy and expected; the distinction from defensiveness is that push back offers reasons while defensiveness offers resistance.
Question: A review comment that asks for clarification rather than requesting a change, "why did you choose X over Y?" or "does this handle the case where Z?" Questions may resolve into nits, blockers, or nothing, but they surface gaps in understanding before a merge buries them.
Race condition: A bug where the correctness of code depends on the relative timing or interleaving of concurrent operations, and a particular ordering produces an incorrect result. Reviewers probe for races in shared mutable state, check then act sequences, and non atomic operations on resources shared across threads or processes.
Re request: An author's explicit signal to a reviewer that they have addressed the previous round of feedback and are asking for another look. Without an explicit re request, reviewers often don't know the ball is back in their court and PRs sit idle.
Relitigate: Reopening a design or implementation debate that was already settled, in a previous review, a team decision, or earlier in the same thread, without new information. Relitigating wastes review time and erodes trust; the appropriate response to a settled decision is to accept it or raise new evidence.
Resolve thread: Marking a review comment thread as resolved, signaling that the conversation is complete, typically because the author fixed the issue, explained why it isn't one, or both parties agreed to defer. Resolved threads keep the review interface clean and make it easy to see what still needs attention.
Resource leak: A failure to release a held resource, a file handle, database connection, lock, or allocated memory, after use, typically in an error path that skips the cleanup code. Resource leaks accumulate over time and cause failures that are hard to trace back to their origin.
Reviewable PR: A pull request shaped to make reviewing easy, one logical scope, a clear description, a clean commit history, manageable size, and a self review pass by the author. Reviewability is a property the author is responsible for creating.
Review bottleneck: A state where PRs queue up faster than they are reviewed, causing work to pile up and authors to wait. Review bottlenecks often stem from too few reviewers, review being treated as lower priority than new work, or PRs being too large to review quickly.
Review norms / standard: The written or well understood team agreements about how review works, what constitutes a blocker, expected response times, how many approvals are required, when to escalate. Explicit norms reduce inconsistency and make review predictable for everyone on the team.
Request changes: A formal review verdict (in GitHub and similar tools) that blocks merging until the reviewer approves again. Request changes should accompany at least one blocker comment; used without a clear reason it becomes a veto that frustrates authors.
Reversible decision: A choice that can be changed later at low cost, a flag name, an internal algorithm, a local cache policy. Reversible decisions warrant lighter review scrutiny than one way doors; perfectionism on reversible decisions is a common source of review as gate behavior.
RFC: "Request for Comments", a document circulated before or during implementation to collect structured feedback on a design. RFCs front load alignment for large or risky changes, making the subsequent implementation review a verification step rather than a surprise.
Round trip: One cycle of a reviewer leaving feedback, the author responding or updating, and the reviewer checking the result. Every round trip costs at least one async lag; reducing round trips by being thorough on the first pass and complete on the response is a primary lever on review speed.
Rubber stamp: An approval given without a genuine read, clicking approve to clear a queue item or avoid conflict. Rubber stamps satisfy the approval count requirement while providing none of the safety, knowledge sharing, or quality benefit that review exists to deliver.
Scope: The set of changes a PR is intended to contain, the problem it is solving and nothing more. Scope defines the review contract; changes outside the stated scope are scope creep and should be either removed or made explicit.
Scope creep: Changes that slip into a PR beyond its stated scope, a refactor noticed while working, a "while I'm here" improvement, an unrelated bug fix. Scope creep inflates diffs, muddies the review, and makes it harder to trace a change back to a decision.
Secret / credential: A sensitive value, API key, password, token, private key, that must not appear in source code, commit history, or PR descriptions. Reviewers scan for accidentally committed secrets as a standard check; once a secret is in git history it is considered compromised.
Self review: The author's own pass over their diff before requesting review, reading every line as if they are the reviewer, catching obvious mistakes, improving the description, and confirming the change does what they intend. Self review is the single highest leverage action an author can take to improve review efficiency.
Severity: The weight or urgency of a review comment, how much it matters and how it should be handled. The common severity ladder is nit becomes question becomes suggestion becomes blocker, each with different implications for whether the PR can merge.
Shared ownership: The norm that anyone who approves a PR shares responsibility for what it does, not just the author. Shared ownership is the social contract that makes approval meaningful and gives reviewers a genuine stake in the outcome.
Signpost: A comment in the PR description or inline in the diff that guides reviewers through the change, "start here," "this is the core logic," "these are mechanical renames you can skim." Signposts reduce the cognitive overhead of orienting in an unfamiliar diff.
Stacked / chained PRs: A series of PRs where each one builds on the previous, with each branch based on the last rather than on main. Stacking enables large features to be reviewed in manageable slices; it requires discipline to keep each PR independently meaningful and to rebase cleanly when earlier PRs change.
Suggestion: A review comment that proposes an improvement the author should consider but that is not required for correctness or safety, a better name, a cleaner structure, a more readable pattern. Suggestions are non blocking by default and should be labeled to distinguish them from blockers.
Test coverage vs test efficacy: Coverage measures how many lines or branches the test suite executes; efficacy measures whether the tests would actually catch a bug. A test that executes a code path but makes no assertion has 100% coverage contribution and zero efficacy. Reviewers check both: does the test run the right code, and would it fail if the code were wrong?
Ticket / issue link: A reference from the PR description to the tracked issue or task that requested the change, connecting the "what" of the diff to the "why" of the requirement. Ticket links make PRs searchable by business context and let reviewers understand the constraint the author was solving under.
Time zone: The regional clock offset that determines what a calendar time means in absolute terms. Date/time code is a persistent source of subtle bugs; reviewers of time handling code probe whether timestamps are stored and compared in a consistent reference (typically UTC) and converted only at display boundaries.
Trust boundary: A point in a system where data or control crosses from a more trusted context to a less trusted one, or vice versa, from the internet into the application, from a user into an admin operation, from one service into another. Every trust boundary is a place where input must be validated and permissions must be checked.
Unbounded input: Input, a string, a list, a number, on which no maximum size or value is enforced, leaving the system open to resource exhaustion, denial of service, or allocation failures. Reviewers ask "what happens if this input is ten million characters?" for user supplied values that lack explicit bounds.
Verdict: A reviewer's explicit conclusion about whether a PR is ready to merge, approve, request changes, or comment only. A clear verdict tells the author exactly where they stand and what, if anything, is required before the work can ship.
