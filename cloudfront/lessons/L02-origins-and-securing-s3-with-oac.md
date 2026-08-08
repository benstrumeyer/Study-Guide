# Origins and Securing S3 with OAC
> **Lock the warehouse door**: production origins are private — reachable only through CloudFront, never directly.

**Tier:** Beginner  ·  **Lesson handle:** Convert the rung-1 public bucket to a private bucket fronted by OAC: block all public access, attach the generated bucket policy, and confirm the *.cloudfront.net URL still serves content while the direct S3 URL now returns 403.

---

## Intuition

In rung 1 you built a CloudFront distribution pointed at a public S3 bucket. That setup works, but it has a critical gap: anyone who discovers your bucket's direct URL — something like `https://my-bucket.s3.us-east-1.amazonaws.com/index.html` — can bypass CloudFront entirely. They skip your caching, your future security headers, your signed-URL enforcement, your WAF rules. The CDN becomes a polite suggestion, not a gate.

Think of it like a warehouse with a loading dock (CloudFront) and a side door (S3's public URL). You've trained your customers to use the loading dock, but the side door is still unlocked. Anyone with a map can walk in.

Origin Access Control is the deadbolt on that side door.

Here is the mental model: S3 knows how to check a bucket policy before handing out any object. OAC teaches CloudFront to sign every request it makes to S3 — signing it with AWS Signature Version 4 (SigV4), the same cryptographic scheme used everywhere in AWS. You then write a bucket policy that says "only accept `s3:GetObject` requests signed by the CloudFront service on behalf of this specific distribution." S3 checks the signature, sees it came from CloudFront, and serves the object. Any request that arrives without that signature — a browser hitting the bucket URL directly, a curl call, a misconfigured tool — gets a 403 Access Denied. The loading dock is now the only way in, because the side door has been deadbolted from the inside.

That is all OAC is. Everything else in this lesson is the mechanics of setting it up.

---

## What's actually happening

### The four origin types

Before locking anything down, you need to know what kinds of origins exist, because the lockdown mechanism differs by type — and one common variant does not support OAC at all.

**S3 bucket (REST API endpoint)**
This is the default when you point CloudFront at an S3 bucket using the console's bucket-picker. The origin domain looks like `my-bucket.s3.us-east-1.amazonaws.com` or `my-bucket.s3.amazonaws.com`. CloudFront talks to S3 over the S3 REST API. This is the type that supports OAC. It is what you almost certainly have from rung 1.

**S3 static website endpoint**
A different mode: you enable S3's "static website hosting" feature, which gives you an endpoint like `my-bucket.s3-website-us-east-1.amazonaws.com`. This endpoint supports index document and error document routing that the REST API does not natively support (e.g., `GET /about/` resolving to `about/index.html` without a trailing-slash redirect game). The tradeoff is significant: S3 website endpoints do **not** support OAC. They also do not support HTTPS. If you use one as a CloudFront origin, you must treat it as a custom HTTP origin and you cannot cryptographically lock down the bucket — only obscurity (keeping the URL quiet) is available. For most modern use cases, the REST API endpoint with OAC is the right choice; directory-index behavior can be replicated at the edge with a CloudFront Function (covered in rung 8).

**Custom origin (HTTP/HTTPS server)**
Any HTTP or HTTPS endpoint that is not S3: an Application Load Balancer fronting your backend servers, an EC2 instance, an on-premises server, a third-party API. CloudFront fetches from these just as a browser would. Lockdown for custom origins is a different topic — typically IP allowlisting, custom headers verified by the origin, or AWS WAF — and is not covered in this rung.

**Other AWS service origins**
CloudFront has first-class support for a handful of other AWS services as origins: Lambda Function URLs, AWS Elemental MediaStore, MediaPackage v2. OAC supports all of these as well, using the same SigV4 mechanism, but with slightly different bucket/resource policy syntax on the origin side. This rung focuses on S3, which is by far the most common case.

### OAC vs OAI — why this matters

You may encounter the term **Origin Access Identity (OAI)** in older tutorials, existing distributions, or exam prep material. OAI was the previous mechanism for restricting S3 access to CloudFront. It worked by creating a special IAM-like principal and granting it access in the bucket policy.

OAI is now **legacy**. AWS recommends OAC for all new distributions. The reasons are concrete:

- OAI does not support AWS Signature Version 4, which is required in some regions and for some S3 operations (notably `POST`).
- OAI does not work in AWS regions that launched after a certain point (roughly late 2022 onward). OAC works in all current and future regions.
- OAI does not support SSE-KMS (S3 objects encrypted with a KMS key). OAC does, with an additional KMS key policy grant.
- OAI cannot be used with Lambda Function URLs, MediaStore, or MediaPackage. OAC can.

If you are inheriting a distribution that uses OAI, plan to migrate it. This rung teaches you OAC — do not set up new distributions with OAI.

### How OAC authentication works under the hood

When OAC is enabled on an origin, CloudFront intercepts the outbound request it is about to make to S3 and signs it using SigV4. The signing uses CloudFront's own AWS credentials (the `cloudfront.amazonaws.com` service principal), not your IAM user or role. The signature covers the request method, the S3 bucket path, a timestamp, and a hash of the request body.

S3 receives the signed request and evaluates its bucket policy. The policy you attach says:

- Principal: `cloudfront.amazonaws.com` (the CloudFront service — not a specific IAM user)
- Condition: `AWS:SourceArn` must equal the ARN of your specific distribution

The `SourceArn` condition is important. Without it, any CloudFront distribution in any account could access your bucket, not just yours. The condition pins the grant to your distribution only.

If a request arrives without a valid SigV4 signature from CloudFront — a direct browser request, a curl, anything — it does not have that signature, so S3 evaluates it against the bucket policy, finds no matching allow statement, and returns 403.

```mermaid
sequenceDiagram
    participant Viewer
    participant CF as CloudFront
    participant S3

    Viewer->>CF: GET /index.html
    CF->>S3: GET /index.html, SigV4 signed for this distribution
    S3->>S3: Check bucket policy and SourceArn condition
    S3-->>CF: 200 OK
    CF-->>Viewer: 200 OK, served from edge

    Viewer->>S3: GET /index.html direct, unsigned
    S3-->>Viewer: 403 Access Denied
```
*The same object requested two ways: through CloudFront it arrives signed and matches the bucket policy; requested directly it carries no signature and S3 rejects it.*

### The "block all public access" switch

S3 has a bucket-level setting called **Block Public Access** with four sub-controls. When you enable all four, S3 refuses to evaluate any bucket ACL or policy statement that would grant public access, even if such a statement exists in the policy. This is a belt-and-suspenders safety net on top of the bucket policy.

For a private-origin setup you want all four block-public-access controls enabled. This prevents accidental future policy edits from re-opening the bucket publicly. The OAC bucket policy grant still works despite these controls being on because it grants access to a specific AWS service principal, not to the public (`*` principal).

---

## The workflow (copy this)

This procedure picks up from rung 1. You have an existing distribution pointed at a public S3 bucket. You will make the bucket private, wire OAC, and verify.

### Step 1 — Open your distribution in the console

1. Go to the [CloudFront console](https://console.aws.amazon.com/cloudfront/).
2. Click your distribution to open it.
3. Click the **Origins** tab.
4. Note the origin domain — it should look like `my-bucket.s3.us-east-1.amazonaws.com`. Confirm it is the REST API endpoint, not a website endpoint. (If it ends in `s3-website`, see the Pitfalls section.)

### Step 2 — Edit the origin to add OAC

1. On the **Origins** tab, select your origin row and click **Edit**.
2. Under **Origin access**, you will see three options:
   - **Public** (current setting from rung 1)
   - **Origin access control settings (recommended)**
   - **Legacy access identities** (OAI — do not choose this)
3. Select **Origin access control settings (recommended)**.
4. Click **Create new OAC**. A modal appears.
5. In the modal:
   - **Name**: give it a descriptive name, e.g. `my-site-oac`.
   - **Description**: optional, but useful.
   - **Signing behavior**: leave as **Sign requests (recommended)**. This is the default and is what you want — every request CloudFront makes to S3 will be signed.
   - **Signing protocol**: leave as **AWS Signature Version 4** (the only option).
6. Click **Create** in the modal. The OAC is now created and selected.
7. Back on the origin edit page, your new OAC should appear in the dropdown.
8. Click **Save changes**.

The console will display a yellow banner: **"You must update the S3 bucket policy."** It will show you a policy snippet — keep this tab open.

### Step 3 — Copy the bucket policy from the console

The console generates the correct policy for you. It will look like this (with your real values substituted):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::YOUR-ACCOUNT-ID:distribution/YOUR-DISTRIBUTION-ID"
        }
      }
    }
  ]
}
```

Click **Copy policy** in the console banner. Do not hand-type this — the distribution ID in the `SourceArn` condition is easy to mistype.

### Step 4 — Apply the bucket policy in S3

1. Open the [S3 console](https://console.aws.amazon.com/s3/) in a new tab.
2. Click your bucket name.
3. Go to the **Permissions** tab.
4. Under **Bucket policy**, click **Edit**.
5. Paste the policy you copied. If the bucket already has a policy, merge carefully — the OAC statement can coexist with other statements, just add it to the `Statement` array.
6. Click **Save changes**.

### Step 5 — Block all public access

While you are on the **Permissions** tab:

1. Scroll up to **Block public access (bucket settings)**.
2. Click **Edit**.
3. Check all four boxes:
   - Block all public access
   - Block public access granted through new ACLs
   - Block public access to buckets and objects granted through any access control lists
   - Block new public bucket or access point policies
   - Block public and cross-account access to buckets and objects through any public bucket or access point policies
4. Click **Save changes** and type `confirm` when prompted.

The bucket is now private. Direct public access is blocked at the S3 layer regardless of any policy statement.

### Step 6 — Verify via the CloudFront URL

1. In the CloudFront console, find your distribution's **Domain name** — something like `d1234abcd.cloudfront.net`.
2. Open `https://d1234abcd.cloudfront.net/index.html` in a browser.
3. You should see your content served normally.
4. Open DevTools → Network → click the response → look for the `X-Cache` header. You will see either `Hit from cloudfront` or `Miss from cloudfront` (from rung 1 — a miss is fine, you are just confirming the distribution still works).

### Step 7 — Verify the direct S3 URL is now locked

1. Construct the direct S3 URL for your object. It looks like:
   `https://YOUR-BUCKET-NAME.s3.us-east-1.amazonaws.com/index.html`
2. Open this URL in a browser or run:
   ```
   curl -I "https://YOUR-BUCKET-NAME.s3.us-east-1.amazonaws.com/index.html"
   ```
3. You should receive an HTTP 403 Access Denied. In the browser you will see an XML error body from S3 saying `<Code>AccessDenied</Code>`.

That 403 is your proof that the deadbolt is set. The warehouse side door is locked.

### Step 8 — Wait for deployment if needed

CloudFront changes propagate to edge locations over a few minutes (typically 1–3 minutes for origin configuration changes, though it can occasionally take longer — check current docs for authoritative propagation time guidance). If the CloudFront URL returns a 403 immediately after saving, wait a minute and try again. Use the distribution's **Status** column in the console — it changes from "Deploying" to "Enabled" when the change has fully propagated.

---

## Produce the artifact

After completing the workflow, you should be able to fill in this verification checklist:

```
OAC Setup Verification
======================
Distribution ID   : E__________________
OAC Name          : ___________________
Bucket name       : ___________________
Account ID        : ___________________

[x] OAC created and attached to origin (Origin access = "Origin access control settings")
[x] Bucket policy applied — SourceArn condition contains this distribution's ARN
[x] Block Public Access: all four controls enabled
[x] CloudFront URL returns 200: https://____________.cloudfront.net/index.html
[x] Direct S3 URL returns 403: https://____________.s3.amazonaws.com/index.html
[x] Distribution status: Enabled (not Deploying)
```

The bucket policy itself is the primary artifact. Keep a copy of it in your project — when you create a second distribution or automate bucket creation with IaC later, you will need to know what the policy looks like. Here it is again annotated:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      // Human-readable name for this statement — not functional
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
        // The CloudFront service, not an IAM user or role
        // This is a service principal — no account ID needed here
      },
      "Action": "s3:GetObject",
      // Read-only. CloudFront never needs to write to your origin bucket.
      "Resource": "arn:aws:s3:::my-bucket/*",
      // The /* is required — s3:GetObject acts on objects, not the bucket itself
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/E1ABCDEFGHIJKL"
          // This pins the grant to your distribution only.
          // Without this, any CloudFront distribution in any account could read your bucket.
        }
      }
    }
  ]
}
```

(Remove the `//` comments before saving in S3 — JSON does not support comments.)

---

## Pitfalls

### Pitfall 1: The origin domain is a website endpoint, not a REST endpoint

**Symptom:** You do not see the "Origin access control settings" option in the console when editing the origin, or OAC is grayed out.

**Cause:** Your origin domain ends in `s3-website-REGION.amazonaws.com` instead of `s3.REGION.amazonaws.com`. This is the S3 static website endpoint, which is a custom HTTP origin in CloudFront's model and does not support OAC.

**Fix:** In the CloudFront origin settings, change the origin domain to the REST API form: `my-bucket.s3.us-east-1.amazonaws.com`. You may need to disable S3 static website hosting if you enabled it. Be aware that you will lose automatic index document resolution (e.g., `/about/` → `about/index.html`) that the website endpoint provides — you can replicate this with a CloudFront Function later (rung 8).

### Pitfall 2: Saved the policy but forgot to block public access — bucket is still open

**Symptom:** Adding the OAC policy did not break direct S3 access. The direct URL still returns your content.

**Cause:** The bucket still has a public ACL, a `"Principal": "*"` statement in the bucket policy, or Block Public Access controls are not all enabled. The OAC policy statement is an allow, not a deny — it does not remove existing public access.

**Fix:** Go to the Permissions tab. Enable all four Block Public Access controls. Then audit your bucket policy and remove any statement that grants public access (a principal of `"*"` or `"Principal": {"AWS": "*"}`). The OAC statement should be the only allow.

### Pitfall 3: Policy applied but the SourceArn condition has a typo

**Symptom:** After applying the policy, the CloudFront URL returns 403 (not the S3 direct URL — your distribution itself cannot reach S3).

**Cause:** The distribution ID in the `SourceArn` condition does not match. This can happen if you hand-typed the policy instead of using the console's copy button.

**Fix:** Go to the CloudFront console, copy your distribution ID (it starts with `E`), and compare it character-for-character against the ARN in your bucket policy. They must match exactly. Use the console's copy-policy flow next time.

### Pitfall 4: Applied the policy but forgot to save the distribution origin change

**Symptom:** You created an OAC and attached it to the origin, but the distribution is still in "Deploying" and the change does not seem to have taken effect — or you navigated away without saving.

**Cause:** The origin configuration change was not saved before you left the page.

**Fix:** On the origin edit page, always explicitly click **Save changes** before navigating away. Verify in the Origins tab that the origin now shows "Origin access control" in the access column, not "Public".

### Pitfall 5: Distribution is still Deploying — changes appear to have no effect

**Symptom:** You applied all changes but the CloudFront URL still returns 403, or the S3 URL is still accessible.

**Cause:** CloudFront propagates configuration changes to hundreds of edge locations asynchronously. This typically takes a few minutes but can occasionally take longer.

**Fix:** Wait. Check the **Status** column in the CloudFront distributions list. When it reads "Enabled" (not "Deploying"), the change has propagated. Do not re-apply changes while the distribution is still deploying — it will just restart the propagation.

### Pitfall 6: Missing `/*` on the Resource ARN

**Symptom:** The bucket policy appears correct but CloudFront gets 403 from S3. Or you get an error when saving the policy: "Action does not apply to resource."

**Cause:** The Resource ARN is `arn:aws:s3:::my-bucket` (pointing at the bucket itself) instead of `arn:aws:s3:::my-bucket/*` (pointing at objects in the bucket). `s3:GetObject` is an object-level action, not a bucket-level action.

**Fix:** Add `/*` at the end of the Resource ARN. The bucket ARN alone is correct only for bucket-level actions like `s3:ListBucket`.

### Pitfall 7: Applying OAC to the wrong origin in a multi-origin distribution

**Symptom:** You have multiple origins configured. One of them is an S3 bucket and another is a custom origin (ALB, etc.). You accidentally set OAC on the wrong origin.

**Fix:** In the Origins tab, each row shows the origin domain and its access setting. Verify that OAC is on the S3 origin specifically and that the custom origin is set to its own appropriate access method. OAC does not apply to ALB or other custom origins.

---

## Terms used

**Origin**
The server or service that CloudFront fetches content from when it does not have a cached copy. The source of truth for all content.

**S3 REST API endpoint**
The default S3 origin URL format (`bucket.s3.region.amazonaws.com`). Supports OAC, HTTPS, and all modern features. Distinct from the website endpoint.

**S3 static website endpoint**
An alternative S3 origin mode (`bucket.s3-website-region.amazonaws.com`) that adds index/error document routing but loses OAC support and HTTPS.

**Custom origin**
Any HTTP/HTTPS origin that is not S3 with OAC: an ALB, EC2, Lambda function URL (also supports OAC separately), on-premises server, or third-party service.

**Origin Access Control (OAC)**
The current AWS-recommended mechanism for restricting S3 (and other supported origin types) access to a specific CloudFront distribution. Uses SigV4 request signing and bucket policies.

**Origin Access Identity (OAI)**
The legacy predecessor to OAC. A virtual IAM principal attached to a distribution. Still functional on existing setups but deprecated; do not use for new configurations.

**AWS Signature Version 4 (SigV4)**
The cryptographic signing scheme AWS uses to authenticate API requests. OAC causes CloudFront to sign every request to S3 with SigV4 using CloudFront's service credentials.

**Service principal**
An AWS service identifier used as the `Principal` in an IAM or resource policy statement. For CloudFront, the service principal is `cloudfront.amazonaws.com`. Unlike an IAM user or role ARN, no account ID appears in the Principal field — but the `AWS:SourceArn` condition pins the grant to your specific account and distribution.

**AWS:SourceArn condition**
An IAM policy condition key that restricts a permission grant to requests originating from a specific AWS resource ARN. In the OAC bucket policy, it restricts `s3:GetObject` to requests forwarded by your specific CloudFront distribution.

**Block Public Access**
S3's bucket-level (and account-level) safety mechanism that prevents any policy or ACL from granting public access, even if such a statement is accidentally written. Compatible with OAC grants because those grant access to a service principal, not the public.

**403 Access Denied**
The HTTP status code S3 returns when a request lacks authorization. After OAC lockdown, direct S3 URL requests receive this response. This is the expected, desired result.

---

## Going deeper

**What to study next:**

- **CloudFront Functions and Lambda@Edge (rung 8):** With OAC and a REST API origin, you lose the S3 website endpoint's index document routing. A small CloudFront Function at the viewer-request trigger can rewrite `/about/` to `/about/index.html` before the request ever reaches the origin — giving you the best of both worlds.

- **SSE-KMS with OAC:** If your S3 objects are encrypted with a KMS Customer Managed Key (CMK), CloudFront needs permission to call `kms:Decrypt` on that key in addition to the bucket policy. You add a statement to the KMS key policy granting the `cloudfront.amazonaws.com` service principal the `kms:Decrypt` action (with the same `AWS:SourceArn` condition). Check current AWS docs for the exact key policy syntax, as it has evolved alongside OAC.

- **Infrastructure as Code:** In production, you should never configure OAC by hand. In CloudFormation, OAC is the `AWS::CloudFront::OriginAccessControl` resource type. In Terraform, it is `aws_cloudfront_origin_access_control`. The bucket policy can then be constructed from the distribution's ARN output, avoiding the copy-paste pitfall.

- **Account-level Block Public Access:** Beyond bucket-level Block Public Access, AWS offers an account-level Block Public Access setting that applies to all buckets in the account. If your account has this enabled (it should, for most production accounts), individual bucket settings are irrelevant — public access is blocked everywhere. Check your account settings under S3 → Block Public Access (account settings).

**Bridge to rung 3:**

You now know that all content flows through CloudFront — the deadbolt is set. Rung 3 goes inside that flow: once a viewer request arrives at an edge location, what exactly happens before CloudFront either serves from cache or reaches back to your now-private S3 origin? The answer involves a two-tier cache hierarchy and four named lifecycle phases, and understanding those phases is what lets you hook into the right place at the right time — for TTL control, header manipulation, and edge compute.
