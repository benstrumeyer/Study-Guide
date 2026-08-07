# File Uploads & Media: Tools

> The staff engineer's instrument panel for a system whose defining rule is that your app server never touches the bytes.

The hard part of this domain is that the work happens where you aren't standing. The client uploads straight to storage, the store fires events, background workers scan and transcode, and a CDN serves from the edge — and your request handler is present for almost none of it. So your instruments are not a debugger you attach to one process. They are a spread of consoles, log streams, and inspectors positioned along a pipeline, and the skill is knowing which pane answers which question. This page is that map: what each instrument actually tells you, how a staff engineer wields it past the tutorial, the one power move, and — just as important — the blind spot, the thing it will quietly refuse to tell you.

---

## The toolbox at a glance

| Instrument | What question it answers | When to reach for it |
|---|---|---|
| **Object store console + storage metrics** | Did the bytes actually land? What key, size, content-type, storage class? | First stop whenever "the upload worked but the file is wrong/missing." |
| **Storage event → queue plumbing** (event notifications, the queue's own console) | Did the completed-upload signal fire, and did a job pick it up — or is it stuck/dead-lettered? | When uploads land but nothing downstream happens (no thumbnail, no scan result). |
| **Background job / worker dashboard** | Where in the `pending → ready` state machine is this file, and why did a stage fail or retry? | The daily driver for "it uploaded but never became `ready`." |
| **Magic-byte / real-type inspector** (`file`/libmagic, `ffprobe`, image `identify`) | What is this object *actually*, regardless of what the client claimed? | When declared content-type and behavior disagree, or validation passed something it shouldn't. |
| **Virus scanner** (ClamAV `clamd`, managed scan service) | Is this object clean, infected, or unscannable? | The quarantine gate; also when files are stuck in `scanning`. |
| **Media processing tooling** (`ffprobe`/`ffmpeg`, libvips/ImageMagick, `exiftool`) | Why did a derivative come out wrong — sideways, huge, wrong format, leaking EXIF? | Debugging the derivative fan-out stage. |
| **Browser DevTools Network tab + CORS** | Why did the *client's* direct upload fail before it ever reached the store? | Presigned PUT/POST failing in the browser, CORS preflight blocks. |
| **CDN dashboard** (cache hit ratio, edge logs, invalidation) | Is the edge serving fresh/stale, cached/uncached, and is it egress-cheap? | Stale content, "I updated the file and it didn't change," egress bill spikes. |
| **Signed-URL / signed-cookie tooling** | Is this private grant valid — right key, unexpired, correctly signed — and where did auth vs. enforcement split? | 403s on private media, leaked-link investigations. |
| **Cost / billing explorer** | Where is the money actually going — storage, egress, requests, orphans? | Monthly bill surprises; before it's a surprise (see Setup). |
| **Observability dashboards** (upload success rate, pipeline latency, backlog depth) | Is the *system* healthy, not just this one file? | Continuous. The pane you glance at before anyone files a ticket. |

---

## Core tools, deeply

### Object store console + storage metrics

**What it is.** The web console and CLI for your bucket, plus the metrics the provider emits about it. This is ground truth for the one question that reorganizes every upload investigation: *do the bytes exist, and what are they?* Every object carries its key, size, storage class, and the stored `Content-Type` — the label that later decides whether a browser renders or downloads it.

**How a staff engineer actually uses it.** Not to browse a folder tree — object storage has no real directories, only keys that *look* hierarchical via slashes. A staff engineer navigates by key prefix, because the key scheme *is* the query language: `user/42/uploads/…` versus a `derivatives/…` prefix versus a quarantine prefix tells you at a glance which stage of the state machine an object belongs to. The move is to confirm three facts fast — the object is at the key your database row claims, its size matches what the client reported, and its stored content-type matches your *validation result* rather than the client's original claim. A mismatch on any one of those localizes the bug to a specific rung before you've opened a single log.

**Power move.** Inspect the object's stored metadata and compare the stored content-type against what the browser actually receives when it fetches through the CDN. When those two disagree, you've found the exact seam where a header is being rewritten — usually the CDN or a serving layer overriding what the store holds.

**Blind spot.** It tells you the object exists and what it is *now*. It cannot tell you *how it got that way* — whether validation ran, whether a job overwrote it, whether it was promoted from quarantine or written straight. For the "why," you leave the console for the job history.

### Storage event → queue plumbing

**What it is.** The wiring that turns "an object was created" into "a worker has a job." A storage event notification fires when the upload lands; it drops a message on a queue; a worker consumes it. This is the trustworthy signal — it comes from the storage layer observing reality, not from a client that may crash, lie, or never call back.

**How a staff engineer actually uses it.** They treat this seam as the single most common place the pipeline silently breaks, because a missing event produces *no error anywhere* — the upload succeeds, the user is happy, and nothing downstream ever runs. So the instinct is to verify the chain link by link: did the event fire (event metrics/logs on the bucket), did it reach the queue (queue depth, oldest-message age), did a worker take it (in-flight count). The queue's own console — visible messages, age of the oldest message, and the dead-letter queue — is where you read whether work is flowing or piling up.

**Power move.** Watch the dead-letter queue as a first-class signal, not an afterthought. A file that can't get through the pipeline should land there for a human, rather than blocking the line or looping forever. A growing DLQ is often your *earliest* warning that a whole class of uploads started failing — earlier than user reports.

**Blind spot.** It tells you a message moved; it cannot tell you the *worker did the right thing* with it. At-least-once delivery means the same message can be delivered twice — the queue will happily hand a job to two workers — so "the event fired and a worker got it" does not mean the outcome is correct. Idempotency is your problem, not the queue's, and this pane won't reveal a double-processing bug.

### Background job / worker dashboard

**What it is.** The view into your worker system where each file's journey through `pending → uploaded → validating → scanning → processing → ready` (with `failed` and `quarantined` as terminal branches) is visible as concrete job records with attempts, timings, and errors.

**How a staff engineer actually uses it.** This is the daily driver for the domain's single most common ticket: "it uploaded but never showed up." Because nothing is exposed to other users until `ready`, "never showed up" almost always means the file is parked in an earlier state. The staff move is to read *state first, error second* — the state tells you which stage owns the bug (stuck in `scanning` points at the scanner; stuck in `processing` points at derivatives), and only then do you read the stage's error. Retry counts matter as much as the error text: a job that failed once and succeeded on retry is a transient blip; a job on its fifth attempt with the same error is a poison message headed for the DLQ.

**Power move.** When a whole batch is stuck, don't debug one file — group by the failing stage and the error signature. Idempotent, retryable stages mean you can often *replay* the dead-lettered jobs after fixing the root cause and let the system self-heal, rather than hand-repairing rows.

**Blind spot.** It shows you your *own* stages. It is blind to failures that happen *between* the store and the queue (a dropped event never becomes a job here) and to anything the client did wrong before the bytes landed. A file that never got a `pending` row at all is invisible to this pane entirely.

### Magic-byte / real-type inspector

**What it is.** Tools that read what a file *actually is* from its bytes rather than its self-declared label: `file`/libmagic for the general case, `ffprobe` for audio/video containers and streams, an image `identify` for pixel dimensions and format. Magic bytes are the signature in the opening bytes that identify the true format regardless of filename or claimed `Content-Type`.

**How a staff engineer actually uses it.** Every fact the client attached — filename, extension, content-type — is attacker-controlled, so when something is off, they go straight to the real bytes. A file named `cat.jpg` claiming `image/jpeg` can be an executable, an HTML page full of script, or a decompression bomb. Running the real-type inspector on the *stored object* answers "what did we actually accept?" in one shot, and it's the fastest way to confirm or kill a suspected validation bypass. For images and video, the same tools report *decoded* dimensions — which is how you catch a bomb whose *encoded* size looked innocent.

**Power move.** When validation "passed something it shouldn't," inspect the exact bytes in storage, not a re-download through the app. The gap between what the client sent, what the store holds, and what your validator saw is where spoofing hides — and reading the stored object's leading bytes directly settles which layer was fooled.

**Blind spot.** Magic bytes prove *format*, not *safety*. A file can be a perfectly valid PNG or SVG by signature and still be hostile — an SVG is valid XML that browsers treat as active content and will happily execute script from. Type verification is necessary and nowhere near sufficient; it cannot see intent, only shape.

### Virus scanner

**What it is.** The malware-detection stage — ClamAV run as a resident daemon (`clamd`) for throughput, or a managed scanning service — that gates promotion out of quarantine. Clean promotes; infected is deleted or held and *never served*.

**How a staff engineer actually uses it.** As a pipeline stage with a queue in front of it, not a synchronous call — scanning is slow and bursty, and you never want an upload request blocked on it. When files pile up in `scanning`, the usual culprit isn't a virus; it's the scanner itself: an unreachable daemon, an out-of-date signature database, or a file larger than the scanner's configured limit that it refuses to process. The staff instinct is to separate "scanner said infected" (working correctly) from "scanner couldn't answer" (an operational failure that must not be silently treated as clean).

**Power move.** Treat *unscannable* as its own outcome, distinct from clean and infected. A file the scanner can't process — too large, encrypted, malformed — must not fall through to `ready` by default. Route it to `quarantined` for human review, so a failure to scan can never masquerade as a pass.

**Blind spot.** Signature-based scanning catches *known* malware. It says nothing about zero-days, about policy violations (NSFW, abusive, illegal imagery — that's content moderation, a separate detector and escalation path), or about the served-file XSS risk. A clean scan means "no known virus," not "safe to serve from your origin."

### Media processing tooling

**What it is.** The transform layer: `ffprobe`/`ffmpeg` for video inspection and transcoding, libvips or ImageMagick for image resizing and format conversion, `exiftool` for reading and stripping embedded metadata.

**How a staff engineer actually uses it.** To reproduce a bad derivative *outside* the pipeline. When a thumbnail comes out sideways, the answer is almost always the EXIF orientation flag that wasn't applied before the metadata was stripped — probing the original reveals the orientation tag in seconds. When a "small" image blows up a worker, the probe reveals monstrous decoded dimensions. The staff move is to run the same transform by hand on the pristine original, confirm the output, and only then decide whether the bug is the transform parameters, the input, or the worker's resource limits.

**Power move.** Because you always keep the pristine original untouched, every derivative is disposable — you can re-derive at will. When you find a resizer bug or add a new size, you regenerate from the original rather than from a lossy copy, and a deterministic key scheme means the re-run overwrites the same keys instead of duplicating objects.

**Blind spot.** These tools show you a *single* transform in isolation. They can't see the fan-out — the fact that one upload spawns thumbnails, responsive variants, modern-format transcodes, and (for video) a whole bitrate ladder, each its own job. A transform that's correct alone can still be wrong at scale (duplicate keys, a missing variant, a rendition that never got enqueued), and that lives in the job dashboard, not here.

### Browser DevTools Network tab + CORS

**What it is.** The client-side view of the direct-to-storage upload — the actual PUT or POST from browser to bucket — plus the CORS configuration on the bucket that must permit it.

**How a staff engineer actually uses it.** When an upload fails *in the browser*, the bytes never reached the store, so no server-side pane will show anything. This is the only instrument that sees that failure. The classic signature is a CORS preflight the bucket rejects: the browser blocks the PUT before it leaves, and the Network tab shows the failed preflight rather than an upload error. A staff engineer reads the request headers against the presigned URL's baked-in scope — a mismatch between the content-type the client sends and the one pinned in the signature will make the store refuse the write even though the URL is otherwise valid.

**Power move.** Read the presigned URL's constraints against the actual request the browser made, side by side. The signature pins a specific key, expiry, max size, and often content-type; the store rejects any request that violates them. Most "the presigned URL doesn't work" tickets are the client sending a header that doesn't match what was signed.

**Blind spot.** It only sees *this* browser, *this* network. It is blind to the server's signing logic — if the URL was scoped wrong at issue time, DevTools shows a valid-looking request getting refused with no hint that the fault is server-side. And it can't reproduce the flaky-mobile conditions where large single-PUT uploads really die.

### CDN dashboard

**What it is.** The edge's own telemetry: cache hit ratio, edge logs, and the invalidation controls. The CDN sits in front of the store so bytes are cached near users, latency drops, and the origin is shielded.

**How a staff engineer actually uses it.** Cache hit ratio is the number they watch, because it's simultaneously a performance signal and a *cost* signal — every miss is an origin fetch and egress you pay for. When someone reports "I updated the file and it didn't change," the staff engineer doesn't reach for invalidation first; they check whether the URL is content-addressed. The right fix is usually *not* to purge but to confirm the design uses immutable, versioned URLs so a changed file gets a *new* URL and the stale-cache fight never happens. Invalidation is the escape hatch, not the strategy.

**Power move.** Diagnose stale-content complaints by reading the cache key, not by purging. If two responses that should differ share a cache key (a query param the CDN ignores), users get the wrong cached bytes — and no amount of invalidation fixes a cache-key bug, it just resets the clock until it recurs.

**Blind spot.** The edge validates *signatures*, not *authorization*. The CDN dashboard shows you hits, misses, and status codes; it cannot tell you whether the *right user* got that private file — because the edge never made that decision. Authorization happened in your app at issue time. A leaked signed URL that's still unexpired looks like a perfectly legitimate hit here.

### Signed-URL / signed-cookie tooling

**What it is.** The mechanism for private media behind a public CDN — time-limited, cryptographically signed grants (in the URL or in a cookie) that the edge validates on its own without calling back to your app per request.

**How a staff engineer actually uses it.** They hold the two halves apart in their head, because that's where every bug lives. *Authorization* happens in your app, at issue time — your code checks that *this user* may see *this object* and only then mints the grant. *Enforcement* happens at the edge, on the signature — the CDN checks signature and expiry and serves or refuses, trusting your app already authorized. So a 403 on private media has exactly two possible homes: your app minted a bad or over-scoped grant (issue-time bug), or the edge is rejecting a grant that *should* be valid (expiry too short, clock skew, signing-key mismatch). Naming which half owns the failure is the whole diagnosis.

**Power move.** When investigating a leaked link, read the expiry first. Short expiries are the containment mechanism — they bound the blast radius of a leak to minutes. If leaked links work for hours, the bug isn't the leak; it's an expiry policy that gave the leak time to matter.

**Blind spot.** The signature proves the grant was *issued* and is *unexpired*. It cannot prove the grant is in the *right hands* — signed URLs are bearer tokens, so anyone holding an unexpired one is authorized by definition. The tooling can't distinguish the legitimate user from someone who was forwarded the link. That's what short expiries and replay defenses are *for*, and it's a property you design in, not one you can read out.

### Cost / billing explorer

**What it is.** The provider's cost breakdown, sliced by service and usage type: storage-at-rest, egress bandwidth, request counts, and — if you're diligent — per-prefix attribution.

**How a staff engineer actually uses it.** They already know the punchline before opening it: storage-at-rest is usually cheap, and *egress and CDN bandwidth dominate the bill*. So they slice by usage type to confirm where the money went and to find the leaks — orphaned multipart parts nobody reaped, derivatives whose originals were deleted, cold objects that never got transitioned to archival storage. The staff framing is that a CDN and content-addressed deduplication (hash the bytes, store identical uploads once) are *cost architecture*, not just performance tricks — and the billing explorer is where you prove they're actually working.

**Power move.** Attribute cost by key prefix. If your key scheme separates originals, derivatives, and quarantine, the billing explorer can tell you which *class* of object is eating the budget — which turns "the bill went up" into "derivatives grew 3x because we're pre-generating variants nobody requests."

**Blind spot.** It's a rear-view mirror — it tells you what you *already spent*, typically a day or more late. It won't warn you mid-incident that a hotlinking site or a runaway retry loop is burning egress right now. For that you need a real-time egress signal on the observability dashboard, not the billing console.

---

## Choosing under pressure

**"It uploaded but never showed up."** Job dashboard first — read the file's *state*, because the state names the stage that owns the bug. If there's no job record at all, jump to the storage-event plumbing: the event never fired or never enqueued. Do not start in the object console; confirming the bytes exist wastes the first five minutes when the state machine already knows where the file is stuck.

**"The presigned upload fails in the browser."** Browser DevTools Network tab first — the bytes never reached the store, so every server-side pane is empty by definition. Read the failed request (CORS preflight? content-type mismatch against the signed scope?) before touching anything else.

**"I updated the file and it didn't change."** CDN dashboard, but reach for the *cache key and URL scheme*, not the purge button. The fix is almost always "this should be an immutable, content-addressed URL," and purging just delays the recurrence.

**"Access is broken on private media" (403s).** Signed-URL tooling, and immediately split the question: did *your app* mint a bad grant (authorization, issue time) or is the *edge* rejecting a good one (enforcement — expiry, skew, key mismatch)? Naming the half is the diagnosis; the panes to confirm each half are different.

---

## Setup that pays rent

The staff move is that the incident is not the time to add the logging. You instrument the seams *before* they fail, because most failures in this domain are silent — a dropped event throws no error, a stale cache serves a clean 200, a leaked link looks like a legitimate hit. If you wait for a ticket, you're debugging blind.

- **A state machine you can query.** Persist every file's state (`pending → … → ready`, plus `failed`/`quarantined`) as a first-class database field, not an inference from side effects. "Show me everything stuck below `ready` for more than an hour" is the single most valuable query in the domain, and it only exists if you wrote the states down.
- **A dead-letter queue with eyes on it.** Wire the DLQ before you need it and alert on its depth. It is your earliest warning that a whole class of uploads started failing — earlier than users notice.
- **A pending-state timeout and multipart-abort lifecycle rule.** Configure the store to abort incomplete multipart uploads after a window, and reap objects stuck in `pending`, *now* — otherwise abandoned uploads and orphaned parts accrue silent storage cost you'll discover in the billing explorer months late.
- **Content-type set from your validation result, not the client's claim, at serve time.** Decide this at design time. Retrofitting it during an XSS incident means auditing every served object.
- **A sandbox serving domain, provisioned early.** Serving user content from a separate cookieless origin is a DNS and CDN setup task — trivial before launch, a migration under fire.
- **Observability signals wired to a dashboard:** upload success rate, pipeline latency and backlog depth, scan/transcode failure rates, cache hit ratio, and a *real-time* egress signal. The billing explorer is a rear-view mirror; the dashboard is the windshield.
- **Backpressure limits on the workers.** Bound the processor pool and decode sizes before a burst of large files or a decompression bomb arrives, so the system degrades by queuing instead of falling over.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments show you something's wrong.
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these tools serve.
- [Dictionary](./dictionary.md) — precise definitions for every term used above.
- [Background jobs](../background-jobs/_index.md) — the queue and worker discipline the post-upload pipeline runs on.
- [Caching](../caching/_index.md) — cache keys, invalidation, and immutable URLs, the CDN half of serving.
- [Cloud cost & FinOps](../cloud-cost-finops/_index.md) — egress-dominated bills and the levers that move them.
