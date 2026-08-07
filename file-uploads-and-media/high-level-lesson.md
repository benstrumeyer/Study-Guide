# File Uploads & Media — The Complete Mini-Course

> Standalone. Read top to bottom, then use it as the spine for spoken Q&A — every term is defined where it first appears.

**The governing idea, held through all ten parts:** your app server should never touch the bytes. It authorizes, validates, signs, and orchestrates — but the client uploads directly to storage, and a CDN serves directly from storage. Everything here is what you build once the bytes stop flowing through your own code: how you hand out that permission safely, how you check what landed without ever seeing it in transit, how you keep it quarantined until proven safe, how you turn one original into the many forms an app serves, and how you serve it back out fast, privately, without going bankrupt on bandwidth.

Ten parts, one per rung. Each gives you the mental model, a worked example, and a short self-quiz. Say your answers out loud before checking — that's the point of a voice companion.

---

## Part 1 — Files Aren't Form Fields

### The Handle

A text field is small, bounded, instant. An uploaded file is categorically different: a stream of *arbitrary bytes* — possibly hundreds of megabytes, possibly hostile — carried alongside self-declared metadata (filename, claimed `Content-Type`, claimed length) that a client can set to anything. Route that stream through the same handler that parses a form post and you've signed up for a problem whose size you don't control and whose contents you haven't inspected.

### The Mechanism

A browser packages the file into a `multipart/form-data` request body. The naive app server receives that on a normal HTTP handler and has to *buffer* the whole body — into memory, or spooled to disk — before it can write it anywhere permanent. Play out concurrency: each in-flight upload holds memory roughly proportional to its size for the entire transfer duration. A phone on hotel Wi-Fi uploading 200 MB might take minutes, and for those minutes a worker thread is pinned babysitting one slow connection, unavailable to anyone else. Fifty concurrent uploads and your API tier becomes an upload relay with a hard ceiling that has nothing to do with your real business-logic capacity.

You also slam into walls put there deliberately by other engineers: body-size limits at your load balancer, gateway/idle timeouts, body-parser memory caps. You can't raise these arbitrarily — the same limits protecting you from slow uploads are protecting you from someone sending an effectively infinite body to exhaust memory.

Where do buffered bytes rest? Three candidates, two of them traps. **Local disk** feels simplest and is wrong twice over: deploys are ephemeral (disk wiped on restart/redeploy), and once you run more than one app instance, a file written by instance A is invisible to instance B. **A database blob column** avoids the multi-instance problem but bloats rows, backups, and every query that has to skip past megabytes it doesn't need. **A remote object store** — bytes living entirely outside your app's process and disk — is the answer the rest of this guide builds on.

### Worked Example

`POST /api/users/me/avatar`, multipart body, handled inline. An 80 MB upload from slow mobile data: the body parser buffers tens of megabytes per in-flight request; the transfer takes 90 seconds, pinning one worker in a pool of 20 for that whole time. Twenty simultaneous avatar uploads saturate the entire pool with nothing but multipart parsing — logins and page loads queue behind them or time out. The bytes land on local disk at `/var/app/uploads/avatar-42.jpg`. Fifteen minutes later a routine deploy restarts the container. The file is gone; nothing noticed.

### Check Yourself

1. Why does buffering an upload in memory create a problem that scales with *concurrency*, not just file size?
2. Name the two failure modes of local-disk storage, and why each worsens with more than one app instance.
3. What do request-size limits and timeouts actually protect against, and why can't you just raise them?

<details><summary>Answers</summary>

1. Each concurrent upload holds memory and pins a worker for its whole transfer — fifty concurrent slow uploads means fifty workers tied up simultaneously, exhausting the pool and starving every other request type.
2. Ephemeral disks are wiped on restart/redeploy, so nothing written there is durable; and a file written by the instance that handled the upload is invisible to a different instance handling a later read. Both worsen with scale because you don't control which instance serves which request.
3. They protect against unbounded resource consumption — a body-size cap stops an effectively infinite body from exhausting memory, a timeout stops a connection held open forever. Raising them just enlarges the vulnerability window; you're still buffering arbitrary bytes through your own process either way.

</details>

---

## Part 2 — The Bucket Model

### The Handle

Object storage — S3 and its equivalents (GCS, Azure Blob, R2, MinIO) — is where user files belong. Internalize its model precisely: buckets, keys, objects, content-type, private-by-default, durability vs. availability, and deliberate key design.

### The Mechanism

A **bucket** is a top-level container. Inside it every file is an **object**, addressed by a **key** — a string like `users/42/avatars/9f3c1a.jpg` that *looks* like a path but isn't: object storage is a flat namespace, a key-value map from string to bytes. Slashes are pure convention; there's no folder object created or deleted independently of what appears "inside" it — prefix-listing works efficiently, but folder-level operations don't exist.

Each object is bytes plus **metadata**, the most consequential being `Content-Type` — later dictating whether a browser renders inline, plays, or downloads. Set it deliberately; never trust the client's claim (Part 4).

Objects are **private by default**. Grant access explicitly, and the mature way to grant *temporary, scoped* access is a **signed link** (Part 3 for writes, Part 9 for reads) — not flipping a whole bucket public, which grants blanket access forever.

Two properties are easy to conflate. **Durability** is the promise the store won't *lose* your bytes — typically "eleven nines," achieved by replicating across devices and facilities. **Availability** is whether you can *reach* the object right now. A store can be extremely durable (bytes safe, replicated) while briefly unavailable (a regional blip). "Durable" doesn't mean "always up."

Because the key is your only handle, design a **key naming scheme** on purpose. Cardinal rule: **never let the user's filename become the key.** Two users uploading `photo.jpg` collide or overwrite; a crafted filename (`../../other-user/secret.jpg`) invites path-traversal tricks. Mint your own key server-side — `{tenant-or-user-id}/{purpose}/{uuid}.{ext}` — and store the human filename separately as display-only metadata. Good key design also sets up lifecycle rules and access boundaries (Part 10): "everything under `users/42/`" is a query the store already understands.

### Worked Example

A social app: bucket `app-media-prod` with three prefixes — `avatars/{user_id}/{uuid}.jpg` (public-ish, CDN-cacheable), `attachments/{conversation_id}/{message_id}/{uuid}.{ext}` (private, scoped to conversation membership), `reports/{tenant_id}/{report_id}.pdf` (private, server-generated). Metadata on each: validated `Content-Type`, `original-filename` (display only), `uploaded-by`, `uploaded-at`. The key alone encodes the authorization boundary — you can tell which conversation an attachment belongs to just from its key, which is exactly what the access-check code needs when minting a signed URL later.

### Check Yourself

1. Why is "the key looks like a path" useful but misleading if taken literally?
2. Name two concrete failure modes of using the client's filename as the storage key.
3. Explain durability vs. availability with a scenario where a store is highly durable but briefly unavailable.

<details><summary>Answers</summary>

1. Slashes are just characters — no folder object exists independently. Prefix listing is efficient, but there's no folder-level create/delete/rename to rely on.
2. Collisions/overwrites between users with the same filename; path-traversal injection if any code naively concatenates the filename into a path. Both are eliminated by server-minted keys.
3. Durability is the probability bytes are never lost, via physical replication. Availability is whether you can fetch right now. A regional network issue can make an object briefly unreachable while every replica remains intact — the two are independent.

</details>

---

## Part 3 — Presigned URLs: Bytes Off Your Server

### The Handle

The spine of the subject. The app server holds storage credentials; the client never does. It signs a **presigned URL** — a URL with a cryptographic signature granting narrow, time-limited permission to write *one specific key* — and hands it to the client, who uploads directly to storage. Your app server's code is never in the data path.

### The Mechanism

Think permission slip, not courier. The naive model makes your server the courier — receiving the package, carrying it to the warehouse. Presigning instead writes a slip: "this caller may drop this package at this location, before this time, nowhere else." The caller delivers it themselves.

Mechanically: storage APIs are HTTP requests authenticated by a signature computed from a secret key. Normally your backend computes that signature at request time, secret never leaving the process. A presigned URL is that same signature computed *in advance*, for a request *someone else* will make, handing over the URL (never the secret). The provider independently recomputes the expected signature and compares; if it matches, it honors the request — no idea who the caller "really" is beyond "held a URL signed by someone with the key." Signing is delegable; the secret is not. That's the entire trick.

What makes delegable safe is what's encoded in the signature: the exact **key**, so the client can't redirect the write; the **method** (typically `PUT`), so the URL can't be repurposed for delete or list; a short **expiration** (minutes, not hours — every minute it survives is a minute a leaked URL in browser history or a proxy log stays usable); and optional **conditions** — expected `Content-Type`, a `Content-Length` ceiling — enforced by storage itself, not your app code.

The flow, three steps. **First**, the client asks your API to start an upload (filename, claimed type, claimed size); your server checks auth, checks the claimed type/size against an allowlist, mints a storage key itself (never client-supplied), records a **pending** row, and returns a scoped presigned URL. **Second**, the client `PUT`s bytes straight to storage against that URL — no app-issued auth header, just the embedded signature. **Third**, your server learns completion either via client callback ("I'm done") or a storage event (Part 5) — the latter trustworthy because it comes from the store observing reality, not a client that could crash or lie.

The sentence that reorganizes everything downstream: because bytes bypassed your server, **you have not validated them.** You own a file your code has never inspected — not its true type, size, or content. That gap is the entire subject of Part 4.

Two shapes exist: **presigned PUT** (one URL, one `PUT` with the whole body — what this guide assumes) and **presigned POST** (a URL plus signed form fields for a browser `<form>`, letting you declare a richer policy — size ranges, required fields — declaratively). Both accomplish the same goal.

### Worked Example

Avatar slot. Client calls `POST /api/uploads/request {filename: "vacation.jpg", contentType: "image/jpeg", size: 2114302}`. Server checks auth, allowlist, size ceiling; mints `key = users/123/avatars/{uuid}.jpg`; presigns a `PUT` with `expires_in=300` and conditions pinning `Content-Type: image/jpeg` and a `Content-Length-Range (0, 10_000_000)`; inserts `status="pending"`; returns `{uploadUrl, key}`. Client does `fetch(uploadUrl, {method: "PUT", headers: {"Content-Type": "image/jpeg"}, body: file})` — the header must match the signed condition byte for byte, or storage 403s with a signature mismatch (the single most common first-integration bug). Client calls `POST /api/uploads/complete {key}` as a hint. Proof this is the real mechanism: kill the app server right after step one — the upload still succeeds, because storage never needs it again.

### Check Yourself

1. Why is signing delegable but the secret key not?
2. What does a presigned URL's signature guarantee, and — critically — what doesn't it guarantee?
3. Your server crashes after signing but before the client PUTs. Does the upload still succeed? Why?

<details><summary>Answers</summary>

1. A signature is computed *from* a secret, not the secret itself — handing one out for one narrow scoped request reveals nothing about the underlying key.
2. It guarantees the request matches what was authorized at signing time (key, method, embedded conditions). It does not guarantee anything about what's actually *inside* the bytes — a client can PUT arbitrary content under a spoofed `Content-Type`.
3. Yes. The signature was already embedded in the URL; the provider verifies it independently. Your server's job in the data path ends the instant it returns the signed URL.

</details>

---

## Part 4 — Validating What You Never Saw

### The Handle

Every fact the client attached is attacker-controlled — filename, extension, declared `Content-Type` are just strings. `cat.jpg` labeled `image/jpeg` can be an executable, an HTML/JS payload, or a zip bomb. Verify the *real* type from the bytes, enforce size twice, and accept that none of this can happen synchronously — at sign time the file doesn't exist yet.

### The Mechanism

Verifying real type means reading **magic bytes** — a signature at the file's start baked into the format spec, independent of any claim. JPEG starts `FF D8 FF`; PNG starts `89 50 4E 47...`; PDF starts `%PDF-`. You can't fake these without producing a file that no longer parses as that format. Match against an *allowlist* for the upload slot; reject anything else, regardless of declared type.

Size gets enforced **twice**, deliberately redundant, because the mechanisms fail differently. First, a *condition on the presigned URL itself* (`Content-Length-Range`) so storage refuses an oversized `PUT` before it completes. Second, a *post-landing check* re-reading the object's actual size from storage metadata — catching a misconfigured presign call, a provider quirk, or a multipart path (Part 7) that doesn't route through the same single-PUT condition. Belt-and-suspenders is cheap; a single point of failure on something security-relevant is not.

Filenames get discarded for storage purposes entirely. Minting your own key (Part 2) instead of deriving one from the client's filename defuses path traversal (`../../etc/passwd`), overwrite attacks, and encoding tricks (double extensions like `photo.jpg.exe`) in one stroke — none have anywhere to land if the filename never becomes an addressable path.

The structural point that reorganizes everything downstream: because bytes go straight to storage and never cross your server, **all content validation has to happen after the upload completes**, against the object as it actually sits in the bucket. There is no request in flight at the moment the file becomes inspectable, so validation can't be a synchronous step on the presign request — it has to be triggered by something that fires once the upload is genuinely done. Building that trustworthy "done" signal is Part 5.

### Worked Example

Avatar slot spec. Allowlist: `image/jpeg|png|webp`, detected by matching the first 12 bytes against a hardcoded magic-byte table. Size: `Content-Length-Range (0, 10_000_000)` on the presign call, plus a post-landing re-check of `ContentLength`. Filename: `vacation.jpg` stored only as `original_filename` metadata; the real key is `users/123/avatars/{uuid}.jpg`, with `.jpg` derived from the *validated* magic-byte result, not the client's extension. Why none of this runs in the presign request: at that moment only a *claim* about a file exists, not the file itself.

### Check Yourself

1. Why are magic bytes a structurally stronger signal than the declared `Content-Type`?
2. Why check size again after landing if you already set a signed `Content-Length-Range`?
3. Why can't content validation run inside `/uploads/request`?

<details><summary>Answers</summary>

1. Magic bytes are part of the format's spec — a valid JPEG must start `FF D8 FF`. A `Content-Type` header is just a string the client chose; nothing requires the bytes after it to match.
2. The two checks are enforced by different systems at different times and can fail independently — the signed condition depends on correct configuration and provider enforcement on every path (which multipart may bypass); the post-landing check is an independent verification of the object as it actually exists.
3. At that moment only the client's *claims* exist — no bytes have reached anywhere your code can inspect, since the transfer happens afterward directly against storage.

</details>

---

## Part 5 — From Upload to Event to Job

### The Handle

Once validation, scanning, and processing all happen *after* the transfer, two problems follow: how do you reliably learn an upload finished, and where do you do the work without blocking on it? A storage event triggers an enqueued job, run against an explicit state machine where nothing is servable until the final state.

### The Mechanism

Two signals, unequally trustworthy. The **client callback** ("I'm done") is convenient but a liar's channel — the client can crash, lie, or never call. The **storage event notification** (an S3 "object created" event or equivalent webhook) is structurally more trustworthy because it originates from the system that is the source of truth about whether bytes exist. Mature systems treat the event as real and the callback as a pure UX optimization — instant feedback, never load-bearing for anything security- or correctness-sensitive.

On that signal, **don't do the work inline** — **enqueue a job**, handing it to background workers so slow, unpredictable work (a scan, a transcode) never blocks the request/response cycle.

Model the file's life as a **state machine**: `pending` (URL issued) → `uploaded` (event fired) → `validating` (Part 4) → `scanning` (Part 6) → `processing` (Part 8) → `ready` (may be shown to users), with `failed`/`quarantined` as terminal side-branches any stage can hit. The cardinal rule: **nothing is exposed until it reaches `ready`.** A half-scanned file is not "mostly done" — it's an unvalidated object sitting in a bucket.

Queues offer **at-least-once delivery** — a job might run twice on redelivery. Every stage therefore needs to be **idempotent** (rerunning produces the same end state, not duplication or corruption), **retryable** (transient failures back off and retry), and **dead-letterable** (a job that can't get through after reasonable retries surfaces to a human instead of looping forever or vanishing).

### Worked Example

Message-attachment pipeline. `pending`: presigned URL for `attachments/{conv_id}/{msg_id}/{uuid}.pdf`. Trigger to `uploaded`: an `ObjectCreated` event via SQS flips the row. Trigger to `validating`: enqueues a magic-byte/size job; pass → `scanning`, fail → `failed`. Trigger to `scanning`: malware scan; clean → `processing`, infected → `quarantined` (object deleted, done). Trigger to `processing`: thumbnail job (skipped for PDFs); success → `ready`. Gate before `ready`: every prior stage must report success. Idempotency: if the scan job runs twice, the second run re-scans the same key, produces the same verdict, writes the same transition — keyed by object identity, not "an event happened."

### Check Yourself

1. Why is a storage event more trustworthy than a client callback, and what's the callback still good for?
2. State the cardinal rule; what breaks if you serve a file at `uploaded` instead of `ready`?
3. What three properties does at-least-once delivery force on every stage, and what does each protect against?

<details><summary>Answers</summary>

1. It originates from the store observing reality, not a client that can crash or lie. The callback remains useful as instant UX feedback but never as an authoritative signal.
2. "Nothing is exposed until `ready`." Serving at `uploaded` means exposing an object that hasn't been validated, scanned, or had required derivatives generated — access to something never verified safe or complete.
3. Idempotent (duplicate delivery doesn't corrupt or double-create), retryable (transient failures back off rather than hard-failing), dead-letterable (unrecoverable jobs surface to a human instead of looping or vanishing).

</details>

---

## Part 6 — Quarantine and Scan

### The Handle

Passing Part 4's format/size checks doesn't mean a file is *safe* — only structurally what it claims to be. Safety is answered by quarantine (a physically enforced holding area) and scanning before anything is promoted to servable status.

### The Mechanism

A hospital doesn't hand a "biological sample" package straight to a bedside nurse — it goes to receiving, gets tested, and only then moves inward. A file can pass every structural check and still carry a virus appended after valid image data, or be a perfectly valid SVG (just XML) that's also a script stealing session cookies on render, or a valid ZIP that decompresses to fifty terabytes.

**Why a separate quarantine bucket, not a status flag?** A flag is a promise every future code path must remember to check — a new feature, a debug script, a misconfigured CDN can all forget. A physically separate bucket (or prefix with a policy denying public/CDN access) makes the guarantee infrastructure-enforced: even if application code forgets, the unscanned object is *physically unreachable*. That's defense in depth.

So: uploads land in quarantine with no public/CDN access. A scan job (same event pattern as Part 5) fetches the object, runs a **malware scanner** (ClamAV or commercial, matching known-malicious signatures), and on *clean* **copies** — not moves — it to production; on dirty, deletes the quarantine copy and marks `rejected`. Copying keeps the quarantine copy independently auditable until the production copy is confirmed.

Be precise about what signature matching catches: known malware, renamed executables, malicious macros. It does **not** catch zero-days; a file that's valid and non-malicious *in isolation* but dangerous *because of how you serve it* (an SVG with `<script>` isn't "infected" — it's doing exactly what the spec allows); decompression bombs (not malware, an amplification attack); or anything scanned before real decoded content exists, like an encrypted archive.

**XSS-via-served-file** is the hazard engineers most often miss. SVG is XML and can contain `<script>`, `onload=`, `<foreignObject>` embedding HTML. If a browser renders it with a permissive content-type, the script runs *in the security context of whatever origin served it* — which is why serving-origin choices (Part 9) are a security decision. Mitigations, stacked: serve from a **separate cookieless subdomain** (`usercontent.example.net`) so a script has zero access to app session cookies; set `Content-Type` from your validated result, never the client's claim; `Content-Disposition: attachment` for anything not meant to render inline; `X-Content-Type-Options: nosniff` so the browser can't override your declared type; and for SVG, sanitize (strip scripts/handlers/foreign-objects) or reject outright — a sanitizer produces a new file you trust because you built it.

**Decompression bombs**: a small file engineered to expand enormously on decode — nested ZIPs, or a "pixel bomb" whose declared dimensions decode to a memory-exhausting bitmap. Defenses: check declared dimensions/entry counts *before* full decode and reject anything absurd; cap decoded output size and abort a stream that exceeds it; run decoding in an isolated, resource-limited worker so a bomb kills one disposable box, not your whole fleet.

**Fail closed, not open.** If the scanner is down or an archive is unscannable, stay in a non-ready state and retry with backoff — never silently default to `ready`. An attacker who can knock over your scanner shouldn't thereby get a bypass.

### Worked Example

Attachment pipeline extended. Two buckets: `attachments-quarantine` (no public/CDN grant, verified as IAM policy) and `attachments-prod`. An `ObjectCreated` event enqueues a scan job in an isolated container. ClamAV match → `rejected`, quarantine copy deleted. Clean scan → format-specific checks: re-verify magic bytes; SVG gets sanitized or rejected; image dimensions checked before decode. All pass → copy to prod, `status=ready`, delete quarantine copy. Serving time, independently: `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff` always, cookieless origin — worth having even with a flawless scanner, since it covers hazard classes the scan step didn't anticipate.

### Check Yourself

1. Scanner reports clean — safe to render inline? Justify precisely.
2. Why copy quarantine→production instead of flipping a status flag in place?
3. Scanner times out from overload — what happens to the object's status, and why does the alternative create a hole?

<details><summary>Answers</summary>

1. Not necessarily — signature matching says nothing about format-native hazards like an embedded SVG `<script>`, which is non-malicious-by-signature but dangerous to render. Need separate format-hazard defenses too.
2. A flag is a promise every future code path must remember; a separate bucket with its own policy makes "unscanned is unreachable" infrastructure-enforced rather than convention-dependent, and copying keeps the quarantine copy auditable until production is confirmed.
3. Stays non-ready, retried with backoff — never defaults to `ready`. Failing open means an attacker's cheapest move is to overload the scanner to bypass it entirely.

</details>

---

## Part 7 — Big Files: Multipart and Resumable Uploads

### The Handle

A single `PUT` of a large file is a bet you'll lose: a multi-minute transfer trips timeouts, a dropped connection loses *all* progress, a huge body strains buffers. **Multipart upload** splits the file into independently-uploaded, independently-retried parts — and is also what makes real upload UX (progress, pause/resume, cancel) a direct consequence of how bytes move, not decoration.

### The Mechanism

The client **initiates** a multipart upload against a key and gets an **upload ID**. It splits the file into **parts** (several MB each, providers enforce a minimum around 5 MB except the last), uploads them individually tagged with the upload ID and part number. Parts upload **in parallel** and retry independently — one flaky part doesn't touch parts that already succeeded. Each successful part returns an **ETag**, collected and supplied in the final **complete** call, which tells the provider which parts, in what order, to stitch into one object. Parts carry checksums so corruption is caught at completion, not silently assembled.

Cost footnote: an abandoned multipart upload leaves its already-uploaded parts sitting in the bucket as **orphaned parts you're billed to store**. The fix is a **lifecycle rule** (Part 10) that auto-**aborts incomplete multipart uploads** after a window (a day, a week), reclaiming the storage.

The UX payoff is the mechanism, viewed from the client side. **Progress**: truthful, because discrete parts are individually tracked. **Pause/resume**: completed parts are already durably stored; the client stops sending new parts to pause, and on resume queries which part numbers already landed and sends only the rest. **Cancel**: calls abort-multipart-upload, discarding every uploaded part immediately rather than waiting for a lifecycle rule.

**tus** and similar resumable protocols formalize this into a standardized HTTP handshake: create an upload resource, send chunks with an offset header, query the server for "how many bytes have you received" to resume precisely — the mechanism that lets a phone losing signal at 80% resume from 80% instead of restarting.

### Worked Example

2 GB video, flaky mobile connection. Key `videos/{user_id}/{uuid}.mp4`; server initiates, returns upload ID plus presigned URLs per part. Part size 8 MB (~250 parts) — small enough that losing one costs only 8 MB of retransmission. Client runs 4 concurrent part uploads, each retrying independently. On all ETags collected, completes with the ordered list. Lifecycle rule: any multipart upload incomplete after 24 hours auto-aborts. UX: progress bar shows `parts_confirmed/total`; pause/resume works because the client persists which part numbers succeeded and only re-sends the gaps; cancel calls abort-multipart-upload directly.

### Check Yourself

1. Why doesn't one failed part require retrying the whole file, and what tracking makes that work?
2. What goes wrong cost-wise if a client abandons a multipart upload with no lifecycle rule, and what fixes it?
3. What does the client need to know to resume correctly, and which mechanism supplies it?

<details><summary>Answers</summary>

1. Parts are tracked and retried independently under a shared upload ID; the client tracks which part numbers have confirmed ETags so it knows exactly what still needs (re-)sending.
2. Already-uploaded parts remain stored indefinitely, incurring cost with no finished object. A lifecycle rule auto-aborting incomplete uploads after a reasonable window reclaims that storage.
3. Which part numbers already succeeded, so it re-sends only the missing ones; tus formalizes this by letting the client query the server's received-offset instead of tracking purely client-side.

</details>

---

## Part 8 — Making Derivatives

### The Handle

Apps rarely serve the exact uploaded file — they serve *derivatives*: thumbnails, responsive variants, modern formats with fallbacks, video bitrate ladders. Generating these is an async, fan-out stage with two non-negotiable disciplines: deterministic, idempotent keying, and always retaining the pristine original.

### The Mechanism

For images: **thumbnails** and **responsive variants** at several widths, so a phone displaying at 300px isn't forced to download a 4000px original. **Transcoding** to WebP/AVIF for better compression, with JPEG/PNG fallback. **EXIF stripping** — for two distinct reasons: privacy (EXIF often carries GPS coordinates you shouldn't leak) and correctness (the orientation flag must be read and *applied* so sideways photos render right-side up, then the rest is discarded).

For video: **transcoding** into a **bitrate ladder** of renditions (e.g., 360p/1 Mbps, 720p/3 Mbps, 1080p/6 Mbps) packaged for **adaptive streaming** (HLS/DASH), letting a player switch renditions as bandwidth changes.

The central decision is **when**. **Pre-generating** at upload time gives fast serves forever but spends compute/storage on variants nobody may ever request. **On-the-fly**, cached on first request, is cheap at rest but pays a slow first hit and needs a caching layer. Neither is universally right — a photo feed where nearly every upload gets viewed at multiple sizes leans pre-generate; a rarely-reopened document-preview feature leans on-the-fly.

Two disciplines regardless of timing, because this stage inherits at-least-once queue semantics. **Deterministic keying**: a derivative's key should be a pure function of the original's identity plus transform parameters (e.g., `derivatives/{original_key_hash}/w400.webp`) — this makes the stage **idempotent**, since a redelivered job overwrites the same key instead of creating a duplicate under a new random key. **Always keep the pristine original** untouched — every derivative is disposable; if you add a size, switch formats, or find a resizer bug, you regenerate from the original rather than compounding lossy transforms.

### Worked Example

Photo-sharing feature. Derivatives: `w200.webp`, `w800.webp`, `w200.jpg`, `w800.jpg`. EXIF stripping runs first: apply orientation, then discard GPS/camera metadata from every derivative. Timing: pre-generate on `ready`, because nearly every photo is viewed in-feed and often full-screen within minutes — eager cost beats slow first-view latency. Key: `derivatives/{sha256(original_key)}/w200.webp` — a redelivered job recomputes the identical key and overwrites cleanly, no orphaned duplicates.

### Check Yourself

1. Give the two distinct reasons for stripping EXIF, and why resizing alone doesn't cover one of them.
2. What breaks if a derivative key includes a random UUID instead of being deterministic?
3. Name a product favoring pre-generation and one favoring on-the-fly, and the traffic-shape difference driving the choice.

<details><summary>Answers</summary>

1. Privacy (GPS/camera metadata leakage) and correctness (orientation flag must be applied). Resizing alone doesn't touch metadata or orientation — those need explicit processing.
2. A redelivered job would generate a *second* derivative under a *new* key, indistinguishable from a legitimate one — duplicate storage, no reliable overwrite path when regenerating.
3. A photo feed (near-100% of uploads get viewed at multiple sizes) favors pre-generation; a document-preview feature (most documents never reopened) favors on-the-fly with caching. The driver is the fraction of uploads whose derivatives actually get requested.

</details>

---

## Part 9 — Serving Private Bytes at the Edge

### The Handle

Performance and access control must be solved together. A CDN caches bytes near users and shields the origin — but for *private* media, the edge has to enforce access without calling back to your app on every request, which is what signed URLs/cookies are for.

### The Mechanism

A **CDN** caches objects at edge locations near users. The **cache key** (typically the URL) decides what counts as "the same object"; `Cache-Control` headers set how long the edge holds a copy. The cleanest pattern is **immutable/content-addressed** URLs — a URL embedding a hash or version of the content, so a change produces a *new* URL and the old one keeps serving old-but-still-accurate bytes forever, harmlessly. This mostly sidesteps **cache invalidation** — the fiddly process of actively telling edges "purge this."

For **private** media the sound-contradictory-but-isn't answer is **signed URLs/cookies**: time-limited, cryptographically signed grants the CDN edge can validate on its own, no call back to your app per request. The discipline: **authorization** happens in **your app, at issue time** (does this user own/belong-to this object — checked once, and only if it passes, a short-lived signed URL is minted). **Enforcement** happens at **the edge, on the signature alone** (valid and unexpired → serve; otherwise refuse) — trusting the app already did the real check. Keep expiries short, same reasoning as Part 3: a leaked URL (browser history, a screenshot, a referrer leak) stays exploitable for its whole remaining window.

Video needs HTTP **range requests** — fetching/seeking specific byte ranges instead of the whole file, both storage and CDN passing them through so scrubbing works. Defend against **hotlinking** (other sites embedding your media, consuming your bandwidth) and **signed-URL replay** — short expiries are the primary defense; referrer/origin checks are a secondary one.

"Private file behind a public CDN" is a real, solvable design: cleanly separate *where you decide* (app, at mint time) from *where you enforce* (edge, per request).

### Worked Example

Public photos: `cdn.example.com/photos/{content-hash}.webp`, `Cache-Control: max-age=31536000, immutable` — a changed photo gets a new hash and URL, no invalidation needed. Private attachments: opening a conversation triggers a server-side membership check; on pass, a 5-minute signed URL is minted per attachment. The edge validates signature/expiry with no app call-back. Video is served with range-request support end to end so scrubbing works. A leaked signed URL is only exploitable for 5 minutes; reopening the conversation mints a fresh one.

### Check Yourself

1. Why isn't "private file behind a public CDN" a contradiction — what does the app check, and what does the edge check?
2. Why do immutable URLs largely eliminate active invalidation?
3. Why does video specifically need range-request support?

<details><summary>Answers</summary>

1. The app checks *authorization* once, at mint time, using full stateful knowledge. The edge checks only *signature validity and expiry* — a cheap, stateless check trusting the app's prior decision.
2. The URL changes whenever content changes, so an edge still serving the old URL is, by construction, correctly serving old-but-accurate bytes — nothing is ever stale relative to what its URL represents.
3. A player needs to seek to arbitrary points without downloading everything before that point — range requests fetch just the needed byte range.

</details>

---

## Part 10 — Lifecycle, Cost, and the Whole System

### The Handle

Composition and consequence: assemble everything into one system whose failure behavior *and cost* you can defend at a whiteboard. Storage lifecycle and cost move from background to front, and the master skill is narrating the whole failure surface with the mechanism that contains each piece.

### The Mechanism

**Storage lifecycle** has four jobs. **Transition rules** move cold objects to cheaper **archival storage classes** — a great trade for something generated once, downloaded once. **Expiration rules** delete temporary artifacts (surviving quarantine copies, staging objects) after a window. **Orphan reaping** cleans up objects that lost their reason to exist: a derivative whose original was deleted, an upload stuck below `ready` because its job died without a dead-letter path, abandoned multipart parts a lifecycle abort didn't reach. **Retention/deletion obligations** — GDPR erasure, legal holds, industry retention minimums — must be modeled explicitly, since "delete after 90 days" and "retain financial records seven years" can directly conflict if you haven't reasoned about which objects each rule covers.

The sharp corner: deletion must **cascade** — original, every derivative, and CDN caches. Delete only the origin and a CDN edge under a year-long `Cache-Control` keeps serving it; "we deleted it" becomes a claim you can't back up under audit. Partial deletion looks completed only from inside your database.

**Cost** reliably surprises teams, because intuition points at the wrong line item. Storage-at-rest is usually cheap, especially with archival tiers. What dominates is **egress and CDN bandwidth** — a photo stored once but viewed ten thousand times costs little to store and a lot to serve, repeatedly. This reframes two earlier mechanisms as cost architecture: a **CDN** reduces origin egress by absorbing repeat requests at the edge; **content-addressed deduplication** — hashing incoming bytes and storing identical content once — directly cuts storage and serving for popular shared content.

Mastery is narrating the whole failure surface with the containing mechanism, without hesitation: abandoned upload → pending-timeout + multipart-abort (Parts 5, 7); forged content-type → magic-byte validation (4); malware → quarantine-and-scan (6); decompression bomb → bounded resource-capped processors (6); served-file XSS → sandbox domain + headers (6, 9); orphaned parts/derivatives → lifecycle reaping (this part); stale cache → immutable URLs (9); leaked private link → short signed-URL expiry (9); runaway spend → egress-aware serving, dedup, cost dashboards (this part).

Two more disciplines: **observability** — upload success rate, pipeline latency/backlog depth, scan/transcode failure rates, cost-per-file. **Backpressure** — a traffic spike or wedged transcoder should degrade gracefully (queue grows, uploads still accepted) rather than collapse or silently skip stages.

The senior judgment call: state which residual risks you've *chosen* to accept, and why, plus the trigger that would make you revisit each — the moderation you're not doing yet, the retention window kept a little longer than strictly necessary, the derivative formats skipped for now. A system with zero stated residual risk hasn't been examined honestly enough — every real system has tradeoffs; naming yours on purpose is the mark of seniority.

### Worked Example

A document-sharing attachment system, as you'd present it to a skeptical principal engineer. Path: presigned PUT into quarantine (3) → magic-byte/dual size validation (4) → event-triggered scan in an isolated worker (5, 6) → deterministically-keyed PDF-preview generation (8) → signed-URL serving from a cookieless subdomain, 10-minute expiry (9). Lifecycle: incomplete multipart uploads abort after 24 hours; quarantine objects surviving 48 hours alert on-call; orphaned derivatives are reaped nightly; deletion cascades through original, derivatives, and a CDN purge, confirmed only when all three succeed. Cost: storage-at-rest is a rounding error; CDN egress for reopened documents dominates; levers pulled are immutable-URL caching and content-hash dedup so the same PDF from five orgs is stored/cached once. Observability: `pending→ready` conversion (99.3%), scan-queue backlog alerting above 500, cost-per-document trend. Residual risk stated explicitly: no content moderation beyond malware scanning runs against document content — acceptable because the product is B2B with identified organizations; revisit if it opens to public uploads or abuse reports cross a threshold.

### Check Yourself

1. Why must deletion cascade across original, derivatives, and CDN caches?
2. Why is storage-at-rest usually cheap while egress dominates, and what two mechanisms attack that cost driver?
3. What does stating a "residual risk" mean, and why is zero stated residual risk a warning sign?

<details><summary>Answers</summary>

1. Deleting only the origin leaves derivatives as storage orphans, and a CDN edge under a long-lived `Cache-Control` keeps serving a cached copy indefinitely — the file isn't actually gone from the user's perspective.
2. Storage is billed per gigabyte-month and gets cheaper on archival tiers; a single object can be *served* an unbounded number of times, so bandwidth for popular content vastly exceeds storage cost. A CDN reduces origin egress; content-addressed dedup reduces both storage and serving.
3. Naming a real gap you've deliberately chosen not to close now, plus the signal that would trigger revisiting it — rather than over-engineering every conceivable gap or leaving gaps unexamined. Zero stated risk means the system hasn't been stress-tested honestly; every real system has tradeoffs.

</details>

---

## Closing Synthesis

Files are hostile, arbitrary-sized bytes that melt a naive server (1); they belong in object storage, addressed by server-minted keys under a deliberate naming scheme (2); the app server authorizes a direct-to-storage write via a scoped, short-lived signed URL and never touches the bytes (3); everything the client claimed is untrusted until verified against the actual bytes after the fact (4); a storage event — not a client's word — triggers an idempotent, retryable, dead-letterable job pipeline gated by an explicit state machine (5); the object sits quarantined and unscanned until a malware check and format-hazard defenses clear it for promotion (6); large files split into independently-retried, resumable parts that also happen to be exactly what makes real upload UX possible (7); one pristine original fans out into deterministically-keyed, disposable derivatives generated eagerly or lazily depending on traffic shape (8); a CDN serves public media by cache key and private media by a signed grant the edge can verify without calling home (9); and the whole system's failure behavior and bill are defended by lifecycle rules, cascading deletion, egress-aware cost architecture, and observability — with residual risk named on purpose rather than left unexamined (10).

If you can narrate that paragraph from memory, in either direction, and back each clause with the mechanism underneath it, you have the whole subject.
