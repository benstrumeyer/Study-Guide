# Release Management — Feature Flags & Safe Deploys — Dictionary

Every term used across the ten-rung ladder, defined in plain English so you can read any lesson without stopping to Google a word.

---

- **A/B testing / experimentation infrastructure**: A system that routes users into variant groups (A, B, sometimes more) and measures which variant performs better on a target metric. Shares machinery with feature flags — targeting rules, bucketing, and assignment — but is driven by statistical hypothesis testing rather than operational rollout goals.

- **Abort criteria**: Pre-agreed numeric thresholds that, when crossed during a rollout, trigger an automatic or mandatory-human rollback. Examples: error rate exceeds 1 %, p99 latency climbs above 800 ms, or a business KPI drops more than 5 % relative to baseline. Defining these before a deploy removes the ambiguity of "is this bad enough to roll back?" in the heat of an incident.

- **Additive change**: A schema or API change that only adds new columns, fields, or endpoints without removing or altering existing ones. Additive changes are safe to deploy to a live system because old code simply ignores the new parts it doesn't know about.

- **API versioning**: The practice of giving each breaking revision of a public API interface a distinct identifier (commonly a URL path segment like `/v2/` or a request header) so that old and new consumers can coexist during a transition period without either being broken.

- **Attribute-based targeting**: Evaluating a feature flag by inspecting structured properties of the requesting context — user role, account plan, country, device type, etc. — rather than rolling out by raw percentage. This lets you precisely define who sees a feature before you broaden the rollout.

- **Automated canary analysis (ACA)**: A system that compares metric time series between the canary (new version) and the baseline (old version) automatically, scores the comparison, and emits a pass/fail signal that can trigger promotion or rollback without human intervention. Reduces the latency and cognitive load of canary supervision at scale.

- **Backfill**: The process of populating a new column or table with data derived from existing rows after the column has been added to the schema. Backfills on large tables are typically run in batches to avoid a long-running transaction that would lock the table or exhaust resources.

- **Backward compatibility**: The property of a new version of code, schema, or API that allows older clients or dependents to continue working unchanged. A service is backward-compatible when deploying the new version doesn't require simultaneously updating every consumer.

- **Baseline vs canary comparison**: The act of measuring the same set of metrics on the old version (baseline) and the new version (canary) during the same time window and comparing them — ideally controlling for traffic mix, time-of-day effects, and other confounders — to determine whether the new version is better, worse, or equivalent.

- **Bake time**: The deliberate waiting period after a partial rollout during which you observe metrics before expanding further. Bake time lets slow-surfacing problems (memory leaks, queue backlogs, rare error paths) accumulate enough signal to be detectable.

- **Batched backfill**: Running a data backfill in small, bounded chunks (e.g., 1000 rows at a time with a sleep between batches) rather than as a single bulk operation. This limits lock contention, replication lag, and memory pressure on a live database.

- **Beta cohort**: A named group of external users — typically volunteers or invited customers — who agree to receive new features before general availability. Beta cohorts are a ring between internal/dogfood users and the full user population.

- **Big-bang launch**: A deployment model where all users receive a new feature simultaneously at a single moment. Big-bang launches maximize coordination effort and risk because there is no gradual exposure, no partial rollback lever, and no bake time.

- **Blast radius**: The scope of users or systems affected if a newly deployed change causes a failure. Smaller blast radius means fewer people experience an outage before it is caught; progressive delivery strategies exist primarily to shrink blast radius.

- **Blast radius vs deploy frequency**: The inverse relationship between how often you deploy and how large any single deployment's blast radius tends to be. Deploying small changes frequently limits the blast radius of each individual change; infrequent big-batch deploys accumulate risk and create larger blast radius per event.

- **Blue-green deploy**: A deploy strategy that maintains two identical production environments (blue = current live, green = new version). Traffic is switched from blue to green in one cutover, and blue remains warm for an instant rollback. Requires double the infrastructure capacity during the switchover window.

- **Bucketing key**: The stable identifier — usually a user ID, session ID, or device ID — fed into the consistent hashing function that determines which variant a given request receives. Using a stable key ensures the same user always lands in the same bucket.

- **Business KPI**: A key performance indicator measured in business terms — conversion rate, revenue per session, checkout completions, subscription activations — as opposed to purely technical metrics like error rate. Business KPIs are the ultimate arbiter of whether a release was successful.

- **Cache invalidation on rollback**: The problem that arises when a rollback redeploys old code but cached data (in CDN, Redis, in-process caches) was written in the new format. Old code reading new-format cache entries may behave incorrectly; teams must either flush caches on rollback or ensure cache values are always backward-compatible.

- **Canary deploy**: A deploy strategy that routes a small slice of live traffic (the "canary") to the new version while the rest continues on the old version. The small percentage limits blast radius while providing real-user signal, and the deployment can be halted or reversed if metrics degrade.

- **Change window**: A scheduled, pre-announced time interval during which changes may be applied to production. Common in regulated industries or operations-heavy organizations to limit the blast radius of incidents by ensuring human responders are available and no other changes are in flight simultaneously.

- **CI/CD pipeline (build-to-ship bridge)**: The automated chain of steps — compile, test, lint, package, publish artifact, deploy to environments — that converts a code commit into a running production deployment. It is the mechanical spine that makes frequent, reliable releases practical.

- **Coexistence window (old + new versions serving)**: The period during a rolling or blue-green deploy when both the old and new versions of a service are simultaneously handling production requests. Any shared resource — database schema, message queue format, cache structure — must be readable and writable by both versions during this window.

- **Concurrent index build**: Building a database index without holding a full table lock for the duration of the operation. Most modern databases offer a non-blocking index build mode that allows reads and writes to continue, at the cost of taking longer to complete.

- **Connection draining**: The process of allowing in-flight requests to a server instance to complete before removing that instance from the load balancer pool during a rolling deploy. Without connection draining, removing an instance mid-request causes user-visible errors.

- **Consistent hashing**: A deterministic function that maps an input key (like a user ID) to the same bucket value every time it is evaluated, regardless of which server or service instance performs the evaluation. Consistent hashing is what makes flag assignments sticky across requests.

- **Correlated failure**: A failure mode where the canary and the baseline degrade simultaneously for the same external reason (a shared upstream dependency, a network event, a time-of-day traffic pattern) rather than because of the new code. Correlated failures can cause automated canary analysis to incorrectly pass or incorrectly fail a rollout.

- **Dark launch / dark code**: Deploying new code to production in a state where it cannot be reached by users or is explicitly suppressed by a flag set to off. Dark code is present on all servers but produces no user-visible behavior until deliberately enabled.

- **Database migration**: Any change to the structure or content of a production database, including adding or dropping columns and tables, renaming fields, changing data types, or transforming existing rows. Migrations are risky under continuous deployment because old code and new code may run simultaneously against the same database.

- **Default-off / fail-safe default**: Configuring a feature flag so that it evaluates to "disabled" when the flag-management service is unreachable, returns an error, or has no rule matching the current context. Fail-safe defaults prevent an infrastructure outage from accidentally enabling half-finished features for all users.

- **Dependency ordering (producer/consumer)**: The sequencing rule that, when two services share a contract (API, event schema, database), the service that adds new capabilities (producer) must deploy first, and the service that begins consuming those capabilities (consumer) deploys second. Reversing the order causes runtime errors.

- **Deploy**: The mechanical act of copying new software artifacts onto servers and starting them. A deploy is a purely operational event that says nothing about which users can see or use the new behavior.

- **Deploy fear**: The organizational anxiety that causes teams to delay or batch deploys because each deploy is treated as a risky, all-or-nothing event. Deploy fear is a symptom of conflating deploy with release and of lacking fast rollback mechanisms.

- **Deploy strategy**: The pattern by which a new artifact is distributed across server instances and traffic is shifted to it. Common strategies include recreate, rolling, blue-green, and canary, each with different tradeoffs around downtime, cost, and rollback speed.

- **Deploy vs. release (decoupling)**: The architectural and organizational separation of "the code is running on servers" (deploy) from "users can access the new behavior" (release). Decoupling the two via feature flags means a broken new feature can be switched off instantly without redeploying, eliminating the conflation that creates deploy fear.

- **Double capacity**: The infrastructure cost incurred during a blue-green deploy, when both the old (blue) and new (green) environments must be fully provisioned and running simultaneously before traffic is cut over.

- **Dual-read**: Reading a value from both the old and new data locations during an expand/contract migration, preferring one source but falling back to the other. Dual-read ensures no data is lost when the migration is partially complete.

- **Dual-write**: Writing the same data to both the old and new schema locations simultaneously during an expand/contract migration. Dual-write keeps both representations in sync so that old code (reading the old location) and new code (reading the new location) both see current data.

- **Error budget**: The complement of an SLO — the allowable quantity of failure before the objective is breached. A team whose error budget is healthy can take on riskier releases; a team burning through its budget fast should slow down and stabilize.

- **Error rate**: The fraction of requests (or operations) that return an error response, divided by total requests in a time window. Error rate is the most common primary guardrail metric for a canary analysis because it is fast to measure and directly signals broken behavior.

- **Event-schema versioning**: The practice of tagging messages on a message bus or event stream with a schema version identifier so that consumers can parse older and newer message formats without breaking. Critical when producers and consumers deploy independently.

- **Expand/contract (parallel change)**: A three-phase database migration pattern: (1) expand — add new structures while keeping old ones; (2) migrate — run application code that writes to both and backfills old data to new structures; (3) contract — remove the old structures once no running code references them. Avoids the need for a simultaneous code + schema deploy.

- **Experiment flag**: A feature flag configured to split users into statistical groups for an A/B test, where the goal is to measure a causal effect of the variant on a business metric rather than to roll out a feature operationally. Experiment flags have defined start/end dates and require statistical analysis before a winner is chosen.

- **Exposure (blast radius)**: The proportion of traffic or users currently receiving the new code or feature variant. A 1 % canary has 1 % exposure; full rollout has 100 % exposure. Exposure and blast radius are two ways of describing the same quantity.

- **Fail closed vs fail open**: The behavior of a system when its dependencies fail. Fail closed means default to the restrictive/safe state (feature off, access denied, request rejected). Fail open means default to the permissive state (feature on, access granted, request allowed). For feature flags, fail closed (default-off) is almost always the right choice for new features.

- **False rollback**: An automated rollback triggered not by a real regression in the new version but by a confound — shared infrastructure degradation, correlated noise, a faulty metric query. False rollbacks are costly because they revert working code and shake confidence in automation.

- **Feature flag (feature toggle)**: A runtime conditional in code whose value is read from an external configuration store rather than being hardcoded. Changing the flag value in the store causes the code to behave differently without redeployment. Feature flags are the primary mechanism for decoupling deploy from release.

- **Flag audit**: A periodic review of all flags in the flag-management service to identify flags that are fully rolled out, fully rolled back, unused, or past their expiry date and are candidates for cleanup. Flag audits are the main tool for controlling flag debt.

- **Flag debt**: The accumulated overhead of feature flags that are no longer serving an active purpose — flags stuck at 100 %, flags that were never cleaned up after a feature launch, and flags whose owning team no longer exists. Flag debt makes codebases harder to read and flag-management services harder to navigate.

- **Flag lifecycle (ownership, expiry, cleanup)**: The full arc of a feature flag: creation (with an assigned owner and expected expiry date), active use during rollout, promotion to permanent behavior once fully rolled out, and deletion of the flag and its surrounding conditional code. Treating flags as having a lifecycle prevents indefinite accumulation.

- **Flag-flip rollback**: Disabling a misbehaving feature by setting its flag back to off rather than redeploying old code. A flag-flip rollback takes seconds and requires no artifact build, making it the fastest possible recovery path for feature-flag-gated behavior.

- **Flag-management service**: A dedicated system (self-hosted or SaaS) that stores flag configurations, evaluates targeting rules, distributes flag state to SDKs, and provides an audit log of changes. Centralizing flag management prevents the anti-pattern of flags scattered across config files with no visibility.

- **Flag value / flag evaluation**: The resolved output of checking a feature flag for a specific request context — typically a boolean (on/off) but sometimes a string, number, or JSON object for multivariate flags. Evaluation combines the flag's targeting rules with the request's attributes and produces a single value the calling code acts on.

- **Forward compatibility**: The property of existing code that allows it to handle data or messages produced by a future, not-yet-deployed version without crashing. Forward compatibility is harder to guarantee than backward compatibility and often requires tolerant-reader conventions.

- **Forward fix (roll forward)**: Responding to a production incident by deploying a corrected new version rather than reverting to the previous version. Roll forward is preferred when the fix is straightforward, the rollback is expensive or impossible (due to irreversible side effects), or the previous version also had problems.

- **Friday freeze**: An informal policy of prohibiting production changes late in the week to avoid incidents over the weekend when staff are less available to respond. Friday freezes are a symptom of deploy fear and low confidence in rollback; teams with fast, reliable releases often abandon them.

- **General availability (GA)**: The point at which a feature is released to all users with no flag-gating, no beta restrictions, and full support commitments. GA is the final stage of a progressive delivery rollout.

- **Golden path / safe-path-is-easy-path**: A design philosophy in platform and release engineering where the recommended, low-risk way to ship a feature is also the path of least resistance — better tooling, less friction, sensible defaults. If the safe path is harder than the risky shortcut, engineers will take the shortcut.

- **Guardrail metric**: A metric that must not degrade during a rollout, even if it is not the primary success metric. Guardrails are typically error rate, latency percentiles, and critical business KPIs. A canary is halted if any guardrail trips, regardless of whether the target metric looks good.

- **Health check**: An endpoint or probe on a service instance that returns a success or failure signal indicating whether the instance is capable of serving traffic. Load balancers use health checks to decide which instances to route to and whether a new instance during a rolling deploy is ready to receive requests.

- **Human approval gate**: A mandatory pause in an automated release pipeline that requires a human to review and explicitly approve before the pipeline proceeds to the next stage. Approval gates are used at high-stakes transitions — promoting to production, expanding past a threshold percentage — where automated signals alone are insufficient.

- **Idempotency**: The property of an operation that produces the same result whether it is executed once or many times. Idempotent operations are safe to retry on failure and safe to replay during rollback, because running them again does not cause double-charges, duplicate records, or other side effects.

- **In-flight requests**: Requests that were accepted by a server and are being processed at the moment a deploy, rollback, or restart begins. In-flight requests are at risk of being dropped or corrupted if the server is terminated abruptly; connection draining and graceful shutdown protect them.

- **Internal ring / dogfooding**: The innermost ring of a progressive rollout, consisting of the engineering team, employees, or internal tooling that uses the product. Internal rings catch obvious regressions at zero external blast radius before the rollout touches paying users.

- **Irreversible action / side effect**: An operation triggered by new code that cannot be undone by reverting the code — sending an email, charging a credit card, posting to an external API, or deleting data without backup. Irreversible actions are the primary reason rollback cannot always fully restore the previous state.

- **Kill-switch**: A feature flag (typically an ops flag) whose sole purpose is to instantly disable a running behavior that is causing harm. Kill-switches are designed for speed: minimal latency to propagate, accessible to on-call engineers without a code deploy, and defaulting to off if the flag service is unreachable.

- **Lagging indicator**: A metric that reflects the outcome of past behavior after a delay — refund rates, churn, support ticket volume. Lagging indicators confirm that a release was truly successful or harmful, but are too slow to use as real-time guardrails during a canary rollout.

- **Latency percentile (tail / p99)**: A statistical summary of response time distribution expressed as "X % of requests completed in under Y milliseconds." The p99 (99th percentile) captures tail latency — the worst experience seen by roughly 1 in 100 users — which is often more indicative of real user pain than the median.

- **Leading indicator**: A metric that changes quickly in response to a new deploy and predicts downstream outcomes — error rate, p99 latency, queue depth. Leading indicators are used as guardrail metrics during canary analysis because they surface problems in minutes rather than days.

- **Load balancer**: A network component that distributes incoming requests across a pool of server instances. In deploy strategies, the load balancer is the traffic-routing mechanism for blue-green cutover, canary percentage splits, and connection draining during rolling deploys.

- **Long-running transaction**: A database transaction that holds locks for an extended period — often caused by a large backfill or table rewrite. Long-running transactions block other queries waiting for the same locks and can cause cascading timeouts across the application.

- **NOT NULL constraint sequencing**: The requirement that adding a NOT NULL column to a live table must be done carefully: first add the column as nullable, backfill all existing rows, then add the NOT NULL constraint. Adding a NOT NULL column with no default in a single step causes an immediate error for any old application code that inserts rows without that column.

- **Ops flag / kill-switch flag**: A permanent or long-lived feature flag that controls an operational behavior — rate limits, circuit-breaker thresholds, traffic weights — rather than a product feature rollout. Ops flags are meant to persist indefinitely as runtime controls and are explicitly exempt from flag debt cleanup.

- **Outbox pattern**: A reliability technique for preventing lost events when code must both write to a database and publish a message. The code writes the message into an "outbox" table in the same database transaction as the business data, and a separate process reliably reads the outbox and publishes to the message bus. This ensures the message is only sent if the transaction committed.

- **Percentage rollout**: Configuring a feature flag to be enabled for a specified fraction of the user population — "10 % of users see the new checkout flow." Percentage rollouts are combined with consistent hashing on a stable bucketing key so that each user's assignment is stable across requests.

- **Permission / entitlement flag**: A feature flag used to control access to a feature based on account tier, paid plan, or explicit grant rather than for rollout purposes. Permission flags are typically permanent — they live as long as the access control distinction exists — and are excluded from flag debt cleanup.

- **Producer / consumer service**: In a distributed system, the service that creates or publishes data or events is the producer; the service that reads or subscribes to them is the consumer. When both services are deployed independently, the producer must deploy backward-compatible changes first so the consumer is never left waiting for a capability that doesn't exist yet.

- **Progressive delivery**: A release philosophy that treats deployment and user exposure as separate, independently controllable dials, expanding exposure gradually while monitoring health. Progressive delivery combines deploy strategies (canary, blue-green) with feature flags and automated metric checks to make every release a controlled experiment.

- **Read cutover**: The migration step in an expand/contract pattern where the application switches from reading the old data location to reading the new one. Read cutover happens after the backfill and dual-write phase have ensured the new location is fully populated and kept up to date.

- **Readiness probe**: A check run by an orchestrator (such as Kubernetes) against a newly started service instance to determine whether it is ready to accept traffic. Unlike a liveness probe (which detects crashes), a readiness probe detects "not yet warmed up" — it prevents a rolling deploy from sending users to an instance that is still loading caches or establishing connections.

- **Release**: The act of making a deployed feature visible and accessible to users. A release is a product event that can happen independently of a deploy, via a flag flip, and can be reversed (by flipping the flag back) without touching the running artifact.

- **Release cadence**: The rhythm at which a team publishes new versions to production — daily, weekly, per-sprint, or continuously. Higher release cadence combined with smaller batch size reduces per-release risk and shortens the feedback loop from code to production signal.

- **Release freeze**: A period during which all production changes are prohibited — typically around major holidays, peak business periods, or after a run of incidents. Release freezes trade agility for stability during windows when the cost of an incident is especially high.

- **Release policy**: The documented rules governing when, how, and by whom releases are authorized — including required test passage, approval gates, permitted rollout percentages per stage, and freeze windows. Release policies encode organizational risk tolerance as process.

- **Release toggle**: A feature flag used specifically to control the gradual rollout of a new feature to users. Release toggles are temporary by nature: once the feature is fully rolled out (or fully abandoned), the flag and its surrounding conditional code should be removed.

- **Release train**: A scheduled release cadence where deployments leave on a fixed timetable regardless of which features are ready. Teams that miss the train wait for the next one; this creates predictability and forces small, mergeable changes over large batches.

- **Ring / cohort**: A named group of users that forms one stage of a progressive delivery rollout. Rings are ordered from smallest/safest (internal employees) to largest (all users), and each ring is a gate: you must observe stable metrics in one ring before expanding to the next.

- **Ring expansion**: The act of moving a rollout from one ring to the next — increasing exposure from, say, 1 % to 10 % after bake time in the prior ring produced no guardrail violations. Ring expansion is typically a deliberate human or automated decision, not automatic.

- **Rollback**: Returning a system to a prior known-good state after a failed deploy or release. Rollback can mean redeploying an old artifact (code rollback), flipping a flag back to off (flag-flip rollback), or reverting a database schema change (rarely possible without data loss).

- **Rollback automation**: A system that detects when abort criteria are breached and automatically executes the rollback action — redeploying an old artifact, flipping a flag, or halting a canary expansion — without waiting for human intervention. Automation reduces mean time to recovery but requires careful guard against false rollbacks.

- **Schema migration (DDL)**: A change to the database schema expressed as DDL (Data Definition Language) statements — `ALTER TABLE`, `CREATE INDEX`, `DROP COLUMN`, etc. DDL migrations on live tables can acquire locks, cause downtime, or require careful sequencing to be safe under continuous deployment.

- **SLO (service-level objective)**: A target for a reliability or performance metric over a rolling time window — for example, "99.9 % of requests complete without error over any 30-day period." SLOs are the foundation of error-budget-based release policy.

- **Stateless vs stateful service**: A stateless service holds no per-user session data in memory; each request is handled independently and any instance can serve any request. A stateful service stores session or connection state locally, meaning a given user's requests must return to the same instance. Deploy strategies are simpler for stateless services because instances are freely interchangeable.

- **Statistical significance**: A measure of confidence that an observed difference between canary and baseline metrics is not due to chance. Automated canary analysis requires sufficient sample size and time to reach statistical significance before declaring a winner or triggering a rollback.

- **Stickiness (variant consistency)**: The guarantee that a specific user (or session, or device) receives the same flag variant on every request, even as the rollout percentage changes or the user moves across servers. Stickiness is achieved by using a stable bucketing key and consistent hashing.

- **Table lock**: A lock held by a database operation that prevents other sessions from reading or writing the table until the operation completes. DDL operations like adding a column or building an index in non-concurrent mode hold table locks and can cause cascading timeouts in a live application.

- **Table rewrite**: A database operation — typically triggered by certain `ALTER TABLE` changes like modifying a column's data type — that creates an entirely new copy of the table with the new structure, then swaps it in. Table rewrites are especially dangerous on large tables because they hold a lock for the full duration and can take minutes or hours.

- **Targeting rule**: A logical condition evaluated during flag evaluation that determines whether a specific user or request context receives the enabled variant. Rules can match on attributes (user.plan == "enterprise"), lists of user IDs, or percentage buckets.

- **Tolerant reader**: A client or consumer that is written to accept and ignore fields or values it does not recognize, rather than failing when it encounters unexpected data. Tolerant readers enable independent deployment of producers and consumers by absorbing the differences between schema versions.

- **Traffic cutover**: The moment when a load balancer switches all (or a defined percentage of) incoming requests from the old version to the new version. In blue-green deploys this is an instantaneous flip; in canary deploys it happens incrementally as the percentage is increased.

- **Versioned endpoint**: A URL path or request-header convention that routes requests to a specific version of an API, allowing old and new API contracts to coexist at the same time — for example, `/api/v1/orders` and `/api/v2/orders` running simultaneously. Versioned endpoints allow consumers to migrate at their own pace.
