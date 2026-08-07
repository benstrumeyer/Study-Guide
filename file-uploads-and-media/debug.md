# File Uploads & Media: Debugging at Staff Level

> Debugging a pipeline whose failures are mostly silent — where the upload succeeds, the user is happy, and the file just quietly never becomes real.

Most bugs in this domain do not announce themselves. In a normal request/response system, a failure throws, logs, and returns a 500 you can point at. Here, the byte transfer happens on a path your code isn't standing in, the work happens asynchronously across workers you didn't watch, and the serving happens at an edge you don't control per-request. So the characteristic failure isn't a crash — it's an *absence*: a file that uploaded fine and simply never appeared, a thumbnail that never generated, a private link that shouldn't have worked but did. Staff-level debugging here is less about reading stack traces and more about knowing the pipeline's shape well enough to ask "which seam swallowed this silently?" — and having wired, ahead of time, the state that lets you answer.

---

## How this layer fails

The failures cluster into families, each rooted in a specific property of the direct-upload architecture:

- **The silent gap (dropped signal).** The client uploads directly to storage, so your app learns of completion only via a storage event or a client callback. If the event never fires, never enqueues, or the callback never arrives, the bytes sit in the bucket with *no `pending` row ever advancing* and no error anywhere. The file is real; your system doesn't know it exists.

- **The stuck file (wedged state).** The upload landed and a job started, but a stage failed to complete — the scanner is unreachable, a transcode OOM'd, a derivative job threw. The file parks below `ready` and, correctly, is never served. The bug looks like "missing file"; the reality is "file arrested mid-pipeline."

- **The trust failure (spoofed input).** Every client-declared fact — filename, extension, content-type — is attacker-controlled. When validation trusts a label instead of the magic bytes, you accept the wrong thing: an executable wearing `image/jpeg`, an SVG full of script, a decompression bomb whose encoded size looked tiny. The symptom shows up *later*, at serve time or in a wedged processor.

- **The serving-context failure (headers and origin).** The browser's behavior is dictated by the headers you serve and the origin you serve from. A permissive content-type invites rendering where you wanted a download; serving active content (HTML/SVG) from your app's own origin turns an upload into stored XSS running in your session context.

- **The staleness failure (cache).** The CDN caches by a cache key and holds by `Cache-Control`. Overwrite an object in place under a stable URL and the edge keeps serving the old bytes — "I updated it and nothing changed." A cache-key that ignores a distinguishing param serves the *wrong* object from cache.

- **The access-split failure (signed URLs).** Private-media access has two halves in two places: authorization in your app at issue time, enforcement at the edge on the signature. A 403 (or a leak) is always one half or the other misbehaving, and conflating them is the classic time-sink.

- **The cost/orphan failure (accrual).** Nothing crashes; the bill grows. Abandoned multipart parts, derivatives whose originals were deleted, uploads stuck in `pending`, cold objects never transitioned — each accrues silently until the billing explorer surprises someone.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the fault to a region or rules a whole region out, cheaply, before you invest in the expensive checks.

**First: read the file's state, not its bytes.** Because everything hangs off the `pending → uploaded → validating → scanning → processing → ready` machine, the state field answers "where did this die?" faster than anything else. `pending` with no advance means the completion signal never landed (silent-gap family). Stuck in `scanning` or `processing` means a specific stage owns it. No row at all means the request to begin the upload never happened, or the record was never written. You start here because it partitions the entire problem space in one query — and it only works if you persisted state as first-class data (see the tools guide's Setup section).

**Second: confirm the bytes exist and are what you think.** Now go to the object store and check the key your row references. Present? Right size? What's the *stored* content-type? This distinguishes "the upload failed" from "the upload succeeded but the pipeline stalled" — two completely different investigations. If the bytes aren't there but the row says `uploaded`, you have a lying signal. If they're there but the pipeline never ran, you have a dropped event.

**Third: follow the signal, not the file.** If state and bytes disagree with what downstream did, walk the event → queue → worker chain in order: did the storage event fire, did it reach the queue, did a worker consume it, did the worker error or dead-letter. This is third, not first, because the previous two steps tell you *whether* you even need to — if the file made it to `ready` and the bug is at serve time, the whole ingestion chain is irrelevant and you'd have wasted the time.

The discipline is that each step is a *cut*, not a *guess*. You are not poking at plausible culprits; you are halving the pipeline with each look until the fault has nowhere left to hide.

---

## Localizing the fault — bisection in a pipeline

The pipeline is a line, which is a gift: a line bisects cleanly. The master question is always *"is the fault before or after this point?"* and you have natural cut points built into the architecture.

- **Bisect at the app boundary.** The single most valuable cut in the whole domain: did the bytes cross your server or not? A direct-to-storage upload that fails in the browser leaves *nothing* server-side — so if your logs and job dashboard are empty, the fault is upstream of your app entirely (client, CORS, presigned scope) and you go to the browser Network tab. If there's a `pending` row, the client at least reached your API, and the fault is at or after the presign.

- **Bisect at the state machine.** Each state is a checkpoint. The file's current state says every transition *below* it succeeded and the one *out* of it is where it's stuck. You never re-investigate the stages it already cleared.

- **Bisect at the object store.** The stored object is the "before/after" line between ingestion and serving. If the object in the bucket is correct (right bytes, right content-type) but the user gets something wrong, the fault is *after* storage — serving, CDN, headers, signing. If the stored object is itself wrong, the fault is *before* — validation or processing wrote garbage. This one cut separates the two biggest regions of the domain.

- **Bisect the fan-out.** When derivatives are wrong, don't debug "the pipeline" — pick one derivative key and check it against its deterministic naming function. Is the object missing (job never ran), present-but-wrong (transform bug), or duplicated (idempotency bug)? Each answer points at a different stage.

- **Reproduce outside the pipeline.** Pull the pristine original and run the single suspect transform by hand (`ffprobe`/`ffmpeg`, libvips/ImageMagick, `exiftool`). If it fails in isolation, the bug is the transform or the input; if it succeeds, the bug is the orchestration — the wrong parameters, the wrong input object, or the worker's resource limits.

---

## The hard bugs

These are the ones that eat afternoons. Each has a signature and a cornering technique.

**The double-processing race (at-least-once bites).** The queue guarantees at-least-once delivery, which means the same completion event can be delivered twice and two workers can process one file concurrently. Symptoms: duplicated derivatives, a thumbnail generated twice under two keys, a counter incremented twice, or two workers racing to promote the same object with the last writer winning garbage. *How a staff engineer corners it:* stop trying to prevent double delivery (you can't) and instead prove the stage is idempotent — key every derivative deterministically from the original's identity plus the transform params so a re-run overwrites the same key, and make promotion a conditional/compare-and-set rather than a blind write. The tell that it's this bug and not another: it only appears under load or retries, and the duplicate keys differ by a timestamp or random suffix that *shouldn't* be in a deterministic key.

**The orientation heisenbug (works for you, sideways for them).** A photo renders upright in your test but sideways in production — or vice versa. The cause is the EXIF orientation flag: the pixels are stored one way, and a metadata tag says "rotate on display." Strip EXIF naively and you delete the tag *without* baking in the rotation, so the image renders sideways; different viewers honor the tag differently, so it "works on my machine." *How a staff engineer corners it:* probe the original's EXIF, confirm an orientation tag exists, and verify the processing step *applies* the orientation to the pixels before stripping the metadata. The signature is that it's input-dependent — only photos from certain phones, in certain orientations, misbehave.

**The prod-only presign failure (environment skew).** Uploads work locally and fail in production, or vice versa, with the store refusing an otherwise valid-looking request. The usual roots: CORS configured for the dev origin but not prod, clock skew making a freshly signed URL look already-expired, a content-type the client sends that doesn't match what the signature pinned, or region/credential mismatches between environments. *How a staff engineer corners it:* read the actual refused request in the browser Network tab against the presigned scope, side by side — the store rejects on the *specific* condition it was given, and the mismatch is right there (wrong header, expired-on-arrival, wrong origin in the preflight). Don't debug the happy path; debug the exact request that got refused.

**The stale-cache ghost (immutability violated).** You fixed and re-uploaded a file, and users still see the old one — sometimes some users, on some edges, for an unpredictable while. The cause is overwriting an object in place under a stable URL that the CDN cached with a long TTL. *How a staff engineer corners it:* confirm whether the URL is content-addressed/versioned. If it isn't, that's the root cause, not a purge you forgot — the fix is a URL scheme where changed content produces a new URL, so the edge never has an opportunity to serve stale bytes. Purging is triage; the design fix is immutability. The tell: inconsistency *across users or over time* rather than a uniform wrong answer, because edges expire independently.

**The leaked-link puzzle (bearer-token reality).** A private file is reachable by someone who shouldn't have it, and the CDN logs show a perfectly legitimate-looking hit. The cause is that a signed URL is a bearer token — anyone holding an unexpired one is authorized by definition, and the edge validated the signature exactly as designed. *How a staff engineer corners it:* separate authorization (your app, issue time) from enforcement (edge, on signature). The edge did its job; the question is who got issued the URL and how long it lived. Read the expiry first — if leaked links work for hours, the containment control (short expiry) is the actual defect, not the leak itself.

---

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves the afternoon.

- **"The upload is broken" when nothing reached your server.** A browser-side failure (CORS, a bad presigned scope) leaves your logs and job dashboard empty, which tempts people to hunt server bugs that don't exist. Empty server-side telemetry for a "failed upload" is itself the clue: the fault is upstream of your app. Go to the client.

- **"The content-type is wrong, so validation is broken."** The content-type the browser receives can be rewritten by the CDN or a serving layer *after* storage. The stored object may be perfectly correct. Check the stored content-type before blaming validation — you may be debugging a serving-header override, not an ingestion bug.

- **"It's a caching bug, purge it."** Reaching for invalidation treats the symptom and hides a cache-*key* bug (two distinct responses sharing a key) or a missing-immutability design flaw. If purging "fixes" it and it comes back, it was never a purge problem.

- **"The virus scanner is down" because files are stuck in `scanning`."** Often the scanner is fine and the file is simply *unscannable* — too large, encrypted, malformed — and your pipeline lacks a distinct outcome for that, so it hangs instead of routing to review. The stuck state is a missing branch, not a dead service.

- **"The transcoder is buggy" for a sideways image.** Orientation is metadata, not a resize defect. People rewrite working resize code chasing a bug that lives in one EXIF tag.

- **"We're storing too much, storage is expensive."** Storage-at-rest is usually cheap; the bill is almost always *egress*. Optimizing storage class while egress burns is polishing the wrong lever. Slice the bill by usage type before touching anything.

- **"The signature is invalid" on a private-media 403.** Half the time the signature is fine and your app authorized the wrong thing, or the expiry was too short and the URL died in transit. "Invalid signature" points at the edge; the fault is often at issue time.

---

## When to stop debugging

The staff judgment that separates a calm incident from a bad one is knowing that *root cause is not the goal during an incident — stability is.* You stop root-causing and start stabilizing when: users are being actively harmed (serving unscanned or malicious content, exposing private files, corrupting derivatives), when the pipeline is backing up unboundedly, or when the bill is actively hemorrhaging. In those moments, mitigate first.

The mitigations are mostly *gates and rollbacks you designed in advance*:

- **Stop serving the bad thing.** The `ready` gate is your friend: if a bad batch got promoted, demote it — pull the affected objects back below `ready` so nothing is served while you investigate. For a suspected malicious-content leak, block at the serving layer immediately; a `Content-Disposition: attachment` header or a serving-domain block turns "executing in the browser" into an inert download in seconds.
- **Shed load before you fall over.** If a burst or a wedged transcoder is drowning the workers, engage backpressure — pause intake or cap concurrency so the system queues instead of collapsing. A degraded upload experience beats a down one.
- **Roll back the change, not the data.** If a deploy broke the pipeline, revert the code; the pristine originals are untouched by design, so you can re-derive everything once the fix lands. This is *why* you always keep the original — it makes the derivative layer disposable and rollback cheap.
- **Kill the money leak.** For runaway egress (a hotlinking site, a retry storm), tighten hotlink defenses or invalidate the leaking signed URLs now; root-cause the source after the meter stops spinning.

**Preserve evidence while you stabilize.** The discipline that makes this safe: *quarantine, don't delete.* Move suspect objects to a held location rather than destroying them, so you can still inspect the exact bytes that caused the incident. Snapshot the state-machine rows and job records for the affected files before you replay or repair them — replaying a dead-letter batch is powerful but it overwrites the evidence of *why* they dead-lettered. Capture the failing request or the leaked URL verbatim. The goal is to be able to reconstruct the failure calmly tomorrow, from artifacts you saved, rather than from memory of a stressful hour. A staff engineer leaves an incident with the fire out *and* the forensics intact.

---

## See also

- [Tools](./tools.md) — the instrument panel these diagnoses are read from.
- [The route up (concepts)](./concepts.md) — the 10-rung ladder whose failure surface this playbook covers.
- [L05 — From Upload to Event to Job](./lessons/L05-upload-event-to-job.md) — the state machine and at-least-once realities behind the stuck-file and race bugs.
- [L09 — Serving Private Bytes at the Edge](./lessons/L09-serving-private-media-at-the-edge.md) — the auth-vs-enforcement split behind the 403 and leaked-link puzzles.
- [Background jobs](../background-jobs/_index.md) — dead-letter queues, retries, and idempotency in depth.
- [Incident response](../incident-response/_index.md) — the mitigate-first, preserve-evidence discipline generalized.
- [Owasp Top 10](../owasp-top-10/_index.md) — the served-file XSS and untrusted-input threats this domain inherits.
