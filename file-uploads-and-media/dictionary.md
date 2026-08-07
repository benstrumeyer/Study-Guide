# File Uploads & Media — Dictionary

## A

**Abort incomplete multipart upload** — A storage lifecycle rule that automatically deletes the orphaned parts of a multipart upload if the client never completes or aborts it (crash, closed tab, dead network). Without this, half-finished uploads sit in the bucket forever and you pay storage cost for bytes nobody can ever use.

**Adaptive streaming** — Video playback where the client player continuously monitors its own bandwidth and switches between bitrate/resolution variants (via HLS or DASH manifests) mid-playback, so the stream degrades gracefully instead of buffering.

**Archival / cold storage** — A storage class optimized for data that's rarely accessed: much cheaper per GB to store, but slower (sometimes hours) and sometimes costlier to retrieve. Used for old uploads you must keep (compliance, backups) but don't expect users to open again soon.

## B

**Backpressure** — A mechanism for slowing down or rejecting new work (uploads, transcoding jobs) when downstream capacity (queue, worker pool, disk) is saturated, so the system degrades by queuing/rejecting instead of falling over. Relevant to upload pipelines when a burst of large files could otherwise overwhelm processing workers.

**Background job queue (worker queue)** — The async system that picks up storage event notifications and does the actual work — virus scan, transcode, thumbnail generation — off the request path. Lets the app respond to the user immediately after upload while heavy processing happens on a schedule the server controls.

**Bitrate ladder** — The set of resolution/bitrate pairs (e.g. 1080p@5Mbps, 720p@2.5Mbps, 480p@1Mbps) a video is transcoded into ahead of time, so adaptive streaming has multiple quality rungs to switch between.

**Blob** — A generic term for a chunk of binary data (Binary Large OBject) with no inherent structure — an image, video, PDF, whatever bytes the user uploaded. Object storage stores blobs; the app layer is what gives them meaning via metadata.

**Bucket** — A top-level container in an object storage system (like an S3 bucket) that holds objects. Buckets have their own region, access policy, and configuration (CORS, lifecycle rules, versioning) — everything inside inherits those unless overridden per-object.

## C

**Cache invalidation** — Forcing a CDN (or browser) to drop a cached copy of an object so the next request fetches fresh bytes from origin. Hard to do cheaply and instantly at scale — the usual workaround is to avoid needing it via immutable, content-addressed URLs instead of overwriting a URL's content in place.

**Cache key** — The identifier a CDN uses to decide whether two requests should get the same cached response — typically the URL plus selected headers/query params. Get this wrong (e.g. ignoring a query param that changes the response) and users get stale or wrong content served from cache.

**Cache-Control** — The HTTP response header that tells browsers and CDNs how long a response may be cached and under what conditions (`public`, `private`, `max-age`, `immutable`, `no-store`). For media, you typically set a long `max-age` on immutable, content-addressed URLs and `no-store`/short TTLs on anything tied to a signed, expiring URL.

**Checksum** — A hash (MD5, SHA-256, CRC32) computed over a file's bytes, used to verify the uploaded object wasn't corrupted or tampered with in transit. Storage APIs often let the client send an expected checksum with the upload so the server rejects the write if the received bytes don't match.

**ClamAV** — A widely used open-source antivirus engine, commonly run as the scanning backend behind an upload pipeline's virus-scanning step. It's signature-based, so it catches known malware but isn't a full content-moderation solution on its own.

**Client-side preview** — Showing the user a preview of a file (thumbnail, image render) immediately after they select it, generated locally in the browser (e.g. via `URL.createObjectURL` or `FileReader`) before the upload has even started or finished. Gives instant feedback without waiting on the server.

**Content-addressed storage** — Storing an object under a key derived from a hash of its own content (e.g. `/media/ab12cd34...jpg`) rather than an arbitrary name. Two uploads with identical bytes land at the same key automatically (free deduplication), and because the key changes whenever the content changes, the URL can be cached as immutable forever.

**Content-Disposition** — An HTTP header that tells the browser whether to render a file inline or force-download it, and what filename to suggest (`attachment; filename="report.pdf"`). Used defensively on user-uploaded files to stop the browser from executing them as HTML/scripts when served.

**Content-length-range** — A condition in a presigned POST policy that caps the size of the object the client is allowed to upload (min/max bytes), enforced by the storage service itself. This is what actually stops a user from uploading a 50GB file through a presigned URL meant for a 5MB avatar — the app server never sees the bytes to check size itself.

**Content moderation** — Automated or human review of uploaded media for policy violations (nudity, violence, hate symbols, CSAM) beyond just "is this a virus." Usually a separate pipeline/vendor from virus scanning, often running async after upload with the object quarantined until cleared.

**Content sniffing** — Inspecting a file's actual bytes (magic bytes) to determine its real type, rather than trusting the filename extension or the client-supplied `Content-Type` header, both of which a malicious or buggy client can lie about.

**Content-type** — The MIME type declared for a file being uploaded or served (e.g. `image/png`), sent as an HTTP header. Should never be trusted blindly on upload since the client controls it — validate against actual content via magic bytes.

**CORS (Cross-Origin Resource Sharing)** — Browser security rules that must be configured on the storage bucket itself to allow direct-to-storage uploads from your web app's origin. Without a correct CORS policy on the bucket, the browser blocks the presigned-URL PUT/POST before it ever reaches the storage service.

## D

**Decompression bomb** — A small, legitimate-looking file (a zip, or an image with a tiny encoded size but a massive decoded pixel dimension) that expands to consume huge amounts of memory or disk when processed, used to DoS a server. Upload pipelines guard against this by capping decoded dimensions/output size before doing real work, not just checking the input file size.

**Deduplication** — Detecting that an uploaded file's content is identical to something already stored (usually via checksum or content-addressed key) and reusing the existing object instead of storing a second copy. Saves storage cost, especially for things like duplicate image uploads across users.

**Deletion cascade** — Ensuring that when a source object is deleted, everything derived from it (thumbnails, transcoded variants, CDN cache entries, database rows referencing it) gets cleaned up too, rather than leaving orphaned derivatives around forever.

**Derivative** — Any processed output generated from an original uploaded file — a resized thumbnail, a transcoded video rendition, a stripped-metadata copy. The original is usually kept as source-of-truth; derivatives can be regenerated if lost.

**Direct-to-storage upload** — An upload pattern where the client (browser/app) sends file bytes straight to the object storage service using a presigned URL, bypassing the app server entirely. The app server's only job is to issue the presigned URL and later record that the upload happened — it never touches the file's bytes, which is what keeps it from melting under large or many concurrent uploads.

**Drag-and-drop** — A file-selection UX pattern where the user drags a file from their OS onto a browser drop zone, implemented via the HTML5 Drag and Drop API (`dragover`/`drop` events exposing a `DataTransfer` object) instead of (or alongside) a standard `<input type="file">`.

**Durability vs availability** — Two distinct storage guarantees: durability is the probability your data isn't lost/corrupted over time (often quoted as "11 nines"); availability is the probability the service successfully responds to a request for it right now. A storage class can be extremely durable but low-availability (e.g. cold storage that's slow but never loses data).

## E

**Egress cost** — What a cloud provider charges to move data *out* of their storage/network, typically per GB. This is often the dominant cost in a media-heavy app — storing files is cheap, but serving video/images to lots of users repeatedly adds up, which is exactly why a CDN sits in front to absorb repeat egress at a lower cache-hit cost.

**ETag** — An opaque identifier (usually a hash) an object storage service returns for a stored object or completed multipart upload, used to verify integrity and for conditional requests (`If-Match`/`If-None-Match`) and cache validation.

**EXIF metadata** — Embedded metadata in image files (camera model, timestamp, and critically GPS coordinates) written automatically by phones and cameras. A privacy and security concern when serving user-uploaded photos, since it can leak where/when a photo was taken.

**EXIF stripping** — Removing EXIF metadata from an uploaded image before serving or storing the derivative, typically done as part of the transcoding/processing pipeline to prevent location/device data leaking to anyone who can view the image.

## H

**HLS / DASH** — HTTP Live Streaming (Apple) and Dynamic Adaptive Streaming over HTTP (open standard/MPEG) — the two dominant protocols for adaptive video streaming. Both work by splitting video into short segments at multiple bitrates, described by a manifest file the player reads to pick and switch renditions.

**Hotlink protection** — Preventing other sites from embedding your media directly (draining your bandwidth/egress cost on their traffic), typically enforced by checking the `Referer` header or requiring signed URLs that only your own app can generate.

## I

**Idempotent processing** — Designing a processing step (transcode, thumbnail generation, virus scan) so that running it twice on the same input produces the same result and causes no harm, rather than duplicating work or corrupting state. Essential for async pipelines built on message queues, where at-least-once delivery means the same job can legitimately be retried and re-executed.

**Image transcoding** — Converting an uploaded image from one format/encoding to another (e.g. HEIC to JPEG, or re-encoding to WebP), usually alongside resizing, done asynchronously after upload rather than inline on the request.

**Immutable URL** — A URL whose response content will never change for as long as that URL exists — typically achieved via content-addressed storage. Lets CDNs and browsers cache it forever with no invalidation logic needed, because a change in content always produces a new URL instead of overwriting the old one.

## L

**Lifecycle policy** — A rule configured on a storage bucket or prefix that automatically transitions or deletes objects based on age (e.g. "move to cold storage after 90 days," "delete after 1 year," "abort incomplete multipart uploads after 24 hours"). Runs entirely inside the storage service — no app code needed.

## M

**Magic bytes** — The first few bytes of a file that identify its true format regardless of filename or claimed content-type (e.g. PNG files always start with `89 50 4E 47`). Used for content sniffing to catch files where the extension/MIME type has been spoofed.

**MIME type** — The standardized string identifying a file's format (e.g. `image/jpeg`, `application/pdf`), used in the `Content-Type` header. Distinct from magic bytes: a MIME type is what's *claimed*; magic bytes are what's *actually there*.

**Multipart/form-data** — The HTTP content type used to encode file uploads (and other form fields) in a single request body, historically the standard way browsers submit `<input type="file">`. In direct-to-storage architectures it's often replaced or supplemented by presigned POST/PUT requests straight to the storage service.

**Multipart upload** — A storage-service feature (distinct from `multipart/form-data`) for uploading a single large object as multiple independently-uploaded parts/chunks, which the service then stitches together. Enables parallel upload of parts, retrying a failed part without restarting the whole file, and files larger than a single-request size limit.

## O

**Object key** — The unique identifier/path a piece of object storage is stored and retrieved under within a bucket (e.g. `users/42/avatar.jpg`). Functions like a filename, but object storage is flat — keys just look hierarchical via a naming convention, there's no real directory structure underneath.

**Object storage** — A storage architecture (S3, GCS, Azure Blob, etc.) that stores data as discrete objects (blob + metadata + key) in a flat namespace, accessed over HTTP, rather than as files in a traditional filesystem. The standard backend for user-uploaded media because it's cheap, scales without limit, and supports presigned URLs for direct client access.

**Orphaned part** — A part uploaded as half of a multipart upload that never gets completed or aborted, left consuming storage with no way to retrieve it as a usable object. Cleaned up via an abort-incomplete-multipart-upload lifecycle rule.

**Origin shield** — An extra caching layer placed between a CDN's edge nodes and the actual origin (storage/app server), so that many edge locations experiencing a cache miss for the same object all hit one shielded cache instead of all hammering origin directly — reduces origin load and egress cost on popular content.

## P

**Part / chunk** — One piece of a file split up for a multipart or resumable upload. Each part is uploaded (and can be retried) independently, then the storage service assembles them into the final object once all parts are received.

**Pause and resume** — The ability for a user to stop an in-progress upload and continue it later (possibly from a different network, tab, or device) without re-sending bytes already successfully uploaded. Requires the upload protocol to track and expose how much has been received (multipart/tus) rather than treating the upload as one opaque stream.

**Pre-generated vs on-the-fly derivatives** — Two strategies for producing thumbnails/resized variants: pre-generated creates all expected sizes right after upload and stores them; on-the-fly generates (and caches) a variant only the first time it's actually requested, at whatever size/format the request asks for. Pre-generation front-loads cost predictably; on-the-fly saves storage/compute on variants nobody ever requests but adds latency on first request.

**Presigned POST policy** — A presigned upload variant where the server generates a signed set of form fields and conditions (allowed content-type, content-length-range, key prefix, expiry) that the client submits as a `multipart/form-data` POST directly to the storage service. More flexible than a presigned PUT URL because it lets the server constrain multiple aspects of the upload at once.

**Presigned URL** — A time-limited URL generated by the app server (using its storage credentials) that grants a client temporary permission to perform one specific operation (usually PUT or GET) directly against object storage, without the client ever holding real storage credentials. The core mechanism that makes direct-to-storage upload possible.

## Q

**Quarantine bucket** — A separate storage location (or prefix) where newly uploaded files land first, inaccessible to normal app reads, until virus scanning and/or content moderation clears them — at which point they're moved/copied to the real destination. Prevents an unscanned malicious file from ever being served to another user.

## R

**Range request** — An HTTP request using the `Range` header to ask for only part of a resource's bytes (e.g. `bytes=1000-2000`), which is how video/audio seeking and resumable downloads work — the server (or storage/CDN) must support `Accept-Ranges` for this to function.

**Resumable upload** — An upload protocol designed so that if it's interrupted (network drop, closed tab, backgrounded app), the client can query how many bytes the server already has and continue from there instead of restarting from zero. Implemented via multipart upload, the tus protocol, or similar chunked-with-offset schemes.

**Responsive variants** — Multiple resolutions/crops of the same source image generated so the client (via `srcset`/`<picture>`) can request whichever size actually fits the display, instead of always downloading the largest version.

**Retention and deletion** — Policy for how long user-uploaded content is kept and under what conditions it's deleted — driven by product requirements (user deletes their account), legal requirements (must keep for N years), or storage cost (delete after inactivity). Distinct from a lifecycle policy in that it's often a business/compliance decision the lifecycle policy merely implements.

## S

**Sandbox domain** — Serving user-uploaded content (especially HTML/SVG-capable files) from a separate, cookieless domain from your main app, so that if an XSS payload in an uploaded file executes, it can't read cookies or make authenticated requests against your real origin.

**Signed cookie** — Similar to a signed URL but the authorization token lives in a cookie rather than the URL itself, scoped to a path prefix — lets a CDN (like CloudFront) authorize many requests (e.g. all the segments of an HLS stream) without signing every individual URL.

**Signed URL** — A URL to a private object that includes a cryptographic signature and expiry, granting temporary read access without making the object publicly accessible. Used to serve private media (paid content, user-private files) through a CDN while keeping the underlying storage locked down.

**Storage class** — A tier of object storage with a specific cost/performance/durability tradeoff (e.g. standard, infrequent-access, cold/archive), assignable per object and changeable over time via a lifecycle policy.

**Storage event notification** — A message the storage service emits automatically when something happens to an object (created, deleted), which the app subscribes to (via a queue or webhook) to trigger downstream work like virus scanning or transcoding, instead of the app having to poll storage for changes.

**SVG/HTML XSS** — A specific injection risk where an "image" upload (SVG) or any file containing HTML can embed `<script>` tags or event handlers that execute when the browser renders it, since SVG is XML and browsers treat it as active content, not inert pixels. Defended against via Content-Disposition (force download), sandbox domains, or stripping/rejecting script content on upload.

## T

**Thumbnail** — A small, resized copy of an image or video used for previews/listings, generated as a derivative rather than making the client download the full-size original just to show a preview.

**Tus protocol** — An open protocol for resumable file uploads over HTTP, defining a standard way for a client to create an upload, send chunks (PATCH requests with an offset), and query progress so any conformant client/server pair can pause and resume uploads interoperably, without a proprietary vendor SDK.

## U

**Upload progress** — Real-time feedback to the user on how much of a file has been sent, computed client-side from bytes-sent-so-far (via `XMLHttpRequest.upload.onprogress` or multipart-part completion) since standard `fetch` doesn't expose upload progress natively.

**Upload state machine** — The set of states an upload record moves through server-side — e.g. `pending → uploaded → scanning → clean/infected → processing → ready` — used to track and gate what the file is allowed to do (be served, appear in a UI) at each stage, since the app server isn't present for the actual byte transfer in a direct-to-storage flow.

**URL expiry** — The timestamp after which a presigned or signed URL stops working, enforced by the storage service checking the signature's embedded expiry against the request time. Short expiries limit the damage if a URL leaks; too short and legitimate slow uploads/downloads fail mid-transfer.

## V

**Video transcoding** — Converting an uploaded video into one or more different codecs/resolutions/bitrates for playback compatibility and adaptive streaming, done asynchronously (it's CPU/GPU-heavy and can take much longer than the upload itself) via a background job queue.

**Virus scanning** — Running uploaded files through malware-detection (e.g. ClamAV) before they're accessible to other users, typically while the file sits in a quarantine bucket. Catches known-signature malware; it is not the same as content moderation, which targets policy violations rather than malicious code.

## W

**Webhook callback** — An HTTP request the storage service (or a processing pipeline) makes to a URL you register, notifying your app that an event completed (upload received, scan finished, transcode done) — the async counterpart to the app having to poll for status.

**WebP / AVIF** — Modern image formats offering significantly better compression than JPEG/PNG at equivalent visual quality, commonly generated as derivatives during transcoding and served to browsers that support them (with a fallback format for those that don't).
