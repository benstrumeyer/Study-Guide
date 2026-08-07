# The Bucket Model
> Object storage is a flat, dumb, durable filing system for bytes — and every design decision you make on top of it starts from that flatness.

**Tier:** 2/10 - The Bucket Model | **Lesson handle:** `the-bucket-model`

## Intuition

Imagine a warehouse with no aisles, no shelves, no folders — just an enormous flat floor. Every item you drop off gets a sticker with a unique barcode. To get an item back, you don't walk to "Shelf 4, Bin B" — you hand the warehouse the barcode and it retrieves the item instantly, no matter how many millions of items are on the floor. That warehouse doesn't care what's inside the box. It doesn't index the contents, doesn't open it to check, doesn't care if it's a photo, a zip file, or a video. It cares about exactly three things: the barcode, a label describing what's inside (so whoever picks it up knows how to handle it), and who's allowed to ask for it.

That warehouse is object storage. The barcode is the **key**. The item is the **object**. The label is the **content-type** (and other metadata). And "who's allowed to ask for it" is **access control**, which defaults to nobody.

Coming from a filesystem or a database, this is a mental model shift. Filesystems have real directories — `mkdir` creates a thing, `ls` walks a tree, moving a folder is one operation on many files at once. Databases have tables, rows, foreign keys, transactions across rows. Object storage has none of that. A "bucket" is a flat namespace of key-to-object pairs. The slashes in a key like `users/42/avatar.png` are not directories — they're just characters in a string that a UI happens to render as folders, the way a shell would fake breadcrumbs from a database column. There's no `mv` on a bucket that atomically renames a thousand keys — you copy each object under a new key and delete the old one. This lesson is about internalizing that flatness, and the four things you actually control on top of it: bucket-level defaults, per-object content-type, per-object/bucket access, and how you name keys.

## What's actually happening

Lesson 1 established why your app server should never hold uploaded bytes in memory. Object storage is *where the bytes actually live* once they're off your server — S3, Google Cloud Storage, Azure Blob Storage, Cloudflare R2, MinIO if you're self-hosting. They differ in API surface and pricing, but they share the same conceptual shape, because they're all descendants of the same idea: a keyspace mapping to immutable-until-overwritten blobs, replicated across multiple machines (often multiple data centers) for durability, with an HTTP API instead of a POSIX filesystem API.

**Bucket.** A bucket is a top-level namespace — a container you create once, usually per environment or per purpose (`myapp-uploads-prod`, `myapp-uploads-staging`). Buckets have global-ish uniqueness constraints (in S3, bucket names are unique across the *entire* service, not just your account), they belong to a region, and they carry bucket-wide settings: default encryption, default access posture, lifecycle rules, logging. Buckets are cheap to create and expensive to rename (you can't rename one — you make a new bucket and copy objects into it). Most teams provision a handful of buckets and put everything inside using key structure, rather than making a bucket per feature or per user.

**Key.** The key is the full string identifying an object inside a bucket — the entire "path" as one opaque string. `receipts/2026/07/inv-88213.pdf` is a key. To the storage system, there is no `receipts` folder and no `2026` folder inside it; there is one object whose key happens to contain slashes. Storage UIs (the AWS console, `gsutil`, various GUI clients) render slash-delimited keys as a folder tree purely for human convenience — it's a client-side illusion layered over a flat list. This matters practically: listing "everything under `receipts/2026/`" is not an instant directory read, it's a prefix scan — the storage system walks its key index looking for everything starting with that string. Fast, but not the same operation as a filesystem `readdir`.

**Object.** The object is the actual thing stored — the bytes, plus the metadata attached to it. An object is (conceptually) immutable: you don't append to an object or patch three bytes in the middle. To "modify" an object you overwrite it whole (upload a new version at the same key) or delete it and put a new one at a new key. This immutability is a feature — it's what makes signed URLs, caching, and multipart uploads tractable, all of which later lessons depend on.

**Content-type.** Every object carries an HTTP `Content-Type` (MIME type) as metadata, set at upload time. This is not automatically detected by storage — if the uploader says `image/png`, that's what gets stored and later served, whether or not the bytes are actually a PNG. This is a preview of Lesson 4's core lesson (trust nothing the client declares), but you need the concept now: content-type isn't a property of the bytes, it's a label someone attached, and the storage system will happily serve a JPEG mislabeled as `text/html` if that's what was set. Content-type drives how browsers render the object when served (inline image vs. forced download vs. executed script — this becomes a real vulnerability surface in Lesson 6), so it's not a cosmetic detail.

**Private by default.** Every credible object storage system defaults new buckets and new objects to *no public access*. Nobody outside your own credentialed access can read an object unless you explicitly grant it — via a bucket policy, an ACL, or (the pattern this whole guide is built around) a presigned URL that grants time-limited access to one object. This default exists because the alternative failure mode is catastrophic and common: a bucket accidentally made public leaks every file in it to the entire internet, and "accidentally public S3 bucket" is one of the most repeated data-breach patterns in the industry. Treat "private by default, grant access deliberately per-object or per-purpose" as the load-bearing safety property of the whole model — never flip a bucket to public just to make an image loading bug go away.

**Durability vs. availability.** These are two different promises and conflating them causes bad incident-response assumptions.

- *Durability* is the promise that your bytes will not be lost. Object stores achieve this by replicating each object across multiple physical devices, often multiple facilities, so that a disk failure or even a data-center-level event doesn't destroy your data. Vendors publish extremely high durability figures for their standard storage tiers — treat the specific number as "very high, sales-published, not independently your job to verify" rather than memorizing a percentage, since exact figures vary by provider, tier, and change over time.
- *Availability* is the promise that you can reach your bytes *right now*. A durable object can still be temporarily unreachable — a regional outage, a network partition, a throttled request during a traffic spike. Durability and availability trade off against storage class: "infrequent access" or "archive" tiers are typically just as durable as standard storage but slower or costlier to retrieve from, and sometimes have a retrieval delay measured in hours (relevant later for lifecycle policies in Lesson 10).

The practical takeaway: object storage being durable does not mean your app is always able to serve a file from it this second. Code that calls object storage should still handle timeouts and errors, the same as any other network dependency — it's a highly reliable network service, not a local disk.

**Deliberate key naming.** Because the key is the only handle you have on an object — no separate directory metadata, no secondary index unless you build one — how you name keys is a real design decision, not busywork. Two properties matter most:

1. *Unguessable, unique keys for anything sensitive.* If a key is `avatars/42.png`, anyone can enumerate keys by incrementing the number and requesting each one — a classic insecure direct object reference, made worse because storage APIs are optimized for exactly this kind of high-volume request. A key like `avatars/8f14e45f-ceea-4c92-8899-2c8c5f7fb0a0.png` (a random UUID/ULID minted by *your* server, never trusted from the client — this is where key naming meets Lesson 4's "mint your own key") isn't guessable, so possession of the key becomes a meaningful access signal even before you layer on real authorization.
2. *Prefix structure that matches your access and lifecycle patterns, not your mental folder hierarchy.* Because listing and lifecycle rules operate on key prefixes, structure keys around how you'll query and expire them: `tenant-id/entity-type/object-id/filename` lets you scope a lifecycle rule or a bulk delete to one tenant by prefix. A key scheme with high-cardinality, evenly-distributed prefixes (like a UUID up front) also avoids old-style "hot prefix" throttling some stores exhibit under very high write concurrency to sequential keys (e.g., timestamp-first keys under heavy load) — worth knowing exists, not something to obsess over unless you're at a scale where it bites.

Put together: a bucket is a flat container with bucket-wide policy; a key is an opaque string that's your only handle on an object; an object is immutable bytes plus a content-type label; everything is private until you say otherwise; and durability (bytes survive) is a different promise than availability (bytes reachable right now). Every later lesson — presigning, validation, events, quarantine, derivatives, CDN serving, lifecycle — is built as a layer on top of exactly this flat model.

```mermaid
classDiagram
    class Bucket {
        +name: string (globally-ish unique)
        +region: string
        +defaultAccess: private
        +lifecycleRules
        +encryptionDefault
    }
    class ObjectKey {
        +value: string (opaque, slash-separated)
        +note: "not a real directory path"
    }
    class Object {
        +bytes
        +contentType: string (declared, not verified)
        +etag
        +sizeBytes
        +customMetadata: map
    }
    Bucket "1" o-- "many" ObjectKey : namespace
    ObjectKey "1" -- "1" Object : resolves to
```
**One bucket holds many flat keys; each key resolves to exactly one immutable object — there is no directory layer in between.**

> **Common misconception:** "The folders I see in the S3/GCS console are real directories, so I can rename or move one to update every file inside it at once." They're not real — every "folder" is inferred from key prefixes shared by many independent objects. Renaming a folder means copying every object under the old prefix to a new key and deleting the originals: N operations, not one, with no atomicity across them if it's interrupted halfway.

## The workflow (copy this)

This is the checklist for provisioning and naming a bucket correctly before any bytes flow through it — not a runtime request flow (that starts in Lesson 3).

1. **Provision one bucket per environment, not per feature.** `myapp-uploads-prod`, `myapp-uploads-staging`. Resist the urge to make a bucket per feature or per customer — bucket sprawl makes policy management and cost tracking harder, and most access patterns are better solved with key prefixes than bucket boundaries.
2. **Set the bucket to private/no-public-access at creation, before uploading anything.** Confirm "block all public access" (or your provider's equivalent) is on. Don't rely on remembering to do it later — do it as the first step, before a single object exists.
3. **Turn on default encryption at rest** if your provider offers it as a bucket setting (most do, and many now default to it) — cheap insurance, no workflow cost.
4. **Design your key scheme before you write upload code.** Decide the prefix structure now: typically `{tenant-or-user-id}/{entity-type}/{server-minted-id}.{ext}` or similar. Write it down. This is the scheme every future lesson's key-minting logic will follow.
5. **Never let the client supply the key or trust a client-supplied filename as the key.** The server mints the ID portion (UUID/ULID); the original filename, if you want it, goes into custom metadata or your database — not into the key itself. (Full rationale lands in Lesson 4; the rule starts here because it's a naming-time decision.)
6. **Set content-type deliberately at upload time**, sourced from what your server determined the file to be (again, verified properly starting in Lesson 4) — don't leave it to whatever default the SDK guesses, and don't blindly trust a client-declared `Content-Type` header for anything you'll later serve inline.
7. **Grant access per-object or per-purpose, never by flipping the bucket public.** If you find yourself wanting to make a bucket public "just for this one set of images," that's a sign you want a CDN + signed URLs setup (Lesson 9), not a public bucket.

## Produce the artifact

Sketch your own bucket-and-key plan for a real feature — this is the artifact for this lesson, and later lessons will build directly on it.

Pick one upload feature (e.g., "user avatars," "support ticket attachments," "generated PDF invoices") and write down:

```
Bucket:        myapp-uploads-prod
Key template:  {userId}/avatar/{serverGeneratedId}.{ext}
Example key:   4f21c9/avatar/8f14e45f-ceea-4c92-8899-2c8c5f7fb0a0.jpg
Content-type:  image/jpeg  (set from server-verified type, not client claim)
Access:        private by default; served via signed URL, 15 min expiry
Public?        No — never
Lifecycle:     none for now (revisit in Lesson 10)
```

Do this for real, with your actual entity names. If you can't answer "what's the key template" and "who's allowed to read this back" in two lines each, you're not ready to write upload code yet — those two lines are exactly what a presigned URL (next lesson) has to encode.

## Pitfalls

- **Treating bucket "folders" as real directories.** There's no atomic rename, no atomic move, no folder-level metadata distinct from the objects inside it. Every "folder operation" you imagine is actually N object operations you have to script yourself.
- **Letting the client choose the key.** A client-supplied key (especially a client-supplied filename used verbatim) invites path-like tricks, collisions with other users' objects, and overwrites of existing keys. The server mints the key, always.
- **Trusting the declared content-type for anything security-relevant.** Content-type is a label attached at upload time, not a verified property. An attacker can upload an HTML file labeled `image/png`. This becomes concretely dangerous once you serve objects back to browsers (Lesson 6, Lesson 9) — for now, just internalize that the label and the bytes can disagree.
- **Making a bucket public to fix an access bug.** It's the fastest way to "solve" a broken-image bug and the fastest way to leak every private file ever uploaded. If access is broken, fix the signing/authorization path, not the bucket's public-access setting.
- **Conflating durability with availability.** "It's durable" does not mean "it's always instantly reachable." Code that talks to object storage still needs timeout and retry handling like any other network call — don't write upload/download code that assumes storage calls never fail or hang.
- **Designing keys around your own mental folder hierarchy instead of your query and lifecycle needs.** If you'll never need to bulk-expire or bulk-scope by a given attribute, don't put it early in the key. If you will (e.g., tenant deletion, per-user export), that attribute belongs at the front of the prefix.
- **Assuming a bucket rename or move is a supported operation.** It generally isn't. Get the bucket name and region right at creation, because changing it later means creating a new bucket and copying everything.

## Terms used

- **Bucket** — a top-level, named storage container with its own region and bucket-wide policy (access defaults, encryption, lifecycle rules).
- **Key** — the full opaque string identifying one object within a bucket; despite the slashes, it is not a real directory path.
- **Object** — the stored bytes plus their metadata (content-type, size, custom key-value metadata, etag); conceptually immutable — you overwrite or delete, you don't patch in place.
- **Content-type (MIME type)** — a metadata label describing what kind of bytes an object contains, set at upload time and not verified by the storage system itself.
- **Private by default** — the standard posture where no object or bucket is publicly readable until access is explicitly granted.
- **Durability** — the probability that stored bytes are never lost, achieved through replication across devices/facilities.
- **Availability** — the probability that stored bytes can be successfully retrieved at a given moment; distinct from and can be lower than durability, especially for cold/archive storage tiers.
- **Prefix** — the leading portion of a key up to some point, used for listing, scoping, and lifecycle rules (the thing storage UIs render as a "folder").
- **Storage class / tier** — a cost/performance category for stored objects (e.g., standard, infrequent-access, archive) trading retrieval speed/cost against storage cost, covered fully in Lesson 10.

## Going deeper

- Read your chosen provider's actual documentation on bucket-level public-access-block settings (S3's "Block Public Access," GCS's uniform bucket-level access, Azure's public access level) and turn them on for any bucket you provision, even test buckets — habits formed in test environments leak into production ones.
- Look up how your provider represents "folders" in its console vs. its API (e.g., the `delimiter` and `prefix` parameters on an S3 `ListObjectsV2` call) to see the flat-namespace-with-simulated-folders mechanism directly.
- If you're curious about the "hot prefix" throttling concern mentioned above, search your provider's docs for guidance on key naming for very high request-rate workloads — most modern object stores have substantially reduced this concern versus older guidance, but it's worth knowing the historical reason sequential-prefix keys (like leading timestamps) were once discouraged.
- Compare how your provider's SDK computes a default `Content-Type` on upload (often by guessing from file extension) versus doing nothing and defaulting to a generic binary type — this becomes directly relevant once Lesson 4 has you override that default with a server-verified value.

## Check yourself

<details><summary>Answers</summary>

1. **Why can't you atomically rename a "folder" in object storage the way you can `mv` a directory on a filesystem?**
   Because there is no real folder — a "folder" is just objects that happen to share a key prefix. Renaming it means copying every individual object to a new key and deleting the old ones: many separate operations, not one atomic one.

2. **What's the difference between durability and availability, and why does it matter for how you write code that talks to storage?**
   Durability is the promise your bytes won't be lost (via replication); availability is the promise you can reach them right now. An object can be durable but temporarily unreachable, so code calling object storage still needs normal network error/timeout handling — durability doesn't mean "never fails to respond."

3. **Why should the server mint the object key instead of trusting one supplied by the client?**
   A client-supplied key can collide with or overwrite another object, can be guessable/enumerable if it follows a predictable pattern, and gives the client influence over a namespace it shouldn't control. A server-minted random ID keeps keys unguessable and collision-free.

4. **Is a bucket's default access setting ("private by default") something you configure once, or something you re-verify per object?**
   Both matter but at different points: the bucket-wide default should be set to private at creation time as a safety net, and then access to any given object is granted deliberately and specifically (e.g., a presigned URL), not by changing the bucket-wide default to public.

5. **Why does content-type matter beyond just "labeling the file correctly"?**
   Content-type controls how a browser treats the object when served — inline-rendered image vs. forced download vs., in worst cases, executed as script/HTML. Since it's a label set at upload time and not verified against the actual bytes, mismatches are a real security surface, not a cosmetic detail (developed fully in later lessons).

</details>

## TL;DR

- Object storage is a flat keyspace: **bucket** (container + policy) → **key** (opaque string, not a real path) → **object** (immutable bytes + metadata).
- "Folders" in storage UIs are a simulated view over shared key prefixes — there's no real directory layer, so folder-level rename/move isn't atomic or even native.
- Every object carries a **content-type** label set at upload time; it describes intent, not a verified fact about the bytes.
- Buckets and objects are **private by default** — access must be deliberately granted per object/purpose, never by making a whole bucket public.
- **Durability** (bytes survive) and **availability** (bytes reachable right now) are different promises; code touching storage still needs normal network error handling.
- Keys should be **server-minted, unguessable, and structured around how you'll query/expire them** — never trust a client-supplied key or filename as the actual storage key.
- This bucket-and-key foundation is what Lesson 3's presigned URLs, Lesson 4's key-minting/validation, and Lesson 10's lifecycle rules are all built directly on top of.
