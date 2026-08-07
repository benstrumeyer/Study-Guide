# Short-Lived Everything

> The target answer to "who has standing access to production right now?" is nobody — access exists only for the minutes someone is actually using it, then it evaporates on its own.

**Tier:** Intermediate
**Lesson handle:** production-access-discipline/lessons/L05-short-lived-everything.md

## TL;DR

- A static credential — an SSH key in `authorized_keys`, an AWS access key in `~/.aws/credentials`, a database password in an env var — is a secret that is true forever until someone remembers to make it false. That is the whole problem.
- The fix is not "better secrets," it's **ephemerality**: credentials that expire on their own, on a timer, without anyone having to act.
- SSH certificate authorities replace "distribute a public key to every server" with "sign a cert that's valid for an hour," so revocation is just "stop signing," not "log into every box and edit a file."
- Cloud IAM has the same pattern: instead of a long-lived access key sitting on a laptop, a human assumes a role for a session and the credentials that come back expire in under a day, often under an hour.
- Databases follow suit: instead of one shared password everyone knows, a broker (Vault, IAM auth, a proxy) hands out a credential minted for this connection, gone in minutes.
- Static long-lived cloud keys are now treated as a **compliance liability**, not just a risk — auditors will ask you to name every one and justify why it isn't short-lived.
- `authorized_keys` isn't wrong at 3 people. It silently becomes wrong somewhere between 15 and 20, because nobody can tell you the current, accurate list of who's in every file on every box.
- This lesson is about the credential itself expiring — it's the sibling of [L04](./L04-the-access-layer.md) (the path a session takes) and [L06](./L06-jit-and-break-glass.md) (whether the privilege is even active before someone asks for it).

## Intuition

Think about a hotel keycard versus a house key.

A house key is a static credential. You cut it once, it works forever, and the only way to revoke it is to change the lock — which means telling everyone who legitimately has a copy to come get a new one. If a key goes missing (an ex-roommate, a dog walker who quit, a contractor from three years ago), your actual security posture depends entirely on your memory of who has copies. Nobody keeps that list. That's `authorized_keys` on a growing team, and that's a static cloud access key sitting in a `.env` file.

A hotel keycard is a short-lived credential. It's minted at checkin, valid until checkout, and encoded with exactly this room. If you lose it, the front desk cuts a new one and the old one instantly stops working — no locksmith, no re-keying the door, no phone tree to every past guest. The card doesn't need to be *trusted forever*; it just needs to work for the next 47 hours. When those 47 hours are up, it's already garbage whether anyone deactivates it or not.

Short-lived-everything means treating every credential in your production path — SSH access, cloud role assumption, database logins, API tokens — like a keycard, not a house key. The security property you're buying isn't "a stronger key." It's "a key that turns itself back into nothing before anyone has to remember to revoke it."

## What's actually happening

### Why static keys are the worst-managed credential class

An SSH public key in `authorized_keys`, once placed, has no built-in expiry, no built-in usage record beyond what the OS logs separately, and no central place that lists every server it's been placed on. The same is true of an AWS access key ID/secret pair: once issued, it's valid until someone explicitly deletes it in the IAM console, and AWS itself won't nag you (though it will show "last used" if you go looking). Both are **bearer credentials** — whoever holds the bytes has the access, full stop, with no built-in check for "is this still someone who should have it."

This is why long-lived keys are described as "the most widely used and least managed credential in infrastructure." It isn't a controversial claim; it falls straight out of the mechanism. A credential with no expiry needs an external process — a human, a script, a policy — to ever go check whether it should still exist. Most orgs (and most solo engineers) don't have that process, so the actual state of "who currently has access" silently drifts away from the intended state of "who should have access" the moment the first person leaves, rotates laptops, or stops needing a permission they were granted for one task two years ago.

### Why `authorized_keys` stops scaling

At 3-5 people, `authorized_keys` works because you *are* the audit trail — you remember who has keys on which boxes, because you put them there yourself. The failure mode isn't a technology limit, it's a memory limit. Once you cross somewhere around 15-20 people (or, for a solo engineer, once you have contractors, a business partner, or CI systems needing access), a few things become true simultaneously:

- Keys exist on multiple boxes, added at different times, by different people, and no single file lists them all.
- Revoking someone means finding every box their key touches and editing every file — a task that's easy to get partially wrong.
- There's no signal that ties "this connection happened" back to "this named person," beyond whatever the key's comment field says (which nothing enforces).

The SSH **certificate authority** model removes the distribution problem entirely. Instead of copying public keys around, you configure each server once to trust a CA:

```bash
# on each server, once, in sshd_config
TrustedUserCAKeys /etc/ssh/ca.pub
```

From then on, a server doesn't need *your* key placed on it in advance — it just needs to trust certs signed by the CA. A user authenticates to the CA (via SSO, typically), the CA signs a short-lived certificate — commonly valid for something in the range of 15 minutes to 8 hours — and that cert is what gets used to connect:

```bash
# request a cert, valid 1 hour, for principal "ben"
step ssh certificate ben@example.com id_ecdsa --not-after 1h
ssh -i id_ecdsa ben@prod-host
```

Revocation becomes "stop signing certs for this person" (at the CA, one place) instead of "find and edit every server." Offboarding becomes a non-event: the cert that person was using expires on its own within the hour regardless of whether anyone remembers to do anything. This is the same mechanism as the hotel keycard — the credential is self-limiting, so "did someone revoke it" stops being the load-bearing question.

### Why long-lived cloud keys graduated from "risk" to "compliance liability"

An IAM user's static access key pair behaves exactly like an SSH key sitting in `authorized_keys`: no expiry, portable, works from anywhere, and its existence outlives whatever task it was created for. The difference at cloud scale is blast radius — a leaked static AWS key can often reach billing, every resource in the account, and (if it has the right policy) the ability to create *more* long-lived keys for itself.

The industry answer, and what auditors and security questionnaires now explicitly ask for, is **session-bound role assumption**: instead of a static key, a human authenticates via SSO (AWS IAM Identity Center, Azure Entra) and *assumes a role* for a session. What comes back is a temporary credential set — access key, secret key, and session token — that expires on its own, typically well under 24 hours:

```bash
# federated login via IAM Identity Center, then:
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/prod-deployer \
  --role-session-name ben-deploy-2026-08-05 \
  --duration-seconds 3600
# returns AccessKeyId / SecretAccessKey / SessionToken, dead in 1 hour
```

Nothing from that call is worth stealing next week — it's already expired. That's the entire point, and it's why "do you use long-lived IAM access keys anywhere?" is now a direct line item on security questionnaires and audits: a "yes" isn't a yellow flag, it's a finding. The expected answer in 2026 is "we don't have any, and here's the CloudTrail alert that fires if one ever gets created."

### Dynamic database credentials

The same logic extends to databases, and it's the one most engineers skip because "it's just a password in an env var" feels harmless compared to cloud IAM. It isn't structurally different: a database password that never expires is a static bearer credential exactly like an SSH key, and if it's sitting in a `.env` file on a laptop, that laptop is now a single point of failure for the entire dataset.

The mechanism that fixes this is a **credential broker** sitting between the human and the database — HashiCorp Vault's database secrets engine is the reference implementation, but cloud-native IAM database authentication (where supported) does the same job. Instead of a password that's true forever, the broker mints a database user *on request*, scoped to a short TTL:

```bash
# ask Vault for a database credential, valid 1 hour
vault read database/creds/readonly-role
# Vault creates a new DB user on the fly, returns its credentials,
# and drops that user automatically when the lease expires
```

Nobody has "the" production database password, because there isn't one — there's a broker that will hand out a fresh, disposable one to anyone who's allowed to ask, and the ask itself is logged. Token TTLs on API access follow an identical shape: a short-lived bearer token instead of an API key that's valid until manually revoked.

### The unifying pattern

Every one of these — SSH certs, cloud session credentials, dynamic DB creds, short TTL tokens — is the same trade: give up the convenience of "grab it once, use it forever" in exchange for "the credential expiring is not a task anyone has to remember to do." Static credentials require a human (or a diligent process) to actively revoke them; short-lived credentials require a human to actively *renew* them, and if nobody does, the default outcome is safe (nothing) instead of dangerous (still valid).

```mermaid
flowchart LR
    subgraph Static["Static credential model"]
        A1[Key/password issued] --> A2[Valid forever]
        A2 --> A3{Someone remembers<br/>to revoke?}
        A3 -->|Yes, eventually| A4[Revoked]
        A3 -->|No — the common case| A5[Still valid, years later]
    end
    subgraph Ephemeral["Short-lived credential model"]
        B1[Cert/session/lease issued] --> B2[Valid for a bounded window]
        B2 --> B3[Expires on its own]
        B3 --> B4[Default outcome is safe,<br/>no human action required]
    end
```
*Caption: the whole argument for short-lived credentials in one picture — static requires someone to remember; ephemeral requires nothing.*

## The workflow (copy this)

A concrete migration path, in the order to actually do it — each step leaves you in a working state, so you can stop after any of them and still be better off than before:

1. **Inventory every long-lived credential you currently hold.** SSH keys with access to any server, cloud IAM access keys, database passwords, personal access tokens (GitHub, npm, etc.), API keys in `.env` files. Write it down — this list *is* the attack surface for this lesson.
2. **For SSH: stand up a CA (or adopt one you already have access to).**
   ```bash
   # generate a CA keypair (do this once, store the private half somewhere real,
   # e.g. a password manager or a secrets vault — not on the box you're securing)
   ssh-keygen -f ssh_ca -C "prod-ca"

   # on every server that should trust it
   sudo cp ssh_ca.pub /etc/ssh/ca.pub
   echo "TrustedUserCAKeys /etc/ssh/ca.pub" | sudo tee -a /etc/ssh/sshd_config
   sudo systemctl reload sshd
   ```
3. **Issue yourself a short-lived cert instead of using a static key, and connect with it.**
   ```bash
   ssh-keygen -s ssh_ca -I ben -n ben -V +8h -z 1 id_ecdsa.pub
   ssh -i id_ecdsa ben@your-droplet
   ```
4. **Once certs work, remove your static public key from `authorized_keys` on that box.** This is the step that actually changes your risk — until you delete the old key, the cert is additive, not a replacement.
5. **For cloud: stop using IAM access keys for human login.** Set up SSO-based federation (IAM Identity Center, or Entra for Azure) and confirm you can `assume-role` into a session. Then delete the static access keys tied to your human identity — keep only what genuinely can't do role assumption (see the break-glass exception in [L06](./L06-jit-and-break-glass.md)).
6. **For any database you can reach directly: find or stand up a broker.** Even a lightweight version — a script that creates a scoped Postgres role with an expiry and drops it after — beats a shared password that's typed into every teammate's `.pgpass`.
7. **Set a calendar reminder to re-run the inventory in step 1 quarterly.** Short-lived-everything isn't a one-time migration; new static credentials get created by default unless you keep checking.

## Produce the artifact

Build a **credential inventory + expiry audit** for your own systems — a single markdown or spreadsheet table, one row per credential you currently hold that reaches something production-shaped:

| Credential | What it reaches | Type today | TTL today | Target TTL | Migration step |
|---|---|---|---|---|---|
| SSH key `id_ed25519` | droplet root/deploy user | static key in `authorized_keys` | forever | 8h cert | stand up CA (step 2 above) |
| AWS IAM user `ben-cli` | full account | static access key | forever | 1h session | switch to Identity Center SSO |
| Postgres `app_user` password | production DB | static password in `.env` | forever | 15m lease | stand up Vault or scoped role script |
| Cloudflare API token | DNS/tunnel config | long-lived token | forever (no expiry set) | 90-day rotation minimum, prefer scoped session token | set token TTL, scope to single zone |

The point of the artifact isn't the table — it's that filling it out forces you to name every long-lived credential you hold, which is usually more than you expect, and gives you a concrete "target TTL" column that turns "someday I should fix this" into a specific, trackable migration item per row.

## Pitfalls

- **Treating rotation as equivalent to expiry.** Rotating a static key every 90 days is better than never, but it's still a credential that's valid for 90 days if nobody rotates it on schedule — which someone eventually won't. The tell: your "security control" is a recurring calendar reminder for a human, not a mechanism that fails safe on its own.
- **Building the CA/broker and then leaving the old static credential in place "just in case."** The security benefit only lands when the static path is actually deleted. The tell: you can still `ssh` in with the old key, or the old IAM access key still shows up in the console.
- **Setting TTLs so long they're static in practice.** A cert valid for 90 days is not meaningfully different from a static key for most purposes. The tell: nobody has ever had to re-request a credential mid-task because it expired — if it's never inconvenient, it's not actually short.
- **Forgetting service accounts and CI systems.** A CI pipeline with a hardcoded, never-rotated deploy key is exactly the same liability as a human's static key, and it's easy to exempt "because it's automation" — automation is exactly where a leaked credential sits quietly the longest, since nobody's watching it fail to work.
- **Standing up the broker but keeping the shared password around as a "fallback."** A fallback that's a static shared secret is the single point of failure the whole exercise was meant to remove. The tell: there's a password in a shared document "in case Vault is down."
- **Confusing short-lived with anonymous.** A short-lived cert or session credential still needs to be tied to a named identity at issuance time — ephemerality doesn't replace attribution, it just bounds how long the attributed access lasts. See [L03](./L03-identity-before-access.md) for the identity half of this.

## Common misconception

> "Short-lived credentials are only a big-company problem — on my own droplet, I'm the only one with the key, so there's nothing to revoke."

The count of *people* isn't the risk this defends against — the risk is that the credential itself is a standing liability regardless of headcount. If your laptop is compromised, or the key file leaks in a backup, or you lose the laptop, a static key on your droplet is valid forever until you manually go delete it from `authorized_keys` — and "manually go delete it" depends on you noticing and remembering, under stress, during an incident. A short-lived cert that would've expired in 8 hours anyway shrinks that whole failure mode to "worst case, it's good until this afternoon" without you having to do anything in the moment. Scale doesn't create the need for expiry; scale just makes the *absence* of expiry more likely to go unnoticed.

> "Rotating my AWS keys every quarter is basically the same as short-lived credentials."

Rotation and expiry solve different failure modes. Rotation limits how long a leaked static key stays useful *if you're diligent about rotating on schedule* — but between rotations, it's exactly as static and exactly as unrevoked-by-default as a key that never rotates. Expiry means the credential is useless on its own after a bounded window whether or not anyone does anything. A rotated-quarterly key that leaks on day one is live for up to three months; a session credential that leaks is live for the remainder of its TTL, typically under a day.

## Check yourself

<details>
<summary>Why does a bearer credential with no expiry require an external process to ever get revoked, while a short-lived one doesn't?</summary>
Because a static credential's validity has no built-in check against "should this still work" — it stays valid purely by existing, so removing it requires someone to actively act. A short-lived credential's validity is time-boxed at issuance, so it becomes invalid by default; no human action is required for the safe outcome to occur.
</details>

<details>
<summary>What specifically breaks about `authorized_keys` once a team crosses roughly 15-20 people, given that the file itself works exactly the same at any size?</summary>
The file mechanism doesn't change — what breaks is the human ability to maintain an accurate mental model of who has keys on which boxes. Keys accumulate across multiple servers added at different times by different people, with no single source of truth, so revoking someone correctly requires finding and editing every file they might be in, and nobody can confidently say they got them all.
</details>

<details>
<summary>Why is an SSH CA's revocation model ("stop signing new certs") strictly simpler than the authorized_keys model ("go edit every server")?</summary>
Because trust in the CA model lives in one place — the CA's signing decision — rather than being distributed as copies across every server. Revoking access means the CA declines to issue new certificates to that identity; existing certs already out in the world simply expire on their own shortly after, with no need to touch any server individually.
</details>

<details>
<summary>Why did long-lived cloud IAM access keys move from "a risk to manage" to "a compliance liability" specifically?</summary>
Because the mechanism is identical to any other static bearer credential — no expiry, no built-in usage check — but the blast radius is an entire cloud account rather than one server, and auditors/security questionnaires can directly and cheaply test for the presence of one ("do you have any IAM users with active access keys?"). A yes answer is now treated as a finding to remediate, not a risk to accept.
</details>

<details>
<summary>What does a database credential broker (like Vault's database secrets engine) actually change about the database itself, not just about who holds the password?</summary>
It changes the database from having one long-lived shared credential everyone uses into having credentials minted per-request, scoped to a role, with a lease that expires — the broker actually creates and later drops the underlying database user, so "the password" isn't a fixed secret anyone can leak in a way that stays useful past the lease window.
</details>

<details>
<summary>Why is setting a very long TTL (say, 90 days) on a "short-lived" certificate functionally similar to using a static key?</summary>
The security property short-lived credentials buy is that the safe outcome (expiry) happens without human action within a window short enough to matter for real threats. A 90-day TTL is long enough that, for most practical incident timelines, the credential behaves exactly like a static one that simply hasn't been revoked yet — the mechanism is technically ephemeral, but the practical exposure window is indistinguishable from static.
</details>

## Terms used

- SSH certificate authority — see [../dictionary.md](../dictionary.md)
- authorized_keys — see [../dictionary.md](../dictionary.md)
- role assumption — see [../dictionary.md](../dictionary.md)
- TTL (time-to-live) — see [../dictionary.md](../dictionary.md)
- credential broker — see [../dictionary.md](../dictionary.md)
- bearer credential — see [../dictionary.md](../dictionary.md)
- dynamic secrets — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L04-the-access-layer.md](./L04-the-access-layer.md) — the session path a short-lived credential travels through; this lesson is about the credential itself, that one is about the route.
- [L06-jit-and-break-glass.md](./L06-jit-and-break-glass.md) — the next rung: making the *privilege* itself inactive by default, not just the credential short-lived.
- [L03-identity-before-access.md](./L03-identity-before-access.md) — why every short-lived credential still has to trace back to a named human at issuance.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — where and how secrets are stored at rest; this lesson assumes storage is solved and focuses on lifespan instead.
- [../../pki-certificate-management/_index.md](../../pki-certificate-management/_index.md) — the general certificate lifecycle mechanics underlying the SSH CA pattern here.
- [../../aws/_index.md](../../aws/_index.md) and [../../azure/_index.md](../../azure/_index.md) — cloud-specific IAM/Entra mechanics for session-bound role assumption.
