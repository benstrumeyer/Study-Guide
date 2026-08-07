# Debug: Production Access Discipline

This is the playbook for two distinct situations that both live in this guide's blind spot: **the access
regime itself is broken** (you designed a lock and now it's locking you out), and **the access regime is
suddenly the story of an incident** — the thing nobody budgeted time for that a senior engineer asks about
at 3am. The source teaching's line applies directly here: network- and access-level security "is sometimes
forgotten about, and becomes expected knowledge during incident." This file is what to do the night it
becomes expected knowledge.

Cross-links for the adjacent failure modes this file does *not* cover: secret rotation mechanics live in
[../secrets-management/_index.md](../secrets-management/_index.md), what counts as a valid environment
lives in [../environments/_index.md](../environments/_index.md), the general "how do I change production
safely" loop lives in [../processes/safe-change/_index.md](../processes/safe-change/_index.md), and the
general incident response process (comms, severity, postmortems) lives in
[../incident-response/_index.md](../incident-response/_index.md) — this file is narrower: it's about the
moment access itself is the obstacle or the audit target.

## Failure taxonomy

Each failure below has a **signature** — the specific way it presents, so you can pattern-match instead of
guessing.

### Locked out of your own system
**Signature:** you close inbound SSH, roll out the identity-aware path, and then the day you actually need
emergency access, the new path itself is what's down — the proxy's dead, the tailnet won't come up, DNS for
the tunnel hostname isn't resolving. You have exactly the access you designed and no more, which was the
point, and now it's a problem.
This is the predictable cost of "lock and key around the access layer" — you've concentrated risk into one
seam. It's not a reason not to build the seam. It's a reason the seam needs a second, independently-failing
way in (see break-glass below).

### Expired short-lived credential mid-incident
**Signature:** you SSO'd in, requested a cert or JIT role activation, started debugging a live outage, and
30-90 minutes in your session just ends. You're mid-command, the incident is still open, and now you're
re-authenticating through the exact flow that's supposed to take under a minute but suddenly feels like an
obstacle course because you're stressed and typing wrong.
Short TTLs are correct policy (see [./lessons/L05-short-lived-everything.md](./lessons/L05-short-lived-everything.md)).
The failure isn't the TTL, it's that nobody built an easy re-up path for the "I am still actively working"
case — which is exactly the gap JIT tooling should close (see
[./lessons/L06-jit-and-break-glass.md](./lessons/L06-jit-and-break-glass.md)).

### Break-glass that nobody tested
**Signature:** the outage is bad enough that someone reaches for the break-glass account, and it turns out
the password was rotated eight months ago and never written down anywhere reachable, or the account was
swept up in a "clean up old IAM users" pass because nobody remembered what it was for.
Break-glass that isn't exercised is documentation, not access. If you've never actually logged in with it,
you don't have it.

### Bastion down
**Signature:** every path to production goes through one jump host, and that jump host is unreachable —
patch that didn't come back up clean, disk full, the VM itself got terminated by an over-eager cleanup
script. There is no privileged path left because there was only ever one.
This is the "permanent tax" of the classic bastion pattern made concrete: it's a single point of failure
for the *ability to operate*, not just a security control. See
[./lessons/L04-the-access-layer.md](./lessons/L04-the-access-layer.md) for why identity-aware proxies
reduce but don't eliminate this — they still have an availability story you have to actually check.

### MFA device lost
**Signature:** the on-call engineer's phone is dead, lost, or the authenticator app's TOTP seed lived on a
device that just got wiped. SSO won't complete. Every downstream JIT and short-lived-cred flow is gated on
that SSO login, so the person who's supposed to fix the incident can't authenticate at all.
The identity layer is a dependency of everything above it — see
[./lessons/L03-identity-before-access.md](./lessons/L03-identity-before-access.md). MFA recovery needs its
own tested, out-of-band procedure, not "call IT and hope."

### SSO outage blocking all access
**Signature:** the identity provider itself — Okta, Entra, whatever — is down or degraded. Every access
path that correctly requires SSO (which is most of them, on purpose) is now unreachable, including the
paths you'd use to investigate why the identity provider is down.
This is the sharpest version of "the access layer is a single seam" — when that seam's dependency fails,
everything downstream fails with it. Break-glass exists specifically for this case: independently
credentialed, no SSO dependency (see [./lessons/L06-jit-and-break-glass.md](./lessons/L06-jit-and-break-glass.md)).

### A service account with standing prod access nobody remembers
**Signature:** an access review turns up a service principal, API key, or CI credential with broad,
long-lived production permissions, and nobody on the current team can say what created it, what still uses
it, or whether it's safe to revoke. Revoking it might break a nightly job; leaving it is a standing
liability with no owner.
This is what "long-lived cloud access keys are a compliance liability" looks like in practice — the risk
isn't theoretical, it's a specific credential sitting there that someone now has to investigate before
touching. See [./lessons/L05-short-lived-everything.md](./lessons/L05-short-lived-everything.md).

### An audit log with a gap
**Signature:** you go to answer "who touched production at 03:00" and the session-recording or auth-log
trail has a hole — log shipping was down for a window, the bastion's local logs rotated before they shipped
off-box, or the tool that should have recorded the session simply didn't for that protocol.
A gap in the audit trail during the exact window under investigation reads, to anyone reviewing it later,
indistinguishable from "this was hidden." Intent doesn't matter once the gap exists — see
[./lessons/L08-audit-attribution-proof.md](./lessons/L08-audit-attribution-proof.md).

### A credential found in a repo
**Signature:** a grep, a secret-scanner alert, or a `git log -p` while debugging something unrelated turns
up a production database URL, an API key, or an SSH private key committed — sometimes years ago, sometimes
in a branch that was never merged, sometimes in a commit that was later "removed" but is still in history.
This is a secrets-management incident more than an access-discipline one — full response lives in
[../secrets-management/_index.md](../secrets-management/_index.md) — but it belongs on this list because
the access-discipline question is unavoidable once you find it: what could that credential reach, and does
your access layer even make "committed prod credential" a survivable event (short-lived creds, network
segmentation) or a fatal one (standing access, flat network)?

## Triage sequence

The first ten minutes when you cannot get in and something is burning.

1. **Confirm it's actually an access problem, not an outage you're about to make worse.** Is the service
   down, or is it fine and you just can't reach your tooling? Don't start bypassing controls to fix
   something that isn't broken.
2. **Check the identity layer first, not the access layer.** Can you complete SSO / MFA at all? If not,
   every downstream step is blocked until this is resolved — stop investigating the bastion and go straight
   to identity recovery or break-glass.
3. **Try the normal path once, cleanly.** One clean attempt through the standard flow (SSO → JIT request →
   short-lived cert). Don't hammer it — a stressed retry loop against a rate-limited auth provider is how
   you turn an access delay into an account lockout.
4. **If the normal path is down, go to break-glass — deliberately, not by reflex.** State out loud (or in
   the incident channel) that you're invoking break-glass and why. This is the one moment where speed and
   audit are not in tension: invoking it loudly *is* the audit trail.
5. **If break-glass is also unavailable, that's now a second incident.** Don't quietly route around it with
   an ad-hoc workaround (a forgotten local key, a console password someone remembers) — that's exactly the
   red-flag pattern this guide exists to kill, and doing it under pressure is how it becomes permanent.
6. **Once in, do the minimum to stop the bleeding, not the whole fix.** You're on an emergency path with
   elevated, probably unaudited-in-real-time privilege. Mitigate, then get out, then do the real fix through
   the normal path once it's back.
7. **Log what you did as you do it**, even roughly — command, timestamp, reasoning — because the automatic
   session recording you rely on day-to-day may be exactly the thing that's degraded right now.
8. **After the fire's out, immediately schedule the review** — not "eventually," this week. See "the hard
   ones" below for why access-related root causes get skipped if you don't force this.

## The tension you must plan for

Security regimes fail closed — no path in without a positive grant. Incidents need speed — no waiting for
a form and an approver while revenue burns. These are not reconcilable by trying harder at both; they have
to be designed as two separate paths that don't compromise each other.

The wrong resolution is a standing back door: a shared password "just in case," a firewall rule that never
got closed, an emergency account with no MFA because "it needs to work when everything else is broken."
Every one of those feels reasonable the day it's created and is a permanent liability every day after,
because it's *always* available, not just during declared emergencies — it's a red flag from
[./lessons/L02-red-flags-catalogued.md](./lessons/L02-red-flags-catalogued.md) wearing an incident-response
costume.

The right resolution is break-glass done honestly: a separate credential, independently issued (not gated
on the same SSO that might be down), attached to no routine workload, that **alerts loudly the instant it's
used** and gets reviewed after every single use — not audited quarterly, audited *tomorrow*. The alert and
the mandatory review are what let it stay fast without becoming a permanent hole: it's fast to use and
expensive to have used, which is exactly the asymmetry you want. Slow-to-use-but-cheap-to-ignore is what
regular access should feel like; fast-to-use-but-loud-and-reviewed is what break-glass should feel like.
Detail on the shape of this in [./lessons/L06-jit-and-break-glass.md](./lessons/L06-jit-and-break-glass.md).

```mermaid
flowchart TD
    A[Something is down, you need access] --> B{Normal identity-aware path works?}
    B -- yes --> C[Use it: SSO, JIT, short-lived cert]
    B -- no --> D[Invoke break-glass, loudly]
    D --> E[Independently credentialed, no SSO dependency]
    E --> F[Alert fires immediately on use]
    F --> G[Do the minimum to stabilize]
    G --> H[Mandatory review next business day, not quarterly]
```
*Two paths, deliberately separate: the fast one is loud and always reviewed, so it never quietly becomes permanent.*

## The hard ones

**The circular dependency: the tool you need to fix auth requires auth.** The identity-aware proxy is
misconfigured, and fixing its configuration requires logging into the box that runs it — through the very
proxy that's broken. This is why break-glass access has to bypass the primary identity-aware path entirely,
not just have a different-looking front door on the same backend. If your break-glass path shares
infrastructure with the thing it's meant to route around, it isn't actually a second path.

**A rotated credential that broke a job nobody knew existed.** You correctly kill a long-lived credential
during a cleanup pass, and two days later a scheduled job — a nightly export, a partner integration, a
health-check script someone wrote three years ago — starts failing silently or loudly, and nobody connects
it to the rotation until someone finally reads the error. The fix isn't "don't rotate" — it's that rotation
needs a discovery step first: grep for the credential's usage across CI configs, cron/systemd timers, and
any service that might reference it, and give it a deprecation window with monitoring before the hard cutoff,
not a same-day kill. This is a case where "short-lived by default" (rung 5) and "nobody remembers what uses
this" (the standing-service-account red flag) collide — the fix for one exposes the debt of the other.

**An access review that revealed standing access to a departed employee.** Someone left months ago,
offboarding removed their SSO account, but a direct cloud IAM user, a database role, or an SSH key in
`authorized_keys` on a box that predates the identity-aware access layer was never tied to that SSO account
in the first place — so removing the human's login didn't remove the access. This is the concrete argument
for identity-first design (rung 3): if every privileged path is provisioned *through* the identity system,
offboarding one identity actually revokes everything. If any path was provisioned by hand outside that
system, offboarding leaves it standing, and you only find out at the next audit — or never.

## Investigating "who touched production?"

The test question a good access regime has to survive: **who touched production at 03:00, and what did
they run?** What "good evidence" looks like, concretely:

- **A named human, not a shared account.** "The admin account" is not an answer. "jsmith, authenticated via
  SSO with MFA at 02:58" is.
- **A session record you can replay or read**, not just a login timestamp. Full command-level logging (what
  was typed) is stronger than connection-level logging (that a connection happened); full terminal replay
  (what appeared on screen) is stronger still where it's available.
- **A reason attached to the elevation**, if the access was JIT — the written justification from the
  activation request, not reconstructed after the fact from memory.
- **The evidence lives off the box that was accessed.** If the only record of what happened on a
  compromised or crashed host is on that host, you don't have an audit trail, you have a hope.

Real commands/queries that help when investigating, labeled by what they check:

```bash
# Linux droplet: who logged in interactively and when (auth log)
sudo journalctl -u ssh --since "2026-08-05 02:00" --until "2026-08-05 04:00"

# Confirm sudo commands are attributed to a named user, not root
sudo journalctl SYSLOG_IDENTIFIER=sudo --since "2026-08-05 02:00"

# Tailscale: check who was on the tailnet and reached the node
tailscale status
tailscale netcheck

# Cloudflare tunnel: check which hostname/route was hit and when
cloudflared tunnel info <tunnel-name>
```

```bash
# AWS: CloudTrail lookup for a specific principal's actions in a window
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=jsmith \
  --start-time 2026-08-05T02:00:00Z --end-time 2026-08-05T04:00:00Z

# AWS: confirm whether a break-glass IAM user was ever assumed/used
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=breakglass-prod
```

If you're running Teleport, Boundary, Azure Bastion Premium, or similar, the equivalent evidence is the
session recording/audit event for that specific session ID — pull it by timestamp and principal, don't
grep raw storage. See [./lessons/L08-audit-attribution-proof.md](./lessons/L08-audit-attribution-proof.md)
for the tooling landscape and [./tools.md](./tools.md) for specifics.

## False trails

- **"The bastion/proxy log shows a connection, so we know what happened."** A connection-level log tells
  you *that* a session opened, not what was typed or seen inside it. Don't stop at "someone connected" —
  confirm you have command- or session-level detail before treating the question as answered.
- **"Nobody's SSO shows a login, so it wasn't a person."** Check for standing service-account or
  break-glass access too — those legitimately don't show up in normal SSO logs, and their absence there
  isn't evidence of nothing happening.
- **"The credential was only used once, so it's probably fine."** A single unexplained use of a
  break-glass or long-lived credential is exactly the signal it exists to surface. One use with no matching
  incident ticket or written reason is the finding, not something to wave off because it's "just once."
- **"We rotated the credential, so the incident is contained."** Rotation stops future use of *that*
  credential. It says nothing about what was already accessed, copied, or changed with it before rotation —
  don't let "we fixed the leak" substitute for "we checked what the leak touched."
- **"It's on the bastion, so it must be logged."** Bolted-on logging is exactly the anti-pattern rung 4
  names — confirm the specific session and protocol you're investigating actually landed in the log, don't
  assume the box's general reputation for logging covers it.

## When to stop and escalate

- You're about to invoke break-glass and you're not sure it's warranted — pause and ask whether the normal
  path really failed, not whether it's merely inconvenient right now. Break-glass invoked out of impatience
  erodes the signal for the time it's invoked out of necessity.
- You find a credential in a repo, in history, or in a config file — this is a secrets incident first;
  follow [../secrets-management/_index.md](../secrets-management/_index.md)'s response, and only come back
  here for the access-blast-radius question once containment is underway.
- An access review turns up standing access you can't explain (a departed employee, an unowned service
  account, a role nobody remembers granting) — don't quietly revoke it solo if it's shared infrastructure;
  flag it, confirm nothing production-critical depends on it, then remove it with a witness or a second
  approver.
- You're at the point of writing a new standing exception "just for now" to get past a broken control —
  stop. That's the moment described above where a fast, honest break-glass path is the answer, not a
  permanent hole. If you don't have that path yet, that gap is itself the finding to bring back to
  [./lessons/L10-designing-the-regime.md](./lessons/L10-designing-the-regime.md).
- The investigation reaches a genuine audit gap — a window with no session record at all — where anyone
  reviewing it later cannot distinguish "the logging failed" from "this was hidden." Escalate rather than
  quietly noting it and moving on; a gap like that needs to be disclosed, not just discovered.

## See also

- [./lessons/L02-red-flags-catalogued.md](./lessons/L02-red-flags-catalogued.md) — the red flags this file's failures are the incident-time version of
- [./lessons/L04-the-access-layer.md](./lessons/L04-the-access-layer.md) — bastion/proxy availability tradeoffs
- [./lessons/L06-jit-and-break-glass.md](./lessons/L06-jit-and-break-glass.md) — how to design break-glass correctly
- [./lessons/L08-audit-attribution-proof.md](./lessons/L08-audit-attribution-proof.md) — what good audit evidence requires
- [./lessons/L10-designing-the-regime.md](./lessons/L10-designing-the-regime.md) — closing gaps this file surfaces
- [../incident-response/_index.md](../incident-response/_index.md) — general incident process this file plugs into
- [../secrets-management/_index.md](../secrets-management/_index.md) — response for a leaked credential itself
