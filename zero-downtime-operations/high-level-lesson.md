---
title: Zero-Downtime Operations — High-Level Lesson
type: high-level-lesson
tags:
  - study-guide
  - zero-downtime-operations
  - high-level-lesson
---

# Zero-Downtime Operations: The Complete Mini-Course

> One self-contained pass through the whole ladder — the discipline that lets a live system change without ever going dark. Read it end to end, then use it as a standalone script for voice Q&A: every term this course uses is defined inside it, so there's nothing to look up elsewhere.

## How to use this

This is one course in ten parts, one part per rung of the ladder. Each part gives you the Handle (the one-sentence idea to hold onto), the mechanism explained in full, a worked example, and a short self-quiz. The parts build on each other in order — Part 4 assumes you've internalized Parts 1-3 — but each part is written so you could also drop into the middle of a conversation about it without re-deriving everything from scratch. The whole course drives toward one capstone move: shipping a column rename with zero downtime, touching schema, API, events, and clients you don't control, without a single dropped request. Part 10 is that move, spelled out completely.

If you're doing this as spoken Q&A, treat each part's self-quiz as a script — ask them of yourself, answer out loud, then check your answer against the reasoning in that part's prose (there are no hidden answer keys here; the answers are the explanations themselves, so re-read the mechanism section if you get stuck).

---

## Part 1 — The Coexistence Problem: Why You Can't Change Two Things at Once

**Handle:** In a running system there is no single instant when everything is the new version — so design as if old and new are always shaking hands.

### The mechanism

Start from a physical fact, not an engineering opinion: a live, distributed system cannot flip from "old" to "new" atomically, because "the same instant" doesn't meaningfully exist across independent machines connected by a network with nonzero latency. There's no shared clock tick you can point every server, every open connection, every queued message, and every remote client at simultaneously. Even a single process can't do it cleanly — code serving a request when you send it a shutdown signal either finishes that request against the old assumptions or gets killed mid-flight.

So picture a rolling deploy of four API instances behind a load balancer. Halfway through, two run the old code and two run the new code. There's no global switch — there's a ragged edge, a period of minutes (sometimes much longer) where the fleet is genuinely mixed. And it's not just your app instances. Widen the lens to everything touching one logical change: the database is a single shared resource both versions read and write during the rollout, so if the new code expects a column the old code's writes never populated, the old code's rows are incomplete from the new code's point of view. In-flight requests — a long transaction, a multi-step checkout, a websocket — can straddle the deploy boundary even when no single request does. Caches and queues hold data or messages produced by one version and consumed by the other. And clients you don't control at all — mobile apps, third-party integrations, other teams' services — run whatever version they happen to have installed, on their own schedule entirely. From their point of view, every moment is a coexistence window, indefinitely.

Downtime is the historically obvious way to sidestep this: stop everyone, change everything, start everyone back up together. It genuinely works — it makes the overlap window contain zero live traffic, which is a legitimate way to buy atomicity. But you pay for that atomicity with availability, and most systems today (multi-timezone users, an SLA, a headline risk in "we're down for ten minutes") can't spend that currency casually.

The reframe this whole course is built on: stop trying to eliminate the overlap and start designing so the overlap is *survivable*. Once you accept overlap is mandatory, the engineering question changes shape. It's no longer "how do I change the database schema" — it's "what does the database look like to an old process and a new process at the same moment, and are both of their assumptions still true?" It's no longer "how do I deploy the new API" — it's "what happens when an old client calls the new API, and a new client calls the old API, during the rollout?" Every technique in the rest of this course — additive migrations, batched backfills, dual-write/dual-read, feature-flagged cutovers, tolerant API readers — is a specific answer to variations of that one question.

Three things stretch the coexistence window further than people expect, and each one maps to a later part of this course. Deploys aren't instantaneous even for your own fleet — rolling deploys, health checks, and connection draining deliberately stretch the code transition out because doing it slowly and checkably is safer than doing it all at once (Part 4). Data outlives code — a row written under the old schema doesn't spontaneously update itself when new code ships; migrating existing data is a separate, often much longer-running process layered on top (Parts 5-7). And some clients never "finish" upgrading on your timeline — a mobile app version, a partner integration, a browser tab left open overnight extend the window from minutes to indefinitely (Part 9).

### Worked example

You're planning to rename `user_name` to `full_name` on a `users` table read by three services. Before touching anything, you build a coexistence map: one row per surface, columns for how long it stays mixed, what the old version assumes, what the new version assumes, and whether those assumptions conflict. App instances stay mixed for about five minutes during the rolling deploy — a real but short conflict. Database rows stay mixed until the backfill finishes, which could be hours, and the conflict is stark: most rows have neither the old assumption satisfied cleanly nor the new one populated yet. A mobile client stays mixed for weeks, bounded by app-store adoption you don't control, and the conflict there is permanent until you formally deprecate. Ranking these by duration tells you your actual constraint isn't the deploy — it's the mobile client. Design for that, not for the five-minute optimistic case.

### Self-quiz

1. Why is atomic cutover across a distributed system not achievable, even in principle — not "hard," but actually impossible?
2. Name three surfaces besides your app servers that can independently sit in a mixed old/new state, and give a realistic estimate of how long each stays mixed.
3. Restate the core reframe of this part: instead of asking "how do I change X," what question should you ask instead?

---

## Part 2 — Parallel Change: The Expand-Migrate-Contract Shape

**Handle:** Never rename — add the new, move everyone over, then remove the old, as three separate moves.

### The mechanism

Part 1 established that a live system can't change atomically. This part is the universal answer to "so what do I actually do about it." Every risky production change decomposes into two kinds of work people instinctively bundle together, and parallel change insists on separating them: **adding capability** (a new column, field, endpoint, topic — additive, nothing that currently works can break because nothing depends on it yet) and **removing capability** (dropping the old column, deleting the old endpoint — destructive, because something might still depend on it). The trap is doing both in one deploy. "Rename the column" sounds like one action, but it's secretly "add new, migrate everyone, remove old" compressed into a single migration. Compress it, and you've made an atomic-looking change to a system that cannot change atomically — the rolling deploy from Part 1 will always have a moment where some instances have run the migration and some haven't, and if the migration itself deletes the old column, the instances still running old code (which reads that column) start throwing errors mid-deploy.

Parallel change names the three steps and forces them into separate deployable units. **Expand**: add the new shape, additively, and ship it alone — nothing reads from it yet in a way that breaks if it's momentarily empty, old code paths are completely untouched, this deploy should be a no-op from the old code's point of view. **Migrate**: move producers and consumers onto the new shape, in dependency order, while the old shape keeps working the whole time — writers move first (so the new shape has fresh data before anyone reads it), then backfill existing data, then readers move next, one deployable group at a time. This phase is usually many deploys spread over whatever time verification demands, not one. **Contract**: remove the old shape, once — and only once — you've verified nothing depends on it anymore.

The critical property every phase must have: at every point in time, the system works, whether you're mid-expand, mid-migrate, or mid-contract — including if you pause indefinitely between phases. That's not a nice-to-have, it's the definition of the technique. If pausing for a week between Expand and Migrate would break something, you haven't actually expanded — you've relabeled a breaking change and hidden the danger in the gap between two deploys.

Why three beats and not two? You might think "add new, then remove old" would suffice. But "remove old" is unsafe until you've verified nothing uses it anymore, and that verification takes calendar time, not code time — you watch metrics, you check for stragglers (an old mobile client, a batch job, a cached integration), and you don't contract until you're confident. Two beats collapses "add" and "verify-then-remove" together and reintroduces the exact danger parallel change exists to avoid: pulling the rug out while someone's still standing on it.

Why is each beat its own deploy rather than one deploy with three internal steps? Because a single migration script that does add-column, backfill, drop-old-column in sequence reintroduces atomicity into a place the surrounding system still can't support it. Your application's rolling deploy takes minutes; the confidence-building period before it's safe to drop the old column might take days or weeks. Separate deploys let that calendar time live *between* deploys instead of inside one script racing your own rollout.

A common confusion worth naming precisely: parallel change is not the same thing as dual-write. Dual-write (Part 7) is one specific technique used *during* the Migrate phase, typically for data. Parallel change is the outer three-beat shape that dual-write lives inside — you can run a parallel-change API deprecation with zero dual-writing at all, if old and new endpoints just both work off the same underlying data.

### Worked example

Renaming `username` to `handle` on a `users` table, read and written by three services (API, batch-importer, admin-tool), with zero downtime and zero window where a request can 500. The end state, stated in one sentence: `handle` replaces `username`, and nothing reads or writes the old column. Expand (deploy #1): add `handle` as a nullable column with no default; ship code that writes both `username` and `handle` on every write path; verify by watching write-side error rates, not by reading. Migrate (deploy #2..N): writers move first — each of the three services starts writing `handle` before any of them reads it; backfill existing rows in batches (mechanics in Part 6); readers move next, one service at a time, each shift independently verifiable by comparing behavior before and after. Contract (deploy #N+1): drop `username`, remove the dual-write code, only once access logs on the old column show zero real traffic across all three services for an agreed observation window.

### Self-quiz

1. Why is "add column, backfill, drop old column" dangerous as a single migration, even though each individual step sounds safe on its own?
2. In the Migrate phase, why must writers move to the new shape before readers do?
3. Is dual-write the same thing as parallel change? If not, where does it fit?

---

## Part 3 — Compatible Changes: Additive-Safe vs Breaking

**Handle:** Only adds are free — a live system forgives new fields and punishes removed or renamed ones.

### The mechanism

Parallel change tells you *when* to add versus remove. This part gives you the precise rule for *what counts as safe to add without breaking anything currently running* — because "Expand must be additive-safe" from Part 2 needs a real definition, not a vibe.

The classification is the same shape across every surface — database schema, API payloads, event schemas — because the underlying question is identical: does this change break an assumption that existing, unmodified code is relying on right now? **Additive-safe changes** add capability without touching anything that currently works: a new nullable column, a new optional API field, a new event type, a new endpoint. Old code that doesn't know the new thing exists keeps working exactly as before, because it was never depending on the new thing's absence in any load-bearing way. **Breaking changes** invalidate an existing consumer's assumptions: removing a column or field, renaming one, changing a type, tightening a constraint (making something NOT NULL that used to allow null, making a field required that used to be optional), changing the meaning of an existing value (an enum that used to mean one thing now means another).

The asymmetry is the whole lesson: adding is nearly always free, and removing, renaming, or tightening is nearly always dangerous, because removing/renaming/tightening requires you to prove a negative — that nothing, anywhere, in any version of any client, still depends on the old shape. Adding requires no such proof, because nothing that already exists can depend on something that didn't exist a moment ago.

This is where the **tolerant reader** principle enters, and it's the piece that makes additive-safe changes actually free in practice rather than free in theory. A tolerant reader is code — client, consumer, deserializer — built to ignore fields or message types it doesn't recognize rather than fail on them. If your JSON parser throws on an unrecognized key, or your event consumer's deserializer requires every field in the schema to be present and typed exactly as expected, then a "safe" additive change on the producer side becomes a breaking change on the consumer side, purely because the consumer wasn't built defensively. Most JSON libraries are tolerant by default. Some strict, codegen'd clients (from an OpenAPI spec, some strongly-typed mobile SDKs) are not, and will blow up on a field they've never seen. The rule "additive changes are safe" is only true for a mixed-version fleet if every version of every consumer was built to tolerate the unexpected — which is exactly why you build tolerant readers deliberately, rather than hoping for them.

Backward compatibility and forward compatibility are the two directions this cuts. A change is backward-compatible if new code can still correctly handle data/messages produced by old code. A change is forward-compatible if old code can still correctly handle data/messages produced by new code. A mixed-version fleet during any rollout needs both directions to hold simultaneously, because during the coexistence window both directions of traffic are actually happening — old code is still writing, and new code has to read it; new code is now writing, and old code (not yet redeployed) still has to read that too.

### Worked example

You're adding an `estimated_delivery_date` field to an order API response. Before: `{ "id": "123", "total": "42.00", "status": "shipped" }`. After, same endpoint, same version: `{ "id": "123", "total": "42.00", "status": "shipped", "estimated_delivery_date": "2026-07-18" }`. No version bump needed — this is purely additive, and any client with a tolerant JSON parser (the default for nearly every library) ignores the new key entirely if it doesn't yet know what to do with it. Contrast with renaming `total` to `total_amount` and changing it from a string to a number — that's actually *two* breaking changes stacked together (a rename and a type change), and neither one is safe to ship in place. It requires the full compatible-changes response: a new version, both old and new implementations running simultaneously, until the old one can be retired.

### Self-quiz

1. Give the general rule for what makes a schema/API/event change additive-safe versus breaking, in one sentence.
2. Why can a technically "additive" change on the producer side still break a real consumer? What has to be true about the consumer for additive changes to actually be free?
3. What's the difference between backward compatibility and forward compatibility, and why does a rolling deploy need both simultaneously, not just one?

---

## Part 4 — Deploy Mechanics: Rolling, Blue-Green, Canary, and Draining

**Handle:** How bytes reach the fleet decides how long old and new must shake hands — and draining is what keeps in-flight requests from being dropped mid-handshake.

### The mechanism

Parts 1-3 established *that* old and new coexist and *what* kind of change is safe during that coexistence. This part is about the actual mechanics of getting new code onto a live fleet — the deploy strategy you pick directly controls how long the coexistence window lasts and how visible the transition is.

**Rolling deploy**: instances are replaced gradually, a few at a time, rather than all at once. At any moment mid-rollout, some fraction of the fleet runs old code and some runs new code, both serving live traffic behind the same load balancer. This is the default coexistence-creating mechanism this whole course has been assuming — it's cheap (no extra infrastructure) and it's the reason a mixed-version fleet is the normal condition of a deploy, not an edge case.

**Blue-green deploy**: you run two complete, independently-scaled environments — "blue" (currently live) and "green" (the new version, fully deployed but not yet receiving traffic). Once green passes health checks, you flip the load balancer or router to send all traffic to green in one move, keeping blue standing by as an instant rollback target. The coexistence window here is short and controlled at the traffic layer (a near-instant cutover) but the *cost* is double capacity — you're running two full fleets simultaneously for the duration of the cutover, and the underlying database/schema coexistence problem from Parts 1-3 is completely untouched by this technique — blue-green solves the "which code is serving requests" problem, not the "does the data shape support both" problem.

**Canary deploy**: you route a small percentage of live traffic (1%, 5%, 10%) to the new version while the rest continues hitting the old version, then gradually increase the new version's share as confidence builds, watching error rates and business metrics at each step. This is the most gradual and most observable of the three — you find problems on a small slice of real traffic before they hit everyone — but it also means old and new coexist for the *longest*, deliberately, because that extended coexistence is the entire safety mechanism.

None of these three techniques change the underlying truth from Part 1 — they only change the *shape* of the coexistence window: rolling makes it a fleet-wide gradient over minutes, blue-green makes it a brief simultaneous-but-isolated window before an instant flip, canary makes it a deliberately extended, traffic-weighted gradient that can last hours or days.

Underneath any of these strategies sits **connection draining** (also called graceful shutdown): when an instance is about to be terminated, it stops accepting *new* connections/requests but keeps servicing requests already in flight until they finish (or a timeout is hit), and only then does it actually terminate. Without draining, terminating an old instance mid-deploy kills in-flight requests outright — a database transaction half-committed, a multi-step API call cut off partway through. Draining is what turns "the old instance is going away" from a dropped-request event into a clean handoff. This depends on your load balancer's **health checks** — a readiness probe (is this instance ready to receive new traffic right now) distinct from a liveness probe (is this process still alive at all, regardless of readiness). An instance draining connections should immediately report "not ready" so the load balancer stops routing new requests to it, while still reporting "alive" until its in-flight work is done.

### Worked example

You're rolling out a new version of an API service with active websocket connections and multi-step checkout flows. A naive rolling deploy that kills old instances without draining will sever open websockets and interrupt checkouts mid-transaction. The fix: on shutdown signal, the instance flips its readiness probe to "not ready" (load balancer stops sending new traffic), keeps serving existing connections and finishing in-flight requests for a bounded grace period, and only terminates after that period or once all in-flight work completes, whichever comes first. If you additionally wanted the cutover itself to be closer to instantaneous rather than gradual — say, because you're worried about a subtle bug only showing up under full production load — you'd reach for blue-green instead, accepting double infrastructure cost for the duration of the flip, with the drained old ("blue") environment kept warm as an instant rollback target.

### Self-quiz

1. What's the core tradeoff between blue-green and canary deploys — what does each optimize for, and what does each cost you?
2. Why doesn't blue-green solve the database/schema coexistence problem from Parts 1-3, even though it makes the code-level cutover nearly instant?
3. What specifically goes wrong if an instance is terminated without connection draining, and what two mechanisms (probe types) does draining rely on to work correctly?

---

## Part 5 — Schema Expand: Additive Migrations and Safe DDL Ordering

**Handle:** Expand the schema before the code that needs it, and only with changes that don't take a lock a live table can't afford.

### The mechanism

This is Part 2's Expand beat, specialized for the database. Two separate concerns live here, and conflating them is where most schema-migration incidents come from: *what* change you're making (is it additive-safe, per Part 3's rules, applied to DDL specifically) and *how* you execute it (does the DDL statement itself lock or rewrite a live table in a way production traffic can't absorb).

On the "what" side: adding a nullable column with no default is additive-safe — existing rows simply have `NULL` in the new column, and old code that doesn't know the column exists is completely unaffected because it never selects or inserts into it. Adding an index is additive-safe in principle, but *how* you add it matters enormously (see below). Adding a new table is trivially additive-safe. Adding a column with a `NOT NULL` constraint and no default, however, is *not* additive-safe on most databases — every existing row would violate the constraint immediately, so the migration either fails outright or (worse) locks the table while it back-fills a default value into every row synchronously, which for a large table can mean a multi-minute or multi-hour table lock. The fix is always the same shape from Part 2: add the column nullable first, backfill it in the background (Part 6), then — as a *separate*, later migration — add the `NOT NULL` constraint once every row actually has a value.

On the "how" side: DDL statements are not uniformly cheap. Some databases can add a nullable column without rewriting the table or taking more than a brief metadata lock (fast on modern Postgres and MySQL for a plain nullable column add, for instance). Others — adding a column with a non-null default on older engine versions, changing a column's type, adding certain constraints — can trigger a full table rewrite, holding a lock for the entire duration, which on a large, actively-written table can mean minutes of blocked writes or even blocked reads. Index creation has the same trap: a plain `CREATE INDEX` typically takes a lock that blocks writes for its full duration, while most modern databases offer a **non-locking / concurrent index build** variant (e.g., `CREATE INDEX CONCURRENTLY` in Postgres) that takes longer to complete but doesn't block production writes while it runs. The rule isn't "avoid DDL on live tables" — it's "know which specific operations on your specific database version lock what, and always reach for the non-locking variant when one exists."

The ordering rule that ties this back to Part 2's discipline directly: **the additive migration ships before the code that depends on it — as a strictly earlier deploy, not bundled into the same one.** If your migration and your application deploy happen to land in the same release, you still sequence them: the schema change runs and completes first, confirmed successful, and only then does the code that reads/writes the new column roll out. Reverse that order — deploy code that references a column before the column exists — and every instance running the new code errors immediately on its first query, with zero grace period, the moment it starts serving traffic.

A closely related discipline: separate the *schema* change from the *data* change entirely, as two different deployable units with two different risk profiles. Adding a column is a schema change — fast, low-risk, affects table structure only. Populating that column for millions of existing rows is a data change — potentially slow, potentially resource-intensive, and exactly the subject of Part 6. Bundling them (add column, then immediately `UPDATE` every row in the same migration) reintroduces the single-giant-lock problem the non-locking DDL techniques exist to avoid.

### Worked example

You need to add a `full_name` column to a `users` table with 40 million rows, ahead of the rename from Part 2's worked example. The safe migration: `ALTER TABLE users ADD COLUMN full_name TEXT NULL` — no default, nullable, which on Postgres is a fast metadata-only operation that doesn't rewrite the table or hold a long lock. You do *not* write `ADD COLUMN full_name TEXT NOT NULL DEFAULT ''` — that variant, depending on database version, can force a full table rewrite under lock. Once the column exists and the migration has completed and been verified, *then* you deploy application code that starts dual-writing to it (Part 7), and *separately* you kick off the batched backfill (Part 6) to populate historical rows. Only after every row has a real value — verified, not assumed — would a later, distinct migration add a `NOT NULL` constraint, and even that constraint-add should use whatever non-locking validation mechanism your database offers rather than a single blocking pass.

### Self-quiz

1. Why is adding a `NOT NULL` column with no default not additive-safe, even though "adding a column" sounds like the textbook-safe case?
2. Give the general rule for sequencing a schema migration relative to the application code that depends on it. What happens if you get the order backwards?
3. Why should populating a new column's values for existing rows be a separate deployable step from adding the column itself?

---

## Part 6 — Batched Backfills: Moving Existing Data Without Feeling It

**Handle:** Moving the existing rows is its own job — do it in small, resumable bites that a crash can't lose and production traffic can't feel.

### The mechanism

Part 5 got you a new, empty (or mostly-null) column. This part is the job that fills it in for every row that existed before the new code started writing it — the data equivalent of the code migration, and a genuinely distinct phase with its own failure modes.

The single worst approach, and the one people reach for instinctively, is one giant `UPDATE users SET full_name = ...` statement covering every row. On any table with meaningful size, this is dangerous for several compounding reasons: it can hold a lock (or generate lock contention) for the statement's entire duration, which could be minutes or hours on tens of millions of rows; it competes with live production traffic for I/O and CPU the whole time it runs; if it fails or gets killed partway through (a deploy, a database failover, an operator mistake), you may be left with an unclear partial state and no easy way to know exactly which rows got updated; and it's an all-or-nothing unit of work with no way to pause, inspect progress, or throttle back if it's causing trouble.

The fix is to run the backfill as a job built around four properties, all of which work together: **batched** (process rows in fixed-size chunks — a few hundred to a few thousand rows per iteration — rather than the whole table in one statement, so any single unit of work is small and bounded); **throttled** (deliberately pause between batches — a short sleep, or dynamically slowing down when you detect elevated database load — so the backfill never competes hard enough with live traffic to cause a visible slowdown); **checkpointed** (after each batch completes, record how far you've gotten — typically the last processed row's ID — so that if the job crashes or is restarted, it resumes from the checkpoint instead of starting over or, worse, silently skipping already-processed rows); and **idempotent** (running the same batch twice, whether due to a retry, a crash-and-resume race, or an operator re-running the job, produces the same correct end state rather than corrupting data or double-applying a transformation — usually achieved by writing the backfill logic as "set to the correct computed value" rather than "increment" or "append").

Batch size and throttle interval are sizing decisions, not defaults you copy from a blog post — they need to be tuned against your actual production load: a batch size that's fine on a quiet analytics table might be too aggressive on a table taking thousands of writes per second from live user traffic. Watch actual database metrics (replication lag, query latency percentiles, lock wait times) while the backfill runs, and be ready to slow it down or pause it entirely if those metrics move.

The backfill also has to survive running *concurrently* with live traffic — which, once you get to Part 7's dual-write phase, means the backfill and the application's ongoing writes are touching the same rows at potentially the same time. This is a specific race worth naming: the backfill reads a batch of rows, computes new values, and writes them back; meanwhile, a live request updates one of those same rows in between the backfill's read and its write. A naively-written backfill can then overwrite the live update with a stale computed value. The usual guard is to make the backfill's write conditional (only update if the row hasn't been touched since the backfill's read, e.g., comparing an `updated_at` timestamp or a version column) so a genuinely concurrent live write always wins over a stale backfill write.

### Worked example

Backfilling `full_name` for 40 million `users` rows from existing `first_name` and `last_name` columns, while the application is live and taking writes. The job processes rows in batches of 1,000, ordered by primary key, using keyset pagination (`WHERE id > :last_id ORDER BY id LIMIT 1000`) rather than `OFFSET`, because offset-based pagination gets slower and skips/duplicates rows as the underlying table changes during a long-running job. After each batch, it records the last processed `id` to a checkpoint table or file. Between batches, it sleeps briefly (50-100ms, tuned against observed database load) to keep production query latency unaffected. Each row's update is written as `full_name = CONCAT(first_name, ' ', last_name)` — a pure, idempotent computation from stable inputs, so re-running any batch twice is harmless. If the job crashes at row 22 million, restarting it reads the checkpoint and resumes from `id > 22,000,000` instead of starting over from zero or leaving a silent gap.

### Self-quiz

1. Name the four properties a well-built backfill job needs, and explain briefly what failure mode each one specifically prevents.
2. Why is a single giant `UPDATE` statement dangerous on a large, actively-written table, even if the computed values themselves are correct?
3. What race condition can occur when a backfill runs concurrently with live application writes, and what's the usual guard against it?

---

## Part 7 — Dual-Write and Dual-Read: Proving the New Path in the Shadow of the Old

**Handle:** Write to both, read from both and compare — prove the new path in the shadow of the old before you bet on it.

### The mechanism

By the end of Part 6, the new shape has yesterday's data, correctly backfilled. It has not yet proven it can hold *today's* data correctly, because nothing is writing to it yet under real production conditions — concurrent requests, edge-case input, retried requests, half-finished transactions. The backfill was a one-time, controlled, batch process; live write traffic is none of those things. This part is where you stop trusting the migration in theory and start proving it in practice, with the old path still fully in charge, so a bug in the new path costs nothing.

Three techniques, usually run together as one continuous phase. **Dual-write**: every write operation (create, update, delete) that touches the entity is modified to write to *both* the old shape and the new shape, in the same logical operation. The old shape remains authoritative the entire time. You have to explicitly decide the failure policy for the new-shape write: **strict** (if the new-shape write fails, the whole operation fails/rolls back — keeps the two shapes provably in sync, but couples your unproven new code's reliability to your proven, live write path) or **log-and-continue** (a failed new-shape write is logged but never blocks the authoritative write — keeps the old path bulletproof, at the cost of needing reconciliation to catch the resulting drift). Most teams choose log-and-continue plus reconciliation, because coupling a proven write path's success to unproven new code is exactly the risk this whole phase exists to avoid.

**Shadow-read** (dual-read with comparison): on read paths, you keep serving the response from the old shape — nothing the user sees changes. But behind that response, you *also* read from the new shape, compare the two results field by field, and emit a metric or log line whenever they disagree. The user never sees the new-shape result; it exists purely to be measured against the old one. This read has to be built so its own failure can never touch the real response — wrapped so an exception in the shadow comparison is swallowed entirely, and ideally run asynchronously or off the hot path so it can't add latency either.

**Reconciliation**: dual-writes will drift regardless of how carefully you build them. A write to the old shape can succeed while its paired write to the new shape fails (network blip, contention, a bug); a backfill can miss rows created in a race with its own read. A periodic reconciliation job — same batched/throttled/checkpointed/idempotent shape as the Part 6 backfill, just scoped to "rows touched since last run" rather than the whole table — walks recent rows, compares old versus new, and repairs the new shape to match the old (never the reverse, while old is still authoritative).

The reason all three run together, rather than any one alone: dual-write tells you "did the write path attempt to reach both shapes," shadow-read tells you "does the readable result actually agree right now," but only running both concurrently against real, uncurated production traffic tells you the thing you actually need before betting on the new path — does it agree, continuously, under real conditions, with no human hand-picking which requests get tested. The exit criterion for this phase is a measured bar, not a calendar date: mismatch rate at or below an explicitly agreed threshold, sustained over a real observation window under full production traffic, with reconciliation continuously closing the small residual gap. "We dual-wrote for two weeks" tells you time passed; it tells you nothing about whether the new shape is actually correct.

### Worked example

Continuing the `users.full_name` → `first_name`/`last_name` migration. Dual-write wraps the existing update path: inside one transaction, write `full_name` (authoritative) then attempt to write `first_name`/`last_name`; if that second write throws, log-and-continue — increment a `dualwrite.new_shape_failure` metric, don't roll back the authoritative write. Shadow-read wraps the existing read path: fetch `full_name` as before and return it unchanged to the caller, but also, in a swallowed try/except that can never raise to the caller, fetch `first_name`/`last_name`, reconstruct a full name from them, and compare it to the authoritative value — on mismatch, increment `shadowread.mismatch` and log the specific IDs and values involved (never just "a mismatch occurred somewhere"). Reconciliation runs on a schedule against rows touched since its last run, recomputing the expected `first_name`/`last_name` from `full_name` and repairing any row where the stored values don't match, incrementing `reconcile.repaired` for each fix. You watch `shadowread.mismatch` and `reconcile.repaired` daily; the exit bar might be "zero content mismatches (timing-window mismatches on fast-changing rows are common and often acceptable; content mismatches are not) over two full weeks of production traffic" — and only once that bar is actually met do you move to Part 8's cutover.

### Self-quiz

1. Why is shadow-read still valuable even after dual-write has been running cleanly for a while — what does dual-write's success/failure logging *not* tell you that shadow-read catches?
2. If you choose log-and-continue for a failed new-shape write, what mechanism is now doing the work of eventually making the new shape correct?
3. What's the actual exit criterion for this phase, and why isn't "we dual-wrote for two weeks" sufficient on its own?

---

## Part 8 — Flagged Cutover and the Rollback Plan

**Handle:** The cutover is a switch you can flip back in seconds — until the contract step removes the old shape and there's no going back.

### The mechanism

Part 7 proved, with measurement, that the new shape agrees with the old one under real traffic. This part is the actual moment of trust: switching the source of truth from old to new. The entire point of doing this behind a **feature flag** rather than a code deploy is speed and safety of reversal — a flag flip is a configuration change, propagating in seconds to milliseconds depending on your flag system, with no build, no deploy pipeline, no rolling-restart delay. Compare that to reverting via a code deploy, which even in a fast CI/CD setup takes minutes and carries its own risk of introducing a *new* bug in the revert itself. A flag makes "go back to how it was a moment ago" nearly instantaneous and nearly risk-free, which is exactly the property you want available at the single riskiest moment in the whole migration.

The mechanics: the flag gates which shape is treated as authoritative for reads (and, once reads are trusted, eventually for writes as well, though often reads flip first since read failures are usually easier to detect and cheaper to recover from than write failures). Flipping it on doesn't remove the old shape or the old code path — both still exist, both are still being maintained by the dual-write/dual-read machinery from Part 7 — it just changes which one answers real requests. This is why the cutover step is reversible in a way the eventual Contract step (Part 2) is not: as long as the old shape still exists and is still being kept in sync, flipping the flag back is a complete, clean revert. The instant you delete the old shape, that safety net is gone permanently.

Because this step is where real risk gets taken, it needs **pre-agreed abort criteria**, decided *before* you flip the flag, not improvised in the moment when something looks off. Vague criteria ("watch it and see") invite exactly the failure mode this discipline is meant to prevent — someone staring at a dashboard arguing in real time about whether an elevated number is "probably fine." Good abort criteria are specific and numeric: error rate above X% for Y minutes, a specific alert firing, a customer-facing symptom reported through a specific channel, a mismatch/diff rate (carried over from Part 7's shadow-read metrics, which don't have to stop just because you've cut over) crossing a threshold. Decide these numbers and who has the authority to pull the flag back, in writing, ahead of time.

The concept of a **point of no return** matters here specifically because not every step in a migration is equally reversible. Flipping the cutover flag: fully reversible, instantly. Running the backfill: reversible in the sense that it only adds data, doesn't remove anything — but re-running it after further live writes have happened needs reconciliation logic to still be correct, so it's "reversible with care," not "reversible for free." The **Contract** step from Part 2 — actually dropping the old column, deleting the old code path, removing the old API field — is irreversible in the practical sense: once it's shipped, going back means writing a *new* migration to re-add and re-populate the old shape, which is a fresh piece of engineering work, not a flag flip. This is exactly why Contract is sequenced last, gated on real verification evidence rather than elapsed time, and treated as a distinct, deliberate deploy rather than something you fold into the cutover.

The practical sequencing rule that falls out of this: stay reversible for as long as possible. Don't contract early "to clean up" while you're still building confidence in the cutover — the entire value of the flag-based design is that it buys you a long window where you can watch real production behavior on the new path and still bail out cleanly if something's wrong. Spend that window; don't rush past it.

### Worked example

The `users.full_name` migration reaches its cutover moment. Pre-agreed abort criteria, written down before the flag flips: shadow-read mismatch rate (still running, even post-cutover, as an ongoing sanity check) exceeding 0.1% sustained for 15 minutes; a spike in 5xx errors on any endpoint touching user names above baseline-plus-3-standard-deviations for 10 minutes; any customer-reported name-corruption ticket. Authority to pull the flag back is explicitly assigned to the on-call engineer, with no approval chain required — a rollback should never be gated behind a meeting. The flag flips: reads now come from `first_name`/`last_name`, reconstructed for any code path still expecting `full_name`. The team watches the dashboard for the agreed observation window. If any abort criterion trips, the flag flips back — a change that takes effect in seconds, with the old shape still fully intact and still being dual-written to, so nothing about the flip-back requires new code or a new deploy. Only once the observation window closes clean does the team move toward Part 2/10's Contract step — and even then, Contract ships as its own separate, later deploy, not bundled into the cutover.

### Self-quiz

1. Why does gating the cutover behind a feature flag make it meaningfully safer than gating it behind a code deploy?
2. What makes the Contract step qualitatively different from every step before it, in terms of reversibility?
3. Why do abort criteria need to be specific and numeric, decided before the flag flips, rather than judged in the moment?

---

## Part 9 — Evolving APIs and Events for Clients You Don't Control

**Handle:** Parallel change reaches past your database — the same add-then-remove discipline governs every API and event contract, especially for the clients you'll never get to redeploy.

### The mechanism

Every part so far has assumed you control both ends of the coexistence window — you deploy the old service, you deploy the new service, all on your own fleet, on your own schedule, and the overlap lasts minutes to hours. APIs and events break that assumption. The "old version" of your API contract might be a mobile app a user installed eighteen months ago that's never been updated, about to come back online and call an endpoint expecting a field shape that's since changed. The "old version" of your event schema might be a partner company's nightly batch job with a change-review process measured in quarters. You can't force these forward. You often can't even see most of them running.

This changes three things relative to an internal, fully-controlled coexistence window. First, **versioning becomes a first-class, explicit contract**, not an implementation detail — internally you can often get away with "the new field is additive, everyone reads it eventually," but externally you need a real mechanism (a version in the URL path, a version header, a `schema_version` field inside a stable envelope) because you need to know precisely which shape any given caller expects, and the caller needs a way to declare it. Second, **the blast radius of a breaking change is unbounded and effectively unrecoverable** — an internal service that breaks during a bad deploy gets fixed by rolling that deploy back; a mobile app that shipped a breaking assumption about your API gets fixed only when every affected user updates, which for a meaningful fraction of users, never fully happens. Some percentage of traffic will always be running a version from a year ago; plan for that population as permanent, not transient. Third, **deploy ordering has a dependency direction you don't fully control** — for your own services you choose the order new code and new schema roll out; for a public API, the people making requests (clients) and the people serving them (your servers) update independently, and only one direction is yours. The rule that follows: your server must always be able to serve the oldest client version you still support, and new capabilities are opt-in, signaled by version, never assumed present.

This is Part 2's expand-contract shape applied to a boundary you don't fully control, with the Contract step now *conditional* rather than scheduled. Classify every change as additive-safe or breaking (Part 3's rules, unchanged). If additive-safe — new optional field, new endpoint, new event type — ship it without a version bump; old clients with tolerant parsers ignore it, new clients use it when ready, no coordination needed, and this should be the large majority of your changes. If breaking, pick a versioning mechanism up front and use it consistently across the whole surface: URL path versioning (`/v1/orders`, `/v2/orders` — most explicit, easiest to route and monitor, but means maintaining parallel endpoint logic), header/media-type versioning (cleaner URLs, easier for clients to get wrong, harder to spot in logs), or field-level versioning inside a stable envelope (`schema_version: 2` — common for events, lets one consumer handle multiple schema generations in one code path). Ship the new version alongside the old, never in place, with both fully and correctly implemented — a thin translation shim from new logic back to old shape is often the right early move for a single source of truth internally, but watch it, because a shim quietly rots into the buggiest code in a service once everyone assumes it's "just a passthrough."

You cannot know if it's safe to retire an old version without production visibility into who's still using it — version-tagged metrics from day one, sliceable by client ID or app version, are not optional. Retirement then takes one of two shapes depending on who the consumer is: for a B2B partner, a contractual sunset date they've agreed to, with a deprecation warning surfaced in the run-up. For a consumer mobile app, "wait for everyone to update" is not a real plan — the honest options are a hard, in-app minimum-version gate that shows a "please update" wall, or accepting a permanent compatibility shim because a meaningful tail of old-version traffic never disappears. Events carry a sharper danger than synchronous APIs here: a broken API call gets an immediate, visible error the caller can act on, while an event consumer with a strict deserializer often fails silently — the message lands in a dead-letter queue nobody's watching, or the consumer process stalls without advancing its offset, and the break can go unnoticed for a long time.

### Worked example

Adding `estimated_delivery_date` to an order API response is purely additive — ship it on the existing endpoint, no version bump, tolerant clients absorb it automatically. Separately, renaming `total` (a string, `"42.00"`) to `total_amount` (a number, `42.00`) is two breaking changes stacked together, and it needs the full treatment: `/v1/orders` keeps returning `{ total: "42.00", ... }` forever (or until formally retired), `/v2/orders` returns `{ total_amount: 42.00, ... }`, and the server computes the underlying value once and shapes it twice rather than duplicating business logic across two handlers. Every request gets tagged with its API version in metrics, feeding a dashboard sliced by client ID — that dashboard, not a calendar date, is what eventually tells the team whether `/v1` can be deleted. For the event-stream equivalent, an `order.shipped` event carries a `schema_version` field, and both `schema_version: 1` (with `total`) and `schema_version: 2` (with `total_amount`) get published simultaneously for as long as any known consumer hasn't confirmed migration — a consumer switches its parsing logic on that field and never assumes v1 stops arriving on any particular date.

### Self-quiz

1. Why can't you treat a public mobile app as "just another node in a rolling deploy" the way you would an internal service?
2. You need to rename a field in an event schema. What's the parallel-change shape for that change, and which single step from the internal Rung 2 workflow may simply never happen here?
3. Why is a strict, failing deserializer on an event consumer more dangerous in practice than a strict parser on a synchronous API client?

---

## Part 10 — The Architect: Orchestrating a Full Multi-Surface Parallel Change

**Handle:** Master the whole choreography — rename a column with zero downtime across every surface — and know when the honest answer is a five-minute maintenance window instead.

### The mechanism

Every part before this one handed you one tool, usable in isolation: expand-migrate-contract as the universal shape (Part 2), additive-vs-breaking as the classifier (Part 3), rolling/blue-green/canary as delivery mechanics (Part 4), additive DDL ordering (Part 5), batched backfills as the data technique (Part 6), dual-write/dual-read as the proof technique (Part 7), flagged cutover as the reversibility technique (Part 8), tolerant API/event evolution for clients you don't control (Part 9). Each one, alone, is close to mechanical once you've internalized it.

A real change is never just one of these — it's all of them, layered on top of each other, with dependencies running in every direction. Rename a database column, and you've also got to decide whether that rename propagates to your API responses (or stays hidden if the API name was already decoupled from the storage name — a lucky break, if you have it), to the events you emit, to internal service-to-service contracts, and to the awareness of every other team whose code reads that field. The database doesn't care what order you touch things in. The people, processes, and external systems reading from your API and consuming your events absolutely do.

Being the architect of a multi-surface change means inventorying every surface that touches the thing you're changing — not just "the database and the API" but: schema (the column itself, plus indexes, foreign keys, materialized views, stored procedures downstream of it); API (whatever field name your REST/GraphQL/RPC layer exposes, which may already differ from the column name — good, that decouples you — or may be a straight pass-through — bad, the rename leaks outward); events (anything published with the old field name baked into the payload, plus every consumer's deserialization code, plus any historical event replay that reads messages written under the old schema); internal services (other teams' code querying your database directly, or calling your internal RPCs); and external/un-upgradeable clients (mobile apps in app-store review queues, third-party integrations, customer webhooks, a browser tab loaded six hours ago). Each of these has its own coexistence window (Part 1) and its own compatible-change rules (Part 3). The architect's job is to find the union of all those constraints and produce one sequence that never violates any of them simultaneously.

These surfaces form a dependency graph with a specific, teachable shape: schema expand always sits at the root, because every other surface's new shape (dual-write, API field, event field) needs somewhere to write to or read from before it can exist. Contract always sits at the leaves, because nothing can be safely removed until every dependent surface has stopped needing the old shape — which, by definition, is the last thing to become true. In between, some steps can run in parallel with each other (adding the API field and adding the event field don't block one another) while others are strictly sequential (you cannot dual-write to a column that doesn't exist yet). Critically, the Contract phase for the *whole change* doesn't happen when your own deploy finishes — it happens when the *last dependent surface* has moved off the old shape. If a mobile client only upgrades when a user happens to open the app, and some fraction of your install base hasn't opened it in months, your contract step for that surface is blocked for as long as that tail persists — or you accept a documented, agreed-upon breakage past a published sunset date, or you keep a compatibility shim indefinitely. That's not a flaw in the plan; that's the plan correctly reporting a real constraint.

The other half of being the architect is the honesty check this whole course has been building toward: parallel change costs real things — engineering time to build the expand/contract scaffolding, calendar time to wait out backfills and client tails, and the operational risk of running two code paths simultaneously for weeks. If the system is a batch reporting pipeline with five known, entirely internal consumers, all on your own deploy schedule, an announced 20-minute maintenance window on a quiet Sunday is genuinely cheaper and lower-risk than a three-week parallel-change campaign. The bias this entire course has toward zero-downtime technique is not a rule that downtime is always wrong — it's a rule that says: know what the alternative actually costs, on both sides, and choose deliberately instead of defaulting into either extreme out of habit.

The meta-workflow, composing everything from Parts 2 through 9 rather than replacing any of it: inventory every surface; classify each as internal (you control the deploy schedule) or external (you don't); draw the dependency graph and find the true critical path (usually the slowest external consumer); explicitly decide whether this actually qualifies for a maintenance window instead of the full campaign, and write the answer down; sequence the deploys so each one is safe alongside the deploy immediately before and after it (Part 3's compatibility rules, applied transitively across a whole chain); execute expand across schema, then internal dual-write, then additive API/event fields, each its own verified deploy; backfill and run the dual-read/shadow-diff window to prove correctness before trusting anything; cut over reads behind a flag with abort criteria decided in advance; wait out the external-client tail, tracked by real version-usage telemetry, not hope; and contract each surface independently, as its own deploy, gated on its own verification evidence — not all bundled together "to save time."

### Worked example — the capstone: renaming `users.name` to `users.full_name` with zero downtime

The column is read directly by your own API service (internal, you control it) and also appears verbatim in a `user.updated` event that at least one external partner integration consumes (external, you don't control their deploy). This is deliberately the hardest realistic version of the rename that's been running through this whole course, because it forces every part to actually cooperate.

**Phase 1 — Expand.** `ALTER TABLE users ADD COLUMN full_name TEXT NULL` — nullable, no default, a fast metadata-only operation (Part 5). Deploy dual-write: every insert/update now writes both `name` and `full_name` (Part 7), with log-and-continue as the failure policy so the proven `name` write path stays bulletproof. Backfill `full_name` from `name` in batched, throttled, checkpointed passes (Part 6). Deploy: the API response includes both `name` and `full_name` (Part 3's additive-safe rule — this needs no version bump, since it's a pure addition). Deploy: the `user.updated` event payload includes both `name` and `full_name` (Part 9 — additive on the wire, no schema-version bump needed yet because nothing's being removed).

**Phase 2 — Verify.** Run dual-read with comparison in the shadow: read `full_name`, reconstruct-and-diff against `name`, log every mismatch, without ever letting the comparison affect a real response (Part 7). Watch the diff rate against a pre-agreed bar before trusting the new path with anything real.

**Phase 3 — Migrate.** Flip a feature flag: the app now reads `full_name` as the source of truth, with pre-agreed, numeric abort criteria still live and someone specific holding authority to flip it back (Part 8). Meanwhile, send the external partner a formal deprecation notice with a published sunset date for the `name` field in the event payload — this begins the client-you-don't-control tail (Part 9), and it's explicitly not on your schedule.

**Phase 4 — Contract, gated independently per surface.** The database and your own internal API can contract as soon as they're independently verified — they only depend on surfaces you control, so don't hold a healthy, low-risk cleanup hostage to the slowest external party. `ALTER TABLE users DROP COLUMN name`; drop `name` from the internal API response; both ship as their own separate, boring deploys. The event field's `name` attribute stays in the payload until the external partner explicitly confirms migration or the published sunset date passes — only then does dropping `name` from the event become safe, and even then it's its own deploy, independently revertible from the schema and API contract steps that already happened.

The sequencing decisions embedded in that phase list are the entire point of this part: schema and internal API contract *independently and earlier* than the event field, because they only depend on surfaces you control — don't let a slow external consumer block a cleanup that doesn't actually depend on them. The event field is the long pole, because an external partner sets the pace, not you, which is exactly Part 9's "clients you don't control" problem showing up as the binding constraint on the entire campaign's real-world timeline. And if the partner integration turns out to be unresponsive, or the sunset date keeps slipping, that's the signal to escalate to a formal, permanent API-versioning posture (return both fields indefinitely behind version negotiation, or hold a hard sunset date and accept that breakage after it is a documented, agreed-upon outcome, not a rollback failure) — not a signal to quietly wait forever.

### Self-quiz

1. Why does the contract phase for the event field in this capstone have to wait for the external partner, while the contract phase for the database column and internal API doesn't?
2. Why does schema expand always sit at the root of the multi-surface dependency graph, and contract always at the leaves, regardless of how many surfaces are involved?
3. Under what conditions is an announced maintenance window the more honest engineering choice than running the full parallel-change campaign — and why is that not the same as "downtime is always acceptable"?

---

## Closing the loop

Ten parts, one shape repeated at every scale. A live system can't change atomically (Part 1), so every change gets staged as expand-migrate-contract (Part 2), where "expand" only counts if it's genuinely additive-safe by a precise rule (Part 3), delivered onto a live fleet through a deploy mechanic whose coexistence window you chose on purpose (Part 4). Applied to a database specifically, expand means safe, non-locking DDL that ships strictly before the code depending on it (Part 5), and the data behind that schema moves in small, resumable, throttled batches, never one giant transaction (Part 6). Before you trust the new shape with anything real, you prove it in the shadow of the old one — writing to both, reading from both, diffing continuously (Part 7) — and only then do you flip the switch, behind a flag, with abort criteria decided in advance and a clear-eyed understanding of exactly which step is your last chance to reverse cleanly (Part 8). The same discipline extends past your own infrastructure to APIs and events, where some of your consumers you'll never get to force forward, and "contract" becomes a conditional outcome rather than a scheduled one (Part 9). And the whole thing, run for real, is never one surface at a time — it's a dependency graph across schema, API, events, and clients you don't control, sequenced so nothing observes a state it can't handle, with the discipline to know when a short, honest maintenance window beats three weeks of scaffolding for a five-consumer internal pipeline (Part 10).

If you remember nothing else: **stop asking "how do I change X," start asking "what does the old version assume, what does the new version assume, and does that assumption still hold while both are running."** Every technique in this course is a specific, teachable answer to that one question, applied to a different surface.
