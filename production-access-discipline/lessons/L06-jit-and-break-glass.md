# Just-in-Time and Break-Glass

> Privileged access should default to off, turn on for a reason and a bounded window, and turn itself back off without you having to remember.

**Tier:** Intermediate
**Lesson handle:** production-access-discipline/lessons/L06-jit-and-break-glass.md

## TL;DR

- **Eligible is not active.** JIT access means a human *can* request the elevated role, not that they *hold* it. Holding it standing is the thing L05 already told you to kill.
- Activation costs something small on purpose: MFA, a written reason, sometimes an approver — cheap enough to not block real work, expensive enough that nobody activates out of habit.
- Elevation always expires. Nobody "turns it back off" manually — the system does, on a clock set before the access was granted.
- **Break-glass is a different animal from JIT.** JIT is for planned, moderate-frequency privileged work. Break-glass is for "the normal path is itself broken" — it must not depend on the thing that might be down.
- AWS gives you this via IAM Identity Center; Azure gives you this via Entra PIM (Activate → MFA → justify → optional approval) — but PIM needs an Entra ID P2 license, which is a real reason some orgs never adopt it.
- At Ben's scale, the whole regime collapses to: one normal identity for daily work, one separately-credentialed elevated path, and a push notification the instant that path is touched.

## Intuition

Think about the fire alarm pull station versus the master key ring a building manager wears on their belt.

The manager's key ring is JIT in spirit even though nobody calls it that: they don't hand every tenant a copy of every key. Instead, a tenant who needs the boiler room today calls down, states why, and the manager walks over and unlocks it for the afternoon. Tomorrow the door is locked again, no key changed hands. If someone else needs it Thursday, same conversation, same trail — you always know who was in the boiler room and why.

The fire alarm pull station is break-glass. It doesn't route through the building manager's key ring at all — because the emergency it exists for might be exactly the situation where the manager's office is the one filling with smoke. It has its own glass, its own mechanism, no dependency on the normal chain of custody. And the moment somebody pulls it, everyone in the building knows, immediately, loudly. There is no quiet use of a fire alarm. That's the whole design.

The mistake engineers make is treating these as the same problem with different frequency dials. They're not. JIT is "let me borrow the master key for a legitimate, plannable reason, through the normal channel, briefly." Break-glass is "the normal channel is compromised or unavailable, and I need a path that never went through it in the first place." Building break-glass on top of your SSO is building a fire alarm that only works when the power is on.

## What's actually happening

### JIT: eligible, not standing

In a standing-access world, a human has a role (say, `prod-admin`) attached to their identity indefinitely. In a JIT world, that same human is *eligible* for `prod-admin` — the assignment exists in the access system as a possibility, not as an active grant. To actually exercise the privilege, they go through an **activation** step:

1. Request activation of the eligible role.
2. Re-authenticate — usually a fresh MFA challenge, not just "already logged in."
3. Supply a written justification (a ticket number, an incident link, a one-line reason).
4. Optionally, wait for an approver — a second human who reviews the request and approves or denies it, sometimes with a required response SLA.
5. Receive the role, time-boxed — the grant carries an expiry, typically minutes to a handful of hours, not days.
6. When the window closes, the grant is gone. No one has to remember to revoke it, because it was never granted as a permanent thing.

The load-bearing property is step 6. A JIT system that requires someone to remember to de-provision afterward isn't JIT — it's just "asking nicely before you skip the automatic expiry," which degrades to standing access the first time someone forgets, gets pulled into an incident, or goes on vacation with the grant still live.

**AWS IAM Identity Center** is where this lives in AWS accounts. Instead of long-lived IAM users with attached admin policies, humans federate in through SSO and are assigned *permission sets* — bundles of IAM policy that get attached to a *session*, not to an identity, when they assume a role. Some organizations layer a request/approval workflow on top (through partner tooling or Identity Center's own access-request flows) so that even the elevated permission sets aren't just "click and you're in" — there's a request, a reason, and often a reviewer, before the temporary session credentials are issued. The 2026 guidance is blunt about the alternative: stop creating IAM users for humans at all; if you're still doing that, every one of those users is a standing credential that JIT was supposed to make unnecessary.

**Entra Privileged Identity Management (PIM)** is Microsoft's version, and it's the cleanest illustration of the pattern because the UI makes every step visible:

- A user opens **My Roles → Eligible assignments** and finds a role they're eligible for but not currently holding (say, `Global Administrator` or a scoped role like `SQL DB Contributor` on one resource group).
- They click **Activate**.
- They complete an MFA challenge, even if they're already signed in for the day — activation forces a fresh proof of "this is really you, right now."
- They type a justification — free text, tied permanently to this specific activation event in the audit log.
- If the role requires it, the request goes to an approver, who sees the justification and approves or denies.
- Once approved (or immediately, if no approval is configured), the role is live — commonly within 30-60 seconds of activation — for a bounded duration set by policy (often measured in hours, not days).
- When the duration expires, the role deactivates automatically. No one has to remember.

**PIM for Groups** extends the same idea one level up: instead of making a *role* eligible-not-active, you make *membership in a group* eligible-not-active, and the group itself carries the permissions. Useful when access is modeled as "member of the on-call-database-admins group" rather than a raw role assignment.

The real adoption blocker worth naming honestly: **PIM requires Entra ID P2 licensing.** That's a genuine cost and licensing-tier decision, not a technicality — it's the reason some organizations that would otherwise want this pattern don't have it turned on, and it's worth knowing that before you promise a client or employer "we'll just turn on PIM."

```mermaid
sequenceDiagram
    participant U as Engineer
    participant IdP as Identity provider (Entra/AWS Identity Center)
    participant Ap as Approver (optional)
    participant Prod as Production resource

    U->>IdP: Request activation of eligible role
    IdP->>U: Challenge for MFA
    U->>IdP: Complete MFA + written justification
    IdP->>Ap: Forward request (if approval required)
    Ap-->>IdP: Approve / deny
    IdP->>U: Grant time-boxed elevated session
    U->>Prod: Act with elevated privilege (session recorded — see L08)
    IdP-->>IdP: Timer expires
    IdP->>Prod: Revoke session automatically
```
*The JIT activation flow: nothing is standing, everything is timed, and the justification is attached before access is granted, not requested afterward as an excuse.*

### Break-glass: independently credentialed, loudly alarmed

Break-glass access exists for exactly one scenario: the normal access path — the one you just spent five lessons building — is itself down, wrong, or the thing under investigation. If your SSO provider is having an outage, or someone suspects the identity provider itself has been compromised, "log in through SSO to request emergency access to fix SSO" is circular and useless.

So a break-glass account has to violate several of the rules you'd otherwise enforce everywhere else, on purpose, because it exists to survive the failure of those rules:

- **No SSO linkage.** It authenticates independently — its own credential, not "sign in with the company identity provider." If it required SSO, an SSO outage would also break your only path to fix an SSO outage.
- **No workloads or automation attached to it.** Nothing runs as this account day to day. If something depended on it, that dependency would be running on a credential nobody is supposed to touch, defeating the "unused except in emergencies" property that makes any use of it meaningful.
- **Minimal, deliberately narrow permissions** — scoped to what emergency recovery actually requires, not a blanket keys-to-everything grant, even though the instinct is to make break-glass maximally powerful "just in case." AWS's own guidance on this: acceptable uses for non-federated IAM users are break-glass, tools that structurally require static keys, and workloads that genuinely can't assume a role — nothing else.
- **Alerting is not optional and not quiet.** The moment a break-glass credential authenticates or a break-glass role is assumed, that event should fire an alert immediately — CloudTrail-to-EventBridge-to-notification, a paging integration, whatever the stack supports. There is no legitimate scenario where break-glass gets used and nobody finds out until the next access review. If your break-glass account can be used silently, it isn't break-glass, it's a backdoor with a nicer name.
- **Reviewed after, every time.** Every activation gets a retrospective: why was it needed, was there a gap in the normal JIT path that forced this, should that gap be closed. Break-glass usage is itself a signal that something upstream — an approver was unreachable, a JIT window was too short, an on-call engineer didn't have an eligible assignment they should have had — needs fixing.

The credential itself is usually stored somewhere physically or procedurally separate from daily tooling: a sealed secret in a safe, a secrets-manager entry with restricted access and its own audit trail, a hardware token kept by a small number of people. (Where and how you store that secret is the domain of `../secrets-management/_index.md` — this lesson is about the *policy* around when and how it gets used and alarmed, not the storage mechanics.)

```mermaid
flowchart LR
    subgraph Normal["Normal path (JIT)"]
        A[Engineer] --> B[SSO / Identity provider]
        B --> C[Eligible role activation]
        C --> D[Time-boxed session]
    end
    subgraph Emergency["Break-glass path"]
        E[Engineer] --> F[Independent credential<br/>no SSO dependency]
        F --> G[Narrow emergency role]
        G --> H[Immediate alert fired]
    end
    D --> Prod[(Production)]
    G --> Prod
    H --> Review[Mandatory post-use review]
```
*Two separate roads to the same destination — one routine and revocable, one deliberately independent of everything that might be the reason it's needed.*

### Why these are two different mechanisms, not one dial

It's tempting to think break-glass is just "JIT but faster, for emergencies." It isn't, because JIT's entire design assumes the identity provider and approval chain are healthy. Break-glass's entire design assumes they might not be. Building break-glass as "a role you can activate really fast in PIM" means your emergency access still dies the moment Entra ID has a bad day — which is a plausible day for you to need emergency access in the first place.

## The workflow (copy this)

This is the shape of a JIT request end to end, using Entra PIM as the concrete example (AWS Identity Center's request/approval flow, where an org has one configured, follows the same shape with different verbs):

1. **Confirm eligibility exists before you need it.** Check `Microsoft Entra ID → Privileged Identity Management → My roles → Eligible assignments`. If the role you'll need during an incident isn't listed as eligible for you today, that's a gap to close now, not during the incident.
2. **At the moment of need, activate — don't pre-activate "just in case."** Open the eligible assignment, click Activate.
3. **Write the justification like it will be read by someone who wasn't there.** Not "fixing bug," but "INC-4821: restoring truncated `orders` table from replica per runbook §3, approved by [name] in #incident-4821."
4. **Set (or accept) the shortest duration that covers the actual task**, not the maximum the policy allows.
5. **If approval is required, ping the approver directly** — don't just submit and wait silently; PIM approval requests can sit unseen in an inbox.
6. **Do the work.** Assume the session is recorded (see `./L08-audit-attribution-proof.md`) and act accordingly — narrate what you're doing in the incident channel as you go.
7. **Let it expire.** Don't manually deactivate early out of a sense of tidiness and don't extend it past the task — if you need more time, that's a second, justified activation, not a stretched first one.
8. **For break-glass specifically**, add a step zero and a step nine that don't exist in the JIT flow:
   - Step zero: confirm the normal path is actually unavailable or actively under investigation — break-glass is not a faster JIT, it's the path of last resort.
   - Step nine: within one business day, file the mandatory post-use review — what broke, why break-glass was necessary, what upstream fix would have made it unnecessary.

## Produce the artifact

Build a **break-glass runbook card** for your own systems — one page, so that at 3 a.m. nobody is improvising the emergency procedure *while also* trying to remember what the emergency procedure is. At Ben's scale (droplet + Cloudflare + Tailscale, no formal IdP), the artifact looks like this:

```markdown
# Break-Glass Access — <system name>

## When to use this
Only when the normal path is unavailable:
- Tailscale/Cloudflare Access is down or misconfigured, AND
- No other admin can reach the box through the normal path.
Do NOT use this because it's "faster" than the normal path.

## Credential
- Location: <password manager entry / sealed physical location — NOT this doc>
- Held by: <name(s)>, independently of daily login
- Not linked to: <SSO provider / normal identity>

## Scope
- What this credential CAN do: <e.g., root SSH to the droplet directly>
- What this credential CANNOT do: <e.g., no access to any other account/service>

## On use, immediately:
- [ ] Send yourself/team a message the moment it's used (see alert wiring below)
- [ ] Note timestamp + reason in <incident log location>

## Alert wiring
- <e.g., a cron/systemd watch on droplet auth log for this specific key's
  fingerprint, pushing to ntfy.sh — see ../tailscale/_index.md and
  ../../incident-response/_index.md for the alerting side>

## Post-use review (within 24h)
- What broke in the normal path?
- What would have made break-glass unnecessary?
- Rotate this credential now that it's been used.
```

For the JIT half of the artifact, since Ben doesn't run Entra or AWS Identity Center on his own droplet, the small-scale equivalent is a **second, separately-credentialed elevated identity** he stands up deliberately:

- Normal day-to-day identity: his regular Tailscale/SSH identity, scoped to what daily work needs (no root, no prod DB).
- A second identity — a distinct SSH key or Tailscale ACL tag — that carries elevated scope (root, or DB write access) and is *not* the one he's logged in as by default.
- Switching to it is a deliberate, logged action (`sudo -u`, a distinct `ssh -i elevated_key`, or a Tailscale ACL rule scoped to a tag he has to explicitly request device access for), and that switch is wired to fire a push notification (ntfy.sh, per his existing droplet setup) the moment it's used.

That's JIT and break-glass shrunk to one-person scale: not a PIM workflow with approvers, but the same underlying shape — elevated access is a separate, deliberate, alarmed act, not the identity he's logged in as all day.

## Pitfalls

- **Pre-activating "just in case" before an on-call shift.** Defeats the entire point — you've recreated standing access with extra steps. *Tell:* activation timestamps that always start at the beginning of a shift rather than at the moment of an actual task.
- **Justification text that's a rubber stamp.** "fixing stuff," "prod issue," copy-pasted every time. *Tell:* grep the audit log's justification field — if every entry is nearly identical, nobody's actually writing a reason, they're satisfying a form field.
- **Approvers who auto-approve without reading.** An approval step that takes under two seconds every time isn't a control, it's theater. *Tell:* approval latency in the logs is suspiciously and uniformly fast, or the same approver approves their own team's requests instantly at all hours.
- **Break-glass credentials that quietly depend on the normal path.** E.g., the break-glass account's MFA is tied to a device managed through the same SSO/MDM that might be down. *Tell:* trace every dependency of the break-glass credential back — if any hop touches the normal identity system, it isn't independent.
- **Silent break-glass use.** No alert fires, or the alert exists but goes to a channel nobody watches. *Tell:* ask "who would know within five minutes if this were used right now" — if the honest answer is "no one," the alert isn't wired, it's aspirational.
- **Skipping the post-use review because the emergency got resolved.** The access worked, everyone moves on, the gap that forced break-glass in the first place never gets fixed. *Tell:* the same break-glass credential gets used more than once for structurally the same reason.
- **Treating JIT duration as "however long the policy allows" by default.** Requesting the maximum window out of convenience rather than estimating the task. *Tell:* activation durations cluster at the policy ceiling rather than varying with task size.
- **Licensing gets treated as a technicality and PIM never actually gets turned on.** The org talks about JIT in design docs but every admin still holds standing roles because nobody budgeted for P2. *Tell:* ask to see the eligible-assignments list — if it's empty or nobody uses it, the policy exists on paper only.

## Common misconception

> "We have MFA and SSO, so we basically already have JIT."

MFA and SSO answer "is this really you." JIT answers a completely different question: "should you be holding this privilege *right now*, for *this* reason, for *this* long." A person can pass MFA every single day while holding a standing admin role continuously for years — that's strong authentication wrapped around zero time-boxing. JIT isn't a stronger login; it's the elimination of standing privilege between logins.

> "Break-glass is just JIT with a shorter approval SLA."

If it goes through the same approval chain, the same identity provider, and the same audit pipeline as everyday JIT, it isn't break-glass — it's JIT with an impatient requester. Break-glass earns its name by being independently reachable when that entire chain is unavailable.

## Check yourself

<details>
<summary>1. A engineer holds the `prod-admin` role in AWS IAM Identity Center every day, all day, because they're frequently on call. Is this JIT?</summary>

No. JIT means the role is *eligible*, activated per-instance with a bounded window. Holding it continuously "because they're often on call" is standing access wearing a JIT tool — the tool being present doesn't make the practice JIT if it's never deactivated between uses.
</details>

<details>
<summary>2. Why must a break-glass credential not depend on SSO, even though SSO is your normal, stronger authentication path?</summary>

Because break-glass exists specifically for the scenario where the normal path — which can include the SSO/identity provider itself — is down or under suspicion. A break-glass path that routes through SSO would be unusable in exactly the situation it's designed for.
</details>

<details>
<summary>3. What's the real cost of Entra PIM that can block adoption even when the design is agreed on?</summary>

PIM requires Entra ID P2 licensing. An organization can want the JIT pattern and still not have it turned on because of that licensing tier — worth checking before promising it as a quick fix.
</details>

<details>
<summary>4. An approver reviews and approves every PIM activation request within two seconds, at any hour, without exception. Is the approval step working as intended?</summary>

Almost certainly not. A meaningful approval step should show variance — some requests get questioned, delayed, or denied. Uniformly instant approval suggests the approver isn't actually evaluating the justification, just clearing a queue.
</details>

<details>
<summary>5. Why does break-glass usage require a mandatory post-use review even when the emergency was resolved successfully?</summary>

Because break-glass being needed at all is a symptom that the normal JIT/standing-access path had a gap — an approver unreachable, a role nobody had eligible, a system down. Reviewing after closes that gap; skipping the review means the same emergency recurs with the same workaround, which erodes the "break-glass is rare and alarming" property that makes it meaningful.
</details>

<details>
<summary>6. At Ben's one-person scale, what's the practical stand-in for "eligible role" and "approver"?</summary>

A separately-credentialed elevated identity (distinct SSH key or Tailscale ACL tag) that isn't his default logged-in identity, switched to deliberately and rarely, with a push notification firing the moment it's used — no approver needed at that scale, but the alerting still has to be real, not aspirational.
</details>

## Terms used

- Just-in-time (JIT) access — see [../dictionary.md](../dictionary.md)
- Break-glass access — see [../dictionary.md](../dictionary.md)
- Eligible assignment — see [../dictionary.md](../dictionary.md)
- Privileged Identity Management (PIM) — see [../dictionary.md](../dictionary.md)
- Standing access — see [../dictionary.md](../dictionary.md)
- Permission set — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous: [L05-short-lived-everything.md](./L05-short-lived-everything.md) — the ephemeral-credential foundation JIT builds on top of.
- Next: [L07-network-level-defence.md](./L07-network-level-defence.md) — once access is time-boxed and alarmed, the network path itself still needs hardening.
- [L08-audit-attribution-proof.md](./L08-audit-attribution-proof.md) — every JIT activation and break-glass use is only as good as the record it leaves behind.
- [L04-the-access-layer.md](./L04-the-access-layer.md) — the brokered, identity-aware proxy that JIT activation typically rides on top of.
- Related guides: [../secrets-management/_index.md](../../secrets-management/_index.md) for where a break-glass credential actually lives; [../../incident-response/_index.md](../../incident-response/_index.md) for how a break-glass alert plugs into on-call paging; [../../aws/_index.md](../../aws/_index.md) and [../../azure/_index.md](../../azure/_index.md) for the cloud-specific identity mechanics referenced here.
