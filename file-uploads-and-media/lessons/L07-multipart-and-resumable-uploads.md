# Big Files — Multipart and Resumable

> A 5 GB video is not "a big file upload" — it is thousands of small uploads that must survive a flaky network together.

**Tier:** 7/10 - Big Files — Multipart and Resumable | **Lesson handle:** `multipart-and-resumable-uploads`

## Intuition

Think about mailing a book versus mailing a house. A single presigned PUT (Tier 3) is mailing a book: one envelope, one trip, if it gets lost you resend the whole book. That's fine for a profile photo. It is not fine for a 5 GB screen recording, a RAW photo export, or a podcast master.

For a truly large file, the right mental model isn't "one upload" — it's "move the house in labeled boxes." You split the file into numbered parts, hand each part its own truck (its own HTTP request), and let trucks travel in parallel and retry independently if one gets a flat tire. The move only "completes" when someone checks that every numbered box arrived and tells the warehouse to assemble them in order.

Everything in this lesson is that idea, worked out in engineering detail: how the parts get split, how each part gets its own signed permission slip, how failure of one part doesn't restart the whole move, how you avoid a warehouse full of abandoned boxes nobody ever finished shelving, and how the truck-tracking gets surfaced to the user as a progress bar with pause and cancel buttons.

## What's actually happening

**Why single-shot uploads fall over at scale.** A presigned PUT (Tier 3) is one TCP connection carrying the entire byte stream in one HTTP request-response cycle. That has three failure modes that get worse as size grows:

- **All-or-nothing retry cost.** If the connection drops at byte 4.9 GB of a 5 GB upload, you retry from byte 0. On a flaky connection (mobile networks, cross-continental links, hotel Wi-Fi), the probability of *completing* one giant request before *something* interrupts it approaches zero as size grows.
- **No parallelism.** One request = one connection = throughput capped by that single stream's behavior (slow-start, congestion window, a single lossy hop). You leave available bandwidth on the table.
- **Client memory pressure.** Some client-side upload paths want the whole byte range addressable at once (or at least framed as one request body), which is its own burden on constrained devices.

**The fix: split into parts.** A multipart upload breaks the file into contiguous byte ranges — "parts" — each uploaded as its own independent HTTP request, each with its own presigned URL, each retryable on its own without touching the others. The storage backend holds the parts in an uncommitted, provisional state until you explicitly tell it "these N parts, in this order, are the file — assemble them." That assembly step is the **complete** call. Nothing is downloadable, nothing is a real object, until complete succeeds.

This is not a single API — there are two dominant shapes you'll encounter:

1. **Object-storage multipart (S3-style).** You initiate an upload (get an `uploadId`), request a presigned URL *per part number*, the client PUTs each part directly to storage, storage returns an `ETag` per part, and you call `CompleteMultipartUpload` with the ordered list of `(partNumber, ETag)` pairs. Parts typically must be above some minimum size (except the last one) and below some maximum count — check your provider's current limits rather than assuming a number, they vary and change.
2. **Resumable protocol uploads (tus-style).** Instead of "one file, many independently-addressed parts," the client and server negotiate one logical upload session identified by a URL, and the client streams bytes to it starting from whatever `offset` the server last acknowledged. If the connection drops, the client does a `HEAD` request to ask "what offset are you at?" and resumes from there — no explicit part numbering, just an append-with-resume-point protocol. tus is popular because it works well for browser uploads where you don't control the storage backend's native multipart API, and open-source servers/clients implement it directly.

Both solve the same underlying problem — durable progress despite an unreliable network — with different granularity. S3-style multipart gives you coarse, parallel, independently-retried chunks. tus-style resumable gives you a single stream with a fine-grained resume point. You can even combine them: chunk a file into parts, and make each part's transfer itself resumable.

**Where the app server sits in this.** Same spine as Tier 3 — the app server never sees file bytes. What changes is that instead of signing *one* URL, it now signs *many* (one per part), and it owns a bit more bookkeeping: which uploadId belongs to which user/key, which part numbers have been acknowledged, and whether the whole thing should be considered abandoned.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App server
    participant S as Object storage

    C->>A: "I want to upload big-video.mp4, 5GB"
    A->>S: InitiateMultipartUpload(key)
    S-->>A: uploadId
    A-->>C: uploadId + planned part size

    loop for each part (parallel, N at a time)
        C->>A: sign part N (uploadId, partNumber)
        A-->>C: presigned PUT URL for part N
        C->>S: PUT part N bytes
        S-->>C: ETag for part N
    end

    Note over C: client tracks {partNumber: ETag} as parts land

    C->>A: CompleteUpload(uploadId, [{partNumber, ETag}, ...])
    A->>S: CompleteMultipartUpload(...)
    S-->>A: object created (all parts assembled, in order)
    A-->>C: "upload complete"
```
**Take-away: the app server signs many small permission slips instead of one big one, and only becomes involved again at the very end to seal the assembly.**

**Retrying a part vs. retrying the file.** If part 47 of 200 fails, you re-request a fresh presigned URL for part 47 (they expire) and re-PUT just that part's bytes. Parts 1-46 and 48-200 are untouched. This is the entire point: failure blast radius shrinks from "whole file" to "one chunk," typically tens of megabytes instead of gigabytes.

**Orphaned parts — the cost of giving up halfway.** Here's the part people forget: what if the user closes the tab at part 120 of 200 and never comes back? Those 119 uploaded parts are sitting in storage, fully paid-for bytes, attached to an uploadId that will never be completed. They are not visible as an object (incomplete multipart uploads don't show up as a normal listable file), so they're easy to forget about — but you are billed for that storage indefinitely unless you act.

The fix is a **lifecycle rule**: configure the bucket to abort (and reap) incomplete multipart uploads older than some threshold — a few days is a common choice, tuned to how long you expect a legitimate pause/resume session to last. This is a bucket-level policy, not something your app has to poll for. Treat "abort incomplete multipart uploads after N days" as a mandatory setting any time you turn on multipart, the same way you'd treat "don't leave the stove on."

```mermaid
stateDiagram-v2
    [*] --> Initiated: InitiateMultipartUpload
    Initiated --> InProgress: parts uploading
    InProgress --> InProgress: part succeeds / retried
    InProgress --> Completed: CompleteMultipartUpload
    InProgress --> Abandoned: client vanishes, never completes
    Abandoned --> Reaped: lifecycle rule (age > N days)
    Completed --> [*]
    Reaped --> [*]
```
**Take-away: an incomplete multipart upload is not "nothing happened" — it's paid-for storage that only a lifecycle rule will reclaim.**

**Pause, resume, cancel — built from the same primitives.** Once uploads are chunked with tracked state, the UX niceties fall out almost for free:

- **Progress** = bytes-acknowledged / total-bytes, computed from which parts have returned a success response. Per-part granularity gives you a smooth bar instead of a stuck-then-jump.
- **Pause** = simply stop issuing new part requests; you're not obligated to cancel anything server-side, the uploadId and already-landed parts just wait.
- **Resume** = re-list which parts already succeeded (S3 exposes `ListParts` for an uploadId; tus exposes the offset via `HEAD`) and only re-upload what's missing. Crucially, resume must survive not just a paused tab but a *closed browser and reopened one* — which means the client needs to persist the uploadId (and part progress) somewhere durable on the client side (e.g., `localStorage`/IndexedDB keyed by file fingerprint), not just in memory.
- **Cancel** = call `AbortMultipartUpload` (or the tus equivalent) explicitly. This deletes the uploaded parts immediately rather than waiting for the lifecycle rule — better for both cost and for not leaving a phantom uploadId that a stale client might try to resume into later.

> **Common misconception:** "Resumable upload" means the *server* remembers where you left off automatically, so the client can just retry naively. In reality the client is an equal partner — it must persist upload state locally and explicitly ask "what's my resume point?" A server holding parts durably does nothing for you if the browser tab that knew the uploadId is gone and no one wrote it down.

**Concurrency and ordering.** Parts can upload in parallel (that's most of the throughput win) and can even complete out of order — S3 doesn't care that part 90 finished before part 3, as long as every part number from 1 to N is present and correctly identified at `Complete` time. Concurrency also needs a cap: uploading all 200 parts of a 5 GB file simultaneously will just contend for the same last-mile bandwidth and can overwhelm a mobile connection or a constrained device; a small worker pool (handful of parts in flight at once) is the practical default.

**Part size is a real tradeoff**, not an arbitrary knob:

| Smaller parts | Larger parts |
|---|---|
| Finer-grained retry (less to redo on failure) | Fewer round-trips, less signing/request overhead |
| Smoother, more granular progress bar | Coarser progress ("stuck" then jumps) |
| More total requests → more signing calls, more per-request overhead | Fewer requests but a lost part costs more to redo |
| Better for unreliable/mobile networks | Better for fast, stable connections |
| Bounded below by provider minimums (except last part) | Bounded above by provider max part count/size |

There's no universal "right" part size — it's tuned to expected file size, network conditions, and provider limits. Don't hardcode a number without checking your provider's current constraints.

## The workflow (copy this)

1. **Decide the threshold.** Files above some size (a common line is tens of MB) go through multipart/resumable; smaller files use the simple presigned PUT from Tier 3. Don't multipart a 2 MB avatar — the overhead isn't worth it.
2. **Client requests an upload session.** App server validates the request (auth, declared size/type — same distrust as Tier 4), mints the storage key itself (never trust a client-supplied key), and calls `InitiateMultipartUpload` (or creates a tus upload resource). Persist `{uploadId, key, userId, createdAt, expectedPartCount}` server-side so you can audit/reap it later.
3. **Client chunks the file** into parts of a chosen size (last part may be smaller) and requests a presigned URL per part number from the app server — or, for tus, POSTs bytes with `Upload-Offset` headers to the single upload URL.
4. **Client uploads parts with a bounded worker pool** (e.g., a handful concurrent), collecting `{partNumber, ETag}` as each succeeds. On a part failure, retry that part alone (fresh presigned URL if expired) with backoff; don't fail the whole upload for one flaky part.
5. **Client persists progress locally** (uploadId + succeeded part list, keyed by a stable file fingerprint like name+size+lastModified or a content hash) so a page reload can resume instead of restarting.
6. **On completion**, client calls the app server with the ordered part list; app server calls `CompleteMultipartUpload` (verifying part count/order server-side, not trusting the client's claim blindly) and only *then* considers the object real — hand off to the pending→ready pipeline from Tier 5 (event-driven promotion, scanning, etc. still apply — multipart doesn't skip those steps, it just changes how bytes arrive).
7. **On explicit cancel**, call `AbortMultipartUpload` immediately and clear local persisted state.
8. **Configure a bucket lifecycle rule** to abort-and-reap incomplete multipart uploads past an age threshold, independent of whether the client ever calls cancel. This is your safety net for tabs that just vanish.
9. **Surface progress, pause, and cancel in the UI** from the part-completion bookkeeping you already have — no separate progress-tracking system needed.

## Produce the artifact

Sketch, in your own notes (pseudocode is fine, this isn't a full implementation), the state your **client** needs to persist to support resume-after-reload for one in-flight large upload. At minimum decide:

- What key do you use to recognize "this is the same file, resume it" after a reload (careful: filename alone is not unique or stable)?
- What do you store per part — just success/fail, or also the ETag, and why does the ETag matter for the final `Complete` call?
- What do you do if, on resume, the server no longer recognizes the uploadId (e.g., it was already reaped by the lifecycle rule)?

Write two or three sentences of justification for each choice. The third bullet is the one people skip — an expired/reaped uploadId must fail gracefully into "start a fresh upload," not hang or crash.

## Pitfalls

- **Treating multipart as required for every file.** It adds real complexity (client-side chunking, part tracking, a completion step). Reserve it for files large enough that single-shot retry cost is actually a problem — don't multipart a 500 KB file "for consistency."
- **Trusting the client's part list at `Complete` time.** A client claiming "here are my 200 parts" should still be sanity-checked (part count matches what you expect, part numbers are contiguous) before you call complete — a malicious or buggy client could try to assemble a truncated or reordered object.
- **Forgetting the lifecycle rule.** This is the single most common mistake in production multipart setups: abandoned uploads silently accumulate storage cost forever because nobody configured automatic reaping. Set it when you enable multipart, not after your first cost surprise.
- **Unbounded part concurrency.** Firing all parts at once doesn't parallelize better past a point — it just saturates the same pipe and can trigger rate limiting or make failures cascade together (many parts timing out simultaneously instead of a few).
- **No persisted client-side resume state.** If "resumable" only means "resume within this tab session," you haven't actually solved the durability problem — a laptop closing mid-upload is exactly the scenario resumable uploads exist for.
- **Re-signing every part URL eagerly instead of lazily.** Presigned URLs expire. If you sign all 200 part URLs upfront and the upload takes an hour due to a slow connection, early URLs may expire before they're used. Sign just-in-time, or re-sign on demand when a part actually fails with an expired-URL error.
- **Ignoring provider part-count/size limits.** Every multipart-capable backend has documented minimums (parts, except the last, usually can't be too small) and maximums (part count, total object size). Confirm current limits with your provider rather than assuming — these are provider- and version-specific facts, not something to guess at.
- **Assuming out-of-order completion is a problem.** It generally isn't for the upload itself (storage assembles by part number, not arrival order) — but your *progress bar* math and *retry* logic still need to track per-part state correctly regardless of arrival order.

## Terms used

- **Multipart upload** — splitting one file into independently-uploaded byte-range "parts," each with its own request, assembled into one object by an explicit completion call.
- **uploadId** — the identifier a storage backend issues when you initiate a multipart upload; ties all subsequent part uploads and the final completion call together.
- **Part** — one chunk of a multipart upload, addressed by a part number, uploaded via its own presigned URL.
- **ETag (per part)** — an identifier storage returns after accepting a part, required (along with the part number) in the completion call so storage can verify and assemble parts correctly.
- **CompleteMultipartUpload** — the call that tells storage "these parts, in this order, are now one real object"; nothing is a downloadable file before this succeeds.
- **AbortMultipartUpload** — explicit cancellation that deletes already-uploaded parts and releases the uploadId.
- **Orphaned/incomplete multipart upload** — parts uploaded under an uploadId that was never completed or aborted; billed storage with no corresponding visible object.
- **Lifecycle rule (multipart cleanup)** — a bucket-level policy that automatically aborts and reaps incomplete multipart uploads past an age threshold.
- **tus** — an open resumable-upload protocol built around a single upload URL, an `offset`, and `HEAD`/`PATCH` semantics for querying and resuming a transfer, independent of any specific storage backend's native multipart API.
- **Resume point / offset** — the byte or part position a client and server agree the upload has durably reached, used to decide what still needs to be sent.
- **File fingerprint** — a stable identifier (name + size + last-modified, or a content hash) a client uses to recognize "this is the same in-progress upload" across a page reload.

## Going deeper

- Read your storage provider's current documentation on multipart upload limits (minimum/maximum part size, maximum part count, maximum object size) before hardcoding any numbers — these are exactly the kind of provider- and version-specific facts that go stale.
- Look at the tus protocol specification and a client library (e.g., `tus-js-client` or `uppy`, which wraps tus) to see resumable upload implemented end-to-end without a proprietary cloud API.
- Read your storage provider's lifecycle-rule documentation specifically for "abort incomplete multipart uploads" — configure this before you ship multipart in production, not after.
- If you use a pre-built uploader widget (Uppy, Filestack, etc.), study how it separates "chunking strategy" from "transport" (tus vs. S3 multipart vs. plain PUT) — that separation is the same one this lesson describes conceptually.

## Check yourself

1. Why does splitting a file into parts reduce the *cost* of a network failure, not just the *chance* of one?
2. What's the difference between pausing an upload and cancelling it, in terms of what actually happens server-side?
3. Why is a bucket lifecycle rule for incomplete multipart uploads described as mandatory rather than optional?
4. A client persists its uploadId and reloads the page a week later to resume. What's likely to have happened to that uploadId, and how should the client handle it?
5. Why can't the client safely skip persisting per-part ETags and just re-derive them at `Complete` time?

<details><summary>Answers</summary>

1. Without splitting, a network failure mid-transfer forces a full retry of the entire byte stream — the cost of failure scales with total file size. With parts, a failure only invalidates the one part in flight (tens of MB, not gigabytes), so the *cost* of any single failure is bounded and small, even though failures can still happen just as often.
2. Pausing simply stops issuing new part-upload requests — the uploadId and already-landed parts remain untouched, ready to resume. Cancelling explicitly calls `AbortMultipartUpload` (or the tus equivalent), which deletes already-uploaded parts server-side and releases the uploadId immediately, rather than waiting for a lifecycle rule to eventually reap it.
3. Because incomplete multipart uploads are easy to create (any abandoned tab, crashed client, or app bug leaves one) and are billed storage that doesn't show up as a normal listable object — they're invisible cost that accumulates silently. A lifecycle rule is the only mechanism that reliably reclaims them regardless of whether the client ever calls cancel or the app ever notices.
4. If the app's abort-incomplete-multipart-uploads lifecycle threshold is shorter than a week, the uploadId has likely already been reaped by storage and no longer exists. The client should attempt to resume, detect the "uploadId not found" failure gracefully, and fall back to starting a fresh multipart upload — not hang, crash, or silently lose the user's progress without explanation.
5. The final `CompleteMultipartUpload` call requires the exact `{partNumber, ETag}` pairs storage returned when each part was accepted, so storage can verify and assemble the object correctly. ETags aren't something the client can recompute locally (they're storage-backend-generated, tied to how that part was stored) — losing them means the client can't complete the upload even though the bytes are already sitting in storage, forcing a full re-upload of every part.

</details>

## TL;DR

- Beyond a size threshold, split uploads into independently-signed, independently-retried **parts** instead of one giant request — failure cost shrinks from "whole file" to "one chunk."
- Two dominant shapes: object-storage multipart (S3-style, part-numbered, `Complete` call assembles) and tus-style resumable (single stream, offset-based resume via `HEAD`).
- The app server signs many small presigned URLs (or manages a tus session) instead of one big one; it still never touches file bytes.
- Nothing is a real, downloadable object until the explicit completion call succeeds — uploaded-but-uncompleted parts are provisional.
- **Abandoned multipart uploads cost real money** and don't show up as normal files — a bucket lifecycle rule to auto-abort them past an age threshold is mandatory, not optional.
- Progress, pause, resume, and cancel are all built from the same per-part success bookkeeping — no separate tracking system needed.
- Resume must survive a closed tab, which means the client persists uploadId + part state locally, not just in memory — and must handle "the server no longer knows this uploadId" gracefully.
- Part size is a real tradeoff (smaller = smoother progress and cheaper retries, larger = fewer requests) bounded by provider-specific minimums and maximums — verify current limits rather than assuming.
- Cap upload concurrency; don't trust a client's completion claims blindly — sanity-check part count and order server-side before completing.
