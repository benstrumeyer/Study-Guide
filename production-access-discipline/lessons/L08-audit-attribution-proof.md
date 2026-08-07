# Audit, Attribution, and Proving It

> If nobody can answer "who touched production at 03:00 and what did they run," you don't have an access layer — you have a door with no camera on it.

**Tier:** Advanced
**Lesson handle:** L08-audit-attribution-proof

## TL;DR

- Every earlier lesson in this guide was about *preventing* bad access. This lesson is about the layer underneath that: proving, after the fact, exactly who did what — because prevention fails sometimes, and when it does, the audit trail is the entire recovery story.
- The test question that should pass through your head for every access decision you make from now on: **"if this were the access used in this quarter's incident, could I answer who touched production at 03:00 and what they ran?"**
- There are three separable layers of proof, and most homegrown setups only have the weakest one: **who connected** (auth log), **what session they had** (recording/replay), **what commands they issued** (command-level audit). You want all three, not just the first.
- Logs that live only on the box they describe are not audit logs — they're a diary the intruder can burn. The defining property of a real audit trail is that it survives the compromise of the system it's watching.
- Enterprise/regulated tooling (Teleport, Boundary, Azure Bastion Premium, and several open-source options) solve this natively — session replay, command logs, and centralized storage bundled with the access broker itself. There is no single winner; the right pick depends on your stack, and this lesson surveys the field rather than picking one.
- Recording without review is theater. The other half of "audit" is a **periodic access review** that actually removes stale grants — not just a report that gets filed and ignored.
- At Ben's scale (one droplet, Tailscale, Cloudflare tunnel), this whole discipline reduces to two cron jobs and one recurring calendar event — cheap enough that there's no excuse to skip it.
- This is downstream of L04 (the access layer) and L06 (JIT/break-glass) — those control *who can get in*; this lesson is entirely about *what you can prove happened once they did*.

## Intuition

Think about the difference between a building with a keycard reader and a building with a keycard reader *plus* a security camera pointed at the door *plus* a logbook of what each visitor did once inside.

The keycard reader alone tells you a valid card was used at 03:14. It does not tell you if that card was stolen, if the person swiped it and immediately left, or if they walked straight to the server room and started pulling drives. It answers "was access granted," not "what happened."

Most engineers who've only ever run their own infrastructure have, at best, the keycard reader — an SSH auth log that says a key was accepted. That's identity-at-the-door. It is not proof of what happened inside. A regulated shop, an enterprise customer's security questionnaire, or a serious incident review is going to ask you for the camera footage and the logbook too — and if you don't have them, "trust me, I looked at the bash history before I rm -rf'd it" is not an answer anyone can act on.

The three layers map directly onto the building analogy:

| Building | Infrastructure |
|---|---|
| Keycard swipe record | Auth log — who authenticated, when, from where |
| Security camera footage | Session recording — a replayable record of the actual terminal/RDP session |
| Logbook of actions taken | Command-level audit — the specific commands/queries run, attributable to a name |

You need all three because they fail independently. A stolen keycard defeats the swipe record (it "correctly" shows an authorized entry). A camera with no logbook shows you a shape moving through frames but not *why*. A logbook with no camera can be edited by whoever's writing it in real time, from the very box you're trying to audit. The correct architecture makes the logbook **immutable and off-box**, so possessing the compromised system doesn't let you rewrite history.

## What's actually happening

### The three layers, precisely

**1. Attribution (who).** Every privileged connection needs to resolve to a named human, not a role, not a shared account. This was L03's job to establish (named accounts, SSO, MFA) — audit depends on it existing already. If your SSH `auth.log` shows `Accepted publickey for deploy`, that's a role, not a person, and your audit trail is broken before it starts. If it shows `Accepted publickey for ben`, and `ben`'s key is only ever used by Ben, you have attribution.

**2. Session recording (what it looked like).** A full terminal replay — every keystroke, every screen redraw — captured as the session happens, stored somewhere the session's own participant can't edit afterward. This is the security-camera layer. It matters because command logs alone miss things: a `vim` session that edits a config file interactively leaves no discrete "command" in a shell history, but a terminal replay shows exactly what was typed and what the screen showed. RDP/GUI access has no equivalent to shell history at all — session recording is the *only* audit mechanism that works there, which is why Azure Bastion's Premium tier exists specifically to record RDP and SSH sessions to Blob Storage.

**3. Command-level logging (what actually ran).** A structured, queryable record: this identity, at this timestamp, ran this exact command, against this host. This is what lets you answer "did anyone run `DROP TABLE` last night" with a `grep` instead of watching six hours of screen recording. Tools built for this (Teleport is the clean example) log commands as structured events across every protocol they broker — SSH, Kubernetes exec, database queries, web app requests — in one place, not scattered across per-host `auth.log` and `history` files with different formats and different retention.

None of these three replace each other. A serious auditor or enterprise security questionnaire will ask about all three separately, because each one closes a different gap the others leave open.

### Why "logs on the box" don't count as audit

This is the load-bearing idea for this lesson, and it's easy to miss if you've only ever run infrastructure you fully trust. If your only record of what happened on a server lives on that server — `/var/log/auth.log`, shell history, whatever — then the audit trail's integrity depends entirely on the integrity of the exact system you're trying to audit. Anyone who gets root can `history -c`, truncate the log, or just delete the file. The audit trail is only real if it can survive the very compromise it's meant to help you investigate.

That's the entire argument for shipping logs **off-box**, in near-real-time, to storage the compromised host has no write access to revoke. It doesn't need to be exotic — a `syslog` forward to another host you control, a lightweight log shipper writing to object storage, or (at company scale) a managed audit/SIEM sink. The property that matters is one-directional: the source can append, nothing on the source can delete what's already shipped.

This is also why "bolted-on session logging via a script wrapper on a bastion" was named as an anti-pattern back in L04 — a wrapper script that logs commands, sitting on the same box a compromised session controls, is not an audit trail; it's a note the intruder can also read and erase. The tools that solve this properly (Teleport, Boundary, Azure Bastion Premium) work because the recording happens at the proxy/broker — a separate control plane the session never gets root on — not on the target host itself.

### The test question, and why "03:00" is the right hour to pick

"Who touched production at 03:00 and what did they run" isn't a cute framing — it's a deliberately adversarial test case. 03:00 is chosen because it's the hour where the fewest humans are awake to remember anything, the hour an automated alert or a customer's angry email is most likely to be your only warning, and the hour where "I'll just ask around" completely fails as an investigation method. If your access regime can only answer this question when someone happens to remember what they did, it doesn't actually have an audit trail — it has a collective hope that nobody needs one.

Concretely, being able to answer it means: given a timestamp and (optionally) a hostname, you can produce — without asking a single human — the identity that connected, a replay or log of what the session did, and confirmation that the change matches something that was supposed to happen (a deploy, a ticket, an approved break-glass activation) or doesn't.

### What auditors, enterprise customers, and security questionnaires actually ask for

This is worth naming plainly because it's what turns "nice practice" into "contractually required":

- **SOC 2 / ISO 27001-style audits** ask for evidence of access reviews performed on a cadence (commonly quarterly), with evidence that stale access was actually removed, not just noted.
- **Enterprise security questionnaires** (the kind a prospective customer's security team sends before signing) routinely ask: "Do you log and record privileged access to production systems? Can you provide session logs for a specific time window? How long are logs retained? Are logs tamper-evident / stored separately from the systems they describe?" These are yes/no-with-evidence questions — "we could technically reconstruct it if we tried hard enough" is a no.
- **Incident postmortems** (internal or customer-facing) ask for a timeline of who had access and what they did during the incident window — this is the same 03:00 question, just retroactively urgent instead of proactively designed for.

None of these ask for a specific vendor. They ask whether the *capability* exists and is exercised. That's the target — not owning a particular product.

### The tooling landscape (surveyed, not ranked)

There is no single correct choice here — it depends on your stack, team size, and what you're already running. What follows is what each actually does for this specific job (recording + command audit), not a general feature comparison:

- **Teleport** — the most complete single-vendor answer for this lesson specifically. Because it brokers SSH, Kubernetes, databases, and web apps through one identity-aware proxy, it produces unified session recording (terminal replay) and command-level audit logs across all of those protocols in one place, rather than one log format per system. If you're trying to answer the 03:00 question across a heterogeneous stack, this is the shape of tool built to make that a single query instead of a multi-system reconstruction.
- **Azure Bastion (Premium SKU)** — if you're already on Azure, this is the native answer: RDP and SSH session recording built into the Bastion service itself, landing in a storage account. Notable because it's the platform vendor explicitly choosing to add session recording *to* the bastion pattern rather than replace it — a reasonable choice if you're not ready to adopt a separate identity-proxy product, though it does mean paying for the storage.
- **HashiCorp Boundary** — session brokering with audit events, typically paired with Vault issuing short-lived, dynamic credentials. The audit story here leans more on "there's nothing long-lived to leak in the first place" than on rich session replay — less turnkey terminal replay than Teleport, but a strong story for the "what credentials existed" half of the audit question.
- **AWS Systems Manager Session Manager** — passwordless, agent-based access to EC2 with no open inbound ports, integrated with CloudTrail for who-connected-when. Worth naming honestly: how deep its command-level/session-replay logging goes wasn't independently confirmed for this lesson against AWS's own docs, so treat "does it fully answer the command-level half" as something to verify against your specific compliance need rather than assume.
- **Cloudflare Access / WARP** — strong on the connection-authorization side (who's allowed to reach what) with logging of access decisions; not primarily built as a session-recording/replay tool the way Teleport or Azure Bastion Premium are.
- **Open-source PAM options with session recording** — **Apache Guacamole**, **JumpServer**, **Pomerium**, **Warpgate**, **Bastillion** all exist in this space and record sessions to varying degrees. Naming them isn't an endorsement of any one — it's evidence that "session recording for privileged access" is a well-established, multiply-solved problem, not a niche ask, and that evaluating for your own stack (not defaulting to whatever's most marketed) is the right posture.

The honest summary: pick based on what you're already running (Azure shop → Azure Bastion Premium is nearly free to adopt; heterogeneous stack with SSH+K8s+DB → Teleport's unification is worth the migration; already all-in on Vault → Boundary is the natural pairing). Don't let vendor comparison become the excuse for shipping nothing.

## The workflow (copy this)

This is the droplet-scale version — no Teleport, no enterprise budget, just the same three layers built from what's already on the box.

**1. Confirm attribution is already real (prerequisite from L03).**

```bash
# On the droplet — confirm sudo actions resolve to a name, not "root"
sudo grep "sudo:" /var/log/auth.log | tail -5
# Expect lines like: sudo: ben : TTY=pts/0 ; PWD=/home/ben ; USER=root ; COMMAND=/usr/bin/systemctl restart nginx
```

If this shows a shared account instead of individual names, stop here and go fix that (L03) before building audit tooling on top of it — recording a session accurately attributed to "admin" doesn't answer "who."

**2. Ship auth and sudo logs off-box, continuously.**

The minimum viable version is `rsyslog` forwarding to a second host you control (a cheap secondary droplet, or even a home machine that's reliably up) — the property you need is "not the same box," not "expensive service."

```bash
# On the droplet (source): forward auth-related logs to a remote syslog collector
# /etc/rsyslog.d/60-remote-audit.conf
auth,authpriv.*   @@your-collector-host:514
# @@ = TCP (reliable delivery); a single @ is UDP (fire-and-forget, don't use for audit)
```

```bash
# Restart rsyslog to pick up the new forwarding rule
sudo systemctl restart rsyslog
```

```bash
# On the collector host: confirm it's actually receiving lines
sudo tail -f /var/log/remote/auth.log
```

Verify the forward survives a reboot and that a manually-triggered `sudo` on the droplet shows up on the collector within seconds — that round-trip is your proof the shipping works, not just that the config parses.

**3. Alert on interactive login, not just log it.**

A log entry nobody reads until an incident is a diary; an alert that fires the moment someone logs in is closer to the "07:00" version of the 03:00 test — you find out *when it happens*, not three weeks later during a review.

```bash
# Minimal PAM hook: on every successful SSH login, push a notification
# /etc/pam.d/sshd — add near the end
session optional pam_exec.so /usr/local/bin/notify-login.sh
```

```bash
#!/bin/bash
# /usr/local/bin/notify-login.sh
# Fires on every interactive login; sends via a webhook/ntfy-style HTTPS push.
# (See feedback_no_smtp note: don't rely on outbound SMTP for this — use HTTPS.)
curl -s -d "Login: ${PAM_USER} from ${PAM_RHOST} at $(date)" \
  https://ntfy.sh/your-private-topic > /dev/null
```

This is the same pattern L06 used for break-glass alerting — reused here because "any interactive login to prod is notable enough to page for" is a defensible policy on a one-engineer droplet, where interactive logins should already be rare precisely because L09's discipline (deploy through pipelines, not hands) is working.

**4. Record the session itself, not just the fact of connecting.**

`script` is the low-tech, always-available terminal-replay tool — not as good as a purpose-built proxy's recording, but genuinely better than nothing, and a fair stand-in for understanding what session recording buys you before adopting a real tool.

```bash
# Wrap interactive shells in a typescript recording, timestamped, shipped off-box after
script -f -q /var/log/session-recordings/$(date +%Y%m%d-%H%M%S)-$(whoami).typescript
```

At real scale this step is what Teleport/Boundary/Azure Bastion Premium do natively and correctly (captured at the proxy, not by a script the session could tamper with) — the `script` version here is a single-engineer approximation, not a production-grade replacement, and the pitfall section below calls that out directly.

**5. Run a quarterly access review that removes things.**

```bash
# Who currently has SSH access to this box?
sudo cat /etc/passwd | grep -E "/bin/(bash|sh)$"
sudo find /home -name "authorized_keys" -exec echo {} \; -exec cat {} \;
```

```bash
# Cross-check: any long-lived cloud credentials still active? (from L05's audit)
# List DigitalOcean personal access tokens, Cloudflare API tokens, etc. still valid
```

Put a recurring calendar entry on this — quarterly, named plainly ("access review: remove what's unused") — and treat "nothing to remove" as a valid, boring outcome, not a sign the review was pointless. The failure mode isn't skipping the review once; it's the review becoming a rubber stamp that never actually revokes anything.

## Produce the artifact

Build a one-page **audit trail map** for your own systems — the artifact is deliberately small enough to keep current. For each system you can reach (droplet, cloud console, database), fill in:

```
System: ___________________
1. Attribution: does access resolve to a named human? (Y/N, how)
2. Auth log location: ___________________  Shipped off-box? (Y/N, where)
3. Session recording: exists? (Y/N, mechanism)  Off-box? (Y/N)
4. Command-level log: exists? (Y/N, mechanism)  Queryable? (Y/N, how)
5. Alerting on interactive access: (Y/N, mechanism)
6. Last access review date: ___________  Anything removed last time? (Y/N)
```

Fill this in honestly for the droplet, the DigitalOcean/Cloudflare/Tailscale consoles, and any database — you'll likely find gaps in rows 3-4 (session/command logging is almost always the thinnest row for a single-engineer setup) and that's the accurate, useful outcome: it tells you exactly which of the workflow steps above to do first.

```mermaid
flowchart LR
    A[Human connects] --> B[Auth log: WHO]
    B --> C[Session recording: WHAT IT LOOKED LIKE]
    C --> D[Command log: WHAT RAN]
    B & C & D --> E[(Shipped off-box,\nimmutable)]
    E --> F{03:00 test:\ncan you answer\nwho + what?}
    F -->|yes| G[Audit trail is real]
    F -->|no| H[It's a diary,\nnot an audit trail]
```
*The three layers only count as an audit trail once they've left the box they describe.*

## Pitfalls

**Logging on the box you're trying to audit.** The tell: your only evidence of a 03:00 incident is a file that lived on the exact server someone might have compromised. If the log's survival depends on the attacker not thinking to delete it, it isn't audit infrastructure — it's luck.

**Recording without ever reviewing.** The tell: you can point to terabytes of session recordings nobody has ever watched, and a quarterly access review that hasn't actually removed anyone in over a year. Recording that exists purely to say "we record" is compliance theater — the value is in being able to *use* it, which means someone occasionally has to.

**Treating `script` (or equivalent shell-side wrappers) as equivalent to a proxy-based recorder.** The tell: your "session recording" can be disabled or wiped by the same session it's supposed to be recording, because it runs with the same privileges as the thing it watches. This is fine as a stopgap on a one-person droplet where you trust yourself; it is explicitly not the same guarantee as recording at the broker/proxy layer, and saying otherwise to an auditor or customer would be a real gap.

**Confusing "we have logs" with "we can answer the question in minutes."** The tell: producing an answer to "who touched X at 03:00" requires you to manually correlate three different log formats across two different hosts by hand. If the honest answer takes a day of grepping, you don't have a working audit trail during an actual incident — you have raw material for one, assembled too late to matter.

**Access reviews that only add, never subtract.** The tell: the review meeting happens, gets minuted, and the list of people with standing access is the same size or bigger every quarter. A review that never removes anything isn't reviewing — it's ratifying.

**Alerting fatigue from over-broad triggers.** The tell: every login pages you, including your own routine ones, so you've muted the channel. If legitimate access is genuinely rare (because L09's discipline is working), alerting on all of it should be sustainable; if it's paging constantly, that's a signal your standing-access reduction isn't actually done yet, not a reason to mute the alert.

## Common misconception

> "We have logs, so we're covered."

Having log *files* is not the same as having an audit *trail*. A trail requires the three separable layers (attribution, session record, command record), off-box durability that survives the compromise of the system described, and — critically — a review process that actually acts on what's found. A pile of `auth.log` files nobody ships anywhere and nobody reviews answers "do logs exist" with yes and "can you prove who touched prod at 03:00" with no.

> "Session recording is only for compliance theater — real engineers don't need to be watched."

This framing mistakes the audience. Recording isn't primarily there to catch a malicious insider (though it can); it's there so that six weeks from now, when something in production breaks and nobody remembers exactly what they changed, there's a factual record instead of a reconstructed guess. It protects the honest engineer's memory as much as it deters the dishonest one.

## Check yourself

<details><summary>Q1: Your droplet's `auth.log` shows a successful SSH login at 03:14 last night. What two additional pieces of evidence would you want before concluding what happened, and why isn't the auth log entry alone enough?</summary>

You'd want the session recording (what the terminal actually showed/did during that connection) and the command-level log (the specific commands executed). The auth log alone only proves a valid credential was used to connect — it says nothing about what was done afterward, and if the credential was stolen, the auth log will look identical to a legitimate login.
</details>

<details><summary>Q2: Why does a log file living only on the server it describes fail as an audit trail, even if it accurately recorded everything up to the moment of compromise?</summary>

Because whoever gains root on that server can also edit or delete the log — the audit trail's integrity would depend entirely on the integrity of the system under investigation. A real audit trail has to be shipped somewhere the compromised host has no delete/write access to revoke, so it survives the exact event it's meant to help investigate.
</details>

<details><summary>Q3: Name the three distinct layers of proof this lesson describes, and give one concrete example of something each layer catches that the other two would miss.</summary>

Attribution/auth log (who connected) — catches a login from an unexpected time/location even if nothing else went wrong yet. Session recording (what it looked like) — catches an interactive `vim`/GUI edit that leaves no discrete shell command behind. Command-level logging (what specifically ran) — lets you search across many sessions for a specific dangerous command (e.g., a particular `DROP TABLE`) without watching hours of replay.
</details>

<details><summary>Q4: Why is "03:00" specifically chosen as the test-question hour, rather than just "can you audit access"?</summary>

It's the hour where human memory is least available (nobody's awake to just ask), where an automated alert is likeliest to be the only warning, and where "ask around" completely fails as an investigative method — forcing the test to actually depend on tooling rather than on someone happening to recall what they did.
</details>

<details><summary>Q5: What's the difference between a quarterly access review that's "compliance theater" and one that's doing real work — and what's the one behavior that separates them?</summary>

Theater is a review that gets scheduled, minuted, and filed but the list of who has standing access never actually shrinks. Real review work means it results in access being *removed* — stale grants revoked, not just noted. The separating behavior is whether anything was actually taken away last time, not whether the meeting happened.
</details>

<details><summary>Q6: Your homegrown `script`-based session recording on the droplet is running as the same user as the session it's recording. What guarantee does this setup lack that a proxy-based recorder (Teleport, Azure Bastion Premium) provides?</summary>

The recording isn't tamper-resistant against the session it's recording — a user with shell access to that session can disable, corrupt, or delete the recording, because it runs with the same privileges as what it's watching. A proxy-based recorder captures the session at a separate control plane the session never gets privileged access to, so the recording survives even a fully compromised target host.
</details>

## Terms used

- Session recording / terminal replay — [../dictionary.md](../dictionary.md)
- Command-level audit log — [../dictionary.md](../dictionary.md)
- Off-box / immutable audit trail — [../dictionary.md](../dictionary.md)
- Attribution — [../dictionary.md](../dictionary.md)
- Break-glass access — [../dictionary.md](../dictionary.md)
- Just-in-time (JIT) access — [../dictionary.md](../dictionary.md)
- Access review — [../dictionary.md](../dictionary.md)
- Identity-aware proxy — [../dictionary.md](../dictionary.md)

## Going deeper

- [L03-identity-before-access.md](./L03-identity-before-access.md) — attribution has to exist before audit means anything.
- [L04-the-access-layer.md](./L04-the-access-layer.md) — the proxies (Teleport, Boundary, Azure Bastion) surveyed here for recording are the same tools introduced there for brokering the connection itself.
- [L06-jit-and-break-glass.md](./L06-jit-and-break-glass.md) — the alerting pattern reused in this lesson's step 3 comes directly from break-glass alerting.
- [L09-operating-without-standing-access.md](./L09-operating-without-standing-access.md) — if interactive access is rare because deploys run through pipelines, alerting on every login stays sustainable instead of noisy.
- [L10-designing-the-regime.md](./L10-designing-the-regime.md) — where recording and review sit in the overall migration sequence.
- [../../incident-response/_index.md](../../incident-response/_index.md) — the 03:00 test question is exactly what an incident postmortem asks of your access layer.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — storing the credentials this lesson assumes exist; not the same problem as proving who used them.
- [../../defense-in-depth/_index.md](../../defense-in-depth/_index.md) — audit trails are one layer in the broader layered-defense picture.
