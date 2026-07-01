# Code Review — Both Sides: Giving and Receiving Review That Ships Better Software — Dictionary

Every term used across the ten lessons, defined in plain English — a single reference to bookmark when a word from the ladder stops you cold.

---

- **Abstraction**: A simplification that hides implementation details behind a stable interface, so callers don't need to know how something works, only what it does. Good abstractions compress complexity; premature or leaky abstractions add cognitive load without payoff.

- **Approval**: A reviewer's explicit signal that a pull request is ready to merge as-is, carrying the implicit commitment that the reviewer has actually read and understood the change. An approval given without a genuine read — a rubber stamp — transfers responsibility without the scrutiny that makes that transfer meaningful.

- **Asynchronous review**: A review workflow where author and reviewer are not online at the same time; comments, responses, and verdicts are exchanged across time gaps. Async is the default in distributed teams and demands extra care with completeness, tone, and explicit verdicts to avoid long lag cycles.

- **Authorization vs authentication**: Authentication answers "who are you?" — verifying identity via a credential. Authorization answers "what are you allowed to do?" — checking permissions after identity is established. A security-focused reviewer probes both: authenticated users can still attempt actions they aren't authorized for.

- **Base**: The branch or commit a pull request is merging into, representing the current state of the codebase before the change is applied. Reviewers read the diff relative to the base; authors rebase onto the base to stay current and reduce merge conflicts.

- **Blast radius**: The scope of damage if a change contains a bug or causes a failure — how many users, services, or data records are affected. High blast radius justifies heavier review; a change that only touches an internal admin endpoint has a much smaller blast radius than one that rewrites the payment flow.

- **Blameless culture**: A team norm where post-mortems and code reviews focus on systems, processes, and code — not on assigning personal fault. Blameless culture makes honest review possible: authors share context freely, reviewers name real problems directly, and neither party treats a found defect as an indictment.

- **Blocker**: A review comment that must be resolved before the pull request can safely merge — typically a correctness defect, security flaw, broken contract, or violation of a hard team standard. Blockers are distinguished from suggestions and nits by carrying an explicit statement of why they stop the merge.

- **CI gate**: An automated check — build, test suite, linter, security scanner — that must pass before a PR is allowed to merge. CI gates remove low-value reviewer work (formatting, obvious broken builds) and make the baseline of "it runs and tests pass" a precondition, not a manual question.

- **Calibration**: The ongoing team process of aligning on what counts as a blocker versus a suggestion versus a nit, and how much design scrutiny is appropriate at which stages. Without calibration, reviewers apply different standards, authors get inconsistent feedback, and review becomes unpredictable.

- **Capitulation**: Changing code not because a reviewer's argument convinced you, but because the social pressure to end the thread was easier than defending your position. Capitulation pollutes the codebase with changes nobody actually believes in and teaches reviewers that persistence beats reasoning.

- **CODEOWNERS**: A file (typically `.github/CODEOWNERS` or equivalent) that maps file paths to the team members or groups responsible for reviewing changes to those paths. CODEOWNERS automates reviewer assignment and makes ownership explicit, reducing "nobody reviewed this" gaps.

- **Cohesion**: The degree to which the code inside a module, class, or function is focused on a single, well-defined responsibility. High cohesion means every piece belongs there; low cohesion means the unit does too many unrelated things and is harder to understand, test, and change.

- **Comment-only review**: A review verdict where the reviewer leaves feedback without approving or requesting changes — useful for light questions or context-sharing, but overused as a way to avoid committing to a verdict. Comment-only reviews can stall PRs by leaving the author unsure whether they need to act.

- **Commit history as communication**: The practice of writing commit messages that explain why a change was made, not just what changed — so that future readers can understand the reasoning without hunting down the original ticket. A clean, descriptive commit history is a form of documentation that survives long after the PR is merged.

- **Conventional comment prefix**: A labeling convention — typically `nit:`, `suggestion:`, `question:`, `blocker:` prepended to review comments — that tells the author immediately what weight the comment carries and what response is expected. Prefixes eliminate the guessing game of "is this something I must fix or just something the reviewer mentioned?"

- **Correctness**: Whether the code does what it is supposed to do — produces the right output for the right inputs, handles errors appropriately, and fulfills the contract stated in the PR description. Correctness is the first lens of review; design and style are secondary to a change that is simply wrong.

- **Coupling**: The degree to which one module, class, or function depends on the internals of another. Tight coupling means a change in one place forces changes in many others; loose coupling means components can evolve independently. High coupling is a common design concern surfaced in review.

- **Data flow**: The path data takes through a system — from input, through transformations and storage, to output. Tracing data flow in review helps catch issues like unvalidated input reaching a sensitive operation, or a value being mutated in a place that silently affects a distant caller.

- **Decomposition**: Breaking a large change, feature, or problem into smaller, independently-understandable and ideally independently-shippable pieces. Good decomposition makes each PR reviewable in a single sitting and reduces the risk that a reviewer misses something because the diff is overwhelming.

- **Defensiveness**: An author's emotional or behavioral resistance to review feedback — interpreting comments as personal attacks, arguing against every suggestion, or shutting down discussion. Defensiveness is the primary social failure mode on the receiving end of review and the trait most corrosive to a healthy review culture.

- **Delta**: The set of changes a pull request introduces relative to the base — what is added, removed, or modified. Reviewers read the delta, not the entire codebase; authors shape the delta to be as easy to read as possible.

- **Description**: The textual body of a pull request that explains the problem being solved, the approach taken, what was intentionally left out, and any context a reviewer needs that isn't obvious from the code. A good description lets a reviewer understand the "why" before they look at a single line of diff.

- **Design PR**: A pull request that contains little or no production code change and instead proposes a design — an architecture doc, interface sketch, or data model — as a concrete artifact for reviewers to comment on. Design PRs front-load alignment before implementation work is sunk.

- **Design review**: Review focused above the line of individual implementation choices — on structure, layering, naming, contracts between components, and long-term maintainability — as opposed to correctness or style. Design review asks "is this the right shape?" rather than "is this correct?"

- **Disposition**: What an author does with each review comment — fix it, decline it with reasoning, ask for clarification, or defer it to a follow-up ticket. Every comment deserves an explicit disposition; silently ignoring a comment leaves the reviewer uncertain whether it was read.

- **Draft PR**: A pull request explicitly marked as not ready for review — used to share early work, trigger CI, or get informal early eyes without requesting a formal review pass. Draft status signals to reviewers that a full read is premature and prevents premature approvals.

- **DST / timezone boundary**: A shift in clock offset between two time zones due to daylight saving time, which can cause calendar misalignments and is a classic off-by-one-hour edge case in date/time code. Reviewers of time-sensitive code probe whether DST transitions, UTC offsets, and timezone-aware vs naive datetimes are handled correctly.

- **Edge case**: An input or state at the boundary of normal operation — empty collections, null values, maximum sizes, negative numbers, concurrent access — where code is most likely to behave incorrectly. Systematic edge-case review goes beyond the happy path to ask "what if the input is the worst legal thing it could be?"

- **Ego vs data**: The distinction between defending a code choice because you wrote it (ego) versus defending it because you have a reasoned argument for why it is better (data). Good review culture trains both authors and reviewers to argue from data and update on evidence rather than on status or seniority.

- **Error path**: The code branches that execute when something goes wrong — a network failure, a missing record, an invalid input. Error paths are frequently undertested and under-reviewed, yet they are where systems fail visibly in production; reviewers give them explicit attention.

- **Escalation**: Moving a stalled or unresolvable review disagreement to a higher-bandwidth channel — a synchronous call, a team discussion, or a senior decision-maker — and then writing the outcome back to the PR thread. Escalation is a tool for unblocking, not a punishment; the goal is a decision, not a verdict on who was right.

- **Fail-safe vs fail-open**: A system is fail-safe (also called fail-closed) if it denies access or stops operating when something goes wrong; it is fail-open if it allows access or continues when an error occurs. Security-focused reviewers check that auth, permission, and safety checks default to fail-safe so a bug doesn't accidentally grant access.

- **Follow-up ticket**: A tracked issue created to capture review feedback that is valid but out of scope for the current PR, deferring the work without losing it. Follow-up tickets let reviews land without being held hostage to every improvement, while ensuring improvements are not simply forgotten.

- **Gate**: A required check — automated or human — that a PR must pass before it can merge. Gates define the merge bar; the set of gates a team uses reflects what it considers non-negotiable.

- **Good faith / assume good intent**: The default assumption that a reviewer's comment is an honest attempt to improve the code, or that an author's choice was reasonable given what they knew — not malicious, lazy, or personal. Assuming good intent is the social precondition for productive review; losing it turns every comment into a confrontation.

- **Happy path**: The execution path through code that assumes everything goes right — valid inputs, successful network calls, records that exist. Happy path review is necessary but insufficient; correctness requires probing the unhappy paths too.

- **Heavy vs light review**: A spectrum of review depth calibrated to risk, complexity, and reversibility. A heavy review involves tracing data flow, probing security, and scrutinizing design; a light review checks correctness, obvious mistakes, and style. Applying heavy review to every change is a bottleneck; applying light review to high-risk changes is negligence.

- **Hunk**: A contiguous block of changed lines in a diff, typically displayed with a few lines of context above and below. Reviewers read hunk by hunk; authors structure commits so each hunk is self-explanatory rather than requiring the reader to mentally reassemble scattered changes.

- **Idempotence**: The property of an operation that produces the same result whether it is executed once or many times. Reviewers probe for idempotence in retried operations, queue consumers, and API handlers — a non-idempotent retry can double-charge a customer or duplicate a record.

- **Independently-shippable**: A PR that can be merged and deployed without depending on another in-flight PR to make it safe or correct. Independently-shippable decomposition is the gold standard for stacked PRs; it means each piece adds value or at least does no harm on its own.

- **Injection**: A class of security vulnerabilities where untrusted input is interpreted as a command or query — SQL injection, shell injection, template injection — because the code fails to separate data from instructions. Reviewers check that user-supplied values are parameterized, escaped, or sanitized before being composed into commands.

- **Layering**: The architectural principle that components at one level of abstraction should only communicate with adjacent layers, not reach across multiple levels. Layering violations — a controller directly querying the database, a utility module importing from the application layer — are a common design review finding.

- **Linter / formatter**: Automated tools that enforce style, detect common mistakes, or canonicalize code formatting without human review. Delegating formatting to a linter/formatter removes an entire class of nit-level comments from human review, freeing reviewer attention for meaning rather than whitespace.

- **LGTM**: "Looks Good To Me" — a shorthand approval. When earned after a genuine read it is fine; as a reflexive rubber stamp it is a quiet lie that trades short-term friction reduction for long-term quality and safety.

- **Mechanical vs behavioral change**: A mechanical change alters the form of code without changing what it does — a rename, a reformat, a variable extraction. A behavioral change alters what the code does. Mixing them in a single PR makes it hard to verify correctness because the reviewer cannot tell signal from noise.

- **Mentoring**: Using review as a deliberate teaching opportunity — explaining the "why" behind a comment, pointing to documentation, or framing a nit as a learning moment rather than a demand. Mentoring in review compounds skill across the team over time.

- **Metric gaming**: Optimizing for a measurable proxy of review health — review count, time-to-merge, comment volume — in a way that satisfies the number without producing the underlying value. Teams that measure "reviews per engineer" without measuring quality get fast rubber stamps; teams that measure "comments per PR" get nitpicking.

- **Nit**: Short for "nitpick" — a comment about a minor style, naming, or formatting preference that has no material impact on correctness, safety, or maintainability. Nits should be labeled as such so the author knows they are free to take or leave them without blocking the merge.

- **Non-blocking**: A comment that the author should consider but that does not prevent merging — suggestions, questions, nits, and observations that improve the code if acted on but do not make it wrong or dangerous if deferred. Marking comments as non-blocking gives authors agency and keeps review from becoming a veto machine.

- **Off-by-one**: An error in boundary conditions — iterating one step too many or too few, using `<` where `<=` is correct, indexing from 1 in a 0-based system. Off-by-one errors are among the most common correctness bugs and are easiest to catch by tracing through boundary inputs at review time.

- **One-way vs two-way door**: A decision is a one-way door if it is difficult or costly to reverse — a schema migration, a public API contract, a data format used by downstream clients. Two-way doors can be walked back cheaply. Reviewers apply more scrutiny to one-way doors and are more willing to let two-way doors go without a fight.

- **Path of least resistance**: The default behavior a system or person falls into when not actively choosing otherwise. Expert authors shape their PRs so reviewing and approving is the path of least resistance for their teammates — clear descriptions, small diffs, good tests — rather than creating friction that makes reviewers want to defer or skim.

- **Performative agreement**: Saying "you're right, I'll fix that" in a review thread without actually believing it, to end the conversation and move on. Performative agreement is a form of capitulation that poisons the codebase and erodes trust when the same problem recurs.

- **Premature abstraction**: An abstraction introduced before there is enough evidence that it is the right shape — often generalized for hypothetical future uses that never arrive. Premature abstractions add indirection and complexity without present payoff and are a recurring design review finding.

- **Pull request**: A proposal to merge a branch of changes into a base branch, bundled with a description, diff, and review thread. The pull request is the primary unit of code review in most modern workflows.

- **Push back**: An author's substantive disagreement with a review comment, accompanied by a reasoned argument for why the current code is correct or the suggested change is not warranted. Pushing back is healthy and expected; the distinction from defensiveness is that push back offers reasons while defensiveness offers resistance.

- **Question**: A review comment that asks for clarification rather than requesting a change — "why did you choose X over Y?" or "does this handle the case where Z?" Questions may resolve into nits, blockers, or nothing, but they surface gaps in understanding before a merge buries them.

- **Race condition**: A bug where the correctness of code depends on the relative timing or interleaving of concurrent operations, and a particular ordering produces an incorrect result. Reviewers probe for races in shared mutable state, check-then-act sequences, and non-atomic operations on resources shared across threads or processes.

- **Re-request**: An author's explicit signal to a reviewer that they have addressed the previous round of feedback and are asking for another look. Without an explicit re-request, reviewers often don't know the ball is back in their court and PRs sit idle.

- **Relitigate**: Reopening a design or implementation debate that was already settled — in a previous review, a team decision, or earlier in the same thread — without new information. Relitigating wastes review time and erodes trust; the appropriate response to a settled decision is to accept it or raise new evidence.

- **Resolve thread**: Marking a review comment thread as resolved, signaling that the conversation is complete — typically because the author fixed the issue, explained why it isn't one, or both parties agreed to defer. Resolved threads keep the review interface clean and make it easy to see what still needs attention.

- **Resource leak**: A failure to release a held resource — a file handle, database connection, lock, or allocated memory — after use, typically in an error path that skips the cleanup code. Resource leaks accumulate over time and cause failures that are hard to trace back to their origin.

- **Reviewable PR**: A pull request shaped to make reviewing easy — one logical scope, a clear description, a clean commit history, manageable size, and a self-review pass by the author. Reviewability is a property the author is responsible for creating.

- **Review bottleneck**: A state where PRs queue up faster than they are reviewed, causing work to pile up and authors to wait. Review bottlenecks often stem from too few reviewers, review being treated as lower priority than new work, or PRs being too large to review quickly.

- **Review norms / standard**: The written or well-understood team agreements about how review works — what constitutes a blocker, expected response times, how many approvals are required, when to escalate. Explicit norms reduce inconsistency and make review predictable for everyone on the team.

- **Request changes**: A formal review verdict (in GitHub and similar tools) that blocks merging until the reviewer approves again. Request changes should accompany at least one blocker comment; used without a clear reason it becomes a veto that frustrates authors.

- **Reversible decision**: A choice that can be changed later at low cost — a flag name, an internal algorithm, a local cache policy. Reversible decisions warrant lighter review scrutiny than one-way doors; perfectionism on reversible decisions is a common source of review-as-gate behavior.

- **RFC**: "Request for Comments" — a document circulated before or during implementation to collect structured feedback on a design. RFCs front-load alignment for large or risky changes, making the subsequent implementation review a verification step rather than a surprise.

- **Round-trip**: One cycle of a reviewer leaving feedback, the author responding or updating, and the reviewer checking the result. Every round-trip costs at least one async lag; reducing round-trips by being thorough on the first pass and complete on the response is a primary lever on review speed.

- **Rubber stamp**: An approval given without a genuine read — clicking approve to clear a queue item or avoid conflict. Rubber stamps satisfy the approval count requirement while providing none of the safety, knowledge-sharing, or quality benefit that review exists to deliver.

- **Scope**: The set of changes a PR is intended to contain — the problem it is solving and nothing more. Scope defines the review contract; changes outside the stated scope are scope creep and should be either removed or made explicit.

- **Scope creep**: Changes that slip into a PR beyond its stated scope — a refactor noticed while working, a "while I'm here" improvement, an unrelated bug fix. Scope creep inflates diffs, muddies the review, and makes it harder to trace a change back to a decision.

- **Secret / credential**: A sensitive value — API key, password, token, private key — that must not appear in source code, commit history, or PR descriptions. Reviewers scan for accidentally committed secrets as a standard check; once a secret is in git history it is considered compromised.

- **Self-review**: The author's own pass over their diff before requesting review — reading every line as if they are the reviewer, catching obvious mistakes, improving the description, and confirming the change does what they intend. Self-review is the single highest-leverage action an author can take to improve review efficiency.

- **Severity**: The weight or urgency of a review comment — how much it matters and how it should be handled. The common severity ladder is nit → question → suggestion → blocker, each with different implications for whether the PR can merge.

- **Shared ownership**: The norm that anyone who approves a PR shares responsibility for what it does — not just the author. Shared ownership is the social contract that makes approval meaningful and gives reviewers a genuine stake in the outcome.

- **Signpost**: A comment in the PR description or inline in the diff that guides reviewers through the change — "start here," "this is the core logic," "these are mechanical renames you can skim." Signposts reduce the cognitive overhead of orienting in an unfamiliar diff.

- **Stacked / chained PRs**: A series of PRs where each one builds on the previous, with each branch based on the last rather than on main. Stacking enables large features to be reviewed in manageable slices; it requires discipline to keep each PR independently meaningful and to rebase cleanly when earlier PRs change.

- **Suggestion**: A review comment that proposes an improvement the author should consider but that is not required for correctness or safety — a better name, a cleaner structure, a more readable pattern. Suggestions are non-blocking by default and should be labeled to distinguish them from blockers.

- **Test coverage vs test efficacy**: Coverage measures how many lines or branches the test suite executes; efficacy measures whether the tests would actually catch a bug. A test that executes a code path but makes no assertion has 100% coverage contribution and zero efficacy. Reviewers check both: does the test run the right code, and would it fail if the code were wrong?

- **Ticket / issue link**: A reference from the PR description to the tracked issue or task that requested the change — connecting the "what" of the diff to the "why" of the requirement. Ticket links make PRs searchable by business context and let reviewers understand the constraint the author was solving under.

- **Time zone**: The regional clock offset that determines what a calendar time means in absolute terms. Date/time code is a persistent source of subtle bugs; reviewers of time-handling code probe whether timestamps are stored and compared in a consistent reference (typically UTC) and converted only at display boundaries.

- **Trust boundary**: A point in a system where data or control crosses from a more-trusted context to a less-trusted one, or vice versa — from the internet into the application, from a user into an admin operation, from one service into another. Every trust boundary is a place where input must be validated and permissions must be checked.

- **Unbounded input**: Input — a string, a list, a number — on which no maximum size or value is enforced, leaving the system open to resource exhaustion, denial of service, or allocation failures. Reviewers ask "what happens if this input is ten million characters?" for user-supplied values that lack explicit bounds.

- **Verdict**: A reviewer's explicit conclusion about whether a PR is ready to merge — approve, request changes, or comment-only. A clear verdict tells the author exactly where they stand and what, if anything, is required before the work can ship.
