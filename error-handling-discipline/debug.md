# Error Handling as a Discipline: Debugging at Staff Level

> Debugging *this* layer is not "find the exception." It's diagnosing the failures your error handling itself created or hid — the swallowed catch, the leaked boundary, the retry that became a storm, the partial write that left the system half-committed. The bug is rarely where the stack trace points; often there is no stack trace at all.

Most debugging guides teach you to read a crash. This one teaches you the harder skill: debugging a system whose error *handling* is the problem. When error handling is done as a discipline, the characteristic bugs are not "the code threw" — they're "the code caught, and then lied," "the code retried, and then duplicated," "the code failed halfway, and then pretended it hadn't." These failures don't crash loudly; they degrade quietly, and the evidence is often the *absence* of a signal rather than its presence. That inverts the usual debugging instinct, and this page is about that inversion.

## How this layer fails

Error handling has its own taxonomy of failure modes — distinct from the domain bugs the handlers were guarding against. Learn to name these on sight:

- **The silent swallow.** An error occurred, a catch block ran, and no signal survived (L07). The symptom is *nothing* — a missing row, a wrong invoice discovered weeks later, a webhook that never fired. This is the defining failure of the discipline because it's invisible by construction: you cannot grep for what was never logged.

- **The masked failure.** A catch block returned a sentinel — `null`, an empty array, a `defaultValue` — that the caller can't distinguish from a legitimate result. The failure is *present in the data* but *absent from the errors*, so it reads as a business outcome. "Why is this customer's cart empty?" turns out to be "the fetch blew up and we returned `[]`."

- **The boundary leak.** An internal error escaped through a module, API, or process boundary without translation (L05) — a database driver's exception surfacing in an HTTP response, an internal stack trace shipped to an external client. The symptom is a failure whose *shape* belongs to a layer the caller shouldn't even know exists.

- **The retry storm.** A retry with no cap, no backoff, and no idempotency (the retry-and-idempotency rung) turns one transient blip into a self-inflicted flood — the same failing call hammered thousands of times, saturating the very dependency that was briefly sick, and often *duplicating* the side effect on the attempts that partially succeeded.

- **The cascade.** One slow or failing dependency, uncontained by timeout or circuit breaker (L08), exhausts a caller's thread pool or connection budget, which makes *that* service slow, which exhausts *its* callers — a total outage assembled from one degraded component. The symptom is "everything is down," which is the least useful symptom there is.

- **The partial failure.** In a distributed workflow, "it failed" isn't binary (the distributed-partial-failure rung): step 3 of 5 succeeded, step 4 failed, and now the system is in a state no single service believes it's in — money moved but the order didn't, inventory reserved but payment didn't. The symptom is *inconsistency between services*, not an error in any one of them.

- **The wrong safe default.** A handler that didn't know what happened chose fail-open where it should have failed closed (L06) — a permission check that errored and *allowed* access, a rate limiter that errored and *let the request through*. The symptom is a security or integrity incident with a clean error log, because the code "handled" it — just in the dangerous direction.

- **The lost cause chain.** A wrapper caught an error and rethrew a generic `Error('operation failed')`, severing the original type and stack (L07 pitfall). The symptom is an upstream handler that receives strictly less information than the original failure carried — a real bug reduced to a shrug.

## The triage sequence

The first fifteen minutes have an order, and the order is not arbitrary. It's built to answer the most decision-changing question first and to avoid the trap of reading noise before signal.

1. **Blast radius before root cause.** *First* look: is this one user, one operation, one tenant — or everything? Check the top-level error-rate metric and the SLO burn rate. This single fact reorders everything after it: a fleet-wide fast burn means you're heading for rollback/mitigation (see "When to stop"), while a single-user report means you have time to read logs carefully. You decide *how much time you have* before you spend any of it.

2. **New or known.** *Second*, open the error-tracking platform sorted by new-groups-since-the-last-release. A brand-new error group timestamped to a deploy is a root cause handed to you for free — you can often skip the entire rest of this sequence and go straight to rollback. If it's a known group whose rate jumped, you're hunting a regression or a load change, not new code.

3. **Correlate one real instance.** *Third*, take a single failing correlation/trace ID and follow it end-to-end: the log line (does it even exist? its absence is itself a finding), then the trace (which span carries the error status, which hop timed out). One fully-traced instance teaches you more than a hundred aggregate error lines, because it shows you the *path*, not just the *volume*.

4. **Check the quarantine.** *Fourth*, if any async work is involved, look at DLQ depth and read one dead-lettered record. Rising DLQ depth is often the *only* honest signal for failures that already left the hot path — and an *empty* DLQ during vanishing work is the worse finding (a consumer acking what it can't process).

The *why* of this order: steps 1–2 are cheap, high-information, and decision-changing — they tell you whether to mitigate or investigate, and often hand you the cause outright. Steps 3–4 are where you spend real time, and you only earn the right to spend it once steps 1–2 have told you that investigation (not immediate rollback) is the correct move. Reading logs first — the instinctive move — is exactly wrong during a cascade, where the logs are a self-referential blizzard of downstream errors blaming each other.

## Localizing the fault

The core question of debugging is always "how do I cut the search space in half?" This domain has its own bisection strategies, because the search space is often *time* or *topology*, not lines of code.

- **Bisect on the deploy timeline.** The single sharpest cut: "when did this start?" Tie error groups to release versions. If a group's first occurrence sits three minutes after release 1.4.2, you've bisected thousands of lines down to one diff without reading any of them. This is why release-tagged error tracking earns its keep — it turns "somewhere in the codebase" into "in this deploy."

- **Bisect the call chain with the trace.** For a cross-service failure, the trace *is* the bisection. The error status propagates up the span tree; walk to the *deepest* span that carries it and you've isolated the originating hop — everything above it is just faithfully reporting a child's failure. The frame where an error's *shape* changes (an internal exception becoming an HTTP 500) is your boundary-leak (L05) site, visible by eye.

- **Bisect signal presence against the pipeline.** When the question is "why don't we see this error," walk the observability chain one stage at a time: does the catch site call the wrapper? does the wrapper's log reach the aggregator? does the counter reach the metrics backend? does the alert rule evaluate? The gap is at the first stage that goes dark — and it's frequently *infra wiring* (an exporter, a log shipper, a network policy), not application code, which is precisely the gap unit tests can't see.

- **Bisect the workflow by reconstructing state.** For a partial failure, don't hunt for an exception — *reconstruct the intended sequence of side effects* and check each one's persistence: did the charge land? the order write? the inventory decrement? the confirmation? The step where reality diverges from the intended sequence is your failure point, and it's usually the boundary *right after* the last successful side effect — the place a saga's compensating action should have fired and didn't.

- **Bisect by containment boundary.** When "everything is down," don't debug everything — use your bulkheads and circuit breakers as bisection lines. Which breakers are open? Which pools are exhausted? The *first* dependency to go unhealthy, chronologically, is the source; everything that failed after it is collateral. The breaker dashboard is a map of the blast radius, and the earliest-open breaker is ground zero.

## The hard bugs

Every domain has its nightmare bugs — the ones that resist the standard sequence. Here are the classics of error handling and how a staff engineer corners each.

- **The Heisenbug that vanishes when observed.** You add a log line to catch the silent failure and it stops happening — because the log call changed timing just enough to close a race, or because the very act of `await`ing to log serialized two operations that were previously concurrent. *Corner it* by instrumenting *without* changing timing: emit to a counter (cheap, non-blocking) rather than a synchronous log, capture into a ring buffer you inspect after the fact, or add the observation at a boundary that was already synchronous. Never let your probe alter the physics of the thing you're probing.

- **The prod-only failure.** The error handling works perfectly in every environment except production, because production has the real infra: the log shipper that's actually dropping error-level events under load, the sampling policy that discards the rare failure *because* it's rare, the network policy silently eating the metric export. *Corner it* by trusting the verification discipline over the code review — inject a real fault in a prod-identical staging environment and watch the whole chain fire (or fail to). The bug lives in the wiring between components, which only exists in real environments.

- **The retry-storm resonance.** A dependency blips for two seconds; every caller retries simultaneously; the synchronized retry wave keeps the dependency down; it comes up, everyone retries again, it goes down again — a self-sustaining oscillation that outlives the original blip by hours. *Corner it* by looking at request *timing distribution*, not error count — a storm shows as a spiky, synchronized pattern, not steady load. The fix is in the retry policy (jitter, backoff, a cap, a circuit breaker), and the *diagnosis* is recognizing that the system is now failing itself, the original trigger long gone.

- **The idempotency double-tap.** A retry succeeded — twice. The first attempt actually completed the write but the response was lost, so the retry ran it again: two charges, two shipments, two rows. *Corner it* by searching for *duplicated side effects* keyed by the same logical operation ID, not for errors — because there *is* no error; both attempts "succeeded." This bug hides in the success logs. The tell is a duplicate where the business invariant says there should be exactly one, and the cause is always a non-idempotent write behind a retry.

- **The clock-skew expiry.** An error handler that fails-closed on "token expired" starts rejecting valid requests because one host's clock drifted, or a retry's backoff computes a negative delay across a leap second, or a DLQ's "retry after" timestamp is compared against a different timezone. *Corner it* by suspecting time whenever a failure correlates with a *specific host* or a *specific wall-clock moment* rather than with input — and by comparing the timestamps *across* the machines involved rather than trusting any one of them.

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves the hour you'd otherwise spend debugging the messenger.

- **The loudest stack trace is usually the victim, not the culprit.** In a cascade, the service screaming most in the logs is typically the one *furthest downstream* — the one whose pool exhausted last. The actual source is the quiet dependency that went slow first and never threw a dramatic error at all. Chasing the loudest trace walks you away from ground zero.

- **A clean error dashboard means "we surfaced no errors," not "there were none."** Error-tracking platforms see reported exceptions; they are blind to swallowed ones (L07). A green board during a customer-reported outage is a *signal of a silent-failure gap*, not evidence of health. The absence of errors on the dashboard, paired with real user pain, is one of the strongest tells that something is being buried.

- **"It's the database" is the default scapegoat for a timeout.** A slow response upstream gets blamed on the database because the database is where slow things live in everyone's mental model. Frequently the real cause is a missing timeout letting a *different* dependency hang, a connection pool exhausted by a retry storm, or a lock held by a partial-failure transaction that never committed or rolled back. Verify *which* resource is actually saturated before accepting the database confession.

- **The error type you caught is not always the error that happened.** An over-broad `catch (Exception)` that reports a generic message throws away the distinction between "malformed input" and "dependency down" (L07 pitfall). The reported error_type points everyone at the wrong subsystem. Distrust a suspiciously generic error label; the real type was often lost at the catch, not at the source.

- **"The retry fixed it" hides the bug instead of solving it.** When a bounded retry silently succeeds on the second attempt, the incident *resolves itself* and everyone moves on — but the underlying flakiness is still there, now masked by the retry, accumulating until the day both attempts fail together. A failure that "went away on retry" is a deferred incident, not a closed one.

## When to stop debugging

The hardest staff judgment in this discipline is knowing when to *stop* root-causing and start *stabilizing* — because root cause is satisfying and downtime is expensive, and the two pull opposite directions.

**Mitigate first when the blast radius is still growing.** If step 1 of triage showed a fleet-wide fast burn — the error budget draining in hours, not days, and the graph still climbing — you stop investigating and you stabilize *now*. The decision rule is blunt: *the cost of continued impact exceeds the value of understanding it in this moment.* Root cause keeps; a hemorrhaging SLO does not.

**Prefer the reversible mitigation.** The staff move is to reach for the safest lever that shrinks the blast radius: roll back the suspect deploy (especially when step 2 handed you a new error group tied to a release — that's a rollback you can justify in one sentence), open a circuit breaker to shed load off a drowning dependency, feature-flag off the failing path, or fail *closed* on a security-adjacent path where the safe default is to deny (L06). Each of these buys time without requiring you to first understand the bug — which is the entire point.

**Preserve the evidence while you stabilize — this is the part people botch.** Mitigating must not destroy the crime scene, because you still have to root-cause it afterward. Before you roll back or restart, *capture*: snapshot the current metrics and the SLO burn graph, save the log query that shows the failing instances, export or note the trace IDs of a few representative failures, and — critically — *drain the DLQ to a saved location rather than clearing it*, because those quarantined messages are often the only surviving record of what actually failed. Restarting a process to clear a bad state wipes in-memory evidence; a rollback erases the version that reproduced the bug. Grab what you need *first*, then pull the lever.

**Resume root cause once the bleeding stops — and close the loop.** After the SLO stops burning, root-causing becomes a calm ticket instead of a frantic hunt, worked against the evidence you preserved. And the discipline's final rung (org-level-standard-and-feedback-loop, L10) demands the loop actually close: the incident feeds back into the taxonomy (a new error type named), the envelope (a new field that would have made triage faster), the lint rules (a new bad shape blocked from merging), or the policy (a threshold tightened). A root cause that doesn't change the system is entertainment; a root cause that revises the standard is the discipline doing its job.

## See also

- [./tools.md](./tools.md) — the instrument panel these debugging moves drive, and the setup that makes them possible before the incident.
- [./concepts.md](./concepts.md) — the rung-by-rung route up, from naming a single failure to authoring an org-wide standard.
- [./lessons/L07-no-error-dies-silently.md](./lessons/L07-no-error-dies-silently.md) — the observability guarantee underneath every "why can't I see this failure" bug on this page.
- [./lessons/L08-containing-blast-radius.md](./lessons/L08-containing-blast-radius.md) — timeouts, circuit breakers, and bulkheads: the containment that turns a cascade into a degraded feature.
- [./lessons/L09-partial-failure-distributed.md](./lessons/L09-partial-failure-distributed.md) — sagas, dead-letter queues, and poison-message handling for the partial-failure bugs.
- [../incident-response/_index.md](../incident-response/_index.md) — what happens once mitigation is underway: roles, comms, and the postmortem that closes the loop.
- [../debugging/_index.md](../debugging/_index.md) — the general-purpose systematic-debugging discipline these domain-specific moves specialize.
- [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md) — turning an error-rate metric into a burn-rate alert that tells you when to stop debugging and start stabilizing.
