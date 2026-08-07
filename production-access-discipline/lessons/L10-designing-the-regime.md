# Designing the Regime

> Every earlier lesson gave you one seam to harden. This lesson is about ordering the seams, sizing them to the org you actually have, and building the muscle that keeps the whole thing from being routed around the day it gets in someone's way.

**Tier:** Master
**Lesson handle:** L10-designing-the-regime

## TL;DR

- There is no universal access regime — the right amount of ceremony is a function of org size, stack, and regulatory exposure, and both "too little" and "too much" are real failure modes, not just the obvious one.
- The migration off "everyone has the password" runs in a fixed order: identity + MFA first, then close standing access and the network path, then short-lived credentials, then JIT elevation, then recording. Each rung needs the one under it — you cannot bolt JIT onto shared accounts and expect it to mean anything.
- You migrate without stopping delivery by running the old and new path in parallel and retiring the old one only after the new one is proven, not by cutting over on a Friday.
- The legacy system that can't do SSO, can't issue short-lived creds, and can't be touched — you don't fix it, you build a wrapper in front of it and put the regime at the wrapper's edge.
- The cultural law that makes or breaks all of this: any control slower than the workaround gets worked around, and the workaround is by definition undocumented and unlogged. Your job is to make the sanctioned path the fast path.
- A one-page access policy is the artifact that turns "we're pretty careful" into something you can actually check yourself against a year later.

## Intuition

Think about the locks on a house you actually live in versus a house you're designing from a blank lot for a client with a security budget. On your own house you probably have: a front door deadbolt, maybe a camera, and you trust the people who have keys. You do not have a mantrap, a guard rotation, or biometric scanners on the pantry — that would be insane for a house. But if you're designing a bank branch, the deadbolt-and-trust model is insane in the other direction.

The mistake most engineers make with production access isn't picking the wrong lock — it's not asking "what building am I actually protecting" before they start bolting things on. A two-person startup with a single droplet does not need Entra PIM and a bastion fleet; it needs SSH keys that aren't shared and a place to check who logged in last week. A 200-person company processing payment data that still SSHs into prod with a shared root key isn't "keeping it simple," it's a house with the deadbolt but no door.

This lesson is the architect's job: matching the locks to the building, sequencing the construction so the family can keep living there while it's built, and writing down the rule so the next person who moves in doesn't have to guess what the locks were for.

## What's actually happening

### Proportionality is not an excuse, it's a design input

Every rung in this guide — identity (L03), the access layer (L04), short-lived credentials (L05), JIT (L06), network segmentation (L07), audit (L08), operating without standing access (L09) — costs something to build and maintain. The question "how much of this do I actually need" is not a cop-out, it's the first real design decision, and it has three inputs:

1. **Org size.** Below roughly 10-15 people, per-identity accountability and killing shared credentials (L03, L05) buys almost all the safety per hour spent. A bastion fleet or a PIM rollout is over-engineering — there's no population of engineers to lose track of. Past 20-30 people, "who still has access" stops being answerable from memory, and that's exactly where `authorized_keys` and long-lived cloud keys stop scaling (see L05) and JIT/PIM start paying for themselves.
2. **Stack shape.** One droplet and a managed database is a different problem than a fleet of VMs, a Kubernetes cluster, and third-party SaaS with its own admin consoles. More surface area means more places a standing credential can hide, which pushes you toward a single access-layer chokepoint (L04) sooner rather than later.
3. **Regulatory exposure.** SOC 2, PCI-DSS, HIPAA, and enterprise security questionnaires all ask some version of "who can reach production, prove it, and show me you reviewed it recently" — and once a customer or auditor is asking, the answer "I trust my team" stops being acceptable regardless of team size. This is often the actual trigger that forces a company to build the regime, not a felt security need.

The honest failure mode in each direction: **under-engineering** looks like the red flags in L02 persisting past the point where they're proportionate — a 50-person company still on one shared prod SSH key. **Over-engineering** looks like a two-person shop running a Teleport cluster nobody but the founder understands, spending more hours on care-and-feeding of the access layer than the layer saves in incident risk. Both are the same mistake: picking a regime without first answering "protecting what, from whom, for whom."

### The migration sequence, and why the order is not arbitrary

You cannot go from "everyone has the password" straight to "we have JIT elevation" — JIT elevation over an unidentified shared account elevates *nobody in particular*, which is worse than useless because it looks like a control. The sequence in this guide is a dependency chain, not a checklist you can reorder for convenience:

```mermaid
flowchart TD
    A["1. Identity + MFA\n(L03)\nnamed accounts, SSO front door,\nno root/password login"] --> B["2. Remove standing access,\nclose the network path\n(L04, L07)\nkill the always-open port,\nroute through one access layer"]
    B --> C["3. Short-lived credentials\n(L05)\nSSH CA / cert issuance,\ntemporary role assumption,\ndynamic DB creds"]
    C --> D["4. Just-in-time elevation\n(L06)\neligible-not-active roles,\njustification + auto-expiry"]
    D --> E["5. Recording and audit\n(L08)\nsession replay, command logs,\nquarterly access review"]

    style A fill:#2c5f8a,color:#fff
    style B fill:#2c5f8a,color:#fff
    style C fill:#2c5f8a,color:#fff
    style D fill:#2c5f8a,color:#fff
    style E fill:#2c5f8a,color:#fff
```
*The migration sequence: each rung is meaningless without the one before it. Recording without identity just tells you an anonymous account did something.*

Why the order has to be this way:

- **Identity before anything else** — every later control (JIT, short-lived certs, recording) answers "who did this," and none of them can answer that question if the underlying account is still shared. Build the named-account foundation first (L03) or every later rung is theater.
- **Remove standing access and close the network path second** — there is no point issuing short-lived certs to reach a host that's still reachable directly from the internet on port 22 with no cert at all. You have to collapse all paths to *one* path (the access layer, L04) before it's worth hardening that path's credential lifetime.
- **Short-lived credentials third** — this is what makes "who still has access" answerable as "nobody, by default" (L05). It's the direct fix for the red flag "creds sitting on your machine" (L02) — a cert that expires in an hour can sit on a laptop and it barely matters.
- **JIT fourth** — JIT only means something once the default state is *no* access and credentials expire on their own. JIT on top of standing access is just an extra click that changes nothing; JIT on top of short-lived-by-default is the thing that makes privilege genuinely rare and reviewable (L06).
- **Recording last, but never skipped** — you could theoretically bolt on session recording earlier, but it's most valuable once the paths are narrow (one access layer, not fifty ad-hoc SSH routes) — narrow paths are cheap to record completely. Recording early against a sprawling set of paths gives you partial, misleading coverage, which is worse than an honest gap (L08).

### Migrating without stopping delivery

The failure mode teams fear is "we announced the new regime and broke everyone's workflow on day one." The fix is the same pattern used in zero-downtime deploys (see `../../zero-downtime-operations/_index.md`) applied to access instead of traffic: **run old and new in parallel, cut over per-person or per-service, retire the old path only after the new one is proven under real use.**

Concretely, for each rung:

1. Stand up the new mechanism (SSO, the access-layer proxy, the CA) alongside the old one. Nobody's existing access is touched yet.
2. Migrate the lowest-risk user or service first — usually yourself, or a service account nobody's actively depending on — and use it for a real task, not a smoke test.
3. Migrate the rest in small batches, watching for the workaround signal (see below): if people quietly stop using the new path, that's your signal the new path is too slow or too confusing, not that people are lazy.
4. Only after everyone who needs the new path is verified using it do you revoke the old credentials / close the old network path. Revocation is the actual cutover — everything before it is additive and safe to roll back.

This is exactly the strangler-fig approach you'd use to retire any legacy system — you don't rip it out, you build the replacement path next to it and starve the old one once traffic (or in this case, access) has moved.

### The legacy system that can't do any of this

Every org past a certain age has one: an appliance with a hardcoded admin password, a database that only speaks a decade-old auth protocol, a vendor tool with no SSO support, a piece of on-prem hardware that will not take a short-lived cert no matter what you do to it. The instinct to "fix" it — patch it, fork it, replace its auth stack — is usually a multi-quarter distraction from a problem that has a much smaller answer.

**Wrap it, don't fix it.** Put the access-layer chokepoint (L04) in front of the legacy system instead of inside it:

- A bastion or proxy host that itself requires SSO + MFA + short-lived cert to reach, sitting between humans and the legacy box. The legacy box still only knows its one old static credential — but no human ever holds that credential; the wrapper does, and only the wrapper connects to it.
- The wrapper is the thing you put session recording and audit logging (L08) on, since the legacy system can't produce its own.
- The wrapper is also the thing you can decommission cleanly later, without having touched the legacy system at all, when it's finally replaced.

This is the same "wrap it" instinct engineers already apply to legacy code — an anti-corruption layer, a facade — pointed at an access problem instead of a data-model problem. The legacy system's weakness stays contained to one edge you control, instead of leaking into how every human reaches it.

### The cultural half: the workaround always wins on speed

This is the load-bearing idea for this entire lesson, and it is not a soft point — it is a mechanism:

> Any control slower than the workaround will be worked around, and the workaround is by definition undocumented and unlogged.

If requesting JIT elevation takes 20 minutes of ticket-filing and the person has a production incident burning right now, they will find the old SSH key someone forgot to revoke, or ask a teammate who still has standing access, or discover the legacy box's static password still works. None of that shows up in the audit log you built in L08, because the whole point of a workaround is that it routes around the thing that logs it.

The practical implication for *designing* the regime, not just building it: every control you add has to be evaluated on speed as much as strength. A JIT flow that takes 30-60 seconds (the kind Entra PIM targets) gets used. A JIT flow that takes 20 minutes and needs a Slack thread gets bypassed the first time someone's paged at 3am. The controls that stick are the ones that are, from the engineer's point of view, a **better way to work** — faster than memorizing a shared password, or at least not slower — not just a compliance tax layered on top of the old fast path that quietly still exists (this is exactly the point L09 makes about runbooks and pipelines replacing hands-on-keyboard work: the good version of "no standing access" gives people a faster way to do the task, not just a slower gate in front of the old one).

This is also why you cannot skip straight to the strongest control. An org that jumps to "mandatory approval + written justification for every production touch" before it has fast, low-friction identity and short-lived credentials in place is building a control people will hate and evade, not a control that holds.

## The workflow (copy this)

A concrete sequencing checklist you can run against any system, including your own droplet, scaled to whichever size you're actually operating at:

```text
STEP 0 — Inventory (reuses L01's list)
  - Every human path that can reach production today: SSH, cloud console,
    DB client, admin panel, legacy appliance.
  - For each path: who can use it, what credential it needs, does it expire.

STEP 1 — Identity + MFA (L03)
  - Every path above requires a named human account, not a shared one.
  - MFA is mandatory on every account that can reach anything privileged.
  - Confirm: does the auth log show a person's name, or "root"/"admin"?

STEP 2 — Remove standing access, close the network path (L04, L07)
  - Pick ONE access layer (Tailscale SSH, Cloudflare Access/WARP, or a
    proxy like Teleport/Boundary at larger scale).
  - Close the direct network path: no port 22 open to the internet, no
    admin panel reachable without going through the access layer first.
  - Confirm: can you reach prod from a fresh machine with zero prior
    network access, using only the access layer?

STEP 3 — Short-lived credentials (L05)
  - Replace authorized_keys with CA-signed certs (or the access layer's
    equivalent), replace long-lived cloud keys with role assumption,
    replace static DB passwords with dynamic/rotated credentials.
  - Confirm: pick any credential in use today — does it have an
    expiry under 24 hours? If not, it's not done yet.

STEP 4 — Just-in-time elevation (L06)
  - Default state for every privileged role is "eligible," not "active."
  - Activation requires a reason and expires on its own (minutes to hours).
  - Confirm: is there a single account, anywhere, with standing
    production write access that isn't break-glass?

STEP 5 — Recording and audit (L08)
  - Every session through the access layer is recorded or logged at
    command level.
  - Logs ship off the box they were generated on.
  - A quarterly review actually removes stale access, it doesn't just read a report.
  - Confirm: can you answer "who touched prod at 3am and what did they run"
    without asking the person?

STEP 6 — Retire the old path
  - Only after steps 1-5 are proven in real use: revoke the old shared
    credentials, delete the old keys, close the old network route.
  - This step is the actual cutover. Everything before it was additive.
```

Run this checklist once for your droplet today, and it will double as the audit you re-run whenever you add a new system (a second server, a managed database, a SaaS admin panel) — the same six steps, applied fresh to the new surface, before it quietly becomes another shared-password red flag.

## Produce the artifact

Write a one-page access policy for your own systems (droplet, Cloudflare tunnels, Tailscale network, any managed databases or cloud accounts). This is deliberately short — if it doesn't fit on one page, it will not get read, which defeats the purpose given everything above about controls losing to speed.

```markdown
# Access Policy — [your name/org], v1 — [date]

## Scope
Systems covered: droplet (name/IP), Cloudflare tunnel(s), Tailscale
network, [cloud account], [managed DB]. Anything not listed here is
out of scope and should be treated as untrusted until added.

## Who can reach what
- Production SSH: [names], via [Tailscale SSH / Cloudflare Access] only.
  No direct internet-facing SSH port.
- Production database: [names], read-only via [replica/console], write
  access is JIT-only, see below.
- Cloud console: [names], via [SSO provider], MFA required, no shared
  root/admin logins.

## Standing vs. just-in-time
- Standing access: [list what's genuinely always-on and why — e.g.
  read-only monitoring dashboards]. Everything else is JIT.
- JIT elevation: requested via [mechanism], expires after [duration],
  triggers [notification] on activation.
- Break-glass: [account name/location], independently credentialed,
  no SSO dependency, alerts on any use, reviewed within 48 hours.

## Credential lifetime
- SSH: certs expire in [duration], no static authorized_keys entries.
- Cloud API: no long-lived access keys; role assumption only, [duration] TTL.
- Database: [dynamic credentials / rotated on schedule of X].

## Audit
- Auth + sudo logs ship to [off-box location] every [frequency].
- Access review happens [monthly/quarterly] and actually revokes
  anything unused for [N days].

## Exceptions
- Legacy system(s): [name], wrapped behind [access-layer component],
  never touched directly.

## Owner
[name] — this policy is reviewed on [cadence] or after any incident
touching production access.
```

Fill it out for real, then run it against the checklist in the previous section. The gaps you find — a shared key you haven't rotated, a database still reachable directly, a review that's never actually happened — are your backlog. Pick one and close it this week, the same way L02 asked you to kill one red flag.

## Pitfalls

- **Copying an enterprise regime onto a two-person project.** The tell: you're spending more hours configuring the access-control tool than you'd lose in a worst-case incident. If nobody can name the specific threat a control defends against, it's cargo-culted, not designed.
- **Treating "we wrote a policy" as equivalent to "we have a regime."** The tell: the policy document exists but nobody can point to where in the actual infrastructure each line is enforced. A policy that isn't backed by a technical control (closed port, expiring cert, revoked key) is a wish, not a regime.
- **Sequencing JIT or recording before identity and network closure.** The tell: you've bought or built an elevation-approval tool, but the account being elevated is still a shared one, or the network path it "elevates into" was reachable directly the whole time anyway. Fix the foundation first.
- **Big-bang cutover instead of parallel migration.** The tell: an announcement that "as of Monday, the old SSH keys are dead" with no proof the new path has been used for real work yet. This is how migrations get reverted under pressure during the first incident that hits after cutover — reverted quietly, with no record of why.
- **Fixing the legacy system instead of wrapping it.** The tell: a multi-quarter project to "modernize the auth" on an appliance or vendor tool nobody wants to touch, when a proxy in front of it would have taken a week and produced the same safety.
- **Building a control that's slower than the workaround.** The tell: people quietly stop using the sanctioned path — a personal SSH key resurfaces, someone asks a teammate for standing access "just for now," a Slack DM shares a password. This isn't a discipline problem to lecture people about; it's a design defect in the control, and the fix is to make the sanctioned path faster, not to add a rule demanding compliance.
- **No revocation step.** The tell: a "quarterly access review" that produces a report nobody acts on. A review that doesn't remove anything isn't a review, it's a newsletter.

## Common misconception

> "We're small, so we don't need any of this — it's overkill for a team our size."

Proportionality means *choosing the right rungs for your size*, not skipping the regime entirely. A two-person team still benefits enormously from killing shared credentials and closing a direct-internet SSH port — those are cheap and the payoff is immediate. What scales with size is the *ceremony* (approval workflows, dedicated tooling, formal review cadences), not the *principles* (named identity, no standing access you don't need, credentials that expire). "We're small" is a reason to pick lightweight implementations of every rung, not a reason to skip rungs.

> "Once we buy the access-layer tool, we're done."

The tool is the access layer from L04. It does nothing for you if accounts are still shared (no identity, L03), if credentials issued through it never expire (no short-lived-by-default, L05), or if nobody ever reviews who's still eligible for what (no audit, L08). The tool is one rung of five.

## Check yourself

<details>
<summary>Q1. Why can't you deploy JIT elevation before removing standing access and shared accounts?</summary>

Because JIT elevation is a control on top of an *identity* — it grants a bounded, justified, time-boxed *increase* in privilege to someone who otherwise has less. If the baseline account is shared or has standing broad access already, "elevating" it either does nothing (it already had the access) or elevates an account, not a person, which means you still can't answer "who." JIT only becomes meaningful once the default state per named person is "no privileged access," so activation is a real, attributable, temporary change.
</details>

<details>
<summary>Q2. Your five-person startup runs everything through one droplet, one Cloudflare tunnel, and Tailscale. Do you need break-glass accounts, a dedicated PAM tool, and a quarterly PIM review process?</summary>

No — that's over-engineering for the size and exposure. What you do need at that size: named accounts with MFA, the SSH port closed to the internet with Tailscale SSH or Cloudflare Access as the only path in, and credentials (SSH keys, any cloud keys) that you can name and that don't sit around forever. A lightweight break-glass equivalent (a second credentialed path, alerting when used) is cheap enough to be worth it even at this size — but a formal PIM rollout and a dedicated audit tool are premature until there's a population of people and privileges large enough that memory stops being a viable review method.
</details>

<details>
<summary>Q3. You've just closed direct SSH access to a legacy on-prem device that only supports a static admin password with no SSO hooks. What's the correct next move — patch it to support your identity provider, or something else?</summary>

Wrap it. Put an access-layer chokepoint (a small proxy/bastion host that itself requires SSO + MFA + a short-lived credential) between humans and the legacy device. The device keeps its one static password, but no human holds that password — only the wrapper connects to the device, and the wrapper is what you put session recording and audit logging on. Attempting to retrofit SSO into hardware or a vendor tool that doesn't support it is usually a multi-quarter distraction with a much smaller available fix.
</details>

<details>
<summary>Q4. Two weeks after rolling out a new JIT approval flow, you notice engineers quietly asking each other for standing access "just for this sprint." What does this tell you, and what's the fix?</summary>

It tells you the sanctioned path is slower than the workaround — the actual mechanism this lesson names explicitly: any control slower than the workaround gets worked around, undocumented and unlogged. The fix is not a policy reminder or a talking-to; it's making the JIT flow itself faster (fewer approval hops, a self-service activation with MFA + justification instead of a ticket queue) so that using it is genuinely the path of least resistance.
</details>

<details>
<summary>Q5. Why does the migration off "everyone has the password" need to run old and new access paths in parallel, rather than switching over on an announced date?</summary>

Because revoking the old path before the new one is proven under real work risks an outage of the ability to reach production at all — exactly the kind of failure that gets migrations rolled back under pressure, usually quietly and without a record of why. Running both in parallel and cutting over person-by-person or service-by-service means each migration is individually reversible, and the final revocation step (deleting the old keys, closing the old route) only happens once there's evidence the new path already works for everyone who needs it.
</details>

<details>
<summary>Q6. A customer security questionnaire asks "can you demonstrate that access to production data is reviewed periodically and unnecessary access is removed?" What in your one-page policy answers this, and what would actually fail the check?</summary>

The policy's "Audit" section — a stated review cadence, plus the claim that the review "actually revokes anything unused." What fails the check is having a review that produces a report nobody acts on: if you can't point to specific access that was removed as a result of a specific past review, you don't have a review, you have a document that looks like one — which is the exact gap the "no revocation step" pitfall names.
</details>

## Terms used

- Standing access — [../dictionary.md](../dictionary.md)
- Just-in-time (JIT) access — [../dictionary.md](../dictionary.md)
- Break-glass account — [../dictionary.md](../dictionary.md)
- SSH certificate authority — [../dictionary.md](../dictionary.md)
- Access layer / identity-aware proxy — [../dictionary.md](../dictionary.md)
- Blast radius — [../dictionary.md](../dictionary.md)
- Strangler-fig migration — [../dictionary.md](../dictionary.md)

## Going deeper

- [L01-deployment-makes-it-real.md](./L01-deployment-makes-it-real.md) — the mental shift and the initial inventory this whole regime is designed against.
- [L02-red-flags-catalogued.md](./L02-red-flags-catalogued.md) — the specific habits this migration sequence is systematically removing.
- [L03-identity-before-access.md](./L03-identity-before-access.md) — step 1 of the migration in depth.
- [L04-the-access-layer.md](./L04-the-access-layer.md) — step 2's chokepoint, and the real tool landscape (Teleport, Boundary, SSM, Azure Bastion, Cloudflare, Tailscale).
- [L05-short-lived-everything.md](./L05-short-lived-everything.md) — step 3 in depth.
- [L06-jit-and-break-glass.md](./L06-jit-and-break-glass.md) — step 4 in depth, including the break-glass pattern referenced in the artifact above.
- [L07-network-level-defence.md](./L07-network-level-defence.md) — the network-closure half of step 2.
- [L08-audit-attribution-proof.md](./L08-audit-attribution-proof.md) — step 5 in depth.
- [L09-operating-without-standing-access.md](./L09-operating-without-standing-access.md) — how to keep doing real work once the fast path is gone, which is what keeps this regime from being routed around.
- [../../processes/safe-change/_index.md](../../processes/safe-change/_index.md) — the parallel discipline for changing production safely, once you can reach it.
- [../../secrets-management/_index.md](../../secrets-management/_index.md) — where the credentials this regime governs actually live at rest.
- [../../environments/_index.md](../../environments/_index.md) — what "production" is being defended, as distinct from how humans reach it.
- [../../risk-management/_index.md](../../risk-management/_index.md) — the general framework for sizing controls to actual exposure, which this lesson applies specifically to the access layer.
- [../../zero-downtime-operations/_index.md](../../zero-downtime-operations/_index.md) — the parallel-run/cutover pattern this lesson's migration sequence borrows from deploys.
