# Cloudflare R2

> S3-compatible object storage whose entire reason for existing is that egress is free. **Concept guide:** [file-uploads-and-media](../file-uploads-and-media/_index.md) in the study-guides workspace.

## Object Storage Comparison

| | **Cloudflare R2** | **AWS S3** | **Backblaze B2** | **Wasabi** | **Google Cloud Storage** |
|---|---|---|---|---|---|
| **Egress to internet** | **$0.00/GB — free, unmetered** | $0.09/GB first 10 TB (then $0.085 / $0.07 / $0.05); 100 GB/mo free AWS-wide | Free up to **3× average monthly storage**, then $0.01/GB | "Free" but **policy-capped at ≤1× your stored volume**; exceeding it risks limiting or suspension | $0.12/GiB first 10 TiB (then $0.11 / $0.08); 100 GB/mo free from North America |
| Storage | $0.015/GB-mo | $0.023/GB-mo (Standard, first 50 TB) | $0.00695/GB-mo ($6.95/TB) | $0.00799/GB-mo ($7.99/TB) | $0.020/GiB-mo (regional); $0.026 US multi-region |
| Write ops (Class A / PUT) | $4.50/M | $0.005 per 1,000 = $5.00/M | Free | Free | Class A, priced separately |
| Read ops (Class B / GET) | $0.36/M | $0.0004 per 1,000 = $0.40/M | Free (Class D $0.004/10k, 2,500/day free) | Free | Class B, priced separately |
| Free tier | 10 GB-mo storage, 1M Class A, 10M Class B | 100 GB/mo egress (account-wide, not per-service) | First 10 GB storage free | None | 5 GB-mo storage, 5k Class A, 50k Class B, 100 GB egress |
| Minimum storage duration | **None** (Standard) | None (Standard) | None | **90 days** — early delete or overwrite still bills | None (Standard) |
| Account/object minimums | None | None | None | **1 TB monthly minimum**; **4 KB minimum billable object** | None |
| S3 API compatible | Yes | Native | Yes | Yes | Partial (XML interop layer) |
| **16 GB stored + 200 GB/mo egress** | **~$0.09** | ~$9.37 (~$18.37 if the 100 GB free tier is spent elsewhere) | ~$1.56 (~$0.04 behind a partner CDN) | **$7.99 floor, and out of policy** at 12.5× stored | ~$12.32 (~$24.32 without free tier) |

That last row is the whole file. At a media-serving ratio — small library, heavy delivery — R2 is roughly two orders of magnitude cheaper than S3, and the difference is entirely egress. Storage price is a rounding error; the bandwidth bill is the product.

## Egress vs Retrieval Fee vs Class A vs Class B

| | Definition | Example |
|---|---|---|
| **Egress** (data transfer out) | Per-GB charge for bytes leaving the provider's network toward the internet. Scales with how popular your content is, which is exactly the thing you cannot predict or cap. | S3 $0.09/GB; GCS $0.12/GiB; R2 $0.00. |
| **Retrieval fee** | Per-GB charge for *reading an object out of its storage class*, independent of where the bytes then go. A cold-storage tax, not a bandwidth tax. Charged even if the reader is inside the same cloud. | R2 Infrequent Access $0.01/GB on any read or copy; S3 Glacier retrieval tiers. |
| **Class A operation** | A request that mutates or lists state — `PUT`, `POST`, `COPY`, `LIST`, multipart part uploads. Expensive per call because it does real work. | R2 $4.50/M; S3 $0.005/1,000. |
| **Class B operation** | A request that reads state — `GET`, `HEAD`. Roughly 10× cheaper than Class A. | R2 $0.36/M; S3 $0.0004/1,000. |

**Synthesis:** four separate meters, and for media workloads exactly one of them dominates — so "which object store is cheapest" is really "which one charges for the bytes going out."

## Gotchas & Mental Model Traps

1. **"I'll make a put-only backup token so a compromised backup box can't read or delete anything."** — Not achievable on R2. There are exactly four permission levels — **Admin Read & Write**, **Admin Read only**, **Object Read & Write**, **Object Read only** — and no write-only, put-only, or append-only option. The closest you get is Object Read & Write scoped to one bucket, which means a leaked token can read *and delete* every backup in it. Mitigate outside the token: encrypt to a public key before upload so the token cannot decrypt what it can read, and keep an independent copy somewhere the token cannot reach.
2. **"I'll scope the token to the `backups/2026/` prefix."** — Prefix scoping does not exist. Bucket scoping is the finest granularity: *"If you select the Object Read and Write or Object Read permissions, you can scope your token to a set of buckets."* If you need prefix-level isolation, the prefix has to become a bucket.
3. **The API permission group named "Workers R2 Storage Bucket Item Write" is not write-only.** — Its own description reads *"Can read, write, and list objects in buckets."* The name is a trap; read the description, not the label.
4. **"Infrequent Access is the cheap tier."** — It is cheaper to *store* ($0.01 vs $0.015/GB-mo) and more expensive at every other meter: Class A $9.00/M, Class B $0.90/M, a **$0.01/GB data retrieval fee on any read or copy**, a 30-day minimum storage duration, and **no free tier at all** (*"The free tier only applies to Standard storage"*). For the 16 GB / 200 GB scenario above, IA costs ~$2.16 versus Standard's ~$0.09 — 24× worse. IA is for cold archives you genuinely do not read.
5. **`r2.dev` is not a production origin.** — *"Public access through `r2.dev` subdomains is rate-limited and should only be used for development purposes."* It also has no Cloudflare Cache, no access management, and no bot management. Put a custom domain on the bucket for anything real; that is also what gets you Smart Tiered Cache.
6. **Billing rounds up to the next unit.** — 1.1 GB-month bills as 2 GB-month; 1.1 GB retrieved on IA bills as 2 GB. Irrelevant at scale, noticeable on tiny buckets.
7. **Object Read & Write and Object Read only are S3-API-only.** — They are not supported by the Cloudflare REST API. If your tooling talks to the Cloudflare API rather than the S3 endpoint, you are forced up to an Admin token, which is a materially worse blast radius.

## Common Misconceptions

1. **"Zero egress means R2 is free."** — Storage and operations still bill. R2 charges $0.015/GB-month, $4.50 per million Class A ops, and $0.36 per million Class B ops. A write-heavy workload with tiny objects can run up a meaningful Class A bill while the bandwidth stays free. The egress line is zero; the invoice is not.
2. **"Wasabi and B2 also have free egress, so it's a wash."** — Both attach the free egress to your *stored* volume, which is the wrong variable for media. B2 gives 3× average monthly storage free, then $0.01/GB — at 16 GB stored that is only 48 GB, so a 200 GB month pays overage on 152 GB. Wasabi's policy is stricter still: *"If your monthly egress data transfer is greater than your active storage volume, then your storage use case is not a good fit… we reserve the right to limit or suspend your service."* A small, heavily-watched video library is precisely the shape those policies exclude. R2's zero is unconditional and does not scale with what you store.
3. **"Wasabi is $7.99/TB so 16 GB costs pennies."** — There is a **1 TB monthly minimum**: *"If you store less than 1 TB of active storage in your account, you will still be charged for 1 TB of storage."* Plus a 90-day minimum storage duration that fires on overwrites of the same key without versioning, and a 4 KB minimum billable object size. For small buckets it is one of the most expensive options on this page.
4. **"AWS gives me 100 GB of free egress, so the first 100 GB is covered."** — That allowance is *"aggregated across all AWS Services and Regions"* and is global rather than per-region or per-service. If EC2, CloudFront, or another bucket already consumed it, S3 starts billing at $0.09/GB from the first byte.
5. **"S3-compatible means I can just swap the endpoint and everything works."** — Mostly, and that is genuinely R2's biggest feature. But the divergences are real: R2 has no storage-class lifecycle transitions matching S3's, no Glacier equivalent, and R2's own token model (above) has no analogue to S3 bucket policies with prefix-scoped `Resource` ARNs. Migrations that relied on IAM prefix conditions have to be redesigned, not ported.
6. **"Free egress must have a catch — they'll throttle me."** — The documented catch is narrow and specific: *"Egressing directly from R2, including via the Workers API, S3 API, and r2.dev domains does not incur data transfer (egress) charges and is free. If you connect other metered services to an R2 bucket, you may be charged by those services."* The real caveats are the r2.dev rate limit (use a custom domain) and the IA retrieval fee — not a hidden bandwidth meter on Standard.

## Further Reading

1. **[R2 pricing](https://developers.cloudflare.com/r2/pricing/)** — storage, Class A/B operations, the free tier, and the explicit statement that egress is free.
2. **[R2 API tokens](https://developers.cloudflare.com/r2/api/tokens/)** — the four permission levels, bucket scoping, and the absence of any prefix or write-only option.
3. **[R2 public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/)** — why `r2.dev` is rate-limited and development-only, and why production needs a custom domain.
4. **[AWS S3 pricing](https://aws.amazon.com/s3/pricing/)** — Standard storage, request pricing, and the tiered data-transfer-out rates plus the account-wide 100 GB free allowance.
5. **[Backblaze B2 pricing](https://www.backblaze.com/cloud-storage/pricing)** — $6.95/TB storage, the 3× free-egress multiple, $0.01/GB overage, and the free-egress CDN partner list.
6. **[Wasabi pricing](https://wasabi.com/pricing)** and **[Wasabi pricing FAQ](https://wasabi.com/pricing/faq)** — the 1 TB minimum, the 90-day minimum storage duration, the 4 KB minimum object size, and the egress-must-not-exceed-storage policy.
7. **[Google Cloud Storage pricing](https://cloud.google.com/storage/pricing)** — per-GiB storage rates and worldwide egress tiers; [pricing examples](https://cloud.google.com/storage/pricing-examples) corroborates the monthly-equivalent figures.
