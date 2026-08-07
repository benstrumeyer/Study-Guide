# Making Derivatives
> One clean original comes in; a fan-out of thumbnails, responsive sizes, modern formats, and bitrate ladders comes out — all built async, all idempotent, none of it touching the pristine original.

**Tier:** 8/10 - Making Derivatives | **Lesson handle:** `making-derivatives`

## Intuition

Think about what a browser actually needs when it renders your app's avatar grid: a 40px circle. The user uploaded a 4000×3000 JPEG straight off their phone, 6MB. If you serve that file into a 40px `<img>` tag, the browser downloads 6MB, decodes a 12-megapixel image in memory, and scales it down in the layout engine — on every page load, for every user in the grid, on mobile data. Multiply by a video: nobody's phone can play back an 8K ProRes file, and nobody's data plan wants to try.

The fix is not "compress the original." The original is precious — it's the one artifact you cannot regenerate if you lose or degrade it. The fix is: keep the original untouched, and *derive* a family of smaller, format-appropriate, purpose-built files from it. A thumbnail for the grid. A few responsive widths for the `<img srcset>`. A modern-format copy (AVIF/WebP) for browsers that support it, a JPEG fallback for the ones that don't. For video: a ladder of resolutions/bitrates so playback can adapt to the viewer's connection.

This lesson is about the *shape* of that pipeline — not the codec settings, not the exact tool. The pattern is the same whether you're generating thumbnails with an image library or transcoding video with a media framework: an event fires when the original lands, a worker fans out N derivative jobs, each job is idempotent so retries and re-runs are safe, and nothing gets served to a user until its specific derivative is actually ready.

You already learned (Lesson 5) that a finished upload triggers an event which enqueues a job, and a state machine tracks pending → ready. Derivatives are what usually happens *inside* that job — or rather, that one job becomes many.

## What's actually happening

**The core shift: one write, many reads, so pay the cost once at write time.**

An original gets uploaded once. It might get *read* — viewed, downloaded, embedded — thousands or millions of times. Every one of those reads is an opportunity to serve exactly the bytes the consumer needs: the right pixel dimensions, the right format for that browser, the right bitrate for that connection. If you don't precompute those variants, you either (a) serve the original every time, wasting bandwidth and rendering time proportional to the *number of reads*, or (b) resize/transcode on-the-fly per request, which puts a CPU-heavy operation on your request path — the exact mistake Lesson 1 taught you to avoid, just moved downstream.

So the economics say: pay the transcoding cost *once*, asynchronously, off the request path, and amortize it over every future read. This is identical in spirit to build-once-serve-many caching, except the "build" step here is genuinely expensive (image resampling, video encoding) rather than cheap to repeat.

**Fan-out, not a pipeline of one.**

A single original produces *multiple* derivatives, and they're independent of each other — the 320px thumbnail doesn't depend on the 1024px variant being done first. That independence is the whole design opportunity: rather than one big job that sequentially produces five outputs (slow, and a crash halfway through leaves you with partial, unclear state), you enqueue N small jobs, one per derivative, each of which can run in parallel, retry independently, and report its own completion.

```mermaid
flowchart TD
    A[Original uploaded & validated] --> B[Derivative-fan-out job triggered]
    B --> C1[thumb_160.webp]
    B --> C2[thumb_640.webp]
    B --> C3[thumb_1280.avif]
    B --> C4[fallback.jpeg]
    B --> C5[video: 480p ladder rung]
    B --> C6[video: 1080p ladder rung]
    C1 --> D{All required derivatives ready?}
    C2 --> D
    C3 --> D
    C4 --> D
    D -->|yes| E[Mark asset servable / update manifest]
    D -->|no, some failed| F[Retry failed rungs only]
```
**One original fans out into many independent, individually retryable derivative jobs — a failure in one doesn't block or corrupt the others.**

**Idempotency is the property that makes fan-out safe.**

Async jobs get retried. Workers crash mid-encode. Queues redeliver messages "at least once." If your derivative job is not idempotent — if running it twice produces two different outputs, or corrupts state, or double-charges a cost — then retries become dangerous instead of safe. Idempotent means: given the same original and the same derivative spec (e.g., "320px webp thumbnail"), running the job N times produces the same result as running it once, and it's safe to run again after a partial failure.

The mechanical way to get this: derive the output *key* deterministically from the input. If your original lives at `users/42/avatar/orig.jpg` (content-hashed or UUID-named per Lesson 2), your thumbnail key might be `users/42/avatar/derived/320w.webp`, computed the same way every time from the same inputs and the same derivative spec version. A retried job overwrites the same key with the same (or equivalent) bytes — no duplicates, no drift, no orphaned half-state. If you *change* your derivative spec (say, you bump JPEG quality or add AVIF support), that's a version bump in the key or in a manifest, not a mutation of the meaning of an existing key — this is the same "immutable key, new key on change" discipline from earlier lessons, applied to derived assets.

> **Common misconception:** "Idempotent" doesn't mean "runs only once." It means "safe to run more than once." You *want* your derivative job to be re-run-able — on failure, on spec upgrade, on backfill — without that re-run corrupting anything or requiring special-case cleanup logic.

**Derivative jobs need their own state, separate from the original's state.**

Recall the pending → ready state machine from Lesson 5: it governs whether the *original* is safe to reference. Derivatives need an analogous but finer-grained tracking, because "the thumbnail is ready" and "the 1080p video rung is ready" are different facts that become true at different times. A common shape: a manifest record (in your database, not in storage) per asset, listing each expected derivative and its status (`pending`, `ready`, `failed`) plus its key once ready. Client-facing code — the `<img srcset>` builder, the video player's manifest — reads this record to know what it can safely reference *right now*, rather than guessing from storage listing or racing the transcoder.

```mermaid
stateDiagram-v2
    [*] --> pending: fan-out job enqueued
    pending --> generating: worker picks up
    generating --> ready: derivative written & verified
    generating --> failed: encode error / crash
    failed --> generating: retry (idempotent re-run)
    ready --> [*]
```
**Each derivative has its own lifecycle; "ready" for one variant says nothing about the others.**

**Images: resize is cheap-ish, format conversion is where the real win is.**

Resizing (resampling) a raster image to a smaller pixel size is comparatively cheap CPU work. The bigger win for real-world bandwidth is *format*: modern formats (AVIF, WebP) typically produce meaningfully smaller files than JPEG/PNG at equivalent visual quality, because they use newer, more efficient compression techniques — but "meaningfully smaller" varies a lot by image content, so don't hang a specific percentage claim on it without benchmarking your own corpus. The practical pattern is: generate one or two modern-format variants plus one broadly-compatible fallback (JPEG for photos, PNG for images needing hard transparency edges), at each of a small number of responsive widths your frontend actually uses (not "every possible size" — pick the breakpoints your `srcset` needs and stop there).

**Video: a bitrate ladder, not a single re-encode.**

Video is different in kind, not just degree. A single video needs multiple *renditions* — different resolution/bitrate combinations — because playback needs to adapt to the viewer's live network conditions (adaptive bitrate streaming, e.g. HLS/DASH manifests that let the player switch rungs mid-playback without a restart). This is meaningfully more expensive to produce than image derivatives: video transcoding is CPU/GPU-intensive, takes real wall-clock time proportional to video duration, and produces several output files (one per rung) plus a manifest tying them together. It's also where async fan-out earns its keep hardest — a user uploading a 20-minute video should get an immediate "processing" state, not a blocked request.

```mermaid
graph TD
    O[Original video, e.g. 1080p source] --> R1[240p / low bitrate rung]
    O --> R2[480p / mid bitrate rung]
    O --> R3[720p / higher bitrate rung]
    O --> R4[1080p / top bitrate rung]
    R1 --> M[Adaptive manifest referencing all rungs]
    R2 --> M
    R3 --> M
    R4 --> M
```
**The player picks a rung at runtime based on the viewer's bandwidth — the ladder exists so switching is smooth, not a hard reload.**

**"Keep the pristine original" is not optional, and it's not just about undo.**

Two reasons to never overwrite or discard the original: first, derivatives are *lossy and opinionated* — today's thumbnail size or codec choice will look dated or wrong in two years, and if all you kept was the derivative, you can't regenerate a better one. Second, some downstream consumers (a print feature, a future ML pipeline, a legal hold) may need the original bytes exactly as uploaded. Storage cost of one original per asset is usually trivial next to the cost of losing user data irrecoverably. The lifecycle policy (Lesson 10) may eventually tier the original to cheaper cold storage, but "eventually move it" is different from "never keep it."

## The workflow (copy this)

1. **Trigger**: original passes validation (Lesson 4) and is promoted out of quarantine (Lesson 6). This promotion event — not the raw upload event — is what should kick off derivative generation, so you never transcode unscanned or unvalidated content.
2. **Look up the derivative spec** for this asset type: what widths/formats for images, what rungs for video. Keep this spec as versioned config, not hardcoded per-job, so you can add a format later and backfill.
3. **Fan out**: enqueue one job per derivative (per width×format pair for images, per rung for video), each carrying: source key, target key (deterministically derived), and the transform parameters.
4. **Each job, independently**:
   - Downloads (or streams) the original from storage.
   - Applies the transform (resize/re-encode).
   - Uploads the result to its deterministic target key.
   - Verifies the output (non-zero size, decodable, expected dimensions) before marking done — don't trust your own encoder blindly.
   - Updates the manifest/database row for that specific derivative: `ready` + key, or `failed` + reason.
5. **Aggregate readiness**: when all *required* derivatives for an asset are ready (some may be optional/best-effort, like an extra format), mark the asset as fully processed. Partial readiness can still be servable — e.g., serve the JPEG fallback while the AVIF variant is still generating — as long as your client code checks per-derivative status, not just "is the asset done."
6. **Retries**: a failed job re-enqueues and re-runs the *same* deterministic target key. Because it's idempotent, this is safe with no special-case logic.
7. **Serve**: your `<img srcset>` / video manifest references only derivatives marked `ready` in the manifest — never by guessing storage layout, and never by racing the transcoder.

## Produce the artifact

Sketch (pseudocode-level, not tied to a specific library) the manifest row and fan-out job shape for one image asset:

```
// Derivative spec (versioned config, not per-asset)
imageDerivativeSpec_v1 = {
  widths: [160, 640, 1280],
  formats: ["avif", "webp", "jpeg"],  // jpeg = universal fallback
}

// On promotion event for asset `assetId`, source key `origKey`:
for width in spec.widths:
  for format in spec.formats:
    targetKey = `derived/${assetId}/${width}w.${format}`   // deterministic
    enqueue(job: {
      assetId, origKey, targetKey, width, format,
      specVersion: "v1"
    })

// manifest row, one per (assetId, width, format):
{
  assetId, width, format, targetKey,
  status: "pending" | "ready" | "failed",
  specVersion: "v1"
}

// worker, on job:
bytes = download(origKey)
output = resizeAndEncode(bytes, width, format)
assert output.size > 0 and isDecodable(output)
upload(targetKey, output)
updateManifest(assetId, width, format, status: "ready", targetKey)
```

Note what makes this idempotent and safe to fan out: `targetKey` is a pure function of `(assetId, width, format, specVersion)` — re-running the same job overwrites the same key with an equivalent result. Bumping `specVersion` (say, you improve your resize algorithm) naturally produces new keys without touching old ones, so you can backfill without breaking currently-served derivatives.

## Pitfalls

- **Transcoding on the request path.** "Just resize it when requested and cache the result" sounds simpler, but it puts unbounded CPU work back on your serving path — the very problem Lesson 1 exists to prevent. It also means the *first* request for any size is always slow. Precompute the sizes you know you need.
- **Non-deterministic output keys.** If your target key includes a timestamp or a random ID, retries produce duplicate derivatives, orphaned files accumulate, and "is this ready" becomes ambiguous. Derive keys from stable inputs.
- **Treating the whole asset as done/not-done.** If your UI checks one boolean "processed" flag instead of per-derivative status, a slow-to-generate optional format (e.g., an AVIF variant) blocks serving the fallback JPEG that's already ready. Track readiness per derivative.
- **Skipping output verification.** Encoders can silently produce zero-byte or corrupt files on edge-case inputs (unusual color profiles, corrupt frames, odd aspect ratios). Verify the derivative is real before marking it ready — don't let a broken thumbnail get served as "done."
- **Re-encoding a derivative from another derivative.** Always transform from the original. Chaining transforms (resizing a resize) compounds quality loss and compounds any bug in an earlier stage into every later one.
- **Forgetting the fallback format.** Modern formats aren't universally supported by every client/browser/OS combination. Always generate (or fall back to) a broadly compatible format so you're not choosing between "serve nothing" and "serve the multi-megabyte original."
- **One giant job instead of fan-out.** A single job that sequentially produces every derivative is slower (no parallelism), and a crash midway leaves unclear partial state across several derivatives at once instead of one isolated failure.
- **No spec versioning.** Without a version in the key or manifest, improving your transform later means either leaving old derivatives stale forever or overwriting live-serving keys mid-flight with a different result under the same key — both bad. Version the spec.

## Terms used

- **Derivative** — a generated variant of an uploaded original (thumbnail, responsive size, alternate format, video rendition), distinct from the original itself.
- **Fan-out** — dispatching one triggering event into multiple independent jobs that can run and fail in parallel.
- **Idempotent** — running an operation more than once produces the same end state as running it once; safe to retry.
- **Responsive variant** — a derivative sized for a specific display width, used with `srcset`/`sizes` so browsers download only the pixels they'll actually render.
- **Modern image format** — newer, more efficient image codecs (e.g., AVIF, WebP) offered alongside a universally compatible fallback (JPEG/PNG).
- **Bitrate ladder** — a set of video renditions at different resolution/bitrate combinations, referenced by an adaptive manifest so playback can switch rungs based on network conditions.
- **Adaptive bitrate streaming** — a video delivery approach where the player selects among ladder rungs during playback rather than committing to one file up front.
- **Manifest (derivative tracking)** — a database record per asset (or per derivative) tracking which variants exist and their readiness — distinct from an adaptive-streaming manifest, though both are called "manifest."
- **Deterministic key** — a storage key computed the same way every time from the same inputs, making regeneration and retries safe.
- **Spec version** — a version tag on your derivative-generation rules, allowing you to change future output without disturbing already-served derivatives.

## Going deeper

- Look up how your storage/CDN provider's image-transformation-at-the-edge offerings (if any) compare to precomputed derivatives — some let you request `?width=320` and get on-demand, cached resizing. This can reduce the *number* of precomputed variants you maintain, but re-introduces a request-time compute step on cache misses, so understand the tradeoff before treating it as a replacement for this pattern.
- Read about HLS and DASH at a conceptual level — the two dominant adaptive-bitrate manifest formats — to see how a bitrate ladder is actually described to a player.
- Look into perceptual quality metrics (used to pick encoding quality/bitrate targets objectively rather than by eye) if you'll be tuning transcoding settings yourself.
- Investigate how your job queue handles partial-batch failure and backoff, since a fan-out of N derivative jobs means N independent chances to fail and retry.

## Check yourself

<details>
<summary>Q1. Why is transcoding derivatives asynchronously and ahead-of-time better than resizing on each request?</summary>
</details>

<details>
<summary>Answers</summary>

1. On-request transcoding puts unbounded CPU work on the serving path (the problem Lesson 1 warns about) and makes the first request for any size slow. Precomputing pays the cost once, off the request path, amortized over every future read.
2. It means running the same job again (after a crash, a retry, a redelivered queue message) produces the same result rather than duplicates, corruption, or drift — essential because async jobs get retried.
3. Deterministic target keys derived from stable inputs (assetId, width, format, spec version) — re-running the job overwrites the same key with an equivalent result instead of creating a new one.
4. Because different derivatives (a ready fallback JPEG vs. a still-generating AVIF variant) can have different readiness states; serving decisions should be made per-derivative, not from one blanket "processed" flag, so a slow optional format doesn't block a ready fallback.
5. Because derivatives are lossy, opinionated snapshots (specific sizes/codecs) that may look wrong or outdated later, and some future consumers (better formats, print, ML, legal hold) may need the exact original bytes — which can't be reconstructed from a derivative.

</details>

<details>
<summary>Q2. What makes a derivative-generation job "idempotent," and why does fan-out depend on that property?</summary>
</details>

<details>
<summary>Q3. Concretely, how do you make an output storage key idempotent across retries?</summary>
</details>

<details>
<summary>Q4. Why should client code check per-derivative readiness rather than a single "asset processed" flag?</summary>
</details>

<details>
<summary>Q5. Why keep the pristine original forever, even after all derivatives are generated?</summary>
</details>

## TL;DR

- Keep the original untouched; generate a fan-out of derivatives (sizes, formats, video rungs) from it asynchronously, off the request path.
- Fan out into one independent job per derivative — parallel, individually retryable, no single point of partial failure.
- Idempotency is what makes retries safe: deterministic output keys derived from stable inputs (assetId, width/rung, format, spec version).
- Track readiness per derivative in a manifest/database record, not as one blanket "asset done" flag — serve what's ready now.
- Images: a small set of responsive widths × a modern format plus a universal fallback covers most needs; don't over-generate sizes nobody's `srcset` uses.
- Video: a bitrate ladder (multiple resolution/bitrate renditions) plus an adaptive manifest lets playback adapt to network conditions without a restart.
- Verify derivative output (size, decodability) before marking it ready — don't trust the encoder blindly.
- Version your derivative spec so improving the pipeline later doesn't require breaking or silently mutating already-served derivatives.
- Never transcode a derivative from another derivative — always transform from the original.
