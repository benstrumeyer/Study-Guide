# L01 — Work That Leaves the Request

> **The deal you make when you defer work**: you give the user a ticket instead of a finished product, and in exchange you get responsiveness, resilience, and a place to retry.

**Tier:** Beginner  ·  **Lesson handle:** A half-page split of one real endpoint into the part that must happen before the response and the part that can happen after, naming what the user loses and the system gains for each deferred piece.

---

## Intuition

Picture a coat check at a busy restaurant. You walk in on a cold night, hand your coat to the attendant, and receive a small numbered ticket. The attendant doesn't hold you there while they find a hanger, walk to the back, organize the rack, and log the item. They take your coat, hand you the ticket, and you're already walking to your table. Later — after dinner, after dessert, after you've completely forgotten about the coat — you hand the ticket back, they disappear for thirty seconds, and your coat reappears.

That ticket is everything. It is a durable promise: "I have your thing. You can leave. Come back with this and we'll settle up." The restaurant gains a fast, predictable check-in experience no matter how busy the coat room gets. You gain your evening back. The trade is that you don't have your coat *right now* — but you almost certainly don't need it right now either.

Software systems make the same trade all the time, and the reasoning is identical. A user clicks "Submit order." They do not need the confirmation email to arrive before the page loads. They do not need the fraud-score recalculation, the warehouse inventory decrement, the analytics event, or the search-index update to complete before you say "thank you." They need to know their order was received. That's the ticket. Everything else can happen in the coat room.

The opposite approach — standing at the counter until every step finishes — is called **synchronous** work. The attendant holds you there while they walk to the back, count inventory, file paperwork, and cross-reference the coat-care instructions. When the restaurant is quiet this works fine. When it's busy, a line forms. When someone's coat has an unusual lining that requires special handling, everyone behind them waits. The worst case is that the attendant disappears for five minutes and comes back to say "Sorry, we had a small fire in the coat room, your coat is gone, and also the twelve people behind you have been standing here this whole time."

This is the core insight of Rung 1: **slow work and fragile work do not belong in the request/response cycle**. This lesson explains why, draws the line between what must stay synchronous and what can be deferred, and gives you a concrete tool for making that call on your own endpoints.

---

## What's Actually Happening

### The cost of inline work

When a web server receives a request, it hands that request to a **web worker** — a process (or thread, or coroutine, depending on the runtime) that does the work and sends the response back. That worker is occupied from the moment it picks up the request until the moment the response is sent. It cannot serve other requests while it is busy with this one.

This creates three distinct costs when work is done inline:

**The user waits.** Latency is the delay a user experiences between taking an action and getting a result. If your endpoint takes 800 milliseconds because it sends an email, generates a PDF, and calls two third-party APIs, the user stares at a spinner for 800 milliseconds. On a mobile connection, or a slow third-party, that becomes two seconds, then five. Users have very low tolerance for latency. Every extra millisecond of inline work is a millisecond the user is watching a loading indicator.

**The web worker is tied up.** Your server has a finite pool of workers. If each request takes 800 milliseconds instead of 50 milliseconds, your server handles roughly sixteen times fewer requests per second. This is not a theoretical problem — it is the most common path to "the site got slow under load." The slow operation did not just affect the user who triggered it; it affected every user who arrived while that worker was occupied. The slow work multiplies into reduced capacity across the board.

**The work dies with the request.** A web request has a lifecycle: it starts, it runs, and then it ends — one way or another. If the user closes their browser tab, the request is often cancelled. If the server restarts during the request, the work stops. If a downstream service hangs and you have no timeout, the worker hangs too. Any work you have done so far inside that request may be lost, partially done, or left in an inconsistent state. There is no inherent mechanism for the server to resume where it left off. Inline work has no durability — it lives only as long as the request lives.

These three costs — user latency, worker capacity, and the fragility of in-process work — are the reason background job systems exist.

### Synchronous vs asynchronous as a spectrum, not a binary

It is tempting to divide the world into "sync" and "async" as if they were separate modes you flip between. In practice, nearly every endpoint is a mixture, and the question is not "should this endpoint be async?" but "which steps of this endpoint can be deferred, and which cannot?"

**Synchronous** means the caller waits for the real result. You ask a question, you receive the answer, the conversation moves on. Standing at the counter until your coat reappears is synchronous. It is appropriate when the caller needs the result to proceed — they cannot do the next thing without it.

**Asynchronous** means the caller is told "accepted, I'll handle it later" and walks away with a ticket, rather than waiting for the finished result. The caller proceeds with what they know: the ticket. This is appropriate when the caller can make progress without the finished result.

The key insight is that many actions the user takes have *some* synchronous requirements and *some* deferrable work bundled together. Consider a user submitting a comment on a blog post:

- **Must be synchronous:** validating that the comment is not empty, checking that the user is authenticated, saving the comment text to the database so it appears on the page immediately, returning the saved comment in the response so the UI can render it without a page reload.
- **Can be deferred:** sending an email notification to the post author, updating the "comment count" denormalization on the post record, running the comment through a spam filter, recording the analytics event, triggering a webhook to notify subscribers.

The user clicking "post comment" needs to see their comment appear. They do not need to know whether the email notification succeeded. The post author receiving the email five seconds later rather than immediately does not affect the commenter's experience at all. The spam filter can quietly delete or flag the comment after the fact. None of the deferred steps change what the user sees in the next two seconds.

There is an important category that looks like it could be deferred but cannot: **work the user is watching**. Payment authorization is the clearest example. The user has entered their card number and clicked "pay." They are staring at the screen. They need to know — right now, before they close the tab — whether the payment went through. Deferring payment authorization to a background job and immediately returning "success" is not just dishonest; it can result in unfulfilled orders, customer confusion, and non-trivial chargebacks. Same with authentication: checking whether a login token is valid must happen synchronously because the result of that check determines what you show the user.

The test for whether something must be synchronous is: **does the user need this result in order to proceed, and would giving them a false answer cause real harm?** If yes, it must be synchronous. If the user can proceed with a ticket, it can be deferred.

```mermaid
flowchart TD
    A["New step in the endpoint"] --> B{"Does the user need this result to proceed?"}
    B -->|No| E["Defer to background job"]
    B -->|Yes| C{"Would a false or delayed answer cause real harm?"}
    C -->|Yes| D["Keep it synchronous, inline"]
    C -->|No| E
```
*Deciding whether a step can leave the request/response cycle.*

### "Accepted" is a real answer

HTTP has a status code for exactly this situation: `202 Accepted`. The specification says it means "the request has been accepted for processing, but the processing has not been completed." This is not a workaround or a hack — it is a first-class semantic in the protocol.

When you respond with a `202`, you are making a contract with the caller: "I have received your request. I am not telling you the work is done; I am telling you I have committed to doing it." The body of a `202` typically contains enough information for the caller to check back: an ID, a status URL, maybe a human-readable note.

```json
{
  "status": "accepted",
  "jobId": "job_8f21c3",
  "statusUrl": "/orders/8f21c3/status"
}
```

This matters because there is a real difference between a `200 OK` and a `202 Accepted`. A `200` says "here is the result." A `202` says "here is a ticket." Clients that understand this difference know they cannot treat a `202` as final — they know the system will do more work. Systems that respond `200` when they mean `202` are making a false promise: they're handing the user a coat when they actually just took a ticket. If the background work later fails, the user was misinformed.

You don't have to use HTTP `202` everywhere — some contexts use long-polling, webhooks, or other notification mechanisms. But the semantic is important regardless of the transport: **a promise of work is a different thing from the finished work**, and you should communicate clearly which one you're returning.

---

## The Workflow (copy this)

Use this four-step process every time you look at an endpoint and want to decide what stays inline and what gets deferred.

**Step 1: List every distinct action the endpoint takes.**

Write them out as a flat list, granularly. Don't bundle "process the order" — break it into: validate fields, check stock, charge card, write order to database, send confirmation email, decrement inventory, notify warehouse, record analytics event. The more granular, the clearer the split.

**Step 2: Mark each step as "must-before-response" or "can-be-after."**

Apply the test from the section above: does the user need this result to proceed, and would giving them a false answer cause real harm? If yes: must-before. If not: can-be-after.

Also ask: is this step a prerequisite for another must-before step? If validation must happen before the database write, and the database write is must-before, then validation is also must-before, regardless of its own characteristics.

**Step 3: For each can-be-after step, name the user-visible consequence of doing it later.**

This is the step most people skip, and it is the most important one. Every deferred step changes something from "it happened during the request" to "it happened eventually." You need to be honest about what that means.

- "The confirmation email arrives a few seconds late." — Usually fine.
- "The inventory count will show the old number until the background job runs." — Potentially confusing; might need a UI note.
- "The user sees 'Payment processing...' and then gets a separate notification." — Requires clear UX communication.
- "The search index won't reflect the new item for up to thirty seconds." — Fine, but document it.

Some of these are trivial. Some are product decisions. Naming them makes the decision explicit.

**Step 4: Decide what the response says now.**

Given what you are deferring, what can you truthfully say in the response? Write it out. If you are deferring the email, you can say "Order received." If you are deferring payment confirmation, you cannot say "Order placed" — you can only say "Payment pending." If you are deferring the fraud check, you can say "Order accepted for processing" (a `202`-style response) and later notify the user if the order is rejected.

The response should be honest about the state of affairs at the moment you send it. Not the state you hope will be true in ten seconds.

---

## Produce the Artifact

Here is the before/after split note template. Fill one out for any endpoint you are examining.

```
ENDPOINT SPLIT NOTE
===================
Endpoint: POST /[path]  (or describe in words)

BEFORE: what this endpoint currently does inline
-------------------------------------------------
1. [Step]
2. [Step]
3. [Step]
... (list everything, granularly)

SPLIT ANALYSIS
--------------
Step | Must-before-response? | Reason
-----|----------------------|-------
  1  | YES / NO             | [one sentence]
  2  | YES / NO             | [one sentence]
  3  | YES / NO             | [one sentence]
...

AFTER: what stays inline vs what leaves
----------------------------------------
Stays inline (must-before):
  - [step]
  - [step]

Deferred (can-be-after):
  - [step] — user-visible consequence: [what changes for the user]
  - [step] — user-visible consequence: [what changes for the user]

Response now says:
  [Write the exact message / status you will return, given only the inline steps]

Response notes (202? ticket ID? status URL?):
  [Any handle you give the caller to check back]
```

Work through this template slowly the first few times. The discipline of writing down the user-visible consequence of each deferral is what catches the mistakes — the cases where you were about to defer something the user actually needs right now.

---

## Pitfalls

**Pitfall 1: Deferring something the user actually needs synchronously.**

The tell: the user clicks a button, sees "Success!", and then something that should have happened... doesn't — or they have to refresh, or wait, or call support. Classic example: deferring the step that validates uniqueness (like a username), showing the user success, and then failing the validation in the background. The user chose a username, moved on, and later discovers they don't have an account.

Fix: apply the test rigorously — does the user need this result in order to proceed, and would a false answer cause real harm? Validation almost always must be synchronous. Uniqueness checks, authorization checks, payment authorization, and anything the user is explicitly watching must stay inline.

---

**Pitfall 2: Fire-and-forget with no durability.**

The tell: the code looks like background processing — maybe a raw thread, a `setTimeout`, a `process.nextTick`, a `Task.Run` — but there is no persistent record of the work anywhere. If the server restarts, the work is gone. No error is raised, no retry occurs, no one notices.

Fix: understand that **fire-and-forget is not a background job system; it is a gamble**. Work that matters must be persisted before you defer it. This means writing to a durable queue — a system that stores the job to disk (or a database) so that a restart doesn't lose it. A raw thread in your web server process is not durable. It lives only as long as the process lives. Durability is not optional for work that matters.

---

**Pitfall 3: Doing the deferral with in-process threads instead of a real queue.**

The tell: the "background job" is a thread spun up inside the web request handler. The job shares memory with the request, it competes for the same CPU, and it dies if the process dies. It also provides no backpressure — if ten thousand requests all spin up background threads at once, the server is doing ten thousand things simultaneously.

Fix: move work to a separate process (or service) that reads from a durable queue. The web process's job is to enqueue the work and return a response. A separate worker process reads the queue and does the work. This separation is what gives you durability, retry, backpressure control, and independent scalability. The queue is the handoff point.

---

**Pitfall 4: Assuming async means faster total work.**

The tell: someone decides to make a slow endpoint "faster" by making it asynchronous, and then is confused when the total elapsed time (from request to fully-complete work) hasn't decreased.

Fix: be precise about what async improves. Async does not reduce the amount of work. It does not make the underlying operations faster. It reduces **latency as the user experiences it** — the time the user waits before getting a response. The coat check doesn't speed up coat storage; it speeds up your dinner. The total time the coat spends moving from your hand to the rack is the same. What changed is that you're not standing there watching it. Async is a UX and capacity optimization, not a compute optimization.

---

**Pitfall 5: Leaking request context into deferred work.**

The tell: the background job captures a reference to a request object, a database transaction, a logger that's tied to the request trace, or a security context that expires when the request ends. The job runs later and something is null, expired, or wrong.

Fix: deferred work must be self-contained. The job should carry only serializable, stable data — IDs, primitive values, maybe a small payload. It should open its own database connections, use its own logging context, and re-fetch anything it needs from storage. The request context is gone by the time the job runs. Treat the job as a completely separate program that happens to know an ID.

---

**Pitfall 6: No acknowledgment to the user that something will happen later.**

The tell: the response says "Done!" but it means "submitted for later processing." The user expects the thing to be done; it isn't. When they refresh and it's still not done (maybe the job is queued, maybe it failed), they're confused and frustrated.

Fix: be honest in the response. Use language that reflects the actual state: "Your request has been received and will be processed shortly." Give them a way to check: a job ID, a link to a status page, a note that they'll receive an email when it's complete. The `202 Accepted` semantic exists for exactly this reason. Use it — or at minimum, use language that communicates the same thing.

---

## Terms Used

- **Synchronous** — the caller waits for the real result. The request doesn't complete until the work is done and the answer is ready. Every web endpoint starts synchronous; the question is whether all its work must stay that way.

- **Asynchronous** — the caller is told "accepted, I'll handle it later" and walks away with a ticket, rather than waiting for the finished result. The caller proceeds without needing the completed output.

- **Request/response cycle** — the synchronous handling of a web request that should stay fast. It spans from when the server receives the request to when it sends the response. Slow work done here delays the response and ties up the web worker.

- **Web worker** — a process serving web requests. Tying it up with slow inline work reduces the requests it can handle concurrently. A common source of throughput problems under load.

- **Latency** — the delay a user experiences between taking an action and receiving a response. Doing slow work inline directly inflates latency. It is one of the primary reasons to defer work.

- **Durability** — the property that enqueued work survives crashes and restarts because it is persisted, not held only in memory. An in-process thread has no durability. A database-backed or disk-backed queue does.

- **Fire-and-forget** — launching work with no durability or tracking. Not a real background job system, since the work is lost on crash. Appropriate only for work where loss is acceptable (usually: nothing in a real production system).

---

## Going Deeper

**Read:**
- The HTTP specification's description of `202 Accepted` is worth reading in full — it is concise and makes the semantics clear. It specifically notes that there is no obligation for the server to complete the work at all, and that the status message should describe the current state and a pointer to a status monitor.
- Look for writing on the "async API" pattern: the idea of polling a status endpoint after receiving a `202`. This is the standard complement to the response side of what this lesson covers.

**Practice:**
- Take three endpoints from a project you know — ideally ones that feel a little slow or a little fragile. Run each one through the four-step workflow. Produce the split note template for each. Notice which steps cause the most uncertainty; those are usually the ones worth spending extra time on.
- For each endpoint, write out what the response would say if you deferred everything you identified as deferrable. Is that response honest? Does it communicate enough?
- Find one endpoint where you currently have fire-and-forget work (a thread, a scheduled task, a `setTimeout`) and name what would be lost if the server restarted right now. That is the gap durability fills.

**Bridge to Rung 2:**
Once you have decided that work can leave the request, a new question immediately appears: **where does it go, and who runs it?** You have a ticket — but what holds the coat? Rung 2 introduces the anatomy of a queue and a job: what a queue actually is (a durable, ordered list of pending work), what a job is (a serialized description of work — a name and some arguments), who puts work on the queue (the producer, usually the request handler), and who takes it off (the worker, a separate long-running process). The lifecycle of one job from enqueue to completion is the foundation everything else in this guide builds on.
