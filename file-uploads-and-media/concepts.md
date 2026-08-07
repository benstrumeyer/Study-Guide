# File Uploads & Media — Handling User Bytes Without Melting the App Server

A guided ladder from first principles to architect-level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle — a small deliverable that forces you to do the thinking rather than just read about it. Work them in order; every rung assumes the vocabulary and mechanisms of the ones below it. The spine of the whole guide is one governing idea: **your app server should never touch the bytes** — it validates, authorizes, signs, and orchestrates, while the client uploads directly to storage and a CDN serves directly from it. Everything else is what you build once the bytes stop flowing through your code.

---

## Rung 1 — [Beginner] Files Aren't Form Fields

**Cluster: Why an uploaded file is a different kind of input, and why the naive path melts**

**Lesson:** [L01 — Files Aren't Form Fields](./lessons/L01-files-arent-form-fields.md)

A text field is small, bounded, and arrives in a flash. An uploaded file is none of those things: it is a stream of *arbitrary bytes* — possibly hundreds of megabytes, possibly hostile — carried alongside a little self-declared metadata (a filename, a `Content-Type`, a length the client claims). The browser packs it into a `multipart/form-data` request body, and the naive server path is to accept that whole body, buffer it in memory, and then write it somewhere. Picture what that costs when the file is large and the uploads are concurrent: each in-flight upload holds memory proportional to the file, a request handler is pinned for the entire duration of a slow transfer (a phone on hotel Wi-Fi can take minutes), and you slam into hard ceilings — request-size limits, gateway timeouts, and body-parser caps — that were put there precisely to stop this.

Then there is the question of where the bytes come to rest. There are three candidate homes: the app server's *local disk*, a *database blob* column, or a *remote object store*. Local disk feels simplest and is a trap: modern deploys are ephemeral (the disk is wiped on every restart or redeploy) and, once you run more than one app instance, a file written by one is invisible to the others. Database blobs bloat your rows, your backups, and your query performance. The remote object store — bytes living outside your app entirely — is the answer the rest of this guide builds on, but you can't appreciate why until you feel the pain of the alternatives.

**Handle:** Take one endpoint you know that accepts a file inline (an avatar upload, a CSV import). Write a half-page failure analysis: trace the bytes from browser to final resting place, and mark every point where a 200 MB file or 50 concurrent uploads would hurt — memory, worker occupancy, timeout, size limit, and what happens to already-uploaded files when the app instance restarts mid-request. Name where the bytes end up and why that location won't survive a second app instance.

---

## Rung 2 — [Beginner] The Bucket Model

**Cluster: Object storage as the standard home for user files**

**Lesson:** [L02 — The Bucket Model](./lessons/L02-the-bucket-model.md)

Object storage — Amazon S3 and its many equivalents — is where user files belong, and its model is worth internalizing exactly. A *bucket* is a top-level container. Inside it, every file is an *object* addressed by a *key*: a string like `user/42/uploads/9f3c.jpg` that *looks* like a filesystem path but is really just a key in a flat namespace — there are no real directories, only a convention of slashes. Each object is bytes plus metadata, the most consequential piece of which is its `Content-Type`, the label that later tells a browser whether to render or download it. Objects are *private by default*: nothing is world-readable until you explicitly grant it, and the grown-up way to grant temporary access is a signed link (Rung 3), not flipping the whole bucket public.

Two properties shape how you think about the store. *Durability* is the promise that it will not lose your bytes — famously many nines — achieved by replicating each object across devices and facilities; this is different from *availability*, the promise that you can reach it right this second. And because the key is the only handle you get, you *design a key naming scheme* on purpose. You never let the user's chosen filename become the key (that invites collisions, overwrites, and traversal tricks); you mint your own — often a UUID under a per-user or per-tenant prefix — and store the human filename as separate metadata. Good key design also sets you up for lifecycle rules and access boundaries later.

**Handle:** Design the bucket layout for one app (say, a product with user avatars, message attachments, and generated report PDFs). Write out: the bucket(s) you'd use and why, a concrete key-naming scheme for each file class with a real example key, what metadata you'd attach to each object, and one sentence on why you generate the key instead of using the uploaded filename. Note which of these should be private and which could be public.

---

## Rung 3 — [Novice] Presigned URLs — Bytes Off Your Server

**Cluster: Direct-to-storage upload, the spine of the whole subject**

**Lesson:** [L03 — Presigned URLs — Bytes Off Your Server](./lessons/L03-presigned-urls-direct-upload.md)

Here is the move that makes everything else possible. Your app server holds the storage credentials; the client does not. So the app server signs a *presigned URL* — a URL with a cryptographic signature baked in that grants a narrow, time-limited permission to write *one specific object key* — and hands it to the client. The client then uploads the bytes *directly to the object store* using that URL. Your app server never receives the file. The whole memory-pressure, worker-occupancy, and request-size problem from Rung 1 simply evaporates, because the heavy byte transfer happens on a path your code is not standing in.

The flow is a three-step dance worth memorizing. First, the client asks your API to start an upload (sending the intended filename, type, size); your server validates the request, records a *pending* row in your database, and returns a presigned URL. Second, the client `PUT`s the bytes straight to storage against that URL. Third, your server learns the upload finished — either the client calls back, or the bucket fires an event (Rung 5). You can also *constrain the signature itself*: a presigned POST policy or `PUT` conditions can cap the content-length and pin the allowed content-type, so the store rejects a violating upload before it even completes. But sharpen your awareness of the cost of this power: because the bytes bypassed your server entirely, **you have not validated them** — you have a file in storage that your code has never inspected. That gap is the subject of the next several rungs.

**Handle:** Implement (or write detailed pseudocode for) the three-step presigned-upload flow for one file type. Specify: the request the client sends to begin, what your server records before returning the URL, the exact scope you put in the signature (key, expiry, max size, allowed type), the direct upload the client performs, and how the client tells you it's done. End with one paragraph naming precisely what your server still does *not* know about the file it now owns.

---

## Rung 4 — [Novice] Validating What You Never Saw

**Cluster: Trusting nothing the client declared, and why validation must move after the upload**

**Lesson:** [L04 — Validating What You Never Saw](./lessons/L04-validating-untrusted-uploads.md)

Every fact the client attached to the upload is attacker-controlled: the filename, the extension, and the declared `Content-Type` are all just strings a hostile client can set to anything. A file named `cat.jpg` sent with `Content-Type: image/jpeg` can be a Windows executable, an HTML page full of JavaScript, or a 10 GB zip bomb. So you verify the *real* type by reading the file's *magic bytes* — the signature in the first few bytes that actually identifies the format — and you match it against an allowlist of types you intend to accept, rather than trusting the label. You enforce size in *two* places, because they cover different gaps: a *condition on the presigned URL* so the store refuses an oversized `PUT` in the first place, and a check against the recorded object afterward, since belt-and-suspenders is cheap and the two mechanisms fail differently. And you *discard the user's filename* for storage purposes entirely — you already mint your own key (Rung 2), which defuses path-traversal (`../../etc/...`), overwrite attacks, and encoding tricks in one stroke, while keeping the original name only as display metadata.

The structural insight of this rung is the one that reorganizes your whole design: because the bytes went straight to storage and never crossed your server (Rung 3), *all real content validation has to happen after the upload lands*, running against the object sitting in the bucket. You cannot validate a file's content in the request that hands out the presigned URL, because at that moment the file does not exist yet. This is exactly why validation cannot be a synchronous step you tack onto the upload — it needs machinery that reacts to a *completed* upload, which is the next rung.

**Handle:** Write the validation spec for one accepted file type. List: the allowlist of real types and how you detect them from magic bytes, the two size checks and where each lives, your filename/key policy and the specific attacks it defeats, and — the key point — a paragraph explaining *why none of this content validation can run inside the presign request* and what event it must instead be triggered by.

---

## Rung 5 — [Intermediate] From Upload to Event to Job

**Cluster: The post-upload path as asynchronous, staged, idempotent work**

**Lesson:** [L05 — From Upload to Event to Job](./lessons/L05-upload-event-to-job.md)

Once you accept that validation, scanning, and processing all happen *after* the byte transfer, you need a reliable way to find out an upload finished and a disciplined place to do the work. There are two signals. The client can *call back* to your API ("I'm done"), which is convenient but a liar's channel — the client may crash, lie, or never call. The store can fire a *storage event notification* (an S3 event / webhook on object creation) — more trustworthy because it comes from the storage layer observing reality, not from the client. Mature systems lean on the event and treat the client callback as an optimization. On that signal you do not do the work inline; you *enqueue a job*, handing the rest of the pipeline to background workers.

Model the file's life as an explicit *state machine*: `pending` (presigned URL issued) → `uploaded` (bytes landed) → `validating` → `scanning` → `processing` (derivatives) → `ready`, with `failed` and `quarantined` as terminal side-branches. The cardinal rule you can defend to anyone: **nothing is exposed to other users until it reaches `ready`.** A half-scanned, half-processed file is not servable. Because this pipeline runs on a queue, it inherits the queue's reality — at-least-once delivery — so every stage must be *idempotent* (re-running the scan or the resize produces the same result), *retryable* (transient failures back off and try again), and *dead-letterable* (a file that can't get through lands somewhere a human can see it, rather than blocking the line or looping forever).

**Handle:** Design the post-upload pipeline for one upload type as a state machine. Draw the states and the transitions, and for each transition name the trigger (event vs. callback), the work done, and the failure branch. Mark the single gate before `ready` and justify it. Then pick one stage and show how it stays correct if the job runs twice.

---

## Rung 6 — [Intermediate] Quarantine and Scan

**Cluster: Treating user content as hazardous until proven safe**

**Lesson:** [L06 — Quarantine and Scan](./lessons/L06-quarantine-and-scan.md)

User-uploaded bytes are hostile input, and the serving surface is wider than "viruses." The baseline pattern is *quarantine*: uploads land in an isolated bucket or prefix with no public or CDN access, they are *scanned for malware* (ClamAV or a managed scanning service) as the first pipeline stage, and only a *clean* result *promotes* the object to the servable location — infected files are deleted or held for review and are never, ever served. But scanning for known malware is not the whole threat. An HTML or SVG file, if served from your own domain, executes JavaScript *in your origin's security context* — a stored XSS that can read your users' cookies and act as them. A *decompression bomb* (a tiny zip that expands to terabytes) can take down a processor that naively unpacks uploads. And the browser's behavior is dictated by the headers you serve: a permissive `Content-Type` invites rendering, where `Content-Disposition: attachment` forces a download.

Your mitigations are concrete and stackable. Serve all user content from a *separate sandbox domain* (e.g., `usercontent.example.net`, not your app's origin) so that even if a malicious file runs script, it runs in a throwaway origin with no access to your session. Set the `Content-Type` you serve from *your validation result*, never from the client's claim, and force downloads with `Content-Disposition: attachment` for anything that isn't meant to render inline. Bound your processors so a bomb can't exhaust them. And keep *content moderation* — detecting NSFW, abusive, or illegal imagery — as a distinct policy concern from malware scanning: same "don't serve until cleared" shape, different detector, different escalation path.

**Handle:** Design the safety pipeline for a system that lets users upload arbitrary files. Specify: the quarantine location and its access rules, the scan stage and what a clean/infected result does, the serving-domain and header policy (which files render inline vs. force-download, and where `Content-Type` comes from), and one concrete defense against a decompression bomb. Add one sentence distinguishing malware scanning from content moderation and where each would live in your Rung 5 state machine.

---

## Rung 7 — [Advanced] Big Files — Multipart and Resumable

**Cluster: Uploads too large for one request, and the client UX chunking unlocks**

**Lesson:** [L07 — Big Files — Multipart and Resumable](./lessons/L07-multipart-and-resumable-uploads.md)

A single `PUT` of a large file is a bet you will lose. A multi-minute transfer will trip a timeout; a dropped connection anywhere in those minutes loses *all* progress with no way to resume; and a big body strains buffers on both ends. The professional answer is *multipart upload*: the client *initiates* an upload and gets an upload ID, splits the file into independent *parts* (typically several megabytes each), uploads those parts — *in parallel*, each retried on its own if it fails — and finally *completes* the upload, at which point the store stitches the parts into one object. Each successful part returns an identifier (an `ETag`) that the completion call must supply, and parts carry *checksums* so a corrupted part is caught rather than silently assembled. There is a crucial cost footnote: if the client walks away mid-upload, the parts already uploaded become *orphans you are billed to store*, so you set a lifecycle rule to *abort incomplete multipart uploads* after some window and reclaim them.

Chunking is also what makes real upload UX possible, which is why this rung is where client experience comes into its own. Because the file moves in discrete parts, you can show a truthful *progress* bar (parts or bytes completed over total), you can *pause and resume* by re-sending only the parts that never landed, and you can *cancel* by aborting the multipart upload and cleaning up. *Resumable upload protocols* like **tus** standardize exactly this — a resumable, chunked handshake over HTTP — so a phone that loses signal at 80% resumes from 80% instead of starting over. This is where drag-and-drop, progress, cancel, and resume stop being decoration and become a direct consequence of how the bytes are transferred.

**Handle:** Design a large-file upload (say, a 2 GB video from a flaky mobile connection). Specify: the multipart flow (initiate → part upload → complete) and a sensible part size, how parts are parallelized and individually retried, what the completion step needs from each part, and the lifecycle rule that reaps abandoned parts. Then map three UX affordances — progress, pause/resume, cancel — each to the specific multipart mechanism that implements it.

---

## Rung 8 — [Advanced] Making Derivatives

**Cluster: Turning one original into the many forms an app serves — async, idempotent, fanned-out**

**Lesson:** [L08 — Making Derivatives](./lessons/L08-making-derivatives.md)

Apps rarely serve the file the user uploaded; they serve *derivatives* of it, and generating them is a fan-out pipeline stage. For images that means resized *thumbnails* and *responsive variants* at several widths (so a phone doesn't download a 4000px image to show it at 300px), *transcoding* to modern formats (WebP, AVIF) with fallbacks for older clients, and *EXIF stripping* — removing the embedded metadata, which matters twice over: it deletes privacy-sensitive data like GPS coordinates the camera baked in, and it lets you *apply the orientation flag* so photos stop rendering sideways. For video the equivalent is *transcoding* the original into a *bitrate ladder* of renditions (several resolutions and qualities) and packaging them for *adaptive streaming* (HLS or DASH), so a player can switch renditions on the fly as bandwidth changes.

The central design decision is *when* to make derivatives. *Pre-generating* everything on upload gives fast serves but spends storage and compute on variants nobody may ever request. Generating *on-the-fly* at first request and caching the result is lazy and cheap at rest but pays a slow first hit and needs a caching layer in front. Either way, two disciplines are non-negotiable. First, key each derivative *deterministically* — a function of the original's identity and the transform parameters — so that under the at-least-once retries of Rung 5, re-running the job overwrites the same key and produces the same result instead of duplicating work or objects; the pipeline must be idempotent. Second, *always keep the pristine original*, untouched, because every derivative is disposable: if you add a new size, change formats, or find a bug in the resizer, you regenerate from the original rather than from a lossy copy.

**Handle:** Design the derivative pipeline for one media type. For images: list the exact variants (sizes, formats) you'd generate, where EXIF stripping happens and why. For video: sketch the rendition ladder and the streaming package. Then decide pre-generate vs. on-the-fly for your case and justify it on storage/latency grounds, define the deterministic key scheme that makes the job idempotent, and state your rule for retaining the original.

---

## Rung 9 — [Expert] Serving Private Bytes at the Edge

**Cluster: CDN performance and access control, designed together**

**Lesson:** [L09 — Serving Private Bytes at the Edge](./lessons/L09-serving-private-media-at-the-edge.md)

Serving is its own design problem, and performance and access control have to be solved in the same breath. You put a *CDN* in front of the object store so bytes are cached at edge locations near users, latency drops, and the origin is shielded from load. That pulls in the whole caching vocabulary: the *cache key* that decides what counts as "the same" object, `Cache-Control` headers that set how long edges hold it, *immutable* or *content-addressed* URLs (where the URL contains a hash of the bytes, so a changed file gets a *new* URL and you never fight a stale cache), and *invalidation* for the cases where you must actively purge. For *public* media that's most of the story. The hard part is *private* media behind a CDN — content only certain users may see, which sounds like a contradiction with edge caching but isn't.

The resolution is *signed URLs* or *signed cookies*: time-limited, cryptographically signed grants that the CDN edge validates on its own, without calling back to your app on every request. The discipline is knowing exactly where the two halves live. *Authorization* happens in *your app, at issue time* — when a user requests access, your code checks that *this user* may see *this object* and, only if so, mints a short-lived signed URL. *Enforcement* happens at the *edge, on the signature* — the CDN checks the signature and expiry and serves or refuses, trusting that your app already did the authorizing. Short expiries limit the damage of a leaked link. You also serve video correctly with HTTP *range requests* (so a player fetches and seeks byte-ranges instead of pulling the whole file), and you defend against *hotlinking* (other sites embedding your media) and signed-URL replay. "Private file behind a public CDN" is a real, solvable design — not an oxymoron.

**Handle:** Design the serving layer for an app with both public and private media. Specify: the CDN cache strategy (cache keys, `Cache-Control`, how you bust a changed file via immutable/versioned URLs), and for private media the signed-URL flow end to end — where authorization is checked, what goes in the signature, the expiry you'd choose and why, and what the edge does with it. Add how you'd serve a seekable video and one defense against a leaked or hotlinked URL.

---

## Rung 10 — [Master] Lifecycle, Cost, and the Whole System

**Cluster: Synthesis — composing the pipeline and defending its failure behavior and its bill**

**Lesson:** [L10 — Lifecycle, Cost, and the Whole System](./lessons/L10-lifecycle-cost-and-the-whole-system.md)

The final rung is composition and consequence. You assemble everything — direct upload, client-untrusted validation, quarantine and scan, the async state machine, multipart/resumable transfer, the derivative pipeline, and CDN + signed serving — into one system whose failure behavior *and cost* you can defend at a whiteboard. Two concerns that were background now move to the front. The first is *storage lifecycle*: rules that *transition* cold, rarely-accessed objects to cheaper *archival storage classes*, *expire* temporary artifacts and incomplete-upload parts, *reap orphans* (derivatives whose original was deleted, uploads stuck below `ready`, abandoned multipart parts), and satisfy *retention and deletion* obligations — GDPR-style erasure and legal holds — with the sharp corner that deletion must *cascade* across the original, every derivative, and the CDN caches, or a "deleted" file lives on at the edge. The second is *cost*, which surprises teams: storage-at-rest is usually cheap, and *egress and CDN bandwidth* dominate the bill, which is why a CDN (fewer origin fetches) and *content-addressed deduplication* (hash the bytes, store identical uploads once) are cost architecture, not just performance tricks.

What separates the master is the ability to narrate the whole failure surface and point to the mechanism that contains each part: abandoned upload → pending-state timeout and multipart-abort lifecycle; forged content-type → magic-byte validation; malware → quarantine-and-scan-before-promote; decompression bomb → bounded processors; XSS via served file → sandbox domain plus `Content-Disposition`; orphaned parts and derivatives → lifecycle reaping; stale content → immutable URLs; leaked private link → short-expiry signed URL; runaway spend → egress-aware serving, dedup, and cost dashboards. You design for *observability* (upload success rate, pipeline latency and backlog depth, scan/transcode failure rates, cost-per-file) and *backpressure* so a traffic spike or a wedged transcoder degrades gracefully instead of unbounded. And the senior judgment is stating plainly which residual risks you *accepted* — the moderation you don't do, the retention you keep longer than strictly needed, the derivative formats you skipped — and naming the trigger that would make you revisit each.

**Handle:** Produce an end-to-end design dossier for one non-trivial media system of your choosing. Include: the full upload-to-serve path referencing each prior rung; the storage lifecycle rules (transitions, expirations, orphan reaping, deletion cascade including CDN); a cost model naming where the money actually goes and the two levers you'd pull; an observability section (the signals you'd dashboard); a failure-mode table mapping each failure to the mechanism that contains it; and a short written defense of the residual risks you chose to accept and the trigger that would force a rethink — the kind you could present to a skeptical principal engineer.
