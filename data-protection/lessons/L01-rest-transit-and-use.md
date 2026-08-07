# L01 — Where Data Actually Lives — Rest, Transit, and Use

## Intuition

Someone asks "is our data encrypted?" and the honest answer is never yes or no.
The honest answer is "which copy, in which state, protected against which
attacker?" Anyone who answers with a flat yes hasn't actually thought about it
yet — they've answered a compliance question, not a security one.

Think about a paper file holding someone's SSN. It can be in one of three
situations:

- **Locked in a filing cabinet** (at rest) — this protects against someone
  walking into the room and grabbing the folder.
- **Being carried down the hallway in a sealed envelope** (in transit) — this
  protects against someone intercepting it en route between two rooms.
- **Open on a desk while a clerk types it into a form** (in use) — nothing
  protects it here. The clerk has to be able to read it to do the job. That's
  not a bug, it's the whole point of the clerk existing.

A building can have an excellent vault (disk encryption) and a courier
service that only ever uses sealed envelopes (TLS everywhere), and still leak
the SSN constantly — because every clerk who touches the file reads it in the
clear at their desk, and nobody ever asked *who is allowed to be a clerk*, or
*how many other desks a copy of this file ends up on* (a photocopy for
records, a photocopy for the auditor, a photocopy that got faxed and is now
sitting in a fax machine's memory). "Encrypted" describes the envelope and
the vault. It says nothing about the desk, and it says nothing about how many
desks the file visits before the process is done.

This is the single most common mistake in real data-protection work: treating
encryption as a property of the *system* ("we're SOC 2 compliant, everything
is encrypted") instead of a property of a *specific field, in a specific
state, against a specific attacker*. The moment you stop asking "is it
encrypted?" and start asking "for this field, at this hop, who sees plaintext
if this layer fails?" — the entire subject becomes tractable, and arguable,
and reviewable. Every later lesson in this guide — TLS (L02), at-rest
encryption (L03), envelope encryption (L04), field-level encryption (L05),
key lifecycle (L06–L07), tokenization (L08), confidential computing (L09) —
is a deeper technical answer to "how do I close the gap at *one specific
state*, for *one specific attacker*?" This lesson is the frame that makes
those answers meaningful instead of a checklist to tick.

## What's actually happening

Data-protection people talk about exactly three states, and it's worth being
precise about the vocabulary, because "encrypted" means a structurally
different thing in each one.

**Data at rest** is data sitting on persistent storage, not currently moving
across a network and not currently loaded into a process for computation.
Concretely: rows in a database's heap files on disk, objects in S3, blocks on
an EBS volume, a backup archive sitting in Glacier, a log file on a server's
local disk, a message sitting in a Kafka topic's log segment, a cached value
in Redis's RDB snapshot, a `.env` file on a laptop's SSD. The threat is
someone getting hold of the *storage medium itself* — a stolen disk, a
misconfigured public bucket, a leaked backup archive, a decommissioned drive
that was never wiped, a snapshot that got copied to a dev account.

**Data in transit** is data crossing a network boundary between two
processes that don't share memory. Concretely: browser to load balancer,
load balancer to app server, app server to database, app server to a
third-party API, primary database to its read replica, one region's
datastore replicating to another, one microservice calling another over an
internal mesh. The threat is someone positioned *on the wire* between the two
endpoints — a network tap, a compromised router or switch, a
man-in-the-middle proxy, or, very commonly in cloud environments, another
tenant or compromised node sharing the same internal network segment.

**Data in use** is data loaded into a running process's memory and actively
being read, transformed, or computed on: a variable holding a decrypted SSN
inside an API handler, a row your application just pulled out of Postgres and
deserialized into an object, a value sitting in CPU cache or a register
mid-computation, a decrypted document buffered in memory while it's rendered
to a PDF. The threat is someone with access to the *running process's
memory* — root on the host, the hypervisor operator, a debugger attached to
the process, a core dump written to disk after a crash, or, at the sharpest
edge, another tenant on the same physical machine reading memory through a
side channel.

Two consequences of this list matter more than the definitions themselves.

**First: a single logical piece of data has many physical copies, and each
copy has its own state, independently of the others.** Trace one SSN from the
moment a user submits it: it's an HTTPS request body (transit), then a
variable inside the app's request handler (use), then a row in the primary
Postgres database (rest), then a row on the read replica a few milliseconds
later (rest — a *second*, independent copy), then possibly a line in a
request log because someone logged the raw request body for debugging (rest —
a *third* copy, frequently unencrypted and shipped to a third-party SaaS),
then a field inside last night's `pg_dump` backup (rest — a *fourth* copy,
possibly under different key management than the primary), then a value
replicated to a disaster-recovery region overnight (transit, then rest
again — a *fifth* copy). "We encrypt our data" almost never specifies which
of these five-plus copies the claim is actually true for.

**Second: "encrypted" is a fact about a hop, not a fact about a system.** TLS
on the public-facing load balancer says nothing about whether that load
balancer talks to the app server over plaintext HTTP internally — a pattern
so common it has a name (TLS termination) and is covered in full in L02.
Volume encryption on the RDS instance says nothing about whether a DBA
running `SELECT ssn FROM patients` sees plaintext — they do, because
returning plaintext to authenticated callers is the entire point of a
queryable database; that gap is the subject of L03. Every "is it encrypted"
question that doesn't name a hop is, structurally, unanswerable.

A minimal illustration of how "the transit leg is secure" quietly stops being
true one hop later. A load balancer config that terminates TLS and forwards
in the clear:

```nginx
# ALB / nginx: public leg is TLS, internal leg is not
server {
    listen 443 ssl;
    ssl_certificate     /etc/ssl/certs/public.crt;
    ssl_certificate_key /etc/ssl/private/public.key;

    location / {
        # "internal network, it's fine" — this hop is now plaintext HTTP
        proxy_pass http://app-server-internal.vpc.local:8080;
    }
}
```

Nothing here is misconfigured by any normal definition — the public cert is
valid, the browser padlock is green, a scanner hitting the public endpoint
reports A+ on TLS. The transit state from the load balancer to the app
server is simply a second hop that was never evaluated, because the mental
model stopped at "we use HTTPS."

## The workflow

Building a real per-state threat model for a system, step by step:

1. **Pick one sensitive field, not the whole system.** "Is our data
   protected?" is too broad to answer with anything but a shrug. "Is the
   customer SSN protected?" is answerable. Data classification — deciding
   which fields deserve this level of scrutiny in the first place — is
   covered in depth in L10; for this lesson, assume the field is already
   known to be sensitive.

2. **Draw the actual data flow, hop by hop, from origin to every
   destination.** Not the architecture diagram from the wiki — the *real*
   path, including the parts nobody put in the diagram: logging middleware,
   error-tracking tools (Sentry, Datadog, New Relic) that capture request
   and response payloads, analytics pipelines, backup jobs, read replicas,
   and any place a human can run an ad-hoc query or export.

3. **Classify every arrow as transit, every box as rest, and every process
   boundary the data enters as use.** An arrow between two services is
   transit even if it's "internal." A box is rest even if it's a cache with a
   five-minute TTL or a queue message that lives for ten seconds. A process
   is "in use" for the field the entire time it holds a deserialized,
   decrypted copy in memory — including inside a serverless function, inside
   a log-shipping sidecar that touches the raw payload before redaction, and
   inside a stream-processing consumer.

4. **For each state, name the attacker who would see plaintext if that
   specific layer's protection failed or never existed.** Not "an
   attacker" — a specific human or role: the on-call SRE with prod DB
   credentials, the cloud provider's own infrastructure staff, whoever finds
   a decommissioned laptop in the trash, the vendor operating your logging
   SaaS, another tenant sharing a multi-tenant Redis cluster. If no specific
   person or role comes to mind, you haven't identified a risk yet — you've
   identified a slogan.

5. **Mark each state protected, assumed-protected-but-isn't, or
   unprotected**, and write down *why* for the middle category, because
   that's where real incidents live. "Assumed-protected-but-isn't" means
   someone on the team would confidently say "of course that's encrypted"
   and be wrong: TLS terminated at the load balancer with plaintext to the
   backend, at-rest encryption that does nothing against an authenticated SQL
   query, a logging pipeline capturing full request bodies before the app
   ever validates or redacts anything, a backup whose key management was
   never actually checked against the primary's.

6. **Prioritize by ease of attacker access, not by how dramatic the state
   sounds.** "Data in use" sounds the scariest — memory! root! — but
   compromising a running process usually requires host-level compromise,
   which is a comparatively high bar to clear. A plaintext SSN in a log file
   shipped to a third-party SaaS with broad internal search access, or an
   unencrypted backup sitting in a bucket with a loose IAM policy, is
   frequently the far easier compromise in practice — and it's "data at
   rest," the state everyone assumes is already solved because "the disk is
   encrypted."

## Produce the artifact

**System**: Northwind Clinic, a telehealth intake app. A patient fills out a
web form that includes their SSN, needed for insurance verification. Real
architecture: a React SPA behind CloudFront, an ALB, ECS app servers, an RDS
Postgres primary with one read replica, nightly `pg_dump` backups pushed to
S3, request/response logging shipped to a third-party APM (Datadog) for
debugging, and an S3 bucket holding uploaded ID documents.

Tracing the **SSN field** end to end, hop by hop:

```
Browser --(1)--> ALB --(2)--> ECS app server --(3)--> RDS primary --(4)--> RDS replica
                                    |                        |
                                   (5) logging middleware    (6) pg_dump nightly
                                    v                        v
                                 Datadog APM              S3 backup bucket
```

| # | State | Where, concretely | Attacker who'd see plaintext | Protected? | Assumed-protected-but-isn't? |
|---|-------|--------------------|-------------------------------|-------------|-------------------------------|
| 1 | Transit | Browser → ALB (public internet) | Coffee-shop wifi sniffer, ISP, on-path MITM | **Protected** — TLS 1.2+, valid cert, HSTS | — |
| 2 | Transit | ALB → ECS app server (VPC-internal, see nginx example above) | AWS internal network compromise, misconfigured security group, another workload sharing the VPC if peering is loose | **Unprotected** — plain HTTP, "it's internal" | **Yes** — team assumed internal meant safe and never revisited it |
| 3 | In use | Inside the ECS process, SSN as a decoded string right after `request.json()` | Root on the ECS host, a debugger attached to the process, a core dump written to disk after an OOM crash | Unprotected by any encryption control; access requires host compromise | Not assumed protected — the honest, acknowledged gap (see L09) |
| 4 | Rest | RDS primary, `patients.ssn` column | Anyone with SQL access: an on-call engineer with prod DB read access, a compromised app-server credential, a departed contractor whose DB login was never revoked | RDS storage encryption **on** — protects the stolen-volume scenario | **Yes** — "the database is encrypted" appears in the SOC 2 questionnaire, but does nothing against the SQL-access attacker, who is the realistic threat for a SaaS company |
| 4b | Rest (2nd copy) | RDS read replica, same column | Same as above, plus anyone with access to the replica specifically — often looser IAM because "it's just a read replica" | RDS storage encryption on | Same gap as the primary; easy to forget it's an independent copy with its own IAM policy and its own audit trail (or lack of one) |
| 5 | Rest (3rd copy) | Datadog APM — a logging middleware logs `request.body` on any 4xx/5xx response, for debugging | Any Datadog org member with log-search access, plus Datadog itself as a subprocessor | **Unprotected — full SSN in plaintext logs** | **Yes, badly** — nobody thought of the error-logging middleware as "a copy of the SSN," but it is one, shipped to a third party, searchable by anyone in the company with a Datadog seat |
| 6 | Rest (4th copy) | Nightly `pg_dump` → S3 backup bucket | Anyone with S3 read access on that bucket; matters whether the bucket's policy history ever included a public grant | Bucket has SSE-S3 (provider-managed key) | **Partially** — protects against stolen-disk-style access only; whether the backup uses the *same* key management rigor as production was never actually verified (see L04 on DEK/KEK separation) |

The logging gap in row 5 is worth making concrete, because it's the single
most common real-world instance of "assumed-protected-but-isn't." A
perfectly reasonable-looking debug middleware:

```javascript
// Express middleware — logs the request body on any error response
app.use((req, res, next) => {
  res.on("finish", () => {
    if (res.statusCode >= 400) {
      logger.error("request failed", {
        path: req.path,
        status: res.statusCode,
        body: req.body, // <- includes ssn, unredacted, shipped to Datadog
      });
    }
  });
  next();
});
```

Every line of that middleware is defensible in isolation — logging the
request body on failure is a completely normal debugging aid. But it creates
an unencrypted, third-party-hosted, broadly-searchable fifth copy of the SSN
that never shows up in a "is the database encrypted" conversation, because
nobody frames a logging line as a *copy of the data at rest*.

**The one-sentence version of this table for a stakeholder**: TLS covers the
public leg, at-rest encryption covers physical-media theft on two of four
storage copies, and the SSN is sitting in plaintext both in a third-party log
pipeline and inside a live process every time it's used — those are the two
gaps that would actually matter in a breach, and neither one shows up if the
only question asked is "is it encrypted?"

That table — filled in for a real system, for one real field, every hop
walked, one named attacker per row — **is the artifact**: a three-state
threat model that turns a fuzzy compliance question into a short, prioritized
list of concrete gaps someone can actually go fix.

## Pitfalls

**Treating "encrypted" as one fact about the whole system.** The question "is
X encrypted?" has no single answer. The correct question is always "is X
encrypted at [state], against [attacker]?" If a teammate answers "yes, it's
all encrypted," the right follow-up is "which copies, and against whom?"

**Confusing at-rest encryption with access control.** Disk, volume, and TDE
encryption defend against someone stealing the physical or virtual storage
medium. They do nothing against someone who queries the data through the
normal application or database interface with valid credentials — which is
how most real breaches actually happen. This is the most common false sense
of security in the whole field, and it's why "encrypted at rest: yes" boxes
on vendor security questionnaires are close to meaningless on their own (L03
goes deep on exactly what at-rest encryption does and doesn't cover).

**Assuming TLS termination means the whole path is encrypted.** Load
balancers, CDNs, and API gateways commonly terminate TLS and speak plaintext
HTTP to the next hop because that hop is "internal" or "in the VPC." That
internal hop is still transit, still crosses a process and network boundary,
and is still visible to anyone positioned on that internal segment. "We use
HTTPS" is a claim about hop 1, not about hops 2 through N (L02 covers mTLS
as the standard fix for exactly this gap).

**Forgetting backups, logs, caches, and replicas are separate copies with
their own protection status.** Teams secure the primary database and stop
there. The backup, the replica, the cache layer, the search index, and the
log pipeline are all independent "at rest" instances of the same field,
frequently with weaker encryption, weaker key management, or weaker access
control than the one system everyone actually audited.

**Believing "in use" can be closed the same way rest and transit can.** A
running application, by definition, must decrypt data to do anything useful
with it — validate it, display it, compute on it. "In use" is the state
where the honest answer is usually "unprotected, and here's why that's an
acceptable, bounded risk," not "protected." Confidential computing and
homomorphic encryption (L09) narrow this gap in real but limited ways; they
do not close it into "just like TLS."

**Not naming the attacker.** "We should encrypt this to prevent unauthorized
access" is not a threat model, it's a slogan. Naming the attacker — external
network sniffer vs. insider with SQL access vs. cloud provider staff vs.
laptop thief — is what tells you *which* control actually addresses the
risk. TLS stops the sniffer and does nothing about the insider. Row-level
access control stops the insider and does nothing about the laptop thief.
Disk encryption stops the laptop thief and does nothing about either of the
first two. A control that isn't matched to a named attacker is theater.

**Assuming internal network traffic is inherently trusted.** "It's inside
our VPC" is a network topology fact, not a security guarantee. Cloud
provider internal networks, container-to-container traffic, and service
mesh hops are all still transit, still susceptible to compromise of any
single node on that segment, and increasingly expected — by auditors and by
zero-trust architectures alike — to be encrypted just like the public leg.

**Auditing the primary system and calling the field "handled."** A field
being protected in the system of record while an unprotected fifth copy sits
in an APM tool, a spreadsheet export, or a support ticketing system is not a
partial win — from the attacker's point of view, the field is exactly as
exposed as its weakest copy, full stop. The threat model has to be run
against every copy the earlier data-flow step actually found, not just the
one everyone already thinks of as "the database."

## Terms used

- **Data at rest** — data on persistent storage, not currently moving across
  a network and not currently loaded into a process for computation (disk,
  object storage, backups, logs, snapshots).
- **Data in transit** — data crossing a network boundary between two
  processes or hosts that don't share memory.
- **Data in use** — data loaded into a running process's memory and being
  actively read or computed on.
- **Threat model** — an explicit statement of which attacker, with which
  access, is being defended against for a given asset; without one,
  "secure" is undefined.
- **Attacker** — the specific actor (a role, not an abstraction) who would
  gain something — plaintext, access — if a given control were absent or
  failed.
- **Plaintext / ciphertext** — data in its readable form versus its
  encrypted form; the entire discipline is about minimizing where, and for
  how long, plaintext exists.
- **TLS termination point** — the network hop where encrypted traffic is
  decrypted back to plaintext (a load balancer, CDN, or reverse proxy);
  everything past this point is a new transit leg that needs its own
  evaluation.
- **Trust boundary** — a line across which you stop assuming the other side
  is safe by default and require an explicit control (encryption,
  authentication, validation) to cross it.
- **Defense in depth** — layering independent controls (transit, rest,
  access control, minimization) so a single control's failure doesn't expose
  plaintext outright; the three-state model is the map for where those
  layers need to exist.
- **Blast radius** — how much sensitive data a single compromised
  credential, host, or copy exposes; introduced fully in L08 (tokenization),
  foreshadowed here because every unprotected copy found in the artifact
  table widens it.
- **Data flow diagram** — the hop-by-hop map of where one specific field
  actually travels, as distinct from the team's architecture diagram, which
  usually omits logging, backups, and third-party tooling.

## Going deeper

**Next in this guide** — the three states become three concrete technology
lessons, each closing one gap this lesson's artifact exposed:

- [L02 — TLS and Encryption in Transit](./L02-tls-in-transit.md): closing
  the transit gaps the artifact surfaces — handshake mechanics, certificate
  chains of trust, and mTLS for service-to-service hops like row 2 above.
- [L03 — Encryption at Rest — Disk, Database, and Object Storage](./L03-encryption-at-rest.md):
  what TDE, full-disk, and server-side object encryption actually cover, and
  precisely why none of them cover the SQL-access attacker in row 4.
- [L04 — Envelope Encryption and KMS for Application Data](./L04-envelope-encryption-and-kms.md):
  the pattern for protecting the "in use" and "at rest" copies at the
  application layer instead of relying on infrastructure defaults alone.
- [L05 — Field-Level vs Storage-Level Encryption](./L05-field-vs-storage-level.md):
  why row 4's gap often gets closed by moving protection from the storage
  layer down to the field itself.
- [L08 — Tokenization and Data Minimization](./L08-tokenization-and-minimization.md):
  the alternative strategy of never letting a field like the SSN exist in
  five separate copies in the first place.
- [L09 — Encryption in Use and the Limits of the Model](./L09-encryption-in-use.md):
  the honest current state of confidential computing and homomorphic
  encryption for the row-3 gap this lesson names but does not solve.
- [L10 — The Architect — An Org-Wide Data Protection Program](./L10-org-wide-data-protection-program.md):
  turning a single field's table into a repeatable classification-to-controls
  program run across every team and system.

**Existing corpus**:
- `../threat-modeling/_index.md` — general-purpose threat modeling method
  (STRIDE, attacker enumeration); this lesson is that method specialized to
  the data lifecycle specifically.
- `../networking/_index.md` — for the mechanics of what "on the wire"
  actually means at each network layer, useful for naming the transit
  attacker with precision instead of vaguely.
- `../postgresql/_index.md` and `../mongodb/_index.md` — for where "at
  rest" and "in use" actually live inside a specific database engine (heap
  files, WAL, buffer cache, page cache).
- `../aws/_index.md` — for how S3, RDS, and EBS encryption options map onto
  the at-rest state in a real cloud deployment, and their default settings.
- `../owasp-top-10/_index.md` — sensitive data exposure and cryptographic
  failures as the vulnerability class this entire guide addresses from the
  defender's side.
- `../security-headers/_index.md` — HSTS and related headers as the
  client-side enforcement layer that keeps the transit leg from silently
  downgrading to plaintext.
