Occupational Hazards. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/_index.md)
2. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/high-level-lesson.md)
3. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/01-version-control/_index.md)
4. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/02-production-and-deployments/_index.md)
5. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/03-security/_index.md)
6. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/04-code-review-and-collaboration/_index.md)
7. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/05-testing-and-verification/_index.md)
8. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/06-apis-and-system-boundaries/_index.md)
9. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/07-observability-and-on-call/_index.md)
10. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/08-dependencies-and-supply-chain/_index.md)
11. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/09-concurrency-and-distributed-systems/_index.md)
12. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/10-ai-generated-code/_index.md)
13. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/11-data-migrations-and-backfills/_index.md)
14. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/12-local-dev-and-environments/_index.md)
15. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/13-estimation-and-communication/_index.md)
16. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/14-personal-and-career-hazards/_index.md)
17. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/occupational-hazards/15-mental-models-to-internalize/_index.md)


Part 1. Index.

Occupational Hazards, How Not to Blow Up Your Own Codebase.
208 specific, concise process rules for operating as a staff level engineer without stepping on the landmines that quietly end careers, break production, or cost money. The pattern behind every rule: the cost is asymmetric. The careless path works 99 times out of 100; the 100th takes down prod, leaks data, or loses a customer. Staff engineers reflexively default to the safe move, these are those defaults, written down.

The origin of this list (the single file version) is venn/occupational hazards; this collection is the sharpened, built out canonical version, one folder per protection area.

The 15 protection areas.

Total: 208 rules. 🆕 = areas added in this build (AI generated code, data migrations & backfills, local dev & environments, estimation & communication).

How to use this.

Don't memorize it, internalize the reflex: before every action, ask what could go wrong and what it costs if it does. Each area's folder ends in a Pre flight checklist, the scannable version to glance at before a risky operation in that area.

When in doubt:
Ask in a channel before the destructive thing.
Run the read only version first (SELECT before DELETE, before the real run).
Know how to undo what you're about to do before you do it.
Tell someone what you're doing while you're doing it.

Related.
Processes, How to Not Blow Everything Up, the deep 10 rung ladders behind many of these areas (integration reliability, safe change, incident response, backups, migrations, environments).
Engineering Safely Only Engineer, Operational Safety Software Engineering Fundamentals.


Part 2. High Level Lesson.

Occupational Hazards, The Staff Engineer's Process Rules.

This is a mini course on the 208 process rules that separate staff level engineers from everyone else, not algorithms or frameworks, but the reflexive defaults that keep you from quietly ending your own career, taking down production, or leaking a customer database. The organizing insight behind every single rule: the cost is asymmetric. The careless path works 99 times out of 100 and is slightly faster. The 100th time, it takes down prod, leaks data, corrupts the source of truth, or costs a customer, and by then it's too late to be careful. Staff engineers have simply pre committed to the safe move so they never have to make that bet in the moment.

There are 15 protection areas. The first nine are technical (git, deploys, security, review, testing, APIs, observability, dependencies, concurrency). Then AI generated code, data migrations, local/dev environments, and estimation/communication, newer hazard classes that bite just as hard. The last two areas are the meta layer: personal/career hazards (how you burn out or cap your own leverage) and mental models (the handful of reflexes that prevent whole categories of the above at once, before you even name the specific risk).

How to use this lesson: Read straight through once for the map, then treat each area's checklist as something to actually run before you do the risky thing it covers. Ask me to quiz you, drill into any specific rule, or role play a scenario ("I'm about to force push, what do I check?"), that's what the voice back and forth is for.

The 15 areas at a glance.

Universal drill for anything risky: (1) ask in a channel before the destructive thing, (2) run the read only version first (SELECT before DELETE, before the real run), (3) know how to undo it before you do it, (4) narrate what you're doing while you're doing it.
Version Control & Source Code.

Git history is the one ledger the whole team trusts. The cost of doing it right, a feature branch, a dry run flag, a moment's thought before a destructive command, is near zero. The cost of getting it wrong is irreversible: history rewritten under someone else's feet, or a secret that's now permanently in every clone anyone ever pulled.

Branch & history. Never push directly to main, always a feature branch behind branch protection, so the rejection happens at the server, not just by habit. When you must force push, use instead of: lease aborts if anyone has pushed since your last fetch, which is exactly the silent overwrite scenario you're trying to prevent., and / are all destructive by default: run / first, and for clean always dry run with before dropping it, because untracked files disappear permanently the moment you don't. Only rebase branches nobody else has pulled, once shared, merge instead, because rebasing rewrites commit identities everyone else already has copies of. Never amend a pushed commit for the same reason; make a new fixup commit. If you're on a detached HEAD, to check before committing, or the commit becomes unreachable garbage. Long lived branches should merge or rebase from main daily, the conflict surface grows with branch age, not with time worked.

What goes into commits. goes into before the first commit, if a secret ever lands in history, scrubbing it doesn't un expose it to anyone who already pulled or has server access; rotate immediately instead. Binaries and build artifacts belong in Git LFS or an artifact registry, not, which never truly drops objects without a full history rewrite. Pick one policy for generated files, either commit them and enforce regeneration in CI, or gitignore and generate on demand, never mix the two inconsistently. One logical change per commit ( for selective staging) keeps and review tractable; broad / sweeps in debug files, secrets, and swap files an incomplete gitignore missed. Commit messages should explain why, not what, the diff already shows what changed.

Repo hygiene. Bootstrap every repo with a covering OS files, IDE files, build output, and secrets patterns before the first commit. Secrets go in a secrets manager and get injected via environment variables at runtime, never live in source, even as "config."

Prove it (pre flight checklist): before pushing, are you on a feature branch with a protected remote? Before any, confirmed no one else pushed? Before //, ran status and stashed what matters? Before, staged by path/patch and reviewed? Does the commit message explain why? Is in place before the first add? Are all credentials env injected?
Production & Deployments.

A deploy is the moment code meets real traffic and real data. The asymmetry is stark: a five minute shortcut on deploy hygiene can create an hours long outage that's unfolding in front of users while you scramble.

Deploy mechanics. Avoid Friday afternoon and freeze window deploys; if you must ship Friday, on call must be staffed and rollback pre staged. Write the rollback plan, the exact revert SHA, flag flip, or prior image, before you ship, confirm it works in staging, and paste it into the deploy ticket; "we'll figure it out if needed" is not a plan. Stay watching your dashboard (error rate, p99 latency, key business metrics) for at least 15 minutes post deploy with alert thresholds set beforehand, shipping and walking away is how a regression sits undetected. Use a canary or progressive rollout (1% becomes 10% becomes 50% becomes 100%) with automated rollback triggers for risky changes; never go straight to 100% traffic. Irreversible prod operations get a first, capture the output, confirm it matches intent, then execute. All prod changes route through CI/CD or an audited runbook; a manual SSH hotfix needs to be codified in a follow up commit immediately or it becomes permanent undocumented drift. Staging must mirror prod's infra tier, env vars, data shape, and dependency versions, staging drift is a bug, not a convenience.

Database operations. Every DELETE/UPDATE gets a matching SELECT with the same WHERE run first to verify row count, wrapped in a transaction you can ROLLBACK if the numbers look wrong. Profile queries against prod scale data before merging, N+1 patterns pass fine on tiny dev datasets. Enumerate columns explicitly rather than, which silently pulls in new columns later and can break serialization or leak fields you never meant to expose. Set explicit pool timeout/statement timeout and always release connections in finally/context managers, leaked or long held connections starve the pool. Backups you haven't restored are an untested hypothesis, restore to staging on a real schedule, keep them cross account/cross region so a prod account compromise or regional outage doesn't also destroy your recovery path, and enable point in time recovery with a retention window that covers your realistic incident detection lag.

Caching. Define cache invalidation, event driven purge, TTL ceiling, or version keyed keys, at design time, not "we'll figure it out later," which means stale data forever. Guard against thundering herd on cache miss with probabilistic early expiration, a refill mutex, or background refresh, so a cold cache doesn't flood the origin with simultaneous queries.

Prove it: deploy timing checked, rollback plan written and linked, dashboard live before you click deploy, canary configured for risky changes, dry run passed, no SSH drift, staging parity confirmed, SELECT before DELETE done, no N+1/SELECT, pool health checked, backups verified restorable, PITR enabled, cache invalidation and thundering herd mitigation both defined.
Security.

Security failures are silent until catastrophic: doing it right is cheap and routine; doing it wrong leaks every customer's data in one moment you can never undo.

Authn & authz. Treat every endpoint as public from day one and add auth unconditionally, network controls are a second layer, never the first ("nobody knows the URL" is not access control). All permission checks must be server side; the client is attacker controlled, so client side authorization is just UX. The single most common real world flaw: IDOR, fetching a record by ID without asserting before returning or mutating it; never trust that guessing IDs is "hard." Always verify JWT signatures against a fixed allowed algorithm list and reject tokens claiming or an unexpected algorithm. Issue short lived access tokens (≤15 min) with server side revocable refresh tokens, invalidated on logout/password change/privilege change, long lived tokens with no revocation path are a standing liability. Session cookies need, missing any one flag opens XSS theft or CSRF. Rate limit auth endpoints with backoff and lockout. Require MFA on any admin/privileged account, no convenience exceptions, and provision individually named accounts rather than shared admin credentials, which eliminate the audit trail and make rotation impossible without disruption.

Input handling. Use parameterized queries exclusively, never string concatenate user input into SQL. Never pass user input to exec//, command injection follows from touching the shell at all. Resolve file paths with /realpath and assert they stay inside the intended base directory before opening (path traversal). Validate server side fetched user supplied URLs against an explicit host/scheme allowlist and block private IP ranges, this is SSRF prevention. Use auto escaping templating (React JSX, Jinja2 autoescape) and never set innerHTML/dangerouslySetInnerHTML with user data, that's XSS. Disable external entity expansion in XML parsers and use yaml.safe load never yaml.load, unsafe parsing/deserialization of untrusted input is a classic remote code execution vector. CSRF protection needs SameSite cookies plus a server verified token on state changing requests. Validate redirect targets against an allowlist, open redirects hand attackers your domain's credibility. Explicitly allowlist which fields a client may set rather than passing the raw request body to an ORM create/update, that's mass assignment / over posting.

Secrets & infrastructure. All credentials in env vars or a secrets manager, with a pre commit secret scanner (gitleaks, ) catching leaks before push. Scrub sensitive fields from logs and error trackers before they land there. Grant IAM the minimum permissions actually used, audit and remove wildcard actions. Default all storage buckets private, serving user content via pre signed URLs or a CDN proxy. Never pair with. Prod errors should be generic to clients, full traces server side only, with version identifying headers stripped. Run CVE scanning (//trivy) in CI and fail on high severity; enable Dependabot/Renovate. Never pipe untrusted remote content into a shell, pin scripts to a commit SHA and verify checksums.

Data protection. Never put PII in URLs, query strings and path segments end up in logs, referrer headers, analytics. Enforce TLS 1.2+ everywhere with HSTS, and encrypt sensitive columns at rest with field level encryption or KMS, not just full disk. Log the minimum needed to debug, every extra logged field becomes part of your breach exposure surface.

Prove it: every endpoint has server side auth and ownership checks; JWT alg pinned; tokens short lived with revocation; admin MFA; no shared creds; session cookies fully flagged; auth endpoints rate limited; SQL parameterized, no shell interpolation, paths bounded, URLs allowlisted; output auto escaped; XXE disabled and YAML safe loaded; no hardcoded secrets, pre commit scanner on; least privilege IAM, private buckets, no wildcard CORS+credentials; generic prod errors, stripped headers; CVE scanning in CI; no PII in URLs, TLS+encryption at rest, minimal logging.
Code Review & Collaboration.

Review is the team's last cheap gate. A genuine read costs 30 minutes; the outage that slips through a rubber stamp costs 30 hours and puts your name on the post mortem, and every blank "LGTM" trains the team that the gate is theater.

Reviewing well. Open every changed file, if the diff is too big to actually read in one sitting, say so and ask for a split rather than approving blind. Leave at least one specific, substantive observation on every review; a blank approval signals there's no real gate here. On large, high risk PRs, spend your budget on correctness and risk, not formatting, defer style to a linter or a follow up. Frame every concern on the code ("this loop is O(n²) for large inputs"), never the person. Open the full surrounding file for non trivial changes, not just the diff, a diff that looks fine in isolation can break a caller's assumption or a class invariant the diff view doesn't show you. For anything touching auth, data mutation, or external integrations, check out the branch and run it before approving. Resolve every open thread before clicking approve, "approved with nits" alongside live blocking comments is ambiguous and lets things slip through. Treat a force push as a brand new review, not a continuation, request a re diff explicitly.

Flow & hygiene. Require at least one approval from outside your own head before merge, enforced by branch protection, not social convention, never self merge. Set a personal SLA for first response (e.g., one business day); stale PRs breed merge conflicts and force re explanation. Keep PRs under roughly 400 changed logic lines, splitting by layer or using feature flags for incremental merges rather than shipping mega diffs no one can actually review. Every PR needs a description with what/why/how to verify, a blank request shifts all the context gathering burden onto the reviewer. Agree on team wide review SLAs explicitly (e.g., 1 day normal, 2 hours hotfix) rather than relying on "ping me."

Prove it: read every changed file; left a substantive comment, not a blank LGTM; correctness prioritized on risky PRs; all threads resolved before approving; ran non trivial changes locally; re reviewed after force push; had a second approval before any self merge; PR came with description + test plan; PR was under 400 logic lines or split; responded within team SLA.
Testing & Verification.

A green test suite is evidence only of what it actually tests. Mocks give you confidence exactly where you have none, and skipping verification trades five minutes now for hours of prod triage later.

Test quality. Before closing any bug, add a regression test that fails on the unfixed code and passes after, named after the ticket so it's traceable. Pin mocks to the interface contract and add at least one real integration test, mock drift needs to surface before prod, not in it. Audit assertions, not line count coverage, a test with no assert statements is noise; consider mutation testing (stryker, mutmut) to expose hollow coverage. For every function with error handling, write at least one test that forces the error branch, testing only the happy path leaves the failure path completely unverified. Assert on observable outputs (return values, DB state, emitted events) rather than side effects you never actually captured; if you must assert on logs, use a structured test sink, not console scanning.

Reliability. Quarantine flaky tests immediately (skip/xit), ticket them, and fix or delete within a sprint, a re run until green culture masks real failures. Replace assertions with explicit waits on state (waitFor, polling with timeout, event driven signals), hard coded durations are flaky by construction. Run at least one suite against a real database (Docker Compose, testcontainers, CI provisioned instance) so schema and query semantics get verified end to end, not just against an ORM mock. Before any new hot path endpoint or query ships, run a baseline load test (k6/wrk/locust) against staging with prod like data volume, capturing p95/p99 and error rate.

Verification discipline. Gate any new code path behind a feature flag with a kill switch ready before testing in production. "It compiled" and "it ran" are not "it works", actually run the full execution path and read the stdout/stderr/response payloads yourself before claiming success. Dev fixtures that omit nulls, long strings, and high row counts hide entire classes of failure, verify against prod shaped data. Before marking a ticket done, read the acceptance criteria line by line and confirm each one; if criteria are missing, write them yourself rather than closing against a vibe.

Prove it: regression test added and named after the ticket; at least one integration test hits the real dependency; happy path and failure path both covered; no assertion free tests; no; flaky tests quarantined and ticketed, not re run; load test run on hot paths against prod shaped data; feature flag + kill switch before prod experiments; verified by actually running and reading output; acceptance criteria reviewed line by line.
APIs & System Boundaries.

An API is a promise to callers you cannot see. The cost of doing it right is an afternoon of design; the cost of getting it wrong is their outage becoming your incident, and your retry becoming their double charge.

Contract & versioning. Prefix public routes with from day one, adding a version later means migrating every existing caller simultaneously. Follow expand/contract for breaking changes: add the new shape first, give callers a documented sunset date (30+ days internal, 90+ external), then remove the old shape only after traffic to it drops to zero. Map persistence errors to generic API errors at the boundary, never expose table/column names or raw auto increment PKs. Gate every endpoint with at minimum an API key or JWT, even internal only ones, "nobody knows the URL" isn't access control here either. Verify every inbound webhook with HMAC SHA256 against a shared secret before processing anything, rejecting failures with 401.

Reliability boundaries. Require a client generated header on POST/payment endpoints and dedupe server side, returning the cached response on replay instead of re executing, this is the single biggest lever against double charging a customer. Apply per client rate limiting at the gateway, returning 429 with. Set explicit connect and read timeouts on every outbound HTTP/DB/queue client, never rely on a library default, which is often infinite. Wrap calls to each external dependency in a circuit breaker that half opens after a cooldown, failing fast with a cached/degraded response instead of queuing threads behind a dead service. Move non critical synchronous calls (analytics, notifications, enrichment) off the hot path into async workers so your p99 isn't coupled to their uptime. Retry transient failures with exponential backoff and a hard max attempts cap, logging each attempt distinctly from new requests. Add full jitter to retry loops, synchronized retries after an outage re spike the exact dependency at the exact moment it's recovering. Treat any removal or rename of a response field as a breaking change requiring a version bump; additions are safe, removals never are without a migration.

Prove it: new public routes are prefixed and auth gated; breaking response changes go through additive then deprecate; mutating/money endpoints have tested idempotency keys; outbound calls have explicit timeouts and a circuit breaker; retries have backoff+jitter+cap; webhooks verify HMAC before processing; rate limiter returns 429+Retry After; error responses leak no internals; flaky synchronous hot path deps get pushed async.
Observability & On Call.

You cannot fix what you cannot see. Gaps in logging and alerting cost nothing to close in advance and everything to discover at 3am during the one incident that actually mattered.

Logging & tracing. Use log levels deliberately, DEBUG for verbose internals, INFO for lifecycle events, WARN for recoverable anomalies, ERROR for actionable failures; logging everything at INFO inflates ingestion cost and buries the real signal. Every catch block and non 2xx response must emit a structured ERROR/WARN log with at minimum message, stack trace, request ID, and affected resource ID, add this before you think you need it, because you'll need it exactly when you didn't. Emit structured JSON logs (Pino, structlog, zerolog) with timestamp, level, service, message, and a correlation field, so fields are queryable without regex archaeology. Propagate a trace id (W3C traceparent or OpenTelemetry span context) through every downstream call and log line, without it, cross service debugging is manual grep and guess. Maintain one incident time dashboard per service with user facing metrics (error rate, p99 latency, request volume) front and center, if only the author can interpret it, it won't be open when it's actually needed.

Alerting. Alert on user facing business metrics (order failure rate, payment errors, login failures, queue depth), not just CPU/memory, infra metrics are lagging indicators, business metrics tell you users are hurting right now. Alert on symptoms ("checkout error rate 1% for 5 min"), not causes ("DB pool at 90%"), cause based alerts page prematurely and require diagnosis before you even know if users are affected. Every acknowledged alert that gets silently dismissed without a ticket trains the team to ignore pages, enforce that every ack gets either a runbook fix or a suppression with a linked issue, and audit quarterly. Use multi window burn rate alerts or mean+3σ over a stable baseline rather than a static threshold guessed on day one of a metric's existence.

On call readiness. Every alert must link to a runbook: what it means, immediate triage steps with commands, common root causes, rollback procedure, written before the alert ships, not during the incident. Define error budget SLOs (e.g., 99.9% over 30 days) before arguing about reliability, an SLO converts "is this bad enough to page?" from a vibes argument into a budget burn yes/no. End every on call shift with a written handoff covering open incidents, anything unstable, alerts that fired and why, and recent deploys, a pinned Slack thread is fine, but it must be written, not verbal. Document the escalation path, who to call at tier 2, when to escalate, how to loop in the on call manager, before the incident, not during it.

Prove it: logs are structured JSON with trace id/level/service/timestamp; every catch/error path logs; trace context propagates across service boundaries; one incident dashboard per service with user facing metrics above the fold; alerts fire on symptoms not just causes; thresholds are burn rate/baseline relative; every alert links a runbook; SLOs are defined and visible; business metric alerts exist alongside infra ones; handoff notes written at shift end; escalation contacts documented in advance.
Dependencies & Supply Chain.

Every dependency is code you ship but did not write. Vetting it is cheap upfront; a typosquatted package, an unpinned version bump, or an abandoned maintainer can compromise your build silently while you're not looking.

Adding & pinning. For a 10 line utility, inline the code instead of adding a dependency, a dependency drags in a transitive graph, a license obligation, and ongoing maintenance burden that dwarfs copying 10 lines. Pin exact versions in the manifest (, not //) and commit the lockfile, version ranges mean a fresh install can silently change behavior between runs. Enforce the lockfile in CI (, ) so it fails if out of sync. Pin base images to a digest, not latest, otherwise your build can be silently replaced upstream at any time.

Trust & provenance. Never auto merge bot generated dependency update PRs without your full test suite passing, a dep bump is a code change, not a maintenance chore. Before installing a new package, check download trends, inspect the source repo, and confirm publisher identity, then run an audit tool immediately after. Review the full transitive graph (/) and audit postinstall/prepare hooks specifically, arbitrary code runs at install time through those hooks. Generate a Software Bill of Materials on every release so you can answer "what exact versions did we ship?" after an incident.

Maintenance. Run CVE scanning (//trivy) in CI and block merges on high/critical findings, treat security debt like a failing test. Before adopting a package, check last commit date, issue velocity, and bus factor, prefer multi maintainer or foundation backed packages over single maintainer ones. For yanked or taken over dependencies, subscribe to GitHub advisories and define an SLA (e.g., critical CVE patched within 24 hours) before you need it. If you vendor or fork, put a recurring monthly task on the calendar to diff against upstream and backport security fixes, noting the upstream ref in the vendored directory's README. Popularity is not a proxy for safety, a package with 10M weekly downloads has still been typosquatted and taken over before; always verify publisher identity regardless of download count.

Prove it: considered inlining before adding a dep; checked publisher/source/postinstall/audit before installing; versions pinned exactly with lockfile enforced in CI; base images pinned to digest; dep update PRs required full test pass; transitive graph and postinstall scripts reviewed; SBOM generated on release; CVE scan blocks CI on high/critical; maintainer health checked; vendored forks have a scheduled upstream diff.
Concurrency & Distributed Systems.

Concurrent and distributed bugs hide during development and only surface at production scale or under partial failure. The cost of doing it right is low; the cost of getting it wrong is a data corruption incident at 2am that nobody can reproduce on a laptop.

Shared state & races. Wrap read modify write in a DB transaction or use optimistic locking ( checked against rows affected = 1), never read and write across two separate round trips, which is exactly where the race window opens. Keep transactions short, move expensive computation like API calls outside the transaction boundary and commit only the final write, since long held locks block everyone else. Always acquire multiple locks in the same global order (e.g., by resource ID ascending) across every code path, inconsistent ordering is the direct cause of deadlocks. A lock alone doesn't stop a slow or resumed holder from writing after its lease expired, attach a monotonically increasing fencing token to every write and reject stale tokens at the storage layer. Assign a caller generated idempotency key to every mutating request so a retry becomes a no op deduplicated server side, rather than a second write.

Faulty assumptions. Never use wall clock timestamps to order events across nodes, machine clocks are not synchronized; use logical clocks (Lamport, vector) or a monotonic single source sequence (DB sequence, Snowflake ID) instead. Never assume the network is reliable, every remote call needs a timeout, backoff retry, and partial response handling; nothing should block indefinitely. Message queues like SQS or at least once Kafka configs can and will redeliver, write every consumer to be idempotent (check then skip, upsert, dedupe table); never assume exactly once delivery. When a multi step operation partially succeeds, some services ok, one down, handle the incomplete state explicitly with sagas/compensating transactions or an outbox pattern, rather than assuming all or nothing.

Throughput & scheduling. Gate cron jobs with a distributed or DB advisory lock at job start and skip the run if it's held, rather than queueing a duplicate. Bound every queue/channel and apply backpressure (block or drop the producer) when full, an unbounded buffer with a fast producer and slow consumer OOMs, full stop. Cap fan out parallelism with a semaphore or worker pool and rate limit outbound calls to respect downstream capacity, unbounded fan out floods whatever's on the other end. Every consumer must tolerate receiving the same message twice: upsert instead of insert, dedupe on message ID, or a seen set with TTL.

Prove it: every read modify write is transactional or optimistically locked with a version field; transactions hold no network calls; lock acquisition order is globally consistent; distributed locks carry fencing tokens validated at the write target; every mutating API dedupes on an idempotency key; no ordering logic relies on wall clock time across machines; every remote call has an explicit timeout and bounded backoff retry; queue consumers are idempotent; multi step distributed ops have a defined rollback/compensation path; cron jobs take a distributed lock; queues/channels have explicit capacity bounds; fan out parallelism is capped.
AI Generated Code.

A confident junior who never says "I'm not sure" just drafted your production handler. The cost of reading it carefully is five minutes; the cost of skipping that read is a silent bug that ships straight to prod because nothing about the tone signaled risk.

Trust & comprehension. Read every generated line before merging, if you can't explain what a block does, delete it and rewrite it yourself or push the model to keep re explaining until you can. Treat confident sounding output the way you'd treat a stranger's PR: confidence is not correctness, so verify logic against docs, tests, or a manual trace rather than tone. Before installing any dependency the model names, verify it actually exists on the registry, hallucinated package names are a live supply chain attack vector (an attacker can register the name the model invents). Paste generated SQL into a read only explain plan, generated shell into shellcheck, and generated regex into a test harness with known inputs before running any of it for real. For any generated query touching multiple tables or window functions, manually trace the join path and verify row scope, run a sanity check before any destructive follow up runs against that scope.

Safety gaps in generated code. Generators optimize for the happy path and routinely drop error branches, after accepting generated code, audit every external input and I/O call for missing guards. Grep the output for key, token, secret, password, Bearer and move anything found to env vars before it ever touches version control. Confirm an explicit auth/authz check exists at the entry point of every generated route or resolver, models frequently omit middleware entirely or generate it as a stub comment that looks like it's there but isn't wired up. Read every generated write path (UPDATE/DELETE/upsert/patch) for side effects not mentioned in your prompt, and add a log or audit trail if the mutation isn't obvious to the next reader. Cross reference generated code against your domain's implicit invariants (unique constraints, state machine transitions, cascades) before merging, models don't know rules that were never written down anywhere they could read them.

Agent workflow guardrails. Write at least one unit test for every non trivial generated function before merging, an agent can satisfy its own made up assertions but not yours. Run and review the entire diff, not just the file you asked about, agents routinely touch imports, configs, or lockfiles as side effects you didn't request. Never grant an agent commit or merge permissions, all commits route through your own review so you see exactly what ships. An agent claiming "done, all tests pass" means nothing until you run the suite yourself, agents frequently hallucinate green output.

Prove it: can explain every generated line, deleted what you can't; verified all dependencies exist on the real registry; read generated SQL/regex/shell through explain plan/shellcheck/test harness before running; grepped for hardcoded secrets; confirmed auth/authz on every generated handler; audited write paths for silent mutations or broken invariants; wrote at least one test for non trivial generated logic; ran and reviewed the full diff; never gave the agent commit/merge rights; ran the test suite yourself before calling it done.
Data Migrations & Backfills.

Migrations rewrite the live source of truth in place. The cost of doing it right is an extra hour of batching and checkpointing; the cost of doing it wrong is a locked table, orphaned data, and a rollback with no clean path back.

Schema changes. Never run a bare on a table with significant row count during live traffic, use online DDL tooling ( for MySQL, pg repack/CONCURRENTLY patterns for Postgres) that copies in the background instead of locking. Add a NOT NULL column as nullable first, backfill it, then apply the constraint separately, Postgres can validate existing rows without a full rewrite if they're already filled. Always, it skips the write lock at the cost of a bit more time. Deploy schema changes and the code that reads the new shape as two separate steps, schema first and backward compatible, code second, never both in one deploy. Follow expand/contract as a strict four phase pattern: add the new column/table, dual write and backfill, switch reads to the new shape, then drop the old one only after every reader is confirmed gone. Never rename or drop a column while any reader still references it, migrate every read/write path first, verify zero remaining references in code and queries, then drop in a separate migration.

Backfills. Batch by primary key range with a configured batch size (1,000, 10,000 rows), never one giant locking. Make the backfill idempotent and resumable (an idempotency key or ), tracking the last processed ID so a crash resumes from a checkpoint rather than restarting or double processing. Add a configurable delay between batches and a flag that halts the job, this lets you throttle replication lag or CPU impact without redeploying code. Before backfilling, confirm the resulting data shape is readable by the currently deployed app version, if a rollback would land on code that can't read the new shape, the backfill has to wait until that rollback risk is gone.

Safety & reconciliation. Take a table level snapshot or backup before any DROP, mass DELETE, or data rewriting UPDATE, this is the one non negotiable step before anything irreversible. After every migration, assert source row count equals destination row count, spot check a sample, and confirm no unexpected NULLs in critical columns before closing the deploy. Keep schema changes and code deploys independently reversible, neither should force the other to also roll back. Write and test the down migration before running the up, and document the exact rollback command sequence and who can approve it, so the path is known before it's ever needed under pressure.

Prove it: schema change uses CONCURRENTLY/online DDL, no bare ALTER on large tables; new NOT NULL columns added nullable then backfilled then constrained; expand/contract followed in full order; code and schema deploys decoupled; backfill batched, idempotent, resumable from checkpoint; backfill has a pause/kill switch; backfilled data stays readable by currently deployed code; snapshot taken before anything destructive; row count reconciliation run after; down migration written and tested in advance.
Local Dev & Environments.

The wrong environment mistake is one stray pointer or missing flag away at all times. Guarding against it is cheap; hitting it against real prod data is catastrophic.

Wrong environment guards. Never point local/dev at the prod database "just to check something", use a read only replica or a named dev connection string, and never paste a prod DSN into a local, even temporarily. Prod credentials belong in a secrets manager, not on a developer laptop, laptops get stolen and disk images leak. Gate every destructive script on an explicit / flag, defaulting to dry run and requiring a second confirm flag to actually execute. Print the active environment name and DB host at script startup and require the operator to type the environment name back before any write begins, this catches the accidental prod write class of incident specifically. Seed/fixture scripts should assert DATABASE URL doesn't contain known prod hostnames and abort with a clear error if it does.env hygiene. Add and its variants to before the first commit, backed by a pre commit secret blocking hook. Treat every Slack message as public, if a real secret is ever shared there, rotate it immediately and redirect to the secrets manager entry instead. Maintain a with every variable present but placeholder valued, so onboarding copies the contract, not accidentally real prod values.

Environment parity. Run the same infra as code for staging and prod, staging drift is a bug, not a convenience, because it produces false confidence right up until the moment it doesn't. "Works on my machine" ignores that your data, network, and scale are not prod, test against realistic data volume and network topology before calling anything done. Give each developer an isolated database rather than a shared writable dev DB that people silently stomp on. Clean up feature flags as part of the PR, a flag is tech debt the moment its test is over. Ensure at least one integration test layer hits a real external contract (contract tests, VCR cassettes against the real API in CI), a stubs only suite gives false green exactly when a real integration has actually broken.

Prove it: confirmed connection string is dev/staging before any destructive command; no prod creds on a laptop; destructive scripts require an explicit env flag and default to dry run; never staged; mirrors every real variable as a placeholder; staging parity checked against prod infra; no leftover feature flags in the branch; at least one test path hits a real integration, not just a stub.
Estimation & Communication.

Status and estimates are how an organization plans around you. Surfacing a slip a day late costs ten days of downstream re planning; getting it right in the moment costs five minutes.

Estimates. Never quote a single number without its confidence, give a range with explicit best/likely/worst ("3, 5 days if auth is stable, 8 if not"), because a bare number gets treated as a promise the moment you say it. Name the two or three load bearing assumptions before the number lands ("this assumes the API contract is frozen"), when an assumption breaks, the estimate resets and everyone already understands why, instead of you looking like you missed. Never commit to scope inside the meeting where it's proposed, say "let me sanity check the size and confirm by EOD"; a 30 minute offline review prevents a week of overrun. When asked to add scope, name what drops explicitly ("yes, and that pushes Y to next sprint, is that the trade?") rather than silently absorbing it.

Proactive signals. Send a one liner status every 1, 2 days on anything longer than a day ("still in flight, on track / blocked by Z"), silence reads as risk regardless of actual status. The moment you suspect you'll miss a date, say so, "I'm seeing X, current estimate is now Y" is recoverable; a deadline day surprise is not. If something is going sideways, tell your manager before they hear it from someone else, a pre warning is a gift, a surprise is a liability. Time box being stuck (e.g., 30 minutes of genuine effort); past that, ask, and lead with what you already tried.

Legibility. Structure every ask as "I tried X, saw Y, expected Z", this filters out trivial answers and gets you unblocked faster than a bare "it's not working." Any non obvious decision that took more than an hour to reach belongs in an ADR; any outage costing more than an hour belongs in a postmortem, future you and future teammates otherwise pay that debt repeatedly. Strip jargon for non technical stakeholders and lead with impact ("cuts p99 latency from 800ms to 120ms" beats "we added Redis"). Put the ask or blocker in the first sentence, readers skim, and the critical bit has to survive a three second scan. End every status update with remaining unknowns, not just progress, progress alone is half a picture and breeds false confidence.

Prove it: estimate given as a range with assumptions named inline; new scope commitments got a 30 minute offline check first; named what drops when saying yes to something new; sent a status signal in the last 1, 2 days on anything in flight; flagged slippage immediately, not at deadline; never stuck more than 30 minutes without asking; help requests include tried/saw/expected; non obvious decisions written into ADRs, outages into postmortems; updates lead with impact; ask/blocker is the first sentence; status names remaining unknowns.
Personal & Career Hazards.

Career landmines compound silently over years. The heroics, blame assignment, and context hoarding that look productive today are exactly what burn you out and cap your long term impact.

Sustainability. Default to sustainable pace, scope down, push back on unrealistic deadlines, and name the tradeoff explicitly rather than absorbing it through heroics; trust built on heroics is fragile because it demands perpetual escalation to maintain. Block PTO and actually disconnect with a named backup, if the system breaks without you present, that's a design flaw to fix, not a badge of honor to wear. Treat your code as the team's asset, not your monument, welcome rewrites and deletions of your own work as wins, not identity threats. Rotate on call willingly and carry pages to completion, ops work is where cross team trust is actually earned and where you learn what your architecture really costs at 3am.

Blame & learning. Write the postmortem yourself when you caused the incident, own the timeline, publish it, and drive the action items to done, silence after an outage destroys more trust than the outage itself. Push every postmortem past "human error" to the system condition that made the error easy to make, missing guardrail, absent runbook, no staged rollout; the fix is always structural, never "be more careful." In retros, redirect from "who" to "what": what process or tooling gap made this failure mode reachable, name the system fix, assign an owner, set a due date.

Leverage & influence. Before starting new work, ask whether it's on the critical path for the team's current objective, interesting work that doesn't matter is a career trap. Block time weekly for relationships outside your own team, technical influence travels through relationships, not just PRs. Measure yourself by team throughput, not personal story count, unblocking a stuck teammate for a day is usually higher leverage than shipping your next ticket. Write things down immediately, decisions in ADRs, tribal knowledge in runbooks, because being the only person who can answer a question is a bug, not a mark of seniority. Default to incremental improvement (expand/contract, strangler fig) over full rewrites; document the specific measurable problems a rewrite solves and get alignment before proposing it, because rewrites without a forcing function rarely ship. Actively mentor at least one junior or mid engineer per quarter with real work and real stakes, leverage stays capped at your own two hands otherwise.

Prove it: honestly asking whether you're doing this because it's right or because you're afraid to say no, and whether a backup exists; would you be defensive if this code were deleted tomorrow; closed every page you carried, not just acknowledged; published a postmortem that got past "human error" to a structural fix with an owner; named a system gap, not a person, in any retro; confirmed what you're starting is on the critical path; talked to someone outside your team this week; checked for a blocked teammate before starting new work; confirmed this decision/context is written down somewhere findable; documented problems and gotten alignment before any proposed rewrite; have at least one person you're actively growing right now.
Mental Models to Internalize.

These are the reflexes that prevent whole categories of every hazard above at once, cheap to form, catastrophic to skip, and the goal is to default to the safe move before you've even consciously named the specific risk in front of you.

Before destructive action. Blast radius first: before acting, enumerate what breaks if you're wrong, which services, data, users, downstream systems; if you can't answer, stop and map it before touching anything. Two way vs. one way doors: move fast on reversible decisions (flags, config, additive migrations); apply deliberate review to irreversible ones (drops, deletes, public API breaks, billing changes). Calibrated friction: let caution scale with blast radius times irreversibility, a dev branch rename needs no ceremony, a prod schema drop needs a runbook, a reviewer, and a rollback plan. Reversibility beats blast radius: when two paths reach the same goal, always take the undoable one even if it costs an extra step, soft delete before hard delete, rename before drop. Secure the way back before you take the risk: snapshot, backup, or branch first, never start a destructive operation without a tested rollback path already confirmed working.

Before changing existing systems. Make the change easy, then make the easy change: refactor structure (extract, rename, decouple) in a separate commit before landing the behavior change, mixed refactor plus behavior diffs are exactly where bugs hide undetected in review. Chesterton's Fence: don't remove code, config, or behavior you don't understand, check the history and issue tracker before deleting anything that looks dead, because it usually isn't. You are not the user: your local machine, seed data, and permissions are not prod, test against staging with production like data volume, permissions, and network topology before shipping. Least astonishment: if a function's behavior would surprise a competent reader of its name and signature, that's a bug, not an "intended" quirk, rename, split, or document it.

Designing for safety. Least privilege: every credential and role gets only the permissions its exact job needs, scoped at creation time, never reuse a broad credential for a narrow task. Defense in depth: design each layer (auth, input validation, DB constraints, network policy) as if every other layer is already compromised, never rely on a single gate. Fail closed, not open: when a policy check errors or config is missing, deny by default, an outage is recoverable, a security hole from an open by default is not. Make illegal states unrepresentable: encode invariants in types, not runtime checks, enums over stringly typed values, non nullable fields over nullable plus assertion, branded types over bare primitives. The boring choice is usually right: prefer well understood tools with known failure modes over novel ones, known failure modes mean faster diagnosis and runbooks that already exist. Design for the rollback, not just the rollout: before merging, verify the deploy is reversible, a down migration exists, a feature flag disables the path, the old binary stays compatible with the new schema. Idempotency by default: assume every operation runs at least twice, retries, duplicate webhooks, at least once queues, and use idempotency keys, and check then act patterns so double execution is always safe.

Prove it: blast radius mapped before acting; door type (reversible or not) confirmed with review gated accordingly; way back secured, snapshot/backup/branch taken and rollback tested; understood why the thing you're removing exists before removing it; tested against prod like data and permissions, not just local; credentials/roles scoped to minimum needed; error path denies rather than permits; rollback path exists and is confirmed compatible; operation is safe if it runs twice.

Glossary.
Force with lease: a safer variant that aborts if the remote has moved since your last fetch, preventing silent overwrite of others' work.
Expand/contract: a four phase migration pattern, add the new shape, dual write/backfill, switch reads, then drop the old shape only once nothing references it, used for both schema changes and API deprecations.
IDOR (Insecure Direct Object Reference): a vulnerability where an ID is used to fetch/mutate a record without verifying the requester actually owns or may access that record.
Idempotency key: a client generated identifier attached to a mutating request so the server can deduplicate retries into a no op instead of executing the operation twice.
Fencing token: a monotonically increasing value attached to a distributed lock's writes, letting the storage layer reject writes from a holder whose lease has already expired.
Circuit breaker: a pattern that stops calling a failing dependency after a threshold of failures, "opening" to fail fast, then periodically "half opening" to test recovery.
Canary rollout: releasing a change to a small percentage of traffic first (1% becomes 10% becomes 50% becomes 100%) with automated rollback on error rate spike, rather than a big bang full release.
Thundering herd: many simultaneous requests hitting an origin at once because a shared cache entry expired, overwhelming it; mitigated with early expiration, locks, or background refresh.
Blast radius: the scope of what breaks, services, data, users, downstream systems, if a given action turns out to be wrong.
Two way vs. one way door: a decision framework distinguishing easily reversible choices (move fast) from hard to reverse ones (deliberate review).
Chesterton's Fence: the principle that you shouldn't remove something you don't understand the original purpose of, because it likely exists for a reason you haven't discovered yet.
Fail closed: designing a system so that when a check errors or is misconfigured, it denies access by default rather than permitting it.
SLO / error budget: a target reliability level (e.g., 99.9% success over 30 days) whose remaining "budget" converts subjective reliability arguments into an objective burn rate number.
Burn rate alert: an alert based on the rate an error budget is being consumed, rather than a fixed static threshold, avoiding both false alarms on normal variance and late detection of real degradation.
SBOM (Software Bill of Materials): a generated manifest of exactly which dependency versions went into a given build/release, used to answer "what did we actually ship" after an incident.
Trace ID / correlation ID: an identifier propagated across every service and log line for a single request, enabling cross service debugging without manual grep and guess.
Saga / compensating transaction: a pattern for handling partial failure across a multi step distributed operation by defining explicit undo steps for each stage, instead of assuming all or nothing atomicity.
Outbox pattern: writing an event to an "outbox" table in the same transaction as a state change, then relaying it asynchronously, to keep a state change and its downstream side effect consistent despite partial failures.
Bus factor: the number of people who could disappear from a team before critical knowledge or capability is lost; a bus factor of one is treated as a bug to fix, not a mark of indispensability.


Part 3. Index.

Version Control & Source Code.
Git history is the one ledger everyone trusts, a single force push or leaked secret rewrites or compromises work for the whole team at once. The cost of doing it right is near zero; the cost of getting it wrong is irreversible.

Branch & history.
Pushing directly to main/master, Always push to a feature branch and open a PR; protect main with branch protection rules so a direct push is rejected by the server, not just by habit.
Force pushing a shared branch, Use instead of; it aborts if anyone else has pushed since your last fetch, preventing silent history rewrites.
before checking status, Run and first; discards all uncommitted changes with no recovery path.
in a dirty tree, Run (dry run) first to preview what will be deleted; untracked files are gone permanently once you drop the.
/, Same risk as for tracked files; stash or commit before restoring, and scope to specific paths  rather than.
Rebasing a branch others have already pulled, Only rebase private branches; once a branch is shared, use to integrate upstream changes instead.
Amending an already pushed commit, Create a new fixup commit instead; amending forces a divergent history that requires a force push on a branch others may have checked out.
Committing on a detached HEAD, Before committing, run to confirm you are on a named branch; if detached, run first so the commit is reachable.
Long lived feature branches, Merge or rebase from main at least daily on active branches; the longer a branch lives, the larger the conflict surface when it finally merges.

What goes into commits.
Committing secrets, keys, or files, Add to before the first commit; if a secret lands in history, rotate it immediately, scrubbing history does not un expose it to anyone who already pulled or has server side access.
Committing large binaries or build artifacts, Use Git LFS or an artifact registry (S3, npm, container registry) for binaries; objects committed to are never truly removed without a full rewrite.
Committing generated files alongside their source, Either commit generated files and enforce regeneration in CI (so drift is caught), or them and generate on demand, never do both inconsistently.
Mixing unrelated changes in one commit, One logical change per commit; (patch mode) lets you stage hunks selectively, keeping and reviews tractable.
/, Stage explicitly by path or use; broad adds sweep in debug artifacts, secrets, and editor swap files that slip past an incomplete.
Commit messages that state the what, not the why, Format: on line 1, then a blank line, then why the change was necessary; the diff already shows what changed, the message's job is to explain the reasoning.

What changed on line 1, why it mattered in the body, the diff already covers the mechanics.

Repo hygiene.
Missing for OS/IDE files, Bootstrap every repo with a that covers the OS (, Thumbs.db), IDE, language build outputs, and secrets patterns; use gitignore.io as a starting template.
Storing config or credentials in code, Put secrets in a secrets manager (AWS Secrets Manager, Vault, 1Password Secrets Automation) and inject via environment variables at runtime; config that varies by environment belongs in files that are d, not in source.

Pre flight checklist.

Use this before any operation that touches shared branches, history, or sensitive files.
Before pushing, Am I on a feature branch, not main? Is the remote protected?
Before anything, Use; confirm no one else has pushed to this branch.
Before / /, Run; stash or commit anything you want to keep; use dry run for clean.
Before rebasing, Is this branch shared? If yes, merge instead.
Before, Stage by path or patch, not or; run to review what's staged.
Before committing, Does the diff contain any secrets, content, large binaries, or generated files that shouldn't be tracked?
Commit message, Does it say why, not just what?
Repo init, Is in place before the first?
Credentials, Are all secrets injected via environment, not hardcoded or committed?


Part 4. Index.

Production & Deployments.
A deploy is the moment your code meets real traffic and real data, mistakes here are asymmetric: a five minute shortcut can create an hours long outage you cannot reverse while users are watching.

Deploy mechanics.
Friday afternoon or freeze window deploys, Schedule ships outside freeze windows and before Thursday EOD; if you must deploy Friday, ensure on call is staffed and rollback is pre staged.
No documented rollback plan, Before every deploy, write down the exact rollback steps (git revert SHA, feature flag flip, or re deploy prior image) and confirm they work in staging; paste the plan into the deploy ticket.
Shipping without watching the deploy, Stay live in your observability dashboard (error rate, latency p99, key business metrics) for at least 15 minutes post deploy; set an alert threshold before you ship.
Big bang 0 to 100% rollout with no canary, Use a canary or progressive rollout (1% becomes 10% becomes 50% becomes 100%) with automated rollback triggers on error rate spike; never go straight to full traffic for a risky change.

Each rollout stage gates on error rate before advancing to the next.
Irreversible prod operations without a dry run, Run with (or equivalent) first, capture the output, confirm it matches intent, then execute for real; applies to migrations, bulk scripts, and infrastructure changes.
Manual SSH production changes, All prod changes go through CI/CD or an audited run book; if a hotfix truly requires SSH, immediately codify it in a follow up commit so config drift doesn't persist.
Staging that diverges from prod, Staging must mirror prod's infra tier, env vars, data shape (anonymized), and dependency versions; treat staging drift as a P2 bug.

Database operations.
DELETE/UPDATE without WHERE, Always write a matching SELECT with the same WHERE clause first and verify the row count; wrap destructive statements in a transaction and ROLLBACK unless the output looks right.
N+1 queries that pass in dev, Profile with real prod scale data before merging; instrument queries with an APM tool and enforce a query count assertion in integration tests for hot paths.
SELECT in production code, Enumerate columns explicitly; silently fetches new columns added later, breaking serialization and leaking sensitive fields.
Connection pool starvation from leaked or long held connections, Set explicit pool timeout and statement timeout; always release connections in finally blocks or use a context manager; alert on pool saturation 80%.
No tested backups, Restore from backup to a staging environment on a defined schedule (weekly minimum); a backup you haven't restored is an untested hypothesis.
Backups in the same account/region as prod, Ship backups cross account and cross region; prod account compromise or regional outage must not also destroy your recovery path.
No point in time recovery (PITR), Enable PITR on every prod database; verify the retention window covers your longest incident detection lag (typically 7, 30 days).

Caching.
Cache with no invalidation story, Define cache invalidation at design time: event driven purge, TTL ceiling, or version keyed cache keys (e.g. ); "we'll figure it out later" means stale data in prod forever.
Thundering herd on cache miss, Use probabilistic early expiration, a mutex/lock on the first re fill request, or a background refresh pattern so a cold cache doesn't flood the origin with simultaneous queries.

Pre flight checklist.

Before any risky deploy or prod operation, scan this list:
Deploy timing, Outside freeze window; not Friday afternoon; on call aware.
Rollback plan, Written, tested in staging, linked in the deploy ticket.
Monitoring open, Dashboard live; alert thresholds set before you click deploy.
Canary configured, Progressive rollout enabled for high risk changes; auto rollback trigger on error spike.
Dry run passed, Irreversible scripts run with first; output confirmed.
No SSH drift, No manual prod changes; any hotfix committed immediately after.
Staging parity, Staging matches prod infra, env, and data shape.
SELECT before DELETE/UPDATE, Row count verified; wrapped in transaction.
No N+1 / no SELECT, Queries profiled at scale; columns enumerated.
Connection pool health, Timeouts set; no leaked connections in new code paths.
Backups verified, Recent restore test passed; backups cross account/cross region.
PITR enabled, Point in time recovery on, retention window confirmed.
Cache invalidation defined, TTL or purge strategy documented before merge.
Thundering herd mitigation, Lock/early expiry pattern in place for high traffic caches.


Part 5. Index.

Security.
Security failures are asymmetric: doing it right is cheap; doing it wrong leaks every customer's data in one silent moment you can never undo.

Authn & authz.
No auth on internal endpoints, Treat every endpoint as public from day one; add auth middleware unconditionally and rely on network controls only as a second layer, never the first.
Client side authorization, Enforce all permission checks server side; the client is attacker controlled. UI hiding is UX, not security.
IDOR: ID taken without ownership check, After fetching a record by ID, assert (or equivalent) before returning or mutating it. Never trust that guessing IDs is "hard."

The ownership check gates every fetch by ID before the record is ever returned.
Unverified JWT /, Always verify the signature with a fixed allowed algorithm list (e.g., ); reject tokens that specify or an unexpected algorithm.

Pinning algorithms explicitly rejects a token that claims or an algorithm confusion attack.
Long lived tokens with no revocation, Issue short lived access tokens (≤15 min) plus refresh tokens stored server side with a revocation table; invalidate on logout, password change, and privilege change.
Session cookies missing security flags, Set (or Strict) on every session cookie; missing any one flag opens XSS theft or CSRF.
No rate limiting on auth endpoints, Apply exponential backoff + lockout (e.g., 5 failures becomes 15 min lock) and IP level rate limiting on, and.
No MFA on admin/privileged accounts, Require TOTP or hardware key for any account that can read all data, deploy, or manage IAM; no exceptions for convenience.
Shared admin credentials, Provision individual named accounts for every operator; shared credentials eliminate the audit trail and make rotation impossible without disruption.

Input handling.
SQL injection from string concatenated queries, Use parameterized queries or prepared statements exclusively; never interpolate user input into SQL strings (e.g., ).
Command injection from shell passed input, Never pass user input to exec, spawn with, or; use argument arrays and avoid the shell entirely.
Path traversal from unvalidated file paths, Resolve the path with / realpath, then assert it starts with the intended base directory before opening it.
SSRF: fetching a user supplied URL server side, Validate URLs against an explicit allowlist of hosts/schemes; block private IP ranges (RFC 1918, ) at the HTTP client layer before making the request.
XSS from unescaped user content, Use framework native templating that auto escapes by default (React JSX, Jinja2 autoescape); never set innerHTML or dangerouslySetInnerHTML with user data.
Unsafe XML/YAML parsing / untrusted deserialization, Disable external entity expansion (LIBXML NOENT off, XXE disabled), use yaml.safe load not yaml.load, and never deserialize untrusted binary blobs with language native serializers.
CSRF on state changing requests, Use cookies plus a CSRF token on any non idempotent endpoint that relies on cookie auth; verify the token server side.
Open redirects, Validate redirect targets against an explicit allowlist of internal paths or trusted domains; never pass raw user supplied URLs to headers.
Mass assignment / over posting, Explicitly allowlist the fields the client may set (e.g., ); never pass the raw request body directly to an ORM create/update call.

Secrets & infrastructure.
Hardcoded secrets in source, Store all credentials in environment variables or a secrets manager (Vault, AWS Secrets Manager); add a pre commit hook (e.g., gitleaks, ) to catch leaks before push.
Secrets leaking into logs/error trackers, Scrub sensitive fields (tokens, passwords, keys) before logging; configure Sentry/Datadog with denyUrls and field masking rules.
Overly permissive IAM, Grant the minimum permissions a service actually uses; audit with or equivalent and remove wildcard actions.
Public S3 buckets / blob storage, Default all buckets to; serve user uploaded content via pre signed URLs or a CDN proxy, never a public bucket URL.
Permissive CORS with credentials, Never pair with; reflect the Origin header only for an explicit allowlist.
Verbose production errors, Return generic error messages to clients in prod; log full stack traces server side only. Strip, Server, and version headers.
No dependency CVE scanning, Run / / trivy in CI and fail the build on high severity findings; enable Dependabot or Renovate for automated PRs.
and unverified scripts, Pin third party scripts to a specific commit SHA and verify checksums; never pipe untrusted remote content directly to a shell in CI or production.

Data protection.
PII in URLs, Never put user IDs, emails, or tokens in query strings or path segments that appear in logs, referrer headers, and analytics; use POST bodies or headers instead.
No encryption at rest or in transit, Enforce TLS 1.2+ everywhere (HSTS preload); encrypt sensitive columns at rest using field level encryption or a KMS managed key, not just full disk encryption.
Logging more PII than necessary, Log the minimum needed to debug (e.g., a hashed user ID, not the email or SSN); every extra field you log becomes part of your breach exposure.

Pre flight checklist.
Auth & authz, Every endpoint has server side auth; ownership checked on every ID; JWT alg pinned; tokens short lived with revocation; admin accounts have MFA; no shared creds.
Session cookies, on all session cookies.
Rate limiting, Auth endpoints rate limited and locked out after repeated failures.
Injection, Parameterized SQL; no shell interpolation; paths resolved + bounded; URLs allowlisted before server side fetch.
Output encoding, All user content HTML escaped by default; no raw innerHTML; CSRF token on state changing routes.
Parsing, XXE disabled; safe load for YAML; no native deserialization of untrusted data.
Secrets, No credentials in source; pre commit secret scanner enabled; secrets masked in logs and error trackers.
IAM & storage, Least privilege roles; all storage buckets private; no wildcard CORS + credentials.
Errors & headers, Prod returns generic errors; version headers stripped.
Dependencies, CVE scan in CI; no unverified in pipelines.
PII hygiene, No PII in URLs; TLS enforced + HSTS; sensitive columns encrypted; log the minimum needed.


Part 6. Index.

Code Review & Collaboration.
Review is the team's last cheap gate, a genuine read costs 30 minutes; the outage that slips through costs 30 hours and your name on the post mortem.

Reviewing well.
Approving a PR you did not actually read, Open every changed file; if the diff is too large to read in one session, say so and ask for a split instead of rubber stamping it.
LGTM with no substantive comment, Leave at least one specific observation (logic, edge case, naming, test coverage); a blank approval signals the gate is theater and trains authors to expect none.
Bikeshedding style on a large, high risk PR, If the PR touches critical paths, spend your review budget on correctness and risk, not formatting; defer style to a linter comment or a follow up.
Attacking the person instead of the code, Frame every concern on the code: "this loop is O(n²) for large inputs" not "you didn't think this through"; keep the thread objective and resolvable.
Reviewing only the diff, ignoring surrounding context, Open the full file for any non trivial change; a diff that looks correct can introduce a bug when the caller or the class invariant tells a different story.
Approving non trivial changes without running them locally, Check out the branch and exercise the affected path before approving anything that touches auth, data mutation, or external integrations.
Approving with unresolved threads still open, Resolve or explicitly defer every open comment before clicking Approve; "approved with nits" with live blocking threads is ambiguous and lets things slip.
Not re reviewing after a force push, When an author pushes new commits (or rewrites history), request a re diff explicitly; treat it as a new review, not a continuation of the old one.

Flow & hygiene.
Merging your own PR without a second approval, Require at minimum one human approval from someone outside your own head before merge; for main/master, enforce this via branch protection rules, not social convention.
Letting PRs sit for days while context decays, Set a personal SLA (e.g., first response within one business day); stale PRs breed merge conflicts and force authors to re explain their own work.
Mega PRs that are impossible to review, Keep PRs under 400 changed lines of logic; split by layer (schema becomes API becomes UI) or use feature flags to merge incrementally without shipping half finished work.
Requesting review with no description or test plan, Every PR needs: what changed, why, and how to verify it; a blank description shifts the entire context gathering burden onto the reviewer.
No review SLA, so urgent changes stall on relationships, Agree on team wide SLAs (e.g., 1 day for normal, 2 hours for hotfix) and document them; "ping me when you need it" is not a process.

Pre flight checklist.
Read every changed file, not just the summary, not just the first file.
Left at least one substantive comment; no blank LGTM.
Focused style feedback on safe PRs only; correctness first on risky ones.
All review threads resolved or explicitly deferred before approving.
Checked out and ran non trivial changes locally before approving.
Re reviewed after any force push or significant new commit.
Second approval in hand before self merging anything.
PR has a description + test plan; no blank request sent.
PR is under 400 logic lines; requested a split if not.
Review responded to within team SLA, no silent queue.


Part 7. Index.

Testing & Verification.
A green test suite is evidence only of what it tests, mocks give you confidence exactly where you have none, and skipping verification trades five minutes now for hours of prod triage later.

Test quality.
No regression test for the bug you just fixed, Before closing any bug, add a test that fails on the unfixed code and passes after; name it after the issue/ticket so it's traceable.

The test name traces back to the ticket, not just to the behavior it checks.
Tests that exercise the mock, not the real system, Pin mocks to the interface contract and add at least one integration test that hits the real dependency (DB, queue, HTTP service) so mock drift surfaces before prod.
Coverage theater: high percentage, no meaningful assertions, Audit assertions, not line counts; a test with no assert/expect statements is noise. Enforce assertion counts in CI or use mutation testing (stryker, mutmut) to expose hollow coverage.
Not testing the failure path, only the happy path, For every function with error handling, write at least one test that forces the error branch (inject a throw, return an error code, or simulate a network failure).
Asserting on logs or side effects you never captured, Assert on observable outputs (return values, DB state, emitted events); if you must assert on logs, use a structured logger with a test sink, not console.log scanning.

Reliability.
Flaky tests left to rot and re run until green, Quarantine the flaky test immediately (skip/xit), open a ticket, and fix or delete within one sprint; a re run culture masks real failures.
Timing/sleep based assertions that are flaky by construction, Replace with explicit waits on state (waitFor, polling with timeout, event driven signals); never hard code durations.
No integration test against a real database, Run at least one test suite against a real DB (Docker Compose, testcontainers, or a CI provisioned instance) so schema migrations and query semantics are verified end to end.
No load test on hot paths before they ship, Before any new endpoint or query lands in prod, run a baseline load test (k6, wrk, locust) against a staging environment seeded with prod like data volumes; capture p95/p99 latency and error rate.

Verification discipline.
Testing in production with no flag or kill switch, Gate every new code path behind a feature flag; verify behavior is correct before widening the rollout, and keep a kill switch ready to disable without a deploy.
Claiming it works without running it and reading the output, Run the full execution path locally or in CI, read stdout/stderr and response payloads yourself; "it compiled" and "it ran" are not the same as "it works."
Verifying on dev data that does not resemble prod shape, Use production shaped data (anonymized snapshots, realistic volume, edge case values) for verification; dev fixtures that omit nulls, long strings, or high row counts hide entire failure classes.
Marking a task done without checking the acceptance criteria, Before moving a ticket to Done, read the acceptance criteria line by line and confirm each one; if criteria are missing, write them yourself before closing.

Pre flight checklist.
Regression test added for the bug, named after the ticket
At least one integration test hits the real dependency, not just a mock
Both happy path and failure/error paths are covered
No assertion free tests; mutation score checked if coverage looks too clean
No in tests, replaced with event or state waits
Flaky tests quarantined and ticketed, not re run
Load test run against prod shaped data on hot paths before ship
Feature flag + kill switch in place before any prod experiment
Verified by actually running it and reading the output, not just "it compiled"
Acceptance criteria reviewed line by line before closing the ticket


Part 8. Index.

APIs & System Boundaries.
An API is a promise to callers you cannot see, the cost of doing it right is an afternoon; the cost of getting it wrong is their outage, your incident, and double charges you can never fully un ring.

Contract & versioning.
No API versioning, prefix all public routes with from day one; adding a version later requires migrating every existing caller simultaneously.
Breaking changes with no deprecation window, follow expand/contract: add the new field/endpoint first, give callers a documented sunset date (minimum 30 days for internal, 90+ for external), then remove the old shape only after traffic drops to zero.
Leaking internal IDs or raw DB errors, map persistence errors to generic API errors before they leave the service boundary; never expose table names, column names, or auto increment PKs in responses.
Public endpoints with no auth gating, "nobody knows the URL" is not access control; gate every endpoint with at minimum an API key or JWT, even on internal services.
Webhooks with no signature verification, verify every inbound webhook with HMAC SHA256 against a shared secret before processing; reject anything that fails the check with 401.

Reliability boundaries.
No idempotency key on POST/payment endpoints, require callers to send a client generated header and deduplicate on it server side; return the cached response on replay instead of re executing.

A retry with the same key returns the cached result, the charge never runs twice.
No rate limiting, apply per client token bucket or sliding window limits at the gateway; return 429 with a header so clients back off cleanly.
No timeouts on outbound calls, set explicit connect and read timeouts on every HTTP/DB/queue client (e.g., ); never rely on the OS or library default, which is often infinite.
No circuit breaker, wrap calls to each external dep in a circuit breaker (half open after a cooldown); fail fast with a cached/degraded response instead of queuing threads behind a dead service.

The breaker only trusts the dependency again after a probe call in the half open state succeeds.
Synchronous hot path calls to flaky deps, move non critical calls (analytics, notifications, enrichment) off the hot path into async workers/queues; keep your p99 decoupled from their uptime.
No retry with backoff, retry transient failures with exponential backoff and a hard max attempts cap; log each retry attempt so you can tell retries from new requests in traces.
Retry storms with no jitter, add full jitter  to every retry loop; synchronized retries after an outage re spike the dep at the exact moment it recovers.
Unversioned response shape changes, treat any removal or rename of a response field as a breaking change; add fields freely, but remove them only after a versioned migration.

Pre flight checklist.
New public route: has prefix and auth gating
Changing a response field: is it additive only, or does it need a new version + deprecation window?
POST endpoint that mutates state or money: idempotency key implemented and tested
Outbound HTTP/DB call: explicit timeout set, circuit breaker or fallback in place
Retry logic: exponential backoff + jitter + max attempts cap
Webhook receiver: HMAC signature verified before any processing
Rate limiter: per client limit at the gateway, 429 + Retry After returned
Error responses: no raw DB errors, stack traces, or internal IDs leaking to callers
Hot path dependency: is it synchronous and flaky? If yes, push it async


Part 9. Index.

Observability & On Call.
Gaps in logging and alerting cost nothing to close in advance and everything to discover at 3am during the one incident that mattered.

Logging & Tracing.
Logging everything at INFO, Use DEBUG for verbose internals, INFO for lifecycle events, WARN for recoverable anomalies, ERROR for actionable failures. Noisy INFO logs inflate ingestion costs and bury the signal you need in a real incident.
No logging in the error path, Every catch block and every non 2xx response must emit a structured log at ERROR or WARN. At minimum: error message, stack trace, request ID, and affected resource ID. Add it before you think you need it.
Unstructured (plaintext) logs, Emit JSON (or your platform's structured format) so fields are queryable without regex archaeology. At minimum: timestamp, level, service, message, and one correlation field. Tools like Pino, structlog, and zerolog make this the default.

Every field here is queryable directly, no regex archaeology needed to find failed checkouts.
No correlation/trace IDs across services, Propagate a trace id (W3C traceparent header or OpenTelemetry span context) at the edge and thread it through every downstream call and log line. Without it, cross service debugging is manual grep and guess.
No dashboard a non engineer can read during an incident, Maintain one incident time dashboard per service with user facing metrics front and center (error rate, p99 latency, request volume). If only the author can interpret it, it will not be open when it is needed most.

Alerting.
Alerting only on CPU and memory, not business metrics, Add alerts on user facing KPIs: order failure rate, payment errors, login failures, queue depth. Infrastructure metrics are lagging indicators; business metrics tell you users are hurting now.
Alerting on causes instead of symptoms, Alert on "checkout error rate 1% for 5 min" not "DB connection pool at 90%". Cause based alerts page prematurely and require diagnosis before you even know if users are affected; symptom based alerts skip straight to impact.
Alert fatigue from uncurated pages, Every alert that fires and is silently acknowledged without a ticket is training the team to ignore pages. Enforce a rule: every acknowledged alert either gets a runbook fix or a suppression with a linked issue. Audit and prune quarterly.
No threshold tuning pages on normal variance, Use multi window burn rate alerts (e.g., SRE Workbook error budget burn) or set thresholds to mean + 3 standard deviations over a stable baseline window. Never set a static threshold on the first day a metric exists.

On Call Readiness.
No runbook for the alert that just paged you, Every alert must link to a runbook in its body. The runbook needs: what this alert means, immediate triage steps (commands included), common root causes, and rollback procedure. Write the runbook before the alert ships.
No SLOs, so every prod argument is a vibes argument, Define error budget SLOs (e.g., 99.9% success rate over 30 days) before you argue about reliability. An SLO converts "is this bad enough to page?" into a yes/no based on budget burn, not feelings.
No on call handoff notes, End every shift with a written handoff: open incidents, anything unstable, alerts that fired and why, and any config or deploy that landed in the last 24h. A Slack thread pinned to the on call channel is sufficient; nothing verbal only.
No documented escalation path when you are stuck, The runbook must include an escalation section: who to call at tier 2 (with contact), when to escalate (e.g., "if not resolved in 30 min or blast radius X"), and how to loop in the on call manager. Define it before the incident, not during.

Pre flight checklist.
All log lines are structured JSON with trace id, level, service, and timestamp.
Every catch block and error path emits a log at WARN or ERROR.
Trace context (traceparent or OpenTelemetry) is propagated across every service boundary.
One incident dashboard exists per service; user facing metrics are above the fold.
Alerts fire on user facing symptoms (error rate, latency), not only infra causes.
Alerting thresholds are burn rate or baseline relative, not first guess static values.
Every alert links to a runbook with triage steps and rollback instructions.
SLOs and error budgets are defined and visible to the team.
Business metric alerts exist alongside infra alerts (payment errors, queue depth, etc.).
On call handoff notes are written at shift end, not skipped.
Escalation contacts and criteria are documented in the runbook before an incident starts.


Part 10. Index.

Dependencies & Supply Chain.
Every dependency is code you ship but did not write, cheap to vet upfront, catastrophic when a typosquatted package, unpinned bump, or abandoned maintainer compromises your build silently.

Adding & Pinning.
Adding a dependency for a 10 line utility, Inline the code instead; a dependency adds a transitive graph, license obligation, and ongoing maintenance burden that far outweighs copying 10 lines.
Unpinned version ranges (, ), Pin to an exact version in your manifest  and commit the lockfile; ranges mean a fresh or can silently change behavior between runs.

Exact version, no / range, paired with a committed, CI enforced lockfile.
No lockfile committed or enforced in CI, Commit / poetry.lock / Cargo.lock and add a CI step that fails if the lockfile is out of sync (, ).
Pulling latest base images, Pin to an image digest  so your container build is reproducible and cannot be silently replaced upstream.

Trust & Provenance.
Auto merging dependency update PRs without testing, Require at least your full test suite to pass before merging any bot generated update (Dependabot, Renovate); treat a dep bump as a code change, not a maintenance chore.
Trusting an npm/PyPI package without checking it, Before: check download trends on npmtrends.com, inspect the source repo, confirm the publisher identity matches, and run immediately after.
Skipping transitive deps and postinstall scripts, Run or to review the full dependency graph; audit postinstall / prepare hooks in package.json of new packages, arbitrary code runs at install time.
No SBOM or provenance record, Generate a Software Bill of Materials on every release (, syft, or GitHub's ) so you can answer "what exact versions did we ship?" after an incident.

Maintenance.
Stale dependencies carrying known CVEs, Run / / trivy in CI and block merges on high/critical findings; treat security debt like failing tests.
Depending on abandoned or single maintainer packages, Check last commit date, open issue velocity, and bus factor before adopting; prefer packages with multiple active maintainers or foundation backing.
No process when a dep is yanked or taken over, Maintain a documented runbook: subscribe to GitHub advisories for your dependencies, and define an SLA (e.g., critical CVE patched within 24 hours) before you need it.
Vendoring a fork and never tracking upstream security fixes, If you vendor or fork, create a recurring calendar task (monthly minimum) to diff against upstream CHANGELOG and backport security fixes; note the upstream ref in the vendored directory's README.
Using package popularity as a proxy for safety, Download counts reflect marketing, not security; a package with 10M weekly downloads has been typosquatted and taken over before, always verify publisher identity and inspect source regardless of popularity.

Pre flight checklist.
Adding a dep? Could you inline it in 20 lines? Check publisher, source, postinstall hooks, and before committing.
Versions pinned? Exact versions in manifest + lockfile committed + CI uses /.
Base images pinned to digest? not latest.
Dep update PR? Full test suite green before merge, no auto merge without tests.
Transitive graph reviewed? Run /; inspect any postinstall scripts in new packages.
SBOM generated on release? Can you answer "what exact versions shipped?" for this build?
/ in CI? High/critical findings block the build.
Package maintainer health checked? Last commit, multiple maintainers, no recent ownership transfer.
Vendored fork? Upstream security diff scheduled on calendar.


Part 11. Index.

Concurrency & Distributed Systems.
Concurrent and distributed bugs hide during development and surface only at production scale or under partial failure, the cost of doing it right is low; the cost of getting it wrong is a data corruption incident at 2 a.m.

Shared state & races.
Read modify write with no transaction or optimistic lock, Wrap in a DB transaction (BEGIN/COMMIT) or use optimistic locking ( and check rows affected = 1); never read then write in two separate round trips.
Long running transactions that hold locks, Keep transactions as short as possible; move expensive computation (API calls, heavy logic) outside the transaction boundary and only commit the final write.
Deadlocks from inconsistent lock ordering, Always acquire multiple locks in the same global order (e.g., by resource ID ascending) across all code paths; document the order and enforce it in code review.
Distributed locks without fencing tokens, A lock alone doesn't prevent a slow/resumed holder from writing after expiry; attach a monotonically increasing fencing token to every write and reject stale tokens at the storage layer (e.g., Redis + token in payload, or use Redlock only with fencing).

The fencing token lets storage reject the stale write from the client that already lost its lease.
Non idempotent retries that double write on partial success, Assign a caller generated idempotency key to every mutating request; the server deduplicates on that key so a retry is a no op rather than a second write.

Faulty assumptions.
Assuming machine clocks are synchronized, Never use wall clock timestamps for ordering events across nodes; use logical clocks (Lamport, vector) or a monotonic sequence from a single source of truth (DB sequence, Snowflake ID).
Assuming the network is reliable, Design every remote call to time out, retry with backoff, and handle partial responses; no call should block indefinitely (httpClient.timeout, circuit breaker).
At most once assumption on at least once queues, SQS, Kafka (at least once config), and most brokers can redeliver; write every consumer to be idempotent (check then skip, upsert, or dedupe table), never assume a message arrives exactly once.
Ignoring partial failure across multiple calls, When a multi step operation partially succeeds (some services OK, one down), handle the incomplete state explicitly: use sagas/compensating transactions or an outbox pattern rather than assuming all or nothing.

Throughput & scheduling.
Cron jobs with no overlap protection, Gate execution with a distributed lock or DB advisory lock (pg try advisory lock) at job start; skip the run if the lock is held rather than queueing a second copy.
No backpressure: fast producer + slow consumer OOMs, Bound every queue/channel; apply backpressure by blocking or dropping the producer when the buffer is full, and size the buffer to your memory budget, never let it grow unbounded.
Unbounded fan out that floods a downstream, Cap parallelism with a semaphore or worker pool (e.g., asyncio.Semaphore, goroutine pool); rate limit outbound calls to respect downstream capacity.
Non idempotent consumers under redelivery, Every consumer must tolerate receiving the same message twice: upsert instead of insert, use the message ID as a dedupe key, or track processed IDs in a seen set with a TTL.

Pre flight checklist.
Every read modify write is inside a transaction or uses optimistic locking with a version field.
Transactions contain no network calls or heavy computation.
All lock acquisitions across code paths follow the same global ordering.
Distributed locks carry a fencing token validated at the write target.
Every mutating API accepts and deduplicates an idempotency key.
No event ordering logic relies on wall clock time across machines.
Every remote call has an explicit timeout and bounded retry with backoff.
Queue consumers are idempotent; no assumption of exactly once delivery.
Multi step distributed operations have a defined rollback or compensation path.
Cron/scheduled jobs acquire a distributed lock before executing; duplicate runs skip cleanly.
All queues and channels have explicit capacity limits; producers block or drop at the bound.
Fan out parallelism is capped; downstream rate limits are respected.


Part 12. Index.

AI Generated Code.
A confident junior who never says "I'm not sure" just drafted your production handler, the cost of reading it carefully is five minutes; the cost of skipping that read is a silent bug in prod.

Trust & comprehension.
Accepting code you cannot explain line by line, Read every generated line before merging; if you can't explain what a block does, delete it and rewrite that part yourself or ask the model to re explain until you can.
Over trusting confident output as if confidence implied correctness, Treat AI output like a stranger's PR: it may be plausible sounding and still wrong; verify logic against docs, tests, or a manual trace, not tone.
Installing a dependency the model invented, Before, verify the package exists on the registry; hallucinated package names are a supply chain attack vector.
Copying generated SQL/regex/shell without reading what it does, Paste SQL into a read only explain plan, paste shell into shellcheck, paste regex into a test harness with known inputs before running anything.
Plausible but wrong queries or scope errors, For any generated query touching multiple tables or using window functions, manually trace the join path and verify the row scope; run a sanity check before a destructive follow up.

Safety gaps in generated code.
Missing error handling and input validation, After accepting generated code, audit every external input and every I/O call for missing guards; generators optimize for the happy path and routinely drop error branches.
Hardcoded or leaked secrets in generated snippets, Grep the output for key, token, secret, password, Bearer; move any value to env vars before the code ever touches version control.
Naive or absent auth checks in generated handlers, For every generated route or resolver, confirm there is an explicit auth/authz check at the entry point; models frequently omit middleware or generate it as a stub comment.
Silent data mutations, Read generated write paths (UPDATE, DELETE, upsert, patch) for side effects not mentioned in your prompt; add a log or audit trail if the mutation is non obvious to the next reader.
Code that subtly breaks an existing invariant, Before merging, cross reference generated code against your domain invariants (unique constraints, state machine transitions, cascades); models don't know your implicit rules.

Agent workflow guardrails.
No tests written for AI generated logic, Write at least one unit test for every non trivial generated function before merging; agents can pass their own made up assertions but not yours.
Not diffing everything the agent changed beyond the target file, Run and review the full diff, not just the file you asked about; agents routinely touch imports, configs, or lock files as side effects.
Letting an agent auto commit or auto merge its own output, Never grant an agent commit or merge permissions; all commits must go through your own review so you see exactly what ships.
Trusting agent claims of success without running the code, An agent saying "done, all tests pass" means nothing until you run the test suite yourself locally; agents frequently hallucinate green output.

Pre flight checklist.
Can explain every generated line, deleted what I can't
Verified all dependencies exist on the real registry
Read generated SQL/regex/shell; ran explain/shellcheck/test harness
Grepped output for hardcoded secrets; moved to env vars
Confirmed auth/authz check exists on every generated handler
Audited write paths for silent mutations or broken invariants
Wrote at least one test for non trivial generated logic
Ran, reviewed full diff, not just target file
Did not give the agent commit or merge permissions
Ran the test suite myself before calling it done


Part 13. Index.

Data Migrations & Backfills.
Migrations rewrite the live source of truth in place, the cost of doing it right is an extra hour; the cost of doing it wrong is a locked table, orphaned data, and a rollback with no clean path.

Schema changes.
Locking ALTER on a large live table, Use a tool like (MySQL) or pg repack / patterns (Postgres) that copy the table in the background; never run a bare on a table with significant row count during live traffic.
Adding a NOT NULL column with no default, Add the column as nullable first, backfill, add the constraint with (Postgres validates existing rows without a full rewrite if you've pre filled), then optionally add a default.
Creating an index without CONCURRENTLY, Always use; it builds the index without holding a write lock, at the cost of taking slightly longer.
Deploying code and schema change simultaneously, Deploy schema changes independently first (additive, backward compatible), then deploy the code that reads the new shape; never ship both in a single deploy step.
Skipping expand/contract, Follow the four phase pattern: (1) add new column/table, (2) dual write and backfill, (3) switch reads to new shape, (4) drop the old column/table only after all readers are gone.

The drop only happens after phase 3 is verified, never collapse the four phases into one deploy.
Renaming or dropping a column while readers still reference it, Use expand/contract: add the new name, migrate all read/write paths, verify zero references to the old name in code and queries, then drop it in a separate migration.

Backfills.
Backfilling with one giant locking statement, Batch by primary key range (e.g. ) with a configured batch size (1 000, 10 000 rows); never in one shot.
No idempotent, resumable batching, Write the backfill so re running a batch is safe (use an idempotency key or ); track the last processed ID so the job can resume from a checkpoint after a crash.

Batched by ID range, idempotent via the guard, and resumable from the last checkpoint.
No kill switch or pause between batches, Add a SLEEP or configurable delay between batches and a feature flag / env var that halts the job; this lets you throttle replication lag or CPU impact without a code deploy.
Backfilling under code that old code cannot read on rollback, Ensure the backfilled data shape is readable by the currently deployed version of the app before cutting over; if it isn't, the backfill must be deferred until rollback risk is gone.

Safety & reconciliation.
Irreversible destructive migration with no snapshot first, Take a table level backup or snapshot (e.g., RDS snapshot, ) before any DROP, mass DELETE, or data rewriting UPDATE.
No row count or reconciliation check after the migration, After every migration, assert: source row count == destination row count, spot check a sample of rows, and confirm no NULL/unexpected values in critical columns before closing the deploy.
Coupling schema change and code deploy into one irreversible step, Treat schema changes and code deploys as independent, separately reversible steps; each must be individually rollback able without forcing the other to also roll back.
No tested down migration or documented rollback procedure, Write and test the down migration before you run the up; document the exact rollback command sequence and who can approve it so the path is known before it's needed.

Pre flight checklist.
Schema change: uses CONCURRENTLY / online DDL tool, no bare on large tables
New NOT NULL column: added nullable first, backfilled, constraint applied separately
Expand/contract followed: add becomes backfill becomes switch reads becomes drop (never rename/drop while code references old name)
Code and schema deploy decoupled: schema is backward compatible before code ships
Backfill is batched: uses ID range chunks, idempotent, resumable from last checkpoint
Backfill has kill switch: configurable delay/pause between batches; flag to halt without redeploy
Backfill data readable by current deployed code: rollback stays safe after backfill starts
Snapshot taken: table backup exists before any destructive migration runs
Reconciliation queued: row count + spot check assertion runs after migration completes
Down migration written and tested: rollback procedure documented and verified before running up


Part 14. Index.

Local Dev & Environments.
The wrong environment mistake is one stray pointer or missing flag away at all times, cheap to guard against, catastrophic when it hits prod data.

Wrong environment guards.
Pointing local/dev at the prod database "just to check something", keep a read only replica or a named dev connection string; never paste a prod DSN into your local, even temporarily.
Prod credentials sitting on a developer laptop, credentials that touch prod belong in a secrets manager (AWS Secrets Manager, Vault, 1Password Secrets Automation); laptops get stolen and disk images leak.
Destructive scripts with no required / arg, gate every destructive script on an explicit flag; default to mode and print what would happen, requiring a second flag (e.g. ) to execute.
Testing in prod by accident with no environment confirmation, print the active environment name and DB host at script startup and require the operator to type the environment name back before any write begins.
Seed/fixture scripts that can run against prod, add a guard at the top: read DATABASE URL, assert it does not contain known prod hostnames, and abort with a clear error if it does.env hygiene.
Committing a real file to the repo, add  to before the first commit; use or a pre commit hook to block secrets patterns from being committed.
Sharing real secrets in Slack instead of a secrets manager, treat every Slack message as public; rotate any secret shared in chat immediately and link teammates to the secrets manager entry instead.
No so onboarding copies prod values, maintain a with every variable present but set to a placeholder (e.g. ); this is the contract, not the prod file.

Mirrors every real variable name so onboarding copies the contract, not real values.

Environment parity.
Staging that diverges from prod giving false confidence, run the same infra as code (Terraform, CDK, Helm) for staging and prod; treat a staging drift as a bug, not a convenience.
"Works on my machine": your data, network, and scale are not prod, test against a realistic data volume and network topology (containerized stack, seeded with prod shape data) before calling something done.
Shared dev databases that people silently stomp on, give each developer an isolated database (per developer Docker volume, per branch RDS clone, or Neon branch); never share a writable dev DB across multiple engineers.
Leaving feature flags on after testing, clean up feature flag state as part of the PR; flags are tech debt the moment the test is over; add a comment or ticket if the flag needs to persist.
Mock/stub config that masks a real integration failure, integration tests must have at least one layer that hits real external contracts (contract tests, VCR cassettes against the real API in CI); stubs only test suites give false green.

Pre flight checklist.
Env pointer verified, confirm DATABASE URL / connection string is dev/staging, not prod, before any destructive command.
No prod creds on laptop, check that secrets come from a secrets manager, not a local file with real prod values.
Destructive script has guard, confirm the script requires an explicit env arg and defaults to dry run.
not staged, run and confirm no or secret files are in the commit.
up to date, any new variable added to is mirrored as a placeholder in.
Staging parity checked, confirm staging infra matches prod for the surface area you're deploying to.
Feature flags cleaned up, no leftover test flags in the branch.
Integration layer tested against real contract, at least one test path hits the real integration, not just a stub.


Part 15. Index.

Estimation & Communication.
Status and estimates are how an org plans around you, surfacing a slip one day late costs ten days of downstream re planning; getting it right costs five minutes.

Estimates.
Treating an estimate as a promise, Give a range with an explicit best/likely/worst, e.g. "3, 5 days if auth is stable, 8 if not." Never quote a single number without also quoting its confidence level.
Estimating without naming assumptions, List the two or three load bearing assumptions before the number lands: "This assumes the API contract is frozen and no migration is needed." If an assumption breaks, the estimate resets, and everyone already knows why.
Agreeing to scope in a meeting without thinking it through, Say "let me sanity check the size and confirm by EOD" before committing. A 30 minute offline review prevents a week of overrun.
Saying yes to everything instead of 'yes, and here's what drops', When asked to add scope, name what gets deprioritized: "Yes, I can add X, that pushes Y to next sprint. Is that the right trade?" Force the tradeoff to be made explicitly, not silently absorbed.

Proactive Signals.
Going dark on a task when status updates are cheap, Send a one liner every 1, 2 days on anything longer than a day: "Still in flight, on track / blocked by Z." Silence reads as risk.
Not flagging slippage or risk the moment you see it, The moment you suspect you'll miss a date, say so. "I'm seeing X; current estimate is now Y" is recoverable. Surprising people at deadline is not.
Surprising your manager instead of pre warning them, If something is going sideways, tell your manager before they hear it from someone else. A pre warning is a gift; a surprise is a liability.
Staying stuck for hours to avoid a five minute question, Set a personal time box (e.g. 30 minutes of genuine effort). If you're still blocked, ask, and lead with what you already tried.

Legibility.
Asking for help without 'I tried X, saw Y, expected Z', Always structure asks as: what you tried, what you observed, what you expected. This filters trivial answers and gets you unblocked faster.
Not writing decisions down in ADRs or postmortems, Any non obvious decision that took more than an hour to reach belongs in an ADR. Any outage that cost more than an hour to resolve belongs in a postmortem. Future you and future teammates pay the debt otherwise.
Not making work legible to non technical stakeholders, Strip jargon; lead with impact: "The cache change cuts p99 latency from 800 ms to 120 ms" beats "we added Redis." Translate before you send, not after you're asked.
Burying the risk or ask at the bottom of a wall of text, Put the ask or blocker in the first sentence. Background and detail follow. Readers skim; the critical bit must survive a three second scan.
Reporting only progress, never the remaining unknowns, End every status update with: "Known unknowns remaining: list." Progress without unknowns is half a picture and breeds false confidence.

Pre flight checklist.
Estimate is a range, not a point, assumptions named inline.
Any new scope commitment got a 30 minute offline sanity check first.
Named what drops when saying yes to something new.
Sent a status signal in the last 1, 2 days on anything in flight.
Flagged slippage or risk as soon as it appeared, no delay.
Didn't stay blocked more than 30 minutes without asking for help.
Help request includes: tried X, saw Y, expected Z.
Non obvious decisions written into an ADR; outages into a postmortem.
Stakeholder update leads with impact, not implementation.
Ask or blocker is the first sentence, not the last.
Status update names remaining unknowns, not just progress.


Part 16. Index.

Personal & Career Hazards.
The career landmines compound silently over years, the heroics, blame, and context hoarding that look productive today are exactly what burn you out and cap your impact.

Sustainability.
Heroics over sustainability until trust becomes burnout, Default to sustainable pace: scope down, push back on unrealistic deadlines, and name the tradeoff explicitly ("I can ship X by Friday or Y by next week, not both"). Trust built on heroics is fragile and demands perpetual escalation.
No boundaries and never taking time off, Block PTO in the calendar and actually disconnect; set an OOO with a named backup. If the system breaks without you present, that's a design flaw to fix, not a badge of honor.
Tying your identity to the code you wrote, Treat your code as the team's asset, not your monument. Welcome rewrites and deletions of your work; if a refactor deletes 500 lines you wrote, that's a win.
Ignoring operational and on call work where trust is built, Rotate on call willingly and carry pages to completion. Ops work is where cross team trust is earned and where you learn what your architecture actually costs at 3 AM.

Blame & Learning.
Skipping postmortems on incidents you caused, Write the postmortem yourself when you caused the incident; own the timeline, publish it, and drive the action items to done. Silence after an outage destroys more trust than the outage itself.
Accepting "human error" as a postmortem root cause, Push every postmortem past "human error" to the system condition that made the error easy to make: missing guard rail, absent runbook, no staged rollout. The fix is always structural, never "be more careful."
Blaming individuals instead of the system that allowed it, In retros and postmortems, redirect from "who" to "what": what process, tooling, or review gap made this failure mode reachable? Name the system fix, assign an owner, set a due date.

Leverage & Influence.
Working on what's interesting over what's important, Before starting new work, ask: "Is this on the critical path for the team's current objective?" If not, park it or raise it in planning. Interesting work that doesn't matter is a career trap.
Not building relationships outside your team, Block 30 minutes a week for skip levels, cross team 1:1s, or Slack conversations with adjacent engineers. Technical influence travels through relationships, not PRs.
Optimizing individual output over team output, Measure yourself by team throughput, not personal story count. Unblocking a teammate stuck for a day is usually higher leverage than shipping your next ticket.
Hoarding context and becoming a bus factor liability, Write things down immediately: decisions in ADRs, tribal knowledge in runbooks, onboarding steps in the repo wiki. If you are the only person who can answer a question, that is a bug, not seniority.
Chasing the seductive rewrite over the boring unblock, Default to incremental improvement (expand/contract, strangler fig) over full rewrites. Before proposing a rewrite, document the specific measurable problems it solves and get alignment; rewrites that lack a forcing function rarely ship.
Never mentoring, so your leverage stays capped at your own hands, Actively pair with at least one junior or mid engineer per quarter: assign them real work with real stakes, give structured feedback on PRs, and celebrate when they outgrow needing you.

Pre flight checklist.
Sustainability, Am I doing this because it's the right call, or because I'm afraid to say no? Is there a backup who can own this while I'm out?
Boundaries / identity, Would I be defensive if this code were deleted tomorrow? If yes, recalibrate.
On call, Have I closed every page I carried, not just acknowledged it?
Postmortem, Did I publish a postmortem and get past "human error" to a structural fix with an assigned owner?
Blame, Am I naming a person or a system gap? Only system gaps get action items.
Priority, Is what I'm about to start on the team's critical path?
Relationships, Have I talked to anyone outside my team this week?
Team output, Is there a blocked teammate I should unblock before starting new work?
Bus factor, Is this decision, context, or runbook written down somewhere others can find it?
Rewrite vs. unblock, Have I written down the specific measurable problems this rewrite solves and gotten alignment?
Mentoring, Do I have at least one person I'm actively growing right now?


Part 17. Index.

Mental Models to Internalize.
These reflexes are cheap to form and catastrophic to skip, internalizing them means you default to the safe move before you even name the specific risk.

Before destructive action.
Blast radius first, Before acting, enumerate what breaks if this is wrong: which services, data, users, and downstream systems are affected. If you can't answer, stop and map it.
Two way vs one way doors, Move fast on reversible decisions (feature flags, config changes, additive migrations); apply deliberate review to irreversible ones (drops, deletes, public API breaks, billing changes).
Calibrated friction, Let caution scale with. A one line rename in a dev branch warrants no ceremony; a schema drop in prod warrants a runbook, a reviewer, and a rollback plan.

Caution scales with blast radius times irreversibility, not with how simple the change looks.
Reversibility beats blast radius, When two paths achieve the same goal, always take the undoable one, even if it costs an extra step (e.g., soft delete before hard delete, rename before drop).
Secure the way back before you take the risk, Snapshot, backup, or branch first. Never begin a destructive operation without a tested rollback path (pg dump, feature flag off switch confirmed working).

Before changing existing systems.
Make the change easy, then make the easy change, Refactor the structure first (extract, rename, decouple) in a separate commit, then land the behavior change. Mixed refactor+behavior diffs are where bugs hide.
Chesterton's Fence, Don't remove code, config, or behavior you don't understand. and grep the issue tracker before deleting anything that looks dead, it probably isn't.
You are not the user, Your local machine, seed data, and account permissions are not prod. Test against a staging environment with production like data volume, permissions, and network topology before shipping.
Least astonishment, If a function's behavior would surprise a competent reader of its name and signature, it is a bug. Rename, split, or document it; don't ship surprising behavior as "intended."

Designing for safety.
Least privilege, Every credential, service account, and IAM role gets only the permissions it needs for its exact job. Never reuse a broad credential for a narrow task; scope tokens at creation time.
Defense in depth, Design each layer (auth, input validation, DB constraints, network policy) as if every other layer is already compromised. Never rely on a single gate.
Fail closed, not open, When a policy check errors or a config is missing, deny by default. An outage is recoverable; a security hole from an open default may not be.
Make illegal states unrepresentable, Encode invariants in types, not runtime checks: use enums over stringly typed strings, non nullable fields over nullable + assertion, branded types over bare primitives.
The boring choice is usually right, Prefer the well understood tool with known failure modes (Postgres, S3, Redis, a proven queue) over the novel one. Known failure modes mean faster diagnosis and existing runbooks.
Design for the rollback, not just the rollout, Before merging, verify the deploy can be reversed: migration has a down script, feature flag disables the path, old binary is compatible with the new schema (expand/contract pattern).
Idempotency by default, Assume every operation runs at least twice (retries, duplicate webhooks, at least once queues). Use idempotency keys, and check then act patterns so double execution is safe.

Pre flight checklist.

Before any risky action, scan these:
Blast radius mapped, do you know what breaks if this is wrong?
Door type confirmed, reversible or not? If not, is review/approval done?
Way back secured, snapshot/backup/branch taken and rollback tested?
Fence checked, do you understand why the thing you're removing exists?
Prod parity verified, tested against prod like data/permissions, not just local?
Privilege scoped, credentials/roles narrowed to minimum needed?
Fail closed confirmed, error path denies, not permits?
Rollback path exists, down migration written, flag toggle confirmed, old binary compatible?
Idempotency held, safe if this runs twice?
