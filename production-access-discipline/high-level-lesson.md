# Production Access Discipline — High-Level Lesson

## Orientation: what this guide is and isn't

This is a standalone mini-course, built to be read aloud and talked through, one Part per rung. It teaches a single
discipline: **the human path to production**. Not what a production environment is, not how secrets get stored, not
how you roll out a change safely, not how you model threats against your architecture. Those are real subjects and
they live in their own guides — `../environments/_index.md`, `../secrets-management/_index.md`,
`../processes/safe-change/_index.md`, `../threat-modeling/_index.md`. This guide sits next to all of them and answers
one narrower question: **who can reach production, through what route, proven how, and what does it cost you when
that gets loose?**

The whole guide expands one line from a staff engineer's private notes, kept verbatim because it's the thesis:

> "code is code in github, deployment is what makes it real. basically rule of thumb should be: dont allow yourself
> to access production from local machine. go through short-lived VMs if you have to. lock and key around the access
> layer, you're safe for years."

Read that twice. He's not talking about firewalls or encryption at rest. He's talking about the *seam* — the point
where a human being, sitting at a keyboard, reaches through to a system that holds real customers' real data and can
do real, immediate, irreversible damage. He's telling you that seam is worth hardening once, correctly, because if
you do, you get years of safety out of it. If you don't, every other control you build is resting on a foundation
that was never poured.

You, Ben, are exactly the engineer this guide needs to reach. You run your own DigitalOcean droplet, you've built
Cloudflare tunnels, you know Tailscale. You have the instincts of someone who *owns his own boxes* — which means
your instinct, quite reasonably, is "it's my server, I SSH into it, I have the keys, what's the problem?" That
instinct is correct for a hobby project with one operator (you) and no regulatory exposure. It is the exact instinct
a regulated or serious engineering org spends real money training out of new hires, because at any scale past "just
me," that instinct produces the invisible failure mode this whole discipline exists to prevent: **standing,
unaudited, unrevocable, un-attributable access to the system that matters most.**

Ten parts follow, each a rung on a ladder from beginner to master. Each rung teaches something concrete you can go do
on your own droplet this week, and closes by widening the frame to "how would this work at a company with fifty
engineers and an auditor." At the end there's a weekend audit checklist for your own setup. Full companion lessons
with more depth live at `./lessons/L01-deployment-makes-it-real.md` through `./lessons/L10-designing-the-regime.md` —
this file stands alone, but if one Part grabs you, the matching lesson goes deeper.

---

## Part 1 — Deployment is what makes it real

Start with why this is a security boundary at all, not just an operational nuisance.

Your code, sitting in a GitHub repo, cannot hurt anyone. It can be wrong, it can be ugly, it can leak a secret if
someone's careless — but sitting in version control, unexecuted, it has no blast radius. The moment that code is
built into an artifact and that artifact is *running* somewhere, against real data, reachable by real traffic, it
becomes a different kind of object entirely. That's the staff engineer's phrase: **deployment is what makes it
real.** Everything before deployment is a plan. Everything after is a live system with consequences.

This means the access boundary that actually matters is not "who can push to the repo" — that matters too, but it's
a different guide's problem (supply chain and source control hygiene live elsewhere). The boundary this guide cares
about is: **who can reach the running system, and by what path.** A person with no GitHub access at all but a
standing SSH session into your production database can do more damage in ten seconds than a person with full commit
access and zero deploy or server access could do in a year. Deployment access is a strictly more dangerous
capability than code access, and most engineers' mental model has this backwards, because code access is the thing
they interact with daily and production access is the thing they only think about during an incident.

The two concepts you need before anything else in this guide will make sense:

**Blast radius** is the answer to "if this credential, this session, or this account were compromised right now,
what is the worst thing that could happen with it, immediately, with no further effort?" A read-only replica
connection has a small blast radius. A root shell on the primary database host has an enormous one. Every access
decision in this guide is really a blast-radius-shrinking decision.

**Standing access** is access that exists whether or not anyone is using it right now. Your SSH key sitting in
`~/.ssh` that lets you into the droplet at any hour of any day, whether you're working or asleep, is standing access.
It is the single most common thing this whole discipline exists to eliminate or shrink, because standing access
means the blast radius of "your laptop gets compromised" now includes production, permanently, with no additional
step required by the attacker.

The mental shift this whole guide is walking you toward is simple to say and genuinely uncomfortable to live inside
at first: **your laptop should be able to reach nothing in production by default.** Not "your laptop is locked down
with a good password." Not "your laptop has a firewall." Literally: no standing network path, no standing
credential, from your laptop to anything that holds real production data or real production control. When you need
to do something in production, you *request* a bounded, logged, time-limited path — and when the window closes, the
path is gone again. That's the target state. Nearly nothing you own today looks like that, and that's fine — that's
why this guide exists.

Before you read another word, do the inventory exercise, because it's the thing every later rung refers back to.
Open a note and list every single path that currently exists from your laptop to something that matters:

- SSH keys that let you into the droplet, and whether they're passphrase-protected, and how long they've existed.
- Any database connection strings sitting in a `.env` file, a shell history, a saved connection in a GUI client,
  or a password manager entry that points at a *production* database rather than local/dev.
- Cloudflare tunnel configs and the credentials that authorize them.
- Tailscale node membership — is your laptop a permanent node on the tailnet with access to everything, or scoped?
- Cloud provider console sessions and API tokens — DigitalOcean, Cloudflare, any others — and whether those tokens
  are long-lived personal access tokens sitting in a config file somewhere.
- Any admin panel, dashboard, or internal tool you can reach directly, unauthenticated past a bookmark.

That list is uncomfortable to make honestly. It's also the entire surface this guide teaches you to shrink. Every
later rung — identity, short-lived credentials, JIT, network segmentation, audit — is a specific technique for
taking one item off that list, or making it smaller, or making it recoverable when it goes wrong. Nothing in this
guide works if you skip making the list, because you can't harden a seam you haven't located.

```mermaid
flowchart LR
    A[Your laptop] -- "today: standing SSH key,\nstanding DB creds, open path" --> B[(Production)]
    A -. "target: no standing path" .-> C{Request bounded access}
    C -- "short-lived, scoped, logged, expires" --> B
```
*Today's shape versus the target shape: a standing open path collapses into a requested, bounded, logged one.*

---

## Part 2 — The red flags, catalogued

Now name the habits, bluntly, the way the source teaching does. Each of these is something you very likely have
right now, because it's the default state of "I own my own box and nobody told me otherwise." None of them are moral
failings. All of them are structural problems with a structural fix, not a "be more careful" fix.

**SSH-ing straight into production.** You open a terminal, you type `ssh root@your-droplet-ip`, you're in. It feels
efficient because it is efficient — for you, alone, on a hobby project. The problem is what this pattern *becomes*
at scale: there is no distinction between "the person who's supposed to be here right now" and "anyone who ever got
a key," there is no record of who did what beyond what you personally remember, and the moment two people need this
same access, you either share a key (catastrophic) or hand-manage per-person keys on every box (doesn't scale past a
handful of machines). The structural replacement isn't "SSH more carefully" — it's routing that connection through a
broker that knows who you are, so "straight into production" becomes "through an identity-aware seam into
production," covered starting in Part 4.

**Production database credentials sitting on a laptop.** A connection string, a password, a `.pgpass` file, a saved
session in a GUI client — anywhere the actual credential that unlocks the actual production data lives on a machine
that also opens email attachments, installs random npm packages, and gets left unlocked in a coffee shop. When that
laptop is compromised — and laptops get compromised, that's not paranoia, it's the single most common initial
foothold in real incidents — the blast radius instantly includes every row in your production database. The
structural replacement is dynamic, short-lived database credentials issued at connection time and expired shortly
after, covered in Part 5, plus routing DB access through a read-only console or replica in Part 7.

**A shared admin account.** One login, multiple humans, used because setting up individual accounts felt like
overhead. This one is almost pure downside: when something goes wrong, "who did that" has no answer, because the
account doesn't identify a person, it identifies a *role that everyone shares*. Offboarding someone means changing a
password everyone else also has to learn. The structural replacement is named identity for every human, covered in
Part 3.

**A long-lived personal access token.** A GitHub PAT, a cloud API key, a CI token, generated once and pasted into a
config file, with no expiry, because rotating it is annoying and nothing forces you to. These are exactly what the
grounding material calls a compliance liability now, not just a risk — they're static, they don't announce
themselves when leaked, and they very often outlive the reason they were created, including outliving the person who
created them. The structural replacement is short-lived, automatically-expiring credentials by default, covered in
Part 5.

**A `.env` file holding production values.** This one deserves its own guide (`../secrets-management/_index.md`
covers *how* secrets should be stored) but it belongs on this list too because of *where it usually sits*: a
developer's local checkout, next to test fixtures and scratch scripts, one `git add .` away from a public repo, one
laptop compromise away from full exposure. If a production value is reachable from a file a human edits by hand on a
day-to-day machine, that's this guide's problem as much as it's the secrets-management guide's problem.

**A VPN whose only decision is in-or-out.** You connect, you're "in the network," and from that point every system
on that network trusts you the same amount whether you're the person who's supposed to touch the billing database
today or a compromised laptop that happened to have a valid VPN client. This is the perimeter model, and it is
explicitly called out across current guidance as an obsolete default — not because VPNs are bad technology, but
because "inside the network" stopped being a meaningful trust boundary once a single stolen credential can walk
straight through it. Part 4 and Part 7 both come back to this.

The pattern across every one of these: the fix is never "everyone be more careful." Carefulness doesn't scale and
doesn't survive a bad day. The fix is always structural — change what's *possible*, not what people are *asked* to
do.

**Do this on your own stack before you go further.** Pick exactly one red flag from this list that's true of your
droplet right now, and kill it this week. The obvious first target for most solo setups: if you're SSH-ing in as
root, or with password auth still enabled, stop — create a named non-root account, disable password auth, require a
key. That single change is small, fast, and it's the first rung of the identity ladder in Part 3.

---

## Part 3 — Identity before access

Before you can decide *what* someone should be allowed to touch, you need a working answer to *who they are* —
provably, every time, in a way a log can point back to later. This is the authentication-versus-authorization split,
and it matters more at the infrastructure layer than almost anywhere else, because infrastructure access is where
the "who" question gets asked under the worst possible conditions: during an incident, at 3 a.m., by someone who
needs the answer *now*.

**Authentication** answers "are you who you claim to be." **Authorization** answers "given that you are who you
claim to be, what are you allowed to do." A shared admin password can technically authenticate someone as "an admin"
— but it can't authenticate them as *a specific human*, which means authorization can never be scoped per-person
either. This is the deep reason a shared credential is broken, and it's worth sitting with, because it's not an
efficiency complaint, it's a structural one: **a shared credential cannot be revoked per-person, cannot answer
"who," and outlives offboarding by design**, because there's no "off" switch that targets one person's use of it
without breaking it for everyone else.

There's a third identity category worth naming here too, because it comes up constantly once you're past solo-owner
scale: **service accounts and workload identity**. A backend service that needs to read from a database, a CI
pipeline that needs to push a container image, a cron job that needs to call an API — these need identities too, but
they are not human identities, and they shouldn't be dressed up as one (don't give a cron job "Ben's" credentials;
give it its own, scoped to exactly what it does). The rule that ties all three categories together: **every
privileged action against production should be attributable to exactly one named identity — a human, or a specific
named service — never to a role, a shared login, or "whoever had the key that day."**

The practical anchor for human identity at any real org is **single sign-on (SSO) as the one front door**. Instead
of each system having its own username/password pair that somebody has to remember to revoke on someone's last day,
every system trusts one identity provider, and turning off one person's access everywhere is a single action at that
one provider. This is also why a strong, unique, well-managed shared credential is *still* broken even though it
sounds more secure than a weak one — the strength of the secret was never the problem. The problem is that it
identifies a role, not a person, and no amount of entropy fixes that.

On your own droplet, this whole rung has a small, doable, concrete form, even without an identity provider or SSO
system, because you're one person — but the habits transfer directly to a team:

```bash
# create a named, non-root account instead of operating as root
adduser ben
usermod -aG sudo ben

# disable password authentication and root login over SSH
# in /etc/ssh/sshd_config:
#   PermitRootLogin no
#   PasswordAuthentication no
sudo systemctl restart sshd

# require multi-factor for anything that supports it — your cloud
# provider console and your Cloudflare/Tailscale accounts, at minimum
```

Then confirm the thing this rung is actually for: that a privileged action lands in the log **under a name**, not
just "someone did something."

```bash
# check that sudo actions are attributed to the account that ran them
sudo grep sudo /var/log/auth.log | tail -20
```

If that log shows `ben : COMMAND=/usr/bin/systemctl restart nginx` rather than an anonymous root action with no
trail back to a person, you've built the smallest possible version of "every privileged action is attributable to a
named human" — and that property, once it exists, is the foundation everything from Part 6 onward depends on. At
company scale this becomes: SSO as the front door for every system, MFA enforced everywhere, no shared logins ever,
and a leaver process where turning off access is one action, not a scavenger hunt through a dozen systems' user
lists.

---

## Part 4 — The access layer: one seam to harden

This is the center of the whole guide, and it's the direct expansion of "lock and key around the access layer,
you're safe for years." Once identity is solid (Part 3), the next question is: through *what mechanism* does an
identified human actually reach production? Two shapes exist, and the difference between them is the whole point of
this rung.

**Shape one: the classic bastion or jump host.** A single hardened server sits between the outside world and your
private systems. Everyone who needs in, SSHs to the bastion first, then hops from there to whatever they actually
need. This was a genuinely good idea when it became standard practice, and it's still better than nothing — but it
has a permanent, honest cost that doesn't go away no matter how well you run it: it's one more machine that needs
patching forever, its SSH keys need rotating on their own schedule, session logging has to be bolted on with scripts
or wrappers because the bastion itself wasn't built to do that natively, and its high-availability story is usually
untested until the day the bastion itself falls over and takes everyone's access down with it. And structurally, the
bastion gives you a *hop*, not an *identity* — the audit trail says "traffic passed through this box," not
necessarily "this specific person did this specific thing," unless you've layered real per-user attribution on top,
which is exactly the bolted-on tax just described.

**Shape two: the identity-aware access plane.** Instead of a shared hop, access is brokered *per identity, at
connection time*. You authenticate as yourself, the broker checks what you're allowed to reach, it issues you a
short-lived credential scoped to exactly that session, and it can record what you did — natively, not bolted on.
There's no standing network path from your laptop to the target at all; the path exists only for the duration of the
brokered session. This is the shift the whole guide has been building toward: from "a hop through a trusted host,
shared trust for everyone who reaches it" to "a per-identity, brokered, recorded, revocable session that exists only
while it's needed."

Real tools doing this today, described accurately and without picking a winner:

- **Teleport** is a unified identity-based access proxy covering SSH, Kubernetes, databases, and web apps in one
  platform, built on the same "route everything through an authenticating proxy" idea popularized by Google's
  internal BeyondCorp model. It issues short-lived certificates instead of relying on static keys, and gives you
  session recording and command-level logging across every protocol in one place.
- **HashiCorp Boundary** is an open-source identity-based session broker, commonly paired with HashiCorp Vault so
  that Vault issues the ephemeral credential and Boundary brokers the session itself — meaning there's often nothing
  long-lived to even leak.
- **AWS Systems Manager Session Manager** gives you passwordless access into EC2 instances with no inbound ports
  open at all, using IAM for authorization and CloudTrail for the log trail — strong if you're all-in on AWS, a poor
  fit the moment you're multi-cloud or hybrid.
- **Azure Bastion** is a managed jump-host-as-a-service for RDP/SSH into Azure VMs without giving those VMs public
  IPs; its Premium tier adds *native* session recording to a storage account, which is a notable design choice —
  Microsoft's answer to "bolted-on logging is a tax" was to build recording into the bastion itself rather than
  replace the bastion concept outright.
- **Cloudflare Access and WARP** give you a clientless, zero-trust reverse proxy for web apps (Access), plus a
  client (WARP) that extends the same identity-aware model to SSH, RDP, and databases — the pieces you, Ben, already
  have some hands-on familiarity with through Cloudflare tunnels.
- **Tailscale SSH** extends your tailnet's identity and access-control model directly to SSH itself — no
  `authorized_keys` files to manage, access governed by ACLs tied to tailnet identity instead.

Here's the worked example on your own droplet, moving from shape one toward shape two using tools you already touch:

```bash
# close the classic red flag: no inbound SSH port open to the whole internet
sudo ufw deny 22/tcp

# reach the droplet only through Tailscale, which already knows your
# identity and only routes traffic between devices on your tailnet
tailscale up
ssh ben@droplet-tailscale-name

# or, reach it through a Cloudflare tunnel instead of an open port
cloudflared tunnel run my-droplet-tunnel
```

Either path gets you the load-bearing property: **there is no longer a standing, internet-facing SSH port that
anyone anywhere can attempt to reach.** The path to your droplet now depends on being a recognized identity on your
tailnet, or authenticating through Cloudflare's proxy — not on knowing an IP address and having a key.

Be honest with yourself about scope here, the way the source teaching is: full network-level segmentation and a
company-grade access broker is genuinely more than a solo operator needs today. What's *not* optional even at solo
scale is the one-time decision to close the standing open path and replace it with an identity-checked one. That
decision is the "lock and key" the source teaching is pointing at — you do it once, and it keeps paying you back.

```mermaid
flowchart TB
    subgraph Shape1["Bastion — a hop, shared trust"]
        L1[Laptop] --> B1[Bastion host]
        B1 --> P1[(Production)]
    end
    subgraph Shape2["Identity-aware proxy — per-identity, brokered, recorded"]
        L2[Laptop + identity] --> Br{Broker: checks who,\nissues short-lived cred,\nrecords session}
        Br --> P2[(Production)]
    end
```
*Same destination, different seam: a shared hop versus a per-identity brokered session.*

At company scale, this rung is where a platform team lives permanently — evaluating Teleport versus Boundary versus
a cloud-native option, running the bastion's patch cycle if a bastion is still in the mix, and treating the access
plane itself as a piece of production infrastructure with its own on-call rotation. The size of the investment scales
with the org; the principle — one seam, hardened once, identity-checked, brokered, recorded — does not change.

---

## Part 5 — Short-lived everything

Once you've decided *how* people reach production (Part 4), the next question is *what credential they're holding
when they get there* — and the answer this discipline gives, across every category of credential, is: **make it
expire, by default, automatically, without anyone having to remember to revoke it.**

Static SSH keys sitting in an `authorized_keys` file on a server are, by a wide margin, the most common credential
type in production infrastructure — and also the least actively managed. Nobody rotates them on a schedule. Nobody
has a clean way to answer "which of these keys are still someone's, and which belong to a person who left two years
ago?" The file just grows. The fix that's now standard practice past roughly fifteen to twenty engineers is an **SSH
certificate authority**: instead of servers trusting a static list of long-lived public keys, they trust *any
certificate signed by a central authority* — a Vault SSH secrets engine, Teleport, or a tool like Smallstep's
step-ca. A person authenticates through SSO, requests a certificate, gets one valid for a short window — commonly
somewhere between fifteen minutes and eight hours — connects, and the certificate simply stops being valid shortly
after, with nothing to clean up and nothing sitting on a server forever. Offboarding someone under this model is a
non-event: their next certificate request is simply denied, because the CA won't issue one, and every certificate
they already hold expires on its own regardless.

The same logic applies to every other kind of credential production access touches:

- **Cloud role assumption** should be session-bound — you assume a role for the duration of a task, and the
  temporary credentials that grants you expire on their own, rather than holding a permanent access key that never
  changes.
- **Database credentials** can be issued dynamically at connection time and expired shortly after, rather than a
  fixed password shared across every developer and every service that ever needed to talk to the database.
- **Tokens of every kind** — API tokens, CI tokens, personal access tokens — should carry a short TTL by default
  rather than "no expiry, rotate whenever someone remembers."

The reframe worth internalizing: long-lived cloud access keys used to be treated as a manageable *risk* — rotate them
occasionally, keep them somewhere reasonably safe. Current guidance treats them as something stronger than a risk:
a **compliance liability**, something an auditor or a security questionnaire will flag on its own regardless of
whether it's ever been misused, precisely because "long-lived and static" is now recognized as a structural weakness
independent of how carefully any one person happens to be using it.

The target answer to the question every access review eventually asks — "who still has access to production?" —
should be, under this model: **nobody, by default.** Not "a list of forty people we should double-check," but a
genuinely empty standing list, because access isn't something anyone holds continuously; it's something requested,
granted for a window, and gone again.

On your own stack this week, the exercise is a direct audit, not a tool install: go through every long-lived
credential you personally hold that reaches production — droplet SSH keys, DigitalOcean API tokens, Cloudflare API
tokens, any database password saved in a client — and for each one, ask whether it needs to exist permanently, or
whether it could be regenerated only when you're actually about to use it and left to expire otherwise. Rotate or
revoke anything you can't justify as needed *right now*. You won't get to true short-lived-by-default machinery
alone with the tools you have today — that's genuinely a Part 4/Part 6 investment requiring a broker or a CA — but
you can absolutely get from "these keys have existed unrotated since I created this droplet" to "I know exactly what
I hold, and I trimmed it this week," which is most of the value on a one-person operation anyway.

At company scale, this rung is where the SSH CA, the dynamic database credential engine, and session-bound cloud
role assumption become mandatory infrastructure rather than best-effort hygiene, because the number of credentials
in play scales with headcount and services, and manual tracking simply stops working past a small team.

---

## Part 6 — Just-in-time and break-glass

Short-lived credentials (Part 5) solve "how long does a credential last once granted." This rung solves a different
problem: **should the privilege even be standing at all, waiting to be used, or should it not exist until the
moment someone actually needs it?**

The model is called **just-in-time (JIT) access**, and the shape is consistent across every implementation of it:
a person holds a privileged role as *eligible*, not *active* — meaning the permission exists on paper but grants
nothing by default. To actually use it, they go through an activation step: authenticate again (usually with MFA),
write down *why* they need it right now, and — depending on how sensitive the privilege is — wait for an approver to
sign off. Access is then granted for a bounded window, commonly minutes to a few hours, and it expires automatically
when the window closes, with no cleanup step required from anyone. Every activation leaves a full record: who, why,
when, for how long, approved by whom.

Two real implementations worth naming accurately:

- **AWS IAM Identity Center**, paired with temporary elevated access workflows, is the modern replacement for
  long-lived IAM users — federated SSO grants temporary role assumption, and partner tooling on top of it can add
  the request/approve/auto-revoke flow for genuinely elevated production permissions.
- **Microsoft Entra Privileged Identity Management (PIM)** is the activate-MFA-justify-approve flow in its most
  fully built-out commercial form: a user clicks Activate, completes MFA, types a justification, optionally waits
  for approval, and is live with the elevated role typically within under a minute — with the role itself
  auto-expiring on schedule. Worth flagging honestly: this capability sits behind Entra ID P2 licensing, which is a
  real adoption blocker for smaller organizations, not a hypothetical one.

**Break-glass access** is the deliberate exception built into this model, and it deserves to be built correctly
rather than as an afterthought, because it's specifically the path used when the normal path is unavailable — say,
the identity provider itself is down. Done right, a break-glass credential is independently credentialed with **no
dependency on SSO** (if SSO is what's broken, a break-glass account that requires SSO is worthless), has **no
workloads or services attached to it** so it can't quietly become someone's default convenience path, and **alerts
loudly, immediately, to more than one person** the moment it's used, followed by a mandatory review afterward of
exactly what happened and why. A break-glass account nobody watches is just a second shared admin login with extra
steps.

The small-scale version of this whole rung, doable by one engineer without any of the named platforms, is worth
building this week: keep your normal, everyday identity with only the access it needs day to day, and build a
*separate*, more privileged path — a different key, a different account, whatever your stack supports — that exists
specifically for the rare moment you need full control, and wire it so that using it fires a push notification to
your phone the instant it's touched. You don't need Entra PIM to get the core property: **elevated access that
announces itself the moment it's used**, rather than sitting silently available at all times.

```mermaid
sequenceDiagram
    participant U as Person
    participant IdP as Identity/Approver
    participant Prod as Production
    U->>IdP: Request elevation + reason
    IdP->>IdP: MFA + (optional) approval
    IdP-->>U: Time-boxed elevated access granted
    U->>Prod: Act within the window
    IdP->>IdP: Access auto-expires
    Note over IdP: Alert + log fired on activation and expiry
```
*Eligible, not active: privilege exists on paper, gets activated for a bounded window, and expires on its own.*

At company scale, this rung is where the licensing conversation gets real — PIM's P2 requirement, or the cost of
enterprise JIT tooling, becomes a genuine line item, and the tradeoff between "cheaper, manual approval process" and
"expensive, fully automated one" is a legitimate design decision rather than a foregone conclusion either way.

---

## Part 7 — Network-level security you should be conscious of

This is the rung the source teaching flags as honestly optional to go deep on, and equally honestly says you'll
regret skipping entirely: "proper network-level security is probably beyond what they're asking for, but good to be
conscious of... it's sometimes forgotten about, and becomes expected knowledge during incident."

The core idea is **defence in depth** applied at the network layer: no single leaked credential, on its own, should
be enough to reach or damage production, because there's a network boundary in the way too, independent of whatever
identity or credential controls exist above it. The concrete instance of this that matters most for you: **your
production database should not be reachable from the public internet at all**, full stop, regardless of how good
its password is. If the only thing standing between "the internet" and "your production data" is a password, you
have exactly one layer, and passwords leak — through phishing, through a compromised laptop, through a careless
paste into the wrong chat window. A second, independent layer — the database simply isn't routable from outside your
private network in the first place — means that single leak isn't automatically fatal.

**Segmentation** is the general version of this: dividing your infrastructure so that a compromise of one piece
doesn't hand over everything else for free. A web server that's been compromised shouldn't be able to freely call
out to your database's admin port if there was never a reason for that path to exist. **Egress control** — limiting
what a compromised host can call *out* to, not just what can call *in* to it — matters for the same reason and is
frequently the thing nobody thought about until an incident, when someone senior asks exactly the question this rung
exists to make you able to answer ahead of time: *was the database routable from outside, and what could the
compromised host reach or call out to?*

Be honest about the other side of this too, because the guide's grounding is honest about it: **VPN-as-perimeter is
widely treated as an obsolete default** for the same reason called out in Part 2 — "connected to the VPN" was never a
meaningful proxy for "trustworthy," and VPN credentials themselves are a favorite phishing target precisely because
compromising one buys broad network trust in one step. But hold the nuance too: plenty of real-world "zero trust"
rollouts still quietly reintroduce network trust zones and VPN-like re-authentication under a new name. "Zero trust"
is sometimes marketing dressed over incremental hardening rather than a clean architectural break — worth staying
skeptical of the label and judging the actual access path instead.

The worked, doable version of this rung on your own droplet is small and concrete:

```bash
# bind the database to localhost or a private interface only —
# never the public interface — so it isn't reachable from outside at all
# (postgresql.conf)
#   listen_addresses = 'localhost'

# prove the port is actually closed from outside, from a separate machine
# not on your tailnet or private network:
nmap -p 5432 your-droplet-public-ip
# expect: filtered or closed — not open
```

If that scan comes back closed, you've built the core property this rung is teaching: **a leaked database password,
by itself, gets an attacker nowhere, because there's no route to try it from.** That's defence in depth in its
smallest honest form — one engineer, one config change, one verification command.

At company scale this becomes real network segmentation between tiers, formal egress allowlists, and someone whose
job includes being able to answer "was this reachable from the internet" instantly during an incident rather than
scrambling to find out under pressure.

---

## Part 8 — Audit, attribution, and proving it

Every rung so far has been about *preventing* an incident. This one is about what happens once you're inside one,
and about the harder truth: an auditor, an enterprise customer's security questionnaire, or a regulator doesn't want
to hear that your controls are good — they want you to **prove it**, with records, on demand.

The test question this whole rung answers is the one that gets asked in exactly the worst possible moment: *who
touched production at 3 a.m., and what did they run?* If the honest answer is "we're not sure, we'd have to
reconstruct it from memory and whatever's in bash history on the box," you've failed this rung regardless of how
good every other control is. The properties that make the honest answer instead "here's exactly who, here's exactly
what, here's the full session replay" are: **session recording** (a full replay of what happened, not just a
summary), **command-level logging** (every command run, attributable to a person, timestamped), and — critically —
an **immutable, off-box audit trail**, meaning the logs don't live only on the box that was accessed, because if
that box is the one that got compromised, on-box logs are exactly the thing an attacker can quietly edit or delete on
their way out.

Real tooling doing pieces of this today, again without declaring a single winner because the honest answer is there
isn't one yet:

- **Teleport** gives unified session recording — full terminal replay — plus command-level audit logs across SSH,
  Kubernetes, database, and web-app sessions in a single place.
- **Azure Bastion Premium** adds native graphical and SSH session recording, stored to a separate Azure Blob Storage
  account — genuinely off-box by construction, at the cost of the storage itself.
- **HashiCorp Boundary** ships session brokering with audit events, typically leaning on Vault-issued dynamic
  secrets so there's frequently nothing long-lived even worth trying to audit-leak in the first place.
- A wider open-source landscape exists too and is worth knowing by name even without picking one — **Apache
  Guacamole, JumpServer, Pomerium, Warpgate** — evidence that this is an actively evolving space with real options
  at every budget, not a single-vendor lock-in situation.

Just as important as recording is the discipline of **periodic access review that actually removes things**. A
review that produces a spreadsheet nobody acts on is theater. A real review asks, on a schedule, "does this person
still need this access, right now, today" for every standing grant that exists, and removes the ones that fail the
test — which, if Part 5 and Part 6 have done their job, should be a very short list, because most access shouldn't
be standing at all.

The doable version of this rung on your own droplet, this week, without adopting any of the platforms above:

```bash
# ship the auth log and sudo log off-box regularly, so a compromised
# droplet can't quietly erase its own history
rsync -avz /var/log/auth.log yourself@some-other-machine:/backups/droplet-auth/

# alert yourself on any interactive login, so you know the moment
# access happens rather than finding out later
# (a simple approach: a PAM hook or a cron job tailing auth.log for
# "Accepted publickey" and pushing a notification)
```

And set a real calendar reminder — quarterly is a reasonable cadence — to sit down and ask, of every credential and
every account with standing access to your droplet, "does this still need to exist." That reminder, kept honestly,
*is* the small-scale version of the access review a real org runs formally.

At company scale, this rung is where session recording and audit trails stop being a nice-to-have and become the
literal artifact handed to an auditor or named in a security questionnaire response — "show us your access logs for
the last quarter" is a completely ordinary ask once you're selling to enterprise customers or operating under
regulation, and the honest answer needs to already exist, not get built the week the question arrives.

---

## Part 9 — Operating without standing access

Here's the rung that makes everything before it survivable rather than just theoretically correct: **if closing off
standing access means real work gets harder, people will quietly route around it — undocumented, unlogged, exactly
the outcome this whole discipline exists to prevent.** So this rung is about doing the actual, real, everyday work of
running a production system *without* ever needing to just log in.

**Deploys through pipelines, not hands.** If shipping a change requires someone to SSH in and manually run a script,
that person now has a structural reason to hold standing SSH access forever, because "occasionally I need to
deploy" becomes the justification for permanent access. Route deploys through a pipeline instead — the pipeline
holds the (scoped, audited, non-human) credential, a human triggers it, and no human ever needs a standing shell on
the production box just to ship code. Everything else about *how* to build that pipeline safely belongs to
`../cicd-pipelines/_index.md`; what belongs here is the reason it matters for access: it's a direct replacement for
"I need to SSH in to deploy."

**Runbooks and scripted operations.** For the recurring things people *do* need to do in production — restart a
service, clear a cache, rotate a stuck job — write the privileged action once, as a script or a runbook step, run
through the same brokered path from Part 4, rather than as an ad-hoc command someone types fresh each time from a
raw shell. This turns "I need root to fix this" into "I need to run this one specific, reviewed, logged operation,"
which is a dramatically smaller and more attributable grant of privilege.

**Read replicas and read-only consoles for investigation.** The single most common reason someone reaches for
standing production database access is legitimate: they need to look at real data to understand a bug or answer a
question. Route that need to a **read replica**, never the primary, and put a **short statement timeout** — on the
order of fifteen seconds — on any ad-hoc query console pointed at it, so a runaway query can't do damage even by
accident. This single pattern — read-only console, replica-only, short timeout — quietly removes the justification
behind a large share of "why does this person have prod DB creds" conversations.

**Internal tooling that removes the reason to touch prod at all.** The deepest version of this rung isn't a control
bolted onto direct access — it's building a purpose-built internal tool that does the thing someone needed prod
access *for*, so the access itself is never requested in the first place. A support tool that lets someone look up
an account's status without a database console. An admin panel that lets someone reset a specific flag without a
shell. Every one of these is a permanent reduction in how often anyone needs the access this whole guide is about
governing.

The line that ties this rung together, and genuinely the line that decides whether an access-discipline program
succeeds or gets quietly bypassed: **a control that blocks work gets routed around. A control that arrives with a
better way to do the work gets adopted.** Nobody resents a pipeline that deploys faster and more reliably than they
could by hand. Everybody eventually resents a rule that says "you can't SSH in anymore" if nothing was offered in
its place.

The doable version this week: pick one thing you currently do by manually SSH-ing into your droplet — restarting a
service, checking a log, running a one-off script — and turn it into something that doesn't require a shell at all:
a small script triggered by a systemd timer, a tiny endpoint you can hit instead of logging in, or a scheduled job.
Then set up one read-only path into whatever data you actually query most often when debugging, scoped so it simply
can't write or run long.

At company scale, this rung is where an internal-tools or platform team's mandate genuinely lives — building the
runbooks, the deploy pipelines, and the read-only investigation tooling that make "nobody has standing prod access"
something people are glad about rather than something they work around.

---

## Part 10 — Designing the regime

The first nine parts each taught one control in isolation. This one is about the judgment to choose *how much of
this* to actually build, for a given org, at a given size, under a given amount of regulatory exposure — and how to
migrate there without stopping delivery in the meantime.

**Proportionality is the whole game.** A five-person startup with no regulated data does not need Entra PIM,
Teleport, and a formal quarterly access review board — building all of that would be over-engineering that slows
delivery for a threat model that doesn't yet exist. A healthcare or financial services company with real regulatory
exposure that's still running on shared SSH keys and a bastion nobody's rotated the keys on in two years is
under-engineered against a threat model that's already live. The judgment call this rung is training is: what does
*this* org, at *this* size, with *this* amount of what's at stake, actually need — not "what does the fanciest
tooling do," and not "what did the last place I worked do regardless of whether it fits here."

**The migration sequence**, when moving from "everyone has the password" toward a real access layer, has a real
order to it, and the order matters because each step makes the next one safe to do without stopping delivery:

1. **Identity and MFA first.** Named accounts, single sign-on where you can manage it, multi-factor everywhere.
   Nothing later in this list works without this being true first, because every later control depends on being
   able to say *who*.
2. **Remove standing access and close the network path.** Kill shared accounts, close the exposed SSH port or
   database port, route through a broker or a private network instead. This is the step that actually shrinks blast
   radius the most, and it's the one most often skipped because it's the most visible change to daily workflow.
3. **Short-lived credentials.** Move off static keys and static passwords toward certificates, dynamic secrets, and
   session-bound cloud role assumption.
4. **Just-in-time access.** Turn standing privileged roles into eligible-but-inactive ones, activated on demand with
   a reason.
5. **Recording and audit.** Once the access path itself is brokered and consistent, session recording and
   command-level logging become straightforward to bolt onto that one seam, rather than needing to be stitched
   together across a dozen different ad-hoc access methods.

Doing these out of order tends to fail: trying to add JIT approval workflows before you have named identities gives
you an approval process for a request that can't be attributed to anyone. Trying to add session recording before
you've consolidated onto one access seam means recording five different ad-hoc paths instead of one.

**The legacy system problem.** Every real org eventually hits a system that simply cannot support any of this — an
old appliance with a single shared admin password baked in, a vendor tool with no SSO integration, a database engine
too old for dynamic credentials. The honest answer is not "fix it" — that's often not possible without a rewrite or a
vendor relationship you don't control — the honest answer is **wrap it**: put it behind the same brokered access
seam as everything else, so that even though *it* can't enforce per-identity access internally, reaching it at all
still goes through your identity-aware proxy, gets logged there, and is time-boxed there. The legacy system doesn't
get modernized; the path *to* it does.

**The cultural half, said plainly, one more time because it's the thing that actually determines outcomes:** any
control that's slower than the workaround will be worked around, and the workaround will be undocumented and
unlogged — which is strictly worse than not having the control at all, because now you have a false sense of
coverage. Every control in this guide has to justify itself against that test: does it make the right thing easier,
or does it just make the wrong thing feel more effortful, without removing the wrong thing as an option?

**Your deliverable, this week:** write a one-page access policy for your own systems — the droplet, your Cloudflare
account, your Tailscale tailnet, anything else you personally operate. It doesn't need a template; it needs to
actually state, in plain sentences: who can reach what, through what path, with what credential lifetime, and what
gets logged. Then compare it, honestly, against what's actually true today, and close the biggest gap first.

```mermaid
flowchart LR
    A["1. Identity + MFA"] --> B["2. Remove standing access,\nclose network path"]
    B --> C["3. Short-lived credentials"]
    C --> D["4. Just-in-time access"]
    D --> E["5. Recording + audit"]
```
*The migration sequence — each step makes the next one possible without stopping delivery.*

---

## Closing: audit your own setup this weekend

Here's the concrete pass, rung by rung, to run against your own droplet, Cloudflare account, and Tailscale tailnet.
Each one should take minutes, not hours, and each one is something you can act on immediately.

1. **Inventory the paths (Part 1).** List every route from your laptop to anything that matters — SSH keys,
   database credentials, tunnel configs, tailnet membership, cloud API tokens. Write it down; you can't shrink a
   surface you haven't located.

2. **Kill one red flag (Part 2).** If you're SSH-ing in as root or with password auth enabled, that's today's
   target. If that's already fixed, pick the next one on the list — a production credential sitting in a `.env` or
   GUI client is the next most common.

3. **Confirm attribution (Part 3).** Check `/var/log/auth.log` for a recent sudo action and confirm it's tagged to a
   named account, not anonymous root. Enable MFA on your cloud provider console, your Cloudflare account, and your
   Tailscale account if it isn't already on.

4. **Close the standing network path (Part 4).** Deny inbound 22 on the droplet's firewall and confirm you can still
   reach it exclusively through Tailscale or a Cloudflare tunnel.

5. **Trim long-lived credentials (Part 5).** Go through every API token and SSH key you hold that reaches
   production infrastructure. Revoke or rotate anything you can't justify needing to exist permanently, starting
   right now.

6. **Build one break-glass path (Part 6).** Set up a separate, more-privileged credential from your everyday one,
   and wire a notification so you know the instant it's used.

7. **Prove the database is unreachable (Part 7).** Confirm the database is bound to localhost or a private
   interface, and run an `nmap` scan against the droplet's public IP from an outside machine to confirm the port
   comes back closed.

8. **Ship logs off-box (Part 8).** Set up a simple rsync or equivalent that copies auth and sudo logs somewhere
   other than the droplet itself, and put a real quarterly reminder on your calendar to review what's still granted.

9. **Convert one manual task into a pipeline or script (Part 9).** Pick the thing you SSH in most often to do, and
   turn it into something triggered without a shell session — a systemd timer, a small script, a scheduled job.

10. **Write the one-page policy (Part 10).** Who can reach what, through what path, with what credential lifetime,
    what gets logged. Then compare it against what's actually true, and close the biggest gap.

That's the whole discipline, compressed into a weekend's worth of concrete, checkable work. None of it requires
adopting an enterprise platform to start — it requires deciding, deliberately, that your laptop can reach nothing by
default, and that every path from here to production is one you can name, justify, and prove.
