# Data Protection: Debugging at Staff Level

> When encryption breaks it rarely says "encryption broke" — it says "500," "access denied," or worse, nothing at all while quietly serving plaintext. This is the playbook for the first fifteen minutes, the bisection tricks, the nightmare bugs, and the moment you stop root-causing and stabilize.

Data-protection bugs are uniquely nasty for two reasons. First, the failure and the cause are usually far apart — a key destroyed months ago surfaces as a restore failure today. Second, the *worst* failures are silent: a system that has stopped protecting data looks exactly like a system that is protecting data, right up until someone reads the plaintext. So debugging here is less about stack traces and more about disciplined reasoning across the three states of data ([L01](./lessons/L01-rest-transit-and-use.md)) and the key hierarchy underneath them ([L04](./lessons/L04-envelope-encryption-and-kms.md)). Read this with [tools.md](./tools.md) open — the instruments there are what you'll actually reach for.

## How this layer fails

The characteristic failure modes of *this* domain — not generic outages:

- **Silent plaintext.** The system keeps working while no longer protecting anything. TLS terminated a hop earlier than you thought and the internal leg runs in the clear ([L02](./lessons/L02-tls-in-transit.md)); a "field-encrypted" column was actually written before the encryption wrapper was wired up; a debug log captures decrypted values at ingestion. Nothing errors. This is the most dangerous class precisely because there's no signal.
- **Unrecoverable ciphertext.** A key was destroyed, a KEK version was dropped in a provider migration, or DEK metadata was lost — and now perfectly good ciphertext is permanent noise. This is an *accidental crypto-shred* ([L07](./lessons/L07-key-rotation-and-lifecycle.md)): data you meant to keep is now indistinguishable from data you deliberately erased.
- **Decrypt-denied cascades.** A key policy change, an expired credential, a rotated KEK the app didn't pick up, or a KMS request-rate quota hit during a re-encryption sweep — and suddenly the app can't unwrap DEKs. Reads fail across the board because a single upstream key operation is refused.
- **Rotation half-states.** A rotation started and stalled: some ciphertext is under the new key, some under the old, and the migration tail never completed. The system limps along until the old key is destroyed on schedule and the stragglers become unreadable.
- **Cert and clock failures in transit.** Expired leaf certs, a broken chain of trust after an intermediate rolled, mTLS rejecting a client whose cert expired, or validation failing because two hosts disagree about what time it is. These present as connection refusals, not "encryption" errors.
- **Secret-vs-key confusion made real.** Someone "rotated" a key when they should have "revoked" a secret (or vice versa), and the object's lifecycle is now wrong for what it protects ([L06](./lessons/L06-secrets-vs-keys.md)) — a leaked credential that got a leisurely deprecation instead of an instant kill, or a data key that got revoked out from under live ciphertext.

## The triage sequence

The first fifteen minutes have an order, and the order is not arbitrary — it walks *down* the dependency chain from symptom toward root, cheapest and most-reversible checks first.

**First: name the state and the direction.** Is this a *confidentiality* failure (plaintext exposed) or an *availability* failure (can't decrypt / can't connect)? They pull in opposite directions. Availability failures you can often mitigate by making the old key live again; confidentiality failures you make *worse* by rushing, and the plaintext is already out. You must know which room you're in before you touch anything, because the reflexes are opposite.

**Second: check the key's lifecycle state, not the app.** Before you read a single line of application code, look at the KMS: is the key enabled, deprecated, scheduled for deletion, or destroyed? Is its policy intact? A huge fraction of "the app can't decrypt" incidents are a key that changed state — rotation, a policy edit, a scheduled deletion that fired — and that's a thirty-second check that eliminates the entire application-layer search space if it comes back clean. Look here *first* because it's the cheapest high-value cut.

**Third: read the KMS audit log for the decrypt timeline.** Whatever the symptom, the decrypt ledger ([tools.md](./tools.md)) tells you what actually happened at the key: a flood of decrypts (possible exfiltration), a wall of `AccessDenied` (policy or credential problem), or an eerie silence (nothing's even reaching the KMS — the problem is upstream, in the network or the credential). The *shape* of the log points you at the layer to investigate next, which is why it comes before you go spelunking in any one service.

The logic of the order: you move from "which failure am I in" (frames everything) → "did the key change" (cheapest structural cause) → "what does the ledger show" (points at the right next layer). Only after those three do you descend into a specific service's code, because now you know which service and why.

## Localizing the fault

The domain-specific bisection question is always the same shape: **cut the search space along the axis the bug actually lives on.** Pick the axis first.

- **Bisect by state.** Reproduce the read path and ask where plaintext first appears or last disappears. Is the data wrong at rest (ciphertext corrupt / wrong key), in transit (TLS/mTLS leg failing), or in use (app decrypts fine but mangles it after)? Testing one hop of the path — `openssl s_client` against exactly one endpoint — isolates a transit fault to a single leg instead of "somewhere in the network."
- **Bisect by key generation.** In a rotation half-state, split the data by key version. Does *everything under the new key* fail while old-key data reads fine (bug in the new key path), or the reverse (old key already gone)? Your ciphertext/key-version inventory ([L07](./lessons/L07-key-rotation-and-lifecycle.md)) is the scalpel — without key version in the ciphertext metadata you can't even make this cut, which is why that metadata is non-negotiable.
- **Bisect by principal.** For decrypt-denied, does it fail for *every* caller or one role? All callers → the key itself (disabled, deleted, policy revoked). One role → an IAM/credential problem scoped to that principal, not the key. This single question separates "the key is gone" from "this one service lost its access."
- **Bisect by hop for transit.** Walk client → LB → service → DB and test each leg independently. The failure is almost never "the network"; it's one specific leg where TLS terminated, a cert expired, or mTLS is misconfigured. Halving the path each time finds it fast.
- **Bisect by time against the change log.** Encryption incidents correlate hard with a *change* — a rotation, a policy edit, a cert renewal, a deploy that moved the encryption wrapper. Bisecting "when did it start" against "what changed then" usually lands the root cause faster than reading any code.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each.

**The delayed crypto-shred (the ghost from months ago).** A key was destroyed or a KEK version dropped, and everything was fine — because nothing read that data for months. Then a restore, an audit export, or a cold-tenant login hits ciphertext whose key no longer exists, and it's *permanently* gone. You corner it by never trusting "nothing uses this key anymore" as a reason to destroy — you prove it from the audit log *and* the ciphertext inventory across every store including backups, and you enforce an archive window long enough to outlast your longest backup retention ([L07](./lessons/L07-key-rotation-and-lifecycle.md)). Prevention is the only real cure; once the key's gone the data's gone.

**The heisenbug of the migration tail.** During lazy rotation, a small fraction of records never got re-encrypted, and they only fail when someone finally reads that specific old record — so it reproduces for one user, one tenant, one report, and nowhere else. It vanishes when you look at aggregate metrics because it's a rounding error by volume. You corner it by querying the inventory for *any* ciphertext still pointing at the deprecated key past its deadline, rather than waiting for reports — you go find the stragglers instead of letting them find you.

**The clock-skew cert failure (prod-only, intermittent).** mTLS or cert validation fails on some hosts and not others, intermittently, because their clocks disagree and a cert is "not yet valid" or "expired" from one host's point of view. It's maddening because the cert is objectively fine and re-running the request on a different host succeeds. You corner it by checking time sync across the fleet early — it's cheap — and by treating "works on retry, different host" as a near-signature of a clock or a per-host cert problem, not a flaky network.

**The rate-limit self-outage during incident response.** You're responding to a suspected compromise by eagerly re-encrypting everything, you fan out millions of `Decrypt`/`GenerateDataKey` calls, and you hit the KMS's per-second quota — turning your incident response into a second, self-inflicted outage that looks like the attack escalating. You corner it by knowing the quota exists *before* the incident and choosing hybrid lazy-with-deadline over brute eager for large datasets, so your response doesn't DDoS your own key service ([L07](./lessons/L07-key-rotation-and-lifecycle.md)).

**The deterministic-encryption leak that isn't a bug.** Someone reports that "encrypted" columns are leaking patterns — the same value produces the same ciphertext, so an attacker can see which rows share a value even without decrypting. This isn't a defect; it's the deliberate deterministic-vs-randomized tradeoff ([L05](./lessons/L05-field-vs-storage-level.md)) that bought you equality search. You corner it by recognizing it's a *design* question surfacing as a "bug" report, and deciding whether the queryability was worth the pattern leak for *this* data class — not by "fixing" the encryption.

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"The database is encrypted, so the data's safe."** Storage-level/TDE encryption ([L03](./lessons/L03-encryption-at-rest.md)) defends against media theft and nothing else. If the symptom is *data exposed to someone with app or credential access*, TDE was never going to help and staring at the storage config wastes the incident. The exposure is app-layer.
- **"TLS scan is A+, so transit is fine."** The scan graded one hop — usually the public front door. The leak is almost always at or beyond a termination point ([L02](./lessons/L02-tls-in-transit.md)), on an internal leg the public scan never touched. A perfect front-door grade actively misleads you away from the real hop.
- **"It's a network flake."** Intermittent connection refusals that recover on retry look like flaky networking but are frequently expired certs, clock skew, or mTLS rejecting a specific client. Chasing packet loss burns time the cert/clock check would have saved.
- **"We rotated the key, so we're protected."** Rotation without destroying the old version is rotation theater ([L07](./lessons/L07-key-rotation-and-lifecycle.md)) — if the concern is a compromised old key, and that version is still enabled for decrypt (which it normally is during deprecate), rotating changed nothing about the exposure you care about.
- **"Crypto-shredding deleted the customer's data."** Destroying the DEK shredded the *primary* ciphertext, but the erasure claim is a false trail if plaintext still sits in backups made before the shred, search mirrors, logs, or caches ([L08](./lessons/L08-tokenization-and-minimization.md)). "Key destroyed" reads as "done" and it isn't.
- **"The KMS denied the decrypt, so the KMS is broken."** Almost always the KMS is working perfectly and *correctly* denying a caller whose policy or credential changed. The fault is in the principal's access, not the service.

## When to stop debugging

The staff judgment call: root-causing and stabilizing are different jobs, and in this domain you often must do the second *first*.

**Mitigate-first when the failure is availability.** If good data is unreadable because of a rotation or policy change, and the old key still exists, the move is to restore decrypt capability — re-enable the old key version, revert the policy — *before* you understand exactly why the new path broke. Users can't wait for your root cause, and this failure mode is usually reversible. Root-cause after the reads are working again.

**Rollback-first when a change caused it.** If the incident started right after a rotation, a wrapper deploy, or a cert roll, and rollback is clean, roll back. The one exception that *forbids* rollback: never bring back a key you're rotating *because it was compromised*. There, going back reintroduces the exposure — you stabilize forward with a fresh key, not backward to the burned one.

**Stop and stabilize when it's confidentiality.** If plaintext is actively exposed, root-causing *how* comes second to stopping the bleed: revoke the credential, disable the key, terminate the leaking path. The plaintext already out is an incident-response and disclosure question, not a debugging one — rotation limits future exposure, it never undoes past exposure.

**Preserve evidence while you stabilize.** The staff discipline is stabilizing *without destroying the forensic trail*. Before you disable a key or revoke a role, make sure the KMS audit log is captured somewhere out of reach — you will need the decrypt timeline to answer "what did they actually read," and that question drives legal and disclosure obligations far beyond the outage. *Disable* rather than *destroy* a suspect key where you can: disabling stops the bleed and is reversible and still auditable; destroying is irreversible and burns the evidence with it. Snapshot the anomalous state, then mitigate.

## See also

- [Tools](./tools.md) — the KMS, audit log, TLS scanner, and inventory you reach for while running this playbook.
- [Concepts](./concepts.md) — the ten-rung map; every failure mode here maps to a rung.
- `../secrets-management/_index.md` — debugging credential leaks and revocation cascades, the sibling half of the secret-vs-key distinction.
- `../privacy-compliance-law/_index.md` — where "is it actually erased?" stops being an engineering question and becomes a regulator's, relevant to every crypto-shredding and exposure incident above.
