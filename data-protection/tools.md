# Data Protection: Tools

> The staff engineer's instrument panel for encryption, keys, and secrets — what each instrument actually answers, the one power move per tool, and the blind spot it can never see past.

Every tool in this domain answers exactly one question well and lies about everything else. A KMS tells you who *called* it, not who *should* have. A TLS scanner tells you the handshake is clean, not that the load balancer decrypts your traffic and forwards it in plaintext. The staff skill isn't knowing the tools — it's knowing the exact edge of what each one can see, so you never mistake a green dashboard for a protected system. This guide is about that edge.

Read this alongside [concepts.md](./concepts.md), which frames the three states of data ([L01](./lessons/L01-rest-transit-and-use.md)) that every tool below is ultimately measuring against.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **KMS (cloud or Vault Transit)** | Who can wrap/unwrap which key, and is the key still trusted? | Any envelope-encryption design; before you trust "it's encrypted at rest" ([L04](./lessons/L04-envelope-encryption-and-kms.md)) |
| **KMS audit log (CloudTrail `Decrypt` events / Vault audit device)** | Who actually decrypted what, and when? | Suspected compromise; proving deprecation is real; anomalous-access hunts ([L07](./lessons/L07-key-rotation-and-lifecycle.md)) |
| **TLS scanner (SSL Labs / `testssl.sh` / `openssl s_client`)** | Is *this one hop* actually encrypted, with what cipher and cert? | Verifying a public endpoint; auditing where TLS silently terminates ([L02](./lessons/L02-tls-in-transit.md)) |
| **Secrets manager (Vault / cloud Secrets Manager)** | Where does this credential live, who reads it, and can I revoke it now? | Anything that proves identity rather than protects data ([L06](./lessons/L06-secrets-vs-keys.md)) |
| **Secret scanner (`gitleaks` / `trufflehog` / push protection)** | Did a live credential leak into code, history, or logs? | CI gate; pre-incident hygiene; post-leak blast-radius sizing |
| **Ciphertext/key inventory (your own query over key-version metadata)** | Which data is under which key generation, right now? | Any rotation; proving a deprecated key can finally be destroyed ([L07](./lessons/L07-key-rotation-and-lifecycle.md)) |
| **Data-classification / discovery scanner (Macie-class)** | Where does sensitive data actually sit, including where it shouldn't? | Scoping controls; finding the plaintext copy nobody documented ([L10](./lessons/L10-org-wide-data-protection-program.md)) |
| **Tokenization vault / service** | Can I remove this value from the system's blast radius entirely? | When encrypting-in-place still leaves too much compliance scope ([L08](./lessons/L08-tokenization-and-minimization.md)) |

## Core tools, deeply

### KMS — the key authority

**What it is.** A centralized service that generates, stores, and controls access to key material, and performs wrap/unwrap (or encrypt/decrypt) operations *without ever handing you the raw key*. It is the single source of truth for key policy, access logging, and rotation across your org.

**How a staff engineer actually uses it.** Not as "the thing that encrypts my data" — the KEK inside a KMS almost never touches your bulk data. You use it as a *policy and revocation boundary*. The real design question you bring to a KMS is never "which algorithm" (it picks a sane one); it's "what is the blast radius of this one key, and who holds `Decrypt` on it?" You scope keys so that the set of principals who can unwrap a given DEK is exactly the set who legitimately need that tenant's data — because the key policy, not the ciphertext, is what actually gates access once an attacker is already inside your account. A staff engineer reads the key policy the way a security reviewer reads an IAM boundary: as the real access-control surface.

**One power move.** Split the KMS *by blast radius, not by convenience*. Give the root KEK that wraps every tenant's DEK its own key policy, its own review cadence, and dual-control on destroy — then keep it far away from the day-to-day keys engineers actually touch. When an engineer offboards, you rotate the keys they had `Decrypt` on; if you scoped tightly, that's a small, boring list instead of "everything."

**Blind spot.** A KMS cannot tell you whether a decrypt was *legitimate*. It faithfully logs that principal X called `Decrypt` on key Y at time T and returned plaintext — it has no idea whether X was an attacker wearing X's stolen role. It also cannot see what happens to the plaintext *after* it hands it back: once your app has the decrypted bytes in memory, the KMS is blind. That's the "in use" gap ([L09](./lessons/L09-encryption-in-use.md)) no KMS closes.

### KMS audit log — the decrypt ledger

**What it is.** The append-only record of every operation against your keys — CloudTrail `Decrypt`/`GenerateDataKey` events, or a Vault audit device. Separate from the KMS itself because during an incident you must trust it even if the KMS's access controls are what failed.

**How a staff engineer actually uses it.** As the answer to "is deprecation real?" A key you moved to *deprecated* is supposed to decrypt old data and never encrypt new — the audit log is how you *prove* nothing is still writing under it, and how you know the migration tail is finally empty so the key can be archived and eventually destroyed. During a compromise it flips to a forensic instrument: the decrypt-volume timeline against a key is often the clearest picture of what an attacker actually reached, because they had to come through the KMS to read anything.

**One power move.** Baseline decrypt volume per key *before* you need it, and alert on the derivative. A tenant DEK that normally sees a decrypt every few minutes suddenly getting hammered thousands of times is either a runaway job or an exfiltration sweep — and you want that alert wired months before the bad night.

**Blind spot.** It sees calls, not intent, and it stops at the KMS boundary. It cannot tell you the plaintext was then written to a log, copied to a search mirror, or cached at a CDN. The decrypt was one event; the sprawl afterward is invisible to it.

### TLS scanner / `openssl s_client` — the single-hop truth-teller

**What it is.** A tool that completes (or inspects) a real handshake against one endpoint and reports the negotiated protocol version, cipher suite, certificate chain, expiry, and whether forward secrecy is in play.

**How a staff engineer actually uses it.** Not to get an A+ grade — to *map where TLS stops*. The tutorial usage is "scan my public domain." The staff usage is walking the whole path: client → load balancer → service → database, and asking at each hop "is this leg encrypted, or did we terminate TLS at the LB and forward plaintext across the internal network we've quietly decided to trust?" ([L02](./lessons/L02-tls-in-transit.md)). You point `openssl s_client` at the *internal* endpoints, not just the front door, because that's where the honest audit lives.

**One power move.** Test service-to-service legs for mTLS specifically — confirm the *server* rejects a client that presents no certificate. A one-way TLS check passes happily on a link that was supposed to be mutually authenticated; the only way to know mTLS is actually enforced is to try connecting *without* a client cert and confirm you're refused.

**Blind spot.** It validates the pipe, not the payload or the peer's honesty. A perfect TLS score says nothing about whether the endpoint you reached logs the plaintext, whether the cert belongs to who you think, or whether the data was already exposed at a termination point one hop upstream. Transit encryption verified ≠ data protected.

### Secrets manager — the credential home and kill switch

**What it is.** A service whose entire job is to store credentials (DB passwords, API tokens, private keys-as-secrets), broker access to them, and let you *revoke* one instantly. The lifecycle it models is revocation, which is what separates a secret from a key ([L06](./lessons/L06-secrets-vs-keys.md)).

**How a staff engineer actually uses it.** As a revocation lever you can pull under pressure. The design goal is that when a credential leaks, the response is a single revoke that propagates everywhere, not a scavenger hunt through config files and environment variables. So you route *every* consumer through the manager (ideally with short-lived dynamically-issued credentials) precisely so that "rotate the DB password" is one action with a known blast radius, instead of an unknown number of services silently breaking.

**One power move.** Prefer dynamic, short-TTL secrets over long-lived static ones wherever the consumer can handle renewal. A credential that expires in an hour on its own turns most leaks into non-events — the stolen value is dead before the attacker finishes reading your logs — and it makes rotation continuous instead of a scary quarterly event.

**Blind spot.** It knows where the secret lives and who's *allowed* to read it, but not everywhere it has already sprawled — the copy an engineer pasted into a `.env`, baked into a container image, or echoed into a CI log. That trail belongs to the secret scanner below, not here.

### Secret scanner — the leak detector

**What it is.** A pattern-and-entropy engine (`gitleaks`, `trufflehog`, provider push-protection) that hunts live credentials in source, git history, images, and logs.

**How a staff engineer actually uses it.** As a CI gate first, a forensic tool second. Preventing the commit is worth a hundred post-hoc scans, so you wire it into the push path. But when a leak *does* land, you use the same tool to size blast radius — how far back in history, which branches, which built images already shipped it — because a secret in git history is compromised even after you delete the file, and the honest response is "revoke it," not "force-push the history away and hope."

**One power move.** Treat any hit as *already compromised* and revoke-then-rotate on the spot, before you finish investigating how it leaked. The credential's secrecy is gone the instant it hit a shared surface; debating whether anyone noticed is wasted time.

**Blind spot.** It finds *shaped* secrets — things that look like tokens. It's far weaker on a password that looks like an ordinary string, a credential split across variables, or a secret that leaked through a channel it doesn't scan (a screenshot, a support ticket, a third-party log). Green scanner ≠ no leaks.

### Ciphertext & key-version inventory — the rotation compass

**What it is.** Not a product — a query you can run over your own data's envelope metadata to answer "which key generation is each ciphertext under, right now?" It exists only if you put the key version *in the ciphertext's own metadata* ([L07](./lessons/L07-key-rotation-and-lifecycle.md)).

**How a staff engineer actually uses it.** As the thing that makes rotation finishable. Lazy rotation is only safe if you can see the tail — the stragglers still pointing at a deprecated key past their migration deadline. This inventory is how you know a deprecated key is finally safe to destroy (nothing references it) versus how you avoid an accidental crypto-shred (something still does). Without it you're forced into panicky all-or-nothing eager rotation every single time.

**One power move.** Make every stored ciphertext self-describe its key — carry the `kek_alias`/`dek_id`/`algo` in an envelope header on the object itself, never in a side table you might forget to update. That single discipline is what crypto-agility actually *is* mechanically, and it converts rotation from a fire drill into a background sweep.

**Blind spot.** It only sees the stores you thought to instrument. The backup snapshot, the analytics mirror, the read replica — each holds ciphertext under some key version too, and if they're outside your inventory query, your "safe to destroy" verdict is wrong in exactly the direction that loses data.

### Tokenization vault — the scope eraser

**What it is.** A service that swaps a sensitive value for a meaningless token, holding the real value in a tightly controlled vault (or deriving it via format-preserving encryption for the vaultless variant) ([L08](./lessons/L08-tokenization-and-minimization.md)).

**How a staff engineer actually uses it.** As a *blast-radius reducer*, not an encryption alternative. The move is to get the raw PAN or SSN out of ninety percent of your systems entirely, so those systems fall out of compliance scope as a direct side effect — the analytics database, the logs, the support tooling all now hold tokens that are worthless if stolen. You reach for tokenization exactly when "encrypt it in place" would still leave the sensitive value present (and therefore in-scope) everywhere it flows.

**One power move.** Push the tokenization boundary as far *upstream* as you can — token at ingestion, before the value ever lands in your general-purpose stores — so the largest possible fraction of your architecture never sees the real data at all.

**Blind spot.** It concentrates all the sensitivity into the vault. The vault (and the small set of systems that can detokenize) is now the crown jewel, and tokenization tells you nothing about how well *that* is defended. You've shrunk the blast radius, not eliminated it — you've moved it somewhere you'd better be watching closely.

## Choosing under pressure

**"Is our customer data actually encrypted at rest?"** Start at the KMS and its key policy, not the storage console's green "encrypted" badge. That badge usually means storage-level encryption ([L03](./lessons/L03-encryption-at-rest.md)), which defends against media theft and nothing else. The real question — does anyone with app access see plaintext — is answered by *who holds Decrypt* in the key policy, so read that first.

**"We think a credential leaked."** Secret scanner to confirm and size it, secrets manager to revoke it *now*, KMS audit log if the leaked credential had key access — in that order. Revoke before you finish investigating; a compromised credential's secrecy is already gone.

**"Suspected data exfiltration."** KMS audit log first — the decrypt-volume timeline is your clearest window into what the attacker could actually read, because they came through the KMS to read it. Then classification/discovery scanning to find the plaintext copies (logs, mirrors, caches) the KMS never saw.

**"We need to rotate a key that wraps a lot of data."** Ciphertext/key-version inventory first — you cannot plan lazy vs eager rotation, or ever safely destroy the old key, until you can see which data sits under which generation. The inventory *is* the rotation plan.

## Setup that pays rent

The staff move here is a refusal: **the incident is not the time to add logging.** Everything below must be wired before the bad night, because during the bad night you cannot retroactively create evidence that wasn't being recorded.

- **Turn on KMS access logging and ship it somewhere the KMS's own compromise can't reach.** A decrypt ledger you started keeping *after* the breach tells you nothing about the breach. And baseline per-key decrypt volume now, so anomaly alerts have something to compare against.
- **Put the key version in every ciphertext's metadata from day one.** Retrofitting envelope headers onto data already at rest is its own migration project; do it before you have petabytes. This is the single cheapest thing that makes all future rotation survivable.
- **Wire the secret scanner into CI as a blocking gate, not a nightly report.** Catching the secret at the push costs a re-commit; catching it after it ships costs a rotation and a blast-radius investigation.
- **Establish data classification before you're mapping controls under audit pressure** ([L10](./lessons/L10-org-wide-data-protection-program.md)). You cannot apply "strong controls where warranted" if nothing is labeled by sensitivity — you'll either over-spend uniformly or, worse, miss the restricted data hiding in an "internal" store.
- **Rehearse the revoke.** Confirm — on a normal Tuesday — that revoking one credential or disabling one KMS key propagates the way you think it does. The first time you pull the lever should never be during a real compromise.
- **Instrument the sprawl paths, not just the primary store.** Logs, search mirrors, read replicas, and CDN caches are where decrypted plaintext quietly accumulates. Know where they are *before* a crypto-shred or erasure request forces you to prove no plaintext survives ([L07](./lessons/L07-key-rotation-and-lifecycle.md)).

## See also

- [Concepts](./concepts.md) — the ten-rung conceptual map these tools operate against.
- [Debugging at Staff Level](./debug.md) — when the instruments above disagree, or the system is failing and you have fifteen minutes.
- [Dictionary](./dictionary.md) — plain-English definitions for every term used here.
- `../secrets-management/_index.md` — the sibling discipline for credential lifecycle, where the secrets-manager and scanner tooling above goes deep.
