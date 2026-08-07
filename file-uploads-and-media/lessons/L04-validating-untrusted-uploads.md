# Validating What You Never Saw
> The client can lie about every fact it hands you — verify the file yourself, after the fact.

**Tier:** 4/10 - Validating What You Never Saw | **Lesson handle:** `validating-untrusted-uploads`

## Intuition

Rung 3 gave you the presigned URL: the app server hands the client a scoped, time-limited permission slip, and the client uploads bytes straight to object storage. Your server never sees them pass through. That's the whole point — no buffering, no melted worker.

But it creates a gap. Every upload flow up to now has been trusting the client to tell the truth about its own file. The browser sends a `Content-Type` header. The user picks a filename. The client-side code reports a file size before upload even starts. None of that is a fact about the file. It's a *claim*, typed by JavaScript running in a browser you don't control, about bytes you haven't inspected.

Think about who's actually submitting these claims. Sometimes it's a well-behaved browser doing exactly what your upload form expects. Sometimes it's a script hitting your presign endpoint directly, uploading whatever it wants, then telling you the file is a JPEG when it's actually a 900MB tarball, or a `.php` script renamed `photo.jpg`, or a zip bomb that decompresses to fill a disk. The presigned URL doesn't stop any of that — it just controls *where* the bytes land and for *how long* the URL works. It says nothing about *what* the bytes are.

The mental shift for this lesson: **the client-declared metadata is a UI hint, not a security boundary.** Everything you actually enforce has to be checked against the bytes themselves, and — because the bytes bypassed your server on the way in — that checking has to happen *after* the upload completes, not before.

## What's actually happening

There are four separate untrusted facts flowing through a typical upload, and it's worth naming them individually because they fail differently:

1. **Declared content-type** — the `Content-Type` header the client sets, usually read from the browser's MIME sniffing of the file extension. Trivially spoofable; a `.exe` renamed `.png` reports `image/png` all day.
2. **Declared size** — either a `Content-Length` header or a number the client-side JS read from the `File` object before upload. The client can undercount to slip past a check, or the number can simply be stale if something changed the file mid-flow.
3. **Declared filename** — free text. It can contain path traversal sequences (`../../etc/passwd`), null bytes, script tags, or just be someone else's private filename you don't want echoed back to other users.
4. **Actual bytes** — the only ground truth. Nobody lies about what magnetic/flash state actually got written to the object. But you didn't look at it going in.

Because presigned uploads route bytes directly to storage, your app server is *structurally* unable to inspect fact #4 at upload time — it isn't in the request path. That single architectural decision (from rung 3) is what forces this entire lesson to exist. If you buffered uploads through your server, you'd validate synchronously, in the request handler, before anything landed anywhere. You gave that up on purpose for the memory/timeout win. The tradeoff is that validation moves to a second, asynchronous step: object lands in storage first, *then* something checks whether it was allowed to land there.

This has a real consequence people miss: **for a window of time, a not-yet-validated object exists in your bucket.** It has a real key, real bytes, and (if you're not careful) is potentially servable. Rung 6 goes deep on quarantining and scanning that object for malware; this lesson is about the narrower, earlier question — is the file even *what it claims to be*, and is it a *size and shape* your system can safely process at all. Rung 6 is "is this hazardous," rung 4 is "is this real."

### Verify type by magic bytes, not extension or header

Real files carry structural evidence of their format in their first few bytes — the "magic number." A PNG starts with a fixed 8-byte signature. A PDF starts with `%PDF-`. A ZIP (and everything built on ZIP: docx, xlsx, jar) starts with `PK\x03\x04`. These aren't conventions a client can forget to set — they're required by the file format's own spec, so any tool that can actually *open* the file as that type had to write those bytes.

The validation move: after the object lands in storage, pull the first chunk of bytes (a small ranged GET is enough — you don't need the whole file for this check) and run it through a magic-byte sniffing library, or check the signature yourself for the handful of formats you accept. Compare the sniffed type against your allowlist, not against whatever `Content-Type` the client declared. If they disagree, that's not a warning to log and move on from — it's a rejection.

> **Common misconception:** "I already validate `Content-Type` and file extension client-side, so the server just needs to double-check the same header." Client-side and header checks validate a *string*. Magic-byte sniffing validates the *bytes*. A file can pass every string check and still be a polyglot — bytes that are simultaneously a valid GIF and a valid JavaScript file, crafted so an `<img>` tag renders it as an image while a `<script src>` executes it as code. Only inspecting the actual byte structure catches that. Extension and header checks are a UX nicety for honest users, not a security control.

### Enforce size twice

Size has to be bounded before the bytes exist and re-checked after, for two different reasons.

**Before (in the presign step):** most storage providers let you constrain a presigned upload with conditions — a maximum content-length the presigned policy will accept. This is a cheap first gate: it makes storage itself refuse an oversized upload rather than accepting it and making you clean up afterward. But treat this as a courtesy backstop, not the enforcement point — policy conditions vary by provider in how strictly and how early they're enforced, and a client can attempt to upload something huge before it gets cut off, burning bandwidth and time regardless of whether storage eventually rejects it.

**After (post-upload check):** once the object exists, ask storage for its actual size — a metadata call, not trusting anything the client said. If it's over your real limit, delete the object and mark the upload rejected. This is the check that actually matters, because it's based on ground truth: what storage says it received, not what the client claimed it was sending.

Why both? Because the pre-check is cheap insurance against wasted transfer and abuse, but it's advisory — you don't fully control how tightly it's enforced, and you shouldn't build your actual size guarantee on a client-influenced number. The post-check, against storage's own report of what it stored, is the one you can actually stand behind.

### Mint your own key — never trust the client's filename

The filename the client sends is display text, not an identifier. Using it as the storage key invites path traversal (`../`), collisions (two users both upload `photo.jpg`), overwrites (a malicious client deliberately reuses another user's key to clobber their file), and injection into anything that later renders the filename unescaped.

The fix is one you may have already half-built at the presign step in rung 3: your server generates the key — typically something opaque and unique like a UUID, scoped under a predictable prefix (`uploads/{user_id}/{uuid}`). The client-supplied filename, if you keep it at all, is stored as a separate metadata field (`original_filename`) purely for display — e.g., what to show in a download prompt — and is *never* used to construct a path, a database key, or anything that touches the filesystem or gets interpreted as a command. Sanitize it anyway if you display it (escape it for whatever context you render it in), because "just for display" is exactly the surface that turns into stored XSS if you forget.

### Validate after upload, because the bytes bypassed your server

This is the structural consequence, stated plainly: with presigned direct-to-storage uploads, there is no request handler in the path of the actual bytes for you to validate inside. Validation cannot be synchronous with the upload. It has to be a distinct, second step, triggered after the object exists:

- The client can call back "I'm done" (weak — a client can lie or never call back) — this is a UX signal, not a trust signal.
- Storage itself can emit an event when an object is created (strong — this is what rung 5 covers in depth: the event-to-job pipeline). This lesson doesn't need you to build that whole pipeline, just to understand *why* validation is necessarily post-hoc: point at rung 5 for the mechanism, and treat "an object exists in the bucket" and "an object has been validated and is safe to serve" as two different, non-simultaneous states.

Until validation runs, the object should not be reachable by anything that serves it to other users. That's the seed of the pending-to-ready state machine rung 5 formalizes — for this lesson, the takeaway is narrower: don't let "uploaded" silently mean "validated."

## The workflow (copy this)

```mermaid
sequenceDiagram
    participant Client
    participant App as App Server
    participant Storage as Object Storage
    participant Validator as Validation Job

    Client->>App: Request presigned URL (declared type, size, filename)
    App->>App: Mint own key (UUID), record size/type policy
    App-->>Client: Presigned URL scoped to that key
    Client->>Storage: PUT bytes directly
    Storage-->>Client: 200 OK
    Note over Storage: Object exists, status = pending
    Storage-->>Validator: Object-created event (or client "done" ping)
    Validator->>Storage: Ranged GET (first bytes) + HEAD (real size)
    Validator->>Validator: Check magic bytes vs allowlist
    Validator->>Validator: Check real size vs limit
    alt fails checks
        Validator->>Storage: Delete object
        Validator->>App: Mark upload rejected
    else passes checks
        Validator->>App: Mark upload valid (status = ready-for-next-step)
    end
```
**The client's claims only ever gate the UI; every enforcement decision is made against bytes storage actually received, after they've landed.**

Concretely, for a single upload:

1. **At presign time:** generate your own opaque key. Do not derive it from the client filename. Attach a maximum-size condition to the presigned request if your storage provider supports it.
2. **Record intent:** before returning the presigned URL, write a row (or equivalent) capturing: the key you minted, the declared type/size/filename (for reference only), the requesting user, and a status of `pending`.
3. **Let the client upload directly.** Your server does nothing while this happens — that's the architectural win from rung 3.
4. **On completion signal** (event or callback — mechanism is rung 5's job): fetch real metadata from storage — actual size via HEAD, actual type via a ranged GET of the leading bytes run through magic-byte sniffing.
5. **Compare against policy:** is the real size within your accepted range? Is the real type in your allowlist? Do they roughly match what was declared (mismatch alone isn't always fatal — a `.jpeg` sniffing as `image/jpeg` when declared `image/jpg` is fine — but a declared image sniffing as an executable is not)?
6. **On failure:** delete the object from storage immediately. Update your record to `rejected` with a reason. Never let a rejected object linger reachable.
7. **On success:** update your record to `valid` (or whatever your next stage calls it). This is the object's first trustworthy state — everything downstream (thumbnailing, virus scan, serving) can now build on "this is really what it claims to be and it's within bounds," even though none of that is "safe" yet — that's rung 6's job.

## Produce the artifact

Write the post-upload validation function for one file type family (pick images: PNG/JPEG). Assume you receive the storage key and can do a ranged read and a metadata HEAD against storage. Pseudocode is fine, real code is better — the shape matters more than the language:

```
function validateUpload(key, declaredType, maxBytes):
    meta = storage.head(key)
    if meta.size > maxBytes:
        storage.delete(key)
        return reject("size exceeds limit: " + meta.size)

    header = storage.getRange(key, 0, 32)  # first 32 bytes is plenty for common formats
    sniffedType = sniffMagicBytes(header)

    if sniffedType not in ALLOWED_TYPES:
        storage.delete(key)
        return reject("not an allowed type: " + sniffedType)

    # optional: flag but don't necessarily reject on declared/sniffed mismatch
    if sniffedType != declaredType:
        log("type mismatch: declared " + declaredType + " sniffed " + sniffedType)

    return accept(sniffedType, meta.size)
```

Then write down, in a sentence each:
- What `ALLOWED_TYPES` should contain for your actual use case, and why not "anything."
- What `maxBytes` should be, and whether it differs by file category (avatar vs. document vs. video).
- What happens to the *database row* tracking this upload in the reject case vs. the accept case — don't leave it implicit.

This is deliberately small. The point isn't to build the whole validation service (rung 5 covers the job/event plumbing, rung 6 covers scanning) — it's to make you write, explicitly, the two comparisons (real size vs. limit, real bytes vs. allowlist) that this lesson is about, so they're not hand-waved.

## Pitfalls

- **Trusting `Content-Type` because "the browser sets it correctly."** Browsers set it from extension-sniffing on the client's machine, which the client fully controls. Anyone hitting your presign endpoint programmatically (Postman, curl, a script) sets it to whatever they want.
- **Checking size only via `Content-Length` before upload.** That header is client-supplied and can be wrong — sometimes innocently (chunked transfer, proxies), sometimes not. Always re-check against what storage actually stored.
- **Using the client filename as the storage key "just this once" for convenience.** This is how path traversal and overwrite bugs get into production — it only takes one code path that skips key minting.
- **Treating a declared/sniffed type mismatch as unconditionally fatal without thinking about false positives.** Some legitimate tools produce slightly nonstandard headers. Log mismatches, decide deliberately whether to hard-reject or soft-flag per format — but never *skip* the sniffing check because you're worried about false positives; that throws out the actual security control.
- **Validating synchronously in the presign handler.** The bytes don't exist yet when you're generating the presigned URL — there is nothing to validate at that point except the client's claims. Real validation has to happen after upload completes, against the second call.
- **Forgetting to delete rejected objects.** A rejected upload that stays in the bucket is a rejected upload that's still occupying storage, still has a valid key, and — if anything upstream is sloppy about checking status before serving — still reachable.
- **Sniffing too little or too wrong a slice of bytes.** Some formats need more than the first few bytes to disambiguate (e.g., some container formats), and reading from the wrong offset gives you garbage. Use a real magic-byte/MIME-sniffing library rather than hand-rolling signature checks unless your format set is trivially small.
- **Conflating "validated" with "safe."** A file can be a genuine, correctly-sized JPEG and still carry embedded malicious payloads exploiting an image-parsing library, or a genuine ZIP that's a decompression bomb. This lesson's checks (type, size, key) are necessary but not sufficient — rung 6 covers the hazard-treatment layer on top.

## Terms used

- **Magic bytes / magic number** — a fixed byte sequence near the start of a file that identifies its true format, defined by the format's own specification, independent of filename or declared header.
- **MIME sniffing** — inspecting a file's actual bytes to determine its content type, as opposed to trusting a declared `Content-Type` header.
- **Allowlist** — an explicit set of accepted values (here, file types) where anything not listed is rejected by default, as opposed to a denylist of known-bad values.
- **Opaque key** — a storage identifier (e.g., a UUID) with no meaning derived from user input, chosen specifically so it can't be guessed, collided with, or used for path traversal.
- **Presigned URL condition / policy** — constraints (max size, allowed content-type, expiry) a storage provider lets you attach to a presigned upload URL at generation time, enforced by storage rather than your app.
- **Polyglot file** — a single byte sequence that is simultaneously valid under two or more file format interpretations (e.g., valid GIF and valid JS), used to slip past naive single-check validation.
- **Ranged GET** — an HTTP request for a byte subrange of an object (via the `Range` header), used here to fetch just enough leading bytes for magic-byte sniffing without downloading the whole file.
- **HEAD request** — an HTTP request that returns an object's metadata (size, content-type as stored, etag) without transferring its body.

## Going deeper

- Look up your specific storage provider's presigned POST/PUT policy conditions (e.g., content-length-range style constraints) — the exact mechanism and how strictly it's enforced varies by provider and is worth reading current docs for rather than assuming.
- Look into an established magic-byte/MIME-sniffing library for your language rather than hand-rolling signature tables — format signatures have edge cases (multiple valid signatures per format, offset variations) that a maintained library has already chased down.
- Read about polyglot files and GIFAR-style attacks to build real intuition for why byte-level sniffing (not just "check the first few bytes match *a* known signature") matters — the interesting attacks specifically target validators that stop at the first match.
- This lesson stops at "is it real and in-bounds." The next two rungs build directly on it: rung 5 (event-to-job) is the *mechanism* for triggering this validation asynchronously and tracking pending-to-ready state; rung 6 (quarantine and scan) is what runs *after* this validation passes, treating even a validated file as hazardous until scanned.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why can't you validate an uploaded file's real bytes inside the same request handler that issues the presigned URL?**
   Because at presign time, the file hasn't been uploaded yet — the presigned URL request happens *before* the client sends bytes to storage. The handler has no bytes to inspect, only the client's declared claims about a file that doesn't exist in your system yet.

2. **A client declares `Content-Type: image/png` and a size of 2MB. What two independent facts do you re-check after upload, and against what source of truth do you check each?**
   Real size, checked via a HEAD/metadata call to storage (what was actually stored, not what the client claimed). Real type, checked via magic-byte sniffing of the actual leading bytes fetched with a ranged GET (what the file structurally is, not what header the client set).

3. **Why is it unsafe to use the client-supplied filename as the object's storage key, even after you've validated the file's type and size?**
   The filename is free text the client controls — it can contain path traversal sequences, collide with another user's key (causing overwrites), or later get rendered unescaped and become stored XSS. Type and size validation say nothing about whether the filename is safe to use as an identifier; that's a separate risk, addressed by minting your own opaque key and keeping the client filename as display-only metadata.

4. **What state should an uploaded-but-not-yet-validated object be in, and why does that matter?**
   Something like `pending` — not servable, not treated as trustworthy. It matters because the object physically exists in storage the moment the client's PUT succeeds, before any validation has run; if your system treats "exists in the bucket" as equivalent to "safe to serve," you're serving unvalidated (and in rung 6's terms, unscanned) content to users.

5. **Why is a magic-byte check strictly stronger than comparing the declared `Content-Type` header to an allowlist?**
   The header is a string the client set and fully controls, spoofable with zero effort. Magic bytes are structural evidence in the actual file content, required by the format spec — a file can't claim to be a valid PNG under magic-byte inspection without having a real PNG's byte structure (though it can still be crafted as a polyglot, which is why sniffing is necessary-but-not-alone-sufficient, not a silver bullet).

</details>

## TL;DR

- Everything the client declares about an upload (type, size, filename) is a UI hint, not a security fact — verify against the real bytes.
- Verify file type via magic-byte sniffing of actual content, never via `Content-Type` header or filename extension alone.
- Enforce size twice: a cheap pre-upload policy condition at presign time, and a real post-upload check against storage's own reported size — the second one is the check that actually counts.
- Never use the client-supplied filename as the storage key; mint your own opaque key (e.g., UUID) and keep the original filename as display-only metadata, sanitized wherever rendered.
- Because presigned uploads route bytes directly to storage, validation cannot be synchronous with the request — it must be a distinct post-upload step, triggered by an event or completion signal.
- An uploaded object is not automatically a validated object; track that distinction explicitly (e.g., `pending` vs `valid`) rather than treating "exists in bucket" as "safe."
- Reject fully: delete the object and mark the record rejected — don't leave failed uploads reachable in storage.
- This lesson answers "is it real and in-bounds"; rung 5 covers *how* you're notified to check, and rung 6 covers "is it safe" (malware, XSS-via-serving, decompression bombs) on top of a file that already passed these checks.
