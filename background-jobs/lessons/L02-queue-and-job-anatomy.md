# Anatomy of a Queue and a Job

> **The job is a written description, not the ingredients**: understanding the four moving parts of any background-job system — producer, queue, worker, and job — and why a job carries an ID rather than a loaded object.

**Tier:** Beginner  ·  **Lesson handle:** A labeled lifecycle diagram (producer → queue → worker claims → running → completed | failed → acknowledged) annotating who performs each transition and where it lives, plus one sentence on why the payload carries an ID.

---

## Intuition

Picture a busy Saturday night at a restaurant with an open kitchen. There is a waiter taking orders at the tables, a long metal rail above the pass-through, and a line cook working the grill.

When a table orders a steak, the waiter does not carry raw ingredients to the kitchen or personally sear anything. Instead, the waiter writes a ticket — table four, ribeye, medium-rare, sub the fries for a salad — tears it off the pad, and clips it to the rail. Then the waiter turns around and takes care of table seven. The waiter's job is done. The order exists as a piece of paper.

The line cook, at their own pace and in their own rhythm, pulls the oldest ticket off the rail, reads it, and gets to work. When the plate is up, the cook calls it out and the ticket comes down. If the cook disappears mid-service — called away, fire drill, whatever — the ticket stays on the rail. Another cook picks it up later.

This is exactly how a background-job system works.

The **waiter** is your producer: the code that decides something needs to happen and writes it down. The **ticket** is your job: a written description of the work, not the live state of the table or the raw ingredients. The **rail** is your queue: a durable, ordered place to hold tickets until someone is ready to work on them. The **line cook** is your worker: a separate process that reads tickets and executes them.

Notice a few things that are baked into this analogy. The waiter and the line cook work at different times, in different physical positions, and have no direct conversation. The ticket must contain everything the cook needs to know: it cannot say "do whatever I was thinking when I wrote this." The rail persists even if the kitchen empties out at 2 AM — tickets do not evaporate. And if you hire three line cooks, they all read from the same rail independently. Nothing in the system requires exactly one cook.

Every production background-job system, whether you are using BullMQ with Redis, Sidekiq with Redis, a database-backed queue, or a managed broker, is built on these same four parts. The vocabulary differs; the structure does not.

---

## What's actually happening

### The four parts

**Producer** is the code that creates and enqueues jobs. In a web application this is almost always a request handler — the route that handles an HTTP POST, the event handler that fires when a record is saved. The producer does very little: it constructs the job's name and arguments, hands it to the queue client, and moves on. It does not wait for the work to complete. It does not care which worker will process the job, or when. Its job is simply to place an order.

The producer runs inside your web process, in your request lifecycle, on the machine serving the current HTTP request. It has access to your in-memory state, your database transaction, the current user's session, the authenticated request context — all the things that exist right now, in this process, for this request. Make a mental note of this: that context will not exist when the worker runs.

**Queue** is the durable storage layer that holds pending jobs between the moment they are enqueued and the moment a worker claims them. "Durable" is the key word — the queue must survive a crash. A background job system that holds pending work only in memory is not a queue; it is fire-and-forget, and fire-and-forget means the work disappears if the process dies.

Most queues you encounter in practice are backed by one of two substrates. The first is Redis — a fast, in-memory data store that can persist to disk. Libraries like BullMQ (Node.js) and Sidekiq (Ruby) use Redis this way: jobs are stored as serialized entries in a Redis data structure, and Redis's persistence options (append-only file or periodic snapshots) provide durability. Redis-backed queues trade some durability guarantees for speed and operational simplicity. The second substrate is a database table — your existing Postgres or MySQL instance. You write a row per job, with a status column and a claimed_at timestamp. This is slower than Redis but gives you extremely strong durability and ACID guarantees you already trust. Managed brokers (cloud services built specifically for messaging) are a third option. All three can be the queue; the important concept is that the queue is persistent, ordered, and accessible from any process on any machine in your fleet.

The queue does not run code. It does not understand your business logic. It stores serialized job descriptions and answers two questions: "is there a job available for a worker to claim?" and "did the worker signal that it finished?"

**Worker** is a long-running process whose entire job is to pull work off the queue and execute it. Workers are typically run as separate processes — not your web server process, but a parallel fleet of processes often called worker dynos, sidekiq processes, consumer processes, or simply workers. You might run two of them in a small app and twenty in a high-volume system. Because they are separate processes, they have separate memory. They have no access to your web server's in-memory state, the current request's variables, or any database transaction your request handler had open.

A worker follows a tight loop: ask the queue for a job; if one is available, claim it; execute the job's handler function; signal completion; repeat. In most systems this loop also handles failures — if the job raises an exception, the worker signals failure and the queue marks the job accordingly.

**Job** is the serialized description of work. It has a name (often the name of the handler class or function, like `SendWelcomeEmail` or `processOrderRefund`) and a set of arguments that tell the handler what to act on. The job is not a live object. It is text — JSON, typically — that can be stored in Redis or a database row and reconstructed in any process at any time. This is where a lot of beginners make their first mistake, and it is worth spending time on.

### The payload rule: carry an ID, not the record

When you enqueue a job from a request handler, you have a fully loaded object right there in memory. You might have a `user` object with all fields, a `order` object with its line items already fetched, a `notification` object in the state it was in when the request fired. It is tempting to just serialize the whole thing and put it in the job payload. Resist this instinct completely.

Here is why. The worker will process this job later — maybe a few milliseconds later, maybe a few minutes later if the queue has depth. By the time the worker picks up the job, the state of that object in the database may have changed. The user may have updated their profile. The order may have been cancelled. The record may not exist at all — a user deletion could have cascaded. If you passed the full object in the payload, the worker is now working on a stale, potentially deleted piece of data that does not reflect reality.

Passing the ID instead solves this. The worker receives `{ "userId": 48291 }`, fetches the current user from the database at execution time, and works on the authoritative current state. If the record was deleted, the worker can detect that and handle it gracefully. If it changed, the worker processes the change that is actually there. The job's payload is a pointer, not a copy.

```json
// Good: a pointer to work
{ "job": "SendOrderConfirmationEmail", "orderId": "ord_9f13" }

// Bad: a stale snapshot smuggled into the queue
{ "job": "SendOrderConfirmationEmail",
  "order": { "id": "ord_9f13", "total": 4200, "status": "paid" } }
```

There is a second reason to prefer IDs. The worker cannot share the producer's database transaction. This is crucial. When a request handler enqueues a job and that enqueue happens inside a database transaction, the worker may pick up the job before the transaction commits. The worker fetches the record by ID and finds nothing, because the row does not yet exist from the worker's perspective. This is a real race condition in production systems. Passing a hydrated object would hide this problem but not solve it — the worker would have a copy, but the canonical database row might still be mid-commit or even rolled back. The right design is to enqueue outside the transaction (or handle the ordering carefully), and always fetch fresh.

### Keep payloads small

Related to the payload rule: the job payload should be a small, serializable set of identifiers and primitive values. Think of it as a pointer to work, not a cache of data.

Fat payloads cause two problems. First, they bloat the queue. If every job in your queue is ten kilobytes of serialized data, and you have a million pending jobs, that is ten gigabytes of storage your queue now holds — storage that your queue substrate (Redis, especially, which is an in-memory store) has to accommodate. Second, fat payloads become inconsistent over time for exactly the reason described above. They are snapshots of state at enqueue time. The further into the future the worker runs, the more that snapshot drifts from reality.

A good payload is a handful of fields: a primary key or a few primary keys, an enum or string identifying what variant of work to perform, and any input values that are not stored anywhere (a plain-text string the user typed that you want to process, for instance, because it is not in a database yet). Everything else should be looked up by the worker at runtime.

### The lifecycle states and the foreshadowing of rung 3

A job moves through a small number of states from birth to completion. Understanding these states is the foundation for everything you will learn about reliability in later lessons.

**Enqueued** is the initial state. The producer has written the job to the queue, it is persisted, and it is waiting for a worker to claim it. The job sits here until a worker is available and picks it up. Queue depth — how many jobs are in this state — is a first-class operational metric. A queue that grows without bound is a system under stress.

**Running** (sometimes called "claimed" or "active") means a worker has pulled the job off the queue and is executing it. In most queue systems, a claimed job is hidden from other workers for a bounded period — this is called a visibility timeout. The intent is: the claiming worker should finish and acknowledge the job before the timeout expires. If it does, the job moves to the completed state. If the worker crashes, disappears, or runs too slowly, the visibility timeout expires and the job becomes visible again for another worker to claim. This is a feature, not a bug — it is how the system recovers from worker crashes. Its implications for duplicate runs are the central topic of rung 3.

**Completed** means the worker finished executing the job and sent an acknowledgement to the queue. The queue can now delete the job or archive it, depending on configuration. From the system's perspective, this job is done.

**Failed** means the worker's execution threw an error (or the job's visibility timeout expired without an ack, which from the queue's perspective looks identical). Most queue systems distinguish between a single failure — the job will be retried — and a job that has exhausted its retry budget, in which case it may be moved to a dead-letter queue or simply abandoned.

```mermaid
stateDiagram-v2
    [*] --> Enqueued
    Enqueued --> Running: worker claims
    Running --> Completed: ack received
    Running --> Enqueued: visibility timeout expires<br/>(no ack seen)
    Completed --> [*]
```
*A job's lifecycle — the queue cannot tell "crashed" from "finished but the ack got lost," so it re-delivers.*

Here is the foreshadowing that rung 3 will unpack. From the queue's perspective, "the worker crashed before acking" and "the worker ran to completion but never sent the ack" look identical. Both result in the job becoming visible again and getting re-delivered to another worker. This means that in any real system, a job can be executed more than once. The queue's default behavior is at-least-once: it will never drop a job, but it may run it more than once. This is not a failure of the system — it is the expected, correct behavior given that networks and processes are unreliable. What it means for you, the developer, is that the work your job does must be safe to repeat. That is idempotency, which rung 4 covers in depth.

---

## The workflow (copy this)

Follow these steps every time you introduce a new background job to a codebase. Walk through each one deliberately the first few times; it becomes instinct quickly.

**Step 1: Identify the four parts in your stack.**

Name them concretely. What is the producer in your system? (Usually: the route handler or service method that triggers the work.) What is the queue substrate? (Redis via BullMQ, Sidekiq, a Postgres-backed table — look at your dependencies.) What is the worker process? (What command starts it? How many instances are configured?) What is the job class or function name you are about to create? Having a concrete answer to all four before you write a line of code prevents confusion about where your logic should live.

**Step 2: Define the job as a name plus minimal serializable arguments.**

Write out the job definition on paper or in a comment before coding it. The name should be specific enough to identify the work unambiguously: not `ProcessJob` but `SendOrderConfirmationEmail`. The arguments should be the smallest set of primitive values needed for the worker to reconstruct all context from the database. For most jobs this is one or two IDs plus maybe a string or enum indicating which variant of the work to perform.

Ask yourself: can the worker reconstruct everything it needs from these arguments alone, with no help from the producer? If the answer is no, find the ID that gives access to the missing data.

**Step 3: Walk one job through every lifecycle state.**

Trace the path of a single job from the moment the producer enqueues it to the moment the worker acknowledges it. For each state transition, ask: who triggers this transition? Where does it happen — in the producer process, in the queue storage layer, in the worker process? What can go wrong at this transition?

This exercise forces you to think about failure modes before they hit production. If you cannot describe what happens when the worker crashes between "running" and "acknowledged," you do not yet understand your queue library well enough to use it safely.

**Step 4: Confirm the worker can reconstruct everything from the payload alone.**

Write the worker handler in a way that begins by fetching or reconstructing all needed data from the database, using only the payload's identifiers. There should be no code path in the worker that relies on data passed directly in the payload beyond IDs and immutable primitive inputs. If you find yourself wanting to pass a relationship object, a list of items, or a computed value — ask whether those can be fetched by ID at execution time instead.

---

## Produce the artifact

Your deliverable for this lesson is an annotated lifecycle diagram showing every state a job passes through, who performs each transition, and where in the system each party lives. Below is a template. Fill in the concrete names from your own stack.

```
JOB LIFECYCLE — annotated

[PRODUCER]  →  enqueue()  →  [QUEUE STORAGE]
Where: web/API process                Where: Redis / DB table / managed broker
Who: request handler or service       Who: queue client library + queue backend
What happens: job name + args         What stored: serialized JSON row/entry
               serialized to JSON     Status after: ENQUEUED

[QUEUE STORAGE]  →  claims job  →  [WORKER PROCESS]
Where: queue storage                  Where: separate worker process / dyno
Who: worker polls or is pushed to     Who: queue library worker loop
What: job hidden by visibility        Status after: RUNNING
      timeout so no other worker
      picks it up simultaneously

[WORKER PROCESS]  →  executes handler  →  outcome
Where: worker process
Who: your job handler function/class
What: fetches fresh data by ID from DB, runs business logic
Two outcomes:

  SUCCESS path:
  [WORKER]  →  ack()  →  [QUEUE STORAGE]
  Who: worker library on handler return  Where: queue storage
  What: signals completion              Status after: COMPLETED (removed/archived)

  FAILURE path:
  [WORKER]  →  signals failure (or visibility timeout expires)  →  [QUEUE STORAGE]
  Who: worker library on exception      Where: queue storage
  What: marks attempt failed            Status after: FAILED (retry scheduled)
                                         or DEAD (retry budget exhausted → DLQ)

-----------------------------------------------------------------------
WHY THE PAYLOAD CARRIES AN ID, NOT THE OBJECT:

The worker runs in a separate process, after the producer's request is done,
possibly minutes later. The producer's in-memory object is gone. The DB record
may have changed. An ID lets the worker fetch the authoritative current state.
-----------------------------------------------------------------------

FILL IN YOUR STACK:
  Producer lives in:       ___________________________
  Queue substrate is:      ___________________________
  Worker process starts via: _________________________
  Job name:                ___________________________
  Payload (IDs + args):    ___________________________
```

When you have filled in your stack's specifics, this diagram becomes a reference card for anyone new to the codebase who needs to understand the system's structure at a glance.

---

## Pitfalls

**Pitfall 1: Serializing a live object or closure that can't survive process boundaries.**

The tell: the job payload contains something like a database connection object, an in-memory model instance with methods, a closure, or a reference to a class that is not plain data. The worker deserializes it and gets either garbage or an error about an unrecognized type.

Fix: the payload must be pure data — JSON-serializable primitive values, strings, numbers, arrays, and plain objects. No class instances with methods, no database connection handles, no closures, no circular references. Before you enqueue, mentally ask: "if I JSON.stringify this and JSON.parse it back, does it contain everything the worker needs?" If no, strip it back to IDs.

**Pitfall 2: Passing the whole loaded record so the worker acts on stale data.**

The tell: the worker receives a full serialized record in the payload and uses it directly without fetching from the database. Bugs appear as the worker acting on data that was valid at enqueue time but has since changed — emails sent to an address the user already updated, refunds issued for an amount that was later modified, notifications for a record that was deleted.

Fix: pass the record's primary key only. The worker's first action is to fetch the current, authoritative version of the record by that key. If the record no longer exists, the worker handles that case explicitly (log and return, raise a permanent error, etc.).

**Pitfall 3: Fat payloads that bloat the queue.**

The tell: jobs contain large blobs of data — full document bodies, lists of all related records, pre-rendered content, base64-encoded files. Queue storage (especially Redis) grows unexpectedly. Enqueue latency increases. Memory on the queue backend climbs.

Fix: treat the payload as a routing slip, not a data store. If the data is large, store it somewhere appropriate (blob storage, a database row) and put a reference to it in the payload. The worker fetches it by reference. As a rough heuristic, if your job payload is more than a few hundred bytes, ask whether most of that data is already in a table somewhere you can look up by ID.

**Pitfall 4: Assuming the worker shares the producer's database transaction.**

The tell: the producer enqueues a job inside a database transaction that has not yet committed. The worker fires immediately, fetches the record by ID, and finds nothing — because the row does not exist yet from the worker's perspective. This produces mysterious "record not found" errors that are hard to reproduce locally and only appear in production under load.

Fix: in the simplest case, enqueue the job after the transaction commits, not inside it. Some queue libraries provide a transactional outbox pattern that handles this properly — you write the job into a queue table inside the same transaction as your business data, and a relay publishes it after the commit. This is the canonical solution and is covered in depth at rung 7. For now, the mental model is: enqueue after commit.

**Pitfall 5: Forgetting that workers are horizontally scaled — jobs run anywhere.**

The tell: the job handler reads from or writes to local disk, accesses an in-process cache, modifies a local file, or assumes it is the only worker running. Works fine with one worker. Produces corrupt output or race conditions with two or more.

Fix: treat the worker process as stateless and ephemeral, exactly like a web process. All state must live in shared, external storage — the database, a shared cache, blob storage. If the job handler were to run simultaneously on twenty machines, every line of it must still produce a correct result. If you cannot say that about some part of the handler, that part needs to be redesigned. This is also the root of why idempotency (rung 4) matters: with N workers, re-deliveries, and concurrent runs, your handler will inevitably run more than once for the same job.

**Pitfall 6: Conflating "failed" with "vanished" without understanding what the queue sees.**

The tell: a job that disappeared from the queue is treated as "completed," when in fact the worker crashed before acking. The downstream effect — sending a welcome email, issuing a refund, updating a ledger — never happened, and nothing alerted anyone.

Fix: understand the difference between a job that was acknowledged (definitive completion from the queue's perspective) and a job that simply stopped being visible. Most queue systems re-deliver jobs whose visibility timeout expires without an ack. If your queue does not, jobs can be silently lost on worker crash. Know which behavior your queue substrate provides. We will dig into exactly why this happens — and why it leads to duplicate runs rather than lost jobs in well-configured systems — in rung 3.

---

## Terms used

- **Producer** — the code (usually a request handler) that constructs a job and places it onto the queue. Runs in your web process, with access to the request context and any open transactions.

- **Queue** — durable storage holding pending jobs, commonly backed by Redis or a database table. Persists jobs across crashes, orders them, and tracks their claim status.

- **Worker** — a long-running process that pulls jobs off the queue and executes them. Runs separately from the producer process, with no access to the producer's memory or open transactions.

- **Job** — a serialized description of work: a name plus arguments. Not a live object. The unit a worker executes.

- **Payload** — the serialized arguments carried by a job. Should be small and carry identifiers, not loaded records.

- **Serialization** — converting a job's name and arguments into a storable, transmittable form (typically JSON) so the worker process can reconstruct what to do from raw bytes.

- **Enqueue** — the act of placing a job onto the queue, performed by the producer.

- **Acknowledgement (ack)** — the signal a worker sends after finishing a job so the queue can delete it. The gap between finishing the work and the ack landing is why crashes cause re-delivery.

- **Job lifecycle** — the states a job moves through: enqueued → running → completed or failed (and acknowledged / removed).

- **Durability** — the property that enqueued work survives crashes and restarts because it is persisted, not held only in memory.

- **Visibility timeout** — the interval a claimed job is hidden from other workers; if the worker does not ack in time the job is re-delivered.

- **Re-delivery** — the queue handing the same job to a worker again because it could not confirm completion.

- **Fire-and-forget** — launching work with no durability or tracking; not a real queue, since the work is lost on crash.

---

## Going deeper

**Read:**

- Your queue library's documentation on job states. BullMQ documents states including `waiting`, `active`, `completed`, `failed`, and `delayed`. Sidekiq's wiki covers the same lifecycle under its job processing overview. Look for the section that describes what happens when a worker dies mid-job — specifically, how the library uses visibility timeouts or heartbeats to detect and recover from a crashed worker.

- The section of your queue library's docs on "best practices for job arguments" or "job payload design." Most mature libraries have explicit guidance here, and the advice is consistently: pass IDs, not records.

**Practice:**

Write three job definitions for your current project or a toy project. For each one:

1. Name the job specifically (verb + noun, e.g., `SendPasswordResetEmail`, `SyncUserToAnalytics`, `GenerateInvoicePDF`).
2. Write out the payload — the smallest possible set of arguments that lets the worker fetch all the data it needs.
3. Trace the job through all four lifecycle states by hand: who performs each transition, what storage is involved, what can go wrong.
4. Check that your payload contains no loaded objects — only IDs and immutable primitive inputs.

**Bridge to rung 3 — what the queue does when a worker disappears mid-job:**

You now know the lifecycle ends with an acknowledgement. But what if the worker crashes after the job enters the running state and before it sends the ack? The queue never receives a completion signal. Most production queues handle this via visibility timeout: after a configured interval with no ack, the job is returned to the available pool and re-delivered to another worker.

This single mechanism — re-delivery on no-ack — is why the default delivery guarantee for almost every real queue is at-least-once, not exactly-once. The queue will never lose your job (provided it is durable), but it may run it more than once. Rung 3 covers the three delivery semantics in depth, why at-least-once is the default, and what ordinary events cause a job to run twice even when nothing obviously goes wrong. Once you understand re-delivery, you will understand why everything after rung 3 in this ladder is fundamentally about making your handlers safe to repeat.
