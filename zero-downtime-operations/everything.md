Zero Downtime Operations. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/high-level-lesson.md)
5. [The Coexistence Problem](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L01-the-coexistence-problem.md)
6. [Parallel Change Expand Contract](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L02-parallel-change-expand-contract.md)
7. [Compatible Changes](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L03-compatible-changes.md)
8. [Deploy Mechanics Rolling Blue Green Canary](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L04-deploy-mechanics-rolling-blue-green-canary.md)
9. [Schema Expand Safe Ddl](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L05-schema-expand-safe-ddl.md)
10. [Batched Backfills](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L06-batched-backfills.md)
11. [Dual Write Dual Read](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L07-dual-write-dual-read.md)
12. [Flagged Cutover And Rollback](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L08-flagged-cutover-and-rollback.md)
13. [Evolving Apis And Events](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L09-evolving-apis-and-events.md)
14. [Orchestrating Multi Surface Change](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/lessons/L10-orchestrating-multi-surface-change.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/zero-downtime-operations/dictionary.md)


Part 1. Index.

Zero Downtime Operations.
The unified expand contract / parallel change discipline across schema, API, and clients.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Rate Yourself 1 10.

Zero downtime work is judged by what stays up while you change it. Be ruthless: a technique you have only read about is not one you have. If you can do the thing described on a real, live system without looking it up or asking for hand holding, you are at that level. If you have heard the term but would freeze during a mid deploy incident, you are one level below.

1, The Coexistence Problem.
You can explain why a running system can never change two coupled things atomically, and why old and new code always overlap during a deploy.
You can say what "downtime" actually buys, a moment where nothing is coexisting, and why teams reach for it.
You can point at a change and say "this would break if old and new ran at the same time" without looking it up.

2, Parallel Change.
You can recite the expand becomes migrate becomes contract (parallel change) shape and explain why the old shape stays intact until the very end.
You can take a "rename this thing" request and sketch it as add new / move over / remove old across separate steps.
You know that skipping the contract step is the most common failure, not a shortcut.

3, Compatible Changes.
You can classify a proposed change as additive safe or breaking without a reference, for a schema, an API payload, or an event.
You can write a reader that tolerates fields it doesn't recognize and missing fields it expects (a tolerant reader).
You can explain backward vs forward compatibility and which one a mixed version fleet needs.

4, Deploy Mechanics.
You can contrast recreate, rolling, blue green, and canary and pick one against explicit constraints (downtime tolerance, cost, rollback speed, statefulness).
You can explain connection draining, graceful shutdown, and readiness vs liveness probes, and why skipping them turns "zero downtime" into dropped requests.
You can describe the coexistence window a rolling deploy creates and why it forces compatible code.

5, Schema Expand.
You can add a column, index, or table to a live database without locking it, choosing non blocking DDL (e.g. concurrent index builds, nullable adds) unaided.
You can state the ordering rule between a schema migration and the code deploy that uses it, and why additive migrations ship first.
You can spot a DDL statement that will rewrite or long lock a large table before you run it.

6, Batched Backfills.
You can design a backfill as a separate phase from the schema change, batched, throttled, checkpointed, and idempotent, so it survives a crash and resumes.
You can size a batch and a throttle against production load instead of running one giant UPDATE.
You can make a backfill safe to run repeatedly and concurrently with live dual writes.

7, Dual Write, Dual Read.
You can run a transition window that writes to both the old and new shape at once and keeps them consistent.
You can shadow read both paths and diff them to prove the new path is correct before trusting it.
You can reason about the ordering and failure cases of a dual write (one write succeeds, the other fails) and reconcile the drift.

8, Flagged Cutover & Rollback.
You can gate the read/write cutover behind a flag so the flip is instant and instantly reversible, without a deploy.
You can write numeric abort criteria before a cutover and name the exact step that becomes the point of no return.
You can identify which parts of a parallel change can roll back and which can only roll forward, and plan the sequence so rollback stays possible as late as possible.

9, API & Event Evolution.
You can evolve an API or event schema additively so producers and consumers on different versions stay mutually compatible during a rollout.
You can sequence dependent deploys (a consumer must not require a capability its producer hasn't shipped) and design a deprecation window for it.
You can handle clients you cannot force upgrade (mobile apps, third parties) and keep the old contract alive until they drain.

10, The Architect.
You can orchestrate a full multi surface parallel change end to end, schema, API, events, and un upgradeable clients, sequencing every step so old and new coexist at every intermediate moment.
You can ship a column rename with zero downtime and track the contract phase cleanup to completion rather than leaving orphaned scaffolding.
You can judge when zero downtime effort is not worth it and a short, honest maintenance window is the right call, and you make the safe parallel change path the org's default.


Part 3. Concepts.

The Route Up.

One discipline runs through this whole guide: parallel change (expand contract). Because a live system can never swap two coupled things atomically, every change must be staged so the old shape and the new shape coexist, in the database, in the API, in event streams, and across clients you don't control, until the last reader has moved and the old shape can finally be removed. Each rung assumes only the ones before it. The capstone is the canonical exam question: ship a column rename with zero downtime.
The Coexistence Problem.

Cluster: Live systems can't change atomically; during any deploy old and new code run simultaneously; downtime as the naive escape hatch that buys an empty, coexistence free moment; coupled changes as the thing you can never flip at once; why "just deploy it" breaks under load.

Handle: In a running system there is no single instant when everything is the new version, so design as if old and new are always shaking hands.

Lesson becomes
Parallel Change.

Cluster: The expand becomes migrate becomes contract shape; additive first, never transform in place; the old shape stays fully intact until nothing reads it; each beat is an independent, deployable step; skipping contract as the dominant failure mode (leftover scaffolding, not a shortcut).

Handle: Never rename, add the new, move everyone over, then remove the old, as three separate moves.

Lesson becomes
Compatible Changes.

Cluster: Additive safe vs breaking changes across schema, API payloads, and events; backward vs forward compatibility; the tolerant reader (ignore unknown fields, cope with missing ones); what a mixed version fleet actually requires; adding is safe, removing/renaming/tightening is not.

Handle: Only adds are free, a live system forgives new fields and punishes removed or renamed ones.

Lesson becomes
Deploy Mechanics.

Cluster: Recreate, rolling, blue green, and canary strategies and their trade offs; the coexistence window a rolling deploy creates; connection draining and graceful shutdown; readiness vs liveness probes and health checks; load balancer behavior; double capacity cost of blue green vs the gradual exposure of canary.

Handle: How bytes reach the fleet decides how long old and new must shake hands, and draining is what keeps in flight requests from being dropped mid handshake.

Lesson becomes
Schema Expand.

Cluster: Additive migrations as the expand step; non locking DDL (nullable column adds, concurrent index builds); DDL that rewrites or long locks a large table and how to avoid it; the ordering rule, additive migration ships before the code that uses it; separating schema change from data change.

Handle: Expand the schema before the code that needs it, and only with changes that don't take a lock a live table can't afford.

Lesson becomes
Batched Backfills.

Cluster: Backfill as a phase distinct from the schema change; batched, throttled, checkpointed, idempotent, resumable jobs; sizing batch and throttle against production load; surviving a crash mid run; running safely alongside live dual writes; never one giant UPDATE.

Handle: Moving the existing rows is its own job, do it in small, resumable bites that a crash can't lose and production traffic can't feel.

Lesson becomes
Dual Write, Dual Read.

Cluster: The transition window; writing to both old and new shapes at once and keeping them consistent; shadow reading both paths and diffing to prove correctness before trusting the new one; partial write failure (one side succeeds, one fails) and reconciliation; ordering of the two writes.

Handle: Write to both, read from both and compare, prove the new path in the shadow of the old before you bet on it.

Lesson becomes
Flagged Cutover & Rollback.

Cluster: Gating the read/write switch behind a feature flag for an instant, deploy free flip; kill switch revert; pre agreed numeric abort criteria; the point of no return and roll forward only territory; which step of a parallel change is reversible; sequencing so rollback stays possible as late as possible; the contract step as the irreversible one.

Handle: The cutover is a switch you can flip back in seconds, until the contract step removes the old shape and there's no going back.

Lesson becomes
API & Event Evolution.

Cluster: Evolving APIs and event schemas additively so producers and consumers on different versions stay mutually compatible; versioning and schema registries; dependency ordering of dependent deploys (consumer never requires what the producer hasn't shipped); deprecation windows; clients you can't force upgrade (mobile, third parties) and keeping the old contract alive until they drain.

Handle: Parallel change reaches past your database, the same add then remove discipline governs every API and event contract, especially for the clients you'll never get to redeploy.

Lesson becomes
The Architect.

Cluster: Orchestrating a full multi surface parallel change end to end, schema + API + events + un upgradeable clients, sequenced so old and new coexist at every intermediate moment; the canonical zero downtime column rename; tracking contract phase cleanup to completion; judging when a short honest maintenance window beats the cost of zero downtime; making the safe parallel change path the org default.

Handle: Master the whole choreography, rename a column with zero downtime across every surface, and know when the honest answer is a five minute maintenance window instead.

Lesson becomes


Part 4. High Level Lesson.

Zero Downtime Operations: The Complete Mini Course.
One self contained pass through the whole ladder, the discipline that lets a live system change without ever going dark. Read it end to end, then use it as a standalone script for voice Q&A: every term this course uses is defined inside it, so there's nothing to look up elsewhere.

How to use this.

This is one course in ten parts, one part per rung of the ladder. Each part gives you the Handle (the one sentence idea to hold onto), the mechanism explained in full, a worked example, and a short self quiz. The parts build on each other in order, Part 4 assumes you've internalized Parts 1 3, but each part is written so you could also drop into the middle of a conversation about it without re deriving everything from scratch. The whole course drives toward one capstone move: shipping a column rename with zero downtime, touching schema, API, events, and clients you don't control, without a single dropped request. Part 10 is that move, spelled out completely.

If you're doing this as spoken Q&A, treat each part's self quiz as a script, ask them of yourself, answer out loud, then check your answer against the reasoning in that part's prose (there are no hidden answer keys here; the answers are the explanations themselves, so re read the mechanism section if you get stuck).

Part 1, The Coexistence Problem: Why You Can't Change Two Things at Once.

Handle: In a running system there is no single instant when everything is the new version, so design as if old and new are always shaking hands.

The mechanism.

Start from a physical fact, not an engineering opinion: a live, distributed system cannot flip from "old" to "new" atomically, because "the same instant" doesn't meaningfully exist across independent machines connected by a network with nonzero latency. There's no shared clock tick you can point every server, every open connection, every queued message, and every remote client at simultaneously. Even a single process can't do it cleanly, code serving a request when you send it a shutdown signal either finishes that request against the old assumptions or gets killed mid flight.

So picture a rolling deploy of four API instances behind a load balancer. Halfway through, two run the old code and two run the new code. There's no global switch, there's a ragged edge, a period of minutes (sometimes much longer) where the fleet is genuinely mixed. And it's not just your app instances. Widen the lens to everything touching one logical change: the database is a single shared resource both versions read and write during the rollout, so if the new code expects a column the old code's writes never populated, the old code's rows are incomplete from the new code's point of view. In flight requests, a long transaction, a multi step checkout, a websocket, can straddle the deploy boundary even when no single request does. Caches and queues hold data or messages produced by one version and consumed by the other. And clients you don't control at all, mobile apps, third party integrations, other teams' services, run whatever version they happen to have installed, on their own schedule entirely. From their point of view, every moment is a coexistence window, indefinitely.

Downtime is the historically obvious way to sidestep this: stop everyone, change everything, start everyone back up together. It genuinely works, it makes the overlap window contain zero live traffic, which is a legitimate way to buy atomicity. But you pay for that atomicity with availability, and most systems today (multi timezone users, an SLA, a headline risk in "we're down for ten minutes") can't spend that currency casually.

The reframe this whole course is built on: stop trying to eliminate the overlap and start designing so the overlap is survivable. Once you accept overlap is mandatory, the engineering question changes shape. It's no longer "how do I change the database schema", it's "what does the database look like to an old process and a new process at the same moment, and are both of their assumptions still true?" It's no longer "how do I deploy the new API", it's "what happens when an old client calls the new API, and a new client calls the old API, during the rollout?" Every technique in the rest of this course, additive migrations, batched backfills, dual write/dual read, feature flagged cutovers, tolerant API readers, is a specific answer to variations of that one question.

Three things stretch the coexistence window further than people expect, and each one maps to a later part of this course. Deploys aren't instantaneous even for your own fleet, rolling deploys, health checks, and connection draining deliberately stretch the code transition out because doing it slowly and checkably is safer than doing it all at once (Part 4). Data outlives code, a row written under the old schema doesn't spontaneously update itself when new code ships; migrating existing data is a separate, often much longer running process layered on top (Parts 5 7). And some clients never "finish" upgrading on your timeline, a mobile app version, a partner integration, a browser tab left open overnight extend the window from minutes to indefinitely (Part 9).

Worked example.

You're planning to rename user name to full name on a users table read by three services. Before touching anything, you build a coexistence map: one row per surface, columns for how long it stays mixed, what the old version assumes, what the new version assumes, and whether those assumptions conflict. App instances stay mixed for about five minutes during the rolling deploy, a real but short conflict. Database rows stay mixed until the backfill finishes, which could be hours, and the conflict is stark: most rows have neither the old assumption satisfied cleanly nor the new one populated yet. A mobile client stays mixed for weeks, bounded by app store adoption you don't control, and the conflict there is permanent until you formally deprecate. Ranking these by duration tells you your actual constraint isn't the deploy, it's the mobile client. Design for that, not for the five minute optimistic case.

Self quiz.
Why is atomic cutover across a distributed system not achievable, even in principle, not "hard," but actually impossible?
Name three surfaces besides your app servers that can independently sit in a mixed old/new state, and give a realistic estimate of how long each stays mixed.
Restate the core reframe of this part: instead of asking "how do I change X," what question should you ask instead?

Part 2, Parallel Change: The Expand Migrate Contract Shape.

Handle: Never rename, add the new, move everyone over, then remove the old, as three separate moves.

The mechanism.

Part 1 established that a live system can't change atomically. This part is the universal answer to "so what do I actually do about it." Every risky production change decomposes into two kinds of work people instinctively bundle together, and parallel change insists on separating them: adding capability (a new column, field, endpoint, topic, additive, nothing that currently works can break because nothing depends on it yet) and removing capability (dropping the old column, deleting the old endpoint, destructive, because something might still depend on it). The trap is doing both in one deploy. "Rename the column" sounds like one action, but it's secretly "add new, migrate everyone, remove old" compressed into a single migration. Compress it, and you've made an atomic looking change to a system that cannot change atomically, the rolling deploy from Part 1 will always have a moment where some instances have run the migration and some haven't, and if the migration itself deletes the old column, the instances still running old code (which reads that column) start throwing errors mid deploy.

Parallel change names the three steps and forces them into separate deployable units. Expand: add the new shape, additively, and ship it alone, nothing reads from it yet in a way that breaks if it's momentarily empty, old code paths are completely untouched, this deploy should be a no op from the old code's point of view. Migrate: move producers and consumers onto the new shape, in dependency order, while the old shape keeps working the whole time, writers move first (so the new shape has fresh data before anyone reads it), then backfill existing data, then readers move next, one deployable group at a time. This phase is usually many deploys spread over whatever time verification demands, not one. Contract: remove the old shape, once, and only once, you've verified nothing depends on it anymore.

The critical property every phase must have: at every point in time, the system works, whether you're mid expand, mid migrate, or mid contract, including if you pause indefinitely between phases. That's not a nice to have, it's the definition of the technique. If pausing for a week between Expand and Migrate would break something, you haven't actually expanded, you've relabeled a breaking change and hidden the danger in the gap between two deploys.

Why three beats and not two? You might think "add new, then remove old" would suffice. But "remove old" is unsafe until you've verified nothing uses it anymore, and that verification takes calendar time, not code time, you watch metrics, you check for stragglers (an old mobile client, a batch job, a cached integration), and you don't contract until you're confident. Two beats collapses "add" and "verify then remove" together and reintroduces the exact danger parallel change exists to avoid: pulling the rug out while someone's still standing on it.

Why is each beat its own deploy rather than one deploy with three internal steps? Because a single migration script that does add column, backfill, drop old column in sequence reintroduces atomicity into a place the surrounding system still can't support it. Your application's rolling deploy takes minutes; the confidence building period before it's safe to drop the old column might take days or weeks. Separate deploys let that calendar time live between deploys instead of inside one script racing your own rollout.

A common confusion worth naming precisely: parallel change is not the same thing as dual write. Dual write (Part 7) is one specific technique used during the Migrate phase, typically for data. Parallel change is the outer three beat shape that dual write lives inside, you can run a parallel change API deprecation with zero dual writing at all, if old and new endpoints just both work off the same underlying data.

Worked example.

Renaming username to handle on a users table, read and written by three services (API, batch importer, admin tool), with zero downtime and zero window where a request can 500. The end state, stated in one sentence: handle replaces username, and nothing reads or writes the old column. Expand (deploy number 1): add handle as a nullable column with no default; ship code that writes both username and handle on every write path; verify by watching write side error rates, not by reading. Migrate (deploy number 2.N): writers move first, each of the three services starts writing handle before any of them reads it; backfill existing rows in batches (mechanics in Part 6); readers move next, one service at a time, each shift independently verifiable by comparing behavior before and after. Contract (deploy N+1): drop username, remove the dual write code, only once access logs on the old column show zero real traffic across all three services for an agreed observation window.

Self quiz.
Why is "add column, backfill, drop old column" dangerous as a single migration, even though each individual step sounds safe on its own?
In the Migrate phase, why must writers move to the new shape before readers do?
Is dual write the same thing as parallel change? If not, where does it fit?

Part 3, Compatible Changes: Additive Safe vs Breaking.

Handle: Only adds are free, a live system forgives new fields and punishes removed or renamed ones.

The mechanism.

Parallel change tells you when to add versus remove. This part gives you the precise rule for what counts as safe to add without breaking anything currently running, because "Expand must be additive safe" from Part 2 needs a real definition, not a vibe.

The classification is the same shape across every surface, database schema, API payloads, event schemas, because the underlying question is identical: does this change break an assumption that existing, unmodified code is relying on right now? Additive safe changes add capability without touching anything that currently works: a new nullable column, a new optional API field, a new event type, a new endpoint. Old code that doesn't know the new thing exists keeps working exactly as before, because it was never depending on the new thing's absence in any load bearing way. Breaking changes invalidate an existing consumer's assumptions: removing a column or field, renaming one, changing a type, tightening a constraint (making something NOT NULL that used to allow null, making a field required that used to be optional), changing the meaning of an existing value (an enum that used to mean one thing now means another).

The asymmetry is the whole lesson: adding is nearly always free, and removing, renaming, or tightening is nearly always dangerous, because removing/renaming/tightening requires you to prove a negative, that nothing, anywhere, in any version of any client, still depends on the old shape. Adding requires no such proof, because nothing that already exists can depend on something that didn't exist a moment ago.

This is where the tolerant reader principle enters, and it's the piece that makes additive safe changes actually free in practice rather than free in theory. A tolerant reader is code, client, consumer, deserializer, built to ignore fields or message types it doesn't recognize rather than fail on them. If your JSON parser throws on an unrecognized key, or your event consumer's deserializer requires every field in the schema to be present and typed exactly as expected, then a "safe" additive change on the producer side becomes a breaking change on the consumer side, purely because the consumer wasn't built defensively. Most JSON libraries are tolerant by default. Some strict, codegen'd clients (from an OpenAPI spec, some strongly typed mobile SDKs) are not, and will blow up on a field they've never seen. The rule "additive changes are safe" is only true for a mixed version fleet if every version of every consumer was built to tolerate the unexpected, which is exactly why you build tolerant readers deliberately, rather than hoping for them.

Backward compatibility and forward compatibility are the two directions this cuts. A change is backward compatible if new code can still correctly handle data/messages produced by old code. A change is forward compatible if old code can still correctly handle data/messages produced by new code. A mixed version fleet during any rollout needs both directions to hold simultaneously, because during the coexistence window both directions of traffic are actually happening, old code is still writing, and new code has to read it; new code is now writing, and old code (not yet redeployed) still has to read that too.

Worked example.

You're adding an estimated delivery date field to an order API response. Before. After, same endpoint, same version. No version bump needed, this is purely additive, and any client with a tolerant JSON parser (the default for nearly every library) ignores the new key entirely if it doesn't yet know what to do with it. Contrast with renaming total to total amount and changing it from a string to a number, that's actually two breaking changes stacked together (a rename and a type change), and neither one is safe to ship in place. It requires the full compatible changes response: a new version, both old and new implementations running simultaneously, until the old one can be retired.

Self quiz.
Give the general rule for what makes a schema/API/event change additive safe versus breaking, in one sentence.
Why can a technically "additive" change on the producer side still break a real consumer? What has to be true about the consumer for additive changes to actually be free?
What's the difference between backward compatibility and forward compatibility, and why does a rolling deploy need both simultaneously, not just one?

Part 4, Deploy Mechanics: Rolling, Blue Green, Canary, and Draining.

Handle: How bytes reach the fleet decides how long old and new must shake hands, and draining is what keeps in flight requests from being dropped mid handshake.

The mechanism.

Parts 1 3 established that old and new coexist and what kind of change is safe during that coexistence. This part is about the actual mechanics of getting new code onto a live fleet, the deploy strategy you pick directly controls how long the coexistence window lasts and how visible the transition is.

Rolling deploy: instances are replaced gradually, a few at a time, rather than all at once. At any moment mid rollout, some fraction of the fleet runs old code and some runs new code, both serving live traffic behind the same load balancer. This is the default coexistence creating mechanism this whole course has been assuming, it's cheap (no extra infrastructure) and it's the reason a mixed version fleet is the normal condition of a deploy, not an edge case.

Blue green deploy: you run two complete, independently scaled environments, "blue" (currently live) and "green" (the new version, fully deployed but not yet receiving traffic). Once green passes health checks, you flip the load balancer or router to send all traffic to green in one move, keeping blue standing by as an instant rollback target. The coexistence window here is short and controlled at the traffic layer (a near instant cutover) but the cost is double capacity, you're running two full fleets simultaneously for the duration of the cutover, and the underlying database/schema coexistence problem from Parts 1 3 is completely untouched by this technique, blue green solves the "which code is serving requests" problem, not the "does the data shape support both" problem.

Canary deploy: you route a small percentage of live traffic (1%, 5%, 10%) to the new version while the rest continues hitting the old version, then gradually increase the new version's share as confidence builds, watching error rates and business metrics at each step. This is the most gradual and most observable of the three, you find problems on a small slice of real traffic before they hit everyone, but it also means old and new coexist for the longest, deliberately, because that extended coexistence is the entire safety mechanism.

None of these three techniques change the underlying truth from Part 1, they only change the shape of the coexistence window: rolling makes it a fleet wide gradient over minutes, blue green makes it a brief simultaneous but isolated window before an instant flip, canary makes it a deliberately extended, traffic weighted gradient that can last hours or days.

Underneath any of these strategies sits connection draining (also called graceful shutdown): when an instance is about to be terminated, it stops accepting new connections/requests but keeps servicing requests already in flight until they finish (or a timeout is hit), and only then does it actually terminate. Without draining, terminating an old instance mid deploy kills in flight requests outright, a database transaction half committed, a multi step API call cut off partway through. Draining is what turns "the old instance is going away" from a dropped request event into a clean handoff. This depends on your load balancer's health checks, a readiness probe (is this instance ready to receive new traffic right now) distinct from a liveness probe (is this process still alive at all, regardless of readiness). An instance draining connections should immediately report "not ready" so the load balancer stops routing new requests to it, while still reporting "alive" until its in flight work is done.

Worked example.

You're rolling out a new version of an API service with active websocket connections and multi step checkout flows. A naive rolling deploy that kills old instances without draining will sever open websockets and interrupt checkouts mid transaction. The fix: on shutdown signal, the instance flips its readiness probe to "not ready" (load balancer stops sending new traffic), keeps serving existing connections and finishing in flight requests for a bounded grace period, and only terminates after that period or once all in flight work completes, whichever comes first. If you additionally wanted the cutover itself to be closer to instantaneous rather than gradual, say, because you're worried about a subtle bug only showing up under full production load, you'd reach for blue green instead, accepting double infrastructure cost for the duration of the flip, with the drained old ("blue") environment kept warm as an instant rollback target.

Self quiz.
What's the core tradeoff between blue green and canary deploys, what does each optimize for, and what does each cost you?
Why doesn't blue green solve the database/schema coexistence problem from Parts 1 3, even though it makes the code level cutover nearly instant?
What specifically goes wrong if an instance is terminated without connection draining, and what two mechanisms (probe types) does draining rely on to work correctly?

Part 5, Schema Expand: Additive Migrations and Safe DDL Ordering.

Handle: Expand the schema before the code that needs it, and only with changes that don't take a lock a live table can't afford.

The mechanism.

This is Part 2's Expand beat, specialized for the database. Two separate concerns live here, and conflating them is where most schema migration incidents come from: what change you're making (is it additive safe, per Part 3's rules, applied to DDL specifically) and how you execute it (does the DDL statement itself lock or rewrite a live table in a way production traffic can't absorb).

On the "what" side: adding a nullable column with no default is additive safe, existing rows simply have NULL in the new column, and old code that doesn't know the column exists is completely unaffected because it never selects or inserts into it. Adding an index is additive safe in principle, but how you add it matters enormously (see below). Adding a new table is trivially additive safe. Adding a column with a constraint and no default, however, is not additive safe on most databases, every existing row would violate the constraint immediately, so the migration either fails outright or (worse) locks the table while it back fills a default value into every row synchronously, which for a large table can mean a multi minute or multi hour table lock. The fix is always the same shape from Part 2: add the column nullable first, backfill it in the background (Part 6), then, as a separate, later migration, add the constraint once every row actually has a value.

On the "how" side: DDL statements are not uniformly cheap. Some databases can add a nullable column without rewriting the table or taking more than a brief metadata lock (fast on modern Postgres and MySQL for a plain nullable column add, for instance). Others, adding a column with a non null default on older engine versions, changing a column's type, adding certain constraints, can trigger a full table rewrite, holding a lock for the entire duration, which on a large, actively written table can mean minutes of blocked writes or even blocked reads. Index creation has the same trap: a plain typically takes a lock that blocks writes for its full duration, while most modern databases offer a non locking / concurrent index build variant (e.g., in Postgres) that takes longer to complete but doesn't block production writes while it runs. The rule isn't "avoid DDL on live tables", it's "know which specific operations on your specific database version lock what, and always reach for the non locking variant when one exists."

The ordering rule that ties this back to Part 2's discipline directly: the additive migration ships before the code that depends on it, as a strictly earlier deploy, not bundled into the same one. If your migration and your application deploy happen to land in the same release, you still sequence them: the schema change runs and completes first, confirmed successful, and only then does the code that reads/writes the new column roll out. Reverse that order, deploy code that references a column before the column exists, and every instance running the new code errors immediately on its first query, with zero grace period, the moment it starts serving traffic.

A closely related discipline: separate the schema change from the data change entirely, as two different deployable units with two different risk profiles. Adding a column is a schema change, fast, low risk, affects table structure only. Populating that column for millions of existing rows is a data change, potentially slow, potentially resource intensive, and exactly the subject of Part 6. Bundling them (add column, then immediately UPDATE every row in the same migration) reintroduces the single giant lock problem the non locking DDL techniques exist to avoid.

Worked example.

You need to add a full name column to a users table with 40 million rows, ahead of the rename from Part 2's worked example. The safe migration, no default, nullable, which on Postgres is a fast metadata only operation that doesn't rewrite the table or hold a long lock. You do not write, that variant, depending on database version, can force a full table rewrite under lock. Once the column exists and the migration has completed and been verified, then you deploy application code that starts dual writing to it (Part 7), and separately you kick off the batched backfill (Part 6) to populate historical rows. Only after every row has a real value, verified, not assumed, would a later, distinct migration add a constraint, and even that constraint add should use whatever non locking validation mechanism your database offers rather than a single blocking pass.

Self quiz.
Why is adding a column with no default not additive safe, even though "adding a column" sounds like the textbook safe case?
Give the general rule for sequencing a schema migration relative to the application code that depends on it. What happens if you get the order backwards?
Why should populating a new column's values for existing rows be a separate deployable step from adding the column itself?

Part 6, Batched Backfills: Moving Existing Data Without Feeling It.

Handle: Moving the existing rows is its own job, do it in small, resumable bites that a crash can't lose and production traffic can't feel.

The mechanism.

Part 5 got you a new, empty (or mostly null) column. This part is the job that fills it in for every row that existed before the new code started writing it, the data equivalent of the code migration, and a genuinely distinct phase with its own failure modes.

The single worst approach, and the one people reach for instinctively, is one giant statement covering every row. On any table with meaningful size, this is dangerous for several compounding reasons: it can hold a lock (or generate lock contention) for the statement's entire duration, which could be minutes or hours on tens of millions of rows; it competes with live production traffic for I/O and CPU the whole time it runs; if it fails or gets killed partway through (a deploy, a database failover, an operator mistake), you may be left with an unclear partial state and no easy way to know exactly which rows got updated; and it's an all or nothing unit of work with no way to pause, inspect progress, or throttle back if it's causing trouble.

The fix is to run the backfill as a job built around four properties, all of which work together: batched (process rows in fixed size chunks, a few hundred to a few thousand rows per iteration, rather than the whole table in one statement, so any single unit of work is small and bounded); throttled (deliberately pause between batches, a short sleep, or dynamically slowing down when you detect elevated database load, so the backfill never competes hard enough with live traffic to cause a visible slowdown); checkpointed (after each batch completes, record how far you've gotten, typically the last processed row's ID, so that if the job crashes or is restarted, it resumes from the checkpoint instead of starting over or, worse, silently skipping already processed rows); and idempotent (running the same batch twice, whether due to a retry, a crash and resume race, or an operator re running the job, produces the same correct end state rather than corrupting data or double applying a transformation, usually achieved by writing the backfill logic as "set to the correct computed value" rather than "increment" or "append").

Batch size and throttle interval are sizing decisions, not defaults you copy from a blog post, they need to be tuned against your actual production load: a batch size that's fine on a quiet analytics table might be too aggressive on a table taking thousands of writes per second from live user traffic. Watch actual database metrics (replication lag, query latency percentiles, lock wait times) while the backfill runs, and be ready to slow it down or pause it entirely if those metrics move.

The backfill also has to survive running concurrently with live traffic, which, once you get to Part 7's dual write phase, means the backfill and the application's ongoing writes are touching the same rows at potentially the same time. This is a specific race worth naming: the backfill reads a batch of rows, computes new values, and writes them back; meanwhile, a live request updates one of those same rows in between the backfill's read and its write. A naively written backfill can then overwrite the live update with a stale computed value. The usual guard is to make the backfill's write conditional (only update if the row hasn't been touched since the backfill's read, e.g., comparing an updated at timestamp or a version column) so a genuinely concurrent live write always wins over a stale backfill write.

Worked example.

Backfilling full name for 40 million users rows from existing first name and last name columns, while the application is live and taking writes. The job processes rows in batches of 1,000, ordered by primary key, using keyset pagination  rather than OFFSET, because offset based pagination gets slower and skips/duplicates rows as the underlying table changes during a long running job. After each batch, it records the last processed id to a checkpoint table or file. Between batches, it sleeps briefly (50 100ms, tuned against observed database load) to keep production query latency unaffected. Each row's update is written as, a pure, idempotent computation from stable inputs, so re running any batch twice is harmless. If the job crashes at row 22 million, restarting it reads the checkpoint and resumes from instead of starting over from zero or leaving a silent gap.

Self quiz.
Name the four properties a well built backfill job needs, and explain briefly what failure mode each one specifically prevents.
Why is a single giant UPDATE statement dangerous on a large, actively written table, even if the computed values themselves are correct?
What race condition can occur when a backfill runs concurrently with live application writes, and what's the usual guard against it?

Part 7, Dual Write and Dual Read: Proving the New Path in the Shadow of the Old.

Handle: Write to both, read from both and compare, prove the new path in the shadow of the old before you bet on it.

The mechanism.

By the end of Part 6, the new shape has yesterday's data, correctly backfilled. It has not yet proven it can hold today's data correctly, because nothing is writing to it yet under real production conditions, concurrent requests, edge case input, retried requests, half finished transactions. The backfill was a one time, controlled, batch process; live write traffic is none of those things. This part is where you stop trusting the migration in theory and start proving it in practice, with the old path still fully in charge, so a bug in the new path costs nothing.

Three techniques, usually run together as one continuous phase. Dual write: every write operation (create, update, delete) that touches the entity is modified to write to both the old shape and the new shape, in the same logical operation. The old shape remains authoritative the entire time. You have to explicitly decide the failure policy for the new shape write: strict (if the new shape write fails, the whole operation fails/rolls back, keeps the two shapes provably in sync, but couples your unproven new code's reliability to your proven, live write path) or log and continue (a failed new shape write is logged but never blocks the authoritative write, keeps the old path bulletproof, at the cost of needing reconciliation to catch the resulting drift). Most teams choose log and continue plus reconciliation, because coupling a proven write path's success to unproven new code is exactly the risk this whole phase exists to avoid.

Shadow read (dual read with comparison): on read paths, you keep serving the response from the old shape, nothing the user sees changes. But behind that response, you also read from the new shape, compare the two results field by field, and emit a metric or log line whenever they disagree. The user never sees the new shape result; it exists purely to be measured against the old one. This read has to be built so its own failure can never touch the real response, wrapped so an exception in the shadow comparison is swallowed entirely, and ideally run asynchronously or off the hot path so it can't add latency either.

Reconciliation: dual writes will drift regardless of how carefully you build them. A write to the old shape can succeed while its paired write to the new shape fails (network blip, contention, a bug); a backfill can miss rows created in a race with its own read. A periodic reconciliation job, same batched/throttled/checkpointed/idempotent shape as the Part 6 backfill, just scoped to "rows touched since last run" rather than the whole table, walks recent rows, compares old versus new, and repairs the new shape to match the old (never the reverse, while old is still authoritative).

The reason all three run together, rather than any one alone: dual write tells you "did the write path attempt to reach both shapes," shadow read tells you "does the readable result actually agree right now," but only running both concurrently against real, uncurated production traffic tells you the thing you actually need before betting on the new path, does it agree, continuously, under real conditions, with no human hand picking which requests get tested. The exit criterion for this phase is a measured bar, not a calendar date: mismatch rate at or below an explicitly agreed threshold, sustained over a real observation window under full production traffic, with reconciliation continuously closing the small residual gap. "We dual wrote for two weeks" tells you time passed; it tells you nothing about whether the new shape is actually correct.

Worked example.

Continuing the users.full name becomes first name/last name migration. Dual write wraps the existing update path: inside one transaction, write full name (authoritative) then attempt to write first name/last name; if that second write throws, log and continue, increment a dualwrite.new shape failure metric, don't roll back the authoritative write. Shadow read wraps the existing read path: fetch full name as before and return it unchanged to the caller, but also, in a swallowed try/except that can never raise to the caller, fetch first name/last name, reconstruct a full name from them, and compare it to the authoritative value, on mismatch, increment shadowread.mismatch and log the specific IDs and values involved (never just "a mismatch occurred somewhere"). Reconciliation runs on a schedule against rows touched since its last run, recomputing the expected first name/last name from full name and repairing any row where the stored values don't match, incrementing reconcile.repaired for each fix. You watch shadowread.mismatch and reconcile.repaired daily; the exit bar might be "zero content mismatches (timing window mismatches on fast changing rows are common and often acceptable; content mismatches are not) over two full weeks of production traffic", and only once that bar is actually met do you move to Part 8's cutover.

Self quiz.
Why is shadow read still valuable even after dual write has been running cleanly for a while, what does dual write's success/failure logging not tell you that shadow read catches?
If you choose log and continue for a failed new shape write, what mechanism is now doing the work of eventually making the new shape correct?
What's the actual exit criterion for this phase, and why isn't "we dual wrote for two weeks" sufficient on its own?

Part 8, Flagged Cutover and the Rollback Plan.

Handle: The cutover is a switch you can flip back in seconds, until the contract step removes the old shape and there's no going back.

The mechanism.

Part 7 proved, with measurement, that the new shape agrees with the old one under real traffic. This part is the actual moment of trust: switching the source of truth from old to new. The entire point of doing this behind a feature flag rather than a code deploy is speed and safety of reversal, a flag flip is a configuration change, propagating in seconds to milliseconds depending on your flag system, with no build, no deploy pipeline, no rolling restart delay. Compare that to reverting via a code deploy, which even in a fast CI/CD setup takes minutes and carries its own risk of introducing a new bug in the revert itself. A flag makes "go back to how it was a moment ago" nearly instantaneous and nearly risk free, which is exactly the property you want available at the single riskiest moment in the whole migration.

The mechanics: the flag gates which shape is treated as authoritative for reads (and, once reads are trusted, eventually for writes as well, though often reads flip first since read failures are usually easier to detect and cheaper to recover from than write failures). Flipping it on doesn't remove the old shape or the old code path, both still exist, both are still being maintained by the dual write/dual read machinery from Part 7, it just changes which one answers real requests. This is why the cutover step is reversible in a way the eventual Contract step (Part 2) is not: as long as the old shape still exists and is still being kept in sync, flipping the flag back is a complete, clean revert. The instant you delete the old shape, that safety net is gone permanently.

Because this step is where real risk gets taken, it needs pre agreed abort criteria, decided before you flip the flag, not improvised in the moment when something looks off. Vague criteria ("watch it and see") invite exactly the failure mode this discipline is meant to prevent, someone staring at a dashboard arguing in real time about whether an elevated number is "probably fine." Good abort criteria are specific and numeric: error rate above X% for Y minutes, a specific alert firing, a customer facing symptom reported through a specific channel, a mismatch/diff rate (carried over from Part 7's shadow read metrics, which don't have to stop just because you've cut over) crossing a threshold. Decide these numbers and who has the authority to pull the flag back, in writing, ahead of time.

The concept of a point of no return matters here specifically because not every step in a migration is equally reversible. Flipping the cutover flag: fully reversible, instantly. Running the backfill: reversible in the sense that it only adds data, doesn't remove anything, but re running it after further live writes have happened needs reconciliation logic to still be correct, so it's "reversible with care," not "reversible for free." The Contract step from Part 2, actually dropping the old column, deleting the old code path, removing the old API field, is irreversible in the practical sense: once it's shipped, going back means writing a new migration to re add and re populate the old shape, which is a fresh piece of engineering work, not a flag flip. This is exactly why Contract is sequenced last, gated on real verification evidence rather than elapsed time, and treated as a distinct, deliberate deploy rather than something you fold into the cutover.

The practical sequencing rule that falls out of this: stay reversible for as long as possible. Don't contract early "to clean up" while you're still building confidence in the cutover, the entire value of the flag based design is that it buys you a long window where you can watch real production behavior on the new path and still bail out cleanly if something's wrong. Spend that window; don't rush past it.

Worked example.

The users.full name migration reaches its cutover moment. Pre agreed abort criteria, written down before the flag flips: shadow read mismatch rate (still running, even post cutover, as an ongoing sanity check) exceeding 0.1% sustained for 15 minutes; a spike in 5xx errors on any endpoint touching user names above baseline plus 3 standard deviations for 10 minutes; any customer reported name corruption ticket. Authority to pull the flag back is explicitly assigned to the on call engineer, with no approval chain required, a rollback should never be gated behind a meeting. The flag flips: reads now come from first name/last name, reconstructed for any code path still expecting full name. The team watches the dashboard for the agreed observation window. If any abort criterion trips, the flag flips back, a change that takes effect in seconds, with the old shape still fully intact and still being dual written to, so nothing about the flip back requires new code or a new deploy. Only once the observation window closes clean does the team move toward Part 2/10's Contract step, and even then, Contract ships as its own separate, later deploy, not bundled into the cutover.

Self quiz.
Why does gating the cutover behind a feature flag make it meaningfully safer than gating it behind a code deploy?
What makes the Contract step qualitatively different from every step before it, in terms of reversibility?
Why do abort criteria need to be specific and numeric, decided before the flag flips, rather than judged in the moment?

Part 9, Evolving APIs and Events for Clients You Don't Control.

Handle: Parallel change reaches past your database, the same add then remove discipline governs every API and event contract, especially for the clients you'll never get to redeploy.

The mechanism.

Every part so far has assumed you control both ends of the coexistence window, you deploy the old service, you deploy the new service, all on your own fleet, on your own schedule, and the overlap lasts minutes to hours. APIs and events break that assumption. The "old version" of your API contract might be a mobile app a user installed eighteen months ago that's never been updated, about to come back online and call an endpoint expecting a field shape that's since changed. The "old version" of your event schema might be a partner company's nightly batch job with a change review process measured in quarters. You can't force these forward. You often can't even see most of them running.

This changes three things relative to an internal, fully controlled coexistence window. First, versioning becomes a first class, explicit contract, not an implementation detail, internally you can often get away with "the new field is additive, everyone reads it eventually," but externally you need a real mechanism (a version in the URL path, a version header, a schema version field inside a stable envelope) because you need to know precisely which shape any given caller expects, and the caller needs a way to declare it. Second, the blast radius of a breaking change is unbounded and effectively unrecoverable, an internal service that breaks during a bad deploy gets fixed by rolling that deploy back; a mobile app that shipped a breaking assumption about your API gets fixed only when every affected user updates, which for a meaningful fraction of users, never fully happens. Some percentage of traffic will always be running a version from a year ago; plan for that population as permanent, not transient. Third, deploy ordering has a dependency direction you don't fully control, for your own services you choose the order new code and new schema roll out; for a public API, the people making requests (clients) and the people serving them (your servers) update independently, and only one direction is yours. The rule that follows: your server must always be able to serve the oldest client version you still support, and new capabilities are opt in, signaled by version, never assumed present.

This is Part 2's expand contract shape applied to a boundary you don't fully control, with the Contract step now conditional rather than scheduled. Classify every change as additive safe or breaking (Part 3's rules, unchanged). If additive safe, new optional field, new endpoint, new event type, ship it without a version bump; old clients with tolerant parsers ignore it, new clients use it when ready, no coordination needed, and this should be the large majority of your changes. If breaking, pick a versioning mechanism up front and use it consistently across the whole surface: URL path versioning (, most explicit, easiest to route and monitor, but means maintaining parallel endpoint logic), header/media type versioning (cleaner URLs, easier for clients to get wrong, harder to spot in logs), or field level versioning inside a stable envelope (, common for events, lets one consumer handle multiple schema generations in one code path). Ship the new version alongside the old, never in place, with both fully and correctly implemented, a thin translation shim from new logic back to old shape is often the right early move for a single source of truth internally, but watch it, because a shim quietly rots into the buggiest code in a service once everyone assumes it's "just a passthrough."

You cannot know if it's safe to retire an old version without production visibility into who's still using it, version tagged metrics from day one, sliceable by client ID or app version, are not optional. Retirement then takes one of two shapes depending on who the consumer is: for a B2B partner, a contractual sunset date they've agreed to, with a deprecation warning surfaced in the run up. For a consumer mobile app, "wait for everyone to update" is not a real plan, the honest options are a hard, in app minimum version gate that shows a "please update" wall, or accepting a permanent compatibility shim because a meaningful tail of old version traffic never disappears. Events carry a sharper danger than synchronous APIs here: a broken API call gets an immediate, visible error the caller can act on, while an event consumer with a strict deserializer often fails silently, the message lands in a dead letter queue nobody's watching, or the consumer process stalls without advancing its offset, and the break can go unnoticed for a long time.

Worked example.

Adding estimated delivery date to an order API response is purely additive, ship it on the existing endpoint, no version bump, tolerant clients absorb it automatically. Separately, renaming total (a string, ) to total amount (a number, ) is two breaking changes stacked together, and it needs the full treatment: keeps returning forever (or until formally retired), returns, and the server computes the underlying value once and shapes it twice rather than duplicating business logic across two handlers. Every request gets tagged with its API version in metrics, feeding a dashboard sliced by client ID, that dashboard, not a calendar date, is what eventually tells the team whether can be deleted. For the event stream equivalent, an order.shipped event carries a schema version field, and both (with total) and (with total amount) get published simultaneously for as long as any known consumer hasn't confirmed migration, a consumer switches its parsing logic on that field and never assumes v1 stops arriving on any particular date.

Self quiz.
Why can't you treat a public mobile app as "just another node in a rolling deploy" the way you would an internal service?
You need to rename a field in an event schema. What's the parallel change shape for that change, and which single step from the internal Rung 2 workflow may simply never happen here?
Why is a strict, failing deserializer on an event consumer more dangerous in practice than a strict parser on a synchronous API client?

Part 10, The Architect: Orchestrating a Full Multi Surface Parallel Change.

Handle: Master the whole choreography, rename a column with zero downtime across every surface, and know when the honest answer is a five minute maintenance window instead.

The mechanism.

Every part before this one handed you one tool, usable in isolation: expand migrate contract as the universal shape (Part 2), additive vs breaking as the classifier (Part 3), rolling/blue green/canary as delivery mechanics (Part 4), additive DDL ordering (Part 5), batched backfills as the data technique (Part 6), dual write/dual read as the proof technique (Part 7), flagged cutover as the reversibility technique (Part 8), tolerant API/event evolution for clients you don't control (Part 9). Each one, alone, is close to mechanical once you've internalized it.

A real change is never just one of these, it's all of them, layered on top of each other, with dependencies running in every direction. Rename a database column, and you've also got to decide whether that rename propagates to your API responses (or stays hidden if the API name was already decoupled from the storage name, a lucky break, if you have it), to the events you emit, to internal service to service contracts, and to the awareness of every other team whose code reads that field. The database doesn't care what order you touch things in. The people, processes, and external systems reading from your API and consuming your events absolutely do.

Being the architect of a multi surface change means inventorying every surface that touches the thing you're changing, not just "the database and the API" but: schema (the column itself, plus indexes, foreign keys, materialized views, stored procedures downstream of it); API (whatever field name your REST/GraphQL/RPC layer exposes, which may already differ from the column name, good, that decouples you, or may be a straight pass through, bad, the rename leaks outward); events (anything published with the old field name baked into the payload, plus every consumer's deserialization code, plus any historical event replay that reads messages written under the old schema); internal services (other teams' code querying your database directly, or calling your internal RPCs); and external/un upgradeable clients (mobile apps in app store review queues, third party integrations, customer webhooks, a browser tab loaded six hours ago). Each of these has its own coexistence window (Part 1) and its own compatible change rules (Part 3). The architect's job is to find the union of all those constraints and produce one sequence that never violates any of them simultaneously.

These surfaces form a dependency graph with a specific, teachable shape: schema expand always sits at the root, because every other surface's new shape (dual write, API field, event field) needs somewhere to write to or read from before it can exist. Contract always sits at the leaves, because nothing can be safely removed until every dependent surface has stopped needing the old shape, which, by definition, is the last thing to become true. In between, some steps can run in parallel with each other (adding the API field and adding the event field don't block one another) while others are strictly sequential (you cannot dual write to a column that doesn't exist yet). Critically, the Contract phase for the whole change doesn't happen when your own deploy finishes, it happens when the last dependent surface has moved off the old shape. If a mobile client only upgrades when a user happens to open the app, and some fraction of your install base hasn't opened it in months, your contract step for that surface is blocked for as long as that tail persists, or you accept a documented, agreed upon breakage past a published sunset date, or you keep a compatibility shim indefinitely. That's not a flaw in the plan; that's the plan correctly reporting a real constraint.

The other half of being the architect is the honesty check this whole course has been building toward: parallel change costs real things, engineering time to build the expand/contract scaffolding, calendar time to wait out backfills and client tails, and the operational risk of running two code paths simultaneously for weeks. If the system is a batch reporting pipeline with five known, entirely internal consumers, all on your own deploy schedule, an announced 20 minute maintenance window on a quiet Sunday is genuinely cheaper and lower risk than a three week parallel change campaign. The bias this entire course has toward zero downtime technique is not a rule that downtime is always wrong, it's a rule that says: know what the alternative actually costs, on both sides, and choose deliberately instead of defaulting into either extreme out of habit.

The meta workflow, composing everything from Parts 2 through 9 rather than replacing any of it: inventory every surface; classify each as internal (you control the deploy schedule) or external (you don't); draw the dependency graph and find the true critical path (usually the slowest external consumer); explicitly decide whether this actually qualifies for a maintenance window instead of the full campaign, and write the answer down; sequence the deploys so each one is safe alongside the deploy immediately before and after it (Part 3's compatibility rules, applied transitively across a whole chain); execute expand across schema, then internal dual write, then additive API/event fields, each its own verified deploy; backfill and run the dual read/shadow diff window to prove correctness before trusting anything; cut over reads behind a flag with abort criteria decided in advance; wait out the external client tail, tracked by real version usage telemetry, not hope; and contract each surface independently, as its own deploy, gated on its own verification evidence, not all bundled together "to save time."

Worked example, the capstone: renaming users.name to users.full name with zero downtime.

The column is read directly by your own API service (internal, you control it) and also appears verbatim in a user.updated event that at least one external partner integration consumes (external, you don't control their deploy). This is deliberately the hardest realistic version of the rename that's been running through this whole course, because it forces every part to actually cooperate.

Phase 1, Expand., nullable, no default, a fast metadata only operation (Part 5). Deploy dual write: every insert/update now writes both name and full name (Part 7), with log and continue as the failure policy so the proven name write path stays bulletproof. Backfill full name from name in batched, throttled, checkpointed passes (Part 6). Deploy: the API response includes both name and full name (Part 3's additive safe rule, this needs no version bump, since it's a pure addition). Deploy: the user.updated event payload includes both name and full name (Part 9, additive on the wire, no schema version bump needed yet because nothing's being removed).

Phase 2, Verify. Run dual read with comparison in the shadow: read full name, reconstruct and diff against name, log every mismatch, without ever letting the comparison affect a real response (Part 7). Watch the diff rate against a pre agreed bar before trusting the new path with anything real.

Phase 3, Migrate. Flip a feature flag: the app now reads full name as the source of truth, with pre agreed, numeric abort criteria still live and someone specific holding authority to flip it back (Part 8). Meanwhile, send the external partner a formal deprecation notice with a published sunset date for the name field in the event payload, this begins the client you don't control tail (Part 9), and it's explicitly not on your schedule.

Phase 4, Contract, gated independently per surface. The database and your own internal API can contract as soon as they're independently verified, they only depend on surfaces you control, so don't hold a healthy, low risk cleanup hostage to the slowest external party.; drop name from the internal API response; both ship as their own separate, boring deploys. The event field's name attribute stays in the payload until the external partner explicitly confirms migration or the published sunset date passes, only then does dropping name from the event become safe, and even then it's its own deploy, independently revertible from the schema and API contract steps that already happened.

The sequencing decisions embedded in that phase list are the entire point of this part: schema and internal API contract independently and earlier than the event field, because they only depend on surfaces you control, don't let a slow external consumer block a cleanup that doesn't actually depend on them. The event field is the long pole, because an external partner sets the pace, not you, which is exactly Part 9's "clients you don't control" problem showing up as the binding constraint on the entire campaign's real world timeline. And if the partner integration turns out to be unresponsive, or the sunset date keeps slipping, that's the signal to escalate to a formal, permanent API versioning posture (return both fields indefinitely behind version negotiation, or hold a hard sunset date and accept that breakage after it is a documented, agreed upon outcome, not a rollback failure), not a signal to quietly wait forever.

Self quiz.
Why does the contract phase for the event field in this capstone have to wait for the external partner, while the contract phase for the database column and internal API doesn't?
Why does schema expand always sit at the root of the multi surface dependency graph, and contract always at the leaves, regardless of how many surfaces are involved?
Under what conditions is an announced maintenance window the more honest engineering choice than running the full parallel change campaign, and why is that not the same as "downtime is always acceptable"?

Closing the loop.

Ten parts, one shape repeated at every scale. A live system can't change atomically (Part 1), so every change gets staged as expand migrate contract (Part 2), where "expand" only counts if it's genuinely additive safe by a precise rule (Part 3), delivered onto a live fleet through a deploy mechanic whose coexistence window you chose on purpose (Part 4). Applied to a database specifically, expand means safe, non locking DDL that ships strictly before the code depending on it (Part 5), and the data behind that schema moves in small, resumable, throttled batches, never one giant transaction (Part 6). Before you trust the new shape with anything real, you prove it in the shadow of the old one, writing to both, reading from both, diffing continuously (Part 7), and only then do you flip the switch, behind a flag, with abort criteria decided in advance and a clear eyed understanding of exactly which step is your last chance to reverse cleanly (Part 8). The same discipline extends past your own infrastructure to APIs and events, where some of your consumers you'll never get to force forward, and "contract" becomes a conditional outcome rather than a scheduled one (Part 9). And the whole thing, run for real, is never one surface at a time, it's a dependency graph across schema, API, events, and clients you don't control, sequenced so nothing observes a state it can't handle, with the discipline to know when a short, honest maintenance window beats three weeks of scaffolding for a five consumer internal pipeline (Part 10).

If you remember nothing else: stop asking "how do I change X," start asking "what does the old version assume, what does the new version assume, and does that assumption still hold while both are running." Every technique in this course is a specific, teachable answer to that one question, applied to a different surface.


Part 5. The Coexistence Problem.

The Coexistence Problem: Why You Can't Change Two Things at Once.
A live system can never change atomically, old and new code always overlap during a deploy, and downtime is just the naive escape from that overlap.

Tier: 1/10 The Coexistence Problem Lesson handle:

Intuition.

Picture a highway crew repainting lane lines. You cannot simply erase the old lines and paint new ones in the same instant, for some stretch of time, both sets of markings exist on the same road while cars from both "before" and "after" drive over it. The crew's actual job isn't "change the lines," it's "manage the period where both sets of lines are visible and make sure no car gets confused." Downtime is the equivalent of closing the highway to repaint it in private, then reopening it, simple, safe, and something drivers can only tolerate so often.

Software deploys have the exact same shape. You never flip a system from "old version" to "new version" at a single point in time. You flip some of it, one process, one pod, one connection, while the rest is still running the old version. For the duration of that flip, both versions are live simultaneously, talking to the same database, serving the same users, sometimes even talking to each other. That overlap window is not an edge case to be minimized away. It is the actual terrain zero downtime engineering operates in. Every technique in this guide, expand/contract, dual write, feature flags, rolling deploys, is a strategy for surviving that overlap safely. None of them make the overlap disappear, because it can't.

What's actually happening.

Start with the physical reality of a deploy. Say you run four instances of an API server behind a load balancer, and you're rolling out version 2 to replace version 1. Best case, a deploy tool takes instances down one at a time, replaces them, and brings them back up. At the midpoint of that rollout, two instances run v1 and two run v2. A request landing on any of the four gets routed to whichever version happens to be up on that instance. There is no global switch. There is a ragged edge, a period, usually seconds to minutes, sometimes longer, where the fleet is a mix.

Now widen the lens. It's not just your application instances that are mixed version. Consider everything touching a single logical "change":
The database is one shared resource that both v1 and v2 instances read and write during the rollout. If v2 expects a new column that v1's writes don't populate, v1's rows are incomplete data as far as v2 is concerned.
In flight requests started against v1 may still be executing (a long running transaction, a multi step checkout flow, a websocket connection) when v2 goes live elsewhere. The client's session can straddle the deploy boundary even if no individual request does.
Caches and queues hold data or messages produced by one version that get consumed by the other. A message enqueued by v1 in the old shape gets dequeued by a v2 worker expecting the new shape.
Clients you don't control, mobile apps, third party integrations, other teams' services calling your API, are running whatever version they installed, which could be days or months old. They don't deploy on your schedule at all. From their point of view, every moment is a coexistence window, indefinitely.

This is the core fact this whole guide is built on: atomic cutover across a distributed system is not a hard engineering problem to solve, it's a physical impossibility to route around. You cannot make every server, every open connection, every queued message, and every remote client change state at the same instant, because "the same instant" doesn't meaningfully exist across independent machines communicating over a network with nonzero latency. Even a single machine can't do it cleanly, a process serving a request when you SIGTERM it either finishes that request against old assumptions or gets killed mid flight.

Downtime is the naive way people historically dealt with this: stop everyone, change the code and data, start everyone back up on the new version simultaneously. It "solves" the coexistence problem by making the overlap window include zero live traffic. That's a legitimate technique, it's simple, and for genuinely rare, genuinely low stakes changes it's sometimes the right call (rung 10 in this guide covers when a maintenance window is the honest answer). But it purchases atomicity by paying with availability, and most systems today, anything with users in multiple timezones, anything with an SLA, anything where "we're down for ten minutes" is a headline, can't spend that currency.

The alternative isn't "avoid the overlap." It's "make the overlap survivable." That reframe is the single most important mental model in this entire guide:
Common misconception: "Zero downtime deployment" means finding a clever trick that lets you swap the code instantaneously. It doesn't, there is no such trick. Zero downtime deployment means designing every change so that the old and new versions can correctly coexist for a while, so that the (unavoidable) overlap period never produces a wrong result, a dropped request, or a corrupted record.

Once you accept that overlap is mandatory, the engineering question changes shape entirely. It's no longer "how do I change the database schema", it's "what does the database look like to a v1 process and a v2 process at the same moment, and are both of their assumptions still true?" It's no longer "how do I deploy the new API", it's "what happens when a v1 client calls the v2 API, and a v2 client calls the v1 API, during the rollout?" Every later rung in this ladder, additive migrations, batched backfills, dual write/dual read, flagged cutovers, tolerant API readers, is a specific answer to variations of that one question.

Both versions hit the same database during the rollout, the data shape has to be valid for whichever version reads it next, not just the one that wrote it.

Three things make the coexistence window longer and riskier than people expect, and each maps to a specific later rung:
Deploys aren't instantaneous even for your own fleet. Rolling deploys, health checks, and connection draining all deliberately stretch the transition out over time, because doing it slowly and checkably is safer than doing it all at once (rung 4).
Data outlives code. A row written under the old schema doesn't spontaneously update itself when you ship new code. Migrating existing data is a separate, often much longer running process layered on top of the code deploy (rungs 5 7).
Some clients never "finish" upgrading on your timeline. A mobile app on an old version, a partner's integration, a browser tab left open overnight, these extend the coexistence window from minutes to indefinitely (rung 9). You cannot assume the old version ever goes away.

The workflow (copy this).

This rung is diagnostic, not implementational, there's no migration to write yet. The "workflow" here is the habit of seeing the coexistence window before you touch anything, so you know what you're actually planning for in the rungs that follow.
Name every surface that will run mixed versions during this change. Not just "the app servers", enumerate: app instances, background workers, the database, caches, message queues, and any external client (mobile, partner API, other internal service).
For each surface, estimate how long it stays mixed. App instances: minutes, bounded by your deploy tool. Database rows: until the backfill finishes, could be hours. Mobile clients: weeks to indefinite, bounded by app store adoption curves you don't control.
For each surface, ask: "what does the old version assume that the new version violates, and vice versa?" This is the question every later rung answers with a technique. Write the assumption down in plain language before reaching for a solution, e.g., "v1 assumes column email is never null; v2's write path leaves it null until backfilled."
Rank surfaces by how long they stay mixed. The longest lived overlap (usually: uncontrolled external clients, or unbackfilled data) is your actual constraint. Design for that one, not for the optimistic case where everyone upgrades instantly.
Decide, explicitly, whether zero downtime is actually required for this change. If the longest lived overlap surface makes safe coexistence disproportionately expensive relative to the change's value, a maintenance window may be the honest, cheaper answer. Don't default to it, but don't rule it out reflexively either, that's rung 10's call to make with full information.

Produce the artifact.

Before starting the next rung, produce a short Coexistence Map for a real (or realistic) change you're planning, the column rename example this whole guide builds toward is a fine choice even at this early stage.

Write a table with one row per surface:

You don't need solutions in this table yet, just honest identification of every place old and new will overlap, and how long. This table is what the next nine rungs individually resolve, one surface and one technique at a time. Keep it; you'll extend it as you learn expand/contract, compatible changes, and deploy mechanics.

Pitfalls.
Assuming "the deploy" is the only coexistence window. Engineers often design carefully around the few minutes of a rolling deploy and then completely forget that the data written by the old version sticks around until someone migrates it, sometimes for days.
Forgetting clients you don't control. It's easy to reason about your own fleet ("all my servers will be on v2 within 5 minutes") and forget that a mobile app version can live in the wild for months. If your change breaks old clients, "deploy is done" doesn't mean "coexistence is over."
Treating downtime as the "safe default" out of habit rather than a deliberate choice. Reaching for a maintenance window because it's familiar, not because you evaluated the actual cost of the alternative, skips the reasoning this whole guide is trying to build.
Reasoning about "old vs. new" as two clean states instead of a spectrum. During a real rollout, you don't have "old" and "new", you can have multiple app versions live simultaneously if a deploy is interrupted or a canary is left running, plus data written across several different schema versions if backfills lag behind releases. Design for N coexisting versions being plausible, not just 2.
Only thinking about your writes, not your reads. People fixate on "will the new code write the right thing" and forget "will the old code, still running elsewhere, correctly read what the new code just wrote", and vice versa. Both directions have to hold.

Terms used.
Coexistence window, the span of time during which old and new versions of code, schema, or data are simultaneously live and must both function correctly.
Rolling deploy, a deploy strategy that replaces fleet instances gradually rather than all at once, which is why mixed version windows exist even for changes you fully control (detailed in rung 4).
Mixed version fleet, the state of a system where some instances run the old code and some run the new code at the same time.
Atomic cutover, an instantaneous, all at once switch from old to new; the thing this rung argues is not achievable across a distributed system.
Maintenance window / downtime deploy, deliberately taking a system offline to make a change without needing to handle coexistence at all.

Going deeper.
Look at your own team's deploy tooling (Kubernetes rolling update, ECS deployment, whatever you use) and find the actual knobs that control how long a rollout takes and how many old/new instances coexist at once (e.g., maxSurge/maxUnavailable in Kubernetes). Seeing the literal configuration that creates the coexistence window makes the abstract idea concrete.
Next rung (Parallel Change) turns this diagnostic mindset into the concrete expand migrate contract technique, the default shape almost every other rung specializes.
If you want the client side extreme of this problem before you get there, skim ahead conceptually to rung 9 (API & Event Evolution): mobile clients are the sharpest illustration of "the old version never fully goes away."

Check yourself.
Why is atomic cutover across a distributed system not achievable, even in principle?
Name three different "surfaces" (besides app servers) that can independently stay in a mixed old/new state, and give a realistic estimate of how long each one's coexistence window lasts.
What's wrong with reasoning about a rollout as "old version" and "new version" as if they were the only two possible states in the system at any moment?
Why isn't a maintenance window a mistake, when might it actually be the correct, honest engineering decision?
In your own words, restate the reframe this rung argues for: instead of asking "how do I change X," what question should you ask instead?

Answers
"The same instant" doesn't exist across independent machines connected by a network with nonzero latency, there's no shared clock tick at which every server, connection, and queued message can be told to switch simultaneously. Any attempt to synchronize a swap still has a window where some parts have flipped and others haven't.
Examples: the database (mixed until backfill completes, can be hours), message queues (mixed until all in flight messages produced under the old shape are drained), external/mobile clients (mixed for weeks or indefinitely, since you don't control their upgrade schedule), caches (mixed until entries expire or are invalidated).
A real rollout can have more than two versions coexisting, an interrupted deploy, a lingering canary, or data written across several historical schema versions all mean you may be dealing with N way coexistence, not a clean two state transition. Designing only for "old vs. new" misses states that actually occur in production.
Downtime is legitimate when the change is rare, low stakes, and the cost of building safe coexistence (extra migration phases, dual write plumbing, compatibility code) clearly outweighs the cost of a short, well communicated outage. It becomes a mistake only when it's chosen reflexively, without weighing it against the alternative.
Instead of "how do I change X," ask "what does the old version assume, what does the new version assume, and are both assumptions still true during the period both are running?" Every zero downtime technique in this guide is a way of making that overlap period safe rather than trying to eliminate it.

TL;DR.
A live, distributed system can never flip from old to new atomically, the "same instant" doesn't exist across independent machines on a network.
The coexistence window (old and new code/schema/clients running simultaneously) isn't an edge case, it's the normal condition every deploy passes through.
Different surfaces stay mixed for wildly different durations: app instances (minutes), database rows (until backfilled), external/mobile clients (weeks to indefinite).
Downtime "solves" the problem by removing live traffic from the overlap window, a valid but expensive technique, not a way of avoiding the underlying physics.
The core reframe: stop asking "how do I change X," start asking "what do the old and new versions each assume, and does that assumption still hold while both are running?"
Every later rung in this guide (expand/contract, compatible changes, deploy mechanics, backfills, dual write, flagged cutover, API evolution) is a specific technique for making one kind of overlap survivable, none of them eliminate the overlap itself.
Before designing a change, map every surface that goes mixed version, how long it stays mixed, and what old vs. new each assumes, that map is your actual design constraint.


Part 6. Parallel Change Expand Contract.

Parallel Change: The Expand Migrate Contract Shape.
The universal three beat discipline for changing a live system: add the new shape, move everyone onto it, then remove the old, each beat its own deployable step.

Tier: 2/10 Parallel Change Lesson handle:

Intuition.

You're renovating a bridge that never closes. You can't tear out the old deck and pour a new one in the same afternoon, cars are on it right now. So you build a second deck alongside the first, let traffic drift onto it lane by lane, and only once every car is on the new deck do you take a wrecking ball to the old one. Three separate projects, three separate dates, each one safe to stop after.

That's parallel change. The lesson before this one established that a live system can never change atomically, old and new code always coexist for some window. This lesson is the answer to "okay, so what do I actually do about it?" The answer is always the same shape, no matter what you're changing: schema, API, config, event contract, feature logic. You expand (add the new thing without touching the old), you migrate (move traffic, data, and callers onto the new thing while the old one still works), and you contract (delete the old thing, now that nothing depends on it). Three beats. Three deploys. Each one independently safe, independently reversible, independently boring.

The word "parallel" doesn't mean simultaneous, it means the old and new paths run side by side, in parallel, for a while. That overlap is not a bug you're rushing to close. It's the entire mechanism.

What's actually happening.

Every risky production change decomposes into two kinds of work that people instinctively bundle together and that parallel change insists on separating:
Adding capability, new column, new field, new endpoint, new topic. This is additive. Nothing that currently works can break, because nothing currently depends on the new thing yet.
Removing capability, dropping the old column, deleting the old endpoint, retiring the old topic. This is destructive. Something might still depend on it.

The trap is doing both in one deploy: "rename the column" sounds like one action, but it's secretly "add new, migrate everyone, remove old" compressed into a single migration file. Compress it and you've made an atomic looking change to a system that cannot change atomically, the rolling deploy in Lesson 4 will always have a moment where some instances have run the migration and some haven't, and if the migration itself deletes the old column, the instances still running old code (which read that column) start throwing errors mid deploy. Nobody chose that outcome; it fell out of treating a three step process as one step.

Parallel change just names the three steps and forces them into separate deployable units:

Each phase is its own deploy, expand ships and bakes before migrate begins, migrate finishes before contract is even written.

The critical property each phase must have: at every point in time, the system works, whether you're mid expand, mid migrate, or mid contract. That's not a nice to have, it's the definition of the technique. If pausing between Expand and Migrate for a week would break something, you haven't actually expanded, you've just relabeled a breaking change and hidden the danger in the gap between two deploys instead of removing it.

Here's the state the thing being changed passes through, independent of which surface (schema, API, event) it lives on:

The "Both" state is where you'll spend most of your calendar time, and it's supposed to be boring, not rushed.
Common misconception: "Parallel change means writing to two places at once, i.e. dual write." Dual write is one specific technique used during the Migrate phase for data, it's Lesson 7's whole topic. Parallel change is the outer three beat shape that contains dual write as one possible tool. You can do a parallel change API deprecation with zero dual writing (old and new endpoints just both work off the same underlying data). Don't conflate the umbrella term with one tactic under it.

Why three beats and not two.

You might ask: why not just "add new, then remove old", two beats? Because "remove old" is unsafe until you've verified nothing uses it anymore, and that verification takes calendar time, not code time. The migrate beat is where that verification happens: you watch metrics, you check for stragglers (an old mobile client version, a batch job that still reads the old column, a partner integration hitting the deprecated field), and you don't contract until you're confident. Two beats collapses "add" and "verify then remove" together and reintroduces the same danger parallel change exists to avoid, pulling the rug out while someone's still standing on it.

Why each beat is its own deploy, not one deploy with three steps.

If you write one migration script that does add column, backfill, drop old column in sequence and run it as a single deploy, you've reintroduced atomicity into a place where the surrounding system still can't be atomic. The rolling deploy of your application code (Lesson 4) takes minutes; the confidence building period before it's safe to drop the old column might take days or weeks (mobile app store review, long tail batch jobs, an analyst's saved SQL query). Separate deploys let the calendar time live between deploys instead of inside one script that's holding a lock or racing your own rollout.

The workflow (copy this).

This is the generic recipe. Later lessons specialize it for schema (5 6), dual write (7), flags (8), and APIs/events (9). Here it is in its pure form, applicable to any surface.
Name the end state. Write down, in one sentence, what "done" looks like, e.g., "the full name column replaces first name/last name, and nothing reads or writes the old columns." If you can't state the end state precisely, you don't have a parallel change yet, you have a vague intention.
Expand: add the new shape, additively, and ship it alone.
New column/field/endpoint/topic exists.
Nothing reads from it yet in a way that matters if it's momentarily empty or stale.
Old code paths are completely untouched, this deploy should be a no op from the old code's point of view.
Ship it. Let it bake. Nothing downstream should notice.
Migrate: move producers and consumers onto the new shape, in dependency order, while the old shape keeps working.
Writers move first (start writing the new shape) so the new shape has fresh data before anyone reads it.
Backfill existing data into the new shape (Lesson 6) so history isn't blank.
Readers move next, one deployable group at a time, each shift independently verifiable.
The old shape is not touched during this phase, it's still fully functional, because something is probably still reading it (including the writers, until they too finish moving).
This phase can be one deploy or a dozen, spread over however long verification demands.
Verify nothing depends on the old shape anymore. Check logs, metrics, access counts on the old column/endpoint/topic. Look specifically for the stragglers: cron jobs, cached clients, admin tools, other teams' services, un upgradeable mobile clients (Lesson 9 goes deep on this one). This step has no fixed duration, it ends when evidence says so, not when a calendar date says so.
Contract: remove the old shape, as its own deploy.
Delete the old column/endpoint/topic, or stop writing/serving it.
This deploy should also be boring, by now nothing depends on it, so removing it changes nothing observable.
If it's not boring, verification in step 4 was incomplete, stop and go back, don't push through.
Close the loop. Update docs, remove feature flags used for the migration, delete now dead code paths (dual write branches, compatibility shims).

The engineering discipline this workflow imposes: at no point does step N+1 require step N to have just happened. You can stop after Expand and leave the system in that state for a month with zero risk. You can stop mid Migrate and leave the system in "some readers moved, some not" for as long as you need. Only Contract has a precondition (verification complete), and that precondition is about evidence, not elapsed time.

Produce the artifact.

The scenario: you're renaming a username column to handle on a users table, read and written by three services (API, batch importer, admin tool), with zero downtime and zero window where a request can 500.

Write out your own three beat plan for this rename, in this exact skeleton, before reading the next lesson:

Don't fill in backfill batch sizes or dual write mechanics yet, you don't have those tools until Lessons 6 and 7. The point of this artifact is the shape: can you correctly sequence expand becomes migrate becomes contract for a rename, and can you say what "safe to proceed" looks like at each boundary? Lesson 10 revisits this exact rename as the capstone and will ask you to fill in every detail this version leaves blank.

Pitfalls.
Collapsing Expand and Contract into one migration. The single most common failure: "add column, backfill, drop old column" written as one script. It reintroduces atomicity exactly where the system can't support it. Split it into separate deploys, full stop.
Migrating readers before writers. If you point a reader at the new shape before any writer has populated it, the reader sees empty/stale data and either breaks or silently serves garbage. Writers always move first in Migrate.
Treating "Migrate" as a single deploy. For anything with more than one consumer, Migrate is usually several deploys spread over time, one per service, one per client version, sometimes one per customer segment. Trying to migrate every consumer in one shot forfeits the incremental verification benefit that's the entire point of the phase.
Skipping the verification step before Contract. "It's been two weeks, probably fine" is not verification. Check actual access logs/metrics on the old shape. The straggler that breaks you is always the one nobody thought to check, an old mobile build, an analyst's dashboard query, a partner's webhook consumer.
Forgetting that Expand itself must be non breaking. Adding a NOT NULL column without a default, or an API field that's suddenly required, isn't additive, it's a breaking change wearing an "expand" costume. Expand only counts if old code is completely unaffected by its presence. Lesson 3 gives you the precise rules for what counts as additive safe.
No named end state. Without step 1's one sentence end state, teams migrate "most of the way" and stop, leaving permanent dual support cruft (old column kept "just in case," forever). Parallel change is meant to terminate in Contract, not linger in Migrate indefinitely.

Terms used.
Expand, the phase where new capability (column, field, endpoint, topic) is added additively, without touching or depending on anything existing.
Migrate, the phase where producers and consumers are moved, one at a time, from the old shape to the new one, while the old shape continues to function.
Contract, the phase where the old, now unused shape is removed.
Additive safe, a change that cannot break any code path that doesn't yet know about it. Formal rules in Lesson 3.
Coexistence window, the span of time (spanning Expand through Migrate) during which old and new both exist and both must work. See Lesson 1.
Straggler, a consumer that hasn't migrated yet and is easy to overlook: an old client version, a batch job, a cached integration.
Dependency order, the sequence in which producers and consumers must move so that no one ever reads a shape before it has valid data (writers before readers) or writes to a shape a downstream reader can't yet handle.

Going deeper.

Parallel change under other names, if you want to cross reference: "expand/contract" is the term used in the trunk based development and database refactoring communities; the same idea appears in API design as "additive evolution" or "tolerant reader + versioned deprecation"; in the Rails/ActiveRecord ecosystem it shows up as the strong migrations style guidance around multi step column changes; in distributed systems literature it overlaps with "rolling upgrade compatibility" (N 1/N/N+1 version coexistence). All of these are the same three beat shape applied to a specific surface, which is exactly what Lessons 5 through 9 do for schema, backfills, dual write, flags, and APIs/events respectively. Lesson 10 puts every surface's parallel change into motion at once for a single rename.

Check yourself.
Why is "add column, backfill, drop old column" as a single migration dangerous, even though each individual step sounds additive or safe on its own?
In the Migrate phase, why must writers move to the new shape before readers do?
What makes the Contract deploy "boring" if the preceding phases were done correctly, and what does it mean if Contract turns out not to be boring?
Is dual write the same thing as parallel change? If not, where does it fit?
You've shipped Expand for an API field rename and it's been live for three days with the field unused. Is it safe to start Migrate? What would make you say no?

Answers
Because bundling them into one deploy makes the change atomic looking, but the surrounding system (rolling deploy, old code still running) isn't atomic. If drop old column executes while some instances are still running old code that reads that column, those instances break mid rollout. Splitting into separate deploys puts calendar time between "safe to add" and "safe to remove," time you need for verification.
Because if a reader is pointed at the new shape before any writer has populated it, it reads empty or stale data, either it errors out or, worse, silently serves wrong data. The new shape must have valid data before anything is allowed to depend on it for reads.
It's boring because, by the time you reach Contract, nothing depends on the old shape anymore, removing it changes nothing observable. If Contract is not boring (something breaks), it means the verification step before Contract was incomplete, some straggler was still relying on the old shape and wasn't caught. That's a sign to roll back and re verify, not to push through.
No. Dual write is a specific technique, writing to both the old and new shape simultaneously during Migrate, usually for data, covered in Lesson 7. Parallel change is the umbrella three beat structure (Expand/Migrate/Contract) that Migrate phase techniques like dual write live inside. You can do parallel change without ever dual writing (e.g., a pure API endpoint addition/deprecation).
Being live and unused for three days by itself isn't the safety criterion, Expand being additive safe (nothing broke because nothing depends on the field yet) is what makes it safe to have shipped, and that's already validated the moment nothing complained. What decides "start Migrate now" is whether you've sequenced who moves first (writers before readers, dependency order) and have a verification plan for each step, not elapsed time. Elapsed time alone answers nothing.

TL;DR.
Live systems can't change atomically (Lesson 1), parallel change is the universal answer: Expand becomes Migrate becomes Contract, as three separate deploys.
Expand: add the new shape additively; old code is completely unaffected. Ship it alone, let it bake.
Migrate: move writers first, then readers, in dependency order, while the old shape keeps working the whole time. This is usually many deploys, not one, and takes the most calendar time.
Contract: remove the old shape, only after verification shows nothing depends on it. This deploy should be boring, if it isn't, verification was incomplete.
The system must work at every point along the way, including if you pause indefinitely between phases, that's the property that defines the technique, not a side benefit.
Dual write, backfills, feature flags, and API versioning (Lessons 6 9) are all tools used inside the Migrate phase, not synonyms for parallel change itself.
Biggest failure mode: collapsing Expand and Contract into one migration script, which quietly reintroduces the atomicity the whole technique exists to avoid.


Part 7. Compatible Changes.

Compatible Changes: Additive Safe vs Breaking.
Every change you ship either lets old and new code keep talking, or it doesn't, and that one property is what you're actually deciding when you write a migration.

Tier: 3/10 Compatible Changes Lesson handle:

Intuition.

You already know the shape from the last lesson: expand, migrate, contract. Three deployable steps, never two changes at once. But that framework only works if you can answer one question correctly for every single change you make: is this thing I'm about to ship additive safe, or is it breaking?

Get that classification wrong and the whole discipline collapses. You'll think you're doing a safe expand step, deploy it, and take down half your fleet anyway, because the "expand" itself broke something the old code depended on.

Here's the mental model. Picture your production system, mid deploy, as a Venn diagram of two overlapping circles: the set of things old code assumes about the world, and the set of things new code assumes about the world. Additive safe changes only ever add to the world, they never remove or repurpose something the other circle depends on. The overlap stays intact. Breaking changes shrink or shift one circle so it no longer covers what the other circle needs. That's the whole test. Not "is this a big change" or "does this touch the schema", those are red herrings. The only question is: does every version of code currently running still get what it expects?

This lesson gives you the classification rules for three surfaces, schema, API, events, and then the harder skill underneath all of them: writing code that doesn't just tolerate a compatible change, but actively expects one. That's called a tolerant reader, and it's the difference between a fleet that survives a rolling deploy and one that doesn't.

What's actually happening.

Rung 1 established that a live system is never in one state, during any deploy, some fraction of requests are served by old code and some by new code, for anywhere from seconds to hours. Rung 2 gave you the three beat shape for making changes safely across that window. This lesson is about the middle beat's precondition: before you can expand safely, you need to know which changes are actually expansions.

The core insight is that "additive" and "breaking" aren't properties of a change in isolation, they're properties of a change relative to what currently running code assumes. A column drop is catastrophic if old code still selects it. The same drop is a no op if you already migrated every reader away. Compatibility is contextual, and the context is: what's deployed right now, across every service, client, and consumer that touches this data.

Three surfaces, one classification rule each:

Schema. Additive safe: adding a nullable column, adding a new table, adding an index (built non locking/concurrently), adding a new enum value at the end if consumers do string matching rather than positional access, widening a column's type or precision. Breaking: dropping a column, renaming a column (this is secretly a drop + add, more on this in the worked example), narrowing a type, adding a NOT NULL constraint without a default on a populated table, adding a foreign key that existing rows would violate, reordering columns if anything reads positionally.

API. Additive safe: adding a new optional field to a response, adding a new endpoint, adding a new optional request parameter with a sensible default when absent, adding a new value to an enum if clients are required to have a default/unknown case (a big "if", see the misconception below). Breaking: removing a field, renaming a field, changing a field's type (string to int), making an optional field required, changing the meaning of an existing field, changing status codes or error shapes callers pattern match on, tightening validation on an existing field.

Events. Same rules as API payloads, plus one that's unique to events: you cannot control who's still consuming last month's event schema from a durable queue or log. A breaking event change doesn't just risk the currently running consumer, it risks every consumer that replays history, and every consumer that hasn't deployed yet but will read events produced today. Additive safe: new optional fields, new event types nobody's required to handle. Breaking: removing a field a consumer parses, renaming a field, changing an event's routing key or topic if consumers key off it, changing field semantics (a field that used to mean "requested at" now means "processed at").

Notice the pattern across all three: additive changes add new information that absence doesn't break; breaking changes remove or repurpose information that presence was relied on. This is why "add a column, then in a separate deploy remove the old one" works, each half, alone, is classifiable, and only the breaking half needs the safety of contract after everyone's migrated.

The whole classification question collapses to one check: does removing or renaming break someone who's already deployed?

The workflow (copy this).

Run this checklist on every change before you write the migration or the PR:
List every consumer of the thing you're changing. Not just "the API", every service, background job, mobile client, analytics pipeline, and event consumer that reads this column/field/topic. If you don't know the full list, that's finding number 1: you have a discoverability gap, not a safe change.
For each consumer, ask: does it read positionally, by name, or does it assume a closed set of values? Positional readers break on reordering. By name readers break on rename/removal. Closed set readers (switch with no default, non nullable enum deserialization) break on new values being added, this is the trap most people miss.
Classify the change: additive safe (nothing above breaks) or breaking (something above breaks).
If additive safe: ship it as a single step. Add the column, add the field, add the event type. No coordination needed beyond normal review.
If breaking: do not ship it directly. Reframe it as expand migrate contract:
Expand: add the new shape alongside the old one (additive, ship now).
Migrate: move every consumer from old to new, one at a time, verifying each.
Contract: remove the old shape only after step 5's consumer list is empty of stragglers.
Before shipping any additive step, write or verify a tolerant reader on every consumer that will encounter data in both the old and new shape during the coexistence window. A tolerant reader: ignores unknown fields instead of erroring, treats a missing new field as "not yet migrated" rather than crashing, has a default/unknown branch for enums, and doesn't assume field order.
Write down the coexistence window's failure mode: what happens to a consumer that sees the new shape before it's deployed the code that understands it? If the answer is "it crashes" or "it silently corrupts," you're not additive safe yet, go back to step 6.

Produce the artifact.

Take a real (or realistic) column and API field from something you're working on, and produce a compatibility classification table. This is the artifact you'd paste into a PR description or a migration RFC.

Build this table for your own change before you write a single line of migration code. If a row's classification surprises you, that's the row to slow down on.

Pitfalls.
Treating "nullable column" as automatically safe. It's safe for reads. It's not automatically safe for writes, if new code starts requiring it non null before every writer has been upgraded, you've made the additive column secretly load bearing too early.
Renaming and calling it "just a rename." There is no atomic rename across a live schema and a live fleet. A rename is a drop plus an add wearing a trenchcoat; classify it as breaking, always.
Forgetting closed set consumers when adding enum values. This is the single most common "safe expand" that isn't. A new enum value is additive at the data layer and breaking at every non tolerant reader.
Assuming "I updated all my services" covers events. Durable queues and logs mean a message produced today may be read by a consumer deployed next month, or replayed from six months ago. Event compatibility has to hold across a much longer window than request/response API compatibility.
Confusing "backward compatible" with "forward compatible" and only checking one. Backward compatible means new code can read old data. Forward compatible means old code can survive new data. During a rolling deploy you need both directions simultaneously, because both old and new code are live at once.
Skipping the consumer inventory because "it's just an internal field." Internal fields get consumed by internal services you forgot existed, cron jobs, admin tools, that one analytics export nobody's touched since it was written. The classification is only as good as the consumer list underneath it.
Common misconception: "Adding a new enum value is always additive, since I'm only adding, not removing anything." False, additive/breaking is about the reader, not the writer. If any consumer treats the enum as a closed set (a non defaulted switch statement, a non nullable typed deserialization, a database CHECK constraint enumerating fixed values), a new value is indistinguishable from a breaking change to that consumer. The fix isn't to avoid new enum values forever, it's to make every reader tolerant of unknown values before you introduce one, which is itself a small expand migrate contract on the reader.

Terms used.
Additive safe change, a change that only adds new capability or information; nothing currently deployed depends on its absence, so it can ship in a single step.
Breaking change, a change that removes, renames, or repurposes something a currently running consumer relies on; requires expand migrate contract instead of a single deploy.
Tolerant reader, code written to ignore unknown fields, handle missing new fields gracefully, and default gracefully on unrecognized enum values, so it survives both old and new shape data during a coexistence window.
Closed set consumer, code that assumes a fixed, enumerable set of values (a switch with no default case, a non nullable enum deserializer) and therefore breaks when a new value it doesn't recognize appears.
Backward compatibility, new code can correctly read data or messages produced by old code.
Forward compatibility, old code can survive (not necessarily fully understand) data or messages produced by new code, without crashing or corrupting state.
Coexistence window, the span of time, from seconds to weeks, during which old and new code (or old and new data shapes) are both live in production simultaneously.
Consumer inventory, the explicit, verified list of every service, job, client, and event subscriber that reads a given field, column, or message type, gathered before classifying a change.

Going deeper.
Read your database engine's documentation on which DDL operations take locks vs. which run online/concurrently, this determines not just correctness but whether an "additive" schema change can still cause an outage through lock contention (previewed here, covered fully in the Schema Expand lesson).
Look at how a JSON schema or protobuf definition in your own codebase marks fields optional vs. required, and check whether your deserializers actually enforce that distinction or silently coerce, this is the concrete mechanism behind "tolerant reader."
If your stack has an API contract testing tool (consumer driven contract tests, schema diff linting in CI), see whether it's configured to fail the build on breaking changes as classified in this lesson, that's the automatable half of the workflow above.
Find one enum or closed set type in your own codebase and trace every place it's consumed. Count how many of those call sites have a default/unknown branch. That number is your organization's actual exposure to the enum value misconception above.

Check yourself.
Why is "does this feel like a small change" the wrong test for additive safe vs. breaking?
A teammate proposes renaming a column directly with in one deploy, arguing "the database does it atomically, so it's safe." What's wrong with this argument?
You're adding a fourth value to a three value status enum returned by an API. Under what condition is this additive safe, and under what condition is it breaking?
What's the difference between backward compatibility and forward compatibility, and why do you need both during a rolling deploy specifically?
Why does event based compatibility need a longer safety window than request/response API compatibility?

Answers
"Feels small" measures the size of the diff, not whether any currently deployed consumer depends on the old shape being present or absent. A one line change (dropping a column) can be catastrophic; a large change (adding ten new optional fields) can be perfectly safe. The only valid test is the consumer dependency check, not the size of the change.
The database level atomicity of the rename is irrelevant to the fleet level problem: the moment the rename completes, every already running instance of old code that queries the old column name starts failing, and there is no way to make "old code" and "new column name" coexist without the intermediate expand step (add new column, dual write/backfill, migrate readers, drop old column).
Additive safe if every consumer of that enum has a default/unknown value branch (open world handling). Breaking if any consumer is a closed set reader, a switch with no default, a non nullable strict enum deserializer, a DB CHECK constraint, because that consumer will error or misbehave on a value it doesn't recognize.
Backward compatibility means new code can read data produced by old code; forward compatibility means old code can survive data produced by new code. During a rolling deploy both old and new code are live simultaneously, and data produced by either version can be read by either version, so you need both directions covered or some fraction of requests will fail depending on which version happens to touch which record.
Because durable queues/logs decouple production time from consumption time, a consumer might read a message the moment it's produced, or replay it from a backlog days or months later, or not be deployed yet when the message that will eventually flow to it is written. The compatibility window has to span not just "until everyone's redeployed" but "until every consumer, present and future replay, has stopped depending on the old shape."

TL;DR.
Additive safe vs. breaking is not about change size, it's about whether any currently deployed consumer depends on the old shape being absent or the new shape being absent.
Schema: adding nullable columns/tables/indexes is additive safe; dropping, renaming, or narrowing is breaking. A rename is always a drop + add in disguise.
API: new optional fields/endpoints are additive safe; removing, renaming, retyping, or tightening validation on existing fields is breaking.
Events: same rules as API, but the safety window is longer because durable queues mean future and replayed consumers matter, not just currently running ones.
The enum value trap: adding a new value is additive at the data layer but breaking at any closed set (non defaulted) reader, check readers, not just writers.
A tolerant reader ignores unknown fields, treats missing new fields as "not yet migrated," and defaults gracefully on unrecognized enum values, write these before the compatible change that needs them.
You need both backward compatibility (new code reads old data) and forward compatibility (old code survives new data) simultaneously during any rolling deploy.
Before classifying, build a real consumer inventory, services, jobs, mobile clients, analytics exports, event subscribers, because the classification is only as trustworthy as that list.
Breaking changes aren't forbidden, they just require the full expand migrate contract shape instead of a single step deploy.


Part 8. Deploy Mechanics Rolling Blue Green Canary.

Deploy Mechanics: Rolling, Blue Green, Canary, and Draining.
The mechanism that puts new bytes on the fleet decides how long old and new code overlap, and whether a request gets dropped on the way.

Tier: 4/10 Deploy Mechanics Lesson handle:

Intuition.

Lesson 1 established that a live system can never change atomically, there's always a window where some fraction of your fleet runs old code and some runs new code. Lesson 2 gave you the discipline for surviving that window at the level of a single change (expand, migrate, contract). This lesson is about the window itself: the mechanical act of pushing a new build to a running fleet.

Think of it like renovating a restaurant that never closes. You have choices. You can wall off one dining room, renovate it while the other stays open, then swap which one customers are seated in (blue green). You can renovate one table at a time while the rest keep serving (rolling). You can renovate a single table, seat your least risk averse regulars there first, and watch how it goes before touching the rest (canary). In every case, the hard part isn't the renovation, it's making sure nobody gets seated at a table mid hammer swing, and nobody's water glass gets orphaned when their table closes for work. That's draining and health checking.

Deploy mechanics don't remove the coexistence problem. They control its shape: how many old version and new version instances exist simultaneously, for how long, and how much traffic each one is allowed to see while that's true. Get the shape wrong and it doesn't matter how carefully you designed your parallel change, requests still get dropped, connections still get severed mid flight, and half your fleet answers a client with a payload shape the other half doesn't understand yet.

What's actually happening.

A deploy is really three separate problems wearing one trenchcoat:

1. How does new code get onto machines that are currently serving traffic?
You can't just a process and swap the binary, anything in flight dies. Every real deploy mechanism answers this the same way at its core: bring up a new instance, wait until it's actually ready (not just "started", ready to serve, meaning it passed its own health check and has warmed whatever it needs to warm), point some or all traffic at it, then stop sending traffic to an old instance and let it finish what it's already doing before killing it. That's the whole game. Rolling, blue green, and canary are three different traffic shaping policies wrapped around this same bring up/drain down primitive.

2. How much of the fleet is on new code at any given moment, and for how long?
This is the coexistence window from Lesson 1, made concrete and measurable. A rolling deploy across 50 instances updating one at a time might leave you with a 2% then 4% then 6%. mixed fleet for several minutes. A blue green deploy might have a near zero mixed window (or none at all, if the switch is one atomic router flip), but the two full size environments existed the whole time, mixed or not, because blue green's promise is about the switch being atomic, not about avoiding a period where old and new both exist. A canary might hold 5% of traffic on new code for hours while you watch dashboards.

This number matters directly to Lesson 2's discipline: every expand migrate contract step has to survive being run during this window, because the window is guaranteed to happen every time you ship, whether or not you're mid migration.

3. How do you stop traffic from being lost at the edges of that window?
This is draining. When an instance is about to stop receiving traffic (because it's being replaced, or because the router is shifting weight away from it), two things have to happen in order: first, tell the load balancer or service mesh to stop routing new requests to it; second, let it finish the requests it already has before killing the process. Skip step one and you keep sending new work to something that's about to disappear. Skip step two and you sever in flight requests, TCP connections your health checker already validated as fine.

The reason this lesson exists as its own rung, distinct from expand migrate contract, is that deploy mechanics are the thing that's true on every single deploy, migration or not. You could ship a build with zero schema or API changes and still cause an outage purely from bad draining or a health check that lies. Conversely, a perfectly designed parallel change migration still needs a deploy mechanism underneath it to actually reach production without dropping requests. This rung is the substrate the other rungs sit on.

The three shapes, compared.
Common misconception: "Blue green means zero downtime and rolling means some downtime." Both, done correctly, are zero downtime, that's table stakes for all three strategies in this lesson. The real axis they differ on is the shape and length of the coexistence window and how much traffic is exposed to a bad build before you find out. Blue green doesn't avoid coexistence, it runs two complete environments side by side; it just makes the cutover a single atomic step instead of a gradual one.

Rolling deploys.

You replace instances a few at a time, one, or a small batch, or a percentage, waiting for each batch to pass health checks before moving to the next. At any moment during the rollout, some requests are answered by old code and some by new code, split roughly according to how much of the fleet has turned over. This is the default in Kubernetes (RollingUpdate strategy), most managed platforms, and most homegrown deploy scripts.

The mixed fleet window here is the most direct, visceral proof of Lesson 1's claim. It's not hypothetical or edge case, it's the literal, guaranteed state of your system for the entire duration of every rolling deploy you've ever run. If your API response shape changed in a way an old client (or an old server instance, in a service to service call) can't parse, a rolling deploy will surface that bug reliably, because for a while, both shapes are live and a random subset of requests hits each one.

Blue green deploys.

You maintain two complete, independent production environments, call them blue and green. At any time, one is "live" (receiving real traffic) and one is idle or serving only internal/synthetic traffic. To deploy: stand up the new version fully in the idle environment, run whatever validation you want against it while it's not customer facing, then flip the router (DNS, load balancer target group, service mesh route) so all traffic goes to the newly updated environment. The formerly live environment becomes idle, ready to be the target of the next deploy, or, more usefully, ready to be flipped back to instantly if the new version misbehaves.

The appeal is the rollback story: reverting is "point the router back," not "redeploy the old artifact and wait for it to roll out." That's minutes turned into seconds. The cost is that you're paying for two full environments (at least during the transition, sometimes permanently), and you still need draining discipline at the flip: in flight requests against the old environment need to finish before you tear it down, and if you're doing a hard cutover rather than a weighted shift, the flip itself needs to be a single atomic operation from the client's point of view or you've just built a rolling deploy with extra steps.

Blue green doesn't inherently give you a gradual canary style traffic ramp, the flip is typically all or nothing. Some infrastructure lets you weight traffic between blue and green gradually, which blurs the line into canary territory; the pure form is a single switch.

Canary deploys.

You deploy the new version to a small subset of the fleet, sometimes literally one instance, and route a small, deliberate slice of real production traffic to it (5%, 1%, sometimes traffic from internal users or a specific region first). You watch error rates, latency, business metrics, whatever your abort criteria are (Lesson 8 will formalize abort criteria for flagged cutovers; the same instinct applies here at the infra level). If the canary looks healthy, you widen the slice, 5% to 25% to 100%, either manually or via automated progressive delivery. If it looks unhealthy, you pull it back to zero and you've contained the blast radius to whatever fraction saw it.

Canary is the only one of the three strategies that treats "watch it under real load before trusting it" as a first class step rather than something bolted on afterward. It costs you time (you're deliberately not rushing to 100%) and it costs you a bit of operational complexity (weighted routing, metric comparison between canary and baseline), but it's the strategy built specifically for changes where you're not fully sure how the new code will behave, which, per Lesson 1's framing, describes almost every non trivial deploy.

These three aren't mutually exclusive in practice. A common real world composite: canary a small slice first to catch catastrophic failures cheaply, then, once confident, roll the rest out with an ordinary rolling deploy. Or run blue green for the instant rollback guarantee, but ramp the green environment's traffic share gradually rather than flipping 0 to 100 in one step, borrowing canary's gradualism.

Draining and health checks: the plumbing underneath all three.

Every strategy above depends on two pieces of plumbing working correctly. Get either wrong and it doesn't matter which strategy you picked.

Health checks answer "is this instance ready to receive traffic?" and, continuously, "is it still healthy?" A naive health check that returns 200 the instant the process starts listening will route traffic to an instance before it's actually warmed up, before its connection pools are established, before its caches are populated, before whatever else "ready" means for your service. That produces a burst of slow or failed requests at the start of every deploy, which looks exactly like the coexistence problem but is actually a self inflicted readiness bug. The fix is a readiness check distinct from a liveness check: liveness asks "should this instance stay in the fleet at all," readiness asks "should this instance receive new work right now," and they can and should disagree, an instance can be alive but not ready (still warming up, or intentionally draining).

Draining is the shutdown side mirror of readiness. When an instance is about to be removed, because a rolling deploy is replacing it, or a canary is being pulled back, or blue green is retiring the old environment, the sequence has to be:
Mark the instance not ready (or remove it from the load balancer's target list). New requests stop arriving.
Wait for in flight requests to finish. This has to be a real wait with a bounded timeout, not an assumption, long running requests, streaming connections, and background work kicked off by a request all need to be accounted for.
Only after that, terminate the process.

Skip step 1 and you have a race: requests keep arriving right up until the process dies, some tiny fraction inevitably lands in the gap and gets a connection reset error. Skip step 2 and you sever work that was already accepted and promised a response, from the client's perspective this is indistinguishable from the server just crashing.

Caption: nothing gets killed until it stops receiving new work and finishes what it already has, readiness gates the start, draining gates the end.

Connection draining specifically matters for long lived connections, WebSockets, gRPC streams, SSE, long HTTP requests, where "finish in flight work" might mean minutes, not milliseconds. A drain timeout that's too short for your workload will forcibly kill connections that were about to complete cleanly; that's a self inflicted version of the exact severed connection problem draining exists to prevent. Size the timeout to your slowest legitimate request, not your median one.

Choosing a strategy is a risk decision, not a technology decision.

None of rolling, blue green, or canary is intrinsically "better", the decision runs through the same question every rung in this ladder returns to: how much uncertainty does this specific change carry, and what's the cost of being wrong for a while?

Caption: the choice is driven by how much you trust the build and how fast you need to be able to undo it, not by which tool is "modern."

The workflow (copy this).
Pick your health check semantics before you pick your deploy strategy. Define liveness (should this instance exist) and readiness (should this instance get new traffic) as separate checks. If your platform only supports one check, treat it as readiness and accept a slower, more conservative liveness story.
Set a drain timeout sized to your slowest legitimate request or connection, not your median. If you have long lived connections (streaming, WebSockets), give the drain step enough time for those to complete naturally, or design a graceful "please reconnect elsewhere" signal for them.
Choose the strategy per change, not once for the whole org. Routine, low risk deploys: rolling. Anything you'd want to instantly and fully revert: blue green. Anything you're not fully confident in the behavior of: canary, widened gradually.
Confirm the coexistence window is survivable before you deploy, not after, this is where Lesson 2's discipline plugs in. Ask: if half my fleet is on the old version and half on the new version for the next N minutes, does anything break? If the answer is "yes, unless the schema/API change ships in a separate, prior step," you have an ordering dependency, go do that expand step first, as its own deploy.
Watch the right signals during the rollout, not just "did it start." Error rate, latency, and any canary specific business metric, compared against a baseline (the still old instances, or historical norms), not just an absolute threshold.
Have an explicit, pre decided abort action, pause the rollout, shift weight back to zero, or flip the router back, and know who/what triggers it before you start. Deciding this mid incident is slower and worse than deciding it in advance.
After the rollout completes, confirm the old version is actually gone, not just unreachable from the load balancer. Straggler instances that missed the drain (stuck in a bad state, a manual box someone forgot about) are a classic source of "why is 0.1% of traffic still getting the old response shape" bugs weeks later.

Produce the artifact.

Take a service you actually run (or a hypothetical one modeled closely on something real, a stateless HTTP API behind a load balancer, three to five instances). Write down, concretely:
Which deploy strategy you use today (or would use) for a routine, low risk change, and why.
Which strategy you'd escalate to for a change you're genuinely unsure about, a new dependency version, a behavioral change to a hot code path, anything where "it passed CI" doesn't fully reassure you.
Your actual readiness check: what does it verify, and what's one thing currently not verified that could cause a "started but not actually ready" instance to receive traffic?
Your actual drain timeout value, and the single slowest legitimate operation your service performs, is the timeout longer than that operation takes? If you don't know either number, that's the finding: go find them.
One sentence naming your abort trigger for a canary or gradual rollout: what specific metric, at what threshold, causes an automatic or immediate manual rollback?

This doesn't need to be a polished runbook, five or six honest sentences that show you've actually looked at your own numbers, not generic best practices, is the goal.

Pitfalls.
Treating "process started" as "ready for traffic." The classic self inflicted deploy blip. Fix with a real readiness check that verifies warm state, not just an open port.
No drain step at all, traffic is cut immediately when an instance is marked for removal. This looks fine in low traffic testing and causes visible errors under real load, because real load always has something in flight at the moment of the cut.
Drain timeout too short for your actual workload. You built the drain step, but sized it off intuition rather than your slowest real request, so it still severs connections, just fewer of them, which makes the bug intermittent and harder to find.
Blue green without draining the retiring environment. Teams sometimes assume the atomic router flip means the old environment can be torn down immediately. The flip moves new traffic; requests already in flight against the old environment when the flip happens still need to finish.
Canary that never gets watched. Standing up a canary and routing 5% of traffic to it does nothing if nobody (or nothing automated) is comparing its error rate to baseline. A canary with no comparison is just a rolling deploy that goes slower for no benefit.
Forgetting the coexistence window applies even when nothing "migration shaped" changed. A pure refactor, a dependency bump, a config default, any of these can behave differently under new code, and a rolling deploy will run old and new side by side regardless of whether you think of this as a "migration." The deploy mechanism doesn't know or care what changed.
Assuming blue green's instant flip rollback also un does data written by the new version. If the new code wrote anything (new shape rows, cache entries, published events) before you flipped back, the rollback of code didn't roll back data. Deploy level rollback and migration level rollback are different guarantees, this rung only covers the former; Lesson 8 covers the latter.

Terms used.
Coexistence window, the period during a deploy when old version and new version instances are both live and both receiving traffic. Introduced in Lesson 1; this lesson controls its shape.
Rolling deploy, replacing fleet instances a few at a time, gradually shifting the old/new traffic split over minutes.
Blue green deploy, maintaining two full environments and cutting traffic from one to the other via a router level switch.
Canary deploy, routing a small, deliberate slice of production traffic to the new version first, observing it, then widening.
Readiness check, a health check answering "should this instance receive new traffic right now," distinct from liveness.
Liveness check, a health check answering "should this instance continue to exist / not be restarted."
Draining, the shutdown sequence of stopping new traffic to an instance, then waiting for its in flight work to finish before terminating it.
Drain timeout, the maximum time allotted for in flight work to finish during draining before the instance is forcibly terminated anyway.
Progressive delivery, the general practice of shifting traffic to a new version gradually and automatically based on observed health, of which canary is the most common form.
Abort criteria, pre agreed conditions (metric + threshold) under which a rollout is halted or reversed, decided before the rollout starts rather than during an incident.

Going deeper.
Kubernetes' documentation on RollingUpdate strategy, readiness/liveness probes, and terminationGracePeriodSeconds is a concrete, widely applicable reference for how this plumbing is implemented in a real orchestrator, worth reading even if you don't run Kubernetes, since the concepts transfer directly to any load balanced fleet.
Look up how your specific load balancer or service mesh implements "connection draining" or "deregistration delay" (the terms vary by vendor), the mechanism is universal, the exact knobs and default timeouts are not, and the defaults are often too short for anything but the simplest request shapes.
The concept of progressive delivery (canary plus automated metric based promotion/rollback) is worth exploring once you're comfortable with manual canaries, tools in this space automate the "watch it, then widen it" loop this lesson describes by hand.

Check yourself.
Why is it inaccurate to say "rolling deploys cause downtime, blue green deploys don't"?
A service has a readiness check that returns 200 as soon as the process binds its port. What specific failure mode does this cause during a rolling deploy, and why?
You're doing a blue green deploy and flip the router from blue to green. Is it now safe to immediately terminate blue? Why or why not?
Your canary is sitting at 5% traffic with no automated or manual comparison against baseline metrics. What's wrong with this setup, even if the canary build happens to be fine?
A drain timeout is set to 5 seconds, but the service has a streaming endpoint where legitimate connections can stay open for 2 minutes. What will happen during every deploy, and how would you fix it?

Answers
Both are zero downtime when implemented correctly, the real difference is the shape of the coexistence window (rolling: gradual, minutes long, partial fleet mix; blue green: two full environments coexist, but the traffic cutover itself is typically a single atomic switch) and how much traffic a bad build is exposed to before detection, not whether downtime occurs.
It causes traffic to be routed to instances before they're actually warmed up (connection pools not established, caches not populated), producing a burst of slow or failing requests early in the deploy, a self inflicted readiness bug that mimics the coexistence problem but is actually a health check design flaw.
Not necessarily. Requests that were already in flight against blue at the moment of the flip need to finish first, blue needs to be drained (stop new traffic, wait for in flight work) before being terminated, just like any other retiring instance.
A canary nobody is watching or comparing to baseline provides no actual safety benefit, it's just a slower rollout. The value of canary comes specifically from observing it under real traffic and using that observation to decide whether to widen or abort; without the watching step, you've paid the time cost with none of the risk reduction benefit.
Every deploy will forcibly sever legitimate long lived streaming connections at the 5 second mark, even though those connections were behaving correctly, this looks like an intermittent bug to clients rather than an obvious outage. Fix: size the drain timeout to the slowest legitimate operation (here, at least the streaming endpoint's typical/max duration), or design a graceful reconnect/handoff signal for long lived connections instead of relying purely on the timeout.

TL;DR.
A deploy is: bring up new instances, wait for real readiness (not just "started"), shift traffic, drain old instances, then terminate them. Every strategy is a policy layered on this same primitive.
Rolling: gradual instance by instance replacement, mixed fleet for minutes, cheap, slow rollback.
Blue green: two full environments, atomic traffic switch, near instant rollback, double the infra cost during transition.
Canary: small deliberate traffic slice on new code first, watched against baseline, widened or aborted, the only strategy built to observe real behavior before committing the fleet.
All three are zero downtime when done right; they differ in coexistence window shape and blast radius, not in whether downtime happens.
Readiness checks (should this get new traffic) and liveness checks (should this exist) are different questions, conflating them causes traffic to hit unwarmed instances.
Draining is: stop new traffic, wait for in flight work to finish, then terminate, skip either half and you sever live requests.
Drain timeout must be sized to your slowest legitimate request or connection, not your median.
The coexistence window this rung produces is exactly what Lesson 2's expand migrate contract discipline has to survive, this rung and that one are two halves of the same problem.
Pick strategy per change based on confidence in the build and how fast you need to be able to undo it, not as a one time org wide default.


Part 9. Schema Expand Safe Ddl.

Schema Expand: Additive Migrations and Safe DDL Ordering.
The expand phase, applied to your database: add new structure without ever taking a lock that blocks production traffic, and ship it before any code depends on it.

Tier: 5/10 Schema Expand Lesson handle:

Intuition.

Picture your production database as a bookshelf that a librarian is actively re shelving books on, all day, every day, with no closing hours. You've been asked to add a new shelf. You have two ways to do it.

The clumsy way: rope off the whole room, tell every patron to wait, bolt the new shelf into place, then reopen. Fast for you, miserable for everyone waiting outside. That's a locking migration, variants that take an exclusive lock and hold it while they rewrite the table, blocking every read and write for the duration.

The disciplined way: bring in the new shelf while the room stays open, position it so it doesn't block foot traffic, and don't put anything on it yet. Patrons keep browsing. Nobody notices construction happened until you mention it later. That's an additive migration, you extend the schema in a way that existing queries never see and never wait on.

This lesson is entirely about the second way. It's the schema specific instance of Expand from Lesson 2's expand migrate contract shape: you're doing the "expand" beat, and only the expand beat. Nothing here talks to old data yet (that's Lesson 6, batched backfills) and nothing here talks about switching reads to the new column (that's Lesson 8, flagged cutover). Right now the only question is: how do I get new schema onto a live table without anyone feeling it, and in what order do I ship it relative to the code that will eventually use it?

What's actually happening.

Two independent problems live under "safe schema change," and conflating them is where most incidents start.

Problem 1: Does the DDL statement itself block traffic while it runs?

Every DDL statement needs some lock on the table it touches, the question is what kind, and whether that lock's duration is proportional to table size (bad) or roughly instant (good). Modern Postgres and MySQL/InnoDB both support genuinely non blocking versions of the common operations, but the safety is opt in, you have to ask for it, or in some cases explicitly avoid the operations that force a rewrite.
Add a nullable column with no default, or a default that the engine can apply as metadata only: effectively instant. Postgres (11+) and MySQL (8.0+, with for supported cases) can add a column without rewriting every existing row, because the engine can represent "this column doesn't exist in old rows" cheaply and materialize the default at read time.
Add a column with a volatile default, or one requiring a full rewrite in your engine/version: this can force a table rewrite, which takes a long held lock proportional to table size. On a large hot table, that's the "roped off room" scenario. Check your specific engine version's behavior, this is exactly the kind of detail that changes between major versions, so verify against current docs rather than assuming.
Add an index: a plain takes a lock that blocks writes for the build duration. Both Postgres  and MySQL ( online DDL, or tools like / for engines/versions where in place isn't enough) offer non blocking builds that take longer wall clock time but don't hold a blocking lock the whole way. Concurrent index builds can fail partway (leaving an invalid index), that's a known, expected failure mode, not a surprise; check for it and retry.
Add a foreign key or check constraint: validating a constraint against every existing row can lock the table for the scan. The pattern that avoids this: add the constraint (Postgres) or in a similarly deferred mode, which takes only a brief lock to register the constraint for new writes, then run separately, a step that takes a much lighter lock and can run while traffic continues.
Add a new table: essentially always safe and instant, nothing references it yet.
Rename or change the type of an existing column, drop a column, add a without a safe path: these are not additive. They're breaking, they usually require a table rewrite or immediately affect existing readers, and they don't belong in this lesson at all, they're the "contract" work from later rungs, done only after nothing reads the old shape anymore.

The through line: additive safe DDL is DDL that doesn't require the engine to touch every existing row, or that defers the every row work to a separate, lock light step. When you can't get there in one statement, split it into a cheap structural statement plus a background validation/build step.

Problem 2: Does the code that will use the new schema get deployed before or after the schema exists?

This is the ordering rule, and it's absolute: the additive migration ships and completes before any code that references the new schema is deployed. Never the reverse, and never "at the same time" if your migration and deploy aren't atomically coupled, and they almost never are, because migrations run against one shared database while code rolls out gradually across many instances (Lesson 4).

Why this direction and not the other? Think through what breaks if you get it backwards. Deploy code that does before the discount code column exists, and every instance running the new binary throws on every write the moment it starts, not a gradual rollout risk, a hard outage from second one. Whereas deploy the column first, before any code references it: old code ignores the new column entirely (it's nullable, nothing requires it), new code works once it rolls out, and there's no moment where a running binary expects something the database doesn't have.

This asymmetry is why "migrate first, deploy second" isn't a style preference, it's the only ordering where the failure mode of a partial rollout is "unused extra column" instead of "every write fails." Given that a rolling deploy guarantees a window where old and new code run side by side (Lesson 4), and given that database changes and code changes are never truly atomic, this is the only sequencing where that window is safe.

Migration completes fully before deploy starts, so every instance, old or new, always finds schema it can handle.

Put those two problems together and you get the full discipline of this lesson: pick DDL that doesn't lock, and sequence it strictly ahead of the code that depends on it. Get either one wrong and you've turned a routine schema change into an incident, either a lock induced stall while the migration runs, or a crash loop because code shipped ahead of its schema.

There's a subtlety worth naming: "ships before" means the migration has finished, including any deferred validation step, before the dependent deploy begins, not just that someone clicked "run migration" first. If your is still building when the new code that assumes the index exists starts hammering unindexed queries, you've recreated the exact problem you were avoiding, just with worse timing. Treat "migration complete" as a checked gate, not a fire and forget step.
Common misconception: "I added the column with, so it's safe, that's the modern non blocking syntax." The statement being capable of running instantly doesn't mean it will. A non null default that requires a rewrite in your engine, a column type that isn't metadata only representable, or simply an older engine version can turn the same looking statement into a full table lock. "Additive" describes the column's relationship to existing readers (they can ignore it), it does not automatically describe the lock behavior of the statement that creates it. Always check what your specific engine/version does with your specific statement, ideally against a production sized copy, not against a syntax reference.

The workflow (copy this).
Identify the additive change. New column (nullable, or with a cheap default), new index, new table, or a constraint added as /deferred. If what you actually want is a rename, a type change, or a tightening, stop, that's a multi step parallel change project (see Lesson 10), not a single migration.
Write the migration to avoid full table locks. Nullable column with no default, or a default your engine applies as metadata only. Indexes built concurrently/online. Constraints added then validated as a separate step. Confirm the exact lock behavior for your engine version, don't assume from memory or from a different database's docs.
Test the migration's timing against a realistic copy of production data. Row count and index count change lock duration and build time non linearly. A migration that's instant on your 200 row dev database can hold a lock for minutes on a 200 million row production table if you got the "safe" flag wrong.
Ship the migration alone, with nothing else in the same deploy. No code changes bundled in the same release. The point is to create a clean, verifiable gate: migration ships, migration completes, then the next release begins.
Verify the migration actually completed before touching deploy. For concurrent index builds, confirm the index is valid, not just present (a failed concurrent build can leave an invalid index that silently isn't being used). For deferred constraint validation, confirm (or equivalent) finished, not just that the constraint was registered.
Confirm the new schema is inert to current code. Old code should not need to know the column, index, or table exists. If existing code errors or behaves differently the moment the column appears, it's not actually additive, you have a hidden coupling to find and fix before proceeding (e.g. a that breaks on schema drift, or an ORM that eagerly maps every column and now expects a default it doesn't have).
Only now, deploy code that reads or writes the new schema. This is a separate release from step 4, sequenced strictly after. It can be a rolling deploy, that's fine, because the schema was already safe for old code to ignore.
Leave migrate and contract for later. This lesson stops at "new structure exists and code can start using it." Backfilling old data into the new shape is Lesson 6. Cutting over reads/writes and eventually dropping the old shape are Lessons 7, 8, and 10.

Produce the artifact.

The guide's running example is a zero downtime column rename. Do the expand half of it now: renaming customers.name to customers.full name without ever having a moment where name doesn't exist and full name isn't ready.

The core move for a rename is deliberately boring: you don't rename anything yet. Renaming a column in place is a breaking change (every reader using the old name breaks the instant it happens), so the expand step is instead to add a new column that will eventually hold the same data under the new name, while the old column stays fully alive.

Two lines, and both are intentionally unremarkable, that's the point of a good expand step. full name starts NULL for every existing row; that's expected and fine, because nothing reads it yet. The CONCURRENTLY index build takes longer in wall clock time than a plain would, but it never blocks a write to customers while it's building, which is the trade you want on a live table.

What ships in this same release, and what doesn't:

After this migration is verified complete, column present, index valid, the next release is allowed to reference full name, and only in ways that tolerate it being NULL for every row that predates the backfill (Lesson 7 covers exactly this: dual write so new rows get both columns, while Lesson 6 backfills the old ones). Nothing in this lesson's artifact writes application code yet, that would be jumping ahead to the migrate phase. The deliverable here is the migration itself, sequenced and verified, sitting inertly in production, waiting for the next release to build on it.

Pitfalls.
Bundling the migration and the dependent code in one deploy. Even if your platform runs migrations before app code within a single release, a rolling deploy still means some instances are on old code while the migration completes, and if the release process runs the migration and rollout concurrently rather than gating one on the other, you've silently recreated the exact race this lesson exists to prevent. Force a real gate: migration ships and is confirmed complete, then the code release begins, as two separably verifiable steps.
Trusting the "safe" syntax without checking your engine's actual behavior. is instant in some engine versions and a full rewrite in others; can silently fail and leave an invalid index; a constraint still needs its step run and confirmed, or you've only mostly protected new writes. When unsure, verify current docs for your engine version rather than relying on a rule of thumb from a different database or an old version.
Skipping the production scale test. Lock duration for a rewrite triggering statement scales with row count; index build time scales with row and index count. A migration that's invisible on staging data can hold a lock for a materially long time on production volume. Test against a copy that's actually representative in size.
Forgetting that a "safe" column isn't safe if existing code eagerly touches every column. plus an ORM that maps every field, or a serializer that assumes a fixed column set, can turn an inert new column into a breaking change for old code, not because the DDL was unsafe, but because the coupling was hidden. Additive schema is only additive if the code around it is actually tolerant of unknown/new columns.
Treating "the migration ran" and "the migration finished" as the same event. Concurrent/online operations return control to you before the background work (index build, constraint validation) is done. Deploying dependent code before that background work completes reintroduces exactly the race this lesson is built to close.
Doing a rename in place because "it's just metadata." Even when a rename feels cheap to the database, it's not additive to your readers, every query, ORM mapping, and downstream consumer using the old name breaks the moment it takes effect. Renames get the full expand migrate contract treatment (this lesson's approach is the expand half of exactly that), never a single in place.

Terms used.
Non blocking DDL, a schema change statement whose lock, if any, doesn't hold for a duration proportional to table size; it either completes near instantly or defers the expensive part to a separate, lighter locking step.
Table rewrite, the database physically rewriting every row of a table to apply a schema change, typically requiring a lock held for the rewrite's duration.
Concurrent/online index build, an index creation mode that avoids blocking writes to the table by building the index incrementally alongside live traffic, at the cost of longer wall clock build time and the possibility of a failed, invalid result that must be checked for.
constraint, a constraint registered so it applies to all new writes immediately (cheap, brief lock) while existing rows are checked later in a separate, lighter validation step.
Additive safe, a schema change that existing, unmodified code can run against without error or behavior change, typically because it only adds new, nullable, unreferenced structure.
Migration gate, the checkpoint where a migration is confirmed fully complete (not just started) before any dependent deploy is allowed to begin.

Going deeper.
Read your database engine's current documentation on lock behavior for your specific version, this is one of the most version sensitive areas in all of database operations, and it genuinely changes across major releases. Don't rely on a blog post or a past project's experience without rechecking.
Look up (Postgres) or online DDL / / (MySQL) in detail, including their specific failure modes, what an interrupted or failed build leaves behind, and how to detect and clean it up.
The next lesson (Batched Backfills) picks up immediately where this one stops: once full name exists, how do you get every existing row's data into it without a giant single UPDATE locking or overloading the table.

Check yourself.
Why must the additive migration complete before the dependent code deploys, rather than the two happening together or in the reverse order?, is this migration guaranteed to be non blocking? What determines the answer?
You ran and it returned successfully. What's one thing you still need to check before you consider the migration complete?
Why is not an additive safe change, even though the database can execute it as a cheap metadata operation?
What's the difference between adding a constraint as versus adding it normally, and why does the difference matter for a live table?

Answers
Because a rolling deploy guarantees old and new code run side by side, and migration + deploy are never truly atomic. If code referencing new schema deploys before the schema exists, every instance running it fails immediately. If the schema deploys first and is inert to old code, the coexistence window is safe in both directions until the new code fully rolls out.
No, it depends on the engine and version. Some engines/versions can apply a constant default as metadata only (instant); others require rewriting every row to populate the default (a lock proportional to table size). You must check your specific engine's current documented behavior, not assume from the syntax.
Whether the index build actually succeeded and the index is valid, a concurrent/online build can fail partway and leave an invalid index that silently isn't usable, even though the command itself returned without a hard error.
Because "additive safe" is about whether existing readers can ignore the change, not about how cheap the database finds it. A rename breaks every existing query, ORM mapping, or consumer using the old name the instant it takes effect, there's no way for old code to "not notice." A real rename needs the full expand (add new column) becomes migrate (backfill, dual write) becomes contract (drop old column) treatment, not a single in place statement.
Adding a constraint normally validates it against every existing row as part of the same statement, which can hold a lock for the scan's duration. Adding it registers it for new writes only, with a brief lock, and defers the full table check to a separate step that takes a lighter lock and can run while traffic continues, splitting one expensive locking operation into a cheap one plus a background one.

TL;DR.
Schema Expand is the schema specific instance of the Expand beat: add new structure additively, touch nothing that already exists, and stop there, migrate and contract are separate later lessons.
Two independent problems: (1) does the DDL statement itself block traffic, and (2) is the migration sequenced strictly before the code that depends on it.
Non blocking DDL: nullable columns with cheap/metadata only defaults, concurrent/online index builds, constraints added then validated separately. Full rewrites and plain index builds hold blocking locks proportional to table size.
The ordering rule is absolute and asymmetric: migration ships and completes before dependent code deploys, never together, never reversed. Reversing it turns a rolling deploy into an immediate crash loop.
"Completed" means the deferred/background part (index build, constraint validation) actually finished and was verified, not just that the statement was issued.
Test migrations against production scale data, lock and build duration scale non linearly with row/index count and won't show up on small dev data.
Renames, type changes, and tightening are not additive, they need the full expand migrate contract treatment across multiple lessons, not a single statement.
The zero downtime column rename starts here: add the new column (full name) inert and unused; the next lessons backfill it, dual write to it, and eventually cut over.


Part 10. Batched Backfills.

Batched Backfills: Moving Existing Data Without Feeling It.
Backfilling is the migrate step of expand migrate contract: a long running, resumable job that copies existing rows into the new shape in small, throttled bites while production keeps serving traffic.

Tier: 6/10 Batched Backfills Lesson handle:

Intuition.

You've already done the expand step from the last lesson: the new column exists, nullable, sitting empty next to the old one. Now every new row gets written correctly by dual write code you haven't shipped yet, but every row that existed before your migration ran is still sitting there with the new column empty. Nobody wrote a value into it because nobody knew it existed yet.

That gap, rows that predate the schema change, is what a backfill closes. And the entire craft of backfilling is this: you have to touch every one of those rows, on a table that a live application is simultaneously reading from and writing to, without the two activities colliding.

Think of it like re carpeting a hallway that people are still walking through. You don't rip up the whole floor at once, nobody could get past. You lay a few planks, let foot traffic resume, lay a few more. If someone trips on plank forty, you don't start over from plank one, you pick up at forty one. And if two different work crews accidentally start recarpeting at the same time, laying a plank twice shouldn't buckle the floor. That's batching, checkpointing, and idempotency, in one image. Throttling is the additional discipline of not laying planks so fast that you knock over the people walking past, respecting the production database's capacity for concurrent work.

What's actually happening.

A backfill is a data migration that runs against a live table, so it inherits four constraints that a one shot offline script never has to think about:

It must be batched. with no WHERE clause touches every row in one transaction. On a table with a few thousand rows that's fine. On a table with tens of millions, that single transaction holds locks and generates write ahead log/redo volume for as long as it runs, and depending on your engine and isolation level, it can block ordinary reads and writes on the rows it touches for the whole duration. The fix is mechanical: chunk the work into ranges (an ID range, a keyset window, a time window) and run each chunk as its own short transaction, with production traffic getting a turn between chunks.

It must be throttled. Batching alone isn't enough if you fire batch after batch back to back with no pause, you've just replaced one giant lock with a continuous stream of medium locks and kept the replication lag or CPU pinned regardless. Throttling means inserting deliberate pauses (fixed sleep, or better, adaptive: check replica lag or a load metric before firing the next batch) so the backfill yields the database to production work between chunks.

It must be checkpointed. A backfill over a large table might run for hours. It will get interrupted, deploy, crash, someone fat fingers a kill command, a network blip to the job runner. If the job has no memory of where it left off, an interruption means either restarting from row zero (wasteful and slow) or, worse, someone assumes it finished and it silently didn't. A checkpoint is just durable bookkeeping of "last successfully completed batch was ID range 40000, 41000)", stored somewhere that survives the job's own death: a row in a control table, a value in Redis, a cursor file. On restart, the job reads the checkpoint and resumes from there instead of the beginning.

It must be idempotent. Checkpointing tells you where to resume, but it doesn't protect you from partial batches, what if the batch that updated rows 40000, 41000) succeeded in the database but crashed before the checkpoint write recorded that fact? On restart you'll re run that batch. If re running twice gives you, you've corrupted data. Idempotent operations, rather than, or an upsert keyed on primary key rather than a blind insert, make re running a batch a no op if it already ran. This is what makes "at least once" batch execution safe instead of "exactly once or bust."

These four properties compose into a single loop, and that loop is the actual artifact of this lesson.

Every batch is select, mutate, checkpoint, throttle check, in that order, so a crash anywhere leaves the checkpoint behind the true state, never ahead of it.

Notice the ordering in that diagram: the checkpoint is written after the batch succeeds, never before and never combined with it in a way that could commit one without the other. If you checkpoint before the update, and the update fails, you've told future you the batch is done when it isn't, silent data loss. If the checkpoint write and the data update aren't atomically related, you want the checkpoint to be the thing that might get lost on crash, not the thing that might get double recorded, because losing a checkpoint just means redoing a safe (idempotent) batch, while a false checkpoint means permanently skipped rows.
Common misconception: "I'll run the backfill once, off hours, during a maintenance window, and skip all this batching complexity." Two problems. First, this whole guide's premise is that you don't get a maintenance window, that's the discipline we're building toward eliminating. Second, even in a maintenance window, a single unbatched UPDATE over a huge table can still exceed your lock timeout, blow out your transaction log, or simply run so long that the maintenance window expires with the migration half applied and no clean way to know which half.

The other thing that's "actually happening" here that's easy to miss: the backfill is racing against your dual write code, not standing in for it. Once dual write ships (next lesson), every new write already lands in both the old and new shape. The backfill's job is narrower than "populate the new column", it's specifically "populate the new column for rows written before dual write went live." That means the backfill query should filter on something like or a marker, not blindly sweep the whole table, rows already touched by dual write don't need reprocessing, and reprocessing them wastes capacity and risks clobbering a value dual write already wrote with a stale derivation from the old column. Ordering dual write before backfill (or at minimum, having the backfill skip anything dual write already claimed) is what keeps the two processes from fighting over the same rows.

The workflow (copy this).
Confirm the expand step already shipped. The new column/table must exist in production before any backfill code runs against it. If it doesn't, stop, go back to the Schema Expand lesson.
Write the backfill as an idempotent, checkpointed batch job, not an ad hoc script:
Select the next batch by a stable key (usually primary key range or a pattern).
Compute and write the new value with a pure function of existing data, same input always produces the same output.
Use an upsert or conditional SET so re applying a batch is a no op.
Persist the checkpoint outside the job's memory, a control table row, not a local variable, written only after the batch's data mutation is confirmed committed.
Throttle between batches. Start with a fixed sleep (e.g., pause N milliseconds every batch) for simplicity; upgrade to adaptive throttling (check replication lag or DB CPU before firing the next batch) if the table is large or hot.
Size batches conservatively and measure. Start small (hundreds to low thousands of rows per batch depending on row size and index cost), watch lock wait times and replica lag during a canary run, then tune up or down.
Make the job resumable by construction: killing the process mid run and restarting it should produce the same end state as letting it run uninterrupted. Test this directly, kill it on purpose in staging.
Emit progress signal (rows processed / rows remaining, or percent complete) so a human can tell "still running" from "stuck" from "done."
Define and check a completion condition, zero rows matching the backfill's WHERE clause, before you're allowed to write the contract migration that drops the old column. The contract step must never run on a schedule; it runs on a verified empty backfill queue.

Produce the artifact.

Take one real (or realistic) table from something you work on, and write out, as a short design note, not necessarily runnable code, the batched, checkpointed backfill plan for one column. Cover:
The batch selection query (what's the WHERE clause and ordering key).
The idempotent update expression.
Where the checkpoint lives and what it stores.
The throttle mechanism and a rough starting batch size / pause interval.
The completion check that gates the eventual contract step.

Here's a worked example to calibrate against, backfilling a new email normalized column (lowercased, trimmed) derived from an existing email column on a users table with tens of millions of rows:

Why this holds up against the four constraints: batched (1000 row LIMIT), throttled (lag check plus fixed pause), checkpointed (last id persisted in its own committed statement inside the same transaction as the data write, so they succeed or fail together), and idempotent (the guard on the update means re running the same batch after a crash touches zero already migrated rows). The completion check is simply: does return 0.

Pitfalls.
Unbounded with no batch limit. Even a well intentioned clause with no LIMIT still tries to lock and rewrite every matching row in one go on many engines. Always cap batch size explicitly.
Checkpointing before confirming the write committed. If the checkpoint advances independent of (or ahead of) the actual data mutation, a crash between the two leaves rows silently unmigrated with the job believing it's further along than it is. Keep checkpoint advance and data write in the same transactional unit, or checkpoint strictly after a confirmed commit.
Non idempotent update expressions. Anything of the form or breaks the moment a batch gets retried. Prefer, a pure recomputation, over incrementing/accumulating logic.
No throttle, or a throttle that ignores actual load. A fixed small sleep might still be too aggressive on a table under heavy concurrent write load at peak traffic. Watch a real signal (replication lag, lock wait time, error rate) and back off adaptively, especially for the first production run of a new backfill job.
Backfilling before dual write ships, with no plan to reconcile. If the backfill finishes and then dual write goes live afterward, that's fine, but if it's the other way and they overlap, make sure the backfill's WHERE clause skips rows dual write has already claimed, or you'll waste cycles and risk racing your own dual write logic on the same row.
Treating "job exited" as "job succeeded." A crashed job and a completed job both stop running. Only a completion check against actual data state (row count matching the target predicate is zero) should authorize moving to the next phase, never "the process isn't running anymore."
Running the backfill against a replica used for read traffic without accounting for replication lag. Heavy batch writes on the primary can widen replica lag, and if other parts of the system read from that replica assuming near real time freshness, they'll observe a stale view during the backfill window. This is itself a form of the coexistence problem from lesson 1, worth watching for even inside a single migration phase.
No idea how big "big" is. Not measuring row count or average row size before choosing a batch size means guessing blind. A quick and a look at average row width up front turns batch sizing from guesswork into an estimate you can defend.

Terms used.
Backfill, the job that populates a newly added column/table with derived or copied values for rows that existed before the migration.
Batching, splitting one large data operation into many smaller ones, each scoped to a bounded key range or row count.
Throttling, deliberately limiting the rate of work (via sleeps or adaptive backoff on a load signal) so a background job doesn't starve production traffic of database capacity.
Checkpointing, durably recording progress (e.g., the last successfully processed key) outside the job's own process memory, so a restart can resume instead of restarting from scratch.
Idempotency, the property that applying an operation more than once produces the same result as applying it once; essential for safely retrying a batch after a crash.
Replication lag, the delay between a write landing on a primary database and that write becoming visible on a read replica; a common throttle signal for backfill jobs.
Keyset pagination, paging through a large table using instead of OFFSET, which stays fast and stable as the table grows and avoids re scanning skipped rows.

Going deeper.
Look up how your specific database engine's UPDATE statement interacts with locking at scale (row level vs. page level vs. table level locking behavior differs meaningfully between engines and even between versions), this directly informs safe batch sizing on your actual stack.
Read your job scheduler or workflow engine's documentation on "at least once" vs. "exactly once" execution semantics, most production schedulers guarantee only at least once, which is precisely why idempotency isn't optional.
If you operate at a scale where backfills are common, it's worth building (or adopting) a small reusable "backfill runner" abstraction, batch iterator, checkpoint store, throttle policy, and progress reporting as shared infrastructure, rather than re deriving this loop by hand in every migration.

Check yourself.
Why does the checkpoint get written after the batch's data mutation commits, rather than before or atomically bundled as "doesn't matter which order"?
A backfill job updates for historical orders. What's wrong with this, specifically in the context of a job that might retry a batch?
Your backfill has been running for an hour and the process is no longer showing up in your job list. What's the one check that tells you whether it actually finished versus just died?
Why should the backfill's batch selection query filter out rows already touched by dual write, rather than reprocessing every row in the table?
Name two different signals you could throttle on, and explain why a fixed sleep interval alone might not be sufficient during a traffic spike.

Answers
If the checkpoint advanced before the mutation commits, a crash in between leaves the checkpoint claiming rows are migrated when they aren't, silent, permanent data loss on restart (the job skips those rows forever). Writing the checkpoint after (or atomically with, in the same transaction as) the data write means the worst case on crash is redoing a batch, which idempotency makes safe.
It's not idempotent. If the batch commits the data update but the job crashes before recording the checkpoint, restart will reprocess the same orders and add order amount a second time, corrupting total spent. It should instead be a pure recomputation, e.g., or gated so a second application is a no op.
Query the actual completion condition directly against the data, e.g., (or whatever the backfill's target predicate is). A nonzero count means it died partway; zero means it's genuinely done. The absence of a running process tells you nothing on its own.
Because dual write is already correctly populating the new column for any row it touches going forward; reprocessing those rows wastes capacity and, worse, risks the backfill overwriting a dual write authored value with a stale derivation computed from the old column at a different point in time, a race the filter avoids entirely.
Replication lag and lock wait time (or DB CPU/error rate) are both viable signals. A fixed sleep assumes constant baseline load; during a traffic spike the same batch size and pause that were safe at 2am can meaningfully compete with production queries at peak, so an adaptive throttle that checks real load before firing the next batch degrades gracefully where a fixed sleep just plows ahead.

TL;DR.
A backfill is the "migrate" beat of expand migrate contract: populating the new shape for rows that predate the migration, while production keeps running.
Four non negotiable properties: batched (bounded chunks, never a single sweeping statement), throttled (yield capacity back to production between batches, ideally on an adaptive signal), checkpointed (durable progress marker outside the job's memory, written after the mutation commits), idempotent (re running any batch is safe, no accumulation logic).
Checkpoint write ordering matters: after the data mutation commits, never before, a lost checkpoint just means a safe retry; a false checkpoint means silently skipped rows.
Filter the backfill's batch query to skip rows already populated (by dual write or a prior partial run), it's not "reprocess everything," it's "close the gap."
"The process stopped running" is not a completion signal. Only a direct check against the data (target predicate matches zero rows) authorizes moving on to cutover/contract.
Test resumability for real: kill the job mid run in staging and confirm restart produces the same end state as an uninterrupted run.
Size batches from measurement (row count, row width, observed lock/lag behavior on a canary run), not guesswork.


Part 11. Dual Write Dual Read.

Dual Write and Dual Read: Proving the New Path in the Shadow of the Old.
Before you let the new shape carry real traffic alone, make it carry fake traffic alongside the old one and catch it lying.

Tier: 7/10 Dual Write, Dual Read Lesson handle:

Intuition.

You've expanded the schema (Tier 5). You've backfilled the old data into the new shape (Tier 6). Every existing row now has both full name and the new first name / last name columns populated. You are, on paper, ready to flip reads over to the new columns and be done.

Stop. You have proven the new shape holds yesterday's data correctly. You have not proven it holds today's data correctly, because nothing is writing to it yet under real production conditions: concurrent requests, weird unicode names, half finished transactions, retried requests, the client library someone forgot updates a stale cache. The backfill was a one time, controlled, batch process. Production write traffic is none of those things.

Dual write and dual read is the phase where you stop trusting your migration in theory and start proving it in practice, with the old path still fully in charge, so a bug in the new path costs you nothing. You write to both shapes on every request. You read from the old shape (still the source of truth) but also read from the new shape in the shadows, compare the two, and log every disagreement. Only when the diffs go quiet do you trust the new path enough to let it answer for real.

This is the most emotionally uncomfortable rung in the ladder, because it means shipping code that appears to do nothing, extra writes nobody asked for, extra reads nobody uses, extra CPU and I/O spent proving a negative. Teams under deadline pressure skip it constantly. It is also the rung that catches the bugs that would otherwise surface as corrupted customer data three weeks after cutover, when nobody remembers this migration was even in flight.

What's actually happening.

Three overlapping techniques, often used together, sometimes staged separately:

Dual write. Every write operation (create, update, delete) that touches the entity is modified to write to both the old shape and the new shape, in the same logical operation. The old shape remains authoritative, if the new shape write fails, you either roll back the whole operation or you log and continue (a choice with real consequences, covered in Pitfalls). The application code, for this window, is deliberately doing double the write work.

Shadow read (or dual read with compare). On read paths, you keep serving the response from the old shape, nothing about what the user sees changes. But behind that response, you also read from the new shape, compare the two results field by field, and emit a metric or log line when they disagree. The user never sees the new shape result. It's a shadow: present, measured, invisible.

Reconciliation. Dual writes will drift. A write to the old shape can succeed while the paired write to the new shape fails (network blip, contention, a bug). A backfill job can miss rows created in a race with the backfill's own read (Tier 6 covered the checkpointing; this is the residual gap dual write closes on the going forward side, not the historical side). A periodic reconciliation job, same batch/idempotent shape as the backfill, walks recent rows, compares old vs. new, and repairs the new shape to match the old (never the other way, while old is still authoritative).

The point of running all three together for a real window of time, days, sometimes weeks, proportional to how much you distrust your own new path code, is that dual write alone tells you "did the write path work," and shadow read alone tells you "does existing data agree," but only running both concurrently against live traffic tells you the thing you actually need to know: does the new shape, kept live by the new write path, agree with the old shape under real production conditions, continuously, with no human curating the traffic.

Caption: the user's response always comes from the old shape, the new shape is written and read only to be checked against it, never to be trusted yet.

The reason this is a distinct rung from expand (Tier 5) and backfill (Tier 6), and not just "the rest of the migration," is that it's the only phase where you are running two live, independently evolving copies of the truth and actively measuring their divergence rather than assuming convergence. Expand and backfill get you to a plausible starting position. Dual write/dual read is where you earn the right to believe it.

The workflow (copy this).
Confirm expand and backfill are done and stable. New columns/tables exist, historical data is backfilled and reconciled once. Don't start dual write on top of an in flight backfill, you'll be diffing against a moving target.
Instrument dual write on every write path first, deployed alone. Find every code path that creates, updates, or deletes the entity (this is often more paths than people expect, admin tools, batch jobs, event consumers, not just the main API). Add the write to the new shape alongside the existing write to the old shape. Deploy this by itself and watch write side error rates before adding anything else.
Decide and implement the failure policy for the shadow write. If the new shape write fails, does the whole operation fail (strict dual write, keeps shapes provably in sync but couples your new code's reliability to your live write path) or does it log and continue (keeps the old path bulletproof but requires reconciliation to catch drift)? Write this down explicitly, don't let it be an accident of exception handling style. Most teams choose log and continue plus reconciliation, because coupling a proven write path's success to unproven new code is exactly the risk you're trying to avoid at this stage.
Add shadow read with comparison, off the hot path. Read from the new shape asynchronously (fire and forget, or on a sampled percentage of traffic if the entity is high volume) and diff it against what was actually served from the old shape. Never let the shadow read add latency or fail the request, wrap it so its own errors can't touch the response.
Emit a diff signal you can actually watch. A counter of mismatches by field, a sampled log of the actual mismatched records, or both. You need this to be boring to check daily, not an archaeology exercise.
Run it and watch, don't just deploy and forget. Set an explicit bar for what "clean" means before you move on, e.g., zero mismatches over N days of full production traffic, or mismatches below some rate you've explicitly decided is acceptable and explained (timing window mismatches on fast changing rows are common and often fine; content mismatches are not).
Run reconciliation on a schedule during the whole window. Same idempotent, batched, checkpointed shape as the Tier 6 backfill job, because it is a backfill job, just a recurring one scoped to "rows touched since last run." Every mismatch it finds and fixes is also a data point: what's causing them?
Investigate every non trivial mismatch category before moving to cutover. Don't wave off unmatched diffs as noise. Each category is either a bug in your dual write code, a bug in your comparison logic, or, the one that surprises people, a bug in the old system you're about to make official by copying it forward. Any of the three needs a decision, not a shrug.
Exit condition: the diff rate has been at your accepted bar for your whole agreed observation window, under real traffic, with reconciliation closing the small residual gap continuously. That's your green light for Tier 8 (flagged cutover), not before.

Caption: the client's outcome is decided entirely by the old shape, every branch involving the new shape only feeds logging, metrics, or repair, never the response.

Produce the artifact.

Ship the dual write/shadow read/reconciliation code for the zero downtime column rename you're carrying through this guide: users.full name (old) being replaced by users.first name + users.last name (new, already expanded and backfilled per Tiers 5 6).

Dual write, wrapped around the existing write path:

Shadow read, off the hot path of a normal read:

Reconciliation job, run on a schedule against recently touched rows:

The three snippets are deliberately small and unglamorous, that's the point. The value isn't in clever code; it's in running this exact shape against real traffic long enough for shadowread.mismatch and reconcile.repaired to tell you the truth about your migration before you bet the user facing response on it.

Pitfalls.
Letting the shadow read affect the response, even accidentally. If a shadow read exception isn't fully swallowed, or a shadow read call isn't truly non blocking, you've turned a safety mechanism into a new failure mode for real traffic. Test the failure path of your shadow read, not just its happy path.
Choosing strict dual write (fail the whole operation if the new write fails) without meaning to. This silently makes your unproven new code a dependency of your proven old code's uptime. It's sometimes the right call for entities where drift is unacceptable even briefly, but it should be a decision, not a default from wrapping both writes in one try block.
Diffing at the wrong granularity. Comparing whole objects when only one field matters (or vice versa) either drowns you in noise from irrelevant fields or hides a real bug behind a passing aggregate check. Diff at the field level that actually maps to the migration.
Treating "no mismatches logged" as proof when the shadow read code path is barely exercised. If shadow read is sampled at 1% of traffic, or gated behind a flag nobody enabled in the environment that matters, silence isn't validation, it's absence of measurement. Check your own instrumentation's coverage before trusting its quiet.
Skipping reconciliation because dual write "should" keep things in sync. Dual write reduces drift; it does not eliminate it. Partial failures, retries that only retry one side, and bugs in the new write code path all create drift that only a recurring reconciliation job catches and fixes.
Running this phase for a fixed calendar time instead of until a real bar is met. "We'll dual write for a week" is not a validation criterion, it's a calendar. Decide what "clean" means (Step 6 above) before you start the clock, or you'll cut over on vibes.
Forgetting a write path. Admin panels, internal scripts, batch jobs, and event consumers that mutate the entity are exactly as capable of writing only the old shape as the main API is, and exactly as capable of quietly breaking your dual write guarantee if missed.
Common misconception: "Dual write means the new shape is now correct, so I can read from it whenever I want." No, dual write only means new writes, from this point forward, attempt to reach both shapes. It says nothing about correctness under failure, nothing about the historical data (that's the backfill's job), and nothing about whether your dual write code itself has bugs. Shadow read and reconciliation exist precisely because dual write's promise and dual write's reality are two different things until you've measured the gap.

Terms used.
Dual write, writing every change to both the old and new data shapes during the transition window, with the old shape remaining authoritative.
Shadow read, reading from the new shape in parallel with the authoritative read, purely to compare and measure, never to answer the actual request.
Diff / mismatch, a detected disagreement between what the old shape says and what the new shape says for the same logical data.
Reconciliation, a recurring, idempotent job that finds and repairs drift between the two shapes, keeping the new shape converging toward the old while old is still source of truth.
Source of truth, whichever shape's data is actually used to answer real requests and is trusted if the two disagree; during this phase, always the old shape.
Log and continue, a failure policy where a failed shadow/new shape write is recorded but does not block or roll back the authoritative operation.
Drift, the accumulated set of small disagreements between old and new shapes caused by partial failures, races, or bugs, rather than a single catastrophic divergence.

Going deeper.
Look at how your database or ORM exposes transactional guarantees across two tables/columns in the same transaction versus two entirely different data stores, dual write across a single database is a very different reliability problem than dual write across, say, Postgres and a search index or cache. The workflow above assumes same database dual write, which is the easy case; cross store dual write needs its own consistency strategy (often an outbox pattern) that this rung only gestures at.
Read about the "outbox pattern" if your dual write target is a different system than your primary database (e.g., dual writing to a new service, not just new columns), it turns "write to two places and hope" into "write to one place transactionally, then reliably propagate," which sidesteps a lot of what this lesson's log and continue policy has to work around.
Practice writing a diff function that reports which fields mismatched, not just that a mismatch occurred, the difference matters enormously when you're triaging real production diffs at 2am and need to know if it's a formatting bug or a real data problem.

Check yourself.

Answers
Why is shadow read valuable even after dual write has been running cleanly for a while? Because dual write only proves new writes are attempted on both shapes going forward, it says nothing about whether older backfilled data, or data affected by races/partial failures, actually matches. Shadow read continuously checks the readable result, catching drift dual write's write time success/failure logging can't see.
You choose log and continue for a failed new shape write. What mechanism is now doing the work of eventually making the new shape correct? The reconciliation job, it's the only thing that will find and repair that specific gap, since log and continue by design lets the operation succeed without the new shape being updated.
A shadow read comparison throws an exception on some requests. What's the correct behavior, and why? Swallow the exception entirely and never let it affect the real response, the shadow read exists to measure the new path safely, and any leakage into the response path defeats the entire safety purpose of running it in shadow in the first place.
Your reconciliation job and your backfill job (Tier 6) look almost identical in code shape. What's actually different about what they're doing? The backfill runs once over historical data that predates the new write path; reconciliation runs repeatedly over recently touched rows to catch ongoing drift introduced by dual write's imperfections (partial failures, races) after the write path has gone live.
What's the exit criterion for this phase, and why isn't "we dual wrote for two weeks" sufficient on its own? The exit criterion is diff/mismatch rate at or below an explicitly agreed bar, sustained over a real observation window under full production traffic, with reconciliation actively closing residual gaps. A fixed time period alone says nothing about whether the new path is actually correct, it only says time passed; you need the measurement to have stayed clean, not just the clock.

TL;DR.
Dual write: every write goes to both old (authoritative) and new (shadow) shapes; decide explicitly whether new shape failure blocks the operation (strict) or just gets logged (log and continue + reconciliation).
Shadow read: read from the new shape in parallel with the real read, compare, log mismatches, but never let it affect the response or add latency/failure risk to the request.
Reconciliation: a recurring, idempotent, batched job (same shape as the Tier 6 backfill) that finds and repairs drift between old and new shapes on an ongoing basis.
The user always gets the answer from the old shape during this entire phase, the new shape is being proven, not yet trusted.
Diff at the field level that maps to your actual migration; whole object diffs hide or manufacture noise.
Don't forget non obvious write paths: admin tools, batch jobs, event consumers, anything that mutates the entity needs the dual write too.
Investigate every non trivial mismatch category, it's a bug in your new code, a bug in your comparison, or a bug in the old system you're about to make official.
Set an explicit, measured exit bar (mismatch rate over an observation window) before you start the clock, calendar time alone isn't validation.
This phase's entire payoff is catching correctness bugs while they're still free to fix, before Tier 8's cutover makes the new shape's correctness everyone's problem.


Part 12. Flagged Cutover And Rollback.

Flagged Cutover and the Rollback Plan.
The switch that flips read and write traffic from old to new isn't a deploy, it's a decision, and it needs to be reversible in seconds, not minutes.

Tier: 8/10 Flagged Cutover & Rollback Lesson handle:

Intuition.

Every migration you've built so far in this ladder, expand, backfill, dual write, dual read, has been about making the new path exist and prove itself safely, all while the old path stays authoritative. Nothing has actually changed yet. Every real user request has still been served, start to finish, by the same code that served it last month.

Cutover is the moment that changes. It's the switch from "the new path is being validated in the shadows" to "the new path is what actually answers the phone." And the whole discipline of this lesson comes from one observation: that switch is a decision, not a deployment.

Deployments are gradual, staged, and forgiving, they roll out over minutes, they can be paused mid rollout, and reverting means shipping another build. Decisions about which system is authoritative need to be different: instant, cheap to reverse, and disconnected from your CI/CD pipeline entirely. If flipping from old to new requires a code deploy, and flipping back also requires a code deploy, you've built a cutover that takes 15 30 minutes to undo at 2am while customers are seeing wrong data. That's not a rollback plan, that's a second incident.

The fix is old and boring: put the decision behind a feature flag. A flag flip is a config change, not a deploy, it propagates in seconds, and reverting it is the identical action as applying it. Everything else in this lesson, abort criteria, the point of no return, staged rollout percentages, exists to make that one flag flip a decision you can make calmly, with a plan, instead of a decision you're forced into during an outage.

What's actually happening.

By the time you reach cutover, you've already done the hard, slow work: the schema (or API, or event) has been expanded, the backfill has caught the data up, and, if you followed the dual write/dual read lesson, you've been shadow writing to the new shape and diffing shadow reads against the old ones for some observation window. You have evidence the new path produces the same answers as the old one.

Cutover asks a narrower question than "does the new path work?" It asks: who is authoritative, right now, for this read (or this write)? That's it. Everything about how the new path behaves was decided earlier. Cutover is purely a routing decision, and routing decisions should be the cheapest, fastest, most reversible action in your entire system.

That's why it belongs behind a flag rather than a deploy flag baked into a binary. A flag read from a config service or flag management system can be flipped by a human or an automated rollback trigger, and every server in your fleet picks up the new value within your flag system's propagation window, typically seconds, not the minutes a rolling deploy takes. Compare that to encoding "use new path" as a compile time constant or an environment variable baked into the container image: reverting means a new build, a new deploy, and living with the old behavior for the full rollout duration while it happens.

There's a second thing happening at cutover that's easy to under think: the flag doesn't have to be all or nothing. You can gate by percentage of traffic, by user cohort, by tenant, by region, anything your flagging system supports as a targeting rule. This is what turns cutover from a single terrifying leap into a staged rollout with the same reversibility guarantee at every stage. 1% of traffic on the new path for an hour, then 10%, then 50%, then 100%, each step is a flag change, each step is instantly revertible, and each step gives you a wider or narrower blast radius to watch.

The other half of this lesson is the part teams skip because it's uncomfortable to write down in advance: what makes you flip it back, and where does flipping back stop being an option?

Abort criteria have to be pre agreed, not improvised.

The single most common cutover failure isn't a bad flag system, it's a team standing in an incident channel at 2am arguing about whether the error rate bump they're seeing is "real" or "just noise" while customers wait. That argument needs to happen before cutover, on a whiteboard, with cold blood, not during the cutover with warm data streaming in and everyone's judgment compressed by adrenaline.

Pre agreed abort criteria are numeric, specific, and boring on purpose:
Error rate on the affected endpoint exceeds baseline + X% for Y minutes.
p99 latency exceeds a fixed threshold.
A specific downstream consumer reports elevated failure rates.
The shadow diff mismatch rate (if you're still running dual read verification during rollout) exceeds a tolerance you set in the dual write/dual read lesson.
A support/on call escalation tagged to this migration crosses a count threshold.

The criteria should be dull enough that a bored on call engineer at hour 40 of a rollout can look at a dashboard and know, without deliberation, whether to flip the flag back. If your abort criteria require judgment calls, they're not abort criteria, they're vibes, and vibes don't hold up during an incident.

The point of no return is a real thing, and you have to know where it is.

Here's the part of this lesson that trips people up: not every cutover stays reversible forever. The flag flip itself is always cheap. What can stop being cheap is everything downstream of the flip that starts depending on the new state being true.

Concretely: once you cut writes over to the new path, every write since that moment exists only in the new shape (unless you're still dual writing, see below). If you then flip the flag back to "read from old," those new shape only writes are invisible to old path readers. You haven't reverted, you've silently started dropping data from view. The point of no return isn't the flag flip, it's the moment you stop dual writing to the old shape, because that's the moment the old shape stops being a complete, current record of the truth.

This gives you a concrete ordering rule: keep dual writing to the old shape for longer than you keep reading from the new shape as unproven. Read cutover, flipping which shape serves reads, is cheap and instantly reversible as long as writes are still landing in both places. Write cutover, stopping writes to the old shape, is the actual point of no return, and it should happen later, only after read cutover has been at 100% long enough that you trust the new shape completely.

Put another way, there are two flags, not one, and they don't flip at the same time:
Read flag: which shape do queries consult? Flip early, flip often, flip back freely, no data loss risk because both shapes are still being kept in sync.
Write flag (really: "stop dual writing to old"): when do you stop maintaining the old shape? Flip once, flip last, and only after you've built enough confidence that the new shape is trustworthy that you're comfortable never being able to cheaply revert past this point.

If you only track one flag, you'll conflate "swap what serves reads" (cheap) with "stop maintaining the old shape" (expensive to undo), and you'll end up either aborting a rollback plan you thought you had, or holding onto expensive dual write infrastructure forever because you're scared to flip a flag whose blast radius you never separated out.

The read flag is a light switch you can flip all rollback long; the write flag is a one way door you only walk through once reads have proven themselves.

Staged rollout is what buys you the confidence to walk through that door.

Between "flip to 1%" and "flip to 100%" there's a rollout curve, and how fast you climb it should be proportional to how much you trust your own evidence. If your dual read shadow diffs came back clean over a long observation window, you can move through 1% becomes 10% becomes 50% becomes 100% quickly, hours, maybe a day. If your evidence is thinner, or the blast radius of being wrong is large (billing, medical records, anything with legal exposure), slow down and hold each stage longer.

The stages aren't just about limiting blast radius while ramping, they're also your last, cheapest opportunity to catch problems your synthetic shadow diffing missed. Real production traffic, real edge case inputs, real concurrent load patterns will surface things a diff job comparing sampled reads never will. Treat each percentage bump as a fresh hypothesis test, not a rubber stamp.

Every stage before the final one is cheaply reversible; only stopping the old shape writes crosses the point of no return.
Common misconception: "We have a feature flag, so we can roll back anytime." A flag only makes routing reversible. If the thing on the other side of the flag has already diverged from the thing you'd be routing back to, because you stopped dual writing, or because the old shape's data is now stale relative to the new shape's writes, flipping the flag back doesn't restore correctness, it just serves stale or incomplete data with confidence. Reversibility is a property of your data state, not just your flag state.

The workflow (copy this).
Confirm prerequisites are actually done. Backfill complete and verified, dual write live and healthy, dual read shadow diffs clean over an agreed observation window. Cutover is not the place to discover the backfill missed a batch.
Write the abort criteria down before touching the flag. Numeric thresholds, named owners, and where the dashboard lives. Get sign off from whoever owns the on call rotation that will be watching it.
Separate your read flag from your write ("stop dual write") decision explicitly. Name them differently in your flag system so nobody conflates flipping one with flipping the other.
Ramp the read flag in stages (e.g., 1% becomes 10% becomes 50% becomes 100%), holding each stage for a pre agreed soak period, watching abort criteria continuously, not just at the end of each stage.
At any breach, flip the read flag back immediately. No approval chain, no "let's just watch it a bit longer." The whole point of pre agreed criteria is that hitting them ends the debate.
Once 100% read traffic has soaked clean for the agreed period, hold a deliberate go/no go check before touching the write flag, this is the last moment rollback is cheap.
Stop dual writing to the old shape. This is the point of no return. Log the exact time it happened; it's the boundary after which the old shape is no longer a reliable fallback.
Only after the write flag is flipped and stable, schedule the old shape's removal, that's the contract cleanup step from the expand migrate contract shape (Rung 2), and it happens in a later, separate deploy, not as part of cutover itself.

Produce the artifact.

Write a cutover runbook for a concrete change, reuse the column rename scenario this whole guide builds toward (e.g., users.email being renamed to users.email address via a new column, with dual write/dual read already running). Include:
The two flags, named exactly as they'd appear in your flag system (e.g., and ), and one sentence each on what flipping them does and what flipping them back does.
A rollout stage table: percentage, soak duration, who's watching, and which dashboard/query proves health at that stage.
Abort criteria as a bulleted list of numeric thresholds, not "seems off," actual numbers (error rate delta, latency delta, diff mismatch rate) with the source of truth for each.
A one paragraph statement of where the point of no return is, named explicitly, and what becomes true once you cross it that wasn't true before.
A rollback statement for every stage before the point of no return, literally "if X happens at this stage, flip flag Y back to Z, expected recovery time: N seconds."

This runbook is the artifact a teammate should be able to execute during an incident without having to phone you first.

Pitfalls.
Baking the cutover decision into a code deploy instead of a flag. If reverting requires a new build, you've built a slow rollback into a fast moving incident.
One flag doing two jobs. Conflating "which shape serves reads" with "are we still writing to the old shape" means you can't cheaply revert the read decision once you've made the write decision, because you never separated them.
No pre agreed abort criteria, leaving the abort decision to be improvised under pressure by whoever's on call, with judgment degraded by stress and incomplete information.
Treating 100% rollout as the finish line and immediately tearing down the old write path in the same change, collapsing the soak period that's supposed to catch slow burning issues (nightly batch jobs, month end billing runs, quarterly reports) that don't show up in the first hour.
Forgetting the flag system itself is a dependency. If your flag service is unreachable, what does your code do, default to old, default to new, or fail the request? Decide this explicitly; a flag client that fails open into "use the unvalidated new path" during a flag service outage is its own incident.
Not logging exactly when the point of no return was crossed. Six weeks later, someone needs to know whether the old shape is trustworthy, and "sometime last month" isn't an answer.
Skipping the go/no go check between "100% soaked clean" and "stop dual write." These should never be the automatic next step in the same script, a human should deliberately decide to walk through the one way door.

Terms used.
Feature flag, a runtime configurable switch, decoupled from deployment, that changes system behavior without a code release.
Read flag / write flag, this lesson's working split: the read flag controls which shape serves queries (cheap, reversible); the write flag controls whether the old shape still receives writes (the point of no return once flipped off).
Abort criteria, pre agreed, numeric thresholds that trigger an automatic or mandated rollback, decided before rollout begins so the decision isn't made under incident pressure.
Soak period, the duration a rollout stage is held, under real traffic, before advancing to the next stage, giving slow to surface issues time to appear.
Point of no return, the step in a migration after which reverting is no longer cheap or complete, typically the moment you stop maintaining the old data shape.
Blast radius, how much of your system or user base is exposed to a change at a given rollout stage; percentage based flag rollout is the primary tool for controlling it.
Fail open / fail closed, what a system does when a dependency (like a flag service) is unreachable: fail open defaults to the more permissive or newer behavior, fail closed defaults to the safer, older, known good behavior.

Going deeper.
Compare this lesson's read/write flag split against your flag management tool's own targeting rule documentation (percentage rollout, user/cohort targeting, kill switches) to see which of these primitives it gives you natively versus which you'd build yourself.
Look into how your incident response tooling can wire abort criteria dashboards directly to automated flag flips, so a breach doesn't require a human to notice a graph and remember which flag to flip.
If you use a managed feature flag platform, read its documentation on flag evaluation availability guarantees, what happens to flag reads during that platform's own outages is exactly the "fail open vs fail closed" decision this lesson flags as a pitfall.

Check yourself.
Why does a feature flag make a better cutover mechanism than a code deploy, specifically for the rollback half of the equation?
What's the difference between the read flag and the write flag in this lesson's model, and why do they need to be separate flags rather than one?
Where exactly is the point of no return in a typical cutover, and why isn't it the initial flag flip itself?
Why do abort criteria need to be written down and numeric before rollout starts, rather than judged in the moment?
A team ramps read traffic to 100%, sees it stay clean for an hour, and immediately stops dual writing to the old shape that same afternoon. What's the risk in that sequence?

Answers
A deploy takes minutes to propagate and minutes to revert, because it goes through your build/release pipeline; a flag flip is a config change that propagates in seconds and reverting it is the identical, equally fast action as applying it. During an incident, that speed difference is the entire value.
The read flag controls which shape serves queries and is cheaply, instantly reversible as long as both shapes are still being kept in sync by dual writing. The write flag controls whether the old shape keeps receiving writes at all; once it's off, the old shape starts going stale and reverting the read flag no longer gives you correct, current data. They must be separate because one is reversible and one isn't, conflating them means you lose the ability to cheaply revert the moment you commit to the irreversible one.
The point of no return is when you stop dual writing to the old shape (the write flag flip), not when you first route reads to the new shape (the read flag flip). Reads can be flipped back freely as long as both shapes are current; once the old shape stops receiving writes, it's no longer a complete record, so flipping reads back would serve incomplete data rather than actually reverting anything.
Because in the moment judgment under incident pressure is unreliable, people underestimate severity, argue about whether a spike is "real," or wait too long hoping it resolves itself. Numeric, pre agreed thresholds turn "should we abort" from a debate into a lookup, which is what lets a bored, stressed, or junior on call engineer act correctly without needing to reach the original decision makers.
Stopping the soak period at one hour and immediately crossing the point of no return the same afternoon skips the chance for slow burning issues to surface, nightly jobs, end of day reconciliation, weekly or monthly batch processes that only touch this data on a longer cycle. If any of those reveal a problem after dual write has already stopped, there's no cheap way back to the old shape, because it's now stale.

TL;DR.
Cutover is a routing decision, not a deploy, it belongs behind a feature flag so flipping it back is as fast as flipping it forward.
Split the decision into two flags: a read flag (cheap, reversible, controls which shape serves queries) and a write flag (the point of no return, controls whether the old shape keeps getting writes).
Ramp the read flag in percentage stages (1% becomes 10% becomes 50% becomes 100%), holding each stage for a soak period, watching abort criteria continuously.
Abort criteria must be numeric and pre agreed before rollout starts, not judged live during an incident.
The point of no return is the moment you stop dual writing to the old shape, not the moment you first route reads to the new one.
Reversibility is a property of your data state, not just your flag state, a flag flip can't restore correctness once the old shape has gone stale.
Never let "100% rolled out" and "stop dual write" be the same automatic step, insert a deliberate go/no go check between them.
Old shape teardown (the contract phase) happens in a later, separate deploy, after the write flag has proven stable, not as part of cutover.


Part 13. Evolving Apis And Events.

Evolving APIs and Events for Clients You Don't Control.
The parallel change discipline still applies once "the other version" is a mobile app on someone's phone you cannot force to update.

Tier: 9/10 API & Event Evolution Lesson handle:

Intuition.

Every lesson so far has assumed you control both ends of the coexistence window. You deploy the old service, you deploy the new service, you deploy the migration job, all of it is your fleet, on your schedule, and the overlap lasts minutes to hours. You are the only author of both the old code and the new code.

APIs and events break that assumption. The "old version" of your API contract might be a native iOS app that a user installed eighteen months ago and never updated, sitting in an airplane mode drawer, about to come back online and hit your endpoint expecting a field that used to be a string. The "old version" of your event schema might be a partner company's batch job that reads your Kafka topic once a night and has a change review process measured in quarters. You cannot roll them forward. You cannot roll them back. You cannot even see most of them running.

This lesson takes everything from expand contract, tolerant reading, and compatible vs breaking changes (Rungs 2 3) and asks: what happens when "contract" is a step you may never get to take, because some consumer is still, and will always be, on the old shape?

What's actually happening.

Internally, a coexistence window is a choice, you pick how long old and new code run together, and you end it. With external clients, the coexistence window is involuntary and often has no end date you control. This changes three things:

1. Versioning becomes a first class contract, not an implementation detail. Internally you can often get away with "the new field is additive, everyone reads it eventually." Externally, you need an explicit mechanism, a version in the URL path, a version header, a schema registry with compatibility rules, because you need to know, precisely, which shape any given caller expects, and you need that caller to be able to declare it.

2. The blast radius of a breaking change is unbounded and unrecoverable. An internal service that breaks during a bad deploy gets fixed by rolling back the deploy. A mobile app that shipped a breaking assumption about your API gets fixed by every single user updating the app, which, for a meaningful fraction of users, never fully happens. Some percentage of your traffic will always be running a version from a year ago. Plan for that population as permanent, not transient.

3. Deploy ordering has a dependency direction you must reason about explicitly. For your own services, you choose the order new code and new schema roll out. For a public API, producers of requests (clients) and consumers of responses (your servers) update independently, and only one direction is under your control. The rule becomes: your server must always be able to serve the oldest client version you still support, and must always be able to accept a request from it. New client capabilities are opt in, signaled by version, never assumed.

The same logic applies in the other direction for events: if you publish events that other teams or companies consume, you are the client you can't force upgrade problem from their point of view. Anyone downstream of your event stream who hasn't adopted schema evolution discipline will break the moment you add a field they don't expect, if their deserializer is strict. So the "tolerant reader" principle isn't just something you hope your consumers practice, for events crossing an organizational boundary, you often have to assume they don't, and be more conservative than the raw rules of additive safety allow.

Both client generations must keep working against every future server deploy, there is no cutover date for.
Common misconception: "We'll deprecate after everyone's had six months to migrate." Deprecation notices work for B2B partners with a support contact and an SLA. They do not work for a consumer mobile app, where "everyone migrates" means "everyone who opens the app store, has auto update on, has enough phone storage, and hasn't uninstalled." A meaningful tail of traffic can persist for years. Budget for permanent multi version support, or force the upgrade through an explicit, user visible "please update" gate, don't assume attrition alone will retire the old contract.

The workflow (copy this).

This is expand contract (Rung 2) applied to a boundary you don't fully control, with the "contract" step now conditional rather than scheduled.
Classify the change as additive safe or breaking (Rung 3 rules apply unchanged): new optional field, new endpoint, new event type = additive safe. Renamed field, removed field, changed type, changed required ness, changed enum semantics = breaking.
If additive safe, ship it without a version bump, old clients ignore fields they don't know about (if they were built correctly; see Pitfalls), new clients use them when ready. No coordination needed. This is the cheap, common case and should be most of your changes.
If breaking, decide the versioning mechanism up front, before writing code:
URL path version, most explicit, easiest to route and monitor separately, but means running parallel endpoint logic.
Header/media type version, cleaner URLs, harder for clients to get right, harder to spot in logs.
Field level versioning inside a stable envelope ( in the payload), common for events, lets a single consumer handle multiple schema generations in one code path.

Pick one scheme per surface (REST API, event stream, webhook payloads) and use it consistently, don't mix strategies across endpoints.
Ship the new version alongside the old, never replace in place. The new version is purely additive at the routing layer even though it's breaking at the payload layer. Old clients keep hitting the old version, unaffected.
Give both versions a real, tested implementation, not one real path and one thin shim. Early on, a translation shim (v1 handler calls v2 logic and reshapes the response) is usually right, so you have one source of truth internally. Watch it, though: the shim itself needs tests, and if v1 traffic represents meaningfully different semantics (not just a field rename), a shim can quietly rot into the buggiest code in the service, precisely because everyone assumes it's "just a passthrough."
Publish the contract change. For a public/partner API: changelog, migration guide, a support channel. For an internal event stream consumed by other teams: an announcement with a concrete deadline for the event side, and confirmation from each consuming team before you touch anything they depend on. Events are especially dangerous here because there's often no synchronous error to signal a broken consumer, a bad deserialization can fail silently into a dead letter queue nobody watches.
Instrument version usage before you plan any retirement. You cannot know if it's safe to drop support until you can see, in production metrics, what fraction of live traffic is still using it and, critically, who (which client IDs, which app versions, which partner integrations). "Deprecate and hope" is not a plan; "deprecate and watch the dashboard" is.
Retire the old version only when usage is at your accepted floor, or when you force the issue. For consumer apps this usually means: (a) a hard minimum supported app version gate that shows an "please update" wall in the client itself, deployed well before the server side removal, or (b) accepting that some traffic never migrates and building a permanent compatibility shim instead of a deadline. For B2B partners it means a contractual sunset date, agreed with the partner, with the API returning a clear deprecation warning (header or error code) in the run up.
Only after usage is at zero (or you've accepted the permanent shim outcome) do you remove the old code path, this is the "contract" step, and for external contracts it may simply never come.

Breaking changes fork into a parallel version; retirement depends on usage data you cannot skip, not on a calendar date.

Produce the artifact.

You're adding a field to an order object and, separately, renaming a field the mobile app already depends on, a good pair because one is the easy case and one is the hard case.

Additive case, adding estimated delivery date to the order response:

No version bump. Ship it. Old clients built with a tolerant parser (ignore unknown JSON keys, the default for almost every JSON library) don't notice. Clients that hand rolled strict parsing and blow up on unknown fields were already broken by design (see Pitfalls), this is exactly the failure Rung 3's "tolerant reader" principle exists to prevent, and it's now visible at the worst possible layer: a client you can't patch.

Breaking case, renaming total to total amount and changing it from a string to a number, because that's actually two breaking changes stacked (a rename and a type change) and it's worth seeing them separated:

Server side, resist the urge to duplicate business logic, compute once, shape twice:

Then instrument: log the version on every request ( / as a metric tag), and build a dashboard slicing that by client ID or user agent. That dashboard is the artifact that actually tells you when, or whether, you get to delete handle v1 orders.

For an event example, the same shape applies with schema version inside the envelope instead of a URL:

A consumer reading this topic should switch on schema version and never assume v1 stops arriving the day v2 starts, both can be produced during the transition, and if any downstream consumer hasn't confirmed migration, v1 keeps being produced indefinitely.

Pitfalls.
Assuming JSON parsers are tolerant by default everywhere. Most are, but some client codegen tools (strict OpenAPI generated clients, some strongly typed mobile SDKs) fail deserialization on unrecognized fields unless explicitly configured not to. If you publish an OpenAPI/schema spec that clients codegen from, mark it clearly and test against a generated client, not just curl.
Treating a "breaking change behind a version bump" as automatically safe. Bumping the version doesn't make the change safe, it makes the blast radius contained. You still need every consumer to actually move, and moving is not automatic. A version bump without a migration and monitoring plan just creates a permanent fork you forgot you created.
No visibility into who's calling which version. If you can't answer "which client IDs are still on," you can't safely retire it and you can't reason about the fix if it breaks. Version tagged metrics from day one of a versioned API are not optional.
Silent event consumer failures. A REST client calling a broken endpoint gets a 4xx/5xx it can act on. An event consumer with a strict deserializer often just drops the message into a dead letter queue, or worse, crashes a consumer process that quietly stops advancing its offset. Test what happens to every known consumer before publishing a new event shape, not just what your producer emits.
Deploying the API/event producer change before downstream consumers can handle it, when you don't control the consumer's deploy. Internally you control ordering (expand ships before code that depends on it). Externally, for events flowing into systems you own from a partner you don't control, you're on the receiving end of this same problem, build your consumers as tolerant readers by default, because you can't ask the partner to slow down for you.
Treating "most users update within weeks" as "we can retire the old path." Distributions have long tails. The last 1 5% of mobile users on an old app version can persist for years, especially on enterprise managed devices, older OS versions the app store won't auto update on, or users who've simply disabled auto update. Decide explicitly whether you'll force upgrade (with a hard version gate in app) or support the old contract indefinitely, "wait for the tail to disappear" is usually wishful thinking, not a plan.
Mixing versioning schemes across a single API surface. Path versioning some endpoints and header versioning others turns every client integration and every internal debugging session into a lookup exercise. Pick one mechanism per surface and hold the line.

Terms used.
Additive safe change, a contract change existing consumers can ignore without breaking (new optional field, new endpoint, new event type). Covered fully in Rung 3.
Breaking change, a contract change that invalidates an existing consumer's assumptions (rename, remove, retype, change required ness). Covered fully in Rung 3.
Tolerant reader, a client or consumer built to ignore fields/events it doesn't recognize rather than fail. The load bearing assumption this whole lesson depends on holding true for every consumer you don't control.
Version gate, an in app mechanism that blocks use (or shows an update prompt) below a minimum supported client version, the main lever you have to force an unresponsive consumer population to move.
Schema registry, a service (e.g., for Avro/Protobuf event schemas) that enforces compatibility rules (backward/forward compatible) on every schema change before it's allowed to publish.
Dead letter queue (DLQ), where messages a consumer failed to process land instead of being dropped or crashing the consumer; a common silent symptom of an event schema break.
Deprecation window, the published, communicated period between "new version available" and "old version support ends," with an explicit sunset date for contracts where you can enforce one (B2B partners), often absent or unenforceable for public consumer clients.

Going deeper.
Read your API framework's or gateway's documentation on content negotiation and versioning strategy (path vs. header vs. media type) before picking one, the tradeoffs are well documented and it's not worth relitigating from scratch.
If you publish events via Kafka, Protobuf, or Avro, look into your ecosystem's schema registry and its compatibility modes (backward, forward, full), they let you enforce the additive safe rule at publish time instead of relying on discipline.
Look at how major public APIs you use as a client (payment processors, cloud providers) structure their versioning and deprecation policy, reading a mature real world deprecation notice, with its stated sunset dates and migration guides, is one of the fastest ways to internalize what a well run version lifecycle looks like from the outside.

Check yourself.
Why can't you treat a public mobile app as "just another node in a rolling deploy" the way you would an internal service?
You add a new optional field to an API response. Do you need a version bump? Why or why not?
You need to rename a field in an event schema. What's the parallel change shape for that, and what's the one step (present in the internal Rung 2 workflow) that may never actually happen here?
What's the practical difference between "deprecating" an endpoint for a B2B partner versus for a consumer mobile app, and why does that difference change your retirement plan?
Why is a strict/failing deserializer on an event consumer more dangerous than a strict parser on a synchronous API client?

Answers
A rolling deploy is entirely under your control, you choose the pace, you can pause or roll back, and the overlap window closes on your schedule. A mobile app is installed on a device you don't control, updates at a pace set by app stores, user settings, and user behavior, and some fraction may never update at all, so the "old version" population isn't transient, it's effectively permanent.
No. A new optional field is additive safe, existing clients built with tolerant parsing ignore fields they don't recognize, so nothing breaks and there's no coordination cost. Version bumps are for breaking changes, not additive ones.
Classify it as breaking, ship the new schema as a new schema version (or equivalent) alongside the old one, both produced during the transition, notify and confirm with every known consumer, instrument who's still consuming the old version, and only remove the old shape once usage is at an accepted floor. The step that may never happen is the final "contract" / removal step, for external consumers you don't control, you may end up supporting the old shape indefinitely instead of ever deleting it.
A B2B partner has a support contact and can agree to a contractual sunset date, so deprecation is a scheduled, enforceable event. A consumer mobile app has no such contact, deprecation depends on an unpredictable, often incomplete update rate, so you either force it with an in app version gate or accept permanent dual support; "wait it out" isn't a real plan for consumer clients the way it can be for partners.
A synchronous API call that fails gives the caller an immediate, visible error it can act on. An event consumer with a strict deserializer often fails silently, the message lands in a dead letter queue or the consumer process stalls without advancing its offset, so the break can go unnoticed for a long time, especially if nobody is actively monitoring the DLQ.

TL;DR.
The parallel change discipline (expand becomes migrate becomes contract) still applies to APIs and events, but for external clients you don't control, "contract" (removing the old shape) is conditional, not scheduled.
Additive safe changes (new optional fields, endpoints, event types) ship without a version bump, tolerant readers absorb them for free.
Breaking changes require an explicit versioning mechanism (path, header, or schema version), chosen consistently per surface, with the old and new versions both fully implemented and both running indefinitely until retirement is safe.
You cannot safely retire an old version without instrumentation showing who's still using it, build that visibility in from day one of any versioned contract.
For consumer apps, "wait for everyone to update" is not a retirement plan, force it with an in app version gate, or accept permanent dual support.
For B2B partners, deprecation can be a scheduled, contractual sunset date because there's a human on the other end to agree to it.
Events fail silently more often than APIs do, a broken consumer schema often means a dead letter queue nobody's watching, not a visible error.
If you consume events or APIs from a partner you don't control, you're the "old client" from their perspective, build your own consumers as tolerant readers for the same reason you ask others to.


Part 14. Orchestrating Multi Surface Change.

The Architect: Orchestrating a Full Multi Surface Parallel Change.
Renaming one column touches schema, API, events, and clients you don't control, the discipline is the same everywhere, but the sequencing across surfaces is where it actually gets hard.

Tier: 10/10 The Architect Lesson handle:

Intuition.

Every lesson so far has handed you one tool: expand migrate contract as a shape, additive vs breaking as a classifier, rolling/blue green/canary as delivery mechanics, batched backfills as a data technique, dual write/dual read as a proof technique, flagged cutover as a reversibility technique, tolerant API/event evolution as a contract technique. Each one, in isolation, is almost mechanical once you've seen it.

A real change is never one of these. It's all of them, at once, layered on top of each other, with dependencies running in every direction. Rename a database column and you've also got to rename it in your API responses (or not, maybe you keep the API name stable and only the storage name changes), in the events you emit, in the internal service to service contracts, and in the minds of the six other teams whose code reads that field. The database doesn't care what order you touch things in. The people and processes writing to the database, reading from your API, and consuming your events absolutely do.

This lesson is about being the architect of the whole thing, drawing the dependency graph across surfaces, sequencing deploys so nothing observes a state it can't handle, and knowing the one thing every other lesson in this guide dances around: sometimes the honest, professional answer is a maintenance window, not a parallel change. The skill isn't "never take downtime." It's knowing the true cost of avoiding it, and choosing deliberately.

What's actually happening.

Think about what a "simple" column rename actually requires once you refuse to treat any surface as free to break:
Schema: the database column itself, indexes and constraints referencing it, foreign keys, materialized views, stored procedures, anything downstream of the physical name.
API: whatever field name your REST/GraphQL/RPC layer exposes. It may already differ from the column name (good, decoupling helps you here) or may be a straight pass through (bad, now the rename leaks outward).
Events: anything you've published to a queue or stream with the old field name baked into the payload schema, plus every consumer's deserialization code, plus any event replay/reprocessing that reads historical messages written under the old schema.
Internal services: other teams' code that queries your database directly (a smell, but common in older systems), or calls your internal RPCs.
External / un upgradeable clients: mobile apps in app store review queues, third party integrations, customer webhooks, browser tabs that loaded your SPA six hours ago and haven't refreshed. You cannot force these to deploy on your schedule, sometimes ever.

Each of these has its own coexistence window (Lesson 1) and its own compatible change rules (Lesson 3). The architect's job is to find the union of all those constraints and produce one sequence that never violates any of them simultaneously.

The key realization: these surfaces aren't independent, they're a dependency graph, and the graph has a specific, teachable shape.

Takeaway: schema leads, clients lag, the contract step waits for the slowest surface, not the fastest.

Notice the shape: schema expand always comes first (Lesson 5, you can't dual write to a column that doesn't exist yet). Contract always comes last, and it doesn't happen when your deploy finishes, it happens when the last dependent surface has moved off the old shape. If a mobile client only upgrades when users open the app, and 3% of your install base hasn't opened it in four months, your contract step is blocked for four months, or you accept that those 3% break, or you keep a compatibility shim indefinitely. That's not a bug in the plan, that's the plan correctly reporting a real constraint.

This is also where the "maintenance window" honesty check belongs. Parallel change costs real things: engineering time to build the expand/contract scaffolding, calendar time to wait out backfills and client tails, and the operational risk of running two code paths simultaneously for weeks. If the system in question is a batch reporting pipeline with five known internal consumers, all on your own deploy schedule, an announced 20 minute maintenance window on a Sunday is cheaper and lower risk than a three week parallel change campaign. The bias in this whole guide toward zero downtime technique should not be mistaken for a rule that says downtime is always wrong. It's a rule that says: know what it costs, and choose deliberately instead of defaulting into either extreme.
Common misconception: "We did expand contract, so it's zero downtime", but if the contract step ships before every consumer (including that one internal cron job nobody remembers writing three years ago) has moved off the old shape, you've just scheduled the outage for later instead of preventing it. The parallel change discipline only protects you for the surfaces you actually inventoried.

The workflow (copy this).

This is the meta workflow, it composes the workflows from every earlier lesson rather than replacing them.

1. Inventory every surface that touches the thing you're changing.
Not just "the database and the API." Grep for the column name across the codebase, search event schemas, check API documentation/OpenAPI specs, ask other teams, check for direct DB access from other services, and check what external integrations or webhooks reference this field. This step is where most real incidents originate, a consumer nobody inventoried.

2. For each surface, classify: internal (you control the deploy schedule) or external (you don't).
Internal surfaces (your own services) can be forced through a deploy sequence on a timeline you set. External surfaces (mobile apps, third party integrations, customer owned code calling your API) set the pace, you wait for them, or you version/deprecate formally with a published sunset date.

3. Draw the dependency graph and find the true critical path.
Schema expand is always the root. Contract is always the leaf. Everything else, dual write, API field addition, event field addition, consumer updates, sits in between, and some of these can happen in parallel with each other (API field addition and event field addition don't block each other) while others are strictly sequential (you can't dual write before the column exists).

4. Decide, explicitly, whether this qualifies for a maintenance window instead.
Ask: how many consumers, are they all internal, can they all deploy on your schedule, what's the actual cost (in engineering time and calendar time) of the full parallel change campaign versus an announced window? Write the answer down. If a window is the honest call, take Lesson 8's rollback plan discipline and apply it to the window itself (pre agreed abort criteria still apply to a maintenance window).

5. Sequence the deploys, respecting Lesson 4's coexistence windows at every step.
Each deploy in the sequence must be safe to run alongside the deploy immediately before and after it, that's the entire content of "compatible changes" (Lesson 3) applied transitively across a chain of deploys instead of just one.

6. Execute expand: schema, then internal app dual write, then API/event additive fields, each as its own deploy, each verified before the next.

7. Backfill (Lesson 6) and run the dual read/shadow diff window (Lesson 7) to prove correctness before trusting the new path.

8. Cut over reads behind a flag (Lesson 8), with the abort criteria decided in step 4 still active.

9. Wait out the external client tail.
Track adoption (API version headers, event schema version fields, app version telemetry) until it crosses your chosen threshold, 100% if you must guarantee no breakage, or a negotiated cutoff with a deprecation notice if 100% is unreachable in finite time.

10. Contract: remove the old column, old API field, old event field, each its own deploy, each independently revertible until you're sure.

Produce the artifact.

Ship a column rename with zero downtime: rename users.name to users.full name, where the column is read directly by your own API service (internal, you control it) and also appears verbatim in a user.updated event that at least one external partner integration consumes (external, you don't control their deploy).

Takeaway: the database and your own API can contract as soon as you've verified correctness, the event field can't contract until the external partner confirms migration, because that's the surface you don't control.

Notes on the sequencing decisions embedded in that diagram:
The schema and internal API contract independently and earlier than the event contract, because they only depend on surfaces you control. Don't hold your whole cleanup hostage to the slowest external consumer if part of it doesn't actually depend on that consumer.
The event field is the long pole, because an external partner sets the pace, not you. This is exactly Lesson 9's "clients you don't control" problem, showing up as the binding constraint on the entire campaign's timeline.
If the partner integration turns out to be unresponsive or the sunset date keeps slipping, that's your signal to escalate to a formal API versioning deprecation (return both fields indefinitely behind a version negotiation, or set a hard sunset date and accept that breakage after that date is a documented, agreed upon outcome, not a rollback failure).

Write down, before you start, what the abort criteria are for each phase (elevated write error rate during dual write, diff mismatch rate above threshold during shadow read, anything from Lesson 8) and who has authority to flip the rollback flag. The multi surface version of a rollback plan is harder than the single surface version because contracting one surface while another is still in flight can strand you in a state where reverting isn't clean, which is exactly why contract steps are ordered last and gated independently per surface in the diagram above.

Pitfalls.
Treating "we did the schema expand contract dance" as proof the whole change is safe, while the event payload and an API field quietly kept the old name the whole time. Zero downtime is a property of the whole change, not of whichever surface you happened to think about first.
Letting the slowest external consumer block cleanup on surfaces that don't depend on it. If your own database and your own API have no dependency on the partner's event consumption, contract them once verified, don't hold a healthy, low risk cleanup hostage to a slow moving external party.
No sunset date on the external facing deprecation. "We'll remove the old field once everyone's migrated" with no date attached means never. Publish a date, communicate it, and treat the date crossing as a real decision point (extend, force, or accept breakage) rather than an accident.
Skipping the maintenance window option out of habit. If every consumer is internal and low risk to coordinate, spending three weeks building expand migrate contract scaffolding for a five minute problem is not senior judgment, it's cargo culting the technique. Name the actual cost of each path and choose.
Missing a consumer in the inventory step. The direct DB access internal service, the quarterly batch job, the customer's Zapier integration hitting an undocumented endpoint, these are exactly the things that don't show up in an API changelog review and exactly the things that break silently three weeks after you thought you were done.
Contracting all surfaces in a single deploy "to save time." Even once every surface is individually verified safe to contract, batching the contract deploys removes your ability to isolate which surface caused a problem if something still goes wrong, and removes the option to revert just one.

Terms used.
Multi surface change, a change that spans more than one independently deployed system (schema, API, events, multiple services, external clients) and therefore has more than one coexistence window to manage simultaneously.
Critical path (in this context), the surface with the slowest realistic migration timeline, which sets the earliest possible date for the overall contract phase.
Un upgradeable client, any consumer whose deploy schedule you don't control: mobile apps pending app store review, third party integrations, customer owned code, cached/long lived browser sessions.
Deprecation sunset date, a published, committed date after which an old field/endpoint/event shape will be removed regardless of remaining stragglers; converts an open ended wait into a bounded one.
Maintenance window, a deliberate, announced period of reduced availability or downtime, chosen as a lower cost alternative to a full parallel change campaign when the consumer set is small, internal, and coordinable.

Going deeper.
Re read Lesson 9 (API & Event Evolution) with this lesson's dependency graph framing in mind, the "clients you don't control" problem is the specific reason event and external API contracts sit at the end of the critical path here.
Re read Lesson 8 (Flagged Cutover & Rollback) and adapt its abort criteria discipline to a multi phase, multi surface campaign, the hard part is deciding what "rollback" even means once some surfaces have already contracted and others haven't.
Look at your own team's API version negotiation strategy (Accept headers, GraphQL field deprecation directives), the mechanism you already have is probably the right tool for a sunset date driven external contract.

Check yourself.
Why does the contract phase for the event field in the column rename artifact have to wait for the external partner, while the contract phase for the database column and internal API doesn't?
You've inventoried every surface for a column rename except one: a quarterly batch job that reads the column directly from a read replica. Where in the workflow should this have been caught, and what breaks if it isn't?
Under what conditions is an announced maintenance window the more honest engineering choice than a full parallel change campaign?
Why does schema expand always sit at the root of the dependency graph, and contract always at the leaves, no matter how many surfaces are involved?
What's the difference between "we haven't finished migrating consumers yet" and "we have a deprecation sunset date," and why does that difference matter for whether a campaign can ever actually finish?

Answers
The database and internal API are surfaces you control end to end, once you've verified the new shape works, you can deploy the contract step on your own schedule. The event field is consumed by an external partner whose deploy schedule you don't control, so contracting it before they've migrated would break their integration; the contract has to wait for their confirmed migration.
It should have been caught in step 1 (inventory every surface), a grep for the column name and a conversation with anyone running scheduled jobs against the database would have surfaced it. If it isn't caught, the batch job breaks the next time it runs after the column is renamed or dropped, with no warning and no one watching for it because it wasn't in anyone's deploy or monitoring plan.
When the consumer set is small, entirely internal, and coordinable on your own timeline, the engineering cost and calendar time of building full expand migrate contract scaffolding exceeds the cost of an announced, low risk downtime window. It's a deliberate cost comparison, not a default.
Because every other surface's new shape (dual write, API field, event field) has to have somewhere to write to or read from, the schema has to exist first. And nothing can be safely removed until every dependent surface has stopped needing the old shape, which by definition is the last thing to become true. The graph shape is forced by these two facts regardless of how many intermediate surfaces you add.
"Haven't finished migrating consumers yet" is open ended, there's no forcing function, so it can drift indefinitely while a compatibility shim stays in place forever. A published sunset date converts it into a bounded decision point: by that date, either everyone has migrated, the date gets explicitly extended (a deliberate decision), or the old shape is removed and any remaining consumers break as a documented, agreed upon outcome. Without the date, "eventually" usually means "never," and the parallel change never actually completes.

TL;DR.
A real change is never single surface, inventory schema, API, events, internal services, and external/un upgradeable clients before sequencing anything.
Draw the dependency graph: schema expand is always the root, contract is always the leaf, and the slowest surface (usually an external client) sets the true critical path for when contract can happen.
Surfaces you control can contract as soon as they're independently verified, don't hold a healthy cleanup hostage to a slow external consumer that doesn't block it.
Publish a deprecation sunset date for external facing changes; open ended "wait for everyone to migrate" usually never finishes.
A maintenance window is sometimes the more honest, lower cost choice than a full parallel change campaign, say so explicitly when the consumer set is small and internal.
Rollback/abort criteria (Lesson 8) get harder, not easier, across multiple surfaces, decide before you start what "abort" means once some surfaces have already contracted.
The column rename artifact: schema expand becomes internal dual write becomes API/event additive fields becomes backfill becomes shadow diff becomes flagged read cutover becomes wait out external tail becomes independently gated contract per surface.
Missing a consumer in the inventory step is the most common real world failure mode, grep, ask other teams, check for direct DB access, check third party integrations.


Part 15. Debug.

Zero Downtime Operations: Debugging at Staff Level.
The bugs here don't live in your code, they live in the seam between old and new, and they only exist while both are running. Debug the coexistence window, not the diff.

Ordinary debugging asks "what does this code do wrong?" Zero downtime debugging asks a harder question: "which pair of versions, running at the same time, produces this?" The failures in this domain are relational, they emerge from the handshake between an old instance and a new one, an old schema and new code, a producer and a consumer on different releases. That's what makes them slippery: the bug often can't be reproduced on any single version in isolation, because on any single version there is no coexistence window and therefore no bug.

This is the staff level playbook for that. If you haven't, skim the concepts route and the instrument panel first, this page assumes you know what a mixed version fleet and a shadow read are.

How this layer fails.

The characteristic failure modes of live change, specific to this domain:
Mixed version handshake failures. New code writes a shape old code can't read, or old code writes a shape new code chokes on, while both are live. Symptom: intermittent errors whose rate tracks the rolling deploy's progress and vanishes once the fleet is uniform, which is exactly why they get dismissed as "deploy noise."
Ordering violations. Code that reads or writes the new shape ships before the additive migration that creates it, or a consumer requires a field the producer hasn't shipped yet. Symptom: "column does not exist" / "unknown field" errors clustered at the leading edge of a deploy.
Lock induced stalls. A DDL or backfill grabs (or queues behind) a lock live traffic needs. Symptom: not errors but latency, a pile up of queries waiting behind one blocked statement. The whole app slows while nothing is technically broken.
Silent dual write drift. The dual write new shape write fails under, or a race skips it, and the new shape quietly falls out of sync with the old. Symptom: nothing, until you cut over and the divergence becomes customer visible weeks later.
Contract phase amputation. The old shape gets dropped while something still reads it, a forgotten admin tool, a batch job, a mobile client that never upgraded. Symptom: a sudden hard failure in a surface nobody was watching, right after a "cleanup" migration.
Replica staleness at the seam. A read served from a lagging replica sees data older than a write that just landed on the primary, making the new path look wrong when it's actually just behind. Symptom: mismatches that correlate with replication lag and disappear when lag is low.
Backfill/live traffic collision. The backfill and the dual write path both touch the same rows and race, or the backfill's own read misses rows created mid run. Symptom: a residual set of rows that never quite converge.

The triage sequence.

The first fifteen minutes, in order, and why this order:

First: is the fleet mixed or uniform right now? Open the rollout dashboard. This single question halves your search space before you look at anything else. If the symptom appears only while old and new instances coexist, you have a handshake or ordering bug and pausing or completing the rollout is itself a diagnostic and a mitigation. If the symptom is uniform (everything on new, still broken), coexistence isn't your problem, it's a plain regression and this whole playbook mostly doesn't apply. You ask this first because the answer changes which of the remaining tools even matters.

Second: is it errors or is it latency? These have almost disjoint cause sets in this domain. Errors point at shape/contract mismatches, the handshake. Latency with a healthy error rate points at locks: a DDL or backfill blocking live queries. You separate them second because they send you to different instruments (traces and logs for errors; the lock/activity view for latency) and you don't want to waste minutes reading query plans when the answer is a queued ALTER.

Third: where in the change timeline are we? Expand, backfill, dual write, cutover, or contract? Each phase has its own signature failure (the taxonomy above maps to it), and knowing the phase tells you which reversal is available. Pre cutover, a flag flip or migration kill is a clean, reversible mitigation. Post contract, you're in roll forward only territory and the debugging goal changes from "revert" to "patch forward fast." You check this third because it decides your exit strategy, whether you can stabilize by going back or must stabilize by going through.

Only after these three do you dig into specific records, query plans, or diff logs. The order is deliberately coarse to fine: each step eliminates whole categories so you're not reading individual log lines while blind to whether this is even a coexistence problem.

Localizing the fault.

Bisection strategies that actually cut the search space in this domain:
Bisect by version cohort. Because the bug lives in the handshake, the fastest cut is: does it happen when the reader is old and writer new, or reader new and writer old? Hold a canary at a fixed split and direct a known request at each cohort. One direction usually reproduces and the other doesn't, that instantly tells you whether your backward or forward compatibility assumption is the broken one, which is half the bug.
Bisect by phase, using the flag. If a feature flag gates the cutover, you have a clean bisection lever: flag off (old path) reproduces or not? Flag on (new path)? This isolates whether the fault is in the switch or in one of the paths, without a deploy.
Bisect the write paths. Dual write drift almost always traces to a write path someone forgot, an admin panel, a batch job, an event consumer. Enumerate every path that mutates the entity, then diff which paths' writes reconcile cleanly and which don't. The unreconciled set names your culprit.
Bisect old shape vs new shape correctness. When a mismatch fires, the reflex is "the new path is wrong." Test the other hypothesis explicitly: reconstruct the old value and the new value from source and ask which one is actually correct. Surprisingly often the old system was subtly wrong all along and dual write just made it visible, a different bug than the one you were chasing.
Bisect by lag. If mismatches or stale reads correlate with a metric, overlay them on replication lag. If they track lag, the data isn't wrong, your read is just landing on a behind replica, and the fix is read routing, not migration logic.

The hard bugs.

The classic nightmares of live change, and how a staff engineer corners each:

The rollout shaped heisenbug. Errors appear during the deploy, then vanish when it completes, so by the time you're paged and looking, the fleet is uniform and the bug is "gone." People close the ticket as transient. It isn't; it's a mixed version handshake failure that will fire again on every deploy and eventually on a rollback. Corner it by reproducing the mix on purpose: hold a canary at a stable split and keep it there while you drive traffic. A bug that only exists during coexistence must be debugged inside a coexistence window you hold open deliberately, not one that closes on its own in ninety seconds.

The three weeks later data corruption. Dual write under silently dropped a fraction of new shape writes; the reconciliation job wasn't running or wasn't catching this category; cutover happened; and three weeks later customers report wrong data with no obvious recent change to blame. This is the domain's signature horror because the cause is long gone from everyone's memory. Corner it before it happens by refusing to cut over on calendar time, the exit bar is a measured clean diff rate over a real window, not "we dual wrote for two weeks." If it already happened, the reconciliation job's own logic is your repair tool: reconstruct new from old (old is source of truth) and let it converge.

The queued lock cascade. A migration takes a lock it can't immediately get, so it waits, and every query needing that same lock now queues behind the waiting migration. The migration looks innocent (it's blocked, not running), but the app is melting. People stare at the migration wondering why it's slow and miss that the damage is the queue behind it. Corner it with a short lock timeout on the migration session set in advance, so a lock it can't grab fails fast and releases instead of head of lining the queue. Mid incident, the mitigation is brutal and correct: kill the migration session to drain the queue, then figure out why it needed that lock.

The forgotten reader at contract time. You drop the old column after "confirming" nothing reads it, but the confirmation missed a nightly batch job, a rarely hit admin route, or a mobile app version still in the wild. The point of no return has passed; the old shape is gone. Corner it pre emptively by proving zero old path traffic from observability, not from code reading: instrument reads of the old shape and require the counter to sit at zero for a real window before the destructive migration is even eligible to run. Grep can't see the mobile client you shipped last year; a request counter can.

The clock/timing window mismatch. Shadow read reports mismatches on fast changing rows, and they're real at the instant of comparison but harmless, because the old read and shadow read happened microseconds apart across a row that was mid update. Chasing these as data bugs burns days. Corner it by distinguishing timing window mismatches (they resolve on recompare, cluster on hot rows, and self heal) from content mismatches (they persist on recompare and indicate a real divergence). Recompare on mismatch is the cheap discriminator: if it agrees the second time, it was timing; if it still disagrees, it's real.

False trails.

Symptoms that reliably point people at the wrong cause:
"The new code is buggy" when it's a stale replica. A new read path that "returns wrong data" is very often returning old data from a lagging replica, not wrong data from bad logic. Check lag before you audit the query. Correlating the symptom with replication lag settles it in one glance.
"The migration is slow" when the migration is blocked. A migration sitting at the head of a lock queue reads as "slow migration." The migration is fine; it's waiting. The real event is the queue of live queries piling up behind it. Read the lock view, not the migration's own progress.
"Transient deploy noise" when it's a reproducible handshake bug. Errors that vanish when the rollout finishes look like flukes. They're the most reproducible bug you have, they'll recur on the next deploy and, worse, on a rollback (where the version pair is reversed). Never close a rollout shaped error as transient without reproducing the mix.
"Dual write is keeping them in sync, so drift is impossible." Dual write reduces drift; it never eliminates it. Partial failures, retries that only retry one side, and forgotten write paths all leak. Silence from a dual write with no reconciliation and no shadow read isn't sync, it's the absence of measurement.
"The mismatch means the new shape is wrong." Sometimes the old shape was wrong all along and you're about to enshrine the bug by copying it forward. Always test both directions of correctness before assuming which shape is the liar.
"It works in staging." Staging has an empty table, no real traffic, and no replica lag. The lock that's metadata only on 10k rows rewrites for minutes on 500M; the race that never fires at 1 rps fires constantly at 10k. Staging's silence about coexistence problems is structural, not reassuring.

When to stop debugging.

The staff judgment is knowing that in a live system, root cause is a luxury and availability is the job. You stop root causing and start stabilizing when:
The symptom is customer facing and you hold a reversible lever. Pre cutover, you have clean undo: flip the feature flag back to the old path, or kill the migration session to release its lock. Take it immediately, a flag flip is seconds and a deploy is minutes. Stabilize first, diagnose second. This is the whole reason the cutover was built as a reversible switch: so that under pressure you revert first and think later, not the other way around.
You're past the point of no return. If the contract phase already dropped the old shape, rollback isn't available and continuing to hunt for a clean revert is wasted time. Switch modes deliberately: the goal is now the fastest roll forward fix that restores service, not the elegant one. Ship the narrow patch, restore availability, do the real fix later.
The blast radius is growing faster than your understanding. If the blast radius is widening while your hypotheses aren't converging, mitigate now, pause the rollout, cut the feature, throttle the backfill to zero, and buy yourself a stable system to debug against instead of a moving one.

Preserve evidence while you stabilize, this is what separates a mitigation from a cover up:
Before you flip the flag or kill the migration, capture the state: snapshot the lock view, grab a sample of the mismatched records, note the exact rollout split and timestamp, pull the relevant traces. Reverting erases the live evidence; grab it in the ten seconds before you do.
Freeze the diff/mismatch logs so reconciliation or a later deploy doesn't overwrite the smoking gun.
Write down the cohort split, the phase, and the flag state at the moment of mitigation, the version pair is the bug, and it's the first thing you'll lose once the fleet goes uniform again.

Mitigate first, but never mitigate blind. The rollback that restores service and destroys all evidence of why just guarantees you'll be back here on the next deploy.

See also.
Tools: the instrument panel, the diff metrics, lock views, and flag console this playbook reaches for.
Concepts: the route up, the parallel change spine every failure mode here bends around.
Flagged Cutover and Rollback (L08), the reversible lever discipline the "when to stop" section leans on.
Incident Response, the general mitigate first, preserve evidence craft, of which this is the zero downtime specialization.
Resilience & Failure Handling, designing systems that tolerate the partial failures dual write drift comes from.
SRE & Reliability Engineering, the SLOs, error budgets, and canary analysis that tell you when to abort.


Part 16. Tools.

Zero Downtime Operations: Tools.
The staff engineer's instrument panel for shipping change into a live system without ever letting old and new stop shaking hands.

Zero downtime work is not a CLI you run. It's a discipline you instrument. The "tools" here are the concrete instruments that let you see the coexistence window while you're inside it, the diff counters, the lock views, the deploy dashboards, the feature flag console, plus the migration primitives your database and orchestrator actually give you. This page is about which instrument answers which question, how a staff engineer reaches for each one under pressure, and, the move that separates seniors from staff, what you wire up before the change ships, because the incident is not the time to add logging.

If you haven't yet, read the concepts route first: every tool below exists to serve one idea, old shape and new shape coexist until the last reader has moved.

The toolbox at a glance.

Core tools, deeply.

The deploy / rollout dashboard.

What it is. The control surface of your orchestrator or canary controller, the view that shows how many instances run the old version, how many run the new, and the health signals for each cohort as the rolling or canary deploy progresses.

How a staff engineer actually uses it. Not as a progress bar to watch fill up. You watch the split: the moment where roughly half the fleet is new and half is old is the moment your backward/forward compatibility assumptions are under maximum stress. A tutorial tells you "deploy went green." A staff engineer holds the canary at 5% and reads the new cohort's error and latency signals against the old cohort as a control, because an absolute number tells you nothing, a 0.3% error rate might be your baseline. The comparison is the signal.

Power move. Deliberately pause the rollout at the mixed point and generate or replay a write from an old instance, then a read from a new instance (and vice versa). You are actively exercising the mixed version fleet instead of hoping it's fine. If the handshake breaks, it breaks now, at 5%, with a control cohort still serving everyone else.

Blind spot. It sees process health, not data correctness. Every instance can report healthy while the new code path is silently writing the wrong thing to the new column. The dashboard will never tell you that, only diff metrics will.

The feature flag console.

What it is. The runtime toggle surface that decouples deploy from release. Code ships dark; the flag decides whether the new read/write path is live.

How a staff engineer actually uses it. As the thing that makes the cutover a switch instead of a deploy. The whole reason to gate the read side flip behind a flag is that reverting a flag takes seconds and reverting a deploy takes minutes you may not have. A staff engineer flips reads to the new shape for 1% of traffic, watches, ramps, and keeps a hand on the flag the entire time, because until the contract phase drops the old shape, this flag is a real, reversible undo.

Power move. Wire the flag to your pre agreed abort criteria so the kill switch is a decision made before the change, in calm, not a judgment call made at 2am in a panic. "Error rate on the new read path above X% for Y seconds becomes flip back" is a sentence you write down in the runbook and, ideally, automate.

Blind spot. A flag flips behavior, not data. Flipping reads back to the old shape is instant and clean. But if the new write path already corrupted rows, the flag doesn't un corrupt them, that's what reconciliation is for. And past the point of no return (old shape dropped), the flag has nothing left to flip back to.

The database lock / activity view.

What it is. The live view of what's holding locks and what's waiting, pg locks joined against pg stat activity on Postgres, / on MySQL, or the equivalent your engine exposes.

How a staff engineer actually uses it. Preventively, not forensically. Before running any ALTER on a large table, you already know from safe DDL discipline which changes take a heavy lock (a table rewrite, a add that scans every row) and which are metadata only (a nullable column add). The lock view is how you confirm your mental model against this specific engine and version rather than trusting a blog post. During a backfill, you keep it open to watch for lock contention climbing as your batches compete with live writes.

Power move. Set a short statement timeout / lock timeout on the migration session so a DDL that unexpectedly tries to grab a lock it can't get fails fast and releases instead of sitting at the head of the queue blocking every query behind it. A blocked ALTER that holds a queued exclusive lock is how a "quick migration" becomes a full outage, the migration itself may be waiting, but everything behind it in the lock queue is now stalled too.

Blind spot. It shows you this instant. A migration that's fine at 3am under light load can be catastrophic at peak. The lock view doesn't model load you're not currently generating, that's why you rehearse against production scale data and traffic, not an empty staging table.

Diff / mismatch metrics.

What it is. The counters and sampled logs emitted by shadow reads and reconciliation: mismatches by field, repairs performed, comparison errors.

How a staff engineer actually uses it. As the only honest answer to "is the new path correct?" Process health lies by omission; this doesn't. You set an explicit, numeric bar for "clean" (zero content mismatches over N days of full traffic, timing window mismatches on fast changing rows explicitly allowed) before you start the clock, and you treat every non trivial mismatch category as one of exactly three things: a bug in your new write path, a bug in your comparison logic, or, the one that surprises people, a real bug in the old system you're about to make official by copying it forward.

Power move. Diff at the field granularity that maps to the migration, and tag mismatches by category so the counter is boring to read daily and a spike is unmissable. Whole object diffs either drown you in noise from irrelevant fields or hide a real bug behind a passing aggregate.

Blind spot. Silence only means something if the path is actually exercised. Shadow read sampled at 1%, or gated behind a flag nobody enabled in the environment that matters, produces quiet that is absence of measurement, not proof of correctness. Always verify your instrumentation's own coverage before trusting its calm.

The migration runner.

What it is. Your versioned schema migration tool, the thing that records which migrations have applied, in what order, to which environment.

How a staff engineer actually uses it. To enforce the ordering rule that is the whole game in schema work: the additive migration ships before the code that uses it, and the destructive contract phase migration ships long after the last reader has moved. A staff engineer never lets "expand" and "contract" ride in the same migration or the same deploy, they are separate, independently deployable, independently reversible steps, and the runner's history is the audit trail proving they were.

Power move. Keep the destructive contract migration  as a separate, deliberately delayed changeset with a written precondition, "safe to run only after dual read has shown zero old path traffic for N days", so nobody runs the point of no return step reflexively because it was "next in the queue."

Blind spot. The runner knows what schema changed. It has no idea whether any code still reads the old shape. That linkage lives in your logs and traces, not in the migration history, a migration tool will happily let you drop a column three services are still querying.

Schema registry & contract tests.

What it is. For events: a schema registry that validates a new message schema against compatibility rules before it's published. For APIs: consumer driven contract tests that run the consumer's expectations against the producer.

How a staff engineer actually uses it. As the enforcement mechanism for extending parallel change past the database and into contracts you don't fully control. The registry mechanically rejects a breaking event change before it can poison a stream of already persisted messages. Contract tests catch the dependency ordering mistake, a consumer that requires a field the producer hasn't shipped, in CI instead of in production.

Power move. Configure the registry's compatibility mode to match your actual coexistence requirement (full/backward/forward), and treat un upgradeable clients, mobile, third parties, as permanent consumers. Their contract is alive until they drain, which for a mobile app can be years. Encode that reality; don't wish it away with a deprecation date nobody can enforce.

Blind spot. Both tools check shape, not semantics. A field that keeps its name and type but changes meaning ("status now includes a value it never had") sails through every compatibility check and breaks consumers anyway.

Choosing under pressure.

The common situations, and which instrument you reach for first:

"The deploy is out and something feels wrong." Rollout dashboard first, is this a mixed version problem (old and new instances disagreeing) or a uniform regression (everything on new and it's bad)? The split vs uniform read instantly halves your hypothesis space and tells you whether pausing the rollout even helps.

"A migration is running and the app went slow." Lock/activity view first, immediately. You are looking for one thing: is your DDL or backfill holding or queued behind a lock that live traffic needs? If yes, kill the migration session, releasing the lock is the fastest mitigation and it's reversible. Root cause after the lock clears.

"We cut reads over to the new shape and errors spiked." Feature flag console first, flip reads back to the old shape. It's seconds, it's reversible (you're pre contract), and it stops the bleeding. Then open the diff metrics to learn what the new path was getting wrong. Stabilize, then diagnose, never the reverse.

"A downstream consumer started throwing after our API change." Schema registry / contract history first, was this a breaking change that slipped the compatibility check, or a dependency ordering violation where we shipped a producer change a consumer wasn't ready for? That distinction decides whether you roll the producer back or push the consumer forward.

Setup that pays rent.

The staff move is temporal: you wire up the instruments before you need them, because the coexistence window is exactly when you have no spare attention to add them. Configure these before the change ships:
A control cohort you can compare against. Canary is only as good as your ability to read the new cohort's signals against the old cohort as a baseline. Make sure your dashboards can slice metrics by version. A single blended error rate is nearly useless during a rollout.
Diff metrics and their dashboard, before the first dual write. The mismatch counters, tagged by field and category, with a panel you can glance at daily, built and verified before you turn on dual write. Verify the instrumentation exercises the path (not sampled to silence). Adding this after you've already cut over means you never got the proof the whole phase exists to produce.
The feature flag wired to abort criteria, written down. The kill switch and the numeric conditions that trigger it, agreed and documented in the runbook in calm, ideally automated. A flag you have to reason about mid incident is half a flag.
Lock and replication lag monitoring with alerts. So a backfill quietly climbing toward contention, or a replica drifting behind, pages you before it becomes stale reads and dropped requests, not after a customer notices.
Rehearsal against production scale data. The migration timing, the lock behavior, the backfill throughput, all of it validated against a dataset and traffic shape that resemble production, because an empty staging table will happily lie to you about how long that ALTER holds its lock.
A written rollback plan naming what's reversible at each step. Which flag flips back, which migration is destructive, where the point of no return sits. A rollback plan is only real if it existed before the change, improvised reversal under pressure is how a recoverable step becomes an outage.

See also.
Debugging at Staff Level, the playbook for when these instruments start showing you something wrong.
Concepts: the route up, the parallel change spine every tool here serves.
Dictionary, precise definitions for every term used above.
Database Migrations & Schema Evolution, the schema side instruments in more depth.
Feature Flags & Entitlements, the flag console and kill switch discipline as its own craft.
SRE & Reliability Engineering, the monitoring, SLO, and canary analysis foundations these tools sit on.


Part 17. Dictionary.

Zero Downtime Operations, Dictionary.

A.

abort criteria, The pre agreed, objective conditions ("error rate above X%", "p99 latency above Yms") that trigger stopping a rollout or migration mid flight, decided before the change ships so the decision isn't made under panic.

additive change, A change that only adds new capability (a new column, a new optional field, a new endpoint) without touching or removing anything existing code depends on. The building block of expand contract because old and new code can both keep working.

API versioning, Giving an API's shape a version identifier (in the URL, a header, or the payload) so multiple client generations can talk to the same service using the contract they were built against, letting you change the API without breaking callers you can't force to update at the same moment.

B.

backfill, A batch job that fills in a new column or field for existing rows after the column has been added, since the new column starts empty (or has only a default) for rows written before the change.

backward compatibility, New code can correctly handle data or requests produced by old code. Needed so that during a rolling deploy, new version instances don't choke on old version writes/messages still in flight.

batching, Doing a large data change in small chunks (e.g., 1,000 rows at a time) instead of one giant statement, so each chunk finishes quickly, holds locks briefly, and can be paused or rate limited between chunks.

big bang migration, A migration or cutover done in a single all at once step instead of expand contract phases, everything changes together. High risk (no partial rollback, no mixed version window) but sometimes unavoidable; the opposite discipline from everything else in this guide.

blast radius, How much of the system (how many users, requests, or services) is affected if a given change or deploy step goes wrong. Zero downtime techniques (canary, batching, feature flags) exist largely to keep blast radius small.

blue green deployment, Running two complete, identical production environments ("blue" = current, "green" = new); traffic is switched from blue to green all at once (usually at a load balancer or router), and blue is kept warm as an instant rollback target.

breaking change, A change that an existing caller, consumer, or older code version cannot safely handle, e.g., removing a field, renaming a column outright, changing a type. The thing expand contract is designed to avoid ever having to ship as a single step.

C.

canary deployment, Rolling the new version out to a small slice of traffic or instances first, watching health/error signals, and only then progressively increasing the slice, as opposed to blue green's instant full switch.

checkpointing, Recording progress through a long running job (e.g., "backfilled through row ID 500,000") so that if the job crashes or is paused, it can resume from the checkpoint instead of restarting from scratch.

coexistence window, The period during a migration when both the old and new schema/API/code shapes are live and valid simultaneously, the defining condition that expand contract and parallel change are built around.

column rename, Changing a column's name. Can never be done as a single atomic rename with zero downtime when old code is still reading/writing the old name; done instead as expand contract: add new column, dual write, backfill, cut reads over, then drop the old column.

concurrent index build, Building a database index using an option (e.g., Postgres's ) that avoids taking a long held exclusive lock on the table, at the cost of being slower and not fully atomic.

connection draining, Letting in flight requests/connections on an instance finish naturally before that instance is removed from rotation or shut down, instead of killing them mid request.

consumer driven contract, A contract test suite written from the consumer's expectations of a producer's API/event shape, run against the producer to catch breaking changes before they ship, flips the usual "producer defines the contract" direction.

contract phase, The second half of expand contract: once every reader/writer has moved to the new shape, remove the old shape (drop the old column, delete the old code path) to close the coexistence window. Only safe to do after confirming nothing still depends on the old shape.

cutover, The moment traffic, reads, or writes are switched from the old path to the new path (e.g., reads now come from the new column instead of the old one). The point where the coexistence window effectively ends for that piece.

D.

DDL, Data Definition Language: the subset of SQL that changes schema structure (CREATE, ALTER, DROP), as opposed to DML which changes data. Zero downtime migrations are mostly about running DDL without disrupting live traffic.

deploy vs release, A deploy pushes new code onto infrastructure; a release is the act of making a feature visible/active to users (often via a feature flag). Decoupling them means code can be deployed dark and released independently, which is what makes feature flagged cutover possible.

dependency ordering, The requirement that migration/deploy steps happen in a specific sequence because a later step depends on an earlier one having completed (e.g., the new column must exist before code can dual write to it).

deprecation window, The announced period during which an old API version, field, or column is still supported but flagged for removal, giving consumers time to migrate before the contract phase actually removes it.

dual read, Reading from both the old and new source (column, table, service) during a migration and comparing or preferring one, used to validate the new source is correct before fully cutting over.

dual write, Writing every change to both the old and new location (old and new column, old and new datastore) simultaneously during the coexistence window, so both stay in sync while reads are still (or newly) coming from either side.

E.

event schema, The defined shape of a message/event payload published to a queue or stream. Needs the same backward/forward compatibility discipline as an API, but is harder to fix retroactively because past events are already persisted/consumed.

expand contract, The core migration pattern: first expand the system to support both old and new shapes side by side, migrate everything over while both work, then contract by removing the old shape. Splits one risky breaking change into several safe additive/subtractive ones.

F.

feature flag, A runtime toggle that turns a code path on or off without a deploy, used to decouple deploying code from releasing behavior and to enable instant kill switch rollback.

forward compatibility, Old code can correctly handle data or requests produced by new code (the mirror of backward compatibility). Needed when new version instances start producing data before every old version instance is gone.

G.

graceful shutdown, A process, on receiving a stop signal, stops accepting new work, finishes in flight work, and only then exits, as opposed to being killed immediately. The application level behavior that connection draining depends on.

H.

health check, An endpoint or probe an orchestrator polls to decide whether an instance is functioning, used to drive both liveness and readiness decisions.

hot path, The most frequently executed, latency sensitive code path in a system (e.g., the main read query on a hot table). Migrations touching the hot path need extra caution because even a small slowdown or lock is amplified by volume.

I.

idempotency, A property of an operation where running it multiple times has the same effect as running it once. Required for backfills, dual writes, and retried jobs so that retries after a crash or timeout don't corrupt data by double applying.

in flight request, A request that has already started processing on an instance at the moment a deploy, shutdown, or drain begins, and needs to be allowed to complete rather than dropped.

K.

kill switch, A feature flag (or similar toggle) whose specific purpose is emergency disable, flip it and the risky new behavior stops immediately, without a rollback deploy.

L.

liveness probe, A health check asking "is this process alive/not deadlocked?", failing it gets the instance restarted. Distinct from a readiness probe, which asks "is it ready to serve traffic right now?"

lock contention, Multiple operations competing for the same database lock, causing queueing/blocking. The core risk DDL and large batch updates create on live tables, and the reason for non locking migration techniques.

M.

maintenance window, A scheduled period where a system is taken offline or degraded on purpose to make a change, the thing zero downtime operations exists to avoid needing.

migration ordering, See dependency ordering, specifically the sequencing of schema/data migration steps relative to code deploy steps so that at every moment, whichever code version is running can work with whichever schema version exists.

mixed version fleet, The normal state during a rolling deploy where some instances are running the old code version and some the new, simultaneously serving live traffic, the reason backward/forward compatibility matter.

N.

N 1 compatibility, A specific compatibility contract: the current version must remain compatible with the immediately preceding version (not all historical versions), which is usually sufficient for rolling deploys since at most two versions coexist at once.

non locking migration, A schema migration written or sequenced specifically to avoid taking a long or exclusive lock on a live table (e.g., adding a nullable column instead of one with a default that forces a rewrite, or using concurrent index builds).

NOT NULL constraint, A column constraint requiring every row to have a value. Adding one to an existing column on some databases requires scanning/validating every row, which can lock the table, so it's typically added as a separate, later, non blocking step after backfill completes.

nullable column, A column that's allowed to be empty. Adding a nullable column is typically a fast, non locking metadata only change, which is why the expand phase of a migration usually adds new columns as nullable first, constraining them only after backfill.

P.

parallel change, Another name for the expand contract pattern (the term Martin Fowler uses), emphasizing that old and new implementations run in parallel during the migration rather than switching atomically.

point of no return, The step in a migration or cutover after which rollback is no longer simple or safe (e.g., after the old column has been dropped), making it critical to identify in advance and defer as long as possible.

producer consumer compatibility, The general requirement that whatever produces a message/event/API response and whatever consumes it can both evolve independently without either side breaking the other, underlying event schema and API versioning concerns.

R.

readiness probe, A health check asking "is this instance ready to receive traffic right now?", failing it removes the instance from load balancer rotation without restarting it, used to avoid sending requests to an instance that's still starting up or draining.

recreate deploy, A deploy strategy that stops all old instances before starting new ones, simplest to implement, but causes downtime, which is why it's the strategy zero downtime deploys explicitly avoid.

reconciliation, A process that compares the old and new data sources (during a dual write/dual read window) to detect and fix drift or inconsistency between them before fully trusting the new source.

replication lag, The delay between a write landing on a primary database and that write becoming visible on a replica. Matters for zero downtime work because reads served from a lagging replica during a migration can see stale or inconsistent data relative to what was just written.

resumable job, A long running job (like a backfill) designed so that if it's interrupted, it can pick back up from its last checkpoint instead of restarting, rather than needing to run start to finish in one shot.

roll forward, Responding to a problem by shipping a fix on top of the current version rather than reverting to the previous one, the alternative to a rollback, often chosen once rollback has become unsafe (past the point of no return).

rollback plan, The concrete, pre written procedure for undoing a deploy or migration step if it goes wrong, including what's actually reversible at each stage, a plan is only real if it's been decided before the change ships, not improvised after.

rolling deploy, A deploy strategy that replaces old instances with new ones gradually, a few at a time, keeping the service available throughout, the standard technique for zero downtime deploys, and the reason mixed version fleets exist.

S.

schema registry, A service that stores and validates event/message schemas (and their compatibility rules) centrally, so producers and consumers can check a schema change against prior versions before it's published, catching breaking event changes early.

shadow read, Issuing a read against the new system/path in addition to the real read from the old system, purely to compare results and surface discrepancies, without letting the shadow read's result affect what's returned to the caller.

T.

table rewrite, A schema change that forces the database to rewrite every row of a table on disk (e.g., certain changes, or adding a column with a non null default on some engines), which can hold a heavy lock for the duration on a large table, one of the main things non locking migration technique tries to avoid.

throttling, Deliberately limiting the rate of a batch job or dual write path (rows per second, requests per second) so it doesn't overload the database or compete too hard with live traffic.

tolerant reader, Code that reads data/messages defensively, ignoring unknown fields, tolerating missing optional fields, so that upstream additive changes (or changes from a newer producer) don't break it. The client side habit that makes forward compatibility actually work in practice.

Z.

zero downtime deployment, Deploying new code (or migrating schema/data) without any window where the service is unavailable to users, achieved through some combination of rolling/blue green/canary deploys, connection draining, and expand contract migrations rather than any single technique alone.
