File Uploads And Media. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/high-level-lesson.md)
5. [Files Arent Form Fields](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L01-files-arent-form-fields.md)
6. [The Bucket Model](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L02-the-bucket-model.md)
7. [Presigned Urls Direct Upload](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L03-presigned-urls-direct-upload.md)
8. [Validating Untrusted Uploads](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L04-validating-untrusted-uploads.md)
9. [Upload Event To Job](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L05-upload-event-to-job.md)
10. [Quarantine And Scan](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L06-quarantine-and-scan.md)
11. [Multipart And Resumable Uploads](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L07-multipart-and-resumable-uploads.md)
12. [Making Derivatives](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L08-making-derivatives.md)
13. [Serving Private Media At The Edge](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L09-serving-private-media-at-the-edge.md)
14. [Lifecycle Cost And The Whole System](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/lessons/L10-lifecycle-cost-and-the-whole-system.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/file-uploads-and-media/dictionary.md)


Part 1. Index.

File Uploads & Media.
Handling user files without melting the app server.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

File Uploads & Media, Handling User Bytes Without Melting the App Server.

Self Assessment Rubric (1, 10).

Rate yourself by what you can design on demand, at a whiteboard, without re reading the storage SDK's docs, not by what you've skimmed or could stitch together after an afternoon of prep. The levels are capability anchors, not a reading list. File handling punishes the gap between "I called upload and it worked" and "I have designed an upload path where my app server never touches a byte, the file is validated after it arrives, scanned before it is served, and reaped when it is abandoned." Be honest: an inflated score just means the 500 MB upload, the malware served from your own domain, or the surprise egress bill will teach you the level you skipped.


Part 3. Concepts.

File Uploads & Media, Handling User Bytes Without Melting the App Server.

A guided ladder from first principles to architect level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle, a small deliverable that forces you to do the thinking rather than just read about it. Work them in order; every rung assumes the vocabulary and mechanisms of the ones below it. The spine of the whole guide is one governing idea: your app server should never touch the bytes, it validates, authorizes, signs, and orchestrates, while the client uploads directly to storage and a CDN serves directly from it. Everything else is what you build once the bytes stop flowing through your code.

Rung 1, Beginner Files Aren't Form Fields.

Cluster: Why an uploaded file is a different kind of input, and why the naive path melts

Lesson: L01, Files Aren't Form Fields

A text field is small, bounded, and arrives in a flash. An uploaded file is none of those things: it is a stream of arbitrary bytes, possibly hundreds of megabytes, possibly hostile, carried alongside a little self declared metadata (a filename, a, a length the client claims). The browser packs it into a request body, and the naive server path is to accept that whole body, buffer it in memory, and then write it somewhere. Picture what that costs when the file is large and the uploads are concurrent: each in flight upload holds memory proportional to the file, a request handler is pinned for the entire duration of a slow transfer (a phone on hotel Wi Fi can take minutes), and you slam into hard ceilings, request size limits, gateway timeouts, and body parser caps, that were put there precisely to stop this.

Then there is the question of where the bytes come to rest. There are three candidate homes: the app server's local disk, a database blob column, or a remote object store. Local disk feels simplest and is a trap: modern deploys are ephemeral (the disk is wiped on every restart or redeploy) and, once you run more than one app instance, a file written by one is invisible to the others. Database blobs bloat your rows, your backups, and your query performance. The remote object store, bytes living outside your app entirely, is the answer the rest of this guide builds on, but you can't appreciate why until you feel the pain of the alternatives.

Handle: Take one endpoint you know that accepts a file inline (an avatar upload, a CSV import). Write a half page failure analysis: trace the bytes from browser to final resting place, and mark every point where a 200 MB file or 50 concurrent uploads would hurt, memory, worker occupancy, timeout, size limit, and what happens to already uploaded files when the app instance restarts mid request. Name where the bytes end up and why that location won't survive a second app instance.

Rung 2, Beginner The Bucket Model.

Cluster: Object storage as the standard home for user files

Lesson: L02, The Bucket Model

Object storage, Amazon S3 and its many equivalents, is where user files belong, and its model is worth internalizing exactly. A bucket is a top level container. Inside it, every file is an object addressed by a key: a string like that looks like a filesystem path but is really just a key in a flat namespace, there are no real directories, only a convention of slashes. Each object is bytes plus metadata, the most consequential piece of which is its, the label that later tells a browser whether to render or download it. Objects are private by default: nothing is world readable until you explicitly grant it, and the grown up way to grant temporary access is a signed link (Rung 3), not flipping the whole bucket public.

Two properties shape how you think about the store. Durability is the promise that it will not lose your bytes, famously many nines, achieved by replicating each object across devices and facilities; this is different from availability, the promise that you can reach it right this second. And because the key is the only handle you get, you design a key naming scheme on purpose. You never let the user's chosen filename become the key (that invites collisions, overwrites, and traversal tricks); you mint your own, often a UUID under a per user or per tenant prefix, and store the human filename as separate metadata. Good key design also sets you up for lifecycle rules and access boundaries later.

Handle: Design the bucket layout for one app (say, a product with user avatars, message attachments, and generated report PDFs). Write out: the bucket(s) you'd use and why, a concrete key naming scheme for each file class with a real example key, what metadata you'd attach to each object, and one sentence on why you generate the key instead of using the uploaded filename. Note which of these should be private and which could be public.

Rung 3, Novice Presigned URLs, Bytes Off Your Server.

Cluster: Direct to storage upload, the spine of the whole subject

Lesson: L03, Presigned URLs, Bytes Off Your Server

Here is the move that makes everything else possible. Your app server holds the storage credentials; the client does not. So the app server signs a presigned URL, a URL with a cryptographic signature baked in that grants a narrow, time limited permission to write one specific object key, and hands it to the client. The client then uploads the bytes directly to the object store using that URL. Your app server never receives the file. The whole memory pressure, worker occupancy, and request size problem from Rung 1 simply evaporates, because the heavy byte transfer happens on a path your code is not standing in.

The flow is a three step dance worth memorizing. First, the client asks your API to start an upload (sending the intended filename, type, size); your server validates the request, records a pending row in your database, and returns a presigned URL. Second, the client PUTs the bytes straight to storage against that URL. Third, your server learns the upload finished, either the client calls back, or the bucket fires an event (Rung 5). You can also constrain the signature itself: a presigned POST policy or PUT conditions can cap the content length and pin the allowed content type, so the store rejects a violating upload before it even completes. But sharpen your awareness of the cost of this power: because the bytes bypassed your server entirely, you have not validated them, you have a file in storage that your code has never inspected. That gap is the subject of the next several rungs.

Handle: Implement (or write detailed pseudocode for) the three step presigned upload flow for one file type. Specify: the request the client sends to begin, what your server records before returning the URL, the exact scope you put in the signature (key, expiry, max size, allowed type), the direct upload the client performs, and how the client tells you it's done. End with one paragraph naming precisely what your server still does not know about the file it now owns.

Rung 4, Novice Validating What You Never Saw.

Cluster: Trusting nothing the client declared, and why validation must move after the upload

Lesson: L04, Validating What You Never Saw

Every fact the client attached to the upload is attacker controlled: the filename, the extension, and the declared are all just strings a hostile client can set to anything. A file named cat.jpg sent with can be a Windows executable, an HTML page full of JavaScript, or a 10 GB zip bomb. So you verify the real type by reading the file's magic bytes, the signature in the first few bytes that actually identifies the format, and you match it against an allowlist of types you intend to accept, rather than trusting the label. You enforce size in two places, because they cover different gaps: a condition on the presigned URL so the store refuses an oversized PUT in the first place, and a check against the recorded object afterward, since belt and suspenders is cheap and the two mechanisms fail differently. And you discard the user's filename for storage purposes entirely, you already mint your own key (Rung 2), which defuses path traversal, overwrite attacks, and encoding tricks in one stroke, while keeping the original name only as display metadata.

The structural insight of this rung is the one that reorganizes your whole design: because the bytes went straight to storage and never crossed your server (Rung 3), all real content validation has to happen after the upload lands, running against the object sitting in the bucket. You cannot validate a file's content in the request that hands out the presigned URL, because at that moment the file does not exist yet. This is exactly why validation cannot be a synchronous step you tack onto the upload, it needs machinery that reacts to a completed upload, which is the next rung.

Handle: Write the validation spec for one accepted file type. List: the allowlist of real types and how you detect them from magic bytes, the two size checks and where each lives, your filename/key policy and the specific attacks it defeats, and, the key point, a paragraph explaining why none of this content validation can run inside the presign request and what event it must instead be triggered by.

Rung 5, Intermediate From Upload to Event to Job.

Cluster: The post upload path as asynchronous, staged, idempotent work

Lesson: L05, From Upload to Event to Job

Once you accept that validation, scanning, and processing all happen after the byte transfer, you need a reliable way to find out an upload finished and a disciplined place to do the work. There are two signals. The client can call back to your API ("I'm done"), which is convenient but a liar's channel, the client may crash, lie, or never call. The store can fire a storage event notification (an S3 event / webhook on object creation), more trustworthy because it comes from the storage layer observing reality, not from the client. Mature systems lean on the event and treat the client callback as an optimization. On that signal you do not do the work inline; you enqueue a job, handing the rest of the pipeline to background workers.

Model the file's life as an explicit state machine: pending (presigned URL issued) becomes uploaded (bytes landed) becomes validating becomes scanning becomes processing (derivatives) becomes ready, with failed and quarantined as terminal side branches. The cardinal rule you can defend to anyone: nothing is exposed to other users until it reaches ready. A half scanned, half processed file is not servable. Because this pipeline runs on a queue, it inherits the queue's reality, at least once delivery, so every stage must be idempotent (re running the scan or the resize produces the same result), retryable (transient failures back off and try again), and dead letterable (a file that can't get through lands somewhere a human can see it, rather than blocking the line or looping forever).

Handle: Design the post upload pipeline for one upload type as a state machine. Draw the states and the transitions, and for each transition name the trigger (event vs. callback), the work done, and the failure branch. Mark the single gate before ready and justify it. Then pick one stage and show how it stays correct if the job runs twice.

Rung 6, Intermediate Quarantine and Scan.

Cluster: Treating user content as hazardous until proven safe

Lesson: L06, Quarantine and Scan

User uploaded bytes are hostile input, and the serving surface is wider than "viruses." The baseline pattern is quarantine: uploads land in an isolated bucket or prefix with no public or CDN access, they are scanned for malware (ClamAV or a managed scanning service) as the first pipeline stage, and only a clean result promotes the object to the servable location, infected files are deleted or held for review and are never, ever served. But scanning for known malware is not the whole threat. An HTML or SVG file, if served from your own domain, executes JavaScript in your origin's security context, a stored XSS that can read your users' cookies and act as them. A decompression bomb (a tiny zip that expands to terabytes) can take down a processor that naively unpacks uploads. And the browser's behavior is dictated by the headers you serve: a permissive invites rendering, where forces a download.

Your mitigations are concrete and stackable. Serve all user content from a separate sandbox domain (e.g., usercontent.example.net, not your app's origin) so that even if a malicious file runs script, it runs in a throwaway origin with no access to your session. Set the you serve from your validation result, never from the client's claim, and force downloads with for anything that isn't meant to render inline. Bound your processors so a bomb can't exhaust them. And keep content moderation, detecting NSFW, abusive, or illegal imagery, as a distinct policy concern from malware scanning: same "don't serve until cleared" shape, different detector, different escalation path.

Handle: Design the safety pipeline for a system that lets users upload arbitrary files. Specify: the quarantine location and its access rules, the scan stage and what a clean/infected result does, the serving domain and header policy (which files render inline vs. force download, and where comes from), and one concrete defense against a decompression bomb. Add one sentence distinguishing malware scanning from content moderation and where each would live in your Rung 5 state machine.

Rung 7, Advanced Big Files, Multipart and Resumable.

Cluster: Uploads too large for one request, and the client UX chunking unlocks

Lesson: L07, Big Files, Multipart and Resumable

A single PUT of a large file is a bet you will lose. A multi minute transfer will trip a timeout; a dropped connection anywhere in those minutes loses all progress with no way to resume; and a big body strains buffers on both ends. The professional answer is multipart upload: the client initiates an upload and gets an upload ID, splits the file into independent parts (typically several megabytes each), uploads those parts, in parallel, each retried on its own if it fails, and finally completes the upload, at which point the store stitches the parts into one object. Each successful part returns an identifier (an ETag) that the completion call must supply, and parts carry checksums so a corrupted part is caught rather than silently assembled. There is a crucial cost footnote: if the client walks away mid upload, the parts already uploaded become orphans you are billed to store, so you set a lifecycle rule to abort incomplete multipart uploads after some window and reclaim them.

Chunking is also what makes real upload UX possible, which is why this rung is where client experience comes into its own. Because the file moves in discrete parts, you can show a truthful progress bar (parts or bytes completed over total), you can pause and resume by re sending only the parts that never landed, and you can cancel by aborting the multipart upload and cleaning up. Resumable upload protocols like tus standardize exactly this, a resumable, chunked handshake over HTTP, so a phone that loses signal at 80% resumes from 80% instead of starting over. This is where drag and drop, progress, cancel, and resume stop being decoration and become a direct consequence of how the bytes are transferred.

Handle: Design a large file upload (say, a 2 GB video from a flaky mobile connection). Specify: the multipart flow (initiate becomes part upload becomes complete) and a sensible part size, how parts are parallelized and individually retried, what the completion step needs from each part, and the lifecycle rule that reaps abandoned parts. Then map three UX affordances, progress, pause/resume, cancel, each to the specific multipart mechanism that implements it.

Rung 8, Advanced Making Derivatives.

Cluster: Turning one original into the many forms an app serves, async, idempotent, fanned out

Lesson: L08, Making Derivatives

Apps rarely serve the file the user uploaded; they serve derivatives of it, and generating them is a fan out pipeline stage. For images that means resized thumbnails and responsive variants at several widths (so a phone doesn't download a 4000px image to show it at 300px), transcoding to modern formats (WebP, AVIF) with fallbacks for older clients, and EXIF stripping, removing the embedded metadata, which matters twice over: it deletes privacy sensitive data like GPS coordinates the camera baked in, and it lets you apply the orientation flag so photos stop rendering sideways. For video the equivalent is transcoding the original into a bitrate ladder of renditions (several resolutions and qualities) and packaging them for adaptive streaming (HLS or DASH), so a player can switch renditions on the fly as bandwidth changes.

The central design decision is when to make derivatives. Pre generating everything on upload gives fast serves but spends storage and compute on variants nobody may ever request. Generating on the fly at first request and caching the result is lazy and cheap at rest but pays a slow first hit and needs a caching layer in front. Either way, two disciplines are non negotiable. First, key each derivative deterministically, a function of the original's identity and the transform parameters, so that under the at least once retries of Rung 5, re running the job overwrites the same key and produces the same result instead of duplicating work or objects; the pipeline must be idempotent. Second, always keep the pristine original, untouched, because every derivative is disposable: if you add a new size, change formats, or find a bug in the resizer, you regenerate from the original rather than from a lossy copy.

Handle: Design the derivative pipeline for one media type. For images: list the exact variants (sizes, formats) you'd generate, where EXIF stripping happens and why. For video: sketch the rendition ladder and the streaming package. Then decide pre generate vs. on the fly for your case and justify it on storage/latency grounds, define the deterministic key scheme that makes the job idempotent, and state your rule for retaining the original.

Rung 9, Expert Serving Private Bytes at the Edge.

Cluster: CDN performance and access control, designed together

Lesson: L09, Serving Private Bytes at the Edge

Serving is its own design problem, and performance and access control have to be solved in the same breath. You put a CDN in front of the object store so bytes are cached at edge locations near users, latency drops, and the origin is shielded from load. That pulls in the whole caching vocabulary: the cache key that decides what counts as "the same" object, headers that set how long edges hold it, immutable or content addressed URLs (where the URL contains a hash of the bytes, so a changed file gets a new URL and you never fight a stale cache), and invalidation for the cases where you must actively purge. For public media that's most of the story. The hard part is private media behind a CDN, content only certain users may see, which sounds like a contradiction with edge caching but isn't.

The resolution is signed URLs or signed cookies: time limited, cryptographically signed grants that the CDN edge validates on its own, without calling back to your app on every request. The discipline is knowing exactly where the two halves live. Authorization happens in your app, at issue time, when a user requests access, your code checks that this user may see this object and, only if so, mints a short lived signed URL. Enforcement happens at the edge, on the signature, the CDN checks the signature and expiry and serves or refuses, trusting that your app already did the authorizing. Short expiries limit the damage of a leaked link. You also serve video correctly with HTTP range requests (so a player fetches and seeks byte ranges instead of pulling the whole file), and you defend against hotlinking (other sites embedding your media) and signed URL replay. "Private file behind a public CDN" is a real, solvable design, not an oxymoron.

Handle: Design the serving layer for an app with both public and private media. Specify: the CDN cache strategy (cache keys, how you bust a changed file via immutable/versioned URLs), and for private media the signed URL flow end to end, where authorization is checked, what goes in the signature, the expiry you'd choose and why, and what the edge does with it. Add how you'd serve a seekable video and one defense against a leaked or hotlinked URL.

Rung 10, Master Lifecycle, Cost, and the Whole System.

Cluster: Synthesis, composing the pipeline and defending its failure behavior and its bill

Lesson: L10, Lifecycle, Cost, and the Whole System

The final rung is composition and consequence. You assemble everything, direct upload, client untrusted validation, quarantine and scan, the async state machine, multipart/resumable transfer, the derivative pipeline, and CDN + signed serving, into one system whose failure behavior and cost you can defend at a whiteboard. Two concerns that were background now move to the front. The first is storage lifecycle: rules that transition cold, rarely accessed objects to cheaper archival storage classes, expire temporary artifacts and incomplete upload parts, reap orphans (derivatives whose original was deleted, uploads stuck below ready, abandoned multipart parts), and satisfy retention and deletion obligations, GDPR style erasure and legal holds, with the sharp corner that deletion must cascade across the original, every derivative, and the CDN caches, or a "deleted" file lives on at the edge. The second is cost, which surprises teams: storage at rest is usually cheap, and egress and CDN bandwidth dominate the bill, which is why a CDN (fewer origin fetches) and content addressed deduplication (hash the bytes, store identical uploads once) are cost architecture, not just performance tricks.

What separates the master is the ability to narrate the whole failure surface and point to the mechanism that contains each part: abandoned upload becomes pending state timeout and multipart abort lifecycle; forged content type becomes magic byte validation; malware becomes quarantine and scan before promote; decompression bomb becomes bounded processors; XSS via served file becomes sandbox domain plus; orphaned parts and derivatives becomes lifecycle reaping; stale content becomes immutable URLs; leaked private link becomes short expiry signed URL; runaway spend becomes egress aware serving, dedup, and cost dashboards. You design for observability (upload success rate, pipeline latency and backlog depth, scan/transcode failure rates, cost per file) and backpressure so a traffic spike or a wedged transcoder degrades gracefully instead of unbounded. And the senior judgment is stating plainly which residual risks you accepted, the moderation you don't do, the retention you keep longer than strictly needed, the derivative formats you skipped, and naming the trigger that would make you revisit each.

Handle: Produce an end to end design dossier for one non trivial media system of your choosing. Include: the full upload to serve path referencing each prior rung; the storage lifecycle rules (transitions, expirations, orphan reaping, deletion cascade including CDN); a cost model naming where the money actually goes and the two levers you'd pull; an observability section (the signals you'd dashboard); a failure mode table mapping each failure to the mechanism that contains it; and a short written defense of the residual risks you chose to accept and the trigger that would force a rethink, the kind you could present to a skeptical principal engineer.


Part 4. High Level Lesson.

File Uploads & Media, The Complete Mini Course.
Standalone. Read top to bottom, then use it as the spine for spoken Q&A, every term is defined where it first appears.

The governing idea, held through all ten parts: your app server should never touch the bytes. It authorizes, validates, signs, and orchestrates, but the client uploads directly to storage, and a CDN serves directly from storage. Everything here is what you build once the bytes stop flowing through your own code: how you hand out that permission safely, how you check what landed without ever seeing it in transit, how you keep it quarantined until proven safe, how you turn one original into the many forms an app serves, and how you serve it back out fast, privately, without going bankrupt on bandwidth.

Ten parts, one per rung. Each gives you the mental model, a worked example, and a short self quiz. Say your answers out loud before checking, that's the point of a voice companion.

Part 1, Files Aren't Form Fields.

The Handle.

A text field is small, bounded, instant. An uploaded file is categorically different: a stream of arbitrary bytes, possibly hundreds of megabytes, possibly hostile, carried alongside self declared metadata (filename, claimed, claimed length) that a client can set to anything. Route that stream through the same handler that parses a form post and you've signed up for a problem whose size you don't control and whose contents you haven't inspected.

The Mechanism.

A browser packages the file into a request body. The naive app server receives that on a normal HTTP handler and has to buffer the whole body, into memory, or spooled to disk, before it can write it anywhere permanent. Play out concurrency: each in flight upload holds memory roughly proportional to its size for the entire transfer duration. A phone on hotel Wi Fi uploading 200 MB might take minutes, and for those minutes a worker thread is pinned babysitting one slow connection, unavailable to anyone else. Fifty concurrent uploads and your API tier becomes an upload relay with a hard ceiling that has nothing to do with your real business logic capacity.

You also slam into walls put there deliberately by other engineers: body size limits at your load balancer, gateway/idle timeouts, body parser memory caps. You can't raise these arbitrarily, the same limits protecting you from slow uploads are protecting you from someone sending an effectively infinite body to exhaust memory.

Where do buffered bytes rest? Three candidates, two of them traps. Local disk feels simplest and is wrong twice over: deploys are ephemeral (disk wiped on restart/redeploy), and once you run more than one app instance, a file written by instance A is invisible to instance B. A database blob column avoids the multi instance problem but bloats rows, backups, and every query that has to skip past megabytes it doesn't need. A remote object store, bytes living entirely outside your app's process and disk, is the answer the rest of this guide builds on.

Worked Example., multipart body, handled inline. An 80 MB upload from slow mobile data: the body parser buffers tens of megabytes per in flight request; the transfer takes 90 seconds, pinning one worker in a pool of 20 for that whole time. Twenty simultaneous avatar uploads saturate the entire pool with nothing but multipart parsing, logins and page loads queue behind them or time out. The bytes land on local disk at. Fifteen minutes later a routine deploy restarts the container. The file is gone; nothing noticed.

Check Yourself.
Why does buffering an upload in memory create a problem that scales with concurrency, not just file size?
Name the two failure modes of local disk storage, and why each worsens with more than one app instance.
What do request size limits and timeouts actually protect against, and why can't you just raise them?

Answers
Each concurrent upload holds memory and pins a worker for its whole transfer, fifty concurrent slow uploads means fifty workers tied up simultaneously, exhausting the pool and starving every other request type.
Ephemeral disks are wiped on restart/redeploy, so nothing written there is durable; and a file written by the instance that handled the upload is invisible to a different instance handling a later read. Both worsen with scale because you don't control which instance serves which request.
They protect against unbounded resource consumption, a body size cap stops an effectively infinite body from exhausting memory, a timeout stops a connection held open forever. Raising them just enlarges the vulnerability window; you're still buffering arbitrary bytes through your own process either way.

Part 2, The Bucket Model.

The Handle.

Object storage, S3 and its equivalents (GCS, Azure Blob, R2, MinIO), is where user files belong. Internalize its model precisely: buckets, keys, objects, content type, private by default, durability vs. availability, and deliberate key design.

The Mechanism.

A bucket is a top level container. Inside it every file is an object, addressed by a key, a string like that looks like a path but isn't: object storage is a flat namespace, a key value map from string to bytes. Slashes are pure convention; there's no folder object created or deleted independently of what appears "inside" it, prefix listing works efficiently, but folder level operations don't exist.

Each object is bytes plus metadata, the most consequential being, later dictating whether a browser renders inline, plays, or downloads. Set it deliberately; never trust the client's claim (Part 4).

Objects are private by default. Grant access explicitly, and the mature way to grant temporary, scoped access is a signed link (Part 3 for writes, Part 9 for reads), not flipping a whole bucket public, which grants blanket access forever.

Two properties are easy to conflate. Durability is the promise the store won't lose your bytes, typically "eleven nines," achieved by replicating across devices and facilities. Availability is whether you can reach the object right now. A store can be extremely durable (bytes safe, replicated) while briefly unavailable (a regional blip). "Durable" doesn't mean "always up."

Because the key is your only handle, design a key naming scheme on purpose. Cardinal rule: never let the user's filename become the key. Two users uploading photo.jpg collide or overwrite; a crafted filename  invites path traversal tricks. Mint your own key server side, and store the human filename separately as display only metadata. Good key design also sets up lifecycle rules and access boundaries (Part 10): "everything under " is a query the store already understands.

Worked Example.

A social app: bucket with three prefixes, (public ish, CDN cacheable), (private, scoped to conversation membership), (private, server generated). Metadata on each: validated, (display only). The key alone encodes the authorization boundary, you can tell which conversation an attachment belongs to just from its key, which is exactly what the access check code needs when minting a signed URL later.

Check Yourself.
Why is "the key looks like a path" useful but misleading if taken literally?
Name two concrete failure modes of using the client's filename as the storage key.
Explain durability vs. availability with a scenario where a store is highly durable but briefly unavailable.

Answers
Slashes are just characters, no folder object exists independently. Prefix listing is efficient, but there's no folder level create/delete/rename to rely on.
Collisions/overwrites between users with the same filename; path traversal injection if any code naively concatenates the filename into a path. Both are eliminated by server minted keys.
Durability is the probability bytes are never lost, via physical replication. Availability is whether you can fetch right now. A regional network issue can make an object briefly unreachable while every replica remains intact, the two are independent.

Part 3, Presigned URLs: Bytes Off Your Server.

The Handle.

The spine of the subject. The app server holds storage credentials; the client never does. It signs a presigned URL, a URL with a cryptographic signature granting narrow, time limited permission to write one specific key, and hands it to the client, who uploads directly to storage. Your app server's code is never in the data path.

The Mechanism.

Think permission slip, not courier. The naive model makes your server the courier, receiving the package, carrying it to the warehouse. Presigning instead writes a slip: "this caller may drop this package at this location, before this time, nowhere else." The caller delivers it themselves.

Mechanically: storage APIs are HTTP requests authenticated by a signature computed from a secret key. Normally your backend computes that signature at request time, secret never leaving the process. A presigned URL is that same signature computed in advance, for a request someone else will make, handing over the URL (never the secret). The provider independently recomputes the expected signature and compares; if it matches, it honors the request, no idea who the caller "really" is beyond "held a URL signed by someone with the key." Signing is delegable; the secret is not. That's the entire trick.

What makes delegable safe is what's encoded in the signature: the exact key, so the client can't redirect the write; the method (typically PUT), so the URL can't be repurposed for delete or list; a short expiration (minutes, not hours, every minute it survives is a minute a leaked URL in browser history or a proxy log stays usable); and optional conditions, expected, a ceiling, enforced by storage itself, not your app code.

The flow, three steps. First, the client asks your API to start an upload (filename, claimed type, claimed size); your server checks auth, checks the claimed type/size against an allowlist, mints a storage key itself (never client supplied), records a pending row, and returns a scoped presigned URL. Second, the client PUTs bytes straight to storage against that URL, no app issued auth header, just the embedded signature. Third, your server learns completion either via client callback ("I'm done") or a storage event (Part 5), the latter trustworthy because it comes from the store observing reality, not a client that could crash or lie.

The sentence that reorganizes everything downstream: because bytes bypassed your server, you have not validated them. You own a file your code has never inspected, not its true type, size, or content. That gap is the entire subject of Part 4.

Two shapes exist: presigned PUT (one URL, one PUT with the whole body, what this guide assumes) and presigned POST (a URL plus signed form fields for a browser, letting you declare a richer policy, size ranges, required fields, declaratively). Both accomplish the same goal.

Worked Example.

Avatar slot. Client calls. Server checks auth, allowlist, size ceiling; mints; presigns a PUT with and conditions pinning and a; inserts; returns. Client does, the header must match the signed condition byte for byte, or storage 403s with a signature mismatch (the single most common first integration bug). Client calls as a hint. Proof this is the real mechanism: kill the app server right after step one, the upload still succeeds, because storage never needs it again.

Check Yourself.
Why is signing delegable but the secret key not?
What does a presigned URL's signature guarantee, and, critically, what doesn't it guarantee?
Your server crashes after signing but before the client PUTs. Does the upload still succeed? Why?

Answers
A signature is computed from a secret, not the secret itself, handing one out for one narrow scoped request reveals nothing about the underlying key.
It guarantees the request matches what was authorized at signing time (key, method, embedded conditions). It does not guarantee anything about what's actually inside the bytes, a client can PUT arbitrary content under a spoofed.
Yes. The signature was already embedded in the URL; the provider verifies it independently. Your server's job in the data path ends the instant it returns the signed URL.

Part 4, Validating What You Never Saw.

The Handle.

Every fact the client attached is attacker controlled, filename, extension, declared are just strings. cat.jpg labeled can be an executable, an HTML/JS payload, or a zip bomb. Verify the real type from the bytes, enforce size twice, and accept that none of this can happen synchronously, at sign time the file doesn't exist yet.

The Mechanism.

Verifying real type means reading magic bytes, a signature at the file's start baked into the format spec, independent of any claim. JPEG starts; PNG starts; PDF starts. You can't fake these without producing a file that no longer parses as that format. Match against an allowlist for the upload slot; reject anything else, regardless of declared type.

Size gets enforced twice, deliberately redundant, because the mechanisms fail differently. First, a condition on the presigned URL itself  so storage refuses an oversized PUT before it completes. Second, a post landing check re reading the object's actual size from storage metadata, catching a misconfigured presign call, a provider quirk, or a multipart path (Part 7) that doesn't route through the same single PUT condition. Belt and suspenders is cheap; a single point of failure on something security relevant is not.

Filenames get discarded for storage purposes entirely. Minting your own key (Part 2) instead of deriving one from the client's filename defuses path traversal, overwrite attacks, and encoding tricks (double extensions like photo.jpg.exe) in one stroke, none have anywhere to land if the filename never becomes an addressable path.

The structural point that reorganizes everything downstream: because bytes go straight to storage and never cross your server, all content validation has to happen after the upload completes, against the object as it actually sits in the bucket. There is no request in flight at the moment the file becomes inspectable, so validation can't be a synchronous step on the presign request, it has to be triggered by something that fires once the upload is genuinely done. Building that trustworthy "done" signal is Part 5.

Worked Example.

Avatar slot spec. Allowlist, detected by matching the first 12 bytes against a hardcoded magic byte table. Size: on the presign call, plus a post landing re check of ContentLength. Filename: vacation.jpg stored only as original filename metadata; the real key is, with derived from the validated magic byte result, not the client's extension. Why none of this runs in the presign request: at that moment only a claim about a file exists, not the file itself.

Check Yourself.
Why are magic bytes a structurally stronger signal than the declared?
Why check size again after landing if you already set a signed?
Why can't content validation run inside?

Answers
Magic bytes are part of the format's spec, a valid JPEG must start. A header is just a string the client chose; nothing requires the bytes after it to match.
The two checks are enforced by different systems at different times and can fail independently, the signed condition depends on correct configuration and provider enforcement on every path (which multipart may bypass); the post landing check is an independent verification of the object as it actually exists.
At that moment only the client's claims exist, no bytes have reached anywhere your code can inspect, since the transfer happens afterward directly against storage.

Part 5, From Upload to Event to Job.

The Handle.

Once validation, scanning, and processing all happen after the transfer, two problems follow: how do you reliably learn an upload finished, and where do you do the work without blocking on it? A storage event triggers an enqueued job, run against an explicit state machine where nothing is servable until the final state.

The Mechanism.

Two signals, unequally trustworthy. The client callback ("I'm done") is convenient but a liar's channel, the client can crash, lie, or never call. The storage event notification (an S3 "object created" event or equivalent webhook) is structurally more trustworthy because it originates from the system that is the source of truth about whether bytes exist. Mature systems treat the event as real and the callback as a pure UX optimization, instant feedback, never load bearing for anything security or correctness sensitive.

On that signal, don't do the work inline, enqueue a job, handing it to background workers so slow, unpredictable work (a scan, a transcode) never blocks the request/response cycle.

Model the file's life as a state machine: pending (URL issued) becomes uploaded (event fired) becomes validating (Part 4) becomes scanning (Part 6) becomes processing (Part 8) becomes ready (may be shown to users), with failed/quarantined as terminal side branches any stage can hit. The cardinal rule: nothing is exposed until it reaches ready. A half scanned file is not "mostly done", it's an unvalidated object sitting in a bucket.

Queues offer at least once delivery, a job might run twice on redelivery. Every stage therefore needs to be idempotent (rerunning produces the same end state, not duplication or corruption), retryable (transient failures back off and retry), and dead letterable (a job that can't get through after reasonable retries surfaces to a human instead of looping forever or vanishing).

Worked Example.

Message attachment pipeline. pending: presigned URL for. Trigger to uploaded: an ObjectCreated event via SQS flips the row. Trigger to validating: enqueues a magic byte/size job; pass becomes scanning, fail becomes failed. Trigger to scanning: malware scan; clean becomes processing, infected becomes quarantined (object deleted, done). Trigger to processing: thumbnail job (skipped for PDFs); success becomes ready. Gate before ready: every prior stage must report success. Idempotency: if the scan job runs twice, the second run re scans the same key, produces the same verdict, writes the same transition, keyed by object identity, not "an event happened."

Check Yourself.
Why is a storage event more trustworthy than a client callback, and what's the callback still good for?
State the cardinal rule; what breaks if you serve a file at uploaded instead of ready?
What three properties does at least once delivery force on every stage, and what does each protect against?

Answers
It originates from the store observing reality, not a client that can crash or lie. The callback remains useful as instant UX feedback but never as an authoritative signal.
"Nothing is exposed until ready." Serving at uploaded means exposing an object that hasn't been validated, scanned, or had required derivatives generated, access to something never verified safe or complete.
Idempotent (duplicate delivery doesn't corrupt or double create), retryable (transient failures back off rather than hard failing), dead letterable (unrecoverable jobs surface to a human instead of looping or vanishing).

Part 6, Quarantine and Scan.

The Handle.

Passing Part 4's format/size checks doesn't mean a file is safe, only structurally what it claims to be. Safety is answered by quarantine (a physically enforced holding area) and scanning before anything is promoted to servable status.

The Mechanism.

A hospital doesn't hand a "biological sample" package straight to a bedside nurse, it goes to receiving, gets tested, and only then moves inward. A file can pass every structural check and still carry a virus appended after valid image data, or be a perfectly valid SVG (just XML) that's also a script stealing session cookies on render, or a valid ZIP that decompresses to fifty terabytes.

Why a separate quarantine bucket, not a status flag? A flag is a promise every future code path must remember to check, a new feature, a debug script, a misconfigured CDN can all forget. A physically separate bucket (or prefix with a policy denying public/CDN access) makes the guarantee infrastructure enforced: even if application code forgets, the unscanned object is physically unreachable. That's defense in depth.

So: uploads land in quarantine with no public/CDN access. A scan job (same event pattern as Part 5) fetches the object, runs a malware scanner (ClamAV or commercial, matching known malicious signatures), and on clean copies, not moves, it to production; on dirty, deletes the quarantine copy and marks rejected. Copying keeps the quarantine copy independently auditable until the production copy is confirmed.

Be precise about what signature matching catches: known malware, renamed executables, malicious macros. It does not catch zero days; a file that's valid and non malicious in isolation but dangerous because of how you serve it (an SVG with isn't "infected", it's doing exactly what the spec allows); decompression bombs (not malware, an amplification attack); or anything scanned before real decoded content exists, like an encrypted archive.

XSS via served file is the hazard engineers most often miss. SVG is XML and can contain, embedding HTML. If a browser renders it with a permissive content type, the script runs in the security context of whatever origin served it, which is why serving origin choices (Part 9) are a security decision. Mitigations, stacked: serve from a separate cookieless subdomain (usercontent.example.net) so a script has zero access to app session cookies; set from your validated result, never the client's claim; for anything not meant to render inline; so the browser can't override your declared type; and for SVG, sanitize (strip scripts/handlers/foreign objects) or reject outright, a sanitizer produces a new file you trust because you built it.

Decompression bombs: a small file engineered to expand enormously on decode, nested ZIPs, or a "pixel bomb" whose declared dimensions decode to a memory exhausting bitmap. Defenses: check declared dimensions/entry counts before full decode and reject anything absurd; cap decoded output size and abort a stream that exceeds it; run decoding in an isolated, resource limited worker so a bomb kills one disposable box, not your whole fleet.

Fail closed, not open. If the scanner is down or an archive is unscannable, stay in a non ready state and retry with backoff, never silently default to ready. An attacker who can knock over your scanner shouldn't thereby get a bypass.

Worked Example.

Attachment pipeline extended. Two buckets: (no public/CDN grant, verified as IAM policy) and. An ObjectCreated event enqueues a scan job in an isolated container. ClamAV match becomes rejected, quarantine copy deleted. Clean scan becomes format specific checks: re verify magic bytes; SVG gets sanitized or rejected; image dimensions checked before decode. All pass becomes copy to prod, delete quarantine copy. Serving time, independently, always, cookieless origin, worth having even with a flawless scanner, since it covers hazard classes the scan step didn't anticipate.

Check Yourself.
Scanner reports clean, safe to render inline? Justify precisely.
Why copy quarantine becomes production instead of flipping a status flag in place?
Scanner times out from overload, what happens to the object's status, and why does the alternative create a hole?

Answers
Not necessarily, signature matching says nothing about format native hazards like an embedded SVG, which is non malicious by signature but dangerous to render. Need separate format hazard defenses too.
A flag is a promise every future code path must remember; a separate bucket with its own policy makes "unscanned is unreachable" infrastructure enforced rather than convention dependent, and copying keeps the quarantine copy auditable until production is confirmed.
Stays non ready, retried with backoff, never defaults to ready. Failing open means an attacker's cheapest move is to overload the scanner to bypass it entirely.

Part 7, Big Files: Multipart and Resumable Uploads.

The Handle.

A single PUT of a large file is a bet you'll lose: a multi minute transfer trips timeouts, a dropped connection loses all progress, a huge body strains buffers. Multipart upload splits the file into independently uploaded, independently retried parts, and is also what makes real upload UX (progress, pause/resume, cancel) a direct consequence of how bytes move, not decoration.

The Mechanism.

The client initiates a multipart upload against a key and gets an upload ID. It splits the file into parts (several MB each, providers enforce a minimum around 5 MB except the last), uploads them individually tagged with the upload ID and part number. Parts upload in parallel and retry independently, one flaky part doesn't touch parts that already succeeded. Each successful part returns an ETag, collected and supplied in the final complete call, which tells the provider which parts, in what order, to stitch into one object. Parts carry checksums so corruption is caught at completion, not silently assembled.

Cost footnote: an abandoned multipart upload leaves its already uploaded parts sitting in the bucket as orphaned parts you're billed to store. The fix is a lifecycle rule (Part 10) that auto aborts incomplete multipart uploads after a window (a day, a week), reclaiming the storage.

The UX payoff is the mechanism, viewed from the client side. Progress: truthful, because discrete parts are individually tracked. Pause/resume: completed parts are already durably stored; the client stops sending new parts to pause, and on resume queries which part numbers already landed and sends only the rest. Cancel: calls abort multipart upload, discarding every uploaded part immediately rather than waiting for a lifecycle rule.

tus and similar resumable protocols formalize this into a standardized HTTP handshake: create an upload resource, send chunks with an offset header, query the server for "how many bytes have you received" to resume precisely, the mechanism that lets a phone losing signal at 80% resume from 80% instead of restarting.

Worked Example.

2 GB video, flaky mobile connection. Key; server initiates, returns upload ID plus presigned URLs per part. Part size 8 MB ( 250 parts), small enough that losing one costs only 8 MB of retransmission. Client runs 4 concurrent part uploads, each retrying independently. On all ETags collected, completes with the ordered list. Lifecycle rule: any multipart upload incomplete after 24 hours auto aborts. UX: progress bar shows; pause/resume works because the client persists which part numbers succeeded and only re sends the gaps; cancel calls abort multipart upload directly.

Check Yourself.
Why doesn't one failed part require retrying the whole file, and what tracking makes that work?
What goes wrong cost wise if a client abandons a multipart upload with no lifecycle rule, and what fixes it?
What does the client need to know to resume correctly, and which mechanism supplies it?

Answers
Parts are tracked and retried independently under a shared upload ID; the client tracks which part numbers have confirmed ETags so it knows exactly what still needs (re )sending.
Already uploaded parts remain stored indefinitely, incurring cost with no finished object. A lifecycle rule auto aborting incomplete uploads after a reasonable window reclaims that storage.
Which part numbers already succeeded, so it re sends only the missing ones; tus formalizes this by letting the client query the server's received offset instead of tracking purely client side.

Part 8, Making Derivatives.

The Handle.

Apps rarely serve the exact uploaded file, they serve derivatives: thumbnails, responsive variants, modern formats with fallbacks, video bitrate ladders. Generating these is an async, fan out stage with two non negotiable disciplines: deterministic, idempotent keying, and always retaining the pristine original.

The Mechanism.

For images: thumbnails and responsive variants at several widths, so a phone displaying at 300px isn't forced to download a 4000px original. Transcoding to WebP/AVIF for better compression, with JPEG/PNG fallback. EXIF stripping, for two distinct reasons: privacy (EXIF often carries GPS coordinates you shouldn't leak) and correctness (the orientation flag must be read and applied so sideways photos render right side up, then the rest is discarded).

For video: transcoding into a bitrate ladder of renditions (e.g., 360p/1 Mbps, 720p/3 Mbps, 1080p/6 Mbps) packaged for adaptive streaming (HLS/DASH), letting a player switch renditions as bandwidth changes.

The central decision is when. Pre generating at upload time gives fast serves forever but spends compute/storage on variants nobody may ever request. On the fly, cached on first request, is cheap at rest but pays a slow first hit and needs a caching layer. Neither is universally right, a photo feed where nearly every upload gets viewed at multiple sizes leans pre generate; a rarely reopened document preview feature leans on the fly.

Two disciplines regardless of timing, because this stage inherits at least once queue semantics. Deterministic keying: a derivative's key should be a pure function of the original's identity plus transform parameters (e.g., ), this makes the stage idempotent, since a redelivered job overwrites the same key instead of creating a duplicate under a new random key. Always keep the pristine original untouched, every derivative is disposable; if you add a size, switch formats, or find a resizer bug, you regenerate from the original rather than compounding lossy transforms.

Worked Example.

Photo sharing feature. Derivatives: w200.webp, w800.webp, w200.jpg, w800.jpg. EXIF stripping runs first: apply orientation, then discard GPS/camera metadata from every derivative. Timing: pre generate on ready, because nearly every photo is viewed in feed and often full screen within minutes, eager cost beats slow first view latency. Key, a redelivered job recomputes the identical key and overwrites cleanly, no orphaned duplicates.

Check Yourself.
Give the two distinct reasons for stripping EXIF, and why resizing alone doesn't cover one of them.
What breaks if a derivative key includes a random UUID instead of being deterministic?
Name a product favoring pre generation and one favoring on the fly, and the traffic shape difference driving the choice.

Answers
Privacy (GPS/camera metadata leakage) and correctness (orientation flag must be applied). Resizing alone doesn't touch metadata or orientation, those need explicit processing.
A redelivered job would generate a second derivative under a new key, indistinguishable from a legitimate one, duplicate storage, no reliable overwrite path when regenerating.
A photo feed (near 100% of uploads get viewed at multiple sizes) favors pre generation; a document preview feature (most documents never reopened) favors on the fly with caching. The driver is the fraction of uploads whose derivatives actually get requested.

Part 9, Serving Private Bytes at the Edge.

The Handle.

Performance and access control must be solved together. A CDN caches bytes near users and shields the origin, but for private media, the edge has to enforce access without calling back to your app on every request, which is what signed URLs/cookies are for.

The Mechanism.

A CDN caches objects at edge locations near users. The cache key (typically the URL) decides what counts as "the same object"; headers set how long the edge holds a copy. The cleanest pattern is immutable/content addressed URLs, a URL embedding a hash or version of the content, so a change produces a new URL and the old one keeps serving old but still accurate bytes forever, harmlessly. This mostly sidesteps cache invalidation, the fiddly process of actively telling edges "purge this."

For private media the sound contradictory but isn't answer is signed URLs/cookies: time limited, cryptographically signed grants the CDN edge can validate on its own, no call back to your app per request. The discipline: authorization happens in your app, at issue time (does this user own/belong to this object, checked once, and only if it passes, a short lived signed URL is minted). Enforcement happens at the edge, on the signature alone (valid and unexpired becomes serve; otherwise refuse), trusting the app already did the real check. Keep expiries short, same reasoning as Part 3: a leaked URL (browser history, a screenshot, a referrer leak) stays exploitable for its whole remaining window.

Video needs HTTP range requests, fetching/seeking specific byte ranges instead of the whole file, both storage and CDN passing them through so scrubbing works. Defend against hotlinking (other sites embedding your media, consuming your bandwidth) and signed URL replay, short expiries are the primary defense; referrer/origin checks are a secondary one.

"Private file behind a public CDN" is a real, solvable design: cleanly separate where you decide (app, at mint time) from where you enforce (edge, per request).

Worked Example.

Public photos, a changed photo gets a new hash and URL, no invalidation needed. Private attachments: opening a conversation triggers a server side membership check; on pass, a 5 minute signed URL is minted per attachment. The edge validates signature/expiry with no app call back. Video is served with range request support end to end so scrubbing works. A leaked signed URL is only exploitable for 5 minutes; reopening the conversation mints a fresh one.

Check Yourself.
Why isn't "private file behind a public CDN" a contradiction, what does the app check, and what does the edge check?
Why do immutable URLs largely eliminate active invalidation?
Why does video specifically need range request support?

Answers
The app checks authorization once, at mint time, using full stateful knowledge. The edge checks only signature validity and expiry, a cheap, stateless check trusting the app's prior decision.
The URL changes whenever content changes, so an edge still serving the old URL is, by construction, correctly serving old but accurate bytes, nothing is ever stale relative to what its URL represents.
A player needs to seek to arbitrary points without downloading everything before that point, range requests fetch just the needed byte range.

Part 10, Lifecycle, Cost, and the Whole System.

The Handle.

Composition and consequence: assemble everything into one system whose failure behavior and cost you can defend at a whiteboard. Storage lifecycle and cost move from background to front, and the master skill is narrating the whole failure surface with the mechanism that contains each piece.

The Mechanism.

Storage lifecycle has four jobs. Transition rules move cold objects to cheaper archival storage classes, a great trade for something generated once, downloaded once. Expiration rules delete temporary artifacts (surviving quarantine copies, staging objects) after a window. Orphan reaping cleans up objects that lost their reason to exist: a derivative whose original was deleted, an upload stuck below ready because its job died without a dead letter path, abandoned multipart parts a lifecycle abort didn't reach. Retention/deletion obligations, GDPR erasure, legal holds, industry retention minimums, must be modeled explicitly, since "delete after 90 days" and "retain financial records seven years" can directly conflict if you haven't reasoned about which objects each rule covers.

The sharp corner: deletion must cascade, original, every derivative, and CDN caches. Delete only the origin and a CDN edge under a year long keeps serving it; "we deleted it" becomes a claim you can't back up under audit. Partial deletion looks completed only from inside your database.

Cost reliably surprises teams, because intuition points at the wrong line item. Storage at rest is usually cheap, especially with archival tiers. What dominates is egress and CDN bandwidth, a photo stored once but viewed ten thousand times costs little to store and a lot to serve, repeatedly. This reframes two earlier mechanisms as cost architecture: a CDN reduces origin egress by absorbing repeat requests at the edge; content addressed deduplication, hashing incoming bytes and storing identical content once, directly cuts storage and serving for popular shared content.

Mastery is narrating the whole failure surface with the containing mechanism, without hesitation: abandoned upload becomes pending timeout + multipart abort (Parts 5, 7); forged content type becomes magic byte validation (4); malware becomes quarantine and scan (6); decompression bomb becomes bounded resource capped processors (6); served file XSS becomes sandbox domain + headers (6, 9); orphaned parts/derivatives becomes lifecycle reaping (this part); stale cache becomes immutable URLs (9); leaked private link becomes short signed URL expiry (9); runaway spend becomes egress aware serving, dedup, cost dashboards (this part).

Two more disciplines: observability, upload success rate, pipeline latency/backlog depth, scan/transcode failure rates, cost per file. Backpressure, a traffic spike or wedged transcoder should degrade gracefully (queue grows, uploads still accepted) rather than collapse or silently skip stages.

The senior judgment call: state which residual risks you've chosen to accept, and why, plus the trigger that would make you revisit each, the moderation you're not doing yet, the retention window kept a little longer than strictly necessary, the derivative formats skipped for now. A system with zero stated residual risk hasn't been examined honestly enough, every real system has tradeoffs; naming yours on purpose is the mark of seniority.

Worked Example.

A document sharing attachment system, as you'd present it to a skeptical principal engineer. Path: presigned PUT into quarantine (3) becomes magic byte/dual size validation (4) becomes event triggered scan in an isolated worker (5, 6) becomes deterministically keyed PDF preview generation (8) becomes signed URL serving from a cookieless subdomain, 10 minute expiry (9). Lifecycle: incomplete multipart uploads abort after 24 hours; quarantine objects surviving 48 hours alert on call; orphaned derivatives are reaped nightly; deletion cascades through original, derivatives, and a CDN purge, confirmed only when all three succeed. Cost: storage at rest is a rounding error; CDN egress for reopened documents dominates; levers pulled are immutable URL caching and content hash dedup so the same PDF from five orgs is stored/cached once. Observability: conversion (99.3%), scan queue backlog alerting above 500, cost per document trend. Residual risk stated explicitly: no content moderation beyond malware scanning runs against document content, acceptable because the product is B2B with identified organizations; revisit if it opens to public uploads or abuse reports cross a threshold.

Check Yourself.
Why must deletion cascade across original, derivatives, and CDN caches?
Why is storage at rest usually cheap while egress dominates, and what two mechanisms attack that cost driver?
What does stating a "residual risk" mean, and why is zero stated residual risk a warning sign?

Answers
Deleting only the origin leaves derivatives as storage orphans, and a CDN edge under a long lived keeps serving a cached copy indefinitely, the file isn't actually gone from the user's perspective.
Storage is billed per gigabyte month and gets cheaper on archival tiers; a single object can be served an unbounded number of times, so bandwidth for popular content vastly exceeds storage cost. A CDN reduces origin egress; content addressed dedup reduces both storage and serving.
Naming a real gap you've deliberately chosen not to close now, plus the signal that would trigger revisiting it, rather than over engineering every conceivable gap or leaving gaps unexamined. Zero stated risk means the system hasn't been stress tested honestly; every real system has tradeoffs.

Closing Synthesis.

Files are hostile, arbitrary sized bytes that melt a naive server (1); they belong in object storage, addressed by server minted keys under a deliberate naming scheme (2); the app server authorizes a direct to storage write via a scoped, short lived signed URL and never touches the bytes (3); everything the client claimed is untrusted until verified against the actual bytes after the fact (4); a storage event, not a client's word, triggers an idempotent, retryable, dead letterable job pipeline gated by an explicit state machine (5); the object sits quarantined and unscanned until a malware check and format hazard defenses clear it for promotion (6); large files split into independently retried, resumable parts that also happen to be exactly what makes real upload UX possible (7); one pristine original fans out into deterministically keyed, disposable derivatives generated eagerly or lazily depending on traffic shape (8); a CDN serves public media by cache key and private media by a signed grant the edge can verify without calling home (9); and the whole system's failure behavior and bill are defended by lifecycle rules, cascading deletion, egress aware cost architecture, and observability, with residual risk named on purpose rather than left unexamined (10).

If you can narrate that paragraph from memory, in either direction, and back each clause with the mechanism underneath it, you have the whole subject.


Part 5. Files Arent Form Fields.

Files Aren't Form Fields.
An uploaded file is arbitrary, large, hostile bytes plus metadata, and routing it through your app server the way you route a text field will melt memory, workers, and timeouts.

Tier: 1/10 Files Aren't Form Fields Lesson handle:

Intuition.

When a browser submits, you know almost everything about that payload before it arrives. It's a few dozen bytes, it's text, it fits one of a handful of shapes, and your framework parses it in microseconds. You built your mental model of "handling a request" on data like this.

A file upload breaks every one of those assumptions at once. The client says the file is photo.jpg, but nothing enforces that claim, the bytes could be a video, a zip bomb, or a script with a spoofed extension. The client says it's 2MB, but nothing stops it from being 20GB. The upload might take thirty seconds over a hotel wifi connection, or it might get abandoned at 40% with no cleanup. And unlike a form field, which your code reads once into a variable, a file is a stream of bytes that has to go somewhere physical, into memory, onto disk, or onto a network socket, before you can do anything with it at all.

The instinct every developer has the first time they build upload handling is: "it's just another field in the request, I'll read it into a variable like everything else." That instinct is exactly the trap this lesson exists to name. A file is not a value. It's a liability with a length prefix you can't trust.

What's actually happening.

Think about what your app server is actually built to do well: hold a request in memory for a few milliseconds, run some logic against a database, and return a small response. Every part of that design, thread/worker pool sizing, memory limits, request timeout defaults, connection pool counts, is tuned for requests measured in kilobytes and handled in milliseconds.

A file upload violates that tuning on three axes simultaneously:

Size. A client declared header is not a guarantee, it can be missing, wrong, or simply large. If your server reads the request body into a buffer (a Buffer, a, a Python bytes object) before doing anything else, that buffer's size is directly proportional to the file. One large upload can consume as much memory as thousands of ordinary requests combined. Do that concurrently, five people uploading video at once, and you've handed an amount of memory to file handling that used to run your whole app.

Duration. A JSON POST completes in the time it takes your database to respond. A file upload completes in the time it takes to move the file over the slowest link in the chain, usually the user's home or mobile connection, which you don't control and can't speed up. A worker or thread that's blocked reading a slow upload is a worker that isn't answering any other request. Do this to a fixed size worker pool (a common default in many app frameworks) and a handful of slow uploaders can flatline the whole site, not because of a bug, but because every worker in the pool is now waiting on someone's spotty wifi.

Hostility. A file is user controlled input in the strongest sense: arbitrary bytes, an arbitrary claimed name, and an arbitrary claimed content type, all three of which the client can lie about independently. A extension proves nothing about what's inside. A header proves nothing either, it's just a string the client typed. This isn't paranoia; it's the same reason you never trust client side form validation, applied to a payload an order of magnitude riskier because it can also be big enough to be a resource exhaustion attack all by itself, independent of anything malicious in the bytes themselves.

Put those three together and you get the core failure mode of naive file handling: buffering. Buffering means the app server reads the entire file into its own memory (or writes it to its own local disk) before doing anything useful with it, validating it, storing it, whatever. It feels like the natural thing to do because it's how every other kind of request body works. But buffering is precisely the operation that turns "large," "slow," and "hostile" into an outage.

Buffering makes file size and upload duration into app server costs; not buffering makes them someone else's problem.

Notice what the diagram is really saying: the fix isn't a clever buffering trick, a bigger worker pool, or a higher memory limit. Those all still buy you a system that degrades under a large enough or slow enough file, you've just moved the threshold. The actual fix, which later lessons build out in full, is architectural: the app server should never hold the bytes at all. It should hand the client a way to send bytes directly to storage (a presigned URL, covered next lesson), and confine itself to what it's actually good at, small, fast, structured requests: authorizing the upload, minting metadata, and later validating what arrived. This lesson's job is just to make the failure mode visible so that architecture doesn't feel like premature optimization, it's the direct fix for a specific, predictable way naive uploads take a server down.

One more piece of the mental model worth naming explicitly: a file upload is always bytes plus metadata, and the two need entirely different treatment. The metadata, filename, declared content type, declared size, the user who uploaded it, is small, structured, and belongs in your normal request/response/database flow. The bytes are large, unstructured, and belong in storage built for that purpose. Naive uploads treat them as one blob passing through one code path. Every later lesson in this guide is, in one way or another, about separating those two flows.
Common misconception: "My framework's multipart parser handles this efficiently, so I don't need to worry about it." Framework upload middleware absolutely can stream bytes to disk instead of fully buffering in memory, that's real and it helps. But it doesn't change where the bytes land: your app server's local disk, which is finite, often ephemeral (containers, serverless), and still ties up a request/worker for the full transfer duration. Streaming to local disk avoids the memory exhaustion failure mode; it does not avoid the worker pool exhaustion or timeout failure modes, and it still leaves you responsible for cleanup of partial files. It's a smaller trap, not an exit from the trap.

The workflow (copy this).

This lesson is diagnostic, not implementational, the actual fix (presigned URLs) is next lesson. What you do at this rung is recognize the naive pattern before you write it, using this checklist:
Ask: where do these bytes physically go the moment they arrive? If the honest answer is "into a variable/buffer in my app server's process" or "onto my app server's local disk," you've found the buffering trap.
Ask: what's the largest file size I'm assuming? If you don't have an explicit number in mind, you're implicitly assuming "whatever the client sends," which is unbounded.
Ask: what happens to a request handler/worker while the file is in transit? If it's blocked for the full duration of the client's upload, you have a worker pool exhaustion risk, independent of memory.
Ask: do I trust the declared filename, content type, or size for anything security or capacity relevant right now? If yes, note it, you'll fix it in Lesson 4, but you need to know it's there.
Sketch the alternative path in one sentence before writing code: "The client should send bytes to X, and my server should only ever see Y." If you can't fill in X and Y, you're not ready to implement upload handling yet, that's what the rest of this guide builds.

The output of this workflow isn't code, it's a clear eyed answer to "does my design make the app server touch the bytes?" If the answer is yes, stop and read the next lesson before implementing.

Produce the artifact.

Write a short Upload Risk Note for one real or hypothetical upload feature you're building (a resume upload, a profile photo, a video attachment, pick one). Answer these four questions in a few sentences each:
What's the realistic maximum file size a legitimate user would send, and what's the maximum a malicious or careless one could send if nothing stopped them?
If your current (or planned) implementation reads the file into your app server's memory or local disk before storing it, say so plainly, don't euphemize it as "processing."
How many of these uploads could realistically happen concurrently (peak traffic, a viral moment, a bot), and what does that concurrency do to whatever number you gave in question 2?
Name one piece of client declared metadata (filename, content type, size) your current design currently trusts, and what could go wrong if that claim is a lie.

This note is the thing you'll hand to yourself in Lesson 4 (validation) and Lesson 7 (big files), it's your own concrete example threaded through the rest of the guide, not a throwaway exercise.

Pitfalls.
"It works fine in dev/staging." Small test files and single user testing hide every failure mode in this lesson. Buffering a 200KB test image never shows you what a 2GB file or fifty concurrent uploads does. This is the single biggest reason naive upload code survives code review and then falls over in production.
Trusting. It's a client supplied header, not a promise. It can be absent, wrong, or deliberately misleading. Treat it as a hint for progress UI, never as an enforced limit.
Confusing "streaming" with "not buffering." Streaming the bytes to your app server's local disk instead of memory avoids one failure mode (OOM) but not the others (worker/thread tied up for the transfer duration, disk fills up, ephemeral storage vanishes on restart/redeploy). Don't declare victory because you switched from Buffer to a file stream, you've moved the problem, not solved it.
Sizing your worker/thread pool for your normal request mix and forgetting uploads exist. A pool that comfortably handles thousands of 50ms JSON requests per second can be fully occupied by a dozen concurrent multi minute uploads, taking down unrelated features that have nothing to do with file handling.
Treating file type validation as a naming or header check. This lesson is naming the problem, not solving it (that's Lesson 4), but it's worth flagging now: an extension or header is metadata the client typed, not a fact about the bytes.
Assuming timeouts protect you. A request timeout cuts off a slow buffering upload eventually, but "eventually" might be 30 60 seconds of a held worker per attempt, and a timeout doesn't return the memory or disk space any faster, it just stops making it worse. Timeouts are a blunt backstop, not a design.

Terms used.
App server, the process running your application logic (API routes, business logic), as distinct from storage, CDN, or database infrastructure. The thing this lesson says should never touch file bytes.
Buffering, reading an entire request body (here, a file) into the app server's own memory or local disk before acting on it, rather than streaming it elsewhere.
Worker / thread pool, the fixed (or elastically bounded) set of concurrent request handlers your app server runs; a worker occupied by a slow upload can't serve other requests.
Content Length, an HTTP request header declaring the body size; client supplied and not verified by the transport layer, so it should be treated as untrusted input.
Content Type (MIME type), an HTTP header or form field declaring the format of a file; also client supplied and not verified, see Lesson 4 for how to check the real type.
Multipart/form data, the standard HTTP encoding for uploading files alongside form fields; your framework's parser decodes this, but decoding it correctly is orthogonal to whether the resulting bytes get buffered.
Resource exhaustion, a failure mode where a system runs out of a finite resource (memory, disk, worker threads, connections) because of legitimate looking but excessive demand, with or without malicious intent.

Going deeper.
Read your app framework's documentation on how its multipart/file upload middleware handles the request body by default, does it buffer fully in memory, stream to a temp file, or offer both? This varies significantly by framework and is worth confirming rather than assuming.
Look up your hosting platform's documentation on request body size limits and default request timeouts, many platforms (reverse proxies, serverless platforms, load balancers) impose their own caps ahead of your app code, which interacts with everything in this lesson.
If you use a reverse proxy or load balancer (nginx, an API gateway, a cloud load balancer), check its default client max body size equivalent setting, it's a second line of defense worth understanding even after you adopt presigned uploads.

Check yourself.

Q1: A form field and a file upload both arrive in an HTTP POST body. Name two concrete ways handling a file breaks the assumptions your app server was tuned for, that a typical text field doesn't.

Any two of: (1) size, a file can be orders of magnitude larger than a text field, and its size is only client claimed, not enforced; (2) duration, transferring a file can take seconds to minutes depending on the client's connection, unlike a near instant text field, and that duration ties up a request handler/worker the whole time; (3) trust, filename, content type, and size are all client declared metadata about the bytes, none of which is verified, whereas a text field's content is at least literally what it claims to be (text).

Q2: Your framework streams uploaded files to a temp file on local disk instead of buffering them fully in memory. Does this fully solve the problem this lesson describes? Why or why not?

No. It avoids the memory exhaustion failure mode specifically, but the request/worker is still occupied for the full duration of the transfer (worker pool exhaustion risk remains), local disk is finite and can fill up, and on ephemeral infrastructure (containers, serverless) that disk may not even persist. It also does nothing about trusting client declared metadata. Streaming to disk narrows one failure mode; it doesn't remove the underlying architectural problem of the app server handling the bytes at all.

Q3: Why is it misleading to check and reject uploads over your limit, and call that "solved"?

is client supplied and not verified by the transport layer, it can be missing, understated, or simply absent for chunked transfer encoding. A client can send a header claiming a small size while actually streaming far more bytes, or omit it entirely. It's usable as a fast path hint (e.g., for progress UI or an early rejection), but it cannot be the sole enforcement mechanism for size limits, real enforcement has to happen against the actual bytes received, ideally somewhere other than your app server.

Q4: A single slow uploader on a bad connection, no malicious intent, no oversized file, can still degrade your app for other users. Explain the mechanism.

If the app server buffers/handles the upload within a normal request handler, that handler (and the worker/thread backing it) stays occupied for as long as the transfer takes, which is bounded by the client's connection speed, not your server's capacity. With a fixed size worker pool, enough simultaneously slow (not large, not malicious) uploads can occupy every available worker, leaving no capacity to serve unrelated requests, an outage caused entirely by ordinary users on ordinary connections, no attack required.

Q5: What's the one sentence architectural principle this lesson is building toward, and which lesson delivers the concrete mechanism for it?

The app server should never hold file bytes at all, it should only ever handle the small, fast, structured metadata around a file, while the bytes travel a separate path. Lesson 3 (Presigned URLs, Bytes Off Your Server) delivers the concrete mechanism: the app server signs a scoped, time limited URL and the client uploads directly to storage.

TL;DR.
A file upload is not a form field: it's arbitrary, potentially huge, potentially slow, and client declared metadata you cannot trust, all at once.
Buffering, reading the whole file into your app server's memory or local disk before doing anything with it, is the specific mistake that turns those traits into an outage.
Large files strain memory/disk; slow transfers strain your worker/thread pool by occupying a handler for the full transfer duration, independent of file size., filename, and are all client supplied claims, not facts, trusting them for capacity or security decisions is a mistake this lesson only names; Lesson 4 fixes it.
Streaming to local disk instead of memory avoids OOM but not worker pool exhaustion, disk exhaustion, or ephemeral storage loss, it's a smaller trap, not a solved problem.
Small file, low concurrency testing hides every failure mode here; they only surface at real size or real concurrency, which is why this bites in production after passing review.
The architectural fix, keeping the app server out of the byte path entirely via presigned direct to storage uploads, is the subject of the next lesson, not this one.


Part 6. The Bucket Model.

The Bucket Model.
Object storage is a flat, dumb, durable filing system for bytes, and every design decision you make on top of it starts from that flatness.

Tier: 2/10 The Bucket Model Lesson handle:

Intuition.

Imagine a warehouse with no aisles, no shelves, no folders, just an enormous flat floor. Every item you drop off gets a sticker with a unique barcode. To get an item back, you don't walk to "Shelf 4, Bin B", you hand the warehouse the barcode and it retrieves the item instantly, no matter how many millions of items are on the floor. That warehouse doesn't care what's inside the box. It doesn't index the contents, doesn't open it to check, doesn't care if it's a photo, a zip file, or a video. It cares about exactly three things: the barcode, a label describing what's inside (so whoever picks it up knows how to handle it), and who's allowed to ask for it.

That warehouse is object storage. The barcode is the key. The item is the object. The label is the content type (and other metadata). And "who's allowed to ask for it" is access control, which defaults to nobody.

Coming from a filesystem or a database, this is a mental model shift. Filesystems have real directories, mkdir creates a thing, ls walks a tree, moving a folder is one operation on many files at once. Databases have tables, rows, foreign keys, transactions across rows. Object storage has none of that. A "bucket" is a flat namespace of key to object pairs. The slashes in a key like are not directories, they're just characters in a string that a UI happens to render as folders, the way a shell would fake breadcrumbs from a database column. There's no mv on a bucket that atomically renames a thousand keys, you copy each object under a new key and delete the old one. This lesson is about internalizing that flatness, and the four things you actually control on top of it: bucket level defaults, per object content type, per object/bucket access, and how you name keys.

What's actually happening.

Lesson 1 established why your app server should never hold uploaded bytes in memory. Object storage is where the bytes actually live once they're off your server, S3, Google Cloud Storage, Azure Blob Storage, Cloudflare R2, MinIO if you're self hosting. They differ in API surface and pricing, but they share the same conceptual shape, because they're all descendants of the same idea: a keyspace mapping to immutable until overwritten blobs, replicated across multiple machines (often multiple data centers) for durability, with an HTTP API instead of a POSIX filesystem API.

Bucket. A bucket is a top level namespace, a container you create once, usually per environment or per purpose. Buckets have global ish uniqueness constraints (in S3, bucket names are unique across the entire service, not just your account), they belong to a region, and they carry bucket wide settings: default encryption, default access posture, lifecycle rules, logging. Buckets are cheap to create and expensive to rename (you can't rename one, you make a new bucket and copy objects into it). Most teams provision a handful of buckets and put everything inside using key structure, rather than making a bucket per feature or per user.

Key. The key is the full string identifying an object inside a bucket, the entire "path" as one opaque string. is a key. To the storage system, there is no receipts folder and no folder inside it; there is one object whose key happens to contain slashes. Storage UIs (the AWS console, gsutil, various GUI clients) render slash delimited keys as a folder tree purely for human convenience, it's a client side illusion layered over a flat list. This matters practically: listing "everything under " is not an instant directory read, it's a prefix scan, the storage system walks its key index looking for everything starting with that string. Fast, but not the same operation as a filesystem readdir.

Object. The object is the actual thing stored, the bytes, plus the metadata attached to it. An object is (conceptually) immutable: you don't append to an object or patch three bytes in the middle. To "modify" an object you overwrite it whole (upload a new version at the same key) or delete it and put a new one at a new key. This immutability is a feature, it's what makes signed URLs, caching, and multipart uploads tractable, all of which later lessons depend on.

Content type. Every object carries an HTTP (MIME type) as metadata, set at upload time. This is not automatically detected by storage, if the uploader says, that's what gets stored and later served, whether or not the bytes are actually a PNG. This is a preview of Lesson 4's core lesson (trust nothing the client declares), but you need the concept now: content type isn't a property of the bytes, it's a label someone attached, and the storage system will happily serve a JPEG mislabeled as if that's what was set. Content type drives how browsers render the object when served (inline image vs. forced download vs. executed script, this becomes a real vulnerability surface in Lesson 6), so it's not a cosmetic detail.

Private by default. Every credible object storage system defaults new buckets and new objects to no public access. Nobody outside your own credentialed access can read an object unless you explicitly grant it, via a bucket policy, an ACL, or (the pattern this whole guide is built around) a presigned URL that grants time limited access to one object. This default exists because the alternative failure mode is catastrophic and common: a bucket accidentally made public leaks every file in it to the entire internet, and "accidentally public S3 bucket" is one of the most repeated data breach patterns in the industry. Treat "private by default, grant access deliberately per object or per purpose" as the load bearing safety property of the whole model, never flip a bucket to public just to make an image loading bug go away.

Durability vs. availability. These are two different promises and conflating them causes bad incident response assumptions.
Durability is the promise that your bytes will not be lost. Object stores achieve this by replicating each object across multiple physical devices, often multiple facilities, so that a disk failure or even a data center level event doesn't destroy your data. Vendors publish extremely high durability figures for their standard storage tiers, treat the specific number as "very high, sales published, not independently your job to verify" rather than memorizing a percentage, since exact figures vary by provider, tier, and change over time.
Availability is the promise that you can reach your bytes right now. A durable object can still be temporarily unreachable, a regional outage, a network partition, a throttled request during a traffic spike. Durability and availability trade off against storage class: "infrequent access" or "archive" tiers are typically just as durable as standard storage but slower or costlier to retrieve from, and sometimes have a retrieval delay measured in hours (relevant later for lifecycle policies in Lesson 10).

The practical takeaway: object storage being durable does not mean your app is always able to serve a file from it this second. Code that calls object storage should still handle timeouts and errors, the same as any other network dependency, it's a highly reliable network service, not a local disk.

Deliberate key naming. Because the key is the only handle you have on an object, no separate directory metadata, no secondary index unless you build one, how you name keys is a real design decision, not busywork. Two properties matter most:
Unguessable, unique keys for anything sensitive. If a key is, anyone can enumerate keys by incrementing the number and requesting each one, a classic insecure direct object reference, made worse because storage APIs are optimized for exactly this kind of high volume request. A key like (a random UUID/ULID minted by your server, never trusted from the client, this is where key naming meets Lesson 4's "mint your own key") isn't guessable, so possession of the key becomes a meaningful access signal even before you layer on real authorization.
Prefix structure that matches your access and lifecycle patterns, not your mental folder hierarchy. Because listing and lifecycle rules operate on key prefixes, structure keys around how you'll query and expire them: lets you scope a lifecycle rule or a bulk delete to one tenant by prefix. A key scheme with high cardinality, evenly distributed prefixes (like a UUID up front) also avoids old style "hot prefix" throttling some stores exhibit under very high write concurrency to sequential keys (e.g., timestamp first keys under heavy load), worth knowing exists, not something to obsess over unless you're at a scale where it bites.

Put together: a bucket is a flat container with bucket wide policy; a key is an opaque string that's your only handle on an object; an object is immutable bytes plus a content type label; everything is private until you say otherwise; and durability (bytes survive) is a different promise than availability (bytes reachable right now). Every later lesson, presigning, validation, events, quarantine, derivatives, CDN serving, lifecycle, is built as a layer on top of exactly this flat model.

One bucket holds many flat keys; each key resolves to exactly one immutable object, there is no directory layer in between.
Common misconception: "The folders I see in the S3/GCS console are real directories, so I can rename or move one to update every file inside it at once." They're not real, every "folder" is inferred from key prefixes shared by many independent objects. Renaming a folder means copying every object under the old prefix to a new key and deleting the originals: N operations, not one, with no atomicity across them if it's interrupted halfway.

The workflow (copy this).

This is the checklist for provisioning and naming a bucket correctly before any bytes flow through it, not a runtime request flow (that starts in Lesson 3).
Provision one bucket per environment, not per feature. Resist the urge to make a bucket per feature or per customer, bucket sprawl makes policy management and cost tracking harder, and most access patterns are better solved with key prefixes than bucket boundaries.
Set the bucket to private/no public access at creation, before uploading anything. Confirm "block all public access" (or your provider's equivalent) is on. Don't rely on remembering to do it later, do it as the first step, before a single object exists.
Turn on default encryption at rest if your provider offers it as a bucket setting (most do, and many now default to it), cheap insurance, no workflow cost.
Design your key scheme before you write upload code. Decide the prefix structure now: typically or similar. Write it down. This is the scheme every future lesson's key minting logic will follow.
Never let the client supply the key or trust a client supplied filename as the key. The server mints the ID portion (UUID/ULID); the original filename, if you want it, goes into custom metadata or your database, not into the key itself. (Full rationale lands in Lesson 4; the rule starts here because it's a naming time decision.)
Set content type deliberately at upload time, sourced from what your server determined the file to be (again, verified properly starting in Lesson 4), don't leave it to whatever default the SDK guesses, and don't blindly trust a client declared header for anything you'll later serve inline.
Grant access per object or per purpose, never by flipping the bucket public. If you find yourself wanting to make a bucket public "just for this one set of images," that's a sign you want a CDN + signed URLs setup (Lesson 9), not a public bucket.

Produce the artifact.

Sketch your own bucket and key plan for a real feature, this is the artifact for this lesson, and later lessons will build directly on it.

Pick one upload feature (e.g., "user avatars," "support ticket attachments," "generated PDF invoices") and write down:

Do this for real, with your actual entity names. If you can't answer "what's the key template" and "who's allowed to read this back" in two lines each, you're not ready to write upload code yet, those two lines are exactly what a presigned URL (next lesson) has to encode.

Pitfalls.
Treating bucket "folders" as real directories. There's no atomic rename, no atomic move, no folder level metadata distinct from the objects inside it. Every "folder operation" you imagine is actually N object operations you have to script yourself.
Letting the client choose the key. A client supplied key (especially a client supplied filename used verbatim) invites path like tricks, collisions with other users' objects, and overwrites of existing keys. The server mints the key, always.
Trusting the declared content type for anything security relevant. Content type is a label attached at upload time, not a verified property. An attacker can upload an HTML file labeled. This becomes concretely dangerous once you serve objects back to browsers (Lesson 6, Lesson 9), for now, just internalize that the label and the bytes can disagree.
Making a bucket public to fix an access bug. It's the fastest way to "solve" a broken image bug and the fastest way to leak every private file ever uploaded. If access is broken, fix the signing/authorization path, not the bucket's public access setting.
Conflating durability with availability. "It's durable" does not mean "it's always instantly reachable." Code that talks to object storage still needs timeout and retry handling like any other network call, don't write upload/download code that assumes storage calls never fail or hang.
Designing keys around your own mental folder hierarchy instead of your query and lifecycle needs. If you'll never need to bulk expire or bulk scope by a given attribute, don't put it early in the key. If you will (e.g., tenant deletion, per user export), that attribute belongs at the front of the prefix.
Assuming a bucket rename or move is a supported operation. It generally isn't. Get the bucket name and region right at creation, because changing it later means creating a new bucket and copying everything.

Terms used.
Bucket, a top level, named storage container with its own region and bucket wide policy (access defaults, encryption, lifecycle rules).
Key, the full opaque string identifying one object within a bucket; despite the slashes, it is not a real directory path.
Object, the stored bytes plus their metadata (content type, size, custom key value metadata, etag); conceptually immutable, you overwrite or delete, you don't patch in place.
Content type (MIME type), a metadata label describing what kind of bytes an object contains, set at upload time and not verified by the storage system itself.
Private by default, the standard posture where no object or bucket is publicly readable until access is explicitly granted.
Durability, the probability that stored bytes are never lost, achieved through replication across devices/facilities.
Availability, the probability that stored bytes can be successfully retrieved at a given moment; distinct from and can be lower than durability, especially for cold/archive storage tiers.
Prefix, the leading portion of a key up to some point, used for listing, scoping, and lifecycle rules (the thing storage UIs render as a "folder").
Storage class / tier, a cost/performance category for stored objects (e.g., standard, infrequent access, archive) trading retrieval speed/cost against storage cost, covered fully in Lesson 10.

Going deeper.
Read your chosen provider's actual documentation on bucket level public access block settings (S3's "Block Public Access," GCS's uniform bucket level access, Azure's public access level) and turn them on for any bucket you provision, even test buckets, habits formed in test environments leak into production ones.
Look up how your provider represents "folders" in its console vs. its API (e.g., the delimiter and prefix parameters on an S3 ListObjectsV2 call) to see the flat namespace with simulated folders mechanism directly.
If you're curious about the "hot prefix" throttling concern mentioned above, search your provider's docs for guidance on key naming for very high request rate workloads, most modern object stores have substantially reduced this concern versus older guidance, but it's worth knowing the historical reason sequential prefix keys (like leading timestamps) were once discouraged.
Compare how your provider's SDK computes a default on upload (often by guessing from file extension) versus doing nothing and defaulting to a generic binary type, this becomes directly relevant once Lesson 4 has you override that default with a server verified value.

Check yourself.

Answers
Why can't you atomically rename a "folder" in object storage the way you can mv a directory on a filesystem?
Because there is no real folder, a "folder" is just objects that happen to share a key prefix. Renaming it means copying every individual object to a new key and deleting the old ones: many separate operations, not one atomic one.
What's the difference between durability and availability, and why does it matter for how you write code that talks to storage?
Durability is the promise your bytes won't be lost (via replication); availability is the promise you can reach them right now. An object can be durable but temporarily unreachable, so code calling object storage still needs normal network error/timeout handling, durability doesn't mean "never fails to respond."
Why should the server mint the object key instead of trusting one supplied by the client?
A client supplied key can collide with or overwrite another object, can be guessable/enumerable if it follows a predictable pattern, and gives the client influence over a namespace it shouldn't control. A server minted random ID keeps keys unguessable and collision free.
Is a bucket's default access setting ("private by default") something you configure once, or something you re verify per object?
Both matter but at different points: the bucket wide default should be set to private at creation time as a safety net, and then access to any given object is granted deliberately and specifically (e.g., a presigned URL), not by changing the bucket wide default to public.
Why does content type matter beyond just "labeling the file correctly"?
Content type controls how a browser treats the object when served, inline rendered image vs. forced download vs., in worst cases, executed as script/HTML. Since it's a label set at upload time and not verified against the actual bytes, mismatches are a real security surface, not a cosmetic detail (developed fully in later lessons).

TL;DR.
Object storage is a flat keyspace: bucket (container + policy) becomes key (opaque string, not a real path) becomes object (immutable bytes + metadata).
"Folders" in storage UIs are a simulated view over shared key prefixes, there's no real directory layer, so folder level rename/move isn't atomic or even native.
Every object carries a content type label set at upload time; it describes intent, not a verified fact about the bytes.
Buckets and objects are private by default, access must be deliberately granted per object/purpose, never by making a whole bucket public.
Durability (bytes survive) and availability (bytes reachable right now) are different promises; code touching storage still needs normal network error handling.
Keys should be server minted, unguessable, and structured around how you'll query/expire them, never trust a client supplied key or filename as the actual storage key.
This bucket and key foundation is what Lesson 3's presigned URLs, Lesson 4's key minting/validation, and Lesson 10's lifecycle rules are all built directly on top of.


Part 7. Presigned Urls Direct Upload.

Presigned URLs, Bytes Off Your Server.
The app server signs permission slips, not files, the client hands the bytes straight to storage.

Tier: 3/10 Presigned URLs, Bytes Off Your Server Lesson handle:

Intuition.

Picture a shipping company. You could make every customer walk into your office, hand you a package, and watch you personally carry it to the warehouse across town. That's what a naive upload endpoint does: the browser sends bytes to your app server, your app server holds them in memory or on disk, then your app server turns around and forwards them to object storage. You've turned yourself into a courier for something you have no reason to touch.

The alternative: you write the customer a signed permission slip, "this specific person may drop off this specific package at bay 14, before 3pm, and nowhere else", and they take it straight to the warehouse themselves. You never see the package. You never carry it. You just authorized the drop off.

That permission slip is a presigned URL. Your app server's only job in the upload path becomes: decide whether this user is allowed to upload this kind of thing to this specific location, and cryptographically sign a URL that proves that decision was made, without ever routing the bytes through itself.

This is the spine of the whole guide. Lesson 1 explained why buffering bytes through your app server is dangerous (memory, worker threads, timeouts, all held hostage by however slow or large the upload is). Lesson 2 gave you the bucket model, a place bytes live once they've been authorized. This lesson is the actual mechanism that connects "user has a file" to "file is in the bucket" without your server ever being in the data path.

What's actually happening.

A presigned URL is a normal storage provider URL (S3, GCS, Azure Blob, R2, whatever) with extra query parameters bolted on: who's asking, what they're allowed to do, until when, and a signature proving the whole thing was authorized by someone holding the storage credentials.

Object storage APIs are, underneath, just HTTP requests authenticated by a signature computed from your secret access key. Normally your backend computes that signature itself when it talks to storage directly, the key never leaves the server. A presigned URL is what happens when your server computes that same signature in advance, for a request someone else is going to make, and hands over the URL (not the key) to do it. The storage provider, upon receiving the actual PUT request, recomputes the expected signature from the same parameters and its own copy of the secret, and if it matches, honors the request, no idea who the caller is beyond "held a URL signed by someone who has the key."

That's the whole trick: signing is delegable, the secret key is not. You can hand out one specific, narrow, time boxed capability without handing out the master key that could do anything.

What gets encoded into that signature is what turns "delegable" into "safe":
The exact key (path) the object will be written to, the client can't redirect the upload to overwrite someone else's file or escape into a different prefix.
The HTTP method, typically PUT for a single shot upload, so the URL can't be repurposed to delete or list.
An expiration timestamp, usually minutes, not hours. A presigned URL is a live credential; every minute it's valid is a minute someone who intercepts it (browser history, a proxy log, a screenshot of a network tab) can use it.
Optionally, conditions on the request itself, expected, a maximum, sometimes a required checksum header. This is the difference between "you may PUT to this key" and "you may PUT a JPEG under 10MB to this key," and it matters a lot (more in Lesson 4).

Two shapes of presigned URL show up in practice:
Presigned PUT, the storage provider hands back one URL, the client does a single PUT with the whole file body against it. Simple, works for anything that fits comfortably in one request. This is what we'll build in this lesson.
Presigned POST (browser form upload), instead of one URL, the server returns a URL plus a set of form fields (including a signed policy document) that the client submits as, often straight from an HTML. More ceremony, but it lets you enforce a whole policy, size ranges, required fields, content type prefixes, declaratively, and it's friendlier to raw browser forms without JavaScript doing a manual PUT.

Both exist because different storage providers historically favored one or the other, and both accomplish the same goal. For big files you'll eventually reach for multipart upload (many presigned URLs, one per chunk, that's Lesson 7). For now, hold the single PUT shape in your head; it's the atomic unit everything else builds on.

The critical mental shift: your app server's involvement is now a signing decision, made once, before any bytes move. Everything after that, the actual transfer, retries on flaky connections, however long a slow mobile upload takes, happens entirely between the client and the storage provider. Your server is free the instant it returns the signed URL.

The app server appears exactly twice, to authorize and to learn the outcome, and never in between while bytes are moving.

The client side half matters too, and it's where a lot of the UX in later lessons (progress bars, cancel buttons, drag and drop) actually attaches. Once the client holds a presigned URL, it's making a plain HTTP PUT to a third party host. That means:
Progress events come from the browser's XMLHttpRequest/fetch upload progress APIs watching that PUT, not from your app server (your server isn't watching anything, it already left the conversation).
A cancel button aborts that request.
If it fails partway (network drop, laptop sleeps), the client can retry against the same presigned URL, as long as it hasn't expired yet.
If it expires mid upload, the client has to go back to your server and ask for a new one. This is a real UX case to design for, not an edge case to shrug off, anyone on a slow connection uploading a large file on a short lived URL will hit it.

The workflow (copy this).

The concrete request/response contract, provider agnostic (S3 compatible storage, S3, R2, MinIO, GCS with S3 interop, etc., is the common case; adapt field names to your provider's SDK):

1. Client asks the app server for permission to upload.

The client sends what it claims the file is. Treat every field here as a hint, not a fact, Lesson 4 is entirely about why. For this lesson, the app server does the minimum sane checks before signing anything:
Is this user authenticated and allowed to upload at all?
Is the claimed content type in an allowlist for this upload slot (e.g., avatar uploads only accept )?
Is the claimed size under some sane ceiling for this upload type?

2. App server mints a storage key and signs a URL.

Never let the client choose the storage key. Generate it server side, typically something like, so a malicious or buggy client can't overwrite another user's object, can't traverse into a different prefix with, and can't collide with an existing key. The extension can come from the validated content type, not from the client's filename string.

That db.uploads.insert with matters more than it looks, it's the seed of the state machine in Lesson 5. Right now, just know: the moment you sign a URL, something in your system should know an upload might be about to happen, so you can reconcile later (did it complete? did it never show up? did it expire unused?).

3. Client PUTs the bytes directly to storage.

No auth header pointing at your app, no API key, nothing your backend issued for general use, just the presigned URL itself carries the authorization. The header sent here has to match what was baked into the signature, or the storage provider will reject the request with a signature mismatch. This is a common first integration bug: client sends, server signed for, mismatch, mysterious 403.

4. Client tells the app server the upload is done (or the app server finds out another way).

This confirmation is a hint, not proof, a client can lie about completion, or crash before sending it. The reliable version of "how does the server actually know" is Lesson 5's storage event pattern. For this lesson, the important thing is just that the server flips its pending record forward, and doesn't treat "client said complete" as authoritative for anything security sensitive.

The only branch point your app server controls is before signing, everything after is between the client and storage, and the server has to re establish trust afterward rather than assume it.

Produce the artifact.

Build the two endpoint contract above for one concrete upload slot, pick something narrow, like "user avatar upload," so the allowlist is obvious. You need, validates the caller and a content type/size allowlist, mints a server generated key, calls your storage SDK's presign function, records a pending row, returns., accepts a key, marks the pending row as client reported complete. (You don't need the real verification machinery yet, that's Lesson 5. Just wire the shape.)
A client side snippet, even a curl script is fine, that calls step 1, then does a raw PUT of a real file to the returned URL, then calls step 2.

Verification, in order:
Signed URL rejects a wrong content type. PUT the file with a header that doesn't match what was signed. Confirm storage returns a signature mismatch error, not a silent success.
Signed URL rejects after expiry. Set expires in to something absurdly short (5 seconds) temporarily, wait it out, PUT, confirm rejection. Put the real TTL back afterward.
Two requests for the same logical upload produce two different keys. Call twice with identical input; confirm the returned keys differ (proves the server is minting keys, not trusting client input).
The app server process never sees the file bytes. Watch your app server's logs/memory during the PUT step, nothing should log a body size matching the file, no multipart parsing should fire. If you can, literally kill the app server after step 1 returns and before doing the PUT, the upload should still succeed, because storage never needed the app server again.

That last check is the one that proves you actually built the spine of this lesson and not just a fancier version of the naive relay.

Pitfalls.
Trusting the client's declared content type or size as final truth. The allowlist check at request time is a courtesy gate, not a guarantee, a client can request a signed URL claiming and then PUT arbitrary bytes with a spoofed header, or a completely different tool can construct its own PUT if it somehow gets the URL. The signature enforces some of what you declared (S3 conditions can pin content type and a size range), but not what's inside the bytes. That's exactly why Lesson 4 exists, presigning narrows the blast radius, it doesn't validate content.
Letting the client choose the storage key. If your request endpoint accepts a key or path from the client instead of generating one server side, you've opened the door to overwriting other users' objects, path traversal into unintended prefixes, and key collisions. The key is a server decision, always.
Long lived presigned URLs "for convenience." A URL valid for 24 hours sitting in a browser's network tab, a server access log, or a shared screenshot is a live credential for that entire window. Keep expiry tight (single digit minutes for interactive uploads) and make the client's job be "ask for a fresh one if this one dies," not "here's a URL good for the rest of the day."
Common misconception: "The presigned URL is the authentication." It isn't, it's authorization for one narrow action, already decided. The authentication (who is this user, are they logged in, do they own this account) happened in the step before signing, inside your app server's normal auth middleware, same as any other API call. If you skip real auth on the endpoint because "the presigned URL will handle security," you've handed out signed permission slips to anyone who asks, logged in or not.
Forgetting the request endpoint itself needs rate limiting / authz. Signing is cheap for you to compute but not free for the world, an unauthenticated or unthrottled endpoint lets anyone mint unlimited presigned URLs into your bucket, which is a storage cost and abuse vector even before a single byte is uploaded.
No record of "this key was ever signed for." If you don't persist a pending upload row before returning the URL, you have no way to distinguish a legitimate signed but unused URL from an object that appeared in your bucket from nowhere. That row is small now; it becomes the backbone of the event pipeline in Lesson 5 and the orphan reaping story in Lesson 10.
Mismatched between the sign call and the PUT call. The single most common "my presigned upload just returns 403 and I don't know why" bug in practice. Whatever content type (and any other signed condition) you pass to the presign function has to be sent verbatim in the client's PUT headers, byte for byte.

Terms used.
Presigned URL, a storage provider URL with an embedded, time limited, cryptographically signed authorization for one specific request (method + path + optional conditions), generated by someone holding the real credentials so the bearer of the URL doesn't need to.
Direct to storage upload, the client sends file bytes straight to the storage provider using a presigned URL, never routing through the app server.
Signing, computing a cryptographic signature over a request's parameters using a secret key, which the receiving service can independently recompute and compare to authenticate the request without the requester holding the secret.
Expiration (TTL), the window during which a presigned URL remains valid; after it elapses, storage rejects requests against it regardless of signature correctness.
Presigned PUT, a single presigned URL against which the client performs one HTTP PUT with the entire file body.
Presigned POST / form upload, a presigned URL paired with a signed policy document and form fields, submitted as a browser multipart form; supports declarative conditions like size ranges more naturally than a plain PUT.
Storage key, the path like identifier under which an object will live in the bucket; must be server generated to prevent overwrite/traversal abuse (see Lesson 2 for the bucket model this sits inside).
Pending upload record, a row your app server writes before handing out a signed URL, tracking that an upload was authorized but not yet confirmed; the seed of the state machine covered in Lesson 5.
Signed condition, a constraint (content type match, content length range, etc.) baked into the signature itself, enforced by the storage provider at request time, not just checked by your app server before signing.

Going deeper.
Read your storage provider's own presigned URL documentation for the exact SDK call and the full set of condition types it supports (S3's generate presigned url/generate presigned post, GCS's signed URLs, Azure's SAS tokens), the concept here is universal, the parameter names are not, and getting them right for your provider avoids the content type mismatch class of bug above.
Look at how your provider handles presigned GET URLs too, the same mechanism, inverted, is how you serve private objects for download/viewing without making the whole bucket public. That's a preview of Lesson 9 (signed URLs at the CDN edge), but it's worth noticing now that presigning isn't upload only.
If you use a browser file input or drag and drop, look at the native fetch/XMLHttpRequest upload progress events (xhr.upload.onprogress), this is the hook point for progress bars once uploads move off your server and you can no longer report progress from your own API.

Check yourself.
Why is the storage key generated by the server rather than accepted from the client?
What exactly does the presigned URL's signature guarantee, and what does it not guarantee about the uploaded bytes?
A client reports "upload complete" to your API. Why is that report alone not sufficient proof that the object exists in storage?
Why should presigned URLs expire in minutes rather than hours, and what UX problem does a short expiry create that you need to design for?
Your app server signs a URL and immediately shuts down for a deploy before the client PUTs the file. Does the upload still succeed? Why?

Answers
A client supplied key could overwrite another user's object, traverse into an unintended prefix, or collide with an existing key. Only the server should decide where an object lives.
It guarantees the request matches what was authorized at signing time, the exact key, method, and any embedded conditions like content type or size range. It does not guarantee the bytes inside the upload are actually what that content type claims to be; that requires post upload validation (Lesson 4).
The client could be lying, crash before sending the report, or the network call could fail silently, client reported completion is a hint, not proof. Real confirmation requires the app server to learn from storage itself (a storage event, Lesson 5), not trust the client's word.
A live presigned URL is a usable credential for as long as it's valid; leaked URLs (logs, browser history, screenshots) stay exploitable for that whole window, so short expiry limits exposure. The UX cost is that a slow upload can outlive the URL and fail partway, so the client needs to detect that and request a fresh URL to resume/retry.
Yes, the presigned URL's validity doesn't depend on the app server staying up. The signature was already computed and embedded in the URL; storage verifies it independently. The app server's job ended the moment it returned the URL.

TL;DR.
Presigned URLs let the app server authorize an upload without ever touching the bytes, signing is delegable, the secret key is not.
The server signs a URL scoped to one key, one method, a short expiry, and optional conditions (content type, size range); storage independently verifies the signature on the actual request.
The storage key is always server generated, never accept a client supplied path.
Two flows exist: presigned PUT (single URL, one PUT) and presigned POST/form upload (URL + signed policy fields, for browser forms and richer conditions).
Auth and authorization happen before signing, in your normal app server middleware, the presigned URL is not itself an authentication mechanism.
Record a pending upload row before handing out the URL; client reported "complete" is a hint, not proof (Lesson 5 covers real confirmation).
Keep expiry short (minutes); design the client to request a fresh URL if one expires mid upload.
What the signature enforces (path/method/declared conditions) is not the same as validating what's actually inside the bytes, that's the next lesson.


Part 8. Validating Untrusted Uploads.

Validating What You Never Saw.
The client can lie about every fact it hands you, verify the file yourself, after the fact.

Tier: 4/10 Validating What You Never Saw Lesson handle:

Intuition.

Rung 3 gave you the presigned URL: the app server hands the client a scoped, time limited permission slip, and the client uploads bytes straight to object storage. Your server never sees them pass through. That's the whole point, no buffering, no melted worker.

But it creates a gap. Every upload flow up to now has been trusting the client to tell the truth about its own file. The browser sends a header. The user picks a filename. The client side code reports a file size before upload even starts. None of that is a fact about the file. It's a claim, typed by JavaScript running in a browser you don't control, about bytes you haven't inspected.

Think about who's actually submitting these claims. Sometimes it's a well behaved browser doing exactly what your upload form expects. Sometimes it's a script hitting your presign endpoint directly, uploading whatever it wants, then telling you the file is a JPEG when it's actually a 900MB tarball, or a script renamed photo.jpg, or a zip bomb that decompresses to fill a disk. The presigned URL doesn't stop any of that, it just controls where the bytes land and for how long the URL works. It says nothing about what the bytes are.

The mental shift for this lesson: the client declared metadata is a UI hint, not a security boundary. Everything you actually enforce has to be checked against the bytes themselves, and, because the bytes bypassed your server on the way in, that checking has to happen after the upload completes, not before.

What's actually happening.

There are four separate untrusted facts flowing through a typical upload, and it's worth naming them individually because they fail differently:
Declared content type, the header the client sets, usually read from the browser's MIME sniffing of the file extension. Trivially spoofable; a renamed reports all day.
Declared size, either a header or a number the client side JS read from the File object before upload. The client can undercount to slip past a check, or the number can simply be stale if something changed the file mid flow.
Declared filename, free text. It can contain path traversal sequences, null bytes, script tags, or just be someone else's private filename you don't want echoed back to other users.
Actual bytes, the only ground truth. Nobody lies about what magnetic/flash state actually got written to the object. But you didn't look at it going in.

Because presigned uploads route bytes directly to storage, your app server is structurally unable to inspect fact number 4 at upload time, it isn't in the request path. That single architectural decision (from rung 3) is what forces this entire lesson to exist. If you buffered uploads through your server, you'd validate synchronously, in the request handler, before anything landed anywhere. You gave that up on purpose for the memory/timeout win. The tradeoff is that validation moves to a second, asynchronous step: object lands in storage first, then something checks whether it was allowed to land there.

This has a real consequence people miss: for a window of time, a not yet validated object exists in your bucket. It has a real key, real bytes, and (if you're not careful) is potentially servable. Rung 6 goes deep on quarantining and scanning that object for malware; this lesson is about the narrower, earlier question, is the file even what it claims to be, and is it a size and shape your system can safely process at all. Rung 6 is "is this hazardous," rung 4 is "is this real."

Verify type by magic bytes, not extension or header.

Real files carry structural evidence of their format in their first few bytes, the "magic number." A PNG starts with a fixed 8 byte signature. A PDF starts with. A ZIP (and everything built on ZIP: docx, xlsx, jar) starts with. These aren't conventions a client can forget to set, they're required by the file format's own spec, so any tool that can actually open the file as that type had to write those bytes.

The validation move: after the object lands in storage, pull the first chunk of bytes (a small ranged GET is enough, you don't need the whole file for this check) and run it through a magic byte sniffing library, or check the signature yourself for the handful of formats you accept. Compare the sniffed type against your allowlist, not against whatever the client declared. If they disagree, that's not a warning to log and move on from, it's a rejection.
Common misconception: "I already validate and file extension client side, so the server just needs to double check the same header." Client side and header checks validate a string. Magic byte sniffing validates the bytes. A file can pass every string check and still be a polyglot, bytes that are simultaneously a valid GIF and a valid JavaScript file, crafted so an tag renders it as an image while a executes it as code. Only inspecting the actual byte structure catches that. Extension and header checks are a UX nicety for honest users, not a security control.

Enforce size twice.

Size has to be bounded before the bytes exist and re checked after, for two different reasons.

Before (in the presign step): most storage providers let you constrain a presigned upload with conditions, a maximum content length the presigned policy will accept. This is a cheap first gate: it makes storage itself refuse an oversized upload rather than accepting it and making you clean up afterward. But treat this as a courtesy backstop, not the enforcement point, policy conditions vary by provider in how strictly and how early they're enforced, and a client can attempt to upload something huge before it gets cut off, burning bandwidth and time regardless of whether storage eventually rejects it.

After (post upload check): once the object exists, ask storage for its actual size, a metadata call, not trusting anything the client said. If it's over your real limit, delete the object and mark the upload rejected. This is the check that actually matters, because it's based on ground truth: what storage says it received, not what the client claimed it was sending.

Why both? Because the pre check is cheap insurance against wasted transfer and abuse, but it's advisory, you don't fully control how tightly it's enforced, and you shouldn't build your actual size guarantee on a client influenced number. The post check, against storage's own report of what it stored, is the one you can actually stand behind.

Mint your own key, never trust the client's filename.

The filename the client sends is display text, not an identifier. Using it as the storage key invites path traversal, collisions (two users both upload photo.jpg), overwrites (a malicious client deliberately reuses another user's key to clobber their file), and injection into anything that later renders the filename unescaped.

The fix is one you may have already half built at the presign step in rung 3: your server generates the key, typically something opaque and unique like a UUID, scoped under a predictable prefix. The client supplied filename, if you keep it at all, is stored as a separate metadata field (original filename) purely for display, e.g., what to show in a download prompt, and is never used to construct a path, a database key, or anything that touches the filesystem or gets interpreted as a command. Sanitize it anyway if you display it (escape it for whatever context you render it in), because "just for display" is exactly the surface that turns into stored XSS if you forget.

Validate after upload, because the bytes bypassed your server.

This is the structural consequence, stated plainly: with presigned direct to storage uploads, there is no request handler in the path of the actual bytes for you to validate inside. Validation cannot be synchronous with the upload. It has to be a distinct, second step, triggered after the object exists:
The client can call back "I'm done" (weak, a client can lie or never call back), this is a UX signal, not a trust signal.
Storage itself can emit an event when an object is created (strong, this is what rung 5 covers in depth: the event to job pipeline). This lesson doesn't need you to build that whole pipeline, just to understand why validation is necessarily post hoc: point at rung 5 for the mechanism, and treat "an object exists in the bucket" and "an object has been validated and is safe to serve" as two different, non simultaneous states.

Until validation runs, the object should not be reachable by anything that serves it to other users. That's the seed of the pending to ready state machine rung 5 formalizes, for this lesson, the takeaway is narrower: don't let "uploaded" silently mean "validated."

The workflow (copy this).

The client's claims only ever gate the UI; every enforcement decision is made against bytes storage actually received, after they've landed.

Concretely, for a single upload:
At presign time: generate your own opaque key. Do not derive it from the client filename. Attach a maximum size condition to the presigned request if your storage provider supports it.
Record intent: before returning the presigned URL, write a row (or equivalent) capturing: the key you minted, the declared type/size/filename (for reference only), the requesting user, and a status of pending.
Let the client upload directly. Your server does nothing while this happens, that's the architectural win from rung 3.
On completion signal (event or callback, mechanism is rung 5's job): fetch real metadata from storage, actual size via HEAD, actual type via a ranged GET of the leading bytes run through magic byte sniffing.
Compare against policy: is the real size within your accepted range? Is the real type in your allowlist? Do they roughly match what was declared (mismatch alone isn't always fatal, a sniffing as when declared is fine, but a declared image sniffing as an executable is not)?
On failure: delete the object from storage immediately. Update your record to rejected with a reason. Never let a rejected object linger reachable.
On success: update your record to valid (or whatever your next stage calls it). This is the object's first trustworthy state, everything downstream (thumbnailing, virus scan, serving) can now build on "this is really what it claims to be and it's within bounds," even though none of that is "safe" yet, that's rung 6's job.

Produce the artifact.

Write the post upload validation function for one file type family (pick images: PNG/JPEG). Assume you receive the storage key and can do a ranged read and a metadata HEAD against storage. Pseudocode is fine, real code is better, the shape matters more than the language:

Then write down, in a sentence each:
What ALLOWED TYPES should contain for your actual use case, and why not "anything."
What maxBytes should be, and whether it differs by file category (avatar vs. document vs. video).
What happens to the database row tracking this upload in the reject case vs. the accept case, don't leave it implicit.

This is deliberately small. The point isn't to build the whole validation service (rung 5 covers the job/event plumbing, rung 6 covers scanning), it's to make you write, explicitly, the two comparisons (real size vs. limit, real bytes vs. allowlist) that this lesson is about, so they're not hand waved.

Pitfalls.
Trusting because "the browser sets it correctly." Browsers set it from extension sniffing on the client's machine, which the client fully controls. Anyone hitting your presign endpoint programmatically (Postman, curl, a script) sets it to whatever they want.
Checking size only via before upload. That header is client supplied and can be wrong, sometimes innocently (chunked transfer, proxies), sometimes not. Always re check against what storage actually stored.
Using the client filename as the storage key "just this once" for convenience. This is how path traversal and overwrite bugs get into production, it only takes one code path that skips key minting.
Treating a declared/sniffed type mismatch as unconditionally fatal without thinking about false positives. Some legitimate tools produce slightly nonstandard headers. Log mismatches, decide deliberately whether to hard reject or soft flag per format, but never skip the sniffing check because you're worried about false positives; that throws out the actual security control.
Validating synchronously in the presign handler. The bytes don't exist yet when you're generating the presigned URL, there is nothing to validate at that point except the client's claims. Real validation has to happen after upload completes, against the second call.
Forgetting to delete rejected objects. A rejected upload that stays in the bucket is a rejected upload that's still occupying storage, still has a valid key, and, if anything upstream is sloppy about checking status before serving, still reachable.
Sniffing too little or too wrong a slice of bytes. Some formats need more than the first few bytes to disambiguate (e.g., some container formats), and reading from the wrong offset gives you garbage. Use a real magic byte/MIME sniffing library rather than hand rolling signature checks unless your format set is trivially small.
Conflating "validated" with "safe." A file can be a genuine, correctly sized JPEG and still carry embedded malicious payloads exploiting an image parsing library, or a genuine ZIP that's a decompression bomb. This lesson's checks (type, size, key) are necessary but not sufficient, rung 6 covers the hazard treatment layer on top.

Terms used.
Magic bytes / magic number, a fixed byte sequence near the start of a file that identifies its true format, defined by the format's own specification, independent of filename or declared header.
MIME sniffing, inspecting a file's actual bytes to determine its content type, as opposed to trusting a declared header.
Allowlist, an explicit set of accepted values (here, file types) where anything not listed is rejected by default, as opposed to a denylist of known bad values.
Opaque key, a storage identifier (e.g., a UUID) with no meaning derived from user input, chosen specifically so it can't be guessed, collided with, or used for path traversal.
Presigned URL condition / policy, constraints (max size, allowed content type, expiry) a storage provider lets you attach to a presigned upload URL at generation time, enforced by storage rather than your app.
Polyglot file, a single byte sequence that is simultaneously valid under two or more file format interpretations (e.g., valid GIF and valid JS), used to slip past naive single check validation.
Ranged GET, an HTTP request for a byte subrange of an object (via the Range header), used here to fetch just enough leading bytes for magic byte sniffing without downloading the whole file.
HEAD request, an HTTP request that returns an object's metadata (size, content type as stored, etag) without transferring its body.

Going deeper.
Look up your specific storage provider's presigned POST/PUT policy conditions (e.g., content length range style constraints), the exact mechanism and how strictly it's enforced varies by provider and is worth reading current docs for rather than assuming.
Look into an established magic byte/MIME sniffing library for your language rather than hand rolling signature tables, format signatures have edge cases (multiple valid signatures per format, offset variations) that a maintained library has already chased down.
Read about polyglot files and GIFAR style attacks to build real intuition for why byte level sniffing (not just "check the first few bytes match a known signature") matters, the interesting attacks specifically target validators that stop at the first match.
This lesson stops at "is it real and in bounds." The next two rungs build directly on it: rung 5 (event to job) is the mechanism for triggering this validation asynchronously and tracking pending to ready state; rung 6 (quarantine and scan) is what runs after this validation passes, treating even a validated file as hazardous until scanned.

Check yourself.

Answers
Why can't you validate an uploaded file's real bytes inside the same request handler that issues the presigned URL?
Because at presign time, the file hasn't been uploaded yet, the presigned URL request happens before the client sends bytes to storage. The handler has no bytes to inspect, only the client's declared claims about a file that doesn't exist in your system yet.
A client declares and a size of 2MB. What two independent facts do you re check after upload, and against what source of truth do you check each?
Real size, checked via a HEAD/metadata call to storage (what was actually stored, not what the client claimed). Real type, checked via magic byte sniffing of the actual leading bytes fetched with a ranged GET (what the file structurally is, not what header the client set).
Why is it unsafe to use the client supplied filename as the object's storage key, even after you've validated the file's type and size?
The filename is free text the client controls, it can contain path traversal sequences, collide with another user's key (causing overwrites), or later get rendered unescaped and become stored XSS. Type and size validation say nothing about whether the filename is safe to use as an identifier; that's a separate risk, addressed by minting your own opaque key and keeping the client filename as display only metadata.
What state should an uploaded but not yet validated object be in, and why does that matter?
Something like pending, not servable, not treated as trustworthy. It matters because the object physically exists in storage the moment the client's PUT succeeds, before any validation has run; if your system treats "exists in the bucket" as equivalent to "safe to serve," you're serving unvalidated (and in rung 6's terms, unscanned) content to users.
Why is a magic byte check strictly stronger than comparing the declared header to an allowlist?
The header is a string the client set and fully controls, spoofable with zero effort. Magic bytes are structural evidence in the actual file content, required by the format spec, a file can't claim to be a valid PNG under magic byte inspection without having a real PNG's byte structure (though it can still be crafted as a polyglot, which is why sniffing is necessary but not alone sufficient, not a silver bullet).

TL;DR.
Everything the client declares about an upload (type, size, filename) is a UI hint, not a security fact, verify against the real bytes.
Verify file type via magic byte sniffing of actual content, never via header or filename extension alone.
Enforce size twice: a cheap pre upload policy condition at presign time, and a real post upload check against storage's own reported size, the second one is the check that actually counts.
Never use the client supplied filename as the storage key; mint your own opaque key (e.g., UUID) and keep the original filename as display only metadata, sanitized wherever rendered.
Because presigned uploads route bytes directly to storage, validation cannot be synchronous with the request, it must be a distinct post upload step, triggered by an event or completion signal.
An uploaded object is not automatically a validated object; track that distinction explicitly (e.g., pending vs valid) rather than treating "exists in bucket" as "safe."
Reject fully: delete the object and mark the record rejected, don't leave failed uploads reachable in storage.
This lesson answers "is it real and in bounds"; rung 5 covers how you're notified to check, and rung 6 covers "is it safe" (malware, XSS via serving, decompression bombs) on top of a file that already passed these checks.


Part 9. Upload Event To Job.

From Upload to Event to Job.
The client finished uploading. Your server doesn't know that yet, and shouldn't take the client's word for it.

Tier: 5/10 From Upload to Event to Job Lesson handle:

Intuition.

You handed the client a presigned URL two lessons ago. It uploaded directly to storage, your server never touched a byte. Great, memory saved, workers freed. But now you have a new gap: your database still thinks that file doesn't exist. Nobody told it otherwise.

The tempting fix is to have the client tell you. "I finished uploading, here's the key, mark it ready." Don't do this. The client is not a trustworthy narrator of what happened in storage. It can lie about success after a failed upload, it can crash mid upload and never call you back, it can claim a key it never actually wrote to, and it can claim a file that doesn't match what you validated a signature for. A callback from the client is a rumor. What you want is a fact, and the only entity that actually knows whether an object landed in the bucket is the storage service itself.

So the shape of this lesson is: stop listening to the client for "done," and start listening to storage. Storage emits an event when an object is created. That event triggers a job. The job does whatever work turns a raw upload into something safe to serve, validate it, scan it, process it. And in between "object exists" and "job finished," the record for that file sits in a state that means exactly one thing: not ready yet, don't show this to anyone.

This is the same pattern as an async task queue anywhere else in your system, just triggered by a bucket instead of a user action. If you've built a "click button, background job runs, UI polls or gets pushed a result" flow before, you already know the shape. The new part is the trigger source.

What's actually happening.

Three things need to happen in order, and the ordering is the whole lesson:
The client uploads directly to storage using the presigned URL from lesson 3. Your app server is not in this path at all.
Storage notices the object landed and fires an event, a message describing what happened (bucket, key, size, event type) sent to a queue, topic, or webhook endpoint you configured ahead of time.
Your backend receives that event and enqueues a job. The job is the thing that actually does validation (lesson 4's magic byte checks, re verified size, whatever you queued), and once that job succeeds, the job marks the record as ready to serve.

The row in your database representing this file exists from the moment you minted the key and issued the presigned URL, before any bytes moved. That's important: you need somewhere to attach state, and "pending" is a state, not an absence of a row. What that row's status field tracks is the state machine:
pending, key was issued, URL was signed, we're waiting to hear anything.
uploaded (sometimes folded into pending, sometimes its own state), storage event arrived, object exists, but we haven't validated or processed it yet.
processing, job picked it up, is running scans/validation/derivative generation.
ready, validated, safe, derivatives exist if needed, this is now servable to users.
failed, validation failed, scan flagged it, or processing errored out. Never becomes ready. Gets cleaned up or surfaced to the uploader as an error.

The rule that makes this whole system trustworthy: nothing outside pending/processing/failed is ever served to another user. Not previewed, not linked, not returned in a listing endpoint, nothing, until status is exactly ready. This single rule is what makes async processing safe. You're allowed to take your time validating and scanning because nobody can see the file while you're doing it.

Why event over callback, concretely:
The client can vanish. Phone dies, tab closes, browser gets force quit mid upload. If "done" only comes from a client callback, that upload is now silently stuck in pending forever, or worse, silently ready because you trusted a callback you should have verified anyway. Storage doesn't care if the client vanished, the object either landed or it didn't, and it tells you either way.
The client can lie, or be wrong. A buggy client library might call your "upload complete" endpoint even when the PUT to storage returned a 500. A malicious client might call it having uploaded nothing at all, or having uploaded to a completely different key. If you trust that callback and flip status to ready, you've just told your CDN and your users that a nonexistent or garbage object is safe to serve.
The event carries facts you can check. A storage create event typically includes the actual object size and the key as storage recorded it, not what the client claims. You can compare that against what you expected before you even open the job.
It decouples upload completion from your app server's uptime. If your API is down for five minutes during a deploy, uploads that finished during that window still queue their events; storage or the message broker holds them until you're back. A client driven callback during that window just fails and is gone unless the client itself retries.

None of this means the client callback is useless, it's still fine as a UX signal ("upload finished, show a spinner while we process"), but it must never be the trigger that flips a record to ready. It's advisory, not authoritative.

The client's "done" only triggers UI feedback; the storage event is what actually starts the job that can mark a file ready.

Two failure modes to keep separate in your head, because they get fixed differently:
The event never arrives, or arrives and your handler is down. Solution: use an at least once delivery mechanism (most cloud event systems retry deliveries against a queue on their own) and make your job handler idempotent, so a redelivered event doesn't double process or double charge. Also run a periodic reconciliation sweep, a job that lists objects in storage newer than some age with no matching ready/processing row, or lists rows stuck in pending past a timeout, and re triggers or alerts. Events are reliable in practice, not reliable in principle; the sweep is your backstop.
The job runs but crashes partway, scanned but never wrote the derivative, or wrote the derivative but crashed before flipping status. Solution: make each step of the job idempotent and re run the whole job on retry rather than trying to resume from an unknown partial state. This is much easier if the job is "do everything, then write ready" rather than "write ready, then do more things."
Common misconception: "The client calls my endpoint after a successful PUT, so I'll just flip status to ready there." This conflates the client telling me it thinks it's done with storage confirming the object exists. Use the client's call as a hint to poll or prioritize, never as the fact that flips status. If you must respond to a user visible action synchronously (e.g., "processing started"), that's fine, just don't let that action alone be what marks the file servable.

The workflow (copy this).

This is the shape regardless of which cloud you're on, S3 event notifications to SQS/Lambda, GCS Pub/Sub notifications, Azure Blob Storage events to Event Grid, or a self hosted MinIO with webhook notifications. The concept transfers even though the exact console screen doesn't.
Configure a storage event on object create for the bucket/prefix your uploads land in, targeted at a queue or a webhook your backend owns. Scope it to the prefix uploads actually use (e.g. ) so you don't get noise from derivative writes or unrelated objects.
Before the client ever uploads, insert the row for that file with status pending, holding the key you minted (lesson 4), the expected owner/user, and whatever metadata you already know (declared filename, declared content type, untrusted, but useful for the UI).
On event receipt, look up the row by key. If no row matches, this is either a stale event replay for something already deleted, or an object that landed somewhere you didn't expect, log it and do not silently create a new "ready" record for it. Treat unmatched events as suspicious, not routine.
If the row is found and still pending, enqueue the validation/processing job and flip status to processing. Use the object's actual reported size/etag from the event as your first sanity check against what you expected.
The job runs. It fetches the object (or a byte range for magic byte sniffing), validates it, scans it (next lesson), and generates any derivatives that must exist before the file is servable.
On success, the job flips status to ready in the same transaction/step that records where derivatives live, if any. Only after this write does the file appear in any listing, preview, or serving endpoint.
On failure, the job flips status to failed, records why, and either deletes the object from storage or moves it to a quarantine location, don't leave failed uploads sitting in the same prefix your servable files come from.
Run a periodic sweep for rows stuck in pending or processing past a reasonable timeout (minutes, not seconds, jobs queue and scans take time). Alert or retry; don't let these rows silently persist forever as zombies a user is staring at a spinner for.

Only ready is servable; every other state renders as "still processing" or "unavailable," never as the real file.

Produce the artifact.

Sketch the row schema and the event handler for your own stack. Concretely:

Row schema (adapt to your DB):

Event handler pseudocode:

Job pseudocode:

Sketch this out for your actual queue/event system (SQS+Lambda, Pub/Sub push subscription, a self hosted webhook receiver) and note where idempotency has to hold: the event handler, the job itself, and the "already ready" short circuit if a duplicate event somehow reaches a completed row.

Pitfalls.
Trusting a client "upload complete" callback to flip status to ready. Covered above, this is the central mistake of this lesson. Use it for UX only.
No row exists until the event arrives. If you don't pre create the pending row when you mint the key, you have nowhere to attach the event to, and you'll be tempted to create a ready row directly from the event, skipping validation entirely. Always create the row before the client uploads.
Serving from a listing query that doesn't filter on status. It's easy to write for a media gallery and forget the clause. Test this specifically: upload a file, and before processing finishes, confirm it does not appear anywhere a user can see it.
Non idempotent job handlers. Most event/queue systems are at least once, not exactly once. If your job isn't safe to run twice (e.g., it appends to a counter, or sends a duplicate notification "your file is ready" email), a redelivered event will do it twice.
No timeout sweep. Without one, an event that's silently dropped (misconfigured notification, permissions issue, a bug you shipped) leaves rows stuck in pending forever with no alarm. This is often invisible until a user complains their upload "never finished," days later.
Treating "processing" as visually identical to "ready" in the UI, so the frontend renders a broken image or a 404 while the backend correctly withholds the file. Explicitly render a processing/pending state in the UI rather than assuming the backend's caution is self explanatory to a confused user.
Forgetting the failure path deletes or quarantines the object. If validation fails but you leave the raw bytes sitting in the same prefix as your servable files, a later bug in a listing query or a directory style access pattern can expose it anyway. Failed uploads should not linger where ready ones live.

Terms used.
Storage event / event notification, a message emitted by the object storage service when something happens to an object (created, deleted, etc.), delivered to a queue, topic, or webhook you configure.
At least once delivery, a delivery guarantee where a message may be delivered more than once but never zero times; requires idempotent handlers.
Idempotent, safe to run more than once with the same input and get the same end result, with no duplicated side effects.
State machine, a model where a record has one of a fixed set of states and defined transitions between them; here, pending becomes processing becomes ready/failed.
Reconciliation sweep, a periodic job that checks for records or objects that fell out of the normal event driven flow (e.g., stuck in pending) and repairs or flags them.
Quarantine, moving a failed or unscanned object out of the prefix/bucket that servable files live in, so it can't be accidentally exposed.
Job queue / worker, the async processing infrastructure that picks up enqueued work (here, triggered by the storage event) and runs it outside the request/response cycle.

Going deeper.
Look up how your specific cloud's storage event notifications work end to end: what triggers them (create, complete multipart, etc.), what's in the payload, and what delivery guarantees are documented (at least once is typical, verify for your provider rather than assuming).
Read about the "outbox pattern" or "transactional outbox" if you want the row creation before upload step and the event driven flip to feel less like two separate systems you're hoping stay in sync.
Look at how your queue/job system's retry and dead letter behavior works, so a permanently failing job (bad file, buggy validator) doesn't retry forever and instead lands somewhere you'll notice.
If you're on a framework with built in "active job"/"background job" tooling (Sidekiq, BullMQ, Celery, etc.), read its idempotency and retry documentation specifically, most of the footguns in this lesson are really footguns in whatever queue system you already use, not upload specific.

Check yourself.
Why shouldn't a client's "I finished uploading" callback be what flips a file's status to ready?
What does the pending becomes processing becomes ready/failed state machine actually buy you, given that the job could just process synchronously in principle?
Your event handler receives a storage create event for a key that doesn't match any row in your database. What should it do, and why is silently creating a new ready row the wrong move?
Name two distinct failure modes that a periodic reconciliation sweep is meant to catch, and why they wouldn't be caught by the event flow alone.
Why does the job handler need to be idempotent even though you enqueue it exactly once per event?

Answers
Because the client can be wrong or lying, it can crash mid upload, upload to the wrong key, or call the callback even after a failed PUT. The client cannot be trusted to know or truthfully report what actually landed in storage. Only storage itself knows for certain, which is why the storage event is the authoritative trigger.
It buys you the guarantee that nothing is servable until validation/scanning has actually succeeded, the state machine is what makes it safe to take your time (queue, retry, scan slowly) without ever accidentally exposing an unvalidated file. It also gives you an explicit place to represent "we don't know yet" versus "we know it's bad," which a purely synchronous flow (where "processing" doesn't exist as a state) can't express as cleanly, especially once processing takes long enough that you don't want it blocking a request.
Log it and stop, do not create a row from the event. An event with no matching row is either a stale/duplicate delivery for something already deleted, or an object that landed somewhere unexpected (misconfigured prefix, bug, or someone writing directly to the bucket). Creating a ready row from an event alone skips every validation step this whole lesson exists to enforce.
(a) An event that's silently dropped or never delivered, misconfigured notification, permissions issue, leaving a row stuck in pending with no processing ever triggered. (b) A job that starts (processing) but crashes or hangs before writing a final status, leaving a row stuck mid flight. Neither produces another event to correct itself, so only a sweep that checks elapsed time against status will notice them.
Because most event/queue systems only guarantee at least once delivery, the same event, and therefore the same job, can be delivered and run more than once. If the job isn't idempotent (e.g., it would generate duplicate derivatives, double send a notification, or re run an expensive scan needlessly), a redelivery turns into a duplicated side effect or wasted cost rather than a harmless no op.

TL;DR.
Never let a client's "I'm done uploading" callback be the fact that marks a file ready, the client can crash, lie, or be wrong. Use it for UX ("show a spinner") only.
Storage itself is the source of truth: configure a storage event on object create, deliver it to a queue/webhook you own, and let that trigger the job.
Pre create the file's database row with status pending before the client ever uploads, so the event has something to attach to.
Run pending becomes processing becomes ready/failed as an explicit state machine. Nothing outside ready is ever served, previewed, or listed to another user.
Match incoming events to rows by key; treat unmatched events as suspicious, never as license to create a new ready row.
Make the event handler and the job idempotent, most delivery systems are at least once, and redelivery will happen.
Run a periodic sweep for rows stuck in pending/processing past a timeout as a backstop for dropped events or crashed jobs.
On failure, delete or quarantine the object, don't leave a failed upload sitting in the same prefix as servable files.


Part 10. Quarantine And Scan.

Quarantine and Scan.
An unscanned upload isn't a file yet, it's a hazardous package sitting in your storage bucket, and "ready" is a claim you have to earn.

Tier: 6/10 Quarantine and Scan Lesson handle:

Intuition.

Picture a hospital receiving a package labeled "biological sample." Nobody hands it straight to a nurse to open at a patient's bedside. It goes to a receiving area, gets logged, gets tested, and only after it clears does it move into the part of the building where people are. The receiving area exists precisely because the label on the box is not proof of what's inside.

A file your user just uploaded is that package. You already learned (Lesson 4) not to trust the client declared MIME type or filename, you sniff magic bytes and enforce your own size limits. But magic byte sniffing tells you "this is structurally a PNG," not "this PNG is safe to store, serve, and let other users' browsers execute." A file can be a perfectly valid JPEG and still carry a virus payload appended after the image data. It can be a perfectly valid SVG, a well formed XML document, and also be a JavaScript program that steals session cookies the moment a browser renders it. It can be a perfectly valid ZIP that decompresses to 50 terabytes.

This lesson is about the gap between "the bytes are structurally the file type they claim to be" and "the bytes are safe to keep and serve." Closing that gap requires a physical holding area (quarantine), an inspection step (malware scanning) before anything is promoted out of it, and a set of serving time defenses for hazards that no scanner catches because they aren't malware in the traditional sense, they're the file format itself being hazardous.

What's actually happening.

Recall the pipeline from Lesson 5: client uploads directly to storage via a presigned URL, storage emits an event, a job runs, and a state machine moves the object from pending to ready. Quarantine and scanning slot into that state machine as a mandatory gate, not an optional enrichment step like thumbnail generation, but a blocking checkpoint that nothing can bypass on the way to ready.

Why a physically separate quarantine location, not just a status flag?

You could imagine just tagging an object in the same bucket everything else lives in, and trusting every code path to check that tag before serving it. That works right up until one code path forgets, a new feature, a debug script, a CDN configuration that serves straight from the bucket, a teammate six months from now who doesn't know the convention. A status flag is a promise that every future reader has to remember to keep. A separate quarantine bucket (or prefix with bucket policies that deny public/CDN access) is a promise enforced by infrastructure: even if application code forgets to check a flag, the unscanned object is physically unreachable by anything that serves public traffic. Defense in depth means the guarantee doesn't live only in your application logic.

So the real shape is: uploads land in a quarantine bucket that has no public read access and is not fronted by your CDN. A scan job picks up the object, runs it through a malware scanner, and only on a clean result does it get copied (not moved in place, copied, so the quarantine copy can be independently deleted/audited) to the production bucket that the CDN and app can read from. A dirty result deletes the quarantine copy and marks the record rejected.

Nothing reachable by users ever holds an object that hasn't already passed the scanner.

What the scanner actually catches, and what it doesn't

A malware scanner (commercial engines, or open tools like ClamAV) matches file bytes against signatures of known malicious patterns, embedded executables, macro payloads, known exploit shellcode, EICAR style test strings. This is real and worth doing: it catches people using your upload feature as free file hosting for malware distribution, and it catches the classic "renamed.exe" or "malicious macro in a.docx" cases.

It does not catch:
Zero day malware with no known signature.
A file that is 100% valid and non malicious in isolation but becomes dangerous because of how you serve it, an SVG with an embedded tag isn't "infected," it's doing exactly what SVG is spec'd to allow, and the hazard only exists because you're about to hand it to a browser.
A decompression bomb, a tiny, perfectly legitimate ZIP or PNG that expands to consume all available memory or disk when processed. That's not malware, it's an amplification attack on your infrastructure.
Anything scanned before you had the real, decoded content, if you scan an encrypted archive, the scanner sees ciphertext and can't inspect the payload at all.

This is the core lesson: "scanned clean" is a necessary gate, not a sufficient one. You still need format specific defenses for the things a signature matching scanner structurally cannot see.
Common misconception: "We run antivirus on uploads, so we're covered." Antivirus catches known malware signatures. It does not catch stored XSS via SVG/HTML content types, decompression bombs, path traversal in archive entries, or unsafe response headers on file downloads. Those are separate, deliberate defenses you build regardless of whether a scanner is present.

The XSS via served file problem

This is the one engineers most often miss, so it's worth slowing down on. If your app lets users upload "images" and you accept SVG as an image type, you have accepted an XSS vector, because SVG is XML and XML can contain, event handler attributes like, and embedding arbitrary HTML. If a browser renders that SVG inline (not just as an, inline embedding, or navigating directly to the file URL) with a content type that lets it execute as HTML/XML rather than as a flat image, the script runs in the context of whatever origin served it.

The blast radius depends entirely on what origin serves the file. This is why the origin and header choices in Lesson 9 (CDN serving) are actually part of your security posture, not just a performance concern:
Serve user uploads from a separate subdomain or cookieless domain from your main app (e.g., usercontent.example.com instead of app.example.com), so even if a script executes, it has no access to your app's session cookies or localStorage.
Send for file types that have no business being rendered inline, forcing a download instead of in browser execution.
Send so the browser can't override your declared content type by sniffing the bytes and deciding to render something as HTML anyway.
Send a strict on the serving origin.
For SVG specifically: either reject it outright, or run it through a sanitizer that strips scripts/event handlers/foreignObject before it's ever promoted out of quarantine, because the sanitizer output is a new, known safe file, not a hope that the original was fine.

The same class of problem applies more broadly than SVG: HTML files, uploaded, and even some PDF viewers with embedded JavaScript are all "valid files that are also active content." Your validation step (Lesson 4) decides what types you accept at all; this step decides how you neutralize the ones you do accept but that carry active content risk.

Decompression bombs and resource exhaustion payloads

A ZIP bomb is a small file that decompresses to an enormous one, sometimes through nested archives, sometimes through highly repetitive data that compresses at extreme ratios. A "pixel bomb" is the image equivalent: a tiny file whose declared dimensions decode to a bitmap that eats all available memory before you've even validated anything about the image content. Both are the same fundamental attack: get you to allocate resources proportional to the decompressed size rather than the uploaded size, on an asymmetry the attacker controls.

Defenses:
Read declared dimensions/entry counts from file headers before fully decoding, and reject anything absurd relative to your product's real needs (nobody needs to upload a 60000 no 60000 pixel avatar).
Set hard caps on decompressed/decoded output size and abort the operation the instant a stream exceeds it, don't decode fully then check.
Do this decoding work in an isolated, resource limited worker (memory/CPU cgroup limits, or a dedicated container) so a bomb that slips past your checks kills a sacrificial worker, not your whole scan fleet or app server.
For archive uploads (if you accept them at all), also check for path traversal in entry names ( style) before any extraction step, and enforce a cap on total entry count as well as total decompressed size.

Quarantine as a lifecycle state, not just a location

Tie this back to the pending becomes ready state machine from Lesson 5. Quarantine adds states in between:

"Ready" is not a status the upload event sets, it's a status only the scan step is allowed to grant.

Two failure paths deserve explicit handling, because they're where teams get sloppy:
Scan timeout / scanner unavailable. Fail closed, not open. If the scanner is down, the object stays in pending/scanning and is retried, it never silently defaults to ready because "the scanner didn't respond." An attacker who can knock over your scanning service should not thereby get a bypass.
Unscannable formats. Encrypted archives, password protected documents, and some proprietary formats can't be meaningfully scanned. Decide deliberately whether to reject them outright (usually the right call for a general purpose upload feature) or route them through extra manual/stricter handling, don't let "scanner returned inconclusive" silently mean "treat as clean."

The workflow (copy this).
Uploads always land in a quarantine bucket/prefix with no public read grant and no CDN origin pointing at it. This is a bucket policy, verified independently of application code.
Storage event fires on object creation in the quarantine bucket, enqueuing a scan job (same event driven pattern as Lesson 5, don't invent a second mechanism).
Scan worker runs in an isolated, resource capped environment (own container/process with memory and CPU limits, no access to app secrets or your main network).
Run the malware scanner against the raw bytes. Any signature match rejected, delete quarantine object, stop.
Run format specific hazard checks, independent of the malware scanner:
Re verify magic bytes match the declared/validated type (belt and suspenders on Lesson 4's check, since bytes could differ from what was checked at presign time if your flow allows re upload to the same key).
For SVG/HTML/active content capable types: sanitize (strip scripts, event handlers, foreign objects, external entity references) or reject.
For image formats: check declared dimensions against a sane ceiling before full decode; decode inside the resource capped worker with a hard memory/time budget.
For archive formats: check entry count and total uncompressed size against caps before extracting; reject path traversal entry names.
Any hazard check failure rejected, same as a malware hit. Delete the quarantine object, record the reason, don't leak scanner internals to the end user beyond "this file couldn't be accepted."
All checks pass copy object to production bucket, set DB status ready, delete the quarantine copy.
Scanner error/timeout retry with backoff, stay in pending. Never fail open to ready.
At serving time (production bucket, independent of scanning), still apply: for non renderable types, always, a separate cookieless origin/subdomain for user content, and CSP on that origin. This is a second, independent layer, it protects you even against a hazard class the scan step didn't anticipate.

Produce the artifact.

Write the state machine and bucket topology for your own upload feature:
Two bucket (or two prefix with policy) diagram. Name your actual quarantine bucket and production bucket (or the prefix + IAM policy if you're using one bucket). Write out, literally, who/what has read access to each: app server, CDN, scan worker, nobody else. If the CDN can read the quarantine bucket today, that's your first fix.
A table of accepted content types and their serving treatment, e.g.:
Write the exact rejection reasons your state machine can produce (malware detected, dimension exceeds cap, svg unsanitizable, scan timeout retries exhausted, archive path traversal, entry count exceeded) and what user facing message each maps to. This forces you to decide now which failures are retryable and which are terminal, instead of discovering it in an incident.

Pitfalls.
Trusting "scanned clean" as "safe to render." Malware scanning and XSS/format hazard defense are two separate concerns that happen to share a pipeline stage. A clean scan says nothing about whether an SVG has a script tag.
Serving from the same origin/cookie domain as your app. This turns a contained XSS in a file bug into full session hijacking. The subdomain split is cheap insurance you only regret not having after the fact.
Failing open on scanner downtime. If "scanner unreachable" ever results in a path to ready, an attacker's first move is to DoS your scanner.
Checking file size but not decompressed/decoded size. Your upload size cap (Lesson 4) bounds the bytes that crossed the wire. It does nothing to bound what those bytes expand into once decoded.
Deleting the quarantine copy before confirming the production copy landed, or vice versa, leaving either an orphaned quarantine object forever, or a race where a not yet scanned object briefly exists at a production key. Copy then verify then delete, in that order, with the delete only happening after the copy is confirmed.
Treating "unscannable" (encrypted archive, corrupt file, scanner engine doesn't support the format) as equivalent to "scanned and clean." Silence from the scanner is not a pass.
Skipping sanitization because "we don't allow SVG uploads." Check what your actual accept list and magic byte validation permit, SVG has a tendency to sneak in via "just accept anything image/ the browser reports," which is exactly the client declared trust Lesson 4 warned against.
Running the scanner and decoders with the same privileges as the rest of your infrastructure. The entire point of a resource capped, isolated worker is that a payload which breaks the parser breaks a sacrificial box, not your fleet.

Terms used.
Quarantine bucket, a storage location with no public/CDN read access, used to hold uploaded objects between arrival and a passing scan result.
Malware scanning, matching file bytes against known malicious signatures (commercial engines or tools like ClamAV); catches known threats, not zero days or format native hazards.
Fail closed, on error/uncertainty, default to the safer state (stay unscanned/blocked) rather than the more permissive one.
Decompression bomb, a small input engineered to expand to a very large output on decode/decompress, exhausting memory, disk, or CPU.
Content Disposition: attachment, a response header that tells the browser to download a file rather than render it inline.
X Content Type Options: nosniff, a response header preventing the browser from guessing (sniffing) a different content type than the one declared, which would otherwise let it render a file as HTML despite a safer declared type.
Content Security Policy (CSP), a response header restricting what active content (scripts, embeds) a page/origin is allowed to execute or load.
Sanitization, programmatically stripping the hazardous parts of a file (scripts, event handlers, external entity references) while preserving the rest, producing a new file you can trust because you built it, not because you hoped the original was safe.
Path traversal, an archive entry name like designed to write outside the intended extraction directory.
Cookieless domain / separate origin, serving user generated content from a domain that shares no cookies or storage with your main application, so script execution there can't reach authenticated app state.

Going deeper.
Read up on the EICAR test file, a standard, harmless string every antivirus engine recognizes as "malware" for testing purposes. Use it to verify your scan pipeline actually rejects things, rather than trusting that it's wired up correctly.
Look at ClamAV as a concrete open source scanner to understand what a signature based engine actually checks and how it's typically deployed (daemon + client, signature database updates).
Read about the "billion laughs" XML attack and general XML external entity (XXE) attacks, SVG being XML means these apply to SVG uploads too, beyond just the case discussed above.
Look at how major platforms handle user content domains in practice (e.g., why GitHub serves raw user content from githubusercontent.com rather than github.com) as a real world instance of the cookieless domain pattern.
Research container/process resource limits (cgroups, or your cloud provider's equivalent) as the mechanism for building the "isolated, resource capped worker" this lesson keeps referencing.

Check yourself.

Q1: Your malware scanner reports a file as clean. Is it now safe to serve inline in a browser? Why or why not?

Not necessarily. Malware scanning matches known malicious signatures, it says nothing about format native hazards like an SVG with an embedded tag, which is a structurally valid, non malicious by signature file that is still dangerous to render inline. You need separate format specific hazard checks (sanitization, content type headers, origin isolation) in addition to a clean scan.

Q2: Why copy the object from quarantine to production instead of just moving it or changing a status flag in place?

A status flag is a promise every future code path has to remember to check, new features, debug scripts, CDN configs can all forget. A physically separate bucket with its own access policy makes the "unscanned objects aren't publicly reachable" guarantee enforced by infrastructure, not by every engineer's memory. Copying (not moving) also lets you keep the quarantine copy independently auditable/deletable until the production copy is confirmed to exist.

Q3: Your scan worker times out because the scanning service is overloaded. What should happen to the object's status?

It should stay in a non ready state (e.g., pending/scanning) and be retried with backoff, never default to ready. Failing open on scanner unavailability means an attacker can bypass scanning entirely just by knocking the scanner over.

Q4: What's the difference between a decompression bomb and a malware payload, and why doesn't your antivirus scanner catch the former?

A decompression bomb is a small, non malicious by signature file engineered to expand to an enormous size on decode, it's a resource exhaustion attack on your infrastructure, not a payload the file "contains." A signature based scanner looks for known malicious patterns in bytes; a bomb has no malicious pattern, it's just an extreme compression ratio or nested structure. You defend against it separately, with dimension/entry count caps checked before full decode and hard limits enforced by a resource capped worker.

Q5: Why serve user uploaded content from a separate subdomain with no shared cookies, rather than from your main app's domain?

If a hazard slips through (e.g., an unsanitized SVG with a script) and executes in a browser, the blast radius is limited to whatever the serving origin can access. On a cookieless, separate subdomain, the executed script has no access to your app's session cookies or localStorage, containing what would otherwise be a session hijacking vulnerability to a mostly harmless one.

TL;DR.
Uploaded bytes that pass type/size validation (Lesson 4) are still not "safe", they're unscanned hazards until proven otherwise.
Quarantine is a physically separate bucket/prefix with no public or CDN read access, enforced by infrastructure policy, not an in band status flag.
Malware scanning (signature matching) catches known threats but not zero days, XSS via active content formats, or decompression bombs, treat it as one gate among several, not the whole defense.
SVG/HTML/active content formats need sanitization or rejection because they can be 100% valid, non malicious by signature, and still execute arbitrary script in a browser.
Decompression bombs are defeated by checking declared size/dimensions/entry counts before full decode, hard caps on decoded output, and running decode in a resource capped, isolated worker.
Fail closed: scanner timeout or unavailability keeps the object out of ready, never defaults to it.
Serving time headers (, CSP) and a cookieless serving subdomain are an independent second layer of defense, worth having even if scanning is perfect.
Copy from quarantine to production only after all checks pass; delete the quarantine copy only after the production copy is confirmed.
"Unscannable" (encrypted archive, unsupported format) is not the same as "scanned clean", decide deliberately how you handle it, don't let it default to pass.


Part 11. Multipart And Resumable Uploads.

Big Files, Multipart and Resumable.
A 5 GB video is not "a big file upload", it is thousands of small uploads that must survive a flaky network together.

Tier: 7/10 Big Files, Multipart and Resumable Lesson handle:

Intuition.

Think about mailing a book versus mailing a house. A single presigned PUT (Tier 3) is mailing a book: one envelope, one trip, if it gets lost you resend the whole book. That's fine for a profile photo. It is not fine for a 5 GB screen recording, a RAW photo export, or a podcast master.

For a truly large file, the right mental model isn't "one upload", it's "move the house in labeled boxes." You split the file into numbered parts, hand each part its own truck (its own HTTP request), and let trucks travel in parallel and retry independently if one gets a flat tire. The move only "completes" when someone checks that every numbered box arrived and tells the warehouse to assemble them in order.

Everything in this lesson is that idea, worked out in engineering detail: how the parts get split, how each part gets its own signed permission slip, how failure of one part doesn't restart the whole move, how you avoid a warehouse full of abandoned boxes nobody ever finished shelving, and how the truck tracking gets surfaced to the user as a progress bar with pause and cancel buttons.

What's actually happening.

Why single shot uploads fall over at scale. A presigned PUT (Tier 3) is one TCP connection carrying the entire byte stream in one HTTP request response cycle. That has three failure modes that get worse as size grows:
All or nothing retry cost. If the connection drops at byte 4.9 GB of a 5 GB upload, you retry from byte 0. On a flaky connection (mobile networks, cross continental links, hotel Wi Fi), the probability of completing one giant request before something interrupts it approaches zero as size grows.
No parallelism. One request = one connection = throughput capped by that single stream's behavior (slow start, congestion window, a single lossy hop). You leave available bandwidth on the table.
Client memory pressure. Some client side upload paths want the whole byte range addressable at once (or at least framed as one request body), which is its own burden on constrained devices.

The fix: split into parts. A multipart upload breaks the file into contiguous byte ranges, "parts", each uploaded as its own independent HTTP request, each with its own presigned URL, each retryable on its own without touching the others. The storage backend holds the parts in an uncommitted, provisional state until you explicitly tell it "these N parts, in this order, are the file, assemble them." That assembly step is the complete call. Nothing is downloadable, nothing is a real object, until complete succeeds.

This is not a single API, there are two dominant shapes you'll encounter:
Object storage multipart (S3 style). You initiate an upload (get an uploadId), request a presigned URL per part number, the client PUTs each part directly to storage, storage returns an ETag per part, and you call CompleteMultipartUpload with the ordered list of pairs. Parts typically must be above some minimum size (except the last one) and below some maximum count, check your provider's current limits rather than assuming a number, they vary and change.
Resumable protocol uploads (tus style). Instead of "one file, many independently addressed parts," the client and server negotiate one logical upload session identified by a URL, and the client streams bytes to it starting from whatever offset the server last acknowledged. If the connection drops, the client does a HEAD request to ask "what offset are you at?" and resumes from there, no explicit part numbering, just an append with resume point protocol. tus is popular because it works well for browser uploads where you don't control the storage backend's native multipart API, and open source servers/clients implement it directly.

Both solve the same underlying problem, durable progress despite an unreliable network, with different granularity. S3 style multipart gives you coarse, parallel, independently retried chunks. tus style resumable gives you a single stream with a fine grained resume point. You can even combine them: chunk a file into parts, and make each part's transfer itself resumable.

Where the app server sits in this. Same spine as Tier 3, the app server never sees file bytes. What changes is that instead of signing one URL, it now signs many (one per part), and it owns a bit more bookkeeping: which uploadId belongs to which user/key, which part numbers have been acknowledged, and whether the whole thing should be considered abandoned.

Take away: the app server signs many small permission slips instead of one big one, and only becomes involved again at the very end to seal the assembly.

Retrying a part vs. retrying the file. If part 47 of 200 fails, you re request a fresh presigned URL for part 47 (they expire) and re PUT just that part's bytes. Parts 1 46 and 48 200 are untouched. This is the entire point: failure blast radius shrinks from "whole file" to "one chunk," typically tens of megabytes instead of gigabytes.

Orphaned parts, the cost of giving up halfway. Here's the part people forget: what if the user closes the tab at part 120 of 200 and never comes back? Those 119 uploaded parts are sitting in storage, fully paid for bytes, attached to an uploadId that will never be completed. They are not visible as an object (incomplete multipart uploads don't show up as a normal listable file), so they're easy to forget about, but you are billed for that storage indefinitely unless you act.

The fix is a lifecycle rule: configure the bucket to abort (and reap) incomplete multipart uploads older than some threshold, a few days is a common choice, tuned to how long you expect a legitimate pause/resume session to last. This is a bucket level policy, not something your app has to poll for. Treat "abort incomplete multipart uploads after N days" as a mandatory setting any time you turn on multipart, the same way you'd treat "don't leave the stove on."

Take away: an incomplete multipart upload is not "nothing happened", it's paid for storage that only a lifecycle rule will reclaim.

Pause, resume, cancel, built from the same primitives. Once uploads are chunked with tracked state, the UX niceties fall out almost for free:
Progress = bytes acknowledged / total bytes, computed from which parts have returned a success response. Per part granularity gives you a smooth bar instead of a stuck then jump.
Pause = simply stop issuing new part requests; you're not obligated to cancel anything server side, the uploadId and already landed parts just wait.
Resume = re list which parts already succeeded (S3 exposes ListParts for an uploadId; tus exposes the offset via HEAD) and only re upload what's missing. Crucially, resume must survive not just a paused tab but a closed browser and reopened one, which means the client needs to persist the uploadId (and part progress) somewhere durable on the client side (e.g., localStorage/IndexedDB keyed by file fingerprint), not just in memory.
Cancel = call AbortMultipartUpload (or the tus equivalent) explicitly. This deletes the uploaded parts immediately rather than waiting for the lifecycle rule, better for both cost and for not leaving a phantom uploadId that a stale client might try to resume into later.
Common misconception: "Resumable upload" means the server remembers where you left off automatically, so the client can just retry naively. In reality the client is an equal partner, it must persist upload state locally and explicitly ask "what's my resume point?" A server holding parts durably does nothing for you if the browser tab that knew the uploadId is gone and no one wrote it down.

Concurrency and ordering. Parts can upload in parallel (that's most of the throughput win) and can even complete out of order, S3 doesn't care that part 90 finished before part 3, as long as every part number from 1 to N is present and correctly identified at Complete time. Concurrency also needs a cap: uploading all 200 parts of a 5 GB file simultaneously will just contend for the same last mile bandwidth and can overwhelm a mobile connection or a constrained device; a small worker pool (handful of parts in flight at once) is the practical default.

Part size is a real tradeoff, not an arbitrary knob:

There's no universal "right" part size, it's tuned to expected file size, network conditions, and provider limits. Don't hardcode a number without checking your provider's current constraints.

The workflow (copy this).
Decide the threshold. Files above some size (a common line is tens of MB) go through multipart/resumable; smaller files use the simple presigned PUT from Tier 3. Don't multipart a 2 MB avatar, the overhead isn't worth it.
Client requests an upload session. App server validates the request (auth, declared size/type, same distrust as Tier 4), mints the storage key itself (never trust a client supplied key), and calls InitiateMultipartUpload (or creates a tus upload resource). Persist server side so you can audit/reap it later.
Client chunks the file into parts of a chosen size (last part may be smaller) and requests a presigned URL per part number from the app server, or, for tus, POSTs bytes with headers to the single upload URL.
Client uploads parts with a bounded worker pool (e.g., a handful concurrent), collecting as each succeeds. On a part failure, retry that part alone (fresh presigned URL if expired) with backoff; don't fail the whole upload for one flaky part.
Client persists progress locally (uploadId + succeeded part list, keyed by a stable file fingerprint like name+size+lastModified or a content hash) so a page reload can resume instead of restarting.
On completion, client calls the app server with the ordered part list; app server calls CompleteMultipartUpload (verifying part count/order server side, not trusting the client's claim blindly) and only then considers the object real, hand off to the pending becomes ready pipeline from Tier 5 (event driven promotion, scanning, etc. still apply, multipart doesn't skip those steps, it just changes how bytes arrive).
On explicit cancel, call AbortMultipartUpload immediately and clear local persisted state.
Configure a bucket lifecycle rule to abort and reap incomplete multipart uploads past an age threshold, independent of whether the client ever calls cancel. This is your safety net for tabs that just vanish.
Surface progress, pause, and cancel in the UI from the part completion bookkeeping you already have, no separate progress tracking system needed.

Produce the artifact.

Sketch, in your own notes (pseudocode is fine, this isn't a full implementation), the state your client needs to persist to support resume after reload for one in flight large upload. At minimum decide:
What key do you use to recognize "this is the same file, resume it" after a reload (careful: filename alone is not unique or stable)?
What do you store per part, just success/fail, or also the ETag, and why does the ETag matter for the final Complete call?
What do you do if, on resume, the server no longer recognizes the uploadId (e.g., it was already reaped by the lifecycle rule)?

Write two or three sentences of justification for each choice. The third bullet is the one people skip, an expired/reaped uploadId must fail gracefully into "start a fresh upload," not hang or crash.

Pitfalls.
Treating multipart as required for every file. It adds real complexity (client side chunking, part tracking, a completion step). Reserve it for files large enough that single shot retry cost is actually a problem, don't multipart a 500 KB file "for consistency."
Trusting the client's part list at Complete time. A client claiming "here are my 200 parts" should still be sanity checked (part count matches what you expect, part numbers are contiguous) before you call complete, a malicious or buggy client could try to assemble a truncated or reordered object.
Forgetting the lifecycle rule. This is the single most common mistake in production multipart setups: abandoned uploads silently accumulate storage cost forever because nobody configured automatic reaping. Set it when you enable multipart, not after your first cost surprise.
Unbounded part concurrency. Firing all parts at once doesn't parallelize better past a point, it just saturates the same pipe and can trigger rate limiting or make failures cascade together (many parts timing out simultaneously instead of a few).
No persisted client side resume state. If "resumable" only means "resume within this tab session," you haven't actually solved the durability problem, a laptop closing mid upload is exactly the scenario resumable uploads exist for.
Re signing every part URL eagerly instead of lazily. Presigned URLs expire. If you sign all 200 part URLs upfront and the upload takes an hour due to a slow connection, early URLs may expire before they're used. Sign just in time, or re sign on demand when a part actually fails with an expired URL error.
Ignoring provider part count/size limits. Every multipart capable backend has documented minimums (parts, except the last, usually can't be too small) and maximums (part count, total object size). Confirm current limits with your provider rather than assuming, these are provider and version specific facts, not something to guess at.
Assuming out of order completion is a problem. It generally isn't for the upload itself (storage assembles by part number, not arrival order), but your progress bar math and retry logic still need to track per part state correctly regardless of arrival order.

Terms used.
Multipart upload, splitting one file into independently uploaded byte range "parts," each with its own request, assembled into one object by an explicit completion call.
uploadId, the identifier a storage backend issues when you initiate a multipart upload; ties all subsequent part uploads and the final completion call together.
Part, one chunk of a multipart upload, addressed by a part number, uploaded via its own presigned URL.
ETag (per part), an identifier storage returns after accepting a part, required (along with the part number) in the completion call so storage can verify and assemble parts correctly.
CompleteMultipartUpload, the call that tells storage "these parts, in this order, are now one real object"; nothing is a downloadable file before this succeeds.
AbortMultipartUpload, explicit cancellation that deletes already uploaded parts and releases the uploadId.
Orphaned/incomplete multipart upload, parts uploaded under an uploadId that was never completed or aborted; billed storage with no corresponding visible object.
Lifecycle rule (multipart cleanup), a bucket level policy that automatically aborts and reaps incomplete multipart uploads past an age threshold.
tus, an open resumable upload protocol built around a single upload URL, an offset, and HEAD/PATCH semantics for querying and resuming a transfer, independent of any specific storage backend's native multipart API.
Resume point / offset, the byte or part position a client and server agree the upload has durably reached, used to decide what still needs to be sent.
File fingerprint, a stable identifier (name + size + last modified, or a content hash) a client uses to recognize "this is the same in progress upload" across a page reload.

Going deeper.
Read your storage provider's current documentation on multipart upload limits (minimum/maximum part size, maximum part count, maximum object size) before hardcoding any numbers, these are exactly the kind of provider and version specific facts that go stale.
Look at the tus protocol specification and a client library (e.g., or uppy, which wraps tus) to see resumable upload implemented end to end without a proprietary cloud API.
Read your storage provider's lifecycle rule documentation specifically for "abort incomplete multipart uploads", configure this before you ship multipart in production, not after.
If you use a pre built uploader widget (Uppy, Filestack, etc.), study how it separates "chunking strategy" from "transport" (tus vs. S3 multipart vs. plain PUT), that separation is the same one this lesson describes conceptually.

Check yourself.
Why does splitting a file into parts reduce the cost of a network failure, not just the chance of one?
What's the difference between pausing an upload and cancelling it, in terms of what actually happens server side?
Why is a bucket lifecycle rule for incomplete multipart uploads described as mandatory rather than optional?
A client persists its uploadId and reloads the page a week later to resume. What's likely to have happened to that uploadId, and how should the client handle it?
Why can't the client safely skip persisting per part ETags and just re derive them at Complete time?

Answers
Without splitting, a network failure mid transfer forces a full retry of the entire byte stream, the cost of failure scales with total file size. With parts, a failure only invalidates the one part in flight (tens of MB, not gigabytes), so the cost of any single failure is bounded and small, even though failures can still happen just as often.
Pausing simply stops issuing new part upload requests, the uploadId and already landed parts remain untouched, ready to resume. Cancelling explicitly calls AbortMultipartUpload (or the tus equivalent), which deletes already uploaded parts server side and releases the uploadId immediately, rather than waiting for a lifecycle rule to eventually reap it.
Because incomplete multipart uploads are easy to create (any abandoned tab, crashed client, or app bug leaves one) and are billed storage that doesn't show up as a normal listable object, they're invisible cost that accumulates silently. A lifecycle rule is the only mechanism that reliably reclaims them regardless of whether the client ever calls cancel or the app ever notices.
If the app's abort incomplete multipart uploads lifecycle threshold is shorter than a week, the uploadId has likely already been reaped by storage and no longer exists. The client should attempt to resume, detect the "uploadId not found" failure gracefully, and fall back to starting a fresh multipart upload, not hang, crash, or silently lose the user's progress without explanation.
The final CompleteMultipartUpload call requires the exact pairs storage returned when each part was accepted, so storage can verify and assemble the object correctly. ETags aren't something the client can recompute locally (they're storage backend generated, tied to how that part was stored), losing them means the client can't complete the upload even though the bytes are already sitting in storage, forcing a full re upload of every part.

TL;DR.
Beyond a size threshold, split uploads into independently signed, independently retried parts instead of one giant request, failure cost shrinks from "whole file" to "one chunk."
Two dominant shapes: object storage multipart (S3 style, part numbered, Complete call assembles) and tus style resumable (single stream, offset based resume via HEAD).
The app server signs many small presigned URLs (or manages a tus session) instead of one big one; it still never touches file bytes.
Nothing is a real, downloadable object until the explicit completion call succeeds, uploaded but uncompleted parts are provisional.
Abandoned multipart uploads cost real money and don't show up as normal files, a bucket lifecycle rule to auto abort them past an age threshold is mandatory, not optional.
Progress, pause, resume, and cancel are all built from the same per part success bookkeeping, no separate tracking system needed.
Resume must survive a closed tab, which means the client persists uploadId + part state locally, not just in memory, and must handle "the server no longer knows this uploadId" gracefully.
Part size is a real tradeoff (smaller = smoother progress and cheaper retries, larger = fewer requests) bounded by provider specific minimums and maximums, verify current limits rather than assuming.
Cap upload concurrency; don't trust a client's completion claims blindly, sanity check part count and order server side before completing.


Part 12. Making Derivatives.

Making Derivatives.
One clean original comes in; a fan out of thumbnails, responsive sizes, modern formats, and bitrate ladders comes out, all built async, all idempotent, none of it touching the pristine original.

Tier: 8/10 Making Derivatives Lesson handle:

Intuition.

Think about what a browser actually needs when it renders your app's avatar grid: a 40px circle. The user uploaded a 4000 no 3000 JPEG straight off their phone, 6MB. If you serve that file into a 40px tag, the browser downloads 6MB, decodes a 12 megapixel image in memory, and scales it down in the layout engine, on every page load, for every user in the grid, on mobile data. Multiply by a video: nobody's phone can play back an 8K ProRes file, and nobody's data plan wants to try.

The fix is not "compress the original." The original is precious, it's the one artifact you cannot regenerate if you lose or degrade it. The fix is: keep the original untouched, and derive a family of smaller, format appropriate, purpose built files from it. A thumbnail for the grid. A few responsive widths for the. A modern format copy (AVIF/WebP) for browsers that support it, a JPEG fallback for the ones that don't. For video: a ladder of resolutions/bitrates so playback can adapt to the viewer's connection.

This lesson is about the shape of that pipeline, not the codec settings, not the exact tool. The pattern is the same whether you're generating thumbnails with an image library or transcoding video with a media framework: an event fires when the original lands, a worker fans out N derivative jobs, each job is idempotent so retries and re runs are safe, and nothing gets served to a user until its specific derivative is actually ready.

You already learned (Lesson 5) that a finished upload triggers an event which enqueues a job, and a state machine tracks pending becomes ready. Derivatives are what usually happens inside that job, or rather, that one job becomes many.

What's actually happening.

The core shift: one write, many reads, so pay the cost once at write time.

An original gets uploaded once. It might get read, viewed, downloaded, embedded, thousands or millions of times. Every one of those reads is an opportunity to serve exactly the bytes the consumer needs: the right pixel dimensions, the right format for that browser, the right bitrate for that connection. If you don't precompute those variants, you either (a) serve the original every time, wasting bandwidth and rendering time proportional to the number of reads, or (b) resize/transcode on the fly per request, which puts a CPU heavy operation on your request path, the exact mistake Lesson 1 taught you to avoid, just moved downstream.

So the economics say: pay the transcoding cost once, asynchronously, off the request path, and amortize it over every future read. This is identical in spirit to build once serve many caching, except the "build" step here is genuinely expensive (image resampling, video encoding) rather than cheap to repeat.

Fan out, not a pipeline of one.

A single original produces multiple derivatives, and they're independent of each other, the 320px thumbnail doesn't depend on the 1024px variant being done first. That independence is the whole design opportunity: rather than one big job that sequentially produces five outputs (slow, and a crash halfway through leaves you with partial, unclear state), you enqueue N small jobs, one per derivative, each of which can run in parallel, retry independently, and report its own completion.

One original fans out into many independent, individually retryable derivative jobs, a failure in one doesn't block or corrupt the others.

Idempotency is the property that makes fan out safe.

Async jobs get retried. Workers crash mid encode. Queues redeliver messages "at least once." If your derivative job is not idempotent, if running it twice produces two different outputs, or corrupts state, or double charges a cost, then retries become dangerous instead of safe. Idempotent means: given the same original and the same derivative spec (e.g., "320px webp thumbnail"), running the job N times produces the same result as running it once, and it's safe to run again after a partial failure.

The mechanical way to get this: derive the output key deterministically from the input. If your original lives at (content hashed or UUID named per Lesson 2), your thumbnail key might be, computed the same way every time from the same inputs and the same derivative spec version. A retried job overwrites the same key with the same (or equivalent) bytes, no duplicates, no drift, no orphaned half state. If you change your derivative spec (say, you bump JPEG quality or add AVIF support), that's a version bump in the key or in a manifest, not a mutation of the meaning of an existing key, this is the same "immutable key, new key on change" discipline from earlier lessons, applied to derived assets.
Common misconception: "Idempotent" doesn't mean "runs only once." It means "safe to run more than once." You want your derivative job to be re run able, on failure, on spec upgrade, on backfill, without that re run corrupting anything or requiring special case cleanup logic.

Derivative jobs need their own state, separate from the original's state.

Recall the pending becomes ready state machine from Lesson 5: it governs whether the original is safe to reference. Derivatives need an analogous but finer grained tracking, because "the thumbnail is ready" and "the 1080p video rung is ready" are different facts that become true at different times. A common shape: a manifest record (in your database, not in storage) per asset, listing each expected derivative and its status (pending, ready, failed) plus its key once ready. Client facing code, the builder, the video player's manifest, reads this record to know what it can safely reference right now, rather than guessing from storage listing or racing the transcoder.

Each derivative has its own lifecycle; "ready" for one variant says nothing about the others.

Images: resize is cheap ish, format conversion is where the real win is.

Resizing (resampling) a raster image to a smaller pixel size is comparatively cheap CPU work. The bigger win for real world bandwidth is format: modern formats (AVIF, WebP) typically produce meaningfully smaller files than JPEG/PNG at equivalent visual quality, because they use newer, more efficient compression techniques, but "meaningfully smaller" varies a lot by image content, so don't hang a specific percentage claim on it without benchmarking your own corpus. The practical pattern is: generate one or two modern format variants plus one broadly compatible fallback (JPEG for photos, PNG for images needing hard transparency edges), at each of a small number of responsive widths your frontend actually uses (not "every possible size", pick the breakpoints your srcset needs and stop there).

Video: a bitrate ladder, not a single re encode.

Video is different in kind, not just degree. A single video needs multiple renditions, different resolution/bitrate combinations, because playback needs to adapt to the viewer's live network conditions (adaptive bitrate streaming, e.g. HLS/DASH manifests that let the player switch rungs mid playback without a restart). This is meaningfully more expensive to produce than image derivatives: video transcoding is CPU/GPU intensive, takes real wall clock time proportional to video duration, and produces several output files (one per rung) plus a manifest tying them together. It's also where async fan out earns its keep hardest, a user uploading a 20 minute video should get an immediate "processing" state, not a blocked request.

The player picks a rung at runtime based on the viewer's bandwidth, the ladder exists so switching is smooth, not a hard reload.

"Keep the pristine original" is not optional, and it's not just about undo.

Two reasons to never overwrite or discard the original: first, derivatives are lossy and opinionated, today's thumbnail size or codec choice will look dated or wrong in two years, and if all you kept was the derivative, you can't regenerate a better one. Second, some downstream consumers (a print feature, a future ML pipeline, a legal hold) may need the original bytes exactly as uploaded. Storage cost of one original per asset is usually trivial next to the cost of losing user data irrecoverably. The lifecycle policy (Lesson 10) may eventually tier the original to cheaper cold storage, but "eventually move it" is different from "never keep it."

The workflow (copy this).
Trigger: original passes validation (Lesson 4) and is promoted out of quarantine (Lesson 6). This promotion event, not the raw upload event, is what should kick off derivative generation, so you never transcode unscanned or unvalidated content.
Look up the derivative spec for this asset type: what widths/formats for images, what rungs for video. Keep this spec as versioned config, not hardcoded per job, so you can add a format later and backfill.
Fan out: enqueue one job per derivative (per width no format pair for images, per rung for video), each carrying: source key, target key (deterministically derived), and the transform parameters.
Each job, independently:
Downloads (or streams) the original from storage.
Applies the transform (resize/re encode).
Uploads the result to its deterministic target key.
Verifies the output (non zero size, decodable, expected dimensions) before marking done, don't trust your own encoder blindly.
Updates the manifest/database row for that specific derivative: ready + key, or failed + reason.
Aggregate readiness: when all required derivatives for an asset are ready (some may be optional/best effort, like an extra format), mark the asset as fully processed. Partial readiness can still be servable, e.g., serve the JPEG fallback while the AVIF variant is still generating, as long as your client code checks per derivative status, not just "is the asset done."
Retries: a failed job re enqueues and re runs the same deterministic target key. Because it's idempotent, this is safe with no special case logic.
Serve: your / video manifest references only derivatives marked ready in the manifest, never by guessing storage layout, and never by racing the transcoder.

Produce the artifact.

Sketch (pseudocode level, not tied to a specific library) the manifest row and fan out job shape for one image asset:

Note what makes this idempotent and safe to fan out: targetKey is a pure function of, re running the same job overwrites the same key with an equivalent result. Bumping specVersion (say, you improve your resize algorithm) naturally produces new keys without touching old ones, so you can backfill without breaking currently served derivatives.

Pitfalls.
Transcoding on the request path. "Just resize it when requested and cache the result" sounds simpler, but it puts unbounded CPU work back on your serving path, the very problem Lesson 1 exists to prevent. It also means the first request for any size is always slow. Precompute the sizes you know you need.
Non deterministic output keys. If your target key includes a timestamp or a random ID, retries produce duplicate derivatives, orphaned files accumulate, and "is this ready" becomes ambiguous. Derive keys from stable inputs.
Treating the whole asset as done/not done. If your UI checks one boolean "processed" flag instead of per derivative status, a slow to generate optional format (e.g., an AVIF variant) blocks serving the fallback JPEG that's already ready. Track readiness per derivative.
Skipping output verification. Encoders can silently produce zero byte or corrupt files on edge case inputs (unusual color profiles, corrupt frames, odd aspect ratios). Verify the derivative is real before marking it ready, don't let a broken thumbnail get served as "done."
Re encoding a derivative from another derivative. Always transform from the original. Chaining transforms (resizing a resize) compounds quality loss and compounds any bug in an earlier stage into every later one.
Forgetting the fallback format. Modern formats aren't universally supported by every client/browser/OS combination. Always generate (or fall back to) a broadly compatible format so you're not choosing between "serve nothing" and "serve the multi megabyte original."
One giant job instead of fan out. A single job that sequentially produces every derivative is slower (no parallelism), and a crash midway leaves unclear partial state across several derivatives at once instead of one isolated failure.
No spec versioning. Without a version in the key or manifest, improving your transform later means either leaving old derivatives stale forever or overwriting live serving keys mid flight with a different result under the same key, both bad. Version the spec.

Terms used.
Derivative, a generated variant of an uploaded original (thumbnail, responsive size, alternate format, video rendition), distinct from the original itself.
Fan out, dispatching one triggering event into multiple independent jobs that can run and fail in parallel.
Idempotent, running an operation more than once produces the same end state as running it once; safe to retry.
Responsive variant, a derivative sized for a specific display width, used with srcset/sizes so browsers download only the pixels they'll actually render.
Modern image format, newer, more efficient image codecs (e.g., AVIF, WebP) offered alongside a universally compatible fallback (JPEG/PNG).
Bitrate ladder, a set of video renditions at different resolution/bitrate combinations, referenced by an adaptive manifest so playback can switch rungs based on network conditions.
Adaptive bitrate streaming, a video delivery approach where the player selects among ladder rungs during playback rather than committing to one file up front.
Manifest (derivative tracking), a database record per asset (or per derivative) tracking which variants exist and their readiness, distinct from an adaptive streaming manifest, though both are called "manifest."
Deterministic key, a storage key computed the same way every time from the same inputs, making regeneration and retries safe.
Spec version, a version tag on your derivative generation rules, allowing you to change future output without disturbing already served derivatives.

Going deeper.
Look up how your storage/CDN provider's image transformation at the edge offerings (if any) compare to precomputed derivatives, some let you request and get on demand, cached resizing. This can reduce the number of precomputed variants you maintain, but re introduces a request time compute step on cache misses, so understand the tradeoff before treating it as a replacement for this pattern.
Read about HLS and DASH at a conceptual level, the two dominant adaptive bitrate manifest formats, to see how a bitrate ladder is actually described to a player.
Look into perceptual quality metrics (used to pick encoding quality/bitrate targets objectively rather than by eye) if you'll be tuning transcoding settings yourself.
Investigate how your job queue handles partial batch failure and backoff, since a fan out of N derivative jobs means N independent chances to fail and retry.

Check yourself.

Q1. Why is transcoding derivatives asynchronously and ahead of time better than resizing on each request?

Answers
On request transcoding puts unbounded CPU work on the serving path (the problem Lesson 1 warns about) and makes the first request for any size slow. Precomputing pays the cost once, off the request path, amortized over every future read.
It means running the same job again (after a crash, a retry, a redelivered queue message) produces the same result rather than duplicates, corruption, or drift, essential because async jobs get retried.
Deterministic target keys derived from stable inputs (assetId, width, format, spec version), re running the job overwrites the same key with an equivalent result instead of creating a new one.
Because different derivatives (a ready fallback JPEG vs. a still generating AVIF variant) can have different readiness states; serving decisions should be made per derivative, not from one blanket "processed" flag, so a slow optional format doesn't block a ready fallback.
Because derivatives are lossy, opinionated snapshots (specific sizes/codecs) that may look wrong or outdated later, and some future consumers (better formats, print, ML, legal hold) may need the exact original bytes, which can't be reconstructed from a derivative.

Q2. What makes a derivative generation job "idempotent," and why does fan out depend on that property?

Q3. Concretely, how do you make an output storage key idempotent across retries?

Q4. Why should client code check per derivative readiness rather than a single "asset processed" flag?

Q5. Why keep the pristine original forever, even after all derivatives are generated?

TL;DR.
Keep the original untouched; generate a fan out of derivatives (sizes, formats, video rungs) from it asynchronously, off the request path.
Fan out into one independent job per derivative, parallel, individually retryable, no single point of partial failure.
Idempotency is what makes retries safe: deterministic output keys derived from stable inputs (assetId, width/rung, format, spec version).
Track readiness per derivative in a manifest/database record, not as one blanket "asset done" flag, serve what's ready now.
Images: a small set of responsive widths no a modern format plus a universal fallback covers most needs; don't over generate sizes nobody's srcset uses.
Video: a bitrate ladder (multiple resolution/bitrate renditions) plus an adaptive manifest lets playback adapt to network conditions without a restart.
Verify derivative output (size, decodability) before marking it ready, don't trust the encoder blindly.
Version your derivative spec so improving the pipeline later doesn't require breaking or silently mutating already served derivatives.
Never transcode a derivative from another derivative, always transform from the original.


Part 13. Serving Private Media At The Edge.

Serving Private Bytes at the Edge.
A CDN only helps if it's allowed to cache the thing you're protecting, so caching and access control have to be designed together, not bolted on separately.

Tier: 9/10 Serving Private Bytes at the Edge Lesson handle:

Intuition.

By this point in the ladder you have a working pipeline: files land in a bucket, get validated and scanned, and derivatives get generated (Lesson 8). Now someone actually wants to look at the photo, the video, the PDF. Millions of someones, maybe. And here's the tension that this lesson is about: the fastest way to serve bytes to the world is a CDN edge cache that never talks to your origin again after the first request, but the way you keep private media private is by checking, on every request, whether this user is allowed to see this file. Those two goals pull in opposite directions. A cache wants to say yes to everyone, forever. Access control wants to ask a question every time.

The naive instinct is to pick one. Either you skip the CDN for private media and take the origin bandwidth bill and latency hit, or you skip access control and just make the URL "hard to guess" and hope nobody shares it. Both are wrong, and both are common in production systems that were built by someone who never sat down and thought about the two problems as one problem.

The resolution is a specific architecture: you push the authorization decision to the moment a signed URL or signed cookie is minted (which your app controls), and then you let the CDN cache the response to that already authorized request, keyed so that a cached copy is only ever replayed to someone who was already found authorized in the past for that exact URL. The CDN doesn't re check permissions on cache hits, it enforces a token that your app already checked. This lesson is about how that split works, why range requests and hotlinking complicate it, and where the seams are that leak private files if you get it wrong.

What's actually happening.

Recall the shape from Lesson 2: objects live in a bucket, private by default, addressed by key. Lesson 3 covered presigned URLs for the write path, the client uploads directly to storage. This lesson is the mirror image on the read path: how does a client fetch bytes directly from storage/CDN without your app server proxying every byte, while still respecting "only user X can see this file"?

There are two families of technique, and they compose:

1. Signed URLs / signed cookies. Your app, when a user requests to view a file, checks authorization (does this session own this file, or have access via a share) and then mints a token, either a signed URL for that one object, or a signed cookie that grants access to a whole path prefix. The token has an expiry and is bound to something (an IP, a path, a time window) that makes it hard to strip and replay elsewhere. The CDN edge validates the signature on the token, it can do this without calling your origin, because the signature was computed by your app with a shared secret and the CDN can verify it the same way (or the CDN's edge compute layer holds the secret and validates it directly). Signed URLs are per object; signed cookies are broader scoped and better when a user is browsing a whole gallery or document set, because you don't have to sign every thumbnail individually.

2. Immutable URLs. This is the caching side of the same coin. Serving avatar.jpg at a URL that gets overwritten every time the user changes their avatar is a caching nightmare, CDNs and browsers will serve stale copies, or you'll disable caching entirely to be safe, which defeats the point of the CDN. The fix is the same technique you'd use for any static asset: bake a content hash or version into the key or query string (, or ), so a given URL always means the same bytes forever. Old URLs simply become unreferenced; new content gets a new URL. Immutable URLs let you cache with effectively infinite TTL, because there's no invalidation problem, there's nothing to invalidate, only new URLs to start using.

Put together: your object keys are immutable (content addressed or version suffixed), and access to them is gated by short lived signed tokens layered on top. The CDN caches the response aggressively (because the underlying bytes never change) but only serves it to requests carrying a valid, unexpired signature (because the token is what stands in for the authorization check).

Where this gets subtle is caching a request whose validity is time bound. If the CDN caches the full response body keyed by URL, and the signed URL contains an expiry, you now have two different lifetimes fighting: the CDN's cache TTL and the signature's expiry. If the CDN cache outlives the signature, you get a strange but harmless situation, an expired looking URL still serves cached content because the edge only checked the signature was once valid, not that it's valid now, if it's misconfigured to cache before validating on every hit. Correctly configured, the CDN validates the signature on every request (cheap, no origin round trip) and only serves the cached body if that validation passes, so an expired token gets a fresh 403 even though the bytes are sitting right there in cache. This is the detail that separates "I set up signed URLs" from "I set up signed URLs correctly": validation has to happen on the cache hit path, not just the cache miss path.

Range requests are the next wrinkle. Video and large PDFs are not fetched as one blob, the client (a tag scrubbing, a PDF viewer jumping to page 40) issues requests, and both your storage layer and the CDN need to honor and serve correctly, including caching ranges rather than only whole object responses. This matters for private media specifically because your signed URL/cookie validation must apply uniformly regardless of range, you cannot accidentally let range requests bypass the auth check that whole object requests get, and you cannot let the CDN serve a cached range from a different now invalid token as if it were fresh.

Hotlink defense rounds this out. Even with signing, you generally also want to prevent your signed URLs (during their valid window) from being freely embeddable on third party sites, someone could grab a currently valid signed URL for a video and embed it on their own high traffic page, and your CDN would happily serve it (the signature is valid!) while the bandwidth bill lands on you and the content leaks context free. Referer/Origin header checks at the edge, plus keeping signature lifetimes short and scoped tightly (one object, one session, short TTL), are the standard mitigations. Note this is bandwidth/abuse defense, not access control, a valid signature is still a valid signature; hotlink checks are a second, independent layer.

The app makes the authorization decision once; the CDN re validates a cheap signature on every hit instead of re asking the app.
Common misconception: "The CDN caching a private file is itself a security hole." It isn't, if the cached response is only ever served behind a valid signature check. The hole is when someone caches the response and stops validating on cache hits, or caches something keyed loosely enough (e.g., by object path alone, ignoring the signature) that any request for that path, signed or not, gets the cached bytes. Cache key design is where this bug actually lives.

Authorization itself still happens in your app, same as always: does this session own this object, is it shared with them, is their subscription active. Nothing about a CDN changes who is allowed to see a file, it changes how expensively that permission gets re checked on every byte transferred. The pattern is: expensive check (DB query, session lookup) happens once, at token mint time; cheap check (signature verification) happens on every subsequent request, at the edge, without touching your database or your app servers at all.

The workflow (copy this).
Object keys are immutable. Never reuse a key for different content. On replace (new avatar, edited document), write a new key (content hash suffix or version number) and update the reference that points to it. Old keys become orphans for lifecycle cleanup (Lesson 10), not overwrite targets.
Client requests to view a file, hits your app, not storage directly. e.g.
App authorizes: does the current session/user have permission to view object? This is a normal authorization check against your data model, ownership, share grants, org membership, subscription status.
App mints a token bound to that decision:
Signed URL for a single object: storage/CDN native signing (e.g., a signed query string with expiry + signature), scoped to one key, short TTL (minutes to a couple hours depending on use case).
Signed cookie for a whole prefix: appropriate when the user is browsing many objects under one authorized scope (e.g., all files in a project they're a member of), avoids signing every thumbnail URL individually.
App returns the signed reference (URL or sets the cookie) to the client, not the bytes.
Client fetches directly from the CDN edge using that signed reference.
CDN validates the signature and expiry on every request, cache hit or miss, before serving anything, this is the step that's easy to get wrong by caching before validating.
CDN honors / for large media, caching per range where supported, still gated by the same signature check.
CDN applies hotlink checks (Referer/Origin, tight TTLs) as a secondary bandwidth/abuse layer, independent of and in addition to signature validation.
On revoke (user removes access, deletes the file, unshares it): you cannot "unsign" an already issued token before its expiry, this is why TTLs are kept short for sensitive content, and why deletion (Lesson 10) also purges from CDN cache so a still valid looking signature has no bytes left to serve.

Produce the artifact.

Design the signed URL/cookie decision for one concrete scenario in your own system (or a plausible one: a private video sharing app). Write down, in a short doc or comment block:
Object key scheme, show one example key and confirm it's immutable (what changes when the content changes: the key, or a pointer to the key?).
Signed URL vs signed cookie, which one for this scenario, and why (single object viewed once, vs. a gallery of many objects under one grant)?
TTL choice, how long does the signature stay valid, and what's the cost of it being too long (leak/hotlink window) vs. too short (broken playback mid video, annoyed users re requesting)?
Cache key, what does the CDN key its cache entry on? (Must include enough of the URL/token to avoid serving one user's authorized cached response to a different unauthorized requester with a different or missing signature.)
Revocation story, if access is revoked right now, what's the worst case window before it's actually enforced, and is that acceptable for this content's sensitivity?

This is a design artifact, not code, the goal is forcing yourself to answer the TTL/cache key/revocation questions concretely instead of waving at "we use signed URLs" as if that's a complete answer.

Pitfalls.
Caching the response before validating the signature. The single most common way private media CDN setups leak: a misconfigured cache rule serves the cached body first and checks auth after, or caches keyed only on the path so any signature (or none) matches a cache hit.
Mutable URLs with long cache TTLs. Set a long TTL on a URL whose content can change and either (a) users see stale content forever, or (b) you're forced to keep TTLs short everywhere and lose the caching benefit. Immutable keys sidestep this entirely, solve it at the naming layer, not the cache config layer.
Signed cookie scope too broad. A cookie signed for "this org's whole file prefix" is convenient but means a stolen cookie exposes everything under that prefix, not one file. Match scope to blast radius you're willing to accept.
No revocation plan for long TTL tokens. If someone unshares a file, a previously issued signed URL with two more hours of validity still works. For most content this is an acceptable tradeoff for a short TTL; for genuinely sensitive content (legal documents, health records) it may mean TTLs need to be minutes, not hours, or you need an edge side revocation list, which most CDNs make slow/expensive to update per request.
Ignoring range requests in the auth path. Building signed URL logic that works for curl fetching a whole file, then discovering video scrubbing or PDF pagination breaks because range requests weren't tested through the same signing/validation path.
Treating hotlink defense as access control. Referer checks stop casual embedding, not a determined attacker who can spoof headers, they're bandwidth/abuse hygiene, not a substitute for signature expiry.
Signing URLs for objects that were never validated. If Lesson 4/6's validation and scan pipeline hasn't promoted an object out of quarantine, don't let a signed URL flow accidentally make quarantined bytes reachable, the "ready" state check belongs in the authorization step (step 3), not just at upload time.
Forgetting the CDN cache on delete. Deleting the object from origin storage doesn't retroactively evict CDN edge caches; a deleted file can keep serving from cache to anyone still holding a valid looking signed URL until TTL expiry or explicit cache purge (tie in to Lesson 10's deletion cascade).

Terms used.
CDN (Content Delivery Network): A geographically distributed network of edge servers that cache and serve content close to the requester, reducing latency and origin load.
Edge: A CDN server physically/network close to the end user, as opposed to your "origin" (your storage/app server).
Signed URL: A URL containing a cryptographic signature (and usually an expiry) proving that a specific authority (your app) approved access to that specific resource, valid until it expires.
Signed cookie: Like a signed URL but scoped as a cookie covering a path prefix, so one grant covers many requests/objects without re signing each one.
Immutable URL: A URL guaranteed to always resolve to the same bytes for its lifetime, usually via a content hash or version token embedded in the key, enables indefinite cache TTLs with no invalidation problem.
Cache key: The set of request attributes (path, query params, headers) a cache uses to decide whether two requests are "the same" and can share a cached response. Getting this wrong is the primary source of private cache serves wrong user bugs.
TTL (Time To Live): How long a cached entry or a signed token remains valid before it must be refreshed/re validated.
Range request: An HTTP request (Range header) asking for a byte subrange of a resource rather than the whole thing, answered with; essential for video scrubbing and large file viewers.
Hotlinking: Third party sites embedding/linking directly to your hosted media, consuming your bandwidth and serving your content out of its original context.
Cache invalidation/purge: Explicitly telling a CDN to discard a cached entry before its TTL expires, typically needed on delete or emergency content takedown.
Origin: The authoritative source (your object storage / app server) that a CDN falls back to on a cache miss.

Going deeper.
Read your CDN provider's documentation on signed URLs vs. signed cookies for private content, the exact signing algorithm, header names, and cache key configuration differ enough between providers (and change over time) that this lesson deliberately stays provider agnostic; verify current specifics before implementing.
Look up how your storage/CDN provider handles Range requests and partial content caching specifically, some cache range slices independently, others cache the whole object and slice at serve time, which changes cost and latency tradeoffs.
Read up on Web Application Firewall (WAF) or edge compute options (running small validation logic at the edge itself) if your provider supports it, this is often where the signature validation on every hit logic actually lives in production systems.
Revisit Lesson 2 (Bucket Model) for the private by default posture this lesson builds on, and Lesson 10 (Lifecycle) for what happens to CDN caches and signed references when objects are deleted.

Check yourself.

Q1. Why can't the CDN just re run your app's full authorization check on every cache hit?

That would mean every request, including cache hits, round trips to your app server and database, which defeats the purpose of caching at the edge (and reintroduces the origin load problem this whole lesson exists to avoid). Instead, the expensive check happens once when the app mints the signed URL/cookie; the CDN only re validates a cheap cryptographic signature on every hit.

Q2. What problem do immutable URLs solve that plain long cache TTLs don't?

A long TTL on a mutable URL (same URL, changing content) means stale content gets served for the TTL duration whenever the underlying file changes. An immutable URL (new content = new key) has no staleness problem at all, a given URL always means the same bytes, so the TTL can be effectively infinite with no invalidation needed.

Q3. Why is caching before validating the signature the most dangerous misconfiguration in this whole design?

If the cache serves a cached body before checking whether the current request's signature is valid, an expired or unauthorized request can still receive a previously cached response, silently defeating the access control the whole signed URL scheme was built to provide, while looking like everything is working correctly.

Q4. A signed cookie and a signed URL both grant access, what's the actual tradeoff between them?

A signed URL is scoped to one object and is simple to reason about but has to be minted per object, which is heavy if a user is browsing many objects at once (e.g., a gallery). A signed cookie covers a whole path prefix in one grant, which is efficient for browsing many objects, but widens blast radius, a stolen cookie exposes everything under that prefix, not just one file.

Q5. You revoke a user's access to a file, but they can still view it for two more hours. Is that a bug?

Not necessarily, it's the expected consequence of a signed URL/cookie's TTL not yet expiring; revocation isn't instantaneous unless you build an edge side revocation check, which most CDNs make slow/expensive per request. Whether the delay is acceptable depends on content sensitivity: fine for casual media, likely unacceptable for legal/health records, which argues for much shorter TTLs on sensitive content rather than assuming revocation is immediate.

TL;DR.
Private media serving splits into two problems that must be designed together: caching (CDN wants to say yes forever) and access control (auth wants to check every time).
Resolve it by having the app make the authorization decision once, at token mint time; the CDN then only re validates a cheap signature on every subsequent hit, no origin round trip needed.
Signed URLs scope to one object; signed cookies scope to a path prefix, pick based on whether the user is viewing one file or browsing many under one grant.
Immutable URLs (content hash or version in the key) eliminate the cache staleness problem entirely, enabling long/infinite cache TTLs with no invalidation headaches.
The most dangerous misconfiguration: caching a response before validating the signature, or keying the cache too loosely, either lets an unauthorized or expired request receive previously cached private bytes.
Range requests (video scrubbing, PDF paging) must go through the same signature validation as whole object requests, don't let partial content paths become an auth bypass.
Hotlink defense (Referer/Origin checks, short TTLs) is bandwidth/abuse hygiene, not a substitute for signature expiry, a valid signature is still valid regardless of who's embedding it.
Revocation isn't instant, a signed token remains valid until its TTL expires; match TTL length to how sensitive the content is and how bad a stale access window would be.
Deletion must purge the CDN cache, not just the origin object, otherwise a deleted file can keep serving from edge cache to anyone with a still valid looking signed reference.


Part 14. Lifecycle Cost And The Whole System.

Lifecycle, Cost, and the Whole System.
Files don't just get created, they age, get abandoned, get deleted, and get billed for every byte that ever leaves your bucket, and the system that handles all of that gracefully is the one that doesn't wake you up at 3am.

Tier: 10/10 Lifecycle, Cost, and the Whole System Lesson handle:

Intuition.

Every lesson before this one was about getting a file in: presigned URLs to skip your server, validation to not trust the client, events and jobs to process it, quarantine to not get owned, multipart for big files, derivatives for different contexts, and signed CDN URLs to serve it back out. That's the happy path, and it's maybe 60% of the actual work.

The other 40% is what happens after the upload succeeds, and it's the part most teams skip until it bites them. A user uploads a video, abandons the upload halfway, and now there's an orphaned multipart upload burning storage forever. A user deletes their post, but the images referenced by it live on in the bucket, un billed for in anyone's mental model until the invoice arrives. Two users upload byte identical files and you store both, twice. Nobody notices any of this because storage doesn't crash, it just quietly gets bigger and the bill quietly gets bigger with it, dominated not by storage itself but by the bytes leaving through the CDN. And when something does go wrong, a stuck job, a missing derivative, a spike in egress, there's no dashboard telling you which stage of the pipeline broke.

This lesson is the "whole system" lesson: you've built all the pieces, now you have to run them as a system that ages gracefully, costs a predictable amount, and tells you when it's sick. Think of it as the difference between building a car and being responsible for a fleet, the fleet has maintenance schedules, fuel budgets, and a dashboard, not just an engine.

What's actually happening.

Four separate but related problems live under "lifecycle and cost," and it's worth naming them precisely because each has a different failure mode:

1. Lifecycle rules, storage that manages its own aging. Not everything you store should live forever at the same cost. A quarantine object that never got promoted after 24 hours is garbage. A video original that hasn't been accessed in a year might belong in cold/archive storage instead of hot storage. Object storage systems let you attach rules to a bucket or key prefix that say "after N days, do X" (transition storage class, or delete), this runs automatically, off your infrastructure, so you don't need a cron job babysitting it.

2. Orphan reaping, cleaning up what the happy path never got to. Every "async" step in your pipeline (upload becomes event becomes job becomes derivative) has a way to get abandoned partway: an incomplete multipart upload where the client vanished before completing it, a job that got dropped from the queue, a quarantine object whose scan never ran because the worker crashed. None of these show up as errors, they show up as silence. You need something that periodically asks "what's been sitting half finished for too long?" and cleans it up.

3. Deletion cascade, deleting the thing users think they deleted. When a user deletes a post with an attached photo, deleting the database row is not the same as deleting the file. If you don't explicitly cascade the delete to storage (the original and every derivative and anything referencing it), you get storage that grows monotonically forever, decoupled from what any user thinks exists. This is the single most common lifecycle bug: delete logic that was designed before derivatives and CDN caching existed, and never got extended.

4. Cost model, understanding what you're actually paying for. New engineers assume storage is the expensive part. In systems that serve files to users, egress (bytes leaving the storage provider's network, typically through a CDN) is usually the dominant cost, not storage at rest. A million users streaming a 50MB video costs vastly more in egress than storing that video costs in a year. This reframes almost every earlier decision: a CDN in front of storage isn't just a performance feature, it's a cost control, because CDN cache hits serve from edge (cheap) instead of hitting origin storage egress (expensive) on every request. Dedup (storing one copy of byte identical content instead of N) helps storage cost; it does nothing for egress cost, which scales with views, not with copies stored.

Put together, these four problems compose into "the whole system": upload happy path (Lessons 3 8) becomes serving path (Lesson 9) becomes and now the aging, cleanup, and economics that keep the first two sustainable over months and years instead of just working in the demo.

Everything that isn't explicitly cleaned up becomes a permanent, silent line item on your bill.
Common misconception: "Deleting the database record deletes the file." It doesn't, the database row and the storage object are two independent systems connected only by the code you wrote to keep them in sync. If that code has a bug, forgets a derivative, or just doesn't exist yet because derivatives were added after the delete endpoint was written, the file lives on in storage, fully billed, referenced by nothing.

The workflow (copy this).

This is less a linear procedure and more a checklist of systems to have in place, roughly in order of how painful their absence is.

1. Deletion cascade, make delete actually mean delete.
Whenever a record that owns a file is deleted (a post, a user, an attachment), the deletion handler must:
Delete the original object.
Delete every derivative (thumbnails, transcodes, responsive variants), this means your data model needs to know what derivatives exist for a given original (see Lesson 8's fan out, track derivative keys, don't just glob guess them later).
Purge or invalidate any CDN cache entries for that key (otherwise a "deleted" file keeps being served from edge cache until it naturally expires).
Handle the ordering: soft delete the database record first (so the app stops referencing it), then delete storage asynchronously via a job, don't do synchronous storage deletes in the request path, for the same "don't block on someone else's infra" reason you never bufferred uploads through your app server.

2. Lifecycle rules on the bucket, let the storage system age things for you.
Configure rules (most object storage providers support this natively, no code required) for at least:
Abort/delete incomplete multipart uploads after a TTL (e.g., 1 7 days), this alone prevents a surprisingly common source of silent storage growth.
Delete quarantine prefix objects after a short TTL (24 48h) if they were never promoted, belt and suspenders alongside your own reaper, since a scan worker can die.
Transition old, cold originals to a cheaper storage class after N days of no access, if your provider supports access based rules and your data has a genuine "hot then cold" access pattern (user uploaded photos viewed once at upload and rarely again are a good fit; frequently re served content is not).

3. Orphan reaping job, the sweep for everything a rule doesn't catch.
A scheduled job (hourly or daily, depending on volume) that asks: "what's inconsistent between my database and my storage?" Concretely:
Objects in storage with no corresponding "ready" database record older than some grace period (failed or abandoned pipeline runs).
Database records marked "ready" with no corresponding object in storage (a delete that ran against storage but not the DB, or a race condition), these should alert, not silently self heal, because they mean users are seeing broken media.
Jobs in the pending to ready state machine (Lesson 5) stuck in "pending" past a timeout, retry once, then alert.

4. Cost observability, know what you're spending before the invoice tells you.
Track egress separately from storage cost; if your provider's billing dashboard doesn't split them clearly, tag or bucket separate traffic so you can.
Monitor CDN cache hit ratio for your media paths specifically, a dropping hit ratio (e.g., from cache headers regressing, or a change in URL structure that broke immutability) silently multiplies your origin egress bill.
Alert on storage growth rate, not just absolute storage size, a sudden change in the growth slope is usually the first visible symptom of a broken deletion cascade or a reaping job that stopped running.

5. Dedup (optional, do this last, only if you've measured it matters).
If users frequently upload byte identical content (common in some apps, rare in others), hash the content (e.g., SHA 256) after upload and before promoting, and if a matching hash already exists, point the new record at the existing object instead of storing a second copy. This needs reference counting (don't delete an object until nothing points to it anymore) which adds real complexity, only take this on if storage cost, not egress cost, is actually your bottleneck, since dedup does nothing for egress.

The reaper exists specifically to catch the delete job failures nothing else will notice.

Produce the artifact.

Write a one page lifecycle and cost runbook for a hypothetical (or real) file upload feature you own or are designing. It should answer, concretely:
Deletion map, list every place a "delete" can be triggered (user deletes post, user deletes account, admin takedown, etc.) and for each, what storage objects must be deleted (original + which derivatives) and whether that's currently implemented, async, and CDN purge aware.
Lifecycle rules, what bucket level rules exist or should exist (incomplete multipart TTL, quarantine TTL, cold storage transition), with actual TTL numbers you'd choose and why.
Reaper job spec, what it checks, how often it runs, what it does on a mismatch (delete vs alert), and who gets paged.
Cost model, one paragraph, in your system, is cost dominated by storage at rest or egress? What's the biggest lever you have to reduce it (CDN cache hit ratio, storage class transitions, dedup, egress reduction via smaller derivatives)? Be honest if you don't have the numbers, "I'd instrument X to find out" is a legitimate answer for this artifact; do not invent a percentage.
One dashboard tile you'd add tomorrow if you could add exactly one, and why it's the highest leverage piece of observability you don't currently have.

This is deliberately not code, it's the operational thinking that a senior engineer applies once the feature is "done" and now has to survive in production for years.

Pitfalls.
Treating "upload works in the demo" as "the feature is done." The demo never runs long enough to show orphaned multipart uploads, abandoned quarantine objects, or a growing storage bill. Those show up in month 3, not day 1.
A delete endpoint written before derivatives existed, never updated when derivatives were added. This is the single most common way deletion cascades silently rot: someone adds thumbnail generation in Lesson 8's style months after the delete endpoint shipped, and nobody goes back to teach delete about the new derivative keys.
Assuming storage cost is the main cost. Optimizing storage class or adding dedup while ignoring a low CDN cache hit ratio is optimizing the wrong line item, egress usually dwarfs storage at rest for anything serving files to real users.
Synchronous storage deletes in the request path. Deleting a large original plus N derivatives plus purging CDN cache is multiple network calls to someone else's infrastructure, exactly the "don't block your server on other people's I/O" lesson from Lesson 1, now applying to the exit path instead of the entry path.
A reaper that silently auto deletes ambiguous cases. If the database says an object should exist and storage doesn't have it, that's a user facing bug (broken image), the reaper should alert a human, not quietly "clean up" by deleting the now dangling database reference, because that hides the bug that caused it.
No alerting on storage growth rate. Absolute storage size is a lagging, noisy signal. A sudden change in the growth slope is the earliest cheap signal that a delete cascade or reaping job broke.
Dedup without reference counting. If two records point at one object and you delete based on "does any record reference this," a naive implementation that just checks the record being deleted will delete an object still in use by someone else. Dedup is only safe with real reference counts, and it's genuinely extra complexity, don't add it speculatively.
CDN cache not purged on delete. Because Lesson 9 taught you to prefer immutable, long lived cache headers for performance, deleting the origin object doesn't remove it from edge caches, a "deleted" file can keep serving from CDN edges until the cache entry naturally expires, unless you explicitly purge or invalidate.

Terms used.
Lifecycle rule, a policy attached to a storage bucket or key prefix that automatically transitions or deletes objects after a condition (age, access pattern) is met, without custom code.
Orphan, a piece of state (a storage object, a database record, an in progress job) left behind by a pipeline stage that was abandoned or failed partway, with nothing pointing to it or nothing referencing it anymore.
Reaper / sweep job, a scheduled background job that finds and cleans up (or alerts on) orphans and other inconsistencies between systems that are supposed to stay in sync.
Deletion cascade, the full chain of deletes that must happen when a user facing "delete" action fires: database record, storage original, every derivative, and CDN cache invalidation.
Egress, data leaving a storage or CDN provider's network to a client; typically billed per byte and, for file serving systems, typically the dominant cost driver.
Storage class / storage tier, a pricing/performance tier for stored objects (e.g., frequently accessed "hot" tier vs. cheaper, slower to retrieve "cold"/archive tier), chosen per object or via lifecycle rule based on access pattern.
Cache hit ratio, the fraction of requests a CDN serves from its edge cache versus forwarding to origin storage; directly controls how much egress cost you pay at the origin.
Dedup (deduplication), storing one copy of content that's byte identical across multiple uploads/records instead of one copy per upload, usually via content hashing, and requiring reference counting to know when it's safe to delete.
Reference counting, tracking how many live records point at a shared storage object, so it's only deleted once the count reaches zero.
Incomplete multipart upload, a multipart upload (Lesson 7) that was started but never completed or aborted; most object storage providers bill for the parts already uploaded until it's cleaned up.
Observability (in this context), dashboards, metrics, and alerts specifically for the upload pipeline's health: queue depth, job failure rate, cache hit ratio, storage growth rate, and reaper findings.

Going deeper.
Read your storage provider's documentation on lifecycle/bucket policies and object versioning interactions, versioning (keeping old versions of an overwritten object) has its own lifecycle implications and can silently multiply storage cost if lifecycle rules aren't also applied to old versions.
Look into your CDN provider's cache invalidation/purge API and its latency characteristics (instant vs. eventually consistent), this determines how strict your deletion to actually gone SLA can be.
If your system is large enough to consider dedup, research content addressable storage patterns (storing objects keyed by their content hash rather than an arbitrary key), it makes dedup close to free structurally, at the cost of needing a separate mapping from "logical name" to "content hash key."
Explore your cloud provider's cost allocation/tagging tools so storage and egress for your media pipeline show up as their own line items instead of being buried in an undifferentiated bill, you cannot manage what you can't see broken out.

Check yourself.
A user deletes their profile photo. The database record disappears immediately, but three months later you notice the original file and its five derivatives are still sitting in the bucket, still being billed. What's the most likely root cause, and where in the system would you look first?
Why does adding a CDN in front of your storage reduce egress cost, when the CDN itself is also serving bytes to the client? What has to be true (which metric) for it to actually save money?
Your orphan reaper finds a database record marked "ready" with no matching object in storage. Should it delete the database record automatically to "clean up," or do something else? Why?
You're asked to add content deduplication to cut storage costs. Your metrics show storage at rest is 2% of your monthly cloud bill and egress is 85%. Is dedup a good use of engineering time right now? What would you propose instead?
What's the difference between a lifecycle rule and a reaper job, and why do you need both instead of just one?

Answers
Almost certainly a deletion cascade gap: the delete endpoint deletes the database record but was never updated to also delete the derivatives (or even the original) in storage, likely because derivatives were added to the system after the delete endpoint was written. Look at the code path triggered by the delete action and check whether it references storage deletion at all, and whether it enumerates derivative keys or only the original.
The CDN serves repeat requests for the same object from its edge cache without going back to origin storage each time, so origin egress (the expensive, billed per byte leg from your storage provider) only happens on cache misses. This only saves money if the cache hit ratio is high; a CDN with a low hit ratio (e.g., because cache headers aren't set for long/immutable caching) still forwards most requests to origin and adds the CDN's own egress cost on top, potentially costing more, not less.
Alert a human rather than auto deleting the database record. A "ready" record with no matching storage object usually means a real bug (a failed or partial delete, a race condition, a botched migration) that is currently serving a broken image or file to a user. Silently deleting the dangling reference hides the underlying bug instead of fixing it, and could also delete a record for a legitimate but transient replication delay in storage.
No, dedup only reduces storage at rest cost, and that's already a small fraction (2%) of the bill. The 85% egress cost is the actual lever; time is better spent on raising CDN cache hit ratio, checking whether cache headers are actually immutable/long lived, verifying derivatives are appropriately sized for their contexts (not serving full resolution originals where a thumbnail would do), and checking whether any misconfiguration is causing unnecessary origin round trips.
A lifecycle rule is a proactive, provider native policy that runs automatically based on simple conditions (age, access pattern) without your code being involved, reliable but limited to what the storage provider can express (mostly time based rules on a single bucket/prefix). A reaper job is your own code that can check cross system consistency (does this database record's object actually exist in storage? is this job stuck?) that no bucket level policy can know about, because it requires comparing storage state against your application's database. You need both: lifecycle rules handle the simple, high volume, "just clean this up after N days" cases cheaply and reliably; the reaper catches the cross system inconsistencies and genuine bugs that only your application logic understands.

TL;DR.
Upload happy path (presign becomes validate becomes event becomes job becomes derivatives becomes serve) is maybe 60% of the work; lifecycle, cleanup, and cost are the other 40%, and they're what fails silently in production over months, not in a demo.
Deletion cascade: deleting a database record does not delete the file, you must explicitly delete the original, every derivative, and purge CDN cache, and this logic rots easily when derivatives get added after the delete endpoint was written.
Lifecycle rules (bucket level, provider native): auto delete incomplete multipart uploads, auto expire unpromoted quarantine objects, auto transition cold originals to cheaper storage classes.
Orphan reaping: a scheduled job that finds mismatches between your database and storage (and stuck pending jobs) that lifecycle rules can't catch, should alert on ambiguous cases, not silently self heal by deleting them.
Cost is usually egress dominated, not storage dominated, a CDN in front of storage is a cost control as much as a performance feature, and cache hit ratio is the metric that determines whether it's actually saving you money.
Dedup only helps storage cost, not egress; needs reference counting; only worth building if storage at rest is genuinely your bottleneck.
Watch storage growth rate, not just absolute size, a slope change is the earliest cheap signal that a delete cascade or reaper stopped working.
Never do synchronous, blocking storage/CDN deletes in the request path, cascade deletes are async jobs, same reasoning as never buffering uploads through your app server.


Part 15. Debug.

File Uploads & Media: Debugging at Staff Level.
Debugging a pipeline whose failures are mostly silent, where the upload succeeds, the user is happy, and the file just quietly never becomes real.

Most bugs in this domain do not announce themselves. In a normal request/response system, a failure throws, logs, and returns a 500 you can point at. Here, the byte transfer happens on a path your code isn't standing in, the work happens asynchronously across workers you didn't watch, and the serving happens at an edge you don't control per request. So the characteristic failure isn't a crash, it's an absence: a file that uploaded fine and simply never appeared, a thumbnail that never generated, a private link that shouldn't have worked but did. Staff level debugging here is less about reading stack traces and more about knowing the pipeline's shape well enough to ask "which seam swallowed this silently?", and having wired, ahead of time, the state that lets you answer.

How this layer fails.

The failures cluster into families, each rooted in a specific property of the direct upload architecture:
The silent gap (dropped signal). The client uploads directly to storage, so your app learns of completion only via a storage event or a client callback. If the event never fires, never enqueues, or the callback never arrives, the bytes sit in the bucket with no pending row ever advancing and no error anywhere. The file is real; your system doesn't know it exists.
The stuck file (wedged state). The upload landed and a job started, but a stage failed to complete, the scanner is unreachable, a transcode OOM'd, a derivative job threw. The file parks below ready and, correctly, is never served. The bug looks like "missing file"; the reality is "file arrested mid pipeline."
The trust failure (spoofed input). Every client declared fact, filename, extension, content type, is attacker controlled. When validation trusts a label instead of the magic bytes, you accept the wrong thing: an executable wearing, an SVG full of script, a decompression bomb whose encoded size looked tiny. The symptom shows up later, at serve time or in a wedged processor.
The serving context failure (headers and origin). The browser's behavior is dictated by the headers you serve and the origin you serve from. A permissive content type invites rendering where you wanted a download; serving active content (HTML/SVG) from your app's own origin turns an upload into stored XSS running in your session context.
The staleness failure (cache). The CDN caches by a cache key and holds by. Overwrite an object in place under a stable URL and the edge keeps serving the old bytes, "I updated it and nothing changed." A cache key that ignores a distinguishing param serves the wrong object from cache.
The access split failure (signed URLs). Private media access has two halves in two places: authorization in your app at issue time, enforcement at the edge on the signature. A 403 (or a leak) is always one half or the other misbehaving, and conflating them is the classic time sink.
The cost/orphan failure (accrual). Nothing crashes; the bill grows. Abandoned multipart parts, derivatives whose originals were deleted, uploads stuck in pending, cold objects never transitioned, each accrues silently until the billing explorer surprises someone.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault to a region or rules a whole region out, cheaply, before you invest in the expensive checks.

First: read the file's state, not its bytes. Because everything hangs off the machine, the state field answers "where did this die?" faster than anything else. pending with no advance means the completion signal never landed (silent gap family). Stuck in scanning or processing means a specific stage owns it. No row at all means the request to begin the upload never happened, or the record was never written. You start here because it partitions the entire problem space in one query, and it only works if you persisted state as first class data (see the tools guide's Setup section).

Second: confirm the bytes exist and are what you think. Now go to the object store and check the key your row references. Present? Right size? What's the stored content type? This distinguishes "the upload failed" from "the upload succeeded but the pipeline stalled", two completely different investigations. If the bytes aren't there but the row says uploaded, you have a lying signal. If they're there but the pipeline never ran, you have a dropped event.

Third: follow the signal, not the file. If state and bytes disagree with what downstream did, walk the event becomes queue becomes worker chain in order: did the storage event fire, did it reach the queue, did a worker consume it, did the worker error or dead letter. This is third, not first, because the previous two steps tell you whether you even need to, if the file made it to ready and the bug is at serve time, the whole ingestion chain is irrelevant and you'd have wasted the time.

The discipline is that each step is a cut, not a guess. You are not poking at plausible culprits; you are halving the pipeline with each look until the fault has nowhere left to hide.

Localizing the fault, bisection in a pipeline.

The pipeline is a line, which is a gift: a line bisects cleanly. The master question is always "is the fault before or after this point?" and you have natural cut points built into the architecture.
Bisect at the app boundary. The single most valuable cut in the whole domain: did the bytes cross your server or not? A direct to storage upload that fails in the browser leaves nothing server side, so if your logs and job dashboard are empty, the fault is upstream of your app entirely (client, CORS, presigned scope) and you go to the browser Network tab. If there's a pending row, the client at least reached your API, and the fault is at or after the presign.
Bisect at the state machine. Each state is a checkpoint. The file's current state says every transition below it succeeded and the one out of it is where it's stuck. You never re investigate the stages it already cleared.
Bisect at the object store. The stored object is the "before/after" line between ingestion and serving. If the object in the bucket is correct (right bytes, right content type) but the user gets something wrong, the fault is after storage, serving, CDN, headers, signing. If the stored object is itself wrong, the fault is before, validation or processing wrote garbage. This one cut separates the two biggest regions of the domain.
Bisect the fan out. When derivatives are wrong, don't debug "the pipeline", pick one derivative key and check it against its deterministic naming function. Is the object missing (job never ran), present but wrong (transform bug), or duplicated (idempotency bug)? Each answer points at a different stage.
Reproduce outside the pipeline. Pull the pristine original and run the single suspect transform by hand (ffprobe/ffmpeg, libvips/ImageMagick, exiftool). If it fails in isolation, the bug is the transform or the input; if it succeeds, the bug is the orchestration, the wrong parameters, the wrong input object, or the worker's resource limits.

The hard bugs.

These are the ones that eat afternoons. Each has a signature and a cornering technique.

The double processing race (at least once bites). The queue guarantees at least once delivery, which means the same completion event can be delivered twice and two workers can process one file concurrently. Symptoms: duplicated derivatives, a thumbnail generated twice under two keys, a counter incremented twice, or two workers racing to promote the same object with the last writer winning garbage. How a staff engineer corners it: stop trying to prevent double delivery (you can't) and instead prove the stage is idempotent, key every derivative deterministically from the original's identity plus the transform params so a re run overwrites the same key, and make promotion a conditional/compare and set rather than a blind write. The tell that it's this bug and not another: it only appears under load or retries, and the duplicate keys differ by a timestamp or random suffix that shouldn't be in a deterministic key.

The orientation heisenbug (works for you, sideways for them). A photo renders upright in your test but sideways in production, or vice versa. The cause is the EXIF orientation flag: the pixels are stored one way, and a metadata tag says "rotate on display." Strip EXIF naively and you delete the tag without baking in the rotation, so the image renders sideways; different viewers honor the tag differently, so it "works on my machine." How a staff engineer corners it: probe the original's EXIF, confirm an orientation tag exists, and verify the processing step applies the orientation to the pixels before stripping the metadata. The signature is that it's input dependent, only photos from certain phones, in certain orientations, misbehave.

The prod only presign failure (environment skew). Uploads work locally and fail in production, or vice versa, with the store refusing an otherwise valid looking request. The usual roots: CORS configured for the dev origin but not prod, clock skew making a freshly signed URL look already expired, a content type the client sends that doesn't match what the signature pinned, or region/credential mismatches between environments. How a staff engineer corners it: read the actual refused request in the browser Network tab against the presigned scope, side by side, the store rejects on the specific condition it was given, and the mismatch is right there (wrong header, expired on arrival, wrong origin in the preflight). Don't debug the happy path; debug the exact request that got refused.

The stale cache ghost (immutability violated). You fixed and re uploaded a file, and users still see the old one, sometimes some users, on some edges, for an unpredictable while. The cause is overwriting an object in place under a stable URL that the CDN cached with a long TTL. How a staff engineer corners it: confirm whether the URL is content addressed/versioned. If it isn't, that's the root cause, not a purge you forgot, the fix is a URL scheme where changed content produces a new URL, so the edge never has an opportunity to serve stale bytes. Purging is triage; the design fix is immutability. The tell: inconsistency across users or over time rather than a uniform wrong answer, because edges expire independently.

The leaked link puzzle (bearer token reality). A private file is reachable by someone who shouldn't have it, and the CDN logs show a perfectly legitimate looking hit. The cause is that a signed URL is a bearer token, anyone holding an unexpired one is authorized by definition, and the edge validated the signature exactly as designed. How a staff engineer corners it: separate authorization (your app, issue time) from enforcement (edge, on signature). The edge did its job; the question is who got issued the URL and how long it lived. Read the expiry first, if leaked links work for hours, the containment control (short expiry) is the actual defect, not the leak itself.

False trails.

These symptoms reliably point people at the wrong cause. Knowing them saves the afternoon.
"The upload is broken" when nothing reached your server. A browser side failure (CORS, a bad presigned scope) leaves your logs and job dashboard empty, which tempts people to hunt server bugs that don't exist. Empty server side telemetry for a "failed upload" is itself the clue: the fault is upstream of your app. Go to the client.
"The content type is wrong, so validation is broken." The content type the browser receives can be rewritten by the CDN or a serving layer after storage. The stored object may be perfectly correct. Check the stored content type before blaming validation, you may be debugging a serving header override, not an ingestion bug.
"It's a caching bug, purge it." Reaching for invalidation treats the symptom and hides a cache key bug (two distinct responses sharing a key) or a missing immutability design flaw. If purging "fixes" it and it comes back, it was never a purge problem.
"The virus scanner is down" because files are stuck in scanning." Often the scanner is fine and the file is simply unscannable, too large, encrypted, malformed, and your pipeline lacks a distinct outcome for that, so it hangs instead of routing to review. The stuck state is a missing branch, not a dead service.
"The transcoder is buggy" for a sideways image. Orientation is metadata, not a resize defect. People rewrite working resize code chasing a bug that lives in one EXIF tag.
"We're storing too much, storage is expensive." Storage at rest is usually cheap; the bill is almost always egress. Optimizing storage class while egress burns is polishing the wrong lever. Slice the bill by usage type before touching anything.
"The signature is invalid" on a private media 403. Half the time the signature is fine and your app authorized the wrong thing, or the expiry was too short and the URL died in transit. "Invalid signature" points at the edge; the fault is often at issue time.

When to stop debugging.

The staff judgment that separates a calm incident from a bad one is knowing that root cause is not the goal during an incident, stability is. You stop root causing and start stabilizing when: users are being actively harmed (serving unscanned or malicious content, exposing private files, corrupting derivatives), when the pipeline is backing up unboundedly, or when the bill is actively hemorrhaging. In those moments, mitigate first.

The mitigations are mostly gates and rollbacks you designed in advance:
Stop serving the bad thing. The ready gate is your friend: if a bad batch got promoted, demote it, pull the affected objects back below ready so nothing is served while you investigate. For a suspected malicious content leak, block at the serving layer immediately; a header or a serving domain block turns "executing in the browser" into an inert download in seconds.
Shed load before you fall over. If a burst or a wedged transcoder is drowning the workers, engage backpressure, pause intake or cap concurrency so the system queues instead of collapsing. A degraded upload experience beats a down one.
Roll back the change, not the data. If a deploy broke the pipeline, revert the code; the pristine originals are untouched by design, so you can re derive everything once the fix lands. This is why you always keep the original, it makes the derivative layer disposable and rollback cheap.
Kill the money leak. For runaway egress (a hotlinking site, a retry storm), tighten hotlink defenses or invalidate the leaking signed URLs now; root cause the source after the meter stops spinning.

Preserve evidence while you stabilize. The discipline that makes this safe: quarantine, don't delete. Move suspect objects to a held location rather than destroying them, so you can still inspect the exact bytes that caused the incident. Snapshot the state machine rows and job records for the affected files before you replay or repair them, replaying a dead letter batch is powerful but it overwrites the evidence of why they dead lettered. Capture the failing request or the leaked URL verbatim. The goal is to be able to reconstruct the failure calmly tomorrow, from artifacts you saved, rather than from memory of a stressful hour. A staff engineer leaves an incident with the fire out and the forensics intact.

See also.
Tools, the instrument panel these diagnoses are read from.
The route up (concepts), the 10 rung ladder whose failure surface this playbook covers.
L05, From Upload to Event to Job, the state machine and at least once realities behind the stuck file and race bugs.
L09, Serving Private Bytes at the Edge, the auth vs enforcement split behind the 403 and leaked link puzzles.
Background jobs, dead letter queues, retries, and idempotency in depth.
Incident response, the mitigate first, preserve evidence discipline generalized.
Owasp Top 10, the served file XSS and untrusted input threats this domain inherits.


Part 16. Tools.

File Uploads & Media: Tools.
The staff engineer's instrument panel for a system whose defining rule is that your app server never touches the bytes.

The hard part of this domain is that the work happens where you aren't standing. The client uploads straight to storage, the store fires events, background workers scan and transcode, and a CDN serves from the edge, and your request handler is present for almost none of it. So your instruments are not a debugger you attach to one process. They are a spread of consoles, log streams, and inspectors positioned along a pipeline, and the skill is knowing which pane answers which question. This page is that map: what each instrument actually tells you, how a staff engineer wields it past the tutorial, the one power move, and, just as important, the blind spot, the thing it will quietly refuse to tell you.

The toolbox at a glance.

Core tools, deeply.

Object store console + storage metrics.

What it is. The web console and CLI for your bucket, plus the metrics the provider emits about it. This is ground truth for the one question that reorganizes every upload investigation: do the bytes exist, and what are they? Every object carries its key, size, storage class, and the stored, the label that later decides whether a browser renders or downloads it.

How a staff engineer actually uses it. Not to browse a folder tree, object storage has no real directories, only keys that look hierarchical via slashes. A staff engineer navigates by key prefix, because the key scheme is the query language: versus a prefix versus a quarantine prefix tells you at a glance which stage of the state machine an object belongs to. The move is to confirm three facts fast, the object is at the key your database row claims, its size matches what the client reported, and its stored content type matches your validation result rather than the client's original claim. A mismatch on any one of those localizes the bug to a specific rung before you've opened a single log.

Power move. Inspect the object's stored metadata and compare the stored content type against what the browser actually receives when it fetches through the CDN. When those two disagree, you've found the exact seam where a header is being rewritten, usually the CDN or a serving layer overriding what the store holds.

Blind spot. It tells you the object exists and what it is now. It cannot tell you how it got that way, whether validation ran, whether a job overwrote it, whether it was promoted from quarantine or written straight. For the "why," you leave the console for the job history.

Storage event becomes queue plumbing.

What it is. The wiring that turns "an object was created" into "a worker has a job." A storage event notification fires when the upload lands; it drops a message on a queue; a worker consumes it. This is the trustworthy signal, it comes from the storage layer observing reality, not from a client that may crash, lie, or never call back.

How a staff engineer actually uses it. They treat this seam as the single most common place the pipeline silently breaks, because a missing event produces no error anywhere, the upload succeeds, the user is happy, and nothing downstream ever runs. So the instinct is to verify the chain link by link: did the event fire (event metrics/logs on the bucket), did it reach the queue (queue depth, oldest message age), did a worker take it (in flight count). The queue's own console, visible messages, age of the oldest message, and the dead letter queue, is where you read whether work is flowing or piling up.

Power move. Watch the dead letter queue as a first class signal, not an afterthought. A file that can't get through the pipeline should land there for a human, rather than blocking the line or looping forever. A growing DLQ is often your earliest warning that a whole class of uploads started failing, earlier than user reports.

Blind spot. It tells you a message moved; it cannot tell you the worker did the right thing with it. At least once delivery means the same message can be delivered twice, the queue will happily hand a job to two workers, so "the event fired and a worker got it" does not mean the outcome is correct. Idempotency is your problem, not the queue's, and this pane won't reveal a double processing bug.

Background job / worker dashboard.

What it is. The view into your worker system where each file's journey through (with failed and quarantined as terminal branches) is visible as concrete job records with attempts, timings, and errors.

How a staff engineer actually uses it. This is the daily driver for the domain's single most common ticket: "it uploaded but never showed up." Because nothing is exposed to other users until ready, "never showed up" almost always means the file is parked in an earlier state. The staff move is to read state first, error second, the state tells you which stage owns the bug (stuck in scanning points at the scanner; stuck in processing points at derivatives), and only then do you read the stage's error. Retry counts matter as much as the error text: a job that failed once and succeeded on retry is a transient blip; a job on its fifth attempt with the same error is a poison message headed for the DLQ.

Power move. When a whole batch is stuck, don't debug one file, group by the failing stage and the error signature. Idempotent, retryable stages mean you can often replay the dead lettered jobs after fixing the root cause and let the system self heal, rather than hand repairing rows.

Blind spot. It shows you your own stages. It is blind to failures that happen between the store and the queue (a dropped event never becomes a job here) and to anything the client did wrong before the bytes landed. A file that never got a pending row at all is invisible to this pane entirely.

Magic byte / real type inspector.

What it is. Tools that read what a file actually is from its bytes rather than its self declared label: file/libmagic for the general case, ffprobe for audio/video containers and streams, an image identify for pixel dimensions and format. Magic bytes are the signature in the opening bytes that identify the true format regardless of filename or claimed.

How a staff engineer actually uses it. Every fact the client attached, filename, extension, content type, is attacker controlled, so when something is off, they go straight to the real bytes. A file named cat.jpg claiming can be an executable, an HTML page full of script, or a decompression bomb. Running the real type inspector on the stored object answers "what did we actually accept?" in one shot, and it's the fastest way to confirm or kill a suspected validation bypass. For images and video, the same tools report decoded dimensions, which is how you catch a bomb whose encoded size looked innocent.

Power move. When validation "passed something it shouldn't," inspect the exact bytes in storage, not a re download through the app. The gap between what the client sent, what the store holds, and what your validator saw is where spoofing hides, and reading the stored object's leading bytes directly settles which layer was fooled.

Blind spot. Magic bytes prove format, not safety. A file can be a perfectly valid PNG or SVG by signature and still be hostile, an SVG is valid XML that browsers treat as active content and will happily execute script from. Type verification is necessary and nowhere near sufficient; it cannot see intent, only shape.

Virus scanner.

What it is. The malware detection stage, ClamAV run as a resident daemon (clamd) for throughput, or a managed scanning service, that gates promotion out of quarantine. Clean promotes; infected is deleted or held and never served.

How a staff engineer actually uses it. As a pipeline stage with a queue in front of it, not a synchronous call, scanning is slow and bursty, and you never want an upload request blocked on it. When files pile up in scanning, the usual culprit isn't a virus; it's the scanner itself: an unreachable daemon, an out of date signature database, or a file larger than the scanner's configured limit that it refuses to process. The staff instinct is to separate "scanner said infected" (working correctly) from "scanner couldn't answer" (an operational failure that must not be silently treated as clean).

Power move. Treat unscannable as its own outcome, distinct from clean and infected. A file the scanner can't process, too large, encrypted, malformed, must not fall through to ready by default. Route it to quarantined for human review, so a failure to scan can never masquerade as a pass.

Blind spot. Signature based scanning catches known malware. It says nothing about zero days, about policy violations (NSFW, abusive, illegal imagery, that's content moderation, a separate detector and escalation path), or about the served file XSS risk. A clean scan means "no known virus," not "safe to serve from your origin."

Media processing tooling.

What it is. The transform layer: ffprobe/ffmpeg for video inspection and transcoding, libvips or ImageMagick for image resizing and format conversion, exiftool for reading and stripping embedded metadata.

How a staff engineer actually uses it. To reproduce a bad derivative outside the pipeline. When a thumbnail comes out sideways, the answer is almost always the EXIF orientation flag that wasn't applied before the metadata was stripped, probing the original reveals the orientation tag in seconds. When a "small" image blows up a worker, the probe reveals monstrous decoded dimensions. The staff move is to run the same transform by hand on the pristine original, confirm the output, and only then decide whether the bug is the transform parameters, the input, or the worker's resource limits.

Power move. Because you always keep the pristine original untouched, every derivative is disposable, you can re derive at will. When you find a resizer bug or add a new size, you regenerate from the original rather than from a lossy copy, and a deterministic key scheme means the re run overwrites the same keys instead of duplicating objects.

Blind spot. These tools show you a single transform in isolation. They can't see the fan out, the fact that one upload spawns thumbnails, responsive variants, modern format transcodes, and (for video) a whole bitrate ladder, each its own job. A transform that's correct alone can still be wrong at scale (duplicate keys, a missing variant, a rendition that never got enqueued), and that lives in the job dashboard, not here.

Browser DevTools Network tab + CORS.

What it is. The client side view of the direct to storage upload, the actual PUT or POST from browser to bucket, plus the CORS configuration on the bucket that must permit it.

How a staff engineer actually uses it. When an upload fails in the browser, the bytes never reached the store, so no server side pane will show anything. This is the only instrument that sees that failure. The classic signature is a CORS preflight the bucket rejects: the browser blocks the PUT before it leaves, and the Network tab shows the failed preflight rather than an upload error. A staff engineer reads the request headers against the presigned URL's baked in scope, a mismatch between the content type the client sends and the one pinned in the signature will make the store refuse the write even though the URL is otherwise valid.

Power move. Read the presigned URL's constraints against the actual request the browser made, side by side. The signature pins a specific key, expiry, max size, and often content type; the store rejects any request that violates them. Most "the presigned URL doesn't work" tickets are the client sending a header that doesn't match what was signed.

Blind spot. It only sees this browser, this network. It is blind to the server's signing logic, if the URL was scoped wrong at issue time, DevTools shows a valid looking request getting refused with no hint that the fault is server side. And it can't reproduce the flaky mobile conditions where large single PUT uploads really die.

CDN dashboard.

What it is. The edge's own telemetry: cache hit ratio, edge logs, and the invalidation controls. The CDN sits in front of the store so bytes are cached near users, latency drops, and the origin is shielded.

How a staff engineer actually uses it. Cache hit ratio is the number they watch, because it's simultaneously a performance signal and a cost signal, every miss is an origin fetch and egress you pay for. When someone reports "I updated the file and it didn't change," the staff engineer doesn't reach for invalidation first; they check whether the URL is content addressed. The right fix is usually not to purge but to confirm the design uses immutable, versioned URLs so a changed file gets a new URL and the stale cache fight never happens. Invalidation is the escape hatch, not the strategy.

Power move. Diagnose stale content complaints by reading the cache key, not by purging. If two responses that should differ share a cache key (a query param the CDN ignores), users get the wrong cached bytes, and no amount of invalidation fixes a cache key bug, it just resets the clock until it recurs.

Blind spot. The edge validates signatures, not authorization. The CDN dashboard shows you hits, misses, and status codes; it cannot tell you whether the right user got that private file, because the edge never made that decision. Authorization happened in your app at issue time. A leaked signed URL that's still unexpired looks like a perfectly legitimate hit here.

Signed URL / signed cookie tooling.

What it is. The mechanism for private media behind a public CDN, time limited, cryptographically signed grants (in the URL or in a cookie) that the edge validates on its own without calling back to your app per request.

How a staff engineer actually uses it. They hold the two halves apart in their head, because that's where every bug lives. Authorization happens in your app, at issue time, your code checks that this user may see this object and only then mints the grant. Enforcement happens at the edge, on the signature, the CDN checks signature and expiry and serves or refuses, trusting your app already authorized. So a 403 on private media has exactly two possible homes: your app minted a bad or over scoped grant (issue time bug), or the edge is rejecting a grant that should be valid (expiry too short, clock skew, signing key mismatch). Naming which half owns the failure is the whole diagnosis.

Power move. When investigating a leaked link, read the expiry first. Short expiries are the containment mechanism, they bound the blast radius of a leak to minutes. If leaked links work for hours, the bug isn't the leak; it's an expiry policy that gave the leak time to matter.

Blind spot. The signature proves the grant was issued and is unexpired. It cannot prove the grant is in the right hands, signed URLs are bearer tokens, so anyone holding an unexpired one is authorized by definition. The tooling can't distinguish the legitimate user from someone who was forwarded the link. That's what short expiries and replay defenses are for, and it's a property you design in, not one you can read out.

Cost / billing explorer.

What it is. The provider's cost breakdown, sliced by service and usage type: storage at rest, egress bandwidth, request counts, and, if you're diligent, per prefix attribution.

How a staff engineer actually uses it. They already know the punchline before opening it: storage at rest is usually cheap, and egress and CDN bandwidth dominate the bill. So they slice by usage type to confirm where the money went and to find the leaks, orphaned multipart parts nobody reaped, derivatives whose originals were deleted, cold objects that never got transitioned to archival storage. The staff framing is that a CDN and content addressed deduplication (hash the bytes, store identical uploads once) are cost architecture, not just performance tricks, and the billing explorer is where you prove they're actually working.

Power move. Attribute cost by key prefix. If your key scheme separates originals, derivatives, and quarantine, the billing explorer can tell you which class of object is eating the budget, which turns "the bill went up" into "derivatives grew 3x because we're pre generating variants nobody requests."

Blind spot. It's a rear view mirror, it tells you what you already spent, typically a day or more late. It won't warn you mid incident that a hotlinking site or a runaway retry loop is burning egress right now. For that you need a real time egress signal on the observability dashboard, not the billing console.

Choosing under pressure.

"It uploaded but never showed up." Job dashboard first, read the file's state, because the state names the stage that owns the bug. If there's no job record at all, jump to the storage event plumbing: the event never fired or never enqueued. Do not start in the object console; confirming the bytes exist wastes the first five minutes when the state machine already knows where the file is stuck.

"The presigned upload fails in the browser." Browser DevTools Network tab first, the bytes never reached the store, so every server side pane is empty by definition. Read the failed request (CORS preflight? content type mismatch against the signed scope?) before touching anything else.

"I updated the file and it didn't change." CDN dashboard, but reach for the cache key and URL scheme, not the purge button. The fix is almost always "this should be an immutable, content addressed URL," and purging just delays the recurrence.

"Access is broken on private media" (403s). Signed URL tooling, and immediately split the question: did your app mint a bad grant (authorization, issue time) or is the edge rejecting a good one (enforcement, expiry, skew, key mismatch)? Naming the half is the diagnosis; the panes to confirm each half are different.

Setup that pays rent.

The staff move is that the incident is not the time to add the logging. You instrument the seams before they fail, because most failures in this domain are silent, a dropped event throws no error, a stale cache serves a clean 200, a leaked link looks like a legitimate hit. If you wait for a ticket, you're debugging blind.
A state machine you can query. Persist every file's state (, plus failed/quarantined) as a first class database field, not an inference from side effects. "Show me everything stuck below ready for more than an hour" is the single most valuable query in the domain, and it only exists if you wrote the states down.
A dead letter queue with eyes on it. Wire the DLQ before you need it and alert on its depth. It is your earliest warning that a whole class of uploads started failing, earlier than users notice.
A pending state timeout and multipart abort lifecycle rule. Configure the store to abort incomplete multipart uploads after a window, and reap objects stuck in pending, now, otherwise abandoned uploads and orphaned parts accrue silent storage cost you'll discover in the billing explorer months late.
Content type set from your validation result, not the client's claim, at serve time. Decide this at design time. Retrofitting it during an XSS incident means auditing every served object.
A sandbox serving domain, provisioned early. Serving user content from a separate cookieless origin is a DNS and CDN setup task, trivial before launch, a migration under fire.
Observability signals wired to a dashboard: upload success rate, pipeline latency and backlog depth, scan/transcode failure rates, cache hit ratio, and a real time egress signal. The billing explorer is a rear view mirror; the dashboard is the windshield.
Backpressure limits on the workers. Bound the processor pool and decode sizes before a burst of large files or a decompression bomb arrives, so the system degrades by queuing instead of falling over.

See also.
Debugging at Staff Level, the playbook for when these instruments show you something's wrong.
The route up (concepts), the 10 rung ladder these tools serve.
Dictionary, precise definitions for every term used above.
Background jobs, the queue and worker discipline the post upload pipeline runs on.
Caching, cache keys, invalidation, and immutable URLs, the CDN half of serving.
Cloud cost & FinOps, egress dominated bills and the levers that move them.


Part 17. Dictionary.

File Uploads & Media, Dictionary.

A.

Abort incomplete multipart upload, A storage lifecycle rule that automatically deletes the orphaned parts of a multipart upload if the client never completes or aborts it (crash, closed tab, dead network). Without this, half finished uploads sit in the bucket forever and you pay storage cost for bytes nobody can ever use.

Adaptive streaming, Video playback where the client player continuously monitors its own bandwidth and switches between bitrate/resolution variants (via HLS or DASH manifests) mid playback, so the stream degrades gracefully instead of buffering.

Archival / cold storage, A storage class optimized for data that's rarely accessed: much cheaper per GB to store, but slower (sometimes hours) and sometimes costlier to retrieve. Used for old uploads you must keep (compliance, backups) but don't expect users to open again soon.

B.

Backpressure, A mechanism for slowing down or rejecting new work (uploads, transcoding jobs) when downstream capacity (queue, worker pool, disk) is saturated, so the system degrades by queuing/rejecting instead of falling over. Relevant to upload pipelines when a burst of large files could otherwise overwhelm processing workers.

Background job queue (worker queue), The async system that picks up storage event notifications and does the actual work, virus scan, transcode, thumbnail generation, off the request path. Lets the app respond to the user immediately after upload while heavy processing happens on a schedule the server controls.

Bitrate ladder, The set of resolution/bitrate pairs (e.g. 1080p@5Mbps, 720p@2.5Mbps, 480p@1Mbps) a video is transcoded into ahead of time, so adaptive streaming has multiple quality rungs to switch between.

Blob, A generic term for a chunk of binary data (Binary Large OBject) with no inherent structure, an image, video, PDF, whatever bytes the user uploaded. Object storage stores blobs; the app layer is what gives them meaning via metadata.

Bucket, A top level container in an object storage system (like an S3 bucket) that holds objects. Buckets have their own region, access policy, and configuration (CORS, lifecycle rules, versioning), everything inside inherits those unless overridden per object.

C.

Cache invalidation, Forcing a CDN (or browser) to drop a cached copy of an object so the next request fetches fresh bytes from origin. Hard to do cheaply and instantly at scale, the usual workaround is to avoid needing it via immutable, content addressed URLs instead of overwriting a URL's content in place.

Cache key, The identifier a CDN uses to decide whether two requests should get the same cached response, typically the URL plus selected headers/query params. Get this wrong (e.g. ignoring a query param that changes the response) and users get stale or wrong content served from cache.

Cache Control, The HTTP response header that tells browsers and CDNs how long a response may be cached and under what conditions (public, private, immutable, ). For media, you typically set a long on immutable, content addressed URLs and /short TTLs on anything tied to a signed, expiring URL.

Checksum, A hash (MD5, SHA 256, CRC32) computed over a file's bytes, used to verify the uploaded object wasn't corrupted or tampered with in transit. Storage APIs often let the client send an expected checksum with the upload so the server rejects the write if the received bytes don't match.

ClamAV, A widely used open source antivirus engine, commonly run as the scanning backend behind an upload pipeline's virus scanning step. It's signature based, so it catches known malware but isn't a full content moderation solution on its own.

Client side preview, Showing the user a preview of a file (thumbnail, image render) immediately after they select it, generated locally in the browser (e.g. via URL.createObjectURL or FileReader) before the upload has even started or finished. Gives instant feedback without waiting on the server.

Content addressed storage, Storing an object under a key derived from a hash of its own content (e.g. ) rather than an arbitrary name. Two uploads with identical bytes land at the same key automatically (free deduplication), and because the key changes whenever the content changes, the URL can be cached as immutable forever.

Content Disposition, An HTTP header that tells the browser whether to render a file inline or force download it, and what filename to suggest. Used defensively on user uploaded files to stop the browser from executing them as HTML/scripts when served.

Content length range, A condition in a presigned POST policy that caps the size of the object the client is allowed to upload (min/max bytes), enforced by the storage service itself. This is what actually stops a user from uploading a 50GB file through a presigned URL meant for a 5MB avatar, the app server never sees the bytes to check size itself.

Content moderation, Automated or human review of uploaded media for policy violations (nudity, violence, hate symbols, CSAM) beyond just "is this a virus." Usually a separate pipeline/vendor from virus scanning, often running async after upload with the object quarantined until cleared.

Content sniffing, Inspecting a file's actual bytes (magic bytes) to determine its real type, rather than trusting the filename extension or the client supplied header, both of which a malicious or buggy client can lie about.

Content type, The MIME type declared for a file being uploaded or served (e.g. ), sent as an HTTP header. Should never be trusted blindly on upload since the client controls it, validate against actual content via magic bytes.

CORS (Cross Origin Resource Sharing), Browser security rules that must be configured on the storage bucket itself to allow direct to storage uploads from your web app's origin. Without a correct CORS policy on the bucket, the browser blocks the presigned URL PUT/POST before it ever reaches the storage service.

D.

Decompression bomb, A small, legitimate looking file (a zip, or an image with a tiny encoded size but a massive decoded pixel dimension) that expands to consume huge amounts of memory or disk when processed, used to DoS a server. Upload pipelines guard against this by capping decoded dimensions/output size before doing real work, not just checking the input file size.

Deduplication, Detecting that an uploaded file's content is identical to something already stored (usually via checksum or content addressed key) and reusing the existing object instead of storing a second copy. Saves storage cost, especially for things like duplicate image uploads across users.

Deletion cascade, Ensuring that when a source object is deleted, everything derived from it (thumbnails, transcoded variants, CDN cache entries, database rows referencing it) gets cleaned up too, rather than leaving orphaned derivatives around forever.

Derivative, Any processed output generated from an original uploaded file, a resized thumbnail, a transcoded video rendition, a stripped metadata copy. The original is usually kept as source of truth; derivatives can be regenerated if lost.

Direct to storage upload, An upload pattern where the client (browser/app) sends file bytes straight to the object storage service using a presigned URL, bypassing the app server entirely. The app server's only job is to issue the presigned URL and later record that the upload happened, it never touches the file's bytes, which is what keeps it from melting under large or many concurrent uploads.

Drag and drop, A file selection UX pattern where the user drags a file from their OS onto a browser drop zone, implemented via the HTML5 Drag and Drop API (dragover/drop events exposing a DataTransfer object) instead of (or alongside) a standard.

Durability vs availability, Two distinct storage guarantees: durability is the probability your data isn't lost/corrupted over time (often quoted as "11 nines"); availability is the probability the service successfully responds to a request for it right now. A storage class can be extremely durable but low availability (e.g. cold storage that's slow but never loses data).

E.

Egress cost, What a cloud provider charges to move data out of their storage/network, typically per GB. This is often the dominant cost in a media heavy app, storing files is cheap, but serving video/images to lots of users repeatedly adds up, which is exactly why a CDN sits in front to absorb repeat egress at a lower cache hit cost.

ETag, An opaque identifier (usually a hash) an object storage service returns for a stored object or completed multipart upload, used to verify integrity and for conditional requests (/) and cache validation.

EXIF metadata, Embedded metadata in image files (camera model, timestamp, and critically GPS coordinates) written automatically by phones and cameras. A privacy and security concern when serving user uploaded photos, since it can leak where/when a photo was taken.

EXIF stripping, Removing EXIF metadata from an uploaded image before serving or storing the derivative, typically done as part of the transcoding/processing pipeline to prevent location/device data leaking to anyone who can view the image.

H.

HLS / DASH, HTTP Live Streaming (Apple) and Dynamic Adaptive Streaming over HTTP (open standard/MPEG), the two dominant protocols for adaptive video streaming. Both work by splitting video into short segments at multiple bitrates, described by a manifest file the player reads to pick and switch renditions.

Hotlink protection, Preventing other sites from embedding your media directly (draining your bandwidth/egress cost on their traffic), typically enforced by checking the Referer header or requiring signed URLs that only your own app can generate.

I.

Idempotent processing, Designing a processing step (transcode, thumbnail generation, virus scan) so that running it twice on the same input produces the same result and causes no harm, rather than duplicating work or corrupting state. Essential for async pipelines built on message queues, where at least once delivery means the same job can legitimately be retried and re executed.

Image transcoding, Converting an uploaded image from one format/encoding to another (e.g. HEIC to JPEG, or re encoding to WebP), usually alongside resizing, done asynchronously after upload rather than inline on the request.

Immutable URL, A URL whose response content will never change for as long as that URL exists, typically achieved via content addressed storage. Lets CDNs and browsers cache it forever with no invalidation logic needed, because a change in content always produces a new URL instead of overwriting the old one.

L.

Lifecycle policy, A rule configured on a storage bucket or prefix that automatically transitions or deletes objects based on age (e.g. "move to cold storage after 90 days," "delete after 1 year," "abort incomplete multipart uploads after 24 hours"). Runs entirely inside the storage service, no app code needed.

M.

Magic bytes, The first few bytes of a file that identify its true format regardless of filename or claimed content type (e.g. PNG files always start with ). Used for content sniffing to catch files where the extension/MIME type has been spoofed.

MIME type, The standardized string identifying a file's format (e.g., ), used in the header. Distinct from magic bytes: a MIME type is what's claimed; magic bytes are what's actually there.

Multipart/form data, The HTTP content type used to encode file uploads (and other form fields) in a single request body, historically the standard way browsers submit. In direct to storage architectures it's often replaced or supplemented by presigned POST/PUT requests straight to the storage service.

Multipart upload, A storage service feature (distinct from ) for uploading a single large object as multiple independently uploaded parts/chunks, which the service then stitches together. Enables parallel upload of parts, retrying a failed part without restarting the whole file, and files larger than a single request size limit.

O.

Object key, The unique identifier/path a piece of object storage is stored and retrieved under within a bucket (e.g. ). Functions like a filename, but object storage is flat, keys just look hierarchical via a naming convention, there's no real directory structure underneath.

Object storage, A storage architecture (S3, GCS, Azure Blob, etc.) that stores data as discrete objects (blob + metadata + key) in a flat namespace, accessed over HTTP, rather than as files in a traditional filesystem. The standard backend for user uploaded media because it's cheap, scales without limit, and supports presigned URLs for direct client access.

Orphaned part, A part uploaded as half of a multipart upload that never gets completed or aborted, left consuming storage with no way to retrieve it as a usable object. Cleaned up via an abort incomplete multipart upload lifecycle rule.

Origin shield, An extra caching layer placed between a CDN's edge nodes and the actual origin (storage/app server), so that many edge locations experiencing a cache miss for the same object all hit one shielded cache instead of all hammering origin directly, reduces origin load and egress cost on popular content.

P.

Part / chunk, One piece of a file split up for a multipart or resumable upload. Each part is uploaded (and can be retried) independently, then the storage service assembles them into the final object once all parts are received.

Pause and resume, The ability for a user to stop an in progress upload and continue it later (possibly from a different network, tab, or device) without re sending bytes already successfully uploaded. Requires the upload protocol to track and expose how much has been received (multipart/tus) rather than treating the upload as one opaque stream.

Pre generated vs on the fly derivatives, Two strategies for producing thumbnails/resized variants: pre generated creates all expected sizes right after upload and stores them; on the fly generates (and caches) a variant only the first time it's actually requested, at whatever size/format the request asks for. Pre generation front loads cost predictably; on the fly saves storage/compute on variants nobody ever requests but adds latency on first request.

Presigned POST policy, A presigned upload variant where the server generates a signed set of form fields and conditions (allowed content type, content length range, key prefix, expiry) that the client submits as a POST directly to the storage service. More flexible than a presigned PUT URL because it lets the server constrain multiple aspects of the upload at once.

Presigned URL, A time limited URL generated by the app server (using its storage credentials) that grants a client temporary permission to perform one specific operation (usually PUT or GET) directly against object storage, without the client ever holding real storage credentials. The core mechanism that makes direct to storage upload possible.

Q.

Quarantine bucket, A separate storage location (or prefix) where newly uploaded files land first, inaccessible to normal app reads, until virus scanning and/or content moderation clears them, at which point they're moved/copied to the real destination. Prevents an unscanned malicious file from ever being served to another user.

R.

Range request, An HTTP request using the Range header to ask for only part of a resource's bytes (e.g. ), which is how video/audio seeking and resumable downloads work, the server (or storage/CDN) must support for this to function.

Resumable upload, An upload protocol designed so that if it's interrupted (network drop, closed tab, backgrounded app), the client can query how many bytes the server already has and continue from there instead of restarting from zero. Implemented via multipart upload, the tus protocol, or similar chunked with offset schemes.

Responsive variants, Multiple resolutions/crops of the same source image generated so the client (via srcset/) can request whichever size actually fits the display, instead of always downloading the largest version.

Retention and deletion, Policy for how long user uploaded content is kept and under what conditions it's deleted, driven by product requirements (user deletes their account), legal requirements (must keep for N years), or storage cost (delete after inactivity). Distinct from a lifecycle policy in that it's often a business/compliance decision the lifecycle policy merely implements.

S.

Sandbox domain, Serving user uploaded content (especially HTML/SVG capable files) from a separate, cookieless domain from your main app, so that if an XSS payload in an uploaded file executes, it can't read cookies or make authenticated requests against your real origin.

Signed cookie, Similar to a signed URL but the authorization token lives in a cookie rather than the URL itself, scoped to a path prefix, lets a CDN (like CloudFront) authorize many requests (e.g. all the segments of an HLS stream) without signing every individual URL.

Signed URL, A URL to a private object that includes a cryptographic signature and expiry, granting temporary read access without making the object publicly accessible. Used to serve private media (paid content, user private files) through a CDN while keeping the underlying storage locked down.

Storage class, A tier of object storage with a specific cost/performance/durability tradeoff (e.g. standard, infrequent access, cold/archive), assignable per object and changeable over time via a lifecycle policy.

Storage event notification, A message the storage service emits automatically when something happens to an object (created, deleted), which the app subscribes to (via a queue or webhook) to trigger downstream work like virus scanning or transcoding, instead of the app having to poll storage for changes.

SVG/HTML XSS, A specific injection risk where an "image" upload (SVG) or any file containing HTML can embed tags or event handlers that execute when the browser renders it, since SVG is XML and browsers treat it as active content, not inert pixels. Defended against via Content Disposition (force download), sandbox domains, or stripping/rejecting script content on upload.

T.

Thumbnail, A small, resized copy of an image or video used for previews/listings, generated as a derivative rather than making the client download the full size original just to show a preview.

Tus protocol, An open protocol for resumable file uploads over HTTP, defining a standard way for a client to create an upload, send chunks (PATCH requests with an offset), and query progress so any conformant client/server pair can pause and resume uploads interoperably, without a proprietary vendor SDK.

U.

Upload progress, Real time feedback to the user on how much of a file has been sent, computed client side from bytes sent so far (via XMLHttpRequest.upload.onprogress or multipart part completion) since standard fetch doesn't expose upload progress natively.

Upload state machine, The set of states an upload record moves through server side, e.g., used to track and gate what the file is allowed to do (be served, appear in a UI) at each stage, since the app server isn't present for the actual byte transfer in a direct to storage flow.

URL expiry, The timestamp after which a presigned or signed URL stops working, enforced by the storage service checking the signature's embedded expiry against the request time. Short expiries limit the damage if a URL leaks; too short and legitimate slow uploads/downloads fail mid transfer.

V.

Video transcoding, Converting an uploaded video into one or more different codecs/resolutions/bitrates for playback compatibility and adaptive streaming, done asynchronously (it's CPU/GPU heavy and can take much longer than the upload itself) via a background job queue.

Virus scanning, Running uploaded files through malware detection (e.g. ClamAV) before they're accessible to other users, typically while the file sits in a quarantine bucket. Catches known signature malware; it is not the same as content moderation, which targets policy violations rather than malicious code.

W.

Webhook callback, An HTTP request the storage service (or a processing pipeline) makes to a URL you register, notifying your app that an event completed (upload received, scan finished, transcode done), the async counterpart to the app having to poll for status.

WebP / AVIF, Modern image formats offering significantly better compression than JPEG/PNG at equivalent visual quality, commonly generated as derivatives during transcoding and served to browsers that support them (with a fallback format for those that don't).
