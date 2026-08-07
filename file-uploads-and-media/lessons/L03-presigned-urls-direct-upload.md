# Presigned URLs — Bytes Off Your Server
> The app server signs permission slips, not files — the client hands the bytes straight to storage.

**Tier:** 3/10 - Presigned URLs — Bytes Off Your Server | **Lesson handle:** `presigned-urls-direct-upload`

## Intuition

Picture a shipping company. You could make every customer walk into your office, hand you a package, and watch you personally carry it to the warehouse across town. That's what a naive upload endpoint does: the browser sends bytes to your app server, your app server holds them in memory or on disk, then your app server turns around and forwards them to object storage. You've turned yourself into a courier for something you have no reason to touch.

The alternative: you write the customer a signed permission slip — "this specific person may drop off this specific package at bay 14, before 3pm, and nowhere else" — and they take it straight to the warehouse themselves. You never see the package. You never carry it. You just authorized the drop-off.

That permission slip is a **presigned URL**. Your app server's only job in the upload path becomes: decide *whether* this user is allowed to upload *this kind of thing* to *this specific location*, and cryptographically sign a URL that proves that decision was made — without ever routing the bytes through itself.

This is the spine of the whole guide. Lesson 1 explained why buffering bytes through your app server is dangerous (memory, worker threads, timeouts, all held hostage by however slow or large the upload is). Lesson 2 gave you the bucket model — a place bytes live once they've been authorized. This lesson is the actual mechanism that connects "user has a file" to "file is in the bucket" without your server ever being in the data path.

## What's actually happening

A presigned URL is a normal storage-provider URL (S3, GCS, Azure Blob, R2, whatever) with extra query parameters bolted on: who's asking, what they're allowed to do, until when, and a signature proving the whole thing was authorized by someone holding the storage credentials.

Object storage APIs are, underneath, just HTTP requests authenticated by a signature computed from your secret access key. Normally your backend computes that signature itself when it talks to storage directly — the key never leaves the server. A presigned URL is what happens when your server computes that same signature *in advance*, for a request *someone else* is going to make, and hands over the URL (not the key) to do it. The storage provider, upon receiving the actual PUT request, recomputes the expected signature from the same parameters and its own copy of the secret, and if it matches, honors the request — no idea who the caller is beyond "held a URL signed by someone who has the key."

That's the whole trick: signing is delegable, the secret key is not. You can hand out one specific, narrow, time-boxed capability without handing out the master key that could do anything.

What gets encoded into that signature is what turns "delegable" into "safe":

- **The exact key (path)** the object will be written to — the client can't redirect the upload to overwrite someone else's file or escape into a different prefix.
- **The HTTP method** — typically PUT for a single-shot upload — so the URL can't be repurposed to delete or list.
- **An expiration timestamp** — usually minutes, not hours. A presigned URL is a live credential; every minute it's valid is a minute someone who intercepts it (browser history, a proxy log, a screenshot of a network tab) can use it.
- Optionally, **conditions on the request itself** — expected `Content-Type`, a maximum `Content-Length`, sometimes a required checksum header. This is the difference between "you may PUT to this key" and "you may PUT *a JPEG under 10MB* to this key," and it matters a lot (more in Lesson 4).

Two shapes of presigned URL show up in practice:

1. **Presigned PUT** — the storage provider hands back one URL, the client does a single `PUT` with the whole file body against it. Simple, works for anything that fits comfortably in one request. This is what we'll build in this lesson.
2. **Presigned POST (browser form upload)** — instead of one URL, the server returns a URL plus a set of form fields (including a signed policy document) that the client submits as `multipart/form-data`, often straight from an HTML `<form>`. More ceremony, but it lets you enforce a whole policy — size ranges, required fields, content-type prefixes — declaratively, and it's friendlier to raw browser forms without JavaScript doing a manual PUT.

Both exist because different storage providers historically favored one or the other, and both accomplish the same goal. For big files you'll eventually reach for multipart upload (many presigned URLs, one per chunk — that's Lesson 7). For now, hold the single-PUT shape in your head; it's the atomic unit everything else builds on.

The critical mental shift: **your app server's involvement is now a signing decision, made once, before any bytes move.** Everything after that — the actual transfer, retries on flaky connections, however long a slow mobile upload takes — happens entirely between the client and the storage provider. Your server is free the instant it returns the signed URL.

```mermaid
sequenceDiagram
    participant C as Client (browser)
    participant A as App server
    participant S as Object storage

    C->>A: "I want to upload avatar.jpg, 2.1MB, image/jpeg"
    A->>A: Auth check + validate declared type/size
    A->>A: Mint storage key (e.g. users/123/avatars/uuid.jpg)
    A->>S: Sign PUT request for that key (server-side, secret never leaves)
    A-->>C: Presigned URL (expires in ~5 min)
    C->>S: PUT file bytes directly to presigned URL
    S-->>C: 200 OK
    C->>A: "Upload finished" (or A learns via storage event, Lesson 5)
```

**The app server appears exactly twice — to authorize and to learn the outcome — and never in between while bytes are moving.**

The client-side half matters too, and it's where a lot of the UX in later lessons (progress bars, cancel buttons, drag-and-drop) actually attaches. Once the client holds a presigned URL, it's making a plain HTTP PUT to a third-party host. That means:

- Progress events come from the browser's `XMLHttpRequest`/`fetch` upload progress APIs watching *that* PUT, not from your app server (your server isn't watching anything, it already left the conversation).
- A cancel button aborts *that* request.
- If it fails partway (network drop, laptop sleeps), the client can retry against the *same* presigned URL, as long as it hasn't expired yet.
- If it expires mid-upload, the client has to go back to your server and ask for a new one. This is a real UX case to design for, not an edge case to shrug off — anyone on a slow connection uploading a large file on a short-lived URL will hit it.

## The workflow (copy this)

The concrete request/response contract, provider-agnostic (S3-compatible storage — S3, R2, MinIO, GCS with S3 interop, etc. — is the common case; adapt field names to your provider's SDK):

**1. Client asks the app server for permission to upload.**

```
POST /api/uploads/request
{
  "filename": "vacation-photo.jpg",
  "contentType": "image/jpeg",
  "size": 2114302
}
```

The client sends what it *claims* the file is. Treat every field here as a hint, not a fact — Lesson 4 is entirely about why. For this lesson, the app server does the minimum sane checks before signing anything:

- Is this user authenticated and allowed to upload at all?
- Is the claimed content-type in an allowlist for this upload slot (e.g., avatar uploads only accept `image/*`)?
- Is the claimed size under some sane ceiling for this upload type?

**2. App server mints a storage key and signs a URL.**

Never let the client choose the storage key. Generate it server-side — typically something like `{tenant-or-user-id}/{purpose}/{uuid}.{ext}` — so a malicious or buggy client can't overwrite another user's object, can't traverse into a different prefix with `../`, and can't collide with an existing key. The extension can come from the validated content-type, not from the client's filename string.

```python
# pseudocode, S3-compatible SDK
key = f"users/{user.id}/avatars/{uuid4()}.jpg"

url = storage_client.generate_presigned_url(
    method="PUT",
    bucket="user-uploads",
    key=key,
    expires_in=300,  # seconds
    conditions={
        "Content-Type": "image/jpeg",
        "Content-Length-Range": (0, 10_000_000),
    },
)

# record the pending upload before handing out the URL
db.uploads.insert(user_id=user.id, key=key, status="pending", expires_at=now()+300)

return {"uploadUrl": url, "key": key}
```

That `db.uploads.insert` with `status="pending"` matters more than it looks — it's the seed of the state machine in Lesson 5. Right now, just know: the moment you sign a URL, something in your system should know an upload *might* be about to happen, so you can reconcile later (did it complete? did it never show up? did it expire unused?).

**3. Client PUTs the bytes directly to storage.**

```javascript
await fetch(uploadUrl, {
  method: "PUT",
  headers: { "Content-Type": "image/jpeg" },
  body: file, // the raw File/Blob from an <input type="file"> or drop event
});
```

No auth header pointing at your app, no API key, nothing your backend issued for general use — just the presigned URL itself carries the authorization. The `Content-Type` header sent here has to match what was baked into the signature, or the storage provider will reject the request with a signature mismatch. This is a common first-integration bug: client sends `image/jpg`, server signed for `image/jpeg`, mismatch, mysterious 403.

**4. Client tells the app server the upload is done (or the app server finds out another way).**

```
POST /api/uploads/complete
{ "key": "users/123/avatars/9f2e....jpg" }
```

This confirmation is a *hint*, not proof — a client can lie about completion, or crash before sending it. The reliable version of "how does the server actually know" is Lesson 5's storage-event pattern. For this lesson, the important thing is just that the server flips its pending record forward, and doesn't treat "client said complete" as authoritative for anything security-sensitive.

```mermaid
flowchart TD
    A[Client wants to upload a file] --> B{App server: caller allowed?<br/>declared type/size sane?}
    B -- no --> R[Reject, no signature issued]
    B -- yes --> C[Server mints storage key<br/>server decides the path, not client]
    C --> D[Server signs PUT URL<br/>scoped to key + type + size + short TTL]
    D --> E[Server records pending upload]
    E --> F[Client PUTs bytes directly to storage]
    F --> G{Storage validates<br/>signature + conditions}
    G -- mismatch/expired --> H[403, client must re-request a URL]
    G -- match --> I[Object stored]
```

**The only branch point your app server controls is before signing — everything after is between the client and storage, and the server has to re-establish trust afterward rather than assume it.**

## Produce the artifact

Build the two-endpoint contract above for one concrete upload slot — pick something narrow, like "user avatar upload," so the allowlist is obvious. You need:

1. `POST /uploads/request` — validates the caller and a content-type/size allowlist, mints a server-generated key, calls your storage SDK's presign function, records a pending row, returns `{ uploadUrl, key }`.
2. `POST /uploads/complete` — accepts a key, marks the pending row as client-reported-complete. (You don't need the real verification machinery yet — that's Lesson 5. Just wire the shape.)
3. A client-side snippet — even a `curl` script is fine — that calls step 1, then does a raw `PUT` of a real file to the returned URL, then calls step 2.

Verification, in order:

- **Signed URL rejects a wrong content-type.** PUT the file with a `Content-Type` header that doesn't match what was signed. Confirm storage returns a signature-mismatch error, not a silent success.
- **Signed URL rejects after expiry.** Set `expires_in` to something absurdly short (5 seconds) temporarily, wait it out, PUT, confirm rejection. Put the real TTL back afterward.
- **Two requests for the same logical upload produce two different keys.** Call `/uploads/request` twice with identical input; confirm the returned keys differ (proves the server is minting keys, not trusting client input).
- **The app server process never sees the file bytes.** Watch your app server's logs/memory during the PUT step — nothing should log a body size matching the file, no multipart parsing should fire. If you can, literally kill the app server after step 1 returns and *before* doing the PUT — the upload should still succeed, because storage never needed the app server again.

That last check is the one that proves you actually built the spine of this lesson and not just a fancier version of the naive relay.

## Pitfalls

- **Trusting the client's declared content-type or size as final truth.** The allowlist check at request time is a courtesy gate, not a guarantee — a client can request a signed URL claiming `image/jpeg` and then PUT arbitrary bytes with a spoofed `Content-Type` header, or a completely different tool can construct its own PUT if it somehow gets the URL. The signature enforces *some* of what you declared (S3 conditions can pin content-type and a size range), but not what's *inside* the bytes. That's exactly why Lesson 4 exists — presigning narrows the blast radius, it doesn't validate content.

- **Letting the client choose the storage key.** If your request endpoint accepts a `key` or `path` from the client instead of generating one server-side, you've opened the door to overwriting other users' objects, path traversal into unintended prefixes, and key collisions. The key is a server decision, always.

- **Long-lived presigned URLs "for convenience."** A URL valid for 24 hours sitting in a browser's network tab, a server access log, or a shared screenshot is a live credential for that entire window. Keep expiry tight (single-digit minutes for interactive uploads) and make the client's job be "ask for a fresh one if this one dies," not "here's a URL good for the rest of the day."

> **Common misconception:** "The presigned URL *is* the authentication." It isn't — it's authoriz*ation* for one narrow action, already decided. The authentic*ation* (who is this user, are they logged in, do they own this account) happened in the step *before* signing, inside your app server's normal auth middleware, same as any other API call. If you skip real auth on the `/uploads/request` endpoint because "the presigned URL will handle security," you've handed out signed permission slips to anyone who asks, logged in or not.

- **Forgetting the request endpoint itself needs rate limiting / authz.** Signing is cheap for you to compute but not free for the world — an unauthenticated or unthrottled `/uploads/request` endpoint lets anyone mint unlimited presigned URLs into your bucket, which is a storage-cost and abuse vector even before a single byte is uploaded.

- **No record of "this key was ever signed for."** If you don't persist a pending-upload row before returning the URL, you have no way to distinguish a legitimate signed-but-unused URL from an object that appeared in your bucket from nowhere. That row is small now; it becomes the backbone of the event pipeline in Lesson 5 and the orphan-reaping story in Lesson 10.

- **Mismatched `Content-Type` between the sign call and the PUT call.** The single most common "my presigned upload just returns 403 and I don't know why" bug in practice. Whatever content-type (and any other signed condition) you pass to the presign function has to be sent verbatim in the client's PUT headers, byte for byte.

## Terms used

- **Presigned URL** — a storage-provider URL with an embedded, time-limited, cryptographically signed authorization for one specific request (method + path + optional conditions), generated by someone holding the real credentials so the bearer of the URL doesn't need to.
- **Direct-to-storage upload** — the client sends file bytes straight to the storage provider using a presigned URL, never routing through the app server.
- **Signing** — computing a cryptographic signature over a request's parameters using a secret key, which the receiving service can independently recompute and compare to authenticate the request without the requester holding the secret.
- **Expiration (TTL)** — the window during which a presigned URL remains valid; after it elapses, storage rejects requests against it regardless of signature correctness.
- **Presigned PUT** — a single presigned URL against which the client performs one HTTP PUT with the entire file body.
- **Presigned POST / form upload** — a presigned URL paired with a signed policy document and form fields, submitted as a browser multipart form; supports declarative conditions like size ranges more naturally than a plain PUT.
- **Storage key** — the path-like identifier under which an object will live in the bucket; must be server-generated to prevent overwrite/traversal abuse (see Lesson 2 for the bucket model this sits inside).
- **Pending upload record** — a row your app server writes before handing out a signed URL, tracking that an upload was authorized but not yet confirmed; the seed of the state machine covered in Lesson 5.
- **Signed condition** — a constraint (content-type match, content-length range, etc.) baked into the signature itself, enforced by the storage provider at request time, not just checked by your app server before signing.

## Going deeper

- Read your storage provider's own presigned URL documentation for the exact SDK call and the full set of condition types it supports (S3's `generate_presigned_url`/`generate_presigned_post`, GCS's signed URLs, Azure's SAS tokens) — the concept here is universal, the parameter names are not, and getting them right for your provider avoids the content-type-mismatch class of bug above.
- Look at how your provider handles **presigned GET** URLs too — the same mechanism, inverted, is how you serve private objects for download/viewing without making the whole bucket public. That's a preview of Lesson 9 (signed URLs at the CDN edge), but it's worth noticing now that presigning isn't upload-only.
- If you use a browser file input or drag-and-drop, look at the native `fetch`/`XMLHttpRequest` upload progress events (`xhr.upload.onprogress`) — this is the hook point for progress bars once uploads move off your server and you can no longer report progress from your own API.

## Check yourself

1. Why is the storage key generated by the server rather than accepted from the client?
2. What exactly does the presigned URL's signature guarantee, and what does it *not* guarantee about the uploaded bytes?
3. A client reports "upload complete" to your API. Why is that report alone not sufficient proof that the object exists in storage?
4. Why should presigned URLs expire in minutes rather than hours, and what UX problem does a short expiry create that you need to design for?
5. Your app server signs a URL and immediately shuts down for a deploy before the client PUTs the file. Does the upload still succeed? Why?

<details>
<summary>Answers</summary>

1. A client-supplied key could overwrite another user's object, traverse into an unintended prefix, or collide with an existing key. Only the server should decide where an object lives.
2. It guarantees the request matches what was authorized at signing time — the exact key, method, and any embedded conditions like content-type or size range. It does not guarantee the bytes inside the upload are actually what that content-type claims to be; that requires post-upload validation (Lesson 4).
3. The client could be lying, crash before sending the report, or the network call could fail silently — client-reported completion is a hint, not proof. Real confirmation requires the app server to learn from storage itself (a storage event, Lesson 5), not trust the client's word.
4. A live presigned URL is a usable credential for as long as it's valid; leaked URLs (logs, browser history, screenshots) stay exploitable for that whole window, so short expiry limits exposure. The UX cost is that a slow upload can outlive the URL and fail partway, so the client needs to detect that and request a fresh URL to resume/retry.
5. Yes — the presigned URL's validity doesn't depend on the app server staying up. The signature was already computed and embedded in the URL; storage verifies it independently. The app server's job ended the moment it returned the URL.

</details>

## TL;DR

- Presigned URLs let the app server *authorize* an upload without ever touching the bytes — signing is delegable, the secret key is not.
- The server signs a URL scoped to one key, one method, a short expiry, and optional conditions (content-type, size range); storage independently verifies the signature on the actual request.
- The storage key is always server-generated — never accept a client-supplied path.
- Two flows exist: presigned PUT (single URL, one PUT) and presigned POST/form upload (URL + signed policy fields, for browser forms and richer conditions).
- Auth and authorization happen *before* signing, in your normal app server middleware — the presigned URL is not itself an authentication mechanism.
- Record a pending-upload row before handing out the URL; client-reported "complete" is a hint, not proof (Lesson 5 covers real confirmation).
- Keep expiry short (minutes); design the client to request a fresh URL if one expires mid-upload.
- What the signature enforces (path/method/declared conditions) is not the same as validating what's actually inside the bytes — that's the next lesson.
