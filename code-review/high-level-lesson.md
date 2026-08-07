# Code Review — Both Sides: Giving and Receiving Review That Ships Better Software

Code review is the most frequent collaboration most engineers ever do, and almost nobody is taught it — we learn the tools (the PR, the approve button, the comment box) and improvise the human part, badly, for years. This is a ten-level mini-course that treats review as a learnable, two-sided craft: the author's job of making work reviewable, and the reviewer's job of reviewing it well. After level 10 you will be able to write PRs that get reviewed fast and deeply, review for correctness/design/security with calibrated rigor, receive feedback without ego wrecking it, keep async work moving instead of stalling, and shape both your own work and a whole team's culture so that good review is the default rather than a heroic exception.

The levels build strictly on each other. You can't review for design before you can review for correctness. You can't keep async review fast if your PRs are unreviewable. You can't build a review culture until you've personally mastered both sides of the table. Read it in order.

**How to use this lesson:** Read it top to bottom once, then use it as a reference to talk through with your own recent PRs — as author and as reviewer. Ask to be quizzed on the pitfalls; they're the fastest way to spot where you're actually operating versus where you think you are.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Understand review as a conversation and shared commitment, not a gate or a grade |
| 2 | Beginner | Write a PR someone can actually review: scope, description, self-review |
| 3 | Novice | Review for correctness first: trace the main path, hunt edges, judge tests |
| 4 | Novice | Label feedback by severity: nit / question / suggestion / blocker |
| 5 | Intermediate | Review for design without becoming a blocker: tradeoffs, not verdicts |
| 6 | Intermediate | Receive feedback without defensiveness: sort, respond, don't capitulate |
| 7 | Advanced | Review for security, edge cases, and failure modes with targeted rigor |
| 8 | Advanced | Keep async review moving: etiquette, verdicts, escalation |
| 9 | Expert | Shape reviewable work before the first line: decomposition, RFCs |
| 10 | Master | Build a team review culture: norms, automation, mentoring, metrics |

---

## Level 1 — Review Is a Conversation, Not a Gate

**Capability:** You separate the person from the code, understand review's four real purposes, and know what an approval actually commits you to.

**Cluster:** the exam model vs. the conversation model; the four purposes of review; what "approval" means; the LGTM-without-reading anti-pattern; the author-is-not-their-diff social contract; both sides as learnable skills.

**Teaching**

The newcomer's instinct is to treat review as an exam: you submit code, an authority grades it, the grade is the approval. This framing poisons everything downstream. Authors either over-explain defensively or capitulate silently to feedback they think is wrong. Reviewers either become gatekeepers (turning every preference into a blocker) or rubber-stampers (approving to be nice, to avoid conflict, or because they're out of time) — two failure modes that look opposite but share a root cause: treating review as a social transaction rather than a technical one.

The better model is a co-pilot running a pre-flight checklist with you. The author knows the code best; the reviewer brings fresh eyes and a different list of things that tend to go wrong. Neither is grading the other — both want the same outcome, which is shipping good software without nasty surprises. Under this model, review has **four real purposes**, and leading with only the first one is what produces the exam framing:

1. **Catch defects before users do** — but review is one layer in defense-in-depth (alongside tests, CI, staging), not the last line of defense. That reframe takes pressure off both sides.
2. **Spread knowledge so a change isn't a one-person island** — every codebase has areas only one person understands; review forces at least one more person to understand each change well enough to approve it, and reviewers often learn something from the author's choices too.
3. **Build shared ownership** — reading code carefully enough to approve it creates real investment in it; code only ever touched by one person tends to drift into private idioms.
4. **Teach through real code in real context** — no document teaches like a comment on code you actually wrote, in both directions (senior to junior and junior to senior).

**Approval is a shared commitment**, not a formality or a favor. Pressing "approve" says: "I have read this carefully enough to believe it's ready to live in the codebase, and if it causes a problem, that's partly on me too." An approval you haven't earned by reading — **rubber-stamping**, the **LGTM-without-reading** anti-pattern — isn't neutral. It's an active act of lending your credibility to something you don't understand, and if it becomes the norm, the whole review process becomes theater: authors stop writing good descriptions, reviewers stop blocking on real concerns, and nobody notices the slow deterioration until something goes badly wrong. The honest alternative to a rushed rubber stamp is saying so: "I skimmed this and it looked okay, but you may want another reviewer."

The single most practically important idea in the whole ladder: **the author is not their diff.** A comment on the code is information about the code, not a referendum on the person. "This loop allocates every iteration" is information; "you don't understand allocation" is an attack, even unintentionally. Practice the test on both sides — before writing a comment, ask "is this about the code or the person?"; before reacting to one, remind yourself "this is about my diff, not about me." Both giving and receiving review well are **learnable skills**, not fixed personality traits — believing that is the precondition for getting better at either.

**Prove it:** Write a short statement, in your own words, of the four purposes review serves on your team and one sentence on how you'll separate "comment on the code" from "judgment of the coder" the next time you review and the next time you're reviewed.

---

## Level 2 — Writing a PR Someone Can Actually Review

**Capability:** You produce reviewable PRs by design — scoped, described, self-reviewed — so a reviewer's fresh eyes are spent on substance, not archaeology.

**Cluster:** scope as one logical thing; the description's four components (problem, approach, what was left out, ticket link); signposting where to start and what feedback you want; self-review as the highest-leverage author habit; draft status.

**Teaching**

Most bad reviews trace back to bad pull requests, and the author controls that entirely. A reviewer facing a 2,000-line, undescribed diff isn't being asked to review — they're being asked for a rubber stamp, and most reasonable, busy people will comply. A reviewable PR has three properties the author builds in *before* anyone looks.

**Scope**: the PR does one logical thing. This doesn't mean one file — a feature can span a dozen files and still be coherent — it means a reviewer can hold a single purpose in their head while reading every hunk. The kitchen-sink PR (feature + refactor + formatting sweep) forces the reviewer to untangle purposes they can't separate, and specifically it hides whether any given line is behavioral or purely mechanical — which means the reviewer either reads everything at maximum, unsustainable attention, or (realistically) skims and approves. Splitting feels slower; it isn't. A 300-line PR reviews in 20 minutes; a 900-line bundle of three changes reviews in three days, shallowly.

**Description carries the *why***, which the diff cannot show. Four components: **the problem** (what was broken/missing, with stakes — not "add rate limiting" but "the login endpoint has no throttling, so credential stuffing can hit thousands of passwords per second"); **the approach** (what you did and, critically, what you considered and rejected, because that tells the reviewer *why* a tradeoff was made); **what you left out** (explicitly naming out-of-scope items prevents reviewers from blocking over things you already know about); and **the linked ticket** (one click to full context, and makes the PR auditable months later). A description that just restates what the diff already shows is a failure in the other direction — cut anything the reviewer could learn by reading the code.

**Signposting**: tell the reviewer where to start (large PRs often have a natural reading order the file list doesn't reveal — "start with `schema.ts`, everything else follows from it") and what kind of feedback you want ("mainly correctness on the Redis interactions; structure is already agreed"). This routes their limited attention to where it pays off.

**Self-review** is the discipline that ties it together and the step most authors skip: read your own diff in the review tool itself (not your editor, which renders code with context you have and the reviewer doesn't) before requesting anyone. This reliably catches debug prints, commented-out blocks, stray staged files, unresolved TODOs, and — the most valuable catch — places that are clear to you but will confuse a stranger. If your self-review pass finds nothing, you read too fast.

Use **draft PR** status to signal "not ready for a full pass" — requesting review is a representation that the work is complete and self-reviewed; treat that representation seriously.

**Prove it:** Take a real change and produce a reviewable PR: scoped to one logical thing, with a description stating problem/approach/what-was-left-out, a linked ticket, and a note on where to start — plus a written list of at least three things your self-review pass caught before you requested anyone.

---

## Level 3 — Reviewing for Correctness First

**Capability:** Before design, before style, you can determine whether code does exactly what it claims and nothing else — and you can tell "wrong" from "not how I'd do it."

**Cluster:** purpose match; tracing the main path in execution order, not diff order; hunting boundaries (empty/null/max/huge/hostile); classic on-the-page defects; reading tests as contracts (coverage vs. efficacy); the wrong-vs-preference distinction.

**Teaching**

A diff is a contract: it promises to do X, not do Y, release what it acquires, and report failure honestly. Correctness review reads that contract against its stated purpose — not against your taste, not against ideal architecture. It comes first because a beautifully designed system that silently gives wrong answers is worse than an ugly one that works, and because mixing correctness-hunting with design/style critique produces blur — half-examining everything, fully examining nothing.

Start by reducing the PR description to one sentence: what does this claim to do? Then ask two things: does the code do *this*, precisely — and does it do **only** this (unintended side effects are often bugs)?

**Trace the main path the way the program executes it**, not the order hunks appear in the diff — diff order has almost nothing to do with runtime order. Find the entry point, write the call chain on paper (`handleCheckout → validateCart → applyDiscount → chargePayment`), and follow it end to end before looking at anything else. This is the single most-skipped mechanical skill and the one most likely to catch what matters.

**Hunt at the boundaries**, because correctness dies at the edges, not in the middle of the happy path: empty collections (divide-by-zero, nonsense minimums), null/missing values (is "can't be null here" a structural guarantee or just the author's head-assumption?), maximum values (off-by-ones cluster here), huge input (does the code assume small scale?), and hostile input (a preview of level 7 — has the author considered a non-cooperative caller?).

Train your eye on the **classic on-the-page defects**: the **off-by-one** (`<=` where `<` belongs, "up to and including" vs "up to but not including"); the **swallowed error** (caught and ignored, or caught too broadly, so a failure continues silently); the **resource leak** (opened but not closed on the failure path — a problem structured languages solve with `with`/`defer`/try-with-resources, but which still shows up); the **inverted condition** (a guard written backwards, often invisible because the surrounding code looks totally normal); and the **missing `await`** in async code.

Then the tests. The trap is approving because tests *exist*. The real question is **test efficacy**, not **test coverage**: would this test fail if the code were wrong? A test asserting `result != null` passes on a wrong value. A test that a sorted list's first element is smallest passes even if the sort is reversed, provided that element happens to be smallest anyway. Read every assertion adversarially; for tricky logic, mentally execute it or pull the branch and run it — review standard is correctness confidence, not review speed.

The load-bearing distinction that governs your credibility for the rest of the ladder: **"this is wrong" vs. "this is not how I'd do it."** "Wrong" requires a nameable scenario — "if the cart is empty, line 47 divides by zero." "Not how I'd do it" is a correct implementation you'd have shaped differently. Conflating them — raising taste with the urgency of a bug — is the single fastest way to lose an author's trust, because once they catch you calling a preference a bug, your real "this is wrong" comments stop landing. Force the scenario test on every comment before you write it.

**Prove it:** Review a real diff for correctness only: trace the main path, write down the edge cases you checked, assess whether the tests would actually fail if the code were wrong, and produce at least one comment naming a correctness issue at a specific line — kept strictly separate from any "I'd do it differently" preference.

---

## Level 4 — Labeling Feedback by Severity: Nits, Questions, Blockers

**Capability:** Every comment you write carries an explicit, honest weight, so authors never have to guess what's mandatory.

**Cluster:** the four-tier vocabulary (nit / question / suggestion / blocker); layout discipline (lead with blockers, don't let volume manufacture urgency); the author's disposition of each labeled comment; how labeling compresses the review loop.

**Teaching**

An unlabeled review thread forces the author to infer weight from tone, comment length, or the reviewer's reputation — an unfair cognitive load that lets terse senior engineers sound optional and verbose reviewers sound urgent, while an important concern gets buried under a pile of style notes. The fix is a shared vocabulary applied to every comment, before it's sent.

**Nit**: a take-it-or-leave-it preference. The code is correct; the reviewer would just phrase it differently. Explicitly non-blocking — the author can decline with one word, no guilt.

**Question**: a genuine request for understanding, not a rhetorical challenge dressed up with a question mark. The test: would you actually update your view based on the answer? If you'd say "still not acceptable" regardless, it's a blocker in a costume, not a question.

**Suggestion**: a proposed improvement the reviewer believes matters but doesn't require for merge. The author should weigh it on its merits, not comply or refuse reflexively — this is where the most interesting reviewer-author dialogue happens.

**Blocker / must**: must change before merge, and it **must carry a stated reason**. An unjustified blocker is just an order. The why is not ceremony — it forces the reviewer to check their own conviction, gives the author enough to fix it *correctly*, and makes the call legible to a third party later.

The exact prefix words don't matter (`nit:`/`blocker:`, emoji, brackets) — what matters is that every comment carries a legible, consistent signal. **Layout discipline matters as much as labels**: lead with blockers in the review summary before any inline comment, and never let volume manufacture false urgency — eleven nits and one blocker should *feel* like one blocking issue, not eleven problems.

The author's side is disposing of every comment with a clear response: fix blockers (or surface disagreement with reasons, never silently ignore); weigh suggestions and decline with one sentence if declining; answer questions (and consider whether the answer belongs as a code comment); acknowledge nits with "fixed" or "leaving as-is." This convention compresses the whole loop — without it, an ambiguous comment costs a full async round-trip (potentially a day) just to clarify weight; with it, the author triages in thirty seconds.

**Prove it:** Take a review you wrote (or write one) and tag every comment with an explicit severity — with a one-line justification on each blocker — then, as the author, write the disposition of each: fixed, declined-with-reason, answered, or pushed to follow-up.

---

## Level 5 — Reviewing for Design Without Becoming a Blocker

**Capability:** You review above the line — does this fit the system? — framing concerns as tradeoff-questions, and you calibrate when a design concern actually justifies blocking merge.

**Cluster:** the five design dimensions (layering, naming, coupling, abstraction level/timing, one-way-door decisions); tradeoff-questions vs. verdicts; the bottleneck trap; blocking vs. follow-up calibration; the flaw-vs-preference distinction; resisting reviewer scope creep.

**Teaching**

If correctness review checks whether each brick is sound, design review asks whether the bricks are in the right wall — whether the new code sits at the right layer, whether it's named honestly, whether it couples things that should stay independent, whether it introduces the right abstraction (or a premature or leaky one), and whether it paints the team into an expensive-to-reverse corner. None of that shows up in a per-line check; a structural mistake compounds because every future change built on top inherits it, which is why design concerns are higher-leverage than nits — raising one on a *small* PR, before the pattern gets copied, is cheap; raising it on the hundredth instance is not.

The five dimensions, concretely: **layering** (does logic leak across boundaries — a controller hitting the database directly?); **naming** (does the name tell the truth about what the code does, or will the next reader trust a lie?); **coupling** (is a dependency inherent to the problem, or incidental — a function that imports a large object to use one field?); **abstraction** (premature — introduced before two concrete cases justify it — or leaky — callers still need to know the internals?); and **one-way vs. two-way doors** (schema changes, public APIs, wire formats — expensive or impossible to reverse, so they deserve deliberate attention even if not an automatic block).

The core skill is framing concerns as **tradeoff-questions, not verdicts**. "This is wrong, use a repository" is a verdict — it assumes you've weighed tradeoffs you may not actually know about (time pressure, a deliberately temporary decision) and it invites a fight. "I see the controller querying directly — was that intentional, or would a repository keep the layering clean?" invites reasoning and is epistemically honest about what you might be missing, while still surfacing the concern.

Design review is where good reviewers most often *become* the bottleneck, because unlike a bug, a design concern rarely has one clean resolution — reasonable people can disagree about how much improvement is warranted, and the PR can sit and accrue rounds while an architecture debate consumes more energy than the original work. The antidote is calibration: **is this a flaw that will cause real, compounding pain, or a preference that's merely yours?** The test for a flaw: can you name the specific concrete bad outcome? "This will make it impossible to test X without spinning up Y, causing Z" passes; "I find this less clean" doesn't. Conflating preference with flaw teaches the author to stop making judgment calls and just wait for your instructions — worse for the team than a slightly-imperfect-but-owned design.

Once you've found a real concern, decide **blocking vs. follow-up** explicitly, never leave it ambiguous: is the design actually incorrect or dangerous (not just suboptimal)? Will the pattern compound if it ships? Is it a one-way door? Can the fix land within the current PR's scope without expanding it? If any answer is no, it's very likely non-blocking — name the concern, mark it explicitly non-blocking, and **file a follow-up ticket** so it doesn't just evaporate ("reversible" governs whether to block, not whether the concern gets addressed). Finally, and non-optionally: find at least one place to explicitly let the author's reasonable choice stand even though you'd have done it differently — this signals genuine engagement rather than pattern-matching for departures from your own style. And resist reviewer scope creep: adjacent problems you notice while reviewing are not this PR's job to fix.

**Prove it:** Review a real diff for design: raise at least one structural concern framed as a tradeoff-question rather than a verdict, and explicitly mark each design comment as blocking or non-blocking/follow-up with your reasoning — including at least one place where you consciously let the author's reasonable choice stand.

---

## Level 6 — Receiving Feedback Without Defensiveness

**Capability:** You treat a review comment as a sensor reading on your code, not a verdict on you — and you can prove it by how you actually respond, not just how you feel.

**Cluster:** the biology of being reviewed; reading the whole review before reacting; the three piles (act-on / push-back / clarify); capitulation as the opposite failure to defensiveness; observable graceful-receiver behaviors; the ego-vs-data separation.

**Teaching**

A review comment is a smoke detector, not a judge — it says something tripped, not that you're a bad cook. The sting you feel when your code is questioned is a real, biological threat-detection response (your brain doesn't cleanly distinguish "a colleague flagged a missing null check" from "the group is questioning my standing"), which is why the first draft of your response is usually generated by threat-detection, not engineering judgment — and often shouldn't be sent.

The single most useful mechanical habit: **read every comment before responding to any of them.** Reviews have shape — five nits, one real structural concern, a genuinely positive note — and reacting to the first sting means you respond to bark instead of the forest, missing context that might reframe the whole thing (including gratitude, which is a much better state to answer from than defensiveness). Assume good intent by default: curtness in review comments is overwhelmingly haste, not contempt.

Sort every comment into one of **three piles** before acting: **act-on** (a real catch — fix it cleanly, and *actually* thank the reviewer when it mattered, not performed politeness); **push back with reasons** (the reviewer is wrong or missing context — this is not defensiveness, it's the responsible move, because shipping code you believe is broken to avoid an argument is its own failure; state your reason, not your feeling); **clarify** (you genuinely don't understand — ask, rather than guessing the least or most threatening interpretation and arguing against your own guess). The trap on pile 2: your gut's first instinct after a sting is almost always "the reviewer is wrong" — steelman their position before you commit to push-back; if the steelman reveals a point, you've migrated to pile 1.

The mirror-image failure to defensiveness is **capitulation**: changing code you believe is wrong just to end the conversation, because the reviewer is senior or persistence feels easier than a hard conversation. Capitulation ships code nobody believes in and quietly resents; the test for whether to push back isn't confidence or seniority, it's whether you have an articulable *reason* — if you do, you're obligated to say so.

Observable behaviors that mark a graceful receiver: no **performative agreement** ("great point!" you don't mean trains reviewers to distrust your responses); don't relitigate settled team decisions inside a review thread; don't let a thirty-second fix balloon into a three-day standoff over being right; ask when unclear instead of guessing and arguing past each other; and genuinely thank reviewers for real catches.

The one separation that resolves most defensive reactions before they become responses: **"is this suggestion correct?"** is an engineering question with an answer that doesn't care about your feelings. **"Do I want to admit I was wrong?"** is an ego question, completely irrelevant to software quality. Defensiveness is what happens when your brain substitutes the second question for the first. Catching that substitution — "am I thinking about the code right now, or my standing?" — is the entire skill.

**Prove it:** Take a real review you received (or a hard one) and write your dispositions: for each comment, mark act-on / push-back-with-reasons / clarify, draft the actual response you'd post for one of each, and identify one place where your first instinct was defensive and what you'd write instead.

---

## Level 7 — Reviewing for Security, Edge Cases, and Failure Modes

**Capability:** You bring a targeted adversarial lens to changes that touch real risk — asking not "does it work" but "how does it break, and who gets hurt" — without turning every diff into a security audit.

**Cluster:** trust boundaries; the security risk families (injection, missing authorization, leaked secrets, sensitive data exposure, unbounded input); data-flow tracing; the failure-mode eye (partial writes, non-idempotent retries, unbounded input, races, dependency timeouts); targeting vs. paranoia; blast radius; edges the author tested past.

**Teaching**

Correctness review asks "does it work?" This level asks "how does it break, and who gets hurt?" — and it requires deliberately wearing the hat the author cannot wear while designing: the attacker, the automated scanner, the unlucky 3am on-call engineer.

Most vulnerabilities are born at a **trust boundary** — the line where data crosses from a domain you control to one you don't: a new API endpoint accepting user input, a query or file operation incorporating user-supplied values, a change to authorization logic, a background job processing input assembled earlier. If a diff touches none of these, keep the pass brief; if it touches one, it earns full attention.

The recognizable **risk families**: **injection** (untrusted input assembled into a query, shell command, template, or path without escaping or parameterization — the tell is any string built from parts where one part came from outside); **missing authorization** (the endpoint checks *who you are* but not *whether you're allowed to touch this specific resource* — authentication and authorization are different checks, and codebases frequently do the first while forgetting the second); **leaked secrets** (a key/token/password about to enter git history, where it's compromised forever even if later deleted); **sensitive data logged or returned** where it shouldn't be (a debug log capturing a full request body captures passwords from login requests); and **missing input validation** (no bound on size/length/depth, opening the door to resource exhaustion).

The practical technique is **data-flow tracing**: pick up untrusted data at its entry point and follow it forward. Is it validated at entry, or only assumed valid deeper in? Parameterized or concatenated before a query? Does it get "trusted" once it's in the database, without re-validation on the way back out? Where does it end up — a log, a response, a queue?

The **failure-mode eye** covers scenarios that aren't attacks at all, just the world behaving the way it does: **half-completed writes** leaving inconsistent state (fails after the first of two writes — is the state recoverable?); **non-idempotent operations on retry paths** (a network timeout triggers a client retry — does the server double-charge, double-send, double-create?); **unbounded input** exhausting memory or time (no ceiling on list length, file size, nesting depth); **race conditions** on shared state (check-then-act patterns where two concurrent callers both pass the check); and **dependency timeouts** with no bound, hanging the whole request pool.

The mark of skill here is **targeting, not paranoia**: applying this full pass uniformly to every diff — a copy tweak and a payment path alike — is noise, not rigor, and it makes you the bottleneck. Scan in the first thirty seconds for trust-boundary surface area; reserve the adversarial checklist for what earns it.

Once you've found something, assess **blast radius** explicitly along four dimensions: scope (all users or a subset?), exploitability (deliberately probed, or accidentally stumbled into?), reversibility (can you undo the damage, or is data corrupted / a secret compromised?), and surface (public vs. internal). Blast radius drives severity — a high-blast-radius issue is a blocker; a low one might be a suggestion or ticket.

Finally, probe the **edges the author tested past** — they wrote the test for the case they were thinking about. Check the empty and single-element collection, the boundary value and one-past-it, Unicode and special characters in text fields, the timezone/DST boundary in date arithmetic, and concurrent access (almost never simulated in unit tests).

**Prove it:** Review a change that touches a trust boundary or external input and produce a focused security/failure-mode pass: name the specific risks you checked for, the edge cases you probed beyond the author's tests, and an explicit blast-radius assessment of the worst comment you raised.

---

## Level 8 — Async Review Etiquette and Keeping Work Moving

**Capability:** You run review as a fast relay across time zones and interruptions — clear verdicts, batched responses, explicit handoffs — and you know when to abandon text for a call.

**Cluster:** reviewer duties (predictable response window, full pass not dribbled comments, unambiguous verdict, unblock before extending); author duties (batch responses, resolve threads, explicit re-request, point at the delta); the escalation signal and outcome writeback; dependency on level 2.

**Teaching**

Async review is a relay race: the PR is the baton, and every handoff — request, comment, response, re-request — is a place it can be fumbled. The fumbles are rarely dramatic: a reviewer who reads three files today and three tomorrow; an author who replies comment-by-comment in real time so the reviewer never sees a clean state to re-review; a thread going four rounds because the disagreement is really a design judgment that text can't resolve; a review that leaves substantive comments with no stated verdict, so the author guesses whether they can merge. None of this is malicious — it's the natural entropy of latency by design, and every extra round-trip costs a full context-switch on both sides, on top of two days of unshipped value sitting behind a stalled queue.

**Reviewer duties**: respond within a **predictable, agreed window** (not necessarily fast — predictable, so authors can plan around it); do a **full pass then post** rather than dribbling comments across days (the exception: a fundamental blocker found in the first ten minutes that makes the rest moot); **state the verdict unambiguously** — approve, request changes, or comment, chosen deliberately, never left blank, because a silent or ambiguous verdict is a silent block that the author discovers only after merging into a surprise; and **unblock before extending** — a teammate's finished PR sitting in your queue is worth more to the team than your own half-started feature, so clear the queue before opening a new branch.

**Author duties**: **batch your responses** — read the whole review, then respond to everything together, because comment-by-comment real-time replies notify the reviewer repeatedly for no benefit and miss patterns visible only across the full set; **resolve threads** you've addressed so the reviewer's return trip shows exactly what's still live; **re-request review explicitly** — this is the most commonly skipped step and the single biggest cause of "we were both waiting on each other without knowing it," because a silent push of new commits reads to the reviewer as "still working," not "your turn"; and **point at the delta**, not the whole diff — a thirty-second note on what moved saves the reviewer minutes of archaeology.

The meta-skill is recognizing **when async has failed**: if a single thread has gone three-plus round-trips without convergence, or the disagreement is a design judgment needing interactive reasoning, the ceiling of text has been hit. The fix is a short call (fifteen minutes, time-boxed), and — the step most people skip — **writing the outcome back into the PR thread afterward**, so the decision is recorded rather than living only in two people's memories that will later diverge.

Everything in this level assumes level 2's discipline: async etiquette is a force multiplier on a well-scoped, well-described PR, and damage control at best on an 800-line undescribed one. If every etiquette rule is failing, the fix is upstream — smaller PRs, better descriptions, real self-review — not more process on top of an unreasonable ask.

**Prove it:** Document your async review loop on a real PR: as reviewer, a single full-pass review with an explicit verdict and a stated response-time expectation; as author, batched responses with resolved threads and an explicit re-request; and one case where you escalate a stalled thread to a call and write the outcome back.

---

## Level 9 — Shaping Reviewable Work Before the First Line

**Capability:** You design how a body of work will be reviewed *before you write it*, because the most reviewable PR is the one planned to be small, not cleaned up afterward.

**Cluster:** the cognitive economics of review; decomposing into independently-shippable slices (schema before behavior, add before remove, scaffolding before behavior, feature flags as slice boundaries); separating mechanical from behavioral changes; the design PR / RFC as a pre-commitment tool; commit history as communication; making review the path of least resistance.

**Teaching**

Reviewability is decided before any code exists. Review is an act of mental simulation — the reviewer builds a model of the system before and after your change — and the cost of that simulation scales with the surface area of the diff, not just its line count. This is a hard constraint of working memory, not a character flaw in reviewers; defect-detection rate per line reviewed drops as diff size grows. Treating "cheap to review" as a design goal, not an afterthought courtesy, is what separates expert authorship.

The central move is **decomposing a feature into a sequence of independently-shippable slices** — each mergeable on its own, without breaking production, without requiring the next slice to follow immediately. Think about the end state first, then work backward. Recurring patterns: **schema before behavior** (a migration or new field can ship with zero behavior change — the system just doesn't use it yet); **add before remove** (when replacing one implementation with another, both can exist briefly, then you switch traffic, then remove the old one — three small reviewable PRs instead of one large risky one); **scaffolding before behavior** (infrastructure with no behavior yet, so the next PR is small because the structure is already approved); and **feature flagging as a slice boundary** (the flag, the code behind it, and flipping it, as three separate reviewable moments). Each slice should have one job describable in one sentence — if you can't, it probably has more than one job.

A second-order benefit: when a reviewer sees each slice alone, their approval means something specific; when slices are merged together, voicing doubt about one part feels like blocking the whole thing. Each merged slice also becomes a bisection checkpoint if something breaks in production.

Separately, split **mechanical changes from behavioral ones**. A mechanical change (rename, move, reformat, codemod) doesn't change semantics — the reviewer just verifies the transformation was applied consistently. Mixing mechanical noise with a behavioral change creates a hidden trust problem: the reviewer either reads every mechanical line in full (unsustainable) or skims it (and the behavioral change hides inside the noise they skimmed past). Any mechanical change touching more than a handful of files earns its own PR, explicitly labeled — building trust in "mechanical PR" as a category the reviewer can process fast.

Before any of this, ask whether the *approach itself* needs upfront agreement. The worst review outcome is a correct, well-tested, beautifully-described PR the reviewer fundamentally disagrees with the direction of — after the work is sunk. The remedy: a **design PR** (a thin, uncompiled sketch of the interface or data model that costs a reviewer thirty minutes instead of four hours) or, for bigger architectural decisions affecting multiple teams, an **RFC** (a structured document of problem/constraints/proposed solution/alternatives, circulated before code exists). The test for whether you need one: is this a **one-way door** — would disagreement after building require throwing away significant work?

Within each PR, treat **commit history as a communication medium** — not a junk drawer of "wip"/"fix"/"fix2" but a narrative where each commit is buildable, testable, and named with intent, useful to a future engineer or a 2am on-call debugger reconstructing why the code looks the way it does.

Every technique here serves one unifying goal: make **thorough review the path of least resistance** for your reviewer. Rubber-stamping isn't a reviewer failure, it's the rational response to an unreasonable ask — so if you want real review, you make it cheaper than a careless skim, by doing the decomposition work yourself, upfront.

**Prove it:** Take a multi-day feature and produce a review plan before writing it: the decomposition into a sequence of independently-shippable PRs (with each one's single job), which mechanical changes you'll split out, and whether/what early design PR or RFC you'd send to lock the approach — with one sentence on how this lowers the reviewer's cost.

---

## Level 10 — Building a Review Culture That Scales

**Capability:** You stop optimizing your own reviews and shape the system so everyone's reviews get better — quality, speed, and learning rising together instead of trading off.

**Cluster:** written review norms (merge criteria, severity convention, response-time expectations, heavy-vs-light criteria, ownership rules); automation that deletes friction (formatters, linters, CI gates, CODEOWNERS); modeling graceful receiving as the senior; mentoring reviewers up the ladder; structural pathologies (bottleneck, stalled PRs, rubber-stamping); the business case against metric gaming.

**Teaching**

A busy intersection can run on one skilled traffic director — until they go home, or a new driver arrives who's never seen their hand signals, or two experienced drivers disagree with no rule to consult. Review culture that lives only in senior heads is that intersection: it works for the team of two or eight where the seniors are in every thread, and it silently collapses as the team grows, a senior leaves, or new hires arrive with no document to learn from. The fix at scale is traffic lights, not a better traffic cop: **written norms** that turn a hundred individual judgment calls into a shared, learnable standard.

The norms document (short — existence matters more than length) should cover: **merge criteria** (what must be true — CI green, N approvals, extra sign-off for sensitive paths); the **severity convention** from level 4, written down so "blocker" means the same thing from every reviewer; **response-time expectations** from level 8, stated in hours, not "soon"; **heavy vs. light review criteria** (what earns the full adversarial pass from level 7 versus a quick sanity check); and **ownership rules** (who must approve changes to auth, payments, infra — otherwise informal knowledge only seniors hold).

Alongside norms, delete whole categories of friction with **automation**: every review comment a machine could have made is a tax on the team's scarcest resource, attention. **Auto-formatters** eliminate the entire style-comment category. **Linters enforced in CI** catch naming, complexity, deprecated APIs — freeing reviewers to focus on what machines can't check. **CI gates** are the non-negotiable baseline: no one should be able to approve code that doesn't build or pass tests, because an approval on red CI is a meaningless, confusing signal. **CODEOWNERS** automates reviewer assignment so the right experts land on the right changes without an author needing to know the org's social graph.

The deeper, human work is **modeling**: juniors calibrate their own defensiveness off the most senior person in the room, almost entirely unconsciously. A senior who visibly bristles at pushback teaches that defensiveness signals confidence; a senior who visibly says "you're right, I didn't think about that path" teaches that updating on evidence is professional integrity, not weakness. This costs nothing except genuine humility on your own PRs and has an enormous return.

**Mentoring reviewers up the ladder** means reviewing the reviews, not just the code: when a junior's feedback is all nits and no design thinking, ask "what did you think about the fact that this function now does three things?" rather than lecturing — the goal is shifting reviewers from what's easy to see toward what actually matters, and it's one of the highest-leverage uses of senior time.

Watch for three **structural pathologies**: the **single-reviewer bottleneck** (one person becomes the de facto required approver for everything, and either burns out or starts rubber-stamping to keep up — fixed by multiple CODEOWNERS and explicitly telling other engineers "you're qualified to approve this without me"); **PRs sitting for days** (diagnose whether the delay is in first response, author follow-up, or re-review — each has a different fix); and **rubber-stamp approvals**, the most dangerous because they're invisible — a 20-line PR approved in under a minute with zero comments either means the code was remarkably clean or review has quietly stopped happening.

Finally, the **business case**: when a deadline-pressured stakeholder asks "can we just skip review," the weak answer is "quality matters." The strong answer reframes review as risk mitigation proportional to blast radius — "can we afford to skip it on *this specific change*, given what it touches" — with your written heavy/light criteria as the thing you point to instead of your own judgment in the moment. Measure the system by whether **good code merges fast and bad code gets caught**, never by approval speed or comment counts alone — both are trivially gameable (rubber-stamping games speed; nit-inflation games comment counts) in ways that make the underlying system worse while the metric looks fine.

**Prove it:** Author a one-page review standard for a real or hypothetical team: the written norms, the automation that removes friction, a note on how you'll model graceful receiving as a senior, and a short defense of review time's cost against a deadline-pressured objection.

---

## Glossary

- **Abstraction** — A simplification hiding implementation behind a stable interface. Good abstractions compress complexity; premature or leaky ones add cognitive load without payoff.
- **Approval** — A reviewer's explicit signal that a PR is ready to merge, carrying an implicit commitment that they actually read and understood it.
- **Asynchronous review** — A review workflow where author and reviewer are not online simultaneously; demands extra care with completeness, tone, and explicit verdicts.
- **Authorization vs. authentication** — Authentication answers "who are you?"; authorization answers "what are you allowed to do?" Security review must probe both.
- **Base** — The branch a PR is merging into.
- **Blast radius** — How many users/services/records are affected if a change contains a bug; drives review depth and comment severity.
- **Blameless culture** — Post-mortems and reviews focused on systems, not personal fault, making honest review possible.
- **Blocker** — A comment that must be resolved before merge, always with a stated reason.
- **CI gate** — An automated build/test/lint check that must pass before merge, making "it runs and passes" a precondition rather than a manual judgment call.
- **Calibration** — The team process of aligning on what's a blocker vs. suggestion vs. nit, and how much design scrutiny fits which stage.
- **Capitulation** — Changing code to match feedback you believe is wrong, to end the conversation rather than because you were persuaded.
- **CODEOWNERS** — A file mapping paths to owning reviewers; automates reviewer assignment.
- **Cohesion** — How focused a module/function is on a single responsibility.
- **Comment-only review** — A verdict that leaves feedback without approving or blocking; useful for light input, risky when it avoids committing to a verdict.
- **Commit history as communication** — Writing commit messages that explain why, not just what, so future readers don't need the original ticket.
- **Conventional comment prefix** — A label (`nit:`, `blocker:`, etc.) prepended to a comment so its weight is unambiguous.
- **Correctness** — Whether code does what it's supposed to, handles errors appropriately, and fulfills its stated contract. The first lens of review.
- **Coupling** — How much one module depends on another's internals; necessary coupling is fine, incidental coupling is a design smell.
- **Data flow** — The path data takes through a system; tracing it surfaces unvalidated input reaching sensitive operations.
- **Decomposition** — Breaking a large change into smaller, independently reviewable/shippable pieces.
- **Defensiveness** — Treating review comments as personal attacks rather than information; the primary social failure mode on the receiving end.
- **Delta** — The set of changes a PR introduces relative to base; what reviewers actually read.
- **Description** — The PR's textual body explaining problem/approach/left-out/context — everything the diff can't show on its own.
- **Design PR** — A PR with little or no production code, proposing an architecture/interface for review before implementation is sunk.
- **Design review** — Review above the correctness line: layering, naming, coupling, abstraction, permanence.
- **Disposition** — What an author does with a comment: fix, decline-with-reason, clarify, or defer.
- **Draft PR** — A PR explicitly marked not-ready, preventing premature review requests.
- **DST / timezone boundary** — A clock-offset shift that's a classic source of date/time edge-case bugs.
- **Edge case** — An input or state at the boundary of normal operation (empty, null, max, concurrent) where code is most likely to break.
- **Ego vs. data** — Defending a choice because you wrote it (ego) vs. because you have a reasoned argument (data); good culture trains arguing from the latter.
- **Error path** — Code branches executed on failure; frequently under-tested and under-reviewed, yet where systems fail visibly in production.
- **Escalation** — Moving a stalled disagreement to a synchronous channel, then writing the outcome back to the thread.
- **Fail-safe vs. fail-open** — A system that denies access on error (fail-safe/closed) vs. one that continues (fail-open); security checks should default fail-safe.
- **Follow-up ticket** — A tracked issue capturing valid-but-out-of-scope feedback so it isn't lost.
- **Gate** — A required check, automated or human, a PR must pass before merging.
- **Good faith / assume good intent** — The default assumption that comments and choices are honest, not malicious or lazy.
- **Happy path** — The execution path assuming everything goes right; necessary but insufficient to review.
- **Heavy vs. light review** — Review depth calibrated to risk, complexity, and reversibility.
- **Hunk** — A contiguous block of changed lines in a diff; hunk order is not execution order.
- **Idempotence** — An operation producing the same result whether run once or many times; critical on retried write paths.
- **Independently-shippable** — A PR that can merge and deploy without depending on another in-flight PR to be safe.
- **Injection** — Untrusted input interpreted as a command/query because data and instructions weren't separated.
- **Layering** — Organizing code so each level only talks to adjacent levels; layering violations are a common design finding.
- **Linter / formatter** — Automated tools enforcing style/mistakes, removing an entire category of comment from human review.
- **LGTM** — "Looks Good To Me"; fine when earned by a genuine read, a quiet lie as a reflexive rubber stamp.
- **Mechanical vs. behavioral change** — A mechanical change alters form without changing behavior (rename, reformat); a behavioral change alters what code does. Mixing them hides signal in noise.
- **Mentoring** — Using review as deliberate teaching, explaining the why, not just flagging the what.
- **Metric gaming** — Optimizing a measurable proxy (review count, comment volume) at the expense of the real goal it was meant to represent.
- **Nit** — A minor, non-blocking style/naming preference the author is free to take or leave.
- **Non-blocking** — A comment worth considering but that doesn't prevent merge.
- **Off-by-one** — A boundary error: one too many/few iterations, wrong comparison operator, wrong index base.
- **One-way vs. two-way door** — A hard-to-reverse decision (schema, public API, wire format) vs. an easily reversed one; one-way doors earn more upfront scrutiny.
- **Path of least resistance** — The default behavior when not actively choosing otherwise; expert authors make thorough review the easy default.
- **Performative agreement** — Saying "you're right" without meaning it, to end a conversation; erodes trust over time.
- **Premature abstraction** — An interface generalized before two concrete cases justify it; expensive to walk back.
- **Pull request** — A proposal to merge a branch into a base branch, bundled with description, diff, and review thread.
- **Push back** — Substantive, reasoned disagreement with a comment; healthy, distinct from defensiveness.
- **Question** — A genuine request for clarification, not a disguised blocker.
- **Race condition** — A bug where correctness depends on the timing/interleaving of concurrent operations.
- **Re-request** — An author's explicit signal that feedback has been addressed and another look is wanted.
- **Relitigate** — Reopening an already-settled debate without new information.
- **Resolve thread** — Marking a comment thread complete so the reviewer sees what's still open.
- **Resource leak** — Failing to release a held resource (file handle, connection, lock) especially on an error path.
- **Reviewable PR** — A PR shaped for easy review: one scope, a clear description, self-reviewed, manageable size.
- **Review bottleneck** — PRs queuing faster than they're reviewed, often from too few reviewers or oversized PRs.
- **Review norms / standard** — Written team agreements on blockers, response times, approvals required, escalation.
- **Request changes** — A formal verdict blocking merge until the reviewer approves again; should always carry at least one blocker comment.
- **Reversible decision** — A choice changeable later at low cost; warrants lighter scrutiny than a one-way door.
- **RFC** — A document circulated before/during implementation to collect structured feedback on a design, ahead of building it.
- **Round-trip** — One cycle of feedback → response → re-check; every ambiguous or incomplete cycle adds async lag.
- **Rubber stamp** — An approval given without a genuine read.
- **Scope** — The set of changes a PR is intended to contain; the review contract.
- **Scope creep** — Changes slipping beyond a PR's or a review's stated purpose.
- **Secret / credential** — A sensitive value that must never appear in source, history, or descriptions; compromised the instant it's committed.
- **Self-review** — The author's own pass over their diff, in the reviewer's tool, before requesting review.
- **Severity** — The weight of a comment: nit → question → suggestion → blocker.
- **Shared ownership** — The norm that everyone who approves shares responsibility for what merges.
- **Signpost** — A note guiding reviewers to where to start and what to focus on.
- **Stacked / chained PRs** — A series of PRs each building on the last, enabling large features to ship in reviewable slices.
- **Suggestion** — A proposed improvement, non-blocking by default.
- **Test coverage vs. test efficacy** — Coverage measures what a test executes; efficacy measures whether it would actually fail on wrong code.
- **Ticket / issue link** — A reference connecting the PR's "what" to the tracked "why."
- **Time zone** — Regional clock offset; a persistent source of subtle date/time bugs and of async-review latency.
- **Trust boundary** — Where data crosses from a more-trusted context to a less-trusted one (or back); every crossing needs validated input and checked permissions.
- **Unbounded input** — Input with no enforced maximum size/length/depth, risking resource exhaustion.
- **Verdict** — A reviewer's explicit conclusion: approve, request changes, or comment-only.
