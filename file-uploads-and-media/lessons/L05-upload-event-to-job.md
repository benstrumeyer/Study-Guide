# From Upload to Event to Job
> The client finished uploading. Your server doesn't know that yet — and shouldn't take the client's word for it.

**Tier:** 5/10 - From Upload to Event to Job | **Lesson handle:** `upload-event-to-job`

## Intuition

You handed the client a presigned URL two lessons ago. It uploaded directly to storage — your server never touched a byte. Great, memory saved, workers freed. But now you have a new gap: your database still thinks that file doesn't exist. Nobody told it otherwise.

The tempting fix is to have the client tell you. "I finished uploading, here's the key, mark it ready." Don't do this. The client is not a trustworthy narrator of what happened in storage. It can lie about success after a failed upload, it can crash mid-upload and never call you back, it can claim a key it never actually wrote to, and it can claim a file that doesn't match what you validated a signature for. A callback from the client is a rumor. What you want is a fact, and the only entity that actually knows whether an object landed in the bucket is the storage service itself.

So the shape of this lesson is: stop listening to the client for "done," and start listening to storage. Storage emits an event when an object is created. That event triggers a job. The job does whatever work turns a raw upload into something safe to serve — validate it, scan it, process it. And in between "object exists" and "job finished," the record for that file sits in a state that means exactly one thing: *not ready yet, don't show this to anyone.*

This is the same pattern as an async task queue anywhere else in your system, just triggered by a bucket instead of a user action. If you've built a "click button, background job runs, UI polls or gets pushed a result" flow before, you already know the shape. The new part is the trigger source.

## What's actually happening

Three things need to happen in order, and the ordering is the whole lesson:

1. **The client uploads directly to storage** using the presigned URL from lesson 3. Your app server is not in this path at all.
2. **Storage notices** the object landed and fires an event — a message describing what happened (bucket, key, size, event type) sent to a queue, topic, or webhook endpoint you configured ahead of time.
3. **Your backend receives that event and enqueues a job.** The job is the thing that actually does validation (lesson 4's magic-byte checks, re-verified size, whatever you queued), and once that job succeeds, the job marks the record as ready to serve.

The row in your database representing this file exists from the moment you minted the key and issued the presigned URL — before any bytes moved. That's important: you need somewhere to attach state, and "pending" is a state, not an absence of a row. What that row's status field tracks is the state machine:

- **pending** — key was issued, URL was signed, we're waiting to hear anything.
- **uploaded** (sometimes folded into pending, sometimes its own state) — storage event arrived, object exists, but we haven't validated or processed it yet.
- **processing** — job picked it up, is running scans/validation/derivative generation.
- **ready** — validated, safe, derivatives exist if needed, this is now servable to users.
- **failed** — validation failed, scan flagged it, or processing errored out. Never becomes ready. Gets cleaned up or surfaced to the uploader as an error.

The rule that makes this whole system trustworthy: **nothing outside pending/processing/failed is ever served to another user.** Not previewed, not linked, not returned in a listing endpoint, nothing — until status is exactly `ready`. This single rule is what makes async processing safe. You're allowed to take your time validating and scanning because nobody can see the file while you're doing it.

Why event-over-callback, concretely:

- **The client can vanish.** Phone dies, tab closes, browser gets force-quit mid-upload. If "done" only comes from a client callback, that upload is now silently stuck in pending forever, or worse, silently ready because you trusted a callback you should have verified anyway. Storage doesn't care if the client vanished — the object either landed or it didn't, and it tells you either way.
- **The client can lie, or be wrong.** A buggy client library might call your "upload complete" endpoint even when the PUT to storage returned a 500. A malicious client might call it having uploaded nothing at all, or having uploaded to a completely different key. If you trust that callback and flip status to ready, you've just told your CDN and your users that a nonexistent or garbage object is safe to serve.
- **The event carries facts you can check.** A storage-create event typically includes the actual object size and the key as storage recorded it — not what the client claims. You can compare that against what you expected before you even open the job.
- **It decouples upload completion from your app server's uptime.** If your API is down for five minutes during a deploy, uploads that finished during that window still queue their events; storage or the message broker holds them until you're back. A client-driven callback during that window just fails and is gone unless the client itself retries.

None of this means the client callback is useless — it's still fine as a UX signal ("upload finished, show a spinner while we process") — but it must never be the trigger that flips a record to ready. It's advisory, not authoritative.

```mermaid
sequenceDiagram
    participant Client
    participant Storage as Object Storage
    participant Events as Event/Queue
    participant Worker as Job Worker
    participant DB as Database

    Client->>Storage: PUT bytes (presigned URL)
    Storage-->>Client: 200 OK
    Note over Client,DB: Client's "done" is not trusted for state
    Storage->>Events: object-created event (key, size)
    Events->>Worker: deliver event, enqueue job
    Worker->>Storage: fetch/stream object
    Worker->>Worker: validate, scan, process
    alt validation passes
        Worker->>DB: status = ready
    else validation fails
        Worker->>DB: status = failed
        Worker->>Storage: delete/quarantine object
    end
```
**The client's "done" only triggers UI feedback; the storage event is what actually starts the job that can mark a file ready.**

Two failure modes to keep separate in your head, because they get fixed differently:

- **The event never arrives**, or arrives and your handler is down. Solution: use an at-least-once delivery mechanism (most cloud event systems retry deliveries against a queue on their own) and make your job handler idempotent, so a redelivered event doesn't double-process or double-charge. Also run a periodic reconciliation sweep — a job that lists objects in storage newer than some age with no matching `ready`/`processing` row, or lists rows stuck in `pending` past a timeout, and re-triggers or alerts. Events are reliable in practice, not reliable in principle; the sweep is your backstop.
- **The job runs but crashes partway** — scanned but never wrote the derivative, or wrote the derivative but crashed before flipping status. Solution: make each step of the job idempotent and re-run the whole job on retry rather than trying to resume from an unknown partial state. This is much easier if the job is "do everything, then write ready" rather than "write ready, then do more things."

> **Common misconception:** "The client calls my `/uploads/:id/complete` endpoint after a successful PUT, so I'll just flip status to ready there." This conflates *the client telling me it thinks it's done* with *storage confirming the object exists*. Use the client's call as a hint to poll or prioritize, never as the fact that flips status. If you must respond to a user-visible action synchronously (e.g., "processing started"), that's fine — just don't let that action alone be what marks the file servable.

## The workflow (copy this)

This is the shape regardless of which cloud you're on — S3 event notifications to SQS/Lambda, GCS Pub/Sub notifications, Azure Blob Storage events to Event Grid, or a self-hosted MinIO with webhook notifications. The concept transfers even though the exact console screen doesn't.

1. **Configure a storage event on object-create** for the bucket/prefix your uploads land in, targeted at a queue or a webhook your backend owns. Scope it to the prefix uploads actually use (e.g. `uploads/`) so you don't get noise from derivative writes or unrelated objects.
2. **Before the client ever uploads, insert the row** for that file with status `pending`, holding the key you minted (lesson 4), the expected owner/user, and whatever metadata you already know (declared filename, declared content-type — untrusted, but useful for the UI).
3. **On event receipt, look up the row by key.** If no row matches, this is either a stale event replay for something already deleted, or an object that landed somewhere you didn't expect — log it and do not silently create a new "ready" record for it. Treat unmatched events as suspicious, not routine.
4. **If the row is found and still `pending`, enqueue the validation/processing job** and flip status to `processing`. Use the object's actual reported size/etag from the event as your first sanity check against what you expected.
5. **The job runs.** It fetches the object (or a byte range for magic-byte sniffing), validates it, scans it (next lesson), and generates any derivatives that must exist before the file is servable.
6. **On success, the job flips status to `ready`** in the same transaction/step that records where derivatives live, if any. Only after this write does the file appear in any listing, preview, or serving endpoint.
7. **On failure, the job flips status to `failed`**, records why, and either deletes the object from storage or moves it to a quarantine location — don't leave failed uploads sitting in the same prefix your servable files come from.
8. **Run a periodic sweep** for rows stuck in `pending` or `processing` past a reasonable timeout (minutes, not seconds — jobs queue and scans take time). Alert or retry; don't let these rows silently persist forever as zombies a user is staring at a spinner for.

```mermaid
stateDiagram-v2
    [*] --> pending: row created, key minted
    pending --> processing: storage event arrives, job enqueued
    processing --> ready: validation + scan + derivatives succeed
    processing --> failed: validation fails, scan flags, or error
    pending --> failed: timeout sweep, no event ever arrived
    ready --> [*]
    failed --> [*]
```
**Only `ready` is servable; every other state renders as "still processing" or "unavailable," never as the real file.**

## Produce the artifact

Sketch the row schema and the event handler for your own stack. Concretely:

**Row schema** (adapt to your DB):
```
uploads
  id            uuid primary key
  owner_id      references users(id)
  key           text unique          -- storage key, minted server-side
  declared_name text                 -- client-provided, untrusted, display only
  declared_type text                 -- client-provided, untrusted, display only
  byte_size     bigint null          -- filled from storage event, not client
  status        enum('pending','processing','ready','failed')
  failure_reason text null
  created_at    timestamptz
  updated_at    timestamptz
```

**Event handler pseudocode:**
```
on storage_object_created(event):
    key = event.object_key
    row = uploads.find_by_key(key)

    if row is None:
        log_warn("event for unknown key", key)
        return  # do not create a ready record from an event alone

    if row.status != 'pending':
        return  # already processed or being processed; event is a retry/duplicate

    row.byte_size = event.object_size
    row.status = 'processing'
    row.save()

    enqueue(process_upload_job, upload_id=row.id)
```

**Job pseudocode:**
```
def process_upload_job(upload_id):
    row = uploads.find(upload_id)
    if row.status != 'processing':
        return  # idempotency guard against redelivery

    try:
        bytes_or_stream = storage.fetch(row.key)
        validate(bytes_or_stream)      # magic bytes, size cap — lesson 4
        scan_result = malware_scan(bytes_or_stream)  # lesson 6
        if not scan_result.clean:
            raise ValidationError("scan flagged")
        derivatives = maybe_generate_derivatives(bytes_or_stream)  # lesson 8

        row.status = 'ready'
        row.save_with(derivatives)
    except ValidationError as e:
        row.status = 'failed'
        row.failure_reason = str(e)
        row.save()
        storage.delete(row.key)
```

Sketch this out for your actual queue/event system (SQS+Lambda, Pub/Sub push subscription, a self-hosted webhook receiver) and note where idempotency has to hold: the event handler, the job itself, and the "already ready" short-circuit if a duplicate event somehow reaches a completed row.

## Pitfalls

- **Trusting a client "upload complete" callback to flip status to ready.** Covered above — this is the central mistake of this lesson. Use it for UX only.
- **No row exists until the event arrives.** If you don't pre-create the `pending` row when you mint the key, you have nowhere to attach the event to, and you'll be tempted to create a `ready` row directly from the event — skipping validation entirely. Always create the row before the client uploads.
- **Serving from a listing query that doesn't filter on status.** It's easy to write `SELECT * FROM uploads WHERE owner_id = ?` for a media gallery and forget the `AND status = 'ready'` clause. Test this specifically: upload a file, and before processing finishes, confirm it does not appear anywhere a user can see it.
- **Non-idempotent job handlers.** Most event/queue systems are at-least-once, not exactly-once. If your job isn't safe to run twice (e.g., it appends to a counter, or sends a duplicate notification "your file is ready" email), a redelivered event will do it twice.
- **No timeout sweep.** Without one, an event that's silently dropped (misconfigured notification, permissions issue, a bug you shipped) leaves rows stuck in `pending` forever with no alarm. This is often invisible until a user complains their upload "never finished," days later.
- **Treating "processing" as visually identical to "ready" in the UI**, so the frontend renders a broken image or a 404 while the backend correctly withholds the file. Explicitly render a processing/pending state in the UI rather than assuming the backend's caution is self-explanatory to a confused user.
- **Forgetting the failure path deletes or quarantines the object.** If validation fails but you leave the raw bytes sitting in the same prefix as your servable files, a later bug in a listing query or a directory-style access pattern can expose it anyway. Failed uploads should not linger where ready ones live.

## Terms used

- **Storage event / event notification** — a message emitted by the object storage service when something happens to an object (created, deleted, etc.), delivered to a queue, topic, or webhook you configure.
- **At-least-once delivery** — a delivery guarantee where a message may be delivered more than once but never zero times; requires idempotent handlers.
- **Idempotent** — safe to run more than once with the same input and get the same end result, with no duplicated side effects.
- **State machine** — a model where a record has one of a fixed set of states and defined transitions between them; here, pending → processing → ready/failed.
- **Reconciliation sweep** — a periodic job that checks for records or objects that fell out of the normal event-driven flow (e.g., stuck in pending) and repairs or flags them.
- **Quarantine** — moving a failed or unscanned object out of the prefix/bucket that servable files live in, so it can't be accidentally exposed.
- **Job queue / worker** — the async processing infrastructure that picks up enqueued work (here, triggered by the storage event) and runs it outside the request/response cycle.

## Going deeper

- Look up how your specific cloud's storage event notifications work end to end: what triggers them (create, complete-multipart, etc.), what's in the payload, and what delivery guarantees are documented (at-least-once is typical — verify for your provider rather than assuming).
- Read about the "outbox pattern" or "transactional outbox" if you want the row-creation-before-upload step and the event-driven flip to feel less like two separate systems you're hoping stay in sync.
- Look at how your queue/job system's retry and dead-letter behavior works, so a permanently-failing job (bad file, buggy validator) doesn't retry forever and instead lands somewhere you'll notice.
- If you're on a framework with built-in "active job"/"background job" tooling (Sidekiq, BullMQ, Celery, etc.), read its idempotency and retry documentation specifically — most of the footguns in this lesson are really footguns in whatever queue system you already use, not upload-specific.

## Check yourself

1. Why shouldn't a client's "I finished uploading" callback be what flips a file's status to ready?

2. What does the `pending` → `processing` → `ready`/`failed` state machine actually buy you, given that the job could just process synchronously in principle?

3. Your event handler receives a storage-create event for a key that doesn't match any row in your database. What should it do, and why is silently creating a new `ready` row the wrong move?

4. Name two distinct failure modes that a periodic reconciliation sweep is meant to catch, and why they wouldn't be caught by the event flow alone.

5. Why does the job handler need to be idempotent even though you enqueue it exactly once per event?

<details>
<summary>Answers</summary>

1. Because the client can be wrong or lying — it can crash mid-upload, upload to the wrong key, or call the callback even after a failed PUT. The client cannot be trusted to know or truthfully report what actually landed in storage. Only storage itself knows for certain, which is why the storage event is the authoritative trigger.

2. It buys you the guarantee that nothing is servable until validation/scanning has actually succeeded — the state machine is what makes it safe to take your time (queue, retry, scan slowly) without ever accidentally exposing an unvalidated file. It also gives you an explicit place to represent "we don't know yet" versus "we know it's bad," which a purely synchronous flow (where "processing" doesn't exist as a state) can't express as cleanly, especially once processing takes long enough that you don't want it blocking a request.

3. Log it and stop — do not create a row from the event. An event with no matching row is either a stale/duplicate delivery for something already deleted, or an object that landed somewhere unexpected (misconfigured prefix, bug, or someone writing directly to the bucket). Creating a `ready` row from an event alone skips every validation step this whole lesson exists to enforce.

4. (a) An event that's silently dropped or never delivered — misconfigured notification, permissions issue — leaving a row stuck in `pending` with no processing ever triggered. (b) A job that starts (`processing`) but crashes or hangs before writing a final status, leaving a row stuck mid-flight. Neither produces another event to correct itself, so only a sweep that checks elapsed time against status will notice them.

5. Because most event/queue systems only guarantee at-least-once delivery — the same event, and therefore the same job, can be delivered and run more than once. If the job isn't idempotent (e.g., it would generate duplicate derivatives, double-send a notification, or re-run an expensive scan needlessly), a redelivery turns into a duplicated side effect or wasted cost rather than a harmless no-op.

</details>

## TL;DR

- Never let a client's "I'm done uploading" callback be the fact that marks a file ready — the client can crash, lie, or be wrong. Use it for UX ("show a spinner") only.
- Storage itself is the source of truth: configure a storage event on object-create, deliver it to a queue/webhook you own, and let that trigger the job.
- Pre-create the file's database row with status `pending` before the client ever uploads, so the event has something to attach to.
- Run pending → processing → ready/failed as an explicit state machine. Nothing outside `ready` is ever served, previewed, or listed to another user.
- Match incoming events to rows by key; treat unmatched events as suspicious, never as license to create a new ready row.
- Make the event handler and the job idempotent — most delivery systems are at-least-once, and redelivery will happen.
- Run a periodic sweep for rows stuck in `pending`/`processing` past a timeout as a backstop for dropped events or crashed jobs.
- On failure, delete or quarantine the object — don't leave a failed upload sitting in the same prefix as servable files.
