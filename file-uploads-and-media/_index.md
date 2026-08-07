# File Uploads & Media

> Handling user files without melting the app server.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Files Aren't Form Fields](./lessons/L01-files-arent-form-fields.md) | Why an uploaded file is arbitrary, large, hostile bytes-plus-metadata, and why buffering it through the app server melts memory, workers, and timeouts. |
| 2 | [The Bucket Model](./lessons/L02-the-bucket-model.md) | Object storage as the standard home for user files: buckets, keys, objects, content-type, private-by-default, durability vs availability, and deliberate key naming. |
| 3 | [Presigned URLs — Bytes Off Your Server](./lessons/L03-presigned-urls-direct-upload.md) | The spine: the app server signs a scoped, time-limited URL so the client uploads directly to storage and your code never touches the bytes. |
| 4 | [Validating What You Never Saw](./lessons/L04-validating-untrusted-uploads.md) | Trust no client-declared fact: verify real type by magic bytes, enforce size twice, mint your own key, and validate after upload because bytes bypassed your server. |
| 5 | [From Upload to Event to Job](./lessons/L05-upload-event-to-job.md) | Learn of a finished upload via storage event over client callback, enqueue a job, and run a pending-to-ready state machine that serves nothing until ready. |
| 6 | [Quarantine and Scan](./lessons/L06-quarantine-and-scan.md) | Treat user content as hazardous: quarantine, malware-scan before promoting, and defend against served-file XSS, decompression bombs, and unsafe headers. |
| 7 | [Big Files — Multipart and Resumable](./lessons/L07-multipart-and-resumable-uploads.md) | Split large uploads into parallel, individually retried parts (multipart/tus), reap orphaned parts, and build progress, pause/resume, and cancel on top. |
| 8 | [Making Derivatives](./lessons/L08-making-derivatives.md) | Turn one original into thumbnails, responsive variants, modern formats, and video bitrate ladders as async idempotent fan-out, keeping the pristine original. |
| 9 | [Serving Private Bytes at the Edge](./lessons/L09-serving-private-media-at-the-edge.md) | CDN caching plus access control together: immutable URLs, signed URLs/cookies with app-side authorization and edge-side enforcement, range requests, hotlink defense. |
| 10 | [Lifecycle, Cost, and the Whole System](./lessons/L10-lifecycle-cost-and-the-whole-system.md) | Compose the full path and defend its failure behavior and bill: lifecycle rules, orphan reaping, deletion cascade, egress-dominated cost, dedup, and observability. |
