# Concepts — Production Access Discipline

Code in GitHub is a proposal. Deployment is what makes it real. The moment a system is running with real users' data in it, a new surface exists that has nothing to do with your application code: **the path a human being takes to reach that running system**. Most engineers spend their security attention on the app — input validation, authn, dependency CVEs — and almost none on the access layer. That is backwards in terms of return on effort. The load-bearing idea of this guide is simple and worth repeating until it is instinct: **harden the access layer once and you benefit for years.** Application code churns weekly; the answer to "how does a human reach production, and how is that proven?" changes maybe twice a decade. Put the lock and key around that seam and an enormous class of catastrophe stops being reachable — a stolen laptop, a phished session, a departing contractor, a compromised npm package running in your shell. None of those become production incidents if there was never a standing path from a human's machine to production in the first place.

The rule of thumb the whole guide unpacks: **do not allow yourself to access production from your local machine.** Not "be careful when you do." Do not have the ability. If you need a shell, go through something short-lived and recorded. If your prod DB credentials are sitting on your laptop right now, that is a red flag, and this guide is about removing it rather than being more careful with it. This discipline is also, bluntly, expected knowledge that nobody asks about until an incident — at 03:00 someone will ask "who touched production and what did they run?" and the only acceptable answer is a specific human name and a session recording.

Companion guides — cross-link, don't re-read them here: [secrets management](../secrets-management/_index.md) covers where secrets live; [environments](../environments/_index.md) covers what prod even is; [safe change](../processes/safe-change/_index.md) covers changing things without breaking them; [threat modeling](../threat-modeling/_index.md), [defense in depth](../defense-in-depth/_index.md), [networking](../networking/_index.md), and [tailscale](../tailscale/_index.md) supply the surrounding machinery. This guide is only about the human path to production: who can reach it, through what, proven how, and what it costs to get that wrong.

---

## Rung 1 — [Beginner] Deployment is what makes it real

**Cluster:** Source, artifact, running system. A repository, a built artifact, and a live process serving traffic are three different things with three different risk profiles — and only the third one holds customer data, live credentials, and the ability to cause harm at 2am. The access boundary is the line around that third thing. Blast radius, standing access, and the distinction between "I have permission" and "I have a path" all live here.

**Handle:** Inventory every path from your laptop to your droplet and to any live system you own — SSH keys in `~/.ssh`, saved DB connection strings in a GUI client, `.env` files with production values, a cloud CLI with long-lived keys, a browser session logged into your registrar. Write the list down. That list *is* your production attack surface, and every rung after this one is about shortening it.

Engineers who own their own boxes develop the instinct that access is a convenience problem: get me a shell so I can fix it. In an org with real customer data, access is a *liability* problem: every standing path is a thing that can be stolen, and every human who holds one is a person whose laptop is now in scope for your compliance regime. The shift being asked for is from "my laptop can reach everything" to "my laptop can reach nothing, and I request a bounded path when I need one."

Without this rung, everything downstream sounds like bureaucracy. With it, the rest reads as obvious risk reduction: you are not being trusted less, you are being made less *dangerous to steal*.

---

## Rung 2 — [Novice] The red flags, catalogued

**Cluster:** The specific habits that mark an unmanaged access regime: SSH-ing straight into prod, prod DB credentials on a laptop, a shared `admin` account, a long-lived personal access token, a `.env` holding production values, a VPN whose only decision is "in or out." Each is named as a red flag, with the reason it feels reasonable and the safe default that replaces it.

**Handle:** Take your list from Rung 1 and mark each entry with the red flag it maps to and the replacement pattern. Then kill the easiest one this week — most likely, delete the production connection string from your local DB client and prove you can still do your job.

Every red flag on this list exists because it was once the fastest way to solve a real problem. Shared admin accounts exist because provisioning per-person accounts was tedious. Long-lived tokens exist because rotating them broke a cron job. The pathology is not stupidity, it is the safe path being slower than the unsafe one — a theme that returns at Rung 10.

What breaks without this rung is diagnosis. You cannot fix a regime you cannot see is broken, and these habits are invisible from inside because everyone around you has them too. Being able to walk into a system and name the red flags out loud, calmly, without moralizing, is the first professional skill in this domain.

---

## Rung 3 — [Novice] Identity before access

**Cluster:** Authentication versus authorization at the infrastructure layer. Human identities versus service accounts versus machine/workload identity. Attribution as a hard requirement: every privileged action must be traceable to a named human being. SSO as the single front door, and why a shared credential destroys attribution even when it is strong.

**Handle:** Make sure every system you own has exactly one identity source. On the droplet, disable password auth and root login, give yourself a named account, and confirm `sudo` actions land in the auth log under that name. For your cloud accounts, turn on MFA and stop using the root/owner account for day-to-day work.

The single most common error is treating a strong shared credential as safe. A 40-character shared password protects against guessing and protects against nothing else: it cannot be revoked for one person, it cannot answer "who," and it silently outlives every offboarding. Attribution is not paperwork — it is what makes revocation, incident scoping, and access review possible at all.

Without this rung, every control above it is decorative. Session recording of a shared account records "someone." Just-in-time elevation of a shared role elevates "whoever has the password." Identity is the substrate; the rest is plumbing on top of it.

---

## Rung 4 — [Intermediate] The access layer — one seam to harden

**Cluster:** Bastions and jump hosts, short-lived VMs, and modern identity-aware proxies. The paradigm shift from "a hop through a trusted host" to "a per-identity, brokered, recorded session." Real tools named accurately: Teleport, HashiCorp Boundary, AWS Systems Manager Session Manager, Azure Bastion (Premium adds native session recording), Cloudflare Access/WARP, Tailscale SSH.

**Handle:** Close inbound SSH on the droplet entirely — no port 22 open to the internet — and reach it only via Tailscale (or a Cloudflare tunnel). Verify from a machine not on the tailnet that the box is unreachable. That single change converts your box from internet-exposed to identity-gated, and it is the small-scale version of exactly the seam a platform team hardens.

The classic bastion gives you a hop, not an identity: everyone routes through the same host, often the same account, so the audit trail says "traffic passed through here," not "who did what." It also carries a permanent tax — patching, key rotation, bolted-on session logging via shell wrappers, HA that nobody has tested. The current consensus model brokers access per identity at connection time: no standing network path, short-lived certificates instead of static keys, session recording built in rather than scripted on.

This is the rung the source teaching is really about. Applications get rewritten; the access layer, once built, is stable infrastructure that quietly prevents incidents for years. It is the highest-leverage security work most engineers never do.

---

## Rung 5 — [Intermediate] Short-lived everything

**Cluster:** Ephemeral credentials as the default. SSH certificate authorities instead of `authorized_keys`. Token TTLs, session-bound cloud role assumption, dynamic database credentials. The target answer to "who still has access?" is "nobody, by default."

**Handle:** Audit every long-lived credential you hold — cloud access keys, personal access tokens, API keys in your shell profile — and replace or expire the ones you can. Where a static key is unavoidable, write down its owner, its purpose, and a rotation date. Then set up one thing with a real TTL and feel the difference: a scoped, expiring token instead of a permanent one.

Static keys are the most widely used and least managed credential in infrastructure. They never expire, they cannot be centrally revoked, and they survive offboarding on personal machines and in old shell histories. The SSH CA model inverts this: servers trust certificates signed by a central CA, a human authenticates via SSO/MFA to get a short-lived cert (commonly on the order of minutes to a working day), connects, and the cert expires on its own. Distribution and revocation both disappear as problems. The same logic applies to cloud API credentials — long-lived IAM users and access keys are now treated as a compliance liability, not merely a risk.

What breaks without this rung is the entire lifecycle. Every long-lived credential is a permanent open question you will have to answer during an audit or an incident, usually with a spreadsheet and a guess.

---

## Rung 6 — [Intermediate] Just-in-time and break-glass

**Cluster:** Eligible-but-not-active privilege. Requesting elevation for a bounded window with a written reason, optionally an approver, and automatic expiry. Break-glass as the deliberate emergency bypass — loud, logged, alerting, and reviewed afterward, never quietly convenient.

**Handle:** Build a two-tier setup on your own infrastructure: a normal identity that can deploy and read logs but cannot touch the database or rotate secrets, and a separately-credentialed elevated path stored offline that fires an alert when used (a `ntfy`/webhook push on sudo or on login is enough). You now have JIT and break-glass in miniature, and you have felt why standing admin is lazy.

At company scale this is AWS IAM Identity Center with temporary elevated access, or Entra Privileged Identity Management making roles *eligible* rather than assigned: activate, MFA, type a justification, optionally get approved, receive a time-boxed role that evaporates. Break-glass accounts are the deliberate exception and must be built to be uncomfortable — no SSO dependency (so they still work when SSO is down), no workloads attached, and alerting on any use at all.

The failure mode this rung prevents is the slow drift where "temporary" prod admin granted during an incident is still assigned eighteen months later. Expiry has to be mechanical, because humans never clean up access voluntarily.

---

## Rung 7 — [Advanced] Network-level security you should be conscious of

**Cluster:** Segmentation, private networking, and egress control. Databases with no route from the internet. Defence in depth as the property that keeps one leaked credential from being fatal. The honest framing: this is often skipped as "beyond what they're asking for," and then becomes expected knowledge the night of an incident.

**Handle:** On your own stack, bind Postgres/SQL Server to the private interface or localhost only, put the app in front of it, and confirm from outside that the port is closed. Then look at egress: what can your droplet call out to? Restricting outbound is the control most solo operators skip and the one that most limits what a compromised process can do.

The point is not that the network is your security boundary — the whole modern model says identity is. The point is that layers compose. Identity-gated access plus a database that is not routable from the internet means an attacker who steals a credential still has to be inside a specific network position to use it. That is the difference between an embarrassing scare and a breach notification.

The reason to know this even if you never build it: during an incident, someone senior will ask whether the database was internet-reachable, whether the compromised host could egress, and what else sat in that subnet. "I never looked at that" is an expensive answer at 3am. See [networking](../networking/_index.md) and [defense in depth](../defense-in-depth/_index.md) for the mechanics; here you need the risk framing.

---

## Rung 8 — [Advanced] Audit, attribution, and proving it

**Cluster:** Session recording and terminal replay, command-level logging, immutable audit trails, periodic access reviews, and evidence production. The test question: who touched production at 03:00, and what did they run? What auditors, enterprise customers, and security questionnaires actually ask for.

**Handle:** Turn on and then actually *read* your own audit trail. Ship the droplet's auth log and sudo log somewhere off-box (so a compromised host cannot rewrite its own history), and set an alert on any successful interactive login. Once a quarter, review who and what has access to each of your systems and remove one thing.

Recording is only half of it. An audit trail nobody reads is theatre, and a trail stored on the host it audits is not a trail. The properties that matter are: attributable to a named human, off-box or append-only, retained long enough to matter, and reviewed on a cadence rather than only after an incident. Tooling here is genuinely varied — Teleport centralizes recording across SSH, Kubernetes, database and web sessions; Azure Bastion Premium records natively to storage; Boundary emits audit events and is often paired with Vault so there is little long-lived credential to leak in the first place; open-source options like Guacamole, JumpServer, Pomerium and Warpgate exist with different tradeoffs. There is no single winner; evaluate for your stack.

Without this rung, incidents have no scope. You cannot say what was accessed, so you must assume everything was — which is how a contained compromise turns into a full customer notification.

---

## Rung 9 — [Expert] Operating without standing access

**Cluster:** Doing real work when you cannot just log in. Deploys through pipelines rather than hands. Runbooks and scripted operations that encode a privileged action once and let it be invoked safely. Read replicas and read-only query consoles with statement timeouts. Internal support tooling that removes the reason to touch prod at all.

**Handle:** Pick the one production task you currently do by SSH-ing in and turn it into a script or a pipeline job. Then, for queries, give yourself a read-only path — a replica or a read-only role with a short statement timeout (something like 15 seconds) — and use that instead of the primary. You will find, as most teams do, that 90% of your "I need prod" moments were reads.

This is the rung that makes everything above it survivable rather than resented. Access controls that block work get routed around; access controls that arrive alongside a better way to do the work get adopted. Every operational need that gets encoded as a pipeline job or a support-tool button is a permanent reduction in the number of humans who need prod at all — and it is reviewable, testable, and attributable in a way a human at a shell never is. See [cicd-pipelines](../cicd-pipelines/_index.md) and [release management](../release-management/_index.md) for the delivery side.

The failure without it is predictable: an org declares "no more prod SSH," gives engineers no alternative, and six weeks later there is an undocumented shared jump box that everyone uses and nobody logs.

---

## Rung 10 — [Master] Designing the regime

**Cluster:** Choosing a model proportional to the org's size and risk. Migrating from "everyone has the password" to a real access layer without stopping delivery. Handling the legacy system that cannot support any of this. Making the safe path the easy path. Being honest that "zero trust" is often incremental hardening wearing a marketing label, and that real rollouts still contain network trust zones.

**Handle:** Write a one-page access policy for your own systems: who may reach what, by what path, with what proof, and what the emergency path is. Then implement the gap between what you wrote and what exists. If you can write that page for a droplet and a tunnel, you can write it for a company — the shape is identical, only the tooling scales.

Design judgment here is mostly about proportionality and sequencing. A ten-person startup that deploys Teleport plus PIM plus full session replay before it has product-market fit has bought maintenance, not safety; a regulated healthcare shop with standing prod admin has bought a future incident. The correct sequence is almost always: identity and MFA first, then remove standing access and close the network path, then short-lived credentials, then JIT, then recording — because each step is worthless without the one before it. Legacy systems that cannot support certificates or SSO get wrapped rather than fixed: put the access layer in front of the thing, and let the thing stay dumb.

The cultural half matters as much as the technical half. Every control that is slower than the workaround will be worked around, and the workaround will be undocumented and unlogged, which is strictly worse than what you started with. The mark of mastery is a regime people follow because it is the path of least resistance, not because they were told to. See [risk management](../risk-management/_index.md) and [design docs and ADRs](../design-docs-adrs/_index.md) for how to write the decision down and defend it.
