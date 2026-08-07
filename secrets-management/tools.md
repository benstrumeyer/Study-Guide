# Secrets & Key Management: Tools

> The staff engineer's instrument panel for secrets — what each instrument answers, how you actually wield it, the one power move, and the blind spot that will bite you if you trust it too far.

Every rung of the [concepts ladder](./concepts.md) implies an instrument. "Get the value out of code" needs a scanner that can *find* the value. "The manager is the source of truth" needs a way to read the audit log and ask *who touched this*. "Revoke and rotate first" needs a console you can drive under adrenaline. This page is the panel behind the glass: the tools a staff engineer keeps warm so that when a secret leaks at 2 a.m., the response is muscle memory, not a scavenger hunt.

A note before the panel. Almost none of these tools "manage secrets" in the way a junior imagines — there is no single button that makes credentials safe. Each answers one narrow question. The staff skill is knowing *which question you are actually asking* and reaching for the instrument that answers exactly that, instead of squinting at the wrong dial.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Secret scanner** (pre-commit + history + push protection) | "Is there a live credential in this code, this diff, or this repo's entire history?" | Before every commit; on every repo you inherit; the instant a leak is suspected |
| **The secret manager console / CLI** (Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault) | "What is stored, who may read it, what version is live, and can I rotate it right now?" | Daily storage and reads; and as the cockpit during rotation and revocation |
| **The audit log** (the manager's access trail + cloud audit trail) | "Who or what read this secret, from where, and when?" | Post-leak forensics; least-privilege reviews; proving a secret was *never* read |
| **The KMS console** | "What master keys exist, who can use them to decrypt, and when were they rotated?" | Envelope-encryption design; key-custody review; the 'can an attacker with the ciphertext actually decrypt it' question |
| **Identity / IAM inspector** (role, policy, and token tooling) | "What identity is this workload running as, and exactly which secrets can that identity reach?" | Removing stored credentials; least-privilege scoping; debugging 'permission denied' at fetch time |
| **The pipeline / OIDC trust view** (CI settings + cloud trust policy) | "How does the pipeline get its cloud credential, and is anything long-lived stored in CI?" | Every deploy-path review; hunting a secret that leaks only in CI |
| **Image & container inspector** (image history + `docker inspect` + layer tooling) | "Did a secret get baked into an image layer or left visible in a running container?" | Any time a secret passes through a build; auditing published images |
| **Canary / decoy tokens** | "Is anyone using a credential they should never have?" | Planted ahead of time in repos, buckets, and configs as a tripwire |

---

## Core tools, deeply

### Secret scanners — the smoke detector, not the fire department

**What it is.** A pattern-and-entropy engine that reads text and flags things shaped like credentials: AWS key IDs, private-key headers, high-entropy strings, provider-specific token formats. It lives in three places that a staff engineer treats as three different tools even when one product spans them: a **pre-commit hook** (blocks the secret before it ever becomes a commit), **push protection** on the forge (blocks it at the server even if the local hook was skipped), and a **history scanner** (walks every commit already in the repo, because the leak you inherited is invisible to the first two).

**How a staff engineer actually uses it.** Not as a nag on their own laptop — as a *default that every repo in the org is born with*. The tutorial usage is "run the scanner and fix what it finds." The staff usage is treating the three layers as defense in depth with distinct failure modes: the local hook is bypassable (`--no-verify`), so it is a convenience, not a control; push protection is the real gate because it runs where the developer can't skip it; history scanning is the archaeology you run on acquisition, on a repo you're about to open-source, and as a scheduled sweep because tokens get committed by tools nobody reviewed. They also tune the signal deliberately — a scanner that cries wolf on every UUID gets disabled by the team, and a disabled scanner protects nothing, so managing false positives *is* the security work.

**The power move.** When a leak is confirmed, run the history scanner not to find *whether* it leaked but to find *every sibling* — the same careless commit that added one key often added five, and the same developer's other repos often repeat the pattern. One confirmed leak is a thread; pull it across history and across repos before you declare the blast radius.

**Its blind spot.** A scanner tells you a string *looks like* a credential. It cannot tell you the credential is *live*, *privileged*, or *already exploited*. It will miss a secret it has no pattern for (a bespoke internal token, a base64-wrapped blob, a password split across two variables), and it will shrug at a perfectly valid credential that simply doesn't match its shapes. Clean scanner output is the absence of evidence, never evidence of absence.

### The secret manager — the source of truth and the cockpit

**What it is.** The purpose-built service from [rung 4](./lessons/L04-the-secret-manager.md) that is the one authoritative home for credentials: central storage, per-identity access control, an audit trail, and version history. In practice you meet it as a console (for humans) and a CLI/SDK (for machines and for you under pressure).

**How a staff engineer actually uses it.** The tutorial teaches "store a secret, read it back." The staff engineer uses the manager as the **cockpit for lifecycle events**: rotation, revocation, versioning, and access review. They know the read path their apps use is not the path they'll drive during an incident — apps *fetch by identity at runtime*, but the human revoking a leaked credential drives the console/CLI directly, and those are different muscle memories worth having both of. They lean hard on **versioning**: rolling a secret forward and, crucially, knowing how to pin or roll back a version when a rotation breaks consumers. And they treat the manager's access policy as the actual security boundary — the secret's protection is only as good as the answer to "which identities can read this," which lives here.

**The power move.** Before rotating anything consequential, use the manager together with the audit log to enumerate *every consumer that has read this secret recently*. Rotation breaks whoever you forgot; the audit trail is the list of who you must not forget. This turns rotation from a leap of faith into a checklist.

**Its blind spot.** The manager knows the secret *was read by an authorized identity*. It does not know what happened after — whether that identity then logged the value, shipped it to a crash reporter, cached it to disk, or handed it to a compromised process. The manager's boundary ends at the successful read. Everything the [concepts ladder's rung 3](./lessons/L03-why-env-vars-arent-enough.md) warned about (logs, `/proc`, crash dumps) happens *downstream* of the read, invisible to the manager.

### The audit log — the only witness

**What it is.** The append-only record of every access: which identity read which secret, from where, at what time, allowed or denied. It's a feature of the manager and, more broadly, of the cloud's own audit trail.

**How a staff engineer actually uses it.** Two modes. In **peacetime**, it's a least-privilege review tool — a policy that grants read on ten secrets but whose audit log shows reads on two is a policy that's eight secrets too broad, and the log is how you find that. In **wartime**, it's the primary forensic instrument: after a suspected leak, the log answers "was this credential ever actually used by something other than our known workloads, and from an IP or identity we don't recognize?" A staff engineer knows *which* fields the log carries (identity, source, timestamp, action) so they can pivot fast instead of learning the schema during the fire.

**The power move.** Use the audit log to prove a *negative*. After you rotate a possibly-leaked secret, the question leadership asks is "did anyone use it?" A clean log from the moment of exposure to the moment of revocation — no unexpected identities, no foreign sources — is how you downgrade an incident from "breach" to "near miss" with evidence instead of hope.

**Its blind spot.** The log records reads *against the manager*. If the secret leaked and was used directly against the *target system* (the database, the third-party API) without ever touching your manager again, the manager's log is silent — you need the target system's own logs for that. The audit log also can't see a read that happened before logging was enabled, which is exactly why the setup section below exists.

### The KMS console — the vault door behind the vault

**What it is.** The key management service from [rung 5](./lessons/L05-encryption-at-rest-envelope.md): where master (key-encryption) keys live, never leaving the hardened boundary, used to encrypt the data keys that encrypt your secrets.

**How a staff engineer actually uses it.** They reason about it as the **last line that makes stolen ciphertext worthless**. The design question they bring here is "if an attacker exfiltrates the encrypted store, what else must they compromise to decrypt it?" — and the answer must be "permission to use a KMS key they don't have." They review *who and what can call decrypt*, because a master key everyone can use is envelope encryption with the envelope unsealed. They also care about master-key rotation being cheap (re-encrypt only the data keys) and use that to justify rotating root keys on a real cadence rather than never.

**The power move.** Model the break-glass path explicitly: separate the identities that can *use* a key to decrypt from the identities that can *administer* or *delete* it, so no single compromised principal can both read every secret and destroy the recovery path. Encoding separation of duties in KMS policy is the architect move from [rung 10](./lessons/L10-architect-org-hygiene-leak-response.md) made concrete.

**Its blind spot.** KMS protects data *at rest*. It says nothing about a secret in use — once an authorized workload has decrypted a value into memory, KMS is out of the loop. And a lost or destroyed master key can render every dependent secret permanently unrecoverable, so the tool that protects you is also a single point of catastrophic failure if custody and backup aren't designed.

### Identity / IAM inspector — the 'who is this workload' lens

**What it is.** The tooling that shows what identity a running workload holds (IAM role, service account, Kubernetes service-account token, managed identity) and precisely which secrets that identity's policy permits — the machinery behind [rung 6](./lessons/L06-identity-based-access.md).

**How a staff engineer actually uses it.** To *eliminate* stored credentials and to *debug the fallout* when identity-based access misbehaves. The most common real bug in a mature setup is not a leaked secret — it's "permission denied at fetch," and the inspector is how you see the gap between the identity the workload actually assumed and the policy on the secret it's trying to read. They read policy as an attacker would: given this identity, what is the complete set of reachable secrets, and is any of it wider than this workload's job?

**The power move.** After attaching an identity and scoping its policy, *verify from the workload's own vantage point* what it can reach — confirm the least-privilege scope empirically rather than trusting that the policy you wrote is the policy in effect. The policy you intended and the policy that's live diverge more often than anyone admits.

**Its blind spot.** The inspector shows *permitted* access, not *actual* behavior — that's the audit log's job. And it reasons about one identity at a time; it won't naturally reveal a *chain* where a workload can assume another identity that can reach far more. Privilege that arrives through delegation is exactly the kind the single-identity view flatters.

### Pipeline / OIDC trust view, image inspector, and canary tokens

These three share a theme from [rungs 8](./lessons/L08-secrets-in-cicd-and-containers.md) and [10](./lessons/L10-architect-org-hygiene-leak-response.md): secrets leak in the seams, so you need instruments pointed at the seams.

The **pipeline / OIDC trust view** answers whether your CI holds anything durable. A staff engineer reviews the trust relationship — the pipeline exchanges a short-lived signed identity token for temporary cloud credentials — and confirms there is no long-lived cloud key sitting in CI settings to steal. *Power move:* scope the trust policy so only the specific pipeline (specific repo, specific branch/environment) can assume the role, not any workflow that can mint a token. *Blind spot:* it shows the cloud-credential path but not secrets a build script fetches and then carelessly echoes into build logs.

The **image & container inspector** answers whether a secret got baked into a layer or left visible at runtime. The staff engineer reads image *history* (a secret `COPY`d or passed as a build arg is permanent in a layer, exactly like git history) and `docker inspect`/`/proc` on a running container (runtime env-var secrets are visible there). *Power move:* audit the *published* image the way an attacker who pulled it would — walk the layers looking for the secret, because "we deleted it in a later step" does not remove it from history. *Blind spot:* it finds secrets that landed in the artifact; it can't see a secret that was correctly injected at runtime and then leaked by the app itself.

**Canary / decoy tokens** answer a question no other tool can: *is someone using a credential they should never possess?* You plant deliberately fake credentials in repos, buckets, and config; any use fires an alert, because nothing legitimate ever touches them. *Power move:* seed canaries in the exact places real secrets would tempt an attacker (a `.env`-looking file, a config with an "admin" key), so a breach announces itself instead of hiding. *Blind spot:* a canary only fires if the attacker takes the bait; a careful adversary who ignores it leaves it silent, so absence of a canary alert proves nothing.

---

## Choosing under pressure

**"A secret may have just leaked — someone pasted a key in a public channel / a repo went public."** Reach first for the **secret manager cockpit to revoke and rotate**, not for forensics. The concepts ladder's hard rule governs the tool order: *revoke and rotate first, investigate second*. Only once the credential is dead do you turn to the **audit log** (was it used?) and the **history scanner** (where else did it leak?). Forensics on a live leaked credential is bleeding while you photograph the wound.

**"An app suddenly can't read its secret in production."** This is almost never a leaked secret — reach for the **IAM / identity inspector** first. The usual cause is an identity or policy change: the workload isn't running as the identity you think, or the secret's policy no longer grants it. Check the identity, then the policy, then the audit log for the *denied* read that confirms it. Rotating or re-storing the secret — the reflex — usually fixes nothing here.

**"We're inheriting a repo / codebase we didn't write."** Reach first for the **history scanner**, not the current HEAD. A clean working tree tells you nothing about the commits behind it, and inherited repos are where the oldest, most-forgotten credentials sleep. Scan history, then stand up pre-commit and push protection so the repo stops accumulating new ones.

**"A secret is passing through the build/deploy pipeline for the first time."** Reach for the **pipeline / OIDC trust view and the image inspector together**. The two failure modes — a long-lived key stored in CI, and a secret baked into an image layer — are invisible to the manager and to scanners pointed at source. You verify the credential path *and* the artifact, because the pipeline is precisely where source-focused tools stop looking.

---

## Setup that pays rent

The staff move that separates a controlled incident from a scramble is that **the incident is not the time to add logging** — or scanning, or a runbook, or a canary. Each of these must be in place *before* the leak, because their whole value is capturing the moment you can't rewind. Configure these when it's calm:

- **Turn on audit logging before you store anything that matters, and confirm it's actually recording.** The single most demoralizing sentence in a secrets incident is "we don't have logs from before Tuesday." A read that happened before logging was enabled is a read you can never see. This is the highest-leverage pre-work on the page.
- **Make scanning a default, not a personal habit.** Push protection at the forge and history scanning on a schedule, applied org-wide, so a new repo is born protected and no developer's skipped hook is the whole defense. A control that depends on remembering to run it is not a control.
- **Attach workload identities and remove stored credentials while the system is healthy.** Migrating off a stored "secret-zero" credential under incident pressure is how outages happen. Do the identity-based-access work from rung 6 in daylight so that during a fire there is simply no long-lived credential to worry about.
- **Pre-seed canary tokens in the tempting places.** A tripwire planted after the break-in catches nobody. Decoys only work if they were already lying where the attacker would reach.
- **Write and rehearse the revoke-and-rotate runbook, and know the console path cold.** Rotation and revocation should be a drilled sequence — which secret, which consumers to expect breakage from (from the audit log), which command in which console — not a doc you're reading for the first time with an executive watching. Rehearsing a rotation on a low-stakes secret is how the real one goes calmly.
- **Design KMS key custody and separation of duties up front.** Who can decrypt, who can administer, who can delete, and where the backup lives — decided deliberately, not discovered when a key is lost. The recovery path is worthless if it was never built.

The through-line: every instrument on this panel is most valuable *before* you need it. The scanner that was already running, the log that was already recording, the runbook you'd already rehearsed, the identity that meant there was nothing to leak — that pre-work is the actual job. See [debug.md](./debug.md) for how you drive these instruments once something has already gone wrong.
