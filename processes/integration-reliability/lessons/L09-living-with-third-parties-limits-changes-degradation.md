# Living With Third Parties — Rate Limits, API Changes & Graceful Degradation

> You don't control the other systems, so pin versions, refresh tokens before they die, budget for rate limits, and degrade predictably instead of corrupting.

**Tier:** Expert · **Lesson handle:** A third-party resilience plan — pinned version, token-refresh strategy, rate-limit budget, and defined degraded-mode behavior for each integration in your estate.

---

## Intuition

Imagine you've hired a courier service to carry packages between your warehouse and your clients. You don't own the courier's trucks, you don't set their schedules, and you definitely don't control what happens if they decide to change their delivery slips to a new format on a Tuesday morning without telling you. You just know that at some point — guaranteed — they will change something, slow down, or temporarily stop accepting packages. The only question is whether your warehouse grinds to a halt when they do, or whether it queues the packages, keeps the lights on, and catches up the moment the trucks are rolling again.

Every third-party API in your integration estate is that courier. Supabase, your incentive/payments vendor, your survey platform, your video-rescreening tool — none of them owe you uptime parity with your own systems. Their rate limits are their capacity plan, not your ceiling. Their API versions are their release schedule, not your deploy window. And their OAuth tokens are ticking clocks that will expire at the least convenient possible moment unless you actively manage them. The scariest thing is not that these systems fail — it's that they fail silently. A 401 that swallows an event, a breaking schema change that starts inserting nulls into your participant records, a rate-limit 429 your job doesn't retry properly — none of these produce a visible explosion. They produce drift. And by the time the drift surfaces in your research data, tracing it back is archaeology.

This lesson is about treating every vendor as a trust boundary you don't control, and building a posture that makes their chaos your non-event.

---

## What's actually happening

### Version pinning: lock the contract, don't float

Most mature SaaS APIs offer versioning — either a path segment (`/v2/participants`), a header (`API-Version: 2024-01-01`), or a dated version string. Floating on "latest" feels convenient until the vendor ships a breaking change that renames a field, removes a required parameter, or changes a date format. Your sync job doesn't crash. It starts silently inserting wrong values or skipping records. By the time someone notices the participant count is off, you've had three syncs run dirty.

Pin explicitly. In your integration config, store the API version as a literal string, not a pointer to latest. Treat a version bump as a deployment decision — read the changelog, test against the new version in a staging environment, switch deliberately. In your Interpret glue stack, where many integrations are AI-generated code, this is especially critical: the scaffolding was written against whatever version was current the day it was generated. That version will drift from reality unless someone owns it.

A practical discipline: maintain a `vendor-versions.yaml` (or equivalent) in your repo that lists every external API, its pinned version, the date you pinned it, the URL of that version's changelog, and the date the version reaches end-of-life if the vendor publishes one. Review it quarterly. Set a calendar reminder before each EOL date.

### OAuth token lifecycle: the silent 401

OAuth refresh tokens have long lifespans. Access tokens have short ones — typically 15 minutes to 1 hour. The pattern that kills integrations is: a sync job runs daily, obtains an access token on first run, stores it, and then — three weeks later — tries to reuse that stored token. 401. The job swallows the error or treats it as a transient network blip and retries. Still 401. Eventually it gives up, logs nothing meaningful, and the sync stops running. Nobody notices until a researcher asks why the participant incentive data hasn't updated.

The fix is proactive refresh, not reactive recovery. Before every integration run — or on a schedule, for long-running services — check whether the access token will expire within your safety window (a generous buffer: 5–10 minutes at minimum, longer for batch jobs). If it will, refresh it first. If the refresh fails, that is your outage — surface it immediately as an alert, not a silent skip. Store tokens in a secrets manager, not in your database or environment variables in plaintext. Track the expiry timestamp alongside the token so the proactive check has something to compare against.

For integrations that use service accounts or API keys rather than OAuth, the discipline is the same: know when each key expires, rotate before expiry, and alert if rotation fails. A key that expires undetected is indistinguishable from a vendor outage from the outside.

### Rate-limit budgeting: respecting the vendor's throttling

Rate limits are the vendor's way of saying: we sized our infrastructure for X requests per minute across all our customers. When you exceed that, you get a 429. What you do next determines whether your integration is a good citizen or a runaway consumer that jeopardizes your vendor relationship and your data integrity.

Budgeting starts before you write a line of code. Look up the vendor's rate limit tiers for your plan. Then calculate your expected request volume: how many records does your sync touch per run? How often does it run? Multiply out, add headroom for retries, and compare to the limit. If you're already within 70% of the limit under normal load, you need to either batch more aggressively, cache aggressively, or upgrade your plan before your first high-volume event.

At runtime, the right posture is: read the `Retry-After` header (or `X-RateLimit-Reset`, depending on the vendor) when you receive a 429, and honor it. Do not simply retry after an arbitrary backoff — the vendor told you exactly when they'll accept traffic again; use that number. For sync jobs that process many records, implement a token-bucket or sliding-window counter in your own code so you slow down proactively rather than hitting the wall and triggering 429s in the first place. This also reduces the blast radius when multiple jobs are running concurrently against the same vendor API — something that bites teams whose participant onboarding, incentive dispatch, and behavior-profile sync are all scheduled at the same hour.

One subtle trap: rate limits are often scoped per API key or per OAuth client, not per integration. If your incentive tool and your CRM hub both authenticate as the same service account against the same upstream API, their quotas are shared. Map this. Isolate high-volume integrations onto their own credentials where possible.

### Graceful degradation: what to do when the vendor is unavailable

"Graceful degradation" has a specific meaning here: your system continues to function in a reduced, clearly-communicated state rather than crashing, corrupting data, or silently doing nothing.

There are three degradation modes worth planning explicitly for each integration:

**Queue and catch up.** For write operations (sending incentive payouts, updating participant profiles, dispatching survey invitations), queue the work durably when the vendor is unavailable, and process the queue when the vendor recovers. This requires idempotency at the write end (see L04) so replaying the queue doesn't double-pay participants. The queue gives you a clear backlog to inspect and a measurable recovery path.

**Serve last-known-good.** For read operations that feed dashboards or research workflows (pulling participant counts, checking panel availability, displaying profile data), cache the last successful response with a timestamp. When the vendor is down, serve the cached data and display a clear "data as of [timestamp], vendor unreachable" indicator. Never serve stale data silently as if it were fresh. The researcher needs to know whether the number they're looking at is live.

**Paused-state surface.** For critical operations that cannot be queued or served stale — like a biometric video re-screen that requires a live API call — surface a visible paused state. The integration is down. Here is what is blocked. Here is who is notified. Do not attempt to work around the unavailability by degrading the quality of the operation or by skipping the vendor check. The integrity of the panel depends on not soft-pedaling these blockers.

The anti-pattern is a single uncaught exception that crashes the job, logs nothing, and leaves the estate in an ambiguous state. That is not a graceful mode; that is a void.

### The vendor as a trust boundary: validate everything

A trust boundary is a line where you stop trusting data implicitly and start treating it as potentially wrong. Your own database is inside your boundary. A vendor API response is outside it.

This means: never pass a vendor response directly into your database without validating its shape. If the vendor changes the type of a field — say, `participant_id` goes from integer to UUID string — and you insert without validation, you corrupt your participant table in ways that may not be immediately visible. Schema validation on ingest (covered more deeply in L07) is the mechanical defense. But the posture belongs here, at the level of how you think about vendors: they can send you anything. Trust nothing; validate everything; log the raw payload before you transform it, so you can replay and debug when the transformation breaks.

Similarly, don't assume the vendor's event ordering is guaranteed. Webhooks from survey tools can arrive out of sequence. A "survey completed" event can arrive before the "survey started" event due to retry behavior on their side. Your handlers need to be tolerant of ordering surprises — either by processing events idempotently regardless of order, or by holding events that arrive early and reprocessing when the prerequisite arrives.

---

## The workflow (copy this)

**On-boarding a new third-party integration:**

1. Read the vendor's rate limit documentation for your plan. Calculate expected request volume. Confirm you have headroom. Note this in `vendor-versions.yaml`.
2. Pin the API version explicitly in your config. Record the version, pin date, changelog URL, and EOL date.
3. Implement proactive OAuth token refresh: check expiry before each run, refresh if within safety window, alert immediately if refresh fails.
4. Implement a 429 handler that reads `Retry-After` and pauses accordingly. Add a token-bucket counter for high-volume endpoints.
5. Validate every vendor response against a schema before writing to your database. Log the raw payload with a correlation ID.
6. Define the three degraded modes for this integration: what queues, what serves stale, what surfaces a paused state. Write these down. They become your runbook.
7. Add this integration to your monitoring: alert on consecutive 401s, on 429 rate exceeding threshold, on schema validation failures, and on job absence (the silent non-run).

**On a vendor API version update:**

1. Read the changelog fully. List every field added, renamed, removed, or re-typed.
2. Run your integration against the new version in a staging environment with production-shaped data.
3. Update schema validators to accept the new shape.
4. Deploy the version bump as a deliberate release, not a config drift.
5. Update `vendor-versions.yaml` with the new pin date and the next EOL date.

---

## Produce the artifact

For each third-party integration in your estate, produce a **Third-Party Resilience Plan** with the following five sections:

**1. Pinned version record**
- API version currently pinned
- Date pinned
- Changelog URL
- EOL date (if published)
- Owner responsible for monitoring EOL and coordinating the next bump

**2. Token-refresh strategy**
- Auth type (OAuth, API key, service account, other)
- Token TTL and refresh window (how far before expiry do you refresh?)
- Where tokens are stored (secrets manager name, not the value)
- What happens if refresh fails (alert target, fallback behavior)

**3. Rate-limit budget**
- Vendor plan limit (requests per minute/hour/day)
- Expected volume under normal load
- Expected volume under peak load (high-volume study launch, incentive batch)
- Headroom percentage
- Behavior on 429: read `Retry-After` / pause / queue / alert

**4. Degraded-mode behavior**
- Write operations: queue mechanism and replay path
- Read operations: cache TTL, stale-data label, alert threshold
- Blocking operations: paused-state surface and escalation path
- What is never silently skipped

**5. Trust boundary controls**
- Schema validator location and what it checks
- Raw payload logging: where and for how long
- Ordering tolerance: are out-of-sequence events handled?
- Who reviews validation failures and with what SLA

---

## Pitfalls

**Floating on "latest."** The convenience is real and the cost is invisible right up until it isn't. A vendor ships a breaking change, your AI-generated glue quietly starts inserting nulls, and three syncs later your panel data has holes. Pin explicitly. Always.

**Reactive token refresh.** Catching a 401 and then trying to refresh is better than nothing, but it means at least one failed request before recovery. For write operations against participant data, one dropped request can mean one missing payout or one unrecorded consent event. Proactive refresh eliminates that gap.

**Treating 429 as a transient error.** A 429 is not a network blip — it is the vendor telling you to slow down. Retrying immediately on a 429 with standard backoff ignores the `Retry-After` header and makes the situation worse. Worse, if multiple workers share the same API key and all back off independently with jitter, they may collectively still overwhelm the limit.

**Silent degradation.** Catching an exception, logging it at debug level, and continuing is not graceful degradation — it is silent failure with a clear conscience. Degraded mode must be visible: to the operator dashboard, to the on-call alert, and (where appropriate) to the researcher whose workflow is paused.

**Assuming vendor uptime equals your uptime.** The vendor's SLA and your integration's effective availability are different numbers. Their SLA covers their service; it says nothing about the network path, about the correctness of their API under load, or about the behavior of your code when they return an unexpected response. Model these as independent failure surfaces.

**Conflating "no error" with "correct."** A vendor can return HTTP 200 with a response body that has the wrong data — a malformed date, a truncated string, a field that's now a different type. Schema validation catches this. Trusting 200 silently does not.

---

## Terms used

**API version pinning** — Locking your integration to a specific, named version of a vendor's API rather than automatically consuming the latest version. Prevents silent breakage when the vendor ships changes.

**Breaking change** — A change to a vendor's API that causes existing integrations to behave incorrectly: removed fields, renamed keys, changed data types, removed endpoints, or altered authentication requirements.

**Graceful degradation** — A design property where a system continues to operate in a reduced, clearly-communicated state when a dependency is unavailable, rather than crashing, corrupting data, or silently doing nothing.

**Last-known-good** — A cached copy of the most recent successful response from a vendor, served with a timestamp when the vendor is currently unreachable. Must be labeled as stale; must never be served as if it were live.

**OAuth access token** — A short-lived credential issued after OAuth authentication, used to authenticate API requests. Typically expires in minutes to hours.

**OAuth refresh token** — A longer-lived credential used to obtain a new access token without re-authenticating the user or service. Typically expires in days to weeks, or is revoked on use.

**Paused state** — An explicit, surfaced system state where a blocking integration operation cannot proceed because the vendor is unavailable. Visible to operators; never silently skipped.

**Proactive refresh** — Checking an access token's expiry before an integration run and refreshing it if it will expire within a safety window, rather than waiting for a 401 to trigger recovery.

**Rate limit** — A vendor-imposed ceiling on how many API requests a client may make within a time window. Exceeding the limit produces a 429 response.

**Retry-After** — An HTTP response header returned with a 429 (and some 503) responses, indicating the number of seconds the client should wait before retrying. Should be read and honored, not ignored.

**Schema validation** — Checking that a vendor's API response matches the expected structure and types before processing or persisting it. Catches silent breaking changes before they corrupt your data.

**Token-bucket** — A rate-limiting algorithm that models a bucket filled with tokens at a steady rate. Each request consumes a token. When the bucket is empty, requests are queued or rejected. Useful for self-throttling before hitting the vendor's limit.

**Trust boundary** — A boundary across which data is treated as untrusted until validated. Vendor API responses are outside your trust boundary; your own validated database records are inside it.

**vendor-versions.yaml** — A discipline artifact: a file (or equivalent config store) listing every third-party API your estate consumes, its pinned version, pin date, changelog URL, and EOL date. The canonical record of your version posture.

---

## Going deeper

The disciplines in this lesson compose with every other rung in this guide. Rate-limit budgeting fails without the retry and backoff discipline from L05. Graceful degradation's queue-and-catch-up mode only works safely if your writes are idempotent (L04). Token refresh failures need to surface through your dead-letter and alerting infrastructure (L06). And version-bump testing is impossible without the lineage and reconciliation counts from L08 — you need a baseline to compare against when you switch versions.

For the Interpret estate specifically, the highest-risk integrations under this lens are the ones closest to participant PII and payments. An expired token that silently drops an incentive payout does not just cause a data integrity problem — it breaks a promise to a real person who participated in good faith. A silent schema change that corrupts a consent timestamp is not a data quality issue — it is a compliance exposure. This is why the posture here is not "handle errors gracefully" in the abstract but "know exactly which integrations carry PII or money, model their failure modes explicitly, and design the degraded state so that a researcher can always tell whether data is live, stale, or blocked."

The PanelOps human-approval gate belongs here too. Before any integration action that is participant-facing — dispatching a payment, updating a profile, sending a screener — the approval gate is the last defense against a corrupted or stale state driving a real-world action. If the integration is in a degraded state, the gate surfaces that before anything goes out. The queue does not auto-flush into participant-facing systems without a human confirming the queue's contents are valid and the vendor state is healthy. That is the integration posture that earns the trust of the operations leader who owns this estate.

The goal is not zero vendor outages — you will not achieve that. The goal is zero surprises: every failure mode has a name, a behavior, and a recovery path that was designed before the outage, not improvised during it.
