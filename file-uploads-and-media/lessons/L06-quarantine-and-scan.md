# Quarantine and Scan
> An unscanned upload isn't a file yet — it's a hazardous package sitting in your storage bucket, and "ready" is a claim you have to earn.

**Tier:** 6/10 - Quarantine and Scan | **Lesson handle:** `quarantine-and-scan`

## Intuition

Picture a hospital receiving a package labeled "biological sample." Nobody hands it straight to a nurse to open at a patient's bedside. It goes to a receiving area, gets logged, gets tested, and only after it clears does it move into the part of the building where people are. The receiving area exists precisely because the label on the box is not proof of what's inside.

A file your user just uploaded is that package. You already learned (Lesson 4) not to trust the client-declared MIME type or filename — you sniff magic bytes and enforce your own size limits. But magic-byte sniffing tells you "this is structurally a PNG," not "this PNG is safe to store, serve, and let other users' browsers execute." A file can be a perfectly valid JPEG and still carry a virus payload appended after the image data. It can be a perfectly valid SVG — a well-formed XML document — and also be a JavaScript program that steals session cookies the moment a browser renders it. It can be a perfectly valid ZIP that decompresses to 50 terabytes.

This lesson is about the gap between "the bytes are structurally the file type they claim to be" and "the bytes are safe to keep and serve." Closing that gap requires a physical holding area (quarantine), an inspection step (malware scanning) before anything is promoted out of it, and a set of serving-time defenses for hazards that no scanner catches because they aren't malware in the traditional sense — they're the file format itself being hazardous.

## What's actually happening

Recall the pipeline from Lesson 5: client uploads directly to storage via a presigned URL, storage emits an event, a job runs, and a state machine moves the object from `pending` to `ready`. Quarantine and scanning slot into that state machine as a mandatory gate — not an optional enrichment step like thumbnail generation, but a blocking checkpoint that nothing can bypass on the way to `ready`.

**Why a physically separate quarantine location, not just a status flag?**

You could imagine just tagging an object `status: unscanned` in the same bucket everything else lives in, and trusting every code path to check that tag before serving it. That works right up until one code path forgets — a new feature, a debug script, a CDN configuration that serves straight from the bucket, a teammate six months from now who doesn't know the convention. A status flag is a promise that every future reader has to remember to keep. A separate quarantine bucket (or prefix with bucket policies that deny public/CDN access) is a promise enforced by infrastructure: even if application code forgets to check a flag, the unscanned object is physically unreachable by anything that serves public traffic. Defense in depth means the guarantee doesn't live only in your application logic.

So the real shape is: uploads land in a quarantine bucket that has no public read access and is not fronted by your CDN. A scan job picks up the object, runs it through a malware scanner, and only on a clean result does it get *copied* (not moved-in-place, copied — so the quarantine copy can be independently deleted/audited) to the production bucket that the CDN and app can read from. A dirty result deletes the quarantine copy and marks the record `rejected`.

```mermaid
sequenceDiagram
    participant Client
    participant Storage as Quarantine bucket
    participant Queue
    participant Scanner as Scan worker
    participant Prod as Production bucket
    participant DB as App DB

    Client->>Storage: PUT via presigned URL
    Storage-->>Queue: object-created event
    Queue->>Scanner: scan job (key, bucket)
    Scanner->>Storage: fetch bytes
    alt clean
        Scanner->>Prod: copy object
        Scanner->>DB: status = ready
        Scanner->>Storage: delete quarantine copy
    else infected or unscannable
        Scanner->>DB: status = rejected (reason)
        Scanner->>Storage: delete quarantine copy
    end
```
**Nothing reachable by users ever holds an object that hasn't already passed the scanner.**

**What the scanner actually catches — and what it doesn't**

A malware scanner (commercial engines, or open tools like ClamAV) matches file bytes against signatures of known malicious patterns — embedded executables, macro payloads, known exploit shellcode, EICAR-style test strings. This is real and worth doing: it catches people using your upload feature as free file-hosting for malware distribution, and it catches the classic "renamed .exe" or "malicious macro in a .docx" cases.

It does **not** catch:
- Zero-day malware with no known signature.
- A file that is 100% valid and non-malicious in isolation but becomes dangerous *because of how you serve it* — an SVG with an embedded `<script>` tag isn't "infected," it's doing exactly what SVG is spec'd to allow, and the hazard only exists because you're about to hand it to a browser.
- A decompression bomb — a tiny, perfectly legitimate ZIP or PNG that expands to consume all available memory or disk when processed. That's not malware, it's an amplification attack on your infrastructure.
- Anything scanned before you had the real, decoded content — if you scan an encrypted archive, the scanner sees ciphertext and can't inspect the payload at all.

This is the core lesson: "scanned clean" is a necessary gate, not a sufficient one. You still need format-specific defenses for the things a signature-matching scanner structurally cannot see.

> **Common misconception:** "We run antivirus on uploads, so we're covered." Antivirus catches known malware signatures. It does not catch stored XSS via SVG/HTML content types, decompression bombs, path traversal in archive entries, or unsafe response headers on file downloads. Those are separate, deliberate defenses you build regardless of whether a scanner is present.

**The XSS-via-served-file problem**

This is the one engineers most often miss, so it's worth slowing down on. If your app lets users upload "images" and you accept SVG as an image type, you have accepted an XSS vector, because SVG is XML and XML can contain `<script>`, event handler attributes like `onload=`, and `<foreignObject>` embedding arbitrary HTML. If a browser renders that SVG inline (not just as an `<img>` — inline embedding, or navigating directly to the file URL) with a content-type that lets it execute as HTML/XML rather than as a flat image, the script runs in the context of whatever origin served it.

The blast radius depends entirely on what origin serves the file. This is why the origin and header choices in Lesson 9 (CDN serving) are actually part of your security posture, not just a performance concern:
- Serve user uploads from a **separate subdomain or cookieless domain** from your main app (e.g., `usercontent.example.com` instead of `app.example.com`), so even if a script executes, it has no access to your app's session cookies or localStorage.
- Send `Content-Disposition: attachment` for file types that have no business being rendered inline, forcing a download instead of in-browser execution.
- Send `X-Content-Type-Options: nosniff` so the browser can't override your declared content-type by sniffing the bytes and deciding to render something as HTML anyway.
- Send a strict `Content-Security-Policy` on the serving origin.
- For SVG specifically: either reject it outright, or run it through a sanitizer that strips scripts/event-handlers/foreignObject before it's ever promoted out of quarantine — because the sanitizer output is a *new*, known-safe file, not a hope that the original was fine.

The same class of problem applies more broadly than SVG: HTML files, uploaded `.js`, and even some PDF viewers with embedded JavaScript are all "valid files that are also active content." Your validation step (Lesson 4) decides what types you accept at all; this step decides how you neutralize the ones you do accept but that carry active-content risk.

**Decompression bombs and resource-exhaustion payloads**

A ZIP bomb is a small file that decompresses to an enormous one — sometimes through nested archives, sometimes through highly repetitive data that compresses at extreme ratios. A "pixel bomb" is the image equivalent: a tiny file whose declared dimensions decode to a bitmap that eats all available memory before you've even validated anything about the image content. Both are the same fundamental attack: get you to *allocate resources proportional to the decompressed size* rather than the uploaded size, on an asymmetry the attacker controls.

Defenses:
- Read declared dimensions/entry counts from file headers *before* fully decoding, and reject anything absurd relative to your product's real needs (nobody needs to upload a 60000×60000 pixel avatar).
- Set hard caps on decompressed/decoded output size and abort the operation the instant a stream exceeds it — don't decode fully then check.
- Do this decoding work in an isolated, resource-limited worker (memory/CPU cgroup limits, or a dedicated container) so a bomb that slips past your checks kills a sacrificial worker, not your whole scan fleet or app server.
- For archive uploads (if you accept them at all), also check for path traversal in entry names (`../../etc/passwd`-style) before any extraction step, and enforce a cap on total entry count as well as total decompressed size.

**Quarantine as a lifecycle state, not just a location**

Tie this back to the pending→ready state machine from Lesson 5. Quarantine adds states in between:

```mermaid
stateDiagram-v2
    [*] --> pending: upload event received
    pending --> scanning: scan job picked up
    scanning --> clean: scanner passes + format checks pass
    scanning --> rejected: malware found, or format hazard, or scan timeout
    clean --> ready: copied to production bucket
    rejected --> [*]: quarantine object deleted, user notified
    ready --> [*]
```
**"Ready" is not a status the upload event sets — it's a status only the scan step is allowed to grant.**

Two failure paths deserve explicit handling, because they're where teams get sloppy:
- **Scan timeout / scanner unavailable.** Fail closed, not open. If the scanner is down, the object stays in `pending`/`scanning` and is retried — it never silently defaults to `ready` because "the scanner didn't respond." An attacker who can knock over your scanning service should not thereby get a bypass.
- **Unscannable formats.** Encrypted archives, password-protected documents, and some proprietary formats can't be meaningfully scanned. Decide deliberately whether to reject them outright (usually the right call for a general-purpose upload feature) or route them through extra manual/stricter handling — don't let "scanner returned inconclusive" silently mean "treat as clean."

## The workflow (copy this)

1. **Uploads always land in a quarantine bucket/prefix** with no public read grant and no CDN origin pointing at it. This is a bucket policy, verified independently of application code.
2. **Storage event fires** on object creation in the quarantine bucket, enqueuing a scan job (same event-driven pattern as Lesson 5 — don't invent a second mechanism).
3. **Scan worker runs in an isolated, resource-capped environment** (own container/process with memory and CPU limits, no access to app secrets or your main network).
4. **Run the malware scanner** against the raw bytes. Any signature match -> `rejected`, delete quarantine object, stop.
5. **Run format-specific hazard checks**, independent of the malware scanner:
   - Re-verify magic bytes match the declared/validated type (belt-and-suspenders on Lesson 4's check, since bytes could differ from what was checked at presign time if your flow allows re-upload to the same key).
   - For SVG/HTML/active-content-capable types: sanitize (strip scripts, event handlers, foreign objects, external entity references) or reject.
   - For image formats: check declared dimensions against a sane ceiling before full decode; decode inside the resource-capped worker with a hard memory/time budget.
   - For archive formats: check entry count and total uncompressed size against caps before extracting; reject path-traversal entry names.
6. **Any hazard check failure -> `rejected`**, same as a malware hit. Delete the quarantine object, record the reason, don't leak scanner internals to the end user beyond "this file couldn't be accepted."
7. **All checks pass -> copy object to production bucket**, set DB status `ready`, delete the quarantine copy.
8. **Scanner error/timeout -> retry with backoff, stay in `pending`.** Never fail open to `ready`.
9. **At serving time (production bucket, independent of scanning), still apply**: `Content-Disposition: attachment` for non-renderable types, `X-Content-Type-Options: nosniff` always, a separate cookieless origin/subdomain for user content, and CSP on that origin. This is a second, independent layer — it protects you even against a hazard class the scan step didn't anticipate.

## Produce the artifact

Write the state machine and bucket topology for your own upload feature:

1. **Two-bucket (or two-prefix-with-policy) diagram.** Name your actual quarantine bucket and production bucket (or the prefix + IAM policy if you're using one bucket). Write out, literally, who/what has read access to each: app server, CDN, scan worker, nobody else. If the CDN can read the quarantine bucket today, that's your first fix.
2. **A table of accepted content types and their serving treatment**, e.g.:

| Type | Scanned for malware | Active-content risk | Serving treatment |
|---|---|---|---|
| JPEG/PNG/WebP | yes | pixel-bomb via dimensions | inline OK, dimension cap enforced |
| PDF | yes | embedded JS in some viewers | `Content-Disposition: attachment` |
| SVG | yes | script/event-handler XSS | sanitize before promotion, or reject |
| ZIP/archive | yes | decompression bomb, path traversal | entry/size caps, reject or don't accept |
| Plain text/CSV | yes | none material | inline OK with nosniff |

3. **Write the exact rejection reasons your state machine can produce** (`malware_detected`, `dimension_exceeds_cap`, `svg_unsanitizable`, `scan_timeout_retries_exhausted`, `archive_path_traversal`, `entry_count_exceeded`) and what user-facing message each maps to. This forces you to decide *now* which failures are retryable and which are terminal, instead of discovering it in an incident.

## Pitfalls

- **Trusting "scanned clean" as "safe to render."** Malware scanning and XSS/format hazard defense are two separate concerns that happen to share a pipeline stage. A clean scan says nothing about whether an SVG has a script tag.
- **Serving from the same origin/cookie domain as your app.** This turns a contained XSS-in-a-file bug into full session hijacking. The subdomain split is cheap insurance you only regret not having after the fact.
- **Failing open on scanner downtime.** If "scanner unreachable" ever results in a path to `ready`, an attacker's first move is to DoS your scanner.
- **Checking file size but not decompressed/decoded size.** Your upload size cap (Lesson 4) bounds the bytes that crossed the wire. It does nothing to bound what those bytes expand into once decoded.
- **Deleting the quarantine copy before confirming the production copy landed**, or vice versa — leaving either an orphaned quarantine object forever, or a race where a not-yet-scanned object briefly exists at a production key. Copy-then-verify-then-delete, in that order, with the delete only happening after the copy is confirmed.
- **Treating "unscannable" (encrypted archive, corrupt file, scanner engine doesn't support the format) as equivalent to "scanned and clean."** Silence from the scanner is not a pass.
- **Skipping sanitization because "we don't allow SVG uploads."** Check what your actual accept-list and magic-byte validation permit — SVG has a tendency to sneak in via "just accept anything image/* the browser reports," which is exactly the client-declared trust Lesson 4 warned against.
- **Running the scanner and decoders with the same privileges as the rest of your infrastructure.** The entire point of a resource-capped, isolated worker is that a payload which breaks the parser breaks a sacrificial box, not your fleet.

## Terms used

- **Quarantine bucket** — a storage location with no public/CDN read access, used to hold uploaded objects between arrival and a passing scan result.
- **Malware scanning** — matching file bytes against known-malicious signatures (commercial engines or tools like ClamAV); catches known threats, not zero-days or format-native hazards.
- **Fail closed** — on error/uncertainty, default to the safer state (stay unscanned/blocked) rather than the more permissive one.
- **Decompression bomb** — a small input engineered to expand to a very large output on decode/decompress, exhausting memory, disk, or CPU.
- **Content-Disposition: attachment** — a response header that tells the browser to download a file rather than render it inline.
- **X-Content-Type-Options: nosniff** — a response header preventing the browser from guessing (sniffing) a different content-type than the one declared, which would otherwise let it render a file as HTML despite a safer declared type.
- **Content Security Policy (CSP)** — a response header restricting what active content (scripts, embeds) a page/origin is allowed to execute or load.
- **Sanitization** — programmatically stripping the hazardous parts of a file (scripts, event handlers, external entity references) while preserving the rest, producing a new file you can trust because you built it, not because you hoped the original was safe.
- **Path traversal** — an archive entry name like `../../etc/passwd` designed to write outside the intended extraction directory.
- **Cookieless domain / separate origin** — serving user-generated content from a domain that shares no cookies or storage with your main application, so script execution there can't reach authenticated app state.

## Going deeper

- Read up on the **EICAR test file** — a standard, harmless string every antivirus engine recognizes as "malware" for testing purposes. Use it to verify your scan pipeline actually rejects things, rather than trusting that it's wired up correctly.
- Look at **ClamAV** as a concrete open-source scanner to understand what a signature-based engine actually checks and how it's typically deployed (daemon + client, signature database updates).
- Read about **the "billion laughs" XML attack** and general **XML external entity (XXE)** attacks — SVG being XML means these apply to SVG uploads too, beyond just the `<script>` case discussed above.
- Look at how major platforms handle user-content domains in practice (e.g., why GitHub serves raw user content from `githubusercontent.com` rather than `github.com`) as a real-world instance of the cookieless-domain pattern.
- Research **container/process resource limits** (cgroups, or your cloud provider's equivalent) as the mechanism for building the "isolated, resource-capped worker" this lesson keeps referencing.

## Check yourself

<details>
<summary>Q1: Your malware scanner reports a file as clean. Is it now safe to serve inline in a browser? Why or why not?</summary>

Not necessarily. Malware scanning matches known malicious signatures — it says nothing about format-native hazards like an SVG with an embedded `<script>` tag, which is a structurally valid, non-malicious-by-signature file that is still dangerous to render inline. You need separate format-specific hazard checks (sanitization, content-type headers, origin isolation) in addition to a clean scan.
</details>

<details>
<summary>Q2: Why copy the object from quarantine to production instead of just moving it or changing a status flag in place?</summary>

A status flag is a promise every future code path has to remember to check — new features, debug scripts, CDN configs can all forget. A physically separate bucket with its own access policy makes the "unscanned objects aren't publicly reachable" guarantee enforced by infrastructure, not by every engineer's memory. Copying (not moving) also lets you keep the quarantine copy independently auditable/deletable until the production copy is confirmed to exist.
</details>

<details>
<summary>Q3: Your scan worker times out because the scanning service is overloaded. What should happen to the object's status?</summary>

It should stay in a non-ready state (e.g., `pending`/`scanning`) and be retried with backoff — never default to `ready`. Failing open on scanner unavailability means an attacker can bypass scanning entirely just by knocking the scanner over.
</details>

<details>
<summary>Q4: What's the difference between a decompression bomb and a malware payload, and why doesn't your antivirus scanner catch the former?</summary>

A decompression bomb is a small, non-malicious-by-signature file engineered to expand to an enormous size on decode — it's a resource-exhaustion attack on your infrastructure, not a payload the file "contains." A signature-based scanner looks for known malicious patterns in bytes; a bomb has no malicious pattern, it's just an extreme compression ratio or nested structure. You defend against it separately, with dimension/entry-count caps checked before full decode and hard limits enforced by a resource-capped worker.
</details>

<details>
<summary>Q5: Why serve user-uploaded content from a separate subdomain with no shared cookies, rather than from your main app's domain?</summary>

If a hazard slips through (e.g., an unsanitized SVG with a script) and executes in a browser, the blast radius is limited to whatever the serving origin can access. On a cookieless, separate subdomain, the executed script has no access to your app's session cookies or localStorage, containing what would otherwise be a session-hijacking vulnerability to a mostly harmless one.
</details>

## TL;DR

- Uploaded bytes that pass type/size validation (Lesson 4) are still not "safe" — they're unscanned hazards until proven otherwise.
- Quarantine is a physically separate bucket/prefix with no public or CDN read access, enforced by infrastructure policy, not an in-band status flag.
- Malware scanning (signature matching) catches known threats but not zero-days, XSS-via-active-content-formats, or decompression bombs — treat it as one gate among several, not the whole defense.
- SVG/HTML/active-content formats need sanitization or rejection because they can be 100% valid, non-malicious-by-signature, and still execute arbitrary script in a browser.
- Decompression bombs are defeated by checking declared size/dimensions/entry counts before full decode, hard caps on decoded output, and running decode in a resource-capped, isolated worker.
- Fail closed: scanner timeout or unavailability keeps the object out of `ready`, never defaults to it.
- Serving-time headers (`Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`, CSP) and a cookieless serving subdomain are an independent second layer of defense, worth having even if scanning is perfect.
- Copy from quarantine to production only after all checks pass; delete the quarantine copy only after the production copy is confirmed.
- "Unscannable" (encrypted archive, unsupported format) is not the same as "scanned clean" — decide deliberately how you handle it, don't let it default to pass.
